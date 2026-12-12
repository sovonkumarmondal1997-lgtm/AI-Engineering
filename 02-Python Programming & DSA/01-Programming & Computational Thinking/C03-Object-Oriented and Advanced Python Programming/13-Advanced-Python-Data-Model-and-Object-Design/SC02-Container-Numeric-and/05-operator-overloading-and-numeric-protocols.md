# Operator overloading and numeric protocols in Python

**Lesson:** 13.05 · Category position 54/69 · Module position 05/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC02-Container-Numeric-and-Callable-Protocols/`  
**File:** `05-operator-overloading-and-numeric-protocols.md`  
**Baseline:** Python 3.13; standard library only; synchronous, in-memory examples  
**Suggested study time:** 3–5 hours plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

When Python evaluates `2 + 3`, it knows how to add integers. When it evaluates `"a" + "b"`, it concatenates strings. A user-defined class can participate in these same language operations by implementing special methods. This is useful when a type represents a domain value such as a duration, a measured quantity, a vector, or an amount in a specific currency. It is not a reason to turn every method into an operator.

The central engineering question is: **What does this operation mean for this type, and can a caller reliably predict its result, errors, units and mutation behavior?** A mathematically plausible expression can still be invalid for a particular business domain. Adding two token counts is meaningful. Adding a token count to a latency measured in milliseconds is not.

By the end of this lesson, you should be able to:

- Design ordinary named methods before selecting appropriate operator syntax.
- Explain binary, reflected, unary and augmented arithmetic operations and their dispatch.
- Use `NotImplemented` to decline unsupported operand combinations without confusing it with an exception or a result value.
- Reason about subtype priority, noncommutative operations, and same-type dispatch.
- Design immutable value objects and distinguish replacement from mutation and aliasing.
- Explain conversion protocols including `__int__`, `__float__`, `__index__`, and representative rounding hooks.
- Preserve units, invariants, error contracts, equality and hashing when performing arithmetic.
- Select explicit methods instead of surprising or expensive overloads; verify supported operations and deliberate failures independently.

### 1.1 Admission diagnostic

| Check | Owning lesson/module | Evidence before starting |
|---|---|---|
| What are `7 / 2`, `7 // 2`, `-7 // 2`, `-7 % 2`? | M02 numeric types/operators | Explain true division, floor division and remainder. |
| Why can `True` pass `isinstance(True, int)`? | M02 basic types | Explain why a domain may reject bool explicitly. |
| Why is `0.1 + 0.2 == 0.3` false with ordinary floats? | M02 precision and Decimal | Explain representation/rounding rather than assuming decimal exactness. |
| What happens to two names pointing to the same list after append? | M02 references; M10 state | Draw the alias graph. |
| When should a constructor raise TypeError or ValueError? | M06; M10; 13.01 | Implement explicit validation with tests. |
| Does `frozen=True` validate types or freeze nested mutable fields? | M10.09; M11 | Demonstrate the limitations. |
| What is `NotImplemented` in an equality method? | 13.02–03 | Distinguish a declined comparison from `False` and an exception. |
| What is an integer-like index? | 13.04 | Contrast exact integer indexing with truncation. |
| Can you run a local unittest suite and diagnose a failing assertion? | M09 | Write one passing and one deliberately failing test. |

If a diagnostic fails, revisit the owning lesson; do not treat the presence of an earlier file as mastery. This lesson does not teach advanced numerical analysis, matrix algorithms, full numeric abstract base classes, library-wide architecture, concurrency or CPython C-level slot implementation. Those belong to subsequent modules/DSA/math/ML disciplines. The numeric ABCs receive only orientation here; 13.08 owns general ABC mechanisms.

### 1.2 Learning workflow and environment

Predict → hand-write → execute → trace → change a constraint → test → debug → explain without AI. Each numbered Python block is a standalone script. Save it in a user-owned scratch directory outside the curriculum tree; do not create permanent curriculum folders. Check `python --version` and run `python example.py` (or the local equivalent `python3`, `py -3.13`). Use normal mode, not `-O`. Expected outputs are teaching predictions; collect your own observed evidence. Assertions are demonstrations/tests, not external-input validation. No network, GPU, API credentials, external data or third-party packages are needed. Use bounded synthetic data; do not experiment with unbounded exponentiation, huge shifts or massive repeats.

## 2. Numeric objects from first principles

An operand is a value supplied to an operation. A binary operation has two operands, such as `a + b`. A unary operation has one, such as `-a`. Operator overloading is a type's decision to give a language operator an appropriate behavior for instances of that type. It does not create new operator symbols or change Python's precedence or associativity rules.

A protocol is a behavioral agreement: the interpreter and the type agree on which hook implements an operation. A contract goes further: it specifies allowed input combinations, result type, error behavior, resource assumptions and state changes. An invariant is a property the object must maintain under supported operations. A value object represents a value rather than an entity whose identity is its central meaning; two amounts with the same unit and value may be interchangeable even when independently created.

### 2.1 Start from requirements, not syntax

Suppose a small cost-estimation tool stores **signed integer cents in a single fixed currency**. The sign can represent a synthetic credit or debit. We want exact addition and scaling by an integer number of copies. We do not want implicit mixing with dollars, other currencies or floats. This is a small exercise in unit safety, not an accounting engine or currency-conversion system.

**Block 1 — named operation first**

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Cents:
    value: int

    def __post_init__(self):
        if type(self.value) is not int:
            raise TypeError("integer cents required")

    def plus(self, other):
        if type(other) is not Cents:
            raise TypeError("Cents required")
        return Cents(self.value + other.value)

x, y = Cents(2), Cents(3)
print(x.plus(y))
print(x, y)
```

Expected output:

```text
Cents(value=5)
Cents(value=2) Cents(value=3)
```

Walkthrough: construction validates the field; `plus` checks its argument; ordinary integer addition calculates the total; a new value is returned. Neither operand changes. That named method is already a usable API. It is suitable when its semantics need to be particularly explicit. If addition is a frequent, obvious part of the domain, `x + y` can express the same contract more naturally.

### 2.2 Add the protocol only when the domain supports it

**Block 2 — the roadmap's Cents example, expanded**

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Cents:
    value: int

    def __post_init__(self):
        if type(self.value) is not int:
            raise TypeError("integer cents required")

    def __add__(self, other):
        if type(other) is not Cents:
            return NotImplemented
        return Cents(self.value + other.value)

a, b = Cents(2), Cents(3)
print(a + b)
print(a.__add__(3) is NotImplemented)
try:
    a + 3
except TypeError:
    print("unsupported addition")
```

Expected output:

```text
Cents(value=5)
True
unsupported addition
```

`__add__` is the hook for `+`; `self` is the receiving object, and `other` is the second argument. A direct call is useful for inspecting the hook, but it is not generally equivalent to the complete operator expression. A successful hook returns the result. A declined operation returns the sentinel `NotImplemented`; Python can then consider a different implementation. This intentionally small example lacks the bounds and complete contract of the guided lab later.

## 3. Arithmetic special methods and operation selection

Python provides a family of hooks, not a requirement to implement them all. Leave irrelevant arithmetic unsupported. For example, a class representing bytes transferred should not automatically claim to support bitwise XOR or matrix multiplication.

| Expression | Ordinary hook on left | Reflected hook on right | Augmented hook |
|---|---|---|---|
| `a + b` | `__add__` | `__radd__` | `__iadd__` |
| `a - b` | `__sub__` | `__rsub__` | `__isub__` |
| `a * b` | `__mul__` | `__rmul__` | `__imul__` |
| `a @ b` | `__matmul__` | `__rmatmul__` | `__imatmul__` |
| `a / b` | `__truediv__` | `__rtruediv__` | `__itruediv__` |
| `a // b` | `__floordiv__` | `__rfloordiv__` | `__ifloordiv__` |
| `a % b` | `__mod__` | `__rmod__` | `__imod__` |
| `divmod(a, b)` | `__divmod__` | `__rdivmod__` | — |
| `a ** b` | `__pow__` | `__rpow__` | `__ipow__` |
| `a << b`, `a >> b` | `__lshift__`, `__rshift__` | `__rlshift__`, `__rrshift__` | `__ilshift__`, `__irshift__` |
| `a & b`, `a ^ b`, `a \| b` | `__and__`, `__xor__`, `__or__` | `__rand__`, `__rxor__`, `__ror__` | `__iand__`, `__ixor__`, `__ior__` |

