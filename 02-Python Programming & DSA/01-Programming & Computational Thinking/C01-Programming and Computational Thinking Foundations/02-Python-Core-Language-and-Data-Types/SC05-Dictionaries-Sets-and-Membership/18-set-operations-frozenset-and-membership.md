# 18 — Set Operations, `frozenset` and Membership

**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC05-Dictionaries-Sets-and-Membership  
**Level:** Beginner → intermediate foundation  
**Reference language:** Python 3.12; built-ins only for implementation  
**Suggested study time:** 4–6 hours, including independent practice; advance according to demonstrated mastery.

## 1. Purpose and learning objectives

File 17 taught how a single set represents distinct members, supports membership tests and can be mutated. This lesson answers a different question: how do we reason about the relationship between two or more collections of distinct values?

Imagine a data pipeline expects the fields `order_id`, `amount` and `currency`. An incoming record contains `order_id`, `amount` and `debug`. What is missing? What is unexpected? Which required fields are present? These are three different questions, and Python can express each directly using sets.

The goal is not merely to memorize operators. You should be able to translate a requirement into a membership predicate, calculate its expected result, choose an appropriate collection, implement it, and independently verify the result.

By the end you should be able to:

- Explain union, intersection, difference and symmetric difference using membership conditions.
- Calculate overlap, additions, removals and common or exclusive elements.
- Distinguish equality, subset, proper subset, superset, proper superset and disjointness.
- Select named methods or operators according to the operand contract.
- Distinguish non-mutating operations from in-place changes, including their return values and aliasing effects.
- Create and use `frozenset` as an immutable membership collection, a dictionary key and an element of another set.
- Explain membership across built-in strings, sequences, dictionaries and sets without confusing a member with a subset.
- Specify, trace, implement, test and defend schema checks, feature comparisons and bounded permission-set checks.
- Explain elementary time and space trade-offs without treating hash-table estimates as Python language guarantees.

### 1.1 Prerequisites and readiness diagnostic

Review Module 01's input–process–output (IPO), decomposition, predicates, preconditions, postconditions and state tracing. Review Files 09–10 (strings), 11–14 (sequences), 15–16 (mapping keys and mutation), and especially File 17 (sets, uniqueness, equality, hashability and unordered traversal). Earlier Computer Fundamentals topics explain that collections occupy memory and execute through a language runtime; no CPU-level implementation is required here.

Before using the interpreter, answer these questions:

1. What distinct members does `set([3, 1, 3])` contain? Is their printed order guaranteed?
2. What is the difference between `set()` and `{}`?
3. Can `['read']` be an element of a set? Can `('read',)`?
4. Does `'amount' in {'amount': 0}` test the key or the value?
5. If two names refer to the same mutable set, what happens when one name is used to call `add()`?

Answers: (1) 1 and 3, with no ordering contract; (2) empty set versus empty dictionary; (3) no for the list, yes for this tuple; (4) the key; (5) the change is visible through both names. If any answer is unclear, revisit File 17 or the preceding dictionary lesson.

### 1.2 Study and execution environment

Use a local Python interpreter in a disposable learning directory. Run `python --version` (or `python3 --version`, or `py -3.12 --version` on Windows if available) and record the actual result. Use the same interpreter throughout. Save one example at a time in a new `.py` file and run it with that interpreter. No package installation, administrator access, cloud account, network call, secret or paid service is required.

All code blocks marked `python` are standalone scripts. Predict their outcomes first. Assertions express expected results for the exercises; run without `-O` so assertions are enabled. Assertions are not production input-validation controls. Explicitly marked intentional failures are separate scripts and should stop with the indicated exception. The `text` blocks are diagrams, expected output or pseudocode, not Python. The short `if` and `for` previews are used only to connect membership to real requirements; their full treatment belongs to Module 03.

Use synthetic data only; limit independent experiments to 10,000 short elements or fewer. Stop if resource use is unexpectedly high. The examples have no external side effects; remove only your own temporary practice files when finished. Do not connect the permission examples to a real identity system.

## 2. Mathematical sets as a problem-solving model

A set describes membership rather than positions, frequency or associations. For two sets A and B, a candidate x belongs to neither, just A, both, or just B. This partition is enough to derive every binary set operation.

```text
               A                     B
         +-------------+-------------+-------------+
         | A only      | Both A,B    | B only      |
         | {1, 2}      | {3}         | {4, 5}      |
         +-------------+-------------+-------------+
         Outside both: e.g. 6

A = {1, 2, 3}; B = {3, 4, 5}
```

This is a membership-region diagram, not a depiction of memory layout or iteration order.

| In A? | In B? | Union | Intersection | A minus B | Symmetric difference |
|---|---|---|---|---|---|
| No | No | No | No | No | No |
| Yes | No | Yes | No | Yes | Yes |
| No | Yes | Yes | No | No | Yes |
| Yes | Yes | Yes | Yes | No | No |

The terms correspond to everyday requirements:

- **Union:** include candidates present in either collection, including those in both.
- **Intersection:** include candidates satisfying both membership conditions.
- **Difference:** keep candidates from the left collection that are not in the right.
- **Symmetric difference:** keep candidates found in exactly one of the two collections.

The word *either* is sometimes ambiguous in natural language. Clarify whether overlap is included. An inclusive OR corresponds to union; an exclusive OR for two membership conditions corresponds to symmetric difference.

### 2.1 One worked example

Predict the contents of each result before running:

```python
A = {1, 2, 3}
B = {3, 4, 5}
assert A | B == {1, 2, 3, 4, 5}
assert A & B == {3}
assert A - B == {1, 2}
assert B - A == {4, 5}
assert A ^ B == {1, 2, 4, 5}
assert A == {1, 2, 3}
assert B == {3, 4, 5}
print('All five results verified')
```

Expected output: `All five results verified`. The final two assertions establish that neither input changed. Compare sets using equality, not their printed representations.

### 2.2 From logic to executable operations

```python
A = {1, 2, 3}
B = {3, 4, 5}
for x in range(1, 7):
    assert (x in (A | B)) == ((x in A) or (x in B))
    assert (x in (A & B)) == ((x in A) and (x in B))
    assert (x in (A - B)) == ((x in A) and (x not in B))
    assert (x in (A ^ B)) == ((x in A) != (x in B))
print('Membership truth table verified')
```

This checks six candidates, including one absent from both sets. It is a finite demonstration, not a proof for arbitrary objects. The Boolean equivalences express the intended mathematical definitions for well-behaved equality and hashing. In real code compute reusable result sets once rather than rebuilding them inside every iteration as this small truth-table demonstration does.

## 3. Union: combine distinct members

### 3.1 Syntax and purpose

Use `A | B` or `A.union(B)` when you need the combined membership of two collections. A common requirement is a report of every distinct model identifier observed in two time windows.

```python
morning = {'model-a', 'model-b'}
evening = {'model-b', 'model-c'}
combined = morning | evening
assert combined == {'model-a', 'model-b', 'model-c'}
assert len(combined) == 3
assert morning.union(evening) == combined
print(sorted(combined))
```

Expected: `['model-a', 'model-b', 'model-c']`. Sorting is a presentation choice for these comparable strings. The set itself is unordered. There were four occurrences across the two inputs but only three unique models. If occurrence counts matter, retain the original records or a mapping of counts.

### 3.2 Multiple sources and empty inputs

```python
A = {'cpu', 'ram'}
B = {'ram', 'disk'}
C = {'gpu', 'cpu'}
assert A.union(B, C) == {'cpu', 'ram', 'disk', 'gpu'}
assert (A | B) | C == A | (B | C)
assert A | set() == A
assert A | A == A
assert set().union() == set()
```

Union is commutative (switching the two operands preserves membership), associative (grouping does not alter the resulting members), and idempotent (combining a set with itself has no membership effect). Empty sets add no members. These are statements about set contents, not about object identity or result type when mixing `set` and `frozenset`.

### 3.3 When not to use union

Union does not add numeric values, concatenate sequences, merge mapping values or preserve the order of arrival. If a customer appears in both time windows and you need the number of visits, union alone loses that information. If the requirement is all distinct identifiers, union is appropriate.

## 4. Intersection: find shared members

### 4.1 Compare supported features

```python
requested = {'age', 'income', 'region'}
available = {'age', 'region', 'account_age'}
common = requested & available
assert common == {'age', 'region'}
assert requested.intersection(available) == common
print(sorted(common))
```

