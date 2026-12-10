# Vera Mutation Design

Status: decided (2026-12-10), after the review in
[`mutation-design-review.md`](mutation-design-review.md) and a step-by-step walkthrough of its
findings. Nothing here is implemented. §1–§8 describe the design; §9 records each decision of the
walkthrough with its reasons and the options left behind. A few questions are deferred to other
designs (§7). The result replaces the *Object mutation* item in [`roadmap.md`](roadmap.md) and the
mutation bullets in [`design-philosophy.md`](design-philosophy.md).

This is the core of the language: how values change. Audience: Java and Kotlin engineers, who should
be able to write Vera comfortably and get good errors when their habits do not apply.

## 1. Constraints this design must meet

From [`design-philosophy.md`](design-philosophy.md) and decisions already taken:

- **Value semantics.** Vera values have no identity. There is no shared mutable state between them,
  no reference identity, no `null`, and no cycles. Services, which hold long-lived state, and Java
  objects are the exceptions, and both are kept apart from values (§3.10).
- **Explicit mutation.** A reader can see on the line where a name changes.
- **The old version stays valid.** An update produces a new value; anything holding the old one
  still sees the old one. A failed update leaves the caller's value untouched.
- **Reliability.** "If it compiles, it runs": failures are prevented statically or are values.
- **Small enough to understand as a whole.** One form per case (§2).
- **No inheritance, no ownership or borrowing, no lifetimes.**
- **JVM today**, possibly a native backend with reference counting later.
- Already decided elsewhere: union types (`Int or ParseError`, `T or None`), declared and never
  inferred; named multiple returns (two or more named fields; one result is a plain type); proven
  facts and refinements (`Int where it >= 0`), checked on construction; closed traits and structural
  interfaces; `None` as the value for "nothing".

## 2. The design in brief

1. **Values never change.** There is no `mut fn` and no mutable field in a class or record. A method
   that "changes" its object returns a new version, and a name changes only by rebinding a `mut val`.
2. **`record` for data, `class` for state.** A record is public data with automatic `Eq`, `Display`,
   and `hashCode`, and is a Java record on the JVM. A class keeps its members private unless marked
   `public` and changes only through its own methods. Both list their fields in the header.
3. **`with` builds a changed version**, setting paths, all evaluated against the old value and
   checked once: `range with { low = .high, high = .low }`.
4. **Short forms for the common cases**: path assignment (`point.x = 3`), compound assignment
   (`count += 1`), and the `mut` marker (`mut account.deposit(10)`), which rebinds a name from a
   method's result.
5. **A new version and a result**: `val roll = mut rng.next()` keeps the new generator and yields the
   value. Unpacking only declares names and names every field: `val (quotient, r = remainder) = ...`.
6. **Every non-`None` result is used.** Dropping one is an error unless written `_ = expression`, and
   so is a local or a new value that is never read.
7. **Default values** for parameters and header fields, evaluated at each call that leaves them out.
8. **Services** are the one place with `mut val` fields, for long-lived state such as a cache or a
   stateful test fake.

Two principles run through all of it:

- **A full form that always works, and a short form for the simple case.** Where the short form fits,
  the full form is an error whose hint gives the short one, so each case has exactly one spelling
  (§3.6). Function bodies already have both forms, `{ return x }` and `= x`; whether the block form
  becomes an error where `= x` fits is still open (§7).
- **The type system helps; it does not annoy.** Someone who does not need a result says so with
  `_ =`, and the compiler accepts it without further questions. Strict rules that get in the way
  while code is being written are answered by a lenient checker for that phase (§7), not by weaker
  rules in the compiler.

## 3. Detailed design

### 3.1 Bindings

- `val` is immutable; `mut val` can be rebound. This exists today and stays.
- Rebinding is the only way a name comes to hold a different value. Objects never change.
- A parameter becomes rebindable after `mut val name` in the body, as today.
- `mut val` fields exist only in services (§3.10). In a class or record they are an error whose hint
  points there.

```vera
mut val account = Account("Ann")
mut account.deposit(10)
print(account.balance)
```

### 3.2 Records and classes

```vera
record Point(x: Int, y: Int)

record Rect(width: Int, height: Int) {
    fn area(): Int = width * height
}

class Account(public owner: String) {
    public val balance: Int where it >= 0 = 0

    public fn deposit(amount: Int where it > 0): Account =
        with { balance += amount }
}
```

**The header lists the fields.** Every header parameter is a stored field, and the header is the
constructor's parameter list, with Vera's argument rules and default values (§3.3). There is no `val`
in a header; a hint says to remove it. Parameters used only during construction are not supported: a
top-level function computes the field instead
(`fn account(owner: String, pin: Int): Account = Account(owner, pinHash = hash(pin))`).

**A record** is data:

- Every field and method is public; `public` in a record is an error that calls it redundant.
- Its fields are exactly its header; it has no body fields. A body field would be state that `with`
  keeps, which only makes sense when the type controls every update.
- Anyone can update it with `with` and path assignment.
- `Eq`, `Display`, and `hashCode` are automatic.
- On the JVM it is a real Java record.
- It needs no body: `record Point(x: Int, y: Int)` is a whole declaration.

**A class** has state of its own and manages it through methods:

- Every field and method is private unless marked `public`; `private` anywhere gets "members are
  private unless marked `public`".
- Only code inside the class updates it, also on other values of the class. There is no `with` on a
  class from outside.
- Body fields are state with an initializer (`val balance: Int = 0`). They are not constructor
  parameters. Initializers may read header fields and earlier body fields and call top-level functions
  without effects, but no methods, so an object is never observed half built.
- An initializer runs only at construction; `with` keeps a body field unless it sets it. A `with` that
  sets a field read by a body field's initializer must also set that body field; otherwise the error
  suggests turning the body field into a method.
- A class has at least one method. Without one, nothing could even read its private fields, so it is
  an error that says to write a record. A class whose methods only read is fine; it hides its data.
- `Eq` and `Display` are opted into with `has`, as today. `Eq` and `hashCode` cover every field;
  `Display` prints the public ones.
- On the JVM a class gets a public constructor for its header fields and a private one for all fields,
  which only its own `with` uses.

**Both kinds:**

- Constructors are always public; refinements reject illegal values.
- Fields can carry refinements, checked on construction and on every update.
- Derived values are methods, named for what they return: `rect.area()`. Methods are named for what
  they do (`deposit`) or what they return (`area`, `distanceTo`), as in the JDK; this is a guide
  convention, not a compiler check. The `()` shows that the value is computed, not stored. A value that
  should track another field is a method, not a body field or a default.
- Patterns outside a class bind only public fields, and a trait's required fields must be public.
- A type without fields is a singleton written by name, as today.

### 3.3 Default values

```vera
record Window(title: String, width: Int = 800, height: Int = 600)

fn connect(host: String = "localhost", port: Int = 80) { ... }

val main = Window(title = "Main", width = 1024)
connect("example.com")
connect(port = 8080)
```

- Parameters of functions and methods, and header fields, may declare a default. The call passes some
  values; the others are written in the signature. They replace Java's overloads, which Vera does not
  have, and let a parameter be added without breaking callers.
- A default is any expression, evaluated at each call that leaves the argument out (not once, as in
  Python). It may read the parameters before it: `end: Int = text.length()`.
- Parameters with defaults may stand anywhere. Written arguments still follow parameter order, and
  those with a default may be skipped.
- A single unnamed argument fills the first parameter that `|>` has not filled; any other single
  argument is named. Naming the first one (`connect(host = "example.com")`) stays an error. With
  `fn f(a: Int = 1, b: Int)`, `f(2)` fills `a`, and the error that `b` is missing says to write
  `f(b = 2)`.
- A default is used only when an object is built. `with` never looks at defaults: after
  `rect.width = 10` on `Rect(5)` with `height: Int = width`, `height` stays 5.
- Trait and interface methods have no defaults for now. A class's own method may have them and still
  fits; a call through the trait or interface passes every argument. Trait cases are records, so their
  headers may have defaults.
