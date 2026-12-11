# Module 07 — Completion Gate: Text Files, Structured Data, and CLI Programs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Document:** Module-root `completion-gate.md` — category position 30/88; module position 16/18  
**Baseline:** Python 3.13, standard library, authorized private local workspace  
**Policy status:** Proposed local competency gate; approved stage policy takes precedence. Learner status is not assessed.

## 1. Purpose, scope and decision authority

This gate asks whether you can independently design, implement, test and explain a portable, safe Python data-processing utility. It does not award credit merely for reading the module, reproducing a provided demonstration, obtaining generated code or observing somebody else's successful tests. Use [the module README](README.md) for orientation, [the project index](Projects/README.md) for execution guidance and [the project specification](Projects/01-csv-to-json-cli-with-malformed-record-handling.md) for the normative converter contract.

There are three distinct decisions:

| Decision | Question answered | Required authority/evidence |
|---|---|---|
| Curriculum review/freeze | Is the learning document itself approved? | Individual and module review under approved governance; separate from learner work. |
| Project acceptance | Does your own converter satisfy its specification? | A1–A8 in project §19.1, actual baseline and independent tests, independent defense. |
| Module mastery and progression | Can you transfer the module's knowledge independently and are you eligible to advance? | All mandatory local gates below, actual stage requirements, and any required reviewer approval. |

The local gate cannot waive a governing requirement. A successful local demonstration may be recorded while formal progression remains blocked. A self-review is not independent peer approval. No evidence of a learner attempt is supplied with this document. The later `practice-questions.md` and local roadmap are scheduled, not yet delivered; do not count them as completed. Do not infer an approved shared policy from this proposed gate.

### 1.1 Observable exit outcomes

Demonstrate all thirteen outcomes in the README: text I/O and lifetime; portable paths; Unicode/encoding/newlines; safe file access; CSV grammar and validation; JSON serialization and application validation; bounded streaming; JSONL framing; argparse; standard streams and statuses; logging; configuration resolution; integrated converter and independent defense. For every outcome, give an explanation, a practical observation and a failure observation. The project alone does not exercise every API: in particular JSONL, append mode and incremental aggregation have distinct lesson evidence.

## 2. Entry and assessment conditions

Complete the seven entry diagnostic areas in README §2 and project §3.1 before using the final gate. Record C01 computational thinking, language/types, control flow, functions and collections; Module 06 exceptions, validation and resource cleanup; and terminal/file/encoding fundamentals. Identify conditional bridges from Modules 08 and 09 for running scripts and tests when necessary. Do not require advanced OOP, generators, cloud infrastructure or the complete later testing curriculum. If you cannot explain a prerequisite, record the precise gap, practise it and demonstrate it again before depending on it.

### 2.1 Assessment protocol

1. Prepare a private, stable directory owned by you, non-elevated interpreter and editor. Use small synthetic fixtures only. Check your working directory before running commands; keep all input, output and temporary activity within your authorized workspace. No credentials, real customer data or broad environment dumps.
2. Record Python implementation/version, OS, shell and relevant options. Use Python 3.13 for the baseline; record any alternative runtime separately. No network, paid API, third-party dependency or administrative access is required.
3. Predict results before executing. For independent work, first solve without AI-generated solution code. Record any concept clarification or hint and distinguish your own work. For the final teach-back and independent change, work without AI, copied answers or a reference implementation. Documentation can be consulted during normal engineering work; for the short closed-notes explanations, close it.
4. Execute normal, boundary and invalid/failure cases. An expected rejection is a successful test only when the specified error, side effects and status are observed. An unexecuted expected answer or a simulation cannot establish actual I/O behavior.
5. Keep the public tests and baseline contract unchanged. Write holdouts before inviting AI review. Use separate disposable copies for mutation and contract-change exercises, never mutate production or canonical curriculum files.
6. Preserve source and existing target bytes, capture separate data/diagnostic channels, verify cleanup and record unresolved platform limitations. Do not run destructive filesystem commands, deliberately fill a disk, expose genuine secrets or attempt to race another user's files.
7. After repair, rerun the failing case and relevant regression tests; for integrated acceptance rerun the entire required baseline in both modes. Explain the failure and repair independently.

### 2.2 Evidence classifications

| Label | Meaning | Counts as observed execution? |
|---|---|---|
| E | Expected result written before running | No |
| O | Actual observed command, output and test outcome in recorded environment | Yes, only for that case |
| S | Simulation, paper trace or injected failure | Only for the simulated/injected condition, not an actual OS failure |
| H | Historical reference or another person's test | No, not the learner's own execution |
| U | Unavailable or unverified | No |

Use these labels alongside the required status vocabulary. An injected exception that is part of a mandatory test can satisfy that specific injection requirement when actually executed; it cannot demonstrate that a real disk is full. A skipped optional platform test records limited coverage, not a pass for that platform.

## 3. Gate structure and non-compensatory rule

