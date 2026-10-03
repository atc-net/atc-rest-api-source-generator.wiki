# 🛠️ Working with the `atc-rest-api-gen` CLI

The `atc-rest-api-gen` CLI tool provides a command-line interface for setting up projects that use the `Atc.Rest.Api.SourceGenerator`. It validates OpenAPI specifications, creates project scaffolds, and manages configuration files.

## 📦 Installation

```bash
# Install as a global tool
dotnet tool install -g atc-rest-api-gen

# Or run directly from source
dotnet run --project src/Atc.Rest.Api.Generator.Cli/Atc.Rest.Api.Generator.Cli.csproj -- <commands>
```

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
| `--no-strict`                | Disable strict validation mode (skip the additional naming convention checks)                     |
| `--multi-part`               | Find the part files (`{Base}_*.yaml`) next to the specification and merge them before validating  |
| `--files <LIST>`             | Comma-separated list of files to validate as one multi-part specification (no auto-discovery)     |

**📝 Examples:**

```bash
# ✅ Validate with strict mode (default)
atc-rest-api-gen spec validate -s api.yaml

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
| `--preview`                  | Show the merged output without writing the file                                                         |

**📝 Examples:**

```bash
atc-rest-api-gen spec merge -s api.yaml -o merged.yaml
atc-rest-api-gen spec merge -s api.yaml -o merged.yaml --validate
atc-rest-api-gen spec merge --files api.yaml,api_Users.yaml,api_Orders.yaml -o merged.yaml
atc-rest-api-gen spec merge -s api.yaml --preview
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
| `--strategy <STRATEGY>`      | `ByTag` (default), `ByPathSegment` or `ByDomain`                                      |
| `--extract-common`           | Put schemas used by several parts in a `{Base}_Common.yaml` file (the default)        |
| `--no-extract-common`        | Keep schemas used by several parts in the base file                                   |
| `--min-operations <N>`       | Minimum operations per part file; smaller groups go to an `Other` part (default `2`)   |
| `--preview`                  | Show the split without writing files                                                  |

**📝 Examples:**

```bash
atc-rest-api-gen spec split -s api.yaml -o ./parts
atc-rest-api-gen spec split -s api.yaml -o ./parts --strategy ByPathSegment
atc-rest-api-gen spec split -s api.yaml -o ./parts --no-extract-common
atc-rest-api-gen spec split -s api.yaml --preview
```

---

## ⚙️ Generate Commands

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
| `--include-deprecated`    | Include deprecated operations and schemas |
| `--namespace <NAMESPACE>` | Custom namespace prefix                   |

**🖥️ Server-Specific Options:**

| Option                             | Description                                                  |
|------------------------------------|--------------------------------------------------------------|
| `--sub-folder-strategy <STRATEGY>` | `None`, `FirstPathSegment`, or `OpenApiTag`                  |
| `--versioning-strategy <STRATEGY>` | `None`, `QueryString`, `Header`, `UrlSegment`, or `Combined` |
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
| `--client-granularity <G>` | `PerArea` (default) or `Single`            |
| `--client-name <NAME>`     | Explicit client type name (used verbatim; requires `Single`) |
| `--client-suffix <SUFFIX>` | Suffix for HTTP client class name          |
| `--no-oauth`               | Disable OAuth2 token management generation |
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
| `--options <PATH>`     | Path to `ApiGeneratorOptions.json` (auto-discovered if not specified)   |             |
| `--enum-style <STYLE>` | Enum generation style: `Union` or `Enum`                               | `Union`     |
| `--enum-runtime-values` | For Union enums, also emit a runtime `{EnumName}Values` const array (`as const`) | |
| `--client-type <TYPE>` | HTTP client library: `Fetch` or `Axios`                                | `Fetch`     |
| `--hooks <STYLE>`      | Hook generation: `None`, `ReactQuery`, or `Swr`                        | `None`      |
| `--hooks-mode <MODE>`  | React Query variant: `Standard`, `Suspense`, or `Both`                 | `Standard`  |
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
| `--no-strict`          | Disable strict validation mode (skip naming convention checks)          |             |
| `--include-deprecated` | Include deprecated operations and schemas in generated code             |             |
| `--report`             | Generate a `.generation-report.md` file in the output directory         |             |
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

Checks if a project is eligible for migration and reports what changes will be made.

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
| `--dry-run`             | Preview changes without executing                      |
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
2. Updates project files with source generator package reference
3. Renames projects (`*.Api.Generated` → `*.Api.Contracts`, `*.ApiClient.Generated` → `*.ApiClient`)
4. Deletes old generated code folders (`Contracts/`, `Endpoints/`, etc.)
5. Updates namespace references in `GlobalUsings.cs`
6. Migrates parameter names in handler implementations

---

## 📋 ApiGeneratorOptions.json Configuration

The `ApiGeneratorOptions.json` file provides centralized configuration for all code generation settings. The CLI auto-discovers this file in:

1. 📍 Explicitly specified via `--options <PATH>`
2. 📂 Same directory as the OpenAPI specification
3. 📁 Parent directory of the specification
4. 📂 Current working directory

### 📄 Full Configuration Schema

