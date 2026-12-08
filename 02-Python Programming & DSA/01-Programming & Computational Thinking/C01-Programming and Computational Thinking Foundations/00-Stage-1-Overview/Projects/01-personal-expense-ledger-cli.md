# Project 01 — Personal Expense Ledger CLI

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Project repository:** [`01-personal-expense-ledger-cli/`](01-personal-expense-ledger-cli/)  
**Level:** Foundation → introductory software engineering  
**Project type:** Local, single-user, command-line application  
**Learning status:** Preview during Module 00; implement after the prerequisite modules.  
**Specification revision:** 1.0 (proposed contract; confirm with the repository before implementation)

## 1. Project overview

Build a Python application that records synthetic personal expenses, persists them to a local file, lists saved records and calculates exact spending totals by category. A command-line interface (CLI) is a program that receives instructions as terminal arguments and prints results.

Imagine someone recording fictional purchases in a notebook. A notebook works for a few entries, but manually adding amounts, finding categories and checking mistakes becomes repetitive. The ledger automates these operations while protecting previously saved records against invalid input and ordinary write failures.

The primary engineering problem is not merely adding numbers. It is turning an informal need into a precise contract, representing data correctly, separating responsibilities, handling errors and demonstrating correctness with independent tests.

**Success scenario:** Record two expenses of 125 and 250 minor units. Exit the program, start a fresh process and retrieve both records. The total must be exactly 375 minor units. An invalid subsequent expense or malformed stored record must not silently destroy or replace valid data.

This is a learning application, not a production accounting product, banking integration, investment tool or regulated financial system. Use only invented data.

## 2. Learning objectives and industry relevance

By the end, independently:

- Translate a user story into requirements, data constraints, state transitions and test cases.
- Represent money with integer minor units; explain why binary floating point is inappropriate for exact monetary totals.
- Use strings, integers, lists, dictionaries, sets, conditionals, loops and small functions for record processing.
- Separate the CLI, business logic, validation and persistence layers.
- Parse input, handle foreseeable errors, preserve data during failed updates and verify restart behavior.
- Install an application with a `src/` layout, run automated tests and document a reproducible environment.
- Diagnose a failing case, correct its root cause and demonstrate a fresh variation without AI.

These skills transfer to data ingestion, expense reconciliation, transaction validation, AI usage/cost metering and operational tooling. The transferable pattern is **validate → transform → aggregate → persist → verify**, not a claim that this application is suitable for financial or AI production workloads.

## 3. Prerequisites and learning sequence

Reading the brief requires basic computer and arithmetic literacy. Implementing the complete project requires the following modules, in dependency order. Do not confuse early access to the project specification with readiness to build the repository.

| Module | Relevant skills and evidence |
|---|---|
| 01 — Computational Thinking and Program Design | Requirements, input–process–output, decomposition, pseudocode, dry runs, state, pre/postconditions, invariants and debugging. Produce a handwritten trace. |
| 02 — Python Core Language and Data Types | Interpreter, console I/O, numeric representations and precision (05–08), strings (09–10), lists (11–12), dictionaries and sets (15–18), conversions and built-ins (19–23). Explain exact minor-unit arithmetic. |
| 03 — Control Flow and Iteration | Guards, Boolean logic, loops, iteration utilities and termination (01–06, 09). Trace valid and invalid inputs. |
| 04 — Functions, Scope, and Functional Programming | Function contracts, argument binding, side effects, composition and assertions (01–05, 13–17). Write a calculation without file I/O. |
| 05 — Problem-Solving, Collections, and Algorithmic Habits | Filtering, aggregation, grouping, data-structure selection and cost reasoning (01–04, 07–08, 10). Group a small synthetic dataset manually and in Python. |
| `06-Exceptions-Validation-and-Resource-Management/` | Handle expected failures without hiding defects. |
| `07-Text-Files-Structured-Data-and-CLI-Programs/` | Read/write CSV, use context managers, command-line arguments and safe paths. |
| `08-Modules-Packages-Dependencies-and-Code-Quality/` | Import modules, configure the package, install in an isolated environment. |
| `09-Testing-and-Systematic-Debugging/` | Unit, CLI and persistence tests; negative cases; independent expected results. |
| `17-Secure-Python-Coding/` and `18-Production-Habits-for-Python-Programs/` (revisit) | Harden input/resource boundaries, failure recovery and operational documentation. |

Before the integrated build, demonstrate: navigate to a project directory; run a Python script; write a function that sums `[125, 250]`; explain why an empty list totals zero; catch a known input-conversion failure; read a temporary CSV file; run a small test. If blocked, revisit the owning module. No requirement to learn OOP, async programming, databases or formal DSA before this project.

The stage overview documents govern progress, acceptance and AI verification:

