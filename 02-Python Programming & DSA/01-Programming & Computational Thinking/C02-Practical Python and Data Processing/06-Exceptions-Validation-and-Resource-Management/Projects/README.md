# Projects — Exceptions, Validation, and Resource Management

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** 06-Exceptions-Validation-and-Resource-Management  
**Location:** `Projects/README.md` · **Scheduled position:** 10/88 (category), 10/14 (module)  
**Baseline:** CPython 3.13 · Standard library only

## 1. Start here

This directory contains the practical integration project for Module 06. Read this index before beginning the lab and use it again when organizing your implementation and evidence. The purpose is to turn the eight technical lessons into an independently implemented input reader that behaves predictably under failure, distinguishes invalid data from failed operations, and closes resources it owns.

| Project | Specification | Suggested effort | Learner status |
|---|---|---|---|
| Project 01 — Validated Input and Resource Cleanup Lab | [Open the project specification](01-validated-input-and-resource-cleanup-lab.md) | 4–6 hours, adjusted for mastery within the module's 20–30-hour budget | Not assessed |

The specification is the authoritative source for exact requirements, examples, test scenarios and acceptance criteria. This README is a navigation and operating guide, not a second specification, source implementation, or proof of completion. If you download these Markdown files individually, put them in their original curriculum locations to make relative links work. The directory contains only two canonical documentation files:

```text
Projects/
├── 01-validated-input-and-resource-cleanup-lab.md
└── README.md
```

Your code, generated fixtures, test logs and personal notes belong in a separate learner-owned scratch directory. They are not additional files in the canonical curriculum tree. Record your own progress in your learner notes or an editable copy of the status table below; leave this reference README and the specification unchanged.

## 2. Objectives and preparation

By the end of the project, you should be able to design explicit input contracts, distinguish source failures from invalid rows and programming defects, translate known errors without losing their causes, apply a caller-selected recovery policy, and demonstrate that actual acquired file handles close during normal and exceptional execution. The result must reconcile accepted and rejected records, reject invalid input even under optimization, and be independently reproducible and explainable.

Prerequisites: C01 modules 02–05 (types, branching, loops, functions and relevant collections); strings, lists, dictionaries, simple imports, terminal basics and the eight Module 06 lessons. You need only the minimal exception-class syntax and file API preview taught in this module. You do not need a full object-oriented design, custom context manager, CSV/JSON reader, database or CLI framework.

Complete the lessons in their scheduled order (File 06 before File 05):

| Order | Associated lesson | Skill you must use |
|---:|---|---|
| 1 | [01 — Exceptions, validation and useful errors](../SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md) | Explicit contracts and useful errors |
| 2 | [02 — Syntax, runtime and logic errors and tracebacks](../SC01-Error-Taxonomy-and-Exception-Handling/02-syntax-runtime-and-logic-errors-and-tracebacks.md) | Reproduce, classify and debug failures |
| 3 | [03 — Try, except, else, finally and raise](../SC01-Error-Taxonomy-and-Exception-Handling/03-try-except-else-finally-and-raise.md) | Narrow protected operations and propagation |
| 4 | [04 — Exception hierarchy, specific catches and cleanup](../SC01-Error-Taxonomy-and-Exception-Handling/04-exception-hierarchy-specific-catches-and-cleanup.md) | Correct catch selection and source-error separation |
| 5 | [06 — Exception chaining, notes and custom hierarchies](../SC01-Error-Taxonomy-and-Exception-Handling/06-exception-chaining-notes-and-custom-hierarchies.md) | Custom `RecordError`, explicit causes and safe notes |
| 6 | [05 — With statement, resource lifetime and file-handle cleanup](../SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md) | Ownership and actual file closure |
| 7 | [07 — Validation at boundaries and fail-fast vs recovery](../SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) | Strict/quarantine policy and accounting |
| 8 | [08 — Assertions are not untrusted-input validation](../SC03-Boundary-Validation-and-Recovery-Policy/08-assertions-are-not-untrusted-input-validation.md) | Required checks in normal and optimized execution |