Unary hooks: `-a` calls `__neg__`, `+a` calls `__pos__`, `abs(a)` calls `__abs__`, and `~a` calls `__invert__`. Unary operations do not have a reflected counterpart. Their result should match the domain contract; a unary hook returning `NotImplemented` does not initiate binary fallback. Truth testing (`__bool__` or `__len__`) and comparisons are separate protocols.

The `r` in `__rshift__` means right shift, not reflection. The reflected right-shift method is `__rrshift__`. The `i` prefix refers to the augmented operation and does not promise mutation. `pow(a, b, m)` is a separate three-argument case: an implementation supporting it must accept the modulo argument. In Python 3.13 this form does not attempt reflected power; do not infer behavior of other versions from a binary power experiment.

### 3.1 Domain arithmetic is dimensional reasoning

Think of values as carrying units, even if stored as plain integers.

| Operation | Inputs | Sensible possible result | Decision for a unit-safe class |
|---|---|---|---|
| Addition | 2 cents + 3 cents | 5 cents | Support |
| Subtraction | 2 cents − 3 cents | −1 cent | Support for signed amounts |
| Scaling | 2 cents × 3 | 6 cents | Support dimensionless integer scale |
| Multiplication | 2 cents × 3 cents | 6 cents² | Reject for ordinary cost model |
| Division | 5 cents / 2 | 2.5 cents | Reject unless explicit rounding/allocation policy |
| Ratio | 6 cents / 3 cents | 2 (dimensionless) | Optional named method; not needed here |
| Cross-unit addition | cents + milliseconds | No common unit | Reject |

For true division and floor division, never assume Python automatically chooses a valid result type for your class. If implementing quotient and remainder, document their relation and sign conventions. For integer-like Euclidean division following Python's floor semantics, `a == (a // b) * b + (a % b)` with nonzero `b`. Returning `a / b` from `__divmod__` would violate the expected pair contract. For amounts with precision, explicitly decide whether to reject fractional minor units, round, or return a different result type. The lesson avoids these ambiguous choices.

### 3.2 Built-in operations have different meanings

**Block 3 — language-level arithmetic and `operator`**

```python
import operator

print(7 / 2, 7 // 2, -7 // 2, -7 % 2)
print(divmod(-7, 2))
print(operator.add(2, 3), operator.add("a", "b"))
print(operator.mul([1, 2], 2))
print(operator.neg(3), operator.abs(-3))
```

Expected output:

```text
3.5 3 -4 1
(-4, 1)
5 ab
[1, 2, 1, 2]
-3 3
```

`operator.add(a, b)` uses the same operation semantics as `a + b`; it does not bypass the data model. Use the functional form when passing an operation as a callable, for example a small reduction or table of supported operations. Never evaluate arbitrary user-supplied Python expressions to choose an operator; map a finite set of accepted operation names to known functions and validate operands.

## 4. Binary and reflected dispatch

### 4.1 Ordinary and reflected operations

For an ordinary binary operation between different types, the left operand normally gets the first opportunity. If it has no suitable hook or returns `NotImplemented`, the eligible right operand's reflected hook may handle the expression. If neither implementation accepts arithmetic, the operator raises `TypeError`. An exception raised by a hook propagates rather than requesting the next candidate. For the same operand type, a decline by the ordinary hook does not cause a second attempt using the same type's reflected hook.

There is an important subtype exception: if the actual right operand type is a strict subclass of the actual left operand type and provides a different reflected implementation, that reflected implementation has priority. Virtual subclass registration alone does not grant this priority. These are language-level rules; no assumption about C-level memory layout or dispatch-slot optimization is required.

Conceptual trace for the ordinary `+` case (not a literal interpreter implementation):

```text
 a + b
   │
   ├─ eligible right-subclass reflected override? ─ yes ─ try b's __radd__
   │                                                     │
   │                                   result → finish; decline → continue
   ├─ try a's __add__ if available
   │        result → finish; exception → propagate; decline → continue
   ├─ eligible reflected hook not yet tried? ─ try b's __radd__
   │        result → finish; exception → propagate; decline → continue
   └─ no accepted implementation → TypeError
```

**Block 4 — trace the dispatch rather than guess**

```python
class Left:
    def __add__(self, other):
        print("Left.add")
        return NotImplemented

class Right:
    def __radd__(self, other):
        print("Right.radd")
        return "accepted"

class Same:
    def __add__(self, other):
        print("Same.add")
        return NotImplemented
    def __radd__(self, other):
        print("Same.radd")
        return "unexpected"

print(Left() + Right())
try:
    Same() + Same()
except TypeError:
    print("same-type decline")
```

Expected output:

```text
Left.add
Right.radd
accepted
Same.add
same-type decline
```

**Block 5 — subtype priority and fallback**

```python
class Base:
    def __add__(self, other):
        print("Base.add")
        return "base result"

class Derived(Base):
    def __radd__(self, other):
        print("Derived.radd")
        return "derived result"

class Declining(Base):
    def __radd__(self, other):
        print("Declining.radd")
        return NotImplemented

print(Base() + Derived())
print(Base() + Declining())
```

Expected output:

```text
Derived.radd
derived result
Declining.radd
Base.add
base result
```

A subclass may know more about its semantics than a base class. This priority makes extension possible, but it also makes casual cross-type arithmetic dangerous. Specify interoperability intentionally, and test both operand orders including subclass operands. General inheritance and MRO design is covered in 13.09; do not build elaborate inheritance trees just to overload arithmetic.

### 4.2 Direct call versus implicit special-method lookup

Implicit special-method lookup is associated with the operand's type, rather than ordinary access to a same-named instance attribute. An explicit `x.__add__(y)` is ordinary method/attribute access and lacks the operator's fallback negotiation.

**Block 6 — observe the distinction**

```python
class Value:
    def __add__(self, other):
        return "class hook"

v = Value()
v.__add__ = lambda other: "instance attribute"
print(v.__add__(1))
print(v + 1)
```

Expected output:

```text
instance attribute
class hook
```

This deliberately modifies an instance for demonstration. Do not patch individual dunder attributes as a means of redefining arithmetic. Module 13.11 explains ordinary lookup and descriptors in depth.

### 4.3 The operand order matters

For commutative scalar multiplication, forwarding from `__rmul__` to `__mul__` may make sense. Subtraction and division are not commutative: in `10 - x`, the right operand's reflected hook must compute the left value minus its own value, not its own value minus the left value. Reflection is negotiation, not automatic symmetry.

**Block 7 — reflected subtraction**

```python
class Offset:
    def __init__(self, value):
        self.value = value
    def __sub__(self, other):
        if type(other) is not int:
            return NotImplemented
        return self.value - other
    def __rsub__(self, other):
        if type(other) is not int:
            return NotImplemented
        return other - self.value

x = Offset(3)
print(x - 10, 10 - x)
```

Expected output:

```text
-7 7
```

The example intentionally returns plain integers and is only a dispatch illustration, not a unit-bearing production type. A real offset model might return another offset and reject mixing units. Do not implement `__rsub__ = __sub__` or `__rtruediv__ = __truediv__` indiscriminately.

### 4.4 Declined operands versus invalid values

| Situation | Appropriate policy |
|---|---|
| `Cents + "bad"` in arithmetic hook | Return `NotImplemented`; expression eventually raises TypeError if no implementation succeeds. |
| `Cents("bad")` in constructor | Raise `TypeError` directly: no dispatch negotiation is taking place. |
| Supported integer scalar exceeds declared limit | Raise `ValueError` (or documented domain error). |
| Known supported divisor is zero | Raise `ZeroDivisionError` if division is defined. |
| Operation has no meaningful interpretation | Leave hook undefined or decline the unsupported combination. |
| Internal bug | Let the meaningful exception surface; do not convert all errors to NotImplemented. |

