# 📎 Working with Files

Files go both ways: a client **uploads** a PDF, a spreadsheet or an image as the raw request body, and a server
**downloads** one with its media type and file name. An operation can also answer with **a model or a file** -
the JSON summary of a document, or the same summary as a PDF.

The generator reads each body's media type and schema, so a file is a file whatever its type: `application/pdf`,
`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, `image/png`, `image/jpeg`, `application/octet-stream`,
or a vendor type it has never seen. Only JSON and XML are models; `text/*` with `type: string` is text, as a response
(see [[Plain Text / CSV / XML|Working-with-OpenAPI#-return-200---plain-text--csv--xml]]) and as a request body (see
[[A Plain Text Request Body|Working-with-OpenAPI#-a-plain-text-request-body]]).

> 💡 The Showcase sample has a **Documents** page in Blazor, React (Fetch) and React (Axios) that uploads, lists,
> downloads and previews PDF, Excel, PNG and JPEG files, and shows a summary as JSON or as a PDF - see
> [[Showcase Demo]]. Its Playwright tests upload real files and compare the downloaded bytes by SHA-256.

---

## 📑 Table of Contents

- [⬇️ Downloads](#️-downloads)
- [🗂️ A model or a file](#️-a-model-or-a-file)
- [⬆️ Raw uploads](#️-raw-uploads)
- [🌊 Streamed downloads (`x-return-stream`)](#-streamed-downloads-x-return-stream)
- [🚨 Errors on file operations](#-errors-on-file-operations)
- [⚠️ Limits](#️-limits)

---

## ⬇️ Downloads

**📄 OpenAPI YAML:**

```yaml
paths:
  /documents/{documentId}:
    get:
      operationId: getDocument
      responses:
        '200':
          description: The document, with its own media type
          content:
            application/pdf:
              schema: { type: string, format: binary }
            application/vnd.openxmlformats-officedocument.spreadsheetml.sheet:
              schema: { type: string, format: binary }
            image/png:
              schema: { type: string, format: binary }
            image/jpeg:
              schema: { type: string, format: binary }
        '404':
          description: No such document
```

### ⚙️ Server

The result class has two `Ok` factories: one for bytes, one for a stream. The media type defaults to the first
declared one; without a file name the file is sent `inline`. A file name is written to `Content-Disposition` with an
RFC 5987 `filename*`, so `Råpport.pdf` survives the trip.

```csharp
public static GetDocumentResult Ok(
    byte[] bytes,
    string? contentType = null,
    string? fileName = null)
    => new(TypedResults.File(bytes, contentType ?? "application/pdf", fileName));

public static GetDocumentResult Ok(
    Stream stream,
    string? contentType = null,
    string? fileName = null)
    => new(TypedResults.Stream(stream, contentType ?? "application/pdf", fileName));
```

The handler (from the Showcase):

```csharp
public Task<GetDocumentResult> ExecuteAsync(
    GetDocumentParameters parameters,
    CancellationToken cancellationToken = default)
    => Task.FromResult(repository.GetById(parameters.DocumentId) is { } document
        ? GetDocumentResult.Ok(document.Content, document.ContentType, document.FileName)
        : GetDocumentResult.NotFound($"No document {parameters.DocumentId}"));
```

The endpoint metadata lists every declared media type, so the runtime OpenAPI document (and Swagger / Scalar) shows a
`string` / `binary` response:

```csharp
.Produces(StatusCodes.Status200OK, typeof(System.IO.Stream), "application/pdf", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "image/png", "image/jpeg")
```

### 🔌 C# client

Both client styles hand back a generated `DownloadedFile`:

```csharp
public sealed record DownloadedFile(
    byte[] Content,
    string? ContentType,   // e.g. application/pdf
    string? FileName,      // Content-Disposition, filename* first; null for an inline file
    long ContentLength);
```

**EndpointPerOperation** - a result class like every other operation, with typed errors:

```csharp
var result = await getDocumentEndpoint.ExecuteAsync(new GetDocumentParameters(DocumentId: id), cancellationToken: ct);
if (result.IsOk)
{
    DownloadedFile file = result.OkContent;
    await File.WriteAllBytesAsync(file.FileName ?? "document", file.Content, ct);
}
else if (result.IsNotFound)
{
    logger.LogWarning("Not found: {Detail}", result.NotFoundContent.Detail);
}
```

**TypedClient** - `Task<DownloadedFile>` in the `Throw` style, `EndpointResponse<DownloadedFile>` in the `Result`
style:

```csharp
Task<DownloadedFile> GetDocumentAsync(GetDocumentParameters parameters, CancellationToken cancellationToken = default);
```

`DownloadedFile.FromHttpResponseAsync(HttpResponseMessage)` builds one from any response, for code that makes its own
requests.

### 🟦 TypeScript client

`data` is a `Blob` of the response's media type. The generated `helpers/download.ts` reads the file name:

```typescript
import { getDownloadFileName } from './api/helpers/download';

const result = await documentsClient.getDocument(id);
if (result.status === 'ok') {
  save(result.data, getDownloadFileName(result.response) ?? 'document');
}
```

> ⚠️ In a browser the file name is only readable when the API exposes the header:
> `Access-Control-Expose-Headers: Content-Disposition` (in ASP.NET Core, `.WithExposedHeaders("Content-Disposition")`
> on the CORS policy).

The Axios client asks for an `arraybuffer` and hands on a `Blob` of the response media type, so a download is the same
bytes on every Axios adapter (Node's `http` adapter, `fetch`, XHR).

---

## 🗂️ A model or a file

A `200` that declares a **model** (JSON with a schema, or XML of a component model) **and a file** is either one; the
response's `Content-Type` tells them apart. The order of the media types in the specification does not matter.

```yaml
/documents/{documentId}/summary:
  get:
    operationId: getDocumentSummary
    parameters:
      - name: printable
        in: query
        schema: { type: boolean }
    responses:
      '200':
        description: The summary, or (printable) the same summary as a PDF
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DocumentSummary'
          application/pdf:
            schema: { type: string, format: binary }
```

### ⚙️ Server

The result class has the model factory and the file factories:

```csharp
public static GetDocumentSummaryResult Ok(DocumentSummary response) => ...;
public static GetDocumentSummaryResult Ok(byte[] bytes, string? contentType = null, string? fileName = null) => ...;
public static GetDocumentSummaryResult Ok(Stream stream, string? contentType = null, string? fileName = null) => ...;
```

```csharp
var summary = DocumentMapper.ToSummary(document);
return parameters.Printable != true
    ? GetDocumentSummaryResult.Ok(summary)
    : GetDocumentSummaryResult.Ok(SimplePdf.Create(...), "application/pdf", $"{name}-summary.pdf");
```

The metadata is one typed `Produces` with every media type - ApiExplorer keeps one response type per status, so a
second `Produces` would replace the model:

```csharp
.Produces<DocumentSummary>(StatusCodes.Status200OK, "application/json", "application/pdf")
```

### 🔌 C# client

The client asks for every declared media type (`Accept: application/json, application/pdf, application/problem+json`).

**EndpointPerOperation** - `IsOkFile` says which one came back:

```csharp
var result = await getDocumentSummaryEndpoint.ExecuteAsync(new GetDocumentSummaryParameters(DocumentId: id, Printable: printable));
if (result.IsOk)
{
    if (result.IsOkFile)
    {
        DownloadedFile pdf = result.OkFile;
    }
    else
    {
        DocumentSummary summary = result.OkContent;
    }
}
```

A test can build either answer with `GetDocumentSummaryEndpointResult.Ok(summary)` or
`GetDocumentSummaryEndpointResult.Ok(downloadedFile)`.

**TypedClient** - a generated `ContentOrFile<T>`:

```csharp
Task<ContentOrFile<DocumentSummary>> GetDocumentSummaryAsync(GetDocumentSummaryParameters parameters, CancellationToken cancellationToken = default);

var answer = await client.GetDocumentSummaryAsync(parameters);
if (answer.IsFile)
{
    DownloadedFile pdf = answer.File!;
}
else
{
    DocumentSummary summary = answer.Content!;
}
```

### 🟦 TypeScript client

`data` is `Model | Blob`: the model when the answer is JSON or XML, else the file - a `Blob`, a text one (`text/csv`)
too - in the Fetch and the Axios client alike:

```typescript
async getDocumentSummary(documentId: string, query?: { printable?: boolean }): Promise<GetDocumentSummaryResult> {
  return this.api.request<DocumentSummary | Blob>('GET', `/documents/${documentId}/summary`, {
    headers: { Accept: 'application/json, application/pdf, application/problem+json' },
    modelOrFile: true,
    // ...
  }) as Promise<GetDocumentSummaryResult>;
}
```

```typescript
const result = await documentsClient.getDocumentSummary(id, { printable });
if (result.status === 'ok') {
  if (result.data instanceof Blob) {
    save(result.data, getDownloadFileName(result.response) ?? 'summary.pdf');
  } else {
    setSummary(result.data);
  }
}
```

> 💡 Model or file is generated for a **200**. Any other status that declares a model and a file is generated for its
> model only; its file media types are reported by [[ATC_API_OPR031|Analyzer-Rules]].

---

## ⬆️ Raw uploads

A request body whose media type is a file (anything but JSON, XML, `multipart/form-data` and
`application/x-www-form-urlencoded`) is the raw file. `multipart/form-data` is covered on
[[File Uploads|Working-with-OpenAPI#️-file-uploads]].

```yaml
/documents:
  post:
    operationId: uploadDocument
    parameters:
      - name: fileName
        in: query
        required: true
        schema: { type: string }
    requestBody:
      required: true
      content:
        application/pdf:
          schema: { type: string, format: binary }
        application/vnd.openxmlformats-officedocument.spreadsheetml.sheet:
          schema: { type: string, format: binary }
        image/png:
          schema: { type: string, format: binary }
        image/jpeg:
          schema: { type: string, format: binary }
```

### ⚙️ Server

The body is a `Stream`, and `.Accepts<Stream>(...)` lists every declared media type - routing answers `415` for any
other. When the operation declares **several media types or a wildcard** (`image/*`, `*/*`), the parameters also carry
the request's `Content-Type`, so the handler knows what it was sent:

```csharp
public record UploadDocumentParameters(
    [property: FromQuery(Name = "fileName"), Required] string FileName,
    [property: FromBody, Required] Stream File,
    [property: FromHeader(Name = "Content-Type"), Required] string ContentType);
