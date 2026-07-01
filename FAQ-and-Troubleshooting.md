# ❓ FAQ & Troubleshooting

This page covers common issues, solutions, and frequently asked questions when working with the `Atc.Rest.Api.SourceGenerator`.

> 💡 **Can't find your issue?** Check the [GitHub Issues](https://github.com/atc-net/atc-rest-api-source-generator/issues) or open a new one!

## 📑 Contents

- [🔧 Common Issues](#-common-issues)
- [💬 Frequently Asked Questions](#-frequently-asked-questions)
- [🆘 Getting Help](#-getting-help)

---

## 🔧 Common Issues

### 🔐 Authentication & Authorization

#### 🚨 401 Unauthorized returns plain text instead of ProblemDetails

**Symptoms:**
- Server returns plain text (e.g., `"Unauthorized"`) instead of JSON for 401/403 responses
- This happens when ASP.NET Core's authentication middleware rejects the request

**Root Cause:**

This is **not** a source generator issue - it's ASP.NET Core's default authentication behavior.

When authentication fails, ASP.NET Core's middleware intercepts the request **before** your endpoint code runs. The default authentication handler returns a plain text "Unauthorized" response, not a `ProblemDetails` JSON response.

Your endpoint's `.ProducesProblem(StatusCodes.Status401Unauthorized)` only **documents** what the endpoint could return for OpenAPI/Swagger - it doesn't change what the authentication middleware returns.

**Client-Side Handling (Automatic):**

> ✅ **Good news!** The generated client (`EndpointPerOperation` mode) automatically handles this case using `ProblemDetailsFactory` when using the default `errorResponseFormat: "ProblemDetails"` configuration.

For all `ProblemDetails`-typed error responses (401, 403, 500, etc.), the generated client handles three cases:
1. **JSON body** - Deserialised as `ProblemDetails` directly
2. **Plain text body** - Creates a `ProblemDetails` with `Status`, `Title`, and `Detail` containing the plain text message
3. **No body (null)** - Creates a `ProblemDetails` with `Status` and `Title` only (common when middleware returns a bare status code)

```csharp
// Works even if the server returns plain text or no body at all
var result = await endpoint.ExecuteAsync();
if (result.IsUnauthorized)
{
    var error = result.UnauthorizedContent; // Always returns a valid ProblemDetails
    Console.WriteLine(error.Title);         // "Unauthorized"
    Console.WriteLine(error.Detail);        // The plain text message, or null if no body
}
```

> 💡 **Alternative:** If you're building a client for an external API that returns plain text errors for all responses, configure `errorResponseFormat: "PlainText"` or `"PlainTextOnly"` in your `.atc-rest-api-client` marker file. This generates string-typed error properties instead of `ProblemDetails`. See [[Marker-Files#-error-response-formats]] for details.

**Server-Side Fix (Recommended):**

For consistency and proper RFC 7807 compliance, configure your server to return `ProblemDetails` JSON for authentication failures.

**Option A: Status Code Pages (Recommended)**

Add to your `Program.cs`:

```csharp
// Add problem details service
builder.Services.AddProblemDetails();

// After app.Build() but before app.Run()
app.UseStatusCodePages(async context =>
{
    var response = context.HttpContext.Response;

    if (response.StatusCode is 401 or 403 &&
        !response.HasStarted &&
        response.ContentLength == null)
    {
        var problemDetails = new ProblemDetails
        {
            Status = response.StatusCode,
            Title = response.StatusCode == 401 ? "Unauthorized" : "Forbidden",
            Type = response.StatusCode == 401
                ? "https://tools.ietf.org/html/rfc7235#section-3.1"
                : "https://tools.ietf.org/html/rfc7231#section-6.5.3"
        };

        response.ContentType = "application/problem+json";
        await response.WriteAsJsonAsync(problemDetails);
    }
});
```

**Option B: Custom JWT Bearer Events**

If using JWT authentication, configure the events:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // ... other config ...

        options.Events = new JwtBearerEvents
        {
            OnChallenge = async context =>
            {
                context.HandleResponse();
                context.Response.StatusCode = 401;
                context.Response.ContentType = "application/problem+json";

                var problemDetails = new ProblemDetails
                {
                    Status = 401,
                    Title = "Unauthorized",
                    Detail = context.ErrorDescription ?? "Authentication required",
                    Type = "https://tools.ietf.org/html/rfc7235#section-3.1"
                };

                await context.Response.WriteAsJsonAsync(problemDetails);
            },
            OnForbidden = async context =>
            {
                context.Response.StatusCode = 403;
                context.Response.ContentType = "application/problem+json";

                var problemDetails = new ProblemDetails
                {
                    Status = 403,
                    Title = "Forbidden",
                    Detail = "You don't have permission to access this resource",
                    Type = "https://tools.ietf.org/html/rfc7231#section-6.5.3"
                };

                await context.Response.WriteAsJsonAsync(problemDetails);
            }
        };
    });
```

**Verification:**

After implementing the fix:
1. Make an unauthenticated request to a protected endpoint
2. Verify the response has `Content-Type: application/problem+json`
3. Verify the response body contains valid ProblemDetails JSON
4. The client's `UnauthorizedContent` property should now work correctly

---

### 🏗️ Code Generation

#### 🚨 File Upload Returns 415 Unsupported Media Type

**Symptoms:**
- Client sends a file upload request but receives `415 Unsupported Media Type`
- This typically happens with `application/octet-stream` uploads

**Root Cause:**

The client may be sending the wrong `Content-Type` header. For `application/octet-stream` uploads, the request body must be the raw binary stream with the correct content type.

**Solution:**

Ensure your OpenAPI spec correctly defines the content type:

```yaml
requestBody:
  content:
    application/octet-stream:    # Raw binary stream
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

*No issues documented yet. Have one to add? [Open an issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)!*

---

## 💬 Frequently Asked Questions

### 📋 General

#### ❔ What .NET versions are supported?

The source generator targets `netstandard2.0` and works with any .NET SDK version. Generated code targets .NET 10+.

#### ❔ Why netstandard2.0?

Source generators must target `netstandard2.0` to work with all .NET SDK versions and IDE tooling.

---

### 📱 Client Generation

#### ❔ What's the difference between `TypedClient` and `EndpointPerOperation` modes?

| Mode | Description | Dependencies |
|------|-------------|--------------|
| `TypedClient` | Single HTTP client class with methods for each operation | None (built-in) |
| `EndpointPerOperation` | Separate endpoint classes per operation with result types | Requires `Atc.Rest.Client` |

Choose `EndpointPerOperation` when you need strongly-typed result handling with `IsOk`, `IsBadRequest`, etc.

---

### 🖥️ Server Generation

#### ❔ How do I customize the generated namespace?

Set the `namespace` property in your marker file:

```json
{
  "namespace": "MyCompany.MyApi.Contracts"
}
```

If not specified, the namespace is auto-detected from your project name.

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

## 🆘 Getting Help

- 📦 [GitHub Repository](https://github.com/atc-net/atc-rest-api-source-generator)
- 🐛 [Report an Issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)
- 📖 [Wiki Documentation](https://github.com/atc-net/atc-rest-api-source-generator/wiki)
- 📥 [NuGet Package](https://www.nuget.org/packages/Atc.Rest.Api.SourceGenerator)