Expected: `['age', 'region']`. Intersection can reveal matching feature names, but it cannot prove that their types, units, timestamps or meanings agree. Those are independent data-contract checks.

### 4.2 Multiple sets and boundary cases

```python
A = {1, 2, 3}
B = {2, 3, 4}
C = {3, 4, 5}
assert A.intersection(B, C) == {3}
assert A & B == B & A
assert (A & B) & C == A & (B & C)
assert A & A == A
assert A & set() == set()
assert A & {10} == set()
```

Intersection over three sets requires membership in all three, not just at least two. An empty operand produces an empty intersection. Do not confuse an empty overlap with invalid input: an empty overlap may be a perfectly legitimate outcome.

### 4.3 Overlap count versus overlap ratio

The number of shared distinct values is `len(A & B)`. Sometimes a normalized overlap measure is useful. One such measure, Jaccard similarity, divides the shared cardinality by the combined cardinality. Define an explicit rule when both sets are empty, because a zero denominator makes the raw formula undefined. Here the teaching contract defines empty-versus-empty similarity as 1.0.

```python
A = {'a', 'b', 'c'}
B = {'b', 'c', 'd'}
common = A & B
combined = A | B
if len(combined) == 0:
    similarity = 1.0
else:
    similarity = len(common) / len(combined)
assert similarity == 0.5
```

The ratio compares membership only. It is not a measure of model accuracy, feature importance, frequency or semantic similarity. The empty-case convention is a design choice, not a universal standard. Modify the inputs to two empty sets and predict the result before running.

## 5. Difference: identify missing, removed or unauthorized members

### 5.1 Operand direction matters

For `A - B`, start with A and remove any members also present in B. Reversing operands changes the question. Naming the sets by role helps prevent defects.

```python
required = {'order_id', 'amount', 'currency'}
present = {'order_id', 'amount', 'debug'}
missing = required - present
unexpected = present - required
assert missing == {'currency'}
assert unexpected == {'debug'}
assert required.difference(present) == missing
assert present.difference(required) == unexpected
```

A missing field is not the same thing as an unexpected field. Combining the two into an undifferentiated error can make remediation difficult.

### 5.2 Required versus allowed fields

If some fields are optional, use a separate allowed set. For example, `note` may be permitted without being required. Compute unexpected fields against the allowed collection, not against the required collection.

```python
required = {'id', 'amount'}
allowed = {'id', 'amount', 'note'}
present = {'id', 'amount', 'note'}
assert required <= allowed
assert required - present == set()
assert present - allowed == set()
assert present - required == {'note'}  # Not an error here.
```

### 5.3 Direction, chained subtraction and grouping

```python
A = {1, 2, 3, 4}
B = {2, 3}
C = {3, 4}
assert A.difference(B, C) == {1}
assert (A - B) - C == {1}
assert A - (B - C) == {1, 3, 4}
assert A - set() == A
assert set() - A == set()
assert A - A == set()
```

Difference is not commutative or associative in general. Multiple arguments to `difference` remove members occurring in any supplied collection. Parentheses make intent visible. Do not interpret `A - B` as a count difference or a negative set of elements outside A. A mathematical complement requires an explicitly chosen universe U; use `U - A` only when U is defined by the problem.

## 6. Symmetric difference: identify changed membership

```python
previous = {'feature-a', 'feature-b', 'feature-c'}
current = {'feature-b', 'feature-c', 'feature-d'}
changed = previous ^ current
added = current - previous
removed = previous - current
assert changed == {'feature-a', 'feature-d'}
assert added == {'feature-d'}
assert removed == {'feature-a'}
assert previous.symmetric_difference(current) == changed
assert changed == added | removed
```

This is useful when comparing configuration versions, supported model lists and data schemas. The symmetric difference tells you *what* changed in membership, not *which direction* it changed. Preserve `added` and `removed` separately when the direction matters.

```python
A = {1, 2}
B = {2, 3}
C = {3, 4}
assert A ^ B == B ^ A
assert A ^ A == set()
assert A ^ set() == A
assert (A ^ B) ^ C == {1, 4}
assert ({1} ^ {1}) ^ {1} == {1}
```

For more than two sets, chained symmetric difference keeps members present in an odd number of operands. It does **not** mean present in exactly one operand when three or more are involved. If that is the requirement, count membership per source instead. The named `symmetric_difference()` method accepts one other iterable, unlike multi-argument `union`, `intersection` and `difference`.

## 7. Set relationships: compare whole collections

Relationships return Boolean answers rather than a resulting set. For ordinary well-behaved members, A is a subset of B precisely when every member of A is also in B. A proper subset additionally requires that A and B differ.

| Requirement | Operator | Method or equivalent |
|---|---|---|
| Same members | `A == B` | `A <= B and B <= A` |
| Different members | `A != B` | `not (A == B)` |
| Subset (equality allowed) | `A <= B` | `A.issubset(B)` |
| Proper subset | `A < B` | `A <= B and A != B` |
| Superset (equality allowed) | `A >= B` | `A.issuperset(B)` |
| Proper superset | `A > B` | `A >= B and A != B` |
| No shared members | — | `A.isdisjoint(B)` |

### 7.1 Subset and proper subset

```python
requested = {'read'}
granted = {'read', 'write'}
assert requested <= granted
assert requested < granted
assert requested.issubset(granted)
assert granted >= requested
assert granted > requested
assert granted.issuperset(requested)
assert granted <= granted
assert not (granted < granted)
```

The inclusive comparison permits equal sets. Use `<=` when a requirement is satisfied by having exactly the required elements. Accidentally using `<` rejects that valid boundary case.

### 7.2 Empty sets and incomparable sets

```python
empty = set()
A = {'read', 'write'}
B = {'read', 'delete'}
assert empty <= A
assert empty < A
assert empty <= empty
assert not (empty < empty)
assert A != B
assert not (A <= B)
assert not (B <= A)
assert not (A < B)
assert not (A > B)
```

The empty set is a subset of every set because it has no counterexample member. That does not mean an empty request should authorize a real action. An application may explicitly reject empty requests. Sets define a **partial order**, not a general sorting order: two different sets may be incomparable by containment. Do not use set comparisons to sort by size. Use `len` or an explicit ordered key if that is what the requirement says.

### 7.3 Disjointness

```python
training = {'id-01', 'id-02'}
evaluation = {'id-03'}
contaminated = {'id-02', 'id-04'}
assert training.isdisjoint(evaluation)
assert not training.isdisjoint(contaminated)
assert training.isdisjoint(set())
assert set().isdisjoint(set())
assert training.isdisjoint(evaluation) == (len(training & evaluation) == 0)
```

Use `isdisjoint` when only a Boolean is needed; use intersection when you must report the shared members. In this toy ML example exact identifier overlap is one possible leakage signal. Absence of ID overlap does not rule out related records, copied content, target leakage or time leakage.

### 7.4 A useful requirement-to-expression map

| Question | Expression |
|---|---|
| Is one candidate present? | `candidate in available` |
| Are all required members present? | `required <= available` |
| Which required members are absent? | `required - available` |
| Is at least one forbidden member present? | `not available.isdisjoint(forbidden)` |
| Which forbidden members are present? | `available & forbidden` |
| Are two membership collections identical? | `A == B` |
| Are there any differences in membership? | `A != B` |

Do not replace subset tests with `len(A) <= len(B)`: sizes alone cannot establish containment.

```python
required = {'read'}
granted = {'write', 'delete'}
assert len(required) <= len(granted)
assert not required <= granted
```

## 8. Operators, methods and operand contracts

The symbolic forms of the four algebra operations expect sets (`set` or `frozenset`, for the built-in types). Their named methods accept other iterables, such as a list, tuple, string or dictionary (iterated as keys). An iterable yields elements one at a time; File 17 introduced this idea. An accepted iterable is not necessarily suitable for the domain.

```python
A = {'read', 'write'}
assert A.union(['write', 'delete']) == {'read', 'write', 'delete'}
assert A.intersection(('read', 'delete')) == {'read'}
assert A.difference(['write']) == {'read'}
assert A.symmetric_difference(['write', 'delete']) == {'read', 'delete'}
assert A.issuperset(['read', 'read'])
assert A.isdisjoint(['delete'])
```

Intentional failure — `TypeError`:

