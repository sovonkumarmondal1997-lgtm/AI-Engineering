# 12.01 — Iterables, Iterators and Generators

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C03-Object-Oriented and Advanced Python Programming  
**Module:** 12-Iterators-Generators-Decorators-and-Context-Managers  
**Subcategory:** SC01-Iteration-Generators-and-Lazy-Pipelines  
**Level:** Foundation → intermediate → applied engineering  
**Estimated study time:** 3–5 hours, including independent practice (adjust according to evidence).  
**Reference environment:** Python 3.13; standard library only.

## 1. Purpose and learning outcomes

In earlier lessons, you used `for` loops to process lists, strings, files and other collections. Here you learn the contract that makes those loops work, then implement that contract yourself. The goal is not to replace every list with a generator. It is to choose an interface that matches how a consumer needs to access data.

Imagine a data ingestion job that needs to examine the first valid record of a million-record input. Loading every record into a new list before examining the first can waste memory and delay the result. A pull-based iterator can produce the next record when the consumer asks for it. The consumer may stop before reading the entire source. This idea is fundamental to log processing, dataset readers, incremental preprocessing and streaming AI application interfaces.

By the end, you should independently be able to:

- Distinguish an iterable container, an iterator, a generator function and a generator object.
- Explain `iter()`, `next()`, `__iter__()`, `__next__()` and `StopIteration`, and translate a simple `for` loop into its conceptual protocol operations.
- Implement a finite iterator with correct state, permanent exhaustion and independent traversals where promised.
- Implement a generator function, trace its suspended execution and explain when its body runs.
- Choose between a repeatable iterable, a single-pass iterator, a generator function and an eager collection using explicit contracts.
- Test exhaustion, empty input, interleaved traversals, deferred work and failures; explain resource and memory limitations.
- Explain and repair iterator bugs without relying on AI-generated solutions.

## 2. Prerequisites and scope

| Prior learning | Required knowledge | Diagnostic / remediation |
|---|---|---|
| M02 Python Core Language and Data Types | List, tuple, reference identity, mutability, `None` | Explain why assigning a list to another name does not copy it. Revisit M02.11, .20, .21 and .23 if needed. |
| M03 Control Flow and Iteration | `for`, `while`, `range`, `break`, loop termination | Trace `for x in range(3)` and a loop with an early `break`. Review M03.03–.05. |
| M04 Functions, Scope and Functional Programming | Function calls, parameters, locals, return values | Implement a function that returns the square of an integer; explain what happens to its local variables after return. Review M04.01 and .06. |
| M06 Exceptions, Validation and Resource Management | `try`, `except`, `raise`, `finally`, `with` | Catch only a specific exception and explain why a `with` scope is useful. Review M06.03–.05. |
| M07 Text Files, Structured Data and CLI Programs | Line-by-line file consumption | Explain why reading a file line-by-line is different from `read()` of the whole file. Review M07.10. |
| M10 Object-Oriented Programming and Data Modelling | Classes, `self`, `__init__`, per-instance attributes | Make two counters with independent state. Review M10.01–.03. |
| M11 Python Typing and Interface Contracts | Function annotations, interface contracts | Explain why a type annotation alone cannot validate external input. Review M11.01 and .09. |
| M08/M09 basics | Running a script, virtual environment, basic tests | Run a local script and a small `unittest` test; review the owning modules as needed. |

For the Module 12 admission diagnostic, also explain a closure from M04.11 and read a small UTF-8 file within `with` (M06/M07). Closures are required later for decorators, not for the first iterator example. If a diagnostic fails, revise the owning lesson before its dependent activity. No previous mastery is assumed merely from module numbering.

**Scope:** synchronous iteration and ordinary generator functions. The next lesson owns generator expressions and measured memory trade-offs; 12.03 owns delegation, richer lifecycle control and multi-stage pipelines; 12.08 owns detailed early termination and exception cleanup; 12.04–.07 own decorators and context managers. M13.04 and .08 deepen container protocols and ABCs. M19 covers asynchronous iteration and concurrency; M21 and M27 own deeper profiling and interpreter implementation. This lesson does not require those topics.

## 3. How to study and run the examples

1. Read the terminology and predict the trace before running code.
2. Type the examples yourself, in order. Compare actual output with the expected output printed in this lesson.
3. Change a boundary condition, deliberately introduce one defect in a disposable copy, then test and repair it.
4. Complete the independent exercises without AI-generated code. Only consult hints after attempting the design.
5. Record evidence and defend your decisions before progressing.

Use a supported patch release of Python 3.13 in an authorized local learning workspace; no cloud account, API key, GPU or third-party dependency is required. Use a normal terminal or editor. Confirm your interpreter with:

```bash
python --version
python -c "import sys; print(sys.implementation.name); print(sys.executable)"
```

If your system uses `python3` or Windows `py -3.13`, substitute the corresponding executable consistently. If using a virtual environment, follow the activation instructions for your OS in M08. For this standard-library lesson an existing isolated Python 3.13 interpreter is sufficient. Do not install packages from an unknown source. Do not run Python with `-O` because some demonstrations use assertions as checks (assertions are not runtime validation for untrusted inputs).

Each Python block is self-contained unless explicitly identified as an exercise requirement. Copy one demonstration into a temporary script such as `demo.py` in a disposable directory outside the curriculum tree; run `python demo.py`. The test demonstration can also be run directly. Use synthetic data only, at most 1,000 records for all learner experiments in this lesson; no real service logs, secrets, network calls, infinite streams or persistent file changes are required. Stop an unexpected nonterminating script with Ctrl+C. Remove temporary files only after confirming their paths and saving your evidence. Do not run unfamiliar generated code with elevated privileges.

## 4. First principles: data, traversal and position

Consider a shelf of books. The shelf contains the books. A bookmark tells you which book to read next. Two people may use different bookmarks on the same shelf. In Python a list is like the shelf; an iterator is like the bookmark plus rules for advancing it. A generator goes further: it can compute the next book's contents on request rather than starting with a shelf full of books.

| Term | Meaning | Example |
|---|---|---|
| Iteration | Obtaining successive items from a source | Looping over records |
| Iterable | An object that can supply an iterator through `iter()` | List, tuple, range, file, iterator |
| Iterator | An object representing a traversal, with a next-item operation and exhaustion signal | `iter([1, 2])` |
| Iterable container | A collection holding or representing elements, often able to create new traversals | List, tuple, range |
| Repeatable traversal | A new traversal can start independently from the beginning of a defined source | Two iterators over an unchanged list |
| Single-pass traversal | Consumption advances a particular traversal; it cannot be rewound by calling `iter()` on it | A generator object |
| Generator function | A function defined with a `yield` expression in its own body | `def counts(): ...` containing `yield` |
| Generator object | The iterator produced by calling a generator function | `counts()` |
| Eager evaluation | Perform work now, typically producing results immediately | Building a list before returning |
| Lazy evaluation | Defer some work until a result is demanded | Producing one generated value with `next()` |
| Exhaustion | The iterator has no more values to produce | `next()` raises `StopIteration` |

All ordinary synchronous iterators are iterable, but not all iterables are iterators. All ordinary generator objects are iterators, but not all iterators are generator objects. A generator function is normally a callable, not an iterable itself. The presence of a `yield` in its own function body determines the function kind even if a particular execution never reaches that `yield`.

