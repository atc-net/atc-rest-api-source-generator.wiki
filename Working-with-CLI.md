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
├── validate
│   └── schema          # ✅ Validate an OpenAPI specification file
├── generate
│   ├── server          # 🖥️ Generate server contracts and domain handler scaffolds
│   └── client          # 📱 Generate a client project
├── options
│   ├── create          # 📝 Create a default ApiGeneratorOptions.json file
│   └── validate        # ✅ Validate an ApiGeneratorOptions.json file
└── migrate
    ├── validate        # 🔍 Check if a project can be migrated
    └── execute         # 🔄 Perform migration from old CLI generator
```

---

## ✅ Validate Commands

### validate schema

Validates an OpenAPI specification file against the ATC validation rules.

```bash
atc-rest-api-gen validate schema -s <PATH> [--no-strict]
```

**⚙️ Options:**

| Option                       | Description                                                          |
|------------------------------|----------------------------------------------------------------------|
| `-s, --specification <PATH>` | **(Required)** Path to the OpenAPI specification file (YAML or JSON) |
| `--no-strict`                | Disable strict validation mode                                       |

**📝 Examples:**

```bash
# ✅ Validate with strict mode (default)
atc-rest-api-gen validate schema -s api.yaml

# 📋 Validate with standard mode (less strict)
atc-rest-api-gen validate schema -s api.yaml --no-strict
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
| `--client-suffix <SUFFIX>` | Suffix for HTTP client class name          |
| `--no-oauth`               | Disable OAuth2 token management generation |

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
atc-rest-api-gen migrate validate -s <PATH> -p <PATH> [options]
```

**⚙️ Options:**

| Option                   | Description                                              |
|--------------------------|----------------------------------------------------------|
| `-s, --solution <PATH>`  | **(Required)** Path to solution file or root directory   |
| `-p, --spec <PATH>`      | **(Required)** Path to OpenAPI specification file        |
| `--verbose`              | Show detailed validation output                          |
| `--output-report <PATH>` | Save validation report to file                           |

**📝 Examples:**

```bash
# 🔍 Validate migration readiness
atc-rest-api-gen migrate validate -s D:\Code\MyProject -p src\Specs\api.yaml

# 📋 Validate with detailed output
atc-rest-api-gen migrate validate -s ./my-project -p api.yaml --verbose
```

### 🔄 migrate execute

Performs the actual migration from the old CLI generator to the source generator.

```bash
atc-rest-api-gen migrate execute -s <PATH> -p <PATH> [options]
```

**⚙️ Options:**

| Option                  | Description                                            |
|-------------------------|--------------------------------------------------------|
| `-s, --solution <PATH>` | **(Required)** Path to solution file or root directory |
| `-p, --spec <PATH>`     | **(Required)** Path to OpenAPI specification file      |
| `--dry-run`             | Preview changes without executing                      |
| `--force`               | Skip confirmation prompts                              |

**📝 Examples:**

```bash
# 👀 Preview migration changes (recommended first step)
atc-rest-api-gen migrate execute -s ./my-project -p api.yaml --dry-run

# 🔄 Execute migration
atc-rest-api-gen migrate execute -s ./my-project -p api.yaml

# ⚡ Execute migration without prompts
atc-rest-api-gen migrate execute -s ./my-project -p api.yaml --force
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
      "stubImplementation": "throw-not-implemented"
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

#### 📱 Client Options

| Option                         | Type    | Default         | Description                             |
|--------------------------------|---------|-----------------|-----------------------------------------|
| `namespace`                    | string? | `null`          | Custom namespace (null = auto-detect)   |
| `generationMode`               | enum    | `"TypedClient"` | `TypedClient` or `EndpointPerOperation` |
| `clientSuffix`                 | string  | `"Client"`      | HTTP client class name suffix           |
| `generateOAuthTokenManagement` | bool    | `true`          | Generate OAuth2 token management        |

---

## 🔄 CLI vs Source Generator

The `atc-rest-api-gen` CLI is a **setup tool**, not a code generator itself. It:

1. ✅ **Validates** your OpenAPI specification
2. 📁 **Creates** project scaffolds with correct structure
3. ⚙️ **Configures** marker files that trigger the source generator
4. 📝 **Generates** `.csproj` files with proper references

The actual code generation happens when you run `dotnet build` on the created projects.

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