- [Prerequisites and learning sequence](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md)
- [Progress tracker](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md)
- [AI-assisted coding verification](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md)
- [Project acceptance and evidence](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md)
- [Source and version register](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md)
- [Stage completion gates](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md)

Use these documents once available in your curriculum checkout; do not infer their contents from their names.

## 4. Requirements and scope

### 4.1 User stories

- As a learner, I can record a fictional expense with an amount, date, category and description.
- I can list expenses in insertion order and see the total and category subtotals.
- I can close the program and retrieve the same records later.
- I receive a clear diagnostic when input or stored data is invalid, without losing my earlier records.

### 4.2 Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Provide `add`, `list`, `summary` and help commands. Validate command syntax before accessing the ledger. |
| FR-02 | Validate all expense fields at input and storage boundaries. Reject invalid values; never round or silently repair them. |
| FR-03 | Store positive integer minor-unit amounts in a single currency (INR); compute exact integer totals. |
| FR-04 | Assign a unique positive integer ID to each successful addition; preserve insertion order and allow legitimate repeated purchases. |
| FR-05 | Persist records to a UTF-8 CSV file and restore them in a fresh process. Missing file is an empty ledger; header-only file is also empty. |
| FR-06 | List all expenses; summarize count, total and category totals, with categories in alphabetical order. |
| FR-07 | Reject malformed stored files as a whole; do not skip bad rows, reset the ledger or rewrite damaged data. |
| FR-08 | Write through a same-directory temporary file and replace only after successful validation and writing; failed pre-replacement operations leave the original intact. |
| FR-09 | Use documented exit statuses and separate stdout from stderr; no success message before the write commits. |
| FR-10 | Respect file, row and field bounds. Treat capacity exhaustion as a failure, without replacing the existing ledger. |

### 4.3 Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | Correctness: exact amount arithmetic; sum of category totals equals grand total. |
| NFR-02 | Maintainability: calculation functions have no terminal or file side effects; no business calculations in CLI. |
| NFR-03 | Reproducibility: documented interpreter, dependency versions, installation and test steps; no network at runtime. |
| NFR-04 | Safety and privacy: synthetic data, controlled workspace, no secrets or writes outside the approved workspace. |
| NFR-05 | Reliability: fail closed on malformed storage and preserve previous bytes on pre-commit failures; demonstrate recovery using a disposable backup. |
| NFR-06 | Usability: discoverable help, deterministic plain-text reports, actionable diagnostics and no reliance on color. |
| NFR-07 | Bounded resources: local CPU only; enforce input caps and record an exploratory scaling observation. |
| NFR-08 | Testability: unit and process-level tests, isolated files and independent expected results. |

### 4.4 Non-goals and assumptions

One user, one process operating at a time, local filesystem, single currency, positive expenses only. No income, refunds, edits, deletions, imports from bank statements, currency conversions, tax calculations, synchronization, authentication, encryption, web UI, databases, concurrency, distributed transactions, Docker, cloud or AI services. No guarantee of exactly-once writes, power-loss durability or safe use in an adversarial shared directory. A repeated valid `add` is a new expense, not an idempotent retry.

## 5. Technology stack and environment

| Tool | Use |
|---|---|
| CPython 3.12.x | Conservative project baseline; use a supported patch and record exact version. Other interpreter versions are not automatically qualified. |
| `argparse` | CLI subcommands, required options and help. |
| `csv`, `pathlib`, `datetime` | Structured persistence, local paths and calendar-date validation. |
| `tempfile`, `os` | Temporary file, flush/sync and replacement. |
| `re` or explicit character checks | Narrow ASCII amount/date grammar and category validation. |
| `pytest` | Development-only test runner, parameterized cases and temporary fixtures. |
| `venv`, `pip`, setuptools build backend | Isolated environment and package installation. |
| Git, plain-text editor | Change history, review and documentation. |

Use Python standard-library modules at runtime; no third-party runtime dependencies. Use an ordinary laptop, an authorized writable local workspace and a terminal. No GPU, cloud account or paid API. Record the chosen compatible setuptools, pip and pytest versions and exact resolved dependencies in the repository documentation/evidence; actual package versions and install compatibility must be verified when `pyproject.toml` is implemented. No implied lockfile.

Use a dedicated local clone or disposable directory. The setup below assumes the complete repository and its build metadata exist and that you are already in that repository root. It is not an instruction to run a nonexistent application now.

Linux/macOS/WSL:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e ".[test]"
.venv/bin/python -m pytest -q
.venv/bin/python -m ledger.cli --help
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[test]"
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m ledger.cli --help
```

Install only approved packages from a trusted index (or approved offline wheelhouse); installation may require network access and must be authorized. Record exact versions with `python --version`, `python -m pip --version`, `python -m pip freeze` and `python -m pytest --version` using the virtual-environment interpreter. For reproducibility, use the reviewed recorded dependency versions on a fresh setup. Never use administrator privileges or modify global packages.

## 6. Architecture and original repository structure

```text
01-personal-expense-ledger-cli/
├── .env.example
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── data/
│   └── README.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── ledger/
│       ├── __init__.py
│       ├── cli.py
│       ├── ledger.py
│       ├── storage.py
│       └── validation.py
└── tests/
    ├── test_cli.py
    ├── test_ledger.py
    └── test_storage.py
