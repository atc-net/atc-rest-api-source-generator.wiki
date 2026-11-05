# 📁 Marker Files Reference

This page provides a complete reference for all marker file configuration options. Marker files are JSON files that control code generation behavior.

## 📖 Overview

| Marker File                                                                       | Purpose                                                            | Project     |
|-----------------------------------------------------------------------------------|--------------------------------------------------------------------|-------------|
| [`.atc-rest-api-server`](#️-server-contracts-atc-rest-api-server)                  | Server code generation (models, endpoints, handler-interfaces, DI) | Contracts   |
| [`.atc-rest-api-server-handlers`](#️-server-handlers-atc-rest-api-server-handlers) | Handler implementation scaffolds                                   | Domain      |
| [`.atc-rest-api-client`](#-client-contracts-atc-rest-api-client)                  | HTTP client generation                                             | Client apps |

### 🧩 Editor support and checks

Every marker file can name its JSON schema with `$schema` - the CLI writes it into the markers it creates:

| Marker file | `$schema` |
|---|---|
| `.atc-rest-api-server` | `https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-server.schema.json` |
| `.atc-rest-api-server-handlers` | `https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-server-handlers.schema.json` |
| `.atc-rest-api-client` | `https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-client.schema.json` |

> ℹ️ The schemas come with v3: until v3 is on `main`, these addresses find no schema, and the editor offers no
> completion. The build does not use them - a marker builds the same with or without `$schema`.

The schema lists every setting with its description and default, and every value a setting accepts, so the editor
completes them and underlines a misspelled one. An editor uses it only for a file it treats as JSON:

- name the marker with `.json` - `.atc-rest-api-server.json`, `.atc-rest-api-server-handlers.json`,
  `.atc-rest-api-client.json` (the build reads both names; change the `AdditionalFiles` item in the project file
  too), or
- in VS Code, associate the names with JSON: `"files.associations": { ".atc-rest-api-*": "json" }`.

The build checks the marker as well: a setting the generator does not have (`"clientSufix"`) or a value a setting
does not know (`"validateSpecificationStrategy": "Minimal"`) is reported as `ATC_API_GEN014`, naming the setting and
the value used instead (an unknown value gives the setting its default, as if it were left out) - the marker is read leniently (setting names and values ignoring case), so without the
warning a typo would change the generated code silently.

---

## 🖥️ Server Contracts (`.atc-rest-api-server`)

Configuration for server-side code generation including models, parameters, results, handlers, endpoints, and dependency injection.

### 📋 Base Options

| Property                                      | Type      | Default    | Description                                                                                      |
|-----------------------------------------------|-----------|------------|--------------------------------------------------------------------------------------------------|
| `generate`                                    | `boolean` | `true`     | Enable/disable code generation                                                                   |
| `validateSpecificationStrategy`               | `enum`    | `"Strict"` | OpenAPI specification validation level (see [Validation Strategies](#-validation-strategies))    |
| `suppressRules`                               | `string[]?` | `null`   | Rules about the specification this project switches off, e.g. `["ATC_API_NAM005"]` - an error is not switched off (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `ruleSeverities`                              | `object?`   | `null`   | The severity this project gives a rule about the specification, by its id, e.g. `{ "ATC_API_SCH022": "suggestion" }` - `default`, `none`, `silent`, `suggestion`, `warning` or `error`; an error keeps its severity. An `.editorconfig` severity does not reach these rules (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `includeDeprecated`                           | `boolean` | `false`    | Include deprecated operations and schemas in generated code; deprecated schemas and properties are `[Obsolete]` |
| `namespace`                                   | `string?` | `null`     | Custom namespace prefix (`null` = `info.title` when it is a valid C# name, else the specification file name - see [Namespace Resolution](#-namespace-resolution))                                 |
| `useServersBasePath`                          | `boolean` | `true`     | Extract base path from OpenAPI `servers[0].url` and prepend to routes (e.g., `/api/v1/accounts`) |
| `removeNamespaceGroupSeparatorInGlobalUsings` | `boolean` | `false`    | Remove blank lines between namespace groups in generated GlobalUsings.cs                         |
| `includePaths`                                | `string[]?` | `null`   | Glob patterns for paths to include. When set, only operations whose path matches at least one pattern are generated (e.g., `["/pets/**", "/users/**"]`) |
| `excludePaths`                                | `string[]?` | `null`   | Glob patterns for paths to exclude. Applied after `includePaths`; operations matching any pattern are removed (e.g., `["/internal/**"]`)               |
| `excludeFromCodeCoverage`                     | `boolean` | `false`    | Add `[ExcludeFromCodeCoverage]` alongside `[GeneratedCode]` on every generated type (see [Working with Code Coverage](Working-with-Code-Coverage))                        |
| `overlays`                                    | `string[]?` | `null`   | OpenAPI Overlay files (1.0 to 1.2) applied to the specification before validation and generation, in order; paths relative to the marker, each an AdditionalFiles item (see [Working with Overlays](Working-with-Overlays)) |

### 📁 Organization Options

| Property            | Type   | Default              | Description                                                                                                     |
|---------------------|--------|----------------------|-----------------------------------------------------------------------------------------------------------------|
| `subFolderStrategy` | `enum` | `"FirstPathSegment"` | Strategy for organizing generated types into sub-folders (see [Sub-Folder Strategies](#-sub-folder-strategies)) |

### 📦 Package Integration Options

| Property                 | Type   | Default  | Description                                                                                                                           |
|--------------------------|--------|----------|---------------------------------------------------------------------------------------------------------------------------------------|
| `useMinimalApiPackage`   | `enum` | `"Auto"` | Controls usage of `Atc.Rest.MinimalApi` package's `IEndpointDefinition` interface (see [Package Modes](#-package-modes))              |
| `useValidationFilter`    | `enum` | `"Auto"` | Add `ValidationFilter<T>` to endpoints with parameters. Requires `Atc.Rest.MinimalApi` package (see [Package Modes](#-package-modes)) |
| `useGlobalErrorHandler`  | `enum` | `"Auto"` | Generate `GlobalErrorHandlingMiddleware` setup code. Requires `Atc.Rest.MinimalApi` package (see [Package Modes](#-package-modes))    |

### 🔢 Versioning Options

| Property                              | Type      | Default                   | Description                                                                          |
|---------------------------------------|-----------|---------------------------|--------------------------------------------------------------------------------------|
| `versioningStrategy`                  | `enum`    | `"None"`                  | API versioning strategy (see [Versioning Strategies](#-versioning-strategies))       |
| `defaultApiVersion`                   | `string`  | `"1.0"`                   | Default API version when versioning is enabled. Format: `major.minor`                |
| `versionQueryParameterName`           | `string`  | `"api-version"`           | Query string parameter name (only used when `versioningStrategy` is `QueryString`)   |
| `versionHeaderName`                   | `string`  | `"X-Api-Version"`         | HTTP header name (only used when `versioningStrategy` is `Header`)                   |
| `versionRouteSegmentTemplate`         | `string`  | `"v{version:apiVersion}"` | Route segment template (only used when `versioningStrategy` is `UrlSegment`)         |
| `reportApiVersions`                   | `boolean` | `true`                    | Include `api-supported-versions` and `api-deprecated-versions` headers in responses  |
| `assumeDefaultVersionWhenUnspecified` | `boolean` | `true`                    | Use default version when client doesn't specify one (not applicable to `UrlSegment`) |

### ⚙️ Advanced Options

| Property                 | Type      | Default       | Description                                                                                                             |
|--------------------------|-----------|---------------|-------------------------------------------------------------------------------------------------------------------------|
| `generatePartialModels`  | `boolean` | `false`       | Generate models as `partial` records allowing extension in separate files                                               |
| `generateWebhooks`       | `boolean` | `true`        | Generate webhook handlers, parameters, results, and endpoints when OpenAPI spec contains webhooks                       |
| `webhookBasePath`        | `string`  | `"/webhooks"` | Base path for webhook endpoint registration                                                                             |
| `multiPartConfiguration` | `object?` | `null`        | Configuration for multi-part OpenAPI specification support (auto-discovery with `ErrorOnDuplicate` strategy by default) |
| `inlineParameterEnums`   | `enum`    | `"Enum"`      | How to generate an inline `enum` declared directly on a path/query/header parameter (see [Inline Parameter Enum Modes](#-inline-parameter-enum-modes)) |
| `useAntiforgery`         | `boolean` | `false`       | Whether the endpoints that bind a form (a file upload, a URL-encoded form) validate an antiforgery token. Off by default - they call `DisableAntiforgery()`, as an API's callers send a token in a header. Turn it on for browser clients that authenticate with a cookie; the host then calls `AddAntiforgery()` and `UseAntiforgery()` (see [Working with Security](Working-with-Security)) |
| `readEnumMemberNames`     | `boolean` | `false`       | Read a string enum in a JSON body by its C# member name too (`InProgress` for `in-progress`, in any casing when only one member has it); the value is still what is written. A listed value is read in any casing without it (see [Any casing on the way in](Working-with-OpenAPI#-any-casing-on-the-way-in)). For a rollout next to clients built on 2.x, which wrote the member name - see [Upgrading to v3](Upgrading-to-v3). Never a number, a number as text or a list of names |
| `extensibleEnums`         | `boolean` | `false`       | Generate the string enums as extensible enums, as the clients do: a value the specification does not list reaches the handler with `IsKnown` false instead of a `400`, and a response can carry one - see [Working with Extensible Enums](Working-with-Extensible-Enums#opting-a-server-in). Integer enums stay C# enums |
| `apiName`                 | `string?` | `null`        | The API's name in the generated host methods: `Add{apiName}ApiServices()`, `Use{apiName}ApiMiddleware()`, `Map{apiName}ApiEndpoints()`, `Map{apiName}Webhooks()`, `Add{apiName}OpenIdConnectAuthentication()`. Without it, the namespace's last segment that names the API: a trailing `Contracts`, `Api` or `Server` is skipped (`Contoso.IoT.Nexus.Api.Contracts` gives `AddNexusApiServices()`), and a trailing "Api" is taken off (`"FleetApi"` gives `AddFleetApiServices()`) |

### 🏥 Health Check Options

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `healthChecks.enabled` | `bool` | `false` | Generate health check endpoints (`/health`, `/health/live`, `/health/ready`) |
| `healthChecks.path` | `string` | `"/health"` | Base path for health check endpoints |
| `healthChecks.includeLiveness` | `bool` | `true` | Generate `/health/live` liveness probe endpoint |
| `healthChecks.includeReadiness` | `bool` | `true` | Generate `/health/ready` readiness probe endpoint |
| `healthChecks.security` | `string` | `"none"` | `"none"` = open, `"apiKey"` = require API key via query or header |
| `healthChecks.apiKeyQueryParameterName` | `string` | none | A query parameter the API key may also be sent in (when security = `"apiKey"`), for a probe that cannot send a header. Without it the key is read from the header only - a key in a URL ends up in access logs. The key is compared in constant time |
| `healthChecks.apiKeyHeaderName` | `string` | `"X-Health-Api-Key"` | Header name for API key (when security = `"apiKey"`) |

> 💡 When security is `"apiKey"`, the API key value is read from `IConfiguration["HealthChecks:ApiKey"]` at runtime. If empty, the filter passes through (no security — easy local dev).

### 📝 Example

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-server.schema.json",
  "generate": true,
  "validateSpecificationStrategy": "Standard",
  "includeDeprecated": false,
  "useServersBasePath": true,
  "subFolderStrategy": "FirstPathSegment",
  "useMinimalApiPackage": "Auto",
  "useValidationFilter": "Auto",
  "versioningStrategy": "QueryString",
  "defaultApiVersion": "1.0",
  "reportApiVersions": true,
  "assumeDefaultVersionWhenUnspecified": true
}
```

> 💡 **Tip**: When `useServersBasePath` is `true` and your OpenAPI spec has `servers: [{url: "/api/v1"}]`, endpoints will be registered at `/api/v1/pets` instead of `/pets`.

> 🧪 **Tip**: Set `excludeFromCodeCoverage: true` to keep generated models, endpoints, and DI extensions out of your coverage reports. See [[Working with Code Coverage]].

---

## 🛠️ Server Handlers (`.atc-rest-api-server-handlers`)

Configuration for server domain handler scaffold generation. Creates stub implementations for handler interfaces.

### 📋 Base Options

| Property                        | Type      | Default    | Description                                                                                   |
|---------------------------------|-----------|------------|-----------------------------------------------------------------------------------------------|
| `generate`                      | `boolean` | `true`     | Enable/disable handler scaffold generation                                                    |
| `validateSpecificationStrategy` | `enum`    | `"Strict"` | OpenAPI specification validation level (see [Validation Strategies](#-validation-strategies)) |
| `suppressRules`                               | `string[]?` | `null`   | Rules about the specification this project switches off, e.g. `["ATC_API_NAM005"]` - an error is not switched off (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `ruleSeverities`                              | `object?`   | `null`   | The severity this project gives a rule about the specification, by its id, e.g. `{ "ATC_API_SCH022": "suggestion" }` - `default`, `none`, `silent`, `suggestion`, `warning` or `error`; an error keeps its severity. An `.editorconfig` severity does not reach these rules (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `includeDeprecated`             | `boolean` | `false`    | Include deprecated operations in generated handlers                                           |
| `includePaths`                  | `string[]?` | `null`   | Glob patterns for paths to scaffold - give the handlers project the same filter as its server marker, so no scaffold implements a handler interface the server does not generate |
| `excludePaths`                  | `string[]?` | `null`   | Glob patterns for paths to leave out; applied after `includePaths`                            |
| `namespace`                     | `string?` | `null`     | Custom namespace prefix for handler implementations (`null` = auto-detect from project name)  |
| `contractsNamespace`            | `string?` | `null`     | Explicit namespace of the contracts project containing generated handlers/parameters/results. Default `null` auto-discovers the contracts namespace by matching the Domain project's directory name to its `<Name>.Contracts` sibling (e.g. `Foo.Api.Domain` → `Foo.Api.Contracts`). Required in monorepos with multiple `Api.Contracts` siblings when the directory-name convention isn't followed — otherwise the generator emits `ATC_API_GEN011` and refuses to generate. |
| `removeNamespaceGroupSeparatorInGlobalUsings` | `boolean` | `false` | Remove blank lines between namespace groups in generated GlobalUsings.cs              |
| `excludeFromCodeCoverage`       | `boolean` | `false`    | Add `[ExcludeFromCodeCoverage]` alongside `[GeneratedCode]` on the generated DI registration (handler scaffolds are never attributed, see [Working with Code Coverage](Working-with-Code-Coverage)) |
| `overlays`                                    | `string[]?` | `null`   | OpenAPI Overlay files (1.0 to 1.2) applied to the specification before validation and generation, in order; paths relative to the marker, each an AdditionalFiles item (see [Working with Overlays](Working-with-Overlays)) |

### 📁 Handler Options

| Property                 | Type     | Default                   | Description                                                                                              |
|--------------------------|----------|---------------------------|----------------------------------------------------------------------------------------------------------|
| `generateHandlersOutput` | `string` | `"ApiHandlers"`           | Output folder for generated handler files, relative to the marker file location                          |
| `subFolderStrategy`      | `enum`   | `"None"`                  | Strategy for organizing handlers into sub-folders (see [Sub-Folder Strategies](#-sub-folder-strategies)) |
| `handlerSuffix`          | `string` | `"Handler"`               | Suffix for handler class names (e.g., `ListPets` + `Handler` = `ListPetsHandler`)                        |
| `stubImplementation`     | `enum`   | `"throw-not-implemented"` | Type of stub implementation to generate (see [Stub Implementation Types](#️-stub-implementation-types))   |
| `injectLogger`           | `bool`   | `false`                   | When `true`, generated handlers include an `ILogger<T>` constructor parameter and private readonly field |
| `maxLineLength`          | `int`    | `80`                      | Max line length for formatting. Match `dotnet_diagnostic.ATC201.max_line_length` in `.editorconfig` |
| `injectTracing`          | `bool`   | `false`                   | When `true`, handlers include `ActivitySource` for OpenTelemetry-compatible distributed tracing |

### 📝 Example

```json
{
  "generate": true,
  "validateSpecificationStrategy": "Standard",
  "generateHandlersOutput": "Handlers",
  "subFolderStrategy": "FirstPathSegment",
  "handlerSuffix": "Handler",
  "stubImplementation": "throw-not-implemented",
  "injectLogger": true
}
```

> 💡 **Tip**: When your Domain and Contracts projects have different namespaces (e.g., Domain is `MyApp.Api.Domain` but Contracts is `Contoso.IoT.Api.Contracts`), the generator auto-discovers the contracts namespace by looking for a sibling whose directory name matches the Domain's name with `.Domain` replaced by `.Contracts`. If your projects don't follow that convention — or if your monorepo has multiple `Api.Contracts` siblings — set `contractsNamespace` explicitly:
>
> ```json
> {
>   "namespace": "MyApp.Api.Domain",
>   "contractsNamespace": "Contoso.IoT.Api.Contracts",
>   "subFolderStrategy": "FirstPathSegment"
> }
> ```
>
> In monorepos with two or more `*.Api.Contracts` projects side-by-side (e.g. `Foo.Api.Contracts` + `Bar.Api.Contracts`), make sure each Domain project's directory name pairs with its Contracts sibling (`Foo.Api.Domain` ↔ `Foo.Api.Contracts`, `Bar.Api.Domain` ↔ `Bar.Api.Contracts`). If the convention can't be followed, set `contractsNamespace` explicitly — otherwise the generator emits `ATC_API_GEN011` and refuses to generate rather than silently picking the wrong sibling.

> 🧪 **Tip**: Set `excludeFromCodeCoverage: true` to keep the generated DI registration out of your coverage reports. Handler scaffolds are never attributed either way — they're your code to test. See [[Working with Code Coverage]].

### 💾 When the Scaffolds Are Written

The scaffolds are written by the source generator itself, so they arrive whenever the generator runs - on a build, and in the IDE when you save the specification (Visual Studio and Rider run source generators on a save): add an operation, save, and its `{Operation}Handler.cs` is there, without a build. The generator writes three kinds of file into the project:

- **A handler scaffold** for an operation without a handler - only when the file is not there. A file is never overwritten, and one you delete comes back the next time the generator runs for a changed specification (or on a rebuild).
- **The `ExecuteAsync` signature** of a handler you have written, when the operation's parameters or results change - the body and everything else stay as they are.
- **`GlobalUsings.cs`**, with the namespaces the handlers need - your own usings stay.

How it stays safe:

- **Nothing is written for a specification with errors** - a half-typed operation does not leave a stray `GetPeHandler.cs` behind.
- **One file, one writer.** The IDE, a build and a build per target framework run the generator at the same time: a file is written next to its place and moved in, so no host reads half a file, and the scaffold written first stays. A file that already has the content is not written again.
- **A CI build writes nothing into the working copy.** The package sets `AtcRestApiScaffoldHandlers` to `false` when `ContinuousIntegrationBuild`, `CI`, `TF_BUILD` or `GITHUB_ACTIONS` is `true`: the scaffold of a handler that is missing is still part of the build (it answers 501), and [`ATC_API_GEN024`](Analyzer-Rules#️-generation-rules-gen) says which handler was never committed - an error where warnings are errors. Set the property yourself to decide either way:

  ```xml
  <PropertyGroup>
    <!-- never write the scaffolds, also locally -->
    <AtcRestApiScaffoldHandlers>false</AtcRestApiScaffoldHandlers>
  </PropertyGroup>
  ```

- **The contracts namespace is a declared input.** The package adds the `.atc-rest-api-server` marker of the sibling projects to the domain project's AdditionalFiles (tagged, so the server is not generated there too): a change to it regenerates the domain project. A project that references the generator as a project, not as a package, imports `build/Atc.Rest.Api.SourceGenerator.props` and `.targets` itself, as the samples do - without them the sibling marker is read from disk.

---

## 📱 Client Contracts (`.atc-rest-api-client`)

Configuration for client-side code generation including HTTP client and models.

### 📋 Base Options

| Property                                      | Type      | Default    | Description                                                                                                 |
|-----------------------------------------------|-----------|------------|-------------------------------------------------------------------------------------------------------------|
| `generate`                                    | `boolean` | `true`     | Enable/disable code generation                                                                              |
| `validateSpecificationStrategy`               | `enum`    | `"Strict"` | OpenAPI specification validation level (see [Validation Strategies](#-validation-strategies))               |
| `suppressRules`                               | `string[]?` | `null`   | Rules about the specification this project switches off, e.g. `["ATC_API_NAM005"]` - an error is not switched off (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `ruleSeverities`                              | `object?`   | `null`   | The severity this project gives a rule about the specification, by its id, e.g. `{ "ATC_API_SCH022": "suggestion" }` - `default`, `none`, `silent`, `suggestion`, `warning` or `error`; an error keeps its severity. An `.editorconfig` severity does not reach these rules (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `includeDeprecated`                           | `boolean` | `false`    | Include deprecated operations and schemas in generated code; deprecated operations, parameters, schemas and properties are `[Obsolete]` |
| `namespace`                                   | `string?` | `null`     | Custom namespace prefix (`null` = `info.title` when it is a valid C# name, else the specification file name - see [Namespace Resolution](#-namespace-resolution))                                            |
| `useServersBasePath`                          | `boolean` | `true`     | Extract base path from OpenAPI `servers[0].url` and prepend to HTTP request URLs (e.g., `/api/v1/accounts`) |
| `removeNamespaceGroupSeparatorInGlobalUsings` | `boolean` | `false`    | Remove blank lines between namespace groups in generated GlobalUsings.cs                                    |
| `includePaths`                                | `string[]?` | `null`   | Glob patterns for paths to include. When set, only operations whose path matches at least one pattern are generated (e.g., `["/pets/**", "/users/**"]`)     |
| `excludePaths`                                | `string[]?` | `null`   | Glob patterns for paths to exclude. Applied after `includePaths`; operations matching any pattern are removed (e.g., `["/internal/**"]`)                     |
| `excludeFromCodeCoverage`                     | `boolean` | `false`    | Add `[ExcludeFromCodeCoverage]` alongside `[GeneratedCode]` on every generated type (see [Working with Code Coverage](Working-with-Code-Coverage))                        |
| `overlays`                                    | `string[]?` | `null`   | OpenAPI Overlay files (1.0 to 1.2) applied to the specification before validation and generation, in order; paths relative to the marker, each an AdditionalFiles item (see [Working with Overlays](Working-with-Overlays)) |

### 📱 Client Options

| Property                       | Type      | Default            | Description                                                                                                                                       |
|--------------------------------|-----------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `generationMode`               | `enum`    | `"TypedClient"`    | Client generation mode (see [Generation Modes](#-generation-modes))                                                                               |
| `clientGranularity`            | `enum`    | `"PerArea"`        | How many client classes to generate (see [Client Granularity](#-client-granularity))                                                              |
| `clientName`                   | `string?` | `null`             | Explicit client type name, used **verbatim** — `clientSuffix` is not appended (see [Client Granularity](#-client-granularity))                    |
| `clientSuffix`                 | `string`  | `"Client"`         | HTTP client class name suffix (e.g., `PetStore` + `Client` = `PetStoreClient`). Ignored when `clientName` is set                                  |
| `httpClientName`               | `string?` | `null`             | HTTP client name for `IHttpClientFactory` (see [HTTP Client Name Resolution](#-http-client-name-resolution))                                      |
| `typedClientResultStyle`       | `enum`    | `"Throw"`          | `Throw` raises `HttpRequestException` on a non-success status; `Result` returns an `EndpointResponse` envelope instead (see [Working with C# Client](Working-with-CSharp-Client#-returning-results-instead-of-throwing-typedclientresultstyle))  |
| `transportFailure`             | `enum`    | `"Throw"`          | EndpointPerOperation: `Result` answers a request that got no answer (connection failed, a timeout you did not ask for, a resilience rejection) with the operation's result - `IsTransportFailure`, a 503 whose problem has no text of its own - instead of throwing; your own cancellation still throws (see [Server unreachable as a result](Working-with-CSharp-Client#server-unreachable-as-a-result-transportfailure)) |
| `generateOAuthTokenManagement` | `boolean` | `true`             | Generate OAuth2 token provider, handler, and DI extensions when OpenAPI spec contains OAuth2 security                                             |
| `generatePartialModels`        | `boolean` | `false`            | Generate models as `partial` records allowing extension in separate files                                                                         |
| `strictRequiredProperties`     | `boolean` | `false`            | Enforce the spec's `required` properties when reading JSON: they get `[JsonRequired]`, so a response that leaves one out fails with a `JsonException` naming it (off: a `null` / `0` in a non-nullable property). Off by default - third-party specs often mark properties required that the API sometimes omits |
| `preferXml`                    | `boolean` | `false`            | For an operation that offers its body as JSON **and** XML: ask for XML first (`Accept: application/xml, application/problem+xml;q=0.9, application/problem+json;q=0.8`) and send such a request body as XML. Off: JSON first. Either way the response is read by its `Content-Type` (see [Working with XML](Working-with-XML)) |
| `extensibleEnums`              | `boolean` | `true`             | Generate string enums as extensible enums: a `readonly record struct` over the wire value with the listed values as members (`DeviceStatus.Online`), `Names` constants for a `switch` and `KnownValues`. A value the specification does not list is kept with `IsKnown` false instead of failing the response. `false` gives C# enums (an unknown value throws a `JsonException`). Integer enums and servers always use C# enums (see [Working with Extensible Enums](Working-with-Extensible-Enums)) |
| `readEnumMemberNames`          | `boolean` | `false`            | Read a string enum in a response by its C# member name too (`InProgress` for `in-progress`, in any casing when only one member has it); the value is still what is written. For a server still on 2.x, which wrote the member name. Every enum - extensible or not - already takes a listed value in any casing (`Rtsp` for `rtsp`); the key adds the member name |
| `errorResponseFormat`          | `enum`    | `"ProblemDetails"` | Error body expected for error statuses the spec declares **no** body for (see [Error Response Formats](#️-error-response-formats)). Only applies to `EndpointPerOperation` mode |
| `customErrorResponseModel`     | `object?` | `null`             | Custom error response model definition. Required when `errorResponseFormat` is `"Custom"`                                                         |
| `multiPartConfiguration`       | `object?` | `null`             | Configuration for multi-part OpenAPI specification support                                                                                        |

### 📝 Example

```json
{
  "generate": true,
  "validateSpecificationStrategy": "Standard",
  "useServersBasePath": true,
  "generationMode": "TypedClient",
  "clientSuffix": "Client",
  "generateOAuthTokenManagement": true
}
```

> 💡 **Tip**: When `useServersBasePath` is `true`, the generated HTTP client will use URLs like `/api/v1/pets` (matching the server). Set to `false` if your HTTP client base address already includes the path prefix.

> 📱 **Tip**: To generate a single client for the whole specification instead of one per path area, set `"clientGranularity": "Single"` and optionally name it with `"clientName"`. See [Client Granularity](#-client-granularity).

> 🧪 **Tip**: Set `excludeFromCodeCoverage: true` to keep the generated client, models, and DI extensions out of your coverage reports. See [[Working with Code Coverage]].

---

## 📚 Enum Value Reference

### ✅ Validation Strategies

| Value        | Description                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `"None"`     | Only the checks the generated code depends on (references that resolve, path templates, bindable parameters, writable types). Use for quick prototyping or legacy specifications |
| `"Standard"` | `None` plus the OpenAPI reader's errors and warnings, and the rules of the features in use (rate limits, retries, streaming, discriminators); a missing `operationId` is a warning |
| `"Strict"`   | **(Default)** `Standard` plus the style and completeness rules for naming, security, schemas, operations, servers and webhooks - see [[Analyzer Rules]] for each rule and the strategy it runs under |

### 📁 Sub-Folder Strategies

| Value                | Description                                                                                       |
|----------------------|---------------------------------------------------------------------------------------------------|
| `"None"`             | No sub-folders - all types in root folder                                                         |
| `"FirstPathSegment"` | **(Default for server contracts)** Group by first URL path segment (e.g., `/pets/{id}` → `Pets/`) |
| `"OpenApiTag"`       | Group by OpenAPI operation tag                                                                    |

### 🔢 Inline Parameter Enum Modes

Controls how an inline `enum` declared directly on a path/query/header parameter (i.e. `type: string, enum: [...]` with no `$ref`) is generated. Server contracts only.

| Value      | Description                                                                                                                              |
|------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `"Enum"`   | **(Default)** Generate a named C# enum type for the parameter (type-safe contract)                                                       |
| `"String"` | Generate the parameter as a plain `string` (pre-`1.0.252` behavior). Use this to keep existing handlers/services written against the old string shape compiling |

> 💡 **Tip**: `inlineParameterEnums: "String"` is an escape hatch for the source-breaking change introduced in `1.0.252`. New projects should keep the default `"Enum"` for stronger typing.

### 📦 Package Modes

| Value        | Description                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------|
| `"Auto"`     | **(Default)** Auto-detect package reference. If `Atc.Rest.MinimalApi` is referenced, use package features |
| `"Enabled"`  | Force use of package features. Reports an error if package is not referenced                              |
| `"Disabled"` | Never use package features (legacy behavior)                                                              |

### 🔢 Versioning Strategies

| Value           | Description                                                                                               |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| `"None"`        | **(Default)** No API versioning - endpoints are not versioned                                             |
| `"QueryString"` | Version via query parameter (e.g., `/pets?api-version=1.0`). Most common approach, works with all clients |
| `"UrlSegment"`  | Version in URL path (e.g., `/v1/pets`). Always requires explicit version                                  |
| `"Header"`      | Version via HTTP header (e.g., `X-Api-Version: 1.0`). Keeps URLs clean                                    |

### 📱 Generation Modes

| Value                    | Description                                                                                             |
|--------------------------|---------------------------------------------------------------------------------------------------------|
| `"TypedClient"`          | **(Default)** Single HTTP client class with methods for each operation. No additional packages required |
| `"EndpointPerOperation"` | Separate endpoint classes per operation. Requires `Atc.Rest.Client` NuGet package                       |

### ⚠️ Error Response Formats

Controls the error body the client expects for error statuses whose response declares **no** `content` in the
specification. Only applies to `EndpointPerOperation` generation mode.

Since 3.0 a **declared** error body always wins, in every format: a schema named `ProblemDetails` /
`ValidationProblemDetails` maps to the built-in types, any other schema to that model, a `type: string` to `string` -
under any `+json` or `text/*` media type. See [[Working with Error Responses]].

| Value              | Description                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------|
| `"ProblemDetails"` | **(Default)** RFC 9457 ProblemDetails - what an API generated by this project writes. Uses `ProblemDetails` for errors and `ValidationProblemDetails` for 400 |
| `"PlainText"`      | Plain text error messages. Uses `string` for errors, but `ValidationProblemDetails` for 400 Bad Request                  |
| `"PlainTextOnly"`  | Plain text error messages for all responses including 400. Uses `string` for all error responses                         |
| `"Custom"`         | Custom error response model defined in `customErrorResponseModel` config. Requires `customErrorResponseModel` to be set  |

The format applies to the error statuses the specification lists without a body. A status the client **adds by itself** (400/404/500/504 and, for secured or rate-limited operations,
401/403/429 - because the framework writes those as a ProblemDetails) is read as `ProblemDetails`
(`ValidationProblemDetails` for 400) in every format except `Custom`, which reads it as the custom model.

> ⚠️ `Custom` assumes every undeclared error body **is** your model: a body of another shape (a ProblemDetails, a
> proxy's page) fills only the properties it shares with the model and leaves the rest `null`, without an exception.
> See [[Working with Error Responses]] for what each accessor does with an unexpected body.

**Example with PlainText:**

```json
{
  "generationMode": "EndpointPerOperation",
  "errorResponseFormat": "PlainText"
}
```

**Example with Custom error model:**

```json
{
  "generationMode": "EndpointPerOperation",
  "errorResponseFormat": "Custom",
  "customErrorResponseModel": {
    "name": "ApiError",
    "description": "Custom error response from the external API",
    "schema": {
      "code": { "dataType": "string?", "description": "Error code" },
      "message": { "dataType": "string?", "description": "Error message" }
    }
  }
}
```

#### When the spec declares its own `ProblemDetails`

In `EndpointPerOperation` mode the generator always emits its own `ProblemDetails` and `ValidationProblemDetails` into `{project}.Generated`. A schema in the specification with either of those names is **skipped**. When it is RFC 9457's shape - only `type`, `title`, `detail`, `instance` (strings), `status` (an integer), and `errors` on a `ValidationProblemDetails` - the built-in type holds all of it and nothing is reported (the shape *Upgrading to v3* recommends declaring). A schema with a property of its own (`code`, `traceId`) or a field of another type is reported as `ATC_API_SCH021`, because that part is dropped.

```yaml
components:
  schemas:
    ProblemDetails:      # ignored in EndpointPerOperation mode — ATC_API_SCH021 (code is dropped)
      type: object
      properties:
        title: { type: string }
        code: { type: string }
```

If the specification is a third party's and cannot be edited, suppress the rule in the consuming project:

```xml
<PropertyGroup>
  <!-- Third-party spec declares ProblemDetails; the built-in type is used instead. -->
  <NoWarn>$(NoWarn);ATC_API_SCH021</NoWarn>
</PropertyGroup>
```

> ⚠️ Projects that build with `TreatWarningsAsErrors` will fail on upgrade until the rule is suppressed or the schema is renamed.

> ℹ️ `TypedClient` mode has no built-in `ProblemDetails`, so a spec-declared one is generated and used there. Switching mode is the alternative to suppressing the rule.

> ℹ️ The **server** (`.atc-rest-api-server`) never generates a spec schema named `ProblemDetails` or `ValidationProblemDetails` either: since 3.0 the handler factories bind those names to `Microsoft.AspNetCore.Mvc`. No diagnostic is reported there - the wire format is the same RFC 9457 shape.

### 📱 Client Granularity

The `clientGranularity` property controls **how many client classes** are generated and how the generated types are laid out in namespaces.

| Value              | Description                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------|
| `"PerArea"`        | **(Default)** One client per top-level path area (e.g., `/pets/**` → `PetsClient`)            |
| `"Single"`         | One client for the entire specification, with all generated types flattened                   |

**Namespace layout:**

| Type              | `PerArea` (default)               | `Single`                     |
|-------------------|-----------------------------------|------------------------------|
| Client            | `{root}.Generated.{Area}.Client`  | `{root}.Generated`           |
| Parameter records | `{root}.Generated.{Area}.Client`  | `{root}.Generated`           |
| Models            | `{root}.Generated.{Area}.Models`  | `{root}.Generated.Models`    |

A model used by more than one area, by a SignalR hub (`x-signalr-hubs`), by a webhook only, or by no operation at all (a component schema kept for events or messages) is generated once in `{root}.Generated.Models`, together with every schema it refers to. The server lays out its models the same way.

**The namespace follows the uses.** Adding or removing a use can move a model: an operation in a second area moves it from `{root}.Generated.{Area}.Models` to `{root}.Generated.Models`, and taking an event out of a hub leaves its payload with the operations of one area, which moves it to that area's namespace. Nothing about the model itself changes, only its namespace - code that names it needs the other `using`. A project that imports both its areas' `Models` namespaces and `{root}.Generated.Models` is not affected.

**Client type naming:**

| `clientName` | `clientSuffix` | Resulting type name                                        |
|--------------|----------------|------------------------------------------------------------|
| `null`       | `"Client"`     | Derived from the namespace/area, then suffix appended       |
| `"MyApi"`    | *(any)*        | `MyApi` — used **verbatim**, suffix **not** appended        |

When `clientName` is omitted, the name is derived from the namespace (or area) and a trailing segment equal to the suffix is dropped first — so a namespace ending in `.Client` produces `PetStoreClient`, never `ClientClient`.

```json
{
  "generationMode": "TypedClient",
  "clientGranularity": "Single",
  "clientName": "ElOverblikThirdPartyApiClient"
}
```

> ⚠️ **Note**: `Single` removes the per-area namespaces that keep otherwise-identical type names apart. If two operations or schemas would collide, generation stops with [`ATC_API_CLT001` / `ATC_API_CLT002`](Analyzer-Rules#-client-rules-clt) rather than failing later with an opaque `CS0101`. Either rename the conflicting items in the specification or stay on `PerArea`.

### 🧭 Namespace Resolution

The root namespace for generated code resolves through a three-rule precedence chain - the same for the server contracts, the handlers and the client, so projects generated from one specification agree without a marker saying so:

| # | Rule                          | Condition                                                          |
|---|-------------------------------|--------------------------------------------------------------------|
| 1 | `namespace` in the marker file | Used when set                                                      |
| 2 | OpenAPI `info.title`           | Used **only** when it is already a valid C# identifier             |
| 3 | The specification file's name  | Fallback: `PetStore.yaml` is `PetStore`; a name that is no identifier is made one (`billing-api.yaml` is `BillingApi`) |

Rule 2 is deliberately strict: titles are used as-is, with no sanitising and no casing changes. A title such as `Eloverblik.Api.ThirdPartyApi` is used directly - so a file named `api-1.yaml` never gets to name anything - while `My API (v2)` falls through to the file name. API versioning comes solely from `info.version`, never from the file name.

A marker `namespace` that is no C# namespace is written as one (`Contoso Api` is `ContosoApi`), and [`ATC_API_GEN022`](Analyzer-Rules#️-generation-rules-gen) says which namespace the code is in.

> 💡 **Tip**: If `info.title` already matches the namespace you want, you can omit `namespace` from the marker file entirely and let rule 2 resolve it.

### 🔗 HTTP Client Name Resolution

The `httpClientName` property controls the name used with `IHttpClientFactory`. The resolution follows these rules:

| Config Value | Project Namespace | Resolved Name |
|--------------|-------------------|---------------|
| `null` (default) | `NexusSample.ApiClient` | `NexusSample-ApiClient` |
| `null` (default) | `Contoso.IoT.Nexus.ApiClient` | `Contoso-IoT-Nexus-ApiClient` |
| `null` (default) | `PetStore.Client` | `PetStore-Client-ApiClient` |
| `null` (default) | `MyApiClient` | `My-ApiClient` |
| `"Custom"` (simple) | `NexusSample.ApiClient` | `NexusSample-Custom` |
| `"My.Full-Name"` (full) | any | `My.Full-Name` |

**Resolution logic:**

1. **Default (null)**: Strips `.ApiClient` or `ApiClient` suffix, replaces dots with dashes, appends `-ApiClient`
2. **Simple name** (no `.` or `-`): Strips suffix, replaces dots with dashes, appends `-{configuredName}`
3. **Full name** (contains `.` or `-`): Uses the configured value as-is

> 💡 **Tip**: In `EndpointPerOperation` mode, the resolved name is generated as a typed constant `Constants.HttpClientName` in the `{namespace}.Generated` namespace. Use it for type-safe DI wiring:
> ```csharp
> services.AddHttpClient(NexusSample.ApiClient.Generated.Constants.HttpClientName, client =>
> {
>     client.BaseAddress = new Uri("https://api.example.com");
> });
> ```

### 🛠️ Stub Implementation Types

| Value                     | Description                                                                   |
|---------------------------|-------------------------------------------------------------------------------|
| `"throw-not-implemented"` | **(Default)** Generates `throw new NotImplementedException()` in handler body |
| `"error-501"`             | Returns a 501 Not Implemented result using the generated result factory       |
| `"default-value"`         | Returns a default value for the result type                                   |

---

## 💡 Tips

- Use `validateSpecificationStrategy: "Standard"` during development for faster feedback, and `"Strict"` in CI/CD pipelines
- Set `includeDeprecated: true` when maintaining backward compatibility with older API versions
- Use `subFolderStrategy: "FirstPathSegment"` for REST APIs organized by resource, or `"OpenApiTag"` for APIs organized by domain
- Enable `generatePartialModels` when you need to add interfaces via `x-implements` or extend models
- Set `removeNamespaceGroupSeparatorInGlobalUsings: true` if your code style prefers compact GlobalUsings.cs without blank lines between namespace groups (System, Microsoft, etc.)
- Use `includePaths` / `excludePaths` to generate a subset of a large spec — e.g. split one OpenAPI document across several client projects, each generating only the paths it owns. `excludePaths` is applied after `includePaths`. The rules about paths and operations judge only the operations the filter keeps, so a problem in a left-out operation is not reported and does not stop the generation; the rules about components, servers and the document still judge all of it (see [Analyzer Rules](Analyzer-Rules#-with-includepaths--excludepaths)). A class with `[EndpointRegistration]` gets only the endpoints of the operations the client marker's filter keeps