```text
Iterable objects
├── list, tuple, range, ... (typically repeatable sources)
└── Iterator objects (single traversal)
    ├── built-in list iterator, enumerate, zip, ...
    ├── correctly implemented custom iterator
    └── generator object

Generator function -- call --> generator object
```

Iterable does **not** imply indexable, sized, finite, immutable, sorted, restartable or cheap. An iterator may be backed by an already loaded collection, a file cursor, a calculation or another iterator. An iterator does not necessarily own the elements it returns.

## 5. The iteration protocol

A protocol is a behavioral agreement. Consumers such as `for` do not need to know the concrete source class. They need a way to obtain successive items and recognize the end.

### 5.1 The four operations

| Operation | Contract |
|---|---|
| `iter(source)` | Return an iterator from the source, or fail if the object cannot be iterated. |
| `source.__iter__()` | For a typical iterable, return an iterator. For an iterator, return itself. |
| `next(iterator)` | Ask the iterator for its next item; propagate `StopIteration` when exhausted. |
| `iterator.__next__()` | Implement the next-item operation: return the next item or raise `StopIteration` when there are no more. |
| `next(iterator, default)` | Like `next(iterator)`, but return `default` if that operation signals exhaustion. Other errors propagate. |

Use the built-ins in application code, rather than directly calling special methods, because the built-ins apply Python's protocol dispatch (including the sequence fallback described below). Special methods are normally resolved through the type, not an arbitrary attribute installed on an individual instance. Module 13 explores the lookup details.

For an iterator `it`, `iter(it) is it` should be true. A correctly implemented iterator must keep raising `StopIteration` after it first reports exhaustion; subsequent calls cannot restart that same traversal. `iter()` is not a reset button. A repeatable collection instead creates a new traversal when requested. Implementing `__next__` alone is not enough to supply the full iterator protocol.

### 5.2 Demonstration A — manual iteration

```python
values = [10, 20, 30]
it = iter(values)
print(iter(it) is it)
print(next(it))
print(next(it))
print(next(it))
try:
    next(it)
except StopIteration:
    print("exhausted")
print(next(it, "END"))
print(list(it))
print(list(values))
```

Expected output:

```text
True
10
20
30
exhausted
END
[]
[10, 20, 30]
```

| Call | Conceptual position before | Result | Position after |
|---|---:|---|---:|
| `iter(values)` | No traversal | Iterator | 0 |
| `next(it)` | 0 | 10 | 1 |
| `next(it)` | 1 | 20 | 2 |
| `next(it)` | 2 | 30 | 3 |
| `next(it)` | 3 | Raises StopIteration | Exhausted |
| `next(it, "END")` | Exhausted | END | Exhausted |

These positions are a conceptual model, not a claim about a hidden attribute or exact CPython memory layout. Consuming the list iterator does not remove the list elements. In contrast, consuming some external sources can advance a cursor or perform I/O.

### 5.3 `None` and other values are not exhaustion

A data item can be `None`, `False`, `0`, an empty string or any other valid object. Only the iteration protocol's termination signal means there is no next item. If you choose a default, avoid confusing it with valid data. A unique sentinel object can be compared by identity.

```python
END = object()
it = iter([None, 0, False])
print(next(it, END) is None)
print(next(it, END))
print(next(it, END))
print(next(it, END) is END)
```

Expected output: `True`, `0`, `False`, `True` on separate lines. Do not use `while item := next(it, None)` for an arbitrary stream: it stops at a legitimate false-valued item.

### 5.4 Why a `for` loop works

```python
for value in [10, 20, 30]:
    print(value)
```

A conceptual equivalent for this simple loop (not a literal interpreter translation) is:

```python
source = [10, 20, 30]
it = iter(source)
while True:
    try:
        value = next(it)
    except StopIteration:
        break
    print(value)
```

Both print 10, 20 and 30 on separate lines. The iterable expression is evaluated once, and Python obtains one iterator. The loop repeatedly obtains an item, binds the target, and executes its body. Exhaustion ends the traversal normally. Only the pull is inside the `try` here; a `StopIteration` raised by the body is not a normal termination signal for the surrounding `for`. Other exceptions from the iterator also propagate. Loop `else` and `break` semantics were covered in M03.

```text
Evaluate source once
        |
      iter()
        |
    next(iterator) <---------+
        |                    |
        +-- item --> body --+
        |
        +-- StopIteration --> normal end
        |
        +-- other exception --> propagate
```

### 5.5 Advanced awareness: other ways to obtain iterators

The normal route is `__iter__`. For backwards-compatible sequence-like objects, one-argument `iter()` may fall back to `__getitem__(0)`, then `__getitem__(1)`, and so on until `IndexError`. If `__iter__` is explicitly set to `None`, the fallback is disabled. Detailed container design belongs to M13.04. Do not implement the fallback solely to avoid `__iter__` in new code. Another overload, `iter(callable, sentinel)`, invokes a zero-argument callable on each pull until the returned value compares equal to the sentinel; that terminating value is not yielded. It is useful for legacy pull APIs, but the callable must eventually stop or the consumer must impose a limit.

```python
from collections.abc import Iterable

class Legacy:
    def __getitem__(self, index: int) -> str:
        return ("a", "b")[index]

print(list(Legacy()))
print(isinstance(Legacy(), Iterable))
source = iter([1, 2, 0, 3])
print(list(iter(lambda: next(source), 0)))
print(next(source))
```

Expected output:

```text
['a', 'b']
False
[1, 2]
3
```

`collections.abc.Iterable` membership is not a comprehensive runtime proof of iterability: the legacy example works despite the negative ABC check. Calling `iter(obj)` is the relevant operation; it may execute arbitrary code supplied by the object and successful construction does not prove correct later behavior. Do not run it on untrusted executable objects. Full ABC and runtime checks are covered in M13.08.

## 6. Repeatability, aliasing and ownership

A common design error is thinking that `Iterable` guarantees multiple passes. It does not. A list usually gives fresh iterators; a generator returns itself. Two names bound to the same iterator share the traversal. Fresh iterators over a shared mutable collection have independent positions, not independent copies of the collection. Mutation during traversal may produce surprising results or errors (depending on type); avoid it unless the source explicitly defines safe mutation semantics.

### Demonstration B — two traversals versus two names

```python
source = ["A", "B", "C"]
a = iter(source)
b = iter(source)
alias = a
print(a is b, a is alias)
print(next(a), next(b), next(alias))
print(list(a), list(b))
print(list(source), list(source))
```

Expected output:

```text
False True
A A B
['C'] ['B', 'C']
['A', 'B', 'C'] ['A', 'B', 'C']
```

```text
source -> list [A, B, C]
                  ^       ^
                  |       |
 a, alias -> iterator A   iterator B <- b
             position 2   position 1
 (snapshot after three next calls, before list(a)/list(b))
```

Consumer operations also matter. `list`, `tuple`, `sum`, `sorted`, a `for` loop and unpacking consume some or all of a traversal. `any`, `all` and `in` can stop early. `enumerate`, `zip`, `map` and `filter` are examples of iterator-producing tools. Their full recipes belong to M14.07. A diagnostic print such as `print(list(stream))` is not passive inspection: it drains a finite stream. Avoid it for large or unknown-size sources.

