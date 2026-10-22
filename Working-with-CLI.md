# 🛠️ Working with the `atc-rest-api-gen` CLI

The `atc-rest-api-gen` CLI tool provides a command-line interface for setting up projects that use the `Atc.Rest.Api.SourceGenerator`. It validates OpenAPI specifications, creates project scaffolds, and manages configuration files.

## 📦 Installation

```bash
# Install as a global tool
dotnet tool install -g atc-rest-api-gen

# Or run directly from source
dotnet run --project src/Atc.Rest.Api.Generator.Cli/Atc.Rest.Api.Generator.Cli.csproj -- <commands>
```

A relative path given to an option (`-s ./api.yaml`, `-o ./out`) resolves against the current directory and nothing else. A path may hold any character, `[` and `]` included.

## 📋 Command Overview

```bash
atc-rest-api-gen
├── spec
│   ├── validate        # ✅ Validate an OpenAPI specification file
│   ├── merge           # 🧩 Merge a multi-part specification into one file
│   └── split           # ✂️ Split a specification into part files
├── generate
│   ├── server          # 🖥️ Generate server contracts and domain handler scaffolds
│   ├── client          # 📱 Generate a C# client project
│   └── client-typescript  # 🟦 Generate a TypeScript client
├── options
│   ├── create          # 📝 Create a default ApiGeneratorOptions.json file
│   └── validate        # ✅ Validate an ApiGeneratorOptions.json file
└── migrate
    ├── validate        # 🔍 Check if a project can be migrated
    └── execute         # 🔄 Perform migration from old CLI generator
```

---

## 📄 Spec Commands

### ✅ spec validate

Validates an OpenAPI specification file against the ATC validation rules.

```bash
atc-rest-api-gen spec validate -s <PATH> [--no-strict] [--multi-part]
atc-rest-api-gen spec validate --files <LIST> [--no-strict]
```

**⚙️ Options:**

| Option                       | Description                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| `-s, --specification <PATH>` | Path to the OpenAPI specification file (YAML or JSON). Required unless `--files` is given          |
| `--no-strict`                | Only the OpenAPI parser's errors and structural checks, not the ATC rules                      |
| `--multi-part`               | Find the part files (`{Base}_*.yaml`) next to the specification and merge them before validating  |
| `--files <LIST>`             | Comma-separated list of files to validate as one multi-part specification (no auto-discovery)     |
| `--overlay <PATH>`           | An OpenAPI Overlay applied first, as the build does; repeat for several (see [Working with Overlays](Working-with-Overlays)) |

**📝 Examples:**

```bash
# ✅ Validate with strict mode (default)
atc-rest-api-gen spec validate -s api.yaml

# 🩹 Validate a third-party specification with your overlay applied
atc-rest-api-gen spec validate -s vendor.yaml --overlay vendor.overlay.yaml

# 📋 Validate with standard mode (less strict)
atc-rest-api-gen spec validate -s api.yaml --no-strict

# 🧩 Validate a multi-part specification
atc-rest-api-gen spec validate -s api.yaml --multi-part
atc-rest-api-gen spec validate --files api.yaml,api_Users.yaml,api_Orders.yaml
```

### 🧩 spec merge

Merges a multi-part specification into one file. See [[Working with Multi-Part Specs]].

```bash
atc-rest-api-gen spec merge -s <PATH> -o <PATH> [options]
```

**⚙️ Options:**

| Option                       | Description                                                                                            |
|------------------------------|--------------------------------------------------------------------------------------------------------|
| `-s, --specification <PATH>` | The base specification; its part files are found by naming convention                                   |
| `-o, --output <PATH>`        | Output file for the merged specification                                                                |
| `--files <LIST>`             | Comma-separated list of files to merge (no auto-discovery)                                              |
| `--strategy <STRATEGY>`      | Duplicates: `ErrorOnDuplicate` (default), `MergeIfIdentical`, `AppendUnique`, `FirstWins`, `LastWins`   |
| `--format <FORMAT>`          | `yaml` (default) or `json`                                                                              |
| `--validate`                 | Validate the merged specification                                                                       |
| `--dry-run`                  | Show the merged output without writing the file (alias `--preview`)                                     |

