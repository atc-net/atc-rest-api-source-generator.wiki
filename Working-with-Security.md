# 🔒 Security Patterns Guide

This guide helps you choose the right security approach for your API based on common scenarios.

## 🤔 Which Approach Should I Use?

### ❓ Question 1: Do you need OAuth2 scopes?

**✅ Yes** -> Use Standard OpenAPI Security (OAuth2 with scopes)

OAuth2 scopes provide fine-grained permissions like `orders:read`, `orders:write`, `admin`. This is the standard approach used by most public APIs.

**❌ No** -> Continue to Question 2

### ❓ Question 2: Do you need role-based authorization?

**✅ Yes** -> Use ATC Extensions

Role-based authorization (admin, manager, user) integrates naturally with ASP.NET Core Identity and is simpler to configure than OAuth2 scopes.

**❌ No** -> Continue to Question 3

### ❓ Question 3: Do you just need "authenticated vs anonymous"?

**✅ Yes** -> Use Simple JWT Authentication

For simple "is the user logged in?" checks, document-level security with JWT is the easiest setup.

### 📊 Quick Decision Chart

| Scenario                      | Recommended Approach              |
|-------------------------------|-----------------------------------|
| 🌐 Public API with OAuth2     | Standard OpenAPI                  |
| 🏢 Internal API with Identity | ATC Extensions                    |
| 🔑 Simple JWT auth            | Standard OpenAPI (document-level) |
| 🔐 API Key for partners       | Standard OpenAPI                  |
| 🔀 Mixed roles + scopes       | Both (hybrid)                     |

---

## 📋 Common Scenarios

### 🔑 Simple JWT Authentication

**Use Case:** All endpoints require a valid JWT token, except health checks.

```yaml
openapi: 3.0.3
info:
  title: My API
  version: 1.0.0

# Default: all endpoints require JWT
security:
  - jwt: []

components:
  securitySchemes:
    jwt:
      type: http
      scheme: bearer
      bearerFormat: JWT

paths:
  # 🟢 Public health check
  /health:
    get:
      operationId: getHealth
      security: []  # Override: public
      responses:
        '200':
          description: OK

  # 🔒 Protected endpoints (inherit JWT)
  /users:
    get:
      operationId: listUsers
      responses:
        '200':
          description: OK
```

**⚙️ Generated Code:**

```csharp
// Health - public
health.MapGet("/", GetHealth).AllowAnonymous();

// Users - JWT required, no role: any authenticated caller gets in
users
    .MapGet("/", ListUsers)
    .RequireAuthorization(policy => policy
        .AddAuthenticationSchemes("Bearer")
        .RequireAuthenticatedUser());
```

`AddApiSecurityPolicies()` is generated too, even though there is no role, policy or scope to
register. It calls `services.AddAuthorization()`, so the `app.UseAuthorization()` issued by the
generated `Use{Project}ApiMiddleware()` always has its services available:

```csharp
public static IServiceCollection AddApiSecurityPolicies(this IServiceCollection services)
{
    services.AddAuthorization();

    return services;
}
```

**📝 Program.cs Setup:**

```csharp
// AddJwtBearer() registers its handler as "Bearer" (JwtBearerDefaults.AuthenticationScheme),
// which is the name the generated endpoints ask for - see "Authentication scheme names" below.
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://your-auth-server.com";
        options.Audience = "your-api";
    });

builder.Services.AddAuthorization();
```

#### 🚫 Returning 403 from an authenticated operation

An operation that only requires authentication can still declare `403 Forbidden`. The handler
decides it at the application level — "signed in, but not a known user", "not your resource" —
which needs no role, policy or scope in the spec:

```yaml
/whoami:
  get:
    operationId: getCurrentUser
    security:
      - BearerAuth: []
    responses:
      '200':
        description: OK
      '401':
        description: Not authenticated.
      '403':
        description: Not a known user.
```

This is standard REST and raises no diagnostic. `ATC_API_OPR022` only flags a `403` on an operation
with **no** effective security requirement — see [[Analyzer Rules]].

#### 🏷️ Authentication scheme names

ASP.NET Core only authenticates against a scheme that is **registered**, so the name the generated
endpoint passes to `.AddAuthenticationSchemes(...)` has to match one. The generator maps each
securityScheme onto a registered name like this:

| securityScheme                          | ASP.NET Core scheme name        |
|-----------------------------------------|---------------------------------|
| `x-authentication-scheme: <name>`       | `<name>`                        |
| `type: http`, `scheme: bearer`          | `"Bearer"` (what `AddJwtBearer()` and `AddMicrosoftIdentityWebApi()` register) |
| anything else (`apiKey`, `oauth2`, ...) | the securityScheme key          |

The securityScheme key (`BearerAuth`, `jwt`, `bearer_auth`, ...) is only a name inside the spec, so a
bearer scheme works with the default `AddJwtBearer()` whatever it is called. When the host registers
the handler under another name, say so on the securityScheme:

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      x-authentication-scheme: AzureAd   # matches AddJwtBearer("AzureAd", ...)
```

> ⚠️ **Upgrading:** earlier versions passed the securityScheme key itself — for example
> `.AddAuthenticationSchemes("bearer_auth")` — so a host that registered
> `AddJwtBearer("bearer_auth", ...)` to match must either switch to the default
> `AddJwtBearer(...)` or add `x-authentication-scheme: bearer_auth` to the securityScheme.
> Without one of the two, every request fails with *"No authentication handler is registered for
> the scheme 'Bearer'"*.

#### 🏷️ The ATC security extensions

Beside the standard `security` requirements, three `x-` extensions configure authorization on a path and an
operation; an operation's value wins over its path's. At the root they differ: `x-authentication-required` is the
default of every operation, while `x-authentication-schemes` and `x-authorize-roles` there are the **list of names
there are** - the ones a path or an operation may use - and require nothing of any endpoint. An operation without
roles of its own or on its path requires no role, whatever the root lists.

| Extension                       | Level                     | Type       | Effect                                                                                     |
|---------------------------------|---------------------------|------------|--------------------------------------------------------------------------------------------|
| `x-authentication-required`     | Root, path, operation     | `boolean`  | `true` adds `.RequireAuthorization()`; `false` makes the endpoint anonymous (`ATC_API_SEC005` / `SEC010` when roles or schemes are set as well). The root's value applies to every operation without one of its own or on its path |
| `x-authentication-schemes`      | Path, operation (root: the declared names) | `string[]` | The ASP.NET Core scheme names the endpoint accepts (`.AddAuthenticationSchemes(...)`); every name must be declared at the root (`ATC_API_SEC002` / `SEC004`, casing `SEC007` / `SEC009`). The root's list applies to no endpoint |
| `x-authorize-roles`             | Path, operation (root: the declared names) | `string[]` | The roles the caller needs (`.RequireRole(...)`); every role must be declared at the root (`ATC_API_SEC001` / `SEC003`, casing `SEC006` / `SEC008`). The root's list applies to no endpoint - to require a role everywhere, set it on each path |
| `x-authentication-scheme`       | A `securitySchemes` entry | `string`   | The registered scheme name a securityScheme maps to (the table above)                      |

The role-based example below uses the first and the third.

---

### 👥 Role-Based Authorization

**Use Case:** Different user roles have different permissions (admin, manager, user).

```yaml
openapi: 3.0.3
info:
  title: My API
  version: 1.0.0

# Define available roles - a declaration: no endpoint requires them from here
x-authorize-roles:
  - admin
  - manager
  - user

paths:
  # 🟢 Public
  /health:
    get:
      operationId: getHealth
      responses:
        '200':
          description: OK

  # 🔒 Any authenticated user
  /profile:
    x-authentication-required: true
    get:
      operationId: getProfile
      responses:
        '200':
          description: OK

  # 👔 Manager or Admin
  /reports:
    x-authentication-required: true
    x-authorize-roles:
      - manager
      - admin
    get:
      operationId: listReports
      responses:
        '200':
          description: OK

  # 🛡️ Admin only
  /admin/settings:
    x-authentication-required: true
    x-authorize-roles:
      - admin
    get:
      operationId: getAdminSettings
      responses:
        '200':
          description: OK
```

**⚙️ Generated Code:**

```csharp
// Public
health.MapGet("/", GetHealth);

// Any authenticated user
profile.MapGet("/", GetProfile).RequireAuthorization();

// Manager OR Admin
reports.MapGet("/", ListReports)
    .RequireAuthorization(policy => policy.RequireRole("manager", "admin"));

// Admin only
admin.MapGet("/", GetAdminSettings)
    .RequireAuthorization(policy => policy.RequireRole("admin"));
