# Working with SignalR Hubs

This guide explains how to declare the SignalR hubs of an API in its OpenAPI specification, and what the generators
make of them.

> 💡 Choosing between a hub, a stream, webhooks and polling? See [[Working with Server Push]].

## Overview

An API often pushes beside its HTTP operations: notifications, progress, live values. With SignalR, the names of the
events and methods and the shape of what they carry are strings and types written by hand twice - on the server
(`Clients.All.SendAsync("SystemNotification", ...)`) and again in every client (`connection.On<SystemNotification>("SystemNotification", ...)`).
A typo or a renamed model compiles on both sides and fails at runtime.

The document extension `x-signalr-hubs` writes a hub down once, in the specification, and every generator reads it:

| Generator | What it generates per hub |
|-----------|---------------------------|
| Server (`.atc-rest-api-server`) | `I{Hub}HubClient` (the events, for a strongly typed hub), `I{Hub}Hub` (the methods, for the hub class to implement), `{Hub}HubContract` (the path, the names on the wire, `Send{Event}Async` for an untyped proxy) |
| C# client (`.atc-rest-api-client`, every mode) | `{Hub}HubClient` over a `HubConnection`: `On{Event}` per event, `{Method}Async` per method |
| TypeScript client (`generate client-typescript`) | `{hub}Hub.ts`: `create{Hub}HubConnection` (events to callbacks) and `{hub}HubMethods`; with React hooks `use{Hub}Hub` |

The payloads are the specification's component schemas, so a hub's events carry the same models as its operations,
generated once. A schema that only a hub uses is generated all the same (every generator emits every component schema).

## Declaring a hub

`x-signalr-hubs` is a document-level object: one entry per hub, its key names the hub.

```yaml
x-signalr-hubs:
  notifications:
    url: /hubs/notifications          # where the server maps it (default: /hubs/{key})
    events:                           # server to client
      - name: SystemNotification
        payload: '#/components/schemas/SystemNotification'
      - name: user-activity           # a name that is no identifier stays as it is on the wire
        payload: '#/components/schemas/UserActivityEvent'
      - name: Heartbeat               # no payload: the event carries nothing
    methods:                          # client to server
      - name: Subscribe
        payload: string[]
        returns: string
      - name: Unsubscribe
        payload: string
      - name: GetHistory
        payload: { type: integer, format: int32 }
        returns: { type: array, items: { $ref: '#/components/schemas/SystemNotification' } }
      - name: SwapCameras             # several arguments, in their order on the wire
        arguments:
          - name: cameraId
            payload: { type: string, format: uuid }
          - name: direction
            payload: SwapDirection
```

