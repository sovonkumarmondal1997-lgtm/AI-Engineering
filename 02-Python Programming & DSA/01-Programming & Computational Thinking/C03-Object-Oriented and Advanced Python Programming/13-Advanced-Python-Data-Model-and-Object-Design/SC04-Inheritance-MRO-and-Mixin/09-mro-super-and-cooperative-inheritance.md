# MRO, `super()` and cooperative inheritance

**Lesson:** 13.09 · Category position 59/69 · Module position 10/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC04-Inheritance-MRO-and-Mixins/`  
**File:** `09-mro-super-and-cooperative-inheritance.md`  
**Baseline:** Python 3.13, standard library, ordinary classes using the default metaclass, synchronous execution  
**Suggested study time:** 4–7 hours, plus independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a local machine-learning evaluation component that needs configuration validation, a name and a reusable base operation. Two branches of its class hierarchy inherit the same base. If both branches directly call the base initializer, that initializer may run twice. If each branch assumes the other will initialize the base, required state might be absent. Python provides a consistent method-resolution order and a delegation mechanism, but it does not automatically make every hierarchy cooperative.

This lesson teaches you to derive that order, use it to predict real execution and design classes that deliberately cooperate. It extends M10.07's introductory constructor chaining and 13.01's construction semantics. It supplies the MRO prerequisite for 13.11's descriptor lesson, which was generated earlier than this file. The next lesson, 13.10, examines mixin design and multiple-inheritance pitfalls in greater depth. Later runtime engineering owns custom metaclasses, C-level implementation and lookup caches; software design modules own larger architectural patterns. No framework or model training is needed here.

By the end you should independently be able to:

- Draw single, multiple and diamond inheritance hierarchies; identify direct bases, ancestors and the ordered search path.
- Calculate the default C3 linearization by hand, explain local precedence and monotonicity, and verify it using `__mro__` and `mro()`.
- Explain why depth-first traversal is insufficient and why certain hierarchies cannot be constructed.
- Trace zero-argument and explicit `super()` with instance and class receivers, distinguishing the search anchor from the actual receiver.
- Implement cooperative constructors and ordinary methods with compatible contracts, explicit terminal behavior, argument forwarding and predictable failure.
- Detect skipped, duplicated and incorrectly ordered behavior using tests and logs, without treating MRO as a guarantee of method execution.
- Justify choosing single inheritance, multiple inheritance or explicit composition for a specific engineering problem.

### 1.1 Admission diagnostic

| Prior knowledge | Independent diagnostic | Remediation if unsuccessful |
|---|---|---|
| M02/M04: references, argument binding, keyword arguments | Explain how two references can point to one object and trace a function accepting `**kwargs`. | Review mutability and argument binding. |
| M10.02–07: classes, self, overriding, composition and base initialization | Write a parent with a required field and a child that calls `super().__init__`. Explain the bound receiver. | Revisit M10, especially 10.07. |
| M06/M09: exceptions and tests | Distinguish `TypeError` and `ValueError`; write a test for an invalid constructor input. | Review explicit validation and unittest basics. |
| M11: annotations and interface contracts | Explain why a type hint is not runtime validation. | Review M11.09 and callable contracts. |
| 13.01: construction | Explain `__new__` vs `__init__` and why a normal initializer returns None. | Revisit construction traces. |
| 13.11: descriptor lookup (optional preview) | Identify the first matching class entry in an MRO. | Read this lesson first, then revisit 13.11. |

Do not infer prior mastery from the existence of lesson files. If a diagnostic fails, repair the relevant gap and repeat the task. In the roadmap learning sequence, study 13.09 and 13.10 before comprehensive descriptor lookup in 13.11. Generation order is not learning order.

### 1.2 Study and execution procedure

Use a supported Python 3.13 patch release. Check `python --version` and `python -c "import platform; print(platform.python_implementation())"`. On a system where the executable has a different name, use that interpreter consistently. Work in an isolated local practice directory, optionally a virtual environment as taught in M08. No installation, account, secret, GPU, network or real business records are required. Every fenced `python` block is a standalone script; save it to a temporary `.py` file and run it with the selected interpreter. The guided blocks include `unittest` suites. Use normal mode, not `-O`, because demonstration assertions are test oracles. Expected outputs are predictions, not your execution records.

For each example: draw the hierarchy, calculate the MRO before running, predict the receiver and calls, execute, compare with your prediction, introduce one controlled defect on a copy, test and restore. Do not change bases dynamically or execute untrusted classes. Class definitions and method calls can execute arbitrary Python code. Keep all experiments local and small; stop a recursively looping experiment rather than increasing the recursion limit. Remove temporary files after preserving evidence.

## 2. Inheritance and method resolution from first principles

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Direct base | A class listed in a class's base list, such as `Base` in `class Child(Base)`. |
| Ancestor | A direct or indirect base. |
| Override | A same-named attribute or method supplied by a more specialized class. |
| Receiver | The instance (or class for class methods) passed to a bound method. |
| MRO | An ordered linearization of a class and its ancestors, used in class-namespace search. |
| Linearization | Converting a branching inheritance graph into a consistent ordered list. |
| Diamond | Two branches derive from a common ancestor, and a descendant inherits both branches. |
| Cooperative method | A method that follows a shared protocol and delegates to the next implementation when appropriate. |
| Terminal implementation | The final participant that completes the shared operation rather than forwarding indefinitely. |
| Local precedence | Respect for the order of direct bases written in a class declaration. |
| Monotonicity | Relative ordering established in an ancestor's linearization is preserved in a descendant's linearization. |

Inheritance defines a relationship between classes, not a set of separately allocated parent objects. A normal instance of a derived class is one object whose methods can be defined in several ancestors. Each bound method can act on that same receiver. Its class is not a copy of all base namespaces.

### 2.2 Single inheritance

```
Report -> Named -> object
(arrows point to direct base classes)
```

The ordinary MRO is `Report, Named, object`. When a class-namespace search for `describe` is needed, Python examines the ordered classes until it finds a matching entry. Binding and descriptor rules then determine the value obtained; recall that ordinary instance lookup also considers local fields and descriptor precedence. The MRO is not a full description of all attribute lookup.

**Block 1 — inherited methods and bound receivers.** Predict each line.

```python
class Named:
    def __init__(self, name: str) -> None:
        self.name = name

    def describe(self) -> str:
        return self.name


class Report(Named):
    def describe(self) -> str:
        return "report:" + super().describe()


r = Report("run-1")
print([c.__name__ for c in Report.__mro__])
print(r.describe())
print(r.describe.__self__ is r)
print(Named.describe(r))
```

Expected output:

```text
['Report', 'Named', 'object']
report:run-1
True
run-1
```

`Report` inherits `Named.__init__`; its class call does not create a second Named object. `r.describe` binds the Report override to `r`. The call through `super()` locates Named's implementation and binds it to the same `r`. The explicit `Named.describe(r)` call starts at the named implementation; it does not perform the same dispatch as `r.describe()`.

### 2.3 Multiple inheritance and diamonds

```
        Root
       /    \
    Left    Right
       \    /
        Both
```

`class Both(Left, Right)` declares two immediate bases. Left and Right each derive from Root. The MRO is `Both, Left, Right, Root, object`. Root occurs once even though it is reachable through two paths. This is not equivalent to recursively exploring Left all the way to Root, then Right. Such a traversal can put a shared ancestor before a more specialized sibling and may visit ancestors repeatedly.

**Block 2 — roadmap diamond and base-order reversal.**

```python
class Root:
    def run(self) -> list[str]:
        return ["root"]


class Left(Root):
    def run(self) -> list[str]:
        return ["left"] + super().run()


class Right(Root):
    def run(self) -> list[str]:
        return ["right"] + super().run()


class Both(Left, Right):
    pass


class Reversed(Right, Left):
    pass