- Once Vera has effects, a default's effects count as the function's own.

### 3.4 `with`

```vera
record Range(low: Int, high: Int, step: Int)
record Slider(label: String, range: Range)

val moved = point with { x = 3 }

mut slider with {
    label = "Volume"
    range with {
        low = 50
        high = 60
    }
}

fn deposit(amount: Int): Account = with { balance += amount }
```

`with` is the full form of an update: a block of lines, each of which sets a path relative to the
root. It is an expression, so it can build a new value, be returned, or be passed as an argument.

**Lines:**

- `path = value` sets a path; `path += value` (and the other compound operators) updates it.
- A method line, a path followed by a call, replaces the path with the call's result:
  `game with { player.inventory.add(item) }` sets `player.inventory` to
  `game.player.inventory.add(item)`. The path ends at the first `()`, and a chain
  (`f.maximise().normalise()`) applies to the old value. The result must have the path's type.
- A nested block, a `with` on a path, writes a shared prefix once; its lines are relative to that path
  and it nests to any depth:

  ```vera
  mut a with {
      b.c.d with {
          e = 1
          f.maximise()
      }
      g = 2
  }
  ```

- Lines are separated by newlines or commas: `range with { low = 1, high = 9 }`.

**Meaning:**

- Every right side is evaluated first, in order, and sees the old value, so a swap works:

  ```vera
  mut range with {
      low = .high
      high = .low
  }
  ```

- One new value is then built, sharing what did not change. Paths under the same field are grouped
  into one nested build, and each new object's refinements and invariants are checked once:
  `range with { low = 5, high = 10 }` is valid even when setting either field alone would break
  `high >= low`.
- Lines follow field order (header fields, then body fields), as named arguments follow parameter
  order. A line out of place is an error that names the right order.
- Lines that share a prefix must be one nested block on their longest shared prefix, and a path that
  shares nothing stays flat, so every set of changed paths has exactly one shape. Flat siblings are an
  error that says to nest them; a nested block with one line is an error that says to write the path.
- `with` keeps the type of its root. Whether it may change a type argument is deferred to generics
  (§7).

**Names inside a block:**

