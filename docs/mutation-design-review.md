# Review of the Vera Mutation Design

Reviewed: [`mutation-design.md`](mutation-design.md) as proposed on 2026-11-28, read against
[`design-philosophy.md`](design-philosophy.md), [`language.md`](language.md),
[`roadmap.md`](roadmap.md), the End-State Syntax Plan, and the compiler sources (parser, AST,
`JvmProgramLowering`, `JvmFunctionLowering`, structured IR).

Status: review only. No other file was changed and nothing was committed.

How to read this document:

- §1 gives the verdict, overall and for each of the five points.
- §2 checks every factual claim in the proposal, and says how each was checked.
- §3 walks through the alternatives, including ones the proposal does not mention.
- §4 stress-tests the proposal with Vera code. Findings are numbered F1 to F21, each with a fix.
- §5 covers edge cases and interactions.
- §6 weighs the syntax migration. §7 answers the proposal's open questions.
- §8 lists the recommended changes by priority, and the decisions that are the author's to make.

Code blocks use the proposed syntax and are not compilable today. Several also assume features that
are planned but not designed: generics, collections, `for`, lambdas, union types, and refinements.

## 1. Verdict

### 1.1 Overall

Accept the core of the proposal: values never change, a name changes by rebinding, `copy` builds
changed versions, results are values, and nothing is dropped silently. I will call this model A, as
the proposal does. It is the right kernel for Vera, for four reasons:

1. It is the smallest design that meets the constraints in §1 of the proposal, and it is what the
   philosophy document already asked for ("no implicit write-back", "the caller accepts the new state
   by explicit rebinding").
2. It is the only model in which the JVM signature of a method is what the Vera source says. Every
   write-back model compiles to model A on the JVM anyway.
3. Every alternative with shorter call sites (Swift's `mutating`, Hylo's `&`, Kotlin's proposed
   `copy var`) can be added later as sugar that expands to `x = x.copy(...)`. The reverse is not
   possible. Choosing A first keeps every door open; choosing write-back first closes them.
4. Lean 4 is the existence proof. Its `do` blocks are model A (`let mut`, reassignment, structure
   update, no mutable objects), and a large compiler is written that way.

The proposal is not ready to implement as written. Five problems change the design, not just the
wording:

1. **Outside `copy` on a class with owned state is unsound in three ways** (F1, F2, F3 in §4.1): it
   leaves owned fields that were computed from header fields stale, it bypasses relationships the
   class maintains but cannot declare, and on the JVM it needs a constructor that lets any caller
   forge owned state. One rule change fixes all three and makes open questions 2, 3, and 4 disappear.
2. **`copy` and `match` do not meet** (F5). `copy` on a trait-typed value "gets an error suggesting
   `match`", but a `match` arm has no name for the matched object with its class type, so there is
   nothing to call `copy` on. The same gap blocks every update that can fail (F9).
3. **The showcase for named returns only works in the easy case** (F10, F11).
   `(stack, top) = stack.pop()` needs an operation that cannot fail and a caller whose variable
   happens to have the callee's field name. `pop` can fail, and callers rarely share the name.
4. **The claim that the JIT removes the allocations is half true** (§2, claim 14). I measured it on
   JDK 25: temporaries are removed, the object carried by `x = x.f()` is not. The cost is small, but
   the document should say what is true.
5. **Two statements about state are stronger than the rest of the plan allows.** §3.1 says `mut val`
   fields are out for good, but the End-State Syntax Plan's services have them. §1 says there is no
   shared mutable state, which holds for Vera values and not for services or Java objects (F16,
   F21). The two open questions in this area, test fakes and lambdas, have clear answers (F16, F17).

None of these argues for a different model. They argue for tightening this one.

### 1.2 The five points

| Point | Verdict | Main changes |
|---|---|---|
| 1. No mutable objects, no `mut fn` | Accept | Say that it applies to classes, not to the planned services. Evaluate the previous plan (`mut fn` bodies with explicit rebinding) as an alternative; it is missing from §4.1. |
| 2. Header data, owned state | Accept the syntax; change the rule | A class with owned fields has no outside `copy`. Keep initializers that read header fields, with one consistency check. Private all-fields constructor on the JVM. |
| 3. `copy(...)` | Accept with changes | Arguments are always named. Sibling paths are grouped. Narrowing in `match` arms so `copy` works on trait cases. `copy` is new argument syntax, not "no new syntax". |
| 4. Named returns | Accept with changes | New names are marked: `(stack, val top) = stack.pop()`. Dropped fields are written `field = _`. Records must be allowed inside a union return. Recommend query-plus-update with proven facts as the default idiom. |
| 5. Every non-`None` result is used | Accept; the strongest part | Define it on the static type. In statement position, every `if` and `match` branch must be `None`. Allow rebinding and discard as `match` arms. Add the hints listed in §8. |

## 2. Claim check

How each claim was checked: **web** means I fetched or searched a primary source on 2026-11-28 (links
in the appendix); **measured** means I ran it; **code** means I read the compiler or tests;
**memory** means well-known and not re-checked today.

### 2.1 Claims about other languages and the JVM

| # | Claim (section) | Verdict | Evidence |
|---|---|---|---|
| 1 | In Kotlin, `class A(x: Int)` makes `x` a constructor parameter and not a property (§3.2) | Correct | memory |
| 2 | Kotlin's `data class` leaves body properties out of `equals` and `toString` (§3.2) | Correct | web: Kotlin docs, *Data classes*. Also out of `hashCode`, `copy`, and `componentN`. |
| 3 | Kotlin's `copy` re-runs body initializers (§6) | Correct | web: `copy` calls the primary constructor, so property initializers and `init` blocks run again. |
| 4 | Header versus body is "the line Kotlin's primary constructor and Java's records already draw" (§4.3) | Misleading | Kotlin's line separates data from non-data: body properties are outside equality and `copy`. Java records forbid instance fields outside the header. Neither has body state that is part of the value and survives `copy`. Vera's owned field is a new concept in Kotlin's syntax, which makes it a false friend unless errors catch the habits (F1). |
| 5 | `x with { ... }` is "Java's planned word"; "Java's version runs statements" (§4.2) | Half right | web: JEP 468 runs a block of statements that assign to locals named after the components, then calls the canonical constructor, so validation runs again. But it has been a Candidate since early 2024, was never targeted to a release, and Amber's notes call it on hold. "Proposed" is accurate; "planned" is not. (The JEP page refused my fetch; this is from search results of the page, the mailing list, and a secondary article.) |
| 6 | Rust guards discarded results opt-in with `#[must_use]` (§3.6, §4.4) | Correct | memory. It is a warn-by-default lint, on types and functions; `Result` carries it; `let _ = expr;` discards. |
| 7 | Swift guards them with warnings (§4.4) | Correct | memory (SE-0047). Every unused non-`Void` result warns unless the function is `@discardableResult`; `_ = expr` discards. |
| 8 | Swift's law of exclusivity exists for overlapping `inout` access (§4.1) | Correct, but overstated for Vera | memory (SE-0176). Swift needs run-time enforcement because of class instances, globals, and escaping closures. Hylo, which like Vera has no references, rejects overlap statically: `offset_inout(&v, by: v)` is a compile error (web: Hylo language tour). For Vera the rule would be a static path check, not Swift's machinery. |
| 9 | A captured `mut val` becomes a shared cell; "Swift forbids it for escaping closures" (§4.1) | Inaccurate | web, except where noted. Swift forbids escaping closures from capturing `inout` parameters (SE-0035) and a `mutating` method's `self` (memory). A local `var` may be captured and mutated by an escaping closure; Swift boxes it on the heap. Swift 6 rejects reading or mutating a captured `var` in a `@Sendable` closure. The underlying point stands. |
| 10 | Model B is "Swift `mutating`, Hylo"; model C's cost is "noise on very common calls" (§4.1) | Wrong placement | web. Hylo is model C: mutation is marked at the call site, `&y.offset_inout(by: v)` and `offset_inout(&v, by: d)`. The language most focused on mutable value semantics chose the marker on purpose. C deserves a fairer hearing (§3.2). |
| 11 | "B costs no more at run time than A; both allocate a new object per update" (§4.1) | Correct on the JVM | On a reference-counted backend B guarantees in-place updates of a unique `mut val`; A gets them dynamically. |
| 12 | Lean 4 and Koka update in place when a value has one reference; `x = x.f(...)` is the pattern (§5) | Correct, with a caveat | web for Koka (the FP² paper); memory for Lean. The reuse is dynamic, so one extra reference silently turns an in-place update into a copy. Koka has a `fip` annotation that makes "runs in place" a compile-time check. |
| 13 | Persistent structures are needed on the JVM (§5) | Correct | memory |
| 14 | Small classes are "often optimized away by the JIT's escape analysis" (§6) | Half right | measured, below. |
| 15 | Java sees immutable classes, as records and data classes look (§5) | Correct | memory |
| 16 | Go's classic bug is the ignored error (§3.6) | Correct | memory |

Measurement for claim 14. OpenJDK 25.0.4.1, C2, default flags (`ReduceAllocationMerges` is on), 20
million iterations after warm-up, allocation read from `ThreadMXBean.getThreadAllocatedBytes`. The
classes are what Vera would emit: final fields and methods that return new instances. The program is
in the appendix.

| Pattern | Escape analysis on | Escape analysis off |
|---|---|---|
| `counter = counter.increment()` in a loop | 16 bytes, 1.3 to 2.1 ns per update | 16 bytes, 1.2 to 2.1 ns |
| Three-level nested copy carried by a loop | 72 bytes, 5.4 to 11.0 ns | 72 bytes, 5.4 to 11.8 ns |
| Temporaries inside one expression | 0 bytes, 0.2 ns | 72 bytes, 5.1 to 8.6 ns |
| `(rng, value) = rng.next()` in a loop | 12 bytes, 1.0 to 1.8 ns | 48 bytes, 3.4 to 5.9 ns |
| Conditional rebinding in a loop | 12 bytes, 1.1 to 2.0 ns | 12 bytes, 1.1 to 1.4 ns |

I ran it twice. The byte counts were identical. The times differed by up to a factor of two between
the runs, so the table gives both.

What this shows:

- C2 removes objects that live and die inside one iteration, including the record of a named
  return.
- C2 does not remove the object a loop carries from one iteration to the next (rows 1, 2, and 5),
  which is exactly the `x = x.f(...)` pattern of model A.
- In the fourth row the result record is removed completely. The 12 bytes that remain are half of
  one 24-byte `Rng` per iteration, so C2 removes some of the carried objects there. I did not
  investigate why.
- The cost is small: 16 to 24 bytes and one to two nanoseconds per update of a small object, in the
  young generation.

The proposal should say this instead: temporaries and result records are usually free, a rebinding
allocates one small object, and that is cheap. Value classes (JEP 401) are the long-term answer:
every Vera class already meets their rules (final fields, no identity). JEP 401 is reported as
integrated for JDK 28 as a preview (web: secondary sources; I did not confirm it on the JEP page),
and Vera emits Java 25 class files today.

### 2.2 Precedents the proposal misses

These would strengthen §4.4 and §7:

- **Zig makes every unused non-`void` value a compile error**, and the discard is spelled `_ = expr`
  (web: the compiler reports the ignored value with the note "all non-void values must be used").
  This is the proposal's rule and spelling exactly. F# warns on every non-`unit` statement (discard
  with `ignore`), and OCaml does with a warning that `-strict-sequence` turns into an error
  (memory). The rule is not new; it is the norm in expression-oriented languages.