```

The specification sits beside the repository, not inside it. The generated `data/ledger.csv`, temporary files, virtual environment and caches are runtime artifacts, not additions to the original curriculum inventory.

### 6.1 Component diagram

```text
User / terminal
       |
       v
    cli.py  -----> validation.py (input contract)
       |
       +---------> storage.py ---> CSV on local disk
       |                |
       |                +--------> validation.py (stored rows)
       |                +--------> ledger.py (whole-ledger invariants)
       |
       +---------> ledger.py ----> validation.py
       |
       v
stdout (success/report) or stderr (diagnostic) + exit status
```

This is a dependency diagram: `cli` orchestrates; `ledger` depends on `validation`; `storage` depends on `ledger` and `validation`; none imports `cli`. Validation is independent of all other project modules. No circular imports. The same business rules apply to input, stored records and candidate updates.

### 6.2 Proposed interface contract

The signatures describe the intended boundary, not delivered source code. `Record` below means a dictionary with the five fields in Section 7, not a required class. `Summary` means a dictionary with `count`, `total_minor`, and `by_category` (mapping category to integer total). Use simple collections; type aliases or annotations can be added when learned.

| File | Responsibility and interface |
|---|---|
| `validation.py` | `parse_amount(text) -> int`; `validate_date(text) -> str`; `validate_category(text) -> str`; `validate_description(text) -> str`; `validate_record(record) -> Record`. Normalize CLI text as specified; validate canonical stored records strictly. Raise `ValueError` for domain violations. |
| `ledger.py` | `validate_ledger(records) -> None` checks all records, ordering, IDs and row bound; `add_expense(records, *, date, category, amount_minor, description) -> list[Record]` returns a new valid list with the next ID, without mutating input; `summarize(records) -> Summary` returns a fresh result. These functions do not print, read files or inspect environment variables. |
| `storage.py` | `load_ledger(path) -> list[Record]`; `save_ledger(path, records) -> None`. Validate controlled path and stored schema; decode/encode CSV, validate complete data, and publish via replacement. Propagate expected `OSError` for I/O and `ValueError` for bad stored content/capacity, with safe context. Path policy violations detected during configuration are status 2; the storage layer also rechecks path policy as defense in depth. |
| `cli.py` | `main(argv=None) -> int` parses commands, resolves configuration and handles expected errors, calls domain/storage operations, renders stdout/stderr. A module-entry guard exits with its return status. `argparse` may raise `SystemExit` for help or syntax errors; test such cases through a real process. |
| `__init__.py` | Package marker; import is inert. No file creation, CLI execution or external work on import. |

For `validate_record`, require exact keys and canonical values; return a fresh validated record (not the original mutable object). For `add_expense`, copy existing flat records when returning a new list so the result does not alias caller-owned dictionaries. `validate_ledger` may reject noncanonical inputs instead of normalizing them. Use `ValueError` for anticipated invalid domain data, not a blanket `except Exception` that converts bugs to success.

### 6.3 Repository supporting documents

| File | Required content |
|---|---|
| `README.md` | Setup, invocation, configuration, worked examples, error handling, recovery, limitations and test instructions. |
| `acceptance-criteria.md` | Traceability from FR/NFR and test IDs to actual evidence; no unexecuted pass claims. |
| `architecture-and-decisions.md` | Architecture and decision records for money, CSV, single-writer and duplicate policy, including consequences. |
| `data/README.md` | Canonical schema, synthetic fixture generation, expected totals, corruption fixtures and cleanup. |
| `learning-notes.md` | Manual reasoning, implementation choices, errors, corrective tests and independent learning. |
| `pyproject.toml` | Build system, package discovery from `src`, Python requirement, optional `test` dependency group, relevant test configuration. |
| `.env.example`, `.gitignore` | Non-secret example configuration and exclusions for local environment, generated data, temporary files and caches; retain `data/README.md`. |

## 7. Data contract and exact money representation

### 7.1 Money

For the chosen currency, 100 paise = 1 rupee. Convert the decimal text entered by the user into integer paise before arithmetic. Store `125` for INR 1.25, not `1.25` as a floating-point value. Display with exactly two decimal places by integer division and remainder.

Allowed input grammar: one to seven ASCII digits before an optional decimal point followed by one or two ASCII digits. No sign, surrounding whitespace, thousands separator, exponent, Unicode digits, `NaN`, infinity or trailing decimal point. Leading zeroes are permitted in CLI amount text. The resulting integer must be 1–100,000,000 inclusive (INR 0.01–1,000,000.00). A stored amount is canonical ASCII decimal digits, no leading zeroes, and the same range.

Examples:

| CLI text | Minor units or rejection |
|---|---|
| `1.25` | 125 |
| `2.5` | 250 |
| `10` | 1000 |
| `0.01` | 1 |
| `1000000.00` | 100000000 |
| `0`, `-1`, `1.005`, `1e3`, `1,000`, `NaN` | Reject |
| `1000000.01` | Reject (range) |

Guided reasoning: split the text at the decimal point after validating its grammar, pad a single fractional digit with a zero, then combine `whole × 100 + fractional`. No rounding. Python integers represent these amounts exactly; explicitly reject Boolean values when validating an in-memory integer field, because `bool` is a subtype of `int`.

### 7.2 Record schema (version 1)

| Field | Internal type | Stored representation and constraints |
|---|---|---|
| `id` | `int` | Positive canonical ASCII decimal integer; 1–10,000; unique and contiguous in file order, starting at 1. |
| `date` | `str` | Exactly `YYYY-MM-DD` with ASCII digits and real Gregorian calendar date (years 0001–9999). Validate both shape and calendar; no automatic current date. |
| `category` | `str` | `food`, `travel`, `utilities`, `other`. CLI strips outer whitespace and lowercases; stored values must already be canonical. |
| `amount_minor` | `int` | Exact positive paise integer; range above; no Boolean. |
| `description` | `str` | 1–120 Unicode characters after trimming outer whitespace in CLI; reject control characters (including CR/LF/TAB and other Unicode category `C` characters), Unicode line/paragraph separators U+2028/U+2029, and empty text. Stored value must already be trimmed. |

For the CLI description, reject prohibited characters **before** trimming, so a trailing newline is not silently removed. Do not use terminal escape characters or real names/account information. Currency is fixed by the schema; there is no per-row currency field.

Canonical header: `id,date,category,amount_minor,description`. UTF-8 without BOM, comma delimiter, double-quote quoting, doubled embedded quotes, no blank records or extra/missing columns. Writer uses standard CSV quoting and LF row endings; reader accepts LF or CRLF record endings and quoting recognized by the standard-library CSV reader with `strict=True` (not a general RFC-conformance guarantee). Use `newline=""` for text CSV I/O. Validate field count explicitly (including blank rows); strict CSV parsing alone is not a complete schema validator. Decode errors, malformed quoting, missing/duplicate headers, invalid data, duplicate/gapped/out-of-order IDs or excess data reject the entire ledger. A zero-byte existing file is malformed; a missing file alone represents an uninitialized ledger.

Example fictional persisted content:

```csv
id,date,category,amount_minor,description
1,2026-01-10,food,125,Tea
2,2026-01-11,travel,250,"Bus, local"
```

The file is a private application format; do not open untrusted CSV in spreadsheet software or treat quoting as formula-injection protection. Spreadsheet export is out of scope.

### 7.3 State and invariants

| State | Meaning | Allowed transition |
|---|---|---|
| Missing | No ledger file, logically zero records | Successful add creates valid file; read-only commands leave it missing. |
| Valid | Header-only or all rows valid and sequential | Successful add replaces with a valid snapshot; read-only commands leave bytes unchanged. |
| Invalid/unreadable | Corrupt schema, bad encoding, denied access or other load failure | Reject operations; preserve bytes; human reviews or restores a verified backup. |

For a valid ledger with `n` records, IDs are exactly 1 through `n`, every amount is positive and valid, and `n <= 10,000`. Each successful add appends precisely one row with ID `n + 1`. Failed operations must not change existing records prior to successful replacement. Two identical purchases may represent separate events; repeated IDs are invalid. Do not infer that a failed or interrupted output means a write did not occur: inspect saved records before retrying.

## 8. Command contract and examples

Use the installed package from the repository root. The commands below use `python` as shorthand for the selected virtual-environment interpreter. Global `--file` appears **before** the subcommand.

```bash
python -m ledger.cli --file data/ledger.csv add --date 2026-01-10 --category food --amount 1.25 --description "Tea"
python -m ledger.cli --file data/ledger.csv add --date 2026-01-11 --category travel --amount 2.50 --description "Bus, local"
python -m ledger.cli --file data/ledger.csv list
python -m ledger.cli --file data/ledger.csv summary
```

Start these examples with a missing ledger in a fresh disposable workspace. Never run them against your only copy of existing data. Each command is a fresh process.

Expected stdout (first and second successful add respectively):

```text
Added expense 1
Added expense 2
```

Expected `list` stdout:

```text
1 | 2026-01-10 | food | INR 1.25 | Tea
2 | 2026-01-11 | travel | INR 2.50 | Bus, local
```

A description may contain `|`; this output is human-readable, not a machine serialization format. Empty `list` prints `No expenses.`

Expected `summary` stdout:

```text
Count: 2
food: INR 1.25
travel: INR 2.50
Total: INR 3.75
```

Only present categories are printed, sorted alphabetically. Empty summary is:

```text
Count: 0
Total: INR 0.00
```

All successful lines end in a newline. Error text can vary but must include the field or operation and a useful reason, without dumping file contents. All outputs here are **expected**, not observed executions.

| Status | Meaning | Stream and side effects |
|---|---|---|
| 0 | Successful command or help | stdout, no stderr; only `add` may write. |
| 2 | CLI syntax, invalid expense input or invalid configuration path | stderr, no success output, no write. |
| 1 | Stored-file error, I/O failure, capacity exhaustion or unexpected operational failure | stderr, no success claim; preserve original on pre-commit failure. |

For a foreseeable failure, no raw traceback is shown by default. Unexpected programming defects must not be swallowed or converted to success; diagnose in development. An unexpected exception can exit nonzero with traceback in development. If reporting success fails *after* replacement, the record may already be committed. A user must inspect the ledger rather than blindly retry.

## 9. Configuration, path safety and resource limits

Configuration precedence: explicit `--file` > `LEDGER_FILE` environment variable (if set) > `data/ledger.csv`. Empty configured path is invalid, not a silent fallback. Resolve relative paths from the repository/workspace root (current working directory at launch). Require the destination and its existing parent to be within that authorized directory; reject paths escaping it, symlinks in the path, directories as files, and non-regular existing files. Tests use a fresh temporary directory as their working root. An existing parent is required; do not create arbitrary directories automatically. Assume a trusted private workspace without concurrent filesystem changes; these checks are not a defense against adversarial path races.

`.env.example` documents `LEDGER_FILE=data/ledger.csv` only. Python does not load it automatically; set an environment variable explicitly if using configuration. No credentials, real data or personal absolute paths.

Limits for this learning implementation:

- At most 10,000 records; reject another add at capacity.
- At most 4 MiB (4,194,304 bytes) of stored data, both on read and candidate write. Bound the actual read/write, not only a prior metadata check. Stop parsing when exceeding row or field bounds. A bounded byte read followed by strict UTF-8 decoding is acceptable; for file-style CSV use a text wrapper preserving newline behavior.
- Each record and field meets Section 7 bounds. Keep the CSV parser's field limit at a documented safe value (for example 512 characters) rather than raising it to an unbounded value; do not leave global parser state altered in tests.
- Use one local process at a time. Use no remote calls; no data upload or paid services.

These limits are chosen exercise constraints, not industry benchmarks. A dataset can hit the byte limit before the row limit, particularly with Unicode. Both constraints apply. Test both separately using synthetic data; use injected low limits for focused boundary tests only if the implementation supports such a seam, and retain at least one check of the real configured limit.

## 10. Algorithm and correctness reasoning

### 10.1 Add — input, process, output

Preconditions: valid CLI inputs, authorized path, load succeeds (missing allowed), available capacity. Postcondition: exactly one new record persisted with next ID, all previous logical records preserved. No success before replacement.

```text
parse arguments and validate expense fields
resolve and validate destination
load existing ledger (validate every record)
if record count is at limit: fail
derive next ID from count + 1
create a new list and append validated new record
validate entire candidate, including schema and resource limits
write candidate to temporary file beside destination
flush, sync, close, and replace destination
only after replacement succeeds, report added ID
```

A rejected input never reaches the save operation. A load failure never leads to an empty replacement. If writing, flushing, syncing, closing or replacement fails before commit, close and remove only the temporary file owned by this operation, report failure, and keep original bytes. If cleanup itself fails, report the residual temporary file without overwriting the original error; remove it later only after confirming ownership. Use a unique securely created temp file, not a fixed `.tmp` path; close before replacement for portability. `os.replace` provides replacement semantics when successful on supported local filesystems. Flushing and syncing the temp file reduces risk but does not prove crash/power-loss durability of the directory entry. Full durability and concurrent-writer controls are deferred.

### 10.2 Summary — a guided dry run

```text
count = 0; total = 0; category_totals = empty map
for each validated expense:
    add its amount to total
    add its amount to the corresponding category subtotal
    increment count
