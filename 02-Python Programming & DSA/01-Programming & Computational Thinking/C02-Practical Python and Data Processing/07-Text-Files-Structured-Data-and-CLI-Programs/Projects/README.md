# Module 07 — Projects

## CSV-to-JSON CLI with Malformed Record Handling

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 07-Text-Files-Structured-Data-and-CLI-Programs  
> **Directory:** Projects/  
> **File:** README.md — category position 28/88; module position 14/18  
> **Baseline:** CPython 3.13; standard library only  
> **Project effort:** Approximately 8–12 hours, including independent verification; progress by demonstrated mastery, not time spent.

This is the **project orientation and navigation document**, not the module landing page and not a completed code repository. Read it before starting the assignment; use it to plan work, locate requirements, collect evidence and review your progress after the lab.

## 1. Project index and purpose

| Project | Specification | Intended result | Learner status |
|---|---|---|---|
| 01 — CSV-to-JSON CLI with malformed record handling | [Full project specification](01-csv-to-json-cli-with-malformed-record-handling.md) | Independently implemented, bounded local ETL CLI with validated output and reproducible tests | Not assessed |

There is exactly one required project in this directory. Its specification defines the normative baseline contract (F01–F12), implementation milestones (M1–M7), public acceptance harness, independent verification matrix (T01–T32) and acceptance gates (A1–A8). If a shorthand instruction here is unclear, consult the corresponding section of that specification before implementing. Do not invent an alternative contract or change test expectations to accommodate incorrect behavior.

The program models a downstream data-ingestion utility. It extracts order records from CSV, converts valid fields into typed Python objects and loads those objects into a JSON array. It must distinguish recoverable, individually invalid records from failures that make the rest of the input untrustworthy. It must never silently discard valid data, overwrite a previous report or falsely announce a completed scan.

### Learning objectives

By completing the project independently, you should be able to explain the path from raw input bytes to decoded CSV fields and typed JSON values; design validation and recovery policies; bound input and retained state; resolve settings; implement a portable, testable CLI; preserve files; and defend the observed behavior using tests and reproducible evidence. These are transferable foundations for data engineering, software engineering, ML dataset preparation and AI inference-data processing, not a claim that the small utility is production-ready.

## 2. Prerequisites and lesson navigation

