# 01 — Test Levels: Unit, Integration and End-to-End

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 09-Testing-and-Systematic-Debugging  
**Subcategory:** SC01-Test-Levels-Pytest-and-Test-Design  
**Lesson:** 01/10 numbered lessons; scheduled file 01/16 (module), 01/69 (category, supplied prompt schedule)  
**Learning baseline:** CPython 3.13; pytest 9.0.2 for the guided examples  
**Suggested study time:** 3–4 hours including practical work; repeat independent tasks if needed.

## 1. Purpose and learning outcomes

A program that runs without crashing is not necessarily correct. A data import may finish successfully while silently replacing valid zero amounts with ones. A function may return the right number while the database stores the wrong one. Every internal component may work while the command-line interface reports a failure. These are different kinds of evidence gaps. Testing is the engineering practice of finding such gaps and evaluating behavior against explicit expectations.

This lesson introduces the quality foundation for Python applications, data pipelines and eventually AI systems. You will learn to choose a testing boundary before choosing a framework. Later lessons teach how to write more expressive pytest tests, debug failures, manage dependencies and prevent regressions. This file is not an advanced pytest, CI, security or model-evaluation tutorial.

By the end, you should independently be able to:

1. Turn a requirement into a testable contract and determine the expected result without copying production logic.
2. Distinguish human errors, software defects and observed failures, and explain the limits of test evidence.
3. Compare manual and automated testing; identify a test case, suite, runner, environment, dependency and oracle.
4. Define and classify unit, integration and end-to-end (E2E) tests by their boundaries, not their framework or filename.
5. Implement and run each level against a small Python application with actual local CSV and SQLite integration and a real CLI process.
6. Explain test isolation, verify meaningful outputs and identify which level detects each of three controlled faults.
7. Select a risk-based test portfolio, explain its feedback costs and remaining uncertainties, and defend the selection without AI.

## 2. Prerequisites and readiness diagnostic

Before studying, revise the following only as needed. Folder numbers are curriculum identifiers, not evidence that you have already completed them.

| Prior knowledge | Where it belongs | How it is reused |
|---|---|---|
| Inputs, outputs, requirements, preconditions, postconditions and dry runs | M01 Computational Thinking and Program Design | Derive a test oracle from a rule. |
| Strings, integers, lists, dictionaries, comparisons, conditions and loops | M02–03 | Read synthetic records and compare results. |
| Functions, arguments, return values, side effects and assertions | M04 | Define an independently callable behavior. |
| Collection processing | M05 | Transform a batch of records. |
| Exceptions, `raise`, `with` and cleanup | M06 | Reject invalid inputs and close resources. |
| CSV, paths, encodings, command-line arguments, stdout/stderr and exit codes | M07 | Exercise the real I/O and process boundaries. |
| Imports, Python environments, dependency installation and Git | M08 | Run repeatable tests in the intended environment. |
| Processes, files and terminal basics | Computer Fundamentals | Understand a fresh interpreter process and persistent disk state. |

SQLite and subprocess details belong to M14, which may be studied later. The short bridge in section 8 is sufficient here. You do not need advanced OOP, typing, dependency injection, async programming or M16 design patterns. The optional `unittest` comparison uses a class; follow the supplied syntax without needing to design your own class hierarchy.

**Readiness check (do not use AI):** Write `double(value)` for integers, calculate `double(0)` and `double(7)` on paper, call the function, and compare the returned values. Explain how `return` differs from `print`, why a file path depends on the working directory, what a nonzero process exit status indicates, and how `with` helps release an open file. In a fresh workspace run `python --version`. If you cannot explain functions or expected outcomes, revisit M01–04; if you cannot run a Python script or handle files safely, revisit M06–08 before the integrated exercise.

## 3. Foundations: what software testing actually measures

### 3.1 Requirements and correctness

A **requirement** states what the software must do or what constraint it must respect. A **behavioral contract** describes allowed inputs, promised outputs, state changes and failure behavior at an interface. Correctness is relative to the specified contract and assumptions, not merely the absence of an exception.

Consider a business rule: an amount arrives as text, and the software must convert it into an integer from 0 through 100 inclusive. Zero is a legitimate reading. The value `"0"` should become integer `0`, not be discarded. An out-of-range value is rejected rather than silently corrected.

| Contract question | Answer for this example |
|---|---|
| Input | A dictionary containing an amount string. |
| Successful output | A new dictionary containing the corresponding integer. |
| Invalid data | A `ValueError` for an unsupported amount. |
| Invariant | Successful amount remains in the allowed range. |
| Side effects | Original dictionary stays unchanged. |

A precondition specifies assumptions for a call; a postcondition describes what must hold after successful completion. The explicit rejection of bad input is also a contract. If the requirement fails to say how to handle blank input, clarify it instead of guessing what an existing implementation intended.

### 3.2 Error, defect and failure

In this lesson, **human error** means a mistaken decision or action; a **defect** (bug or fault) is a flaw in an artifact such as code, configuration or requirements; a **failure** is observed behavior that violates an applicable requirement. Python also uses the term error for execution problems and exception types; distinguish the terminology from the human-error meaning.

```text
Human misunderstanding: "zero means missing"
        |
        v
Defect in code: if amount == 0: replace with 1
        |
        v (only when triggered by input "0")
Failure: stored amount is 1 instead of 0
        |
        v
A meaningful test reports an expected/actual mismatch
```

A defect can remain dormant if no selected input triggers it. A failing test can also be caused by incorrect test data, a faulty expected result, an unavailable dependency or a test setup problem. A failing test is evidence to investigate, not automatic proof of a production-code defect. Debugging identifies and corrects causes; testing reveals or evaluates behavior. These activities work together but are not identical.

### 3.3 Verification, validation and limitations

Verification asks whether the artifact satisfies specified requirements. Validation asks whether those requirements and the resulting software meet actual user or stakeholder needs in the intended context. A program that correctly enforces a limit of 100 can still be unsuitable if the business needs amounts up to 1,000. Both questions matter. Tests, reviews and user acceptance provide complementary forms of evidence.

Testing can establish that selected observations match selected expectations under the tested conditions. It cannot ordinarily establish that every possible input, environment, timing and interaction is correct. For example, a suite checking only `"12"` may pass while `"0"` is broken. Even executing every source line does not prove that every useful assertion was made. Mathematical proof, where applicable, is a different method and has its own assumptions. No green suite alone proves defect-free, secure or production-ready software.

### 3.4 Manual versus automated testing

In manual execution, a person supplies inputs, observes behavior and compares it with expectations. In automated execution, code or a tool performs repeatable checks and records a result. Humans still design the requirement, determine the expected result and judge adequacy. Both can target any level.

| Method | Useful for | Limitations |
|---|---|---|
| Manual scripted checks | First-time CLI exploration, checking a new user journey, unusual display behavior | Repetition is labor-intensive; results depend on careful recording. |
| Manual exploratory testing | Discovering unexpected behaviors as the investigator learns about the system | Findings need reproduction; not a substitute for repeatable checks. |
| Automated tests | Repeated behavior checks after changes, deterministic transformations, pipeline verification | Require maintenance and meaningful oracles; setup and environment can fail. |
| Static review (complementary) | Finding a missing condition or unclear requirement without executing it | Does not show runtime behavior by itself. |

