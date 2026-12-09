# Closures and Captured Variables

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC02-Scope-Namespaces-Closures-and-Binding |
| Position | Module 08/26 · Category 275/309 · Subcategory 03/04 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

Imagine that a data-processing application needs two transformation rules. One multiplies an input by two; the other multiplies an input by three. Writing two nearly identical functions is possible. Passing the factor every time is also possible. But when a factor is selected once and then reused for many calls, another design is useful: create a function that already knows the factor, and give that configured function to the code that needs it.

A **closure** is a function that retains access to bindings in its lexically enclosing function scopes. It makes it possible to separate configuration time from invocation time. In this lesson, you will learn what Python retains, why a returned nested function can still use its enclosing variables, and how to test whether separate configured functions are genuinely independent.

You will not need a framework, an AI model, or an external service. All examples are small Python programs. Their purpose is to teach engineering behavior that later matters in validation systems, data pipelines, model-serving adapters, and reusable business rules.

### 1.1 Prerequisites

Review Module 02's object identity, mutability, and collection behavior; Module 03's control flow and execution tracing; and Module 04's previous lessons on functions and return values (01), default evaluation (02), argument binding and object sharing (03), argument kinds (04–05), state and lifetime (06), and lexical name resolution (07). The most important prerequisite is the ability to distinguish a name from the object it refers to.

Before proceeding, answer these diagnostic questions without running Python:

- Does assigning `second = first` create a new object?
- Does returning an object require the function's execution frame to remain active?
- Does a nested function look up names in the locals of whichever function happens to call it?
- If two function invocations receive the same list, can they affect the same object?

If any answer is uncertain, revisit Files 03, 06 and 07. You should be able to draw a reference diagram before reasoning about closures. No advanced OOP, decorators, generators, asynchronous programming or formal DSA is required here.

### 1.2 Learning objectives and study sequence

After completing the theory and independent activities, you should be able to:

1. Distinguish a nested function, a returned function, a closure, and a function factory.
2. Identify local variables, captured free variables, and module globals.
3. Trace the creation and invocation of a closure, including after the outer function returns.
4. Explain the difference between retained bindings and copied values.
5. Predict the independence or sharing of captured state across function objects and factory calls.
6. Inspect a closure's selected captured values without modifying interpreter internals.
7. Implement `make_multiplier(n)`, configure factors 2 and 3, and test them independently.
8. Compare closures with explicit parameters and module state, and choose a suitable interface.
9. Verify a closure using normal, boundary, negative, replay and isolation cases.

Follow this process: read → predict → draw → execute → compare → repair → independently implement → explain. The later lesson `12-nonlocal-and-late-binding-pitfalls.md` owns deliberate enclosing-name rebinding and loop-created closure corrections. Here we introduce only the binding semantics necessary to understand why closure state persists.

## 2. Nested functions and returning a function

A nested function is defined within another function. Its definition executes when control reaches the inner `def` during the outer invocation. The definition creates a function object and binds the inner name. It does not execute the inner body. This is the same distinction between definition and invocation learned in File 01, now applied inside another function.

**D01 — Defining, invoking and returning are different operations.** Predict the order of the printed lines.

```python
def prepare():
    print("outer started")

    def greet():
        print("inner called")
        return "ready"

    print("outer returning")
    return greet


operation = prepare()
print("factory finished")
print(operation())
```

Expected output:

```text
outer started
outer returning
factory finished
inner called
ready
```

The outer function has completed before `operation()` starts. The name `operation` refers to the returned function. Notice the missing parentheses in `return greet`. Returning `greet()` would invoke the inner function immediately and return its result instead. Neither approach is inherently wrong; they implement different contracts.

| Expression | Meaning |
|---|---|
| `greet` | The function object itself |
| `greet()` | Invoke it now and obtain its result |
| `return greet` | Give the caller a callable object |
| `return greet()` | Give the caller the result of the invocation |

This nested function uses no enclosing function variable in its body. It therefore has no captured enclosing bindings. Being nested or returned does not by itself make a function a closure in the sense used in this lesson.

**D02 — Nesting alone does not imply capture.**

```python
def make_constant():
    unused = 99

    def constant():
        return 7

    return constant


first = make_constant()
second = make_constant()
print(first(), second())
print(first is second)
print(first.__closure__ is None)
```

Expected output:

```text
7 7
False
True
```

Two separately executed definitions create different function objects. `unused` is not used by `constant`, so the returned function has no closure cells for it. We use `__closure__` only as a diagnostic here. Do not build application contracts around internal storage or object addresses.

## 3. What a closure captures

Recall lexical scope from File 07. When a function body refers to an enclosing function's binding without making that name local, Python can arrange access to the enclosing binding. The inner function can retain that access after the invocation that established the binding has returned.

**D03 — A minimal closure factory.**

```python
def make_multiplier(n):
    def multiply(value):
        return n * value

    return multiply


double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5))
print(triple(5))
print(double(-2), triple(-2))
print(double(0), triple(0))
```

Expected output:

```text
10
15
-4 -6
0 0
```

`n` is local to each call of `make_multiplier`. In `multiply`, `value` is local, but `n` is a free variable supplied by the enclosing function. The returned function retains access to that enclosing binding. There is no module-level `n` needed to compute the result.

A **function factory** is a function whose purpose is to construct and return a function (or functions). Here `make_multiplier` is the factory, while `double` and `triple` name the configured operations. A factory may return an existing function or construct one without capture; the terms factory and closure are not interchangeable. A closure is also not necessarily returned: it can be used inside the outer function while that function is still active.

### 3.1 Creation and invocation are two phases

```text
Configuration phase                         Invocation phase
-------------------                         ----------------
make_multiplier(2)                         double(5)
    bind n to 2                                 bind value to 5
    create multiply                             obtain captured n (2)
    attach access to n                          compute 2 * 5
    return multiply                             return 10
```

The factor is established at configuration time. Multiplication happens at invocation time. Nothing is multiplied simply by creating `double`. Separating these phases makes it possible to validate stable configuration once and per-call inputs every time.

