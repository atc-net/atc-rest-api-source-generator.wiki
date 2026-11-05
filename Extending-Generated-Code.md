# 🔧 Extending Generated Code

The generated code is not edited and has no templates: it is regenerated on every build, the same way each time.
What you can change, you change from the outside - in the specification, in a marker file, or in your own code next
to the generated types. This page lists those places, and what cannot be changed.

---

## 📝 In the Specification

| Want | How | Details |
|---|---|---|
| A model implements an interface of yours | `x-implements: [IAuditable]` on the schema | [Custom extensions](Working-with-OpenAPI#-custom-extensions) |
| Enum member names other than the values | `x-enum-varnames` | [[Working with OpenAPI]] |
| Change a specification you do not own (names, `required`, formats, removed paths) | an OpenAPI Overlay listed in the marker's `overlays` | [[Working with Overlays]] |
| Silence a rule for one operation, path or schema | `x-atc-suppress: [ATC_API_OPR014]` | [Suppressing rules](Analyzer-Rules#-suppressing-rules) |
| Security, rate limits, caching, retries, streaming, hubs | the `x-` extensions of each feature | [[OpenAPI Support Matrix]] lists them all |

## 🏷️ In the Marker File

| Want | Setting | Details |
|---|---|---|
| Add members to generated models | `"generatePartialModels": true` - the records become `partial` | [Partial classes](Working-with-How-To-Guides#-extending-with-partial-classes) |
| Generate part of a large specification | `"includePaths"` / `"excludePaths"` (globs such as `"/pets/**"`) | [[Marker Files]] |
| A namespace of your choice | `"namespace"` | [Namespace Resolution](Marker-Files#-namespace-resolution) |
| Your own validation and error handling | `"useValidationFilter"`, `"useGlobalErrorHandler"`, `"useMinimalApiPackage"` set to `Disabled` | [[Working with Error Responses]] |
| Where the handler stubs go, and what they do | `"generateHandlersOutput"`, `"subFolderStrategy"`, `"stubImplementation"` (handlers marker) | [[Marker Files]] |
| A rule's severity | `"ruleSeverities": { "ATC_API_OPR014": "none" }` or `"suppressRules"` in the marker - an `.editorconfig` severity does not reach a rule about the specification | [Suppressing rules](Analyzer-Rules#-suppressing-rules) |
| Keep generated code out of coverage | `"excludeFromCodeCoverage": true` | [[Working with Code Coverage]] |

## 💻 In Your Code

| Want | How |
|---|---|
| Business logic | Implement the handler interfaces (`I{Operation}Handler`); register them with the generated `AddApiHandlersFrom{Project}()` |
| Extra validation | FluentValidation validators in the Domain project; registered by the generated `AddApiValidatorsFrom{Project}()` - [[Working with Validations]] |
| JSON settings | `builder.Services.ConfigureHttpJsonOptions(...)` before the first request (the generated code uses the host's options) |
| Your own middleware (CORS, HSTS, ...) | `app.Use{Api}ApiMiddleware(o => o.AfterErrorHandling = pipeline => pipeline.UseCors())` - inside the error handling, before authentication |
| Your own middleware order | turn off what you add yourself (`app.Use{Api}ApiMiddleware(o => o.UseGlobalErrorHandler = false)`, ...), or skip `Use{Api}ApiMiddleware()` and call only `Map{Api}ApiEndpoints(requireUse: false)` - [Host wiring](Working-with-Error-Responses#host-wiring-addproblemdetails--usestatuscodepages) |
| ProblemDetails or status code pages off | `Add{Api}ApiServices(o => o.UseProblemDetails = false)`, `Use{Api}ApiMiddleware(o => o.UseStatusCodePages = false)` |
| C# client: base address, handlers, resilience | the `Action<HttpClient>` of `Add{Api}Client(...)` and the returned `IHttpClientBuilder` (`.AddHttpMessageHandler<T>()`, ...) - [[Working with CSharp Client]] |
| TypeScript client: auth, headers, transport | `ApiService` options (`getAccessToken`, `defaultHeaders`), interceptors, your own transport - [[Working with TypeScript Client]] |

## 🚫 What Cannot Be Changed

- **The shape of the generated code**: there are no templates. A different naming style, base classes, or a
  different file layout is not configurable; ask for it in an [issue](https://github.com/atc-net/atc-rest-api-source-generator/issues).
- **MVC controllers**: the server is Minimal API only.
- **Generated files in git**: C# is generated in the build. To own the code (for example to leave the tool), set
  `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` and copy the files from `obj/`.

See also [[Known Limitations]].
