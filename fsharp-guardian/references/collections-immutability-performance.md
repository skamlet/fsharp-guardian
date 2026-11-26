# Collections, Immutability, Records/Classes and Performance

Main source: SF = *Stylish F#* (ch.1, ch.4, ch.5, ch.7, ch.8, ch.10, ch.12). Also FIA = *F# in Action* (Isaac Abraham, 2024; ch.4–5, ch.7, ch.10).
Rules are paraphrased; examples are original.

---

## Collections

### COL-01 — Collection functions rather than loops with counters/flags
**Severity: medium**
A loop that uses `mutable` values as a counter, accumulator or "found" flag almost always has an equivalent using `map`, `filter`, `fold`, `sumBy`, `exists`, `tryFind`, `groupBy`, `countBy`, `partition`, `pairwise`, `windowed`… For a custom aggregation, `fold` (or `scan` for running values) is the functional equivalent of a `for`/`while` loop with an accumulator.
```fsharp
// ❌
let mutable total = 0m
for line in lines do
    if line.IsBillable then total <- total + line.Amount
// ✅
let total =
    lines
    |> List.filter (fun l -> l.IsBillable)
    |> List.sumBy (fun l -> l.Amount)
```
Source: SF ch.4–5; FIA ch.7

### COL-02 — Pick functions by reading their signature
**Severity: low**
Read a collection function's type to know whether it fits (e.g. `collect` to flatten, `choose` to filter and map options in one pass; `reduce` is partial whereas `fold` is not).
Source: SF ch.4

### COL-03 — Readable pipelines, but not endless ones
**Severity: low**
Beyond ~6–8 steps, or when lambdas get long, extract named functions or intermediate values.
Source: SF ch.4

### COL-04 — No indexed access into an F# `list`
**Severity: high** (inside a loop)
`list.[i]` / `List.item` is O(n); inside a loop it becomes quadratic. Use an array, or traverse the list.
Source: SF ch.12

### COL-05 — Choose the right collection type
**Severity: medium**
- `list`: recursive construction, small sizes, `head :: tail` pattern matching.
- `array`: indexed access, large volumes, performance (`Array.map`/`Array.filter` are often faster).
- `seq`: lazy evaluation, large streams, avoiding materialized intermediate collections. Watch out for enumerating an expensive `seq` several times.
- When there is no specific need, start with `list`: it's the most expressive in F# and the most predictable. Switch to `array` or `seq` for a reason (performance, C# interop, laziness).
- Repeated concatenation with `@` in a loop is slow; avoid it.
Source: SF ch.12; FIA ch.7

### COL-06 — Use F# collection modules, not LINQ
**Severity: low**
LINQ works on F# collections, but the `List`/`Array`/`Seq` modules fit F# better: curried functions, pipelines, tuples, options. Use LINQ only when an API requires it (e.g. building an `IQueryable` for a database provider).
```fsharp
// ❌
open System.Linq
let names = customers.Where(fun c -> c.IsActive).Select(fun c -> c.Name).ToList()
// ✅
let names = customers |> List.filter (fun c -> c.IsActive) |> List.map (fun c -> c.Name)
```
Source: FIA ch.7

### COL-07 — List comprehensions without `yield`
**Severity: low**
In modern F#, values in a comprehension are yielded implicitly: write `[ for x in xs do if keep x then f x ]`. Keep `yield!` only to splice in a whole sub-collection.
Source: FIA ch.7

---

## Immutability

### IMM-01 — Immutable first; `mutable` only when justified
**Severity: medium**
`mutable` is acceptable for a measured performance reason, or when the algorithm can't be expressed clearly otherwise, and preferably kept local to a function (not visible outside).
Source: SF ch.5; FIA ch.4–5 (default to immutable records; make a field `mutable` only after measuring a real bottleneck)

### IMM-02 — "Update" a record with `with`
**Severity: medium**
Don't make a record or its fields mutable to update it: `{ order with Status = Shipped }`.
Source: SF ch.7

### IMM-03 — No reassigning parameters
**Severity: medium**
`let mutable x = x` followed by modifications hides the logic. Introduce a new named value (`let validRate = ...`).
Source: SF ch.1

---

## Records and classes

### REC-01 — Records by default for groups of named values
**Severity: medium**
Once a tuple goes beyond ~3 items or lives for more than a few lines, switch to a record.
Source: SF ch.7

### REC-02 — Classes only when there are "moving parts"
**Severity: medium**
Use a class when you need internal mutable state manipulated through methods, an internal representation that differs from the external one, or participation in a .NET hierarchy. Otherwise, a record plus a module of functions.
Source: SF ch.7–8

### REC-03 — Methods on records: sparingly
**Severity: low**
Prefer a module named after the type containing the related functions. If a record ends up so decorated that it might as well be a class, make it a class.
Source: SF ch.7, ch.13; FIA ch.10 (start by separating data from functions; add members only for a reason such as dot notation or overloading)

### REC-04 — No deep inheritance hierarchies
**Severity: high**
They rarely work out well in F#. Prefer unions, composition, interfaces, and **object expressions** for one-off implementations.
Source: SF ch.8

### REC-05 — Equality: beware of classes and floats
**Severity: medium**
Classes use reference equality; implementing equality/comparison on a class adds complexity (another argument for records). Comparing `float` values with `=` is fragile; use a tolerance.
Source: SF ch.7–8

### REC-06 — `decimal` for money
**Severity: high**
Never `float` for monetary amounts.
Source: SF ch.4

### REC-07 — Tuples: short-lived, and named when deconstructed
**Severity: medium**
Tuple elements have no names, so `string * string` could be a first and last name or a town and a country. Avoid long-lived tuples of primitive or identical types; when you deconstruct one, give the parts meaningful names (`let sortCode, accountNumber = bankDetails`, not `let a, b = data`). Use ordinary (reference) tuples by default; switch to struct tuples only when a measurement justifies it.
Source: FIA ch.5; see also REC-01, PIPE-06

### REC-08 — Anonymous records for one-off shapes, named records once they repeat
**Severity: low**
Anonymous records (`{| Name = n; Count = c |}`) are handy for exploration, intermediate pipeline values and output-only shapes such as a JSON payload built from domain values. When the same anonymous shape appears in several places, or becomes part of a function signature others depend on, promote it to a named record.
```fsharp
// ✅ output-only JSON shape, no dedicated type needed
let payload =
    inventory
    |> List.countBy (fun g -> Brand.value g.Brand)
    |> List.map (fun (brand, count) -> {| Brand = brand; Count = count |})
JsonSerializer.Serialize payload
```
Source: FIA ch.5, ch.10

---

## Performance

### PERF-01 — Correct and clear first, then measured
**Severity: low**
No premature optimization and no micro-optimization that hurts clarity. For critical code: unit tests + reproducible benchmarks (BenchmarkDotNet), then improve while watching both.
Source: SF ch.12

### PERF-02 — Avoid needless allocation on hot paths
**Severity: low**
Mass creation of short-lived objects, needlessly materialized intermediate collections, `sprintf` in tight loops (prefer `$"..."` interpolation or `StringBuilder`). Consider `[<Struct>]` for small, very numerous records (knowing its implications).
Source: SF ch.7, ch.12

### PERF-03 — Sequence/array expressions to mix imperative and functional
**Severity: low**
`[| for x in xs do if cond x then yield f x |]` is often both clear and fast.
Source: SF ch.12

### PERF-04 — Simple CPU parallelism: `Array.Parallel`
**Severity: low**
For independent per-element CPU work, `Array.Parallel.map` is often enough. Measure to confirm the gain is real.
Source: SF ch.10, ch.12
