# LLM JSON Schema Failures: 4 Gates for Missing Fields, Null Values, Enum Mismatch

In an LLM extraction pipeline for a private clinical knowledge base, JSON schema failures such as missing fields, invalid null values, and enum mismatch cannot quietly become usable data. **The practical choice is to treat generation as an untrusted job result and put it through four gates: parse, validate, verify, and commit.** Prompt wording helps, but it is not the contract.

TL;DR: require every key, make absence explicit with `null`, constrain classifications with enums, and reject any answer whose citations cannot be resolved against the retrieved records. Retry only failures that another generation can plausibly fix. This preserves the quality-versus-latency decision instead of hiding it inside a permissive parser.

## The page starts with a false success

The production failure pattern from cron and queue systems is familiar: a job produces something that looks complete, acknowledges delivery, and only later reveals that one field was unusable. By then the message is gone from the active queue and the bad payload has crossed a boundary. Picture the full chain: generation returns syntactically valid JSON, decoding assigns a zero value to an omitted `disposition`, the worker records success, and a downstream rule treats that zero value as an unclassified but otherwise valid answer. A retry policy never activates because nothing reported an error. The prompt may have asked for the field, yet the system converted an instruction miss into a successful delivery. The invariant is simple: **validation belongs before acknowledgement or durable publication.**

That is a false success, and it is harder to recover than a rejected job.

Fail closed.

The tempting fix is to fill missing strings with `""` and map unfamiliar enum values to the closest known label. I avoid both. An empty answer may be a legitimate string to a generic validator, while operationally it contains no answer. Coercing `unknown` to `insufficient_evidence` also invents intent. Rejecting the payload costs a retry or review cycle, but accepting it turns a visible latency event into silent quality drift. Given that trade-off, I choose the visible failure.

## Triage by failure class before repairing output

The gates should emit distinct reasons. Do not collapse invalid JSON, a missing key, an enum mismatch, and an unresolved source into `bad_output`; that label is useless during an incident. RFC 8259 can tell us what valid JSON text is, but application policy begins after that syntax check.

| Gate | Rejects | Safe next action |
|---|---|---|
| Parse | Truncated or non-JSON output | One bounded regeneration |
| Validate | Missing keys, invalid nulls, enum mismatch | Repair from validation errors |
| Verify | Unknown source IDs or unsupported answer | Retrieve again or send to review |
| Commit | Duplicate delivery or stale job attempt | Return the prior committed result |

The commit gate is an idempotency boundary. Key it from the stable request identity and knowledge-base revision, not from the generated text. A redelivery should find the earlier result rather than generate a second, potentially different answer. Store the validator version with the result as well; otherwise a schema rollout can make old and new records indistinguishable during a postmortem.

That invariant matters more than the exact extraction engine. A constrained decoder can reduce malformed output. A detailed prompt can reduce ambiguity. A post-generation validator catches violations at the boundary. None of those makes citation support true; evidence verification remains a separate gate.

Metrics should follow the same taxonomy: count failures by gate, enum field, schema version, and attempt number. Avoid putting the private question, answer, or retrieved passage into metric labels. Logs need correlation IDs and compact error paths; sensitive content belongs in the system designed to hold it, with access controls appropriate to that data.

This is where the primary trade-off becomes explicit. Interactive questions may get one bounded repair attempt because a second generation adds user-visible latency. Asynchronous ingestion can tolerate more time, but it still needs a retry ceiling and a dead-letter path. The queue must not spin forever on a source document that can never satisfy the contract.

## How should an LLM JSON schema handle missing fields and null values?

Suppose a worker extracts an answer from approved internal guidance. The expected record contains `answer`, `disposition`, and `source_ids`. If `disposition` is missing, downstream code cannot tell whether the model omitted it, the prompt never established it, or a decoder silently accepted a partial object. If the key exists with `null`, the meaning can be narrower: the evidence did not support a classification.

Those states are operationally different. Keep them different.

JSON itself defines values and object syntax, but it does not make an application field required. JSON Schema does: `required` controls key presence, `enum` limits allowed values, and a union including `null` permits an explicit null value. Therefore, a schema that lists a property without placing it in `required` has not promised that the key will appear. Likewise, marking a key required does not make `null` valid unless the property schema admits it.