If you manually run a script and see `0`, you have one observation. A test containing `assert actual == 0` can repeat that comparison and report a failure automatically when actual behavior changes.

## 4. Anatomy of a useful test

| Term | Meaning |
|---|---|
| System under test (SUT) | The function, component or application being evaluated. |
| Test boundary | Which components are inside the behavior being tested and which are outside it. |
| Dependency | A collaborator or resource the SUT needs, such as a parser, database or clock. |
| Test case | A defined scenario with inputs, initial state, action and expected observations. |
| Test oracle | The basis for deciding whether an observation is correct: a requirement, hand calculation, trusted reference, invariant or explicitly approved expected data. |
| Test data | Values and files supplied to exercise the behavior. |
| Test fixture | Preparation and associated cleanup, such as a fresh temporary directory. Pytest also has a specific fixture API taught next. |
| Assertion | An executable check of an expected condition. |
| Test suite | A collection of tests grouped for execution. |
| Test runner | A tool that discovers or selects, executes and reports tests. |
| Isolation | Controlling state and dependencies so a test's result is not contaminated by unrelated tests or live resources. |
| Regression | A previously working behavior stops working; regression testing checks that established behavior still works after change. |

A test has a basic flow:

```text
Requirement -> independently chosen expected result
                              |
Prepare known state -> execute actual behavior -> observe actual result
                              |                         |
                              +---- compare <-----------+
                                       |
                           pass / mismatch / execution issue
                                       |
                                  release resources
```

For an amount of `"007"`, calculate the expected integer `7` from the contract before reading the implementation. `assert actual == 7` can reveal a wrong conversion. `assert actual == actual` cannot; comparing against the same implementation called a second time also fails to provide an independent oracle. A truthiness check such as `assert actual` would incorrectly reject a valid zero. Prefer an assertion that checks the relevant behavior, including type when the contract distinguishes integer from string or boolean. Do not automatically accept actual output as the new expectation just to make a test pass.

A test can check more than one observation if they describe the same coherent behavior, e.g., exit status, output and generated file for one import. The next lessons cover test structure, boundary selection and exception contracts in more detail.

## 5. Three test levels: scope before tool

### 5.1 Unit testing

A unit test targets a small meaningful unit of behavior, such as a pure function, class or cohesive group of functions. It exercises that unit directly, keeping irrelevant dependencies outside the boundary. A function can call real deterministic helpers and still be treated as a unit under a team's declared convention. Unit does not universally mean exactly one function or exactly one assertion.

Example: call `normalize({'amount': '0'})` and compare its returned dictionary and input state to independent expectations. There is no filesystem, database or process startup. This is cheap to repeat and usually localizes a failure to a small area. It cannot establish that the CSV parser supplies the right values or that the database stores them correctly.

### 5.2 Integration testing

An integration test checks how two or more real components interact across a meaningful boundary. The components may be in one process or separate processes. The target is the interface behavior: argument shape, encoding, schema, persistence, transaction, or error propagation.

Example: supply a synthetic CSV to an import function that really parses it, normalizes records and writes them using SQLite. Open the resulting database separately and compare the persisted rows with independently calculated values. Real local components exercise compatibility without a live server. Calling a fake database instead would not verify actual SQLite behavior, though a test with a fake could be useful for another purpose.

Integration tests may be narrow (one adapter and database) or broader (a complete subsystem). They often cost more to set up and diagnose than a pure unit test. Do not call a test E2E merely because it uses a database.

### 5.3 End-to-end testing (E2E)

An E2E test exercises a complete declared system or workflow through its real external interface and evaluates its user-observable result. That interface might be a CLI, HTTP API or UI. It does not need to be a browser test. The relevant endpoints depend on the system boundary under evaluation.

Example: launch the actual Python CLI in a new interpreter, pass file paths via command-line arguments, wait for termination, and check its exit status, stdout, stderr and persistent database. It covers command parsing, application wiring, transformation, storage and the exposed outcome for this local application. It does not cover installing a packaged application, deployment, real production data, an external service or an entire business process beyond this application.

Because more components participate, E2E tests can reveal wiring, configuration and process-level issues that direct function calls miss. Diagnosis may be harder because a mismatch can originate anywhere along the path. Use E2E for important journeys and representative failures, rather than repeating every low-level input at this level.

### 5.4 Compare the boundaries visually

```text
                     Local amount-import application
 User/runner
     | command-line arguments
     v
 [CLI / main] -> [CSV reader] -> [normalize] -> [SQLite writer] -> database
     |                                                               |
     +---------------- stdout / stderr / status --------------------+

 Unit:                          | normalize |
 Integration:    | CSV reader + normalize + SQLite writer + actual DB |
 E2E:      | real process entry point -> complete path -> observable result |
```

The integration test calls `import_amounts()` directly, bypassing `main`. The E2E test invokes the script from outside its process. The unit test calls `normalize()` alone. Each is independent; the E2E test does not run the unit test or depend on its success.

| Attribute | Unit | Integration | E2E |
|---|---|---|---|
| Typical scope | Small behavior | Collaboration across a boundary | Complete declared workflow |
| Real collaborators | As needed, usually cheap/pure | At least the interaction of interest | All components relevant to the chosen end-to-end path |
| Environment | In-process, minimal | Local file/database/service environment as needed | Real entry point and representative environment |
| Feedback cost | Usually low | Often medium | Often higher |
| Diagnostic precision | Usually high | Intermediate | Often lower |
| Best at detecting | Calculation and rule defects | Mapping, persistence, interface defects | Wiring, startup, user-facing outcome defects |
| Not established | Real integrations or complete journey | External entry point if bypassed | Exhaustive low-level cases or full production equivalence |

These are tendencies, not universal rules. A large CPU-intensive unit test may cost more than a tiny CLI E2E. Some teams distinguish component, component-integration, system-integration, system and acceptance testing separately; others use these three engineering labels. Agree on definitions in the test plan. Test *type* (security, regression, performance, functional) is a different dimension from test *level*. A regression test can be unit, integration or E2E.

### 5.5 Dependency and environment decisions

Isolation is not the same as mocking everything. A real SQLite database in a new temporary directory can be isolated from other tests and still provide real integration evidence. A test double is a controlled substitute for a collaborator; detailed types and patching belong to lesson 07. If a dependency is replaced, explicitly state what real behavior is no longer exercised.

A test environment includes the interpreter, dependencies, OS, working directory, filesystem, configuration, permissions, and any services used. Keep test data synthetic; use a private temporary directory per test, close database connections and files, avoid real credentials and external APIs, and do not depend on previous tests creating state. Use the same approved Python environment to run the suite and the child process. Time, randomness and concurrency can introduce nondeterminism; use explicit inputs here and defer their advanced control to M20. A temporary directory is not a full security sandbox and does not automatically isolate every environment variable or process.

## 6. Designing a portfolio: test pyramid and trade-offs

```text
                  /\
                 /E2\         A few critical complete journeys
                / E  \
               /------\
              /Integration\   Meaningful real interface checks
             /--------------\
            /      Unit      \ Many focused logic checks
           /__________________\
```

