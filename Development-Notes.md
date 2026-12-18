# 🛠️ Development Notes

This guide is for developers contributing to the Atc.Rest.Api.SourceGenerator project. It covers the architecture, testing setup, and common development tasks.

---

## 🏗️ Project Architecture

### 📐 Three-Layer Architecture

The project uses a **three-layer architecture** that separates shared logic from Roslyn-specific code and CLI:

```mermaid
flowchart TB
    subgraph SourceGen["Atc.Rest.Api.SourceGenerator"]
        direction LR
        ApiServer["ApiServerGenerator"]
        ApiClient["ApiClientGenerator"]
        ApiDomain["ApiDomainGenerator"]
    end

    subgraph RoslynHelpers["Roslyn-Specific Helpers"]
        direction LR
        DiagHelpers["🔧 DiagnosticHelpers"]
        RoslynExtractor["🔍 RoslynSchemaExtractor"]
    end

    subgraph Generator["📦 Atc.Rest.Api.Generator"]
        subgraph Extractors["🔧 Extractors (45+)"]
            direction LR
            Schema["SchemaExtractor"]
            Enum["EnumExtractor"]
            Handler["HandlerExtractor"]
            More["...9 more"]
        end

        subgraph Services["⚙️ Services"]
            CodeGen["CodeGenerationService"]
        end

        subgraph Support["Supporting Components"]
            direction LR
            Config["⚙️ Configurations"]
            Valid["✅ Validators"]
            Models["📋 Models"]
        end
    end

    SourceGen --> Generator
    RoslynHelpers --> Generator
```

**✨ Benefits of this architecture:**

- 🧪 **Testability**: Shared logic tested without Roslyn dependencies
- 🔄 **Reusability**: Generator library powers both Source Generator AND CLI tool
- 🛠️ **Maintainability**: Clear separation of concerns
- ⚡ **Build performance**: Smaller source generator assembly

### 📁 Solution Structure

```bash
atc-rest-api-source-generator/
├── 📁 src/
│   ├── 📦 Atc.NetStandard20/                      # Core utilities
│   ├── 📦 Atc.CodeGeneration.CSharp/              # Code gen library
│   ├── 📦 Atc.CodeGeneration.TypeScript/          # TypeScript code gen primitives
│   ├── 📦 Atc.OpenApi/                            # OpenAPI extensions
│   ├── 📦 Atc.Rest.Api.Generator/                 # Shared library (ALL business logic)
│   │   ├── 📁 Abstractions/                       # ICodeGenerator, IDiagnosticReporter
│   │   ├── 📁 Configurations/                     # ServerConfig, ClientConfig, etc.
│   │   ├── 📁 Extractors/                         # ALL 45+ extractors
│   │   ├── 📁 Services/                           # CodeGenerationService
│   │   ├── 📁 Validators/                         # CasingHelper, OpenApiDocumentValidator
│   │   └── 📁 Helpers/                            # PathSegmentHelper, RuleIdentifiers
│   ├── 🔮 Atc.Rest.Api.SourceGenerator/           # Roslyn generators (thin wrappers)
│   ├── 🧪 Atc.Rest.Api.Client.Testing/            # HTTP test doubles for consumers (shipped package)
│   └── 💻 Atc.Rest.Api.Generator.Cli/              # CLI tool (net10.0)
├── 📁 sample/
│   ├── 🐕 PetStoreSimple/                         # Basic 3-endpoint example
│   ├── 🐕 PetStoreFull/                           # Extended example
│   ├── 🎪 Showcase/                               # Full-featured demo
│   ├── 📑 MultipartDemo/                          # Multi-file specification example
│   ├── 🔌 NexusSample/                            # IoT/Edge device management API
│   ├── ↪️ HttpsRedirectDemo/                      # A client on http; the API redirects to https
│   ├── 🔌 MontaClient/                            # Third-party spec, client only
│   ├── 🧪 ThirdParty-EPO-Clients/                 # EndpointPerOperation client + unit tests
│   └── 🧪 ThirdParty-Typed-Clients/               # TypedClient client + unit tests
└── 📁 test/
    ├── 🧪 Atc.Rest.Api.Generator.Tests/           # Shared library unit tests
    ├── 🧪 Atc.Rest.Api.Generator.IntegrationTests/# Generator integration tests
    ├── 🧪 Atc.Rest.Api.SourceGenerator.Tests/     # SourceGenerator tests
    └── 🧪 Atc.Rest.Api.Generator.Cli.Tests/        # CLI command tests
```

### 🔄 Generator Architecture

The generators follow the **Extractor Pattern**:

```bash
📄 OpenAPI Document -> 🔧 Extractors -> 📋 Parameter Records -> ⚙️ Code Generators -> 💻 C# Code
```

#### 🔧 Extractors (All in Atc.Rest.Api.Generator)

**Core Extractors** — Generate primary code artifacts:

| Extractor                       | Input                | Output                         |
|---------------------------------|----------------------|--------------------------------|
| `SchemaExtractor`               | OpenAPI schemas      | `RecordsParameters` (models)   |
| `EnumExtractor`                 | OpenAPI string enums | `EnumParameters`               |
| `InlineEnumExtractor`           | Inline enum schemas  | Enums co-located with models   |
| `InlineSchemaExtractor`         | Inline object schemas | Inline record types           |
| `PolymorphicTypeExtractor`      | oneOf/anyOf schemas  | Abstract records + converters  |
| `TupleExtractor`                | prefixItems (3.1)    | Tuple record types             |
| `HandlerExtractor`              | OpenAPI operations   | `InterfaceParameters`          |
| `OperationParameterExtractor`   | Operation params     | `ClassParameters`              |
| `ResultClassExtractor`          | Operation responses  | Result class code              |
| `EndpointDefinitionExtractor`   | Operations           | `EndpointDefinitionParameters` |
| `EndpointRegistrationExtractor` | Operations           | Endpoint route mappings        |
| `HandlerScaffoldExtractor`      | Operations           | Handler stub code              |
| `HttpClientExtractor`           | Operations           | TypedClient code               |
| `EndpointPerOperationExtractor` | Operations           | Per-operation endpoint classes |
| `ConstantsExtractor`            | Project name + config | Constants class (HttpClientName) |