### Demonstration C — early stop and remaining items

```python
it = iter([1, 2, 3, 4])
for number in it:
    if number == 2:
        break
print(next(it))
print(list(it))
```

Expected output: `3` then `[4]`. The value 2 was obtained before the loop broke. The same iterator remains positioned after that value. An early break does not automatically close a generator or a file. Explicit resource scopes remain necessary (Section 11).

## 7. Implementing a custom iterator

A custom iterator is useful when the traversal has explicit state, a specialized contract or additional methods that deserve a class. Begin with a simple mathematical source: integers from zero up to, but excluding, a nonnegative limit. No list of all integers is needed.

### 7.1 Requirements before code

- The limit is a built-in integer (not `bool`), from 0 through 1,000 in this exercise. Reject other types with `TypeError`, and out-of-range integers with `ValueError`.
- The iterator starts with position 0. Each successful pull returns the current value and advances by one.
- When the position reaches the limit, every later pull raises `StopIteration`.
- `iter(iterator)` returns that same object. Creating a separate instance creates independent state.
- State invariant: `0 <= position <= limit`. Neither invalid construction nor exhaustion produces an extra value.

### 7.2 Demonstration D — explicit state

```python
from typing import Self

class CountUp:
    def __init__(self, limit: int) -> None:
        if type(limit) is not int:
            raise TypeError("limit must be an int, not bool")
        if not 0 <= limit <= 1000:
            raise ValueError("limit must be between 0 and 1000")
        self._limit = limit
        self._position = 0

    def __iter__(self) -> Self:
        return self

    def __next__(self) -> int:
        if self._position >= self._limit:
            raise StopIteration
        result = self._position
        self._position += 1
        return result

it = CountUp(3)
print(iter(it) is it)
print(next(it))
print(list(it))
print(list(it))
print(list(CountUp(3)))
```

Expected output:

```text
True
0
[1, 2]
[]
[0, 1, 2]
```

`__init__` validates the argument and establishes instance state. `Self` is a static type annotation for the receiver's type (review M11.04); it does not enforce behavior. The underscore marks an internal implementation detail by convention. `__iter__` returns the existing cursor instead of resetting it. `__next__` checks the boundary first, saves the value, advances the cursor and returns the saved value. Returning `None` when done would be incorrect because `None` is a possible data item. Raising an exception rather than returning an exception object is essential.

| Pull | Position before | Boundary check | Return | Position after |
|---|---:|---|---|---:|
| 1 | 0 | 0 < 3 | 0 | 1 |
| 2 | 1 | 1 < 3 | 1 | 2 |
| 3 | 2 | 2 < 3 | 2 | 3 |
| 4 and later | 3 | 3 >= 3 | raises StopIteration | 3 |

**Correctness reasoning:** Initially the invariant holds. When position is below the limit, advancing it by one preserves the invariant; exactly the old position is returned. At the limit no state changes. By induction the successful pulls yield every integer in `[0, limit)` exactly once in order. There are `limit` successful pulls and one exhaustion detection during a full normal traversal. Each pull has constant work under the bounded integer assumption.

### 7.3 Demonstration E — separate reusable iterable and iterator

A reusable source should not make all callers share one cursor. When the source represents stable records, one straightforward option is to hold an immutable tuple and create a fresh built-in iterator each time. This avoids implementing a class just for the cursor.

```python
from collections.abc import Iterator

class RecordNames:
    def __init__(self, names: tuple[str, ...]) -> None:
        self._names = names

    def __iter__(self) -> Iterator[str]:
        return iter(self._names)

records = RecordNames(("log-1", "log-2"))
a, b = iter(records), iter(records)
print(next(a), next(b))
print(list(a), list(b))
print(list(records), list(records))
```

Expected output:

```text
log-1 log-1
['log-2'] ['log-2']
['log-1', 'log-2'] ['log-1', 'log-2']
```

```text
RecordNames --> immutable tuple of strings
    |
    +-- iter(records) --> fresh iterator A
    +-- iter(records) --> fresh iterator B
```

The constructor here accepts trusted, already validated tuple data; the annotation is not runtime validation. There is no public mutator, but Python's underscore is not security enforcement. For untrusted data, validate at the boundary before constructing this source (M06 and M11.09). If independent passes over a file or API are promised, document whether reopening or requesting again reads the same snapshot; repeatability of traversal does not itself guarantee identical contents.

## 8. Generator functions from first principles

The previous iterator explicitly maintains the next position in an object. Often Python can preserve that state for you with `yield`. Unlike a normal function that returns a value and finishes a call, a generator can yield a value, pause its execution, and later resume that same execution. A generator function call binds its arguments and produces a generator object; the ordinary function body has not yet started. Argument expressions at the call site are still evaluated immediately.

### 8.1 Demonstration F — normal return versus yield

```python
from collections.abc import Iterator

def eager_counts() -> list[int]:
    print("eager body")
    return [1, 2]

def counts() -> Iterator[int]:
    print("generator start")
    yield 1
    print("generator resume")
    yield 2
    print("generator end")

print(eager_counts())
g = counts()
print("generator created")
print(iter(g) is g)
print(next(g))
print(next(g))
print(next(g, "END"))
print(next(g, "END"))
```

Expected output:

```text
eager body
[1, 2]
generator created
True
generator start
1
generator resume
2
generator end
END
END
```

| Operation | State before | What executes | State afterward |
|---|---|---|---|
| `g = counts()` | No generator | Arguments bind; generator object created | Created, body not started |
| `iter(g)` | Created | Returns itself | Created |
| First `next(g)` | Created | Print start, evaluate first yield | Suspended at first yield |
| Second `next(g)` | Suspended | Resume, print resume, evaluate second yield | Suspended at second yield |
| Third `next(g, "END")` | Suspended | Print end, reach end of function | Closed/exhausted |
| Fourth pull | Closed | No body re-execution | Closed |

The second `yield` does not terminate the function. The final print executes only on the following pull. An important consequence: a generator that just yielded its final item may still be suspended until it is resumed or explicitly closed.

### 8.2 What is retained while suspended?

Think of execution as a saved bookmark in the function rather than a function restarting from its first line. Python retains local variable bindings, execution position, evaluation state and exception-handling state needed to resume. This is documented language behavior; CPython's precise frame layout, bytecode and memory sizes are implementation-specific and not needed for this lesson.

```python
from collections.abc import Iterator

def running_totals() -> Iterator[int]:
    total = 0
    for amount in (2, 5, 3):
        total += amount
        yield total

g = running_totals()
print(next(g), next(g), next(g))
print(next(g, "done"))
```

Expected output: `2 7 10` followed by `done`. On the first pause `total` is 2; the next resumption advances the inner loop and uses that retained state to obtain 7, then 10. No list of output totals needs to be stored by the generator. Creating another `running_totals()` creates an independent execution with its own local `total` (though generators can still deliberately share external mutable objects).

```text
consumer -- next(g) --> generator execution
consumer <-- yield --- saves locals + execution position
consumer does work ...
consumer -- next(g) --> resume same generator execution
consumer <-- yield --- save state again
consumer -- next(g) --> function ends --> StopIteration
```