- **Kotlin now has an unused return value checker** (web: Kotlin docs; experimental, off by default,
  introduced with 2.3). In `full` mode it reports every unused non-`Unit` result. Its explicit
  discard is `val _ = computeValue()`. Java 22 has `var _ = f();` (memory, JEP 456). This matters for
  open question 9: the target audience's own spelling is the declaration form.
- **Kotlin had to close the `copy` hole.** A data class with a private constructor used to get a
  public `copy`, which let anyone bypass the class's factory. Since 2.0.20 Kotlin has been migrating
  `copy` to the constructor's visibility (web: `@ConsistentCopyVisibility`). The lesson for point 2:
  a public `copy` on a class that controls its values is a hole, and Kotlin fixed it per class, not
  per field.
- **Kotlin's design notes on value classes** (web: KEEP *Design Notes on Kotlin Value Classes*, under
  consideration) propose `copy var` properties and `copy fun` methods: `state.lastUpdate = now()` on a
  `var` is sugar for `state = state.copy(...)`, with no call-site marker. That is write-back syntax
  on model A semantics, and it is the future a Kotlin engineer may come to expect.
- **Kotlin's name-based destructuring** (web: Kotlin docs, experimental) writes `val` inside the
  parentheses: `(val mail = email, val name = username) = user`. C# 10 allows mixing rebinding and
  declaring in one deconstruction, as in `(city, var population) = Query()` (web: Microsoft docs).
  Both bear on open question 1.

### 2.3 Claims about Vera itself

| # | Claim (section) | Verdict | Evidence |
|---|---|---|---|
| 17 | `x.copy(...)` is "no new syntax: a method call with named arguments" (§4.2) | Not quite | code. `parseArgument` accepts `IDENT "=" expression` with one token of lookahead. `z.a = n2` needs `path "=" expression`. Because `copy` is not a keyword, the parser must accept a path-named argument in every call and lowering must reject it outside `copy`. Small, but it is new grammar. |
| 18 | "No generated Java method is needed" for `copy` (§3.3) | Wrong once owned fields exist | code. Classes are emitted without a package, with one public constructor that takes every field. An inlined outside `copy` must pass the old owned values to a constructor, so that constructor must be callable from every call site, which lets Java, and any Vera lowering bug, forge owned state. See F3. |
| 19 | `account.copy("Bea")`: "one header field: unnamed" (§3.2) | Contradicts §3.3 | Rule 2 of §3.3 says the unnamed form is for "a class with exactly one field". `Account` has two. And `copy(balance = balance + amount)` in the same example names its single argument. See F4. |
| 20 | An outside `copy` meets invariants on "owned fields whose values the caller cannot see" (§5) | Contradicts §3.2 | §3.2 says every field is readable from anywhere. The caller can see owned values; it cannot set them. |
| 21 | "`mut val` fields are not part of the language"; the rejection "becomes permanent" (§3.1) | Contradicts the End-State Plan | The plan's services are "a service with `mut val` fields". The statement is true for classes only. See F16. |
| 22 | "There is no shared mutable state" (§1) | True for Vera values only | The plan's services change in place, and any Java object passed into Vera has identity and may be mutable. See F21. |
| 23 | Leaving a field out of an unpacking "is explicit enough that no `_` is needed" (§3.5) | Disagree | `val (top) = stack.pop()` drops the new stack, which is the exact bug point 5 exists to catch. See F12. |
| 24 | Two lexical tests rely on a value statement compiling (§6) | Correct | code: `LexicalTests`, "a leading minus starts a new statement" and "a leading not starts a new statement". |
| 25 | Evaluating all arguments first "makes the update atomic" (§3.3) | Correct | It follows from call semantics. It needs one addition: sibling paths under one prefix must build the nested object once (F6). |
| 26 | An object "is never observed half built" (§3.2) | Correct | Given that initializers read only header fields and earlier owned fields. Calls to top-level functions must still be allowed (`val cells: List<Cell> = emptyBoard(size)`); they cannot see the object. |
| 27 | Feasibility of inline lowering (§3.3) | Correct | code. `JvmLet` already evaluates a value into a compiler temporary, and `JvmObjectConstruction` and `JvmGetField` do the rest. No new IR node is needed. |
| 28 | Explicit discard is "independent of everything else" (§8) | Correct | code. `_` already lexes as an identifier, so `_ = f()` parses as a rebinding today and fails in lowering with "variable _ is not defined". The check belongs in `lowerStatementNode`. |

## 3. Alternatives

The proposal's §4.1 compares six models. This section goes deeper on the ones that matter and adds
the ones it misses. For each: what it would look like in Vera, what it buys, what it costs, and
whether it fits Vera better or worse than the proposal.

### 3.1 Swift: `mutating` methods and `inout` (model B)

```vera
class Counter(val count: Int) {
    mut fn increment() { count = count + 1 }
}

mut val counter = Counter(0)
counter.increment()                       // writes back into `counter`
game.player.inventory.add(item)           // any depth, no path written twice
swap(&left, &right)                       // `inout` arguments
```

- For: the best call sites of any model, by a wide margin for nested state and for collections inside
  objects. A result comes back naturally (`val top = stack.pop()`).
- Against: everything in the proposal's §4.1, and two points it does not make. First, on the JVM
  `inout` has no representation; it has to become "return the new values in a record and assign them
  back", which is model A with the machinery hidden. Second, Swift's in-place efficiency comes from
  copy-on-write buffers that check their reference count; the JVM has no reference counts, so B on the
  JVM copies exactly as much as A.
- One of the proposal's arguments is weaker than it reads. Exclusivity (claim 8) is hard in Swift
  because Swift has classes with identity. Vera has none, so overlap is a static check on paths, as
  in Hylo. This is not a reason to reject B; the others are.
- Fit: worse than A as the first design. Two kinds of method, places as a new concept, a Vera
  signature that differs from the JVM one, and an aliasing surprise (`val b = a` then `a.increment()`
  leaves `b` alone) that the proposal describes well.

### 3.2 Hylo: mutation marked at the call site (model C)

```vera
mut val counter = Counter(0)
&counter.increment()                      // Hylo's spelling; `mut counter.increment()` in Vera's words
&game.player.inventory.add(item)
offset(&vector, by = delta)
```

Hylo adds two more ideas. Parameters have a passing convention (`let`, `inout`, `sink`, `set`), and
subscripts *project* a part of a value, so `&grid[row][column].increment()` updates one cell in place
without copying the grid.

- For: it answers the proposal's strongest argument against B. The aliasing surprise disappears when
  every mutating call says so. Hylo is built around mutable value semantics, and its designers chose
  the marker over Swift's silence.
- Against: all of B's machinery remains (two kinds of method, places, overlap checks, trait and
  interface methods that must agree on `mut`, a rule for `|>`), and the JVM mismatch remains.
- Fit: C is the strongest alternative, and the proposal undersells it as "noise". I still recommend A,
  for the reason in §1.1: C can be added to A later as pure sugar,
  `mut game.player.inventory.add(item)` meaning
  `game = game.copy(player.inventory = game.player.inventory.add(item))` when `add` returns its
  receiver's class. If real programs show that nested updates under A are too painful (F7, F13), this
  is the sugar to add. Keep the syntax free for it: do not give another meaning to a statement that
  starts with `mut` followed by an expression, or to `&`.

### 3.3 The previous plan: `mut fn` bodies with explicit rebinding

This is what [`design-philosophy.md`](design-philosophy.md) describes today, and the proposal replaces
it without evaluating it.

```vera
class Ball(val position: Int, val velocity: Int, val ticks: Int) {
    mut fn step(limit: Int) {             // works on a private copy; returns the new Ball
        position = position + velocity
        if position > limit {
            position = limit
            velocity = 0
        }
        ticks = ticks + 1
    }
}

ball = ball.step(100)                     // the caller still rebinds
```

- For: multi-step updates read like Java inside the class, and invariants are checked once at the
  end, not after every step. Kotlin's design notes describe a similar method body as `copy fun`.
- Against: two kinds of method. Fields that look assignable in a language where objects never change.
  A hidden return value. A method that also returns a result has two results, which is where the old
  plan got stuck.
- Fit: the proposal is right to drop it. A method that is just a function is the smaller concept, and
  the same body can be written with locals and one `copy` (F14). The proposal should say so in §4.1,
  because this was the plan of record.

### 3.4 Kotlin's `copy var` notes: assignment as sugar for `copy`

```vera
mut val account = Account("Ann")
account.owner = "Bea"                     // sugar for account = account.copy(owner = "Bea")
order.delivery.status = Status.Sent       // sugar for a nested copy
```

- For: this is where Kotlin itself may go, and it removes the repeated receiver.
- Against: it is the syntax Java uses for shared mutation, with different aliasing. The proposal's
  "honest call sites" argument applies in full. Today Vera rejects `point.x = 3` with a hint.
- Fit: not now. Keep the hint, and make it say what to write: `point = point.copy(x = 3)`. If sugar
  is ever wanted, C's marker is more honest than bare assignment.

### 3.5 Record update syntax: OCaml, F#, Elm, Haskell, Rust, C#, Scala, Java

| Language | Form | Nested paths | Validation on the result |
|---|---|---|---|
| OCaml, Elm, Haskell | `{ r with x = 1 }`, `{ r \| x = 1 }`, `r { x = 1 }` | No | Not applicable |
| F# | `{ r with X = 1 }` | Yes: `{ r with Inner.X = 1 }` (web) | Not applicable |
| Rust | `Point { x: 1, ..p }` | No | Not applicable |
| Scala, Kotlin | `p.copy(x = 1)` | No; libraries fill the gap (Monocle, quicklens, Arrow Optics) | Constructor runs again |
| C# | `p with { X = 1 }` | No | No: it clones and sets, so constructor validation is skipped |
| Java (JEP 468) | `p with { x = 1; }` | No | Yes: canonical constructor |

Only the F# row was checked on the web today; the rest is from memory.

What this tells us:

- The author's original `x = { ... }`, `x with { ... }`, and `x.copy(...)` are the same feature. The
  choice of `x.copy(...)` is sound: it is an expression that works everywhere, it is Kotlin's name,
  and it needs no keyword.
- Paths are worth having from the first version. The Scala and Kotlin ecosystems grew whole optics
  libraries because `copy` without paths is painful two levels down. F# added paths to the language.
- Checking invariants on the result, as the proposal does, is the right side of the C# and Java
  split.
- Rust's form suggests a truthful spelling for the case where `copy` is only construction:
  `Point(x = 1, ..point)`. I do not recommend it (it cannot nest, and it cannot keep owned state),
  but it shows that for a class without owned state `copy` adds no power over the constructor. §4.1
  builds on that.

