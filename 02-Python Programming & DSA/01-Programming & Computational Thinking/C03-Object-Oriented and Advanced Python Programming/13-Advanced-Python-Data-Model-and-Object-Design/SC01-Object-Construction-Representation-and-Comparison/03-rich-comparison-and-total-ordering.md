# Rich Comparison and Total Ordering

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC01-Object-Construction-Representation-and-Comparison/`  
**Lesson:** 13.03 — `03-rich-comparison-and-total-ordering.md`  
**Design inventory:** 52/69 category · 03/20 module  
**Learning baseline:** Python 3.13; standard library only  
**Estimated study time:** 3–4 hours, plus independent practice and remediation (planning estimate)

## 1. Purpose, learning outcomes and prerequisites

Imagine an ML platform with several models awaiting evaluation. You must prioritize jobs, sort model versions, and report metrics. Does a model with higher accuracy always come first? What if two models have the same accuracy but different latency? Can a duration in seconds be meaningfully compared with an amount of money? A comparison is a decision about domain meaning, not just a use of `<` or `>`.

In 13.01 you learned to construct valid objects; in 13.02 you learned to define representation, equality and hashing. This lesson extends that work to ordering. You will learn to decide whether an object has a natural order, implement it consistently where appropriate, and use explicit keys for contextual rankings. These mechanisms support the container project later in M13 and the search, sorting and priority-queue algorithms in the DSA stage. They are not a substitute for learning those algorithms.

After this lesson you should be able to:

- Explain all six rich comparison operations and distinguish them from identity checks.
- Trace comparison dispatch for the same type, unrelated types and actual subclasses; correctly return `NotImplemented` for unsupported operands.
- Derive and test reflexivity, antisymmetry, transitivity and totality on the intended value domain, including the relationship between equality and ordering.
- Distinguish a total order, a partial order and a contextual sort key; identify why `NaN` or incompatible units can invalidate an ordering policy.
- Implement handwritten comparisons and use `functools.total_ordering` responsibly; explain generated methods, inherited methods and limitations.
- Compare manual ordering with `@dataclass(order=True)` and choose appropriate fields.
- Sort custom objects by one or multiple keys, using stable sorting and explicit direction and tie policies.
- Validate construction, handle unsupported comparisons predictably, verify laws with independently specified tests, debug deliberately defective comparisons and justify a design without AI assistance.

### 1.1 Admission diagnostic

| Prerequisite | Demonstrate independently before studying | Remediation |
|---|---|---|
| C01 M02, M03 and M05: values, identity, operators, tuples, sorting | Predict `sorted([3, 1, 2])`, `(1, 9) < (2, 0)`, `1 < 2 <= 3` and explain each. | Review core types, precedence, chained comparisons, stable sorting and key functions. |
| C01 M04: functions and contracts | Write a function returning a tuple sort key for a record with two numeric fields. | Review functions, return values and sorting with key functions. |
| C02 M06: validation and errors | Distinguish `TypeError` and `ValueError`; write an explicit integer range check excluding `bool`. | Review boundary validation and exception taxonomy. |
| M10.01–10: classes, inheritance, dataclasses | Create a two-field class and a frozen dataclass; explain what freezes and what does not. | Review class state, overriding, and dataclass field flags. |
| M11.01, 11.08–09: annotations and validation | Explain why an argument annotated `int` can still receive `True` or a string at runtime. | Review static vs runtime contracts and type narrowing. |
| M13.01 and 13.02: construction and equality | Explain `a is b` versus `a == b`; explain the distinction between `False` and `NotImplemented` returned by a comparison method. | Revisit construction and equality/hash dispatch. |
| M08/M09 basics; Computer Fundamentals | Run a Python script and a failing unit test; explain why references do not copy objects. | Review interpreter execution, references and test/debugging workflow. |

Do not treat prior lesson publication as proof of your mastery. If a diagnostic fails, remediate the relevant prerequisite before attempting the lab.

### 1.2 Learning and execution method

Use the sequence: predict → understand → hand-write → trace → run → introduce a defect → test → repair → explain. Save each numbered Python block as a separate script unless instructions explicitly say to extend a previous block. All examples are local and use synthetic records. Work in a user-owned scratch directory, not in the curriculum tree; there is no new permanent lesson folder or dependency. Run using `python --version` and `python example.py` (or the equivalent `python3` or `py -3.13` on your system). Use a supported patch release of Python 3.13 and normal mode, not `-O`. Assertions in demonstrations are test observations, not external-input validation. Printed outputs and test results below are **expected** until you have run them yourself. No accounts, network calls, GPU, real dataset, elevated permissions or third-party dependencies are needed.

## 2. First principles: comparison means a relationship

An ordering decides which of two values precedes the other. Consider versions `1.2` and `1.10`: comparing as text puts `1.10` before `1.2`, but comparing integer components puts `1.2` before `1.10`. Neither is a universal rule for arbitrary strings; the correct representation depends on the version contract. This lesson uses simple integer release components, not full semantic-version parsing.

| Term | Meaning |
|---|---|
| Operand | Object on either side of a comparison operator. |
| Rich comparison | One of the six operations `==`, `!=`, `<`, `<=`, `>`, `>=`, customizable by special methods. |
| Strict order | A relationship such as `<`, which should not hold between a value and itself in an ordinary ordered domain. |
| Non-strict order | A relationship such as `<=`, which includes equality in an ordinary ordered domain. |
| Sort key | Value computed from a record specifically for ordering that record. |
| Natural order | An ordering intrinsic to a domain, e.g. increasing integer release version. |
| Tie | Two objects occupy the same position under a particular ranking key. This does not necessarily mean the objects are equal. |
| Lexicographic order | Compare the first differing component; if the common prefix is equal, the shorter sequence precedes the longer one. |
| Reflected comparison | Attempt the corresponding operation with the operands reversed. |

A class may provide equality without providing order. For a domain entity identified by a job ID, ordering entire objects by runtime or accuracy may be ambiguous. Instead, keep equality tied to entity identity and use separate report keys.

### 2.1 Start with keys, not custom methods — Block 1

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Evaluation:
    model: str
    accuracy_bp: int  # basis points: 1 bp = 0.01 percentage points
    latency_ms: int


rows = [Evaluation("B", 9400, 80), Evaluation("A", 9400, 60),
        Evaluation("C", 9600, 90)]
by_accuracy = sorted(rows, key=lambda r: -r.accuracy_bp)
by_latency = sorted(rows, key=lambda r: r.latency_ms)
by_both = sorted(rows, key=lambda r: (-r.accuracy_bp, r.latency_ms, r.model))
print([r.model for r in by_accuracy])
print([r.model for r in by_latency])
print([r.model for r in by_both])
print([r.model for r in rows])
```

Expected output:

```text
['C', 'B', 'A']
['A', 'B', 'C']
['C', 'A', 'B']
['B', 'A', 'C']
```

The class stores synthetic, already valid fixtures; runtime parsing and bounds for external records are not implemented in this illustration. `accuracy_bp` is an integer measurement chosen to avoid float-rounding distractions. Each sorting call has a separate policy. The dataclass does not have `order=True`; its instances are not directly orderable against each other. The original list remains unchanged, though its objects are shared with the result lists.

Trace the tuple key for B: `(-9400, 80, 'B')`. C wins by accuracy (`-9600 < -9400`); A wins over B on the second component (`60 < 80`). The model name makes the final policy explicit. If the complete keys are identical, the original relative order is retained. Avoid defining `Evaluation.__lt__` just to encode one dashboard's policy.

## 3. The six rich comparison methods

| Expression | Primary method | Reflected candidate |
|---|---|---|
| `a < b` | `a.__lt__(b)` | `b.__gt__(a)` |
| `a <= b` | `a.__le__(b)` | `b.__ge__(a)` |
| `a > b` | `a.__gt__(b)` | `b.__lt__(a)` |
| `a >= b` | `a.__ge__(b)` | `b.__le__(a)` |
| `a == b` | `a.__eq__(b)` | `b.__eq__(a)` |
| `a != b` | `a.__ne__(b)` | `b.__ne__(a)` |

The table is conceptual shorthand: implicit special-method lookup operates through types, not arbitrary instance attributes. The primary candidate does not always execute first; see section 4. There is no separate `__rlt__` method. Identity expressions (`is`, `is not`) cannot be overloaded through these methods.

