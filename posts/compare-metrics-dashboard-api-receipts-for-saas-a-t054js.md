# Compare Metrics Dashboard API Receipts for SaaS App Imports (Beyond Execution Counts)

An e-commerce SaaS app import can consume resources and still leave the catalog untouched. Choosing a metrics dashboard API means deciding which scheduled windows produced a verified result and which charges belong to those windows. A green execution counter is too weak a receipt.

TL;DR: choose a simple metrics ingest-and-query API when a dashboard is the main need and a separate evaluator owns missing-result detection and notification delivery. Compare PostHog, Grafana Cloud, Datadog, and hosted Prometheus by who owns that evaluator and how much evidence the attribution process needs. For a solo SaaS, the useful denominator is verified import outcomes.

Count the receipts.

The design below uses an application-owned outcome ledger. That keeps the accounting rule independent of the dashboard provider, and makes a stalled import visible even when it never emits another metric.

## How should a SaaS app metrics dashboard API account for missing import results?

Start with a scheduled window, created independently of the importer. Otherwise, a job that never starts never creates the record that would reveal its absence. This is the constraint that changes the choice: the dashboard needs an expectation to compare with observed output, while attribution needs a defensible link between an execution and its charges. Neither can be reconstructed from a total success count alone.

For the illustrative fixture here, a window is evaluated 10 minutes after its deadline. There are four expected outcomes: missing evidence, an explicit failure, a verified unchanged feed, and a completed import with catalog updates. Those are proposed application rules, not vendor defaults or production measurements. A verified unchanged feed is a valid result; zero writes without that evidence is not.

Zero needs context.

Keep the accounting identity separate from the outcome. Assign a charge to a window only when the application has that association, even if the window failed. Don't spread unattributed spend across successful imports to make the totals look complete. That shortcut would hide the very waste the dashboard is supposed to expose. Conversely, a charge associated with a failed attempt remains useful evidence: failed work consumed resources too.

The revenue-per-hour lens matters here. A founder trying to ship weekly needs a decision that reduces investigation time, rather than a miniature finance platform. Start with window-level attribution and an explicit unallocated total. Outsource the undifferentiated scheduling and notification work when its responsibilities are clear.

## The smallest implementation is an outcome ledger

This TypeScript example evaluates local evidence and reconciles charges without calling a vendor API. Save it as an `.mts` file and run it with a TypeScript runner. Its types are application contracts, not request or response fields from a monitoring service. The fixture uses relative times and deliberately contains a duplicate result, an unknown charge association, and a verified zero-output run.

```ts
type Outcome =
  | { windowId: string; kind: "failed" }
  | { windowId: string; kind: "unchanged" }
  | { windowId: string; kind: "updated"; writes: number };

type Window = { id: string; deadlineMs: number };
type Charge = { id: string; windowId?: string; microUsd: number };

const minute = 60_000;
const nowMs = 60 * minute;
const graceMs = 10 * minute;
const windows: Window[] = [
  { id: "catalog-a", deadlineMs: 30 * minute },
  { id: "catalog-b", deadlineMs: 30 * minute },
  { id: "catalog-c", deadlineMs: 30 * minute },
  { id: "catalog-d", deadlineMs: 30 * minute }
];
const outcomes: Outcome[] = [
  { windowId: "catalog-b", kind: "failed" },
  { windowId: "catalog-c", kind: "unchanged" },
  { windowId: "catalog-d", kind: "updated", writes: 12 },
  { windowId: "catalog-d", kind: "updated", writes: 12 }
];

// Synthetic accounting units, not service prices or measured charges.
const charges: Charge[] = [
  { id: "charge-1", windowId: "catalog-b", microUsd: 4 },
  { id: "charge-2", windowId: "catalog-d", microUsd: 7 },
  { id: "charge-2", windowId: "catalog-d", microUsd: 7 },
  { id: "charge-3", windowId: "unknown", microUsd: 3 }
];

const byWindow = new Map<string, Outcome>();
const knownWindows = new Set(windows.map(window => window.id));
for (const outcome of outcomes) {
  if (!knownWindows.has(outcome.windowId)) {
    throw new Error("Outcome has no scheduled window");
  }
  if (outcome.kind === "updated" &&
      (!Number.isSafeInteger(outcome.writes) || outcome.writes <= 0)) {
    throw new Error("Updated outcomes require a positive write count");
  }
  const previous = byWindow.get(outcome.windowId);
  if (previous && JSON.stringify(previous) !== JSON.stringify(outcome)) {
    throw new Error("Conflicting terminal outcomes require reconciliation");
  }
  byWindow.set(outcome.windowId, outcome);
}

const chargeIds = new Map<string, Charge>();
const allocated = new Map<string, number>();
let unallocated = 0;
for (const charge of charges) {
  if (!Number.isSafeInteger(charge.microUsd) || charge.microUsd < 0) {
    throw new Error("Charge must use nonnegative integer accounting units");
  }
  const previous = chargeIds.get(charge.id);
  if (previous) {
    if (JSON.stringify(previous) !== JSON.stringify(charge)) {
      throw new Error("Conflicting charge records");
    }
    continue;
  }
  chargeIds.set(charge.id, charge);
  if (charge.windowId && knownWindows.has(charge.windowId)) {
    allocated.set(
      charge.windowId,
      (allocated.get(charge.windowId) ?? 0) + charge.microUsd
    );
  } else {
    unallocated += charge.microUsd;
  }
}

const rows = windows.map(window => {
  const outcome = byWindow.get(window.id);
  const overdue = nowMs >= window.deadlineMs + graceMs;
  return {
    windowId: window.id,
    state: outcome?.kind ?? (overdue ? "missing" : "waiting"),
    needsAttention: outcome?.kind === "failed" || (!outcome && overdue),
    allocatedMicroUsd: allocated.get(window.id) ?? 0
  };
});
console.log(JSON.stringify({ rows, unallocatedMicroUsd: unallocated }, null, 2));
```

