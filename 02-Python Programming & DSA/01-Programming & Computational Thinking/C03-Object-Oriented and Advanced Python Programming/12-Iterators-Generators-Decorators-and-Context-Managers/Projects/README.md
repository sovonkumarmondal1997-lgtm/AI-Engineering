# Module 12 Projects — Lazy Log Stream and Timing Decorator

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**File:** `Projects/README.md`  
**Scheduled position:** 45/69 (category), 10/14 (module)  
**Revision:** 1.0  
**Target runtime:** Python 3.13  
**Suggested project workload:** 6–9 hours, excluding prerequisite remediation.

> Start here when you are ready to integrate the eight Module 12 lessons. This is the curriculum project index and orientation guide. It is not an application README for a finished implementation. You will write the source, tests, benchmark and implementation README in a separate workspace. No project acceptance or learner mastery is implied by the existence of these documents.

## 1. Project index and starting point

| Project | Purpose | Required outcome |
|---|---|---|
| [01 — Lazy Log Stream and Timing Decorator](01-lazy-log-stream-and-timing-decorator.md) | Build a local, synchronous, lazy pipeline for synthetic logs with deterministic cleanup and a typed timing decorator. | Implement and independently verify LOG-01 through LOG-08. |

The specification is the controlling document for the project-specific requirements: its input grammar, public interfaces, failure policies, fixtures, test scenarios and measurement protocol. Read it before writing code. This README gives the order of work and evidence needed to navigate the assignment; it does not redefine its contracts.

The original curriculum project directory contains exactly these two scheduled files:

```text
Projects/
├── 01-lazy-log-stream-and-timing-decorator.md
└── README.md
```

The source-code layout described below is a proposed learner workspace, not another curriculum directory tree. Place these two Markdown files together in the original `Projects/` folder; relative lesson links assume the original module layout. Do not replace the module-level README with this file.

## 2. What you are building and why

An engineer needs to count ERROR records from synthetic local text files and sum the lengths of their messages without retaining an entire input file. The consumer may stop early, a record may be malformed, or a second file may be missing. The application must preserve meaningful failures and release resources it owns. A timing decorator measures the synchronous consuming call without changing its result or exception.

```text
                      caller-owned or explicitly owned scope
                                      |
                       local text / generated iterable
                                      |
                          bounded file reads (if used)
                                      v
                             parse_records
                                      |
                               filter_level
                                      |
                        message-length generator expression
                                      |
                                  summarize
                                      |
                            Summary(count, message_chars)

                   timed decorator surrounds consuming call
                   TimingRecorder retains last sample + count
```

Data flows downward; requests for items flow upstream. A filter can request several upstream records to produce one matching record. A synchronous generator is not a background worker. Time the function that actually consumes the data, not just the creation of a suspended generator.

By completing the project, you should be able to design and defend lazy stages, predict execution timing and exhaustion, separate owned and borrowed resources, test failure paths using real resource state, preserve a decorated callable's four distinct contracts, and compare equivalent eager and lazy computations with measured evidence. You will also learn to document a design decision, reproduce a defect and repair it without relying on AI-generated solutions.

## 3. Prerequisite and lesson navigation

### 3.1 Earlier knowledge

| Prerequisite | Required skill |
|---|---|
| Computer Fundamentals | Understand finite memory, file handles, local storage, processes and terminal usage. |
| M02–M05: core language, functions, control flow and collections | Strings, loops, functions, closures, argument forwarding, reference behavior and elementary complexity. |
| M06/M07: exceptions and files | Explicit validation, `try/finally`, `with`, UTF-8 and incremental reading. |
| M08/M09: environments and testing | Create an isolated environment, run local modules, inspect tracebacks and write unit tests. |
| M10: OOP and data modelling | Use small value models with clear responsibilities. |
| M11: typing and interface contracts | Annotate iterables, iterators and callables; understand generics, `ParamSpec` and runtime validation. |

### 3.2 Review the eight Module 12 lessons