```

**🧩 Host wiring without a security scheme:** a specification that declares its access with these extensions alone
(no `components.securitySchemes`) is a secured API to the host wiring too: `Use{Project}ApiMiddleware()` adds
`UseAuthentication()` and `UseAuthorization()` - before a rate limiter that partitions by user - and the host registers
its authentication scheme itself (`AddAuthentication().AddJwtBearer(...)`, Microsoft.Identity.Web). A host that adds
the two itself turns them off: `app.UsePetStoreApiMiddleware(o => { o.UseAuthentication = false; o.UseAuthorization = false; })`,
and also `o.UseGlobalErrorHandler = false; o.UseStatusCodePages = false;` when it has its own error handler and
status code pages (see [Host wiring](Working-with-Error-Responses#host-wiring-addproblemdetails--usestatuscodepages)).

**🔀 Roles with a standard requirement:** roles on an operation whose security is a standard `security` requirement
are checked for a caller signed in by any of the requirement's schemes. With `security: [{bearer: []}, {apiKey: []}]`
at the root and `x-authorize-roles: [operator]` on an operation, the policy names both schemes, so an operator's API key
gets in as an operator's token does (and a viewer's key is a 403):

```csharp
.RequireAuthorization(policy => policy
    .RequireRole("operator")
    .AddAuthenticationSchemes("Bearer", "apiKey"))
```

`x-authentication-schemes` on the operation or path names other schemes instead.

**🪪 Roles from a JWT:** a role check asks `User.IsInRole`, which reads the identity's role claim type. Identity providers put roles in a `roles` claim. `AddJwtBearer` renames it to the role claim type only while `MapInboundClaims` is on (the default). If you turn it off, tell the handler where the roles are, or every role check answers 403:

```csharp
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.MapInboundClaims = false;
        options.TokenValidationParameters.RoleClaimType = "roles";
    });
```

Scopes need no such setting: the generated scope check reads `scope`, `scp` and the mapped `scp` claim type, whether a token sends them space-separated or as an array. Both are tested against real signed tokens in both modes.

---

### 🔐 OAuth2 with Scopes

**Use Case:** Fine-grained permissions for external API consumers.

```yaml
components:
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        authorizationCode:
          authorizationUrl: https://auth.example.com/authorize
          tokenUrl: https://auth.example.com/token
          scopes:
            "pets:read": Read access to pets
            "pets:write": Create and update pets
            "pets:delete": Delete pets
            "admin": Full admin access

paths:
  /pets:
    get:
      operationId: listPets
      security:
        - oauth2: [pets:read]
      responses:
        '200':
          description: OK

    post:
      operationId: createPet
      security:
        - oauth2: [pets:write]
      responses:
        '201':
          description: Created

  /pets/{id}:
    delete:
      operationId: deletePet
      # Requires BOTH scopes (AND logic)
      security:
        - oauth2: [pets:delete, admin]
      responses:
        '204':
          description: Deleted
```

**⚙️ Generated Policies:**

```csharp
public static class SecurityPolicies
{
    public const string Oauth2PetsRead = "oauth2:pets:read";
    public const string Oauth2PetsWrite = "oauth2:pets:write";
    public const string Oauth2PetsDeleteAndAdmin = "oauth2:pets:delete+admin";
}
```

**⚙️ Generated Code:** every operation requires its policy next to the authentication - a caller without the
scope gets a 403:

```csharp
pets
    .MapGet("/", ListPets)
    .RequireAuthorization(policy => policy
        .AddAuthenticationSchemes("oauth2")
        .RequireAuthenticatedUser())
    .RequireAuthorization(SecurityPolicies.Oauth2PetsRead);
```

`AddApiSecurityPolicies()` registers each policy. A scope is matched the way token handlers deliver it: one
claim per scope, or one space-separated claim (`scope`, `scp`, or the claim type Microsoft.Identity.Web maps
`scp` to), so a JWT with `"scope": "pets:read pets:write"` carries both.

#### 🔀 Alternatives (OR)

Several entries in `security` are alternatives - any one of them lets the caller in:

```yaml
  /pets/{id}:
    get:
      operationId: getPetById
      security:
        - api_key: []              # the key alone is enough
        - oauth2: [pets:read]      # or a token with the scope
