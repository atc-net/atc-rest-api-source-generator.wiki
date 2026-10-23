# 💼 FAQ: Business Value

This FAQ addresses common questions about the value proposition of the Atc.Rest.Api.SourceGenerator from different stakeholder perspectives.

> 📋 Looking for technical troubleshooting? See [[FAQ and Troubleshooting]]

---

## 🎯 Quick Reference by Role

| Role | Start Here | Key Sections |
|------|------------|--------------|
| 👔 **Project Owner / Manager** | Time & Cost Benefits | Maintenance, Enterprise Readiness |
| 📊 **Scrum Master** | Time & Cost Benefits | Team Adoption, AI Agents |
| 🏗️ **Architect** | Why Source Generation | Build & Deployment, Code Quality |
| 👨‍💻 **Senior Developer** | Why Source Generation | Code Quality, Maintenance |
| 👩‍💻 **Junior Developer** | Team Adoption | Code Quality |

---

## 🔄 Why Source Generation?

### Q: Why did you create a new generator instead of continuing with the old CLI-based one?

- It succeeds the atc-rest-api-generator CLI, used in production for 5+ years, and carries over what that taught
- Old CLI required manual script execution before each build
- New approach uses Roslyn source generators - the modern .NET standard
- No generation step for C#: add the package, the specification and a marker file, build (TypeScript clients are one CLI command)
- Eliminates "forgot to regenerate" bugs
- Many more features than the old generator (see [[Home]] for full feature list)

### Q: How does build-time generation differ from the old approach?

| Aspect | Old CLI Generator | New Source Generator |
|--------|-------------------|----------------------|
| Workflow | Generate → Commit → Build | Build only |
| Manual steps | Run script before build | None |
| Generated code | Committed to repository | Generated on-the-fly |
| Configuration | JSON options files | Simple marker files |

### Q: What about other OpenAPI tools like NSwag or Kiota?

- NSwag, Kiota and openapi-generator are mature and cover more languages; Kiota generates no server, and NSwag and
  openapi-generator generate controller stubs rather than Minimal API handlers
- This generator generates the server **and** the clients from one file on build, and a handler can only return the
  responses the specification declares (it does not compile otherwise)
- The full comparison, including where the others are stronger: [[Comparison with Other Tools]]

---

## ⏱️ Time & Cost Benefits

### Q: What time savings can we expect?

- No generation step in the build cycle, and no generated code to review: in the PetStoreFull example 19 operations
  become about 6,500 lines of server code and 3,200 lines of client code that nobody writes by hand