### 3.6 Clojure: persistent data, `assoc-in`, `update-in`, atoms, transients

```clojure
(assoc-in game [:player :position :x] 3)        ; set at a path
(update-in game [:player :health] - 10)         ; apply a function at a path
(update-in game [:enemies 2 :health] - 10)      ; paths go through collections
```

- `copy` with paths is a typed `assoc-in`. The proposal has no `update-in` (F7), and its paths stop at
  collections (F13). Those are the two things Clojure programmers use most.
- Atoms are Clojure's one place for identity. The End-State Plan's services play that role.
- Transients build a collection with hidden mutation and freeze it. Vera will need the same trick
  inside its collection library (F13); it never has to be visible.
- Fit: the data model is the same as the proposal's. The lesson is about the library, not the
  language.

### 3.7 Optics: Haskell lenses, Monocle, quicklens

A lens is a path as a first-class value with three operations: get, set, and modify. Prisms focus on
one case of a sum type, and traversals on every element of a collection.

```vera
val health = lens(Game.player.health)           // hypothetical
game = health.modify(game) { it - 10 }
```

- For: complete. Everything the proposal's paths cannot do, optics can.
- Against: first-class paths need generics, function types, and in practice type-level machinery.
  This is the "research language built around one advanced type-system feature" that the philosophy
  rules out.
- Fit: worse. But optics name the gaps precisely. `copy` paths are second-class lenses with *set*
  only. They lack *modify* (F7), prisms, which are paths through a trait case (F5), and traversals
  and indexes, which are paths through a list or a map (F13).

### 3.8 Lean 4: local mutation in `do` blocks

```lean
let mut stack := Stack.empty
stack := stack.push 1                      -- reassignment of a `let mut`
stack := { stack with items := rest }      -- structure update, nested fields allowed
(stack, top) := stack.pop                  -- pattern reassignment of existing variables
```

- This is model A, in production, in a language whose compiler is written in itself. `let mut` is
  `mut val`, `:=` is rebinding, `{ s with ... }` is `copy`.
- Two details are useful (web: Lean language reference). A `let mut` variable cannot be reassigned
  outside the `do` block that declares it, which rules out a closure (that last step is from
  memory); that is the answer I recommend for open question 5. And reassigning through a pattern
  only rebinds existing variables, while declaring uses `let`; there is no implicit mixing, which
  bears on open question 1.
- Lean pairs this with reference counting and in-place reuse, which is the future the proposal
  sketches for a native backend.
- Fit: the same design. It is the best evidence that the proposal's core works at scale.

### 3.9 Koka and Roc: functional but in place

Both compile pure updates to in-place writes when the reference count is one. Roc's record update
is `{ record & field: value }`. Koka adds a checked `fip` annotation: the compiler rejects the
function if it cannot run without allocating.

- For Vera this is an implementation strategy for the native backend, not a surface design, and
  model A is its ideal input: `x = x.f(...)` hands the callee the only reference.
- The risk is the performance cliff of claim 12. A stray `val before = x` keeps the old version
  alive, which is correct, and makes the update a full copy, which is silent. If Vera goes native, a
  `fip`-style check for hot paths is worth planning. It is a check, not a type system.
- Roc's history is a data point for uniqueness types: its developers report implementing them and
  removing them in favour of reference counting with opportunistic reuse (web: Roc's public chat
  archive; informal).
- Koka also has local `var`s that closures may use but that cannot escape, tracked by its effect
  system (memory, not re-checked). That is the precedent for the "non-escaping lambdas only" option
  of open question 5.

### 3.10 Rust, Mojo, Austral, Clean: ownership, linearity, uniqueness

```vera
fn push(stack: &mut Stack, item: Int)      // Rust, Mojo: a mutable borrow
val next = push(consume stack, item)       // Austral, Clean: the old value is used up
```

- Rust and Mojo give in-place mutation without copies through borrowing. Mojo's conventions are now
  called `read`, `mut`, `var`, and `out` (web: Mojo docs). Both need lifetimes or origins.
- Austral's linear types and Clean's uniqueness types make "the old version is gone" a static fact,
  so every update is in place and a forgotten result is a type error.
- All four contradict two constraints in §1 of the proposal: "the old version stays valid" and "no
  ownership or borrowing, no lifetimes". Point 5 is the cheap part of linearity: it demands that a
  result is used at least once, without demanding exactly once.