| Step | Active function | Local binding established | Retained binding | Observable result |
|---|---|---|---|---|
| 1 | `make_multiplier(2)` | `n → 2` | Not yet returned | none |
| 2 | outer body | `multiply → F2` | F2 can read `n → 2` | none |
| 3 | module | `double → F2` | F2 still accesses n | no multiplication |
| 4 | `make_multiplier(3)` | new `n → 3` | F3 can read its own n | none |
| 5 | module | `triple → F3` | separate bindings | no multiplication |
| 6 | `double(5)` | `value → 5` | F2 reads 2 | 10 |
| 7 | `triple(5)` | `value → 5` | F3 reads 3 | 15 |

F2 and F3 are diagram labels, not actual Python identifiers or memory addresses. Repeated calls to `double` create new local `value` bindings, while its captured factor remains accessible. The input is not automatically retained after each call; this implementation has no reason to keep it.

### 3.2 Free variable terminology

| Name in D03 | Role |
|---|---|
| `n` in the outer function | Parameter; local binding referenced by a nested function |
| `n` in the inner function | Captured free variable |
| `value` in the inner function | Ordinary local parameter |
| `multiply` in the outer function | Local name for a function object |
| `double`, `triple` in the example | Module-level references to returned functions |

The language reference uses free variable more broadly for a name used but not defined in a block. In closure introspection, free-variable metadata identifies names supplied through closure cells, not ordinary global or built-in references. Keep these meanings distinct. Global names are obtained from the function's defining module, not stored as closure cells merely because they occur in the body.

## 4. Captured bindings, cells and object lifetime

Think of a cell as a small container that lets nested functions refer to an enclosing binding. This is a conceptual representation of Python's exposed closure-cell mechanism, not a diagram of physical memory. The cell refers to an object; the closure retains the cell. Python need not retain the outer invocation's complete active execution frame or all its locals merely to keep the captured name available.

```text
module namespace                retained closure environment
----------------                ----------------------------
double ──► function F2 ───────► cell for n ──► integer 2
triple ──► function F3 ───────► cell for n ──► integer 3

Each invocation: new local value ──────────► supplied input object
```

The fact that a function has returned says something about control flow, not that every object reachable through the returned object is destroyed. An enclosing parameter can remain accessible through the closure. When a function and its retained objects are no longer reachable, those objects may become eligible for collection if nothing else references them. Do not assume immediate collection, a particular memory address, or a particular garbage collector implementation.

**D04 — Inspect the binding without editing it.**

```python
def make_multiplier(n):
    def multiply(value):
        return n * value

    return multiply


first = make_multiplier(2)
second = make_multiplier(3)
print(first.__code__.co_freevars)
print(first.__closure__[0].cell_contents)
print(second.__closure__[0].cell_contents)
print(first.__closure__[0] is second.__closure__[0])
print(first(4), second(4))
```

Expected output:

```text
('n',)
2
3
False
8 12
```

`co_freevars` names the free variables of the function code; `__closure__` contains the corresponding cells, or is `None` when there are no cells. A cell's `cell_contents` exposes its current contents. Reading it is useful in this synthetic diagnostic. Do not write to it or mutate a captured object through inspection to implement application logic. In general, a cell can be empty; blindly reading its contents can raise an error. Our example creates a bound `n` before returning, so this situation does not arise.

**D05 — An object remains alive through the returned function.**

```python
def make_label_reader():
    label = ["batch-A"]

    def read_label():
        return label[0]

    return read_label


reader = make_label_reader()
print(reader())
alias = reader
del reader
print(alias())
```

Expected output:

```text
batch-A
batch-A
```

Deleting `reader` removes one name. `alias` still refers to the function, and the function retains access to its captured list. The example shows reachability, not collection timing. In production, a long-lived callback may retain a large dataset or service object; prefer capturing only the data necessary for the operation. Do not rely on deleting one variable name as proof that resources have been released. Explicit resource cleanup will be developed later in the curriculum.

## 5. Lexical binding versus caller locals and module globals

The enclosing scope is determined by source nesting, not by the call stack's current caller. This is the foundation of File 07 applied to functions that escape their creation context. The closure need not be invoked from the place that created it.

**D06 — Caller-local shadowing does not replace a captured binding.**

```python
factor = 100


def make_multiplier(factor):
    def multiply(value):
        return factor * value

    return multiply


def invoke(operation):
    factor = 999
    return operation(4)


configured = make_multiplier(2)
print(invoke(configured))
print(factor)
```

Expected output:

```text
8
100
```

The module's `factor` and `invoke`'s local `factor` are irrelevant to the selected enclosing binding. A developer debugging this result should locate the function's definition and the factory call that produced it, not search the caller for a similarly named variable.

**D07 — A global reference is not an enclosing capture.**

```python
RATE = 4


def make_rule():
    def apply(value):
        return value * RATE

    return apply


rule = make_rule()
print(rule(2))
RATE = 7
print(rule(2))
print(rule.__closure__ is None)
```

Expected output:

```text
8
14
True
```

This nested function reads a global binding. It does not capture `RATE` in an enclosing cell, so changing the module binding affects its later behavior. The uppercase spelling is a convention, not enforcement of immutability. The example deliberately changes a global to reveal the dependency; it is not recommended as a business-rule design. If a policy version or threshold must be stable, configure it explicitly and test that the implementation does not secretly depend on module state.

### 5.1 Capture is not a frozen snapshot

A closure retains access to a binding, not a general-purpose frozen copy of all its values at definition time. Even with an immutable object, the outer function can assign a different object to its local binding before returning. The inner function will use the object the binding refers to when the inner body evaluates the name.

**D08 — Change the enclosing binding before returning.**

```python
def make_reader():
    label = "draft"

    def read():
        return label

    label = "approved"
    return read


read_label = make_reader()
print(read_label())
```

Expected output:

```text
approved
```

This is enough to disprove the claim that a closure always copies its value when `def` executes. File 12 will examine deliberate rebinding from inside a nested function and loop-created closure pitfalls. Do not solve those cases yet. Here your task is to understand which binding survives and when it is read.

## 6. Independent factory calls, aliases and shared objects

A central engineering question is not simply whether a closure exists. It is whether two operations share a binding, share an object, or are independent. Those are different relationships.

When a factory establishes a captured local parameter, each invocation has its own binding. That does not mean the referenced object is always different. Two calls can bind two separate cells to the same mutable list. Similarly, two inner functions created by one outer call can refer to the same cell. A function alias, meanwhile, is another name for the very same function object.

**D09 — Two closures from the same invocation share one list.**