```

The operation gets one policy for the whole set - `SecurityPolicies.ApiKeyOrOauth2PetsRead` (`"api_key|oauth2:pets:read"`) -
which asks each scheme itself whether it authenticated the caller:

```csharp
options.AddPolicy(SecurityPolicies.ApiKeyOrOauth2PetsRead, policy =>
    policy.RequireAssertion(async context =>
        await AuthenticatedWith(context, "api_key") ||
        (await AuthenticatedWith(context, "oauth2") && HasScope(context.User, "pets:read"))));
```

So a key holder is not asked for the scopes a token would need, and a token without the scope is a 403 even
though it is authenticated. A handler built on `AuthenticationHandler<T>` answers once per request, so the
extra question costs nothing.

---

### 🔑 API Key Authentication

**Use Case:** Server-to-server communication with API keys.

```yaml
components:
  securitySchemes:
    api_key:
      type: apiKey
      name: X-API-Key
      in: header
      description: API key for server-to-server calls

paths:
  /webhooks:
    post:
      operationId: receiveWebhook
      security:
        - api_key: []
      responses:
        '200':
          description: OK
```

**⚙️ Generated Code:**

```csharp
webhooks.MapPost("/", ReceiveWebhook)
    .RequireAuthorization(policy => policy
        .AddAuthenticationSchemes("api_key")
        .RequireAuthenticatedUser());
```

**🔌 The clients send the key** only to the operations whose security names the scheme: in C#
`.AddApiCredentials(c => c.ApiKeys["api_key"] = _ => new ValueTask<string?>(key))` on the client's `IHttpClientBuilder`
([Adding Authentication](Working-with-CSharp-Client#-adding-authentication)), in TypeScript `apiKeys: { api_key: key }`
([[Working with TypeScript Client]]).

---

## ✅ Best Practices

### 1️⃣ Define Security at the Right Level

| Scope              | When to Use                                |
|--------------------|--------------------------------------------|
| 📄 Document-level  | Most endpoints share same security         |
| 📁 Path-level      | Group of related operations share security |
| 🎯 Operation-level | Specific overrides needed                  |

### 2️⃣ Use Descriptive Scope Names

```yaml
# ❌ Bad: vague scopes
scopes:
  read: Read data
  write: Write data

# ✅ Good: resource-specific scopes
scopes:
  "users:read": Read user profiles
  "users:write": Create and update users
  "orders:read": Read order history
  "orders:write": Create and manage orders
```

### 3️⃣ Separate Read and Write Permissions

```yaml
paths:
  /orders:
    get:
      security:
        - oauth2: [orders:read]
    post:
      security:
        - oauth2: [orders:write]
    delete:
      security:
        - oauth2: [orders:delete, admin]  # Extra protection
```

### 4️⃣ Forms and antiforgery

An endpoint that binds a form (a file upload, an `application/x-www-form-urlencoded` body) is opted into antiforgery
validation by ASP.NET Core. The generated endpoints call `DisableAntiforgery()` by default: an API's callers
authenticate with a token in a header (bearer, API key), which a cross-site form cannot send, so there is no CSRF to
guard against. When browser clients authenticate with a **cookie**, a cross-site form post would carry it - set
`"useAntiforgery": true` in the `.atc-rest-api-server` marker and wire antiforgery in the host:

```csharp
builder.Services.AddAntiforgery();
// ...
app.UseAntiforgery();   // after UseAuthentication/UseAuthorization, before the endpoints
```

A form posted without a valid token is then answered with a 400 problem (`Invalid antiforgery token`).

---

## ⚠️ Anti-Patterns to Avoid

### ❌ Inconsistent Security Across Operations

```yaml
# ❌ Bad: GET requires auth but DELETE doesn't
paths:
  /orders/{id}:
    get:
      security:
        - jwt: []
    delete:
      # Missing security! Anyone can delete
      responses:
        '204':
          description: Deleted
```

### ❌ Forgetting Health Endpoints

```yaml
# ❌ Bad: health check requires auth (monitoring tools fail)
security:
  - jwt: []

paths:
  /health:
    get:
      # Inherits JWT - monitoring tools can't check health!
      responses:
        '200':
          description: OK

# ✅ Good: explicitly public
  /health:
    get:
      security: []  # Always public for monitoring
