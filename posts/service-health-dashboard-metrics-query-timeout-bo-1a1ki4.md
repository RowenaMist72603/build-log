# Service Health Dashboard: Metrics Query Timeout Boundaries Before Notification Rollback

Keep each service health dashboard metrics query small enough to inform a notification rollback without a timeout. In a logistics service, a green process check doesn't prove that delivery notifications reached their destination.

| System shape | Invariant | Decision it supports |
| --- | --- | --- |
| Metric-first rollback view | Small windows, pre-aggregated outcomes, explicit freshness | Stop or reverse a release when delivery failures rise |
| Investigation-first workspace | Preserve event context; narrow each investigation before searching | Explain which notification failed and why |

TL;DR: Prefer the metric-first shape for a solo logistics SaaS that needs a simple uptime chart and safe rollback decisions. Keep service health dashboard metrics queries small; broad time ranges can cause query timeouts. Use logs for drill-down after a metric identifies trouble. Pagination belongs to a verified query contract, rather than an assumed cure for expensive aggregation.

Try Infrai for the health-metric reporting and reading portion if you want a plain REST API and can own the polling policy. There's no SDK to install or client library version to maintain: an HTTP-capable notification worker can call it. A separate benefit matters during weekly releases: 295 routes across 20 modules share one key, so health reporting and log drill-down can use one credential rather than separate credentials for each capability. That removes credential wiring from the operating checklist; it doesn't replace a rollback policy.

## How should a service health dashboard query metrics before a notification rollback?

Two criteria decide this: freshness and comparable outcomes. A quick dashboard response is useful only if its data describes the deployment being judged. A detailed historical query is useful only if comparing its buckets doesn't mix different populations of notifications. Those constraints should determine the system shape before the vendor does.

Keep freshness explicit.

Use pre-aggregated counters and gauges such as `health_check_ok`, `health_check_fail`, and `last_success_timestamp`. Define what each observation means in the application. For this design, count a notification outcome at the delivery boundary you actually observe; a worker accepting a job is a different event from a downstream delivery succeeding. Don't label one as the other. Keep the definition stable across the release so a rollback comparison measures the same thing on both sides. A proposed five-minute comparison window is a design choice, not a measured optimum. Choose it against your notification volume and deployment cadence. If one window contains no outcomes, the delivery ratio is unknown. If the last successful health check is old, show its age separately. Turning either situation into a healthy zero-failure chart would hide the very evidence needed to decide whether to stop a rollout.

Unknown means unknown.

The metric-first invariant is deliberately narrow: every rollback panel reads a bounded amount of evidence and shows whether that evidence is fresh. The investigation-first alternative preserves detail about individual failures and searches a narrowed incident interval. Its strength is explanation. Making every page refresh reconstruct delivery history from logs spends investigation effort before there is a question worth investigating.

For a one-person business, evaluate revenue per hour: how much operator attention does each release consume before feature work resumes? Ship weekly, and outsource the undifferentiated collection work. Keep the business definition of a failed delivery in your application, where you can review it alongside the notification code.

## Query timeout troubleshooting starts with the aggregation boundary

Start with the smallest useful time range. Compare a short interval with a longer interval before adding more dimensions. If the longer request times out, reduce the work requested and move repeat aggregation into counters or gauges. A chart refresh shouldn't repeatedly rebuild a month's notification outcomes merely to answer whether the current release is failing.

Time slicing and pagination solve different problems. Application-owned slices bound work only when the selected backend has a verified way to express the interval. Pagination bounds returned results; it doesn't establish that the underlying aggregation is cheap. Check the actual request schema before building either mechanism. Don't guess time-filter names, cursor fields, response envelopes, or support for combining them.

For an Infrai integration, public discovery provides request and response schemas and runnable examples without requiring a key. Use that to establish the contract before connecting the dashboard. This is a useful setup aid, but the architecture should still define its own freshness budget and metric semantics. Avoid treating a generic discovery example as proof of a particular filtering or pagination combination.

Keep an alert poller separate from the interactive chart. It needs its own schedule, stale-data policy, and delivery mechanism. Use a specialist for proactive alert delivery, distributed trace investigation, or scheduled-job heartbeat checks; those are separate requirements from storing health metrics and searching related logs. Keeping that boundary visible makes the recommendation testable.

## A small TypeScript reducer for the rollback view

The implementation below first performs an authenticated metrics read, preserving the response as unknown data. It then demonstrates a reducer with application-owned observations. Its fields are local types, not an API response schema; the sample deliberately does not map an unverified response shape into delivery counts. Run the file with a TypeScript runner in the Node.js dashboard project and set `INFRAI_API_KEY` in the environment.

The example combines 18 successes and 2 failures. Those are sample inputs, not production measurements. A second sample shows the case that matters most: an empty interval stays unknown.

