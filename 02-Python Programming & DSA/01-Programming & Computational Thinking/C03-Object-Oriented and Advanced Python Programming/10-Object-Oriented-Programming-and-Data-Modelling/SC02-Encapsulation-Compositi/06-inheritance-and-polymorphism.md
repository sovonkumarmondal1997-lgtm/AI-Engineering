# Inheritance and Polymorphism

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/` |
| Lesson | 10.06 — category 06/69; module 06/18; subcategory 02/03 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 3–4 hours, including practice; allow additional time for remediation |

## 1. Purpose and learning outcomes

Imagine maintaining a data-processing program that exports text in three ways: unchanged, uppercase, and lowercase. A caller should not need to know how every exporter works. It should be able to request the operation, provide the input, and use the returned result. When a fourth implementation is introduced, the caller should ideally remain unchanged. This is a design problem about the relationship between a caller's expectations and the behavior of a supplied object.

In 10.05 you learned to protect state with public operations and combine objects by composition. In this lesson you learn another mechanism, inheritance, and a more general capability, polymorphism. Inheritance establishes a relationship between classes; polymorphism allows one operation in a caller to work with several implementations. Neither requires the other in every case. A well-designed Python program can use a common base class, unrelated objects with compatible methods, or plain functions. The engineering task is to select the smallest suitable mechanism and verify that it preserves the caller's contract.

After this lesson, you should independently be able to:

- Define a base and derived class, instantiate each, and trace inherited attributes and methods.
- Distinguish an inherited method from an overridden method, class membership from behavior, and specialization from arbitrary change.
- Explain how a method call is resolved and bound in an ordinary single-inheritance hierarchy.
- Use `isinstance()` and `issubclass()` appropriately without treating either as proof of behavioral correctness.
- Implement one caller that works with two subclasses and an unrelated compatible object; explain duck typing and dynamic dispatch.
- Specify a behavioral contract including valid inputs, output, invariants, side effects and failure semantics; detect non-substitutable implementations.
- Select functions, composition or inheritance based on requirements, not simply to reduce duplicated lines.
- Design and execute independent contract tests, diagnose defects and defend a design without AI assistance.

Scope: ordinary single inheritance and ordinary instance methods. 10.07 owns initializer chaining with `super()`; M13 owns multiple inheritance, detailed MRO, cooperative calls and descriptors; M11 owns formal static interfaces, structural and nominal typing, Protocol and test-double design. M16 owns comprehensive design principles and patterns. We will not implement distributed providers, real inference, abstract base classes or advanced class creation here.

## 2. Prerequisites and admission diagnostic

Read [10.05 — Encapsulation, Abstraction and Composition](05-encapsulation-abstraction-and-composition.md). Review [10.02 — Self, instance methods and init](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md), [10.03 — Class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) and [10.04 — Method types](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md). The roadmap also assumes M02 object references and types, M04 functions and call contracts, M06 exceptions and validation, M08 basic environment setup, and M09 basic testing. These are required capabilities, not a claim that you have already mastered them.

| Independent diagnostic | Evidence required | Revisit if unsuccessful |
|---|---|---|
| Define two objects with independent counters | Both counts can be inspected after changing only one | 10.01–03 |
| Explain `obj.run(2)` versus `Class.run(obj, 2)` for an ordinary method | Identify the receiver, argument and return value | 10.02 |
| Define a function that accepts another function and calls it | Pass two implementations and predict both results | M04 |
| Validate a positive exact integer before changing stock | Reject zero, negative, Boolean and string inputs without mutation | M06, 10.05 |
| Compose a service with an object passed to its initializer | Draw the service-to-collaborator reference and trace one delegated call | 10.05 |
| Write and run an independent failing unit test | Demonstrate expected/actual difference, repair and rerun | M09 |

If any diagnostic fails, revise that owner lesson and perform a different example from memory. Admission requires evidence, not merely having read earlier files.

## 3. Study and execution workflow

Use a disposable local directory outside the curriculum tree. Check `python --version` and `python -c "import platform; print(platform.python_implementation()); print(platform.platform())"`. Select a supported Python 3.13 patch release; use `python3` or `py -3.13` if appropriate. No installations, network services, credentials, customer data, external APIs or GPU are required. A prepared virtual environment from M08 is sufficient. The examples use synthetic inputs; do not connect them to a production system.

Each Python fence D01–D10 is an independent script. Copy the contents of only one fence into a temporary file such as `demo06.py`, then run `python demo06.py`. Run D10 with `python demo06.py -v`; avoid naming your file `unittest.py`. Do not use optimized mode (`-O`), since D03 includes an illustrative assertion. All outputs in the lesson are expected observations, not a substitute for your own execution logs. Remove only temporary files you created, and keep your evidence separately. Use the [Python classes tutorial](https://docs.python.org/3.13/tutorial/classes.html#inheritance) as a functional syntax reference while learning.

Study progressively: predict → draw → implement → execute → trace → inject one defect → test independently → repair → explain. Read the requirements before the implementation. In particular, do not read a test's result and then change the expected value to fit the code. A test should express a requirement independently of the implementation. Finish the independent exercises without asking AI to produce their solutions; use AI only for subsequent critique and verification.

## 4. Inheritance from first principles

### 4.1 What inheritance means

A **base class** defines behavior and possibly shared class attributes. A **derived class** (subclass) is a class defined with a base class as part of its hierarchy. Inheritance allows an instance of the derived class to access behavior defined by the base, subject to Python's attribute resolution rules. A derived class can introduce additional behavior or replace selected methods. A base is also called a parent or superclass; a derived class is also called a child or subclass.

The phrase **is-a** is a useful design question: can an object of the derived type be used wherever the base type is expected, under the base type's documented contract? A `TextExporter` may be a kind of `Exporter`, but a service that *uses* an exporter is not itself necessarily an exporter. That second relationship is usually composition (has-a or uses-a).

Inheritance does not copy a second object into an instance. Nor does Python clone each base-class function into the subclass. It records the class relationship and resolves attributes through it. Instances still own their own state, when state is created per instance. A child is not a separate parent object physically contained inside itself.

### 4.2 D01 — Define and instantiate an inherited class

```python
class Exporter:
    kind = "text"

    def __init__(self, name):
        self.name = name
        self.calls = 0

    def export(self, text):
        self.calls += 1
        return text


class TextExporter(Exporter):
    pass


base = Exporter("base")
first = TextExporter("first")
second = TextExporter("second")
print(first.kind, first.name)
print(first.export("hello"))
print(base.calls, first.calls, second.calls)
print(type(first) is TextExporter)
print(isinstance(first, Exporter))
print(issubclass(TextExporter, Exporter))
print(issubclass(Exporter, TextExporter))
print("export" in vars(TextExporter))
print(first.export.__func__ is Exporter.export)
```

Expected stdout:

```text
text first
hello
0 1 0
True
True
True
False
False
True
```

Walkthrough:

1. `class Exporter:` executes its body, producing the class with `kind`, initializer and method definitions. `class TextExporter(Exporter):` creates another class with `Exporter` as its direct base. `pass` is a no-operation statement; it is not an instruction to copy base members.
2. Creating `first` creates a `TextExporter` instance. Because it has no custom initializer, the inherited initializer sets `name` and `calls` on that instance. It receives the actual `TextExporter` object as `self`. The same process applies separately to `second` and `base`.
3. Accessing `first.kind` obtains the ordinary class attribute through the base class. Accessing `first.name` obtains the value stored on the instance. `first.export` obtains a bound method; its underlying function comes from `Exporter`.
4. The method increments only the selected object's `calls`. The other instances are unchanged. Inheritance has shared behavior, not automatically shared instance state.
5. `vars(TextExporter)` does not contain an `export` entry. Access is possible because the base is consulted. The final line checks the identity of the underlying function rather than the identity of two bound-method objects.

A class diagram shows the relationship between definitions; the arrow below points from the derived class to the base.

```text
                 +-----------------------+
                 | Exporter              |
                 | kind = "text"         |
                 | __init__, export      |
                 +-----------^-----------+
                             |
                     inherits from
                             |
                 +-----------+-----------+
                 | TextExporter          |
                 | no new behavior yet   |
                 +-----------------------+
