# Day 22 — Composition Over Inheritance, For Real: Embedding, Method Sets, and Why Go Has No Virtual Dispatch

You come to Go from a world with two answers to "how do I share and specialize behavior." Java's answer is the class hierarchy: `extends`, `@Override`, and virtual dispatch by default — every non-`final` method call goes through a vtable, so a `Base` method calling `this.step()` lands in the subclass's override. Swift's answer is protocol-oriented: protocols with default implementations in extensions, value types, retroactive conformance. Go threw both away. There is no `extends`, no `super`, no `@Override`, no abstract class, no method overloading, and — the part that trips up everyone with an OOP background — **no virtual dispatch on concrete types at all.** This isn't a missing feature; it's a deliberate design stance, and understanding *exactly* where dispatch is static and where it's dynamic is the single most important mental model for writing Go that doesn't fight the language. Today is that model, built around the gotcha that turns a Spring developer's instinctive Template Method pattern into a silent bug.

## Embedding is delegation, not inheritance

Go's mechanism for reuse is **struct embedding**: you put a type into a struct without a field name, and its exported methods and fields get *promoted* to the outer type.

```go
type Logger struct{ prefix string }

func (l Logger) Log(msg string) { fmt.Printf("[%s] %s\n", l.prefix, msg) }

type Server struct {
	Logger      // embedded — no field name
	addr string
}

func main() {
	s := Server{Logger: Logger{prefix: "api"}, addr: ":8080"}
	s.Log("starting") // promoted: compiler rewrites this to s.Logger.Log("starting")
}
```

This *looks* like inheritance — `s.Log(...)` works as if `Server` "is a" `Logger` — but it is mechanically nothing of the sort. Promotion is pure syntactic sugar for delegation. `s.Log` is literally `s.Logger.Log`; the receiver is the embedded `Logger` value, **not** the `Server`. There is no subtype relationship: a `Server` is not assignable to a `Logger` parameter. The embedded type has zero knowledge that it's embedded. Contrast Java, where a subclass instance *is* a supertype instance and the superclass's methods can be dispatched back into the subclass. In Go, the embedded value is a self-contained component the outer struct happens to forward to — closer to Lombok's `@Delegate` than to `extends`.

This is the first paradigm shift to internalize: **embedding composes implementations; it does not establish identity or a hierarchy.** When you need the "is-a" / polymorphism part, that's a separate tool — interfaces — and it's the *only* place Go gives you dynamic dispatch.

## Method sets: the rule that governs everything

Before the dispatch gotcha, the prerequisite is **method sets**, because they decide both what satisfies an interface and what gets promoted through embedding. The rule:

- The method set of a value type `T` contains methods with **value receivers** (`func (t T)`).
- The method set of a pointer type `*T` contains methods with **value *and* pointer receivers** (`func (t T)` and `func (t *T)`).

The asymmetry exists because Go can always take the address of an addressable value to call a pointer method, but it can't manufacture a pointer from an arbitrary value (e.g., one stored in an interface or a map). The production consequence is the classic interface-satisfaction surprise:

```go
type Stringer interface{ String() string }

type Track struct{ Title string }
func (t *Track) String() string { return t.Title } // POINTER receiver

func main() {
	var s Stringer
	s = &Track{"Blinding Lights"} // ✅ *Track's method set includes String()
	s = Track{"Blinding Lights"}  // ❌ compile error: Track does not implement Stringer
	_ = s
}
```

`Track` (value) does not satisfy `Stringer` because `String` has a pointer receiver. This bites constantly when you store values in a `[]Stringer`, return a `Track` (not `*Track`) from a constructor, or range over a map of values. The mirror gotcha — pointer receivers mutating a *copy* — is why the convention is: if any method needs a pointer receiver, give *all* methods pointer receivers, and pass the type around as `*T`. Embedding inherits this rule: embed `Logger` by value and the outer type's value gets `Logger`'s value-receiver methods; embed `*Logger` and it gets both sets.

## The gotcha: embedding gives you no override, no `super`, no virtual dispatch

Here is the trap. In Spring you write an abstract base with a *template method* that calls overridable hooks:

```java
abstract class AbstractProcessor {
    public final void process() { validate(); doWork(); }   // template method
    protected void validate() { /* default */ }
    protected abstract void doWork();                        // subclass fills in
}
class OrderProcessor extends AbstractProcessor {
    protected void doWork() { /* order-specific */ }
}
```

`process()` calls `doWork()` and — because Java dispatches virtually — lands in `OrderProcessor.doWork()`. Now the instinctive Go translation via embedding:

```go
type BaseProcessor struct{}

func (b BaseProcessor) Process() { b.validate(); b.doWork() } // "template method"
func (b BaseProcessor) validate() { fmt.Println("base validate") }
func (b BaseProcessor) doWork()   { fmt.Println("base doWork (should be overridden!)") }

type OrderProcessor struct {
	BaseProcessor // embed to "inherit" Process()
}

// "Override" doWork on the outer type:
func (o OrderProcessor) doWork() { fmt.Println("order doWork") }

func main() {
	o := OrderProcessor{}
	o.Process()
	// PRINTS:
	//   base validate
	//   base doWork (should be overridden!)   ← NOT "order doWork"
}
```

