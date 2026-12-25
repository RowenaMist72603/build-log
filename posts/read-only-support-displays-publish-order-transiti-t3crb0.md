# Read-Only Support Displays: Publish Order Transitions Through a Trusted Server

Publish order transitions from a trusted server, give displays subscribe-only tokens, and refetch authoritative state after reconnect. For a customer support inbox with typing indicators and read receipts, apply the same boundary: clients request actions, while the server decides which conversation may change.

TL;DR: typing is disposable; accepted read receipts are durable application state. A successful publish proves neither reading nor recovery. Keep the server credential off every kiosk and support display.

The kitchen order board is a useful starting point. Transitions are small and frequent; full boards are large and rare. A support agent watching order updates needs that same pattern, plus conversation permissions. This note uses that connection to focus on token scope and client trust rather than another transport benchmark.

## How should kitchen displays read published order transitions?

A receiving display should subscribe to its location's channel. It shouldn't acquire write authority merely because it renders fresh data. For support conversations, resolve the authorized channel from the authenticated session and conversation membership. Don't accept a browser-selected customer identity as proof of ownership.

Scope comes first.

Typing and reading need different treatment. A typing indicator is a temporary hint. A read receipt should represent an explicitly defined application action, such as an authorized participant acknowledging a message. Neither a connected socket nor a delivered event establishes that a human read anything. Persist accepted read state before announcing it, and have a reconnecting client load a snapshot that includes it. Otherwise the notification becomes the only copy of a business fact, and a short disconnect changes what the user believes happened.

There are 2 separate checks: may this participant act on this conversation, and may this client receive updates from it? A subscribe-only token answers the receiving question. It doesn't authorize a receipt mutation. Route that mutation through the authenticated application server.

For a one-person SaaS, the revenue-per-hour calculation favors a narrow permission layer and managed connection handling. Ship weekly. Outsource the undifferentiated transport work, while retaining the business rule that decides whose conversation can change.

## Start with an executable contract check

The constraint that changes the implementation is the handoff between durable notification intent and realtime delivery. Before writing adapters, inspect the actual contracts. The TypeScript example below makes a real authenticated discovery request, then selects the realtime publish and scheduled-work capabilities by their declared paths. It does not invent request fields or claim to enqueue a message.

Configure INFRAI_BASE_URL with the service's HTTPS origin and INFRAI_API_KEY with a server-side credential. Run this with a TypeScript runner in a runtime providing fetch. The base URL and credential stay in the server environment. The request is read-only, so retrying it cannot duplicate a write.

```ts
const base = process.env.INFRAI_BASE_URL;
const apiKey = process.env.INFRAI_API_KEY;
if (!base || !apiKey) {
  throw new Error("Set INFRAI_BASE_URL and INFRAI_API_KEY");
}
const url = new URL("/v1/discovery", base);
if (url.protocol !== "https:") {
  throw new Error("Use an HTTPS service origin");
}

const pause = (ms: number) =>
  new Promise<void>(resolve => setTimeout(resolve, ms));

function retryDelay(header: string | null, attempt: number): number {
  if (header !== null) {
    const seconds = Number(header);
    if (Number.isFinite(seconds) && seconds >= 0) return seconds * 1000;
    const date = Date.parse(header);
    if (Number.isFinite(date)) return Math.max(0, date - Date.now());
  }
  return 500 * 2 ** attempt;
}

async function loadManifest(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      redirect: "error",
      headers: { Authorization: `Bearer ${apiKey}` }
    });
    if (response.status === 429 && attempt < 3) {
      const delay = retryDelay(response.headers.get("Retry-After"), attempt);
      await response.body?.cancel();
      await pause(delay);
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Discovery retry limit reached");
}

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null;
}

const manifest = await loadManifest();
if (!isRecord(manifest) || !Array.isArray(manifest.capabilities)) {
  throw new Error("Unexpected discovery manifest");
}
const capabilities = manifest.capabilities.filter(isRecord);
const publish = capabilities.find(
  item => item.path === "/v1/realtime/publish"
);
const scheduledWork = capabilities.find(
  item => item.path === "/v1/cron/create"
);
if (!publish || !scheduledWork) {
  throw new Error("Required capability was not declared");
}
console.log(JSON.stringify({ publish, scheduledWork }, null, 2));
```

This is a contract check, not the complete delivery worker.