```

An object diagram represents a specific runtime situation after `first.export("hello")`:

```text
base   --> Exporter instance       {name: "base",   calls: 0}
first  --> TextExporter instance   {name: "first",  calls: 1}
second --> TextExporter instance   {name: "second", calls: 0}
                |                         |
                +--> class TextExporter <-+
                            |
                            +--> base class Exporter (export function)
```

The simple class adds no functionality yet. It is an educational stepping stone, not a recommendation to create subclasses with empty bodies for no reason. If the two names represent no useful distinction, the simpler design is one class.

### 4.3 Membership and compatibility are different

| Expression | Purpose in ordinary hierarchies |
|---|---|
| `type(obj) is TextExporter` | Exact concrete type identity |
| `isinstance(obj, Exporter)` | Whether the object belongs to the specified class family, including subclasses |
| `issubclass(TextExporter, Exporter)` | Whether the class is a subclass of the specified class |
| `vars(obj)` | Inspect the ordinary instance attribute mapping when available |
| `vars(TextExporter)` | Inspect attributes defined directly on the class |

`issubclass(C, C)` is also true for an ordinary class. `isinstance` and `issubclass` have additional rules for virtual subclasses and customized checks, which M13 and M11 cover later. For now do not use exact concrete-type checks to dispatch between interchangeable implementations. They unnecessarily exclude valid extensions. Exact types can be appropriate at a value validation boundary, for example when the contract explicitly excludes Boolean values from integers. That is a separate concern from collaborator selection.

## 5. Specialization and overriding

### 5.1 D02 — Replace a method while reusing inherited behavior

```python
class Formatter:
    family = "text"

    def label(self):
        return self.family

    def format(self, text):
        return text


class Upper(Formatter):
    def format(self, text):
        return text.upper()


class Lower(Formatter):
    def format(self, text):
        return text.lower()


for formatter in (Formatter(), Upper(), Lower()):
    print(formatter.label(), formatter.format("MiXeD"))
```

Expected stdout:

```text
text MiXeD
text MIXED
text mixed
```

**Overriding** means that a derived class defines a member with the same name as an inherited member, changing how ordinary lookup resolves it. Here `Upper.format` and `Lower.format` replace the inherited implementation for their respective objects. `label()` remains inherited. The derived classes specialize the way a string is transformed, not the external method name or calling convention. The caller continues to provide one string argument.

An override is not necessarily valid just because the interpreter accepts it. Changing the required arguments, return type, effect on state or error behavior can break a caller. Also distinguish overriding from overloading: two ordinary `def format(...)` definitions with the same name in the same class body do not form a signature-based overload set. The later binding replaces the earlier one. Static overload annotations are a different topic in M11.

If an override needs to extend base behavior rather than replace it, it needs deliberate delegation. You will learn `super()` and inherited initialization in the next lesson; do not blindly invoke the base initializer or assume it runs twice or runs automatically when a subclass defines its own `__init__`. In this lesson, prefer subclasses with no custom initializer when the inherited setup suffices.

### 5.2 How Python resolves an ordinary method

For the ordinary methods in these examples, with no custom lookup or conflicting instance attribute, imagine this conceptual search:

```text
formatter.format("ok")
       |
       v
actual receiver is an Upper instance
       |
       v
find format in Upper's class namespace
       |
       v
bind function to the actual receiver
       |
       v
call with the receiver and "ok"
       |
       v
return "OK"
```

If `Upper` does not define the requested class member, the lookup continues through its base hierarchy. This is a deliberately limited mental model: ordinary instance attributes can shadow ordinary methods, data descriptors have different precedence, and custom hooks can modify access. Module 13 teaches the complete rules, including method resolution order (MRO), descriptor precedence and multiple inheritance. We do not need to calculate C3 linearizations here.

The receiver is still the original object even when the function is inherited. A method on a base class calling `self.other_method()` normally resolves `other_method` on the actual receiver. This is important: reuse of a base method does not freeze all its internal method calls to the base implementations. A subclass can change behavior observed in inherited code. Design extension points carefully; an apparently minor override can affect other methods.

## 6. Polymorphism and dynamic dispatch

Polymorphism means that a common operation can work with values or objects of different kinds. Here the operation is `format(text)`. A caller does not need to contain an explicit branch for every concrete implementation. The actual receiver determines which implementation is invoked at runtime; this is dynamic method dispatch.

### 6.1 D03 — The roadmap's minimal example

```python
class Formatter:
    def format(self, text):
        return text


class Upper(Formatter):
    def format(self, text):
        return text.upper()


def render(formatter, text):
    return formatter.format(text)


assert render(Upper(), "ok") == "OK"
print(render(Formatter(), "ok"))
print(render(Upper(), "ok"))
```

Expected stdout:

```text
ok
OK
```

The assertion is an illustrative test, not runtime validation. The function `render` does not need to know what `Upper` is. When it calls the supplied receiver, the ordinary method invocation handles the implementation choice. A caller that needs only the result can focus on the contract of `format` rather than implementation details.

### 6.2 D04 — An inherited method can call an override

```python
class Formatter:
    def format(self, text):
        return text

    def preview(self, text):
        return "[" + self.format(text) + "]"


class Upper(Formatter):
    def format(self, text):
        return text.upper()


obj = Upper()
method = obj.format
print(method.__self__ is obj)
print(method.__func__ is Upper.format)
print(obj.preview("ok"))
print(Formatter.format(obj, "ok"))
```

Expected stdout:

```text
True
True
[OK]
ok
```

| Expression | Function selected | Receiver | Result |
|---|---|---|---|
| `obj.format("ok")` | `Upper.format` | obj | `"OK"` |
| `obj.preview("ok")` | `Formatter.preview` | obj | `"[OK]"` |
| inside `preview`, `self.format(text)` | `Upper.format` | obj | `"OK"` |
| `Formatter.format(obj, "ok")` | Explicit `Formatter.format` | obj | `"ok"` |

The last line deliberately selects the base function by name and supplies the receiver explicitly. It is a contrast with ordinary dynamic lookup, not the recommended way to implement cooperative inheritance. Inspecting `__self__` and `__func__` is a debugging technique from 10.02. Do not assume that every method-like attribute of every Python object has these inspection attributes.

### 6.3 Why this matters to engineering

Suppose an application contains `if type(exporter) is TextExporter ... elif type(exporter) is CsvExporter ...` in ten separate call sites. Adding a new exporter may require changing all ten. A single caller using a stable operation avoids that duplication. The selection logic can exist once at an explicit construction or configuration boundary. Branching is not inherently bad: validation, selecting a known mode and deciding business rules often legitimately require conditionals. The problem is scattering concrete implementation knowledge across code that only needs a common operation.

## 7. Duck typing and interface compatibility

An **interface** is the set of operations a caller is allowed to rely on. A **behavioral contract** goes beyond the operation names: it describes accepted input, argument conventions, output and meaning, permitted effects, state changes, failure types and limits. Python supports runtime **duck typing**: a caller can use a suitable object by its supported operations without demanding a particular ancestor.

### 7.1 D05 — No inheritance required

```python
class Formatter:
    def format(self, text):
        return text


class Upper(Formatter):
    def format(self, text):
        return text.upper()


class Bracket:
    def format(self, text):
        return "[" + text + "]"