for cls in (Both, Reversed, Left):
    print([c.__name__ for c in cls.__mro__], cls().run())
```

Expected output:

```text
['Both', 'Left', 'Right', 'Root', 'object'] ['left', 'right', 'root']
['Reversed', 'Right', 'Left', 'Root', 'object'] ['right', 'left', 'root']
['Left', 'Root', 'object'] ['left', 'root']
```

The same code in `Left.run` can reach Right when the receiver is Both, or Root when the receiver is Left. In a Reversed instance, it runs after Right. The return values assemble in the displayed order; the list expressions allocate and copy lists on return. Do not generalize this example's tiny lists into an efficient arbitrary-length pipeline.

### 2.4 What the MRO does not guarantee

An MRO contains each participating class once, not each method call once. A method can call `super()` zero times, once, twice or conditionally. A class can have no implementation for the requested name and be skipped. A method may raise, deliberately terminate, explicitly call a base, or recursively invoke itself. A well-formed MRO is necessary for ordinary cooperative lookup, but a valid behavioral chain requires a separate contract.

## 3. C3 linearization: calculate before executing

### 3.1 The rule

For a class `C(B1, ..., Bk)`, let `L(C)` mean its linearization. The default algorithm is described by:

```
L(object) = [object]
L(C) = [C] + merge(L(B1), ..., L(Bk), [B1, ..., Bk])
```

Here `+` concatenates lists, and merge is not sorting by names or simply flattening a graph. For an ordinary class written without an explicit base, treat `object` as its base. To merge:

1. Remove empty lists. The first element of a nonempty list is its head; all later elements form its tail.
2. Inspect heads from left to right. Select the first head that does not appear in the tail of *any* remaining list (including its own).
3. Append that candidate to the result and remove it from every list whose head is that candidate.
4. Repeat. If lists remain but no head is eligible, the constraints are inconsistent. Class creation fails.

Why test tails? If a class appears in a tail, something ahead of it must still precede it. Choosing it now would violate a previously established order. The direct-base list encodes the class's local precedence; the ancestor lists encode already established orders. C3 yields one deterministic order for ordinary legal hierarchies, preserves inherited ordering and avoids duplicate ancestors. It is not an arbitrary topological sort; the left-to-right candidate selection matters.

### 3.2 Calculate the diamond by hand

Use `O` for `object` in the table. The ancestor linearizations are `L(Root)=[Root,O]`, `L(Left)=[Left,Root,O]`, `L(Right)=[Right,Root,O]`. Begin the output with Both.

| Step | Remaining nonempty lists | Decision | Result so far |
|---|---|---|---|
| 1 | `[Left,Root,O]`, `[Right,Root,O]`, `[Left,Right]` | Left appears in no tail. | Both, Left |
| 2 | `[Root,O]`, `[Right,Root,O]`, `[Right]` | Root blocked by Right's tail; choose Right. | Both, Left, Right |
| 3 | `[Root,O]`, `[Root,O]` | Root eligible. | Both, Left, Right, Root |
| 4 | `[O]`, `[O]` | O eligible; no lists remain. | Both, Left, Right, Root, O |

Observe why Root could not be selected immediately after Left. Doing that would contradict the Right-before-Root ordering that Right already established. Reverse the direct bases and recalculate; compare against Block 2. A shared ancestor belongs after both specialized branches in this example.

### 3.3 A less symmetric calculation

Consider three independent bases X, Y, Z, each deriving from object. A inherits `(X,Y)`; B inherits `(Y,Z)`; C inherits `(A,B)`.

```
C -> A -> X -> object
|    |          ^
|    +--> Y ----+
+--> B -> Y
     +--> Z -> object
```

Edges indicate direct bases; the repeated Y label represents the same class. We have `L(A)=[A,X,Y,O]` and `L(B)=[B,Y,Z,O]`.

| Step | Lists before selection | Selected; reason |
|---|---|---|
| 1 | `[A,X,Y,O]`, `[B,Y,Z,O]`, `[A,B]` | A; no blocking tail |
| 2 | `[X,Y,O]`, `[B,Y,Z,O]`, `[B]` | X; no blocking tail |
| 3 | `[Y,O]`, `[B,Y,Z,O]`, `[B]` | B; Y is blocked by B's list |
| 4 | `[Y,O]`, `[Y,Z,O]` | Y; eligible |
| 5 | `[O]`, `[Z,O]` | Z; O is blocked |
| 6 | `[O]`, `[O]` | O; eligible |

Result: `C,A,X,B,Y,Z,O`. This also illustrates that the first direct base's ancestors need not all appear after the second direct base; only the relevant ordering constraints are preserved.

**Block 3 — verify both APIs and the calculation.**

```python
class X: pass
class Y: pass
class Z: pass
class A(X, Y): pass
class B(Y, Z): pass
class C(A, B): pass

expected = (C, A, X, B, Y, Z, object)
assert C.__mro__ == expected
assert C.mro() == list(expected)
print([cls.__name__ for cls in C.__mro__])
print([cls.__name__ for cls in C.__bases__])
copy_of_order = C.mro()
copy_of_order.reverse()
assert C.__mro__ == expected
```

Expected output:

```text
['C', 'A', 'X', 'B', 'Y', 'Z', 'object']
['A', 'B']
```

`__bases__` describes direct bases as a tuple. `__mro__` is the stored search order as a tuple, whereas ordinary `mro()` returns a list computed by the metaclass's method. Editing that returned list does not edit the hierarchy. This discussion assumes ordinary classes with default `type`; metaclasses can customize MRO calculation and dynamic hierarchy edits have additional restrictions. Do not write a custom metaclass here. The stored MRO, not a hand-written traversal of `__bases__`, is the relevant diagnostic.

### 3.4 Inconsistent hierarchies and errors

`P(X,Y)` demands X before Y; `Q(Y,X)` demands Y before X. A class inheriting P and Q cannot preserve both. With the merge initialized from `[P,X,Y,O]`, `[Q,Y,X,O]`, `[P,Q]`, P is selected, X is blocked, Q is selected, and the remaining heads X and Y are both blocked. No eligible head exists. Also, `class Bad(X, ChildOfX)` requires X before ChildOfX while the child's MRO requires the reverse.

**Block 4 — controlled invalid class definitions.**

```python
class X: pass
class Y: pass
class P(X, Y): pass
class Q(Y, X): pass

try:
    class Impossible(P, Q):
        pass
except TypeError:
    print("conflicting order rejected")

try:
    class Wrong(X, P):
        pass
except TypeError:
    print("ancestor-before-descendant rejected")

try:
    class Duplicate(X, X):
        pass
except TypeError:
    print("duplicate direct base rejected")
```

Expected output:

```text
conflicting order rejected
ancestor-before-descendant rejected
duplicate direct base rejected
```

The error occurs when the class is created, not when its first instance is constructed. Duplicate bases are a separate invalid declaration. Layout incompatibilities and metaclass conflicts can also prevent class creation for reasons other than C3 ordering. Those belong to the later slots and runtime lessons. Do not catch such errors in production to silently discard a base. Resolve the conflicting design; changing order arbitrarily can alter behavior and must be tested.

### 3.5 Implement an educational C3 merge

The following is a bounded pure-Python model for ordinary default-metaclass class hierarchies. It uses symbolic class objects and independently derives the order from direct bases rather than asking `__mro__` for the answer. It does not implement class creation, layout validation or custom metaclass behavior. Inputs are small trusted classes; no dynamic hierarchy edits occur. In production, inspect the actual MRO instead of recalculating it.

**Block 5 — algorithm and independent oracle.**

```python
from functools import cache


def merge(*orders: list[type]) -> list[type]:
    pending = [list(order) for order in orders if order]
    result: list[type] = []
    while pending:
        for order in pending:
            candidate = order[0]
            if all(not any(c is candidate for c in other[1:])
                   for other in pending):
                break
        else:
            raise ValueError("inconsistent precedence")
        result.append(candidate)
        pending = [order[1:] if order[0] is candidate else order
                   for order in pending]
        pending = [order for order in pending if order]
    return result