```

---

## 🚨 Error Response Format

The generator auto-adds 401 (Unauthorized) and 403 (Forbidden) responses to operations with security requirements. Like every other error, they are RFC 9457 `ProblemDetails` - see [[Working with Error Responses]] for the full contract.

> 💡 **Configurable Format**: If you're building a client for an external API that returns plain text or a custom error format, configure `errorResponseFormat` in your `.atc-rest-api-client` marker file. Options: `"ProblemDetails"` (default), `"PlainText"`, `"PlainTextOnly"`, or `"Custom"`. It applies to error statuses the specification declares no body for. See [Error Response Formats](Marker-Files#️-error-response-formats) for details.

### Automatic Handling with Atc.Rest.MinimalApi

When using the `Atc.Rest.MinimalApi` package (the default), the generated extensions wire everything up:

```csharp
// Program.cs - minimal setup
builder.Services.AddPetStoreApiServices();   // AddProblemDetails()
var app = builder.Build();
app.UsePetStoreApiMiddleware();  // UseGlobalErrorHandler() + UseStatusCodePages() + auth
app.MapPetStoreApiEndpoints();   // every endpoint
app.Run();
```

- The authentication handler's 401/403 (written before your endpoint runs, without a body) become ProblemDetails
  through `UseStatusCodePages()`.
- The handler factories `Unauthorized(string? message = null)` / `Forbidden(string? message = null)` write a
  ProblemDetails with the given `detail`. `Forbidden()` is a plain 403, not the authentication scheme's *forbid*
  (no cookie redirect to an access-denied page). When the scheme's behavior matters, express the rule as roles or
  policies in the spec, so `RequireAuthorization` forbids before the handler runs.
- Unhandled exceptions become ProblemDetails through the global error handler.

### Manual Configuration (without Atc.Rest.MinimalApi)

If not using the package, configure ASP.NET Core to return ProblemDetails:

```csharp
// Program.cs
builder.Services.AddProblemDetails();
var app = builder.Build();
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler();  // an unhandled exception is a 500 ProblemDetails, not an empty 500
}

app.UseStatusCodePages();       // before authentication and the endpoints
```

> Without the package nothing validates a request and no exception maps to a status (the ValidationFilter and the
> global error handler are the package's) - see *Working with Error Responses*, "Without Atc.Rest.MinimalApi".

### Client Error Handling

| Generation Mode | Error Handling |
|-----------------|----------------|
| TypedClient | Throws `ApiException` (an `HttpRequestException`) on 4xx/5xx: the status, the error body, the headers and a 429's `RetryAfter` |
| EndpointPerOperation | Depends on `errorResponseFormat` configuration (see below) |

**EndpointPerOperation error types by `errorResponseFormat`:**

| Format | 400 Type | Other Error Types |
|--------|----------|-------------------|
| `ProblemDetails` (default) | `ValidationProblemDetails` | `ProblemDetails` |
| `PlainText` | `ValidationProblemDetails` | `string` |
| `PlainTextOnly` | `string` | `string` |
| `Custom` | Custom model | Custom model |

These apply to the statuses the specification lists without a body. The 401/403 the client adds itself for a secured
operation (the framework writes them as a ProblemDetails) are `ProblemDetails` in every format except `Custom`.

**Default ProblemDetails example:**
```csharp
var result = await endpoint.ExecuteAsync();
if (result.IsUnauthorized)
{
    var error = result.UnauthorizedContent; // ProblemDetails
    Console.WriteLine(error.Title);         // "Unauthorized"
}
```

> 💡 **Plain Text & Null Body Fallback**: When using the default `ProblemDetails` format, all `ProblemDetails`-typed error responses (401, 403, 500, etc.) automatically handle servers that return plain text or no body at all. The `ProblemDetailsFactory` creates a proper `ProblemDetails` object with the plain text message in the `Detail` property, or a minimal `ProblemDetails` with just `Status` and `Title` when the response body is empty. This ensures content properties like `UnauthorizedContent` and `InternalServerErrorContent` always return a valid `ProblemDetails` object.

### ProblemDetails Format

**401 Unauthorized:**
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Unauthorized",
  "status": 401
}
```

**403 Forbidden:**
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden",
  "status": 403
}
```

> 💡 **Tip**: Use `useGlobalErrorHandler: "Enabled"` in `.atc-rest-api-server` to ensure ProblemDetails handling is always active, or rely on `"Auto"` (default) which enables it when `Atc.Rest.MinimalApi` is referenced.