`NotImplemented` is a special singleton, not `NotImplementedError`. The latter is an exception often used for incomplete implementations; raising it stops dispatch. Do not return `None`, `False` or zero to indicate a decline; they are accepted results. Do not truth-test `NotImplemented`; use `result is NotImplemented` when inspecting a direct call. Its truth testing is deprecated in Python 3.13 and is not a portable contract.

**Block 8 — exceptions stop negotiation**

```python
class Left:
    def __add__(self, other):
        raise NotImplementedError("unfinished")
class Right:
    def __radd__(self, other):
        print("right hook ran")
        return 9
try:
    Left() + Right()
except NotImplementedError:
    print("exception propagated")
```

Expected output:

```text
exception propagated
```

Compare block 4. Replacing `return NotImplemented` with `raise NotImplementedError` changes the observable protocol. Returning the sentinel is not an error suppression strategy for bugs in a supported operation.

## 5. In-place operations, replacement and aliases

`a += b` is an augmented assignment. Python attempts the in-place hook `__iadd__` if present. If absent or declined, the usual addition machinery is used. The resulting object is then assigned back to the target. Even an in-place hook can return a different object. Returning `None` accidentally causes the target to be bound to `None` (or assigned that value into an attribute/item). A raised exception does not request ordinary addition fallback.

For an ordinary variable target, draw two possible graphs:

```text
Before: a ─┐
           ├──► value 2
        b ─┘
Replacement after a += 3:
        a ────► value 5 (new result)
        b ────► value 2 (original)
Mutation after a += 3:
        a ─┐
           ├──► value 5 (same object)
        b ─┘
```

**Block 9 — observable identity**

```python
x = (1, 2)
y = x
x += (3,)
print(x, y, x is y)
a = [1, 2]
b = a
a += [3]
print(a, b, a is b)
```

Expected output:

```text
(1, 2, 3) (1, 2) False
[1, 2, 3] [1, 2, 3] True
```

A tuple is structurally immutable; list mutation is visible through aliases. Neither `+=` nor the absence of a new name alone establishes whether an object was modified. Identity checks are useful when mutation/replacement is part of the public contract, not as a universal requirement that each immutable operation allocate a distinct object.

### 5.1 Fallback and rebinding

**Block 10 — a declined in-place operation**

```python
class Meter:
    def __init__(self, count):
        self.count = count
    def __iadd__(self, other):
        print("iadd declined")
        return NotImplemented
    def __add__(self, other):
        if type(other) is not int:
            return NotImplemented
        print("add returned replacement")
        return Meter(self.count + other)

m = Meter(2)
alias = m
m += 3
print(m.count, alias.count, m is alias)
```

Expected output:

```text
iadd declined
add returned replacement
5 2 False
```

Do not mutate and then decline: the fallback may operate on already-changed state. Validate all expected failure conditions before changing state, or use a documented transactional approach. Returning a replacement from `__iadd__` is allowed; document it if callers might assume mutation. For ordinary immutable value models, omitting the in-place hook is often simplest.

### 5.2 Augmented assignment is not a transaction

An attribute/subscript target is evaluated once, then the operation runs and its result is assigned to that target. A write-back can fail after mutation has already happened. Consider a tuple containing a mutable list.

**Block 11 — failed write-back can leave changed data**

```python
outer = ([1],)
try:
    outer[0] += [2]
except TypeError:
    print("tuple item assignment failed")
print(outer)
```

Expected output:

```text
tuple item assignment failed
([1, 2],)
```

The list has been extended, even though the subsequent attempt to assign into the tuple raises TypeError. Do not infer rollback from a failed statement. In a stateful service, shared mutable counters, caches and event records need an explicit ownership and synchronization policy. `+=` is not a portable atomic update or a concurrency lock. M19 and later production modules cover concurrency and transaction design.

## 6. Numeric conversion, unary hooks and integer-like objects

A numeric conversion is a decision about how to interpret a value as another numeric type. Avoid conversions that silently discard units or information. The interpreter does not infer conversion hooks from a field named `value`.

| Operation | Relevant hook | Meaning / constraint |
|---|---|---|
| `int(x)` | `__int__` | Integer conversion, possibly lossy by documented policy; must return integer. |
| `float(x)` | `__float__` | Floating conversion; must return float; precision can be lost. |
| `complex(x)` | `__complex__` | Complex conversion; must return complex. |
| `operator.index(x)` / indexing | `__index__` | Exact integer-like interpretation, not truncation. |
| `round(x[, n])` | `__round__` | Define rounding and optional digits contract. |
| `math.floor/ceil/trunc(x)` | `__floor__`, `__ceil__`, `__trunc__` | Integral rounding/truncation semantics when applicable. |
| `abs(x)`, `-x`, `+x`, `~x` | `__abs__`, `__neg__`, `__pos__`, `__invert__` | Meaningful unary result; omit unsupported operations. |

Python 3.13 supports integer conversion fallback through `__index__` when `__int__` is absent, and floating conversion can use `__index__` when `__float__` is absent. Complex conversion can use `__float__` before `__index__` if `__complex__` is absent. The legacy fallback from `int()` to `__trunc__` is deprecated in the baseline; do not rely on it. Conversion hook return values must follow the required type; do not return a string or another wrapper and expect arbitrary recursive conversion.

**Block 12 — distinguish conversion and indexing**

```python
import operator

class RatioPreview:
    def __int__(self):
        return 2
    def __float__(self):
        return 2.75

class Position:
    def __init__(self, value):
        if type(value) is not int:
            raise TypeError("integer position required")
        self.value = value
    def __index__(self):
        return self.value

r = RatioPreview()
print(int(r), float(r))
try:
    [10, 20, 30][r]
except TypeError:
    print("not an index")
p = Position(1)
print(operator.index(p), [10, 20, 30][p], int(p))
print(float(p), complex(p))
```

Expected output:

```text
2 2.75
not an index
1 20 1
1.0 (1+0j)
```

The first class offers two explicit conversions; it has no integer indexing contract. `Position` advertises exact integer interpretation. Adding `__index__` to every wrapper simply because it stores an integer could allow semantically nonsensical indexing, bit operations or conversions. A cents value should not automatically be a list index. For a unit-bearing amount, use `.value` or a clearly named conversion method (`as_cents`, `as_decimal_amount`) with documented unit and precision instead.

### 6.1 Numeric interoperability and mathematical laws

Python's built-ins include arbitrary-precision integers, floating and complex numbers; `Decimal` and `Fraction` address different precision needs. The standard-library `numbers` module provides numeric ABCs such as `Number`, `Complex`, `Real`, `Rational` and `Integral`. Subclassing or registering with these abstractions is not required to write `__add__`, and a partial numeric model should not advertise the full `Integral` or `Real` behavioral contract. Do not register a type simply to satisfy an `isinstance` check. Numeric-library adapters need a documented compatibility policy; this lesson does not claim NumPy broadcasting, tensor dispatch or full scalar interoperability.

For a signed additive value object with a bounded domain, reason about laws only **when all intermediate and final values are in range**:

| Property | Expected reasoning |
|---|---|
| Closure | Accepted operands yield a valid same-unit result, or the specified bounds error. |
| Commutativity | `a + b == b + a` for the intended same-unit model. |
| Associativity | `(a + b) + c == a + (b + c)` when both expressions are defined. |
| Identity | `a + zero == a`. |
| Additive inverse | `a + (-a) == zero` when negation is supported. |
| Cancellation | `(a + b) - b == a` when the intermediate result is valid. |
| Distributivity | `(a + b) * k == a * k + b * k` when both sides are valid. |

These laws do not arise merely by defining dunders. Floats can violate exact algebraic equalities through rounding; bounded domains can reject one association due to an intermediate overflow. Equality and hashing must remain compatible with arithmetic: if results compare equal, they must have equal hashes when hashable. A class that compares equal to plain integers would have to respect the cross-type hash contract as well. We avoid that additional complexity in the following design.

