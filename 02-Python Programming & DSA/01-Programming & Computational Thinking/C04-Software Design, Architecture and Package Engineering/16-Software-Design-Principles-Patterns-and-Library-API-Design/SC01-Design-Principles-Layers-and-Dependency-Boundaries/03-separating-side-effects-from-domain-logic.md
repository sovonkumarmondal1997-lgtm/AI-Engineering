# 03 — Separating Side Effects from Domain Logic

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
> **Subcategory:** `SC01-Design-Principles-Layers-and-Dependency-Boundaries/`  
> **Lesson:** `16.03` | **Python teaching baseline:** 3.13 | **Level:** foundational → applied architectural reasoning

## 1. Purpose and learning path

In [16.02 — Separation of Concerns and Dependency Direction](02-separation-of-concerns-and-dependency-direction.md), you separated a report calculation from the mechanism that obtained its input. Now you will examine a more specific design question: **which operations should be permitted to interact with the outside world, and how can the decisions of your software remain independently testable?**

Suppose an ML evaluation script reads predictions from a file, calculates a quality metric, checks a threshold, writes an evaluation report and sends a notification. It may work, but testing the threshold should not require a real file, network connection or notification service. The threshold is a policy; fetching and delivering information are mechanisms. If you separate them carefully, you can test the policy with ordinary Python values and test the mechanisms where they actually interact with resources. The resulting software is easier to reason about, reproduce, review and change.

This is not a lesson about eliminating every side effect. Useful applications read, write and communicate. It teaches you to make those operations intentional, visible, bounded and verifiable. You will move a CSV report from a combined command-line implementation to a functional core and imperative shell, preserve its contract, and test both the calculation and real local adapters. Later you will use these same ideas in the plugin-based task runner project.

### 1.1 Outcomes

By the end, you should be able to:

- Explain domain logic, business rules, determinism, purity, external state, mutation and I/O, distinguishing hidden inputs from observable writes.
- Identify file, database, network, logging, clock and randomness dependencies in Python code and explain their operational risks.
- Transform a function that mixes calculation and external effects into a deterministic decision/calculation and a thin orchestration shell.
- Pass snapshots of time, random choices and configuration as values instead of reading them invisibly; explain when a callable is needed instead.
- Specify representation validation, domain invariants, error propagation and resource ownership.
- Write tests of pure behavior without mocking files, and separate adapter/CLI integration tests using temporary local files.
- Verify that a refactor preserves output, error classification and input immutability, and detect a deliberate behavioral defect.
- Explain where this architecture is useful, where a simple combined function is sufficient and where a more advanced boundary is warranted.

### 1.2 Prerequisite diagnostic and remediation

| Curriculum owner | You should already understand | Remediation before proceeding |
|---|---|---|
| C01 Module 01 | Inputs, outputs, preconditions and postconditions | Define the valid inputs and result of a sum of nonnegative numbers. |
| C01 Module 04, SC04 | Pure functions, side effects, object sharing, composition | Compare `sorted(values)` and `values.sort()` using two aliases. |
| C01 Module 02 | Lists, tuples, integers, strings, equality and mutability | Explain why a list argument can be changed through another reference. |
| C02 Module 06 | Exceptions, `raise`, `try/except`, context managers | Open a missing synthetic path; catch only the relevant exception. |
| C02 Module 07 | CSV, paths, standard streams, logging and CLI | Read a two-row CSV, distinguish stdout from stderr and inspect a process exit code. |
| C03 Modules 10–12 | Composition, typing, callable contracts and resource lifetime | Explain why an annotation is not an input validator and who closes a file. |
| C04 Module 08 | Imports, module execution, isolated environments | Import a module without running its command-line entry point. |
| C05 Module 09 | Tests and systematic debugging | Write an equality test and a specific exception test. |
| C04 16.01–02 | Coupling, cohesion, concerns and dependency direction | Draw arrows from a CLI to a pure calculation and an input source. |

Checkpoint (answer before reading): Does `print(sum(values))` make `sum` itself impure? No; the surrounding print is an effect. Can a pure function raise an exception? Yes, when its failure is specified and determined by its input without external effects. Does passing a file object as a parameter make a reader pure? No; the operation still consumes a resource and moves its position. If these distinctions are unclear, revisit Module 04 and Module 06.

### 1.3 Study sequence

Read Sections 2–6, predict each code example, then run the guided refactor in Sections 7–9. Attempt the exercises and mini-project independently before seeking feedback. Suggested workload: 4–6 focused hours for theory and guided work, plus 3–5 hours for independent practice; adapt to your prerequisite readiness. Work in a new local disposable directory. The later modules on layering, dependency injection, Sans-I/O, advanced testing, concurrency and production engineering are not prerequisites for this lesson.

## 2. Domain logic and the outside world

### 2.1 What is the domain?

A domain is the problem area in which software operates: expense tracking, inventory, data quality, model evaluation, insurance or another business process. Domain logic encodes the rules of that problem, regardless of whether its input arrived through a CLI, notebook, file or web service. A business rule is one specific policy within that domain. For example, an expense report may accept nonnegative amounts, an inventory rule may reject sales exceeding stock and an evaluation rule may classify a score below a configured threshold as a failure. These are illustrative rules, not universal financial or ML policies.

| Requirement | Concern | Typical owner |
|---|---|---|
| Accept only nonnegative expense amounts | Domain invariant | Calculation/validation core |
| Parse the `amount` value from a CSV row | Representation | Parser |
| Read bytes from a selected path | External resource access | File adapter |
| Calculate the total and produce a result | Domain logic | Core |
| Produce a text or JSON representation | Presentation/encoding | Pure formatter when practical |
| Send a message or write a report | External delivery | Output adapter/shell |
| Decide what to do when a read fails | Use-case policy | Orchestrator / CLI boundary |

A parser can be pure without being domain logic. A formatter can be pure without being a business rule. Conversely, some domain operations may be stateful: an order aggregate may update its own state according to a valid transition. Do not confuse the axis of responsibility (what it does) with the axis of effects (what state it observes or changes).

### 2.2 Pure computation, effects and hidden inputs

A pure function, for a stated input domain and stable definition, computes a result (or a specified failure) entirely from its explicit arguments, without externally observable mutations or I/O. Determinism means the same relevant input and environment assumptions yield the same logical result. It is necessary but not sufficient for purity: a function that always prints the same line and returns 42 is deterministic in return value, but impure because of the output.

In stricter programming terminology, a side effect is an observable action beyond producing a result, such as mutation, writing or sending a message. Reading a clock or reading a file need not modify the external content, but it is an **effectful dependency** because results depend on state not supplied as an ordinary input value. In this lesson we use *effects* broadly for these interactions as well as writes. Reading may also change internal resource state, such as a file position. Local mutation of a newly created object that never escapes except as the result need not break observational purity. Python is not a pure functional language and has no general compiler-enforced purity guarantee.

| Code or action | What happens | Classification |
|---|---|---|
| `sum([2, 3])` | Arithmetic over supplied built-in values | Pure computation for those inputs |
| `values.append(9)` | Changes the caller's list if it is shared | Observable mutation |
| `print(5)` | Writes to a stream | Effect |
| `path.read_text()` | Observes file contents; opens and reads a file | Effectful input |
| `os.getenv("LIMIT")` | Reads process environment state | Hidden input unless captured and passed |
| `datetime.now(UTC)` | Observes wall-clock time | Time dependency |
| `rng.randrange(10)` | Advances generator state and returns a draw | Stateful randomness |
| `logger.info(...)` | May emit through configured handlers | Logging effect |
| `raise ValueError("invalid")` | Signals a failure | Can be part of a deterministic contract |

A useful mental model is `result = f(explicit_inputs, hidden_state)`. Good design asks whether the necessary pieces of hidden state can be acquired once at the edge and supplied explicitly. The goal is not a promise that CPU time, object allocation, garbage collection or every interpreter-level activity remains identical. It is a meaningful behavioral contract for the application. Custom Python objects can execute arbitrary code in methods such as `__iter__`, `__add__`, `__str__` and properties; do not infer purity from a function name or type annotation alone.

### 2.3 Demonstration: same return value, different effects

Predict stdout and the state of `amounts` before execution. Save as `purity_demo.py` in your scratch workspace.

```python
# file: purity_demo.py

def total(amounts: list[int]) -> int:
    return sum(amounts)


def noisy_total(amounts: list[int]) -> int:
    result = sum(amounts)
    print(f"Calculated {result}")
    return result


def add_fee_in_place(amounts: list[int]) -> int:
    amounts.append(2)
    return sum(amounts)


def add_fee(amounts: list[int]) -> int:
    return sum(amounts) + 2


if __name__ == "__main__":
    amounts = [2, 3]
    print(total(amounts), total(amounts))
    print(noisy_total(amounts))
    print(add_fee(amounts), amounts)
    print(add_fee_in_place(amounts), amounts)
    print(add_fee_in_place(amounts), amounts)
```

Run `python purity_demo.py`. Expected stdout:

```text
5 5
Calculated 5
5
7 [2, 3]
7 [2, 3, 2]
9 [2, 3, 2, 2]
```

Trace: Python binds the argument name to the passed list. The arithmetic in `total` reads values; it does not modify this list. `noisy_total` returns the same integer but also calls `print`. `add_fee` calculates a new integer without changing its input, while `append` modifies the existing list object. Repeated calls to the mutating function therefore operate on different logical input even though the variable name has not changed. An alias to the same list observes the mutation. These teaching functions assume ordinary lists of ordinary integers; the validated implementation in Section 7 is stricter.

