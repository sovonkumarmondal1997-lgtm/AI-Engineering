# Project 04 — Rule-Based Risk Review Engine

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`04-rule-based-risk-review-engine/`](04-rule-based-risk-review-engine/)  
**Level:** Foundation → integrated software engineering  
**Project type:** Local, deterministic, configuration-driven transaction review simulator  
**Learning status:** Preview in Module 00; implement only after prerequisite readiness.  
**Specification revision:** 1.0 — proposed implementation contract, subject to approved governance and reconciliation before implementation.

## 1. Project overview

### Problem statement

Imagine that an internal operations team wants to practise routing fictional transactions to different review queues. Some transactions exceed a configured amount threshold, some carry a simulated flag, and some have an explicitly unknown signal. A program that checks only the first matching condition could miss a more urgent reason. A program that treats missing information as a clear signal could incorrectly route a case to the routine queue. If a policy changes without a version record, a reviewer may not know why the same transaction received a different result.

Build a small Python application that reads synthetic transactions from CSV, validates a versioned TOML policy, evaluates explicit rules without external side effects, resolves conflicts according to a documented precedence policy, and emits one explainable JSON Lines decision or rejection record for each input row of a completed batch. Verify decisions against expected outcomes authored independently of the engine.

Here, a **rule** is an explicit condition plus a proposed review outcome and reason code. A **policy** is a named, versioned collection of rules, parameters, and precedence constraints. A **reason code** is a stable machine-readable identifier that explains a matching condition. A **golden fixture** is a reviewed set of expected outputs; it is an oracle for testing, not an output generated from the code under test.

### Safety and business boundary

All transactions, signals, amounts, rules and review outcomes in this exercise are invented. The outputs are `ROUTINE`, `REVIEW`, `URGENT_REVIEW`, and `REJECTED_INPUT`. They are training labels only. `ROUTINE` does not mean safe, approved, or fraud-free. `URGENT_REVIEW` is not an accusation, a probability, or a denial. `REJECTED_INPUT` means a row could not be processed according to the data contract; it is not a financial decision. No money is transferred, no account is changed, no person is profiled, and no notification or external action is sent. The fictional human reviewer remains responsible for any hypothetical downstream decision, which is outside the application.

Do not use these rules for real credit, financial risk, fraud adjudication, compliance, legal determinations, or customer treatment. No claim of predictive accuracy, fairness, calibration, regulatory compliance, or loss reduction is supported. This is a transparent baseline exercise, not a validated decision system.

### Deliverable distinction

This companion brief defines the implementation contract, worked examples, learning workflow, tests and acceptance criteria. Its sibling repository is implemented separately by the learner. Example data and output below are synthetic and expected, not evidence of a functioning application. Reading the brief is not project completion.

## 2. Learning objectives and industry relevance

After independently implementing and verifying the project, you should be able to:

- Convert ambiguous requirements into deterministic predicates and decision tables with inclusive/exclusive thresholds.
- Model validated records, policy objects, matched rules and decision results with explicit types and invariants.
- Keep pure business rules independent of file IO, mutable batch state, the clock and the CLI.
- Evaluate all applicable rules, retain evidence of matches and choose the outcome using an explicit priority order rather than incidental iteration order.
- Separate unknown-but-valid input from malformed input; reject invalid policies rather than silently defaulting.
- Explain a decision from input values, rule parameters and ordered reasons, and trace a batch using a set and counters.
- Author expected results before coding, protect golden fixtures, and detect boundary, precedence and serialization defects with independent tests.
- Reproduce a policy evaluation using the same source revision, input and policy bytes, interpreter and dependencies.
- Explain time/space complexity, data limits, operational recovery, and the limits of a deterministic simulator.

| Engineering setting | Transferable skill | Boundary of this project |
|---|---|---|
| Backend service validation | Explicit input contracts and separation of domain logic from transport | No web service or database. |
| Data engineering | Versioned rules, rejection reasons, reconciliation and replay | No distributed pipeline or streaming. |
| Software quality engineering | Golden tests, decision tables, boundary and mutation tests | No claim of exhaustive verification. |
| Applied ML | Transparent rule baseline before considering learned predictions | No training, scores, labels from real customers or model evaluation. |
| AI/agent engineering | Deterministic policy checks and explainable human-review routing | No LLM, agent, autonomous tool or permission system. |

Projects 01–03 introduce exact integer money, parsing and deterministic batch validation. Reuse their verified concepts, not unreviewed code. Project 05 develops domain modelling and repository/service boundaries; Project 06 develops reusable validation library interfaces. The later ML and AI curricula own statistical evaluation, model governance and production deployment.

## 3. Prerequisites and learning sequence

The roadmap lists Stage 1 modules **01–11, 16–18 and 20**, particularly Module 04 pure rules and Module 05 grouping. This is a stage-level project listed early for orientation, not an exercise to complete before its prerequisites. Module numbering does not replace the approved study order.

| Module | Capability required | Admission exercise |
|---|---|---|
| 01 — Computational Thinking and Program Design | Decompose a problem; specify state, inputs, outputs and invariants | Write a decision table and trace three conflicting cases by hand. |
| 02 — Python Core Language and Data Types | Exact integers, strings, dictionaries, sets, equality | Explain why `True` must not be admitted as an integer threshold. |
| 03 — Control Flow and Iteration | Comparison, Boolean conditions, iteration and guards | Predict below/equal/above-threshold outcomes and loop termination. |
| 04 — Functions, Scope and Functional Programming | Function contracts, pure predicates, composition and side effects | Write a pure predicate without reading a global configuration. |
| 05 — Problem-Solving, Collections and Algorithmic Habits | Grouping, deduplication, sorting, complexity and parsing | Trace seen IDs and aggregate review counts without losing rows. |
| 06 — Exceptions, Validation and Resource Management | Expected errors and resource cleanup | Distinguish a bad row from a fatal unreadable file. |
| 07 — Text Files, Structured Data and CLI Programs | CSV, JSON, encoding, arguments and exit status | Read a small CSV and independently parse two JSONL objects. |
| 08 — Modules, Packages, Dependencies and Code Quality | Package layout, imports, isolation and review | Explain import direction and run installed package tests. |
| 09 — Testing and Systematic Debugging | Regression and failure isolation | Write a boundary test before fixing an off-by-one defect. |
| 10 — Object-Oriented Programming and Data Modelling | Model invariants and value objects | Sketch immutable transaction and decision models. |
| 11 — Python Typing and Interface Contracts | Type annotations and runtime validation | Explain why an annotated `int` parameter does not validate raw input. |
| 16 — Software Design Principles, Patterns and Library API Design | Cohesion and stable interfaces | Separate business logic from transport without unnecessary patterns. |
| 17 — Secure Python Coding | Safe input, path and dependency handling | Demonstrate rejection of invalid data using disposable fixtures. |
| 18 — Production Habits for Python Programs | Configuration, versioning, reproducibility and operational notes | Record source revision and reproduce a local run. |
| 20 — Advanced Testing and Test Architecture | Golden/snapshot tests, isolation and mutation awareness | Explain how a test can falsely pass if its expected value is generated by the implementation. |
| Computer Fundamentals | Filesystem, storage, memory, permissions and terminal | Work in a private local sandbox without elevated privileges. |