**📝 Examples:**

```bash
atc-rest-api-gen spec merge -s api.yaml -o merged.yaml
atc-rest-api-gen spec merge -s api.yaml -o merged.yaml --validate
atc-rest-api-gen spec merge --files api.yaml,api_Users.yaml,api_Orders.yaml -o merged.yaml
atc-rest-api-gen spec merge -s api.yaml --dry-run
```

### ✂️ spec split

Splits a specification into a base file and part files. See [[Working with Multi-Part Specs]].

```bash
atc-rest-api-gen spec split -s <PATH> -o <PATH> [options]
```

**⚙️ Options:**

| Option                       | Description                                                                          |
|------------------------------|--------------------------------------------------------------------------------------|
| `-s, --specification <PATH>` | The specification to split                                                            |
| `-o, --output <PATH>`        | Output directory for the split files                                                  |
| `--strategy <STRATEGY>`      | `ByTag` (default), `ByPathSegment` or `ByDomain`. `ByPathSegment` groups by the segment the generated namespaces use: an `/api` prefix, a version (`v1`) and a date are skipped, so `/api/v1/pets` is the `Pets` part |
| `--extract-common`           | Put schemas used by several parts in a `{Base}_Common.yaml` file (the default)        |
| `--no-extract-common`        | Keep schemas used by several parts in the base file                                   |
| `--min-operations <N>`       | Minimum operations per part file; smaller groups go to an `Other` part (default `2`)   |
| `--dry-run`                  | Show the split without writing files (alias `--preview`)                              |

**📝 Examples:**

```bash
atc-rest-api-gen spec split -s api.yaml -o ./parts
atc-rest-api-gen spec split -s api.yaml -o ./parts --strategy ByPathSegment
atc-rest-api-gen spec split -s api.yaml -o ./parts --no-extract-common
atc-rest-api-gen spec split -s api.yaml --dry-run
```

### 🩹 spec overlay apply

Applies OpenAPI Overlays (1.0 to 1.2) to a specification and writes the result - the specification the build
generates from when the marker lists the same overlays. A multi-part specification is merged first.

```bash
atc-rest-api-gen spec overlay apply -s <PATH> --overlay <PATH> [--overlay <PATH>] -o <PATH>
```

**⚙️ Options:**

| Option                       | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `-s, --specification <PATH>` | The specification (YAML or JSON)                                            |
| `--overlay <PATH>`           | An overlay file; repeat the option to apply several, in order               |
| `-o, --output <PATH>`        | The effective specification: YAML, or JSON when the name ends in `.json`    |

A target that selects nothing is a warning (`ATC_API_GEN017`); an overlay that cannot be applied stops with an error
naming the file and `actions[n]` (`ATC_API_GEN016`). See [[Working with Overlays]].

**📝 Example:**

```bash
atc-rest-api-gen spec overlay apply -s api-1.yaml --overlay api-1.overlay.yaml -o effective.yaml
```

---

## ⚙️ Generate Commands

Before a generate command writes anything, it reads the specification the way the build will: the part files (`{Base}_{Part}.yaml`) merged, the overlays applied, and the whole validated. An error stops the command, so a specification the build would reject never gets a project. For `generate server` that includes a parameter the server cannot bind (`ATC_API_OPR037`, a warning for a client).

### 🖥️ generate server

Generates server contracts and optionally domain handler scaffolds from an OpenAPI specification.

```bash
atc-rest-api-gen generate server -s <PATH> -o <PATH> -n <NAME> [options]
```

**📌 Required Options:**

| Option                       | Description                                |
|------------------------------|--------------------------------------------|
| `-s, --specification <PATH>` | Path to the OpenAPI specification file     |
| `-o, --output <PATH>`        | Output directory for the contracts project |
| `-n, --name <NAME>`          | Name of the contracts project              |

**🔧 Common Options:**

