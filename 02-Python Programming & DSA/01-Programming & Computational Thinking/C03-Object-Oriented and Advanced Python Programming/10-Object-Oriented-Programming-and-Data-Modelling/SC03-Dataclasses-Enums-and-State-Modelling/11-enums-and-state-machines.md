# 11 — Enums and State Machines

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `10-Object-Oriented-Programming-and-Data-Modelling/`  
**Subcategory:** `SC03-Dataclasses-Enums-and-State-Modelling/`  
**Position:** C03 11/69 · Module 10 11/18 · SC03 04/04  
**Baseline:** Python 3.13 · Standard library only · Suggested study time: 3–5 hours including practice.

## 1. Purpose and learning outcomes

In previous lessons you learned to represent a product as an object, keep its state consistent through methods, and use dataclasses to describe validated values. But a valid value is not necessarily a valid next value. Suppose an inventory record has a status of `NEW`. It might be reserved or cancelled. It cannot be sold directly under a policy that requires reservation first. `SOLD` is a perfectly valid status in the system, yet assigning it immediately would violate the business process.

This distinction is at the centre of this lesson:

- An enumeration defines the vocabulary of possible values.
- A state machine defines which changes are permitted, under which conditions, and what should happen to the associated data.

Imagine an ML training job with states queued, running, succeeded and failed. The service should not report a successful training run just because a client supplied the string `"succeeded"`. A transition to success must be justified by a permitted event, a currently running job, and the required success evidence. Similar problems occur in data ingestion, deployment pipelines, payment processing, inventory management and agent execution. All need a clear lifecycle, not merely an attractive list of status labels.

By the end of this lesson you should be able to:

1. Define an `Enum` with explicit, stable values; inspect members, names and values; distinguish member identity from raw-value equality.
2. Explain enum lookup, iteration, aliases, `@unique`, `auto()` and the appropriate use of `IntEnum`, `StrEnum`, `Flag` and `IntFlag`.
3. Translate business requirements into states, events, guards, actions, initial and terminal states, state diagrams and transition matrices.
4. Separate an invalid state representation from an invalid transition and an unsatisfied guard.
5. Implement both a pure transition function and a stateful or immutable domain model that rejects invalid operations without unintended mutation.
6. Validate input and output boundaries and serialize explicit values, not object representations or unstable generated codes.
7. Independently test all permitted and prohibited state/event combinations and relevant data conditions, explain failure behavior, and defend modelling decisions.

This is foundational, single-process, in-memory workflow design. Advanced formal state-machine theory, persistence, orchestration, event sourcing, transactions, distributed coordination, concurrency and agent frameworks belong to later modules and disciplines. This lesson does not implement the entire inventory project or an actual ML or agent runtime.

## 2. Prerequisites and admission diagnostic

The roadmap requires File 05 (encapsulation and composition), File 08 (dataclasses), conditions and dictionaries. File 09 adds useful validation and immutable snapshot skills; File 10 supplies context but its third-party library is not required here. Review C01 M02 (identity, equality and mutability), M03 (conditions), M04 (functions), M06 (exceptions and validation), M09 (basic unit testing), and M08 (environment setup).

| Diagnostic | Demonstrate without AI | Remediation |
|---|---|---|
| Identity versus equality | Create two equal dictionaries and an alias; explain `is` and `==`. | C01 M02, File 01 |
| Lookup | Map two tuple keys to results; handle an absent key deliberately. | C01 M02/M03 |
| Encapsulation | Write an operation rejecting negative stock without changing previous state. | [File 05](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) |
| Model invariants | Create a frozen record with `__post_init__`, reject bool as an integer, and use `replace` on a valid record. | [File 08](08-dataclasses-and-data-models.md), [File 09](09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) |
| Behavioral testing | Write an independent test for a successful operation and an exception, and verify that a failed operation preserves state. | M06/M09 |

Write the code, predict the outcome and check it. If a prerequisite is weak, revise its owning lesson before building the state machine. Generated file completion is not learner mastery.

## 3. Learning workflow, environment and safety

Use a supported patch release of Python 3.13. No third-party dependency or network connection is needed. In an authorized disposable working folder, check your interpreter and create an isolated environment:

```bash
python --version
python -m venv .venv
```

Use M08's operating-system-specific activation instructions (POSIX: `source .venv/bin/activate`; Windows: invoke `.venv\Scripts\python.exe` directly if activation is unavailable). Do not alter the machine's security policy. Run `python --version` again using the selected interpreter. Save each D01–D09 demonstration separately as `demo11.py`; run `python demo11.py`. D10 is self-contained: save as `test_states11.py` and run `python -m unittest -v test_states11`. The Python blocks are ordinary standalone scripts, not cumulative REPL fragments. Expected outputs below are learning targets; your own observed outputs belong in your evidence notes. A test summary's elapsed time will vary. Run in normal mode, not `-O`, so demonstration assertions are active. Runtime validation uses explicit exceptions, not assertions.

Use synthetic SKUs, at most 100 records per exercise, bounded quantities and short strings. Do not connect to a warehouse, real training pipeline, agent tool, database or paid service. No credentials, GPU, external I/O or background processes are required. Retain evidence in your own workspace; remove only temporary files you created when no longer needed. Avoid untrusted code execution and object deserialization. The JSON demo uses a small literal and is not an internet-facing parser.

For each demonstration: predict → hand-write → trace → run → compare → deliberately break one contract in a disposable copy → run independent tests → repair → explain. For independent exercises, write your transition matrix and expected outcomes before your implementation. Do not derive your expected answers by calling the same code under test.

## 4. Enumeration types from first principles

### 4.1 Why ordinary strings and integers are insufficient

Consider a string-valued state `"reserved"`. A typographical error `"resreved"` is still a legal Python string. A comparison against `"reserved"` simply evaluates false. Without an explicit check the program can silently take the wrong branch. Integers such as `0`, `1`, `2` have a similar problem: the meaning of each number depends on a convention, and accepting any integer accidentally admits undefined states.

An enumeration gives a finite, named domain of choices. Use it when the values are known and managed as part of the application's contract. It is not appropriate for open-ended values such as arbitrary customer names, user-created labels or product IDs. Those belong to validated strings, records or a data-driven registry.

Python's `enum` module is in the standard library. An enum class is defined using `class Name(Enum):`. Its member declarations associate symbolic names with values. You use `State.RESERVED` rather than an unqualified magic string or number. This provides meaningful names and a distinct runtime type, but does not automatically validate variables or enforce state changes.

| Term | Meaning | Example |
|---|---|---|
| Enumeration | Named domain of permitted choices | `StockState` |
| Member | An object belonging to the enumeration | `StockState.NEW` |
| Member name | Python identifier of the member | `"NEW"` |
| Member value | Associated underlying data | `"new"` |
| State | Current lifecycle position | `StockState.RESERVED` |
| Event | Occurrence or requested operation | `StockEvent.SELL` |
| Transition | Change allowed by the workflow | RESERVED → SOLD |
| Guard | Additional condition required for a transition | Requested units ≤ available units |
| Action | Update performed as part of a successful transition | Move reserved units into sold units |
| Invariant | Condition that must hold for every accepted snapshot | Reserved + sold ≤ initial units |

A member name and its underlying value are separate concepts. A developer may refactor the Python identifier while preserving a wire-format value; even such a refactor requires checking code that relies on `.name`. Do not persist `str(member)` by accident.

### D01 — Define and inspect an enumeration

```python
from enum import Enum

class StockState(Enum):
    NEW = 'new'
    RESERVED = 'reserved'
    SOLD = 'sold'
    CANCELLED = 'cancelled'

state = StockState.NEW
print(state)
print(state.name, state.value)
print(type(state).__name__)
print(isinstance(state, StockState))
print([member.value for member in StockState])
print(StockState('reserved') is StockState.RESERVED)
print(StockState['SOLD'] is StockState.SOLD)
```

Expected output:

```text
StockState.NEW
NEW new
StockState
True
['new', 'reserved', 'sold', 'cancelled']
True
True
```

Execution trace:

| Statement | Result |
|---|---|
| Class body | Four symbolic names and corresponding values are declared. |
| Class creation | Enum machinery builds the enumeration and member objects. |
| `state = StockState.NEW` | The name `state` refers to the existing NEW member. |
| `StockState('reserved')` | Looks up the member by its associated value, rather than constructing a fresh ordinary object. |
| `StockState['SOLD']` | Looks up a member by its declared name. |
| Iteration | Enumerates canonical members in definition order. |

### 4.2 What happens internally

Ordinary class creation, introduced in Files 01 and 02, is customized for enumerations. The metaclass `EnumType` (older name `EnumMeta`) manages creation of members, lookup and iteration over the enum class. Conceptually the enum owns a collection of member names and a way to resolve underlying values to members. During class creation the declared member definitions become member objects. Accessing the member attribute or looking up a matching value normally returns the existing member object. It is not the same as repeatedly calling a normal constructor to make distinct stock items.

```text
StockState (enumeration class)
    NEW ---------> [member: name=NEW, value='new'] <--- state
    RESERVED ----> [member: name=RESERVED, value='reserved']
    SOLD --------> [member: name=SOLD, value='sold']
    CANCELLED ---> [member: name=CANCELLED, value='cancelled']

StockState('new') ---- lookup ------> same NEW member
StockState['NEW'] ---- lookup ------> same NEW member
```

The drawing represents references and logical relationships, not a memory-layout diagram. It does not require knowing metaclass implementation details. The enum class is not the state of an individual inventory object. A thousand inventory objects can all refer to the same NEW member while retaining different SKUs and quantities. The member has no per-order quantity. Never attach mutable per-item state to an enum member: every reference to that member could observe the same mutation.

Use simple immutable values for members. Ordinary enum member names are intended to be stable constants, but Python's enums are not an access-control mechanism and mutable objects used as member values are still mutable. The ability to customize enum creation is beyond this lesson; advanced runtime mechanisms have their own modules.

## 5. Identity, equality, lookup, aliases and stable codes

### 5.1 Identity and equality

For an ordinary enum defined with no custom equality behavior, two references to the same member compare identical and equal. Distinct members do not compare equal. Members of different ordinary enum classes with the same underlying strings are not interchangeable. The enum member is not the underlying string. Ordinary enum members are hashable and useful as keys in sets and dictionaries. Do not depend on the exact integer returned by `hash()` across runs. Ordering is not implied by the declaration order; ordinary enums do not support `<` between members by default.

### D02 — Investigate identity, dictionary keys and lookup failures