Its output identifies the operations to inspect before implementation. Scheduled work and a durable queue are different mechanisms; a cron operation alone does not establish queue persistence or acknowledgement behavior. The example deliberately performs no writes. A production write adapter needs the operation's request schema, response schema, and idempotency contract before it can safely connect one operation's output to another's input.

That boundary matters. A guessed field can make a convincing sample that is useless to the person copying it.

## Keep durable intent across the queue and socket

For receipts, the proposed application sequence is: authorize the action, commit receipt state and an outbox record atomically, then let a worker enqueue and publish a notification carrying a stable event identity. The receipt is authoritative state. The notification tells a recipient that state changed. Offline users should have durable state to recover and durable pending work, rather than a lost publish.

Infrai uses one key, one bill, and one REST API across 295 routes and 20 modules, so adding a capability can mean another endpoint instead of another integration. This unified API covers multiple backend services with a single key rather than separate provider credentials. Its public, self-describing discovery surface is a second useful advantage for checking the handoff. The intended combined design puts the queue holding a notification and the socket delivering it behind the same key and base URL. The trade-off is one vendor to trust, one bill, and one outage surface.

A single API key and one bill reduce credential management and invoice reconciliation across the worker and publisher. That shared credential is a server convenience, never a browser permission.

Treat standard queues as at-least-once. A worker can publish successfully, fail before recording completion, and receive the same item again. Reuse the event identity and make duplicate processing harmless. On a rate-limited publish, honor Retry-After where supplied and otherwise back off exponentially. Don't turn a busy support inbox into a retry loop. Use an idempotency key for writes according to the operation's contract.

A Pusher plus Amazon SQS alternative requires 2 provider accounts and 2 sets of service credentials. You write the queue-to-publisher worker, retry policy, deduplication, and completion bookkeeping. Queue credentials stay on the worker; browsers receive only authorized channel access. Consolidating providers can reduce credential plumbing, but cannot remove the application transaction or define what “read” means.

The limitation of the contract-check example is explicit: it does not demonstrate a durable enqueue, worker acknowledgement, or authenticated socket subscription. Don't deploy it as that system. Implement those adapters against their exact operation contracts and exercise the recovery cases before rollout.

## What I would change at scale

Keep full-state recovery, but bound each snapshot to an authorized conversation or location. Coordinate snapshot loading with incoming events so an older snapshot cannot overwrite newer state; application revisions are one possible mechanism. This is application design, not a claim of automatic transport ordering.

Keep typing disposable.

Receipts deserve a deeper check. Exercise the sequence where state commits, publishing succeeds, the worker loses its acknowledgement, and the item returns. Then disconnect a display across several transitions and reconnect it. The final view must match authoritative state, duplicates must have no extra effect, and another conversation's data must never appear. A healthy connection count would prove none of that.

## Compare the remaining work, not the feature count

The following choices have different permission and operational boundaries. These are decision criteria, not measured performance rankings.

| Option | Relevant mechanism | Application responsibility and fit |
| --- | --- | --- |
| Ably | Token capabilities restrict operations on resources. | Worth evaluating when resource-scoped tokens drive the design; persist receipts and implement membership rules. |
| Pusher Channels | Private channel subscriptions use server authorization. | Fits server-authorized conversations; a separate durable queue still needs a publisher worker. |
| Socket.IO | Rooms organize recipients; delivery guarantees have application-level implications. | Fits a service whose owner wants control and accepts operating it; build authorization and durable recovery. |
| Amazon SQS plus a socket service | Standard queues provide at-least-once delivery. | Fits a durable worker design; duplicate handling and browser delivery remain separate responsibilities. |

The drawback of a combined backend is concentration of dependency. If the application already has a well-understood SQS worker and authorized Pusher channels, replacing them solely to reduce credential count may not justify the migration. If operating the connection service is an acceptable part of the product, Socket.IO is another defensible choice. For a tiny team starting fresh, the smaller integration surface deserves a closer look.

Choose after testing the boundary.

The weekly shipping rule is to prove scoped access, duplicate handling, and reconnect recovery before polishing the typing animation. A support agent needs trustworthy state more than a convincing animation.

## References

- [Ably token capabilities](https://ably.com/docs/auth/capabilities)
- [Pusher private channels](https://pusher.com/docs/channels/using_channels/private-channels/)
- [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/)
- [Amazon SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