Use these links to revise a failed prerequisite instead of rereading unrelated lessons. All eight are required project foundations; the order below is the scheduled authoring order, not a change to their original numbering. File 08 also relies on foundational `with` and `finally` usage from M06; use File 06 to reinforce its context-manager concepts.

| Lesson | Project application |
|---|---|
| [12.01 — Iterables, iterators and generators](../SC01-Iteration-Generators-and-Lazy-Pipelines/01-iterables-iterators-and-generators.md) | Distinguish source, iterator and generator; use `next()` and a counting source. |
| [12.02 — Generator expressions and memory trade-offs](../SC01-Iteration-Generators-and-Lazy-Pipelines/02-generator-expressions-and-memory-tradeoffs.md) | Transform message lengths lazily and compare equal-work allocations. |
| [12.03 — Delegation and lazy pipeline composition](../SC01-Iteration-Generators-and-Lazy-Pipelines/03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md) | Compose parser, filter and ordered file sources with `yield from` where appropriate. |
| [12.08 — Generator cleanup and exception propagation](../SC01-Iteration-Generators-and-Lazy-Pipelines/08-generator-cleanup-and-exception-propagation.md) | Close owned generators on partial consumption; test producer and consumer errors. |
| [12.04 — Decorators](../SC02-Decorators-and-Signature-Preservation/04-decorators.md) | Capture clock/recorder dependencies and forward calls correctly. |
| [12.05 — Signature preservation](../SC02-Decorators-and-Signature-Preservation/05-decorator-functools-wraps-and-preserving-function-signatures.md) | Use `wraps`, `inspect.signature`, `ParamSpec`, and independent contract checks. |
| [12.06 — Context managers](../SC03-Context-Managers-and-Resource-Composition/06-context-managers.md) | Define acquisition and release responsibilities and avoid unintended suppression. |
| [12.07 — Context-manager implementation and ExitStack](../SC03-Context-Managers-and-Resource-Composition/07-enter-exit-contextlib-contextmanager-and-exitstack.md) | Compose two resource lifetimes and unwind earlier acquisitions on failure. |

### 3.3 Admission check (without AI)

Complete the specification's §2.2 diagnostic before starting. In particular, predict a `next()` result, explain what runs when a generator is created, show how an owned stream closes on error, and explain why `break` alone does not close a retained generator. Write a small argument-forwarding wrapper and explain why metadata is not runtime validation. Compute the fixture's expected summary independently. If a check fails, revise the corresponding lesson and repeat with fresh input. Reading a lesson or copying an example is not sufficient evidence of readiness.

## 4. Computing environment and tools

Use a supported patch release of Python 3.13, a terminal and an editor on a local computer. The project runs on CPU with small synthetic input; no GPU, account credentials, API keys, paid services, database or network connection is required for runtime. Installation of a development checker may require approved package access. Record the exact interpreter and checker versions rather than assuming that another machine has the same environment.

| Area | Tools |
|---|---|
| Files, local fixtures, streams | `pathlib`, `io`, `tempfile` |
| Iteration, types, models | `collections.abc`, `typing`, `dataclasses` |
| Resource management | `contextlib` (`closing`, `ExitStack`) |
| Timing and callable contracts | `functools`, `inspect`, `time.perf_counter`; `math.isfinite` if needed |
| Measurement and reproducibility | `tracemalloc`, `statistics`, `platform`, `sys` |
| Tests and evidence | `unittest`; standard-library `csv` for measurement output if useful |
| Environment and static analysis | `venv`; one compatible pinned mypy or Pyright development tool |

The core has no third-party runtime dependency. Choose one checker and verify its Python 3.13 support before installing; use the approved M08 dependency workflow. Static verification is mandatory for project acceptance, but it is separate from runtime validation and unit tests.

### 4.1 Create your own workspace

Choose a new empty directory named `lazy-log-stream-lab` outside the curriculum tree. Open a terminal in that directory. Verify the Python interpreter you intend to use is 3.13 before creating the environment; use the actual platform-specific interpreter command if `python` is not available.