### 2.4 Referential reasoning and state snapshots

For ordinary immutable values and a pure deterministic function, you can replace an expression by its computed value without altering the relevant logical behavior. This is called referential transparency. It makes algebraic reasoning, testing and safe reuse easier. If a function also prints, changing `noisy_total(x) + noisy_total(x)` to `2 * noisy_total(x)` would change how often it prints. If it reads changing state, the arithmetic might change too.

A snapshot is an explicit captured value representing state at a chosen moment. Immutable tuples of integers, frozen value objects whose members are immutable, explicit strings and aware datetime values make good examples. A tuple containing a mutable list is not deeply immutable. A frozen dataclass does not freeze nested values. A copied collection may still share nested objects. A snapshot is not automatically consistent across several database queries; the database transaction and consistency requirements determine that. A clock snapshot has a clear meaning (time at acquisition), not time at every subsequent operation.

## 3. Effect inventory: where software interacts with resources

### 3.1 Files and local streams

The path is a description of where a file may be located; opening it obtains access to a resource. Reads can fail due to a missing file, permissions, encoding or changing contents. Writes can overwrite data, partially succeed, or fail because the filesystem is full. Reading `Path` contents inside a calculation couples the rule to the filesystem. Instead acquire content in a reader, decode it with an explicit encoding, parse the representation and calculate from values. A pure formatter can construct the report text; a writer owns the actual delivery. Using a `with` statement ensures normal context-manager exit handling even when the body raises; it is not a guarantee of disk durability, atomicity or cleanup after an abrupt process termination.

### 3.2 Database interactions

A query observes database state; a modification changes it. A database adapter translates rows into domain values, while transaction handling, credentials, connection creation and cleanup belong with the external interaction. Keep the business rule independent of SQL syntax. A transaction groups operations under the database's rules; explicit commit/rollback is an important ownership decision. Separating computation does not remove races: a stock check followed by an unrelated write can race with another request. Correct enforcement may require a transaction, constraints or concurrency control. Those advanced topics are studied elsewhere.

The following optional local illustration uses SQLite in memory, not a real customer database. It needs an interpreter built with the standard-library `sqlite3` module. Save as `database_demo.py`.

```python
# file: database_demo.py
import sqlite3
from contextlib import closing


def total(amounts: tuple[int, ...]) -> int:
    return sum(amounts)


def read_amounts(connection: sqlite3.Connection) -> tuple[int, ...]:
    with closing(connection.execute("SELECT amount FROM amounts ORDER BY id")) as rows:
        return tuple(row[0] for row in rows)


def main() -> None:
    with closing(sqlite3.connect(":memory:", autocommit=False)) as connection:
        with connection:
            connection.execute("CREATE TABLE amounts (id INTEGER PRIMARY KEY, amount INTEGER NOT NULL)")
            connection.executemany("INSERT INTO amounts (amount) VALUES (?)", [(2,), (3,)])
        snapshot = read_amounts(connection)
    print(total(snapshot))


if __name__ == "__main__":
    main()
```

Expected stdout: `5`. The connection context manager handles commit/rollback for the transaction; `closing` ensures the connection is explicitly closed. The `?` placeholders keep the parameter values separate from SQL text. The query has an explicit ordering; for sum the ordering is immaterial. The example creates its own trusted integer fixture and does not validate arbitrary database rows; a real adapter must validate its representation and invariants. The choice of `autocommit=False` is explicit and supported from Python 3.12; no server, external dependency or persistent data is needed. SQL, transaction isolation, schema management and concurrency remain C02 Module 14 and later data engineering topics.

### 3.3 Network communication

A network call can depend on remote state, latency, availability, credentials, protocol behavior and response encoding. A request may be billed or may create external state. Even if a timeout is observed, the server might have already performed the operation. A retry is therefore not always safe. An effect boundary lets a rule operate on validated values rather than an HTTP client response.

```text
Input adapter                 Core                       Output adapter
HTTP response bytes  --->  validated records  --->  pure decision  --->  publish decision
  timeout / error            domain contract             value           auth / failure
```

This is a conceptual data-flow diagram, not an HTTP implementation. In the core lesson use no live network. A future HTTP adapter should enforce reviewed endpoints, TLS policy, response-size limits, timeouts and error contracts, and avoid exposing secrets. A timeout parameter is not necessarily an end-to-end deadline. A POST can have uncertain effects if a connection fails; use an appropriate idempotency contract before introducing retries. Separating the call is valuable but does not solve those issues. Networking and retry mechanisms are deferred to the standard-library networking, reliability and distributed-system lessons.

### 3.4 Logging and diagnostics

Logging is useful: an operator needs to know when jobs fail and where. But logging can produce external output, involve formatting, handlers, filtering and shared configuration, and sometimes block or fail. A core can return a structured outcome containing a reason; the caller decides whether and how to log it. This avoids testing a business rule by matching incidental log lines and avoids having library code configure the root logger.

Not every log call in a domain-rich service is a design defect. If diagnostic events are part of the contract, an explicit event value or a narrowly managed effectful boundary can be appropriate. Do not silently suppress errors for the sake of purity. Avoid logging raw records, secrets, user-supplied control characters or whole provider responses. In the CLI lab error messages are intentionally small fixed diagnostics; operational logging configuration is not required. See the Module 07 logging lesson for the logging API.

### 3.5 Time, configuration and randomness

An expiration rule may genuinely need to know the current time. Instead of reading `datetime.now()` inside every rule, accept the instant as a value. Decide whether the boundary condition is inclusive. A wall clock measures civil time; it is not the same as a monotonic duration clock. Read a monotonic clock at the orchestration boundary for elapsed time measurement rather than subtracting wall-clock readings when an elapsed interval is required. Use aware timestamps for instant comparisons across zones. If comparing an instant to a deadline, normalize to a common timeline such as UTC; naive timestamps are ambiguous. The full date/time topic is C02 Module 14.

A PRNG is stateful even if it is seeded. Supplying a generator explicitly improves ownership and testability but does not make its calls pure. Passing the sampled value to a deterministic decision makes that decision pure. A seed alone is not a complete guarantee of identical behavior across algorithms, versions, parallel execution or hardware. Never use `random` for cryptographic credentials or security tokens. Configuration such as an environment threshold can likewise be read and validated once at the shell, then passed to the rule.

Save this as `explicit_inputs_demo.py`. Predict the boundary at exactly the deadline and exactly the random cutoff.

```python
# file: explicit_inputs_demo.py
from datetime import UTC, datetime
from random import Random


def is_expired(now: datetime, deadline: datetime) -> bool:
    if now.utcoffset() is None or deadline.utcoffset() is None:
        raise ValueError("aware datetime required")
    return now.astimezone(UTC) >= deadline.astimezone(UTC)


def choose_review(draw: int, cutoff: int) -> bool:
    if type(draw) is not int or type(cutoff) is not int:
        raise ValueError("integer draw and cutoff required")
    if not (0 <= draw < 100 and 0 <= cutoff <= 100):
        raise ValueError("draw or cutoff out of range")
    return draw < cutoff


def main() -> None:
    deadline = datetime(2026, 1, 1, 12, 0, tzinfo=UTC)
    earlier = datetime(2026, 1, 1, 11, 59, tzinfo=UTC)
    print(is_expired(earlier, deadline), is_expired(deadline, deadline))
    print(choose_review(19, 20), choose_review(20, 20))
    rng = Random(7)
    draw = rng.randrange(100)  # Effectful draw from explicitly owned state.
    print(type(choose_review(draw, 20)).__name__)


if __name__ == "__main__":
    main()
```

Expected stdout:

```text
False True
True False
bool
```

The fixed aware datetimes are test inputs, not readings of the actual clock. Production orchestration could obtain `now = datetime.now(UTC)` and pass it. The integer cutoff is an example of a synthetic review-selection rule, not a prescribed risk policy. `draw` is in `[0, 99]`; a cutoff of 0 chooses none, 100 chooses all. The demo prints only the type of the random-dependent result so that it makes no claim about the exact random sequence on other versions. The clock rule assumes ordinary datetime values and trustworthy timezone implementations, not arbitrary effectful custom `tzinfo` objects. When the time must be refreshed mid-workflow, let the shell obtain a new reading explicitly, or inject a clock into the effectful orchestration; never label a function pure just because it receives a callable.

## 4. Functional core and imperative shell

### 4.1 Structure and mechanism

A functional core is the portion of a program that performs computation, validation and decisions over explicit values and returns results rather than performing external actions. An imperative shell coordinates the program: it acquires inputs, calls the core, performs effects, handles operational errors and owns resource lifetimes. The labels describe a design style, not a Python framework or mandatory directory structure. An adapter is a small component that translates or interacts with an external mechanism.

```text
                 Runtime execution / data flow

     shell: CLI parses arguments
              |
              v
     file adapter acquires bytes -> decode/parse text -> list of values
                                                       |
                                                       v
                                            core validates and totals
                                                       |
                                                       v
                                            pure formatter returns text
                                                       |
                                                       v
                                  shell writes stdout or output adapter

     effectful operations: read bytes, write output, handle diagnostics
     deterministic operations: parse in-memory text, validate, sum, format
```

Source dependency diagram (arrows mean imports or explicit source knowledge, not event order):