For a healthtech extraction job, I use 3 states. `supported` means the retrieved records support the answer, `insufficient_evidence` means they do not, and `needs_review` routes ambiguity to a person. A model-produced near-synonym such as `unknown` is not a helpful variation. It is a contract violation, because allowing it would create a fourth state that consumers were never written to handle.

## A preventative Go boundary

The following boundary uses Go's standard JSON decoder to reject unknown keys and then performs the application checks that syntax alone cannot express. The extraction call is deliberately behind a generic function. The important path begins when bytes return and ends only after evidence verification and an idempotent write.

```go
package extraction

import (
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
)

type Disposition string

const (
	Supported            Disposition = "supported"
	InsufficientEvidence Disposition = "insufficient_evidence"
	NeedsReview          Disposition = "needs_review"
)

type Result struct {
	Answer      *string     `json:"answer"`
	Disposition Disposition `json:"disposition"`
	SourceIDs   []string    `json:"source_ids"`
}

func DecodeAndValidate(raw []byte, retrieved map[string]struct{}) (Result, error) {
	var out Result
	dec := json.NewDecoder(bytes.NewReader(raw))
	dec.DisallowUnknownFields()

	if err := dec.Decode(&out); err != nil {
		return Result{}, fmt.Errorf("parse gate: %w", err)
	}
	if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) {
		return Result{}, errors.New("parse gate: trailing JSON value")
	}

	switch out.Disposition {
	case Supported, InsufficientEvidence, NeedsReview:
	default:
		return Result{}, fmt.Errorf("validate gate: invalid disposition %q", out.Disposition)
	}

	if out.Answer == nil && out.Disposition == Supported {
		return Result{}, errors.New("validate gate: supported result requires an answer")
	}
	if out.Disposition == Supported && len(out.SourceIDs) == 0 {
		return Result{}, errors.New("verify gate: supported result requires source_ids")
	}
	for _, id := range out.SourceIDs {
		if _, ok := retrieved[id]; !ok {
			return Result{}, fmt.Errorf("verify gate: unresolved source_id %q", id)
		}
	}

	return out, nil
}

type Store interface {
	PutIfAbsent(ctx context.Context, key string, result Result) (alreadyExists bool, err error)
}
```

There is a deliberate limitation in this compact example: plain Go fields cannot distinguish every omitted field from its zero value. In the production boundary, presence must also be enforced by a JSON Schema validator or by custom unmarshalling that records which keys were observed. The code still demonstrates why enum and evidence checks must remain explicit after decoding. It must not be presented as proof that struct tags enforce required properties; they do not.

The repair prompt should receive only the validation path, the allowed values, and the original candidate output, with private text handled under the same controls as the first request. For example: `disposition must be one of supported, insufficient_evidence, needs_review; return every required key; use null only where the schema permits it`. Do not ask the repair pass to reinterpret the clinical evidence. If verification failed, rerun retrieval or route the item to review instead.

## When should the latency budget stop another repair attempt?

Retry when the failure is stochastic and another generation can change the outcome: truncated JSON, a missing required key, or an enum value outside the closed set. For an interactive answer, start with at most 1 repair attempt and measure the full latency distribution before allowing more; this is an operating rule to test, not a universal benchmark. Preserve the first error alongside the final one. A repair loop without a ceiling is an outage multiplier.

Do not retry a deterministic contract failure unchanged. If the deployed schema contradicts the consumer, fix and version the contract. If a cited ID is absent from the retrieved set, another formatting instruction cannot create evidence. If retrieval found no relevant record, return an explicit insufficient-evidence result or require review according to the product policy.

This advice also has boundaries. For exploratory analysis with no automated consumer, a strict enum may discard useful language; retain the raw text and validate only when crossing into a typed workflow. For streaming interfaces, validate the completed object rather than treating partial chunks as missing fields. And when a human must approve every answer before use, the review queue is the commit boundary, though parse and validation failures should still be separated so operators can see what is breaking.

The durable rule is short: prompts express intent; schemas define admissible shape; verification checks evidence; idempotent commit controls side effects. Missing fields, nulls, and enum drift stop being mysterious model behavior once each failure has one owner and one next action.

## Sources

- https://www.rfc-editor.org/rfc/rfc8259
- https://json-schema.org/understanding-json-schema/reference/object
- https://json-schema.org/understanding-json-schema/reference/null
- https://json-schema.org/understanding-json-schema/reference/enum
- https://pkg.go.dev/encoding/json