**DI & Cross-Cutting Extractors** — Generate dependency injection and middleware setup:

| Extractor                              | Input                    | Output                         |
|----------------------------------------|--------------------------|--------------------------------|
| `DependencyRegistrationExtractor`      | Handler/validator list   | `ServiceCollectionExtensions`  |
| `ServerDependencyInjectionExtractor`   | Server config            | Server DI setup code           |
| `UnifiedServiceCollectionExtractor`    | All DI fragments         | `services.Add{Project}ApiServices()`   |
| `SecurityDependencyInjectionExtractor` | Security schemes         | Auth DI setup code             |
| `SecurityPoliciesExtractor`            | Security config          | Authorization policy constants |
| `RateLimitDependencyInjectionExtractor`| x-ratelimit-* extensions | Rate limit DI setup            |
| `RateLimitPoliciesExtractor`           | x-ratelimit-* extensions | Rate limit policy constants    |
| `ResilienceDependencyInjectionExtractor`| x-retry-* extensions    | `AddApiResilience()` setup     |
| `ResiliencePoliciesExtractor`          | x-retry-* extensions    | Resilience policy constants    |
| `HybridCacheDependencyInjectionExtractor`| x-cache-* extensions  | HybridCache DI setup           |
| `HybridCachePoliciesExtractor`         | x-cache-* extensions    | Cache policy constants         |
| `OutputCacheDependencyInjectionExtractor`| x-cache-* extensions   | OutputCache DI setup           |
| `OutputCachePoliciesExtractor`         | x-cache-* extensions    | Output cache policy constants  |
| `VersioningDependencyInjectionExtractor`| Versioning config       | API versioning DI setup        |
| `ValidatorDependencyRegistrationExtractor`| Validator types        | Validator DI registration      |

**OAuth / OpenID Connect Extractors:**

| Extractor                              | Input                    | Output                         |
|----------------------------------------|--------------------------|--------------------------------|
| `OAuthConfigExtractor`                 | OAuth2 scheme            | OAuth configuration class      |
| `OAuthDependencyInjectionExtractor`    | OAuth2 scheme            | OAuth DI setup                 |
| `OAuthHandlerExtractor`               | OAuth2 scheme            | Token refresh handler          |
| `OAuthOptionsExtractor`               | OAuth2 scheme            | OAuth options record           |
| `OAuthTokenProviderExtractor`          | OAuth2 scheme            | Token provider service         |
| `OpenIdConnectConfigExtractor`         | OIDC scheme              | OpenID Connect configuration   |
| `OpenIdConnectDependencyInjectionExtractor` | OIDC scheme          | OIDC DI setup                  |

**Webhook Extractors** (OpenAPI 3.1):

| Extractor                       | Input                | Output                         |
|---------------------------------|----------------------|--------------------------------|
| `WebhookHandlerExtractor`       | Webhook operations   | Webhook handler interfaces     |
| `WebhookEndpointExtractor`      | Webhook operations   | Webhook endpoint registrations |
| `WebhookParameterExtractor`     | Webhook parameters   | Webhook parameter records      |
| `WebhookResultExtractor`        | Webhook responses    | Webhook result types           |
| `WebhookDependencyInjectionExtractor` | Webhook config  | Webhook DI setup               |

**Shared Utilities:**

| Extractor                       | Input                | Output                         |
|---------------------------------|----------------------|--------------------------------|
| `CustomErrorResponseExtractor`  | Error config         | Custom error response class    |
| `ApiOptionsExtractor`           | Generation config    | `ApiServiceOptions` (for Add) + `ApiMiddlewareOptions` (for Use) |
| `WebApplicationExtensionsExtractor` | All endpoints    | `app.Use{Project}ApiMiddleware()` + `app.Map{Project}ApiEndpoints()` |
| `ClassSchemaExtractor`          | Complex schemas      | Class-based models             |

> 💡 **Note**: Only `RoslynSchemaExtractor` (requires Roslyn for assembly scanning) and `PolymorphicTypeEmitter` (emits `oneOf`/`anyOf` base types straight into a `SourceProductionContext`, shared by the server and client generators) live in SourceGenerator.
> The CLI project has an additional ~22 TypeScript extractors in `Extractors/TypeScript/`.

#### 🔌 Host Wiring: Add / Use / Map

A server's host is wired with three generated calls, one per step - the ASP.NET Core split of services, middleware
and endpoints:

| Step | Call | Generated by | Options | What it does |
|------|------|--------------|---------|--------------|
| 1. Services | `services.Add{Project}ApiServices()` | `UnifiedServiceCollectionExtractor` | `ApiServiceOptions` | ProblemDetails, the JSON options, and the policies the specification declares (rate limiting, output cache, versioning, security) |
| 2. Middleware | `app.Use{Project}ApiMiddleware()` | `WebApplicationExtensionsExtractor` | `ApiMiddlewareOptions` | The middleware the specification needs, in the recommended order: error handler, status code pages, the host's own middleware (`AfterErrorHandling`), rate limiter and authentication/authorization, output cache |
| 3. Endpoints | `app.Map{Project}ApiEndpoints()` | `WebApplicationExtensionsExtractor` | `requireUse` | Every endpoint, no middleware. Throws at startup when `Use{Project}ApiMiddleware()` was not called first, unless `requireUse: false` |

```csharp
builder.Services.AddPetStoreApiServices();
builder.Services.AddApiHandlersFromDomain();   // the handler project's registration, next to it

var app = builder.Build();
app.UsePetStoreApiMiddleware();
app.MapPetStoreApiEndpoints();
```

