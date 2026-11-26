# Functions, Signatures and Composition

Sources: SF = *Stylish F#* (ch.1–2, ch.9, ch.13); DMMF = *Domain Modeling Made Functional* (ch.7–9, ch.13); FIA = *F# in Action* (Isaac Abraham, 2024; ch.3–6, ch.11, ch.15–16).
Rules are paraphrased; examples are original.

---

### FUN-01 — Design the signature first, then refine it
**Severity: low (method)**
Write the function's type before its body, then revisit the signature to eliminate as many errors as possible at the type level. Handle the remaining ones explicitly in the body.
Source: SF ch.2; DMMF ch.7

### FUN-02 — No hidden validation or invisible dependencies
**Severity: high**
A function should be understandable without reading other parts of the code ("semantic focus"). Flag: parameters reassigned through `mutable`, calls to `checkX` functions that silently alter inputs, magic fallbacks ("if ≤ 0 then 1"), reads of global state.
Source: SF ch.1–2

### FUN-03 — Prefer pure functions; isolate effects
**Severity: high**
Business logic does no I/O and doesn't read the clock or global configuration. Those are passed as parameters or handled at the edges (see ARC-01).
Source: DMMF ch.8, ch.12; SF ch.1; FIA ch.4, ch.14

### FUN-04 — Curried parameters by default
**Severity: medium**
Prefer `let f a b = ...` over `let f (a, b) = ...` unless there's a specific reason (.NET interop, a pair that really is one value).
Source: SF ch.9; FIA ch.6

### FUN-05 — Order parameters for partial application and piping
**Severity: medium**
The "main data" parameter comes last so `x |> f config` works. Dependencies and configuration come first. Custom collection functions follow the same convention as `List.map`/`Array.filter`.
```fsharp
// ❌ unusable in a pipeline
let applyDiscount (order: Order) (rate: decimal) = ...
// ✅
let applyDiscount (rate: decimal) (order: Order) = ...
orders |> List.map (applyDiscount 0.1m)
```
Source: SF ch.4, ch.9; DMMF ch.8

### FUN-06 — Dependency injection through partial application
**Severity: medium**
A step's dependencies (checking a product exists, getting a price) are **function-typed parameters**, defined as named types. They are "injected" by partial application when composing the workflow.
```fsharp
type CheckProductExists = ProductCode -> bool
type GetProductPrice = ProductCode -> Price

let priceOrder (getPrice: GetProductPrice) (order: ValidatedOrder) : PricedOrder = ...

// composition root
let priceOrder' = priceOrder Catalog.getPrice
```
Source: DMMF ch.9; FIA ch.15

### FUN-07 — Dependencies: explicit internally, hidden in the public API
**Severity: low**
Internal workflow steps show their dependencies in their signature (documentation). The public workflow function shows only input and output; its dependencies are already injected.
Source: DMMF ch.7, ch.9

### FUN-08 — Function types as interfaces
**Severity: low**
For a single-operation "contract", a function type (`type SendEmail = Email -> Async<Result<unit, SendError>>`) is usually better than a one-method interface. For a contract of several related functions, see FUN-19.
Source: DMMF ch.8, ch.13; FIA ch.15

### FUN-09 — Effects show up in the signature
**Severity: medium**
If a function is asynchronous or can fail, its return type says so (`Async<_>`, `Task<_>`, `Result<_,_>`, `Async<Result<_,_>>`). Don't hide these effects.
Source: DMMF ch.7

### FUN-10 — Build workflows from small functions
**Severity: medium**
A workflow reads as a series of steps joined by `|>` or `>>`. Each step does one transformation and can be tested in isolation. When types don't line up, use an adapter function (`bind`, `map`, conversion to a common type) rather than distorting the steps.
Source: DMMF ch.9

### FUN-11 — Composition and point-free style in moderation
**Severity: medium**
`>>` and dropping parameters are useful when they clarify. Don't squeeze code into the most concise expression possible: you lose readability and the ability to inspect intermediate values in the debugger. Flag composition chains the team would struggle to read.
Source: SF ch.9, ch.13

### FUN-12 — Custom operators: rarely
**Severity: medium**
Define your own operators only for very frequent, obvious use within a narrow scope. Otherwise use a named function.
Source: SF ch.2, ch.11

### FUN-13 — Bind intermediate values instead of nesting calls
**Severity: medium**
Nested calls where each level computes something are hard to read and debug. Introduce named `let` bindings.
```fsharp
// ❌
match (line |> col 10 13 |> tryInt), (line |> col 15 18 |> tryInt) with ...
// ✅
let firstYear = line |> Column.tryAsInt 10 13
let lastYear = line |> Column.tryAsInt 15 18
match firstYear, lastYear with ...
```
Source: SF ch.13

### FUN-14 — Parameterize decisions you want to defer
**Severity: low**
A hard-coded value inside a function (threshold, calculation rule) that might change becomes a parameter. This makes testing and evolution easier.
Source: DMMF ch.8, ch.13

### FUN-15 - Keep record construction focused on assembling values
**Severity: low (readability suggestion)**
When a record field contains a substantial `match`, conditional collection construction, nested records, or a multi-step pipeline that obscures the surrounding record, extract that computation into a descriptively named local binding or small function. Apply this to record updates and UI props as well as ordinary record creation.

The record should make its fields and their meaning easy to scan. For example, prefer:
```fsharp
DrawerActions.view {
    IsDisabled = isSubmitting
    OnBack = fun () -> dispatch EditFormBackRequested
    Actions = contextualActions model translations isSubmitting dispatch
}
```
over embedding the entire action-selection logic, individual action records, and their type annotations inside `Actions`.