Read [prerequisite-and-learning-sequence.md](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md), [core-vs-specialist-topic-map.md](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md), [ai-assisted-coding-verification-rules.md](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [project-acceptance-and-evidence-standard.md](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [source-and-version-register.md](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md) and [stage-completion-gates.md](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md). Apply the approved [shared standards and templates](../../../00-Shared_Standards_and_Templates/) for design records, review, testing, privacy and completion evidence. If an approved contract disagrees with this proposed design, resolve it before implementation; do not silently override it. Record readiness and unresolved prerequisites in the existing progress tracker.

## 4. Requirements and scope

### Functional requirements

| ID | Requirement | Observable result |
|---|---|---|
| FR-01 | Load and fully validate a versioned TOML policy before evaluating transactions. | Unsupported schema, invalid parameters, unknown or duplicate precedence labels fail closed. |
| FR-02 | Read bounded UTF-8 synthetic CSV with exact header and documented line framing. | Invalid header or whole-file failure aborts without completed output. |
| FR-03 | Validate field count, identifier, integer amount and enumerated values in a fixed order. | Invalid rows produce one primary rejection reason. |
| FR-04 | Represent valid transactions and policy using explicit validated models. | Invalid direct construction is rejected; no mutable alias changes a policy during evaluation. |
| FR-05 | Detect duplicate transaction IDs among previously accepted-for-evaluation rows. | First valid row wins; invalid rows do not reserve IDs. |
| FR-06 | Evaluate all four pure rules for every valid unique transaction. | Every matching condition appears once in the ordered reason list. |
| FR-07 | Resolve competing outcomes using the configured, validated precedence. | Urgent review takes priority over review, which takes priority over routine. |
| FR-08 | Distinguish an explicit unknown signal from an unrecognized input token. | `UNKNOWN` routes to review; `MAYBE` is rejected. |
| FR-09 | Emit one versioned decision/rejection JSON object per completed input row in source order. | Stable schema, reasons, outcomes and line numbers. |
| FR-10 | Reconcile evaluated/rejected and outcome counts, with documented process exit status. | Every row is accounted for; review routing is not a process failure. |
| FR-11 | Support replay under a changed versioned policy without changing the input. | Boundary case changes only as specified; record the exact policy hash. |
| FR-12 | Supply golden decision fixtures and unit/CLI tests, including independent expected values. | All known examples and fresh holdouts match the contract. |

### Non-functional requirements

| ID | Requirement | Evidence |
|---|---|---|
| NFR-01 | Determinism | Same validated input, policy and engine revision yield same logical records, order, and exit status on successful output. |
| NFR-02 | Explainability | Matched codes plus versioned policy suffice to reconstruct routing for valid inputs. |
| NFR-03 | Maintainability | No cyclic imports, duplicated rule definitions or dynamic execution of config. |
| NFR-04 | Reliability | Fatal errors produce no successful completed batch claim; output failures are explicitly handled. |
| NFR-05 | Privacy | Synthetic-only data; no free-text personal fields or raw rejected rows printed. |
| NFR-06 | Safety | No writes to input/policy/golden files by the CLI, no external actions, no network. |
| NFR-07 | Reproducibility | Record exact version, hashes, dependency resolution, commands and exit status. |
| NFR-08 | Resource bounds | Limit file sizes, row counts and numeric ranges before expensive conversion; measure rather than promise speed. |
| NFR-09 | Testability | Pure rules, explicit model validation, injected IO failure seams and protected expected results. |

**Assumptions and non-goals:** single local process; authorized, non-changing files in a private project workspace; no real transaction input; one batch at a time; fixed synthetic INR minor-unit field; no currency conversion, customer identifiers, historical profiling, risk probability, mutable rule scripting, user-supplied expressions, rule DSL, database, distributed service, live feeds, payment actions, UI or automatic escalation. The application evaluates a fixed set of rules with configurable parameters, not an arbitrary policy language. The precedence order is constrained by the teaching safety invariant; different ordering semantics require an explicit new contract.

## 5. Technology stack and environment

| Tool | Role |
|---|---|
| Python 3.12.x | Proposed supported minor-version baseline; verify actual interpreter before acceptance. |
| `dataclasses`, `typing` | Frozen value objects with explicit annotations and runtime guards. |
| `csv`, `re` | Fixed-dialect row decoding and ASCII grammar validation. |
| `tomllib` | Read TOML policy (standard library since 3.11); syntax parsing is not domain validation. |
| `argparse`, `json`, `sys` | Argument parsing, canonical record formatting, stdout/stderr and exit status. |
| `pathlib`, `stat` | Local path admission and regular-file checks. |
| `hashlib`, `time`, `tracemalloc` | Evidence fingerprints and optional measurements outside deterministic output. |
| `pytest` | Parameterized unit tests, golden comparison, temporary directories, CLI and failure tests. |
| `venv`, `pip`, setuptools, Git | Isolated development, src-layout installation and source history. |

No external runtime dependency, GPU, API key, subscription or cloud account is required. Use a private disposable local workspace, an ordinary non-administrator account and a terminal/editor. Choose compatible build/test tool versions from an approved source, record the resolved versions, and do not publish the distribution. A `pyproject.toml` file alone is not a lockfile.

After the separately scheduled repository files exist, use these prospective commands from its root on a POSIX shell:

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python --version
python -m pip --version
python -m pip install -e '.[dev]'
python -m pytest -q
```

Windows PowerShell equivalent:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
.\.venv\Scripts\python.exe -m pytest -q
```

Use the actual interpreter path if launcher names differ. Install only in an approved environment; if package access is unavailable, use approved cached wheels or record a blocker. Define distribution `riskreview`, `requires-python = ">=3.12,<3.13"` for the initial verified target, a pytest `dev` extra, setuptools `src` discovery and `[project.scripts]` entry `riskreview = "riskreview.cli:main"`. Record chosen build/test versions before running. Later interpreter compatibility must be tested separately. For Windows commands below, an activated environment or `.venv\Scripts\riskreview.exe` is equivalent to `riskreview`.

## 6. Architecture and original repository structure

```mermaid
flowchart TD
    A[CLI arguments] --> B[cli.py: orchestration]
    C[config/rules.toml] --> D[io.py: policy decoding]
    D --> E[models.py: validated Policy]
    F[data/transactions.csv] --> G[io.py: bounded read and row parsing]
    G --> H[models.py: Transaction or rejection]
    E --> I[engine.py: batch orchestration and precedence]
    H --> I
    I --> J[rules.py: pure matching]
    J --> I
    I --> K[Versioned decisions and rejections]
    K --> B
    B --> L[io.py: JSONL serialization]
    L --> M[stdout: records]
    B --> N[stderr: summary or safe errors]
    O[Independent golden fixture] -. test oracle only .-> K
```

The CLI is the composition root. It controls the order of reads, invokes pure evaluation and owns the external write to stdout. `io.py` handles transport parsing and serialization; it does not decide risk-review outcomes. `engine.py` handles duplicate detection, matching orchestration and precedence without file access. `rules.py` contains pure predicates; `models.py` defines domain values and validates invariants. The golden fixture is not a runtime input.

### Exact original project repository tree

```text
04-rule-based-risk-review-engine/
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── config/
│   └── rules.toml
├── data/
│   └── transactions.csv
├── pyproject.toml
├── runbook.md
├── src/
│   └── riskreview/
│       ├── __init__.py
│       ├── cli.py
│       ├── engine.py
│       ├── io.py
│       ├── models.py
│       └── rules.py
└── tests/
    ├── golden/
    │   └── decisions.jsonl
    ├── test_engine.py
    └── test_io_cli.py
```

| Original file | Responsibility and verification |
|---|---|
| `.gitignore` | Ignore environments, caches, local outputs and secrets; separately review tracked files. |
| `README.md` | Setup, usage, exact inputs/outputs, error codes, scope and reproducibility. |
| `acceptance-criteria.md` | Trace FR/NFR to tests and actual evidence; record blocking defects. |
| `architecture-and-decisions.md` | Record decisions, alternatives, consequences and dependency direction. |
| `config/rules.toml` | Baseline policy fixture matching Section 7. |
| `data/transactions.csv` | Synthetic fixture matching Section 8; no real financial data. |
| `pyproject.toml` | Package metadata, entry point, test/build settings. |
| `runbook.md` | Startup, failure handling, safe rerun, version change and cleanup. |
| `src/riskreview/__init__.py` | Minimal initialization; imports do not start evaluations or read files. |
| `src/riskreview/cli.py` | Argument parsing, path admission, execution, status and output. |
| `src/riskreview/engine.py` | Pure transaction evaluation, batch duplicate state, priority and counts. |
| `src/riskreview/io.py` | Bounded file reading, decode and parse policy/rows, deterministic JSONL rendering. |
| `src/riskreview/models.py` | Value types, explicit validation, fixed vocabulary and result invariants. |
| `src/riskreview/rules.py` | Four pure conditions with stable reason identifiers and proposed outcomes. |
| `tests/golden/decisions.jsonl` | Independently reviewed expected records for baseline, never refreshed from actual output. |
| `tests/test_engine.py` | Rule thresholds, match sets, conflict resolution, direct model validation, duplicates and golden logic. |
| `tests/test_io_cli.py` | Parsing, malformed records, policy errors, subprocess status, exact output, read-only checks and simulated failures. |

### Proposed interface contract

The following signatures describe responsibilities, not complete code. Keep this small; do not create a framework or additional required tree entries. Type aliases and helper classes can live in `models.py`.

| Owner | Interface | Contract |
|---|---|---|
| models | `Transaction(transaction_id: str, amount_paise: int, channel: str, signal: str)` | Validated immutable domain object. |
| models | `Policy(schema_version: int, policy_version: str, high_amount_paise: int, precedence: tuple[str, ...], reason_order: tuple[str, ...])` | Immutable, schema 1, exact supported values; reject invalid direct construction. |
| models | `RuleMatch(reason_code: str, outcome: str)` | Known code/outcome pair only; no fallback match. |
| models | `InputRow(line: int, transaction: Transaction | None, rejection_reason: str | None)` | Exactly one of transaction and reason present; line >= 2. |
| models | `Decision(line: int, policy_version: str, transaction_id: str | None, outcome: str, reasons: tuple[str, ...])` | Valid combinations as specified in Section 7. |
| models | `BatchResult(records: tuple[Decision, ...], counts: ...)` | Counts reconcile to records; use an immutable count model or immutable tuple of fixed keys. |
| rules | `match_rules(transaction: Transaction, policy: Policy) -> tuple[RuleMatch, ...]` | All matches in configured reason order; no IO, no global mutable state. |
| engine | `evaluate(transaction: Transaction, policy: Policy, *, line: int) -> Decision` | Select priority from matches, or routine fallback. No duplicate state here. |
| engine | `evaluate_batch(rows: tuple[InputRow, ...], policy: Policy) -> BatchResult` | Source order, duplicate policy, one result per row, exact counts. No IO. |
| io | `read_bounded(path: Path, *, max_bytes: int) -> bytes` | Regular admitted file, bounded read, close resource; raise expected input error. |
| io | `parse_policy(raw: bytes) -> Policy` | TOML decode and strict schema validation; raise typed policy error. |
| io | `parse_transactions(raw: bytes) -> tuple[InputRow, ...]` | Whole-file errors abort; row errors represented, not thrown as fatal. |
| io | `render_jsonl(records: tuple[Decision, ...]) -> str` | Deterministic serialization; no external writes. |
| cli | `main(argv: Sequence[str] | None = None) -> int` | Maps expected errors to documented statuses; module guard calls `raise SystemExit(main())`. Argparse help/usage can exit directly. |

Use explicit project exceptions for known fatal input/policy/limit errors, defined in `models.py` or kept local to `io.py` where appropriate. Do not catch every exception and return success. Expected row defects are represented as `InputRow` rejections. Invalid programmer-supplied model arguments should raise an explicit `ValueError` or `TypeError`, not produce an arbitrary decision. Validate types before ranges: `bool` is a subclass of `int` in Python; require `type(value) is int` for policy and domain integer fields. An annotation alone is not a check. Use `frozen=True` and tuples of immutable values; frozen dataclasses do not recursively freeze mutable objects.

Import direction: `cli → io, engine, models`; `io → models`; `engine → rules, models`; `rules → models`; `models` uses only standard library. No module imports CLI. `__init__.py` need not re-export internals. Helpers may be refactored if the external behavior and invariants remain unchanged.

## 7. Data and policy contracts

### 7.1 Transaction CSV format

Exact header: `transaction_id,amount_paise,channel,signal`. The amount is an integer count of paise, not a rupee decimal: 100,000 paise represents INR 1,000. No binary floating point conversion or rounding is permitted. This is a single-unit training dataset; there is no currency field.

| Field | Exact accepted domain | Examples |
|---|---|---|
| `transaction_id` | ASCII `T[0-9]{4,8}`, case-sensitive | `T0001`, `T12345678` |
| `amount_paise` | ASCII `[1-9][0-9]{0,8}`, then integer range 1–100,000,000 inclusive | `1`, `99999`, `100000` |
| `channel` | `STORE` or `ONLINE` | `STORE` |
| `signal` | `CLEAR`, `FLAGGED`, `UNKNOWN` | `UNKNOWN` |

No trimming, case normalization, missing-value imputation, leading zeros for amounts, sign, decimal point, exponent, thousands separator, Unicode digits or empty values. The ID may contain leading zeros after `T`; it is a string, not a numeric amount. `UNKNOWN` is a deliberately supplied, recognized value; blank, misspelt or arbitrary input is not equivalent to unknown. No free-text columns, timestamps or identifiers of people.

**Framing:** UTF-8 strict, no BOM; LF or CRLF record terminators; final newline optional. For this constrained fixture format only, no quoting or embedded line breaks are allowed. Parse one physical line at a time with `csv.reader([line_text], delimiter=",", quoting=csv.QUOTE_NONE, strict=True)` after explicit quote/control-character checks; do not assume `strict=True` enforces your domain grammar. Reject every `"` character and ASCII controls (U+0000–U+001F, U+007F) within record content; line endings are removed before that check. A bare CR inside a line is invalid. Split on LF, remove one CR only if it immediately precedes an actual LF, and do not invent a trailing empty row when the file ends with LF. Unicode line separators are not framing characters and cannot pass the field grammar. Header must exactly equal the header text after valid terminator removal. Header-only input is valid (zero records); empty file or wrong header is fatal. Blank physical lines after the header are rejected rows, not skipped. Quoted or multiline CSV variants are intentionally unsupported; physical lines are authoritative, not logical multiline CSV records.

### 7.2 Rejection precedence and duplicate policy

For each row, after whole-file decoding and header admission, check these stages in this order. Emit exactly one primary reason at the first failure; do not evaluate business rules for invalid rows.

| Order | Condition | Reason code |
|---:|---|---|
| 1 | Content exceeds 256 UTF-8 bytes (excluding terminator) | `ROW_TOO_LONG` |
| 2 | Empty row, forbidden quote/control character, parser error | `MALFORMED_ROW` |
| 3 | Parsed field count is not four | `WRONG_FIELD_COUNT` |
| 4 | Identifier does not full-match its ASCII grammar | `INVALID_ID` |
| 5 | Amount grammar or range fails | `INVALID_AMOUNT` |
| 6 | Channel is not in the allowed set | `INVALID_CHANNEL` |
| 7 | Signal is not in the allowed set | `INVALID_SIGNAL` |
| 8 | Fully valid ID already evaluated earlier in this batch | `DUPLICATE_ID` |

Maintain a set of IDs only for fully valid, first-seen rows. Invalid rows do not reserve IDs. Later valid rows using the same ID are rejected whether identical or conflicting. Invalid rows with a previously seen ID still receive the earlier validation reason. A duplicate is never evaluated. This is batch-local, not a cross-batch deduplication or idempotency guarantee. A correction/update workflow would require a new contract.

### 7.3 Baseline policy (`config/rules.toml`)

```toml
schema_version = 1
policy_version = "training-1.0.0"
high_amount_paise = 100000
precedence = ["URGENT_REVIEW", "REVIEW", "ROUTINE"]
reason_order = ["FLAGGED_SIGNAL", "HIGH_AMOUNT", "UNKNOWN_SIGNAL", "ONLINE_CHANNEL"]
```

TOML must contain exactly these five top-level keys; no tables or extra keys. `schema_version` must be exact integer `1`; `policy_version` must full-match ASCII `training-[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}` (literal dots). `high_amount_paise` must be exact integer 1–100,000,000. `precedence` must be a TOML array of strings equal to the stated order, with no duplicate, missing or unknown labels. It is intentionally constrained: no valid policy may demote urgent review or allow routine to win over review. `reason_order` must be a string array that is an exact permutation of the four named reason codes; it controls presentation ordering, not severity. Validate element types before constructing a set. Convert both arrays to immutable tuples after validation. Reject wrong types, unknown keys, duplicate TOML keys, unsupported schema or invalid values. Do not ignore config errors or substitute implicit defaults.

Version policy: every semantic change, including reason ordering or threshold, requires a new `policy_version` and independently reviewed expected results. Formatting-only changes can keep the same semantic version but change the raw file fingerprint. A single local process cannot prove that a version label has never been reused; the evidence history must map policy version to reviewed content and reject unapproved semantic reuse. Record SHA-256 of the exact admitted policy bytes, input bytes and source revision in the run manifest. These hashes identify content; they do not establish authenticity, authority or confidentiality.

### 7.4 Rule table and precedence

| Rule / stable reason | Condition | Proposed outcome |
|---|---|---|
| `FLAGGED_SIGNAL` | `signal == "FLAGGED"` | `URGENT_REVIEW` |
| `HIGH_AMOUNT` | `amount_paise >= high_amount_paise` | `REVIEW` |
| `UNKNOWN_SIGNAL` | `signal == "UNKNOWN"` | `REVIEW` |
| `ONLINE_CHANNEL` | `channel == "ONLINE"` | `REVIEW` |
| `NO_RULE_MATCH` (fallback, not a configured rule) | No configured condition matches | `ROUTINE` |

Rules have no weights and do not calculate a score. The fictional online-channel rule is intentionally chosen for practice only; it is not evidence that online transactions are risky. Conditions apply independently. Flagged and unknown signals cannot both match because they are disjoint enumerated values. Other matches can coexist. Evaluate all four rules; emit each matched code once in `reason_order`. Pick the first outcome in `precedence` that appears among the proposed outcomes. If none match, return `ROUTINE` with exactly `["NO_RULE_MATCH"]`. `REJECTED_INPUT` is outside the domain precedence; it comes only from admission/duplicate processing. Never choose a queue simply by the first matched reason or the lexicographic ordering of outcome strings.

| Signal | Amount at or above threshold? | Channel | Outcome |
|---|---|---|---|
| `FLAGGED` | Either | Either valid channel | `URGENT_REVIEW` |
| `UNKNOWN` | Either | Either valid channel | `REVIEW` |
| `CLEAR` | Yes | Either valid channel | `REVIEW` |
| `CLEAR` | No | `ONLINE` | `REVIEW` |
| `CLEAR` | No | `STORE` | `ROUTINE` |

The decision table covers all valid combinations (3 signals × 2 threshold categories × 2 channels = 12 abstract cases). The individual rule table determines the full reason list for each case.

### 7.5 Output record schema

Each completed-batch data line corresponds to exactly one JSON object, with exactly these keys:

| Key | Type | Invariant |
|---|---|---|
| `line` | Integer | One-based physical input line number, at least 2; strictly increasing in output. |
| `policy_version` | String | Same validated policy version on every record. |
| `transaction_id` | String or JSON null | Valid normalized-as-is ID for evaluated records; null for every rejected row (including duplicate). |
| `outcome` | String | `ROUTINE`, `REVIEW`, `URGENT_REVIEW`, or `REJECTED_INPUT`. |
| `reasons` | Array of strings | Nonempty, exact ordered matches; fallback or one rejection code when applicable. |

Serialize each object using `json.dumps(record, sort_keys=True, separators=(",", ":"), ensure_ascii=True, allow_nan=False)` followed by LF. All fields are bounded and ASCII by contract; no literal newline appears inside a serialized record. Use UTF-8 bytes without BOM and explicit LF even on Windows (for CLI stdout use the binary buffer for record bytes). No pretty printing, array wrapper, header line, blank line, wall-clock timestamp, source path or raw rejected values. Logical field equality is essential; the byte format is additionally specified for repeatability. `render_jsonl(())` is the empty string. Use an explicit mapping from immutable domain result to JSON object; serialize tuples as arrays, and do not rely on incidental field ordering. A rejected row never carries the raw ID or rule conditions; its `line` permits the authorized learner to inspect the synthetic source separately.

## 8. Command contract and worked examples

### CLI syntax

```text
riskreview evaluate --input data/transactions.csv --policy config/rules.toml
```

`evaluate` is the only subcommand. Both paths required; no threshold flags, environment overrides, default fallback policy, implicit stdin, or output-path argument. `riskreview --help` and `riskreview evaluate --help` display usage and exit 0. Run `python -m riskreview.cli evaluate ...` as an equivalent installed-package route. Reject unknown arguments and abbreviated long options (`allow_abbrev=False` on relevant parsers). Use path admission from Section 9. stdout is exclusively JSONL for evaluation (help is an exception); stderr contains a summary or safe fatal diagnostics. Consumers must check the exit code and reconcile expected record counts before accepting output.

### Synthetic baseline input (`data/transactions.csv`)

```csv
transaction_id,amount_paise,channel,signal
T0001,99999,STORE,CLEAR
T0002,100000,STORE,CLEAR
T0003,100001,STORE,CLEAR
T0004,150000,ONLINE,FLAGGED
T0005,100,STORE,UNKNOWN
T0006,200,ONLINE,CLEAR
T0007,0,STORE,CLEAR
T0008,100,STORE,MAYBE
T0002,100,STORE,CLEAR
T0007,100,STORE,CLEAR
T0009,100,STORE
T0010,100000,ONLINE,UNKNOWN
```

All 12 rows are invented. The fixture deliberately includes malformed semantic values, a duplicate, a missing column and a valid row after an invalid row with the same ID. It contains no personally identifiable data. The initial policy has an inclusive threshold of 100,000 paise.

### Expected trace (guided example)

| Input line | ID in fixture | Reasoning | Expected outcome |
|---:|---|---|---|
| 2 | T0001 | One below threshold; clear/store | `ROUTINE` |
| 3 | T0002 | Exactly at threshold; inclusive comparison | `REVIEW` |
| 4 | T0003 | One above threshold | `REVIEW` |
| 5 | T0004 | Flagged, high amount, online; urgency wins | `URGENT_REVIEW` |
| 6 | T0005 | Explicit unknown signal | `REVIEW` |
| 7 | T0006 | Online condition alone | `REVIEW` |
| 8 | T0007 | Zero amount invalid; ID not reserved | `REJECTED_INPUT` |
| 9 | T0008 | Unsupported signal `MAYBE` | `REJECTED_INPUT` |
| 10 | T0002 | Already evaluated at line 3 | `REJECTED_INPUT` |
| 11 | T0007 | Now valid, first evaluated occurrence | `ROUTINE` |
| 12 | T0009 | Three fields, not four | `REJECTED_INPUT` |
| 13 | T0010 | High amount, unknown and online; all reasons retained | `REVIEW` |

### Expected golden fixture (`tests/golden/decisions.jsonl`)

This is a reviewed teaching example, not a file captured from the engine. Before implementing the engine, reproduce the trace manually and check these expected values. For the independent assessment use new cases not provided here.

```jsonl
{"line":2,"outcome":"ROUTINE","policy_version":"training-1.0.0","reasons":["NO_RULE_MATCH"],"transaction_id":"T0001"}
{"line":3,"outcome":"REVIEW","policy_version":"training-1.0.0","reasons":["HIGH_AMOUNT"],"transaction_id":"T0002"}
{"line":4,"outcome":"REVIEW","policy_version":"training-1.0.0","reasons":["HIGH_AMOUNT"],"transaction_id":"T0003"}
{"line":5,"outcome":"URGENT_REVIEW","policy_version":"training-1.0.0","reasons":["FLAGGED_SIGNAL","HIGH_AMOUNT","ONLINE_CHANNEL"],"transaction_id":"T0004"}
{"line":6,"outcome":"REVIEW","policy_version":"training-1.0.0","reasons":["UNKNOWN_SIGNAL"],"transaction_id":"T0005"}
{"line":7,"outcome":"REVIEW","policy_version":"training-1.0.0","reasons":["ONLINE_CHANNEL"],"transaction_id":"T0006"}
{"line":8,"outcome":"REJECTED_INPUT","policy_version":"training-1.0.0","reasons":["INVALID_AMOUNT"],"transaction_id":null}
{"line":9,"outcome":"REJECTED_INPUT","policy_version":"training-1.0.0","reasons":["INVALID_SIGNAL"],"transaction_id":null}
{"line":10,"outcome":"REJECTED_INPUT","policy_version":"training-1.0.0","reasons":["DUPLICATE_ID"],"transaction_id":null}
{"line":11,"outcome":"ROUTINE","policy_version":"training-1.0.0","reasons":["NO_RULE_MATCH"],"transaction_id":"T0007"}
{"line":12,"outcome":"REJECTED_INPUT","policy_version":"training-1.0.0","reasons":["WRONG_FIELD_COUNT"],"transaction_id":null}
{"line":13,"outcome":"REVIEW","policy_version":"training-1.0.0","reasons":["HIGH_AMOUNT","UNKNOWN_SIGNAL","ONLINE_CHANNEL"],"transaction_id":"T0010"}
```

Expected stderr summary (one LF-terminated ASCII line):

```text
rows=12 evaluated=8 rejected=4 routine=2 review=5 urgent_review=1
```

Expected exit status: **1**, because four input rows were rejected. The complete report is useful but is not an all-valid batch. `12 = 8 + 4`; `8 = 2 + 5 + 1`. There are eight distinct evaluated IDs. Rejected records do not count toward the three review outcomes. All numbers describe software-routing behavior, not actual risk distributions.

### Controlled policy replay

On a disposable copy of the policy, set `policy_version = "training-1.1.0"` and `high_amount_paise = 100001`, keeping everything else unchanged. The baseline file and golden fixture remain untouched. Under the new policy, line 3 becomes routine and line 13 remains review but loses `HIGH_AMOUNT`; all other outcomes and reason lists are unchanged. The version changes on all 12 records. Expected counts: `rows=12 evaluated=8 rejected=4 routine=3 review=4 urgent_review=1`; exit 1. This tests a real semantic change rather than a changed label alone. Predict the result before executing, then compare and record policy/input hashes separately. A second exercise permutes `reason_order`, preserving outcome and match set but changing ordered reasons for multi-match rows; author its expected results independently.

### Process exit contract

| Status | Meaning | Output contract |
|---:|---|---|
| 0 | Completed evaluation with no rejected rows, or help | JSONL records and summary for evaluation; header-only input yields empty stdout plus zero summary. Help prints usage instead. |
| 1 | Completed evaluation with one or more rejected rows | Complete JSONL plus summary; review/urgent outcomes alone do not cause status 1. |
| 2 | Invalid invocation | Argparse usage/error on stderr; no evaluation records. |
| 3 | Fatal admitted-input/policy/encoding/header/limit/read or output failure | No records if failure occurred before output began; output-write failure may leave incomplete stdout, never a success summary intentionally emitted after a failed write. |
| 130 | Handled keyboard interruption | No completion claim; already emitted bytes may be incomplete. |

An unexpected programming exception must not become a successful status; a traceback in a development run is a defect to investigate, not an expected business result. OS termination, unavailable stderr or interpreter shutdown may prevent exact diagnostics/status; never promise successful delivery to a broken consumer. For expected fatal errors use a stable safe code on stderr (`POLICY_INVALID`, `PATH_DENIED`, `INPUT_INVALID`, `LIMIT_EXCEEDED`, `READ_FAILED`, `WRITE_FAILED`, `INTERRUPTED`) without raw records. For fatal read/policy errors do not emit row decisions or the normal summary. Stage the bounded report in memory, write/flush stdout, then write/flush the summary. On stdout broken pipe avoid a later automatic reflush that obscures the intended exit code (handle at the CLI boundary using an isolated subprocess test and a safe sink if required by the platform). A stderr failure after stdout may leave complete records without a success status; consumers must discard output as unconfirmed. Do not advertise transactional stdout or durable exactly-once delivery.

POSIX example of capturing expected nonzero status in a private disposable directory:

```bash
riskreview evaluate --input data/transactions.csv --policy config/rules.toml > local-decisions.jsonl 2> local-summary.txt
status=$?
printf 'exit=%s\n' "$status"
```

PowerShell users may invoke the same CLI and inspect `$LASTEXITCODE` immediately; shell redirection behavior can vary with version/encoding. For byte-level cross-platform tests, capture stdout via `subprocess.run(..., capture_output=True)` without text conversion. Redirection is performed by the shell, not the application: never redirect to input, policy, expected golden file or an existing valuable file. Use a new disposable output path and avoid exposing synthetic test artifacts outside the workspace.

## 9. Configuration, path admission and resource limits

### Local safety contract

- Use only files created for this exercise, under the current repository root or an equivalent disposable test root. No live endpoints, personal accounts, real customer records, bank exports, cloud storage, privileged execution, or external write actions.
- Resolve the workspace root from the current working directory. Accept only relative paths beneath it, with no `..` component, absolute/drive-relative path, drive prefix, UNC path or symlink component (including the final component). Require existing regular files. Resolve and verify containment using path components, not string-prefix comparisons. Input and policy must resolve to distinct files (including hard-link alias detection where supported, e.g. `samefile`). Do not follow symbolic links or special files intentionally; do not open a FIFO to discover whether it is a valid input. Reject directories, devices and named pipes in preflight. Tests use isolated harmless fixtures, not actual sensitive files or blocking devices.
- These checks assume a trusted private filesystem with no concurrent untrusted mutation. They are not a hardened OS sandbox or race-free file-opening protocol. If a workspace changes while processing, stop and re-establish an authorized snapshot. Record actual platform restrictions and do not claim path-security properties that were not tested.
- Read input and policy in binary read-only mode with context managers. Limit the actual bytes read (cap plus one); do not trust a size check alone. Decode once with strict UTF-8. The policy is also BOM-free; reject decode or TOML syntax errors. For path checks use safe platform APIs, not shell command strings. No `eval`, `exec`, dynamic imports, YAML object deserialization or expression evaluation from policy.
- The CLI must not write input, config, golden data or repository metadata. The only normal output is stdout/stderr; the learner separately captures evidence into new disposable files. Do not let a shell redirect output onto the source. Never store secrets or real data in fixtures, logs or AI prompts.

| Resource | Proposed hard application limit | Behavior |
|---|---:|---|
| Policy bytes | 16,384 (16 KiB) | Fatal if cap exceeded; no evaluation. |
| Input bytes | 1,048,576 (1 MiB) | Fatal if cap exceeded; no evaluation. |
| Physical data rows | 5,000 | Fatal if exceeded; do not truncate and claim success. |
| Row content bytes | 256 | Reject that row with `ROW_TOO_LONG`, provided overall input is admitted. |
| Amount | 100,000,000 paise | Reject outside the declared domain. |
| Reason codes per result | 3 for valid input; 1 for fallback or rejection | Because FLAGGED and UNKNOWN are mutually exclusive. |
| Rendered JSONL bytes | 2,097,152 (2 MiB) | Fatal if exceeded before write; never truncate output. |

Apply whole-file resource checks before row-level evaluation. A UTF-8 decode failure anywhere aborts the whole input rather than replacing bytes or silently losing a record. Bound line lengths before parsing and numeric conversion. Verify the record count before emitting results. The exact size limits are curriculum design choices, not financial or infrastructure standards; change them only through explicit tests and review. On an ordinary laptop these small fixtures should be feasible; actual performance depends on hardware, interpreter and implementation. No paid usage is necessary.

## 10. Algorithm, state and correctness reasoning

### Decompose the problem before coding

1. Define input validation and policy admission separately from business-rule evaluation.
2. Represent each physical row as either a valid transaction or a primary validation rejection.
3. Keep a `seen_ids` set at batch scope only. Do not let a rule mutate it.
4. Evaluate all pure predicates for valid unique transactions, retain matched reasons, then resolve priority.
5. Reconcile result counts, serialize complete results, and map batch status to the CLI exit code.

### Pseudocode: pure matching and priority

```text
match_rules(transaction, policy):
    conditions = map each known rule code to its Boolean predicate result
    matches = empty sequence
    for code in policy.reason_order:
        if conditions[code] is true:
            append (code, declared outcome for code) to matches
    return immutable matches

evaluate(transaction, policy, line):
    matches = match_rules(transaction, policy)
    if matches is empty:
        return Decision(line, version, id, ROUTINE, [NO_RULE_MATCH])
    proposed = set of outcomes in matches
    for outcome in policy.precedence:
        if outcome is in proposed:
            return Decision(line, version, id, outcome, all matched codes in order)
    raise internal invariant error  # unreachable for admitted valid policy and matches
```

Never select the first match as the outcome. A change in `reason_order` must not alter the priority. `URGENT_REVIEW` and `REVIEW` can both be proposed; `URGENT_REVIEW` must win regardless of the order in which conditions were checked. An invariant error indicates a software or admission defect; it is not a normal risk label.

### Pseudocode: batch processing

```text
admit and read bounded policy
parse and validate policy; stop on failure
admit and read bounded CSV; validate framing/header and count
parse physical rows into validated rows or explicit rejection reasons
seen_ids = empty set
records = empty list
counts = zero for each outcome
for row in physical input order:
    if row has a validation rejection:
        decision = rejection(row.line, policy.version, row.rejection_reason)
    else if row.transaction.id in seen_ids:
        decision = rejection(row.line, policy.version, DUPLICATE_ID)
    else:
        decision = evaluate(row.transaction, policy, row.line)
        add row.transaction.id to seen_ids
    append decision to records
    increment exactly one outcome count
verify total rows = evaluated + rejected
verify evaluated = routine + review + urgent_review = size(seen_ids)
verify record count, line ordering, and all result invariants
render bounded JSONL bytes; stop on limit violation
write and flush stdout; write and flush stderr summary
return 1 if rejected > 0 else 0
```

This is specification-level pseudocode. Use explicit runtime checks at trust boundaries and for final reconciliation; do not rely on `assert` to reject untrusted input (assertions can be disabled). Internal test assertions are appropriate in test code.

### Preconditions, postconditions and invariants

| Aspect | Statement |
|---|---|
| Policy precondition | Supported schema, exact integer threshold and valid immutable reason/priority sequences. |
| Domain precondition | Transaction satisfies grammar, type and range constraints; source line is valid. |
| Pure-rule postcondition | Exactly the matched codes in policy order, with no repeated codes; no external state changed. |
| Decision postcondition | For a valid unique row, priority is the maximum declared urgency among matches, or routine fallback. |
| Rejection postcondition | Exactly one primary reason; null transaction ID; no rule evaluation. |
| Batch invariant after k rows | Exactly k results, total counts sum to k, each evaluated ID is unique, and `seen_ids` equals the evaluated ID set. |
| Reproducibility invariant | Same admitted bytes and same policy/engine behavior yield the same decisions independent of wall clock. |
| Termination | At most 5,000 rows, four rule checks and three precedence candidates per evaluated row; no unbounded recursion/retry. |

**Why the batch invariant holds:** Initially zero rows have been processed, all counts and collections are empty. Each iteration adds one decision and increments one count. For rejected or duplicate rows, no ID is added. For valid first-seen rows, one previously absent ID is added and exactly one review outcome is recorded. Thus the properties are preserved. At the end, the processed prefix equals the complete input batch. The argument assumes no fatal exception; on failure the batch is not successfully completed.

### Small guided code example (not the full solution)

Write the expected Boolean results before running this illustrative fragment:

```python
def amount_matches(amount_paise: int, threshold_paise: int) -> bool:
    # Preconditions: both arguments are validated positive exact integers.
    return amount_paise >= threshold_paise

for value in (99_999, 100_000, 100_001):
    print(value, amount_matches(value, 100_000))
```

Expected output:

```text
99999 False
100000 True
100001 True
```

Change `>=` to `>` in a disposable copy and predict which result changes. Explain why this function is deliberately not the input-validation boundary. Restore the original comparison; then write independent cases at a different threshold. Do not copy this function into a final solution without a test and explanation.

### Worked state trace

| After line | Evaluated IDs count | Rejected | Routine | Review | Urgent review | Explanation |
|---:|---:|---:|---:|---:|---:|---|
| 2 | 1 | 0 | 1 | 0 | 0 | First routine case. |
| 3 | 2 | 0 | 1 | 1 | 0 | Inclusive boundary. |
| 5 | 4 | 0 | 1 | 2 | 1 | Three rules match but one outcome counted. |
| 7 | 6 | 0 | 1 | 4 | 1 | Six evaluated so far. |
| 8 | 6 | 1 | 1 | 4 | 1 | Invalid amount does not reserve T0007. |
| 9 | 6 | 2 | 1 | 4 | 1 | Unknown token rejected. |
| 10 | 6 | 3 | 1 | 4 | 1 | Duplicate rejected, count unchanged. |
| 11 | 7 | 3 | 2 | 4 | 1 | T0007 now evaluated. |
| 12 | 7 | 4 | 2 | 4 | 1 | Wrong width rejected. |
| 13 | 8 | 4 | 2 | 5 | 1 | Three reasons, one review outcome. |

Rows omitted between displayed steps are still processed. A reason count is not a transaction count: one valid transaction can trigger three reasons. If you later add reason-frequency statistics, make the denominator explicit and do not require frequencies to sum to evaluated rows.

## 11. Guided implementation and independent tasks

Use small milestones with a manual baseline before AI-assisted changes. Commit only your reviewed code and synthetic fixtures. Each milestone should produce a focused diff, a test or trace and an explanation. Keep tests and golden fixtures outside the package.

| Milestone | Guided work | Evidence before advancing |
|---|---|---|
| M1 — Contract | Reproduce the decision table, reason ordering, row rejection priority and fixture by hand. Write the acceptance criteria and ADR skeleton. | Expected outputs recorded before engine code. |
| M2 — Models and policy | Implement immutable data models and strict TOML admission. | Valid policy parsed; wrong types, bad order and unknown keys rejected; explain bool/int pitfall. |
| M3 — Rules | Implement one predicate at a time; add threshold and enumerated-domain tests. | All rule cases and 12 abstract combinations covered; rule functions have no file reads. |
| M4 — Engine | Resolve priority from matches; implement fallback, batch duplicate state and counters. | Golden outcomes match independently authored oracle; conflict and duplicate cases pass. |
| M5 — IO and CLI | Implement bounded read, physical framing, parsing, serialization, entry point and status. | Run baseline and header-only examples; confirm stdout/stderr separation and no input writes. |
| M6 — Failure and regression | Add malformed CSV/TOML, denied paths, cap boundaries, output failures, reason-order permutation and policy replay. | All negative cases have explicit results; defects fixed without changing expected behavior to fit implementation. |
| M7 — Handoff | Reproduce in clean environment, finish docs, record versions/hashes, perform no-AI change and technical defense. | Evidence manifest, test logs and actual acceptance decision. |

### Guided exercise: resolve a conflict on paper

For the baseline policy, take a valid transaction with amount 150,000, channel ONLINE and signal FLAGGED. List the four predicates as true or false, record the matched codes in `reason_order`, construct the proposed outcome set and choose the highest priority. Check the expected result at fixture line 5 only after writing your trace. Then move `FLAGGED_SIGNAL` to the last position in the policy reason order. The task is to predict the new reason list and justify why urgency remains unchanged. Compare with a direct engine test after implementation.

### Independent implementation challenge (no solution supplied)

1. Before looking at generated implementation code, implement `match_rules` and `evaluate` yourself using only the contract. Write a fresh set of threshold, conflict and unknown-signal tests from a decision table.
2. Ask a reviewer to choose a different threshold within the allowed domain and a different valid `reason_order`, with a fresh synthetic dataset and independently recorded oracle. Do not inspect the holdout expected outputs until after submitting your own prediction and implementation.
3. Without AI code generation, add a new synthetic regression case where two invalid fields compete and a later valid row uses the same ID. Explain rejection priority, ID reservation and the final counts.
4. On a disposable branch, deliberately introduce one off-by-one boundary defect or change precedence selection to first-match. Predict which tests should fail; run them, diagnose actual failures and restore the implementation. Do not modify the original oracle to make the mutant pass.
5. Write a small policy-change proposal (new version, scope, updated expected outcomes and rollback plan). Keep the four-rule core vocabulary unchanged unless a separate authorized contract change is approved.

Your reviewer should choose the holdout values and keep expected results separate from your implementation. If working alone, write and seal a fresh manual oracle before touching the implementation, then compare after the run; mark this as self-authored and not external independent review. Record any help received. An exercise already seen is not an unseen mastery assessment.

## 12. Testing and independent oracle

### Test strategy

`tests/test_engine.py` should exercise pure models/rules/evaluation, parameterized boundary cases, precedence, batch invariants and semantic equality against golden expectations. `tests/test_io_cli.py` should exercise bounded parsing, configuration errors, subprocess CLI behavior, status, output format, filesystem safety and isolated failure simulation. Use `tmp_path` for data copies; do not rewrite fixtures in place. Use the installed package and the actual command in at least one integration path. Do not substitute mocks for every real file operation.

Load `tests/golden/decisions.jsonl` as expected values, independently of implementation serialization. Compare object keys, values, types, record order, reason order, cardinality and counts. In Python equality `True == 1`; explicitly check integer and Boolean types where schema matters instead of relying only on dictionary equality. Reject malformed golden JSONL, duplicate keys, wrong schema or invalid output types. Then compare exact canonical bytes using the golden file with LF endings; a semantic match alone cannot establish serialization. The test must never call the engine to produce its expected data or regenerate snapshots automatically. The runtime must not read the golden file.

### Required scenario groups

Each group may contain several concrete parameterized cases. The table specifies expected behavior, not actual test results. Tests should cover every FR and NFR; add precise test IDs and evidence links in `acceptance-criteria.md`.

| Test group | Target | Expected behavior / oracle |
|---|---|---|
| T01 | Engine, model | Valid baseline policy and transaction construction; pure evaluation does not mutate either. |
| T02 | Engine, model | Reject direct `bool`, float, string amount, invalid ID/channel/signal, mutable or invalid policy sequences. |
| T03 | Engine | 99,999 / 100,000 / 100,001 paise with STORE/CLEAR → routine/review/review; exact reason codes. |
| T04 | Engine | At threshold 1 and maximum allowed threshold, exercise admitted boundary values; do not create out-of-domain values to call evaluation. |
| T05 | Engine | Exhaust all 12 abstract signal/threshold/channel combinations at baseline; expected outcomes and match sets from independent decision table. |
| T06 | Engine | FLAGGED + HIGH_AMOUNT + ONLINE → urgent, all three reasons. No first-match shortcut. |
| T07 | Engine | Reorder valid `reason_order` placing FLAGGED last; urgency unchanged, reasons reordered. |
| T08 | Engine | Explicit UNKNOWN → review, never silent clear; unknown plus high amount/online retains all matches. |
| T09 | Engine | No match → exactly `NO_RULE_MATCH`; no empty reason list or synthetic extra match. |
| T10 | Engine | Same valid ID repeated (identical and changed payload) → second rejected; first result retained. |
| T11 | Engine | Invalid row followed by valid same ID → valid row evaluated; invalid row with prior ID → field reason before duplicate. |
| T12 | Engine | All 12 fixture results, line order, exact types/reasons/version and 8/4 reconciliation against independently reviewed golden. |
| T13 | Engine/CLI | Changed threshold/version replay → 3 routine, 4 review, 1 urgent, 4 rejected; exact changed reasons and version. |
| T14 | IO | Empty file, wrong header, header duplicate/extra/missing columns, BOM and invalid UTF-8 → fatal before output. |
| T15 | IO/CLI | Header-only → empty stdout, zero summary, exit 0; final LF optional, LF/CRLF equivalents. |
| T16 | IO | Blank line, quotes, embedded control characters, bare CR, short/long width → exact rejection order. |
| T17 | IO | Invalid ID, Unicode digits, signed/zero/decimal/exponent/oversized amount, unknown channel, blank and arbitrary signal → exact reason. |
| T18 | IO | A row with invalid ID and amount fails ID first; malformed/framing errors take precedence over field errors. |
| T19 | IO | 256-byte content versus 257-byte content; use invalid but bounded field if necessary to prove first does not receive `ROW_TOO_LONG`. |
| T20 | IO/CLI | Byte caps (exact cap and cap+1); 5,000 rows admitted, 5,001 fatal; policy cap and output cap checked. Test helper/controlled injection for unreachable natural output cap. |
| T21 | IO/CLI | Invalid TOML, duplicate keys, unknown/missing keys, schema mismatch, bool/float threshold, zero/out-of-range → policy fatal. |
| T22 | IO/CLI | Invalid version, precedence permutation or duplicate, reason-order missing/unknown/duplicate/wrong type → policy fatal. |
| T23 | CLI | Missing files, denied path, absolute/parent path, symlink, directory and aliased files → stable error and no decisions. Skip only documented unsupported platform checks, not failures. |
| T24 | CLI | Bad invocation/abbreviated option → exit 2; help → exit 0; invalid policy with valid CSV never evaluates. |
| T25 | CLI | Baseline subprocess yields exact JSONL bytes, expected stderr summary, status 1; all-valid review/urgent-only batch exits 0. |
| T26 | CLI | Repeat run → same bytes/status; input and config hashes unchanged; golden file not accessed by runtime. |
| T27 | CLI | Inject read failure or simulated permission error → status 3, no completed records; actual safe real IO exercised separately. |
| T28 | CLI | Simulate stdout broken pipe/flush error, stderr failure, interruption; no successful completion claim. Record platform-specific exit limitations. |
| T29 | QA | Boundary and first-match mutants each killed by targeted tests; restore branch; fresh holdout predicts independently. |
| T30 | QA | Clean install, module import without IO, installed entry point and full test run; verify actual dependency/interpreter versions. |

For cap tests construct independent expected counts, not just “program did not crash.” To test exact input cap with a valid header but many padding rows, keep the total number of physical rows within 5,000 and expect row-level rejections as applicable. For exact policy cap use valid TOML plus legal comment padding. An output-cap test may need a smaller injected limit or direct bounded-render helper because the natural record schema and row cap make the default limit hard to reach; label that simulation. Do not expand resource limits or write huge files simply to force a failure.

### Regression and golden change control

Before making a policy change, record the original version and hashes. Independently calculate new expected decisions for the changed policy on a disposable copy; preserve baseline fixture tests. A formatting-only policy edit may change its raw hash, but should not change decisions if the version and semantics remain the same. For a semantic change, document why the policy changed, version it, review the new expectations and link approval evidence. Never overwrite `tests/golden/decisions.jsonl` with actual output, delete failing assertions, mock away real parsing, or claim a pass when tests were skipped. Use a separate reviewer or a precommitted oracle for unknown cases.

## 13. Performance, resource management, security and operational trade-offs

### Complexity analysis

Let B be total admitted CSV bytes, P policy bytes, n physical data rows, r fixed rule count (4), p priority length (3), u distinct evaluated IDs, and J rendered JSONL bytes. For this bounded grammar, parsing and validation take O(B + P) time (including bounded field checks); expected set membership/addition is O(1) per bounded key under typical hashing behavior, not a guaranteed adversarial bound. Pure rule evaluation costs O(r + p) per valid row if conditions and proposed outcomes are computed once. Batch evaluation is expected O(n(r + p)) and rendering O(J). Combined expected time O(B + P + n(r + p) + J), effectively linear in bounded inputs for this fixed policy. Do not count one match as a separate row or claim constant time merely because project caps are fixed.

The design materializes raw bytes, decoded input, row models, seen IDs, result models and rendered output. Space is O(B + P + n + u + J), treating bounded per-record fields and fixed policy as constants. Python object overhead and simultaneous representations increase actual memory beyond file bytes. It is not a streaming or constant-memory application. Use incremental processing in the later streaming project rather than hiding the cost here. Sorting reason labels lexicographically would violate the order contract; use the configured sequence.

### Measurement exercise

Create synthetic batches of 10, 100, 1,000 and 5,000 valid unique IDs, with a controlled distribution of signals/channels and amounts. Verify byte and row caps. Compare measured wall-clock time using `time.perf_counter()` for parsing plus evaluation plus rendering; run five repetitions after one warm-up in the same environment, retain all samples and report median and range. Time CLI end-to-end separately if useful; do not mix scopes. Use `tracemalloc` in a separate run to report peak traced Python allocations, not total process RSS or machine memory. Record interpreter, OS, fixture byte sizes, policy hashes and commands. Reconcile outputs at every size, otherwise a faster wrong implementation is not an improvement. No latency target or benchmark result is asserted in this brief.

| Trade-off | Chosen approach | Alternative and consequences |
|---|---|---|
| Determinism vs flexibility | Fixed pure rules and validated parameter file | Arbitrary dynamic rules need a safe DSL, policy admission and more review; not appropriate here. |
| Explainability vs first-match speed | All matches then precedence | Short-circuit first match may omit reasons or select wrong priority; four predicates are cheap. |
| Correctness vs permissive parsing | Narrow explicit CSV format | General CSV support needs multiline framing, more diagnostics and tests. |
| Atomic-like staging vs memory | Stage report before writing | Streaming can emit partial records before fatal input error; still cannot make stdout transactional. |
| Immutable models vs unstructured dictionaries | Frozen objects with explicit guards | Dictionaries simpler initially but can permit drift; annotations alone do not validate. |
| Batch duplicate policy vs update semantics | First valid ID wins within this batch | Last-wins or history-based dedup requires explicit correction semantics. |
| Golden byte tests vs semantic tests | Both | Exact bytes catch serialization changes; semantic tests localize domain defects. |
| Policy identity vs authenticity | Version and raw SHA-256 recorded | Signed provenance and distributed policy rollout deferred; hash is not authorization. |

### Threat and safety review

| Risk | Control | Required negative evidence |
|---|---|---|
| Arbitrary config execution | Parse TOML; exact schema; never evaluate expressions | Invalid policy containing unsupported string/keys rejected. |
| Invalid/unknown input treated as clear | Explicit allowlist and unknown signal rule | `UNKNOWN` review; `MAYBE` rejection. |
| Boundary error | Inclusive comparison and exact integer units | At/either side tests and mutant failure. |
| Priority bypass | Priority order admission; all matches | Reordered reason list does not change urgency; invalid priority refused. |
| Duplicate double counting | Batch-local set after validation | Identical/conflicting duplicates and invalid-first cases. |
| Sensitive file access | Synthetic local root, path/type/size checks | Safe denied fixtures and unchanged input hashes; no actual private data. |
| Resource exhaustion | Cap bytes/rows/record length, finite loops | Limit-boundary cases and measured behavior. |
| Diagnostic leakage | Controlled reason codes and line numbers only | Malformed string does not appear in normal error output; argparse usage may echo invalid user-supplied arguments, so never place secrets in arguments. |
| Oracle tampering | Separate expected files, precommit, independent review | Mutants rejected; golden hash unchanged after ordinary test run. |
| Output misuse | Clear training labels and exit contract | Documentation and consumer test reject incomplete output. |

No adversarial security certification or financial compliance is claimed. Do not pass live inputs to a coding assistant. Review dependency names, installation commands and generated diffs before executing them; stop on unexpected network, filesystem or privilege requests.

## 14. Reproducibility, deliverables and acceptance gates

### Runbook checklist

Before running: verify project root, clean workspace, authorized synthetic paths, environment and installed package, policy version/hash and expected fixture. After running: inspect exit status first, then the summary and exact row counts; compare results only with the oracle for the same policy. If status is 1, inspect rejection line numbers in the local synthetic source; do not call it a clean batch. If status is 2, correct arguments. If status is 3 or 130, treat any output as unconfirmed, investigate safe diagnostics, and rerun only after resolving the cause. Preserve original inputs; repair or create a reviewed copy rather than silently mutating data. No automatic retry or downstream action is performed. Re-running is safe for application state in this read-only design, but shell output redirection can still overwrite files; use fresh output destinations. Do not infer cross-batch deduplication or actual financial idempotency from repeatable decisions.

For a policy replay, retain the old config and expected outputs, version the new policy, compare the documented delta, and restore the original version using a reviewed disposable copy if rollback is required. Record both hashes, commands and status. Clean up only the disposable artifacts you created after retaining sanitized evidence; do not use destructive recursive shell commands on unknown paths.

### Deliverables and evidence record

Complete the 17 repository leaf files in Section 6 under their exact names. This brief is the eighteenth companion deliverable, not a substitute for those files. No additional required repository paths are imposed. Store the following evidence in the approved evidence location or link it from `acceptance-criteria.md`, without altering the required tree or inventing approval records.

| Record | What to retain |
|---|---|
| Build provenance | Source commit/revision, interpreter/OS, build backend, resolved test/build dependencies, install command. |
| Input identity | Exact fixture path within sandbox, byte size, SHA-256; synthetic-data declaration. |
| Policy identity | Schema/version, raw SHA-256, threshold, order and approval/decision record reference. |
| Oracle identity | Golden fixture SHA-256, authoring date before implementation, author/reviewer, decision table and review status. |
| Actual run | Command, timestamp (in evidence only), actual exit code, stdout/stderr, row reconciliation and comparison result. |
| Automated tests | Actual full test command and output, counts, failures/skips and explanation, not only pass screenshot. |
| Negative and mutation tests | Actual failing test before fix, isolated diff, recovery and retest. |
| Performance | Fixture sizes, samples, median/range and measurement scope; no unmeasured claims. |
| Independent work | Manual reasoning, no-AI diff, holdout custody and actual result, help disclosed. |
| Residual risks | Known limitations, unresolved defects, owner, remediation/retest and gate outcome. |

`architecture-and-decisions.md` should capture at least the bounded input format, exact money units, immutable policy, explicit priority, unknown-signal behavior, duplicate policy, golden protection and output failure semantics. `README.md` links to this brief, commands and runbook. `runbook.md` documents safe operations. `acceptance-criteria.md` links requirements to exact tests and actual evidence. Review with the approved architecture, project README, security, test and completion templates; do not replace them with invented rules.

### Six conjunctive acceptance gates

All applicable gates must pass; a score cannot compensate for a safety, correctness or evidence-integrity failure. These are proposed project-specific criteria, subject to the approved stage governance.

| Gate | Measurable pass criteria | Veto example |
|---|---|---|
| G1 — Admission and design | Prerequisites demonstrated; policy/data/model/priority contracts and ADR reviewed; all original repository files present. | Missing prerequisite evidence or incompatible approved standard. |
| G2 — Functional correctness | Baseline 12/8/4; 2 routine, 5 review, 1 urgent; exact golden reasons and line order; policy replay 3/4/1; all 12 abstract cases pass. | Threshold or conflict defect; incorrect unknown handling. |
| G3 — Failure, security and privacy | Required malformed/duplicate/config/path/cap tests pass; source and policy unchanged; no real data; no clean status on fatal failure. | Real customer data, unsafe write, silent fallback or incomplete result accepted. |
| G4 — Reproducibility and quality | Actual compatible environment, clean install, entry point, deterministic repeat, full test logs and reviewed code. | Test deletions, unsupported dependency or unverified interpreter compatibility. |
| G5 — Independent mastery | Manual oracle, new holdout, independent no-AI change/debugging and oral/written defense; actual results documented. | Expected outputs regenerated from code or learner cannot explain the decision flow. |
| G6 — Documentation and handoff | All repository docs accurate, requirements traceable, limits/operations recorded; reviewer accepts evidence or records unresolved blockers. | Unsupported production/financial claims, missing records or outstanding mandatory defects. |

An illustrative learning rubric (not a replacement for approved gates): requirements/decision table 15, models/config 15, rules/precedence 20, IO/reconciliation 15, tests/independent oracle 20, documentation and defense 15, total 100. Suggested mastery threshold 85/100 **and** all mandatory gates; use the approved rubric if different. Do not award points without observable evidence. The learner's status remains not assessed until the exercises and tests are actually completed.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Investigation and remedy |
|---|---|---|
| Exactly-threshold transaction routes routine | Used `>` instead of `>=`, or mixed rupees and paise | Check units and direct boundary predicate; add below/equal/above regression. |
| Flagged plus high amount routes review | First-match outcome or sorted labels | Inspect full match set and explicit priority; test reason-order permutation. |
| Some matching reasons missing | Short-circuit `elif` chain or overwrote list | Evaluate each independent predicate; inspect match collection. |
| Blank signal treated as UNKNOWN | Imputed missing value | Separate data contract from business condition; reject arbitrary/missing token. |
| Invalid row prevents later valid transaction | ID reserved before validation | Add seen ID only after valid evaluation; trace both rows. |
| Counts exceed row total | Counted reasons instead of outcomes | Increment exactly one outcome per record; verify partition. |
| Boolean threshold accepted | Used `isinstance(x, int)` alone | Require exact integer at policy boundary and test true/false. |
| JSONL comparison passes but wrong field types | Python numeric equality or loose parser | Validate exact types, keys, order and bytes. |
| Header-only input appears malformed | Confused no data with no header | Treat admitted header plus zero rows as valid empty batch. |
| Last row missing or extra blank rejection | Incorrect split/terminal LF handling | Trace LF/CRLF/no final LF and explicit blank lines. |
| Config change has no effect | Hardcoded threshold or stale global | Pass policy explicitly; compare exact replay and hashes. |
| Test passes with wrong engine | Expected file overwritten or imported engine used as oracle | Restore reviewed oracle, run mutation drill and use fresh independent cases. |
| `ModuleNotFoundError` | Src-layout package not installed in active env | Check interpreter and install metadata; do not patch `sys.path` in production code. |
| Output exists after fatal run | stdout failure or shell redirection | Inspect status and expected count, discard unconfirmed output, diagnose on disposable copy. |
| CLI error exposes raw row | Printed exception or record directly | Map expected errors to controlled reason codes; test leakage without secrets. |

Debug systematically: reproduce the smallest failing case, write expected behavior before editing, isolate admission/rules/engine/serialization, record hypothesis and actual observation, fix the narrow defect and rerun focused plus full regression tests. Preserve golden data and previous policy. If an AI assistant suggests deleting assertions, broad exception swallowing, coercing unknown values or lowering priorities to make tests pass, reject the suggestion and explain the violated invariant.

## 16. Mastery review and handoff

Answer without reading implementation code or asking an AI to generate the response. Use a fresh dataset and threshold selected after studying the baseline.

1. What is the difference between a review rule, a policy, a reason code and a golden oracle?
2. Why does an unknown signal trigger review while an unrecognized token is rejected? What does `ROUTINE` not mean?
3. Explain the threshold in paise, its inclusive boundary, and the dangers of converting via `float`.
4. Trace a multi-match case and prove that changing reason order cannot change the outcome.
5. Explain how a validated policy prevents ambiguous precedence, and why a version label alone is insufficient to identify content.
6. Trace a malformed row, valid row and duplicate using the set invariant. Explain why the batch does not enforce cross-batch identity.
7. Explain the difference between a row rejection, a fatal configuration error and a review outcome; give the associated CLI status and output guarantees.
8. Draw the component/data-flow diagram from memory and explain how pure evaluation can be tested without file access.
9. Derive time and space complexity and identify the main materialized structures. Explain why the project is bounded but not constant-memory.
10. Show an independent test that detects a boundary or precedence mutation. Explain why copying actual output to expected output invalidates the test.
11. Describe how to replay under a new policy and reconcile decisions and counts without modifying original files.
12. State the privacy and operational limitations, including why the toy outputs must not be used for financial decisions.

### Independent final assessment

In a clean authorized workspace, demonstrate installed CLI behavior on a fresh synthetic fixture with a new approved training policy, an exact-threshold case, at least one conflict, one recognized unknown signal, one invalid field and a duplicate. The reviewer (or sealed self-authored oracle before implementation) provides expected results independently. Predict outcomes, reason order, rejection priority and counts; implement the small change without AI; run tests; diagnose one introduced failure; restore and reproduce. Submit actual evidence and explain what remains unverified. No full solution to the fresh assessment is included in this brief. If a mandatory test fails, record the failure, revisit the owning lesson and retest with a different case before marking mastery complete.

### Handoff

Use this specification to implement the matching repository in the approved order. Reuse the exact-money and parsing concepts from Projects 01 and 03 and the diagnostic discipline from Project 02. The next stage-level brief, [05-inventory-management-system.md](05-inventory-management-system.md), extends modelling to persistent state transitions and service/repository separation; do not automatically transfer the duplicate or policy semantics to inventory. Later data/ML/AI disciplines deepen governance, deployment and evaluation. This project demonstrates foundational deterministic rule reasoning only after actual acceptance evidence; it does not confer production readiness or financial domain expertise.