An ordinary comparison method should return a Boolean when it can compare the pair, and the singleton `NotImplemented` when it cannot support the operand combination. The interpreter accepts other result objects too. A truth-value context then tests the result; Python does not automatically convert every comparison expression to `bool`. For the scalar value classes in this lesson, Boolean results are the explicit contract.

Python does not infer the full order from `__lt__`. For ordinary objects, `object.__ne__` delegates to equality and negates the result unless equality declines. The order methods have no general analogous implication. Defining `__lt__` can let `>` work through reflection, but does not by itself supply `<=`. Custom equality and hashing must remain compatible (13.02). A mutable comparison value should normally be unhashable if its equality fields can change.

### 3.1 Minimal comparison versus a complete contract — Block 2

```python
class SmallRank:
    def __init__(self, n: int) -> None:
        self.n = n

    def __lt__(self, other):
        if type(self) is not SmallRank or type(other) is not SmallRank:
            return NotImplemented
        return self.n < other.n


a, b = SmallRank(1), SmallRank(2)
print(a < b, b > a)
print(a == SmallRank(1))
try:
    print(a <= b)
except TypeError:
    print("TypeError: <= is unsupported")
print([r.n for r in sorted([b, a])])
```

Expected output:

```text
True True
False
TypeError: <= is unsupported
[1, 2]
```

`b > a` can use `a.__lt__(b)` after the primary method declines. `SmallRank(1)` is a separate object, so the default equality here is false. `sorted()` uses less-than comparisons between the objects (or their keys), not all six methods. This is a deliberately incomplete class: it accepts only the tiny demonstration inputs and does not provide value equality or a stable domain invariant. Do not deploy it as a fully ordered value type.

### 3.2 Handwritten methods — Block 3

Implementing all six is sometimes useful when each operation needs a clear explicit contract. Keep the underlying comparison fields identical. This simplified `BatchSize` accepts only integers from 1 through 1024 at construction; its public field is mutable, so treat it as a demonstration, not a lifetime-invariant API. Since it defines value equality, Python disables its default identity hash.

```python
class BatchSize:
    def __init__(self, count: int) -> None:
        if type(count) is not int:
            raise TypeError("count must be an integer")
        if not 1 <= count <= 1024:
            raise ValueError("count out of range")
        self.count = count

    def _supports(self, other: object) -> bool:
        return type(self) is BatchSize and type(other) is BatchSize

    def __eq__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count == other.count

    def __ne__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count != other.count

    def __lt__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count < other.count

    def __le__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count <= other.count

    def __gt__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count > other.count

    def __ge__(self, other):
        if not self._supports(other):
            return NotImplemented
        return self.count >= other.count


a, b, c = BatchSize(16), BatchSize(32), BatchSize(16)
print(a == c, a != b, a < b, a <= c, b > a, b >= a)
print(a.__lt__(16) is NotImplemented, a == 16)
```

Expected output: `True True True True True True` followed by `True False`.

Notice the repeated compatibility guard. A bug in only one method can violate a law even if the others are correct. The unannotated comparison parameters in this teaching block simplify the trace; use explicit types and a consistent narrowing policy for the guided implementation. A helper returning `bool` is a runtime check, not necessarily a static type-narrowing predicate. Do not solve checker errors with blanket `Any` or suppression.

## 4. How comparison dispatch works

### 4.1 The operator is not just an ordinary method call

For a comparison such as `a < b` between ordinary instances, reason as follows:

```text
          a < b
             |
       identify operand types
             |
   Is type(b) a proper actual subclass of type(a)?
        /                         \
      yes                          no
       |                            |
  try b's __gt__(a)          try a's __lt__(b)
       |                            |
     supported result? -- yes --> return it
       |
       no (method declines / unavailable)
       |
  try the other comparison candidate, if not already tried
       |
     supported result? -- yes --> return it
       |
       no
       |
  ordering: TypeError
  equality: identity fallback (== or !=)
```

The corresponding reflected pair changes with the operator. The actual-subclass rule allows a specialized type to determine the interaction before its parent. Virtual subclass registration is not used for this priority rule. Even when the two types are the same, a declining primary rich comparison can be followed by the other operand's reflected comparison. Do not confuse this with the rules for arithmetic operators in 13.05.

`False` is a supported result; it does not ask the interpreter to try again. Returning `NotImplemented` requests fallback, while raising an exception interrupts evaluation. `NotImplementedError` is a real exception used for other purposes, such as an unfinished abstract operation. It is not the fallback singleton. `None` is also not the singleton: returning it produces a falsey result, not a comparison-dispatch signal.

If neither candidate supports an order comparison, Python raises `TypeError`. If neither supports equality/inequality, the fallback is respectively identity or its negation. A direct call such as `a.__lt__(b)` bypasses the operator's reflection and fallback logic and can expose the raw `NotImplemented` result. Never test that result with `if result:`: compare it using `is NotImplemented`. In Python 3.13 truth-testing the sentinel is deprecated; the sentinel is not a Boolean answer.

### 4.2 Trace unrelated operands and subclass priority — Block 4

```python
class Left:
    def __lt__(self, other):
        print("Left.__lt__")
        return NotImplemented


class Right:
    def __gt__(self, other):
        print("Right.__gt__")
        return isinstance(other, Left)


class Base:
    def __lt__(self, other):
        print("Base.__lt__")
        return True


class Child(Base):
    def __gt__(self, other):
        print("Child.__gt__")
        return False


print(Left() < Right())
print(Base() < Child())
```

Expected trace:

```text
Left.__lt__
Right.__gt__
True
Child.__gt__
False
```

In the first expression the left method declines and the right reflected method supports the operation. In the second, the actual subclass receives priority and returns `False`. The parent method is never called. These classes are dispatch probes, deliberately not meaningful orderable domain objects.

### 4.3 Unsupported comparisons and truth-value context — Block 5

```python
class Declines:
    def __lt__(self, other):
        return NotImplemented

    def __eq__(self, other):
        return NotImplemented


class Verdict:
    def __bool__(self) -> bool:
        return False


class Probe:
    def __lt__(self, other):
        return Verdict()


a, b = Declines(), Declines()
print(a.__lt__(b) is NotImplemented)
print(a == a, a == b, a != b)
try:
    print(a < b)
except TypeError:
    print("TypeError: neither operand supports ordering")
result = Probe() < Probe()
print(type(result).__name__, bool(result))
```

Expected output:

```text
True
True False True
TypeError: neither operand supports ordering
Verdict False
```

`Verdict` is a demonstration of general Python semantics, not a recommendation to use non-Boolean scalar comparisons. Array-processing libraries may use non-scalar results; their semantics belong to the relevant later discipline. For the scalar classes here, return Booleans or the sentinel and keep comparison free of state changes.

### 4.4 Chained comparisons — Block 6

```python
def observed(n: int) -> int:
    print(n)
    return n


print(observed(1) < observed(2) <= observed(3))
print(observed(3) < observed(2) <= observed(1))
```

Expected lines: `1`, `2`, `3`, `True`, `3`, `2`, `False`. The middle operand is evaluated once and the remaining comparison is skipped if the first fails. The equivalent logical relationship for plain values is `a < b and b <= c`; a textual expansion with repeated function calls would not preserve evaluation count. Do not rely on comparator side effects for business logic.

## 5. Ordering laws and mathematical correctness

### 5.1 Equality and total ordering

Let the domain be valid release version values, with `x`, `y`, `z` denoting values of that domain. Equality refers to the semantic equality implemented by `==`, not Python identity. A total order `<=` satisfies:

| Law | Statement | Example or implication |
|---|---|---|
| Reflexivity | `x <= x` | Version 1.2 is at least as early as itself. |
| Antisymmetry | If `x <= y` and `y <= x`, then `x == y`. | Two independent instances at the same version represent equal values. |
| Transitivity | If `x <= y` and `y <= z`, then `x <= z`. | If 1.1 precedes 1.2 and 1.2 precedes 2.0, 1.1 precedes 2.0. |
| Totality (comparability) | `x <= y` or `y <= x` for every valid pair. | No pair within the domain is incomparable. |

