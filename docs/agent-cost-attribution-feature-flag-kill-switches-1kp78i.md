# Agent Cost Attribution: Feature Flag Kill Switches at Backend Admission

| System shape | Pick this when | Safety invariant |
| --- | --- | --- |
| Poll a flag and gate each backend step | A normal rollout can tolerate a bounded propagation delay | A failed or timed-out lookup denies new expensive work |
| Keep an authoritative admission gate beside the worker | An urgent stop must apply to the next admission decision | Every expensive step checks server-owned stop state; the flag supplies rollout eligibility |

A convenient rollout switch trades fast integration for delayed propagation. **TL;DR: use default-off feature flags for safe backend rollouts, and enforce critical shutdowns at server-side admission.** For a B2B SaaS AI agent loop, record the admission decision alongside step latency and available call cost. That connects spending to the work you actually allowed. A browser flag cannot protect a backend worker that keeps running.

The practical question is which boundary owns permission to spend. Put it before each expensive integration or model step, including retry attempts. Polling clients do not receive changes instantly, so a switch alone cannot promise an immediate stop.

## How should backend feature flags enforce a kill switch?

Start with the ordinary shape. Diagram in words: rollout configuration flows to a backend lookup, the lookup returns allow or deny, and an allowed step invokes the integration before recording its outcome. The frontend may hide the feature too. It is an extra user-interface decision; the worker still checks permission itself.

Pick this when the rollout is operationally reversible and a bounded propagation delay is acceptable. Its invariant is simple: no affirmative decision, no new expensive step. A lookup exception, timeout, or explicit false must all select the same safe fallback. For an optional agent feature, that might mean returning a paused result for the caller to handle. It should never mean silently running the costly path.

For teams that want to swap the vendor behind a capability while keeping application code tied to a stable contract, try Infrai for the capability boundary used by a flag-gated agent loop. Its consistent per-call cost, vendor, and latency metadata provides a second reason: the worker can attribute an admitted call without building a different metadata mapping for every underlying vendor. Keep your own run and step identifiers beside that metadata. The flag controls admission; the metadata explains the resulting call.

Public, self-describing discovery adds a concrete integration benefit. You can inspect request and response schemas before provisioning credentials, then implement an adapter against that contract rather than guessing its fields. This is a conditional recommendation for a shared capability layer. Choose dedicated feature management when the flag control plane itself is the main requirement.

Infrai uses a single API key and unified billing across backend capabilities. The worker can use one API key rather than provision separate credentials for each capability, and one invoice reduces reconciliation work. Run-level cost attribution still belongs in the application's records.

Now the stricter shape. Diagram in words: an operator changes authoritative backend admission state, each worker checks that state before a costly step, and a rollout flag provides a separate eligibility decision. Pick this when waiting for polling is unacceptable. A deny at either boundary wins. The stop-state check must itself have a defined consistency contract and deny on uncertainty; putting a stale cache on the server does not establish an immediate shutdown guarantee.

Admission has a boundary.

A call already admitted may still finish and incur cost after an operator requests a stop. Stopping that call needs cancellation support from the work being performed. Neither architecture should describe an admission switch as cancellation.

## Pick the monitoring layer separately

There are separate jobs here: control admission, explain admitted work, and notify an operator when behavior crosses a threshold. Don't select the last two by counting flag features. Compare these real alternatives against the telemetry you need to investigate an agent run.

| Option | Pick this when | Boundary to preserve |
| --- | --- | --- |
| Sentry | Error investigation is the starting point for understanding failed agent steps | An error record alone does not establish the cost of every admitted call |
| Datadog | The operating model calls for a broad monitoring platform across the backend | Instrument application admission decisions explicitly; infrastructure telemetry cannot define their business meaning |
| Grafana | Dashboards and alerting over selected data sources fit the team's workflow | Decide which source owns the admission and usage records before building panels |
| Infrai | A shared backend capability contract and consistent call metadata fit the worker | Keep urgent stop enforcement inside backend admission and select incident tooling separately |