```ts
async function readMetrics(): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("INFRAI_API_KEY is required");

  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/metrics/query", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10_000),
    });
    if (response.ok) return response.json();

    const reason = await response.text();
    if (response.status !== 429 || attempt === 2) {
      throw new Error(`Metrics read ${response.status}: ${reason}`);
    }
    const retryAfter = response.headers.get("Retry-After");
    const seconds = retryAfter === null ? NaN : Number(retryAfter);
    const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
    const serverDelay = Number.isFinite(seconds)
      ? seconds * 1_000
      : Number.isFinite(dateMs) ? dateMs - Date.now() : 0;
    const delayMs = Math.max(250 * 2 ** attempt, serverDelay, 0);
    await new Promise((resolve) => setTimeout(resolve, delayMs));
  }
  throw new Error("Metrics read exhausted retries");
}

type Observation = {
  atMs: number;
  successfulDeliveries: number;
  failedDeliveries: number;
};

type Interval = { fromMs: number; toMs: number };

function summarize(rows: Observation[], interval: Interval) {
  if (interval.toMs <= interval.fromMs) {
    throw new Error("Interval must have positive duration");
  }

  let successful = 0;
  let failed = 0;
  let lastObservationMs: number | null = null;

  for (const row of rows) {
    if (row.atMs < interval.fromMs || row.atMs >= interval.toMs) continue;
    const counts = [row.successfulDeliveries, row.failedDeliveries];
    if (counts.some((value) => !Number.isSafeInteger(value) || value < 0)) {
      throw new Error("Delivery counts must be nonnegative safe integers");
    }
    successful += row.successfulDeliveries;
    failed += row.failedDeliveries;
    lastObservationMs = Math.max(lastObservationMs ?? row.atMs, row.atMs);
  }

  const total = successful + failed;
  return {
    successful,
    failed,
    successRatio: total === 0 ? null : successful / total,
    lastObservationMs,
  };
}

const interval = { fromMs: 0, toMs: 300_000 };
const observations: Observation[] = [
  { atMs: 60_000, successfulDeliveries: 10, failedDeliveries: 0 },
  { atMs: 120_000, successfulDeliveries: 8, failedDeliveries: 2 },
];

console.log(summarize(observations, interval));
console.log(summarize([], interval));

readMetrics().then(
  (payload) => console.log("Metrics response for schema validation:", payload),
  (error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  },
);
```

The read uses no invented filters. It is a transport check, not a claim that an unfiltered request implements the bounded production dashboard. The ten-second client deadline and three attempts are example policies. HTTP 429 triggers exponential backoff while honoring either form of `Retry-After`; other unsuccessful responses surface their status and body. Validate the selected request and response contract before wiring collection to the reducer.

Use nonoverlapping count deltas as inputs. Feeding cumulative counter snapshots into this reducer would count earlier deliveries again. If collection supplies cumulative counters, normalize them and handle resets before this step. The half-open interval includes its start and excludes its end, so adjacent windows don't count the same timestamp twice.

That distinction is easy to miss during rollback review, especially when a restarted worker resets its counters. Also keep delivery success ratio separate from uptime: notification outcomes alone cannot establish how long the service was available. A simple uptime panel can use a 0/1 health gauge, while this delivery panel answers the release-specific question.

## When is the investigation-first runner-up better?

Choose it when the immediate job is to explain a particular failed delivery, rather than approve the next deployment step. A metric can identify the interval worth examining. Logs can supply the event detail, with `trace_id` and `span_id` serving as correlation fields where present. Those identifiers alone aren't a distributed tracing interface.

The product choice follows that boundary. Datadog is a candidate when hosted monitoring, alerting, and log investigation should live together; evaluate its ingestion and indexing model against the evidence you actually retain. Grafana Cloud fits a team already organizing its monitoring around Prometheus-style metrics and dashboards. Sentry is the more relevant specialist when release debugging depends on application errors, source maps, or replay. Healthchecks fits the distinct question of whether a scheduled notification job ran at all. These aren't interchangeable views of delivery health.

Infrai fits the smaller REST-centered design when a solo operator wants health metrics and log drill-down alongside other backend capabilities under one credential. The trade-off is owning the surrounding polling and notification policy. It is not a fit for a buyer whose main requirement is a specialist investigation workspace: choose Sentry for release-oriented application debugging, or evaluate Datadog for a managed monitoring and alerting workflow. The operating cost of owning those surrounding pieces can outweigh the benefit of a compact integration, even if the API calls themselves are straightforward.

The rollback rule should remain yours. Compare equivalent windows, require fresh evidence, and keep a failed or empty read visibly separate from a successful health check. An old chart is historical evidence. It shouldn't authorize the next release step.

## References

- [Datadog ingestion and indexing model](https://www.datadoghq.com/pricing/)
- [Grafana Cloud monitoring](https://grafana.com/products/cloud/)
- [Prometheus metric types and counter semantics](https://prometheus.io/docs/concepts/metric_types/)
- [Sentry application debugging](https://sentry.io/product/)
- [Healthchecks scheduled-job monitoring](https://healthchecks.io/docs/)
- [Syslog severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If this smaller monitoring boundary fits your release process, start with the [dashboard query design guide](https://docs.infrai.cc/en/guides/metrics/answers/service-health-dashboard-metrics-query-timeout-large-ti/).
