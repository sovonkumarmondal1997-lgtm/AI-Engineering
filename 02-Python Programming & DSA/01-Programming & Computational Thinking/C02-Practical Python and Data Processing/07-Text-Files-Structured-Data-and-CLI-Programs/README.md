# Module 07 — Text Files, Structured Data, and CLI Programs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Document:** Module-root `README.md` — category position 29/88; module position 15/18  
**Teaching baseline:** Python 3.13; standard library only  
**Audience:** Beginner to intermediate, after the C01 programming foundations and Module 06.

Read this page first, before studying the lessons. It explains what to learn, in which order, how to practise and what evidence to collect. The [project index](Projects/README.md) serves a different purpose: it guides implementation of the integrated project after the lessons. Neither README is a completed program or a certificate of mastery.

## 1. Module overview and objectives

A program that works with a hardcoded list is useful for learning algorithms. A program that accepts a real file, interprets its representation, checks its data, handles failures and produces a result that another process can consume is the next engineering step. This module builds that capability in a private local environment.

The parent category develops practical Python data-processing skills on top of computational thinking. Module 06 introduced exceptions, validation and resource management. Module 07 applies those principles to files, structured records and command-line interfaces (CLIs). The main objective is to build **portable, safe data-processing utilities with predictable behavior**, not to operate a production data platform or train a machine learning model.

A record is one logical unit of data, such as an order. A file contains bytes; a text decoder interprets those bytes as characters. A parser interprets the structure of those characters, while application validation determines whether a parsed record satisfies the application's rules. These boundaries have different failure modes. The complete program must define what happens at each one.

```text
Configuration and command arguments
                |
                v
 Authorized input -> bounded read -> decode -> parse -> validate
                                                        |
                                      valid records ----+---- rejected records
                                            |                        |
                                      transform               count/reason
                                            |                        |
                                    verified publication <----------+
                                            |
                        machine-readable result, diagnostics, exit status
```

This is a conceptual flow, not a promise of a particular storage or publication mechanism. The integrated project defines its own precise file and failure contracts. Fatal framing or configuration failures stop processing before a new result is published; failures during or after publication require the separate recovery policy in the project specification.

### 1.1 Observable exit outcomes

By the end of this module, you should be able to demonstrate, independently:

1. Read, write and append to text files with explicit encoding and context-managed resource lifetime, choosing exclusive creation where overwriting is not authorized.
2. Construct portable paths, explain the current working directory, and handle filesystem failures without treating path inspection as a complete security boundary.
3. Round-trip multilingual text, distinguish characters from encoded bytes, and explain LF/CRLF and decoding failures.
4. Validate user-supplied filenames in a controlled workspace and explain the limits of containment, link checks and staged publication.
5. Parse and write actual CSV records, including quoted fields and multiline fields; distinguish structural and semantic validation.
6. Serialize and deserialize JSON, validate nested data and identify lossy type conversions and permissive parser behavior.
7. Process records incrementally with explicit input, record and accumulator limits; explain why streaming alone is not a memory guarantee.
8. Process JSON Lines records, isolate malformed complete records where framing permits, and reconcile completed scans.
9. Build a testable argparse interface with help, argument conversion and explicit validation.
10. Preserve the separation between stdout, stderr and exit status; use shell-aware redirection and explain pipeline failure behavior.
11. Configure logging deliberately, choose severity appropriately and prevent sensitive data from reaching diagnostics.
12. Resolve configuration with explicit precedence, typed values and secret-free reporting.
13. Integrate these skills into the CSV-to-JSON CLI project, verify it against public and independently authored tests, and defend your implementation without relying on AI-generated explanations.

The introductory applications are local ETL (extract, transform, load), dataset preparation, inference-log processing, backend automation and reproducible reporting. No database, network service or distributed architecture is required at this stage.

## 2. Entry requirements and diagnostic

Do not assume a module is complete merely because its number precedes this one. The original category roadmap establishes the following prerequisites.

