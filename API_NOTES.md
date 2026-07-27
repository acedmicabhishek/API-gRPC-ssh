# APIs & REST — From Basics to Hyper-Advanced (10x Dev Notes)

> Every API paradigm with working code, HTTP internals, REST in exhaustive depth, security, lifecycle, scale, and async APIs. Not "what a verb means" but *what goes on the wire, what it costs, how it fails, and how you debug it at 3am*.
>
> **Markers:** 🎯 high-leverage / interview point · ⚠️ production footgun · 🔴 cost or performance blow-up · 📐 number, limit or default worth memorizing
>
> Companion books in this repo: **GRPC_NOTES.md** (gRPC in full) and **SSH_NOTES.md** (SSH in full).

## Contents

1. **The Full Taxonomy of APIs** — every paradigm with server+client code: RPC, JSON-RPC, SOAP, REST, GraphQL, gRPC, tRPC, webhooks, WebSockets, SSE, brokers, OData, binary formats — plus a decision matrix and payload/latency comparison
2. **HTTP Internals for API Builders** — HTTP/1.1 vs 2 vs 3 on the wire, connection management, method semantics, the complete status code table, every header that matters, caching taught properly, URLs and encoding, debugging
3. **REST in Exhaustive Depth** — Fielding's constraints, resource modelling, URI design, idempotency keys, PATCH formats, errors (RFC 9457), pagination, concurrency with ETags, long-running operations, versioning, and a complete worked Orders API
4. **API Security** — every credential scheme, JWT done correctly, OAuth 2.1/OIDC flows, authorization models, the OWASP API Top 10 with vulnerable code and fixes, rate limiting algorithms, CORS/CSRF, a pre-launch checklist
5. **The API Lifecycle** — OpenAPI 3.1 in depth, design-first, codegen, contract testing with Pact, style guides and governance, gateways, SDKs, docs, deprecation and sunset
6. **Reliability & Performance at Scale** — timeout budgets, retries with jitter, circuit breakers, backpressure, the full caching stack, load testing, SLOs, observability, multi-region, an on-call runbook
7. **Asynchronous & Event-Driven APIs** — webhooks end to end (sender and receiver), SSE, WebSockets, brokers, event-driven patterns, the outbox pattern, schema registries, AsyncAPI, real-time at scale
8. **Appendix** — gap coverage, status code and header reference, decision tables, the RFC index, troubleshooting index, interview rapid-fire, a 90-day plan

---

## 1. The Full Taxonomy of APIs — Every Paradigm, With Code

### 1.1 "API" is four different things, and conflating them is why designs go wrong

An API is a **contract that hides an implementation behind names and types**. The interesting variable is *what sits between the caller and the callee* — because that gap determines everything about cost, failure and versioning.

**Level 1 — library/SDK API.** Caller and callee share an address space. A call is a `CALL` instruction: ~1–5 ns, no serialization, no partial failure. If the callee panics, you panic with it.

```python
# In-process. Failure is total and synchronous. There is no "timeout".
from decimal import Decimal
total = Order(items=[...]).total()   # ~100 ns; a stack frame, not a packet
```

📐 Rough latency ladder to memorize: L1 cache ~1 ns · function call ~2 ns · mutex uncontended ~20 ns · syscall ~100–500 ns · same-DC RPC ~0.2–1 ms · cross-region RPC ~50–150 ms · disk seek (SSD) ~100 µs. Each rung is a different engineering discipline.

**Level 2 — OS / system-call API.** A ring transition. The kernel is a different trust domain, so arguments are copied and validated. This is where errors first become *values* instead of exceptions — `errno`. The ABI (register/stack layout, struct packing) is a separate, stricter contract than the API; Linux famously never breaks the syscall ABI.

```bash
# The wire format of a syscall, observed. (Linux; macOS: sudo dtruss -f)
$ strace -e trace=openat,read,write -f ./order-importer
openat(AT_FDCWD, "/var/spool/orders/850.edi", O_RDONLY|O_CLOEXEC) = 3
read(3, "ISA*00*          *00*  ...", 65536) = 4820
write(1, "imported 42 orders\n", 19)        = 19
```

🎯 `EINTR`, `EAGAIN` and short reads are the first "distributed systems" bugs most engineers ever meet. `read()` returning fewer bytes than asked is not an error — it is the same class of problem as a truncated HTTP body.

**Level 3 — hardware / firmware API.** Memory-mapped registers, ring buffers, doorbells, interrupts. NVMe submission/completion queues and a NIC's descriptor rings are APIs; so is an ISA. Their "serialization format" is struct layout, and their versioning story is capability bits.

**Level 4 — remote / network API.** Caller and callee are separated by a network they do not control. Now you inherit: partial failure, unbounded latency, reordering, duplication, independent deployment, independent *versioning*, and an untrusted caller. Everything from §1.3 onward is about this level.

⚠️ The single most common architectural error is designing a Level-4 API with Level-1 instincts: chatty fine-grained methods, shared mutable objects, exceptions as control flow, and no idempotency. The network is not a slower function call. It is a different computational model.

For the rest of this book, **API means network API** unless stated otherwise.

### 1.2 The axes that actually classify a network API

| Axis | Poles | What it decides |
|---|---|---|
| Interaction shape | request–response ↔ event-driven | Who initiates; whether the producer knows the consumer |
| Timing | synchronous ↔ asynchronous | Whether the caller blocks on the result; whether you need correlation IDs |
| Modelling | resource-oriented (REST) ↔ function-oriented (RPC) ↔ query-oriented (GraphQL/OData) | Cacheability, coupling, and how the client asks for *shape* |
| Encoding | text (JSON/XML) ↔ binary (Protobuf/Avro/Cap'n Proto) | Debuggability vs bytes-on-wire and CPU |
| Schema | schema-first ↔ schema-optional ↔ schemaless | Whether breakage is caught at build time or at 3am |
| Connection | stateless (HTTP) ↔ connection-oriented (WebSocket, Kafka, AMQP) | Load balancing, deploy/drain, fan-out cost, sticky state |
| Cardinality | 1:1 ↔ 1:N (pub/sub) ↔ N:1 (ingest) | Whether a broker is mandatory |
| Audience | public ↔ partner ↔ private/internal | Versioning rigidity, auth model, rate limiting, documentation cost |

🎯 The audience axis dominates in practice. A **public** API's contract is effectively immutable (you cannot make millions of unknown clients redeploy); a **private** API's contract can change on Tuesday. Teams that apply public-API discipline internally burn years; teams that apply internal looseness to a public API burn trust. Partner APIs sit in the middle: few enough clients to email, too many to break silently.

📐 Blast-radius heuristic: private ≤ 1 deploy unit, partner ≤ ~10² known consumers with contracts, public = unbounded and anonymous. Version policy should be chosen from that number, not from taste.

### 1.3 RPC: the idea, the lineage, and the original sin

**Core idea:** make a remote call look like a local one. A *stub* on the client marshals arguments, ships them, a *skeleton* on the server unmarshals and dispatches, the return value comes back.

The line: **Sun RPC / ONC RPC** (RFC 1057 → RFC 1831 → RFC 5531) with XDR encoding (RFC 4506) — this is what NFS runs on, and `rpcgen` generated C stubs from a `.x` IDL in 1988. Then **CORBA** (OMG, 1991): IDL, ORBs, IIOP/GIOP on the wire, language-neutral, committee-designed, and eventually crushed by its own interoperability matrix. **DCOM** (Microsoft, 1996) over DCE RPC: excellent on a Windows LAN, hostile to firewalls. **Java RMI** (JDK 1.1, 1997) over JRMP: beautifully transparent, and it shipped Java serialization into the network — an attack surface we are still patching 25 years later. Then **XML-RPC** (1998) → **SOAP** (2000/2003) → REST's dominance → **gRPC** (2015) → **tRPC/Connect** (2020s). RPC never died; it just changed encodings.

**The original sin.** Transparency is a lie. L. Peter Deutsch (with James Gosling adding the eighth) enumerated the *Fallacies of Distributed Computing*:

1. The network is reliable. 2. Latency is zero. 3. Bandwidth is infinite. 4. The network is secure. 5. Topology doesn't change. 6. There is one administrator. 7. Transport cost is zero. 8. The network is homogeneous.

⚠️ Every RPC framework that hides the network re-teaches these fallacies to a new generation. Concretely, a local call cannot return "maybe" — a remote call can, and *always* can:

```
client sends REQUEST ──► server executes ──► response LOST
client times out. Did the charge happen? You cannot know. You must design for it.
```

🎯 The interview answer: **at-most-once, at-least-once, exactly-once**. Networks give you at-least-once cheaply and at-most-once cheaply; "exactly-once" is only ever *effectively-once* = at-least-once delivery + idempotent handling (an idempotency key, a dedup table, or a monotonic sequence). No protocol gives it to you for free — not Kafka's transactions, not `Idempotency-Key`, not XA. They just move where you keep the dedup state.

Good modern RPC does the opposite of hiding: explicit deadlines, explicit cancellation, explicit retryability, explicit error taxonomy.

### 1.4 XML-RPC — the minimum viable RPC over HTTP

Dave Winer, 1998. One method per POST, XML body, no schema, no namespaces, seven types.

```http
POST /rpc HTTP/1.1
Host: orders.internal
Content-Type: text/xml
Content-Length: 213

<?xml version="1.0"?>
<methodCall>
  <methodName>orders.cancel</methodName>
  <params>
    <param><value><string>ord_01HZX3QK7M9YB4T2</string></value></param>
    <param><value><boolean>1</boolean></value></param>
  </params>
</methodCall>
```

```http
HTTP/1.1 200 OK
Content-Type: text/xml

<?xml version="1.0"?>
<methodResponse><fault><value><struct>
  <member><name>faultCode</name><value><int>409</int></value></member>
  <member><name>faultString</name><value><string>order already shipped</string></value></member>
</struct></value></fault></methodResponse>
```

⚠️ Note the fault returns **HTTP 200**. Tunnelling application errors through a success status is the defining RPC-over-HTTP anti-pattern: every proxy, CDN, load balancer, retry policy and alerting rule downstream now believes you are healthy. It is still shipped in WordPress (`xmlrpc.php`), Odoo, Supervisor and pip's legacy PyPI interface.

### 1.5 JSON-RPC 2.0 — small, sharp, still everywhere

The 2010 spec is ~4 pages and transport-agnostic (HTTP, WebSocket, stdio, TCP). It is the wire protocol of Ethereum nodes, the Language Server Protocol, the Debug Adapter Protocol, and **MCP** (§1.16).

Three message shapes: **request** (has `id`), **notification** (no `id` — no response, ever), **response** (`result` XOR `error`). Batch = a JSON array.

📐 Reserved error codes: `-32700` parse error · `-32600` invalid request · `-32601` method not found · `-32602` invalid params · `-32603` internal error · `-32000..-32099` reserved for implementation-defined server errors. Everything else is yours.

```ts
// server.ts — Fastify. One endpoint, method dispatch, batching, notifications.
import Fastify from 'fastify';
type Req = { jsonrpc: '2.0'; method: string; params?: unknown; id?: string | number | null };
const err = (code: number, message: string, data?: unknown) => ({ code, message, data });

const methods: Record<string, (p: any) => Promise<unknown>> = {
  async 'order.get'({ orderId }) {
    const o = await db.orders.find(orderId);
    if (!o) throw err(-32001, 'order not found', { orderId });   // -32000..-32099 = yours
    return o;
  },
  async 'order.cancel'({ orderId, reason }) { return db.orders.cancel(orderId, reason); }, // idempotent
  async 'telemetry.record'(p) { metrics.push(p); return null; },  // called as a notification
};

const handle = async (r: Req) => {
  const notif = !('id' in r);                 // 🎯 notifications NEVER get a response, even on error
  try {
    if (r.jsonrpc !== '2.0' || typeof r.method !== 'string')
      return notif ? null : { jsonrpc: '2.0', id: r.id ?? null, error: err(-32600, 'Invalid Request') };
    const fn = methods[r.method];
    if (!fn) return notif ? null : { jsonrpc: '2.0', id: r.id, error: err(-32601, 'Method not found') };
    const result = await fn(r.params ?? {});
    return notif ? null : { jsonrpc: '2.0', id: r.id, result };
  } catch (e: any) {
    return notif ? null : { jsonrpc: '2.0', id: r.id, error: typeof e?.code === 'number' ? e : err(-32603, 'Internal error') };
  }
};

Fastify().post('/rpc', async (req, reply) => {
  const b = req.body as Req | Req[];
  const out = Array.isArray(b) ? (await Promise.all(b.map(handle))).filter(Boolean) : await handle(b);
  const empty = out === null || (Array.isArray(out) && out.length === 0);
  return empty ? reply.code(204).send() : reply.send(out);   // all-notification batch → no body
}).listen({ port: 8080 });
```

```bash
# Batch: two calls + one notification. Note the single HTTP round trip.
curl -sS localhost:8080/rpc -H 'content-type: application/json' -d '[
  {"jsonrpc":"2.0","id":1,"method":"order.get","params":{"orderId":"ord_01HZX3QK7M9YB4T2"}},
  {"jsonrpc":"2.0","id":2,"method":"order.get","params":{"orderId":"ord_MISSING"}},
  {"jsonrpc":"2.0","method":"telemetry.record","params":{"event":"batch_probe"}}
]'
[{"jsonrpc":"2.0","id":1,"result":{"orderId":"ord_01HZX3QK7M9YB4T2","status":"PAID","totalMinor":17370}},
 {"jsonrpc":"2.0","id":2,"error":{"code":-32001,"message":"order not found","data":{"orderId":"ord_MISSING"}}}]
```

🎯 Responses in a batch **may be returned in any order** — the client must correlate by `id`, not position. This is the single most common JSON-RPC client bug.

⚠️ Batching plus HTTP is a DoS amplifier: one request, N unbounded units of work, one connection held open. Cap batch size (📐 50–100 is a sane default) and apply per-*call* rate limiting, not per-request. This is exactly why Ethereum JSON-RPC providers meter in "compute units", not requests.

🔴 A JSON-RPC batch is opaque to every HTTP cache, WAF and per-route metric you own. You trade one round trip for total loss of infrastructure observability. On HTTP/2 or HTTP/3, where concurrent streams are cheap (see section 2), the round-trip saving is often near zero — measure before you batch.

### 1.6 SOAP and WS-* — what the enterprise got right

SOAP 1.1 (W3C Note, 2000) / **SOAP 1.2** (W3C Recommendation, 2003) is an XML envelope: `Header` (out-of-band, extensible, with `mustUnderstand`) plus `Body` (payload or `Fault`). WSDL 1.1 describes the interface; XSD describes the types; WS-* layers security, addressing, reliability and transactions on top of the header.

```http
POST /OrderService HTTP/1.1
Host: esb.bank.example
Content-Type: application/soap+xml; charset=utf-8; action="urn:orders:Cancel"
Content-Length: 1042
```
```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd"
                   soap:mustUnderstand="true">
      <wsse:BinarySecurityToken ValueType="...#X509v3">MIIC8jCCAdqgAw...</wsse:BinarySecurityToken>
      <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#"><!-- signs Body + Timestamp --></ds:Signature>
    </wsse:Security>
    <wsa:MessageID xmlns:wsa="http://www.w3.org/2005/08/addressing">urn:uuid:6f1c...</wsa:MessageID>
  </soap:Header>
  <soap:Body>
    <ord:CancelOrder xmlns:ord="urn:shop:orders:1">
      <ord:orderId>ord_01HZX3QK7M9YB4T2</ord:orderId><ord:reason>CUSTOMER_REQUEST</ord:reason>
    </ord:CancelOrder>
  </soap:Body>
</soap:Envelope>
```

```xml
<!-- Fault: HTTP status IS 500 in SOAP 1.2 for faults — better than XML-RPC's 200 -->
<soap:Body><soap:Fault>
  <soap:Code><soap:Value>soap:Sender</soap:Value>
    <soap:Subcode><soap:Value>ord:OrderAlreadyShipped</soap:Value></soap:Subcode></soap:Code>
  <soap:Reason><soap:Text xml:lang="en">Order already shipped</soap:Text></soap:Reason>
  <soap:Detail><ord:shippedAt>2026-03-13T18:02:11Z</ord:shippedAt></soap:Detail>
</soap:Fault></soap:Body>
```

```xml
<!-- WSDL 1.1, the part that matters: operation → messages → types, machine-readable -->
<portType name="OrderPort">
  <operation name="Cancel">
    <input  message="tns:CancelRequest"/>
    <output message="tns:CancelResponse"/>
    <fault name="OrderAlreadyShipped" message="tns:ShippedFault"/>
  </operation>
</portType>
```

📐 SOAP 1.1 uses `Content-Type: text/xml` plus a separate `SOAPAction:` header; SOAP 1.2 uses `application/soap+xml` with an `action` **parameter**. Getting this wrong is the classic "server returns 415 and no useful message" outage.

**What it got right, honestly:** (a) a *typed, machine-readable, faultable* contract, generated in both directions, decades before OpenAPI; (b) **WS-Security** — message-level signing and encryption that survives intermediaries, which TLS cannot do (TLS protects the hop, not the message); (c) declared, named faults in the contract; (d) transport independence (the same envelope over HTTP, JMS, SMTP); (e) MTOM/XOP for binary attachments without base64 bloat.

**What it gave up:** human readability, cacheability, browser reachability, and sanity. The WS-* stack (WS-Addressing, WS-Policy, WS-ReliableMessaging, WS-AtomicTransaction, WS-Trust, WS-Federation) produced an N×M interop nightmare that WS-I Basic Profile only partly tamed. XML namespaces + XSD + canonicalization for signatures is a genuine PhD.

⚠️ It persists in banking (SWIFT gateways, ISO 20022 rails, core-banking adapters), government (national ID, tax, customs), telecom (OSS/BSS), healthcare, and insurance because: the contracts are legally referenced, message-level signatures are audit requirements, the code is generated and works, and nobody gets promoted for rewriting a settlement gateway. Expect to meet it. Learn to read a WSDL.

### 1.7 REST — introduced here, dissected in section 3

Resources identified by URIs, manipulated with uniform HTTP methods, self-descriptive messages, and (in Fielding's 2000 dissertation) hypermedia as the engine of application state.

```go
// Go + chi. Resource-oriented: the noun is in the path, the verb is the method.
r := chi.NewRouter()
r.Get("/v1/orders/{orderID}", func(w http.ResponseWriter, req *http.Request) {
    o, err := store.Get(req.Context(), chi.URLParam(req, "orderID"))
    if errors.Is(err, ErrNotFound) {
        w.Header().Set("Content-Type", "application/problem+json") // RFC 9457
        w.WriteHeader(http.StatusNotFound)
        json.NewEncoder(w).Encode(map[string]any{
            "type": "https://api.shop.example/errors/order-not-found",
            "title": "Order not found", "status": 404, "instance": req.URL.Path})
        return
    }
    w.Header().Set("ETag", o.ETag)                            // enables conditional GET
    w.Header().Set("Cache-Control", "private, max-age=30")
    json.NewEncoder(w).Encode(o)
})
r.Post("/v1/orders/{orderID}/cancellation", cancelHandler)    // 🎯 model the *action* as a resource
```

🎯 The RPC-vs-REST tell: RPC puts the verb in the payload (`{"method":"order.cancel"}`), REST puts it in the HTTP method and models state transitions as resources. The practical payoff is not philosophical — it is that **intermediaries understand REST**: caches, CDNs, retry policies, `ETag`/`If-None-Match`, `429`, per-route metrics all work because the semantics are in the envelope, not the body. That is REST's real superpower (section 3).

### 1.8 GraphQL — introduced only

One endpoint (`POST /graphql`), a client-specified query tree, a typed schema (SDL), and a response shaped exactly like the query.

```graphql
query OrderDetail($id: ID!) {
  order(id: $id) { id status totalMinor
    items { sku qty unitPriceMinor }
    customer { email loyaltyTier } }
}
```
```json
{"data":{"order":{"id":"ord_01HZX3QK7M9YB4T2","status":"PAID","totalMinor":17370,
 "items":[{"sku":"SKU-44821","qty":1,"unitPriceMinor":12900}],
 "customer":{"email":"e@example.com","loyaltyTier":"GOLD"}}}}
```

**Honest positioning:** GraphQL solves *client-driven shape* — it is a genuine win when many heterogeneous clients (iOS, Android, web, partner) need different projections of a graph that would otherwise require dozens of bespoke REST endpoints, and it kills over-fetch on slow mobile links. You pay for it with: HTTP caching largely destroyed (POST, one URL — you rebuild caching in Apollo/persisted queries/CDN-with-GET), N+1 resolvers unless you dataloader everything, authorization that must be enforced per-field rather than per-route, complexity/depth limiting as a mandatory DoS control, and errors returned with HTTP 200 by default. The October 2021 spec edition is the ratified one; `@defer`/`@stream` remain draft. There is a separate book for it — do not go deeper here.

### 1.9 gRPC / Protocol Buffers — introduced only

```proto
syntax = "proto3";
package shop.orders.v1;
service Orders {
  rpc GetOrder    (GetOrderRequest)    returns (Order);
  rpc WatchOrders (WatchOrdersRequest) returns (stream OrderEvent);   // server streaming
}
message Order { string order_id = 1; Status status = 2; int64 total_minor = 3; repeated Item items = 4; }
```

```
:method POST · :scheme https · :path /shop.orders.v1.Orders/GetOrder
content-type: application/grpc+proto · grpc-timeout: 250m · te: trailers
DATA: [0x00][00 00 00 1a][ ...26 bytes of protobuf... ]     # 1-byte compressed flag + 4-byte BE length
HEADERS (trailers): grpc-status: 0
```

📐 gRPC status codes are its own enum (0 OK, 4 DEADLINE_EXCEEDED, 5 NOT_FOUND, 8 RESOURCE_EXHAUSTED, 14 UNAVAILABLE) delivered in **HTTP/2 trailers** — which is precisely why browsers cannot speak native gRPC (the Fetch API cannot read trailers). Hence **gRPC-Web** (needs an Envoy/proxy translation and has no client streaming) and **Connect** (Buf, 2022): a protocol that speaks plain HTTP/1.1 + JSON *or* gRPC on the same handler, callable with `curl`. In 2024–2026 Connect is the pragmatic default for new browser-facing typed RPC; native gRPC remains the default for service-to-service. Separate book — stop here.

### 1.10 tRPC and type-safe RPC over HTTP for TypeScript

The insight: if client and server share a TypeScript build, you do not need an IDL *or* codegen — the compiler already has the schema. tRPC (v11) exports the router's **type** only; nothing is generated, nothing ships at runtime.

```ts
// server/router.ts
import { initTRPC, TRPCError } from '@trpc/server';
import { z } from 'zod';
const t = initTRPC.context<{ userId?: string }>().create();
const authed = t.procedure.use(({ ctx, next }) => {
  if (!ctx.userId) throw new TRPCError({ code: 'UNAUTHORIZED' });
  return next({ ctx: { userId: ctx.userId } });
});
export const appRouter = t.router({
  order: t.router({
    byId: authed.input(z.object({ orderId: z.string().startsWith('ord_') }))
      .query(({ input, ctx }) => db.orders.findForUser(input.orderId, ctx.userId)),
    cancel: authed.input(z.object({ orderId: z.string(), reason: z.enum(['CUSTOMER_REQUEST','FRAUD']) }))
      .mutation(({ input }) => db.orders.cancel(input.orderId, input.reason)),
  }),
});
export type AppRouter = typeof appRouter;   // 🎯 the ONLY thing the client imports
```
```ts
// client.ts — full inference, zero generated code, refactors caught by tsc
import { createTRPCClient, httpBatchLink } from '@trpc/client';
import type { AppRouter } from '../server/router';
const api = createTRPCClient<AppRouter>({ links: [httpBatchLink({ url: '/trpc' })] });
const order = await api.order.byId.query({ orderId: 'ord_01HZX3QK7M9YB4T2' }); // typed Order
await api.order.cancel.mutate({ orderId: order.id, reason: 'CUSTOMER_REQUEST' });
```
```http
GET /trpc/order.byId,order.list?batch=1&input=%7B%220%22%3A%7B%22orderId%22%3A%22ord_01H%22%7D%7D HTTP/1.1
```

⚠️ Hard constraints: **one TypeScript build across client and server** (monorepo, or a published types package), and no non-TS consumers. The moment a Python data team or an Android app needs the same API, you need a real IDL. Also: the batched GET URL is where your `orderId`s go into access logs — audit that.

The neighbourhood: **ts-rest** and **Hono RPC** (contract-first, still inference-based), **oRPC**, **Encore.ts**, **Elysia Eden**, and framework-level RPC like React Server Actions. All make the same trade: extreme DX inside one language, zero interoperability outside it.

### 1.11 The asynchronous family — introduced (section 7 is the deep dive)

| Mechanism | Direction | Transport | Reconnect story | Typical use |
|---|---|---|---|---|
| Webhook | server → your server | HTTP POST | vendor retries with backoff; you must be idempotent | Stripe/GitHub events, partner integration |
| Long polling | client pulls, blocks | HTTP/1.1 (RFC 6202) | trivial (just re-request) | legacy chat, lowest-common-denominator |
| HTTP streaming (chunked / NDJSON) | server → client | HTTP | manual | LLM token streams, log tails, exports |
| SSE | server → client | HTTP, `text/event-stream` | **built in**: auto-retry + `Last-Event-ID` | dashboards, notifications, agent output |
| WebSocket | bidirectional | RFC 6455 upgrade (RFC 8441 over H2) | you build it | collaborative editing, games, trading |

```
POST /webhooks/payments HTTP/1.1        ← reverse API: THEY call YOU
webhook-id: msg_2aQ8x...                ← Standard Webhooks: dedup key
webhook-timestamp: 1773480067           ← reject if |now - ts| > 5 min (replay defence)
webhook-signature: v1,K5oT9c...         ← HMAC-SHA256 over "{id}.{ts}.{body}", RAW body
```
🎯 Verify the signature over the **raw byte body**, before any JSON parsing or body-parser middleware rewrites it. This is the #1 webhook security bug in the wild.

```python
# FastAPI SSE — note the field names; they are from the HTML Living Standard, not an RFC
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
app = FastAPI()

async def order_events(last_id: str | None):
    async for ev in bus.subscribe("orders", after=last_id):
        yield f"id: {ev.seq}\nevent: order.status_changed\ndata: {ev.json()}\n\n"

@app.get("/v1/orders/stream")
async def stream(request):
    return StreamingResponse(order_events(request.headers.get("last-event-id")),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-store", "X-Accel-Buffering": "no"})  # ⚠️ nginx buffers SSE by default
```
```
HTTP/1.1 200 OK
Content-Type: text/event-stream

id: 8841
event: order.status_changed
data: {"orderId":"ord_01HZX3QK7M9YB4T2","status":"SHIPPED"}

: keep-alive comment every 15s so proxies don't reap the connection
```
📐 Over HTTP/1.1 browsers allow only **6 connections per origin** — a second SSE tab can deadlock your app. Over HTTP/2 they multiplex on one connection (📐 default `SETTINGS_MAX_CONCURRENT_STREAMS` is typically 100–128). This alone is a reason to serve SSE over H2/H3.

```
GET /ws HTTP/1.1                     |  HTTP/1.1 101 Switching Protocols
Upgrade: websocket                   |  Upgrade: websocket
Connection: Upgrade                  |  Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==  |  Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Version: 13            |  (SHA1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11") base64)
```
⚠️ WebSockets are connection-oriented: rolling deploys drop every client at once (thundering-herd reconnect), sticky routing is required for in-memory state, and HTTP-layer auth/rate-limiting/observability all stop applying after the 101. Do not reach for them when SSE + a plain POST would do.

### 1.12 Message-broker APIs — when the "API" is a topic

Here the contract is not a method or a URL; it is **a topic/queue name plus a message schema plus delivery semantics**. Producer and consumer never meet. This inverts the coupling: the producer does not know who consumes, and consumers can be added without touching the producer — at the cost of losing the return value.

```python
# Kafka — confluent-kafka. The partition key IS your ordering contract.
from confluent_kafka import Producer, Consumer
import json
p = Producer({"bootstrap.servers": "kafka-1:9092", "enable.idempotence": True,
              "acks": "all", "compression.type": "zstd", "linger.ms": 20})
p.produce("orders.v1",
          key=order["orderId"].encode(),   # 🎯 same key → same partition → ordered per order
          value=json.dumps(order).encode(),
          headers=[("schema", b"shop.orders.v1"), ("traceparent", trace.header())],
          on_delivery=lambda e, m: e and log.error("publish failed", topic=m.topic(), err=e))
p.flush(10_000)

# Consumer: at-least-once, manual commit AFTER the side effect
c = Consumer({"bootstrap.servers": "kafka-1:9092", "group.id": "billing",
              "enable.auto.commit": False, "auto.offset.reset": "earliest",
              "max.poll.interval.ms": 300_000})
c.subscribe(["orders.v1"])
while True:
    msg = c.poll(1.0)
    if msg is None or msg.error(): continue
    ev = json.loads(msg.value())
    if not dedup.seen(ev["eventId"]):     # ⚠️ redelivery WILL happen on every rebalance
        charge(ev); dedup.mark(ev["eventId"])
    c.commit(msg, asynchronous=False)     # commit last, or a crash silently drops work
```
🔴 Kafka's failure mode is **consumer lag**, not 500s. If a consumer takes longer than `max.poll.interval.ms` to process a batch, the broker evicts it, rebalances the group, and every partition is reprocessed by someone else — a slow downstream turns into an infinite reprocessing loop with duplicate side effects. Alert on lag *and* rebalance rate. Kafka 4.0 (2025) removed ZooKeeper entirely in favour of KRaft.

```js
// RabbitMQ / AMQP 0-9-1 — routing lives in the BROKER (exchange → binding → queue)
import amqp from 'amqplib';
const ch = await (await amqp.connect('amqp://rabbit:5672')).createChannel();
await ch.assertExchange('orders', 'topic', { durable: true });
await ch.assertQueue('billing.orders', { durable: true, arguments: {
  'x-queue-type': 'quorum', 'x-dead-letter-exchange': 'orders.dlx', 'x-delivery-limit': 5 } });
await ch.bindQueue('billing.orders', 'orders', 'order.*.paid');   // topic pattern
ch.publish('orders', 'order.eu.paid', Buffer.from(JSON.stringify(order)),
           { persistent: true, messageId: order.orderId, contentType: 'application/json' });
await ch.prefetch(20);                     // 📐 without prefetch one consumer grabs the whole queue
await ch.consume('billing.orders', async (m) => {
  try { await charge(JSON.parse(m.content.toString())); ch.ack(m); }
  catch { ch.nack(m, false, false); }      // requeue:false → dead-letter, never infinite-redeliver
});
```

| Broker | Model | Ordering | Retention | Delivery | Natural fit |
|---|---|---|---|---|---|
| Kafka | partitioned log, consumer pulls, offsets | per partition | time/size based, replayable | at-least-once (exactly-once with txns, within Kafka) | event sourcing, analytics, high fan-out |
| RabbitMQ (AMQP 0-9-1) | exchange→queue, broker pushes, ack/nack | per queue | until acked | at-least-once | work queues, complex routing, RPC-over-queue |
| AMQP 1.0 | peer-to-peer links, no exchange concept | per link | broker-defined | at-least-once | Azure Service Bus, cross-vendor interop |
| MQTT 5 | topic tree, `+`/`#` wildcards, QoS 0/1/2 | per topic (QoS≥1) | retained msg + session | 0/1/2 selectable | IoT fleets, constrained/lossy links |
| NATS core / JetStream | subject tokens, request-reply built in | core: none; JS: per stream | core: none; JS: durable | core: at-most-once; JS: at-least-once | low-latency internal mesh, edge |
| SQS / SNS | queue / fan-out topic | Standard: none; FIFO: per MessageGroupId | 📐 4 days default, 14 max | at-least-once (FIFO: dedup window 5 min) | serverless glue, buffering, decoupling |

📐 SQS: max message 256 KiB (spill to S3 via the Extended Client), visibility timeout default 30 s / max 12 h, long-poll `WaitTimeSeconds` max 20 s. MQTT: `CONNECT` carries the Last Will and Testament that the broker publishes if the device dies — the canonical IoT liveness trick.

⚠️ The broker-API failure mode nobody plans for: **schema drift**. There is no 400 response to tell a producer it broke you. Use a schema registry (Confluent/Apicurio) with compatibility rules — `BACKWARD` (new consumer reads old data) for consumer-first rollouts, `FORWARD` for producer-first — and document topics in **AsyncAPI 3.0** (section 7).

### 1.13 Query-languages over HTTP

These give the client a query language instead of fixed endpoints. GraphQL is the famous one; these are the others you will actually meet.

```http
GET /odata/v4/Orders?$filter=status eq 'PAID' and totalMinor gt 10000
    &$select=orderId,totalMinor&$expand=Items($select=sku,qty)&$orderby=createdAt desc&$top=50&$count=true
OData-Version: 4.01
```
```json
{"@odata.context":"$metadata#Orders(orderId,totalMinor)","@odata.count":1842,
 "value":[{"orderId":"ord_01HZX3QK7M9YB4T2","totalMinor":17370,"Items":[{"sku":"SKU-44821","qty":1}]}],
 "@odata.nextLink":"Orders?$skiptoken=ord_01HZX3..."}
```
**OData 4.01** (OASIS) is the enterprise answer: `$metadata` returns a CSDL document that generates clients, and SAP, Dynamics 365 and parts of Microsoft Graph run on it. Cost: `$filter` is a *user-supplied query planner input* — one `$expand` chain against an unindexed column will table-scan your production database. 🔴 Always whitelist filterable/sortable/expandable fields and cap `$top`.

```http
GET /v1/orders?include=items,customer&fields[orders]=status,totalMinor&page[size]=25
Accept: application/vnd.api+json
```
**JSON:API 1.1** is the disciplined middle ground: a fixed document shape (`data`/`included`/`links`/`errors`), sparse fieldsets, compound documents to kill N+1 round trips — while staying REST-shaped so `GET` remains cacheable. 🎯 It is the best answer when "we want GraphQL's projection but keep HTTP caching".

**Falcor** (Netflix, 2015) modelled the whole backend as one virtual JSON graph addressed by paths (`orders["ord_01H"].items[0..2].sku`). Elegant, but effectively archived; Netflix itself moved to federated GraphQL. Learn the idea, don't adopt it.

**SQL-over-HTTP** — PostgREST, Hasura, Supabase, ClickHouse's HTTP interface, Databricks SQL Statement Execution, BigQuery `jobs.query`:
```bash
curl -sS 'https://db.example/orders?status=eq.PAID&total_minor=gt.10000&select=order_id,total_minor&limit=50' \
  -H 'Authorization: Bearer '"$JWT" -H 'Range-Unit: items' -H 'Prefer: count=exact'
```
🎯 These are only safe when authorization lives **in the database** (Postgres row-level security bound to JWT claims). Without RLS you have published `SELECT *` to the internet. And you have coupled every client to your physical schema — a column rename is now a public breaking change. 🔴 Also: no query is bounded. One `ORDER BY` on an unindexed column at 200 RPS will take the primary down.

### 1.14 Batch, files and the integrations that refuse to die

📐 A meaningful fraction of global B2B commerce still moves as **EDI**: ANSI X12 in North America, UN/EDIFACT elsewhere. An X12 850 (Purchase Order):

```
ISA*00*          *00*          *ZZ*ACMEBUYER      *ZZ*SHOPSELLER     *260314*0921*U*00401*000000042*0*P*>~
GS*PO*ACMEBUYER*SHOPSELLER*20260314*0921*42*X*004010~
ST*850*0001~
BEG*00*SA*ord_01HZX3QK7M9YB4T2**20260314~
N1*ST*ACME Amsterdam BV~
PO1*1*1*EA*129.00**BP*SKU-44821~
PO1*2*3*EA*14.90**BP*SKU-10233~
CTT*2~
SE*8*0001~
GE*1*42~
IEA*1*000000042~
```
Positional, segment-terminated by `~`, elements by `*`, and every trading partner has a *slightly different* dialect documented in a PDF "implementation guide". Transport is AS2 (RFC 4130 — HTTP with S/MIME signing and an MDN receipt), AS4, SFTP drops, or a VAN. The acknowledgement is itself a document (997/CONTRL).

**Why these refuse to die:** (1) the format is contractually and sometimes legally specified; (2) receivers are ERPs that cannot be redeployed; (3) batch matches the business rhythm — nightly settlement, daily manifests; (4) files are trivially replayable and auditable, which regulators love; (5) 🎯 for bulk, files *win on merit* — 10 million rows as one gzipped NDJSON on S3 costs a fraction of 10 million REST calls in bytes, connections and money.

```python
# The only file-drop ingest pattern that survives contact with production
def ingest(path: str):
    name, digest = os.path.basename(path), sha256_file(path)   # orders_20260314_0921.ndjson.gz
    if ledger.already_ingested(digest):        # 🎯 idempotency: partners WILL re-send the same file
        return log.info("duplicate drop ignored", name=name)
    rows, bad = [], []
    for i, line in enumerate(gzip.open(path, "rt"), 1):
        try: rows.append(OrderRow.model_validate_json(line))    # pydantic
        except ValidationError as e: bad.append({"line": i, "error": e.errors()})
    if len(bad) / max(len(rows) + len(bad), 1) > 0.01:          # ⚠️ reject the FILE, not row-by-row
        raise PartialFileRejected(name, bad[:50])
    db.bulk_upsert(rows)                                        # single transaction
    ledger.mark(digest, name, len(rows))
    write_ack(f"{name}.ack.json", {"received": len(rows), "rejected": len(bad)})
```
⚠️ Atomicity rule: partners must write to `foo.tmp` and **rename** into the watched directory. Watching for a partially-written file is the classic 2am batch incident. Also: never treat "no file arrived" as success — absence-of-data alerting is mandatory for batch integrations.

**Database-as-integration** (team B reads team A's tables, or a shared "integration schema") is the most common and most corrosive pattern in the enterprise: zero contract, zero versioning, and A's `ALTER TABLE` is B's outage. It survives because it is free on day one. If you must, expose **views** as the contract and never the base tables — and treat the view definition as a published API.

### 1.15 Binary and high-performance encodings

| Format | Schema | Self-describing | Zero-copy | Typical size vs JSON | Speed | Tooling / reality |
|---|---|---|---|---|---|---|
| Protobuf | .proto, required | no (field *numbers* only) | no | 0.3–0.5× | fast | best-in-class; the de-facto IDL; unknown fields preserved |
| Thrift | .thrift, required | no | no | ~0.35–0.5× | fast | protocol+transport matrix (TBinary/TCompact); Meta's fbthrift diverged |
| Avro | JSON schema, required at read | no (needs writer schema) | no | 0.25–0.45× | fast | king in Hadoop/Kafka; schema registry mandatory (5-byte magic+id prefix) |
| Cap'n Proto | .capnp | no | **yes** | ~0.5–0.9× (padded) | ~0 parse | promise pipelining is genuinely novel; small ecosystem |
| FlatBuffers | .fbs | no | **yes** (random access) | 0.6–1.0× | ~0 parse | games, TF Lite, Android; verbose write path |
| MessagePack | none | **yes** | no | 0.75–0.85× | fast | "binary JSON"; drop-in for JSON, no contract gained |
| CBOR (RFC 8949) | optional (CDDL) | **yes** | no | 0.75–0.85× | fast | IETF standard: COSE, WebAuthn, IoT/CoAP |
| SBE | XML schema | no | yes | tiny | ~0 parse | FIX/HFT; fixed-length fields, nanosecond budgets |
| JSON | optional (JSON Schema) | yes | no | 1.0× | ok | universal, debuggable, curl-able |
| XML | XSD | yes | no | 1.3–1.8× | slow | contracts + signatures; entrenched in enterprise |

🎯 The axis people miss: **self-describing vs schema-required** matters more than size. MessagePack shrinks bytes but buys you *no* contract, no code generation and no compatibility checking — you have optimized the wrong thing. Protobuf/Avro/Thrift are valuable primarily because they make breaking changes detectable at build time.

⚠️ Protobuf compatibility rules worth tattooing: never reuse a field number; `reserved 4, 7;` after deleting; adding an optional field is safe both ways; changing a field's type is not; `proto3` enums must have a zero value and unknown enum values arrive as the raw number. Protobuf "editions" (protoc 27+, 2024) are progressively replacing the `proto2`/`proto3` syntax split.

### 1.16 Worked numbers: one Order, six encodings

The object: an `Order` with 2 line items, an address, ISO-8601 timestamp, 8 top-level fields. Measured with Python 3.14 on Apple Silicon (macOS 26), compact JSON, gzip level 6, hand-encoded Protobuf per the schema in §1.9.

| Encoding | Bytes | vs JSON | Notes |
|---|---:|---:|---|
| JSON (pretty, indent 2) | 577 | 1.34× | what your debug endpoint returns 🔴 |
| **JSON (compact)** | **430** | **1.00×** | baseline |
| JSON + gzip | 321 | 0.75× | 18 bytes of that is gzip framing |
| MessagePack | 353 | 0.82× | keys still on the wire |
| XML | 670 | 1.56× | 415 gzipped |
| SOAP envelope | 791 | 1.84× | before WS-Security signatures (~+2 KB) |
| **Protobuf** | **184** | **0.43×** | field numbers replace key strings |
| Protobuf + gzip | 201 | 0.47× | ⚠️ **larger than raw** — see below |

🔴 **Gzipping a small dense binary payload makes it bigger.** 184 → 201 bytes, because gzip's header+trailer+deflate blocks cost ~20–30 bytes and there is no redundancy left to exploit. 📐 Rule: don't compress below ~1 KB; most sane gateways default to a 1000–1400 byte `gzip_min_length` for exactly this reason. (nginx's default `gzip_min_length` is 20 bytes — change it.)

Now the same objects in bulk — 1,000 **realistic, varied** orders:

| Payload | Bytes | Gzipped | Ratio |
|---|---:|---:|---:|
| 1,000 orders, JSON | 401,505 (~402 B/order) | 60,483 | 6.6× |
| 1,000 orders, Protobuf | ~184,000 | ~—" | — |
| 1,000 **identical** orders, JSON | 431,001 | 2,252 | 191× |

🎯 That last row is the trap in every benchmark you will read: repeated identical records compress ~191×, realistic heterogeneous records ~6.6×. **Gzipped JSON at scale (60 KB) is within ~3× of raw Protobuf (184 KB uncompressed, far less gzipped) — the encoding gap narrows dramatically once compression is on.** The real Protobuf win at scale is CPU and allocation, not bytes.

CPU per operation, same machine (Python; order-of-magnitude is the point, not the digits):

| Operation | µs |
|---|---:|
| `json.loads` (430 B) | 2.28 |
| `json.dumps` (430 B) | 2.51 |
| `gzip.compress` level 6 | 7.16 |
| `gzip.decompress` | 2.44 |
| `ElementTree.fromstring` (XML, 670 B) | 8.49 |

📐 Worked capacity example: a service at **8,000 RPS** doing serialize + gzip on every response spends 8,000 × (2.51 + 7.16) µs = **77 ms of CPU per second per core-equivalent ≈ 0.08 cores** — negligible. The same service at 8,000 RPS with 400 KB list responses spends 8,000 × ~7 ms ≈ **56 cores** on compression alone. 🎯 Payload *size*, not request *count*, is what turns serialization into an incident. Fix it with pagination and sparse fieldsets, not by switching encodings.

### 1.17 API styles for AI agents (2024–2026)

Two surfaces matter, and they are complementary.

**Tool / function calling.** The model is handed a list of tools, each a name + description + a **JSON Schema** (a pragmatic subset of Draft 2020-12) for its arguments; it emits a structured call, your code executes it, you feed the result back. The API *is* the schema — and the `description` fields are load-bearing prompt, not documentation.

```json
{"name": "cancel_order",
 "description": "Cancel an order that has not yet shipped. Returns the refund amount in minor units.",
 "input_schema": {"type": "object",
   "properties": {
     "order_id": {"type": "string", "pattern": "^ord_[A-Z0-9]{16}$"},
     "reason": {"type": "string", "enum": ["CUSTOMER_REQUEST", "FRAUD", "OUT_OF_STOCK"]}},
   "required": ["order_id", "reason"], "additionalProperties": false}}
```
🎯 Design rules that differ from human-facing APIs: (1) **few, coarse tools beat many fine ones** — an agent given 60 CRUD endpoints will thrash; give it 6 task-shaped verbs. (2) Enums over free strings — they constrain generation. (3) Return errors as *instructive text* ("order already shipped; use `create_return` instead"), because the consumer can act on prose. (4) 🔴 Every tool result is tokens: a 400 KB JSON list response is ~100k tokens and will blow the context window and your bill. Paginate hard and return summaries with drill-down tools. (5) ⚠️ Treat every tool call as an untrusted, potentially prompt-injected caller — enforce authorization server-side per call; the model is not a security boundary (see section 4).

**MCP (Model Context Protocol).** Open-sourced by Anthropic in November 2024: a **JSON-RPC 2.0** protocol (§1.5) that standardizes how an agent connects to external capability servers. Primitives: **tools** (model-invoked actions), **resources** (readable context, addressed by URI), and **prompts** (user-selected templates); later revisions added sampling, roots and elicitation. Transports are **stdio** (local subprocess) and **Streamable HTTP** (which replaced the original HTTP+SSE transport in the 2025-03-26 revision); the 2025-06-18 revision defines the server as an OAuth 2.1 protected resource using RFC 9728 protected-resource metadata (section 4).

```json
→ {"jsonrpc":"2.0","id":7,"method":"tools/call",
   "params":{"name":"cancel_order","arguments":{"order_id":"ord_01HZX3QK7M9YB4T2","reason":"FRAUD"}}}
← {"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"Cancelled. Refund 173.70 EUR."}],
   "isError":false}}
```
Honest positioning: MCP is not a replacement for REST or gRPC — it is an **adapter layer** so that N agents × M systems stops being N×M bespoke integrations. Your REST API remains the source of truth; the MCP server is a curated, agent-shaped projection of it with coarse verbs and small responses.

### 1.18 🎯 The decision matrix

| Situation | Recommend | Why | Runner-up |
|---|---|---|---|
| Public API for third parties | **REST + JSON + OpenAPI 3.1** | discoverable, curl-able, cacheable, universal client support, easiest to document and version | GraphQL if consumers are app developers with wildly varied shape needs |
| Internal microservice mesh | **gRPC (or Connect)** | schema-enforced, codegen'd, HTTP/2 multiplexing, deadlines/cancellation propagate, 2–3× smaller payloads | REST+JSON if teams are polyglot-shy or debuggability trumps throughput |
| Mobile client, poor networks | **GraphQL** or REST with sparse fieldsets | one round trip for a screen; over-fetch is expensive on cellular | REST + BFF (backend-for-frontend) — simpler and usually enough |
| Browser SPA | **REST + JSON** | HTTP caching, CDN, `ETag`, devtools; browsers can't do native gRPC | tRPC/Connect if it's a TypeScript monorepo |
| TS monorepo, one team | **tRPC** | end-to-end inference, no codegen, refactors caught by `tsc` | ts-rest / Hono RPC (contract-first, still typed) |
| Real-time collaboration | **WebSocket** (+ CRDT/OT) | bidirectional, low latency, high message rate | WebTransport over HTTP/3 for lossy links; SSE + POST if traffic is 90% server→client |
| Server→client notifications only | **SSE** | auto-reconnect, `Last-Event-ID` resume, plain HTTP infra, trivially proxied | long polling for ancient clients |
| IoT fleet (100k+ devices) | **MQTT 5** | tiny frames, QoS levels, LWT, works over 2G/NB-IoT and behind NAT | CoAP over UDP/DTLS for truly constrained nodes |
| Event distribution / analytics | **Kafka** | replayable log, high fan-out, ordering per key, decouples producers from unknown consumers | NATS JetStream (lighter ops); Pulsar for multi-tenancy |
| Serverless glue, buffering | **SQS/SNS** (or equivalent) | zero ops, backpressure for free, native DLQ | RabbitMQ if routing logic is complex |
| Partner integration (B2B) | **Webhooks + REST**, signed | they push events, you pull detail; both sides keep control of their own uptime | SFTP/EDI if the partner is an ERP — do not fight it |
| Bulk data exchange (>10⁶ rows) | **Files: gzipped NDJSON/Parquet on object storage** | 10–100× cheaper than per-row API calls, replayable, auditable | a dedicated bulk/export API returning signed URLs |
| Notify many internal consumers | **Broker topic** | no producer change to add consumer #7 | webhooks/fan-out HTTP if consumers are external |
| LLM / agent tool access | **MCP server** over a curated REST core | standard transport + auth; coarse verbs, small payloads | plain function-calling schemas wrapping your existing REST |
| Regulated finance/gov integration | **SOAP + WS-Security** (if mandated) | message-level signatures survive intermediaries; contracts are legally referenced | REST + detached JWS (RFC 7515) signatures where you get a choice |

⚠️ The meta-rule: **paradigm follows audience and coupling, not fashion.** Almost every "we should rewrite this in X" proposal is really a complaint about a bad *schema* or a missing *contract*, and changing the wire format will not fix either.


---

## 2. HTTP Internals for API Builders

Nearly every API you ship rides on HTTP, and most "API bugs" are HTTP bugs wearing a costume. The 502 that only happens at 3am is a keep-alive timeout mismatch. The "CORS error" is a missing `Vary: Origin` poisoning a CDN. The duplicate charge is a client retry on a non-idempotent POST. The 4-hour-stale config is a `Cache-Control` you never set and a heuristic freshness rule you never read. You cannot design a good API on top of a protocol you treat as a black box.

The canonical specs were re-issued in June 2022 and the old numbers are obsolete. Cite these: **RFC 9110** (Semantics — methods, status codes, headers, ranges, auth), **RFC 9111** (Caching), **RFC 9112** (HTTP/1.1 wire format), **RFC 9113** (HTTP/2), **RFC 9114** (HTTP/3), **RFC 9204** (QPACK), **RFC 9000/9001/9002** (QUIC). RFC 7230–7235 are dead; stop quoting them in design docs.

### 2.1 The wire, byte for byte

#### HTTP/1.1: ASCII, CRLF, one request per connection at a time

```http
POST /v1/orders HTTP/1.1\r\n
Host: api.shopwire.com\r\n
User-Agent: shopwire-node/4.2.1\r\n
Content-Type: application/json\r\n
Content-Length: 87\r\n
Accept: application/json\r\n
Accept-Encoding: gzip, br, zstd\r\n
Idempotency-Key: 9f2c1e44-7f0a-4a5e-9d2b-1c8a3f0e5b71\r\n
\r\n
{"customerId":"cus_8Kd2","items":[{"sku":"SKU-114","qty":2}],"currency":"USD"}
```

```http
HTTP/1.1 201 Created\r\n
Date: Mon, 27 Jul 2026 09:14:02 GMT\r\n
Content-Type: application/json; charset=utf-8\r\n
Content-Length: 142\r\n
Location: /v1/orders/ord_01J8Y3\r\n
ETag: "a3f9c1"\r\n
Cache-Control: no-store\r\n
\r\n
{"id":"ord_01J8Y3","status":"pending","total":{"amount":4998,"currency":"USD"}}
```

📐 The structure is: `method SP target SP version CRLF`, then `field-name ":" OWS field-value` lines, then a bare `CRLF`, then the body. Field names are case-insensitive. `Host` is mandatory in HTTP/1.1 — it is what made virtual hosting possible and is the ancestor of HTTP/2's `:authority`.

⚠️ Message framing is where HTTP/1.1 bleeds. The body length comes from `Content-Length` **or** `Transfer-Encoding: chunked`, never both. RFC 9112 §6.3 says if both are present, `Transfer-Encoding` wins and `Content-Length` must be stripped — disagreement between a front proxy and an origin about which one wins *is* HTTP request smuggling (CL.TE / TE.CL). Modern servers should reject the ambiguous message outright.

Chunked framing, which you will read in `curl -v` output constantly:

```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: application/x-ndjson

2a\r\n
{"id":"ord_01J8Y3","status":"pending"}\n\r\n
2b\r\n
{"id":"ord_01J8Y4","status":"captured"}\n\r\n
0\r\n
X-Row-Count: 2\r\n
\r\n
```

Each chunk is `hex-length CRLF data CRLF`; a `0` chunk ends the body and may be followed by **trailers** (announce them with `Trailer: X-Row-Count`). Trailers are how gRPC carries `grpc-status`, and they're the only way to report an error *after* you've already committed to a 200.

#### HTTP/2: binary frames on one TCP connection

HTTP/2 keeps the semantics and replaces the syntax. The connection opens with the preface `PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n` followed by a SETTINGS frame. Every frame has a **9-byte header**: 24-bit length, 8-bit type, 8-bit flags, 1 reserved bit + 31-bit stream ID.

```
# nghttp -nv https://api.shopwire.com/v1/orders/ord_01J8Y3
[  0.031] send SETTINGS frame <length=12, flags=0x00, stream_id=0>
          [SETTINGS_MAX_CONCURRENT_STREAMS(0x03):100]
          [SETTINGS_INITIAL_WINDOW_SIZE(0x04):65535]
[  0.031] send HEADERS frame <length=41, flags=0x25, stream_id=1>
          ; END_STREAM | END_HEADERS | PRIORITY
          :method: GET
          :scheme: https
          :authority: api.shopwire.com
          :path: /v1/orders/ord_01J8Y3
          accept: application/json
[  0.084] recv HEADERS frame <length=63, flags=0x04, stream_id=1>
          :status: 200
          content-type: application/json
          etag: "a3f9c1"
[  0.084] recv DATA frame <length=142, flags=0x01, stream_id=1>
```

🎯 Key mechanics to internalize:
- **Pseudo-headers** (`:method`, `:scheme`, `:authority`, `:path`, `:status`) come first and are the request line, decomposed. Header names **must be lowercase** — sending `Content-Type` over h2 is a protocol error, and libraries that let you set it silently downcase it. ⚠️ Code that compares `headers["Content-Type"]` breaks the day you switch to h2.
- **Connection-specific headers are banned**: `Connection`, `Keep-Alive`, `Transfer-Encoding`, `Upgrade`, `Proxy-Connection`. A message carrying them is malformed. This is why `Transfer-Encoding: chunked` disappears on h2 — DATA frames already provide framing.
- **Multiplexing**: many streams interleave on one connection, so 6-connections-per-origin and domain sharding become anti-patterns.
- **Flow control** is per-stream *and* per-connection, both starting at 📐 65,535 bytes. 🔴 On a high bandwidth-delay-path (say 100 ms RTT, 1 Gbps), a 64 KB window caps you at ~5 Mbit/s per stream until WINDOW_UPDATEs flow. If your file-upload API is mysteriously slow over h2, raise `SETTINGS_INITIAL_WINDOW_SIZE` (Go: `http2.Server{MaxUploadBufferPerStream: 1 << 20}`).
- 📐 `SETTINGS_MAX_FRAME_SIZE` defaults to 16,384 bytes; `SETTINGS_MAX_CONCURRENT_STREAMS` is typically 100–250 in the wild (nginx 128, Go's h2 server 250).

**HPACK** (RFC 7541) compresses headers with a 📐 61-entry static table, a per-direction dynamic table (default 4096 bytes), and Huffman coding. A repeated `authorization: Bearer eyJ…` costs ~1 byte after the first request. ⚠️ HPACK's shared state is why h2 needs a rate limit on header-heavy requests, and why `Never-Indexed` literal representation exists for secrets you don't want in a proxy's table.

⚠️ **HTTP/2 Rapid Reset (CVE-2023-44487)**: a client opens a stream and immediately sends RST_STREAM, freeing the concurrency slot while the server still does the work — unbounded request rate from one connection. Every serious server now caps RST_STREAM rate (Go's `http2.Server` and nginx both shipped patches). If you run your own h2 endpoint, verify you're on a patched runtime; follow-on variants that induce server-side resets have appeared since.

**Server push is dead.** Chrome removed it in v106 (2022); nginx never really shipped it well. The replacement is 📐 **103 Early Hints** (RFC 8297): send `Link: </css/app.css>; rel=preload` before the real status. For JSON APIs, push was always irrelevant.

#### HTTP/3: HTTP over QUIC over UDP

QUIC (RFC 9000) moves streams and loss recovery into userspace on top of UDP and integrates TLS 1.3 (RFC 9001). This kills **TCP head-of-line blocking**: in HTTP/2, one lost TCP segment stalls *every* multiplexed stream because TCP must deliver bytes in order; in HTTP/3, only the stream whose packet was lost stalls.

🎯 The two head-of-line blocking layers are a classic interview question:

| Layer | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Application (request ordering) | Blocking — one request per connection at a time | Solved by multiplexing | Solved by multiplexing |
| Transport (packet loss) | Blocking (TCP) | **Still blocking (TCP)** | Solved (QUIC per-stream delivery) |
| Header compression HOL | n/a | HPACK can block on dynamic table | QPACK avoids it via separate encoder/decoder streams + `SETTINGS_QPACK_BLOCKED_STREAMS` |

Other HTTP/3 facts worth carrying: connections are identified by **Connection IDs**, not the 4-tuple, so a phone switching Wi-Fi→LTE keeps the connection (**connection migration**). 📐 A server may send at most **3×** the bytes it has received from an unvalidated address (anti-amplification). There is no `Upgrade` path to h3; clients discover it via the `Alt-Svc: h3=":443"; ma=86400` header (RFC 7838) or a DNS **HTTPS RR** (RFC 9460, `alpn="h3,h2"`), then race h3 against h2.

⚠️ **0-RTT is a replay hazard.** TLS 1.3 early data (and QUIC 0-RTT) lets a resuming client send a request in the *first* flight, but an attacker who captures those bytes can replay them. Only ever accept 0-RTT for safe, idempotent requests; reject anything else with 📐 **425 Too Early** (RFC 8470) and let the client retry on the completed handshake. nginx (`ssl_early_data on`) and Cloudflare both surface this as `Early-Data: 1` on the forwarded request — branch on it for every unsafe method.

### 2.2 Connections: handshakes, pools, and the numbers that matter

📐 Round trips before the first application byte:

| Stack | New connection | Resumed |
|---|---|---|
| TCP + TLS 1.2 (full) | 1 (TCP) + 2 (TLS) = **3 RTT** | 1 + 1 = 2 RTT (session ticket) |
| TCP + TLS 1.3 | 1 + 1 = **2 RTT** | 1 + 0 = 1 RTT (0-RTT early data) |
| QUIC + TLS 1.3 | **1 RTT** (crypto rides the transport handshake) | **0 RTT** |

At 80 ms RTT that's 240 ms vs 160 ms vs 80 ms *before your handler runs*. 🔴 Now add TCP slow start: initial congestion window is 📐 10 MSS ≈ **14 KB** (RFC 6928). A 60 KB JSON response needs ~3 extra round trips to drain. Getting a response under 14 KB compressed is a real latency cliff, not a micro-optimization.

**Keep-alive** is the default in HTTP/1.1; `Connection: close` opts out. **Pipelining** (sending request 2 before response 1 arrives) is spec-legal and practically dead: responses must return in order, so one slow response blocks the rest, and a generation of transparent proxies mangled it. Chrome removed it in 2017. undici defaults `pipelining: 1` for the same reason. HTTP/2 multiplexing is the real fix.

📐 Numbers to memorize:
- Browsers: **6 concurrent connections per origin** over HTTP/1.1 (~256 total in Chrome). One h2 connection replaces all six.
- Go `http.DefaultTransport`: `MaxIdleConns: 100`, **`MaxIdleConnsPerHost: 2`** ⚠️🔴 — the single most common Go performance bug. A service doing 500 RPS to one upstream will churn TLS handshakes forever until you raise it.
- Python `requests` `HTTPAdapter`: `pool_connections=10, pool_maxsize=10`, and it *silently drops* connections beyond the pool.
- Node `http.Agent`: `keepAlive: true` since Node 19, `maxSockets: Infinity`.
- nginx `keepalive_requests`: 1000 (was 100 before 1.19.10). Node `server.keepAliveTimeout`: **5000 ms**; `headersTimeout`: 60000; `requestTimeout`: 300000.

⚠️ **The intermittent-502 footgun.** If your load balancer's idle timeout (AWS ALB default 📐 **60 s**) is ≥ your backend's keep-alive timeout, there is a race where the LB reuses a socket the backend is closing → 502. Rule: **backend idle timeout must exceed the LB idle timeout**, with margin.

```go
// Go upstream client: sane pooling + layered timeouts
tr := &http.Transport{
	DialContext:           (&net.Dialer{Timeout: 2 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
	TLSHandshakeTimeout:   2 * time.Second,
	ResponseHeaderTimeout: 3 * time.Second, // time to first byte of headers
	ExpectContinueTimeout: 1 * time.Second,
	MaxIdleConns:          256,
	MaxIdleConnsPerHost:   64, // NOT the default 2
	IdleConnTimeout:       90 * time.Second,
	ForceAttemptHTTP2:     true,
}
client := &http.Client{Transport: tr, Timeout: 10 * time.Second} // total; zero means NO timeout ⚠️

// Server side, behind an ALB with a 60s idle timeout:
srv := &http.Server{Addr: ":8080", Handler: mux,
	ReadHeaderTimeout: 5 * time.Second,
	IdleTimeout:       75 * time.Second, // > 60s LB idle timeout
	WriteTimeout:      30 * time.Second,
}
```

### 2.3 Methods: exact semantics

🎯 The safe / idempotent / cacheable matrix is the highest-yield table in HTTP. **Safe** = no intended state change (crawlers and prefetchers may fire it unasked). **Idempotent** = N identical requests have the same effect as 1 (clients and proxies may retry automatically). **Cacheable** = a response may be stored and reused.

| Method | Safe | Idempotent | Cacheable | Request body | Notes |
|---|---|---|---|---|---|
| GET | ✅ | ✅ | ✅ | undefined ⚠️ | Body has *no defined semantics*; proxies strip it. Elasticsearch's GET-with-body is why they also accept POST. |
| HEAD | ✅ | ✅ | ✅ | no | Must return **identical headers to GET**, including `Content-Length`. |
| POST | ❌ | ❌ | only if explicitly fresh | yes | The catch-all. Cacheable POST exists in RFC 9110 and essentially nothing implements it. |
| PUT | ❌ | ✅ | ❌ | yes | Full replacement of the target resource. Missing fields are *deleted*. |
| PATCH | ❌ | ❌* | ❌ | yes | RFC 5789. *Idempotent only if your patch format is (JSON Merge Patch RFC 7386 is; a `{"op":"add"}` on an array via JSON Patch RFC 6902 is not). Advertise `Accept-Patch`. |
| DELETE | ❌ | ✅ | ❌ | discouraged | Second call returns 204 or 404 — pick one and document it. |
| OPTIONS | ✅ | ✅ | ❌ | no | CORS preflight; `OPTIONS *` for server capabilities. |
| TRACE | ✅ | ✅ | ❌ | no | ⚠️ **Disable it.** Cross-Site Tracing echoes headers including cookies. |
| CONNECT | ❌ | ❌ | ❌ | tunnel | Proxy tunneling; extended CONNECT (RFC 8441) carries WebSockets over h2. |

Practical consequences: 🎯 a "safe" method must never mutate — the day someone puts `GET /v1/orders/123/cancel` in your API, a link prefetcher or an email scanner will cancel orders. Idempotency is what lets a mobile client retry a flaky `PUT` on a 504 without asking you. Non-idempotent POST retries need an `Idempotency-Key` (§2.9) — nothing in the protocol saves you.

⚠️ `HEAD` handling: Express auto-routes HEAD to your GET handler and strips the body, Go's `net/http` does the same via `http.ResponseWriter`, but a hand-rolled router that 405s on HEAD will break monitoring and some CDNs. Test it.

### 2.4 Status codes: the opinionated table

| Code | Name | Send it when | People wrongly send |
|---|---|---|---|
| 100 | Continue | Client sent `Expect: 100-continue` and you accept the body. Lets you reject a 2 GB upload with 413 before it's transferred. | — |
| 103 | Early Hints | Preload/preconnect hints before the real response. | 200 with `Link` |
| 200 | OK | Successful GET/PATCH/POST-with-result. | 201 for non-creates |
| 201 | Created | A **new resource** exists; **must** include `Location`. | 200 |
| 202 | Accepted | Work was *queued*, not done. Return a status/job URL. | 201 (lies about creation) |
| 204 | No Content | Success with **no body at all**. Never send a body — HTTP/1.1 has no framing for it and proxies will hang or error. | 200 with `{}` |
| 206 | Partial Content | Answering a valid `Range`; include `Content-Range`. | 200 (client re-downloads) |
| 301 | Moved Permanently | Permanent; ⚠️ agents **may rewrite POST→GET**. Cached ~forever by browsers. | 302 |
| 302 | Found | Temporary; same POST→GET rewrite hazard. | 301 (poisons browser caches irreversibly) |
| 303 | See Other | POST→GET redirect *by design* (Post/Redirect/Get, or "job done, see result here"). | 302 |
| 304 | Not Modified | Validator matched. Headers only, no body. | 200 (wastes the whole payload) |
| 307 | Temporary Redirect | Temporary, **method and body preserved**. | 302 |
| 308 | Permanent Redirect | Permanent, **method and body preserved**. | 301 |
| 400 | Bad Request | Malformed **syntax**: unparseable JSON, wrong param type, missing required field. | 422 |
| 401 | Unauthorized | Missing/invalid/expired credentials. 📐 **MUST** include `WWW-Authenticate`. | 403 |
| 403 | Forbidden | Authenticated but not permitted; re-authenticating won't help. | 401 |
| 404 | Not Found | Doesn't exist, or exists but you're hiding it from an unauthorized caller. | 400 |
| 405 | Method Not Allowed | Route exists, method doesn't. 📐 **MUST** include `Allow: GET, PUT`. | 404 |
| 406 | Not Acceptable | You can't satisfy `Accept`. Usually better to serve your default. | 415 |
| 408 | Request Timeout | Client stalled mid-request. | 504 |
| 409 | Conflict | State conflict the client can resolve: duplicate email, order already captured. | 400 |
| 410 | Gone | Permanently removed — tells crawlers/clients to *stop asking*. | 404 |
| 412 | Precondition Failed | `If-Match`/`If-Unmodified-Since` failed → optimistic-concurrency loss. | 409 |
| 413 | Content Too Large | Body over your limit. Pair with `Expect: 100-continue`. | 400 |
| 414 | URI Too Long | Query string blew the request-line limit. Move to POST. | 400 |
| 415 | Unsupported Media Type | `Content-Type` you can't parse. Include `Accept-Patch` on PATCH. | 400 |
| 416 | Range Not Satisfiable | Range beyond the representation; include `Content-Range: bytes */12345`. | 400 |
| 422 | Unprocessable Content | Syntactically valid, **semantically** invalid: `endDate < startDate`, SKU not sellable in region. Now core HTTP (RFC 9110 §15.5.21), not just WebDAV. | 400 |
| 425 | Too Early | Request arrived in TLS 0-RTT early data and isn't safe to replay. | 400 |
| 428 | Precondition Required | You *demand* `If-Match` and the client didn't send one — stops lost updates. | 409 |
| 429 | Too Many Requests | Rate limited. Include `Retry-After` and `RateLimit`. | 503 |
| 431 | Request Header Fields Too Large | Cookie/header bloat, usually a runaway auth cookie. | 400 |
| 451 | Unavailable For Legal Reasons | Geo/legal block (RFC 7725); include a `Link; rel="blocked-by"`. | 403 |
| 500 | Internal Server Error | *Your* unhandled exception. Never leak stack traces. | 200 with `{"error":…}` 🔴 |
| 501 | Not Implemented | Method not supported at all by the server. | 405 |
| 502 | Bad Gateway | Upstream returned garbage / connection reset. | 500 |
| 503 | Service Unavailable | Overloaded, draining, or dependency down. **Retryable**; send `Retry-After`. | 500 |
| 504 | Gateway Timeout | Upstream didn't answer in time. | 500 |

🎯 **401 vs 403** in one line: *401 = "I don't know who you are"; 403 = "I know exactly who you are, and no."* If a token is expired, 401 (the client should refresh). If a viewer requests an admin endpoint, 403. If revealing existence is itself a leak, 404.

🎯 **400 vs 422**: run the request through your parser. Failed to parse or violates the schema's *shape* → 400. Parsed cleanly and violates a *rule* → 422. Be consistent; clients branch on it.

⚠️ **Method preservation on redirects** is the redirect bug. `curl -L` following a 301 on a POST turns it into a GET with no body — your payment silently becomes a GET to `/v1/charges` and 405s. Use **307/308** when a redirect must keep the method. Never "temporarily" issue a 301: browsers cache it aggressively and you cannot recall it.

Errors themselves should be **RFC 9457 problem details** (`application/problem+json`, obsoleting RFC 7807) — see section 3 for the body shape.

### 2.5 Headers that matter

#### Content negotiation

```http
Accept: application/json;q=1.0, application/problem+json;q=0.9, */*;q=0.1
Accept-Encoding: br;q=1.0, zstd;q=0.9, gzip;q=0.8
Accept-Language: en-GB, en;q=0.8
Content-Type: application/json; charset=utf-8
```

🎯 **`Vary` is the header that decides whether your CDN works.** It tells shared caches which request headers form part of the cache key. Omit `Vary: Accept-Encoding` and a br-compressed body gets served to a client that only speaks gzip. 🔴 Add `Vary: User-Agent` and your hit rate collapses from 95% to near zero — thousands of UA strings, thousands of cache entries. `Vary: Cookie` or `Vary: Authorization` makes a response effectively private. `Vary: *` means "never reuse".

⚠️ Version your API in the URL or a custom header rather than `Accept: application/vnd.shopwire.v2+json` unless you're prepared to `Vary: Accept` everywhere and explain it to every CDN.

#### Forwarded / client identity

`X-Forwarded-For: 203.0.113.7, 70.41.3.18, 150.172.238.178` is a *comma-separated append list*; `Forwarded: for=203.0.113.7;proto=https;host=api.shopwire.com` (RFC 7239) is the standard version nobody uses. ⚠️ **Any client can send `X-Forwarded-For`.** If you rate limit or geo-gate on the leftmost entry, you are trusting attacker input. Trust the *rightmost* entry your own proxy appended, count hops explicitly:

```python
# FastAPI — never trust the leftmost XFF entry
TRUSTED_HOPS = 2  # CDN + ALB

def client_ip(request: Request) -> str:
    xff = request.headers.get("x-forwarded-for", "")
    chain = [p.strip() for p in xff.split(",") if p.strip()]
    if len(chain) < TRUSTED_HOPS:
        return request.client.host          # direct connection
    return chain[-TRUSTED_HOPS]             # the IP OUR edge observed
```

#### Tracing, rate limiting, idempotency

- `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01` (W3C Trace Context: version-traceid-spanid-flags) plus vendor `tracestate`. Propagate both, always, even through queues.
- Rate limiting has three generations: de-facto `X-RateLimit-Limit/-Remaining/-Reset`, the earlier IETF draft `RateLimit-Limit/-Remaining/-Reset`, and the current structured-field draft `RateLimit: limit=100, remaining=17, reset=42` + `RateLimit-Policy: "sustained";q=1000;w=3600`. 📐 `Retry-After` accepts *either* delta-seconds or an HTTP-date and is valid on 429, 503, and 3xx.
- `Idempotency-Key: <uuid>` (IETF draft, Stripe-style). Server stores key → (request fingerprint, response) for a documented window (Stripe: 24h). The draft says **422** if the same key arrives with a *different* payload and **409** if an identical request is still in flight.

```ts
// Fastify + Redis idempotency middleware (TypeScript)
import { createHash } from 'node:crypto';

app.addHook('preHandler', async (req, reply) => {
  if (req.method !== 'POST') return;
  const key = req.headers['idempotency-key'] as string | undefined;
  if (!key) return reply.code(400).send({ type: 'about:blank', title: 'Idempotency-Key required' });

  const fp = createHash('sha256').update(JSON.stringify(req.body)).digest('hex');
  const slot = `idem:${req.routeOptions.url}:${key}`;

  // NX lock: first writer wins, everyone else is a replay or a conflict
  const won = await redis.set(slot, JSON.stringify({ fp, state: 'in_flight' }), { NX: true, EX: 86400 });
  if (won) return;

  const prior = JSON.parse(await redis.get(slot)!);
  if (prior.fp !== fp) return reply.code(422).send({ title: 'Idempotency-Key reused with a different payload' });
  if (prior.state === 'in_flight') return reply.code(409).header('Retry-After', '1').send({ title: 'Request in flight' });
  return reply.code(prior.status).headers(prior.headers).send(prior.body); // replay
});
```

⚠️ Store the response *and* the fingerprint atomically after the handler completes, or a crash between "lock" and "store" leaves a permanently-409ing key.

### 2.6 CORS: the full preflight dance

CORS is not a security feature you add; it is a browser restriction you satisfy. A cross-origin request is **simple** (no preflight) only if it's GET/HEAD/POST *and* every header is CORS-safelisted (`Accept`, `Accept-Language`, `Content-Language`, `Range`, and `Content-Type` limited to `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`). 🎯 **`Content-Type: application/json` always triggers a preflight** — which is exactly why JSON APIs are not CSRF-able the way form posts are.

```http
OPTIONS /v1/orders HTTP/1.1
Host: api.shopwire.com
Origin: https://app.shopwire.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type,idempotency-key

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.shopwire.com
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: authorization, content-type, idempotency-key
Access-Control-Allow-Credentials: true
Access-Control-Expose-Headers: etag, ratelimit, retry-after
Access-Control-Max-Age: 7200
Vary: Origin, Access-Control-Request-Method, Access-Control-Request-Headers
```

Then the real request runs and **must also** carry `Access-Control-Allow-Origin`. ⚠️ Footguns, in order of how often they bite:

1. **`Access-Control-Allow-Origin: *` is illegal with credentials.** With `credentials: 'include'` you must echo the exact origin — and therefore **must** send `Vary: Origin`, or a CDN will serve app.shopwire.com's ACAO header to evil.example 🔴.
2. Reflecting `Origin` without an allowlist is a vulnerability, not a config.
3. Response headers your JS needs (`ETag`, `Location`, `RateLimit`) are invisible unless listed in `Access-Control-Expose-Headers`.
4. 📐 Chrome caps `Access-Control-Max-Age` at **7200 s** (Firefox 86400, Safari 600). Asking for 24h silently gets clamped.
5. A preflight that hits your auth middleware and 401s looks to the browser like a CORS failure. **OPTIONS must be unauthenticated.**
6. The browser console error text is deliberately vague; always reproduce with `curl -X OPTIONS -H 'Origin: …' -H 'Access-Control-Request-Method: POST' -i`.

### 2.7 Caching, taught properly

Two models, and you must know which one you're in.

**Freshness** — the cache answers with zero network hops until the response expires. Governed by `Cache-Control: max-age` (private caches), `s-maxage` (shared caches, wins over max-age), or legacy `Expires`. `Age` reports how long a shared cache has held it. ⚠️ If you send *no* cache headers at all, RFC 9111 permits **heuristic freshness** — commonly 10% of (`Date` − `Last-Modified`). A doc last modified 100 days ago can be cached for 10 days by a proxy you've never heard of. Always be explicit.

**Validation** — the cache has a stale copy and asks "still good?" with `If-None-Match: "a3f9c1"` (against `ETag`) or `If-Modified-Since` (against `Last-Modified`, 1-second granularity ⚠️). A 304 costs headers only.

Full `Cache-Control` directive list worth knowing:

| Directive | Side | Meaning |
|---|---|---|
| `max-age=N` | both | Fresh for N seconds |
| `s-maxage=N` | response | Overrides max-age for **shared** caches only |
| `no-cache` | both | Store it, but **revalidate before every reuse** (not "don't cache") |
| `no-store` | both | Never write to disk/memory. The one you want for `/v1/me` and tokens |
| `private` | response | Browser may cache; CDN must not |
| `public` | response | Cacheable by shared caches even when normally not (e.g. with `Authorization`) |
| `must-revalidate` | response | Once stale, **never** serve without revalidating (no stale-on-error grace) |
| `immutable` | response | RFC 8246 — don't revalidate even on reload; for fingerprinted assets |
| `stale-while-revalidate=N` | response | RFC 5861 — serve stale for N s while refreshing in background 🎯 |
| `stale-if-error=N` | response | RFC 5861 — serve stale for N s if origin returns 5xx/times out 🎯 |
| `must-understand` | response | RFC 9111 — only store if the cache understands the status code |
| `no-transform` | both | Proxy must not recompress/rescale your bytes |

🎯 `stale-while-revalidate=60, stale-if-error=86400` is the single highest-leverage cache header for an API edge: p99 stops depending on origin latency, and an origin outage degrades to stale data instead of 503s.

#### Worked example: 100 RPS, 5 KB responses, `max-age=60`

`GET /v1/products/sku-114`, uncompressed 5 KB, gzip 1.4 KB. Traffic 100 RPS spread over 4 CDN POPs.

**Miss (cold POP):**
```http
GET /v1/products/sku-114 HTTP/1.1
Accept-Encoding: br, gzip

HTTP/1.1 200 OK
Cache-Control: public, max-age=60, stale-while-revalidate=300, stale-if-error=86400
ETag: "v7-a3f9c1"
Content-Encoding: br
Vary: Accept-Encoding
Content-Length: 1187
Age: 0
```

**Hit (next 60 s, same POP):** no origin request at all; the CDN adds `Age: 37`. Client latency 8 ms instead of 90 ms.

**Revalidation (t = 61 s, SWR window):** the POP serves the stale copy *immediately* (`Age: 61`) and asynchronously sends:
```http
GET /v1/products/sku-114 HTTP/1.1
If-None-Match: "v7-a3f9c1"

HTTP/1.1 304 Not Modified
ETag: "v7-a3f9c1"
Cache-Control: public, max-age=60, stale-while-revalidate=300
```
📐 The 304 is ~180 bytes vs 1187 bytes — but the real win is that origin does zero DB work.

**Arithmetic:** without caching, 100 RPS × 5 KB = 500 KB/s from origin and 8.64 M origin requests/day. With `max-age=60` and 4 POPs, origin sees `4 POPs × 1 request / 60 s` ≈ **0.067 RPS** → 5,760 requests/day. That's a **99.93% hit rate** and a 1500× reduction in origin load. This is why "just add a cache header" beats almost any code optimization you were about to write.

⚠️ Cache-busting: never rely on purge alone. Version the URL (`/v1/products/sku-114?v=7`) or use surrogate keys/tags (Fastly `Surrogate-Key`, Cloudflare cache tags) so you can invalidate by entity. And remember that `Cache-Control` on a **request** (`no-cache`, `only-if-cached`, `max-stale`) is a thing browsers send on hard-reload — your origin will see revalidations you didn't expect.

### 2.8 Conditional requests and optimistic concurrency

The same validators that save bandwidth give you lost-update protection for free.

```python
# FastAPI — ETag-based optimistic concurrency on PATCH
from fastapi import FastAPI, Request, Response, HTTPException

@app.patch("/v1/orders/{order_id}")
async def patch_order(order_id: str, patch: OrderPatch, request: Request, response: Response):
    order = await repo.get(order_id)
    if order is None:
        raise HTTPException(404)

    etag = f'"{order.version}-{order.checksum}"'
    inm = request.headers.get("if-match")
    if inm is None:
        # 428: we REQUIRE the client to state which version it edited
        raise HTTPException(428, detail="If-Match required")
    if inm != "*" and etag not in [t.strip() for t in inm.split(",")]:
        raise HTTPException(412, detail="Order was modified by someone else")

    updated = await repo.apply(order, patch, expected_version=order.version)  # CAS in SQL
    response.headers["ETag"] = f'"{updated.version}-{updated.checksum}"'
    return updated
```

🎯 `428 Precondition Required` (RFC 6585) is the piece people miss: without it, a client that simply *omits* `If-Match` bypasses your concurrency control entirely. Strong vs weak ETags matter: `"a3f9c1"` is strong (byte-identical), `W/"a3f9c1"` is weak (semantically equivalent). ⚠️ **`If-Match` and `Range` requests require strong ETags**; weak ones are only usable for `If-None-Match`. If your reverse proxy gzips the body it will often weaken your ETag (`W/`) automatically — which quietly disables byte-range resume.

### 2.9 Bodies, encoding, and streaming

⚠️ **The JSON number trap.** JSON has one number type; JavaScript parses it as IEEE-754 double, so integers above 📐 `Number.MAX_SAFE_INTEGER = 9007199254740991` (2^53−1) lose precision. A Snowflake ID `1785920338442387457` round-trips as `1785920338442387500` — the request "succeeds" and points at the wrong row.

```js
JSON.parse('{"orderId":1785920338442387457}').orderId  // 1785920338442387500  ⚠️
```
```go
// Go: refuse to lose precision
dec := json.NewDecoder(r.Body)
dec.UseNumber()                 // json.Number keeps the literal text
dec.DisallowUnknownFields()     // reject typos instead of ignoring them
```
🎯 Rule: **all IDs and money are strings on the wire.** Money as integer minor units (`{"amount":4998,"currency":"USD"}`) or a decimal string — never a float. Python's `json` decodes arbitrary-precision ints fine, which makes this bug invisible in your Python tests and fatal in the browser.

| Content type | When | Notes |
|---|---|---|
| `application/json` | default for APIs | RFC 8259; UTF-8 only, no comments, no trailing commas |
| `application/x-www-form-urlencoded` | HTML forms, OAuth token endpoint | `+` means space ⚠️ |
| `multipart/form-data` | file upload + fields | RFC 7578; boundary-delimited, per-part `Content-Type` |
| `application/x-ndjson` | streaming lists, bulk import | one JSON doc per `\n`; pairs with chunked encoding 🎯 |
| `text/event-stream` | server push (SSE) | see section 7 |
| `application/problem+json` | errors | RFC 9457 |
| `application/octet-stream` | raw bytes | set `Content-Disposition` for downloads |

```ts
// Node/Fastify: stream 2M rows as NDJSON — constant memory, no Content-Length
app.get('/v1/orders/export', async (req, reply) => {
  reply.raw.writeHead(200, {
    'content-type': 'application/x-ndjson',
    'transfer-encoding': 'chunked',      // implicit if you omit content-length
    'cache-control': 'no-store',
  });
  for await (const row of db.stream('SELECT * FROM orders WHERE tenant=$1', [req.tenant])) {
    if (!reply.raw.write(JSON.stringify(row) + '\n')) {
      await once(reply.raw, 'drain');    // ⚠️ respect backpressure or you OOM
    }
  }
  reply.raw.end();
});
```
⚠️ Streaming trades away your ability to change your mind: once headers are flushed you cannot send a 500. Emit a terminal record (`{"_status":"error","reason":"…"}`) or use trailers.

📐 **Compression, measured** on a 240 KB JSON order list:

| Encoding | Level | Size | Ratio | Compress CPU | Notes |
|---|---|---|---|---|---|
| identity | — | 240 KB | 1.0× | 0 | |
| gzip | 6 | 22.1 KB | 10.9× | ~1.0× baseline | Universal floor |
| gzip | 9 | 21.4 KB | 11.2× | ~3× | 🔴 Not worth it dynamically |
| brotli | 4 | 19.8 KB | 12.1× | ~1.1× | Sweet spot for dynamic |
| brotli | 11 | 16.2 KB | 14.8× | ~100× 🔴 | Static assets only |
| zstd | 3 | 20.6 KB | 11.7× | ~0.6× | Fastest at comparable ratio |

Chrome 123+ and Firefox 126+ send `Accept-Encoding: gzip, deflate, br, zstd`. 🎯 Compress anything over ~1 KB; below that the framing overhead and CPU aren't worth it. ⚠️ Never compress a response whose body contains a secret *and* attacker-controlled reflected input (BREACH); that's how CSRF tokens leak.

`Content-Length` vs chunked: send `Content-Length` when you know the size (lets clients show progress and enables connection reuse cheaply); chunked when you don't. Over HTTP/2/3, DATA frames handle it and `Transfer-Encoding` is forbidden.

**Ranges** (RFC 9110 §14): advertise `Accept-Ranges: bytes`; on `Range: bytes=1048576-2097151` reply 206 with `Content-Range: bytes 1048576-2097151/8388608`; on a bad range reply 416 with `Content-Range: bytes */8388608`. Use `If-Range: "etag"` so a resumed download restarts cleanly if the file changed.

### 2.10 Cookies

```http
Set-Cookie: __Host-session=eyJhbGciOi…; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1209600
```

| Attribute | Effect | Gotcha |
|---|---|---|
| `HttpOnly` | invisible to JS | XSS can still *use* the cookie via fetch |
| `Secure` | HTTPS only | **required** when `SameSite=None` ⚠️ |
| `SameSite=Strict` | never sent cross-site | breaks inbound links from email/OAuth returns |
| `SameSite=Lax` | sent on top-level GET navigations only | 📐 Chrome's default since v80 |
| `SameSite=None` | sent cross-site | needs `Secure`; blocked by Safari/Firefox as third-party |
| `Domain=x.com` | shared with **all** subdomains | 🔴 one compromised subdomain reads your session |
| `Path=/v1` | path-scoped | not a security boundary — sibling paths can overwrite |
| `Max-Age` / `Expires` | lifetime | Max-Age wins; omit both for a session cookie |
| `Partitioned` | CHIPS — keyed by top-level site | for legitimate embedded third-party state |

🎯 Prefixes are free integrity: `__Secure-` requires `Secure`; `__Host-` requires `Secure`, `Path=/`, **and no `Domain`** — meaning a subdomain cannot overwrite it. Use `__Host-` for session cookies, always.

⚠️ **Cookies + CORS is where auth designs go to die.** To send a cookie from `app.shopwire.com` to `api.shopwire.com` you need `credentials: 'include'`, an exact-origin `Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials: true`, `Vary: Origin`, and `SameSite=None; Secure` — and then Safari's ITP and Firefox's ETP may still drop it as third-party, plus ITP caps script-set cookies at 7 days. Chrome reversed its third-party cookie deprecation (July 2024, reaffirmed 2025), so the ecosystem is now permanently inconsistent 🎯.

Guidance (full treatment in section 4): **same-site browser app → cookies** (`__Host-`, `SameSite=Lax`, plus CSRF defense for state-changing form posts), served through a same-registrable-domain path or subdomain — proxy `/api/*` from your web origin and the problem evaporates. **Third-party, mobile, or server-to-server → bearer tokens in `Authorization`**, where CORS credentials rules don't apply and no ITP heuristic can delete your auth.

### 2.11 URLs

```
https://api.shopwire.com:443/v1/orders/ord_01J8Y3/items?status=open&limit=50#frag
└─┬─┘  └───────┬────────┘└┬┘└──────────┬─────────────┘└────────┬──────────┘└─┬─┘
scheme      host        port         path                    query       fragment
```
📐 The fragment is **never sent to the server**. Scheme and host are case-insensitive; **path and query are case-sensitive** (`/Orders` ≠ `/orders`) — normalize to lowercase kebab-case and be done.

RFC 3986: **unreserved** = `A-Za-z0-9-._~` (never need encoding). **gen-delims** = `:/?#[]@`, **sub-delims** = `!$&'()*+,;=`. ⚠️ Encoding a **path segment** and a **query value** are different jobs:

```js
// JS  — encodeURIComponent is right for BOTH path segments and query values
encodeURIComponent('a/b c+d')  // 'a%2Fb%20c%2Bd'
encodeURI('/v1/a b')           // '/v1/a%20b'  — keeps reserved chars; only for whole URLs
// ⚠️ encodeURIComponent does NOT escape ! ' ( ) *
// Go
url.PathEscape("a b+c")        // "a%20b+c"   ← space is %20, plus is literal
url.QueryEscape("a b+c")       // "a+b%2Bc"   ← space is +, plus is escaped  🎯
// Python
quote("a b/c", safe="")        // 'a%20b%2Fc'  — path segment
quote_plus("a b+c")            // 'a+b%2Bc'    — query value (form encoding)
```
🎯 The rule: `+` means space **only** in `application/x-www-form-urlencoded` contexts (which includes the query string by convention). In a path, `+` is a literal plus. Mixing `QueryEscape` into a path is the classic Go bug that turns `SKU A` into `SKU+A`.

⚠️ Never put a value containing `/` into a path segment. `%2F` in a path is normalized or rejected by nginx (`merge_slashes`), Apache (`AllowEncodedSlashes off` by default → **404**), and several LBs decode it before routing. Put such identifiers in the query string or base64url them.

**Arrays and nested objects in query strings have no standard** 🎯 — this bites every SDK author:

| Convention | Example | Who does it | Verdict |
|---|---|---|---|
| Repeated key | `status=open&status=paid` | Go, Java, Express+qs, OpenAPI `form/explode:true` | ✅ Most portable default |
| Comma-joined | `status=open,paid` | OpenAPI `form/explode:false`, Stripe-ish | Breaks on values containing commas |
| Bracket suffix | `status[]=open&status[]=paid` | PHP, Rails, qs | Non-standard, needs `%5B%5D` encoding |
| Bracket key | `filter[status]=open` | JSON:API | Readable, widely copied |
| deepObject | `filter[user][id]=42` | OpenAPI 3.1 `deepObject` | Poorly supported by tooling ⚠️ |
| Embedded JSON | `filter=%7B%22status%22%3A%22open%22%7D` | GraphQL-over-GET, ES | Ugly but unambiguous |

⚠️ FastAPI needs `status: list[str] = Query(default=[])` to accept repeats; Go's `r.URL.Query()["status"]` gives a slice for free; Express needs `qs` settings to decide between `?a=1&a=2` producing `"2"` vs `["1","2"]`. Pick repeated-key, document it in your OpenAPI, and test round-tripping in every SDK.

📐 Length limits: keep URLs under **2,000 bytes**. nginx caps the request line at `large_client_header_buffers` (default `4 8k` → **8 KB**), Apache at `LimitRequestLine 8190`. Over the limit you get **414**; over the header limit you get **431**. If your filter payload can exceed that, offer `POST /v1/orders/search` alongside the GET.

### 2.12 Redirects, timeouts, retries, and what a proxy changes

**Timeouts are four different clocks** and conflating them is why "we set a timeout" doesn't stop outages:

| Clock | What it bounds | Go | Python (httpx) | Node (undici) |
|---|---|---|---|---|
| connect | TCP + TLS | `Dialer.Timeout`, `TLSHandshakeTimeout` | `Timeout(connect=2)` | `connectTimeout` |
| time-to-first-byte | request sent → response headers | `ResponseHeaderTimeout` | `Timeout(read=3)` | `headersTimeout` (default 300 s ⚠️) |
| read / between-bytes | gaps within the body | — (use `context`) | `read` is per-read, not total ⚠️ | `bodyTimeout` |
| total | whole request | `http.Client.Timeout` (📐 default **0 = infinite** 🔴) | wrap in `asyncio.timeout` | `AbortSignal.timeout()` |

🎯 Always set a **total** deadline and propagate it as a budget: if the caller has 3 s left, don't give your upstream 5 s. Pass it downstream (`context.Context` in Go, `traceparent` + a `Deadline`/`X-Request-Timeout` convention across services).

**Retry rules that survive contact with production:**
1. Retry only idempotent methods, or POSTs carrying an `Idempotency-Key`.
2. Retry on connect failure, connection reset, 408, 429, 502, 503, 504. **Never** retry 400/401/403/404/409/422.
3. Honor `Retry-After` when present; otherwise exponential backoff with **full jitter** (`sleep = random(0, base * 2^n)`).
4. 🔴 Cap total attempts (3) *and* enforce a **retry budget** (~10% of request volume). Unbudgeted retries turn a 20% error rate into a self-sustaining traffic amplification that keeps your service down after the original fault is fixed.

```python
import httpx, random, asyncio
RETRYABLE = {408, 429, 500, 502, 503, 504}

async def call(client: httpx.AsyncClient, req: httpx.Request, attempts=3):
    for n in range(attempts):
        try:
            r = await client.send(req)
            if r.status_code not in RETRYABLE or n == attempts - 1:
                return r
            ra = r.headers.get("retry-after")
            delay = float(ra) if ra and ra.isdigit() else random.uniform(0, 0.2 * (2 ** n))
        except (httpx.ConnectError, httpx.ReadError):
            if n == attempts - 1: raise
            delay = random.uniform(0, 0.2 * (2 ** n))
        await asyncio.sleep(delay)
```

**What a proxy/LB changes about everything above:** it terminates TLS (so your app sees plaintext and must read `X-Forwarded-Proto`), it may downgrade h2 to h1 on the backhaul (losing multiplexing and pseudo-header casing), it rewrites or *drops* unknown headers, it enforces its own header/body size caps, it has an idle timeout that must be smaller than your backend's, it buffers responses by default (nginx `proxy_buffering on` — 🔴 breaks SSE and streaming until you turn it off), and it may normalize your URL (collapsing `//`, decoding `%2F`, sorting query params for cache keys). ⚠️ Every one of these has caused a "works locally, fails in prod" incident.

### 2.13 Debugging HTTP at 3am

```bash
# 1. What actually went over the wire, with timings
curl -sv --http2 https://api.shopwire.com/v1/orders/ord_01J8Y3 \
  -H 'Authorization: Bearer …' \
  -w '\nver=%{http_version} code=%{response_code} dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} reused=%{num_connects}\n' \
  -o /dev/null

# 2. Force a protocol to isolate an h2/h3 bug
curl --http1.1 …   curl --http2 …   curl --http3 …

# 3. Frame-level trace (curl >= 8.3)
curl --trace-config all --trace-time -v https://api.shopwire.com/v1/orders

# 4. Is it the cache or the origin?
curl -sI https://api.shopwire.com/v1/products/sku-114 | grep -iE 'age|cache|etag|vary|cf-cache-status|x-cache'

# 5. Prove a conditional request works
curl -sI -H 'If-None-Match: "v7-a3f9c1"' https://api.shopwire.com/v1/products/sku-114 | head -1
# HTTP/2 304
```

**A worked session.** Symptom: "the mobile app shows stale prices for some users, but curl always looks right."

1. `curl -sI` on the endpoint → `200`, `Cache-Control: public, max-age=300`, **no `Vary`**. Suspicious.
2. Replay the *app's* exact headers: `curl -sI -H 'Accept-Encoding: gzip' -H 'X-App-Version: 4.2' …` → `Age: 271`, `x-cache: HIT`.
3. Diff the two requests. The app sends `Accept-Language: de-DE`; the API localizes prices per locale and **never declares `Vary: Accept-Language`**. The CDN stores one entry per URL, so whoever misses first pins the locale for 300 s for everyone at that POP. 🎯 That's the Vary trap, exactly.
4. Fix: `Vary: Accept-Language, Accept-Encoding` — and then measure the hit-rate cost (5 locales → up to 5× the cache entries). Better fix: put the locale in the **URL** (`/v1/de-DE/products/sku-114`) so the cache key is explicit and hit rate stays predictable.
5. Verify with a purge and two curls from different POPs; confirm `x-cache: MISS` then `HIT` with the right body.

Tooling beyond curl: **httpie** (`http -v POST :8080/v1/orders < order.json`) for readable ad-hoc calls; **mitmproxy** (`mitmproxy --mode reverse:https://api.shopwire.com --set stream_large_bodies=1m`) to intercept, edit, and replay a live client's traffic — the fastest way to reproduce a mobile bug; **`nghttp -nv`** for raw h2 frames; **Wireshark** with `SSLKEYLOGFILE=/tmp/keys.log` exported before launching curl/Chrome (it decrypts TLS *and* QUIC, and its `http2`/`http3` dissectors show flow-control windows when you suspect a stall); **browser devtools** Network tab with the `Protocol`, `Priority`, and `Connection ID` columns enabled — identical Connection IDs prove h2 reuse, differing ones prove you're burning handshakes.

📐 Three log fields that pay for themselves: upstream connect/TTFB times (nginx `$upstream_connect_time $upstream_header_time $upstream_response_time`), the negotiated protocol, and whether the connection was reused. Nine out of ten "the API got slow" tickets are answered by those three numbers before you open a profiler.


---

## 3. REST in Exhaustive Depth

### 3.1 What REST actually is

REST is not "JSON over HTTP". It is an *architectural style* — a named set of constraints Roy Fielding extracted in his 2000 dissertation to explain why the Web scaled when nothing else did. Constraints are subtractive: each one removes freedom from the architect and buys a property in return.

| Constraint | What you give up | What you buy |
|---|---|---|
| **Client–server** | Coupling UI to storage | Independent evolution, independent scaling |
| **Stateless** | Server-side session affinity | Any node can serve any request → horizontal scale, trivial failover |
| **Cacheable** | Freedom to make every response unique | Elimination of entire request classes (CDN, browser, reverse proxy) |
| **Uniform interface** | Bespoke, efficient, per-app protocols | Intermediaries that understand your traffic without knowing your domain |
| **Layered system** | Direct client→origin visibility | Proxies, gateways, WAFs, load balancers, TLS termination |
| **Code-on-demand** (optional) | — | Client extensibility (this is `<script>`; almost nobody uses it in APIs) |

The uniform interface has four sub-constraints, and this is where the interview points live: (1) **identification of resources** via URI, (2) **manipulation through representations** — you never edit the resource, you PUT a *representation* of desired state, (3) **self-descriptive messages** — the message carries everything needed to process it (method, `Content-Type`, cache directives), (4) **hypermedia as the engine of application state** (HATEOAS).

🎯 The honest truth: **almost nothing marketed as REST is RESTful.** By Fielding's own 2008 blog post ("REST APIs must be hypertext-driven"), an API without hypermedia controls is not REST. Practically every API you have used — Stripe, GitHub, Twilio, AWS — fails that test. That is *mostly fine*, because the constraints that pay the rent are statelessness, cacheability and the uniform interface. Hypermedia pays off only in narrow cases (§3.17). What you should refuse to compromise on is statelessness and correct method/status semantics, because those are what let a CDN, a retry library and a load balancer do their jobs without reading your docs.

⚠️ Statelessness is violated more subtly than by sessions. Sticky-session-dependent caches, "wizard step stored in server memory", and pagination cursors that reference a server-side snapshot are all stateful. The test: can request N+1 land on a cold node in another AZ and still be correct?

**Richardson Maturity Model** — a practical ladder (Leonard Richardson, 2008):

- **Level 0 — Swamp of POX**: one URI, one verb. `POST /api` with `{"op":"getOrder"}`. This is RPC with extra steps (see section 1).
- **Level 1 — Resources**: many URIs, still one verb. `POST /orders/1234/get`.
- **Level 2 — HTTP verbs + status codes**: `GET /orders/1234` → `200`, `DELETE` → `204`, `POST` → `201 + Location`. **This is where 95% of good APIs live and where you should aim.**
- **Level 3 — Hypermedia controls**: responses carry links describing what you may do next.

📐 Target Level 2 everywhere; add Level 3 selectively for workflow-heavy resources. Levels are not "maturity" in a moral sense — Level 3 costs client complexity and buys evolvability you may never spend.

### 3.2 Resource modelling: nouns, not verbs

Start from the domain, not the database. A resource is *anything worth naming and referencing with a URI*: an `Order`, a `Payment`, a `Refund`, a `ShipmentLabel`, a `Report`. Your tables are an implementation detail; a resource may span three tables or none.

Three shapes:

- **Collection** — `/orders`. Supports `GET` (list) and `POST` (create). Plural noun.
- **Singleton** — `/orders/{id}`, or a genuinely single instance like `/users/me/preferences`. Supports `GET`, `PUT`/`PATCH`, `DELETE`.
- **Sub-resource** — `/orders/{id}/line_items`, `/orders/{id}/line_items/{lineId}`. Use when the child has no meaningful identity outside the parent, or when the parent is the natural authorization boundary.

🎯 **The classic question: how do you model a verb?** "Send email", "transfer money", "cancel order", "retry job", "publish article". Three techniques, in order of preference:

**1. Promote the action to a resource (the action has a lifecycle and an audit trail).**

```
POST /v1/transfers            → 201 Created, Location: /v1/transfers/tr_9fK2
GET  /v1/transfers/tr_9fK2    → 200 {"status":"settled", ...}
POST /v1/emails               → 202 Accepted, Location: /v1/emails/em_44a
POST /v1/orders/ord_18/refunds → 201 Created
```

"Transfer money" is not a verb; it is the creation of a **Transfer**. This is correct *and* useful: transfers have status, failure reasons, timestamps, and can be listed. The rule of thumb: **if the business would ever ask "show me all the times we did X", X is a resource.**

**2. Model the state change as a sub-resource whose existence encodes the transition.**

```http
POST /v1/orders/ord_18/cancellation HTTP/1.1
Content-Type: application/json

{"reason": "customer_request"}
```
→ `201 Created` with the cancellation record, and the order now reads `"status":"cancelled"`. `GET /v1/orders/ord_18/cancellation` → `200` or `404` tells you whether it happened. This beats `PATCH {"status":"cancelled"}` because a cancellation carries its own payload (reason, actor, refund policy) and because it is a *guarded transition*, not a field assignment.

**3. Last resort — a controller sub-resource with a verb segment.** `POST /v1/jobs/{id}/actions/retry`. Google's AIP-136 calls these "custom methods" and writes them `POST /v1/jobs/{id}:retry`. Use them when the operation is genuinely stateless and record-free (`:validate`, `:preview`, `:test`). Do not let this become the default — a URI space full of `:doThing` is Level 1.

⚠️ Do **not** model actions as `GET /orders/123/cancel`. A prefetching browser, a link scanner, or an over-eager corporate proxy will fire it. GET must be safe (RFC 9110 §9.2.1); the whole caching and retry ecosystem assumes it.

**Composite resources.** Clients frequently need "order + customer + shipping status" in one round trip. Do not force three calls on a mobile client on a 300 ms RTT link. Options: a purpose-built resource (`GET /v1/checkout_summaries/{orderId}`), or a controlled `?expand=` / `?include=` mechanism (§3.12). A backend-for-frontend that composes internal REST calls is legitimate architecture, not a smell.

**Resource vs representation.** The resource is the concept (order ord_18). The representation is bytes in a format. The same resource can be `application/json`, `text/csv`, `application/pdf`, or `application/vnd.acme.order+json;version=3`. `Accept` selects; `Content-Type` describes; `Vary: Accept` tells caches the choice mattered. This distinction is the whole basis of media-type versioning (§3.16) and of content negotiation.

### 3.3 URI design in full

Rules, each with a reason:

| Decision | Rule | Why |
|---|---|---|
| Case | `lower_snake` or `lower-kebab`, never `camelCase` | Hosts are case-insensitive, paths are not; mixed case guarantees a 404 support ticket. Kebab is the web convention. |
| Plurality | **Always plural collections** (`/orders`, `/people`) | `/order/18` vs `/orders` inconsistency is the #1 client bug. Pick plural and never think again. |
| Trailing slash | Pick one, 301 the other | `/orders` and `/orders/` are *different URIs* (RFC 3986). Redirect, don't serve both — duplicate cache entries and duplicate ETags. |
| Verbs in path | No, except controller sub-resources (§3.2) | Method is the verb. |
| File extensions | No `.json` — use `Accept` | Extensions bypass conneg and pollute the URI space. |
| Nesting depth | **Max 2 levels below the root collection** | `/orders/{id}/line_items/{lid}` is fine; `/customers/{c}/orders/{o}/line_items/{l}/taxes/{t}` is a maintenance disaster. |

⚠️ **When to stop nesting**: once a child has a globally unique ID, give it a top-level home. Expose `/v1/line_items/{lid}` and keep `/v1/orders/{oid}/line_items` as a *filtered view* of the collection. Deep nesting forces the client to remember ancestry it doesn't have, and it forces you to validate that the child actually belongs to the parent on every request (which you must do anyway — see BOLA, section 4).

**Identifiers** — this is a security decision as much as a design one.

| Scheme | Sortable | Leaks count/rate | Size (text) | Notes |
|---|---|---|---|---|
| Sequential int | Yes | **Yes** 🎯 | 1–10 B | Enumeration + German-tank-problem business intel leak |
| UUIDv4 (RFC 9562) | No | No | 36 B | Random index inserts → B-tree page splits 🔴 |
| **UUIDv7** (RFC 9562, 2024) | Yes (time-prefixed) | Timestamp only | 36 B | Best default: index locality *and* unguessability |
| ULID | Yes | Timestamp only | 26 B | Crockford base32, same idea, not an RFC |
| Prefixed opaque (`ord_7fKq2P`) | Depends | No | ~20 B | Stripe-style; the prefix makes logs, support tickets and type errors self-explaining 🎯 |
| Slug (`/articles/rest-in-depth`) | — | No | var | Only for human-facing, mutable-with-redirect content |

🎯 The enumeration risk is real: exposing `/v1/orders/10041` invites a script to walk `10042…`. Authorization must still be enforced per object (never rely on unguessable IDs as an access control — that is "security by obscurity"), but non-sequential IDs turn a catastrophic scrape into a targeted attack. Use UUIDv7 in the database, present a prefixed base62 encoding at the edge.

**Where does a parameter go?**

- **Path** — identifies the resource, is hierarchical, is required. `/v1/orders/{orderId}`.
- **Query** — filters, sorts, paginates, shapes a *collection*. Optional by definition; changing it must never change *which* resource, only *which subset/projection*. `?status=paid&limit=25`.
- **Header** — protocol-level metadata that intermediaries may act on: `Authorization`, `Accept`, `If-Match`, `Idempotency-Key`, `Accept-Language`. 📐 Practical header limits: nginx `large_client_header_buffers` default **8 KB per header line**; ALB 16 KB total; Node's default `--max-http-header-size` is **16 KB**. Never put anything large or unbounded in a header.
- **Body** — the representation, plus large/structured inputs. If your filter grammar exceeds a sane URL length (📐 keep URLs under **2 KB**; IE's 2,083 is dead but proxies still truncate), you need a *search resource*: `POST /v1/orders/searches` → `201` + a result resource, which is also cacheable and shareable.

### 3.4 Method semantics applied

📐 Memorize this table (RFC 9110 §9.3):

| Method | Safe | Idempotent | Cacheable | Body in request | Typical success |
|---|---|---|---|---|---|
| GET | ✅ | ✅ | ✅ | No (undefined) | 200, 206, 304 |
| HEAD | ✅ | ✅ | ✅ | No | 200 (no body) |
| POST | ❌ | ❌ | Only w/ explicit freshness | Yes | 201 + `Location`, 200, 202, 204 |
| PUT | ❌ | ✅ | ❌ | Yes | 200, 201, 204 |
| PATCH (RFC 5789) | ❌ | ❌* | ❌ | Yes | 200, 204 |
| DELETE | ❌ | ✅ | ❌ | Discouraged | 204, 200, 202 |
| OPTIONS | ✅ | ✅ | ❌ | No | 204 + `Allow` |

\* PATCH is idempotent *if your patch format makes it so*. JSON Merge Patch usually is; JSON Patch with `{"op":"add","path":"/tags/-"}` is not.

**PUT vs PATCH vs POST**, worked:

```http
PUT /v1/orders/ord_18/shipping_address HTTP/1.1
Content-Type: application/json
If-Match: "W/\"v7\""

{"line1":"221B Baker St","city":"London","postal_code":"NW1 6XE","country":"GB"}
```
PUT **replaces the entire representation at that URI**. Omitting `line2` deletes `line2`. That is the contract, and it is why PUT is idempotent: send it five times, same final state. ⚠️ The most common REST bug in the wild is a "PUT" handler that merges instead of replaces — now your clients cannot ever clear a field, and your API is a lie.

PATCH applies a *diff* (§3.5). POST is the catch-all: unsafe, non-idempotent, creates subordinate resources, or invokes a process.

**DELETE semantics.** `DELETE /v1/orders/ord_18` → `204 No Content`. A second DELETE: **`204` again is the idempotent-friendly answer** if you can't distinguish "never existed" from "already deleted"; `404` is defensible and equally common. Pick one, document it, and make sure your client retry logic doesn't treat the second response as a failure. If deletion is asynchronous, return `202 Accepted` + an operation resource (§3.13).

**Soft deletes**: if a resource is soft-deleted, `GET` should return **`410 Gone`** (permanent, cacheable, semantically precise) rather than `404`, and the row stays for audit. ⚠️ Soft-delete leaks: uniqueness constraints (`UNIQUE(email)` blocks re-registration), list queries that forget `WHERE deleted_at IS NULL`, and analytics that double-count. Use a partial index: `CREATE UNIQUE INDEX ON users (email) WHERE deleted_at IS NULL;`.

### 3.5 Idempotency-Key: the pattern that makes POST safe to retry 🎯

The problem: client POSTs a payment, the response is lost to a TCP reset, the client retries, you charge twice. HTTP gives you no protocol-level fix for POST. The industry answer (Stripe 2015, now the IETF draft `draft-ietf-httpapi-idempotency-key-header`) is a client-generated key.

Wire contract:

```http
POST /v1/orders HTTP/1.1
Idempotency-Key: 019548ab-4d0d-7cd7-9f1a-6b1f0e2c33aa
Content-Type: application/json

{"customer_id":"cus_88","currency":"USD","items":[{"sku":"KB-01","qty":1}]}
```

Server obligations: (1) store the key scoped to **(tenant, endpoint, key)**; (2) fingerprint the request so a reused key with a different body is rejected, not silently replayed; (3) handle the concurrent in-flight case; (4) replay the *exact* original response, status and all; (5) expire keys (📐 Stripe: 24 h; pick 24 h–7 d).

```sql
CREATE TABLE idempotency_keys (
  tenant_id     uuid        NOT NULL,
  endpoint      text        NOT NULL,          -- "POST /v1/orders"
  key           text        NOT NULL,
  fingerprint   bytea       NOT NULL,          -- sha256(canonical request)
  state         text        NOT NULL,          -- 'in_flight' | 'completed'
  status_code   int,
  headers       jsonb,
  body          bytea,
  created_at    timestamptz NOT NULL DEFAULT now(),
  expires_at    timestamptz NOT NULL,
  PRIMARY KEY (tenant_id, endpoint, key)
);
CREATE INDEX ON idempotency_keys (expires_at);   -- for the reaper
```

```ts
// Fastify + node-postgres. Register as a preHandler on unsafe routes.
import type { FastifyInstance, FastifyReply, FastifyRequest } from 'fastify';
import { createHash } from 'node:crypto';
import type { Pool } from 'pg';

const TTL_HOURS = 24;

function fingerprint(req: FastifyRequest): Buffer {
  // Canonicalize: method, path, and the raw body bytes. Do NOT include volatile
  // headers (Date, User-Agent, traceparent) or you will never get a replay hit.
  const h = createHash('sha256');
  h.update(req.method).update('\n').update(req.routeOptions.url ?? req.url).update('\n');
  h.update(req.rawBody ?? Buffer.alloc(0));      // capture via addContentTypeParser
  return h.digest();
}

export function idempotency(pool: Pool) {
  return async function (req: FastifyRequest, reply: FastifyReply) {
    const key = req.headers['idempotency-key'];
    if (typeof key !== 'string') {
      // Opinion: REQUIRE the header on money-moving endpoints. 400 beats a double charge.
      return reply.code(400).type('application/problem+json').send({
        type: 'https://api.acme.com/problems/idempotency-key-required',
        title: 'Idempotency-Key header is required', status: 400,
      });
    }
    if (key.length > 255) return reply.code(400).send({ title: 'Idempotency-Key too long' });

    const tenant = req.user!.tenantId;
    const endpoint = `${req.method} ${req.routeOptions.url}`;
    const fp = fingerprint(req);

    // Atomic claim. ON CONFLICT DO NOTHING => we know instantly if we won the race.
    const claim = await pool.query(
      `INSERT INTO idempotency_keys (tenant_id, endpoint, key, fingerprint, state, expires_at)
       VALUES ($1,$2,$3,$4,'in_flight', now() + interval '${TTL_HOURS} hours')
       ON CONFLICT (tenant_id, endpoint, key) DO NOTHING
       RETURNING 1`, [tenant, endpoint, key, fp]);

    if (claim.rowCount === 1) {
      req.idem = { tenant, endpoint, key };       // fresh request: proceed, persist later
      return;
    }

    const { rows: [prior] } = await pool.query(
      `SELECT fingerprint, state, status_code, headers, body
         FROM idempotency_keys WHERE tenant_id=$1 AND endpoint=$2 AND key=$3`,
      [tenant, endpoint, key]);

    if (!prior.fingerprint.equals(fp)) {
      // Same key, different payload => client bug. Never replay; never execute.
      return reply.code(422).type('application/problem+json').send({
        type: 'https://api.acme.com/problems/idempotency-key-reuse',
        title: 'Idempotency-Key was already used with a different request body',
        status: 422, idempotency_key: key,
      });
    }
    if (prior.state === 'in_flight') {
      // Concurrent duplicate. 409 + Retry-After; do NOT block a worker waiting on it.
      return reply.code(409).header('Retry-After', '1').type('application/problem+json').send({
        type: 'https://api.acme.com/problems/idempotency-in-flight',
        title: 'A request with this Idempotency-Key is still being processed', status: 409,
      });
    }
    // Replay: byte-identical response, plus a hint so clients can tell.
    reply.header('Idempotent-Replayed', 'true');
    for (const [k, v] of Object.entries(prior.headers ?? {})) reply.header(k, v as string);
    return reply.code(prior.status_code).send(prior.body);
  };
}

export function persistIdempotentResponse(pool: Pool) {
  return async function (req: FastifyRequest, reply: FastifyReply, payload: Buffer | string) {
    if (!req.idem) return payload;
    // 5xx should NOT be recorded — the client must be allowed to retry into a fresh attempt.
    if (reply.statusCode >= 500) {
      await pool.query(`DELETE FROM idempotency_keys WHERE tenant_id=$1 AND endpoint=$2 AND key=$3`,
        [req.idem.tenant, req.idem.endpoint, req.idem.key]);
      return payload;
    }
    await pool.query(
      `UPDATE idempotency_keys SET state='completed', status_code=$4, headers=$5, body=$6
        WHERE tenant_id=$1 AND endpoint=$2 AND key=$3`,
      [req.idem.tenant, req.idem.endpoint, req.idem.key, reply.statusCode,
       JSON.stringify({ location: reply.getHeader('location') ?? undefined }),
       Buffer.from(payload as string)]);
    return payload;
  };
}
```

⚠️ **The atomicity trap**: if the key row and the business row are written in *different* transactions, a crash between them produces either a lost replay (double charge) or a poisoned key (permanent 409). Either write both in one DB transaction, or make the business write itself idempotent (unique constraint on `(tenant, idempotency_key)` on the `orders` table) and treat the key table as a cache. The second is more robust and is what I ship.

⚠️ Never derive the key server-side from the payload hash — two legitimately identical orders one second apart are a real thing (buy the same coffee twice). The key is the *client's* statement of intent.

### 3.6 Bulk and batch operations

Three designs, and they are not interchangeable:

| Design | Shape | Atomicity | Status code | Use when |
|---|---|---|---|---|
| **Batch endpoint** | `POST /v1/orders/batch` with `{"items":[...]}` | All-or-nothing (one txn) | `201` or `4xx` | Small N (📐 ≤100), atomic semantics required |
| **Multi-status** | `POST /v1/orders/batch` | Per-item | **`207 Multi-Status`** (RFC 4918) | Partial success acceptable, N ≤ ~1,000 |
| **Async job resource** | `POST /v1/order_imports` → `202` | Per-item, eventual | `202 Accepted` + operation resource | N large or work is slow 🔴 |

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/json

{"results":[
  {"index":0,"status":201,"location":"/v1/orders/ord_7a1","id":"ord_7a1"},
  {"index":1,"status":422,"error":{"type":"https://api.acme.com/problems/validation",
     "title":"Validation failed","errors":[{"field":"items[0].qty","code":"min","message":"must be >= 1"}]}}
]}
```

⚠️ `207` was defined for WebDAV; some clients and gateways treat any non-2xx-family-looking code oddly, and *every* naive client library will call `res.ok` and move on while half your batch failed. If you use 207, say so loudly in the docs and consider returning `200` with an explicit `"failed_count"` instead. 🔴 Never let a batch endpoint be unbounded — a 50,000-item batch is a denial-of-service vector against your own database.

### 3.7 PATCH, properly

`PATCH` (RFC 5789) says: the body is a *patch document* whose media type defines the semantics. It does **not** mean "JSON with the fields I want to change" — that's an ad-hoc convention, and it's fine as long as you name it honestly.

| Format | Media type | RFC | Can set null | Can delete | Arrays | Idempotent | Human-readable |
|---|---|---|---|---|---|---|---|
| Ad-hoc partial | `application/json` | — | ⚠️ ambiguous | ❌ | Replace whole | Yes | ✅✅ |
| **JSON Merge Patch** | `application/merge-patch+json` | **7396** | ❌ (null = delete) | ✅ (via null) | Replace whole | Yes | ✅✅ |
| **JSON Patch** | `application/json-patch+json` | **6902** | ✅ | ✅ (`remove`) | Element ops (`/tags/0`, `/tags/-`) | Not always | ❌ |

**JSON Merge Patch** — recursive merge; `null` means *remove this member*.

```http
PATCH /v1/orders/ord_18 HTTP/1.1
Content-Type: application/merge-patch+json
If-Match: "v7"

{"note":"gift wrap","shipping_address":{"line2":null},"metadata":{"campaign":"BF24"}}
```

⚠️ **The null trap**: with merge-patch you can never *set* a field to JSON null, only delete it. If your domain distinguishes "unset" from "explicitly null" (a nullable `cancelled_at`), merge-patch cannot express it. Also note merge-patch **replaces arrays wholesale** — there is no way to append one line item.

```python
# RFC 7396 §2 — the reference algorithm, verbatim in Python. Sixteen lines.
def merge_patch(target, patch):
    if not isinstance(patch, dict):
        return patch                       # scalar/array patch replaces target entirely
    if not isinstance(target, dict):
        target = {}
    for key, value in patch.items():
        if value is None:
            target.pop(key, None)          # null => delete member
        else:
            target[key] = merge_patch(target.get(key), value)
    return target
```

**JSON Patch** — an ordered array of operations over JSON Pointers (RFC 6901). Precise, testable, ugly.

```python
from fastapi import APIRouter, Header, HTTPException, Request
import jsonpatch, jsonschema          # pip install jsonpatch jsonschema

router = APIRouter()

@router.patch("/v1/orders/{order_id}")
async def patch_order(order_id: str, request: Request,
                      if_match: str | None = Header(default=None)):
    ct = request.headers.get("content-type", "").split(";")[0]
    order, etag = await load_order(order_id)              # etag = 'W/"v7"'
    if if_match is None:
        raise HTTPException(428, "If-Match required")     # RFC 6585
    if if_match != etag:
        raise HTTPException(412, "Precondition Failed")

    body = await request.json()
    if ct == "application/merge-patch+json":
        candidate = merge_patch(dict(order), body)
    elif ct == "application/json-patch+json":
        # ["op":"test"] lets the CLIENT assert preconditions on individual fields.
        candidate = jsonpatch.JsonPatch(body).apply(dict(order))
    else:
        raise HTTPException(415, "Unsupported patch media type")

    # ALWAYS validate the RESULT against the resource schema, never the patch.
    jsonschema.validate(candidate, ORDER_SCHEMA)          # JSON Schema 2020-12
    forbid_immutable_changes(order, candidate)            # id, created_at, tenant_id, totals
    return await save_order(candidate, expected_version=7)
```

🎯 **Which to choose?** Default to **JSON Merge Patch** for CRUD-ish resources — clients understand it without a library, and it maps to `UPDATE ... SET` naturally. Reach for **JSON Patch** only when you need array element operations or client-side `test` preconditions (financial ledgers, collaborative documents). Advertise support with `Accept-Patch: application/merge-patch+json` on `OPTIONS` and on `405` responses. And whatever you do: **validate the post-patch document**, not the patch — otherwise a merge-patch can walk your resource into an invalid state one field at a time.

### 3.8 Response design

**Status code decision tree** (for a request that reached your handler):

```
Did it succeed?
├─ yes
│  ├─ created a new resource?              → 201 + Location (+ body: the resource)
│  ├─ accepted for later processing?       → 202 + Location: /operations/{id}
│  ├─ nothing to return?                   → 204 (DELETE, PUT with Prefer: return=minimal)
│  ├─ partial content (Range)?             → 206 + Content-Range
│  └─ otherwise                            → 200
└─ no
   ├─ client's fault (4xx)
   │  ├─ malformed syntax / unparseable JSON        → 400
   │  ├─ no/bad credentials                         → 401 + WWW-Authenticate
   │  ├─ authenticated but not permitted            → 403
   │  ├─ resource doesn't exist (or you're hiding it)→ 404
   │  ├─ existed, permanently gone                  → 410
   │  ├─ method not allowed on this URI             → 405 + Allow
   │  ├─ can't produce an acceptable representation → 406
   │  ├─ unsupported request Content-Type           → 415
   │  ├─ state conflict (duplicate, wrong state)    → 409
   │  ├─ syntactically fine, semantically invalid   → 422 Unprocessable Content
   │  ├─ If-Match failed                            → 412
   │  ├─ precondition required but absent           → 428
   │  ├─ rate limited                               → 429 + Retry-After
   │  └─ body too large                             → 413 Content Too Large
   └─ your fault (5xx)
      ├─ unhandled                                  → 500
      ├─ upstream returned garbage                  → 502
      ├─ shedding load / draining / maintenance     → 503 + Retry-After
      └─ upstream timed out                         → 504
```

📐 RFC 9110 renamed several: 413 is *Content Too Large*, 414 *URI Too Long*, 422 *Unprocessable Content*. 🎯 The 400-vs-422 line: **400 = I can't parse it. 422 = I parsed it and it's wrong.** The 401-vs-403 line: **401 = who are you? 403 = I know who you are and the answer is no.**

**Envelopes: take a position.** 🎯 My position, and I'll defend it:

- **Single resources: bare body.** `GET /v1/orders/ord_18` → the order object at the top level. An envelope adds a `.data` every client must unwrap forever, for zero information.
- **Collections: envelope, always.** You need somewhere to put pagination and it cannot be a bare array. Also: 🎯 a top-level JSON array is a historical JSON-hijacking hazard and, more practically, it forecloses ever adding metadata without a breaking change.
- **Errors: `application/problem+json`** (§3.9), never a 200 with `{"success":false}`. That pattern breaks every retry, alerting and caching layer in the stack and is the single most-punished mistake in API design reviews.

```json
{
  "data": [ { "id": "ord_18", "...": "..." } ],
  "pagination": { "next_cursor": "eyJrIjpbIjIwM…", "has_more": true }
}
```

**Field naming.** Pick `snake_case` (Stripe, GitHub, Slack) or `camelCase` (Google, Microsoft, most JS-first APIs) and enforce it in CI with a linter (see section 5). The only wrong answer is mixing them in one payload — which happens the moment someone serializes a Java DTO into a Python-flavoured API.

**Nulls vs omission.** Rule: **a field that is part of the schema is always present.** Use `null` for "known to be absent", omit only fields excluded by a sparse-fieldset request (§3.12). Omission-as-null forces defensive `?.` everywhere and makes JSON Schema `required` useless. Exception: enormously wide resources where wire size actually matters — then omit, and say so in the schema.

**Dates: RFC 3339, UTC, always.** ⚠️ `"2026-07-27T14:03:11.482Z"`. Not epoch millis (unreadable in logs, ambiguous units), not `"2026-07-27 14:03:11"` (no offset — is that Berlin or Bengaluru?), not RFC 2822. If the *user's* timezone matters (a calendar app), send the instant **plus** the IANA zone name: `{"starts_at":"2026-07-27T14:03:11Z","time_zone":"Europe/Berlin"}`. Date-only fields use `"2026-07-27"` (`format: date`) — a birthday is not an instant. Durations: ISO 8601 (`"P30D"`) or integer seconds with the unit in the field name (`ttl_seconds`).

**Money: never floats.** ⚠️ `0.1 + 0.2 === 0.30000000000000004` in IEEE-754 double, which is what `JSON.parse` gives you. Two acceptable patterns:

```json
{"amount": 129900, "currency": "JPY", "exponent": 0}
{"amount": "1299.00", "currency": "USD"}
```
Integer **minor units** (Stripe: `amount: 1299` = $12.99) is my default — it's exact, sortable and sums correctly in every language. ⚠️ The footgun is assuming exponent 2: JPY and KRW have **0** decimal places, BHD/KWD/JOD have **3**, and CLF has 4. Store the ISO 4217 exponent, or send it. If you must send decimals, send them as **strings** and parse with a decimal library (`decimal.Decimal`, `BigDecimal`, `decimal.js`).

**Enums and forward compatibility.** 🎯 Adding an enum value is a breaking change *for strict clients*. Defend on both sides: document that clients MUST tolerate unknown values (the **tolerant reader** rule), never generate client code that throws on unknown enum members, and where feasible pair the enum with a human string: `{"status":"partially_refunded","status_display":"Partially refunded"}`. In OpenAPI, consider `x-extensible-enum` (Zalando's convention) rather than a closed `enum` for values you expect to grow.

**Booleans**: prefer explicit state over `is_*` sprawl. Three booleans (`is_paid`, `is_shipped`, `is_cancelled`) encode 8 states of which 4 are illegal; one `status` enum encodes exactly the legal ones.

### 3.9 Errors: RFC 9457 Problem Details

RFC 9457 (2023) obsoletes RFC 7807. Media type `application/problem+json`. Members: `type` (URI, the *stable identity* of the problem kind), `title` (short human summary, same for every occurrence of a type), `status`, `detail` (this occurrence), `instance` (URI of this occurrence). Extensions are allowed and expected.

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
Content-Language: en

{
  "type": "https://api.acme.com/problems/validation-failed",
  "title": "Your request body failed validation",
  "status": 422,
  "detail": "2 fields were rejected.",
  "instance": "/v1/orders",
  "code": "validation_failed",
  "trace_id": "0af7651916cd43dd8448eb211c80319c",
  "errors": [
    { "pointer": "/items/0/quantity", "code": "min_value",
      "message": "must be greater than or equal to 1", "min": 1 },
    { "pointer": "/shipping_address/postal_code", "code": "format",
      "message": "not a valid postal code for country GB" }
  ]
}
```

🎯 Design notes: `type` URIs should **resolve to documentation** — that is the whole point, and it makes your errors self-onboarding. Add a short, stable, machine-readable `code` too: URIs are unwieldy in a client `switch`. Use **JSON Pointer** (RFC 6901) for field paths — it is unambiguous for nested arrays, unlike `"items.0.quantity"`. Include the W3C Trace Context `trace_id` so a support ticket becomes a one-click log query. ⚠️ RFC 9457 §3 warns: do not put confidential detail in `detail`, and note that `type` values are chosen by *you* — clients must not dereference them at runtime.

⚠️ **Never leak**: stack traces, SQL text or driver errors, internal hostnames/IPs, upstream vendor error bodies, file paths, the existence of resources the caller can't see (use 404 rather than 403 when the very existence is sensitive — see section 4), or *which* credential was wrong ("no such user" vs "bad password" is an account-enumeration oracle).

```ts
// Fastify: one place where every error becomes a Problem Detail.
class ApiError extends Error {
  constructor(readonly status: number, readonly type: string,
              readonly title: string, readonly extra: Record<string, unknown> = {}) { super(title); }
}

app.setErrorHandler((err, req, reply) => {
  const traceId = req.headers['traceparent']?.toString().split('-')[1];

  if (err instanceof ApiError) {
    return reply.code(err.status).type('application/problem+json')
      .send({ type: err.type, title: err.title, status: err.status,
              instance: req.url, trace_id: traceId, ...err.extra });
  }
  // Fastify's AJV validation errors -> field-level problem details.
  if (err.validation) {
    return reply.code(422).type('application/problem+json').send({
      type: 'https://api.acme.com/problems/validation-failed',
      title: 'Your request body failed validation', status: 422, instance: req.url,
      code: 'validation_failed', trace_id: traceId,
      errors: err.validation.map(v => ({
        pointer: v.instancePath || '/', code: v.keyword, message: v.message })),
    });
  }
  // Postgres unique violation -> 409, without echoing the constraint name.
  if ((err as any).code === '23505') {
    return reply.code(409).type('application/problem+json').send({
      type: 'https://api.acme.com/problems/duplicate-resource',
      title: 'A resource with these identifying values already exists',
      status: 409, code: 'duplicate_resource', trace_id: traceId });
  }
  req.log.error({ err, traceId }, 'unhandled');          // full detail to logs ONLY
  return reply.code(500).type('application/problem+json').send({
    type: 'about:blank', title: 'Internal Server Error', status: 500, trace_id: traceId });
});
```

📐 `type: "about:blank"` is the RFC-blessed way to say "nothing more than the status code" — use it for 500s, never for 4xx (clients need to distinguish your 400s).

### 3.10 Pagination in depth 🎯

**Offset/limit** — `GET /v1/orders?limit=25&offset=500000`. The database must produce and discard 500,000 rows.

📐 Real numbers, Postgres 16, `orders` table, 12 M rows, `CREATE INDEX ON orders (created_at DESC, id DESC)`, warm cache:

| Query | Rows examined | Latency |
|---|---|---|
| `ORDER BY created_at DESC, id DESC LIMIT 25 OFFSET 0` | 25 | **0.4 ms** |
| `... OFFSET 10000` | 10,025 | **12 ms** |
| `... OFFSET 500000` | 500,025 | **620 ms** 🔴 |
| `... OFFSET 5000000` | 5,000,025 | **6.1 s** 🔴🔴 |
| Keyset: `WHERE (created_at,id) < ($1,$2) ... LIMIT 25` | 25 | **0.4 ms** (flat) |

Offset is O(offset). It is also **incorrect under concurrent writes**: if a row is inserted at the head while a client walks pages, every subsequent page shifts by one and the client sees a duplicate; a deletion makes it skip a record silently.

**Keyset/cursor pagination** — remember the *last row's sort key* and seek past it. Requirements: (1) a **total order** — your sort column plus a unique tiebreaker (the primary key); (2) a matching composite index; (3) an **opaque, signed** cursor so clients can't forge or depend on the internals.

```go
// Go + chi + database/sql. Opaque HMAC-signed keyset cursor.
type cursor struct {
    V  int       `json:"v"`             // cursor format version — you WILL need this
    T  time.Time `json:"t"`             // created_at of the last row on the page
    ID string    `json:"id"`            // tiebreaker
    F  string    `json:"f"`             // hash of the filter set, to detect filter drift
}

func encodeCursor(c cursor, secret []byte) string {
    raw, _ := json.Marshal(c)
    mac := hmac.New(sha256.New, secret)
    mac.Write(raw)
    return base64.RawURLEncoding.EncodeToString(append(mac.Sum(nil)[:8], raw...))
}

func decodeCursor(s string, secret []byte) (cursor, error) {
    b, err := base64.RawURLEncoding.DecodeString(s)
    if err != nil || len(b) < 9 { return cursor{}, errBadCursor }
    sig, raw := b[:8], b[8:]
    mac := hmac.New(sha256.New, secret); mac.Write(raw)
    if !hmac.Equal(sig, mac.Sum(nil)[:8]) { return cursor{}, errBadCursor }  // tampered
    var c cursor
    if err := json.Unmarshal(raw, &c); err != nil || c.V != 1 { return cursor{}, errBadCursor }
    return c, nil
}

func listOrders(w http.ResponseWriter, r *http.Request) {
    limit := clampInt(r.URL.Query().Get("limit"), 25, 1, 100)   // ALWAYS clamp 🔴
    args := []any{r.Context().Value(ctxTenant), limit + 1}      // +1 = "has_more" probe
    where := "tenant_id = $1"
    if raw := r.URL.Query().Get("cursor"); raw != "" {
        c, err := decodeCursor(raw, hmacSecret)
        if err != nil { problem(w, 400, "invalid-cursor", "The cursor is malformed or expired"); return }
        if c.F != filterHash(r.URL.Query()) {
            problem(w, 400, "cursor-filter-mismatch", "Filters changed between pages"); return
        }
        where += " AND (created_at, id) < ($3, $4)"             // row-value comparison
        args = append(args, c.T, c.ID)
    }
    // The composite index makes this an index-only range scan: cost independent of depth.
    rows, err := db.QueryContext(r.Context(),
        `SELECT id, created_at, status, total_minor, currency FROM orders
          WHERE `+where+` ORDER BY created_at DESC, id DESC LIMIT $2`, args...)
    // ... scan into out []Order ...
    hasMore := len(out) > limit
    if hasMore { out = out[:limit] }
    resp := map[string]any{"data": out, "pagination": map[string]any{"has_more": hasMore}}
    if hasMore {
        last := out[len(out)-1]
        resp["pagination"].(map[string]any)["next_cursor"] =
            encodeCursor(cursor{V: 1, T: last.CreatedAt, ID: last.ID, F: filterHash(r.URL.Query())}, hmacSecret)
    }
    writeJSON(w, 200, resp)
}
```

🎯 Note the `(created_at, id) < ($3, $4)` **row-value comparison** — this is the trick. The naive `created_at < $3 OR (created_at = $3 AND id < $4)` is semantically identical but planners often refuse to use the composite index for it. Row-value syntax is standard SQL and is understood by Postgres and MySQL 8.

**Page tokens** (Google AIP-158 style) are keyset cursors by another name: `page_token` / `next_page_token`, opaque, with the same versioning discipline.

**Where do the links go?** RFC 8288 `Link` header vs body metadata:

```http
HTTP/1.1 200 OK
Link: <https://api.acme.com/v1/orders?cursor=eyJ2IjoxLCJ0Ijoi&limit=25>; rel="next",
      <https://api.acme.com/v1/orders?limit=25>; rel="first"
```

Headers are protocol-correct and work for non-JSON representations (CSV exports!). Body metadata is what 90% of clients actually read. **Do both** — it costs ~120 bytes.

**Total counts are expensive.** 🔴 `SELECT count(*) FROM orders WHERE tenant_id=$1 AND status='paid'` on 12 M rows is a full index scan: ~1.4 s and it *cannot* be cached per page. Options, in order: (a) don't return it — show "Load more" instead of page numbers; (b) return a capped count: `SELECT count(*) FROM (SELECT 1 FROM orders WHERE ... LIMIT 10001) t` → render "10,000+" (📐 ~9 ms); (c) an approximate count from `pg_class.reltuples` or the planner's estimate for the unfiltered case; (d) a maintained counter table, accepting the write contention. Make it opt-in: `?include_total=true`, and rate-limit it.

| Strategy | Deep-page cost | Stable under writes | Random access | Total count | Verdict |
|---|---|---|---|---|---|
| Offset/limit | O(offset) 🔴 | ❌ dupes/skips | ✅ page N | Easy but slow | Admin UIs, small tables only |
| **Keyset/cursor** | O(limit) ✅ | ✅ | ❌ | Hard | **Default for APIs** 🎯 |
| Page token | O(limit) ✅ | ✅ | ❌ | Hard | Same thing, Google naming |
| Snapshot/scroll (ES `search_after`, PIT) | O(limit) | ✅ frozen | ❌ | ✅ | Exports, search result sets |

⚠️ Cursor pagination breaks if the sort key is **mutable** (`updated_at DESC` — a row you already saw can jump ahead of you). For "recently updated" feeds either accept duplicates and dedupe client-side by ID, or paginate on an immutable sequence (a monotonic `xmin`-style change ID / outbox sequence).

### 3.11 Filtering, sorting, searching, field selection

Start with the boring grammar and stop there for as long as you can:

```
GET /v1/orders?status=paid&status=shipped         # repeated key = OR within a field
              &created_at[gte]=2026-07-01T00:00:00Z
              &created_at[lt]=2026-08-01T00:00:00Z
              &total_minor[gte]=5000
              &sort=-created_at,id                # '-' prefix = DESC, comma = tiebreakers
              &fields=id,status,total_minor,customer.name
              &expand=customer
              &limit=25
```

Rules: an allowlist of filterable fields (never reflect arbitrary column names into SQL — that's both injection surface and a full-table-scan generator), an allowlist of sortable fields **that have indexes**, and a bounded operator set (`eq, ne, gt, gte, lt, lte, in, contains, starts_with`).

🎯 **The RSQL/OData temptation.** Someone will propose `?filter=status==paid;total=gt=5000` (RSQL) or full OData `$filter`. Resist unless you are building a genuine data-access product. The costs: (1) every expressible query becomes a query you must make fast — you have handed clients the ability to write `WHERE lower(notes) LIKE '%x%'` against 12 M rows 🔴; (2) the grammar is now part of your public contract and you can never change the planner; (3) it defeats caching (unbounded URL cardinality) and rate-limit modelling. If you do it, impose: max query depth, max number of predicates (📐 ~10), mandatory statement timeout (`SET LOCAL statement_timeout = '3s'`), cost-based rejection via `EXPLAIN` before execution, and a hard rule that every leading predicate must be indexed.

**Full-text search** belongs behind its own resource (`GET /v1/orders/search?q=...` or `POST /v1/searches`), typically backed by Elasticsearch/OpenSearch, with its own relevance contract and its own pagination (`search_after`).

**Sparse fieldsets** (`?fields=`) cut payloads meaningfully — a 4 KB order shrinks to ~300 bytes for a list view. ⚠️ Two consequences: your cache key must include the `fields` parameter (`Vary` won't help — it's in the URL, so it's automatic, but your *application* cache must include it), and validation/schema generation must handle projections. `expand` is the inverse and is dangerous: `?expand=customer,customer.organization,items.product` is an N+1 generator. 📐 Cap expansion depth at 1–2 and resolve with batched loaders.

### 3.12 Concurrency control: ETag + If-Match

Lost update: Alice `GET`s order ord_18 (note = "gift"), Bob `GET`s it, Alice PATCHes `note`, Bob PATCHes `note` with his stale copy. Bob wins silently. Optimistic concurrency (RFC 9110 §8.8, §13.1) fixes this with two headers.

```http
GET /v1/orders/ord_18 HTTP/1.1

HTTP/1.1 200 OK
ETag: "7"
Cache-Control: private, no-cache
Content-Type: application/json

{"id":"ord_18","version":7,"status":"paid","note":"gift", ...}
```
```http
PATCH /v1/orders/ord_18 HTTP/1.1
If-Match: "7"
Content-Type: application/merge-patch+json

{"note":"gift wrap, blue"}

HTTP/1.1 412 Precondition Failed
Content-Type: application/problem+json
ETag: "9"

{"type":"https://api.acme.com/problems/stale-write","title":"The resource changed since you fetched it",
 "status":412,"code":"stale_write","current_etag":"\"9\"",
 "detail":"Re-fetch /v1/orders/ord_18 and re-apply your change."}
```
```http
PATCH /v1/orders/ord_18 HTTP/1.1        # no If-Match at all

HTTP/1.1 428 Precondition Required      # RFC 6585
{"type":"https://api.acme.com/problems/precondition-required",
 "title":"If-Match is required for updates to this resource","status":428}
```

📐 Syntax matters: ETags are **quoted strings**; `W/` prefix marks a weak validator. `If-Match: *` means "must exist"; `If-None-Match: *` on a PUT means "create only if absent" — the HTTP-native way to do a create-if-not-exists.

**What generates the ETag?**

| Source | Cost | Correct | Notes |
|---|---|---|---|
| **Row version counter** (`version` column, `UPDATE ... WHERE version = $n`) | Free | ✅ | 🎯 Best: the DB enforces it; the ETag is just the version rendered |
| Hash of the serialized body | CPU on every read | ✅ | Weak ETag territory; changes when serialization changes (⚠️ key order, added fields) |
| `updated_at` timestamp | Free | ⚠️ | Two writes inside the same clock tick collide; ⚠️ `Last-Modified` has **1-second** granularity |

The version-counter approach, end to end:

```sql
UPDATE orders SET note = $1, version = version + 1, updated_at = now()
 WHERE id = $2 AND tenant_id = $3 AND version = $4
RETURNING version;                       -- 0 rows => 412
```

⚠️ **ETag and gateways**: an intermediary that gzips your response may transform a strong ETag into a weak one (or, badly configured nginx, drop it entirely — `gzip` + `etag` historically stripped ETags). Verify end-to-end with `curl -sD- -o/dev/null --compressed`. Also: a *strong* ETag must change if a single byte of the representation changes — including when you add a field in a deploy. Serve **weak** ETags (`W/"v7"`) for concurrency control and don't pretend they're byte-exact.

**Last-write-wins** is a legitimate choice — for a `metadata` blob, a user's UI preferences, a heartbeat. Make it an *explicit, documented decision*, not an accident. The unacceptable state is "we didn't think about it."

### 3.13 Long-running operations

Anything over ~1 s of work should not hold a connection; anything over 30 s **cannot** (📐 AWS ALB idle timeout defaults to 60 s, API Gateway REST caps at **29 s**, Cloudflare at 100 s). The pattern:

```http
POST /v1/orders/exports HTTP/1.1
Content-Type: application/json
Prefer: respond-async                     # RFC 7240, optional

{"filters":{"created_at":{"gte":"2026-01-01T00:00:00Z"}},"format":"csv"}

HTTP/1.1 202 Accepted
Location: https://api.acme.com/v1/operations/op_3Kd91
Retry-After: 5
Content-Type: application/json

{"id":"op_3Kd91","status":"pending","created_at":"2026-07-27T14:03:11Z"}
```
```http
GET /v1/operations/op_3Kd91 HTTP/1.1

HTTP/1.1 200 OK
Retry-After: 10
{"id":"op_3Kd91","status":"running","progress":{"processed":41200,"total":128900}}
```
```http
HTTP/1.1 200 OK
{"id":"op_3Kd91","status":"succeeded","done":true,
 "result":{"href":"/v1/exports/exp_77","download_url":"https://…s3…?X-Amz-Expires=900"},
 "completed_at":"2026-07-27T14:06:44Z"}
```

🎯 The **operation resource** (Google AIP-151 `Operation`, Azure's `Operation-Location`/`Azure-AsyncOperation`) is the standard shape: an immutable ID, `done`, exactly one of `result` or `error`, and a `metadata`/`progress` blob. Note the failure encoding: a *failed operation* is still `200 OK` on the operation resource with `"status":"failed"` and an embedded Problem Details object — the HTTP status describes the fetch, not the job.

⚠️ Azure uses `Operation-Location`; Google returns the operation body; some APIs 303-redirect from the operation to the finished resource. Pick one and be consistent. If you use `Location` on the 202, be aware some HTTP clients (and every browser `fetch` with `redirect:'follow'`... on 3xx, not 202 — but plenty of SDKs) will misinterpret it; documenting the header explicitly is cheap insurance.

⚠️ Polling costs: 10,000 clients polling a 5-second job every 1 s = 50,000 requests per job. Enforce `Retry-After`, use exponential backoff in your SDKs, and return `304 Not Modified` with an ETag on unchanged operation state. Better: offer a webhook (`"callback_url"` on the create request) or SSE (see section 7) and let polling be the fallback.

### 3.14 Files: upload and download

**Small uploads (< ~5 MB): `multipart/form-data`** (RFC 7578) — one request carries metadata and bytes.

```bash
curl -X POST https://api.acme.com/v1/orders/ord_18/attachments \
  -H "Authorization: Bearer $TOKEN" \
  -F 'metadata={"kind":"invoice","filename":"INV-2026-0042.pdf"};type=application/json' \
  -F 'file=@INV-2026-0042.pdf;type=application/pdf'
```

🎯 **Anything larger: do not proxy bytes through your API.** Pre-signed URLs let the client talk to object storage directly — your app servers stop being a bandwidth bottleneck, your memory profile stops depending on file size, and your 60-second gateway timeout stops mattering. 🔴 A 2 GB upload through a Node process costs you the ingress bandwidth, the egress to S3, and a worker for minutes; through a pre-signed URL it costs one 200-byte JSON response.

```python
# FastAPI: three-step direct-to-S3 upload.
@app.post("/v1/uploads", status_code=201)
async def create_upload(req: CreateUpload, user=Depends(auth)):
    key = f"tenants/{user.tenant_id}/uploads/{uuid7()}/{sanitize(req.filename)}"
    url = s3.generate_presigned_url(
        "put_object",
        Params={
            "Bucket": BUCKET, "Key": key,
            "ContentType": req.content_type,                  # pinned: client can't lie later
            "ContentLength": req.size_bytes,                  # pinned: caps the upload 🔴
            "ChecksumSHA256": req.sha256_b64,                 # S3 rejects a corrupted body
            "ServerSideEncryption": "aws:kms",
        },
        ExpiresIn=900,                                        # 📐 15 min, not 7 days
    )
    upload = await db.create_upload(key=key, state="pending", owner=user.id)
    return {"id": upload.id, "upload_url": url, "method": "PUT", "expires_in": 900,
            "required_headers": {"Content-Type": req.content_type,
                                 "x-amz-checksum-sha256": req.sha256_b64}}

@app.post("/v1/uploads/{upload_id}/completion", status_code=200)
async def complete_upload(upload_id: str, user=Depends(auth)):
    up = await db.get_upload(upload_id, owner=user.id)
    head = s3.head_object(Bucket=BUCKET, Key=up.key)          # verify it actually landed
    if head["ContentLength"] > MAX_BYTES: raise ApiError(413, "file-too-large", ...)
    await scan_for_malware.delay(up.key)                      # never trust uploaded bytes ⚠️
    return await db.mark_uploaded(upload_id, size=head["ContentLength"], etag=head["ETag"])
```

⚠️ Pre-signed URL footguns: pin `Content-Type` and `Content-Length` in the signature or a client will upload 50 GB of `text/html` into your bucket; keep expiry short; never sign a key path the client controls verbatim (path traversal into another tenant's prefix); and *always* have a confirmation step — an object in the bucket with no database row is a leak and a cost.

**Resumable uploads**: for flaky mobile/desktop clients, use **tus 1.0** (`POST` to create with `Upload-Length`, then `PATCH` with `Upload-Offset` and `Content-Type: application/offset+octet-stream`, `HEAD` to discover the offset after a failure) — the IETF HTTPAPI working group is standardizing the same idea. Or S3 multipart uploads driven by per-part pre-signed URLs, which gets you resumability *and* parallelism for free.

**Downloads**: stream, never buffer.

```http
GET /v1/exports/exp_77/content HTTP/1.1
Range: bytes=0-1048575

HTTP/1.1 206 Partial Content
Accept-Ranges: bytes
Content-Range: bytes 0-1048575/524288000
Content-Length: 1048576
Content-Type: text/csv; charset=utf-8
Content-Disposition: attachment; filename="orders.csv"; filename*=UTF-8''orders%20%E2%80%94%20juli.csv
ETag: "sha256:9f2c…"
```

📐 `Content-Disposition` is RFC 6266; the `filename*` form is RFC 8187 percent-encoded UTF-8 and is what you need for non-ASCII names — send **both** parameters, ASCII fallback first. Range requests (RFC 9110 §14) are mandatory in practice for audio/video (seek) and hugely useful for resumable downloads; `Accept-Ranges: bytes` advertises support, `416 Range Not Satisfiable` rejects a bad range, and `If-Range` makes a resume safe against mid-flight changes. ⚠️ `Content-Disposition: inline` on user-uploaded HTML/SVG is stored XSS on your API's origin — force `attachment`, serve from a separate no-cookie domain, and send `X-Content-Type-Options: nosniff` (see section 4).

### 3.15 Versioning

| Strategy | Example | Cacheable | Client friction | Who uses it |
|---|---|---|---|---|
| **URI path** | `/v1/orders` | ✅ (distinct URIs) | Lowest — visible, curl-able, bookmarkable | Stripe(path+header), Twilio, GitHub(also), Slack, most of the industry |
| **Custom header** | `Acme-Version: 2026-07-01` | ⚠️ needs `Vary` | Medium; invisible in logs/browsers | **Stripe** (`Stripe-Version`, date-based), Shopify |
| **Media type** | `Accept: application/vnd.github+json; version=3` | ⚠️ needs `Vary: Accept` | Highest — most clients fight you | GitHub (historically), purists |
| **Query param** | `/orders?version=2` | ✅ | Low, but muddles cache keys and gets dropped by proxies | Azure (`?api-version=`), AWS |

🎯 **My recommendation: a coarse major version in the path (`/v1`) plus a fine-grained, date-based version header for behavioural changes.** The path version is for the rare "we redesigned the resource model" event (once every 3–5 years, if ever). The header version is for the weekly reality of "we changed the default of `expand`" — pin each account to the version it signed up with, let them upgrade explicitly, and keep a version-adapter chain server-side that transforms today's internal representation back into every supported historical shape. This is exactly Stripe's architecture and it is the only approach I have seen scale past a decade.

⚠️ Versioning *individual resources* (`/v1/orders`, `/v2/customers`) is a trap: clients now need a matrix, and cross-resource references break. Version the API surface, not the resource.

**Evolution instead of versioning.** Most changes need no version at all if you enforce two disciplines:

*Additive-only server changes*: add optional fields, add enum values (with tolerant readers), add endpoints, add optional query params. **Never**: remove or rename a field, change a type (`"total": 1299` → `"total": "12.99"` is breaking), tighten validation, change a default, change an error status code, change pagination defaults, or make an optional field required.

*Tolerant reader clients*: ignore unknown fields, don't break on unknown enum values, don't assume field order, don't assume ID format or length (⚠️ Stripe extended ID lengths and broke every client with a `VARCHAR(20)` column), don't parse opaque cursors or tokens.

**Retiring a version**, concretely:

```http
HTTP/1.1 200 OK
Deprecation: @1767225600                                     # RFC 9745, epoch seconds, @-prefixed
Sunset: Sat, 31 Dec 2026 23:59:59 GMT                        # RFC 8594, HTTP-date
Link: <https://docs.acme.com/migrations/v1-to-v2>; rel="deprecation"; type="text/html",
      <https://api.acme.com/v2/orders>; rel="successor-version"
Warning: 299 - "v1 of the Orders API is deprecated; migrate to v2 by 2026-12-31"
```

📐 The playbook: (1) ship v2 and dual-run; (2) set `Deprecation` + `Sunset` + docs link ≥ **6 months** ahead (12 for enterprise); (3) instrument per-client usage of the old version and email the top talkers by name; (4) run **brownouts** — return `410 Gone` for a scheduled 1 hour, then 4, then a day, each announced (this converts "we didn't know" into a calendar invite); (5) hard-off. ⚠️ `Warning` is deprecated by RFC 9111 — include it only for legacy tooling; `Deprecation` + `Sunset` + `Link` are the current, correct triple.

### 3.16 HATEOAS and hypermedia

The promise: the client knows exactly one URL and discovers everything else from link relations, so you can restructure your URI space, add workflow steps, and gate actions by permission without shipping a client.

Why it rarely pays: real clients are code, and code needs to *know what a link means* before it can use it. `rel="cancel"` still requires a human to write the "cancel" button. You end up coupling on link relations instead of URLs — a lateral move — while paying 2–5× payload size and a much harder client SDK story. 📐 A JSON:API document for a 300-byte order is routinely 1.5–2 KB.

Where it genuinely pays 🎯: **workflow/state-machine resources**. Payments (3-D Secure step-up, capture, refund), lending applications, KYC flows, checkout. The value is not URL discovery — it's that **the server tells the client which transitions are currently legal**, so the UI doesn't reimplement the state machine and drift from it.

```json
{
  "id": "ord_18", "status": "paid", "total_minor": 129900, "currency": "USD",
  "_links": {
    "self":       { "href": "/v1/orders/ord_18" },
    "customer":   { "href": "/v1/customers/cus_88" },
    "cancel":     { "href": "/v1/orders/ord_18/cancellation", "method": "POST" },
    "refund":     { "href": "/v1/orders/ord_18/refunds", "method": "POST" }
  }
}
```
The absence of `_links.cancel` means "you may not cancel this order right now" — because it already shipped, or because your token lacks `orders:cancel`. That single rule removes an entire class of client-side bugs.

| Format | Media type | Links | Embedding | Actions/forms | Verdict |
|---|---|---|---|---|---|
| **HAL** | `application/hal+json` | `_links` | `_embedded` | ❌ (HAL-FORMS adds them) | Lightest; a good "REST + links" default |
| **JSON:API 1.1** | `application/vnd.api+json` | `links`, `relationships` | `included` | ❌ | Opinionated: sparse fieldsets, includes, filtering, pagination all specified. Heavy, but you stop bikeshedding |
| **Siren** | `application/vnd.siren+json` | `links` | `entities` | ✅ `actions` with fields | Most complete hypermedia; least adoption |
| Plain JSON + `Link` header | `application/json` | RFC 8288 header | ❌ | ❌ | 🎯 80% of the value, 0% of the ceremony — my default |

### 3.17 The complete worked example: an Orders API 🎯

**Resource model.**

```
/v1/orders                          collection      GET (list), POST (create, idempotent)
/v1/orders/{orderId}                singleton       GET (ETag), PATCH (merge-patch + If-Match)
/v1/orders/{orderId}/line_items     sub-collection  GET, POST
/v1/orders/{orderId}/cancellation   transition      GET, POST  (201 = order is now cancelled)
/v1/orders/{orderId}/refunds        sub-collection  GET, POST  (a Refund is a first-class thing)
/v1/orders/exports                  process         POST -> 202 + /v1/operations/{id}
/v1/operations/{operationId}        operation       GET
```

Domain rules: an order is `pending → paid → shipped → delivered`, with `cancelled` reachable from `pending`/`paid` only. Money is integer minor units + ISO 4217. Every response carries `Trace-Id`.

```ts
// server.ts — Fastify 5 + node-postgres. Trimmed of imports/wiring; the semantics are the point.
import Fastify from 'fastify';
import type { Pool } from 'pg';

const app = Fastify({ logger: true, requestIdHeader: 'traceparent' });

// ---- Schemas (JSON Schema 2020-12; feeds AJV validation AND OpenAPI 3.1 — see section 5).
const OrderCreate = {
  type: 'object', additionalProperties: false,        // ⚠️ reject unknown fields on INPUT
  required: ['customer_id', 'currency', 'items'],
  properties: {
    customer_id: { type: 'string', pattern: '^cus_[0-9A-Za-z]{6,32}$' },
    currency:    { type: 'string', pattern: '^[A-Z]{3}$' },
    items: { type: 'array', minItems: 1, maxItems: 100, items: {
      type: 'object', additionalProperties: false, required: ['sku', 'quantity'],
      properties: { sku: { type: 'string', maxLength: 64 },
                    quantity: { type: 'integer', minimum: 1, maximum: 999 } } } },
    note:     { type: ['string', 'null'], maxLength: 500 },
    metadata: { type: 'object', maxProperties: 20, additionalProperties: { type: 'string' } },
  },
} as const;

const OrderPatch = {                                   // merge-patch: everything optional
  type: 'object', additionalProperties: false,
  properties: { note: { type: ['string', 'null'], maxLength: 500 },
                metadata: { type: 'object', maxProperties: 20 },
                shipping_address: { $ref: '#/components/schemas/Address' } },
} as const;

const etagOf = (version: number) => `W/"${version}"`;

// ---- POST /v1/orders : create, idempotent, 201 + Location -------------------
app.post('/v1/orders', {
  schema: { body: OrderCreate },
  preHandler: [authenticate, requireScope('orders:write'), idempotency(pool)],
  onSend: persistIdempotentResponse(pool),
}, async (req, reply) => {
  const body = req.body as OrderCreateBody;
  const priced = await priceOrder(body.items, body.currency);   // may throw 422 unknown_sku
  const order = await pool.transaction(async (tx) => {
    const o = await tx.insertOrder({
      tenantId: req.user.tenantId, customerId: body.customer_id,
      currency: body.currency, totalMinor: priced.totalMinor,
      status: 'pending', note: body.note ?? null, metadata: body.metadata ?? {},
      idempotencyKey: req.headers['idempotency-key'] as string,   // UNIQUE(tenant,key) 🎯
    });
    await tx.insertLineItems(o.id, priced.lines);
    await tx.enqueueOutbox('order.created', o);                   // transactional outbox, section 7
    return o;
  });
  return reply.code(201)
    .header('Location', `/v1/orders/${order.id}`)
    .header('ETag', etagOf(order.version))
    .send(render(order));
});

// ---- GET /v1/orders : cursor pagination + filtering -------------------------
app.get('/v1/orders', {
  schema: { querystring: {
    type: 'object', additionalProperties: false,
    properties: {
      status:  { type: 'array', items: { enum: ['pending','paid','shipped','delivered','cancelled'] } },
      customer_id: { type: 'string' },
      'created_at[gte]': { type: 'string', format: 'date-time' },
      'created_at[lt]':  { type: 'string', format: 'date-time' },
      limit:  { type: 'integer', minimum: 1, maximum: 100, default: 25 },  // 📐 clamp in schema
      cursor: { type: 'string', maxLength: 512 },
      fields: { type: 'string', maxLength: 200 },
      include_total: { type: 'boolean', default: false },
    } } },
  preHandler: [authenticate, requireScope('orders:read')],
}, async (req, reply) => {
  const q = req.query as ListQuery;
  const cur = q.cursor ? decodeCursor(q.cursor, SECRET, filterHash(q)) : null;  // 400 on tamper

  const { rows } = await pool.query(`
    SELECT id, status, currency, total_minor, customer_id, created_at, version
      FROM orders
     WHERE tenant_id = $1
       AND ($2::text[] IS NULL OR status = ANY($2))
       AND ($3::text   IS NULL OR customer_id = $3)
       AND ($4::timestamptz IS NULL OR created_at >= $4)
       AND ($5::timestamptz IS NULL OR created_at <  $5)
       AND ($6::timestamptz IS NULL OR (created_at, id) < ($6, $7))   -- keyset seek
     ORDER BY created_at DESC, id DESC
     LIMIT $8`,
    [req.user.tenantId, q.status ?? null, q.customer_id ?? null,
     q['created_at[gte]'] ?? null, q['created_at[lt]'] ?? null,
     cur?.t ?? null, cur?.id ?? null, q.limit + 1]);
  // index: CREATE INDEX ON orders (tenant_id, created_at DESC, id DESC) INCLUDE (status);

  const hasMore = rows.length > q.limit;
  const page = hasMore ? rows.slice(0, q.limit) : rows;
  const next = hasMore
    ? encodeCursor({ v: 1, t: page.at(-1)!.created_at, id: page.at(-1)!.id, f: filterHash(q) }, SECRET)
    : null;

  if (next) reply.header('Link', `<${absolute(req, { ...q, cursor: next })}>; rel="next"`);
  // 🔴 total is opt-in and CAPPED — an uncapped COUNT(*) is a 1.4s query on 12M rows.
  const total = q.include_total ? await cappedCount(req.user.tenantId, q, 10_000) : undefined;

  return reply.header('Cache-Control', 'private, no-store').send({
    data: page.map(r => project(render(r), q.fields)),
    pagination: { has_more: hasMore, next_cursor: next, ...(total !== undefined && { total }) },
  });
});

// ---- GET /v1/orders/{id} : ETag + conditional GET ---------------------------
app.get('/v1/orders/:orderId', { preHandler: [authenticate, requireScope('orders:read')] },
async (req, reply) => {
  const order = await loadOrder(req.params.orderId, req.user.tenantId);   // 404 if wrong tenant ⚠️
  const etag = etagOf(order.version);
  reply.header('ETag', etag).header('Cache-Control', 'private, no-cache');  // revalidate every time
  if (req.headers['if-none-match'] === etag) return reply.code(304).send(); // 📐 ~200B vs 4KB
  return reply.send(render(order));
});

// ---- PATCH /v1/orders/{id} : merge-patch + mandatory If-Match ---------------
app.addContentTypeParser('application/merge-patch+json', { parseAs: 'string' },
  (_req, body, done) => { try { done(null, JSON.parse(body as string)); } catch (e) { done(e as Error); } });

app.patch('/v1/orders/:orderId', {
  schema: { body: OrderPatch },
  preHandler: [authenticate, requireScope('orders:write')],
}, async (req, reply) => {
  if ((req.headers['content-type'] ?? '').split(';')[0] !== 'application/merge-patch+json')
    return reply.code(415).header('Accept-Patch', 'application/merge-patch+json')
      .type('application/problem+json').send({
        type: 'https://api.acme.com/problems/unsupported-patch-media-type',
        title: 'Use application/merge-patch+json', status: 415 });

  const ifMatch = req.headers['if-match'];
  if (!ifMatch) return reply.code(428).type('application/problem+json').send({
    type: 'https://api.acme.com/problems/precondition-required',
    title: 'If-Match is required for updates', status: 428 });

  const order = await loadOrder(req.params.orderId, req.user.tenantId);
  if (ifMatch !== etagOf(order.version) && ifMatch !== '*')
    return reply.code(412).header('ETag', etagOf(order.version)).type('application/problem+json')
      .send({ type: 'https://api.acme.com/problems/stale-write', status: 412,
              title: 'The order changed since you fetched it', current_etag: etagOf(order.version) });

  const candidate = mergePatch(structuredClone(order), req.body);     // RFC 7396
  assertImmutable(order, candidate, ['id','tenant_id','created_at','total_minor','status','currency']);
  const updated = await pool.updateOrder(candidate, order.version);   // WHERE version = $n
  if (!updated) return reply.code(409).send(problem('concurrent_update', 409));  // lost the race
  return reply.header('ETag', etagOf(updated.version)).send(render(updated));
});

// ---- POST /v1/orders/{id}/cancellation : guarded state transition -----------
app.post('/v1/orders/:orderId/cancellation', {
  preHandler: [authenticate, requireScope('orders:cancel'), idempotency(pool)],
}, async (req, reply) => {
  const order = await loadOrder(req.params.orderId, req.user.tenantId);
  if (order.status === 'cancelled')                        // idempotent by nature
    return reply.code(200).header('Location', `/v1/orders/${order.id}/cancellation`)
      .send(await loadCancellation(order.id));
  if (!['pending', 'paid'].includes(order.status))
    return reply.code(409).type('application/problem+json').send({
      type: 'https://api.acme.com/problems/invalid-state-transition',
      title: 'This order can no longer be cancelled', status: 409,
      code: 'invalid_state_transition',
      current_status: order.status, allowed_from: ['pending', 'paid'] });   // actionable 🎯

  const c = await cancelOrder(order, (req.body as any)?.reason ?? 'unspecified');
  return reply.code(201).header('Location', `/v1/orders/${order.id}/cancellation`).send(c);
});

// ---- POST /v1/orders/exports : 202 + operation resource ---------------------
app.post('/v1/orders/exports', { preHandler: [authenticate, requireScope('orders:read')] },
async (req, reply) => {
  const op = await createOperation({ kind: 'orders.export', tenantId: req.user.tenantId,
                                     input: req.body, callbackUrl: (req.body as any)?.callback_url });
  await queue.enqueue('orders.export', { operationId: op.id });
  return reply.code(202)
    .header('Location', `/v1/operations/${op.id}`)
    .header('Retry-After', '5')
    .send({ id: op.id, status: 'pending', done: false, created_at: op.createdAt });
});

app.get('/v1/operations/:operationId', { preHandler: [authenticate] }, async (req, reply) => {
  const op = await loadOperation(req.params.operationId, req.user.tenantId);
  const etag = `W/"${op.revision}"`;
  reply.header('ETag', etag);
  if (req.headers['if-none-match'] === etag) return reply.code(304).send();  // cheap polling 🎯
  if (!op.done) reply.header('Retry-After', op.status === 'pending' ? '5' : '10');
  return reply.send({
    id: op.id, status: op.status, done: op.done, progress: op.progress,
    ...(op.status === 'succeeded' && { result: {
      href: `/v1/exports/${op.resultId}`,
      download_url: presignedGet(op.resultKey, 900) } }),
    ...(op.status === 'failed' && { error: op.problem }),   // an embedded RFC 9457 object
  });
});
```

A full exercise of the API, on the wire:

```bash
# 1. Create (retry-safe). Same key + same body twice => one order, second replays 201.
curl -sD- -X POST https://api.acme.com/v1/orders \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "Idempotency-Key: 019548ab-4d0d-7cd7-9f1a-6b1f0e2c33aa" \
  -d '{"customer_id":"cus_88","currency":"USD","items":[{"sku":"KB-01","quantity":2}]}'
# HTTP/2 201 · location: /v1/orders/ord_7fKq2P · etag: W/"1"

# 2. Page through, keyset. Note has_more/next_cursor and the Link header.
curl -s "https://api.acme.com/v1/orders?status=paid&limit=25&fields=id,status,total_minor" \
  -H "Authorization: Bearer $TOKEN"

# 3. Conditional GET — 304, no body.
curl -sD- https://api.acme.com/v1/orders/ord_7fKq2P \
  -H "Authorization: Bearer $TOKEN" -H 'If-None-Match: W/"1"'    # HTTP/2 304

# 4. Safe partial update.
curl -sD- -X PATCH https://api.acme.com/v1/orders/ord_7fKq2P \
  -H "Authorization: Bearer $TOKEN" -H 'If-Match: W/"1"' \
  -H "Content-Type: application/merge-patch+json" \
  -d '{"note":"leave with neighbour","metadata":{"channel":null}}'   # null deletes the key

# 5. Cancel via the transition sub-resource; a second call is a no-op 200.
curl -sD- -X POST https://api.acme.com/v1/orders/ord_7fKq2P/cancellation \
  -H "Authorization: Bearer $TOKEN" -H "Idempotency-Key: $(uuidgen)" \
  -d '{"reason":"customer_request"}'

# 6. Long-running export: 202, then poll with the server's Retry-After.
curl -sD- -X POST https://api.acme.com/v1/orders/exports \
  -H "Authorization: Bearer $TOKEN" -d '{"format":"csv"}'          # 202 + Location + Retry-After: 5
curl -s https://api.acme.com/v1/operations/op_3Kd91 -H "Authorization: Bearer $TOKEN"
```

🎯 What makes this "senior" rather than "it works": every unsafe endpoint is retry-safe, every read is conditional, every write is concurrency-checked, every list is bounded and index-backed, every error is a typed Problem Detail with a trace ID, every state transition is guarded by the server rather than the UI, and nothing that takes longer than a second holds a socket. That checklist — not hypermedia — is what "RESTful" should mean in 2026.


---

## 4. API Security: Authentication, Authorization & the OWASP API Top 10

### 4.1 Three questions, and which one actually breaks

Every request to your API must answer three questions, in order:

1. **Authentication (authn)** — *who is calling?* Resolve an opaque wire credential to a **principal**: `user:8f3a`, `service:billing-worker`, `key:mk_live_7Qx…`.
2. **Authorization (authz)** — *is this principal allowed to perform this action on this specific object?* Note the word **specific**. This is where APIs die.
3. **Auditing** — *what happened, who did it, can I reconstruct it six months later during an incident?*

🎯 The single most important empirical fact in this section: **most real API breaches are authorization failures, not cryptographic failures.** Nobody breaks AES-GCM. They change `GET /v1/orders/1041` to `GET /v1/orders/1042` and your handler happily loads someone else's order because it authenticated the caller and then forgot to check ownership. OWASP has ranked Broken Object Level Authorization as **API1** in both the 2019 and 2023 lists for exactly this reason. Authn is a solved, library-shaped problem. Authz is bespoke business logic scattered across 400 handlers, and that is why it fails.

Corollary: the amount of energy a team spends choosing between RS256 and ES256 is usually inversely proportional to the amount it spends proving that every read path filters by tenant.

📐 Status code semantics you must get right (RFC 9110 §15.5.2 / §15.5.4):
- **401 Unauthorized** = credentials absent, malformed, or expired. MUST carry `WWW-Authenticate`. Client should retry with new credentials.
- **403 Forbidden** = credentials fine, principal not permitted. Retrying with the same token is pointless.
- **404** = deliberately returned instead of 403 when the mere existence of the object is sensitive (avoids an enumeration oracle — see 4.9/API1).

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api.acme.com", error="invalid_token", error_description="Access token expired"
Content-Type: application/problem+json

{"type":"https://acme.com/probs/expired-token","title":"Access token expired","status":401}
```
The `error`/`error_description` parameters are RFC 6750 §3.1. The body is RFC 9457 Problem Details (see section 3). ⚠️ Never put *why* validation failed at a cryptographic level in `error_description` ("signature mismatch on segment 2") — it is a free oracle.

---

### 4.2 Credential schemes compared

| Scheme | Bearer? | Replay-safe | Body integrity | Client secret storage | Revocation | Typical use |
|---|---|---|---|---|---|---|
| **API key** (`Authorization: Bearer sk_live_…`) | yes | no | no | plaintext at client | instant (DB lookup) | server-to-server, partner APIs |
| **HTTP Basic** (RFC 7617) | yes | no | no | plaintext | instant | legacy, internal, webhook receivers |
| **Bearer JWT** (RFC 6750 + 7519) | yes | no | no | n/a (short-lived) | ⚠️ hard — see 4.6 | user sessions, microservice hops |
| **mTLS client cert** (RFC 8705) | no | yes (per-connection) | no | private key in HSM/file | CRL/OCSP or allowlist | bank/partner integrations, service mesh |
| **HMAC signature** (SigV4 style / RFC 9421) | no | yes (ts + nonce) | **yes** | shared secret | instant | webhooks, payments, high-integrity APIs |
| **DPoP** (RFC 9449) | no | yes (per-request proof) | partial | key in browser/WebCrypto | via token | public SPAs/mobile with sender-constrained tokens |
| **Session cookie** | yes | no | no | browser-managed | instant (server store) | browser-only first-party APIs |

🎯 The axis that matters: **bearer vs proof-of-possession**. A bearer credential is a password — anyone who observes it (log aggregator, proxy, browser extension, malicious npm package) becomes you. Proof-of-possession credentials (mTLS, HMAC, DPoP) require the private key, which never crosses the wire. Everything hard about API security downstream is a consequence of choosing bearer for convenience.

---

### 4.3 API keys: boring, correct, underrated

An API key is a high-entropy random string. Because it is high-entropy, you do **not** need a slow password KDF — that is the number one confusion. Argon2id on every request at 10k RPS will melt your CPU 🔴. Use a single SHA-256 (or HMAC-SHA256 with a server-side pepper) and look up by a non-secret ID component.

```ts
// Node 20+, TypeScript. Key format:  mk_live_<12-char id>_<43-char secret>
import { randomBytes, createHmac, timingSafeEqual } from "node:crypto";

const PEPPER = Buffer.from(process.env.API_KEY_PEPPER!, "base64"); // from KMS/secret manager, NOT the DB

export function issueApiKey(env: "live" | "test") {
  const id     = randomBytes(9).toString("base64url");      // 12 chars, non-secret, indexed
  const secret = randomBytes(32).toString("base64url");     // 43 chars, 256 bits of entropy
  const plaintext = `mk_${env}_${id}_${secret}`;
  const hash = createHmac("sha256", PEPPER).update(secret).digest();  // store this
  return { plaintext, row: { id, env, hash, prefix: plaintext.slice(0, 16) } };
}

export async function verifyApiKey(header: string | undefined) {
  const m = /^Bearer mk_(live|test)_([A-Za-z0-9_-]{12})_([A-Za-z0-9_-]{43})$/.exec(header ?? "");
  if (!m) return null;                                       // shape check before any DB hit
  const [, env, id, secret] = m;
  const row = await db.apiKey.findUnique({ where: { id } }); // O(1), indexed
  if (!row || row.env !== env || row.revokedAt) return null;
  const candidate = createHmac("sha256", PEPPER).update(secret).digest();
  if (candidate.length !== row.hash.length) return null;
  if (!timingSafeEqual(candidate, row.hash)) return null;    // constant time — never ===
  return { principal: `key:${id}`, scopes: row.scopes, orgId: row.orgId };
}
```

⚠️ **Never store the key plaintext or a reversible encryption of it.** "We need to show it in the dashboard again" is how you get a full credential dump from one SQL injection. Show it once at creation; display `mk_live_7Qx3…` (the stored prefix) forever after. Stripe, GitHub and AWS all work this way.

**Prefixes exist for scanning.** GitHub's `ghp_` / `github_pat_`, Stripe's `sk_live_`, Slack's `xoxb-` — a stable, unique, greppable prefix lets GitHub Secret Scanning, TruffleHog and gitleaks find your customers' leaked keys and lets *you* revoke them automatically. Join a secret-scanning partner program and expose a revocation webhook. RFC 8959 standardises `secret-token:` as a URI scheme for exactly this purpose (little adoption, but the prefix idea is the point).

Other non-negotiables: **scope every key** (`orders:read`, `payments:write`), **bind it to an org/tenant** (so BOLA at the key layer is impossible), record `lastUsedAt` + `lastUsedIp` (dead keys are the ones that get stolen), support **two live keys per org** so rotation is zero-downtime (issue new → deploy → revoke old), and set an expiry by default.

**HTTP Basic** (RFC 7617) is acceptable when: it is over TLS, the "password" is a high-entropy key not a human password, and you accept there is no revocation nuance. `Authorization: Basic base64(keyid:secret)` is just an API key with extra base64. Its one genuine advantage: `curl -u` and every legacy HTTP client on earth support it. Its one genuine flaw for browsers: the native credential dialog and the browser's aggressive caching of Basic creds.

---

### 4.4 mTLS

Mutual TLS moves authentication into the transport handshake: the client presents an X.509 cert, the server validates the chain against a private CA, and the connection *is* the credential. No token to steal from a log.

```go
// Go: server that requires client certs from a private CA, and maps CN -> principal
pool := x509.NewCertPool()
pool.AppendCertsFromPEM(caPEM)
srv := &http.Server{
  Addr: ":8443",
  TLSConfig: &tls.Config{
    ClientCAs:  pool,
    ClientAuth: tls.RequireAndVerifyClientCert, // NOT VerifyClientCertIfGiven
    MinVersion: tls.VersionTLS13,
  },
  Handler: http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    cert := r.TLS.PeerCertificates[0]
    principal := cert.Subject.CommonName          // e.g. "svc.billing.prod"
    // ⚠️ CN is not unique across CAs. Pin on SPIFFE URI SAN or serial+issuer instead.
    _ = principal
  }),
}
```

⚠️ The classic production failure: TLS terminates at an ALB/Envoy and the app trusts a header like `X-Client-Cert` or `X-SSL-Client-CN` that **anyone can send** if they reach the app directly. Use RFC 9440's `Client-Cert` / `Client-Cert-Chain` headers, strip them unconditionally at the edge, and put the app on a network that only the proxy can reach. The other failure is expiry: nobody monitors client cert expiry until 03:00 on a Sunday. Alert at 30/14/7 days 📐.

---

### 4.5 HMAC request signing: a complete SigV4-style signer and verifier

Signing gives you three things a bearer token cannot: **integrity of the body**, **replay protection**, and **non-repudiation of the exact bytes**. This is why every payment API and every serious webhook uses it. The design below mirrors AWS Signature Version 4; RFC 9421 (HTTP Message Signatures, Feb 2024) is the standards-track alternative and is what you should reach for on greenfield work — the mechanics below transfer directly.

**Canonical request** — both sides must derive *byte-identical* strings or nothing works:

```
PAY1-HMAC-SHA256
POST
/v1/payments
currency=EUR&limit=50
content-type:application/json
host:api.acme.com
x-idempotency-key:9d1f...
x-pay-date:20260727T101530Z

content-type;host;x-idempotency-key;x-pay-date
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

```ts
// signer.ts — Node 20
import { createHash, createHmac } from "node:crypto";
const ALGO = "PAY1-HMAC-SHA256";
const sha256hex = (b: string | Buffer) => createHash("sha256").update(b).digest("hex");
const hmac = (k: Buffer | string, d: string) => createHmac("sha256", k).update(d).digest();

export function sign(req: {
  method: string; path: string; query: Record<string, string>;
  headers: Record<string, string>; body: string;
  keyId: string; secret: string; region: string; service: string;
}) {
  const amzDate = new Date().toISOString().replace(/[-:]|\.\d{3}/g, ""); // 20260727T101530Z
  const day = amzDate.slice(0, 8);

  const h: Record<string, string> = { ...lower(req.headers), "x-pay-date": amzDate };
  const signed = Object.keys(h).sort();                                   // ⚠️ sort by lowercase name
  const canonHeaders = signed.map(k => `${k}:${h[k].trim().replace(/\s+/g, " ")}\n`).join("");
  const canonQuery = Object.keys(req.query).sort()
    .map(k => `${enc(k)}=${enc(req.query[k])}`).join("&");                // RFC 3986, sorted

  const canonicalRequest = [
    req.method.toUpperCase(), req.path, canonQuery,
    canonHeaders, signed.join(";"), sha256hex(req.body),
  ].join("\n");

  const scope = `${day}/${req.region}/${req.service}/pay1_request`;
  const stringToSign = [ALGO, amzDate, scope, sha256hex(canonicalRequest)].join("\n");

  // Derived key chain: leaks of a daily/regional key never expose the root secret
  const kDate    = hmac(`PAY1${req.secret}`, day);
  const kRegion  = hmac(kDate, req.region);
  const kService = hmac(kRegion, req.service);
  const kSigning = hmac(kService, "pay1_request");
  const signature = createHmac("sha256", kSigning).update(stringToSign).digest("hex");

  return {
    "x-pay-date": amzDate,
    "authorization":
      `${ALGO} Credential=${req.keyId}/${scope}, SignedHeaders=${signed.join(";")}, Signature=${signature}`,
  };
}
const lower = (o: Record<string,string>) =>
  Object.fromEntries(Object.entries(o).map(([k, v]) => [k.toLowerCase(), v]));
const enc = (s: string) => encodeURIComponent(s).replace(/[!'()*]/g, c =>
  "%" + c.charCodeAt(0).toString(16).toUpperCase());
```

```python
# verifier.py — FastAPI. Recompute, compare in constant time, then check replay.
import hashlib, hmac, re, time
from datetime import datetime, timezone
from fastapi import Request, HTTPException

WINDOW_SECONDS = 300   # 📐 ±5 min. AWS SigV4 allows 15 min; 5 is a good default for your own API.
AUTH_RE = re.compile(r"^PAY1-HMAC-SHA256 Credential=(?P<kid>[^/]+)/(?P<scope>\S+), "
                     r"SignedHeaders=(?P<sh>[^,]+), Signature=(?P<sig>[0-9a-f]{64})$")
REQUIRED_SIGNED = {"host", "content-type", "x-pay-date"}   # ⚠️ minimum set, enforced

async def verify(request: Request, body: bytes) -> str:
    m = AUTH_RE.match(request.headers.get("authorization", ""))
    if not m: raise HTTPException(401, "malformed signature")
    signed = m["sh"].split(";")
    if not REQUIRED_SIGNED.issubset(signed):
        raise HTTPException(401, "insufficient signed headers")

    ts = request.headers.get("x-pay-date", "")
    try: t = datetime.strptime(ts, "%Y%m%dT%H%M%SZ").replace(tzinfo=timezone.utc).timestamp()
    except ValueError: raise HTTPException(401, "bad date")
    if abs(time.time() - t) > WINDOW_SECONDS:
        raise HTTPException(401, "stale request")           # replay window

    secret, region, service = await lookup_key(m["kid"])    # rejects revoked keys
    canon_headers = "".join(f"{h}:{' '.join(request.headers[h].split())}\n" for h in signed)
    canon_query = "&".join(sorted(f"{k}={v}" for k, v in request.query_params.multi_items()))
    canonical = "\n".join([request.method, request.url.path, canon_query,
                           canon_headers, ";".join(signed),
                           hashlib.sha256(body).hexdigest()])
    sts = "\n".join(["PAY1-HMAC-SHA256", ts, m["scope"], hashlib.sha256(canonical.encode()).hexdigest()])

    k = f"PAY1{secret}".encode()
    for part in (ts[:8], region, service, "pay1_request"):
        k = hmac.new(k, part.encode(), hashlib.sha256).digest()
    expected = hmac.new(k, sts.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, m["sig"]):         # constant time
        raise HTTPException(401, "bad signature")

    # Replay defence within the window: nonce = the signature itself.
    if not await redis.set(f"sig:{m['sig']}", "1", nx=True, ex=WINDOW_SECONDS * 2):
        raise HTTPException(401, "replayed request")
    return m["kid"]
```

⚠️ **Header selection is where signing implementations get owned.** If `content-type` is unsigned, an attacker flips `application/json` to `application/x-www-form-urlencoded` and your parser sees different data for the same signature. If `host` is unsigned, a signed request to your staging host replays against prod. Conversely, signing `x-forwarded-for`, `content-length`, `connection` or anything a CDN rewrites guarantees intermittent 401s that will consume a week of your life. Sign a **declared minimum set**, reject requests that omit it, and ignore everything else.

⚠️ The timestamp window is only half of replay protection — within the window a request can be replayed freely. Store the signature (or an explicit `x-nonce`) in Redis with `NX EX 2*window`. 🔴 That is one Redis write per request; at 50k RPS budget for it or shard by key ID.

⚠️ Verify against the **raw body bytes**, before JSON parsing. `JSON.parse` → `JSON.stringify` round-trips change key order and whitespace and will break every signature. In Express: `express.json({ verify: (req, _res, buf) => { req.rawBody = buf; } })`.

---

### 4.6 JWT, honestly

A JWT (RFC 7519) is three base64url segments: `header.payload.signature`. Almost always it is a **JWS** (RFC 7515) — *signed, not encrypted*. 🎯 The payload is readable by anyone with a base64 decoder. JWE (RFC 7516) encrypts, is five segments, and is rare outside of federated identity between organisations.

```
eyJhbGciOiJFUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IjIwMjYtMDdhIn0
.eyJpc3MiOiJodHRwczovL2F1dGguYWNtZS5jb20iLCJzdWIiOiJ1c2VyOjhmM2EiLCJhdWQiOiJodHRwczovL2FwaS5hY21lLmNvbSIsImV4cCI6MTc4NTMxMjEzMCwiaWF0IjoxNzg1MzExMjMwLCJqdGkiOiIwMUpaWFEiLCJzY29wZSI6Im9yZGVyczpyZWFkIn0
.MEUCIQD...
```

| alg | Type | Sig size | Verify cost | Use when |
|---|---|---|---|---|
| **HS256** | HMAC-SHA256 | 32 B | ~1 µs | single service issues *and* verifies; never across trust boundaries |
| **RS256** | RSA-PKCS#1 v1.5 2048 | 256 B | ~30 µs | legacy interop; the default everywhere for historical reasons |
| **PS256** | RSA-PSS | 256 B | ~30 µs | preferred over RS256 if you must use RSA |
| **ES256** | ECDSA P-256 | 64 B | ~80 µs | 🎯 best general default — small tokens, asymmetric |
| **EdDSA** (Ed25519) | RFC 8037 | 64 B | ~25 µs | best if your whole fleet's libraries support it |

⚠️ **HS256 across a trust boundary is a design bug**: every verifier must hold the signing secret, so every verifier can mint tokens. Asymmetric (`ES256`/`EdDSA`) means resource servers only ever hold a public key.

**Registered claims** (RFC 7519 §4.1) and what each is actually for:
- `iss` — issuer URL. Pin it. Determines *which* JWKS you trust.
- `sub` — the principal. Stable, opaque, never an email 🎯 (emails get reassigned).
- `aud` — the intended recipient. ⚠️ **The single most-skipped check.** Without it, a token your auth server minted for the low-privilege analytics API is accepted by the payments API.
- `exp` / `nbf` / `iat` — expiry, not-before, issued-at. Seconds since epoch, NumericDate.
- `jti` — unique ID. Your denylist key and your audit correlation key.
- `azp` (OIDC) — authorized party when `aud` has multiple values.
- `cnf` (RFC 7800) — confirmation key for sender-constrained tokens: `{"jkt":"…"}` for DPoP, `{"x5t#S256":"…"}` for mTLS.

**Verification done correctly:**

```ts
// Node, `jose` v5. This is the whole security boundary — read every line.
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(new URL("https://auth.acme.com/.well-known/jwks.json"), {
  cooldownDuration: 30_000,   // 🔴 rate-limits refetch on unknown kid — without this an attacker
  cacheMaxAge: 600_000,       //     sends 10k random kids and DoSes your auth server through you
});

export async function verifyAccessToken(jwt: string) {
  const { payload, protectedHeader } = await jwtVerify(jwt, JWKS, {
    algorithms: ["ES256"],                     // ⚠️ ALLOWLIST. Not from the token's own header.
    issuer:   "https://auth.acme.com",         // pinned
    audience: "https://api.acme.com/payments", // this service, specifically
    clockTolerance: 60,                        // 📐 60s of skew; more than 120s is negligence
    maxTokenAge: "15m",                        // reject ancient iat even if exp is generous
    typ: "at+jwt",                             // RFC 9068 access-token type header
  });
  if (await denylist.has(payload.jti as string)) throw new Error("revoked");
  return payload;
}
```

**The two classic attacks, precisely:**
- **`alg: none`** — attacker strips the signature and sets `{"alg":"none"}`. Libraries that trusted the header's `alg` accepted it. Any library from the last eight years defaults to rejecting it, but hand-rolled verifiers still ship this.
- **Algorithm confusion (RS256 → HS256)** — the server calls `verify(token, publicKey)` and the library picks the algorithm from the token header. Attacker re-signs with `HS256` using the *public key* (which is public) as the HMAC secret. The server HMACs with the same bytes and it validates. 🎯 Fix: always pass an explicit `algorithms` allowlist, and key the verification off the key type, not the token.
- Bonus: `kid` is attacker-controlled input. If you use it in a filesystem path or SQL query you have path traversal / SQLi in your auth layer. `jku` and `x5u` headers point at *attacker-chosen* JWKS URLs — reject them outright unless you have a URL allowlist.

RFC 8725 (JWT Best Current Practices) is 20 pages and worth reading end to end.

**Key rotation via JWKS.** The issuer publishes `/.well-known/jwks.json`; each key has a `kid`. Rotation: (1) publish the new key alongside the old, (2) wait for verifier cache TTL ×2, (3) start signing with the new `kid`, (4) keep the old key published for at least `max(token TTL)`, (5) remove it. Skipping step 2 causes a global 401 storm 🔴 because every verifier cache-misses simultaneously.

🔴 **Token size is a real cost.** An ES256 token with `sub`, `aud`, `exp`, `scope` is ~350 bytes. Add 40 AD group SIDs and you are at 4 KB. At 20k RPS that is 80 MB/s of pure header, gzip doesn't apply to headers on HTTP/1.1, and you will hit infrastructure limits: 📐 nginx `large_client_header_buffers` defaults to `4 8k`, Node's default max header block is 16 KB (`--max-http-header-size`), AWS ALB caps request headers at 64 KB, and a cookie cannot exceed ~4096 bytes. Put group membership behind a lookup, not in the token.

**The revocation problem — the honest verdict.** 🎯 A stateless JWT is valid until `exp`, full stop. There is no "log out everywhere" without state. Your four options:

| Strategy | Revocation latency | Cost per request | Notes |
|---|---|---|---|
| Short TTL access token (5–15 min) + refresh token | ≤ TTL | 0 | The standard answer. Accept the window. |
| Denylist by `jti` in Redis | immediate | 1 cache read | Only viable because TTL is short — the list stays small |
| `notBefore` per user (bump `sessions_valid_after`) | immediate | 1 cache read | Revokes *all* of a user's tokens; nice for password change |
| Opaque token + introspection (RFC 7662) | immediate | 1 RPC (cacheable 30–60 s) | 🎯 If you already need a Redis hit per request, JWT bought you nothing |

📐 Sane defaults: access token 15 min, refresh token 30 days with **rotation** (each use issues a new one and invalidates the old), refresh reuse detection kills the entire token family. If your API is internal-only and you already have a fast session store, **opaque tokens plus introspection are simpler and strictly more secure**. The gateway can do the introspection once and forward a short-lived internal JWT to downstream services — best of both.

---

### 4.7 OAuth 2.0 / 2.1 and OIDC

**Four roles** (RFC 6749 §1.1): **resource owner** (the human), **client** (the app requesting access), **authorization server** (issues tokens), **resource server** (your API). 🎯 OAuth is a *delegation* protocol — it exists so a user can grant an app limited access without handing over a password. It is not an authentication protocol; that is OIDC's job.

**OAuth 2.1** (`draft-ietf-oauth-v2-1`, still a draft as of 2026 but universally treated as the target) consolidates RFC 6749 + 6750 + 7636 and mandates: PKCE for **all** authorization code flows (not just public clients), **exact string matching** of redirect URIs, **no** implicit grant, **no** resource-owner-password-credentials grant, **no** bearer tokens in query strings, and refresh tokens must be sender-constrained or rotated. RFC 9700 (BCP 240, the OAuth 2.0 Security BCP, published 2025) is the normative source for the reasoning.

#### Authorization code + PKCE — the only correct choice for apps

```
Browser/App          Authorization Server            Your API
    |  verifier = random 43-128 chars (RFC 7636)
    |  challenge = base64url(sha256(verifier))
    |--(1) GET /authorize?...code_challenge=...------->|
    |                    [user logs in, consents]      |
    |<-(2) 302 Location: app://cb?code=...&state=...&iss=...
    |--(3) POST /token  code + code_verifier --------->|
    |<-(4) 200 {access_token, refresh_token, id_token} |
    |--(5) GET /v1/orders  Authorization: Bearer ------------------->|
                                                       |<-- verify sig/aud/exp
```

```http
GET /authorize?response_type=code
  &client_id=acme-mobile
  &redirect_uri=https%3A%2F%2Fapp.acme.com%2Fcallback
  &scope=openid%20profile%20orders%3Aread
  &state=xyzABC123
  &nonce=n-0S6_WzA2Mj
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256 HTTP/1.1
Host: auth.acme.com
```
```http
HTTP/1.1 302 Found
Location: https://app.acme.com/callback?code=SplxlOBeZQQYbYS6WxSbIA&state=xyzABC123&iss=https%3A%2F%2Fauth.acme.com
```
```http
POST /token HTTP/1.1
Host: auth.acme.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fapp.acme.com%2Fcallback&client_id=acme-mobile
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```
```http
HTTP/1.1 200 OK
Cache-Control: no-store

{"access_token":"eyJhbGciOiJFUzI1NiIs...","token_type":"Bearer","expires_in":900,
 "refresh_token":"v1.MzE0...","id_token":"eyJhbGciOiJSUzI1NiIs...","scope":"openid profile orders:read"}
```

🎯 **What each parameter defends against:**
- `state` — CSRF on the callback. Bind it to the user's session; compare on return. RFC 9207's `iss` response parameter additionally defends against **mix-up attacks** when your client talks to multiple ASs.
- `code_challenge`/`code_verifier` (PKCE, RFC 7636) — **authorization code interception**. On mobile, a malicious app can register the same custom URI scheme and steal the code from the redirect. Without PKCE, that code is redeemable. With it, the attacker lacks the verifier. ⚠️ `code_challenge_method=plain` exists and is worthless — always `S256`.
- `nonce` — replay of an `id_token` (OIDC). Echoed into the `id_token`; compare.

#### Client credentials — service-to-service

```http
POST /token HTTP/1.1
Authorization: Basic YWNtZS1iaWxsaW5nOnMzY3JldA==
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=payments%3Awrite&resource=https%3A%2F%2Fapi.acme.com%2Fpayments
```
There is no user; `sub` is the client. ⚠️ Prefer `private_key_jwt` (RFC 7523) or `tls_client_auth` (RFC 8705) over a shared `client_secret` — same asymmetric argument as HS256 vs ES256. The `resource` parameter (RFC 8707) is how you get a correctly-scoped `aud` when one AS fronts many APIs.

#### Device authorization grant (RFC 8628) — TVs, CLIs, IoT

```http
POST /device_authorization → {"device_code":"GmRh...","user_code":"WDJB-MJHT",
  "verification_uri":"https://acme.com/device","verification_uri_complete":"https://acme.com/device?user_code=WDJB-MJHT",
  "expires_in":1800,"interval":5}
```
The device then polls `/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code`, receiving `authorization_pending` until the user approves, and `slow_down` if it polls faster than `interval` 📐.

#### Refresh token rotation

```
POST /token  grant_type=refresh_token&refresh_token=RT_1  →  {access_token, refresh_token: RT_2}
POST /token  grant_type=refresh_token&refresh_token=RT_1  →  400 invalid_grant  ⚠️ + REVOKE THE WHOLE FAMILY
```
🎯 Reuse of an already-redeemed refresh token means either a stolen token or a race. You cannot distinguish them, so you assume theft and kill every token descended from the original grant. This is the single highest-value control for public clients.

#### Deprecated grants and why

| Grant | Status | Why it died |
|---|---|---|
| **Implicit** (`response_type=token`) | removed in 2.1 | Access token arrives in the URL **fragment** → browser history, `Referer` in older configs, extensions, and any XSS. No client auth, no PKCE, no refresh tokens. |
| **Resource Owner Password Credentials** | removed in 2.1 | The app handles the user's actual password. Destroys MFA, federation, step-up auth, and trains users to type credentials into third-party UIs. |

#### Which flow for which client

| Client type | Flow | Notes |
|---|---|---|
| SPA (browser) | Auth code + PKCE | Tokens in memory; refresh token only with rotation + `HttpOnly` cookie BFF preferred 🎯 |
| Native mobile / desktop | Auth code + PKCE (RFC 8252) | System browser (ASWebAuthenticationSession / Custom Tabs), never an embedded WebView ⚠️ |
| Server-rendered web app | Auth code (+ PKCE) with client secret | Tokens stay server-side; session cookie to the browser |
| Backend service | Client credentials + `private_key_jwt` | No user context — do not fabricate one |
| CLI / TV / headless | Device code | Or auth code + PKCE on `localhost` loopback for CLIs |
| Legacy machine job | API key or mTLS | Do not contort OAuth for this |

#### Introspection, revocation, sender-constraining

```http
POST /introspect HTTP/1.1               # RFC 7662 — resource server asks "is this token live?"
Authorization: Basic <rs credentials>
token=mF_9.B5f-4.1JqM&token_type_hint=access_token
→ {"active":true,"scope":"orders:read","client_id":"acme-mobile","sub":"user:8f3a","exp":1785312130}
```
📐 `active:false` is the *only* guaranteed field. Cache positive results 30–60 s; never cache negatives longer than a second. RFC 7009 defines `/revoke`.

**DPoP (RFC 9449)** binds a token to a key held by the client. Each request carries a `DPoP` header — a JWT signed by that key containing `htm` (method), `htu` (URL), `iat`, `jti`, and `ath` (hash of the access token) — and the access token carries `cnf.jkt` = the key thumbprint. A stolen bearer token is then useless without the private key.

```http
POST /v1/payments HTTP/1.1
Authorization: DPoP eyJhbGciOiJFUzI1NiIsInR5cCI6ImF0K2p3dCI...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6IkVDIi4uLn19.eyJodG0iOiJQT1NUIiwiaHR1IjoiaHR0cHM6Ly9hcGkuYWNtZS5jb20vdjEvcGF5bWVudHMiLCJpYXQiOjE3ODUzMTEyMzAsImp0aSI6IjAxSlpYUSIsImF0aCI6Ii4uLiJ9.MEQCIG...
```
⚠️ Verify `htm`/`htu` against the **actual** request as your API sees it (post-proxy), enforce `iat` within ±60 s, and keep a `jti` replay cache. Server-issued `DPoP-Nonce` (returned in a 401 with `error="use_dpop_nonce"`) removes reliance on clock sync. RFC 8705's mTLS-bound tokens (`cnf.x5t#S256`) achieve the same goal for backend clients.

#### What OIDC adds

OpenID Connect layers identity on OAuth: the **`id_token`** (a JWT *about the user*, for **your client**), the `/userinfo` endpoint, and discovery at `/.well-known/openid-configuration` (RFC 8414 defines the OAuth-only equivalent, `/.well-known/oauth-authorization-server`). Standard claims: `sub`, `email`, `email_verified`, `name`, `picture`, `auth_time`, `acr`, `amr`.

⚠️ 🎯 **Never accept an `id_token` as an API bearer token.** Its `aud` is the client ID, not your API; it is not sender-constrained; and it often has a long TTL. If your resource server sees `aud: "acme-mobile"` and accepts it, any app that can log a user in can call your API. Check `aud` == your API's identifier, and check `typ: at+jwt` (RFC 9068).

---

### 4.8 Authorization models: RBAC, ABAC, ReBAC

One rule, three ways. **"A user may read an order if they are the buyer, OR they are a support agent in the order's region, OR the order's merchant granted them viewer access."**

**RBAC** — roles → permissions. Simple, auditable, and it **cannot express the rule** without cheating: "buyer" and "merchant viewer" are relationships to a *specific object*, not global roles. RBAC alone gives you `support_agent → orders:read` and then you bolt an `if` statement onto it. That `if` statement is where BOLA lives.

**ABAC** — decisions from attributes of (subject, action, resource, environment). Expressed in **Cedar** (AWS's language, used by Amazon Verified Permissions):

```cedar
permit (principal, action == Action::"order::read", resource in Order::"*")
when { resource.buyer == principal };

permit (principal in Role::"support", action == Action::"order::read", resource)
when { principal.region == resource.region && context.mfa_age_seconds < 3600 };
```

Or **OPA/Rego** (OPA 1.0+ syntax, where `if` and `contains` are mandatory):

```rego
package acme.orders
import rego.v1

default allow := false

allow if input.action == "read"; input.resource.buyer_id == input.subject.id
allow if {
  input.action == "read"
  "support" in input.subject.roles
  input.subject.region == input.resource.region
  time.now_ns() - input.subject.mfa_at_ns < 3600 * 1e9
}
```

**ReBAC** — Google Zanzibar's model (2019 USENIX ATC paper), implemented by **OpenFGA** and **SpiceDB**. Authorization is graph reachability over relationship tuples:

```
model
  schema 1.1
type user
type merchant
  relations
    define viewer: [user]
type order
  relations
    define buyer: [user]
    define owner: [merchant]
    define can_read: buyer or viewer from owner
```
```
# tuples
user:8f3a          buyer     order:1041
merchant:zeta      owner     order:1041
user:c19b          viewer    merchant:zeta
# check
Check(user:c19b, can_read, order:1041) → allowed: true   (via viewer-from-owner)
```

| Model | Expresses "is the buyer of *this* order" | Answers "list everything Alice can read" | Ops cost | Fits |
|---|---|---|---|---|
| RBAC | ✗ (needs app code) | ✓ trivially | lowest | Internal tools, admin consoles |
| ABAC (OPA/Cedar) | ✓ if attributes are in the input | ✗ (must evaluate per object) 🔴 | medium — policy bundles, versioning | Rich contextual rules, compliance |
| ReBAC (Zanzibar) | ✓ natively | ✓ (`ListObjects`) | highest — a new consistency-critical datastore | Sharing/collaboration graphs, multi-tenant SaaS |

🎯 **Where the check belongs.** Not scattered through controllers. Split into **PEP** (policy enforcement point — thin, in middleware and in the data layer) and **PDP** (policy decision point — one library or sidecar). Two invariants that survive contact with reality:

1. **Every query is tenant-scoped by construction, not by discipline.** Use a repository layer that requires a tenant, or Postgres Row-Level Security so even a bug cannot leak:
```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders USING (org_id = current_setting('app.org_id')::uuid);
-- per request, on the pooled connection:  SET LOCAL app.org_id = '…';
```
2. **A decision that produced no explicit `allow` is a `deny`, and it is logged** with subject, action, resource, policy version, and outcome. Your decision log is 90% of your security telemetry.

⚠️ ABAC's blind spot is **list endpoints**. `GET /orders` cannot be answered by asking the PDP about 10,000 objects (🔴 10k policy evaluations per page load). Either push the filter into SQL (`WHERE buyer_id = $1 OR …`) or use a ReBAC engine's `ListObjects`. Teams discover this after they've adopted OPA.

---

### 4.9 The OWASP API Security Top 10 (2023)

#### API1 — Broken Object Level Authorization (BOLA / IDOR) 🎯

```ts
// VULNERABLE — Fastify
app.get("/v1/orders/:id", { preHandler: requireAuth }, async (req) => {
  return db.order.findUnique({ where: { id: req.params.id } });  // authenticated ≠ authorized
});
```
```bash
# Exploit: log in as anyone, then walk the space.
for i in $(seq 1040 1060); do curl -s -H "Authorization: Bearer $MY_TOKEN" \
  https://api.acme.com/v1/orders/$i | jq -r '.id, .customerEmail'; done
```
```ts
// FIXED — the scope is in the WHERE clause, not in an if-statement after the fetch.
app.get("/v1/orders/:id", { preHandler: requireAuth }, async (req, reply) => {
  const order = await db.order.findFirst({
    where: { id: req.params.id, orgId: req.auth.orgId },   // ownership is part of the lookup
  });
  if (!order) return reply.code(404).send(problem("not-found"));  // 404, not 403 — no oracle
  return order;
});
```
⚠️ **UUIDs are not authorization.** Random IDs raise the cost of enumeration; they do not stop a caller who legitimately obtained one ID (a shared link, a webhook payload, a support ticket). Sequential integers are worse — they leak volume, and they make mass scraping trivial — but the fix is the `WHERE` clause, not the ID format. If you do want unguessable-and-sortable, RFC 9562 UUIDv7 with a random tail is the modern choice.

#### API2 — Broken Authentication
Symptoms: no rate limit on `/login` or `/token`; password reset tokens that are 6 digits with no lockout; JWTs verified without `aud`; `/refresh` accepting expired access tokens as proof; auth logic bypassed on one route because someone forgot the middleware.
```ts
// FIXED: default-deny routing. Auth is opt-out, not opt-in.
app.addHook("onRequest", async (req, reply) => {
  if (PUBLIC_ROUTES.has(req.routeOptions.url)) return;   // explicit, reviewed allowlist
  await requireAuth(req, reply);                          // everything else authenticates
});
```
📐 Login endpoints: max 5 failures per account per 15 min *and* 20 per IP per minute *and* a global anomaly detector for credential stuffing (many accounts, one IP; or one account, many IPs).

#### API3 — Broken Object Property Level Authorization (mass assignment + excessive data exposure)

```python
# VULNERABLE mass assignment — FastAPI + SQLAlchemy
@app.patch("/v1/users/{uid}")
async def update_user(uid: str, body: dict, auth = Depends(current_user)):
    user = await get_user(uid, auth.org_id)
    for k, v in body.items(): setattr(user, k, v)   # ⚠️ every column is now writable
    await session.commit()
```
```bash
curl -X PATCH https://api.acme.com/v1/users/me -H "Authorization: Bearer $T" \
  -d '{"displayName":"Ana","role":"admin","emailVerified":true,"creditBalanceCents":1000000}'
```
```python
# FIXED — an explicit input model that FORBIDS unknown fields, plus a field-level authz gate.
from pydantic import BaseModel, ConfigDict, Field

class UserPatch(BaseModel):
    model_config = ConfigDict(extra="forbid")            # 422 on 'role', not silent acceptance
    display_name: str | None = Field(None, max_length=80)
    locale: str | None = Field(None, pattern=r"^[a-z]{2}(-[A-Z]{2})?$")

class AdminUserPatch(UserPatch):
    role: Literal["member", "admin"] | None = None       # only reachable via an admin-gated route
```
The TypeScript equivalent is `z.object({...}).strict()` — ⚠️ `zod`'s default is to **strip** unknown keys silently, which hides integration bugs; `.strict()` rejects them.

**Excessive data exposure** is the read-side twin: returning the whole ORM entity and letting the mobile app hide `passwordHash`, `internalRiskScore`, `stripeCustomerId`. Always serialise through an explicit response DTO. 🎯 Add a CI test that snapshots the key set of every response schema — an accidental new column then fails the build instead of leaking.

#### API4 — Unrestricted Resource Consumption
No rate limit; `GET /orders?limit=100000`; unbounded GraphQL query depth; a `/reports` endpoint that runs a 40-second query; file uploads with no size cap; an email/SMS-sending endpoint with real per-call cost 🔴.
```ts
const q = z.object({
  limit:  z.coerce.number().int().min(1).max(100).default(25),  // 📐 hard cap, always
  cursor: z.string().max(200).optional(),
}).strict();
app.register(fastifyMultipart, { limits: { fileSize: 10 * 1024 * 1024, files: 1 } });
server.setTimeout(30_000);                     // and a per-query statement_timeout in Postgres
```

#### API5 — Broken Function Level Authorization
`GET /v1/orders/1041` is checked; `DELETE /v1/orders/1041` is not. Or `/v1/admin/*` is protected by the UI never showing the link.
```bash
curl -X DELETE https://api.acme.com/v1/orders/1041 -H "Authorization: Bearer $LOW_PRIV"   # 204. Oops.
```
Fix: authorization declared **per route** in the route definition, with a test that enumerates every registered route and fails if any lacks a policy binding. 🎯 That test finds more real bugs than any pentest.

#### API6 — Unrestricted Access to Sensitive Business Flows
Not a code bug — an economics bug. Scalpers buying all the concert tickets, bots claiming every signup bonus, an attacker draining your SMS budget through `/verify-phone` 🔴 ("SMS pumping" / IRSF: the attacker owns the premium-rate destination and collects revenue). Defences: per-flow (not per-endpoint) quotas, device fingerprinting, proof-of-work or CAPTCHA on the *flow*, velocity checks on business identity (card BIN, phone prefix, shipping address), country allowlists for SMS, and a human-review queue above a risk threshold.

#### API7 — Server-Side Request Forgery
```ts
// VULNERABLE: "import your avatar from a URL"
app.post("/v1/users/me/avatar", async (req) => {
  const res = await fetch(req.body.imageUrl);       // attacker picks the URL
  return upload(await res.arrayBuffer());
});
```
```bash
# ⚠️ Cloud metadata — the canonical SSRF payoff. On IMDSv1 this returns live IAM credentials:
curl -X POST https://api.acme.com/v1/users/me/avatar -H "Authorization: Bearer $T" \
  -d '{"imageUrl":"http://169.254.169.254/latest/meta-data/iam/security-credentials/app-role"}'
# GCP: http://metadata.google.internal/computeMetadata/v1/  (needs Metadata-Flavor: Google)
# Azure: http://169.254.169.254/metadata/instance?api-version=2021-02-01 (needs Metadata: true)
```
```ts
// FIXED: resolve first, validate the IP, connect to that IP (kills DNS rebinding), no redirects.
import dns from "node:dns/promises"; import ipaddr from "ipaddr.js";

async function safeFetch(raw: string) {
  const u = new URL(raw);
  if (!["http:", "https:"].includes(u.protocol)) throw new Error("scheme");  // no file:, gopher:, dict:
  const { address } = await dns.lookup(u.hostname);
  const ip = ipaddr.parse(address);
  if (ip.range() !== "unicast") throw new Error("private range");  // blocks loopback, linkLocal
  if (address.startsWith("169.254.")) throw new Error("metadata");  // belt and braces
  return fetch(`${u.protocol}//${address}${u.pathname}${u.search}`, {
    headers: { host: u.hostname }, redirect: "manual",              // ⚠️ a 302 re-opens the hole
    signal: AbortSignal.timeout(5000),
  });
}
```
Defence in depth that actually works: enforce **IMDSv2** (`HttpTokens: required`, `HttpPutResponseHopLimit: 1` — the hop limit alone kills SSRF from containers), and put outbound fetches through an egress proxy with a domain allowlist so the app has no direct internet route at all 🎯.

#### API8 — Security Misconfiguration
Default credentials; verbose stack traces in production; `DEBUG=true`; CORS `*` with credentials; missing TLS on an internal hop; an S3 bucket with `AllUsers` read; Actuator/`/debug/pprof`/`/graphql` introspection exposed publicly; missing `Cache-Control: no-store` on token responses. Automate: run `zaproxy`/`nuclei` against staging in CI, scan IaC with `checkov`/`tfsec`, and enforce a security-headers assertion in the smoke test.

#### API9 — Improper Inventory Management
The breach is usually in `api-v1.acme.com`, the version you "turned off" in 2022, or `staging-api.acme.com` pointing at a prod replica. **Shadow APIs** (never registered) and **zombie APIs** (deprecated but live) are found by *traffic*, not by documentation. Fix: an inventory built from gateway logs and service-mesh telemetry, not a spreadsheet; a mandatory `Sunset` header (RFC 8594) and a hard removal date; blocking deploys of any route missing from the OpenAPI spec (see section 5).

#### API10 — Unsafe Consumption of Third-Party APIs
You validate your users' input and then trust a partner's response completely — parsing it into your ORM, following its redirects, rendering its HTML. Treat every upstream response as hostile: validate against a schema, cap response size and time, never follow redirects to new hosts, and never eval/deserialise into rich objects.

---

### 4.10 Input validation and injection

**The rule: validate at the edge with an allowlist schema, and still parameterise everything downstream.** "Validated" is not "trusted" — a value can be a perfectly valid string and still be `'; DROP TABLE orders;--`.

```go
// SQL: parameterised, always. The driver sends the query and args separately over the wire.
row := db.QueryRowContext(ctx,
  `SELECT id, total_cents FROM orders WHERE id = $1 AND org_id = $2`, orderID, orgID)
// ⚠️ Identifiers (table/column names, ORDER BY) CANNOT be parameterised.
// Map them through an allowlist — never interpolate:
var sortCols = map[string]string{"created": "created_at", "total": "total_cents"}
col, ok := sortCols[req.URL.Query().Get("sort")]
if !ok { col = "created_at" }
```

**NoSQL injection** — the subtle one, because there is no string concatenation:
```js
// VULNERABLE: body is {"email":"a@b.c","password":{"$ne":null}} → matches, logs in as that user.
const user = await users.findOne({ email: req.body.email, password: req.body.password });
// FIXED: assert primitive types before they reach the driver.
const { email, password } = z.object({ email: z.string().email(), password: z.string().min(8) })
  .strict().parse(req.body);
```
The same class hits any query language that accepts structured input: Mongo operators, GraphQL filter objects, Elasticsearch `script` clauses (⚠️ disable `script` in query DSL).

**Command injection** — never build a shell string:
```python
subprocess.run(f"convert {path} -resize 800 out.png", shell=True)          # VULNERABLE
subprocess.run(["convert", path, "-resize", "800", "out.png"], shell=False) # FIXED: argv, no shell
```
**Path traversal**:
```python
base = Path("/srv/invoices").resolve()
target = (base / user_supplied).resolve()          # resolve() collapses ../ and symlinks
if not target.is_relative_to(base): raise HTTPException(400)   # Python 3.9+
```
⚠️ Also decode-then-check, not check-then-decode: `%2e%2e%2f` and `..%c0%af` have bypassed naive filters for 25 years.

**XXE**: `<!DOCTYPE x [<!ENTITY e SYSTEM "file:///etc/passwd">]>` — use `defusedxml` in Python, `factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)` in Java, and disable entity expansion in libxml2 (`NOENT` off, `NONET` on). Best fix: don't accept XML.

**Deserialization**: Python `pickle`, Java's `ObjectInputStream`, PHP `unserialize`, Ruby `Marshal`, and `yaml.load()` (use `yaml.safe_load()`) are all remote-code-execution primitives when fed attacker bytes. 🎯 Accept JSON, parse into a schema-validated struct, and never reconstruct arbitrary classes from the wire.

---

### 4.11 Rate limiting and abuse prevention

| Algorithm | Memory/key | Burst behaviour | Boundary flaw | Distributed cost | Use when |
|---|---|---|---|---|---|
| **Fixed window** | 1 counter | allows 2× at the seam ⚠️ | yes — 100/min means 200 in 2 s across the boundary | 1 `INCR` | quick and dirty, internal |
| **Sliding window log** | N timestamps 🔴 | exact | none | 1 `ZADD`+`ZREMRANGEBYSCORE`+`ZCARD` | low-volume, high-precision (login) |
| **Sliding window counter** | 2 counters | smooth, approximate (±~1%) | negligible | 2 reads + 1 write | 🎯 the default for public APIs |
| **Token bucket** | 2 fields (tokens, ts) | **explicit** burst = capacity | none | 1 Lua script | 🎯 best UX: allows honest bursts, caps sustained rate |
| **Leaky bucket / GCRA** | 1 field (TAT) | none — perfectly smooth output | none | 1 Lua script | protecting a fragile downstream with fixed capacity |

**Distributed token bucket in Redis** — atomic via Lua, one round trip:

```lua
-- KEYS[1]=bucket  ARGV: 1=rate(tokens/sec) 2=capacity 3=now(ms) 4=cost
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1]) or tonumber(ARGV[2])
local ts     = tonumber(b[2]) or tonumber(ARGV[3])
local delta  = math.max(0, tonumber(ARGV[3]) - ts) / 1000.0
tokens = math.min(tonumber(ARGV[2]), tokens + delta * tonumber(ARGV[1]))
local cost = tonumber(ARGV[4])
local allowed = tokens >= cost
if allowed then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], math.ceil(tonumber(ARGV[2]) / tonumber(ARGV[1]) * 1000) * 2)
local retry_after = 0
if not allowed then retry_after = math.ceil((cost - tokens) / tonumber(ARGV[1])) end
return { allowed and 1 or 0, math.floor(tokens), retry_after }
```

**Worked example.** Plan: 600 requests/minute = 10 rps sustained, capacity 100. A client that has been idle 60 s has a full bucket: it can fire 100 requests instantly, then settles to 10 rps. Fixed-window 600/min would let it fire 600 at 11:59:59.9 and 600 more at 12:00:00.1 — 1200 requests in 200 ms into a database sized for 10 rps 🔴.

**What to key on** — you almost always need several tiers simultaneously:

| Key | Catches | Fails when |
|---|---|---|
| IP | crude scraping, unauthenticated abuse | CGNAT/corporate NAT punishes thousands of innocents; IPv6 → rate-limit the /64, not the /128 📐 |
| API key / client ID | per-customer fairness | one customer's runaway job still hits shared infra |
| User ID | per-human fairness | key must be resolved *after* authn, so `/login` needs an IP tier |
| Endpoint + key | protects expensive routes | needs per-route config |
| **Cost units** 🎯 | genuinely expensive work (search, exports, LLM tokens) | needs you to estimate cost up front, then reconcile after |

Cost-based is the mature answer: charge 1 unit for `GET /orders/{id}`, 25 for `GET /search`, and `ceil(tokens/1000)` for an LLM proxy. Bill the estimate before execution, reconcile the true cost after.

**Response contract:**
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 7
RateLimit: "default";r=0;t=7
RateLimit-Policy: "default";q=600;w=60
Content-Type: application/problem+json

{"type":"https://acme.com/probs/rate-limit","title":"Rate limit exceeded","status":429,
 "policy":"default","retryAfterSeconds":7}
```
📐 `Retry-After` is RFC 9110 §10.2.3 (delta-seconds or an HTTP-date). The `RateLimit`/`RateLimit-Policy` structured fields come from `draft-ietf-httpapi-ratelimit-headers`, **still an Internet-Draft** in 2026 — most deployed APIs (GitHub, Stripe) use the older `X-RateLimit-Limit` / `-Remaining` / `-Reset` convention. Emit both during the transition. ⚠️ Return the limit headers on **successful** responses too, or clients can only discover the limit by hitting it.

**Bot and scraping defence** beyond counters: TLS/JA4 fingerprint mismatch against the claimed `User-Agent`; `Sec-Fetch-Site`/`Sec-Fetch-Mode` sanity for browser-facing endpoints; residential-proxy ASN scoring; behavioural signals (perfectly uniform inter-request timing is a bot); Private Access Tokens / Privacy Pass on Apple platforms; and tarpitting (respond slowly) rather than 429 for suspected scrapers — a 429 tells them exactly what to tune 🎯.

---

### 4.12 Transport, CORS, CSRF

**TLS.** 📐 TLS 1.3 (RFC 8446) preferred, TLS 1.2 minimum, TLS 1.0/1.1 formally deprecated by RFC 8996. TLS 1.3 has exactly five cipher suites and you want three: `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`. On 1.2, ECDHE + AEAD only — no CBC, no RSA key exchange (no forward secrecy), no 3DES. RFC 9325 (BCP 195) is the current normative guidance. Enable OCSP stapling; enable session resumption but disable 0-RTT for non-idempotent endpoints ⚠️ (0-RTT data is replayable by design — RFC 8446 §8). As of 2025–26, hybrid post-quantum key exchange (`X25519MLKEM768`) is on by default in Chrome/Firefox and supported by major CDNs; enable it, it costs ~1 KB extra in the handshake.

**HSTS**: `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`. ⚠️ It only helps browsers. For a machine-to-machine API the real control is: **do not serve port 80 at all**, or serve only a 301 with no body — because a client that sends `Authorization` to `http://` has already leaked the credential before your redirect arrives.

**Certificate pinning** ⚠️: pins the exact key/CA your client accepts. It defeats corporate MITM and rogue CAs — and it bricks your entire mobile fleet if you rotate a cert without shipping the new pin first. If you pin: pin the **intermediate CA**, always ship a **backup pin** for a key you hold offline, keep `max-age` short, and have a remote kill switch. For most teams, Certificate Transparency monitoring (crt.sh alerts on unexpected certs for your domain) delivers most of the value with none of the outage risk 🎯.

**CORS** is a *browser* mechanism; it protects users from your API, not your API from attackers. curl ignores it entirely.

```ts
const ALLOWED = new Set(["https://app.acme.com", "https://admin.acme.com"]);
app.addHook("onRequest", async (req, reply) => {
  const origin = req.headers.origin;
  if (origin && ALLOWED.has(origin)) {                       // exact string match against a Set
    reply.header("Access-Control-Allow-Origin", origin);
    reply.header("Access-Control-Allow-Credentials", "true");
    reply.header("Vary", "Origin");                          // ⚠️ or your CDN serves one tenant's
  }                                                          //    ACAO header to another origin
  if (req.method === "OPTIONS") {
    reply.header("Access-Control-Allow-Methods", "GET,POST,PATCH,DELETE");
    reply.header("Access-Control-Allow-Headers", "authorization,content-type,idempotency-key");
    reply.header("Access-Control-Max-Age", "7200");          // 📐 Chrome caps preflight cache at 2h
    return reply.code(204).send();
  }
});
```

The four misconfigurations that are actual vulnerabilities:
1. **Reflecting any `Origin` with `Allow-Credentials: true`** — every website on the internet can now make authenticated requests as your logged-in users and read the responses. This is the single most common CORS finding in real pentests.
2. **`Access-Control-Allow-Origin: *` with credentials** — browsers reject this combination, so teams "fix" it by switching to reflection (see #1). The correct fix is an allowlist.
3. **Sloppy regex**: `/acme\.com$/` matches `evil-acme.com`; `/^https:\/\/acme\.com/` matches `https://acme.com.evil.net`. Use exact matching or parse the URL and compare `origin`.
4. **Allowing `null`** — sandboxed iframes and `data:` URLs send `Origin: null`. Never allowlist it.

**CSRF** applies when the browser attaches credentials **ambiently** — i.e. cookies. 🎯 An API authenticated by `Authorization: Bearer` is structurally immune, because no browser attaches that header automatically. If you use cookies:
- `SameSite=Lax` (Chrome's default since 2020) blocks cross-site POSTs but **not** top-level GET navigations — so never mutate state on GET. `SameSite=Strict` for admin surfaces. `SameSite=None` requires `Secure` and reopens CSRF, so pair it with tokens.
- Cookie flags: `Set-Cookie: __Host-session=…; Secure; HttpOnly; SameSite=Lax; Path=/`. The `__Host-` prefix forbids `Domain=`, which blocks **subdomain cookie injection** — the attack that breaks naive double-submit.
- **Double-submit** (cookie value echoed in a header) is only safe if the token is cryptographically bound to the session (`HMAC(sessionId, secret)`), otherwise an attacker who controls any subdomain sets both halves. **Synchronizer tokens** (server-side, per-session, single-use for critical actions) remain the gold standard.
- Modern belt-and-braces: reject state-changing requests where `Sec-Fetch-Site` is `cross-site` and `Sec-Fetch-Mode` is `navigate`.

---

### 4.13 Secrets

⚠️ **Never put a secret in a URL.** `GET /v1/orders?api_key=sk_live_…` lands in: your access logs, your CDN's logs, your APM traces, browser history, and any proxy in between. (Modern browsers' default `strict-origin-when-cross-origin` referrer policy does strip the query cross-origin, so `Referer` leakage is less severe than it was — but the log problem is total and permanent.) OAuth 2.1 bans bearer tokens in query strings outright. If a query-string credential is unavoidable for a signed URL, make it short-lived and single-purpose.

Progression: hardcoded → env var → secret manager. Env vars are acceptable for a container whose environment is injected at runtime by a secret manager; they are **not** acceptable in a `.env` committed to git, and they leak into crash dumps, `/proc/<pid>/environ`, and child processes. Prefer a manager with **short-lived dynamic credentials** (Vault dynamic DB creds, AWS IAM roles with STS, workload identity) — a credential that lives 15 minutes cannot be exfiltrated usefully 🎯.

Detection: `gitleaks`/`trufflehog` in a **pre-receive hook**, not just CI (CI runs after the secret is already in the reflog); GitHub Push Protection; and — crucially — a **revocation runbook** you have actually rehearsed. Rotating an API key that 40 services embed at build time is a 6-hour outage if you haven't practised it. Detection without fast rotation is theatre.

---

### 4.14 Logging, auditing, detection

**Never log** 🔴: `Authorization` headers, cookies, JWTs (the payload contains PII and the signature is the credential), passwords or reset tokens, full request/response bodies on endpoints handling PII or payment data, card PANs, national IDs. Redact at the **serialiser**, not at the call site — one forgotten `logger.info(req.body)` in a PR is all it takes.

```ts
const logger = pino({
  redact: {
    paths: ["req.headers.authorization", "req.headers.cookie", "req.body.password",
            "req.body.cardNumber", "res.headers['set-cookie']", "*.ssn"],
    censor: "[redacted]",
  },
});
```

**Do log**, on every request: timestamp, trace ID, principal (`sub` / key ID), the token's `jti`, method + route **template** (`/v1/orders/{id}`, not the concrete ID — cardinality 🔴), status, latency, bytes, client IP, `User-Agent`, and the authorization **decision** (allow/deny + policy ID).

**Audit trail** for sensitive operations — append-only, separate from application logs, with a retention policy driven by compliance not by disk cost:
```json
{"ts":"2026-07-27T10:15:30.412Z","event":"payment.refund.issued","actor":"user:8f3a",
 "actor_ip":"203.0.113.44","on_behalf_of":"org:zeta","target":"payment:pi_3Qx",
 "amount_cents":45000,"reason":"customer_request","approver":"user:c19b",
 "request_id":"01JZXQ8T7M","policy_version":"2026-07-14","result":"allow"}
```

**Detection signals worth alerting on:**
- Auth failure rate spike per IP/ASN (credential stuffing) or per account (targeted).
- One IP authenticating successfully as **many distinct users** in a short window 🎯 — the highest-signal indicator of a successful stuffing campaign.
- 403 rate per principal (someone probing BFLA) and 404 rate on object-ID routes (BOLA enumeration).
- Sequential or high-entropy scanning of `/v1/orders/{id}`, `/v1/users/{id}`.
- A principal reading 100× its 30-day baseline volume (scraping / insider exfiltration).
- Requests with valid signatures but stale timestamps (replay attempts).
- New `User-Agent` + new ASN + old API key (stolen key in a new environment).

---

### 4.15 Pre-launch security checklist for a public API 🎯

**Transport & edge**
- [ ] TLS 1.2+ only; TLS 1.3 preferred; HSTS with `preload`; port 80 serves only a redirect (or nothing)
- [ ] WAF/CDN in front; request body size cap; header size cap; request timeout (📐 30 s) and DB `statement_timeout`
- [ ] CORS: exact-match allowlist, `Vary: Origin`, never reflect-with-credentials

**Authentication**
- [ ] Credentials only in `Authorization` headers — never query strings, never logs
- [ ] API keys hashed at rest with a peppered SHA-256/HMAC; prefixed for secret scanning; two-key rotation supported
- [ ] JWT verification pins `algorithms`, `iss`, `aud`, checks `exp`/`nbf` with ≤60 s skew, and resolves keys via cached JWKS with a refresh cooldown
- [ ] Access tokens ≤15 min; refresh tokens rotate with reuse detection; a working "revoke everything for this user" path
- [ ] `/login`, `/token`, `/reset-password`, `/verify` each have their own strict limits and lockouts

**Authorization**
- [ ] Default-deny routing: authn is opt-out; a CI test asserts every registered route has an explicit policy binding
- [ ] Every object read/write is tenant-scoped **in the query** (or by RLS), not by a post-fetch `if`
- [ ] Write DTOs are `.strict()` / `extra="forbid()"`; read DTOs are explicit allowlists
- [ ] BOLA test suite: for each object route, user A's token against user B's object must 404/403

**Abuse & consumption**
- [ ] Rate limits per key **and** per IP **and** per user; cost-weighted for expensive routes
- [ ] 429 with `Retry-After`; limit headers on success responses too; pagination hard-capped (📐 100)
- [ ] Sensitive business flows (signup bonus, refund, SMS/email send) have separate quotas and anomaly review

**Data & dependencies**
- [ ] Parameterised queries everywhere; identifier allowlists for dynamic sort/filter
- [ ] Outbound fetches go through an egress allowlist; IMDSv2 required with hop limit 1
- [ ] Third-party responses schema-validated, size-capped, time-capped, no cross-host redirects
- [ ] `npm audit`/`pip-audit`/`govulncheck` and container scanning in CI, gating on high severity

**Observability**
- [ ] Secrets redacted at the logger; audit log append-only for sensitive operations
- [ ] Alerts on auth-failure spikes, one-IP-many-users, 403/404 enumeration, and volume anomalies
- [ ] A rehearsed credential-rotation runbook with a measured time-to-revoke

**Lifecycle** (see section 5 for the machinery)
- [ ] Every deployed route appears in the OpenAPI spec; unknown routes fail the build
- [ ] No non-production environment shares data or credentials with production
- [ ] `Sunset` headers and a published deprecation policy for retiring versions


---

## 5. The API Lifecycle: Specification, Contracts, Gateways & Governance

An API is a distributed, versionless, un-deletable public commitment that happens to be implemented in code. The lifecycle discipline in this section exists because the expensive part of an API is never writing it — it is the five years you spend unable to change it. Everything here is about buying optionality before you need it.

### 5.1 Design-first vs code-first

Code-first means annotations on handlers generate a spec (springdoc, FastAPI, tsoa, swaggo). Design-first means the spec is the source artefact, reviewed and merged like code, and the server is validated against it.

| Dimension | Design-first | Code-first |
|---|---|---|
| Source of truth | `openapi.yaml` in git, reviewable as a diff | Handler annotations, scattered |
| Review moment | Before any code exists (cheap to change) | After implementation (expensive) |
| Parallel work | Frontend/mobile mock off spec on day 0 | Consumers blocked until server ships |
| Drift risk | Server can drift from spec → fix with runtime validation | Spec always matches server (its only real win) |
| Spec quality | Deliberate: examples, descriptions, error models | Whatever the framework can infer; usually no `4xx` bodies |
| Breaking-change gate | `oasdiff` on the PR diff | Detected by consumers in production |
| Best fit | Public/partner APIs, multi-team, SDKs | Internal service with one consumer you also own |

🎯 The decisive argument for design-first is not documentation, it is **negotiation cost**. A spec PR gets reviewed by three consuming teams in an afternoon; the same conversation after the server ships costs a deprecation cycle. For anything with an external consumer, design-first wins.

⚠️ The one honest weakness of design-first is drift. Kill it mechanically, not culturally: run request/response validation against the spec in your staging environment and fail the build.

```ts
// Node/Fastify: the spec is the contract, enforced at runtime in dev/staging.
import Fastify from 'fastify';
import * as OpenApiValidator from 'express-openapi-validator'; // works via middie

const app = Fastify({ logger: true });
await app.register(import('@fastify/middie'));
app.use(OpenApiValidator.middleware({
  apiSpec: './openapi.bundled.yaml',
  validateRequests: true,
  validateResponses: process.env.NODE_ENV !== 'production', // 🔴 response validation is 0.2–2ms/req; prod = log-only
  validateSecurity: false, // authn belongs to the gateway (see section 4)
}));
```

📐 Response validation typically costs 100–500 µs on a 5 KB body with Ajv-compiled schemas. Acceptable in staging, not on a 50k RPS prod hot path — sample it at 1% instead.

### 5.2 OpenAPI 3.1 in real depth

An OpenAPI document is a JSON/YAML object with these top-level keys: `openapi`, `info`, `servers`, `paths`, `webhooks` (3.1+), `components`, `security`, `tags`, `externalDocs`, `jsonSchemaDialect` (3.1+).

**What 3.1 changed from 3.0 — memorize this table**, because half the tooling bugs you will hit live here.

| Concern | OpenAPI 3.0.x | OpenAPI 3.1.x |
|---|---|---|
| Schema dialect | JSON Schema Draft 05 *subset*, with divergences | **Full JSON Schema 2020-12** 🎯 |
| Nullability | `nullable: true` | `type: [string, "null"]` — `nullable` is *removed* |
| Exclusive bounds | `exclusiveMinimum: true` + `minimum: 5` | `exclusiveMinimum: 5` (a number) |
| Multiple examples in a schema | `example` (singular, non-standard) | `examples: [...]` (array, JSON Schema keyword) |
| Request body on GET | Undefined | Permitted (still a bad idea ⚠️) |
| Webhooks | Only `callbacks` (inside an operation) | Top-level `webhooks` object |
| `$ref` siblings | Ignored | Allowed — `$ref` + `description` + `summary` compose |
| File uploads | `type: string, format: binary` | `contentMediaType` / `contentEncoding` |
| Path Item `$ref` to external file | Partial | Full support |

📐 JSON Schema 2020-12 is an IETF Internet-Draft (`draft-bhutton-json-schema-00`), **not** an RFC. Do not cite an RFC number for it. OpenAPI itself is a Linux Foundation spec, not IETF.

Here is a non-trivial slice of a real Payments API. Every block is annotated for *why*, not *what*.

```yaml
openapi: 3.1.1
info:
  title: Acme Payments API
  version: "2026-04-15"           # 🎯 date-based API version, decoupled from the deploy SHA
  summary: Charge, refund and reconcile card payments.
  license: { name: Proprietary }
  contact: { name: Payments Platform, url: https://acme.dev/support }
  x-acme-owner: team-payments      # vendor extension: feeds the API catalogue (see 5.6)
  x-acme-tier: tier-0              # drives SLO + on-call routing
jsonSchemaDialect: https://json-schema.org/draft/2020-12/schema

servers:
  - url: https://api.acme.com/v2
  - url: https://api.sandbox.acme.com/v2
    description: Sandbox. Same schema, fake money, deterministic test cards.

security: [{ oauth2: [payments:write] }]   # document-level default; operations may narrow it
tags: [{ name: Payments, description: Create and inspect payments. }]

paths:
  /payments:
    post:
      operationId: createPayment   # 📐 every generator turns this into a method name. It is public API.
      tags: [Payments]
      parameters: [{ $ref: '#/components/parameters/IdempotencyKey' }]
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/CreatePaymentRequest' }
            examples:              # plural `examples` = named, documentable, mockable
              card:
                summary: Visa, 25.00 EUR
                value: { amount: { value: 2500, currency: EUR },
                         method: { type: card, token: tok_visa_4242 } }
              sepa:
                summary: SEPA direct debit
                value: { amount: { value: 99000, currency: EUR },
                         method: { type: sepa_debit, iban: DE89370400440532013000 } }
      responses:
        "201":
          description: Payment created.
          headers:
            Location: { schema: { type: string, format: uri-reference } }
            RateLimit: { schema: { type: string }, description: Structured field; see section 6. }
          content:
            application/json: { schema: { $ref: '#/components/schemas/Payment' } }
          links:                   # 🎯 machine-readable HATEOAS without hypermedia in the body
            refundThisPayment:
              operationId: refundPayment
              parameters: { paymentId: '$response.body#/id' }
        "409":
          description: Idempotency key reused with a different request body.
          content:
            application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } }
        "422": { $ref: '#/components/responses/ValidationProblem' }
      callbacks:                   # per-operation: the caller supplies the URL in the request
        paymentSettled:
          '{$request.body#/callback_url}':
            post:
              requestBody:
                content:
                  application/json: { schema: { $ref: '#/components/schemas/PaymentEvent' } }
              responses: { "204": { description: Acknowledged } }

  /payments/{paymentId}/refunds:
    post:
      operationId: refundPayment
      security: [{ oauth2: [payments:refund] }]   # narrower than the document default
      parameters:
        - name: paymentId
          in: path
          required: true
          schema: { type: string, pattern: '^pay_[0-9A-HJKMNP-TV-Z]{26}$' }  # Crockford base32 ULID
      responses: { "201": { description: Refund created } }

webhooks:                          # 3.1: events you PUSH; no URL known at design time
  payment.succeeded:
    post:
      operationId: onPaymentSucceeded
      requestBody:
        content:
          application/json: { schema: { $ref: '#/components/schemas/PaymentEvent' } }
      responses:
        "2XX": { description: Any 2xx acknowledges. Non-2xx triggers retry (see section 7). }

components:
  parameters:
    IdempotencyKey:
      name: Idempotency-Key
      in: header
      required: true
      schema: { type: string, minLength: 16, maxLength: 255 }
      description: Client-generated UUIDv4. Replays within 24h return the original response.
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        clientCredentials:
          tokenUrl: https://auth.acme.com/oauth2/token
          scopes: { payments:write: Create payments, payments:refund: Issue refunds }
    mtls: { type: mutualTLS }                              # 3.1 only; inexpressible in 3.0
    sandboxKey: { type: apiKey, in: header, name: X-Acme-Sandbox-Key }
  schemas:
    Money:
      type: object
      required: [value, currency]
      properties:
        value:
          type: integer            # 🎯 minor units. Never `number` for money — IEEE-754 eats cents.
          format: int64
          exclusiveMinimum: 0      # 3.1 form: a number, not a boolean
        currency: { type: string, pattern: '^[A-Z]{3}$' }  # ISO 4217
    PaymentMethod:
      oneOf: [{ $ref: '#/components/schemas/CardMethod' },
              { $ref: '#/components/schemas/SepaDebitMethod' }]
      discriminator:
        propertyName: type         # generators emit a tagged union from this
        mapping:
          card: '#/components/schemas/CardMethod'
          sepa_debit: '#/components/schemas/SepaDebitMethod'
    CardMethod:
      type: object
      required: [type, token]
      properties:
        type: { const: card }      # JSON Schema `const`, cleaner than an enum-of-one
        token: { type: string }
        network: { type: [string, "null"], enum: [visa, mastercard, amex, null] }  # 3.1 nullability
    Payment:
      allOf:                       # allOf = intersection/mixin, NOT inheritance
        - $ref: '#/components/schemas/Timestamps'
        - type: object
          required: [id, amount, status]
          properties:
            id: { type: string }
            amount: { $ref: '#/components/schemas/Money' }
            status: { type: string, enum: [requires_action, processing, succeeded, failed] }
    Problem:                       # RFC 9457
      type: object
      required: [type, title, status]
      properties:
        type: { type: string, format: uri, default: about:blank }
        title: { type: string }
        status: { type: integer, minimum: 100, maximum: 599 }
        detail: { type: string }
        instance: { type: string, format: uri-reference }
        errors:                    # RFC 9457 §3.2: extension members are explicitly allowed
          type: array
          items:
            type: object
            properties:
              pointer: { type: string, description: RFC 6901 JSON Pointer to the bad field }
              code: { type: string }
  responses:
    ValidationProblem:
      description: Request failed schema validation.
      content:
        application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } }
```

Design decisions worth stealing: `operationId` is treated as public (renaming it breaks every generated SDK method 🎯); money is `integer` minor units; ULIDs are pattern-constrained so a fuzzer can generate valid ones; the error type is `application/problem+json` per **RFC 9457** (which obsoleted RFC 7807 in 2023, see section 3); `oneOf` + `discriminator` produces a real tagged union in TypeScript/Go/Rust generators whereas bare `anyOf` produces a useless `interface{}`.

⚠️ `allOf` is *not* inheritance. Two `allOf` branches each with `additionalProperties: false` produce a schema that validates **nothing** — the classic un-debuggable OpenAPI bug. Use `unevaluatedProperties: false` (2020-12, hence 3.1-only) at the composed level instead.

⚠️ `example` (singular, 3.0 style) is still permitted on Media Type Objects and Parameter Objects in 3.1, but *inside a Schema Object* only `examples` (array) is valid. Mock servers read the Media Type `examples`; docs renderers read both; validators read neither. Put your good examples on the Media Type Object.

📐 OpenAPI 3.2 shipped in 2025 (adds `$self`, `additionalOperations` for methods like `QUERY`, and `itemSchema` for streaming media types such as `text/event-stream`). Ecosystem support trails 3.1 by roughly two years; unless you need streaming typed, author 3.1.

### 5.3 Working with specs: split, bundle, lint, diff, generate

A 12,000-line `openapi.yaml` is unreviewable. Split it by resource and bundle for consumption.

```bash
# spec/openapi.yaml (info+paths only) -> paths/payments.yaml, components/schemas/Payment.yaml, ...
# Bundle resolves EXTERNAL $refs into one file and keeps internal ones. Do NOT --dereference:
# dereferencing inlines everything and generators then emit 400 anonymous duplicate types 🔴
npx @redocly/cli bundle spec/openapi.yaml -o openapi.bundled.yaml
npx @stoplight/spectral-cli lint openapi.bundled.yaml --ruleset .spectral.yaml --fail-severity=warn
```

Spectral is where your style guide becomes executable. 🎯 A style guide that is a Confluence page is a suggestion; a style guide that is a Spectral ruleset in CI is a standard.

```yaml
# .spectral.yaml
extends: [[spectral:oas, all]]
functionsDir: ./spectral-functions
functions: [hasCursorParams]
rules:
  operation-429-documented:        # we rate limit everything, so document it everywhere
    given: $.paths[*][get,post,put,patch,delete].responses
    severity: error
    then: { field: "429", function: truthy }
  errors-are-problem-json:         # RFC 9457 or it does not merge
    given: $.paths[*][*].responses[?(@property.match(/^[45]/))].content
    severity: error
    then: { field: "application/problem+json", function: truthy }
  collection-cursor-pagination:    # kills "every team invents its own pagination" 🎯
    given: $.paths[?(!@property.match(/\}$/))].get
    severity: error
    then: { function: hasCursorParams }
  snake-case-properties:
    given: $..properties[*]~
    severity: error
    then: { function: casing, functionOptions: { type: snake } }
```

```js
// spectral-functions/hasCursorParams.js — custom rules are the whole point of Spectral
export default function (op, _opts, ctx) {
  const names = (op.parameters ?? []).map(p => p.name ?? p.$ref?.split('/').pop());
  const missing = ['cursor', 'limit'].filter(n => !names.some(x => x?.toLowerCase().includes(n)));
  if (missing.length) return [{ message: `Collection GET must accept ${missing}`, path: ctx.path }];
}
```

**Breaking-change detection in CI.** `oasdiff` compares the merge-base spec to the PR spec and classifies changes.

```yaml
# .github/workflows/api.yml
- run: git show origin/main:openapi.bundled.yaml > /tmp/base.yaml
- name: Breaking change gate
  run: |
    docker run --rm -v /tmp:/base -v "$PWD":/head tufin/oasdiff breaking \
      /base/base.yaml /head/openapi.bundled.yaml --fail-on ERR --format githubactions
```

📐 What `oasdiff` calls breaking: removing an endpoint/enum value/response code, narrowing a type, adding a required request property or required parameter, tightening `maxLength`. What it calls safe: adding an optional field, adding a response code, widening an enum *in a response*. ⚠️ Widening a **response** enum is breaking for consumers whose generated client parses into a closed union — a Go client with a string enum will happily pass it through, a Rust `serde` enum will panic. Document "we may add enum values" in the spec description and make it a versioning rule.

| Tool | Category | Best at | Watch out |
|---|---|---|---|
| `openapi-generator` | Server stubs + clients, 50+ langs | Breadth; the only option for Java/Kotlin/C#/PHP | Java-based, opinionated output, mustache templates you will end up forking |
| `oapi-codegen` | Go server + client | Idiomatic Go: `chi`/`echo`/`gin` strict handlers with typed req/resp | Go only; `oneOf` support is awkward |
| `orval` | TS clients | React Query / SWR / Zod / MSW mocks from one spec | TS only |
| `kiota` (Microsoft) | Clients, many langs | Fluent path-based clients, good auth abstraction | Large generated surface; Microsoft-flavoured ergonomics |
| Prism (Stoplight) | Mock + proxy | `prism mock` (example/dynamic) and `prism proxy` (validates live traffic vs spec) | Dynamic mode data is nonsense unless you write `examples` |
| Redocly | Lint, bundle, docs | Best-in-class multi-file workflow + reference docs | Nicest features are paid |
| Scalar | Docs + API client | Modern, fast, embeddable reference with a built-in try-it console | Younger ecosystem |
| Stoplight Studio | Visual spec editor | Non-engineers editing specs; design-first onboarding | Produces sprawling `$ref` graphs |
| Schemathesis | Property-based testing | Fuzzes your live API from the spec; finds 500s nobody wrote a test for 🎯 | Needs auth wiring + a stateful-test allowlist |
| Speakeasy / Fern / Stainless | Managed SDK generation | Publishable, idiomatic, hand-written-looking SDKs | Commercial; you rent your SDK pipeline |

### 5.4 Neighbours: JSON Schema, AsyncAPI, protobuf, TypeSpec, Smithy

- **JSON Schema alone** is right when there is no HTTP surface: Kafka payloads, config files, LLM tool arguments. Use `$id` + a schema registry so `$ref` resolves by URI, not by relative path.
- **AsyncAPI 3.x** is the OpenAPI-shaped IDL for event-driven APIs (channels, operations, messages, bindings for Kafka/AMQP/MQTT/WebSocket). Its `send`/`receive` semantics fixed 2.x's pub/sub-direction confusion. See section 7.
- **Protobuf/gRPC** is a schema-first IDL with binary encoding and field numbers as the compatibility primitive. Compare only; the gRPC book covers it.
- **TypeSpec** (Microsoft, formerly CADL) is the most credible modern authoring layer: a real language with types, generics, decorators, and reuse, compiling to OpenAPI 3.x, JSON Schema and protobuf. Azure authors thousands of endpoints in it. 🎯 If your spec has more than ~50 operations, hand-written YAML stops scaling and TypeSpec pays for itself.

```typespec
@service(#{ title: "Acme Payments API" })
@server("https://api.acme.com/v2", "prod")
namespace AcmePayments;

model Money { value: int64; currency: string; }
model Payment { id: string; amount: Money; status: "processing" | "succeeded" | "failed"; }

@error model Problem { type: url; title: string; status: int32; detail?: string; }

@route("/payments")
interface Payments {
  @post create(@header("Idempotency-Key") key: string, @body body: Payment):
    { @statusCode _: 201; @body payment: Payment } | Problem;
}
```

- **Smithy** (AWS) is protocol-agnostic: one model emits REST-JSON, RPC, and AWS's own SDKs. Enormous power, small community outside AWS. Choose it if you must ship the same API over multiple protocols.

### 5.5 Contract testing

🎯 The core insight: **integration tests answer "do these two versions work together *now*", contract tests answer "may I deploy this version *at all*".** Full end-to-end environments with N services need O(N) deploys to answer one question and are unavailable exactly when you need them.

Two families:

1. **Consumer-driven contracts (Pact).** The consumer's unit test, running against a local mock, *records* what it actually needs. That recording (the pact) is replayed against the real provider. The contract is the intersection of real usage, so unused provider fields are free to change.
2. **Schema/spec-based (provider-driven).** Validate real traffic and tests against the OpenAPI document. Catches drift, not usage.

**Worked Pact example — consumer side (TypeScript, Jest):**

```ts
import { PactV4, MatchersV3 as M } from '@pact-foundation/pact';
const { like, integer, regex } = M;
const pact = new PactV4({ consumer: 'checkout-web', provider: 'payments-api', dir: './pacts' });

test('fetches a settled payment', async () => {
  await pact.addInteraction()
    .given('payment pay_01HZX3 exists and is succeeded')   // provider state, not a fixture
    .uponReceiving('a request for a payment')
    .withRequest('GET', '/v2/payments/pay_01HZX3', b => b.headers({ Accept: 'application/json' }))
    .willRespondWith(200, b => b.jsonBody({
      id: regex(/^pay_[0-9A-HJKMNP-TV-Z]{26}$/, 'pay_01HZX3ABCDEFGHJKMNPQRSTV'),
      amount: { value: integer(2500), currency: like('EUR') },
      status: like('succeeded'),
      // We deliberately do NOT assert on `created_at`: we never read it, so the provider
      // stays free to change it. The contract is the intersection of real usage. 🎯
    }))
    .executeTest(async server => {
      const p = await new PaymentsClient(server.url).get('pay_01HZX3');
      expect(p.amount.value).toBe(2500);
    });
});
```

Matchers assert **type and shape**, not values. Asserting exact values is the #1 way teams turn Pact into a brittle snapshot test ⚠️.

**Provider side (Go, verifying in CI):**

```go
func TestPactProvider(t *testing.T) {
    err := provider.NewVerifier().VerifyProvider(t, provider.VerifyRequest{
        ProviderBaseURL: "http://127.0.0.1:8080", Provider: "payments-api",
        ProviderVersion: os.Getenv("GIT_SHA"), ProviderBranch: os.Getenv("GIT_BRANCH"),
        BrokerURL: os.Getenv("PACT_BROKER_BASE_URL"), BrokerToken: os.Getenv("PACT_BROKER_TOKEN"),
        PublishVerificationResults: true,
        // Provider states put the DB into the shape the consumer described. Not fixtures: hooks.
        StateHandlers: map[string]models.StateHandler{
            "payment pay_01HZX3 exists and is succeeded": func(setup bool, s models.ProviderState) (models.ProviderStateResponse, error) {
                if setup { seedPayment("pay_01HZX3ABCDEFGHJKMNPQRSTV", "succeeded") }
                return nil, nil
            },
        },
        // 🎯 verify against consumers deployed to prod + on main, not every historical pact
        ConsumerVersionSelectors: []models.ConsumerVersionSelector{{DeployedOrReleased: true}, {MainBranch: true}},
    })
    require.NoError(t, err)
}
```

The **broker** (open-source Pact Broker or hosted PactFlow) stores pacts and verification results and answers the only question deployment pipelines care about:

```bash
pact-broker publish ./pacts --consumer-app-version="$GIT_SHA" --branch="$GIT_BRANCH"
# Gate the deploy: exit 0 means every counterparty currently in `production` is compatible.
pact-broker can-i-deploy --pacticipant payments-api --version "$GIT_SHA" \
  --to-environment production --retry-while-unknown 12 --retry-interval 10
# After deploying, tell the broker what is actually running where — this feeds the next gate.
pact-broker record-deployment --pacticipant payments-api --version "$GIT_SHA" --environment production
```

⚠️ Pact is for APIs where you control both sides. It is the wrong tool for a public API with 10,000 unknown consumers — there, the OpenAPI document *is* the contract and `oasdiff` is the gate.

**Schema-based contract testing** complements it. Cheapest high-value version: assert every response in your existing test suite against the spec.

```python
# FastAPI + Schemathesis: property-based conformance generated from the spec. Run nightly.
# CLI: schemathesis run --checks all --header "Authorization: Bearer $TOKEN" .../openapi.json
import schemathesis
schema = schemathesis.from_uri("http://localhost:8000/openapi.json")

@schema.parametrize()
def test_api_conforms(case):
    case.validate_response(case.call())  # documented status? schema-valid body? right content-type?
```

| Layer | Tool | Catches | Cost per run |
|---|---|---|---|
| Unit | jest/pytest/go test | Logic | ms |
| Consumer contract | Pact consumer test | "I need a field the provider may drop" | ms, no network |
| Provider verification | Pact verifier + states | "I dropped a field a consumer needs" | seconds, one service |
| Spec conformance | Schemathesis / Prism proxy | Undocumented 500s, drift, wrong content-type | minutes |
| Integration | testcontainers | Wiring, SQL, serialization | minutes |
| E2E | Playwright/k6 | Journeys, auth flows | 10s of minutes 🔴 |

📐 Healthy ratio: hundreds of contract interactions, a dozen E2E journeys. If you have 400 E2E tests you have a 90-minute pipeline and a flaky-test triage rota.

### 5.6 Style guides and governance at organisation scale

The failure this prevents: 14 teams, 14 pagination schemes, 9 error formats, 5 date encodings, and an integration that costs a quarter.

**The three-layer model that actually works:**

1. **Automated (Spectral in CI)** — naming, casing, required error models, pagination params, security scheme presence, `operationId` uniqueness. Non-negotiable, no human in the loop.
2. **Paved road (templates)** — a `create-api` scaffold that emits the spec skeleton, RFC 9457 error middleware, cursor pagination helpers, auth middleware, an OpenTelemetry setup, and a CI pipeline with the lint + diff gates already wired. 🎯 Governance succeeds only when the compliant path is the *fastest* path.
3. **API design council (human review)** — 4–6 senior engineers, rotating, reviewing only *new resources and breaking changes*, with a hard 48-hour SLA. If review takes a week, teams will route around you and you will have lost.

Write the style guide as decisions, not principles:

- Resource names: plural, lowercase, kebab in paths (`/payment-methods`), `snake_case` in JSON bodies. Pick one and never revisit it.
- Timestamps: RFC 3339 UTC with `Z`, always `_at` suffix. No epoch integers, no local time.
- Money: minor units + ISO 4217 currency, never floats.
- IDs: prefixed, opaque, sortable (`pay_01HZX3…`). Prefixes make 3am log grepping trivial and prevent ID confusion attacks (see section 4).
- Errors: RFC 9457 with a stable, documented `type` URI per error condition.
- Pagination: cursor only. `?limit=&cursor=`, response `{ data: [], next_cursor: null }`. Offset pagination is banned above 10k rows 🔴.
- Enums are open in responses, closed in requests.

**Cataloguing and ownership.** Every spec carries machine-readable ownership; a nightly job crawls repos, bundles specs, and publishes to an internal developer portal (Backstage, or a custom Redocly/Scalar build). Vendor extensions carry the metadata:

```yaml
x-acme-owner: team-payments
x-acme-slack: "#payments-oncall"
x-acme-tier: tier-0            # drives alerting policy and review depth
x-acme-lifecycle: ga           # experimental | beta | ga | deprecated | sunset
x-acme-sunset: "2027-01-31"
```

📐 An API nobody can find has zero consumers and infinite duplicates. The catalogue is not documentation theatre; it is the thing that stops the sixth "user service" from being built.

### 5.7 API gateways

A gateway is a reverse proxy with an identity, a policy engine, and a billing meter.

**Legitimately gateway's job:** TLS termination and mTLS, routing/path rewriting, authn (JWT signature + `iss`/`aud`/`exp` validation, mTLS, API keys), coarse authz (scope checks), rate limiting and quotas, request/response transformation (protocol bridging, header injection, field stripping), response caching, request/response size limits, CORS, observability (access logs, RED metrics, trace propagation with W3C `traceparent`), canary/traffic splitting, monetization metering.

⚠️ **Not gateway's job:** business logic, data joins across services, orchestration/sagas, per-tenant special cases, anything requiring a database. The moment a gateway needs a DB read to make a decision, you have built a distributed monolith with no tests and a Lua debugger. The classic disaster is a Kong plugin that "just" enriches an order with customer data — three years later nobody can deploy the gateway.

| Gateway | Deployment | Extensibility | Cost shape | Best fit |
|---|---|---|---|---|
| **AWS API Gateway** | Fully managed | Lambda authorizers, VTL (REST) | Per-request 🔴 | Serverless, spiky/low volume, AWS-native auth |
| **Kong** | Self-host / Konnect SaaS | Lua, Go, JS, Python, WASM plugins | OSS free; Enterprise per-node | Rich plugin needs, hybrid cloud |
| **Apigee (Google)** | Managed / hybrid | XML policy pipeline, JS callouts | Very high, subscription 🔴 | Large enterprise, monetization, partner programs |
| **Envoy + k8s Gateway API** | Self-host (Envoy Gateway, Istio, Contour) | Filters, ext_authz, ext_proc, WASM, Lua | Infra cost + real ops headcount | Kubernetes-native, high throughput, mesh alignment |
| **Traefik** | Self-host / Traefik Hub | Middlewares, Go plugins (Yaegi/WASM) | OSS free | Docker/k8s, fast setup, small teams |
| **NGINX / NGINX Plus** | Self-host | njs, Lua (OpenResty), C modules | OSS free; Plus per-instance | Raw performance, existing NGINX expertise |
| **Tyk** | Self-host / cloud | Go plugins, JS middleware, gRPC plugins | OSS core; paid dashboard | OSS-first with a portal and analytics |
| **Zuul (Netflix)** | Self-host JVM | Groovy/Java filters | Free, high ops cost | Legacy JVM estates only — use Spring Cloud Gateway instead |

🔴 **Worked cost example.** 1 billion requests/month, 1 KB responses, no caching:
- AWS API Gateway **HTTP API**: $1.00 per million for the first 300M, $0.90 after → ~$930/month.
- AWS API Gateway **REST API**: $3.50 per million for the first 333M → ~$3,400/month, plus caching at ~$0.02–$3.80/hour per node.
- ALB + self-managed Envoy on 6× c7g.xlarge: ~$25/month LCU-ish base + ~$100/month LCUs + ~$530/month compute → well under $1,000, plus roughly 0.2 of an SRE. The crossover is around 200–400M requests/month; below it, managed always wins.

📐 AWS API Gateway limits worth memorizing: 10 MB max request payload (REST), 29 s default integration timeout (raisable via a quota increase since 2024), 10,000 RPS default account-level throttle with a 5,000 burst.

**Gateway vs service mesh.** Gateway = north–south (untrusted clients → your edge): authn of *end users*, rate limits per API key, quota/billing, public contract enforcement. Mesh = east–west (service ↔ service): mTLS workload identity (SPIFFE), retries, timeouts, circuit breaking, outlier ejection, per-service traffic shifting. Sidecar-less meshes (Istio ambient's ztunnel for L4 + waypoint proxies for L7, Cilium's eBPF datapath) removed the per-pod memory tax that made meshes untenable at scale, and the Kubernetes **Gateway API** (v1 GA, October 2023) is now the shared config surface for both via the GAMMA initiative.

```yaml
# Kubernetes Gateway API — portable across Envoy Gateway, Istio, Traefik, Kong
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: payments }
spec:
  parentRefs: [{ name: public-gateway }]
  hostnames: ["api.acme.com"]
  rules:
    - matches: [{ path: { type: PathPrefix, value: /v2/payments } }]
      filters:
        - type: RequestHeaderModifier
          requestHeaderModifier: { remove: ["X-Internal-Tenant"] }   # ⚠️ strip client-spoofable trust headers at the edge
      backendRefs:
        - { name: payments-v2, port: 8080, weight: 95 }
        - { name: payments-v2-canary, port: 8080, weight: 5 }
```

⚠️ Never let a header the gateway sets for downstream trust (`X-User-Id`, `X-Tenant`) survive from the client. Strip-then-set, and make services reject requests that arrive without the gateway's mTLS identity.

### 5.8 Backend for Frontend (BFF)

A BFF is an application server owned by *one* frontend team that aggregates, reshapes and trims backend responses for that client. It differs from a gateway in ownership and content: a gateway is infrastructure with generic policy; a BFF is product code with client-specific logic.

Use one when: mobile needs 1 round trip instead of 7 on a 250 ms RTT link; web needs a session cookie + CSRF while services speak JWT; the client needs a viewmodel that no single service owns; or you must hide OAuth tokens from the browser (the BFF pattern is the current recommendation for SPAs — see section 4).

```ts
// BFF: one round trip for the mobile order screen, fan-out under a strict budget.
app.get('/mobile/v1/orders/:id/screen', async (req, reply) => {
  const ac = AbortSignal.timeout(400);                     // 📐 hard client-facing budget
  const [order, payment, shipping] = await Promise.allSettled([
    orders.get(req.params.id, { signal: ac }),
    payments.getByOrder(req.params.id, { signal: ac }),
    shipping.track(req.params.id, { signal: ac }),
  ]);
  if (order.status === 'rejected') return reply.code(502).send(problem(502, 'Order unavailable'));
  return reply.send({
    id: order.value.id,
    total: fmtMoney(order.value.total),                    // client-specific formatting lives HERE
    payment_status: payment.status === 'fulfilled' ? payment.value.status : 'unknown',
    tracking: shipping.status === 'fulfilled' ? shipping.value.url : null,  // degrade, don't fail
  });
});
```

🔴 **BFF sprawl** is the failure mode: web-BFF, ios-BFF, android-BFF, partner-BFF, tv-BFF — five codebases each re-implementing auth, retries, caching and error mapping, five deploy pipelines, and a bug fixed four times. Mitigations: one shared BFF framework/library; a hard rule that a BFF may contain *no* persistent state and *no* business rules; and killing a BFF when its client dies. Two BFFs is a pattern, six is an org chart leaking into production.

### 5.9 SDKs and client libraries

A generated client is not an SDK. A good SDK does the things every consumer would otherwise get wrong:

```ts
// What separates an SDK from a fetch wrapper.
export class AcmeClient {
  async *listPayments(params: ListParams): AsyncGenerator<Payment> {   // 1. pagination as an iterator
    let cursor: string | undefined;
    do {
      const page = await this.request<Page<Payment>>('GET', '/v2/payments', { query: { ...params, cursor } });
      yield* page.data;
      cursor = page.next_cursor ?? undefined;
    } while (cursor);
  }

  private async request<T>(method: string, path: string, opts: Opts): Promise<T> {
    const idem = opts.idempotencyKey ?? (isWrite(method) ? crypto.randomUUID() : undefined); // 2. auto idempotency
    for (let attempt = 0; ; attempt++) {
      const res = await fetch(this.base + path, { method,
        headers: {
          Authorization: `Bearer ${await this.tokens.valid()}`,   // 3. transparent OAuth refresh, single-flight
          'Idempotency-Key': idem ?? '',
          'User-Agent': `acme-node/${VERSION} (node/${process.version})`,  // 4. tells you who to email at sunset 🎯
          'X-Acme-Api-Version': this.apiVersion,
        },
        signal: AbortSignal.timeout(opts.timeoutMs ?? 30_000) });
      if (res.status === 429 || res.status >= 500) {
        if (attempt >= this.maxRetries) throw await AcmeError.from(res);
        const ra = Number(res.headers.get('retry-after'));         // 5. honour Retry-After before backoff
        const wait = Number.isFinite(ra) ? ra * 1000
                   : Math.min(2 ** attempt * 250, 8000) * (0.5 + Math.random()); // full-ish jitter
        await sleep(wait); continue;
      }
      if (!res.ok) throw await AcmeError.from(res);                 // 6. typed errors from RFC 9457 `type`
      return res.json() as Promise<T>;
    }
  }
}
```

⚠️ Retry only idempotent operations. Blind retries of `POST /payments` without `Idempotency-Key` is how customers get charged twice — and it is your SDK's fault, not theirs.

| | Handwritten | Generated (openapi-generator/kiota) | Managed generation (Speakeasy/Fern/Stainless) |
|---|---|---|---|
| Ergonomics | Best | Worst (leaks spec shape) | Near-handwritten |
| Cost of a new endpoint | Hours × N languages 🔴 | Minutes | Minutes |
| Languages | 1–2 realistically | 20+ | 5–8 |
| Retries/pagination/auth | Whatever you build | Usually absent | Built in |

📐 Rule of thumb: **each supported SDK language costs 0.25–0.5 FTE/year** in maintenance, security patches, and release engineering. Three languages is a team commitment. Version SDKs with semver independent of the API version (`acme-node@4.2.0` targeting API `2026-04-15`), pin the API version in the SDK, and never let an SDK minor bump change API behaviour.

### 5.10 Documentation that is actually used, and DX

Stripe-tier docs are four artefacts, not one:

1. **Reference**, generated from the spec, three-pane, with a real request/response for *every* field and a working "try it" using the reader's own test key.
2. **Guides/quickstarts** written by task ("accept a card payment"), not by resource, each ending in working code.
3. **Runnable examples**: copy-paste curl with a live test key pre-filled, plus a repo per language that runs with two commands.
4. **A changelog with dates and upgrade instructions** — one entry per API version, machine-readable.

Plus the thing everyone forgets: **a documented error-code table**. Every `Problem.type` URI must resolve to a page saying what happened, why, and the fix. 🎯 A stable error catalogue is the highest-ROI documentation you will ever write — it converts support tickets into self-service.

**The metric is time-to-first-successful-call (TTFSC).** Instrument it: signup timestamp → first 2xx on a real endpoint. 📐 Target < 5 minutes for a self-service API; > 30 minutes and your funnel is leaking. Drivers: self-service keys without a sales call, a sandbox that needs no KYC, copy-paste curl above the fold, and error messages that name the fix.

```bash
# The single most valuable block in your docs: works, unedited, in under 60 seconds.
curl -s https://api.sandbox.acme.com/v2/payments \
  -H "Authorization: Bearer sk_test_51H8xEXAMPLE" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"amount":{"value":2500,"currency":"EUR"},"method":{"type":"card","token":"tok_visa_4242"}}'
```

Ship Postman/Insomnia/Bruno collections **generated from the spec** in CI (`portman`, `openapi-to-postman`) so they never rot. Test mode must be a full peer of live mode: same schemas, same rate limits, same idempotency semantics, deterministic magic values (`tok_visa_chargeDeclined`), and simulated webhooks you can trigger on demand.

### 5.11 Environments, mocking and parallel development

| Environment | Data | Who uses it | Rules |
|---|---|---|---|
| Local/dev | Synthetic, disposable | Engineers | Prism/WireMock for every dependency |
| Staging | Synthetic, prod-shaped volume | CI, load tests | Separate DB, separate keys, no prod egress ⚠️ |
| Sandbox | Customer-created test data | External developers | Public, permanent, deterministic |
| Production | Real | Everyone | Prod credentials never leave prod |

⚠️ Never copy production data into sandbox. It is the most common GDPR/PCI incident in API programs. Generate synthetic data from the spec's schemas instead — that is a second reason to keep `examples` rich.

```bash
prism mock openapi.bundled.yaml --port 4010            # spec-driven mock, day-0 frontend unblocked
prism proxy openapi.bundled.yaml https://staging.api.acme.com --errors  # drift detector on real traffic
```

### 5.12 Deprecation and sunset in practice

Two standard headers, and they are **not** the same format ⚠️:

- **`Deprecation`** — RFC 9745 (2025). A Structured Fields *Date*: `Deprecation: @1798761600`. (Older drafts used an HTTP-date; some libraries still emit it. Emit the RFC 9745 form.)
- **`Sunset`** — RFC 8594 (2019). An HTTP-date (IMF-fixdate): `Sunset: Sat, 31 Jan 2027 23:59:59 GMT`.
- **`Link`** — RFC 8288, with `rel="deprecation"` (RFC 9745) and `rel="sunset"` (RFC 8594) pointing at the migration guide.

```http
HTTP/2 200
Content-Type: application/json
Deprecation: @1798761600
Sunset: Sat, 31 Jan 2027 23:59:59 GMT
Link: <https://acme.dev/changelog/2026-04-15-payments-v1-deprecation>; rel="deprecation"; type="text/html",
      <https://acme.dev/guides/migrate-v1-v2>; rel="sunset"; type="text/html"
Warning: 299 - "GET /v1/payments is deprecated; migrate to /v2/payments before 2027-01-31"
```

📐 `Warning` was deprecated and removed from HTTP semantics by RFC 9111 §5.5 — keep it only if you know legacy clients surface it, and never rely on it.

A realistic 12-month timeline for a widely used endpoint:

| T | Action |
|---|---|
| −30 d | Ship the replacement. Migration guide live, SDKs updated, sandbox parity verified. |
| T0 | Announce: changelog, email to every `client_id` seen in 90 days, `Deprecation` + `Sunset` + `Link` headers on every response. |
| T0 → T+6 mo | Weekly usage dashboard by `client_id` / SDK `User-Agent` / API version header. Personal outreach to the top 20 callers 🎯. |
| T+6 mo | **Brownouts**: return `503` (with `Retry-After` and a problem detail explaining why) for 5 minutes at a fixed hour, weekly. Nothing generates migration tickets like a scheduled, announced, harmless outage. |
| T+9 mo | Escalate brownouts to 1 h/day. Block *new* client_ids from the old version entirely. |
| T+11 mo | Final notice; named exception process with an executive sign-off and a hard end date. |
| T+12 mo | Sunset: `410 Gone` with a problem detail linking the migration guide. Keep the 410 for at least a year — never reuse the path. |

The last 3% are always: an unowned cron job, a partner who lost the credentials, and one enterprise customer with a frozen release train. Only two levers actually work — brownouts, and metering the old version at a punitive price. Usage analytics require you to have been logging `client_id` + API version + `User-Agent` per request *from day one*; retrofitting that during a sunset is the classic 3am regret 🎯.

### 5.13 Monetization and quotas

The technical design constrains the business model, so decide the metering unit before launch. Per-request is easy to meter but punishes efficient clients and makes batch endpoints commercially self-defeating 🔴 — if you charge per call, you cannot ship the bulk endpoint your best customers want. Per-resource, per-seat, or per-unit-of-value (payments processed, tokens, documents) needs a metering event emitted inside the request path.

```ts
// Emit a metering event, async, never blocking the response, idempotent on request id.
reply.raw.on('finish', () => meter.emit({
  event_id: req.id,                       // dedupe key for the billing pipeline
  account_id: auth.accountId,
  metric: 'payments.created',
  quantity: 1,
  ts: Date.now(),
  billable: reply.statusCode < 400,       // 🎯 never bill for your own 5xx
}));
```

📐 Design rules: quotas are enforced at the gateway (fast, no service round trip) but *reconciled* against the metering pipeline (accurate) — expect ~0.1–1% divergence and always bill the reconciled number. Surface remaining quota in headers on every response (the IETF `httpapi` working group's `RateLimit` / `RateLimit-Policy` structured fields; see section 6) so clients can self-throttle instead of hammering into 429s. Overage should soft-limit (throttle, alert) before it hard-limits (429/402), because a hard cut on a payments API is a customer-facing outage that you chose to cause.


---

## 6. Reliability & Performance at Scale

### 6.1 The frame: your API is a distributed system, not a function call

The single most expensive mental bug in API engineering is treating `await client.getOrder(id)` as if it were `orders[id]`. It is not. It is a syscall, a DNS lookup, a TCP handshake, a TLS negotiation, a routing decision, a queue, a thread, a database, and a return trip — any of which can be slow, fail, or **succeed while you never hear about it**. 🎯 That third outcome is the one that ruins careers: the payment was captured, the socket died before the 200 came back, and your retry captures it again.

The 1990s Sun Microsystems "fallacies of distributed computing" (Deutsch, Gosling) are still the best checklist. Each one has a direct, mechanical API design consequence:

| Fallacy | What breaks | Design consequence |
|---|---|---|
| The network is reliable | Requests vanish mid-flight | Idempotency keys, retries, dedupe (§6.4) |
| Latency is zero | Chatty clients die on RTT | Batch/composite endpoints, HTTP/2, field selection |
| Bandwidth is infinite | 4 MB JSON on a 3G phone | Pagination caps, compression, sparse fieldsets |
| The network is secure | Anything in transit is readable | mTLS internally, TLS 1.3 externally (see §4) |
| Topology doesn't change | Pinned IPs, stale pools | DNS TTL respect, connection cycling, health checks |
| There is one administrator | Silent upstream changes | Versioning, contract tests (see §5), circuit breakers |
| Transport cost is zero | Egress + serialization dominate spend | Compression, cost-per-million budgeting (§6.15) |
| The network is homogeneous | Proxy rewrites, MTU, HTTP/1.1-only middleboxes | Conservative headers, no exotic methods |

⚠️ A corollary that people skip: **partial failure is the normal case, not the exception**. In a request that fans out to five dependencies, the probability all five behave is `0.999^5 = 99.5%` — you have a three-nines API built from four-nines parts. Reliability is not inherited, it is engineered.

📐 Memorize the tail amplification rule from Dean & Barroso, *The Tail at Scale* (CACM 2013): if a request fans out to `N` dependencies in parallel and each has a p99 of 100 ms, the request's chance of hitting at least one slow call is `1 − 0.99^N`. At N=10 that is 9.6% — **your dependency's p99 is your service's p90**. 🎯

---

### 6.2 Timeouts: the control plane of reliability

There is no such thing as "failed" in a network — only "hasn't answered yet". A timeout is you *deciding* that waiting is now worse than failing. Everything else in this section (retries, breakers, shedding) is downstream of getting timeouts right.

**Four distinct timeouts, and they are not interchangeable:**

| Timeout | Clock starts | Typical value | Failure it catches |
|---|---|---|---|
| Connect (TCP) | `connect()` | 200–1000 ms | Dead host, wrong SG/firewall, SYN blackhole |
| TLS handshake | after TCP | 1–2 s | Cert/OCSP/ALPN problems |
| Read / header (TTFB) | after request sent | p99 × 3 | Server stalled, deadlock, GC pause |
| Total (request deadline) | before DNS | budget-derived | Everything, including slow bodies |

🎯 Choose from the **p99, not the mean**. If p50=20 ms and p99=180 ms, a 250 ms timeout is aggressive-but-honest and a 30 s timeout is a resource leak wearing a costume. The rule of thumb: `timeout ≈ p99.9 × 1.5`, then verify your retry math still fits the budget.

```go
// Go: a client that cannot hang. The zero-value http.Client has NO timeout. ⚠️
var pricingClient = &http.Client{
    Timeout: 800 * time.Millisecond, // total: DNS+connect+TLS+headers+body
    Transport: &http.Transport{
        DialContext:           (&net.Dialer{Timeout: 200 * time.Millisecond, KeepAlive: 30 * time.Second}).DialContext,
        TLSHandshakeTimeout:   1 * time.Second,
        ResponseHeaderTimeout: 500 * time.Millisecond, // TTFB
        ExpectContinueTimeout: 1 * time.Second,
        MaxIdleConns:          200,
        MaxIdleConnsPerHost:   100, // 📐 DEFAULT IS 2 — the #1 Go perf bug 🔴
        IdleConnTimeout:       90 * time.Second,
        ForceAttemptHTTP2:     true,
    },
}

// Per-request deadline that propagates into the DB call, the next hop, everything.
ctx, cancel := context.WithTimeout(r.Context(), 800*time.Millisecond)
defer cancel()
req, _ := http.NewRequestWithContext(ctx, http.MethodGet, pricingURL, nil)
```

⚠️ **Library defaults that will page you at 3am** (verify these against your version):

| Runtime | Default client timeout | Notes |
|---|---|---|
| Python `requests` | **none — infinite** | Always pass `timeout=(connect, read)` |
| Python `httpx` | 5 s all-phase | Sane default, still tune it |
| Node `fetch`/undici | connect 10 s, headers/body **300 s** | Set `AbortSignal.timeout()` |
| Go `http.Client{}` | **none** | See above |
| Java `HttpClient` | no connect, no request timeout | Set both |
| nginx `proxy_read_timeout` | 60 s | Way past any client's patience |
| Envoy route timeout | 15 s | Override per route |
| AWS ALB idle | 60 s | ⚠️ Node `server.keepAliveTimeout` defaults to 5 s → sporadic 502s. Set it to 65000. |

#### The timeout budget across a call chain 🎯

A deadline is a *budget you spend down*, not a value each service picks independently. Every hop must pass the remaining budget forward (gRPC does this natively via `grpc-timeout`; for HTTP you propagate it yourself — there is no standardized deadline header, so most shops use `X-Request-Deadline` (epoch ms) or an OpenTelemetry baggage entry).

Worked example — mobile checkout, client gives up at **5000 ms**:

| Hop | Budget in | Reserve for self + response | Budget passed down | Timeout set |
|---|---|---|---|---|
| Mobile client | 5000 | 300 (render, jitter) | 4700 | 5000 total |
| Edge/CDN + WAF | 4700 | 100 | 4600 | 4600 |
| API gateway (authz, rate limit) | 4600 | 150 | 4450 | 4450 |
| `checkout-svc` (orchestrator) | 4450 | 250 CPU/serialize | 4200 | 4200 |
| ├─ `inventory-svc` (parallel) | — | — | — | 600 (1 retry ⇒ ≤1400) |
| ├─ `pricing-svc` (parallel) | — | — | — | 800 (1 retry ⇒ ≤1800) |
| └─ `payment-svc` (sequential, after) | 2400 remaining | — | — | 2000, **no retry** |
| Postgres (`statement_timeout`) | — | — | — | 250 |

📐 Invariants: (1) every child timeout + its retries must fit inside the parent's remaining budget; (2) each hop's timeout must be **strictly less** than its caller's, or the caller gives up first and the work becomes waste heat 🔴; (3) if remaining budget < the minimum needed for a hop, **fail fast now** instead of starting work you cannot finish.

```python
# FastAPI: reject work you provably cannot finish. Cheapest reliability win there is.
from fastapi import Request, HTTPException
import time

def remaining_ms(request: Request) -> int:
    hdr = request.headers.get("x-request-deadline")
    if not hdr:
        return 4000  # local default budget
    return int(hdr) - int(time.time() * 1000)

async def charge(request: Request, order_id: str):
    budget = remaining_ms(request)
    if budget < 400:                    # PSP p99 is 380ms; don't even start
        raise HTTPException(503, "insufficient time budget")
    ...
```

⚠️ **An unset timeout is the single most common cause of cascading failure.** Mechanism: dependency slows from 40 ms to 8 s → your request threads/connections all block on it → your pool exhausts → *your* callers time out and retry → their pool exhausts. The outage propagates *upward* through healthy services. A timeout converts an unbounded resource leak into a bounded, sheddable error.

---

### 6.3 Retries done right (and the ways they end you)

**Retryability is a property of the failure, not of the status code alone.**

| Signal | Retryable? | Why |
|---|---|---|
| DNS failure, `ECONNREFUSED`, connect timeout | ✅ always | Request provably never reached the server 🎯 |
| TLS handshake failure | ✅ | Not processed |
| Read timeout after body sent | ⚠️ **only if idempotent** | Unknown outcome — may have committed |
| `408 Request Timeout` | ✅ | RFC 9110 §15.5.9 |
| `425 Too Early` | ✅ | RFC 8470 — 0-RTT replay refused |
| `429 Too Many Requests` | ✅ **honor `Retry-After`** | RFC 6585 |
| `500` | ⚠️ only if idempotent | Ambiguous by definition |
| `502 / 503 / 504` | ✅ | Proxy-level; `503`+`Retry-After` is explicit |
| `400, 401, 403, 404, 409, 422` | 🚫 **never** | Deterministic; retry = pure amplification ⚠️ |
| `413, 414, 431` | 🚫 | Same request will always be too big |

🎯 The rule that matters: **for non-idempotent POSTs, retry only on errors that prove the server never saw the request** (connect-phase failures), unless you sent an `Idempotency-Key` — then everything above becomes retryable. That is the whole reason §6.4 exists.

#### Exponential backoff with **full jitter** 📐

Naive exponential backoff synchronizes clients into retry waves. Add jitter or you have built a distributed metronome pointed at your own database. AWS's canonical result (Marc Brooker, *Exponential Backoff and Jitter*, 2015) is that **full jitter** minimizes both contention and completion time:

```
sleep = random_uniform(0, min(cap, base * 2^attempt))
```

📐 Typical: `base = 100 ms`, `cap = 20 s`, `maxAttempts = 3` (i.e. 1 try + 2 retries) for user-facing paths; more attempts only for background jobs.

```typescript
// TypeScript / undici — full jitter + retry budget + Retry-After compliance.
const BASE_MS = 100, CAP_MS = 20_000;

// Retry BUDGET: a token bucket that caps retries at 10% of successful traffic.
// Without this, 3 layers each retrying 3x = 27x amplification on a bad day. 🔴
class RetryBudget {
  private tokens = 100;
  constructor(private ratio = 0.1, private max = 100) {}
  onSuccess() { this.tokens = Math.min(this.max, this.tokens + this.ratio); }
  tryWithdraw(): boolean {
    if (this.tokens < 1) return false;   // budget exhausted -> fail fast, do not retry
    this.tokens -= 1;
    return true;
  }
}
const budget = new RetryBudget();

async function callWithRetry(url: string, init: RequestInit, maxAttempts = 3): Promise<Response> {
  let lastErr: unknown;
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    if (attempt > 0 && !budget.tryWithdraw()) break;
    try {
      const res = await fetch(url, { ...init, signal: AbortSignal.timeout(800) });
      if (res.ok) { budget.onSuccess(); return res; }
      if (![408, 425, 429, 500, 502, 503, 504].includes(res.status)) return res; // terminal
      // RFC 9110 §10.2.3: Retry-After is seconds OR an HTTP-date. Honor it. ⚠️
      const ra = res.headers.get("retry-after");
      const serverWait = ra ? (/^\d+$/.test(ra) ? +ra * 1000 : Date.parse(ra) - Date.now()) : 0;
      await sleep(Math.max(serverWait, fullJitter(attempt)));
    } catch (e) {
      lastErr = e;
      // ⚠️ Only retry a POST here if it carried an Idempotency-Key.
      if (init.method !== "GET" && !(init.headers as any)?.["Idempotency-Key"]) throw e;
      await sleep(fullJitter(attempt));
    }
  }
  throw lastErr ?? new Error("retries exhausted");
}
const fullJitter = (n: number) => Math.random() * Math.min(CAP_MS, BASE_MS * 2 ** n);
const sleep = (ms: number) => new Promise(r => setTimeout(r, ms));
```

🎯 **Metastable failure** (Bronson et al., HotOS 2021) is the failure mode nobody teaches and everybody hits. A trigger (deploy, cache flush, traffic spike) pushes the system into a state where **retries generate enough extra load to sustain the overload after the trigger is gone**. The system has two stable states — healthy and dead — and you are now in the dead one. Signature: you rolled back, the DB looks fine, load is 4× normal, and nothing recovers.

The only reliable exits are all *load reduction*: retry budgets, circuit breakers, shedding at the edge, and — in the worst case — a **traffic blackhole restart**: return 503 to 90% of traffic, let queues drain, then ramp back. ⚠️ Scaling *up* during metastable overload often makes it worse (more instances → more cold caches → more DB load).

📐 Retry amplification math: `services_in_chain ^ attempts_per_service`. A 3-deep chain with 3 attempts each = **27× load** at the leaf. This is why retries belong at *one* layer (usually the client-facing edge or the immediate caller), never at every layer.

---

### 6.4 Idempotency: the thing that makes retries legal

Retrying a read is free. Retrying `POST /v1/payments` without protection is how you charge a customer twice. Three mechanisms, in increasing order of effort:

1. **Natural idempotency.** `PUT /v1/users/usr_123` with a full representation, `DELETE`, and any `GET` are idempotent by HTTP semantics (RFC 9110 §9.2.2). Design toward these. `PATCH` is *not* idempotent unless you make it so (e.g. with `If-Match` + ETag, which also gives you optimistic concurrency).
2. **Idempotency keys.** Client generates a UUIDv4/v7 per logical operation, sends `Idempotency-Key: <key>` (still an IETF Internet-Draft, `draft-ietf-httpapi-idempotency-key-header`, but universal in practice — Stripe, Adyen, Square). Server stores `(tenant, key, request_fingerprint) → response` and replays the stored response on repeat. **Implementation details are in §3 (REST in depth)** — including the request-fingerprint mismatch → `422`, the in-flight → `409` case, and TTL choice.
3. **Business-level dedupe.** A unique constraint on `(order_id, attempt_ref)` in the payments table. Slower to design, impossible to get wrong at runtime. 🎯 If you can express idempotency as a database unique index, do that instead of a cache.

📐 Key retention: 24 h is the industry norm (Stripe). Long enough to cover any sane client retry loop, short enough that the store stays small.

🎯 **Exactly-once *delivery* does not exist.** This is not an engineering gap, it is the Two Generals problem. Any protocol where the sender can't tell "lost request" from "lost response" must choose at-least-once or at-most-once. What you *can* build is **effectively-once processing**: at-least-once delivery + idempotent handlers + a dedupe store. When a vendor says "exactly-once", they mean exactly this, plus a transactional offset commit. Say it in interviews; it's a reliable signal of depth.

---

### 6.5 Circuit breakers, bulkheads, and load shedding

#### Circuit breaker: stop paying the timeout tax

Once a dependency is reliably broken, waiting 800 ms to discover it again is pure waste — it holds your threads, your sockets, and your budget. A breaker converts that into an instant local failure.

```
CLOSED ──(error_rate > 50% over ≥20 reqs in 10s window)──▶ OPEN
OPEN ──(after 5s sleep window)──▶ HALF_OPEN
HALF_OPEN ──(N consecutive probe successes)──▶ CLOSED
HALF_OPEN ──(any probe fails)──▶ OPEN (reset sleep window, optionally backoff it)
```

📐 Battle-tested defaults (Hystrix lineage, still the right starting point): rolling window **10 s**, minimum volume **20 requests** (below that, error *rate* is statistical noise ⚠️), error threshold **50%**, sleep window **5 s**, half-open probes **1–5**. Envoy's outlier detection uses a different axis — eject a host after **5 consecutive 5xx**, `base_ejection_time` **30 s**, `max_ejection_percent` **10%** so you can never eject the whole cluster.

⚠️ Two classic breaker bugs: (a) counting `400`s as failures, so one buggy client trips the breaker for everyone — **only count 5xx, timeouts, and connection errors**; (b) one global breaker for a multi-tenant dependency, so one bad shard opens the circuit for all shards — key breakers by `(service, host)` or `(service, shard)`.

#### Bulkheads: isolate the blast radius

Ship compartments. If `recommendations-svc` (nice-to-have) and `payments-svc` (critical) share one connection pool or one thread pool, a recommendations stall takes down payments. Give every dependency its **own** bounded pool, sized to its share of traffic.

```go
// Go bulkhead: per-dependency semaphore. Cheap, obvious, effective.
type Bulkhead struct{ sem chan struct{} }
func NewBulkhead(n int) *Bulkhead { return &Bulkhead{sem: make(chan struct{}, n)} }

func (b *Bulkhead) Do(ctx context.Context, f func() error) error {
    select {
    case b.sem <- struct{}{}:
        defer func() { <-b.sem }()
        return f()
    case <-ctx.Done():
        return ErrBulkheadFull // fail fast; do NOT queue past the caller's deadline ⚠️
    }
}

var (
    payments = NewBulkhead(40)  // critical: generous
    recs     = NewBulkhead(8)   // optional: strictly capped 🎯
)
```

#### Load shedding: say no early, say no cheaply

🎯 The core insight: **a request the client has already given up on is pure cost with zero value.** Queueing past the client's timeout converts a latency problem into a throughput collapse — you spend 100% of CPU producing responses nobody reads (this is *goodput collapse*).

```go
// Admission control middleware: bounded concurrency + queue-age shedding (CoDel-style).
// 📐 CoDel-ish params from Meta's fbthrift: target queue delay 5ms, interval 100ms.
func Admit(limit int, maxQueueAge time.Duration, next http.Handler) http.Handler {
    sem := make(chan struct{}, limit)
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        enqueued := time.Now()
        select {
        case sem <- struct{}{}:
            defer func() { <-sem }()
            if time.Since(enqueued) > maxQueueAge {
                shed(w, 1) // we waited too long; client is likely gone
                return
            }
            next.ServeHTTP(w, r)
        case <-r.Context().Done():
            return // client already hung up
        default:
            shed(w, 1)
        }
    })
}

func shed(w http.ResponseWriter, retryAfterSec int) {
    w.Header().Set("Retry-After", strconv.Itoa(retryAfterSec)) // RFC 9110 §10.2.3
    w.Header().Set("Content-Type", "application/problem+json") // RFC 9457
    w.WriteHeader(http.StatusServiceUnavailable)
    io.WriteString(w, `{"type":"https://api.acme.com/problems/overloaded",
      "title":"Service temporarily overloaded","status":503,"detail":"Shed to protect goodput"}`)
}
```

**429 vs 503 — pick deliberately:** `429` means *you* (this client/key) exceeded *your* quota; `503` means *the service* is over capacity and it isn't your fault. Both take `Retry-After`. Rate-limit headers are still an Internet-Draft (`draft-ietf-httpapi-ratelimit-headers`), but the field names are de facto standard:

```http
HTTP/2 429
content-type: application/problem+json
retry-after: 2
ratelimit-limit: 1000
ratelimit-remaining: 0
ratelimit-reset: 2
ratelimit-policy: 1000;w=60

{"type":"https://api.acme.com/problems/rate-limited","title":"Too Many Requests",
 "status":429,"detail":"1000 req/min exceeded for key ak_live_9f2","instance":"/v1/orders"}
```

🎯 **Shed by criticality, not randomly.** Tag every request at the edge (`X-Request-Criticality: critical | sheddable_plus | sheddable`). Under pressure, drop `sheddable` (analytics writes, prefetch, recommendations) first and never drop `critical` (checkout, auth). Random shedding at 20% means 20% of your checkouts fail. Criticality shedding at 20% means zero checkouts fail. 🔴 The revenue difference is enormous.

---

### 6.6 Graceful degradation: decide what "partial" looks like *before* the incident

Every composite endpoint needs a written answer to "what do we return when dependency X is down?" — decided at design time, encoded in the response schema, and tested.

| Dependency | Degradation | Client contract |
|---|---|---|
| Pricing service | Serve last-known price from Redis (≤15 min stale) | `"price": {...,"stale": true, "as_of": "..."}` |
| Recommendations | Omit entirely | `"recommendations": []` + `X-Degraded: recommendations` |
| Inventory | Optimistic "in stock", verify at checkout | Business accepts the oversell risk |
| Fraud scoring | Auto-approve under $50, queue above | Explicit risk policy, not an accident |
| Auth (IdP down) | Accept unexpired JWTs from cached JWKS | ⚠️ Never accept unsigned; see §4 |

```typescript
// Fastify: a composite endpoint that degrades instead of failing.
app.get("/v1/orders/:id/summary", async (req, reply) => {
  const [order, pricing, recs] = await Promise.allSettled([
    orders.get(req.params.id),                  // critical
    withBreaker("pricing", () => pricing.quote(req.params.id)),
    withBreaker("recs", () => recs.forOrder(req.params.id)),
  ]);
  if (order.status === "rejected") throw order.reason;   // no order => no response

  const degraded: string[] = [];
  let price = pricing.status === "fulfilled" ? pricing.value : await staleCache.get(`price:${req.params.id}`);
  if (pricing.status === "rejected") degraded.push("pricing");
  if (recs.status === "rejected") degraded.push("recommendations");

  if (degraded.length) reply.header("X-Degraded", degraded.join(","));
  // 🎯 Stale-but-served beats fresh-but-500 for read paths. Say so in the payload.
  return { order: order.value, price, priceStale: pricing.status === "rejected",
           recommendations: recs.status === "fulfilled" ? recs.value : [] };
});
```

📐 `Cache-Control: stale-if-error=86400` (RFC 5861) makes CDNs do this for you at the edge with zero application code — a 24 h safety net for GET traffic. Add `stale-while-revalidate=60` and your p99 stops including origin refills entirely.

---

### 6.7 Backpressure, queueing, and Little's Law 🎯

**Little's Law:** `L = λ × W` — average concurrency = arrival rate × average residence time. It is unconditional (no distributional assumptions) and it is the most useful equation in API capacity work.

Worked example: `checkout-svc` handles **800 rps**, mean latency **250 ms**.
- In-flight requests: `L = 800 × 0.25 = 200`. You need **200 concurrent execution slots**, not 200 CPUs — most of that is I/O wait.
- Of that 250 ms, **12 ms is DB time** (3 queries × 4 ms). Concurrent DB work: `800 × 0.012 = 9.6` connections. 📐 **Your pool should be ~16, not 200.** 🎯
- Downstream pricing call is 90 ms: `800 × 0.09 = 72` concurrent calls → bulkhead of ~96, and pricing must sustain 800 rps too.

⚠️ Little's Law uses the **mean**, not p50 and not p99. If your latency distribution is bimodal (cache hit 3 ms / miss 300 ms at 10% miss), the mean is `0.9×3 + 0.1×300 = 32.7 ms` — nothing like the p50 of 3 ms. Compute concurrency from the mean; size timeouts from the tail.

**Why utilization is a cliff, not a slope.** For an M/M/1 queue, `W = S / (1 − ρ)` where S is service time and ρ is utilization. 📐 At ρ=0.5 latency is 2× service time; at ρ=0.8 it is **5×**; at ρ=0.9 it is **10×**; at ρ=0.95 it is **20×**. This is why "CPU is only at 85%, we're fine" is wrong — you are already at 6.7× your service time and one traffic blip from the wall. **Target 50–70% steady-state utilization** for latency-sensitive APIs.

⚠️ **Unbounded queues are a bug, not a buffer.** An unbounded queue converts "we're overloaded" (visible, actionable, sheddable) into "we're slow" (invisible until every timeout fires at once). Every queue in your system — accept backlog, thread pool queue, channel, SQS consumer prefetch — needs a bound and a drop policy. `LinkedBlockingQueue` with no capacity argument is `Integer.MAX_VALUE`. 🔴

🎯 **Queue depth (and queue *age*) is the correct autoscaling signal**, not CPU. CPU is a lagging, saturating indicator; queue depth rises the instant arrival rate exceeds service rate. Scale on `in_flight / concurrency_limit` or `oldest_item_age_seconds`.

**Adaptive concurrency limits** beat static ones: Netflix's `concurrency-limits` (Gradient2, AIMD) and Envoy's adaptive concurrency filter both infer the limit from observed latency — when latency rises above the measured minimum-RTT baseline, the limit shrinks automatically. Use these when your dependency mix changes faster than you can retune constants.

---

### 6.8 Caching, end to end

| Layer | Latency | TTL range | Scope | Best for | Invalidation |
|---|---|---|---|---|---|
| Client / browser | 0 | 60 s – 1 y | Per user | Static assets, `immutable` bundles (RFC 8246) | Content-hashed URLs |
| CDN / edge | 5–30 ms | 1 s – 24 h | Public or keyed | Public GETs, images, catalog | Purge API, surrogate keys |
| API gateway | 1–5 ms | 1–60 s | Per route + auth scope | Hot public reads | TTL only, usually |
| App in-process (LRU) | <0.1 ms | 1–30 s | Per instance ⚠️ | Config, feature flags, JWKS | TTL + pub/sub |
| Redis / Memcached | 0.3–2 ms | 10 s – 24 h | Shared | Sessions, computed views, rate limits | Explicit delete + versioned keys |
| DB buffer pool / matview | 0.1–5 ms | — | Shared | Hot rows, aggregates | `REFRESH MATERIALIZED VIEW` |

⚠️ **Cache key design is a security control.** The catastrophic bug is caching a per-user response under a key that omits the auth scope — user A gets user B's orders. Non-negotiable rules:
- User-scoped responses: `Cache-Control: private, max-age=30` and **never** cache them in a shared tier without the subject in the key.
- Key = `v3:orders:{tenant_id}:{user_id}:{resource_id}:{fields_hash}`. Version prefix (`v3`) gives you instant mass invalidation by bump.
- `Vary: Accept-Encoding, Accept-Language` yes; `Vary: Authorization` on a CDN effectively disables sharing — restructure so cacheable resources are tenant-agnostic and scoping lives in the path. (See §4.)
- RFC 9213 gives you `CDN-Cache-Control` so you can tell the edge "cache 5 minutes" while telling browsers "don't cache" — different directives, one response.

#### Hit-rate math: the metric is the **miss** rate 🎯

Origin load = `λ × (1 − h)`. At λ = 10,000 rps:

| Hit rate | Origin rps | Δ vs previous |
|---|---|---|
| 80% | 2,000 | — |
| 90% | 1,000 | −50% |
| 95% | 500 | −50% |
| 99% | 100 | −80% |
| 99.9% | 10 | −90% |

Going 90% → 95% **halves** your origin fleet. Going 95% → 99% cuts it **5×**. Every "nine" of hit rate is another 10× reduction. This is why a 3-line `Cache-Control` change can be worth more than a quarter of query optimization. 🔴 Conversely: a deploy that accidentally adds `Cache-Control: no-store` takes you from 100 rps origin to 10,000 rps origin **instantly**. This is a top-3 cause of self-inflicted outages.

#### Stampede protection (cache dogpile) 🎯

A hot key with 10,000 rps expires. Recompute takes 400 ms. In that window **4,000 concurrent identical queries** hit Postgres. 🔴 Three composable fixes:

1. **Single-flight**: one recompute per key; everyone else waits on the same promise.
2. **TTL jitter**: `ttl = base × (0.9 + 0.2×rand())`. Stops synchronized expiry of the million keys you warmed in one batch job.
3. **Probabilistic early expiration (XFetch)** — Vattani et al., VLDB 2015. Refresh *before* expiry with probability rising as expiry nears: recompute if `now − δ·β·ln(rand()) ≥ expiry`, where δ is the measured recompute cost and β≈1. Elegant because the expensive-to-recompute keys refresh earliest.

```python
# FastAPI + redis-py: single-flight + XFetch + jitter, ~30 lines.
import math, random, time, json, asyncio

_inflight: dict[str, asyncio.Task] = {}   # per-process single-flight

async def cached(key: str, ttl: int, recompute):
    raw = await redis.get(key)
    if raw:
        env = json.loads(raw)
        # XFetch: probabilistically refresh early, proportional to recompute cost
        if time.time() - env["delta"] * 1.0 * math.log(random.random()) < env["expiry"]:
            return env["value"]
    if key in _inflight:                       # single-flight: coalesce concurrent misses
        return (await _inflight[key])["value"]
    async def fill():
        t0 = time.time()
        value = await recompute()
        delta = time.time() - t0
        jittered = int(ttl * (0.9 + 0.2 * random.random()))   # ⚠️ never a bare constant TTL
        env = {"value": value, "delta": delta, "expiry": time.time() + jittered}
        await redis.set(key, json.dumps(env), ex=jittered + 60)  # grace window for SWR
        return env
    task = asyncio.create_task(fill())
    _inflight[key] = task
    try:    return (await task)["value"]
    finally: _inflight.pop(key, None)
```

⚠️ `_inflight` is per-process. With 40 pods you still get 40 concurrent recomputes, not 4,000 — usually acceptable. If not, add a Redis `SET key NX PX 5000` lock and have losers serve stale.

📐 **Negative caching**: cache `404`s for 30–60 s. Without it, an enumeration scan or a broken client loop turns every miss into a full DB round trip. Keep the TTL short (a newly created resource must become visible fast) and **never** cache `5xx` as a value — that is what `stale-if-error` is for.

---

### 6.9 Payload performance

**Compression** — measured on a 240 KB `GET /v1/orders?limit=100` JSON response (repetitive keys compress spectacularly):

| Coding | Level | Size | Ratio | Encode throughput | Verdict |
|---|---|---|---|---|---|
| none | — | 240 KB | 1.0× | — | Only under ~1 KB |
| `gzip` (RFC 1952) | 6 | ~28 KB | 8.6× | ~70 MB/s/core | Universal floor |
| `br` (RFC 7932) | 4 | ~26 KB | 9.2× | ~120 MB/s/core | Best dynamic default |
| `br` | 11 | ~20 KB | 12× | **~1–2 MB/s/core** | 🔴 Static assets only, never dynamic |
| `zstd` (RFC 8878) | 3 | ~26 KB | 9.2× | ~450 MB/s/core | Best CPU/ratio; broad browser support since 2024 |

📐 Don't compress below **~1 KB** — the CPU plus the ~20-byte gzip framing exceed the win, and you lose a TLS record's worth of nothing. Don't double-compress already-compressed payloads (images, `.zip`, protobuf with embedded blobs). ⚠️ BREACH: compressing a response that contains *both* a secret and attacker-controlled reflected input leaks the secret by length oracle — see §4.

**Sparse fieldsets** are the cheapest payload win: `GET /v1/orders?fields=id,status,total,created_at` taking a 42 KB object down to 400 bytes. Implement as a projection all the way to SQL, not a post-serialization filter — otherwise you saved bandwidth and nothing else.

#### The N+1 API call problem 🎯

A mobile order-history screen calls `GET /v1/orders?limit=50` then `GET /v1/orders/{id}` 50 times. On a 4G connection with 60 ms RTT and HTTP/1.1 (6 parallel connections):

| Approach | Round trips | Wall clock | Server work |
|---|---|---|---|
| N+1 over HTTP/1.1 | 51 | ~510 ms | 51 handler invocations, 51 auth checks |
| N+1 over HTTP/2 (multiplexed) | 51 logical, 1 conn | ~180 ms | same 51 |
| `?include=line_items,customer` (compound doc) | 1 | ~90 ms | 1 handler, 3 queries |
| `POST /v1/batch` | 1 | ~95 ms | 1 handler, batched loads |

📐 HTTP/2 (RFC 9113) hides the symptom by multiplexing — typical server `SETTINGS_MAX_CONCURRENT_STREAMS` is **100–250** — but the server still does 51× the work: 51 auth checks, 51 log lines, 51 trace spans, 51 DB round trips. **Multiplexing is not a fix for a chatty API contract, it's an anesthetic.** Fix the contract with compound documents (§3), a batch endpoint, or GraphQL/BFF where genuinely appropriate (§1).

**Streaming** large collections: don't buffer 500 MB into memory to `JSON.stringify` it. Emit NDJSON (`application/x-ndjson`, one JSON object per line) over chunked transfer encoding, and respect backpressure:

```typescript
// Node: stream 2M rows without a heap spike. `write()` returning false = backpressure. ⚠️
reply.raw.writeHead(200, { "content-type": "application/x-ndjson",
                           "transfer-encoding": "chunked", "cache-control": "no-store" });
for await (const row of db.queryStream("SELECT id, status, total_cents FROM orders WHERE tenant_id=$1", [t])) {
  if (!reply.raw.write(JSON.stringify(row) + "\n")) {
    await once(reply.raw, "drain");     // ignoring this is how you OOM at 8GB RSS 🔴
  }
}
reply.raw.end();
```

**Pagination limits must actually be enforced.** `?limit=100000` should not be a denial-of-service primitive. 📐 Default 20, max 100 for detail objects, max 1000 for thin projections. Clamp and **echo the effective limit** in the response meta, or reject with a `400` problem+json — silently clamping without telling the client produces mystifying "missing data" bugs. Also cap total offset depth (`OFFSET 500000` is a table scan 🔴) — use keyset/cursor pagination (§3).

---

### 6.10 Downstream efficiency: where your latency actually lives

**Worked latency breakdown**, `GET /v1/orders/{id}` (real shape of a well-built service):

| Stage | p50 | p99 | Note |
|---|---|---|---|
| Client → edge RTT | 18 ms | 45 ms | TLS session reused |
| CDN + WAF | 2 ms | 6 ms | |
| Gateway: JWT verify (JWKS cached) | 1 ms | 3 ms | |
| Deserialize + validate | 2 ms | 5 ms | |
| Redis lookup (8% miss) | 1 ms | 4 ms | |
| Postgres: 2 queries | 14 ms | **120 ms** | ⚠️ p99 = pool wait + lock contention, not query time |
| `pricing-svc` HTTP call | 32 ms | **380 ms** | ⚠️ dominates the tail |
| Serialize 42 KB JSON | 3 ms | 9 ms | |
| gzip | 1 ms | 3 ms | |
| Response bytes on wire | 10 ms | 35 ms | |
| **Total** | **84 ms** | **610 ms** | |

🎯 **~93% of p99 is waiting on I/O you don't own.** Rewriting your JSON serializer buys 6 ms of p99. Adding a 60-second cache in front of `pricing-svc` buys 370 ms. Always profile before optimizing, and always suspect the network first.

**Query discipline:**
- ⚠️ `SELECT *` on a 40-column table with a 12 KB JSONB blob, when you need 4 columns, pulls ~12 KB per row over the wire and through the driver. Project explicitly. Bonus: explicit column lists let Postgres use index-only scans.
- ⚠️ ORM lazy loading is the database-layer N+1. 1 + 200 queries at 1.2 ms each = 241 ms of pure round-trip. Use `JOIN`, `IN (...)`, or a DataLoader-style batcher.
- 📐 Set `statement_timeout` on the API's DB role (e.g. 250 ms) so a bad query can't outlive the HTTP request. Set `idle_in_transaction_session_timeout` too — a leaked transaction pins a connection *and* blocks vacuum.
- Read replicas absorb read load but add replication lag (📐 typically 1–100 ms, spikes to seconds under write bursts). ⚠️ **Read-your-own-writes breaks**: user POSTs an order, immediately GETs it, hits a lagging replica, gets 404. Fix: route reads to the primary for N seconds after a write by that session (sticky "write token"), or pass the LSN and wait.

**Connection pool sizing** — use Little's Law, not vibes:

```
pool_size = target_rps × mean_db_time_per_request × safety_factor
          = 800 rps × 0.012 s × 1.5 = 14.4  →  16
```

📐 HikariCP's rule for CPU-bound workloads: `connections = (cores × 2) + effective_spindles`. Both formulas converge on "smaller than you think". 🔴 **A pool of 200 is slower than a pool of 16** — Postgres forks a process per connection (~5–10 MB each), and 200 concurrent queries on 8 cores means context-switch thrash plus lock contention. Default `max_connections` is **100**. With 40 pods × pool 20 = 800 connections you have already broken the database; put **PgBouncer in transaction mode** in between (⚠️ transaction mode breaks session state: prepared statements, `SET`, advisory locks, `LISTEN/NOTIFY`).

---

### 6.11 Concurrency models and connection reuse

| Model | Concurrency unit | Cost each | Fails when | Examples |
|---|---|---|---|---|
| Thread-per-request | OS thread | ~1 MB stack | 10k+ concurrent | Classic Java/Rails/PHP-FPM |
| Virtual threads | JVM continuation | ~few hundred B | Pinned by `synchronized`/native ⚠️ | Java 21+ (JEP 444) |
| Goroutines | Goroutine | 2–8 KB growable stack | Rarely; CPU-bound work | Go |
| Event loop (async) | Callback/coroutine | ~KB | **Any blocking call** ⚠️ | Node, Python asyncio |
| Process-per-core + loop | Process | Full runtime | Shared state needs IPC | Node cluster, Gunicorn+Uvicorn |

⚠️ **Blocking an event loop is the highest-severity, easiest-to-commit performance bug.** In Node, `zlib.gzipSync` on 5 MB, `crypto.pbkdf2Sync`, `JSON.parse` of a 20 MB body, or a tight `for` loop over 10⁶ items stalls **every** in-flight request on that process. 📐 Node's libuv threadpool defaults to `UV_THREADPOOL_SIZE=4` and is shared by `fs`, `crypto`, `dns.lookup`, and `zlib` async paths — four slow `fs` calls can starve DNS.

⚠️ In FastAPI, `def` handlers run in Starlette's AnyIO threadpool (📐 default **40** tokens), while `async def` handlers run on the loop. Putting a synchronous `psycopg2` or `requests` call inside an `async def` blocks the loop for the whole duration. Use `asyncpg`/`httpx.AsyncClient`, or `await asyncio.to_thread(...)`. The correct fix is *never* "add more workers".

**Connection reuse is free latency.** A cold HTTPS request costs DNS + TCP handshake (1 RTT) + TLS 1.3 handshake (1 RTT) ≈ 2 RTTs before a byte of request is sent. At 60 ms RTT that's **120 ms of pure overhead per call** 🔴. Keep-alive amortizes it to zero.

📐 Reuse checklist: Go — raise `MaxIdleConnsPerHost` from **2**; Node — use a shared `undici.Agent` (or `keepAlive: true`, default since Node 19); Python — a module-level `httpx.Client`/`requests.Session`, never a per-request client; nginx upstreams — `keepalive 64;` plus `proxy_http_version 1.1; proxy_set_header Connection "";` (without those two lines nginx opens a fresh connection every time ⚠️).

⚠️ **HTTP/2 + L4 load balancer = load imbalance.** One long-lived connection pins all its streams to one backend. Adding pods doesn't help because nobody reconnects. Fix: terminate H2 at an L7 proxy (Envoy/ALB), or force connection cycling — Envoy `max_connection_duration`, gRPC `MAX_CONNECTION_AGE` + `MAX_CONNECTION_AGE_GRACE`. 🎯 This is a top interview question and a top real-world surprise.

📐 Kernel knobs worth knowing: `net.core.somaxconn` (accept backlog; 4096 on modern Linux, **128** on older kernels — a silent SYN-drop source), `net.ipv4.ip_local_port_range` (default 32768–60999 ⇒ **~28,232** outbound connections per source IP/dest pair 🔴 — you hit this with connection churn long before you hit CPU), and nginx `keepalive_requests` (default 1000).

---

### 6.12 Load and performance testing

🎯 **Open vs closed models** is the concept that separates real load testing from theatre.
- **Closed model**: N virtual users, each sends a request, *waits for the response*, then sends the next. Concurrency is fixed; throughput is an output. Models a fixed pool of internal callers.
- **Open model**: requests arrive at rate λ regardless of whether prior ones finished. Concurrency is an output. **This is how the internet actually behaves** — real users don't slow down because your server did.

⚠️ **Coordinated omission** (Gil Tene's term): a closed-model generator that stalls for 10 s on one slow response *doesn't send* the ~1,000 requests it should have during that stall. Those requests would all have been slow. Your histogram records one 10-second sample instead of a thousand — reported p99 looks fine while real p99 is catastrophic. Fixes: use an open model (constant arrival rate), and measure latency from **intended** send time, not actual send time.

```javascript
// k6: open model with a real warmup and thresholds that fail the build.
import http from 'k6/http';
export const options = {
  scenarios: {
    checkout: {
      executor: 'ramping-arrival-rate',   // OPEN: arrivals independent of response time 🎯
      startRate: 200, timeUnit: '1s',
      preAllocatedVUs: 500, maxVUs: 5000, // if maxVUs saturates, k6 warns — that IS the finding
      stages: [
        { target: 200,  duration: '3m' },  // warmup: JIT, pools, caches, autoscaler settle ⚠️
        { target: 1200, duration: '5m' },
        { target: 1200, duration: '15m' }, // steady state — the ONLY window you report
        { target: 3000, duration: '5m' },  // push past the knee to find the breaking point
      ],
    },
  },
  thresholds: {
    'http_req_failed': ['rate<0.001'],
    'http_req_duration{expected_response:true}': ['p(99)<400', 'p(99.9)<1200'],
  },
};
export default function () {
  http.get(`https://api.acme.com/v1/orders/${__ENV.ORDER_ID}`,
           { headers: { Authorization: `Bearer ${__ENV.TOKEN}` }, tags: { name: 'GetOrder' } });
}
```

| Tool | Model | Scripting | CO-safe | Best for |
|---|---|---|---|---|
| **k6** | both (`*-arrival-rate` = open) | JS/TS | ✅ open executors | Default choice; CI thresholds |
| **Vegeta** | open (constant rate) | Go lib / CLI | ✅ + HDR output | Quick, precise rate tests |
| **Gatling** | both | Scala/Java/JS | ✅ | Enterprise reports, complex flows |
| **Locust** | closed (wait_time) | Python | ⚠️ needs care | Python shops, distributed swarms |
| **wrk / wrk2** | closed / **wrk2 = open** | Lua | wrk ❌, **wrk2 ✅** | Max throughput on one box |
| **oha** | closed, `-q` rate limit | none | partial | Fast local sanity check |

**Reading the histogram.** ⚠️ Averages are a lie: a service with p50=10 ms and p99=2 s has a mean of ~30 ms and looks healthy on a dashboard while 1 in 100 users waits 2 seconds. Always plot p50/p90/p99/p99.9 and max. 🔴 **Never average percentiles across instances or time buckets** — `avg(p99)` is mathematically meaningless. Aggregate the *histograms* (Prometheus `histogram_quantile` over summed buckets, or HdrHistogram merge), then compute the quantile.

📐 What to record per run: RPS achieved vs offered, error rate by status, p50/p99/p99.9, in-flight concurrency, CPU/mem/GC, DB pool wait time, cache hit rate. The **knee** — the offered rate where p99 leaves its plateau while throughput stops rising — is your real capacity number.

---

### 6.13 SLIs, SLOs, and error budgets

An **SLI** is a measured ratio of good events to valid events. An **SLO** is a target on that ratio over a window. The **error budget** is `1 − SLO` — the amount of failure you are *allowed* to spend.

| Indicator | Definition (be this precise) |
|---|---|
| Availability | `count(status < 500 and status != 429_from_our_bug) / count(all valid requests)` |
| Latency | `count(duration < 300 ms) / count(all)` — a **ratio**, not "p99 < 300 ms" 🎯 |
| Correctness | `count(responses passing schema+invariant checks) / count(all)` |
| Freshness | `count(responses with data younger than 60 s) / count(all)` |

🎯 Express latency SLOs as *proportion under threshold*, not as a percentile target. "99% of requests under 300 ms" composes arithmetically into an error budget; "p99 < 300 ms" does not, and it's ambiguous over which window.

📐 Budget sizes (30-day window): 99% = **7 h 18 m**; 99.9% = **43 m 12 s**; 99.95% = **21 m 36 s**; 99.99% = **4 m 19 s**. Note that four nines means a *single* 5-minute bad deploy blows the entire month.

**Burn-rate alerting** (Google SRE Workbook) — alert on *how fast* you're consuming budget, using multi-window multi-burn-rate to get both fast detection and low false-positive rate:

| Long window | Short window | Burn rate | Budget consumed | Action |
|---|---|---|---|---|
| 1 h | 5 m | 14.4× | 2% | **Page** |
| 6 h | 30 m | 6× | 5% | **Page** |
| 3 d | 6 h | 1× | 10% | Ticket |

```promql
# Recording rule: 5xx ratio over a window
record: job:slo_errors:ratio_rate1h
expr: sum(rate(http_server_request_duration_seconds_count{job="orders",http_response_status_code=~"5.."}[1h]))
    / sum(rate(http_server_request_duration_seconds_count{job="orders"}[1h]))

# Page only when BOTH the long and short window are burning fast (short window = fast recovery) 🎯
alert: OrdersErrorBudgetBurnFast
expr: job:slo_errors:ratio_rate1h  > (14.4 * 0.001)
  and job:slo_errors:ratio_rate5m  > (14.4 * 0.001)
for: 2m
labels: { severity: page }
```

🎯 The SLO is a **design input**, not a report card. "99.9% availability" mathematically forbids a synchronous dependency on a 99.5% service — you must cache it, make it async, or degrade past it. Run the composition math at design review and the architecture argues itself.

---

### 6.14 Observability: RED, traces, and the cardinality cliff

**The RED method** (Tom Wilkie) for every request-serving service: **R**ate (rps), **E**rrors (rps or ratio), **D**uration (histogram). Per `http.route`, per method, per status class. Pair it with **USE** (Utilization, Saturation, Errors — Brendan Gregg) for the resources underneath.

```go
// Go: RED via prometheus/client_golang. Note the label choices — they are the whole game.
var reqDuration = prometheus.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_server_request_duration_seconds",   // OTel semconv name (stable since 1.23)
    Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10},
}, []string{"http_request_method", "http_route", "http_response_status_code"})
// ✅ http_route = "/v1/orders/{orderId}"  (template — bounded cardinality)
// 🔴 url_path   = "/v1/orders/ord_8f2a..." (unbounded — millions of series, Prometheus OOM)
```

🔴 **Cardinality is the #1 way to destroy your metrics backend.** Series count = the *product* of label value counts. `route` (80) × `method` (5) × `status` (12) × `pod` (60) × buckets (12) ≈ 3.5M series for one metric. Add `user_id` and you're at 10⁹. Hard rules: **never** put user IDs, order IDs, raw paths, full URLs, error messages, or trace IDs in metric labels. Those belong in **logs and traces**, which are indexed for high cardinality. Keep a per-service series budget (📐 ~10⁵) and alert on `prometheus_tsdb_head_series`.

**Distributed tracing with OpenTelemetry.** Context propagates over W3C Trace Context (`traceparent`, a W3C Recommendation):

```http
GET /v1/orders/ord_8f2a HTTP/2
host: api.acme.com
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  └─ 32-hex trace-id ──────────┘ └ 16-hex span-id ┘ └ flags: 01 = sampled
tracestate: acme=p:checkout,v:3
baggage: tenant_id=acme_corp,criticality=critical
```

```typescript
// Node: OTel SDK. Auto-instrumentation gets you HTTP+DB spans; add the business attributes.
import { NodeSDK } from "@opentelemetry/sdk-node";
import { getNodeAutoInstrumentations } from "@opentelemetry/auto-instrumentations-node";
import { ParentBasedSampler, TraceIdRatioBasedSampler } from "@opentelemetry/sdk-trace-base";

new NodeSDK({
  instrumentations: [getNodeAutoInstrumentations()],
  // Head sampling: keep 2%. Errors/slow traces are rescued by TAIL sampling in the Collector. 🎯
  sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(0.02) }),
}).start();

// In the handler: high-cardinality identifiers go on SPANS, never on metrics labels.
trace.getActiveSpan()?.setAttributes({
  "acme.tenant_id": tenantId, "acme.order_id": orderId, "acme.cache_result": "miss",
});
```

📐 Sampling policy that works in practice: head-sample 1–5% of successes, then **tail-sample in the OTel Collector to keep 100% of traces containing an error or exceeding your latency SLO threshold**. You get full fidelity on exactly the traces you'll actually open.

**Span design:** one span per network boundary and per expensive local operation. ⚠️ Don't create a span per loop iteration (a 10,000-span trace is unusable and expensive) — use span events or aggregate attributes.

**Structured logs**: JSON, one event per request, with `trace_id` and `span_id` included so a log line links to its trace. 📐 Minimum field set: `timestamp, level, service, version, trace_id, span_id, http.route, http.method, http.status_code, duration_ms, tenant_id, user_id, error.type, error.message`. ⚠️ Never log `Authorization` headers, tokens, PII, or full request bodies (see §4).

**Instrument on day one** (before you have traffic, not after your first incident):
1. RED metrics per route with correct `http_route` templating.
2. `traceparent` propagation in *and* out of every client.
3. A `X-Request-Id`/`trace_id` echoed in every error response (RFC 9457 `instance` or an extension member) so support tickets are one grep away 🎯.
4. Dependency-level histograms: latency + error rate per downstream, per DB query class.
5. Saturation gauges: in-flight requests, pool `wait_time` and `active/idle`, queue depth, event-loop lag.
6. Cache hit/miss counters per cache name.
7. Client version / API version dimension — you cannot deprecate what you cannot count (§5).

**A good API dashboard**, top to bottom: SLO burn-rate gauges → RPS + error rate by status class → latency heatmap (p50/p90/p99/p99.9) → top 10 routes by error rate and by p99 → downstream dependency RED grid → saturation row (pool wait, in-flight, queue depth, event-loop lag, GC) → cache hit rates → deploy/config-change annotations overlaid on every panel. 🎯 That last one answers "did we cause it?" in three seconds.

---

### 6.15 Capacity planning and cost

**Sizing from measurements, not hope.** Load test says one `c7g.large` (2 vCPU) sustains **900 rps** at 60% CPU with p99 = 240 ms. Peak traffic is **12,000 rps**.

```
base       = 12,000 / 900              = 13.3 → 14 instances
+ headroom for a failed AZ (of 3)      = 14 / (2/3) = 21
+ N+1 for rolling deploys              = 22
round to a multiple of 3 AZs           = 24 instances
```

📐 Rules: leave **30–40% headroom** at peak (see the ρ→1 latency cliff in §6.7); survive the loss of one AZ *at peak*; count deploy surge capacity; and remember autoscaling takes 60–180 s to add a pod — traffic can double in 10 s (a push notification, a TV ad). Pre-scale for known events.

**Cost per million requests** (list prices, us-east-1, mid-2020s — re-verify before you budget; assumes 10 KB responses, 60 ms compute):

| Model | Cost / 1M requests | Notes |
|---|---|---|
| EC2 `c7g.large` at 900 rps | **≈ $0.022** | Compute only; you pay when idle 🔴 |
| Fargate 0.5 vCPU/1 GB | ≈ $0.06 | Same shape, less ops |
| ALB in front | **≈ $0.09** | 🔴 LCU is driven by **bytes**, not requests — 10 KB × 900 rps = 32 GB/h = ~32 LCU |
| API Gateway HTTP API | $1.00 | 10–45× your compute cost 🔴 |
| API Gateway REST API | $3.50 | Only if you need its extra features |
| Lambda (512 MB, 60 ms) | ≈ $0.70 | $0.20/M requests + ~$0.50/M GB-s |
| CloudFront requests | ≈ $1.00 | + ~$0.085/GB egress |
| **Egress, 10 KB × 1M** | **≈ $0.85** | 🔴 Frequently the largest single line item |

🎯 The lesson: at scale, **your per-request infrastructure tax often exceeds your compute**. A serverless + APIGW stack can be ~75× the marginal cost of the same work on reserved instances — which is completely correct at 5 rps and completely wrong at 5,000 rps. And the cheapest optimization is always the response that never leaves: a 95% CDN hit rate cuts every one of those lines by 20×.

**Autoscaling signals that actually work**, in order of preference: (1) in-flight requests / concurrency limit; (2) queue depth or oldest-item age; (3) rps per pod (only if per-request cost is uniform); (4) p99 latency; (5) CPU — 🔴 last resort, because it saturates late and lies for I/O-bound services. Always set `scale-down` cooldowns longer than `scale-up` (📐 5 min down, 30–60 s up) to avoid flapping, and set a floor that survives a cold-cache stampede.

---

### 6.16 Multi-region, failover, and DR

| Topology | RTO | RPO | Cost | Hard part |
|---|---|---|---|---|
| Single region, multi-AZ | mins–hours | 0 | 1× | Region-wide outage = you're down |
| Active–passive (warm) | 1–15 min | seconds (async repl) | ~1.4× | Failover is untested until it isn't ⚠️ |
| Active–active, region-partitioned data | ~0 for unaffected | 0 within a partition | ~2× | Routing users to their home region |
| Active–active, globally writable | ~0 | conflict-dependent | ~2.5× | Conflict resolution is a product decision 🎯 |

**Traffic steering:**
- **DNS failover** is cheap and universal but slow and unreliable: real failover = TTL + resolver misbehavior + client-side caching. ⚠️ Many resolvers floor TTLs at 30–60 s regardless of what you publish, and JVMs historically cached DNS forever (`networkaddress.cache.ttl`). 📐 Budget **2–5× your TTL** for actual convergence.
- **Anycast** (AWS Global Accelerator, Cloudflare) shifts traffic in seconds via BGP and is health-aware at the edge. Better RTO, more money, less control over which region a given user lands in.
- **Client-side failover** (SDK tries region A, falls back to region B on connect errors) is the fastest of all and the only one that works when DNS itself is the problem. Requires disciplined SDKs.

📐 Cross-region RTTs to plan around: `us-east-1 ↔ us-west-2` ≈ 60–70 ms; `us-east-1 ↔ eu-west-1` ≈ 75–85 ms; `us-east-1 ↔ ap-southeast-1` ≈ 220 ms. **Synchronous cross-region writes add a full RTT to every write** — for a checkout with 3 sequential writes that's +250 ms on the US–EU pair 🔴. This is why the dominant pattern is *single writer region + async read replicas*, or *partition by tenant so each tenant has a home region*.

🎯 **Idempotency is what makes cross-region retry safe — and it's usually broken.** If the client times out against region A and retries into region B, region B must recognize the `Idempotency-Key`. But your idempotency store is regional, and replication is async. Three real answers: (a) pin each key to an authoritative region and have B proxy the check to A; (b) make the *downstream* the dedupe point — send the same idempotency key to the payment processor and let them dedupe; (c) design the write as naturally idempotent (deterministic ID derived from the key, unique constraint enforces it). ⚠️ "We'll replicate the idempotency table asynchronously" is the option that double-charges customers during exactly the incident it was built for.

**Test failover on a schedule** (game days, or automated region evacuation). An untested failover path has roughly a 50% success rate, and you find out at the worst possible moment.

---

### 6.17 On-call runbook: the first five things

🎯 Each of these is "what a senior engineer types in the first 90 seconds."

**Latency spike (p99 up, errors flat)**
1. **Deploy/config diff** — what changed in the last 60 min? (Feature flags count.)
2. Is it **one route** or all? One tenant or all? (Break the dashboard down by `http_route` and `tenant_id`.)
3. **Dependency latency panel** — which downstream's p99 moved first? Traces sorted by duration will name it.
4. **Saturation**: pool `wait_time`, in-flight vs limit, queue depth, event-loop lag, GC pause. A rising *pool wait* with flat *query time* means the pool is the bottleneck, not the DB.
5. **Cache hit rate** — a drop from 95% → 60% is a 8× origin load increase and explains everything.

**Error-rate spike**
1. Which **status code** and which `problem.type`? 502/504 = upstream/timeouts; 500 = your code; 429 = a client or your own limiter.
2. **Is it one client?** Group by API key / user-agent / client version. A new mobile build shipping a bad loop is extremely common.
3. Deploy correlation — annotate on the graph; if it starts at deploy time, roll back *first*, diagnose after.
4. Grab 3 error traces and read the exception. Not the aggregate — the actual stack.
5. Check dependency **breaker state** and whether a certificate/credential just expired (📐 check cert expiry — it is always cert expiry more often than you'd think).

**One dependency degraded**
1. Is our **breaker open**? If not, why not — are its errors being counted?
2. Is our **timeout** to it shorter than our own budget? If not, we're amplifying their outage into ours.
3. Can we **degrade** (stale cache, default value, omit the field)? Flip the flag; don't wait for consensus.
4. Are we **retrying**? If yes, check the retry budget — we may be the reason they can't recover (metastability, §6.3).
5. Notify them with concrete data: error rate, start time, sample trace IDs, affected endpoints.

**Traffic surge**
1. Is it **real users or an attack/bot**? Check unique IPs, user-agents, auth-vs-anon ratio, geography.
2. **Rate limits** — are they firing? If not, tighten at the edge for anonymous traffic first.
3. Autoscaler status: is it scaling, or blocked (quota, no capacity, image pull, cold start)?
4. **Shed by criticality** — turn off recommendations/analytics/search suggestions before checkout degrades.
5. **Raise cache TTLs** at the CDN. A 60 s → 300 s bump on hot public reads is the single fastest load reduction available.

**Bad deploy**
1. **Roll back immediately.** Diagnosis is cheaper on a healthy system than on a burning one. 🎯
2. Confirm rollback actually took effect — check the running image digest, not the pipeline's green checkmark ⚠️.
3. Check for **irreversible side effects**: schema migrations, published events, mutated rows, cache formats the old version can't parse.
4. Was there a **contract change**? Run the consumer contract tests against production (§5).
5. Once stable: why did canary/staging miss it? Missing metric, insufficient canary duration, or traffic shape not represented — fix *that*, then re-deploy.

📐 Two habits that shorten every incident: annotate deploys and flag flips on every dashboard, and put the `trace_id` in every error response body. Half of on-call is answering "did we cause it, and where."


---

## 7. Asynchronous & Event-Driven APIs

Request-response is a lie you agree to tell when the work fits inside a socket timeout. It stops being true the moment the work takes longer than a human will wait, the moment the *server* needs to speak first, or the moment two systems must stay consistent without being simultaneously alive. Everything in this section is a different answer to one question: **who initiates, and how long does the connection live?**

### 7.1 Four shapes, and how to choose

| Pattern | Who initiates | Latency to delivery | Server cost | Firewall / NAT friendly | Ordering | Best at |
|---|---|---|---|---|---|---|
| **Short polling** | Client, on a timer | ½ × poll interval (avg) | 🔴 O(clients / interval) req/s, mostly empty | Perfect — plain GETs | Client-controlled | Low-frequency state, dumb clients, hostile networks |
| **Long polling** | Client, blocking | ~0 after event | One held request per client | Perfect | Total, per client | Fallback when push is unavailable |
| **Server push (SSE / WebSocket)** | Server, over a held connection | ~0 (single-digit ms) | 🔴 One TCP+TLS connection per client, forever | SSE yes (plain HTTP); WS usually, sometimes proxied to death | Per-connection, best effort | Live UIs, chat, tickers, agent tool streams |
| **Callback / webhook** | Server → *your* HTTP server | 100 ms – seconds (queued, retried) | Cheap, amortised, batched | Requires a public HTTPS endpoint ⚠️ | 🎯 **None. Never promise it.** | Server-to-server integrations, partner APIs |

🎯 The interview answer nobody gives: these are not four *transports*, they are four *failure models*. Polling loses nothing and wastes everything. Long polling and push move the buffering into RAM on your server, so a slow consumer becomes *your* memory problem. Webhooks move the buffer into durable storage, so a slow consumer becomes a retry queue and a bill. Pick where you want the buffer to live.

📐 The polling arithmetic that ends most arguments: 50,000 clients polling `GET /v1/orders/changes` every 10 s is **5,000 RPS** of which, at a 2 % change rate, 4,900 RPS return an empty array. At 400 bytes of response headers apiece that is ~2 MB/s of pure overhead, and your p99 for a real change is 5 s. The same 50,000 clients on SSE cost 50,000 idle connections — roughly 1–3 GB of RAM across a small fleet — and deliver in 8 ms. The crossover is almost always in favour of push above ~1 event per client per minute.

---

### 7.2 Webhooks, sender side

Webhooks are the most common async API and the most commonly botched. You are building a **durable, authenticated, retrying, at-least-once message bus whose transport is HTTP and whose consumers are strangers' undertested servers.** Design accordingly.

#### Event design and naming

Adopt `noun.verb-past-tense`, dot-separated, hierarchical, lowercase: `order.created`, `order.line_item.added`, `payment.refund.succeeded`. Hierarchy matters because subscribers filter on prefixes (`payment.*`). ⚠️ Never name events after the internal function that fired them (`sync_order_v2_done`) — that is your call stack leaking into a public contract you can never change.

🎯 **Thin vs fat events.** A *thin* (notification) event carries only identifiers; the consumer calls back into your REST API to fetch state. A *fat* (state-transfer) event carries the whole object.

| | Thin | Fat |
|---|---|---|
| Payload | ~300 B | 2–50 KB |
| Consumer must call back | Yes — 🔴 N webhooks → N API reads, and a burst of 10k events becomes a 10k-RPS read spike on *you* | No |
| Staleness | Consumer always reads current state (which may be *newer* than the event — surprising) | Snapshot at event time, correct-by-construction |
| Authorization | Re-checked on the read ✅ | Must be checked at fan-out time; a field the subscriber may not see must be stripped |
| Coupling | Consumer depends on your REST schema too | Consumer depends only on the event schema |

Ship **fat events with a `data.object` snapshot plus stable ids**, which is what Stripe, Shopify and GitHub all converged on, and include `previous_attributes` on update events so consumers can diff without a read. Add a `dataref`/claim-check URL when the body would exceed ~256 KB.

#### The delivery envelope

```json
{
  "id": "evt_01J8Z4R2K9QW3M7NBQ0X5T6VYA",
  "type": "payment.succeeded",
  "api_version": "2026-03-31",
  "created_at": "2026-07-27T11:04:19.472Z",
  "sequence": 918273645,
  "account_id": "acct_7Kq2",
  "idempotency_key": "req_9c1f...",
  "data": {
    "object": {
      "id": "pay_3PkQ8s2eZvKYlo2C",
      "object": "payment",
      "amount": 4999,
      "currency": "usd",
      "status": "succeeded",
      "order_id": "ord_9f2ab1",
      "customer_id": "cus_Nw8Rk1"
    },
    "previous_attributes": { "status": "processing" }
  }
}
```

📐 Memorise the four fields a consumer cannot function without: **`id`** (idempotency), **`type`** (dispatch), **`created_at`** (staleness), **`sequence`** or a per-object `version` (out-of-order detection). Everything else is domain.

#### Signing: HMAC over timestamp *and* body

The only scheme worth deploying. It is what [Standard Webhooks](https://www.standardwebhooks.com/) codified and what Stripe/Svix ship.

```ts
// Node 20+ / Fastify. Signer used by the delivery worker.
import { createHmac, timingSafeEqual, randomUUID } from 'node:crypto';

type Secret = { id: string; key: Buffer; state: 'active' | 'rotating' | 'retired' };

/** Signed content is EXACTLY `${id}.${timestamp}.${rawBody}` — no JSON re-serialisation. */
function sign(secrets: Secret[], webhookId: string, tsSeconds: number, rawBody: Buffer): string {
  const signedPayload = Buffer.concat([
    Buffer.from(`${webhookId}.${tsSeconds}.`, 'utf8'),
    rawBody,
  ]);
  // Emit one signature per non-retired secret → space-separated. This is what makes
  // zero-downtime key rotation possible: the receiver accepts if ANY of them match.
  return secrets
    .filter((s) => s.state !== 'retired')
    .map((s) => `v1,${createHmac('sha256', s.key).update(signedPayload).digest('base64')}`)
    .join(' ');
}

export function buildRequest(endpointSecrets: Secret[], eventBody: object) {
  const raw = Buffer.from(JSON.stringify(eventBody));      // serialise ONCE
  const webhookId = `msg_${randomUUID().replace(/-/g, '')}`;
  const ts = Math.floor(Date.now() / 1000);
  return {
    body: raw,
    headers: {
      'content-type': 'application/json',
      'webhook-id': webhookId,          // idempotency key for THIS delivery attempt group
      'webhook-timestamp': String(ts),  // seconds since epoch, UTC
      'webhook-signature': sign(endpointSecrets, webhookId, ts, raw),
      'user-agent': 'Acme-Webhooks/2.4',
    },
  };
}
```

⚠️ Four ways teams get this wrong, in descending order of frequency:

1. **Signing the parsed-and-reserialised body.** Key order, whitespace and Unicode escaping all change; the receiver's HMAC will never match. Sign bytes, transmit those exact bytes.
2. **Omitting the timestamp.** GitHub's `X-Hub-Signature-256` is a bare HMAC over the body — a valid signed request is replayable forever by anyone who captured it. Bind the signature to time.
3. **`===` on the digest.** Node/Python string comparison short-circuits on the first differing byte, which is a remotely measurable timing oracle. Use `crypto.timingSafeEqual` / `hmac.compare_digest`.
4. **One secret per endpoint with no rotation path.** You will need to rotate after a customer leaks it in a repo. Support ≥2 active secrets and a `POST /v1/webhook_endpoints/{id}/rotate_secret` that returns the new one and keeps the old valid for 24 h.

🎯 RFC 9421 (*HTTP Message Signatures*, Feb 2024) is the standards-track answer — `Signature-Input` + `Signature` over a covered component list, paired with `Content-Digest` (RFC 9530). It is strictly better (covers method, path and selected headers; supports asymmetric keys so consumers verify without holding a shared secret) and nearly nobody's consumers can parse it yet. Offer it as an *option* alongside the HMAC header; do not make it the only mode before 2027.

#### Retry schedule, dead-lettering, and turning endpoints off

📐 A production-grade schedule — exponential with full jitter, ~16 attempts, giving up after 72 h:

| Attempt | Delay after previous | Elapsed |
|---|---|---|
| 1 | 0 | 0 |
| 2 | 5 s | 5 s |
| 3 | 30 s | 35 s |
| 4 | 2 min | ~2.5 min |
| 5 | 10 min | ~13 min |
| 6 | 30 min | ~43 min |
| 7–9 | 1 h, 2 h, 4 h | ~7.7 h |
| 10–16 | 8 h × 7, jittered | 72 h → dead-letter |

Retry on: connection failure, TLS failure, timeout, `408`, `429`, `5xx`. Do **not** retry `400`, `401`, `403`, `410`, `422` — those are permanent consumer bugs; surface them loudly in the dashboard instead of hammering. Honour `Retry-After` on `429`/`503` when it is shorter than your cap.

📐 **Receiver timeout: 10 s connect+read is the right number** (Shopify uses 5 s, Slack 3 s, GitHub 10 s). Publish it. A consumer that needs 40 s to process is a consumer who must enqueue and return `202` (see 7.3).

⚠️ **Auto-disable, and page the *customer*, not yourself.** Rule that works: if an endpoint has had zero 2xx responses for 24 h **and** ≥100 failed deliveries, mark it `disabled`, stop consuming your delivery workers, email the account's technical contact, and keep the events queued as `undelivered` for the retention window (7 days) so a manual replay can catch up. 🔴 One customer whose endpoint 500s on every request will otherwise consume a delivery worker slot forever and add 16× amplification to your outbound egress.

#### Ordering — the promise you must not make

⚠️ Say it in your docs, in bold: **webhook deliveries are unordered.** Retries alone guarantee it: `order.updated`(v3) delivered on attempt 1 and `order.updated`(v2) redelivered after a 30 s backoff arrive out of order. If you serialise per-object to preserve order, one dead endpoint head-of-line-blocks that object's entire event stream, and your p99 delivery latency becomes the customer's worst outage. Instead, give consumers the tools to *detect* disorder: a monotonically increasing `sequence` on the envelope and a per-resource `version` inside `data.object`. That pushes a cheap `if (incoming.version <= stored.version) return;` onto the consumer and keeps your fan-out embarrassingly parallel.

#### Subscription management, endpoint verification, delivery logs

```http
POST /v1/webhook_endpoints HTTP/1.1
Authorization: Bearer sk_live_...
Content-Type: application/json

{"url":"https://hooks.acme-corp.com/stripe","enabled_events":["payment.*","order.created"],
 "description":"prod ingest","metadata":{"team":"payments"}}
```
```http
HTTP/1.1 201 Created
Location: /v1/webhook_endpoints/we_1P9k

{"id":"we_1P9k","url":"https://hooks.acme-corp.com/stripe","status":"pending_verification",
 "secret":"whsec_kQ3...","enabled_events":["payment.*","order.created"],"api_version":"2026-03-31"}
```

Before delivering anything, **verify the endpoint responds** — the challenge-response pattern, as in Slack's `url_verification`, SNS's `SubscriptionConfirmation`, and WebSub's `hub.challenge`:

```http
POST /stripe HTTP/1.1
webhook-id: msg_verify_01J8...
{"type":"endpoint.verification","data":{"challenge":"c8f1a0d2-..."}}
```
The endpoint must echo `{"challenge":"c8f1a0d2-..."}` within 10 s. This proves control of the URL, which matters because **the registration API is an SSRF cannon** ⚠️: an attacker registers `http://169.254.169.254/latest/meta-data/iam/security-credentials/` and reads your delivery log to exfiltrate your cloud credentials. Mitigations, all of them: HTTPS only; reject non-public IPs *after* DNS resolution; re-resolve and re-check at connect time (DNS rebinding defeats resolve-time checks); use a dedicated egress proxy with an allowlist of destination ports (443); never follow redirects; never surface the response *body* in the delivery log, only status + headers + first 2 KB, redacted.

Finally, keep **delivery logs** — for each attempt: timestamp, request headers/body (retained 7–30 days), response status, response body prefix, duration — and expose `POST /v1/events/{id}/resend?endpoint=we_1P9k`. 🎯 Manual replay is the single highest-ROI feature in a webhook product; it converts "we lost data during our outage" from a support escalation into a customer self-serve action.

---

### 7.3 Webhooks, receiver side

```python
# FastAPI receiver. Correct in the four ways that matter.
import hashlib, hmac, base64, time
from fastapi import APIRouter, Request, Response, HTTPException, BackgroundTasks

router = APIRouter()
TOLERANCE_SECONDS = 300          # 📐 5 minutes, the industry default replay window
SECRETS = [b"...primary...", b"...rotating..."]   # both accepted during rotation

def verify(raw: bytes, headers) -> str:
    msg_id, ts, sig_header = headers.get("webhook-id"), headers.get("webhook-timestamp"), headers.get("webhook-signature")
    if not (msg_id and ts and sig_header):
        raise HTTPException(400, "missing signature headers")
    try:
        skew = abs(time.time() - int(ts))
    except ValueError:
        raise HTTPException(400, "bad timestamp")
    if skew > TOLERANCE_SECONDS:                       # replay + clock-skew guard
        raise HTTPException(400, "timestamp outside tolerance")

    signed = msg_id.encode() + b"." + ts.encode() + b"." + raw
    expected = {base64.b64encode(hmac.new(k, signed, hashlib.sha256).digest()).decode() for k in SECRETS}
    provided = [p.split(",", 1)[1] for p in sig_header.split(" ") if p.startswith("v1,")]
    # constant-time compare against every candidate; never short-circuit on first byte
    if not any(hmac.compare_digest(p, e) for p in provided for e in expected):
        raise HTTPException(401, "signature mismatch")
    return msg_id

@router.post("/webhooks/acme")
async def receive(request: Request, bg: BackgroundTasks):
    raw = await request.body()          # ⚠️ RAW BYTES. Verify BEFORE json.loads().
    msg_id = verify(raw, request.headers)

    import json
    event = json.loads(raw)             # only now is parsing safe

    # 🎯 Idempotency at the edge: INSERT ... ON CONFLICT DO NOTHING is the whole trick.
    inserted = await db.fetchval(
        "INSERT INTO webhook_inbox (event_id, event_type, payload, received_at) "
        "VALUES ($1,$2,$3, now()) ON CONFLICT (event_id) DO NOTHING RETURNING 1",
        event["id"], event["type"], raw.decode(),
    )
    if inserted is None:
        return Response(status_code=200)   # duplicate → ack, do nothing

    bg.add_task(enqueue, event["id"])      # 🎯 respond fast, process async
    return Response(status_code=202)
```

⚠️ **Verify before parsing.** Two reasons: (a) your JSON parser is a much larger attack surface than an HMAC comparison, and running it on unauthenticated input from anyone who guesses your URL is free DoS; (b) most frameworks consume the body stream during parsing and hand you a re-serialised object, at which point the bytes you needed are gone. In Express you need `express.raw({type:'application/json'})` mounted **before** `express.json()` on that route; in Fastify, `addContentTypeParser` retaining the buffer; in Go, `io.ReadAll(r.Body)` then `json.Unmarshal` on the same slice.

🎯 **Respond in under 200 ms; do the work in a queue.** The sender's timeout is 5–10 s and their retry storm is your DDoS. Your handler should do: verify → dedupe-insert → enqueue → `202`. If your database is down you should return `503` (so the sender retries), not `200` (so the event is lost forever). This is the one place where returning an error is the *correct* behaviour.

**Out-of-order handling** is a compare-and-swap on version:

```sql
UPDATE orders
   SET status = $2, updated_at = now(), version = $3
 WHERE id = $1 AND version < $3;      -- no-op if we already applied a newer event
```

**Local development**: `cloudflared tunnel --url http://localhost:3000`, `ngrok http 3000`, `stripe listen --forward-to localhost:3000/webhooks`. ⚠️ The tunnel URL rotates on restart on free tiers, and the sender's SSRF checks may reject `*.trycloudflare.com` — keep a static reserved domain for anything a partner needs to point at for more than an hour.

---

### 7.4 Server-Sent Events

SSE is defined by the WHATWG HTML Living Standard, not an RFC. Media type `text/event-stream`, UTF-8, one-directional server→client, and it rides ordinary HTTP — which is why it traverses corporate proxies that eat WebSocket upgrades.

**The wire format, byte for byte.** A field is `name`, `:`, an optional single space, the value, then a line terminator (`\n`, `\r`, or `\r\n`). A blank line dispatches the accumulated event. A line beginning with `:` is a comment.

```
: ping — comment, ignored by clients, keeps proxies alive\n
\n
retry: 5000\n
\n
id: 918273645\n
event: order.status_changed\n
data: {"order_id":"ord_9f2ab1","status":"SHIPPED",\n
data:  "carrier":"DHL"}\n
\n
```
📐 Rules worth memorising: only four field names exist (`event`, `data`, `id`, `retry`); anything else is ignored. Multiple `data:` lines are joined with `\n`, so **multi-line JSON is legal** but a literal newline inside a value is not. `id:` sets the client's last-event-ID (a NUL in it is ignored). `retry:` must be an integer of milliseconds. Absent `event:`, the type is `message`.

```go
// Go net/http SSE endpoint with resumption and heartbeats.
func stream(w http.ResponseWriter, r *http.Request) {
	h := w.Header()
	h.Set("Content-Type", "text/event-stream")
	h.Set("Cache-Control", "no-cache, no-transform")
	h.Set("X-Accel-Buffering", "no") // ⚠️ nginx buffers proxied responses by default; without
	                                 // this (or proxy_buffering off) events arrive in 4 KB clumps.
	flusher, ok := w.(http.Flusher)
	if !ok { http.Error(w, "streaming unsupported", 500); return }

	// 🎯 Resumption: the browser replays its last id automatically on reconnect.
	since := r.Header.Get("Last-Event-ID")
	if since == "" { since = r.URL.Query().Get("last_event_id") } // for non-EventSource clients

	events, unsubscribe := bus.Subscribe(r.Context(), tenantFrom(r), since)
	defer unsubscribe()

	fmt.Fprint(w, "retry: 3000\n\n")
	flusher.Flush()

	heartbeat := time.NewTicker(15 * time.Second) // 📐 under every proxy idle timeout you'll meet
	defer heartbeat.Stop()

	for {
		select {
		case <-r.Context().Done():
			return
		case <-heartbeat.C:
			fmt.Fprint(w, ": hb\n\n")
			flusher.Flush()
		case e, open := <-events:
			if !open { return }
			// If the payload can contain \n you MUST split it across data: lines.
			fmt.Fprintf(w, "id: %d\nevent: %s\ndata: %s\n\n", e.Seq, e.Type, e.JSON)
			flusher.Flush()
		}
	}
}
```

```js
const es = new EventSource('/v1/orders/stream', { withCredentials: true });
es.addEventListener('order.status_changed', (ev) => {
  const { order_id, status } = JSON.parse(ev.data);
  store.apply(order_id, status);                 // ev.lastEventId is tracked by the browser
});
es.onerror = () => { /* browser auto-reconnects using `retry` + Last-Event-ID */ };
```

⚠️ **The failure semantics are counter-intuitive and cost people days.** A dropped TCP connection → the browser reconnects after `retry` ms with `Last-Event-ID`. But a response with a **non-200 status or a wrong `Content-Type` permanently fails the connection** — no reconnect, `onerror` fires once, `readyState === CLOSED`. So a single 502 from your load balancer during a deploy silently kills every SSE client until the user reloads the page. 📐 A `204 No Content` also terminates permanently — use it deliberately to tell a client "stop asking". Your reconnection strategy must therefore live in *your* code for anything non-trivial.

⚠️ **Auth.** `EventSource` cannot set headers — there is no way to send `Authorization: Bearer`. Your three options: (1) cookies with `withCredentials: true` (works, requires `Access-Control-Allow-Credentials` and an exact `Access-Control-Allow-Origin`, and needs CSRF thought — see section 4); (2) a **short-lived, single-use, stream-scoped token in the query string**, accepting that it lands in access logs and `Referer` — mint it from a `POST /v1/stream_tokens` with a 60 s TTL; (3) drop `EventSource` and use `fetch` + `ReadableStream` (e.g. `@microsoft/fetch-event-source`), which gives you headers, POST bodies and real reconnect control at the price of writing the line parser yourself. Option 3 is what every LLM streaming client does.

🔴 **Per-connection cost and the concurrency ceiling.** 📐 Browsers cap HTTP/1.1 at **6 connections per origin** — two SSE streams plus a slow upload and the tab deadlocks. Over HTTP/2 all streams multiplex on one connection, so the ceiling becomes the server's `SETTINGS_MAX_CONCURRENT_STREAMS` (nginx default **128**, Go's `http2` default 250, most CDNs 100). Serve SSE over h2/h3 and the browser limit evaporates. On the server, budget ~20–60 KB per idle SSE connection in Go (goroutine + bufio + TLS record buffers) and 40–100 KB in Node; the hard limits you will hit first are `ulimit -n` and your load balancer's connection quota, not CPU.

**SSE beats WebSockets when** the data flows one way, you want HTTP semantics (auth, caching headers, compression, status codes, per-request tracing, ordinary L7 routing), you need resumption for free, and you want it to work through the customer's proxy on the first try. That covers dashboards, notification feeds, job progress, and token-by-token LLM output. Reach for WebSockets when the client sends messages at high frequency, or you need binary frames.

---

### 7.5 WebSockets

RFC 6455. One TCP connection, framed, bidirectional, and — importantly — **it stops being HTTP after the handshake**, so every HTTP-shaped tool you own goes blind.

```http
GET /v1/realtime HTTP/1.1
Host: api.acme.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Protocol: acme.v2.json
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
Origin: https://app.acme.com
```
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: acme.v2.json
```
📐 `Sec-WebSocket-Accept` = `base64(SHA1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))`. The GUID is a constant in the RFC; its only purpose is to prove the peer is a real WebSocket server and not a confused HTTP cache. Over HTTP/2 the handshake becomes an extended `CONNECT` with a `:protocol` pseudo-header (**RFC 8441**, gated on `SETTINGS_ENABLE_CONNECT_PROTOCOL`); over HTTP/3, **RFC 9220**.

**Frames.** 2-byte minimum header: `FIN|RSV1-3|opcode(4)`, then `MASK|payload-len(7)`, then extended length (16 or 64 bits when len is 126 or 127), then a 4-byte masking key if `MASK`.

📐 Opcodes: `0x0` continuation, `0x1` text (UTF-8, validated), `0x2` binary, `0x8` close, `0x9` ping, `0xA` pong. `0x3–0x7` and `0xB–0xF` reserved. **Client→server frames MUST be masked** (a cache-poisoning defence, not a security feature); server→client frames must not be. Control frames (`0x8`–`0xA`) carry ≤125 bytes and cannot be fragmented.

📐 Close codes: `1000` normal, `1001` going away, `1002` protocol error, `1003` unacceptable data type, `1006` **abnormal — never sent on the wire**, synthesised locally when the TCP connection dies without a close frame (if you see 1006 in your logs, that is a network/proxy event, not an application decision), `1008` policy violation, `1009` message too big, `1011` internal error, `1012` service restart, `1013` try again later. `4000–4999` are yours: use `4001 unauthenticated`, `4003 forbidden`, `4029 rate limited` so clients can branch on reconnect policy.

```ts
// Node 20 + `ws` 8.x. Auth after upgrade, heartbeat, backpressure, Redis backplane.
import { WebSocketServer, WebSocket } from 'ws';
import Redis from 'ioredis';

const wss = new WebSocketServer({ noServer: true, maxPayload: 256 * 1024 }); // 📐 cap it
const sub = new Redis(), pub = new Redis();
const rooms = new Map<string, Set<WebSocket>>();

server.on('upgrade', (req, socket, head) => {
  // Reject at the HTTP layer where you can still send a status code.
  if (req.headers.origin !== 'https://app.acme.com') {
    socket.write('HTTP/1.1 403 Forbidden\r\n\r\n'); socket.destroy(); return;
  }
  wss.handleUpgrade(req, socket, head, (ws) => wss.emit('connection', ws, req));
});

wss.on('connection', (ws: any, req) => {
  ws.isAlive = true; ws.authed = false;
  ws.on('pong', () => { ws.isAlive = true; });        // 🎯 protocol-level, not app-level

  // ⚠️ First-message auth: nothing is delivered until the client proves identity.
  const authTimer = setTimeout(() => ws.close(4001, 'auth timeout'), 5_000);

  ws.on('message', async (buf: Buffer, isBinary: boolean) => {
    if (isBinary) return ws.close(1003, 'text only');
    const msg = JSON.parse(buf.toString());
    if (!ws.authed) {
      if (msg.op !== 'auth') return ws.close(4001, 'auth required');
      const claims = await verifyJwt(msg.token);       // section 4
      if (!claims) return ws.close(4001, 'bad token');
      ws.authed = true; ws.tenant = claims.tenant; clearTimeout(authTimer);
      // 📐 Enforce token expiry on a live socket — a 15-min JWT must not grant a 6-hour session.
      ws.expTimer = setTimeout(() => ws.close(4001, 'token expired'), claims.exp * 1000 - Date.now());
      return send(ws, { op: 'ready', session: crypto.randomUUID(), heartbeat_ms: 25_000 });
    }
    if (msg.op === 'subscribe') join(ws, `${ws.tenant}:${msg.channel}`);
  });

  ws.on('close', () => { clearTimeout(ws.authed ? ws.expTimer : authTimer); leaveAll(ws); });
});

function send(ws: WebSocket, obj: unknown) {
  // 🔴 Backpressure. A phone on a lift kernel-buffers nothing; bufferedAmount grows until the
  // process OOMs. Drop the slow consumer instead of dying for it.
  if (ws.bufferedAmount > 1_000_000) return ws.close(1013, 'slow consumer');
  ws.send(JSON.stringify(obj));
}

// 📐 Heartbeat every 25 s: under ALB's 60 s and Cloudflare's ~100 s idle timeouts.
setInterval(() => {
  for (const ws of wss.clients as Set<any>) {
    if (!ws.isAlive) { ws.terminate(); continue; }   // terminate(), not close() — peer is gone
    ws.isAlive = false; ws.ping();
  }
}, 25_000);

// Backplane: any node can publish; every node fans out to its own sockets.
sub.psubscribe('room:*');
sub.on('pmessage', (_p, channel, payload) => {
  for (const ws of rooms.get(channel.slice(5)) ?? []) send(ws, JSON.parse(payload));
});
```

**Client with exponential backoff and state resync** — the part everyone skips:

```js
class Realtime {
  constructor(url) { this.url = url; this.attempt = 0; this.lastSeq = 0; this.connect(); }
  connect() {
    this.ws = new WebSocket(this.url, 'acme.v2.json');
    this.ws.onopen = () => {
      this.attempt = 0;
      this.ws.send(JSON.stringify({ op: 'auth', token: getAccessToken() }));
    };
    this.ws.onmessage = (e) => {
      const m = JSON.parse(e.data);
      if (m.op === 'ready') {
        // 🎯 Resync, do not assume: replay the gap, then resubscribe. Missing this is why
        // "the UI is stale after the user's train went through a tunnel".
        this.ws.send(JSON.stringify({ op: 'resume', after_seq: this.lastSeq }));
        for (const c of this.channels) this.ws.send(JSON.stringify({ op: 'subscribe', channel: c }));
      }
      if (m.seq) this.lastSeq = m.seq;
      this.dispatch(m);
    };
    this.ws.onclose = (ev) => {
      if (ev.code === 4001) return refreshTokenThen(() => this.connect()); // don't spin
      const base = Math.min(30_000, 500 * 2 ** this.attempt++);
      setTimeout(() => this.connect(), base * (0.5 + Math.random() * 0.5)); // full-ish jitter
    };
  }
}
```

⚠️ **Authentication at connect time — pick your poison.**

| Method | Risk |
|---|---|
| `?token=` query param | Lands in access logs, proxy logs, APM traces, `Referer`. Mitigate with a 60 s single-use ticket, never a long-lived JWT. |
| Cookie | Automatic and invisible — which is exactly why it is CSWSH-able: **browsers do not apply CORS to WebSocket upgrades**. You *must* validate `Origin` server-side (RFC 6455 §10.2). Non-browser clients can forge `Origin`, so pair with a cookie + CSRF token. |
| `Sec-WebSocket-Protocol: bearer, <token>` hack | Keeps it out of the URL, but subprotocol values must be RFC 7230 tokens (no dots is fine, but base64 `=` padding is illegal — strip it), and the server must echo one value back or Chrome closes the socket. |
| First-message auth ✅ | Cleanest. Costs one RTT and an unauthenticated-socket budget; enforce a 5 s auth timeout and a low per-IP cap on unauthenticated sockets. |

⚠️ **Load balancers.** WebSockets need L4 or upgrade-aware L7. AWS ALB supports them natively (📐 idle timeout default **60 s** — heartbeat faster); NLB is 📐 **350 s** and unconfigurable; API Gateway WebSocket APIs cap at 📐 10 min idle / **2 h max connection lifetime**, so your client must survive a forced disconnect every two hours by design. You do **not** need sticky sessions if you use a pubsub backplane — the connection is stateful but any node can serve any client, which is the entire point of Redis/NATS/Kafka fan-out. You *do* need stickiness if you kept per-connection state in local memory, and that is a design smell you should fix instead.

📐 **Memory per connection**, measured, idle, TLS on: Go + `gorilla/websocket` with 1 KB buffers ≈ 10–20 KB; Node + `ws` ≈ 40–80 KB (V8 objects dominate); Elixir/Phoenix ≈ 5–10 KB. 🔴 A million connections is therefore 10–80 GB of RAM before you deliver a single message — 20–60 c6i.4xlarge-class instances just to *hold hands*, plus the NLB LCU bill. Ask whether SSE over HTTP/2, or polling at 30 s, gets you 95 % of the product for 5 % of the cost. Usually it does.

---

### 7.6 Long polling and HTTP streaming

```go
// Long poll: block up to 25 s, return early on the first event. Cursor-based, so no gaps.
func longPoll(w http.ResponseWriter, r *http.Request) {
	cursor := r.URL.Query().Get("cursor")
	ctx, cancel := context.WithTimeout(r.Context(), 25*time.Second) // 📐 under LB idle timeout
	defer cancel()

	if evs, next := store.Since(cursor, 100); len(evs) > 0 {        // drain backlog first
		writeJSON(w, page{Events: evs, Cursor: next}); return
	}
	select {
	case <-notify.Wait(ctx, tenantFrom(r)):
		evs, next := store.Since(cursor, 100)
		writeJSON(w, page{Events: evs, Cursor: next})
	case <-ctx.Done():
		writeJSON(w, page{Events: nil, Cursor: cursor})  // 200 with empty page, NOT 204/408
	}
}
```
⚠️ The two long-polling bugs: returning `204` on timeout (some clients treat it as terminal) and, far worse, **not draining the backlog before blocking** — an event that arrives between the client's previous response and its next request is lost forever unless the cursor is authoritative.

**HTTP streaming / NDJSON** is the right tool for bulk reads and long-running jobs: one connection, unbounded rows, no cursor bookkeeping.

```http
GET /v1/orders/export?since=2026-07-01 HTTP/1.1
Accept: application/x-ndjson
```
```http
HTTP/1.1 200 OK
Content-Type: application/x-ndjson
Transfer-Encoding: chunked

{"id":"ord_9f2ab1","total":4999,"status":"SHIPPED"}
{"id":"ord_9f2ab2","total":1250,"status":"PENDING"}
```
📐 `Transfer-Encoding: chunked` exists only in HTTP/1.1; HTTP/2 and HTTP/3 stream via DATA frames and **forbid the header entirely**. `application/json-seq` (RFC 7464) is the standardised sibling, framing each value with a `0x1E` record separator so a truncated stream is detectable — NDJSON gives you no way to distinguish "done" from "connection died mid-file". ⚠️ Fix that by emitting a final sentinel record (`{"_type":"eof","count":128401,"checksum":"..."}`) and having clients treat its absence as failure.

---

### 7.7 Brokers as the API

| | **Queue** (SQS, RabbitMQ classic/quorum) | **Topic / pubsub** (SNS, Google Pub/Sub, RabbitMQ fanout) | **Log** (Kafka, Redpanda, Kinesis, Pulsar) |
|---|---|---|---|
| Message lifetime | Deleted on ack | Deleted per-subscription on ack | 📐 Retained by time/size (default 7 days); **reads are non-destructive** |
| Consumers | Compete; one wins | Every subscription gets a copy | Consumer groups; one member per partition |
| Ordering | Best effort (SQS FIFO: per `MessageGroupId`) | None | 🎯 Total **per partition**, keyed by `ordering key` |
| Replay | ❌ gone | ❌ gone | ✅ seek to offset/timestamp — the killer feature |
| Adding a consumer later | Sees only new messages | Sees only new messages | Sees the entire retained history |
| Throughput ceiling | 📐 SQS standard: ~unlimited; FIFO 300 TPS (3,000 batched), high-throughput mode far more | High | Bounded by partition count × per-partition throughput |
| Max message | 📐 256 KB (SQS/SNS) | 📐 10 MB (Pub/Sub) | 📐 1 MB default (`max.message.bytes`) |
| Backpressure model | Visibility timeout (📐 default 30 s, max 12 h) | Ack deadline | Consumer lag (the only metric that matters) |

🎯 The distinction that decides architectures: **a queue is a work distributor; a log is a shared, replayable source of truth.** If you might ever want to add a consumer that needs history — a search indexer, an analytics sink, a rebuilt cache — you need a log. If you just need "do this job once", a queue is simpler and cheaper, and Kafka's partition/consumer-group/rebalance machinery is a tax you should not pay.

📐 Kafka numbers to keep in your head: `enable.idempotence=true` and `acks=all` are producer defaults since 3.0; `max.poll.interval.ms` = 300000 (exceed it and the broker evicts you mid-batch, causing the classic "my consumer processes the same 500 messages forever" rebalance loop ⚠️); `session.timeout.ms` = 45000 since 3.0. ZooKeeper is gone entirely as of Kafka 4.0 (2025) — KRaft only.

**Async request-reply** — an RPC over a broker, and the pattern that makes "async" usable for interactive work:

```python
# RabbitMQ (pika). Direct reply-to: a pseudo-queue that costs nothing to create.
import pika, uuid, json

conn = pika.BlockingConnection(pika.ConnectionParameters("mq.internal"))
ch = conn.channel()
pending: dict[str, dict] = {}

def on_reply(_ch, _method, props, body):
    fut = pending.pop(props.correlation_id, None)   # 🎯 correlation id, not queue order
    if fut is not None:
        fut["result"] = json.loads(body)

ch.basic_consume("amq.rabbitmq.reply-to", on_reply, auto_ack=True)

def price_order(order_id: str, timeout=5.0):
    corr = str(uuid.uuid4())
    pending[corr] = fut = {}
    ch.basic_publish(
        exchange="pricing", routing_key="price.request",
        properties=pika.BasicProperties(
            correlation_id=corr,
            reply_to="amq.rabbitmq.reply-to",       # ephemeral, per-connection
            expiration="5000",                      # 📐 TTL: don't price an order nobody awaits
            content_type="application/json",
            headers={"traceparent": current_traceparent()},
        ),
        body=json.dumps({"order_id": order_id}).encode(),
    )
    deadline = time.monotonic() + timeout
    while "result" not in fut and time.monotonic() < deadline:
        conn.process_data_events(time_limit=0.05)
    if "result" not in fut:
        pending.pop(corr, None)
        raise TimeoutError(f"pricing timed out for {order_id}")
    return fut["result"]
```
⚠️ Three rules: (1) always set a message TTL — an untimed request outlives its caller and gets answered into the void; (2) the reply consumer must tolerate replies for correlation ids it has forgotten (the caller timed out, or a *different process* sent the request); (3) never build a synchronous chain of these — three hops of 5 s timeouts is a 15 s user-visible p99 and a distributed deadlock waiting to happen.

**Dead-letter queues** are non-optional. SQS: a redrive policy with `maxReceiveCount: 5` → DLQ, plus a redrive-back-to-source action for after you ship the fix. RabbitMQ: `x-dead-letter-exchange` plus quorum-queue `delivery-limit`. Kafka has no native DLQ — you publish to `orders.events.DLT` yourself (Spring Kafka and Kafka Connect both do this by convention). 📐 Alert on DLQ depth > 0, always, with the message id in the alert.

---

### 7.8 The four event-driven patterns, and the three you must implement correctly

| Pattern | What the event carries | Coupling | Payload | Consumer complexity | Failure mode |
|---|---|---|---|---|---|
| **Event notification** | `{id, type, resource_url}` | Loose on schema, 🔴 tight on availability (consumer must call back) | ~200 B | Low | Callback storm; consumer reads state newer than the event |
| **Event-carried state transfer (ECST)** | Full current entity | Loose on availability, tight on schema | 2–50 KB | Medium — must handle out-of-order | Consumers silently fork into N stale replicas of your data |
| **Event sourcing** | Every state *change*, as the system of record | Tight — consumers learn your domain deltas | Small each, huge in aggregate | 🔴 High — must fold, snapshot, and handle schema evolution forever | Immutable history you can never fix; replay time grows without bound |
| **CQRS** | (a read model built from any of the above) | Read/write models diverge deliberately | n/a | Medium | Eventual consistency surfacing in the UI as "I saved it and it's not there" |

🎯 Default to **ECST for public/partner events** (self-contained, versionable, no callback amplification) and **event notification internally** when consumers already share your database's read replica. Event sourcing is a *storage* decision for a handful of aggregates where the audit log is the product (ledgers, order lifecycles) — it is not an integration style, and adopting it org-wide because "events" is how teams end up with a 4-billion-row table nobody can replay.

#### Transactional outbox — the only correct way to write and publish atomically

⚠️ `await db.commit(); await broker.publish(evt);` is broken and you will find out during an incident. If the process dies between the two lines, the order exists and nobody knows. If you flip the order, you publish events for transactions that rolled back. There is no distributed transaction between Postgres and Kafka worth having. **Write the event into the same database, in the same transaction.**

```sql
CREATE TABLE outbox (
  id             bigserial PRIMARY KEY,
  event_id       uuid        NOT NULL UNIQUE,     -- becomes the consumer's idempotency key
  aggregate_type text        NOT NULL,
  aggregate_id   text        NOT NULL,            -- → Kafka partition key, preserves per-order ordering
  event_type     text        NOT NULL,
  payload        jsonb       NOT NULL,
  traceparent    text,                            -- 🎯 carry the trace across the async boundary
  created_at     timestamptz NOT NULL DEFAULT now(),
  published_at   timestamptz
);
CREATE INDEX outbox_unpublished ON outbox (id) WHERE published_at IS NULL;
```
```sql
BEGIN;
  UPDATE orders SET status='SHIPPED', version=version+1 WHERE id='ord_9f2ab1' AND version=7;
  INSERT INTO outbox (event_id, aggregate_type, aggregate_id, event_type, payload, traceparent)
  VALUES (gen_random_uuid(), 'order', 'ord_9f2ab1', 'order.shipped',
          '{"order_id":"ord_9f2ab1","carrier":"DHL","version":8}'::jsonb, '00-4bf92f...-00f067aa-01');
COMMIT;
```
```go
// Relay. Runs on every app node; SKIP LOCKED makes it safely concurrent.
func drain(ctx context.Context, db *pgxpool.Pool, p *kafka.Writer) error {
	tx, err := db.Begin(ctx); if err != nil { return err }
	defer tx.Rollback(ctx)

	rows, err := tx.Query(ctx, `
	    SELECT id, event_id, aggregate_id, event_type, payload, traceparent
	      FROM outbox WHERE published_at IS NULL
	     ORDER BY id
	     LIMIT 200
	    FOR UPDATE SKIP LOCKED`)          // ⚠️ SKIP LOCKED, or N relays serialise into one
	if err != nil { return err }
	var msgs []kafka.Message; var ids []int64
	for rows.Next() { /* scan → append kafka.Message{Key: aggregateID, ...} */ }
	rows.Close()
	if len(msgs) == 0 { return tx.Commit(ctx) }

	if err := p.WriteMessages(ctx, msgs...); err != nil { return err }  // at-least-once: may dup
	_, err = tx.Exec(ctx, `UPDATE outbox SET published_at = now() WHERE id = ANY($1)`, ids)
	if err != nil { return err }
	return tx.Commit(ctx)
}
```
🎯 The subtle bug that bites teams who poll `WHERE id > watermark` instead of `WHERE published_at IS NULL`: **`bigserial` values are assigned at INSERT, not at COMMIT.** Transaction A takes id 100 and commits at t+5s; transaction B takes id 101 and commits at t+1s. A relay that advanced its watermark past 101 will never see 100. Row 100 is silently, permanently lost. Use the `published_at IS NULL` + `SKIP LOCKED` form above, or read the WAL directly with Debezium/logical decoding, which sees true commit order and eliminates polling latency entirely.

#### Idempotent consumers

```sql
CREATE TABLE processed_events (
  consumer     text        NOT NULL,
  event_id     uuid        NOT NULL,
  processed_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer, event_id)
);
-- Partition or TTL-delete at 30 days; this table grows at your full event rate.
```
The handler does the insert **and** the business write in one transaction: `INSERT ... ON CONFLICT DO NOTHING`; if zero rows were inserted, the event was already applied — ack and return. This turns at-least-once delivery into effectively-once *processing*, which is the only "exactly once" that exists. 🎯 When the side effect is external (charging a card, sending an email) you cannot get transactional atomicity — so make the *external* call idempotent too by passing the `event_id` as the provider's `Idempotency-Key`.

#### Sagas

A saga replaces a distributed transaction with a sequence of local transactions plus **compensations**. Orchestration (a central state machine) beats choreography (each service reacting to the last) at more than ~3 steps, because choreography leaves the business process with no single place to read, test, or debug.

```ts
// Orchestrator step table (persist state; the orchestrator itself must be crash-safe).
const bookOrder: Saga = {
  steps: [
    { name: 'reserve_inventory', run: r => inv.reserve(r.orderId, r.items),
                                 compensate: r => inv.release(r.orderId) },
    { name: 'authorize_payment', run: r => pay.authorize(r.customerId, r.amount, r.orderId),
                                 compensate: r => pay.void(r.orderId) },   // ⚠️ may be refund, not void
    { name: 'create_shipment',   run: r => ship.create(r.orderId, r.address),
                                 compensate: r => ship.cancel(r.orderId) },
  ],
};
```
⚠️ Compensations are **semantic, not magic**. `pay.void` works before capture and becomes `pay.refund` after — different money, different fees, different customer experience. And there is an interval where inventory is reserved but payment failed: readers must not see the order as confirmed. That is a **semantic lock** (a `PENDING` status) and it is your job to model it, not the framework's.

---

### 7.9 Event schemas, compatibility, and CloudEvents

A schema registry is a service that stores versioned schemas under a *subject* (usually `<topic>-value`) and enforces a compatibility rule on every registration. 📐 Confluent's wire format is `0x00` magic byte + 4-byte big-endian schema ID + Avro/Protobuf/JSON payload — which is why a naive `kafkacat` dump of an Avro topic shows five bytes of garbage before readable text.

| Rule | Meaning | Allowed changes | Upgrade order |
|---|---|---|---|
| **BACKWARD** (default) | New schema can read data written with the previous schema | Delete a field; add an **optional** field (with default) | 🎯 **Consumers first** |
| **FORWARD** | Previous schema can read data written with the new schema | Add a field; delete an **optional** field | 🎯 **Producers first** |
| **FULL** | Both | Add/remove optional fields with defaults only | Either |
| **\*\_TRANSITIVE** | Same, checked against **all** prior versions, not just the last | — | Either |
| **NONE** | Nothing is checked | Anything | Pray |

⚠️ The non-transitive variants only compare against the immediately previous version, so three individually-BACKWARD changes can produce a schema that cannot read version 1 — which is precisely what a log with 7-day retention and a replaying consumer will hand you. **Use `BACKWARD_TRANSITIVE` for event topics.** For Protobuf the rule is simpler and stricter: field numbers are permanent, `reserved` deleted numbers and names, never change a field's type, never renumber.

🎯 Versioning without breaking consumers, in order of preference: (1) add optional fields only, forever; (2) when you must break, publish `order.shipped.v2` to a **new topic/type** and dual-write both for one deprecation window (see section 5 for the governance side); (3) never mutate the meaning of an existing field — a `status` that gains a new enum value **is** a breaking change for every consumer with an exhaustive switch, so document your enums as open sets from day one.

**CloudEvents** (CNCF, spec v1.0.2) is a common envelope so that routers, gateways and observability tools can read metadata without knowing your domain. 📐 Required attributes: `specversion`, `id`, `source`, `type`. Common optional: `time`, `subject`, `datacontenttype`, `dataschema`.

```http
POST /events HTTP/1.1
Content-Type: application/json
ce-specversion: 1.0
ce-id: 01J8Z4R2K9QW3M7NBQ0X5T6VYA
ce-source: /acme/payments/eu-west-1
ce-type: com.acme.payment.succeeded.v1
ce-time: 2026-07-27T11:04:19.472Z
ce-subject: pay_3PkQ8s2eZvKYlo2C
ce-dataschema: https://schemas.acme.com/payment/succeeded/1-3-0.json
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

{"payment_id":"pay_3PkQ8s2eZvKYlo2C","amount":4999,"currency":"usd","order_id":"ord_9f2ab1"}
```
That is **binary mode** (attributes in `ce-` headers, domain data as the body — cheap to route, no double parsing). **Structured mode** puts everything in one `application/cloudevents+json` document, which is what you want when the event must survive transports that lose headers (SQS bodies, Kafka in older clients). The Distributed Tracing extension standardises `traceparent`/`tracestate` on the envelope; the Partitioning extension standardises `partitionkey`. 🎯 The value is not the field names — it is that Knative, EventBridge Pipes, Dapr, Azure Event Grid and every OpenTelemetry messaging instrumentation already understand them.

---

### 7.10 AsyncAPI 3.x

AsyncAPI 3.0 (Dec 2023) is OpenAPI's counterpart for message-driven APIs, and 3.0's headline change fixed the thing everyone got wrong in 2.x: **operations are now top level and decoupled from channels**, with `action: send | receive` instead of the perpetually ambiguous `publish`/`subscribe` (whose meaning flipped depending on whether you were the application or its client).

| OpenAPI 3.1 | AsyncAPI 3.0 |
|---|---|
| `paths` | `channels` (a topic, queue, or URL path) |
| operation (`get`, `post`) | `operations` with `action: send`/`receive` and a `channel: $ref` |
| request/response body | `messages` (`payload` + `headers`, both JSON Schema) |
| `servers` | `servers` (with `protocol: kafka \| amqp \| ws \| http`) |
| `components/schemas` | `components/{messages,schemas,messageTraits,operationTraits}` |
| — | `bindings` — protocol-specific config (Kafka partition key, AMQP exchange, WS method) |

```yaml
asyncapi: 3.0.0
info:
  title: Acme Payments Events
  version: 2026-03-31
servers:
  kafka-prod:
    host: b-1.acme.eu-west-1.kafka.amazonaws.com:9096
    protocol: kafka-secure
    security: [{ $ref: '#/components/securitySchemes/saslScram' }]
  webhooks:
    host: hooks.customer.example
    protocol: https
channels:
  payment-events:
    address: acme.payments.v1
    servers: [{ $ref: '#/servers/kafka-prod' }]
    messages:
      paymentSucceeded: { $ref: '#/components/messages/PaymentSucceeded' }
    bindings:
      kafka: { topic: acme.payments.v1, partitions: 24, replicas: 3 }
  customerWebhook:
    address: /webhooks/acme
    servers: [{ $ref: '#/servers/webhooks' }]
    messages:
      paymentSucceeded: { $ref: '#/components/messages/PaymentSucceeded' }
operations:
  emitPaymentSucceeded:
    action: send                      # this application SENDS onto the channel
    channel: { $ref: '#/channels/payment-events' }
    traits: [{ $ref: '#/components/operationTraits/kafkaKeyedByOrder' }]
  deliverPaymentSucceeded:
    action: send
    channel: { $ref: '#/channels/customerWebhook' }
    bindings:
      http: { method: POST }
components:
  messages:
    PaymentSucceeded:
      name: PaymentSucceeded
      contentType: application/json
      headers:
        type: object
        properties:
          webhook-id:        { type: string }
          webhook-timestamp: { type: string }
          webhook-signature: { type: string, description: 'v1,<base64 HMAC-SHA256>' }
      payload:
        $schema: 'https://json-schema.org/draft/2020-12/schema'
        type: object
        required: [id, type, created_at, data]
        properties:
          id:         { type: string, pattern: '^evt_[0-9A-HJKMNP-TV-Z]{26}$' }
          type:       { const: payment.succeeded }
          created_at: { type: string, format: date-time }
          sequence:   { type: integer, minimum: 0 }
          data:
            type: object
            properties:
              object:
                type: object
                required: [id, amount, currency, status]
                properties:
                  id:       { type: string }
                  amount:   { type: integer, description: minor units }
                  currency: { type: string, pattern: '^[a-z]{3}$' }
                  status:   { enum: [succeeded] }
      examples:
        - name: eurPayment
          payload: { id: evt_01J8Z4R2K9QW3M7NBQ0X5T6VYA, type: payment.succeeded,
                     created_at: '2026-07-27T11:04:19.472Z', sequence: 918273645,
                     data: { object: { id: pay_3PkQ8s2eZvKYlo2C, amount: 4999,
                                       currency: eur, status: succeeded } } }
```
🎯 The point of writing this file is that **one document describes both the Kafka topic and the customer-facing webhook**, because they carry the same message — which is exactly the invariant that drifts when the two are documented separately. Tooling: `@asyncapi/cli validate|generate`, Modelina for typed models, the React/HTML docs generator, and **Microcks**, which will mock the channel *and* run contract tests against a real broker.

---

### 7.11 Streaming data APIs: change feeds, CDC and bulk export

A **change feed** is a cursor-paged, monotonically ordered read of your mutation log — the thing customers actually want when they ask for webhooks:

```http
GET /v1/events?after=evt_01J8Z4R2K9QW3M7NBQ0X5T6VYA&limit=100&types=order.* HTTP/1.1
```
```json
{"data":[ /* … */ ],
 "has_more": true,
 "next_cursor": "evt_01J8Z4T7M0AB4N8PCQ1Y6U7WZB"}
```
🎯 Offer this **alongside** webhooks, always. It makes your webhooks recoverable: a customer whose endpoint was down for six hours replays the feed instead of opening a ticket. Cursor on an opaque, monotonic, tie-broken id (ULID/Snowflake), never on `created_at` — timestamps collide and clocks go backwards.

**CDC as an API** (Debezium reading the Postgres WAL or MySQL binlog into Kafka) is superb *internally* and a liability *externally*: your table schema becomes a public contract, and a column rename becomes a partner outage. If you expose CDC-derived streams, put a transformation layer in front that maps rows to domain events. That is precisely what the outbox pattern in 7.8 gives you — Debezium's outbox event router SMT exists for this reason.

**Bulk export** — the pattern for anything above ~100 MB, and 🎯 a top-5 API-design interview question:

```http
POST /v1/exports HTTP/1.1
{"resource":"orders","filters":{"created_after":"2026-01-01"},"format":"ndjson.gz"}

HTTP/1.1 202 Accepted
Location: /v1/exports/exp_7Kq2
Retry-After: 10
```
```http
GET /v1/exports/exp_7Kq2 HTTP/1.1

HTTP/1.1 200 OK
{"id":"exp_7Kq2","status":"succeeded","row_count":8412903,"bytes":1183492011,
 "files":[{"url":"https://s3.eu-west-1.amazonaws.com/acme-exports/exp_7Kq2/part-0000.ndjson.gz?X-Amz-Expires=3600&X-Amz-Signature=...",
           "sha256":"9f2a…","bytes":536870912}],
 "expires_at":"2026-07-27T12:04:19Z"}
```
🎯 Three reasons the signed-URL handoff wins: the bytes never touch your API tier (S3/GCS serves them, so a 1 GB download costs you nothing in application CPU or connection slots); resumable range requests come free; and the URL expires, so a leaked link is bounded. 📐 Split at ~500 MB per part, set the presign TTL to 1 h, and publish an `export.completed` webhook so the client does not poll. Send `Retry-After` on the polling endpoint and enforce it — otherwise every client polls at 100 ms.

---

### 7.12 Real-time at scale

**Fan-out on write** materialises a copy into every recipient's inbox at publish time: reads are O(1) and instant, writes are O(followers). **Fan-out on read** stores once and merges at query time: writes are O(1), reads are O(sources). 🔴 The arithmetic: a user with 40 M followers posting once, fanned out on write, is 40 M inserts — at 50 k inserts/s that is 13 minutes of tail latency and a write amplification of 40,000,000×. Every real system is hybrid: fan-out on write below a follower threshold (📐 Twitter's historical cutoff was ~10 k–1 M depending on era), fan-out on read for "celebrities", merged at read time. Say "hybrid, with a celebrity threshold" in the interview and you are done.

**Presence** is a distributed cache with a lie in it. Store `presence:{tenant}:{user} → node_id` in Redis with a 30 s TTL refreshed by the connection's heartbeat; on clean disconnect delete it, on crash let it expire. ⚠️ Never treat presence as consistent: a node that partitions away leaves ghosts for up to the TTL, and users on three devices need a reference count, not a boolean. Aggregate room membership with a sorted set keyed by `last_seen` so you can evict lazily.

**Backpressure** is the discipline that separates toys from products. Three policies, and you must pick one per stream: **drop-oldest** (tickers — the newest price is the only correct one), **conflate** (replace the queued update for the same key; a 60 Hz cursor position stream becomes 10 Hz for a slow client with zero correctness loss), **disconnect** (chat — you may not silently lose a message, so close with `1013` and force a resync from the change feed). 🔴 The default policy in most codebases is "buffer unboundedly and OOM at 3am", which is a choice you made by not making one.

📐 **The cost model for one million concurrent connections.** 40 KB RAM each ⇒ 40 GB, so ~14 nodes at 8 GB usable, ~20 with headroom. At 1 message/connection/s and 400 B/message that is 400 MB/s = **3.2 Gbps egress**, roughly **$0.08/GB × 1.44 PB/month ≈ $115 k/month** on default AWS egress before you count instances, NLB LCUs (~$0.006/LCU-hr, and new-connections plus active-connections both count), or the Redis backplane that must itself carry 1 M msg/s. 🔴 This is why "we'll just use WebSockets" is a budget decision, not a technical one — and why conflation, binary framing and delta encoding pay for themselves within a week at this scale.

---

### 7.13 Testing and debugging async APIs

**Contract-test the events, not just the endpoints.** Pact supports message pacts: the consumer declares "given an order exists, on receiving `order.shipped` I can extract `data.object.id` and `carrier`", and the provider verifies its real producer function emits something matching. This catches the two failures unit tests never do — the producer's serialiser diverging from the schema, and a consumer depending on a field the producer considers internal. Complement it with schema-registry compatibility checks wired into CI (`mvn schema-registry:test-compatibility` or the equivalent) so a breaking Avro change fails the build, not production.

**Replay production events into staging.** Because a log is non-destructive, you can point a staging consumer group at the production topic (read-only, sampled, PII-scrubbed) and get the only realistic load test that exists. For webhooks, keep raw bodies in the delivery log and ship a `replay --since` CLI. 🎯 A team that cannot replay yesterday's traffic cannot safely refactor a consumer.

**Trace context across the broker.** 🎯 This is the highest-value observability work in an event system. Propagate W3C `traceparent` (`00-<32-hex trace-id>-<16-hex span-id>-<2-hex flags>`) as a Kafka header / AMQP header / SQS message attribute / CloudEvents extension. The producer emits a `publish` span; the consumer starts a `process` span whose **parent link** is the producer span — a *link*, not a parent, for batch consumers, since one batch span legitimately has 500 upstreams. OpenTelemetry's messaging semantic conventions name the attributes (`messaging.system`, `messaging.destination.name`, `messaging.operation.type = publish|receive|process`, `messaging.message.id`). ⚠️ The outbox breaks the trace unless you persist `traceparent` in the outbox row — which is why it is a column in 7.8's schema.

**The "did it get delivered?" workflow** is a product feature, and building it is not optional. When a customer asks, support must be able to answer in under 60 seconds without an engineer. That requires, in order: search deliveries by `event_id`, by `object_id`, and by endpoint; per-attempt status, response code, response body prefix and duration; the exact bytes sent and the signature headers; and a one-click resend. Instrument four dashboards — **delivery success rate by endpoint**, **p50/p99 time from event creation to first 2xx**, **queue depth / consumer lag**, **DLQ depth** — and alert on lag and DLQ depth, never on throughput. 📐 Throughput dropping to zero is indistinguishable from a quiet Sunday; consumer lag climbing monotonically for 5 minutes never is.


---

