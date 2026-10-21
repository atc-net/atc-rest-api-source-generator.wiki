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

- Built on 5+ years of experience from the old CLI generator
- Old CLI required manual script execution before each build
- New approach uses Roslyn source generators - the modern .NET standard
- Zero manual steps: add NuGet, drop YAML, build - done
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

- This generator focuses on contract-first development with type-safe enforcement
- Handlers can ONLY return responses defined in OpenAPI (compile-time safety)
- Production-ready Minimal API code with built-in enterprise features

---

## ⏱️ Time & Cost Benefits

### Q: What time savings can we expect?

- Zero manual code generation steps in every build cycle
- Instant client generation with full IntelliSense
- Auto-generated handler scaffolding for unimplemented operations
- Single command migration from old generator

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
- 164 build diagnostics (`ATC_API_*`) catch OpenAPI spec errors early - see [[Analyzer Rules]]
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
- Zero runtime overhead - identical to hand-written code
- No source files stored, but compiled IL is in the DLL

### Q: Does it affect build times?

- Minimal impact - Roslyn generators are optimized for incremental builds
- Generation only runs when OpenAPI spec or marker files change

### Q: Does it work with CI/CD pipelines?

- Yes, works transparently with any CI/CD system
- Just `dotnet build` - no special scripts or tools needed
- Same behavior locally and in CI

---

## 👥 Team Adoption

### Q: What's the learning curve?

- For basic usage: near zero (add package, add YAML, build)
- Developers focus on implementing handlers, not plumbing
- IDE IntelliSense guides handler implementation

### Q: How do we migrate from the old generator?

- Built-in CLI migration tool: `atc-rest-api-source-generator migrate`
- Handles project structure, naming conventions, configuration
- See [[Migration Guide]] for step-by-step instructions

### Q: What skills does the team need?

- Standard C# and ASP.NET Core knowledge
- Understanding of OpenAPI specifications (helpful but not required)
- No Roslyn or code generation expertise needed

---

## 🏢 Enterprise Readiness

### Q: Is it production-ready?

- Yes, battle-tested in production across many different customer solutions
- Built on 5+ years of learnings from the old CLI generator
- Actively maintained open-source (MIT license)
- Comprehensive feature set - many more features than the old generator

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