```python
from enum import Enum

class State(Enum):
    NEW = 'new'
    DONE = 'done'

class OtherState(Enum):
    NEW = 'new'

print(State.NEW is State('new'))
print(State.NEW == State.NEW)
print(State.NEW == 'new', State.NEW == OtherState.NEW)
print({State.NEW: 'waiting'}[State('new')])
print('new' in State, isinstance('new', State))
for lookup in (lambda: State('NEW'), lambda: State['new'],
               lambda: State.NEW < State.DONE):
    try:
        lookup()
    except (ValueError, KeyError, TypeError) as error:
        print(type(error).__name__)
```

Expected output (Python 3.13):

```text
True
True
False False
waiting
True False
ValueError
KeyError
TypeError
```

The last three results have different causes. Value lookup cannot find uppercase `"NEW"`; name lookup cannot find lowercase `"new"`; ordering is not part of this ordinary enum's interface. The containment test is a subtle version-dependent trap. Python 3.12 and later permit value-based containment, so a true result for `'new' in State` does not prove it is a member object. On earlier Python versions the raw-value membership check raises `TypeError`. Validate the runtime type with `isinstance` or an explicitly chosen exact-type contract, not enum-class membership. Use `is` for known members of the same class, and never compare a raw string to a plain enum expecting equality.

The demonstration uses lambdas only to collect three tiny operations for exception comparison; functions as first-class objects were covered in M04. A production function should not swallow errors indiscriminately. At an input boundary, catch the specific exception you can translate and preserve the cause if useful.

### 5.2 Duplicate values and aliases

Distinct names with equal values can become aliases of one member, not independent states. Ordinary iteration skips aliases; `__members__` includes them. If your business treats two statuses as different, assigning them the same value can merge them accidentally. Use `@unique` to reject unintended aliases at class definition time. A purposeful alias can support a legacy Python name, but it does not automatically accept arbitrary legacy wire values.

### D03 — Aliases, uniqueness and generated values

```python
from enum import Enum, auto, unique

class LegacyState(Enum):
    DONE = 'done'
    COMPLETE = 'done'

print(LegacyState.COMPLETE is LegacyState.DONE)
print(LegacyState.COMPLETE.name)
print([member.name for member in LegacyState])
print(list(LegacyState.__members__))

try:
    @unique
    class InvalidState(Enum):
        NEW = 'new'
        OTHER = 'new'
except ValueError as error:
    print(type(error).__name__)

class InternalChoice(Enum):
    FIRST = auto()
    SECOND = auto()

print([member.value for member in InternalChoice])
```

Expected output:

```text
True
DONE
['DONE']
['DONE', 'COMPLETE']
ValueError
[1, 2]
```

`auto()` delegates value generation to the enum machinery. In simple ordinary enums it produces successive integers beginning at 1. `Flag` uses separate powers of two and `StrEnum` generates lowercase names. The default ordinary-enum generation rule changed in Python 3.13 for cases involving explicitly supplied values. Avoid mixing generated and incompatible explicit values. For purely internal choices with no persisted values, automatic values can be convenient. For durable interfaces use explicit values and a compatibility policy. Reordering or adding automatically numbered members can change the data meaning. Explicit string codes are easier to inspect, but renaming them still breaks clients unless you migrate.

Do not infer progress from member values or declaration position. A lifecycle may branch, retry, or cancel. Even numeric stages cannot express all permitted transitions through a simple comparison. Treat terminal state and allowed changes as separate explicit rules.

## 6. Specialized enumeration types: choose intentionally

| Type | Relationship to underlying type | Suitable scenario | Risk |
|---|---|---|---|
| `Enum` | Distinct member type | Domain lifecycle, mutually exclusive states | Explicit conversion required at transport boundaries |
| `IntEnum` | Also an `int` | Interoperate with established integer codes | Raw integer equality, cross-enum equality and dictionary key collisions can erase domain distinctions |
| `StrEnum` | Also a `str` | Interoperate with existing string interfaces | Equality with raw strings; string operations usually return ordinary strings |
| `Flag` | Bitwise combinations of flags | Multiple independent capabilities | A combination is not a single exclusive workflow state |
| `IntFlag` | Integer-compatible flags | Legacy integer masks | Unknown bits can be retained by default; validate boundary explicitly |

`IntEnum` and `Enum` have been available since Python 3.4; `Flag`, `IntFlag` and `auto()` since 3.6; `StrEnum` since 3.11. Use these specialized types only when compatibility or combinations are part of the requirements. Do not choose `IntEnum` merely to save typing an explicit conversion. Its equality can make two unrelated integer-compatible codes compare equal. Similarly, `StrEnum` can be accepted in many APIs expecting strings, but exact-type checks can reject it. Convert explicitly using `str(member)` or `.value` where the intended interface requires the raw value.

### D04 — Compare specialized enumeration behavior

```python
from enum import Enum, IntEnum, StrEnum, Flag, IntFlag, auto

class Plain(Enum):
    READY = 'ready'

class TextCode(StrEnum):
    READY = 'ready'

class ExitCode(IntEnum):
    OK = 0

class OtherCode(IntEnum):
    UNKNOWN = 0

class Capability(Flag):
    READ = auto()
    WRITE = auto()

class LegacyMask(IntFlag):
    READ = 1
    WRITE = 2

print(Plain.READY == 'ready', TextCode.READY == 'ready')
print(isinstance(TextCode.READY, str), type(TextCode.READY.upper()).__name__)
print(ExitCode.OK == 0, ExitCode.OK == OtherCode.UNKNOWN)
print(type(ExitCode.OK + 1).__name__)
print(len({ExitCode.OK: 'exit', OtherCode.UNKNOWN: 'other'}))
combined = Capability.READ | Capability.WRITE
print(Capability.READ in combined, combined.value)
try:
    Capability(4)
except ValueError:
    print('unknown Flag bit rejected')
print(LegacyMask(4).value)
```

Expected output:

```text
False True
True str
True True
int
1
True 3
unknown Flag bit rejected
4
```

`|` combines independent bit flags: 1 and 2 form the mask 3. The flag-membership syntax checks whether a flag's bits are present in a combination. Full bitwise reasoning belongs to DSA. Default `Flag` rejects undefined bits; default `IntFlag` can preserve them. Other boundary modes exist, but this lesson does not require customizing them. Arithmetic with an `IntEnum` returns an ordinary integer in this demonstration. String operations on a `StrEnum` can discard enum membership. The dictionary shows why using numeric compatibility classes as distinct domain keys can be hazardous.

For the inventory workflow choose plain `Enum`: one exclusive status at a time, explicit serialization, and no accidental acceptance of raw strings as domain states. Separate enums represent states and events even when their labels appear similar.

## 7. From state labels to a state machine

### 7.1 State validity is not transition validity

Consider a record with a `state` field. Even a dataclass annotated `state: State` accepts a raw string unless explicit runtime validation is added. And even if the type is correct, `State.DONE` might be inappropriate as a next state. Distinguish the following checks:

| Check | Question | Failure example |
|---|---|---|
| Representation validation | Is the input a known wire value? | `"dnoe"` |
| Runtime domain type | Is the internal object a member of the required enum? | A raw `"done"` string |
| Transition validity | Is this event allowed from the current state? | Finish a job that already finished |
| Guard validity | Are additional requirements met? | Reserve 6 units when only 5 are available |
| Invariant validity | Is the resulting data consistent? | State RESERVED with zero reserved units |

A state machine is a model that responds to events based on its current state. A small workflow can be described by a set of states S, a set of events E, an initial state, a set of terminal states, and a partial transition relation. For a deterministic table in this lesson, each state/event pair has at most one target. A pair with no target is rejected. Guards may further restrict otherwise permitted transitions. Associated numeric data make the model richer than a simple finite-state automaton; we use a practical extended state model rather than formal automata proofs.

A transition request can be reasoned about as:

```text
(current state, associated data, event, payload)
    -> validate types and payload
    -> resolve allowed state/event edge
    -> check guard conditions
    -> compute candidate state and candidate data
    -> validate resulting invariants
    -> return/commit candidate OR reject without changes
```

Event means an attempted or observed occurrence, not a new state supplied by a client. Use event names such as `RESERVE`, `SELL`, `CANCEL` rather than methods that accept any destination status. In this lesson a caller supplies a command-like event. Real systems may distinguish commands from recorded facts; that architecture belongs to later disciplines.

### D05 — Original roadmap example: finish exactly once

```python
from enum import Enum

class State(Enum):
    NEW = 'new'
    DONE = 'done'

def finish(state):
    if state is not State.NEW:
        raise ValueError('invalid transition')
    return State.DONE

assert finish(State.NEW) is State.DONE
print(finish(State.NEW).value)
for invalid in (State.DONE, 'new'):
    try:
        finish(invalid)
    except ValueError as error:
        print(str(error))
```

Expected output:

```text
done
invalid transition
invalid transition
```

This preserves the roadmap's minimal example. `finish` is a pure function: it computes the next member rather than modifying an object. Notice that the same simple error handles both wrong type and illegal transition. Larger public APIs often benefit from separate error categories; we introduce those next. A caller must store the result if its state is to advance. `finish(State.NEW)` can be called repeatedly with the same old input; purity alone does not provide exactly-once execution of a real operation. The title describes the permitted transition in a sequence, not a distributed execution guarantee.

## 8. Model a business workflow before writing code

### 8.1 Requirements for a single-lot inventory workflow

We will design an intentionally bounded educational model: one identified stock lot, one reservation lifecycle, and a fixed initial stock quantity. The lot may contain more units than are reserved. It is **not** the entire warehouse aggregate, does not accept new deliveries, and cannot run two independent reservations on the same lot. The broader inventory project will define its own reservation and stock rules. This example uses SOLD as the terminal completed state (the later project may call it FULFILLED).

Rules:

1. A new lot has zero reserved and sold units. Initial stock is an exact integer between 0 and 10,000. Zero is allowed; reserving from a zero-unit lot is not.
2. A NEW lot may reserve a strictly positive integer amount up to its available stock or cancel without reserving.
3. A RESERVED lot may sell all of its reserved units or cancel, releasing them. It cannot reserve again, partially sell or sell more than reserved.
4. SOLD and CANCELLED are terminal for this lifecycle. They reject every further event. Repeated requests are not idempotent successes under this policy.
5. There is no arbitrary public `set_state` operation. A legal snapshot is not proof that its history was legal. The transition method governs changes for this API.
6. On failure, the prior snapshot remains unchanged. No external effects occur in the lesson.