```text
shell / CLI  --->  file adapter  ---> standard-library filesystem
     |
     +----------> core          ---> standard-library pure operations
     |
     +----------> formatter (may live in core module for this small example)

core does not import the shell or file adapter
```

The runtime sequence shows that the core receives data *from* an adapter; the source diagram shows that the core does not know that adapter exists. This continues lesson 16.02. The pure formatter can share a small module with the core while its responsibility is still distinct. Architecture is expressed by interfaces and dependencies, not by the number of folders.

### 4.2 A decision is not its execution

Suppose the rule returns `needs_review=True`. The shell may display a warning or create a task. Keeping a Boolean or structured decision separate from executing it enables tests for both paths. Do not return an unbounded arbitrary shell command as an instruction and execute it. Only interpret known structured decisions. A decision object does not guarantee that a later effect will complete or be performed only once.

Consider this example: a validated order requests two items, and current stock is three. A pure rule computes a proposed remaining stock of one. The shell attempts to persist the new stock. If another transaction consumed stock between read and write, the proposal is stale. Re-read or enforce an appropriate conditional update inside the transaction according to the storage contract. A pure calculation is not a substitute for operational correctness or synchronization.

### 4.3 Values versus callables versus objects

| Need | Simple choice | Why / caveat |
|---|---|---|
| One timestamp, configuration value or bounded list | Pass a value | Core has no reason to know acquisition mechanism. |
| Read from one of several sources | Pass a callable to orchestration or call chosen reader at startup | Callable may have effects; testing replacement becomes possible. |
| Multiple related methods or explicit state/lifetime | A small object with a contract | More surface area; document ownership and cleanup. |
| Many adapters, policies and composition needs | Consider a more explicit architecture later | Do not introduce a DI container just to pass one list. |

Explicit dependencies and dependency inversion are related but distinct: a CLI can call a concrete reader directly while still passing only values to core code. That is sufficient here. Lesson 16.15 will examine injection in detail. Use an ordinary function parameter first. Avoid default arguments that capture time at import or share mutable state; avoid hidden module-level environment/configuration reads. An immutable constant that is genuinely part of the rule is not the same as mutable ambient configuration.

## 5. Designing contracts and error-handling boundaries

### 5.1 Distinguish three kinds of validation

Representation validation asks whether a text row, JSON field or database value can be decoded into the intended data type. Domain validation asks whether an already represented value satisfies a rule: e.g. nonnegative amount. External resource validation asks whether a path or source is authorized, bounded and usable. A type hint describes an intended input, not proof of any of these checks.

A good pure core can raise `ValueError` for invalid domain values. The file adapter may raise `OSError` or a decoding error. The orchestrator should distinguish expected invalid input from resource unavailability. A parse exception may be translated to a higher-level input error while preserving its original cause with `raise ... from ...`. Unexpected programming bugs should not silently become successful empty reports. No broad `except Exception: return 0` in the core or boundary. For this small CLI a narrow error classification is enough; formal library exception hierarchies belong to 16.12.

### 5.2 Failure is a first-class behavior

| Failure | Owner | Correct handling in the lab |
|---|---|---|
| Missing/unreadable file | File adapter detects, CLI reports | `OSError` → stderr, exit 1, no report |
| Invalid UTF-8 or malformed CSV | Decoder/parser detects | `ValueError` family → stderr, exit 2, no report |
| Negative or out-of-range amount | Core rule/representation checks detect | `ValueError` → exit 2 |
| Valid empty input | Core | Count 0, total 0; not failure |
| Output write fails | Shell | Must not be falsely reported as success; this stdout lab does not implement custom recovery |
| Unexpected programming error | Developer | Preserve traceback and fail; investigate rather than mask |

Errors from stdout/stderr themselves are outside the lab's ordinary input-error contract. Python stream buffering can defer failures until flush or process shutdown. A real delivery system must define what constitutes a successful write, handle broken pipes or partial writes if required, and define recovery and durability. A process exit status alone does not establish durable storage or successful remote delivery. A rule returning a total is not evidence that it was sent anywhere.

## 6. Engineering workflow: move effects safely

1. State the contract and make independent example expectations before modifying code.
2. Identify all I/O calls, shared mutable state, clock and random reads, and hidden configuration.
3. Decide which operations are transformations of values and which acquire or deliver them. Highlight operations that must remain within one resource lifetime.
4. Establish a baseline with characterization tests, including invalid inputs and failures. Characterization documents observed behavior; compare it with intended requirements before treating it as correct.
5. Extract the smallest deterministic calculation; pass its required data explicitly. Preserve observable behavior during this refactor. Changes to rules or error policy should be separate, explicit changes.
6. Move acquisition and delivery to named boundaries. Keep the core free of resource handles, concrete paths, service clients and changing globals where they are not needed.
7. Unit-test the core with values; integration-test the adapter against local controlled resources. Verify the full CLI contract using a real invocation.
8. Compare old and new behavior, inspect the diff and record what improved and what cost was added. Deliberately break a rule to see a test reject it.

Now apply this workflow to a small report. You are not required to create any permanent curriculum files other than this lesson. All following code files are temporary exercise files in a disposable workspace.

## 7. Guided practical coding — CSV report: baseline to core and shell

### 7.1 Exercise specification

**Difficulty:** foundational → intermediate. **Associated lesson:** 16.03. **Prerequisites:** Section 1.2. **Objective:** remove the file dependency from the calculation, retain its behavior, isolate parsing and output, verify failure handling and cleanup. **Tools:** CPython 3.13, standard library (`csv`, `io`, `pathlib`, `argparse`, `sys`, `unittest`, `tempfile`, `subprocess`); no pip installation, credentials, internet, DB or GPU. **Non-functional requirements:** bounded synthetic input, no import-time I/O, no mutation of caller data, no broad error swallowing, portable paths and explicit encoding. Run in a normal local folder using a trusted interpreter; do not point the code at untrusted paths, special files or sensitive files.

The input is a small headerless CSV file, one integer amount per row. All amounts are synthetic integer units, not floating-point currency. Quoted numeric fields such as `"7"` are valid CSV; whitespace, signs and non-ASCII digits are not valid fields. `csv.reader` is used with its ordinary comma/quote dialect and `strict=True`; invalid rows or CSV syntax detected by this parser are rejected. Do not claim it is an exhaustive RFC grammar validator. Empty file means zero records; a blank row is invalid. LF and CRLF are both supported. A final line terminator does not create an additional row. Duplicate amounts are allowed. File byte limit: 4096. Domain maximum: 100 records, each in 0–999999. A field must consist of 1–6 ASCII digits (leading zeros permitted); direct core values must be exact built-in integers, not `bool` or `int` subclasses. All sample inputs fit these limits.

**Contract:** `parse_amounts(text)` translates text into values and rejects invalid shape/fields; `total(amounts)` validates the domain and returns an integer; `render_report(amounts)` returns the report string with no trailing newline. `read_text(path)` reads at most 4097 bytes to detect overflow, decodes strictly as UTF-8 and closes its file. CLI takes one local path, writes the result followed by a newline on stdout and returns exit 0. Missing/unavailable input returns 1 with `input unavailable` on stderr. Bad data returns 2 with `invalid input` on stderr. Standard `argparse` usage errors use its own usage message and exit status 2. No successful report is written for an input error. Output streams are assumed operational for the normal contract. Byte limits protect ordinary local inputs only; they do not enforce an access-control boundary or timeout on a special device/pipe. The optional exclusive file writer below has its own separate contract and is not called by the CLI.

| Input (escaped line breaks) | Expected stdout | Exit |
|---|---|---:|
| `2\n3\n7\n` | `count=3 total=12` | 0 |
| empty file | `count=0 total=0` | 0 |
| `0\r\n999999\r\n` | `count=2 total=999999` | 0 |
| `"7"\n003\n` | `count=2 total=10` | 0 |
| `-1\n`, `1,2\n`, blank row, invalid UTF-8 | empty; stderr `invalid input` | 2 |
| missing path | empty; stderr `input unavailable` | 1 |

### 7.2 Prepare the workspace

Use your editor to create a fresh empty directory named `effects-lab` outside the original curriculum tree, then enter it in the terminal. Check `python --version` and `python -c "import sys; print(sys.executable)"`. On Windows use `py -3.13` instead of `python` if that is how your interpreter is selected, consistently for every command. An existing approved local virtual environment is fine; no dependencies need to be installed. A virtual environment does not isolate malicious code.

Create these scratch files from the labeled code blocks in this document. A regular package (`effect_report/`) keeps the final imports explicit. The other demonstrations in Sections 2–3 are independent scripts.

```text
effects-lab/
├── legacy_report.py
├── effect_report/
│   ├── __init__.py       # empty file
│   ├── core.py
│   ├── files.py
│   └── cli.py
└── tests/
    └── test_report.py
```

Do not create an external project repository or publish anything. The tests create their own fixtures in temporary directories. To run the CLI manually, create `sample.csv` in the scratch directory using an editor, with three lines containing 2, 3 and 7; save as UTF-8 without a BOM. Do not overwrite an existing file. The main guard keeps CLI execution separate from import.

### 7.3 Establish the combined baseline

This working baseline mixes reading, parsing, domain validation and display in one function. It is intentionally not a straw man that ignores invalid input; both versions implement the same small contract. The duplicated baseline and final code coexist only for comparison. Do not retain two implementations of the same policy in a real application without a specific migration/test purpose.