For the corresponding strict order, require irreflexivity (`not x < x`), asymmetry (`x < y` implies `not y < x`), transitivity, and exactly one of `x < y`, `x == y`, `x > y` for each pair (trichotomy). A consistent total order also satisfies `x < y` iff `y > x`, `x <= y` iff `y >= x`, and `x != y` iff `not (x == y)`. For this domain `x < y` iff `not (x >= y)`. That last implication does not hold for every partial order.

The laws apply to *supported values*; an unrelated type is outside this domain. The interpreter will not prove the laws for your class. They are the designer's responsibility. Tests over finite fixtures check instances of the laws; they do not prove behavior for every possible input. A mathematical argument can be stronger: if the domain is a bounded pair of integers and every method delegates to the same pair comparison, the standard lexicographic order provides the desired laws, assuming the valid field invariant holds.

A total order on values does not imply that distinct Python objects must have distinct positions. For contextual keys, two unequal records can have the same key. Such a ranking can be a total preorder on records (ties are permitted even though records are unequal), or a total order on the key equivalence classes. It is entirely suitable for stable sorting if keys themselves are consistently ordered. Do not redefine entity equality merely to make a ranking total.

### 5.2 Partial orders: not every pair is comparable — Block 7

```python
a = {"read", "write"}
b = {"read", "execute"}
c = {"read", "write", "execute"}
print(a <= c, b <= c)
print(a < b, a > b, a == b)
print(not (a < b), a >= b)
```

Expected output:

```text
True True
False False False
True False
```

The subset relation is reflexive, antisymmetric and transitive but not total. Neither A nor B contains the other. A failed `<` does not imply `>=`. If reporting permission sets, sort by a deliberate key such as `(len(s), tuple(sorted(s)))` when a deterministic display order is needed; that is a report policy, not the subset relation. Do not treat `sorted()` on sets themselves as a meaningful total ranking. Do not use `total_ordering` to fill in a partial order from only one method and equality.

### 5.3 Floating-point exceptional values and incomparable units — Block 8

```python
from math import isfinite

n = float("nan")
print(n == n, n < 2.0, n > 2.0, n <= 2.0, n >= 2.0)
values = [2.0, n, 1.0]
valid = [x for x in values if isfinite(x)]
print(sorted(valid))

# Explicit missing/non-finite policy: place invalid values last,
# and do not compare the invalid numeric payload itself.
def report_key(value: float) -> tuple[int, float]:
    if not isfinite(value):
        return (1, 0.0)
    return (0, value)


ordered = sorted(values, key=report_key)
print([str(x) if isfinite(x) else "invalid" for x in ordered])
```

Expected output:

```text
False False False False False
[1.0, 2.0]
['1.0', '2.0', 'invalid']
```

`NaN` is not equal to itself and fails ordinary order comparisons. The example filters non-finite numbers for a finite metric report, or puts them last with a policy key. Infinity is not NaN and has defined order relative to finite floats; it is excluded here because the report requires finite measurements. Never silently coerce invalid values to zero in the actual metric. Retain a missing/invalid marker, count invalid records and document the handling policy. Some domains should reject rather than rank invalid values. A tolerance-based equality such as `abs(a-b) <= 1` is not transitive: 1 and 2 are equal by that rule, and 2 and 3, but 1 and 3 are not. Avoid using approximate equality as object equality for ordered/hashable keys; use a documented separate closeness predicate.

Units matter too: `1000 ms` and `1 s` can be normalized into the same canonical unit at a boundary. `1 s` and `1 GB` have no intrinsic common order. A scalar class can decline unsupported cross-unit operands; a policy layer can compare normalized quantities if that conversion is explicitly meaningful. Do not compare unlike values by arbitrary type names, strings or memory addresses merely to avoid an exception.

### 5.4 A defective order — predict before running

Consider a supposed order on three job labels `A`, `B`, `C` with `A < B`, `B < C` and `C < A`. A sorted output cannot satisfy all three simultaneously. Sorting may complete without detecting the inconsistency. Verify the law directly rather than guessing which result a particular interpreter will return. Likewise, if `__lt__` compares only latency but `__eq__` compares only job ID, two different jobs with equal latency can violate trichotomy; choose a key for latency reports instead.

## 6. `functools.total_ordering`

`total_ordering` is a standard-library class decorator. For a class that supplies an equality method and at least one real ordering method, it can fill in missing order methods. It returns the decorated class. The usual minimal combination is `__eq__` and `__lt__` because less-than is also directly useful for sorting.

```text
          @total_ordering
                 |
     class defines __eq__, __lt__
                 |
     fills missing __le__, __gt__, __ge__
                 |
      existing __ne__ behavior is separate
```

The decorator does not generate equality or hash, prove mathematical laws, validate fields, create immutability or automatically supply a missing domain definition. Supplying a value-based `__eq__` remains necessary for meaningful value ordering even if the decorator accepts a class relying on identity equality. It preserves existing comparison methods in the class and its ancestors, including abstract methods. It cannot repair inconsistent inherited methods. If there is no usable ordering method, decoration fails with `ValueError`.

For a total order based on `<` and `==`, reason mathematically:

| Desired relation | Equivalent on supported Boolean totally ordered values |
|---|---|
| `a <= b` | `a < b or a == b` |
| `a > b` | `not (a < b) and a != b` |
| `a >= b` | `not (a < b)` |

These are conceptual laws, not an exact implementation listing. In particular, a generated method must propagate `NotImplemented` from the underlying ordering method rather than interpreting the sentinel as a truth value. The library can use Boolean operations and other comparisons to derive results; a hand-written method must also handle unsupported operands. Do not recursively implement `__lt__` in terms of a generated `__gt__` that depends on `__lt__`.

### 6.1 Roadmap example — Block 9

```python
from functools import total_ordering


@total_ordering
class Rank:
    def __init__(self, n):
        self.n = n

    def __eq__(self, other):
        if not isinstance(other, Rank):
            return NotImplemented
        return self.n == other.n

    def __lt__(self, other):
        if not isinstance(other, Rank):
            return NotImplemented
        return self.n < other.n


assert Rank(1) <= Rank(2) and Rank(2) > Rank(1)
print(Rank(1) == Rank(1), Rank(1) != Rank(2), Rank(2) >= Rank(1))
print([r.n for r in sorted([Rank(3), Rank(1), Rank(2)])])
print([name for name in ("__lt__", "__le__", "__gt__", "__ge__")
       if name in vars(Rank)])
print(Rank(1).__le__("unknown") is NotImplemented)
try:
    Rank(1) <= "unknown"
except TypeError:
    print("TypeError: unsupported ordering")
```

Expected output:

```text
True True True
[1, 2, 3]
['__lt__', '__le__', '__gt__', '__ge__']
True
TypeError: unsupported ordering
```

The initial assertion is the roadmap demonstration. Here `n` is assumed to be an integer, the example is mutable, and `isinstance` deliberately admits subclasses. This is adequate for the illustrated inputs, not a production validation contract. A subclass with additional ordering-significant state could break the inherited comparison semantics. The guided lab tightens both validation and compatibility. Because `Rank` defines `__eq__` and not a hash, its instances are normally unhashable; `total_ordering` does not change that policy.

### 6.2 Existing methods can defeat the intended order — Block 10

```python
from functools import total_ordering


class Parent:
    def __ge__(self, other):
        return False  # deliberate defect for this example


@total_ordering
class Child(Parent):
    def __eq__(self, other):
        return isinstance(other, Child)

    def __lt__(self, other):
        if not isinstance(other, Child):
            return NotImplemented
        return False


x = Child()
print(x == x, x >= x)
print(Child.__ge__ is Parent.__ge__)
try:
    @total_ordering
    class MissingOrder:
        pass
except ValueError:
    print("ValueError: missing ordering method")
```

Expected output:

```text
True False
True
ValueError: missing ordering method
```

Equality plus less-than are not enough if another existing method contradicts them. The decorator preserves `Parent.__ge__`; reflexivity fails. Repair the underlying hierarchy or use a simpler standalone class, rather than adding a second layer of magic. Comprehensive MRO and cooperative inheritance are covered in 13.09, not here.

### 6.3 Engineering trade-offs