The fixture produces two attention conditions: one missing result and one explicit failure. The unchanged feed remains a valid result. The productive import receives its associated charge once, while the unknown association remains unallocated. The numbers are synthetic accounting inputs, not a price comparison.

This implementation stops at a decision record. Production needs durable storage for expected windows, terminal results, charge identities, and notification state. The importer must emit its terminal outcome only after its own completion criteria hold. A unique window identifier alone cannot prevent a retried worker from applying catalog mutations twice; write-side idempotency belongs in the importer.

There is another boundary to preserve. Missing evidence proves that a result was not observed by the deadline. It doesn't establish whether the importer, telemetry delivery, or the evaluator caused the gap. Keep that distinction in the notification text so the first investigation step is useful.

## Compare the options by the work left on the founder's desk

For a metrics dashboard API comparison, the ledger gives each candidate the same acceptance exercise. Show an overdue expected window, distinguish a verified unchanged feed, retain spend associated with failed work, and preserve unallocated charges. Then demonstrate the actual notification path. A screenshot cannot establish these behaviors.

| Option | Decision it should answer in this evaluation | Work to account for before choosing |
| --- | --- | --- |
| PostHog | Does placing import outcomes beside product events help explain downstream customer behavior? | Define the backend outcome contract and prove how an absent expected result reaches an operator. |
| Grafana Cloud | Is a metrics and alerting workflow the right home for the missing-result rule? | Budget instrumentation, query design, and notification-chain validation. |
| Datadog | Does broader application context justify the observability workflow for this import? | Evaluate setup and ongoing configuration against the hours available to a solo operator. |
| Hosted Prometheus | Does the application benefit from the Prometheus instrumentation and query model? | Name the actual host and establish which alert-delivery and storage responsibilities it owns. |

Hosted Prometheus is a category, so treating it as a single product obscures the operational decision. Existing instrumentation can make it attractive. Starting from scratch means the label model and surrounding services become part of the project. Product analytics serves a different investigation: an outcome event can help explain behavior, but a vanished event stream still requires an independently defined expectation.

Infrai provides a single API key, a single bill, and a plain REST API with no SDK to install; the same API contract stays in place when the provider behind a capability changes. This fits the ingest-and-query portion and reduces credential and invoice reconciliation around an import. Its per-call cost, vendor, latency, and request metadata supplies attribution evidence that can be joined to an application-owned window. Treat threshold evaluation and notification routing as external responsibilities, and use a heartbeat service such as Healthchecks for missing-run detection. Log trace identifiers support correlation; use a tracing tool when the investigation needs distributed span trees, and separate tooling for crash symbolication or session replay.

That metadata is a receipt for an API call. It doesn't establish the complete cost of the scheduled import. Worker compute, other services, retries, and unknown associations still need an accounting policy. An evaluator that silently assumes one call equals one successful import would defeat the design regardless of the vendor.

For that ingest-and-query option, this companion `.mts` program retrieves the metrics query response for inspection. Set `INFRAI_API_KEY` and set `INFRAI_BASE_URL` to the versioned API base URL published by discovery, without a trailing slash. It sends no speculative filter fields and leaves the response intact. Keep this read separate from the application ledger above; a metrics response alone cannot supply the expected schedule or prove a terminal business outcome.

```ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

async function main(): Promise<void> {
  const baseURL = required("INFRAI_BASE_URL");
  const apiKey = required("INFRAI_API_KEY");
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(`${baseURL}/metrics/query`, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` }
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateMs) ? dateMs - Date.now() : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, requestedMs, 0);
      await new Promise(resolve => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics query: ${response.status} ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Choose the broader alerting workflow when maintaining an evaluator would crowd out feature delivery. Choose the smaller dashboard boundary when that evaluator already exists or its ownership is an explicit decision. The meaningful trade-off is engineering responsibility, not the number of charts available on day one.

## What I would change at scale

Keep the outcome ledger authoritative and make the dashboard a projection. Move individual window and charge identities into execution records, rather than turning every identifier into a metric label. Prometheus instrumentation guidance warns about high cardinality; a bounded result class is a better aggregation dimension than an ever-growing set of import identifiers.

Then harden the evaluator.

Persist incident state so repeated evaluations of one overdue window do not create fresh notifications. Define how late evidence resolves an incident and how conflicting terminal outcomes are reviewed. The local example rejects conflicts because choosing the last arrival would quietly turn delivery order into accounting policy. At scale, that deserves a deliberate reconciliation process.

Before the next weekly release, run the four fixture outcomes through the chosen dashboard and notification destination. Interrupt result delivery separately from import execution. The acceptance criterion is a useful missing-result notification plus an honest attribution record, including unallocated spend. That is the evidence needed to decide whether outsourcing another part of the workflow buys back shipping time.

## References

The instrumentation guidance informs label design. The vendor documentation is the starting point for verifying each candidate's responsibility boundary against the same fixture.

## Sources

- [Prometheus instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/)
- [PostHog documentation](https://posthog.com/docs)
- [Grafana Cloud documentation](https://grafana.com/docs/grafana-cloud/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