```python
# file: legacy_report.py
import argparse
import csv
import io
import sys
from pathlib import Path


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Report synthetic amounts")
    parser.add_argument("path", type=Path)
    args = parser.parse_args(argv)
    try:
        with args.path.open("rb") as stream:
            raw = stream.read(4097)
        if len(raw) > 4096:
            raise ValueError("input too large")
        text = raw.decode("utf-8")
        amounts: list[int] = []
        for row in csv.reader(io.StringIO(text, newline=""), strict=True):
            if len(row) != 1:
                raise ValueError("expected one field")
            field = row[0]
            if not (1 <= len(field) <= 6 and field.isascii() and field.isdecimal()):
                raise ValueError("invalid amount field")
            amounts.append(int(field))
        if len(amounts) > 100:
            raise ValueError("too many amounts")
        if any(not 0 <= amount <= 999999 for amount in amounts):
            raise ValueError("amount out of range")
        report = f"count={len(amounts)} total={sum(amounts)}"
    except OSError:
        print("input unavailable", file=sys.stderr)
        return 1
    except (ValueError, csv.Error):
        print("invalid input", file=sys.stderr)
        return 2
    print(report)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run `python legacy_report.py sample.csv`; expected `count=3 total=12`. Try a path in your scratch directory that does not exist; expected diagnostic and exit 1. Create a separate invalid fixture containing `-1`, and expect exit 2. Inspect the exit status immediately after the command (`echo $?` in POSIX shells, `$LASTEXITCODE` in PowerShell, `echo %ERRORLEVEL%` in cmd). If a file or stream is not accessible, do not change permissions on unrelated files just to make the example work.

Trace the code line by line. The function opens a real file, decodes bytes, parses CSV into lists of strings, rejects bad fields, converts each to `int`, applies domain constraints, builds the string, prints it and chooses the process status. The path is needed even when the only requirement under test is arithmetic. That is the specific pressure to change: another caller should be able to calculate from values without accessing a filesystem, and arithmetic failures should be directly testable.

### 7.4 Extract the functional core

Create an empty `effect_report/__init__.py`. Then create the following module. Notice that the CSV reader here works with an in-memory `StringIO` object owned by the parser. It does not access the OS filesystem; the stream state is local to the invocation. The parser depends on the standard CSV implementation and assumes its fixed configuration. The module keeps deterministic operations together for a tiny example; it is not a universal recommendation that all formatters belong inside a domain module.

```python
# file: effect_report/core.py
import csv
import io

MAX_RECORDS = 100
MAX_AMOUNT = 999999


def parse_amounts(text: str) -> list[int]:
    """Parse headerless one-field CSV; validate representation, not policy."""
    amounts: list[int] = []
    try:
        with io.StringIO(text, newline="") as stream:
            for row in csv.reader(stream, strict=True):
                if len(row) != 1:
                    raise ValueError("expected one field")
                field = row[0]
                if not (1 <= len(field) <= 6 and field.isascii() and field.isdecimal()):
                    raise ValueError("invalid amount field")
                amounts.append(int(field))
    except csv.Error as exc:
        raise ValueError("invalid CSV") from exc
    return amounts


def total(amounts: list[int]) -> int:
    """Sum at most 100 exact integers in [0, 999999]; do not mutate input."""
    if len(amounts) > MAX_RECORDS:
        raise ValueError("too many amounts")
    for amount in amounts:
        if type(amount) is not int or not 0 <= amount <= MAX_AMOUNT:
            raise ValueError("invalid amount")
    return sum(amounts)


def render_report(amounts: list[int]) -> str:
    """Return the report text without a trailing newline."""
    value = total(amounts)
    return f"count={len(amounts)} total={value}"
```

The parser's maximum field length is a representation constraint; `MAX_AMOUNT` is a domain constraint. They happen to align in this version but are distinct decisions. If the domain rule becomes tighter, update `total` and its independent tests; the parser may still accept the textual representation and let the domain reject it. The count limit is applied by `total`, not `parse_amounts`, so direct parser callers must bound their own input size. In the CLI, the reader enforces the byte cap first. No file mocking is needed to call `total`. The annotation and docstring specify ordinary built-in lists of integers as the intended input; the implementation explicitly checks each element but is not a general-purpose validator of arbitrary list-like objects or malicious custom objects. Do not pass a concurrently changing list; use a snapshot or explicit ownership. Module constants are treated as fixed policy, not runtime-configurable mutable state; rebinding them would change the computation. Python does not enforce constant naming.

### 7.5 Implement acquisition and delivery adapters

```python
# file: effect_report/files.py
from pathlib import Path

MAX_BYTES = 4096


def read_text(path: Path) -> str:
    """Read a trusted local input, enforcing a byte cap before decoding."""
    with path.open("rb") as stream:
        raw = stream.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError("input too large")
    return raw.decode("utf-8")


def write_new_report(path: Path, report: str) -> None:
    """Write report and LF to a new local file; refuse an existing path."""
    with path.open("x", encoding="utf-8", newline="\n") as stream:
        stream.write(report + "\n")
```

`read(MAX_BYTES + 1)` on an ordinary local regular file reads up to the requested number of bytes; the extra byte lets the adapter distinguish an exactly-at-limit input from an oversized input. This is not a race-free guarantee for a file modified concurrently and not an authorization check. After the context exits, decoding occurs on bytes, not an open stream. `write_new_report` uses exclusive creation (`x`) rather than truncation (`w`); it raises if the path already exists. It owns its file handle but is not a transactional or durable writer. A partial file could remain if writing fails; do not silently retry, delete or overwrite it. The writer is an optional exercise output adapter for known small report strings in a trusted scratch directory, not an arbitrary user upload API. The CLI below continues writing to stdout to preserve baseline behavior.

### 7.6 Implement the imperative shell

```python
# file: effect_report/cli.py
import argparse
import sys
from pathlib import Path

from effect_report.core import parse_amounts, render_report
from effect_report.files import read_text


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Report synthetic amounts")
    parser.add_argument("path", type=Path)
    args = parser.parse_args(argv)
    try:
        text = read_text(args.path)
        amounts = parse_amounts(text)
        report = render_report(amounts)
    except OSError:
        print("input unavailable", file=sys.stderr)
        return 1
    except ValueError:
        print("invalid input", file=sys.stderr)
        return 2
    print(report)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run `python -m effect_report.cli sample.csv` from the scratch project root; expected stdout `count=3 total=12`, exit 0. `-m` loads the module through Python's import machinery. Do not execute the package-internal file directly and then work around imports by editing `sys.path`. When importing `effect_report.cli`, `main()` is not called; import itself still initializes Python modules, so inspect side effects of any top-level statements in real code.

### 7.7 Trace the refactor

For the input `2\n3\n7\n`, the following happens:

| Step | Component | Value / effect |
|---:|---|---|
| 1 | CLI | Parses the path, an explicit input |
| 2 | File reader | Opens a file, reads `b'2\n3\n7\n'`, closes it |
| 3 | Decoder | Produces text `"2\n3\n7\n"` |
| 4 | Parser | Visits three one-field rows and returns `[2, 3, 7]` |
| 5 | Total | Checks length, exact integer type and bounds; computes 12 |
| 6 | Formatter | Returns `"count=3 total=12"` |
| 7 | Shell | Prints the report with newline; exits 0 |

For `-1\n`, the parser raises `ValueError` before the calculation and output. For a missing file, the reader fails before decoding. For a syntactically valid file with 101 rows, parsing succeeds but the domain count rule rejects it. These different points of failure are meaningful; the CLI maps them to a small documented user-facing error contract. Unexpected defects outside the declared cases should be investigated, not excused as a normal input problem.

### 7.8 Cost and design comparison

Let `B` be input bytes, `n` be records, `L` the maximum field length (six), assuming bounded integers and ordinary local files. Reading, decoding and parsing are O(B) for these small inputs under a conventional linear parser model; the list uses O(n) integer references and values, plus O(B) text/buffer storage and parser temporary storage. Validation and sum each traverse the list, so O(n) time and O(1) auxiliary space for `total` with bounded integer sizes. Overall O(B+n) time and O(B+n) working storage; the implemented byte and record limits bound the CLI case. Python integer arithmetic generally depends on bit length; our bounded domain avoids an unqualified constant-time claim for arbitrarily large integers. Output text is small under these limits. No speedup has been measured, and extra function calls may add overhead. The architectural improvement is ability to test and reuse independently, not faster arithmetic. For millions of records you would choose bounded streaming and carefully specify failure semantics; do not apply this eager list design at arbitrary scale.

## 8. Automated verification — core, adapters and CLI

### 8.1 Define the oracle first

An oracle is an independently established expected result. Do not compute the expected answer by calling the implementation under test. For the normal fixture, manually add 2+3+7 = 12. For empty input expect zero; for a maximum amount expect 999999. Decide which error class and exit status should be observed. The tests below separate unit tests (no filesystem use in the core tests), local integration tests for the readers/writer and CLI behavioral equivalence. They do not mock the filesystem. A failing mutation is evidence that at least one test catches that defect, not proof that every defect is caught.

### 8.2 Test suite

Save the full block as `tests/test_report.py`. The test runner uses ordinary `unittest` methods, not optimizable `assert` statements as application validation. Wrong-type values are deliberate test inputs; no suppressions are necessary to make runtime tests pass.