@cache
def linearize(cls: type) -> tuple[type, ...]:
    if cls is object:
        return (object,)
    bases = cls.__bases__
    orders = [list(linearize(base)) for base in bases]
    return (cls, *merge(*orders, list(bases)))


class Root: pass
class L(Root): pass
class R(Root): pass
class Both(L, R): pass
class Reverse(R, L): pass

for cls in (object, Root, L, R, Both, Reverse):
    assert linearize(cls) == cls.__mro__
try:
    merge([L, R], [R, L])
except ValueError:
    print("merge conflict detected")
print([cls.__name__ for cls in linearize(Both)])
linearize.cache_clear()
```

Expected output:

```text
merge conflict detected
['Both', 'L', 'R', 'Root', 'object']
```

Trace the successful iterations on paper. `pending` owns copies of the input lists, so the algorithm does not mutate the input. The `for ... else` runs its else clause only if no candidate breaks the loop. The cache avoids recomputing a common ancestor's result during this one exercise; clear it after use so it does not retain class references indefinitely. The algorithm deliberately raises ValueError on a merge conflict, whereas Python class creation raises TypeError. It is a teaching model, not a replacement implementation.

For the simple merge above let h be the number of distinct classes in its output, k the number of input lists, and s the total length of the lists. At most h successful selections are made; each selection can inspect up to k heads, each checking tails totaling at most s entries. A conservative bound is O(hks) time for one merge, including list slicing under these assumptions, and O(s+h+k) temporary references plus output. The recursive cached linearizer has additional costs across ancestors and recursion depth; do not describe this bound as the cost of Python's internal C3 implementation or every attribute read.

## 4. `super()` — the search anchor and receiver

### 4.1 Meaning and syntax

`super` is a built-in type that constructs a proxy for delegated attribute access. For ordinary instance access `super(Anchor, receiver).method`, lookup starts *after* Anchor in the MRO of the receiver's actual class. It searches for the next matching class entry and binds the method to the same receiver. Anchor must be compatible with the receiver. For a class receiver, the class must derive from the anchor (or be the anchor itself); the proxy searches the class's MRO and class methods bind to that class. The common forms are:

| Form | Appropriate use |
|---|---|
| `super().run()` | Normal instance method or class method defined lexically in a class. Preferred idiom. |
| `super(Left, self).run()` | Explicit anchor and instance; useful for tracing and rare deliberate delegation. |
| `super(Left, cls).make()` | Explicit anchor and compatible class receiver. |
| `super(Left)` | Unbound proxy; not the usual method-delegation form. |
| `Root.run(self)` | Explicitly selects Root's implementation, bypassing normal next-in-MRO selection. Not equivalent to `super()`. |

Zero-argument super uses the defining class and the first argument of the immediately enclosing function. It does not mean `super(type(self), self)`; the latter can restart lookup after the wrong class, leading to recursion. Renaming `self` does not change this semantic rule. Avoid zero-argument super in nested functions, generator expressions or ordinary static methods without a suitable first argument. Use a normal method or carefully pass explicit arguments.

**Block 6 — inspect the proxy and explicit form.**

```python
class Root:
    def mark(self) -> str:
        return "root"


class Left(Root):
    def mark(self) -> str:
        return "left>" + super().mark()


class Right(Root):
    def mark(self) -> str:
        return "right>" + super().mark()


class Both(Left, Right): pass

b = Both()
p = super(Left, b)
print(b.mark(), p.mark(), Root.mark(b))
print(p.__thisclass__ is Left, p.__self__ is b)
print(p.mark.__self__ is b)
try:
    super(Right, Left())
except TypeError:
    print("incompatible receiver")
```

Expected output:

```text
left>right>root right>root root
True True
True
incompatible receiver
```

The proxy stores an anchor and receiver; it is not another Root or Right object. The explicit anchor deliberately skips Left, so the proxy finds Right. A direct Root call skips both branch methods. No instance-field lookup is performed as though the proxy were `b` itself; super has specialized attribute lookup. Use the previous descriptor lesson to understand binding after a class entry is located.

### 4.2 Class methods and receiver-specific construction

**Block 7 — class receiver.**

```python
class Root:
    @classmethod
    def lineage(cls) -> str:
        return cls.__name__


class Left(Root):
    @classmethod
    def lineage(cls) -> str:
        return "L:" + super().lineage()


class Right(Root):
    @classmethod
    def lineage(cls) -> str:
        return "R:" + super().lineage()


class Both(Left, Right): pass

print(Both.lineage())
print(super(Left, Both).lineage())
print(Left.lineage())
```

Expected output:

```text
L:R:Both
R:Both
L:Left
```

Both remains the `cls` receiver through the chain. The same principle makes alternative constructors returning `cls(...)` useful (M10.04); hard-coding Root can return the wrong type. The method signatures and construction invariants of all participating subclasses still matter.

### 4.3 Missing methods, shadowing and lookup pitfalls

If a class in the search path lacks a name, lookup proceeds to the next class. If there is no matching attribute, accessing it through super raises `AttributeError`. If a matching attribute is noncallable, attempting to call the result generally fails with `TypeError`; super does not search for another implementation just because the first one is unusable. In ordinary instance lookup, a same-named instance entry can shadow a non-data descriptor, but super searches the class hierarchy after its anchor.

**Block 8 — first matching entry and instance shadowing.**

```python
class Root:
    def action(self) -> str:
        return "root"


class Middle(Root): pass
class Leaf(Middle): pass

x = Leaf()
x.__dict__["action"] = "instance shadow"
print(x.action)
print(super(Leaf, x).action())
try:
    super(Leaf, x).missing
except AttributeError:
    print("missing")
```

Expected output:

```text
instance shadow
root
missing
```

This deliberately inserts a decoy into the dictionary; do not use that technique to bypass a public contract in application code. Middle lacks action; Root supplies it. The data-descriptor versus non-data-descriptor precedence and custom `__getattribute__` behavior are treated fully in 13.11. Also do not assume implicit operator syntax (e.g. `super()[key]`) is a general substitute for explicit special-method access (`super().__getitem__(key)`); special-method dispatch differs from ordinary explicit attribute lookup.

## 5. Cooperative inheritance and construction contracts

### 5.1 Why compatible methods are essential

A cooperative method chain requires agreement across all participants, not simply a correct MRO. For one operation, define the common signature, accepted arguments, result, effects, exception policy and terminal owner. Participants delegate once on the successful path unless the contract explicitly specifies otherwise. They must not assume a particular concrete next implementation. A method that intentionally short-circuits can be valid only if every consumer understands what is skipped.

For ordinary operations with the same required parameters, keep a consistent signature and forward them unchanged unless transforming them is part of the contract. For initialization, participants may need distinct configuration fields. A common pattern is keyword-only named parameters plus a remainder dictionary (`**kwargs`). Each participant consumes only its owned fields, forwards the remainder, and calls its successor exactly once. A shared terminal base checks that nothing remains before calling `object.__init__()` without arguments. This pattern is appropriate for a small closed family that you control, not a license to accept arbitrary parameters in public APIs.

### 5.2 Trace keyword consumption

```
Eval(name='A', batch_size=4)
  -> Named.__init__(name='A', batch_size=4)
     consumes name; forwards batch_size=4
  -> Batched.__init__(batch_size=4)
     consumes batch_size; forwards no remaining keywords
  -> InitRoot.__init__()
     verifies empty remainder -> object.__init__()
  <- Batched assigns owned field
  <- Named assigns owned field