| Option                    | Description                               |
|---------------------------|-------------------------------------------|
| `--options <PATH>`        | Path to ApiGeneratorOptions.json file     |
| `--no-strict`             | Disable strict validation mode            |
| `--overlay <PATH>`        | An OpenAPI Overlay placed next to the specification and listed in the markers; repeat for several (see [Working with Overlays](Working-with-Overlays)) |
| `--include-deprecated`    | Include deprecated operations and schemas |
| `--namespace <NAMESPACE>` | Custom namespace prefix                   |

**🖥️ Server-Specific Options:**

| Option                             | Description                                                  |
|------------------------------------|--------------------------------------------------------------|
| `--sub-folder-strategy <STRATEGY>` | `None`, `FirstPathSegment`, or `OpenApiTag`                  |
| `--versioning-strategy <STRATEGY>` | `None`, `QueryString`, `UrlSegment` or `Header` |
| `--default-api-version <VERSION>`  | Default API version (e.g., `1.0`)                            |
| `--domain-output <PATH>`           | Output path for domain handler scaffolds                     |
| `--handler-suffix <SUFFIX>`        | Suffix for handler class names                               |
| `--stub-implementation <TYPE>`     | `throw-not-implemented`, `error-501`, or `default-value`     |

**🏗️ Scaffolding Options:**

| Option                       | Description                                                  |
|------------------------------|--------------------------------------------------------------|
| `--project-structure <TYPE>` | `SingleProject`, `TwoProjects`, or `ThreeProjects` (default) |
| `--no-coding-rules`          | Skip adding ATC coding rules files                           |
| `--host-ui <TYPE>`           | `None`, `Swagger`, or `Scalar` (default)                     |
| `--host-ui-mode <MODE>`      | `DevelopmentOnly` (default) or `Always`                      |
| `--aspire`                   | Create an Aspire AppHost project                             |

**📁 Project Name Overrides:**

| Option                       | Description                         |
|------------------------------|-------------------------------------|
| `--host-project <NAME>`      | Override the host project name      |
| `--contracts-project <NAME>` | Override the contracts project name |
| `--domain-project <NAME>`    | Override the domain project name    |

**📛 Namespace Overrides:**

| Option                              | Description                      |
|-------------------------------------|----------------------------------|
| `--host-namespace <NAMESPACE>`      | Override the host namespace      |
| `--contracts-namespace <NAMESPACE>` | Override the contracts namespace |
| `--domain-namespace <NAMESPACE>`    | Override the domain namespace    |

**📝 Examples:**

```bash
# 🏗️ Generate server with default settings (ThreeProjects mode - 3 projects)
atc-rest-api-gen generate server \
  -s api.yaml \
  -o ./my-api \
  -n DemoApi

# 🔢 Generate server with URL segment versioning
atc-rest-api-gen generate server \
  -s api.yaml \
  -o ./my-api \
  -n DemoApi \
  --versioning-strategy UrlSegment \
  --default-api-version 2.0

# 📦 Single project mode
atc-rest-api-gen generate server \
  -s api.yaml \
  -o output/Demo.Api \
  -n Demo.Api \
  --project-structure SingleProject

# ☁️ Generate with Aspire AppHost
atc-rest-api-gen generate server \
  -s api.yaml \
  -o ./my-api \
  -n DemoApi \
  --aspire

# 📁 Custom project names
atc-rest-api-gen generate server \
  -s api.yaml \
  -o ./my-api \
  -n DemoApi \
  --host-project MyDemoApi \
  --contracts-project Api.Contracts \
  --domain-project MyDemo.DomainStuff
```

**📂 Repository Structure (ThreeProjects mode):**

```bash
my-api/
├── DemoApi.slnx                        # 📋 Solution file
├── .gitignore
├── Directory.Build.props
├── atc-coding-rules-updater.json
├── atc-coding-rules-updater.ps1
├── src/
│   ├── DemoApi.Api/                    # 🖥️ Host project
│   │   ├── DemoApi.Api.csproj
│   │   └── Program.cs
│   ├── DemoApi.Api.Contracts/          # 📝 Contracts project
│   │   ├── DemoApi.Api.Contracts.csproj
│   │   ├── api.yaml
│   │   └── .atc-rest-api-server
│   ├── DemoApi.Domain/                 # 🏢 Domain project
│   │   ├── DemoApi.Domain.csproj
│   │   ├── api.yaml
│   │   └── .atc-rest-api-server-handlers
│   └── DemoApi.Aspire/                 # ☁️ Aspire AppHost (optional)
│       ├── DemoApi.Aspire.csproj
│       └── Program.cs
└── test/
    └── DemoApi.Tests/
        ├── DemoApi.Tests.csproj
        └── UnitTest1.cs
```