This is synchronous pull-based control flow, not background execution, parallelism or asynchronous networking. A single pull may block or take substantial time if the generator does expensive work before yielding.

### 8.3 A generator as a simpler implementation of an iterator

The CountUp iterator from Section 7 can be expressed using a generator. Here we preserve its **eager validation** contract with an ordinary outer function, then return a generator object from a nested generator function. If validation were inside the generator body, it would be deferred to the first pull instead. A repeatable iterable can also define `__iter__` as a generator function, obtaining a new generator each time.

```python
from collections.abc import Iterator

def count_up(limit: int) -> Iterator[int]:
    if type(limit) is not int:
        raise TypeError("limit must be an int, not bool")
    if not 0 <= limit <= 1000:
        raise ValueError("limit must be between 0 and 1000")

    def produce() -> Iterator[int]:
        position = 0
        while position < limit:
            yield position
            position += 1

    return produce()

class Labels:
    def __iter__(self) -> Iterator[str]:
        yield "A"
        yield "B"

print(list(count_up(3)))
print(list(count_up(0)))
labels = Labels()
a, b = iter(labels), iter(labels)
print(a is b, next(a), next(b))
print(list(a), list(b))
```

Expected output:

```text
[0, 1, 2]
[]
False A A
['B'] ['B']
```

`count_up` is an ordinary function (its own body has no yield); `produce` is a generator function. Its reference to the enclosing `limit` is a closure, which you studied in M04.11. Unlike the class implementation, the generator increments after each suspension resumes; their private states differ, but their public iteration behavior matches. `Labels.__iter__` is itself a generator function: each call creates a separate cursor, not a shared one. Choose a simple generator when no additional cursor-specific methods or state representation are needed.

### 8.4 `return`, `yield` and `StopIteration`

In an ordinary function `return x` completes the call with `x`. In a generator `yield x` provides one item to the caller and suspends execution. Reaching the end or executing `return` terminates the generator; a direct pull then observes `StopIteration`. A generator `return x` sets the termination exception's value, not another yielded item; a `for` loop discards that value. Delegation and return values are studied in 12.03.

```python
from collections.abc import Generator

def produce() -> Generator[int, None, str]:
    yield 7
    return "finished"

g = produce()
print(next(g))
try:
    next(g)
except StopIteration as exc:
    print(exc.value)
print(list(produce()))
```

Expected output: `7`, `finished`, `[7]` on separate lines. A bare `yield` yields `None`. With ordinary `next()` resumption, the paused yield expression evaluates to `None` inside the generator; the richer bidirectional interface is deferred to 12.03.

**Never use `raise StopIteration` as your generator-body termination statement.** If a `StopIteration` escapes a generator body (including one raised accidentally by another `next()`), modern Python converts it to `RuntimeError`. Use `return` or natural completion. In contrast, raising `StopIteration` in a custom non-generator `__next__` method is exactly the correct exhaustion mechanism.

```python
from collections.abc import Iterator

def broken() -> Iterator[int]:
    yield 1
    raise StopIteration  # intentional defect

g = broken()
print(next(g))
try:
    next(g)
except RuntimeError as exc:
    print(type(exc.__cause__).__name__)
```

Expected output: `1`, `StopIteration`. The defect is caught for demonstration, not suppressed in production. Replace the explicit raise with `return`, then verify normal exhaustion. Detailed exception propagation is covered in 12.08.

## 9. Guided application — lazy record processing

### 9.1 Define the contract

We want to count ERROR records among a small synthetic collection of strings without building an additional list of matching records. A source provides one text record per pull; each record is formatted as `LEVEL message`. Only the exact level `ERROR` matches, not a message containing that word. Blank or malformed records are errors in this example, not silently skipped. This is deliberately a small in-memory demonstration of the downstream log-stream project, not a real log parser or an entire project implementation.

The generator will yield matching messages in input order. The caller owns the source and decides how much to consume. The source must be finite for full consumption. We use bounded fixtures; the processing function has no automatic timeout or global resource limit. A non-string record raises `TypeError`; an unsupported level or missing message raises `ValueError` when encountered. A failure stops this generator traversal; do not assume it can resume after an unhandled exception.

### 9.2 Demonstration G — observe deferred work

```python
from collections.abc import Iterable, Iterator

def error_messages(rows: Iterable[str]) -> Iterator[str]:
    for row in rows:
        if not isinstance(row, str):
            raise TypeError("record must be text")
        parts = row.split(maxsplit=1)
        if len(parts) != 2 or parts[0] not in {"INFO", "WARN", "ERROR"}:
            raise ValueError("invalid record format")
        level, message = parts
        if level == "ERROR":
            yield message

# Synthetic source: the counter measures records actually pulled.
pulled = 0

def source() -> Iterator[str]:
    global pulled
    for row in ("INFO ready", "ERROR failed", "ERROR retry"):
        pulled += 1
        yield row

rows = error_messages(source())
print("created:", pulled)
print(next(rows), pulled)
print(next(rows), pulled)
print(next(rows, "END"), pulled)
```

Expected output:

```text
created: 0
failed 2
retry 3
END 3
```

The instrumented source uses a global counter only as a small observation tool; the processing function is independent of that counter. A production component should avoid global per-request counters and use explicit metrics/ownership. The first output required two input records, not one. This explains why lazy filtering does not promise a fixed amount of work per output.

### 9.3 Guided code tracing

| Request | Records pulled so far | Result |
|---|---:|---|
| Construct both generators | 0 | No source body work |
| First `next(rows)` | 2 | `failed` |
| Second `next(rows)` | 3 | `retry` |
| Third `next(rows, "END")` | 3 | `END` |

Change the fixture so there are no errors, then predict how many records a single pull must inspect before exhaustion. Change the fixture to include `INFO ERROR in message` and explain why it must not match. Change it to include a malformed record after the first valid error and verify that the first pull succeeds and the later pull raises `ValueError`. Do not print actual confidential records in errors or tests.

This is pull-based processing: the consumer requests the next output, the transformation advances its input as needed, and then returns control. No independent worker is running. Multiple stages, batching, delegation and deterministic cleanup are later lessons.

## 10. Type contracts and abstraction selection

Use `collections.abc` annotations on Python 3.13 for these standard interfaces. They describe operations available to a caller, not every behavioral property. These interfaces are generic over the item type. For example, `Iterable[str]` means a source of strings to a static checker; it does not validate runtime records or promise multiple passes.

| Annotation | Use when | Does not promise |
|---|---|---|
| `Iterable[T]` | You need to loop over input | Repeatability, size, indexability |
| `Iterator[T]` | You need to advance or return a traversal | Rewind, thread safety, cheap pulls |
| `Generator[Y, S, R]` | The generator-specific interface and yield/send/return types matter | Runtime type enforcement or guaranteed cleanup on break |
| `Sequence[T]` | You actually need sequence operations like indexing and length | Immutable contents or cheap operations for every implementation |
| `list[T]` | Your interface truly requires a list (e.g., list-specific mutation) | Runtime element validation |

