# Vera — Design Philosophy

> **Status: WIP.** Intended direction, not current syntax. See [Language](language.md) for what
> exists today.

## Goals

- Practical JVM language with access to the Java ecosystem.
- Expressive without heavy notation.
- Explicit mutation and side effects.
- Static checks without excessive annotation.
- Small enough to understand as a whole.
- Compiler correctness enforced by architecture.
- Reliability - aim for "if it compiles, it runs": language-level failures are prevented statically
  or represented explicitly in types.

## Non-goals

- A Java replacement with different syntax.
- A purely functional language.
- A research language built around one advanced type-system feature.
- A framework for speculative abstraction.

## Principles

- **Simplicity** — every feature must justify its existence and fit the language model.
- **Explicitness** — prefer clear rules over implicit conversions, hidden dependencies, or magic.
- **Functional foundations** — support immutability, composition, and explicit effects without
  ceremony.
- **Composition over inheritance** — classes, traits, and composition instead of inheritance hierarchies.
- **JVM as a first-class target** — keep JVM type distinctions and execution constraints meaningful.
- **Correctness through architecture** — make invalid intermediate states hard to construct; verify
  before emission.
- **Totality over traps** — prefer total operations; when an operation can fail, make the failure
  explicit in the type.
- **Transparency** — make state changes, effects, and failure modes visible from the source.
- **One form per case** — a full form that always works, and a short form for the simple case. Where
  the short form fits, the full form is an error whose hint gives the short one, so each case has
  exactly one spelling (`count += 1`, not `count = count + 1`).
- **Checks help, not annoy** — the compiler checks what the programmer did not say. An explicit
  opt-out such as `_ = result` is accepted without further questions. Strictness that gets in the way
  while code is being written belongs to a lenient checker for that phase, not to weaker rules in the
  compiler; a rule that can be loosened later without breaking programs starts strict.

## Long-term direction

| Area      | Direction                                                                           | Status                                       |
|-----------|-------------------------------------------------------------------------------------|----------------------------------------------|
| Variables | `val` immutable, `mut val` rebindable; updates by rebinding, `+=`, path assignment, and the `mut` marker | `val`, `mut val`, and `=` implemented; parameters are immutable |
| Types     | Keep JVM primitives distinct; no generic numeric abstraction                        | Primitives and class types                   |
| Classes   | `record` for public data, `class` for private state changed through its methods; `with` builds new versions | Fields, access, methods, and `Eq`/`Display` traits work; records and updates do not |
| Traits    | Shared behavior and composition without inheritance                                 | Required methods, trait-typed values, dynamic dispatch, closed traits with `match`, and `Eq`/`Display` work; default methods do not |
| Functions | Pure by default; side effects declared as capabilities                              | `fn` exists; effects do not                  |
| Effects   | Explicit capabilities such as `Print`                                               | Not implemented                              |
| Services  | Separate abstraction for external interaction; the only place with `mut val` fields | Not implemented                              |
| Errors    | Errors as values instead of exception-driven control flow                           | Not implemented                              |
| Other     | Additional unary operators, Java interop, entry points                              | Not implemented                              |

Open design questions include effect syntax, the exact relationship between services and
capabilities, and how much of the type system can stay simple.

## Value-object direction (decided)

Status: designed in [`mutation-design.md`](mutation-design.md), not implemented. Class declarations,
object construction, field access, read-only instance methods, and the `Eq`/`Display` traits work.

- Objects have value semantics, not reference identity. Values never change; there is no shared
  mutable state between them.
- There is no `mut fn` and no mutable field in a class or record. A method that "changes" its object
  returns a new version, and the previous version remains valid and unchanged.
- A name changes only by rebinding a `mut val`, and every change is visible on its line:
  `mut account.deposit(10)` means `account = account.deposit(10)`. There is no implicit write-back.
- `record` is public data with automatic `Eq`, `Display`, and `hashCode`; `class` keeps its members
  private unless `public` and changes only through its own methods.
- `with` builds a changed version of nested data in one step, checked once; path assignment
  (`point.x = 3`) and compound assignment (`count += 1`) are its short forms.
- A method that produces a result together with a new version returns a named record:
  `val roll = mut rng.next()` keeps the new version and yields the result.
- Every non-`None` result is used or discarded with `_ = ...`, and a local or new value that is never
  read is an error, so a forgotten new version cannot compile.
- Services are the only place with `mut val` fields; they hold long-lived state such as caches and
  stateful test fakes.
- Collections are persistent immutable values. Copy-on-write and structural sharing are
  implementation techniques, not observable semantics.
- No reference identity, null, or cyclic construction initially.
- Inheritance is a non-goal, not a later feature. Composition uses classes and traits instead.
- No ownership, borrowing, lifetimes, or move semantics.
- If an update fails, the caller's old value remains untouched.
- Value semantics make shallow copies and structural sharing the default; in-place mutation is
  only an optimization when the compiler can prove the old version is unobservable.
- Runtime reliability still requires total operations and explicit failure values. Immutability
  prevents aliasing errors, not division by zero, bounds errors, or external failures.

Open questions:

- Which collection representations to use first.
- Whether hashing is required for objects used as collection keys.
- Whether Vera needs a universal `Any` top type, and how it would relate to traits, `Eq` and
  `Display`, primitive boxing, and Java interop.
- How Java interop exposes mutable or throwing APIs.
- Whether a lambda may use an outer `mut val` (see [`mutation-design.md`](mutation-design.md) §7).

## Compiler pipeline

```text
Source → lexer → parser → AST → structured JVM IR → flat instruction IR → emitter → .class
```

- **Parser** — hand-written recursive descent; produces an AST and handles syntax only.
- **AST** — source-level structure, independent of JVM details.
- **Structured IR** — resolved expressions/statements; no labels, jumps, or local slots.
- **Instruction IR** — owns control flow, local slots, comparison materialization, short-circuit
  flow, and stack verification.
- **Emitter** — translates verified flat instructions using the Java ClassFile API; performs no
  semantic analysis or repair.

Modules follow the pipeline. Dependencies should point forward and avoid leaking implementation
details into lower-level modules.

## Constraints

- Keep the language independent of the file system: there is no file scope, and files or directories
  never determine visibility, closedness, or meaning. Such boundaries come from modules.
- Keep the AST independent of the JVM.
- Resolve language constructs before the emitter.
- Keep structured IR and instruction IR focused on their own concerns.
- Verify before emission; invalid IR must not reach the emitter.
- Preserve JVM type distinctions.
- Avoid hidden behavior.
- Reject invalid programs as early as possible.
- Do not prematurely generalize for hypothetical features.

## Contributor guidance

Before adding a feature, ask:

- Does it fit the language philosophy?
- Does it introduce implicit behavior?
- Which compiler stage owns it?
- Can correctness be enforced earlier?
- Can it be expressed with existing concepts?

Do not copy a feature just because another language has it. If a design decision is unclear,
surface the ambiguity and compare alternatives instead of silently choosing one.
