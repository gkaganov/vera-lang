# Vera Roadmap

This file tracks planned work. It is the single source of truth for actionable TODOs; the language
guide describes current capability, not upcoming work.

Use one entry per item, with its status, affected area, and acceptance criteria. Remove an item once
it is implemented and covered by tests.

## Important basic features

Reasonable short- and mid-term goals that make ordinary programs correct and complete.

### Closed traits, trait cases, and structural interfaces

- Status: implementation steps 1–6 done, and `match` on `Bool` (decision 9). Remaining: the items
  under *Remaining* below.
- Area: parser, AST, lowering, emitter.
- Model:
  - `trait` is closed: only classes in its module can join it. Traits compile to sealed interfaces
    and can be matched. Open contracts are structural `interface`s (decision 10). There is no
    separate `enum` construct.
  - A trait takes one of two forms, never both. Separate form: the trait declares only
    requirements (method signatures and fields), and classes join it with `has`. Block form: the
    trait lists its own cases, which no other class can join.
  - A class has at most one owner (the block that declares it) and can join any number of traits
    with `has`, including other closed traits.
  - Inside a block, a case is `Name [has Traits] [{ val fields and fn methods }]`, without
    `class`; cases are separated by commas or newlines (`trait Color { Red, Green, Blue }`). A case
    without a body in a trait that requires methods or fields is an error. A class without fields,
    nested or not, is a singleton written by name.
  - Nested cases compile to nested JVM classes (`Color$Red`), seen from Java as `Color.Red`.
- Decisions:
  1. Constructing a case is always qualified: `Color.Red`, `Shape.Circle(2)`. An
     explicit import shorthand (`import Color.{Red, Green}`) may come with modules.
  2. Cases use the body-optional form above; no `class` keyword inside a block.
  3. Sibling cases are qualified even inside their own block (`Tree.Leaf`). The only unqualified
     form is a pattern in a `match` on the owning trait, which can only name that trait's cases.
     In a `match` on any other trait, owned cases are written qualified (`Color.Red`).
  4. `Display` prints nested cases qualified (`Color.Red`, `Shape.Circle(radius: 2)`); separately
     declared classes print their plain name.
  5. "Closed" means the same module: classes in the trait's module may join it, and every `match`
     sees the full case list, including in other modules. Vera has no file scope, so files never
     bound closedness; until modules exist, a program is one module.
  6. A top-level class may share a name with a nested case (`Leaf` and `Tree.Leaf`): nested names
     are always qualified, so they never meet. An import that would bring them together is a
     shadowing error.
  7. Deferred to the generics design: the type of a field-less case of a generic trait
     (`Tree.Leaf` in `trait Tree<T> { Node { val value: T }, Leaf }`). It needs either a bottom type
     (`Never`) with covariance, or typing from context. Owned cases share their owner's type
     parameters. An optional value is `T or None` (see union types), not a generic `Option` trait.
  8. Trait requirements: `trait Shape requires Display, Eq` means every member of `Shape` has
     those traits, so a `Shape` value can be printed, compared, or used where a required trait is
     expected. This is interface inheritance only: traits carry no storage or code. In the separate
     form, a joining class lists the required traits explicitly
     (`class Circle has Shape, Display, Eq`), and a missing one is an error naming it; block-form
     cases get them automatically. Requirements may not form a cycle: traits that require each
     other would have the same members, so they should be one trait.
  9. `Bool` is a built-in closed trait in block form, `trait Bool { True, False }`, whose cases are
     imported by default so they stay written `True` and `False`; a `match` on a `Bool` covers
     `True` and `False`. It stays a JVM `boolean`. `None` is a built-in field-less class, so its
     single value is written `None`.
  10. Open contracts are structural `interface`s instead of `open trait`. An interface is open: any
      class with matching members fits it, without declaring anything; parameter names are part of
      a member's signature, so `fn scale(by: Int)` does not fit `fn scale(factor: Int)`. Interfaces
      cannot be matched and have no block form. They compile to plain JVM interfaces: the compiler
      adds `implements` to every fitting class in the program, and Java classes implement them
      explicitly. Classes compiled separately (later modules) will need adapters.
  11. A class may state conformance explicitly with `implements` (`class User has Shape implements
      Named`), which checks the fit at the class declaration. `has` is only for traits and
      `implements` only for interfaces; using the wrong one is an error with a hint.
  12. Traits and interfaces may require fields as well as methods (`val timestamp: Int`). A
      required field is a requirement, not storage: each member class declares the field itself, so
      nothing is inherited. On a trait- or interface-typed value the field can be read
      (`event.timestamp`), compiled to an accessor method on the JVM interface. Block-form cases
      declare required fields in their bodies, so a trait with required fields has no body-less
      cases.
  13. A `match` on an interface-typed value is not possible: an interface is open, so its cases can
      never all be known, and Vera's `match` has no catch-all arm. Code that receives an interface
      uses its members instead.
