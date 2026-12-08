# Project 03 — Data Quality and Transformation Pipeline

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Project repository:** [`03-data-quality-and-transformation-pipeline/`](03-data-quality-and-transformation-pipeline/)  
**Level:** Foundation → introductory data engineering  
**Project type:** Local, deterministic batch CSV validation and transformation CLI  
**Learning status:** Preview in Module 00; implement after prerequisite readiness.  
**Specification revision:** 1.0 — proposed implementation contract; reconcile with approved standards before implementation.

## 1. Project overview

### Problem statement

A fictional retailer exports a CSV file containing order records. Some fields are surrounded by spaces, categories have inconsistent capitalization, quantities may be invalid, and an order identifier may occur more than once. If a program simply sums all the rows, it might count an order twice or report incorrect sales amounts. If it silently drops invalid records, nobody can reconcile the result with the input.

Build a Python command-line application that reads an authorized synthetic order file and a validated TOML configuration, classifies every data row, normalizes valid values, calculates derived order amounts, rejects invalid or duplicate rows with reason codes, and produces a deterministic JSON report containing both accepted records and rejected-record metadata.

A **data contract** describes the expected schema, meanings, units, rules and failure behavior of data exchanged between producers and consumers. **Validation** determines whether values meet those rules. **Normalization** converts equivalent input representations into one representation. **Transformation** derives new values from valid data. **Reconciliation** proves that the reported counts and aggregates agree with the classified records. A **batch** processes a finite input snapshot; it does not continuously watch a file.

The required success example has five synthetic data rows: three accepted and two rejected. A completed batch with rejections is useful but is not a clean success. Rerunning with identical input bytes and effective configuration must yield equivalent output without changing the inputs.

This is an educational local batch processor, not an accounting system, production ETL service, fraud detector or proof that the data is factually correct. The rules are deliberately synthetic; the tool cannot verify whether an order occurred in the real world.

## 2. Learning objectives and industry relevance

By completing the project independently, you should be able to:

- Translate business requirements into a precise schema, field constraints, record rules and duplicate policy.
- Explain the difference between raw text, parsed fields, normalized values, validated records and derived fields.
- Use CSV parsing rather than naïve comma splitting, and distinguish record-level failures from fatal batch failures.
- Parse TOML safely, validate its structure and types, and explain explicit configuration precedence.
- Represent currency in integer minor units, aggregate without floating-point rounding errors, and hand-check the result.
- Use dictionaries and sets appropriately to group records and detect duplicates, preserving deterministic order.
- Design pure validation functions and isolate I/O in the orchestration boundary.
- Reconcile input, accepted, rejected, grouped and aggregated counts; demonstrate correctness with independent expected results.
- Reproduce the same report in a clean workspace, diagnose a failed case and implement a small change without AI.

| Industry context | Transferable foundation | Boundary |
|---|---|---|
| Data engineering | Batch ingestion, schema enforcement, quality reporting, rejects and repeatability | SQL, distributed ETL and orchestration are later topics. |
| Backend engineering | Boundary validation and stable error contracts | No HTTP endpoint or database. |
| ML engineering | Deterministic data preparation and reproducible preprocessing | No training, statistical imputation or feature store. |
| MLOps / AI engineering | Configuration provenance and evidence-based data admission | No model evaluation or deployment. |
| DevOps / SRE | Exit codes, safe retries, operational documentation | No scheduled production service or SLO claim. |

Reuse Project 01's exact-money reasoning and Project 02's parsing, rejection accounting and read-only workflow. These are conceptual dependencies; do not claim their implementations are available or accepted without evidence.

## 3. Prerequisites and learning sequence

Read the brief now for orientation. Implementation requires the roadmap's Stage 1 modules 01–09, 14, 17 and 18. Verify the actual learning gates before beginning; this is not a shortcut around those modules.

| Curriculum module | Required capability | Readiness exercise |
|---|---|---|
| 01 — Computational Thinking and Program Design | Inputs, outputs, decomposition, state, invariants, trace tables | Classify five records on paper and justify every branch. |
| 02 — Python Core Language and Data Types | Strings, numeric types, dictionaries, sets, equality, conversion | Distinguish missing text, zero, an invalid number and a valid integer. |
| 03 — Control Flow and Iteration | Guard clauses, loops, predicates, termination | Trace accepted/rejected counters through a loop. |
| 04 — Functions, Scope, and Functional Programming | Parameters, return contracts, pure functions, mutation and composition | Write a validator that does not modify its input. |
| 05 — Problem-Solving, Collections, and Algorithmic Habits | Grouping, deduplication, parsing, complexity and sorting | Group five records manually and explain why keys matter. |
| 06 — Exceptions, Validation and Resource Management | Expected errors, boundary validation and cleanup | Classify a bad field versus an unreadable file. |
| 07 — Text Files, Structured Data and CLI Programs | CSV, text encodings, file reading, argparse and exit status | Read a quoted CSV field and inspect an exit code. |
| 08 — Modules, Packages, Dependencies and Code Quality | Module imports, package structure, dependencies and code review | Install a small src-layout package in an isolated environment. |
| 09 — Testing and Systematic Debugging | Automated tests, failure diagnosis and regression | Write boundary tests and demonstrate a failing test before a fix. |
| 14 — Standard Library Toolkit | Appropriate standard-library APIs | Explain file/path, parsing and helper APIs used in the project. |
| 17 — Secure Python Coding | Input validation, safe file access and dependency hygiene | Demonstrate denial of unsafe paths with disposable fixtures. |
| 18 — Production Habits for Python Programs | Configuration, reproducibility, diagnostics and operational habits | Verify a clean rerun and interpret process exit status. |
| Computer Fundamentals | Files, memory, storage, permissions, terminal and process exit status | Work in a disposable authorized directory without administrator permissions. |