| Gate | Mandatory exit requirement | Evidence location |
|---|---|---|
| G1 — Entry readiness | All applicable prerequisites and project entry diagnostic resolved | §2 and prerequisite notes |
| G2 — Conceptual mastery | All 12 theory rows meet the rubric, existing lesson assessment requirements satisfied; critical misconceptions corrected | §§4–5 |
| G3 — Independent practical work | All 12 lesson rows have an independent executable example, mechanism explanation and observed negative case, plus each lesson's own required activities | §5 |
| G4 — Integrated project | All eight project gates A1–A8 met without altering their contracts; exact module exit checks observed | §6 |
| G5 — Safety, resource and failure management | Mandatory cross-cutting checks verified; no unresolved unsafe behavior or false reliability claim | §7 |
| G6 — Testing, debugging and reproducibility | Baseline and independent suites, holdouts, controlled defects and restored regression verified; evidence reproducible | §8 |
| G7 — Independent transfer and defense | Independent walkthrough, fresh variation, project rule change and follow-up assessment | §9 |
| G8 — Evidence and progression review | Complete evidence index, remediation closed, applicable governance and approval confirmed for formal progression | §§10–12 |

All mandatory gates are conjunctive: **G1 AND G2 AND G3 AND G4 AND G5 AND G6 AND G7 AND G8**. There is no compensatory weighted average. For example, excellent serialization knowledge does not compensate for an overwrite defect; passing tests does not compensate for inability to explain or change the program; passing A1–A8 does not exempt the JSONL lesson. Optional extensions cannot substitute for mandatory checks. The gate IDs and rubric are proposed local assessment organization, not a claim of approved stage policy.

Use exactly `not started`, `in progress`, `blocked`, `passed with observed evidence` for each gate and the overall decision. Test results may separately be pass/fail/skip/error. In-progress includes a known remediable failure; blocked means an outstanding critical condition prevents completion (e.g. unavailable required evidence, unsafe unresolved defect, missing governance). When a criterion is explicitly optional or outside scope, document why rather than mark it passed. If no work has started, record not started. If a critical blocking dependency is known, surface it even when learner work has not started. Do not advance on an in-progress or blocked result.

## 4. Conceptual assessment rubric

For each of the twelve lesson rows in §5, use the indicated teach-back prompt. Explain the mechanism in your own words; identify an applicable API and why it fits; predict a valid and failing outcome; describe a limitation or trade-off. Do not memorize the prompt or simply list APIs. The reviewer can vary values, filenames and record order while preserving the lesson contract.

| Level | Observable description |
|---|---|
| 0 — Not demonstrated | No independent explanation or an incorrect model; cannot predict the example. |
| 1 — Partial | Recognizes terms but cannot trace the mechanism, failure or API boundary without help. |
| 2 — Competent | Correctly explains mechanism, predicts normal and negative behavior, identifies appropriate API and relevant limitation independently. |
| 3 — Transfer | Meets level 2 and independently adapts the reasoning to a fresh case, explaining trade-offs and verifying the prediction. |

Proposed threshold: at least level 2 on **every** row; levels are diagnostic, not additive. The existing lesson-level question thresholds and mastery conditions remain in force (including the explicitly stated 17/20 in the encoding lesson and 16/20 in the CSV and JSON lessons). Where a lesson has qualitative rather than numeric checks, do not invent a replacement percentage. Record first-attempt gaps and subsequent correct explanations. Every safety-critical misconception must be corrected regardless of a lesson score. The upcoming practice question file will provide additional retrieval and coding practice; this gate does not preempt its question bank or provide answer keys.

## 5. Lesson-by-lesson practical and knowledge verification

The following tasks are assessment prompts, not solutions. Each row requires three evidence items: an independently authored working example (`Lxx-E`), a mechanism explanation (`Lxx-M`) and an actually executed negative case (`Lxx-N`). Also preserve the original lesson's guided exercises, independent tasks, mini-project and test requirements. The new examples are small independent variations; they may reuse your own helper code with explanation, not copy the delivered example wholesale. Use fresh synthetic fixtures and respect the exact limits of the exercise you choose. The lesson's detailed contract remains authoritative; no common byte limit is imposed across different lesson demos.

