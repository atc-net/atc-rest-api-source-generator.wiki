# 📜 Working with JSON Lines

JSON Lines (`application/jsonl`, also called NDJSON) is one JSON value per line. It is the simplest way to send a large
or open-ended list in either direction: each record is written, sent and read on its own, so a million records take the
memory of one, and the first one arrives before the last is written.

```jsonl
{"deviceId":"a-1","value":21.5}
{"deviceId":"a-2","value":19.0}
```

The generator supports it **both ways**, on the server and in every client:

- a **streamed response**: the handler returns an `IAsyncEnumerable<T>`; the clients read the records as they arrive;
- a **streamed request body** (an import, an upload of readings): the client sends an `IAsyncEnumerable<T>` (C#) or
  an `AsyncIterable<T> | Iterable<T>` (TypeScript); the handler reads the records with `await foreach`, each one
  validated as it arrives.

JSON Text Sequences (`application/json-seq`, RFC 7464 - a record separator before each record) work the same way.

> 💡 The Showcase sample imports prices this way: the **Live Streams** page of every app (Blazor, React Fetch, React
> Axios) sends 25 prices as JSON Lines from an async source to `POST /streams/prices/import`, and a second button sends
> one negative price to show the 400 that names it - see [[Showcase Demo]].

> 💡 For live feeds that must survive a dropped connection use Server-Sent Events (`Last-Event-ID`) - see
> [[Working with Server Push]]. JSON Lines has no event ids, so it suits one-off long results and bulk imports.

---

## 📑 Table of Contents

- [🏷️ Media types](#️-media-types)
- [📝 Declaring it](#-declaring-it)
- [⚙️ Server](#️-server)
- [🚨 What a broken body is answered with](#-what-a-broken-body-is-answered-with)
- [🔌 C# clients](#-c-clients)
- [🟦 TypeScript client](#-typescript-client)
- [🔔 Webhooks](#-webhooks)
- [🔄 Retries](#-retries)
- [📊 Analyzer rules](#-analyzer-rules)
- [⚖️ JSON Lines and the other stream formats](#️-json-lines-and-the-other-stream-formats)

---

## 🏷️ Media types

| Media type | Framing | Notes |
|---|---|---|
| `application/jsonl` | JSON Lines | the preferred name ([jsonlines.org](https://jsonlines.org/)); not IANA-registered |
| `application/x-ndjson` | JSON Lines | the same format under its NDJSON name |
| `application/x-jsonlines` | JSON Lines | an older alias |
| `application/json-seq` | JSON Text Sequence | RFC 7464: `0x1E`, the value, `\n` - a record may be pretty-printed |
| `application/<x>+json-seq` | JSON Text Sequence | RFC 8091 structured suffix, e.g. `application/geo+json-seq` |

The server **answers with the media type the specification declares** (`application/x-ndjson` stays `application/x-ndjson`)
and **accepts every JSON Lines name** for a request body that declares one of them.

---

## 📝 Declaring it

A `schema` under a JSON Lines or JSON Text Sequence media type is **one record** (an array schema means "its items").
The media type alone declares the stream - `x-return-async-enumerable` is not needed (it still works, and is only needed
to stream an `application/json` array). OpenAPI 3.2's `itemSchema` says the same thing.

```yaml
paths:
  /readings/export:
    get:
      operationId: listReadings
      responses:
        '200':
          description: The readings, one per line
          content:
            application/x-ndjson:
              schema:
                $ref: '#/components/schemas/Reading'      # one record

  /readings/import:
    post:
      operationId: importReadings
      requestBody:
        required: true
        content:
          application/jsonl:
            schema:
              $ref: '#/components/schemas/Reading'        # one record
      responses:
        '202':
          description: Imported
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ImportSummary'

  /readings/import-seq:
    post:
      operationId: importReadingSequence
      requestBody:
        required: true
        content:
          application/json-seq:
            schema:
              type: array                                 # the items are the records,
              minItems: 1                                 # and the count is the body's
              maxItems: 1000
              items:
                $ref: '#/components/schemas/Reading'
      responses:
        '202':
          description: Imported
```

| Declared | What it means |
|---|---|
| `application/jsonl` and `application/json` (an array of the record, or the record itself) on the same body | the server takes either and the handler sees the same stream - a JSON array streamed element by element, or one record; the clients send JSON Lines |
| `application/jsonl` and a JSON body of **another** schema | not a stream: the JSON body is the body (as before), the JSON Lines alternative is not generated |
| `required: false` | no body is no records (the server's stream is empty); the C# client takes `IAsyncEnumerable<T>?`, the TypeScript client `body?` |
| `minItems` / `maxItems` on an array schema | counted by the server's reader: one record too many is a 400 naming it, too few a 400 at the end |
| constraints on the record (`required`, `minLength`, `pattern`, ...) | validated for every record as it is read - a model by its validators, a string or number record by its own constraints (`maxLength`, `pattern`, `minimum`, ...) |
| a nullable record schema (`type: [string, 'null']`) | a `null` line is a record (`null` in the stream); otherwise a `null` record is a 400 |

---

## ⚙️ Server

The body is a generated `StreamedRequestBody<T>`, which is an `IAsyncEnumerable<T>`. Nothing is read until the handler
enumerates it:

```csharp
// Generated
public sealed record ImportReadingsParameters(
    StreamedRequestBody<Reading> Request);
```

```csharp
// Your handler
public sealed class ImportReadingsHandler(IReadingStore store) : IImportReadingsHandler
{
    public async Task<ImportReadingsResult> ExecuteAsync(
        ImportReadingsParameters parameters,
        CancellationToken cancellationToken = default)
    {
        var accepted = 0;
        await foreach (var reading in parameters.Request.WithCancellation(cancellationToken))
        {
            await store.AddAsync(reading, cancellationToken);   // one record in memory at a time
            accepted++;
        }

        return ImportReadingsResult.Accepted(new ImportSummary(accepted));
    }
}
```

The generated endpoint sets the rules the specification declares before the handler runs, and answers a body of
another media type (415) or a missing required body (400) itself:

```csharp
// Generated
internal async Task<IResult> ImportReadings(
    [FromServices] IImportReadingsHandler handler,
    [AsParameters] ImportReadingsParameters parameters,
    CancellationToken cancellationToken)
{
    if (parameters.Request.Expect(required: true, mediaTypes: ["application/jsonl"]) is { } rejected)
    {
        return rejected;
    }

    return (await handler.ExecuteAsync(parameters, cancellationToken)).Result;
}

// ... and on the route
    .WithRequestBodyProblems()
    .Accepts<Reading>("application/jsonl", "application/x-ndjson", "application/x-jsonlines");
```

With the validation filter on (`useValidationFilter`, on when the project references Atc.Rest.MinimalApi), each record
is validated as it is read - the same DataAnnotations and FluentValidation validators as a JSON body of the same model.

**A stream in and a stream out**: a handler can return the records it reads as a streamed response; each one goes back
as it is read.

```csharp
public Task<NormalizeReadingsResult> ExecuteAsync(NormalizeReadingsParameters parameters, CancellationToken cancellationToken = default)
    => Task.FromResult(NormalizeReadingsResult.Ok(Normalize(parameters.Request, cancellationToken)));

private static async IAsyncEnumerable<Reading> Normalize(
    IAsyncEnumerable<Reading> readings,
    [EnumeratorCancellation] CancellationToken cancellationToken)
{
    await foreach (var reading in readings.WithCancellation(cancellationToken))
    {
        yield return reading with { DeviceId = reading.DeviceId.ToUpperInvariant() };
    }
}
```

> ⚠️ The whole body is still subject to Kestrel's request size limit (30 MB by default). For a large import raise it
> for the endpoint - `[RequestSizeLimit]`, or `IHttpMaxRequestBodySizeFeature.MaxRequestBodySize` in a middleware -
> the reader's own limit is per record (16 MB).

---

## 🚨 What a broken body is answered with

The first record that cannot be read or is not valid **stops the read**: the handler's `await foreach` throws, and the
endpoint answers it (the handler's transaction decides what happens to the records before it). Keys are the record's
index, as for a JSON list body.

| The body | Answer |
|---|---|
| a record that is not valid | **400** `ValidationProblem` - `{"errors":{"[1].value":["The field value must be between -100 and 100."]}}` |
| a line that is not JSON | **400** - `[1]`: `Record 2 (line 2) is not valid JSON: ...` |
| a value of the wrong type | **400** - `[1].value`: `The JSON value could not be converted to System.Double.` |
| a `null` record | **400** - `[0]`: `Record 1 is null; every record must be a value.` |
| more records than `maxItems` | **400** - `[3]`: `The request body may have at most 3 records.` |
| fewer records than `minItems` | **400** - `The request body must have at least 1 records, not 0.` |
| a record over 16 MB | **413** |
| more than Kestrel's request size limit | **413** (Kestrel's own) |
| a media type the operation does not declare (a JSON array for a JSON Lines body) | **415** |
| no body and no Content-Type, body required | **400** (whether there is a body is the server's to say - HTTP/2 and HTTP/3 send no length) |

Blank lines, `\r\n` line endings, a UTF-8 byte order mark before the first record and a missing newline after the last
record are read as JSON Lines readers do. A body with the right media type and no records is an empty stream - the JSON
Lines form of `[]` - also for a required body; set `minItems: 1` on an array schema to require a record.

> 💡 If the handler has already started writing a streamed response when a bad record arrives, the status cannot change
> any more: the connection is aborted.

---

## 🔌 C# clients

The record source is an `IAsyncEnumerable<T>`. A list becomes one with .NET 10's `ToAsyncEnumerable()`.

```csharp
// TypedClient
var summary = await client.ImportReadingsAsync(new ImportReadingsParameters(ReadFromFileAsync(path)));

var list = new[] { new Reading("a-1", 21.5) };
await client.ImportReadingsAsync(new ImportReadingsParameters(list.ToAsyncEnumerable()));

// A stream in and a stream out
await foreach (var reading in client.NormalizeReadingsAsync(new NormalizeReadingsParameters(readings)))
{
    Console.WriteLine(reading.DeviceId);
}
```

```csharp
// EndpointPerOperation
var result = await importReadings.ExecuteAsync(new ImportReadingsParameters(ReadFromFileAsync(path)));
if (result.IsAccepted)
{
    Console.WriteLine(result.AcceptedContent.Accepted);
}
```

Each record is written as the source yields it: one compact JSON value and a line feed (a record separator first for
`application/json-seq`), with no `Content-Length` (chunked). What is written is sent whenever the source makes the
request wait - a live source reaches the server record by record, a fast one in full buffers. The typed client writes
it with the generated `StreamedRequestContent<T>` and its JSON options; the EndpointPerOperation client sends it with
Atc.Rest.Client's request builder (`WithStreamedBody`, 2.7.0) and its `IContractSerializer`.

Streamed responses are read on **every verb** (a POST that streams its answer too).

---

## 🟦 TypeScript client

The body is an `AsyncIterable<T>` or an `Iterable<T>` (an array):

```typescript
// Generated
async importReadings(body: AsyncIterable<Reading> | Iterable<Reading>, signal?: AbortSignal): Promise<ImportReadingsResult>

// Yours
async function* fromFile(): AsyncGenerator<Reading> { /* ... */ }
const result = await api.readings.importReadings(fromFile());
await api.readings.importReadings([{ deviceId: 'a-1', value: 21.5 }]);

for await (const reading of api.readings.normalizeReadings(fromFile())) {
  console.log(reading.deviceId);
}
```

How an async source is sent depends on the runtime - `fetch` can stream a request body (`duplex: 'half'`), but a browser
does so **only over HTTP/2** and fails on HTTP/1.1. The Fetch client's `requestStreaming` option decides:

| `requestStreaming` | An async source is | Use when |
|---|---|---|
| `'auto'` (default) | streamed outside a browser (Node, Deno, Bun), buffered in a browser or a worker | almost always |
| `'stream'` | always streamed | a browser app whose API is served over HTTP/2 |
| `'buffer'` | collected and sent in one body | a proxy that does not pass chunked requests |

```typescript
const api = new ApiClient(baseUrl, { requestStreaming: 'stream' });
```

A list is always sent whole. The **Axios client buffers** (axios has no streamed request body in the browser). Streamed
responses are read the same way as before (`AsyncGenerator<T>`), by both clients.

**Hooks**: a mutation hook takes the records like the client method
(`useImportReadings().mutateAsync(fromFile())`). A stream hook of an operation that sends records takes **a function
that makes them** - `useNormalizeReadingsStream(() => fromFile())` - and calls it for every run of the stream (a remount,
`enabled` again, another path parameter): a source is read once, so it is never sent twice, and a new function on every
render does not restart the stream.

**MSW mocks** answer a streamed operation with two mock records in its framing and media type.

---

## 🔔 Webhooks

A webhook whose payload is JSON Lines (a `schema` or a 3.2 `itemSchema`) is received the same way: the handler reads
`parameters.Payload`, a `StreamedRequestBody<T>`, and a record that is not valid is a 400 naming it.

```yaml
webhooks:
  readingsArrived:
    post:
      operationId: onReadingsArrived
      requestBody:
        content:
          application/jsonl:
            schema:
              $ref: '#/components/schemas/Reading'
      responses:
        '200': { description: Received }
```

---

## 🔄 Retries

A streamed request body is **never retried**: its records are read as they are written, and a second attempt would read
the source again and send other records. The generated C# clients stamp the request with
`ApiResilienceRequest.DisableRetry(...)` (an operation's policy still gives its timeout), and the request content
refuses a second send - so a resilience handler of your own (`AddStandardResilienceHandler`, which retries every method
by default) fails clearly instead of sending different records: turn its retries off for such a request
(`DisableForUnsafeHttpMethods()`, or per request). When the connection fails while the source is still making its next
record, the send's own error is what the caller gets, and the source is disposed once that record has come. The
TypeScript client does not retry a streamed body; a buffered one is retried by the operation's policy.

---

## 📊 Analyzer rules

| Rule | Severity | When |
|---|---|---|
| [ATC_API_STREAM002](Analyzer-Rules#atc_api_stream002) | Error | a request body declared only as `text/event-stream` or `multipart/mixed` - no client sends it |
| [ATC_API_STREAM003](Analyzer-Rules#atc_api_stream003) | Error | a JSON Lines / JSON Text Sequence request body without a `schema` or `itemSchema` |

---

## ⚖️ JSON Lines and the other stream formats

| | JSON array | **JSON Lines** | JSON Text Sequence | Server-Sent Events |
|---|---|---|---|---|
| Media type | `application/json` | `application/jsonl` | `application/json-seq` | `text/event-stream` |
| Request body | a list (buffered) | **streamed** | **streamed** | ❌ (ATC_API_STREAM002) |
| Response | streamed with `x-return-async-enumerable` | streamed | streamed | streamed |
| Pretty-printed records | ✅ | ❌ | ✅ | ❌ |
| Resume after a drop | ❌ | ❌ | ❌ | ✅ `Last-Event-ID` |
| Best for | small lists | **imports, exports, pipelines, logs** | the same, from producers that pretty-print | live feeds |
