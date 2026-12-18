# 🧮 Evaluating the Tool

One page for a lead, a project manager or an architect deciding whether a team should adopt the generator: what you
get, what it costs, the risks, the evidence that it works, and what upgrades look like. Each section links to the
detail.

---

## 📌 What It Is

You describe an HTTP API in one OpenAPI file. On every build, the generator writes the C# for the server (models,
endpoints, validation, error handling, one interface per operation for your business logic) and for C# clients of
that API. A CLI command writes a TypeScript client for web front ends. The team writes the API description and the
business logic; the plumbing in between is generated and the same every time.

---

## ✅ What You Get

- **One contract, every side.** Server, C# clients and TypeScript clients come from the same file, so they cannot drift
  apart; the generated clients are run against the generated server in the test-suite report (below).
- **Mistakes caught at build time.** A handler cannot return a response the API description does not declare (it does
  not compile), and 167 checks report mistakes in the description itself, each with a documented fix.
- **Less code to write and review.** In the PetStoreFull example, 19 operations become about 6,500 lines of server code
  nobody writes or reviews by hand; what you review is the YAML diff and the handler diff.
- **A consistent error contract.** Every error is an RFC 9457 ProblemDetails body that every client reads the same way.
- **Features from the description**: security, rate limiting, caching, retries, streaming, push to clients, file
  transfers, versioning - see the feature table on [[Home]].
- **Works with AI coding agents**: the agent edits the description and the handler; the generator does the rest the
  same way each time - [[Spec-Driven Development with AI Agents]].

---

## 💰 What It Costs

| Cost | What it means |
|---|---|
| **Skills** | At least one person fluent in OpenAPI 3.x and the generator's `x-` extensions; the rest of the team writes ordinary C# handlers. [[OpenAPI in 10 Minutes]] is the starting point |
| **Way of working** | The API description is written first and changed first ("spec-first"); a team used to writing controllers first changes its habit |
| **Platform** | .NET 10 and SDK 10.0.401 or later (a service on .NET 8 or 9 moves first); an IDE on that SDK |
| **Dependencies** | The generator (build-time only) and two runtime packages: `Atc.Rest.MinimalApi` 3.1.1+ (server), `Atc.Rest.Client` 2.8.1+ (one of the C# client styles) |
| **CI** | Nothing extra: generation runs in `dotnet build`. TypeScript clients are regenerated with one CLI command when the description changes |
| **Build time** | The generator runs incrementally in the compiler. Benchmark numbers are not published yet |
| **Upgrades** | Major versions change generated code and sometimes the wire format; each comes with an upgrade guide (see below) |

---

## ⚠️ Risks and How to Handle Them

| Risk | Mitigation |
|---|---|
| **A young project.** The source generator was first published on NuGet in December 2025; 2.0 followed on 2026-09-16 and 3.0 a month later. It succeeds the atc-rest-api-generator CLI, which has been used in production for years | Pin the version; read the upgrade guide before a major; the test-suite report shows what each release was tested against |
| **Few maintainers.** Development is led by a small team in the [atc-net](https://github.com/atc-net) organization | The code is MIT-licensed; the generated code can be exported and owned (next row) |
| **Leaving the tool.** Generated C# lives in the build, not in git | Set `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>`, copy the files from `obj/`, remove the generator: the code is yours. `Atc.Rest.MinimalApi` / `Atc.Rest.Client` stay as ordinary runtime dependencies unless you replace them |
| **A generator bug reaches every endpoint at once** | The test suites, with the 59 scenario specifications, run in CI on every change; the test-suite report records a full run; pin versions and report issues on GitHub |
| **Not every OpenAPI construct is supported** | [[Known Limitations]] lists what is not, and the build reports it; check your existing specifications with `atc-rest-api-gen spec validate` before adopting |
| **Native AOT servers are not supported yet** (clients are) | Planned for 4.0 ([[Roadmap]]); stay on regular .NET hosting until then |
| **Not the right fit** | A non-.NET backend, an MVC-controller codebase you will not move, or a team that generates the description from code (code-first) - see [[Comparison with Other Tools]] |

---

## 🔬 Evidence That It Works

The project publishes a **[test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html)**:
a page generated from a real test run, committed with the code it tested. In plain words, each tab answers one
question:

| Question | Where the report answers it |
|---|---|
| Do the generated clients and the generated server agree? | **Error bodies, Body media, Request binding, Security & rate limiting, Features**: the generated server runs, every generated client (C# and TypeScript) calls it, and each case gets a verdict |
| Does every kind of API description compile? | **Feature support**: 59 scenario specifications, each through every generator, compiled and compared with a reviewed snapshot |
| Are mistakes in a description caught? | **Diagnostics** (every rule and the tests behind it) and the fuzz run (descriptions broken on purpose: reported, never a crash) |
| What is tested, and how deeply? | **Test suites** and **Test layers**: every test of the five test projects, per feature area and layer, with code coverage and the mutation score |
| Do the demo apps work in a browser? | **Playwright**: the Blazor and React apps of the Showcase, driven in a browser |
| Did something change since the last run? | **Changes**: every verdict that changed, and the trends over time |

The banner at the top says how old the run is and from which commit. The code is built and tested on Linux, macOS
and Windows on every change. [The test-suite report](Development-Notes#-the-test-suite-report) has the details.

---

## 🔄 Upgrades and Releases

- **Versions** follow Semantic Versioning, released with release-please from conventional commits; the
  [CHANGELOG](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/CHANGELOG.md) lists every change.
- **Breaking changes come only in a major version**, each with an upgrade guide: [[Upgrading to v3]] starts with a
  summary of the effort and of the changes your API's consumers will see; [[Upgrading to v2]] for the version before.
- **Coming from the old CLI generator**: [[Migration Guide]] (`atc-rest-api-gen migrate validate` / `migrate execute`).
- **What is planned**: [[Roadmap]].

---

## 🤝 Support

- Questions and bugs: [GitHub issues](https://github.com/atc-net/atc-rest-api-source-generator/issues)
- Security reports: [SECURITY.md](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/SECURITY.md)
- Contributing: [CONTRIBUTING.md](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/CONTRIBUTING.md)
- License: MIT
