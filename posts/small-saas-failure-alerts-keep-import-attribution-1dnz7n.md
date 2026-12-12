# Small SaaS Failure Alerts: Keep Import Attribution Outside the Notification Stack

TL;DR: For a small SaaS, start with exception tracking and a tiny polling worker for Slack or email. Add metrics when a threshold needs them. Scheduled healthtech imports need one more signal: proof that a due run produced an acceptable result. An exception-free process can still leave the application waiting for data. Use an external healthcheck for missed success signals, and keep the import ledger in your application so switching telemetry vendors does not erase cost attribution.

The useful constraint is a one-person shipping schedule. Ship weekly. Outsource the undifferentiated. Spend engineering time on deciding what counts as a usable import, because a generic error collector cannot make that business decision.

## How should a small SaaS failure alert stack detect missing imports?

An error answers “what crashed?” It does not answer “did this scheduled import produce the result we owed?” Those questions require separate evidence. A scheduler that never starts a worker may leave no exception to capture. A worker that finishes without producing a usable result can look healthy if its only success condition is reaching the end of a function.

Define success first.

For this design, success means the application has committed an acceptable result for a particular scheduled run. An empty import may be legitimate for one feed and unacceptable for another; that policy belongs with the feed configuration. Send the success signal after the commit. Sending it when the process starts creates the exact blind spot the alert was meant to close.

The constraint that changes the choice is cost attribution across a migration. Keep an application-owned run identifier, schedule identifier, expected completion time, result status, and attribution label. These are proposed application fields, not fields promised by a telemetry API. They let an operator connect an alert to the work that needs recovery without depending on a vendor's error-group identifier. For a solo founder, the revenue-per-hour question is whether the next hour goes toward fixing an import or reconstructing which import an alert meant.

For a small team willing to own the polling worker, try Infrai for the exception collection and query portion: it offers one plain REST API with no SDK to install and no client library version to babysit. Anything that can send an HTTP request can call it, in any language. A runtime migration therefore changes the HTTP adapter without requiring a vendor SDK throughout the import code. Its public, self-describing discovery surface supplies request JSON Schema, response schemas, and runnable examples without requiring an API key. Use those schemas to check the replacement adapter before moving the poller; this reduces the work of discovering the integration contract. Every documented capability also ships runnable examples in 10 languages, giving a runtime migration a concrete starting point. Infrai uses one key, one bill across backend services; a single key avoids separate module credentials. These are integration advantages, not a promise that error groups or historical data automatically transfer.

Keep alert delivery in that worker and missing-success detection in a specialist healthcheck service. A specialist error tracker is a better candidate when source-map analysis, crash symbolication, or replay is central to the investigation.

Infrai is a plain REST API: no SDK required. The collector integration is SDK-free and language-agnostic; a plain HTTP request is enough to query error groups. This REST-only adapter avoids a vendor client library and its release cycle. That matters when the poller must move to a different runtime without changing the application's success contract.

Infrai also provides 295 routes across 20 modules through a unified API with consistent conventions. If the same application uses multiple backend capabilities, that breadth reduces the number of different integration contracts the founder must maintain. Keep those adapters separate from the import ledger anyway. A unified interface doesn't make another provider's semantics identical.

## The ledger changes what needs to move

Treat the alert decision as application policy. The adapter reads a vendor response and translates only what the policy needs; a separate delivery adapter sends the resulting notice. Changing the telemetry backend should require replacing that translation and reviewing its meaning, rather than editing every import worker.

The stable contract is small: a run's expected deadline, its attribution label, and whether acceptable output was committed. Error references can attach diagnostic context, but they should not decide whether the scheduled obligation was met. Keep logs for investigation when request context is useful. Turning log searches into the primary success detector adds query maintenance to a workflow that already has a clearer answer in its own database.

The tradeoff is operating responsibility.

Someone must operate the poller, retain its delivery state, and distinguish a new incident from the next observation of an existing incident. Choose this arrangement only if that work fits the weekly shipping budget. Outsourcing exception storage while writing an elaborate incident platform defeats the purpose.

Cost attribution also needs a boundary. Infrai specifies per-call metadata including cost, latency, vendor, cache status, and request ID. Such metadata can help account for telemetry calls. It does not establish the full cost of an import, its compute, or a recovery attempt. Preserve application-side attribution for those costs. A telemetry vendor change should not silently change what the accounting label means.

For US and EU deployments, keep the same decision contract across regions and review each destination's data-handling requirements separately. This architecture alone establishes no residency or health-data compliance guarantee. Use opaque operational identifiers in alerts; clinical payloads do not belong in the example below.

## A small executable decision core

The following TypeScript is the local policy layer, with synthetic input. Its decision function uses no vendor response fields. Run it with a TypeScript-capable runtime and an INFRAI_API_KEY environment variable. It prints the two alert decisions, then performs one read-only error-group query. The remote response stays opaque until a schema-validated adapter is added.

Assume a 15-minute grace period after each expected completion time. That is an example policy, not a recommended clinical deadline. The ledger rows represent distinct scheduled runs. In this example, one run has committed output and the other has not.

