# Naming, Layout and Code Organization

Main source: SF = *Stylish F#* (ch.1, ch.4, ch.13); also FIA = *F# in Action* (Isaac Abraham, 2024; ch.6, ch.11). For fine detail (spacing, indentation), the official F# style guide (learn.microsoft.com/dotnet/fsharp/style-guide) is the reference and **Fantomas** applies it automatically: don't hand-report what Fantomas fixes.
Rules are paraphrased; examples are original.

---

### NAM-01 — Concise names that say exactly what an item does or represents
**Severity: medium**
No obscure abbreviations (`amt`, `intType`, `y`), no over-long names either.
Source: SF ch.13

### NAM-02 — Let the module carry the context
**Severity: low**
In a `Column` module, name a function `asString` rather than `columnAsString`; the call reads `Column.asString`. Avoid repeating the prefix on every function.
Source: SF ch.13

### NAM-03 — A domain type and its functions in a module of the same name
**Severity: medium**
The type and its creation/transformation functions (`create`, `value`, `fromLine`, `toDto`) live together. Also separate **generic** functions (conversion, parsing) from **domain** functions, in different modules.
Source: SF ch.2, ch.13; DMMF ch.6

### NAM-04 — Private support functions
**Severity: low**
Anything that isn't part of the module's API is `private` (or in a private submodule), so the public surface stays readable.
Source: SF ch.13

### NAM-05 — Replace unused bindings with `_`
**Severity: low**
A bound but unused value (`| Some x -> ...` without using `x`) becomes `_`, which shows it's deliberately ignored.
Source: SF ch.13

### NAM-06 — Pipelines: one step per line once there are several
**Severity: low**
A single `|>` can fit on one line; with several, each `|>` starts its own line. Don't mix both styles in one pipeline.
Source: SF ch.13

### NAM-07 — Consistent `match` branches
**Severity: low**
If one branch puts its expression on the same line as `->`, they all do; if one has to wrap, they all start on an indented new line.
Source: SF ch.13

### NAM-08 — .NET method chains: one call per line
**Severity: low**
For longer chains like `x.Substring(...).Trim().ToUpper()`, put each `.Method()` on its own indented line.
Source: SF ch.13

### NAM-09 — Indent union cases under the `type` keyword
**Severity: low**
Recommended by the official conventions (Fantomas handles it).
Source: SF ch.13

### NAM-10 — Document the public API with `///`
**Severity: low**
`///` comments show up as editor tooltips. Keep them for the public API and for intent ("why"), not for paraphrasing the code.
Source: SF ch.13

### NAM-11 — Readable numeric literals
**Severity: low**
`250_000m` rather than `250000m`.
Source: SF ch.4

### NAM-12 — Visible intent ("motivational transparency")
**Severity: medium**
The reader must understand why the code is the way it is: no unnamed magic constants, no implicit cases ("any value ≥ 2 is treated the same"), no tricks whose purpose isn't obvious.
Source: SF ch.1

### NAM-13 — Explore, then polish
**Severity: —**
Writing a quick first version to understand the problem is fine; a review should help polish it (modules, names, intermediate bindings) without changing behavior.
Source: SF ch.13

### NAM-14 — Keep Elmish message and intent order consistent
**Severity: low (readability suggestion)**
Group related `Msg` and `Intent` cases by feature or entity, followed by shared cases. Use the same relative order in the declarations and their handlers (`update` and other relevant `match` expressions). Keep the stages of one operation together, such as `Start` and `Finished`. This lets readers follow a flow without jumping between unrelated cases.

As a layout preference, do not insert blank lines solely to separate these categories. Put the "nothing to do" cases last, where match precedence permits: `Intent.None` last in its declaration and its explicit handlers, and in a `match` the branch that only returns `Cmd.none` (e.g. `| _ -> model, Cmd.none` or a no-op message) after the branches that do something. For example, in an order editor, keep order cases together, then customer cases, then shared cases, with `Intent.None` last.

Preserve guard and pattern precedence, and keep genuinely shared handlers together rather than duplicating them for symmetry. Do not reorder cases when their order is part of a public or persisted contract. Follow project conventions where they differ.

Source: General Elmish readability guidance and layout preferences; not a rule attributed to the books.

### NAM-15 — Modules by default, namespaces when needed
**Severity: low**
Start by organizing code in modules: they hold functions and values and can be opened by callers. Add namespaces when the codebase grows enough to need a higher-level grouping, or for types consumed from C#. Use `[<AutoOpen>]` and `open type` sparingly: they make it harder to see where a name comes from.
Source: FIA ch.6

### NAM-16 — Pin development tools as local .NET tools
**Severity: low**
Install tools such as Fantomas or Fable as **local** tools (`dotnet new tool-manifest`, then `dotnet tool install`), not global ones. The versions are recorded in `.config/dotnet-tools.json`, so everyone on the team and the CI run the same formatter; `dotnet tool restore` sets them up.
Source: FIA ch.11

