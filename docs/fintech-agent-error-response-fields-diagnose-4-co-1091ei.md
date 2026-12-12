# Fintech Agent Error Response Fields — Diagnose 4 Contract Failures Before Alerting

| Option | Pick this when | Acceptance check and boundary |
| --- | --- | --- |
| Application-owned validation | Missing or malformed error fields prevent reconstructing a fintech agent loop. | Preserve the original evidence and report the exact schema deviation. Notification delivery remains a separate responsibility. |
| Sentry | The investigation starts with an application exception. | Evaluate event context against the request and attempt identifiers you need. Exception context alone does not define loop cost accounting. |
| Datadog | The investigation crosses operational logs and metrics. | Require a demonstrable path from alert to original attempt. Your instrumentation must supply the correlation evidence. |
| Grafana with OpenTelemetry | The team wants to assemble its telemetry workflow. | Evaluate collection, storage, correlation, and alert routing separately; budget for integration ownership. |
| Consolidated backend API | One key and one bill across backend services simplify credential ownership and month-end reconciliation. | One REST API needs no SDK for HTTP access; a small polling worker can retrieve error evidence without another client library. Public discovery exposes request and response schemas for inspecting the contract first. Evaluate application-owned alert delivery separately. |

TL;DR: Diagnose missing or malformed error response fields by comparing the actual structure with the expected schema before mapping it into an alert. Preserve request identity, distinguish absent values from invalid values, and keep unknown latency or cost out of numeric totals. For a fintech AI agent loop, a readable exception without usable correlation evidence can leave the expensive step unexplained.

Keep the evidence.

## How should missing error response fields change an alert?

Start at the response boundary. Locate recent matching errors, retrieve the detailed event, and compare its structure with the consumer's expected schema. A group summary helps locate related failures, but reconstructing one attempt requires its event-level evidence. Inspect the raw response before inspecting the alert template: a formatter cannot recover a field that never reached it. There are two distinct defects to diagnose. A missing field is absent from the object. A malformed field exists but violates the agreed type or constraint. A string containing a numeric-looking value is still a string if the contract requires a number; converting it silently makes the consumer accept a different contract. Null deserves attention too. For this note, the application owns a four-field reconstruction contract: request identity, error message, latency, and cost. These are local field names, not a provider's error envelope. An outer record associates each attempt with a loop and step. An agent can attempt the same step again, so accounting by step alone can erase the distinction between attempts that an investigation needs.

Presence proves little. Check the type next.

Diagram in words: agent attempt → preserved response → schema validation → valid event or contract violation → alert decision → notification. A request identifier connects the notification back to the preserved event. Where logs contain trace and span identifiers, retain them as correlation aids; their presence does not establish that a complete trace tree is available. OpenTelemetry's logs concepts provide the signal-level vocabulary for this separation.

The diagnostic order matters. If the raw event has a field and the alert doesn't, inspect the mapping and formatter. If the event lacks it, inspect the producer and schema version. If the value has the wrong type, inspect serialization and normalization. Those branches point to different boundaries. Calling all three an empty-message problem throws away the useful distinction.

## Pick an exception-centered workflow for a failed application operation

Consider Sentry when the primary question is which application operation failed and what context belongs with it. Its event payload documentation is a starting point for reviewing the event you intend to send. During evaluation, require a representative agent failure to retain the attempt identifier and useful error context; a product name cannot establish that your instrumentation supplies either.

The trade-off is scope. Exception context gives the investigator a starting point, while loop duration and total cost require a separate accounting definition. Do retries count toward the same business operation? Are overlapping steps being summed or measured as elapsed time? Resolve those questions before interpreting a dashboard total.

## Pick a wider signal workflow when the timeline crosses services

Consider Datadog when reconstruction spans operational logs and metrics. Its log management documentation offers a starting point for evaluating that workflow. Compare it using the same application-owned sample: can an investigator move from a malformed response alert to the original attempt and then explain the surrounding latency? Require evidence for that path in your own setup.