| ID / lesson | Independent teach-back prompt (G2) | Independent executable example (G3) | Observed negative/boundary case and pass evidence (G3) |
|---|---|---|---|
| L01 — [Text file reading/writing](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md) | Trace file modes, cursor, EOF, blank lines, resource lifetime and flush versus durable storage. | Create a fresh two-line status file, append a third line, read it twice with a deliberate cursor reset; record exact bytes and closed-handle state. | Attempt a duplicate exclusive create and an exception inside a context manager; show sentinel bytes unchanged and handle closed; classify missing file and permission failures without pretending actual OS denial. |
| L02 — [Portable paths](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md) | Compare lexical components, working directory, project root, pure/native paths and real resolution. | Construct the same intended fixture from two working directories, record `.name`, `.parent`, `.suffix`, resolved path and directory discovery; restore CWD even on failure. | Missing file or directory collision produces an appropriate error; confirm no accidental output elsewhere; explain why existence checks and resolution do not guarantee later access. |
| L05 — [Encodings and newlines](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md) | Distinguish code points, bytes, codec selection, BOM and newline translation. | Write an independently chosen Bengali plus ASCII string with LF and CRLF; predict bytes, round-trip, inspect hex and compare text newline modes. | Decode a known invalid UTF-8 sequence strictly; observe failure and source preservation, show why silently dropping bytes is unacceptable. Test BOM policy against the chosen lesson contract. |
| L12 — [Safe file access](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md) | Defend allowlists, containment, links, exclusive creation, temporary files and TOCTOU limitations. | Create a bounded safe text copy in a private directory with a narrow filename contract and explicit UTF-8; compare source and result bytes. | Reject traversal-like names before access and existing target without truncation; test link handling where safely supported and cleanup on injected failure. Do not create links outside the private fixture. |
| L03 — [CSV](SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md) | Explain CSV logical versus physical records, dialects, `newline=''`, strict parser and application validation. | Generate a small CSV with a quoted delimiter, escaped quote and embedded newline; read and write using standard CSV APIs, preserving field semantics; convert a separate bounded order record. | Check ragged row, bad header and unterminated quoting separately; reject or abort per contract, no new output on fatal scan. State why spreadsheet safety is a separate concern. |
| L04 — [JSON](SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md) | Explain serialization/deserialization, type mapping, nested data, precision, repeated keys and nonstandard numbers. | Round-trip a fresh nested JSON value using file and in-memory APIs, inspect actual types, validate a separate object against a defined schema. | Reject malformed syntax, repeated keys, nonfinite values and Boolean where integer required; verify byte/depth bounds and existing output preservation using the applicable lesson contract. |
| L10 — [Streaming files](SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md) | Explain buffering, sequential reads, bytes versus characters, framing, read caps and retained state. | Build an incremental count/sum for a fresh small LF-delimited dataset; compare with an independently computed full-file result; show a bounded chunk read and identify the largest retained record. | Test exact/+1 byte/record size, missing final LF under the stated policy, record budget including rejects and cleanup; explain why retaining all IDs/rows changes memory growth. |
| L11 — [JSONL](SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md) | Distinguish JSON Lines from a JSON array, valid JSON value from application object, recoverable record versus fatal framing. | Transform three valid object records and one isolated invalid line incrementally with bounded diagnostics; inspect output JSONL and reconcile totals. | Include blank or malformed line, invalid UTF-8, CRLF and incomplete final record under the lesson policy; verify fatal limits stop publication. Explain why final LF is a local policy rather than universal format law. |
| L06 — [argparse](SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md) | Explain tokenization, positionals/options, types, defaults, choices, help and subcommands. | Write a fresh plan-only CLI with required input/output, mode, bounded integer and optional flag; add a tiny subcommand demonstration; invoke help and valid options. | Test missing required argument, invalid value and unknown option; verify nonzero usage status, safe diagnostic and absence of data-file side effects. |
| L07 — [Standard streams and exit codes](SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md) | Trace stdin/stdout/stderr, buffering, EOF, shell redirection, status and pipeline masking. | Process a fresh bounded quantity fixture via stdin and capture stdout, stderr and actual status separately in your shell or a subprocess. | Verify status 3 with parseable JSON for a completed rejected batch and nonzero fatal behavior with no result before output; demonstrate or explain partial output on write failure and shell-specific pipeline status. |
| L08 — [Logging](SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md) | Trace named logger, logger/handler thresholds, formatter, propagation, severity and exception-data leakage. | Run the same synthetic batch at two log levels, compare unchanged JSON/status and changed diagnostics; show parameterized logging and a controlled exception in a disposable demonstration. | Check all five levels for absence of synthetic sensitive marker, avoid duplicate handlers and per-record log flooding, keep stdout parseable. Never log real secrets or unsanitized exception data. |
| L09 — [Configuration](SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md) | Explain process environment, missing versus empty, typed conversion, precedence, provenance, `.env` and secrets. | Resolve one setting through all eight combinations of optional file/environment/CLI presence and demonstrate explicit false override in the appropriate plan-only schema; show only public values and source labels. | Supply invalid lower-layer value with a valid higher override; verify failure under the strict policy, reject duplicate keys/unknown fields and invalid empty strings, omit raw marker, test file size boundary. |

### 5.1 Per-lesson evidence card (copy twelve times)

```text
Lesson ID / source filename:
Entry prerequisites and lesson-specific mastery checks:
Own example objective, rules, API, input/expected output:
Independent design or dry run before coding:
Mechanism explanation and theory level (0–3), reviewer or self-review:
Implementation revision / actual command / environment:
Normal observed output and relevant file bytes or status:
Negative case: predicted failure, observed result and side effects:
Boundary cases and cleanup:
Original exercises, independent tasks, mini-project and test evidence links:
Independent variation / holdout / mutation evidence when required:
AI assistance (if any), evidence classification E/O/S/H/U:
Open gap, revision task, retry date and result:
Status:
```

For the execution part, `python -O` removes ordinary Python `assert` statements, so external-input validation must remain explicit. Tests using `unittest` assertion methods still perform their checks; compare normal and optimized executions as required by each lesson. Do not convert a required exception into an ignored record merely to make the tests green. If an API is not supported on your authorized platform, document the capability gap; where a platform-specific case is explicitly optional, explain the limitation and do not claim portable proof. The required safe-access, parse, limit and cleanup behaviors themselves remain mandatory.