- The left side of a line is a label, a path into the block's root, like a named argument.
- In expressions, bare names keep their meaning in the surrounding scope (locals, parameters, the
  current class's own fields), so nothing comes into scope and nothing is shadowed.
- `.name` is the old value of that field of the innermost block's root, as in Visual Basic's `With`:
  `range with { low = .high, high = .low }`. It is an error outside a `with`.
- In a bare `with` in a method, `.balance` and `balance` are the same value, so `.balance` is an error
  that says to write `balance`.
- A line whose right side reads a bare name equal to its own label, where the root is not the receiver
  (`other with { health = max(health, 10) }` in a `Player` method), is an error that says to write
  `.health`.
- Lines never start with `.`, so a leading `.` still continues the previous line.

**Who may set a field.** Each object whose field is set decides: a record's fields can be set by
anyone, a class's only by code inside that class. A path from outside that goes through a class stops
there with "position is private to Player; call a method", and a method line takes over:
`game with { player.damaged(10), tick += 1 }`.

**The receiver.** Inside a class or record, a bare `with { ... }` updates the receiver. A trait- or
interface-typed value has no `with`, because its class is unknown; inside a `match` arm the value is
narrowed to its case (§3.7).

**Grammar.** `with` becomes a keyword; Kotlin's scope function `with(x) { ... }` gets a hint. It follows
any expression and binds as tightly as `.` and calls, so `game.player with { health = 0 }` updates the
value of `game.player`.

**JVM.** `with` is lowered inline: the root is evaluated once into a temporary, the new values into
temporaries in order, and each new object is built with its constructor (a record's canonical
constructor, a class's private all-fields constructor) from them and the old fields. `JvmLet`,
`JvmObjectConstruction`, and `JvmGetField` cover it; no new IR node is needed.

### 3.5 Short forms

Each short form means a `with` or a rebinding and needs a rebindable root: a `mut val` local, or a
parameter after `mut val name`. A `val` root gets "account is a `val`; declare it with
`mut val account = ...`".

| Short form | Means |
|---|---|
| `x.a.b = v` | `x = x with { a.b = v }` |
| `x += v`, `x.a -= v` (also `*=`, `/=`, `%=`) | `x = x + v`, `x = x with { a -= v }` |
| `mut x.f(...)` | `x = x.f(...)` |
| `mut x.a.f(...)` | `x = x with { a.f(...) }` |
| `mut x with { ... }` | `x = x with { ... }` |
| `val r = mut x.f(...)` | rebinds `x` and yields the rest of the result (§3.8) |

- **Path assignment.** A path on the left of `=` is a statement. The parser's "field x cannot be
  rebound" error goes away; lowering checks the root and access along the path.
- **Compound assignment** is a statement without a value and, like the operators, `Int` only. There is
  no `++` or `--`; their hint becomes "write `x += 1`".
- **The `mut` marker** reuses the meaning of `mut val`: this name changes. The call's result must have
  the type of what it is called on, and the path ends at the first `()`. Without `mut`, the call is an
  unused result, so there is no hidden write-back. Hylo marks mutation at the call site the same way;
  in Vera the marker is sugar for a rebinding, not a different kind of method.
- `mut x with { ... }` is how a local takes a multi-line update, so a local is never written twice.
  Rebinding to an unrelated value (`game = step(game, input)`) stays.

Every update of a local is then one of four forms: `game.tick = 0`, `game.tick += 1`,
`mut game.player.damaged(10)`, and `mut game with { ... }`.

### 3.6 One form per case

Where a short form fits, the full form is an error whose hint gives the short one:

| Written | Hint |
|---|---|
| `x = x + e` (target is the left operand) | write `x += e` |
| `x = x.f(...)`, `x.a = x.a.f(...)` | write `mut x.f(...)`, `mut x.a.f(...)` |
| `x = x with { ... }` | write `mut x with { ... }` |
| one-line `mut x with { a = v }` | write `x.a = v` (or `mut x.a.f(...)`) |
| a long form of a method line inside `with` | write the method line |
| flat siblings `range.low = 1, range.high = 2` | nest them: `range with { low = 1, high = 2 }` |
| a nested block with one line | write the path |
| an update that sets every field with `=` lines | write the constructor: `Point(x = 3, y = 4)` |
| unpacking a method's result into its own receiver | write the `mut` form |
| `_ = print("x")` (nothing to discard) | write `print("x")` |
| `val _ = f()`, `var _ = f()`, `mut val _ = f()` | write `_ = f()` |
| `x++`, `x--` | write `x += 1` |
| a class without methods | write a record |

A one-line `with` that builds a new value, is returned, is an argument, or updates the receiver in a
method stays, because path assignment can do none of these. A `with` of several lines stays: it checks
invariants once, which separate path assignments do not. An update that sets every field but reads the
old value (`+=`, method lines, `.name`) stays, and so does a `with` on a class with body fields, whose
constructor would reset them. `x = x * 2 + 1` stays.

### 3.7 `match`

- **Narrowing.** Inside an arm of a `match` on a name, the name has the arm's case type. It is Kotlin's
  smart cast and the mechanism planned for proven facts. It applies to a parameter, a `val`, and a
  `mut val` until the arm rebinds it. A scrutinee that is not a name is not narrowed; bind it first.

  ```vera
  fn grown(shape: Shape): Shape = match shape {
      Circle -> shape with { radius += 1 }
      Rect -> shape with { width += 1 }
  }
  ```

- **Trait cases are records**: public fields, `with` from anywhere, automatic `Eq`, `Display`, and
  `hashCode`, as Java's sealed interfaces have records as their cases. They use the header form:
  `trait Shape { Circle(radius: Int), Rect(width: Int, height: Int), Empty }`. A class with its own
  state joins a closed trait with `has` instead; a trait that lists its cases holds records only.
- **Arms without braces.** An arm may be a single update or discard statement: rebinding, path
  assignment, compound assignment, a `mut` form, or `_ = ...`. A `val` is not allowed, and anything
  longer takes a block. Such arms have no value, so the `match` is a statement (or under `_ =`).

  ```vera
  match token {
      Word -> count += 1
      Space -> mut line.wrapped()
      End -> _ = log.flush()
  }
  ```

- **Renames put the new name on the left**, as everywhere else: `Rect(w = width, height) -> w * height`
  (today `Rect(width = w)`). A renamed local cannot take the name of another field of the same type, so
  a reversed rename is always caught with "write `w = width`". Patterns may leave fields out.

### 3.8 A new version and a result

```vera
record Random(seed: Int) {
    fn next(): (random: Random, value: Int) = ...
}

mut val rng = Random(42)
val roll = mut rng.next()
```

- **The `mut` form yields the rest.** A method whose result is a named record with exactly one field
  of its receiver's type is called with `mut`: the marker rebinds the root from that field, and the
  expression's value is the other field, or a record of the other fields. The new version is found by
  its type, so the caller's variable needs no particular name. It works on paths:
  `val card = mut game.deck.draw()`. Two fields of the receiver's type are an error that says to
  unpack.
- **Query plus update** stays the default idiom where it fits: `print(stack.top())`, then
  `mut stack.dropTop()`. On an immutable value the two calls cannot disagree. The `mut` form is for a
  result that is a by-product of computing the new version: a lexer's `next`, a map's `remove`, a
  random generator.
- **Unpacking only declares new names**, as in Kotlin, and binds by name:
  `val (quotient, remainder) = divide(a = 7, b = 2)`. Rebinding existing names in an unpacking is not supported for now; a top-level
  function that threads state keeps the record (`val next = step(world, input)`, then
  `world = next.world`) or becomes a method with the `mut` form.
- **A rename puts the new name on the left**: `val (quotient, r = remainder) = ...`. The left of `=`
  always gets the value, as in `val`, rebinding, `with` lines, constructor calls, and named arguments.
- **An unpacking names every field.** A field that is not wanted is written `_ = field`:
  `val (top, _ = stack) = stack.pop()`. Leaving a field out is an error; where it is a new version of a
  `mut val` receiver, the hint says to write `val top = mut stack.pop()`.
- **Reading one field of a method's result cannot drop a new version.** `stack.pop().top` is an error
  when the dropped fields include one of the receiver's type; the hint gives the `mut` form or
  `_ = stack`. `divide(a = 7, b = 2).quotient` stays. Only methods are covered: a top-level function
  has no receiver to recognise.
- **In a union.** A named-return record may be a member of a union return type:
  `fn number(): (rest: Input, value: Int) or ParseError`. How a caller takes it apart, and what `mut`
  does on it, belong to the union design (§7).
- A named-return record is a record: public fields, `with`, and automatic `Eq`, `Display`, and
  `hashCode`.

### 3.9 The discard rule

```vera
print("done")                // fine: the type is None
cache.lookup("a")            // error: Int or None is unused
_ = orders.save(order)       // explicit discard
```

- **On the static type.** An expression statement is an error unless its type is exactly `None`.
  `Int or None` and `None or SaveError` must be used, so a failure cannot be ignored by accident.
- **`_ = expression` is the only discard**, accepted without further questions. `_` is where a value is
  dropped (also `_ = field` in an unpacking) and never a name.
- **`_ =` with nothing to discard** is an error for now: `_ = print("x")` gets "nothing to discard;
  write `print("x")`". Allowing it later breaks no program.
- **`if` and `match` statements.** Every branch must be `None`; a branch that is not gets the
  unused-value error at its final expression. Branches are not compared with each other, so
  `if c { 1 } else { "a" }` as a statement reports two unused values, not a branch mismatch.
- **`_ = if` and `_ = match` accept any branch types**, because nobody uses the value. A branch with
  nothing to drop is fine: a `None` branch, a missing `else`, or an update arm. Where no branch has a
  value, it is the "nothing to discard" error.
- **Locals that are never read** are errors: `val saved = orders.save(order)` with no later use gets
  "variable saved is never used; write `_ = orders.save(order)`". Unpacked names count (the fix is
  `_ = field`), and so do pattern bindings (the fix is to leave the field out).
- **A new value that is never read** is an error too. Each value a name gets, by declaration or
  rebinding, must be read on some path afterwards. It catches the lost new version, the likeliest
  mistake for an engineer used to mutable objects:

  ```vera
  fn pay(account: Account) {
      mut val account
      print(account.balance)
      mut account.deposit(10)    // error: the new account is never read
  }
  ```

  For a parameter, the hint says that the caller's value does not change and that the function should
  return the new one. The analysis follows values through branches and loops. It also rejects a first
  value that is always overwritten; `val x = if ...` is the better form there.
- **Unused parameters are allowed.** A parameter is part of the function's contract, and a method may
  need it to fit an interface, which is checked structurally.
- **`main` returns `None` or `Int`.** `fn main()` exits with 0; the result of `fn main(): Int` is the
  exit code. Any other return type is an error, so no result is dropped silently.
- **Java results** need `_ =` like any other: `_ = list.add(x)`. Whether an import can mark a Java
  method's result as ignorable belongs to the interop design.

**Hints for an unused result.** They look only at types, print the whole statement, and each is an
acceptance criterion with a test:

| Unused result | Hint |
|---|---|
| The receiver's own type | write `mut account.deposit(10)` |
| The same on a path | write `mut game.player.inventory.add(item)` |
| A named record with one field of the receiver's type | write `val value = mut rng.next()` |
| A union | handle it with `match`, or write `_ = orders.save(order)` |
| Anything else | write `_ = divide(a = 7, b = 2)` |

Where a `mut` form would fit but the root is a `val`, the hint says to declare it `mut val`. Vera has no
marker for error types, so every union gets the `match` hint.

**Why for every result.** It catches every forgotten rebinding, every ignored error once errors are
union values (Go's classic bug), and line-continuation slips: `val value = 1` followed by `-2` on the
next line stops compiling silently. Zig has the same rule and the same `_ =` spelling; Swift and Rust
warn, Kotlin 2.3 has an experimental checker.

### 3.10 Services and Java objects

- **Services are the only place with `mut val` fields.** Long-lived changing state (a cache, a
  connection pool, a stateful test fake) lives in a service, which has an identity and changes in
  place, one caller at a time. Its fields hold ordinary values, and only the field is rebound:

  ```vera
  service InMemoryOrders {
      mut val saved: List<Order> = []

      fn save(order: Order) {
          mut saved.add(order)
      }
  }
  ```

  A stateful test fake is a service, so it keeps the signature of the interface it stands in for. The
  End-State Plan's write-back exception for `provide` is dropped. The rest belongs to the services
  design.
- **Java objects** have identity and may change, so the guarantees of this design cover Vera values
  only. The interop design has to keep Java objects apart, most naturally by treating them like
  services.

## 4. Alternatives considered

### 4.1 The mutation model

| Model | Example | For | Against |
|---|---|---|---|
| **A. Explicit rebinding** (chosen) | `mut counter.increment()` | Nothing happens out of sight; a method is a function; Java sees exactly what Vera does; no write-back machinery | A result plus a new version needs named returns |
| **B. Write-back** (Swift `mutating`) | `counter.increment()` on a `mut val` | Reads like Java and Kotlin; results come naturally | Looks like reference mutation; needs rules for mid-expression calls, exclusive access, and captured locals; Java cannot express it |
| **C. Write-back marked at the call site** (Hylo) | `&counter.increment()` | Every change is marked | A second kind of method; exclusive-access rules remain |
| **D. Update blocks only** | `x = { y = n1 }` | Nested, atomic data updates | Methods cannot change anything; no results |
| **E. Mutable objects with references** (Java, Kotlin) | `counter.count++` | Familiar | Shared mutable state, which the philosophy rules out |
| **F. Ownership and borrowing** (Rust) | `&mut counter` | In-place updates without copies | Lifetimes and borrowing are a non-goal |

Vera's `mut` marker looks like C at the call site but keeps A's meaning: `mut counter.increment()` is
`counter = counter.increment()`, and `increment` is an ordinary method that returns a new version.
What B and C would add costs:

1. **Mid-expression write-back.** `f(counter.increment(), counter)` depends on evaluation order.
2. **Places.** Write-back needs the compiler to track where a value lives, not just what it is.
3. **Exclusive access.** `merge(&a, &a)` overlaps. Swift enforces exclusivity partly at run time
   because of classes, globals, and escaping closures; Hylo, without references, rejects overlap
   statically. Either way it is a rule Vera does not need.
4. **Captured locals.** Swift forbids escaping closures from capturing `inout` parameters and a
   `mutating` method's `self`, and boxes captured `var`s on the heap. Under A, how lambdas use a
   `mut val` is a separate, smaller question (§7).
5. **Java interop.** Java cannot express write-back, so the API Java sees is model A anyway.

At run time, A and B both allocate a new object per update on the JVM. On a reference-counted backend
B guarantees in-place updates of a unique local, while A gets them dynamically, as Lean 4 and Koka do;
`x = x.f(...)` is the pattern they optimize.

**The aliasing argument.** Under B, `val b = a` followed by `a.increment()` leaves `b` unchanged, which
surprises Java engineers. Under A the line says `mut a.increment()`: `a` changes, and nothing else.

### 4.2 Spelling the update

| Spelling | For | Against |
|---|---|---|
| `x = { y = n1, z.a = n2 }` | Shortest | Kotlin engineers read it as assigning a lambda; `{` is wanted for lambdas; only rebinds |
| `x.copy(y = n1, z.a = n2)` (the first proposal) | Kotlin's name; looks like a call | Not a call: its argument names are paths, siblings are grouped, and invariants are checked once; it needs new grammar anyway; a nested update repeats every prefix (`x.y = x.y.copy(a = x.y.a.copy(b = ...))`) |
| `copy x { ... }` | Explicit source | A new hard keyword; writes `x` twice when rebinding |
| **`x with { ... }`** (chosen) | Reads naturally; Java's proposed spelling (JEP 468, a candidate since 2024 and on hold); blocks nest, so a prefix is written once; `.name` reads old values | A new keyword; Java's block runs statements in order, while every Vera line sees the old value |

Path assignment, compound assignment, and the `mut` marker make the common updates shorter than any of
these, so `with` is written only for updates of several fields.

### 4.3 Who may set a field

| Option | For | Against |
|---|---|---|
| Invariants only | No new concept | Cannot express "only the class changes this" |
| A marker such as `own val balance` | Field-level control | A new word; per field, not per type |
| Header fields settable by anyone, body fields owned (the first proposal) | No new word | An outside update of a header field bypasses what the class maintains; body state computed from header fields goes stale (review F1–F3) |
| **`record` and `class`** (chosen) | Data and state are different declarations; a record is a Java record; Kotlin closed the same hole per class (`@ConsistentCopyVisibility`) | A new keyword; a class needs methods for every change |

### 4.4 Discarded results

| Option | For | Against |
|---|---|---|
| Allow silently (Kotlin, Java) | No friction | Forgotten rebindings and ignored errors compile |
| Error only for methods returning their receiver's class | Targets the rebinding bug | Misses ignored errors and line slips |
| Opt-in per function (Rust `#[must_use]`) | Precise | Easy to forget; one more annotation |
| Warning (Swift) | Gentle | Vera has no warnings |
| **Every non-`None` result, with `_ =`** (chosen; Zig's rule) | Catches every case; one rule | `_ =` for calls made only for their effects, Java's above all |

Spelling: `val _ = f()` (Kotlin) and `var _ = f()` (Java 22) declare nothing, so Vera writes only
`_ = f()`, as Swift, Go, Zig, Rust, and C# do, and gives the others a hint.

### 4.5 A result together with a new version

| Option | Example | Against |
|---|---|---|
| Write-back (B) | `val top = stack.pop()` | All of §4.1's costs |
| Unpacking into existing names (the review) | `(stack, val top) = stack.pop()` | The caller's variable must have the field's name, or a rename that reads backwards (`(stack = undo, ...)`); a left-out field drops the new version silently |
| Two methods | `print(stack.top())`, then `mut stack.dropTop()` | Kept as the default idiom where it fits (§3.8) |
| Store the result in the object | `mut stack.pop()`, then `stack.popped` | State that only means something right after one call |
| **The `mut` form yields the rest** (chosen) | `val top = mut stack.pop()` | Methods only; a top-level function's result is unpacked |

### 4.6 Default values

| Option | For | Against |
|---|---|---|
| None; a preset function plus `with` | Nothing new | Covers records only; a new parameter breaks every caller; no overloads to fall back on |
| Fixed values only | Simple | Pushes cases like `end = text.length()` into special values |
| **Any expression, per call, reading earlier parameters** (chosen; Kotlin's rule) | Covers the real cases; avoids Python's evaluated-once trap | A default may do work the call does not show |

## 5. Interactions

- **Union types.** Explicit discard makes an ignored `Int or ParseError` a compile error. A named-return
  record may be a member of a union; how it is consumed comes with unions.
- **Proven facts and refinements.** `with` checks each new object once, which makes multi-field
  invariants usable. A built-in `with` is transparent to the prover: after `val b = a with { x = 1 }`,
  everything known about `a.y` holds for `b.y`; a method is opaque. Narrowing in `match` is the
  mechanism proven facts plan to use.
- **Generics.** `with` keeps the type of its root; whether it may change a type argument is deferred.
- **Effects.** A default's effects count as the function's own. Whether discarding a call without
  effects is an error waits for effects.
- **Services and concurrency.** Values are immutable, so tasks can share them without locks. A
  `mut val` local is never shared; a service changes in place, one caller at a time.
- **Lambdas.** Whether a lambda may use an outer `mut val` is deferred to the lambda design.
- **Collections.** Every update allocates. Lists and maps need persistent data structures on the JVM.
  Paths stop at collections until subscripts are designed; `[` stays free for them.
- **Java interop.** Java sees immutable types: records, and classes with a constructor, accessors for
  public fields, and methods that return new instances. A named-return record needs a stable, readable
  class name before Java can see one. Emitting a `CheckReturnValue` annotation could give Java tools
  the same check as the discard rule.
- **Pattern matching.** Narrowing, records as cases, arms without braces, and renames with the new name
  on the left (§3.7).
- **Traits and interfaces.** A trait-typed value has no `with`; a trait's required fields must be
  public; trait and interface methods have no defaults.

## 6. Costs and risks

1. **Syntax migration.** About 131 classes in the tests, every example in the guide, and the End-State
   Plan move to the header form. Mechanical, and cheapest now.
2. **Allocation per update.** Measured on OpenJDK 25 with C2: temporaries and named-return records
   inside one iteration are removed by escape analysis; an object carried from one loop iteration to the
   next is not, and costs 16 to 24 bytes and 1 to 2 ns per update of a small object. Collections
   dominate: a persistent vector copies one small array per level. Value classes (JEP 401) are the
   long-term answer, and every record and class already meets their rules.
3. **Discard friction.** Calls made only for their effects that also return a value need `_ =`. Java's
   collections and builders are the worst case until interop can mark results as ignorable.
4. **Strictness while writing code.** Unused locals and unread values are errors, so commenting out a
   line can break the one above it. A lenient checker for that phase is planned (§7).
5. **Data-flow analysis.** The unread-value rule follows values through branches and loops, which is
   more work than any check the compiler does today.
6. **Existing behavior changes.** `count = count + 1` becomes an error that says `count += 1`; patterns
   change from `Rect(width = w)` to `Rect(w = width)`; two lexical tests that rely on a value statement
   compiling (`-2` and `not True` on their own line) become tests of the discard error; tests with
   `fn main(): Int` change meaning when launched through the entry point.
7. **Kotlin habits.** Kotlin's `copy` re-runs body initializers and leaves body properties out of
   equality; Vera's `with` keeps body fields and `Eq` covers them. A pattern rename no longer looks like
   its constructor call. Each habit gets a hint.

## 7. Open questions and deferred decisions

1. **Lambdas and `mut val`**: not at all (Java's effectively final rule; recommended), read only, or
   read and rebind (Kotlin). Deferred to the lambda design.
2. **`with` changing a type argument**: recommended no. Deferred to the generics design.
3. **Named-return records in unions**: how a caller takes `(rest: Input, value: Int) or ParseError`
   apart, and what `mut` does on it; one possible answer rebinds only on success. Deferred to the union
   design.
4. **Discarding a call without effects** (`_ = add(a = 1, b = 2)`): deferred to the effects design.
5. **Ignorable Java results**: whether an import can mark a method's result (`list.add`) as ignorable.
   Deferred to the interop design.
6. **A lenient checker** used while writing code, which lets unused locals and similar strict rules
   slide. Planned in the roadmap.
7. **Rebinding in an unpacking** (`(world, val events) = step(world, input)`): left out for now; every
   program stays valid if it is added.
8. **Later loosening**, each compatible with existing programs: `_ =` with nothing to discard; defaults
   in trait and interface methods; a marker for constructor parameters that are not stored; computed
   fields (never spelled `transient`).
9. **Exit codes**: a `main` that can fail (`None or StartupError`) with errors as values, and a range
   type for exit codes, since only 0 to 255 reach the shell on Linux and macOS.
10. **Subscripts** (`list[index]`, `board[row, column]`) and paths into collections: the collections
    design.
11. **Function bodies under the one-form rule**: whether `{ return x }` is an error where `= x` fits.

## 8. Implementation plan

Each step ships with tests, guide updates, and its errors covered by `ErrorCoverageTests`. Hints that
name a later form arrive with that form.

1. **Header syntax.** Today's body fields move into the header, with no other change: parser, AST,
   grammar, the 131 test classes, the guide, and the reversed habit hints. Settle where `has` and
   `implements` go and the header form of trait cases.
2. **Records and visibility.** `record`, `public`, private by default, body fields with initializers
   and the consistency check, "a class needs a method", records as Java records, the private
   all-fields constructor.
3. **The discard rule.** `_ =`, the static-type rule, branches of `if` and `match` statements,
   `_ = if`, "nothing to discard", the spelling hints, and `main` returning `None` or an `Int` exit
   code.
4. **`with`.** Lines in field order, evaluation against the old value, grouping and nested blocks,
   method lines, `.name`, access along paths, the bare `with`, and the constructor rule.
5. **Short forms.** Path assignment, compound assignment, the `mut` marker, `mut x with`, and the
   one-form errors of §3.6.
6. **`match`.** Narrowing, trait cases as records, arms without braces, and renames with the new name
   on the left.
7. **Named returns.** Named-return records, the `mut` form that yields the rest, unpacking that names
   every field, and the `.field` rule.
8. **Unused locals and unread values**, with the data-flow analysis.
9. **Default values.**

Acceptance:

- A method returns a changed version and the caller keeps it with `mut account.deposit(10)`.
- Nested and multi-field updates are atomic and checked once; a swap in one `with` works.
- A class's fields cannot be set from outside, and the error says to call a method.
- Every hint of §3.6 and §3.9 has a test, including `mut game.player.inventory.add(item)` for an
  unused nested result.
- `val roll = mut rng.next()` keeps the new generator; `val (top) = stack.pop()` is an error.
- A lost new version of a parameter (`mut account.deposit(10)` as the last statement) is an error that
  says the caller's value does not change.
- `fn main(): Int` sets the exit code.

## 9. Decisions from the review

The review is [`mutation-design-review.md`](mutation-design-review.md). This section records the
walkthrough of its findings, step by step, with the reasons for each decision and the options left
behind; §1–§8 above are written from it. Finding numbers (F1–F21) and decision numbers refer to the
review. Step 1 was decided before `with` replaced `copy` in step 2, so read `copy` there as `with`.

### Step 1: classes, records, and visibility

- **Two declarations.** `record` is a data holder: every field and method is public, `copy` works
  from anywhere, and `Eq`, `Display`, and `hashCode` are automatic. On the JVM it is a real Java record.
  `class` has state of its own and manages it through methods: there is no outside `copy`.
- **Private and immutable by default.** In a `class`, every field and method is private unless marked
  `public`; nothing is ever mutable. `public` in a `record` is an error with a hint (redundant), and
  `private` anywhere gets "members are private unless marked `public`".
- **The header lists the fields.** Every header parameter is a stored field; there is no `val` in a
  header (a hint says to remove it). Parameters used only during construction are not supported; a
  top-level function computes them (`fn account(owner: String, pin: Int): Account = Account(owner,
  pinHash = hash(pin))`). A visible marker for them may come later if they turn out to be common.
- **Body fields are state with an initializer**, private unless `public`. Initializers may read header
  fields and earlier body fields and call top-level functions without effects, but no methods.
- **A record has no body fields**: its fields are exactly its header. A body field is state that
  `copy` keeps unless the call sets it, which only makes sense when the class controls every `copy`;
  in a record it would be a header field with a default value. A Java record cannot have other
  instance fields either.
- **Derived values are methods**, named for what they return: `fn area(): Int = width * height`,
  called `rect.area()`. Methods are named for what they do (`deposit`) or for what they return
  (`area`, `distanceTo`), as in the JDK; this is a convention for the guide, not a compiler check. The
  `()` shows that a value is computed, not stored. There are no computed fields for now: anything
  that reads like a field but is not stored cannot be set by `copy`, bound in a pattern, or compared
  by `Eq`. If they come later, they need a spelling other than `transient`, which Java engineers read
  as a stored field left out of serialization.
- **Consistency check inside a class:** a `copy` that sets a field read by a body field's initializer
  must also set that body field; otherwise the error suggests turning the body field into a method.
- **JVM:** a `class` gets a public constructor for the header fields and a private one for all fields.
- **Constructors are always public**; refinements reject illegal values.
- `Display` of a `class` prints its public fields; patterns outside a class bind only public fields;
  a trait's required fields must be implemented by public fields.
- **To discuss later:** default values for parameters. Subscripts (`list[index]`,
  `board[row, column]`) belong to the collections design, including whether named queries could
  use `[]`; until then `[` stays free.

### Step 2: updating values

- **`with` replaces `copy`.** `copy` is not an ordinary method: its argument names are paths, sibling
  paths are grouped, and the invariant is checked once. The full form of an update is a `with` block
  of path assignments:

  ```vera
  slider = slider with {
      range.low = 50
      range.high = 60
  }
  ```

  - Each line assigns a path relative to the root.
  - Lines follow field order (header fields, then body fields), as named arguments follow parameter
    order. Order never changes the result; it keeps sibling paths together and tells readers where
    to look. A line out of place is an error that names the right order.
  - Every right side is evaluated first, in order, and sees the old value, so a swap works:

    ```vera
    range = range with {
        low = range.high
        high = range.low
    }
    ```

  - One new value is then built, sharing what did not change, and its invariant is checked once.
  - Paths under the same field are grouped into one nested build (F6): a `with` that sets
    `range.low` and `range.high` builds one `Range` and checks it once, so "checked once" holds at
    every level, not only at the top.
  - It is an expression: `val moved = point with { x = 3 }` builds a new value, and it can be returned
    or passed as an argument.
  - Inside a class, a bare `with { ... }` updates the receiver:
    `fn deposit(amount: Int): Account = with { balance = balance + amount }`.
  - `with` is the spelling Java proposed in JEP 468 (`p with { x = 3; }`; a candidate since 2024,
    never targeted to a release and on hold, per the review's claim 5). Java's block runs statements in
    order; every line of Vera's sees the old value. Kotlin's scope function `with(x) { ... }` gets a
    hint.
- **Path assignment** is the short form. The statement `x.y.a.b = value` means
  `x = x with { y.a.b = value }`. The root must be rebindable (a `mut val` local, or a parameter after
  `mut val name`), and the path follows the access rules for update paths: from outside, every object
  whose field is set must be a `record`.
- **Method lines.** A line that is a path followed by a call replaces the path with the call's
  result: in `game with { player.inventory.add(item) }` the line means
  `player.inventory = game.player.inventory.add(item)`. The path ends at the first `()`, and a chain
  (`f.maximise().normalise()`) applies to the old value. The result must have the path's type.
  Arguments are read in the surrounding scope and see old values. Writing the long form inside a
  `with` is an error that says to write the method line. Outside a `with`, a bare call is still an
  unused result, so there is no hidden write-back.
- **The `mut` marker** is the statement form of a method line on a rebindable root (Hylo's design;
  the review kept `mut expr` free for it):

  ```vera
  // game = game with { player.damaged(10) }
  mut game.player.damaged(10)
  // account = account.deposit(10)
  mut account.deposit(10)
  ```

  - The root must be rebindable, and the call's result must have the type of what it is called on;
    the path ends at the first `()`, as in method lines.
  - `mut` reuses its meaning from `mut val`: this name changes. Every change stays visible on its
    line, and an unused result is still an error. When the method returns its receiver's type, the
    hint says to write the `mut` form ("damaged returns a new Player; write
    `mut game.player.damaged(10)` to keep it").
  - `mut x with { ... }` means `x = x with { ... }`, so a local is never written twice:

    ```vera
    mut game with {
        player.damaged(10)
        tick += 1
    }
    ```

    `x = x with { ... }` is an error that says to write `mut x with { ... }`. `with` as an expression
    stays for new values, returns, arguments, and the bare `with` in methods. Rebinding to an
    unrelated value (`game = step(game, input)`) stays.
  - Every update of a local is then one of four forms: `game.tick = 0`, `game.tick += 1`,
    `mut game.player.damaged(10)`, and `mut game with { ... }`.
  - Rejected: a bare `game.player.damaged(10)` as write-back. One line would mean three things by
    return type (rebind, unused result, plain call), a forgotten `val hurt =` would silently change
    `game`, and it would look exactly like Java's mutation.
- **Nested blocks.** A line can be a `with` on a path, so a shared prefix is written once:

  ```vera
  a = a with {
      b.c.d with {
          e = 1
          f.maximise()
      }
  }
  ```

  The inner block replaces `b.c.d` with its result, and its lines are relative to `b.c.d`. It is the
  grouping above written out and nests to any depth.
  - Lines that share a prefix must be one nested block on their longest shared prefix, and a path
    that shares nothing stays flat, so every set of changed paths has exactly one shape. Flat
    siblings (`range.low = 50` next to `range.high = 60`) are an error that says to write
    `range with { low = 50, high = 60 }`. `b.c.d.e` and `b.c.d.f` nest once, as `b.c.d with`; with a
    third line `b.x`, the block starts at `b` and `c.d` nests inside it.
  - A nested block with one line is an error that says to write the path instead (`b.c.d.e = 1`).
- **Scoping and `.name`.** The left side of a line is a path into the block's root, a label like a
  named argument. In expressions, bare names keep their usual meaning (locals, parameters, the
  current class's own fields), so nothing new comes into scope and nothing is shadowed. `.name` is
  the old value of that field of the innermost block's root:

  ```vera
  other with { health = .health + 10 }
  a = a with {
      b.c.d with {
          e = .e + .f
          f.maximise()
      }
  }
  ```

  - `.name` outside a `with` is an error. In a bare `with` in a method, `.balance` and `balance` are
    the same value, so `.balance` is an error that says to write `balance`.
  - A line that reads a bare name equal to its own label when the root is not the receiver
    (`other with { health = health + 10 }` in a `Player` method) is an error that says to write
    `.health`; to use the current object's own field there, bind it to a local first.
  - Lines never start with `.`, so a leading `.` still continues the previous line.
  - Precedent: Visual Basic's `With` (`.Total = .Price * .Quantity`). Bringing fields into scope
    (JEP 468, JavaScript's deprecated `with`) shadows names; `it` collides with lambdas and
    refinements.
- **Access along a path.** Each object whose field is set decides: a record's fields can be set by
  anyone, a class's only by code inside that class (also on other values of the class). Setting
  `game.player.position` builds a new `Player`, so from outside it is an error ("position is private
  to Player; call a method") even though `Point` is a record; a method line takes over:
  `game = game with { player.damaged(10), tick += 1 }`. Inside `Player`, `with { position.x = 3 }` is
  fine because `position` is its own field and `Point` a record; a path through another class stops
  there and needs that class's methods.
- **Compound assignment.** `x op= e` means `x = x op (e)` for `+=`, `-=`, `*=`, `/=`, and `%=`,
  wherever rebinding works: locals (`count += 1`), path assignment (`player.health -= 10`), and `with`
  lines (`e += .f`). It is a statement without a value and, like the operators, `Int` only.
  - No `++` or `--`: `x += 1` covers them (Swift removed them for the same reason). Their hint
    becomes "write `x += 1`".
  - One form per case: `x = x op e`, where the target is exactly the left operand, is an error that
    says to write `x op= e`, also for paths and for `e = .e + .f` in a `with`. `x = x * 2 + 1` stays.
    This changes current behavior, where `count = count + 1` is the only spelling.
- **Grammar.**
  - A path on the left of `=` is a statement: `name = value` rebinds, `name.a.b = value` is a path
    assignment. The parser's "field x cannot be rebound" error goes away; lowering checks the root
    (a `val` root says to declare it `mut val`) and access (a class's private field says to call a
    method).
  - `with` follows any expression and binds as tightly as `.` and calls, so
    `game.player with { health = 0 }` updates the value of `game.player`. A bare `with { ... }` in a
    class updates the receiver.
  - Lines are separated by newlines or commas, as trait cases are: `point with { x = 3, y = 4 }`.
  - `with` becomes a keyword; Kotlin's `with(x) { ... }` gets a hint.
- **One form per case.** A one-line `mut x with { a = v }` is an error that says to write the path
  assignment, or `mut x.a.method(...)` for a method line.
  `x = x.method(...)` and `game.player = game.player.damaged(10)` are errors that say to write
  `mut x.method(...)` and `mut game.player.damaged(10)`. A one-line `with` that builds a new value
  (`val moved = point with { x = 3 }`, a return, an argument) or updates the receiver in a method
  stays, because path assignment can do neither. A `with` of several lines also stays: it checks the
  invariant once, which separate path assignments do not.
- **Setting every field is construction.** An update that sets every field of a type without owned
  fields with plain `=` lines is an error that says to call the constructor:
  `point with { x = 3, y = 4 }` gets "write `Point(x = 3, y = 4)`", and a path assignment to a
  one-field record (`box.value = 5`) gets "write `box = Box(5)`". It applies to `with` blocks, nested
  blocks, `mut x with`, and path assignments. Lines that read the old value (`+=`, method lines,
  `.name`) stay, and so does a `with` on a class with owned fields, whose constructor would reset
  them.

### Step 3: `match`

- **Narrowing.** Inside an arm of a `match` on a name, the name has the arm's case type, so `with`
  works on trait cases (F5):

  ```vera
  fn grown(shape: Shape): Shape = match shape {
      Circle -> shape with { radius += 1 }
      Rect -> shape with { width += 1 }
  }
  ```

  It is Kotlin's smart cast and the mechanism the roadmap plans for proven facts. It applies to a
  parameter, a `val`, and a `mut val` (until the arm rebinds it). A scrutinee that is not a name is
  not narrowed; bind it to a `val` first. Rejected: a pattern that binds the whole object
  (`Circle as circle ->`), which is new syntax and a second name for the same value.
- **Trait cases are records**: all fields public, `with` from anywhere, automatic `Eq`, `Display`,
  and `hashCode`. Sum types (events, syntax trees, results, shapes) are data, and Java's own pattern is
  a sealed interface with records as its cases. A class that owns its state joins a closed trait
  through the other form (`class Session(...) has Connection`), which records can use too; a trait
  that lists its cases holds records only.
- **Arms without braces** (F8). An arm may be a single update or discard statement: rebinding, path
  assignment, compound assignment, the `mut` forms, or `_ = ...`:

  ```vera
  match token {
      Word -> count += 1
      Space -> mut line.wrapped()
      End -> _ = log.flush()
  }
  ```

  A `val` declaration is not allowed (it would end with the arm), and anything longer takes a block.
  Such arms have no value, so the `match` can only be a statement; using its value is the same error
  as using an `if` without `else`.

### Step 4: named returns

- **A new version and a result: the `mut` marker gives back the rest** (F11, F12). A method that
  returns a named record with exactly one field of its receiver's type is called with `mut`; the
  marker rebinds the root from that field, and the expression's value is the other field:

  ```vera
  record Random(seed: Int) {
      fn next(): (random: Random, value: Int) = ...
  }

  mut val rng = Random(42)
  val roll = mut rng.next()
  ```

  The new version is found by its type, not its name, so the caller's variable needs no rename
  (F11), and the new version cannot be left out by accident (F12): without `mut`, the expression is
  the whole record. With several other fields, the value is a record of them, unpacked as usual. It
  works on paths like every `mut` form: `val card = mut game.deck.draw()` rebinds `game` with the
  new deck. A method that returns just its own type is the plain `mut` form (`mut stack.dropTop()`).
  Two fields of the receiver's type (`split(): (left: Stack, right: Stack)`) are an error that says
  to unpack. Following the one-form-per-case rule, unpacking a method's result into its own receiver
  is an error that says to write the `mut` form.
- Query plus update stays the default idiom where it fits (F10): `print(stack.top())`, then
  `mut stack.dropTop()`. The `mut` form is for a result that is a by-product of computing the new
  version: a lexer's `next`, a map's `remove` returning the removed value, a random generator.
- **Unpacking only declares new names** (decision 6), as in Kotlin:
  `val (quotient, remainder) = divide(a = 7, b = 2)`. Rebinding existing names in an unpacking
  (`(world, val events) = step(world, input)`, the review's mix and C# 10's) is not allowed for now:
  it brings back the rename problem of F11, makes every name in the statement either new or rebound,
  and is unfamiliar to the audience. A top-level function that threads state keeps the record and
  rebinds from it:

  ```vera
  val next = step(world, input)
  world = next.world
  handle(next.events)
  ```

  or becomes a method, `val events = mut world.step(input)`. Every program written this way stays
  valid if rebinding in an unpacking is added later.
- **A rename puts the new name on the left** (decision 8). The left of `=` always gets the value, as
  in `val`, rebinding, `+=`, `with` lines, constructor calls, and named arguments, and as in Kotlin's
  name-based destructuring:

  ```vera
  val (quotient, r = remainder) = divide(a = 7, b = 2)
  ```

  `match` patterns change the same way, from `Rect(width = w)` to:

  ```vera
  Rect(w = width, height) -> w * height
  ```

  Building an object puts the field on the left because values go into it; taking one apart puts the
  local on the left because values come out of it. The cost is that a pattern no longer looks exactly
  like its constructor call, the ML and Rust habit. A renamed local cannot take the name of another
  field of the same record, so every reversed rename is caught: `Rect(width = w)` gets "write
  `w = width`". Named arguments keep `=` (Kotlin's spelling); `:` already means "has type". This
  changes the implemented pattern syntax, so the parser, tests, and language guide follow in the
  implementation. The author confirmed `w = width` for patterns after the misreading came up.
- **An unpacking names every field** (decision 7, F12). A field that is not wanted is written
  `_ = field`, which reads like the discard statement `_ = log.flush()`:

  ```vera
  val (top, _ = stack) = stack.pop()
  ```

  Leaving a field out is an error, so `val (top) = stack.pop()` cannot silently drop the new stack
  inside a loop that then never ends. Where the left-out field is a new version of a `mut val`
  receiver, the hint says to write `val top = mut stack.pop()`. Patterns in `match` may still leave
  fields out: they read an object that still exists, so nothing is lost.
- **Reading one field of a method's result cannot drop a new version** (F12). `stack.pop().top` is
  an error when the dropped fields include a field of the receiver's type, the one the `mut` form
  finds; the hint says to write `mut stack.pop()`, or to unpack with `_ = stack` when the new version
  is really not wanted. Other field reads stay: `divide(a = 7, b = 2).quotient`. The limit: only a
  method has a receiver to recognise, so a top-level function's `step(world, input).events` drops the
  new world without an error.
- **A named-return record may be a member of a union return type** (decision 9, F10). A fallible
  operation with two results needs it:

  ```vera
  record Input(text: String, position: Int) {
      fn number(): (rest: Input, value: Int) or ParseError = ...
  }
  ```

  It follows from the roadmap's rules that a union joins any types and that named-return records
  appear in return types. How a caller takes such a result apart belongs to the union design, which
  also decides what `mut` does on it; one possible answer is that `val value = mut input.number()`
  rebinds `input` only on success and has the type `Int or ParseError`.
- A named-return record is a record: all fields public, `with` from anywhere, and automatic `Eq`,
  `Display`, and `hashCode` (point 5 of step 2, which waited for this step).

### Step 5: the discard rule

- **The rule is on the static type** (review §5.7). An expression statement is an error unless its
  type is exactly `None`; what the value turns out to be at run time does not matter. A union that
  contains `None` is not `None`, so `Int or None` and `None or SaveError` must be used:

  ```vera
  print("done")             // fine: the type is None
  cache.lookup("a")         // error: Int or None is unused
  orders.save(order)        // error: None or SaveError is unused
  ```

  A failure therefore cannot be ignored by accident; it is handled or discarded with `_ = ...`.
- **`_ =` is accepted without further questions.** The author's principle: the type system should
  help, not annoy; someone who does not need a result just says so.
- **`if` and `match` statements** (review §5.8). Every branch must be `None`, and a branch that is
  not gets the unused-value error at its final expression. The branches are never compared with each
  other, so `if c { 1 } else { "a" }` as a statement reports two unused values and not a branch
  mismatch, as it does today.
- **`_ = if` and `_ = match` accept any branch types**, because nobody uses the value. The review
  wanted `_ =` inside each branch; the author rejected that.

  ```vera
  _ = if ready {
      cache.lookup("a")
  } else {
      queue.next()
  }
  ```

  A branch with nothing to drop is fine too: a `None` branch, a missing `else`, or an update arm
  (`Word -> count += 1`).
- **`_ =` with nothing to discard is an error for now**: `_ = print("x")` gets "nothing to discard;
  write `print("x")`", so there is one way to write the call. It applies where the static type is
  exactly `None`, and to a `_ = if` or `_ = match` where no branch has a value. The author wants to
  start strict and see whether it is a problem; allowing it later breaks no program. The known cost
  is that a function that stops returning a result breaks every caller that discarded it.
- **`_ = ...` is the only discard** (decision 14). `val _ = f()` (Kotlin), `var _ = f()` (Java 22), and
  `mut val _ = f()` are errors that say to write `_ = f()`. `_` is where a value is dropped, as in an
  unpacking's `_ = field`, and never a name.
- **`main` returns `None` or `Int`** (decision 17). A program is called from a command line, so it has
  to be able to report an exit code. `fn main()` is the short form, with exit code 0; the result of
  `fn main(): Int` is the exit code. Any other return type is an error. These are C#'s two forms. Today
  the entry point drops whatever `main` returns, which would be the one hole in the discard rule.
  Rejected: an `Int` in every program, because most would only write `return 0`, and `None` only,
  because nothing else in Vera can report an exit code. It concerns the entry point, so a `main` with
  parameters is an ordinary function. Later: a `main` that can fail (`None or StartupError`) with
  errors as values, and a range for exit codes, since only 0 to 255 reach the shell on Linux and macOS.
- **A local that is never read is an error** (decision 18; the review wanted it later). Otherwise
  `val saved = orders.save(order)` gets around the discard rule, and an unused `val` in production is a
  smell. The error says "variable saved is never used; write `_ = orders.save(order)`". It covers the
  names an unpacking declares, where the fix is `_ = field`, and the names a pattern binds, where the
  fix is to leave the field out.
- **Future: a lenient checker.** Strict rules like this one get in the way while code is being written.
  The answer is a separate checker that is used while writing and lets such things slide, not weaker
  rules in the compiler.
- **A new value that is never read is an error too.** Each value a name gets, by its declaration or by a
  rebinding, has to be read on some path afterwards. It catches the lost new version, the likeliest
  mistake under model A:

  ```vera
  fn pay(account: Account) {
      mut val account
      print(account.balance)
      mut account.deposit(10)   // error: the new account is never read
  }
  ```

  Where the name is a parameter, the hint says that the caller's value does not change and that the
  function should return the new one. The compiler follows values through branches and loops, which is
  more work than checking for unused names. It also rejects a first value that is always overwritten
  (`mut val x = 0` before an `if` that sets `x` in both branches); `val x = if ...` is the better form.
- **Unused parameters are allowed.** A parameter is part of the function's contract, and a method may
  need it to fit an interface, which is checked structurally: an exception for such methods would make
  the errors in a class depend on interfaces declared elsewhere. The cost is that a forgotten parameter
  in an ordinary function goes unnoticed.
- Deferred to the effects design: whether discarding a call without effects (`_ = add(a = 1, b = 2)`) is
  an error. Without effects the compiler cannot tell such a call.
- **Hints for an unused result** (review §5.7). They look only at types, name the whole statement, and
  each is an acceptance criterion with a test:

  | Unused result | Hint |
  |---|---|
  | The receiver's own type, root rebindable | write `mut account.deposit(10)` |
  | The same on a path | write `mut game.player.inventory.add(item)` |
  | A named record with one field of the receiver's type | write `val value = mut rng.next()` |
  | A union | handle it with `match`, or write `_ = orders.save(order)` |
  | Anything else | write `_ = divide(a = 7, b = 2)` |

  Where a `mut` form is suggested but the root is a `val`, the hint says that instead: "account is a
  `val`; declare it with `mut val account = ...`". Vera does not mark error types, so every union gets
  the `match` hint.

### Step 6: lambdas and `mut val`

- **Deferred to the lambda design** (decision 10, F17): whether a lambda may use a `mut val` from
  outside it. Vera has no lambdas yet, so nothing else depends on the answer. The options are: not at
  all, as Java's effectively final rule (the review's and the walkthrough's recommendation, which can be
  loosened later); read only; or read and rebind, as Kotlin, which makes the local a shared cell and
  lets two concurrent tasks change one name.

### Step 7: generics and default values

- **Deferred to the generics design** (decision 11, F18): whether `with` may change a type argument, so
  that `number with { value = "one" }` turns a `Tagged<Int>` into a `Tagged<String>`. The review and the
  walkthrough recommend that `with` always keeps the type, as Kotlin's `copy` does: a rebinding needs
  that anyway, and it can be loosened later.
- **Vera has default values** (decision 12), for function parameters and for record and class headers:

  ```vera
  record Window(title: String, width: Int = 800, height: Int = 600)

  val main = Window(title = "Main", width = 1024)
  ```

  They stay explicit: the call passes some values, and the others are written in the signature. They
  avoid Java's overloads, which Vera does not have, and let a parameter be added without breaking
  callers. A preset function plus `with` was the alternative; it covers records only.
- **A single unnamed argument fills the first parameter** that `|>` has not filled; any other single
  argument is named:

  ```vera
  fn connect(host: String = "localhost", port: Int = 80) { ... }

  connect("example.com")
  connect(port = 8080)
  ```

  Naming the first one (`connect(host = "example.com")`) stays an error, as naming a single argument is
  today. Rejected: unnamed only where the function has one parameter, because adding a parameter with a
  default would then break every call.
- **Parameters with defaults may stand anywhere**, as in Kotlin and Swift:
  `fn draw(x: Int, color: Color = Black, width: Int)`. Written arguments still follow parameter order,
  and those with a default may be skipped. Requiring defaults at the end catches no mistake, because
  arguments are named, and giving an existing parameter a default would move it and break its callers.
  With `fn f(a: Int = 1, b: Int)`, `f(2)` fills `a`; the error that `b` is missing says to write
  `f(b = 2)`.
- **A default is any expression**, evaluated at each call that leaves the argument out. It may read the
  parameters before it, as in Kotlin:
  `fn slice(text: String, start: Int = 0, end: Int = text.length()): String`. Fixed values only would
  push such cases into special values like `-1`. Once Vera has effects, a default's effects count as the
  function's own.
- **`with` never looks at defaults.** With `record Rect(width: Int, height: Int = width)`, setting
  `rect.width = 10` on `Rect(5)` leaves `height` at 5; path assignment and the `mut` forms work the same
  way. A default is used only when the object is built. A value that should track another one is a
  method, not a default (step 1).
- **No defaults in trait and interface methods for now.** A class's own method may have them and still
  fits; a call through the trait or interface passes every argument. A default in both places would give
  one method two defaults, depending on the type the object is seen as, and Kotlin's answer (forbidding
  them in overriding methods) would make an error in a class depend on an interface it does not name.
  Trait cases are records, so their headers may have defaults.

### Step 8: services, test fakes, Java results

- **Services are the only place with `mut val` fields** (decision 13, F16). Long-lived changing state (a
  cache, a connection pool, a stateful test fake) lives in a service, which has an identity and changes
  in place, one caller at a time; its fields hold ordinary values, and only the field is rebound:

  ```vera
  service InMemoryOrders {
      mut val saved: List<Order> = []

      fn save(order: Order) {
          mut saved.add(order)
      }
  }
  ```

  A `mut val` field in a class or record stays an error, and the hint points to services. The End-State
  Plan's write-back exception, where `provide` rebinds a local after every call, is dropped: it is the
  hidden write-back rejected in step 2, and it forces a fake's methods to return a new fake, so the fake
  no longer fits the interface it stands in for. The details belong to the services design.
- **Java results need `_ =` like any other** (decision 20, F21): `_ = list.add(x)`. Exempting Java calls
  would hide real failures such as `file.delete()` returning `false`. Until the interop design decides
  whether an import can mark a method's result as ignorable (`add` yes, `delete` no), code that uses
  Java collections and builders will need many `_ =`; that annoyance is the interop design's to solve.
- The guarantees of this design cover Vera values. A Java object has identity and may change, so the
  interop design has to confine Java objects, most naturally by treating them like services (F21).

### Step 9: the header migration and syntax to keep free

- **A class has at least one method.** A class owns the changes to its data, and it needs a method to
  make them; its members are private by default, so without one nothing can even read its fields. A
  class without methods is an error that says to write a record: `class Point(x: Int, y: Int)` gets
  "write `record Point(x: Int, y: Int)`". A class whose methods only read is fine; it hides its data. A
  record needs no body, so `record Point(x: Int, y: Int)` is a whole declaration.
- **The header syntax comes first, as its own step** (decision 15, review §6.5). Today's body fields
  move into the header with no other change, before records, `with`, and defaults, so their tests are
  not written in a syntax about to be replaced. About 131 classes in the tests and every example in the
  guide move; the hint for `class Point(val x: Int)` ("Vera declares fields in the class body") is
  reversed, and so is the guide's habit table. Small questions, such as where `has` and `implements`
  go, are settled in that step.
- **Syntax kept free** (decision 19) is settled by the earlier steps: `mut` before an expression is the
  `mut` marker (step 2), `_` is where a value is dropped (steps 4 and 5), and `[` stays free for
  subscripts in the collections design (step 1). `&` was kept free for Hylo-style call-site sugar,
  which the `mut` marker replaces; it keeps the lexer's hint ("Vera has no bitwise operators; for logic
  write `and`").