Consider Grafana with OpenTelemetry when the team wants to choose and assemble the signal pipeline. Grafana's alerting documentation and OpenTelemetry's logs concepts help separate collection from alert evaluation. Evaluate where records live, how identifiers survive transformations, and who maintains notification routing. The integration work belongs in the decision alongside the investigation experience.

Neither choice removes the schema boundary.

A connected telemetry stack can carry the wrong type through every stage.

Infrai uses one key and one bill for one REST API, with no SDK required for direct HTTP access. That reduces credential and invoice coordination while letting a polling worker use its existing HTTP client. The self-describing API covers 295 routes across 20 modules; public discovery requires no key and exposes response schemas to inspect before implementing normalization. Runnable examples are available in 10 languages. Those benefits differ from operating a dedicated investigation interface. Choose by the evidence path your team needs, rather than assuming the benefits are interchangeable.

## Implement the boundary check before calculating totals

The focused example below validates an application-owned normalized response. It has no dependencies or network calls and runs in a TypeScript-capable environment. Every number is a synthetic fixture value, not a measured service result or a quoted price. The four local fields deliberately avoid assuming undocumented provider response properties.

The first fixture is valid and uses a synthetic latency of 240 ms. The second omits latency and supplies cost as a string. The checker reports both problems without manufacturing a zero, and the surrounding attempt identity stays available for investigation. The trade-off is deliberate: reject automatic coercion because an altered value can conceal a producer-contract change.

```ts
type Attempt = {
  loop_id: string;
  step_index: number;
  response: unknown;
};

type Reconstruction = {
  request_id: string;
  error_message: string;
  latency_ms: number;
  cost_usd: number;
};

type Issue = {
  field: string;
  reason: "missing" | "malformed";
};

type Check =
  | { ok: true; value: Reconstruction }
  | { ok: false; issues: Issue[] };

function validate(input: unknown): Check {
  if (typeof input !== "object" || input === null || Array.isArray(input)) {
    return { ok: false, issues: [{ field: "response", reason: "malformed" }] };
  }

  const record = input as Record<string, unknown>;
  const issues: Issue[] = [];
  const rules: [string, (value: unknown) => boolean][] = [
    ["request_id", value => typeof value === "string" && value.trim().length > 0],
    ["error_message", value => typeof value === "string" && value.trim().length > 0],
    ["latency_ms", value => typeof value === "number" && Number.isFinite(value) && value >= 0],
    ["cost_usd", value => typeof value === "number" && Number.isFinite(value) && value >= 0],
  ];

  for (const [field, accepts] of rules) {
    if (!Object.prototype.hasOwnProperty.call(record, field)) {
      issues.push({ field, reason: "missing" });
    } else if (!accepts(record[field])) {
      issues.push({ field, reason: "malformed" });
    }
  }

  if (issues.length > 0) return { ok: false, issues };
  return {
    ok: true,
    value: {
      request_id: record.request_id as string,
      error_message: record.error_message as string,
      latency_ms: record.latency_ms as number,
      cost_usd: record.cost_usd as number,
    },
  };
}

const attempts: Attempt[] = [
  {
    loop_id: "synthetic-risk-review",
    step_index: 1,
    response: {
      request_id: "synthetic-attempt-a",
      error_message: "Synthetic upstream rejection",
      latency_ms: 240,
      cost_usd: 0.002,
    },
  },
  {
    loop_id: "synthetic-risk-review",
    step_index: 2,
    response: {
      request_id: "synthetic-attempt-b",
      error_message: "Synthetic upstream rejection",
      cost_usd: "0.003",
    },
  },
];

for (const attempt of attempts) {
  const result = validate(attempt.response);
  const identity = { loop_id: attempt.loop_id, step_index: attempt.step_index };
  const diagnostic = result.ok
    ? { kind: "validated_failure", ...identity, ...result.value }
    : { kind: "contract_violation", ...identity, issues: result.issues };
  console.log(JSON.stringify(diagnostic));
}
```