```python
def make_notes():
    notes = []

    def add(note):
        notes.append(note)

    def read():
        return notes.copy()

    return add, read


add_a, read_a = make_notes()
add_b, read_b = make_notes()
add_a("first")
add_a("second")
add_b("other")
print(read_a())
print(read_b())
print(add_a.__closure__[0] is read_a.__closure__[0])
print(read_a.__closure__[0] is read_b.__closure__[0])
```

Expected output:

```text
['first', 'second']
['other']
True
False
```

`add_a` and `read_a` are distinct functions but both access the same enclosing `notes` binding. The call to `append` mutates the list; it does not rebind `notes`. The separate outer call for B allocates another list. `read()` returns a shallow copy, so callers do not receive the internal list itself. For strings this suffices; a shallow copy is not deep isolation for arbitrary nested objects.

```text
add_a ──┐
        ├─► cell A ─► ['first', 'second']
read_a ─┘
add_b ──┐
        ├─► cell B ─► ['other']
read_b ─┘
```

The exercise is a deliberately tiny stateful example. It lacks bounds on the number of notes and is not a production log or durable store. Run only these few fixed inputs. Later lessons will cover intentional state updates and alternative state models.

**D10 — Separate cells can still share a caller-owned list.**

```python
def make_reader(items):
    def read():
        return len(items)

    return read


shared = [10]
read_a = make_reader(shared)
read_b = make_reader(shared)
print(read_a(), read_b())
shared.append(20)
print(read_a(), read_b())
print(read_a.__closure__[0] is read_b.__closure__[0])
print(read_a.__closure__[0].cell_contents is shared)
print(read_b.__closure__[0].cell_contents is shared)
```

Expected output:

```text
1 1
2 2
False
True
True
```

This distinction matters in AI engineering. Two preprocessing callbacks may be constructed separately while receiving the same mutable configuration dictionary. Editing that dictionary may change the behavior of both. Separate function objects and separate cells do not prove isolation of captured data. Test the behavior under mutation of the original configuration if isolation is required.

**D11 — Aliasing a closure does not create an independent closure.**

```python
def make_buffer():
    values = []

    def record(value):
        values.append(value)
        return len(values)

    return record


first = make_buffer()
alias = first
other = make_buffer()
print(first is alias, first is other)
print(first(10), alias(20), other(30), first(40))
```

Expected output:

```text
True False
1 2 1 3
```

The example is not a recommended unbounded buffer implementation. It demonstrates how aliasing can make a supposedly independent consumer share retained state. Make a new factory invocation when independent configuration or state is required; separately verify whether any supplied objects are shared.

| Situation | Cells | Referenced objects | Consequence |
|---|---|---|---|
| Separate multipliers with immutable integers | separate | immutable factors; identity may coincide for equal values | behavior independent of other factory calls |
| Two readers built from one list | separate | same list | changes visible to both |
| Two functions created by one call using the same local | shared | same binding's object | intentionally shared state |
| `alias = operation` | same function | same environment | no new isolation |

## 7. Designing safe captures and explicit configuration

A closure can make code easier to reason about when the captured data is small, stable and well documented. It can make code harder to reason about when it hides changing global state or retains an object whose ownership is unclear. The choice is an engineering decision, not a requirement to use functional programming everywhere.

### 7.1 Snapshot versus live view

If the caller expects a rule to reflect later changes to its configuration, a documented live reference may be appropriate. If the caller expects the rule to represent the configuration supplied at creation time, make an appropriate snapshot or capture only validated immutable components. Do not copy blindly: copying a large object can be expensive, and copying an outer container may leave inner objects shared.

**D12 — Capture a single immutable configuration value.**

```python
def make_prefix_rule(config):
    prefix = config["prefix"]

    def render(name):
        return prefix + name

    return render


settings = {"prefix": "A-"}
render_a = make_prefix_rule(settings)
settings["prefix"] = "B-"
render_b = make_prefix_rule(settings)
print(render_a("42"))
print(render_b("42"))
```

Expected output:

```text
A-42
B-42
```

The factory extracts the string rather than capturing the whole dictionary. Changing a dictionary entry to another string does not modify the original string object. This demonstration assumes a valid dictionary containing a string; a production implementation must validate that input. In contrast, extracting a list from the dictionary would still retain a shared mutable list unless additional measures were taken.

A more elaborate object-copying strategy is not necessary for a small immutable configuration. File 03 established shallow copying and object sharing; apply those concepts here. If there are nested mutable values, define which parts must remain stable and choose a deliberate representation, such as a tuple of validated immutable scalars. A tuple containing lists would not itself guarantee that its contents cannot change.

### 7.2 Read-only inspection

**D13 — Observe selected names with `inspect.getclosurevars()`.**

```python
import inspect

BONUS = 10


def make_rule(factor):
    def apply(value):
        return abs(value) * factor + BONUS

    return apply


rule = make_rule(2)
info = inspect.getclosurevars(rule)
print(info.nonlocals["factor"])
print(info.globals["BONUS"])
print(sorted(info.builtins))
print(rule(-3))
```

Expected output:

```text
2
10
['abs']
16
```

`inspect.getclosurevars` reports current external references for a Python function or method, grouped into enclosing bindings (`nonlocals`), module globals, built-ins and unbound names. The field name `nonlocals` does not mean that a `nonlocal` statement was used. This is a debugging observation, not a proof of all possible runtime effects; it does not execute every branch or prove the behavior of other functions called by the body. Avoid printing entire namespaces or closure contents in real systems, because they may contain credentials, private configuration, or customer data. Observe only approved synthetic keys and values.

## 8. Choosing an interface: explicit parameter, closure or shared state

Consider a scalar transformation `value * factor`. If factor varies for every request, an ordinary two-argument function often provides the clearest contract. If it is selected once per pipeline or consumer, the configured operation can be convenient. If multiple independently configured consumers must coexist, a mutable module-level factor is a poor default because one consumer can change the other's behavior.

**D14 — Compare explicit arguments and configured operations.**

```python
def multiply(value, factor):
    return value * factor


def make_multiplier(factor):
    def apply(value):
        return multiply(value, factor)

    return apply


print(multiply(6, 2))
configured = make_multiplier(2)
print(configured(6))
print(configured(7))
```

Expected output:

```text
12
12
14
```

Both styles compute the same arithmetic. The factory delegates to a reusable ordinary function but has a dependency on the module binding `multiply`. Capturing the factor alone does not guarantee deterministic behavior if the helper can change or has side effects. Design and review both the captured dependencies and any globals or external resources used by the inner function.