return count, total, category_totals
```

| Records processed | Count | Food (paise) | Travel (paise) | Total (paise) |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 125 | 0 | 125 |
| 2 | 2 | 125 | 250 | 375 |

Loop invariant: after processing `i` records, the count is `i`, the total is the sum of the first `i` amounts and the category totals partition that sum. Initialization holds for zero records. Each step adds exactly the next record to the grand total and one category. At termination (`i = n`), the result describes the entire ledger. Iterating a finite collection terminates if no loop appends to that collection during iteration.

### 10.3 Complexity and trade-offs

For `n` records, `k` distinct categories (here at most 4), and `B` file bytes, assume bounded fields and monetary amounts. Loading is O(B + n) time and O(B + n) space for a bounded in-memory read; writing a snapshot is O(B' + n) time and O(B' + n) peak additional space in a buffered implementation, with `B'` the new snapshot size. Summary is O(n) time, O(k) auxiliary space under ordinary dictionary operations, and O(k log k) sorting for rendering. Listing is O(n) plus text output; the add operation copies records and rewrites the snapshot, so it is not an O(1) persistent append. A series of n separate adds can entail quadratic row-processing work. With the fixed bounds, these are useful scaling models, not measured timings or unbounded promises.

CSV is inspectable and has no runtime dependency, but lacks transactions, locking, indexes and native types. Integer paise avoids float errors and makes equality tests straightforward; Decimal would be suitable for more complex monetary rounding policies. A database would become appropriate when querying or multi-writer requirements justify it. Don't add it here.

