# ⚖️ Comparison with Other Tools

Atc.Rest.Api.SourceGenerator is a **spec-first, .NET-centric** generator. You write the OpenAPI document (3.0, 3.1 or 3.2,
YAML or JSON) and the build produces both sides of the contract from it: an ASP.NET Core Minimal API server (models,
one handler interface per operation, endpoints and per-operation result types), handler stubs in a domain project, and
C# clients. A Roslyn incremental source generator does this on every `dotnet build`, so the C# output is never
written to the repository. TypeScript clients come from the same specification through the `atc-rest-api-gen` CLI.
Most of the tools below cover one side of that picture (a client, or a server stub) or many languages. This page
sets out where the approaches overlap and where they differ. The facts about other tools come from their own
documentation and change often, so check them before you decide.

> 📌 The footnote at the end gives the date the facts on this page were checked. Corrections are welcome as
> [issues](https://github.com/atc-net/atc-rest-api-source-generator/issues).

## 📊 At a Glance

| Tool | Generates server? | Server style | C# client | TypeScript client | Runs when | Customization | Languages |
|---|---|---|---|---|---|---|---|
| **Atc.Rest.Api.SourceGenerator** | ✅ | Minimal API + handler interfaces, compile-checked results | ✅ TypedClient or endpoint-per-operation | ✅ Fetch/Axios, React Query, SWR, Zod, MSW (CLI) | C#: every build (source generator). TS: CLI | Marker settings, overlays, partial models, `x-atc-suppress`. No templates | C#, TypeScript |
| **NSwag** | ✅ stubs | Controllers (ASP.NET Core / Web API) | ✅ | ✅ Fetch, Angular, jQuery, Aurelia and others (Axios in preview) | CLI or NSwagStudio. NSwag.MSBuild runs the CLI in a build target and writes files | Template overrides (`TemplateDirectory`) | C#, TypeScript |
| **Kiota** | ❌ | – | ✅ request builders | 🛠️ Preview | CLI, output written to disk | CLI options, generate a subset of the description | C#, Go, Java, PHP, Python stable; TypeScript, Dart, Ruby preview |
| **openapi-generator** | ✅ | `aspnetcore`: controllers. Also `aspnet-fastendpoints`, `csharp-functions` | ✅ `csharp` | ✅ `typescript-fetch`, `typescript-axios`, others | CLI, Maven/Gradle plugins (Java runtime) | Mustache templates (`-t`), experimental Handlebars | Well over 100 generators, client and server |
| **Refit + Refitter** | ❌ | – | ✅ Refit interfaces (contracts via NSwag) | ❌ | Refit: source generator. Refitter: CLI, MSBuild task or source generator | Refitter settings file | C# |
| **orval** | ✅ Hono | Hono server templates | ❌ | ✅ fetch, Axios, Angular; React/Vue/Svelte/Solid Query, SWR, Pinia Colada; Zod, MSW, MCP | CLI (Node.js 22.18+) | Config file, overrides | TypeScript |
| **hey-api/openapi-ts** | ❌ | – | ❌ | ✅ SDK, types, schemas; Fetch, Axios, Angular, Next.js, Nuxt; TanStack Query, Zod | CLI (Node.js 22+) | 20+ plugins | TypeScript (README also lists Python outputs) |
| **openapi-typescript + openapi-fetch** | ❌ | – | ❌ | ✅ runtime-free types + a typed `fetch` wrapper | CLI | Options | TypeScript |
| **Swashbuckle / Microsoft.AspNetCore.OpenApi** | Opposite direction: spec **from** code | Controllers and Minimal API | – | – | Runtime; build time with `Microsoft.Extensions.ApiDescription.Server` | Transformers / filters | C# (source of the spec) |

## 🔍 Where This Tool Differs

- **A handler can only return what the specification declares.** Each operation gets a result class with a private
  constructor and one factory method per declared response (`GetPetByIdResult.Ok(pet)`, `GetPetByIdResult.NotFound()`).
  Returning an undeclared status code is a compile error, not a review finding. Controller stubs from NSwag or
  openapi-generator leave the response choice to the implementation.
- **Server and clients come from one specification and are tested against each other.** The generated server runs on
  Kestrel and every generated client calls it over HTTP: C# typed, C# endpoint-per-operation, TypeScript Fetch and
  Axios, Zod, React Query and SWR. That covers error bodies for every status code, binding, streaming, polymorphism and
  more, and the results are published in the
  [test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html).
  When you combine separate tools (for example a server generator plus Kiota or orval), that cross-check is yours to do.
- **C# output is generated on build and never committed.** The server and C# clients are produced by a Roslyn source
  generator, so changing the YAML and building is the whole workflow, and there are no generated diffs to review or merge.
  Refit and Refitter's source generator also work at compile time, but only for clients. NSwag.MSBuild and Refitter.MSBuild
  run during the build and write files. The TypeScript client here is still a CLI step whose output you commit.
- **The specification itself is checked.** 167 `ATC_API_*` build diagnostics report mistakes and risky constructs in
  the spec (missing `operationId`, discriminator problems, unsupported keywords and so on), each with an id and a
  documented fix. See [[Analyzer Rules]].
- **One error contract.** Every error the server sends is RFC 9457 ProblemDetails, and the C# and TypeScript clients
  read it as a typed error. See [[Working with Error Responses]].
- **More than request/response comes from the spec.** Streaming (`IAsyncEnumerable<T>` over Server-Sent Events, JSON
  Lines, JSON Text Sequence, JSON array and multipart), SignalR hubs from `x-signalr-hubs`, OpenAPI 3.1 webhooks, and
  rate limiting, output caching and client retry from `x-` extensions. See [[Working with Server Push]].
- **Clients tolerate new enum values.** Client enums are extensible by default, so a value the server adds later is
  read instead of failing the response ([[Working with Extensible Enums]]). By contrast, Kiota's model documentation
  says an unknown enum member throws during deserialization, by design.

## 💪 Where Others Are Stronger

- **Maturity and community.** NSwag and openapi-generator have been used across a very large number of projects for
  years. openapi-generator has the most GitHub stars of the tools listed (about 27,000). This generator was first published
  on NuGet in December 2025. It builds on the older atc-rest-api-generator CLI, but it is a younger, maintainer-led
  project with a much smaller user base.
- **Language reach.** Kiota generates stable clients for C#, Go, Java, PHP and Python, and openapi-generator covers
  far more languages and frameworks. This tool produces C# and TypeScript only.
- **Very large APIs.** Kiota's request-builder model (a fluent path that follows the URL segments, built on a
  shared core library) and its option to generate only a subset of a description are built for APIs the size of
  Microsoft Graph. This tool generates the whole document. Multi-part specifications help with authoring, not
  with output size.