For a normal generator that yields integers and uses no special control or return result, `Iterator[int]` is a simple public return type. `Generator[int, None, None]` is more specific, and useful if consumers need generator methods. On Python 3.13, `collections.abc.Generator` supports the three explicit type arguments; use all three here for clarity. `Self` is imported from `typing` (Python 3.11+); built-in collection generics and generic `collections.abc` annotations are supported from Python 3.9. These examples use the 3.13 baseline rather than claiming compatibility with every earlier release.

```python
from collections.abc import Iterable, Iterator

def squares(values: Iterable[int]) -> Iterator[int]:
    for value in values:
        yield value * value

print(list(squares([2, 3])))
print(list(squares(iter((4, 5)))))
```

Expected output: `[4, 9]`, `[16, 25]`. A runtime annotation does not reject a string input automatically. The example assumes validated integers; explicitly validate untrusted data before or during processing. The generator function itself can be called again, but if the same exhausted input iterator is passed to it again, it will produce no more results. Use a new source if another traversal is required.

### 10.1 Design decision guide

| Requirement | Prefer | Reason / trade-off |
|---|---|---|
| Small finite dataset, repeated passes or random indexing | List/tuple | Simple, readily inspectable, materialized storage costs space |
| One pass through existing collection | Built-in `iter()` or just `for` | No custom state class necessary |
| Produce or transform items on demand | Generator function | Concise retained execution state, single-pass object |
| Explicit custom cursor with extra state/API | Custom iterator class | State is visible in design; more invariants and code to test |
| Fresh independent traversals on demand | Repeatable iterable with fresh iterators, or documented factory | Requires a replayable source or defined reconstruction |
| Existing known arithmetic sequence | `range` | Built-in compact reusable sequence; no needless custom class |

A consumer that truly needs two passes should either require a suitable repeatable source, accept a callable that creates a fresh iterator, compute both aggregates in one pass, or explicitly materialize a bounded snapshot. Never silently buffer an unbounded input just to make it reusable.

### Demonstration H — fix double consumption by one pass

```python
from collections.abc import Iterable

def count_and_total(values: Iterable[int]) -> tuple[int, int]:
    count = total = 0
    for value in values:
        count += 1
        total += value
    return count, total

it = iter([3, 5, 7])
print(count_and_total(it))
print(count_and_total(it))
```

Expected output: `(3, 15)` then `(0, 0)`. This is a one-pass consumer; the empty result is correct on an already exhausted source. It does not promise to preserve the input's traversal position.

## 11. Resource and memory reasoning

Let `n` denote the number of input records, `k` the number of records consumed before the consumer stops, and assume fixed-size values and constant-cost transformations. Complexity below is theoretical, not measured. Big integers, variable-sized strings, slow I/O and expensive user code change the cost model.

| Operation | Time | Additional retained storage (under stated assumptions) |
|---|---|---|
| Construct list from n generated values | O(n) | O(n) element references plus produced values |
| Create CountUp or a simple generator | O(1) for the shown examples | O(1) state |
| Consume CountUp completely | O(n) | O(1) iterator state, excluding consumer's results |
| Consume first k values of CountUp | O(k) | O(1) iterator state |
| Filter a finite source of n fixed-size records | O(n) full traversal | O(1) local records/state if no accumulation |
| Materialize a finite iterator with `list(it)` | O(n) if n pulls have constant cost | O(n) output storage |

For filtering, a request for the first matching output can require all `n` inputs. For `error_messages`, time is proportional to inspected text length when records have variable lengths. Memory depends on the retained source, local values, maximum record size and consumer. Holding a generator that references a large list can keep that list alive; the iterator itself may be small but that says nothing about total memory. A generator can also accumulate every record internally, eliminating the intended benefit. No blanket speed or memory claim is justified. Lesson 12.02 will compare equivalent consumption workloads and measure allocation behavior.

Resource ownership is separate from iterator exhaustion. A file is an iterable iterator over lines, but the caller must ensure it is closed. If you already have a file handle, process it inside its existing `with` scope rather than returning a generator that depends on a file that has already closed. Conversely, do not assume a generator holding an open file will release it immediately when the consumer breaks. Normal exhaustion, explicit closure and garbage collection are different events. Keep this first lesson's generators resource-free; 12.06, 12.07 and 12.08 implement deterministic cleanup in depth.

A production stream additionally needs limits, explicit error policy, monitoring, ownership and possibly backpressure across asynchronous or distributed boundaries. Ordinary Python generators alone provide none of those guarantees. They provide a synchronous pull interface; a caller can decide when to pull again. Do not consume an unknown-length source with `list()` or an unbounded loop without a justified termination strategy.

## 12. Testing the contract, not the implementation

Write expected values before running the implementation. Test via public operations rather than `_position`, so that replacing a class by an equivalent generator does not break tests merely because its internal structure differs.

### Demonstration I — runnable standard-library test suite

Save the complete block as `test_iteration.py` in the disposable workspace and run `python test_iteration.py` or `python -m unittest -v test_iteration.py`. The class and function are small self-contained fixtures for verification; they do not require any earlier temporary files.

```python
import unittest
from collections.abc import Iterator
from typing import Self

class CountUp:
    def __init__(self, limit: int) -> None:
        if type(limit) is not int:
            raise TypeError("limit must be an int, not bool")
        if not 0 <= limit <= 1000:
            raise ValueError("limit must be between 0 and 1000")
        self._limit = limit
        self._position = 0

    def __iter__(self) -> Self:
        return self

    def __next__(self) -> int:
        if self._position >= self._limit:
            raise StopIteration
        value = self._position
        self._position += 1
        return value

class Repeatable:
    def __iter__(self) -> Iterator[int]:
        return CountUp(2)

def traced_counts(events: list[str]) -> Iterator[int]:
    events.append("start")
    yield 1
    events.append("resume")
    yield 2
    events.append("end")

def failing_source() -> Iterator[int]:
    yield 1
    raise ValueError("synthetic failure")

class IterationTests(unittest.TestCase):
    def test_order(self) -> None:
        self.assertEqual(list(CountUp(3)), [0, 1, 2])

    def test_empty(self) -> None:
        self.assertEqual(list(CountUp(0)), [])

    def test_identity_and_exhaustion(self) -> None:
        it = CountUp(1)
        self.assertIs(iter(it), it)
        self.assertEqual(next(it), 0)
        for _ in range(2):
            with self.assertRaises(StopIteration):
                next(it)
        self.assertEqual(next(it, -1), -1)

    def test_independent_instances(self) -> None:
        a, b = CountUp(2), CountUp(2)
        self.assertEqual(next(a), 0)
        self.assertEqual(next(a), 1)
        self.assertEqual(next(b), 0)

    def test_repeatable(self) -> None:
        source = Repeatable()
        a, b = iter(source), iter(source)
        self.assertIsNot(a, b)
        self.assertEqual(next(a), 0)
        self.assertEqual(list(b), [0, 1])
        self.assertEqual(list(a), [1])
        self.assertEqual(list(source), [0, 1])

    def test_invalid_limit(self) -> None:
        with self.assertRaises(TypeError):
            CountUp(True)  # bool is a subtype of int, rejected by contract
        with self.assertRaises(ValueError):
            CountUp(-1)
        with self.assertRaises(ValueError):
            CountUp(1001)

    def test_lazy_execution(self) -> None:
        events: list[str] = []
        it = traced_counts(events)
        self.assertEqual(events, [])
        self.assertEqual(next(it), 1)
        self.assertEqual(events, ["start"])
        self.assertEqual(next(it), 2)
        self.assertEqual(events, ["start", "resume"])
        with self.assertRaises(StopIteration):
            next(it)
        self.assertEqual(events, ["start", "resume", "end"])
        self.assertEqual(list(it), [])

    def test_failure_propagates(self) -> None:
        it = failing_source()
        self.assertEqual(next(it), 1)
        with self.assertRaisesRegex(ValueError, "synthetic failure"):
            next(it, -1)
        with self.assertRaises(StopIteration):
            next(it)

    def test_early_break(self) -> None:
        it = CountUp(3)
        for _ in it:
            break
        self.assertEqual(list(it), [1, 2])

if __name__ == "__main__":
    unittest.main()
```

