# 📄 Working with Multi-Part Specifications

This guide explains how to split large OpenAPI specifications across multiple files and use the `spec merge` and `spec split` CLI commands.

## 🌟 Overview

Large APIs with many endpoints become difficult to manage in a single YAML file. Multi-part specifications let teams work on different API domains independently while the generator automatically merges them at build time.

```
MyApi.yaml                    # Base file (info, servers, security)
MyApi_Accounts.yaml           # Account endpoints + schemas
MyApi_Users.yaml              # User endpoints + schemas
MyApi_Common.yaml             # Shared schemas (PaginatedResult, Error)
```

## 📂 File Naming Convention

Part files follow the pattern `{BaseName}_{PartName}.yaml`:

| Base File | Part Files |
|-----------|-----------|
| `MyApi.yaml` | `MyApi_Accounts.yaml`, `MyApi_Users.yaml`, `MyApi_Common.yaml` |
| `PetStore.yaml` | `PetStore_Pets.yaml`, `PetStore_Store.yaml` |

The generator auto-discovers part files by this naming convention.

## 🔧 Setting Up Multi-Part Specs

### 1. Split an Existing Spec

```bash
atc-rest-api-gen spec split \
  -s MyApi.yaml \
  -o ./specs/ \
  --strategy ByPathSegment
```

The files merge back into exactly the document you split (the build, `spec merge` and the CLI generators all merge
the same way). Every path, operation, component, webhook, tag, security requirement and extension is kept, and the
files are written in the specification's own OpenAPI version.

**Split strategies:**

| Strategy | Groups by |
|----------|-----------|
| `ByTag` (default) | the operation's first tag (`Untagged` when it has none) |
| `ByPathSegment` | the first path segment, skipping version and parameter segments (`/v1/users/{id}` → `Users`) |
| `ByDomain` | the first tag, else the first path segment |

**Options:**

| Option | Description |
|--------|-------------|
| `--dry-run` (or `--preview`) | show the split without writing files |
| `--extract-common` / `--no-extract-common` | schemas several parts share go to `MyApi_Common.yaml` (default) / stay in the base file |
| `--min-operations <N>` | groups with fewer than N operations (default 2) are put together in an `Other` part; a single small group keeps its name |

**What goes where:**

- **A path is never split.** When a path's operations belong to different groups (e.g. `GET /pets` tagged `Pets`,
  `POST /pets` tagged `Admin`), the whole path goes to the group most of its operations belong to, and the split
  reports `ATC_API_MPT011`. The same path in two part files would be a merge conflict.
- **A schema only one part uses** (directly, or through other schemas) moves to that part.
- **A schema several parts use** moves to `MyApi_Common.yaml`, or stays in the base file with `--no-extract-common`.
- **Everything else stays in the base file:** `info`, `servers`, `security`, `tags`, webhooks, extensions, every
  other component (parameters, responses, request bodies, headers, security schemes, ...), the schemas those
  components or the webhooks use, and schemas nothing uses.

Parts are found by the `{Base}_{Part}.yaml` naming convention, so the base file needs no `x-multipart` block.

### 2. Base File Structure

After splitting, the base file contains the shared elements and no paths:

```yaml
# MyApi.yaml (base)
openapi: 3.1.1
info:
  title: My Demo API
  version: 1.0.0
servers:
  - url: /api/v1
paths: { }
components:
  schemas:
    Error:                # used by a component response below
      type: object
      properties:
        message:
          type: string
  responses:
    NotFound:
      description: Not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
security:
  - BearerAuth: [ ]
```

### 3. Part File Structure

Each part file contains only its domain's paths and schemas - no `info` (the merge takes it from the base file):

```yaml
# MyApi_Users.yaml (part)
openapi: 3.1.1
paths:
  /users:
    get:
      operationId: listUsers
      tags: [users]
      responses:
        '200':
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'

  /users/{userId}:
    get:
      operationId: getUserById
      tags: [users]
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

components:
  schemas:
    User:
      type: object
      required: [id, name, email]
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        email:
          type: string
```

## 🔄 Merge Command

Merge part files back into a single spec (for validation or external tools):

```bash
atc-rest-api-gen spec merge \
  -s MyApi.yaml \
  -o merged-output.yaml
```

### Merge Strategies

Configure how conflicts are handled in the marker file:

```json
{
  "multiPartConfiguration": {
    "enabled": true,
    "discovery": "auto",
    "pathsMergeStrategy": "ErrorOnDuplicate",
    "schemasMergeStrategy": "ErrorOnDuplicate",
    "parametersMergeStrategy": "MergeIfIdentical"
  }
}
```

| Strategy | Behavior |
|----------|----------|
| `ErrorOnDuplicate` | Fail if the same path / schema / parameter is defined in more than one file (default for paths and schemas) |
| `MergeIfIdentical` | Allow a duplicate only if the definitions are identical (default for parameters) |
| `FirstWins` | Keep the first definition (the base file, then the parts in order) |
| `LastWins` | Keep the last definition |
| `AppendUnique` | Same as `FirstWins` for paths, schemas and parameters |

The names are read ignoring case, and kebab-case works too (`last-wins`). A name the generator does not know is
reported as `ATC_API_GEN014` and `ErrorOnDuplicate` is used. (Before 3.0 any name made the whole marker fall back
to its defaults with `ATC_API_GEN013`.)

### Explicit Part Lists

For non-standard naming, specify parts explicitly:

> ⚠️ Explicit part lists (and an `x-multipart` block in the base file) are honored by the CLI - `spec merge` and
> `generate client-typescript`. The build (source generator) finds parts by the `{Base}_{Part}.yaml` naming
> convention only, and `generate client` copies the parts it would find; name the parts by the convention when the
> build must see them.

```json
{
  "multiPartConfiguration": {
    "discovery": "explicit",
    "parts": [
      "specs/accounts-api.yaml",
      "specs/users-api.yaml",
      "specs/shared-schemas.yaml"
    ]
  }
}
```

## ⚙️ Build-Time Merging

The source generator automatically merges part files during build — no manual merge step needed:

1. Generator detects `MyApi.yaml` as the base file
2. Discovers `MyApi_*.yaml` part files in the same directory
3. Merges paths, schemas, parameters, and tags
4. Applies the overlays the marker lists, to the merged document ([[Working with Overlays]])
5. Generates code from the merged document

> 💡 **Tip**: Run `spec merge` before committing to verify no merge conflicts.

### 🟦 TypeScript clients

`generate client-typescript` merges the same way (since 3.0): point `-s` at the base file and every
`MyApi_*.yaml` part (or the `x-multipart` list) is merged before the client is generated.

```bash
atc-rest-api-gen generate client-typescript -s MyApi.yaml -o ./src/api
# ✓ Merged 2 part file(s) into the specification
```

With `--watch`, a change to a part file regenerates the client too.

### 🧱 C# client project scaffold

`generate client` copies the part files next to the base file in the new project and adds each of them to
the `.csproj` as `AdditionalFiles` (since 3.0), so the source generator sees the whole specification on the first
build. Before 3.0, only the base file was copied, so the parts had to be copied and referenced by hand.

## 📦 Sample Project

See `sample/MultipartDemo/` for a working example with 6 part files across different API domains.

## ➡️ Next Steps

- [[Working with OpenAPI]] — YAML patterns and generated code
- [[Working with CLI]] — Full CLI command reference
- [[Marker Files]] — Configuration reference