## 6. Integrated project acceptance and module exit scenarios

Complete [Project 01](Projects/01-csv-to-json-cli-with-malformed-record-handling.md) using the implementation sequence in [Projects/README.md](Projects/README.md). The following is a verification index, not a second specification. Use the original requirements, reason codes, precedence, limit accounting and publication recovery rules whenever testing. The project is bounded small-file materialization, not constant-memory CSV streaming. It deliberately produces a JSON array rather than JSONL.

### 6.1 Preserve project A1–A8

| Original gate | Evidence to inspect (see specification §19.1) | Required |
|---|---|---|
| A1 — Prerequisites | Independent entry diagnostic; remediated gaps | Yes |
| A2 — Schema and parsing | Real CSV parser, exact header, quoting/multiline/ragged behavior, domain and duplicates | Yes |
| A3 — Recovery/accounting | Strict and quarantine, correct primary reasons, complete vs incomplete scans | Yes |
| A4 — Limits and resources | Exact and +1 boundaries, configuration limits, 1000-record output, closed resources, state growth | Yes |
| A5 — Output safety | Exact parseable array, source/target preservation, exclusive create, own partial-output cleanup and limitations | Yes |
| A6 — CLI and diagnostics | Help, four statuses, validated precedence, streams, log levels, marker omission | Yes |
| A7 — Verification | Unmodified public suite, independent tests, normal and optimized modes, controlled defects and restored regression | Yes |
| A8 — Maintainability and defense | Explain implementation, trace failure, independent rule change, trade-offs | Yes |

Use the original public `test_acceptance.py` (15 methods) and your own `test_independent.py` (at least ten additional cases plus all remaining applicable T01–T32 matrix requirements). Ten is a minimum, not permission to omit required cases. Record actual method names, counts, outcomes and skips. Review every scenario in §16 of the project; a check with a star in that matrix is not a license to ignore the others. Use unprivileged actual filesystem tests wherever safely supported, and controlled injection for the specified write, cleanup and delivery failures. Do not treat a substitute mock as a passed real CLI or file test.

### 6.2 Mandatory module-specific exit check

Prepare the exact UTF-8 roadmap fixture `orders.csv` in a fresh workspace using the project index instructions:

```csv
id,qty
a,3
b,-1
c,2
```

The fixture is 20 bytes with LF. The following invocations are for your own converter after completing it. Ensure inherited recognized project environment variables and optional configuration do not unexpectedly alter the baseline settings; consult the project index. Use unused filenames, never overwrite a prior result. Capture the actual status immediately in your shell or with a subprocess test. The result values below are **expected**, not a transcript of your execution.

```bash
python convert_orders.py orders.csv -o report.json --mode quarantine
python convert_orders.py orders.csv -o strict-report.json --mode strict
```

| Check ID | Expected verification | Required observed evidence |
|---|---|---|
| X01 | Quarantine completes, status 3, `total=3`, `accepted=2`, `rejected=1`, `qty_format:1` | Capture stdout JSON summary (`complete_scan=true`) and stderr; parse output file, verify ordered `a=3, c=2`, 40 compact bytes including LF, and reason/record accounting. |
| X02 | Strict stops at invalid second record, status 1, incomplete scan, observed 2, no new report | Verify absence of strict target, not merely absence of stdout; no claim that unprocessed third record was classified. |
| X03 | Quoted comma and multiline fields parse correctly; ID validation may still reject them | Show parser field values and logical record count separately from conversion acceptance. Include a valid quoted quantity. |
| X04 | Ragged rows reject by shape; invalid header or untrustworthy CSV syntax aborts | Execute separate fixtures, including malformed quoting after a valid prefix. Confirm fatal failure in both modes and no new publication. |
| X05 | JSON output parseable, correct types and order, stdout remains machine-readable | Parse the output file and stdout summary independently; inspect stderr as diagnostics, not JSON. Include clean batch status 0 and usage status 2; help is the documented exception to JSON stdout. |
| X06 | Source bytes unchanged and existing output never clobbered | Exact byte comparisons before/after every relevant positive and negative run, including existing sentinel target. |

For any incomplete scan use the specification's exact counters. A row-limit failure can observe one extra unclassified row; do not force `observed == accepted + rejected` for an incomplete scan. On complete scans this reconciliation is mandatory. Publication failure after processing and stdout failure after publication are distinct from validation failure; an already published complete report may remain when delivery fails. Follow the project policy, not a blanket rule that every nonzero status means no output file.

### 6.3 Project contract limits to verify