```

All operations use the same newly created instance. Validation can happen before delegation, assignments on successful return. Required attributes may not yet exist during a downstream initializer. Do not call overridable methods from a partly initialized object unless their initialization contract explicitly permits it. Do not publish `self` in a global registry, start threads, open external resources or perform network operations in these teaching constructors. An exception prevents normal construction from returning, but it does not undo arbitrary side effects performed before the exception; neither `super()` nor C3 is a transaction manager.

### 5.3 Common mistakes and failure modes

**Block 9 — direct base calls duplicate the shared initializer.**

```python
class Root:
    def __init__(self, trace: list[str]) -> None:
        trace.append("root")


class Left(Root):
    def __init__(self, trace: list[str]) -> None:
        trace.append("left")
        Root.__init__(self, trace)


class Right(Root):
    def __init__(self, trace: list[str]) -> None:
        trace.append("right")
        Root.__init__(self, trace)


class Both(Left, Right):
    def __init__(self, trace: list[str]) -> None:
        Left.__init__(self, trace)
        Right.__init__(self, trace)


trace: list[str] = []
Both(trace)
print(trace)
```

Expected output:

```text
['left', 'root', 'right', 'root']
```

The MRO itself still contains Root exactly once. Calling each branch explicitly bypasses cooperative search and runs Root twice. If Root allocates a resource, duplicates registration or resets state, this is dangerous. Fix the design rather than suppressing the duplicate with an incidental Boolean flag.

**Block 10 — an incompatible participant and a missing forwarding step.**

```python
class End:
    def __init__(self) -> None:
        self.ready = True


class Bad(End):
    def __init__(self, **kwargs: object) -> None:
        super().__init__(**kwargs)


class Silent(End):
    def __init__(self) -> None:
        self.local = True


try:
    Bad(extra=1)
except TypeError:
    print("unconsumed argument rejected")
print(hasattr(Silent(), "ready"))
```

Expected output:

```text
unconsumed argument rejected
False
```

The extra key reaches End, whose signature cannot bind it. Silent never delegates and therefore never initializes the required base field. For an intentional terminal method, not calling super is correct; for a participant expected to continue, it is a contract violation. Static checkers may also reject some deliberately invalid examples. Treat Blocks 8–10 as runtime diagnostic exercises, not a passing strict-checker suite.

## 6. Guided lab A — cooperative evaluation configuration

**Difficulty:** intermediate. **Prerequisites:** §§2–5, explicit exceptions, `unittest`. **Tools:** Python 3.13 standard library. **Objective:** implement a closed, local diamond with distinct initializer-owned settings, a shared terminal owner and one stable public signature. This is not a model inference SDK.

### 6.1 Requirements and state model

`EvalConfig(*, name: str, batch_size: int)` constructs a Named/Batched configuration. Name must be an exact built-in string, raw length at most 64, stripped length 1–32. Batch size must be an exact built-in integer from 1 through 256 (not bool). The public API is keyword-only. Named and Batched are internal extension classes; each consumes its own key. Root rejects unexpected remaining keys. Each validated field is assigned after delegation; an immutable tuple records successful initialization order. The order is defined on unwind, so the root event is first. `ReverseConfig` is a lab-only variant with reversed bases and the same public arguments. No external effects. A property provides observation of the trace, not a security barrier; the example is not an immutable configuration or a thread-safe service. Direct mutation of internal fields is outside the contract; broader persistent invariants require the property/descriptor patterns of 13.06/11.

| Input | Expected result |
|---|---|
| name=' run ', batch_size=4 | name='run', batch_size=4, trace=('root','batch','name') |
| reversed bases, same input | same fields, trace=('root','name','batch') |
| empty/oversized name | ValueError |
| batch_size=0 or 257 | ValueError |
| batch_size=True or '4' | TypeError |
| missing or unexpected public argument | TypeError |

### 6.2 Build and execute

First write the root and confirm its empty argument contract. Add each branch separately, then the two concrete leaves. Predict the MRO and trace. The tuple concatenations copy a small bounded trace, a deliberate readability choice; for a large chain consider a per-instance list with an immutable snapshot at the public boundary. Each branch accepts `**kwargs: object` for internal forwarding, so annotations alone cannot guarantee that all names are consumed. Public concrete signatures expose required parameters. A static checker exercise later tests this distinction.

**Block 11 — implementation and guided tests.** Save as `lab_config.py` outside the curriculum tree and execute normally.

```python
import unittest


class InitRoot:
    def __init__(self, **kwargs: object) -> None:
        if kwargs:
            raise TypeError("unexpected initialization arguments")
        super().__init__()
        self._trace: tuple[str, ...] = ("root",)

    @property
    def trace(self) -> tuple[str, ...]:
        return self._trace


class Named(InitRoot):
    def __init__(self, *, name: str, **kwargs: object) -> None:
        if type(name) is not str:
            raise TypeError("name must be a string")
        if len(name) > 64:
            raise ValueError("name too long")
        cleaned = name.strip()
        if not 1 <= len(cleaned) <= 32:
            raise ValueError("invalid name length")
        super().__init__(**kwargs)
        self.name = cleaned
        self._trace += ("name",)


class Batched(InitRoot):
    def __init__(self, *, batch_size: int, **kwargs: object) -> None:
        if type(batch_size) is not int:
            raise TypeError("batch size must be an integer")
        if not 1 <= batch_size <= 256:
            raise ValueError("batch size out of range")
        super().__init__(**kwargs)
        self.batch_size = batch_size
        self._trace += ("batch",)


class EvalConfig(Named, Batched):
    def __init__(self, *, name: str, batch_size: int) -> None:
        super().__init__(name=name, batch_size=batch_size)


class ReverseConfig(Batched, Named):
    def __init__(self, *, name: str, batch_size: int) -> None:
        super().__init__(name=name, batch_size=batch_size)


class ConfigTests(unittest.TestCase):
    def test_fields(self) -> None:
        c = EvalConfig(name=" run ", batch_size=4)
        self.assertEqual((c.name, c.batch_size), ("run", 4))

    def test_trace(self) -> None:
        self.assertEqual(EvalConfig(name="A", batch_size=1).trace,
                         ("root", "batch", "name"))

    def test_reverse(self) -> None:
        c = ReverseConfig(name="A", batch_size=256)
        self.assertEqual((c.name, c.batch_size, c.trace),
                         ("A", 256, ("root", "name", "batch")))

    def test_terminal_visit_count(self) -> None:
        class Probe(InitRoot):
            def __init__(self, **kwargs: object) -> None:
                self.visits = getattr(self, "visits", 0) + 1
                super().__init__(**kwargs)

        class Probed(EvalConfig, Probe): pass

        c = Probed(name="A", batch_size=1)
        self.assertEqual(c.visits, 1)
        self.assertEqual(c.trace, ("root", "batch", "name"))

    def test_mro(self) -> None:
        self.assertEqual(EvalConfig.__mro__,
                         (EvalConfig, Named, Batched, InitRoot, object))

    def test_boundaries(self) -> None:
        for n in (1, 256):
            c = EvalConfig(name="x" * 32, batch_size=n)
            self.assertEqual(c.batch_size, n)

    def test_bad_batch_type(self) -> None:
        for n in (True, 1.0, "1", None):
            with self.subTest(n=n), self.assertRaises(TypeError):
                EvalConfig(name="A", batch_size=n)

    def test_bad_batch_value(self) -> None:
        for n in (0, -1, 257):
            with self.subTest(n=n), self.assertRaises(ValueError):
                EvalConfig(name="A", batch_size=n)

    def test_bad_name(self) -> None:
        for name in ("", "   ", "x" * 33, " " * 64 + "x"):
            with self.subTest(name=name), self.assertRaises(ValueError):
                EvalConfig(name=name, batch_size=1)
        with self.assertRaises(TypeError):
            EvalConfig(name=1, batch_size=1)

    def test_unconsumed_keyword(self) -> None:
        with self.assertRaises(TypeError):
            Named(name="A", unexpected=1)
        with self.assertRaises(TypeError):
            EvalConfig(name="A", batch_size=1, unexpected=1)

    def test_missing_and_positional(self) -> None:
        with self.assertRaises(TypeError):
            EvalConfig(name="A")
        with self.assertRaises(TypeError):
            EvalConfig("A", 1)

    def test_independence(self) -> None:
        a = EvalConfig(name="A", batch_size=1)
        b = EvalConfig(name="B", batch_size=2)
        a.name = "changed"
        self.assertEqual((b.name, b.batch_size, b.trace),
                         ("B", 2, ("root", "batch", "name")))


