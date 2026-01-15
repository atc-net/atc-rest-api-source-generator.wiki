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

When the server returns plain text for 401/403 responses, the client creates a `ProblemDetails` object with:
- `Status` set to the HTTP status code (401 or 403)
- `Title` set to "Unauthorized" or "Forbidden"
- `Detail` containing the plain text message from the server
- RFC-compliant `Type` URI

```csharp
// This works even if the server returns plain text "Unauthorized"
var result = await endpoint.ExecuteAsync();
if (result.IsUnauthorized)
{
    var error = result.UnauthorizedContent; // Works! Returns ProblemDetails
    Console.WriteLine(error.Detail);         // "Unauthorized" (the plain text)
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

*No issues documented yet. Have one to add? [Open an issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)!*

---

### 📦 Dependencies & Configuration

*No issues documented yet. Have one to add? [Open an issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)!*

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

---

## 🆘 Getting Help

- 📦 [GitHub Repository](https://github.com/atc-net/atc-rest-api-source-generator)
- 🐛 [Report an Issue](https://github.com/atc-net/atc-rest-api-source-generator/issues)
- 📖 [Wiki Documentation](https://github.com/atc-net/atc-rest-api-source-generator/wiki)
- 📥 [NuGet Package](https://www.nuget.org/packages/Atc.Rest.Api.SourceGenerator)
