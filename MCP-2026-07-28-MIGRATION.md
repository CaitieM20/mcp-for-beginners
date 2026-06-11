# Migrating from MCP `2025-11-25` to `2026-07-28`

This guide gives you a one-page overview of what changed between MCP `2025-11-25` and
`2026-07-28`, what to migrate first, and where in this curriculum to find the deeper
explanation.

If you only have five minutes, read sections **1**, **2.1**, **2.4**, and **3**.

---

## 1. The big shift: MCP is now a stateless protocol

In `2025-11-25` and earlier, a client established a session with `initialize` /
`notifications/initialized` and every subsequent request carried an `Mcp-Session-Id`
header that pinned it to one server instance. That session is gone.

In `2026-07-28`, every request is self-contained:

```http
POST /mcp HTTP/1.1
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search",
    "arguments": { "q": "otters" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "my-app", "version": "1.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

Any server instance can answer that request — no sticky routing, no shared session store.

**Curriculum impact:** every example that begins with `initialize` or stores an
`Mcp-Session-Id` between calls needs to change. The new pattern for application-level state
is the **handle pattern**: a server-minted identifier (e.g. `basket_id`) returned from one
tool call and passed back as an argument to the next.

---

## 2. Breaking changes you must act on

### 2.1 No more `initialize` / `notifications/initialized` handshake
- Remove all calls to `initialize` and `notifications/initialized`.
- On every client request, populate `_meta`:
  - `io.modelcontextprotocol/protocolVersion`
  - `io.modelcontextprotocol/clientInfo`
  - `io.modelcontextprotocol/clientCapabilities`
- If you need to discover the server's supported versions and capabilities up front, call
  the new **`server/discover`** RPC (servers **MUST** implement it).
- On HTTP, also send the `MCP-Protocol-Version` header.

### 2.2 `Mcp-Session-Id` header is removed
- Drop all `Mcp-Session-Id` reads and writes.
- Remove any sticky-routing or shared session-store assumptions from your deployment.
- If your server genuinely needs cross-call state, use the **handle pattern** (mint a
  `basket_id`, `browser_id`, etc. and return it from a tool; the model passes it back on
  subsequent calls).

### 2.3 Required Streamable HTTP request headers
Every Streamable HTTP POST **MUST** include:
- `Mcp-Method` — the JSON-RPC method (e.g. `tools/call`)
- `Mcp-Name` — the target name when applicable (e.g. tool name, resource URI)

These let gateways, load balancers, and rate-limiters route and meter traffic without
parsing the body. Servers must reject requests where the header and body disagree.

### 2.4 Server-initiated requests are replaced by MRTR
Servers no longer push `sampling/createMessage`, `elicitation/create`, or `roots/list`
requests at the client. Instead they return an `InputRequiredResult` that names the
inputs they need, and the client retries the original request with `inputResponses`.

```json
{
  "resultType": "inputRequired",
  "inputRequests": {
    "confirm": {
      "method": "elicitation/create",
      "params": {
        "mode": "form",
        "message": "Delete 3 files?",
        "requestedSchema": { "type": "boolean" }
      }
    }
  },
  "requestState": "<opaque server state to echo back>"
}
```

This pattern is **Multi Round-Trip Requests (MRTR)**. The old server-initiated request
flow is no longer supported. See the
[MRTR specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr).

### 2.5 `resources/subscribe`, `resources/unsubscribe`, and the GET endpoint are gone
Replaced by a single `subscriptions/listen` long-lived POST stream. Clients opt in to
specific notification types (`toolsListChanged`, `promptsListChanged`,
`resourcesListChanged`, `resourceSubscriptions`) and the server returns an SSE stream that
delivers only those notifications, tagged with `io.modelcontextprotocol/subscriptionId`.

### 2.6 Removed RPCs
- `ping` — removed.
- `logging/setLevel` — removed. Log level is now per-request via
  `_meta.io.modelcontextprotocol/logLevel`. Servers **MUST NOT** emit
  `notifications/message` for requests that did not include this field.
- `notifications/roots/list_changed` — removed.

### 2.7 Tasks moved out of core into the official `io.modelcontextprotocol/tasks` extension
- `tasks/result` is gone; poll with `tasks/get` instead.
- `tasks/list` is gone (it couldn't be scoped safely without sessions).
- New `tasks/update` lets the client deliver mid-flight input.
- Task creation is server-directed: the client advertises the extension and the server
  decides when a call should run as a task.
- If you shipped against the experimental `2025-11-25` Tasks API, you **must** migrate.

### 2.8 Error code change for missing resources
Resource-not-found is now the standard JSON-RPC `-32602` (Invalid Params) instead of the
MCP-custom `-32002`. If you have client code that matches on the literal `-32002`, update
it.

### 2.9 Tool schemas use full JSON Schema 2020-12
`inputSchema` and `outputSchema` may now use composition (`oneOf`, `anyOf`, `allOf`),
conditionals, and references (`$ref`, `$defs`). `structuredContent` can be any JSON value,
not just an object.

**Important guard rails:**
- Implementations **MUST NOT** auto-dereference network `$ref` URIs.
- Apply bounds to schema depth and validation time to defend against malicious schemas.

---

## 3. Deprecations (still work for ≥ 12 months — migrate when you can)

Under the new
[feature lifecycle policy](https://modelcontextprotocol.io/community/feature-lifecycle),
deprecated features remain in the spec for at least a year before becoming eligible for
removal.

| Feature | Replacement |
|---|---|
| **Roots** | Tool parameters, resource URIs, or server configuration |
| **Sampling** | Direct integration with LLM provider APIs |
| **Logging** | `stderr` for stdio; OpenTelemetry for structured observability |
| **HTTP+SSE transport** | Streamable HTTP |
| `includeContext: "thisServer"` / `"allServers"` | Omit the field or use `"none"` |
| **RFC 7591 Dynamic Client Registration** | Client ID Metadata Documents (CIMD) |

This curriculum still teaches these features but each affected lesson now opens with a
deprecation banner and a pointer to the recommended replacement.

---

## 4. Authorization hardening (HTTP transport)

Six SEPs tighten how MCP clients interact with OAuth 2.0 / OpenID Connect authorization
servers. The most operationally visible changes:

- **Validate `iss` per [RFC 9207](https://www.rfc-editor.org/rfc/rfc9207).** Clients
  **MUST** validate the `iss` parameter on authorization responses against the recorded
  issuer before redeeming the code.
- **Declare `application_type` during DCR.** Avoids the common case where the
  authorization server defaults a CLI or desktop client to `"web"` and rejects its
  localhost redirect URI.
- **Bind credentials to the issuer.** Persist registered credentials keyed by the
  authorization server's `issuer`, do not reuse them across servers, and re-register if a
  resource migrates between authorization servers.
- **Refresh tokens** for OpenID Connect-style servers — request flow is now documented.
- **Scope accumulation** during step-up is clarified.

See the [authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
for the normative details.

---

## 5. New first-class concepts to learn

### 5.1 `server/discover`
A new RPC every server **MUST** implement. Returns supported protocol versions,
capabilities, and identity. Clients **MAY** call it before any other request for up-front
version selection, or use it as a backward-compatibility probe on stdio.

### 5.2 Cacheable list / read results — `ttlMs` and `cacheScope`
`tools/list`, `prompts/list`, `resources/list`, `resources/read`, and
`resources/templates/list` results now carry:
- `ttlMs` — how long the response is fresh (modeled on HTTP `Cache-Control`).
- `cacheScope` — `"public"` (intermediaries may cache) or `"private"`.

Clients can stop polling listChanged streams and cache deterministically. Servers
**SHOULD** return tools in a deterministic order to support cache hits in LLM prompt
caches.

### 5.3 W3C Trace Context in `_meta`
The keys `traceparent`, `tracestate`, and `baggage` are reserved in `_meta` for W3C Trace
Context and Baggage propagation. This lets a single span tree follow a tool call through
the client SDK, the MCP server, and whatever the server calls downstream in any
OpenTelemetry-compatible backend.

### 5.4 Extensions framework
Optional capabilities now live in their own `ext-*` repositories and are negotiated via
the `extensions` map on `ClientCapabilities` and `ServerCapabilities`. Extension IDs are
reverse-DNS strings (e.g. `io.modelcontextprotocol/tasks`,
`io.modelcontextprotocol/ui`). They version independently of the core spec.

### 5.5 MCP Apps — server-rendered UIs
The [MCP Apps extension](https://modelcontextprotocol.io/extensions/apps/overview)
(`io.modelcontextprotocol/ui`) is now a formally-supported extension that lets servers
ship interactive HTML rendered in a sandboxed iframe by the host. UI-initiated actions
go through the same JSON-RPC base protocol as direct tool calls so the audit and consent
path is preserved.

### 5.6 Feature lifecycle policy
Every feature now has an Active → Deprecated → Removed lifecycle with a minimum
twelve-month window between deprecation and the earliest possible removal. Implementers
targeting `2026-07-28` should be able to adopt future revisions without rewriting their
transport or lifecycle code.

### 5.7 Tasks extension (`io.modelcontextprotocol/tasks`)
Long-running work has moved out of the core specification and into the official
[Tasks extension](https://modelcontextprotocol.io/extensions/tasks/overview): *asynchronous
task execution for long-running MCP operations*.

Not every tool call returns instantly. Some operations — CI pipelines, batch processing,
human approvals — take seconds, minutes, or longer. MCP Tasks let servers return a
**durable handle** instead of blocking, so clients can poll for progress, provide input
when needed, and retrieve the final result after reconnecting.

Why a handle instead of just holding the connection open?

- **No long-lived connections.** Many clients and transport intermediaries impose
  timeouts that make blocking impractical beyond a few seconds.
- **Crash resilience.** The `taskId` is a durable handle — if the client disconnects or
  restarts, it can resume polling with the same ID.
- **Progress visibility.** Tasks carry a status enumeration (`working`,
  `input_required`, `completed`, `failed`, `cancelled`) plus optional status messages.
- **Mid-flight interaction.** When a task needs input it moves to `input_required` and
  surfaces the request inside the next `tasks/get` response; the client fulfills it via
  `tasks/update` — no second connection or unsolicited server-to-client message needed.
- **Server-directed.** The server decides per-request whether a given call should run
  as a task. Clients opt in once via `clientCapabilities.extensions` and handle
  whichever result shape arrives — no per-tool warmup or per-request flag.

Lifecycle in `2026-07-28`:

1. **Capability negotiation.** Client includes `io.modelcontextprotocol/tasks` in its
   per-request capabilities; server advertises the same extension via `server/discover`.
2. **Task creation.** In response to a supported `tools/call`, the server returns a
   `CreateTaskResult` (`resultType: "task"`) containing a `taskId`, initial status, TTL,
   and a suggested polling interval. The task is durably created before the response is
   sent.
3. **Polling.** Client calls `tasks/get` with the `taskId`; for terminal states the
   response carries the final `result` or `error`.
4. **Mid-flight input.** If the task moves to `input_required`, the `tasks/get`
   response includes an `inputRequests` map (elicitations or other server requests).
   The client fulfills these via `tasks/update`.
5. **Cancellation.** The client can send `tasks/cancel` at any time. Cancellation is
   cooperative — the server acknowledges intent but is not obligated to stop the work.

Note that `tasks/result` and `tasks/list` are **not** part of the new extension; both
relied on the per-client session that `2026-07-28` removes. If you shipped code against
the experimental `2025-11-25` Tasks API you **must** migrate — remove those call sites,
switch creation to be driven by the server's `CreateTaskResult`, and adopt the
`tasks/get` / `tasks/update` / `tasks/cancel` lifecycle. See step 8 of the
[migration order](#6-a-suggested-migration-order) below for where this fits.

---

## 6. A suggested migration order

> 💡 **If you're building on a Tier-1 SDK**, many of the changes in this section will be
> handled for you. The official Python, TypeScript, C#, Java, Kotlin, Swift, Rust, and Go
> SDKs ship `2026-07-28` support, and most transport-layer concerns
> (`_meta` population, `Mcp-Method`/`Mcp-Name` headers, the MRTR retry loop,
> `subscriptions/listen` plumbing, the Tasks lifecycle, even most of the authorization
> hardening) belong inside the SDK rather than your application code. In practice you
> should: (1) pin to the first SDK release that advertises `2026-07-28`, (2) read that
> SDK's own migration notes, and (3) treat the steps below mostly as a checklist of
> behaviors you may need to opt in to, configure, or remove application-level workarounds
> for. If you implement the protocol yourself (no SDK), work through every step.

If you maintain an existing MCP client or server, this is a low-risk order to apply
changes:

1. **Add `_meta` fields to every outgoing request** (clients). Keep the `initialize` call
   alive for now — modern servers will ignore it.
2. **Implement `server/discover`** (servers).
3. **Stop reading/writing `Mcp-Session-Id`** (both). Move any per-session state into
   server-minted handles passed as tool arguments.
4. **Add `Mcp-Method` and `Mcp-Name` headers** to every Streamable HTTP POST (clients).
5. **Adopt MRTR**: change server-initiated `sampling/createMessage`,
   `elicitation/create`, and `roots/list` calls to return `InputRequiredResult`; have
   clients re-issue with `inputResponses`.
6. **Replace `resources/subscribe` / `resources/unsubscribe`** with `subscriptions/listen`.
7. **Switch logging** to per-request `_meta.io.modelcontextprotocol/logLevel`; remove
   `logging/setLevel`.
8. **Migrate Tasks consumers** to the `io.modelcontextprotocol/tasks` extension and the
   `tasks/get` / `tasks/update` lifecycle.
9. **Update authorization clients** for `iss` validation, `application_type` declaration,
   and issuer-bound credentials.
10. **Add `ttlMs` and `cacheScope`** to every list/read result, and a deterministic
    ordering for `tools/list`.
11. **Annotate deprecated lessons / code paths** (Roots, Sampling, Logging,
    HTTP+SSE transport, RFC 7591 DCR) with the replacement and a removal target.

---

## 7. Where to dive deeper

| Topic | Where in this curriculum |
|---|---|
| Architecture, statelessness, primitives | [`01-CoreConcepts/README.md`](./01-CoreConcepts/README.md) |
| Authorization hardening | [`02-Security/README.md`](./02-Security/README.md) and [`03-GettingStarted/11-simple-auth/README.md`](./03-GettingStarted/11-simple-auth/README.md) |
| Streamable HTTP transport (`Mcp-Method`/`Mcp-Name`, `subscriptions/listen`) | [`03-GettingStarted/06-http-streaming/README.md`](./03-GettingStarted/06-http-streaming/README.md) |
| MRTR (replaces server-initiated requests) | [`03-GettingStarted/14-sampling/README.md`](./03-GettingStarted/14-sampling/README.md) and [`05-AdvancedTopics/mcp-protocol-features/README.md`](./05-AdvancedTopics/mcp-protocol-features/README.md) |
| MCP Apps extension | [`03-GettingStarted/15-mcp-apps/README.md`](./03-GettingStarted/15-mcp-apps/README.md) |
| Scaling without sessions | [`05-AdvancedTopics/mcp-scaling/README.md`](./05-AdvancedTopics/mcp-scaling/README.md) |
| Deployment simplifications | [`03-GettingStarted/09-deployment/README.md`](./03-GettingStarted/09-deployment/README.md) |

## 8. Authoritative references

- Spec: https://modelcontextprotocol.io/specification/2026-07-28
- Changelog: https://modelcontextprotocol.io/specification/2026-07-28/changelog
- Deprecated features registry: https://modelcontextprotocol.io/specification/2026-07-28/deprecated
- Schema (TypeScript source of truth): https://github.com/modelcontextprotocol/specification/blob/main/schema/2026-07-28/schema.ts

---

> **Note on SDK readiness.** Per-language code samples in this curriculum still reflect
> the SDK shapes used for `2025-11-25` and carry a
> *"needs SDK update for 2026-07-28"* banner where the call shape will change. They will
> be refreshed lesson-by-lesson as each SDK ships support.