## 7. Guided lab A — bounded, immutable unit-safe Cents

**Difficulty:** intermediate. **Associated sections:** 2–6. **Prerequisites:** 13.01–03, M02/M06/M10/M11 and elementary tests. **Goal:** build a small value object where valid arithmetic is natural and invalid unit mixing fails loudly. Use Python 3.13, `dataclasses`, `typing`, `types`, `unittest` and `operator` only. Save the following block as `cents_lab.py` in a scratch folder and run it. No external resources are acquired; remove only your own scratch files when finished.

### 7.1 Requirements and contract

Use a fictional single-currency ledger. `value` is an exact built-in int (excluding bool and int subclasses), in signed cents from −1,000,000,000 to +1,000,000,000 inclusive. A scalar is an exact built-in integer from −1,000,000 to +1,000,000 inclusive. These are pedagogical safety limits, not business or financial regulations. Do not coerce floats or numeric strings. Use a frozen dataclass with one immutable field. Equality and hashing are generated from its value and class contract; do not add cross-type equality. Subclass extension is outside the supported API (`@final` communicates this to a static checker, not a runtime security barrier).

| API | Behavior |
|---|---|
| `Cents(n)` | TypeError for non-exact int, ValueError outside bounds. |
| `a.plus(b)` | Explicit named same-type addition; TypeError for invalid type, ValueError for invalid result. |
| `a + b`, `a - b` | Same exact class, new valid value. Decline unrelated operand types. |
| `a * k`, `k * a` | Integer scaling, both orders; decline other scalar types. Reject out-of-range scalars/results. |
| `-a`, `abs(a)` | Same-unit signed negation/magnitude. |
| `a += b` | Fallback to immutable addition; rebind target, leave aliases unchanged. |
| `sum(values, Cents(0))` | Add valid same-unit values using a typed zero; empty input yields zero. |
| `sum(values)` with nonempty Cents input | Not supported: default start is integer 0. |
| `/`, `//`, `%`, `@`, powers, mixed units, int conversion | Unsupported, no implicit reinterpretation. |

Do not implement a catch-all `__radd__` to make `sum` with the wrong identity work. A typed start makes the unit clear. Arithmetic return types are explicitly `Cents | NotImplementedType` for hooks that may decline. `from __future__ import annotations` postpones annotation evaluation in the baseline; annotations do not enforce types at runtime. A static checker may need different overload/interface modeling for a larger public API; review its actual diagnostics rather than hiding them. In this small lab, exact-class checks enforce the runtime policy.

### 7.2 Decompose the implementation

1. Specify construction bounds and scalar bounds separately; test them before arithmetic.
2. Implement `plus` as an ordinary named method. Delegate `__add__` only for compatible operands; this keeps the arithmetic rule in one place.
3. Write subtraction and scaling, checking types before reading fields or multiplying. Reflected multiplication can delegate because integer scaling is commutative here.
4. Implement unary operations; leave all irrelevant hooks undefined.
5. Add tests using independent expected integers and negative cases. Record expected failure type, not unstable exception strings.

Object relationships:

```text
 Cents(12) ───► int 12    Cents(5) ───► int 5
     │                         │
     └────────── + ────────────┘
                  │
                  ▼
              Cents(17) ───► int 17
  no change to either input; result validated by constructor
```

### 7.3 Complete runnable implementation and guided tests

**Block 13 — save and run independently**