Complete Module 06 (exceptions, validation and resource management), C01 programming fundamentals (strings, dictionaries, lists, sets, branches, loops and functions), and terminal navigation before implementing the converter. Complete all twelve Module 07 lesson activities. The entry diagnostic in [project specification §3.1](01-csv-to-json-cli-with-malformed-record-handling.md#31-entry-diagnostic-before-coding) must be attempted independently; revisit the relevant lesson when an answer or demonstration is uncertain.

| Study order | Lesson | Apply before or during the project |
|---:|---|---|
| 1 | [01 — Reading and writing text files](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md) | Context managers; file modes and source preservation |
| 2 | [02 — pathlib and portable paths](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md) | Working-directory awareness and path objects |
| 3 | [05 — Encodings and newlines](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md) | Strict UTF-8, raw bytes and newline preservation |
| 4 | [12 — Safe paths and untrusted input](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md) | Narrow name allowlist, links, staged/exclusive creation |
| 5 | [03 — CSV files](../SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md) | Real parsing, exact headers, field shape and business validation |
| 6 | [04 — JSON and serialization](../SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md) | Typed JSON array and strict configuration parsing |
| 7 | [10 — Streaming files and large-file safety](../SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md) | Byte/record budgets and state-growth analysis |
| 8 | [11 — JSONL and incremental records](../SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md) | Framing, rejection isolation and completed-scan accounting (JSONL is not the required output format) |
| 9 | [06 — argparse](../SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md) | CLI token contract, choices, help and required arguments |
| 10 | [07 — Standard streams and exit codes](../SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md) | Separate stdout/stderr and caller-visible status |
| 11 | [08 — Logging versus print](../SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md) | Fixed safe messages, aggregate warnings and thresholds |
| 12 | [09 — Environment configuration and validation](../SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md) | Typed settings, presence, precedence and invalid overrides |

The embedded test harness introduces a small amount of `unittest` and `subprocess` usage. Follow the explanations in the project rather than treating full Module 09 test engineering as an already satisfied prerequisite. Module 08 owns deeper environment management. Review its relevant setup guidance if your interpreter is not ready. Modules 14, 15, 17, 18 and 21 own deeper standard-library, binary processing, hardened security, observability and profiling topics; none is a new mandatory project feature.

## 3. Setup and working artifacts

Use an existing trusted Python 3.13 installation, a local terminal and a text editor. Check the interpreter:

```bash
python --version
```

Use `python3` or `py -3.13` consistently instead if that is how your environment exposes the required interpreter. Record the actual interpreter version, OS and shell in your evidence. No pip installation, third-party package, notebook, database, network, GPU, cloud account or administrator access is required. Use `csv`, `json`, `pathlib`, `argparse`, `os`, `sys`, `logging`, `tempfile` and `io` as needed; the verification harness uses `unittest` and `subprocess`.

Create a fresh, private, learner-controlled scratch directory outside the curriculum tree. Verify the current working directory before running any file operation. Do not work in a shared, symlinked, synchronized or production directory. The suggested implementation layout from [§4.1](01-csv-to-json-cli-with-malformed-record-handling.md#41-learner-owned-implementation-layout) is:

```text
csv-json-workspace/
├── convert_orders.py
├── test_acceptance.py
├── test_independent.py
├── orders.csv
├── settings.json         # optional synthetic configuration
└── evidence/
```

These are **proposed learner-owned files**, not existing curriculum files. Your task is to implement `convert_orders.py`, copy the public test harness from §15 and author your own additional tests. Generated reports belong in this workspace. Do not add these files to `Projects/` in the canonical curriculum. There is no prebuilt converter to download from this index.

## 4. Contract at a glance

Use the detailed [input contract (§6)](01-csv-to-json-cli-with-malformed-record-handling.md#6-input-and-application-data-contract), [budgets and paths (§7)](01-csv-to-json-cli-with-malformed-record-handling.md#7-resource-budgets-and-path-rules), [CLI configuration (§8)](01-csv-to-json-cli-with-malformed-record-handling.md#8-cli-and-configuration-contract) and [output/recovery contract (§9)](01-csv-to-json-cli-with-malformed-record-handling.md#9-output-diagnostics-and-recovery-policy) when implementing. The following is a checklist, not a replacement for the specification.

| Boundary | Baseline rule |
|---|---|
| CSV format | Strict UTF-8 without BOM; exact parsed header `id,qty`; comma/double quotes; `DictReader(strict=True)` with newline-preserving input |
| Identifier | 1–16 ASCII characters, first lowercase letter, remaining lowercase letters or digits; first accepted occurrence wins |
| Quantity | 1–4 ASCII digits, integer 0–1000; leading zeros allowed, no sign or whitespace |
| Recovery | Strict by default; quarantine counts independently framed invalid records without storing raw rejected payloads; unrecoverable grammar failure fatal in either mode |
| Reasons | One primary reason in order: `shape`, `id_format`, `qty_format`, `qty_range`, `duplicate_id` |
| Budgets | Input 65,536 raw bytes; config 2,048 bytes; default 100/max 1,000 yielded data records; output 37,002 bytes including LF |
| Paths | Authorized private current directory; simple allowlisted `.csv`/`.json` filenames; detectable link and regular-file checks; no overwrite |
| Settings | Defaults → config → environment → CLI per key; validate every supplied recognized layer, even overridden values |
| Output | Compact JSON array file in acceptance order, exact final LF; stdout JSON summary on completed conversion; stderr diagnostics |
| State | Bounded snapshot, accepted list and accepted-ID set; not constant-memory streaming |

Blank data lines ignored by the parser are not counted; complete final CSV records without a newline are allowed. A quoted multiline record may parse correctly and still fail domain validation. Do not apply JSONL's mandatory-final-LF exercise policy to this CSV file. Never split on commas or physical newlines to replace CSV parsing.

### CLI and configuration quick reference

```text
python convert_orders.py INPUT -o OUTPUT [--config SETTINGS.json]
    [--mode strict|quarantine] [--row-limit N]
    [--log-level DEBUG|INFO|WARNING|ERROR|CRITICAL]
```

The brackets and vertical bars are usage notation, not literal command arguments. The file output is required; stdin/stdout data mode and `--force` are outside the baseline.

| Setting | Default | Environment key | CLI option |
|---|---|---|---|
| `row_limit` | 100 | `ROW_LIMIT` | `--row-limit` (1–1000) |
| `mode` | strict | `ORDER_MODE` | `--mode` (strict/quarantine) |
| `log_level` | INFO | `ORDER_LOG_LEVEL` | `--log-level` (five uppercase levels) |

The optional config is a bounded, flat JSON object with these three keys only; duplicate keys, unknown keys and invalid values fail. No automatic `.env` loading and no `dry_run` setting. Missing settings inherit from the preceding layer; invalid explicit settings do not. Use the precise type and error-status rules in §8.2.

## 5. Recommended implementation sequence

Follow [§12 — milestones](01-csv-to-json-cli-with-malformed-record-handling.md#12-step-by-step-implementation-milestones), [§13 — guided activities](01-csv-to-json-cli-with-malformed-record-handling.md#13-guided-implementation-activities) and [§14 — independent tasks](01-csv-to-json-cli-with-malformed-record-handling.md#14-independent-implementation-tasks).

| Milestone | Focus | Evidence before advancing |
|---|---|---|
| M1 | Contract, argument parser, settings and filenames | Help, invalid invocation, valid/invalid precedence cases |
| M2 | Bounded input, decoding and CSV parsing | Parser probe, quoted and ragged rows, broken quote failure |
| M3 | Record validation, duplicate tracking, limits and accounting | Strict/quarantine traces and reason oracle |
| M4 | JSON serialization, staging and exclusive publication | Exact output, no overwrite and injected copy-failure cleanup |
| M5 | Orchestration, streams, statuses and logging | Real CLI runs with clean/invalid data and secret-marker check |
| M6 | Public tests, independent tests and remediation | Normal/optimized transcripts, boundary and fault evidence |
| M7 | Independent defense and change challenge | Explanation, new tests, isolated quantity-limit variant |

First work through the small guided probes (G1–G3); then implement independent tasks I1–I3. Plan function boundaries for settings, reading, parsing, validating, publishing and reporting before coding. Run a small targeted test after each change, keep earlier cases passing and document why a defect occurred. Use the graduated hints only after attempting a solution. Do not treat a skeleton or a copied converter as completion.

## 6. First manual run — expected behavior

Only after creating your own converter, run it in the private workspace. Use synthetic fixtures and a disposable shell. For the exact expected results below, the three recognized environment variables must be absent or have the baseline values `ROW_LIMIT=100`, `ORDER_MODE=strict`, and `ORDER_LOG_LEVEL=INFO`, respectively; do not supply a config file. An invalid inherited value must still fail under the specified precedence policy. Do not print or clear the whole environment.

Create the canonical 20-byte fixture exactly as described in [§10.1](01-csv-to-json-cli-with-malformed-record-handling.md#101-create-a-manual-fixture-safely). This displays its content (each line ends in LF):

```csv
id,qty
a,3
b,-1
c,2
```

Use the specification's exclusive binary creation fragment rather than overwriting an existing `orders.csv`. Run these commands separately, with fresh output names:

```bash
python convert_orders.py --help
python convert_orders.py orders.csv -o report.json --mode quarantine
python convert_orders.py orders.csv -o strict.json
```

Expected quarantine output file (`report.json`, exactly 40 bytes including final LF):

```json
[{"id":"a","qty":3},{"id":"c","qty":2}]
```

Expected stdout object (key order is immaterial; line terminator may be platform-dependent):

```json
{"total":3,"accepted":2,"rejected":1,"reasons":{"qty_format":1},"complete_scan":true,"settings":{"row_limit":100,"mode":"quarantine","log_level":"INFO"}}
```

With the suggested default logger format, stderr contains start, one aggregate warning `rejected=1` and completion events. Status is 3. Strict mode with default settings instead stops at record 2: status 1, empty stdout, no newly published `strict.json`; the fatal diagnostic includes `strict_qty_format observed=2 accepted=1 rejected=1 complete_scan=false`. Both runs preserve the input bytes. These are expected oracles, not your observed results.

| Status | Meaning |
|---:|---|
| 0 | Completed without rejects; help also returns 0 but prints help instead of a result |
| 1 | Fatal ordinary processing or I/O failure; may leave a published result if stdout delivery fails, or an incomplete owned target if cleanup fails |
| 2 | Argument-token/usage error |
| 3 | Completed quarantine conversion with rejected records; the JSON result is valid but the caller must intentionally accept this status |

Inspect the status immediately after each invocation (`echo $?` in Bash; `$LASTEXITCODE` in PowerShell; `echo %ERRORLEVEL%` in cmd.exe). On nonzero outcomes consult §9 for exact failure/delivery behavior, not simply file existence. Unexpected interpreter/shutdown failures may yield other statuses. The test harness captures status directly. Avoid shell redirection into an existing file: the shell can truncate it before the converter runs.

## 7. Practical safety and recovery checklist

- Use only private, stable scratch directories and synthetic inputs; never request elevated privileges for the link tests. Apply the complete filename, reserved-device, link and regular-file checks in §7.2; lexical checks alone do not provide race-free confinement.
- Bound raw byte reads before strict UTF-8 decode. Count rejected records toward row limits; on incomplete scans report only observed progress. The extra yielded row at a row-limit failure is observed but not classified.
- Preserve source and existing target bytes. Stage validated output, create the final target exclusively (`xb`) and clean up only a partial entry created by your invocation. Never fall back to truncation, silent replacement or deleting an existing report.
- A staged copy is not an atomic transaction or crash-durability guarantee. Cleanup can fail; output delivery can fail after a valid report is published. Record these outcomes and follow §9.4 before retrying with a new name.
- Use fixed diagnostic categories, bounded counts and the synthetic secret marker `SYNTHETIC_SECRET_42` only. Do not log raw rejected fields, unvalidated argument values, environment dumps or credentials. Use fresh fixtures for faults and deliberate defects.

An expected negative case passes its test only when the documented failure behavior is observed (including the required absence or preservation of output). A failed assertion, timeout, skipped mandatory check or unexplained status is not a passing verification. Diagnose the cause and retain evidence before remediation. Optional native-platform checks unavailable without privileges must be marked unsupported; do not claim broader compatibility from them.

## 8. Testing and independent verification

The public harness is in [§15](01-csv-to-json-cli-with-malformed-record-handling.md#15-public-executable-acceptance-harness). Copy it unchanged into `test_acceptance.py` in your scratch repository. After writing your own converter, run:

```bash
python -m unittest -v test_acceptance
python -O -m unittest -v test_acceptance
```

The baseline expectation is 15 passing public test methods in each mode. The harness creates private temporary directories, launches real child processes with a 10-second timeout and captures output channels separately; optimized mode is forwarded to children. Required runtime validation must not rely on `assert`, which CPython can remove in optimized mode. These are contract tests, not a reference implementation. If the script is missing or incomplete, failures are expected.

Author at least ten additional independent tests and cover every remaining applicable check in the [T01–T32 verification matrix (§16)](01-csv-to-json-cli-with-malformed-record-handling.md#16-independent-verification-matrix). After creating `test_independent.py`, run both suites together (these are recommended equivalent invocations):

```bash
python -m unittest -v test_acceptance test_independent
python -O -m unittest -v test_acceptance test_independent
```

Check clean/invalid input, quoted comma and multiline fields, ragged rows, duplicate IDs, exact and over-budget bytes/rows/config, maximum-size JSON, invalid CLI and lower settings, links where supported, no overwrite, source preservation, severity and secret-marker omission, injected write/cleanup/delivery failures and unexpected programming errors. Use independent expected arrays and reason counts, not your own validator to compute the oracle. Distinguish actual OS behavior from simulated I/O failure. For a completed scan verify `total == accepted + rejected`, sum of reason counts equals rejected, array length equals accepted, exact types, unique IDs and accepted input order.

Perform the two required deliberate-defect tests (§16.2), one for correctness and one for safety, in isolated disposable copies. Detect each defect for the intended reason, restore the baseline and rerun both suites. Do not weaken tests, fabricate output or use mocks as evidence of actual subprocess or filesystem execution.

## 9. Deliverables, acceptance and independent mastery

Use [§19 — deliverables and measurable acceptance](01-csv-to-json-cli-with-malformed-record-handling.md#19-deliverables-evidence-and-measurable-acceptance) as the checklist for your submission. Expected artifacts are your converter, the unchanged public harness, independent tests, synthetic fixtures/generation rules, real CLI outputs and statuses, configuration and safety evidence, engineering notes and independent defense. For every run record actual environment, command, fixture, expected and observed behavior, source preservation, cleanup and pass/fail/skip status. Keep raw real data and secrets out of evidence.

| Gate from §19.1 | Evidence required | Current learner result |
|---|---|---|
| A1 — Prerequisites | Independent entry diagnostic and remediated gaps | Not assessed |
| A2 — Schema and parsing | Real CSV parsing, exact header, domain and duplicate checks | Not assessed |
| A3 — Recovery/accounting | Both modes, valid-row preservation, complete/incomplete counts | Not assessed |
| A4 — Limits and resources | Exact/+1 byte and row boundaries, config, max output and resource lifetime | Not assessed |
| A5 — Output safety | Exact valid output, preserved source/target, owned-partial cleanup | Not assessed |
| A6 — CLI and diagnostics | Help, statuses, precedence, channel separation, severity, marker omission | Not assessed |
| A7 — Verification | Public/independent suites in both modes, defects detected, regression restored | Not assessed |
| A8 — Maintainability and defense | Own explanation, traced failure, independent change and trade-offs | Not assessed |

All applicable mandatory gates must pass; a critical failure cannot be averaged away. A passing public harness is necessary but insufficient. Complete the ten teach-back questions and independently implement the quantity-limit change from 1000 to 500 in a separate branch or copy, with tests at 500 and 501, preserving zero and other baseline behaviors. Keep the original contract and tests intact. See §19.2 for the exact challenge.

Attempt the converter without AI-generated solution code. Concept clarification or graduated hints may be used and documented. After your attempt, independently verify AI review suggestions with documentation and targeted tests; do not accept claims of test success without inspectable execution. Be able to defend every important branch and state structure without assistance. Reading this index or generating project documentation is not evidence of independent programming ability.

## 10. Status and learner-owned evidence index

| Item | Current status |
|---|---|
| Project specification | Available as reviewed curriculum candidate; formal freeze pending |
| Project README | Orientation available; not a learner submission |
| Actual implementation | Not supplied for assessment |
| Actual learner workspace / repository link | Pending learner-provided location |
| Test and acceptance evidence | Not supplied for assessment |
| Independent mastery | Not assessed |
| Module completion | Not assessed; separate completion gate required |

In your own learner-owned notes, complete this index after attempting the project. Use a safe repository-relative link or authorized private location, not an invented URL or a credential-bearing link. Only update the canonical project index if authorized; frozen curriculum files must remain unchanged otherwise.

```text
Attempt date:
Learner-owned implementation location/link: pending
Baseline version or identifier:
Python version / OS / shell:
Prerequisite evidence:
Public normal / optimized transcripts:
Independent normal / optimized transcripts:
Fixture and expected/actual result evidence:
Configuration precedence and safety evidence:
Mutation / restoration evidence:
Independent change / teach-back evidence:
A1–A8 outcomes and evidence locations:
Skipped checks, blockers, remediation and limitations:
Learner status (not assessed / in progress / blocked / submitted for review / accepted with evidence):
Next action:
```

After project acceptance, follow the Module 07 completion gate when it becomes available. The planned module-level `README.md`, `completion-gate.md`, `practice-questions.md` and `roadmap-Text-Files-Structured-Data-and-CLI-Programs.md` are separate scheduled documents, not files supplied by this project index. The next document in the design sequence is the module-level `README.md`; its creation does not certify that you have completed this lab. Later projects reuse this foundation for personal-expense ledger, log investigation/reliability and data-quality transformation pipelines.