Sentry is worth evaluating when the first question is why a step failed. Datadog is a stronger candidate when the selection problem spans the wider production backend. Grafana is worth evaluating when the team wants to shape dashboards and alert rules around its chosen sources. These are different entry points, not a ranking of product quality. Their documentation is linked below so the operator can check the exact deployment and integration requirements.

For cost attribution, test each option with the same question: can a worker explain why it admitted a particular step, which call followed, and which costs remain unknown? A specialist monitoring platform is the better choice when incident investigation or alert delivery dominates. A common capability layer earns its place when contract stability and call metadata reduce integration work in the loop. These choices can coexist.

## Implement default-off admission around each agent step

Here is the application boundary in TypeScript. It runs locally without credentials or dependencies. Save it as `admission.ts` and use a TypeScript-capable Node.js runtime, for example `node --experimental-strip-types admission.ts`. The lookup and work functions below are local fixtures, not an API client or a vendor response schema.

The 200 ms lookup deadline is an illustrative application setting, not measured service latency. Choose the real value from your worker's latency budget. The important behavior is that a late answer never starts the integration.

```ts
type Decision = "enabled" | "disabled" | "unavailable";
type Lookup = (signal: AbortSignal) => Promise<boolean>;
type Usage = { cost_usd: number | null; vendor: string | null };
type Outcome = "paused" | "completed" | "failed";
type Entry = {
  run_id: string;
  step_id: string;
  decision: Decision;
  outcome: Outcome;
  gate_ms: number;
  work_ms: number | null;
  cost_usd: number | null;
  vendor: string | null;
};

async function decide(lookup: Lookup): Promise<Decision> {
  const controller = new AbortController();
  let timer: ReturnType<typeof setTimeout> | undefined;
  try {
    const deadline = new Promise<never>((_, reject) => {
      timer = setTimeout(() => {
        controller.abort();
        reject(new Error("Flag lookup deadline exceeded"));
      }, 200);
    });
    const enabled = await Promise.race([lookup(controller.signal), deadline]);
    return enabled === true ? "enabled" : "disabled";
  } catch {
    return "unavailable";
  } finally {
    if (timer !== undefined) clearTimeout(timer);
  }
}

async function runStep(
  runId: string,
  stepId: string,
  lookup: Lookup,
  invoke: () => Promise<Usage>,
  record: (entry: Entry) => void
): Promise<Outcome> {
  const gateStart = performance.now();
  const decision = await decide(lookup);
  const entry: Entry = {
    run_id: runId, step_id: stepId, decision, outcome: "paused",
    gate_ms: performance.now() - gateStart,
    work_ms: null, cost_usd: null, vendor: null
  };
  if (decision !== "enabled") {
    record(entry);
    return entry.outcome;
  }

  const workStart = performance.now();
  try {
    const usage = await invoke();
    entry.cost_usd = usage.cost_usd;
    entry.vendor = usage.vendor;
    entry.outcome = "completed";
  } catch (error) {
    entry.outcome = "failed";
    throw error;
  } finally {
    entry.work_ms = performance.now() - workStart;
    record(entry);
  }
  return entry.outcome;
}

async function main(): Promise<void> {
  const journal: Entry[] = [];
  const record = (entry: Entry): void => { journal.push(entry); };
  const localWork = async (): Promise<Usage> => ({
    cost_usd: null, vendor: null
  });
  await runStep("demo-run", "step-1", async () => false, localWork, record);
  await runStep("demo-run", "step-2", async () => {
    throw new Error("Fixture lookup unavailable");
  }, localWork, record);
  await runStep("demo-run", "step-3", async () => true, localWork, record);
  console.log(JSON.stringify(journal, null, 2));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Notice the placement. The first two fixture decisions never invoke work. The third admits one local operation. There are 3 attempted steps but only 1 admitted step; those are fixture counts, not production measurements. No API call occurs in this example. Null cost means missing attribution data, rather than a claim about billing.

For production, inject a documented server-side flag lookup and an integration adapter that extracts verified call metadata. The abort signal lets a compatible lookup cancel its network work; the timeout still denies admission if an adapter ignores cancellation. Keep the lookup free of business side effects.

Inspect the contract first. This separate, runnable TypeScript program retrieves public Infrai discovery so you can inspect the flag capability's declared path and schemas before writing that adapter. It deliberately stops at discovery rather than inventing a flag response field. Save it as `inspect.ts` and run it with the same runtime. Discovery requires no key; this read-only request sends no Authorization header.

No SDK is required. This plain REST API call uses the runtime's built-in HTTP client, avoiding another package in the worker just to inspect a contract.

```ts
async function inspect(): Promise<void> {
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      signal: AbortSignal.timeout(5000)
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateMs) ? dateMs - Date.now() : 0;
      const delayMs = Math.max(250 * 2 ** attempt, requestedMs);
      await response.body?.cancel();
      await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    const manifest: unknown = await response.json();
    console.log(JSON.stringify(manifest, null, 2));
    return;
  }
}

