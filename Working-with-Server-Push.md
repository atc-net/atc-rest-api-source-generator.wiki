# 📣 Working with Server Push (Streams, SignalR, Webhooks)

This guide compares the ways a server can get new data to a client **without the client asking again and again
(polling) or the user pressing refresh** - as far as this generator supports them. It is written for two readers:

- **Product owners and scrum masters** - read [Which one should I use?](#-which-one-should-i-use) and the
  [comparison](#-comparison); they are enough to pick one ("let's use a stream instead of the client polling").
- **Developers** - each option below has a minimal OpenAPI snippet, the names the generator emits on each side, and a
  link to the page with the details. This page does not repeat those pages.

## 📑 Table of Contents

- [The options in one sentence each](#-the-options-in-one-sentence-each)
- [Which one should I use?](#-which-one-should-i-use)
- [Comparison](#-comparison)
- [Polling, done cheaply (ETag and 304)](#-polling-done-cheaply-etag-and-304)
- [Streaming responses (Server-Sent Events and four other formats)](#-streaming-responses-server-sent-events-and-four-other-formats)
- [SignalR hubs](#-signalr-hubs)
- [Webhooks](#-webhooks)
- [Instead of polling](#-instead-of-polling)
- [What is not supported](#-what-is-not-supported)
- [In the Showcase](#-in-the-showcase)
- [Related pages](#-related-pages)

---

## 💬 The options in one sentence each

| Option | In plain words |
|--------|----------------|
| 🔁 **Polling** | The client asks "anything new?" every few seconds. Simple, but most answers are "no", and news is as late as the interval. With an ETag, a "no" costs a small `304 Not Modified` instead of the whole body. |
| 🌊 **Streaming** (Server-Sent Events) | The client makes **one** ordinary HTTP request and the server keeps the response open, sending each new item the moment it has it. One direction: server to client. |
| 📡 **SignalR hub** | A lasting connection (WebSockets, with fallbacks) where the server sends named events **and** the client calls methods on the server. Two directions. |
| 🔔 **Webhooks** | The *server* calls *another server's* URL with an HTTP POST when something happens. Server to server; nobody needs to stay connected. |

---

## 🧭 Which one should I use?

Answer the questions in order; the first "yes" is usually the answer.

| # | Question | If yes |
|---|----------|--------|
| 1 | Is the receiver **another system** (a backend, a partner, an integration) rather than a browser or app a user has open? | 🔔 **Webhooks** - the receiver does not have to stay connected, and is called when it matters |
| 2 | Does the client also need to **send** things back over the same live connection (join a topic, acknowledge, chat, ask the server for history)? | 📡 **SignalR hub** |
| 3 | Is it a **feed of items** in one direction (prices, progress, log lines, status changes, notifications) - and must a client that dropped **get what it missed**? | 🌊 **Streaming** with Server-Sent Events and `Last-Event-ID` |
| 4 | Is it a **one-way live feed** where missing an item during a reconnect is acceptable? | 🌊 **Streaming** (simplest) or 📡 **SignalR** (if the app already has a hub) |
| 5 | Does the data change **rarely** (minutes, hours), or do only a few clients look at it, or must it also work where nothing long-lived is allowed? | 🔁 **Polling with ETag / 304** is fine - keep it |

```mermaid
flowchart TD
    A[New data on the server] --> B{Who receives it?}
    B -->|Another server or system| W[🔔 Webhooks]
    B -->|A browser or an app a user has open| C{Does the client also call the server<br/>over the live connection?}
    C -->|Yes| S[📡 SignalR hub]
    C -->|No, one way| D{How often does it change?}
    D -->|Rarely, or few clients| P[🔁 Polling with ETag / 304]
    D -->|Often, or it must feel instant| E{Must a dropped client<br/>get what it missed?}
    E -->|Yes| R[🌊 Server-Sent Events<br/>with Last-Event-ID and a replay buffer]
    E -->|No| F[🌊 Streaming<br/>or 📡 SignalR if a hub exists]
```

> 💡 The options combine. The Showcase receives **webhooks** from other systems and forwards each to the browsers
> over its **SignalR** hub; it also offers the same notifications as an **HTTP stream**.

---

## 📊 Comparison

| | 🔁 Polling (+ ETag / 304) | 🌊 Streaming (SSE) | 📡 SignalR hub | 🔔 Webhooks |
|---|---|---|---|---|
| **Direction** | client asks, server answers | server → client | both ways | server → another server |
| **Transport** | repeated HTTP requests | one long HTTP response (`text/event-stream`; also JSON Lines, JSON Text Sequence, `multipart/mixed`, a streamed JSON array) | WebSockets, falling back to Server-Sent Events or long polling (chosen by SignalR) | an HTTP request per event, to the receiver's URL |
| **Declared in the spec as** | an ordinary `get` (+ `If-None-Match` parameter, `ETag` header, `304`) | `x-return-async-enumerable: true` (3.0 / 3.1) or `itemSchema` (3.2) | `x-signalr-hubs` (document level) | `webhooks:` (OpenAPI 3.1+) |
| **Server: generated** | result factories with the headers: `Ok(model, eTag: …)`, `NotModified(eTag: …)` | handler + `{Op}Result.Ok(IAsyncEnumerable<T>)`, for SSE also `Ok(IAsyncEnumerable<SseItem<T>>)` | `I{Hub}HubClient`, `I{Hub}Hub`, `{Hub}HubContract` | **receiving** endpoints: `IOn{Name}WebhookHandler`, `On{Name}WebhookResult`, `Map{Project}Webhooks()` |
| **C# client: generated** | `result.IsNotModified`, `result.ETagHeader` | `IAsyncEnumerable<T>` method; EndpointPerOperation result with `LastEventId` | `{Hub}HubClient` (`On{Event}`, `{Method}Async`) | nothing (sending is hand-written) |
| **TypeScript client: generated** | `notModified` arm of the result | `AsyncGenerator` method with `onEvent`; `use{Op}Stream` hook | `create{Hub}HubConnection`, `{hub}HubMethods`, `use{Hub}Hub` | type aliases for 3.0 `callbacks:` payloads only |
| **Works in a browser** | yes | yes (the clients read it with `fetch`, so a bearer token is sent) | yes (`@microsoft/signalr`) | not as a receiver - the receiver is a server |
| **Reconnect** | n/a - every poll is new | **not automatic**: the caller calls again | **TypeScript: automatic** (`withAutomaticReconnect()`: four tries over about 40 seconds, then it stays closed); C#: the caller's `HubConnectionBuilder` choice | n/a - the sender retries (hand-written) |
| **Get what was missed** | yes - the next poll reads the current state | yes, if the server keeps a replay buffer and the operation declares `Last-Event-ID` | no, by default - an event sent while a client is disconnected is gone (SignalR's opt-in stateful reconnect buffers through a brief drop only) | yes, if the sender retries until acknowledged |
| **Order** | n/a | in order on one stream | in order on one connection | not guaranteed - retries and parallel sends can reorder |
| **Proxies, firewalls** | no issues | plain HTTP; needs a heartbeat so an idle-timeout does not close it, and no response buffering in a proxy | WebSockets may be blocked; SignalR then falls back | the receiver must be reachable from the sender (public URL, firewall opening) |
| **Scaling out** | stateless - easy | each client holds a connection; several instances need a shared feed (a message bus) to see the same items | sticky sessions and a backplane (Redis) or Azure SignalR Service | a queue and retries for the sender |
| **Typical use** | a status page, a report that changes hourly | live prices, progress, logs, an activity feed | notifications with subscribe / unsubscribe, collaboration, dashboards that also send commands | order shipped, payment done, data changed - to partners and other systems |
| **Proven by the test suite** | the feature matrix's conditional 304 (C# and TypeScript clients) | the feature matrix's streams in every format, and the drop-and-resume | the feature matrix's SignalR hubs group (every C# and TypeScript client column) | snapshot tests of the generated receiver; not in the feature matrix |

---

## 🔁 Polling, done cheaply (ETag and 304)

Polling is the baseline the other options replace - and sometimes the right answer. With an **ETag** the server
gives each version of a resource a tag; the client sends the tag back as `If-None-Match`, and while nothing changed
the server answers **`304 Not Modified`** with no body.

```yaml
get:
  operationId: getOrderSummary
  parameters:
    - name: If-None-Match
      in: header
      required: false
      schema: { type: string }
  responses:
    '200':
      description: The summary
      headers:
        ETag: { schema: { type: string } }
      content:
        application/json:
          schema: { $ref: '#/components/schemas/OrderSummary' }
    '304':
      description: Unchanged since the ETag sent
      headers:
        ETag: { schema: { type: string } }
```

| Side | What you get |
|------|--------------|
| Server | `GetOrderSummaryResult.Ok(summary, eTag: etag)` and `GetOrderSummaryResult.NotModified(eTag: etag)`; the handler reads `parameters.IfNoneMatch` and computes the tag itself - nothing compares tags for you |
| C# client (EndpointPerOperation) | `result.IsNotModified` (not `IsSuccess`), `result.ETagHeader`; send `IfNoneMatch: etag` in the parameters |
| C# client (TypedClient) | use `typedClientResultStyle` Result: the Throw style throws for a 304, as for any 3xx it did not follow |
| TypeScript client | `result.status === 'notModified'` |

**✅ Pros**
- Works everywhere.
- Stateless: scales like any GET.
- A client that was offline simply reads the current state.

**❌ Cons**
- News is as late as the interval.
- Every client costs a request per interval, even when nothing changed.

> ⚠️ **React Query and SWR hooks:** a hook's query throws for anything but `ok`, so passing `If-None-Match` to a hook
> turns a 304 into an error. In a browser, let the HTTP cache send the condition (it revalidates a response that has
> an `ETag` by itself), and set the hook's interval with the options it passes through - React Query's
> `refetchInterval`, SWR's `refreshInterval`. Nothing in the generated code polls on its own.

Details: [Response headers](Working-with-OpenAPI#-response-headers) and
[Statuses below 400](Working-with-Error-Responses#-statuses-below-400).

---

## 🌊 Streaming responses (Server-Sent Events and four other formats)

The client sends one ordinary request; the server answers with a response that stays open and carries one item at a
time. For a live feed to a browser, **Server-Sent Events** (`text/event-stream`) is the format to choose: each event
can carry an id, so a client that dropped can ask to go on after the last one it read.

```yaml
get:
  operationId: listOrderUpdates
  x-return-async-enumerable: true          # OpenAPI 3.0 / 3.1; in 3.2 use itemSchema instead of schema
  parameters:
    - name: Last-Event-ID                  # declare it to allow a resume
      in: header
      required: false
      schema: { type: string }
  responses:
    '200':
      description: Order updates, one event each
      content:
        text/event-stream:
          schema:
            $ref: '#/components/schemas/OrderStatusUpdate'
```

| Side | What you get |
|------|--------------|
| Server | `IListOrderUpdatesHandler` returning `Task<ListOrderUpdatesResult>`; `ListOrderUpdatesResult.Ok(IAsyncEnumerable<OrderStatusUpdate>)` writes each item as an event, `Ok(IAsyncEnumerable<SseItem<OrderStatusUpdate>>)` lets you set each event's id, name and retry time |
| C# client (TypedClient) | `IAsyncEnumerable<OrderStatusUpdate> ListOrderUpdatesAsync(…)` - `await foreach`; the Result style returns a `StreamingEndpointResponse<T>` with `LastEventId` |
| C# client (EndpointPerOperation) | `ListOrderUpdatesEndpointResult` - the items are `Content`, errors are typed, `LastEventId` / `EventName` / `Retry` say what the last event said; with `Last-Event-ID` declared, `ReadResumingAsync` reads across reconnects |
| TypeScript client | `api.orders.listOrderUpdates(…, { 'Last-Event-ID': id }, signal, onEvent)` - an `AsyncGenerator`; `onEvent` hands out each event's `lastEventId` |
| React Query / SWR | `useListOrderUpdatesStream(…)` → `{ items, status, error, cancel, reset }` |

Besides Server-Sent Events the same declaration streams as JSON Lines (`application/jsonl`), JSON Text Sequence
(`application/json-seq`), `multipart/mixed` or a streamed JSON array (`application/json`) - every generated client
reads all five the same way. Those formats have no event ids, so they cannot resume; use them for one-off long
results (an export, a large list) rather than live feeds. JSON Lines and JSON Text Sequences also stream **request
bodies** (an import of records the handler reads one at a time) - see [[Working with JSON Lines]].

**✅ Pros**
- Plain HTTP: the same endpoint, security, rate limiting and ProblemDetails errors as any other operation.
- Typed end to end from one operation in the spec; no extra package on the server.
- Resume with `Last-Event-ID`: a client can get what it missed - if the server keeps the items to replay.
- One direction is often all a screen needs.

**❌ Cons and things to watch**
- **Reconnecting is the C# EndpointPerOperation client's (`ReadResumingAsync`) or the caller's.** The generated
  clients read the stream with `HttpClient` / `fetch`, not the browser's `EventSource`. An operation that declares
  `Last-Event-ID` gets `ReadResumingAsync` in the EndpointPerOperation client; elsewhere the caller calls the
  operation again with the last event id. The `use…Stream` hooks give the items only - for a resume, use the client
  method.
- **The replay is yours to build.** The server needs a bounded buffer of recent items keyed by event id; the
  generator does not keep one.
- **A heartbeat is needed** for a stream that can be quiet: proxies and load balancers close an idle connection.
  ASP.NET Core's event writer has no comment line, so send a named event (`ping`) - every generated client skips it.
- **An error after the headers cuts the stream.** The response starts with the first item, or after
  `SequentialStreamWriter.FirstItemWait` (one second) without it: a stream that throws before that is a problem
  answer, one that throws later is a 200 whose body ends early. Check the request's input before the handler returns
  the stream.
- **One open connection per client.** Browsers allow about six HTTP/1.1 connections per server; HTTP/2 lifts that.
  Several server instances need a shared source (a message bus) so each sees every item.

Details: [IAsyncEnumerable Streaming](Working-with-OpenAPI#-return-200---iasyncenumerable-streaming) (formats,
`x-sse-item-events`, what the server writes, heartbeat, replay, fan-out, `itemSchema`),
[C# client](Working-with-CSharp-Client#-consuming-streaming-responses-iasyncenumerablet) (the resume loop),
[TypeScript client](Working-with-TypeScript-Client#-streaming) (`onEvent`, the stream hooks).

---

## 📡 SignalR hubs

A hub is a lasting connection with named **events** (server to client) and **methods** (client to server). The
document extension `x-signalr-hubs` writes the hub down once, so the server and every client agree on the names and
the payload types.

```yaml
x-signalr-hubs:
  orders:
    url: /hubs/orders
    events:
      - name: OrderChanged
        payload: '#/components/schemas/OrderStatusUpdate'
    methods:
      - name: Follow
        payload: string[]          # the order ids to follow
        returns: string
```

| Side | What you get |
|------|--------------|
| Server | `IOrdersHubClient` (the events, for `Hub<IOrdersHubClient>` and `IHubContext<THub, IOrdersHubClient>`), `IOrdersHub` (the methods your hub implements), `OrdersHubContract` (`Url`, the names on the wire, `SendOrderChangedAsync`); you call `AddSignalR()` and `MapHub<OrdersHub>(OrdersHubContract.Url)` |
| C# client | `OrdersHubClient` over your `HubConnection`: `OnOrderChanged(…)`, `FollowAsync(…)` - needs the `Microsoft.AspNetCore.SignalR.Client` package |
| TypeScript client | `createOrdersHubConnection(baseUrl, callbacks)`, `ordersHubMethods(connection)` - needs `@microsoft/signalr` |
| React Query / SWR | `useOrdersHub({ onOrderChanged })` → `{ connectionState, isConnected, connect, disconnect, methods }` |

**✅ Pros**
- Two-way: the client can subscribe, unsubscribe and ask for things over the same connection.
- The generated TypeScript connection reconnects by itself (`withAutomaticReconnect()`: four tries, at 0, 2, 10
  and 30 seconds; after that it stays closed and `connect()` starts a new one); SignalR picks the best transport and
  falls back.
- One hub serves many kinds of events; the server can send to one connection, a group or everyone.

**❌ Cons and things to watch**
- **No replay by default.** An event sent while a client is disconnected is lost. SignalR's stateful reconnect
  (`AllowStatefulReconnects` on `MapHub`, `WithStatefulReconnect()` / `withStatefulReconnect()` on the client)
  buffers messages through a brief drop - the generated TypeScript connection does not turn it on, and a longer
  outage loses events either way. When missing one matters, have the client re-read the current state after
  `Reconnected` (a method like `GetHistory`, or an ordinary GET).
- **Scaling out** needs sticky sessions and a backplane (Redis) or Azure SignalR Service - SignalR's requirement, not
  the generator's. A generated hub moves to Azure SignalR Service with a host setting; see
  [Azure SignalR Service](Working-with-SignalR-Hubs#-azure-signalr-service).
- **More moving parts:** a hub class, a client package, a connection to manage; WebSockets can be blocked by a proxy
  (SignalR then falls back).
- The generated TypeScript connection takes the server URL only - no access-token option. For a hub that requires
  authentication, build the `HubConnection` yourself (`withUrl(url, { accessTokenFactory })`) and use
  `{hub}HubMethods(connection)` with it. The C# client takes your own `HubConnection`, token included.
- Hub streaming (`IAsyncEnumerable` / `ChannelReader` members) is not modelled. An event or a method carries one
  `payload`, or several `arguments` (at most 8) in their order on the wire.

Details: [[Working with SignalR Hubs]].

---

## 🔔 Webhooks

A webhook is an HTTP request **from one server to another** when something happens - the receiver does not keep a
connection open, and can be down for a while if the sender retries. OpenAPI 3.1 declares them under `webhooks:`.

```yaml
openapi: 3.1.1
webhooks:
  orderShipped:
    post:
      operationId: onOrderShipped
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/ShippingNotification' }
      responses:
        '200': { description: Acknowledged }
```

| Side | What you get |
|------|--------------|
| Server | the **receiving** side: `IOnOrderShippedWebhookHandler`, `OnOrderShippedWebhookParameters`, `OnOrderShippedWebhookResult`, mapped by `app.Map{Project}Webhooks()` at `POST /webhooks/order-shipped` (`webhookBasePath`, `generateWebhooks` in the marker file) |
| C# client | nothing for webhooks - the payload models are generated like every component schema |
| TypeScript client | nothing for `webhooks:`; for an operation's OpenAPI 3.0 `callbacks:` it emits payload type aliases (`webhooks/Webhooks.ts`) |

**✅ Pros**
- The receiver needs no open connection and no polling; it is called when it matters.
- Plain HTTP POST - any language and platform can send or receive one.
- With retries on the sending side, a receiver that was down catches up.

**❌ Cons and things to watch**
- **Only the receiver is generated.** Sending - the list of subscribers and their URLs, the POST, retries with
  back-off, a dead-letter queue, signing the body - is hand-written.
- **Secure the receiver yourself.** The generated webhook endpoints carry no authorization and no signature check;
  verify the sender (a shared secret or signature, or authorization on the routes).
- **Delivery is at least once, order is not guaranteed** once retries are involved: make the handler idempotent
  (an event id) and tolerant of order.
- The receiver must be reachable from the sender - a public URL or an opening in the firewall. Not for browsers.
- OpenAPI 3.1 or later; in a 3.0 document declare the receiving endpoint as an ordinary path.

Details: [[Working with Webhooks]], and for 3.0 callbacks
[Webhook Callbacks](Working-with-TypeScript-Client#-webhook-callbacks-operation-callbacks).

---

## 🔄 Instead of polling

**From a polling screen to a stream** (the smallest change, one-way):

1. Keep the GET that loads the screen - it gives the current state on open and after a reconnect.
2. Add an operation that streams the **changes** as Server-Sent Events: `x-return-async-enumerable: true` and
   `text/event-stream` (or `itemSchema` in 3.2), with a `Last-Event-ID` header parameter.
3. On the server, publish each change to an in-process feed (or a message bus when there are several instances),
   give each event an id from a sequence, keep the latest ones in a buffer for replay, and send a `ping` when it is
   quiet - the Showcase's `ListLivePriceEventsHandler` and `LivePriceFeed` do all of it.
4. In the client, replace the timer with `await foreach` (C#) or `for await` (TypeScript) over the generated method;
   on a drop, call again with the last event id. In React, `use{Op}Stream` replaces `refetchInterval` when no resume
   is needed.

**From a polling screen to a hub** (when the screen also sends, or the app already has a hub):

1. Add an event to `x-signalr-hubs` with the model the screen polls for (and methods to follow or unfollow).
2. Implement `I{Hub}Hub` on a `Hub<I{Hub}HubClient>` and push from your services through
   `IHubContext<THub, I{Hub}HubClient>` where the data changes.
3. In the client, subscribe with `On{Event}` (C#) or `use{Hub}Hub({ on{Event} })` (React), and re-read the state with
   the ordinary GET after a reconnect.

**Keep polling (with ETag / 304) when:**
- the data changes rarely, or only a few clients look at it - a stream or hub costs a connection per client all day;
- a client is offline for long stretches and only needs the current state when it comes back;
- the network between client and server does not allow long-lived connections;
- the consumer is a batch job that runs on a schedule anyway.

---

## 🚫 What is not supported

| Not supported | Instead |
|---------------|---------|
| Raw WebSocket endpoints (`app.UseWebSockets()` / your own protocol) | a SignalR hub, or hand-written code next to the generated endpoints |
| gRPC and gRPC streaming | not part of this generator (OpenAPI describes HTTP APIs) |
| Long polling as an operation pattern (a GET that waits for a change) | a stream; a handler can wait before answering, but nothing is generated for it |
| A TypeScript or TypedClient client that reconnects a stream by itself, or resumes inside the `use…Stream` hooks | the resume loop around the client method (the C# EndpointPerOperation client has `ReadResumingAsync`) |
| A replay buffer, fan-out or heartbeat on the server | the handler's own code (the Showcase's `LivePriceFeed`) |
| SignalR hub streaming members, groups or users in the spec | hand-written on the hub; `Clients.Group(…)` works with the generated typed interface |
| An access token on the generated TypeScript hub connection | build the `HubConnection` yourself |
| Sending webhooks; receivers for 3.0 `callbacks:` | hand-written sender; declare a receiver as an ordinary path |
| HTTP/2 server push, WebTransport | - |

---

## 🎪 In the Showcase

| Option | Where | What it shows |
|--------|-------|---------------|
| 🌊 Streaming, five formats, drop and resume | Live Streams page - `LiveStreams.razor`, `LiveStreamsPage.tsx`; `GET /streams/prices/…` (`listPriceEvents` and the other four) | the same prices in all five formats; `listPriceEvents` drops after five events on request (`dropAfter`) and is resumed with `Last-Event-ID` |
| 🌊 A long-lived feed | `listLivePriceEvents` - `ListLivePriceEventsHandler`, `LivePriceFeed` | heartbeat (`ping`), replay from a buffer (`X-Events-Missed`), fan-out with a bounded queue per subscriber |
| 🌊 A streamed list | Accounts streaming page; Notifications page's "HTTP stream" (`listNotifications`, a streamed JSON array) | items rendered as they arrive |
| 📡 SignalR | Notifications page - the `notifications` hub, `NotificationHub`, `NotificationHubService` (Blazor), `useNotificationHub` (React) | typed events and methods in all three apps |
| 🔔 Webhooks | Webhook Demo page; `OnSystemNotificationWebhookHandler`, `OnUserActivityWebhookHandler`, `OnDataChangeWebhookHandler` | a webhook received at `/webhooks/…` and forwarded to the browsers over SignalR |
| 🔁 ETag / 304 | Documents page - `getDocumentSummary` | `GetDocumentSummaryResult.NotModified(eTag: …)` for an unchanged `If-None-Match` |

See [[Showcase Demo]].

---

## 🔗 Related pages

- [[Working with OpenAPI]] - streaming declarations, response headers
- [[Working with C# Client|Working-with-CSharp-Client]] - consuming and resuming streams
- [[Working with TypeScript Client]] - streaming methods and hooks, 3.0 callbacks
- [[Working with SignalR Hubs]]
- [[Working with Webhooks]]
- [[Working with Error Responses]] - 304 and the other statuses below 400