The expected distinction is precise: the second record yields a missing issue for latency_ms and a malformed issue for cost_usd. A downstream rule can route contract violations differently from validated failures. This example emits diagnostic records; notification delivery belongs in the surrounding alerting system. A failed validation must not quietly suppress the failure it was meant to explain.

To retrieve actual event evidence, the following companion uses the event-detail operation. Configure BACKEND_ORIGIN to the service's HTTPS API origin, supply ERROR_EVENT_ID, and read the credential from INFRAI_API_KEY. Use the retrieved event's declared schema to build your normalization adapter; don't pass an undocumented envelope directly into the four-field checker. This example deliberately prints only the response structure, not financial payload values. Run it with a TypeScript runner in a Node.js environment that supports fetch.

```ts
async function inspectEvent(): Promise<void> {
  const origin = process.env.BACKEND_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  const eventId = process.env.ERROR_EVENT_ID;
  if (!origin || !key || !eventId) {
    throw new Error("Set BACKEND_ORIGIN, INFRAI_API_KEY, and ERROR_EVENT_ID");
  }
  const url = new URL(`/v1/errors/get/${encodeURIComponent(eventId)}`, origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const dateDelay = header === null ? NaN : Date.parse(header) - Date.now();
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateDelay) ? Math.max(0, dateDelay) : 0;
      await response.body?.cancel();
      const delay = Math.max(serverDelay, 500 * 2 ** attempt);
      let remaining = delay;
      while (remaining > 0) {
        const chunk = Math.min(remaining, 60_000);
        await new Promise(resolve => setTimeout(resolve, chunk));
        remaining -= chunk;
      }
      continue;
    }
    if (!response.ok) {
      throw new Error(`Event lookup failed: HTTP ${response.status}; ${await response.text()}`);
    }
    const payload: unknown = await response.json();
    const fields = typeof payload === "object" && payload !== null && !Array.isArray(payload)
      ? Object.keys(payload)
      : [];
    console.log({ eventId, fields, array: Array.isArray(payload) });
    return;
  }
}

inspectEvent().catch(error => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Preserve the original response separately with access controls and redaction appropriate to financial data. Don't copy unrestricted payloads into a notification for debugging convenience. The normalized diagnostic should point to controlled evidence rather than becoming a second store of sensitive request contents.

Cost accounting needs another rule: a total built from incomplete records is incomplete. Keep a count of rejected or unknown contributions beside it. Per-call latency and loop wall-clock duration also answer different questions, especially when steps overlap. Their sum should not be presented as the time a customer waited.

## Limits that change the choice

Schema validation establishes structure, not truth. A nonempty request identifier can still refer to the wrong attempt. A finite cost can still use the wrong unit. Confirm identity and units against the producer's contract, then verify that the alert points to the matching preserved event.

Treat polling, threshold evaluation, and notification delivery as explicit parts of an application-owned alert workflow. For silent failures such as a scheduled loop that never starts, evaluate a heartbeat tool such as Healthchecks alongside response validation. No response means there is no response schema to check.

Keep this acceptance test narrow: distinguish missing from malformed fields, locate the original attempt, and recognize incomplete latency or cost evidence. Full distributed-trace navigation, source-map decoding, crash symbolication, session replay, export and retention requirements, and deletion obligations need separate evaluation. None should be inferred from the presence of logs or an error-group screen.

## References

- [OpenTelemetry, logs signal concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Sentry, event payloads](https://develop.sentry.dev/sdk/data-model/event-payloads/)
- [Datadog, log management](https://docs.datadoghq.com/logs/)
- [Grafana, alerting documentation](https://grafana.com/docs/grafana/latest/alerting/)
- [Healthchecks, documentation](https://healthchecks.io/docs/)