Expected result: nine tests pass (`OK`); the actual timing is environment-dependent. This is not evidence of your own completion until you run it. Introduce a single defect by changing `>=` to `>` in `__next__` of a disposable copy. Predict which tests will fail. Run the tests, save the failure, restore the original condition and rerun. Do not edit the expected values to make defective code pass. This mutation is bounded by the guard and the small fixtures; stop any unexpected hang.

If a trusted checker is already installed under the M08/M11 workflow, optionally run `python -m mypy --strict --python-version 3.13 test_iteration.py`. For this lesson, runtime behavior and interface reasoning are mandatory; formal checker verification of your typed implementation is also required if your approved stage policy demands it. Do not install unknown packages just to get a passing check. Record the checker version and actual diagnostics if you run it; a positive check is not a substitute for the runtime suite. For a separate negative fixture, try calling `next` on a variable typed `list[int]`: a static checker should reject the argument because it does not implement the iterator contract. Keep it outside the passing suite and compare the actual diagnostic to the intended error. Runtime Python likewise rejects the operation with `TypeError`. Do not run a deliberately invalid fixture as an ordinary passing program.

## 13. Debugging and code review

| Symptom | Likely cause | Investigation and repair |
|---|---|---|
| `TypeError` from `next(list)` | Passing an iterable rather than iterator | Obtain `it = iter(source)` once, then pull it. |
| `TypeError` from `iter(function)` | Passed the generator function, not its result | Call it with correct arguments; inspect the result. |
| Empty results on second pass | First consumer drained the iterator | Use a fresh replayable source or redesign as one pass. |
| Repeated first item | `iter(source)` recreated on every pull | Create one cursor outside the loop. |
| Last value duplicated / missing | Boundary error in `__next__` | Trace position and test limits 0, 1, 3. |
| Infinite sequence of `None` | `__next__` returns None at end | Raise `StopIteration` when exhausted. |
| `RuntimeError: generator raised StopIteration` | Unhandled `StopIteration` escaped the generator | Replace explicit termination with `return`; handle expected input exhaustion locally or use a `for`. |
| Unexpected exception on first/next pull | Generator body executes lazily | Inspect traceback at consumption point; verify input and error policy. |
| Generator appears to do nothing | Constructed but not consumed | Request a bounded number of outputs; do not confuse construction with execution. |
| Unexpected memory growth | Retained inputs, buffering, large records or output materialization | Inspect references and consumer behavior; measure in 12.02/M21. |
| Resource remains open after break | Early break is not deterministic cleanup | Review ownership and scope; study 12.08. |

Debug systematically: reproduce using the smallest finite fixture; distinguish creation from first pull; record identity and expected output sequence; inspect the cursor through a trace or public behavior; test a second independent traversal and an empty source; identify the contract violation before changing code. Avoid printing `list(it)` during diagnosis unless you deliberately intend to consume it. Keep intentional defects in disposable copies.

For code review, ask whether a custom class is necessary; whether `__iter__` returns a valid iterator; whether exhaustion stays permanent; whether a supposedly repeatable source produces independent cursors; whether invalid data is rejected at the correct time; whether consumption and resource ownership are documented; and whether tests distinguish genuine laziness from eager precomputation. A concise generator is not automatically better than a clear loop or list.

## 14. Guided practical lab — trace and verify

**Associated lesson:** 12.01. **Difficulty:** beginner → intermediate. **Prerequisites:** Sections 4–12; basic unit tests. **Tools:** Python 3.13, editor, standard library; no dependencies. **Purpose:** reproduce a protocol implementation, verify its behavior and understand independent cursor state before writing your own.

**Task:** use Demonstrations D, E, F and I in separate disposable scripts. Before execution write a predicted output/exception table for each. Run the scripts, compare observed output, then modify the CountUp limit to 0 and 1. Inspect two independent instances and one alias. Finally run the test suite and perform the prescribed boundary mutation.

| Acceptance ID | Scenario | Expected result |
|---|---|---|
| G01 | `CountUp(0)` | No values; repeated pulls signal exhaustion |
| G02 | `CountUp(1)` | Exactly 0 then permanent exhaustion |
| G03 | Two independent cursors | Advancing one leaves the other's first value unchanged |
| G04 | Alias to same cursor | Both names observe shared position |
| G05 | Generator constructed, then pulled | No body effects at construction, effects occur on demand |
| G06 | Bad constructor argument | Explicit TypeError or ValueError according to contract |
| G07 | Boundary defect injected, then repaired | At least one meaningful test fails, original suite passes after repair |

**Implementation guidance:** draw cursor state first; change one variable at a time; isolate the failing case rather than catching every exception. A useful hint is to compare the number of successful pulls to the size of the finite input. If exhausted output differs, check the guard before increment. If laziness fails, inspect whether code ran in a normal function rather than a generator body.

**Safety and limits:** common workspace rules in Section 3 apply; use at most 1,000 items, no external resources. Stop on unexpected nontermination. Restore the temporary copy and retain the before/after test output. No open resource needs special cleanup in this lab. Static checks are optional unless required by approved policy; record actual status separately.

**Deliverables:** predicted and actual traces, test output before defect/after defect/after repair, your explanation of shared versus independent state, one diagram and a short design note. **Mastery:** independently explain why `iter(it)` does not reset it and why a loop stops without exposing `StopIteration` to its caller in the ordinary exhaustion case.

## 15. Independent programming exercises (solutions intentionally withheld)

Use the following common exercise contract: Python 3.13, standard library only, bounded synthetic inputs (maximum 1,000 items, strings at most 200 characters), disposable workspace, no I/O or network, no elevated permissions. These are local scripts, not additions to the official project tree. Validate external inputs with explicit conditions and exceptions; annotations alone are not enforcement. Predict outputs and write tests before implementation. For each exercise record input, expected output, observed output, Python version, command, failures and corrective action. If a checker is available, check the annotated implementation; otherwise record checker verification as pending, not passed. Restore mutated copies and remove temporary files only within the chosen workspace. Do not read a complete solution from AI until you have attempted the task independently.

### E01 — Finite descending iterator (beginner/intermediate)