```

```csharp
.Accepts<Stream>("application/pdf", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "image/png", "image/jpeg")
```

An upload with one concrete media type keeps the plain `Stream File` parameter.

### 🔌 C# client

The file is an `IFileContent` (Atc.Rest.Client). Implement it - the Showcase's `StreamFileContent` wraps a stream, a
file name and a content type; its content type is sent as the request's `Content-Type` (falling back to the declared
one):

```csharp
var parameters = new UploadDocumentParameters(
    FileName: fileName,
    File: new StreamFileContent(content, fileName, contentType));
var result = await uploadDocumentEndpoint.ExecuteAsync(parameters, cancellationToken: ct);
```

### 🟦 TypeScript client

The method takes a `Blob` or a `File` and sends it with the right `Content-Type`: the declared type when there is one,
otherwise the file's own type when the declaration covers it, else the first declared concrete type:

```typescript
async uploadDocument(file: Blob | File, query?: { fileName?: string }): Promise<UploadDocumentResult> {
  return this.api.request<Document>('POST', '/documents', {
    body: file,
    contentType: file.type && ['application/pdf', 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet', 'image/png', 'image/jpeg']
      .some((t) => t === '*/*' || t === file.type || (t.endsWith('/*') && file.type.startsWith(t.slice(0, -1))))
      ? file.type
      : 'application/pdf',
    // ...
  }) as Promise<UploadDocumentResult>;
}
```

---

## 🌊 Streamed downloads (`x-return-stream`)

By default a C# client reads a download into memory (a `DownloadedFile`). For large files, mark the operation with
`x-return-stream: true`; the **EndpointPerOperation** client then returns Atc.Rest.Client's
`StreamBinaryEndpointResponse` with the response stream still open (read with `ResponseHeadersRead`):

```yaml
/exports/{exportId}:
  get:
    operationId: getExport
    x-return-stream: true
    responses:
      '200':
        content:
          application/zip:
            schema: { type: string, format: binary }
```

```csharp
using var result = await getExportEndpoint.ExecuteAsync(parameters);   // dispose it: it owns the response
if (result.IsSuccess && result.Content is { } stream)
{
    await using var file = File.Create(result.FileName ?? "export.zip");
    await stream.CopyToAsync(file);
}
else
{
    // The declared error is in ErrorContentObject, next to ErrorContent, ContentType and Headers
    logger.LogWarning("{Status}: {Error}", result.StatusCode, result.ErrorContentObject ?? result.ErrorContent);
}
```

The **TypedClient** returns a generated `StreamedFile` instead of a `DownloadedFile` (`Task<StreamedFile>` in the
`Throw` style, `EndpointResponse<StreamedFile>` in the `Result` style). It has the open `Content` stream, `ContentType`,
`FileName` and `ContentLength` (when the server sent one), and owns the response - dispose it:

```csharp
await using var export = await client.GetExportAsync(parameters);
await using var file = File.Create(export.FileName ?? "export.zip");
await export.Content.CopyToAsync(file);
```

A failed download is read and disposed by the client (thrown in the `Throw` style, `ErrorContent` in the `Result`
style). A `200` that is a model **or** a file stays buffered.

The server side is unchanged: return the file with the `Stream` factory. The extension only affects the C# clients;
it is unrelated to `x-return-async-enumerable`, which streams *items* (see
[[IAsyncEnumerable Streaming|Working-with-OpenAPI#-return-200---iasyncenumerable-streaming]]).

---

## 🚨 Errors on file operations

A download's errors are read like every other operation's:

- **EndpointPerOperation:** typed accessors (`IsNotFound` / `NotFoundContent`, `IsDefaultError`, ...).
- **TypedClient:** `Throw` style throws with the error body; `Result` style has the body in `Content`.
- **TypeScript:** the error arms with `error.body` parsed (the ProblemDetails object, or a declared XML error model)
  and `error.message` its `detail` or `title` - also in the Axios client, which asked for a binary body.

See [[Working with Error Responses]].

---

## ⚠️ Limits

- A model **or** a file is generated for a `200` only (other statuses: [[ATC_API_OPR031|Analyzer-Rules]]).
- `x-return-stream` applies to the C# clients; the TypeScript client reads the file into memory (a `Blob`).
- A browser only shows the file name to scripts when the API exposes `Content-Disposition` (CORS).
