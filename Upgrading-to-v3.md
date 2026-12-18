# ⬆️ Upgrading to v3

> **Who needs to read this:** everyone upgrading from 2.x - in particular APIs and clients that handle **error
> responses**, **file downloads or uploads**, or **XML**, or that use **`x-retry-*`** - v3 is the release that makes every error an
> [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) ProblemDetails, and that reads every body by its declared media
> type.
>
> A server that references **Atc.Rest.MinimalApi** needs **3.1.1**, which makes the same move for the errors it produces (validation,
> unhandled exceptions). A server that builds on an older package stops with `ATC_API_DEP013`, and
> `migrate validate` warns about it (and about an Atc.Rest.Client older than 2.8.1) before a migration. Both are covered here, per consumer: [the server](#️-server-handlers-and-the-wire),
> [the C# client](#-c-client), [the TypeScript client](#-typescript-client),
> [extensible enums in the clients](#-extensible-enums-c-and-typescript-clients),
> [files and XML](#-files-and-xml) and [what Atc.Rest.MinimalApi 3.1.1 changes](#-atcrestminimalapi-311).
>
> The full contract is on [[Working with Error Responses]].

---

## 📋 Summary for leads

| | |
|---|---|
| **Who is affected** | Nearly every API: v3 changes the error responses of every server, and the generated code of every client |
| **Effort** | Per service: update three packages, build, fix what the compiler reports (mostly error factories and nullable reads), regenerate the TypeScript clients. The work grows with the handlers that built v2's error shapes by hand and the consumers that parse them |
| **Your API's consumers see** | Error bodies become RFC 9457 ProblemDetails (`application/problem+json`, the message in `detail`); `format: date` values are `yyyy-MM-dd`; validation errors name fields as they are sent. Tell them before you deploy |
| **Rollout** | Upgrade a server and its clients together. Enums need it only where a value differs from its C# member name by more than casing (`in-progress` / `InProgress`) - [the enum break](#behavior-changes-you-cannot-see-at-compile-time). Where that is not possible: `"readEnumMemberNames": true` for enums during the rollout, and the [restore switches](#restoring-v2-behavior-where-you-need-it) for the error handling. Across several services, migrate the producers (the APIs that publish a client) first - see the [order](#the-order-across-services) |
| **Prerequisites** | .NET SDK 10.0.401+, `Atc.Rest.MinimalApi` 3.1.1+, `Atc.Rest.Client` 2.8.1+ |
| **The steps** | The [checklist](#-checklist) at the end of this page |

## ⚡ Breaking changes at a glance

**Compile breaks** - the build tells you where:

| Area | v2 | v3 |
|---|---|---|
| Build | any .NET 10 SDK | SDK 10.0.401+ (`CS9057` otherwise) |
| Error factories | `NotFound("text")` | the declared model, or a ProblemDetails when none is declared ([source breaks](#source-breaks)) |
| Optional model properties | non-nullable with a default | nullable (`?`) - [C# models](#-c-models-server-and-client) |
| `format: date` | `DateTimeOffset` | `DateOnly` |
| Host wiring | `Use{Project}Api(configure)` + `Map{Project}Api()` | `Use{Project}ApiMiddleware(o => o.ConfigureErrorHandling = configure)` + `Map{Project}ApiEndpoints()`; `Map{Project}ApiEndpoints()` without `Use{Project}ApiMiddleware()` throws at startup - [host wiring](#host-wiring-new-on-by-default) |
| Host method names (3.3) | `Add{Project}Api()` / `Use{Project}Api()` / `Map{Project}Api()` (also 3.0 - 3.2) | `Add{Project}ApiServices()` / `Use{Project}ApiMiddleware()` / `Map{Project}ApiEndpoints()`, same arguments - [host wiring](#host-wiring-new-on-by-default) |
| Client enums | C# `enum` | extensible enum struct - [[Working with Extensible Enums]] |
| File downloads in clients | `byte[]` / `BinaryEndpointResponse` | `DownloadedFile` - [files and XML](#-files-and-xml) |
| TypeScript results | v2 arms | new arms (`clientError`, ...) - [TypeScript client](#-typescript-client) |
| `type: number, format: decimal` | `double` | `decimal` |
| A `oneOf`/`anyOf` without `discriminator` whose variants share a property that is no discriminator (a `color` on every shape) | dispatched on that property; the variants derived from the base type | told apart by their properties: a wrapper type (`new Shape(circle)`), the variants no longer derive from it - see [Auto-Detected Discriminator](Working-with-OpenAPI#auto-detected-discriminator) |
| A TypedClient that uploads a file (or uses the Result style) in a project without `Atc.Rest.Client` | compile errors in generated code | `ATC_API_DEP014` names the package; a TypedClient without files needs no `Atc.Rest.Client` at all |
| An OpenAPI 2.0 document under `Standard` / `None` | generated from, untested | `ATC_API_VAL002`, nothing generated |

**Breaking-build note.** [`ATC_API_SCH022`](Analyzer-Rules) (an object schema without a `required`
list) is a warning under every validation strategy, and [`ATC_API_SCH029`](Analyzer-Rules) (a required
`readOnly`/`writeOnly` property generated optional) is a warning too. A Release build with `TreatWarningsAsErrors`
can fail on them. The fix is in the specification (list `required`, split the request and
response schemas, or - for a schema optional on purpose - `required: []` (OpenAPI 3.1+) or `x-atc-suppress`); to build while you get there, lower
both in the marker file:

```json
{
  "ruleSeverities": {
    "ATC_API_SCH022": "suggestion",
    "ATC_API_SCH029": "suggestion"
  }
}
```

`suggestion` is the Info severity (there is no `info` value); `none` switches a rule off.

**Silent changes** - nothing fails to compile, the behaviour or the wire changes:

| Area | v2 | v3 |
|---|---|---|
| Error bodies on the wire | a JSON string, the argument's JSON, or empty | ProblemDetails for every error ([the table](#-what-changed-in-one-table)) |
| `403` | an authentication challenge | a plain 403 ProblemDetails |
| `format: date` on the wire | a date-time | `yyyy-MM-dd` |
| `format: uri` | relative text accepted | an absolute URI, else 400 (use `uri-reference` for relative) |
| Enum values in a JSON body | the C# member name | the value from the specification, in any casing |
| `x-retry-*` | POST/PATCH retried | POST/PATCH retried only with `x-retry-enabled: true` |
| Multi-part specifications | not validated | validated like one file; new diagnostics can appear |
| An unreadable marker file | a warning, generated from defaults | an error, nothing generated |
| A property that is `required` and nullable | `[Required]`: an explicit `null` was a 400 | must be present, `null` accepted (`[JsonRequired]`) |
| An unknown value of an auto-detected discriminator | read as the first variant | a `JsonException` (a 400 on the server) |
| A v2 `Use{Project}Api()` without arguments | the global error handler only | the whole pipeline: also status code pages, authentication in every environment, the rate limiter, the output cache - [host wiring](#host-wiring-new-on-by-default) |
| The validation message of a one-sided `minimum` / `maximum` | "must be between -9.22E+18 and 100" | "must be at most 100" ("at least", "less than", "greater than") |

---

## 🧰 The build needs .NET SDK 10.0.401 or later

The 3.0 source generator is built against Roslyn 5.9, so the C# compiler that runs it must be Roslyn 5.9 or later: .NET SDK **10.0.401** or later, and an IDE that uses it. With an older SDK the build reports `CS9057` (the analyzer references a newer compiler version) and generates nothing - the build then fails on the missing generated types. *Action:* update the SDK on developer machines and CI (`actions/setup-dotnet` with `10.0.x` installs the latest); a `global.json` that pins an older SDK must allow 10.0.401 or later.

## 🔄 What changed, in one table

| Status (nothing declared in the spec) | v2 on the wire | v3 on the wire |
|---|---|---|
| 400 from a handler | JSON of the argument, `application/json` - or an empty body | `ValidationProblemDetails` / ProblemDetails, `application/problem+json` |
| 401 | empty | ProblemDetails |
| 403 | an authentication **challenge** (`Forbid()`) - without an auth scheme a **409** | ProblemDetails with status 403 |
| 404, 409, 422 | a JSON **string** `"message"`, `application/json` | ProblemDetails, `detail` = the message |
| 429 | empty, `retryAfterSeconds` ignored | ProblemDetails + `Retry-After` header |
| 500, 504 | JSON of the argument, `application/json` | ProblemDetails, `application/problem+json` |
| any other 4xx/5xx | ProblemDetails | ProblemDetails (unchanged) |
| any error left with an empty body | empty | ProblemDetails (host wiring below) |
| malformed JSON / unknown route / wrong method | empty | ProblemDetails (host wiring below) |
| a JSON body value that does not convert to its type (an invalid `uuid` or `date`) | empty | `ValidationProblemDetails` naming the value (`"errors": { "id": [...] }`) |
| a JSON body that is not well formed or is cut short | empty | ProblemDetails 400 for the body (`detail`: "The JSON request body is invalid: …"), keyed under no member |

Declared bodies are now honored for **every** status: a model `T` is written as `T` with the declared media type, a
`text/*` string as text. In v2 the 404/409/422 factories ignored the specification and always took a `string`.

A problem object a handler passes to a factory (`BadRequest(errors)`, `InternalServerError(error)`,
`Conflict(problem)`, …) is written as it is, with the factory's status: a `ValidationProblemDetails` keeps its
`errors` whatever factory takes it, and a problem type of your own (`class OutOfStockProblem : ProblemDetails`) keeps
its properties.
The factory sets the object's `Status` to the response's status.

---

## 🖥️ Server: handlers and the wire

### Source breaks

| v2 handler code | v3 | Fix |
|---|---|---|
| `NotFound("…")` or `NotFound()` where the spec declares a **model** for 404 (same for 400, 409, 422, 429 and any other status) | the factory is `NotFound(T error)`: the model is required, so neither a string nor the call without it compiles. A model with a `title`, `status` or `detail` property can hold the host's ProblemDetails and keeps `NotFound(T? error = null)`. A 429 takes the model first: `TooManyRequests(T error, int? retryAfterSeconds = null)` | return the declared model, or remove the `content` from the spec to get a ProblemDetails |
| `Forbidden()` expecting the authentication scheme's *forbid* behavior (e.g. a cookie scheme's redirect to an access-denied page) | always a plain 403 ProblemDetails | enforce the rule with the spec's roles / policies (`x-authorize-roles`, OAuth2 scopes) so `RequireAuthorization` forbids before the handler runs - see [Working with Security](Working-with-Security) |
| a spec schema named `ProblemDetails` / `ValidationProblemDetails` used as `MyApi.Generated.Models.ProblemDetails` | not generated on the server when nothing else references it; the factories use `Microsoft.AspNetCore.Mvc.ProblemDetails`. When another schema extends it or holds it as a property, it is still generated (the models need it), and the Results files alias the name to the Mvc type | use the Mvc type in handlers |
| an inline (unnamed) error schema - in 2.x it shared the `{Operation}Response` naming of the inline success model and could fail to compile | now generated as `{Operation}{Status}Error`, e.g. `GetItemNotFoundError` | nothing, unless you worked around the 2.x build error - then use the new name |

**Every error is one `Error` model.** A specification that declares `Error { code, message }` as
`application/json` for its 400/404/409/503 hits the first row at every `NotFound("…")`. Besides returning the model
or removing the `content`, there is a third fix that keeps the specification documenting the body and keeps the
handlers as they are: declare the error as a schema **named `ProblemDetails`**. No model is generated for it, the
factories take the framework's type, and `NotFound(string? message = null)` stays. It is the schema's name that
decides, under `application/problem+json` (what is on the wire) as well as under `application/json`:

```yaml
responses:
  '404':
    description: Not found
    content:
      application/problem+json:
        schema:
          $ref: '#/components/schemas/ProblemDetails'
components:
  schemas:
    ProblemDetails:
      type: object
      properties:
        type: { type: string }
        title: { type: string }
        status: { type: integer, format: int32 }
        detail: { type: string }
        instance: { type: string }
```

An EndpointPerOperation client from the same specification uses its own `ProblemDetails` for it and says nothing:
the schema is RFC 9457's shape, which the client's type holds. `ATC_API_SCH021` warns only when the schema has a
property that type drops (`code`, `traceId`) or a field of another type.

**Handler unit tests.** What `result.Result` holds changed, so a test that asserts the concrete framework type
(`BeOfType<NotFound<string>>()`, `Conflict<string>`, `BadRequest<Error>`) fails:

| Factory | `result.Result` in v3 |
|---|---|
| a success with a body (`Ok(model)`, `Created(model)`) | the framework's typed result (`Ok<T>`, `Created<T>`) |
| an error given as a message or without one (`NotFound("…")`, `Conflict()`) | `ProblemHttpResult` - a ProblemDetails with the message as `Detail` |
| a validation error (`BadRequest(errors)`) | `ProblemHttpResult` whose `ProblemDetails` is the problem with the field errors |
| an error given as its declared model (`NotFound(error)`) | a generated result (internal to the contracts assembly) with the model as its value |
| any of them with a declared response header or a location (`Ok(model, eTag: …)`, `Created(model, location: …)`) | a generated wrapper around the result above: its status code and value are the wrapped result's, and it is an `INestedHttpResult` whose `Result` is the wrapped result |
| a stream (`Ok(items)`) | a generated stream result in `{root}.Generated.Streaming`: `JsonArrayResult<T>` (a JSON array), `JsonLinesResult<T>`, `JsonSequenceResult<T>`, `MultipartMixedResult<T>`, or `StartedStreamResult<T>` around the framework's result (Server-Sent Events). Each is an `IStatusCodeHttpResult` and an `IValueHttpResult` whose `Value` is the items (the `IAsyncEnumerable<T>` the handler returned); `StartedStreamResult<T>` is an `INestedHttpResult` too. v2's `Ok<IAsyncEnumerable<T>>` is gone |

Assert what the response says instead of which class says it - it holds for every row, and for the next change.
Every generated `{Operation}Result` (and webhook result) has `StatusCode`, `Value` and `Problem`, forwarded to the
result it writes through any wrapper (a location, a response header, a stream):

```csharp
var result = await handler.ExecuteAsync(parameters, cancellationToken);

result.StatusCode.Should().Be(StatusCodes.Status404NotFound);
result.Problem!.Detail.Should().Be("No such camera");

// A success: the model (or, for a stream of any format, the IAsyncEnumerable<T> the handler returned)
result.StatusCode.Should().Be(StatusCodes.Status201Created);
result.Value.Should().BeOfType<Thing>();

// A 400: the validation problem, whichever factory made it
result.Problem.Should().BeOfType<HttpValidationProblemDetails>().Which.Errors.Should().ContainKey("name");

// The headers it writes: Location (a 201, a 202, a redirect), the response's declared headers, Retry-After
result.Location.Should().Be("/cameras/c-1");
result.Headers["ETag"].Should().Be("\"v1\"");
```

No cast and no helper to copy: v2's tests cast to the framework's types (`BeOfType<NotFound<string>>()`) or read the
private `innerResult` by reflection. Every operation and webhook result is an `{root}.Generated.IApiResult` - `StatusCode`,
`Value`, `Problem`, `Location` and `Headers` - so a helper shared by the handler tests of every tag takes that one type:

```csharp
public static void ShouldBeCreatedAt(this IApiResult result, string location)
{
    result.StatusCode.Should().Be(StatusCodes.Status201Created);
    result.Location.Should().Be(location);
}
```

A webhook result has no location or headers (both empty). Where a test needs the
framework's typed result itself, `Result` is it (an `INestedHttpResult`): `result.Result.Should().BeOfType<Created<Thing>>()`,
unwrapping a wrapper with headers or a location once more through its own `INestedHttpResult.Result`.

**A host test for the validation keys.** The keys of a validation 400 are the wire names now (`lines`, not
`Request.Lines` or `Lines`, see [Atc.Rest.MinimalApi 3.1.1](#-atcrestminimalapi-311)); they are what a UI maps errors
back to its fields by, and nothing but a test over the real pipeline pins them. [Working with Validations](Working-with-Validations#-error-keys)
has the `WebApplicationFactory` snippet to copy: POST an invalid body, assert the status and the `errors` keys.

Additive changes, source compatible:

- `TooManyRequests(int? retryAfterSeconds = null, string? message = null)` now sets `Retry-After`.
- `Error(T error)` became `Error(T error, int statusCode = 500)`; `Error(string? message = null, int statusCode = 500)`.
- `Unauthorized(string? message = null)` and `Forbidden(string? message = null)` take an optional message.
- A declared `ProblemDetails` adds an `X(ProblemDetails problem)` overload next to `X(string? message = null)`; `X(null)` still resolves to the string overload, as in v2 (`[OverloadResolutionPriority]`).
- `BadRequest(string message)` refuses a request for a reason that is no field error, as `NotFound("…")` does: a 400
  ProblemDetails with the message as `detail`. `BadRequest()` and `BadRequest(null)` keep the validation problem.

### Behavior changes you cannot see at compile time

- **A multi-part specification is validated.** v2 validated a single file only: a specification split into `{Base}_{Part}.yaml` files went from merge straight to generation, whatever `validateSpecificationStrategy` said. The merged document is now validated like a single file, so a multi-part project can report `ATC_API_*` diagnostics it never saw before (and an error stops generation). Fix the specification, or lower the strategy. The merge also tells what it used to do in silence: a part that declares another OpenAPI version than the base is read by its own version (`ATC_API_MPT012`), a part that contributes nothing - a `paths` that is no map, an empty file - is `ATC_API_MPT013`, and a second base specification in the project (a file that is no part of the first, `Legacy.yaml` next to `Api.yaml`) is an error, `ATC_API_GEN021`, naming both - v2 generated from whichever it saw first. The endpoint-injection generator (`[EndpointRegistration]`) reads the base merged with its parts, as the server generator does; v2 read the base file alone, so no endpoint declared in a part was injected.
- **A value of another kind where an object belongs is an error, whatever the strategy.** A media type, response, path item or schema written as a string (`application/json: text`) was read by v2 as nothing there, and a generator could crash on it (`ATC_API_GEN001`/`003`/`005`). v3 reports each as `ATC_API_VAL001` naming the place, also under `validateSpecificationStrategy: None`, and nothing is generated. A document the parser throws on (an unknown `openapi` version, an empty `$ref`) now says why next to the parse error.
- **A schema that contains itself is an error, whatever the strategy.** A component schema that inherits itself (`allOf`), aliases itself (a bare `$ref`) or lists itself (the `items` of an array alias) took the v2 build process down with a stack overflow that nothing could report. v3 reports it as `ATC_API_SCH023` naming the cycle (`A -> B -> A`), also under `validateSpecificationStrategy: None`, and nothing is generated. A schema that refers to itself from a property (a tree) is unchanged.
- **What the generated code would name and not find is an error, whatever the strategy.** v2 checked a `$ref` in a few places only and generated from the rest, so a reference to a schema that is not there inside an `allOf`, an array's `items`, `additionalProperties`, a header, a streaming `itemSchema`, or a reference to a missing parameter, response or request body came out as C# naming a type that does not exist. v3 reports every dangling reference as `ATC_API_SCH013` naming the place, also under `validateSpecificationStrategy: None`. A reference v3 cannot follow - to another file or a URL, a pointer into a component, a 3.1 `$dynamicRef` - is `ATC_API_SCH027` (v2 named only its last segment as missing, or typed a `$dynamicRef` after its anchor), and the reader's own warnings are now reported as `ATC_API_VAL003`. Likewise a parameter with neither `schema` nor `content` (v2 gave the clients an `object`) is `ATC_API_OPR033`, a component schema typed only `null` (nothing was generated for it) is `ATC_API_SCH024`, and two operationIds that differ by case only (`getUser` and `GETUSER`: one generated file) are `ATC_API_OPR032`. A specification with no operations gets a warning, `ATC_API_PTH002`, and no unified `Add…ApiServices()`/`Use…ApiMiddleware()`/`Map…ApiEndpoints()` extensions (they named namespaces that did not exist).
- **A marker file the generator cannot read stops generation.** v2 warned (`ATC_API_GEN013`) and generated from the defaults - `generate: true`, the project's namespace, every mode on `Auto` - so a typo in a value (`"generate": "yes"`, `"namespace": 5`, `"overlays": "x"`) or a stray comma built a different project without a word in the build output beyond a warning. v3 makes it an error that names the setting and the kind expected, and generates nothing until it is fixed. Two marker files of one kind in a project, which v2 resolved by taking the first one it saw, are `ATC_API_GEN020`.
- **A `const` without a `type` is a string.** JSON Schema 2020-12 needs no `type` next to `const`, and v2 generated such a property as `object`, which no client could pass the value to. v3 generates `string` (the reader keeps a const as text) for a model property, a parameter and a type name; `ATC_API_SCH016` still notes the const. A `const` with a `type` is unchanged.
- **The `ATCAPI_FEAT001-004` informations are gone.** v2 reported `readOnly`/`writeOnly`, callbacks and several `servers` as unsupported long after they were, and `links` under an id outside the `ATC_API_` family. v3 reports response `links` - the one feature nothing is generated from - as `ATC_API_OPR035` naming the operations, and nothing for the other three. *Action:* remove a `dotnet_diagnostic.ATCAPI_FEAT00x.severity` line from `.editorconfig`. To change `ATC_API_OPR035`, use the marker's `ruleSeverities` (`"ATC_API_OPR035": "none"`) or `x-atc-suppress` - an `.editorconfig` section never reaches a rule about the specification, which is no C# file (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)).
- **Every diagnostic carries its category as its title.** v2 showed the raw rule id as the title of CACHE, CLT, MPT, RL, STREAM, VER and WBH diagnostics in the error list; v3 shows "Caching", "Client Configuration", "Multi-Part Specification", "Rate Limiting", "Streaming", "Specification Version" and "Webhook".
- **A parameter or form field whose wire name holds a quote or a backslash generates.** v2 wrote the name raw into `[FromQuery(Name = "…")]`, the client's `WithQueryParameter("…")`, `queryParams.Add($"…=…")`, `Headers.Add("…")` and the form-field names, so the generated project did not build; v3 escapes them (the `HostileSpec` scenario carries such a parameter).
- **A generator failure names the exception.** `ATC_API_GEN001`/`003`/`005`/`008` carry the exception type, the first frames of its stack and the inner exception (v2: the bare message, "Object reference not set to an instance of an object" for the most common one), and the steps before the specification is identified (overlays, base file) are under the same catch (v2 could crash the generator - `CS8785` - instead).
- **The `ExecuteAsync` rewrite of an implemented handler takes the whole parameter list.** When an operation changes, the domain generator rewrites the `ExecuteAsync` signature of the handler that implements it. v2 stopped at the first `)` - a `default(CancellationToken)` or an attribute argument with parentheses left a truncated, non-compiling signature - rewrote every match, and wrote the file back with a BOM. v3 matches the balanced parameter list, rewrites that one method, and keeps the file's encoding (no BOM unless it had one).
- **Webhook endpoint metadata is the endpoint metadata.** A webhook response whose status has no `StatusCodes` constant (`499`) is described by its number (v2 wrote `StatusCodes.Status499`, which does not exist), and an error response is described as the shape its body declares (`.ProducesProblem(StatusCodes.Status422UnprocessableEntity)`, a `default` as its 500 problem; v2 wrote `.ProducesValidationProblem()` for every `default`).
- **A response for a status range is generated as its first status.** `2XX`, `4XX`, `5XX` (the Microsoft Graph style) name no status a server could answer or a client could read with: v2 generated a result class with no factory for it, so no handler compiled, and the clients dropped it. v3 generates the range as its first status (`2XX` as 200) when the operation does not declare that status, drops it when it does, and says which in `ATC_API_OPR034` under every strategy. Declare each status the operation returns.
- **One rule names the root namespace.** The client resolved it as marker `namespace`, then an `info.title` that already is a namespace, then the specification file's name; the server and the handlers skipped the title. A server generated from `api-1.yaml` with the title `Contoso.Billing` was `Api1.Generated` next to a client in `Contoso.Billing.Generated`. All three follow the client's rule now. **A server project without a marker `namespace` whose `info.title` is a valid namespace other than its file name changes namespace** - set `"namespace"` in `.atc-rest-api-server` to the old one to keep it. A marker `namespace` that had to be rewritten (`Contoso Api`) is reported as `ATC_API_GEN022`. See [Namespace Resolution](Marker-Files#-namespace-resolution).
- **A default next to a `$ref` is the property's (OpenAPI 3.1).** `priority: { $ref: '#/components/schemas/Priority', default: high }` was generated without its default (`Priority? Priority = null`); the server model now has `Priority? Priority = Priority.High`, as for the 3.0 spelling (`allOf: [ $ref ]` with a `default`), and the Zod schema `PrioritySchema.nullish().default('high')`. In an OpenAPI 3.0 document a sibling of a `$ref` is ignored, as 3.0 says. The sibling `description` and `deprecated` were already the property's.
- **A Zod default is a literal that compiles.** A string default was written between apostrophes as it stood - `default: "it's"` gave `'it's'`, which is no TypeScript - and a number the reader did not hold as a 64-bit integer was left out. Both are written as the literal of their value now.
- **The endpoint injection imports the namespaces the client declares.** `[EndpointRegistration("Billing")]` wrote `using Billing.Generated.Things.Endpoints.Interfaces;` whatever the client generated: with one path segment the client declares `Billing.Generated.Endpoints.Interfaces`, and with a `namespace` in the client marker (or an `info.title` that is a namespace) another root - the injected class did not compile. It follows the client's rule now; the attribute still names the specification file.
- **The endpoint injection works for a class in the global namespace and for two classes of one name.** A `[EndpointRegistration]` class without a namespace (the `Program` of top-level statements) got a partial class in `namespace <global namespace>;`, which does not compile; it is declared without a namespace now. Two such classes of the same name in different namespaces wrote the same file (`{Class}.EndpointInjection.g.cs`), and the second failed the whole generator (CS8785, no class injected); the file is named by the namespace as well now (`{Namespace}.{Class}.EndpointInjection.g.cs`).
- **A HEAD operation has no value.** An answer to a HEAD has no body, but a specification often gives its HEAD the responses of its GET - and v2 then typed a model that is never there: the typed client returned `null` as a non-nullable `Thing` (Throw style) or an `EndpointResponse<Thing>` without a value, the EndpointPerOperation result had an `OkContent` that threw, and the TypeScript clients an `ApiResult<Thing>` whose `data` was `undefined`. v3 does not generate the content of a HEAD's responses: `Task` / `EndpointResponse`, no `OkContent`, `ApiResult<void>`, and the server's result factory takes no value (`Ok()`). `ATC_API_OPR039` (a warning under every strategy) names each such operation. Code that read the value of a HEAD call no longer compiles - it never had one; read the response's headers instead. On the way, a warning that is about what the generator rewrites in the specification (`ATC_API_OPR034`, `ATC_API_OPR039`) is reported on every build pass, not only on the first one over an unchanged specification.
- **A result factory takes the headers its response declares.** v2 generated nothing from a response's `headers`: a handler wrote them through `IHttpContextAccessor`. Each declared header is now an optional, typed parameter after the ones the factory has - `GetSummaryResult.Ok(summary, eTag: etag)`, `NotModified(eTag: etag)`, `Ok(eTag: etag)` for a HEAD - written with the result (an integer, a boolean, a date-time as RFC 3339 or as the HTTP date for `Last-Modified` and its kind, an array joined by commas). Nothing that compiled changes: the parameters are optional even for a header marked `required`, and a factory called without them returns the result it did. See [Response headers](Working-with-OpenAPI#-response-headers). The EndpointPerOperation client reads them back: its result (and the result's interface - a hand-written implementation of `I{Operation}EndpointResult` needs the new members) has a typed, nullable property per declared header, `result.ETagHeader`.
- **A media type declared twice with another schema is named.** Every generator reads a body by its canonical media type, so `application/json` and `application/json; charset=utf-8` under one response are one declaration and the first is generated. When the second has another schema, `ATC_API_OPR040` (a warning under every strategy) now says which one is not generated; before, it was dropped without a word.
- **React Query: no hook for HEAD, OPTIONS and TRACE.** v2 gave each a `useMutation` hook that invalidated the tag's cached queries when it succeeded - a probe that changes nothing made every list refetch. They get no hook now, as with SWR; call the client method (`api.things.probeThing(id)`) where one is needed.
- **A path template the code cannot carry is an error, whatever the strategy.** A placeholder that is no parameter name (`{*rest}`, `{id:int}`, `{id?}` - ASP.NET route syntax is not OpenAPI), the same placeholder twice, an empty segment (`//`), a quote, backslash, whitespace, `?` or `#` in the path, and unbalanced braces are `ATC_API_PTH001` under every strategy (v2 checked braces under Strict only and wrote the rest into the route and the C# literal as it was). A placeholder no parameter declares `in: path` (`/pets/{id}` with no `id` parameter on the operation or the path item) is `ATC_API_OPR012` under every strategy too - v2 reported it under Strict only, and only when the path item declared no parameter of its own, while the generated client named a variable that did not exist.
- **Names that broke the v2 build now generate.** A real third-party specification carries names C# cannot take as they are, and v2 emitted them raw. v3 makes each an identifier the same way everywhere: a schema named with a keyword is capitalised (`class` is `Class`); a schema named like a type the generated code uses unqualified (`Stream`, `CancellationToken`, `HttpContext`, `IResult`, `DateTimeOffset`, ...) or like a segment of the generated namespaces (`Results`, `Models`, `Generated`, `Endpoints`) is written fully qualified; a path segment without a letter is no namespace (`/2010-04-01/accounts` is `Accounts`, `/3/movies` is `Movies`); a root namespace from a file name or a marker that is no namespace is rebuilt from its words (`my-api.yaml` is `MyApi`, `1api` is `_1api`); an operationId that is no identifier is made one (`repos/get` is `repos_get`, `1stThing` is `Op1stThing`) and a missing one is built from the method and the path the same way in every generator; two parameters that share a name across locations each keep their own property (path `id` is `Id`, query `id` is `IdQuery`, header `Id` is `IdHeader`) - v2 dropped one of them from the parameters record. Two schema names that differ only by case are `ATC_API_SCH018` under every strategy. A specification that compiled under v2 is unchanged by any of this.
- **Media types with parameters or wildcards name the same bodies as the plain ones.** v2 looked a body up by its exact media type, so `application/json; charset=utf-8`, `Application/JSON`, and springdoc's `*/*` or `application/*` under a model were silently dropped (the server wrote no body, the C# clients had no typed result, the TypeScript client read a `Blob`). v3 makes the document's media types canonical before any generator looks: parameters are dropped, the name is lower case, and a wildcard that carries a model schema is `application/json`; a wildcard with a binary schema stays a file. Two declarations that become one media type keep the first.
- **The typed C# client sends relative URLs, so the `HttpClient.BaseAddress` keeps its path.** v2 built `"/api/v1/items"`, which replaces the base address's path: a client configured for `https://gateway/svc-a/` called `https://gateway/api/v1/items`. v3 builds `"api/v1/items"` and the request goes to `https://gateway/svc-a/api/v1/items`. A base address without a path is unchanged. One rule to keep: end a base address that carries a path with `/` - `new Uri("https://gateway/svc-a/")` - because .NET resolves a relative URL against the base's last `/`.
- **A form the framework cannot read is a 400, not a 500.** A multipart body without a boundary, more fields than the framework's limit (1024) or a longer value than it allows, or a body cut short, made `ReadFormAsync` throw inside the generated form-binding step and the error handler answered 500. v3 answers a ProblemDetails 400 whose detail says what could not be read.
- **A file field is bound by the name the specification gives it.** An `IFormFile` endpoint parameter had no `[FromForm(Name = ...)]`, so a field named `upload_file` passed the required check and reached the handler as `null`; a file collection took every file in the form. v3 binds each file field by its own name.
- **A list of numbers in a query or a form binds the same under every host culture.** The generated `ParsableList<T>` parsed each item with the thread's culture, so `?prices=1.5` bound as `15` on a da-DK host. v3 parses invariant, as the scalar binding already did.
- **An optional URI parameter is optional.** A parameter with `format: uri` that the specification does not require was a non-nullable `Uri` on the parameters record, so the server answered a request without it with a 400 and described it as required, and the C# clients had to pass a value. v3 makes it `Uri?`, as every other optional parameter. *Action:* none; code that reads the property gets a nullable annotation.
- **An untyped parameter is a string.** A parameter with `schema: {}` was an `object` on the server (the endpoint failed when it was mapped), an `object` in the C# clients and `unknown` in the TypeScript clients. A parameter value is text on the wire, so it is `string` everywhere now. *Action:* pass a string.
- **An object in the query works.** A query parameter whose schema is a model (`style: deepObject`, or the default `form` with `explode`) did not compile on the server (its wire step took the model for an enum), and the clients sent the record's `ToString()`. Each property is now sent and bound by its own key (`filter[name]=...`, or `page=...`), a bad value is a 400 naming the key. *Action:* none; such an operation now works. See [[Working with OpenAPI]].
- **A query parameter's name is sent escaped.** The C# clients escaped a query value but wrote its name as given, so a name with a character reserved in a query broke the request: `a&b` became two keys, `#` cut the rest of the URL off as a fragment, and JSON:API's `page[size]` went out with raw brackets. Both C# clients now send the name URI-escaped (`page%5Bsize%5D`), as the TypeScript clients already did; a server decodes it to the same key. A plain name (letters, digits, `-`, `_`, `.`, `~`) is unchanged. *Action:* none. The EndpointPerOperation client needs Atc.Rest.Client 2.2.0 or later, which escapes keys.
- **A parameter that cannot be bound is reported, not generated broken.** A parameter whose value the generated code cannot carry (a nested object in the query such as Spring's `pageable`, a model in a header, a `oneOf` without a type) got the `ATC_API_OPR026` warning "emitting default form serialization" - and then the server did not compile and the clients sent the record's `ToString()`. It is `ATC_API_OPR037` now: a client leaves the parameter out with a warning (every other part of the operation is generated), a server generator reports an error. *Action:* for a server, declare the object's properties as parameters of their own, send it as `deepObject` with one value per property, or move it to the request body.
- **A form field that is an object is a JSON part.** A `multipart/form-data` or URL-encoded body whose model has a field that is a model, a map or a `oneOf`/`allOf` model (or a list of one) did not compile on the server (its form step took the model for an enum), and the C# clients sent the record's `ToString()` (the TypeScript clients `[object Object]`); only a plain model field was warned about, as `ATC_API_OPR031`. In a multipart body such a field is now an `application/json` part, as OpenAPI encodes it (a list of one is a part per item): every client sends it as JSON, and the server reads it through the app's JSON options - a part that is no such value is a 400 naming the field. A URL-encoded form has no encoding for it, nor has a multipart field whose `encoding` names another media type: that is `ATC_API_OPR037` - a client leaves the field out with a warning, a server generator reports an error. *Action:* a server or client of another stack that exchanged such a field in some other shape must send or read an `application/json` part. For a URL-encoded body, declare the field as scalars, or the body as `multipart/form-data` or `application/json`.
- **A parameter that wraps an enum in `allOf` binds on the server.** `allOf: [$ref: State, {}]` (how OpenAPI 3.0 adds `nullable` or a description to a reference, as springdoc writes it) was an `object` on the server's parameters record, and the endpoint failed when it was mapped. It is the referenced type now, bound by its wire value, as the C# clients already typed it. *Action:* handler code reads the enum instead of an `object`.
- **An inline enum named like a component schema gets an `Enum` suffix.** The inline enum of a property is named `{Model}{Property}`; when a component schema already has that name (`Thing.type` next to a component `ThingType`), both were generated as `ThingType`: in one namespace one of them was lost, across namespaces a reference was ambiguous (CS0104). The inline one is `ThingTypeEnum` now. *Action:* only for such a collision, rename the inline enum's type in your code.
- **`includePaths` / `excludePaths` no longer stick.** Removing a path filter from a marker brings the paths back on the next build (v2 kept them filtered until the specification changed or the compiler process restarted). The handler-scaffold generator applies the filter too (v2 scaffolded every operation, so a filtered server left scaffolds implementing interfaces it never generated).
- **A path filter filters the diagnostics too.** The rules about paths and operations judge only the operations `includePaths` / `excludePaths` keep, so a left-out operation reports no warnings about code that is never generated, and an error there - an unbindable parameter (`ATC_API_OPR037`) is one to a server - does not stop the generation. A left-out file upload no longer asks a TypedClient for Atc.Rest.Client (`ATC_API_DEP014`), and a class with `[EndpointRegistration]` no longer names the endpoints of left-out operations (it did not compile). The rules about the component schemas (`ATC_API_SCH022` among them) still judge every schema, as every one is generated. *Action:* none. See [[Analyzer Rules]].
- **Content-Type** of errors is `application/problem+json`. Clients that compare the header to `application/json`
  exactly must compare the media type and accept `+json`.
- **A 404/409/422 body is an object**, not a string. A client that read `"Item not found"` now reads
  `{"title":"Not Found","status":404,"detail":"Item not found",…}`.
- **400 with nothing declared** is written as a validation problem: `errors` keyed by the wire names the client
  sent (Atc.Rest.MinimalApi 3.1.1).
- **Endpoint metadata** (`.Produces…`) now matches the wire, so a runtime OpenAPI document changes: errors are
  described as `application/problem+json`, declared models with their declared media type.
- **Statuses below 400 follow RFC 9110** (v2 answered every one but 200/201/202/204 with a ProblemDetails of that
  status): a declared 203/206/207/208/226/300 writes its declared body (`PartialContent(T response)`); 205 and 304
  write no body; 301/302/303/307/308 take the location as a `Uri` (`SeeOther(Uri location)`) and write the
  `Location` header; a `1xx` gets no factory at all (ATC_API_OPR030). v2 had `X(string? message = null)` for all of
  them: a call with a message no longer compiles for a redirect (pass the location) or a JSON body (pass the model).
  **A status declared with a text body** (`text/plain`) takes `X(string content)`, so a v2 `X(message)` call still
  compiles - it now writes the message as the declared text body instead of a ProblemDetails.
- **Status names use the RFC names**: 307 is `TemporaryRedirect` (v2 could produce `RedirectKeepVerb`), 303
  `SeeOther`, 302 `Found`, 301 `MovedPermanently`, 300 `MultipleChoices` - for factories and the C# client's
  `Is…` accessors.
- **A string enum is a string on the wire, in every host.** A server enum whose values are written like their members
  (`enum: [Pending, Running]`) now carries a `[JsonConverter]` - the generated `EnumWireConverterFactory`, like every
  string enum. In a host that registers no `JsonStringEnumConverter` (the scaffolded hosts and several samples did
  not), v2 wrote such a value as the member's **number** (`"state": 1`) - against the specification, and wrong for
  the TypeScript client. Hosts that already wrote strings write the same values; a converter the host registers no
  longer decides (next point). Clients that read the number must read the value.
- **An enum is on the wire as the specification writes it, whatever enum converter the host registers.** An integer
  enum (`type: integer, enum: [1, 2, 3]`) carries `[JsonConverter(typeof(JsonNumberEnumConverter<Level>))]`, and the
  generated `EnumWireConverterFactory` goes first in the server's JSON options (`Add…ApiServices()`), the typed client's and
  the EndpointPerOperation client's serializer: v2 wrote `"level": "Medium"` where the specification says `2` in every
  host with a `JsonStringEnumConverter` (the samples register one) and in both C# clients, which registered one
  themselves. A string enum is read from its values only - `{"state": 42}` is a 400 (v2: a member that does not
  exist) - and two values that differ in case only (`active`, `Active`) keep their own values (v2 wrote the second
  as `"Active2"`). A value listed twice is one member, with `ATC_API_SCH026`. Both C# clients write an integer enum in
  a path, a query string or a header as its number (`?level=3`, v2: `?level=High`). *Action:* a host that relied on
  its `JsonStringEnumConverter` to write integer enums as names, or a naming policy on it to rewrite string enum
  values, gets the specification's values now. The host keeps its `JsonStringEnumConverter` for its own enums: the
  factory serves only the enums of the specification. Why both are needed, and where the converter runs in a
  request: [The enum wire converter, step by step](Working-with-Enums#the-enum-wire-converter-step-by-step).
- **A string enum whose values differ from its member names by more than casing: v2 and v3 do not understand each
  other.** Most specifications write their values in lowercase or camelCase (`enum: [rtsp, http]`,
  `[topLeft, bottomRight]`, `[in-progress, done]`). v2 wrote such a value in a JSON body as the C# member name (`Rtsp`,
  `TopLeft`, `InProgress`) - against the specification. v3 writes the value, and reads the value in any casing only
  one listed value has.

  **Where every value differs from its member name only in casing** (`rtsp` / `Rtsp`, `topLeft` / `TopLeft`), v2 and
  v3 mix both ways with no setting: v3 reads v2's `Rtsp` as `rtsp`, and v2 reads v3's `rtsp` as `Rtsp` (v2's
  `JsonStringEnumConverter` ignores casing when it reads). Such a specification needs no coordinated release for its
  enums. A member name that differs from the value by more than casing (`InProgress` for `in-progress`) breaks both
  ways:
  - **a v2 client against a v3 server:** a body the v2 client sends with `"jobState": "InProgress"` is a **400**
    ("Failed to read parameter … from the request body as JSON"), and a response with `"jobState": "in-progress"`
    fails the v2 client's whole response (a `JsonException`);
  - **a v3 client against a v2 server:** `"jobState": "InProgress"` in a response **fails the whole response** with
    `"extensibleEnums": false` (`RestClientDeserializationException` in the EndpointPerOperation client, a
    `JsonException` in the TypedClient). An extensible enum takes `InProgress` as a value it does not know
    (`IsKnown` false).

  Parameters in the path, the query string, a header or a cookie are not affected: the server binds the member name
  there too. Neither is a request that only differs in casing (`OUTOFSTOCK` for `outOfStock`): every v3 server reads a
  listed value in any casing (see [Any casing on the way in](Working-with-OpenAPI#-any-casing-on-the-way-in)). *Action:* look for string enums with a value
  that differs from its member name by more than casing (a `-`, `_`, space or `:` in it, or a leading digit); if there
  are none, nothing to do. If there are, update servers and clients together. Where that is not possible - a desktop client installed
  apart from its server - set `"readEnumMemberNames": true` in the server marker (and in the client's, for a server
  still on v2) for the rollout: a JSON body may then also carry the member name, in any casing when only one member
  has it, and the value is still what is written. Remove it once every peer is on v3 - each build says it is on
  (`ATC_API_GEN023`, an info diagnostic), so it is not forgotten. See
  [Marker Files](Marker-Files#️-server-contracts-atc-rest-api-server).
- **Property names are written exactly as the specification declares them.** A property whose name already is the
  C# name (`UserId`, `Status`) got no `[JsonPropertyName]` in v2, so ASP.NET Core's camelCase default wrote it as
  `userId` / `status`. Clients that read the camelCase name from a v3 server must use the declared name - the
  generated C# client reads either (case-insensitive), the generated TypeScript client the declared one.
- **A JSON body is written through the `JsonTypeInfo` the app's JSON options resolve.** The results' JSON bodies
  (a declared error model, a JSON string, a body under another JSON media type) and the NDJSON, JSON Text Sequence
  and multipart/mixed streams no longer use the reflection-based serializer overloads, so they are trim- and Native
  AOT-safe: with reflection-based serialization off, the metadata comes from the `JsonSerializerContext` added with
  `ConfigureHttpJsonOptions`. The wire is the same, and ASP.NET Core's JSON result still writes the body. The host's
  `JsonSerializerOptions` become read-only at the first generated (de)serialization, as `System.Text.Json` makes any
  options it has used; a change after that throws `InvalidOperationException`. Configure them at startup
  (`ConfigureHttpJsonOptions`, `Add{Project}ApiServices(json => …)`), before the first request. *Action:* nothing, unless the
  host changed its JSON options after startup.
- **A 400 declared as a string is a warning, `ATC_API_SRV002`,** on an operation that takes input while the
  ValidationFilter is on: an invalid request is answered with a `ValidationProblemDetails` (`application/problem+json`),
  which the declared string cannot carry, so a client reads only the title. It is reported on the operation's line in the specification. *Action (recommended):* remove
  the 400 response's `content`. The 400 is then a ProblemDetails with the field errors, and a handler's
  `BadRequest("...")` still compiles - the generated result puts the text in `detail`:

  ```csharp
  public static CreateThingResult BadRequest(string message)
      => new(TypedResults.Problem(detail: message, statusCode: 400));
  ```

  *Client impact:* the 400's content type changes from the string to `application/problem+json`, so a published
  client's `BadRequestContent` becomes the problem - check what the client's consumers read first. (Declaring the 400
  as `ValidationProblemDetails` changes the client the same way and keeps the field errors typed.) *Escape hatch:* where
  the string body is what the API must keep, switch the rule off with `x-atc-suppress: [ATC_API_SRV002]` on the
  operation or its path item, or `ruleSeverities` / `suppressRules` in the marker for the whole project. Under
  `TreatWarningsAsErrors` (the ATC coding rules turn it on for Release) the warning fails the build, so do one of these
  before the bump is complete.
- **A parameters record builds with the Request Delegate Generator.** ASP.NET Core's RDG (what a Native AOT build
  binds the endpoints with) could not build a record with an optional string or list parameter (CS8639) - one step
  towards a Native AOT server, which is not supported yet. Such a
  parameter keeps its place, type and default in the constructor, but is declared there without a nullable annotation;
  its property, in the record's body, is the nullable type with the attributes, so binding and the handler are
  unchanged. *Action:* only for code that builds parameters records itself (a handler test, say): passing `null` for
  a parameter that has a default now gives the default, as an absent query value does, and a value deconstructed from
  such a position carries no nullable annotation.
- **A stream starts at its first item.** v2's `TypedResults.Ok(stream)` serialized the stream after the status was
  set, so an exception at the first item (a filter parsed inside the stream, a database that cannot be reached) was
  still a problem answer. Every v3 stream result (JSON array, JSON Lines, JSON Text Sequence, `multipart/mixed`,
  Server-Sent Events) waits up to `SequentialStreamWriter.FirstItemWait` (one second by default; a settable static in
  `{root}.Generated.Streaming`, for the whole process) for the first item before it sends the status and the headers:
  a stream that fails within that time is a problem answer (a 500, or the status the exception is mapped to), and a
  quiet stream gets its headers when the time is up. A failure after that - also a first item that comes later than
  `FirstItemWait` and then throws - is a 200 whose body is cut off, and a client sees the error only while it reads
  the items. *Action:* check the input in the handler, before it returns the stream (parse the filter, check that the
  entity exists), return `BadRequest` / `NotFound` from there, and declare those statuses.
- **A client model you persist is written with string enum values.** A string enum in a v3 client carries its own
  converter, so it is a string in every serializer - also in your own (a cache, a queue message, a file). A v2 client
  enum without a converter of its own (one whose values are its member names) was written by the same serializer
  with default options as a number (`"roles":[2]`). An extensible enum
  reads such a number as the member at that position; a v2 reader of a v3-written value (`"roles":["admin"]`) throws a `JsonException`. That happens during a rolling
  deploy (old instances read what new ones wrote) and after a rollback. *Action:* version the cache key or the
  payload (`user:v3:{id}`) when you take the v3 client into code that persists its models.

### Host wiring (new, on by default)

> ℹ️ **3.3 renamed the three methods** after what they do: `Add{Project}ApiServices()`, `Use{Project}ApiMiddleware()`
> and `Map{Project}ApiEndpoints()`. The 3.0 - 3.2 names `Add{Project}Api()`, `Use{Project}Api()` and `Map{Project}Api()`
> are no longer generated. *Action:* rename the three calls in `Program.cs`; the arguments are the same
> (`requireUse: false` included). This guide uses the new names.

The generated `Add{Project}ApiServices()` (services), `Use{Project}ApiMiddleware()` (middleware) and `Map{Project}ApiEndpoints()`
(endpoints) are in the `{root}.Generated.Extensions` namespace (`using Contoso.Api.Generated.Extensions;` in
`Program.cs`). They now call `services.AddProblemDetails()` and `app.UseStatusCodePages()`, so empty-bodied errors and
framework errors get a ProblemDetails too. Both can be turned off:

```csharp
builder.Services.AddContosoApiServices(options => options.UseProblemDetails = false);
app.UseContosoApiMiddleware(options => options.UseStatusCodePages = false);
```

A host that already calls `AddProblemDetails()` / `UseStatusCodePages()` itself (as the 2.x FAQ recommended) keeps
working: `AddProblemDetails()` only registers what is missing, and a second status-code-pages middleware skips a
response that already has a body. You can remove your own calls - keep them only if they configure something
(`AddProblemDetails(o => o.CustomizeProblemDetails = …)`).

A host that calls `UseStatusCodePages()` but **not** `AddProblemDetails()` changes on the wire: its status code
pages wrote a `text/plain` body (`Status Code: 404; Not Found`), and with the ProblemDetails service that
`Add{Project}ApiServices()` registers they write `application/problem+json`. That is the point of the change, but it is a
change its consumers see - tell them with the other error-body changes.

**Without Atc.Rest.MinimalApi too.** v2 generated its `Add{Project}Api()` / `Map{Project}Api()` only for a project
that references the package; a server on the generator alone had `MapEndpoints()` and wired the rest by hand. v3
generates the host methods for both, so the host wiring does not depend on a second package: without it
`Use{Project}ApiMiddleware()` adds `UseExceptionHandler()` where the package's error handler would stand. If your `Program.cs` is
`AddApiHandlersFrom{HandlerProject}()` + `MapEndpoints()`, replace `MapEndpoints()` with `Use{Project}ApiMiddleware()` +
`Map{Project}ApiEndpoints()` and add `Add{Project}ApiServices()` **next to** the handler registration - it registers no
handler, so the handler project's `AddApiHandlersFrom{HandlerProject}()` stays (and
`AddApiValidatorsFrom{HandlerProject}()` where that project has validators). The table in
[[Working with Error Responses]] lists what `MapEndpoints()` alone leaves out
(ProblemDetails, the enum converter, the output cache, authentication before a user-partitioned rate limiter, the
XML problem writer).

```csharp
using Contoso.Api.Generated.Extensions;

builder.Services.AddContosoApiServices();     // the services the specification needs
builder.Services.AddApiHandlersFromDomain();  // the handlers, from Contoso.Api.Domain
// ...
app.UseContosoApiMiddleware();  // new: the middleware the specification needs
app.MapContosoApiEndpoints();   // was: app.MapEndpoints();
```

The handler registration is named after the last part of the handler project's assembly name:
`Contoso.Api.Domain` gives `AddApiHandlersFromDomain()`, `Contoso.Api.Handlers` `AddApiHandlersFromHandlers()`.

**`Use{Project}Api()` means more now.** v2 generated (with Atc.Rest.MinimalApi)
`Use{Project}Api(Action<GlobalErrorHandlingOptions>)`, which added the global error handler and nothing else, and
`Map{Project}ApiEndpoints()`. v3's `Use{Project}ApiMiddleware(Action<ApiMiddlewareOptions>)` adds the whole pipeline the specification
needs - the error handler first, with the `UseGlobalErrorHandler` switch and `ConfigureErrorHandling` for its
options - and `Map{Project}ApiEndpoints()` maps the endpoints and adds no middleware. `Map{Project}ApiEndpoints()` checks that
`Use{Project}ApiMiddleware()` ran first and throws an `InvalidOperationException` at startup when it did not; a host that adds
the middleware itself calls `Map{Project}ApiEndpoints(requireUse: false)`. *Action:* replace
`app.Use{Project}ApiMiddleware(configure); app.Map{Project}ApiEndpoints();` with
`app.Use{Project}ApiMiddleware(o => o.ConfigureErrorHandling = configure); app.Map{Project}ApiEndpoints();`, and add
`app.Use{Project}ApiMiddleware();` before a `Map{Project}ApiEndpoints()` that had none.
A v2 `app.Use{Project}Api()` without arguments still compiles where the v3 name is the same
([`{Project}` is the API's name](#host-wiring-new-on-by-default)), but now adds status code pages, authentication and
authorization, the rate limiter and the output cache too: a host that adds those itself gets them twice - turn off
the switches of what it adds, or follow [a host that orders its own pipeline](#host-wiring-new-on-by-default) below.
A host that keeps `MapEndpoints()` calls `app.UseGlobalErrorHandler(configure)` directly, as before.

**The middleware order.** `Use{Project}ApiMiddleware()` adds, in this order: the error handler (Atc.Rest.MinimalApi's
`UseGlobalErrorHandler()`, or the framework's `UseExceptionHandler()` without the package), status code pages, the
host's own middleware from `AfterErrorHandling` (CORS, HSTS, HTTPS redirection, ...), authentication and
authorization (the rate limiter before them, or after them when a policy partitions by user), and the output cache.
`Map{Project}ApiEndpoints()` adds no middleware. The error handler is first, so an exception from authentication (a
token authority that cannot be reached), from the host's own middleware or from the rate limiter is a ProblemDetails
too.

**A host that orders its own pipeline - the usual case for a migrated host.** `Use{Project}ApiMiddleware()` adds its middleware
where it is called. Most hosts that come from 2.x already have the error handler outermost, status code pages,
authentication and authorization in an order of their own - often with authentication only outside Development - so
start a migration here; `app.UseContosoApiMiddleware(); app.MapContosoApiEndpoints();` with no switches is the default for a new
host. Such a host has two ways:

- **Keep its own middleware** and call `Use{Project}ApiMiddleware()` after its `UseAuthorization()`, with what it adds itself
  turned off. The generator then adds only what the specification knows - the rate limiter (`x-ratelimit-*`) and the
  output cache (it stands aside when the host added `UseOutputCache()` itself) - at that spot. Set the switches your
  specification has: `UseGlobalErrorHandler` exists with Atc.Rest.MinimalApi (`UseExceptionHandler` without it),
  `UseAuthentication` / `UseAuthorization` only when the specification secures an operation.

  ```csharp
  app.UseGlobalErrorHandler();   // the host's own, outermost
  app.UseStatusCodePages();
  // ... HSTS, HTTPS, CORS
  app.UseAuthentication();
  app.UseAuthorization();

  app.UseContosoApiMiddleware(options =>
  {
      options.UseGlobalErrorHandler = false;
      options.UseStatusCodePages = false;
      options.UseAuthentication = false;
      options.UseAuthorization = false;
  });
  app.MapContosoApiEndpoints();
  ```

- **Or not call `Use{Project}ApiMiddleware()` at all** and add every middleware itself - `UseRateLimiter()` and
  `UseOutputCache()` too when the specification declares rate limits or output caching - then
  `Map{Project}ApiEndpoints(requireUse: false)`.

A host whose only reason to order the pipeline was CORS, HSTS or HTTPS redirection needs neither: it puts them in with
`app.UseContosoApiMiddleware(o => o.AfterErrorHandling = pipeline => pipeline.UseCors())`, inside the error handling and before
authentication.

**When to keep your own.** A host that adds authentication only in some environments (outside Development, say) must
turn off `UseAuthentication` / `UseAuthorization` (or skip `Use{Project}ApiMiddleware()`) - otherwise `Use{Project}ApiMiddleware()` adds
authentication in every environment, where it is called. The host's own `UseExceptionHandler()` /
`UseGlobalErrorHandler()`, `UseStatusCodePages()`, `UseAuthentication()` and `UseAuthorization()` then stay in
`Program.cs`; remove none of them. `Use{Project}ApiMiddleware()` still adds `UseRateLimiter()` for a specification with
`x-ratelimit-*` (unless `UseRateLimiter = false`), so a host's own `UseRateLimiter()` is then redundant - and harmless: a
second rate limiter middleware does not take a second permit. A host's own call to `AddApiRateLimiting()` is
redundant too: `Add{Project}ApiServices()` registers the policies already (`UseRateLimiting`). It is harmless -
`AddApiRateLimiting()` registers the policies once, however often it is called, and a repeat call only applies its
own `configure`, so `builder.Services.AddApiRateLimiting(o => o.RejectionStatusCode = 503)` next to
`Add{Project}ApiServices()` still takes effect, in either order. Removing the call is still the clean option. Each middleware
has a switch of its own (`UseGlobalErrorHandler`, `UseStatusCodePages`, `UseAuthentication`, ...).
A feature switch exists only when the specification declares the feature: `UseRateLimiter` / `UseRateLimiting` with
`x-ratelimit-*`, `UseAuthentication` / `UseAuthorization` / `UseSecurity` when the specification secures an operation,
`UseVersioning` with a `versioningStrategy`, `UseOutputCache` / `UseOutputCaching` with `x-cache-type: output`.

Or keep `MapEndpoints()` (or `Map{Project}ApiEndpoints(requireUse: false)`) and take only `Add{Project}ApiServices()` for the services - then the
table in [[Working with Error Responses]] lists what the host wires itself.

**Security declared with Atc's extensions alone counts.** A specification without `components.securitySchemes` whose
access is `x-authorize-roles` / `x-authentication-required: true` is a secured API to the host wiring too: any
operation that requires a caller counts, so `Use{Project}ApiMiddleware()` adds `UseAuthentication()` / `UseAuthorization()`
(authentication before a rate limiter that partitions by user, `x-ratelimit-partition: user`, which would otherwise
read no user and fall back to the IP address), and `ApiMiddlewareOptions.UseAuthentication` / `UseAuthorization`
default to `true`.
The host registers its authentication scheme (`AddAuthentication().AddJwtBearer(...)`, Microsoft.Identity.Web, ...)
as before.

**`{Project}` is the API's name.** The methods are named after the namespace's last segment that names the API: a
trailing `Contracts`, `Api` or `Server` is skipped, and a trailing "Api" is taken off the name. Set the server
marker's `apiName` to choose it.

| Namespace | v2 | v3 |
|---|---|---|
| `Contoso.IoT.Nexus.Api.Contracts` | `AddContractsApi()` / `MapContractsApi()` | `AddNexusApiServices()` / `UseNexusApiMiddleware()` / `MapNexusApiEndpoints()` |
| `Company.Product.Api` | `AddApi()` / `MapApi()` | `AddProductApiServices()` / `UseProductApiMiddleware()` / `MapProductApiEndpoints()` |
| `Showcase` | `AddShowcaseApi()` | `AddShowcaseApiServices()` / `UseShowcaseApiMiddleware()` / `MapShowcaseApiEndpoints()` |
| any, with `"apiName": "Fleet"` | - | `AddFleetApiServices()` / `UseFleetApiMiddleware()` / `MapFleetApiEndpoints()` |

The same name is used for `Add{Project}ApiVersioning()`, `Map{Project}Webhooks()` and
`Add{Project}OpenIdConnectAuthentication()`. *Action:* rename the calls the compiler reports, or set `apiName` to the
old name.

**`Add{Project}Handlers()` is gone** (and `Add{Project}WebhookHandlers()`). Both were public and registered nothing -
their bodies were commented-out hints. The handlers are registered by the handler project
(`AddApiHandlersFrom{HandlerProject}()`, e.g. `AddApiHandlersFromDomain()`); remove a call to either.

**Output caching is wired too** when the specification has `x-cache-type: output`. In v2 the policies were generated
and attached to the endpoints, but nothing cached until the host called `AddApiOutputCaching()` and
`UseOutputCache()` itself. v3's `Add{Project}ApiServices()` registers the policies (`UseOutputCaching`), and `Use{Project}ApiMiddleware()`
adds the middleware after authentication (`UseOutputCache`), so an answer to a token- or cookie-authenticated caller is
never cached. A host that still calls `UseOutputCache()` keeps working (the generated middleware stands aside), so remove
the two calls at your leisure. Webhook receivers stay a call of their own, `app.Map{Project}Webhooks()`: OpenAPI
`webhooks` are requests the API sends, not part of the API it serves.

**Output caching behind a sign-in.** Once it is wired, an output-cached `GET` on an operation that requires a caller
still caches nothing: ASP.NET Core's default policy skips every request with an `Authorization` header or an
authenticated user. `ATC_API_CACHE002` now says so at build time (a warning, so an error with `TreatWarningsAsErrors`).
*Action:* add `x-cache-shared: true` where the answer is the same for every caller, or use `x-cache-type: hybrid` or
remove the output cache where it is the caller's own - see [[Working with Caching]].

---

## 🧱 Validation messages name the value as it was sent

A validation message used to name the C# member while its key named the wire name: `"X-Tenant": ["The Tenant field is
required."]`, `"name": ["The field Name must be ..."]`. The generated server models and parameter records now carry
`[Display(Name = "...")]` with the JSON name, or the parameter's name in the specification, wherever it differs from
the member name, so the message says `The X-Tenant field is required.` and `The field name must be ...` - also for
a property whose only rule is a length, a range or a pattern. A model only XML requests carry is named by its XML
names.

| Change | Impact |
|---|---|
| The text of DataAnnotations messages: the wire name instead of the C# member name | code or tests that compare the message text; the keys are unchanged |
| `[Display(Name = ...)]` on generated server members | anything else that reads a member's display name (a UI bound to the server models) now gets the wire name |

## 🧱 Patterns, formats and a JSON body: what the server rejects

Every row is proven, valid and invalid, in every place a value arrives, by the test-suite report's **Validation** tab.
See [[Working with Validations]].

| Change | Impact |
|---|---|
| A `pattern` is written as `[ApiRegularExpression(@"...")]`, generated into the project and derived from `RegularExpression` (v2: `[RegularExpression]`) - an empty string is matched against the pattern too | a request that sends `""` for a field with a pattern that `""` does not match is a 400 (v2 let it through); allow the empty string in the pattern where it is valid |
| A `pattern` on the `items` of an array is validated per item: `[ApiItemsRegularExpression(@"...")]` (v2: not validated) | a list with an item that does not match is a 400 keyed by the array (`properties`) |
| A `$ref` to a string component (`ProductCode: {type: string, pattern: ...}`) carries the component's constraints, and is a `string` as a parameter, an array item and a response body (server results and both C# clients) | a value that breaks the component's constraints is a 400 |
| `format: uri` must be an absolute URI: `[ApiAbsoluteUri]` on the `Uri` (v2: `Uri` took relative text too) | a relative value is a 400; declare `format: uri-reference` where a relative reference is valid (it stays a `string`) |
| A request body that is one model is read by the model's generated `BindAsync` (the record is `partial`; the parameters record has no `[FromBody]`, the endpoint `.Accepts<T>(...)`) - a JSON value that does not convert to its type (an invalid `uuid`, `date`, `date-time`) is a 400 that names it: `"errors": { "id": [...] }` (v2: `[FromBody]`, a bare 400 that named nothing). So is a polymorphic (`oneOf`) body - its base record is `partial` - and a webhook payload; a JSON list body is the generated `JsonRequestBodyList<T>` (keys `[1].id`) | code that reads a 400 without `errors` for a bad value now gets a validation problem; a handwritten partial of a model or a `oneOf` base must not declare its own `BindAsync`; the parameters record's `List<T> Request` of a JSON list body is `JsonRequestBodyList<T> Request` (a `List<T>`: code that constructs the record passes `new JsonRequestBodyList<T>(items)`) |
| A webhook payload is validated as an operation's body is: `.AddEndpointFilter<ValidationFilter<{Webhook}WebhookParameters>>()` on the webhook endpoint where the operations have it (before, a webhook payload was not validated) | a webhook a sender posts with a value that breaks a constraint is a 400 |
| A `pattern` without `^...$` is matched against the whole value by the TypeScript client's Zod schema too (`/^(?:pattern)$/`), as on the server; `ATC_API_SCH028` (Info) names each such pattern | a TypeScript client rejects a value the pattern only matched inside of; anchor the pattern, or widen it (`.*...`) |
## 🧱 JSON Lines and JSON Text Sequences: streamed bodies

See [[Working with JSON Lines]]. Every row is proven on a live host by the test-suite report's **Features** tab
(streaming and streamed request bodies) and by the JsonLines scenario.

| Change | Impact |
|---|---|
| A request body declared as JSON Lines (`application/jsonl`, `application/x-ndjson`, `application/x-jsonlines`) or a JSON Text Sequence (`application/json-seq`, any `+json-seq`) is a **stream of records**: the server's parameters record has `StreamedRequestBody<T> Request` (an `IAsyncEnumerable<T>`), the C# clients `IAsyncEnumerable<T> Request`, the TypeScript client `body: AsyncIterable<T> \| Iterable<T>`. Before, such a body was dropped without a word: no body property, nothing sent | a handler of such an operation reads `parameters.Request` with `await foreach`; a caller passes the records |
| A record that cannot be read or is not valid is a 400 that names it (`[1].value`), an undeclared media type a 415, a record over 16 MB a 413 | a sender of a broken record gets a validation problem instead of a body the handler never saw |
| A `schema` under JSON Lines, a JSON Text Sequence or Server-Sent Events on a 2xx response **streams without `x-return-async-enumerable`** (OpenAPI 3.2's `itemSchema` already did). Before, the records were dropped: the TypeScript client read nothing (`request<void>`), the server's factory took no stream | the operation's result factory takes an `IAsyncEnumerable<T>`, the C# clients return one, the TypeScript client an `AsyncGenerator<T>`; `multipart/mixed` still streams only with the annotation (it is as often a batch answer) |
| The server answers a JSON Lines or JSON Text Sequence stream with the media type the specification declares (`application/x-ndjson`, `application/geo+json-seq`); before, always `application/jsonl` / `application/json-seq` | a client that checks the `Content-Type` sees the documented one |
| `application/x-jsonlines` and any `+json-seq` media type are streams everywhere; before, `application/x-jsonlines` was typed as a binary file (a TypeScript stream of `Blob`, an upload of `Blob \| File`) | the items are the records |
| `ATC_API_STREAM002` (Error): a request body only as `text/event-stream` or `multipart/mixed`; `ATC_API_STREAM003` (Error): a JSON Lines / JSON Text Sequence request body without a `schema` or `itemSchema` | a specification with such a body (which was dropped) no longer builds: declare JSON Lines with the record's schema |
| The TypedClient reads a `text/*` answer as text on every verb (a POST or PUT that answers `text/plain`); before, only a GET did and the others parsed the text as JSON (and threw) | none - the text arrives |
| The EndpointPerOperation result's `{Status}Content` of a text answer is the text when the body is empty; before, it threw (`Cannot access OkContent`) | none |
| A React Query / SWR stream hook of an operation that sends a body takes it as its first argument; for records (JSON Lines) a function that makes them: `useNormalizeReadingsStream(() => records())` (before, the hook dropped the body and did not build) | a hook of a POST/QUERY stream gets its body argument |
| MSW mocks answer the operation's first 2xx (a `202 Accepted` with its JSON body, not a bare 200) and a streamed operation with mock records in its framing | tests that relied on the 200 get the declared status |

## 🧱 A server without the ValidationFilter

A server generated without `Atc.Rest.MinimalApi` (or with `useValidationFilter: Disabled`) now rejects two requests it
would otherwise let through or answer without saying why:

| Request | Without these checks | Now |
|---|---|---|
| A required query, header or cookie parameter is not sent | the framework's 400, naming no parameter | 400 `ValidationProblemDetails`, `errors.{name}`: `The {name} field is required.` |
| A JSON body leaves a required property out | reached the handler, the property `null` | 400 (the models carry `[JsonRequired]`); the property is not named |

A server with the ValidationFilter answers a missing body property in the filter, naming the member. A missing
required query, header or cookie parameter is answered by the generated wire binding step on every server, before
the framework binds: the same 400 in Development (where `RouteHandlerOptions.ThrowOnBadRequest` would otherwise
throw before the filter runs) and for a value type such as `int limit` (which the filter would see as `0`).

On every server, a required **cookie** that is not sent is now named by the cookie (`errors.sid`: `The sid field is
required.`). The ValidationFilter named the header the cookie is bound from (`x-cookie-sid`), which no caller sent.

## 🧱 C# models (server and client)

**Length limits are `[ApiMinLength]` / `[ApiMaxLength]`.** A `minLength`/`maxLength` or `minItems`/`maxItems` is written with attributes the project generates in `{Project}.Generated`, derived from `MinLength`/`MaxLength` (v2 wrote those directly): validation, its messages and the OpenAPI document are unchanged, and the generated code no longer warns in a trimmed or Native AOT build. *Action:* nothing, unless code compares an attribute's exact type - `attribute is MinLengthAttribute` and `GetCustomAttribute<MinLengthAttribute>()` still find it, `GetType() == typeof(MinLengthAttribute)` does not.

**Generated files need no `ImplicitUsings`.** Every generated C# file imports the namespaces of the SDK's implicit usings it uses (`System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading`, `System.Threading.Tasks`), so a project with `<ImplicitUsings>disable</ImplicitUsings>` compiles them (they used to rely on the project's implicit usings). Nothing to do; with implicit usings on, the file's own usings change nothing.

**`format: date` is a `DateOnly`.** A property or parameter declared `type: string, format: date` is a calendar date: `DateOnly` in the models and parameters (v2: `DateTimeOffset`) and `1990-02-28` on the wire - in JSON, XML, a path, a query string and a header (v2 wrote `1990-02-28T00:00:00+00:00`, and a client that built the value from local midnight sent the day before in UTC). `format: date-time` is unchanged: a `DateTimeOffset`, an RFC 3339 timestamp. The server answers 400 for anything that is not `yyyy-MM-dd`. Replace `new DateTimeOffset(...)` / `.DateTime` on such properties with `DateOnly` (`DateOnly.FromDateTime(...)`, `.ToDateTime(TimeOnly.MinValue)`).

**A string with an integer format stays a string on the wire.** `type: string, format: int64` (or `int32`, `int`, `long`) is a `long` / `int` in the models, read from and written as the JSON string (`[JsonNumberHandling(AllowReadingFromString | WriteAsString)]`; for an array of them or a map of them, the items or values). v2 generated the same type without it: the value was written as a number, and a string from the server could not be read. A `minLength` / `maxLength` / `pattern` on such a property is not validated (it is the string's; on the integer it threw).

**Nullable and alias component schemas.** A component declared with the OpenAPI 3.1 type array - `type: [object, 'null']`, `[string, 'null']` with `enum`, `[array, 'null']` - is generated like its non-null form, and a property that references it is nullable (v2 generated nothing for it, and the models that referenced it did not compile). A `null` entry in an `enum` list is not a member. A property that references a component which only names an array or a primitive (`TagList: array of string`, `ExternalId: string/uuid`) takes that type itself - `List<string>`, `Guid` (v2 referenced a type that was never generated).

**Property descriptions are documentation; deprecated models are `[Obsolete]`.** A property's `description` is now the record's `<param>` doc for it (IntelliSense shows it; once one property of a record has a description, the others get a plain line, and the docs follow the parameter order). A property marked `deprecated: true` - and a schema marked `deprecated: true` that is generated with `includeDeprecated` - is `[Obsolete("Deprecated in the OpenAPI specification.")]`. A deprecated property is declared in the record's body (`public string? Nickname { get; init; } = Nickname;`): the compiler does not warn on `[property: Obsolete]` of a positional parameter in the same compilation. The generated code uses these members itself, so the generated files of a specification that marks anything deprecated carry `#pragma warning disable CS0618` - your own files do not. *Action:* code that still uses a deprecated property gets warning CS0618; with `TreatWarningsAsErrors` that fails the build until you move off the property or suppress CS0618 where you use it.

**Component schemas no operation uses are generated.** v2 left out a schema under `components` that no operation or webhook referred to (the old CLI generated it), so types kept for events or messages went missing. v3 generates them in the shared `{root}.Generated.Models` namespace, with the schemas they refer to - a model that one area and such a schema both use moves from the area's namespace to the shared one. *Action:* nothing, unless you declared a type of the same name yourself; a hand-written file that names a model which moved needs `using {root}.Generated.Models;`.

**Names that are no identifier.** A schema named `Note-Size`, `3DModel` or `Company.Api.Thing` becomes `Note_Size`, `_3DModel`, `Company_Api_Thing` (every character an identifier cannot hold is an underscore, a leading digit gets one in front). A property named `$id` or `2fa` becomes `Id` / `_2fa` and keeps its name on the wire through `[JsonPropertyName]`. **No property is dropped any more:** two properties that give the same C# name (`user_name` and `userName`) are both generated, the second with a numeric suffix (`UserName`, `UserName2`), each with its own wire name - v2 silently left the second one out. An integer enum with a value outside the range of an `int` is an `enum : long` (v2 truncated the value). An integer `minimum` / `maximum` written as a decimal (`1.0`, `1e3`) is accepted (v2 failed the whole generation with *input string was not in a correct format*).

**Enums, defaults and bounds a specification may legally carry.** An enum with no `type` (`Status: {enum: [active, archived]}`, common in hand-written specifications) is a string enum by its values (v2 referenced a type it never generated: CS0246); an enum of `type: number` or `boolean` is the primitive itself (`double`, `bool`) - no C# enum holds a double. An integer enum keeps a value listed twice once (v2: CS0102), takes its member names from `x-enum-varnames` when the list has them, and a member that is no integer (`enum: [1, 2.5]`) is reported (v2 generated a wrong number). A string enum's empty member (`''`) is the member `Empty` (v2 dropped it, and the value failed to deserialize); a `null` member is nullability, not a member. **Defaults:** an enum's `default` is the member - `Color Color = Color.Red`, `ThingPriority Priority = ThingPriority.Value2` - and the property is non-nullable (v2 dropped the default and made the property required); a default no C# constant can hold - a date, an array, an object - leaves the property optional and nullable, as if it had none. In a **client with extensible enums** a string enum is a struct whose members are no compile-time constants, so such a property keeps the shape it had: nullable, without a default (the server applies its own); an integer enum gets the member on every side. **Bounds:** `exclusiveMinimum` / `exclusiveMaximum` - the 3.0 boolean next to `minimum` / `maximum` and the 3.1 number - become `[Range(0, 100, MinimumIsExclusive = true, MaximumIsExclusive = true)]` (v2 ignored them, and a 3.0 `exclusiveMinimum: true` lost the `minimum` with it); an integer whose `minimum` or `maximum` does not fit an `int` (`maximum: 4294967295`) is a `long` (v2: `int`, with a `[Range]` the compiler refused). What the generated attribute could not carry - `minLength` past `maxLength`, `minimum` past `maximum`, `minItems` past `maxItems`, a bound that is no finite number (`minimum: abc`, `maximum: 1e400`), a `pattern` that is no regular expression, an enum with no member but `null` - is `ATC_API_SCH025` under every strategy (v2 failed the whole generation with *input string was not in a correct format*, or generated a `[Range]` / `[RegularExpression]` that threw at run time).

**A dictionary of arrays or of dictionaries is typed.** `additionalProperties: { type: array, items: { type: string } }` is a `Dictionary<string, List<string>>` (v2: `Dictionary<string, object>`), an array of a model `Dictionary<string, List<Pet>>`, and a map of maps `Dictionary<string, Dictionary<string, int>>`, in the models of the server and both C# clients - as the TypeScript clients already typed them. Code that read the values as `object` reads the list instead.

**A model named like its path segment compiles.** With `/pet` and a schema `Pet` (the Swagger petstore), the namespace `…Generated.Pet` shadowed the type and nothing compiled (`'Pet' is a namespace but is used like a type`). Such a model is now written fully qualified where it is used (`PetStore.Generated.Pet.Models.Pet`). **Tuples** (`prefixItems`) are generated for a real OpenAPI 3.1 / 3.2 document and are a JSON array on the wire - v2 generated no type for them, so every reference failed to compile. A `float` or `decimal` default gets its literal suffix (`1.5f`, `9.95m`). A segment whose only models are inline (anonymous) schemas imports them in the TypedClient too. A schema named `File`, `Path` or `Directory` is written fully qualified where it is used, like `Task` or `Stream` (the generated files have `using System.IO;`, so `File` was an ambiguous reference).

**Generated code compiles without warnings.** Every generated file carries `#pragma warning disable CS1591`, so a project that builds with `GenerateDocumentationFile` and warnings as errors is no longer stopped by a generated member without an XML comment (v2: one `CS1591` per public member, in code you cannot edit). The handler scaffolds are your files and get no pragma - instead a new scaffold has XML comments on its constructor and on `ExecuteAsync`; scaffolds that already exist are not touched. A model that extends another (`allOf`) no longer repeats `[property: Required]` on the parameters it only forwards to its base (compiler warning `CS0657`: the attribute was ignored - the base property carries it). A path segment whose only schema of its own is an array alias (`Accounts: array of Account`) no longer gets a `using …Accounts.Models;` for a namespace that does not exist, and a page whose items come through such an alias (`results: $ref Accounts`) is `PaginatedResult<Account>` on the server too.

**Models that extend another (`allOf`).** A client model now derives from its base exactly as the server's does (`record Cat(...) : Animal(Name, Age)`; v2: the client flattened it, so a `Cat` was not an `Animal`). The one exception is a base named `ProblemDetails` / `ValidationProblemDetails`, which the client supplies itself: such a model stays flat. A component that extends a generic page derives from the closed page - `AccountPage: allOf [PaginatedResult, { results: Account[] }]` gives `record AccountPage(...) : PaginatedResult<Account>(...)` (v2: `: PaginatedResult` without the type argument, which did not compile on the server, and `List<object>` on the client). An **inline** `allOf` on a request or response body over a base that is not a generic page - `allOf [Envelope, { items: Item[] }]` - is one model of its own, `{OperationId}Response` / `{OperationId}Request`, with the properties of every part (v2: typed `Envelope<Item>`, a type that was never generated).

**A stream of something that is not an array.** `x-return-async-enumerable` on a response whose schema is an object means a sequence of that object: the server handler returns `IAsyncEnumerable<T>` and the TypeScript client an `AsyncGenerator<T>`, as before, and both C# clients now read the same stream (typed client: `IAsyncEnumerable<T>`; EndpointPerOperation: `StreamingEndpointResponse<T>`). In v2 the typed client returned `Task<T>` and read one object from what the server sends as a sequence, and the EndpointPerOperation endpoint did not compile. A `schema` under `text/event-stream`, `application/jsonl` or `application/json-seq` on such an operation is read as that framing's element - the way to declare Server-Sent Events before OpenAPI 3.2's `itemSchema`.

**Proven by the feature matrix** (every generated client against the generated server: streams, pagination, polymorphism, dates, a 304):

- **A discriminated union whose variants declare the discriminator could not start the server.** `oneOf` + `discriminator` where `Circle` has `kind` as a property (the usual shape) got `[JsonPolymorphic]` on the base; System.Text.Json refuses a discriminator that is also a property of a derived type and threw while building the endpoints - every request was a 500. Such a base is now read and written by a generated discriminator converter; an unknown value is a `JsonException` (a `defaultMapping` keeps its fallback). Variants that do not declare the property keep the attributes.
- **A `oneOf` without a discriminator is the variant the body fits.** The generated union converter tried each variant in order with the host's lenient options, so `{"sideLength":2}` became `Circle(Radius=0)` and a body that fit no variant became the first one with defaults. v3 reads each variant strictly - every required member present, no member the variant does not have - and takes the one that fits; a body that fits none, or more than one, is a `JsonException` (a 400 on the server, a parse error in the client). The TypeScript Zod schema of such a union passes unknown keys through on each object member, so a value is not stripped to the first variant that parses.
- **A discriminator of the wrong kind, an unknown value or a body that is no object is a 400, never a 500**, from the generated converter (`{"kind":1}` used to throw `InvalidOperationException` out of `GetString()`). A discriminator may stand anywhere in the object: for a specification with a polymorphic (`oneOf`/`anyOf`) schema, `Add…ApiServices()` sets `AllowOutOfOrderMetadataProperties` on the host's JSON options and the typed client sets it on its own, where System.Text.Json's own polymorphism (`[JsonPolymorphic]`, for variants that do not declare the property) used to read it first or not at all. A host that maps the endpoints itself (`MapEndpoints()` without `Add…ApiServices()`) sets `services.ConfigureHttpJsonOptions(o => o.SerializerOptions.AllowOutOfOrderMetadataProperties = true)` on its own.
- **A three-level `allOf` lost its base.** `Leaf: allOf [Mid, ...]` with `Mid: allOf [Base, ...]` was generated without `: Mid`, so `id` and `name` were missing from every `Leaf` on the wire. The chain is flattened, each level derives from the one above and forwards the inherited parameters in the base's constructor order.
- **The typed client wrote PascalCase.** Its default `JsonSerializerOptions` had no naming policy, so a body went out as `{"Kind":"circle"}` - accepted by a .NET server reading case-insensitively, rejected by the discriminator converter and by any other server. The default is `camelCase` now (`[JsonPropertyName]` still names what is not camelCase).
- **Zod refused a date-time with an offset.** `z.string().datetime()` accepts only `Z`; a .NET server writes `+00:00` for a `DateTimeOffset`. The schemas use `datetime({ offset: true })`.
- **A handler-scaffold project ignored `includePaths` / `excludePaths`** (see the marker page).
- **A URL-encoded form body was not generated.** An `application/x-www-form-urlencoded` request body left the server handler, the C# clients and the TypeScript clients without a body (the EndpointPerOperation client did not even compile: it sent a `Request` the parameters record did not have). The form is generated on every side now: the server binds it field by field (as a multipart form with metadata), the C# clients send a `FormUrlEncodedContent`, the TypeScript clients a `URLSearchParams`. See [[Working with OpenAPI]].
- **A text request body was dropped.** A `text/plain` (or other `text/*`) request body gave the server handler, both C# clients and the TypeScript clients no body - the TypedClient posted nothing, the EndpointPerOperation client did not compile. The server reads it by its charset into the generated `TextRequestBody` now (`string note = parameters.Request;`, its `minLength`/`maxLength`/`pattern` checked), and every client sends the string as UTF-8 with the declared media type.
- **Form fields were written with `ToString()`.** A multipart field holding a number, a date or an enum was formatted with the machine's culture (`1,5`, `04-03-2026`) and an enum by its member name. Every form field is its wire text now, like a query parameter.
- **A missing required form field was silently an empty string, a bad value a bare 400.** The endpoint's `WithWireFormBinding` step answers both with a ValidationProblem naming the field; a form field's enum is read by its wire value; a list field (`tags=a&tags=b`) is bound (minimal APIs read a `List<T>` from indexed keys only).
- **A body declared as a form and as JSON is bound as JSON.** A multipart form beside a JSON body was flattened on the server while the clients sent JSON; JSON wins on every side now, and `ATC_API_OPR031` says so.

**Diagnostics.** `ATC_API_DEP004` and `ATC_API_MPT005` are gone (never reported: rate limiting is in the shared framework, part files are discovered rather than referenced). `ATC_API_DEP006` is now reported - as information - when a bearer scheme has no handler package (JwtBearer, Microsoft.Identity.Web) referenced; `ATC_API_DEP008` (`injectLogger` without logging abstractions) is now reachable. Every remaining `DEP`, `GEN`, `MPT`, `CLT` and `VAL` id has a test that produces it.

**Scopes are enforced.** An operation whose `security` names scopes (`oauth2: [orders:read]`) now requires them: next to
the authentication, the endpoint gets `.RequireAuthorization(SecurityPolicies.Oauth2OrdersRead)` - the policy
`AddApiSecurityPolicies()` already registered in v2, but no endpoint referenced. A caller without the scope is a 403.
Scopes are matched one claim per scope **or** as one space-separated claim (`scope`, `scp`); v2 used
`RequireClaim("scope", ...)`, which never matched a JWT that carries `"scope": "a b"`. Alternatives (several entries
in `security`) get one any-of policy (`api_key|oauth2:orders:read`): a key holder gets in without the scopes, a token
needs them. With `x-ratelimit-partition: user`, `Use{Project}ApiMiddleware()` now runs authentication before the rate limiter,
so each user has its own budget (v2 fell back to one bucket per IP).

**Parameters on the wire: what the specification says.** Every generated side now sends and binds a parameter as the specification writes it - proven by the request-binding matrix, in which the generated server echoes what it bound to every generated client:

- **An enum by its value.** `enum: [red, dark-blue]` travels as `dark-blue` in the path, the query string, a header, a cookie and a JSON body. v2 wrote and read the C# member name (`DarkBlue`) everywhere - which worked only between two generated C# sides and broke against the TypeScript client and any other peer. The server binds the wire value through a step that runs before the framework binds the parameters (`.WithWireBinding({Record}Wire.Parameters)` on every endpoint with parameters, generated), and every string enum gets `ToWireValue()` next to it.
- **Cookies are bound.** A cookie parameter reaches the handler (v2 bound it from the query string, so it was always `null`). Both C# clients send it (the typed client sent cookies on GET only, the EndpointPerOperation client not at all); a value is percent-encoded unless the parameter declares `style: cookie`.
- **Headers of every type on every verb.** The typed client sent header parameters on GET only, and compiled only string ones. Now every verb, every type, as culture-independent text.
- **Arrays, in the style the specification declares - both ways.** A repeated query key is one item each - `?tags=a,b` with `explode: true` (the default) is the one item `a,b` (v2 split it, and even a single key). `explode: false` is one value with commas, `pipeDelimited` with `|`, `spaceDelimited` with a space (`%20` or `+`); with `explode: true` the last two are repeated keys as well. An item keeps its spaces (v2 trimmed every item); an empty item is no item, so `?tags=` is an empty list. The typed client, the EndpointPerOperation client and both TypeScript clients send each style as declared (v2: every style as repeated keys, which only the generated server accepted), and `ATC_API_OPR026` no longer warns about these three styles.
- **An array in the path or a header works.** OpenAPI's `simple` style - the items joined by commas, `/things/1,2,3`, `X-Tags: a,b` - is bound by the server (v2: the server did not compile) and sent by every client (v2: the C# clients sent the list's type name, `System.Collections.Generic.List...`). An item that does not parse is a 400 naming the parameter. A path parameter in `label` or `matrix` style, which no side handled, is now `ATC_API_OPR037` (an error) instead of a URL without its `.` / `;id=` prefix. *Action:* none for arrays; declare `style: simple` for a `label` / `matrix` parameter.
- **`in: querystring` (OAS 3.2) is bound.** The server bound the parameter from a query key of its C# name, so it was always `null`; it is now the raw query string as sent (`a=1&b=x%20y`). The EndpointPerOperation client sends it (it left it out). Such a parameter must be the operation's only query parameter, as the specification says - `ATC_API_OPR036` otherwise.
- **A response offered as JSON and XML** says `Vary: Accept` (a cache could answer one `Accept` with the other's body) and reads `Accept` media types case-insensitively (`Application/JSON` was not JSON).
- **JSON Lines, JSON Text Sequence and multipart/mixed streams are one item per line** even when the host sets `WriteIndented` (an indented item broke a JSON Lines stream).
- **`Created(response, location)` and `Accepted(response, location)`.** A 201 or 202 with a body takes an optional `location`, written as the `Location` header (v2 had no way to send one with a body).
- **Secured health checks read the API key from the header only - a breaking change.** v2 also read it from the query string `?api-key=…` by default, so the key ended up in access logs and proxies, and compared it with `string.Equals`. v3 reads `healthChecks.apiKeyHeaderName` (`X-Health-Api-Key`), compares in constant time, and reads a query parameter only when `healthChecks.apiKeyQueryParameterName` names one. The secured endpoints also compile in a project with a `…Generated.Results` namespace (v2: `CS0234` on `Results.Unauthorized()`). *Action:* a probe that sends the key in the URL and cannot send a header: set `"apiKeyQueryParameterName": "api-key"`.
- **`useAntiforgery` (server marker).** Form endpoints keep calling `DisableAntiforgery()` by default; with `"useAntiforgery": true` they validate the token (a host with cookie-authenticated browser clients calls `AddAntiforgery()` and `UseAntiforgery()`), and a form posted without one is a 400 problem - see [[Working with Security]].
- **A `+json` body** (`application/merge-patch+json`, `application/vnd.x+json`) is a JSON body: the server and the typed client read and write it (v2 dropped it; the EndpointPerOperation client did not compile) and every client sends it with the declared media type. A success body declared only under one (`application/hal+json`) is answered with that `Content-Type` and listed under it in the OpenAPI document (before: `application/json`).
- **A value the server cannot bind** answers a validation problem that names the parameter (`errors: { "i": ["'abc' is not a valid Int32."] }`); v2 answered a bare 400.
- **A file in a multipart body** keeps its content type in the EndpointPerOperation client.

**Enum members and text from the specification.** An enum value that is not a valid C# identifier (`it's`, `1.0`, `a/b`, a keyword) gets a valid member name (`Its`, `Value1_0`, `AB`) and keeps its value on the wire through `[EnumMember]` and `[JsonStringEnumMemberName]` (System.Text.Json reads only the latter: a v2 enum was written and read by member name in JSON); two values that give the same name get a numeric suffix. Summaries, defaults and enum values are written as escaped C# literals and descriptions as escaped XML documentation, so a backslash, a quote or a line break in the specification no longer breaks the build.

**An optional property is nullable.** A property that is not in the schema's `required` list and has no `default` is
generated nullable - value types (`int?`, `bool?`, `DateTimeOffset?`, `Guid?`, an enum `?`) and reference types
(`string?`, a model `?`, `List<T>?`) alike (v2: `int`, `string`, …, nullable only with `nullable: true`). A property the
JSON leaves out **is** `null` at run time, and v2's types hid that: a value type read as `0` / `false` (an update
request without `isActive` read as `false`, a `[Range(1, 10)]` passed a missing value as `0`), and a reference type
was `null` behind a "never null" type - no compiler warning, then a `NullReferenceException`; with
`JsonSerializerOptions.RespectNullableAnnotations` a legitimate `"tag": null` even threw. `required` means *present*,
`nullable` means *may be null*; an optional property may be absent, so its C# type must allow `null`. Properties with a
`default` keep their type - the default is what an absent property means.

An optional property also gets a `= null` default, and the required properties come first - so code creates a model
from the values it has (`new Pet(Name: "Rex")`), and System.Text.Json's `RespectRequiredConstructorParameters` accepts
JSON without the optional properties, as the schema does.

```csharp
// required: [name]; tag, owner, toys, age optional
public sealed record Pet(
    [property: Required] string Name,
    string? Tag = null,                           // v2: string Tag
    Owner? Owner = null,                          // v2: Owner Owner
    List<string>? Toys = null,                    // v2: List<string> Toys
    [property: Range(0, 150)] int? Age = null);   // v2: int Age
```

| v2 code | Fix |
|---------|-----|
| reads an optional property as non-null (`user.IsActive ? … : …`, `pet.Tag.Length`, `pet.Owner.Name`, `foreach (var t in pet.Toys)`) - the compiler reports CS0266 / CS8602 / CS8604 | handle `null`: `user.IsActive == true`, `pet.Tag?.Length`, `pet.Owner?.Name`, `pet.Toys ?? []` |
| passes it on to a non-nullable parameter (`isActive: request.IsActive`) | decide what a missing value means - often "leave unchanged" on an update: `request.IsActive ?? existing.IsActive` |
| creates a model positionally (`new Pet("x", "Rex", …)`) where the spec lists an optional property before a required one - the parameter order changed | named arguments: `new Pet(Tag: "x", Name: "Rex")` |
| creates an operation's parameters record (`{Operation}Parameters`, client and server) positionally - an optional parameter is now `= null` and comes after the required ones, as an optional model property does | name the optional parameters you send: `new ListEventsParameters(feedId, LastEventId: id)` |
| implements an interface with it (`long Id` for an optional `id`) | an explicit implementation, or make the property required in the spec |
| a property the API always sends, now with `?` noise everywhere | list it in the schema's `required` - that is what the specification should say (for a schema that is **only a response**; see below). Only for a value that is always there and never `null`: a host that leaves nulls out (`DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull`) sends a required but nullable property as no property at all, and a client then reads a missing required property |
| creates a model positionally, and the spec is about to get `required` | switch to named arguments **first**: a property listed in `required` moves to the front of the constructor, and two neighbours of the same type would swap without a compiler error |

**A schema that travels both ways.** `required` means *present*, in both directions. A schema that is a `GET`
response **and** a `PUT`/`PATCH` body - a settings object, say - cannot be required one way and optional the other:
make its properties `required` and a client built before a property existed sends a body without it and gets a 400.
Split it: the full schema for the response (everything `required`), and a request schema of its own
(`UpdateSettingsRequest`) with optional properties, where a missing one means "leave unchanged". Do not put a
`default` on an update request to keep a property non-nullable - an absent property would then overwrite the stored
value with the default. `readOnly` / `writeOnly` do not solve this: they say which direction a property travels in,
not whether it must be there.

**A required `readOnly` property of a response-only schema is required.** A required `readOnly` property of a
schema only responses use, and a required `writeOnly` one of a schema only requests use, is generated required:
`[property: Required] long Id` (non-nullable, no default, among the required parameters at the front of the
constructor). In a schema used both ways (or by no operation) such a property is generated optional
(`long? Id = null`) - with `includePaths` / `excludePaths` in the marker, "used" means used by the paths that are
generated - and [`ATC_API_SCH029`](Analyzer-Rules) (Warning) names each one. *Action:* code that compared such a
property with `null`, used `.Value` / `??` on it, or built the model positionally or without it must change; the
compiler finds each place. To keep the old shape, nothing in the specification needs to change for a schema used
both ways; to get the new one there, split the request and response schemas.

Splitting has a cost for an API that publishes a client: the request type gets a new name (`UpdateSettingsRequest`
instead of `Settings`), and every consumer that builds the body must change. Where that is too much, keep one schema
with optional properties and check in the handler what a request must carry (`if (request.Theme is null) return
BadRequest("theme is required.");`). And know what `required` does on a schema that is only a request: the server
answers a body without the property with a 400, and the property moves to the front of the generated constructor,
so code that builds the model positionally must change too.

Before you split, move the schema's **inline enums and objects** to `components/schemas`. An inline enum belongs to
the schema it is written in, so a copy in the request schema becomes a second C# type with the same values
(`SettingsTheme` and `UpdateSettingsRequestTheme`), and every mapping between the two models has to convert between
them. As a component referenced from both, it is one type. Name the component as the type the generator already
gives it (`{Schema}{Property}`, here `SettingsTheme`), and no C# name changes.

**After the move, a client leaves out what it does not edit.** With `null` meaning "leave unchanged", `""`, `0` and
`false` are values the server stores. A client that filled the fields it does not show with them, because v2 needed a
value, now overwrites what is stored (a password field left `""` clears the password). Send `null` - leave it out -
for every property the client does not edit.

To keep a property non-nullable, list it in `required` or give it a `default`. [`ATC_API_SCH022`](Analyzer-Rules) lists the object schemas without a `required` list: it is a **warning under every validation strategy**. Its message also says what listing a property in `required` does to code: the property moves ahead of the optional parameters in the record's constructor, so construct models with named arguments. A schema whose properties are all optional on purpose (a patch request, a filter) says so with an explicit `required: []` in an OpenAPI 3.1 or 3.2 document (OpenAPI 3.0 asks for at least one name in `required`, so there use `x-atc-suppress: [ATC_API_SCH022]`):

```yaml
# OpenAPI 3.1 / 3.2: every property optional on purpose - no ATC_API_SCH022
ThingFilter:
  type: object
  required: []
  properties:
    name: { type: string }
    color: { type: string }
```

```csharp
public record ThingFilter(
    string? Name = null,
    string? Color = null);
```

For a specification you do not own, add `required` with an [overlay](Working-with-Overlays), or switch the rule off in that project's marker: `"suppressRules": ["ATC_API_SCH022"]`. To build while you write the `required` lists, lower it: `"ruleSeverities": { "ATC_API_SCH022": "suggestion" }` (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)). An `.editorconfig` section for `*.yaml` does nothing here: the compiler gives severities to C# files only.

What `required` does to a generated record - without a `required` list every property is optional, generated nullable
with a default (`Tag: { id, name }`):

```csharp
public sealed record Tag(
    long? Id = null,
    string? Name = null);
```

With `required: [id, name]` (`Pet: { id, name, tag }`), the required properties are non-nullable, without a default,
and come first; the optional ones follow:

```csharp
public sealed record Pet(
    [property: Required, JsonRequired, global::System.ComponentModel.DataAnnotations.Display(Name = "id")] long Id,
    [property: Required, JsonRequired, global::System.ComponentModel.DataAnnotations.Display(Name = "name")] string Name,
    string? Tag = null);
```

Code that builds the record with named arguments (`new Pet(Id: 1, Name: "Rex")`) keeps compiling whatever the order.
Positional code depends on the order: when a property declared after an optional one is listed in `required`, it moves
ahead of that optional one, and a positional call breaks - or silently swaps two neighbours of the same type.

New, opt-in: `"strictRequiredProperties": true` in the client marker makes a response that leaves out a required property fail with a `JsonException` instead of a `null` inside a non-nullable property.

---

## 🔌 C# client

- **No 409 the specification does not declare.** v2 gave the result of every POST and PUT an `IsConflict` /
  `ConflictContent` (and the server's endpoint metadata a 409) though nothing answers a 409 by default. They exist
  only where the specification declares the 409 now: code that uses them elsewhere no longer compiles. Declare the 409
  on the operations that answer one, or read it through `Problem` (`result.StatusCode == HttpStatusCode.Conflict`).
- **Parameter values are culture-independent.** A date (`yyyy-MM-dd`), a date-time (RFC 3339, for example
  `2026-10-01T12:30:00+02:00`) and a decimal number in a path, a query string or a header are written the same on
  every machine. v2 used the current culture for several of them: under a Danish culture the EndpointPerOperation
  client sent a path date as `28.02.1990 12.30.00 +02:00` and `1.5` as `1,5`, and the TypedClient did not compile for
  a date or date-time header parameter. The date-time text has no fraction when it is zero (v2 EndpointPerOperation
  query values always had seven digits). An integer is culture-independent too: a negative number under a culture
  whose minus sign is U+2212 (sv-SE, nb-NO) was sent as `%E2%88%925` by both C# clients.
- **An `allowReserved` query value keeps only the reserved characters as they are** (`:/?[]@!$&'()*+,;=`) and encodes
  everything else; a `#` is always encoded. The TypedClient wrote the value raw, so `C#` cut the URL at the fragment and
  a space made it invalid.
- **TypedClient, a success without a body.** In the Throw style, an operation that declares a bodyless success beside
  its model (a 204 next to the 200 - Standard mode; Strict reports several 2xx as `ATC_API_OPR018`) returns `T?`, and
  an empty answer is `null`. An operation that declares only the model throws a `JsonException` for an empty answer
  ("The 200 answer has no body, but the operation declares a Thing for it."), as v2 threw - never a `null` through
  the non-nullable return type. The Result style never throws for a success whose body is no JSON - it reports
  `IsSuccess: false` (for a proxy's HTML page with the reason in `Content`, see the next point).
- **A success that is not the operation's answer is a failure** (both C# clients, every style). `HttpClient` follows
  a redirect below every handler, drops the `Authorization` header and sends a POST on as a GET after a 301 or 302
  (every method but GET and HEAD after a 303). An answer to a request sent on as a GET for another method, and a page
  (`text/html`, `application/xhtml+xml`) with a status the operation does not answer with one (a HEAD's answer too,
  which has the page's headers whatever length it says, unless the HEAD or the GET of its path answers with that
  page), are failures with their status and a reason: `Problem.Detail` of an EndpointPerOperation result (built in a
  test with `{Operation}EndpointResult.Unanswered(status, reason)`), `Content` of a Result-style envelope, `Content` of
  the Throw style's `ApiException`. An EndpointPerOperation result's success flag (`IsOk`, `IsCreated`, ...) is set only
  for a success - it read the status alone, so a sign-in page's `200` was `IsOk` with no `OkContent` to read. Before, a sign-in page after a redirect threw `RestClientDeserializationException`
  or `JsonException` (a stream, when read), became the downloaded file, and a POST answered by the API's GET was its
  success. Any other body is read as before (JSON sent as `text/plain` too). `ReadResumingAsync` ends at such an
  answer instead of reconnecting to it. *Action:* configure clients with the API's final `https://` address. See
  [Redirects](Working-with-CSharp-Client#️-redirects-an-answer-that-is-not-the-operations).
- **TypedClient bounds.** An error's exception message carries at most 4 KB of its body (v2 read a 10 MB proxy page
  into it). `DownloadedFile.FileName` is the last segment of the name the server sent - `../../evil.txt`,
  `..\..\evil.txt` and `/etc/passwd` give `evil.txt` / `passwd`, `..` gives `null` - so it is safe to write into a
  folder. The stream readers stop at `StreamReaders.MaxRecordLength` (16 MB; settable) with an `InvalidDataException`: per
  JSON Text Sequence record, multipart part and Server-Sent Event, and per line of a JSON Lines or multipart stream -
  so a JSON Lines line or an event over 16 MB, which v2 read, needs the limit raised. The TypeScript clients have the same limit as
  `streamLimits.maxRecordLength` (exported next to `ApiClient`; a `RangeError`), for every framing.
- **A streamed operation of the EndpointPerOperation client returns its own result class.** `I{Operation}Endpoint.ExecuteAsync` returned `Task<StreamingEndpointResponse<T>>`; it returns `Task<{Operation}EndpointResult>`, a class derived from `StreamingEndpointResponse<T>` with `Is{Status}`, the typed `{Status}Content` of each declared error (a `ProblemDetails`, the declared model, the `default` model - where v2 had only the text in `ErrorContent`) and a property per declared response header. Code that awaits the call and keeps the result in a `StreamingEndpointResponse<T>` variable, or in `var`, compiles unchanged. Two things do not: a hand-written implementation of `I{Operation}Endpoint` (a test double) returns the new type - build it with `{Operation}EndpointResult.Ok(items)` or `.NotFound(model)` (see [test doubles](#test-doubles-of-an-endpointperoperation-client) below) - and a method group or lambda converted to `Func<…, Task<StreamingEndpointResponse<T>>>` needs `async … => await …` (a `Task<T>` is not a `Task` of its base type). For a generic helper that alone does not compile: with `Stream<T>(Func<CancellationToken, Task<StreamingEndpointResponse<T>>> call)`, `Stream(async ct => await endpoint.ExecuteAsync(parameters, cancellationToken: ct))` is `CS0411` - `Task<T>` is invariant, so `T` is not inferred from the lambda. Pass the type argument (`Stream<Account>(async ct => await …)`), or let the helper take the result itself: every streamed result implements Atc.Rest.Client's `IStreamingEndpointResponse<T>` (`IDisposable`), from which `T` is inferred - `using var result = await endpoint.ExecuteAsync(…); await foreach (var item in Stream(result))`.
- **The EndpointPerOperation client reads streams with Atc.Rest.Client.** The generated `…Generated.Streaming.StreamReaders` class is gone from that client (the TypedClient keeps its own), and the endpoints no longer take an `IContractSerializer`. Set the record limit with `AtcRestClientOptions.MaxStreamRecordLength` where `StreamReaders.MaxRecordLength` was set. The library's readers differ in three places: an event stream yields only unnamed events (and `message`) as items - a named event with JSON data, which v2 could read as an item with default values, is read past; a streamed JSON array with an empty body is no items (it threw a `JsonException`); an error body is read up to 1 MiB (`MaxErrorContentLength`).
- **The test factories of a result build case-insensitive headers**, as a response from the wire has them.
- **The C# stream readers on what stands between records.** The limit of a `multipart/mixed` part is in bytes, as
  for every other framing (it was in characters). Whitespace between two records is no record: a line of spaces in a
  JSON Lines stream and a second line feed between two JSON Text Sequence records ended the enumeration with a
  `JsonException`. A multipart boundary line is the boundary and nothing else (`--b--x` is not the closing boundary
  of `b`). A pretty-printed record or part of many lines is checked for completeness as it arrives instead of being
  read again at every line.
- **Server-Sent Events survive what a stream carries besides items** (C# and TypeScript clients): an event without
  data and a named event (a heartbeat such as `event: ping`, with or without JSON data) are read past - v2 threw on
  `data: ping` and the stream died, and read a heartbeat with JSON data as an item with default values. The item
  event is the unnamed one (and `message`), as for a browser's `EventSource.onmessage`; an API whose items are named
  events names them with `x-sse-item-events: [update]` on the operation. The TypedClient parses the events itself:
  `System.Net.ServerSentEvents` reports the event after a named event without data under that event's name.
- **A streamed `ExecuteAsync` takes `StreamReadOptions`.** The EndpointPerOperation endpoint of a streamed operation has one more optional parameter, last: `streamReadOptions`. It carries a limit on one record for this call (`MaxRecordLength`), what is told per event of an event stream (`OnEvent`: the last event id, the event's name, the `retry:` time the server asks for - a back-off for a client that reconnects), and item event names of the caller's own in place of the specification's `x-sse-item-events`. A hand-written implementation of a streamed `I{Operation}Endpoint` needs the parameter.
- **A hub's payload models are in `{Project}.Generated.Models`.** A schema a hub (`x-signalr-hubs`) carries, and what it
  references, is shared - also when the operations of one area use it, so adding an operation never moves it. A v2-era
  build that had it in that area's `{Project}.Generated.{Area}.Models` needs `using {Project}.Generated.Models;`.
- **SignalR hubs are generated in C# too (new).** A specification that declares `x-signalr-hubs` gives the server the
  hub's contract (`I{Hub}HubClient` for a strongly typed hub, `I{Hub}Hub` for the hub class, `{Hub}HubContract` with
  the path and the names on the wire) and a client project that references `Microsoft.AspNetCore.SignalR.Client` a
  typed `{Hub}HubClient` (`On{Event}`, `{Method}Async`); without that package the client reports `ATC_API_DEP012`
  (information). Hubs gain `methods` (client to server) beside `events`, and a payload can be an array or a primitive -
  see [[Working with SignalR Hubs]]. Nothing changes for a specification without the extension.
- **Component schemas no operation uses are generated in every client too** - the EndpointPerOperation client, the TypedClient and the TypeScript clients, as on the server (`{root}.Generated.Models`) - with every schema they refer to. A payload that travels beside the HTTP operations (a SignalR hub event, a queue message) is one generated type on every side.
- **An event stream can be resumed.** The server result of a Server-Sent Events operation has a second `Ok` that takes `IAsyncEnumerable<SseItem<T>>`, so a handler sets an event's id, name and retry time. The EndpointPerOperation result has `LastEventId` (Atc.Rest.Client 2.5.0), as has the `StreamingEndpointResponse<T>` of the TypedClient's Result style (it reads the stream with the library's `ServerSentEventReader`, 2.6.0), and a TypeScript client method of an event stream takes `onEvent` as its last argument. Additive: `Ok(items)` and the calls that exist are unchanged. A hand-written implementation of `I{Operation}EndpointResult` for an event stream needs the `LastEventId`, `EventName`, `Retry` and `Headers` members (`IServerSentEventResult`); an operation that declares `Last-Event-ID` also gets `ReadResumingAsync`, which reads across reconnects.
- **A streamed JSON array without a body is no items** (TypedClient; the EndpointPerOperation client by
  Atc.Rest.Client): a 204, or a 200 with nothing in it, threw a `JsonException` from the enumeration. The TypedClient
  reads every streamed operation through its `StreamReaders` now, so that file is generated for a specification
  whose only streams are JSON arrays as well.
- **A multipart part without headers is read** (TypeScript clients): a part that goes straight from its boundary to
  the blank line and the JSON was dropped.
- **`ATC_API_OPR008` knows a stream.** A streamed response is a sequence of its schema: `listPriceEvents` answering
  `text/event-stream` with one `PriceTick` at a time was reported as "pluralized but response is a single item".
  The singular name of such an operation is `ATC_API_OPR009` now. A `multipart/mixed` stream without a `boundary` is an error; v2 fell back to the generated
  server's boundary, so a foreign server's stream ended empty, silently. See
  [What the clients read from an event stream](Working-with-OpenAPI#-return-200---iasyncenumerable-streaming).
- **The C# clients dispose the responses they read.** The `TypedClient` methods that buffer an answer left the
  `HttpResponseMessage` undisposed (also when the error was thrown), and a streaming method whose body could not be
  opened leaked it; both clients now dispose every response the caller does not own. A `TypedClient` for a
  specification with an `x-return-stream` download did not compile in v2: its file type was left out. It now returns
  a `StreamedFile` with the response stream open.
- **C# resilience: the policy timeout covers the response body.** With `AddApiResilience`, a body that stalls after
  the headers now ends in `TimeoutRejectedException` after the operation's `x-retry-timeout-seconds`. v2 ended it in a
  `TaskCanceledException` when `HttpClient.Timeout` elapsed (100 s by default). A body the connection breaks off
  mid-way is now retried for idempotent requests, where v2 threw one `HttpRequestException` without retrying. In a
  specification with retry configuration, every generated non-streaming request is built as an `HttpRequestMessage`
  carrying `ApiResilienceRequest.BufferResponse`. See
  [Network Failures, Timeouts and Cancellation](Working-with-CSharp-Client#-network-failures-timeouts-and-cancellation).
- **The C# clients never come back to the caller's `SynchronizationContext`.** Every `await` in the generated code
  uses `ConfigureAwait(false)`; v2 captured the context, so a WPF or WinForms caller that blocked on a call on its UI
  thread deadlocked.
- **A `TypedClient` registered with its `Add{Client}` extension takes its serializer options from DI** - the generated
  `ApiClientJsonOptions`, starting from the client's defaults. Adjust them with the extension's new optional
  `configureJsonSerializerOptions` callback or `services.Configure<ApiClientJsonOptions>(...)`. v2 always used the
  fixed defaults. A registration of your own (`new XClient(httpClient)` in a factory, `AddHttpClient<XClient>()`)
  does not see these options - switch it to the generated `Add{Client}` and resolve `I{Client}`. See
  [The Generated Registration and Its Serializer Options](Working-with-CSharp-Client#-the-generated-registration-and-its-serializer-options).
- **`EndpointPerOperation`** parses what a v3 server writes. Declared `ProblemDetails` / `ValidationProblemDetails`
  map to the built-in types, a declared model / string / text to that type under any `+json` or text media type.
  `errorResponseFormat` now only applies to statuses with **nothing** declared.
- The `ProblemDetails` / `ValidationProblemDetails` accessors no longer throw for a plain-text or JSON-string body:
  it becomes the `Detail`.
- **`default` responses are read:** the result gets `IsDefaultError` / `DefaultErrorContent` for every status the
  operation does not list. A 400/404/500/504 that carries the `default` body (for example the handler's
  `Error(body)`, a 500) is now `IsDefaultError` - in v2 it was read as an empty ProblemDetails. Code that read
  such an error through `InternalServerErrorContent` should use `DefaultErrorContent`; with a plain JSON
  `default`, the framework's own ProblemDetails (sent as `application/problem+json`) still arrive in
  `InternalServerErrorContent`. With a `default` that is a problem model of its own (e.g. `ApiProblem` under
  `application/problem+json`) every error status is `IsDefaultError`, and the per-status ProblemDetails accessors
  read the body again rather than throw. A `default: ProblemDetails` leaves the validation 400 a
  `ValidationProblemDetails`, as in v2. See
  [[Working with Error Responses]].
- **`TypedClient`, `Throw` style:** GET operations no longer use `GetFromJsonAsync`, so the thrown
  `HttpRequestException` now contains the **error body**, like every other method. Code that parsed the old
  message text must be checked.
- **`TypedClient`, `Throw` style: the error body is decoded by the charset its `Content-Type` names** (it was read as UTF-8
  whatever the header said), as the `Result` style and the EndpointPerOperation client already did.
- **`TypedClient`, `Throw` style: the exception is the generated `ApiException`** (`{Project}.Generated`), which
  derives from `HttpRequestException` - nothing to change in a `catch (HttpRequestException)`, and the message is
  the same. New: `Content` (the body as text), `Headers` and `RetryAfter`, so a 429's `Retry-After` and a
  correlation header are readable without switching to the `Result` style. Code that compares the exception's
  exact type (`ex.GetType() == typeof(HttpRequestException)`) must be checked.
- Talking to a **v2** server with the default `ProblemDetails` format: its 404/409/422 JSON strings end up in
  `Detail` - nothing throws.
- **String error accessors** (a declared string / text, `PlainText`, `PlainTextOnly`) now give an
  `application/problem+json` body's **message** (`detail`, else `title`) instead of the ProblemDetails' JSON text.
  Code that parsed that JSON from the string should read `result.Content`.
- **Non-text error bodies** (`application/xml`, `application/octet-stream`) are now in `result.Content` and the
  typed accessors - in v2 `Content` was empty for them. An `application/problem+xml` error is read into the
  ProblemDetails accessors, and a declared XML error model into its model ([files and XML](#-files-and-xml)).
- **A declared `ProblemDetails` 400** is read as the `ValidationProblemDetails` subtype (the generated
  `ValidationProblemDetails` now derives from `ProblemDetails`), so the ValidationFilter's field errors stay typed:
  `BadRequestContent is ValidationProblemDetails { Errors: var errors }`. A declared model or string 400 keeps its
  type; the field errors are then only in `result.Content`. Because `ValidationProblemDetails` is now a
  `ProblemDetails`, test for it first: `if (x is ProblemDetails) … else if (x is ValidationProblemDetails)` never
  reaches the second branch, and a `switch` with the arms in that order no longer compiles (CS8120).
- **Declared error-model accessors** no longer throw for a body of another shape (a proxy's page, another API's
  error): they return the model with the shared properties filled, as the custom model already did.
- **`TypedClient`, `Result` style, downloads:** the error body is now in `Content` (it was empty).
- **A 3xx is no error:** a declared 300/304/305/306 is `Is…` (with `…Content` for a body), never a ProblemDetails;
  `IsSuccess` stays 2xx-only.
- **`TypedClient`** returns the body of an operation's only 2xx whatever it is (v2 only read 200/201: a 202-only
  `CreateExportAsync` returned `Task`, now `Task<ExportJob>`).
- **Deprecated operations and parameters are `[Obsolete]`** (generated with `includeDeprecated`): a deprecated
  operation's `TypedClient` method (interface and class) and its `EndpointPerOperation` endpoint interface and class,
  and a deprecated parameter's property on the client's parameters record. *Action:* code that calls them gets
  warning CS0618. The server is not marked: it still implements a deprecated operation and binds a deprecated
  parameter, and an `[Obsolete]` handler interface would warn every implementation.
- **Boolean parameter values are `true`/`false`.** A boolean in a path, a query string or a header was sent as
  `bool.ToString()`'s `True`/`False` by both C# clients (`?isActive=True`). *Action:* a server that matched the
  capitalized text case-sensitively now sees `true`/`false`, which is what ASP.NET Core and the TypeScript clients use.
- **A raw file request body is sent with the operation's media type** when the operation declares exactly one
  concrete type (for example `application/octet-stream`); v2 sent the file's own type, so a text file posted to an
  octet-stream upload was a 415. An operation that declares several types or a range (`image/*`) still sends the
  file's type. *Action:* nothing.

- **A typed client reads and writes JSON through the `JsonTypeInfo` its options resolve.** A JSON body is sent as `JsonContent` built from that metadata (v2 used `PostAsJsonAsync`/`PutAsJsonAsync`; the request is the same), and responses and streams are read the same way. That makes the client trim- and Native AOT-safe: an AOT app adds its `JsonSerializerContext` to the options (see [Trimming and Native AOT](Working-with-CSharp-Client#️-trimming-and-native-aot)). *Action:* nothing in an app with reflection-based serialization on. Options passed to a client's constructor become read-only at its first call, as `System.Text.Json` makes any options it has used, so finish configuring them before that call.

- **EndpointPerOperation, and the TypedClient's Result style, need Atc.Rest.Client 2.8.1.** An older one is `ATC_API_DEP011`, an error naming both versions. 2.4.0 reads the streamed responses (below), 2.5.0 has the default error response without a type and the last event id of an event stream, 2.6.0 the event-stream reader the Result style uses, 2.7.0 sends a streamed request body (`WithStreamedBody`, [JSON Lines](Working-with-JSON-Lines)) and reads an empty text answer as the empty text (an empty `text/plain` body was no content), and 2.8.0 tells the answer from a page or a request sent on as another method after a followed redirect ([Redirects](Working-with-CSharp-Client#️-redirects-an-answer-that-is-not-the-operations)) and takes a download's HTML as its file (`AddSuccessResponse(status, mediaType)`), and 2.8.1 judges the answer to a HEAD by its media type (a HEAD that landed on a sign-in page is no success); the trim- and Native AOT-ready members date from 2.2.0 and 2.3.0. The generated endpoints send an object field of a multipart form as an `application/json` part with `WithFormJsonField` (2.3.0), and send a URL-encoded form with `WithUrlEncodedForm` (a form whose optional fields are all unset is still sent as an empty form) and a JSON body of another JSON media type (`application/merge-patch+json`, `application/vnd.x+json`) with `WithBody(body, mediaType)`. That client also sends every part of a repeated multipart field (2.1.0 kept the last one) and serializes through `JsonTypeInfo`, so an AOT app adds its context with `Add{Namespace}Endpoints(json => json.TypeInfoResolverChain.Insert(0, AppJsonContext.Default))` (see [Trimming and Native AOT](Working-with-CSharp-Client#️-trimming-and-native-aot)). The registration adds the callback as a configure step of Atc.Rest.Client's one serializer (`ConfigureAtcRestClientJsonOptions`), so several client libraries in an app each keep their own context. *Action:* update `Atc.Rest.Client` with the generator. An endpoint that sends a `+json` body no longer takes an `IContractSerializer` in its constructor; that only matters if you construct endpoints yourself instead of resolving them from DI.

- **The clients' JSON options add no `JsonStringEnumConverter` of their own.** Every generated enum is served by the generated `EnumWireConverterFactory` (and a string enum by its own `JsonStringEnumConverter<T>`), so the options work in a trimmed or Native AOT app. *Action:* only if you reuse `ApiClientJsonOptions` for enums of your own: add `JsonStringEnumConverter<TEnum>` for them. The EndpointPerOperation serializer starts from Atc.Rest.Client's default options, which write other enums as strings while reflection-based serialization is on.

### Test doubles of an EndpointPerOperation client

A result has a factory per status the operation declares: `GetAccountByIdEndpointResult.Ok(account)`,
`.NotFound(problem)`, and `{Operation}EndpointResult.Ok(items)` for a streamed operation. A status the operation does
not declare (a 502 from a gateway) is `WithStatus(status, problem)` - the problem is optional (without one, `Problem`
is the status's own). An operation with a `default` response has its factory for any status instead. The client's
`ProblemDetails` and `ValidationProblemDetails` take every member as an optional argument, so name only the ones the
test needs:

```csharp
var down = GetAccountByIdEndpointResult.WithStatus(
    HttpStatusCode.BadGateway,
    new ProblemDetails(Title: "Bad Gateway", Detail: "The upstream did not answer."));

var invalid = GetAccountByIdEndpointResult.BadRequest(new ValidationProblemDetails(
    Title: "One or more validation errors occurred.",
    Status: 400,
    Errors: new() { ["id"] = ["The id field is required."] }));
```

A streamed operation's `WithStatus` and its declared error factories need no `StreamingEndpointResponse<T>` either;
built by hand, that response is `IDisposable`, so the analyzers ask for a `using` (`CA2000`).

---

## 🧩 Extensible enums (C# and TypeScript clients)

A string enum in a generated **client** is now an *extensible enum*: a value the server adds after the client was
built is kept instead of failing the whole response. The full story - why, the generated shape, and every pattern -
is on [[Working with Extensible Enums]]; every enum setting for the server, the C# clients and the TypeScript client,
side by side, is on [[Working with Enums]].

- **C# clients:** `enum DeviceStatus` becomes `readonly record struct DeviceStatus`, with the same name and
  namespace. `DeviceStatus.Online`, `==`, assignment, `ToString()` and `ToWireValue()` work as before; a `switch`
  goes over `status.Value` with the constants in `DeviceStatus.Names`, `Enum.GetValues<DeviceStatus>()` becomes
  `DeviceStatus.KnownValues`, and `[InlineData(DeviceStatus.Online)]` becomes `MemberData` or the wire string. The
  compiler reports each place: CS9135 (a `case`, and `x is DeviceStatus.Online` - use `==`), CS0315, CS0030, and
  CS0182 (an attribute argument must be a constant). A helper constrained to `Enum` (such as Atc's `ToEnumOrDefault`) no longer
  takes the client's type (CS0315): convert from a generated server enum with
  `new DeviceStatus(serverStatus.ToWireValue())` (not `ToString()`, the C# member name), from an enum of your own
  with `new DeviceStatus(mine.ToString())` when its member names are the wire values, and back with Atc's `status.Value.ToEnumByNameOrDefault(Mine.Unknown)`
  (Atc 4.5.0 or later), `ToEnumByWireValueOrDefault` for a value such as `in-maintenance` (Atc 4.6.0 or later), or a
  `switch` over `DeviceStatus.Names`. Not with `Enum.TryParse<Mine>` or `ToEnumOrDefault`: both also take a number
  (`"3"` gives the member with the value 3, which `Enum.IsDefined` lets through) - see
  [Back to an enum of your own](Working-with-Extensible-Enums#back-to-an-enum-of-your-own). In v2 a
  value the client did not know made `System.Text.Json` throw, and the
  caller lost the whole response.
- **A string becomes the enum only when written out:** `(DeviceStatus)"online"` or `new DeviceStatus("online")`
  (`DeviceStatus s = "online";` does not compile, CS0266), so `cond ? null : DeviceStatus.Online` is a
  `DeviceStatus?`. Two things compile and still need a change: `Enum.TryParse<DeviceStatus>` / `Enum.Parse` /
  `Enum.IsDefined` throw at run time ([ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) reports them), and a `switch`
  on an optional property goes over `status?.Value`. Do not swap `Enum.TryParse<DeviceStatus>` for
  `DeviceStatus.TryParse` one for one: the struct's `TryParse` accepts every value, an unlisted one too, so a
  fallback for an unknown value never runs again. Keep it with `KnownOr`:
  `new DeviceStatus(text).KnownOr(DeviceStatus.Offline)` (before 3.5.0:
  `new DeviceStatus(text) is { IsKnown: true } status ? status : DeviceStatus.Offline`).
- **The analyzers run only where the generator package is referenced.** A project that uses a generated client only
  as a NuGet package gets no ATC_API_CLT003 warning: its `Enum.TryParse<DeviceStatus>(…)` compiles and throws at run
  time. Reference `Atc.Rest.Api.SourceGenerator` there too, with `PrivateAssets="all"` and no marker file - it then
  generates nothing and checks the calls on the client's enums. While you migrate, also turn on
  [ATC_API_CLT004](Analyzer-Rules#atc_api_clt004) (off by default), which lists every `x != DeviceStatus.Online`:
  that comparison is now also true for every value the server adds later. See
  [Migrating from v2](Working-with-Extensible-Enums#️-migrating-from-v2).
- **An optional enum property is a `Nullable<T>`** (`DeviceStatus?`), like every optional property. An extension
  method on `this DeviceStatus value` cannot be called on it (a receiver takes no nullable conversion) - and it changes
  back when the producer lists the property in `required`. `status.ToString()` of a missing value is `""`, where v2's
  non-nullable enum gave the first member's name.
- **An unknown value is not "not X".** `if (status != DeviceStatus.Online) MarkAsBroken()` compiles unchanged and
  now treats every value a server adds later as broken. Treat an unknown value as *not decided yet* - skip it, retry
  it, show it as it is - and gate on `IsKnown` first. A test for it must use a value of the type the code actually
  handles: `new DeviceStatus("rebooting")` passed to code that has no branch for `DeviceStatus` at all proves nothing.
- **TypeScript clients:** a union is `'online' | 'offline' | (string & {})` and a Zod enum schema accepts any
  string. A `switch` needs a `default`; a `never` check in it no longer compiles.
- **Servers keep strict C# enums**, and integer enums stay C# enums everywhere (they already hold any number).
- **A string enum's `default` is no parameter default in such a client:** the struct's members are no compile-time
  constants, so a property or parameter with `default: red` stays nullable without a default, as it was (the server
  applies its own default). On the server, and for an integer enum everywhere, the default is the member
  (`Color Color = Color.Red`).
- **Opt out** with `"extensibleEnums": false` in the client marker (or `client.extensibleEnums` in
  `ApiGeneratorOptions.json`, `--no-extensible-enums` on the CLI): the enums are then exactly as before. With it off,
  a value the client does not know - one the server added, or a member name a v2 server writes - fails the **whole
  response**, not just the property.

---

## 🟦 TypeScript client

| Change | Impact |
|---|---|
| New `clientError` arm for any 4xx without its own arm (v2: `serverError`) | code that handled 4xx under `serverError` must add `clientError`; exhaustive `switch` statements with a `never` check stop compiling until it is handled |
| Per-operation result unions gained the arms the server produces (`badRequest`, `unauthorized`, `forbidden`, `notFound`, `conflict`, `tooManyRequests`) and typed declared bodies (`ApiError<T>`) | same as above - exhaustive switches must handle them |
| A status the operation's union does not declare is folded into one it does: an undeclared 4xx is `clientError`, an undeclared 5xx `serverError`, an undeclared success the declared success arm (v2 returned arms outside the union, e.g. `conflict` for an operation that declares only 204 - an exhaustive `switch` missed them at run time). Each generated method passes its union as `arms` to `ApiClient.request` | code that matched `unauthorized` / `conflict` / … on an operation that does not declare them now sees `clientError` (check `error.status`) |
| **400 is always `badRequest`** (v2: only when the body had `errors`, otherwise `serverError`) | a 400 without validation errors has `errors: {}` |
| **A text body is decoded by the charset its `Content-Type` names** (it was read as UTF-8 whatever the header said, so a Latin-1 or UTF-16 body arrived as `�`). The Axios client asks every request for `responseType: 'arraybuffer'` and decodes the bytes itself | none for a UTF-8 API. An Axios **response interceptor** of your own still gets the parsed `data`, but `response.config.responseType` is now `'arraybuffer'`; what the operation reads is `response.config.bodyType` |
| `ApiError.message` = a short (≤ 200 characters) `text/plain` body or JSON string → ProblemDetails `detail` → `title` → `message` → status text → `HTTP {status}` (v2: `title` first, and any string body - a proxy's HTML page landed in toasts); the full body stays in `error.body`, and `errorMessage()` takes the content type as an optional fourth argument | error toasts show the server's message instead of "Not Found" or a page |
| `ApiError<TBody>` with `body`, `type`, `title`, `detail`, `instance`; `ValidationError` passes the body on | additive; the extra constructor argument is optional |
| **A schema named like the client's own exports or a platform global is `{Name}Model`.** `ApiError`, `ApiResult`, `ValidationError`, `ApiClient`, `RequestOptions`, ... collided with the client's own types in `index.ts` (TS2308); `Response`, `Request`, `Headers`, `Error`, `Blob`, `File`, `FormData`, `URL`, `Promise`, `Date`, `Map`, `Record`, `Omit`, ... (the globals and utility types the generated code names - a schema named `Event` is fine) shadowed the global in every file that imported the model (the hooks could not read `response.status`). Such a schema is `ResponseModel`, `ErrorModel`, ... in the TypeScript client (and `ErrorModel2` when `ErrorModel` is a schema too); the wire is unchanged | code that names such a type renames it; the C# generators keep the schema's name |
| **An optional model property is `?: T \| null`.** A .NET server writes `null` for a property without a value (System.Text.Json's default), so `note?: string` was a type the wire did not keep: `note` was `null` at run time while the type promised `string \| undefined`. The models say so now, the Zod schemas agree (`.nullish()`), and a pagination base's `results` is `T[] \| null` when it is optional. A form part keeps `?: T` - it is left out, never sent as null. A host that omits nulls (`JsonIgnoreCondition.WhenWritingNull`, the default of `Atc.Serialization.JsonSerializerOptionsFactory`) never sends one, but the client's type is the same for every server: a server's options can change without the client knowing | code that narrows on `!== undefined` also handles `null` (`!= null` does both). Where a value is passed on to a helper typed `T \| undefined`, widen the helper's parameter to `T \| null \| undefined` once, instead of coercing at every call site |
| **The hooks guard every path parameter, by presence, under the caller's `enabled`.** A query hook ran as soon as its first path parameter was truthy: `useProject(org, project)` with `project` still undefined requested `/orgs/o/projects/undefined`, an id of `0` disabled the query, and a caller's `enabled` replaced the guard instead of narrowing it. The guard is now `org != null && project != null && (options?.enabled ?? true)` (React Query) and a `null` key under the same condition (SWR) | nothing, unless code relied on `enabled: true` to force a request with a missing parameter |
| **A mutation hook's `mutateAsync` resolves after the invalidated queries refetched** (`onSuccess` awaits `invalidateQueries` and the caller's `onSuccess`); v2 resolved before the refetch, so a redirect after `await mutateAsync()` showed the stale list | nothing |
| **An infinite query stops on a repeated continuation token** (`getNextPageParam` compares the next token with the one the page was fetched with) instead of paging forever against a server that echoes its token | nothing |
| **`paginateAll` / `collectAll` throw on a failed page** - the client's `ApiError`, or an `Error` naming the status - where v2 returned the items so far in silence; a repeated token ends the walk; a third argument names the paging parameters (`{ continuationParam: 'cursor', pageIndexParam: 'page' }`, `continuation` / `pageIndex` by default - v2 hard-coded them) | code that expected a partial list on an error catches the throw |
| **The streaming hooks restart for a new `api`** (the client instance is in the effect's dependencies; v2 kept streaming from the first one after a provider change) | nothing |
| **The stream readers read every framing as what it is.** v2's reader for a JSON array, JSON Lines and a JSON Text Sequence scanned the bytes for `{`: a stream of strings, numbers, arrays or literals yielded nothing, a `{` inside a string broke the item, and a multipart part whose boundary arrived split across two chunks was dropped. v3 reads a JSON array one element at a time (any JSON value, cut anywhere between chunks), JSON Lines line by line, a JSON Text Sequence record by record (RFC 7464), and multipart/mixed part by part with the response's boundary - the Fetch and Axios clients share the readers, a Node gate feeds them 5-byte chunks, and the feature matrix streams a JSON Text Sequence and multipart/mixed through every client. On the server and in the C# clients a `multipart/mixed` response with a `schema` on an `x-return-async-enumerable` operation is a stream of that element too (v2 took it for a file download), and the C# readers yield a JSON Text Sequence record at its newline and a multipart part as soon as its body is complete, so what a server sent before failing mid-stream reaches the consumer | nothing |
| **A path or querystring parameter named like a keyword is `_class`, `_function`, `_package`, `_default`** - a method or hook parameter cannot be one (TS1390, TS1212); a query, header or cookie parameter is a property of an object and keeps its name | call sites that pass the argument by name rename it |
| **A `pattern` written for .NET becomes a JavaScript regex.** `(?i)`, `(?m)`, `(?s)` at the start are the literal's flags (`/.../i` - JavaScript has no inline options, the Zod schema did not parse), `\A` is `^`, `\Z` and `\z` are `$` (identity escapes that matched a letter) | nothing |
| **A cycle through an array alias loads.** `Node.children: $ref NodeList`, `NodeList: array of Node` - the alias's own items closed the cycle, which the Zod emitter did not see: `NodeListSchema` read `NodeSchema` before it was initialized (`ReferenceError`). Both are `z.lazy` with a `z.ZodType<...>` annotation now | nothing |
| **Only a pagination base is generic.** An object with an untyped array property (`items: {}`) became `Name<T>` whatever its name, and every reference to it lacked a type argument (TS2314). A base is generic when the untyped array is a pagination property (`results`, `items`, `data`, `values`, `content`) - the rule the C# generators use; any other untyped array is `unknown[]` | nothing |
| The error body is read by its actual `Content-Type` (text, JSON string, `+json`) | a text error is no longer a `parseError` / `statusText` |
| **A page is no success.** A success that is a page (`text/html`, `application/xhtml+xml`) the operation does not declare - a sign-in's or a gateway's, where a followed redirect landed - is a `parseError` whose `error.message` says why, for every operation; a stream throws it as an `ApiError`. Before, a file download returned the page as the file, an operation without a body returned `ok`, and a JSON operation a `parseError` with only a `SyntaxError`. An operation that declares a page passes the new `answersPage` request option - the pages it answers each status with, `{ 200: ['text/html'] }` - and reads that page for that status ([Redirects](Working-with-TypeScript-Client#️-redirects-a-page-is-not-the-answer)) | configure the client with the API's final `https://` address; a hand-written `request()` for an endpoint that answers a page passes its pages by status, `answersPage: { 200: ['text/html'] }`, or `answersPage: true` for any page |
| New arms `notModified` (304) and `redirection` (300, 305, 306 - a 3xx the runtime did not follow, with its body as `data`); 205 is `noContent`; a declared 203/206/207/208/226 is `ok` with its `data` (v2: 304 and every unfollowed 3xx were `serverError`) | exhaustive switches over a union that declares a 3xx handle the new arm |
| One rule for the error `body` in Fetch and Axios: JSON is parsed, text (`text/*`, `application/xml`, `+xml`) is a string (in a client of a specification with XML, `application/problem+xml` is read like a ProblemDetails and a declared XML error model into its model), anything else is `undefined` (v2 Axios kept any string, e.g. `application/octet-stream`, and parsed a JSON-string error twice - `"42"` became the number 42; v2 Fetch dropped XML errors) | code that read an XML error from Fetch, or a binary one from Axios |
| **Path parameters are percent-encoded** (`encodeURIComponent`). v2 put the raw value in the URL: an id such as `a/b?c` addressed another endpoint | callers that encoded a path value themselves must stop - it would be encoded twice |
| **Required query and header parameters are required.** A parameter marked `required` (and without a `default`) has no `?`, and the `query` / `headers` argument that holds it cannot be left out - in client methods and hooks: `listOrders(query: { customerId: string; status?: string })`. v2 typed every query parameter and both arguments optional, so a call without a required parameter compiled and was answered with a 400. An optional argument before a required one takes `undefined` explicitly (`listItems(undefined, { 'x-tenant': 't-1' })`) | pass the parameters `tsc` reports as missing. A required header with a `default` is now optional (v2: required) |
| A property typed `anyOf` of models (`Cat \| Dog`), or a dictionary of arrays of a model (`Record<string, Bird[]>`), imports those models; v2 did not, and the model did not compile. Its Zod schema is `z.union([CatSchema, DogSchema])` (v2: `z.unknown()`) | nothing - such specifications now compile |
| A component that only names a primitive or a numeric enum (`ExternalId: string`, `Priority: 1 | 2 | 3`) is emitted as a type alias (and Zod schema); v2 imported a file that did not exist. Descriptions cannot end a JSDoc comment, enum values are escaped string literals, and `--enum-style Enum` member names are valid identifiers | nothing - such specifications now compile |
| Schema names that are no identifier (`Note-Size`, `3DModel`, `Company.Api.Thing`) are renamed like in C# (`Note_Size`, `_3DModel`, `Company_Api_Thing`) for types, files and imports; a property name that is no identifier is quoted (`'2fa'?: boolean`); when two properties give the same name under the naming strategy, the converted one keeps its name from the specification | nothing - such specifications did not compile in v2 |
| A relative base URL (`new ApiClient('/api')`, or `''`) resolves against the page's origin (v2 threw `Invalid URL`) | apps served from the same origin as their API no longer need to build an absolute URL |
| Hooks rethrow the client's own `ApiError` (v2: a new `ApiError`) | `error instanceof ValidationError` now works in `onError` / `query.error` |
| **SWR hooks rebuilt** on the React Query hook model: query hooks take every path / query / header / cookie parameter and `config?: SWRConfiguration<TData, ApiError>`; mutation hooks take query / header parameters and `config?`, `trigger(arg)` takes the typed variables; mutations revalidate the segment's queries; the keys come from the shared factory (`petsKeys.petById(...)`, the old `detail(id)` is gone). v2's SWR hooks ignored parameters and did not compile under strict `tsc` | update the call sites `tsc` reports |
| `allOf` schemas without an explicit `type` (`Person: allOf: [$ref Entity, {properties}]`) are now emitted as models (`interface Person extends Entity`) and Zod schemas; v2 left them out while clients imported them | nothing - imports that failed to resolve now work |
| A pagination `allOf` whose base is not generic is typed as an intersection, `(PaginationResult & { items?: Item[] })` (v2: `PaginationResult<Item>`, which did not compile) | nothing |
| **Infinite hooks move to paginated reads.** A GET (or `QUERY`) whose response carries a continuation token (`continuation`, `continuationToken`, …) and which takes it back as a parameter gets `useXxxInfinite` (React Query `useInfiniteQuery`, SWR `useSWRInfinite`), sending each token through that parameter. A paginated **stream** no longer gets the `<methodName>Page` companion or an infinite hook - they sent an `x-continuation` header that the generated server never answered with a single page, so they could not page | move infinite scrolling to the paginated GET (`useListPaginatedAccountsInfinite`); streams keep `useXxxStream` |
| A generic pagination page whose items are an array alias (`items: $ref Accounts`) is `PaginatedResult<Account>`, as in the C# client and on the wire (v2: `PaginatedResult<Accounts>`, i.e. `Account[][]`) | code that indexed `results` twice |
| Zod: union schemas (`oneOf` / `anyOf`) get `z.union([...])` schemas (a `z.discriminatedUnion` with a discriminator; without one, each object member is `.passthrough()`, so the first variant that parses does not strip the keys of another); an optional property is `.nullish()` (a .NET server writes `null` for a property without a value, which `.optional()` rejected), a required nullable one `.nullable()`, a `$ref` to a nullable component nullable too, and a 3.1 `oneOf: [$ref, {type: 'null'}]` is the referenced schema `.nullable()` (v2: `z.union([X, z.unknown()])`, which validated nothing); `date-time` is `.datetime({ offset: true, local: true })`, so a `DateTime` of kind Unspecified - written without an offset - validates; an integer enum is open like a string enum under extensible enums (`z.union([z.literal(1), z.literal(2), z.number()])`); the scaffold's `package.json` asks for `zod ^3.23.0` (v2: `^3.0.0`, below what `.date()` and `local` need); `pattern`s with `/` are escaped in the regex literal | nothing |
| TypeScript: a variant of a discriminated `oneOf` / `anyOf` has its discriminator as a literal (`type: 'credit_card'`, from the mapping key or the schema name) and, with `--zod`, the union is a `z.discriminatedUnion`; a dictionary component (`additionalProperties`, no `properties`) is `Record<string, V>` / `z.record` instead of an empty interface / `z.object({})` that stripped every key; `properties` + `additionalProperties` gets an index signature and `.catchall` / `.passthrough` | code that assigned an arbitrary string to a discriminator property no longer compiles - use the literal |
| `generate client-typescript` merges multi-part specifications (`MyApi_*.yaml`) like the build does | clients of multi-part specs now cover every part |
| **Renamed properties are renamed on the wire too.** With the default `CamelCase` strategy over an API whose properties are not camelCase (`user_name`, `UserId`), v2 renamed only the types: every such property read `undefined` and request bodies were sent with the models' names. The client now renames responses, request bodies, error bodies, stream items and SignalR payloads (`helpers/wireNames.ts`) - see [Working with TypeScript Client](Working-with-TypeScript-Client) | nothing - code written against the camelCase types starts working. For a camelCase API nothing changes |
| **SignalR hubs (`x-signalr-hubs`) compile.** v2's `hubs/use<Hub>Hub.ts` imported `./useApiService`, which is in `hooks/` (and only with React hooks), read a `baseUrl` the `ApiService` did not have, imported React even with `--hooks None`, wrote an event named like `device-updated` as an invalid member, and the CLI failed on an event declared twice. Each hub is now a framework-neutral `<hub>Hub.ts` (`create<Hub>HubConnection`) plus, with `--hooks ReactQuery` / `Swr`, its React hook; callbacks are `on` + the event name in PascalCase; `ApiService` exposes `baseUrl` | `HubConnectionState` is `<Hub>HubConnectionState`; a hook for `--hooks None` is gone - use `create<Hub>HubConnection` |
| **SignalR hubs: methods, and a hook that reconnects.** A hub's `methods` give `<hub>HubMethods(connection)` and the hook's `methods`; payloads can be arrays and primitives (see [Working with SignalR Hubs](Working-with-SignalR-Hubs)). The hook connects to the hub's path on the server the `ApiProvider`'s `baseUrl` is on (`https://host/api/v1` connects to `https://host/hubs/...`), lets go of a connection that closed so `connect()` starts a new one, and stops only once the start has settled (React's StrictMode) | nothing |
| MSW mock handlers answer with the API's property names (v2: the models' names) | nothing, unless a test reads the mock's raw JSON |
| With a `default` response, the catch-all arms (`clientError`, `serverError`) and the arms it fans out to are typed `ApiError<DefaultModel>` (v2: untyped `ApiError`) | nothing - `error.body` is now typed |
| A spec model named `Error` no longer hides JavaScript's `Error` in the `parseError` arm (`error: globalThis.Error`) | nothing |
| A streamed operation is sent with its own method and request body - a streamed `POST` / `QUERY` search sends its criteria (v2: always `GET`, without the body) | nothing |
| With `--convert-dates`, Server-Sent Events items and the Axios client's error bodies get their dates converted too (v2 left them as strings) | nothing |
| Cookie and querystring parameters compile with the `Original` and `PascalCase` naming strategies (v2 read them under camelCase names that did not exist) | nothing |
| React Query infinite hooks take an `options` parameter (everything but `queryKey`, `queryFn`, `initialPageParam`, `getNextPageParam`), like the query hooks | nothing |
| Query-key names are unique per segment (`listAccounts` and `list` used to both be `list`, `allAccounts` became `all` - duplicate keys that did not compile) | only for specs that hit the collision: the second key is the method name (`accountsKeys.allAccounts()`) |
| **Every client method takes an `AbortSignal` last** (v2: only streams), and the React Query hooks pass React Query's signal. A query React Query cancels now stops its request; in v2 it ran to the end. That happens when the last component using the query unmounts, a newer fetch replaces it, or `cancelQueries` runs. SWR has no signal to pass | nothing - the signal is an optional last argument |
| React Query: each hook file exports `<segment>Queries`, the `queryOptions` / `infiniteQueryOptions` of every read (for `prefetchQuery`, `ensureQueryData`, route loaders), and the hooks are built on it - see [Working with TypeScript Client](Working-with-TypeScript-Client) | nothing |
| **Union enums are open** (`'online' \| 'offline' \| (string & {})`) and so are inline enum parameters; a Zod enum schema is `z.union([z.enum([…]), z.string()])`: a value the server adds later type-checks and parses (v2: the types did not allow it, and the Zod client returned a `parseError` for the whole response) - see [Working with Extensible Enums](Working-with-Extensible-Enums). `--no-extensible-enums` closes them again | a `switch` needs a `default`; a `never` check there no longer compiles. `table[status]` on a `Record<Status, T>` can be `undefined` for an unknown value |
| A `format: date` path, query or header parameter, form field or XML value (with `--convert-dates`) is the caller's calendar day (`yyyy-MM-dd` from the local date; v2 sent the UTC day of the `Date`, the day before east of UTC); XML dates are read as the local day too | nothing, unless you worked around the shifted day |
| Streamed operations go through the interceptor pipeline: Fetch runs the `responseInterceptors` on a stream's response (a 401 refresh works); Axios sends streams through its axios instance (`adapter: 'fetch'`, `responseType: 'stream'`, axios 1.7 or later), so interceptors, default headers and credentials apply | Axios: axios 1.7+ |
| With a relative base URL and no page (`location`), as in SSR or Node, `buildUrl` returns a relative URL instead of throwing | use an absolute base URL on the server |
| **Credentials follow the specification's security.** An anonymous operation (`security: []`, `x-authentication-required: false`, or no requirement in a spec that declares security) no longer sends the `getAccessToken` token; a spec that declares no security at all still sends it everywhere | none, unless an anonymous endpoint relied on the token |
| New `fetch` (Fetch) / `axiosInstance` (Axios) options: the client sends with your fetch or axios instance | nothing; without them the client sends as before |
| New `apiKeys` option: API keys by security scheme name, sent in the header, query parameter or cookie the scheme declares, only on operations that require them | replace `defaultHeaders: { 'X-Api-Key': key }` with `apiKeys: { ApiKeyAuth: key }` to stop sending the key everywhere |
| Axios: the access token is set on the request instead of by an interceptor registered before yours | your request interceptors now see `Authorization` and can override it |
| Axios: a per-attempt timeout (`x-retry-timeout-seconds` / `timeoutMs`) rejects with a `TimeoutError`; v2 rejected with axios' `CanceledError`, the same error as the caller's own abort. A caller abort still rejects with `CanceledError` | code that told a timeout from an abort by the error |
| New `--prefer-xml` flag (`TypeScriptClientConfig.PreferXml`): an operation offering JSON and XML asks for XML first and sends its body as XML, like the C# client's `preferXml` | nothing |
| MSW mocks: bodies have the declared shape (`string[]` is `['sample-item']`, a `$ref` array or primitive is mocked as such), a `{pet-id}` path parameter matches (`:pet_id`), and a literal route (`/pets/mine`) is registered before a parameterized one that would shadow it | tests that matched the old `[{}]` bodies |
| Fetch: the empty body of a 204, 205 or 304 is read to its end; v2 left it unread, and the browser reported every successful DELETE or 304 as a cancelled request | nothing |

Regenerate the client (`atc-rest-api-gen generate client-typescript …`) and let `tsc` show the switches to update.

> ✅ Every scenario in the generator's test suite is type-checked under strict `tsc` (`strict`, `noUnusedLocals`,
> `noUncheckedIndexedAccess`) for Fetch and Axios, with no hooks, React Query and SWR - once with the defaults
> and once with every option on (Zod runtime validation, MSW, branded ids, suspense hooks, TS enums).
> The SWR hooks are also run in React under jsdom for both clients: parameters reach the wire, a missing path
> parameter makes no request, errors are an `ApiError` after one request, mutations revalidate the segment's
> queries, and the infinite hook follows the continuation token.

---

## 📎 Files and XML

v3 reads every body by its declared media type: any file type (`application/pdf`, `image/png`, a vendor type) is a
file, and an XML body of a component model is a model. The full picture is on [[Working with Files]] and
[[Working with XML]].

### Server

| Change | Impact |
|---|---|
| A raw upload of any file media type is bound as `[FromBody] Stream File`, and `.Accepts<Stream>(...)` lists every declared media type (v2: only `application/octet-stream` was a raw upload) | handlers of such uploads take a `Stream` |
| An upload that declares **several media types or a wildcard** gets a `ContentType` parameter (the request's `Content-Type`) after `File` | code that constructs the parameters record positionally (tests) adds the argument |
| Download factories: `Ok(byte[] bytes, string? contentType = null, string? fileName = null)` plus `Ok(Stream stream, …)` - the content type defaults to the declared one, no file name sends the file `inline` | nothing - v2 calls `Ok(bytes, contentType, fileName)` compile unchanged |
| Download metadata is `.Produces(200, typeof(System.IO.Stream), <every declared type>)` (v2: `.Produces(StatusCodes.Status200OK)` with no content type, which left the runtime OpenAPI document without content) | the runtime OpenAPI document now shows a `string` / `binary` response |
| A `200` that declares a model and a file gets the model factory **and** the file factories; one `Produces<T>(200, <all media types>)` | nothing - additive |
| A body offered as JSON **and** XML is negotiated by `Accept`: XML when the request rates an XML type above every JSON one (v2 always answered JSON). A request body offered as XML is bound from XML (the model gets a generated `BindAsync`; the record becomes `sealed partial`) | clients that send `Accept: application/xml` now get XML; a tie or no `Accept` stays JSON |
| A **list** request body offered as XML is bound by its `Content-Type` into a generated `RequestBodyList<T>` (a `List<T>` with a `BindAsync`): the parameters record's `List<Pet> Request` becomes `RequestBodyList<Pet> Request` (v2 bound the list as JSON only) | handler code that reads the list is unchanged; code that constructs the parameters (tests) wraps the list: `new RequestBodyList<Pet>(pets)` |
| With XML in the specification, `Add{Project}ApiServices()` registers an `XmlProblemDetailsWriter` (with its ProblemDetails wiring, on by default): a request whose `Accept` rates `application/problem+xml` above JSON gets its problem as XML | nothing for JSON clients |
| [ATC_API_OPR031](Analyzer-Rules) warns about a body that is not generated as declared | new warnings in the build output for such specs |

### C# clients

| Change | Impact |
|---|---|
| **EndpointPerOperation download:** a result class (`IsOk` / `OkContent`, typed errors such as `IsNotFound` / `NotFoundContent`, `IsDefaultError`) whose `OkContent` is a generated `DownloadedFile` (`Content`, `ContentType`, `FileName`, `ContentLength`) - v2 returned Atc.Rest.Client's `BinaryEndpointResponse` for an `application/octet-stream` download, and had no file handling for other file media types | replace `BinaryEndpointResponse` reads: `result.OkContent.Content` for the bytes, `.FileName`, `.ContentType` |
| **TypedClient download:** `Task<DownloadedFile>` / `EndpointResponse<DownloadedFile>` (v2: `byte[]`) | `.Content` for the bytes |
| **Model or file** (a `200` declaring both): TypedClient `Task<Report>` becomes `Task<ContentOrFile<Report>>`; EPO gets `IsOkFile` / `OkFile`. In v2 a `200` declaring JSON and `application/octet-stream` was a `BinaryEndpointResponse` in the EPO client; it now has `OkContent` (the model) and `OkFile` | branch on `IsFile` / `IsOkFile` |
| The `Accept` header lists every declared media type of a model-or-file response; a JSON-and-XML operation sends `Accept: application/json, application/problem+json` (`"preferXml": true`: XML first) and reads the answer by its `Content-Type` | nothing |
| An XML-only response of a component model is read into the model with the generated `{Model}Xml` | code that parsed the XML text itself can use the model |
| Raw uploads of any file media type send the stream with the file's content type, else the declared one | nothing |
| `x-return-stream: true` on a download makes the EPO client return `StreamBinaryEndpointResponse` and the TypedClient a `StreamedFile`, with the response stream open | opt-in |

### TypeScript client

| Change | Impact |
|---|---|
| **Model or file** (a `200` declaring both): `data` is `Model \| Blob` | check `result.data instanceof Blob` |
| **Raw uploads** send the declared media type (`contentType` request option), not always `application/octet-stream`; with several types or a wildcard, the file's own type when the declaration covers it, else the first concrete type. Axios re-types the Blob so that every adapter sends it | a server that checks `Content-Type` stops answering `415` |
| **Axios downloads** are requested as `arraybuffer` and handed on as a `Blob` of the response media type (Node's `http` adapter corrupted them); a download's error is parsed like any error: `error.body` is the ProblemDetails object and `error.message` its `detail` or `title`, not the raw JSON string | code that parsed a download error's string body |
| `helpers/download.ts` → `getDownloadFileName(result.response)` reads `Content-Disposition` (`filename*` first) | in browsers, expose `Content-Disposition` through CORS |
| New: XML models - `helpers/xml.ts` reads and writes them by the specification, and reads `application/problem+xml` and declared XML error models into the error arms (`result.response` is the server's response); Node needs `setXmlParser(() => new DOMParser())` from e.g. `@xmldom/xmldom` | Node consumers of a specification with XML |
| **Zod + `--convert-dates`:** a `date-time` validates as `z.coerce.date()` (v2: every response with a date-time failed with `schemaMismatch` when both options were on) | nothing - those responses now validate |
| **`--convert-dates` converts the declared dates only.** v2 turned every string that looked like a date-time into a `Date` (a free-text field included), left `format: date` values as strings although they were typed `Date`, and typed an array of date-times `string[]`. v3 converts exactly the values declared `date` / `date-time` (array items too, typed `Date[]`) and writes a `format: date` as `yyyy-MM-dd` | a field that is not declared as a date stays a string |
| **`Atc.Rest.Api.Client.Testing`:** `FakeHttpMessageHandler.Requests` is an `IReadOnlyList` snapshot (it was the live `List`), recorded safely from concurrent requests; a recorded request's body can be read after the client disposed it (v2 threw `ObjectDisposedException`); `RespondTo(HttpMethod, path, …)` routes by method; new factories `ValidationProblem`, `Xml`, `ProblemXml`, `File`, `ServerSentEvents` | code that added to or cleared `Requests` must stop doing so |
| `generate client-typescript` removes the generated files (with the `// <auto-generated />` header) of schemas and operations the specification no longer has, and leaves unchanged files untouched (v2 rewrote every file and left stale ones) | nothing |

---

## 📁 Marker files

| Change | Impact |
|---|---|
| **A misspelled setting or an unknown value is a warning.** v2 ignored a property the marker does not have (`clientSufix`) and read an unknown value (`"validateSpecificationStrategy": "Minimal"`) as a fallback without a word (`"Minimal"` meant `standard`, while leaving the setting out means `strict`); v3 reports each as `ATC_API_GEN014`, and an unknown value gives the setting its default, as if it were left out | a build with warnings as errors stops until the marker is fixed |
| `multiPartConfiguration.pathsMergeStrategy` (and the schemas and parameters strategies) are read by name (`"LastWins"`, `"last-wins"`). v2 failed on any name, reported `ATC_API_GEN013` and used the defaults for **every** setting of the marker | a marker that set a merge strategy now gets all its settings |
| A setting with a fixed set of values reads a number, `null`, an object or an array as its default (and reports it) instead of failing the whole marker | nothing |
| Each marker can reference its JSON schema with `$schema` (the CLI writes it): completion and validation in the editor - see [Editor support](Marker-Files#-editor-support-and-checks) | optional: add `$schema` to existing markers |
| `migrate execute` writes `"validateSpecificationStrategy": "Standard"` for a non-strict old configuration (v2 wrote `"Default"`, which the build read as standard) | nothing |
| New client setting `extensibleEnums` (default `true`) - see [Extensible enums](#-extensible-enums-c-and-typescript-clients) | `false` keeps C# enums |
| New setting `readEnumMemberNames` (server and client markers, default `false`): a string enum is also read by its C# member name, for a rollout next to v2 peers - see [the enum break](#behavior-changes-you-cannot-see-at-compile-time) | nothing - opt-in |
| New setting `ruleSeverities` in every marker: the severity of a rule about the specification (`{ "ATC_API_SCH022": "suggestion" }`; `default`, `none`, `silent`, `suggestion`, `warning`, `error`), applied by the generator. An `.editorconfig` severity never reached these rules - see [Suppressing Rules](Analyzer-Rules#-suppressing-rules) | replace `[*.{yaml,yml}]` `dotnet_diagnostic.ATC_API_*.severity` lines with it |
| New setting `overlays` in every marker: OpenAPI Overlay files applied to the specification before it is validated and generated - see [Working with Overlays](Working-with-Overlays) | nothing - opt-in |
| New server setting `apiName`: the name in `Add{Project}ApiServices()` / `Use{Project}ApiMiddleware()` / `Map{Project}ApiEndpoints()` - see [`{Project}` is the API's name](#host-wiring-new-on-by-default) | optional: set it to keep a v2 name |

---

## 🛠️ CLI: `spec split`, `spec merge` and the options file

| Change | Impact |
|---|---|
| **`spec split` rewritten.** v2 wrote its own YAML from part of the model: descriptions, enums, per-operation security, extensions, `oneOf` and nested schemas were lost, `$ref` parameters and responses were inlined, security schemes were written wrongly (`apiKey` as `apikey`, OAuth flows dropped), a schema used only through another schema was left out, and a path whose operations had different tags was written to several parts, so the merge dropped operations. Now the parts merge back into exactly the document that was split (tested for every scenario and sample specification), in its own OpenAPI version | split again rather than repairing files a v2 split produced |
| A path is kept whole in one part; when its operations belong to different groups, the split reports `ATC_API_MPT011` | nothing |
| The base file no longer gets an `x-multipart` block: the parts are found by the `{Base}_{Part}.yaml` convention, which the build also uses | nothing |
| The CLI finds `.yml` and `.json` parts of a base too (`MyApi_Legacy.json` next to `MyApi.yaml`), as the build always did; v2's `spec merge`, `spec validate` and `generate client-typescript` read parts of the base's extension only | nothing, unless a `.json` part was meant to stay out: rename it |
| `--min-operations` now works (it was ignored), and `--no-extract-common` turns the Common file off; `--pattern` was removed - it was ignored, and the build only finds `{Base}_{Part}.yaml` | remove `--pattern` from scripts |
| `spec merge` keeps `externalDocs`, `info.summary`, `info` extensions, `components.mediaTypes` (3.2) and schema keywords such as `prefixItems` (v2 lost the first four and wrote the last nested under `unrecognizedKeywords`) | nothing |
| `spec split` part file names keep only letters and digits of the tag or path segment (a tag with a quote or a backslash gave an invalid file name) | nothing |
| `migrate execute --dry-run` changes no file (it rewrote three `GlobalUsings.cs` files), and a real run keeps hand-written C# files found in the old generated folders and lists them (it deleted them); when the renamed project folder already exists, the old folder is only removed if nothing but `bin` / `obj` is left in it (v2 deleted it with everything in it) | move the listed files to where they belong |
| `migrate execute` rewrites the old contracts namespaces in every project by the kind of type (v2: three projects, one shape, `X.X.` prefixes and `Models.Models`), keeps your own namespaces of the old project, respects Central Package Management, and lists obsolete packages and code written for the old call shapes | review the summary's lists |
| **`ApiGeneratorOptions.json` is used in full.** `generate server` and `generate client` now use `server.namespace`, `client.namespace` and every `scaffolding` project name, namespace and `aspire` from the file (v2 used only the matching flags), and `--host-namespace` sets the host project's `RootNamespace` (v2 ignored it) | check that the values in your file are the ones you want; see [Working with Configuration](Working-with-Configuration) |
| An options file that is not valid JSON or has an unknown enum value stops `generate server` and `generate client` with an error naming the file (v2 used the defaults silently); `options validate` warns about unknown properties | fix the file; `options validate` shows what is wrong |
| `options create` writes `$schema` first, so an editor completes and checks the file (`atc-rest-api-gen-options.schema.json`); `options validate` accepts it | nothing |
| `scaffolding.testFramework` and `scaffolding.removeNamespaceGroupSeparatorInGlobalUsings` were removed - neither had an effect | use `general.removeNamespaceGroupSeparatorInGlobalUsings`; `options validate` lists the old names as unknown |
| **Unknown options are errors.** v2 ignored an option a command does not have, so a mistyped flag did nothing; v3 stops with `Unknown option` | fix the flag; remove `client-typescript --options` / `--report` and `migrate execute --verbose`, which never had an effect and are gone |
| `spec merge` and `spec split` take `--dry-run` like `migrate execute` and `generate client-typescript` (`--preview` still works everywhere it did, and `migrate execute` accepts it too) | nothing |
| The start-up update check is skipped with `ATC_REST_API_GEN_NO_UPDATE_CHECK=1` or `CI=true`, for `--help`/`--version` and without a command; it is bounded to two seconds and silent on any failure (v2 could crash on a non-JSON answer and stall on a lossy network); NuGet lookups pick the newest *stable* version, and offline the generator version defaults to the CLI's own (v2: `1.0.341`) | nothing |
| A path with `[` in it works, and a parse or validation failure (an unknown option, a missing file) exits `1` (v2: `-1`); a relative path resolves against the current directory (v2 rewrote `src/<Project>/` and `bin/` prefixes) | nothing |
| An unknown `--client-granularity` value is an error (v2 fell back to `PerArea` silently) | use `PerArea` or `Single` |
| An option that takes a name takes only a name: a number (`--hooks 7`, `--generation-mode 1`) is an error (v2 took it as the enum's value, a style that may not exist), and the error lists the names the option takes. `--hooks-mode` with `--hooks Swr`, `None` or without `--hooks` is an error (v2 ignored it) | use the names; drop `--hooks-mode` where React Query is not the hooks style |
| **A marker file is yours once it exists.** A second `generate server` / `generate client` run with other options no longer rewrites a `.atc-rest-api-*` file that differs from them (v2 overwrote it, so an edit in it was lost); it says `Marker file kept as it is` | to take new options into the marker, edit it or delete it and run again |
| `generate client-typescript --scaffold` writes `package.json`, the two tsconfigs, `scripts/postbuild-cjs.mjs` and `README.md` only when they are missing (v2 rewrote them every run, so a version or script you put in `package.json` was lost) | delete one to have it written again |
| `generate client-typescript` keeps a `.ts` file in its way that does not start with `// <auto-generated />` - somebody's own file - and lists it under `file(s) kept as they are` (v2 overwrote it) | rename or move the file if the generated one was wanted |
| `--watch` now sees a save that an editor does by writing a temporary file and renaming it over the specification (VS Code, Vim, JetBrains; v2 saw in-place writes only), and keeps watching after a first run that failed, so the save that fixes the specification regenerates (v2 exited) | nothing |
| The coding-rules updater that `generate server` runs no longer breaks on a repository path ending in `\` and no longer deadlocks on a chatty tool | nothing |

---

## 🔁 Retry (`x-retry-*`, C# and TypeScript clients)

v2 applied one retry policy to every request of a client: path- and operation-level `x-retry-policy` and
`x-retry-enabled` had no runtime effect, and a POST that timed out or got a 5xx was sent again. v3 resolves retry
**per operation** - see [[Working with Resilience]].

| Change | Who must act |
|---|---|
| **POST and PATCH are no longer retried** unless the operation opts in (`x-retry-enabled: true` or its own `x-retry-policy`). A path- or document-level policy does not count | specs whose POSTs *should* be retried (idempotency key, de-duplicating server): add `x-retry-enabled: true` to those operations |
| Path- and operation-level `x-retry-policy` / `x-retry-enabled` now apply | usually nothing - this is what the spec said. Workarounds such as a second `HttpClient` without resilience, or a TS `ApiClient` with `retryPolicy: false` for some endpoints, can be removed |
| C#: `AddApiResilience(policyName)` - `policyName` is now the **default** for operations without their own policy, and defaults itself to the document-level `x-retry-policy`; one handler serves all policies | nothing for the usual `.AddApiResilience(ResiliencePolicies.Standard)` (`.AddApiResilience()` does the same). Circuit breakers are per policy (and per retry / no-retry variant), no longer one per client |
| C#: the class with `AddApiResilience` is `ApiResilienceHttpClientBuilderExtensions` (was `ResilienceServiceCollectionExtensions`, the name of a class in `Microsoft.Extensions.DependencyInjection`, so calling it by class name was CS0104) | a call by class name: use the new name. The extension call `builder.AddApiResilience(…)` is unchanged |
| A 429 whose `Retry-After` is longer than the policy's per-attempt timeout (30 s without one) is returned instead of waited for | callers that relied on the client sleeping through long back-offs must handle the 429 |
| "No retry" keeps the policy's timeout (v2: an operation-level disable had no effect at all) | nothing |
| TS Axios: `Retry-After` now reaches the back-off (v2 dropped the header) | nothing |
| TS: 408 and 505-599 are now retried too (v2: 500-504 and 429 only) - the same transient set as the C# client | nothing |
| TS hooks: in a client of a specification that declares a retry policy (`x-retry-policy` at any level), the generated React Query queries default to `retry: false` and SWR queries to `shouldRetryOnError: false` - the ApiClient owns retry then, and the library's own retry would multiply the attempts and re-send `x-retry-enabled: false` GETs. Without `x-retry-policy` the ApiClient does not retry, and the hooks leave retry to the app's `QueryClient` / `SWRConfig`. SWR query hooks gained an optional `config` parameter | with `x-retry-policy`: a global `retry` in `QueryClient` no longer applies to generated hooks; pass `{ retry: … }` per hook to turn it back on. Without it: nothing |
| An `x-retry-*` setting no policy reads (no `x-retry-policy` in the document, or a setting below the level its policy is declared) is now an `ATC_API_RTY001` warning; v2 dropped it silently | specs that see the warning: give that level its own `x-retry-policy`, or move the setting to where the policy is declared |

> ⚠️ Check specs that relied on retrying POSTs through a path- or document-level policy - for example a payment
> endpoint under a path with an aggressive policy. v3 sends such a POST once; opt it in only when a resend is safe.

---

## 🧱 Atc.Rest.MinimalApi 3.1.1

What the package (3.0 and later; 3.1.1 is the version the generator requires) changes for errors it produces itself
(the validation filter and the global error handler):

| Change | v2 | v3 |
|---|---|---|
| Validation `errors` keys | `Request.Reason`, `PageSize` | the names the client sent: `reason`, `page-size`, `lines[2].sku`; an XML request body by its XML names; a missing body under `""` |
| A `ValidationException` thrown by a handler | 400 `title` "Bad Request", the messages in `detail` | 400 validation problem: the failures in `errors` (keyed through the JSON naming policy); a DataAnnotations exception without a member name under `""`, and when every error is such an object-level one its messages are the `detail` too |
| `InvalidOperationException` | 409 | **500** |
| `UnauthorizedAccessException` | 401 | **500** |
| `ArgumentNullException`, `ArgumentOutOfRangeException` | 400 | **500** |
| `BadHttpRequestException` with its own status | 400 | its `StatusCode` (e.g. 413) |
| `detail` of a 5xx outside Development | the exception type + message | none - use `traceId` to find the log entry |
| Content-Type / `title` / `type` | `application/json`, enum name, no `type` | `application/problem+json`, framework text, `type` |
| `traceId` | `HttpContext.TraceIdentifier` | `Activity.Current?.Id` first (W3C format with tracing) |
| Equal invalid records in one request (e.g. two rows `{"sku": null}`) | only the first reported (`lines[0].sku`) | every one: `lines[0].sku`, `lines[2].sku`, … |
| An object's `IValidatableObject.Validate` and type-level attributes when a member (or a nested object's member) failed | both reported | skipped: only the member errors (as .NET's `Validator` and `Microsoft.Extensions.Validation` do); `Validate` is also skipped when a type-level attribute failed |
| A body nested deeper than the validation limit (default 32 levels, `ValidationFilterOptions.MaxValidationDepth`) | not validated, the request passed (200) | 400 with `errors[""]`: "The request body is nested too deeply to validate (more than 32 levels)." |
| A form endpoint (`multipart/form-data`, URL-encoded) | not validated: the ValidationFilter needs an `[AsParameters]` record, which a form endpoint does not bind | validated as a JSON body of the same model - the same keys, a registered `IValidator<TModel>` runs (`RequestValidation`) |
| MiniValidation | a transitive dependency | gone: the package validates DataAnnotations itself. Code that used `MiniValidator` through it references MiniValidation directly; `[SkipRecursion]` is still honoured |
| `ValidationFilterOptions.SkipFirstLevelOnValidationKeys = true` | `Request.Ids` → `Ids` | **does nothing** under the default `KeyStyle = WireNames`, which never has the first level (`ids`); it only applies to `KeyStyle = MemberPath`. The package logs one warning (event 10101) at start-up when it is set without `MemberPath` - remove the option, or set `MemberPath` too to keep the v2 keys (below) |

A handler that builds its own `ValidationProblemDetails` (`Errors = { [nameof(request.Ids)] = ... }`) now disagrees
with the filter's keys (`ids`): key it by the wire name, as the client sent it.

### Restoring v2 behavior where you need it

Only per item, and only if a client depends on it:

```csharp
app.UseContosoApiMiddleware(options => options.ConfigureErrorHandling = errors =>
{
    // v2 detail text (type name + message) outside Development. Not recommended in production.
    errors.IncludeException = true;

    // v2 status codes for exceptions thrown on purpose.
    errors.MapException<InvalidOperationException>(HttpStatusCode.Conflict);
    errors.MapException<UnauthorizedAccessException>(HttpStatusCode.Unauthorized);
    errors.MapException<ArgumentNullException>(HttpStatusCode.BadRequest);
    errors.MapException<ArgumentOutOfRangeException>(HttpStatusCode.BadRequest);
    errors.MapException<BadHttpRequestException>(HttpStatusCode.BadRequest);
});

// v2 validation keys
builder.Services.AddSingleton(new ValidationFilterOptions
{
    KeyStyle = ValidationKeyStyle.MemberPath,
    SkipFirstLevelOnValidationKeys = true, // only if v2 used it: "Request.Reason" -> "Reason"
});
```

Better than restoring: throw a domain exception mapped with `MapException`, or return the matching factory
(`Conflict("…")`) from the handler.

A 409 the host answers this way is one the specification does not list: declare it on the operations that can
answer it. The clients add no 409 of their own (v2 gave every POST and PUT an `IsConflict` / `ConflictContent`, and
the server's endpoint metadata a 409, which nothing answered by default) - so a client reads an undeclared 409
through `Problem`, and `IsConflict` on one compiles only where the specification declares it.

**Not restorable (by design):** `application/problem+json`, the framework `title`, the `type` field and the
`traceId` rule.

---

## ✅ Checklist

Every step a migration needs, in order; each links to the details above.

1. **The SDK.** Install .NET SDK 10.0.401 or later on developer machines and CI, and let a `global.json` allow it
   ([the build needs .NET SDK 10.0.401](#-the-build-needs-net-sdk-100401-or-later)).
2. **The packages.** Update `Atc.Rest.Api.SourceGenerator` to 3.x, and with it:
   - **A server:** `Atc.Rest.MinimalApi` 3.1.1 or later (`ATC_API_DEP013`: a form endpoint validates its request with
     the package's `RequestValidation`). 3.1.1 depends on `Atc` 4.0.0 or later (3.1.0 and earlier on Atc 3.0.186): a
     project with a direct `Atc` 3.x reference - the host, or a project it references - fails restore with `NU1605`
     before the generator runs, so raise that reference to 4.0.0 in the same step. Atc.Rest.MinimalApi 3.1 no longer
     depends on `Scalar.AspNetCore`: a host that maps a Scalar page references it itself.
   - **An EndpointPerOperation client, or a TypedClient in the Result style:** `Atc.Rest.Client` 2.8.1
     (`ATC_API_DEP011`). It depends on `Microsoft.Extensions.Http`, `Microsoft.Extensions.Options`,
     `Microsoft.Extensions.DependencyInjection.Abstractions`, `Microsoft.Bcl.AsyncInterfaces` and `System.Text.Json`
     10.0.16 or later: a project that pins one of them lower gets `NU1605` - raise the pin.
   - **A TypedClient in the Throw style without file uploads:** it needs no `Atc.Rest.Client` at all
     (`ATC_API_DEP014` says when it does). Remove the reference instead of updating it; reference
     `Microsoft.Extensions.Http` directly for the generated `Add{Client}` registration.
   - **A client project** needs no `Atc` or `Atc.Rest`: the generated client code uses neither. Remove the references
     a v2-era client project still has (no diagnostic reports them - the generator cannot tell a direct reference
     from one that comes through another package), and do not take the server's Atc 4 bump into a client package you
     publish: its package dependencies carry it to every consumer. A published client that drops them is a major
     version for its consumers only if they used those packages through it.
3. **Named arguments, then `required` on every object schema.** Where code creates models or parameters records
   positionally, switch it to named arguments **first**: a property added to `required` moves ahead of the optional
   parameters in the constructor, and two neighbours of the same type swap without an error. Then list in `required`
   the properties each object schema always carries - `ATC_API_SCH022` warns about every object schema without a
   `required` list, and fails a Release build under `TreatWarningsAsErrors`. Mark a schema that is optional on purpose
   with `required: []` (OpenAPI 3.1+) or `x-atc-suppress: [ATC_API_SCH022]`, or lower the rule while you work
   (`"ruleSeverities": { "ATC_API_SCH022": "suggestion" }`) - see the [breaking-build note](#-breaking-changes-at-a-glance)
   and [C# models](#-c-models-server-and-client).
4. **Build.** Fix the [source breaks](#source-breaks) the compiler reports (typically `NotFound("…")` where the spec
   declares a model). Build again once the errors are gone: the first build reports fewer nullable warnings than
   there are, because the compiler does not report them on a call that has an error.
5. Fix the reads of optional properties the compiler reports - they are nullable now
   ([C# models](#-c-models-server-and-client)). Where a property is always sent, list it in `required` instead - only
   for a value that is never `null`.
6. **`ATC_API_SRV002` fails a Release build** under `TreatWarningsAsErrors`. Remove the 400's `content` (recommended:
   the 400 is a ProblemDetails, a handler's `BadRequest("...")` text is its `detail`) - after checking what a published
   client's consumers read from `BadRequestContent`, whose content type changes - or keep the string body with
   `x-atc-suppress: [ATC_API_SRV002]` on the operation ([the warning](#behavior-changes-you-cannot-see-at-compile-time)).
7. **Remove `SkipFirstLevelOnValidationKeys`** - it does nothing under the default key style
   ([Atc.Rest.MinimalApi 3.1.1](#-atcrestminimalapi-311)). Remove its `ValidationFilterOptions` registration with it when
   it set nothing else, and the `using Atc.Rest.MinimalApi.Filters.Endpoints;` that is then unused - `IDE0005` fails
   a Release build under the ATC coding rules.
8. **The host.** Add `using {root}.Generated.Extensions;`, replace `MapEndpoints()` with `Use{Project}ApiMiddleware()` +
   `Map{Project}ApiEndpoints()`, and add `Add{Project}ApiServices()` next to `AddApiHandlersFrom{HandlerProject}()` - it
   registers no handler. A v2 `Use{Project}Api(configure)` becomes `Use{Project}ApiMiddleware(o => o.ConfigureErrorHandling = configure)`.
   An existing host almost always orders its own pipeline (its own error handler, status code pages, authentication
   only in some environments): keep those calls and turn off their switches on `Use{Project}ApiMiddleware()`, or skip
   `Use{Project}ApiMiddleware()`, add the rate limiter and output cache yourself and call `Map{Project}ApiEndpoints(requireUse: false)`
   ([a host that orders its own pipeline](#host-wiring-new-on-by-default)). A host's own `AddApiRateLimiting()` call
   can go - it is harmless next to `Add{Project}ApiServices()`.
9. **Handler tests.** Assertions on v2's concrete result types (`BeOfType<NotFound<string>>()`,
   `Ok<IAsyncEnumerable<T>>` casts, reflection on a private field) no longer hold. Assert on the generated `IApiResult`
   every handler result implements - `result.StatusCode`, `result.Value`, `result.Problem.Detail`, `result.Location`,
   `result.Headers` - and put shared assertions in one extension method on `IApiResult`
   ([handler unit tests](#source-breaks)).
10. **Rule severities.** Replace `[*.{yaml,yml}]` `dotnet_diagnostic.ATC_API_*.severity` lines in `.editorconfig` -
    they never reach a rule about the specification - with the marker's `ruleSeverities` (or `suppressRules`,
    `x-atc-suppress`) ([Suppressing Rules](Analyzer-Rules#-suppressing-rules)).
11. Search handler code for `Forbidden()` used as a challenge, and for exceptions thrown to get 409/401/400.
12. **Streams.** Check a stream's input in the handler before it returns the stream, and return the 400 / 404 from
    there: a stream that fails after `FirstItemWait` (one second) is a 200 with a cut body
    ([a stream starts at its first item](#behavior-changes-you-cannot-see-at-compile-time)).
13. **TypeScript clients.** Update the CLI tool first - `dotnet tool update atc-rest-api-gen` where
    `.config/dotnet-tools.json` lists it - then regenerate the clients; handle `clientError` and the new arms. Without
    `x-retry-policy` the generated hooks now follow the app's own retry setting ([TypeScript client](#-typescript-client)).
14. If you use `x-retry-*`: add `x-retry-enabled: true` to the POST/PATCH operations that should still be retried,
    and remove retry workarounds (separate clients without resilience, `retryPolicy: false` for some endpoints).
15. Tell API consumers: errors are ProblemDetails, the message is in `detail`, validation keys are wire names.
16. Downloads: replace `BinaryEndpointResponse` (EndpointPerOperation) and `byte[]` (TypedClient) with the generated
    `DownloadedFile`; handle `ContentOrFile<T>` / `IsOkFile` / `Model | Blob` where a `200` declares a model and a
    file ([files and XML](#-files-and-xml)).
17. Browser clients that need a download's file name: expose `Content-Disposition` in the API's CORS policy.
18. Properties and parameters declared `format: date` are `DateOnly` now: fix the code that built or read them as
    `DateTimeOffset`, and tell API consumers the wire value is `yyyy-MM-dd`.
19. Build the code that uses a generated client and fix the enum uses the compiler and `ATC_API_CLT003` report
    (`switch` over `.Value` with `Names`, `KnownValues`, `KnownOr` for a parse with a fallback); a project that uses
    the client only as a package gets the `ATC_API_CLT003` check by referencing the generator package too. Then turn
    on `ATC_API_CLT004` for one build and look at each place where a value the client does not know should be
    handled (`IsKnown`) - see [[Working with Extensible Enums]].
20. **Persisted client models.** Where a client model is cached, queued or written to a file, version the key or the
    payload: v3 writes its string enums as strings, which a v2 reader cannot read
    ([the change](#behavior-changes-you-cannot-see-at-compile-time)).
21. A client or server that stays on v2 while its peer moves to v3: look for string enums whose values differ from
    their member names by more than casing (`in-progress`, `user_created`). v2 wrote the member name in a JSON body,
    v3 reads the value in any casing but not such a member name - update both together, or set
    `"readEnumMemberNames": true` for the rollout
    ([the enum break](#behavior-changes-you-cannot-see-at-compile-time)).

### The order across services

Where one service's API is another's client, the order of the migrations decides how much work there is:

1. **The producers first** - the APIs that publish a client. Each of them decides, property by property, what is
   `required` (switching to named arguments first). A consumer that takes a producer's migrated client then gets
   non-nullable properties where the producer said so; one that migrates against the producer's v2-era
   specification handles `null` for every optional property, and handles it again when the producer adds
   `required` (an extension method on `T?` must go back to `T`, a `?? fallback` becomes dead code).
   The producer is the one who can fix a missing `required`, and the consumer is the one who pays for it - and
   the producer's build says so: `ATC_API_SCH022` warns about every object schema without a `required`
   list, under every validation strategy. A consumer's client marker that reads a producer's specification it cannot
   change switches it off (`"suppressRules": ["ATC_API_SCH022"]`) - a warning there is one its build cannot fix.
2. **Then the consumers**, against the producers' new client packages. A consumer still on a v2-generated client
   does not crash on a v3 server's errors in the meantime: an error body it cannot read (a ProblemDetails where v2
   sent a text) is kept as raw text by Atc.Rest.Client 2.3.0 or later rather than thrown - only the string enums of
   step 21 need both sides together.
3. **A server migrated before the clients it consumes** has v3 models of its own while those clients still hand out
   v2-era types: expect nullable mismatches where the two meet (a `!` or a `??` as a bridge), and remove the bridges
   when those clients are migrated.
