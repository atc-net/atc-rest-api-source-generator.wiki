# 🏠 Atc.Rest.Api.SourceGenerator

A Roslyn Source Generator that automatically generates REST API server and client code from OpenAPI specifications. **No CLI commands, no manual code generation** - just build your project and get production-ready code.

## ✨ Key Features

| Area       | Feature                          | Description                                                                      |
|------------|----------------------------------|----------------------------------------------------------------------------------|
| **Core**   | 🔧 **Zero Configuration**        | Add the NuGet package, drop your YAML file, build                                |
|            | 🏗️ **Minimal API**               | Generates modern ASP.NET Core minimal API endpoints                              |
|            | 🔒 **Contract-Enforced Results** | Handlers can **only** return responses defined in OpenAPI - compile-time safety! |
|            | ✅ **Validation**                | Automatic `[Required]`, `[Range]`, length limits from OpenAPI constraints     |
|            | 🚨 **ProblemDetails Errors**     | Every error is RFC 9457 `application/problem+json` - server, C# and TS clients agree |
|            | 🔎 **HTTP `QUERY` (OAS 3.2)**    | `query:` operations - a read with a request body, for criteria too big for a URL |
|            | 🩹 **OpenAPI Overlays**          | Patch a specification you do not own - names, `required`, formats, removed paths - with an [OpenAPI Overlay](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Working-with-Overlays) (1.0 to 1.2, full RFC 9535 JSONPath), applied by the build and the CLI |
| **Server Push** | 📣 **Push to Clients**     | Tell a client that something changed - four ways, each declared in the spec and typed end to end. Which one to use: [Working with Server Push](Working-with-Server-Push) |
|            | 📡 **SignalR Hubs**              | `x-signalr-hubs`: a hub's events and methods once in the spec → a typed hub contract on the server, typed hub clients in C# and TypeScript (React hooks included); scale out with Azure SignalR Service, no generated code changes |
|            | 🌊 **Event Streams**             | Server-Sent Events over plain HTTP - a live feed with headers at once, a heartbeat the clients read past and a resume with `Last-Event-ID`; JSON Lines, JSON Text Sequence, JSON array and multipart too |
|            | 🪝 **Webhooks**                  | OpenAPI 3.1 `webhooks` → the receiving endpoints, handler interfaces and typed results |
|            | 🔁 **Polling, Done Cheaply**     | `ETag` + `If-None-Match` → `304 Not Modified`: a client asks often, and nothing changed costs no body |
| **Server** | 📝 **Handler Scaffolds**         | Auto-generates handler stubs for unimplemented operations                        |
|            | 🔐 **Security**                  | JWT, OAuth2 scopes, API Key, role-based auth - all from OpenAPI                  |
|            | ⏱️ **Rate Limiting**             | Server-side rate limiting from `x-ratelimit-*` extensions                        |
|            | 💾 **Caching**                   | Output caching and HybridCache support from `x-cache-*` extensions               |
| **Client** | 🔌 **Type-Safe Client**          | Strongly-typed HTTP client with full IntelliSense                                |
|            | 🔄 **Resilience**                | Per-operation retry/circuit breaker from `x-retry-*`; POST/PATCH never resent unasked |
|            | 🔗 **URL Encoding**              | Automatic RFC 3986 compliant encoding - no more broken URLs                      |
| **Models** | 🎯 **Enum Support**              | Strict C# enums on the server; [extensible enums](Working-with-Extensible-Enums) in the clients, so a value the server adds later is read instead of failing the response |
|            | 📊 **Pagination**                | Generic `PaginatedResult<T>` from `allOf` composition                            |
| **Data**   | 📁 **Files**                     | Upload and download any file type (PDF, Excel, images) with its media type and file name; a response can be a model **or** a file |
|            | 🧾 **XML**                       | XML bodies mapped by the `xml` keyword, negotiated by `Accept`; `application/problem+xml` on request |
|            | 🌊 **Streaming**                 | `IAsyncEnumerable<T>` in five formats (JSON array, JSON Lines, JSON Text Sequence, Server-Sent Events, multipart); an event stream resumes with `Last-Event-ID`; JSON Lines and JSON Text Sequence **request bodies** stream too, each record validated as it arrives |
| **CLI**    | 🖥️ **Project Scaffolding**       | `generate server` / `generate client` creates complete project structure         |
|            | 🟦 **TypeScript Client**         | `generate client-typescript` — Fetch/Axios, interceptors, retry, MSW handlers    |
|            | ⚛️ **React Hooks**               | React Query (`useQuery`/`useMutation`/`useInfiniteQuery`/`useSuspenseQuery`) + SWR (`useSWR`/`useSWRMutation`/`useSWRInfinite`) — streaming hooks for `IAsyncEnumerable` |
|            | 🪪 **Branded ID types**          | `--branded-ids` emits nominal types — `getUser(petId)` becomes a compile error  |
|            | 🔍 **Runtime Zod validation**    | `--zod-runtime-validate` wires Zod into response parsing — spec-drift detection  |
|            | 🔌 **SignalR Hubs**              | `x-signalr-hubs` extension → typed hub connection, methods and `use<Hub>Hub()`   |
|            | 📋 **Spec Validation**           | `spec validate` validates OpenAPI specs with strict/standard modes               |
|            | 🔗 **Multi-Part Specs**          | `spec merge` / `spec split` for large API specifications                         |
|            | ⚙️ **Options Management**        | `options create` / `options validate` for configuration files                    |
|            | 🔄 **Migration**                 | `migrate validate` / `migrate execute` to migrate from old CLI generator         |

## 🤖 Built for AI Agents - Spec-Driven, Deterministic