if __name__ == "__main__":
    unittest.main()
```

Expected: 12 tests pass. The Probe test places a counting participant just before InitRoot; unlike the final trace alone, its count detects repeated delegation even if InitRoot resets the trace. It verifies the extended hierarchy, not all possible direct calls to InitRoot. `unittest` writes its report to stderr by default; elapsed time and progress formatting may vary. The invalid-input tests intentionally call typed functions with wrong types or shapes. Keep these runtime-negative cases separate from a strict static fixture if using a checker.

### 6.3 Trace the successful path

| Frame | Entry action | Forwarded arguments | On normal return |
|---|---|---|---|
| EvalConfig | Binds public arguments | name, batch_size | returns None |
| Named | Validates name | batch_size | assigns name, adds name event |
| Batched | Validates batch size | empty | assigns batch_size, adds batch event |
| InitRoot | Rejects nonempty remainder | no arguments to object | starts trace with root |

Notice that the trace records assignments on unwind, not entry order. It shows root, batch, name. A different observable event may have a different order. Passing an extra key through an internal constructor triggers the terminal's rejection, instead of silently dropping configuration. The root is not reached for an invalid field rejected earlier. There is no resource cleanup beyond normal process termination because construction owns only in-memory values. If a validation failure occurs, it returns no usable configuration and creates no externally visible state.

### 6.4 Learner modifications and acceptance

Make one local copy of the lab. Remove forwarding in Named; predict missing fields and failed tests, then run and restore. Next insert a second Named delegation, or temporarily replace the root's keyword rejection with a silent pass; explain why the trace or invalid-argument test matters. Do not attempt unbounded recursion. Add your own test for exact-type rejection of a str subclass and a boundary raw length of 64. Independently design a third owned keyword `retries` with range 0–5; ensure a public signature names it and the terminal receives no unclaimed key. Do not copy a generated implementation. Hint 1: derive its base from the common terminal. Hint 2: consume exactly one name and forward the remainder. Hint 3: calculate the new MRO and the unwind trace before writing assertions.

| Acceptance ID | Required evidence |
|---|---|
| CFG-01 | Both base orders have predicted MRO, public fields and exactly one root event. |
| CFG-02 | Every invalid value/type and unknown/missing key is rejected by the declared contract. |
| CFG-03 | Two objects remain independent; no global registry or shared mutable defaults. |
| CFG-04 | Unchanged guided tests detect a deliberate defect and pass after restoration. |
| CFG-05 | Your new participant and independent tests work; explain ownership, entry and unwind. |

Deliver the script, actual test output, your paper MRO and a short rationale for keyword consumption versus explicit composition. Estimate validation cost: name processing is O(n) with n bounded by 64, scalar validation O(1) under bounded inputs; forwarding and tuple concatenation have overhead proportional to the remaining arguments and trace size. Do not claim general O(1) construction for arbitrary-sized hierarchies.

## 7. Guided lab B — a cooperative transformation chain

**Difficulty:** intermediate to advanced. **Prerequisites:** lab A, M04 functions and M06 errors. **Tools:** Python 3.13 standard library. **Goal:** demonstrate identical ordinary-method signatures, explicit terminal implementation, order-sensitive results and predictable unwinding. An offline toy score transform adds 3 then clamps to a maximum of 10, or clamps then adds 3. These are synthetic integers, not calibrated probabilities or production scoring rules.

### 7.1 Contract and implementation plan

`evaluate(value)` accepts exact integers in [0, 20] and returns a transformed integer plus an immutable execution trace. Each request owns a fresh trace list. The internal `_apply(value, trace)` method receives an already validated input or an intermediate result, forwards once, and records exit in `finally`. Terminal returns its input. Each branch has the same method signature; preprocessing order is the MRO order. Reversing branches deliberately changes the policy; the public method does not claim that all results are at most 10. Both families share the weaker output range [0, 13]. The trace is returned only on success; an exception propagates rather than reporting a partial result. This local teaching API does not implement actual resource cleanup or retry.

| Chain | Input 9 | Input 0 | Input 20 |
|---|---:|---:|---:|
| Shift then clamp | 10 | 3 | 10 |
| Clamp then shift | 12 | 3 | 13 |

**Block 12 — implementation and tests.** Save as `lab_chain.py` and execute.

```python
import unittest


class Terminal:
    def evaluate(self, value: int) -> tuple[int, tuple[str, ...]]:
        if type(value) is not int:
            raise TypeError("score must be an integer")
        if not 0 <= value <= 20:
            raise ValueError("score out of range")
        trace: list[str] = []
        result = self._apply(value, trace)
        return result, tuple(trace)

    def _apply(self, value: int, trace: list[str]) -> int:
        trace.append("terminal")
        return value


class Shift(Terminal):
    def _apply(self, value: int, trace: list[str]) -> int:
        trace.append("enter shift")
        try:
            return super()._apply(value + 3, trace)
        finally:
            trace.append("exit shift")


class Clamp(Terminal):
    def _apply(self, value: int, trace: list[str]) -> int:
        trace.append("enter clamp")
        try:
            return super()._apply(min(value, 10), trace)
        finally:
            trace.append("exit clamp")


class ShiftThenClamp(Shift, Clamp): pass
class ClampThenShift(Clamp, Shift): pass


class FailingTerminal(Terminal):
    def _apply(self, value: int, trace: list[str]) -> int:
        trace.append("fail")
        raise RuntimeError("simulated local failure")


class FailingChain(Shift, Clamp, FailingTerminal): pass


class ChainTests(unittest.TestCase):
    def test_order_sensitive(self) -> None:
        self.assertEqual(ShiftThenClamp().evaluate(9)[0], 10)
        self.assertEqual(ClampThenShift().evaluate(9)[0], 12)

    def test_trace(self) -> None:
        self.assertEqual(ShiftThenClamp().evaluate(9)[1], (
            "enter shift", "enter clamp", "terminal", "exit clamp", "exit shift"))

    def test_reverse_trace(self) -> None:
        self.assertEqual(ClampThenShift().evaluate(9)[1], (
            "enter clamp", "enter shift", "terminal", "exit shift", "exit clamp"))

    def test_range(self) -> None:
        for v in range(21):
            with self.subTest(v=v):
                self.assertEqual(ShiftThenClamp().evaluate(v)[0], min(v + 3, 10))
                self.assertEqual(ClampThenShift().evaluate(v)[0], min(v, 10) + 3)

    def test_type(self) -> None:
        for v in (True, 0.5, "1", None):
            with self.subTest(v=v), self.assertRaises(TypeError):
                ShiftThenClamp().evaluate(v)

    def test_value(self) -> None:
        for v in (-1, 21):
            with self.subTest(v=v), self.assertRaises(ValueError):
                ClampThenShift().evaluate(v)

    def test_repeated_calls(self) -> None:
        c = ShiftThenClamp()
        first = c.evaluate(0)
        self.assertEqual(c.evaluate(0), first)
        self.assertEqual(c.evaluate(20)[0], 10)
        self.assertEqual(first[1].count("terminal"), 1)

    def test_failure_unwind(self) -> None:
        trace: list[str] = []
        with self.assertRaises(RuntimeError):
            FailingChain()._apply(9, trace)
        self.assertEqual(trace, ["enter shift", "enter clamp", "fail",
                                 "exit clamp", "exit shift"])
        with self.assertRaises(RuntimeError):
            FailingChain().evaluate(9)