| Approach | Good use | Cost or limitation |
|---|---|---|
| All order methods explicitly implemented | Precise scalar API or measured hot path | Repeated code and more opportunities for inconsistent behavior |
| `total_ordering` + equality and one primitive order | Small value classes with a meaningful natural order | Derived operations can involve extra calls/branches and deeper tracebacks; inherited methods are preserved |
| Ordered dataclass | Natural lexicographic ordering of its declared value fields | Field order and comparison flags become part of the public contract |
| `sorted(..., key=...)` | Multiple legitimate ranking policies for records | Must design keys and handle invalid values consistently for each policy |

Use performance measurements before replacing a readable decorator. A derived comparison can cost more than one explicit primitive, but no portable speedup factor follows from that observation. `sorted()` uses `<`, so extra generated methods may not even be on the relevant sorting hot path.

## 7. Dataclass ordering and key-based sorting

### 7.1 `@dataclass(order=True)` — Block 11

```python
from dataclasses import dataclass, field


@dataclass(order=True, frozen=True)
class Release:
    major: int
    minor: int
    label: str = field(compare=False)


a = Release(1, 2, "candidate-a")
b = Release(1, 2, "candidate-b")
c = Release(1, 10, "candidate-c")
print(a == b, a <= b, a < c, hash(a) == hash(b))
print([(r.major, r.minor) for r in sorted([c, b, a])])


class SpecialRelease(Release):
    pass


print(a == SpecialRelease(1, 2, "candidate-a"))
try:
    a < SpecialRelease(1, 2, "candidate-a")
except TypeError:
    print("TypeError: different concrete classes")
```

Expected output:

```text
True True True True
[(1, 2), (1, 2), (1, 10)]
False
TypeError: different concrete classes
```

`order=True` generates the four ordering methods, comparing the selected fields in declaration order as a tuple; `eq=True` is the default and is required for `order=True`. Setting `order=True, eq=False` raises `ValueError`. Declaring any of the four ordering methods yourself while requesting generated ordering raises `TypeError`. Generated comparison methods require the same concrete class; the operator may still invoke another type's compatible reflected behavior if present. `compare=False` excludes the label from generated equality and ordering; the default hash-field selection follows comparison inclusion. This is appropriate only if labels are incidental. If labels identify different domain values, the policy must change. Frozen dataclasses protect ordinary assignment, not deeply mutable contents or deliberate bypasses.

Python 3.13 changed generated equality from comparing field tuples to comparing fields individually; exceptional values such as NaN may behave differently from earlier versions. Generated ordering still follows tuple comparison semantics. Use well-behaved fields and explicit validation; neither option automatically validates runtime input. This example uses trusted integer fixtures only; lab A demonstrates validated construction. `dataclasses` is standard library since 3.7; `total_ordering` since 3.2, with unsupported-comparison propagation supported since 3.4. The full lesson targets 3.13, not all historical versions.

### 7.2 Stable keys, direction and tie handling — Block 12

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Job:
    job_id: str
    priority: int
    arrival: int


jobs = [Job("B", 2, 1), Job("A", 2, 1), Job("C", 3, 2), Job("D", 2, 0)]
print([j.job_id for j in sorted(jobs, key=lambda j: j.priority, reverse=True)])
print([j.job_id for j in sorted(jobs, key=lambda j: (-j.priority, j.arrival, j.job_id))])
# Stable multi-pass: least significant sort first.
ordered = sorted(jobs, key=lambda j: j.job_id)
ordered.sort(key=lambda j: j.arrival)
ordered.sort(key=lambda j: j.priority, reverse=True)
print([j.job_id for j in ordered])
```

Expected output:

```text
['C', 'B', 'A', 'D']
['C', 'D', 'A', 'B']
['C', 'D', 'A', 'B']
```

The first list preserves B, A, D in their original relative order because their priority keys tie, even with `reverse=True`. The second orders by decreasing priority, increasing arrival, increasing job ID. The third achieves the same using stable passes in reverse significance order. Passing `reverse=True` to a composite ascending tuple reverses the entire order, not just its first component. For mixed ascending/descending nonnumeric fields, multi-pass sorting can be clearer than artificial transformations. An explicit final key gives deterministic ordering only to the extent the full keys are distinct or the input order itself is deterministic.

`sorted(iterable, /, *, key=None, reverse=False)` uses keyword-only `key` and `reverse` parameters and returns a new list. `list.sort(*, key=None, reverse=False)` mutates the list and returns `None`. A key callable receives each record and returns a comparable key; it is evaluated once per element for a successful sort with a supplied key. Use `operator.attrgetter` for simple attribute access if it improves readability (e.g. `key=attrgetter("arrival")` after importing it from `operator`). `functools.cmp_to_key` adapts a legacy two-argument comparator (negative/zero/positive result) to a key-compatible wrapper; prefer actual keys when possible. The adapter does not fix an inconsistent comparator.

### 7.3 Operation costs and bounded experiment — Block 13

```python
calls = 0


def key(value: tuple[int, str]) -> int:
    global calls
    calls += 1
    return value[0]


rows = [(3, "C"), (1, "A"), (2, "B"), (1, "D")]
result = sorted(rows, key=key)
print(calls, result)
```

Expected output: `4 [(1, 'A'), (1, 'D'), (2, 'B'), (3, 'C')]`.

The counter is instrumentation for learning, not an application recommendation. A sort key should be deterministic and free of business side effects. For `n` records, a key cost `K` and comparison cost `C`, one key-based sort takes `O(n*K + n log n*C)` time in the usual worst-case comparison model for Python's current adaptive sorting algorithm. Existing runs can reduce comparisons. Sorting integers of fixed bounded size or short fixed-size tuples can be treated as constant per comparison; unbounded integers, long strings or tuples with many fields require size-sensitive analysis. Tuple comparison can inspect up to the first differing component or the common prefix, so with `k` constant-cost components the worst-case comparison cost is `O(k)`.

`sorted()` materializes a new list of `n` references, plus sorting workspace and keys if supplied; this is not a deep copy. The current CPython sorting implementation can require linear auxiliary space, including in-place `list.sort()`; in-place does not mean constant extra memory. A key that constructs a large object per record can increase memory use. Computing expensive normalization inside every comparison can repeat work; computing a key once per record is often preferable. The `O(n log n)` cost and workspace reasoning here describe the algorithmic model, not a language-level guarantee about timings or every interpreter's exact implementation. No timing benchmark is required to learn the contract. For an optional bounded performance drill, use `timeit` with at most 1,000 synthetic records, compare equivalent results before timing, record interpreter/build, repeat several trials and report actual measurements only. Never use a single timing run as proof of universal superiority.

## 8. Guided lab A — a validated, totally ordered release value

**Difficulty:** Intermediate to advanced within this lesson. **Objectives:** Design a small natural-order value, enforce construction invariants, propagate unsupported operands, test all laws and defend the use of a decorator. **Prerequisites:** Sections 1–7 and lessons 13.01–13.02. **Tools/environment:** Python 3.13, `dataclasses`, `functools`, `types`, `unittest`, `itertools`; no external libraries. **Workspace:** One temporary `release_lab.py` script. All inputs are synthetic.

### 8.1 Requirements before writing code

A release value contains `major` and `minor`, each an exact integer in `[0, 999]`. Booleans are excluded because a release component is not a flag. Reject invalid types with `TypeError` and invalid ranges with `ValueError`. Values are compared by the pair `(major, minor)`, first major then minor. The supported comparison domain is the exact `ReleaseVersion` class, not subclasses or raw integers. For unsupported operands both explicit methods decline with `NotImplemented`; ordinary ordering then raises `TypeError` if neither operand supports the pair. Equality against a foreign built-in normally yields false. This policy is not a security boundary against arbitrary Python objects; a foreign object's own comparison code may return its own result or raise.

Normal field reassignment must fail. Do not attempt to make a security-grade immutable object or prevent all reflective bypasses. The class is intentionally unhashable to emphasize the difference between orderability and hashability; hash support is not needed for this lab. A future hashable version would require a consistent hash of the same stable value fields and separate 13.02 tests. Do not use real model registry names, tenant data or credentials.

```text
raw major, minor -> explicit validation -> ReleaseVersion(major, minor)
                                                |
                                    _key() -> (major, minor)
                                       /                 \
                                    __eq__               __lt__
                                       \                 /
                                      total_ordering -> missing order methods