Before coding, locate [prerequisite-and-learning-sequence.md](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md), [ai-assisted-coding-verification-rules.md](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [project-acceptance-and-evidence-standard.md](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) and [stage-completion-gates.md](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md). Follow their approved versions when available. Consult the [shared standards](../../../00-Shared_Standards_and_Templates/) for project README, architecture decision, coding exercise, security, test and completion templates. Resolve discrepancies before implementation. Revisit the Data Engineering discipline for production orchestration and schema evolution.

## 4. Requirements and scope

### Functional requirements

| ID | Requirement | Observable success |
|---|---|---|
| FR-01 | Load and validate TOML configuration before processing input. | Missing, malformed or unknown config is not silently accepted. |
| FR-02 | Read a bounded UTF-8 CSV with exact header and documented record framing. | Header error aborts; no source write. |
| FR-03 | Validate required fields, formats, numeric bounds and category membership. | Each invalid row has one deterministic primary reason. |
| FR-04 | Normalize IDs/categories and convert quantities/prices. | Equivalent valid representations normalize identically. |
| FR-05 | Apply duplicate policy after row validation. | First valid normalized ID wins; later identical/conflicting valid rows are rejected. |
| FR-06 | Calculate exact integer line totals. | quantity × unit_price_paise, without `float`. |
| FR-07 | Retain accepted and rejected outputs. | No row disappears; rejected metadata contains line and reason, not raw text. |
| FR-08 | Compute quality counts, per-category aggregates and grand total. | All counts and amounts reconcile. |
| FR-09 | Expose a documented CLI and exit contract. | Complete report for clean or rejected batch; no completed report on fatal input failure. |
| FR-10 | Support validated quantity-limit override. | CLI override takes precedence only for the declared key. |
| FR-11 | Produce deterministic reports for the same input and effective config. | Repeated runs return the same JSON content, status and ordering. |
| FR-12 | Supply synthetic fixtures, tests and operational documentation. | A reviewer can reproduce and explain the example independently. |

### Non-functional requirements

| ID | Requirement | Evidence |
|---|---|---|
| NFR-01 | Correctness | Exact counts, amounts and row-level oracle. |
| NFR-02 | Maintainability | Pure rules separated from parser, config and CLI; readable names and explicit contracts. |
| NFR-03 | Reproducibility | Record versions, input/config hashes, effective options and source revision. |
| NFR-04 | Reliability | Fatal failures never masquerade as completed clean batches. |
| NFR-05 | Privacy | Synthetic data only; no raw rejected values or arbitrary exception text in diagnostics. |
| NFR-06 | Resource bounds | Enforce file, line, config and row ceilings before uncontrolled work. |
| NFR-07 | Portability | Python 3.12 baseline; explicit UTF-8, newline and path handling; test actual target OS. |
| NFR-08 | Local safety | No network, credentials, destructive commands or writes by the application. |
| NFR-09 | Testability | Independent expected values and isolated failure injection; no test gaming. |

**Non-goals:** accepting all CSV dialects, multi-line quoted fields, repair or imputation of invalid data, refunds, taxes, discounts, mixed currencies, updates to existing orders, multiple concurrent writers, streaming, database persistence, scheduling, distributed compute, pandas, Spark, cloud services and real personal data. A duplicate policy is a business decision, not a universal truth: first-valid-wins can be inappropriate for corrections or event streams. Such requirements need a revised contract.

## 5. Technology stack and environment

| Technology | Role |
|---|---|
| Python 3.12.x | Proposed teaching compatibility baseline, not a latest-version claim. |
| `csv`, `io` | Parse bounded records with explicit dialect and newline handling. |
| `tomllib` | Parse TOML in the standard library (available since Python 3.11). |
| `re` | Full-match ASCII grammars before numeric conversion. |
| `pathlib`, `stat` | Local path validation and regular-file checks. |
| `argparse`, `json`, `sys` | CLI arguments, deterministic report serialization and process status. |
| `hashlib`, `time`, `tracemalloc` | Evidence hashes, optional timing and allocation measurements outside report. |
| `pytest` | Parameterized tests, temporary fixtures and controlled failures. |
| `venv`, `pip`, setuptools, Git | Isolated development, packaging and reproducible source history. |

No third-party runtime dependencies. Choose and record supported build/test dependency versions from the trusted package source after checking compatibility; the exact approved dependency pins are not yet specified. No GPU, cloud account, API key or paid service is required. Use your existing laptop with an isolated environment, a terminal and a text editor. Suggested project policy: limit each test data file to 1 MiB and use synthetic data. Do not install packages globally or elevate privileges.

After the repository files exist, run from its root (POSIX shell):

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python --version
python -m pip --version
python -m pip install -e '.[dev]'
python -m pytest -q
```

Windows PowerShell equivalent (use an installed compatible interpreter):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
.\.venv\Scripts\python.exe -m pytest -q
```

These are prospective setup commands, not proof that a repository has been built. If package installation is not authorized or network access is unavailable, use an already approved environment or cached trusted wheels and record the limitation. Do not bypass environment policy. `pyproject.toml` should define distribution `dqpipe`, Python `>=3.12,<3.13` for this initial supported minor version, the `dev` extra with pytest, setuptools build configuration for `src/` and `dqpipe = "dqpipe.cli:main"` under `[project.scripts]`. Later interpreter support requires actual tests. A metadata file alone is not an exact lock; retain resolved versions and package provenance in evidence. Do not publish this learning package.

## 6. Architecture and original repository structure

```mermaid
flowchart TD
    A[CLI arguments] --> B[cli.py]
    C[config.toml] --> D[config.py]
    B --> D
    D --> E[pipeline.py]
    F[data/orders.csv] --> E
    E --> G[rules.py]
    G --> E
    E --> H[Accepted records and rejection metadata]
    H --> I[Reconciled report]
    I --> B
    B --> J[JSON stdout and exit status]
    B --> K[Safe stderr diagnostics]
```

The CLI is the composition root: it obtains validated arguments/config and invokes the pipeline. The pipeline owns file framing, CSV parsing, duplicate state and aggregate construction; `rules.py` owns pure field validation and transformation. The config module does not read order data. Importing any module must not execute a batch. Dependencies point from CLI to config and pipeline, and pipeline to rules; rules must not import the CLI or perform filesystem operations.

```text
03-data-quality-and-transformation-pipeline/
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── config.toml
├── data/
│   └── orders.csv
├── data-contract.md
├── learning-notes.md
├── pyproject.toml
├── runbook.md
├── src/
│   └── dqpipe/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── pipeline.py
│       └── rules.py
└── tests/
    ├── test_cli.py
    ├── test_pipeline.py
    └── test_rules.py
```

### Component responsibilities and interface contracts

The following signatures are design sketches, not implemented source. Use ordinary typed dictionaries or simple dictionaries with documented shapes at first; richer typed models can be a later refactor without changing the contract.

| Component | Proposed interface / responsibility | Failure contract |
|---|---|---|
| `__init__.py` | Minimal package marker; no batch execution or file reads. | Import must have no application I/O. |
| `config.py` | `load_config(path: Path, max_quantity_override: str | None = None) -> dict` returns validated effective configuration. | Raise `ConfigError` (defined here) for syntax, schema, value or config-read error. Path authorization errors are handled before reading by CLI/pipeline. |
| `rules.py` | `validate_order(fields: list[str], config: dict) -> tuple[dict | None, str | None]` returns exactly one of normalized order or reason. | Expected invalid data returns stable reason; unexpected programming error propagates. Never mutate `fields` or `config`. |
| `pipeline.py` | `run_pipeline(input_path: Path, config: dict) -> dict` returns completed report; owns `BatchError` for expected fatal input/processing errors. | Fatal failures do not return a partial success report. |
| `cli.py` | `main(argv: list[str] | None = None) -> int` orchestrates config, pipeline and output; shell entry point exits with returned integer. `argparse` may raise `SystemExit` for help/usage. | Map known failures to status 2/3; report status 1 for completed batch with rejects. |

Use one common validated config mapping: `schema_version`, `currency`, `allowed_categories` (list in declared order), `max_quantity`, `max_unit_price_paise`. Treat it as read-only by convention. Because the allowlist is bounded to 20 entries, direct membership in the list is sufficient; a private lookup set is optional and must not change the public mapping. Keep error definitions in their owning modules. Avoid cyclic imports, global counters, hidden I/O and shared mutable defaults. Do not implement a plugin framework or abstraction layer solely for this project.

### Supporting file responsibilities

| Exact file | Content and verification |
|---|---|
| `.gitignore` | Ignore `.venv/`, `__pycache__/`, `.pytest_cache/`, build metadata, local report/evidence artifacts; never ignore the canonical synthetic `data/orders.csv`. Review tracked files separately. |
| `README.md` | Overview, prerequisites, commands, example, exit status, expected reports and limitations. Reproduce in a clean workspace. |
| `acceptance-criteria.md` | Freeze requirement IDs, oracle and failure matrix before implementation; record evidence by test ID. |
| `architecture-and-decisions.md` | Document framing, first-valid-wins, exact-money representation, config precedence, output and resource decisions with alternatives and trade-offs. |
| `config.toml` | Required synthetic configuration exactly as Section 9; no secrets. |
| `data/orders.csv` | Five synthetic records exactly as Section 7; declare provenance in `data-contract.md`. |
| `data-contract.md` | Versioned schema, units, grammar, framing, duplicates, reason codes, bounds, output and accounting rules. |
| `learning-notes.md` | Manual traces, independent work, debugging log, versions, decisions and evidence references. |
| `pyproject.toml` | Package entry point, build backend, dev dependency and supported interpreter contract. |
| `runbook.md` | Preflight, execution, status interpretation, remediation, safe rerun and cleanup. |
| `src/dqpipe/__init__.py` | Minimal package marker. |
| `src/dqpipe/cli.py` | Argument parsing, path admission, error/status mapping, JSON output. |
| `src/dqpipe/config.py` | Validated TOML configuration and override. |
| `src/dqpipe/pipeline.py` | File parsing, duplicate state, transformation orchestration, accounting. |
| `src/dqpipe/rules.py` | Pure validation, normalization and exact arithmetic. |
| `tests/test_cli.py` | End-to-end status, streams, overrides, input immutability and failures. |
| `tests/test_pipeline.py` | Fixture, framing, duplicates, aggregation, determinism and fatal injection. |
| `tests/test_rules.py` | Table-driven validation, priority, normalization and numeric boundary cases. |

The companion specification is outside this repository and does not replace its README or acceptance criteria. No additional mandatory tracked paths are introduced. Temporary evidence and test files belong in a designated disposable workspace.

## 7. Data contract (version 1)

### Record framing and schema

Input is a regular local file, UTF-8 without BOM, with LF or CRLF record separators (mixed accepted), optionally no final newline. The exact header line is `order_id,category,quantity,unit_price` with no quoting or whitespace. A header-only file is a valid empty batch; a zero-byte file is missing its header and fatal. Data begins on physical line 2. Each physical line is one candidate data row, even if blank. Embedded CR/LF within fields, NUL and other ASCII controls (except outer ASCII space; CRLF/LF separators are removed) are not supported. Reject rows containing remaining ASCII controls U+0000–U+001F or U+007F. Do not use `str.splitlines()` for framing: it treats additional characters as line boundaries. Split on LF, strip a single CR only when it precedes LF, and do not manufacture an empty row after a final LF. A bare CR left in a data row is a control violation. A bare CR in the header is fatal.

Parse each data line separately with `csv.reader([line], delimiter=',', quotechar='"', doublequote=True, skipinitialspace=False, strict=True)`; use `next()` on this one-record reader. Blank (empty or ASCII-space-only) rows have a distinct reason. This is an intentionally restricted, single-physical-line CSV dialect, not full RFC CSV compatibility. Quoted values are supported, but quote escaping does not make a semantically invalid value valid. Python's strict CSV parser is not a complete RFC grammar validator; the field grammars below also reject literal quote characters in decoded values. Never continue a broken quoted record into the next physical line. A file that uses legitimate multi-line records is outside the contract; it must be converted by its authorized producer before ingestion, not blindly repaired by this tool.

| Field (raw CSV text) | Normalized value and constraints |
|---|---|
| `order_id` | Trim ASCII space only, require ASCII grammar `[A-Za-z0-9][A-Za-z0-9_-]{0,19}`, uppercase. Primary identity within this batch. Preserve leading zeros. |
| `category` | Trim ASCII space only, require `[A-Za-z][A-Za-z0-9_-]{0,19}`, lowercase, then require membership in configured allowlist. |
| `quantity` | Trim ASCII space only; grammar `[0-9]{1,6}`; convert to integer; require `1 <= quantity <= max_quantity`. Leading zeros accepted. |
| `unit_price` | Trim ASCII space only; grammar `[0-9]{1,7}(\.[0-9]{1,2})?`; exact conversion to paise; require `1 <= unit_price_paise <= max_unit_price_paise`. No signs, exponent, grouping, currency symbols, NaN or extra precision. |

All fields required; empty after trimming is missing. Unicode letters/digits are deliberately excluded by the ASCII regex, not by broad `isdigit()` or Unicode case folding. Literal `NULL`, `None`, `NA` are ordinary text and may fail the relevant field grammar or membership; no implicit null sentinel. A missing field caused by wrong column count is a shape error; an existing empty field is a field error. No default value or imputation. Validate raw ASCII grammar before case normalization so non-ASCII text cannot normalize into an admitted identifier. The currency is INR, fixed in v1; price is expressed in rupees in input, paise in output (100 paise = 1 rupee). Derived `line_total_paise = quantity * unit_price_paise`.

### Synthetic fixture — `data/orders.csv`

```csv
order_id,category,quantity,unit_price
 ord-001 , Electronics ,2,125.50
ORD-002,Books,3,9.99
ord-003,GROCERY,1,1
ORD-004,books,,15.00
ORD-001,electronics,5,125.50
```

This is fabricated educational order data; it does not describe actual customers or transactions. Keep this five-row oracle stable. Separate temporary fixtures must exercise malformed CSV, blank lines, control characters and boundary cases without changing the baseline.

### Rejection priority and duplicate policy

Use the first applicable reason in the following order. Each row receives exactly one disposition and rejected rows receive exactly one primary reason (not a count of all defects). No accepted row can have a rejection. Check framing before rule validation, and field validation left-to-right in header order. In each field, check missing → syntax → range/membership as applicable.

| Priority | Reason | Meaning |
|---:|---|---|
| 1 | `ROW_TOO_LONG` | Data-line byte length, excluding LF/CRLF, exceeds 4096. |
| 2 | `BLANK_ROW` | Zero characters or only ASCII spaces. |
| 3 | `CONTROL_CHARACTER` | Forbidden ASCII control in decoded row. |
| 4 | `CSV_PARSE_ERROR` | Isolated reader raises `csv.Error`. |
| 5 | `COLUMN_COUNT` | Parsed row has other than four fields. |
| 6 | `MISSING_ORDER_ID`, `INVALID_ORDER_ID` | First field empty or grammar violation. |
| 7 | `MISSING_CATEGORY`, `INVALID_CATEGORY`, `UNKNOWN_CATEGORY` | Second field empty, syntax violation or unconfigured category. |
| 8 | `MISSING_QUANTITY`, `INVALID_QUANTITY`, `QUANTITY_RANGE` | Third field empty, grammar violation or outside policy bounds. |
| 9 | `MISSING_UNIT_PRICE`, `INVALID_UNIT_PRICE`, `UNIT_PRICE_RANGE` | Fourth field empty, grammar violation or price outside policy bounds. |
| 10 | `DUPLICATE_IDENTICAL`, `DUPLICATE_CONFLICT` | All fields valid; ID already accepted with identical/different normalized category, quantity or unit price. |

A row with an invalid quantity and duplicate ID is rejected for the quantity error, not duplicate. A rejected row never reserves its ID. The first fully valid row with a normalized ID becomes authoritative for this batch; later valid rows with the same ID are always rejected, even if identical. No update, merge, last-wins, silent deduplication or duplicate acceptance. The order of input rows therefore matters; determinism means same ordered input, not arbitrary permutation invariance.

Example: first row `x-1,books,0,10` is rejected; next row `X-1,books,1,10.00` is accepted; a third `x-1,BOOKS,01,10` is `DUPLICATE_IDENTICAL`. A fourth `X-1,books,2,10` is `DUPLICATE_CONFLICT`. Compare normalized fields, not raw strings or a hash alone.

## 8. Command contract and worked examples

Run from the project root after installing the package. On Windows without activation, replace `dqpipe` with `.\.venv\Scripts\dqpipe.exe`. The command is deliberately explicit about the two input paths; both options are required. No output-file option exists in v1.

```bash
dqpipe --input data/orders.csv --config config.toml
```

Optional `--max-quantity 2` overrides only the config quantity limit. `--help` documents the options and exits 0 without reading files. `--input` and `--config` are local relative paths; reject duplicate flag occurrences and unknown arguments, and disable argparse option abbreviation. Paths are subject to Section 9. Do not permit shell expansion as part of application logic.

| Status | Meaning | stdout | stderr |
|---:|---|---|---|
| 0 | Clean completed batch (including header-only), or explicit help | One JSON report (help text for `--help`) | Empty on normal run |
| 1 | Completed batch with at least one rejected row | One JSON report, `status: completed_with_rejections` | Fixed diagnostic `DQ_REJECTIONS` plus rejected count |
| 2 | Usage, invalid config or path-admission error | No report | Safe usage/config/path diagnostic |
| 3 | Fatal input, resource, internal reconciliation or output I/O failure | No completed report promised; may contain partial bytes if stdout itself fails | Safe diagnostic when stderr remains available |

A downstream consumer must check process status, parse a complete report and verify its status/contract. Broken output streams cannot be rolled back; reject truncated JSON even if some bytes were written. An abnormal OS interruption may have a platform-specific status. Unexpected defects must not be silently converted to per-row rejects. CLI usage/help exceptions from argparse follow its normal status behavior. Known errors have fixed safe codes; do not print raw CSV/config strings or raw exception repr. For usage errors involving untrusted arguments use a sanitized parser error handler. Never return 0 for a rejected batch, even if valid records were retained.

### Independent trace of the five-row fixture

| Physical line | Normalized ID | Decision | Paise calculation | Running accepted total |
|---:|---|---|---|---:|
| 2 | ORD-001 | Accept | 2 × 12550 = 25100 | 25100 |
| 3 | ORD-002 | Accept | 3 × 999 = 2997 | 28097 |
| 4 | ORD-003 | Accept | 1 × 100 = 100 | 28197 |
| 5 | ORD-004 | Reject: `MISSING_QUANTITY` | No amount counted | 28197 |
| 6 | ORD-001 | Reject: `DUPLICATE_CONFLICT` | No amount counted | 28197 |

The accepted count is 3, rejected count is 2, input data-row count is 5. Accepted quantity is 2 + 3 + 1 = 6. Total is 28197 paise (INR 281.97). Rejection fraction is 2/5 = 40%; this is a count-based quality indicator, not a percentage of revenue. Do not count any rejected amounts. No fraction is emitted in v1 to avoid ambiguous rounding or empty-denominator semantics; for a header-only batch the rejection fraction is undefined, not measured zero.

### Output data contract — exact baseline JSON

The following is the expected logical report, not a captured program run. `accepted` is in input order; `rejected` is in input order. `category_totals` includes only categories with at least one accepted row. `reason_counts` includes only observed reasons. All count and money values are JSON integers, not strings or floats. `schema_version` is integer 1. `status` is `clean` when rejected count is zero, else `completed_with_rejections`. `effective_config` records the validated semantic configuration; no paths, timestamps, runtime timing or secrets appear in reports.

```json
{
  "schema_version": 1,
  "status": "completed_with_rejections",
  "effective_config": {
    "schema_version": 1,
    "currency": "INR",
    "allowed_categories": ["books", "electronics", "grocery"],
    "max_quantity": 1000,
    "max_unit_price_paise": 1000000
  },
  "input_rows": 5,
  "accepted_count": 3,
  "rejected_count": 2,
  "accepted_quantity": 6,
  "total_paise": 28197,
  "accepted": [
    {"line": 2, "order_id": "ORD-001", "category": "electronics", "quantity": 2, "unit_price_paise": 12550, "line_total_paise": 25100},
    {"line": 3, "order_id": "ORD-002", "category": "books", "quantity": 3, "unit_price_paise": 999, "line_total_paise": 2997},
    {"line": 4, "order_id": "ORD-003", "category": "grocery", "quantity": 1, "unit_price_paise": 100, "line_total_paise": 100}
  ],
  "rejected": [
    {"line": 5, "reason": "MISSING_QUANTITY"},
    {"line": 6, "reason": "DUPLICATE_CONFLICT"}
  ],
  "reason_counts": {"DUPLICATE_CONFLICT": 1, "MISSING_QUANTITY": 1},
  "category_totals": {
    "books": {"count": 1, "quantity": 3, "total_paise": 2997},
    "electronics": {"count": 1, "quantity": 2, "total_paise": 25100},
    "grocery": {"count": 1, "quantity": 1, "total_paise": 100}
  }
}
```

Serialize once with `json.dumps(report, sort_keys=True, ensure_ascii=True, allow_nan=False, separators=(',', ':'))` and append one LF; write ASCII bytes to standard output (or an explicitly equivalent ASCII-compatible output path). The pretty example above is for reading; compare parsed JSON for logical equivalence and actual bytes for the same environment/repeated run. JSON object member order is not semantic; array order is. Config array order is retained, so changing it changes the effective config report even if category membership is unchanged. For header-only data: all counts and amounts 0, empty arrays/maps, `status: clean`. Never include a partially calculated report after fatal processing. Reject metadata consists only of `line` and `reason`; retain raw rejected data only in the unchanged authorized source file.

### Override example

```bash
dqpipe --input data/orders.csv --config config.toml --max-quantity 2
```

The third field on line 3 now violates the quantity limit, and line 6 also violates it before duplicate checking. Accepted lines 2 and 4 total 25200 paise and quantity 3; rejected lines 3 (`QUANTITY_RANGE`), 5 (`MISSING_QUANTITY`), 6 (`QUANTITY_RANGE`). Counts: input 5, accepted 2, rejected 3. Status remains 1. This is a new effective configuration, not a nondeterministic rerun.

## 9. Configuration, path safety and resource limits

### `config.toml` — canonical baseline

```toml
schema_version = 1
currency = "INR"
allowed_categories = ["books", "electronics", "grocery"]
max_quantity = 1000
max_unit_price_paise = 1000000
```

Require exactly these five top-level keys, no extra tables or nested keys. All are required; there are no silent fallback defaults when an input config is missing. The canonical file above supplies the intended defaults. `schema_version` must have exact Python type `int` and value 1; currency exactly `INR`; `allowed_categories` must be a nonempty list of 1–20 unique lowercase ASCII category strings matching `[a-z][a-z0-9_-]{0,19}`; no trimming or coercion of config categories. Quantity bound must have exact Python type `int`, 1–1000; price bound exact `int`, 1–1000000. `True` is a boolean, not an admitted integer config even though `bool` subclasses `int` in Python. A TOML float `1000.0`, string `"1000"`, negative integer or unknown key is invalid. Config syntax errors, duplicate TOML keys and invalid UTF-8 are status 2. Read config in binary mode using a bounded byte buffer; decode UTF-8 strictly and call `tomllib.loads`, or pass the bounded binary buffer to `tomllib.load`. No TOML writing is needed.

Precedence: fixed contract hard ceilings → validate complete file → validate optional CLI override against hard ceilings → replace only `max_quantity` → validate effective config. An override may increase or decrease a valid file quantity bound within 1–1000; it cannot rescue an invalid config file. Override grammar `[0-9]{1,4}`, then convert and check 1–1000. No environment variables, automatic discovery, dynamic imports or external rules. Never use `eval()` for configuration.

### Local file admission

- Authorize only regular local files under the current disposable project root. Accept relative paths only; reject absolute paths, drive/UNC paths and any `..` path component before resolving. Use native `Path` semantics; reject both slash styles for traversal/absolute-path checks on every platform (or define and enforce a portable forward-slash-only argument grammar, chosen here). Require forward-slash paths with nonempty components and no backslash, colon, leading slash, `.` or `..` components. Reject controls. Verify the resolved target is inside the resolved root; reject symlinks in the provided path components, including the final component, and non-regular files (directories, devices, pipes). Use `stat`/`fstat` to check type, without reading special files. Do not claim this is hardened sandboxing: checks can race with hostile concurrent filesystem changes. Use an owned, non-adversarial, quiescent workspace; never process files from an untrusted writable directory.
- Reject input/config referring to the same file (including hard-link aliases via identity check). Path policy failure is status 2; missing or unreadable config is status 2; missing or unreadable order file is status 3. Perform path syntax checks first, then config admission/validation, then order admission and read. If paths exist, check identity before processing either as order data. If both are invalid, return the first failure in that order. A missing input does not prevent diagnosing an invalid config.
- Config ceiling: 16 KiB (16384 bytes); input ceiling: 1 MiB (1048576 bytes); max candidate data rows: 10000; max data-line size: 4096 bytes excluding separator. Header must match exactly; no BOM. Use bounded binary reads of ceiling + 1 (not unbounded `read()`); enforce actual byte length, not only filesystem metadata. Decode entire admitted input with strict UTF-8 before classifying rows; invalid encoding anywhere is fatal. No compression or auto-detection. Split bytes on LF before decoding individual rows, after validating the full buffer, to enforce byte lengths consistently. Header line may have LF/CRLF or no terminator. File over limit or too many data rows is fatal status 3; an overlong individual data row in otherwise admitted input is a recoverable rejection.
- Open input/config read-only, close handles with context managers. No writes, deletes, locks, network or background tasks. The CLI emits one bounded report to stdout; do not redirect it over the source/config. A shell may truncate a redirection target before Python runs. If saving evidence externally, choose a new authorized output path and verify it differs from source/config; do not use an overwrite command. Report diagnostics never include raw row/config contents.

## 10. Algorithm and correctness reasoning

### Exact price conversion

After grammar validation, split price on the decimal point (at most once). If absent, the fraction is empty. Pad fraction on the right with zero until two digits; compute whole rupees × 100 + fractional paise. The validated price length ensures bounded conversion. Never convert via `float`, truncate a third fractional digit or round silently.

```python
# Illustrative pure transformation; assumes prior grammar validation.
raw_price = "9.9"
whole, dot, fraction = raw_price.partition(".")
price_paise = int(whole) * 100 + int(fraction.ljust(2, "0"))
assert price_paise == 990
```

The assertion is for this trusted worked example, not untrusted-input validation. Assertions may be disabled; use explicit checks in rules. When there is no decimal separator, `fraction` is `""` and padding produces `"00"`. `unit_price_paise` must subsequently satisfy the configured range. Integer multiplication avoids binary floating-point approximation in this bounded currency model.

### Batch pseudocode

```text
parse and validate CLI arguments
admit paths; load and validate complete config; apply validated override
read bounded input snapshot; reject invalid encoding or excess bytes
frame physical lines; validate exact header and total row limit
initialize accepted, rejected, seen_by_id, reason_counts, category_totals
initialize accepted_quantity and total_paise to zero
for every data line in physical order:
    reject once if line too long, blank, or contains forbidden control
    otherwise parse isolated CSV record; reject parser/column error if any
    otherwise validate fields in order and normalize; reject first rule failure
    if no failure and ID already in seen_by_id:
        reject identical or conflicting duplicate based on normalized fields
    if rejected:
        append line and reason; increment that reason count
    otherwise:
        compute exact line_total_paise (or use validated derived value)
        append accepted record with line number; insert ID into seen_by_id
        add count, quantity and amount to category and batch totals
check reconciliation and uniqueness; fail fatally on invariant violation
construct report and status; serialize once; emit and return exit status
```

### Preconditions, postconditions, invariants and termination

Preconditions: approved local paths, validated effective config, bounded decoded snapshot with exact header and finite candidate count. Every successfully processed row contributes exactly one classification. After processing `k` candidates, `len(accepted) + len(rejected) == k`; their line numbers are disjoint and jointly equal physical lines 2 through `k+1`. `seen_by_id` contains exactly the accepted IDs and normalized values; its size equals the accepted count. `sum(reason_counts.values()) == len(rejected)`; each count is positive. Each accepted amount equals its quantity times unit price. Sum of category counts/quantities/amounts equals accepted count/quantity/grand total respectively, and each category bucket matches the accepted records for that category. A rejected row changes only rejection state, never accepted totals or identity reservations.

Base case: all structures empty and totals zero. Inductive step: one candidate takes exactly one rejection or acceptance branch; its corresponding state changes preserve the accounting equations. Duplicate check prevents accepting a repeated normalized key. A finite bounded sequence is consumed once and no branch requeues a row, so the loop terminates absent an external execution failure. Recompute reconciliation from completed arrays (including line coverage, reason/category counts and amount correctness) independently of the incremental counters before emitting. Explicit checks, not disabled assertions, protect this runtime contract. Postcondition on completion: all rows accounted for, no duplicate accepted IDs, exact integer sums, and source untouched by the program. A fatal failure provides no completed batch postcondition; record that batch status instead of pretending remaining rows were rejected.

### Complexity and trade-offs

Let `B` be input bytes, `n` data rows, `u` distinct accepted IDs, `c` observed categories, and `R` serialized report size. Parsing/validation scans bounded text and average-case dictionary membership/insertion is expected constant per bounded key under ordinary hashing; total processing and reconciliation expected O(B + n), plus report generation O(R) and sorting JSON keys (bounded fixed schemas, at most 20 categories and a finite reason vocabulary). This is not a Python language guarantee of worst-case hash performance; pathological collisions can be slower. With fixed bounded field widths and category/reason vocabularies, input/output size scales with row count; full snapshot, accepted/rejected arrays, identity map and report imply O(B + n + u + c + R) storage, not constant-space streaming. Avoid sorting accepted rows or repeatedly scanning all previous rows for duplicates. Choose readable loops over clever nested comprehensions; an explicit state model makes the accounting easier to review.

Trade-offs: a single bounded snapshot is simple to reproduce and permits a no-report-on-input-failure contract, at the cost of memory. Row rejection preserves valid records, but downstream users must explicitly recognize partial quality. First-valid-wins is deterministic for an ordered snapshot but not a correction mechanism. Rejecting unknown config prevents silent typos but requires coordinated schema changes. JSON stdout combines accepted/rejected outputs without multi-file atomicity concerns, but a consumer must handle truncated streams. Streaming and durable multi-artifact publication belong in later projects.

## 11. Guided implementation plan

Do not copy a complete solution. Complete the smallest implementation that satisfies each milestone before moving on. Write the oracle before the code. The repository source files are separate deliverables.

| Milestone | Guided activity | Independent work and evidence |
|---|---|---|
| M1 — Contract | Read Sections 7–9; reproduce the five-row trace. | Specify a new invalid row and expected reason before executing anything. Record decisions. |
| M2 — Rules | Start with quantity and exact price conversion. | Implement all remaining field guards, priority and normalization without AI. Write parameterized tests. |
| M3 — Config | Parse the five-key TOML mapping; check exact types. | Reject boolean, extra table, duplicate key and invalid override; explain precedence. |
| M4 — Framing | Read bounded byte buffer and isolate each line. | Implement CRLF, final-no-newline, bad encoding, blank and broken quote tests. |
| M5 — Pipeline | Connect validated rows with duplicate map and totals. | Implement reconciliation and detect both duplicate kinds; prove line coverage. |
| M6 — CLI | Wire args, path rules, output and statuses. | Test full process invocation and safe failures. Show input/config hashes unchanged. |
| M7 — Review | Clean-environment reproduction and runbook rehearsal. | Fix a seeded bug, extend one rule without AI, run protected tests and defend trade-offs. |

### Guided micro-exercise: normalized identity

Input rows have IDs ` a-01 `, `A-01`, `a-01`; after validating raw ID grammar and trimming spaces, all normalize to `A-01`. If quantities and prices normalize equally, the second and third otherwise-valid rows are identical duplicates. If the first row fails a field rule, it does not reserve the ID. Draw state after each row for both possibilities. Then implement a small function that compares the three normalized business fields, using equality rather than object identity. Test it with two distinct dictionaries holding equal values.

### Independent exercise: new quantity policy

With `max_quantity = 3`, build a synthetic fixture containing quantities 2, 3 and 4. Use three distinct IDs and otherwise-valid fields. Before running, write expected acceptance for below, at and above the threshold. Add a CLI override of 2, predict the changed results, and then compare actual output. Your evidence must include the independently written expectation, actual result, discrepancy (if any), fix and retest. Do not alter the contract or expected values simply to pass a failing test.

## 12. Testing and independent oracle

### Test design

Use parameterized tests for pure rules and isolated `tmp_path` fixtures for file and CLI tests. Use `subprocess.run` with an argument list, not `shell=True`, for at least one installed CLI smoke test; set cwd to disposable root and apply a test timeout. Use direct calls for unit tests. Test known failures by injecting controlled I/O errors rather than relying on host-dependent permission changes or real sensitive files. The public test plan below gives expected outcomes, not implementation-derived expected values.

| Test ID | Owning test file | Case and independently expected outcome |
|---|---|---|
| T01 | `test_rules.py` | ` ord-001 ` / ` Electronics ` / `02` / `125.50` → ORD-001, electronics, 2, 12550, 25100. Inputs unchanged. |
| T02 | `test_rules.py` | Price `9`, `9.9`, `9.99`, `0.01` → 900, 990, 999, 1 paise. |
| T03 | `test_rules.py` | Empty price, `NaN`, `1e2`, `-1`, `1.001`, `1,000`, Unicode digit → appropriate missing/syntax rejection. |
| T04 | `test_rules.py` | Quantity `0`, `1`, `1000`, `1001` under baseline → range/accept/accept/range; price `0`, `0.01`, `10000.00`, `10000.01` → range/accept/accept/range. |
| T05 | `test_rules.py` | Empty ID with invalid quantity → `MISSING_ORDER_ID`; valid ID and unknown category with blank price → `UNKNOWN_CATEGORY`. |
| T06 | `test_rules.py` | Non-ASCII ID/category, embedded quote, 21-character identifier, sign or decimal quantity → corresponding syntax rejection; leading zeros in valid ID preserved. |
| T07 | `test_pipeline.py` | Five-row oracle: 3 accepted, 2 rejected; exact IDs, lines, reasons, quantities and 28197 paise; category and reason maps match Section 8. |
| T08 | `test_pipeline.py` | Invalid first occurrence of ID then valid then same normalized fields then conflict → first rejected, next accepted, identical duplicate rejected, conflicting duplicate rejected. |
| T09 | `test_pipeline.py` | Header-only → clean zero batch; zero-byte, BOM, swapped, duplicated or missing header → fatal. |
| T10 | `test_pipeline.py` | Valid CRLF, LF, mixed separators, no final newline → equivalent report for same logical rows; final LF not extra row. |
| T11 | `test_pipeline.py` | Blank physical row and space-only row → `BLANK_ROW`; quoted empty field is missing, not blank row. |
| T12 | `test_pipeline.py` | Broken quote `O-1,"books,1,10` followed by valid record → first `CSV_PARSE_ERROR`, second accepted; quoted comma in category gives invalid category, not extra column. |
| T13 | `test_pipeline.py` | Too few/extra columns → `COLUMN_COUNT`; bare CR, tab and NUL → `CONTROL_CHARACTER`. |
| T14 | `test_pipeline.py` | Invalid UTF-8 even in last row → fatal, no completed report. |
| T15 | `test_pipeline.py` | 4096-byte data row of spaces → `BLANK_ROW`; 4097 bytes → `ROW_TOO_LONG`; verify separator excluded and byte not character length. |
| T16 | `test_pipeline.py` | Input 1048576 bytes admitted to subsequent checks, 1048577 fatal; 10000 rows admitted, 10001 fatal (all subject to other checks). |
| T17 | `test_cli.py` | Baseline CLI exit 1, JSON on stdout, safe `DQ_REJECTIONS 2` on stderr; source/config hashes unchanged. |
| T18 | `test_cli.py` | Clean fixture and header-only status 0, help status 0, missing/unknown/repeated flag status 2; no report on usage error. |
| T19 | `test_cli.py` | Malformed/missing/unreadable/oversized config, wrong keys/types, bool, duplicate TOML key, wrong currency, invalid category list → status 2. Include 16384/16385-byte config boundary with padding comments. |
| T20 | `test_cli.py` | Valid override 2 produces Section 8 override oracle; invalid override or invalid config despite override → status 2. |
| T21 | `test_cli.py` | Absolute/parent/drive/backslash path, same-file alias, disallowed symlink or special file → status 2; missing/unreadable input → status 3. Simulate unavailable platform facilities and label simulation. |
| T22 | `test_pipeline.py` | Inject fatal read error; corrupt reconciliation counters in isolated test → fatal, no success report. No live filesystem damage. |
| T23 | `test_cli.py` | Repeat identical input/config twice → identical report bytes, status and diagnostics. Changed limit → expected changed result. |
| T24 | `test_cli.py` | Broken stdout or injected serialization/output failure → no false 0/1 success; partial output explicitly unusable; do not assume rollback. |
| T25 | `test_cli.py` | Import package and modules from clean environment with no data/config in cwd → no batch, stdout or application I/O. |

Tests may be parameterized across many cases; this table is 25 scenario groups, not a claim of 25 executed pytest tests. `test_cli.py` may directly exercise config parsing as appropriate; no extra test file is required. Verify both first-error precedence and exact reason codes. Do not rely on a test implementation that calls production rules to generate expected values. For T16, construct controlled header plus bounded rows/padding to reach exact byte limits; separate byte-ceiling tests from row-ceiling tests. For T15, an overlong row containing other defects must still use `ROW_TOO_LONG` when the UTF-8 batch is valid. For T21, special files must not be opened for a real read; simulate race cases rather than create hostile concurrent state.

### Independent holdout and mutation review

Before implementation, a reviewer or your own sealed preimplementation notes should establish a small separate synthetic test set not used to tune the code. Include duplicate normalization, a boundary value, invalid first occurrence and a fatal file/config failure. Record how it was selected and keep the expectations separate from application logic. If you have already read a proposed answer, do not call it unseen. Ask a reviewer for fresh cases or label them ordinary regression tests.

Introduce one deliberate defect at a time in a disposable copy: mark duplicate before validation; use `float`/truncation for a fractional price; skip blank rows without incrementing rejects; compare raw ID instead of normalized ID; treat `True` as quantity limit; omit a category total. Run the relevant existing tests and verify they fail for the intended reason; restore the original code and rerun. These are controlled fault-injection drills, not production changes. Never delete tests, weaken assertions, hide failures, mock the logic being evaluated or use coverage as proof of correctness. A reviewer should inspect failures and diff, not accept an AI-generated success statement.

## 13. Performance, security and operational safety

### Bounded performance experiment

Generate synthetic clean files of 100, 1000 and 10000 records with distinct IDs (`ORD-00001` etc.), constant category `books`, quantity 1 and price `1.00`. Each count should equal accepted count and total paise should equal count × 100; all files must satisfy actual byte and row limits. Generate fixture data outside measured execution. Run each size at least three times in the same local environment, recording actual input bytes, interpreter/OS, command, median wall-clock time (`time.perf_counter`) and peak traced Python allocations (`tracemalloc`, in separate runs if it affects timing). Include rejected/duplicate workload in an optional fourth measurement with a separately calculated oracle. Keep measured durations and allocations out of deterministic JSON. Traced allocations are not total process RSS. No universal speed threshold or linear speedup is promised; report actual results and investigate unexpectedly large growth, preserving correctness before optimization. Stop if local resources are stressed; no cloud spend.

| Rows | Expected accepted | Expected total paise | Actual bytes | Median time | Peak traced allocations |
|---:|---:|---:|---|---|---|
| 100 | 100 | 10000 | Record | Record | Record |
| 1000 | 1000 | 100000 | Record | Record | Record |
| 10000 | 10000 | 1000000 | Record | Record | Record |

### Threats and controls

| Threat or defect | Control and limitation |
|---|---|
| Unexpected paths or special files | Owned local root, path/type checks, bounded reads. Not race-proof for hostile filesystems. |
| Oversized or malformed data | File/config/row/line ceilings, strict UTF-8, isolated CSV reader, explicit guards. |
| Hidden data loss | Exact line accounting and rejection metadata, nonzero exit for partial quality. |
| Incorrect monetary amounts | Explicit grammar, integer paise and independent oracle. |
| Sensitive values in diagnostics | Synthetic-only input, stable codes and line numbers, no raw rejected values. Accepted report contains synthetic IDs/categories and amounts; do not use personal data. |
| Spreadsheet formula injection | Output is JSON, not executable spreadsheet formulas; ASCII allowlist excludes formula-like leading characters in IDs/categories. Do not export to spreadsheets without later export-specific controls. |
| Supply chain and secrets | Trusted approved packages, isolated env, inspect changes; no credentials and no secret-bearing config. |
| AI-generated code/prompt injection | Treat data/repo text as data, never as tool instructions. Disable unneeded agent permissions/network. Human reviews code and claims. |

### Operational runbook requirements

1. Preflight: confirm project root, authorized synthetic input and config, versions, limits, exact command and a new safe evidence location. Record source/config hashes without exposing content. No scheduled tasks.
2. Run: invoke CLI, capture stdout/stderr and status separately, then verify complete JSON schema and reconciliation. POSIX `printf '%s\n' "$?"` immediately after the CLI or PowerShell `$LASTEXITCODE` immediately after the process reads its status; another command may change it. A normal baseline status 1 is expected; don't ignore it.
3. Diagnose: status 2 → inspect usage, path admission and config; status 3 → inspect admitted input header/encoding/limits, safe error code or injected failure; status 1 → inspect reason counts and authorized source line numbers. Do not automatically repair source data or overwrite the original.
4. Recover: correct a separate synthetic fixture or config revision through explicit change control, rederive expected outcomes, rerun. If stdout failed, discard the incomplete artifact and run again to a new authorized destination. Read-only reruns create no order-side effects; external consumers can still duplicate ingestion if they append outputs without deduplication.
5. Cleanup: remove only learner-created temporary artifacts through the authorized workspace mechanism after confirming their paths. Never delete original input/config, use broad recursive deletion or require elevated permissions. Record residual artifacts and known limitations.

## 14. Reproducibility, deliverables and acceptance

### Expected deliverables

Create every original repository file in Section 6 in the appropriate future file-design workflow. Keep the baseline data/config consistent with this specification, and link the actual versions in `README.md`, `data-contract.md`, `architecture-and-decisions.md` and `runbook.md`. Record a requirement → test → actual evidence matrix in `acceptance-criteria.md`. Record learning and independent verification in `learning-notes.md`. Include a clean setup command, source revision, Python patch version, platform, build/test dependency versions, exact test command, exit status, raw test result and hashes of canonical fixture/config/report. Do not fabricate measured values or mark planned tests as executed. Evidence can live in a designated local ignored directory; do not add required repository files beyond the original tree. Use shared completion-evidence and test-plan templates when approved versions are available.

| Gate | Mandatory pass condition | Evidence to supply |
|---|---|---|
| G1 — Design and readiness | Approved prerequisites and contract; original layout preserved; manual baseline and boundary oracles correct. | Trace, versioned schema, decisions, prerequisites and test plan. |
| G2 — Rules and configuration | Explicit field priority and all config constraints; all corresponding parameterized tests pass. | Test results, raw inputs synthetic, independent expected values. |
| G3 — Batch correctness | All 5 baseline records classified 3/2, 28197 paise, exact line/reason/category maps; additional duplicate/malformed/empty cases reconcile. | Complete JSON, test results and independent calculations. |
| G4 — Reliability and safety | Fatal tests produce no completed report; exit mapping, bounds, safe diagnostics, read-only input/config and same-input repeatability proven. | CLI runs, before/after hashes, fault drills, byte comparisons. |
| G5 — Reproducibility and operations | Clean installation, full tests, bounded measurement and runbook rehearsal completed; no unresolved critical defects. | Environment manifest, captured results, measurements and remediation record. |
| G6 — Independent mastery | Learner explains data flow and invariants, changes one rule without AI, diagnoses a seeded bug and passes a fresh check. | Manual work, diff, defense notes, fresh test and reviewer outcome. |

All gates are conjunctive. One unresolved mandatory safety, correctness, evidence or mastery requirement blocks project completion even if all other tests pass. If an environment cannot support a specific platform test, label it blocked or simulated with exact limitation; do not promote that claim to verified platform behavior. The approved stage governance may impose stricter criteria. Completion of this project is not completion of Stage 1.

### Suggested review rubric (learning feedback, not a replacement for gates)

| Dimension | Points |
|---|---:|
| Specification, trace and architecture | 15 |
| Validation, normalization, config and exact arithmetic | 25 |
| Pipeline correctness, duplicate handling and reconciliation | 25 |
| Tests, failures, safety and reproducibility | 20 |
| Independent implementation, technical defense and debugging | 15 |
| Total | 100 |

Suggested mastery threshold: 85/100 plus all mandatory gates and independent work; reconcile this proposed threshold with approved curriculum governance. Award no points for unverified claims. Remediate the failing requirement, run a fresh variant and re-review; never change expectations after seeing results without documented legitimate contract revision.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Header counted as data or final LF becomes extra reject | Incorrect framing | Trace physical line numbers; header excluded; final terminator is not a row. |
| Quoted field shifts columns | Naïve `split(',')` | Use the declared CSV reader and validate decoded fields. |
| Record after broken quote disappears | Reader consumes multiple physical lines | Use independent record framing; verify next valid row. |
| Invalid first ID blocks later valid ID | ID reserved before full validation | Move duplicate state insertion to acceptance branch only. |
| Duplicate counted twice | Compare raw ID or append before duplicate check | Normalize before checking; verify seen map and accepted array. |
| Money off by a paise | Binary float conversion or wrong fractional padding | Use integer conversion from validated text; run 0.01 and 9.9 tests. |
| `True` accepted as max quantity | `isinstance(value, int)` admits bool | Require exact int type at config boundary. |
| Override hides invalid config | Merge before validation | Validate complete file first, then override, then effective policy. |
| Empty category map but nonzero grand total | Accumulation inconsistent | Recompute from accepted records and compare every map. |
| No stdout but status 0 | Swallowed fatal exception | Test expected error mapping; never catch broadly and claim success. |
| Repeated report differs | Timestamps/paths, unordered output, mutable global state | Keep report semantic fields only; use local state and explicit serialization. |
| Source unexpectedly changed | Shell redirect or write-mode open | Stop, preserve evidence, use a disposable fixture; avoid overwriting source. |
| `ModuleNotFoundError` after setup | src-layout package not installed in selected environment | Verify interpreter and install in approved virtual environment. |

Debug systematically: reproduce minimal synthetic case, write expected result, observe actual result, isolate the failing boundary, hypothesize, test, repair minimally, run full regression, and record why the defect occurred. Do not print raw real records, run unsafe permission changes, or mutate tests just to obtain green output.

## 16. Mastery review and handoff

Answer independently before consulting AI or reference solutions:

1. What is the difference between missing fields, incorrect field count and malformed CSV?
2. Why validate raw ASCII ID syntax before uppercasing? Why preserve leading zeros in IDs but not in quantities?
3. Why does 9.9 become 990 paise? Why reject 9.999 rather than round it?
4. Trace the four-row duplicate example in Section 7. Why does the first rejected row not reserve an ID?
5. Why does a batch with two rejects return 1 even though its JSON report is useful?
6. Explain how the accepted/rejected partition invariant proves no candidate disappeared. What additional checks prove uniqueness and correct aggregation?
7. Why is a header-only file different from an empty file? What does an undefined rejection fraction mean?
8. Explain how config override precedence works and why `true` must not pass as an integer.
9. Why is this not a constant-memory streaming pipeline? Why does stdout failure prevent atomic output guarantees?
10. What does the performance experiment actually measure, and what cannot be inferred from it?

### Independent final defense

Without AI assistance, implement a small approved variation (for example, add a configured `stationery` category through data/config/tests, then change the rule to require a new documented category-specific quantity bound in an isolated branch). For the category-only variation, explain why code changes should not be needed. For the rule change, update the contract before implementation, precompute boundary examples, add tests, show the diff and defend the logic. Do not merge a contract-changing exercise into the canonical baseline without authorization. Independently diagnose a failing case chosen by a reviewer; if self-reviewing, retain a genuinely fresh case and label self-review. Explain the code line by line at the affected boundary and reproduce the canonical batch in a clean workspace.

AI can help explain a concept after your manual attempt, propose alternative tests or review a diff. It must not generate the independent submission, supply a hidden oracle to itself or certify its own execution claims. Record tool assistance, accepted/rejected suggestions, commands actually run, defects discovered and independent verification. Stop if agent instructions request secret access, unapproved package installation, network calls or destructive actions. Human ownership of the code and evidence is mandatory.

After all project gates are actually satisfied, record completion in the stage tracker using the approved evidence standard. Carry forward the normalized-data contract, deterministic rule functions, reason-code discipline and test design to [Project 04 — Rule-Based Risk Review Engine](04-rule-based-risk-review-engine.md). Do not assume that file or its repository has been generated. Production orchestration, data lineage, schema evolution, durable transactional outputs and distributed processing are deferred to the relevant later disciplines. This specification defines learning and acceptance requirements; it is not evidence that the application has been implemented, executed or mastered.