`o.Process()` promotes to `o.BaseProcessor.Process()`, whose receiver is the *embedded `BaseProcessor`*. Inside `Process`, `b.doWork()` is a call on that `BaseProcessor` value — which has no idea `OrderProcessor` exists. There is no vtable, no virtual dispatch, no back-reference from the embedded value to the embedder. `OrderProcessor.doWork` doesn't *override* anything; it merely *shadows* the promoted name when called as `o.doWork()` directly. The Template Method pattern is structurally impossible to express through embedding. This is not a bug in your code — it's Go telling you the pattern itself is wrong here.

The idiomatic fix is to invert the dependency: dynamic behavior must travel through an **interface**, because interfaces are the only construct that dispatches dynamically.

```go
type Worker interface{ doWork() }

type Processor struct{ w Worker } // inject the varying behavior

func (p Processor) Process() {
	fmt.Println("validate")
	p.w.doWork() // dynamic dispatch through the interface → the real implementation
}

type OrderWork struct{}
func (OrderWork) doWork() { fmt.Println("order doWork") }

func main() {
	p := Processor{w: OrderWork{}}
	p.Process() // validate / order doWork  ✅
}
```

This is "favor composition over inheritance" stated as a hard language rule rather than a guideline: the static part (shared code) is embedded or called directly; the polymorphic part is an interface field you compose in. It's the same strategy-injection shape as the functional-options lesson you liked — behavior passed in, not inherited down.

## The Swift mirror: same surprise, opposite direction

Because you know POP, here's the contrast that makes Go's choice click. Swift protocol extensions have the *inverse* gotcha. A method that's a **protocol requirement** dispatches dynamically (witness table); a method declared *only* in a protocol extension (not in the requirement list) dispatches **statically** based on the *compile-time* type. So a conforming type that "overrides" an extension-only method gets bypassed when the value is held as the protocol type — Swift calls the extension's version, surprising you in the opposite way Go did. Java is the consistent one: virtual by default everywhere, which is exactly why `@Override` and `final` exist as guardrails, and why `equals`/`hashCode` + Liskov are perennial hazards — the dispatch is so automatic that getting substitutability wrong is easy.

Go sidesteps the entire Liskov-substitutability minefield by not having implementation inheritance at all. There's no fragile base class problem, no diamond, no constructor-ordering surprise, no "did I remember to call `super`." The cost is that you give up the convenience of `process()` reaching back into a subclass — and you pay it by being explicit: state the varying behavior as an interface and inject it. Once you stop reaching for `extends`, Go's dispatch rules become boringly predictable: **method calls on concrete types are always static; the only dynamic dispatch in the language is a call through an interface value.** That single sentence resolves nearly every "wait, which method runs?" question.

## A note on the rest of the OOP toolbox

Two quick mappings while the model is fresh. **Overloading** doesn't exist — Go has no `process(int)` / `process(string)`; you use distinct names (`ProcessByID`, `ProcessByName`) or a variadic/options API. The language designers consider overloading a readability and dispatch-complexity tax not worth paying, and its absence is *why* method sets and dispatch stay simple. **`super`** has a narrow, honest substitute: because promotion is just delegation, an outer method can explicitly call the embedded one by name — `func (o OrderProcessor) Process() { o.BaseProcessor.Process(); /* extra */ }` — which is the *only* "call the base" you get, and notably it still won't make the base's internal calls dispatch to the outer type. That explicitness is the whole point.

## Summary

- **Embedding is delegation, not inheritance.** Promoted methods/fields are sugar for `outer.embedded.Method()`; the receiver is the embedded value, there's no subtype relationship, and the embedded type doesn't know it's embedded (think Lombok `@Delegate`, not `extends`).
- **Method sets are the master rule.** Value type `T` → value-receiver methods only; pointer `*T` → both. This decides interface satisfaction (the "value doesn't implement the interface" surprise) and what embedding promotes. Convention: if one method needs a pointer receiver, give all of them pointer receivers and pass `*T`.
- **There is no virtual dispatch on concrete types.** The Template Method pattern silently breaks: a promoted base method calling `b.doWork()` runs the *base's* `doWork`, never the embedder's — embedding shadows names, it does not override. No `super`, no vtable, no back-reference.
- **Interfaces are the only dynamic dispatch.** Polymorphism lives there and only there. Replace inheritance-with-hooks by injecting the varying behavior as an interface field (strategy injection) — the static part is embedded/called directly, the polymorphic part is composed in.
- **The Swift mirror:** protocol-extension-only methods dispatch *statically* (the inverse surprise); Java is virtual-by-default (hence `@Override`/`final` and the Liskov hazards). Go avoids the entire implementation-inheritance minefield by omitting it — at the cost of being explicit.
- **Overloading is absent** (distinct names or options instead), and the only `super` is an explicit `o.Embedded.Method()` call — which still won't re-dispatch into the outer type.

**Next up:** Day 23 — what replaces `enum` and sealed class hierarchies: `iota` and its traps, "sealed" interfaces for algebraic data types (sum types) via an unexported marker method, modeling a closed set of message variants for a Kafka payload, and how Go fakes exhaustiveness checking without compiler support.