### 8.2 Draw the lifecycle

```text
                      RESERVE(n) [0 < n <= available]
        NEW ------------------------------------------> RESERVED
         |                                                  |  |
         | CANCEL                                           |  | SELL
         |                                                  |  v
         |                                             CANCEL  SOLD [terminal]
         |                                                  |
         +-----------------------> CANCELLED <---------------+
                                    [terminal]
```

The arrows represent permitted directions, not elapsed time or how objects are stored. No arrow from either terminal state means no further event is permitted. An alternative business might allow restocking after cancellation; that would require a changed policy and tests, not just an enum member assignment.

### 8.3 Derive the full transition matrix

| Current state | RESERVE(n) | SELL | CANCEL |
|---|---|---|---|
| NEW | RESERVED, subject to guard | Reject | CANCELLED |
| RESERVED | Reject | SOLD | CANCELLED |
| SOLD | Reject | Reject | Reject |
| CANCELLED | Reject | Reject | Reject |

This matrix has 4 × 3 = 12 state/event pairs. There are four permitted edges before considering data guards and eight rejected pairs. There may be many inputs per edge: testing one positive reservation is not sufficient. The RESERVE guard adds negative, zero, bool, float, excessive quantity and exact-availability cases. SELL and CANCEL reject supplied quantities because those events use the existing state, not a caller-supplied adjustment.

### 8.4 Decide the associated data and invariants

Let T be initial stock, R reserved stock and S sold stock. Available A = T − R − S; physical on-hand in this simplified model is T − S. `total` in our code means initial capacity, not current on-hand. For every snapshot:

- T, R and S are exact integers in 0..10,000; R + S ≤ T.
- NEW and CANCELLED: R = S = 0.
- RESERVED: R > 0 and S = 0.
- SOLD: R = 0 and S > 0.

| Event | Precondition | Resulting data |
|---|---|---|
| RESERVE(n) | NEW and 0 < n ≤ A | R = n; S = 0; T unchanged |
| SELL | RESERVED, no payload | S = old R; R = 0; T unchanged |
| CANCEL | NEW or RESERVED, no payload | R = S = 0; T unchanged |

Derive the arithmetic independently. With five units initially, reserving three leaves two available but five on-hand. Selling the reserved three leaves two on-hand and two available. Cancelling the reservation instead releases the three, leaving five available. Cancellation does not invent stock because it can occur only before sale. All legal changes conserve the total: available + reserved + sold = initial quantity.

### D06 — Implement the state/event table alone

```python
from enum import Enum, unique

@unique
class State(Enum):
    NEW = 'new'
    RESERVED = 'reserved'
    SOLD = 'sold'
    CANCELLED = 'cancelled'

@unique
class Event(Enum):
    RESERVE = 'reserve'
    SELL = 'sell'
    CANCEL = 'cancel'

ALLOWED = {
    (State.NEW, Event.RESERVE): State.RESERVED,
    (State.NEW, Event.CANCEL): State.CANCELLED,
    (State.RESERVED, Event.SELL): State.SOLD,
    (State.RESERVED, Event.CANCEL): State.CANCELLED,
}

def next_state(state, event):
    if not isinstance(state, State) or not isinstance(event, Event):
        raise TypeError('state and event must be enum members')
    try:
        return ALLOWED[state, event]
    except KeyError as error:
        raise ValueError('illegal transition') from error

for state in State:
    row = []
    for event in Event:
        try:
            row.append(next_state(state, event).value)
        except ValueError:
            row.append('-')
    print(state.value, ' '.join(row))
```

Expected output (columns RESERVE, SELL, CANCEL):

```text
new reserved - cancelled
reserved - sold cancelled
sold - - -
cancelled - - -
```

The key `ALLOWED[state, event]` is a tuple key. It corresponds to one cell of the matrix. Missing keys represent forbidden edges, not a default destination. The code does not yet validate quantity or change any numeric data. It is useful to verify the topology first, then add guard and action logic. Here the dictionary is mutable by convention; do not change it at runtime. The final model uses a read-only mapping interface and does not retain a writable reference to the source dictionary. Neither approach protects against hostile in-process Python code.

## 9. Encapsulate transitions and validate before mutation

A public setter that checks only enum membership is insufficient. It permits a caller to jump from NEW to SOLD. A class with domain operations or a single explicit `apply(event, payload)` method can centralize the transition logic. Keep one responsibility: enforce lifecycle and data consistency. A parser, database adapter or network client is a separate concern. Use exceptions to signal rejected operations instead of silently returning an apparently successful result.

For a simple mutable model, validate all conditions before altering fields. For more complex updates, compute candidate values first; partial changes can otherwise leak through if an exception occurs between assignments. An immutable value model returns a candidate snapshot; a caller explicitly replaces its reference only after success. That simplifies local rollback reasoning but cannot undo external I/O or stop two callers from working with stale snapshots.

### D07 — A small mutable ML-job example with a guard

```python
from enum import Enum

class JobState(Enum):
    QUEUED = 'queued'
    RUNNING = 'running'
    SUCCEEDED = 'succeeded'

class Job:
    def __init__(self):
        self._state = JobState.QUEUED
        self._artifact = None

    @property
    def state(self):
        return self._state

    @property
    def artifact(self):
        return self._artifact

    def start(self):
        if self._state is not JobState.QUEUED:
            raise ValueError('cannot start')
        self._state = JobState.RUNNING

    def succeed(self, artifact):
        if self._state is not JobState.RUNNING:
            raise ValueError('cannot finish')
        if type(artifact) is not str or not 1 <= len(artifact) <= 64 or not artifact.strip():
            raise ValueError('artifact label required')
        self._artifact = artifact
        self._state = JobState.SUCCEEDED

job = Job()
try:
    job.succeed('model-v1')
except ValueError:
    print(job.state.value, job.artifact)
job.start()
try:
    job.succeed('')
except ValueError:
    print(job.state.value, job.artifact)
job.succeed('model-v1')
print(job.state.value, job.artifact)
```

Expected output:

```text
queued None
running None
succeeded model-v1
```

This example demonstrates named events (`start`, `succeed`) rather than a generic dispatcher. The guard checks a synthetic artifact label, not whether a real file exists or a real model was trained. Before successful completion, both attribute assignments are local and follow all validation. Do not interpret the two assignments as atomic under concurrency. The properties communicate a public read interface, not a security boundary. An external caller could still bypass conventions; the contract governs ordinary use of the API. Real job failure, cancellation, retries and durable artifacts require additional explicit requirements.

### 9.1 Error policy

In the final model `TypeError` means a wrong kind of value (for example a bool passed as a quantity or a string passed as an event), `ValueError` means a value fails a semantic constraint, and `TransitionError` (a `ValueError` subclass) means the edge is forbidden. A valid edge with insufficient available stock raises `ValueError`. Error precedence is intentional: check the event type, then the state/event pair, then the payload. If multiple faults coexist the first detected failure is reported. An API could instead choose a structured result object for anticipated business rejections, provided it never conflates failure and success. Document one policy and test it.

## 10. Serialization, external data and durable state contracts

A domain enum member is an internal object. An API, CSV row or JSON field typically transports a primitive. Explicitly convert at the boundary:

```text
external string -> validate exact type/size -> Enum(value)
                 -> validate record consistency -> internal snapshot
internal snapshot -> explicit projection -> member.value -> transport
```

Unknown codes must fail closed or be quarantined according to a documented policy. Do not silently map an unrecognized value to NEW, because that can reopen a completed workflow. Do not store Python `id()`, `hash()`, `repr()` or `auto()` numbering as an external identity. Do not execute a string to reconstruct a member. A code from the wire may be valid but an event still needs authorization and the current authoritative state. Encoding and decoding a snapshot do not validate its history.

### D08 — Convert explicitly to and from JSON-compatible primitives

```python
import json
from enum import Enum
from dataclasses import dataclass, asdict

class State(Enum):
    NEW = 'new'
    DONE = 'done'

@dataclass(frozen=True)
class Record:
    state: State

    def __post_init__(self):
        if type(self.state) is not State:
            raise TypeError('State member required')

    def to_wire(self):
        return {'state': self.state.value}

    @classmethod
    def from_wire(cls, data):
        if type(data) is not dict or set(data) != {'state'}:
            raise ValueError('expected state field only')
        raw = data['state']
        if type(raw) is not str:
            raise TypeError('state code must be text')
        if len(raw) > 16:
            raise ValueError('state code too long')
        return cls(State(raw))

record = Record(State.NEW)
try:
    json.dumps(asdict(record))
except TypeError:
    print('plain enum needs conversion')
payload = json.dumps(record.to_wire())
print(payload)
print(Record.from_wire(json.loads(payload)) == record)
for bad in ({'state': 'NEW'}, {'state': 1}):
    try:
        Record.from_wire(bad)
    except (ValueError, TypeError) as error:
        print(type(error).__name__)
```

Expected output:

```text
plain enum needs conversion
{"state": "new"}
True
ValueError
TypeError
```

The generated dataclass initializer does not enforce `state: State`; our hook does. `asdict` does not automatically make every field JSON serializable. Explicit projections make intended external fields visible and avoid leaking unrelated data. A `StrEnum` or `IntEnum` can be handled as its underlying type by many serializers; that convenience does not eliminate the need to specify a stable contract. `from_wire` here expects an already decoded small dict. It does not handle duplicate keys in raw JSON, document-size limits before decoding, malicious custom objects, authentication or storage. Use input-size limits, explicit schema/version handling and validated decoding at the actual application boundary (M06/M07 and later security modules). Our examples use only known local literals.

For a future migration, decide whether older consumers can read new states, how deprecated values are mapped, and whether current records must be migrated first. Add a compatibility test for old stored values. A valid string accepted by version 2 may be unknown to version 1. Do not change an existing code's meaning without reviewing all producers and consumers. If domain vocabulary changes frequently without a software release, a validated data-driven state registry may fit better than a fixed enum.

## 11. D09 — Build the validated inventory lifecycle

### 11.1 Design responsibilities

The following complete program connects the previous concepts. `StockState` and `StockEvent` represent the vocabulary. `_ALLOWED` owns the transition topology. `StockLot` is a frozen value describing one lot at one point in time. Its `apply` method validates requests and returns a new snapshot. `from_wire` and `to_wire` explicitly cross the representation boundary. There is no live inventory repository and no global mutable quantity. The same SKU may appear in two snapshots with different states; value equality is not a statement of business identity.