if __name__ == "__main__":
    unittest.main()
```

Expected: 8 tests pass. The failure test calls the internal method with a controlled valid value to inspect unwinding; that is intentional white-box evidence for a specified internal chain contract. `FailingTerminal` deliberately terminates by raising. Its position after Shift and Clamp follows C3, not a hard-coded base selection.

### 7.2 Execution trace and design questions

| Step | ShiftThenClamp, input 9 | Value |
|---|---|---:|
| enter Shift | append event; add 3 | 12 |
| enter Clamp | append event; clamp | 10 |
| Terminal | append terminal, return | 10 |
| exit Clamp | finally event; original return preserved | 10 |
| exit Shift | finally event | 10 |

If the terminal raises, both finally clauses run as the exception unwinds. A finally clause that raises could replace the original exception; this example only appends small strings. For real cleanup use the resource contracts and context managers of M12. An error does not automatically undo previous external operations. Never add an unconditional `return` to finally that would suppress an exception.

### 7.3 Modify, test and defend

In a copy, omit Shift's delegation and return the shifted value; identify which tests fail and why. Restore. Change the clamp bound, run the original tests, restore. Add a neutral participant that records entry/exit without changing the value; calculate placement and verify it runs exactly once. Try an independent composition implementation with explicitly ordered functions (see §9), without altering the provided oracle. Hint: pass the intermediate value through functions in a loop. Test all 21 valid inputs under both policies, errors and repeatability. Keep traces local and the input domain bounded.

| Acceptance ID | Evidence |
|---|---|
| CH-01 | Correct results for both policy orders across all 21 inputs. |
| CH-02 | Exact entry/exit trace with terminal once; no shared state between requests. |
| CH-03 | Invalid type/value rejected at public boundary, failure propagates and exit order is preserved. |
| CH-04 | Unchanged tests detect missing forwarding or wrong clamp. |
| CH-05 | Independent extension or composition version with tests and a reasoned choice. |

Deliver an executed script, predicted MRO, failure evidence and design comparison. Complexity for p cooperative participants each doing bounded work is O(p) work, O(p) stack frames and trace entries, excluding interpreter lookup overhead. This is a model of calls, not a guarantee of interpreter execution time. A long chain may exceed recursion depth; for arbitrary-length transformations prefer an iterative pipeline with an explicit stage limit.

## 8. Engineering correctness, complexity and resource considerations

### 8.1 Separate lookup, call counts and work

Class creation computes the MRO for ordinary classes; it is not recomputed from scratch on every method invocation. The language does not promise a specific cache strategy or asymptotic latency for real attribute lookup. For reasoning, an uncached class search over h namespaces can examine up to h entries under constant-time dictionary lookup assumptions, ignoring descriptor work. A sequence of p delegations is not automatically p constant-time operations: each may perform search and arbitrary application work. CPython may optimize lookup; exact mechanisms, cache invalidation and bytecode belong to later runtime study.

For Block 2, each branch constructs a list with its label and concatenates the suffix; generalized to p stages that can copy Θ(p²) elements in total. Lab B instead appends events to one shared-per-call list with amortized constant work per append in the ordinary list model, then builds one tuple snapshot. It still uses O(p) nested frames and memory. This is not a wall-clock benchmark.

**Block 13 — verify call counts rather than timing.** A four-class diamond increments counters in an explicitly owned per-call list. Predict one event per implementation, then compare with the direct-base-call result in Block 9.

```python
class Root:
    def visit(self, log: list[str]) -> None:
        log.append("root")


class A(Root):
    def visit(self, log: list[str]) -> None:
        log.append("A")
        super().visit(log)


class B(Root):
    def visit(self, log: list[str]) -> None:
        log.append("B")
        super().visit(log)


class C(A, B):
    def visit(self, log: list[str]) -> None:
        log.append("C")
        super().visit(log)


log: list[str] = []
C().visit(log)
print(len(log), log)
assert log == ["C", "A", "B", "root"]
```

Expected output:

```text
4 ['C', 'A', 'B', 'root']
```

An execution count proves the observed path for that input and class, not universal coverage. Add tests for the reverse order, errors, intentionally missing implementations and unexpected duplicate calls. Count meaningful actions, not just how many classes appear in a tuple.

### 8.2 Design invariant checklist

For every cooperative constructor or method specify:

- Preconditions: accepted argument names, types, value ranges and required state.
- Ownership: which participant initializes or modifies which fields; when fields become available; no duplicate writes unless intentionally shared.
- Delegation: whether forwarding is mandatory, argument transformation and return-value rules, terminal owner and order.
- Postconditions: required fields exist on successful initialization, agreed result and observable effects, and specified failure semantics.
- Boundaries: reject unknown external inputs explicitly, do not rely on assertions or type hints, and do not leak partially initialized instances.
- Verification: expected sequence, exactly-once call contract for successful paths, exceptional unwinding, state independence and regression tests when adding a participant.

An override that narrows an inherited public argument contract can break substitutability. The internal keyword-consumption family is deliberately closed and has explicit public leaf signatures; it is not a general polymorphic API for arbitrary constructors. Typing `**kwargs: object` does not prove that the next sibling accepts all remaining keys. Make a checker fixture that only calls the two concrete public APIs, plus a separate negative fixture for wrong keys/types. A checker may report incompatibilities in an open constructor chain; redesign or document the actual limitation, rather than adding `Any`, casts or broad ignores merely to get green output. If mypy is already installed in your authorized environment, record its version and use `python -m mypy --strict --python-version 3.13 lab_config_positive.py` after creating a positive fixture and separating deliberate negative calls. Do not run that placeholder filename until you create it. Runtime tests remain mandatory.

## 9. Architecture and industry applications

### 9.1 Choose the simplest suitable mechanism

| Situation | Preferred starting point | Reason / trade-off |
|---|---|---|
| One clear specialization of a stable base | Single inheritance | Predictable contract and minimal search complexity. |
| Independent behavior units with explicit order/configuration | Composition or function pipeline | Visible dependencies, easier isolated tests and runtime configuration; may require more wiring. |
| Small closed cooperative hierarchy required by a framework | Multiple inheritance with documented protocol | Integrates framework extension points; order, signatures and initialization require coordination. |
| Unrelated classes sharing only a behavioral interface | Protocol or ABC as appropriate | Do not force implementation inheritance solely for type compatibility. |
| Arbitrarily long or dynamically assembled stages | Explicit iteration over collaborators | Avoid deep call stacks and hidden MRO dependencies. |

**Block 14 — composition alternative.** This is a separate example, not the solution to the independent project. The order is data rather than a class hierarchy. The callable collaborators have one explicit input/output contract.

```python
from collections.abc import Callable


def shift(value: int) -> int:
    return value + 3


def clamp(value: int) -> int:
    return min(value, 10)


def apply_steps(value: int, steps: tuple[Callable[[int], int], ...]) -> int:
    if type(value) is not int:
        raise TypeError("score must be an integer")
    if not 0 <= value <= 20:
        raise ValueError("score out of range")
    for step in steps:
        value = step(value)
    return value