- Fit: worse for values. For resources (the plan's services) linearity is the classic alternative to
  the plan's "second-class, cannot escape its scope" rule, and the plan's rule is simpler.

### 3.11 State as an effect: Koka handlers, Haskell's `State`

```vera
effect Counter {
    fn increment()
    fn current(): Int
}

fn work() uses Counter {
    Counter.increment()
}
```

- State lives in a handler, and code that changes it declares the effect. No value is mutated.
- Fit: wrong as the general mechanism, since it would turn every data update into an effect. Right
  for the cases where threading a value by hand is worst: random numbers, clocks, identifier
  generators, and test fakes. The End-State Plan already has this mechanism (`effect`, `provide`),
  and F16 builds on it to answer open question 8.

### 3.12 Update blocks that run statements: JEP 468, Immer

```vera
game = game with {
    tick = tick + 1                        // the old value is in scope under the field's name
    player = player with { health = health - 10 }
}
```

- For: it is the one form that gives *modify* without repeating the path. That is why JEP 468 runs
  statements instead of taking a list of values.
- Against: statements that look like field assignment, a block where field names are suddenly
  assignable locals, and `{` is wanted for lambdas. It also nests instead of using paths.
- Fit: not for the first version. It is the fallback if F7 proves painful and C's sugar is not
  wanted.

### 3.13 Java value classes (Valhalla)

Not an alternative design but a confirmation. A value class has final fields and no identity, and
`==` compares state. That is a Vera class. When value classes are usable, the JVM can flatten Vera
objects into their containers and pass named-return records without allocating them, which removes
most of the allocations measured in §2. Nothing in the proposal needs to change for this; it is a
reason to keep objects free of identity at every boundary, including the Java one (F21).

### 3.14 Summary

| Alternative | Better or worse fit than the proposal | What to take from it |
|---|---|---|
| Swift (B) | Worse first design | Nothing now |
| Hylo (C) | Close second | Keep the syntax free for `mut expr` sugar |
| Previous plan (`mut fn` bodies) | Worse | Mention it in §4.1; teach "locals, then one `copy`" |
| Kotlin `copy var` | Worse | Better hint for `point.x = 3` |
| Record update family | Same feature | Paths from the start; validate the result |
| Clojure | Same data model | *Modify*, paths through collections, hidden transients |
| Optics | Worse | A precise list of the gaps: modify, cases, collections |
| Lean 4 | Same design | No rebinding from closures; no implicit mixing in unpacking |
| Koka, Roc | Backend strategy | Plan a `fip`-style check for a native backend |
| Rust, Mojo, Austral, Clean | Worse; violate stated constraints | Nothing for values |
| State as an effect | Wrong in general, right for ports | Use it for stateful fakes |
| Statement update blocks | Not now | Fallback for *modify* |
| Valhalla | Confirms the model | Keep identity out, also at the Java boundary |

## 4. Stress tests

Each subsection writes ordinary code under the proposal and records what goes wrong. Findings are
numbered F1 to F21. "Fix" is my recommended change; §8 collects them by priority.

One spelling differs from the proposal throughout: unpacking marks new names with `val`, as in
`(lexer, val token) = lexer.next()`, where the proposal writes `(lexer, token) = ...`. That is my
answer to open question 1 (§7).

### 4.1 A class that controls its values

**F1. Owned fields computed from header fields go stale, silently.**

```vera
class Rect(val width: Int, val height: Int) {
    val area: Int = width * height        // what a Kotlin engineer writes for a cached property
}

val small = Rect(width = 2, height = 3)   // area is 6
val wide = small.copy(width = 10)         // proposal: area is still 6
```

In Kotlin the same class gives 30, because `copy` runs the initializer again. Under the proposal it
gives 6, and nothing reports it. The proposal's answer is "a derived value is a method", but the code
above compiles. This is the target audience's most common use of a body property, and it produces a
wrong value without an error, which is the opposite of "good errors when their habits do not apply".

Forbidding initializers that read header fields (open question 3) is not the way out. Honest state
needs them, and state with a constant initializer has the same problem:

```vera
class Board(val size: Int) {
    val cells: List<Cell> = emptyBoard(size)      // must read `size`
}

class Lexer(val text: String) {
    val position: Int = 0                         // reads nothing
}
```

`board.copy(size = 5)` keeps the cells of the old size, and `lexer.copy(text = "")` keeps a position
past the end of the new text. The second case has no initializer to blame. The problem is the outside
`copy`, not the initializer.

**F2. An outside `copy` bypasses what the class maintains.**

```vera
class Document(val title: String, val body: String) {
    val revision: Int = 0

    fn edited(text: String): Document = copy(body = text, revision = revision + 1)
}

val sneaky = document.copy(body = "other text")    // allowed by the proposal; revision unchanged
```

"Every change of the body raises the revision" is why `revision` is owned. It cannot be written as a
refinement, and the proposal lets any caller break it. Owned state almost always tracks something
about the rest of the object: a revision, a cached size, a history, a balance that matches a list of
transactions. Protecting the owned field while leaving the fields it tracks open protects nothing.

The same hole has a second face. The most common protected field in real programs is one that is
*given at construction and afterwards changed only by the class*:

```vera
class Order(val id: OrderId, val customer: Customer) {
    val lines: List<Line> = []
    val status: Status = Status.Draft
}

val moved = order.copy(customer = someoneElse)     // allowed, even after the order has shipped
```

The proposal cannot express this field at all. A header field is settable by anyone forever, and an
owned field cannot be a constructor argument. This is open question 4, and it is the main case, not
an edge case.

**F3. On the JVM, an inlined outside `copy` needs a constructor that forges owned state.**

`account.copy(owner = "Bea")` must build an `Account` with the new owner and the *old* balance. If
that is inlined at the call site, as §3.3 says, the call site needs a constructor that takes the
balance. Classes are emitted today with one public constructor and without a package, so that
constructor would be reachable from every class, including Java code. "Only the class sets it" would
hold in Vera source and nowhere else.

**Fix for F1, F2, and F3: a class with owned fields has no outside `copy`.**

- Outside the class: construct it from its header, read every field, call its methods.
- Inside the class: `copy` may set any field, as proposed.
- A class without owned fields is plain data: anyone may `copy` it, as proposed.

The principle is one sentence: *`copy` never gives outside code more than the constructor does.* For
plain data, `point.copy(x = 3)` is only a shorter `Point(x = 3, y = point.y)`. For a class with owned
state, an outside `copy` would be a power the constructor does not have, namely combining new header
values with existing owned state, and that power is the source of all three findings.

What follows from it:

- F1 from outside is impossible. Inside the class, add one check: a `copy` that sets a field which an
  owned field's initializer reads must also set that owned field. The error names it and suggests a
  method if the value is derived. With that check, `val area: Int = width * height` is a correct
  cached value, and the Kotlin habit works instead of failing silently.
- F2 is closed, in both faces. Every header field of a class with state is construction-only from
  outside.
- F3 is closed. The public constructor takes the header fields and a private one takes all fields.
  An outside `copy` only ever happens on a class whose public constructor already takes every field,
  so the proposal's inline lowering becomes correct as written.
- Open questions 2, 3, and 4 are answered (§7).
- Rule 4 of §3.3 becomes simpler: from outside, every class along a path must be free of owned
  fields.

The cost is one line per header field that outside code may still change:

```vera
class Account(val owner: String) {
    val balance: Int where it >= 0 = 0

    fn renamed(to: String): Account = copy(owner = to)
}
```

That line is the class saying that the change is allowed, which is what "a class controls its values"
means. The proposal rejected "declaring a constructor takes over" as all-or-nothing per class (§4.3).
This rule is also per class, but its trigger is the right one: the moment a class declares state of
its own is the moment outside changes to the rest of it become suspect. Kotlin reached a similar
conclusion when it tied `copy` to the constructor's visibility (§2.2).

If the author prefers to keep the per-field rule, it needs four additions to be sound: header fields
read by an owned initializer become construction-only from outside; some marker makes other header
fields construction-only; invariants that span both kinds need a proof or a failure value at every
outside call; and `copy` becomes a real generated method so no constructor exposes owned state. That
is more rules for less safety.

### 4.2 Calling `copy`

**F4. The naming rule for `copy` arguments contradicts itself.**

The proposal says three things:

- `account.copy("Bea")`: "one header field: unnamed, as in the constructor" (§3.2).
- "a class with exactly one field takes it unnamed" (§3.3, rule 2). `Account` has two fields.
- `copy(balance = balance + amount)`: one argument, named (§3.2).

Whichever reading is meant, it is an exception to an exception, and the unnamed form is useless:
`celsius.copy(25)` is `Celsius(25)`.

Fix: `copy` arguments always say which field they set, with `name = value` or with a bare local that
has the field's name, as constructor calls already allow. The general rule gets one exception that
fits in a sentence: a call with one argument passes it unnamed, except `copy`.

Three details to state while there:

- "Field order" means header fields in order, then owned fields in order.
- `copy` is reserved for functions as well as members. Inside a class a bare `copy(...)` is the
  member, and names may not shadow, so a top-level `fn copy` could never coexist with any class.
- Say whether a named-return record has `copy`. It should; it is a class without owned fields.

### 4.3 Trait cases and `match`

**F5. After a `match`, there is nothing to call `copy` on.**

```vera
trait Shape {
    Circle(val radius: Int)
    Rect(val width: Int, val height: Int)
}

fn grown(shape: Shape): Shape = match shape {
    Circle(radius) -> Shape.Circle(radius + 1)
    Rect(width, height) -> Shape.Rect(width = width + 1, height)    // every field, again
}
```

`shape.copy(...)` is rejected because `shape` is a `Shape` (rule 5), with a hint to use `match`. But
inside an arm `shape` is still a `Shape`: `lowerMatchArm` binds the pattern's fields from a cast
temporary and leaves the name's type alone. So the arm must rebuild the object with its constructor,
listing every field, which is the chore `copy` exists to remove. Closed traits are Vera's sum types;
state machines, syntax trees, and events are all trait-typed. For them, `copy` as proposed does not
exist.

Fix: narrowing. In an arm of a `match` on a name, the name has the arm's class.

```vera
fn grown(shape: Shape): Shape = match shape {
    Circle -> shape.copy(radius = shape.radius + 1)
    Rect -> shape.copy(width = shape.width + 1)
}
```

- This is Kotlin's smart cast, so the audience expects it, and it is the same mechanism the roadmap
  already plans for proven facts and `is`.
- It applies to a parameter, a `val`, and a `mut val` until the arm rebinds it, so
  `shape = shape.copy(radius = 1)` works inside an arm.
- A scrutinee that is not a name is bound to a `val` first.
- The alternative is a pattern that binds the whole object. Narrowing needs no new syntax.

Later, and only if it is wanted: `copy` on a trait-typed value could set the trait's *required
fields*. `event.copy(timestamp = now)` can expand to a `match` over the cases, because traits are
closed. It cannot work for interfaces.

### 4.4 Nested updates

```vera
class Position(val x: Int, val y: Int)
class Player(val name: String, val position: Position, val health: Int)
class Game(val player: Player, val tick: Int)

game = game.copy(player.position.x = game.player.position.x + 1, tick = game.tick + 1)
```

**F6. Sibling paths are not specified.**

```vera
class Range(val low: Int, val high: Int where it >= low)
class Slider(val range: Range, val value: Int)

slider = slider.copy(range.low = 50, range.high = 60)
```

The "Meaning" paragraph of §3.3 shows one path per nested object. Two paths under `range` must build
one `Range(low = 50, high = 60)`, not `Range(50, oldHigh)` and then another, or the atomic check of
`high >= low` is lost one level down. Fix: say that paths with a common prefix are grouped into one
nested `copy`, after every argument has been evaluated. Requiring field order at each level keeps
siblings next to each other in the source.

**F7. `copy` sets; it cannot modify.**

`game.player.position.x` is written twice above, once to say where and once to read the old value.
One level down this is fine. Three levels down, in a frame loop, it is the proposal's weakest spot,
and it is where Swift and Hylo are much shorter.

I recommend accepting it for the first version. It is consistent with a language that rejects
`x += 1`, and there is a good idiom: paths for data, methods for behaviour.

```vera
game = game.copy(player = game.player.damaged(10), tick = game.tick + 1)
```

Write this idiom into the guide. If real programs show it is not enough, the sugar in §3.2 is the
next step, then the statement blocks of §3.12.

### 4.5 Loops

```vera
fn countWords(source: String): Int {
    mut val lexer = Lexer(source)
    mut val count = 0
    while True {
        (lexer, val token) = lexer.next()
        match token {
            End -> break
            Word -> { count = count + 1 }
            Space -> None
        }
    }
    return count
}
```

This reads well. Point 5 catches the forgotten rebinding (`lexer.next()` as a statement), which is
the bug that matters in loops. It does not catch `val next = lexer.next()` when `next` is then never
used; an error for unused locals would, and that is a separate decision (§8).

**F8. A `match` arm that rebinds needs braces.**

The arm grammar is `pattern -> block | expression | return | break | continue`. A rebinding is a
statement, so `Word -> count = count + 1` is a parse error. Under model A most arms of a statement
`match` are rebindings, and each one pays two braces. Fix: allow `Pattern -> name = expression` and
`Pattern -> _ = expression` as arms.

### 4.6 A bank account: updates that can fail

```vera
class InsufficientFunds(val missing: Int)

class Account(val owner: String) {
    val balance: Int where it >= 0 = 0

    fn deposit(amount: Int where it > 0): Account = copy(balance = balance + amount)

    fn withdraw(amount: Int where it > 0): Account or InsufficientFunds =
        if amount <= balance {
            copy(balance = balance - amount)       // the condition proves balance - amount >= 0
        } else {
            InsufficientFunds(amount - balance)
        }
}
```

The class itself is exactly what the proposal promises: the refinement, the atomic `copy`, and the
error as a value fit together well.

**F9. The caller cannot rebind from an update that can fail.**

```vera
mut val account = Account("Ann").deposit(100)
account = account.withdraw(30)        // error: Account or InsufficientFunds is not an Account
```

To rebind, the caller needs the `Account` out of the union. A pattern does not give it:

```vera
match account.withdraw(30) {
    Account -> ...                    // the new account has no name here
    InsufficientFunds(missing) -> print("short by \{missing}")
}
```

With the narrowing of F5 it works, in five lines:

```vera
val result = account.withdraw(30)
match result {
    Account -> account = result       // `result` is an Account in this arm (F5, F8)
    InsufficientFunds(missing) -> print("short by \{missing}")
}
```

In a language where failures are values, most updates of interesting objects can fail. "Update,
rebind on success, handle the error" is therefore the most common shape of mutating code under this
design, and the proposal does not show it once. It depends on three things that are open or missing:
how a union is consumed (open in the roadmap), narrowing (F5), and a propagation shorthand, which the
plan mentions only in passing. With a shorthand the five lines become
`account = account.withdraw(30)?` or similar.

Fix: add this scenario to the acceptance criteria of the mutation design, and do not call the design
finished before it reads well. It is the real test of points 1, 4, and 5 together.

### 4.7 A stack and a parser: a result plus a new version

**F10. The showcase does not survive an operation that can fail.**

Vera prefers total operations, so popping an empty stack must be a value, not a trap:

```vera
class Stack(val items: List<Int>) {
    fn pop(): (stack: Stack, top: Int) or None = ...
}

(stack, val top) = stack.pop()        // error: the result may be None
```

Unpacking needs a record, and the result is a union. Two things have to be designed before this
works: a record as a member of a union in a return type (the roadmap leaves "records outside return
types" open), and an arm or a narrowing that takes the record apart. A parser has the same shape:
`(rest: Input, value: Int) or ParseError`.

There is a better idiom for many of these cases, and it comes from Vera's own roadmap:

```vera
while not stack.isEmpty() {
    print(stack.top())                // allowed: the condition proves the stack is not empty
    stack = stack.dropTop()
}
```

The proposal dismisses "two methods" as "twice the work; two calls that must agree" (§4.5). On an
immutable value they cannot disagree: both read the same stack, and nothing can change it in
between. Proven facts make both total, and on a persistent structure `top` costs nothing. Fix:
present query-plus-update as the default idiom, and named returns as the tool for a result that is a
by-product of computing the new version: a lexer's `next`, a map's `remove` that returns the removed
value, a random generator.

**F11. Unpacking by name ties the caller's variable to the callee's field.**

`(stack, val top) = stack.pop()` works because the variable is called `stack`. Usually it is not; a
caller names a variable for its role (`undo`, `pending`, `history`) and the callee names the field
for its type.

```vera
mut val undo = Stack([1, 2, 3])
(stack = undo, val top) = undo.pop()
```

The roadmap fixed the rename as `field = binding`, the same direction as a pattern
(`Rect(width = w)`). In this position it reads as "assign `undo` to `stack`", which is the opposite
of what happens. Kotlin's new destructuring is the other way round, `(val mail = email) = user`
(§2.2), so the audience will also write it backwards.

There is no spelling without a cost. My recommendation is to keep `field = binding` everywhere, for
one rule across patterns, arguments, and unpacking, and to do three things about the cost: show this
example in the guide, give the reversed form its own hint, and recommend that a method names its
new-version field after its class, so that callers who follow the same habit need no rename. The
author should look at this example before deciding (§8, decision 8).

**F12. Leaving a field out of an unpacking drops a result without a trace.**

Take the proposal's own `pop`, which returns the plain record:

```vera
while not stack.isEmpty() {
    val (top) = stack.pop()           // compiles under the proposal; the loop never ends
    print(top)
}
```

This is the forgotten rebinding that point 5 exists to catch, in the place where it is most likely,
and §3.5 lets it through as "explicit enough". A reader of `val (top) = stack.pop()` sees nothing
that says a new stack was thrown away.

Fix: an unpacking of a call result names every field, and a field that is not wanted is written
`field = _`.

```vera
val (top, stack = _) = stack.pop()    // visibly drops the new stack
```

Patterns in `match` keep the freedom to leave fields out. They read an object that still exists, so
nothing is lost.

### 4.8 Collections

```vera
mut val names = ["Ann", "Bea"]
names.add("Cy")                       // error under point 5: the new list is not used
names = names.add("Cy")
```

This is point 5 at its best. `names.add("Cy")` is what every Java and Kotlin engineer will type, and
it becomes a compile error with a fix, instead of a line that does nothing. It also means the
library can use the short imperative names (`add`, `put`, `remove`) without the `plus` and `with`
conventions other immutable libraries need.

**F13. Paths stop at collections, and the library has to make up for it.**

```vera
counts = if counts.has(word) {
    counts.put(key = word, value = counts.get(word) + 1)
} else {
    counts.put(key = word, value = 1)
}

order = order.copy(lines = order.lines.set(index, value = order.lines.get(index).copy(quantity = 5)))
```

Both are common, and both are bad. Three consequences:

- The collection library needs *modify* operations that take a function, such as
  `counts.update(key = word, default = 0) { it + 1 }` and
  `lines.update(index) { it.copy(quantity = 5) }`. Under model A these are not conveniences; they
  are the only way to change an element without writing its path twice. This puts lambdas on the
  critical path of the collection design.
- A path segment through an index or a key, `order.copy(lines[index].quantity = 5)`, is the natural
  extension, with the index proven in range. It does not have to be in the first version, but the
  path grammar should keep `[` free for it.
- Building a large collection in a loop with `list = list.add(item)` is fine on a persistent vector
  (amortized constant time, a small array copy per step). Bulk operations (`map`, `filter`, literals)
  can mutate privately inside the library, as Clojure's transients do. The philosophy already allows
  this as long as it cannot be observed.

### 4.9 Game state updated every frame

```vera
fn step(game: Game, input: Input): Game = game.copy(
    ball = game.ball.step(100),
    left = game.left.moved(input.leftMove),
    frame = game.frame + 1,
)

fn main() {
    mut val game = newGame()
    while not game.over() {
        game = step(game, input = readInput())
    }
}
```

At this level the design is at its best: the frame is a function from the old state to the new one,
the loop has one rebinding, and the whole state can be kept, compared, or printed. Allocation is not
a concern: a three-level update measured 72 bytes and 5 to 11 ns (§2), so thousands of updates per
frame are far below what a young-generation collector handles.

**F14. Multi-step updates inside a method need a pattern, and the pattern needs teaching.**

```vera
class Ball(val position: Int, val velocity: Int, val ticks: Int) {
    fn step(limit: Int): Ball {
        mut val nextPosition = position + velocity
        mut val nextVelocity = velocity
        if nextPosition > limit {
            nextPosition = limit
            nextVelocity = 0
        }
        return copy(position = nextPosition, velocity = nextVelocity, ticks = ticks + 1)
    }
}
```

Two things are not obvious to someone arriving from Java:

- The tempting version, `mut val next = copy(position = position + velocity)` followed by more
  `next = next.copy(...)` steps, checks the class's invariants after every step. An intermediate
  state that breaks an invariant is then an error, although the final state is fine. Locals first and
  one `copy` at the end is the pattern that checks once.
- Names may not shadow, so the locals cannot be called `position` and `velocity`. `nextPosition` is
  the idiom. The same applies to parameters of small methods: `fn renamed(to: String)`, not
  `fn renamed(owner: String)`.

Fix: none in the language. Put "locals, then one `copy`" into the guide as the way to write a method
that changes several fields.

### 4.10 Builders and factories

```vera
val request = Request("https://example.org")
    .header(name = "Accept", value = "text/plain")
    .timeout(30)
```

Fluent builders are better under model A than in Java: each step is an expression, a forgotten step
does not compile, and a half-built request is a value that can be reused.

**F15. A class with owned state has no factory except a method on a fresh object.**

```vera
class Account(val owner: String) {
    val balance: Int where it >= 0 = 0

    fn restored(saved: Int where it >= 0): Account = copy(balance = saved)
}

val account = Account("Ann").restored(70)      // loading from storage, or a test fixture
```

This works, and the class is the one that allows it. Two limits should be written down so they are
choices, not surprises:

- Vera has no functions that belong to a class without a receiver, so every factory starts from a
  constructed object.
- No class can restrict its own constructor. A validated wrapper such as `Email` cannot be built
  from owned state without a dummy initial value. It is the job of refinements
  (`class Email(val text: String where isEmail(it))`), which needs function calls in predicates, which
  the plan defers until purity exists. Until then, "parse, don't validate" types cannot be written.
  The header and body split does not help with them and should not claim to.

### 4.11 Services and test fakes

**F16. The proposal and the End-State Plan disagree about where state lives.**

The plan's stateful fake is a class with a `mut fn`, and `provide Orders = orders { ... }` rebinds the
`mut val orders` after every operation. The plan calls this "the one place where the 'no implicit
write-back' rule needs a stated exception". Without `mut fn`, a fake's `save` would have to return
both the port's result and a new fake, so it no longer has the port's signature, and "any class with
the port's operations can provide it" stops being true. And if tasks inside the block call the port
concurrently, the write-back makes a local variable a shared cell (F17).

The plan already has the right tool a little further on: a service, which has identity and whose
`mut val` fields change in place through pure updates, one writer at a time.

```vera
service InMemoryOrders {
    mut val saved: List<Order> = []

    fn save(order: Order) {
        saved = saved.add(order)
    }
    fn find(id: OrderId): Order or None = saved.first { it.id == id }
}

test fn placesOrder() {
    val orders = InMemoryOrders()
    provide Orders = orders {
        placeOrder(cart)
    }
    assert(orders.saved.length == 1)
}
```

Fix, which answers open question 8: a stateful fake is a service. The write-back exception is deleted
from the plan, the fake fits the port structurally again, concurrent use is already defined, and the
test still asserts on plain values, because a service's fields hold ordinary values.

This also means §3.1 of the proposal is too strong. "`mut val` fields are not part of the language"
is true for classes. If services go ahead, they are the one place where a field is rebound, and the
parser's message for a `mut val` field in a class should point there.

### 4.12 Lambdas and concurrency

**F17. Rebinding a captured `mut val` is harmless in one place and a data race in the next.**

```vera
mut val total = 0
orders.each { order -> total = total + order.amount }      // the Kotlin habit

concurrent {
    spawn { total = total + first() }
    spawn { total = total + second() }                     // two tasks, one local
}
```

Both are the same feature. Java forbids both (a captured local must be effectively final), Lean
forbids both, Kotlin allows both by boxing the variable, and Swift allows the first and, since Swift
6, rejects the second. The proposal's concurrency paragraph ("rebinding never crosses threads unless
lambdas capture it") depends on an answer.

Fix, which answers open question 5: a lambda captures values, not variables. Capturing a `mut val` is
an error with the hint to bind its current value to a `val` first. Java engineers know this rule, and
Kotlin engineers get a specific error. What it costs is accumulation inside a lambda; the answers are
`fold`, and a `for` loop, whose body is a statement block and can rebind freely. If that proves too
strict, the rule can be relaxed to lambdas that cannot escape, using the scope rule the plan already
has for services. Relaxing later is compatible; tightening is not.

### 4.13 Generics

**F18. `copy` and type arguments.**

```vera
class Tagged<T>(val value: T, val tag: String)

val number = Tagged(value = 1, tag = "one")
val text = number.copy(value = "one")          // a Tagged<String>, or an error?
```

Fix, which answers open question 6: an error. `copy` builds a changed version of the same type, and
`x = x.copy(...)` could not rebind anything else. The message says to construct:
`Tagged(value = "one", tag = number.tag)`. Kotlin's `copy` cannot change a type argument either;
Scala's can (both from memory). Allowing it later would break no program.

Two more cases to state: `copy` on a value whose type is a type parameter is rejected like a trait
value, and a field type that is refined (`List<Int where it > 0>`) is checked like any field.

### 4.14 Proven facts

**F19. Under model A every update forgets what was known.**

The roadmap says a rebinding ends the facts about a variable. Under model A every change is a
rebinding.

```vera
if items.size() > 2 {
    items = items.dropFirst()
    print(items.get(0))               // rejected: the fact about `items` ended at the rebinding
}
```

The fact is still true, and the compiler no longer knows it. Loops are fine, because the condition
proves the fact again on each pass. Straight-line code is not. The only thing that can carry a fact
across an update is the return type of the method, and the predicate language cannot say that yet
(no field access, no function calls).

This is not an argument against model A; write-back would end the facts in the same places. It is a
requirement on the proven-facts design: methods that return new versions, at least those of the
built-in collections, need postconditions, or code will be full of assertions.

### 4.15 Java interop

**F20. Java calling Vera.**

- `account.deposit(10);` as a Java statement compiles. Point 5 protects Vera callers only. Emitting a
  `CheckReturnValue` annotation into the class files would give Java tooling the same check (Error
  Prone recognizes the annotation by name; memory, not re-checked). It costs nothing in the language.
- A named return becomes a generated class. Java cannot unpack by name, so that class needs a stable
  and readable name and accessors; decide the naming before Java can see one.
- With the fix of §4.1, Java needs no `copy` at all in the first version. Plain data is built with
  its constructor, and a class with state is changed through its methods. `withX` methods can come
  later, as the proposal says.
- Owned state stays protected from Java only with the private all-fields constructor (F3).

**F21. Vera calling Java.**

- A Java object has identity and may be mutable. If it can be held as a value (for example as a
  structural interface that a Java class implements), then "no shared mutable state" and "a proven
  fact cannot be broken by a later change" are both false for it. The mutation design should say
  that its guarantees cover Vera values, and the interop design has to confine Java objects, most
  naturally by treating them as services.
- Java's mutable APIs return values that are meant to be ignored: `list.add(x)` returns a `boolean`,
  `map.put(k, v)` the old value, `builder.append(x)` the builder. Under point 5 each of these needs
  `_ =`. This is where most discards in real code will come from. Kotlin's checker has an annotation
  for exactly this. Keep point 5 uniform now, and let the interop design decide whether an import can
  mark a Java method's result as ignorable.

## 5. Edge cases and interactions

### 5.1 Initializers that read header fields, and what `copy` does to them

There are three possible meanings for an outside `copy` on a class with owned fields, and the two
simple ones are each wrong for half of the cases:

| Meaning | `Rect.area` after `copy(width = 10)` | `Account.balance` after `copy(owner = "Bea")` |
|---|---|---|
| Keep owned fields (the proposal) | Stale: wrong | Kept: right |
| Run initializers again (Kotlin) | Fresh: right | Reset to 0: wrong |
| No outside `copy` (recommended) | Compile error; construct a new `Rect`: right | Compile error; call a method: right |

No rule of the form "keep" or "re-run" is right for both a derived value and real state, and the
compiler cannot tell which one a field is. Rejecting the call is the only answer that is never
silently wrong.

Inside the class, the check from §4.1 completes it:

- An owned field *depends on* the fields its initializer reads, directly or through earlier owned
  fields.
- A `copy` inside the class that sets a field must also set every owned field that depends on it.
- The error says which field is missing, and adds: if it is always computed from other fields, make
  it a method.

What an initializer may contain should be stated in full: literals, header fields, earlier owned
fields, constructors, and calls to top-level functions without `uses`. No methods of the class, so
the half-built object is never visible, and no effects, so construction stays pure.

A reading problem, unrelated to semantics: `val balance: Int where it >= 0 = 0` is hard to parse by
eye, because `>= 0 = 0` runs together. The plan says `=` ends a predicate, so it is unambiguous. The
guide should show a named refinement here (`val balance: Amount = 0`).

### 5.2 Invariants that span header and owned fields

With the recommended rule this cannot arise from outside: no outside `copy` reaches a class with
owned fields. Inside the class it is an ordinary proof at the `copy` site, checked once on the result.

If the per-field rule is kept instead, two corrections to the proposal's §5:

- The caller *can* see owned fields (they are readable), so the obligation is an ordinary proof at the
  call site, for example inside `if lexer.position <= text.length { ... }`.
- Where the caller cannot prove it, the call should be rejected, not asserted. A run-time failure
  inside someone else's invariant, triggered by a `copy` that set a different field, is the kind of
  trap "if it compiles, it runs" is meant to exclude.

### 5.3 Who may set what along a nested path

The rule should be stated per segment: each segment's class decides whether the code doing the `copy`
may set that field.

- From outside, `a.copy(b.c = value)` needs both classes to be plain data.
- Inside a method of `A`, `copy(b.c = value)` may set `b` whatever its kind, because it is `A`'s own
  field. Whether it may set `c` is up to `B`'s class, and `A` is outside `B`.
- "Any value of that class" is right: a method of `Account` may `copy` another `Account`. That is
  Java's and Kotlin's meaning of `private`.
- A path through a trait-typed or union-typed field is rejected. With narrowing (F5) the way to write
  it is to bind the field to a `val`, `match` on it, and set the whole field.
- Cases of one trait are separate classes. A case's methods set its own fields only.
- When modules arrive, "outside the class" should stay the boundary for `copy`. Module visibility is
  a different, coarser tool, and mixing the two would bring back the per-field questions.

### 5.4 Singletons and classes with only owned fields

- `class Counter { val count: Int = 0 }` is constructed as `Counter()`, and every call gives the same
  value. That is fine: the parentheses say "a value of this class", and a bare name stays reserved
  for a class with exactly one value.
- There is a cliff when a class gains its first owned field: `Config` becomes `Config()` at every
  use, and the class loses the implicit `Eq` and `Display` that field-less classes get
  (`withSingletonTraits`). Both are compile errors, which is acceptable, but each direction needs its
  own hint: the existing one for `Empty()`, and a new one that says `Counter` has fields and is
  written `Counter()`.
- The same applies to trait cases: `Light.Red` next to `Light.Green()` when only `Green` has state.
- `copy` is not generated for a field-less class, so `Empty.copy(...)` needs its own message.

### 5.5 Equality, hashing, and printing with owned fields

Including owned fields is right, and the reason is stronger than "the whole object is the value".
Every field is readable, so two objects that differ in an owned field can be told apart. An equality
that ignored the field would make `a == b` and `a.balance != b.balance` true together, and `a` could
not stand in for `b`. Kotlin's exclusion of body properties is a well-known trap; do not copy it.

Consequences worth stating:

- `Display` prints owned fields: `Account(owner: Ann, balance: 70)`. This looks like a constructor
  call that does not exist. It is harmless, and worth a sentence in the guide.
- A test builds its expected value through the class's methods (`Account("Ann").deposit(70)`).
- The rule that a class with `Eq` or `Display` needs the same trait on every class-typed field covers
  owned fields too; `requireFieldTraits` already walks all fields.

### 5.6 Refinements and proven facts

- Every construction and every `copy` is a proof obligation at the place where it is written.
  Because `copy` is atomic there is one obligation for the final combination of fields, which is what
  makes cross-field invariants usable. This is the best interaction in the proposal. It depends on
  the grouping of sibling paths (F6).
- Field paths are stable. Objects never change, so a fact about `account.balance` holds as long as
  `account` is not rebound, and under model A every place where it ends is written with `=`. That
  is worth saying in the proven-facts design.
- A built-in `copy` is transparent to the prover: after `val b = a.copy(x = 1)`, everything known
  about `a.y` is known about `b.y`. A method is opaque. That is one more reason to keep `copy` a
  language form and not a generated ordinary method. It also means that the methods a class with
  state offers instead of an outside `copy` lose facts, unless their return types can carry
  postconditions (F19).
- Calls from Java bypass every proof. The plan already asks whether refined parameters get a guard.
  For classes the guard belongs in the constructors, so that both the public and the private path
  are covered.

### 5.7 Union types and the discard rule

- State the rule on the static type: an expression statement is an error unless its type is exactly
  `None`. `Int or None` and `None or SaveError` must be used. The proposal's wording, "whose value is
  not `None`", suggests a run-time notion.
- Hint 3 of §3.6 says "a union containing an error suggests handling it with `match`". Vera has no
  marker for error types; any class can be a union member. Make the hint structural: a union-typed
  result suggests `match`, a result of the receiver's class suggests rebinding, anything else suggests
  `_ =`.
- The rebinding hint should look at the root of the receiver chain. For a `mut val` it suggests
  `account = account.deposit(10)`. For a `val` it says that `account` is a `val` and suggests a new
  binding. For a nested receiver, `game.player.inventory.add(item)`, it suggests the full form,
  `game = game.copy(player.inventory = game.player.inventory.add(item))`. That last hint is the single
  most valuable diagnostic of the whole design for a Java engineer; make it an acceptance criterion.
- An `if` without `else` in statement position: its branch must be `None`, which is the general rule.
  The open question whether such an `if` produces `T or None` only concerns value positions, so the
  two do not collide.
- Once effects exist, `_ = pureCall()` is dead code: a pure function has nothing but its result. It
  should then be an error of its own. The rule becomes sharper than in any other language: the only
  results that can be discarded are those of calls with `uses`.

### 5.8 Discard inside `if`, `match`, and `|>`

- In statement position every branch of an `if` or `match` must be `None`, and a branch that is not
  is reported at its final expression. Today the compiler unifies the branch types even when the
  value is unused (`lowerIfExpression` calls `unifyTypes` whenever there is an `else`), so
  `if c { 1 } else { "a" }` as a statement reports a branch mismatch. Under point 5 it should report
  the unused value instead. The existing machinery fits: pass an expected type of `None` whose
  mismatch error is the unused-value error, and `convertBranch` reports it at the right expression.
  The then-branch of an `if` without `else` needs the same treatment.
- `_ = if c { first() } else { second() }` puts the `if` in a value position, so its branches must
  unify, and two different result types give a branch mismatch for a value that is being thrown
  away. Either let `_ =` accept any branch types, or keep the rule and let the hint say to write
  `_ =` inside each branch. The second is simpler.
- `match` arms need `Pattern -> _ = expression` without braces (F8).
- `_ = orders |> validate() |> save()` discards the result of the whole chain, because `|>` is part of
  the expression. The hint for an unused chain should print the whole statement.
- `_ = expression` where the type is `None` should be an error ("nothing to discard"), so that there
  is one way to write a call to `print`.
- The JVM entry point discards the result of `main` silently. Require `main` to return `None`, so the
  rule has no hidden exception.
- `_` should stay available for two future uses that have the same meaning: a dropped field in an
  unpacking (F12) and an unused lambda parameter. "Valid only on the left of `_ =`" is slightly too
  narrow; "`_` is where a value is dropped, and never a name" is the rule to reserve.

### 5.9 Unpacking into existing `mut val`s

Beyond the spelling (open question 1, §7), these need a sentence each:

- The right side is evaluated completely before any name is rebound or declared.
- A rebound name follows the rules of rebinding: it must be a `mut val`, a parameter needs
  `mut val name` first, and the field's type must convert to the variable's type.
- Naming a field twice, or binding two fields to one name, is an error.
- Every rebound name loses its facts (F19).
- It is a statement, not an expression.
- Parsing: a statement that starts with `(` is an unpacking when the matching `)` is followed by
  `=`. That needs lookahead to the closing parenthesis, and it conflicts with nothing, because a
  parenthesized expression followed by `=` is an error today. The lexer already drops newlines inside
  parentheses, so a long unpacking can span lines.

### 5.10 Lambdas

Covered in F17. One implementation note supports the recommendation: the JVM captures values. A
lambda that rebinds a local needs a heap box, as Kotlin generates. "Lambdas capture values, not
variables" is the rule that needs no machinery.

### 5.11 Generics

Covered in F18. Field values in a `copy` are checked against the field's type under the receiver's
type arguments, with the expected-type rules, so no inference is needed.

### 5.12 Allocation and performance on the JVM

- A rebinding from a method or a `copy` allocates one small object: 16 to 24 bytes and one to two
  nanoseconds, measured (§2). Escape analysis does not remove it, because the object is carried
  around the loop.
- Temporaries and named-return records are removed when the callee is inlined. A call through a
  trait or an interface that is not inlined allocates the record as well. With escape analysis off,
  the record and the new object together cost 48 bytes and 3 to 6 ns in the measurement, which is
  still cheap.
- Inlined `copy` builds the object directly, with no call and no intermediate values. Chained
  withers, which Java needs for the same effect, cost one object per field.
- Collections dominate. An update of a persistent vector copies one small array per level; plan for
  that cost, not for the cost of small objects.
- Value classes (§3.13) would remove most of the rest, and Vera's classes already qualify.

Conclusion: performance is not a reason to prefer another model on the JVM. The proposal should
replace its sentence about escape analysis with the measured statement.

### 5.13 A native backend with reference counting

Model A is the ideal input for the Lean and Koka strategy.

- In `x = x.copy(a = 1)` the old value of `x` is dead at the rebinding, so the `copy` holds the only
  reference and can write one field in place. Nested paths reuse every uniquely held object along
  the path. `x = x.f(...)` passes the only reference to the method, which can do the same inside.
- "The old version stays valid" is kept dynamically: if anything else holds the old value, its count
  is above one and the update copies.
- Named returns become several return values in registers, with no allocation.
- `_ = expression` releases the value at that statement, which is deterministic.
- Values cannot form cycles, as the plan says: an initializer cannot see its own object and nothing
  is mutated afterwards. Counting is complete without a cycle collector.
- The risk is the silent cliff (claim 12): one extra reference turns a constant-time update of a
  large collection into a copy. Plan a `fip`-style check that fails the build when a marked function
  cannot run in place. Nothing in the source shows whether an update runs in place, so the compiler
  has to be able to report it.

## 6. The syntax migration: cost, benefit, and a smaller alternative

### 6.1 What has to move

Counted in the repository today:

- 131 class declarations in `compiler-tests` (555 tests), about 10 trait cases with bodies, and every
  class example in `language.md` and `AGENTS.md`.
- The parser: `rejectClassHeaderHabit` rejects `class Point(val x: Int)` today with "Vera declares
  fields in the class body". That hint, the `record` and `data class` hints, and the row in the
  guide's habit table all flip. A new reverse hint is needed for `class Point { val x: Int }`.
- The AST and lowering: `VeraClassDeclaration.fields` is one list, `VeraField` has no initializer, and
  each class has one constructor that takes every field.
- The grammar in `language.md`.

It is mechanical, and now is the cheapest moment. I would budget it as its own piece of work, not as
a side effect of adding owned fields.

### 6.2 What the header form buys on its own

These hold even if owned fields never existed:

1. It is what the audience types first. Kotlin's primary constructor, Java's `record`, Scala's case
   class, and C#'s record all put the data in the header. Today that habit hits a hint; afterwards it
   compiles.
2. Trait cases get short:
   `trait Shape { Circle(val radius: Int), Rect(val width: Int, val height: Int), Empty }`.
3. The constructor's parameter list is visible in one place, in order. Vera requires arguments in
   declared order, and today that order is spread over a body where methods may sit between fields.
4. Default values, if they are ever adopted, have a place where `= value` means what it means in
   Kotlin.
5. A reader sees at a glance what a class is given and what it keeps for itself.

### 6.3 What it costs beyond the rewrite

- `val` in every header slot carries no information today. I agree with requiring it anyway: it
  matches Kotlin exactly, and it keeps a header parameter without `val` free for a later meaning (an
  input to initializers that is not stored, as in Kotlin). Give that form a hint now and no meaning.
- Fields are declared in two places, and a trait's required fields stay in body form
  (`trait Event { val timestamp: Int }`) while the classes that provide them use the header. Kotlin has
  the same split between an interface property and a constructor property.
- A class with ten fields has a ten-line header. The lexer already ignores newlines inside
  parentheses and the parser accepts a trailing comma, so this formats well.

### 6.4 Does the mutation design need it?

No. The same semantics fit today's syntax with one rule: *a field with an initializer is owned*.

```vera
class Account {
    val owner: String
    val balance: Int = 0        // not a constructor parameter; set only inside the class
}
```

- The parser rejects `= value` on a field today, so the syntax is free.
- A Java engineer reads it correctly without help: a `final` field with an initializer is not a
  constructor parameter, and a blank `final` field is.
- Nothing migrates.

What the smaller change gives up: `= value` on a field could then never mean a default that the
caller may override, data and state are not visibly separate, and the header habit stays an error.

### 6.5 Recommendation

Do the migration. The benefits in §6.2 are real for this audience, and the proposal is right that it
will never be cheaper. But keep three things straight:

- Justify it by §6.2, not by ownership. The ownership rule works in either syntax, and the document
  should not suggest otherwise.
- Do it as a separate, purely syntactic step, with no owned fields yet, and before `copy`. Otherwise
  the tests for `copy` are written in a syntax that is about to be replaced.
- Decide the small questions in the same step: whether the body is optional
  (`class Point(val x: Int, val y: Int)` on one line), that `has` and `implements` follow the header,
  and the same for trait cases (`Circle(val radius: Int) has Display { ... }`).

## 7. The open questions

**1. Unpacking into a mix of existing `mut val`s and new names.**

Recommendation: a bare name rebinds an existing `mut val`, and a new name is marked.

```vera
(stack, val top) = stack.pop()        // rebinds `stack`, declares `top`
val (quotient, remainder) = divide(dividend = 7, divisor = 2)   // all new: the short form stays
(low, high) = sorted(low, high)       // all existing
```

- The proposal's own constraint is that a reader can see where a binding changes. With the implicit
  rule ("exists: rebind; does not exist: declare") the reader has to know which names exist.
- A name that does not match changes the meaning without an error. After
  `mut val pending = Stack(items)`, the statement `(stack, top) = pending.pop()` declares a new
  `stack` under the implicit rule and never updates `pending`. It compiles, and a loop around it never
  ends. Under the explicit rule it is an error: `stack` is not defined. F11 argues that the names
  usually do not match.
- Go's `:=` is the implicit rule, and it is a well-known source of bugs. C# 10 added exactly the
  explicit mix, and Kotlin's new destructuring puts `val` inside the parentheses (§2.2).
- The third option, "unpacking only declares", turns the most common use into three statements.
- Add the rule from F12: a field that is not wanted is written `field = _`.

**2. Invariants spanning header and owned fields under an outside `copy`.**

Recommendation: the third option, made general. A class with owned fields has no outside `copy`, so
the question cannot arise (§4.1, §5.2). The class offers a method, and the method's body carries the
proof.

**3. Initializers that read header fields.**

Recommendation: allowed, and they run only at construction, as proposed. Forbidding them rules out
`Board(size)` and does not help `Lexer(text)`, whose initializer is a constant (F1). The stale-value
problem is solved by the two rules of §4.1 and §5.1: nothing outside can change the inputs, and a
`copy` inside the class that changes an input must set the dependent field too.

**4. Whether a class may stop an outside `copy` of a header field.**

Recommendation: yes, by declaring state. A class with owned fields controls every change. A class
without them cannot stop `copy` and has no reason to, because `copy` on plain data is the constructor
with some arguments filled in. No per-field marker is needed.

A neighbouring question the proposal does not ask: may a class restrict its *constructor*? Not with
this design. Validated construction is the job of refinements (F15). Say so, so that nobody expects
owned fields to do it.

**5. Lambdas and captured `mut val`s.**

Recommendation: a lambda captures values, not variables; capturing a `mut val` is an error with a
hint (F17). Relax it to non-escaping lambdas later if `fold` and `for` are not enough.

**6. `copy` changing a type argument.**

Recommendation: no (F18). Allowing it later breaks nothing.

**7. Default values for header fields.**

Recommendation: not as part of this work; keep rejecting them with the current hint. The header form
makes them possible later. When they are decided:

- A default applies at construction only, as the proposal says. `copy` never looks at it.
- A default is a pure expression and may read earlier header fields.
- Two details will need care. How "one written argument is unnamed" works when the only required
  parameter is not the first one. And the two meanings of `= value`, one token apart: in the header a
  default the caller may override, in the body state the caller cannot give. Both wrong guesses need
  their own error.
- `copy` reduces the need. A function that returns a preset plus one `copy` covers many uses of
  defaults: `defaultWindow().copy(title = "Main")`.

**8. The services design under model A.**

Recommendation: a stateful fake is a service (F16). Delete the write-back exception from the plan;
ports stay structural; concurrent use is already defined. Use effects for the state that is worst to
thread by hand: random numbers, clocks, identifier generators. And correct §3.1: `mut val` fields do
not exist in classes; services, if adopted, are where a field is rebound.

**9. Whether `_ =` is the only discard.**

Recommendation: yes, only `_ = expression`.

- `val` declares a name and `_` is not one. Two spellings for one act is one too many.
- It is the spelling of Swift, Zig, Go, Rust, and C#.
- It is not the spelling of the target audience: Kotlin writes `val _ = f()` and Java 22 writes
  `var _ = f();` (§2.2). So the hint is not optional. `val _ = ...`, `mut val _ = ...`, and
  `var _ = ...` must each say: write `_ = ...`.

## 8. Recommendations

### 8.1 Changes to the proposal, by priority

**Must: without these the design is unsound, or common code cannot be written.**

1. Replace "outside code may set header fields of any class" with "a class with owned fields has no
   outside `copy`" (F1, F2, F3). This rewrites §3.2, rule 4 of §3.3, the last row of §4.3, and the
   refinement bullet of §5, and it closes open questions 2, 3, and 4.
2. State the JVM form: a public constructor for the header fields and a private one for all fields.
   No constructor that takes owned fields is reachable from outside the class (F3).
3. Add the consistency check for owned fields whose initializers read other fields (§5.1).
4. Add narrowing in `match` arms, and correct rule 5 of §3.3 so that its hint leads somewhere (F5).
5. Fix the rules for `copy` arguments: always named; field order defined as header then owned;
   sibling paths grouped into one nested `copy`; a path as an argument name is new grammar; `copy`
   is reserved for functions too (F4, F6, claims 17 and 19).
6. Unpacking: `val` marks a new name, and a dropped field is written `field = _` (open question 1,
   F12).
7. Define the discard rule on the static type; require `None` branches for `if` and `match` in
   statement position; make `_ =` on a `None` value an error; require `main` to return `None` (§5.7,
   §5.8).
8. Add two scenarios to the acceptance criteria: an update that can fail, rebound on success (F9),
   and an update of a trait case (F5). Allow a record as a member of a union in a return type (F10).
9. Reconcile with the End-State Plan: `mut val` fields exist in services, and a stateful fake is a
   service (F16).
10. Correct the claims marked in §2: 4, 5, 9, 10, 14, and 17 to 23.

**Should: the design works without them, and is clearly better with them.**

11. Lambdas capture values, not variables (F17).
12. `match` arms may be a rebinding or a discard without braces (F8).
13. Add the hints in §8.3.
14. Put four idioms into the guide: paths for data and methods for behaviour (F7); locals, then one
    `copy` (F14); query plus update with proven facts before named returns (F10); naming a
    new-version field after its class (F11).
15. In §4.1, add the previous plan as an alternative and move Hylo to model C. In §4.4, add Zig, F#,
    OCaml, and Kotlin's checker.
16. `copy` keeps type arguments (F18).
17. Reorder the implementation plan (§8.4).
18. Replace the sentence about escape analysis with the measured statement (§5.12).

**Could: later, but keep the door open now.**

19. `copy` on a trait-typed value for the trait's required fields (F5).
20. Path segments through a list index or a map key. Keep `[` free in the path grammar (F13).
21. Call-site sugar in Hylo's style. Keep `mut` followed by an expression, and `&`, free (§3.2).
22. Postconditions on methods that return new versions, as part of proven facts (F19).
23. A `CheckReturnValue` annotation in emitted class files, for Java callers (F20).
24. Errors for an unused local and for discarding the result of a pure call (§4.5, §5.7).
25. A `fip`-style check on a native backend (§5.13).

### 8.2 Decisions for the author

| # | Decision | Options | Recommended |
|---|---|---|---|
| 1 | Outside `copy` on a class with owned fields | Header fields only (proposal); none; none unless marked | None. The class offers methods. |
| 2 | Initializers that read header fields | Forbid; allow and keep; allow with a consistency check | Allow, with the check of §5.1 |
| 3 | Naming of `copy` arguments | Proposal's exceptions; always named | Always named |
| 4 | How `copy` is emitted | Inline at the call site; a generated method | Inline, with a private all-fields constructor |
| 5 | Using an object after `match` | Narrow the scrutinee's name; bind the whole object in the pattern | Narrow the name |
| 6 | Unpacking into existing and new names | Implicit; `val` on new names; declare only | `(stack, val top) = ...` |
| 7 | Fields left out of an unpacking | Allowed silently; written `field = _` | Written `field = _`; patterns in `match` unchanged |
| 8 | Direction of a rename in an unpacking | `field = binding` (as patterns); `binding = field` (as Kotlin) | `field = binding`, with the mitigations of F11. Look at the example first. |
| 9 | A record as a member of a union return type | Allow; forbid | Allow; a fallible operation with two results needs it |
| 10 | Lambdas and `mut val` | No capture; rebinding in non-escaping lambdas; free | No capture |
| 11 | `copy` changing a type argument | Yes; no | No |
| 12 | Default values | Now; later; never | Later, separately |
| 13 | Stateful test fakes | Write-back exception; services; state-passing `provide` | Services |
| 14 | Spelling of discard | `_ =` only; also `val _ =` | `_ =` only, with hints for the others |
| 15 | Header migration | Yes; body syntax with "initializer means owned" | Yes, as a separate syntactic step before `copy` |
| 16 | `match` arms that rebind or discard | Braces required; allowed bare | Allowed bare |
| 17 | Return type of `main` | Any; `None` only | `None` only |
| 18 | Unused locals; discarding a pure call | Errors now; later; never | Later; note them as the natural completion of point 5 |
| 19 | Syntax kept free for later | Nothing; `mut expr`, `&`, `[` in paths, `_` as the drop | Keep all four free |
| 20 | Java results that are meant to be ignored | Uniform `_ =`; per-import marking | Uniform now; decide with interop |
| 21 | May a class restrict its constructor? | Yes, with new syntax; no | No; refinements do it. Write the limit down (F15). |

### 8.3 Hints for Java and Kotlin habits

Each of these is a habit the audience will bring, and each should have a specific message:

| Written | Message says |
|---|---|
| `point.x = 3`, `game.player.health = 3` | write `point = point.copy(x = 3)`; for the nested form, the full path |
| `account.deposit(10)` as a statement | the new Account is not used; the rebinding, by kind of receiver (§5.7) |
| `names.add("Cy")` as a statement | the same, for collections |
| `val _ = f()`, `var _ = f()` | write `_ = f()` |
| `account.copy(balance = 5)` outside the class | Account has state of its own; use one of its methods |
| `shape.copy(...)` on a trait value | `match` on it; inside `Circle ->` the name is a Circle |
| `point.copy()` | name at least one field |
| `box.copy(value = "a")` on a `Box<Int>` | `copy` keeps the type; construct a new Box |
| `class Point { val x: Int }` | fields given at construction go in the header |
| `class Point(x: Int)` | write `val x: Int` |
| `val area: Int = width * height`, then a `copy` of `width` inside the class | set `area` too, or make it a method |
| `mut val` or `var` field in a class | objects never change; a method returns a new version with `copy` |
| `(stack, top) = ...` where `top` does not exist | write `val top` |
| `(undo = stack, ...)`, the rename reversed | the field comes first: `stack = undo` |
| `val (top) = stack.pop()` | name every field; write `stack = _` to drop one |
| A lambda that reads or rebinds a `mut val` | bind its current value to a `val` first; or use `fold` |
| `Counter` for a class with only owned fields | write `Counter()` |

### 8.4 Implementation order

The proposal's order is discard, `copy` on today's classes, header and owned fields, named returns. I
recommend:

1. **Explicit discard**, as proposed. It is independent and useful at once.
2. **Header syntax**, syntax only. No owned fields yet.
3. **Narrowing in `match` arms.** `copy` needs it, and it is useful alone.
4. **`copy` with paths** on plain data.
5. **Owned fields**: initializers, the private constructor, no outside `copy`, the consistency check.
6. **Named returns with unpacking**, after the roadmap has decided how a union is consumed, because
   the fallible case depends on it.

Acceptance, in addition to the proposal's list:

- An update that can fail is rebound on success without rebuilding the object by hand.
- A trait case is updated with `copy` inside a `match`.
- A nested Java-style mutation, `game.player.inventory.add(item)`, is rejected with the full
  rebinding in the hint.
- No constructor that takes an owned field is public in the emitted class.
- `val (top) = stack.pop()` is rejected.

## Appendix A. The allocation measurement

Run with `javac Ea.java && java -Xmx1g Ea`, and again with `-XX:-DoEscapeAnalysis`.

```java
import java.lang.management.ManagementFactory;

public class Ea {
    static final class Counter {
        final int count;
        Counter(int count) { this.count = count; }
        Counter increment() { return new Counter(count + 1); }
    }
    static final class Pos { final int x, y; Pos(int x, int y) { this.x = x; this.y = y; } }
    static final class Player {
        final Pos pos; final int health;
        Player(Pos pos, int health) { this.pos = pos; this.health = health; }
    }
    static final class Game {
        final Player player; final int tick;
        Game(Player player, int tick) { this.player = player; this.tick = tick; }
    }
    static final class Vec {
        final int x, y;
        Vec(int x, int y) { this.x = x; this.y = y; }
        Vec plus(Vec o) { return new Vec(x + o.x, y + o.y); }
    }
    static final class Rng {
        final long state;
        Rng(long state) { this.state = state; }
        Next next() {
            long s = state * 6364136223846793005L + 1442695040888963407L;
            return new Next(new Rng(s), (int) (s >>> 33));
        }
    }
    static final class Next {
        final Rng rng; final int value;
        Next(Rng rng, int value) { this.rng = rng; this.value = value; }
    }

    static int loopCarried(int n) {                 // counter = counter.increment()
        Counter c = new Counter(0);
        for (int i = 0; i < n; i++) c = c.increment();
        return c.count;
    }
    static int nestedCopy(int n) {                  // game = game.copy(player.pos.x = ..., tick = ...)
        Game g = new Game(new Player(new Pos(0, 0), 100), 0);
        for (int i = 0; i < n; i++) {
            Game t = g;
            g = new Game(new Player(new Pos(t.player.pos.x + 1, t.player.pos.y), t.player.health), t.tick + 1);
        }
        return g.player.pos.x + g.tick;
    }
    static long temporaries(int n) {                // values that never leave the expression
        long sum = 0;
        for (int i = 0; i < n; i++) sum += new Vec(i, i).plus(new Vec(1, 1)).x;
        return sum;
    }
    static long namedReturn(int n) {                // (rng, value) = rng.next()
        Rng rng = new Rng(42);
        long sum = 0;
        for (int i = 0; i < n; i++) { Next r = rng.next(); rng = r.rng; sum += r.value; }
        return sum;
    }
    static int conditional(int n) {                 // rebinding in one branch only
        Counter c = new Counter(0);
        for (int i = 0; i < n; i++) { if ((i & 3) != 0) c = c.increment(); }
        return c.count;
    }

    interface Test { long run(int n); }

    static final com.sun.management.ThreadMXBean BEAN =
        (com.sun.management.ThreadMXBean) ManagementFactory.getThreadMXBean();

    static void measure(String name, Test test) {
        int n = 20_000_000;
        long sink = 0;
        for (int warm = 0; warm < 20; warm++) sink += test.run(n / 10);
        long bytes = Long.MAX_VALUE, nanos = Long.MAX_VALUE;
        for (int round = 0; round < 5; round++) {
            long before = BEAN.getThreadAllocatedBytes(Thread.currentThread().threadId());
            long start = System.nanoTime();
            sink += test.run(n);
            nanos = Math.min(nanos, System.nanoTime() - start);
            bytes = Math.min(bytes, BEAN.getThreadAllocatedBytes(Thread.currentThread().threadId()) - before);
        }
        System.out.printf("%-12s %6.2f bytes  %6.2f ns per iteration (%d)%n",
            name, (double) bytes / n, (double) nanos / n, sink & 0xff);
    }

    public static void main(String[] args) {
        measure("loopCarried", Ea::loopCarried);
        measure("nestedCopy", Ea::nestedCopy);
        measure("temporaries", Ea::temporaries);
        measure("namedReturn", Ea::namedReturn);
        measure("conditional", Ea::conditional);
    }
}
```

## Appendix B. Sources checked on 2026-11-28

Kotlin:

- [Data classes](https://kotlinlang.org/docs/data-classes.html): generated members use only
  primary-constructor properties.
- [Unused return value checker](https://kotlinlang.org/docs/unused-return-value-checker.html): modes,
  `@IgnorableReturnValue`, and `val _ = ...`.
- [`ConsistentCopyVisibility`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-consistent-copy-visibility/):
  `copy` takes the constructor's visibility.
- [Destructuring declarations](https://kotlinlang.org/docs/destructuring-declarations.html):
  name-based destructuring, `(val mail = email, val name = username) = user`.
- [Design Notes on Kotlin Value Classes](https://github.com/Kotlin/KEEP/blob/master/notes/value-classes.md):
  `copy var`, `copy fun`, deep mutations.

Java and the JVM:

- [JEP 468: Derived Record Creation](https://openjdk.org/jeps/468) (status from search results; the
  page refused a direct fetch) and
  [a walkthrough of `with`](https://www.happycoders.eu/java/withers-derived-record-creation/).
- [JEP 401: Value Classes and Objects](https://openjdk.org/jeps/401) and
  [InfoQ on its integration](https://infoq.com/news/2026/08/jep401-value-objects-preview) (secondary).
- [JDK-8287061](https://bugs.openjdk.org/browse/JDK-8287061): scalar replacement at allocation
  merges.

Swift, Hylo, Mojo:

- [Hylo language tour: functions and methods](https://docs.hylo-lang.org/language-tour/functions-and-methods):
  `&` at the call site, overlapping `inout` access as a compile error.
- [SE-0035](https://github.com/JaviSoto/swift-evolution/blob/master/proposals/0035-limit-inout-capture.md):
  escaping closures may not capture `inout` parameters.
- [Swift forums on captured `var`s in concurrent code](https://forums.swift.org/t/mutation-of-captured-a-var-in-concurrently-executing-code-racing-how/81127).
- [Mojo: ownership](https://docs.modular.com/mojo/manual/values/ownership): `read`, `mut`, `var`,
  `out`.

Functional languages:

- [Lean reference: `do` notation](https://lean-lang.org/doc/reference/latest/Functors___-Monads-and--do--Notation/Syntax/)
  and [structure update](https://lean-lang.org/functional_programming_in_lean/Getting-to-Know-Lean/Structures/).
- [FP²: Fully in-Place Functional Programming](https://www.microsoft.com/en-us/research/publication/fp2-fully-in-place-functional-programming-2/)
  (Koka's `fip`).
- [F#: copy and update record expressions](https://learn.microsoft.com/dotnet/fsharp/language-reference/copy-and-update-record-expressions):
  nested fields.
- [Roc chat archive on reference-counting optimizations](https://roc-lang.github.io/zulip-export/stream/231634-beginners/topic/Limits.20of.20refcounting.20optimizations.html)
  (informal).

Others:

- [C#: deconstruction](https://learn.microsoft.com/dotnet/csharp/fundamentals/functional/deconstruct):
  mixing declaration and assignment since C# 10.
- [Zig forum thread showing the ignored-value error](https://ziggit.dev/t/compiler-ignoring-switch-branches-that-can-error/10882).

Not re-checked today, stated from memory: Rust's `#[must_use]`, Swift's SE-0047 and SE-0176, Java's
JEP 456, F#'s and OCaml's warnings for discarded values, Scala's `copy`, Go's `:=`, Koka's local
`var`s, and Error Prone's handling of `CheckReturnValue`.