| Bound | Baseline | Evidence |
|---|---:|---|
| Input bytes | 65,536 | Exact and +1 raw bytes, before decoding |
| Configuration bytes | 2,048 | Exact and +1 |
| Record limit | Default 100; configurable 1–1,000 | Exact and +1, including rejected records |
| Identifier | 1–16 ASCII characters, prescribed grammar | Valid edges, invalid first character, duplicate accepted ID |
| Quantity | Integer 0–1,000, prescribed digit grammar | Zero/1000 accepted; negative, 1001, signs, decimal/Unicode digits rejected according to grammar |
| Maximum output | 37,002 bytes | Actual 1,000 distinct maximum-length IDs and quantity 1000; parse each value and inspect final LF |
| Staged copy | Bounded chunks, e.g. 4,096 bytes | Inspect bounded reads/copy and cleanup contract |

Explain why total retained memory includes input bytes, decoded representation, accepted records, uniqueness set, serialization and I/O buffers. The specified limits constrain growth; they are not measured resident-memory guarantees. The output bound does not justify allocating an arbitrary amount of memory before validation. Do not replace bounded reading with an unrestricted `read()` and a later length check.

## 7. Cross-cutting safety, reliability and resource checks

These are critical requirements, not extra-credit items. Map each check to an actual lesson or project test; you need not duplicate a run if its evidence satisfies multiple checks. Document its scope and revision. A demonstration in a private workspace does not establish behavior against an attacker with concurrent access.

| ID | Required competency | Evidence and disqualifying condition |
|---|---|---|
| S01 | Authorized filesystem boundaries | Own directory, narrow path contract, source/config regular-file checks, no access to unrelated paths; any unauthorized access is a critical failure. |
| S02 | No unintended mutations | Exclusive creation with existing sentinel tests, source byte equality, no unowned deletion; a changed existing file blocks acceptance. |
| S03 | Resource lifetime and recovery | Context-managed files, cleanup on normal and exceptional paths, own partial output cleanup and failed-cleanup reporting. Identify which resources remain after each failure. |
| S04 | Correct encoding and framing | Strict UTF-8, appropriate newline policy, actual format parser, no silent data loss or untrustworthy resynchronization; preserve parse vs domain distinction. |
| S05 | Input and state budgets | Raw byte limits before decode, bounded record/read sizes as applicable, count rejects against budgets, explain accumulating state. Show actual exact and +1 fixtures, not just a declared constant. |
| S06 | Data and configuration validation | Validate all supplied recognized layers, types/ranges/keys, safe defaults and explicit failure; no dynamic execution of user text or assertions as runtime validation. |
| S07 | Diagnostics and privacy | JSON result separated from stderr; controlled marker absent from public output, logs and tracebacks; log volume bounded, no real credentials, raw rejected records or environment dumps. |
| S08 | Status and failure honesty | Capture actual child status, reconcile complete scans, preserve appropriate state on incomplete scans and publication/delivery failures; no false success or blanket exception swallowing. |
| S09 | Limits of the design | Explain private stable workspace, TOCTOU, link checks, partial writes, flush versus durability, no arbitrary performance claim or unsupported portability promise. |
| S10 | Safe verification | Actual file and subprocess behavior for required cases, bounded timeouts, no shell interpolation of untrusted data, injected disk/permission/cleanup failures labelled accurately. No test weakening. |

For failure-injection exercises use a small controlled substitute at the intended I/O boundary, after first demonstrating actual normal file/CLI behavior. Never exhaust real disk space or intentionally damage system state. If your project implementation differs structurally from the teaching design, your tests may inject at an equivalent boundary, but must demonstrate the same specified outcome. A failure to clean up an owned partial target requires an explicit diagnostic and recovery note; it is not permission to delete other files. If diagnostics themselves cannot be delivered, state the limitation instead of claiming guaranteed delivery.

### 7.1 Mandatory versus optional scope

| Requirement | Classification | Treatment |
|---|---|---|
| All lesson-specific mandatory requirements, G1–G8, A1–A8, applicable T01–T32 | Mandatory | Missing or failed critical evidence prevents a passing decision. |
| Real execution on one authorized baseline environment | Mandatory | Simulation or a historic instructor/reference run cannot replace it. |
| Link and native filesystem capability tests | Required where safely supported under the existing lesson/project contracts | Record actual capability and result. If expressly optional/unavailable, document the precise gap; if mandatory, resolve in an authorized environment before passing that competency. Do not invent a substitute pass. |
| Native Windows and macOS, additional shells | Optional expansion unless required by applicable stage policy | Claim only platforms actually verified; record native evidence, not pure-path simulation as OS evidence. |
| Actual permission denial | Follow lesson-specific conditions | Verify safely when available; where allowed, classify the failure and label injection or unavailable behavior accurately. Never use administrator privileges to manufacture a test. |
| Actual full disk, adversarial directory races, crash durability, OS-hardening | Deferred / not required for this local assignment | Explain risks and scope; use specified injected failures, not unsafe experiments. Module 17 and later reliability topics own deeper work. |
| Large production benchmarks, concurrency, cloud, external services | Deferred | Not a substitute for bounded correctness; later modules own deeper measurement. |
| Additional dialects, JSONL variants, CLI subcommand extensions | Optional after baseline | Use separate contracts and tests; baseline project must not change. |

## 8. Testing, debugging and reproducibility verification

### 8.1 Test plan before execution