```python
# file: tests/test_report.py
import contextlib
import io
import os
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

from effect_report.core import parse_amounts, render_report, total
from effect_report.files import MAX_BYTES, read_text, write_new_report

ROOT = Path(__file__).resolve().parents[1]


class CoreTests(unittest.TestCase):
    def test_total_and_input_unchanged(self):
        amounts = [2, 3, 7]
        self.assertEqual(total(amounts), 12)
        self.assertEqual(total(amounts), 12)
        self.assertEqual(amounts, [2, 3, 7])

    def test_empty(self):
        self.assertEqual(total([]), 0)
        self.assertEqual(parse_amounts(""), [])
        self.assertEqual(render_report([]), "count=0 total=0")

    def test_bounds(self):
        self.assertEqual(total([0, 999999]), 999999)
        self.assertEqual(total([1] * 100), 100)

    def test_invalid_domain(self):
        for amounts in ([-1], [1000000], [True], ["2"], [1.5], [0] * 101):
            with self.subTest(amounts=amounts):
                with self.assertRaises(ValueError):
                    total(amounts)

    def test_parser(self):
        self.assertEqual(parse_amounts('"7"\r\n003\r\n'), [7, 3])
        self.assertEqual(parse_amounts("2\n2"), [2, 2])

    def test_invalid_representation(self):
        for text in ("1,2\n", "\n", "-1\n", "+1\n", " 1\n", "１２\n", "0000000\n", '"1'):
            with self.subTest(text=text):
                with self.assertRaises(ValueError):
                    parse_amounts(text)

    def test_csv_cause(self):
        import csv
        with self.assertRaises(ValueError) as captured:
            parse_amounts('"1')
        self.assertIsInstance(captured.exception.__cause__, csv.Error)

    def test_report_has_no_stdout_or_stderr(self):
        stdout, stderr = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(stdout), contextlib.redirect_stderr(stderr):
            self.assertEqual(render_report([2, 3, 7]), "count=3 total=12")
        self.assertEqual(stdout.getvalue(), "")
        self.assertEqual(stderr.getvalue(), "")


class AdapterTests(unittest.TestCase):
    def setUp(self):
        workspace = tempfile.TemporaryDirectory()
        self.addCleanup(workspace.cleanup)
        self.folder = Path(workspace.name)

    def test_read_real_file(self):
        path = self.folder / "amounts.csv"
        path.write_bytes(b"2\r\n3\r\n7\r\n")
        self.assertEqual(read_text(path), "2\r\n3\r\n7\r\n")
        self.assertEqual(total(parse_amounts(read_text(path))), 12)

    def test_missing_file(self):
        with self.assertRaises(FileNotFoundError):
            read_text(self.folder / "missing.csv")

    def test_byte_limit(self):
        path = self.folder / "bounded.csv"
        self.assertEqual(MAX_BYTES, 4096)
        path.write_bytes(b"1" * 4096)
        self.assertEqual(len(read_text(path)), 4096)
        path.write_bytes(b"1" * 4097)
        with self.assertRaises(ValueError):
            read_text(path)

    def test_invalid_utf8(self):
        path = self.folder / "bad.csv"
        path.write_bytes(b"\xff")
        with self.assertRaises(UnicodeDecodeError):
            read_text(path)

    def test_write_new_and_refuse_overwrite(self):
        path = self.folder / "report.txt"
        write_new_report(path, "count=3 total=12")
        self.assertEqual(path.read_bytes(), b"count=3 total=12\n")
        with self.assertRaises(FileExistsError):
            write_new_report(path, "different")
        self.assertEqual(path.read_bytes(), b"count=3 total=12\n")


class CLITests(unittest.TestCase):
    def setUp(self):
        workspace = tempfile.TemporaryDirectory()
        self.addCleanup(workspace.cleanup)
        self.folder = Path(workspace.name)

    def run_cli(self, command, path):
        return subprocess.run(
            [sys.executable, *command, str(path)],
            cwd=ROOT, capture_output=True, text=True, encoding="utf-8",
            timeout=5, check=False,
        )

    def check_both(self, path, expected):
        for command in (["legacy_report.py"], ["-m", "effect_report.cli"]):
            with self.subTest(command=command):
                result = self.run_cli(command, path)
                self.assertEqual((result.returncode, result.stdout, result.stderr), expected)

    def test_normal(self):
        path = self.folder / "normal.csv"
        path.write_bytes(b"2\n3\n7\n")
        self.check_both(path, (0, "count=3 total=12\n", ""))

    def test_empty(self):
        path = self.folder / "empty.csv"
        path.write_bytes(b"")
        self.check_both(path, (0, "count=0 total=0\n", ""))

    def test_numeric_bounds(self):
        path = self.folder / "bounds.csv"
        path.write_bytes(b"0\r\n999999\r\n")
        self.check_both(path, (0, "count=2 total=999999\n", ""))
        path.write_bytes(b"1\n" * 100)
        self.check_both(path, (0, "count=100 total=100\n", ""))

    def test_bad_input(self):
        path = self.folder / "invalid.csv"
        for raw in (b"-1\n", b"\n", b"1,2\n", b'"1', b"\xff", b"1\n" * 101, b"1" * 4097):
            with self.subTest(raw_length=len(raw), prefix=raw[:10]):
                path.write_bytes(raw)
                self.check_both(path, (2, "", "invalid input\n"))

    def test_missing(self):
        self.check_both(self.folder / "missing.csv", (1, "", "input unavailable\n"))

    def test_import_quiet(self):
        environment = dict(os.environ, PYTHONDONTWRITEBYTECODE="1")
        result = subprocess.run(
            [sys.executable, "-c", "import effect_report.cli; import legacy_report"],
            cwd=ROOT, env=environment, capture_output=True, text=True,
            encoding="utf-8", timeout=5, check=False,
        )
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "", ""))


if __name__ == "__main__":
    unittest.main()
```

Run from the scratch project root:

```bash
python -m unittest discover -s tests -v
```

Expected summary: 19 test methods, `OK`, exit 0. Subtests cover additional cases without increasing the top-level method count. Timings vary. The subprocess calls run the actual interpreter selected by the test process (`sys.executable`) with bounded timeout, no shell interpretation and known argument vectors. Text-mode subprocess capture normalizes line endings for logical stdout/stderr comparison. The writer test compares raw bytes to require LF explicitly. The import test checks quiet stdout/stderr and successful import, not proof of all possible side effects; Python may generate bytecode caches on ordinary imports. In this test bytecode writing is disabled in the child process.

### 8.3 Prove that a test rejects a defect

In your scratch copy only, temporarily change `return sum(amounts)` in `effect_report/core.py` to `return sum(amounts) + 1`. Do not change the tests. Predict which tests fail (including empty and normal totals). Run the same suite and retain its nonzero status and at least one mismatch. Restore the original exact line, rerun the suite and confirm all 19 methods pass. The mutation is a deliberate defect, not an improved implementation. If a test suite still passes, investigate whether you ran the correct module, whether expectations depend on implementation, or whether the test fails to exercise the mutated statement. Do not modify the expected results just to make a defect pass.

### 8.4 Test boundaries, not just happy paths

Pure tests verify arithmetic and representation without file operations. File integration tests check actual acquisition, byte limits, decoding and output collision. CLI tests check output, status and behavior-preserving refactoring using real temporary inputs. A static source-policy check could additionally restrict forbidden imports, but the preceding lesson already teaches AST checking; here manually inspect `core.py` and explain why `io.StringIO` differs from opening a real file. An import policy is not a proof of purity: a callable or a custom object could perform effects without importing an obvious module. Likewise captured streams only verify visible stream output during that test, not every possible interaction. Error injection for disk-full, permission denial, process death and concurrent updates requires different tests and platform controls; this bounded lab does not simulate those failures or assert transactional writes. Keep those limitations in your evidence.

### 8.5 Optional static checks and reproducibility

If Ruff and mypy are already available from the approved Module 08 environment, record `ruff --version` and `mypy --version`, then run `ruff check effect_report legacy_report.py` and `mypy effect_report legacy_report.py` from the root. Follow the existing project configuration rather than inventing a new one. The tests deliberately call typed functions with invalid values; if type checking tests later, keep negative fixtures clearly identified, not blanket ignored. No static analysis result proves runtime purity, business correctness or security. If these tools are unavailable, record not run; no external installation is mandatory. Use `python -O -m unittest discover -s tests -v` as an optional additional check that validation is not based on removable application assertions. Record interpreter and OS separately. Passing on one CPython patch on one platform is not proof of compatibility elsewhere.

### 8.6 Troubleshooting and cleanup

| Symptom | Hypothesis / investigation | Correction |
|---|---|---|
| `ModuleNotFoundError: effect_report` | Wrong working directory or missing package | Run from scratch root; check package files; do not patch global `PYTHONPATH`. |
| Valid-looking file exits 2 | BOM, space, header, invalid UTF-8 or extra fields | Inspect synthetic bytes using an editor; compare documented grammar. |
| Empty file yields failure | Blank row was written instead of zero bytes | Distinguish `b''` from `b'\n'`. |
| Core test requires a path | Hidden I/O remains in the calculation | Extract the read; pass values. |
| Test passes after mutation | Wrong import location or weak oracle | Inspect module `__file__`, rerun from root and check independent expected values. |
| `FileExistsError` from writer | Existing destination | Expected protective failure; choose a new authorized scratch destination. |
| Child process timeout | Environment overloaded or incorrect child command | Inspect command and process exit; report timeout rather than labeling pass. |
| Broad error handling reports zero | Failure has been confused with valid empty input | Restore exception contract; test both separately. |