| Prerequisite | What you need to know | Independent entry check |
|---|---|---|
| C01 — Computational Thinking and Program Design | Inputs, outputs, rules, decomposition and dry runs | Describe a function that counts valid quantities before coding it. |
| C01 — Python Core Language and Data Types | Strings, integers, Booleans, lists, dictionaries, sets and basic conversions | Distinguish the string `"3"`, the integer `3` and the Boolean `True`. |
| C01 — Control Flow and Iteration | Branches, loops, iteration and termination | Count accepted and rejected values in a small list without storing all intermediate results. |
| C01 — Functions, Scope and Functional Programming | Parameters, return values, local state and imports at basic usage level | Write a small validation function and call it on several inputs. |
| C01 — Problem Solving, Collections and Algorithmic Habits | Collections, lookup, accumulation and boundary cases | Track repeated identifiers using a set and explain what state grows. |
| Module 06 — Exceptions, Validation and Resource Management | Explicit errors, useful exceptions, context managers, cleanup, fail-fast versus recovery, no runtime validation with assert | Demonstrate a context-managed file closing on a controlled failure; explain why the failure must not be silently ignored. |
| Computer Fundamentals and terminal basics | Paths, working directory, files, permissions, Unicode foundations, invoking programs and terminal streams | Locate a private practice directory, identify the shell and run a Python version check. |