## 11. Guided implementation plan

The project is deliberately not accompanied by a copy-paste complete solution in this brief. Use the repository implementation as a later reference only after your independent attempt.

| Milestone | Build activity | Checkpoint before continuing |
|---|---|---|
| A — Design | Write user story, data schema, three input examples, invalid cases, state diagram and manual totals. | Explain money representation and what a failed update must preserve. |
| B — Domain | Write amount/date/category/description validators; implement add and summary over in-memory records. | Run focused tests, including empty ledger and invalid input; no I/O in domain. |
| C — Persistence | Implement CSV reader and writer; test round trip; add atomic replacement and bounded I/O. | Fresh load equals saved records; malformed data and failed write preserve bytes. |
| D — CLI | Connect `argparse` commands and configuration; format output; map expected errors. | Run separate processes for add/list/summary and check statuses. |
| E — Integration | Install package in clean environment; execute all tests and end-to-end scenario. | Confirm imports inert, persistence correct, expected failures visible. |
| F — Review | Examine diff, document decisions, reproduce setup, independently modify or debug. | Evidence-linked acceptance and technical defense. |

Guided activities:

1. On paper, convert `2.5` to minor units and back. Compare with `1.005`, which must be rejected rather than rounded. Derive the conversion using whole and fractional text.
2. Construct two dictionaries matching the data contract. Trace the grouping loop manually using the table in Section 10, then implement it without file I/O. Add a third fictional expense of 75 minor units in `food`; the expected total is 450, food is 200, travel is 250.
3. In a temporary directory, save a one-row CSV and reload it. Make a separate corrupt copy with an invalid amount, then predict and verify the failure before connecting the CLI.
4. In an isolated test, force replacement to fail after the candidate is written. Compare bytes before/after, check for an owned leftover temp file, and verify no success output.