```

| Input/operation | Expected result |
|---|---|
| `(1, 2)` and `(1, 10)` | First is strictly less than second |
| `(1, 999)` and `(2, 0)` | First is strictly less than second |
| Two `(0, 0)` values | Equal values, different instances |
| `(999, 999)` | Valid upper boundary |
| `(-1, 0)` or `(0, 1000)` | `ValueError` |
| `(True, 0)`, `(1, 2.0)` or `('1', 0)` | `TypeError` |
| `ReleaseVersion(1, 2) < 5` | `TypeError` |
| Assign `version.major = 7` | `FrozenInstanceError` through ordinary assignment |
| `hash(version)` | `TypeError` |

### 8.2 Decomposition and construction

1. Define the class and its immutable scalar fields, then validate both before normal use. A dataclass-generated initializer invokes `__post_init__` when it exists (M10).
2. Write `_key` as a pure projection. Its private-by-convention name signals an implementation detail, not access control.
3. Implement both equality and less-than using that one projection. Guard the receiver and operand before accessing comparison fields. The same-concrete-type decision prevents inherited base logic from silently ignoring subclass state.
4. Decorate the class, then predict the remaining order relations. Decorator application is bottom-up: the dataclass transformation happens before `total_ordering`.
5. Write tests using the explicit examples above and independently enumerated expected tuples. Do not derive expected values by calling the implementation's `_key()`.

### 8.3 Complete guided implementation and tests — Block 14

Save the following as `release_lab.py` and run `python release_lab.py`. Tests deliberately pass wrong types to verify runtime boundaries; a strict static checker may correctly reject those calls. For a separate static check, extract only the imports and `ReleaseVersion` implementation plus valid calls into `release_positive.py` and put intentional invalid calls in `release_negative.py`. The method return annotation `bool | NotImplementedType` describes raw direct-method behavior; a checker may impose a more restrictive special-method override signature. Check the actual checker/version behavior before changing annotations. Never remove sentinel handling, weaken tests or insert unsupported casts merely to get a green checker result.

```python
from dataclasses import FrozenInstanceError, dataclass
from functools import total_ordering
from itertools import product
from types import NotImplementedType
import unittest


@total_ordering
@dataclass(frozen=True, eq=False)
class ReleaseVersion:
    major: int
    minor: int

    def __post_init__(self) -> None:
        for component in (self.major, self.minor):
            if type(component) is not int:
                raise TypeError("release components must be integers")
            if not 0 <= component <= 999:
                raise ValueError("release component out of range")

    def _key(self) -> tuple[int, int]:
        return (self.major, self.minor)

    def __eq__(self, other: object) -> bool | NotImplementedType:
        if type(self) is not ReleaseVersion or not isinstance(other, ReleaseVersion):
            return NotImplemented
        if type(other) is not ReleaseVersion:
            return NotImplemented
        return self._key() == other._key()

    def __lt__(self, other: object) -> bool | NotImplementedType:
        if type(self) is not ReleaseVersion or not isinstance(other, ReleaseVersion):
            return NotImplemented
        if type(other) is not ReleaseVersion:
            return NotImplemented
        return self._key() < other._key()


class ReleaseTests(unittest.TestCase):
    def test_numeric_not_text_order(self) -> None:
        self.assertLess(ReleaseVersion(1, 2), ReleaseVersion(1, 10))

    def test_major_precedes_minor(self) -> None:
        self.assertLess(ReleaseVersion(1, 999), ReleaseVersion(2, 0))

    def test_equal_values_and_generated_methods(self) -> None:
        a, b = ReleaseVersion(0, 0), ReleaseVersion(0, 0)
        self.assertIsNot(a, b)
        self.assertEqual(a, b)
        self.assertFalse(a != b)
        self.assertFalse(a < b)
        self.assertFalse(a > b)
        self.assertTrue(a <= b)
        self.assertTrue(a >= b)

    def test_boundaries_and_validation(self) -> None:
        self.assertEqual(ReleaseVersion(999, 999).minor, 999)
        for pair in [(-1, 0), (0, 1000), (1000, 0), (0, -1)]:
            with self.subTest(pair=pair), self.assertRaises(ValueError):
                ReleaseVersion(*pair)
        for pair in [(True, 0), (0, False), (1, 2.0), ("1", 0), (None, 0)]:
            with self.subTest(pair=pair), self.assertRaises(TypeError):
                ReleaseVersion(*pair)

    def test_foreign_operand_dispatch(self) -> None:
        a = ReleaseVersion(1, 2)
        for name in ("__eq__", "__lt__", "__le__", "__gt__", "__ge__"):
            self.assertIs(getattr(a, name)(5), NotImplemented)
        self.assertFalse(a == 5)
        self.assertTrue(a != 5)
        with self.assertRaises(TypeError):
            a < 5
        with self.assertRaises(TypeError):
            5 > a
        with self.assertRaises(TypeError):
            a >= 5

    def test_subclass_policy(self) -> None:
        class Derived(ReleaseVersion):
            pass

        a, d = ReleaseVersion(1, 2), Derived(1, 2)
        self.assertIs(a.__eq__(d), NotImplemented)
        self.assertIs(d.__eq__(a), NotImplemented)
        self.assertIs(d.__lt__(a), NotImplemented)
        self.assertNotEqual(a, d)
        with self.assertRaises(TypeError):
            a < d
        with self.assertRaises(TypeError):
            d < a

    def test_normal_mutation_and_hash_are_rejected(self) -> None:
        a = ReleaseVersion(1, 2)
        with self.assertRaises(FrozenInstanceError):
            a.major = 7
        with self.assertRaises(TypeError):
            hash(a)
        self.assertEqual((a.major, a.minor), (1, 2))

    def test_sorted_expected_order(self) -> None:
        data = [ReleaseVersion(2, 0), ReleaseVersion(1, 10),
                ReleaseVersion(1, 2), ReleaseVersion(0, 0)]
        expected = [(0, 0), (1, 2), (1, 10), (2, 0)]
        self.assertEqual([(v.major, v.minor) for v in sorted(data)], expected)
        self.assertEqual((data[0].major, data[0].minor), (2, 0))

    def test_pairwise_laws_and_oracle(self) -> None:
        tuples = [(0, 0), (1, 2), (1, 2), (1, 10), (2, 0), (999, 999)]
        values = [ReleaseVersion(*pair) for pair in tuples]
        for (a, ka), (b, kb) in product(zip(values, tuples), repeat=2):
            with self.subTest(a=ka, b=kb):
                self.assertEqual(a == b, ka == kb)
                self.assertEqual(a != b, ka != kb)
                self.assertEqual(a < b, ka < kb)
                self.assertEqual(a <= b, ka <= kb)
                self.assertEqual(a > b, ka > kb)
                self.assertEqual(a >= b, ka >= kb)
                self.assertEqual(a < b, b > a)
                self.assertEqual(a <= b, b >= a)
                self.assertTrue(a <= b or b <= a)
                self.assertEqual(int(a < b) + int(a == b) + int(a > b), 1)
                if a <= b and b <= a:
                    self.assertEqual(a, b)

    def test_transitivity(self) -> None:
        values = [ReleaseVersion(0, 0), ReleaseVersion(1, 2),
                  ReleaseVersion(1, 10), ReleaseVersion(2, 0)]
        for a, b, c in product(values, repeat=3):
            if a < b and b < c:
                self.assertLess(a, c)
            if a <= b and b <= c:
                self.assertLessEqual(a, c)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected result: ten unit-test methods pass. Their bounded loops exercise 36 pairs and 64 triples in the respective law tests. The counts are test design, not mathematical proof. The oracle compares separately specified tuples, not the implementation's projection; both follow the declared contract. `eq=False` prevents the dataclass from generating equality and leaves the explicitly implemented method in control; because the class defines `__eq__` without a hash, it is unhashable. `total_ordering` does not add a hash. `FrozenInstanceError` is an ordinary assignment guard, not protection against hostile code.

### 8.4 Walkthrough and dry-run

For `a = ReleaseVersion(1, 2)` and `b = ReleaseVersion(1, 10)`:

| Step | State or result |
|---|---|
| 1 | `a` and `b` are separately allocated instances; generated initializer sets scalar fields. |
| 2 | `__post_init__` checks type and bounds for both components. |
| 3 | `a < b` checks the receiver and operand's supported concrete type. |
| 4 | `_key()` creates `(1, 2)` and `(1, 10)` as temporary immutable tuples. |
| 5 | Major components tie; minor components differ, so the primitive returns `True`. |
| 6 | `a <= b`, `b > a` and `b >= a` are derived/related operations consistent with this result. |
| 7 | `a < 5` produces the sentinel; the foreign integer does not support the reflected pair, so the operator raises `TypeError`. |