```text
Caller holding snapshot A
       |
       | apply(StockEvent.RESERVE, units=3)
       v
StockLot.apply --> _ALLOWED (state/event rule lookup)
       |            |
       |            +--> target state or TransitionError
       v
guard checks -> dataclasses.replace -> __post_init__ invariant checks
       |
       +--> snapshot B (success) or exception (A unchanged)

A: sku=A-1, total=5, reserved=0, sold=0, NEW
B: sku=A-1, total=5, reserved=3, sold=0, RESERVED
```

Use plain enum types with explicit strings and uniqueness checking. Use exact integer checks to exclude bool (a subclass of int). In this teaching contract SKU is a nonempty ASCII string of at most 32 characters drawn from uppercase letters, digits and hyphens; it must begin with a letter or digit. No implicit normalization: invalid input is rejected. `units` is permitted only for RESERVE; omission is represented by `None`. This policy is local to the exercise. A real inventory model may use different SKU and quantity restrictions.

```python
from dataclasses import dataclass, replace
from enum import Enum, unique
from types import MappingProxyType

MAX_UNITS = 10_000

@unique
class StockState(Enum):
    NEW = 'new'
    RESERVED = 'reserved'
    SOLD = 'sold'
    CANCELLED = 'cancelled'

@unique
class StockEvent(Enum):
    RESERVE = 'reserve'
    SELL = 'sell'
    CANCEL = 'cancel'

class TransitionError(ValueError):
    pass

_ALLOWED = MappingProxyType({
    (StockState.NEW, StockEvent.RESERVE): StockState.RESERVED,
    (StockState.NEW, StockEvent.CANCEL): StockState.CANCELLED,
    (StockState.RESERVED, StockEvent.SELL): StockState.SOLD,
    (StockState.RESERVED, StockEvent.CANCEL): StockState.CANCELLED,
})

def checked_quantity(value, label):
    if type(value) is not int:
        raise TypeError(f'{label} must be an exact integer')
    if not 0 <= value <= MAX_UNITS:
        raise ValueError(f'{label} outside supported range')
    return value

@dataclass(frozen=True, kw_only=True)
class StockLot:
    sku: str
    total: int
    state: StockState = StockState.NEW
    reserved: int = 0
    sold: int = 0

    def __post_init__(self):
        if type(self.sku) is not str:
            raise TypeError('sku must be text')
        if (not 1 <= len(self.sku) <= 32
                or self.sku[0] == '-'
                or any(c not in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-'
                       for c in self.sku)):
            raise ValueError('invalid sku')
        if type(self.state) is not StockState:
            raise TypeError('state must be a StockState member')
        checked_quantity(self.total, 'total')
        checked_quantity(self.reserved, 'reserved')
        checked_quantity(self.sold, 'sold')
        if self.reserved + self.sold > self.total:
            raise ValueError('allocated stock exceeds total')
        if self.state in (StockState.NEW, StockState.CANCELLED):
            consistent = self.reserved == 0 and self.sold == 0
        elif self.state is StockState.RESERVED:
            consistent = self.reserved > 0 and self.sold == 0
        elif self.state is StockState.SOLD:
            consistent = self.reserved == 0 and self.sold > 0
        else:
            raise ValueError('unsupported stock state')
        if not consistent:
            raise ValueError('state and quantities are inconsistent')

    @property
    def available(self):
        return self.total - self.reserved - self.sold

    @property
    def on_hand(self):
        return self.total - self.sold

    def apply(self, event: StockEvent, *, units=None):
        if type(event) is not StockEvent:
            raise TypeError('event must be a StockEvent member')
        try:
            target = _ALLOWED[self.state, event]
        except KeyError as error:
            raise TransitionError('event not allowed in current state') from error
        if event is StockEvent.RESERVE:
            amount = checked_quantity(units, 'units')
            if not 0 < amount <= self.available:
                raise ValueError('reservation must be positive and available')
            return replace(self, state=target, reserved=amount)
        if units is not None:
            raise ValueError('unexpected units for event')
        if event is StockEvent.SELL:
            return replace(self, state=target, reserved=0, sold=self.reserved)
        return replace(self, state=target, reserved=0)

    def to_wire(self):
        return {'sku': self.sku, 'total': self.total,
                'state': self.state.value, 'reserved': self.reserved,
                'sold': self.sold}

    @classmethod
    def from_wire(cls, data):
        if type(data) is not dict:
            raise TypeError('record must be a dictionary')
        if (len(data) != 5 or any(type(key) is not str or len(key) > 16
                                  for key in data)
                or set(data) != {'sku', 'total', 'state', 'reserved', 'sold'}):
            raise ValueError('unexpected or missing fields')
        raw = data['state']
        if type(raw) is not str:
            raise TypeError('state code must be text')
        if len(raw) > 16:
            raise ValueError('state code too long')
        return cls(sku=data['sku'], total=data['total'], state=StockState(raw),
                   reserved=data['reserved'], sold=data['sold'])

new = StockLot(sku='A-1', total=5)
reserved = new.apply(StockEvent.RESERVE, units=3)
sold = reserved.apply(StockEvent.SELL)
cancelled = reserved.apply(StockEvent.CANCEL)
for snapshot in (new, reserved, sold, cancelled):
    print(snapshot.state.value, snapshot.available, snapshot.on_hand,
          snapshot.reserved, snapshot.sold)
try:
    reserved.apply(StockEvent.RESERVE, units=1)
except TransitionError as error:
    print(type(error).__name__)
print(StockLot.from_wire(sold.to_wire()) == sold)
```

Expected output (state, available, on-hand, reserved, sold):

```text
new 5 5 0 0
reserved 2 5 3 0
sold 2 2 0 3
cancelled 5 5 0 0
TransitionError
True
```

### 11.2 Walk through the implementation

`@unique` rejects aliases. `_ALLOWED` is a mapping proxy around a newly created dictionary, exposing lookup without ordinary mutation. A global name can still be rebound by trusted program code; this is not hostile-code isolation. The table covers only the four allowed edges. Missing edges do not have a fallback state.

`checked_quantity` returns the original valid integer. Separating this logic avoids accidentally accepting bool in one method but rejecting it elsewhere. `__post_init__` verifies types and the range before evaluating sums and state-specific rules. The default state is an enum member, not an empty string. No per-instance mutable defaults are used. `available` and `on_hand` are computed from the same authoritative fields rather than stored and manually synchronized.

When `new.apply(StockEvent.RESERVE, units=3)` is executed:

| Step | Values/operation | Why it matters |
|---|---|---|
| 1 | `self` refers to NEW snapshot with total=5 | The source of the transition is current domain data, not a destination chosen by the caller. |
| 2 | Event is a `StockEvent` | Raw strings or members of another enum cannot masquerade as valid events. |
| 3 | Lookup `(NEW, RESERVE)` | Target is RESERVED. |
| 4 | Validate units=3, then 0 < 3 ≤ 5 | A legal edge still needs a legal amount. |
| 5 | `replace` requests state=RESERVED, reserved=3 | Uses generated initialization for a new record, leaving the previous one untouched. |
| 6 | Hook verifies all invariants | Total=5, reserved=3, sold=0 are consistent. |
| 7 | Return the new snapshot | Caller can decide whether to use this snapshot. |

SELL moves the previous reserved amount to sold, not a caller-supplied number. CANCEL removes the reservation without changing sold count; the table guarantees it cannot be used after a sale. If the table or action logic is changed, construction validation provides a second line of defense against inconsistent quantities, but cannot detect every illegal history. For example, a direct constructor with state=SOLD, sold=2 and total=5 passes snapshot invariants. That is necessary for legitimate restoration of existing records, not proof that the sale event occurred. Restrict snapshot restoration to trusted records in a real system; callers who should be allowed only to request an operation must not be granted arbitrary restoration access.

### 11.3 References, mutation and business identity

```text
name new ------> StockLot snapshot A (NEW, 5, 0, 0)
name reserved -> StockLot snapshot B (RESERVED, 5, 3, 0)
name sold -----> StockLot snapshot C (SOLD, 5, 0, 3)
name cancelled -> StockLot snapshot D (CANCELLED, 5, 0, 0)

The snapshots share the immutable SKU string where Python chooses to reuse it.
All RESERVED snapshots reference the same StockState.RESERVED member.
The four snapshots are separate values, not four reservations in one warehouse.
```

The diagram is conceptual; exact string object reuse is not required. Frozen dataclasses prevent normal assignment to fields, not all conceivable mutation techniques. This model uses only simple immutable field values under its contracts. Even so, clients must not mutate enum members or bypass normal dataclass restrictions. If mutable containers are added later, revisit File 09's ownership and shallow-freeze rules. If a caller holds an alias to the original snapshot, replacing its own reference will not change the aliased original.

### 11.4 Reason about correctness and cost

A state/event table with E defined edges uses storage proportional to E (not necessarily all |S| × |E_events| pairs). Hash-based lookup on fixed, hashable enum keys has expected constant cost under ordinary dictionary assumptions, not an unconditional worst-case guarantee. The demonstration has exactly four edges. Checking a SKU takes time proportional to its length (bounded by 32 here), and integer arithmetic is bounded by the chosen range. `replace` constructs one new fixed-size record and reruns validation; for a generalized record with F fields, the work to build it includes processing those fields and all validation work. It is not a deep copy. The old snapshot remains allocated while reachable; retaining H fixed-size snapshots requires O(H) record storage, aside from shared immutable references. No exact byte-size or speed improvement is claimed. Exhaustively checking the topology requires |S| × |E_events| cases; data conditions add further cases, so a topology matrix is necessary but not sufficient for full correctness.

The invariant proof for this small model is local: the initializer establishes a valid starting snapshot, and each allowed operation constructs a snapshot that satisfies the same invariant. RESERVE moves available quantity to reserved without changing the sum; SELL transfers reserved quantity to sold; CANCEL returns the reservation to available. Rejection leaves the input unchanged. This proves a property of the stated operations under their assumptions, not that a warehouse cannot oversell across two processes.

## 12. D10 — Test the workflow, not just the enumeration

A useful test suite must detect wrong target states, forgotten guards, lost quantity, mistaken terminal behavior and incorrect input conversion. Before running code, write a matrix from the requirements, not from `_ALLOWED`. Tests that iterate over `_ALLOWED` and then assert that `_ALLOWED` agrees with itself would not find an accidentally missing edge. The suite below uses a separate literal expected matrix, fixed input fixtures and explicit numeric expectations. It is a standalone block containing the same implementation as D09; in real project code import the model from its module instead of duplicating it. The repetition here makes each teaching block independently runnable.