def render(formatter, text):
    return formatter.format(text)


print(render(Upper(), "ok"))
print(render(Bracket(), "ok"))
print(isinstance(Bracket(), Formatter))

try:
    render(object(), "ok")
except AttributeError as error:
    print(type(error).__name__)
```

Expected stdout:

```text
OK
[ok]
False
AttributeError
```

The unrelated `Bracket` works under the demonstration's small valid-string contract. It is not a subclass of `Formatter`. This is polymorphism through duck typing. A missing operation can fail when used. A method with the wrong signature could fail with `TypeError`; a method returning the wrong value might not fail until much later. Even checking `hasattr(obj, "format")` or `callable(obj.format)` cannot prove that the method accepts the correct arguments, returns the intended value or preserves state. `hasattr` may also invoke attribute lookup with effects. Prefer a documented boundary and meaningful tests rather than treating an attribute check as verification of compatibility.

Formal static structural typing in M11 allows tools to check declared operation shapes without requiring shared inheritance. It can detect some interface mistakes before execution, but cannot prove every behavioral contract or validate external data. This lesson uses runtime behavior only, without requiring a type checker or introducing `Protocol` declarations.

### 7.2 D06 — A matching method name is not a sufficient contract

```python
class WrongSignature:
    def format(self, text, prefix):
        return prefix + text


class WrongResult:
    def format(self, text):
        return len(text)


def render(formatter, text):
    return formatter.format(text)


try:
    render(WrongSignature(), "ok")
except TypeError as error:
    print(type(error).__name__)

result = render(WrongResult(), "ok")
print(type(result).__name__, result)
try:
    print("result=" + result)
except TypeError as error:
    print(type(error).__name__)
```

Expected stdout:

```text
TypeError
int 2
TypeError
```

The first collaborator requires a second argument the caller never agreed to provide. The second returns an integer although the caller needs text. Both have the right method name, and both are callable. The second failure is delayed until the output is consumed; in a larger system it might be reported far away from the true cause. A robust design validates external boundaries and verifies compatible collaborators through tests before integration. Do not wrap an entire call in `except AttributeError` and conclude that the collaborator is missing the method: the same exception can originate from inside a correctly named implementation. Investigate the traceback to distinguish these causes.

## 8. Substitutability and behavioral correctness

### 8.1 What a substitution promise really means

The idea behind behavioral substitutability (often associated with the Liskov substitution principle) is that a caller relying on a base contract should remain correct when a compatible implementation replaces the original. This does not require identical output for every implementation if the documented contract allows different output. It does require preserving what clients are entitled to assume. A base class with a method that promises identity transformation, for example, cannot be correctly specialized by changing that method to uppercase while still claiming the identity promise. The earlier formatter examples use a broader transformation contract: the chosen formatter determines the transformation.

For a simple transform, define requirements before creating the hierarchy. A possible bounded text contract:

- Valid inputs: exact strings consisting of 0–100 characters; this is a chosen exercise policy, not a general requirement of Python strings.
- Successful output: a string, transformed according to the selected formatter's published rule. Empty input is valid. No arbitrary I/O or mutation of external data.
- Invalid type: `TypeError`; too-long input: `ValueError`. Failure must not increment a successful-call count if one is part of the contract.
- If the implementation promises ASCII-only input, it must not masquerade as an implementation of a base contract accepting arbitrary Unicode. It needs a different contract or an explicit input policy at an appropriate boundary.

For an operation with a precondition P, postcondition Q and state invariant I, reason as follows:

```text
Base-valid state and input: I(s) and P(s, x)
Implementation must accept that input (within documented scope).
On success: I(s') and Q(s, x, s', result)
On a specified failure: the stated error and state policy must hold.
```

The derived implementation cannot impose an additional requirement on a caller that was not in the base contract. Its output may satisfy a stronger property, but it cannot remove an existing guarantee. Preserve relevant invariants, allowed state transitions and specified effects, including sequences of operations. The simple pre/post rules are useful engineering checks, not a complete formal proof of behavioral subtyping. Constructor APIs also need separate documentation; a derived class can have a different construction interface without necessarily breaking an already constructed object's instance-operation contract, but factories that rely on compatible constructors need their own checks.

### 8.2 D07 — Inheritance with a broken state contract

Use the stock example from 10.05. The base contract allows removing any positive exact integer up to available stock. Removal of exactly the available quantity must be permitted. Rejected operations must leave quantity unchanged.

```python
class Stock:
    def __init__(self, quantity):
        if type(quantity) is not int or quantity < 0:
            raise ValueError("invalid initial quantity")
        self._quantity = quantity

    @property
    def quantity(self):
        return self._quantity

    def remove(self, amount):
        if type(amount) is not int or not 0 < amount <= self._quantity:
            raise ValueError("invalid removal")
        self._quantity -= amount


class BrokenStock(Stock):
    def remove(self, amount):
        if type(amount) is not int or not 0 < amount < self._quantity:
            raise ValueError("cannot remove last unit")
        self._quantity -= amount


def empty_stock(stock):
    if stock.quantity:
        stock.remove(stock.quantity)
    return stock.quantity


print(empty_stock(Stock(2)))
broken = BrokenStock(2)
print(isinstance(broken, Stock))
try:
    empty_stock(broken)
except ValueError as error:
    print(type(error).__name__, broken.quantity)
```

Expected stdout:

```text
0
True
ValueError 2
```

The broken class has inherited the initialization and property and overrides the removal operation. The interpreter regards it as a subclass, yet the caller `empty_stock` no longer works for a base-valid state. The stricter precondition violates the contract. A reservation policy requiring one unit to remain could be a separate business operation or component with its own interface; do not hide that restriction in a supposedly interchangeable `remove`. Repair by using the inherited removal behavior if the base contract is the intended one, or change the interface and explicitly update consumers if the business contract is genuinely different.

Other violations include returning `None` where callers require a string, returning success after an operation failed, modifying a counter before rejecting an input, introducing unexpected file or network effects, and invalidating an invariant through an overridden method. A subclass may deliberately implement a different contract, but that does not make it a valid substitute for the original one.

## 9. Composition, inheritance and functions: choose by responsibility

Composition is a relationship between objects: a service holds a reference to a collaborator and delegates work. Inheritance is a relationship between classes. A composed collaborator may itself be a subclass or an unrelated duck-typed object. These choices are not mutually exclusive.

```text
Inheritance                          Composition
Upper --is-a--> Formatter            Renderer --uses-a--> formatter
                                           |                  |
                                           |                  +-- Upper
                                           |                  +-- unrelated Bracket
                                           +-- caller of format(text)
```

### 9.1 D08 — Compare a function to an inherited implementation

```python
def upper_text(text):
    return text.upper()


def render_function(transform, text):
    return transform(text)


class Formatter:
    def format(self, text):
        return text


class Upper(Formatter):
    def format(self, text):
        return upper_text(text)