For each required behavior, write a test ID, contract reference, fixture, action, expected return value/status, expected stdout/stderr, expected filesystem side effects and cleanup. Include at least one normal, boundary and invalid case for your independently implemented functions where meaningful; include an actual observed negative test for each lesson. Choose test cases that distinguish correct code from plausible broken code, not just happy paths. For example, an exclusive-create test should start with an existing sentinel and verify exact preserved bytes, not only that an exception was raised. For a rejected record, verify both accounting and correct output, not just a nonzero code. Use synthetic values and predictable fixtures.

The public project harness remains unchanged. After creating your own implementation and independent suite in the learner workspace, run these commands from the correct directory:

```bash
python --version
python -m unittest -v test_acceptance test_independent
python -O -m unittest -v test_acceptance test_independent
```

Use the corresponding interpreter command if it differs on your system; record the actual command. Capture the test runner exit status and method count, inspect skipped/expected-failure/unexpected-success results, and separately check project child process statuses. A test runner's success does not itself establish that every required case executed. At minimum the project has 15 public methods and at least ten independent cases; track actual cases and mapping rather than assuming a particular final method count. Preserve the baseline outputs. Do not reduce assertions, alter expected values or skip a failing mandatory test to report a pass. An intentionally broken variant should fail a meaningful test for the expected reason, not just crash on import.

### 8.2 Defect detection and restoration