Before starting implementation, complete the [entry diagnostic](01-validated-input-and-resource-cleanup-lab.md#31-entry-diagnostic-before-implementation) without AI assistance. Explain why exact types matter, where conversion errors belong, what `with` does to file handles, why a missing source is not an empty batch, and why assertion-based input validation is unsafe. If you cannot explain a requirement, revisit its lesson and retry the diagnostic. For a preliminary file-reading exercise use File 05; `StringIO` may help you practice parsing, but final cleanup evidence must use real files. The later Module 07 text-file lesson is an optional preview once available, not a dependency on an unfinished curriculum file.

## 3. Environment and workspace setup

| Requirement | Guidance |
|---|---|
| Python | CPython 3.13.x; no GPU, cloud account or administrator access |
| Editor and terminal | Any local text editor and shell that can run Python scripts |
| Libraries | Built-ins, `pathlib`, `tempfile`, `unittest`; optional `unittest.mock` for controlled failure injection |
| Data | Small synthetic UTF-8 text fixtures only |
| Resources | Local CPU, writable scratch directory and a few kilobytes of fixture data; no external services or paid dependencies |

Open a fresh directory you own outside the curriculum tree using your file manager or editor. Run these commands from that directory:

```text
python --version
python -E -c "import sys; print(sys.version); print(sys.flags.optimize)"
```

Confirm the interpreter is Python 3.13.x and the second command reports optimization level `0`. If your command is `python3` or `py -3.13`, substitute it consistently. `-E` ignores Python-specific environment variables; it is not a security sandbox. No package installation is required. Record the version, OS, actual command and working directory (redact personal paths if shared).

Create these learner-owned files as you implement the milestones; this is a proposed layout, not an existing implementation:

```text
validation_lab_scratch/
  lab.py         # parser, source and processing components
  demo.py        # repeatable synthetic examples / local entry point
  test_lab.py    # independent unittest suite
  notes.md       # decisions, status, actual evidence and limitations
  fixtures/      # optional persistent synthetic fixtures
```

Follow the specification's [environment and safety rules](01-validated-input-and-resource-cleanup-lab.md#4-environment-setup-and-safe-operating-rules). Use fresh temporary directories under your scratch workspace for automated tests. Never run experiments against real business records, system paths, symlinks, special files or network shares. Do not change system permissions to trigger errors. Do not overwrite unrelated files or edit the frozen curriculum. Do not accept arbitrary paths or untrusted callback code: paths and injection seams are supplied by your own trusted test code.

## 4. Contract at a glance

Read the full [input and output contract](01-validated-input-and-resource-cleanup-lab.md#6-input-and-output-contract) before coding. The following checkpoints are summaries, not substitutes for the detailed grammar, precedence, exception codes, framing and report rules in §6.

| Boundary | Required behavior |
|---|---|
| Configuration | Exact `str` mode `strict` or `quarantine`, exact `int` budget 0–100 inclusive (Boolean rejected). Validate both before opening. Recommended interface defaults: strict, budget 10. |
| Source | Ordinary read-only local file, UTF-8 strict decoding with universal newline handling. Read at most 4097 decoded characters; reject >4096; at most 100 framed rows before processing. |
| Row | `ID` followed by one literal pipe and `QUANTITY_TEXT`. No header, quoting or CSV semantics. ID: 1–16 ASCII letters, digits or hyphen; repeated IDs allowed. Empty internal rows are invalid; empty file has zero rows; no silent stripping. |
| Quantity | Pure parser expects exact `str` of at most 32 characters; ordinary base-10 `int(raw)` grammar; exact integer 0–1000 inclusive. Wrong argument type is `TypeError`; conversion errors are chained `RecordError` with fixed reason codes. |
| Policy | Strict: first invalid row aborts. Quarantine: tolerate exactly the budget; next invalid row aborts. Fatal configuration/source errors and unexpected failures abort in either mode. |
| Output | New in-memory report only after successful context exit. Exact fields and counts follow §6.5; no partial success on abort, no durable publication. |
| Diagnostics | Distinct `RecordError`, `ConfigurationError`, `SourceError`, `BatchRejected`; safe note on known row error, explicit causes for translations, fixed outward error categories. Unexpected exceptions propagate. |

This project is a text-to-domain adapter, not the structured-record integer boundary of File 07. Do not silently change either contract. Do not use `assert` for validation, security, required accounting, cleanup or mandatory test checks. Internal exception chains can contain sensitive data; `from None` does not erase it. Keep diagnostic evidence redacted and use only controlled outward categories.

The [expected examples](01-validated-input-and-resource-cleanup-lab.md#7-observable-examples-and-expected-results) include a valid fixture with total quantity 1012 and a mixed fixture of four rows. For that mixed fixture, quarantine budget 2 yields two accepted rows, two rejected rows and total 1000; budget 1 aborts; strict aborts at row 2. These are expected results to predict and compare, not claims about your code. Verify the exact dictionaries and exception causes specified there.

## 5. Implementation workflow

First run the [guided preparation probe](01-validated-input-and-resource-cleanup-lab.md#8-guided-preparation--verify-primitives-not-a-solution) in a scratch file named `cleanup_probe.py`. It is a small resource-lifetime demonstration, not the project solution.

```text
python -E cleanup_probe.py
python -E -O cleanup_probe.py
python -E -OO cleanup_probe.py
```

The last run is optional unless claiming `-OO` support. The expected observation is an open real handle inside the context and a closed handle after the injected `RuntimeError`. Copy the observed output into your notes and explain why holding the reference matters. The probe's observation handler is not a recovery policy to copy into the project.

Then implement your own components using the [seven independent milestones](01-validated-input-and-resource-cleanup-lab.md#9-independent-implementation-milestones). Start small; retain evidence before advancing.

| Milestone | Work and completion checkpoint |
|---|---|
| M1 — Contract | Write the contract and decision table; predict fixture outcomes and justify caller policy. |
| M2 — Pure parsing | Implement quantity and row validators, reason codes, causes and notes; test before file access. |
| M3 — Configuration/source | Reject invalid configuration before acquisition; add narrow acquisition/read translation, bounded framing and real source-failure tests. |
| M4 — Orchestration | Compose processing with `with`; catch only expected record errors at the record boundary; reconcile and return only after successful cleanup. |
| M5 — Ownership | Observe retained actual handles on success and failure; inject a preconstructed unexpected exception and verify identity and closure. |
| M6 — Verification | Complete T01–T28, repeat normal and optimized runs, detect both controlled mutations, restore code and rerun. |
| M7 — Defence | Reproduce the project in a clean scratch directory, document decisions and limitations, and defend/debug/modify the code independently. |

The caller selects strict or quarantine; the orchestrator applies the selected policy. The reader borrows the handle, and the processing context owns it after acquisition. Do not add unrelated network, database, retry, parallel or persistence features. The detailed architecture and suggested interfaces are in the [functional scope](01-validated-input-and-resource-cleanup-lab.md#5-functional-scope-and-architecture).

Once you have implemented `demo.py`, run it from the scratch directory:

```text
python -E demo.py
```

This is the proposed local script entry point, not a command for an already supplied source file. If you chose equivalent filenames, update the commands in your notes. The demonstration should generate or use authorized synthetic fixtures, display controlled expected/actual report comparisons, and handle known outward failures without exposing raw input or traceback. It does not replace the test suite.

## 6. Verification and acceptance

Use the full [T01–T28 verification matrix](01-validated-input-and-resource-cleanup-lab.md#10-test-design-and-verification-matrix). It specifies minimum scenarios, not a fixed number of test methods. Implement and run your own tests; use `unittest.TestCase` assertion methods, not Python `assert`, for checks that must survive optimization. Record subcases separately from methods. Include exact dictionary equality, error type/code/cause, note safety, ordering, reconciliation, configuration before open, real missing files and malformed UTF-8, source/row boundaries, and an actual handle retained after each relevant exit. Do not substitute mocks for real cleanup evidence. Simulate permission/read failures safely beneath the appropriate translation boundary.

Run from the directory containing your completed `test_lab.py`:

```text
python -E -m unittest -v test_lab
python -E -O -m unittest -v test_lab
python -E -OO -m unittest -v test_lab
```

Normal and `-O` are mandatory; `-OO` is optional unless support is claimed. Use unchanged tests and fixtures in every mode. Inspect the discovered test count, per-test result and process status (`$?` in a POSIX shell, `$LASTEXITCODE` in PowerShell immediately after the command). An exit code zero with no meaningful tests is insufficient. Record skips, failures and errors honestly. Do not hide or weaken checks to pass. Read the [mutation and debugging procedure](01-validated-input-and-resource-cleanup-lab.md#102-mutation-and-independent-debugging): detect both a broken range check and missing cleanup in disposable copies, preserve meaningful failure evidence, restore the original bytes or verified diff and rerun the suite. Retain and close leaked test handles in test-owned cleanup even if the mutant test fails.

All nine [project acceptance gates](01-validated-input-and-resource-cleanup-lab.md#13-measurable-acceptance-gate) are mandatory. No aggregate score compensates for a critical failure.

| Gate | Evidence to locate in learner submission | Status |
|---|---|---|
| A1 — Contract | Explicit contract and parser/row tests T01–T08 | Not assessed |
| A2 — Source | T14–T20, T26; invalid config prevents open; real missing path and malformed encoding | Not assessed |
| A3 — Correctness | T09–T13, T27; exact report and accounting; no report on abort | Not assessed |
| A4 — Resource lifetime | T21–T23, T25; retained actual handles closed; injected error identity | Not assessed |
| A5 — Error contract | Distinct errors, explicit causes, safe notes, unexpected failures propagate | Not assessed |
| A6 — Required validation | Mode-independent checks; no mandatory assertions or assertion-only side effects | Not assessed |
| A7 — Test integrity | All required scenarios; both mutants detected; restored suite passes | Not assessed |
| A8 — Safety/reproducibility | T24, synthetic bounded scratch data, fresh run, actual evidence and limitations | Not assessed |
| A9 — Independent engineering | Explain, modify and debug without AI; unseen variation and independent evidence | Not assessed |

If any gate fails, return to the relevant milestone, record the actual defect and correct it, then rerun unchanged tests. This index and author demonstrations are not a learner acceptance record.

## 7. Deliverables and progress record

Submit learner-owned `lab.py`, `demo.py`, `test_lab.py`, `notes.md` (or documented equivalents) plus repeatable synthetic fixture generation. Record the link to your implementation in your own notes, not a fictitious canonical source link. For example, after the files exist and if `notes.md` is alongside the scripts, the Markdown link syntax is `[My implementation](lab.py)` and `[My tests](test_lab.py)`. These examples are literal templates, not live links from this README. If using a repository, record a stable learner-owned repository location and revision only after you have created it and ensured no private material is exposed.

Follow the [complete deliverables and reproducibility instructions](01-validated-input-and-resource-cleanup-lab.md#12-deliverables-and-reproducibility). Your notes should include:

- Environment, commands, reproducible setup, exact contract and policy decisions.
- Architecture, ownership, relevant trade-offs and expected versus actual reports.
- Redacted error transcript with safe category, cause type and record position where relevant; no raw values, path or secret exposure.
- Actual observed handle states and exception identity; test counts, exit codes and all known limitations.
- Mutant detection, restored-test evidence, independent bug diagnosis and correction, and AI assistance disclosure.
- Clean scratch rerun and evidence from the independent defence prompts in §13.

Do your first independent attempt without AI. If you later use AI for a limited explanation or patch, explain every changed line, inspect the diff, check dependencies and run independent tests. Reject changes that delete tests, mock away required actual closure, weaken validation, swallow failures or report success without evidence. Independently demonstrate a new fixture and modify/debug your code without AI before claiming mastery.

Copy this status table into your learner notes and update after the lab. Attach actual evidence, not self-awarded completion marks.

| Checkpoint | Current status | Learner evidence reference (fill after work) |
|---|---|---|
| Technical prerequisites and diagnostic | Not assessed | Pending |
| Guided cleanup probe | Not assessed | Pending |
| M1–M7 implementation | Not assessed | Pending |
| T01–T28 tests and two mutation checks | Not assessed | Pending |
| A1–A9 acceptance and independent defence | Not assessed | Pending |
| Clean-run reproduction and known limitations | Not assessed | Pending |

## 8. Return to module learning

After completing the lab, return to the module's completion process. The next scheduled curriculum document is the module-level `../README.md` (11/88, 11/14), followed by `../completion-gate.md`, `../practice-questions.md` and `../roadmap-Exceptions-Validation-and-Resource-Management.md`. These paths are planned navigation targets, not active links until those files are available. The project-specific acceptance gate above is available now; the module-level gate is a distinct future document and must be satisfied before claiming module mastery.

The habits developed here transfer to the personal-expense-ledger CLI, data-quality-and-transformation pipeline and reusable Python validation library in later learning. General text/CSV/JSON and CLI processing belong to Module 07; custom context-manager construction belongs to Module 12. Formal project acceptance depends on your own work, not on the existence of these two documentation files.
