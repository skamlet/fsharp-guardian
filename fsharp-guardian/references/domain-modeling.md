# Domain Modeling with Types

Sources: DMMF = *Domain Modeling Made Functional* (Scott Wlaschin, 2018); SF = *Stylish F#* (Kit Eason, 2018); FIA = *F# in Action* (Isaac Abraham, 2024).
Rules are paraphrased; examples are original.

---

### DOM-01 — Name types after the business vocabulary
**Severity: medium**
Domain types and functions use the words domain experts use (the "ubiquitous language"), not technical names (`Manager`, `Handler`, `Helper`, `Data`, `Info`).
**Why**: a non-developer should be able to read the code, and it should mirror the shared model without translation.
```fsharp
// ❌
type OrderManager = ...
type OrderData = { Str1: string; Num: int }
// ✅
type PlaceOrder = UnvalidatedOrder -> Result<OrderPlaced, PlaceOrderError>
```
Source: DMMF ch.1, ch.5

### DOM-02 — Avoid primitive obsession: one "simple type" per concept
**Severity: high**
An identifier, a code, a quantity or an email address is not a plain `string`/`int`. Wrap it in a single-case union.
**Why**: you can't pass a `CustomerId` where an `OrderId` is expected, and the signature documents meaning.
```fsharp
// ❌
let findCustomer (id: int) (email: string) = ...
// ✅
type CustomerId = CustomerId of int
type EmailAddress = private EmailAddress of string
```
Source: DMMF ch.4–5; SF ch.2; FIA ch.8

### DOM-03 — Private constructor + smart constructor for constrained types
**Severity: high**
When a simple type has a validity rule (format, range), make the case private and expose a `create` function returning `Result` (or `option`), plus a `value` function to read it. Put the type and its functions in a module with the same name.
**Why**: values are valid by construction, so nothing downstream has to re-validate.
```fsharp
type UnitQuantity = private UnitQuantity of int

module UnitQuantity =
    let create qty =
        if qty < 1 then Error "UnitQuantity must be >= 1"
        elif qty > 1000 then Error "UnitQuantity must be <= 1000"
        else Ok (UnitQuantity qty)

    let value (UnitQuantity qty) = qty
```
**Nuance (SF)**: if the private constructor causes more trouble than it solves (serialization, tests, needing to pattern match on it), making it public again is acceptable. Report this as a suggestion, not an error. Outside such invariants, don't hide data out of habit: immutable data rarely needs encapsulation (FIA ch.4, ch.14).
Source: DMMF ch.6; SF ch.2; FIA ch.14 (validation tested once, in `create`; functions taking the validated type need no tests for invalid input)

### DOM-04 — Make illegal states unrepresentable
**Severity: high**
If a business rule says "A or B but not both" or "at least one of the two", model it with a union, not with optional fields or booleans.
**Why**: invalid combinations don't compile. These are "compile-time unit tests".
```fsharp
// ❌ nothing prevents { Email = None; Postal = None }
type Contact = { Name: string; Email: EmailAddress option; Postal: PostalAddress option }

// ✅
type ContactInfo =
    | EmailOnly of EmailAddress
    | PostalOnly of PostalAddress
    | EmailAndPostal of EmailAddress * PostalAddress

type Contact = { Name: PersonalName; ContactInfo: ContactInfo }
```
Source: DMMF ch.6; FIA ch.8

### DOM-05 — A distinct type for a "verified" value
**Severity: medium**
When data changes status (verified email, validated address), create a distinct type (`VerifiedEmailAddress`) that only the responsible service can construct (private constructor). Functions that require that status take that type as a parameter.
Source: DMMF ch.6

### DOM-06 — Model lifecycles as state machines
**Severity: high**
A document that goes through stages (unvalidated → validated → priced) gets one type per state, combined in a union when needed. Avoid a single record with `IsValidated`/`IsPriced` flags and fields that are only optional depending on state.
**Why**: each state carries only its own data, and transitions are functions `StateA -> StateB`.
```fsharp
type UnvalidatedOrder = { OrderId: string; Lines: UnvalidatedLine list }
type ValidatedOrder   = { OrderId: OrderId; Lines: ValidatedLine list }
type PricedOrder      = { OrderId: OrderId; Lines: PricedLine list; AmountToBill: BillingAmount }

type Order =
    | Unvalidated of UnvalidatedOrder
    | Validated of ValidatedOrder
    | Priced of PricedOrder
```
Source: DMMF ch.7

### DOM-07 — Non-empty collections when the rule requires it
**Severity: medium**
For "an order has at least one line", use a `NonEmptyList` type (a record `{ First: 'a; Rest: 'a list }` or a library type) instead of a list plus a runtime check.
Source: DMMF ch.6

### DOM-08 — Value objects vs entities: choose equality deliberately
**Severity: medium**
- Value object (address, amount): the default structural equality of records/unions is what you want.
- Entity (order, customer): identity comes from an ID. Use either custom equality on the ID, or `[<NoEquality; NoComparison>]` to force explicit ID comparison.
```fsharp
[<NoEquality; NoComparison>]
type Customer = { CustomerId: CustomerId; Name: PersonalName }
// compare with c1.CustomerId = c2.CustomerId
```
Source: DMMF ch.5

### DOM-09 — Entities are immutable; a "change" returns a new value
**Severity: medium**
A function that "changes" an entity takes the old value and returns the new one (`{ x with ... }`), so the signature makes the change visible.
Source: DMMF ch.5; SF ch.7

### DOM-10 — Aggregates are consistency and write boundaries
**Severity: low (design)**
Invariants that span several objects (order total = sum of lines) are maintained by the aggregate root. Update only one aggregate per transaction. Between aggregates or contexts, aim for eventual consistency (messages/events). Aggregates refer to each other by ID, not by holding the whole object.
Source: DMMF ch.5–6

### DOM-11 — Units of measure for physical or monetary quantities
**Severity: low**
Use `[<Measure>]` when numbers of the same primitive type represent different units (kg, m, €), so the compiler rejects mixing them.
Source: DMMF ch.6; SF ch.2

### DOM-12 — Types are documentation: don't be afraid of them, but calibrate
**Severity: low**
Many small types are normal and desirable in a rich domain. Still, match the granularity to real needs: if a type adds neither a constraint nor clarity, don't add it. Only flag excess when it hurts readability.
Source: DMMF ch.7

### DOM-13 — Model workflow inputs as commands
**Severity: low**
A workflow receives a command (`PlaceOrder`) carrying the data plus metadata (timestamp, user). A generic `Command<'data>` avoids duplication.
Source: DMMF ch.7

### DOM-14 — Workflow outputs are events
**Severity: low**
A workflow returns the list of events it produced (`OrderPlaced`, `AcknowledgmentSent`…), combined in a common union ("lifting" to a common type) so they can be published together.
Source: DMMF ch.7, ch.9