Independent tasks (no AI-generated implementation):

- Derive an unseen synthetic dataset with at least three categories, including two identical purchases. Write expected results by hand, then implement tests and explain why IDs differ.
- Implement a new report function that filters one category and returns a count and exact total; keep it outside the mandatory CLI contract unless explicitly approved as an extension. Demonstrate it without altering existing behavior.
- Diagnose a mentor-supplied defect (for example, a missing update to one subtotal or an invalid record accepted on reload). Reproduce, identify root cause, fix and run the full suite.
- Defend one design trade-off and explain when it would cease to be suitable.

Do the independent work before consulting reference solutions. If a variation has been seen, request a fresh one for assessment.

## 12. Testing and independent oracle

An oracle is an independently known expected result. Derive it from the requirement and fixture, not by calling the function being tested. Use parameterized tests for repeated input cases and isolated `tmp_path` or `TemporaryDirectory` for storage and process tests. Each case should arrange inputs, act, assert observable behavior and clean up.

| Test ID | File | Scenario and expected result | Requirement |
|---|---|---|---|
| T01 | `test_ledger.py` | Empty summary: count 0, total 0, empty map. | FR-06 |
| T02 | `test_ledger.py` | 125 food + 250 travel = 375, correct category totals; input unchanged. | FR-03/06, NFR-01/02 |
| T03 | `test_ledger.py` | Amount grammar/range examples in Section 7, including one paise, maximum, zero, negative, excess precision and Unicode digits; exact accepted values. | FR-02/03 |
| T04 | `test_ledger.py` | Real leap date `2028-02-29` accepted; `2026-02-29`, `20260110` rejected; bad category, blank/oversized/control-character description and Boolean amount rejected. | FR-02 |
| T05 | `test_ledger.py` | Repeated identical purchases produce different sequential IDs; corrupted IDs rejected; returned records do not alias original records. | FR-04 |
| T06 | `test_storage.py` | Missing and header-only load empty; no read-only creation. Zero-byte existing file rejected. | FR-05/07 |
| T07 | `test_storage.py` | Round trip Unicode, comma and quote in allowed description; restored logical values and order match independent fixture. | FR-05 |
| T08 | `test_storage.py` | Wrong header, missing/extra field, blank row, invalid UTF-8, malformed quote, noncanonical amount, bad ID and invalid date each reject whole file; original bytes unchanged. | FR-07 |
| T09 | `test_storage.py` | Inject pre-replacement write/flush or replace error; original bytes identical and temporary resource cleaned up; original absent stays absent. | FR-08, NFR-05 |
| T10 | `test_storage.py` | Exact row limit accepted if under byte cap; extra row rejected. Oversized file/read and candidate write rejected, prior bytes unchanged. | FR-10, NFR-07 |
| T11 | `test_cli.py` | Help succeeds; unknown command/missing required option fails with status 2; no write. | FR-01/09 |
| T12 | `test_cli.py` | Separate add, add, list, summary processes reproduce Section 8 expected output and persisted data. | FR-04/05/06/09 |
| T13 | `test_cli.py` | Bad amount/category/date: status 2, stderr, no success stdout, unchanged file. | FR-02/08/09 |
| T14 | `test_cli.py` | Corrupt file and simulated I/O error: status 1 and no success; read-only operations never rewrite storage. | FR-07/09 |
| T15 | `test_cli.py` | Explicit path overrides environment; environment overrides default; empty/escaping path, directory and symlink rejected, no outside writes. | NFR-04 |
| T16 | `test_cli.py` | Import all package modules in isolated working directory, no new ledger files or unexpected output. | NFR-02/03 |
| T17 | `test_ledger.py` | Reorder valid amounts with appropriately reassigned IDs; summary unchanged; category sum equals total. | NFR-01 |