```python
from __future__ import annotations

from dataclasses import dataclass, FrozenInstanceError
from types import NotImplementedType
from typing import final
import operator
import unittest

LIMIT = 1_000_000_000
SCALE_LIMIT = 1_000_000

@final
@dataclass(frozen=True)
class Cents:
    value: int

    def __post_init__(self) -> None:
        if type(self.value) is not int:
            raise TypeError("integer cents required")
        if not -LIMIT <= self.value <= LIMIT:
            raise ValueError("cents outside supported range")

    def plus(self, other: Cents) -> Cents:
        if type(self) is not Cents or type(other) is not Cents:
            raise TypeError("exact Cents operands required")
        return Cents(self.value + other.value)

    def __add__(self, other: object) -> Cents | NotImplementedType:
        if type(self) is not Cents or type(other) is not Cents:
            return NotImplemented
        return self.plus(other)

    def __sub__(self, other: object) -> Cents | NotImplementedType:
        if type(self) is not Cents or type(other) is not Cents:
            return NotImplemented
        return Cents(self.value - other.value)

    def __mul__(self, other: object) -> Cents | NotImplementedType:
        if type(self) is not Cents or type(other) is not int:
            return NotImplemented
        if not -SCALE_LIMIT <= other <= SCALE_LIMIT:
            raise ValueError("scale outside supported range")
        return Cents(self.value * other)

    def __rmul__(self, other: object) -> Cents | NotImplementedType:
        return self.__mul__(other)

    def __neg__(self) -> Cents:
        return Cents(-self.value)

    def __abs__(self) -> Cents:
        return Cents(abs(self.value))


class CentsTests(unittest.TestCase):
    def test_constructor_types(self):
        for bad in (True, 1.0, "1", None):
            with self.subTest(bad=bad), self.assertRaises(TypeError):
                Cents(bad)

    def test_constructor_limits(self):
        self.assertEqual(Cents(-LIMIT).value, -LIMIT)
        self.assertEqual(Cents(LIMIT).value, LIMIT)
        for n in (-LIMIT - 1, LIMIT + 1):
            with self.assertRaises(ValueError):
                Cents(n)

    def test_addition(self):
        a, b = Cents(12), Cents(-5)
        self.assertEqual(a + b, Cents(7))
        self.assertEqual(b + a, Cents(7))
        self.assertEqual(a.plus(b), Cents(7))
        self.assertEqual((a.value, b.value), (12, -5))

    def test_subtraction_order(self):
        self.assertEqual(Cents(2) - Cents(5), Cents(-3))
        self.assertEqual(Cents(5) - Cents(2), Cents(3))

    def test_scaling(self):
        self.assertEqual(Cents(4) * -3, Cents(-12))
        self.assertEqual(-3 * Cents(4), Cents(-12))
        self.assertEqual(Cents(9) * 0, Cents(0))
        self.assertEqual(Cents(1) * SCALE_LIMIT, Cents(SCALE_LIMIT))

    def test_declines(self):
        a = Cents(2)
        self.assertIs(a.__add__(2), NotImplemented)
        self.assertIs(a.__sub__(2), NotImplemented)
        self.assertIs(a.__mul__(True), NotImplemented)
        self.assertIs(a.__rmul__(True), NotImplemented)
        for fn, left, right in (
            (operator.add, a, 2), (operator.add, 2, a),
            (operator.sub, a, 2), (operator.sub, 2, a),
            (operator.mul, a, True), (operator.mul, True, a),
            (operator.mul, a, 1.5), (operator.mul, a, a),
            (operator.truediv, a, 2),
        ):
            with self.subTest(fn=fn, left=left, right=right):
                with self.assertRaises(TypeError):
                    fn(left, right)
        with self.assertRaises(TypeError):
            a.plus(2)

    def test_bounds_and_no_mutation(self):
        a = Cents(LIMIT)
        with self.assertRaises(ValueError):
            a + Cents(1)
        with self.assertRaises(ValueError):
            a * 2
        with self.assertRaises(ValueError):
            Cents(0) * (SCALE_LIMIT + 1)
        self.assertEqual(a.value, LIMIT)

    def test_unary(self):
        self.assertEqual(-Cents(4), Cents(-4))
        self.assertEqual(abs(Cents(-4)), Cents(4))
        self.assertEqual(abs(Cents(0)), Cents(0))

    def test_immutable_and_hash(self):
        a = Cents(8)
        with self.assertRaises(FrozenInstanceError):
            a.value = 9
        self.assertEqual(hash(a), hash(Cents(8)))
        self.assertEqual({a: "ok"}[Cents(8)], "ok")
        self.assertNotEqual(a, 8)

    def test_augmented_aliases(self):
        a = Cents(2)
        alias = a
        a += Cents(3)
        self.assertEqual(a, Cents(5))
        self.assertEqual(alias, Cents(2))
        self.assertIsNot(a, alias)

    def test_sum_identity(self):
        self.assertEqual(sum([Cents(2), Cents(3)], Cents(0)), Cents(5))
        self.assertEqual(sum([], Cents(0)), Cents(0))
        with self.assertRaises(TypeError):
            sum([Cents(2)])

    def test_laws_small_domain(self):
        for x in (-3, 0, 2):
            for y in (-3, 0, 2):
                a, b = Cents(x), Cents(y)
                self.assertEqual(a + b, Cents(x + y))
                self.assertEqual((a + b) - b, a)
                for z in (-3, 0, 2):
                    c = Cents(z)
                    self.assertEqual((a + b) + c, a + (b + c))
                    self.assertEqual((a + b) * z, a * z + b * z)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected result: 12 tests pass, ending in `OK`; elapsed time may vary. The tests deliberately pass invalid runtime values and attempt a prohibited assignment. They are runtime-negative tests, not a strict static-checker passing fixture. When using a checker, isolate valid code and explicitly negative fixtures as described in M11; do not add blanket ignores or casts to silence correct diagnostics. The annotation `@final` is a static constraint; it is not enforcement of actual finality at runtime. Unary methods assume the supported concrete model; this example does not promise behavior for external subclasses overriding methods or bypassing construction.

### 7.4 Trace and acceptance checks

Trace `-3 * Cents(4)`: the built-in integer operation cannot multiply this custom value; the custom type handles the reflected operation, calls the regular scaling hook with `-3`, checks the scalar, computes `-12`, and creates a valid `Cents(-12)`. Trace `Cents(LIMIT) + Cents(1)`: types pass, integer total is computed, constructor rejects the result, and existing objects remain unchanged. Trace the typed sum: start at Cents(0), add Cents(2), then Cents(3), produce Cents(5). No float or other unit participates.

| ID | Input/condition | Expected evidence |
|---|---|---|
| A01 | Construct 0, both inclusive limits, invalid bool/float/string, outside limits | Correct values and narrow exceptions. |
| A02 | Add/subtract positives and negatives in both orders | Independent expected integers; unchanged operands. |
| A03 | Scale by zero, negative, scalar boundary, reversed order | Correct same-unit result; bounds enforced. |
| A04 | Unsupported type or operation | Direct hook decline when relevant; operator raises TypeError. |
| A05 | Failed bounds check | Original values intact; no partial state. |
| A06 | Frozen/hash contract and `+=` aliasing | Hash lookup succeeds; old value unchanged. |
| A07 | Empty and nonempty typed sum | Correct identity and result; bare nonempty sum rejected. |
| A08 | Finite-law tests | 9 pairs and 27 triples, direct integer oracles and scoped laws. |

Guided variation: add a test for subtraction below the lower bound and for a negative scalar just outside the allowed range. Do not change the class to make an unjustified test pass. Independent variation: decide whether `Cents / int` should be rejected or offered as a named allocation operation returning exact integer parts; write a contract and tests only, before implementing any new behavior. Hint 1: preserve the sum of allocations. Hint 2: define a sign and rounding policy first. A solution is intentionally not supplied.

Complexity: given the explicit bounds, accepted integer arithmetic and result validation use a bounded amount of CPU and memory per operation under the ordinary fixed-workload model. Arbitrary-precision Python integers do not have constant cost as bit length grows without bound. Total summation over n values is O(n) additions; if a prefix exceeds the limit, summation stops with an error even if a different ordering might yield a valid total. No automatic claim of superior runtime over integer functions is made.

Deliverables: hand-written implementation, execution transcript, independent extra tests, diagram of `+=`, and a short decision note explaining why division and mixed-unit addition were omitted. Passing supplied tests alone does not prove mastery.

## 8. Guided lab B — explicit mutation versus value replacement

**Difficulty:** intermediate. **Associated sections:** 4–5. **Prerequisites:** lab A and reference diagrams. **Purpose:** distinguish two valid but different contracts for `+` and `+=`. Build a mutable local counter that accepts exact integer increments. It is a demonstration of local state, not a concurrent metrics service.

Requirements: initial count and resulting count must be integers in [0, 1000]. An increment is an exact integer in [0, 1000]; bool is invalid. `a + n` returns a fresh counter, without mutation. `a += n` changes the original counter and returns it; aliases see the same state. Validation must complete before mutation. The private-by-convention `_count` is exposed read-only through `count`. Direct private mutation is outside the supported contract; the property is not a security mechanism. Equality is ordinary identity; explicitly disable hashing as a design choice for this mutable type (mutability alone does not make identity hashing inherently incorrect). No custom reflected addition: `n + a` is not promised by this interface. A named `increment` method is the primary API; in real code it may be sufficient by itself.

**Block 14 — save as `counter_lab.py` and run with Python 3.13**

```python
from __future__ import annotations
from types import NotImplementedType
import unittest

class Counter:
    __hash__ = None

    def __init__(self, count: int = 0) -> None:
        if type(count) is not int:
            raise TypeError("integer count required")
        if not 0 <= count <= 1000:
            raise ValueError("count outside supported range")
        self._count = count

    @property
    def count(self) -> int:
        return self._count

    def _next_count(self, n: int) -> int:
        if type(n) is not int:
            raise TypeError("integer increment required")
        if not 0 <= n <= 1000 or self._count + n > 1000:
            raise ValueError("increment or result outside range")
        return self._count + n

    def increment(self, n: int) -> None:
        self._count = self._next_count(n)

    def __add__(self, other: object) -> Counter | NotImplementedType:
        if type(other) is not int:
            return NotImplemented
        return Counter(self._next_count(other))

    def __iadd__(self, other: object) -> Counter | NotImplementedType:
        if type(other) is not int:
            return NotImplemented
        self.increment(other)
        return self


class CounterTests(unittest.TestCase):
    def test_add_replaces(self):
        a = Counter(2)
        result = a + 3
        self.assertEqual((a.count, result.count), (2, 5))
        self.assertIsNot(a, result)

    def test_iadd_mutates(self):
        a = Counter(2)
        alias = a
        a += 3
        self.assertIs(a, alias)
        self.assertEqual(alias.count, 5)

    def test_error_preserves_state(self):
        a = Counter(999)
        alias = a
        for bad in (-1, 2, 1001):
            with self.assertRaises(ValueError):
                a += bad
            self.assertIs(a, alias)
            self.assertEqual(a.count, 999)
        with self.assertRaises(TypeError):
            a += True
        self.assertEqual(a.count, 999)

    def test_named_api_and_bound(self):
        a = Counter(999)
        self.assertIsNone(a.increment(1))
        self.assertEqual(a.count, 1000)
        a += 0
        self.assertEqual(a.count, 1000)

    def test_unsupported_and_hash(self):
        a = Counter(0)
        self.assertIs(a.__iadd__("1"), NotImplemented)
        self.assertIs(a.__add__("1"), NotImplemented)
        with self.assertRaises(TypeError):
            1 + a
        with self.assertRaises(TypeError):
            hash(a)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected: five tests pass, ending in `OK`. The test case that expects a TypeError from `a += True` checks a runtime-invalid operand. Keep this out of checker-positive examples. Counter's `count` property is a short preview of 13.06; you need only understand it exposes read-only state here.

Trace before running: `a = Counter(2)`; `b = a`; `c = a + 3`; `a += 1`. The first addition produces a new counter of 5, and the second updates the original to 3; `b.count` is 3 and `c.count` is 5. Now try `a += 1000`; validation fails before mutation. Check both aliases. Compare the behavior with Cents in lab A. Replace the body of `__iadd__` temporarily with a call returning `self + other` (using valid integer inputs) and predict the failure of the mutation test. Restore and rerun every test. This is a learning defect, not a recommended implementation.