No external resource is owned. Comparison allocates at most short temporary tuples and performs bounded scalar comparisons; with the declared range these are constant-size operations. Sorting `n` such values follows section 7.3. Object references in a list are not copies of the release values. Do not mutate comparison fields during sorting or comparison.

### 8.5 Guided modifications and independent verification

Keep the passing version and original tests. In a disposable copy make exactly one deliberate defect at a time:

- Reverse the less-than relation.
- Compare minor before major in `_key`.
- Ignore the minor component in equality.
- Return `False` rather than `NotImplemented` from `__lt__` for unsupported operands.
- Accept boolean values via `isinstance(component, int)`.
- Remove the upper-bound check.

Predict the failing test first; run the unchanged suite, record the failing assertion, repair the defect, rerun all tests. Do not accept a test that merely crashes on import as adequate behavioral detection. Add a holdout test of your own for `(998, 999) < (999, 0)` and unsupported reversed `>=` not copied from the implementation. Review the actual code diff. If a checker from M11 is installed, record its version and run e.g. `python -m mypy --strict --python-version 3.13 release_positive.py` on the positive fixture and a separate command on `release_negative.py`; verify diagnostics, do not assume them. Use the project's approved checker configuration where available. The runtime suite remains necessary even if static checking passes.

**Deliverables:** source script, actual unit-test output, pair/triple trace, six defect records, one independently written holdout test, and a short explanation of the receiver policy and why no hash is required. **Acceptance:** all provided tests and holdout tests pass after repair, each deliberate defect detected by relevant evidence, both boundary fields checked, no weakened tests, and the learner can explain the laws and dispatch without AI. Remove only your own temporary copies after preserving evidence.

## 9. Guided lab B — ranking policy without object-wide ordering

**Difficulty:** Intermediate. **Objectives:** Distinguish entity equality from ranking; define mixed-direction keys, ties and stable output; test nonmutation. **Prerequisites:** Sections 2 and 7; M05 sorting, M10 dataclasses. **Tools:** Python 3.13 standard library. **Input contract:** At most 100 synthetic records with unique nonempty job IDs, priority in 0–9 and nonnegative integer arrival sequence; use the given valid fixtures first. Implement runtime validation in the independent extension. **Output:** a new ranked list, not new domain objects. No external I/O or resources.

The application has two policies: a scheduler view (priority descending, arrival ascending, ID ascending) and an audit view (arrival ascending, ID ascending). Job identity in this exercise is a unique ID within the input batch; the example record's generated equality compares all fields, not only ID. Avoid confusing the two notions. A job can be represented by a record without being globally orderable. Reuse the same fixture list for both views.

### 9.1 Implementation and checks — Block 15

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class JobRecord:
    job_id: str
    priority: int
    arrival: int


def schedule_view(records: list[JobRecord]) -> list[JobRecord]:
    return sorted(records, key=lambda j: (-j.priority, j.arrival, j.job_id))


def audit_view(records: list[JobRecord]) -> list[JobRecord]:
    return sorted(records, key=lambda j: (j.arrival, j.job_id))


jobs = [JobRecord("B", 2, 1), JobRecord("A", 2, 1),
        JobRecord("C", 3, 2), JobRecord("D", 2, 0)]