Attempt these checks without generated solution code. Use synthetic values and a temporary directory for the file exercise. Write down the actual observation, including any failure, and revisit the relevant predecessor material before attempting dependent activities. The project has its own additional entry diagnostic in [specification §3.1](Projects/01-csv-to-json-cli-with-malformed-record-handling.md#31-entry-diagnostic-before-coding).

**Conditional bridges:** Module 08 owns deeper imports, package and environment management; Module 09 owns systematic debugging and test engineering. This module introduces the small `unittest` and `subprocess` usage needed by its exercises and project. If you cannot launch a test, review those basic bridge topics before making reproducibility claims; do not assume either later module has already been completed. Full test architecture, custom context-manager implementation, generator internals and object-oriented design are not entry requirements.

## 3. Exact curriculum location and original inventory

The following tree preserves the original names, order, numbering, directories and file extensions. It is a **curriculum-relative inventory**, not a listing of your operating-system paths or a claim that every file has already been delivered.

```text
02-Python Programming & DSA/
└── 01-Programming & Computational Thinking/
    └── C02-Practical Python and Data Processing/
        └── 07-Text-Files-Structured-Data-and-CLI-Programs/
            ├── SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/
            │   ├── 01-reading-and-writing-text-files.md
            │   ├── 02-pathlib-and-portable-paths.md
            │   ├── 05-encodings-and-newlines.md
            │   └── 12-safe-paths-file-overwrite-and-untrusted-input-basics.md
            ├── SC02-Structured-Data-and-Incremental-Processing/
            │   ├── 03-csv-files.md
            │   ├── 04-json-and-serialization.md
            │   ├── 10-streaming-files-line-by-line-and-large-file-safety.md
            │   └── 11-jsonl-and-incremental-record-processing.md
            ├── SC03-CLI-Streams-Logging-and-Configuration/
            │   ├── 06-command-line-arguments-with-argparse.md
            │   ├── 07-standard-streams-and-exit-codes.md
            │   ├── 08-logging-versus-print.md
            │   └── 09-environment-configuration-and-input-validation.md
            ├── Projects/
            │   ├── 01-csv-to-json-cli-with-malformed-record-handling.md
            │   └── README.md
            ├── README.md
            ├── completion-gate.md
            ├── practice-questions.md
            └── roadmap-Text-Files-Structured-Data-and-CLI-Programs.md
```

Inventory: 4 child directories, 12 instructional lessons, 2 project documents and 4 module-root supporting documents, totaling **18 original Markdown files**. Review reports and learner-created scripts are outside this canonical inventory. Do not rename the numbered lessons to force ascending numerical order; the subcategories define the learning sequence.

## 4. Learning sequence and complete file guide

Use the sequence below. Read this README at entry, then use the roadmap when it is available. Study each lesson's theory, reproduce the examples, complete guided and independent work, and record the corresponding evidence before progressing. The table describes checkpoints, not substitutes for the exercises or their lesson-specific acceptance requirements.

### SC01 — Text Files, Paths, Encodings, and Safe File Access

Understand representation, lifecycle and authorized access before parsing external records.

| Order / module position | Lesson | Purpose and practical checkpoint | Dependency |
|---|---|---|---|
| 1 / 01 | [01 — Reading and writing text files](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md) | Understand file handles, modes, cursor, read/write, buffering and `with`. Create exclusively, reopen, append, check missing input and duplicate creation. | 06.05 and strings |
| 2 / 02 | [02 — pathlib and portable paths](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md) | Construct and inspect paths, create directories, discover files and distinguish lexical operations from resolution. Compare two working directories; check a missing path. | 07.01 and filesystem basics |
| 3 / 03 | [05 — Encodings and newlines](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md) | Inspect Bengali and ASCII UTF-8 bytes, decode correctly, observe wrong-codec failure and compare LF/CRLF. Explain BOM policy. | 07.01 and Unicode basics |
| 4 / 04 | [12 — Safe paths, file overwrite and untrusted input basics](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md) | Enforce narrow filename and size policies, reason about links, exclusive creation and authorized replacement. Demonstrate denied escape and overwrite in a private directory. | 07.01–02, 06.07 and permissions; use 07.05 decoding |

Before moving on, explain the difference between a path and an open file, a byte and a character, and checking a name versus opening it. A missing input or rejected overwrite is a useful negative test only if the expected failure and preservation of existing bytes are verified.

### SC02 — Structured Data and Incremental Processing

Parse structured records using the format's actual rules, validate application constraints, and bound resource use.

| Order / module position | Lesson | Purpose and practical checkpoint | Dependency |
|---|---|---|---|
| 5 / 05 | [03 — CSV files](SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md) | Use readers/writers and dictionaries, dialects, quoting and headers. Parse quoted commas and multiline records; reject a ragged row and report the reason. | 07.01, 07.05, dictionaries; apply 07.12 safety |
| 6 / 06 | [04 — JSON and serialization](SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md) | Convert JSON objects, arrays and scalars; distinguish serialization, parsing and schema validation. Round-trip a permitted record and reject syntax and domain errors. | 07.03, dictionaries, lists and types |
| 7 / 07 | [10 — Streaming files line by line and large-file safety](SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md) | Compare full reads and incremental reads, buffer and record bounds, fixed versus growing state. Reject an oversized record and explain memory costs. | 07.01, loops and basic iterator use; apply 07.05/12 |
| 8 / 08 | [11 — JSONL and incremental record processing](SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md) | Read/write one JSON value per line, distinguish the format from the narrower object schema, isolate complete invalid records and reconcile three accepted plus one rejected record. | 07.04, 07.05 and 07.10 |

Before moving on, explain why splitting a CSV line by commas is incorrect, why a valid JSON document can fail application validation, and why a streaming implementation with an unbounded set of IDs can still exhaust memory. Keep file-format rules distinct from application-specific rules: JSON Lines recommends a final newline, whereas the JSONL lesson's batch contract requires one; the CSV project accepts a complete final CSV record without LF. A JSON array and a JSONL stream are not interchangeable output formats.

### SC03 — CLI, Streams, Logging, and Configuration

Give programs a predictable external interface. Treat arguments, settings, streams and process termination as part of the software contract.

| Order / module position | Lesson | Purpose and practical checkpoint | Dependency |
|---|---|---|---|
| 9 / 09 | [06 — Command-line arguments with argparse](SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md) | Define positionals, flags, defaults, types, choices and help. Demonstrate a plan-only CLI and test missing and invalid arguments without opening data files. | C01 functions, terminal basics and 06 validation |
| 10 / 10 | [07 — Standard streams and exit codes](SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md) | Read stdin, separate stdout/stderr, inspect return status and redirect safely. Verify JSON stdout and a nonzero fatal status. | 07.06 and terminal streams |
| 11 / 11 | [08 — Logging versus print](SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md) | Use named loggers, levels, handlers, formatters, parameterized messages and safe exception reporting. Prove logging never contaminates the data channel or leaks a synthetic marker in tested cases. | 07.07 and 06 exceptions |
| 12 / 12 | [09 — Environment configuration and input validation](SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md) | Resolve typed settings and explicit precedence, test malformed values and missing versus empty settings. Display only validated non-sensitive settings and source provenance. | 07.06–08 and environment-variable basics |

Before the project, verify that CLI help is distinct from successful data output, that a diagnostic warning does not necessarily imply a fatal failure, and that changing logging verbosity does not change the business result. Configuration precedence is a chosen application policy, not a universal Python rule. The preceding plan-only exercises do not implement the full CSV-to-JSON utility.

### Projects and supporting documents

| Module position | Document | When and why to use it |
|---|---|---|
| 13/18 | [01-csv-to-json-cli-with-malformed-record-handling.md](Projects/01-csv-to-json-cli-with-malformed-record-handling.md) | After all twelve lessons, implement the full converter and verify its contract. |
| 14/18 | [Projects/README.md](Projects/README.md) | Read before starting the project; navigate prerequisites, milestones, testing and evidence. |
| 15/18 | [README.md](README.md) | This landing page: read at entry and revisit before the completion gate. |
| 16/18 | `completion-gate.md` — scheduled | Future module-specific assessment and remediation requirements; use when available, subject to stage policy. |
| 17/18 | `practice-questions.md` — scheduled | Future independent retrieval, debugging and coding questions; use for consolidation and delayed retry. |
| 18/18 | `roadmap-Text-Files-Structured-Data-and-CLI-Programs.md` — scheduled | Future local study plan and detailed dependency guidance; use alongside this README when available. |

The final three names are listed as planned files rather than active links until their contents have been delivered. The recommended study order is not the authoring order: read this README before the lessons, the project README before the project specification, and use the eventual roadmap and assessment documents at the appropriate checkpoints. Relative links assume the original folder layout; if you downloaded individual files into one directory, place them in their listed subdirectories first. Do not add learner implementation files to the canonical tree.

## 5. Environment, tools and resource expectations

Use an existing trusted Python 3.13 interpreter, local terminal, text editor and private, writable scratch directory. Windows, macOS or Linux may be used; actual behavior can vary with the operating system, filesystem and shell. Record your actual environment instead of claiming compatibility from a different machine's verification.

Read-only setup checks (run them using the interpreter command appropriate to your installation):

```bash
python --version
python -c "import sys; from pathlib import Path; print(sys.implementation.name); print(sys.version_info[:3]); print(Path.cwd())"
python -c "import csv, json, pathlib, argparse, sys, os, logging, tempfile, io, unittest, subprocess; print('standard library imports OK')"
```

The first two commands identify the interpreter and working directory; the last checks imports, not application readiness. The working-directory string may contain personal information; sanitize it before sharing evidence. If your interpreter command is `python3` or `py -3.13`, substitute consistently. No installation or administrative privileges are requested by these checks. If the version differs or an import fails, fix interpreter selection or use the Module 08 environment bridge. Do not download arbitrary packages as a repair.

| Tool or library | Use in this module |
|---|---|
| Built-in `open`, `with`, `str`, `bytes`, collections | File I/O, lifetime, encoding and record state |
| `pathlib`, `os`, `tempfile` | Portable paths, metadata, environment access and controlled temporary workspaces |
| `io` | Text/binary stream abstractions and small in-memory test fixtures |
| `csv` | Correct CSV parsing and writing |
| `json` | JSON serialization, parsing and per-record JSONL operations |
| `argparse`, `sys` | CLI tokens, standard streams and process status |
| `logging` | Severity-filtered diagnostics and safe event messages |
| `unittest`, `unittest.mock`, `subprocess` | Small test suites, controlled failure simulation and real child-process checks |
| Other standard-library helpers in individual lessons | Use only the APIs explained in those lessons; no extra dependency installation is required. |

There is no required third-party package or external service. Python does not automatically load `.env` files; the optional tooling awareness in File 09 is not a dependency. No pandas, NumPy, notebooks, database, Docker, GPU, paid API, internet processing or cloud account is needed. Follow the local data budgets and timeouts in the relevant file rather than allocating large storage or running uncontrolled stress tests.

### Workload and pace

The category roadmap's original proposed workload is **28–42 focused hours including the module project**. The individual expanded lesson candidates provide a separate estimate: five lessons at 3–5 hours and seven at 4–6 hours, giving 43–67 hours for lessons. The project specification adds 8–12 hours, so the simple combined planning range is 51–79 hours before any additional final review or remediation. These are different estimates, not mandatory time targets. They may overlap in practice; the larger estimate is useful when completing all expanded independent activities. Do not replace the roadmap estimate or claim mastery based on either number.

## 6. How to study and practise

Work through the learning loop below for each topic. Do not skip from reading theory to copying the integrated project. The detailed lesson requirements own the particular exercises and mastery criteria; this guide provides a repeatable process for completing them.

| Phase | Action | Evidence to retain |
|---|---|---|
| Theory | Read the concept, mechanism, internal mental model and trade-offs. Explain the contract in your own words. | Short explanation and a traced example. |
| Examples | Predict output and error behavior before executing the provided demonstrations. | Expected vs observed values, command and version. |
| Guided coding | Reproduce the guided implementation and activities. Trace each state change. | Working script, trace and a controlled modification. |
| Independent practice | Attempt the independent exercises and mini-project before seeing a solution or generated code. | Own code, first-attempt notes, tests and a debugging record. |
| Negative testing | Exercise normal, boundary, invalid, missing and failure inputs within safe limits. | Expected failure, actual observation and preservation/cleanup checks. |
| Review | Answer the lesson assessment, repeat a fresh variation and explain the trade-offs without assistance. | Teach-back, remaining gaps and remediation. |

For each lesson, record at least an independently implemented example, an explanation of its mechanism and an observed negative test, as required by the category roadmap. Complete the more detailed activities in each lesson rather than treating these three evidence items as the entire assessment. When a lesson includes an automated suite, preserve the original assertions and execute its documented commands; when it asks for optimized mode, repeat with `-O`. Do not use a runtime `assert` as an untrusted-input validation mechanism: CPython optimized mode can omit it. Testing assertions in `unittest` are a different mechanism.

Use synthetic fixtures supplied or described by the lessons. Keep your scripts and notes in a learner-owned scratch repository, separate from the curriculum. A recommended organization is one folder per lesson, with independent attempts and evidence kept alongside your code. The integrated project uses the suggested workspace in its own README. No such scratch files are required additions to the curriculum tree.

Use AI for concept clarification, progressively revealed hints or review after your own attempt. Do not ask it to complete independent exercises before attempting them. Inspect all AI-written changes, check APIs against the intended Python version, run relevant tests, add an independent oracle, and be able to explain the failure branch and repair without AI. A generated test transcript, altered test, excessive mock or screenshot does not substitute for genuine observed evidence. If you intentionally mutate a program to test detection, use a disposable copy, preserve the original suite, restore the baseline and rerun regression tests.

## 7. Practical safety, failure handling and engineering boundaries

| Boundary | Required practice | Why it matters |
|---|---|---|
| Authorization and location | Use private stable directories and synthetic files; confirm current directory and file ownership; do not elevate privileges. | A path check is not authorization or a race-free sandbox. |
| File modes and publication | Use exclusive creation for no-overwrite outputs, respect link restrictions, and follow the specified staging/cleanup policy. Only intentionally truncate disposable owned fixtures when a lesson expressly requires it. | Existing data must not be destroyed by accident. Staged copying is not a crash-atomic transaction. |
| Encoding and format | Decode with the specified encoding, handle failures explicitly, use real CSV/JSON parsers. Follow each file's newline/BOM policy. | Silent data loss or incorrect framing corrupts downstream results. |
| Record recovery | Quarantine only when a record boundary is trustworthy; stop on fatal framing, resource or configuration errors. | Skipping ambiguous data can discard good records or create false reconciliation. |
| Resources | Bound bytes, record sizes/counts, growing state, staged output and retained diagnostics as specified. Close acquired handles on all ordinary paths. | Streaming alone does not limit all memory; resource cleanup does not imply power-loss durability. |
| Streams and logs | Machine-readable data belongs on its agreed output channel; diagnostics must not contaminate it. Inspect actual process status. | A pipeline or scheduler needs a reliable external contract. |
| Sensitive data | Use synthetic secret markers only, allowlist reportable settings, avoid raw rejected payloads, environment dumps and real credentials. | Logs and command arguments may be visible to other processes or retained. |
| Commands and tests | Use trusted Python and fixed argument vectors, controlled fixtures and bounded subprocess execution. Avoid shell execution of untrusted text, destructive shell commands and unrelated files. | Tests should be reproducible without creating new security or cost risks. |

Shell redirection can truncate a destination before Python begins, even when the Python utility itself uses exclusive creation. Use fresh disposable names for redirect exercises and inspect the active shell's status syntax as taught in File 07. Cleanup is limited to resources created and owned by the current activity. Do not delete an existing output merely because a command failed. If cleanup or result delivery fails, inspect the project-specific recovery policy before retrying with a fresh target name. Stop and record any unexpected error, excessive resource use or unauthorized path; do not continue by weakening the validation rules.

The bounded teaching examples are not proof of production-grade adversarial filesystem isolation, transaction durability, constant-memory behavior, measured performance or cross-platform interoperability. Observe actual behavior on your system, label simulations as simulations, and record limitations and unsupported checks. Later modules own deeper implementations.

## 8. Integrated module project

**Project:** [CSV-to-JSON CLI with Malformed Record Handling](Projects/01-csv-to-json-cli-with-malformed-record-handling.md). Start with [Projects/README.md](Projects/README.md), then the specification. It is the only original integrated project within this module. The lesson mini-projects are smaller learning activities, not additional canonical project directories.

Build `convert_orders.py` yourself in the learner-owned workspace. The project combines the preceding twelve lessons: real CSV parsing, a narrow `id,qty` schema, validation and duplicate rejection, bounded input and output, JSON serialization, explicit strict/quarantine modes, safe publication, CLI and configuration, stdout/stderr and logging. JSONL is useful background for framing and accounting but is not the required project output format.

### 8.1 Reference scenario and contract snapshot

The project specification contains the normative input/output and recovery contracts. Its reference fixture is:

```csv
id,qty
a,3
b,-1
c,2
```

After writing your converter and preparing the fixture according to the project README, use fresh output filenames in your private directory. Ensure inherited project-specific environment variables do not override the fixture's intended settings; see the project README's preconditions. The following is a command for your own implementation, not a supplied converter:

```bash
python convert_orders.py orders.csv -o report.json --mode quarantine
```

Expected completed conversion: two accepted rows (`a` with quantity 3, `c` with quantity 2), one rejected row (`b`), valid JSON array file in acceptance order, machine-readable summary on stdout, safe diagnostics on stderr and exit status 3. Source bytes remain unchanged. Run strict mode with a different new target; it stops at the invalid record, exits 1 and does not publish a new report. Check the full contract for incomplete-scan accounting and delivery/cleanup exceptions. These are expected results, not learner observations.

| Contract area | Project baseline |
|---|---|
| Input | UTF-8 without BOM, exact parsed header `id,qty`, real strict CSV parser |
| Domain | 1–16-character ASCII identifier (lowercase letter then lowercase letters/digits), quantity 0–1000 using the specified ASCII digit grammar; duplicate accepted IDs rejected |
| Limits | 65,536 input bytes, 2,048 configuration bytes, default 100/max 1,000 records, 37,002 serialized output bytes including LF |
| Recovery | Strict default; quarantine isolated invalid records; fatal untrustworthy CSV syntax terminates either mode |
| Configuration | Defaults → config file → environment → CLI per key; validate all supplied recognized layers even when overridden |
| Publication | Bounded small-file materialization, temporary staging and exclusive final creation; preserve source and existing target; no force option |
| Exit status | 0 completed without rejects (or help); 1 fatal ordinary failure; 2 usage error; 3 completed with rejects |

The project materializes bounded input and accepted records plus the accepted-ID set. It is not a constant-memory streaming converter. Consult the specification rather than adopting a different lesson's limits, output schema or final-LF policy. The project validates actual file access; the argument-only and configuration-only planning lessons do not.

### 8.2 Implementation and verification

Complete the seven existing project milestones M1–M7: contract/configuration/path checks; bounded reading and CSV parsing; record validation/accounting; serialization/publication; CLI/logging/status; testing/regression; independent defense. Use the three guided activities and three independent tasks in the specification. Do not introduce a database, dependency, API or framework just to complete a local converter.

Copy the unchanged public harness from project §15 into `test_acceptance.py`. Author at least ten additional independent tests in `test_independent.py` and address the applicable T01–T32 verification matrix. Once those scripts and your implementation exist in the scratch workspace, execute:

```bash
python -m unittest -v test_acceptance test_independent
python -O -m unittest -v test_acceptance test_independent
```

The public suite contains 15 test methods in each mode; your independent suite and remaining required checks are additional. Distinguish a passing negative case (the specified failure is observed) from a failed test assertion. Verify both the baseline and controlled defects using the project's exact instructions. Preserve the source and target bytes in negative tests. Verify the eight acceptance gates A1–A8 in specification §19, and complete the independent 1000→500 quantity-limit modification and associated boundary tests in a separate copy. The original implementation contract and tests must remain intact. Passing public tests alone is not sufficient.

## 9. Assessment and completion requirements

The future module `completion-gate.md` and actual stage policy determine formal completion. Until they are available, use these **roadmap-aligned checkpoints for preparation**, not an alternative gate or approval. No critical safety, correctness or independence requirement can be averaged away. Keep the exact project acceptance gates unchanged.

| Checkpoint | Evidence to prepare |
|---|---|
| Prerequisites | Entry diagnostic completed, gaps addressed, approved prerequisite evidence where required |
| Twelve lessons | Independent example, explained mechanism, observed negative test for each; lesson-specific work and assessments completed |
| File safety | Exclusive creation, source/target preservation, cleanup and documented confinement limits |
| Format and resource correctness | UTF-8 and newline handling, quoted CSV and ragged rows, JSON/JSONL validation, byte/record bounds and state-growth explanation |
| CLI reliability | Separate data and diagnostic streams, valid help, correct status, precedence and no secret-marker disclosure |
| Integrated project | Public and independent verification transcripts, applicable matrix evidence, A1–A8 individually addressed, independent modification and teach-back |
| Assessment and review | Future practice questions attempted independently, failed checks repaired, final module gate verified under applicable stage policy |

Specific exit check from the category roadmap: the `id,qty` fixture produces two accepted and one rejected in quarantine mode with status 3; strict mode fails without a new output file; quoted comma and multiline CSV parse correctly even if domain rules reject a field; ragged rows fail validation; invalid header and untrustworthy CSV grammar are fatal; JSON output parses, stdout remains machine-readable and input bytes are preserved.

Use four learner gate statuses: `not started`, `in progress`, `blocked`, `passed with observed evidence`. For a failed case, isolate the defect, locate the prerequisite or lesson, repair it, rerun the failed case and regression cases, and explain the result independently. A self-review is not independent peer approval. For learning consolidation, make a retrieval question and a code modification challenge from each lesson outcome, and attempt them again after a day and after a week. Use the future `practice-questions.md` when delivered; do not assume the final assessment has been passed.

## 10. Downstream integration and scope boundaries

| Destination in the curriculum | How Module 07 prepares you | Depth deferred |
|---|---|---|
| Module 14 — Standard Library Toolkit | Select utility modules and manage resources, paths, serialization and configuration. | More advanced utility APIs, subprocess, database and HTTP lifecycles; use required bridges from Modules 08/09/10/12. |
| Module 15 — Bytes, Binary Data and Advanced Text Processing | Distinguish raw bytes and decoded text, bound input and reason about record framing. | Binary layouts, Unicode normalization, incremental decoding, compression, mapping and advanced serialization. |
| Module 25 — Data Visualization and Notebook Workflows | Produce validated structured data and reproducible input/output contracts. | Visualization integrity, notebook execution, environment/kernel reproducibility and report workflows. |
| Modules 08, 09, 16, 20 and 23 | Small, testable core functions and clear interfaces. | Package architecture, systematic debugging, design patterns, test architecture and deeper review/refactoring. |
| Modules 12 and 17 | Basic iterator/context-manager use and filesystem/security awareness. | Iterator/generator/context-manager implementation and hardened secure Python coding. |
| Modules 18, 19 and 21 | Operational diagnostics, predictable process behavior and explicit resource budgets. | Production observability, concurrency and measured memory/runtime performance. |
| Stage-level projects — personal expense ledger CLI, log investigation and reliability CLI, data quality and transformation pipeline | Reuse validated ingestion, structured records, error policies and repeatable CLI operation. | Integrated capabilities and prerequisites owned by those projects. |

These are curriculum relationships, not claims of readiness for production deployments. The skills also transfer to data engineering ingestion, backend automation and preparation of model datasets, experiment inputs or inference event logs. Production-scale ETL, distributed storage, model training, MLOps, data governance infrastructure and adversarial security controls require further study; they are not mandatory Module 07 deliverables.

## 11. Progress and evidence index

At this document's preparation, the twelve instructional lesson documents, two project documents and this module README are available as reviewed curriculum candidates. The remaining three module-root documents are scheduled but not yet delivered. Content availability is not evidence of learner progress or formal curriculum approval. Actual implementation and mastery have not been assessed.

| Area | Curriculum document availability | Learner evidence/status |
|---|---|---|
| SC01 | 4/4 | Not assessed |
| SC02 | 4/4 | Not assessed |
| SC03 | 4/4 | Not assessed |
| Projects | 2/2 | Not assessed |
| Supporting documents | 1/4 | Module gate and assessment pending |
| Total | 15/18 | Not assessed |

Maintain the following template in learner-owned notes rather than editing canonical material without authorization. Use neutral workspace identifiers or authorized relative locations and sanitize personal paths, raw data and credentials. Link to actual evidence only after you have produced it.

```text
Date / attempt:
Python implementation and version / OS / shell:
Private workspace confirmed:
Prerequisite evidence and outstanding gaps:
Lesson ID / own example / mechanism explanation / negative test evidence:
Expected result / observed result / command / pass-fail-skip:
Independent exercise and mini-project evidence:
Project implementation location / revision:
Public and independent test transcripts (normal / optimized):
Project A1–A8 evidence and outcomes:
Deliberate defects detected / restored regression:
Independent modification / teach-back evidence:
Safety, cleanup, platform limits and unresolved checks:
Practice and delayed retry evidence:
Module gate result and applicable approval evidence:
Status / remediation / next action:
```

**Start:** complete the entry diagnostic, check your environment and study [01-reading-and-writing-text-files.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md). After all lessons and the project, return here and reconcile the evidence index against the eventual module completion gate and approved stage requirements. Advance to Module 14 only when the required competence and any prerequisite bridges have been established.