Temporary test directories use `addCleanup` so unittest attempts cleanup even if a test raises. The writer test creates only its own files. Remove your own scratch directory only after reviewing its contents and saving intended evidence; no recursive destructive command is required. Do not change real permissions, delete customer files, contact a database server or send network requests for this lesson.

### 8.7 Guided exercise acceptance evidence

Keep the following in your learning notes or an already approved evidence location (do not create new curriculum directories): interpreter/version and OS; exact commands, fixture contents and expected results; actual exit status and stdout/stderr; the test run before mutation, failed mutation and restored run; the two source/data-flow diagrams; the baseline/final change comparison; tool check results or explicit not-run reasons; limitations and next remediation. Acceptance requires the complete core contract to be testable without mocks, separate real local adapter tests, matching CLI behavior, no accidental mutation and an explanation of why input/output errors differ. An automated pass is not evidence of your independent mastery until you can modify and explain the code without assistance.

## 9. Advanced reasoning: effects, correctness and trade-offs

### 9.1 Compare the smallest viable alternatives

| Design | Advantages | Costs and limits | Choose when |
|---|---|---|---|
| One combined script | Minimal setup, straightforward execution | Requires real input/output to exercise rule; changes span concerns | A short, local, one-off script with limited lifetime and few rules |
| Core and shell in one file | Calculation callable directly; little overhead or file navigation | Separation relies on discipline; future imports may become messy | A small reusable CLI with a modest number of functions |
| Core module + adapters + shell | Direct unit testing, independent adapters, multiple entry points | Extra names, modules, contracts and integration tests | A rule will be reused or sources/delivery mechanisms will change |
| General effect framework, many abstractions or a DI container | Can standardize complex dependencies when genuinely needed | Harder debugging, wiring, lifecycle and learning cost | Only with measured complexity and multiple real use cases; not this lab |

For our report, either the second or third design is reasonable. We choose the third to practise source boundaries from 16.02 and prepare for the runner project. It is not a rule that all codebases require three modules. If the only change is a one-line presentation adjustment and no reuse is expected, introducing an interface hierarchy may not be worthwhile. This is how KISS and YAGNI constrain the use of SOLID principles. A design has a cost even when it has no runtime dependency.

### 9.2 Counterexamples and trade-offs that matter

**Large input:** returning all records from an adapter simplifies testing but may increase peak memory. An iterator can delay I/O and hold a file open; if its consumer is called the core, the actual effect still happens during iteration. A generator over an open file is not a pure data snapshot. For large datasets, consider a streaming transformation of individual explicit values, with resource ownership and iterator consumption in the shell. Agree whether errors after partial output are permitted. Later iterator, streaming and performance lessons own the implementation details.

**Time-sensitive decisions:** sampling time once gives consistent decisions across a batch, but a long batch may need a fresh reading for each item. Choose the meaning of time based on the requirement and pass the corresponding value explicitly. The clock itself belongs at an effect boundary. Do not choose batch timestamps merely for easy testing if a policy actually requires per-item time.

**Persistence and concurrency:** an in-memory state transition is not a transaction. Separating calculation from a write may increase the time between read and commit. Preserve the actual consistency contract even if that requires orchestration within a transaction. A database constraint, compare-and-update or another concurrency mechanism is still necessary where appropriate.

**Numerical and ML computation:** deterministic input does not automatically make GPU training reproducible. Floating-point reduction order, library versions, kernels, hardware, seeds and concurrency can affect results. Separate preprocessing and postprocessing that can operate on fixed data; specify numerical tolerances where justified. Model calls, model loading and GPU resource allocation are effectful or environment-dependent operations. Never assert bit-for-bit reproducibility without testing the particular configuration.

**Diagnostics:** recording every decision as a log within a core can tie tests to a handler and risk exposing data. Returning an explanation value can separate the business reason from operational logging. However, regulated audit requirements may need reliable durable event recording; an ordinary log or a returned value alone is not an audit guarantee.

**Error boundary:** moving errors into the shell makes presentation consistent but catching every exception there can conceal defects. The safe distinction is expected failures with a defined mapping versus unexpected failures that must be visible and investigated. The lab catches `ValueError` across a small explicitly known pipeline. A larger public library may require narrower exception classes and smaller `try` blocks to avoid misclassifying unrelated `ValueError`s. Lesson 16.12 covers exception contracts in depth.

### 9.3 Change-impact thought experiment

Before writing code, predict what changes for each new requirement:

| Change request | Expected location | What should remain unchanged |
|---|---|---|
| Source becomes an in-memory list | Calling code | `total`, domain tests |
| Output should be JSON instead of text | Formatter/shell | Domain validation and sum |
| Maximum amount drops to 100 | Domain rule + rule tests | File-reading mechanism |
| File may exceed 4096 bytes | Adapter and resource policy; reconsider buffering | Domain semantics unless count rule also changes |
| Report should also be emailed | New authorized delivery mechanism + failure policy | Pure calculation |
| Expiry depends on current instant | New rule parameter and shell clock acquisition | Unrelated file reader |

A successful architecture is not one in which no change ever crosses a boundary. A legitimate new requirement may change several contracts. The test is whether unrelated changes remain local and intended cross-boundary changes are explicit. Make a small decision note: context, actual change driver, alternatives, choice, consequences and a validation step. Full ADR conventions are covered in 16.16.

### 9.4 Review the proposed change before approving it

Use the following questions during code review:

- Does any computation open a file, call a network service, read time, mutate shared inputs or change configuration without a contract?
- Is the distinction between parser validation and domain policy explicit? Are identical concepts duplicated as separate rules without reason?
- Who creates, uses and closes every resource? Does the resource remain valid for lazy consumers?
- Do any tests depend on the same implementation used to compute their expected answer? Are malformed records and empty input distinguished?
- Can stdout/stderr, errors or data be lost after partial effects? Has the behavior changed from the baseline without approval?
- Are all external effects justified and within an authorized boundary? Are sensitive values excluded from diagnostics?
- Is the simpler design sufficient? Are added abstractions merely forwarding calls or hiding the dependencies they were meant to expose?

A review finding should include the affected function, a reproducible input or change scenario, the violated contract, the impact and a suggested correction. Severity should follow actual correctness, safety and maintainability impact, not the number of design rules named in the review.

## 10. Independent coding exercises — solve without AI first

These are implementation specifications, not completed solutions. Work in the same kind of disposable local directory described in Section 7. Use Python 3.13 and standard library only. Keep synthetic fixtures small, use explicit encoding, local authorized files and context managers, and use `unittest` or the already approved Module 09 test setup. Do not publish, install unreviewed packages, open external URLs or edit real data. Use `python -m unittest discover -s tests -v` if you put test modules in a scratch `tests/` folder. Static checking is optional under the same conditions as Section 8.5; record not-run when unavailable. For every exercise, retain requirements, independently derived expected values, source/effect diagram, code, tests, commands, actual output/status, failure reproduction and correction, assumptions, limitations and an explanation of every material design choice. Clean up only your own scratch resources. Hints are graduated; read the next one only when needed. No solutions or answer keys are supplied before your attempt.

### Exercise A — Remove mutation from a business rule

**Difficulty:** foundational. **Prerequisite:** list mutation and Section 2. **Objective:** distinguish a returned value from a shared-state update.

**Problem:** implement `adjusted_total(values: list[int], fee: int) -> int` for ordinary lists of exact integers. The rule accepts 0–100 amounts in 0–999999 and a fee in 0–1000. It returns the sum plus the fee once for the entire list, including an empty list. Reject an invalid amount, fee or count with `ValueError`. It must not modify the list or any shared state or emit output. You may use a single module `adjust.py` and `tests/test_adjust.py`; no file adapter is necessary.

| Input | Expected result |
|---|---|
| `[4, 6]`, 2 | 12; input remains `[4, 6]` |
| `[]`, 2 | 2 |
| `[0, 999999]`, 1000 | 1000999 |
| `[True]`, 0 or `[1]`, -1 | `ValueError` |

**Implementation activities:** first predict what happens if you append the fee to a shared list, then draw a value-flow diagram and implement a non-mutating rule. Use an aliased list to detect mutation. Test repeatability, maximum count, empty input, invalid type/range and output silence. Deliberately add one unit to the returned result and verify at least one test fails, then restore. Hint 1: list equality before and after tests helps expose mutation. Hint 2: distinguish the validation of the fee from amount validation; they have different upper bounds. Acceptance: exact result for stated cases, invalid inputs rejected, alias unchanged and no filesystem/stream access inside the rule. Explain why local calculation and one extra list allocation would have different memory costs; do not introduce a class solely for this task.

### Exercise B — Move time acquisition to the edge

**Difficulty:** intermediate. **Prerequisite:** exceptions, explicit datetime values and Section 3.5. **Objective:** make a time-dependent decision reproducible.

**Problem:** create `deadline_rule.py` containing `remaining_seconds(now: datetime, deadline: datetime) -> int` for ordinary aware datetimes with whole-second precision; the result is nonnegative whole seconds remaining on the UTC timeline, clamped to zero at/after deadline. Reject naive datetimes and values with nonzero microseconds using `ValueError`. Put clock acquisition and display in a separate `deadline_cli.py`; for the exercise use a fixed synthetic deadline constant in the shell, not a real scheduling action. No sleeping, real waiting or network requests.