| Design | Suitable when | Main trade-off |
|---|---|---|
| Explicit arguments | Configuration changes frequently or callers must see every input | More parameters at repeated call sites |
| Closure with stable scalar configuration | Configuration is reused many times and callers need a simple invocation | Configuration lives outside the inner signature; document the factory |
| Closure with intentionally shared mutable state | Small related operations deliberately share state | More complex ownership, lifecycle and testing obligations |
| Mutable module global | A truly shared, managed policy is required | Cross-call interference and harder isolation; avoid for per-consumer configuration |
| Object with methods (later module) | Many operations, invariants or lifecycle methods need a clear owner | Additional interface structure and concepts |

Do not treat closures as a security boundary. A closure can hide implementation detail from the ordinary interface, but Python permits introspection. Do not capture credentials unnecessarily or assume that a hidden variable is inaccessible to code with access to the function. Closure instances also need not be suitable for persistence, multiprocessing transfer or remote execution; those environments have separate serialization and lifecycle constraints. We do not implement those capabilities here.

## 9. Guided practical exercise — A bounded multiplier factory

### 9.1 Problem, context and objectives

Difficulty: foundational to intermediate. Associated lesson: captured variables, function factories and state isolation. Prerequisites: integer arithmetic, comparisons, function calls, exceptions, loops, name binding and mutability. This exercise represents a miniature numeric transformation rule for a synthetic data-processing system. Different consumers must be able to configure different factors without relying on a global variable or modifying each other's results.

The minimal demonstration in D03 teaches the mechanism but accepts any objects that support the multiplication operation. For this guided implementation we deliberately narrow the domain to exact built-in integers so the rules and independent expectations are unambiguous. This is an instructional contract, not a universal multiplication API or a real model preprocessing specification.

The deliverable is a function `make_multiplier(n)` that returns a function accepting a single integer `value`. The factor must be validated when the factory is called. The returned function must validate each input and multiply it by the captured factor. No previous result, persistent accumulator, or mutable global configuration is required. Each factory call must create a separately configured function, and invalid calls must not affect subsequent valid calls.

### 9.2 Input, output and constraints

| Interface | Accepted input | Result | Invalid input |
|---|---|---|---|
| `make_multiplier(n)` | Exact built-in `int`, from -100 to 100 inclusive | Configured function | `TypeError` for wrong type; `ValueError` for out-of-range integer |
| Returned `multiply(value)` | Exact built-in `int`, from -10,000 to 10,000 inclusive | Exact integer product | `TypeError` for wrong type; `ValueError` for out-of-range integer |

Both parameter names can be used positionally or by keyword. Python enforces call-shape rules separately from our type and range validation. No defaults are required. The factory validates the type before comparing bounds. The returned function does the same for the input value. Boolean values are rejected even though `bool` is a subclass of `int`, and integer subclasses are rejected intentionally. Floating-point numbers, numeric strings, lists and `None` are not coerced.

The chosen limits bound the magnitude of every valid product to one million. Negative factors and values are valid; zero is a valid factor and must not be replaced with a default. The function returns an integer, not printed output. Errors are not silently converted to zero. The configured rule has no I/O, no retained mutable input, and no reliance on changing module data. These design constraints keep the exercise focused on the language mechanism rather than numerical computing libraries or deployment.

| Factory call | Subsequent call | Expected outcome |
|---|---|---|
| `make_multiplier(2)` | `multiply(5)` | 10 |
| `make_multiplier(3)` | `multiply(5)` | 15 |
| `make_multiplier(-3)` | `multiply(-5)` | 15 |
| `make_multiplier(0)` | `multiply(99)` | 0 |
| `make_multiplier(100)` | `multiply(-10000)` | -1000000 |
| `make_multiplier(-100)` | `multiply(10000)` | -1000000 |
| `make_multiplier(101)` | not reached | `ValueError` at creation |
| `make_multiplier(True)` | not reached | `TypeError` at creation |
| `make_multiplier(2)` | `multiply(10001)` | `ValueError` at invocation |
| `make_multiplier(0)` | `multiply(False)` | `TypeError` at invocation |

The last row is important. Although the result would be zero for any numeric value, the contract still requires validation. Short-circuiting validation because the factor is zero would change the interface's accepted inputs.

### 9.3 Problem decomposition and algorithm design

Separate the configuration and invocation responsibilities:

1. Determine what is stable across calls (the factor) and what is supplied per call (the value).
2. Validate the stable configuration in the outer function. Reject it before providing an operation that cannot fulfill the contract.
3. Define the inner function so it refers to the enclosing factor. Do not add a second factor parameter to the returned function.
4. Validate each value when the inner function is called. Check type before range.
5. Return the product. Do not store it in the enclosing scope.
6. Return the function object from the factory, not the result of an invocation.

Pseudocode:

```text
MAKE_MULTIPLIER(n):
    IF n is not an exact integer: report type error
    IF n is outside [-100, 100]: report value error
    DEFINE MULTIPLY(value):
        IF value is not an exact integer: report type error
        IF value is outside [-10000, 10000]: report value error
        RETURN n × value
    RETURN MULTIPLY
```

Flowchart (two distinct entry points):

```text
FACTORY ENTRY(n)                     RETURNED FUNCTION ENTRY(value)
       |                                          |
exact int? -- no --> TypeError       exact int? -- no --> TypeError
       | yes                                      | yes
in bounds? -- no --> ValueError      in bounds? -- no --> ValueError
       | yes                                      | yes
create function retaining n          read retained n and multiply
       |                                          |
return function object               return integer product
```

All error branches terminate the current call; they do not proceed to the next validation step. The factory never invokes the inner function, and the inner function never mutates the captured factor. For correctness reasoning, establish the following invariants:

- After any successful factory invocation, the captured factor is an exact integer within the specified domain.
- At every successful inner invocation, the value has also satisfied its domain before multiplication occurs.
- Neither a successful nor a failed inner invocation changes the captured factor.
- A new factory invocation does not modify any previously returned function's configuration.

Given these invariants, the result is exactly `n × value` on every successful call and has absolute value at most `100 × 10000 = 1000000`. For example, `-100 × -10000 = 1000000`; `100 × -10000 = -1000000`. The sign is a consequence of integer multiplication, not a separate conditional rule. No overflow assumption about machine-sized integers is necessary for this bounded Python example.

