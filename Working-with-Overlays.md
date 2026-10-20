# 🩹 Working with Overlays

An **OpenAPI Overlay** is a small YAML (or JSON) file that changes an OpenAPI specification without editing it:
add an `operationId`, mark a property `required`, fix a `format`, remove a path, add an `x-` extension. The
generator applies the overlays a marker file lists **before** it validates and generates, in the build and in the
CLI. It is the way to work with a specification you do not own - a third-party API - and keep your fixes when the
vendor ships a new version.

```text
vendor.yaml  ──►  + vendor.overlay.yaml  ──►  validate  ──►  generate
(as downloaded)     (your fixes)
```

The overlay format is the OpenAPI Initiative's
[Overlay Specification](https://spec.openapis.org/overlay/latest.html), versions **1.0, 1.1 and 1.2**, so an overlay
written for another tool works here, and the other way round.

## 📑 Contents

- [❓ Why: patching a specification you do not own](#-why-patching-a-specification-you-do-not-own)
- [🚀 Quick start](#-quick-start)
- [🔌 Example: the Eloverblik client (names for every operation)](#-example-the-eloverblik-client-names-for-every-operation)
- [⚡ Example: the Monta client (a required id)](#-example-the-monta-client-a-required-id)
- [📝 Writing an overlay](#-writing-an-overlay)
- [🎯 JSONPath targets](#-jsonpath-targets)
- [🧩 Recipes](#-recipes)
- [🛠️ CLI](#️-cli)
- [🧾 Diagnostics](#-diagnostics)
- [❔ FAQ](#-faq)

---

## ❓ Why: patching a specification you do not own

Third-party specifications are often good enough for documentation but not for generating code: operations without
an `operationId`, ids that are always present but not `required`, timestamps without `format: date-time`, internal
endpoints you should not call. Without overlays there are two options, and both are bad:

- **Edit the vendor's file.** It works until the vendor publishes a new version: then every fix has to be found and
  made again, by hand, and one is forgotten.
- **Work around it in code.** `GetValueOrDefault()` on ids that cannot be null, and method names built from paths.

An overlay keeps the vendor's file exactly as downloaded and puts your fixes in a file of their own. A new version of
the specification is a file replace, and the fixes are applied again. When a fix no longer applies - the vendor
renamed the path - the build says so (`ATC_API_GEN017`).

Typical uses:

| You want to | An overlay does |
|---|---|
| Name the generated methods | `update: { operationId: getMeteringPoint }` on an operation |
| Get non-nullable properties | `update: [id]` on a schema's `required` list |
| Get `DateTimeOffset` / `Guid` instead of `string` | `update: { format: date-time }` on a property |
| Leave out endpoints you do not use | `remove: true` on a path |
| Add this generator's extensions without touching a contract others read | `update: { x-return-async-enumerable: true }`, `x-retry-*`, `x-ratelimit-*` |
| Turn an inline object into a named model | `copy` it into a new schema and point the property at it |

---

## 🚀 Quick start

1. Put the overlay next to the specification, for example `vendor.overlay.yaml`:

   ```yaml
   overlay: 1.2.0
   info:
     title: Our fixes to the vendor API
     version: 1.0.0
   actions:
     - target: $.paths['/api/devices/{id}'].get
       update:
         operationId: getDevice
   ```

2. List it in the marker file - the paths are relative to the marker, and the overlays are applied in this order:

   ```json
   {
     "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-client.schema.json",
     "generationMode": "EndpointPerOperation",
     "overlays": ["vendor.overlay.yaml"]
   }
   ```

3. Add it to the project's AdditionalFiles, like the specification:

   ```xml
   <ItemGroup>
     <AdditionalFiles Include="vendor.yaml" />
     <AdditionalFiles Include="vendor.overlay.yaml" />
     <AdditionalFiles Include=".atc-rest-api-client" />
   </ItemGroup>
   ```

4. Build. To see the specification the build generates from:

   ```bash
   atc-rest-api-gen spec overlay apply -s vendor.yaml --overlay vendor.overlay.yaml -o effective.yaml
   ```

`overlays` works in every marker: `.atc-rest-api-server`, `.atc-rest-api-server-handlers` and
`.atc-rest-api-client`. An overlay file is recognised by its content (an `overlay:` field and no `openapi:`), so it is
never taken for the specification or one of its parts, whatever its name. That holds for a JSON overlay written on one line too, and the `overlays` setting is read in any casing (`"Overlays"`), the endpoint injection included.

---

## 🔌 Example: the Eloverblik client (names for every operation)

The repository's samples generate a client for **Eloverblik**, the Danish electricity data hub's third-party API
(`sample/ThirdParty-EPO-Clients/Eloverblik.ThirdPartyApi.Client` and the TypedClient variant in
`sample/ThirdParty-Typed-Clients`). Its specification, `api-1.yaml`, is used exactly as Energinet publishes it - and
it has **no `operationId` at all**.

Without an overlay, the generator builds the names from the paths, and Strict validation fails:

```text
x ATC_API_OPR001  Missing operationId in path 'GET /thirdpartyapi/api/authorization/authorization/meteringpoints/{scope}/{identifier}'.
```

```csharp
// The names the client had, with validateSpecificationStrategy: Standard
IGetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierEndpoint endpoint;
var parameters = new GetThirdpartyapiApiAuthorizationAuthorizationMeteringpointsScopeIdentifierParameters(...);
await client.GetThirdpartyapiApiTokenAsync(cancellationToken);
```

The sample's overlay, `api-1.overlay.yaml`, names every operation:

```yaml
overlay: 1.2.0
info:
  title: Eloverblik third-party API - our fixes
  version: 1.0.0
extends: api-1.yaml
actions:
  - target: $.paths['/thirdpartyapi/api/authorization/authorization/meteringpoints/{scope}/{identifier}'].get
    update:
      operationId: getAuthorizedMeteringPoints
  - target: $.paths['/thirdpartyapi/api/meteringpoint/getdetails'].post
    update:
      operationId: getMeteringPointDetails
  - target: $.paths['/thirdpartyapi/api/token'].get
    update:
      operationId: getToken
  # … one action per operation, nine in all
```

```json
{
  "generationMode": "EndpointPerOperation",
  "namespace": "Eloverblik.Api.ThirdPartyApi",
  "httpClientName": "Eloverblik-ApiClient",
  "overlays": ["api-1.overlay.yaml"]
}
```

And the client reads like code someone wrote:

```csharp
IGetAuthorizedMeteringPointsEndpoint endpoint;
var parameters = new GetAuthorizedMeteringPointsParameters(scope, identifier);
await client.GetTokenAsync(cancellationToken);
```

`spec validate -s api-1.yaml --overlay api-1.overlay.yaml` now passes Strict validation (no errors; the warnings
are about the vendor's naming style). When Energinet publishes a new `api-1.yaml`, replace the file: the names stay.

---

## ⚡ Example: the Monta client (a required id)

The **Monta** Partner API sample (`sample/ThirdParty-EPO-Clients/MontaClient`) uses `Monta.yaml` as Monta publishes
it. Every Charge and Site the API returns has an `id`, but the specification leaves `id` out of their `required`
lists - so the generated property is a `long?`, and the sample's partial records had to unwrap it:

```csharp
// Before: Charge.cs
public partial record Charge : IEntity
{
    // The Monta specification leaves `id` optional on Charge, so the generated property is a long?
    long IEntity.Id => Id.GetValueOrDefault();
}
```

`Monta.overlay.yaml` adds `id` to both lists with one action - the JSONPath selects two schemas, and an `update` of an
array **appends** to it:

```yaml
overlay: 1.2.0
info:
  title: Monta Partner API - our fixes
  version: 1.0.0
extends: Monta.yaml
actions:
  - target: $.components.schemas['Charge','Site'].required
    description: Every Charge and Site the API returns has an id
    update: [id]
```

The generated `Id` is a `long` now, which implements `IEntity.Id` as it is:

```csharp
// After: Charge.cs
public partial record Charge : IEntity;
```

---

## 📝 Writing an overlay

```yaml
overlay: 1.2.0              # 1.0.x, 1.1.x or 1.2.x
info:
  title: What these fixes are   # required
  version: 1.0.0                # required
  description: Optional, CommonMark
extends: vendor.yaml        # optional: the document it is written for (informational)
components:                 # optional, 1.2: reusable actions
  actions:
    notFound:
      description: Adds a 404
      fields:
        update:
          '404':
            description: Not Found
actions:                    # required, applied in order, each to the result of the one before
  - target: $.paths['/pets/{id}'].get     # an RFC 9535 JSONPath
    description: Why this action exists   # optional; shown in diagnostics
    update: { operationId: getPet }       # merge this into each target node
  - target: $.paths['/pets/{id}'].delete
    remove: true                          # remove each target node
  - target: $.paths['/pets-v2']
    copy: $.paths['/pets']                # 1.1: merge the one node this selects into each target
  - $ref: '#/components/actions/notFound' # 1.2: a reusable action, at this target
    target: $.paths.*.get.responses
```

Fields starting with `x-` are allowed anywhere; any other unknown field is an error.

### How `update` (and `copy`) merge

| Target | `update` value | Result |
|---|---|---|
| an object | an object | merged: a new member is added, a primitive member is replaced, an array member is **concatenated**, an object member is merged the same way |
| an array | an array | the elements are **appended** |
| an array | an object or a primitive | it is appended as one element |
| a primitive | a primitive | replaced |
| anything else | | an error (`ATC_API_GEN016`) |

> ⚠️ **Arrays are concatenated, never replaced.** `update: { required: [id] }` adds `id` to the existing list. To
> replace a list (or to change an object property's type from an object to a `$ref`), `remove` it first, then
> `update` - two actions.

When a target selects several nodes, they must all be objects, all arrays or all primitives. An action whose target
selects nothing changes nothing - the specification calls that a success; the generator reports it as a warning,
because it is how a fix silently stops applying.

---

## 🎯 JSONPath targets

Targets are [RFC 9535](https://www.rfc-editor.org/rfc/rfc9535) JSONPath, implemented in full (the official compliance
test suite passes):

| JSONPath | Selects |
|---|---|
| `$.info` | the `info` object |
| `$.paths['/pets/{id}'].get` | one operation (a path needs the bracket form) |
| `$.paths.*.get` | every GET |
| `$.paths.*.*` | every member of every path item: the operations (and path-level `parameters` / `summary` where there are any) |
| `$.components.schemas['Charge','Site']` | two schemas |
| `$.paths.*[?@.operationId == 'listPets']` | the operation with that operationId |
| `$.paths.*[?@.deprecated == true]` | every deprecated operation |
| `$.paths.*.*.parameters[?@.name == 'api-version']` | that parameter, wherever it is declared |
| `$.paths.*.*.tags[?@ == 'Devices']` | the tag value itself (to replace it) |
| `$..properties[?@.format == 'date']` | every `format: date` property, at any depth |
| `$.components.schemas[?length(@.required) > 3]` | schemas with more than three required properties |

Filters support `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, existence tests (`[?@.x-internal]`), and the
functions `length()`, `count()`, `match()`, `search()` and `value()`. A JSONPath that is not valid RFC 9535 is an
error that names the position.

---

## 🧩 Recipes

**Remove internal endpoints:**

```yaml
- target: $.paths['/internal/diagnostics']
  remove: true
```

**Remove every operation tagged `internal`:**

```yaml
- target: $.paths.*[?@.tags[?@ == 'internal']]
  remove: true
```

**Rename a tag everywhere** (a primitive inside an array is replaced):

```yaml
- target: $.paths.*.*.tags[?@ == 'Devices']
  update: devices
```

**Turn an inline object into a named model** (the generator's Strict rules want `$ref`s):

```yaml
- target: $.components.schemas
  update:
    DeviceLocation:
      title: DeviceLocation
- target: $.components.schemas.DeviceLocation
  copy: $.components.schemas.Device.properties.location
- target: $.components.schemas.Device.properties.location
  remove: true
- target: $.components.schemas.Device.properties
  update:
    location:
      $ref: '#/components/schemas/DeviceLocation'
```

**Add a response to every operation** with a reusable action:

```yaml
components:
  actions:
    serviceUnavailable:
      fields:
        update:
          '503':
            description: Service Unavailable
actions:
  - $ref: '#/components/actions/serviceUnavailable'
    target: $.paths.*.*.responses
```

**Add this generator's extensions** without changing the contract other teams read:

```yaml
- target: $.paths['/devices/stream'].get
  update:
    x-return-async-enumerable: true
- target: $.paths['/orders'].post
  update:
    x-retry-enabled: true
```

The repository's `test/Scenarios/Overlays` scenario uses all of these at once.

---

## 🛠️ CLI

| Command | What it does |
|---|---|
| `atc-rest-api-gen spec overlay apply -s api.yaml --overlay a.yaml [--overlay b.yaml] -o effective.yaml` | Writes the specification the overlays make (YAML, or JSON for `-o *.json`) - what the build generates from. A multi-part specification is merged first |
| `atc-rest-api-gen spec validate -s api.yaml --overlay a.yaml` | Validates the specification with the overlays applied |
| `atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --overlay a.yaml` | Generates the TypeScript client from it |
| `atc-rest-api-gen generate client -s api.yaml -o ./MyClient -n MyClient --overlay a.yaml` | Copies the overlay into the project, lists it in the marker and in the AdditionalFiles |
| `atc-rest-api-gen generate server -s api.yaml -o . -n MyApi --overlay a.yaml` | Places the overlay next to the specification and lists it in the contracts and domain markers |

`--overlay` can be repeated; the overlays are applied in the order given. `generate server`, `generate client` and `generate client-typescript` also take the overlays of `ApiGeneratorOptions.json` - `"general": { "overlays": [ "vendor.overlay.yaml" ] }`, paths relative to that file - and apply them before the `--overlay` ones, so the fixes are written down once instead of on every command line.

---

## 🧾 Diagnostics

| Rule | Severity | When |
|---|---|---|
| `ATC_API_GEN015` | ❌ Error | The marker lists an overlay that is not an AdditionalFiles item |
| `ATC_API_GEN016` | ❌ Error | The overlay cannot be applied - the message names the file and `actions[n]` |
| `ATC_API_GEN017` | ⚠️ Warning | An action's target selects nothing, so the fix no longer applies |
| `ATC_API_GEN018` | ℹ️ Info | An overlay file is an AdditionalFiles item but no marker lists it |

With an error nothing is generated, so a broken overlay never produces code from a half-fixed specification.
The positions in validation diagnostics refer to the effective specification - the one that exists only after the
overlays - not to your files; write it with `spec overlay apply` to look at it.

---

## ❔ FAQ

**Is the specification changed on disk?**
No. The overlays are applied in memory, during the build; your files stay as they are.

**In which order are overlays and multi-part files applied?**
The parts are merged first, then the overlays are applied to the merged document, so an overlay can change what
any part contributed.

**Does an overlay change the generated code when it changes nothing?**
No - an overlay whose actions select nothing generates exactly the same code as no overlay (the test suite proves it
for every scenario).

**Can I use overlays for my own API?**
You can - for example to keep generator-specific `x-` extensions out of the contract you publish - but if you own the
specification, editing it is usually simpler.

See also [[Working with OpenAPI]], [[Marker Files]], [[Working with CLI]], [[Working with Multi-Part Specs]] and
[[FAQ and Troubleshooting]].