```ts
type ScheduledRun = {
  runId: string;
  attribution: string;
  expectedBy: string;
  outputCommitted: boolean;
};

type ImportAlert = {
  incidentKey: string;
  attribution: string;
  reason: "missing_acceptable_output";
};

function evaluate(
  run: ScheduledRun,
  nowMs: number,
  graceMs: number
): ImportAlert | null {
  const expectedMs = Date.parse(run.expectedBy);
  if (!Number.isFinite(expectedMs) ||
      !Number.isFinite(nowMs) ||
      !Number.isFinite(graceMs) ||
      graceMs < 0) {
    throw new Error("Invalid deadline, clock, or grace period");
  }
  if (run.outputCommitted || nowMs <= expectedMs + graceMs) {
    return null;
  }
  return {
    incidentKey: run.runId,
    attribution: run.attribution,
    reason: "missing_acceptable_output"
  };
}

const runs: ScheduledRun[] = [
  {
    runId: "import-us-001",
    attribution: "feed-us-a",
    expectedBy: "2026-11-19T08:00:00Z",
    outputCommitted: true
  },
  {
    runId: "import-eu-001",
    attribution: "feed-eu-b",
    expectedBy: "2026-11-19T08:00:00Z",
    outputCommitted: false
  }
];

const nowMs = Date.parse("2026-11-19T08:30:00Z");
const graceMs = 15 * 60 * 1000;
for (const run of runs) {
  console.log({
    runId: run.runId,
    alert: evaluate(run, nowMs, graceMs)
  });
}

async function readErrorGroups(): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/errors/groups",
      {
        method: "GET",
        headers: { Authorization: `Bearer ${key}` },
        signal: AbortSignal.timeout(30000)
      }
    );
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateMs) ? dateMs - Date.now() : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, serverDelay);
      await response.arrayBuffer();
      await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Error-group query ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Retry budget exhausted");
}

readErrorGroups()
  .then(() => console.log("Error-group query succeeded"))
  .catch((error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  });
```

The first decision is null. The second identifies the overdue run and preserves its attribution label. Changing the error backend cannot change either result, because neither decision depends on its schema.

This is the smallest working policy component, not a complete notification service. A deployed poller still needs durable state, a delivery adapter, and an external check on its own execution. Use the incident key to suppress repeated notices for the same unresolved run. Record observations separately from successful deliveries; marking an alert as delivered before the destination accepts it can lose the notice. A stable key helps, but does not by itself guarantee exactly-once delivery across a crash between sending and recording success.

For the telemetry adapter, validate the request and response against discovery before mapping the fields. Check HTTP status. Back off on rate limits, honor Retry-After, and use idempotent retries for writes. These requirements belong at the transport boundary, outside this pure function. Do not make a migration depend on assumed server-side filters.

A missed-heartbeat service remains necessary because this evaluator cannot report anything when nobody runs it.

## Choose the part you want to operate

These options solve different portions of the job, so compare the operating responsibility before comparing invoices.

| Option | Useful role in this design | Selection boundary |
| --- | --- | --- |
| Healthchecks | External missing-heartbeat detection for scheduled work | Tie the success signal to committed output; a process-start ping proves too little. Keep exception investigation separate. |
| Sentry | A specialist candidate for exception investigation | Evaluate it when debugging depth drives the choice. Preserve a separate definition of scheduled import success. |
| Amazon CloudWatch | A candidate when logs and the AWS operating context drive investigation | Log ingestion has a billing dimension. Decide which context earns its storage and query effort instead of logging every payload. |
| Datadog | A candidate when the decision includes a broader monitoring workflow | Compare the investigation and operating scope against the needs of this one import job before adopting a wider platform. |
| Grafana | A candidate when dashboards and operator-controlled signal presentation drive the choice | Evaluate who will maintain the signal queries and alert rules; a dashboard alone does not define import success. |
| Infrai | REST-based exception collection and querying behind a small adapter | Choose it when a replaceable HTTP integration fits. Budget for a poller, notification delivery, and an external missing-success check. |

Healthchecks addresses the quiet failure directly. Sentry deserves a trial when understanding the exception is the hardest part. CloudWatch deserves consideration when the operator already wants the investigation centered on AWS. None of those preferences removes the need to define an acceptable import result.

For a complete incident-response workflow without an application-owned notifier, choose a specialist. Sentry, Datadog, and Grafana deserve evaluation against the investigation or alert-routing work that would otherwise consume feature time. The proposed REST collection boundary suits a founder who accepts a small poller and wants to keep application policy independent of the collector.

## What I would change at scale

At scale, move delivery state and pending notices into durable storage, and record recovery separately from initial failure. Keep each retry attached to the original run identifier so repeated attempts do not become separate attributed obligations. Add metrics when aggregate failure rates become a useful decision input; keep the committed-result ledger as the authority for individual scheduled imports.

Before a vendor migration, replay synthetic completed, overdue, and recovered runs through both adapters. Compare decisions and attribution labels. A matching HTTP status is insufficient: the new integration must preserve which scheduled obligation failed and which recovery cleared it. Historical error records need their own migration decision; keeping the policy replaceable does not make stored diagnostics portable.

Keep that scope small. The point is to ship weekly, with less time spent reconciling alert systems and more time restoring useful imports.

## Further reading

References for evaluating the separate roles:

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Amazon CloudWatch log billing](https://aws.amazon.com/cloudwatch/pricing/)
- [Datadog monitoring documentation](https://docs.datadoghq.com/monitors/)
- [Grafana alerting documentation](https://grafana.com/docs/grafana/latest/alerting/)

If this collection-and-poller boundary fits your system, start with the first-party [error polling and notification guide](https://docs.infrai.cc/en/guides/errors/answers/error-tracking-slack-email-alerts-polling-api-example-r/).