```python
{'read'} | ['write']  # EXPECT: TypeError
```

The corrected version is either `{'read'}.union(['write'])` or `{'read'} | set(['write'])`. Select the form that communicates the input contract; avoid converting unvalidated input silently.

### 8.1 Strings are iterable, not one-element collections

```python
A = {'read'}
assert A.union('write') == {'read', 'w', 'r', 'i', 't', 'e'}
assert A.union(['write']) == {'read', 'write'}
assert A | {'write'} == {'read', 'write'}
```

The first expression succeeds in Python but violates a typical permission-name contract. A successful operation is not evidence that the program did what the requirement intended. Validate the outer data shape when a whole string would be invalid.

### 8.2 Dictionaries iterate keys by default

```python
record = {'id': 'O-1', 'amount': 0}
required = {'id', 'amount'}
assert required.issubset(record)
assert required - set(record) == set()
assert 'O-1' not in record
assert 'O-1' in record.values()
```

Explicit `set(record)` makes the field-name transformation visible. A dictionary also has set-like key views and, when entries support the relevant operations, item views; those were introduced in File 16. Here we use explicit sets to make operand types unambiguous.

### 8.3 Comparison behavior with non-set types

```python
A = {1, 2}
assert A != [1, 2]
assert A.issubset([1, 2])
assert A <= set([1, 2])
```

Intentional failure — `TypeError`:

```python
{1, 2} <= [1, 2]  # EXPECT: TypeError
```

Do not infer that because equality works with an object, ordering comparisons or algebra operations must also work with it.

### 8.4 Operator precedence and explicit grouping

For the bitwise symbols reused by sets, subtraction binds more tightly than `&`, which binds more tightly than `^`, then `|`. Parentheses are preferable when different operations are combined. The operators perform different operations on integers; their meaning depends on operand types.

```python
A = {1, 2}
B = {2, 3}
C = {2}
assert A | B & C == {1, 2}
assert (A | B) & C == {2}
assert A - B & C == set()
assert A - (B & C) == {1}
```

The first result follows `A | (B & C)`. The third follows `(A - B) & C`. Make grouping explicit rather than relying on a reader remembering precedence. `and` and `or` are Boolean-context operators, not replacements for `&` and `|`.

```python
A = {1, 2}
B = {2, 3}
assert (A and B) == B
assert (A or B) == A
assert A & B == {2}
assert A | B == {1, 2, 3}
```

Full Boolean evaluation and short-circuiting are covered in Module 03.

## 9. Mutation and non-mutating operations

A non-mutating operation leaves the operand contents unchanged. A mutable set supports update methods that change its own membership. Choose deliberately: a calculation should not accidentally modify an authoritative input.

| Calculate without modifying inputs | Mutate a mutable set A | Method return |
|---|---|---|
| `A.union(B)` / `A \| B` | `A.update(B)` / `A \|= B` | `None` for method |
| `A.intersection(B)` / `A & B` | `A.intersection_update(B)` / `A &= B` | `None` for method |
| `A.difference(B)` / `A - B` | `A.difference_update(B)` / `A -= B` | `None` for method |
| `A.symmetric_difference(B)` / `A ^ B` | `A.symmetric_difference_update(B)` / `A ^= B` | `None` for method |

The augmented forms are assignment statements, not methods returning values. The update methods take iterables; augmented operators on built-in set objects require appropriate set operands in the ordinary set-to-set case. The non-mutating algebra operations on ordinary mutable sets produce result sets; do not depend on new identity for all immutable operations.

```python
A = {1, 2}
B = {2, 3}
result = A | B
result.add(4)
assert A == {1, 2}
assert B == {2, 3}
assert result == {1, 2, 3, 4}
```

```python
A = {1, 2}
B = {2, 3}
alias = A
returned = A.update(B)
assert returned is None
assert alias == {1, 2, 3}
assert B == {2, 3}
```

```python
A = {1, 2, 3}
assert A.intersection_update([2, 3, 4]) is None
assert A == {2, 3}
assert A.difference_update([3]) is None
assert A == {2}
assert A.symmetric_difference_update([2, 4]) is None
assert A == {4}
```

```python
A = {1, 2, 3}
alias = A
A &= {2, 3, 4}
assert alias == {2, 3}
A -= {3}
A ^= {2, 4}
A |= {5}
assert alias == {4, 5}
```

### 9.1 Rebinding versus mutation

```python
A = {'a'}
alias = A
A = A | {'b'}
assert A == {'a', 'b'}
assert alias == {'a'}
```

The name A now refers to the result, while `alias` still refers to the original. Contrast this with `A |= {'b'}` on a mutable set. File 20 will formalize mutation versus rebinding.

### 9.2 The in-place assignment mistake

```python
allowed = {'read', 'write'}
returned = allowed.difference_update({'write'})
assert returned is None
assert allowed == {'read'}
```

If you write `allowed = allowed.difference_update(...)`, the operation mutates the original and then binds the name to `None`. Keep mutation and assignment separate.

### 9.3 Failure does not imply rollback

An update over a malformed iterable can fail after some changes. Do not assume mutation is transactional. This is one reason to validate and construct a separate candidate before committing a new configuration. File 17 already demonstrated partial mutation; here use a non-mutating transformation for a candidate.

```python
approved = {'read', 'write'}
revoked = ['write']
validated_revoked = set(revoked)
candidate = approved - validated_revoked
assert approved == {'read', 'write'}
assert candidate == {'read'}
```

This simple calculation is not a real authorization or concurrency transaction. In a production system, validation, authority, version checks and persistence must be coordinated separately. Do not mutate while iterating over the same set; use the set operations to compute the desired membership.

## 10. `frozenset`: immutable membership collections

### 10.1 Why a second set type exists

A regular set can change after creation. That is useful during accumulation, but it cannot be used as an ordinary dictionary key or set member because it is unhashable. A `frozenset` represents fixed membership and supports hashing. Its members themselves must meet the hashability contract. As with ordinary sets, it has no positional or insertion-order contract.

```python
empty = frozenset()
features = frozenset(['age', 'income', 'age'])
assert len(empty) == 0
assert features == {'age', 'income'}
assert 'age' in features
assert type(features) is frozenset
```

There is no dedicated frozen-set literal. Use `frozenset(iterable)` or `frozenset()`.

Intentional failure — `AttributeError` (no `add` method):

```python
frozen = frozenset({'read'})
frozen.add('write')  # EXPECT: AttributeError
```

Intentional failure — `TypeError` (unhashable list element):

```python
frozenset([['age'], ['income']])  # EXPECT: TypeError
```

Immutability fixes membership, not every possible internal state of arbitrary custom objects. For this lesson use strings, integers and other well-behaved built-in hashable elements. The detailed object model comes in File 21.

### 10.2 Freezing a mutable collection is a membership snapshot

```python
working = {'read'}
snapshot = frozenset(working)
working.add('write')
assert snapshot == {'read'}
assert working == {'read', 'write'}
restored = set(snapshot)
restored.add('delete')
assert snapshot == {'read'}
```

The snapshot preserves membership at conversion time. It is not a deep copy of arbitrary nested objects, a tamper-proof record, a persistent audit log or a guarantee that an authorization is still current.

### 10.3 Non-mutating operations and result type

For binary set operations mixing the two built-in set types, the type of the left operand determines the result type. Compare the following results:

```python
A = {'a', 'b'}
F = frozenset({'b', 'c'})
assert type(A | F) is set
assert type(F | A) is frozenset
assert type(A & F) is set
assert type(F & A) is frozenset
assert type(F - A) is frozenset
assert type(F ^ A) is frozenset
assert (A | F) == (F | A)
assert type(F.union(['d'])) is frozenset
```

The mathematical union is commutative in contents; the result's Python type need not be commutative. An immutable object can still participate in an augmented assignment because the name can be rebound to a different immutable result.

```python
F = frozenset({'read'})
previous = F
F |= {'write'}
assert type(F) is frozenset
assert F == {'read', 'write'}
assert previous == {'read'}
```

### 10.4 Dictionary keys representing unordered combinations

Consider a toy registry of approved feature combinations. A combination is identified by *which* names it contains, not their order or repetition. `frozenset` models that identity.

```python
registry = {
    frozenset(['age', 'income']): 'model-01',
    frozenset(['age', 'region']): 'model-02',
}
query = frozenset(['income', 'age', 'age'])
assert registry[query] == 'model-01'
assert registry.get(frozenset(['income'])) is None
assert len(registry) == 2
```

