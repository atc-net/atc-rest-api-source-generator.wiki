# ❓ FAQ & Troubleshooting

This page covers common issues, solutions, and frequently asked questions when working with the `Atc.Rest.Api.SourceGenerator`.

> 💡 **Can't find your issue?** Check the [GitHub Issues](https://github.com/atc-net/atc-rest-api-source-generator/issues) or open a new one!

## 📑 Contents

- [🔧 Common Issues](#-common-issues)
- [💬 Frequently Asked Questions](#-frequently-asked-questions)
- [⚙️ When the generators run again](#%EF%B8%8F-when-the-generators-run-again)
- [🆘 Getting Help](#-getting-help)

---

## 🔧 Common Issues

### 🔐 Authentication & Authorization

#### 🚨 401 Unauthorized returns plain text (or an empty body) instead of ProblemDetails

**Symptoms:**
- A 401/403 from the authentication middleware has an empty or plain-text body instead of a ProblemDetails.

**Root Cause:**

Authentication runs **before** your endpoint, so the endpoint's `.ProducesProblem(StatusCodes.Status401Unauthorized)`
only documents the response - it cannot shape it. ASP.NET Core's authentication handlers write the status with no
body.

**Fix - v3 does it for you:**

Since 3.0 the generated `Add{Project}ApiServices()` / `Use{Project}ApiMiddleware()` call `services.AddProblemDetails()` and
`app.UseStatusCodePages()` (on by default). Every error left
without a body - including the authentication handler's 401 - becomes a ProblemDetails:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/problem+json
WWW-Authenticate: Bearer

{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.2","title":"Unauthorized","status":401,"traceId":"00-…-…-01"}
```

If you still see an empty or text body:
- you turned the wiring off (`UseProblemDetails` / `UseStatusCodePages` = `false`), or
- you do not call `Use{Project}ApiMiddleware()` - then add the calls yourself:

```csharp
builder.Services.AddProblemDetails();
// ...
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler();  // an unhandled exception is a 500 ProblemDetails, not an empty 500
}

app.UseStatusCodePages();       // before authentication and the endpoints
```

> ⚠️ `UseStatusCodePages()` **without** `AddProblemDetails()` writes `text/plain` ("Status Code: 401;
> Unauthorized") - the generated wiring only enables it when ProblemDetails is registered.

**Client side:** the generated clients cope either way. The `EndpointPerOperation` client's ProblemDetails
accessors never throw - a text body becomes the `Detail`, an empty body a ProblemDetails with status and title:

```csharp
var result = await endpoint.ExecuteAsync();
if (result.IsUnauthorized)
{
    var error = result.UnauthorizedContent; // always a ProblemDetails
    Console.WriteLine(error.Title);         // "Unauthorized"
}
```

For an external API whose undeclared errors really are text, see `errorResponseFormat` in
[Error Response Formats](Marker-Files#️-error-response-formats). The full error contract is on [[Working with Error Responses]].

---

### 🏗️ Code Generation

#### 🚨 File Upload Returns 415 Unsupported Media Type

**Symptoms:**
- Client sends a file upload request but receives `415 Unsupported Media Type`
- This typically happens with raw uploads (`application/octet-stream`, `application/pdf`, `image/png`, …)

**Root Cause:**

The request's `Content-Type` is not one the operation declares. The generated endpoint accepts exactly the declared
media types (`.Accepts<Stream>("application/pdf", "image/png", …)`) and routing answers `415` for any other.

- A **v2** server handled only `application/octet-stream` as a raw upload; a PDF or image body was not bound - regenerate
  with v3, which accepts every declared file media type.
- A **v2** TypeScript client always sent `application/octet-stream`. A v3 client sends the declared media type, or the
  file's own type when the operation declares several or a wildcard.
- A hand-written client must send the file's media type as `Content-Type`.

**Solution:**

Declare every media type the API accepts (or a wildcard such as `image/*`; the handler then reads the `ContentType`
parameter - see [[Working with Files]]):

```yaml
requestBody:
  content:
    application/pdf:             # Raw file body
      schema:
        type: string
        format: binary
    image/png:
      schema:
        type: string
        format: binary
```

For multiple files, use `multipart/form-data` instead:

```yaml
requestBody:
  content:
    multipart/form-data:
      schema:
        type: object
        properties:
          files:
            type: array
            items:
              type: string
              format: binary
```

#### 🚨 Cookie Parameters Cause CS0246 or Are Always Null

**Symptoms:**
- Compilation error: `CS0246: The type or namespace name 'FromCookieAttribute' could not be found`
- OR cookie parameters appear in the generated `Parameters` record but their values are always `null` at runtime

**Root Cause:**

ASP.NET Core has no `[FromCookie]` attribute. Cookie values cannot be bound via `[AsParameters]` on Minimal API endpoints.

**What the generator does:**

Cookie parameters (`in: cookie`) are included in the generated `Parameters` record as plain properties — no binding attribute is emitted. The `[AsParameters]` model binder will not populate them automatically.

**Solution:**

Read cookie values explicitly in your handler implementation:

```csharp
public Task<IResult> ExecuteAsync(
    MyParameters parameters,
    HttpContext httpContext,
    CancellationToken cancellationToken)
{
    var sessionId = httpContext.Request.Cookies["sessionId"];
    // use sessionId...
}
```

> 💡 The TypeScript client forwards `in: cookie` parameters via the `Cookie` HTTP request header (Node.js environments only — browser `fetch` does not allow setting `Cookie` directly).

---

#### 🚨 IFormFileCollection Cannot Be Assigned to List<IFormFile>

**Symptoms:**
- Compilation error when trying to pass `IFormFileCollection` to a method expecting `List<IFormFile>`

**Root Cause:**

`IFormFileCollection` implements `IEnumerable<IFormFile>` but is not directly assignable to `List<IFormFile>`.

**Solution:**

The generator automatically handles this conversion internally. If you're writing custom code, use `.ToList()`:

```csharp
List<IFormFile> fileList = formFileCollection?.ToList() ?? new List<IFormFile>();
```

#### 🚨 Blazor WebAssembly File Upload Error: "_blazorFilesById" is null

**Symptoms:**
- Error: `Cannot read properties of null (reading '_blazorFilesById')`
- Happens when uploading files in Blazor WebAssembly after switching tabs or waiting

**Root Cause:**

`IBrowserFile` references become stale when the user switches browser tabs or the Blazor component is re-rendered. The internal Blazor file reference is no longer valid.

**Solution:**

Read file data into memory immediately when files are selected, rather than keeping `IBrowserFile` references:

```csharp
// ❌ Don't store IBrowserFile references for later use
private IReadOnlyList<IBrowserFile>? selectedFiles;

// ✅ Read file data immediately into memory
private List<(MemoryStream Stream, string Name, string ContentType)>? fileData;

private async Task OnFilesSelected(IReadOnlyList<IBrowserFile> files)
{
    fileData = new();
    foreach (var file in files)
    {
        await using var stream = file.OpenReadStream(maxAllowedSize: 10 * 1024 * 1024);
        var ms = new MemoryStream();
        await stream.CopyToAsync(ms);
        ms.Position = 0;
        fileData.Add((ms, file.Name, file.ContentType));
    }
}
```

> ⚠️ **Memory Warning:** This approach loads entire files into memory. For large files, consider uploading immediately or using streaming approaches.

#### 🚨 CS0104 or CS1929 in a `*.g.cs` file after a package update (a library type named like a schema)

**Symptoms:**
- After updating a package (for example Atc 4.3, which added `SearchFilter`, `CalendarPeriod`, `Iso8601Duration`
  and others), the generated code stops compiling:
  `CS0104: 'SearchFilter' is an ambiguous reference between 'MyApi.Generated.Search.Models.SearchFilter' and 'Atc.Helpers.SearchFilter'`
- OR `CS1929` on an enum's `ToWireValue()`, when the generated namespace starts with the library's (`Atc.MyApi`)
- OR, with a `global using` alias of the schema's name, a parameter or result silently has the alias's type

**Root Cause:**

The generated code names its models by simple name. A type of the same name that the project can also see - through
a `global using` (`<Using Include="Atc.Helpers" />`, `GlobalUsings.cs`), a global alias, or a namespace that encloses
the generated code - is found beside or before the model.

**What the generator does:**

From 3.4.1 the generator reads the project's global usings and aliases and the namespaces around
the generated code, and writes such a model fully qualified (`MyApi.Generated.Search.Models.SearchFilter`). Output
where nothing clashes is unchanged.

**Solution (3.4.0 and earlier):**

Update the generator. Until then, either import the library namespace in the hand-written files that need it instead
of globally, or add a global alias for each clashing model:

```xml
<ItemGroup>
  <Using Include="MyApi.Generated.Search.Models.SearchFilter" Alias="SearchFilter" />
</ItemGroup>
```

An alias that points into the generated code stays valid after the update.

---

#### 🧹 A generated file in `obj/` is stamped with an older generator version

**Symptoms:**
- With `EmitCompilerGeneratedFiles` on, `obj/.../generated/Atc.Rest.Api.SourceGenerator/` holds a file whose
  `[GeneratedCode(..., "x.y.z")]` names an older version than its neighbours, or a file the current version no
  longer generates (a method that is only commented-out hints, a `WebApplicationExtensions.g.cs`)

**Root Cause:**

The SDK writes the generated files into `obj/` for inspection but never deletes the ones a previous build wrote. After
a package update the files the new version does not emit stay behind. They are not compiled - the compiler uses the
sources the generator hands it, not the copies on disk - so the build is right; only the folder is stale.

**Solution:**

```bash
dotnet clean
```

or delete `obj/`. A file that is still there after a clean build is one the current version generates.

---

### 🧩 Client Enums (v3)

From v3 a string enum in a generated client is an **extensible enum** - a `readonly record struct` instead of a C#
`enum`, and an open union in TypeScript. The errors below are what code written for a C# enum reports. Everything
about the feature is on [[Working with Extensible Enums]].

#### 🚨 CS9135: A constant value of type 'DeviceStatus' is expected

**Symptoms:** a `case DeviceStatus.Online:` or a switch-expression arm `DeviceStatus.Online => …` no longer compiles
after upgrading to v3.

**Root Cause:** `DeviceStatus.Online` is a static property of the extensible enum, not a constant, and a `case`
needs a constant.

**Solution:** switch on `.Value` and use the constants in `Names`:

```csharp
var colour = status.Value switch
{
    DeviceStatus.Names.Online => "green",
    DeviceStatus.Names.Offline => "grey",
    _ => "blue",   // also a value this client does not know yet
};
```

For a nullable value: `status?.Value switch { … }`. An `is DeviceStatus.Online` pattern becomes
`== DeviceStatus.Online`. See [Using it](Working-with-Extensible-Enums#️-using-it-c).

#### 🚨 CS0315: 'DeviceStatus' cannot be used as type parameter 'TEnum' … no boxing conversion to 'System.Enum'

**Symptoms:** `Enum.GetValues<DeviceStatus>()`, `Enum.GetNames<…>()`, or your own helper constrained
`where T : struct, Enum`, no longer compiles.

**Solution:**

| Before | After |
|---|---|
| `Enum.GetValues<DeviceStatus>()` | `DeviceStatus.KnownValues` |
| `Enum.GetNames<DeviceStatus>()` | `DeviceStatus.KnownValues.Select(v => v.Value)` |
| a helper `where T : struct, Enum` that maps by `ToString()` | relax the constraint to `where T : struct` |

`Enum.TryParse<DeviceStatus>` and `Enum.Parse<DeviceStatus>` are not in this list: their constraint is only `struct`,
so they **compile and throw** at run time ([ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) reports them). Write
`new DeviceStatus(text).KnownOr(DeviceStatus.Offline)` where a fallback is wanted (before 3.5.0:
`new DeviceStatus(text) is { IsKnown: true } status ? status : DeviceStatus.Offline`), or `new DeviceStatus(text)` and
check `IsKnown`.

#### 🚨 CS0182 on `[InlineData(DeviceStatus.Online)]`

**Root Cause:** a struct cannot be an attribute argument.

**Solution:** use `MemberData` - `public static TheoryData<DeviceStatus> Statuses => [.. DeviceStatus.KnownValues];`.
Do not swap to `[InlineData(DeviceStatus.Names.Online)]` when the test passes the value on as `object`: it compiles,
but passes a `string`. See [Tests](Working-with-Extensible-Enums#tests).

#### 🚨 CS8625 or `ArgumentNullException` from `condition ? null : DeviceStatus.Online`

**Root Cause:** the extensible enum converts implicitly from `string`, so the `null` in the conditional binds to that
conversion - the expression's type is `DeviceStatus`, not `DeviceStatus?`, and the conversion throws for `null`.

**Solution:** give the `null` its type: `condition ? (DeviceStatus?)null : DeviceStatus.Online`.

#### 🚨 TypeScript: `Type 'string & {}' is not assignable to type 'never'` in a `switch`

**Root Cause:** union enums are open in v3 (`'online' | 'offline' | (string & {})`), so a `never` exhaustiveness check
in `default` can no longer be satisfied - which is the point: a value the server adds later reaches `default`.

**Solution:** handle the unknown value in `default` (show it, log it), and give `Record<DeviceStatus, T>` lookups a
fallback (`table[status] ?? fallback`). `--no-extensible-enums` closes the unions again.

---

### 🩹 Overlays

An OpenAPI Overlay patches a specification - usually a third-party one - before it is generated, without editing
it. Everything about them: [[Working with Overlays]].

#### 🚨 ATC_API_GEN015: The marker file lists the overlay '…', which is not an AdditionalFiles item

**Root Cause:** the source generator only sees the files the project gives it. The overlay is listed in the marker's
`"overlays"`, but not added to the project.

**Solution:** add it next to the specification's entry - the path in the marker is relative to the marker file:

```xml
<AdditionalFiles Include="vendor.yaml" />
<AdditionalFiles Include="vendor.overlay.yaml" />
```

#### 🚨 ATC_API_GEN016: The overlay '…' (actions[n]) cannot be applied

**Root Cause:** the overlay is not valid - the message says what: an unsupported `overlay` version (1.0, 1.1 and 1.2
are), a missing `info` or `actions`, a misspelled field (`updte`), a JSONPath that is not RFC 9535 (the position is
named), a `copy` that does not select exactly one node, or an `update` that cannot be merged (an object into an array
property). Nothing is generated, so code never comes from a half-fixed specification.

**Solution:** fix the action the message names (`actions[n]` counts from 0). `atc-rest-api-gen spec overlay apply`
reports the same errors without a build. To replace an array or change a property's kind, `remove` it first, then
`update` - an update merges, it never replaces an object or an array. See
[How update merges](Working-with-Overlays#how-update-and-copy-merge).

#### ⚠️ ATC_API_GEN017: The overlay '…' changes nothing

**Root Cause:** an action's `target` selects nothing. Usually the specification changed - the vendor renamed a path,
an operation or a schema - and the fix no longer applies.

**Solution:** look at the new specification and update the target. The message carries the action's `description`,
so give actions one that says why they exist.

#### ❔ How do I fix a third-party specification without editing it?

With an overlay: a file of your own that the build applies to the vendor's specification - add operationIds, make
properties required, fix formats, remove endpoints. Replace the vendor's file with a new version and the fixes are
applied again. See the Eloverblik and Monta examples on [[Working with Overlays]].

---

### 📦 Dependencies & Configuration

#### 🚨 NU1903: Microsoft.OpenApi has a known high severity vulnerability

**Symptoms:**
- NuGet Audit warning on projects referencing `Microsoft.AspNetCore.OpenApi`:
  > `NU1903: Package 'Microsoft.OpenApi' 2.0.0 has a known high severity vulnerability, https://github.com/advisories/GHSA-v5pm-xwqc-g5wc`

**Root Cause:**

`Microsoft.AspNetCore.OpenApi` (ASP.NET Core's built-in OpenAPI document generator — what `builder.Services.AddOpenApi()` pulls in, typically alongside Scalar or Swagger UI) transitively depends on `Microsoft.OpenApi` 2.0.0. That version is affected by [GHSA-v5pm-xwqc-g5wc](https://github.com/advisories/GHSA-v5pm-xwqc-g5wc) — a stack-overflow denial-of-service triggered by a small OpenAPI document containing a circular schema reference. Fixed in `2.7.5+` (2.x line) or `3.5.4+` (3.x line).

**Fix:**

Pin `Microsoft.OpenApi` to the latest **2.x** release explicitly in the affected project (or in a shared `Directory.Build.props` if several projects are affected):

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.OpenApi" Version="2.*" />
</ItemGroup>
```

> ⚠️ **Don't jump to 3.x to "fully" fix it.** `Microsoft.OpenApi` 3.0 made `IOpenApiMediaType.Example` (and similar properties) read-only — a breaking API change. `Microsoft.AspNetCore.OpenApi`'s built-in `XmlCommentGenerator` source generator assumes the 2.x (settable) shape and fails to compile with `CS0200: Property or indexer 'IOpenApiMediaType.Example' cannot be assigned to` against 3.x. Stay on the patched 2.x line until `Microsoft.AspNetCore.OpenApi` itself moves to 3.x.

> 💡 Newer projects scaffolded by `atc-rest-api-gen generate server` with a host UI (`Scalar` or `Swagger`) include this pin automatically. If you're on an older scaffold, or added `Microsoft.AspNetCore.OpenApi` yourself, add the pin manually as shown above.

---

### 🔄 Runtime & Integration

#### 🚨 Azure API Management: the import fails after the specification moved to OpenAPI 3.2

**Symptom:** the deployment pipeline imports the OpenAPI YAML into Azure API Management (APIM) - `az apim api import`,
Bicep, ARM or Terraform - and starts failing after the document was changed to `openapi: 3.2.0`.

**Root Cause:** APIM does not list OpenAPI 3.2. As of October 2026, Microsoft's
[API import restrictions and known issues](https://learn.microsoft.com/en-us/azure/api-management/api-management-api-import-restrictions)
page lists these versions:

| OpenAPI version | APIM support (October 2026) |
|-----------------|-----------------------------|
| 2.0 (Swagger)   | ✅ Import and export - **JSON only** |
| 3.0.x           | ✅ Import and export - **up to 3.0.3**. The safest choice |
| 3.1.0           | ⚠️ **Import only.** Microsoft: *"API Management does not fully support OpenAPI 3.1"* - most 3.1-specific constructs are ignored, downgraded to 3.0 behavior or removed |
| 3.2             | 🚫 Not listed |

Export is OpenAPI 3.0 (YAML or JSON) or Swagger 2.0 - see
[`az apim api export`](https://learn.microsoft.com/en-us/cli/azure/apim/api?view=azure-cli-latest#az-apim-api-export).

Even a 3.0.3 document is not imported with full fidelity. The same page lists what APIM ignores or rejects, among them:

- `components` `parameters`, `responses`, `requestBodies`, `headers`, `examples`, `securitySchemes`, `links` and
  `callbacks`; operation `security`, `callbacks` and `deprecated`; parameter `style`, `explode` and `allowReserved`
- `$ref` to an external file - the import is one document
- recursive schemas (a schema that refers to itself)
- cookie parameters, and query arrays in anything but the default `style: form` + `explode: true`
- custom `x-` extensions (ignored on import, not exported)
- an inline import larger than **4 MB** (an import from a URL is limited by the Azure Resource Manager request size instead)

> ⚠️ **A re-import deletes the APIM operations it does not find.** APIM matches operations by `operationId`, and every
> existing operation without a match is deleted - with its policies. An operation the import cannot read is not
> skipped; it disappears. Give every operation an `operationId` and keep it stable.

**Solution:** choose one of two.

**1. Write the specification as OpenAPI 3.0.3** (or 3.1.0, accepting APIM's import-only support). The generator
supports 3.0, 3.1 and 3.2 alike. Changing the `openapi:` line alone is only enough when the document uses nothing
newer than that version:

- **From 3.1 to 3.0:** a type array or `type: 'null'` becomes `nullable: true`, and 3.1-only JSON Schema
  (`prefixItems`, `const`, `examples` arrays, `webhooks:` at the root) has no 3.0 form.
- **From 3.2 to 3.0 or 3.1:** the 3.2-only constructs below have to go or be rewritten. Left in a 3.0 document they
  are invalid - or, in APIM, silently not imported.

| OpenAPI 3.2 construct | The generator reads it | Spelling in 3.0 / 3.1 |
|-----------------------|------------------------|-----------------------|
| `query:` path-item operation (HTTP `QUERY`) | ✅ Server, C# and TypeScript clients | A `POST` with the criteria in the body (for example `POST /resources/search`) |
| `additionalOperations:` (custom verbs such as `LINK`) | ✅ | A `POST` on a sub-resource, or another design |
| `in: querystring` parameter (the whole query string) | ✅ | Individual `in: query` parameters |
| `itemSchema` on a streaming media type | ✅ | `schema` + `x-return-async-enumerable` (see [streaming](Working-with-OpenAPI#-return-200---iasyncenumerable-streaming)) |
| `discriminator.defaultMapping` | ✅ An unknown value is the default variant | None - an unknown discriminator value is a 400 |
| Optional `discriminator.propertyName` | ✅ | Make the discriminator property `required` |
| `$self`, tag `parent` / `kind`, OAuth `deviceAuthorization` flow | ➖ Not read | Remove them - no generated code changes (APIM ignores security schemes anyway) |

**2. Keep 3.2 as the source of truth** - the generator builds from it - and give the pipeline a separate 3.0.3
document for APIM: produced by a conversion step before the import, or maintained next to the 3.2 one. A 3.2-only
operation (`QUERY`, a custom verb) needs a 3.0 equivalent in that document, or APIM will not route it.

> 💡 **What `atc-rest-api-gen` can and cannot do here.** There is no downgrade command: `spec merge` and
> `spec overlay apply` write the document in its own version. They still help the pipeline:
> `spec merge` turns a [[multi-part specification|Working-with-Multi-Part-Specs]] into the single document APIM
> needs (APIM cannot follow a `$ref` to another file), and `spec validate -s api.yaml` checks the document the
> pipeline imports. See [[Working with CLI]].

> ⚠️ **Import the source YAML, not the app's `/openapi/v1.json`.** `Microsoft.AspNetCore.OpenApi` writes that document
> as OpenAPI 3.1.1 - not a version APIM lists - and it already lacks every `QUERY` and custom-verb operation. See
> [Working with OpenAPI](Working-with-OpenAPI#️-publish-your-source-yaml-not-the-runtime-openapi-document).

---

## 💬 Frequently Asked Questions

### 📋 General

#### ❔ What .NET versions are supported?

The source generator targets `netstandard2.0` and is built against Roslyn 5.9, so it needs a C# compiler of Roslyn 5.9 or later: .NET SDK 10.0.401 or later, and an IDE that uses it. An older compiler reports `CS9057` (the analyzer "references version 5.9.0.0 of the compiler") and generates nothing - update the SDK, or pin `global.json` to 10.0.401 or later. Generated code targets .NET 10+.

#### ❔ Why netstandard2.0?

Source generators must target `netstandard2.0` to load in every compiler host - the command-line build and the IDEs. Which compiler versions can load it is set by the Roslyn version it is built against (5.9).

---

### 📱 Client Generation

#### ❔ What's the difference between `TypedClient` and `EndpointPerOperation` modes?

| Mode | Description | Dependencies |
|------|-------------|--------------|
| `TypedClient` | Single HTTP client class with methods for each operation | `Microsoft.Extensions.Http` for the interface and DI registration; `Atc.Rest.Client` 2.8.1+ only for files (`IFileContent`) and the Result style (`ATC_API_DEP014` without it, `ATC_API_DEP011` when older) |
| `EndpointPerOperation` | Separate endpoint classes per operation with result types | Requires `Atc.Rest.Client` |

Choose `EndpointPerOperation` when you need strongly-typed result handling with `IsOk`, `IsBadRequest`, etc.

#### ❔ Why is my client enum a struct now?

Because a C# `enum` can only hold the values it was compiled with: the day the server adds a value, every client
built before that fails to read the **whole** response that contains it. From v3 the clients generate string enums as
*extensible enums* - a `readonly record struct` with the same members (`DeviceStatus.Online`), which also keeps a value
it does not know (`IsKnown` is `false`). Why, what is generated and how to migrate:
[[Working with Extensible Enums]].

#### ❔ What happens when the server sends an enum value my client does not know?

- **v3 C# client:** the response is read; the property holds the value (`status.Value == "rebooting"`) with
  `status.IsKnown == false`. Your code decides what it means.
- **v3 TypeScript client:** the value arrives as the string it is, and the types allow it; with `--zod` it passes
  validation.
- **v2, or with `extensibleEnums: false`:** the C# client throws a `JsonException` and the call fails; the Zod
  client returns a `parseError`.

See [Why](Working-with-Extensible-Enums#-why-the-problem-with-a-plain-enum-in-a-client).

#### ❔ How do I get the C# enums back?

Set `"extensibleEnums": false` in the `.atc-rest-api-client` marker (`client.extensibleEnums` in
`ApiGeneratorOptions.json`; `--no-extensible-enums` for the TypeScript client). The output is then exactly as
without the feature. Weigh it first: a client you publish breaks again for every consumer when the server adds a
value - see [Turning it off](Working-with-Extensible-Enums#-turning-it-off).

#### ❔ Why does the server still use C# enums?

A server is built from the current specification, so it knows every value, and a value it does not know in a request
should be rejected with a 400, not stored. Only the clients - which read what a server they do not control sends -
need to be tolerant. See [Servers keep strict enums](Working-with-Extensible-Enums#️-servers-keep-strict-enums).

#### ❔ Are integer enums extensible too?

They do not need to be: an integer enum stays a C# enum, and a C# enum already holds any number (`(Level)7`), so an
unknown number is read without an exception. See [Integer enums](Working-with-Extensible-Enums#-integer-enums).

---

### 🖥️ Server Generation

#### ❔ Do I have to match the casing of an enum value when I call the API from Postman or curl?

No. A generated server reads a string enum value in any casing - in the path, the query string, a header, a cookie
and every kind of body - and the handler gets the value as the specification writes it (`OUTOFSTOCK` and
`OutOfStock` are both `outOfStock`). This is the default. The one exception: when the specification lists two values
that differ only in casing (`active`, `Active`), the exact value is required, and `ACTIVE` is a 400. See
[Any casing on the way in](Working-with-OpenAPI#-any-casing-on-the-way-in).

#### ❔ How do I customize the generated namespace?

Set the `namespace` property in your marker file:

```json
{
  "namespace": "MyCompany.MyApi.Contracts"
}
```

If not specified, the namespace is the specification's `info.title` when that is a valid C# name, else the specification's file name (`PetStore.yaml` → `PetStore`) - see [Namespace Resolution](Marker-Files#-namespace-resolution).

#### ❔ Can I extend generated models?

Yes! Set `generatePartialModels: true` in your marker file, then create a partial record in your project:

```csharp
// In your project
public partial record MyModel
{
    public string ComputedProperty => $"{FirstName} {LastName}";
}
```

#### ❔ Why does my Domain project compile against the wrong contracts namespace in a monorepo? (CS0234)

If you have **multiple** `*.Api.Contracts` projects side-by-side in the same `src/` directory (e.g. `Foo.Api.Contracts` + `Bar.Api.Contracts`), the auto-detection used by the Domain generator depends on the directory-name convention `<X>.Domain ↔ <X>.Contracts`. So `Foo.Api.Domain` looks for a sibling named `Foo.Api.Contracts`, and `Bar.Api.Domain` looks for `Bar.Api.Contracts`.

If the directory names don't follow this convention — or if you see a build error like
`CS0234: The type or namespace name 'Generated' does not exist in the namespace '<wrong namespace>'`
— set `contractsNamespace` explicitly in `.atc-rest-api-server-handlers`:

```json
{
  "namespace": "MyApp.GithubGateway.Api.Domain",
  "contractsNamespace": "MyApp.GithubGateway.Api.Contracts",
  "subFolderStrategy": "FirstPathSegment"
}
```

The generator emits `ATC_API_GEN011` when it sees multiple sibling markers and can't disambiguate via the convention — that diagnostic is your signal to set `contractsNamespace`.

> **Note on upgrade**: if a previous (buggy) generator version wrote stale `global using OtherProject.Generated.*;` lines into your project's `GlobalUsings.cs`, the first build after upgrading will still fail (the compiler sees the old file before the helper rewrites it); the second build succeeds because the helper now prunes those stale entries on each run.

---

## ⚙️ When the generators run again

The generators are Roslyn incremental generators: the compiler (and the IDE, on each edit) keeps their results and
runs a generator again only when one of its inputs changes.

| Input | Server | Client | Handlers (domain) |
|---|---|---|---|
| A specification file (every `.yaml`, `.yml`, `.json` AdditionalFile) | ✅ | ✅ | ✅ |
| The marker file, and an overlay it lists | ✅ | ✅ | ✅ |
| The server marker of a sibling project (the contracts namespace) | - | - | ✅ |
| The project's references (which packages are there: Atc.Rest.MinimalApi, Atc.Rest.Client, ...) and its assembly name | ✅ | ✅ | ✅ |
| A handler class, a FluentValidation validator, an `I…Handler` interface in the project | - | - | ✅ (per file: an edit reads only the edited file's declarations) |
| Any other C# edit | - | - | - |

- **Any other C# edit generates nothing again.** The output step stays cached; this is tested
  (`IncrementalCachingTests`: an unrelated edit leaves every generator's output cached, a marker, specification or
  overlay edit runs it again, the same inputs give the same sources).
- **A specification is parsed once per text.** The parsed document is cached in the compiler process by file path and
  compared by its exact text, so the three generators and the next build share one parse until the file changes.
- **The handler scaffolds are the only files written to disk.** The handler generator writes a stub for an operation
  that has no handler yet, never over an existing file. A CI build writes none: `AtcRestApiScaffoldHandlers` is
  `false` when `ContinuousIntegrationBuild`, `CI`, `TF_BUILD` or `GITHUB_ACTIONS` is set (set it yourself to decide).
- **Build time.** Benchmark numbers are not published yet. A full generation of a large specification runs on the
  first build and after a specification change; edits to your own code between them cost the reference check above.

## 🆘 Getting Help

- 📦 [GitHub Repository](https://github.com/atc-net/atc-rest-api-source-generator)
- 🐛 [Report an Issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)
- 📖 [Wiki Documentation](https://github.com/atc-net/atc-rest-api-source-generator/wiki)
- 📥 [NuGet Package](https://www.nuget.org/packages/Atc.Rest.Api.SourceGenerator)