```bash
python --version
python -m venv .venv
```

Activate the environment using the M08 instructions: `source .venv/bin/activate` in a POSIX-compatible shell, or `.venv\Scripts\Activate.ps1` in PowerShell if permitted. Do not lower security settings to activate it. Alternatively, use `.venv/bin/python` on POSIX or `.\.venv\Scripts\python.exe` in PowerShell in place of `python` in all subsequent commands.

```bash
python --version
python -m pip --version
```

Record the actual workspace path locally in `evidence/environment.txt`, with a redacted copy when sharing evidence. Never paste credentials, a private absolute path, or personal machine identifiers into public documentation. If setup fails, resolve interpreter/environment issues before building the application. Do not run project commands from the curriculum folder or before creating the files they refer to.

### 4.2 Proposed learner implementation layout

Create the following files progressively as instructed by the specification. They are outputs of your work, not provided starter files.

```text
lazy-log-stream-lab/
├── README.md                       # implementation runbook you write
├── pyproject.toml                  # optional tool configuration
├── logstream.py                    # models, parser, lazy stages, resource scopes
├── timing.py                       # typed decorator, bounded recorder
├── fixtures.py                     # deterministic synthetic input
├── benchmark.py                    # equal-work allocation and timing trials
├── demo.py                         # integrated local demonstration
├── tests/
│   └── test_logstream.py
├── typing_checks/
│   ├── positive.py
│   └── negative.py
└── evidence/
    ├── acceptance.md
    ├── measurements.csv
    ├── environment.txt
    ├── resource-lifetime-adr.md
    └── independent-review.md
```

Keep generated log files in a temporary learner-owned directory; tests must create their own fixtures and arrange cleanup. Keep `.venv`, caches and generated logs out of shared source. The evidence directory is intentionally retained for verification, while temporary data is removed. The workspace README must state your actual run commands, not claim that these files existed when the curriculum README was written.

## 5. Implementation route

Read the full specification, then use this work order. Each checkpoint must be verified before adding complexity.

| Step | Implement or study | Check before continuing | Specification |
|---:|---|---|---|
| 1 | Complete readiness check and read requirements. | Write expected fixtures, failure policy and scope in your own notes. | §§2–4 |
| 2 | Define record and summary contracts; independently write `parse_line`. | Known records, invalid records, record-length and UTF-8 boundaries. | §§5–7, 9.1 |
| 3 | Build `parse_records`, `filter_level` and `summarize`; use a generator expression. | Counting source, empty/exhausted source, correct order and lazy/eager golden equality. | §§8.1, 9.2, 11 |
| 4 | Implement bounded file reads and caller-owned/owned generators. | Actual retained handle state after normal, early and failed consumption; borrowed handle remains open until caller exit. | §§7, 8.2, 9.3 |
| 5 | Compose two ordered sources with `ExitStack`. | First file closes on second-open failure; release B before A on success. | §§9.3, 11 |
| 6 | Build `timed` and `TimingRecorder` independently. | Real result/exception identity, argument forwarding, metadata, signature and deterministic-clock tests. | §§8.3, 10–12 |
| 7 | Integrate the demo and independently complete the full test suite. | All required unit and static scenarios, including failures; no unexpected suppression. | §§11–12 |
| 8 | Run the controlled measurement experiment. | Every aggregate matches the independent formula; retain all raw measurements and boundaries. | §13 |
| 9 | Review code, introduce and restore defects, implement one no-AI extension. | Original tests detect the defects, restored suite passes and extension has independent tests. | §§14–16 |
| 10 | Write the workspace runbook, evidence and design defense. | All eight LOG IDs pass with evidence; explain decisions without AI. | §§17–18 |

Do not jump to a framework, asynchronous processing or a production log collector. Keep the first implementation simple and testable. Use guided examples to understand individual mechanisms, then implement the actual project yourself.

## 6. Synthetic fixtures and expected outcomes