- Implementation steps:
  1. Every trait closed (drop `sealed`), and `match` on any trait. Done.
  2. Field-less classes as singletons, with `None` as one of them. Done.
  3. Block-form cases: qualified names, nested JVM classes, unqualified patterns, qualified
     `Display`. Done.
  4. Trait requirements, including `equals(Object)` so `==` works on trait-typed values, and a
     matching `hashCode` for Java collections. Done.
  5. Required fields in traits. Done.
  6. Structural `interface`s with `implements`. Done. Traits whose values fit an interface extend
     it; traits and interfaces cannot require each other.
- Remaining:
  - Generic singletons (decision 7) and sugar against long trait lists.
  - Adapters for classes compiled separately, once there are modules (decision 10).
- Acceptance: a non-exhaustive `match` is rejected and names the missing cases; interfaces cannot
  be matched; a block-form trait cannot be joined with `has`; field-less classes are singletons; a
  class with an interface's members is accepted where the interface is expected.

### Object mutation

- Status: designed in [`mutation-design.md`](mutation-design.md) (decided 2026-12-10); implementation
  not started.
- Area: parser, AST, structured IR, lowering, flat IR, emitter.
- Model: values never change; there is no `mut fn` and no mutable field in a class or record. `record`
  is public data, `class` private state changed through its methods. `with` builds changed versions;
  path assignment, compound assignment, and the `mut` marker (`mut account.deposit(10)`) are its short
  forms. Every non-`None` result is used or discarded with `_ =`, and unused locals and unread values
  are errors. Default values for parameters and header fields. Services are the only place with
  `mut val` fields.
- Implementation steps (design §8), each with tests, guide updates, and error coverage:
  1. Header syntax: today's body fields move into the header, with no other change.
  2. Records and visibility: `record`, `public`, private by default, body fields with initializers.
  3. The discard rule, including `main` returning `None` or an `Int` exit code.
  4. `with`.
  5. Short forms: path assignment, compound assignment, the `mut` marker, and the one-form errors.
  6. `match`: narrowing, trait cases as records, arms without braces, renames as `w = width`.
  7. Named returns: the `mut` form that yields the rest, unpacking that names every field.
  8. Unused locals and unread values.
  9. Default values.
- Replaces: the reserved `x = { ... }` update block, whose parser rejection gets a hint for `with`;
  and the planned `mut fn`, which the `mut val` field error (`MutableFieldNotSupported`) and the
  language guide still mention. Step 2 points that error to services.
- Deferred to other designs (design §7): lambdas and `mut val`; `with` changing a type argument; how
  a named-return record inside a union is consumed; discarding a call without effects; ignorable Java
  results.