print(render_function(upper_text, "ok"))
print(render_function(str.lower, "OK"))
print(Upper().format("ok"))
```

Expected stdout:

```text
OK
ok
OK
```

A function is an appropriate first choice for a stateless computation with one operation. It is easy to test and can be passed around directly. A class may be warranted when the operation requires configuration, identity, state, related operations or a documented extension point. Even if a class is justified, it need not inherit from your own base if a function or collaborator can express the required reuse.

| Requirement | Likely starting point | Main trade-off |
|---|---|---|
| One stateless transformation | Module function | Minimal interface; no object-owned state |
| Related behavior and per-instance state | Ordinary class | Explicit state; more initialization and tests |
| Orchestration with swappable collaborator | Composition | Boundary and delegation; additional references |
| Genuine shared contract and meaningful common implementation | Single inheritance | Reuse and specialization; dependency on base behavior |
| Different implementations with same required operations | Duck typing | Flexible callers; runtime failures if contract unverified |

Ask: does the derived object satisfy the full base contract? Is the shared implementation stable? Would passing a function or delegating to another object remove the need for the hierarchy? Are there multiple independent dimensions of variation (format, validation, storage), which would produce a combinatorial explosion of subclasses? Separate those dimensions using composition when appropriate. Do not build an inheritance tree solely because nouns in a business domain look related. A database connection is not a database query, and a model-serving service is not an inference engine just because it invokes one.

Inheritance can be a sensible mechanism in framework extension points or class families whose common contract is explicit and tested. It has costs: changes to a base method can affect subclasses; overridable calls create implicit dependencies; changing shared fields or initialization requirements can break descendants. Keep inheritance shallow and intentional. Composition can also be overengineered if every tiny calculation becomes a separate class. Start from a problem, not a pattern.

## 10. D09 — Build a polymorphic local text-export service

### 10.1 Requirements and API design

An ingestion program needs several representations of validated text. Use a base formatter with shared validation and rendering behavior, two subclasses with different transformations, an unrelated compatible formatter, and a service that delegates to any of them. This is a deliberately small local simulation, not a real data-export pipeline or a provider integration.

The public contract for `format(text)` accepts exact `str` values, including empty strings, with at most 100 Unicode code points (Python `len` counts code points, not visual characters or bytes). Return a `str`; the exact transformation belongs to the implementation. Wrong type raises `TypeError`, oversized input raises `ValueError`. The contract does **not** require output length to equal input length; Unicode case conversion can expand some strings, and a bracket formatter adds delimiters. No file or network operations occur. `Renderer.render(text)` returns the result and increments `successful_calls` exactly once on success. Invalid input, provider failures and invalid provider result types do not increment it. The renderer validates input before delegating; individual formatters also validate for direct use. The bounded example includes an output policy of at most 400 code points at the renderer boundary. No output truncation is performed. A collaborator must obey its published behavior and be selected from trusted local code; a post-call check cannot undo side effects of an untrusted implementation.

Object relationships:

```text
                    Formatter
                        ^
              +---------+---------+
              |                   |
        UpperFormatter      LowerFormatter

renderer A --> Renderer object A -- _formatter --> UpperFormatter instance
renderer B --> Renderer object B -- _formatter --> BracketFormatter instance
              each owns _successful_calls         (unrelated class)
```

The renderer has no reason to inherit from the formatter. It is responsible for orchestration and successful-call accounting. It should not hard-code a list of supported concrete formatter classes. The base formatter holds common implementation; `transform` is an extension hook by documented convention. It is public here for readability, not an independently validated external entry point; callers use `format` for the validation contract. `BracketFormatter` uses the same validation function but does not inherit from the base. We intentionally avoid a formal abstract base or protocol until their owning modules.

### 10.2 Complete implementation and example

```python
MAX_TEXT = 100
MAX_RESULT = 400


def validate_text(text):
    if type(text) is not str:
        raise TypeError("text must be a string")
    if len(text) > MAX_TEXT:
        raise ValueError("text is too long")


class Formatter:
    def format(self, text):
        validate_text(text)
        return self.transform(text)

    def transform(self, text):
        return text


class UpperFormatter(Formatter):
    def transform(self, text):
        return text.upper()


class LowerFormatter(Formatter):
    def transform(self, text):
        return text.lower()


class BracketFormatter:
    def format(self, text):
        validate_text(text)
        return "[" + text + "]"


class Renderer:
    def __init__(self, formatter):
        self._formatter = formatter
        self._successful_calls = 0

    @property
    def successful_calls(self):
        return self._successful_calls

    def render(self, text):
        validate_text(text)
        result = self._formatter.format(text)
        if type(result) is not str:
            raise TypeError("formatter must return a string")
        if len(result) > MAX_RESULT:
            raise ValueError("formatter result is too long")
        self._successful_calls += 1
        return result


upper = Renderer(UpperFormatter())
lower = Renderer(LowerFormatter())
bracket = Renderer(BracketFormatter())
print(upper.render("MiXeD"))
print(lower.render("MiXeD"))
print(bracket.render("MiXeD"))
print(upper.render("straße"))
try:
    upper.render(42)
except TypeError as error:
    print(type(error).__name__)
print(upper.successful_calls, lower.successful_calls, bracket.successful_calls)
print(isinstance(BracketFormatter(), Formatter))
```

Expected stdout:

```text
MIXED
mixed
[MiXeD]
STRASSE
TypeError
2 1 1
False
```

### 10.3 Execution trace and correctness

Trace `upper.render("MiXeD")`:

| Step | Component | Action | Counter |
|---|---|---|---:|
| 1 | Renderer | Validate type and length | 0 |
| 2 | Renderer | Resolve `_formatter.format` on an UpperFormatter object | 0 |
| 3 | Formatter | Inherited `format` validates direct-use input | 0 |
| 4 | UpperFormatter | Dynamic dispatch selects `transform`; returns `MIXED` | 0 |
| 5 | Renderer | Verify result type and output length | 0 |
| 6 | Renderer | Increment successful-call counter and return result | 1 |

For the unrelated bracket formatter, step 3 selects its own `format` and step 4 is simply its internal expression. The renderer's code and success accounting are unchanged. For `upper.render(42)`, execution stops at step 1 with `TypeError`, so the collaborator is not called and the count remains two after the earlier two valid calls. For a collaborator exception or invalid result, the count is not incremented because the increment is after the call and all output checks. This is a local sequential guarantee about the renderer counter; it does not guarantee rollback of arbitrary collaborator side effects or thread safety.

Let C be the number of successful calls on a renderer. Its initial value is zero. For every supported sequential call, exactly one of two outcomes occurs: after a valid result it becomes C+1; otherwise the documented counter remains C. Because C starts nonnegative and never decreases through the public operations, it stays nonnegative. This reasoning depends on the trusted collaborator not modifying the renderer's non-public fields and no concurrent execution or asynchronous interruption. Python naming conventions are not access control, as established in 10.05.

The result length check is intentionally at the application boundary, not a general guarantee that a faulty collaborator cannot allocate an enormous object before returning. A production boundary for untrusted execution needs separate process isolation, resource limits and other safeguards; not part of this lesson. The supplied local implementations only transform bounded strings.

### 10.4 Complexity and memory model

Let n be input code points and m output code points. For these local string operations the useful cost model is proportional to input/output length: case conversion examines input characters and may produce a new string; bracket construction copies text into a bounded new result. Model the transformation time as O(n+m) and worst-case additional result storage as O(m). The identity implementation returns the existing string reference; it need not allocate a new string. These are algorithmic estimates for the chosen operations, not a measured benchmark or a universal guarantee about user-defined methods. The current limits make input/output sizes bounded, but using n and m exposes how the design scales if limits are changed.

Delegation does not repeat the transformation; it adds a bounded number of method calls and checks. There is one collaborator reference and one counter per renderer. Python integers are arbitrary precision, so a counter can grow in representation size for extremely large counts; it is not a fixed-width storage guarantee. For ordinary string objects on CPython `len` reads stored length; do not generalize that cost to arbitrary `__len__` implementations. Attribute-resolution cost depends on hierarchy, access mechanics and interpreter implementation; there is no language-level promise of constant-time dispatch. Do not infer that inheritance or composition is universally faster. Measure realistic workloads in M21 if performance matters. Neither choice by itself solves GPU cost or network latency.

## 11. Contract design: interfaces, state and failure

A contract should be observable by the client. Do not specify internal dictionary keys, private counters or inheritance depth unless they are actually part of the public API. Use a table before implementing a new formatter:

| Dimension | Contract decision | How to test |
|---|---|---|
| Argument convention | One positional text argument; the examples also use the name `text` consistently | Call a valid input and invalid type; check keyword use if promised |
| Domain | Exact strings; length 0–100 | Empty, ordinary, Unicode, exactly 100, 101 |
| Output | Exact string according to chosen transformation | Independent expected results, including case expansion |
| State | Service-local successful-call count | Two independent objects; repeated success; rejection nonmutation |
| Failure | Explicit type/length errors, propagate implementation failure | Verify exact exception category and count |
| Effect policy | Pure local transformations; no external I/O | Inspect code and use controlled collaborators |
| Selection | Trusted implementation supplied to service | Use two subclasses and unrelated object with unchanged caller |

A contract shared by multiple implementations must leave room for the intended variation. The expectation that every formatter returns uppercase would exclude lower and bracket formatters. Conversely, a contract promising only 'returns something' is too weak to protect consumers. Separate a common contract (string in/string out, failure policy) from implementation-specific semantics (upper, lower, bracket). Test both. This distinction helps when designing data connectors, model adapters and reusable task execution interfaces: a common result shape is not enough if the meaning, units, latency limits, error semantics or state ownership differ.

## 12. D10 — Automated behavioral and substitutability tests

The following script repeats the exact model from D09, then tests it as a standalone program. `unittest.TestCase` is a base class provided by the standard library, and the test class specializes it with test methods. For today use it as a familiar framework rather than studying its internal inheritance mechanisms. The tests use fresh objects rather than depending on previous test order. Run with `-v` for individual results.

```python
import unittest


