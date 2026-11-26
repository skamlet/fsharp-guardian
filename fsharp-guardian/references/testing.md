# Testing

Main source: FIA = *F# in Action* (Isaac Abraham, Manning, 2024; ch.14). Also DMMF = *Domain Modeling Made Functional* (ch.6) and SF = *Stylish F#* (ch.12).
Rules are paraphrased; examples are original.

Follow the repository's existing test framework and conventions (Expecto, xUnit, NUnit…). FIA prefers Expecto for its composability, but switching frameworks is never a review finding.

---

### TST-01 — Let types replace tests where they can
**Severity: medium**
In F#, a good part of what tests guard against in other languages can be made impossible by the compiler. Enforce invariants with constrained types (DOM-03) and unions (DOM-04), keep matches exhaustive (PAT-02, PAT-03), and use immutable data and expressions. Then test the few places where the rule lives (the smart constructor), not every function that receives the validated type.
```fsharp
type ValidEmail = private ValidEmail of string

module ValidEmail =
    let create (raw: string) =
        if raw.Contains "@" then Ok (ValidEmail raw) else Error "Invalid email"

// sendWelcome can't receive an invalid email: no "invalid email" test needed here
let sendWelcome (email: ValidEmail) = ...
```
Don't write tests that only re-check what the compiler already guarantees (e.g. that every case of a union is matched).
Source: FIA ch.14; DMMF ch.6

### TST-02 — Make code testable: pure, small functions
**Severity: medium**
Functions that take all their inputs as arguments and return their result (no hidden state, no global variables, no private mutable fields) are trivial to test. Prefer small functions with a clear contract: large ones need complex setup and break more often when refactored.
Source: FIA ch.14; see also FUN-03

### TST-03 — Unit-test the bottom, integration-test the top
**Severity: low**
Unit tests pay off most on small, low-level functions that hold the algorithmic and business logic. High-level functions that mostly orchestrate calls (load, decide, save) are better covered by a few end-to-end or integration tests on real business scenarios, possibly against a real database.
Source: FIA ch.14

### TST-04 — Replace a side effect in the middle with a function parameter
**Severity: medium**
First try to push I/O to the edges (ARC-01, FUN-17). When a side effect sits in the middle of logic you want to test, turn it into a parameter. The test then passes a lambda: no mocking library needed.
```fsharp
// before: let createInvoice order = ... Db.save invoice ...
let createInvoice (save: Invoice -> unit) (order: Order) =
    let invoice = buildInvoice order
    save invoice
    summarize invoice

// test
let saved = ResizeArray()
let summary = createInvoice saved.Add sampleOrder
```
Source: FIA ch.14

### TST-05 — Assert on returned values, not by implication
**Severity: low**
Don't hide data just to protect it: immutable data can't be corrupted by callers, and private fields force tests to check behavior indirectly. A test should be able to inspect what a function returned. Keep `private` for real invariants (DOM-03) and API surface (NAM-04).
Source: FIA ch.14

### TST-06 — Arrange, Act, Assert, with descriptive names
**Severity: low**
Structure each test in three visible steps: set up inputs and state, call the function, check the result. Name tests after the behavior they check (backtick names such as ``` ``Rejects an order with no lines`` ``` work in every framework).
Source: FIA ch.14

### TST-07 — Property-based tests where examples aren't enough
**Severity: low**
When a few hand-picked examples can't give enough confidence, describe a property that must always hold and let FsCheck generate many inputs. Good candidates: round-trips (serialize then deserialize, `toDto` then `toDomain`), inverse operations, invariants of a calculation, equivalence with a simpler reference implementation.
```fsharp
// FsCheck property: mapping to the DTO and back gives the original value
let ``order survives a DTO round-trip`` (order: Order) =
    order |> OrderDto.fromDomain |> OrderDto.toDomain = Ok order
```
Source: FIA ch.14

### TST-08 — Measure performance with a benchmark, not by intuition
**Severity: low**
When speed or memory matters, write a BenchmarkDotNet benchmark before and after the change instead of guessing; don't optimize prematurely.
Source: FIA ch.14; SF ch.12; see also PERF-01
