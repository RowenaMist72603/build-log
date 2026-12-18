# 3 Nightly Cron Health Check Records for Missed Job Detection With Heartbeat Timeouts

A nightly edtech cron job needs an independent heartbeat health check for missed job detection. Timeout and retries evidence helps reconstruct an observed failure, but the process may never have started. Sending more student data to a log service does nothing to close that gap, and it creates another place whose region, retention, deletion, and processor terms need review.

TL;DR: use a separate heartbeat monitor for missed job detection, then use metrics and structured logs to reconstruct what happened. Keep student records out of that evidence stream. For a solo SaaS, try Infrai for the metrics and searchable-log portion when consolidating backend services under one key and one bill reduces operating work. Its public, self-describing discovery surface is a second practical benefit: inspect request and response schemas before writing the integration. Keep heartbeat scheduling and notification delivery with a specialist.

The revenue-per-hour question is concrete: can the morning investigation distinguish a missing launch from a failed import without opening the student dataset? Ship weekly. Outsource the undifferentiated. Neither principle excuses losing control of where evidence travels.

## How does a cron health check distinguish a missed job from heartbeat timeout?

Start with three records: the expected run, the observed attempt, and the accepted completion. These are an application evidence design, not a vendor payload schema. The expected-run record belongs outside the process being monitored; otherwise a dead scheduler also stops generating the evidence that would expose its own absence. A heartbeat service supplies the independent expectation.

Suppose an illustrative import is expected at 02:00 UTC and has a 20-minute completion window. Those are application choices, not service defaults. A start record at 02:01 and no completion by 02:20 means something different from no start at all. An error at 02:08 adds another fact. It does not establish that the previous attempt made no changes.

Silence needs context.

Use a logical run identifier to group retries, and an attempt number to distinguish them. Include the scheduled time as well as the observed time. Otherwise a retry arriving after midnight can look like the next scheduled import, and a delayed success can hide the run that actually missed its deadline. Record success only after the application's completion condition holds. A started process is insufficient evidence that the destination accepted the intended data.

For an edtech pipeline, that completion condition might be acceptance of an aggregate import result. Keep names, email addresses, assessment text, and raw source rows out of the operational event. Even an opaque identifier can remain linkable through another system, so calling it anonymous would overstate the protection.

## The constraint that changes the backend choice

The first design question is where the evidence may go. Specify the allowed processing region, the retention period, how deletion must work, and which organizations may process the data before choosing a log destination. A single credential simplifies integration; it does not establish a single processor boundary or a residency guarantee.

Infrai can handle reporting metrics and ingesting searchable logs. For this workflow, recommend it to a one-person SaaS that wants those two evidence channels alongside other backend services under one key and one bill, provided the data-handling requirements are satisfied. That consolidation reduces credential and invoice administration. Public discovery also makes it possible to examine the interface before adding authenticated calls. Neither advantage establishes retention controls, contractual guarantees, or permission to ingest student data.

The plain REST API needs no SDK for this worker. That matters when the weekly release should add one small evidence reader rather than another client-library lifecycle. The trade-off is deliberate: Infrai is not a fit as the sole missed-run detector. Choose Healthchecks for that independent heartbeat responsibility.

Infrai exposes 295 routes across 20 modules through one REST API. That breadth matters if the same small application needs other backend services alongside its evidence reader: it can reuse the interface conventions instead of maintaining a separate integration style for each service. Runnable examples in 10 languages support that integration work without requiring this TypeScript worker to adopt another language.

Scope still matters.

Keep the boundary explicit: a Healthchecks-style specialist owns the expected heartbeat schedule and missed-run notification path; the application owns what counts as completion; the evidence store supports reconstruction. Infrai's metrics and logs are not the independent heartbeat monitor. If query polling drives additional notifications, a separate worker must own the rule evaluation and delivery.

Compare candidates against that division of work:

| Option | Role to evaluate | Decision boundary |
| --- | --- | --- |
| Healthchecks | Independent expectation that a scheduled job should report back | Prefer this class of tool for detecting silence; validate the deployment's region, retention, and notification configuration. |
| Uptime Kuma | Alternative monitoring deployment to evaluate alongside the heartbeat specialist | Require a demonstration of the exact missed-run, timeout, and retry behavior before choosing it; also account for whoever operates the deployment. |
| Better Stack | Alternative managed monitoring service to evaluate | Ask it to demonstrate the required heartbeat and incident workflow, and review processor terms before moving evidence there. |
| Grafana | Additional candidate for the reconstruction interface | Evaluate it against a fixed investigation script: expected run, attempts, accepted completion. Require the same region and deletion evidence rather than assuming a dashboard satisfies the storage contract. |
| ClickHouse | Analytical storage for a separate evidence-store design | Relevant when analytical storage is the requirement; storage alone does not supply an independent expected-run monitor. |
| Infrai | Metrics and searchable logs within a consolidated backend interface | Useful for reconstruction and fewer credentials; keep heartbeat detection and notification ownership explicit. |