The pyramid is a heuristic, not a compulsory ratio, coverage target or standard. Favor a substantial base of fast meaningful checks where business logic can be isolated, add real integration checks for interactions, and retain important full workflows. A data adapter with little independent logic may legitimately have many integration tests. A pure utility may need no CLI E2E tests at all. A high-risk user journey may justify extra system checks. Neither a pyramid-shaped inventory nor a particular percentage guarantees quality.

**Hypothetical calculation (not a measured benchmark).** Suppose 40 unit tests average 0.01 seconds, 10 integration tests average 0.20 seconds and 3 E2E tests average 1.50 seconds. Ignoring runner overhead and assuming serial execution:

- Unit: 40 × 0.01 = 0.40 seconds.
- Integration: 10 × 0.20 = 2.00 seconds.
- E2E: 3 × 1.50 = 4.50 seconds.
- Total: 6.90 seconds for 53 tests. Moving all 53 scenarios to E2E at the assumed 1.50 seconds would take 79.50 seconds, about 11.5 times the estimated time. That does not imply the suites would have equal effectiveness or that any actual application achieves these durations.

Execution cost is only one factor. Include environment maintenance, storage, debugging time, flaky failures, developer feedback delays and risk of missed defects. Real external service tests may incur API charges and require authorization; none are needed here. In practice select the smallest scope that can reveal a specific risk, then add broader evidence for integration and user-visible behavior. Avoid duplicate assertions without a reason; checking zero at multiple levels in the guided specimen is deliberate because each level verifies a different representation or outcome.

**Decision procedure:** Write the requirement → identify its likely failure modes and impact → choose the narrowest boundary capable of observing the failure → choose real collaborators or controlled substitutes deliberately → establish an independent oracle → run and record → decide what remains untested. If an important failure cannot be seen at the chosen boundary, add another test level rather than asserting stronger conclusions from the same evidence.

## 7. Tools and safe preparation

### 7.1 `unittest` and pytest

`unittest` ships with Python and supplies a class-based test-case API, assertions and a runner. pytest is a separately installed framework that supports plain test functions, readable assertions and other features introduced in lesson 02. Both can run tests at all three levels; the scope of the test determines its classification, not the package name.

A plain Python `assert expression` raises `AssertionError` if the expression is false in normal execution. Python can remove ordinary assert statements when optimization is enabled (`-O` or `PYTHONOPTIMIZE`). Use explicit validation (`raise ValueError(...)`) for application input; never rely on `assert` for authorization or rejection of untrusted input. Pytest normally rewrites assertions in collected test modules to improve diagnostic output; that mechanism is not runtime input validation. Run these examples without optimization.

### 7.2 Local workspace setup

Create a fresh empty folder named `test-levels-workspace` outside the curriculum tree, in a user-owned location. All scripts listed below are disposable learner files, not additional curriculum files. Use an ordinary account, no administrator privileges, no production or corporate environment, no real tokens or datasets. Stop if you cannot identify the directory or dependency source. Do not overwrite an existing workspace of the same name.

In a terminal whose working directory is that new folder, choose the appropriate interpreter. On Windows, if `python` does not target the required version, use `py -3.13` for the venv creation step. On macOS/Linux, use `python3.13` if needed.

```bash
python --version
python -m venv .venv
```

Activate the environment using **one** of these commands appropriate to your shell:

| Shell | Activation command |
|---|---|
| Linux/macOS Bash or zsh | `source .venv/bin/activate` |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |

If PowerShell blocks activation, do not change machine security policy; use `.\.venv\Scripts\python.exe` directly in place of `python` throughout. On POSIX the corresponding interpreter is `./.venv/bin/python`.

```bash
python --version
python -m pip --version
python -m pip install pytest==9.0.2
python -m pytest --version
python -m pip freeze
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -c "import sys; print(sys.executable, sys.flags.optimize)"
```

Installing pytest downloads and installs code, including dependencies, unless an approved local wheelhouse is used. Review the official package identity (`pytest`), version and approved index before installing. The version pin here aligns the demonstration; it is not a vulnerability assessment or a complete transitive lock. Record resolved versions locally and follow M08 dependency policy. Do not disable TLS verification, bypass organizational policy, or install from a random mirror. If installation or SQLite support is unavailable, complete theory and the optional unittest example first, then mark pytest/SQLite practical work pending. No paid service is needed.