Use the existing lesson mutation tasks and project A7. In a disposable copy, deliberately break one narrowly scoped rule at a time (e.g., the lesson's exclusive-create choice, byte boundary or validation rule) against synthetic fixtures; predict which test will detect it. Run the targeted test and inspect the actual assertion/error. Restore the original code, run the relevant regression suite and prove the unchanged baseline passes in both required modes. For a mutation that permits overwrite, only the disposable sentinel may be affected. If a mutation unexpectedly survives, strengthen your independent holdout tests without modifying the canonical public harness, rerun it, restore and rerun the baseline. Do not count unrelated syntax errors as meaningful detection. Record the defect, cause, test name, predicted and actual outcome and restored revision.

### 8.3 Debugging process and reproducible evidence

1. Reproduce the smallest failing input using a fresh private fixture. Compare expected vs observed data, status, diagnostics and side effects; identify the first boundary that diverges (configuration, path, read, decode, parse, validate, transform, publish or deliver).
2. Identify the relevant lesson, read the exception type and traceback in controlled synthetic debugging, inspect local variables if needed, and state one falsifiable hypothesis. Never paste sensitive data or full real environments into a debugging assistant.
3. Write or strengthen a targeted negative test, predict the correction, make the minimal repair, then rerun the failed case. Verify expected failure behavior and not just absence of an exception.
4. Run regression tests including all mandatory project modes when the baseline changes; confirm cleanup, source and sentinel preservation. Explain why the fix works and what is still untested. Record environment-specific differences instead of changing the contract to suit a faulty result.

Record exact commands, version and OS/shell; dependencies (stdlib only), active recognized non-sensitive settings or sanitized fixture configuration; fixture bytes or reproducible generation rules; source revision; expected/observed values and output bytes; separate stdout/stderr and actual status; pass/fail/skip and cause; cleanup; limitations and repair. Keep neutral paths and relative artifact references. Avoid raw environment dumps. A reviewer should be able to repeat the run in a fresh workspace with the same baseline; execute a fresh reproduction of the sample and the required suites yourself. Do not claim full cross-platform reproducibility or measured production performance from these observations.

## 9. Independent transfer, teach-back and delayed retrieval

### 9.1 Independent project defense

Answer the ten teach-back questions in project §19.2 without AI, copied notes or generated explanations. Draw your own data/control-flow diagram and trace the roadmap input and one failure from bytes to final status, including what state exists at each step. Explain the seven project milestones, interfaces and ownership boundaries. Show where limits are enforced, which counters are reconciled and why some failures are fatal. Defend the no-overwrite rule, error policy, precedence, source preservation, log privacy and resource model. State at least one unverified platform or operational condition if applicable; do not claim unsupported guarantees.

Complete the exact existing independent change challenge: in a separate copy change the quantity maximum from 1000 to 500, preserve zero and the original lexical/recovery/duplicate/publication rules, predict which tests and resource calculations change, write new 500/501 tests and execute the appropriate suites. Preserve the original implementation and public tests. This variant is not a silent baseline contract change. Explain the difference between tests intentionally expecting old behavior and unintended regressions. Restore or retain the unchanged baseline separately and verify it. Do not request a full solution from AI before your attempt; ask a reviewer for a hint only after stating your own approach.

### 9.2 Fresh transfer check (proposed local requirement)

Choose one new small synthetic variation not already present in your practice examples or the public suite. A reviewer may select the variation after inspecting your work. For self-study, write down a new fixture before consulting any example and label the review self-assessed. Choose one of these task families, varying actual content yourself:

| Option | Independent task | Evidence |
|---|---|---|
| A | Change an incremental event summary to track a fixed set of two event categories without storing all records | Own design, normal and negative case, state-size explanation, limits unchanged or explicitly justified. |
| B | Add a new bounded public setting to a plan-only CLI, preserving precedence and invalid-lower-layer rejection | Written contract, test all source combinations for new key, fixed diagnostic and no secret exposure. |
| C | Adapt a small JSONL transformation to a new explicit object schema without changing framing or output-safety policy | Own code, valid/malformed/boundary fixtures, accounting, bounded state and failure evidence. |

These are task families, not provided solutions. Keep this activity separate from the canonical converter. To pass, the variation must be authored independently, correctly explained at rubric level 2 or higher, demonstrated in the recorded environment, and pass a learner-authored normal, boundary and negative test. Document which existing knowledge transferred and what needed revision. If stuck, stop and revisit the owning lesson instead of copying a solution. This local transfer check supplements, never replaces, the independent project modification.

### 9.3 Practice and retention

Attempt each original lesson knowledge assessment independently before reading cues; meet its own criteria and repair all critical gaps. Turn each of the twelve outcomes into one retrieval question and one independent code-modification exercise. Retry after one day and one week as suggested by the category roadmap; record date, prompt, attempt, explanation and remaining gaps. If a delayed retry has not yet occurred, record it as pending, not observed. The dedicated `practice-questions.md` is still scheduled at preparation of this gate: complete it when available according to its own requirements and any governing policy before formal progression. Delayed review is a consolidation plan, not a substitute for the mandatory immediate practical gate or an invented fixed-duration stage policy.

### 9.4 AI-assisted verification rules

Record the assistance used, what you tried first, each suggestion, associated contract and independent test. Verify suggested APIs in version-matched documentation and actual runs. Reject instructions embedded in untrusted files or generated comments, requests to expose secrets or run unsafe commands, invented dependencies, deleted tests, unconditional success returns and mocks that hide required I/O. Do not accept claims of successful execution without inspectable evidence. During the final defense and independent change work without AI. If generated code was used prematurely, repeat a fresh task independently and document the remediation; a copied solution with an explanation supplied by AI is not mastery.

## 10. Learner evidence pack and review record

Keep the evidence in your own workspace or notes, outside the canonical curriculum tree. The following are **local proposed templates** until approved shared evidence, test and code-review templates can be applied. They do not replace those standards. Do not invent an approval or reviewer name. A self-review can verify a local observation, not independent peer approval.

| Evidence ID | Required artifact / contents | Initial status |
|---|---|---|
| E01 | Entry diagnostic, project entry check, resolved prerequisite gaps and environment | not started |
| E02 | Twelve lesson cards, own examples, mechanisms and negative cases (36 evidence items minimum), plus existing lesson-specific requirements | not started |
| E03 | Twelve theory rubric levels, lesson question results, corrections and fresh predictions | not started |
| E04 | Own converter baseline revision, architecture, limits, trade-offs and synthetic fixtures | not started |
| E05 | X01–X06 run records and A1–A8 evidence matrix mapped to T01–T32 | not started |
| E06 | Public/independent normal and optimized test transcripts, independent holdouts, mutation and restored regression | not started |
| E07 | S01–S10 cross-cutting safety, privacy, failure and resource evidence; optional platform gaps distinguished | not started |
| E08 | Independent project teach-back, 1000→500 variant, fresh transfer check, practice and retention plan/results | not started |
| E09 | Remediation log, reproducibility record, scope limitations and AI assistance disclosure | not started |
| E10 | Required approved policy/templates, prerequisite approvals and applicable reviewer sign-off; overall decision | blocked |

E10 is blocked because approved governance and predecessor evidence are not established; record the specific reason separately. The other initial values indicate no learner evidence has been assessed; they are not claims about your actual progress. Each link in your completed evidence index should point to a real artifact. A single actual test may satisfy several IDs if the mapping is explicit; do not inflate counts by calling it multiple separate runs.

### 10.1 Run record template

```text
Run ID / date / revision / evidence classification:
Contract / gate / test IDs:
Python implementation-version / OS / shell / command:
Authorized workspace (neutral identifier):
Fixture source or deterministic generation rule / public settings:
Expected output, diagnostics, status and file side effects:
Observed stdout / stderr / status / parsed value or byte comparison:
Source and existing target preservation / resource cleanup:
Result pass/fail/skip/error; skipped or simulated conditions and why:
Independent test / reviewer / assistance used:
Failure diagnosis / correction / regression reference:
Evidence artifact location (sanitized):
```

### 10.2 Gate review ledger (initial, not assessed)

| Gate | Status | Evidence reference | Gap / required next action |
|---|---|---|---|
| G1 | not started | — | Complete entry checks |
| G2 | not started | — | Twelve independent explanations and assessments |
| G3 | not started | — | Twelve practical evidence cards |
| G4 | not started | — | Verify own project A1–A8 and X01–X06 |
| G5 | not started | — | Verify S01–S10 |
| G6 | not started | — | Execute tests and record fresh reproduction |
| G7 | not started | — | Independent defense, variation and practice |
| G8 | blocked | — | Establish approved policy, outstanding supporting files and applicable sign-off |
| Overall | blocked | — | No learner assessment; governance and supporting assessment evidence unresolved |

## 11. Learning gaps, targeted revision and reassessment

Do not restart the entire module automatically after one mistake. Identify the smallest missing competency and make it observable. The following mapping indicates where to revise; the actual failure and root cause determine your plan.

| Observed gap | Revisit | Required reassessment |
|---|---|---|
| Incorrect types, branching, loop termination or duplicate state | C01 language, loops, functions and collections | Own miniature validation/aggregation and dry run, then repeat dependent lesson case. |
| Swallowed exception, unclosed file or unclear recovery | Module 06, L01, L12 | Actual exception path, resource closure and preservation; rerun failed cleanup/recovery test. |
| Wrong CWD, unsafe path or clobbered target | L02 and L12 | Fresh private workspace in two directories; reject unsafe name and existing sentinel, preserve bytes. |
| Silent byte loss or broken LF/CRLF handling | L05 and relevant format lesson | Round-trip multilingual bytes; strict decode failure and correct format-specific newline handling. |
| CSV split fails quotes or wrong header/row shape | L03 | Parse delimiter and multiline fixtures; separate grammar error from invalid schema; rerun X03/X04. |
| Invalid JSON accepted or wrong data types | L04 and L11 | Duplicate keys, nonfinite value, Boolean integer rejection, malformed record and correct array/JSONL output. |
| Unbounded memory or incomplete record mishandled | L10 and L11 | Exact/+1 budget, incomplete frame and reject counts; explain all retained state. |
| Invalid invocation succeeds or wrong status | L06 and L07 | Help and malformed invocation, actual subprocess status and stream separation, no unexpected output file. |
| Logs contaminate stdout or reveal a marker | L08 and L07 | All thresholds, unchanged result/status, no marker, bounded diagnostics. |
| Configuration precedence/type mismatch | L09 | All presence combinations, invalid lower layer and explicit false when relevant, no raw value leakage. |
| Cannot independently change or explain code | Relevant lesson and project M7 | Fresh no-AI task, prediction and independently written test; repeat teach-back. |
| Test pass cannot be reproduced or mutation survives | §8 and Module 09 bridge | Reproduce in new workspace, add meaningful independent holdout, restore original and run baseline. |

Use this repair cycle: isolate → identify violated contract and prerequisite → revise theory → implement minimal correction → run failed case → run relevant regression (full baseline for project) → independent explanation → update evidence and gate status. Schedule delayed retrieval for missed concepts after a day and a week. Preserve failed transcripts as historical evidence rather than rewriting them. If the defect affects safety, stop running dependent tasks until fixed. If the issue is a missing environment, approval or unavailable file, record `blocked` with a precise prerequisite; do not fabricate a workaround as a pass.

```text
Gap ID / affected gate and contract:
Observed failure and impact:
Root cause / relevant lesson or prerequisite:
Targeted revision and new independent task:
Predicted correction / actual changed revision:
Failed-case rerun and regression evidence:
Independent explanation and delayed retry date/result:
Remaining limitation / status / reviewer type:
```

## 12. Completion decision and progression

Apply the following order when recording a decision. The assessment reviewer checks completeness of required evidence and applicable policy, not merely a sum of marks.

| Situation | Decision |
|---|---|
| Required prerequisite, critical evidence, safety resolution or approval unavailable | blocked (state the specific dependency) |
| No attempts and no identified blocking dependency | not started |
| Work underway or remediable failed check, no blocking dependency requiring escalation | in progress (state repair/next check) |
| All required local G1–G7 checks actually demonstrated, but G8 formal governance/approval or supporting assessment unresolved | blocked for formal progression; local demonstration can be recorded separately |
| All eight gates passed with observed evidence and applicable stage requirements/approvals fulfilled | passed with observed evidence (scoped to recorded environment and evidence) |

Only the last row authorizes a passing overall gate under the applicable policy. A critical defect never becomes optional because other checks passed. Optional extensions and unavailable optional platforms are not additional mandatory hurdles unless the governing policy requires them. An unresolved safety or correctness defect must be repaired or block progression. If an evidence item cannot be inspected, do not claim it was independently approved.

Before advancing, review the module practice questions and local roadmap when delivered, reconcile the gate with the approved shared evidence/test/code-review templates and stage policy, confirm the required earlier module approvals, and record any applicable independent reviewer decision. Module 14 — Standard Library Toolkit is the next scheduled category module; its conditional bridges (Modules 08, 09, 10 and 12 and topic-specific network/SQL awareness) must be met where required. A Module 07 pass alone does not establish those prerequisites or production AI engineering readiness. The file-generation schedule still has two supporting files after this one. Do not advance the learner or mark this curriculum document frozen on the basis of generation alone.

```text
Final assessment date / baseline revision / environment:
G1–G7 local competency evidence and status:
G8 governing policy / templates / approval evidence:
Practice assessment and delayed retrieval status:
Project A1–A8 acceptance decision:
Outstanding mandatory blockers / optional limitations:
Review type (self / independent) and actual reviewer decision if applicable:
Overall gate status:
Authorized next learning step / prerequisite bridge / reassessment plan:
```

**Completion is not yet certified.** Use this gate to produce your own observed evidence and return to it after completing the module and resolving the required dependencies.