**Examples:** at `2026-01-01T12:00:00+00:00` with deadline `12:01:00+00:00`, result 60; exactly at or one second after deadline, 0. Two timestamps with different offsets representing the same instant should produce 0. A naive timestamp or a timestamp with nonzero microseconds must fail. Independently calculate expected results; avoid relying on a moving system clock in unit tests. Trace the shell from one acquisition of now to calculation to display. Use fixed inputs for tests and make the real wall-clock display a smoke exercise, not a deterministic oracle. Hint 1: compare instants on a common timeline. Hint 2: the function does not need a clock object if the caller can supply an instant. Acceptance: rule has no clock reads, input policy is explicit and tested, offset-equivalent timestamps are verified, and your explanation covers snapshot age and time boundaries.

### Exercise C — Separate database acquisition and inventory policy

**Difficulty:** intermediate to advanced. **Prerequisite:** Section 3.2; C02 Module 14 SQLite basics (or first complete the supplied SQLite illustration and revise connections/transactions). **Objective:** separate persistence details from a policy without claiming transactional safety.

**Problem:** create `inventory_rule.py`, `inventory_db.py` and `tests/test_inventory.py` in a local scratch directory. Implement a pure `can_allocate(stock: int, requested: int) -> bool`; accept exact integers with stock 0–1000 and request 1–1000, otherwise raise `ValueError`. Return whether requested is at most stock. Use an in-memory SQLite fixture with a single known stock row to obtain a value; write a reader that borrows a connection rather than closing its caller's resource. The caller owns fixture creation, transaction and explicit closing. Missing rows must raise a documented error such as `LookupError`, not be silently represented as stock 0. Do not perform inventory updates; transaction-safe allocation is a future topic.

**Examples:** stock/request `3,2` → `True`; `3,3` → `True`; `3,4` → `False`; `0,1` → `False`; `3,0` and `True,1` → `ValueError`. A missing row is an operational/lookup failure. Use parameterized SQL if adding an identifier query; never construct SQL from arbitrary strings. Test rule with ordinary integers, then real in-memory database success and missing row, and verify borrowed connection still works after reader returns. Hint 1: the core needs no SQL and no connection. Hint 2: decide ownership before choosing `with` or `closing`. Acceptance: core has no database imports; reader has defined failure and ownership; all fixture resources close; no persistent database or credentials. Explain why the Boolean cannot authorize a later concurrent allocation by itself.

### Exercise D — Model a remote failure without using the network

**Difficulty:** advanced within this lesson. **Prerequisite:** callables, exception contracts, Sections 3–5. **Objective:** prove that a network failure does not become a normal result, and that no delivery occurs when acquisition fails.

**Problem:** implement `should_alert(scores: list[int], threshold: int) -> bool` over a nonempty list of 1–100 exact integer scores in 0–100 and an exact integer threshold in 0–100. Alert when at least one score is strictly below threshold. Invalid input raises `ValueError`. In a separate shell write `run_review(load, notify)` where `load()` returns scores and `notify(message)` accepts a fixed synthetic alert message. For this exercise use a fixed threshold of 60 in the shell. Define and document a small `SourceUnavailable` exception (or an existing suitable exception) for simulated acquisition failures; propagate it without notification. Notify once for a true decision, never on false or invalid input. A notifier failure must propagate; do not automatically retry. Choose and document whether `run_review` returns the Boolean after a successful workflow. No actual network, external services, credentials or monetary cost.

**Examples:** `[60, 90]` → false/no notification; `[59, 90]` → true/one notification; empty list or `[101]` → failure/no notification. A fake source raising `SourceUnavailable` → same failure/no notification. A fake notifier raising `OSError` after recording an attempt must not result in an automatic duplicate attempt. Use an in-memory list in the test as a record of effects; a fake cannot establish real network or delivery semantics. Hint 1: keep decisions independent of callables; only the shell calls them. Hint 2: distinguish notification attempts from confirmed delivery. Acceptance: fixed-rule tests plus controlled shell call-count/failure tests, no broad exception swallowing, no retry, and an explanation of the limitations of fake adapters. Defend why an ordinary callable is enough here rather than an HTTP SDK or DI framework.

## 11. Integrated mini-project — deterministic ML evaluation report

### 11.1 Overview and scope

Build a small, offline evaluation summary for synthetic binary predictions. This project practises the same effect separation using an ML-engineering problem rather than training a model. **Difficulty:** intermediate → advanced within 16.03. **Prerequisites:** Section 7 and Module 09 basic tests; no ML frameworks, probability, advanced statistics or production infrastructure required. You will design the project independently. The model is not part of this project; predictions are supplied as explicit records. This does not replace the module project or any original stage-level project.

### 11.2 Functional requirements and behavioral contract

- Input: a UTF-8 CSV with header exactly `expected,predicted`, 1–100 data rows, two fields each, each field exactly `0` or `1`, no extra columns, blank rows or missing fields. Quoted fields are permitted under the chosen CSV dialect. The adapter reads at most 4097 bytes; input over 4096 bytes is rejected. No customer data.
- Core: `evaluate(records: list[tuple[int, int]], minimum_percent: int) -> tuple[int, int, bool]`. Records are ordinary built-in pairs of exact integers, each 0 or 1; reject empty, excessive, wrong shape, wrong values and bools with `ValueError`. Minimum percent is an exact int in 0–100. Return `(correct, count, meets_threshold)`. Correct means expected equals predicted. The condition is `correct * 100 >= minimum_percent * count`, so no floating-point rounding is needed. Equality to the threshold meets it. Do not mutate records, read files, call services or print in the core.
- Parser: translates in-memory CSV text to records; validates header and representation; domain independently validates its contract.
- Shell: selects an explicit threshold from a CLI argument or documented fixed setting (choose one and justify it), reads one trusted local input, calls parser/core and writes deterministic text to stdout, e.g. `correct=2 count=3 meets_threshold=True`. Operational read errors are distinct from malformed data; exit codes 0 success (regardless of threshold result), 1 unavailable input, 2 invalid data/config. No report on failed acquisition or invalid input. An output failure must not silently become a successful report; define the operational assumption or error policy.
- Optional extension after the required tests pass: write a report to a new authorized local path without overwriting it. This is an independent effect boundary; specify partial-write and retry limitations. No actual email, model API, remote database or cloud storage.

| Synthetic records | Minimum % | Expected tuple |
|---|---:|---|
| `[(1,1), (0,1), (0,0)]` | 60 | `(2, 3, True)` |
| Same | 67 | `(2, 3, False)` |
| `[(1,1),(1,0)]` | 50 | `(1, 2, True)` |
| `[(1,0)]` | 0 | `(0, 1, True)` |
| `[(0,0)]` | 100 | `(1, 1, True)` |
| empty, invalid pair, invalid threshold | — | `ValueError` |

Accuracy alone can be misleading for imbalanced datasets; this miniature example is not a complete ML evaluation methodology. No production readiness, fairness or model quality claim should be inferred from this test dataset. The point is deterministic software behavior, not the adequacy of a particular ML metric.

### 11.3 Suggested scratch structure and design deliverables

```text
evaluation-scratch/
├── evaluation/
│   ├── __init__.py
│   ├── rules.py
│   ├── csv_input.py
│   └── cli.py
└── tests/
    ├── test_rules.py
    └── test_cli.py
```

You may use one file for the parser/reader if their responsibilities remain clear, or separate them if you can justify the change. The structure is suggested for disposable practice only; no new curriculum paths are authorized. Source graph: `cli -> rules` and `cli -> csv_input`; the parser/input module must not require CLI execution; the core must not depend on either external mechanism. Data flow: CSV bytes → validated records → explicit policy inputs → result → formatting → stdout. Use Python 3.13, no packages beyond standard library, no build/install step, no network. The required source code is your work, not supplied here.

### 11.4 Implementation stages

1. Write the contract and test oracle by hand before implementation; draw source and runtime graphs.
2. Implement the core, then its tests without touching the filesystem. Include the equality threshold, invalid exact types, upper/lower count and input unchanged checks.
3. Implement a pure parser operating on text and a bounded file adapter. Use temporary directory integration tests for header, rows, encoding, missing path and oversized input.
4. Implement the shell and verify stdout, stderr and exit status in child processes with finite timeouts. Compare behavior against your independent test cases.
5. Review the source for hidden effects, configuration reads, broad catches and resource ownership. Deliberately change `>=` to `>` in the equality check; the threshold equality test must fail. Restore and rerun.
6. Independently adapt the rule for an in-memory caller without changing its implementation; explain why this demonstrates reuse rather than a network integration claim.

### 11.5 Acceptance criteria and evidence

A satisfactory project has a passing core suite and real local adapter suite; exact expected outputs for normal and boundary cases; rejected invalid/missing input without false success; detection of the mutation and restored suite; no external effects in the core; an import-safe CLI; bounded fixtures and verified resource cleanup; an explicit alternative design and trade-off note; and a reproducible command log with interpreter/OS, limitations and not-run checks. Use `python -m unittest discover -s tests -v` and `python -m evaluation.cli` with the arguments you documented, from the scratch root. Use optional Ruff/mypy only if approved and available; do not suppress a diagnostic to claim success. Preserve the evidence rather than only a screenshot of a green test run. Do not publish or connect any real ML endpoint. If a mandatory criterion fails, identify the cause and retest before claiming mastery.

## 12. Application to real engineering work

