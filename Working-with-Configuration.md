# ⚙️ Working with Configuration

This guide covers the `ApiGeneratorOptions.json` file and the CLI commands that manage it.

---

## 📄 ApiGeneratorOptions.json

`ApiGeneratorOptions.json` holds the defaults for the CLI's `generate server` and `generate client` commands. Those
commands write the values into the marker files (`.atc-rest-api-server`, `.atc-rest-api-server-handlers`,
`.atc-rest-api-client`), and the build reads only the marker files. The source generator never reads the options file.

```
ApiGeneratorOptions.json ──► atc-rest-api-gen generate server/client ──► marker files ──► dotnet build
          (optional)              (CLI flags win over the file)          (the generator's only input)
```

> 💡 To change a project that is already set up, edit its marker file. See [[Marker Files]] for every marker setting,
> including the ones the options file does not have (health checks, `includePaths`, `strictRequiredProperties`,
> `preferXml`, ...). `generate client-typescript` reads the `general` settings of the options file - the validation
> strategy, `includeDeprecated` and `overlays` - and writes no marker.

### 🔍 Where the CLI looks for it

1. The path given with `--options` (a file, or a folder that contains `ApiGeneratorOptions.json`)
2. The folder of the specification (`-s`)
3. The current directory
4. The folder of the CLI tool

When no file is found, the defaults below are used. When a file is found but cannot be read (not valid JSON, or a value
of the wrong type such as an unknown enum value), or `--options` points to a file that does not exist, the command
stops with an error that names the file. It does not fall back to the defaults.

### 📝 Creating a Configuration File

```bash
# Create with defaults in the current directory
atc-rest-api-gen options create -o .

# Create at a specific path
atc-rest-api-gen options create -o ./config/ApiGeneratorOptions.json

# Overwrite existing file
atc-rest-api-gen options create -o . --force
```

### 📋 Default Configuration

This is what `options create` writes:

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-gen-options.schema.json",
  "general": {
    "validateSpecificationStrategy": "Strict",
    "includeDeprecated": false,
    "removeNamespaceGroupSeparatorInGlobalUsings": false,
    "overlays": []
  },
  "scaffolding": {
    "projectStructure": "ThreeProjects",
    "noCodingRules": false,
    "targetFramework": "net10.0",
    "hostUi": "Scalar",
    "hostUiMode": "DevelopmentOnly",
    "aspire": false
  },
  "server": {
    "subFolderStrategy": "FirstPathSegment",
    "useMinimalApiPackage": "Auto",
    "useValidationFilter": "Auto",
    "useGlobalErrorHandler": "Auto",
    "versioningStrategy": "None",
    "defaultApiVersion": "1.0",
    "versionQueryParameterName": "api-version",
    "versionHeaderName": "X-Api-Version",
    "versionRouteSegmentTemplate": "v{version:apiVersion}",
    "reportApiVersions": true,
    "assumeDefaultVersionWhenUnspecified": true,
    "domain": {
      "generateHandlersOutput": "ApiHandlers",
      "subFolderStrategy": "None",
      "handlerSuffix": "Handler",
      "stubImplementation": "throw-not-implemented"
    }
  },
  "client": {
    "generationMode": "TypedClient",
    "clientSuffix": "Client",
    "clientGranularity": "PerArea",
    "generateOAuthTokenManagement": true,
    "extensibleEnums": true
  }
}
```

Settings that have no value (`server.namespace`, `client.namespace`, `client.clientName` and the project names and
namespaces under `scaffolding`) are left out; add them when you need them.

The `$schema` line gives completion and validation in the editor (every setting with its description, default and
values); `options validate` accepts it.

---

## ✅ Validating Configuration

`options validate` checks the file and prints a summary:

```bash
# Validate options file in current directory
atc-rest-api-gen options validate -o .

# Validate a specific file
atc-rest-api-gen options validate -o ./config/ApiGeneratorOptions.json
```

### 🔍 What Gets Validated

| Check | Result |
|-------|--------|
| 📄 **File exists** | Error when the file is not found |
| 🔧 **JSON and value types** | Error when the file is not valid JSON or a value has the wrong type, including an unknown enum value (for example `"subFolderStrategy": "BySegment"`) |
| 📋 **Known properties** | Warning for every property the options file does not have, with its path (a misspelled name would otherwise be ignored) |
| 🔢 **`server.defaultApiVersion`** | Warning when it is not `major.minor` |
| 🏗️ **`server.domain.stubImplementation`** | Warning when it is not `throw-not-implemented`, `error-501` or `default-value` |
| ✏️ **Required names** | Warning when `server.domain.generateHandlersOutput`, `server.domain.handlerSuffix` or `client.clientSuffix` is empty |

Warnings do not fail the validation; errors do.

### 📊 Output Example

```
! Validation passed with 1 warning(s):
  Unknown property 'server.domain.handlerSufix' is ignored.