- A handler stub is written for every new operation
- Migration from the old generator is assisted (`migrate validate`, then `migrate execute`), see [[Migration Guide]]
- How to estimate it for your own team: [How to estimate it for your team](Spec-Driven-Development-with-AI-Agents#how-to-estimate-it-for-your-team)

### Q: How does this affect time-to-market?

- Minutes from OpenAPI spec to working API skeleton
- OpenAPI changes instantly reflected in next build
- No waiting for someone to "run the generator"

### Q: What's the ROI for adopting this?

- Reduced boilerplate: validation attributes auto-generated from OpenAPI constraints
- Fewer bugs: compile-time enforcement catches contract violations
- Less merge conflicts: no generated code in repository
- Lower onboarding time: works out-of-the-box with sensible defaults

---

## ✅ Code Quality & Safety

### Q: How does compile-time safety help us?

- Handlers literally cannot return a status code not in the OpenAPI spec
- Private constructors + factory methods enforce valid responses only
- Contract violations caught at compile time, not in production

### Q: Does it reduce bugs?

- Type-safe results prevent invalid HTTP responses
- 167 build diagnostics (`ATC_API_*`) catch OpenAPI spec errors early - see [[Analyzer Rules]]
- Validation attributes auto-generated (no manual `[Required]`, `[Range]`, etc.)

### Q: What does "contract-enforced results" mean?

- Each handler returns a Result type with factory methods for each response
- Example: `GetPetByIdResult.Ok(pet)` or `GetPetByIdResult.NotFound()`
- Trying to return an undefined status code = compile error

---

## 🤖 AI Agents

### Q: We let AI agents write code. Why do we still need a generator?

- An agent makes the API's choices again on every run: routes, status codes, error bodies, validation, naming, the client. Two runs give two different endpoints
- With the generator the agent edits the OpenAPI specification and the handler; the build writes the rest, the same way every time
- A handler can only return the responses the specification declares, so a wrong status code does not compile - whoever wrote it
- Review shrinks to the YAML diff and the handler diff

### Q: What does it cost us?

- The team designs the contract first and needs someone comfortable with OpenAPI
- Business logic is still code; the generator only removes the plumbing
- The generator is a dependency: read the upgrade notes when you update it

See [[Spec-Driven Development with AI Agents]] for the whole case, with numbers from this repository and the instructions to give your agent.

---

## 🔧 Maintenance & Operations

### Q: Why is "no generated files in git" a benefit?

- Smaller repository size
- No merge conflicts on generated code
- Cleaner git history (only real code changes)
- Single source of truth (OpenAPI spec)
- No "is this generated or hand-written?" confusion

### Q: How do we handle OpenAPI spec changes?

- Update the YAML file
- Build the project
- Compiler errors show what handlers need updating
- No manual regeneration step

### Q: What about API versioning?

- Full versioning support built-in
- See [[Working with Versioning]] for details

---

## 📦 Build & Deployment

### Q: Are the generated files in the final assembly?

- Yes! Generated code is compiled directly into the assembly
- It runs as ordinary compiled code; the per-request work is what a careful hand-written endpoint does too:
  binding and validating the parameters, a generated pre-binding step for values ASP.NET Core cannot bind (enums by
  their wire value, cookies, arrays), and the JSON (de)serialization
- No source files stored, but compiled IL is in the DLL

### Q: Does it affect build times?

- The generators are incremental: their work is cached between builds, and they run again when the specification,
  a marker file or the project's package references change (the handler generator also when a handler or validator
  class changes); an edit to the rest of your code generates nothing again - the full list is
  [When the generators run again](FAQ-and-Troubleshooting#%EF%B8%8F-when-the-generators-run-again)
- Benchmark numbers are not published yet

### Q: Does it work with CI/CD pipelines?

- Yes, works transparently with any CI/CD system
- Just `dotnet build` - no special scripts or tools needed
- Same behavior locally and in CI

---

## 👥 Team Adoption

### Q: What's the learning curve?

- For developers who implement handlers: small - the generated interfaces and result types guide them
- For the person who owns the API description: they need to be fluent in OpenAPI 3.x ([[OpenAPI in 10 Minutes]] is
  the start); the team changes to designing the contract first
- Developers focus on implementing handlers, not plumbing
- IDE IntelliSense guides handler implementation

### Q: How do we migrate from the old generator?

- Built-in CLI migration commands: `atc-rest-api-gen migrate validate` and `atc-rest-api-gen migrate execute`
- Handles project structure, naming conventions, configuration
- See [[Migration Guide]] for step-by-step instructions

### Q: What skills does the team need?

- Standard C# and ASP.NET Core knowledge
- At least one person fluent in OpenAPI 3.x; the rest of the team writes ordinary C# handlers
- No Roslyn or code generation expertise needed

---

## 🏢 Enterprise Readiness

### Q: Is it production-ready?

- The source generator is young: first published on NuGet in December 2025. It succeeds the atc-rest-api-generator CLI,
  used in production for 5+ years
- The evidence of what works is public: the [test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html)
  records a full test run - every generated client against the generated server, 59 scenario specifications
  compiled, the diagnostics, fuzzing and the demo apps in a browser
- Actively maintained open source (MIT license); the risks and how to handle them: [[Evaluating the Tool]]

### Q: Does it support Native AOT?

- **Clients: yes.** The typed client and the EndpointPerOperation client read and write JSON through the metadata of the app's `JsonSerializerContext`; with reflection-based serialization off, they need nothing else (see [Trimming and Native AOT](Working-with-CSharp-Client#️-trimming-and-native-aot))
- **Servers: in progress.** The generated server writes its JSON (results, error bodies, streams) through the `JsonTypeInfo` the app's JSON options resolve, but a Native AOT server build is not supported yet: ASP.NET Core's Request Delegate Generator does not see generated endpoints, and some binding and validation still use reflection
- Code generation itself is compile-time (a Roslyn source generator), with no runtime reflection emit

### Q: What enterprise features are included?

- Security: JWT, OAuth2, API Key, role-based authorization
- Rate limiting from OpenAPI extensions
- Output caching and HybridCache support
- Client-side resilience (retry, circuit breaker, timeout)

---

## 📚 Related Pages

- [[FAQ and Troubleshooting]] - Technical issues and solutions
- [[Migration Guide]] - Moving from the old generator
- [[Spec-Driven Development with AI Agents]] - AI agents, the specification and deterministic output
- [[Home]] - Full feature overview
- [[Getting Started with Basic]] - Quick start tutorial