Use the smallest useful extraction: a local `let` for a one-off computed value, or a nearby small function when naming the decision separately improves comprehension. Keep support functions private unless callers need them. Put any necessary type annotation on the extracted binding or function rather than scattering annotations through nested expressions.

Keep direct values, short pipelines, simple conditionals, small nested records, and straightforward callbacks inline when they remain easy to read. Do not extract every field, impose a line-count threshold, or introduce a generic builder merely to shorten a record. Preserve evaluation timing, side effects, and state ownership when extracting.

Source: General F# readability guidance from code-review practice; not a rule attributed to the books.

### FUN-16 — Check existing operations and callers before adding a parallel helper
**Severity: medium (regression risk)**
Before adding a function that overlaps an existing operation, search for the existing function and all its callers. If it already owns the same state transition or lifecycle (for example, both deleting and restoring an entity), prefer extending it when that preserves a single clear contract instead of creating a specialized parallel function. Consider every caller when changing its return type or behavior.

Model meaningful outcomes explicitly. If callers need to distinguish “entity missing,” “already in the requested state,” and “changed,” ensure the implementation and result type preserve those distinctions; do not make a branch unreachable by filtering it out in the query. A `bool` is sufficient when absence is already a separate error and the only remaining distinction is changed versus unchanged. Use a union when the outcomes need distinct meanings.

Do not force reuse when the operations have genuinely different responsibilities, side effects, transaction boundaries, or invariants. The goal is to avoid duplicated behavior and accidental contract changes, not to minimize function count.

Source: General F# and code-review guidance from practice; not a rule attributed to the books.

### FUN-17 — Prefer passing data over passing functions ("dependency rejection")
**Severity: medium**
Injecting a function (FUN-06) makes code testable, but the business function can still call something impure through it. Where practical, go one step further: load what the decision needs first, pass that **data** to a pure function, and perform the effects afterwards with what it returns. Even side outputs such as log messages can be returned rather than emitted.
```fsharp
// Injected dependency: testable, but validateOrder can still do I/O
let validateOrder (loadCustomer: CustomerId -> Customer) order = ...

// Dependency rejection: pure decision on plain data
let validateOrder (customer: Customer) (order: Order) : Result<ValidatedOrder, OrderError> = ...

let processOrder order = task {
    let! customer = Db.loadCustomer order.CustomerId    // I/O
    match validateOrder customer order with             // pure
    | Ok validated -> do! Dispatch.send validated       // I/O
    | Error e -> logRejection e
}
```
The cost: the orchestrating function becomes untestable without real I/O (cover it with an integration test), and loading must be split from deciding. Use injected functions when the decision genuinely needs to call out several times or conditionally.
Source: FIA ch.15; see also ARC-01

### FUN-18 — Don't thread low-level details through business functions
**Severity: medium**
A business function that takes a connection string, an auth token or a file path only to pass it down to a callee is coupled to implementation details and harder to read. Partially apply the low-level functions once, in a single wire-up (composition root / bootstrapper), so business functions only see business-shaped dependencies or data.
```fsharp
// ❌ processOrder knows about SQL and tokens it never uses itself
let processOrder (connString: string) (authToken: AuthToken) order = ...

// ✅ wire-up at the edge
let createOrderWorkflow (config: AppConfig) =
    let loadCustomer = Db.loadCustomer config.ConnectionString
    let dispatch = Dispatch.send config.AuthToken
    processOrder loadCustomer dispatch
```
Keep the wire-up explicit and in one place; it marks the boundary between I/O and the core, but it is one more piece of code to maintain.
Source: FIA ch.15; DMMF ch.9

### FUN-19 — Several related functions: an interface rather than a record of functions
**Severity: low**
A single operation is best expressed as a function type (FUN-08). When a contract groups several functions, prefer an interface (implemented with an object expression where convenient) over a record whose fields are all functions: keep records for carrying data. Interfaces are also the natural choice when C# consumes the contract or when implementations are plugged in at run time.
Source: FIA ch.11

### FUN-20 — Let type inference work; annotate where it documents a boundary
**Severity: low**
Inside implementations, don't annotate what the compiler infers: annotations add noise and slow down refactoring. Do annotate where a type documents a boundary or is required: public functions of a module, domain workflow types (DMMF writes these signatures first, see FUN-01), parameters needed for member or overload resolution, and places where an inferred type would be surprising.
**Arbitration**: FIA advises annotating only when needed; DMMF relies on explicit signatures as design documentation. Both are kept: inference inside, explicit types on the domain's public surface.
Source: FIA ch.3, ch.5; DMMF ch.7

### FUN-21 — Use nested scopes to limit where intermediate values live
**Severity: low**
If a value is only needed to compute another one, define it inside that value's block. The reader then knows immediately it is not used anywhere else.
```fsharp
let greeting =
    let fullName =
        let first = customer.FirstName
        let last = customer.LastName
        $"{first} {last}"
    $"Hello, {fullName}"
```
Don't nest so deeply that it hurts readability; extracting a small function is the alternative.
Source: FIA ch.3

### FUN-22 — Don't abstract a dependency that has no reason to vary
**Severity: medium**
Higher-order functions are so easy to introduce that it is tempting to parameterize everything, and you can "abstract your way into a dead end". Plain procedural composition of pure functions (call `greet`, then `formatBalance`, then print) is simple to read and fine when the dependency is unlikely to change. Introduce a function parameter or interface when there is a concrete need: a second implementation, a test that requires it, or a real boundary.
Source: FIA ch.15

### FUN-23 — Advanced language features with caution
**Severity: low**
Statically resolved type parameters (SRTP), heavy use of `inline`, reflection and quotations are powerful but rarely needed in application code, and they make code harder for the team to read. Use them when the payoff is clear (e.g. a small, well-tested generic utility), not by default.
Source: FIA ch.16