print(apply_steps(9, (shift, clamp)), apply_steps(9, (clamp, shift)))
```

Expected output:

```text
10 12
```

The steps are trusted internal functions, not untrusted user-provided Python. The function does not validate arbitrary collaborator behavior; a static Callable annotation does not provide runtime conformance. It models only the numeric result, not the entry/exit trace of lab B; it would not be a behavior-preserving replacement if trace is part of the public contract. In a production refactor, preserve or deliberately version that contract and add tests before changing structure.

### 9.2 Where this matters in engineering

- Software/backend engineering: class-based framework extensions can rely on a shared dispatch contract. Read the framework's actual base method and call requirements, rather than assuming all hooks are cooperative.
- Data engineering: parser or transformation policies often vary by pipeline; composition frequently makes schema validation and ordering clearer than inherited behavior.
- DevOps/SRE: instrumentation and audit wrappers need well-defined entry/exit and exception semantics; duplicate calls can duplicate events. The lab uses only in-memory traces, not real operational logging.
- ML/MLOps: configuration and evaluation adapters may inherit framework behavior. Verify initialization of required fields and collaborator ownership, especially when combining extension classes. This lesson does not implement model training or deployment.
- GenAI/agent systems: explicit policy composition makes validation, cost controls and observability order reviewable. Never assume inheritance by itself provides authorization, isolation or safe execution.
- AI infrastructure: repeated initialization of expensive clients could waste resources or leak handles. Prefer explicit lifecycle ownership and deterministic cleanup; no actual clients are created here.

Record an architecture decision: context, options, selected mechanism, rejected alternative, order dependence, test evidence, limitations and conditions for revisiting. Favor clarity over a high count of abstractions.

## 10. Systematic debugging and refactoring

| Symptom | Diagnostic | Correction |
|---|---|---|
| `TypeError` during class definition | Draw bases; compare inherited linearizations and direct-base order. Distinguish layout/metaclass errors. | Remove contradictory inheritance; use composition if roles conflict. |
| Missing initialized attribute | Inspect actual receiver MRO and trace initializer entry/exit. | Restore required cooperative forwarding or explicit terminal ownership. |
| Unexpected sibling call | Locate the defining class and receiver; inspect the MRO suffix. | Align signatures and expectations; don't hard-code the assumed parent. |
| `TypeError` for an unexpected keyword | Trace argument binding at each class and list only safe key names. | Consume owned keywords and reject leftovers; expose a clear public signature. |
| Duplicate effects | Count actions and search direct base calls or repeated super calls. | Delegate once on successful path; centralize effect ownership. |
| RecursionError | Inspect whether `super(type(self), self)` or `self.method()` re-enters the current override. | Use lexical `super()` or a correct explicit anchor. Stop the faulty run. |
| Order-dependent result changes after base reorder | Compare old/new MRO and behavioral fixtures, not just type checks. | Preserve order or version the policy; use explicit pipeline for frequently varying order. |
| AttributeError from a chain | Locate the first matching class entry and inspect binding and terminal method. | Correct missing method or incompatible name; don't blanket catch AttributeError. |

Debug systematically: reproduce with the smallest class hierarchy, write an expected trace independently, inspect `type(obj).__mro__`, `cls.__dict__` and the traceback; use `inspect.getattr_static` when inspecting an unknown getter could execute code. Record a known good behavior test, isolate one change, rerun all tests. Never print entire argument dictionaries containing secrets; log sanitized key names only when needed. Do not execute untrusted classes to discover their MRO.

A refactor from explicit base calls to cooperative delegation is a contract change if duplicate side effects previously occurred. Decide whether duplication was an existing defect; document the intended behavior rather than claiming the change is automatically behavior-preserving. Keep the public method signature, required outputs and exceptions stable when the contract requires them. For resource-bearing classes verify release on partial construction separately with M12 mechanisms. Do not use `__del__` to compensate for broken initialization.

## 11. Independent programming exercises (do not read a solution first)

These tasks require new code and independent test oracles. Do not ask AI for complete implementations before attempting them. Use Python 3.13, standard library only, isolated temporary scripts, synthetic inputs and normal execution mode. No network, external commands, persistent stores or real credentials. Record predicted outputs, actual results, version and test logs. For each task include a diagram, explain the relevant state/ownership, identify normal/boundary/failure cases, and remove temporary artifacts once evidence is saved. The guided labs are references, not submissions.

### Exercise 1 — derive C3 for overlapping branches (foundational/intermediate)

**Objective:** calculate a nontrivial MRO and diagnose incompatible precedence. **Prerequisite:** §3. Define independent classes P,Q,R; define U(P,Q), V(R,Q), W(U,V), and a reverse-order variant of W. Draw the graph and write the merge tables for both variants. Check every selected head against all tails. Add a separate hierarchy where one branch orders P before Q and another orders Q before P; verify the conflict without asserting exact error text. No instances needed. Limit the class graph to 12 definitions. Input is the base declarations; output is the derived sequence of class names or expected TypeError. Hint 1: compute parents first. Hint 2: explicitly include the direct-base list. Hint 3: inspect the blocked tails at the first failed selection. Do not use `mro()` to generate your predicted answer. **Acceptance EX1:** all independently calculated legal orders equal actual `__mro__`; conflict is caught; explain local precedence and monotonicity without running the script. Time cost is hand calculation on a small graph, not a runtime benchmark.

### Exercise 2 — independent cooperative constructor (intermediate)

**Objective:** create an offline job-settings diamond with a terminal initializer and three keyword owners: job identifier (str, trimmed 1–24 characters, raw max 48), worker count (exact int 1–8), and timeout seconds (exact int 1–60). Public constructor keyword-only; no actual work starts. Inputs `job=' demo ', workers=1, timeout=60` must produce normalized fields, root event once and each owner once in a documented order. Reject bool, missing keys, extra keys and values outside ranges. Use separate per-instance trace storage and a terminal rejection rule; no shared mutable state. Draw the object reference and MRO diagrams. Hint 1: establish a common terminal. Hint 2: consume one keyword per participant. Hint 3: validate before forwarding and assign on successful return. **Acceptance EX2:** tests for valid endpoints, at least six invalid inputs, two instances, a reversed base variant, terminal once, and a deliberately missing delegation detected by unchanged tests. Document bounded validation and argument forwarding cost; provide script and test log. Do not implement a thread pool or timer.

### Exercise 3 — controlled failure in a cooperative method (advanced)

**Objective:** implement a local text transformation chain with three participants and a shared terminal; all `_apply(text, trace)` signatures match. Public `transform(text)` accepts exact str of 1–32 ASCII letters/spaces (reject blank-only text), and returns result plus immutable trace. One participant trims, one uppercases, one prefixes `OK:`; choose and document base order so input `' a '` gives `OK:A`. Record entry and exit even if a terminal test double raises a local RuntimeError. No output is returned on failure. Bound intermediate text length to 35 under this design. Hint 1: distinguish pre-delegation transformation from unwind. Hint 2: keep trace in the request rather than a class variable. Hint 3: use `finally` without suppressing errors. **Acceptance EX3:** input validation, correct result and order, exactly-once terminal, two successive calls independent, failure propagates with expected exit trace; one mutation caught. Explain why a noncooperative prefix step can change the output or skip cleanup. Provide test code and a trace table. Runtime cost depends on input length and stages; do not claim constant work for unbounded text.

### Exercise 4 — review and refactor without changing the contract (advanced)

**Objective:** first create a bounded integer policy with two cooperating steps and one shared terminal, different from lab B. Define order-sensitive operations, exact accepted range 0–20, result and trace for every input. Then redesign using explicit composition with a fixed tuple of callable collaborators. Preserve result, trace and exceptions for the public contract, including one simulated failure. Hint 1: freeze expected outcomes in tests before refactoring. Hint 2: use explicit pre/post phases or a carefully designed local context manager if the trace requires nesting. Hint 3: compare both implementations to an independent table, not only to each other. **Acceptance EX4:** all 21 inputs, invalid values/types, repeated calls, failure and trace order verified before and after; small reviewable diff or two standalone versions; written ADR explaining coupling, overhead, extension and why composition may be preferable. No new dependencies. Stop if a faulty recursive version exceeds normal limits; do not increase recursion limits. Deliver both versions and unchanged tests, not a generated answer.

## 12. Integrated mini-application — local evaluation configuration and execution policy

This is an unsolved lesson-level integration exercise, not the separate Module 13 custom collection project. It uses in-memory synthetic data only. Goal: decide whether cooperative inheritance is justified for configuration and compare that with composition for a pipeline.

### Requirements and boundaries

- `RunSettings` accepts keyword-only run ID (trimmed 1–24 ASCII letters/digits/hyphen, raw length <=48), sample limit (exact int 1–16), and threshold (exact int 0–100). Define at least two cooperating initializer owners plus a terminal; one owner may own two related fields. Preserve successful initialization order and field ownership. Do not publish a partially initialized instance.
- `evaluate(settings, scores)` accepts a tuple of 1 through sample_limit exact ints in [0,100]. Validate all scores before evaluation, rejecting unexpected types/length/values. Count scores greater than or equal to threshold, return `(accepted, total)` plus an immutable operation trace of your documented design. No mutation of input, no global counter, no model calls. Use a small explicit composition pipeline or a cooperative behavior chain; justify choice with an ADR.
- An injected trusted test collaborator can raise RuntimeError on a selected synthetic score. Propagate failure; do not return a misleading partial result or mutate input. A local trace may be used for testing; do not log actual sensitive inputs.
- Only standard library; maximum 16 samples and fixed small stage count. No database, network, GPU, files containing personal data or paid services.

```
caller -> RunSettings public constructor
           -> keyword owner(s) -> terminal
       -> evaluate(settings, scores)
           -> validate all -> evaluate policy -> result snapshot