### 9.4 Guided implementation and execution trace

**D15 — Save the following implementation as `multiplier_rule.py` in a disposable practice directory.** This is a guided reference implementation, not the solution to any independent assessment. Write the predicted result table on paper first. If you can, implement it from the pseudocode before comparing it with the reference.

```python
def make_multiplier(n):
    """Return a multiplier configured with an exact integer from -100 to 100."""
    if type(n) is not int:
        raise TypeError("factor must be an integer")
    if not -100 <= n <= 100:
        raise ValueError("factor outside allowed range")

    def multiply(value):
        """Return factor times an exact integer from -10000 to 10000."""
        if type(value) is not int:
            raise TypeError("value must be an integer")
        if not -10000 <= value <= 10000:
            raise ValueError("value outside allowed range")
        return n * value

    return multiply


if __name__ == "__main__":
    double = make_multiplier(2)
    triple = make_multiplier(3)
    print(double(5), triple(5), double(5))
    print(double(-3), triple(-3))
    print(make_multiplier(0)(10000))
    print(make_multiplier(-100)(-10000))
```

Expected output when executed as a script:

```text
10 15 10
-6 -9
0
1000000
```

The `if __name__ == "__main__":` guard keeps the demonstration from printing automatically when the test script imports the function. Formal module and packaging design will be taught later; for now, this guard lets the same file serve as a demonstration and an importable implementation. It is not an authorization or security boundary.

Trace the first line of output:

| Event | `double` cell | `triple` cell | Input | Result |
|---|---:|---:|---:|---:|
| Create double | 2 | not created | — | function |
| Create triple | 2 | 3 | — | function |
| Call double | 2 | 3 | 5 | 10 |
| Call triple | 2 | 3 | 5 | 15 |
| Call double again | 2 | 3 | 5 | 10 |

Now predict the exception for `make_multiplier(101)` and for `double("5")`. In the first case no configured function is returned. In the second the existing function rejects the per-call input; its next valid invocation must still produce the right result. This distinction between configuration failure and execution failure will be important in later API and pipeline design.

### 9.5 Automated checks: verification without trusting the implementation

A test is useful only if its expected result comes from a requirement rather than from calling the function under test to generate its own answer. The fixed examples below encode explicit expected products and exception types. They verify both ends of the interface, positive and negative factors, inclusive boundaries, type restrictions, repeated calls and isolation.

**D16 — Save the following as `check_multiplier.py` beside `multiplier_rule.py`.** This script uses explicit failure checks so that verification remains active under `python -O`. Plain `assert` is useful for internal debugging and test frameworks, but cannot enforce application input validation and may be removed by optimization. This is a small standard-library-only test harness, not an introduction to a new testing framework.

```python
from multiplier_rule import make_multiplier


checks = 0


def equal(actual, expected):
    global checks
    if type(actual) is not type(expected) or actual != expected:
        raise AssertionError(f"expected {expected!r}, got {actual!r}")
    checks += 1


def rejects(error_type, operation, *args):
    global checks
    try:
        operation(*args)
    except error_type:
        checks += 1
        return
    raise AssertionError(f"expected {error_type.__name__}")


# Independent expectations for products and exact output types.
cases = [
    (2, 5, 10), (3, 5, 15), (-3, -5, 15), (-3, 5, -15),
    (3, -5, -15), (0, 99, 0), (2, 0, 0),
    (100, 10000, 1000000), (-100, 10000, -1000000),
    (100, -10000, -1000000), (-100, -10000, 1000000),
    (1, 1, 1),
]
for factor, value, expected in cases:
    equal(make_multiplier(factor)(value), expected)

# Distinguish independent function instances and replay.
double = make_multiplier(2)
triple = make_multiplier(3)
equal(double is triple, False)
equal(double(5), 10)
equal(triple(5), 15)
equal(double(5), 10)
equal(triple(value=0), 0)
equal(make_multiplier(n=3)(4), 12)

# A deliberate subclass probes the strict exact-type contract.
class SpecialInt(int):
    pass


for invalid in (True, False, 2.0, "2", None, [], SpecialInt(2)):
    rejects(TypeError, make_multiplier, invalid)
for invalid in (-101, 101):
    rejects(ValueError, make_multiplier, invalid)
for invalid in (True, False, 5.0, "5", None, [], SpecialInt(5)):
    rejects(TypeError, double, invalid)
for invalid in (-10001, 10001):
    rejects(ValueError, double, invalid)
rejects(TypeError, make_multiplier(0), False)
rejects(TypeError, make_multiplier)
rejects(TypeError, double)
rejects(TypeError, double, 1, 2)

# Failures and extra factory calls must not alter earlier configuration.
equal(double(5), 10)
equal(triple(5), 15)
equal(make_multiplier(7)(2), 14)
equal(double(5), 10)
print(f"{checks} checks passed")
```

Expected output:

```text
44 checks passed
```

The counter `checks` belongs only to this disposable test harness and is reset each time the script starts. It is not part of the business rule, its API, or its retained state. The harness uses a tiny subclass only to probe the exact-type restriction; learning class design is not required. You can read `SpecialInt` as a deliberately different type related to `int` and defer subclass implementation to the OOP lessons. Unexpected exceptions propagate, and wrong results raise an explicit failure. An expected exception subclass is accepted by the `except` rule; exact exception-class identity is checked separately when stricter requirements are necessary.

Run both scripts from the same directory. Example commands for a system whose Python 3 interpreter is available as `python`:

```bash
python --version
python multiplier_rule.py
python check_multiplier.py
python -O check_multiplier.py
```

If your established environment uses `python3` or Windows `py -3.12`, use that verified interpreter instead for all commands. Do not install packages or change your global Python installation for this exercise. Verify that the reported version matches the interpreter you intend to use. Record the actual version rather than relabeling a different runtime as Python 3.12.

### 9.6 Acceptance and independent variation

Before comparing outputs, submit a written trace for `double(5)`, `triple(5)`, and `double(5)` again. Record the observed results and any disagreement. Then close this solution and design your own variation: create `make_offset(n)` with the same exact integer domains, but return `value + n` rather than multiplication. Decide the new output bounds independently. Create offsets -2 and 3, interleave their calls and demonstrate that failed configuration or invocation does not change an earlier operation. Do not implement this by wrapping or editing the reference multiplier. Reconstruct the two-phase design yourself.