The following are navigation aids; use specification §6 for the complete grammar and boundary cases. All values in this section are **expected**, not measured results.

| Fixture | Expected result |
|---|---|
| Roadmap fixture `INFO x\nERROR y\n` | Exactly `ERROR y`; summary `(1, 1)`. |
| `mixed.log` | Selected messages `y`, `retry now`, `café` in order; summary `(3, 14)`. |
| `empty.log` (zero bytes) | No records; summary `(0, 0)`. A blank physical line is invalid, not EOF. |
| `malformed.log` | First selected `ERROR ok`; second demand raises `ValueError`; third record not yielded. |
| `a.log`, `b.log` | Selected messages `A`, `B` in order; summary `(2, 2)`. |
| `a.log`, absent `missing.log` | `FileNotFoundError`; first handle closed; no records delivered. |

Core input is UTF-8, strict decoding, permitted levels `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`, and `LEVEL message` separated at the first ASCII space. Preserve meaningful message whitespace, reject malformed records, use decoded code-point length, and enforce the 256-character payload limit. Bounded file reads use `readline(258)` with universal newline normalization; do not treat a truncated overlong line as a separate valid record. Direct parser input and normalized file newlines have the distinctions specified in §6.1. Boundary tests must also include invalid types, invalid UTF-8, absent final newline, CRLF, duplicates, unsupported levels and overlong records.

The demo may print `count=3 message_chars=14` plus an actual nonnegative elapsed duration on the trusted-clock path. The duration is not a predetermined expected number. No raw log data or arguments should be included in timing telemetry.

## 7. Run and verify your implementation

The following commands are for your **completed learner workspace**, with the environment from §4 selected. The curriculum package does not contain the Python source files. Run each command separately, inspect the exit status and output, and record actual results.

### 7.1 Runtime tests and demonstration

```bash
python -m unittest discover -s tests -v
python demo.py
python benchmark.py
```

Run tests without `-O`. Write exact expectations before implementing. Check the test count and names; a successful command that discovers zero tests is not a pass. An assertion is a test mechanism, not a substitute for explicit external-input validation. The benchmark is a separate measured experiment; do not assert a fixed speed or memory value in the test suite.

### 7.2 Static verification

For mypy, after installing a compatible pinned version in the isolated environment and creating both fixtures:

```bash
python -m mypy --version
python -m mypy --strict --python-version 3.13 logstream.py timing.py typing_checks/positive.py
python -m mypy --strict --python-version 3.13 typing_checks/negative.py
```

The positive invocation must pass. The negative invocation is intentionally expected to fail at the designed invalid calls and incompatible assignments. Record the actual diagnostics, not merely a nonzero status. Missing imports, invalid syntax and tool-installation failures do not demonstrate the intended type errors. Keep the negative fixture out of passing discovery and normal runtime execution. If using Pyright instead, configure Python 3.13 and strict checking with separate positive and negative includes as specified in §12; record the actual version, configuration and commands. If no compatible checker is available, mark LOG-07 static evidence outstanding.

Verify metadata, introspected signature, static callable contracts and runtime argument binding/return values/exceptions separately. Do not use blanket ignores, unnecessary `Any`, unsupported casts or a fabricated signature to conceal a defect.

### 7.3 Resource and behavioral verification

Use real temporary files for closure tests as well as counting sources, tracked acquisition events and deterministic clocks. Retain references to actual owned file handles, assert `.closed` before fallback cleanup, and use test cleanup afterward to keep the experiment safe. Never infer closure from reference deletion or a log message. Check that a never-started owned generator acquires nothing; closing a borrowed stage must not close the caller's handle. Test producer errors and consumer errors separately. Use explicit closure scopes for partial consumption; breaking a loop is not sufficient.

The timing wrapper surrounds the consuming function. A fake clock verifies an exact duration without relying on actual machine speed, but real benchmark trials use `perf_counter()`. On ordinary instrumentation failure, the target result or application exception must still be preserved; do not suppress process-control exceptions. Report any cleanup failure rather than claiming successful release.