**Purpose and prerequisites:** Sections 5–7; object state, boundary checks, exceptions. Implement `Countdown(start: int)` as a custom iterator, returning `start, start-1, ... , 1`. Zero gives no values. Accept only built-in integers from 0 through 1,000 (reject `bool` and non-integers with `TypeError`, out-of-range integers with `ValueError`). Provide `__iter__` and `__next__` with type annotations. No prebuilt list, recursion or delegation to `range` for the cursor. Store per-instance state. Use `StopIteration` on every pull after exhaustion. Expected time O(n), bounded local state for the prescribed inputs.

**Examples and acceptance:**

| ID | Input / test | Expected |
|---|---|---|
| E1-1 | `list(Countdown(3))` | `[3, 2, 1]` |
| E1-2 | `Countdown(0)` | Empty; two successive pulls raise StopIteration |
| E1-3 | `Countdown(1)` | 1, then exhaustion |
| E1-4 | `Countdown(-1)`, `Countdown(1001)` | ValueError |
| E1-5 | `Countdown(True)`, `Countdown("3")` | TypeError |
| E1-6 | Two instances; advance A twice | B still yields its original starting value |
| E1-7 | `iter(a) is a` | True, no restart |

**Guidance:** define a remaining-count invariant; draw transitions; implement boundary guard and advancement separately. Hints in increasing specificity: (1) the remaining state determines the next value; (2) decide whether to decrement before or after saving the return value; (3) the terminal state must remain unchanged. Verify every acceptance row using public operations, including deliberate off-by-one mutation. If a static checker rejects the intentionally invalid input fixtures, keep those fixtures separate from positive checking. **Evidence:** code, tests, trace and complexity justification. **Mastery:** explain why resetting the cursor in `__iter__` breaks the single-pass contract.

### E02 — Repeatable identifier source (intermediate)

**Purpose and prerequisites:** Section 6 and 7.3, tuple/reference semantics and interface typing. Implement a `TicketIds` class representing a finite immutable snapshot of synthetic identifiers supplied as a tuple of strings. It must provide a fresh iterator per traversal; it is not itself an iterator. Validate a tuple of at most 1,000 nonempty strings of length up to 200, rejecting the wrong container or non-string element with TypeError and invalid length/empty string with ValueError. No implicit normalization or deduplication; duplicate identifiers are retained. Do not expose a mutating API. A separate custom cursor is optional; prefer delegating to the built-in tuple iterator when sufficient.

| ID | Input / test | Expected |
|---|---|---|
| E2-1 | `("T1", "T2", "T1")` | Two full traversals both yield the same ordered values |
| E2-2 | Create A and B, advance A twice | B begins at T1; A has one value left |
| E2-3 | `()` | Two fresh empty traversals |
| E2-4 | list instead of tuple; tuple with integer | TypeError |
| E2-5 | `("",)` or overlong identifier | ValueError |
| E2-6 | `next(source)` | TypeError: source is not an iterator |

**Guidance:** draw the source and two separate cursors; decide which object owns position. Hints: (1) immutable snapshot and cursor are different responsibilities; (2) iterator creation belongs in `__iter__`. Do not call `list()` inside every `__iter__`. Analyze validation time O(n) plus string checks, existing tuple storage O(n) references, and constant additional state for each built-in cursor under bounded element sizes. Test interleaving, order, duplicates and invalid data. **Evidence:** implementation, acceptance results, diagram and a short decision note on delegation versus a custom class. **Mastery:** demonstrate that repeatability is a behavioral promise beyond `Iterable[T]`.

### E03 — Lazy even-number generator (intermediate)

**Purpose and prerequisites:** Sections 8–10, functions, arithmetic and exceptions. Implement `even_values(values: Iterable[int]) -> Iterator[int]`. Yield even integers in order, including negative even numbers and zero. Validate each encountered item: only built-in `int` is accepted; `bool`, floats and text raise TypeError at consumption time. Do not build a list, sort, count or consume input at generator construction. A malformed item must not silently terminate or be skipped. Use a finite test source that records each pull; do not catch broad exceptions. The function borrows the iterable, does not manage its lifetime, and is resource-free for these fixtures.

| ID | Input / test | Expected |
|---|---|---|
| E3-1 | `[1, 0, -2, 3, 4]` | `[0, -2, 4]` |
| E3-2 | `[]`, `[1, 3]` | No results |
| E3-3 | Instrumented source `[1, 2, 4]`; construct generator | 0 pulls |
| E3-4 | First pull in E3-3 | Yields 2, source has 2 pulls |
| E3-5 | Next pull in E3-3 | Yields 4, source has 3 pulls |
| E3-6 | Source `[2, True, 4]` | First pull 2; second raises TypeError; subsequent pull signals exhaustion |
| E3-7 | Consume same generator twice | Second consumption empty |

**Guidance:** define the predicate and error policy separately; sketch the pull path; use an instrumented generator with a simple counter or event list as the independent test source. Hints: (1) an output is needed only when a matching record is encountered; (2) validation must occur before applying the predicate; (3) no accumulator of yielded values is required. Full processing O(n) for bounded integers; the time to next match varies. The instrumented test source may accumulate evidence but the production function must not. **Evidence:** implementation, tests, actual pull counts, invalid-item trace, rationale for lazy execution. **Mastery:** explain how the same function accepts a list and a single-pass iterator without requiring repeated iteration.

### E04 — Integrated lesson challenge: incremental quality summary (advanced within scope)

**Purpose and prerequisites:** Sections 9–12; synthetic structured records, typed functions and tests. Build two components: `valid_lengths(rows: Iterable[str]) -> Iterator[int]` and `summarize(lengths: Iterable[int]) -> tuple[int, int]`. The first lazily accepts records formatted `OK text` or `SKIP text` (split at whitespace once, with a nonempty message); yield the character length of the message for `OK`, ignore `SKIP`. A non-string row raises TypeError; unknown status or missing message raises ValueError at the pull that encounters it. The second consumes once and returns count and total of nonnegative built-in integers; wrong types raise TypeError, negative integers raise ValueError. Do not materialize outputs, perform a second pass or swallow upstream exceptions. The summary is returned only on successful completion. Caller owns source; all fixtures resource-free. This small exercise prepares the module project without implementing its full pipeline or timing decorator.

| ID | Input / condition | Expected |
|---|---|---|
| E4-1 | `['OK abc', 'SKIP z', 'OK xy']` | Lengths `[3, 2]`; summary `(2, 5)` using a fresh source |
| E4-2 | `[]` or all SKIP | Summary `(0, 0)` |
| E4-3 | `['OK a', 'BAD xyz']` | First length 1; next pull raises ValueError; summary over fresh source raises ValueError, no partial tuple |
| E4-4 | A non-string row after valid row | TypeError propagates when reached |
| E4-5 | Instrumented source, consume first output only | Only necessary rows are pulled |
| E4-6 | `summarize([1, -1])`, `summarize([True])` | ValueError, TypeError respectively |
| E4-7 | Single-pass source of valid lengths | Correct count and total, exhausted afterward |

**Guidance:** define contracts independently, test each component, then compose them. Hints: (1) one generator can transform a source without needing its size; (2) use two scalar accumulators in the summary; (3) validate before updating each accumulator. Draw source → transformation → consumer, with pull requests flowing opposite to values. Time O(total inspected text length + number of lengths); local retained space bounded by maximum record length plus scalar state, excluding inputs and results. Do not include real logs or identifiers. **Evidence:** annotated code, normal/boundary/failure tests, pull-count trace, a short architecture decision (lazy vs eager, consequences, revisit trigger) and independently explained trade-off. **Mastery:** implement a new status variant without AI and defend why a failed summary must not be mistaken for a successful partial result.

