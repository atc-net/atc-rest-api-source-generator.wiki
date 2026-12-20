# 🔌 Working with C# Client

The source generator can emit a C# client for any OpenAPI specification. Two shapes are available, selected with `generationMode` in the [[Marker Files|Marker-Files]]:

| Mode                      | Shape                                        | Extra packages    |
|---------------------------|----------------------------------------------|-------------------|
| `TypedClient` *(default)* | One client class, one method per operation   | `Microsoft.Extensions.Http` for the `I{Api}Client` interface and the `Add{Api}Client()` registration; `Atc.Rest.Client` 2.8.1+ only for files (`IFileContent`: an upload, a binary property) and the Result style - without it those are `ATC_API_DEP014` |
| `EndpointPerOperation`    | One endpoint class + interface per operation | `Atc.Rest.Client` 2.8.1+ |

Both modes generate the same models. The difference is how you call the API and how you handle failures.

> 💡 A first client of your own API, from scratch: [[Getting Started with Basic]] (step 8). The examples below use a
> third-party specification, Eloverblik's, to show a client of an API you do not own; runnable versions live in the
> repository under `sample/ThirdParty-EPO-Clients/EloverblikThirdPartyApiClient-App` and
> `sample/ThirdParty-Typed-Clients/EloverblikThirdPartyApiClient-App`. Its specification has no `operationId`s, so the
> method names are built from the paths (`GetThirdpartyapiApiAuthorization...Async`); with operationIds they are
> `ListPetsAsync`, `GetPetByIdAsync`.

---

## 🧭 Choosing a Mode

Pick **`TypedClient`** when you want the smallest surface and the fewest dependencies. One injected class exposes every operation, methods return the payload directly, and non-success responses throw. This is the natural fit for consuming a third-party API where you mostly care about the happy path and are content to let failures bubble up as exceptions.

Pick **`EndpointPerOperation`** when you want to handle each status code explicitly. Every operation gets its own interface, so a class can depend on exactly the one call it needs rather than the whole API — which keeps constructors honest and makes unit tests trivial to mock. Results are returned as wrappers with `IsOk` / `IsUnauthorized` / `IsNotFound` branches instead of throwing, so error handling becomes a compile-time concern.

---

## 📦 Project Setup

### TypedClient

`.atc-rest-api-client`:

```json
{
  "generate": true,
  "generationMode": "TypedClient",
  "namespace": "Eloverblik.Api.ThirdPartyApi"
}
```

`.csproj`:

```xml
<ItemGroup>
  <!-- the interface and Add{Api}Client() are generated when this is referenced -->
  <PackageReference Include="Microsoft.Extensions.Http" Version="10.0.*" />
</ItemGroup>

<ItemGroup>
  <AdditionalFiles Include="api-1.yaml" />
  <AdditionalFiles Include=".atc-rest-api-client" />
</ItemGroup>
```

### EndpointPerOperation

`.atc-rest-api-client`:

```json
{
  "generate": true,
  "generationMode": "EndpointPerOperation",
  "namespace": "Eloverblik.Api.ThirdPartyApi",
  "httpClientName": "Eloverblik-ApiClient"
}
```

`.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Atc.Rest.Client" Version="2.8.1" />
</ItemGroup>

<ItemGroup>
  <AdditionalFiles Include="api-1.yaml" />
  <AdditionalFiles Include=".atc-rest-api-client" />
</ItemGroup>
```