MAX_TEXT = 100
MAX_RESULT = 400


def validate_text(text):
    if type(text) is not str:
        raise TypeError("text must be a string")
    if len(text) > MAX_TEXT:
        raise ValueError("text is too long")


class Formatter:
    def format(self, text):
        validate_text(text)
        return self.transform(text)

    def transform(self, text):
        return text


class UpperFormatter(Formatter):
    def transform(self, text):
        return text.upper()


class LowerFormatter(Formatter):
    def transform(self, text):
        return text.lower()


class BracketFormatter:
    def format(self, text):
        validate_text(text)
        return "[" + text + "]"


class Renderer:
    def __init__(self, formatter):
        self._formatter = formatter
        self._successful_calls = 0

    @property
    def successful_calls(self):
        return self._successful_calls

    def render(self, text):
        validate_text(text)
        result = self._formatter.format(text)
        if type(result) is not str:
            raise TypeError("formatter must return a string")
        if len(result) > MAX_RESULT:
            raise ValueError("formatter result is too long")
        self._successful_calls += 1
        return result



class FailingFormatter:
    def format(self, text):
        raise RuntimeError("controlled local failure")


class WrongResultFormatter:
    def format(self, text):
        return 123


class OversizedResultFormatter:
    def format(self, text):
        return "x" * 401


class RecordingFormatter:
    def __init__(self):
        self.received = []

    def format(self, text):
        self.received.append(text)
        return text


class RendererTests(unittest.TestCase):
    def test_common_contract_and_specific_results(self):
        cases = [
            (Formatter(), "MiXeD"),
            (UpperFormatter(), "MIXED"),
            (LowerFormatter(), "mixed"),
            (BracketFormatter(), "[MiXeD]"),
        ]
        for formatter, expected in cases:
            with self.subTest(formatter=type(formatter).__name__):
                renderer = Renderer(formatter)
                result = renderer.render("MiXeD")
                self.assertIs(type(result), str)
                self.assertEqual(result, expected)
                self.assertEqual(renderer.successful_calls, 1)

    def test_unrelated_implementation(self):
        formatter = BracketFormatter()
        self.assertNotIsInstance(formatter, Formatter)
        self.assertEqual(Renderer(formatter).render("ok"), "[ok]")

    def test_empty_and_length_boundary(self):
        for formatter, empty, boundary in [
            (Formatter(), "", "a" * 100),
            (UpperFormatter(), "", "A" * 100),
            (LowerFormatter(), "", "a" * 100),
            (BracketFormatter(), "[]", "[" + "a" * 100 + "]"),
        ]:
            with self.subTest(formatter=type(formatter).__name__):
                renderer = Renderer(formatter)
                self.assertEqual(renderer.render(""), empty)
                self.assertEqual(renderer.render("a" * 100), boundary)
                self.assertEqual(renderer.successful_calls, 2)

    def test_unicode_expansion(self):
        renderer = Renderer(UpperFormatter())
        self.assertEqual(renderer.render("straße"), "STRASSE")
        self.assertEqual(renderer.successful_calls, 1)

    def test_direct_formatter_validation(self):
        for formatter in (Formatter(), UpperFormatter(), LowerFormatter(), BracketFormatter()):
            with self.subTest(formatter=type(formatter).__name__):
                with self.assertRaises(TypeError):
                    formatter.format(True)
                with self.assertRaises(ValueError):
                    formatter.format("x" * 101)

    def test_invalid_input_not_delegated(self):
        recorder = RecordingFormatter()
        renderer = Renderer(recorder)
        self.assertEqual(renderer.render("first"), "first")
        for value in (None, True, 3, ["x"]):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    renderer.render(value)
        with self.assertRaises(ValueError):
            renderer.render("x" * 101)
        self.assertEqual(recorder.received, ["first"])
        self.assertEqual(renderer.successful_calls, 1)

    def test_failure_not_counted(self):
        renderer = Renderer(FailingFormatter())
        with self.assertRaisesRegex(RuntimeError, "controlled local failure"):
            renderer.render("ok")
        self.assertEqual(renderer.successful_calls, 0)

    def test_wrong_result_not_counted(self):
        renderer = Renderer(WrongResultFormatter())
        with self.assertRaises(TypeError):
            renderer.render("ok")
        self.assertEqual(renderer.successful_calls, 0)

    def test_oversized_result_not_counted(self):
        renderer = Renderer(OversizedResultFormatter())
        with self.assertRaises(ValueError):
            renderer.render("ok")
        self.assertEqual(renderer.successful_calls, 0)

    def test_independent_renderer_state(self):
        shared = UpperFormatter()
        a, b = Renderer(shared), Renderer(shared)
        a.render("a")
        a.render("b")
        self.assertEqual((a.successful_calls, b.successful_calls), (2, 0))

    def test_read_only_count(self):
        renderer = Renderer(Formatter())
        with self.assertRaises(AttributeError):
            renderer.successful_calls = -1
        self.assertEqual(renderer.successful_calls, 0)


if __name__ == "__main__":
    unittest.main()