Equivalent frozen sets compare equal and have equal hashes, enabling dictionary lookup without sorting the feature names.

```python
F1 = frozenset(['a', 'b'])
F2 = frozenset(['b', 'a', 'a'])
assert F1 == F2
assert hash(F1) == hash(F2)
assert {F1: 'known'}[F2] == 'known'
```

Hash values are not guaranteed unique, stable across interpreter runs, or suitable as persistent IDs. Do not store `hash(frozenset(...))` as a durable model identifier or cryptographic integrity check. Keep the actual membership key in memory or design an explicit canonical representation for persistence. If feature order controls tensor columns or repeated values matter, a frozen set is the wrong key. Use an ordered schema and include other identity components such as preprocessing/model version where needed.

Intentional failure — `TypeError` (mutable set as dictionary key):

```python
registry = {{'a', 'b'}: 'model-01'}  # EXPECT: TypeError
```

### 10.5 Sets of sets

```python
supported = {
    frozenset({'cpu', 'ram'}),
    frozenset({'gpu', 'ram'}),
}
assert frozenset({'ram', 'cpu'}) in supported
assert frozenset({'cpu'}) not in supported
assert len(supported) == 2
```

Intentional failure — `TypeError` (mutable set as an element):

```python
invalid = {{'cpu', 'ram'}}  # EXPECT: TypeError
```

A subtle built-in convenience: set membership, `remove` and `discard` accept an ordinary set candidate and can compare it to an equivalent frozen-set member. This does **not** make mutable sets hashable, or permit their insertion as elements or use as dictionary keys. Prefer explicitly freezing the candidate in ordinary application code to make the intended key type clear.

```python
outer = {frozenset({'a', 'b'})}
assert {'b', 'a'} in outer
outer.discard({'a', 'b'})
assert outer == set()
```

Intentional failure — `TypeError` (dictionary lookup is not that special membership operation):

```python
registry = {frozenset({'a'}): 'known'}
registry[{'a'}]  # EXPECT: TypeError
```

## 11. Membership across collection types

`in` asks a question about the right-hand object. Its meaning is not identical for every collection. `not in` reverses the membership result when the operation succeeds.

| Right-hand object | Meaning of membership | Common trap |
|---|---|---|
| String | Substring | Mistaking substring for exact category |
| List or tuple | Matching element | Mistaking a subsequence for one element |
| Dictionary | Matching key | Mistaking key presence for value presence |
| Dictionary values view | Matching value | Assuming key lookup performance |
| `set` or `frozenset` | Matching member | Mistaking membership for subset containment |

```python
assert 'read' in 'bread'
assert 'read' not in {'bread'}
assert 're' not in ['read', 'write']
assert ['read'] in [['read'], ['write']]
assert 'amount' in {'amount': 0}
assert 0 not in {'amount': 0}
assert 0 in {'amount': 0}.values()
assert 'read' in frozenset({'read', 'write'})
```

### 11.1 Membership versus containment

```python
allowed = {'read', 'write'}
requested = {'read'}
assert requested <= allowed
assert 'read' in allowed
assert requested not in allowed
```

In the last expression the candidate is a set, and the outer collection contains only strings. It is not a test that every candidate member exists. The result would be different for an outer set containing an equal frozen set. Use `<=` or `issubset` for the all-members requirement.

Intentional failure — `TypeError` for an ordinary list candidate in a built-in set:

```python
['read'] in {'read', 'write'}  # EXPECT: TypeError
```

Validate untrusted primitive inputs before membership checks. A malformed candidate should not crash the validator or be silently normalized into an authorized value. File 17 covered the difference between exact and normalized labels; reuse the domain's explicit policy.

### 11.2 Equality and type are part of the domain contract

```python
assert True in {1}
assert 1.0 in {1}
assert len({True, 1, 1.0}) == 1
assert '1' not in {1}
```

Python's equality and compatible hashing explain these results. A domain may require exact integers, excluding booleans, or exact strings, excluding numeric values. In that case test the type before membership; do not rely on set membership alone for type validation.

## 12. Correctness reasoning and mathematical checks

For finite sets whose members have consistent equality and hashing, several identities provide useful independent checks:

- `A | B` is the disjoint union of `A - B`, `A & B` and `B - A`.
- `A ^ B` equals `(A - B) | (B - A)`.
- `len(A | B) = len(A) + len(B) - len(A & B)`.
- `len(A ^ B) = len(A | B) - len(A & B)`.
- `A <= B` is equivalent to `A - B` being empty.
- `A.isdisjoint(B)` is equivalent to `A & B` being empty.

In the formulas, `=` denotes mathematical equality; use `==` for Python comparisons. Cardinality is the number of distinct members, not occurrence count. The identities follow by dividing the union into three mutually exclusive membership regions. An element in the overlap would otherwise be counted twice when adding the sizes.

```python
A = {1, 2, 3}
B = {3, 4, 5}
left_only = A - B
both = A & B
right_only = B - A
assert left_only.isdisjoint(both)
assert right_only.isdisjoint(both)
assert left_only.isdisjoint(right_only)
assert (left_only | both | right_only) == A | B
assert len(A | B) == len(A) + len(B) - len(both)
assert len(A ^ B) == len(A | B) - len(both)
```

Checks based on identities are useful alongside hand-calculated test oracles. They cannot replace tests of the business requirement: a program using the wrong input set might still obey every set identity. Test the choice of operands and the interpretation of output independently.

## 13. Guided lab A — Validate record field membership

### 13.1 Problem, requirements and contract

A synthetic data ingestion program expects a dictionary record with required fields `order_id`, `amount`, `currency`. It allows one optional field, `note`. Produce a schema-membership report. Reject a record if required fields are absent or unexpected fields are present. Also reject an invalid outer type or field name rather than attempting to sort mixed types or treating a string as a record.

This is a **field-presence validator only**. It does not validate field values, currency codes, numeric ranges, duplicate JSON keys before parsing, data provenance or business correctness. For instance, `amount=None` still has a present key. A downstream value validator must decide whether it is legal. Do not use this lab with real orders.

Input: an exact built-in dictionary with nonempty built-in string keys (case-sensitive; no trimming), using a fixed synthetic schema. Reject other types and any empty-string or non-string field name. For this exercise whitespace-only field names are nonempty but unexpected, not malformed. Output: a dictionary with `status` and three set-type collections (`missing`, `unexpected`, `matched_required`; either `set` or `frozenset`) when input shape is valid; otherwise a dictionary with only `status` and `reason`. No input mutation.

Preconditions: `required <= allowed`; finite input and trusted fixed field definitions. A schema configuration that violates the precondition is a developer error; do not silently proceed. Assertions in the worked script check the fixed teaching configuration, not user-controlled validation.

### 13.2 Decomposition and pseudocode

```text
INPUT record, required, allowed
CHECK required is a subset of allowed (fixed schema invariant)
IF record is not a dictionary: reject INVALID_RECORD_TYPE
FOR each key in record:
    IF key is not a nonempty string: reject INVALID_FIELD_NAME
IF input shape is valid:
    present = set of keys
    missing = required minus present
    unexpected = present minus allowed
    matched_required = required intersect present
    status = ACCEPT if missing and unexpected are both empty, else REJECT
OUTPUT report
```

```text
Record --> shape validation --> field-name validation
               |                       |
             invalid                 invalid
               |                       |
               +--> reject <-----------+
                                       |
                                     valid
                                       v
                                present field set
                                       |
                     +-----------------+----------------+
                     v                 v                v
             required-present    present-allowed   required & present
                     +-----------------+----------------+
                                       v
                                 status + report
```

### 13.3 Trace before executing

For `{'order_id': 'O-1', 'amount': 0, 'debug': True}`:

| Stage | Value |
|---|---|
| Shape | dictionary, valid |
| Keys examined | order_id, amount, debug; all valid strings |
| Required | order_id, amount, currency |
| Allowed | order_id, amount, currency, note |
| Present | order_id, amount, debug |
| Missing | currency |
| Unexpected | debug |
| Matched required | order_id, amount |
| Decision | REJECT |