### 7.4 Memory and performance evidence (LOG-08)

Follow specification §13: use a new generated iterable per trial, with `ERROR item` at indexes divisible by four and `INFO item` otherwise, and compare the lazy aggregate against an eager list of selected records. Both paths must produce the same independently calculated summary. Fixed input sizes are 1,000, 5,000 and 20,000 records. Expected counts are `(N + 3) // 4`; expected message characters are four times the count.

Use three traced-allocation trials and five untraced duration trials per size and mode, plus the prescribed warm-up for the untraced experiment. Alternate the mode order and keep boundaries identical. Save all 48 core trial rows (excluding warm-ups) in `evidence/measurements.csv`, using the schema in the specification. Report median peaks in bytes, median times in seconds, time ranges and measurement limitations. Peak traced allocation is not total RSS; text decoders and sources may buffer, and generators do not guarantee faster execution. Do not substitute author-side feasibility results or invented numbers for measurements of your code.

## 8. Acceptance and evidence map

The eight original acceptance IDs are mandatory. The specification's §11.1 contains detailed scenarios, expected observations and required evidence. This table is a navigation checklist; all learner statuses begin as **Pending**.

| ID | Required outcome | Evidence to locate | Initial status |
|---|---|---|---|
| LOG-01 | Correct records, order and totals, including Unicode and duplicates. | Golden fixtures; independent parser/filter/summary tests. | Pending |
| LOG-02 | No input consumed at construction; first required source items consumed on demand only. | Counting-source trace and tests (direct first item: 1; first ERROR after INFO: 2). | Pending |
| LOG-03 | Empty and exhausted iterators yield no invented rows; zero aggregate. | Empty, nonmatching and repeated-exhaustion tests. | Pending |
| LOG-04 | Malformed record fails during consumption; invalid level fails before upstream consumption; decoding/I/O failures propagate. | Demand trace, invalid-input tests and diagnostics without raw payload. | Pending |
| LOG-05 | Deterministic owned cleanup on normal, early and failing paths; borrowed ownership preserved. | Real retained-handle checks, never-started case and consumer/producer failures. | Pending |
| LOG-06 | Failed second acquisition releases first; success releases B then A; order preserved. | Real missing-file test, tracked acquisition/release trace. | Pending |
| LOG-07 | Correct timing boundary, forwarding, identity, exceptions, metadata, signature and typed contracts. | Deterministic clock, failure-policy tests, runtime/introspection checks, actual checker diagnostics. | Pending |
| LOG-08 | Equivalent eager/lazy summaries and reproducible measured peaks/times at all three sizes. | 48 trial rows, independent formula checks, environment, summaries and limitations. | Pending |

An expected exception is a passing test only if the test asserts the appropriate behavior. A missing test, missing measurement, unsafe resource path, wrong type-checker diagnostic or suppressed unexpected exception must remain pending, failed or blocked until repaired and rechecked. No aggregate percentage can compensate for an unresolved mandatory criterion.

## 9. Deliverables and submission checklist

Produce these in your learner workspace; do not add source files to the curriculum directory.

| Deliverable | What to include |
|---|---|
| Source (`logstream.py`, `timing.py`, `fixtures.py`, `demo.py`, `benchmark.py`) | Independently implemented components and deterministic inputs. |
| `tests/test_logstream.py` | Required normal, boundary, invalid, timing and ownership scenarios; exact expected outcomes. |
| `typing_checks/positive.py` and `negative.py` | Passing and deliberately failing static cases, with actual diagnostic evidence. |
| Workspace `README.md` | Purpose, structure, setup, commands, fixture grammar, sample expected output, ownership, error policy, limitations, acceptance IDs and actual evidence locations. |
| `evidence/environment.txt` | Python build, OS, pinned checker/version/configuration, command history, clock details, code revision and private workspace path (redact before sharing). |
| `evidence/acceptance.md` | For every LOG ID: expected, actual, status, test/measurement reference and remediation. |
| `evidence/measurements.csv` | All core trials in the specified schema; summarize medians/ranges and limitations in the accompanying evidence. |
| `evidence/resource-lifetime-adr.md` | Architecture decision record: alternatives, selected owner policy, release order, failure behavior and consequences. |
| `evidence/independent-review.md` | No-AI trace, mutations and restoration, independent extension, rationale, review findings and actual outcomes. |