Ask an AI agent (Claude Code, GitHub Copilot, Cursor) for the same endpoint twice and you get two different endpoints: other routes, other status codes, another error body, validation in one and not the other, a client that disagrees with the server in the corners. With this generator the agent does not make those choices:

| | AI agent on its own | AI agent + this generator |
|---|---|---|
| **What the agent writes** | Endpoints, models, validation, error handling, clients - every time | A few lines of OpenAPI YAML and the handler's business logic |
| **Same request, twice** | Two different implementations | The same code, byte for byte: same spec + same generator version = same output |
| **Wrong status code** | Found in review - or in production | Does not compile: a handler can only return the responses the spec declares |
| **Spec mistakes** | Silent | 166 `ATC_API_*` build diagnostics, each with an id the agent can look up and fix |
| **Server ↔ C# / TypeScript client** | Written separately, drifting apart | Generated from one file; every client is run against the server in the [test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html) |
| **What you review** | Hundreds of lines of plumbing per endpoint | The YAML diff and the handler diff |

In this repository's PetStoreFull scenario, an 838-line specification with 19 operations builds 56 server files (6,104 lines) and a 46-file typed client (3,215 lines) - about 320 lines of server code per operation that no agent writes and no one reviews line by line. The price: the team designs the contract first, someone knows OpenAPI, and the generator is a dependency to upgrade with care.

**[[Spec-Driven Development with AI Agents]]** has the full case - the agent loop, what it saves and costs for a Scrum Master, and the instructions to give your agent.

## ⚡ Quick Start

### 1️⃣ Install the Package

```bash
dotnet add package Atc.Rest.Api.SourceGenerator
```

### 2️⃣ Add Your OpenAPI Spec

Add your `*.yaml` file and marker file to `.csproj`:

```xml
<ItemGroup>
  <AdditionalFiles Include="MyApi.yaml" />
  <AdditionalFiles Include=".atc-rest-api-server" />
</ItemGroup>
```

### 3️⃣ Create Marker File

Create `.atc-rest-api-server`:

```json
{
  "generate": true,
  "validateSpecificationStrategy": "Standard"
}
```

### 4️⃣ Build and Use

```bash
dotnet build
```

Generated code includes:

- 📦 **Models** - C# records with validation attributes
- 🎯 **Handler Interfaces** - `IListPetsHandler`, `ICreatePetHandler`, etc.
- 🛣️ **Endpoints** - Minimal API `MapGet`, `MapPost`, etc.
- 💉 **DI Extensions** - `AddApiHandlersFromDomain()`, `MapEndpoints()`

> 💡 **Tip**: Use the CLI tool to scaffold complete projects automatically!
>
> ```bash
> dotnet tool install -g atc-rest-api-gen
> atc-rest-api-gen generate server -s api.yaml -o ./my-api -n MyApi
> ```
>
> See [[Getting Started with CLI]] for a complete walkthrough.

> 🔄 **Migrating from the old CLI generator?** Use the built-in migration tool:
>
> ```bash
> atc-rest-api-gen migrate validate -s ./my-project/api.yaml
> atc-rest-api-gen migrate execute -s ./my-project/api.yaml
> ```
>
> See [[Migration Guide]] for step-by-step instructions.

## 📋 Requirements

- **.NET 10** or later
- **A C# compiler with Roslyn 5.9 or later** for the source generator: .NET SDK **10.0.401** or later, and an IDE that uses it. With an older compiler the build reports `CS9057` ("references version 5.9.0.0 of the compiler") and generates nothing
- **OpenAPI 3.0.x**, **3.1.x** or **3.2.x** specification

## 🏗️ Architecture

The project uses a **three-layer architecture**:

| Layer             | Project                        | Description                                                              |
|-------------------|--------------------------------|--------------------------------------------------------------------------|
| 📦 **Shared**     | `Atc.Rest.Api.Generator`       | All extractors, services, configuration, validation (Roslyn-independent) |
| ⚙️ **Generators** | `Atc.Rest.Api.SourceGenerator` | Roslyn source generators (thin wrappers calling shared services)         |
| 🛠️ **CLI**        | `Atc.Rest.Api.Generator.Cli`    | Command-line tool for validation and generation                          |

## 💡 Example: Type-Safe Results

```csharp
public class GetPetByIdHandler : IGetPetByIdHandler
{
    public async Task<GetPetByIdResult> ExecuteAsync(
        GetPetByIdParameters parameters,
        CancellationToken ct)
    {
        var pet = await repository.GetByIdAsync(parameters.PetId, ct);

        // ✅ Clean syntax with implicit operator
        if (pet is not null)
            return pet;  // Implicitly converts to GetPetByIdResult.Ok(pet)

        // ✅ Factory methods for error responses
        return GetPetByIdResult.NotFound();

        // ❌ COMPILE ERROR - Method doesn't exist!
        // return GetPetByIdResult.InternalServerError();
    }
}
```

> 🔒 **Type-Safe Results**: Result classes have private constructors and factory methods matching your OpenAPI responses. You literally cannot return a status code that isn't in your spec!

## 🏷️ [Marker Files](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Marker-Files)

| File                                                                                                                                                        | Purpose                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| [`.atc-rest-api-server`](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Marker-Files#️-server-contracts-atc-rest-api-server)                  | Server code (models, endpoints, handlers) |
| [`.atc-rest-api-server-handlers`](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Marker-Files#️-server-handlers-atc-rest-api-server-handlers) | Handler implementation scaffolds          |
| [`.atc-rest-api-client`](https://github.com/atc-net/atc-rest-api-source-generator/wiki/Marker-Files#-client-contracts-atc-rest-api-client)                  | HTTP client generation                    |

## 📜 License

MIT License - see [LICENSE](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/LICENSE) for details.