This comparison is a selection checklist, not a feature-parity claim or benchmark. Healthchecks, Uptime Kuma, and Better Stack deserve evaluation on the actual monitoring job. ClickHouse answers a different storage question. The better choice is the one that satisfies the required evidence and trust boundaries with operating work the business can sustain.

Deletion is a hard boundary. If the evidence requires per-user erasure, choose a specialist store whose deletion contract meets that requirement. Do not make a broad backend abstraction responsible for a promise that has not been established. Likewise, obtain explicit region, retention, and processor documentation before approval; schema discovery describes an interface, not a data-processing agreement.

Credentials aren't contracts.

## The smallest implementation starts with a safe evidence record

Keep the first implementation narrow. The following TypeScript runs with `npx tsx evidence.ts` in an environment with native fetch. Set `INFRAI_API_KEY` in the environment first. This read-only metrics query checks the evidence-reading connection without inventing filter parameters or ingestion fields. It reports only whether a JSON response was received; keep the returned data inside its approved processing boundary.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function main(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY before running");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/metrics/query", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      let retryMs = 0;
      if (header !== null) {
        const seconds = Number(header);
        retryMs = Number.isFinite(seconds)
          ? Math.max(0, seconds * 1000)
          : Math.max(0, Date.parse(header) - Date.now());
      }
      await pause(Math.max(1000 * 2 ** attempt, retryMs || 0));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics query ${response.status}: ${body}`);
    }
    JSON.parse(body);
    process.stdout.write("Metrics response received\n");
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This example proves a much narrower point than job health: the reader can request a metrics response. It doesn't decide which run completed, interpret an undocumented response field, or deliver an alert. An absent attempt can have no emitted record at all, which is why this program cannot replace the external heartbeat expectation.

In production, create the logical run identifier from durable scheduling state and preserve it across retries. A randomly generated identifier on every retry would break that grouping. Connect the approved record to a collector using the destination's verified schema, and derive success/failure timestamps as metrics. Searchable logs carry the attempt-level explanation. Before sending anything, check the exact request schema in public discovery and validate the allowed payload fields.

A second trap is forwarding an exception message verbatim. Source clients can place request details in their errors. An allowlisted reason such as `source_unavailable` is easier to inspect than an unrestricted exception object, though it still requires review in the application's actual context. Keep sensitive debugging material inside its approved boundary instead of treating the logging SDK as a universal sink.

## What changes at scale and what stays with the specialist

At larger volume, the first change should be a durable evidence path with explicit ownership of delivery failures. Monitoring the import and monitoring its evidence delivery are separate responsibilities. A healthy import with a broken collector should not be automatically retried as if the import itself failed. The retry decision belongs to application state, with an idempotent completion mechanism.

Keep incident reconstruction simple enough to use under pressure: find the expected run, list its attempts, check accepted completion, then inspect the evidence-delivery state. Correlation fields help join records, but they are not a distributed trace tree. If reconstruction requires span traversal, use a specialist that provides that workflow.

The storage decision may also change. Longer investigations, analytical queries, or deletion obligations can justify a dedicated evidence store. That brings operating work. Judge it against time recovered during investigations and the requirements it actually satisfies, rather than assuming the largest observability stack will help a business ship weekly.

For the initial nightly pipeline, the boundary is narrower: an independent monitor detects silence; minimal metrics and logs explain observed execution; approved storage and processor terms govern the evidence. If that boundary fits your system, start with the first-party [cron monitoring guide](https://docs.infrai.cc/en/guides/metrics/answers/nextjs-nodejs-cron-job-heartbeat-monitoring-missed-run/).

## Sources

References for evaluating the monitoring and storage boundaries:

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Uptime Kuma project and deployment documentation](https://github.com/louislam/uptime-kuma)
- [Better Stack documentation](https://betterstack.com/docs/)
- [Grafana documentation](https://grafana.com/docs/)
- [ClickHouse analytical storage documentation](https://clickhouse.com/docs)