| ID | Scenario | Expected outcome |
|---|---|---|
| B01 | Add 3 to 2 | Original 2, fresh result 5. |
| B02 | Augment 2 by 3 | Same identity, alias sees 5. |
| B03 | Negative, overflow, noninteger increments | Appropriate error; no change. |
| B04 | Boundary and zero increment | 1000 accepted, state unchanged by zero. |
| B05 | Unsupported operations | Decline invalid types, no implicit reverse addition. |

Independent extension: add constructor-negative tests for `Counter(True)`, `Counter(-1)`, and `Counter(1001)`, then test distinct instances. Hint: a class can maintain its public invariant without supplying arithmetic operators at all; compare the code and semantics of a named `increment` method with `+=`. Record which API you would actually expose in a multi-worker service and why. Do not introduce threads in this lab. With bounded integer state, operations have bounded arithmetic cost and constant additional object count; a sequence of n increments has linear operation count. No external resources to release; retain only synthetic evidence, remove your own scratch scripts after review if desired.

## 9. Engineering applications, design choices and cost reasoning

### 9.1 A decision procedure

Before overloading any operation, write a contract table with operand order, types, units, result, allowed errors and mutation. Then ask whether the symbol communicates that meaning to a caller who has not read the implementation. Decide which laws users can reasonably expect. Implement the simplest named operation first. Overload only if the new syntax reduces confusion rather than merely reducing characters.

| Scenario | Reasonable design | Trade-off |
|---|---|---|
| Single-unit immutable duration or amount | Same-unit addition and scalar multiplication | Readable; must define bounds, units and conversion. |
| Data pipeline batch of records | Named `concat`, or `+` only with clear sequence semantics | `+` may be mistaken for deduplication or merge. |
| Feature vector wrapper | Elementwise add when shape/unit rules match | Requires shape validation, cost awareness and numerical testing. |
| Matrix-like value | `@` only if true matrix-product semantics | Dimensions and precision must be explicit; don't reuse `*` ambiguously. |
| Inference adapter invoking remote API | Named `predict` or `request` | Network effects and costs should be visible, not hidden behind arithmetic. |
| Agent orchestration | Explicit composition and execution methods | A clever `+` or `|` DSL can hide order, execution and error behavior. |
| Distributed counter | Explicit update operation and documented consistency | `+=` does not solve concurrency, retries or persistence. |

These examples are hypothetical engineering applications, not claims about particular products or APIs. Numerical packages may implement extensive interoperability, broadcasting, dtype promotion, device placement and lazy computation. Their operators are library contracts, not automatically provided by Python's simple dunder rules. Read those contracts in the owning ML/data discipline before designing adapters. For a one-off numeric transform, a pure function over a built-in number is often better than a wrapper.

### 9.2 Computational complexity and memory

Let n be vector length, b the maximum bit length of integer operands, and m the number of additions in a reduction. The wrapper adds its validation and object-management costs to the underlying operation. With bounded scalar values, an individual operation in labs A/B is constant under the stated model; this is not a constant-time claim for arbitrary Python numbers. Exact large integers allocate storage proportional to their magnitude in bits. Addition cost grows with operand size; multiplication depends on both size and the implementation's algorithm. Do not claim a single multiplication complexity for every interpreter and magnitude.

Elementwise addition of two length-n vectors requires n element operations, typically O(n) time and O(n) result storage under a fixed-cost scalar model. A materialized vector result allocates new storage; in-place updates may reduce allocation but introduce alias and partial-failure risks. An adapter that performs matrix multiplication or remote I/O can be much more expensive than the symbol suggests. Do not infer speed from syntax. The interpreter's dispatch mechanism and memory layout are implementation-specific; the language specifies behavior, not a wall-clock guarantee.

For a fixed bounded workload, a left-to-right sum uses O(m) arithmetic operations and may hold only the current accumulator beyond the input and iterator. That does not mean the caller's input list, returned result objects, cached values or arbitrary-precision storage are free. If a result may overflow an application limit midway, document error behavior or design an explicitly different accumulation policy. Reordering is not always semantically equivalent.

If measuring performance later, record interpreter, patch version, CPU, input size and value distribution, mutation/replacement contract, warmup and multiple samples. Compare equivalent behavior and keep validation enabled. Use small local experiments and avoid inferring a general speedup from one timing. Module 21 owns systematic profiling; no benchmark is required to complete the present lesson.

### 9.3 Security, reliability and interface boundaries

Operator methods run ordinary Python code. An operand's reflected hook may execute arbitrary behavior defined by that object's type; do not assume a type check on the left operand alone sandboxes the complete expression. The examples use known local classes and built-ins only. Reject malformed inputs at the boundary, and avoid loading or executing untrusted Python objects or plugins just to perform arithmetic. A public typed API is not a security boundary. Avoid `eval` to parse expressions and avoid secret values in errors or representations. The labs use bounded integers and no unbounded power, bit shifts, allocation, subprocesses or network calls. Actual financial applications require currency, precision, rounding, regulatory and accounting decisions not included here.

For public libraries, changing an operation from replacement to mutation, changing a result type, enabling implicit coercion or changing overflow policy can break users. Add contract tests before refactoring. A frozen value model with only immutable fields preserves hash stability under supported operations; do not deliberately bypass the freeze or assume it protects from hostile in-process code. A mutable numeric-like model with value equality should normally be unhashable unless a stable hash/equality design is established (13.02).

## 10. Systematic debugging and code review

Start with the smallest reproducible pair of operands. Record exact types (`type(a)`, `type(b)`), values, expression, expected unit and state. Inspect the hooks directly only in a controlled local experiment to distinguish a decline from a successful return. Then execute the actual operator because it may select a different method. Capture exception class and traceback. Draw alias relationships before and after augmented assignment. Finally add a regression test whose expected value came from the domain contract rather than from the implementation under test.

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `a + b` works but `b + a` fails | Reflection absent or inappropriate | Check exact operand order and expected symmetry; implement reflected behavior only if justified. |
| `a - b` and `b - a` give same wrong result | Reused subtraction hook for reflection | Trace which value is left, compute independent integer oracle. |
| TypeError unexpectedly after decline | No eligible reflected implementation | Check type combination and whether unsupported behavior is intended. |
| NotImplementedError before right hook | Raised exception instead of sentinel | Return `NotImplemented` for unsupported operand combinations. |
| Result is `None` | Missing return or `__iadd__` returning mutator result | Return correct result; test identity and value. |
| Alias changed unexpectedly | Mutating arithmetic or augmented operation | Draw graph; separate `__add__` replacement and `__iadd__` policy. |
| Overflow or malformed input accepted | Missing constructor/result validation or coercion | Validate exact types and bounds before computation/mutation. |
| `True` accepted as 1 | `isinstance(n, int)` includes bool | Decide policy; use exact type check in these labs. |
| `sum(values)` fails | Default integer zero incompatible | Use explicit typed identity, not broad coercion. |
| Indexing unexpectedly allowed | `__index__` misused | Remove unnecessary conversion and expose named unit accessor. |
| Static checker flags a deliberate invalid call | Static and runtime checks mixed | Separate positive and expected-negative fixtures. |

### 10.1 Refactoring demonstration: correct behavior before prettier syntax

**Block 15 — a deliberately broken hook and corrected alternative**

```python
class BadDistance:
    def __init__(self, metres):
        self.metres = metres
    def __add__(self, other):
        self.metres += other.metres
        return self

class Distance:
    def __init__(self, metres):
        if type(metres) is not int:
            raise TypeError("integer metres required")
        if metres < 0:
            raise ValueError("nonnegative metres required")
        self.metres = metres
    def plus(self, other):
        if type(other) is not Distance:
            raise TypeError("Distance required")
        return Distance(self.metres + other.metres)
    def __add__(self, other):
        if type(other) is not Distance:
            return NotImplemented
        return self.plus(other)

bad = BadDistance(2)
alias = bad
result = bad + BadDistance(3)
print(bad.metres, alias.metres, result is bad)
good = Distance(2)
result = good + Distance(3)
print(good.metres, result.metres, result is good)
```