Run the tests from the workspace root. Use a clean environment without unrelated plugins; if your existing environment has unexpected plugins, investigate or use `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` (set only for the current test session using your shell's environment-variable syntax) to disable automatic third-party plugin loading. No custom plugin is required. Confirm `sys.flags.optimize` is 0. The application supports Python 3.13 in this lesson; the explicit SQLite `autocommit` argument requires Python 3.12 or later. A different OS or interpreter must be tested locally before claiming compatibility.

## 8. Guided practical exercise A — Test one application at three levels

**Difficulty:** beginner to intermediate. **Purpose:** design evidence for a deterministic rule, a real data adapter and a real CLI. **Prerequisites:** section 2 and section 7. **Tools:** Python 3.13, pytest, standard-library CSV, SQLite, subprocess, pathlib and tempfile. **Deliverables:** the disposable code below, prediction table, actual command logs and boundary justification. This is a small local teaching specimen, not the later module project or an enterprise import system.

### 8.1 Problem, contract and constraints

Import a small, synthetic one-column CSV into a new local SQLite database. Amount is a nonnegative integer in the inclusive range 0–100. Input file is UTF-8 without a byte-order mark, at most 4,096 bytes, with exactly the header `amount` and at most 100 data records. Standard CSV quoting is permitted according to the Python reader; each data record must have one field. A header-only file is allowed; an actual empty file, blank data row, extra field, missing value or invalid amount is rejected. The unit interface accepts a dictionary containing an `amount` key with a string value; unrelated keys are ignored, and the return value contains only `amount`.

After stripping surrounding whitespace, the string must contain one to three ASCII decimal digits; leading zeros are permitted. No signs, decimal points, booleans, missing values, or Unicode digit variants. The range rule applies after conversion. New output must preserve duplicates and input order, and must not modify the source. Use only new output paths under a private temporary directory. Existing paths are rejected; no concurrent writers, symlinks, hostile directories or untrusted large workloads are in scope. Never point the example at a real database.

| ID | Contract |
|---|---|
| R1 | `normalize` converts an allowed amount to an integer, returns a new dictionary and leaves input unchanged. |
| R2 | Invalid unit values raise `ValueError`; invalid file structure, size or records are rejected before the output database is created. |
| R3 | Successful import creates a database table `amounts(position, amount)` with one-based positions and integer amounts in input order, including zero and duplicates; return the imported count. |
| R4 | Header-only file creates an empty table; existing output path is refused without overwriting. |
| R5 | CLI with two valid path arguments writes the DB, prints `Imported N record(s).` to stdout, no stderr and returns exit code 0. |
| R6 | Expected data, file, CSV or SQLite errors result in CLI exit 2, no success message, generic stderr `Import failed.`; incorrect argument count yields a usage line on stderr and exit 2. |

For R2, data/structure errors raise `ValueError` or `csv.Error` (invalid UTF-8 raises `UnicodeDecodeError`, a `ValueError` subtype). File and database access errors may raise their own `OSError` or `sqlite3.Error` types to the caller. The lab validates the full batch before reserving output. On a later storage error, a newly reserved empty/incomplete DB may remain; the transaction rolls back on ordinary exceptions but the filename itself is not rolled back. Treat that output as failed, discard the entire private temporary test directory and retry only with a new path. No atomic publication, crash durability or hostile-filesystem guarantee is claimed; those topics belong to M17–18.

### 8.2 Independent expected values first

Before copying the code, calculate the expected table:

```csv
amount
0
007
100
007
```

| Position | Raw text | Expected persisted integer |
|---:|---|---:|
| 1 | 0 | 0 |
| 2 | 007 | 7 |
| 3 | 100 | 100 |
| 4 | 007 | 7 |

Count is 4. Do not calculate the expected output using the application under test. The result is known from the requirements and manual conversion. For input `amount\n12\n101\n`, the second data value violates the upper limit, so no DB should be created. For an existing output, rejection must preserve its contents. Record these before implementation.

### 8.3 Local architecture and minimal API bridge

```text
normalize(record)                  no I/O; conversion rule
read_amounts(source)               bounded bytes -> CSV -> list[int]
write_database(target, amounts)    exclusive file reservation -> SQLite transaction
import_amounts(source, target)     coordinates read and write, returns count
main(argv)                         CLI args -> import -> streams/status
```

SQLite is an embedded database engine accessible through Python's `sqlite3` standard-library module. No server or credentials are required. A table has named columns; `CREATE TABLE` defines them, `INSERT` writes rows and `SELECT ... ORDER BY position` retrieves rows in a defined order. A connection represents access to the database. `?` placeholders bind data values separately from SQL syntax. `with conn:` commits or rolls back the current transaction under the configured transaction mode, but does not itself close the connection. `contextlib.closing` ensures `close()` is called. `autocommit=False` explicitly selects transaction behavior rather than relying on a changing default. Details are taught in M14 and M17.

`subprocess.run` starts a child process and waits for its termination. A command is passed as a list of arguments, with `sys.executable` selecting the same interpreter as the runner. `shell=False` avoids invoking a shell for this command; arguments and paths still need to be controlled. `capture_output=True` gathers both streams, `text=True` decodes text, `timeout=10` is a bounded wait for this small child, and `check=False` allows a test to examine nonzero status deliberately. `run` kills and waits for the direct child on timeout; initial process startup may not be interruptible immediately. This is not a general process-tree sandbox or output-size limiter. The specimen emits a short summary and starts no descendant processes.

### 8.4 Create the application

In the disposable workspace create `amount_import.py` with this exact content. Do not copy it into a real application without reviewing the contract and risks.

<!-- file: amount_import.py -->
```python
import csv
import io
import sqlite3
import sys
from contextlib import closing
from pathlib import Path

MAX_BYTES = 4096
MAX_RECORDS = 100


def normalize(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    raw = record.get("amount")
    if not isinstance(raw, str):
        raise ValueError("amount must be text")
    text = raw.strip()
    if not (1 <= len(text) <= 3 and text.isascii() and text.isdecimal()):
        raise ValueError("amount must contain 1 to 3 ASCII digits")
    amount = int(text)
    if not 0 <= amount <= 100:
        raise ValueError("amount outside allowed range")
    return {"amount": amount}


def read_amounts(source):
    with source.open("rb") as file:
        raw = file.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError("input too large")

    amounts = []
    with io.StringIO(raw.decode("utf-8"), newline="") as text_file:
        reader = csv.reader(text_file, strict=True)
        if next(reader, None) != ["amount"]:
            raise ValueError("invalid header")
        for row in reader:
            if len(row) != 1:
                raise ValueError("expected one field")
            if len(amounts) >= MAX_RECORDS:
                raise ValueError("too many records")
            amounts.append(normalize({"amount": row[0]})["amount"])
    return amounts


def write_database(target, amounts):
    # Reserve a new file; never truncate an existing file.
    with target.open("xb"):
        pass
    with closing(sqlite3.connect(target, autocommit=False)) as conn:
        with conn:
            conn.execute(
                "CREATE TABLE amounts (position INTEGER PRIMARY KEY, amount INTEGER NOT NULL)"
            )
            conn.executemany(
                "INSERT INTO amounts (position, amount) VALUES (?, ?)",
                enumerate(amounts, start=1),
            )


def import_amounts(source, target):
    amounts = read_amounts(source)
    write_database(target, amounts)
    return len(amounts)


def main(argv):
    if len(argv) != 2:
        print("Usage: amount_import.py INPUT.csv OUTPUT.db", file=sys.stderr)
        return 2
    try:
        count = import_amounts(Path(argv[0]), Path(argv[1]))
    except (ValueError, OSError, csv.Error, sqlite3.Error):
        print("Import failed.", file=sys.stderr)
        return 2
    print(f"Imported {count} record(s).")
    return 0


if __name__ == "__main__":
    raise SystemExit(main(sys.argv[1:]))
```

**Walkthrough.** `normalize` first verifies the dictionary and string types, then trims and checks the text. The allowed representation is explicit, preventing a loose conversion such as `int(True)` from accepting an unwanted boolean. A range check permits zero and 100. A new dictionary avoids mutation. `read_amounts` opens the file in binary mode and reads at most 4,097 bytes, so the check occurs before decoding the full input. `StringIO` provides a text stream to CSV parsing after UTF-8 decoding. Reading the header with `next(..., None)` gives a clear rejection for an empty file. Each data row must contain one field, and the record limit is checked before appending. Only when reading and validation succeed does the coordinator create the output. The writer uses exclusive binary creation (`xb`) and parameter binding, then commits on success and closes the connection. The CLI translates selected expected exceptions to a generic failure without printing raw data or a misleading success message. Unexpected programming errors remain visible instead of being suppressed by a blanket `except Exception`. The main guard allows tests to import functions without running the CLI.

**Resource reasoning.** For a string of length L, trimming and checking it cost O(L) time and can allocate O(L) space, with the converted amount limited to three digits. The importer holds at most the byte budget, decoded text, and 100 amounts; in a generalized unbounded version this is O(B + N) memory for B input bytes and N records. CPU parsing/validation scales with input size, while database write cost also depends on SQLite and filesystem behavior. The example does not measure time or claim strict database time complexity, power-loss safety, or protection against arbitrary hostile input. The small limits are lab design choices. Test file content and filenames are controlled; the script does not enforce directory containment and must not be given untrusted paths.

### 8.5 Manual observation and isolated automated unit tests

First run this one-off manual check from the workspace and compare with your prediction:

```bash
python -c "from amount_import import normalize; print(normalize({'amount': '0'}))"
```

Expected display: `{'amount': 0}`. This manual observation is not yet a repeatable assertion.

Create `test_unit.py`. Every `test_...` function is one collected pytest case here. `pytest.raises` is used only as a small preview: it fails the test if the operation does not raise a matching exception; detailed exception contracts are lesson 08.

<!-- file: test_unit.py -->
```python
import pytest

from amount_import import normalize


def test_zero_is_preserved():
    original = {"amount": "0"}
    actual = normalize(original)
    assert actual == {"amount": 0}
    assert type(actual["amount"]) is int
    assert original == {"amount": "0"}
    assert actual is not original


def test_normal_amount_and_leading_zeros():
    assert normalize({"amount": " 007 "}) == {"amount": 7}


def test_upper_boundary():
    assert normalize({"amount": "100"}) == {"amount": 100}


def test_out_of_range_rejected():
    with pytest.raises(ValueError):
        normalize({"amount": "101"})


def test_invalid_amount_representation():
    for invalid in ("", "-1", "2.5", "bad", "１２", True, None):
        with pytest.raises(ValueError):
            normalize({"amount": invalid})


def test_missing_amount_and_wrong_record_type():
    with pytest.raises(ValueError):
        normalize({})
    with pytest.raises(ValueError):
        normalize([])
```

The first check verifies both the result and its type (because `False == 0` in Python), checks that the original remains unchanged and confirms the returned dictionary is separate. Each case targets the public behavior, not internal implementation lines. The loop is a compact preview: lesson 02 will turn such input cases into separately collected parametrized tests. No real database, files or CLI execute. No mocks are necessary.

```bash
python -m pytest -q test_unit.py
```

Expected: 6 passing tests. If a test fails, inspect the mismatch before changing the implementation or test.

### 8.6 Integration tests with a real CSV and actual SQLite database

Create `test_integration.py`. `TemporaryDirectory` creates a separate private working directory for each case and cleans it up when its context ends normally or on an ordinary exception. The database is read through an independent connection and SQL query, not a production helper that might contain the same bug as the writer.

<!-- file: test_integration.py -->
```python
import csv
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

import pytest

from amount_import import import_amounts


def test_real_csv_to_sqlite_preserves_records():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source = root / "input.csv"
        target = root / "output.db"
        original = b"amount\n0\n007\n100\n007\n"
        source.write_bytes(original)

        count = import_amounts(source, target)

        assert count == 4
        assert target.is_file()
        with closing(sqlite3.connect(target)) as conn:
            actual = conn.execute(
                "SELECT position, amount, typeof(amount) FROM amounts ORDER BY position"
            ).fetchall()
        assert actual == [(1, 0, "integer"), (2, 7, "integer"),
                          (3, 100, "integer"), (4, 7, "integer")]
        assert source.read_bytes() == original


def test_header_only_creates_empty_table():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b"amount\n")
        assert import_amounts(source, target) == 0
        assert target.is_file()
        with closing(sqlite3.connect(target)) as conn:
            assert conn.execute("SELECT COUNT(*) FROM amounts").fetchone() == (0,)


def test_invalid_batch_creates_no_database():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b"amount\n12\n101\n")
        with pytest.raises(ValueError):
            import_amounts(source, target)
        assert not target.exists()


def test_malformed_csv_creates_no_database():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b'amount\n"12\n')
        with pytest.raises(csv.Error):
            import_amounts(source, target)
        assert not target.exists()


def test_existing_output_is_not_overwritten():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b"amount\n12\n")
        target.write_bytes(b"synthetic-existing-content")
        with pytest.raises(FileExistsError):
            import_amounts(source, target)
        assert target.read_bytes() == b"synthetic-existing-content"


def test_input_limits_rejected_before_output():
    for payload in (b"amount\n" + b"0" * 4090,
                    b"amount\n" + b"0\n" * 101):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            source, target = root / "input.csv", root / "output.db"
            source.write_bytes(payload)
            with pytest.raises(ValueError):
                import_amounts(source, target)
            assert not target.exists()
```

**Trace:** The first case enters `import_amounts`, which reads and normalizes four records, creates an output and commits. The separate query retrieves four rows in order, `typeof` confirms SQLite's stored value type, and the source bytes are checked for preservation. `fetchall()` returns a list of tuples; the test's literal tuples come from section 8.2. `ORDER BY` is necessary because an unordered SQL query does not promise row order. Checking existence before connecting prevents SQLite from inadvertently creating a missing database during verification. The invalid batch contains one valid and one invalid record; validation must reject the whole batch before output reservation, not write the first row. The malformed quote tests the actual CSV parser. The existing file case uses harmless sentinel bytes rather than risking real data. The two limit payloads contain 4,097 bytes and 101 records respectively (not large or resource-exhausting).

```bash
python -m pytest -q test_integration.py
```

Expected: 6 passing tests. These tests do not invoke `main`, pass arguments across a process boundary, or inspect CLI output. The real integration is intentionally local, not a substitute for another database engine's behavior.

### 8.7 End-to-end tests using the actual CLI

Create `test_e2e.py`. The absolute application path is determined from the test file, so changing the child working directory to a private directory does not break script discovery. The child starts a fresh Python interpreter; `-I` isolates it from user-site and `PYTHON*` environment settings. It is not a security sandbox. The program is a single script using only the standard library; later package layouts may require a different launch command.

<!-- file: test_e2e.py -->
```python
import sqlite3
import subprocess
import sys
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

SCRIPT = Path(__file__).resolve().with_name("amount_import.py")


def run_cli(root, *arguments):
    return subprocess.run(
        [sys.executable, "-I", str(SCRIPT), *map(str, arguments)],
        cwd=root,
        shell=False,
        stdin=subprocess.DEVNULL,
        capture_output=True,
        text=True,
        encoding="utf-8",
        timeout=10,
        check=False,
    )


def test_cli_success_writes_database_and_reports_count():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b"amount\n0\n12\n")

        result = run_cli(root, "input.csv", "output.db")

        assert result.returncode == 0
        assert result.stdout == "Imported 2 record(s).\n"
        assert result.stderr == ""
        assert target.is_file()
        with closing(sqlite3.connect(target)) as conn:
            assert conn.execute(
                "SELECT position, amount FROM amounts ORDER BY position"
            ).fetchall() == [(1, 0), (2, 12)]


def test_cli_invalid_input_reports_failure_without_output():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source, target = root / "input.csv", root / "output.db"
        source.write_bytes(b"amount\n12\n101\n")

        result = run_cli(root, "input.csv", "output.db")

        assert result.returncode == 2
        assert result.stdout == ""
        assert result.stderr == "Import failed.\n"
        assert not target.exists()


def test_cli_wrong_argument_count_reports_usage():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        result = run_cli(root)
        assert result.returncode == 2
        assert result.stdout == ""
        assert result.stderr == "Usage: amount_import.py INPUT.csv OUTPUT.db\n"
        assert list(root.iterdir()) == []
```

This suite exercises the same interface a CLI user invokes, not a direct call to `main`. The code checks both exit status and the side effect because a process could report success while producing wrong output. It checks stdout and stderr separately, including the error path. Text-mode subprocess output uses newline translation, so the tests expect `\n`. `check=False` does not mean ignore failures: assertions enforce the exact application exit codes. Timeout failure is surfaced rather than retried or hidden. Run only the reviewed fixed script with synthetic files. The test does not send network traffic or call arbitrary commands. Captured output is small by the specimen's design; do not reuse this pattern for unbounded external output without a separate limit.

```bash
python -m pytest -q test_e2e.py
```

Expected: 3 passing tests. Read the actual output and record any deviation.

### 8.8 Run the suite and inspect collection

The required workspace now contains `amount_import.py`, `test_unit.py`, `test_integration.py`, `test_e2e.py` and the local `.venv/`. Runner caches and Python bytecode may also appear. No permanent fixtures or databases are needed.

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q test_e2e.py test_integration.py test_unit.py
```

Collection should list 15 test functions (6 unit + 6 integration + 3 E2E). A full correct run should report `15 passed`; the reversed file order should report the same count. Timing and formatting vary. These are expected results, not a record of your execution. Collection-only inspects test discovery and imports test modules but does not run their test bodies. A successful collected test run is different from collection success. `python -m pytest` uses the selected Python environment and adds the current directory to the import path, which suits this flat lab layout. No test should be skipped or expected to fail in the baseline. A pytest exit code 0 indicates successful test-session completion (which can include skips), 1 indicates tests failed, and 5 indicates no tests collected; other nonzero codes can indicate execution or usage problems. Do not treat a collection error or missing tests as a pass.

### 8.9 Trace requirements to test evidence

| Requirement | Tests that directly check it | Level | Residual example |
|---|---|---|---|
| R1 conversion and zero | `test_zero_is_preserved`, `test_normal_amount_and_leading_zeros`, `test_upper_boundary` | Unit | More valid text forms, other dictionary keys. |
| R2 invalid data | `test_out_of_range_rejected`, `test_invalid_amount_representation`, `test_missing_amount_and_wrong_record_type`, `test_invalid_batch_creates_no_database`, `test_malformed_csv_creates_no_database`, `test_input_limits_rejected_before_output` | Unit/integration | Exact maximum byte size, wrong header, invalid UTF-8, extra fields remain learner test tasks. |
| R3 persisted records | `test_real_csv_to_sqlite_preserves_records` | Integration | Storage failure and concurrency not demonstrated. |
| R4 empty/existing | `test_header_only_creates_empty_table`, `test_existing_output_is_not_overwritten` | Integration | Hostile filesystem and crash behavior not covered. |
| R5 public CLI success | `test_cli_success_writes_database_and_reports_count` | E2E | Installed package command not tested. |
| R6 public CLI failure | `test_cli_invalid_input_reports_failure_without_output`, `test_cli_wrong_argument_count_reports_usage` | E2E | Missing input file and storage errors not exercised yet. |

Do not confuse traceability with exhaustive coverage. The matrix identifies evidence and gaps; it does not establish a universal percentage of correctness.

### 8.10 Optional comparison: a built-in `unittest` case

Create `unittest_demo.py` only in the disposable workspace. It is named differently to avoid adding a collected test to the required pytest inventory. This introduces a supplied class syntax as a preview; OOP belongs to M10. `TestCase` supplies `assertEqual`, which checks equality and reports a failure if it does not hold. This test has the same unit boundary as the earlier zero example.

<!-- file: unittest_demo.py -->
```python
import unittest

from amount_import import normalize


class TestNormalize(unittest.TestCase):
    def test_zero(self):
        self.assertEqual(normalize({"amount": "0"}), {"amount": 0})


if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v unittest_demo
```

Expected: one test run, `OK`. This is a smaller comparison test, not a replacement for the full suite. Explain why switching the runner has not changed the level. In the absence of pytest, this optional comparison and the manual check remain available, but the pytest demonstration is still pending.

## 9. Guided practical exercise B — Detect three controlled defects

**Difficulty:** intermediate. **Purpose:** demonstrate that the three levels notice different risks. **Prerequisites:** a green baseline in exercise A, ability to restore a single file, and understanding of the contract. **Environment and deliverables:** the same private workspace, no new dependencies, three one-change experiments, logs and a restored baseline. Each change is an intentionally faulty version used only for learning; do not retain it in the correct implementation. Never weaken or delete tests to make a run pass.

Before modifying anything, save the correct `amount_import.py` as a backup outside pytest discovery (for example `amount_import.py.baseline` in the workspace) or commit the baseline to a disposable Git repository. Inspect the backup. Keep the test files unchanged; record their inventory and optionally hashes. Modify **one** line or small block at a time; restore the original before the next defect. After each edit or restore, use your file manager to remove only the disposable workspace’s `__pycache__` directory if present; rapid same-size edits can otherwise reuse stale bytecode. Never remove caches outside this workspace. If you cannot restore the file reliably, stop and recreate the workspace from section 8.4.

| Fault ID | Exact controlled modification in `amount_import.py` | Expected failed levels | Expected unaffected level(s) |
|---|---|---|---|
| F1 — rule defect | Replace `return {"amount": amount}` with `return {"amount": 1 if amount == 0 else amount}`. | Unit, integration and E2E success path. | None of the three levels as a whole; many individual cases still pass. |
| F2 — storage mapping defect | Replace `enumerate(amounts, start=1)` with `((position, amount + 1) for position, amount in enumerate(amounts, start=1))`. | Integration persisted rows and E2E success path. | Unit. |
| F3 — CLI status defect | Replace only `return 0` in `main` with `return 1`. | E2E success path. | Unit and integration. |

For each modification run the three levels separately (commands in section 8), record which tests fail, then run the full suite. Inspect each failing assertion: F1 should show 0 vs 1 at the function or persisted rows; F2 should show changed database values; F3 should show the actual return code 1 rather than 0. A syntax error or import error is not the intended signal. Restore the original implementation, run the full suite again and confirm 15 passing tests and unchanged test inventory. Use a new temporary directory for every case; no live data is involved. The purpose of a controlled fault is to test the sensitivity of the checks, not to compute a formal mutation score (M20).

Record this table with actual results, not the predictions copied above:

| Fault | Test(s) failing and actual mismatch | Unit result | Integration result | E2E result | Restore result |
|---|---|---|---|---|---|
| F1 | | | | | |
| F2 | | | | | |
| F3 | | | | | |

Interpretation: a broader test can reveal a narrow defect too, but a focused test often explains it more directly. If F2 leaves unit tests green, this is not a unit-testing defect: storage is outside that unit boundary. If F3 leaves direct integration tests green, the CLI is outside their boundary. Together these checks provide complementary evidence.

## 10. Troubleshooting and engineering review

| Symptom | Investigate | Correct response |
|---|---|---|
| `No module named pytest` | Interpreter and environment path | Use the intended venv and approved installation; do not install globally to hide setup issues. |
| `ModuleNotFoundError: amount_import` | Current directory, exact filename and import path | Run from the disposable workspace root with `python -m pytest`. |
| No tests collected or collection error | Naming, syntax and actual inventory | Fix discovery or setup before evaluating behavior. |
| Unit pass, integration fail | Data shape, CSV header, SQLite mapping, transaction and query order | Compare actual rows with independent literal expected rows. |
| Integration pass, E2E fail | Script launch, path resolution, args, streams and exit status | Inspect `returncode`, stdout and stderr; verify child interpreter and CWD. |
| DB locked / cleanup fails | Open connections, concurrent writer, directory permissions | Close resources, stop competing local processes you own, use a fresh test directory. Never delete a live DB. |
| Timeout | Child command, unexpected blocking or environment startup | Stop, inspect the bounded local child failure; do not increase indefinitely or auto-retry. |
| Fails only when run with another test | Shared state, file reuse, environment or mutable input | Run alone and in alternate order; isolate setup. Do not rely on ordering. |
| All tests pass but a known fault survives | Oracle, selected input, boundary and collection | Add or strengthen a meaningful test; do not claim the behavior is correct. |

Common misconceptions: a function containing a single assert is not automatically a good test; a test that only checks a return code may miss wrong persisted values; an integration test with every dependency faked does not verify the removed real boundaries; E2E is not a synonym for browser testing; a large suite can still miss the highest-risk behavior; passing a suite is not a production release approval.

For debugging now, reproduce the mismatch with the smallest relevant test and observe actual values. Later lessons teach debugger commands, call stacks, logging and minimal reproductions systematically. Avoid random changes. Preserve the intended expected result unless the requirement itself is formally corrected.

## 11. Real-world application and architectural judgement

The same boundary-first reasoning applies in different engineering domains. The following examples are design scenarios, not claims of completed production deployments.

| Domain | Unit example | Integration example | E2E example |
|---|---|---|---|
| Software/backend engineering | Order discount computation | Repository ↔ real local database mapping | Submit order through local API, observe stored order and response |
| Data engineering | Normalize a missing-value marker without losing zero | Read CSV and write a local table with a verified schema | Execute a synthetic batch job from CLI and inspect result/exit status |
| DevOps/SRE | Configuration precedence rule | Configuration reader ↔ service startup check | Start a small service through its actual entry point and exercise health workflow |
| ML engineering | Deterministic preprocessing and feature ordering | Schema validator, preprocessing and loading a trusted local model artifact | Run a local inference pipeline on synthetic samples and inspect output contract |
| MLOps | Model-version selection rule | Artifact metadata ↔ registry adapter in a controlled environment | Local evaluation job runs from entry point and emits a report tied to a version |
| Generative AI | Prompt construction and output parser | Retrieval adapter ↔ local index; controlled provider interface | Synthetic user request through local app with a controlled model endpoint |
| AI agent engineering | Tool argument validation or routing rule | Tool adapter ↔ permitted local tool in an isolated environment | Complete synthetic agent workflow with restricted tools, verify observable effects |
| AI infrastructure | Budget arithmetic or routing predicate | Request scheduler ↔ actual local queue/worker | Local inference request through a gateway to a worker and response |

A fake LLM response can support deterministic application checks but does not verify an actual provider's model behavior, billing, latency or availability. If an E2E application test uses a controlled model substitute, explicitly scope its claim to the application workflow with that substitute. ML quality and stochastic LLM behavior need appropriate datasets, evaluation and risk controls in later disciplines. These are distinct from deterministic software correctness checks. Never require paid API calls, real model secrets or production data for this lesson.

**Stage project transfer:** the future data-quality and transformation pipeline, rule-based risk-review engine and reusable Python validation library will use pure rule tests, real adapter checks and a few workflow tests. The module's faulty-data-transform project will extend these practices with systematic debugging and regression-first repair, rather than simply reusing this guided implementation as a completed project.

## 12. Independent practice and mini-project

Attempt these without AI-generated solutions. The hints are progressive; read a hint only after an attempt. Reuse the private workspace and tools in section 7, and save your own evidence separately outside the curriculum tree. Expected outcomes are behavioral requirements; implementation solutions are intentionally not supplied.

### Exercise C — Classify six test scenarios (beginner)

For each scenario identify SUT, real dependencies, boundary, level, what a pass means and one untested risk. Give a reason, not just a label.

1. Call a pure function that formats a customer ID and compare against a literal string.
2. Execute a real CSV parser and an SQLite writer using a fresh file without invoking the application CLI.
3. Launch a CLI with two path arguments and inspect output and status.
4. Call a function with an in-memory fixed collaborator instead of a real database; compare its return value.
5. Call a real local HTTP client against an authorized disposable local service to check request/response serialization, bypassing the rest of the application (design only; do not start a server).
6. Invoke an entire local inference application through its CLI using a trusted local model and synthetic input (design only; no model download or execution required).

Acceptance: all six classifications must be defensible relative to the declared boundaries, with at least three distinct real risks listed for each of the three levels across your answers. Explain where an alternative team convention could reasonably differ. Hint 1: ask which behavior is being evaluated. Hint 2: a real dependency alone does not make a test E2E.

### Exercise D — Strengthen the import contract evidence (intermediate)

Add independent tests in the disposable workspace for a wrong header, empty file, extra field, invalid UTF-8, a missing input path and exactly 100 records. Decide whether the failure is best observed at the unit, integration or CLI boundary. For each case write a test ID, requirement ID, input, expected state and expected exception/status before implementation. Use local synthetic files only, at most 4,097 bytes per file, 101 records per file, no new dependencies. The limit-plus-one cases already exist in the baseline. Add a case of your own for an allowed representation that the baseline does not test.

Acceptance: each new test is collected, checks the intended behavior with an independent oracle, leaves no unwanted state, and the full expanded suite passes without weakening any original assertion. For missing input, verify meaningful public failure behavior rather than accepting any exception. For exactly 100 records, check correct record count and representative persisted values. For rejected file data, check that no output DB is created. Explain why checking only an exception is insufficient for requirements involving side effects. Run each new test alone and the complete suite; record both results and investigate any mismatch. Restore known-good files if you accidentally change production code. Hints: use `TemporaryDirectory`; write raw bytes to represent invalid encoding; use literal rows and explicit counts rather than calculating expected values by calling the importer. No complete solution is provided.

### Exercise E — Independent mini-project: local sensor-reading converter (intermediate)

**Problem.** Implement a different local Python application that converts integer Celsius readings to integer Fahrenheit readings. It uses a CSV header `celsius` and a new local JSON result file instead of SQLite. Celsius values are restricted to multiples of 5 in [-40, 50]; the required conversion is `F = (C × 9) / 5 + 32`, an integer under this restriction. Preserve input order and duplicates. Accept signed decimal ASCII text, surrounding whitespace allowed, with at most two digits excluding an optional leading minus; no plus sign, booleans or blank values. A header-only file produces an empty JSON list. Invalid rows or malformed input must be rejected before creating output. The public function `convert_celsius(raw)` returns an integer or raises `ValueError`. The CLI takes input and new output paths, reports count on stdout and exit 0 for success; exit 2 and a generic stderr diagnostic for expected input or file errors, no success message. Use explicit UTF-8 and refuse overwriting existing outputs; ordinary storage failures may leave a newly created partial file, which must not be treated as valid. Do not promise atomic writes (M18 owns that).

**Examples:** `0` → 32, `-40` → -40, `50` → 122, `25` → 77. `6`, `55`, `-45`, `"bad"` and empty values are rejected. A CSV containing `0`, `-40`, `25` should yield JSON equivalent to `[32, -40, 77]`. Calculate additional expected values independently before implementing.

**Environment and constraints:** use Python 3.13, pytest and standard library only; create `sensor_convert.py` and your own `test_sensor_unit.py`, `test_sensor_integration.py`, `test_sensor_e2e.py` in a fresh disposable workspace, separate from the earlier specimen. These are learner files, not curriculum tree additions. Limit each input to 4,096 bytes and 100 rows, restrict local tests to user-owned temporary directories and a reviewed fixed subprocess with a 10-second timeout. No network, credentials, third-party data, concurrency or privileged actions. Clean up the directories and close resources. If an expected failure leaves a partial newly created output, discard only the private test directory and run with a new path. Stop on unexpected effects.

**Implementation guidance:** write a requirements table; hand-calculate oracles; separate pure conversion from CSV/JSON I/O and CLI; test the conversion independently, then real parsing/output, then the public process. Use integer arithmetic with an explanation of why division is exact for permitted inputs. Include normal, lower/upper boundary, invalid values, empty input, existing output and at least one CLI failure. Introduce one harmless defect in a disposable copy to see which level catches it, record failure and restore. Hint 1: the pure function needs no file. Hint 2: reading back a JSON file with `json.loads` can compare actual list content to a literal expected list. Hint 3: an integration test should bypass the CLI, and an E2E test should invoke the actual CLI rather than calling the function directly.

**Acceptance criteria:** at least four independently designed unit cases (including both endpoints, zero and a rejection), three real integration cases (success with ordered duplicate values, empty input behavior and invalid batch without output), one existing-output preservation check, and two actual CLI cases (success and expected failure). Verify output values and type, process status and side effects where appropriate. Include a known-fault negative control and restored green run. Do not use arbitrary test-count targets as a quality claim; justify why the chosen cases target important risks. Submit source, tests, requirements-to-test matrix, command transcript, controlled failure and restoration evidence, limits and explanation. The full later module project remains a separate task.

## 13. Knowledge assessment (no answers supplied before your attempt)

Answer in your own words, using a small example or counterexample where helpful.

1. Why can a program run successfully but violate its contract? Differentiate a human error, defect and failure.
2. How do verification and validation differ? Give a case that passes verification but fails validation.
3. What makes an oracle independent? Why is a truthiness check inadequate for a valid zero?
4. Distinguish a test case, fixture, runner and suite.
5. Explain the unit, integration and E2E boundaries in the amount importer without referring to filenames as proof.
6. Why is a real temporary SQLite database both isolated and useful integration evidence?
7. Explain why F2 is not detected by the unit suite and why the E2E suite can detect F1 as well as F3.
8. Why is `returncode == 0` insufficient as the only E2E assertion?
9. Describe a valid use of a test double and what evidence it removes.
10. Explain why the test pyramid is a heuristic. Give a reasonable architecture where integration tests dominate.
11. Using a new hypothetical suite of 20 unit tests at 0.02s, 5 integration tests at 0.3s and 2 E2E tests at 2s, calculate serial duration excluding overhead. State two reasons actual duration may differ.
12. What evidence would convince you that tests ran rather than merely being discovered? Why are missing tests and skipped tests not passes?
13. Explain why input validation should not depend on ordinary Python assertions and why the guided import is not a complete security control.
14. For a local ML prediction pipeline, identify one risk at each level and distinguish software checks from model-quality evaluation.
15. Describe how you would investigate a failing test without randomly changing the application or expected value.

## 14. Evidence, mastery gate and safe cleanup

### 14.1 Evidence template for your own notes

| Field | Record |
|---|---|
| Date and environment | Python version, interpreter path, OS, pytest and SQLite versions, resolved dependency versions. |
| Code identity | Local Git revision or hashes of source and test files, baseline and changed files. |
| Requirements and oracle | Contract IDs, input, manually derived expected results and assumptions. |
| Test inventory | Collection command, test IDs, expected and actual counts by level. |
| Execution | Exact commands, actual output, exit status, pass/fail/skip/error counts. |
| Fault experiment | Modified line, predicted and actual failing assertions, restored revision and rerun. |
| Isolation and cleanup | Temporary paths under your control, closure and cleanup observations, alternate order run. |
| Remaining risks | Untested cases, environment differences, external dependencies not exercised. |
| Independent work | Exercise attempts, your own decisions, explanation, reviewer/feedback if available. |
| Disposition | PASS / NEEDS REWORK / BLOCKED; do not mark PASS if a mandatory item is missing. |

Capture actual outcomes rather than copying expected transcripts. Do not include secrets, unrelated environment-variable values or real customer records in evidence. If retaining paths, remove unnecessary identifying information. Record skips and errors explicitly. Where tools are missing, record why and repeat when available.

### 14.2 Independent AI-assisted coding verification

First implement and predict results without AI. If an AI assistant later proposes a fix, review the changed code and test diff, verify its dependency names and commands, and check whether it removed a failing test, broadened a catch, changed an expected value, patched the SUT, or silently skipped a case. Recalculate expectations from the requirement, run the selected tests and entire suite yourself, and use at least one independently chosen holdout scenario. Do not trust an AI statement that tests passed without logs tied to the actual revision. Explain every changed line, what failure the test catches, and what it cannot prove. Repeat a small change and diagnosis without AI.

### 14.3 Measurable lesson completion criteria

Use the following proposed lesson-level gate; the approved stage policy, when available, takes precedence.

- [ ] G1: Independently explain requirements, oracle, failure/defect, verification/validation, test isolation and limits of green tests.
- [ ] G2: Complete the six scenario classifications in Exercise C with a justified boundary and residual risk; list three risks per level.
- [ ] G3: Run the guided baseline with all 15 tests collected and passing; demonstrate actual local CSV/SQLite and CLI results, and repeat in alternate file order.
- [ ] G4: Demonstrate the three controlled defects with intended failing assertions at the appropriate levels; preserve tests and restore all 15 baseline tests to passing.
- [ ] G5: Complete the independent additions and mini-project; supply requirements, independent expected outcomes, tests, actual execution evidence and limitations. Demonstrate one unseen changed requirement or defect without AI assistance.
- [ ] G6: Answer the knowledge assessment correctly enough to explain mechanisms and counterexamples; correct any missed concept and attempt a fresh variation. A critical misconception (e.g., green means bug-free) blocks completion regardless of other answers.
- [ ] G7: Demonstrate safe execution, no live credentials or production resources, and clean disposal of test resources; document any outstanding dependency or platform limitation.

If G1–G2 fail, revisit sections 3–6; if G3–G4 fail, revisit environment, contracts and test boundaries in sections 7–10; if G5–G6 fail, repeat independent practice with a fresh input; if G7 fails, stop the exercise and resolve safety before continuing. Do not equate reading the lesson or running copied tests with mastery.

After capturing evidence, close terminals or deactivate the environment with `deactivate` if activated. Confirm all child processes have exited and no database connection remains open. Keep only intentionally retained source/evidence in your user-owned workspace. Dispose of temporary lab files using your normal file manager after confirming the directory is the correct disposable workspace; do not run recursive deletion commands against an uncertain path. If cleanup failed due to an open handle, identify and close it before removing the private files. The temporary-directory context handles ordinary cleanup but does not guarantee removal after every abnormal process termination.

## 15. Summary and next lesson

Tests are controlled observations of a contract. Unit tests reveal narrow rule failures; integration tests evaluate real interactions; end-to-end tests evaluate a complete declared workflow from its external interface. These levels complement one another. Select scope according to risk, keep expected results independent, isolate test state, verify collection and execution, and document what is not established.

**Next lesson:** `02-pytest-assertions-fixtures-and-parametrization.md` in the same subcategory. It expands the framework mechanics previewed here: collection, assertion reporting, fixture lifecycles and parametrization. Move on only after the applicable mastery and curriculum gates permit progression.