## 16. Industry applications and engineering boundaries

| Domain | Example application | What iteration enables | What remains outside this lesson |
|---|---|---|---|
| Software/backend engineering | Process returned records from a paginated source | Common consumer interface | Authentication, pagination retries, network timeouts |
| Data engineering | Read and transform records one at a time | Incremental ETL and lower avoidable buffering | Schema enforcement, distributed execution, delivery semantics |
| DevOps/SRE | Scan synthetic log events for errors | Early match, streaming aggregation | Log retention, live tailing, observability systems |
| ML engineering | Iterate examples from a training dataset | On-demand preprocessing and data delivery | Tensor batching, shuffling, workers, GPU scheduling |
| MLOps | Process evaluation results sequentially | Single-pass summaries | Experiment tracking, durable metrics and deployment |
| Generative AI | Consume chunks exposed by a synchronous streaming client | Incremental consumption of results | Provider APIs, tokenization, cancellation, async transport |
| Agent engineering | Iterate task outputs or event records | Common output contract for consumers | Workflow state, tool safety, retries, persistent orchestration |
| AI infrastructure | Analyze inference telemetry records | Bounded local transforms and aggregations | Distributed backpressure, monitoring, capacity planning |

These are illustrative application patterns, not claims that a Python generator automatically supplies scalable infrastructure. Choose the simplest correct abstraction, document the behavior and measure where performance matters.

### Curriculum handoff

This lesson prepares 12.02 (generator expressions, evaluation timing, memory measurements), 12.03 (delegation and pipeline composition), 12.08 (cleanup), and the Module 12 project `Projects/01-lazy-log-stream-and-timing-decorator.md`. It contributes directly to stage project `08-streaming-log-processing-toolkit/` (source traversal, parser, aggregation and stream tests), and also to `02-log-investigation-and-reliability-cli/`, `03-data-quality-and-transformation-pipeline/` and, indirectly, `10-production-python-application/`. Later DSA streaming/traversal tasks and M13 container design reuse the protocol. These are downstream uses, not additional requirements to implement today.

## 17. Knowledge assessment — attempt before execution

Write answers and predicted outputs independently. No answer key is supplied until after your attempt. Verify predictions with small scripts where relevant.

1. Why is `next([1, 2])` invalid while `for x in [1, 2]` is valid?
2. Explain the difference between a generator function, a generator object, an iterable container and a general iterator. Draw their relationships.
3. What do two successive calls to `iter()` on the same generator return? What does this mean for cursor ownership?
4. Predict the results of `a = iter([0, 1, 2]); b = a; next(a); next(b); list(a)`.
5. Why is `return None` not a correct end-of-stream signal in a custom `__next__`?
6. Trace the state of a generator containing two yields and a print after the second yield. When is the last print executed?
7. Why can a generator with a filter inspect more than one input for a single output?
8. A colleague says, “A generator always uses constant memory and runs faster than a list.” Give two counterexamples or limitations, and explain how you would test this claim fairly.
9. What happens if `StopIteration` escapes a generator body? How should a generator normally terminate instead?
10. A function receives `Iterable[int]` and computes a count in one pass and a sum in a second pass. Why is this contract unsafe for some inputs? Suggest two design alternatives without changing the required result.
11. What must a consumer do if it stops reading a resource-backed generator early? Which later lesson owns detailed cleanup?
12. Why does `isinstance(obj, Iterable)` not conclusively determine all supported iteration behavior?
13. Describe the invariants of E01, and prove that the terminal state does not yield another item.
14. Explain why two independent iterators over a mutable list do not constitute two independent snapshots.
15. When would you choose an iterator class over a generator function, and when would you choose a normal collection over either?

## 18. AI-assisted coding verification and independent defense

First complete the independent exercises unaided. If later using an AI coding tool for review, give it only synthetic fixtures and your stated interface contract, not secrets or real logs. Ask for possible counterexamples and review suggestions rather than blindly replacing the implementation. Independently inspect each suggested change: it must preserve permanent exhaustion, not hide validation failures, not introduce materialization or eager work and not weaken the tests. Do not run a suggested package installation, shell command or untrusted code just because an AI tool recommended it.

Use at least one test that you wrote from requirements before seeing the proposed change. Inject an off-by-one defect in an isolated copy and demonstrate that your test detects it; restore the code and rerun the full suite. For an independent defense, close the AI tool, implement a new finite iterator from memory, explain every state transition and write a failing-case test. Do not treat a generated explanation as your own mastery evidence.

## 19. Completion evidence and lesson gate

Record your evidence locally using the approved shared completion-evidence template if available; the following is a lesson-specific minimum, not a replacement for stage governance. Do not invent results or check items without evidence.

| Evidence ID | Required evidence | Learner result |
|---|---|---|
| L01 | Prerequisite diagnostic answers and remediation | Pending |
| L02 | Manual protocol trace, including identity and exhaustion | Pending |
| L03 | Custom iterator and repeatable-source exercises, acceptance tests | Pending |
| L04 | Generator execution trace and deferred work proof | Pending |
| L05 | E03/E04 behavior, negative and empty cases, complexity reasoning | Pending |
| L06 | Test run logs, intentional mutation failure and restored pass | Pending |
| L07 | Type contract explanation; actual checker result if applicable | Pending |
| L08 | Resource ownership and early termination explanation | Pending |
| L09 | Independent assessment and no-AI defense | Pending |

For each row record: date, your identifier, exact interpreter/version, OS, dependency/checker versions or not used, command, input fixture, expected result, actual result, test IDs, code path or commit if using Git, limitations and remediation. Record theoretical reasoning separately from actual measurements. Save outputs without secrets. A proposed lesson-level gate is all nine rows evidenced, all mandatory exercise acceptance cases passing, and at least 12 of 15 assessment answers correct with no critical misconception about exhaustion, lazy execution, repeatability or cleanup. This threshold is a local instructional criterion subordinate to the approved module/stage gate. A passing score cannot compensate for a failed critical test or fabricated evidence. If an item fails, revisit the indicated section, implement a fresh variant and rerun affected and regression tests. Do not mark the module complete based on this one lesson.

## 20. Key takeaways and next lesson

- An iterable supplies an iterator; an iterator manages one traversal and is itself iterable.
- A loop obtains an iterator, repeatedly requests the next item and stops on the exhaustion signal.
- A correctly implemented iterator never restarts after exhaustion. A repeatable source creates fresh traversals instead.
- A generator function creates a generator object whose execution proceeds on demand, retaining state between yields.
- Use natural completion or `return` in a generator; raise `StopIteration` in a custom non-generator `__next__` when done.
- Lazy evaluation changes when work occurs, not necessarily how much total work or memory is required. Resource cleanup is explicit and separate.
- Choose abstractions from consumer requirements, and test their observable contracts.

**Next lesson:** `02-generator-expressions-and-memory-tradeoffs.md`. Proceed after verifying this lesson's prerequisites and independent mastery and after the curriculum's applicable approval requirements are satisfied.