Expected output:

```text
5 5 True
2 5 False
```

The second class repairs arithmetic's unexpected mutation, distinguishes invalid types from invalid values, and validates construction but remains an ordinary mutable teaching class; its public attribute can be reassigned. It is not a fully invariant-preserving value model. If the public contract had explicitly promised mutation, changing it would be a breaking behavior change, not just a refactoring. Here we deliberately change a defective contract. A subsequent improvement could use a frozen validated value model or a read-only managed attribute. Write a characterization test for the old behavior, specify the new contract separately, and add tests to prove the intended difference. Do not claim this is a behavior-preserving change.

## 11. Independent programming exercises (no complete solutions)

Use Python 3.13 and standard library only, one temporary script per exercise in your own scratch directory. No installation, external I/O or real customer data. Run the relevant tests using `python -m unittest -v` with your actual test module, or a self-contained script. Write contracts and tests before code. Provide annotations for supported methods and explicit runtime validation; if a compatible checker is available, run positive and expected-negative fixtures separately and record the exact command and diagnostics. For each exercise deliver code, input/expected/observed table, tests, one diagram or execution trace, complexity reasoning, decision note, and a short no-AI defense. Clean up only your own files; there are no external resources to release. Each exercise is complete when all stated acceptance cases pass and you can explain the design independently.

### E1 — Fixed-unit duration value (foundational/intermediate)

**Objective and prerequisites:** §§2–4 and lab A; implement a small immutable `Millis` model. Accept exact integer milliseconds in [0, 1000000]. Support addition between exact same-unit objects and nonnegative integer scaling in both orders, scalar limit 1000. No automatic conversion or subtraction. Reject unsupported types with `NotImplemented` in hooks, invalid numeric values with ValueError, invalid constructor types with TypeError. All result values must remain within bounds. Use a frozen dataclass with an immutable integer field; no mixed-unit coercion.

Acceptance cases: `Millis(10)+Millis(20)` has value 30; `3*Millis(10)` and `Millis(10)*3` have value 30; zero is valid; 1,000,000 is valid; adding one beyond limit fails; `Millis(True)` fails; multiplication by True, float or another Millis is unsupported; negative or over-limit scalars fail; operands remain unchanged after failure. Verify equality/hash consistency and explicit typed sum. No division. Hint 1: use a constructor and a named method to enforce the result contract. Hint 2: decide which operands are unsupported before computing the result. Explain O(1) only under the declared bound. Mastery: implement without copying lab A verbatim; explain why seconds and milliseconds cannot silently be added.

### E2 — Reflected subtraction trace (intermediate)

**Objective and prerequisites:** §§4–5; understand noncommutative reflected dispatch. Build a small signed `Delta` wrapper in [-1000, 1000]. For this synthetic exercise only, the exact integer operand represents the same signed unit; both `Delta(3)-10` and `10-Delta(3)` should return Delta values with −7 and 7 respectively. Support only exact ints for these combinations, reject bool, keep operands unchanged, and bound results. No addition or division required. Trace both orders with temporary local event recording, then remove debug output from the public API. Test unsupported types, subclass policy (explicitly choose and document it), boundary results and a result just outside the bound. Hint 1: record the left operand in each expression. Hint 2: reflection swaps the receiving object, not the mathematical order. Mastery: demonstrate that a deliberately swapped reflected calculation fails your original tests. Explain bounded cost and no external resources.

### E3 — Vector of synthetic feature counts (advanced within lesson)

**Objective and prerequisites:** §§3–6, 9 and 13.04; design a small immutable vector-like wrapper around a tuple of exact signed integers. Constructor accepts a tuple only, length 1–16, values in [-10000, 10000]; no implicit iteration over arbitrary input. Support same-length vector addition and scalar multiplication by exact int in [-100, 100] in either order. Enforce element bounds on the result. Reject unsupported operand types through the binary hooks; reject mismatched lengths with ValueError. No vector multiplication, broadcasting or division. Equality and hash must respect tuple contents and class policy.

Acceptance cases: `(1,2)+(3,4)` yields `(4,6)`; `-2*(1,-3)` yields `(-2,6)`; incompatible length and overflowing element fail; empty tuple, list input, bool element and too-long tuple fail; original values unchanged; equality/hash agreement; zero vector of matching size behaves as identity. Test order preservation and compare against independent element calculations, not the same code path. Hint 1: validate shape before pairing elements; `zip` alone can hide truncation. Hint 2: delegate constructor validation for each result. Explain O(n) work/storage for n elements and bounded scalar cost. No numerical libraries or broadcasting. Mastery: justify whether the wrapper is worth more complexity than a pure function over tuples.

### E4 — Counter design review and failure preservation (advanced within lesson)

**Objective and prerequisites:** §5 and lab B; independently implement a limited mutable task counter with separate named and augmented update operations. Count in [0, 100], increment in [0, 100] exact int. `+` returns a replacement, `+=` mutates, invalid expected updates preserve state. Do not add reverse addition or value hashing. Specify whether object equality is identity or value-based, and explain consequences. Acceptance: zero and maximum boundary, distinct counters, interleaved operations on alias and independent object, invalid string/float/bool/negative/overflow, actual identity assertions. Add a mutation test which detects returning a replacement from `__iadd__`; add another that detects accidental mutation by `__add__`. Hint 1: compute and validate proposed state before commit. Hint 2: test the alias separately, not just the rebound name. Explain bounded operation cost and why no atomic/concurrent guarantee follows. Mastery: defend a simpler named-only public interface if the operator adds no meaningful value.

## 12. Integrated mini-application — offline inference budget estimates

This is a lesson-sized independent integration task, not the formal Module 13 project. It combines value-object arithmetic with data modelling and container reasoning without adding files to the roadmap. No actual inference requests or money are involved. **Difficulty:** intermediate/advanced; prerequisites: M10–12, 13.01–05. Use Python 3.13 standard library and local synthetic records only.

### 12.1 Problem and architecture

A local evaluation runner needs to estimate minor-unit cost of a fixed set of synthetic task types. A row stores a task ID, nonnegative request count and per-request unit price in signed cents represented by a validated `Cents` value. For this scenario, prices must be nonnegative. A typed zero accumulates the estimated amounts. The estimate does not claim actual model billing, taxes or currency conversion. Keep I/O and arithmetic separate. Reuse lab A's contract or implement an equivalent class; no changes to its existing documented behavior.

```text
synthetic row list → explicit row validation → immutable estimate records
                                              │
                          named estimate_total / price × count
                                              │
                                     typed Cents sum
                                              │
                                  deterministic local report
```

Input is a local list of at most 100 rows, each with exactly `task_id` (nonempty string, maximum 32 characters), `requests` (exact int 0–10000), and `price_cents` (exact int 0–10000). Reject duplicate task IDs and malformed rows. Reject missing/extra keys. No implicit coercion. Row cost is price times request count; total must be within Cents's bounds. Use positive, zero and invalid rows. If any row or total is invalid, fail before returning a report, without modifying input or publishing partial state. A list of report records plus total is sufficient; no CLI, network, persistence, async or billing API.

Example input and expected result (values independently computed):

| task_id | requests | price_cents | estimated cents |
|---|---:|---:|---:|
| eval-a | 3 | 12 | 36 |
| eval-b | 2 | 25 | 50 |
| eval-c | 0 | 7 | 0 |
| Total | | | 86 |

### 12.2 Implementation steps and acceptance

1. Define row and result contracts; choose a typed immutable record and separate parsing function at the boundary.
2. Implement and test the row estimator with explicit validation and unit-aware multiplication. Use named APIs for report generation rather than overloading report operators.
3. Validate the complete bounded input, reject duplicates and use a typed zero to aggregate costs. Keep intermediate results local.
4. Test the normal case, empty list (total zero), zero counts, maximum legal row, repeated IDs, missing/extra fields, bool counts, negative price, malformed ID, row-count limit, and total above 1,000,000,000 (e.g. eleven distinct maximum-cost rows).
5. Write an ADR-style decision note: why cents not float, why arithmetic is immutable, why no mixed units, no hidden I/O and no `__radd__` accepting arbitrary numbers.