The loop invariant is that all keys already examined are valid, unless the failure flag has been set. Once a malformed key is found, stop examining keys. After successful validation, every key is a nonempty string. Termination follows from the finite dictionary and early `break`; no keys are inserted or removed. On the valid-shape branch, the missing and matched sets partition the required set. The decision is correct for the stated presence contract because no missing required field and no disallowed present field is exactly the acceptance condition.

### 13.4 Worked implementation

The code uses only built-ins and a small preview of `if`, `for` and `break`. First trace manually, then execute. The named comments delimit the actual algorithm for verification and fixture substitution.

```python
# LAB_A_INPUT
record = {'order_id': 'O-1', 'amount': 0, 'debug': True}
required = frozenset({'order_id', 'amount', 'currency'})
allowed = required | {'note'}
# LAB_A_ALGORITHM
assert required <= allowed
if type(record) is not dict:
    report = {'status': 'REJECT', 'reason': 'INVALID_RECORD_TYPE'}
else:
    valid_keys = True
    for key in record:
        if type(key) is not str or len(key) == 0:
            valid_keys = False
            break
    if not valid_keys:
        report = {'status': 'REJECT', 'reason': 'INVALID_FIELD_NAME'}
    else:
        present = set(record)
        missing = required - present
        unexpected = present - allowed
        matched_required = required & present
        if len(missing) == 0 and len(unexpected) == 0:
            status = 'ACCEPT'
        else:
            status = 'REJECT'
        report = {
            'status': status,
            'missing': missing,
            'unexpected': unexpected,
            'matched_required': matched_required,
        }
# LAB_A_CHECK
assert report == {
    'status': 'REJECT',
    'missing': {'currency'},
    'unexpected': {'debug'},
    'matched_required': {'order_id', 'amount'},
}
print(report['status'])
print(sorted(report['missing']))
print(sorted(report['unexpected']))
print(sorted(report['matched_required']))
```

Expected output:

```text
REJECT
['currency']
['debug']
['amount', 'order_id']
```

The mixed left operand types mean `missing` and `matched_required` are frozen sets in this implementation, whereas `unexpected` is a mutable set. The report contract is membership-based and accepts either set type; the worked assertions compare contents. If a consumer requires a uniform mutable or immutable type, specify that as an explicit output contract and convert deliberately. Keep deterministic presentation separate from the report's membership semantics.

### 13.5 Fixture table and independent verification

Replace only `record` in the input section. Keep the schema fixed. Replace the example-specific assertions and printing in the check section with assertions appropriate to each fixture; invalid-shape reports do not contain the three membership fields. Record expected results before execution.

| ID | Record | Status | Missing | Unexpected | Matched required / reason |
|---|---|---|---|---|---|
| A1 | `{'order_id':'O-1','amount':0,'currency':'INR'}` | ACCEPT | empty | empty | all required |
| A2 | A1 plus `note: 'synthetic'` | ACCEPT | empty | empty | all required |
| A3 | `{'order_id':'O-1','amount':0,'debug':True}` | REJECT | currency | debug | order_id, amount |
| A4 | `{}` | REJECT | all required | empty | empty |
| A5 | `{'order_id':'O-1','amount':None,'currency':'INR'}` | ACCEPT | empty | empty | all required (value validation deferred) |
| A6 | `{'':1}` | REJECT | — | — | INVALID_FIELD_NAME |
| A7 | `{1:'bad'}` | REJECT | — | — | INVALID_FIELD_NAME |
| A8 | `['order_id','amount','currency']` | REJECT | — | — | INVALID_RECORD_TYPE |

For every fixture verify the entire report, not only the status; also compare the original input against a preserved copy. Calculate expected field memberships by manually checking individual names, not by pasting the same expression from the implementation. Use a separate assertion for the schema invariant. Change `required - present` to `present - required` temporarily in a disposable copy; A3 or A4 should expose the defect. Restore the original and rerun.

Independent variation: allow `debug` as an optional field and make `note` required. Define the new allowed set so the schema invariant holds. Predict A3's new report before changing code. Explain why a missing value and a missing field require different contracts.

Acceptance: all eight reports match their declared expectations; the source record and schema stay unchanged; the learner can explain operand direction, optional fields and the limitation of a membership-only check. No production data validation or ML pipeline integration is claimed.

## 14. Guided lab B — Compare permission sets without granting access

### 14.1 Problem and scope

A simulated engineering tool displays whether a requested collection of actions fits an approved membership policy. It must distinguish missing grants from prohibited actions. Its result is a **local teaching decision only**: no authentication, token validation, user identity, resource ownership, policy freshness, remote action or actual access enforcement is implemented.

Inputs are a finite built-in list of exact nonempty string action names, and fixed synthetic frozen sets `granted` and `prohibited`. Reject malformed or empty requests. Duplicate requests represent one distinct action in this lab, not separate executions. Match names case-sensitively. Explicit prohibition overrides grants, including when the same action occurs in both policy sets. Unknown actions are rejected because they lack a grant.

Output on valid request: `status` (`ALLOW` or `DENY`), plus `missing_grants`, `prohibited_matches` and `matched_grants`. On invalid input: `status='DENY'` and a reason. Inputs must not change. `ALLOW` means only that this synthetic membership rule is satisfied; it does not authorize any real action.

### 14.2 Pseudocode and decision table

```text
IF request is not a list: deny INVALID_REQUEST_TYPE
ELSE IF request is empty: deny EMPTY_REQUEST
ELSE inspect each action:
    IF action is not a nonempty string: deny INVALID_ACTION
IF input is valid:
    requested = distinct requested actions
    missing_grants = requested minus granted
    prohibited_matches = requested intersect prohibited
    matched_grants = requested intersect granted
    IF missing_grants is empty AND prohibited_matches is empty:
        allow within the synthetic policy
    ELSE deny
OUTPUT report
```

| Valid shape and nonempty? | Missing grants? | Prohibited matches? | Decision |
|---|---|---|---|
| No | — | — | DENY |
| Yes | No | No | ALLOW |
| Yes | Yes | No | DENY |
| Yes | No | Yes | DENY |
| Yes | Yes | Yes | DENY |

Trace the input `['read', 'export', 'delete', 'read']` against grants `{'read', 'export'}` and prohibitions `{'export'}`. After shape validation, the distinct request contains read, export and delete. The missing set is `{'delete'}`, the prohibited-match set is `{'export'}`, and the grant overlap is `{'read', 'export'}`. Both reasons for denial must be retained. A grant overlap alone does not imply permission.

The validation-loop invariant is that every previously examined action is a nonempty built-in string unless a failure has been detected. The finite list and early exit guarantee termination. Deduplication occurs only after successful validation. The decision on valid input is equivalent to `requested <= granted and requested.isdisjoint(prohibited)`, with the nonempty condition already enforced. Explicitly record both diagnostic sets rather than using only the Boolean shortcut.

### 14.3 Worked implementation

```python
# LAB_B_INPUT
request = ['read', 'export', 'delete', 'read']
granted = frozenset({'read', 'export'})
prohibited = frozenset({'export'})
# LAB_B_ALGORITHM
if type(request) is not list:
    decision = {'status': 'DENY', 'reason': 'INVALID_REQUEST_TYPE'}
elif len(request) == 0:
    decision = {'status': 'DENY', 'reason': 'EMPTY_REQUEST'}
else:
    valid_actions = True
    for action in request:
        if type(action) is not str or len(action) == 0:
            valid_actions = False
            break
    if not valid_actions:
        decision = {'status': 'DENY', 'reason': 'INVALID_ACTION'}
    else:
        requested = frozenset(request)
        missing_grants = requested - granted
        prohibited_matches = requested & prohibited
        matched_grants = requested & granted
        if len(missing_grants) == 0 and len(prohibited_matches) == 0:
            status = 'ALLOW'
        else:
            status = 'DENY'
        decision = {
            'status': status,
            'missing_grants': missing_grants,
            'prohibited_matches': prohibited_matches,
            'matched_grants': matched_grants,
        }
# LAB_B_CHECK
assert decision == {
    'status': 'DENY',
    'missing_grants': {'delete'},
    'prohibited_matches': {'export'},
    'matched_grants': {'read', 'export'},
}
print(decision['status'])
print(sorted(decision['missing_grants']))
print(sorted(decision['prohibited_matches']))
print(sorted(decision['matched_grants']))
```

Expected output:

```text
DENY
['delete']
['export']
['export', 'read']
```