Configuration summary:
┌───────────────┬───────────────────────────────┬───────────────────────┐
│ Section       │ Setting                       │ Value                 │
├───────────────┼───────────────────────────────┼───────────────────────┤
│ general       │ validateSpecificationStrategy │ Strict                │
│ general       │ includeDeprecated             │ False                 │
│ server        │ namespace                     │ (auto-detect)         │
│ server        │ subFolderStrategy             │ FirstPathSegment      │
│ server        │ versioningStrategy            │ None                  │
│ server        │ defaultApiVersion             │ 1.0                   │
│ server.domain │ generateHandlersOutput        │ ApiHandlers           │
│ server.domain │ handlerSuffix                 │ Handler               │
│ server.domain │ stubImplementation            │ throw-not-implemented │
│ client        │ namespace                     │ (auto-detect)         │
│ client        │ generationMode                │ TypedClient           │
│ client        │ clientSuffix                  │ Client                │
│ client        │ clientGranularity             │ PerArea               │
│ client        │ clientName                    │ (derived)             │
│ client        │ generateOAuthTokenManagement  │ True                  │
│ client        │ extensibleEnums               │ True                  │
└───────────────┴───────────────────────────────┴───────────────────────┘
```

---

## 🔧 Configuration Reference

The **CLI flag** column names the flag of `generate server` / `generate client` that overrides the setting. A flag
always wins over the file.

### 📋 General Section

| Setting | Type | Default | CLI flag | Description |
|---------|------|---------|----------|-------------|
| `validateSpecificationStrategy` | enum | `Strict` | `--no-strict` (sets `Standard`) | `None` (no checks), `Standard` (the OpenAPI parser's errors and structural checks), `Strict` (also the ATC rules: naming, security, schemas, operations) |
| `includeDeprecated` | bool | `false` | `--include-deprecated` | Generate deprecated operations and schemas |
| `removeNamespaceGroupSeparatorInGlobalUsings` | bool | `false` | – | Remove the blank lines between namespace groups in `GlobalUsings.cs` |
| `overlays` | string[] | none | `--overlay` (adds to them) | [OpenAPI Overlay](Working-with-Overlays) files applied to the specification first, in the order listed and before the `--overlay` files of the command line. Paths are relative to the options file; a file that is not there stops the command. `generate server` and `generate client` copy them into the project and list them in the markers, as for `--overlay` |

### 🏗️ Scaffolding Section (`generate server`, `generate client`)

| Setting | Type | Default | CLI flag | Description |
|---------|------|---------|----------|-------------|
| `projectStructure` | enum | `ThreeProjects` | `--project-structure` | `SingleProject`, `TwoProjects` (host, contracts + domain) or `ThreeProjects` (host, contracts, domain) |
| `noCodingRules` | bool | `false` | `--no-coding-rules` | Do not add the ATC coding rules files |
| `targetFramework` | string | `net10.0` | – | Target framework of the generated projects |
| `hostProjectName` | string | `{Name}.Api` | `--host-project` | Host project name (`TwoProjects`, `ThreeProjects`) |
| `contractsProjectName` | string | `{Name}.Api.Contracts` (`{Name}.Api` for one project) | `--contracts-project` | Contracts project name (`SingleProject`, `ThreeProjects`; `TwoProjects` keeps the contracts in the domain project) |
| `domainProjectName` | string | `{Name}.Domain` | `--domain-project` | Domain project name (`TwoProjects`, `ThreeProjects`) |
| `hostNamespace` | string | the project name | `--host-namespace` | `RootNamespace` of the host project |
| `contractsNamespace` | string | see [Namespaces](#️-namespaces) | `--contracts-namespace` | Namespace written to the server marker |
| `domainNamespace` | string | see [Namespaces](#️-namespaces) | `--domain-namespace` | Namespace written to the handlers marker |
| `hostUi` | enum | `Scalar` | `--host-ui` | `None`, `Swagger` or `Scalar` |
| `hostUiMode` | enum | `DevelopmentOnly` | `--host-ui-mode` | `DevelopmentOnly` or `Always` |
| `aspire` | bool | `false` | `--aspire` | Also create an Aspire AppHost project (`{Name}.Aspire`) |
| `clientProjectName` | string | `--name` | `--client-project` | Project name used by `generate client` |
| `clientNamespace` | string | see [Namespaces](#️-namespaces) | `--client-namespace` | Namespace written to the client marker by `generate client` |

### 🖥️ Server Section

| Setting | Type | Default | CLI flag | Description |
|---------|------|---------|----------|-------------|
| `namespace` | string | derived from `--name` | `--namespace` | Namespace written to the server and handlers markers, see [Namespaces](#️-namespaces) |
| `subFolderStrategy` | enum | `FirstPathSegment` | `--sub-folder-strategy` | `None`, `FirstPathSegment` or `OpenApiTag` |
| `useMinimalApiPackage` | enum | `Auto` | – | `Auto`, `Enabled` or `Disabled`: use `Atc.Rest.MinimalApi` (`Auto` detects the package reference) |
| `useValidationFilter` | enum | `Auto` | – | `Auto`, `Enabled` or `Disabled`: the validation filter on endpoints with parameters |
| `useGlobalErrorHandler` | enum | `Auto` | – | `Auto`, `Enabled` or `Disabled`: the `GlobalErrorHandlingMiddleware` setup |
| `versioningStrategy` | enum | `None` | `--versioning-strategy` | `None`, `QueryString`, `UrlSegment` or `Header` (see [Working with Versioning](Working-with-Versioning)) |
| `defaultApiVersion` | string | `"1.0"` | `--default-api-version` | Default API version (`major.minor`) |
| `versionQueryParameterName` | string | `"api-version"` | – | Query parameter for `QueryString` versioning |
| `versionHeaderName` | string | `"X-Api-Version"` | – | Header for `Header` versioning |
| `versionRouteSegmentTemplate` | string | `"v{version:apiVersion}"` | – | Route segment for `UrlSegment` versioning |
| `reportApiVersions` | bool | `true` | – | Report the supported and deprecated versions in response headers |
| `assumeDefaultVersionWhenUnspecified` | bool | `true` | – | Use the default version when a request has none (`QueryString` and `Header`) |

### 🏢 Server Domain Section (`server.domain`)

| Setting | Type | Default | CLI flag | Description |
|---------|------|---------|----------|-------------|
| `generateHandlersOutput` | string | `"ApiHandlers"` | – | Folder for the handler scaffolds, relative to the domain project |
| `subFolderStrategy` | enum | `None` | – | `None`, `FirstPathSegment` or `OpenApiTag` for the handler files |
| `handlerSuffix` | string | `"Handler"` | `--handler-suffix` | Suffix of the handler class names |
| `stubImplementation` | string | `"throw-not-implemented"` | `--stub-implementation` | Body of a new handler: `throw-not-implemented`, `error-501` or `default-value` |

### 🔌 Client Section

| Setting | Type | Default | CLI flag | Description |
|---------|------|---------|----------|-------------|
| `namespace` | string | derived from `--name` | `--namespace` | Namespace written to the client marker, see [Namespaces](#️-namespaces) |
| `generationMode` | enum | `TypedClient` | `--generation-mode` | `TypedClient` or `EndpointPerOperation` (see [Working with CSharp Client](Working-with-CSharp-Client)) |
| `clientSuffix` | string | `"Client"` | `--client-suffix` | Suffix of the client class names |
| `clientGranularity` | enum | `PerArea` | `--client-granularity` | `PerArea` (one client per area) or `Single` (one client for the whole spec); any other value is an error |
| `clientName` | string | derived | `--client-name` | Client type name, used as-is (with `Single`) |
| `generateOAuthTokenManagement` | bool | `true` | `--no-oauth` (sets `false`) | Generate the OAuth2 token provider, handler and DI extensions |
| `extensibleEnums` | bool | `true` | `--no-extensible-enums` (sets `false`) | String enums as extensible enums: a value the specification does not list is kept instead of failing the response; `false` gives C# enums (see [Working with Extensible Enums](Working-with-Extensible-Enums)) |

### 🏷️ Namespaces

The namespace written to each marker is the first one that is set:

| Marker | Order |
|--------|-------|
| Server (`.atc-rest-api-server`) | `--contracts-namespace` → `scaffolding.contractsNamespace` → `--namespace` → `server.namespace` → derived from `--name` |
| Handlers (`.atc-rest-api-server-handlers`) | `--domain-namespace` → `scaffolding.domainNamespace` → `--namespace` → `server.namespace` → derived from `--name` |
| Client (`.atc-rest-api-client`) | `--client-namespace` → `scaffolding.clientNamespace` → `--namespace` → `client.namespace` → derived from `--name` |

"Derived from `--name`" drops the common project suffixes: `-n PizzaPlanet.Api.Contracts` gives `PizzaPlanet`.

---

## 🔄 Marker Files vs Options File

| | Marker files | ApiGeneratorOptions.json |
|---|---|---|
| **Read by** | The source generator, on every build | The CLI, when it creates or updates projects |
| **Scope** | One project each | Every project the CLI command creates |
| **Settings** | All generator settings ([Marker Files](Marker-Files)) | The subset above, plus the scaffolding choices |
| **To change a generated project** | Edit the marker file and build | Has no effect until the CLI runs again |

---

## 🔗 Related Guides

- [[Marker Files]] — Marker file configuration reference
- [[Working with CLI]] — Every CLI command and flag
- [[Working with OpenAPI]] — OpenAPI specification patterns
- [[Working with Versioning]] — API versioning configuration
- [[Working with Security]] — Security scheme configuration