Required evidence: your code, expected-output table written before execution, actual interpreter version, commands and outputs, at least two normal cases, zero, both boundaries, one invalid type and one out-of-range case at each phase, repeated-call isolation, and a brief explanation of the two distinct captured bindings. Explain one deliberately induced defect and how the test catches it. Use temporary synthetic data only. You pass the guided activity when all documented checks pass, the independent variation meets its requirements, and you can explain the difference between returning a function and returning its result without relying on an AI assistant.

## 10. Independent programming exercises

Attempt these without copying a completed solution. You may use the theory, paper traces and ordinary Python documentation. The following specifications and representative expected results are requirements, not reference implementations. For every exercise, first identify the configuration phase and invocation phase, write pseudocode and a test table, then implement, run, and review the result. Record a failing case before repairing a defect. Do not infer missing requirements from implementation behavior: write any local assumptions in your notes.

### Exercise A — A threshold-rule factory (foundational)

**Purpose:** parameterize one decision rule with different captured thresholds. Prerequisites: comparisons, functions, exact-type checks and closures. Design `make_threshold(limit)` returning `passes(score)`. Both limit and score must be exact integers in 0–100 inclusive. Reject other types with `TypeError` and values outside the range with `ValueError`. The returned function returns `True` exactly when the score is greater than or equal to the configured limit; it returns `False` otherwise. No printing or global threshold.

Representative cases: limits 60 and 80 applied to score 70 return `True` and `False`; limit 80 applied to score 80 returns `True`; limit 0 applied to score 0 returns `True`; limit 100 applied to 99 returns `False`. Reject `True` as a limit, reject 101 as a score, and show that an existing rule still works after both failures. Alternate the two rules ten times using a small fixed list of scores. Each rule's result must agree with a separately written comparison table.

Hints: first write the factory signature; decide where each type and range check belongs; the inner function needs only the score parameter and the captured limit. Draw two cells. The common mistake is a strict comparison (`>`), which fails equality cases. Time and auxiliary state are constant under the specified bounded input domain. Deliver a script, expected and actual results, failure evidence and a sentence explaining why creating another rule cannot change the first. No external resources are needed.

### Exercise B — Snapshot a text configuration (intermediate)

**Purpose:** demonstrate the difference between capturing a mutable dictionary and extracting a validated immutable value. Prerequisites: dictionaries, string methods, object identity and copying. Design `make_labeler(config)` that accepts an exact dictionary with exactly one key `prefix`, whose value is an exact nonempty string of at most 8 ASCII uppercase letters. Non-dictionary inputs and non-string prefix values raise `TypeError`; missing or unknown keys, empty strings, overlength strings or other characters raise `ValueError`. The returned function `label(code)` accepts an exact string of 1–6 ASCII digits and returns `prefix + "-" + code`. Wrong type raises `TypeError`; wrong length or characters raise `ValueError`. Leading zeroes are preserved. Do not modify the configuration or capture the whole mapping as the source of the prefix at call time.

Representative sequence: create a labeler from `{"prefix": "TEAM"}`, change that dictionary entry to `"OPS"`, create another labeler and apply both to `"0042"`. The expected results are `TEAM-0042` and `OPS-0042`. Test length 1 and 6, reject an empty prefix, lowercase letters, a Unicode digit that is not ASCII, a missing key, an extra key, and a non-string code. Test that the original config is not modified by the factory. Check that an invalid label call does not change the next valid result.

Hints: check the key set before retrieving the prefix; use explicit ASCII character checks (a Unicode-aware method by itself is insufficient); extract the validated string into an enclosing name; do not use caller-mapping lookups inside the returned operation. Decompose into validation, capture and rendering. Resource bounds are small; scanning characters is proportional to string length, and the returned string is a new result. Deliver pseudocode, code, a trace of the mutation scenario and independent tests. Do not use actual customer identifiers.

### Exercise C — Two operations with intentionally shared bounded state (intermediate)

**Purpose:** distinguish shared state within a factory call from isolation across calls. Prerequisites: lists, mutation, length, exact types, returning two objects, and defensive copying. Build `make_short_queue()` returning `add(item)` and `snapshot()`. Each instance starts empty. An item must be an exact integer in 0–9; reject wrong types and values using `TypeError` and `ValueError`, respectively. If a valid item arrives when there are already three items, raise `ValueError` without modifying state. Validate type, then range, then capacity. On successful addition return the new queue size. `snapshot()` returns a new list in insertion order. There is no removal operation. No globals, no `nonlocal`, no mutable parameter defaults.

Representative sequence: create A and B; add 2 and 3 to A; add 9 to B; expect snapshots `[2, 3]` and `[9]`; add 4 to A; reject a fourth valid item; mutate an earlier snapshot and show the current A snapshot is still `[2, 3, 4]`. Verify that B remains `[9]`. Test an invalid type at capacity and check that the type error still takes precedence. Bound all loops and do not retain more than three internal integers per instance.