```json
{
  "general": {
    "validateSpecificationStrategy": "Strict",
    "includeDeprecated": false,
    "removeNamespaceGroupSeparatorInGlobalUsings": false
  },
  "scaffolding": {
    "projectStructure": "ThreeProjects",
    "noCodingRules": false,
    "testFramework": "xunit",
    "targetFramework": "net10.0",
    "hostUi": "Scalar",
    "hostUiMode": "DevelopmentOnly"
  },
  "server": {
    "namespace": null,
    "subFolderStrategy": "FirstPathSegment",
    "useMinimalApiPackage": "auto",
    "useValidationFilter": "auto",
    "useGlobalErrorHandler": "auto",
    "versioningStrategy": "None",
    "defaultApiVersion": "1.0",
    "domain": {
      "generateHandlersOutput": "ApiHandlers",
      "subFolderStrategy": "None",
      "handlerSuffix": "Handler",
      "stubImplementation": "throw-not-implemented",
      "injectLogger": false
    }
  },
  "client": {
    "namespace": null,
    "generationMode": "TypedClient",
    "clientSuffix": "Client",
    "generateOAuthTokenManagement": true
  }
}
```

### 📚 Configuration Options Reference

#### 🔧 General Options

| Option                                      | Type | Default    | Description                                                  |
|---------------------------------------------|------|------------|--------------------------------------------------------------|
| `validateSpecificationStrategy`             | enum | `"Strict"` | `None`, `Standard`, or `Strict`                              |
| `includeDeprecated`                         | bool | `false`    | Include deprecated operations                                |
| `removeNamespaceGroupSeparatorInGlobalUsings` | bool | `false`    | Remove blank lines between namespace groups in GlobalUsings.cs |

#### 🏗️ Scaffolding Options

| Option             | Type   | Default             | Description                                        |
|--------------------|--------|---------------------|----------------------------------------------------|
| `projectStructure` | enum   | `"ThreeProjects"`   | `SingleProject`, `TwoProjects`, or `ThreeProjects` |
| `noCodingRules`    | bool   | `false`             | Skip ATC coding rules files                        |
| `testFramework`    | string | `"xunit"`           | Test framework for generated test project          |
| `targetFramework`  | string | `"net10.0"`         | Target framework                                   |
| `hostUi`           | enum   | `"Scalar"`          | `None`, `Swagger`, or `Scalar`                     |
| `hostUiMode`       | enum   | `"DevelopmentOnly"` | `DevelopmentOnly` or `Always`                      |

#### 🖥️ Server Options

| Option                 | Type    | Default              | Description                                               |
|------------------------|---------|----------------------|-----------------------------------------------------------|
| `namespace`            | string? | `null`               | Custom namespace (null = auto-detect)                     |
| `subFolderStrategy`    | enum    | `"FirstPathSegment"` | `None`, `FirstPathSegment`, `OpenApiTag`                  |
| `versioningStrategy`   | enum    | `"None"`             | `None`, `QueryString`, `Header`, `UrlSegment`, `Combined` |
| `defaultApiVersion`    | string  | `"1.0"`              | Default API version                                       |
| `useMinimalApiPackage` | enum    | `"auto"`             | `auto`, `enabled`, `disabled`                             |
| `useValidationFilter`  | enum    | `"auto"`             | `auto`, `enabled`, `disabled`                             |

#### 🏢 Server Domain Options

| Option                   | Type   | Default                   | Description                                           |
|--------------------------|--------|---------------------------|-------------------------------------------------------|
| `generateHandlersOutput` | string | `"ApiHandlers"`           | Output folder for handlers                            |
| `subFolderStrategy`      | enum   | `"None"`                  | `None`, `FirstPathSegment`, `OpenApiTag`              |
| `handlerSuffix`          | string | `"Handler"`               | Handler class name suffix                             |
| `stubImplementation`     | string | `"throw-not-implemented"` | `throw-not-implemented`, `error-501`, `default-value` |
| `injectLogger`           | bool   | `false`                   | Inject `ILogger<T>` into handler constructors         |
| `injectTracing`          | bool   | `false`                   | Inject `ActivitySource` for distributed tracing       |
| `maxLineLength`          | int    | `80`                      | Max line length for formatting (match ATC201 setting) |

#### 📱 Client Options

| Option                         | Type    | Default         | Description                             |
|--------------------------------|---------|-----------------|-----------------------------------------|
| `namespace`                    | string? | `null`          | Custom namespace (null = auto-detect)   |
| `generationMode`               | enum    | `"TypedClient"` | `TypedClient` or `EndpointPerOperation` |
| `clientGranularity`            | enum    | `"PerArea"`     | `PerArea` or `Single`                   |
| `clientName`                   | string? | `null`          | Explicit client type name (verbatim)    |
| `clientSuffix`                 | string  | `"Client"`      | HTTP client class name suffix           |
| `generateOAuthTokenManagement` | bool    | `true`          | Generate OAuth2 token management        |

> 💡 **Tip**: `clientGranularity` and `clientName` are written into the `.atc-rest-api-client` marker file and applied by the source generator at build time. See [[Marker Files]] for the resulting namespace layout.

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

## 🔢 Exit Codes

| Code | Description                                       |
|------|---------------------------------------------------|
| `0`  | ✅ Success                                        |
| `1`  | ❌ Failure (validation errors, file errors, etc.) |
