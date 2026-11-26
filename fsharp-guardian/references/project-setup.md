# Starting a New F# Project

Sources: DMMF = *Domain Modeling Made Functional* (ch.1–3, ch.9); FIA = *F# in Action* (ch.2, ch.6, ch.11, ch.14–15); SF = *Stylish F#* (ch.6). The concrete files below (`Directory.Build.props`, tool manifest, CI) are this skill's recommendations built on those principles, not listings from the books.

Use this file when a repository is empty or being created. Choices marked **Decide** are the user's: ask, then record the answer as an ADR (SET-03). Don't pick a framework or library silently.

---

### SET-01 — Model the domain before scaffolding
**Severity: high (method)**
Start from the business, not from the folder structure:
1. Collect the vocabulary, the workflows (input → steps → outputs/events) and the bounded contexts (DMMF ch.1–3).
2. Sketch the domain types and the workflow signatures in an F# script (`Domain.fsx`) and try them with sample data (FIA ch.2: start in a script, then move the code into a project).
3. Only then create the projects, so their boundaries follow the domain.
Ask the user only the questions that change the model (what must never happen, what can fail, what is the input of each workflow).
Source: DMMF ch.1–7; FIA ch.2

### SET-02 — Start with as few projects as the code needs
**Severity: medium**
F# compiles files in order, which already enforces "domain first, infrastructure later" inside a single project (ARC-05). Don't create a project per layer by reflex. A common progression:

| Size | Layout |
|---|---|
| Small tool or prototype | One project + one test project; files ordered Domain → Workflows → Infrastructure → Program |
| Application | `src/<App>.Domain` (types + pure logic, no I/O dependencies), `src/<App>.Infrastructure` (DB, HTTP clients, DTOs), `src/<App>.Host` (API, CLI or UI + composition root), `tests/<App>.Tests` |
| Several bounded contexts | One domain project per context, communicating through events/DTOs (ARC-04) |

Split further only for a concrete reason (independent deployment, a project shared with a Fable client, build time). Many small types per file is normal; don't follow "one type per file" (ARC-05).
Source: FIA ch.6, ch.15; DMMF ch.3, ch.9

### SET-03 — Record the first decisions as ADRs
**Severity: medium**
The skill gives project ADRs priority over its own rules, so a new project should write its first ADRs (`docs/adr/0001-….md`) as soon as the choices are made. **Decide** with the user, then record:
- Application type and framework (console, Giraffe/Falco/ASP.NET Core minimal API, Elmish/Fable, Avalonia…).
- `task { }` or `async { }` as the default (ASY-07).
- Error-handling style: `Result` scope, exceptions policy, use of FsToolkit.ErrorHandling (ERR-01, arbitration in `error-handling.md`).
- Test framework (Expecto, xUnit, NUnit) and whether to use FsCheck (TST-07).
- Package management (NuGet with central package management, or Paket).
- Data access approach (ORM, Dapper, SQL type provider…; DTO-05, DTO-06).
Keep each ADR short: context, decision, consequences.
Source: skill recommendation (the skill's decision order puts ADRs first)

### SET-04 — Shared build settings in `Directory.Build.props`
**Severity: medium**
Put compiler settings that every project needs in one file at the repository root:
```xml
<Project>
  <PropertyGroup>
    <!-- Incomplete pattern matches are errors (PAT-03) -->
    <WarningsAsErrors>$(WarningsAsErrors);FS0025</WarningsAsErrors>
    <!-- Report unused bindings (NAM-05) -->
    <WarnOn>$(WarnOn);1182</WarnOn>
    <!-- F# 9+: make nulls coming from .NET explicit (UPD-02) -->
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```
`TreatWarningsAsErrors` is easy on a new codebase and hard to add later; **Decide** with the user if they prefer to start with only FS0025. Pin the SDK with a `global.json` so every machine and the CI build with the same version.
Source: SF ch.6 (exhaustive matches); skill recommendation for the file itself

### SET-05 — Formatting and tools from day one
**Severity: medium**
Create a local tool manifest and install Fantomas in it (NAM-16), add an `.editorconfig` for the few settings the team cares about, and format the whole repository once before the first real commit:
```bash
dotnet new tool-manifest
dotnet tool install fantomas
dotnet fantomas .
```
```ini
# .editorconfig
root = true

[*.{fs,fsx,fsi}]
indent_size = 4
max_line_length = 120
```
After that, formatting checks are check-only (`dotnet fantomas --check .`), as the skill's workflow requires.
Source: FIA ch.3, ch.11

### SET-06 — A test project from the first workflow
**Severity: medium**
Create the test project together with the first workflow, using the framework chosen in SET-03. Start with tests for the smart constructors and the pure decision functions (TST-01, TST-02); add one integration test for the first end-to-end workflow (TST-03).
Source: FIA ch.14

### SET-07 — Continuous integration checks what reviews check
**Severity: medium**
The first CI pipeline restores tools, checks formatting, builds and runs the tests, so the compiler settings of SET-04 and the formatting of SET-05 are enforced for everyone:
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          global-json-file: global.json
      - run: dotnet tool restore
      - run: dotnet fantomas --check .
      - run: dotnet build --configuration Release
      - run: dotnet test --configuration Release --no-build
```
Source: skill recommendation (FIA ch.14 mentions running tests in CI)

### SET-08 — Always-on agent instructions
**Severity: low**
Add the short always-on F# conventions (see the repository README of this skill) to `CLAUDE.md` and/or `.github/copilot-instructions.md`, plus the project's own commands (build, test, format check) and a pointer to `docs/adr/`. Keep it short: the detailed rules stay in this skill.
Source: skill recommendation

### SET-09 — Deliver the first workflow end to end
**Severity: medium (method)**
Before building more scaffolding, implement one real workflow through every layer: input DTO → validation into domain types → pure logic → persistence or output → host (endpoint, command, UI message). It validates the project layout, the composition root (FUN-18) and the CI with real code, and gives the next features a pattern to follow.
Source: DMMF ch.9; FIA ch.15