Run CLI processes with an argument list, not shell interpolation, using the test interpreter; capture both streams and status, impose a reasonable timeout (e.g. 10 seconds for small local fixtures). Set a controlled environment (clear or set `LEDGER_FILE` intentionally) and working directory. Symlink tests may require platform capability; record an explicit blocked test and validate on a supported platform rather than silently skipping required evidence. Simulate deterministic I/O failure with a narrowly scoped test double; retain real filesystem round trips and process tests. Do not mock away the logic whose correctness is being asserted.

Use real file comparison for preservation tests, not only a record count. Test both a pre-existing valid file and a missing target. For a bad row in a multi-row file, check that the operation does not return partial data or overwrite any row.

## 13. Performance and operational safety

Measure only after correctness. Use synthetic files of 100, 1,000 and (if within byte cap) 10,000 small records. Generate fixtures directly rather than repeatedly running `add` for fixture generation. Time load + summary for the same invocation method with `time.perf_counter`, three runs per size, record individual values and median, interpreter/OS, fixture bytes and record count. Verify totals after each run. Observe, do not assert an unsupported latency or throughput SLO. For any performance anomaly record input and environment; do not increase caps or resource use without review.

Resource budget: local disk only, keep disposable fixtures and temp files small (target under 50 MiB total for test artifacts, excluding virtual environment); stop if space or process responsiveness becomes a problem. Run one project process at a time except the parent test runner and its sequential child processes. Do not run unbounded stress tests. Remove only files generated and owned by this exercise after confirming the path; preserve review evidence and backup needed for the recovery drill.

Security and recovery checklist:

- Use synthetic records; do not expose real account details, bank statements, environment secrets or personal file paths in screenshots, source code or prompts.
- Validate both syntax and business meaning at trust boundaries; do not use `eval`, shell interpolation or assertions as input validation.
- Never trust an existing ledger solely because the file has a `.csv` extension. Reject malformed content; do not automatically delete it.
- Restrict paths and use ordinary user privileges. Do not store the ledger in a shared/public folder.
- Use a controlled temporary file and publish after validation; do not open the destination for truncating writes.
- Before experimenting with storage, make a separate verified copy of the synthetic ledger. Corrupt only a disposable copy. Demonstrate that an error preserves its bytes, then restore a known valid backup using a deliberate human action in that workspace and rerun summary.
- If a write appears interrupted, inspect the ledger and compare with the expected record before retrying. A same-directory replacement is not a backup, a transaction manager or a concurrency guarantee.
- Ignore `.venv`, caches, `.env`, generated data and temp artifacts; inspect tracked files separately, because ignore rules do not remove previously tracked data.

## 14. Reproducibility, deliverables and acceptance

Use the corresponding shared standards in the parent stage: project README, architecture decision, coding exercise, test plan, code review, security and completion-evidence templates. Their original locations are under [`00-Shared_Standards_and_Templates/`](../../../00-Shared_Standards_and_Templates/). Apply the actual approved copies when available, and reconcile any conflict before changing the contract.