All three diagnostic collections are frozen sets here. The names `granted` and `prohibited` remain bound to the original policy snapshots. The algorithm does not decide how the snapshots were created or whether they are fresh. Do not introduce `eval`, external calls, or real permission modifications into this exercise.

### 14.4 Independent fixtures and negative tests

Keep the fixed grants/prohibitions. For each input replace `request` and replace the worked-example check with its own expected report. Invalid inputs produce a reason-only report.

| ID | Request | Status | Missing grants | Prohibited matches | Matched grants / reason |
|---|---|---|---|---|---|
| B1 | `['read']` | ALLOW | empty | empty | read |
| B2 | `['read','read']` | ALLOW | empty | empty | read |
| B3 | `['export']` | DENY | empty | export | export |
| B4 | `['delete']` | DENY | delete | empty | empty |
| B5 | `['read','export','delete','read']` | DENY | delete | export | read, export |
| B6 | `[]` | DENY | — | — | EMPTY_REQUEST |
| B7 | `'read'` | DENY | — | — | INVALID_REQUEST_TYPE |
| B8 | `['read', []]` | DENY | — | — | INVALID_ACTION |
| B9 | `['']` | DENY | — | — | INVALID_ACTION |
| B10 | `['Read']` | DENY | Read | empty | empty |

Fault drill: in a copy of the algorithm, replace `and` in the decision predicate with `or`. B3 and B4 should fail: both represent exactly one denial condition. Restore `and`, rerun all fixtures and explain why a test for B5 alone could miss this defect.

Independent variation: set `granted = frozenset({'read', 'export', 'delete'})` and `prohibited = frozenset({'delete'})`. Recalculate B3 and B5 before executing. Then change the duplicate policy to reject repeated actions instead of collapsing them; sketch a requirement and test plan first. Do not modify the original worked contract merely to satisfy a test.

Acceptance: all ten fixtures match the documented results; prohibited actions remain denied even if granted; empty and malformed inputs are denied without an accidental `TypeError`; inputs remain unchanged; the learner explains why the toy decision cannot replace production authorization.

## 15. Guided micro-lab C — Use an immutable combination as a dictionary key

### 15.1 Problem and constraints

A synthetic compatibility catalog maps an **unordered, nonempty combination** of capabilities to a profile label. Input is a built-in list of nonempty string capability names, possibly repeated. Only the membership matters for this toy catalog. A real model's ordered features or configuration version would require a richer key. Reject invalid input before building a frozen key. If the key is absent, return `UNKNOWN`; if malformed, return `INVALID`. Both are distinct from a known profile label. In this lab the known profile labels cannot be those two reserved strings.

```text
Input capability list --> shape and element checks --> frozenset key
                                                        |
                                                   dictionary lookup
                                                        |
                                                 profile or UNKNOWN
```

```python
# LAB_C_INPUT
capabilities = ['ram', 'gpu', 'ram']
catalog = {
    frozenset({'cpu', 'ram'}): 'PROFILE-CPU',
    frozenset({'gpu', 'ram'}): 'PROFILE-GPU',
}
# LAB_C_ALGORITHM
if type(capabilities) is not list or len(capabilities) == 0:
    profile = 'INVALID'
else:
    valid = True
    for capability in capabilities:
        if type(capability) is not str or len(capability) == 0:
            valid = False
            break
    if valid:
        key = frozenset(capabilities)
        profile = catalog.get(key, 'UNKNOWN')
    else:
        profile = 'INVALID'
# LAB_C_CHECK
assert profile == 'PROFILE-GPU'
print(profile)
```

Expected: `PROFILE-GPU`. Before execution, trace `['ram','gpu','ram']` into the membership collection containing only `ram` and `gpu`; the resulting key equals the existing GPU profile's key. No order-dependent transformation is needed.

| ID | Input | Expected profile |
|---|---|---|
| C1 | `['ram','gpu','ram']` | PROFILE-GPU |
| C2 | `['gpu','ram']` | PROFILE-GPU |
| C3 | `['ram','cpu']` | PROFILE-CPU |
| C4 | `['ram']` | UNKNOWN |
| C5 | `[]` | INVALID |
| C6 | `'gpu'` | INVALID |
| C7 | `['ram', []]` | INVALID |
| C8 | `['']` | INVALID |

Keep input and catalog unchanged. Replace the frozen key with an ordered tuple in a disposable copy; C1 and C2 must expose the incorrect key representation. Restore the frozen key. Independently introduce a new profile for GPU-only capability; test that C4 remains unknown and a GPU-only list now resolves to the new profile. Explain why this exercise is not a cache-invalidation, durable identity or model compatibility system.

## 16. Independent coding exercises — no AI first attempt

These are new tasks, not requests to copy the worked labs. For each, write the requirement in your own words, choose data representations, predict outputs, construct a hand-trace, implement, and record tests. Use an ordinary local script and the basic syntax already introduced. If control flow is still unfamiliar, complete the pseudocode and the algebraic calculations first, then use the small loop previews to implement. Do not require classes, external packages or functions not yet studied.

### Exercise A — Compare two inventory snapshots

**Difficulty:** Beginner. Input two sets of synthetic SKU strings. Report added, removed, common, combined and changed membership. Do not mutate the snapshots. Display each report in sorted order; compare set contents in tests.

| Previous | Current | Added | Removed | Common |
|---|---|---|---|---|
| A, B, C | B, C, D | D | A | B, C |
| A | A | empty | empty | A |
| empty | A | A | empty | empty |
| A | empty | empty | A | empty |
| empty | empty | empty | empty | empty |

Compute combined and changed membership yourself. Acceptance: all five cases, correct operand directions, no mutation, and an explanation of why equal sizes do not imply identical membership. Add your own completely disjoint case.

### Exercise B — Compare train and evaluation IDs

**Difficulty:** Beginner → intermediate. Accept two finite lists of synthetic string IDs representing records assigned to two datasets. Find duplicates within each input (reuse File 17), then report distinct cross-dataset overlap. Output `OVERLAP_FOUND` when the intersection is nonempty, otherwise `NO_ID_OVERLAP`. Empty datasets must additionally be flagged with `EMPTY_SPLIT`; do not claim that a lack of overlap proves a healthy split. Treat duplicate detection and overlap as distinct report fields. Assume all inputs are lists of valid string IDs for this exercise; malformed input validation is an extension.

Required cases: `['A','A','B']` versus `['B','C']` (train duplicate A, overlap B); `['A']` versus `['B']` (no duplicates, no overlap); `[]` versus `['B']` (empty split, no ID overlap); `['A']` versus `['A']` (overlap A, no within-split duplicate). Acceptance: preserve both original sequences and report each reason independently. Explain one form of leakage that exact ID comparison would miss.

### Exercise C — Compare three deployment feature catalogs

**Difficulty:** Intermediate. Given three sets of homogeneous feature strings, report features available everywhere, features available anywhere, and features present in exactly one catalog. The final requirement is *not* chained symmetric difference. For each feature in the union, count how many source sets contain it, using membership and integer addition or a short loop. Keep membership in exactly one separate from odd membership.

Required fixture: `A={'x','all','ab'}`, `B={'y','all','ab'}`, `C={'z','all'}`. Expected everywhere `{'all'}`, anywhere `{'x','y','z','all','ab'}`, exactly one `{'x','y','z'}`. Chained XOR incorrectly includes `all` for the last requirement. Additional cases: three empty sets; identical nonempty sets; pairwise disjoint sets. Acceptance: all cases, explanation of the three-source counterexample, and a manually computed oracle for a new fixture.

### Exercise D — Preserve immutable policy snapshots

**Difficulty:** Intermediate. Build a local dictionary mapping distinct unordered sets of synthetic allowed action names to unique profile labels. Use frozen-set keys and reject attempts to register a new label under an already-present combination; do not silently overwrite. You may use exact lists of valid nonempty string actions as inputs; malformed input handling and empty requests are extensions requiring a written rule. Demonstrate that reordering and repetition do not change the lookup key. Keep original list order separately if an audit report needs it.

Required cases: register `['read','write']` as P1; lookup `['write','read','read']` returns P1; registration of that equivalent combination as P2 is rejected and P1 remains; lookup `['read']` returns unknown; registration of `['read']` as P3 then succeeds. Acceptance: correct frozen key type, no silent collision overwrite, original input lists unchanged, unknown and collision outcomes distinct. Explain when a tuple would be preferable to a frozen set.

### Independent evidence record