```

Expected test summary (elapsed time and individual reporting order are environment dependent): 11 tests run, `OK`, exit status zero. Subtests exercise several cases under one named test. The recording collaborator is a small educational observation device, not an advanced mocking framework; M11 and M09 own test-double theory. No network, filesystem or model is mocked to conceal a broken real implementation. All the local transformation implementations actually execute.

### 12.1 Verify that the tests can fail

Make a temporary copy of D10. Change one production line at a time, keep tests unchanged, run the suite, record the failing test names, then restore the line and rerun:

- In `UpperFormatter.transform`, replace `return text.upper()` with `return text`. Expected: specific result, length-boundary or Unicode tests fail; a weak suite that tests only output type might miss the bug.
- In `Renderer.render`, move `_successful_calls += 1` immediately before the collaborator call, removing the original increment. Expected: controlled provider failure, wrong-result and oversized-result tests fail because rejected operations are counted.

These are controlled negative experiments, not fixes to the contract. If the mutation survives, analyze the missing observation and add a meaningful independent test. Record the defect and actual failure, not just a green test count. Do not delete tests, change their expected values, suppress errors, or replace the code under test to make them pass. This is particularly important when reviewing AI-generated changes. A finite suite is evidence for tested behaviors, not mathematical proof of all possible substitutions.

## 13. Systematic debugging, design review and transfer

### 13.1 Debugging a polymorphic call

When a caller receives an unexpected result, isolate the smallest input and reproduce the call. Write down which operation the caller expects, the concrete receiver, required arguments, expected output, and pre/post state. Read the traceback from the reported failing line and locate the actual method call, rather than assuming that the class you first read contains the executed function.

| Symptom | Possible cause | Investigation and correction |
|---|---|---|
| `AttributeError` | Missing method or missing attribute inside a method | Inspect traceback; inspect class/instance namespaces on known local objects; implement required operation or initialize state |
| `TypeError` at invocation | Missing `self`, extra required parameter, noncallable shadowing attribute | Inspect definition and actual call; match the documented signature |
| Return type wrong | Implementation violates result contract | Test independent expected result; enforce explicit boundary where needed |
| Base result instead of derived result | Incorrect receiver or explicit base invocation | Inspect `type(obj)` and, for ordinary bound methods, `obj.method.__func__`; invoke the intended receiver |
| Subclass state missing | Custom initializer omitted necessary setup | Review inherited initialization; follow 10.07 before adding custom initializer |
| State leaks between receivers | Shared mutable class attribute or shared collaborator | Draw actual references; decide ownership; create per-instance state where required |
| `isinstance` is true but operation fails | Behavioral contract violation | Test base-valid inputs, errors and invariants for every implementation |
| Caller rejects unrelated compatible object | Concrete-type condition used for behavior dispatch | Remove unnecessary restriction if trust and contract permit; test actual behavior |
| Unexpected counter increase after failure | Mutation occurs before validation or return check | Move accounting to successful path; compare before/after state |

Do not introspect arbitrary hostile objects or invoke unknown extension code merely to check whether it is compatible. Ordinary attribute access can run user-defined code. Work with trusted local instances here. Do not catch every exception and return a default value; this can hide genuine programming defects. Catch only a documented recoverable failure, at the correct boundary, and preserve useful diagnostic information without leaking sensitive input.

### 13.2 Review and refactor without silently changing contracts

A small design review starts from the requirements. Ask whether the base type has a real contract, whether every derived implementation obeys it, whether a caller depends on concrete identity unnecessarily, and whether inherited state is initialized. Identify shared mutable state, hidden base-method dependencies and surprising side effects. A subclass that overrides nearly all methods may not be a meaningful subtype. Conversely, extracting a shared validator to a pure helper can preserve behavior without forcing an inheritance relationship.

Refactor in small steps: capture behavioral tests, change one collaboration or class relationship, rerun tests, review changed public behavior and document the reason. If you must change the business contract (for example requiring stock to keep one unit reserved), state that explicitly and update clients and tests as a separate requirement change. Do not disguise a breaking behavioral change as a refactoring. Full review and refactoring practices belong to 10.12 and M16.

### 13.3 Engineering transfer scenarios

| Engineering area | Illustrative problem | Relevant choice and contract |
|---|---|---|
| Software/backend | Render a response in different formats | Pass a compatible renderer; define accepted payload and error policy |
| Data engineering | Export synthetic records to text or structured representations | One exporter interface, validate schema and output semantics; choose encoding at boundary |
| DevOps/SRE | Parse different service health reports | Separate parsing and health-policy components; distinguish missing data from unhealthy status |
| Machine learning | Swap local preprocessing implementations | Same input/output shape and units; preserve feature order and missing-value policy |
| MLOps | Run evaluation with different scoring components | Document score direction, range, denominator and failure semantics; don't assume two scores mean the same thing |
| Generative AI | Swap inference adapters in a service | Contract for request, output shape, error categories and supported capabilities; real models can differ in quality and behavior |
| Agent engineering | Select a tool implementation with a common invocation interface | Validate inputs, enforce permission and effect boundaries separately; an interface is not authorization |
| AI infrastructure | Swap request routers or batching policies | Preserve routing and accounting contracts, measure latency and costs separately; do not infer a cost saving from OOP alone |

These are illustrative applications, not claims that the local examples implement production integrations. A real LLM provider can differ in streaming, token accounting, context length, rate limits, tools and privacy. A common method name `generate` cannot guarantee identical behavior. Interface design must honestly expose or negotiate capability differences. Later disciplines teach deployment, concurrency, failure recovery, security, system evaluation and performance measurement.

### 13.4 Compatibility, safety and cost

The syntax and core runtime features used here are established Python features, not dependent on newly introduced 3.13 syntax. Use the roadmap baseline nevertheless; version-dependent details of Unicode mapping, exception messages and implementation optimizations may differ. Test exception categories and explicitly promised messages, not arbitrary interpreter-generated text. Full static typing and interpreter internals are later topics. There are no third-party dependencies to install. Exercises should keep input lengths bounded, use only synthetic data, and avoid dynamically importing or executing untrusted code based on external provider names. A simple local mapping of known choices is sufficient when selection is required. No real secrets, billing accounts or deployment are needed. Resource cleanup here is limited to temporary scripts and local evidence; no external resource acquisition occurs.

## 14. Guided practical coding exercises

Shared setup for G01–G03: Python 3.13, local disposable scripts, standard library only; review §§4–12 and M06/M09. Inputs are synthetic. For each exercise predict output, type or modify the specified example, record state and test evidence, then perform the independent variation without copying another solution. Limit iterations to the provided small cases; do not install additional libraries or use remote services. Use `unittest` or normal-mode illustrative assertions for tests, never `assert` as external-input validation. No static checker is required yet. Clean up temporary artifacts you create. Each exercise's contract defines the intended behavior, and tests should be based on it.

### G01 — Trace and extend a single-inheritance formatter (beginner)

**Purpose:** distinguish inherited behavior, overriding and separate object state. Prerequisites: §§4–6, 10.02–03. Start with D01. Add a subclass named `UpperExporter` that inherits `Exporter`'s initializer and provides `export(text)` with the same counting behavior and an uppercase result for valid string inputs. For this isolated exercise accept only exact strings up to 100 code points, including empty; explicitly reject other values with `TypeError` or too-long strings with `ValueError` before mutation in both implementations. The two classes must use the same input policy; keep it in a shared pure function if needed. No custom initializer is necessary. Work with two derived objects and one base object.

**Guided steps:** draw their type relationships; identify the inherited initializer; trace `calls` before and after a successful operation; choose the appropriate implementation for `export`; test two independent instances; verify type relationships with `isinstance` and `issubclass`. Revisit D01 for the state diagram and D02 for the override syntax. For the independent variation add `LowerExporter` and preserve the same input/counting policy without rewriting the caller. Avoid accidentally mutating a class-level counter or calling both increment paths.

| Acceptance ID | Case | Required result |
|---|---|---|
| G1-01 | upper export `"Ab"` | `"AB"`, calls increases from 0 to 1 |
| G1-02 | second derived object has not been called | calls remains 0 |
| G1-03 | empty string | empty output, successful count increases once |
| G1-04 | `True` or 101-character string | respective error; count unchanged |
| G1-05 | lower export `"Ab"` | `"ab"`; unchanged caller works |

Deliver your temporary implementation, object diagram, trace table, independently expected results and test log. Complexity is proportional to string processing, and state is one counter per instance. Explain why inherited functions do not imply shared counters.

### G02 — Verify compatible and incompatible collaborators (intermediate)

**Purpose:** separate class membership from interface compatibility and behavior. Prerequisites: §§6–8 and exception tracing. Start with D05–D07. For a valid-string-only teaching caller `render`, add an unrelated `Repeat` class whose method returns the input twice, then intentionally introduce a collaborator whose same-named method requires an extra positional parameter. Trace a valid call and diagnose the incompatible signature. Next use the stock contract to identify precisely why `BrokenStock` is not a behavioral substitute. Repair the broken stock implementation by preserving the base removal contract. For the independent variation implement a different compatible formatter and write a negative case where a method returns the wrong type. Do not require all formatters to inherit the same base.

| Acceptance ID | Case | Required result |
|---|---|---|
| G2-01 | repeat formatter receives `"ok"` | `"okok"`; caller remains unchanged |
| G2-02 | empty string | empty string |
| G2-03 | incompatible required parameter | `TypeError` on call, correctly traced |
| G2-04 | repaired stock, quantity 2, remove 2 | quantity 0 |
| G2-05 | repaired stock, quantity 2, remove 3 or True | `ValueError`, quantity 2 |

The formatter part is limited to valid exact strings of length ≤100 and trusted collaborators; invalid text handling is exercised in G03 and independent tasks. Explicitly document that narrower exercise scope. The stock path validates exact integers. Complexity is bounded by input length and the small number of stock operations. Deliver signature and substitution explanations, tests, observed exceptions and a diagram of caller-to-collaborator references. Diagnose the actual failing line, not merely the exception name.

### G03 — Extend and challenge the composed renderer (intermediate)

**Purpose:** preserve a common public contract through an extension and verify negative behavior. Prerequisites: §§9–12, 10.05. Start with D09 and D10. Add a `TrimFormatter` subclass whose hook returns `text.strip()`. Do not change `Renderer` or `Formatter`. Add a test for the exact new transformation and verify the shared input/output rules. Run both specified intentional defects independently using the unchanged existing tests, restore and run again. For the independent variation create an unrelated formatter with another small transformation (for instance adding a fixed label), test compatibility and explain whether it needs inheritance at all.

| Acceptance ID | Case | Required result |
|---|---|---|
| G3-01 | trim `" a "` | `"a"`, count 1 |
| G3-02 | trim empty or all spaces | `""`, each success counted once |
| G3-03 | `None`, oversized input | required error, count unchanged |
| G3-04 | unrelated formatter | unchanged renderer accepts compatible behavior |
| G3-05 | both injected defects | failing independent tests; restored suite green |

Deliver the small extension diff, tests, mutation logs, actual interpreter version and justification of extension mechanism. Keep input/output policies of D09; no additional I/O. Explain the cost of transformation versus a method call and why output validation cannot reverse an arbitrary collaborator's effects.

## 15. Independent coding exercises and integrated problem

Implement each independently; no complete solutions are supplied. Shared environment and safety policy: Python 3.13 standard library, bounded synthetic data, no external packages, network or credentials. Use a disposable script and explicit runtime validation before mutation. Treat the exercise-specific contract as authoritative. For each task provide a design sketch, executable code, independent test cases and observed results, including a failed test and correction. Use normal Python mode, keep testing independent of implementation, clean up temporary files, and explain complexity and relevant state ownership. Formal static typing is not a prerequisite. The graduated hints are optional; first derive the contract and decomposition yourself.

### I01 — Pluggable score labels (beginner)

**Objective:** implement specialization and runtime polymorphism, then verify common and implementation-specific behavior. Associated lesson: §§4–8; prerequisites: ordinary methods, conditions, exceptions and tests.

**Problem:** a small evaluation utility displays integer scores from 0 to 100. Create a base `ScoreLabel` class with `label(score)` returning the decimal text (for example `"75"`). Implement `PercentLabel` as a subclass whose output includes `%`. Implement `BandLabel` as an unrelated class whose output is `"low"` for 0–49, `"high"` for 50–100. A caller `display(labeler, score)` must return the label through one method call without branching on concrete classes. Exact integers only: reject Boolean or other types with `TypeError`; integers outside 0–100 raise `ValueError`. All implementations follow that policy, including direct calls. No state or I/O is required. Decide whether sharing a pure validation function is simpler than placing validation only in a base class. The classes should implement the same general label operation, not claim that all implementations return decimal text.

| Acceptance ID | Input/condition | Expected |
|---|---|---|
| I1-01 | base, 75 | `"75"` |
| I1-02 | percent, 75 | `"75%"` |
| I1-03 | band, 49 / 50 | `"low"` / `"high"` |
| I1-04 | all labelers, 0 / 100 | valid respective labels |
| I1-05 | True / 2.5 / "75" | `TypeError` |
| I1-06 | -1 / 101 | `ValueError` |
| I1-07 | unrelated labeler | unchanged caller works; no subclass relationship |

Hints: (1) separate valid-score policy from representation; (2) one public method shape, three result rules; (3) construct an independent test table covering all labelers. Complexity: constant bounded work for this score domain; no stored state needed. Deliver classes, caller, tests, a class diagram, and a short decision explaining whether plain functions would suffice. Mastery requires meeting all cases and adding a fourth representation without changing `display`.

### I02 — Inventory policy: substitution versus composition (intermediate)

**Objective:** apply substitutability to stateful business rules and choose an appropriate composition boundary. Associated lesson: §§8–9 and 10.05; prerequisites: stock invariants, properties and validation.

**Problem:** create `Stock` with an initial exact integer quantity ≥0 and a read-only `quantity` property. The public `remove(amount)` accepts positive exact integers up to current quantity inclusive, raises `ValueError` for invalid amount, and leaves state unchanged on rejection. `remove` returns `None` on success. Invalid initial quantity also raises `ValueError`. A separate `SafetyStockPolicy` object requires at least one unit to remain after a successful policy-controlled removal; it has `request_removal(stock, amount)`. It must reject requests that violate that business policy without mutation. Do not replace the base `Stock.remove` contract by imposing the policy in a subclass. For the policy, validate exact positive integer amount before checking the reserve; delegate actual stock removal through the public operation. It returns `None` on success; rejects invalid input/insufficient stock or a reserve violation with `ValueError`. Use a zero-initial-stock example: zero is legal at construction, but policy removal cannot succeed until stock exists. No restocking method required in this exercise. State is owned by Stock; the policy is stateless and does not mutate private fields.

| Acceptance ID | Input/condition | Expected |
|---|---|---|
| I2-01 | Stock(2).remove(2) | quantity 0, returns None |
| I2-02 | stock with quantity 2; policy requests 2 | ValueError, quantity 2 |
| I2-03 | stock with quantity 2; policy requests 1 | quantity 1, returns None |
| I2-04 | either path; True, 0, -1, "1", or amount greater than available | ValueError, state unchanged |
| I2-05 | invalid initialization (True, -1, "2") | ValueError |
| I2-06 | zero-initial stock; policy requests 1 | ValueError, quantity 0 |
| I2-07 | two stock objects; adjust only A | B unchanged |
| I2-08 | ordinary assignment to quantity property | AttributeError, state unchanged |

Hints: (1) write two operation contracts; (2) keep one owner of quantity and use delegation; (3) test base-valid removal of exactly all units to catch a stricter-subclass defect. Complexity: constant number of checks and operations for ordinary bounded values; arbitrary-precision integer cost is not constant for unbounded magnitudes. Use small quantities, e.g. 0–1000, in tests. Deliver source, tests, diagram, invariant reasoning and a justification of composition. Explain why moving policy into a subclass override changes the behavioral promise.

### I03 — Local inference adapter selection (challenge)

**Objective:** combine compatible implementations, controlled delegation, validation and explicit service-local state. Associated lesson: §§7–13; prerequisites: class design, function calls and tests.

**Problem:** build a simulated inference service without a real AI model. Define `InferenceAdapter` with `predict(text)` returning the unchanged string after validation, `UpperAdapter` as a subclass implementing an uppercase prediction (not actual inference), and an unrelated `ReverseAdapter` returning the reversed string. For every adapter, accept exact strings of length 1–100, reject other types with `TypeError`, and reject empty or too-long inputs with `ValueError`. The common contract allows different string transformations; specific adapter behavior must be tested. A separate `InferenceService(adapter)` stores the supplied trusted adapter and exposes `predict(text)` and a getter-only `successful_calls` property initialized to zero. Validate before invoking the adapter. Check that the returned value is an exact string with length 1–400; wrong type raises `TypeError`, invalid length raises `ValueError`. Propagate controlled adapter exceptions; increment only after all checks succeed. No remote call or actual model computation. Do not hard-code concrete adapter type checks. The service's counter belongs to the service, even when two services share one adapter. Use only deterministic local implementations.

| Acceptance ID | Case | Expected |
|---|---|---|
| I3-01 | identity adapter, "Ab" | "Ab", count 1 |
| I3-02 | upper adapter, "Ab" | "AB", count 1 |
| I3-03 | unrelated reverse adapter, "Ab" | "bA", count 1 |
| I3-04 | valid boundary: 100 ASCII letters | correct result, one success |
| I3-05 | None / True / integer | TypeError; no delegation or count increase |
| I3-06 | empty / 101 letters | ValueError; no delegation or count increase |
| I3-07 | trusted failing collaborator raises RuntimeError | propagate; unchanged count |
| I3-08 | collaborator returns integer / empty / 401 letters | TypeError / ValueError / ValueError; unchanged count |
| I3-09 | two services share one adapter, only A called | A count 1, B count 0 |
| I3-10 | ordinary assignment to count | AttributeError |
| I3-11 | direct adapter calls with invalid input | same declared input errors |

Hints: (1) sketch the adapter contract separately from service responsibilities; (2) design three small adapters with one shared validation function where useful; (3) a recording collaborator can prove invalid inputs never reach the adapter; (4) derive negative tests before coding output validation or count updates. Complexity: model string transformation in terms of n input and m output code points; explain per-service state and why this bounded simulation says nothing about real model latency, memory or token cost. Deliver a class diagram and object-reference diagram, source code, acceptance test log, one defect injection and repair, and a short architecture decision explaining why the service uses composition even though one adapter uses inheritance. Independently add another compatible local adapter without editing the service.

## 16. Knowledge assessment, independent trace and AI-assisted review

Answer the following without AI and before running code. Verify afterward with small experiments. The goal is explanation plus evidence, not recall of terminology alone.

1. Explain inheritance and polymorphism separately. Can either exist without the other? Use concrete examples.
2. What is the difference between a class relationship and an object-reference relationship?
3. Explain why an inherited initializer can create independent state on two derived instances.
4. Explain `type(obj) is Base`, `isinstance(obj, Base)` and `issubclass(Derived, Base)`. Which, if any, proves a behavioral contract?
5. Trace an inherited method that calls `self.format(text)` when a derived class overrides `format`.
6. Contrast overriding with writing two same-named ordinary definitions in one class body.
7. Describe duck typing; explain why `hasattr` is not a sufficient interface test.
8. Give a signature violation and a result violation with the same method name.
9. Define precondition, postcondition, invariant and error policy; explain how a stricter stock removal rule violates substitution.
10. Explain why upper and lower outputs may both satisfy a common contract even though the values differ.
11. Choose a pure function, inheritance or composition for a stateless transform, a configurable stateful adapter and a service using adapters. Justify each.
12. Describe two tests that catch a real contract violation without relying on private attribute names or weakening the tests.

**Independent execution-tracing challenge:** from memory, write a base `Label` with a method `label(text)` that returns text and an inherited method `preview(text)` that wraps `self.label(text)` in square brackets. Add `UpperLabel` overriding `label` to uppercase and an unrelated `ReverseLabel` implementing only `label` by reversal. Make a caller that invokes `label` and does not inspect concrete type. Predict the results for `"Ab"`, for `UpperLabel().preview("Ab")`, and for explicitly selecting `Label.label` with an UpperLabel receiver. Predict what happens if the caller attempts `preview` on ReverseLabel. Draw the lookup and receiver for each. Then add a service owning its own count and holding a reference to either compatible labeler. Test two services sharing one stateless labeler. Include an invalid collaborator and explain exactly which contract fails. No full solution or answer key is provided; verify independently after recording predictions.

**AI-assisted coding verification:** write your initial contract, implementation and expected test cases independently. AI may then critique a small diff, suggest counterexamples or ask review questions. Check whether generated changes hard-code concrete types, strengthen preconditions, silently change result meaning, skip initialization, introduce shared class state, catch and suppress errors, count failed calls as successes, bypass output checks, or add needless frameworks and dependencies. Review the actual source changes rather than trusting an AI summary. Do not allow AI to change test expectations to match defective code, delete negative cases, or replace actual local implementations with mocks. Run the unchanged tests against known defects and repair them. Do not send private data, API keys or untrusted executable commands to an assistant. Record which suggestions were accepted or rejected and why. Finally, reproduce one small subclass and one composition design without AI and defend every relevant line.

## 17. Mastery gate, completion evidence and downstream learning

Pass the following lesson-level gates before advancing your learning. They support, not replace, the module's scheduled completion gate. A generated file, a read-through, or a green test suite copied from this lesson does not establish your mastery.

| Gate | Required independent evidence |
|---|---|
| GATE-01 — Admission | Diagnostic passes or documented remediation and successful retry |
| GATE-02 — Inheritance | Draw a class hierarchy and two instance diagrams; implement inherited attributes and state; explain base/derived membership |
| GATE-03 — Overriding | Trace an inherited method calling an override and contrast with explicit base-function invocation |
| GATE-04 — Polymorphism | One unchanged caller supports two derived implementations and an unrelated compatible object |
| GATE-05 — Behavioral contract | Define domain, result, error and state requirements; demonstrate and repair a substitution violation |
| GATE-06 — Design selection | Explain a function-based alternative and implement a composition boundary; justify each decision |
| GATE-07 — Independent implementation | Complete I01–I03, passing their acceptance cases with independently derived expectations |
| GATE-08 — Verification | Run regression tests and show detection of the two intentional D10 defects, restore and rerun |
| GATE-09 — Defense and evidence | Complete independent trace, add compatible implementation without changing caller, document results and explain without AI |

Critical blockers include inability to trace the actual receiver, a subclass that violates the declared base contract, invalid inputs mutating state, concrete-type dispatch excluding a required compatible object, failed required tests, or inability to modify code independently. Remediate the smallest failing concept and rerun the applicable gate and affected regression suite. Do not compensate for a critical failure by averaging scores across unrelated questions.

Evidence record: lesson ID, actual interpreter/patch/OS, workspace, dependencies (standard library only), commands, diagrams, contracts, expected and observed inputs/outputs, actual exit codes and test results, defect diff and repair, design alternatives, AI assistance and rejected suggestions, outstanding gaps and remediation. Store synthetic data only. Use the approved stage progress tracker and completion-evidence template when available; this local evidence checklist is not a replacement for those standards.

Next lesson: [10.07 — Inheritance and super constructor chaining](07-inheritance-and-super-constructor-chaining.md). It expands the initializer question deliberately deferred here: what happens when a subclass defines its own initializer, and how can it preserve inherited setup? 10.08–11 develop dataclasses and state models; 10.12 reviews class designs. The later inventory domain model project primarily uses composition, explicit validation and state transitions. Do not force an inheritance hierarchy into that project unless a genuine substitutable class family emerges. M11 formalizes interfaces, M13 deepens object dispatch, and M16 expands the design trade-offs. The data engineering, ML and AI disciplines will build on these capabilities rather than treating them as substitutes for domain and systems knowledge.