Deliver all 16 original repository files shown in Section 6 (five Python package files, three Python test files and eight documentation/configuration files). The project brief remains separate. Record actual results in the repository's acceptance and learning documents; do not create extra mandatory curriculum files.

| Gate | Required evidence |
|---|---|
| G1 — Design | Requirements and independent examples, field contract, state/invariants, architecture decisions. FR/NFR traceable to tests. |
| G2 — Functional | All applicable T01–T17 cases pass with exact known outcomes, including 125 + 250 = 375 and restart persistence. |
| G3 — Safety | Invalid inputs, corrupted storage, capacity and failed pre-commit write tests pass; no out-of-workspace writes, no leaked sensitive data. Backup recovery demonstrated. |
| G4 — Reproducibility | Clean environment install, import check, full suite output, interpreter/tool versions, commands, source commit or snapshot hash. Actual platform limitations recorded. |
| G5 — Engineering | Review confirms clear boundaries, no circular imports, no unnecessary runtime dependencies, documented errors and scaling observations. |
| G6 — Independent mastery | Learner passes unseen manual trace, independent coding variation, failure diagnosis and technical explanation without AI. |

All gates are mandatory for declaring the **learner's project complete**. No percentage score compensates for a failed correctness, safety or evidence-integrity gate. Mark a test pending/blocked if not executed; correct and rerun any failed required case before marking accepted. A completed specification, a verified reference repository and independent mastery are different milestones.

Evidence record (fill only after running):

| Field | Learner entry |
|---|---|
| Date, platform, interpreter and tools | Pending |
| Commit or source snapshot identifier | Pending |
| Test ID and requirement ID | Pending |
| Fixture and independent expected result | Pending |
| Exact command, actual result and exit status | Pending |
| Pass/fail/blocked and artifact location | Pending |
| Defect, correction and rerun evidence | Pending |
| Assistance used and independent defense | Pending |

Record redacted text logs or screenshots if useful. Preserve failing test evidence before fixes. Do not claim an actual run from a sample output, and do not mark a curriculum progress tracker verified merely because the brief exists.

### AI-assisted coding rules

Attempt decomposition, pseudocode, core function and independent test oracle manually first. AI may explain a concept or review a bounded diff after the attempt. Inspect each changed line, confirm APIs against versioned documentation and execute the tests yourself. Never share credentials, real transactions or hidden evaluation cases. Do not allow an agent to delete, weaken or replace failing tests, loosen validation, fake output, install packages without approval or run destructive commands. Keep holdout cases separate from generated implementation and rerun the full suite after review. A learner must be able to make and defend a fresh change without AI.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Diagnostic/remediation |
|---|---|---|
| Incorrect exact sum | Converted amount through `float` or wrong fractional padding | Trace `1.25`, `2.5`, `0.01` in minor units; assert integer values. |
| `True` accepted as amount | Used `isinstance(value, int)` alone | Enforce exact integer type for stored in-memory values. |
| Wrong category count | Overwrote subtotal instead of adding | Hand-trace two expenses in same category. |
| Lost original records | Truncated target before validation or treated corrupt file as missing | Check file bytes before/after failing operation; use temp replacement. |
| CSV fields shift | Used `.split(",")` instead of CSV parser | Test a comma and a quoted description. |
| Unexpected duplicate behavior | Confused repeated purchase with repeated ID | Test two identical purchases and deliberate duplicate stored ID. |
| Tests pass only from source directory | Incorrect package installation/import assumptions | Install from project root and run in a clean environment. |
| Invalid command appears successful | Swallowed exception or printed success too early | Assert stderr/status and byte preservation. |
| Report says "passed" with no logs | Confused expected and actual outputs | Run command; save actual evidence and mark unknowns. |

## 16. Mastery review and handoff

Without reading your implementation, explain:

1. What is the distinction between an expense's CLI representation, domain representation and storage representation?
2. Why must two costs of 125 and 250 total exactly 375? Why not use binary floating point?
3. What happens when a stored amount is malformed, and why is skipping the row dangerous?
4. Why is the CLI not the right place for business calculations? What makes summary testable?
5. What can same-directory replacement guarantee under the documented assumptions, and what can it not guarantee?
6. Why can two identical purchases both be valid? What evidence proves they persisted?
7. What is the asymptotic cost of one add and of a series of adds? What would motivate changing storage?
8. How would you prove an AI-written fix didn't hide a defect by changing the test?

Remediation: revisit the owning module for each failed answer, implement a small fresh example, rerun relevant tests and repeat the defense with unseen inputs. A successful learner can now transfer this pattern to the next stage-level project, `02-log-investigation-and-reliability-cli.md`, where parsing, filtering and reliability diagnostics become the focus. That project has its own prerequisite gate; do not begin it solely because this brief has been read.

Return to the [Projects index](README.md) and [Stage 1 overview](../README.md) when available to select the next eligible learning activity.