assert [j.job_id for j in schedule_view(jobs)] == ["C", "D", "A", "B"]
assert [j.job_id for j in audit_view(jobs)] == ["D", "A", "B", "C"]
assert [j.job_id for j in jobs] == ["B", "A", "C", "D"]
assert schedule_view([]) == []
assert schedule_view([jobs[0]])[0] is jobs[0]
print("Both views preserve the input list and share its records")
```

Expected output: `Both views preserve the input list and share its records`.

Draw two output lists containing references to the same original records. `schedule_view` and `audit_view` do not create new `JobRecord` instances. This implementation assumes trusted fixtures, not validation of arbitrary records; annotations describe interfaces but do not enforce them. Extend it independently with a boundary function that rejects invalid types, bounds, duplicate IDs and over-limit batches before sorting. Specify `TypeError` for a wrong type, `ValueError` for invalid values, including duplicates. Specify a maximum ID length to make the resource bound explicit. Do not print raw invalid payloads. Test empty, one record, tie on priority/arrival, opposite ranking policies, duplicate IDs and `True` as priority. Assert the original input order and contents remain unchanged on every rejected request. Hint 1: validate the complete batch before producing a report. Hint 2: check exact integer types before numeric range checks. Hint 3: track IDs using a set, not a scan of the output list. For n bounded records with bounded-size IDs, validation is expected linear time under ordinary hash behavior (otherwise include the total length of IDs); sorting is the dominant worst-case comparison cost. The new result list uses linear space. No partial report should be published on invalid input.

**Acceptance:** both views match exact example orders; a new test for each boundary or failure category; no new `__lt__` on `JobRecord`; passing original checks and validation tests; explain why the view keys are independent of record equality. The validation extension is intentionally unsolved.

## 10. Debugging, refactoring and architecture decisions

### 10.1 A systematic investigation

| Symptom | Likely cause | First investigation / correction |
|---|---|---|
| `<` works, `<=` raises `TypeError` | Only primitive less-than defined | Inspect type methods; decide if full total order is appropriate; use decorator or explicit methods. |
| Cross-type comparison silently returns `False` | Unsupported operand treated as a supported false result | Directly inspect method result with `is NotImplemented`; test operator reflection separately. |
| `TypeError` in sorting | Incompatible key types or missing order | Log safe type names, identify a minimal failing pair, validate/normalize keys before sorting. |
| Unexpected base/subclass result | Reflected subclass priority | Trace both methods and receiver types; decide same-type policy or explicit cross-type contract. |
| Equal items compare `<` | Inconsistent field set or comparator defect | Compare independent equality and order oracles; verify trichotomy and laws. |
| Wrong tie order | Key misses tie-breaker or reverses all components | Write the expected tuple for each record and verify stability/precedence. |
| Results change during sorting | Mutable keys, side effects, or nondeterministic values | Use a stable snapshot and pure comparisons; avoid modifying list/records during sort. |
| Generated comparison appears wrong | Existing inherited method retained | Inspect class methods and base classes; reproduce with one pair before redesign. |
| `ValueError` from dataclass ordering | `order=True, eq=False` | Choose coherent generated value equality or another ordering strategy. |
| `TypeError` decorating dataclass | Order methods already declared with `order=True` | Choose generated or custom ordering, not both. |
| Missing metric ranked as best | Invalid float or sentinel mishandled | Reject non-finite data or specify a separate missing-value key and track invalid counts. |

When debugging, capture Python version and minimal synthetic pair, predict the result, compare the operator with raw method calls, and trace supported candidates. Use a debugger or small temporary print statements outside production logic. Add a characterization test for valid existing behavior, add a regression test that fails on the defect, make the smallest change and rerun the entire suite. Never catch a broad exception and return an arbitrary comparison result; distinguish unsupported types, invalid values and unexpected implementation defects. `NotImplemented` is not a way to hide an exception from a supported comparison.

### 10.2 Refactoring a context-dependent order

Suppose a `ModelResult` class defines equality by `run_id`, less-than by latency, and greater-than by accuracy. The class is wrong because the operators do not express inverse relationships, and neither metric alone defines entity equality. Before editing, write tests that express valid business requirements, not tests that preserve incorrect behavior as a new contract. Keep the identity policy if it was agreed, remove the ambiguous global order as an explicit API change (not a behavior-preserving refactor), and provide named views such as `rank_by_latency` and `rank_by_accuracy`. Document callers that relied on old operators, migrate them to keys, and test both new views with ties and invalid inputs. Conversely, replacing six consistent manual methods with a generated set can be a behavior-preserving refactor if independent tests show all supported and unsupported pairs behave identically.

### 10.3 Real engineering contexts

| Discipline | Representative use | Design decision |
|---|---|---|
| Software/backend engineering | Release numbers, bounded domain quantities | Natural order when there is one agreed comparison unit and stable value meaning. |
| Data engineering | Sorting validated rows and reports | Use explicit tuple keys, document null policy and do not conflate grouping equality with ranking. |
| DevOps/SRE/platform | Incident severity and arrival queues | Define priority direction and tie policy; do not compare arbitrary incident objects by address. |
| ML engineering | Model metric reports and evaluation rankings | Account for measurement validity; accuracy/latency trade-offs require policy, not universal object order. |
| MLOps | Model registry release selection | Compare validated version components or use a vetted version library for a richer specification; this lesson's simple pairs are not SemVer or PEP 440. |
| Generative AI / agent engineering | Candidate response ranking and task selection | Use explicit score/priority policy and stable tie-breaks, with human or policy ownership of ranking criteria where needed. |
| AI infrastructure | Batch sizes and resource scheduling | Normalize comparable quantities; separate ranking policies from resource entities; later modules handle concurrent queues. |

No distributed guarantees follow from these in-memory examples. Real schedulers need concurrency control, fairness, durability and possibly deadline or resource constraints; those belong to later system design, concurrency and DSA modules. Python sorting does not solve those policy problems. Do not introduce multiple inheritance, descriptors, metaclasses or custom arithmetic merely to compare two fields.

## 11. Independent programming exercises (no complete solutions)

Use Python 3.13 in your scratch directory with standard library only. Each exercise uses bounded synthetic input (at most 100 records or values). Preserve the original guided files. Start from a blank script, write the contract and expected outcomes before implementation, use explicit exceptions for invalid inputs, and supply tests. Where a static checker is available, separate positive and intentionally invalid fixtures, record its configuration and do not suppress diagnostics without a documented reason. Each exercise has no external resource ownership; clean up only your own scratch artifacts after saving evidence. A complete solution is intentionally withheld until you attempt the exercise.

### E1 — Natural order for a bounded duration value

**Difficulty:** Foundational/intermediate. **Goal:** Convert a domain invariant into a consistent scalar ordering. **Prerequisites:** Sections 3–6 and lab A. Implement a value object `DurationMs` accepting exact integers in `[0, 60000]`. Define value equality and all four order relations for its own type, with `total_ordering` or explicit methods. Ordinary assignment must not change the stored value. Reject unsupported operands with the sentinel, wrong construction type with `TypeError`, invalid range with `ValueError`. Choose and document a hash policy consistent with equality. Keep the unit in the API name; do not compare seconds or raw ints implicitly.

Examples: `DurationMs(0) < DurationMs(1)` true; two 1000 ms values compare equal; 60000 valid; `-1`, `60001`, `True`, `1.0` rejected. Direct method against a foreign value must return `NotImplemented`; `<` and `>=` with a foreign integer must raise. Hint progression: (1) choose one canonical field; (2) write equality and primitive ordering from that field; (3) check all six operations with a pairwise table, then triples. Deliver a class, normal/boundary/invalid/foreign tests and an ADR paragraph on your method choice. Acceptance: exact outputs and explicit law tests, invalid construction and mutation blocked, hash policy tested, independent explanation of time/space cost for bounded integers.

### E2 — Two report policies for synthetic evaluation rows

**Difficulty:** Intermediate. **Goal:** Prefer keys to global ordering. **Prerequisites:** Sections 2, 5 and 7, lab B. Define records with nonempty unique synthetic IDs, integer score in `[0, 10000]` and integer latency in `[0, 100000]` ms. Design a validation boundary; reject duplicate IDs, missing/wrong types, booleans and out-of-range values before producing any view. Return two new lists: highest score then lowest latency then ID, and lowest latency then highest score then ID. No object-wide ordering method is permitted.

Fixture `(id, score, latency)`: `('B', 9200, 80)`, `('A', 9200, 60)`, `('C', 9500, 80)`, `('D', 9200, 60)`. Expected score view `C, A, D, B`; latency view `A, D, C, B`. Empty input yields empty views. Hint progression: (1) draw the key tuples; (2) use a sign change for a numeric descending key or stable passes; (3) compare input IDs before/after a rejected request. Deliver views, validator, tests, expected/actual outputs and complexity note. Acceptance: both exact orders, ties and all invalid cases verified, no partial output or input mutation, clear distinction between equality and ranking.

### E3 — Repair a broken comparison design

**Difficulty:** Advanced within lesson scope. **Goal:** Diagnose laws, not merely sort output. **Prerequisites:** Sections 4–6 and debugging workflow. A class is intended to order version pairs `(major, minor)` lexicographically but its equality compares only `major`, its less-than compares only `minor`, and it returns `False` for unsupported operands. Model this deliberately defective behavior on trusted fixtures, then add tests that detect all three independent defects before repairing it. Valid pairs have components 0–999; apply lab A's type/range policy and exact-type compatibility. Use `(1, 9)`, `(1, 10)`, `(2, 0)`, independently constructed `(1, 9)`, and a foreign value. Expected `(1, 9) < (1, 10) < (2, 0)`, unequal adjacent pairs, equality for duplicate values. Hint progression: (1) draw ordered pairs; (2) choose an oracle independent of methods; (3) compare raw sentinel and operator failure behavior. Deliver before/after code, failing regression evidence, restored test evidence and a focused diff. Acceptance: unchanged tests expose each defect, corrected implementation satisfies all six relations for fixture pairs/triples, no unsupported suppression, and clear explanation of which old behaviors were defects rather than preserved contracts.

### E4 — Choose a total order or a partial order

**Difficulty:** Advanced conceptual/practical. **Goal:** Recognize incomparable states. **Prerequisites:** Section 5 and M10 state modelling. Represent a synthetic permission bundle using an immutable `frozenset` of allowed names `read`, `write`, `execute`. Reject unknown permission names and incorrect collection/element types at a boundary; define and document the accepted raw input shape. Use native subset comparisons or implement a wrapper with explicit partial-order methods consistent with subset semantics. Do not use `total_ordering` for this relation. Then build a separate deterministic display key of your own choosing and document why it does not represent permission dominance. Expected: `{read, write}` and `{read, execute}` are incomparable; `{read}` is a proper subset of both; equal bundles compare equal. Hint progression: (1) draw the subset diagram; (2) write incomparable cases; (3) design the display key separately. Deliver partial-order tests including empty and full sets, invalid input tests, display-order expectations and a comparison of partial-order versus total-order law applicability. Acceptance: incomparable values are not incorrectly treated as equal or greater, subset laws hold on fixtures, display policy is independent, and validation/test evidence is reproducible. Bounded set universe makes all operations tiny here; discuss general costs in terms of permission count instead of claiming fixed time for arbitrary sets.

## 12. Integrated mini-application — release selection and evaluation report

This is a lesson-level practical problem, not the module's later custom-collection project. **Difficulty:** Advanced within current scope. **Purpose:** Combine a natural-order release value with policy-specific sorting without coupling domain objects to reporting. **Prerequisites:** complete both guided labs and at least E1–E3. **Tools:** Python 3.13, dataclasses, unittest; no third-party libraries, network, registry or actual model access. **Constraints:** a single-process in-memory batch of at most 100 synthetic records.

### 12.1 Requirements and interface

Implement a validated release value with bounded exact-integer components as in lab A. Define a `ModelEvaluation` record containing a unique synthetic run ID, a release value, an integer score in basis points, and latency in integer milliseconds. Use a documented exact-type policy for releases and a validation boundary that rejects malformed, duplicate, over-limit or out-of-range records. Scores must be 0–10000 and latency 0–100000. Wrong type → `TypeError`, out-of-range/duplicate/empty ID → `ValueError`. Use nonempty IDs of at most 32 ASCII alphanumeric or hyphen characters. Never silently coerce IDs or numbers. Keep comparison fields stable and no global ordering on evaluation records.

Provide `latest_release(records) -> ReleaseVersion | None` and `evaluation_report(records) -> list[ModelEvaluation]`. The first returns the greatest release value, or `None` for an empty validated batch; the second returns a new list ordered by descending score, ascending latency, descending major/minor release and ascending run ID. Both functions must validate their accepted input or consume an explicitly validated collection. Document which boundary you chose and apply it consistently. A rejected batch must not mutate input, emit a partial report or produce a misleading default.

```text
synthetic records -> validation boundary -> stable domain values
                                          |                 |
                                    natural release       report key
                                    comparison/max       sorted view
                                          |                 |
                                    latest or None       new list