```python
from dataclasses import dataclass, replace
from enum import Enum, unique
from types import MappingProxyType

MAX_UNITS = 10_000

@unique
class StockState(Enum):
    NEW = 'new'
    RESERVED = 'reserved'
    SOLD = 'sold'
    CANCELLED = 'cancelled'

@unique
class StockEvent(Enum):
    RESERVE = 'reserve'
    SELL = 'sell'
    CANCEL = 'cancel'

class TransitionError(ValueError):
    pass

_ALLOWED = MappingProxyType({
    (StockState.NEW, StockEvent.RESERVE): StockState.RESERVED,
    (StockState.NEW, StockEvent.CANCEL): StockState.CANCELLED,
    (StockState.RESERVED, StockEvent.SELL): StockState.SOLD,
    (StockState.RESERVED, StockEvent.CANCEL): StockState.CANCELLED,
})

def checked_quantity(value, label):
    if type(value) is not int:
        raise TypeError(f'{label} must be an exact integer')
    if not 0 <= value <= MAX_UNITS:
        raise ValueError(f'{label} outside supported range')
    return value

@dataclass(frozen=True, kw_only=True)
class StockLot:
    sku: str
    total: int
    state: StockState = StockState.NEW
    reserved: int = 0
    sold: int = 0

    def __post_init__(self):
        if type(self.sku) is not str:
            raise TypeError('sku must be text')
        if (not 1 <= len(self.sku) <= 32
                or self.sku[0] == '-'
                or any(c not in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-'
                       for c in self.sku)):
            raise ValueError('invalid sku')
        if type(self.state) is not StockState:
            raise TypeError('state must be a StockState member')
        checked_quantity(self.total, 'total')
        checked_quantity(self.reserved, 'reserved')
        checked_quantity(self.sold, 'sold')
        if self.reserved + self.sold > self.total:
            raise ValueError('allocated stock exceeds total')
        if self.state in (StockState.NEW, StockState.CANCELLED):
            consistent = self.reserved == 0 and self.sold == 0
        elif self.state is StockState.RESERVED:
            consistent = self.reserved > 0 and self.sold == 0
        elif self.state is StockState.SOLD:
            consistent = self.reserved == 0 and self.sold > 0
        else:
            raise ValueError('unsupported stock state')
        if not consistent:
            raise ValueError('state and quantities are inconsistent')

    @property
    def available(self):
        return self.total - self.reserved - self.sold

    @property
    def on_hand(self):
        return self.total - self.sold

    def apply(self, event: StockEvent, *, units=None):
        if type(event) is not StockEvent:
            raise TypeError('event must be a StockEvent member')
        try:
            target = _ALLOWED[self.state, event]
        except KeyError as error:
            raise TransitionError('event not allowed in current state') from error
        if event is StockEvent.RESERVE:
            amount = checked_quantity(units, 'units')
            if not 0 < amount <= self.available:
                raise ValueError('reservation must be positive and available')
            return replace(self, state=target, reserved=amount)
        if units is not None:
            raise ValueError('unexpected units for event')
        if event is StockEvent.SELL:
            return replace(self, state=target, reserved=0, sold=self.reserved)
        return replace(self, state=target, reserved=0)

    def to_wire(self):
        return {'sku': self.sku, 'total': self.total,
                'state': self.state.value, 'reserved': self.reserved,
                'sold': self.sold}

    @classmethod
    def from_wire(cls, data):
        if type(data) is not dict:
            raise TypeError('record must be a dictionary')
        if (len(data) != 5 or any(type(key) is not str or len(key) > 16
                                  for key in data)
                or set(data) != {'sku', 'total', 'state', 'reserved', 'sold'}):
            raise ValueError('unexpected or missing fields')
        raw = data['state']
        if type(raw) is not str:
            raise TypeError('state code must be text')
        if len(raw) > 16:
            raise ValueError('state code too long')
        return cls(sku=data['sku'], total=data['total'], state=StockState(raw),
                   reserved=data['reserved'], sold=data['sold'])


import unittest
from dataclasses import FrozenInstanceError

class StockLotTests(unittest.TestCase):
    def setUp(self):
        self.new = StockLot(sku='A-1', total=5)

    def test_all_state_event_pairs(self):
        S, E = StockState, StockEvent
        # Independent fixture states: no dependency on apply() to construct them.
        fixtures = [self.new,
                    StockLot(sku='A-1', total=5, state=S.RESERVED, reserved=3),
                    StockLot(sku='A-1', total=5, state=S.SOLD, sold=3),
                    StockLot(sku='A-1', total=5, state=S.CANCELLED)]
        expected = [
            [(S.RESERVED, 2, 0), None, (S.CANCELLED, 0, 0)],
            [None, (S.SOLD, 0, 3), (S.CANCELLED, 0, 0)],
            [None, None, None],
            [None, None, None],
        ]
        for before, row in zip(fixtures, expected):
            for event, result in zip((E.RESERVE, E.SELL, E.CANCEL), row):
                with self.subTest(state=before.state, event=event):
                    original = before.to_wire()
                    units = 2 if event is E.RESERVE else None
                    if result is None:
                        with self.assertRaises(TransitionError):
                            before.apply(event, units=units)
                    else:
                        after = before.apply(event, units=units)
                        self.assertEqual((after.state, after.reserved, after.sold), result)
                        self.assertEqual(after.total, 5)
                        self.assertEqual(after.sku, 'A-1')
                        self.assertEqual(after.available + after.reserved + after.sold, 5)
                        self.assertIsNot(after, before)
                    self.assertEqual(before.to_wire(), original)

    def test_reserve_then_sell(self):
        reserved = self.new.apply(StockEvent.RESERVE, units=3)
        sold = reserved.apply(StockEvent.SELL)
        self.assertEqual((reserved.available, reserved.on_hand), (2, 5))
        self.assertEqual((sold.available, sold.on_hand, sold.reserved, sold.sold), (2, 2, 0, 3))
        self.assertIs(sold.state, StockState.SOLD)
        self.assertEqual(self.new.available, 5)

    def test_cancel_releases_stock(self):
        reserved = self.new.apply(StockEvent.RESERVE, units=3)
        cancelled = reserved.apply(StockEvent.CANCEL)
        self.assertIs(cancelled.state, StockState.CANCELLED)
        self.assertEqual((cancelled.available, cancelled.on_hand, cancelled.reserved, cancelled.sold), (5, 5, 0, 0))
        self.assertEqual(reserved.reserved, 3)

    def test_reserve_exact_available(self):
        after = self.new.apply(StockEvent.RESERVE, units=5)
        self.assertEqual((after.available, after.reserved), (0, 5))
        maximum = StockLot(sku='MAX', total=10_000)
        self.assertEqual(maximum.apply(StockEvent.RESERVE, units=10_000).available, 0)

    def test_zero_and_excessive_reservation(self):
        for amount in (0, -1, 6, 10_001):
            with self.subTest(amount=amount), self.assertRaises(ValueError):
                self.new.apply(StockEvent.RESERVE, units=amount)
        empty = StockLot(sku='EMPTY', total=0)
        with self.assertRaises(ValueError):
            empty.apply(StockEvent.RESERVE, units=1)
        self.assertEqual(self.new.available, 5)

    def test_noninteger_reservation(self):
        for amount in (True, False, 2.0, '2', None):
            with self.subTest(amount=amount), self.assertRaises(TypeError):
                self.new.apply(StockEvent.RESERVE, units=amount)
        self.assertEqual(self.new.reserved, 0)

    def test_unexpected_payload(self):
        reserved = self.new.apply(StockEvent.RESERVE, units=2)
        for event in (StockEvent.SELL, StockEvent.CANCEL):
            with self.subTest(event=event), self.assertRaises(ValueError):
                reserved.apply(event, units=0)
        self.assertEqual(reserved.reserved, 2)

    def test_wrong_event_type(self):
        for event in ('reserve', StockState.NEW, None, 1):
            with self.subTest(event=event), self.assertRaises(TypeError):
                self.new.apply(event, units=1)

    def test_inconsistent_snapshots(self):
        S = StockState
        for state, reserved, sold in ((S.NEW, 1, 0), (S.NEW, 0, 1),
                                      (S.RESERVED, 0, 0), (S.RESERVED, 1, 1),
                                      (S.SOLD, 0, 0), (S.SOLD, 1, 2),
                                      (S.CANCELLED, 1, 0), (S.CANCELLED, 0, 1),
                                      (S.RESERVED, 6, 0)):
            with self.subTest(state=state, reserved=reserved, sold=sold):
                with self.assertRaises(ValueError):
                    StockLot(sku='A-1', total=5, state=state, reserved=reserved, sold=sold)
        with self.assertRaises(TypeError):
            StockLot(sku='A-1', total=5, state='new')

    def test_constructor_validation(self):
        for total in (True, 2.0, '5'):
            with self.subTest(total=total), self.assertRaises(TypeError):
                StockLot(sku='A-1', total=total)
        for total in (-1, 10_001):
            with self.subTest(total=total), self.assertRaises(ValueError):
                StockLot(sku='A-1', total=total)
        for sku in ('', '-A', 'a', 'A B', 'A' * 33):
            with self.subTest(sku=sku), self.assertRaises(ValueError):
                StockLot(sku=sku, total=5)
        with self.assertRaises(TypeError):
            StockLot(sku=4, total=5)

    def test_immutable_and_independent(self):
        other = StockLot(sku='B-1', total=7)
        with self.assertRaises(FrozenInstanceError):
            self.new.state = StockState.SOLD
        changed = self.new.apply(StockEvent.RESERVE, units=1)
        self.assertEqual(other.available, 7)
        self.assertEqual(self.new.available, 5)
        self.assertEqual(changed.available, 4)

    def test_wire_round_trip_and_owned_projection(self):
        sold = self.new.apply(StockEvent.RESERVE, units=2).apply(StockEvent.SELL)
        raw = sold.to_wire()
        self.assertEqual(raw, {'sku': 'A-1', 'total': 5, 'state': 'sold', 'reserved': 0, 'sold': 2})
        restored = StockLot.from_wire(raw)
        self.assertEqual(restored, sold)
        self.assertIs(restored.state, StockState.SOLD)
        raw['sold'] = 4
        self.assertEqual(restored.sold, 2)
        self.assertEqual(sold.sold, 2)

    def test_invalid_wire_records(self):
        base = {'sku': 'A-1', 'total': 5, 'state': 'new', 'reserved': 0, 'sold': 0}
        for updates in ({'state': 'unknown'}, {'state': 'NEW'}, {'state': 'x' * 17},
                        {'extra': 1}, {'reserved': 1}, {'total': -1}):
            with self.subTest(updates=updates), self.assertRaises(ValueError):
                StockLot.from_wire(base | updates)
        for updates in ({'state': StockState.NEW}, {'state': 1}, {'total': True}):
            with self.subTest(updates=updates), self.assertRaises(TypeError):
                StockLot.from_wire(base | updates)
        missing = base.copy()
        del missing['state']
        with self.assertRaises(ValueError):
            StockLot.from_wire(missing)
        with self.assertRaises(TypeError):
            StockLot.from_wire([])

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Expected result: 13 named tests pass, with the twelve state/event combinations verified by subtests. Elapsed time and test-run formatting can differ. No assertion failure or unexpected error should remain.

### 12.1 How to evaluate test effectiveness

Read the matrix before running the suite. For example, the fixed RESERVED fixture has reserved=3; the expected sale is sold=3, not simply an arbitrary nonzero value. A test deriving its expectation from the implementation's transition table would not detect a missing edge. A test checking only the type of the returned object could accept a wrong quantity or destination state. The suite tests preconditions, postconditions and original-state preservation.

In a separate copy, introduce these defects one at a time, without changing the tests:

- Change `(StockState.NEW, StockEvent.CANCEL)` to target `StockState.NEW`. Both states have zero allocated stock, so the resulting snapshot is still valid. A transition test must catch the wrong target.
- Change `type(value) is not int` to `not isinstance(value, int)` in `checked_quantity`. A Boolean is an integer subclass and the reservation check can otherwise accept it. Tests must detect this contract violation.

Record the failing test and exact reason, restore the implementation, and run the full suite again. An intentionally broken version is never the deliverable. Passing tests provide evidence for covered scenarios; they are not proof against all possible errors. Do not weaken the expected matrix to match an erroneous implementation.

### 12.2 Completeness review

| Coverage dimension | Evidence to look for |
|---|---|
| Every state/event pair | Twelve subtests, four allowed and eight rejected. |
| Guard boundaries | Zero, negative, exact availability, excess, maximum, wrong types. |
| Terminal state policy | All events rejected for both terminal states. |
| Data invariants | Construction rejects combinations inconsistent with state and allocation. |
| Local nonmutation | Original immutable snapshot remains unchanged after successful or rejected requests. No concurrency claim. |
| Wire boundary | Exact field set, known raw codes, invalid records, round-trip and independent returned dict. |
| Regression strength | Tests detect a valid-looking wrong destination and bool acceptance. |

## 13. Engineering choices, compatibility and troubleshooting

### 13.1 Choose the simplest model that preserves the contract

| Approach | Useful when | Limitation |
|---|---|---|
| Strings plus explicit checks | Tiny scripts or open-ended data controlled by a registry | Easy to confuse validated and unvalidated values |
| Plain enum alone | Categories with no lifecycle restrictions | Does not control transitions |
| `if`/`elif` pure transition function | Two or three straightforward operations | Harder to inspect a growing transition graph |
| Transition table + guards | Small finite lifecycle with branching | Table and action logic must stay consistent; complex guards still need code |
| Mutable class with domain methods | One well-defined owner, simple in-memory updates | Aliasing, partial update and later concurrency risks |
| Frozen snapshot plus `replace` | Explicit before/after values, local tests, audit-friendly reasoning | Must coordinate commits externally; extra snapshot construction and retained history cost |
| Dedicated workflow engine | Long-running, durable, distributed operations with retries and external effects | Infrastructure and operational complexity; outside this module |

Don't introduce one class per state merely because a pattern exists. File 06's polymorphism may be appropriate when behaviors differ substantially; File 12 reviews class responsibilities and refactoring, and Module 16 owns design patterns. For this example a table plus a small record is easier to audit. For a completely stateless classification task use a function; no state machine is necessary. If several independent dimensions change independently, separate models may reduce a combinatorial explosion of combined status labels. But separate dimensions still need cross-field invariants where their relationships matter.

### 13.2 Practical industry transfer

| Domain | Possible state vocabulary | Guard or critical design question |
|---|---|---|
| Backend order processing | NEW, RESERVED, SOLD, CANCELLED | A reservation must exist before sale. Do not confuse a status code with payment authorization. |
| Data engineering | RECEIVED, VALIDATED, REJECTED, PROCESSED | Processing requires a validated schema; rejection must preserve the reason. |
| DevOps/MLOps | STAGED, VERIFIED, DEPLOYED, ROLLED_BACK | Deployment requires verification evidence and authorization; rollback is an explicit edge. |
| ML engineering | QUEUED, RUNNING, SUCCEEDED, FAILED | Success requires valid result metadata; retries need explicit attempt identity. |
| LLM engineering | RECEIVED, RUNNING, COMPLETED, REJECTED | A completion must match the current request; token budget and result validation are independent constraints. |
| Agent engineering | PLANNED, AWAITING_APPROVAL, EXECUTING, COMPLETED, FAILED | Sensitive actions require verified authorization, not a model-generated approval string. |
| AI infrastructure | PENDING, ALLOCATED, RELEASED | Resource ownership and reclamation need real enforcement outside the label. |

These are illustrative design starting points, not claims that every production system follows these exact states. A workflow diagram cannot enforce access control, execute an external side effect or guarantee that every state reflects reality. Do not connect the exercises to real tools or production infrastructure.

### 13.3 Local correctness versus durable, concurrent correctness

Suppose caller X and caller Y both hold the same NEW snapshot with five units. Both can call RESERVE(5), and each can obtain a valid RESERVED snapshot. The model's invariant holds for each separate value. The shared external inventory would be overcommitted if both snapshots were treated as successful reservations. The design intentionally has no central commit mechanism. Likewise, calling SELL twice on two copies of an old RESERVED snapshot can produce two plausible results. Preventing those effects requires an authoritative state owner and a concurrency/transaction or version-check policy, plus explicit retry and idempotency rules. Those mechanisms are taught later; do not confuse frozen objects, table lookup or Python's execution model with transactional guarantees.

An idempotent operation has the same relevant effect when retried according to its contract. Rejecting duplicate events is different from returning a previous successful result. This lesson chooses rejection for all terminal-state events. A production service may accept duplicates by stable event ID, but must verify that the repeated request refers to the same authorized operation. Never infer exactly-once delivery from an enum. Similarly, a state transition and an external action (e.g. sending a notification or invoking a model) cannot be assumed to commit together just because they are in one method. If an external action fails, a deliberate recovery state or compensating behavior may be needed. Leave external effects out of this lesson.

### 13.4 Compatibility and internal mechanics boundaries

| Feature | Minimum Python version / note |
|---|---|
| `Enum`, `IntEnum`, `unique` | 3.4+ |
| `Flag`, `IntFlag`, `auto()` | 3.6+ |
| `dataclasses`, `replace`, frozen | 3.7+ |
| Dictionary union `a | b` | 3.9+ |
| Dataclass keyword-only option | 3.10+ |
| `StrEnum`, `FlagBoundary`, flag iteration | 3.11+ |
| Raw-value enum containment | 3.12+; previously raw membership raises TypeError |
| New alias-management methods and updated default `auto` generation | 3.13+; not required for this lesson |

The whole lesson targets Python 3.13. Documentation may cover a newer patch than your local interpreter. Record the actual version and test behavior instead of assuming that examples from a different version apply unchanged. Identity statements refer to members of the same enum class in the same runtime; redefining or reloading an enum creates a different class and different members. Do not pass object identities between processes. Enum iteration and class construction are documented behavior; exact hash values, memory layout and internal lookup implementation are not portable contracts. The advanced object model, type checker semantics and metaclasses belong to Modules 11, 13 and 26. No type checker is necessary here; annotations do not replace runtime checks.

### 13.5 Common defects and systematic debugging

| Symptom | Investigate | Repair/verification |
|---|---|---|
| `ValueError` on enum construction | Was `.name` sent instead of `.value`? Is case correct? | Compare the transport schema; test known and unknown codes. |
| `KeyError` on name lookup | Are you using `State['new']` instead of `State('new')`? | Use the correct lookup API. |
| `state == 'new'` unexpectedly false | Is state a plain Enum? | Compare with `StockState.NEW`; convert only at boundaries. |
| Duplicate states disappear from iteration | Are two values equal? | Inspect `__members__`; use `@unique` unless alias intentional. |
| Correct enum but illegal workflow jump | Does caller assign state directly? | Centralize transitions in an operation; test every prohibited edge. |
| Negative stock or inconsistent snapshot | Was guard or invariant omitted? | Inspect before/after quantities; validate types and sum; rerun tests. |
| Terminal state still accepts an event | Unexpected table entry or broad fallback branch? | Compare actual table with independent matrix. |
| String accepted as internal event | Using `in StockEvent` as a type check? | Validate type explicitly. |
| JSON encoder fails | Is there a plain enum member inside a dataclass dict? | Use explicit `.value` projection. |
| State appears to revert | Did the caller discard the returned replacement? | Trace reference assignments and keep the intended snapshot. |
| Two operations overcommit shared stock | Are both based on stale snapshots? | Identify missing authoritative commit policy; later concurrency work. |

Debug by reproducing the smallest input, inspecting the actual enum class, name and value, then recording the source state, event, payload, expected target and observed result. Print only bounded synthetic data. Avoid logging entire real records or confidential artifacts. Do not catch a broad exception to force a fallback state. Fix the first violated assumption, rerun the specific failing test, then the full suite. Record exact input and the diff. A state machine should not secretly move to NEW as an error-recovery default.

## 14. Guided practical coding exercises

### Shared exercise protocol

All six exercises (G01–G03 and I01–I03) belong to this lesson and assume the admission checks in §2. Use local Python 3.13 and `enum`, `dataclasses` and `unittest` as needed; no external packages, services or credentials. Use small synthetic identifiers of at most 32 characters, short status strings and at most 100 records or event steps. Inputs are already decoded primitive values unless otherwise specified. Validate runtime contracts explicitly; optional annotations are for readability, not a static-checking gate. No external resource is acquired, so no application resource-cleanup code is required. Work in separate scratch files; keep tests independent of implementation, record version and command outputs, clean up only your own temporary copies. Use the given contracts, not a guessed production domain. For each exercise submit a short requirements note, diagram/table as appropriate, code, tests, expected-versus-actual trace, one defect/recovery record, and an independent explanation. For guided work hints are deliberately specific; independent work reduces scaffolding.

### G01 — Stable ingestion status vocabulary (beginner)

**Purpose:** Learn member lookup, identity, distinct domain type, aliases and explicit boundary conversion. Review §§4–6 and D01–D04. A local ingestion report accepts precisely `received`, `validated`, `rejected` as external values; its internal status must be a plain `IngestionState` member. No transition restrictions yet.

**Requirements:** Define a unique enum with RECEIVED, VALIDATED, REJECTED. Write a `parse_state(raw)` function that rejects non-exact strings with `TypeError`, overlong text and unknown values with `ValueError`. Maximum text length 16. Implement `state_code(state)` requiring an actual `IngestionState`, returning the stable value. Test each round trip; case is significant and no whitespace normalization is performed. Do not accept aliases or unknown values.

| Input | Expected result |
|---|---|
| `"received"` | `IngestionState.RECEIVED` |
| `"validated"` | `IngestionState.VALIDATED` |
| `"REJECTED"` or `" rejected "` | ValueError |
| `True` or `None` | TypeError |
| `"x" * 17` | ValueError |
| `state_code(IngestionState.REJECTED)` | `"rejected"` |
| `state_code("rejected")` | TypeError |

**Guided steps:** First define the enum, then enumerate its members, names and values. Draw the reference arrows from two parsed values to the same member. Add the parser, predict invalid-case exceptions, then write the exporter. Independently create another plain enum with the same underlying value and check rejection at the exporter. Inject an alias with the same underlying value and observe the class-definition error under `@unique`; remove it before final run.

**Graduated hints:** (1) Identify by value, not name. (2) Validate exact type and length before lookup. (3) Reuse `Enum(value)` rather than writing a custom string-to-member map. Debug any case mismatch by inspecting the input's representation. Complexity: bounded text checks and small lookup; do not benchmark. Acceptance: three successful round trips, all listed invalid cases plus unrelated enum rejection, no implicit fallback, and explain why `'received' in IngestionState` is not the right type check. Submit parser/export tests and the reference diagram.

### G02 — Add an event vocabulary and build a transition matrix (intermediate)

**Purpose:** Apply §§7–8 to a simple ingestion lifecycle using G01's vocabulary plus `PROCESSED`. Define a separate `IngestionEvent` enum with VALIDATE, REJECT and PROCESS. Initial state RECEIVED. Allowed transitions: RECEIVED + VALIDATE → VALIDATED; RECEIVED + REJECT → REJECTED; VALIDATED + PROCESS → PROCESSED; VALIDATED + REJECT → REJECTED. Both terminal states reject every event. No payload or external processing.

**Contracts:** `next_state(state, event)` returns a new enum member, requires actual enum types, raises `TypeError` for wrong types and `ValueError` for forbidden edges. The input enum remains unchanged. Draw a four-state diagram and write the 4×3 expected matrix independently before implementation. Use a dictionary of tuple keys or straightforward conditions; explain choice. Test all twelve pairs, including each terminal state's three rejected events. Verify that repeatedly passing an unchanged old state computes the same result but does not update any external system.

**Representative cases:** RECEIVED/VALIDATE → VALIDATED; VALIDATED/PROCESS → PROCESSED; VALIDATED/VALIDATE → rejection; REJECTED/PROCESS → rejection; raw string `"process"` → TypeError. Independently implement an event sequence driver that updates a local reference after success only and stops on the first invalid transition; demonstrate `[VALIDATE, PROCESS]` and `[PROCESS]` from RECEIVED. Limit to 20 events. The driver is a local loop, not a background worker. A missing table entry must never fall back to RECEIVED.

**Hints:** (1) Each row begins with the current state, not the target. (2) Put states and events in separate enums. (3) Test an independent list of outcomes and use `subTest`. Inject one extra edge from a terminal state, confirm the suite fails, restore and rerun. Lookup has expected constant cost for the fixed small table; a k-event trace performs O(k) transitions. Acceptance: complete matrix and both sequences, exact type rejection, terminal policy, no code-generated expected matrix. Submit a trace and the test failure/recovery evidence.

### G03 — Enforce an inventory guard and extend the evidence (challenge)

**Purpose:** Use D09–D10 to practise controlled change instead of copying an entire project. Work with the single-lot contract in §8. Add a `can_reserve(units)` query to the model without changing any existing `apply` behavior. The query is a read-only predicate: return `True` only when current state is NEW, units is an exact int and 0 < units ≤ available and ≤ 10,000; otherwise return `False`. It has no side effects and is not an authorization or concurrency mechanism. A negative answer gives no reason; the existing operation continues to report its documented exceptions.

**Input/output examples:** NEW total 5 with 5 → True; with 6, 0 or True → False; NEW total 0 with 1 → False; RESERVED with 1 → False; SOLD and CANCELLED with 1 → False. Wrong type must yield False rather than TypeError in the query only. `apply(RESERVE, units=True)` must still raise TypeError. Query does not create a snapshot.

**Guided steps:** Write an independent test table for all examples; then implement the query. Keep the original D10 suite unchanged and add a separate test class for the new behavior. Draw the dependency from the query to `state` and `available` without exposing mutable data. Compare duplicated guard logic versus a shared helper; if refactoring, preserve the original error precedence. Test a case where a valid query on an old NEW snapshot does not guarantee success against a newer RESERVED snapshot. No concurrency experiment is required.

**Hints:** (1) Predicate and command have different error contracts. (2) Short-circuit type validation before numeric comparisons. (3) The table edge alone is not a sufficient guard. Inject a query that accepts bool and show your new tests fail; restore. Acceptance: original tests still pass, all query cases pass, snapshot unchanged, no weakening of `apply`, independent explanation of stale-query risk. Submit the focused diff, new tests, and design decision. Cost is bounded local computation with no new snapshot allocation; no measured speed claim.

## 15. Independent coding exercises

These are independent implementation tasks, not additional worked solutions. Follow §14's shared protocol. Do not copy the inventory program and rename variables without deriving your own contracts. Make one reasonable design choice at a time, record it, then test it. The requirements are deliberately bounded so you can complete them without new frameworks.

### I01 — Evaluation run lifecycle (beginner)

**Objective:** Implement a pure enum-based state machine for a synthetic model evaluation run. Prerequisites: §§4–8, G01–G02.

**Problem:** The evaluator can be PENDING, RUNNING, PASSED or FAILED. It begins PENDING. Events are START, PASS and FAIL. START from PENDING reaches RUNNING. PASS and FAIL from RUNNING reach their corresponding terminal states. Everything else is forbidden. Both terminal states reject repeated completion. There is no score payload, retry, actual evaluation or external resource.

**Interface and constraints:** Choose plain enums with explicit lowercase wire values and uniqueness. Implement `transition(state, event)` accepting only the corresponding enum members; wrong types raise TypeError and prohibited pairs raise ValueError. `decode_state(value)` accepts only exact strings of length at most 16; unknown codes and overlong strings raise ValueError. Write an independent matrix and a short event-sequence driver that starts at PENDING and advances a local variable after success. A failed step must leave the last valid state in the driver; document whether the driver reports an error or returns a partial trace. Limit sequences to 20 steps.

| Representative input | Expected observation |
|---|---|
| PENDING + START | RUNNING |
| RUNNING + PASS | PASSED |
| RUNNING + FAIL | FAILED |
| PENDING + PASS | Reject |
| PASSED + START | Reject |
| decode_state(`"running"`) | RUNNING member |
| decode_state(`"RUNNING"`) | Reject |

**Hints (use progressively):** Identify terminal states first; then draw the graph; only if stuck, represent a pair as a tuple key. Do not test by importing the implementation table. Include all twelve pairs, valid and invalid wire codes, incorrect enum types and sequences with a failed step. Complexity: one bounded lookup per transition, O(k) trace for k steps if stored. Deliver one Python module and tests, diagram, 12-cell expected matrix and trace. Acceptance: all three allowed edges and all nine forbidden pairs tested; no default jump; explicit code conversion; explain enum member identity and why repeated evaluation of a pure function is not exactly-once external execution.

### I02 — Dataset ingestion batch (intermediate)

**Objective:** Combine a validated frozen dataclass and explicit transition guards. Prerequisites: File 09, §§8–12, G03.

**Problem:** A synthetic ingestion batch has `batch_id`, fixed `expected_rows`, `accepted_rows` and status RECEIVED, VALIDATED, REJECTED or PROCESSED. When created through the normal start interface it is RECEIVED with zero accepted rows. It can VALIDATE with a row count equal to expected rows, or REJECT. A VALIDATED batch can PROCESS (no payload) or REJECT. REJECTED and PROCESSED are terminal. A rejection is allowed even when the batch is empty; empty batches are valid when validated with zero rows. No real data, file, or ingestion job is executed.

**Functional contract:** Use exact integers in 0..100 for row counts, excluding bool. `batch_id` is exact nonblank text of length 1..32 with no surrounding whitespace. Define invariants: RECEIVED and REJECTED have zero accepted rows; VALIDATED and PROCESSED have accepted_rows equal to expected_rows. Choose a frozen record that checks these invariants at initialization. `apply(event, *, rows=None)` returns a new snapshot: VALIDATE requires an exact int matching expected_rows; PROCESS and REJECT accept no non-None payload; REJECT clears accepted rows. Type errors are distinct from semantic ValueError; illegal edges raise a ValueError subclass. Use the same error precedence as D09. Define an explicit `to_wire()` projection and `from_wire(data)` accepting exactly the four named fields with a known string status code. No arbitrary coercion. Restoring a snapshot is not replaying a valid history.

| Example | Expected behavior |
|---|---|
| Start batch B1 with 4 expected rows | RECEIVED, 0 accepted |
| VALIDATE with 4 | VALIDATED, 4 accepted |
| PROCESS from VALIDATED | PROCESSED, 4 accepted |
| REJECT from VALIDATED | REJECTED, 0 accepted |
| VALIDATE with 3, True, or missing | Reject, original unchanged |
| PROCESS from RECEIVED | Reject |
| Start empty batch; VALIDATE with 0 | VALIDATED, 0 accepted |
| Restored PROCESSED with 2 accepted of 4 | Reject |

**Independent design tasks:** Draw the model diagram, derive an invariant per state, define every cell of the matrix and implement your model. Choose a table or conditional logic and justify the choice. Separate transport conversion from transitions. Test 12 pairs, empty and max counts, invalid types and ranges, payload rules, incorrect restoration, unchanged original values and two independent batches. Introduce one defect that clears no accepted rows on REJECT and another that accepts a wrong type; demonstrate detection and restore. Hints: first ask what information belongs to a snapshot, not an enum member; next derive numeric postconditions from the chosen edge; finally use replacement if you need guidance on preserving immutability. Debug by comparing snapshot tuples before and after each event. Costs scale with number of retained snapshots and fixed fields; no network, large arrays or actual pipeline. Deliver requirements, code, tests and a brief comparison with a mutable model. Acceptance: every edge and guard correctly enforced, all tests pass after restoration, valid round trip and documented data limits.

### I03 — Local inference request lifecycle with token budget (challenge)

**Objective:** Design a small domain workflow with a meaningful cross-field constraint, explicit terminal behavior and an external boundary. Prerequisites: Files 05, 08–10 and this lesson. No LLM API, GPU or actual inference is required; all token counts are synthetic integers, not tokenizer measurements.

**Problem:** A request has `request_id`, `budget`, `used`, `status`. Statuses: RECEIVED, RUNNING, COMPLETED, CANCELLED, FAILED. Events: START, COMPLETE, CANCEL, FAIL. Initial status RECEIVED with used=0. START from RECEIVED reaches RUNNING. CANCEL from RECEIVED or RUNNING reaches CANCELLED. COMPLETE and FAIL from RUNNING reach their matching terminal state. COMPLETED, CANCELLED and FAILED are terminal. No retries or partial streaming updates. Budget is a positive exact integer ≤10,000; used is an exact integer in 0..budget. RECEIVED, RUNNING, CANCELLED and FAILED require used=0; COMPLETED requires a recorded usage count, which may be zero. This simplified count describes only a reported successful result, not provider billing or actual resources consumed by failed requests. Do not use it to calculate bills or claim cost savings.

**Interface:** Design either an immutable snapshot with `apply` or a mutable model with public event methods and a separately testable transition function. For grading, expose a common operation accepting an event member and optional `tokens` payload. COMPLETE requires exact int tokens in 0..budget; all other events reject non-None tokens. Wrong type raises TypeError, illegal edge raises a documented ValueError subclass, invalid range/payload raises ValueError. Validate state consistency at construction and parsing; exact type and bounded nonblank `request_id` of at most 32 characters. Export an explicit primitive record with the four named fields; reject unknown/missing fields, wrong enum codes and inconsistent values when restoring. If you choose mutation, rejection must preserve every existing field. Document the precise API and error precedence.

| Scenario | Required outcome |
|---|---|
| R1 budget 100; START; COMPLETE(75) | COMPLETED, used=75, remaining budget=25 (computed) |
| R2 budget 100; START; COMPLETE(101) | Reject, RUNNING with used=0 |
| R2; COMPLETE(True) while RUNNING | Reject, unchanged |
| R2; CANCEL | CANCELLED, used=0 |
| R2; START after cancellation | Reject |
| R3 budget 1; START; COMPLETE(0) | COMPLETED, used=0 |
| R4 budget 10; START; FAIL | FAILED, used=0 |
| Restored CANCELLED with used=1 | Reject |

**Independent tasks:** Derive all 20 matrix cells (five permitted edges, fifteen forbidden). Specify the fields, guards and invariants before implementation. Build a second fixture with a distinct request ID to detect shared-state leakage. Show a stale-snapshot example in a local simulation without real concurrency and explain which later engineering mechanism would be necessary to guarantee authoritative commits. Test exact budget, zero, bool, negative, over-budget, invalid codes, error payloads and terminal rejection. Add one independent test for a wrong-but-valid destination state and one for a missing budget guard. Keep your original tests unchanged during defect injection. Write a short architecture decision comparing an enum-only approach, table, mutable object and immutable snapshot. Do not introduce a workflow engine, provider client, database or external action.

**Hints:** Model lifecycle and quantities as different dimensions; define allowed edges before applying arithmetic; choose one authoritative state representation. If stuck, write a single valid trace and work backwards to invariants. Submit the matrix, implementation, tests, actual trace, documented limitations and short rationale. Acceptance: all 20 pairs and all named data cases independently tested, invalid transitions preserve prior state, explicit serialization, two independent requests, and ability to defend the design without AI. Complexity is based on a fixed small state table and bounded payloads; no benchmarking or external cost.

## 16. Knowledge assessment and AI-assisted coding verification

### 16.1 Retrieval and reasoning questions

First answer without AI or code execution. Then check using a tiny local experiment or the lesson. The question bank is a formative assessment, not the later module-wide practice file.

1. What is the difference between an enum class, a member, its name and its value?
2. Why do `StockState('new')` and `StockState['NEW']` return the same member in D01, but `StockState('NEW')` fails?
3. Why is `'new' in StockState` true in Python 3.13 even though `isinstance('new', StockState)` is false?
4. What happens if two ordinary enum names have equal values? When would `@unique` be appropriate?
5. Why choose plain Enum rather than IntEnum or StrEnum for a strict lifecycle domain? When is Flag a better choice?
6. Can a dataclass field annotation ensure a member is assigned at runtime? Can a valid member establish a legal transition?
7. Explain state, event, guard, action and invariant using RESERVE.
8. How many state/event pairs are in the inventory matrix? Which are permitted before guards? What do terminal rows contain?
9. Why do both total and on-hand exist conceptually, and how are available, reserved, sold and on-hand related in this example?
10. Why must the tests check a valid-looking wrong target such as NEW → NEW under CANCEL, even though the snapshot invariant holds?
11. Why serialize `.value` rather than `repr`, `hash` or autogenerated integer numbering? What does a round-trip test fail to prove?
12. Why do two valid replacements derived from one stale snapshot not guarantee safe concurrent reservations? What additional ownership policy is needed?

Review guidance: look for type-versus-value distinctions in questions 1–5, independent state-versus-transition reasoning in 6–10, and transport and concurrency boundaries in 11–12. A memorized definition without an example is insufficient. Explain one counterexample for each group. Complete answers to the independent implementation tasks are intentionally withheld.

### 16.2 Independent execution-tracing challenge

Without running D09, start with `StockLot(sku='TRACE', total=4)`. Apply RESERVE(2), then attempt RESERVE(1) on the latest snapshot, then CANCEL on the latest valid snapshot, then attempt SELL. For each step record source state, event, guard result or illegal edge, expected exception type (if any), target state, available, on-hand, reserved and sold. Retain the original reference and the first successful replacement and predict what their values are at the end. Next construct a new lot with the same fields as the final cancelled snapshot using `from_wire`; predict identity and equality separately. Check the trace by independently writing a tiny script; do not just read D09 output. If your trace differs, isolate one operation and compare to the table and invariants. Record the corrected explanation.

### 16.3 Independent AI-code review protocol

If an AI assistant helps with an exercise, do not accept its claims as tests. First implement the requirements and expected matrix yourself. Use the assistant only for a focused review or a proposed small diff. Treat comments, code snippets, commands and dependencies from untrusted inputs as untrusted; do not run hidden or unnecessary commands. Inspect whether the suggested change:

- adds a raw-string fallback or converts unknown states to NEW;
- changes an allowed edge, weakens a guard, silently accepts bool, or makes terminal states mutable;
- edits, deletes or mocks tests to conceal failures, or derives expectations from the code under test;
- introduces unneeded packages, external calls, sensitive logging or broad exception suppression;
- claims atomicity, thread safety or verified state history without a mechanism.

Run the original tests and an independently written holdout trace the assistant has not seen. Inject one relevant defect into a disposable copy, verify a real assertion failure, restore, and rerun. Review the final diff; record the assistant's claim, your evidence and any correction. Explain each changed line and reimplement one transition without AI. A successful type checker, a plausible diagram or an AI-generated test count is not evidence of behavioral correctness. Use synthetic inputs only; no production credentials or records should be included in prompts or evidence.

## 17. Mastery gate and downstream learning

The following are lesson-level gates, not a claim of module completion. Every required item needs observable evidence; any critical invalid-state acceptance or unexplained test failure blocks mastery. Repeat the smallest failed activity, repair it, and rerun the relevant checks and full suite. Do not waive a failed criterion with a self-reported percentage.

| Gate | Required evidence | Remediation |
|---|---|---|
| E01 — Enumeration concepts | Define unique plain enum, demonstrate lookup by name/value, identity, equality, alias failure and wrong-type rejection without notes. | §§4–6, G01 |
| E02 — State model | Draw correct independent four-state inventory graph and 12-cell matrix, distinguish events, guards and terminal states. | §§7–8, G02 |
| E03 — Implementation | Hand-write a small transition function and one validated class/snapshot; explain state and data checks. | D05–D09 |
| E04 — Invariants and failure | Demonstrate legal reserve/sell/cancel and at least three invalid inputs; show original unchanged and stock conservation. | §§8,11–12 |
| E05 — Behavioral tests | Execute D10 and your own independent matrix tests; all allowed/forbidden pairs and data edge cases pass; one meaningful defect detected and restored. | §12, G03 |
| E06 — Transport boundary | Round-trip an explicit value projection; reject unknown code, wrong type and inconsistent restored state. | §10, I02 |
| E07 — Independent design | Complete I01–I03, including own implementation, tests and design rationale; explain decisions without AI. | §15 |
| E08 — Engineering trade-offs | Explain enum versus flag/strings, mutable versus immutable, stale-state limitations and theoretical complexity with a concrete example. | §13 |
| E09 — Evidence integrity | Record exact interpreter, commands, inputs, outputs, test results, failure/recovery and unresolved limitations; defend one changed operation independently. | §§3,14,16 |

Evidence record (fill in, do not copy invented results):

| Field | Your record |
|---|---|
| Interpreter/version and OS | |
| Workspace / source revision | |
| Diagrams and matrix location | |
| Test command and actual result | |
| Invalid input and expected/observed behavior | |
| Defect injection, failing test, repair and rerun | |
| Independent trace and explanation | |
| Outstanding limitations and remediation | |

A complete module project will integrate validated SKU/value objects, stock aggregates, a repository and a service. This lesson provides the state-transition vocabulary, invariant reasoning and independent matrix test method for [the inventory domain model project](../Projects/01-inventory-domain-model.md). In that project the actual stock and reservation rules must be specified separately; do not assume this single-lot example implements its entire contract. Module 11 will improve static interface descriptions; Module 13 will deepen object protocols; later concurrency, data and production modules handle authoritative persistence and distributed consistency. The next scheduled lesson is [File 12 — Class Design Review and Refactoring Checklist](../SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md). Review the previous class designs there for responsibilities, invariants, composition, failure behavior and small verified refactorings. Stop here until you can explain and implement the current topic independently.