- Acceptance: as listed in design §8. A method returns a changed version and the caller keeps it with
  `mut account.deposit(10)`; nested and multi-field updates are atomic and checked once; a class's
  fields cannot be set from outside; every hint of design §3.6 and §3.9 has a test;
  `val roll = mut rng.next()` works and `val (top) = stack.pop()` is an error; a lost new version of
  a parameter is an error; `fn main(): Int` sets the exit code.

### Proven facts

- Status: direction decided; design not started.
- Area: type system, lowering, and emitter.
- Model: the compiler proves facts about values from checks, constructors, and assertions, and an
  operation that needs a fact is accepted only where the fact is proven. Values are immutable, so a
  proven fact cannot be broken by another thread or a later change. One mechanism covers:
  - `Int` ranges: an `Int` may only hold legal values. Types carry the range of values they can hold,
    and every arithmetic result must be proven, or explicitly asserted, to stay in range at compile
    time. Overflow does not wrap silently; until this exists, overflow is left untested so no test
    pins the current wrapping behavior.
  - Division and modulo by zero: undecided; likely a divisor proven non-zero.
  - Map keys: `map.get(key)` returns the value type, not `V or None`, and is allowed only where the key
    is proven present, for example inside `if map.has(key) { ... }`, like a Kotlin smart cast. This
    also keeps lookups clear of the `T or None` flattening (see union types).
  - List bounds: indexing needs an index proven in range.
- Rules to design:
  - A rebinding (`mut val`) ends the facts about that variable. Keys and indexes must be stable: a
    literal or a `val`, not a call.
  - Facts known at construction: a map built with literal keys may carry them in its type, so `get`
    needs no check.
  - A single-lookup form for check-and-get, so `has` followed by `get` does not search twice.
  - An explicit assertion that states a fact the compiler cannot prove and fails at run time when it
    is wrong, so the Java behavior is available but always chosen on purpose.
- Depends on: generics and persistent collections for map keys and list bounds; `Int` ranges can come
  first.
- Acceptance: `Int` ranges, division and modulo by zero, map keys, and list bounds are designed,
  documented, and tested on one shared mechanism of proofs and assertions.

### Open language decisions

- Overloading: decide whether top-level functions and object methods support overloading, then
  document and test the result. Default values ([`mutation-design.md`](mutation-design.md) §3.3) cover
  its main use in Java.