### 📱 generate client

Generates a client project from an OpenAPI specification.

```bash
atc-rest-api-gen generate client -s <PATH> -o <PATH> -n <NAME> [options]
```

**📌 Required Options:**

| Option                       | Description                             |
|------------------------------|-----------------------------------------|
| `-s, --specification <PATH>` | Path to the OpenAPI specification file  |
| `-o, --output <PATH>`        | Output directory for the client project |
| `-n, --name <NAME>`          | Name of the client project              |

**📱 Client-Specific Options:**

| Option                     | Description                                |
|----------------------------|--------------------------------------------|
| `--generation-mode <MODE>` | `TypedClient` or `EndpointPerOperation`    |
| `--client-granularity <G>` | `PerArea` (default) or `Single`; any other value is an error |
| `--client-name <NAME>`     | Explicit client type name (used verbatim; requires `Single`) |
| `--client-suffix <SUFFIX>` | Suffix for HTTP client class name          |
| `--no-oauth`               | Disable OAuth2 token management generation |
| `--no-extensible-enums`    | String enums as C# enums instead of extensible enums (see [Working with Extensible Enums](Working-with-Extensible-Enums)) |
| `--overlay <PATH>`         | An OpenAPI Overlay copied into the project and listed in the marker; repeat for several (see [Working with Overlays](Working-with-Overlays)) |
| `--client-project <NAME>`  | Override the client project name           |
| `--client-namespace <NS>`  | Override the client namespace (written to the marker file) |

**📝 Examples:**

```bash
# 📱 Generate client with TypedClient mode (default)
atc-rest-api-gen generate client \
  -s api.yaml \
  -o output/Demo.Client \
  -n Demo.Client

# 🎯 Generate client with EndpointPerOperation mode
atc-rest-api-gen generate client \
  -s api.yaml \
  -o output/Demo.Client \
  -n Demo.Client \
  --generation-mode EndpointPerOperation

# 📱 Generate a single named client for the whole specification
atc-rest-api-gen generate client \
  -s api.yaml \
  -o output/Demo.Client \
  -n Demo.Client \
  --client-granularity Single \
  --client-name DemoApiClient
```

### 🟦 generate client-typescript

Generates a TypeScript client from an OpenAPI specification. Supports both native `fetch` (zero dependencies) and `Axios`, with optional React Query hooks, Zod schemas, and npm package scaffolding.

> 💡 See [[Working with TypeScript Client]] for full documentation on the generated output, the `ApiResult` pattern, and framework integration.

```bash
atc-rest-api-gen generate client-typescript -s <PATH> -o <PATH> [options]
```

**📌 Required Options:**

| Option                       | Description                                               |
|------------------------------|-----------------------------------------------------------|
| `-s, --specification <PATH>` | Path to the OpenAPI specification file (YAML or JSON)     |
| `-o, --output <PATH>`        | Output directory for the generated TypeScript files       |

**🟦 TypeScript-Specific Options:**