| Evidence item | What to record |
|---|---|
| Requirement | Exact input/output contract and non-goals |
| Prediction | Expected results before execution |
| Trace | Intermediate memberships and decision |
| Execution | Actual interpreter version, command, output or exception |
| Verification | Expected vs actual, including empty and negative cases |
| Failure | Reproduced discrepancy and root cause, or no discrepancy observed |
| Correction | Minimal change, rerun and remaining uncertainty |
| Transfer | New assumption, new expected result, actual result |

Do not record tests as passed if they were not run. Distinguish a hand calculation from observed execution. Keep independent exercise solutions separate from the guided scripts. No real customer, credential or permission data belongs in this evidence.

## 17. Performance, memory and engineering trade-offs

### 17.1 A conceptual internal model

Recall File 17: a hash-based collection uses a member's hash to narrow the search for equal candidates. Hash collisions can require additional comparisons. Set union can be understood as constructing a result and admitting each distinct member. Intersection can be understood as examining candidates from one set and testing membership in the other. Difference keeps left-hand candidates absent from the right. Symmetric difference keeps those satisfying exactly one membership condition. These are reasoning models, not promises about CPython's exact internal table layout or every fast path.

`frozenset` supplies a hash for its fixed membership, enabling its use as a key. Python's contract requires equal hashable objects to have equal hashes, not that all unequal objects have different hashes. Do not infer that a successful hash comparison alone proves equality. Python does not guarantee asymptotic complexity for these operations across implementations.

### 17.2 Introductory complexity estimates

Let n and m be the numbers of distinct elements in two built-in sets A and B, with typical hash distribution, bounded member hash/equality cost, and ordinary table occupancy. For CPython-style hash tables, common expected estimates are:

| Operation | Typical work | Result membership bound |
|---|---|---|
| `x in A` | O(1) average | Boolean |
| `A \| B` | O(n + m) | At most n + m |
| `A & B` | O(min(n, m)) | At most min(n, m) |
| `A - B` | O(n) | At most n |
| `A ^ B` | O(n + m) conservative expected bound | At most n + m |
| `A <= B` | Up to O(n) expected membership work; may reject by size | Boolean |
| `A.isdisjoint(B)` | Up to O(min(n,m)) expected membership work for ordinary sets; can exit early | Boolean |
| `set(list_of_k_items)` | O(k) expected insertion work | At most k |

O(1) means constant expected work under the model, not zero time or a fixed time measured in milliseconds. Collision-heavy lookups may degrade toward linear work; repeated such lookups can substantially increase total cost. Cost also depends on hash/equality computation, table capacity, object sizes, allocation, and whether the operands are sets or general iterables. Empty, identical or specially optimized operands may take a different path. Do not extend these estimates to arbitrary custom classes or pathological table states without evidence.

Result membership bounds are not exact bytes. Python sets store references and use table capacity beyond the number of members. A non-mutating operation can allocate another table even if the input already holds similar data. In-place methods may avoid retaining a separate result but can still allocate temporary memory and resize. Do not assume that the memory cost is exactly zero. Using `len(A & B) > 0` constructs an intermediate result; `not A.isdisjoint(B)` can answer the Boolean directly and can short-circuit.

### 17.3 When converting a list pays off

For k input entries and q repeated queries, a list may need up to k equality checks per query, giving a simple worst-case O(qk) scan model. Building a set requires expected O(k) work and O(u) stored membership entries for u distinct values (with table overhead); repeated membership checks then take expected O(q) additional work under the assumptions above. For a single short query, building a set may be unnecessary. For many queries, retaining a validated set can reduce repeated scans. If order or multiplicity is needed, retain the list or counts as well.

A general iterable can have arbitrary length, including a one-shot or nonterminating iterator. A method that accepts an iterable may consume it and may raise an exception on a malformed element. Keep this lesson's inputs finite and bounded; streaming and iterator-lifecycle design are covered later. In real workloads measure the actual workload before claiming a speedup.

### 17.4 Optional bounded local measurement

The following standard-library demonstration measures two distinct paths with the same synthetic input and query: one uses list membership, the other uses a previously constructed set. It is not a benchmark of all collection operations or a prediction of production savings. The one-time set construction is measured separately. Run only in the local environment, with no special permissions; output values depend on machine and load. The assertions deliberately check results, not timings.

```python
from time import perf_counter

items = list(range(1000))
query = -1
start = perf_counter()
lookup = set(items)
build_seconds = perf_counter() - start
start = perf_counter()
for _ in range(200):
    list_found = query in items
list_seconds = perf_counter() - start
start = perf_counter()
for _ in range(200):
    set_found = query in lookup
set_seconds = perf_counter() - start
assert list_found == set_found == False
assert len(lookup) == len(items)
assert build_seconds >= 0 and list_seconds >= 0 and set_seconds >= 0
```

Inspect the three timing variables in a debugger or print them if desired. Record Python version, machine, input length, query distribution, repetitions and whether construction was included. Do not assert a speed ratio. Repeat with present queries and small collections; stop after a few bounded runs. This is optional awareness, not a mastery threshold or a measured performance claim. Formal benchmarking belongs to later modules.

## 18. Systematic debugging and common misconceptions

Use the debugging workflow from Module 01: reproduce, inspect state, isolate the failing expression, explain the root cause, correct it, and rerun normal and boundary tests. The following table is a diagnostic reference, not a substitute for execution.

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Missing field report lists debug fields | Difference operands reversed | Write the English question and use required minus present |
| Optional fields rejected | Compared present with required rather than allowed | Introduce a separate allowed set |
| Exact grants rejected | Proper subset `<` instead of inclusive `<=` | Test equal-set boundary |
| Empty request appears authorized | Vacuous subset truth used without application guard | Define and enforce explicit empty-input policy |
| Prohibited granted action accepted | Tested overlap or used `or` for independent denial conditions | Check both missing and prohibited sets |
| Unexpected characters in results | Passed a bare string to a method accepting iterables | Validate shape; use a collection of full names |
| `TypeError` for list operands | Used algebra operator with list | Validate and convert, or use named method |
| `TypeError` when building key | Mutable set/list used as a hash key | Use frozen set only if unordered membership is correct |
| Name suddenly contains `None` | Assigned result of an in-place method | Separate the mutation and assignment |
| Prior input changed unexpectedly | Used an augmented operator on an aliased mutable set | Compute a separate result when needed |
| Result order changes | Compared raw set display or relied on iteration order | Compare membership; sort homogeneous display values |
| Same-size sets considered equivalent | Compared cardinality instead of contents | Use equality or subset relation |
| Three-set XOR returns extra elements | Mistook odd membership for exactly one | Count source membership independently |
| Data marked valid despite null value | Only checked field presence | Add a separate value validation contract |
| Frozen profile key returns wrong model | Unordered identity discarded feature order or version | Redesign the key contract |

### 18.1 Reproduce an operand-direction defect

```python
required = {'id', 'amount'}
present = {'id', 'debug'}
wrong = present - required
correct = required - present
assert wrong == {'debug'}
assert correct == {'amount'}
assert wrong != correct
```

A good negative test deliberately makes missing and unexpected distinct. If both happen to be empty, the wrong implementation can appear correct. Choose fixtures capable of distinguishing alternatives.

### 18.2 Reproduce a subset defect

```python
requested = {'read', 'write'}
granted = {'read', 'write'}
assert not (requested < granted)
assert requested <= granted
```

Both expressions execute successfully; only one matches the requirement that equal membership is sufficient. Runtime success is not logical correctness.

### 18.3 Reproduce an aliasing defect

```python
baseline = {'read', 'write'}
working = baseline
working -= {'write'}
assert baseline == {'read'}

baseline = {'read', 'write'}
working = baseline - {'write'}
assert baseline == {'read', 'write'}
assert working == {'read'}
```

The first example reveals an unintended side effect. The second changes the design to a non-mutating calculation. In a larger program, verify that no other part intentionally relies on the previous shared-reference behavior.

## 19. Real-world engineering connections and boundaries