| Field | On | Meaning |
|-------|----|---------|
| `url` | hub | The path the server maps the hub at, from the server's root - not under the API's base path (`servers`). Default `/hubs/{key}` |
| `events[].name` | event | The event's name on the wire |
| `methods[].name` | method | The method's name on the wire |
| `payload` | event, method | What the event carries, or the method's argument: the short form of **one** argument, named `payload` in the generated code. Leave it out for nothing |
| `arguments` | event, method | **Several** arguments, in their order on the wire, each `{ name, payload }` - what SignalR sends for `SwapCameras(Guid cameraId, SwapDirection direction)`. At most 8 (what SignalR's typed handlers take). Use `payload` or `arguments`, not both |
| `returns` | method | What the method answers. Leave it out for nothing (`Task`, `Promise<void>`) |

A payload is written short or as a schema:

| Short | Schema | C# | TypeScript |
|-------|--------|----|------------|
| `'#/components/schemas/Notice'` or `Notice` | `{ $ref: '#/components/schemas/Notice' }` | `Notice` | `Notice` |
| `string` | `{ type: string }` (`format`: `uuid`, `date-time`, `date`, `uri`) | `string` (`Guid`, `DateTimeOffset`, `DateOnly`, `Uri`) | `string` |
| `integer` | `{ type: integer }` (`format: int64`) | `int` (`long`) | `number` |
| `number` | `{ type: number }` (`format: float`) | `double` (`float`) | `number` |
| `boolean` | `{ type: boolean }` | `bool` | `boolean` |
| `Notice[]`, `string[]` | `{ type: array, items: ... }` | `IReadOnlyList<Notice>` | `Notice[]` |

Each argument is a parameter under its own name on every side: `Task SwapCameras(Guid cameraId, SwapDirection
direction)` on the hub's interface, `SwapCamerasAsync(cameraId, direction, cancellationToken)` and
`OnCamerasSwapped(Action<Guid, SwapDirection>)` in the C# client, `swapCameras(cameraId, direction)` and
`onCamerasSwapped?: (cameraId, direction) => void` in TypeScript. A name a generated member takes itself
(`cancellationToken`, `clients` in C#; `connection`, `callbacks`, `event` and reserved words in TypeScript) is numbered
there (`cancellationToken2`) - the wire is positional, so the names never travel.

A member the generator cannot read is an error (`ATC_API_HUB001`, naming the hub, the member and the field), never an
event or a method generated without the value it carries: a payload, an answer or an argument it does not understand,
`payload` next to `arguments`, an argument without a name or a payload, a name twice, more than 8 arguments, `returns` on
an event, a member without a name. **An inline object or enum is not read** - move it to `components/schemas` and refer
to it.

A payload that names a schema the document does not have is an error (`ATC_API_SCH013`, naming the hub, the
member and the schema) under every validation strategy, as any other dangling reference. A schema that is an array or
primitive alias (`Tasks: array of Task`, `Score: integer`) is the type it names, as wherever else it is used. In C#
a model is written fully qualified (`global::{Project}.Generated[.{Segment}].Models.{Name}`), so a schema named like a
.NET type the hub file uses (`Task`) is still the model.

An event or a method declared twice is read once. A name that is no C# identifier (`user-activity`) is written in
PascalCase in code (`OnUserActivity`, `onUserActivity`) and stays as it is on the wire. Two names that give one
identifier, or a name a generated class already has a member of (an event `Events`, a method `Start`), are told apart
by a number (`Start2Async`) - the same in C# and TypeScript.

## Server

The server generator writes the hub's contract in `{Project}.Generated.Hubs`. The hub class implements it:

```csharp
public sealed class NotificationHub(INotificationService notifications)
    : Hub<INotificationsHubClient>, INotificationsHub
{
    public async Task<string> Subscribe(IReadOnlyList<string> payload)
    {
        await Clients.Caller.SystemNotification(new SystemNotification(...));   // typed: name and payload from the spec
        return await notifications.SubscribeAsync(Context.ConnectionId, payload);
    }

    public Task Unsubscribe(string payload) => ...;

    public Task<IReadOnlyList<SystemNotification>> GetHistory(int payload) => ...;
}

builder.Services.AddSignalR();
app.MapHub<NotificationHub>(NotificationsHubContract.Url);
```

- `I{Hub}HubClient` has a method per event whose name is a C# identifier - SignalR sends a method of a typed hub under
  its name. Use it with `Hub<I{Hub}HubClient>` and with `IHubContext<THub, I{Hub}HubClient>` (a service that pushes
  outside a hub call).
- An event whose name is no identifier (`user-activity`) cannot be a method of that interface. Send it with
  `{Hub}HubContract`'s extension on an untyped proxy: `hubContext.Clients.All.SendUserActivityAsync(activity)`, where
  `hubContext` is an `IHubContext<THub>`. Every event has a `Send{Event}Async`, so an untyped hub can use them all.
- `I{Hub}Hub` has the methods under their names on the wire. A method whose name is no identifier is named in
  PascalCase and needs `[HubMethodName({Hub}HubContract.Methods.X)]` on the hub's method.
- A hub may have more methods than the specification declares; only the declared ones are in the clients.

## C# client

A client project that references `Microsoft.AspNetCore.SignalR.Client` gets `{Hub}HubClient` in
`{Project}.Generated.Hubs`, in every generation mode. Without the package the generator reports
[ATC_API_DEP012](Analyzer-Rules) (information) and generates no hub client - the rest of the client is unaffected.
`atc-rest-api-gen generate client` adds the package to the project it scaffolds when the specification declares hubs.

```csharp
await using var hub = new NotificationsHubClient(
    new HubConnectionBuilder()
        .WithUrl(new Uri(serverAddress, NotificationsHubClient.Url))
        .WithAutomaticReconnect()
        .Build());

using var notifications = hub.OnSystemNotification(n => Show(n));          // Action<T> or Func<T, Task>
using var activity = hub.OnUserActivity(async a => await StoreAsync(a));   // dispose to unsubscribe

await hub.StartAsync(cancellationToken);
var subscriptionId = await hub.SubscribeAsync(["System", "User"], cancellationToken);
var history = await hub.GetHistoryAsync(10, cancellationToken);
```

The connection is the caller's to build: the address, the access token (`AccessTokenProvider`), the transports and the
reconnect policy are all `HubConnectionBuilder`'s. `hub.Connection` is the `HubConnection` itself, for its `State` and
its `Closed` / `Reconnecting` / `Reconnected` events. `Url` is the hub's path; `Events` and `Methods` hold the names on
the wire.

## TypeScript client

Per hub, `hubs/{hub}Hub.ts`:

```typescript
import { createNotificationsHubConnection, notificationsHubMethods } from './api/hubs';

const callbacks = { onSystemNotification: (n: SystemNotification) => toast.info(n.message) };
const connection = createNotificationsHubConnection('https://api.contoso.com', () => callbacks);
await connection.start();

const hub = notificationsHubMethods(connection);
const subscriptionId = await hub.subscribe(['System', 'User']);
```

- `create{Hub}HubConnection(serverUrl, callbacks)` builds the connection with `withAutomaticReconnect()`; each event
  goes to its callback, read when the event arrives (so callbacks can be swapped while it is open). An event without a
  payload types its argument as `unknown`.
- `{hub}HubMethods(connection)` has a function per method: it invokes the method under its name on the wire and
  resolves with its answer. A payload whose model renames properties or carries dates is converted both ways, as the
  HTTP client does.

With `--hooks ReactQuery` or `--hooks Swr`, `hubs/use{Hub}Hub.ts`:

```typescript
const { connectionState, isConnected, connect, disconnect, methods } = useNotificationsHub({
  onSystemNotification: (event) => toast.info(event.message),
});

await connect();
const subscriptionId = await methods.subscribe(['System']);
```

- It connects to the hub's path on the server the `ApiProvider`'s `baseUrl` is on: `https://host/api/v1` connects to
  `https://host/hubs/notifications`, a relative `/api/v1` to the page's server.
- A connection that closes (the server went away, the reconnects gave up) is let go of, so `connect()` starts a new one.
- A stop waits for the start to settle: React's StrictMode unmounts a component right after mounting it, and stopping
  during the negotiation would fail the start.
- `methods` (when the hub has any) invoke on the connection of the moment and reject while there is none.

## Azure SignalR Service

With Azure SignalR Service, the service holds the clients' connections instead of the API's instances. Scaling out then
needs no sticky sessions and no backplane. It is a hosting choice: the specification and the generated code stay as
they are, and the hub's path, events, methods and payloads are the same on the wire.

On the server, reference `Microsoft.Azure.SignalR` and add one call:

```csharp
builder.Services
    .AddSignalR()
    .AddAzureSignalR();   // reads Azure:SignalR:ConnectionString

app.MapHub<NotificationHub>(NotificationsHubContract.Url);   // unchanged
```

The connection string names the resource and how the API signs in to it. Prefer a managed identity to an access key:

| Connection string | Signs in with |
|-------------------|---------------|
| `Endpoint=https://<name>.service.signalr.net;AuthType=azure.msi;Version=1.0;` | the app's system-assigned managed identity (`;ClientId=<id>` for a user-assigned one) |
| `Endpoint=https://<name>.service.signalr.net;AuthType=azure;Version=1.0;` | `DefaultAzureCredential` - on a developer's machine, the account of `az login` or Visual Studio |
| `Endpoint=https://<name>.service.signalr.net;AccessKey=...;Version=1.0;` | an access key - keep it in user secrets, app settings or Key Vault, never in source |

**What stays the same**

- The hub class (`Hub<I{Hub}HubClient>, I{Hub}Hub`) and the services that push through
  `IHubContext<THub, I{Hub}HubClient>`. The SDK replaces what is underneath them.
- The clients. The generated C# `{Hub}HubClient` and the TypeScript `create{Hub}HubConnection` / `use{Hub}Hub` connect
  to the hub's path on the API as before. The API's negotiate answers with the service's address and an access token,
  and the client follows it. The negotiation must not be skipped: do not set `SkipNegotiation` on the
  `HubConnectionBuilder` (the generated TypeScript connection does not set it).
- Authentication. The client's token (`AccessTokenProvider`, `accessTokenFactory`) is checked by the API's negotiate,
  and `Context.User` in the hub is the user who negotiated. `[Authorize]` on the hub works as before.

**What to watch**

- **Service mode `Default`.** The hub's methods (`I{Hub}Hub`) run in the API, so the service must forward to it.
  `Serverless` mode has no hub server: the events can still be sent through the service's REST API, but no declared
  method is ever called.
- **The hub's name on the service is the class name** (`NotificationHub`), not its path. Two APIs on one resource with
  a hub class of the same name share its connections, groups and broadcasts. Set `ApplicationName` per API to keep
  them apart: `.AddAzureSignalR(o => o.ApplicationName = "orders")`.
- **CORS.** A browser client now also connects to `<name>.service.signalr.net`. The resource's own CORS settings decide
  which origins it accepts; the API's CORS still covers the negotiate.
- **Local development.** The local emulator only serves `Serverless` mode, so run the plain SignalR locally and turn
  the service on where a connection string is configured:

```csharp
var signalR = builder.Services.AddSignalR();
if (!string.IsNullOrEmpty(builder.Configuration["Azure:SignalR:ConnectionString"]))
{
    signalR.AddAzureSignalR();
}
```

With Aspire, the AppHost declares the resource (`builder.AddAzureSignalR("signalr")`) and passes it to the API with
`.WithReference(signalr)`. The API then reads it as the connection string `signalr`:
`.AddAzureSignalR(builder.Configuration.GetConnectionString("signalr"))`.

**Why the specification does not say it.** The specification describes the contract on the wire, and that contract
is the same with or without the service. Where the connections are held, and with which credentials, belongs to each
deployment's configuration. A local run, a test environment and production can differ, and a connection string has
no place in a document the clients are generated from. An `x-` key for it would also have nothing to generate: the
server's `AddSignalR()` and `MapHub` are the host's own two lines, and the clients do not change.

## In the Showcase

The [[Showcase Demo]] declares its `notifications` hub in `Showcase.yaml`. The API's `NotificationHub` is a
`Hub<INotificationsHubClient>, INotificationsHub` and its notification service pushes through
`IHubContext<NotificationHub, INotificationsHubClient>`; the Blazor app's `NotificationHubService` is built on the
generated `NotificationsHubClient`; the React apps' `useNotificationHub` wraps the generated `useNotificationsHub`.
The Playwright specs `notifications` and `webhook-demo` receive the hub's events in all three apps.