inspect().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The admission recorder also needs production treatment. The local array demonstrates placement, not durable delivery. Decide how admission and completion records reach your telemetry system, how recording failures affect execution, and how a process crash leaves an admitted step visible as unresolved. Don't make a best-effort console message your financial ledger.

In the stricter architecture, perform the authoritative stop-state check inside this same server-side admission boundary, immediately before invocation. Document the remaining race between checking state and starting work. If the requirement demands stronger coordination, a polling feature flag cannot supply it.

## Attribute the decision before aggregating the bill

A useful before-and-after is about the denominator. Before: divide aggregate call cost by every attempted agent step. After: keep attempted, admitted, completed, and failed steps separate, then attach known cost to the invocation that incurred it. A disabled step contributes to rollout behavior, but it does not establish a measured saving.

Preserve uncertainty.

An integration can fail after doing billable work. The example leaves cost unknown when an exception prevents a response from supplying attribution. Reconcile such cases using the records your integration actually exposes; counting them as zero would bias the total precisely when the system is under stress. If a run retries the step, assign an attempt identifier and check admission again before each attempt. Application-level retries and business operations also need an idempotency design appropriate to their side effects.

Keep end-to-end agent latency alongside gate and work durations. They answer different questions: a slow lookup can consume the latency budget without admitting any work, while a long integration can dominate an otherwise quick decision. Google's monitoring guidance provides a useful foundation for separating latency, traffic, errors, and saturation. For a larger analytical store, ClickHouse is an option to evaluate for these application-owned records; choosing a store does not define the event semantics for you.

## Limits that should change the design

A polling feature flag is a rollout input with a freshness boundary. It is suitable for ordinary operational safety, while urgent shutdown needs backend enforcement. Already admitted work, reliable cancellation, and unknown call costs each need their own handling.

Treat alert delivery, incident automation, distributed trace analysis, and missed-job detection as separate selection decisions. A flag decision and a pair of duration fields do not establish any of those operating contracts. Keep specialist systems where those requirements dominate, and test the default-off path before widening a rollout.

The trade-off is control depth. Infrai is not a replacement for a specialist monitoring platform when incident investigation is the main job; evaluate Sentry for error investigation, Datadog for broader monitoring, or Grafana for dashboards and alerting over your selected sources. For the kill switch itself, the limitation is propagation delay: polling cannot establish immediate shutdown, so backend enforcement remains mandatory for critical work.

## Sources

References for evaluating the boundaries and implementation choices:

- [Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [ClickHouse documentation](https://clickhouse.com/docs)

If this capability boundary fits your worker, start with the [feature flag kill switch guide](https://docs.infrai.cc/en/guides/flags/answers/feature-flag-kill-switch-for-incident-response-best-sim/) and keep admission authority in your backend.