```

### 12.2 Representative input and acceptance

| Run ID | Release | Score (bp) | Latency (ms) |
|---|---|---:|---:|
| R-B | 1.2 | 9500 | 80 |
| R-A | 1.10 | 9500 | 80 |
| R-C | 2.0 | 9200 | 60 |
| R-D | 1.10 | 9500 | 80 |
| R-E | 1.2 | 9500 | 70 |

| ID | Scenario | Expected behavior |
|---|---|---|
| REL-01 | Sample batch | Latest release `(2, 0)` |
| REL-02 | Sample report | IDs `R-E, R-A, R-D, R-B, R-C` |
| REL-03 | Empty batch | Latest `None`, report `[]` |
| REL-04 | One valid run | That release and a one-element report |
| REL-05 | Repeated ID | Reject before producing output, preserve original list |
| REL-06 | Invalid bool, string, negative or over-limit measurement/component | Explicit documented exception |
| REL-07 | 100 vs 101 records | Valid 100-record batch succeeds; 101 rejected |
| REL-08 | Exact tie apart from unique ID | ID determines final order |
| REL-09 | Incompatible release comparison | Raw method declines; ordinary order raises when neither supports it |
| REL-10 | Input references and ordering | Original list unchanged; no unintended copies or mutation |

### 12.3 Implementation plan and evidence

Start by writing the independent acceptance tests with the listed IDs. Model the release class, then implement and test record validation, then add latest selection and report sorting as separate operations. Draw both keys on paper for R-A and R-E. Hint 1: latest selection depends on the release, not the record's metric. Hint 2: for the report, the descending release preference must come after the score and latency keys. Hint 3: use tuple components or stable passes rather than inventing reverse comparison objects. Avoid sharing mutable state across records. Analyze validation (typically `O(n)` expected with set-based duplicate detection), latest selection (`O(n)` comparisons after validation), and sorting (worst-case `O(n log n)` comparisons in the model of section 7.3), with `O(n)` result/storage overhead. Use the bounds to keep the experiment small. No external resource cleanup is needed; save evidence and remove only your own temporary files.

Deliver runnable source and tests, actual command outputs, a one-page requirements/decision note (value class versus report keys, validation boundary and hash policy), one deliberately failed regression test plus repair evidence, and a concise limitation statement (no full version spec, no actual registry, no distributed scheduling). Acceptance requires all ten scenarios, explicit invalid-input handling, and a successful independent code review. The complete implementation is not supplied here. This mini-application prepares comparison and container semantics for the module project but does not implement that project.

## 13. Knowledge assessment (answer before execution)

Do not consult a generated solution for the first attempt. Write predictions and explanations, then verify with a minimal experiment where appropriate.

1. Name the six rich comparison methods and reflected partners. Which identity operators cannot be customized this way?
2. Explain why `a.__lt__(b)` and `a < b` can return different kinds of results.
3. When the right operand is an actual subclass of the left type, which candidate has priority? Does virtual subclassing affect it?
4. What is the difference between `False`, `NotImplemented`, `None` and `NotImplementedError` in a comparison method?
5. What happens if neither operand supports `<`? What about `==` and `!=`?
6. Can `__lt__` alone make `>` work? Does it automatically supply `<=`?
7. Write the total-order laws using `<=` and explain trichotomy for `<`, `==`, `>`.
8. Why does a subset order fail totality? Give two incomparable sets.
9. Why does `float('nan')` violate ordinary ordering laws? Describe one valid missing-value policy.
10. Give a concrete counterexample to transitivity of tolerance-based equality.
11. Which methods does `total_ordering` fill in when `__eq__` and `__lt__` are defined? What does it not generate or guarantee?
12. Why can an existing inherited method defeat the decorator's intended behavior?
13. What happens for `@dataclass(order=True, eq=False)`? What if one of the four order methods already exists?
14. Explain `field(compare=False)` in an ordered dataclass and how it affects equality and default generated hashing.
15. Why does sorting by `(-score, latency, id)` implement mixed directions? What does `reverse=True` reverse?
16. Does having the same key imply that two records are equal? How does stability handle ties?
17. How many times is a supplied sort key called per input record? Distinguish comparison cost from key cost and new-list storage.
18. Explain why a comparison should not query a remote model, mutate records or normalize an expensive value repeatedly.
19. What does a passing finite law test establish, and what does it not prove?
20. Choose an ordering strategy for a release value, a model-result dashboard and a permission set. Defend each choice.

## 14. Mastery gate, reproducibility and evidence

This lesson is complete for you only after you can independently implement, test and explain the contracts. A lesson-level gate below is a study criterion, not a substitute for the module gate or stage's approved shared standards. Do not advance on the basis of a self-reported percentage alone.

| Gate ID | Required evidence | Passing condition |
|---|---|---|
| G1 | Admission diagnostic and written assessment | Correctly explain all critical dispatch, sentinel, law, key and decorator questions; remediate every misconception. |
| G2 | Guided lab A | All ten original unit tests and independent holdout tests pass; trace at least one supported, one unsupported and one subclass pair. |
| G3 | Defect verification | Six targeted defects individually detected; original tests retained and repaired suite rerun. |
| G4 | Lab B and independent E1–E4 | Implement and pass their stated normal, boundary, invalid, tie/incomparability and failure cases; no solution copying. |
| G5 | Mini-application | Demonstrate REL-01 through REL-10 with actual evidence and a documented boundary and ordering policy. |
| G6 | Design defense without AI | From a blank file, implement a small valid ordered value, choose a sort key for a different contextual policy, then debug a deliberately broken comparison and explain all changes. |
| G7 | Reproducibility and safety | Record versions, inputs, commands and actual outputs; distinguish expected results, executed tests, checker evidence and limitations; no secrets or uncontrolled workloads. |

Failing a critical criterion blocks lesson mastery. Repair the smallest failed skill, add a regression test and rerun the affected work plus its full suite. For type checking, record actual checker name/version/configuration and results if available; otherwise record it as unverified and do not substitute a runtime test for a checker run. Likewise do not present estimated timing as measured timing.

### 14.1 Evidence record to fill after your work

```text
Lesson: 13.03
Date / environment / interpreter / Python version:
Actual scratch script names and commands:
Dependencies (stdlib only; optional checker version/config):
Input fixtures and independently predicted outputs:
Actual output / tests passed or failed / exit status:
Counterexample to a proposed ordering:
Defect introduced / expected failure / observed failure / repair / rerun:
Holdout test written independently:
Positive and negative static checks (or unverified reason):
Complexity assumptions and optional measured performance (or not measured):
Design decision: natural order vs explicit keys vs partial order:
Security / validation / resource limits and cleanup:
AI assistance used and independently verified changes:
Remaining gaps, remediation and mastery status:
```

### 14.2 AI-assisted coding verification

First write the contract, fixtures and acceptance oracle independently. If using an AI assistant for review, provide only synthetic data and ask it to identify inconsistencies, not to rewrite your tests to match its implementation. Inspect every diff, check unsupported comparison dispatch in both directions and confirm the equality fields agree with ordering. Reject advice to replace `NotImplemented` with `False`, silence exceptions, remove validation, weaken fixture diversity or delete failing tests. Use unchanged tests and independent holdout examples to detect such changes. Never execute untrusted scripts or install suggested packages merely because they appear in generated code. Finish by explaining the corrected behavior without consulting the assistant.

## 15. Summary and next lesson

A comparison is a semantic contract. Python dispatches rich comparisons through type-level methods, may try a reflected candidate, and treats the sentinel differently from false. A total order must obey the laws on the supported domain; a partial order does not require every pair to be comparable. `total_ordering` reduces boilerplate but cannot repair bad semantics, and dataclass ordering couples comparison to field configuration. Prefer explicit stable keys for contextual rankings. Validate values before using them in ordering, especially incompatible units and non-finite measurements. Test the laws as well as individual results and keep performance claims bounded by evidence.

The next scheduled topic, after applicable prerequisites and completion requirements, is `../SC02-Container-Numeric-and-Callable-Protocols/04-container-protocols-getitem-len-iter-and-contains.md`. It builds on these object contracts to make custom containers support Python indexing, length, iteration and membership. The later project `../Projects/01-custom-collection-and-equality-contract.md` will integrate appropriate container and equality behavior; do not implement it prematurely. Keep the learning order and original filenames intact.