Hints: define the list inside the factory, not at module level; both inner operations reference it; mutation of the list does not require rebinding its name; snapshot should return a shallow copy because the allowed elements are immutable integers. Draw the cell and object diagram before writing code. Appending is bounded here, and copying is proportional to the current size. Deliver tests for separate factories, shared sibling operations, failed additions and snapshot ownership. Explain whether aliasing an `add` function creates another queue (do not inspect a real application's internals).

### Exercise D — Review and refactor a batch-rule design (integrated)

**Purpose:** detect hidden module dependencies and choose an interface based on ownership requirements. Prerequisites: Module 03 loops, validation, File 06 explicit state and this lesson's factory model. Imagine an existing service has a module variable `threshold` that is set to the most recent consumer's value. A reporting function uses that global to count how many values meet the threshold. Construct a small reproduction with synthetic data, demonstrating the interference of creating two consumer configurations. Then independently build `make_count_rule(limit)` returning `count_matches(values)` with the same threshold domain as Exercise A. `values` must be an exact list of at most 20 exact integers in 0–100 inclusive. Wrong type raises `TypeError`; out-of-range integer or excessive length raises `ValueError`. Validate list type, then length, then each element in order (type before range). Return the count of values at least equal to the limit. Do not mutate the list, retain it, or maintain a cumulative count across calls.

Expected examples: threshold 70 for `[69, 70, 90]` produces 2; threshold 90 for the same list produces 1; empty list produces 0; 20 copies of 100 at limit 100 produce 20; invalid element after a valid one causes failure, not partial output. Check input preservation on success and failure. Interleave the calls, then compare with a separate paper-calculated count. Create a one-page decision record comparing the factory with an ordinary `count_matches(values, limit)` function: describe when each is clearer and why a module-wide mutable threshold is not appropriate here.

Hints: use a fresh local count on every call, and maintain the invariant that the count equals the number of accepted values among the prefix already processed. Do not append values to captured state. If you change the requirement to expose cumulative counts, treat it as a different design and do not silently implement it. Complexity is linear in list size with constant additional working state (bounded by 20). Deliver the reproduction, repaired code, independent expected/actual table, a small diagram, and the decision record. No model API, personal records or financial decision data is involved.

## 11. Systematic debugging and common mistakes

When a configured function produces an unexpected result, first determine which phase failed. If creation fails, inspect factory arguments and outer validation. If invocation fails, inspect per-call arguments, captured configuration and dependencies. Do not immediately add `global`, a default argument, or an extra parameter to make the error disappear. Those changes alter the contract and may hide the root cause.

| Symptom | Possible cause | Small diagnostic | Repair direction |
|---|---|---|---|
| Returned integer is not callable | `return inner()` instead of `return inner` | inspect `callable(result)` on a synthetic example | return the operation when that is the contract |
| Both operations use the most recently configured factor | module-wide variable or shared mutable configuration | create factors 2 and 3; call A, B, A | capture the correct validated local factor |
| A zero factor behaves as one | truthiness-based fallback | test 0 separately | preserve explicit zero |
| Creating a function rejects a value that should be supplied later | per-call validation placed in wrong phase | create valid operation without calling it | validate configuration and input at their own boundaries |
| Invalid factor is accepted until first use | factory failed to validate configuration | call only factory with invalid input | fail at creation |
| A list change affects multiple closures | separate bindings point to same list | mutate a known synthetic input and compare results | document live behavior or implement ownership/snapshot policy |
| Returned list lets callers change internal state | captured mutable object escaped | modify returned snapshot and call again | return appropriate copy or immutable representation |
| `UnboundLocalError` after trying to assign captured name | inner function classified that name as local | trace reads and assignments; see File 07 | reconsider mutation vs rebinding; File 12 covers `nonlocal` |
| No captured values visible through `__closure__` | function uses globals or no external binding | inspect free variable names | distinguish module lookup from capture |
| Memory stays high after outer function returns | long-lived references, large captured objects or other owners | review intended ownership and references | capture only needed state; investigate with later tools |

Use a minimal reproducer. For example, if the double and triple functions fail when called in sequence, remove unrelated formatting and I/O. Record the smallest A → B → A call sequence that demonstrates contamination. Verify the expected results using arithmetic and the contract, then inspect the relevant binding. A passing isolated test for A or B alone is insufficient to prove their independence. Keep the reproducer as a regression case, even after fixing the original implementation.

An intentional test mutation is a useful way to examine your checks. On a disposable copy, replace the product with `value` or always use factor 2. Predict which existing check fails and execute it. Restore the original file and rerun every test. Do not change the test expectations to accommodate the defective code. This is a small educational version of mutation testing, not a substitute for a complete quality strategy.

## 12. Engineering trade-offs, complexity and industry applications

### 12.1 Complexity and retained resources

Let m be the number of configured multipliers kept alive and k the number of times one multiplier is invoked. With the bounded scalar contract from §9, creating one rule uses constant work and constant additional retained state, including one small function and its captured factor. Calling it uses constant work and constant additional working state relative to these bounded input sizes. Creating m independently retained rules uses O(m) retained objects/bindings under this model; performing k calls uses O(k) work. This does not state an exact byte count, time in nanoseconds, or implementation-specific allocation cost. Python integers are arbitrary precision; multiplication of arbitrarily large integers is not generally constant-time. Our contract bounds operands so the simple analysis is justified.

The list example in §6 grows with the number of retained notes; a copy of n notes costs O(n) references in time and additional space. Because a shallow copy keeps the same element references, it does not recursively duplicate objects. The independent queue exercise caps size at three. Capturing a configuration mapping with large arrays or nested objects can extend their lifetime even if no ordinary caller variable refers to them. A closure can be computationally small yet retain substantial memory. Measure resource behavior in a representative environment when performance matters rather than assuming that function syntax makes memory negligible.

### 12.2 Applications in professional engineering

| Domain | Illustrative use | Engineering considerations |
|---|---|---|
| Software engineering | A configured formatting or validation rule | stable contract, explicit errors, readable factory names |
| Data engineering | Reuse a transformation selected for a dataset version | capture immutable configuration; test boundary and schema cases |
| Machine learning | Reuse an already selected threshold for synthetic evaluation scores | version threshold, validate input units, do not confuse thresholding with training |
| Generative AI applications | Configure a small deterministic output-formatting callback | no hidden provider credentials; explicitly bound length and error behavior |
| Backend systems | Create a rule for one request context or policy | request isolation, avoid retaining large request objects, avoid cross-tenant state |
| Testing | Build a configured operation and compare independent fixtures | verify the factory and the operation separately, preserve failing cases |

These are illustrative design patterns, not claims that any specific production system uses these exact functions. In a real ML pipeline, a numeric multiplier is not automatically normalization or standardization. Those operations need clearly defined statistics, fitting procedures, and data contracts taught in later disciplines. Similarly, a closure that returns a threshold decision is not a validated risk model. Any business-impacting rule requires requirements, data quality, domain evaluation and operational safeguards beyond this lesson.

### 12.3 When to avoid closures

Use a normal function with explicit parameters when the configuration changes on almost every call or when readers need to see all dependencies immediately. Avoid a stateful closure when state must be serialized, audited, shared across processes, updated concurrently, or recovered after a crash unless an appropriate design explicitly handles those requirements. A local list hidden in a closure is not a persistent database and offers no automatic concurrency guarantees. Tests involving interleaved calls in one thread are not thread-safety tests. A small, well-documented immutable capture is often simpler than stateful closure machinery. Larger lifecycle-oriented components may benefit from classes, discussed later. Avoid introducing abstractions merely because the language permits them.

## 13. Safe execution, evidence and AI-assisted verification

Use a disposable local directory that contains only the synthetic practice files. No real credentials, customer records, network requests, external services, elevated privileges or paid compute are needed. Save the examples separately; most demonstrations intentionally reuse names and should be executed in fresh scripts rather than concatenated. D15 and D16 are the only paired files. Do not execute untrusted code or modify `__closure__`, `cell_contents`, `__globals__` or built-in functions as a debugging shortcut. Only inspect the small known values in the demonstrations. Do not log complete captured environments; they may contain private objects. Keep the example data small and clean up your own temporary practice files after preserving the evidence you need; do not delete shared files or other curriculum materials.

Use the following evidence template for each activity:

| Field | Your record |
|---|---|
| Interpreter, OS and version | actual observed environment |
| Requirement and test ID | specific contract and phase |
| Input and configured factor | synthetic values only |
| Expected result before execution | independent arithmetic or exception type |
| Observed result | actual output or exception class |
| Comparison | pass/fail and reason |
| Ownership / state evidence | A–B–A calls, input preservation, snapshot check as applicable |
| Changes | defect, diagnosis, repair and rerun |
| Independent explanation | why the binding is retained and which state is shared |

If you use an AI coding assistant, first write your own solution or detailed pseudocode. Ask for explanations or hints only after attempting the exercise. Read generated code line by line: identify the factory validation, captured names, inner validation and return. Confirm every function exists and every call uses a valid signature. Run the original tests yourself; do not accept a claim that tests passed without observed evidence. Preserve boundary and independent tests against deletion, replacement, weakening or mocking. Introduce one controlled defect in a disposable copy and show that a pre-existing test detects it. Modify your implementation independently (for example, the offset variation), then explain its behavior without AI. Do not treat generated text, a reviewer label or test count as a substitute for demonstrated understanding.

## 14. Integration with the reusable business-rule function library

The Module 04 project will assemble a small library of understandable, testable business-rule functions. This lesson contributes one design pattern: a factory configures a rule and returns an operation whose input contract is narrow and explicit. The project can reuse this approach when stable validated configuration genuinely simplifies repeated calls. Ordinary explicit-argument functions remain valid and may be preferable for some rules.

For the later project, keep configuration and invocation tests separate; include two independently configured operations, exact-boundary tests, wrong-type tests, repeatability, and caller-input preservation where relevant. Record whether captured configuration is immutable, a snapshot, or intentionally live. Reuse the contract and evidence concepts from Files 01–07, including explicit parameters, object sharing, validation and scope. Do not add package architecture, framework dependencies, or new project-tree entries in this lesson. The project specification and actual integration will be handled at their scheduled positions. Passing this guided exercise does not prove that the project library or any stage-level repository has been implemented or accepted.

## 15. Knowledge check and mastery verification

Attempt the questions before consulting the self-check guidance. Answer in your own words and draw binding diagrams where appropriate.

1. What distinguishes a nested function from a closure that captures an enclosing binding?
2. Why does `return multiply` differ from `return multiply(5)`?
3. Which names in D03 are local to each phase, and which one is captured?
4. Why can `double(5)` run after its outer factory call has finished?
5. Why are the factors of `double` and `triple` independent?
6. Does capturing an object create a copy of that object? Explain a counterexample.
7. Can two separate factory invocations share a mutable object? Draw the reference diagram.
8. Why can two sibling functions from a single invocation share the same cell?
9. Does changing the caller's local variable change a captured binding of a function it calls?
10. How would you distinguish factory validation from invocation validation in a test?
11. Why does a global lookup differ from an enclosing capture, and how can it affect repeatability?
12. When is an explicit-parameter function clearer than a closure, and what risks arise if a closure retains a large mutable object?

### Self-check guidance (read after attempting)

Check that your explanation includes these essential distinctions: nested syntax alone does not imply captured free variables; returning a callable differs from invoking it; a binding can survive through the returned function; separate cells do not automatically imply separate objects; aliases share a function; sibling functions can share one enclosing binding; lexical scope is independent of the caller's local names; validation occurs at two distinct times; global reads can change when the module binding changes; a closure retains references and is not automatic immutable storage. For exact expected products, use the contract and arithmetic, not the observed result to define the test. If you cannot explain the difference between object sharing and binding sharing, redo D09–D11 with drawings before progressing.

### Mastery gate

Provisional instructional threshold: correctly explain at least 10 of the 12 knowledge questions and satisfy all of the mandatory practical criteria. The threshold is not a replacement for independent engineering evidence.

- Complete the D03 trace and the D15/D16 guided run, recording actual output and interpreter version.
- Implement and verify the independent offset variation without copying the reference implementation.
- Complete at least Exercises A and C; use B to remediate configuration ownership and D to remediate design reasoning if needed. Complete all four before claiming full practice coverage.
- Demonstrate a negative case at configuration and invocation, and show that neither contaminates an existing valid rule.
- Show separate factory bindings, intentional sibling-state sharing, and an alias/shared-object distinction on paper.
- Catch one deliberate defect using an unchanged test; restore and rerun successfully.
- Explain the implementation independently without AI, and document remaining misunderstandings or failures honestly.

If the checks fail, return to the relevant theory section rather than skipping ahead: §2 for returning a function, §3–4 for lifetime and cells, §5 for lexical resolution, §6–7 for ownership, §9 for validation and tests. Ask for review of your actual trace and code if you remain blocked. Completion requires your evidence; reading the reference or seeing its expected outputs is not sufficient.

## 16. Summary and subsequent learning requirements

A closure retains access to lexically enclosing bindings. An outer function can return a nested function that uses those bindings even after the outer invocation has completed. A function factory is a useful way to create configured operations. Independent factory calls establish separate captured bindings, but their referenced mutable objects can still be shared. Returning a callable is not invoking it. A captured name is not a frozen value snapshot, and global lookup is not enclosing capture. Explicit configuration, clear ownership, separate validation phases and independent tests make these concepts usable in real engineering work.

The next scheduled lesson is `12-nonlocal-and-late-binding-pitfalls.md`, the final lesson of this subcategory. It will extend these ideas to enclosing-name rebinding, deliberately changing retained state, and loop-created closures. Do not advance until you can explain and test the current model. File numbering follows the original subcategory traversal, so the first-class function lessons numbered 08–10 follow Files 11–12. This file teaches and supports the mastery gate; your actual learning and formal curriculum approval require separate evidence.