The `httpClientName` value becomes the generated `Constants.HttpClientName` constant — see [HTTP Client Name Resolution](Marker-Files#-http-client-name-resolution).

---

## 🔧 Wiring Up a TypedClient

The generated client takes an `HttpClient` in its constructor, so register it as a *typed client* and let `IHttpClientFactory` own the lifetime:

```csharp
var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddHttpClient<ThirdPartyApiClient>(client =>
{
	client.BaseAddress = new Uri("https://api.eloverblik.dk");
	client.Timeout = TimeSpan.FromSeconds(100);
});

using var host = builder.Build();

var client = host.Services.GetRequiredService<ThirdPartyApiClient>();
```

Each method takes a generated parameters record and returns the response payload directly:

```csharp
var isAlive = await client.GetThirdpartyapiApiIsaliveAsync(
	new GetThirdpartyapiApiIsaliveParameters());

var response = await client.GetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierAsync(
	new GetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierParameters(
		Scope: "CVR",
		Identifier: "12345678"));

foreach (var meteringPoint in response.Result ?? [])
{
	Console.WriteLine(meteringPoint.MeteringPointId);
}
```

Operations with a request body take it as the record's `Request` property — the shape mirrors the OpenAPI schema exactly:

```csharp
var details = await client.PostThirdpartyapiApiMeteringpointGetdetailsAsync(
	new PostThirdpartyapiApiMeteringpointGetdetailsParameters(
		Request: new MeteringPointsRequest(
			new MeteringPoints(meteringPointIds))));
```

### 🧾 The Generated Registration and Its Serializer Options

When the project references `Microsoft.Extensions.Http`, every typed client also gets an `I{Client}` interface and an `Add{Client}` extension that registers the interface with `IHttpClientFactory`:

```csharp
builder.Services.AddThirdPartyApiClient(client => client.BaseAddress = new Uri("https://api.eloverblik.dk"));

var client = host.Services.GetRequiredService<IThirdPartyApiClient>();
```

A client registered this way takes its `JsonSerializerOptions` from DI: the generated `ApiClientJsonOptions` (in `{Project}.Generated`), which starts from the client's defaults - camelCase, case-insensitive reads, enums as their wire values. It works like ASP.NET Core's `JsonOptions` on the server. Adjust them with the extension's second callback, or with the options pattern from anywhere, before or after the registration:

```csharp
// A server that writes snake_case
builder.Services.AddThirdPartyApiClient(
	client => client.BaseAddress = new Uri("https://api.eloverblik.dk"),
	json => json.PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower);

// Or from anywhere else (one ApiClientJsonOptions per generated project, shared by its clients)
builder.Services.Configure<ApiClientJsonOptions>(o => o.SerializerOptions.Converters.Add(new MyDateConverter()));
```

A client constructed by hand uses its defaults, or the `JsonSerializerOptions` passed to its second constructor. So
does a registration of your own (`services.AddHttpClient<ContosoClient>()`, or a factory that calls
`new ContosoClient(httpClient)`): `ApiClientJsonOptions` and its `Configure` calls reach the client only through the
generated `Add{Client}`, and nothing warns when they are bypassed. `Add{Client}` registers the interface and the
class, both on the same named `HttpClient` and with the same options, so code that asks for `ContosoClient` gets
the registered client too - there is no need for a registration of your own. A test that builds the client by hand
passes the options it wants: `new ContosoClient(httpClient, provider.GetRequiredService<IOptions<ApiClientJsonOptions>>().Value.SerializerOptions)`.

#### ✂️ Trimming and Native AOT

Both C# clients run as Native AOT binaries: the test suite publishes an app with each (`PublishAot`) where a native toolchain is installed, the ILCompiler reports no trim or AOT warning, and the binary lists, sends and creates as the JIT-compiled app does.

A typed client reads and writes every body through the `JsonTypeInfo` its options resolve - never through the reflection-based `JsonSerializer` overloads - so a project with `<IsAotCompatible>true</IsAotCompatible>` builds it without trim or AOT warnings. Options without a resolver get the reflection one on first use, exactly as `System.Text.Json` gives them, but only where reflection-based serialization is enabled. A trimmed or Native AOT app has it off (`JsonSerializerIsReflectionEnabledByDefault`), so the metadata comes from the app's `JsonSerializerContext`:

```csharp
[JsonSerializable(typeof(List<Pet>))]
[JsonSerializable(typeof(Pet))]
[JsonSerializable(typeof(NewPet))]
internal sealed partial class AppJsonContext : JsonSerializerContext;

builder.Services.AddContosoClient(
    client => client.BaseAddress = new Uri("https://contoso.example"),
    json => json.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
```

- **The context goes in a project that references the client's project.** The `System.Text.Json` source generator only sees types that are compiled already, not another generator's output in the same project.
- **List the types the client reads and writes:** the response models, the request bodies and the stream items. A type that's missing fails at the call with a `NotSupportedException` that names it, rather than falling back to reflection.
- **The options become read-only on first use,** as `System.Text.Json` makes any options it has used. Configure them before the first call.
- **The OAuth token provider reads its token response without the serializer.** It needs no metadata.

An EndpointPerOperation client serializes through Atc.Rest.Client's `IContractSerializer`, which resolves its metadata the same way. Pass the context to the endpoints registration (see [Wiring Up EndpointPerOperation](#-wiring-up-endpointperoperation)):

```csharp
builder.Services.AddContosoEndpoints(json => json.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
```

List the error models too (`ProblemDetails`, `ValidationProblemDetails` and your own error schemas): Atc.Rest.Client reads an error body through the same serializer. Without the context, a call fails with Atc.Rest.Client's `RestClientDeserializationException`, whose inner `NotSupportedException` names the missing type. When Atc.Rest.Client could not read an error body as its error model (another shape, a number where the model has a string), the result's typed accessor (for example `NotFoundContent`) retries it leniently. That retry is reflection-based, so it runs only where reflection-based serialization is enabled; with it off, the accessor throws an `InvalidOperationException` that names the model, and the raw body stays in `Content`.

The generated clients are library code: every `await` in them uses `ConfigureAwait(false)`, so a WPF or WinForms caller that blocks on a call (`.Result`, `.Wait()`) on its UI thread does not deadlock. The clients also dispose every response they read.

### 📱 Client Granularity and Naming

By default (`clientGranularity: "PerArea"`) one client is generated per top-level path area. To generate a **single** client for the whole specification, set `clientGranularity` to `Single` and optionally name it explicitly:

```json
{
  "generate": true,
  "generationMode": "TypedClient",
  "clientGranularity": "Single",
  "clientName": "ElOverblikThirdPartyApiClient"
}
```

`clientName` is used **verbatim** — `clientSuffix` is not appended, so no `ClientClient` is produced. When omitted, the name is derived from the namespace as before.

`Single` also flattens the namespace layout:

| Type              | `PerArea` (default)              | `Single`                  |
|-------------------|----------------------------------|---------------------------|
| Client            | `{root}.Generated.{Area}.Client` | `{root}.Generated`        |
| Parameter records | `{root}.Generated.{Area}.Client` | `{root}.Generated`        |
| Models            | `{root}.Generated.{Area}.Models` | `{root}.Generated.Models` |

Under `PerArea`, a model's namespace follows its uses: one used by a single area is in that area's `Models`, one used by
several areas or a SignalR hub in `{root}.Generated.Models` - so adding or removing a use can move it (see
[Marker Files](Marker-Files)).

So a consumer of a `Single` client needs just two usings:

```csharp
global using Eloverblik.Api.ThirdPartyApi.Generated;
global using Eloverblik.Api.ThirdPartyApi.Generated.Models;
```

and resolves the client by its explicit name:

```csharp
builder.Services.AddHttpClient<ElOverblikThirdPartyApiClient>(client =>
{
	client.BaseAddress = new Uri("https://api.eloverblik.dk");
});

var client = host.Services.GetRequiredService<ElOverblikThirdPartyApiClient>();
```

> ⚠️ **Note**: Flattening removes the per-area namespaces that keep otherwise-identical type names apart. If two schemas would collide, generation stops with [`ATC_API_CLT001`](Analyzer-Rules#-client-rules-clt). Setting `clientName` while on `PerArea` reports [`ATC_API_CLT002`](Analyzer-Rules#-client-rules-clt), since the name cannot be applied.

### ⚠️ Error Handling

A non-success status code throws the generated `ApiException` (in the client's root namespace, `{Project}.Generated`).
It is an `HttpRequestException`, so a `catch (HttpRequestException)` still catches it, and it carries the response:

| Member | What it is |
|---|---|
| `StatusCode` | the response's status (inherited from `HttpRequestException`) |
| `Content` | the response body as text, in the charset its `Content-Type` names (UTF-8 without one): at most its first 4 KB, ending in `…` when cut - a proxy's error page does not end up whole in a log |
| `Headers` | the response's headers, `Content-Type` included; names compare without regard to case |
| `RetryAfter` | the wait a `Retry-After` header asks for (a 429, a 503): its seconds, or the time left until its date; `null` without one |
| `Message` | `HTTP {status} ({reason}): {body}`, as before |

```csharp
try
{
	var result = await client.GetThirdpartyapiApiIsaliveAsync(new());
}
catch (ApiException ex) when (ex.StatusCode == HttpStatusCode.TooManyRequests)
{
	// An error response: its status, body and headers
	await Task.Delay(ex.RetryAfter ?? TimeSpan.FromSeconds(1));
}
catch (ApiException ex)
{
	Console.WriteLine($"{(int?)ex.StatusCode}: {ex.Content} (trace {string.Join(",", ex.Headers.GetValueOrDefault("X-Trace-Id") ?? [])})");
}
catch (HttpRequestException ex)
{
	// No response at all: the connection failed (the table further down lists these)
	Console.WriteLine($"Request failed: {ex.Message}");
}
```

The exception has a public constructor, so a test of your own can throw one from a mocked client. A specification with
a schema of its own named `ApiException` keeps that model; the exception is then named `ApiResponseException`.
The typed error models (a declared `ProblemDetails`, your own error schema) are read by the `Result` style and by the
EndpointPerOperation client, not by the exception.

### 🎁 Returning Results Instead of Throwing (`typedClientResultStyle`)

Exception-based error handling is awkward to unit test: asserting on a 404 means catching an exception and parsing its message. Set `typedClientResultStyle` to `Result` in the marker file to have every operation return an `EndpointResponse` envelope instead:

```json
{
  "generationMode": "TypedClient",
  "clientGranularity": "Single",
  "clientName": "DeviceApiClient",
  "typedClientResultStyle": "Result"
}
```

| Style | Operation returns | Non-success status |
|-------|-------------------|--------------------|
| `Throw` *(default)* | `Task<T>` / `Task` | throws `ApiException` (an `HttpRequestException`) with the status, body and headers |
| `Result` | `Task<EndpointResponse<T>>` / `Task<EndpointResponse>` | reported via `IsSuccess` / `StatusCode` |

The status becomes an ordinary value you can branch on and assert against:

```csharp
var response = await client.GetDeviceByIdAsync(new("device-1"));

if (response.StatusCode == HttpStatusCode.NotFound)
{
    return null;
}

var device = response.SuccessContent;
```

The envelope also exposes `Content` (the raw body, populated for error responses too) and `Headers`, so a failing call can be inspected without any exception plumbing. A header the operation's responses declare is a typed property of the EndpointPerOperation result as well - `result.ETagHeader`, `result.XRateLimitHeader` (an `int?`) - `null` when the header is absent or is not a value of its type. The typed client reads the same properties through `new {Operation}ResponseHeaders(response.Headers)` (or `exception.Headers` in the Throw style); see [Response headers](Working-with-OpenAPI#-response-headers).

Response shapes map as follows:

| Response | Return type |
|----------|-------------|
| JSON body | `EndpointResponse<T>` |
| No content (`204`) | `EndpointResponse` |
| A file (`application/octet-stream`, `application/pdf`, `image/png`, …) | `EndpointResponse<DownloadedFile>` |
| A model **or** a file (a `200` declaring both) | `EndpointResponse<ContentOrFile<T>>` |
| XML model (`application/xml` with a component schema) | `EndpointResponse<T>` - read by the generated `{Model}Xml` |
| Text (`text/plain`) | `EndpointResponse<string>` |
| `Location` header only | `EndpointResponse<Uri>` |
| Streaming | `StreamingEndpointResponse<T>` |

> ⚠️ `SuccessContent` is only populated for success responses - reading it after a failure throws `InvalidCastException`. Check `IsSuccess` (or the status code) first.

Using `Result` requires a reference to the `Atc.Rest.Client` package, which supplies the envelope types. `Throw` remains the default, so existing clients are unchanged. A Throw-style client without file uploads needs no `Atc.Rest.Client` at all (`ATC_API_DEP014` says when it does).

An empty success body in the `Throw` style: where the operation declares only a model for its success, it is a `JsonException` ("The 200 answer has no body, but the operation declares a Thing for it.") - never a `null` through the non-nullable `Task<Thing>`. Where it also declares a success without content (a 204 beside the 200), the method returns `Task<Thing?>` and an empty answer is `null`.

### 🔌 Network Failures, Timeouts and Cancellation

Both styles describe *responses*. When no response arrives, every generated C# client throws by default: EndpointPerOperation, and TypedClient in both the `Throw` and the `Result` style. An EndpointPerOperation client can answer it with a result instead (`"transportFailure": "result"`, [below](#server-unreachable-as-a-result-transportfailure)).

| What happened | Exception |
|---|---|
| The connection breaks (reset, a body cut off mid-way) | `HttpRequestException` (also `HttpIOException`, a subclass) |
| No server listens on the port (connection refused) | `HttpRequestException` whose `HttpRequestError` is `ConnectionError` |
| The host name does not resolve | `HttpRequestException` whose `HttpRequestError` is `NameResolutionError` |
| `HttpClient.Timeout` elapsed (100 s by default) | `TaskCanceledException` whose `InnerException` is a `TimeoutException`; its `CancellationToken` is not yours |
| The operation's `x-retry-timeout-seconds` / policy timeout elapsed (`AddApiResilience`) | Polly's `TimeoutRejectedException`, after the attempts the policy allows - or at once when the policy's `x-retry-total-timeout-seconds` runs out |
| You cancelled the `CancellationToken` you passed | `OperationCanceledException` (`TaskCanceledException`) with `ex.CancellationToken == yourToken`; the server sees the cancellation |

```csharp
try
{
    var device = await client.GetDeviceByIdAsync(new("device-1"), cancellationToken);
}
catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
{
    // you cancelled
}
catch (TaskCanceledException ex) when (ex.InnerException is TimeoutException)
{
    // HttpClient.Timeout
}
catch (Polly.Timeout.TimeoutRejectedException)
{
    // the operation's x-retry timeout
}
catch (HttpRequestException ex) when (ex.StatusCode is null)
{
    // no response: the connection failed
}
```

#### "Server unreachable" as a result (`transportFailure`)

An app for people - a Blazor page, a WPF view - does not want a try/catch around every call for a server that is
away. In an EndpointPerOperation client marker:

```json
{
  "generationMode": "EndpointPerOperation",
  "transportFailure": "result"
}
```

A request that got no answer - the connection failed, a timeout the caller did not ask for (`HttpClient.Timeout`, the
policy's `TimeoutRejectedException`), a resilience pipeline that rejected it (an open circuit) - is then the operation's
result instead of an exception:

```csharp
var result = await listCamerasEndpoint.ExecuteAsync(cancellationToken: cancellationToken);
if (result.IsTransportFailure)
{
    banner.Show("The server cannot be reached");   // result.TransportException has the details
    return;
}
```

- The result is a 503 whose problem has no text of its own: `result.Problem?.ToDisplayText()` is null, so an app
  words it in its own language, as for any status without a detail. `IsTransportFailure` tells it from a 503 the
  server answered.
- Your own cancellation still throws `OperationCanceledException` - it is not a failure of the server.
- A streamed download (`x-return-stream`) keeps throwing; a stream whose connection breaks after the headers throws
  while it is read (for an event stream, `ReadResumingAsync` reconnects).
- `{Operation}EndpointResult.TransportFailure(exception)` builds one in a test. The TypedClient has no result to
  carry it (its methods return the model) and always throws.

A handler that throws a `ValidationException` (FluentValidation or DataAnnotations) answers 400. The clients expose it like any other 400: `IsBadRequest` / `BadRequestContent`, `StatusCode` 400 in the Result style, an `ApiException` with status 400 in the Throw style. The body is the same validation problem the ValidationFilter writes: its failures are in `errors`, keyed through the app's JSON naming policy (`Lines[2].Sku` is `lines[2].sku`), so `BadRequestContent.Errors` names the fields. A DataAnnotations exception without a member name is under the `""` key; a FluentValidation exception built from a message only keeps it in `detail`. A `[JsonPropertyName]` that differs from the naming policy is not followed here, because the middleware does not know the validated type: throw with the wire name in `PropertyName` for such a field.

### 🌊 Consuming Streaming Responses (`IAsyncEnumerable<T>`)

An operation marked with `x-return-async-enumerable: true`, or answering JSON Lines, a JSON Text Sequence or Server-Sent Events (see [Working with OpenAPI](Working-with-OpenAPI#-return-200---iasyncenumerable-streaming)), generates a client method that returns `IAsyncEnumerable<T>` instead of `Task<T>` - on every verb. Consume it with `await foreach` - items are yielded as they arrive on the wire instead of waiting for the full response body:

```csharp
await foreach (var account in client.ListAsyncEnumerableAccountsAsync(cancellationToken))
{
    Console.WriteLine(account.Name);
}
```

Pass a `CancellationToken` to stop enumerating early (for example, a Blazor component's `OnDisposed` token) - the generated method forwards it to the underlying HTTP read so the connection is torn down instead of continuing to buffer.

**TypedClient.** A stream in one of the wire framings (Server-Sent Events, JSON Lines, JSON Text Sequence, `multipart/mixed`) is read with a limit: a line, an event, a record or a multipart part longer than `StreamReaders.MaxRecordLength` bytes (in the client's `…Generated.Streaming` namespace; 16 MB) ends the enumeration with an `InvalidDataException`, so a server that never ends a line cannot grow the client's memory without bound. Set the property once at startup to change it:

```csharp
StreamReaders.MaxRecordLength = 64 * 1024 * 1024;
```

**EndpointPerOperation.** A streamed operation has a result class like every other operation. It derives from Atc.Rest.Client's `StreamingEndpointResponse<T>`: the items are its `Content`, and an error is typed - `Is{Status}`, `{Status}Content` (the declared model, the `default` model, a `ProblemDetails`), and a property per [declared response header](Working-with-OpenAPI#-response-headers). Dispose the result; it owns the connection.

```csharp
using var result = await listPriceEventsEndpoint.ExecuteAsync(new ListPriceEventsParameters(count, closed), cancellationToken: cancellationToken);

if (result.IsServiceUnavailable)
{
    logger.LogWarning("{Title} - retry after {Seconds} s", result.ServiceUnavailableContent.Title, result.RetryAfterHeader);
    return;
}

await foreach (var tick in result.Content!.WithCancellation(cancellationToken))
{
    Show(tick);
}
```

Atc.Rest.Client reads the stream in the framing the operation declares - the generated client has no readers of its own. The TypedClient's generated readers and the TypeScript clients follow the same rules:

| Response media type | Framing | What is an item |
|---|---|---|
| `application/json` with `x-return-async-enumerable` | JSON array | an element; an empty body is no items |
| `application/jsonl`, `application/x-ndjson` | JSON Lines | a line; blank lines are skipped |
| `application/json-seq` | JSON Text Sequence (RFC 7464) | a record |
| `text/event-stream` | Server-Sent Events | the `data` of an unnamed event (or one named `message`) and of the events the operation names with `x-sse-item-events`; comments, events without data and other named events (a heartbeat) are read past |
| `multipart/mixed` | multipart | a part |

One record (a line, an event, a part, an array element) is limited to 16 MiB and an error body to 1 MiB; a longer record ends the enumeration with an `InvalidDataException`, a longer error body is cut. Both are options of the library, one per service collection:

```csharp
services.Configure<AtcRestClientOptions>(options =>
{
    options.MaxStreamRecordLength = 64 * 1024 * 1024;   // int.MaxValue: no limit
    options.MaxErrorContentLength = 4 * 1024 * 1024;
});
```

**A long-lived stream on the client's one `HttpClient`.** Every endpoint of an EndpointPerOperation client is sent through one named `HttpClient`, and a stream that stays open for hours is fine on it. A streamed operation is sent with `HttpCompletionOption.ResponseHeadersRead`, so everything that times a request stops counting when the response headers have arrived:

| What | Ends at | So for a stream |
|---|---|---|
| `HttpClient.Timeout` | the response headers | limits how long the server may take to *start* the stream, not the stream |
| the attempt and total timeouts of `AddStandardResilienceHandler()` (Microsoft.Extensions.Http.Resilience) | the response headers - the handler returns the response and its timeouts with it | same; and nothing is retried once the stream has started |
| the generated `AddApiResilience` (`x-retry-*`) | the response headers for a stream (it reads a body inside the attempt only for the responses it buffers, never a stream) | same |
| the `CancellationToken` you pass | when you cancel it | the way to stop a stream - with breaking out of the `await foreach` and disposing the result |

What ends an idle stream is outside the client: a proxy's or a load balancer's idle timeout. That is the server's to prevent with a heartbeat (see [What the server writes](Working-with-OpenAPI#-return-200---iasyncenumerable-streaming)); a client that wants to notice a dead connection itself cancels its token when no item or event (`StreamReadOptions.OnEvent`) has arrived for too long. When the stream should have a client of its own all the same - another base address, no resilience handler - register a second named client and pass its name: `ExecuteAsync(parameters, httpClientName: "prices-stream", cancellationToken)`.

**Options for one call.** The last parameter of a streamed `ExecuteAsync` is `StreamReadOptions? streamReadOptions = null`: a limit on one record for this operation, and for an event stream `OnEvent`, called before each item with the last event id, the event's name and the `retry:` time the server last asked for.

**What the stream said.** The result of a Server-Sent Events operation has `LastEventId` (the `id:` of the last event
read so far - it follows the enumeration, and a heartbeat with an id advances it too), `EventName` (the last event's
`event:`, null for the unnamed one) and `Retry` (the `retry:` time the server last asked for).

**Resuming an event stream: `ReadResumingAsync`.** An operation that declares a `Last-Event-ID` header parameter gets
an extension method that reads its items across reconnects. Each call sends the id of the last event read, so the
server goes on after it:

```csharp
var policy = new ServerSentEventReconnectPolicy
{
    // The waits before each reconnect after a failure, the last one repeated (default: 1, 2, 5, 10, 30 s)
    Delays = [TimeSpan.FromSeconds(1), TimeSpan.FromSeconds(5), TimeSpan.FromSeconds(30)],
    // Each connection's result: its response headers, or cast it to the operation's result type
    OnConnected = result =>
    {
        status.Set("Live");
        if (result.Headers.ContainsKey("X-Contoso-Reset"))
        {
            ReloadAll();   // the server lost what it had, so the ids before this connection mean nothing now
        }
    },
    OnDisconnected = (error, statusCode) => status.Set("Reconnecting…"),
};

await foreach (var tick in listPriceEventsEndpoint.ReadResumingAsync(new ListPriceEventsParameters(), policy, cancellationToken: cancellationToken))
{
    Show(tick);
}
```

- After the stream ends, the server's `retry:` is waited (or the first wait); after a failure - a broken connection,
  a 5xx, a 408 or a 429 - the policy's waits, never shorter than the server's `retry:`.
- A **204** ends the reading (the server says there is nothing more), as does any other **4xx** (a 401 or a 404 is not
  going to change by calling again) and a success that is not the stream - a page where a followed redirect landed
  ([Redirects](#️-redirects-an-answer-that-is-not-the-operations)). `MaxConsecutiveFailures` ends it after that many
  failures in a row, with the last one's exception.
- Cancel the token, or `break` out of the `await foreach`, to stop - a stream the server ends normally is opened
  again, as a feed that lasts is.
- An event whose data cannot be read (not JSON, or longer than the read options allow) ends its connection, not the
  reading: `OnDisconnected` gets the exception and the next call sends the last id read. When the bad event carries
  its own `id:` and is not JSON, that is its id, so it is skipped; an event without an id, or one too long to be read
  to its end, is sent again by the server. Set `MaxConsecutiveFailures` when a server might keep sending one.
- Every `OnConnected` is followed by one `OnDisconnected` - also when you stop reading, with both arguments null. A
  204, a 4xx or a page that ends the reading, and an error answer (5xx, 408, 429), call `OnDisconnected` with the
  status.
- The waits run on the policy's `TimeProvider`: a test passes a fake one (for example `FakeTimeProvider` from
  Microsoft.Extensions.TimeProvider.Testing) and asserts the waits without waiting them.
- The parameters' own `LastEventId` is where the first call starts.

The Showcase's Live Streams page reads its prices this way (its API drops the stream after five events on request).

The TypedClient's Result style returns a `StreamingEndpointResponse<T>` for an event stream with the same `LastEventId` (it reads the stream with Atc.Rest.Client's `ServerSentEventReader`): resume it with a loop of your own that calls again with that id. Its Throw style returns the items only: when a resume matters there, make the id a property of the item (as the Showcase's `PriceTick.sequence` is) and send the last one read.

In a test, build a result without a server: `ListPriceEventsEndpointResult.Ok(items)`, `ListPriceEventsEndpointResult.ServiceUnavailable(problem)`. The example is the Showcase sample's `listPriceEvents` operation (its Live Streams page reads the same prices in all five formats).

### 📄 Consuming Paginated Responses (`PaginatedResult<T>`)

An operation whose response schema composes a pagination wrapper via `allOf` (see [Working with OpenAPI](Working-with-OpenAPI#-return-200---paginated-list)) generates a client method that returns `Task<PaginatedResult<T>>`. Page through the results by feeding `Continuation` (or `PageIndex`) back into the next request:

```csharp
var page = await client.ListPaginatedAccountsAsync(new ListPaginatedAccountsParameters(
    PageSize: 50,
    PageIndex: 0));

var accounts = new List<Account>(page.Results);

while (page.Continuation is not null)
{
    page = await client.ListPaginatedAccountsAsync(new ListPaginatedAccountsParameters(
        PageSize: 50,
        PageIndex: page.PageIndex + 1,
        Continuation: page.Continuation));

    accounts.AddRange(page.Results);
}
```

`PaginatedResult<T>` is generated once per pagination wrapper name (`PaginatedResult`, `PaginationResult` or `PagedResult`) and reused across every operation that composes it, so `TotalCount`, `Count`, `PageSize` and `PageIndex` are always available for building a pager UI regardless of which endpoint produced the page.

> 💡 The Showcase sample's `/accounts/paginated` and `/accounts/async-enumerable` endpoints demonstrate both patterns side by side - see [Showcase Demo](Showcase-Demo).

### 🧩 Enums in the Client

A string enum in the client is an **extensible enum** - a `readonly record struct` with the specification's values as
members - so a value the server adds after the client was built is kept instead of failing the response:

```csharp
var device = await client.GetDeviceAsync(id, cancellationToken);

if (device.Status == DeviceStatus.Online) { … }          // compare as before

var label = device.Status.Value switch                   // switch on the value, with the Names constants
{
    DeviceStatus.Names.Online => "Online",
    DeviceStatus.Names.Offline => "Offline",
    _ => $"Unknown ({device.Status})",                   // IsKnown == false
};
```

`DeviceStatus.KnownValues` lists the values for a drop-down. Why, everything it offers, migrating from C# enums and
turning it off (`"extensibleEnums": false`): [[Working with Extensible Enums]]. How the client's enums compare with
the server's and the TypeScript client's: [[Working with Enums]].

---

## 🔧 Wiring Up EndpointPerOperation

The generator emits a DI extension named after your namespace — `Add{Namespace}Endpoints()` — which registers every `I{Operation}Endpoint` → `{Operation}Endpoint` pair along with the `Atc.Rest.Client` core services:

```csharp
var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddEloverblikApiThirdPartyApiEndpoints();

builder.Services.AddHttpClient(Constants.HttpClientName, client =>
{
	client.BaseAddress = new Uri("https://api.eloverblik.dk");
	client.Timeout = TimeSpan.FromSeconds(100);
});

using var host = builder.Build();
```

`Add{Namespace}Endpoints` takes an optional callback that adjusts the serializer options, which start from Atc.Rest.Client's defaults with the generated enum converter in front:

```csharp
builder.Services.AddEloverblikApiThirdPartyApiEndpoints(json => json.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
```

Atc.Rest.Client registers one `IContractSerializer` for the whole app, and its options are composed: every registration adds its configure step with Atc.Rest.Client's `ConfigureAtcRestClientJsonOptions`, and the steps run once, in registration order, when the serializer is first resolved. So each client library in an app can pass its own callback (each its own `JsonSerializerContext`), and none overrides another's. `Add{Namespace}Endpoints` adds the callback once, however many path areas the client has. A serializer instance you register yourself with `AddAtcRestClientCore(mySerializer)` before them, or a `JsonSerializerOptions` instance in the service collection, takes precedence: the configure steps, including the generated enum converter, are then not applied.

The endpoints resolve their `HttpClient` **by name**, so registering the client under `Constants.HttpClientName` is what connects the two halves. Using the generated constant rather than a string literal means a later change to `httpClientName` cannot silently break the wiring.

Inject only the operations a class actually uses:

```csharp
public sealed class MeteringPointService(
	IGetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierEndpoint endpoint)
{
	public async Task<IReadOnlyList<string>> GetIdsAsync(string scope, string identifier)
	{
		var result = await endpoint.ExecuteAsync(
			new GetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierParameters(
				Scope: scope,
				Identifier: identifier));

		return result.IsOk
			? result.OkContent.Result?.Select(x => x.MeteringPointId!).ToList() ?? []
			: [];
	}
}
```

### ⚠️ Error Handling

Endpoints do **not** throw on HTTP status codes. Each result exposes an `Is{Status}` flag and a matching `{Status}Content` property holding the typed payload for that branch:

```csharp
var result = await endpoint.ExecuteAsync(parameters);

if (result.IsOk)
{
	Process(result.OkContent.Result);
}
else if (result.IsUnauthorized)
{
	await RefreshCredentialsAsync();
}
else
{
	logger.LogWarning("Unexpected status {StatusCode}", result.StatusCode);
}
```

Always check the flag before reading content — the `{Status}Content` properties are only populated for the branch that actually occurred.

An error accessor never throws for a body of an unexpected shape:

| The status is registered as | A body of another shape gives |
|---|---|
| `ProblemDetails` / `ValidationProblemDetails` | a ProblemDetails with the text as `Detail` (an empty body: just status and title) |
| `string` (a declared string or text, `PlainText`, `PlainTextOnly`) | the `detail`, else the `title`, of an `application/problem+json` body; otherwise the text |
| a model (declared, or `Custom`) | the properties the body shares with the model; the rest `null` |

`result.Content` always holds the raw body. See [[Working with Error Responses]] for the full rules per status.

#### A problem's text for people: `ToDisplayText()`

`result.Problem?.ToDisplayText()` gives the text to show a user for any refusal:

1. the field messages of a validation problem, one per line (`Name is required.`);
2. else the problem's `detail` (`The camera is in use.`);
3. else its `title` - unless that only names the status (`Service Unavailable`, as a problem made from the status
   alone has);
4. else `null`: the problem says nothing beyond its status, so word that yourself, in your own language.

```csharp
var message = result.Problem?.ToDisplayText() ?? Texts.ForStatus(result.StatusCode);
```

The TypeScript client's `ApiError.message` follows the same order (`detail`, `title`, then the status text).

---

## 🏷️ Operation Names (`ApiOperations`)

Both modes generate `{Project}.Generated.ApiOperations`: one constant per operation, holding the name its server
gives the endpoint (`ApiOperations.ListPets == "ListPets"`). Use it where client code singles out operations - a
`DelegatingHandler`, a log scope, a metric tag - instead of repeating the names as strings. It is the same class the
server generates ([Operation names](Working-with-Endpoint-Definitions#️-operation-names-apioperations)), without the
webhooks.

## 📤 Values on the Wire

Both modes write a parameter the same way:

- A boolean in a path, a query string or a header is `true`/`false`, never `bool.ToString()`'s `True`/`False`.
- Dates, date-times, decimals and integers are culture-independent (`yyyy-MM-dd`, RFC 3339, `.` as the decimal point).
- A raw file request body (the body is the file itself: octet-stream, PDF, PNG, ...) is sent with the operation's media type
  when the operation declares exactly one concrete type, and with the file's own type when it declares several or a
  range such as `image/*`.

---

## 🔐 Adding Authentication

Both modes generate the credentials per operation from the specification's `security`. Add them to the client's
`IHttpClientBuilder` with `AddApiCredentials`:

```csharp
builder.Services
    .AddHttpClient(Constants.HttpClientName, ConfigureClient)   // TypedClient: AddHttpClient<OrdersClient>(...)
    .AddApiCredentials((services, credentials) =>
    {
        var tokens = services.GetRequiredService<TokenStore>();
        credentials.AccessToken = cancellationToken => tokens.GetAccessTokenAsync(cancellationToken);
        credentials.ApiKeys["deviceKey"] = _ => new ValueTask<string?>(configuration["Devices:ApiKey"]);

        // Optional: a read answered with 401 renews the token (given the one that was refused) and is sent once more
        credentials.RenewAccessToken = (refusedToken, cancellationToken) => tokens.RenewAsync(refusedToken, cancellationToken);
    });
```

The generated `ApiCredentialsHandler` sends, per request, what the operation's `security` asks for:

| The operation's security | What is sent |
|---|---|
| a bearer, OAuth2 or OpenID Connect scheme | `Authorization: Bearer {AccessToken}` |
| an `apiKey` scheme | `ApiKeys["{scheme name}"]` in the header, query parameter or cookie the scheme declares |
| several schemes (`security: [a, b]`) | each one there is a value for |
| `security: []`, or no requirement in a specification that declares security | nothing - sign-in and setup calls carry no token |
| the specification declares no security at all | the access token, when there is one |

- Each value is read per request, so a renewed token is used by the next call; `IHttpClientFactory`'s pooled handlers
  never hold a stale one.
- `RenewAccessToken` runs after a 401 to a read (GET, HEAD, OPTIONS) that was sent with a token, and gets that
  token; when it returns `true` the read is sent once more. A write is answered with its 401 - its body is not sent
  twice.
- A renewal is not repeated: when `AccessToken` already gives another token than the refused one (an earlier 401
  renewed it), the read is sent again with it, without calling `RenewAccessToken`. Two 401s that arrive while
  neither renewal has finished both call it: compare the refused token with your current one there (or renew once
  behind a lock) so the second call does not renew again.
- An `http basic` scheme has no credential here: set its `Authorization` header with a handler of your own (below).
- The handler is trim- and Native AOT-safe.

### Every request names its operation

Each generated request carries its operation and the credentials it accepts in `HttpRequestMessage.Options`. A
`DelegatingHandler` of your own can act per operation without guessing from the URL:

```csharp
internal sealed class AuditHandler : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        var operation = ApiRequest.OperationOf(request);      // "ListOrders" - ApiOperations.ListOrders
        var security = ApiRequest.SecurityOf(request);        // null when the specification declares no security
        if (security is { IsAnonymous: true })
        {
            // sign-in, setup: no credentials
        }

        return base.SendAsync(request, cancellationToken);
    }
}
```

`ApiOperationSecurities.{Operation}` lists the schemes of one operation (`ApiOperationSecurities.CreateSession.IsAnonymous`).

### A handler of your own

Do **not** set the token on `DefaultRequestHeaders` at registration time. `IHttpClientFactory` pools and reuses
handlers, so a token written once at startup cannot be rotated afterwards. Where `AddApiCredentials` does not fit (an
`http basic` scheme, a signature over the request), write a `DelegatingHandler` that reads the current value per
request:

```csharp
internal sealed class BasicAuthHandler(BasicCredentials credentials)
    : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        request.Headers.Authorization = new AuthenticationHeaderValue("Basic", credentials.Encoded);
        return base.SendAsync(request, cancellationToken);
    }
}

builder.Services
    .AddHttpClient(Constants.HttpClientName, ConfigureClient)
    .AddHttpMessageHandler<BasicAuthHandler>();
```

An OAuth2 client-credentials flow has its own generated token provider and handler (`AddOAuthAuthentication`).

---

## ↪️ Redirects: An Answer That Is Not the Operation's

`HttpClient` follows a redirect (301, 302, 303, 307, 308) by itself, in its primary handler - below every
`DelegatingHandler`, the generated credentials handler included - and it changes the request it sends on:

- the `Authorization` header is dropped, also for a redirect to the same host;
- after a 301 or 302 a POST goes on as a GET, after a 303 every method but GET and HEAD does - without its body.

A client given the `http://` address of an API that redirects to `https://`, with a sign-in in front of it:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Generated client
    participant Handler as Your DelegatingHandler<br/>(adds the token)
    participant Primary as HttpClient<br/>primary handler
    participant Api as api.contoso.example
    participant SignIn as login.contoso.example

    Client->>Handler: POST http://api.contoso.example/devices
    Handler->>Primary: the request, with Authorization: Bearer ...
    Primary->>Api: POST http://api.contoso.example/devices with the token
    Api-->>Primary: 307 to https://api.contoso.example/devices
    Note over Primary: follows it below every handler,<br/>and drops the Authorization header
    Primary->>Api: POST https://api.contoso.example/devices WITHOUT the token
    Api-->>Primary: 302 to https://login.contoso.example/sign-in
    Note over Primary: after a 302 the POST goes on as a GET,<br/>without its body
    Primary->>SignIn: GET /sign-in
    SignIn-->>Primary: 200 OK, text/html
    Primary-->>Handler: 200 text/html
    Handler-->>Client: 200 text/html
    Note over Client: a success status, but not the operation's answer:<br/>a failure with its status and a reason
```

An API reached over `http://` that redirects to `https://`, or one behind a sign-in, so answers a request the
operation never sent. Both modes check a success before they read it. It is **not** the operation's answer when it is:

| The answer | Why |
|---|---|
| to a request sent on as a GET for an operation of another method (a POST that arrived as a GET) | the server did not perform the operation |
| a page (`text/html`, `application/xhtml+xml`) - a sign-in's, a gateway's - with a status the operation does not answer with HTML (nor `text/*` or `*/*`); for a HEAD, whose answer has the headers of the GET's without its body, the HTML the HEAD declares or the GET of its path does | it is not what the operation answers with |

The generated client checks a success in this order before it reads it:

```mermaid
flowchart TD
    A["The response, after every followed redirect"] --> B{"A success status?"}
    B -- "no" --> R["Read as the operation's error"]
    B -- "yes" --> C{"Another method,<br/>sent on as a GET?"}
    C -- "yes" --> F1["Failure: the server did not<br/>perform the operation"]
    C -- "no" --> D{"text/html or<br/>application/xhtml+xml?"}
    D -- "no" --> OK["The operation's answer: read it"]
    D -- "yes" --> E{"No body?<br/>204, 205 or a length of 0<br/>(not for a HEAD)"}
    E -- "yes" --> OK
    E -- "no" --> G{"Does the operation answer<br/>this status with that page?"}
    G -- "yes" --> OK
    G -- "no" --> F2["Failure: the page is not<br/>the operation's answer"]
```

Such an answer is a failure with its status, and a reason:

| Client | What you get |
|---|---|
| EndpointPerOperation | `IsSuccess` is false, and so is the success's flag (`IsOk`, `IsCreated`, ...); `result.Problem.Detail` is the reason |
| TypedClient, `Result` style | `IsSuccess` is false; `Content` is the reason (a stream: `ErrorContent`) |
| TypedClient, `Throw` style | `ApiException` with the status; `Content` is the reason |

```text
The POST request was sent on as a GET request to https://api.contoso.example/sign-in when the client followed a redirect: the server did not perform the operation.
The 200 answer from https://login.contoso.example/sign-in is text/html, not the application/json the operation answers a 200 with.
```

The address in a reason is its scheme, host and path: the query, a fragment and user info are left out - the
signature of a presigned address is a credential, and a reason ends up in logs.

A redirect alone is no failure: a GET that follows a 301 to the API's new address, or a PUT that follows a 307 (which
keeps the method), is the operation's answer as before. An operation that declares a 3xx of its own is not checked
for its method, and a request a handler of yours sends as another method (a PUT sent as a POST with
`X-HTTP-Method-Override`) is the operation's: a followed redirect only ever changes the method to GET. Any other body
is read as the operation's answer, as before: JSON sent as `text/plain` is read as JSON, and a file download answered
with `image/png` for `application/octet-stream` is a success. An empty body, and a 204 or 205 (which carries none), is
never judged by its media type. The answer to a HEAD is judged by its `Content-Type` whatever its length says: it has
no body, and `HttpClient` makes its length 0 once the answer is buffered, also when the server sent none. A page is
judged by the media types of its own status: an operation that answers a 200 with a PDF and a 202 with a page reads
the page for the 202 only, and a page with a status the operation does not declare is no answer. Beside a model - an
operation that answers with JSON or with a file of any type (`*/*`) - a page is the file only when it is HTML, and
only for a 200: XHTML is read as the model there, and beside the model of another success (a 201) the file is not
read at all, so no page is the answer. `ReadResumingAsync` ends at such an answer, as at a 4xx: it is no stream to
reconnect to (`OnDisconnected` gets its status).

In EndpointPerOperation mode Atc.Rest.Client (2.8.1) makes these checks, from what the generated endpoint registers:
a download that declares HTML, `text/*` or `*/*` registers the page media types as a file
(`AddSuccessResponse(status, "text/html")`), so its HTML is the file; a HEAD registers the pages its GET (or the
HEAD itself) answers a status with, as its answer has their headers; a declared 3xx without a body is registered, so
a post/redirect/get answers where its redirect leads. A hand-written endpoint registers the same.

**The fix is the address.** Configure the client with the API's final `https://` address: the request is then never
redirected, and the bearer token never crosses the network in clear text - the first `http://` request carries it
before the server redirects.

The [HttpsRedirectDemo sample](https://github.com/atc-net/atc-rest-api-source-generator/tree/main/sample/HttpsRedirectDemo)
runs this: an EndpointPerOperation client given the `http://` address of an API that redirects to `https://`, which
answers the request that lost its token with a `401` or with a redirect to a sign-in page
(`DemoAuthentication:UnauthenticatedAction`), and an Aspire host that runs the client on `http://` and on `https://`.
Its README walks through the flow step by step, with the generated endpoint's code.

`{Operation}EndpointResult.Unanswered(statusCode, reason)` builds such a result in a test. The TypeScript clients make
the same page a `parseError` - see [[Working with TypeScript Client]].

---

## 🔄 Adding Resilience

Handlers compose, so resilience stacks on top of authentication:

```xml
<PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="10.8.0" />
```

```csharp
builder.Services
	.AddHttpClient<ThirdPartyApiClient>(ConfigureClient)
	.AddStandardResilienceHandler()
	.AddApiCredentials(c => c.AccessToken = tokens.GetAccessTokenAsync);   // inside the retries: each attempt reads the token
```

See [[Working with Resilience]] for spec-driven `x-retry-*` configuration.

---

## 📋 Mode Comparison

| Concern             | `TypedClient`                   | `EndpointPerOperation`                           |
|---------------------|---------------------------------|--------------------------------------------------|
| Generated types     | One client class                | Interface + class + result per operation         |
| DI registration     | `AddHttpClient<TClient>()`      | `Add{Namespace}Endpoints()` + named client       |
| Client resolution   | Typed client                    | Named client via `Constants.HttpClientName`      |
| Return value        | Payload directly                | Result wrapper with status branches              |
| Non-success status  | Throws `ApiException`           | `IsOk` / `IsUnauthorized` / … flags              |
| Extra packages      | None                            | `Atc.Rest.Client`                                |
| Mocking in tests    | Mock `HttpMessageHandler`       | Mock the single endpoint interface               |
| Best for            | Small surface, few dependencies | Explicit status handling, fine-grained injection |

➡️ See [[Working with C# Client Testing|Working-with-CSharp-Client-Testing]] for full unit-testing patterns for both modes.

---

## 🔗 Related Pages

- 🧪 [[Working with C# Client Testing|Working-with-CSharp-Client-Testing]] — unit-testing code that consumes a generated client
- 📁 [[Marker Files]] — `generationMode`, `httpClientName`, `clientSuffix`
- ⚙️ [[Working with Configuration]] — full configuration reference
- 🔄 [[Working with Resilience]] — retry and circuit breaker policies
- 🔒 [[Working with Security]] — OAuth token management
- 🟦 [[Working with TypeScript Client]] — the frontend equivalent