| Option                 | Description                                                             | Default     |
|------------------------|-------------------------------------------------------------------------|-------------|
| `--enum-style <STYLE>` | Enum generation style: `Union` or `Enum`                               | `Union`     |
| `--enum-runtime-values` | For Union enums, also emit a runtime `{EnumName}Values` const array (`as const`) | |
| `--no-extensible-enums` | Close the Union enums and Zod enum schemas to the listed values (see [Working with Extensible Enums](Working-with-Extensible-Enums)) | |
| `--client-type <TYPE>` | HTTP client library: `Fetch` or `Axios`                                | `Fetch`     |
| `--hooks <STYLE>`      | Hook generation: `None`, `ReactQuery`, or `Swr`                        | `None`      |
| `--hooks-mode <MODE>`  | React Query variant: `Standard`, `Suspense`, or `Both` (only with `--hooks ReactQuery`; an error otherwise) | `Standard`  |
| `--naming-strategy`    | Property casing: `CamelCase`, `Original`, or `PascalCase`              | `CamelCase` |
| `--convert-dates`      | Map `date`/`date-time` to native `Date` type with auto-serialization   |             |
| `--no-readonly`        | Omit `readonly` modifier from model properties                         |             |
| `--zod`                | Generate Zod validation schemas alongside models and enums             |             |
| `--zod-runtime-validate` | Validate response payloads against Zod at runtime; adds `schemaMismatch` arm. Implies `--zod` |             |
| `--branded-ids`        | Emit nominal types for `string + format: uuid` properties ending in `Id` |             |
| `--msw`                | Generate Mock Service Worker handlers for frontend testing             |             |
| `--scaffold`           | Generate `package.json` and `tsconfig.json` for npm package            |             |
| `--package-name`       | Override package name (default: derived from OpenAPI `info.title`)     |             |
| `--package-version`    | Override package version                                                | `0.1.0`     |
| `--no-strict`          | Only the OpenAPI parser's errors and structural checks, not the ATC rules|             |
| `--overlay <PATH>`     | An OpenAPI Overlay applied to the specification first; repeat for several (see [Working with Overlays](Working-with-Overlays)) |             |
| `--options <PATH>`     | Path to `ApiGeneratorOptions.json` (auto-discovered when not given); its `general` settings apply - `validateSpecificationStrategy`, `includeDeprecated`, `overlays` (before the `--overlay` ones) - and a flag wins over the file |             |
| `--include-deprecated` | Include deprecated operations and schemas in generated code             |             |
| `--dry-run`            | Preview what would be generated without writing any files               |             |
| `--watch`              | Watch the spec file for changes and re-generate automatically           |             |

**📝 Examples:**

```bash
# 🟦 Generate TypeScript client with default settings (fetch, union enums)
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api

# ⚛️ Generate with React Query hooks
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --hooks ReactQuery

# 🔀 Generate Axios client with hooks and Zod
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --client-type Axios --hooks ReactQuery --zod

# 📦 Generate as a standalone npm package
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./my-api-client \
  --scaffold --package-name @myorg/api-client --package-version 1.0.0

# 📅 Generate with Date conversion and mutable models
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --convert-dates --no-readonly

# 🪪 Branded IDs + runtime Zod validation — compile-time + runtime safety
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --branded-ids --zod-runtime-validate --hooks ReactQuery

# 🎭 Suspense-boundary friendly — useSuspenseQuery only
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --hooks ReactQuery --hooks-mode Suspense

# 🧪 MSW handlers + hooks — for tests and storybook
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --msw --hooks ReactQuery

# 👀 Dry run — preview counts without writing files
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --dry-run

# 👁️ Watch mode — re-generate on spec changes (Ctrl+C to stop)
atc-rest-api-gen generate client-typescript \
  -s api.yaml \
  -o ./src/api \
  --watch
```

**📂 Generated Output Structure:**

```
output/
├── client/                    # Per-segment typed client classes
│   ├── ApiClient.ts           # Base HTTP client (fetch or Axios, with interceptors)
│   ├── ApiService.ts          # Root orchestrator aggregating all clients
│   ├── AccountsClient.ts
│   ├── UsersClient.ts
│   └── index.ts
├── models/                    # Interface per OpenAPI schema
│   ├── Account.ts
│   ├── Account.zod.ts         # (with --zod)
│   ├── User.ts
│   └── index.ts
├── enums/                     # Union types or TS enums
│   ├── UserRole.ts
│   ├── UserRole.zod.ts        # (with --zod)
│   └── index.ts
├── errors/                    # Error classes (ApiError, ValidationError)
│   └── index.ts
├── types/                     # ApiResult discriminated union + type guards
│   └── index.ts
├── hooks/                     # (with --hooks ReactQuery or Swr)
│   ├── ApiProvider.ts         # React context provider
│   ├── useApiService.ts       # Hook to access ApiService
│   ├── useAccounts.ts         # Per-segment hooks with query key factories
│   └── index.ts
├── package.json               # (with --scaffold)
├── tsconfig.json              # (with --scaffold)
└── index.ts                   # Root barrel export
```