- `{Project}` is the API's name: the marker's `apiName`, else the namespace's last segment that names the API
  (`CasingHelper.GetApiName`).
- Each block is generated only when the specification uses the feature (`ServerFeatures`). The same rule decides which
  switches the two options classes have, and which lines the XML docs list.
- The XML docs are what an IDE shows on mouse-over: a list item is its own `<para>• …</para>` (`XmlDocCommentHelper`).
  Visual Studio's tooltip joins plain lines, and also a `<list>`, into one line.

---

## 🧪 Testing

### 📁 Test Project Structure

```bash
test/
├── 🧪 Atc.OpenApi.Tests/                   # Atc.OpenApi unit tests
├── 🧪 Atc.Rest.Api.Generator.Tests/        # Shared library unit tests
├── 🧪 Atc.Rest.Api.Generator.IntegrationTests/ # Integration tests + TS-Client-* snapshots
├── 🧪 Atc.Rest.Api.SourceGenerator.Tests/  # C# generator snapshots + compilation gate
├── 🧪 Atc.Rest.Api.Generator.Cli.Tests/    # CLI command tests
└── 📁 Scenarios/                           # Shared test scenarios
    ├── 🎪 Demo/                            # Comprehensive demo scenario
    ├── 🐕 PetStoreSimple/                  # Minimal 3-endpoint API
    ├── 🚦 RateLimit/                       # x-ratelimit-* extensions
    ├── 🔄 Retry/                           # x-retry-* resilience extensions
    ├── 🔐 Security*/                       # Security scheme variations
    └── 🔢 Versioning*/                     # API versioning strategies
```

### ▶️ Running Tests

```bash
# 🧪 Run all tests
dotnet test

# 🎯 Run specific test category
dotnet test --filter "FullyQualifiedName~GeneratorComparisonTests"

# 📋 Run tests for specific scenario
dotnet test --filter "DisplayName~PetStoreSimple"

# ✅ Run validation tests only
dotnet test --filter "FullyQualifiedName~ValidationTests"

# 📝 Run with verbose output
dotnet test -v detailed
```

### 🧬 Mutation Testing