```

**Suggested implementation:** write public contracts and test table first; calculate configuration MRO; implement owners/terminal; implement validation as a separate pure operation; implement the pipeline; add failure testing; review whether a simpler dataclass or composition would suffice for settings. Document that the configuration inheritance is required by this exercise, not a blanket production recommendation.

| Acceptance | Example / oracle |
|---|---|
| INT-01 | run ID='run-1', limit=4, threshold=50, scores=(49,50,100) -> accepted=2, total=3; trace follows documented order. |
| INT-02 | threshold 0 accepts all valid scores; 100 accepts only 100. |
| INT-03 | Reject empty tuple, too many scores, bool, -1, 101, and invalid run configuration; no partial success. |
| INT-04 | Constructor trace shows terminal once on successful path; missing/unexpected keywords rejected. |
| INT-05 | Two settings and repeated evaluations remain independent. |
| INT-06 | Injected failure propagates, no input mutation or misleading result. |
| INT-07 | Independent tests catch one constructor defect and one evaluation defect; restore and pass entire suite. |

Deliver a temporary implementation script and tests, class diagram, expected/actual trace table, ADR, and completion evidence in your practice workspace. No additional curriculum folders. Complexity: validation and evaluation scale linearly in the bounded sample count if each score receives fixed-cost treatment; immutable trace size depends on your event policy. Explain your actual cost model. The project strengthens interface-contract reasoning for the subsequent custom-collection project; that module project has its own acceptance gate.

## 13. Knowledge assessment

Answer without running Python or asking AI first. Then use a small independent experiment to check each prediction. Record errors and remediation; do not count a memorized output as proof of understanding.

1. What does an MRO represent, and what does it not guarantee?
2. Why is a diamond instance not four separately constructed objects?
3. What is the difference between `__bases__`, `__mro__` and `mro()`?
4. Define head, tail and eligible head in C3 merge.
5. Explain why an ancestor may be blocked even when it is the first head inspected.
6. What does local precedence mean?
7. What does monotonicity mean, and why does it matter when subclassing?
8. Derive a diamond's MRO if the branch order is reversed.
9. For A(X,Y), B(Y,Z), C(A,B), why can X precede B while Y cannot?
10. Why do P(X,Y) and Q(Y,X) create a conflict if combined?
11. When is the TypeError for an inconsistent hierarchy raised?
12. Explain the two pieces of information used by zero-argument `super()`.
13. Why is `super(type(self), self)` not an equivalent replacement?
14. In what situation does `super(Left, receiver)` find a sibling rather than a direct base of Left?
15. Which class is bound to `cls` through a cooperative class-method call?
16. Why does a root appearing once in the MRO not prevent duplicate effects?
17. Explain the difference between entry order and unwind order in lab A.
18. Why reject leftover constructor keywords rather than discard them silently?
19. Why is calling an overridable method during partial initialization risky?
20. What happens if a participant has a noncallable matching class attribute?
21. Why might finally execute during failure without rolling back earlier effects?
22. When would explicit composition be preferable to cooperative multiple inheritance?
23. What is the difference between an operation-count test and a wall-clock benchmark?
24. How would you demonstrate that an AI-generated cooperative initializer is correct without trusting its claimed MRO or test output?

Review by explaining each answer in your own words, drawing the relevant class or call diagram, and checking it against a fresh program. If a question concerns a failure, reproduce the smallest safe example and explain the correction. Solutions to independent tasks are deliberately not supplied.

## 14. Mastery verification and completion evidence

A lesson being authored is not evidence that the learner has completed it. These are proposed lesson-level acceptance gates, not a substitute for the module or stage completion gates.

| Gate | Independent evidence required |
|---|---|
| G1 — concepts | Explain all terms and correctly answer the MRO, super, ownership and safety questions; remediate every incorrect core answer. |
| G2 — calculations | Hand-calculate two legal hierarchies including one non-symmetric example, one reversed order and one conflict; verify against actual Python. |
| G3 — construction | Pass lab A and independently implement Exercise 2 with expected trace, validation and isolated state. |
| G4 — behavior | Pass lab B and implement Exercise 3; demonstrate normal and exceptional paths. |
| G5 — design | Complete Exercise 4 and the mini-application; defend inheritance vs composition using contracts and tests. |
| G6 — verification | Original tests detect deliberate implementation defects; restored suites pass, no unexplained skips, weakened assertions, broad ignores or fabricated logs. Run static positive/negative fixtures if an authorized checker is available; document unresolved results. |
| G7 — independent defense | Without AI or the worked code, derive a fresh MRO, explain every own code change, reproduce one failure, repair it, and justify resource and interface assumptions. |

Evidence template for your own practice record: lesson identifier; date; interpreter implementation and exact version; OS and dependency versions (standard library only for core examples); exact commands; source revision or checksum; predicted MRO/outputs; actual stdout/stderr and exit status; tests with expected oracles; deliberate defect and observed failure; restored results; static checker version/configuration and diagnostics or explicit reason not run; design decision; remaining gaps and remediation. Do not include secrets, personal records or full environment dumps.

AI-assisted coding rule: first solve and write expected results independently. If using AI later for review, inspect each diff; verify actual MRO and behavior on your interpreter; reject suggestions that remove tests or broaden input contracts without justification. Keep a holdout test you authored before receiving the suggestion. Re-run unchanged tests against a deliberately incorrect implementation to check detection, then restore. Defend the changes without AI. Do not confuse a plausible explanation with observed execution evidence.

A critical failing test, unexplained ordering error, missing initialization, unsafe external effect, or missing independent evidence blocks learner mastery. Repeat the smallest failed activity, rerun the complete relevant suite, and reassess. If a checker is unavailable, record it as pending rather than claiming a successful check. Do not mark the category complete based on this lesson alone.

## 15. Summary and next lesson

The MRO is an ordered class search path produced by C3 for ordinary default-metaclass classes. C3 respects local base precedence and inherited relative ordering. `super()` delegates after a lexical or explicit anchor in the actual receiver's MRO, not to a fixed parent. A shared ancestor appears once in the MRO, but cooperation, compatible signatures and explicit terminal ownership are needed to ensure once-per-path behavior. Constructor validation and failure handling are separate from method lookup. When order and independent collaborators are the real problem, composition can be simpler.

Revisit `../SC03-Properties-Descriptors-and-Attribute-Lookup/11-descriptors-and-attribute-lookup-order.md` after the inheritance lessons; use MRO to identify the first matching class entry before applying descriptor precedence. The next scheduled lesson is `10-mixins-and-multiple-inheritance-pitfalls.md` in this same subcategory. Complete the applicable mastery evidence before advancing; no automatic learner completion is implied.