---

## ⚙️ Options Commands

### 📝 options create

Creates a default `ApiGeneratorOptions.json` file.

```bash
atc-rest-api-gen options create -o <PATH> [--force]
```

**⚙️ Options:**

| Option                | Description                                     |
|-----------------------|-------------------------------------------------|
| `-o, --output <PATH>` | **(Required)** Output path for the options file |
| `--force`             | Overwrite existing file if present              |

### ✅ options validate

Validates an existing `ApiGeneratorOptions.json` file.

```bash
atc-rest-api-gen options validate -o <PATH>
```

---

## 🔄 Migration Commands

These commands help migrate projects from the old `atc-rest-api-generator` CLI tool to the new `Atc.Rest.Api.SourceGenerator`. See [[Migration Guide]] for a complete walkthrough.

### 🔍 migrate validate

Checks if a project is eligible for migration and reports what changes will be made. A referenced Atc.Rest.MinimalApi
older than 3.0.0 or Atc.Rest.Client older than 2.7.0 is a warning: the generated code needs them, and the first build
stops with `ATC_API_DEP013` / `ATC_API_DEP011` until they are updated.

```bash
atc-rest-api-gen migrate validate -s <PATH> [--solution <PATH>] [options]
```

**⚙️ Options:**

| Option                   | Description                                              |
|--------------------------|----------------------------------------------------------|
| `-s, --specification <PATH>` | **(Required)** Path to OpenAPI specification file |
| `--solution <PATH>` | Solution file (.sln/.slnx) or its directory. Default: the nearest folder with a .sln/.slnx above the specification, then above the current directory |
| `--verbose`              | Show detailed validation output                          |
| `--output-report <PATH>` | Save validation report to file                           |

**📝 Examples:**

```bash
# 🔍 Validate migration readiness
atc-rest-api-gen migrate validate -s D:\Code\MyProject\src\Specs\api.yaml

# 📋 Validate with detailed output
atc-rest-api-gen migrate validate -s ./my-project/api.yaml --verbose
```

### 🔄 migrate execute

Performs the actual migration from the old CLI generator to the source generator.

```bash
atc-rest-api-gen migrate execute -s <PATH> [--solution <PATH>] [options]
```

**⚙️ Options:**

| Option                  | Description                                            |
|-------------------------|--------------------------------------------------------|
| `-s, --specification <PATH>` | **(Required)** Path to OpenAPI specification file |
| `--solution <PATH>` | Solution file (.sln/.slnx) or its directory. Default: the nearest folder with a .sln/.slnx above the specification, then above the current directory |
| `--dry-run`             | Preview changes without executing (alias `--preview`)  |
| `--force`               | Skip confirmation prompts                              |
| `--client-project-suffix <SUFFIX>` | Client project suffix. Default `ApiClient`; use `Api.Client` for dot-separated names |
| `--http-client-name <NAME>` | The `httpClientName` written to the client marker file (HttpClientFactory registration) |

**📝 Examples:**

```bash
# 👀 Preview migration changes (recommended first step)
atc-rest-api-gen migrate execute -s ./my-project/api.yaml --dry-run

# 🔄 Execute migration
atc-rest-api-gen migrate execute -s ./my-project/api.yaml

# ⚡ Execute migration without prompts
atc-rest-api-gen migrate execute -s ./my-project/api.yaml --force
```

**📦 What Migration Does:**

