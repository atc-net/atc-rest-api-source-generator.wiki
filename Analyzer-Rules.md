# 📋 Analyzer Rules Reference

Every diagnostic the generator reports: **167 rule ids in 19 categories** (a few numbers are unused where a rule was
retired). Each has a severity you can change - for a rule about the specification in the marker file, not in
`.editorconfig` (see [Suppressing Rules](#-suppressing-rules)) - and a link from the build output to its entry here.

## 🔢 Rule ID Format

All rule IDs follow the pattern: `ATC_API_[CAT][NNN]`

- **ATC_API** - Prefix for all rules
- **[CAT]** - 3-letter category code
- **[NNN]** - 3-digit rule number

A rule about the specification is reported **where it applies**: a rule about an operation on the operation's method key (`get:`), one about a path item on the path (`/pets/{id}:`), one about a component schema on its name - in YAML and JSON, and in the part file of a multi-part specification that declares it - so the IDE's error list takes you there. A rule about the document as a whole stays on its first line.

### 🧭 With `includePaths` / `excludePaths`

With a path filter in the marker, a rule about a path or an operation judges **only the operations the filter keeps** -
the ones that are generated - for a single file and a multi-part specification alike, under every strategy. An
operation the filter leaves out reports nothing, and an error there no longer stops the generation of the rest (an
unbindable parameter, `ATC_API_OPR037`, is an error to a server). This covers the operation, parameter, response,
path-template, security-requirement, naming, rate-limit, retry, streaming and caching rules, a `$ref` or a constraint
an operation declares inline, a path without its leading `/` (`ATC_API_PTH001`), and the generator's own
`ATC_API_SRV002`, `ATC_API_OPR035` and `ATC_API_DEP014` (a file upload on a left-out path does not need
Atc.Rest.Client).

```json
{ "excludePaths": ["/admin/**"] }
```

```yaml
paths:
  /things:            # generated, and judged
    get: ...
  /admin/things:      # left out: not judged - no ATC_API_OPR037, the server is generated
    get:
      parameters:
        - name: filter
          in: query
          schema: { type: object, properties: { name: { type: string } } }
```

A rule about the document itself still judges all of it: the component schemas (every one is generated, whatever the
filter keeps - so `ATC_API_SCH022` reports a schema only a left-out operation uses, and its model is generated), the
servers, the webhooks, `x-signalr-hubs`, the reader's own errors and warnings, the spec-version rules (VER, which read
the specification's text) and `ATC_API_PTH002` (a document without operations - a filter that keeps none does not make
it one). `ATC_API_SCH029` judges the directions a schema is used in by the generated operations, as its model does.

## 📑 Categories

| Category        | Code   | Description                                  |
|-----------------|--------|----------------------------------------------|
| ⚙️ Generation   | GEN    | Code generation errors and warnings          |
| 📦 Dependencies | DEP    | Package/assembly dependency requirements     |
| ✅ Validation   | VAL    | OpenAPI specification parsing and validation |
| 📝 Naming       | NAM    | Naming convention rules                      |
| 🔒 Security     | SEC    | Security configuration validation            |
| 🖥️ Server       | SRV    | Server URL validation; a 400 the ValidationFilter cannot fill                        |
| 📄 Schema       | SCH    | Schema definition validation                 |
| 🛤️ Path         | PTH    | Path definition validation                   |
| 🎯 Operation    | OPR    | Operation definition validation              |
| 🚦 Rate Limit   | RL     | Rate limiting configuration validation       |
| 🗄️ Caching      | CACHE  | Caching configuration validation             |
| 🔁 Retry        | RTY    | `x-retry-*` settings no client policy reads  |
| 📱 Client       | CLT    | Client generation configuration validation   |
| 📡 Streaming    | STREAM | Streaming feature support diagnostics        |
| 🕳️ Version      | VER    | Constructs that change meaning between OpenAPI versions |
| 🔔 Webhooks     | WBH    | Webhook operations (OpenAPI 3.1 `webhooks:`)  |
| 🧊 Native AOT   | AOT    | What a project that aims at trimming or Native AOT must know |
| 🧩 Multi-Part   | MPT    | Specifications split over several files (`MyApi_Users.yaml` beside `MyApi.yaml`) |
| 📶 SignalR Hubs | HUB    | Hubs declared with `x-signalr-hubs` |

---

## ⚙️ Generation Rules (GEN)

Rules related to code generation errors and warnings.

| Rule ID        | Severity   | Description                               |
|----------------|------------|-------------------------------------------|
| ATC_API_GEN001 | ❌ Error   | OpenAPI server generation error (see note) |
| ATC_API_GEN002 | ❌ Error   | OpenAPI server parsing error              |
| ATC_API_GEN003 | ❌ Error   | OpenAPI client generation error (see note) |
| ATC_API_GEN004 | ❌ Error   | OpenAPI client parsing error              |
| ATC_API_GEN005 | ❌ Error   | Handler scaffold generation error (see note) |
| ATC_API_GEN006 | ❌ Error   | OpenAPI domain parsing error              |
| ATC_API_GEN007 | ⚠️ Warning | Output directory not specified            |
| ATC_API_GEN008 | ❌ Error   | Endpoint injection generation error (see note) |
| ATC_API_GEN009 | ⚠️ Warning | No endpoints found for endpoint injection |
| ATC_API_GEN010 | ℹ️ Info     | Generation summary                        |
| ATC_API_GEN011 | ❌ Error   | Contracts namespace cannot be auto-detected — multiple sibling `.atc-rest-api-server` markers exist and none match the `<X>.Domain ↔ <X>.Contracts` directory-name convention. Set `contractsNamespace` explicitly in `.atc-rest-api-server-handlers`. |
| ATC_API_GEN012 | ⚠️ Warning | A hand-written handler shadows a leftover scaffolded stub of the same name; the user handler is registered — delete the stub |
| ATC_API_GEN013 | ❌ Error | A marker file could not be read: it is no JSON, or a setting has a value of the wrong kind (the message names the setting and the kind expected - `'generate' has a value of the wrong kind: true or false is expected`). Nothing is generated until it is fixed |
| ATC_API_GEN020 | ❌ Error | A project has two marker files of one kind (two `.atc-rest-api-server`, say); the generator takes one configuration per project and names both files. Nothing is generated until one is left |
| ATC_API_GEN021 | ❌ Error | A project has two base specifications - two files that are no part of each other (`Api.yaml` and `Legacy.yaml`); the generator reads one specification per project, with its parts named `{Base}_{Part}.yaml`, and names both files. Nothing is generated until one is left (the generator used to read whichever it saw first and ignore the other in silence) |
| ATC_API_GEN022 | ℹ️ Info | The marker's `namespace` is no C# namespace (`Contoso Api`, `contoso-billing.v2`) and was written as one (`ContosoApi`, `ContosoBilling.v2`): the generated code is in the namespace the message names. Write that in the marker |
| ATC_API_GEN023 | ℹ️ Info | The marker sets `readEnumMemberNames`: string enums are also read by their C# member names, as a peer built on 2.x wrote them. A rollout setting - remove it once no such peer is left; until then a peer that sends a member name instead of the specification's value is not told. `NoWarn` it to keep the key on on purpose |
| ATC_API_GEN014 | ⚠️ Warning | A marker file has a setting the generator does not have, or a value a setting does not know (named in the message with the value used instead) — the [schema](Marker-Files#-editor-support-and-checks) lists every setting and value |
| ATC_API_GEN015 | ❌ Error | An overlay the marker file lists (`"overlays"`) is not an AdditionalFiles item of the project - add `<AdditionalFiles Include="…" />` next to the specification's; nothing is generated (see [Working with Overlays](Working-with-Overlays)) |
| ATC_API_GEN016 | ❌ Error | An overlay cannot be applied: not valid YAML or JSON, an unsupported `overlay` version, a missing `info` or `actions`, an unknown field, a JSONPath that is not RFC 9535, a `copy` that does not select exactly one node, or an `update` that cannot be merged (the message names the file and `actions[n]`); nothing is generated |
| ATC_API_GEN017 | ⚠️ Warning | An overlay action changes nothing - its `target` selects nothing. Usually the specification changed (a renamed path or schema) and the fix no longer applies |
| ATC_API_GEN018 | ℹ️ Info | A file among the AdditionalFiles is an overlay, but the marker file does not list it, so it is not applied |
| ATC_API_GEN019 | ⚠️ Warning | A handler scaffold cannot be written to disk (the output folder is a file, the path is too long, no access): it is still part of the build, but no file is created - check `generateHandlersOutput` and the folder |
| ATC_API_GEN024 | ⚠️ Warning | An operation has no handler, and its scaffold is not written because `AtcRestApiScaffoldHandlers` is `false` - a CI build, by default: the scaffold that answers 501 is part of the build. Build where the scaffolds are written and commit the handler (see [When the Scaffolds Are Written](Marker-Files#-when-the-scaffolds-are-written)) |

> 💡 **GEN001 / GEN003 / GEN005 / GEN008 Note**: a failure inside the generator is a bug in the generator, not in the specification. The message says what was thrown and where - `NullReferenceException: Object reference not set to an instance of an object (at Atc.Rest.Api.Generator.Extractors.SchemaExtractor.Extract <- … <- …) -> FormatException: …` - so the report to the repository can quote it. The path named is the specification's; when the failure comes before the specification is identified, the marker file's.

---

## 📦 Dependency Rules (DEP)

Rules related to required package and assembly references.

| Rule ID        | Severity   | Description                                             | Required Package                                |
|----------------|------------|---------------------------------------------------------|-------------------------------------------------|
| ATC_API_DEP001 | ❌ Error   | Server generator requires ASP.NET Core                  | `Microsoft.AspNetCore.App`                      |
| ATC_API_DEP002 | ❌ Error   | Domain generator requires ASP.NET Core                  | `Microsoft.AspNetCore.App`                      |
| ATC_API_DEP003 | ❌ Error   | EndpointPerOperation mode requires Atc.Rest.Client      | `Atc.Rest.Client`                               |
| ATC_API_DEP005 | ⚠️ Warning | Resilience extensions detected                          | `Microsoft.Extensions.Http.Resilience`          |
| ATC_API_DEP006 | ℹ️ Info    | A bearer security scheme needs a handler registered as `"Bearer"`, and no package that provides one is referenced (a hand-written handler is fine) | `Microsoft.AspNetCore.Authentication.JwtBearer` or `Microsoft.Identity.Web` |
| ATC_API_DEP007 | ❌ Error   | useMinimalApiPackage, useValidationFilter or useGlobalErrorHandler enabled but package not referenced (the message names the setting) | `Atc.Rest.MinimalApi`                           |
| ATC_API_DEP008 | ⚠️ Warning | injectLogger enabled but logging abstractions not available | `Microsoft.Extensions.Logging.Abstractions` (part of `Microsoft.AspNetCore.App`) |
| ATC_API_DEP009 | ⚠️ Warning | healthChecks config conflicts with health paths in OpenAPI spec | Remove health paths from spec or disable healthChecks |
| ATC_API_DEP010 | ℹ️ Info    | healthChecks enabled — structured JSON responses available | `Atc.Rest.HealthChecks` (recommended)           |
| ATC_API_DEP011 | ❌ Error   | EndpointPerOperation client, or a TypedClient in the Result style, references an Atc.Rest.Client older than 2.8.1 | `Atc.Rest.Client` 2.8.1 or later |
| ATC_API_DEP012 | ℹ️ Info    | The specification declares SignalR hubs (`x-signalr-hubs`) and the client project does not reference the SignalR client: the typed hub clients (`{Hub}HubClient`) are not generated | `Microsoft.AspNetCore.SignalR.Client` |
| ATC_API_DEP013 | ❌ Error   | The server builds on Atc.Rest.MinimalApi (`useMinimalApiPackage`, `useValidationFilter` or `useGlobalErrorHandler`) and references a version older than 3.1.1, whose validation keys, `ValidationException` and problem bodies differ on the wire, and which cannot validate a form endpoint's request (`RequestValidation`) or the items of a list body with the model's validator | `Atc.Rest.MinimalApi` 3.1.1 or later |
| ATC_API_DEP014 | ❌ Error   | A TypedClient that uses a type of Atc.Rest.Client - a file (`IFileContent`: a file upload, a binary property) or the Result style - in a project that does not reference the package; the message names what needs it. Without them the TypedClient needs no Atc.Rest.Client | `Atc.Rest.Client` 2.8.1 or later |

---

## 📶 SignalR Hub Rules (HUB)

| Rule ID        | Severity   | Description | Fix |
|----------------|------------|-------------|-----|
| ATC_API_HUB001 | ❌ Error   | A member of a SignalR hub (`x-signalr-hubs`) cannot be read: a payload, answer or argument the generator does not understand (an inline object or enum - move it to `components/schemas`), `payload` next to `arguments`, an argument without a name or payload, a name twice, more than 8 arguments, `returns` on an event, a member without a name | - |

---

## 🧊 Native AOT Rules (AOT)

Reported by the server generator when the project turns the Request Delegate Generator on - `EnableRequestDelegateGenerator`, which `PublishAot` sets. A project that does not is told nothing.

| Rule ID        | Severity   | Description |
|----------------|------------|-------------|
| ATC_API_AOT001 | ⚠️ Warning | The Request Delegate Generator does not see the endpoints this generator emits - one source generator's output is not another's input - so they are bound by reflection at run time (`RequestDelegateFactory`), which trimming and Native AOT do not support. The build's trim and AOT analysis does not report it: this warning is the only sign. A Native AOT server is not supported yet (the C# clients are) |
| ATC_API_AOT002 | ⚠️ Warning | The root namespace's first segment is a name found from inside `Microsoft.AspNetCore.Http.Generated` before the global namespace: a public type of `Microsoft.AspNetCore.Http` (`HttpMethods`, `Results`, `TypedResults`, `StatusCodes`, `HttpContext`, ...) or a namespace of `Microsoft.AspNetCore` or `Microsoft` (`Routing`, `Builder`, `Extensions`, ...). The Request Delegate Generator writes an `[AsParameters]` type without `global::` there, so its generated code does not compile (`CS0426`) for an endpoint with parameters whose types are in such a namespace. Give the project another root namespace - the marker's `namespace`, or the name of the specification file |

---

## 🧩 Multi-Part Rules (MPT)

Rules of the merge of a base file with its part files (`MyApi.yaml` + `MyApi_Users.yaml`, ...). See [[Working with Multi-Part Specs]].

| Rule ID        | Severity   | Description                                                                                   |
|----------------|------------|-----------------------------------------------------------------------------------------------|
| ATC_API_MPT001 | ❌ Error   | A path is defined in two files (`errorOnDuplicate`, the default)                              |
| ATC_API_MPT002 | ❌ Error   | A schema is defined in two files                                                              |
| ATC_API_MPT003 | ⚠️ Warning | A part file has a section only the base file may have (`servers`, `securitySchemes`, ...)      |
| ATC_API_MPT004 | ℹ️ Info    | The merge succeeded, with the number of part files                                            |
| ATC_API_MPT006 | ⚠️ Warning | A `$ref` in the merged document points at nothing                                             |
| ATC_API_MPT007 | ⚠️ Warning | A part file has an `info` section - it is ignored, the merge takes `info` from the base file  |
| ATC_API_MPT008 | ❌ Error   | The base file does not exist                                                                  |
| ATC_API_MPT009 | ❌ Error   | A parameter is defined in two files                                                           |
| ATC_API_MPT010 | ❌ Error   | Two files define the same element differently                                                 |
| ATC_API_MPT011 | ⚠️ Warning | One path's operations are split over files of different groups                                |
| ATC_API_MPT012 | ⚠️ Warning | A part file declares another OpenAPI version than the base file (`openapi: 3.0.3` in a part of a 3.1 base); the part is read by its own version - a 3.0 `nullable` in a 3.1 part is an unknown keyword, say |
| ATC_API_MPT013 | ⚠️ Warning | A part file contributes nothing to the merge: no paths, no components (a `paths` that is no map is read as none, an empty file). Such a part was merged in silence before |

> `ATC_API_MPT005` (part file not found) no longer exists: part files are discovered next to the base file, never referenced by it. `ATC_API_DEP004` (rate limiting package) no longer exists either: `Microsoft.AspNetCore.RateLimiting` is part of the shared framework.

---

## ✅ Validation Rules (VAL)

Rules related to OpenAPI specification parsing and validation.

| Rule ID        | Severity | Description                                                  |
|----------------|----------|--------------------------------------------------------------|
| ATC_API_VAL001 | ❌ Error | OpenAPI core parsing error from Microsoft.OpenApi library - also why a document does not parse (an unknown `openapi` version, an empty `$ref`), and a value of another kind where an object belongs (a schema or media type written as a string), which stops validation and generation |
| ATC_API_VAL002 | ❌ Error | OpenAPI 2.0 (Swagger) not supported - must use OpenAPI 3.0.x |
| ATC_API_VAL003 | ⚠️ Warning | A warning of the Microsoft.OpenApi reader, with its JSON pointer - except the kinds a rule of its own reports as an error (a missing schema is SCH013, a reference cycle SCH023). Standard and Strict |

---

## 📝 Naming Convention Rules (NAM)

Rules enforcing naming conventions in OpenAPI specifications.

| Rule ID        | Severity   | Description                                  | Expected Convention            |
|----------------|------------|----------------------------------------------|--------------------------------|
| ATC_API_NAM001 | ⚠️ Warning | OperationId must start with lowercase letter | camelCase                      |
| ATC_API_NAM002 | ⚠️ Warning | Model name must use correct casing           | PascalCase                     |
| ATC_API_NAM003 | ⚠️ Warning | Property name must use correct casing        | camelCase                      |
| ATC_API_NAM004 | ⚠️ Warning | Parameter name must use correct casing       | camelCase (excludes headers)   |
| ATC_API_NAM005 | ⚠️ Warning | Enum value must use correct casing           | PascalCase or UPPER_SNAKE_CASE, or one other casing (camelCase, snake_case, kebab-case) used throughout the document - the values are the wire's vocabulary, and v3 writes them as the specification has them |
| ATC_API_NAM006 | ⚠️ Warning | Tag name must use correct casing             | kebab-case                     |

> 💡 **NAM004 Note**: Header parameters (`in: header`) are excluded from this rule because HTTP headers traditionally use hyphenated names (e.g., `X-Request-Id`, `x-continuation`).

---

## 🔒 Security Rules (SEC)

Rules validating security configuration in OpenAPI specifications.

| Rule ID        | Severity   | Description                                                      |
|----------------|------------|------------------------------------------------------------------|
| ATC_API_SEC001 | ❌ Error   | Path authorize role not defined in global section                |
| ATC_API_SEC002 | ❌ Error   | Path authentication scheme not defined in global section         |
| ATC_API_SEC003 | ❌ Error   | Operation authorize role not defined in global section           |
| ATC_API_SEC004 | ❌ Error   | Operation authentication scheme not defined in global section    |
| ATC_API_SEC005 | ⚠️ Warning | Operation has authenticationRequired=false but has roles/schemes |
| ATC_API_SEC006 | ⚠️ Warning | Operation authorize role has incorrect casing vs global section  |
| ATC_API_SEC007 | ⚠️ Warning | Operation authentication scheme has incorrect casing vs global   |
| ATC_API_SEC008 | ⚠️ Warning | Path authorize role has incorrect casing vs global section       |
| ATC_API_SEC009 | ⚠️ Warning | Path authentication scheme has incorrect casing vs global        |
| ATC_API_SEC010 | ⚠️ Warning | Path has authenticationRequired=false but has roles/schemes      |
| ATC_API_SEC011 | ℹ️ Info    | `mutualTLS` security scheme declared — generator emits a policy constant; no HTTP client certificate is injected automatically |
| ATC_API_SEC012 | ❌ Error   | A `security` requirement (the document's or an operation's) names a scheme that `components/securitySchemes` does not declare - a typo such as `petsstore_auth`. The generated endpoint would require an authentication scheme no host registers, so every request on it would fail at run time. Every strategy, `None` included |

---

## 🖥️ Server Rules (SRV)

Rules validating server configuration in OpenAPI specifications.

| Rule ID        | Severity   | Description               |
|----------------|------------|---------------------------|
| ATC_API_SRV001 | ❌ Error   | Invalid server URL format |
| ATC_API_SRV002 | ⚠️ Warning | An operation takes input and declares its 400 as a string (JSON or text) while the ValidationFilter is on. The string cannot carry the field errors of the ValidationProblemDetails the filter answers an invalid request with. **Recommended fix:** remove the 400 response's `content` - the 400 is then a ProblemDetails (`application/problem+json`) with the field errors, and a handler's `BadRequest("...")` puts its text in `detail`. This changes the client's 400 content type: a published client's `BadRequestContent` becomes the problem instead of the string, so check what its consumers read first. (Declaring the 400 as `ValidationProblemDetails` keeps the field errors typed too.) To keep the string body, switch the rule off where it is meant: `x-atc-suppress: [ATC_API_SRV002]` on the operation or path item, `ruleSeverities` / `suppressRules` in the marker. Reported on the operation's line. Under `TreatWarningsAsErrors` it fails the build |

---

## 📄 Schema Rules (SCH)

Rules validating schema definitions in OpenAPI specifications.

| Rule ID        | Severity   | Description                                                      |
|----------------|------------|------------------------------------------------------------------|
| ATC_API_SCH001 | ⚠️ Warning | Missing title on array type                                      |
| ATC_API_SCH002 | ⚠️ Warning | Array type title not starting with uppercase                     |
| ATC_API_SCH003 | ⚠️ Warning | Missing title on object type                                     |
| ATC_API_SCH004 | ⚠️ Warning | Object type title not starting with uppercase                    |
| ATC_API_SCH005 | ❌ Error   | Implicit object definition in array property not supported       |
| ATC_API_SCH006 | ⚠️ Warning | Object name not using correct casing style                       |
| ATC_API_SCH007 | ⚠️ Warning | Object property name not using correct casing style              |
| ATC_API_SCH008 | ⚠️ Warning | Enum name not using correct casing style                         |
| ATC_API_SCH009 | ❌ Error   | Array property missing data type specification                   |
| ATC_API_SCH010 | ❌ Error   | Implicit object definition on property not supported             |
| ATC_API_SCH011 | ❌ Error   | Array property missing items specification                       |
| ATC_API_SCH012 | ❌ Error   | Missing key/name for object property                             |
| ATC_API_SCH013 | ❌ Error   | Schema reference does not exist in components.schemas            |
| ATC_API_SCH014 | ⚠️ Warning | Multiple non-null types in type array (OpenAPI 3.1)              |
| ATC_API_SCH015 | ℹ️ Info    | `$ref` with sibling properties (OpenAPI 3.1): the `description`, `deprecated` and `default` next to a `$ref` are the referencing property's own and are generated for it |
| ATC_API_SCH016 | ℹ️ Info    | Schema uses `const` value (JSON Schema 2020-12) — value is noted but not enforced at runtime |
| ATC_API_SCH017 | ⚠️ Warning | Schema uses `unevaluatedProperties: false` (JSON Schema 2020-12) — not enforced: the generated model accepts and drops properties the schema does not declare |
| ATC_API_SCH018 | ❌ Error   | Two or more distinct schema names sanitize to the same C# identifier, compared without case (`User` and `user`, `Foo-Bar` and `Foo_Bar`): they would be one type with one file name. Every strategy, `None` included |
| ATC_API_SCH019 | ⚠️ Warning | `components.mediaTypes` entry wraps an anonymous inline schema — use a named `$ref` instead |
| ATC_API_SCH020 | ⚠️ Warning | Polymorphic schema has a `discriminator:` block but `propertyName` is absent |
| ATC_API_SCH021 | ⚠️ Warning | Spec defines `ProblemDetails` / `ValidationProblemDetails` while in `EndpointPerOperation` mode with a property the built-in type drops (`code`, `traceId`) or a field of another type — the built-in type is used and the spec schema is ignored. RFC 9457's shape (`type`, `title`, `status`, `detail`, `instance`, and `errors` on a `ValidationProblemDetails`) is not reported: nothing of it is lost |
| ATC_API_SCH022 | ⚠️ Warning | An object schema has properties but no `required` list - every property is optional and generated nullable with a `= null` default. Usually a specification gap: list the properties the API always sends in `required`. A property added to `required` moves ahead of the optional parameters in the generated record's constructor, so construct the record with named arguments. A schema whose properties are all optional on purpose (a patch request, a filter) says so with an explicit empty `required: []` (OpenAPI 3.1 and later, in YAML and JSON, in a part file too - OpenAPI 3.0's `required` must name at least one property, so there the list is no way to say it) or with `x-atc-suppress: [ATC_API_SCH022]`; an absent `required` is still reported. For a specification you do not own, use `suppressRules` in the marker or an [overlay](Working-with-Overlays) that adds `required`. `"ruleSeverities": { "ATC_API_SCH022": "suggestion" }` lowers it to an Info. Every strategy, `None` included |
| ATC_API_SCH023 | ❌ Error | A component schema contains itself - through `allOf` (it inherits itself), a bare `$ref` (it aliases itself) or the `items` of an array alias (it lists itself). The generators inline those three, so the schema cannot be generated; the message names the cycle (`A -> B -> A`). A schema that refers to itself from a property is a tree and is fine. Every strategy, `None` included |
| ATC_API_SCH024 | ❌ Error | A component schema's type is only `null` (`type: ['null']` in OpenAPI 3.1): it has no values and no C# type, so nothing is generated for it while every property that references it names a type that does not exist. A nullable type (`['string', 'null']`) is fine. Every strategy, `None` included |
| ATC_API_SCH025 | ❌ Error | A constraint the generated code cannot carry: `minLength` past `maxLength`, `minimum` past `maximum`, `minItems` past `maxItems`, a bound that is no finite number (`minimum: abc`, `maximum: 1e400`), a `pattern` that is no regular expression, an integer enum with a member that is no integer (`enum: [1, 2.5]`), an enum with no member but `null`. The generated `[Range]`/`[RegularExpression]` would throw at run time, or a type be named that is never generated. The message names the schema and the property. Every strategy, `None` included |
| ATC_API_SCH026 | ⚠️ Warning | An enum lists a value twice (`enum: [active, archived, archived]`; JSON Schema says the values SHOULD be unique). The value is generated once - two members with one wire value could not both be read back. Values that differ in case only (`active`, `Active`) are two values, each a member that keeps its value. Every strategy, `None` included |
| ATC_API_SCH027 | ❌ Error | A reference in a form the generators cannot follow: to another file or a URL (`other.yaml#/components/schemas/Pet`), a pointer into a component (`#/components/schemas/Pet/properties/name`), or an OpenAPI 3.1 `$dynamicRef`. Only `#/components/{section}/{name}` references are generated - bundle the document first. Reported instead of SCH013, which named only the pointer's last segment. Every strategy, `None` included |
| ATC_API_SCH028 | ℹ️ Info | A `pattern` without `^...$` (`pattern: '[A-Z]{2}\d{4}'`). JSON Schema matches a pattern anywhere in the value; the generated server (`ApiRegularExpression`) and clients (Zod, which anchors it) match the whole value, as a form-field pattern means. Anchor the pattern to say so (`'^[A-Z]{2}\d{4}$'`), or widen it (`'.*...'`) where a match inside the value is meant. Reported for component schemas, parameters and request bodies, every strategy |
| ATC_API_SCH029 | ⚠️ Warning | A property listed in `required` is `readOnly` (or `writeOnly`), but its schema is used in requests and responses alike (or a readOnly one in requests only), so it is generated optional - `T? Name = null` - because one record serves both directions. A `readOnly` property stays required in a schema only responses use, a `writeOnly` one in a schema only requests use: split the request and response schemas to keep it required. The message names the schema and the property (`'User.id'`), and the base through which a derived schema is used. A schema no operation uses reports nothing (its direction is unknown). With `includePaths` / `excludePaths` in the marker, the directions are those of the path-filtered document the models are generated from: a schema used in a request only on an excluded path is a response-only schema there, and keeps its readOnly property required. Honours `x-atc-suppress` on the schema, `ruleSeverities` and `suppressRules`. Every strategy, `None` included |

---

## 🛤️ Path Rules (PTH)

Rules validating path definitions in OpenAPI specifications.

| Rule ID        | Severity   | Description                                            |
|----------------|------------|--------------------------------------------------------|
| ATC_API_PTH001 | ❌ Error   | A path template the route or the generated code could not carry: unbalanced, empty or nested braces; a placeholder that is no parameter name (`{*rest}`, `{id:int}`, `{id?}` - ASP.NET route syntax is not OpenAPI); the same placeholder twice; an empty segment (`//`); a quote, backslash, whitespace, `?` or `#` in the path; a path without its leading `/` (which the reader leaves out, with its operations). Every strategy, `None` included (a path that does not start with `/` is dropped by the reader, which Standard and Strict report) |
| ATC_API_PTH002 | ⚠️ Warning | The specification has no operations (a models-only document, a multi-part base file whose parts are missing, an overlay that removed `paths`): no endpoints, handlers or client methods are generated, and the server's unified `Add…ApiServices()`/`Use…ApiMiddleware()`/`Map…ApiEndpoints()` extensions are not emitted. A document with webhooks is not warned about. Every strategy, `None` included |

---

## 🎯 Operation Rules (OPR)

Rules validating operation definitions in OpenAPI specifications.

| Rule ID        | Severity   | Description                                                      |
|----------------|------------|------------------------------------------------------------------|
| ATC_API_OPR001 | ❌ Error / ⚠️ Warning | Missing operationId (see note)                          |
| ATC_API_OPR002 | ⚠️ Warning | OperationId not using correct casing style                       |
| ATC_API_OPR003 | ⚠️ Warning | GET operationId should start with 'Get' or 'List'                |
| ATC_API_OPR004 | ⚠️ Warning | POST operationId should not start with 'Delete'                  |
| ATC_API_OPR005 | ⚠️ Warning | PUT operationId should start with 'Update'                       |
| ATC_API_OPR006 | ⚠️ Warning | PATCH operationId should start with 'Patch' or 'Update'          |
| ATC_API_OPR007 | ⚠️ Warning | DELETE operationId should start with 'Delete' or 'Remove'        |
| ATC_API_OPR008 | ⚠️ Warning | `GET`/`QUERY` with a pluralized operationId but a single-item response (see note) |
| ATC_API_OPR009 | ⚠️ Warning | `GET`/`QUERY` with a singular operationId but an array response (see note) |

> 💡 **OPR001 — severity depends on the validation strategy**: In **Strict** mode a missing `operationId` is an **Error** and generation stops for that operation. In **Standard** mode it is a **Warning** — the generator synthesizes a name from the HTTP method and path and generates the operation anyway. Synthesized names tend to be long and less readable, so declaring an explicit `operationId` is still recommended.
| ATC_API_OPR010 | ⚠️ Warning | Has BadRequest response but no parameters                        |
| ATC_API_OPR011 | ❌ Error   | Global path parameter not present in route                       |
| ATC_API_OPR012 | ❌ Error   | A placeholder of the route (`/pets/{id}`) that no parameter of the operation or the path item declares `in: path`: a client would name a variable that does not exist, a server bind nothing. Every strategy, `None` included |
| ATC_API_OPR013 | ❌ Error   | Operation path parameter not present in route                    |
| ATC_API_OPR014 | ⚠️ Warning | GET with path parameter missing NotFound response                |
| ATC_API_OPR015 | ⚠️ Warning | Path parameter missing required=true                             |
| ATC_API_OPR016 | ⚠️ Warning | Path parameter must not be nullable                              |
| ATC_API_OPR017 | ❌ Error   | RequestBody with inline model not supported                      |
| ATC_API_OPR018 | ❌ Error   | Multiple 2xx status codes not supported                          |
| ATC_API_OPR021 | ⚠️ Warning | 401 Unauthorized response defined but no security requirements   |
| ATC_API_OPR022 | ⚠️ Warning | 403 Forbidden response on an operation with no security requirement (anonymous) |
| ATC_API_OPR023 | ⚠️ Warning | 404 NotFound response on POST operation is unusual (see note)    |
| ATC_API_OPR024 | ⚠️ Warning | 409 Conflict response on non-mutating operation (GET/DELETE)     |
| ATC_API_OPR025 | ⚠️ Warning | 429 TooManyRequests response but no rate limiting configured     |
| ATC_API_OPR026 | ⚠️ Warning | Parameter declares a `style`/`explode` combination the generator does not carry (an object in `form` without `explode`, an object with a nested object or array property, an inline object) — falls back to default serialization. Query arrays in `form` (`explode` true or false), `pipeDelimited` and `spaceDelimited`, path and header arrays (`simple`: the items joined by commas), and a model in the query as `deepObject` or `form` with `explode` (see [Working with OpenAPI](Working-with-OpenAPI)) are generated as declared |
| ATC_API_OPR027 | ⚠️ Warning | `GET` declares an array query parameter that may not fit in the request line — consider an OpenAPI 3.2 `query:` operation |
| ATC_API_OPR028 | ⚠️ Warning | `QUERY` operation declares no `requestBody` — it is a `GET` with a less widely understood verb |
| ATC_API_OPR029 | ⚠️ Warning | `QUERY` operation declares a `201` or `409` response, contradicting its safe/idempotent semantics |
| ATC_API_OPR030 | ⚠️ Warning | Operation declares an informational (`1xx`) response, which is never a final response |
| ATC_API_OPR031 | ⚠️ Warning | A request or response body is not generated as the specification declares it (an XML body without a mapping, a model and a file on a status other than `200`, an `application/x-www-form-urlencoded` request body, ...) |
| ATC_API_OPR032 | ❌ Error   | Two operations have operationIds that become one C# name (`getUser` and `get_user`, or `GetUSER`), or names that differ by case only (`GETUSER`: one hint name, one file on a case-insensitive disk): they would share a handler interface, a result class and a client method. Every strategy, `None` included |
| ATC_API_OPR033 | ❌ Error   | A parameter has neither a `schema` nor a `content` map: it has no type, and a client would pass an `object` where a string belongs. Every strategy, `None` included |
| ATC_API_OPR034 | ⚠️ Warning | An operation declares a response for a status range (`2XX`, `4XX`, `5XX` - the Microsoft Graph style), which names no status a server could answer or a client could read with. The range is generated as its first status (`2XX` as 200) unless the operation declares that status itself, in which case the range is not generated; the message says which. Declare each status the operation returns. Every strategy, `None` included |
| ATC_API_OPR035 | ℹ️ Info    | A response declares `links` (runtime expressions naming the operations a client may call next). Nothing is generated from them - a client follows them by hand; the message names the operations. Every strategy, `None` included. (Replaces the old `ATCAPI_FEAT003`; `ATCAPI_FEAT001`/`002`/`004` - `readOnly`/`writeOnly`, callbacks, several `servers` - are gone: the features are supported) |
| ATC_API_OPR036 | ❌ Error   | An OAS 3.2 `in: querystring` parameter appears more than once, or next to an `in: query` parameter of the operation or its path item. The specification forbids both: the querystring parameter is the whole query string. Every strategy, `None` included |
| ATC_API_OPR037 | ⚠️ Warning / ❌ Error | A parameter's value is one the generated code cannot bind or send: an object that is no flat model in the query as `deepObject` or `form` with `explode` (a nested object or an array property, a model in a header or a cookie, `form` without `explode`, an inline object), an array of objects, a `oneOf`/`anyOf`/`allOf` without a type, a path parameter in `label` (`.5`) or `matrix` (`;id=5`) style, or a form field that is an object, a map or a `oneOf`/`anyOf`/`allOf` model and has no form encoding: in an `application/x-www-form-urlencoded` body, or in a `multipart/form-data` body whose `encoding` names only media types that do not carry it (JSON carries any such field, XML a model, `application/x-www-form-urlencoded` a model whose properties are each one value - see [Working with OpenAPI](Working-with-OpenAPI#️-file-uploads)). A client generator warns and leaves the parameter or the field out (the rest of the operation is generated); a server generator reports an error, as its code could not bind it; in the path it is an error everywhere. Every strategy, `None` included. Not reported for a parameter with a `content` map |
| ATC_API_OPR038 | ❌ Error | An object in the query sent as `form` with `explode` (each property by its own name) has a property named like another query parameter of the operation (`Paging.limit` next to a `limit` parameter): both would be one key. Send it as `deepObject` (`paging[limit]`) or rename one. Every strategy, `None` included |
| ATC_API_OPR039 | ⚠️ Warning | A HEAD operation declares content for a response (usually copied from its GET). An answer to a HEAD has no body, so the content is not generated: no client returns a value for it and the server's result takes none; the response's headers are kept. The message names the operation and the statuses. Remove the content from the HEAD's responses. Every strategy, `None` included |
| ATC_API_OPR040 | ⚠️ Warning | A request body or a response declares two media types that are one for the generators - `application/json` and `application/json; charset=utf-8`, `Application/JSON`, or a model under `*/*` next to `application/json` - with different schemas. The first is generated, the second is not; the message names where and both declarations. Declare the media type once. The same schema twice is no warning. Every strategy, `None` included |

> 💡 **OPR008 / OPR009 — a stream is a collection**: A streamed response (`x-return-async-enumerable`, an OpenAPI 3.2 `itemSchema`) is a sequence of its schema, whatever the framing: `listPriceEvents` answering `text/event-stream` with one `PriceTick` at a time is named right, and `getPriceEvent` for the same stream is OPR009.

> 💡 **OPR008 / OPR009 — read operations only**: Both rules apply to `GET` and `QUERY` and are skipped for every other method. They enforce a *read-side* convention — whether the operationId promises one item or many, checked against what comes back. On a write the operationId names the **subject being acted on**, not the response, so a bulk action like `resendPendingDevices` that resends events for many devices and answers with one summary of counts is correctly named and is left alone. These rules used to fire on that whole category, and the only way to silence them was to pad the name until it stopped ending in `s` (`resendPendingDevicesCommand`, `resendPendingDeviceBatch`) — which made the name worse, not better.

> 💡 **OPR008 Note**: Operations ending with single-item suffixes like `Details`, `Status`, `Settings`, `Statistics`, `Contents`, `Metrics`, `News`, or `Progress` are excluded from this rule, as they return properties of a single entity.

> 💡 **OPR008 / OPR009 — subject-noun detection**: Inference looks at every PascalCase word after a query verb prefix (`get`, `list`, `find`, `search`, `fetch`, `retrieve`), so `getJobsForDevice`, `listPathsByRepositoryName`, and similar `<subject>By…`/`<subject>For…` shapes correctly read as plural via the subject noun. Collection-intent prefixes `list` / `search` / `find` always signal plural regardless of trailing qualifier, and wrapper responses (an object whose property is an array, e.g. `NugetSearchResult { data[] }`) don't trigger OPR009 because the top-level response is still an object.

> 💡 **OPR008 / OPR009 — the read-side override**: A `GET` or `QUERY` can still be genuinely ambiguous. An aggregate like `getTotalDownloads` counts many downloads and returns one total, so the trailing word is plural while the response is a scalar summary. Add `x-operation-response-cardinality: single` or `array` on the operation to assert the intended cardinality and override the name-based heuristic. Now that the rules skip writes entirely, this is the annotation's only remaining job — it exists for reads, and a bulk action no longer needs it. See [x-operation-response-cardinality](Working-with-OpenAPI#-x-operation-response-cardinality-example).

> 💡 **OPR022 Note**: A `403` needs a security requirement, not a role. An operation that requires authentication — through its own `security:` or one inherited from the document — may return `403` for application-level reasons such as "not a known user" or "not your resource", so it is left alone even with no `x-authorize-roles`, policy or scope. The rule fires only for an anonymous operation: one with no security at all, or one that opts out with `security: []`. See [Returning 403 from an authenticated operation](Working-with-Security#-returning-403-from-an-authenticated-operation).

> 💡 **OPR023 Note**: POST operations with path parameters (e.g., `/devices/{deviceId}/scan`) are excluded from this rule, as the referenced resource might not exist.

> ⚠️ **OPR027 Note**: Kestrel's default `MaxRequestLineSize` is 8 KB, and proxies and CDNs impose their own — often lower — limits. A `GET` that serializes 1000 GUIDs into the query string is roughly 40 KB and is rejected with `414 URI Too Long` before it reaches a handler, so this is a runtime failure the spec can predict.
>
> The rule only speaks when it can justify the claim. It warns when the array has **no `maxItems`** — unbounded, so the risk is real by definition — or when a bounded array's worst case can be computed and exceeds the limit. The per-item length is derived from a `uuid` format (36), an explicit `maxLength`, the longest `enum` value, or the widest form of a numeric or boolean type. A bounded array of unconstrained strings is **left alone**: guessing there would fire on specs that are perfectly fine.
>
> It applies to `GET` only. A `query:` operation has already taken the advice, and for a mutating verb the criteria are not what is being sent. Path-level parameters are included, since they reach every operation beneath the path.
>
> The fix is either an OpenAPI 3.2 `query:` operation carrying the ids in a request body — see [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*, and the worked example in `sample/Showcase` — or a `maxItems` that keeps the URL within the limit.

> ⚠️ **OPR028 Note**: the only thing `QUERY` offers over `GET` is that the criteria travel in a body instead of the URL. A `query:` operation with no `requestBody` has given that up while keeping the cost — a verb that fewer proxies, caches, CDNs and client libraries understand than `GET`. Either add a `requestBody` or declare the operation as `get:`.

> ⚠️ **OPR030 Note**: A `1xx` status (`100 Continue`, `101 Switching Protocols`, `102 Processing`, `103 Early
> Hints`) is informational: the server sends it *before* the final response, and the protocol layer handles it (RFC
> 9110 §15.2). A handler cannot answer with one, so no factory, endpoint metadata, C# accessor or TypeScript arm is
> generated for it. Remove the response from the operation.

> ⚠️ **OPR029 Note**: `QUERY` is **safe and idempotent**. Callers may retry it freely, and caches and proxies are entitled to treat it as changing nothing. A `201 Created` or `409 Conflict` response describes a mutation, which contradicts that contract — and the contradiction is invisible at runtime until something retries an operation that should not have been retried. Use `post:` for an operation that creates or conflicts, or drop the response if the operation really is a read.

> ⚠️ **OPR031 Note**: The generator never drops a declared body without notice. The rule names each body it does not
> generate as declared:
>
> - an XML body whose schema has no XML mapping - only a component model or a list of one is mapped, not an inline or
>   polymorphic schema;
> - the XML variant of a JSON body that is not the same model (the response is served and read as JSON only);
> - an XML error that is not a component model (it is answered and read as a ProblemDetails);
> - a response that declares a model **and** a file for a status other than `200` (only its model is
>   generated - a model or a file is generated for a `200`);
> - a form (`application/x-www-form-urlencoded`, `multipart/form-data`) next to a JSON body: the body is sent and
>   bound as JSON only;
> - a form field that is an object, or a list of objects: a form is flat, so the generated clients send the
>   field's text, not its properties. Declare it as a scalar, a list of scalars or a file, or declare the body as
>   `application/json`.
>
> Fix the schema (a `$ref` to a component model), or remove the media type the API does not really offer. See
> [[Working with XML]] and [[Working with Files]].

### ATC_API_OPR008

A `GET` or `QUERY` whose operationId reads as plural, answering with a single item.

The rule pair OPR008/OPR009 enforces a **read-side** naming convention: a read's name is expected to
describe what comes back, so a name that promises many things and returns one is a contract the
caller will misread. Both rules run on `GET` and `QUERY` only. On a write the operationId names the
**subject being acted on** rather than the response, so they are skipped there entirely — see the
**read operations only** note above.

```yaml
# reported - the name promises a collection, the response is one object
/pets:
  get:
    operationId: getPets
    responses:
      '200':
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Pet'
```

**Fix — if the operation really returns one item**, rename it to a singular subject (`getPet`), or
use one of the single-item suffixes the rule already recognises: `Details`, `Status`, `Settings`,
`Statistics`, `Contents`, `Metrics`, `News`, `Progress`.

**Fix — if the operation really returns a collection**, correct the response schema to the array or
paginated shape the name advertises.

**Fix — if the name is an honest aggregate**, such as `getTotalDownloads` counting many downloads
and returning one total, assert the intent and keep the name:

```yaml
/nuget-search/total-downloads:
  get:
    operationId: getTotalDownloads
    x-operation-response-cardinality: single
```

The annotation overrides the name-based heuristic, but the response-shape cross-check still runs —
an annotation that contradicts the actual response still surfaces a warning. See
[x-operation-response-cardinality](Working-with-OpenAPI#-x-operation-response-cardinality-example).

### ATC_API_OPR009

A `GET` or `QUERY` whose operationId reads as singular, answering with an array.

The mirror of OPR008, and subject to the same scope: `GET` and `QUERY` only. It fires for a
**direct** array or paginated response. A wrapper object whose property happens to be an array
(`NugetSearchResult { data[] }`) is still an object at the top level and is left alone.

```yaml
# reported - the name promises one pet, the response is a list
/pets:
  get:
    operationId: getPet
    responses:
      '200':
        content:
          application/json:
            schema:
              type: array
              items:
                $ref: '#/components/schemas/Pet'
```

**Fix** by renaming to a plural subject (`getPets`), by returning the single item the name promises,
or — when a singular name honestly heads a list-valued result — by declaring
`x-operation-response-cardinality: array` on the operation.

---

## 🚦 Rate Limiting Rules (RL)

Diagnostics for `x-ratelimit-*` configuration that parses successfully but does not do what the author intended — because the generator, or the runtime underneath it, falls back silently.

| Rule ID       | Severity   | Description                                                                                             |
|---------------|------------|---------------------------------------------------------------------------------------------------------|
| ATC_API_RL001 | ⚠️ Warning | Unrecognized `x-ratelimit-partition` value — falls back to `global`, i.e. one shared bucket for all callers |
| ATC_API_RL002 | ⚠️ Warning | `x-ratelimit-partition-claim` declared where the effective `x-ratelimit-partition` is not `user` — the claim is ignored |
| ATC_API_RL003 | ⚠️ Warning | One policy name declared with conflicting settings at several sites — the first declaration wins, the rest are ignored |
| ATC_API_RL004 | ⛔ Error    | Two or more policy names sanitize to the same C# identifier — emits duplicate constants and breaks compilation |
| ATC_API_RL005 | ⚠️ Warning | A value the limiter rejects (`permit-limit ≤ 0`, `window-seconds ≤ 0`, `queue-limit < 0`) — the app fails to start |
| ATC_API_RL006 | ⚠️ Warning | `x-ratelimit-enabled` declared at document/path level — only honoured on an operation, so endpoints stay limited |
| ATC_API_RL007 | ℹ️ Info    | Policy uses `sliding`/`concurrency`, which carry no `Retry-After` value — no header is sent despite the flag |
| ATC_API_RL008 | ℹ️ Info    | `x-ratelimit-window-seconds` on a `concurrency` policy — the limiter has no time component, so it is ignored |

> ⚠️ **RL001 Note**: a typo such as `x-ratelimit-partition: users` (plural) or `per-user` parses fine and silently degrades to a single global bucket, which is exactly the failure mode partitioning is meant to prevent. Accepted values are `global`, `ip` and `user`, matched case-insensitively.

> 💡 **RL002 Note**: the claim is resolved through the same operation → path → document inheritance as the partition itself, so a document-level claim paired with a path-level `x-ratelimit-partition: user` is valid and does **not** warn. The rule only fires when no operation in the declaration's scope can reach the claim.

> ⚠️ **RL003 Note**: a policy name is the unit of limiter registration in `RateLimiterOptions`, so one name maps to exactly one limiter — it cannot hold two permit limits or two partition strategies. Only settings **explicitly declared** at a site are compared, so re-declaring a policy name on a sub-path without repeating every setting (the idiomatic `# Inherit accounts policy` style) contradicts nothing and does not warn. Fix a real conflict either by using identical values at every site or by splitting into separate policy names — see [[Working with Rate Limiting]].

> ⛔ **RL004 Note**: policy names are converted to constants by splitting on `-`, `_`, `:` and space, then PascalCasing each part — so `logs-read`, `logs_read`, `logs read` and `LogsRead` all become `LogsRead`. Two of them in one spec emit duplicate `const` members in `RateLimitPolicies` and the generated code fails to compile with `CS0102`. This is the same class of problem as `ATC_API_SCH018` for schema names, and it is an Error for the same reason: code generation cannot succeed.

> ⚠️ **RL005 Note**: these values are validated by the .NET limiter constructors, which run inside `AddApiRateLimiting` during DI setup — so an out-of-range value is not a degraded limit, it is an `ArgumentException` at startup and an app that never serves a request. `x-ratelimit-permit-limit: 0` is the common case; to switch rate limiting off use `x-ratelimit-enabled: false` on the operation instead. A non-positive `x-ratelimit-window-seconds` on a `concurrency` policy reports RL008 rather than RL005, because that limiter never reads the window and therefore cannot fail on it.

> ⚠️ **RL006 Note**: unlike every other `x-ratelimit-*` extension, `x-ratelimit-enabled` is **not** inherited — only an operation-level declaration produces `.DisableRateLimiting()`. Putting `x-ratelimit-enabled: false` on a path (or the document) looks like it exempts everything beneath it but changes nothing. Repeat it on each operation that should be exempt.

> ℹ️ **RL007 Note**: only `fixed` and `token-bucket` attach a `Retry-After` value to a rejected lease. `sliding` advertises the `RETRY_AFTER` metadata *name* but never a value, and `concurrency` has no time component at all — so for those two the generated `OnRejected` runs, finds nothing, and returns a `429` with no header even though `x-ratelimit-emit-retry-after` defaults to `true`. This is a .NET runtime behaviour, not a generator limitation. The rule is Info because the flag defaults on, so it reports a trade-off rather than a mistake. It is evaluated against the same first-wins policy set the generator turns into limiter registrations, so it always describes the algorithm actually emitted. See [[Working with Rate Limiting]] for the per-algorithm table and the `configure` fallback.

---

## 🗄️ Caching Rules (CACHE)

Diagnostics for `x-cache-*` configuration that parses successfully but does not cache anything, because the runtime underneath silently declines to.

| Rule ID          | Severity   | Description                                                                                      |
|------------------|------------|--------------------------------------------------------------------------------------------------|
| ATC_API_CACHE001 | ⚠️ Warning | Output caching configured on an operation whose HTTP method the output-cache middleware never caches |
| ATC_API_CACHE002 | ⚠️ Warning | Output caching configured on an operation that requires a signed-in caller, without `x-cache-shared` |

> ⚠️ **CACHE001 Note**: the ASP.NET Core output-cache middleware [stores only `GET` and `HEAD` responses](https://learn.microsoft.com/aspnet/core/performance/caching/output#work-with-the-default-output-caching-policy) under its default policy, so a `.CacheOutput(...)` call on a `POST`, `PUT`, `PATCH`, `DELETE` or an OpenAPI 3.2 `QUERY` endpoint compiles, runs, and caches nothing — an endpoint that looks configured but is not.
>
> The generator still emits the call, because you *can* opt a verb in by overriding the output-cache base policy. For `QUERY` that is rarely enough on its own: the middleware keys entries on the URL only — scheme, host, port, path and query string — so two `QUERY` requests carrying different criteria in their bodies would collide on a single cache entry. Prefer `x-cache-type: hybrid` and cache inside the handler, deriving the key from the body yourself.
>
> The rule accounts for inheritance, so it fires on the effective configuration: path- or document-level `x-cache-*` reaches every operation beneath it, including the non-cacheable ones. Opt an operation out with `x-cache-enabled: false`. It does **not** fire for `x-cache-type: hybrid`, which runs inside the handler and is unaffected by the middleware's verb restriction.

> ⚠️ **CACHE002 Note**: the output-cache middleware's default policy, which a named policy starts from, [never caches a request with an `Authorization` header or an authenticated user](https://learn.microsoft.com/aspnet/core/performance/caching/output#work-with-the-default-output-caching-policy) - the answer may be the caller's own. A `GET` or `HEAD` with `x-cache-type: output` whose effective security requires a caller (a `security` requirement - the document's included - or `x-authentication-required` / `x-authorize-roles`) therefore caches nothing. If the answer is the same for every caller, say so with **`x-cache-shared: true`** (see [[Working with Caching]]); if it is the caller's own, use `x-cache-type: hybrid` and key the cache yourself, or remove the output cache. An anonymous operation (`security: []`) is not reported.
>
> See [[Working with Caching]] and [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*.

---

## 🔁 Retry Rules (RTY)

Diagnostics for `x-retry-*` settings that parse but never reach the generated clients.

| Rule ID        | Severity   | Description                                                                                  |
|----------------|------------|----------------------------------------------------------------------------------------------|
| ATC_API_RTY001 | ⚠️ Warning | An `x-retry-*` setting no generated policy reads - it is dropped from both the C# and the TypeScript client |

> ⚠️ **RTY001 Note**: the clients only build *named* policies. A policy takes its values from where its
> `x-retry-policy` name is first declared, inheriting operation → path → document, so a setting is read only on
> that level or a level above it. Two cases are reported:
>
> - The document names no `x-retry-policy` at all - no retry code is generated, so every `x-retry-*` setting is
>   ignored.
> - A setting sits on a level no first declaration covers, for example `x-retry-max-attempts` on an operation that
>   inherits the document's policy, or on an operation that declares a policy name already declared above it.
>
> The exception is `x-retry-timeout-seconds` on an operation that is not retried (`x-retry-enabled: false`, or a
> POST/PATCH that does not opt in): that operation keeps its own timeout, and its path's when it has none.
> Fix a report by giving the level its own policy name, or by moving the setting to where the policy is declared.
> See [[Working with Resilience]] → *How an operation's retry is resolved*.

---

## 📱 Client Rules (CLT)

Diagnostics for the client generation options in the `.atc-rest-api-client` marker file — see [[Marker Files]].

| Rule ID          | Severity   | Description                                                                 |
|------------------|------------|-----------------------------------------------------------------------------|
| ATC_API_CLT001   | ❌ Error   | Type name is generated from multiple schemas under `clientGranularity: Single` |
| ATC_API_CLT002   | ⚠️ Warning | `clientName` is ignored because `clientGranularity` is `PerArea`             |
| ATC_API_CLT003   | ⚠️ Warning | A `System.Enum` method on a generated extensible enum (`Enum.TryParse<T>`, `Enum.Parse<T>`, `Enum.GetValues(typeof(T))`, `Enum.IsDefined(typeof(T), …)`, …) - it compiles and throws at run time |
| ATC_API_CLT004   | 💡 Off     | A generated extensible enum compared with one listed value (`status != DeviceStatus.Online`): a value the specification adds later is "not Online" there. Off by default - turn it on to review the comparisons once |

### ATC_API_CLT001

`clientGranularity: Single` flattens all generated types into one namespace, removing the per-area namespaces that would otherwise keep identically-named types apart. When two schemas normalise to the same type name, generation stops with this error rather than emitting code that fails later with an opaque `CS0101`.

**Fix:** rename one of the conflicting schemas in the specification so they no longer normalise to the same name, or stay on the default `clientGranularity: PerArea`.

### ATC_API_CLT002

`clientName` names the single client produced by `Single` mode. Under `PerArea` each area names its own client, so the value cannot be applied.

**Fix:** set `"clientGranularity": "Single"` to use the name, or remove `clientName`.

### ATC_API_CLT003

A client's string enums are extensible enums: structs that keep a value the specification does not list. `System.Enum`'s
methods take a C# enum; on the struct, `Enum.TryParse<DeviceStatus>` and `Enum.Parse<DeviceStatus>` compile (their
constraint is only `struct`), and so do the overloads that take a `typeof` - and every one throws an
`ArgumentException` at run time. The package's analyzer reports each call in your code, so the build finds them as the
compiler finds a `case`.

**Fix:** use the struct's own members; the message says which for the call it reports.

- `Enum.TryParse<DeviceStatus>` / `Enum.Parse<DeviceStatus>`: keep the fallback for a value the specification does
  not list with `KnownOr` - `new DeviceStatus(text).KnownOr(DeviceStatus.Offline)` (before 3.5.0:
  `new DeviceStatus(text) is { IsKnown: true } status ? status : DeviceStatus.Offline`). Not `DeviceStatus.TryParse`: the struct's `TryParse` accepts every value, an unlisted one too, so swapping one
  `TryParse` for the other silences the warning and the fallback never runs again.
- `Enum.IsDefined`: `new DeviceStatus(text).IsKnown`.
- `Enum.GetValues` / `Enum.GetNames`: `DeviceStatus.KnownValues` for the listed values, `DeviceStatus.Names` for
  their names.

See [[Working with Extensible Enums]]. The analyzer runs in a project that references the generator package. A
client package built from a project does not bring it along (the generator is a development dependency), so a
project that only uses a packaged client gets the check by referencing the package itself - without a marker file
the generators add nothing, and the analyzer checks the calls on the client's enums:

```xml
<PackageReference Include="Atc.Rest.Api.SourceGenerator" Version="..." PrivateAssets="all" />
```

### ATC_API_CLT004

`status != DeviceStatus.Online` and `status == DeviceStatus.Offline` compile unchanged from a C# enum. With an
extensible enum, a value the specification adds later is neither: the first condition is true for it, the second
false. That is often what the code means, and sometimes the opposite - a device state added later is "not
online" for good, where the code meant "wait until we know". The compiler cannot tell the two apart, so the
rule is off by default: turn it on to go through the comparisons once - as a warning, which `dotnet build` prints
(`suggestion` shows them in the IDE only):

```ini
# .editorconfig
[*.cs]
dotnet_diagnostic.ATC_API_CLT004.severity = warning
```

**Fix:** decide what an unknown value means. Read `IsKnown` in the same condition
(`status.IsKnown && status != DeviceStatus.Online`, `!status.IsKnown || ...`) - a comparison in such a condition is
not reported - give a fallback with `KnownOr` (`status.KnownOr(DeviceStatus.Offline) != DeviceStatus.Online`: the
value is always a listed one, so it is not reported either), or `switch` on the value with a `default` that says it.
A comparison of two values is not reported.
Where "not X" is what you mean, suppress it there (`#pragma warning disable ATC_API_CLT004`).

---

## 📡 Streaming Rules (STREAM)

Rules of streamed bodies - Server-Sent Events, JSON Lines, JSON Text Sequences, `multipart/mixed`. See
[[Working with JSON Lines]] and [[Working with Server Push]].

| Rule ID              | Severity | Description                                                                              |
|----------------------|----------|------------------------------------------------------------------------------------------|
| ATC_API_STREAM001    | ℹ️ Info  | Streaming media type declares `prefixEncoding` — not yet implemented, currently ignored  |
| ATC_API_STREAM002    | ❌ Error | A request body declared only as `text/event-stream` or `multipart/mixed`. No generated client sends such a body and the server does not read it, so it would be dropped. Send a stream of records as JSON Lines (`application/jsonl`) or a JSON Text Sequence (`application/json-seq`) - the server reads it record by record and every client writes it. Not reported when another media type (JSON) is declared beside it: that one is sent. Operations and webhooks, every strategy |
| ATC_API_STREAM003    | ❌ Error | A request body declared as JSON Lines (`application/jsonl`, `application/x-ndjson`, `application/x-jsonlines`) or a JSON Text Sequence without the schema of its records - no `schema` and no `itemSchema`. The records cannot be typed, so the body would be dropped. Declare a `schema` (one record, or an array of them) or an OpenAPI 3.2 `itemSchema`. Operations and webhooks, every strategy |

### ATC_API_STREAM002

```yaml
# ❌ Nothing sends this body
requestBody:
  content:
    text/event-stream:
      schema: { $ref: '#/components/schemas/Reading' }

# ✅ A stream of records, read by the server one at a time
requestBody:
  content:
    application/jsonl:
      schema: { $ref: '#/components/schemas/Reading' }
```

### ATC_API_STREAM003

```yaml
# ❌ The records have no schema
requestBody:
  content:
    application/jsonl: {}

# ✅ One record (an array schema means "its items")
requestBody:
  content:
    application/jsonl:
      schema: { $ref: '#/components/schemas/Reading' }
```

---

## 🔔 Webhook Rules (WBH)

Rules of the OpenAPI 3.1 `webhooks:` element. See [[Working with Webhooks]].

| Rule ID        | Severity   | Description                                                                                   |
|----------------|------------|-----------------------------------------------------------------------------------------------|
| ATC_API_WBH001 | ❌ Error   | A webhook operation has no `operationId` - the handler interface is named after it            |
| ATC_API_WBH002 | ⚠️ Warning | A webhook operation has no request body - a webhook normally receives its event in the body   |
| ATC_API_WBH003 | ℹ️ Info    | The document declares webhooks; a handler is generated for each webhook operation             |

---

## 🕳️ Spec Version Migration Rules (VER)

Constructs whose meaning depends on the declared `openapi:` version — the ones to revisit when moving a document from 3.0 to 3.1 or later, and the ones that never meant what they look like they mean. Full background on [[Working with Nullability]].

These run under the **Strict** validation strategy only, and they read the raw specification text rather than the parsed document. That is necessary rather than convenient: in a 3.0 document the parser recognises `nullable`, consumes it, and discards it when there is no `type` to apply it to, so nothing reaches the generator. Reading the text also means every one of these diagnostics carries a real line number.

The rules are arranged so that a **correct document is silent at every version**. A 3.0 document is only told about declarations that are inert *today*; the migration advice fires once you actually raise the version, which is the moment it becomes actionable.

| Rule ID        | Severity   | Fires on       | Description                                                               |
|----------------|------------|----------------|---------------------------------------------------------------------------|
| ATC_API_VER001 | ⚠️ Warning | 3.0 documents  | `nullable` on a schema with no `type` of its own — it has no effect        |
| ATC_API_VER002 | ⚠️ Warning | 3.1+ documents | The `nullable` keyword at a version that removed it                       |
| ATC_API_VER003 | ⚠️ Warning | 3.1+ documents | Boolean `exclusiveMinimum` / `exclusiveMaximum` instead of a numeric bound |
| ATC_API_VER004 | ⚠️ Warning | 3.0 documents  | A `type` array, which 3.0 does not allow                                  |

### ATC_API_VER001

`nullable` is declared on a Schema Object that has no `type` of its own, so per the specification it has no effect — and the generated property is not nullable.

The OpenAPI Initiative's clarification is explicit: `nullable` "adds `null` to the allowed type specified by the `type` keyword, **only if `type` is explicitly defined within the same Schema Object**", and it "does not 'override' or otherwise compete with" a schema pulled in by `allOf`, `oneOf` or `$ref`.

```yaml
# reported - there is no `type` beside the `nullable`
billingAccount:
  nullable: true
  oneOf:
    - $ref: '#/components/schemas/IdName'
```

This warrants a warning precisely because nothing fails. The property is still optional, so the code compiles either way; under `<Nullable>enable</Nullable>` the compiler simply stops warning about unguarded access at the one place a null can still arrive.

**Fix — if the value really can be null**, move the nullability into the composition:

```yaml
billingAccount:
  oneOf:
    - $ref: '#/components/schemas/IdName'
    - type: object
      nullable: true
```

**Fix — if the value never is null**, delete the `nullable` line. It has never had any effect, and translating it would widen a contract that was already correct.

### ATC_API_VER002

The document declares `openapi: 3.1.0` or later but still spells nullability with `nullable`. OpenAPI 3.1 removed the keyword outright — not deprecated, removed — in favour of the JSON Schema type array.

This generator still honours `nullable` at 3.1 and later, so raising the version header does not silently change your models. That is this generator's leniency, not the specification's, and no other tool is obliged to match it.

Reported **once per document**, naming the count and the first line. A specification of any size carries these by the hundred and the change is mechanical, so a list of three hundred identical warnings would be a wall to scroll past rather than a list to work through.

**Fix:**

```yaml
# before
name:
  type: string
  nullable: true

# after
name:
  type: [string, "null"]
```

To keep the legacy spelling deliberately, suppress the rule: `<NoWarn>$(NoWarn);ATC_API_VER002</NoWarn>`. The `MultipartDemo` sample does exactly that, so the samples between them demonstrate both spellings.

### ATC_API_VER003

`exclusiveMinimum` or `exclusiveMaximum` is declared as a boolean in a 3.1+ document.

In 3.0 the bound and its exclusivity were two keywords: `maximum: 10` said where, and `exclusiveMaximum: true` said whether the endpoint was included. JSON Schema — and so 3.1 — folds them into one. A boolean left behind at 3.1 is not a bound, so the exclusivity is dropped and the accepted range quietly widens by one endpoint.

```yaml
# before (3.0 spelling)
value:
  type: number
  maximum: 10
  exclusiveMaximum: true

# after (3.1)
value:
  type: number
  exclusiveMaximum: 10
```

### ATC_API_VER004

A `type` array appears in a document declaring `openapi: 3.0.x`, where `type` must be a single string. This is the migration performed in the wrong order — the properties rewritten in the 3.1 spelling while the version header still reads 3.0.

The document is not valid 3.0, and what a reader makes of the array is its own business, so the resulting model is whatever the parser happened to salvage.

**Fix:** raise the document to `openapi: 3.1.0` (or later), where the type array is correct — or stay on 3.0 and use the 3.0 spelling, a single `type` plus `nullable: true` beside it.

---

## 🔇 Suppressing Rules

A rule about the specification is reported in the specification file. From the narrowest to the widest, it is switched
off or given another severity:

| Where | Reaches | Example |
|-------|---------|---------|
| `x-atc-suppress` in the specification | one operation, one path item (its operations), one component schema, or the whole document | `captureSnapshot` is a GET on purpose |
| `ruleSeverities` in the marker file | the rules about this project's specification, with any severity | Strict's naming rules as suggestions, SCH022 as a suggestion until the `required` lists are written |
| `suppressRules` in the marker file | the rules about this project's specification | a rule the team does not follow |
| a global analyzer config (`is_global = true`) | every rule of the project, with any severity | one severity file for many projects |
| `<NoWarn>` in the project file | every generator rule of the project, also those about the project (`GEN`, `DEP`) | a dependency hint |

An **error** stands for code the generator cannot write: `x-atc-suppress`, `ruleSeverities` and `suppressRules` keep
it. `NoWarn` and a global analyzer config are the compiler's, not the generator's; do not use them to hide an error -
the code it stands for is still not generated.

### 📄 In the specification: `x-atc-suppress`

A list of rule ids (or one id) on the operation, the path item, the component schema or the document:

```yaml
paths:
  /things/{id}/snapshot:
    get:
      operationId: captureSnapshot   # a GET that also stores the picture - named for what it does
      x-atc-suppress: [ATC_API_OPR003]
components:
  schemas:
    LegacyMode:
      type: string
      x-atc-suppress: [ATC_API_NAM005]
      enum: [fast_lane, slow_lane]
```

On an operation it covers what the rules find at that operation (its operationId, parameters, tags and responses) -
under every validation strategy, also for `ATC_API_SRV002` - on a path item that for each of its operations and the
path itself, on a schema its name, properties and enum values. On the document it covers every place - like
`suppressRules`, but written in the specification for every project that reads it.

### 📋 In the marker file

```json
{
  "validateSpecificationStrategy": "Strict",
  "suppressRules": ["ATC_API_NAM005"],
  "ruleSeverities": {
    "ATC_API_SCH003": "suggestion",
    "ATC_API_SCH022": "suggestion"
  }
}
```

`ruleSeverities` sets a rule's severity in every marker file (`.atc-rest-api-server`, `.atc-rest-api-client`,
`.atc-rest-api-server-handlers`), for a single and a multi-part specification: `none` and `silent` switch the rule off,
`suggestion`, `warning` and `error` set its severity, `default` keeps it - there is no `info`: an Info is
`suggestion`. The generator applies it itself. A rule id it does not know, or a value that is none of these, is
reported as a problem of the marker file (`ATC_API_GEN014`). A rule in
`suppressRules` is off whatever `ruleSeverities` says.

### ⚙️ Not in .editorconfig

An `.editorconfig` section for the specification (`[*.{yaml,yml}]` with `dotnet_diagnostic.ATC_API_SCH022.severity =
suggestion`) does **nothing**: the compiler gives the severities of an `.editorconfig` section to the C# files it
matches, never to an additional file such as the specification. Use `ruleSeverities`. A **global** analyzer config
does reach these rules, because the compiler applies it to every diagnostic of the project. Name it in the project
file (or in a `Directory.Build.props`), so that a project without C# files of its own gets it too:

```ini
# rules.globalconfig
is_global = true
dotnet_diagnostic.ATC_API_SCH022.severity = suggestion
```

```xml
<ItemGroup>
  <GlobalAnalyzerConfigFiles Include="$(MSBuildThisFileDirectory)rules.globalconfig" />
</ItemGroup>
```

### 🧱 In the project file

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ATC_API_NAM001</NoWarn>
</PropertyGroup>
```

`NoWarn` works for every generator rule, also those not about the specification, but only for the whole project.

---

## ⚖️ Validation Strategies

The source generator supports different validation strategies. Each one runs the rules of the one above it, plus its
own:

| Strategy      | Runs |
|---------------|------|
| 🚫 `None`     | The rules about what the generated code could not carry or would get wrong, marked "Every strategy, `None` included" in the tables above: a document the reader could not read as one (a value of the wrong kind, a schema that contains itself), two names that become one C# name (SCH018, OPR032), a reference to nothing (SCH013, SCH027, SEC012), a parameter or a path template the code cannot carry (OPR012, OPR033, OPR036-038, PTH001), constraints it cannot carry (SCH024-026), status ranges and HEAD content (OPR034, OPR039), a media type declared twice (OPR040), response `links` (OPR035), a document without operations (PTH002), and the schemas whose properties are generated nullable (SCH022, SCH029). The server's ATC_API_SRV002 is reported whatever the strategy |
| 📋 `Standard` | The above, plus the reader's (Microsoft.OpenApi) errors and warnings, the rules about media-type components and discriminators (SCH019, SCH020), streaming (STREAM001-003), rate limiting (RL001-008), retry settings (RTY001), mutual TLS (SEC011), and a missing operationId as a warning (OPR001) |
| 🔒 `Strict`   | The above, plus the style and design rules: naming (NAM), security configuration (SEC), schemas (SCH001-017), operations (OPR), servers (SRV001), webhooks, and the spec-version rules (VER). A missing operationId is an error here |

Every rule but an error that stops generation can be switched off or given another severity, whatever the strategy -
see [Suppressing Rules](#-suppressing-rules).

**⚙️ Configure via marker file:**

```json
{
  "validateSpecificationStrategy": "Strict"
}
```