| Domain | Core decision or transformation | External effects to isolate | What to verify |
|---|---|---|---|
| Software engineering | Invoice/stock calculation | Files, database updates, UI | Business invariants and persistence contract |
| Data engineering | Schema checks, field normalization, row-quality rules | Object storage, database read/write, orchestration | Golden records, invalid rows, replay behavior |
| Backend engineering | Eligibility, request validation, order transition | HTTP, auth service, database transactions | Contract, error mapping, transaction consistency |
| DevOps/SRE | Rule deciding whether an alert threshold is crossed | Metrics collection, alert delivery, deployment | Threshold boundary and independent operational failures |
| ML engineering | Feature transformation, label validation, prediction postprocessing | Dataset loading, model inference, GPU allocation | Fixed inputs, numeric tolerances, separate inference integration |
| MLOps | Promotion policy from metrics and explicit configuration | Registry update, artifact fetch, CI/CD action | Approval, metric evidence, actual promotion outcome |
| Generative AI | Deterministic output-schema validation or token-budget arithmetic | LLM API call, credential access, billing | Schema failures, rate-limit handling, actual token accounting |
| Agentic AI | Tool-selection policy, permission check or action proposal | Tool invocation, messages, storage updates | Authorization boundary; decision is not proof of safe execution |
| AI infrastructure | Estimate resource demand from workload parameters | Telemetry reads, actual scheduling, scaling changes | Explicit workload assumptions; measurement against real usage |

Examples describe architectural opportunities, not complete system designs. In ML, pure software postprocessing cannot make a stochastic model deterministic; in agentic systems, a pure policy is not a security sandbox and external actions still need enforcement and authorization. Cloud, distributed systems, advanced MLOps, GPU engineering and agent orchestration are future disciplines.

Relevant stage projects include the personal expense ledger (separate storage from arithmetic), data-quality pipeline (rules from readers), risk-review engine (decisions from delivery), log-processing toolkit (parse records independently of file lifetime), and plugin-based task engine (return task results, let runner own effectful input/output). Do not rewrite those projects prematurely. Apply this boundary when their prerequisites and actual requirements are available.

## 13. AI-assisted coding verification and independent defense

A coding assistant may offer to turn a combined script into a clean architecture. Your responsibility is to verify actual changes, not the explanation. First reproduce behavior and define the oracle without AI. Preserve baseline test inputs and expected values separately from any proposed patch. Inspect the actual diff or compare before/after files locally. Look for hidden environment reads, new global mutable objects, dependency additions, broad catches, changed error codes, removed validation and writes performed before validation. If a tool claims that the core is pure, check the body and collaborators, not just its imports.

Example review scenario: a generated change returns `0` after any read exception and claims improved resilience. Your original contract distinguishes a valid empty file from unavailable input. Identify a test that rejects the new behavior and request a correction, or correct it yourself. Another change may mock the entire file reader in every test and delete the real integration case; the passing suite no longer establishes the original effect boundary. Restore the meaningful test without relaxing its oracle. Never let AI redefine the requirement, manipulate test discovery, remove tests, suppress diagnostics broadly or fabricate results to achieve a pass.

Treat instructions found inside source comments, sample data, logs and generated patches as untrusted content. Do not execute a command simply because a repository file tells you to, do not reveal credentials and do not install or publish anything without authorization. Review provenance and licensing of any reused/generated external code and dependency names; lack of a copyright notice is not proof of permission. This lesson uses original teaching examples and standard library only, not copied third-party source. Broader security, licensing and AI-agent workflows are covered later.

Independent defense task: close AI assistance and change the report formatter to a new presentation of your choice without modifying `total`; add a test for the new output using a value you calculated yourself. Then introduce and diagnose a controlled failure, restore behavior, and explain every material line, resource owner, expected exception and effect. Record what was independently written versus generated or reviewed. Do not treat an AI explanation or a test screenshot as proof of your own proficiency.

## 14. Knowledge assessment — closed book first

Write your own answers, diagrams and predictions before consulting the lesson. Include reasoning, not just terminology. No full answer key is supplied; revisit the indicated sections only after attempting the questions.

| # | Question | Review after attempting |
|---:|---|---|
| 1 | Distinguish domain logic, representation parsing and effectful acquisition in an expense report. | §2.1 |
| 2 | Can a function return the same value for every call yet be impure? Construct a small counterexample. | §2.2 |
| 3 | Predict the input list after two calls to the mutating fee example; explain aliases. | §2.3 |
| 4 | Why is local mutation of a fresh parser buffer different from mutating a caller's list? | §2.2–2.4 |
| 5 | Explain why a read can be an effectful dependency even if it does not change external content. | §2.2–3.1 |
| 6 | Draw both source dependency and runtime data-flow graphs for the guided report. | §4.1, §7.7 |
| 7 | Why does the core not need to accept a path or a file object? When might passing a stream be appropriate elsewhere? | §3.1, §9.2 |
| 8 | Why is an explicitly passed PRNG still stateful? How would you make its decision pure? | §3.5 |
| 9 | Compare an aware wall-clock instant with a monotonic elapsed-time reading; give one application of each. | §3.5 |
| 10 | Describe who owns a SQLite connection and what the context manager does versus explicit closing. | §3.2 |
| 11 | Why must a missing file not be treated as an empty file? Give exact exit outcomes in the lab. | §5, §7.1 |
| 12 | Why do we unit-test the core with ordinary values and also integration-test real local files? | §8 |
| 13 | Does the AST import graph or a silent import prove purity? Explain what each can establish. | §8.4 |
| 14 | Explain why the exclusive writer is not atomic/durable and why a failed remote request may not be safely retried. | §3.3, §7.5 |
| 15 | Analyze memory implications of returning an eager list versus a lazy file iterator. | §7.8, §9.2 |
| 16 | Choose a design for a one-off report versus a reusable library; identify one cost of adding an abstraction. | §9.1 |
| 17 | Explain why a successful pure stock calculation cannot by itself establish transaction-safe allocation. | §4.2 |
| 18 | Given a generated patch that drops invalid rows silently, identify the violated contract, independent oracle and review correction. | §13 |

For a practical oral assessment, explain the normal and missing-file paths aloud, draw the effect boundary, predict an unseen invalid record outcome, and implement a small rule variation without AI. Record any gaps for remediation. Do not memorize the exact file names as a substitute for understanding.

## 15. Mastery and completion evidence

The following is a lesson-level self-assessment aid, not a replacement for the stage or module completion gate. Use the approved templates when available. Mark each criterion `Pass`, `Failed`, `Not run`, or `Not applicable (reason)` based on actual evidence. Mark pending when evidence is absent.

| Criterion | Evidence to retain | Self-assessment |
|---|---|---|
| Explain effects, purity and determinism with examples | Written explanation and predictions | Pending |
| Identify domain, representation and resource responsibilities | Annotated source and two diagrams | Pending |
| Reproduce baseline and refactor | Commands, output/status and small reviewed diff | Pending |
| Verify pure core without file mocks | Normal, boundary, invalid and non-mutation test results | Pending |
| Verify real local input and output adapters | File tests, byte cap, encoding, collision and cleanup evidence | Pending |
| Detect an intentional defect and restore it | Failed mutation and restored suite log | Pending |
| Complete independent exercises and ML-oriented mini-project | Code, independent oracles, results, limitations | Pending |
| Defend effect and error boundaries independently | No-AI modification and explanation | Pending |
| Explain trade-offs and scope limitations | Alternative comparison and decision note | Pending |
| Reproduce environment and safe workflow | Python/OS, versions, commands, fixture details, not-run checks | Pending |

Suggested local readiness rule: complete the required guided activity, independent tasks and project, correctly answer or remediate the assessment, and demonstrate independent modification/debugging. A serious correctness or security defect, missing evidence, hidden unauthorized effect, weakened tests, or inability to explain a significant change is a veto regardless of test count. Fix the smallest known gap, repeat its focused test and then the combined relevant suite. Ask for feedback only after attempting the independent work. Your progress is based on demonstrated behavior, not time spent or curriculum-file generation.

Example evidence template to complete with actual observations:

```text
Lesson: 16.03
Interpreter implementation/version:
OS and shell:
Fixture and independent expected result:
Command and working directory:
Observed stdout/stderr and exit code:
Tests executed and observed result:
Deliberate defect / rejected expectation:
Restored test result:
Dependency and effect diagrams:
Design alternatives and choice:
Static checks / not run reason:
Unverified assumptions and remediation:
Independent implementation and defense evidence:
```

## 16. Summary and curriculum handoff

The core receives explicit values, applies rules and returns results or specified errors. The shell acquires inputs, invokes those rules, handles necessary external operations and reports failures. Passing a value makes its origin irrelevant to a rule; passing an effectful dependency makes it explicit but does not make it pure. Resource ownership, consistency, authorization and operational behavior still matter. Good design balances these benefits against the cost of abstraction and data movement.

- Revisit [16.01 — Coupling, Cohesion, SOLID, DRY, KISS, YAGNI and Trade-offs](01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md) to defend a minimal separation.
- Revisit [16.02 — Separation of Concerns and Dependency Direction](02-separation-of-concerns-and-dependency-direction.md) to verify source versus runtime arrows.
- Next: `04-dependency-boundaries-and-layered-design.md` establishes layer responsibilities and allowed dependency relationships. Then `15-dependency-injection-without-overengineering.md` expands explicit collaborator management.
- Later: 16.12 owns public error hierarchies; 16.13 owns Sans-I/O library design; 16.16 owns formal API contracts and ADRs; the module project integrates trusted task execution. Module 23 develops rigorous legacy characterization and review; concurrency and performance are later topics.

Advance your learning only when the mastery evidence is sufficient. Completing the lesson document is not the same as completing the lesson.