| ID | Acceptance check | Expected |
|---|---|---|
| P01 | Example table | 36, 50, 0; total 86. |
| P02 | Empty input | Empty report, typed zero. |
| P03 | Invalid shape or value | Documented error; unchanged source input. |
| P04 | Duplicate ID or >100 rows | Rejected. |
| P05 | Maximum legal row | 100,000,000 cents. |
| P06 | Eleven max-cost distinct rows | ValueError; no returned partial report. |
| P07 | Repeated valid invocation | Same value-level results; no mutation or retained state. |

Hints: distinguish static annotations from validation; use a set for observed IDs, and a local list for results. For n rows, expected set lookup cost is usually constant under ordinary hash assumptions, resulting in expected O(n) time and O(n) storage under bounded row sizes; this is not an adversarial worst-case guarantee. Keep actual limits enforced. Write tests before code; do not use the same estimator to generate its expected outputs. Deliver implementation, tests, sample report, input/output contract, complexity note, ADR and verification evidence. Only temporary local files are necessary. No solution is supplied; the exercise is complete when all P01–P07 pass and you explain the units, bounds, typed identity and failure semantics without assistance.

## 13. Knowledge assessment — answer before execution

First answer without AI, internet or execution. Then test uncertain predictions with minimal scripts. Record incorrect predictions and corrections. Do not treat copying an explanation as passing the assessment.

1. What is operator overloading, and what language syntax rules does it leave unchanged?
2. Why start with a named `plus` method before adding a hook?
3. Which hooks can implement `a+b`, `a*b`, `a-b`, and `a+=b`?
4. Why is `a.__add__(b)` not generally equivalent to `a+b`?
5. What happens if both different-type arithmetic candidates decline?
6. Does returning `False` from `__add__` request fallback? Explain.
7. What happens if a hook raises `NotImplementedError` instead of returning `NotImplemented`?
8. Why might a strict right-hand subclass's reflected hook run first?
9. Will the same-type reflected hook automatically run after ordinary arithmetic declines?
10. Explain why reflected subtraction is not the same calculation as ordinary subtraction.
11. Predict the alias graph for immutable Cents after `+=`.
12. Predict the alias graph for mutable Counter after `+=`.
13. Is `__iadd__` required to return self? What happens if it returns None?
14. Why can an augmented assignment into a tuple item fail after the contained list mutates?
15. Why might `int(x)` work while `[1,2][x]` raises TypeError?
16. Why should a cents type avoid claiming `__index__`?
17. Distinguish invalid operand type, invalid scalar value and out-of-range result.
18. Why does the default `sum` identity cause trouble for Cents? How should a caller address it?
19. State three algebraic laws for the bounded Cents model and qualify intermediate bounds.
20. Explain why a vector-add overload is O(n) under fixed scalar cost and why arbitrary integer size matters.
21. Give an example where operator overloading hides unwanted I/O or side effects.
22. Describe a test that detects accidental mutation, and another that detects an incorrect reflected calculation.

After attempting the questions, use sections 2–10 to review your reasoning. If an answer was incorrect, produce a fresh example with different values and explain the mechanism rather than memorizing the original output. Re-attempt questions 4–10 and 11–18 after a delay.

## 14. Mastery verification and reproducible evidence

The lesson's completion requires independent understanding and evidence, not a file-generation status or a count of copied tests. The following is a lesson-specific proposed gate; it does not replace the parent module's formal completion gate.

| Gate | Evidence | Blocking condition |
|---|---|---|
| G1 — dispatch | Explain ordinary/reflected, same-type and subtype priority; independently reproduce a decline and fallback. | Cannot predict candidate order or distinguish sentinel from exception. |
| G2 — domain model | Implement E1 or E2 from a blank file, with exact types and documented limits. | Unsupported type accepted, wrong units or invalid state. |
| G3 — mutation | Complete lab B and E4 alias tests; draw before/after graph. | Unexpected mutation or state changes after rejected update. |
| G4 — numeric reasoning | Implement E3 or equivalent unit-safe vector; verify laws only in valid range. | Wrong shape, order, arithmetic or unexplained conversion. |
| G5 — integration | Complete P01–P07 independently. | Any required acceptance case missing or failing. |
| G6 — debugging and test integrity | Inject at least two defects, preserve original tests, observe failure, restore and rerun. | Tests weakened, deleted, mocked around behavior or expected outputs derived from implementation. |
| G7 — defense and evidence | Explain each design decision without AI; record environment and limits. | Cannot defend contracts, reproducibility or limitations. |

Record all 22 assessment attempts; after remediation, answer at least 18 correctly and all critical dispatch, mutation, conversion and validation questions (4–18) correctly. This threshold is a proposed learning criterion, not an approved institutional standard. A failing critical behavioral check blocks progress regardless of score. Revisit the smallest failing concept, write a fresh test, repair, and rerun the complete relevant suite.

### 14.1 Evidence template (fill in your own scratch notes)

| Field | Your evidence |
|---|---|
| Lesson ID and date | 13.05 / actual date |
| Interpreter and exact patch | `python --version`, implementation, OS |
| Dependencies | Standard library; checker name/version/config if used |
| Files and commands | Actual scratch paths and commands |
| Assumptions | Unit, bounds, type acceptance, mutation policy |
| Prediction | Expected result, dispatch or exception before execution |
| Observation | Actual output/trace, including failures |
| Tests | Case ID, expected/observed, pass/fail |
| Defect injection | Original test, precise change, failure, restoration result |
| Static checks | Actual command, diagnostics or not run with reason |
| Limitations | No claims about other interpreters, benchmarking, external services |
| Independent explanation | Written justification and one counterexample |
| Remaining gaps | Remediation steps and re-test results |

Use version-compatible tooling from M08–09/M11. The examples use dataclasses, standard typing, and `types.NotImplementedType` (available since Python 3.10); they target the roadmap's Python 3.13 baseline, not a claim about the latest patch. If running a different supported interpreter, record it and repeat behavior checks; do not assume timing or all version-specific fallback details are identical. For optional static checking, isolate the model class from intentionally invalid tests and run a configured tool such as `python -m mypy --strict --python-version 3.13 cents_model.py` only if installed and that actual file exists. Record diagnostics as evidence; do not assume a clean run. The result union reflects the hook's direct runtime return; tool-specific operator inference and special-method override checks may require further interface design, not blind casts. No additional packages are necessary to run the labs.

### 14.2 AI-assisted coding verification

Attempt the independent work first. If AI is used afterward, ask it to explain a specific failing case or critique a small diff, not to replace the implementation. Verify its claims against the actual operator expression, not only direct dunder calls. Preserve independently derived tests and add holdout tests for reflected operand order, bool rejection, overflow, aliasing and typed identities. Reject proposed changes that widen coercion, suppress errors, return `None` accidentally, delete checks or silently alter result units. Review each change and reproduce it without AI. Do not execute commands, dependencies or code from untrusted repositories simply because an assistant recommends them. Keep all evidence synthetic.

## 15. Summary and next lesson

Numeric operators are an interface contract, not merely syntactic convenience. Define semantics and units before implementing hooks; decline unsupported arithmetic rather than hiding bugs; distinguish mutation and replacement; validate results and reason about laws within the domain. The simplest clear API may be a named function. Use this contract reasoning in later custom collection design, data-processing pipelines, domain value models, DSA abstractions and ML library interfaces.

Next in the original prerequisite-aware sequence: `07-callable-objects-with-call.md` in this same subcategory. That lesson moves from operator-dispatched objects to callable instances, configured transformations and stateful behavior. Lesson 08 then develops ABCs and collection interfaces. The file numbers are intentionally not reordered. Do not proceed until the relevant independent learning and curriculum gates permit it.