[Stryker.NET](https://stryker-mutator.io/docs/stryker-net/introduction/) measures how strong the tests are: it changes the code under test one mutation at a time and checks that some test fails. It is a local tool (`dotnet-tools.json`; restore it with `dotnet tool restore`), configured per test project (`stryker-config.json`, the Microsoft Testing Platform runner that xunit v3 needs):

```bash
cd test/Atc.OpenApi.Tests && dotnet stryker              # Atc.OpenApi, about a minute
cd test/Atc.Rest.Api.Generator.Tests && dotnet stryker --mutate "**/Helpers/**/*.cs"   # one folder, about 1.5 hours
```

Scope the generator run to a folder with `--mutate`: the whole project is about 25,000 mutants, too many for one local run.

The HTML report lands in `StrykerOutput/` (ignored by git). A run counts only the tests of its own project, so code that the generator test suites cover end to end scores lower here than its real coverage. Read a survivor as a behavior no unit test pins, not as dead code. For example, the survivors in `UsingStatementHelper`'s table are killed by the source generator's snapshot tests, which the run does not include. When a survivor is an entry of a lookup table, check the whole table against its source of truth rather than restating entries. The keywords are checked against Roslyn's `SyntaxFacts`, the status-code constants against ASP.NET Core's `StatusCodes`, and the protected system type names against the framework's types. Not part of CI.

### 📸 Snapshot Testing with Verify

We use [Verify](https://github.com/VerifyTests/Verify) for snapshot testing generated code.

#### 🔄 How It Works

1. 🧪 `GeneratorScenarioSnapshotTests` runs the **real Roslyn generator** over a scenario
2. 📊 Each emitted source is compared against its `.verified.cs` baseline file
3. ❌ Differences are shown in `.received.cs` files
4. 👀 Developer reviews and accepts/rejects changes

Snapshots live under `{Scenario}/{MasterFolder}/` and are named after the **generator hint name**, which is the fully-qualified type name — flat in the master folder, with no `Contracts/{Segment}/` nesting. Folder placement is a scaffolding concern the generator has no notion of; the hint name is the only identity it assigns.

#### 🗂️ Master Folders

Each scenario folder holds one subfolder per master folder, and the **marker file lives inside it** — so a scenario opts into a master folder simply by placing the marker there:

```bash
test/Scenarios/PetStoreSimple/
├── PetStoreSimple.yaml
├── Server/           .atc-rest-api-server          + *.verified.cs
├── ServerDomain/     .atc-rest-api-server-handlers + *.verified.cs
├── Client-Typed/     .atc-rest-api-client          + *.verified.cs
├── Client-Operation/ .atc-rest-api-client          + *.verified.cs
└── TS-Client-*/      (TypeScript baselines)
```

| Master folder      | Marker file                     | Generator                  | Driven by                             |
|--------------------|---------------------------------|----------------------------|---------------------------------------|
| `Server`           | `.atc-rest-api-server`          | `ApiServerGenerator`       | `GeneratorScenarioSnapshotTests`      |
| `ServerDomain`     | `.atc-rest-api-server-handlers` | `ApiServerDomainGenerator` | `GeneratorScenarioSnapshotTests`      |
| `Client-Typed`     | `.atc-rest-api-client`          | `ApiClientGenerator`       | `GeneratorScenarioSnapshotTests`      |
| `Client-Operation` | `.atc-rest-api-client`          | `ApiClientGenerator`       | `GeneratorScenarioSnapshotTests`      |
| `TS-Client-*`      | —                               | CLI TypeScript path        | `ScenarioTests` (integration project) |

`Client-Typed` and `Client-Operation` share a generator and a marker file name; they differ only in the `generationMode` set inside their own copy of the marker.

The four C# folders are **converted**: they are snapshotted from the generators, and `ScenarioDiscovery.ConvertedMasterFolders` makes the integration-test suite skip them so exactly one suite owns each. `TS-Client-*` stays on the old path because there is no TypeScript incremental generator to converge onto.

> ⚠️ Never add a converted master folder back to the integration suite. Two suites verifying the same files against two implementations means whichever runs second rewrites the other's snapshots — which is how the two generation paths silently diverged in the first place.

Three tests guard each converted combination:

| Test                        | Guards                                                                    |
|-----------------------------|---------------------------------------------------------------------------|
| `Generator_MatchesSnapshot` | One test per emitted file, so a mismatch does not hide every later file    |
| `Generator_EmitsSnapshots`  | An empty generator run cannot quietly verify an empty set                  |
| `Snapshots_HaveNoOrphans`   | Verify never deletes, so a stale baseline would otherwise pass forever     |

#### 🚦 The Compilation Gate

Snapshots compare **text** and never compile, so a snapshot set can reference undefined types indefinitely. `GeneratorCompilationGateTests` closes that blind spot: it runs each generator over every scenario declaring its marker file and compiles the result for real.

Combinations that do not compile today are recorded in `KnownNonCompilingCombinations` as a **ratchet**, not a skip list — they are asserted to *still* fail, so a combination that starts compiling fails the test asking to be removed. The list can only shrink.

```bash
dotnet test --filter "FullyQualifiedName~GeneratorCompilationGateTests"
```

> ℹ️ `ServerDomain` is compiled together with the handler scaffolds it registers and the server output they implement against, so a `{Scenario}/ServerDomain` entry in the ratchet is usually **derivative** — it inherits its `{Scenario}/Server` row's failure and goes green when that row does.

#### 🧨 The Robustness Fuzz Test

A broken specification must be reported, never crash a generator, and a specification that is not reported must generate code that compiles. `GeneratorRobustnessFuzzTests` mutates every scenario specification from a fixed seed per scenario and mutant - a member removed, a value of another kind, an odd string, a component schema removed, a schema cycle, a colliding operationId or schema name, a media type with a parameter, a wildcard status (`2XX`), a number out of range, a 3.1 type array, or two of those at once - and runs the server, handler and client generators and the TypeScript client generator (Fetch and Axios, in-process, every optional output on). None may report its "generation failed" diagnostic (`ATC_API_GEN001`/`003`/`005`), let an exception out (`CS8785`, or any exception from the TypeScript generator), or stay silent and emit C# that does not compile: a mutant that gets no error diagnostic is compiled (the handler scaffolds together with the server output they implement against). Hostile marker files, overlays and part files have theories of their own. A failure names the scenario, the mutant and the mutation, so it reproduces.

The suite runs 3 mutants per scenario and compiles the first silent one per generator (about 2 minutes). A deep run takes more and compiles them all:

```bash
ATC_FUZZ_MUTANTS=25 ATC_FUZZ_COMPILE=all dotnet exec test/Atc.Rest.Api.SourceGenerator.Tests/bin/Debug/net10.0/Atc.Rest.Api.SourceGenerator.Tests.dll -class "Atc.Rest.Api.SourceGenerator.Tests.Generators.GeneratorRobustnessFuzzTests"
```

The holes this found are rules now: a `$ref` to a missing component anywhere in the document (`ATC_API_SCH013`, every strategy), a parameter with neither `schema` nor `content` (`ATC_API_OPR033`), a schema typed only `null` (`ATC_API_SCH024`), operationIds that differ by case only (`ATC_API_OPR032`) and a document with no operations (`ATC_API_PTH002`, and no unified extensions for it).

#### 👀 Review Changes

When tests fail due to generated code changes:

```bash
# 📋 Review all pending changes
dotnet verify review

# ✅ Accept all changes (update baselines)
dotnet verify accept

# 📄 Accept specific file
dotnet verify accept --file "path/to/test.cs"
```

#### ➕ Adding a New Scenario

1. 📁 Create folder in `test/Scenarios/{ScenarioName}/`

2. 📄 Add OpenAPI spec: `{ScenarioName}.yaml`

3. ⚙️ Add a subfolder per master folder you want covered, each holding its own marker file:

    ```bash
    Server/           .atc-rest-api-server
    ServerDomain/     .atc-rest-api-server-handlers
    Client-Typed/     .atc-rest-api-client   ("generationMode": "TypedClient")
    Client-Operation/ .atc-rest-api-client   ("generationMode": "EndpointPerOperation")
    ```

4. ▶️ Run tests to generate `.received.cs` files

5. ✅ Review and accept:

    ```bash
    dotnet verify accept
    ```

6. 💾 Commit `.verified.cs` files to source control

7. 🚦 Make sure the new scenario passes the compilation gate:

    ```bash
    dotnet test --filter "FullyQualifiedName~GeneratorCompilationGateTests"
    ```

    A new scenario is expected to **compile**. Only add it to `KnownNonCompilingCombinations` when it reproduces a known open generator defect, and say which one in a comment — the list is a ratchet that should be shrinking, not a parking space for new debt.

> 💡 Snapshot files are written under `{Scenario}/{MasterFolder}/` for the four C# master folders. Delete a stale `.verified.cs` when a type stops being generated; `Snapshots_HaveNoOrphans` will fail until you do.

### 📦 The npm workspace of the gates

Every TypeScript gate (`test/Atc.Rest.Api.Generator.Cli.Tests/Gates`) and every runtime matrix takes its npm packages from one workspace: `test/NodeWorkspace/package.json` with exact versions, and its committed `package-lock.json`. `NodeWorkspace.Link(workDir)` (the shared source file `test/NodeWorkspace/NodeWorkspace.cs`, compiled into both test projects) installs it once per machine with `npm ci` into `%TEMP%/atc-rest-api-gates/node-<lockfile hash>/` - whichever test process gets there first, the others wait on a file lock - and links that `node_modules` into the test's work directory (a junction on Windows, a symbolic link elsewhere). So a test run never asks the registry for the newest version of anything, twenty gates starting at once share one install instead of racing one npm cache, and a gate that only needs `tsx` or `tsc` starts in seconds.

To change a version: edit `test/NodeWorkspace/package.json`, run `npm install --package-lock-only` in that folder, and commit both files. The next run installs the new lockfile into a new folder (the hash changed); the old folders under `%TEMP%` can be deleted at any time.

### 📊 The test-suite report

One page with every end-to-end result of the suite, generated from real runs - never written by hand. It is written for three readers: a newcomer judging the tool (the state of the run and what it proves, in plain words), a maintainer (what needs attention, the ratchets, the changes since the previous run, the lossy cells to assess) and an AI agent (the **For agents** tab: the machine summary, where the data is, the shape of the JSON, the commands and the conventions). The README links to it.

```bash
# 1. The five test projects, each with its TRX results and code coverage (the Test suites and Test layers tabs,
#    the coverage) - from a committed tree; a run older than the last commit is marked stale
dotnet build Atc.Rest.Api.SourceGenerator.slnx
for p in Atc.OpenApi.Tests Atc.Rest.Api.Generator.Tests Atc.Rest.Api.SourceGenerator.Tests Atc.Rest.Api.Generator.Cli.Tests Atc.Rest.Api.Generator.IntegrationTests; do
  dotnet test --project test/$p --no-build --report-trx --coverage --coverage-output-format cobertura --coverage-output $p.cobertura.xml
done

# 2. The Showcase apps in a browser (the Playwright tab; it starts the four Showcase apps itself)
dotnet build-server shutdown
cd test/Showcase.E2ETests && npx playwright test && cd ../..

# 3. Optional, by hand, takes an hour: the mutation score (dotnet stryker in test/Atc.OpenApi.Tests and
#    test/Atc.Rest.Api.Generator.Tests; the report keeps the newest run with its own date and commit)

# 4. The report: runs the matrices and gathers everything above
dotnet test --project test/Atc.Rest.Api.SourceGenerator.Tests -c Release --filter-method "*Report_EndToEndErrorBodyMatrix" --explicit only
```

It writes to `docs/`, all tracked in git - commit them together with the change they report on, from a clean tree: `test-suite-report.html` (the page), `test-suite-report.json` (the same data, indented), `test-suite-report.history.jsonl` (the run's verdict per cell and its totals - what "Changes since previous run" and the trends are computed from; overwritten each run, so a new run is compared with the last committed one and git keeps the older ones) and `test-suite-report.mutation.json` (the newest Stryker run, kept with its date and commit). CI uploads all three as the `test-suite-report` artifact of its weekly and its manual (`workflow_dispatch`) run. Node is required (the TypeScript clients run on it); a run takes a few minutes. It also reads three inputs from `docs/`, tracked too: `test-suite-report.readiness.html` and `test-suite-report.review.html` (hand-written notes: the first fills the 3.0 readiness tab, the second is the error-body matrix's independent review of 2026-10-04 at the foot of the Method tab; they carry no test counts - the page's numbers come from the run, and `HandWrittenNotes_CarryNoTestCounts` keeps it that way) `test-suite-report.tsc-matrix.json` (left by `TypeScriptScenarioTscMatrixGateTests`) and `test-suite-report.fuzz.json` (left by `GeneratorRobustnessFuzzTests` after a run over every scenario; rewritten only when its results change).

| Tab | What it is | Produced by |
|-----|------------|-------------|
| Overview | The state of the run (green, known failures, regressions), the headline numbers, every runtime matrix in one table (its verdicts and a way in), a start per reader, what needs attention, the verdict legend and the error-body findings | `summary` and `ratchet` in the data |
| Test suites | Every test of the five test projects from their last TRX run, as suite → area → class → test, with results and times, what each suite and area covers and the rules each class covers; find, failed-only, slowest first; the merged code coverage per product assembly and per file; the mutation score per library and per file with the survivors | the TRX and cobertura files in `TestResults/`, the Stryker summary |
| Test layers | Per feature area, the tests that prove it at each layer - unit, generator runs, scenarios, runtime matrices, TypeScript gates, Playwright - and the test classes in no area | `FeatureLayerMap.cs` (checked by `FeatureLayerMapTests`) and the run's data |
| OpenAPI constructs | Which OpenAPI constructs and which `x-` extensions the scenario specifications use, and the ones none uses | the scenario specifications |
| Error bodies | Every HTTP status × every way a spec declares it × every client | `EndToEnd_EveryClientReadsWhatTheServerWrites` |
| Body media | Files, uploads, XML, model-or-file through every client | `EndToEnd_EveryClientReadsEveryBodyMediaType` |
| Request binding | Path, query, header, cookie and body values bound by the server; the requests no client can send | `EndToEnd_EveryClientSendsWhatTheServerBinds` |
| Error bodies → MapEndpoints() host | The error-body matrix against a server generated without `Atc.Rest.MinimalApi` and hosted by hand (`AddProblemDetails`, `UseExceptionHandler`, `UseStatusCodePages`, `MapEndpoints` - the README's second path and three samples); what that host loses against the package (no validation, no exception mapping) is a lossy wire | `EndToEnd_EveryClientReadsWhatTheServerWrites_OnTheMapEndpointsHost` |
| Request binding → MapEndpoints() host | The request-binding matrix against the same plain host; a body missing a required property is rejected there without the property being named (lossy), everything else is the same | `EndToEnd_EveryClientSendsWhatTheServerBinds_OnTheMapEndpointsHost` |
| Request binding → OpenAPI 3.1 document | The request-binding specification as a 3.1 document with one more body: type arrays (`[string, 'null']`), `null` on the wire, a `const`, a tuple (`prefixItems`) through every client | `EndToEnd_EveryClientSendsWhatTheServerBinds_WithAnOpenApi31Document` |
| Error bodies, Body media, Security & rate limiting, Features → OpenAPI 3.1 document | Each matrix once more from its specification written as an OpenAPI 3.1 document (`openapi: 3.1.0`, a nullable type as a type array): the server and every client are generated from it, and every cell must be what it is from the 3.0 document | the matrix's test with `_WithAnOpenApi31Document` |
| Security & rate limiting | 401 / 403 / 429 with the retry policy's handling of a 429 | `EndToEnd_EveryClientIsGuardedAsTheSpecificationSays` |
| Features | Streaming (SSE, JSON Lines, JSON array) to the end, failing mid-stream and cancelled; pagination; `oneOf` + discriminator and multi-level `allOf`; enums (a value the client does not know reaches the caller; a C# client with `extensibleEnums: false` refuses it, as the option documents); dates; a 304 - through every client including the hooks | `EndToEnd_EveryClientRunsEveryFeature` |
| Feature support | Every scenario through every C# generator (compile errors and warnings), by OpenAPI version; a scenario with an overlay (`{Name}.overlay.yaml`) is compiled as the overlay changes it wherever its marker lists it, and its row names the overlay; the strict `tsc` matrix (overlays applied) when `TypeScriptScenarioTscMatrixGateTests` has run (it leaves `docs/test-suite-report.tsc-matrix.json`) | the compile gate |
| Enum casing | An enum value in any casing on each kind of host | the enum-casing matrix |
| Validation | Every constraint the generator writes a validation attribute for, valid and invalid, wherever a value arrives | the validation matrix |
| Diagnostics | Every `ATC_API_*` id and the test classes behind it (`[RuleTest]`), and **Broken specifications**: the fuzz run - every scenario mutated, through every generator, reported or compiled, never a crash | `RuleCoverageTests`, `docs/test-suite-report.fuzz.json` |
| Playwright | The Showcase apps, when `npx playwright test` has run in `test/Showcase.E2ETests` (its JSON reporter writes `test-results/results.json`) | Playwright |
| Changes | Cells whose verdict changed, new cells, cells gone - against the previous line of the history file; and the **run history**: every committed run, newest first, each with what it changed against the run before it, the cells checked per run as a chart, and the suites over time (tests, failures, time, coverage, fuzz, Playwright) | the history file, and every version of it git keeps (`git log -- docs/test-suite-report.history.jsonl`): commit the report files after each run, and the history has that run. CI fetches the whole history (`fetch-depth: 0`); a shallow clone would have only the runs it fetched |
| For agents | The machine summary (`REPORT.summary`), where the data is, the shape of the JSON, the commands per matrix and the conventions (adding a case, recording a known failure) | the data |
| Method, 3.0 readiness | How the matrices are judged, and the hand-written 3.0 readiness notes | `docs/test-suite-report.readiness.html`, `docs/test-suite-report.review.html` |

A TypeScript harness that does not run (a non-zero exit, no results file) is one column of its matrix with the verdict `harness` on every case - the tail of the harness output in the cell - not an exception: the other columns are judged, the report is written, and the run is not green (a harness verdict is never a known failure).

Each tab ends with what it does **not** exercise; those lists live next to the cases in the test code (`*NotExercised` arrays), and a test keeps them from naming anything a case covers. A banner warns when the run came from an uncommitted working tree or is more than two weeks old. A sentence that points at ratcheted cells is only allowed while its matrix has a ratchet (`NotExercised_NamesRatchetedCellsOnlyWhileTheMatrixHasThem`).

A matrix that runs against more than one host or document is one tab with a switch (the rows marked → above): the variants share their filters, so switching shows the same rows, and a **≠** marks every cell that differs from the same cell on the generated host (for OpenAPI 3.1: from the 3.0 document) - *rows that differ* is one of the filters, and the cell's detail shows both results. Each variant has its own address (`#matrixplain`, `#bindingplain`, `#binding31`, `#matrix31`, `#media31`, `#guard31`, `#feature31`).

Every matrix has the same controls: filters (clients, groups or declarations, verdict, a search) that the browser remembers, and a click on any cell - or Enter on it - opens its detail: the whole body on the wire, the client's result, the reason for the verdict and every other client's result for the same case. On a wide window the detail is a panel beside the matrix, with the open cell marked in the table; the arrow keys move it to the neighbouring cell and Escape closes it. While a cell is open the address names it (`#<tab>/<case>/<client>`), so a link - the detail's **copy link** - opens that cell for whoever follows it; the rows of **Needs attention** and **Changes** open their cell the same way. The box at the top (or `/`) finds a case in any matrix, a tab whose matrix has failing cells carries their count, and **Light / dark** overrides the system's colour scheme.

A known failure is recorded with its reason: the `Known…Failures` maps in the matrix test files are `case [client]` to why the cell is accepted, and the page shows that reason next to the cell (`RatchetReasons_GiveEveryKnownCellAReason`).

CI writes a fresh report in its weekly and its manual run and compares it with the committed one (`.github/scripts/compare-test-suite-report.mjs`). When a verdict changed, a cell is new or gone, or the summary differs, the run carries a **Test-suite report is out of date** warning: the sign to regenerate the committed report before a release. The report is written by its own job, after the Playwright job, whose results it downloads; a report without a Playwright run is warned about too. Playwright counts a test that passed on a retry as `flaky`: shown, not a failure.

---

## 🔨 Build Commands

### 🏗️ Build the Solution

```bash
# 🐛 Debug build
dotnet build

# 📦 Release build (warnings as errors)
dotnet build -c Release
```

### ▶️ Run Sample Projects

```bash
# 🐕 PetStoreSimple
dotnet run --project sample/PetStoreSimple/PetStoreSimple.Api/PetStoreSimple.Api.csproj

# 🐕 PetStoreSimple with Aspire
dotnet run --project sample/PetStoreSimple/PetStoreSimple.Aspire/PetStoreSimple.Aspire.csproj

# 🎪 Showcase with Aspire
dotnet run --project sample/Showcase/Showcase.Aspire/Showcase.Aspire.csproj

# ↪️ HttpsRedirectDemo with Aspire (the API, a client on http and a client on https)
dotnet run --project sample/HttpsRedirectDemo/HttpsRedirectDemo.Aspire/HttpsRedirectDemo.Aspire.csproj
```

### ⏱️ Benchmarks

`benchmark/Atc.Rest.Api.Generator.Benchmarks` (BenchmarkDotNet) measures each generator (server, client, domain) on the Showcase and PetStoreFull specifications: a cold run (a new generator driver, as on the first build) and an incremental run (the same driver after an unrelated C# edit, as on a keystroke in the IDE), with allocations. Run it before and after a performance change and put both numbers in the commit:

```bash
dotnet run -c Release --project benchmark/Atc.Rest.Api.Generator.Benchmarks -- --filter "*"

# A quicker, less precise run
dotnet run -c Release --project benchmark/Atc.Rest.Api.Generator.Benchmarks -- --filter "*" --job short
```

### 🤖 Continuous Integration

`.github/workflows/build.yml` runs a different amount of work for each event:

| Event | What runs |
|---|---|
| Pull request | Build (Linux, Windows), every test project and the Playwright tests of the Showcase apps, side by side |
| Release pull request (release-please's) | The required checks report without running their steps: it changes only the version and the changelog |
| Push to `main` | Build only (Linux, macOS, Windows): a pull request must be up to date before it is rebase-merged, so `main` holds the tree its pull request already tested |
| Weekly (Monday) and by hand (`workflow_dispatch`) | Everything: build on the three systems, the tests, Playwright and the test-suite report |

The tests run on Linux and Windows with coverage (`test-results-*` artifacts: TRX and Cobertura), the Integration category included. It holds `PackageInstallTests`, which packs the generator, restores it from a local feed and builds a strict consumer (`ImplicitUsings` off, nullable, warnings as errors) - the package path the samples' project references never take. The Playwright run leaves a `playwright-report` artifact and the test-suite report a `test-suite-report` artifact.

The release job (`release-please.yml`) runs the whole suite at the tag before it packs and pushes, so nothing reaches nuget.org untested.

Dependencies are updated by hand (`scripts/check-outdated.ps1` or `.sh`); there is no Dependabot.

### 🧹 Clean Build

```bash
dotnet clean
rm -rf **/obj **/bin
dotnet build
```

---

## 🐛 Debugging Tips

### 👁️ See Generated Files

By default, source generator output only exists in memory during compilation. To inspect the generated code on disk, enable file emission in your `.csproj`:

#### Basic Setup

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
</PropertyGroup>
```

Generated files appear in:

```bash
obj/Debug/net9.0/generated/Atc.Rest.Api.SourceGenerator/
├── 📁 ApiServerGenerator/
│   └── *.g.cs
├── 📁 ApiClientGenerator/
│   └── *.g.cs
└── 📁 ApiServerDomainGenerator/
    └── *.cs (physical files)
```

#### Custom Output Location

To output generated files to a more accessible location, use `CompilerGeneratedFilesOutputPath`:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

This outputs to `obj/Generated/` instead of the deep nested path, making it easier to browse and diff generated code.

#### Recommended Debug Configuration

For development, you may want to emit files only in Debug builds:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Debug'">
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

> 💡 **Tip**: Add `**/obj/Generated/` to your `.gitignore` to avoid committing generated files.

#### Why This Is Useful

- 🔍 **Inspect generated code**: See exactly what the source generator produces
- 🐛 **Debug compilation errors**: Easier to understand errors when you can see the full generated file
- 📊 **Compare changes**: Track how generator updates affect output
- 🧪 **Verify correctness**: Manually review generated handlers, endpoints, and models

### 🔍 Debug Source Generator

1. 🛑 Add `Debugger.Launch()` in generator:

    ```csharp
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        #if DEBUG
        if (!Debugger.IsAttached)
        {
            Debugger.Launch();
        }
        #endif
        // ...
    }
    ```

2. 🏗️ Build a project that uses the generator
3. 🔗 Visual Studio will prompt to attach debugger

---

## 📋 Diagnostic Rules Reference

For a complete reference of all diagnostic rules, see [[Analyzer Rules]].

### ❌ Common Errors

| Rule ID        | Description                                   | Solution                                                        |
|----------------|-----------------------------------------------|-----------------------------------------------------------------|
| ATC_API_DEP001 | Server requires ASP.NET Core                  | Add `<FrameworkReference Include="Microsoft.AspNetCore.App" />` |
| ATC_API_DEP003 | EndpointPerOperation requires Atc.Rest.Client | Install `Atc.Rest.Client` NuGet package                         |
| ATC_API_DEP007 | useMinimalApiPackage, useValidationFilter or useGlobalErrorHandler requires package | Install `Atc.Rest.MinimalApi` or set that setting to `"auto"` or `"disabled"` |
| ATC_API_OPR001 | Missing operationId                           | Add `operationId` to each operation (Strict mode); Standard mode synthesizes a name |
| ATC_API_VAL002 | OpenAPI 2.0 not supported                     | Upgrade to OpenAPI 3.0.x specification                          |

---

## 📦 Dependencies

### 🔮 Source Generator Dependencies

```xml
<PackageReference Include="Atc" Version="4.6.0" />
<PackageReference Include="Atc.CodeAnalysis.CSharp" Version="4.1.1" PrivateAssets="all" />
<PackageReference Include="Microsoft.OpenApi" Version="3.11.1" />
<PackageReference Include="Microsoft.OpenApi.YamlReader" Version="3.11.1" />
<PackageReference Include="SharpYaml" Version="[2.1.5]" />
<PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="5.9.0" PrivateAssets="all" />
<PackageReference Include="Microsoft.CodeAnalysis.Analyzers" Version="5.9.0" PrivateAssets="all" />
```

The DLLs of `Atc`, `Atc.CodeAnalysis.CSharp` (the incremental-pipeline helpers: `EquatableArray<T>` and the
`Compilation` extensions), `Microsoft.OpenApi`, `Microsoft.OpenApi.YamlReader` and `SharpYaml` are bundled in the
package's `analyzers/dotnet/cs` folder next to the generator; Roslyn itself is never bundled.

### 🔗 Project References

```bash
🔮 Atc.Rest.Api.SourceGenerator
├── 📦 Atc.Rest.Api.Generator           # Shared library
├── 📦 Atc.NetStandard20                # String utilities
├── 📦 Atc.CodeGeneration.CSharp        # Code generation
└── 📦 Atc.OpenApi                      # OpenAPI extensions
```

### ⚠️ Important Version Notes

- **Microsoft.OpenApi v3.0.1**: Breaking changes from v1.x
  - Uses `IOpenApiSchema` interface
  - Pattern match `OpenApiSchemaReference` vs `OpenApiSchema`
  - `schemaRef.Reference.Id` instead of `schemaRef.Id`
  - `JsonSchemaType` enum instead of string types

- **`sample/` projects are deliberately pinned to `Microsoft.OpenApi` 2.x (2.9.0), not 3.x.** This is separate from — and independent of — the `src/` generator's own `Microsoft.OpenApi` 3.x usage above. `Microsoft.AspNetCore.OpenApi` (ASP.NET Core's built-in OpenAPI generator, used by any sample with a Scalar/Swagger host UI) depends on `Microsoft.OpenApi` 2.0.0, which is vulnerable to [GHSA-v5pm-xwqc-g5wc](https://github.com/advisories/GHSA-v5pm-xwqc-g5wc) (NU1903). The pin lives in `sample/Directory.Build.props` so every sample project resolves to a patched version.
  - **Do not bump this pin to 3.x** to "match `src/`" — `Microsoft.AspNetCore.OpenApi`'s built-in `XmlCommentGenerator` source generator assumes the 2.x API shape (`IOpenApiMediaType.Example` is settable there; 3.x made it read-only), and fails with `CS0200` against 3.x. See [[FAQ and Troubleshooting#-nu1903-microsoftopenapi-has-a-known-high-severity-vulnerability]] for the consumer-facing version of this.
  - **If you add a new sample project** that references `Microsoft.AspNetCore.OpenApi` directly, it inherits the pin automatically via `sample/Directory.Build.props` — no per-project action needed. The CLI's project scaffolding (`ProjectScaffoldingService.GenerateHostProjectContent`) applies the equivalent pin to freshly generated consumer projects.
  - This pin has been silently lost from the working tree before (an uncommitted edit got dropped). If NU1903 warnings reappear across all sample projects, check `sample/Directory.Build.props` first.

---

## 📝 Code Style

### 🔍 Analyzers Enforced

```xml
<PackageReference Include="Atc.Analyzer " Version="0.1.22" PrivateAssets="All" />
<PackageReference Include="AsyncFixer" Version="2.1.0" PrivateAssets="All" />
<PackageReference Include="Asyncify" Version="0.9.7" PrivateAssets="All" />
<PackageReference Include="Meziantou.Analyzer" Version="2.0.286" PrivateAssets="All" />
<PackageReference Include="SecurityCodeScan.VS2019" Version="5.6.7" PrivateAssets="All" />
<PackageReference Include="StyleCop.Analyzers" Version="1.2.0-beta.556" PrivateAssets="All" />
<PackageReference Include="SonarAnalyzer.CSharp" Version="10.18.0.131500" PrivateAssets="All" />
```

### 📋 Key Conventions

- ✅ Use `#nullable enable` in all generated code
- 📝 Use records for models, classes for services
- ➡️ Prefer expression-bodied members
- 📖 XML documentation on every public type and member of the libraries under `src/` - a missing comment is a build error there (CS1591 is only suppressed for the test projects and for `Atc.CodeGeneration.CSharp`, which is kept as it is and left out of these conventions)
- 🔝 Public members before internal and private ones in every type (StyleCop SA1202 is on; SA1203 keeps constants first within an access level) - the public surface of a type reads first
- 🧩 Extension methods are C# 14 extension members: `extension(OpenApiDocument document) { public bool HasX() ... }` with the receiver's `<param>` on the block (see `src/Atc.OpenApi/Extensions`)
- 🧪 Every public method has at least one unit test that calls it and asserts on real behaviour; no unused members - a member nothing calls is deleted, not kept "for later"
- 🔤 camelCase for private fields (no underscore prefix)

---

## 🤝 Contributing Workflow

1. 🍴 **Fork** the repository
2. 🌿 **Create a branch** for your feature
3. 💻 **Implement** following existing patterns
4. 🧪 **Add tests** (validation tests, scenario tests)
5. 🏗️ **Run** `dotnet build -c Release` (must pass with 0 warnings)
6. ✅ **Run** `dotnet test` (must pass)
7. 🚀 **Submit PR** with description of changes

---

## 🔗 Quick Links

| Resource               | Path                                         |
|------------------------|----------------------------------------------|
| 📦 Shared Library      | `src/Atc.Rest.Api.Generator/`                |
| 🔮 Source Generators   | `src/Atc.Rest.Api.SourceGenerator/`          |
| 🔧 Extractors (ALL 45+) | `src/Atc.Rest.Api.Generator/Extractors/`     |
| ⚙️ Services            | `src/Atc.Rest.Api.Generator/Services/`       |
| ✅ Validators          | `src/Atc.Rest.Api.Generator/Validators/`     |
| ⚙️ Configurations      | `src/Atc.Rest.Api.Generator/Configurations/` |
| 📄 OpenAPI Extensions  | `src/Atc.OpenApi/Extensions/`                |
| 🧪 Test Scenarios      | `test/Scenarios/`                            |
| 📋 Samples             | `sample/`                                    |