- **Templates.** openapi-generator (Mustache, with experimental Handlebars) and NSwag (`TemplateDirectory`) let you
  change the shape of the generated code. Here the generated code is fixed, and the escape hatches are partial models,
  [[Working with Overlays|Working-with-Overlays]], marker settings and `x-atc-suppress`. Custom templates are only an idea on the [[Roadmap]].
- **TypeScript ecosystem breadth.** orval supports React, Vue, Svelte, Solid and Angular query libraries, Pinia Colada,
  Effect, MCP and Hono server templates. hey-api/openapi-ts has a plugin system with 20+ plugins. openapi-typescript gives
  you types with no runtime code at all. The TypeScript client here targets Fetch/Axios with React Query and SWR.
- **Server styles.** NSwag and openapi-generator generate MVC controllers, and openapi-generator also has a
  FastEndpoints generator. This tool generates Minimal API only.
- **Code-first workflows.** If the code is the source of truth, Swashbuckle or Microsoft.AspNetCore.OpenApi produce the
  document from controllers or Minimal APIs, and `Microsoft.Extensions.ApiDescription.Server` can write it at build time.
  NSwag can also produce a document from code. This tool does not.
- **Older specifications.** NSwag and orval read Swagger 2.0. This tool rejects OpenAPI 2.0 (`ATC_API_VAL002`).

## 🚫 When Not to Use This Tool

- You want **MVC controllers**, or a server framework other than ASP.NET Core Minimal API.
- You need a **Native AOT server** today. The C# clients are trim- and AOT-ready, but a Native AOT server is not
  supported yet (`ATC_API_AOT001`; planned for 4.0 on the [[Roadmap]]).
- You cannot move to **.NET 10** and SDK **10.0.401** or later. The generator needs Roslyn 5.9.
- You need clients in languages **other than C# and TypeScript**.
- You need to **control the shape of the generated code through templates**.
- Your specification is **Swagger 2.0** and cannot be converted, or depends on **external file `$ref`s** you cannot
  bundle into one document first.
- Your team works **code-first** and does not want to maintain the OpenAPI document by hand.
- You consume a very large third-party API in a project that cannot take a .NET 10 dependency. A client-only tool
  (Kiota, Refitter, NSwag) is the lighter choice there.

See [[Known Limitations]] for the full list, and [[OpenAPI Support Matrix]] for what each OpenAPI construct generates.

## 🔄 Moving From ...

- **NSwag or openapi-generator server stubs.** Controllers become handlers. Each operation's logic moves into a class
  that implements the generated `I{Operation}Handler`, takes a generated `{Operation}Parameters` record and returns
  the generated `{Operation}Result`. Routing, binding and validation are generated, and the handlers project gets a
  stub per handler on its first build. Start with [[Getting Started with Basic]].
- **NSwag, Kiota or Refitter C# clients.** Add the `.atc-rest-api-client` marker next to the specification and pick
  `TypedClient` (one injected client, failures throw) or `EndpointPerOperation` (one class per operation, typed results
  per status code). See [[Working with C# Client|Working-with-CSharp-Client]].
- **orval, hey-api or openapi-typescript.** `atc-rest-api-gen generate client-typescript` writes a Fetch or Axios client
  with discriminated-union results, and can add React Query or SWR hooks, Zod schemas and MSW handlers. See
  [[Working with TypeScript Client]].
- **The old atc-rest-api-generator CLI.** `atc-rest-api-gen migrate validate` / `migrate execute` move the project
  structure, naming and configuration. See [[Migration Guide]].

---

<sub>Facts about other tools were checked on 23 October 2026 against each project's documentation, README and
GitHub releases (NSwag v14.7.1, Kiota v1.36.1, openapi-generator v7.26.0, Refit 16.4.0, Refitter 2.3.1, orval 8.44.0,
openapi-typescript 7.13.0, Swashbuckle.AspNetCore 10.3.1). They describe what each project documents, not a test of
each tool.</sub>