Use the approved shared `project-readme-template.md`, `architecture-decision-record-template.md`, `test-plan-and-edge-case-template.md`, `completion-evidence-template.md`, `code-review-checklist.md` and `security-and-data-handling-checklist.md` where available under `00-Shared_Standards_and_Templates/`. Obtain their actual content before claiming template compliance. This navigation file and the specification provide project-specific requirements, not replacements for those stage-wide standards.

Before submitting, ask a peer (or repeat yourself from a fresh workspace) to follow your implementation README without hidden files, environment assumptions, real data or credentials. Record what was actually reproduced. Do not include raw private paths in shared copies of evidence.

## 10. Safe scope and known limitations

- Use only synthetic local input in learner-owned temporary directories; no real service logs, credentials, user data, arbitrary path extraction or uploads of sensitive data. Never execute log content or use unsafe deserialization.
- Keep the specified 256 decoded payload character limit, two-file simultaneous acquisition limit, bounded recorder, finite benchmark sizes and fail-fast core policy. Text buffering and preallocated input are not bounded by merely using a generator.
- Use `with`, explicit generator closure and `ExitStack` according to ownership. Inspect actual cleanup, and preserve decode, I/O, application and release failures. Never use garbage collection as a resource contract.
- No network, async generators, threads, subprocesses, unbounded queues, distributed ingestion, persistent telemetry or retry loops in the core. Do not weaken environment security or install unverified packages.
- This exercise establishes scoped synchronous behavior; it does not establish production throughput, security isolation, crash recovery or an unconditional memory/speed advantage. M14/M15 deepen library and text handling, M18 owns production telemetry, M19 concurrency and M21 deeper profiling.

## 11. Independent implementation and completion

Write the parser, lazy pipeline and core ownership tests yourself before asking for AI review. Verify any generated suggestion through independent expectations, runtime checks and diff review. Reject broad exception suppression, hidden materialization, incorrect forwarding, excessive mocking, test deletion, unsafe commands and unsupported typing shortcuts.

Perform the three required mutations from specification §16 separately on disposable copies: wrong filtering, missing explicit closure, and dropped keyword arguments or return value. Run unchanged tests, retain failure evidence, restore each defect and rerun the full suite. If a mutation survives, improve the test and repeat. Then complete one independent extension from §16 with at least three new tests, without changing core acceptance behavior.

For the final defense, answer §18.1 without AI or execution first. Explain exactly when a stage runs, who owns each resource, how partial acquisition is unwound, why the timer measures the intended work, how the four callable contracts are checked, and why the measurement boundary matters. If you cannot explain a result, reproduce a smaller example and revisit its linked lesson.

Completion requires all eight LOG criteria with actual evidence, static verification, source/tests, the measurement record, implementation README, resource-lifetime ADR, independent mutations and extension, and the design defense. The later module `completion-gate.md` consumes this evidence and verifies wider Module 12 competencies. It does not waive the project gate. Do not mark the project complete simply because both curriculum documents exist.

## 12. Where this project is reused

The project develops reusable components for the Stage 1 `02-log-investigation-and-reliability-cli/`, `03-data-quality-and-transformation-pipeline/` and `08-streaming-log-processing-toolkit/` projects. The same concepts support dataset preprocessing, local inference telemetry, backend resource management and streaming transformations in later AI engineering work. Production deployment, concurrency, advanced profiling and distributed systems remain in their designated modules.

**Next action:** Open the [complete project specification](01-lazy-log-stream-and-timing-decorator.md), complete the admission diagnostic, define your expected fixtures, and start your independent implementation in the separate workspace.