1. Creates marker files (`.atc-rest-api-server`, `.atc-rest-api-client`, `.atc-rest-api-server-handlers`)
2. Updates project files with the source generator package reference - with Central Package Management (`Directory.Packages.props`) the references stay versionless and the versions go to the props file
3. Renames projects (`*.Api.Generated` → `*.Api.Contracts`, `*.ApiClient.Generated` → `*.ApiClient`)
4. Deletes the old generated code (files with the old generator's header); hand-written files found there are kept and listed
5. Rewrites the old contracts namespaces (`{Project}.Api.Generated.Contracts[.{Segment}]`) in **every** project of the solution: a `using` of a segment becomes the namespaces it has now (`.Models`, `.Handlers`, `.Parameters`, `.Results`), a qualified type goes to the namespace of its kind. Your own namespaces in the old project (`…Api.Generated.Extensions`) are left alone
6. Migrates parameter names in handler implementations
7. Lists, for you to review: the packages the source generator makes obsolete (`Atc.Rest.Extended`) with the dependencies they brought in, and code written for the old call shapes - a factory called with an argument it no longer takes or a string where it takes a model, a property used in its old casing

---

## 📋 ApiGeneratorOptions.json Configuration

`generate server` and `generate client` take their defaults from an optional `ApiGeneratorOptions.json` (`generate client-typescript` its `general` settings) (looked up via `--options`, then next to the specification, the current directory and the tool's folder; a CLI flag wins over the file). `options create` writes one with every default and `options validate` checks it. The file, every setting, its CLI flag and the namespace rules are described in [[Working with Configuration]].

---

## 🔄 CLI vs Source Generator

For **C# projects**, the CLI is a **setup tool** — it creates project scaffolds and marker files that trigger the Roslyn source generator at build time. The actual C# code generation happens when you run `dotnet build`.

For **TypeScript projects**, the CLI is the **code generator itself** — `generate client-typescript` directly produces TypeScript files that you commit to source control and regenerate when the spec changes.

**C# workflow:**

1. ✅ **Validates** your OpenAPI specification
2. 📁 **Creates** project scaffolds with correct structure
3. ⚙️ **Configures** marker files that trigger the source generator
4. 📝 **Generates** `.csproj` files with proper references

### 🔄 Workflow

```text
┌────────────────────────────────────────────────────────────────────┐
│                     🛠️ atc-rest-api-gen CLI                   │
│                                                               │
│  1. ✅ Validates OpenAPI specification                        │
│  2. 📁 Creates project directories                            │
│  3. 📄 Configures specification file references (see below)   │
│  4. ⚙️ Creates marker files (.atc-rest-api-*)                 │
│  5. 📝 Creates .csproj files with source generator reference  │
└────────────────────────────────┬───────────────────────────────────┘
                                 │
                                 ▼
┌────────────────────────────────────────────────────────────────────┐
│                       🔨 dotnet build                         │
│                                                               │
│  1. 📖 Source generator reads marker file configuration       │
│  2. 📄 Source generator parses OpenAPI specification          │
│  3. ⚙️ Source generator emits C# code to obj/Generated/       │
│  4. 🔧 Compiler includes generated code in compilation        │
└────────────────────────────────────────────────────────────────────┘
```

### 📄 Specification File Handling

The CLI intelligently handles specification file placement to avoid duplication:

| Scenario | Behavior |
|----------|----------|
| **Spec inside output directory** | No copy needed - projects reference the existing file via relative paths |
| **Spec outside output directory** | Spec is copied to `ScriptsAndSpecifications/` folder in the output directory |

This ensures a **single source of truth** - the YAML specification exists in exactly one location, and all projects reference it via relative paths in their `AdditionalFiles` configuration.

---

## 🧭 General Behaviour

- An option a command does not have is an error (`Unknown option`), so a mistyped flag cannot be ignored silently.
- Every command that can preview takes `--dry-run`; `spec merge`, `spec split` and `migrate execute` also accept `--preview`.
- At start-up the CLI checks NuGet for a newer version of itself. Set `ATC_REST_API_GEN_NO_UPDATE_CHECK=1` to skip it; it is also skipped when `CI=true` (set by GitHub Actions, Azure Pipelines and most CI systems), for `--help`/`-h` and `--version`/`-v`, and when no command is given. The check never takes more than two seconds and is silent when NuGet cannot be reached or answers with something that is not its JSON.
- When NuGet cannot be reached, a scaffolded project references the generator version equal to the CLI's own version (they are released together), and only stable versions are ever picked from NuGet.

---

## 🔢 Exit Codes
| Code | Description                                       |
|------|---------------------------------------------------|
| `0`  | ✅ Success                                        |
| `1`  | ❌ Failure (validation errors, file errors, an unknown option or a missing argument, etc.) |