| Discipline | Application of set reasoning | What additional engineering is necessary |
|---|---|---|
| Software Engineering | Compare required configuration flags and detect missing capabilities | Schema types, lifecycle, integration tests, change control |
| Data Engineering | Compare required/allowed/present columns, identify membership drift | Schema evolution, data type/value rules, duplicate-key detection, provenance |
| DevOps/SRE | Compare observed services, enabled features or resource inventories | Time-aligned data, authoritative discovery, safe remediation, observability |
| ML Engineering | Detect shared exact IDs between datasets and compare available features | Group/time/content leakage checks, ordered tensor schemas, model evaluation |
| MLOps/AI Infrastructure | Compare supported deployment capabilities or runtime feature flags | Hardware and API compatibility, model version, latency/cost tests |
| AI Engineering | Compare requested tool names against a bounded allowlist | Authentication, resource scopes, explicit denials, freshness, user approval and audit |
| Backend Engineering | Find changed roles or capability memberships | Policy evaluation, transaction consistency, authorization enforcement and revocation |

The stage-level repositories remain in `00-Stage-1-Overview/Projects/`. Use this lesson's operations as supporting skills, not claims that the repositories are already implemented:

- `03-data-quality-and-transformation-pipeline/`: field membership is one layer of validation.
- `04-rule-based-risk-review-engine/`: comparing allowed rule IDs or supported reason codes can help detect configuration drift.
- `06-reusable-python-validation-library/`: carefully specified membership predicates can later become reusable testable functions.
- `09-plugin-based-task-execution-engine/`: supported plugin capability names can be compared as sets, but actual plugin authorization and execution safety belong to later engineering stages.

Module 02's calculator project primarily requires numeric and language fundamentals; set membership is optional for an explicitly defined menu or allowed-unit check. Do not change the repository requirements to force this lesson into the calculator. Module 05 revisits collection algorithms and complexity. DSA later teaches deeper hash-table and set-based problem-solving. No machine learning training, distributed authorization or advanced data architecture is a prerequisite for this lesson.

## 20. Review, independent verification and mastery

### 20.1 Conceptual questions (answer without the interpreter first)

1. Describe the four set operations in terms of membership.
2. Given A = {1, 2, 3} and B = {2, 3, 4}, calculate all four results and both directed differences.
3. Is the empty set a proper subset of itself? Why?
4. Can different nonempty sets have equal sizes and still be incomparable?
5. Why is `A.issubset([1,2])` different from `A <= [1,2]`?
6. Explain why the order of operands matters for `required - present`.
7. When is `isdisjoint` preferable to constructing an intersection?
8. Why does an immutable membership collection work as a dictionary key?
9. Does `frozenset` guarantee that every custom contained object is deeply immutable?
10. Explain the difference between `A = A | B` and `A |= B` for a mutable A shared by another name.
11. What is wrong with representing a model's ordered input-column schema using only a frozen set?
12. Why is an empty request not necessarily permissible just because it is a subset of granted actions?
13. Why is `read` a substring of `bread` but not a member of `{'bread'}`?
14. What does chained symmetric difference mean for three sets?
15. Explain one limitation of the typical O(1) membership estimate.

**Answer checkpoints (read after attempting):** (1) either, both, left only, exactly one; (2) union {1,2,3,4}, intersection {2,3}, A-B {1}, B-A {4}, XOR {1,4}; (3) no, proper containment excludes equality; (4) yes; (5) the method accepts an iterable, built-in ordering operator requires sets; (6) each direction identifies a different membership region; (7) when only a Boolean is required; (8) fixed membership and a valid hash/equality contract; (9) no; (10) rebinding versus in-place mutation visible via aliases; (11) column order and potentially other schema information are lost; (12) application requirements can reject empty requests separately; (13) string membership is substring matching; (14) odd number of memberships; (15) collisions, expensive equality/hash computations or implementation-dependent behavior can invalidate constant-time assumptions.

### 20.2 Code-reading challenge

Predict each result without running. Then execute and explain each assertion. This challenge reinforces earlier material without depending on the practical labs.

```python
A = {'read', 'write'}
B = frozenset({'write', 'export'})
C = A & B
D = B | A
assert C == {'write'}
assert D == {'read', 'write', 'export'}
assert type(C) is set
assert type(D) is frozenset
A -= {'write'}
assert A == {'read'}
assert C == {'write'}
assert 'write' in D
assert not C.isdisjoint(B)
assert C < D
```

Explain why mutating A does not change the previously computed C or D. Then change A to start as a frozen set and predict the resulting types and rebinding behavior. Record the new expected results before execution, not after.

### 20.3 Independent test discipline and AI-assisted coding

Complete the first attempt manually, without code completion or generated solutions. Use the interpreter and documentation as reference. When assistance is permitted, ask for explanations, counterexamples or a review of a specific error rather than delegating the entire task. Do not send secrets or real records to a coding assistant. Never execute unreviewed generated commands or install packages solely because a generated suggestion recommends them.

If a tool generates code, inspect the diff. Confirm that it did not invert operand direction, replace set equality with size comparisons, remove malformed-input guards, weaken `and` to `or`, change a test oracle to match a faulty result, or delete checks for input mutation. Predict a new case without AI, run it independently and compare results with a hand-derived oracle. Retain an untouched copy of the original requirements and expected outcomes. A passing AI-generated test is not independent verification if its expected answer was derived from the same faulty code.

Record any AI assistance, which code was generated, your review findings, actual execution and corrections. Never claim independent mastery for a copied solution. Full coding-agent workflow and security policy are owned by the later AI-Assisted Software Engineering discipline.

### 20.4 Proposed self-assessment rubric

This is a lesson-level practice aid, not an approved stage-completion policy. Score only demonstrated work.

| Competency | Points | Evidence |
|---|---:|---|
| Operation semantics and mathematical reasoning | 20 | Correct truth table, hand calculations and explanations |
| Relationships and operand contracts | 15 | Empty, equal, incomparable and mixed-operand cases |
| Mutation and frozen keys | 15 | Explain aliases, result types and demonstrate correct dictionary lookup |
| Guided lab correctness | 20 | All fixture reports, input preservation and failure drills |
| Independent implementation | 20 | Four exercises with original prediction and executable evidence |
| Debugging, safety and technical defense | 10 | Reproduce and correct a defect, explain scope limitations |
| Total | 100 | — |

Suggested readiness: at least 80/100 **and** no unresolved critical errors in direction of difference, proper versus inclusive containment, empty-request handling, prohibited-action handling, frozen-key choice, or evidence integrity. A numerical score cannot override an unresolved critical error. If a required skill is not demonstrated, mark it pending rather than awarding credit. Do not confuse finishing the document with completing the learning gate.

### 20.5 Remediation and teach-back

If you confuse membership and containment, recreate the truth table with three different candidate values. If you reverse difference, write the English requirement, identify the left-hand universe, then calculate manually. If you use `<` for required fields, test equality explicitly. If you misunderstand mutation, draw two names pointing to one set and trace both augmented assignment and rebinding. If you misuse `frozenset`, test equivalent reordered keys and then explain why a tuple is needed for an ordered identity. If an invalid input crashes, isolate the type and shape checks before set conversion.

Before advancing, independently explain a new example: a system expects fields `id` and `status`, permits `note`, and receives `id` and `note`. Identify the required, allowed, present, missing, unexpected and matched sets. Then implement the check without copying Lab A, and verify a complete valid record, an empty record and an invalid outer type. Explain why this does not validate field values. Keep actual results in your evidence record.

## 21. Summary and downstream learning boundary

A set is a representation of distinct membership. Union combines; intersection finds common members; difference is directed; symmetric difference identifies exclusive membership for two sets. Subset and superset comparisons answer all-member questions, while disjointness answers whether any member is shared. A frozen set represents immutable membership and can serve as a dictionary key or a member of another set, provided that unordered membership is the intended identity. Never infer a guaranteed set traversal order. Choose methods versus operators according to input types and distinguish mutation from a newly computed result.

Use these ideas when solving a problem whose requirements are naturally expressed as membership, overlap or containment. Preserve original sequences, frequencies and other information when they matter. No simple set predicate establishes complete data validity, model quality or authorization.

This is the final topic file in `SC05-Dictionaries-Sets-and-Membership/`. The next scheduled topic, `19-type-conversion-and-truthiness.md`, starts `SC06-Type-Conversion-Object-Semantics-and-Builtins/`. It will formalize conversion and truthiness; Files 20 and 21 deepen mutability, identity, equality and hashing. Module 03 teaches full control-flow semantics, Module 04 reusable functions, and Module 05 collection processing and algorithmic habits. Continue only after your own prerequisite and mastery requirements have been satisfied.