- Union types (`A or B`): decided that a union may join any types (`type Input = Int or String`). A
  union is a type expression, never a new type; closed traits stay the way to declare cases that
  belong together, and unions join types defined separately. Decided rules:
  - Unions are declared, never inferred: `if c { 1 } else { "a" }` stays a branch mismatch unless a
    union is expected there.
  - An optional value is `T or None`, and an error as a value is `Int or ParseError`, which may replace
    a `Result` type.
  - `None` means both "no result" and "absent", so `T or None` flattens when `T` is itself `None`, as
    Java's `null` does in `Map.get`; an API that must tell the two apart returns a closed trait, and map
    lookups avoid it through proven facts.
  - A member another covers is folded in (`Shape or Circle` is `Shape`). A `match` on a union needs
    members it can tell apart at run time: overlapping interfaces cannot be matched, and a type
    parameter only where the other members cannot be it (settled with generics).
  - A union written inline more than once gets a hint to name it with `type`.

  To decide: how a union is consumed (narrowing with `if value is Int`, and `match` arms on built-in
  types such as `Int(n) ->` and `None ->`), including a named-return record as a member
  (`(rest: Input, value: Int) or ParseError`) and what the `mut` form does on such a result; which
  members are usable without narrowing; what `==`, `print`, and templates do on one; whether an `if` without `else` produces `T or None` where one is
  expected; and the JVM representation (an `Object` slot with `instanceof` checks; `Int` and `Bool`
  boxed, as Kotlin's `Int?` is). Until then, an `if` without `else` whose value is used must have a
  `None` branch, so adding unions later changes no existing program.
- Built-in types fitting interfaces: decided that `Int`, `String`, `Bool`, and `None` fit an interface
  through their built-in traits (`Eq`, `Display`), so they fit interfaces without members of their
  own, such as `interface Anything {}`. Such interfaces need an `Object` representation on the JVM
  with boxed values and runtime-dispatched `==` and `print` (a boxed `Boolean` must print `True`), the
  same machinery as union types, so both are built together. Until then a built-in type passed as an
  interface is rejected with "cannot fit an interface yet"; `None` does not fit early.
- Named multiple returns (`(quotient: Int, remainder: Int)`): decided that a function may return an
  unnamed record of two or more named fields, built with `return (quotient = q, remainder = r)`. One
  result is a plain type, as one argument is unnamed: a one-field record is an error with the hint
  "write `: Int`". The caller keeps the record whole (`result.quotient`) or unpacks it by name:
  `val (quotient, remainder) = divide(...)`. Unpacking only declares new names, puts a rename's new
  name on the left (`val (quotient, r = remainder) = ...`), and names every field, writing an unwanted
  one as `_ = field` ([`mutation-design.md`](mutation-design.md) §3.8). There is no positional access, a
  record is never inferred from bare values, and `type Division = (quotient: Int, remainder: Int)`
  names one. Go-style named result variables and bare `return` are not planned. Each record shape
  compiles to a generated JVM class, like a Java record, with `Eq`, `Display`, and `hashCode`. A method
  that returns a new version of its receiver and a result is called with the `mut` form:
  `val roll = mut rng.next()`. To decide: whether records may appear outside return types
  (parameters, fields), and whether two records with the same fields are the same type.
- Several patterns per `match` arm: `Circle, Rect -> 1`, as in Java (`case A, B ->`) and Kotlin. Each
  listed case counts as covered; decide whether such an arm binds no fields or only fields every
  listed case shares with the same type. Until then the parser rejects it with a hint.
- Default values: decided ([`mutation-design.md`](mutation-design.md) §3.3) that parameters and header
  fields may declare a default: any expression, evaluated at each call that leaves it out, which may
  read earlier parameters. They may stand anywhere; a single unnamed argument fills the first
  parameter; `with` never looks at them; trait and interface methods have none for now. Implemented as
  step 9 of object mutation; until then both are rejected with a hint.

## Long-term ideas and advanced features

Larger design work and features that are not required for a usable basic language.

- Persistent collections.
- String operations such as length and substring; strings are built with templates, not `+`.
- Trait default method bodies.
- Doc comments: attach `///` comments to the following declaration and render them as documentation.
- A universal `Any` top type with `java.lang.Object`-like behavior. Deferred: it requires boxing
  for primitives, `instanceof`/`checkcast`, `invokeinterface`, and a heterogeneous `equals`.
  `Any` is deliberately not a root trait yet, so `Eq` and `Display` stay opt-in.
- Effects, capabilities, services, and errors-as-values. Services are the only place with `mut val`
  fields, and a stateful test fake is a service ([`mutation-design.md`](mutation-design.md) §3.10).
  With effects, decide whether discarding a call without effects is an error.
- Java interop. Java results need `_ =` until an import can mark a method's result as ignorable
  (`list.add`, not `file.delete`); Java objects are kept apart from values, most naturally like
  services.
- Lambdas. Decide whether a lambda may use an outer `mut val`: not at all (Java's effectively final
  rule; recommended), read only, or read and rebind (Kotlin).
- Generics. Decide whether `with` may change a type argument (recommended: no).
- A lenient checker used while writing code, which lets the compiler's strict rules slide (unused
  locals, unread values) so that commenting out a line does not break the one above it. The compiler
  stays strict.
- `long`, `float`, `double`, and numeric conversions.
- Custom entry-point names (only `main` gets a JVM adapter).

## Non-goals

- Inheritance. Vera uses classes, traits, and composition instead of inheritance hierarchies. This is
  not planned for any future version.
