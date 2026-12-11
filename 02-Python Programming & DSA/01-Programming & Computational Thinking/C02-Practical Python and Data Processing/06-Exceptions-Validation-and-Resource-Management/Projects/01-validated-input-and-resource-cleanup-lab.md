# Project 01 — Validated Input and Resource Cleanup Lab

**Discipline:** 02-Python Programming & DSA · **Stage:** 01-Programming & Computational Thinking · **Category:** C02-Practical Python and Data Processing  
**Module:** 06-Exceptions-Validation-and-Resource-Management · **Directory:** Projects/  
**Scheduled position:** 09/88 category; 09/14 module · **Level:** beginner-to-integrated practical engineering · **Python baseline:** CPython 3.13  
**Project type:** independent implementation with guided preparation. **Learner status:** not started. **Suggested effort:** 4–6 hours within the module's overall 20–30-hour study budget; extend as needed for mastery.

## 1. Overview and problem statement

Imagine that a small internal inventory operation receives synthetic order references and quantities from a local text fixture. A downstream process expects reliable integer quantities, not arbitrary strings. Some input rows are invalid. Some files may be missing or unreadable. A developer may introduce a bug while reading or processing the data. In all these situations, the application must distinguish a rejected record from a failed operation and release any file that it successfully opened.

Your assignment is to build a small **validated input reader** that returns an accurate, in-memory processing report or raises a well-defined exception. A successful run alone is insufficient: you must prove that required validation survives optimization and that real file handles are closed after both normal and exceptional execution. You must be able to explain why each error is handled at its chosen boundary.

This is not an enterprise inventory application, a production ingestion service, or an authorization system. It is a controlled laboratory for the engineering habits that those systems require. You will design, implement, test, debug and defend your own code. This document supplies requirements, observable examples and guided preparation; it does not supply the finished implementation or a completed test suite.

## 2. Learning objectives and industry context

On completion, independently demonstrate that you can:

- Translate a domain requirement into explicit type, format, range and resource constraints.
- Distinguish syntax errors, runtime exceptions and logic defects; use a traceback to find the actual cause.
- Use narrow `try` regions, specific catches, `else` where useful, `raise` and `with` appropriately.
- Build a pure quantity parser and translate a conversion failure into a custom `RecordError` while preserving its cause.
- Separate low-level file acquisition/reading failures from invalid domain records and unexpected implementation failures.
- Implement a policy decision made by the caller: stop at the first invalid row or continue within a bounded rejection budget.
- Produce a count-reconciled report without silent coercion, fabricated data, or partial success after fatal failure.
- Observe actual handle closure rather than assuming that a successful read proves cleanup.
- Execute automated positive, boundary, negative and failure tests in normal and optimized interpreters.
- Document the contract, safe diagnostic evidence, corrections and independently defend engineering decisions.

These skills transfer to software services that validate requests, data pipelines that track rejected rows, ML preprocessing that must not silently change training features, and AI applications that validate tool inputs before performing side effects. In a later ledger CLI, data-quality-and-transformation pipeline and reusable Python validation library, the same distinction between a pure validator, a resource owner and a recovery owner will remain useful. No real production integration is required here.

## 3. Prerequisites and curriculum integration

Read and complete the independent exercises in the eight Module 06 topics in their scheduled order. C01 functions, branching, loops, strings, lists and dictionaries are required. You should be able to write a function, return a dictionary, traverse a list, import a local module and run a script from a terminal. The minimal exception-class syntax in File 06 is sufficient; full OOP is not required.

| Prior lesson | Skill used in this project |
|---|---|
| [01 — Exceptions, validation and useful errors](../SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md) | Quantity contract and useful messages |
| [02 — Syntax, runtime and logic errors and tracebacks](../SC01-Error-Taxonomy-and-Exception-Handling/02-syntax-runtime-and-logic-errors-and-tracebacks.md) | Reproduce, classify, locate and correct a failure |
| [03 — Try, except, else, finally and raise](../SC01-Error-Taxonomy-and-Exception-Handling/03-try-except-else-finally-and-raise.md) | Narrow handlers and propagation |
| [04 — Exception hierarchy, specific catches and cleanup](../SC01-Error-Taxonomy-and-Exception-Handling/04-exception-hierarchy-specific-catches-and-cleanup.md) | Distinct source failures and unexpected exceptions |
| [06 — Exception chaining, notes and custom hierarchies](../SC01-Error-Taxonomy-and-Exception-Handling/06-exception-chaining-notes-and-custom-hierarchies.md) | `RecordError`, explicit causes, safe notes |
| [05 — With statement and file-handle cleanup](../SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md) | Actual file ownership and closure probe |
| [07 — Boundary validation and fail-fast vs recovery](../SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) | Explicit policy, reason codes and reconciliation |
| [08 — Assertions are not untrusted-input validation](../SC03-Boundary-Validation-and-Recovery-Policy/08-assertions-are-not-untrusted-input-validation.md) | Mode-independent validation and test integrity |

### 3.1 Entry diagnostic (before implementation)

Without AI assistance, explain or sketch: (1) why `bool` must not be accepted when an exact integer is required; (2) where to catch an `int()` conversion `ValueError`; (3) whether `with` suppresses a file-body exception; (4) why a failed source cannot be treated as an empty batch; (5) what changes under `python -O`; (6) how to observe a closed handle after an exception. If you cannot explain one item, revisit the relevant lesson and retry. Record answers, not a self-awarded score.

For real file work, use the minimal text-file API preview in File 05 and, if needed, the text-file topic in Module 07 when available. `StringIO` is a useful preliminary alternative for parser practice but cannot substitute for the final real-file cleanup evidence. Do not implement custom context managers (Module 12), general CSV/JSON readers or full CLI interfaces (Module 07), formal test architecture (later testing modules), package publishing, network clients or databases in this lab.

## 4. Environment, setup and safe operating rules

Use Python 3.13 with the standard library only. Required: Python interpreter, editor, terminal, writable learner-owned scratch directory and a few kilobytes of fixture data. Suggested standard library: `pathlib`, `tempfile`, `unittest`; optional `unittest.mock` if you can explain its scope. No paid service, internet access, GPU, administrator privileges, external data, package installs or credentials are required. On systems where the Python 3.13 command is `python3` or `py -3.13`, substitute consistently.

```text
python --version
python -E -c "import sys; print(sys.version); print(sys.flags.optimize)"
```

Verify version 3.13.x and optimize level zero before beginning. `-E` ignores Python-specific environment variables for reproducible runs; it does not sandbox code. Use a fresh directory you own, outside the canonical curriculum tree; do not edit the frozen learning files. All fixture paths must be constructed by the learner from that directory or a `TemporaryDirectory` inside the scratch directory. Do not accept arbitrary external paths, symlinks, devices, pipes or network shares. Only small, ordinary synthetic local files are in scope. This is a trusted fixture-path assumption, not a general secure path sandbox. Do not simulate permission denial by changing system permissions. Do not write to the source or overwrite existing unrelated files. No real customer information, secrets or unrestricted tracebacks in evidence.

Proposed learner-owned scratch layout (not new curriculum files; names are recommended):

```text
validation_lab_scratch/
  lab.py                 # your implementation
  demo.py                # your repeatable synthetic examples
  test_lab.py            # your independent automated tests
  notes.md               # contract, decisions, evidence, limitations
  fixtures/              # only if you choose persistent synthetic fixtures
```

Create fixtures in temporary directories for automated tests; retain open handles only as long as needed to verify closure. Do not check in generated bytecode, secrets, or machine-specific absolute paths. The only canonical artifact supplied here is this project specification. A later project index will describe how to locate your own implementation.

## 5. Functional scope and architecture

### 5.1 Required components

| Component / proposed interface | Responsibility | Not its responsibility |
|---|---|---|
| `parse_quantity(raw)` | Pure text-to-integer conversion with exact type, length and range checks | File access, recovery decisions, printing |
| `parse_record(line, position)` | Split a framed row, validate ID, call quantity parser, attach safe record note, return validated dict | Catch arbitrary exceptions or choose recovery |
| `validate_policy(mode, max_rejections)` | Validate configuration before any resource acquisition | Read files or default invalid settings silently |
| `open_text(path)` | Open authorized ordinary file as UTF-8 text in read-only mode; translate expected acquisition failures | Own returned handle after transfer |
| `read_text(handle)` | Borrow open handle and read at most 4097 decoded characters; translate expected read failures | Close the borrowed handle or return a truncated prefix as a complete source |
| `process_file(path, mode='strict', max_rejections=10, opener=open_text, reader=read_text)` | Own resource, bound and frame source, apply caller-selected policy, construct complete report | Publish partial success, suppress unknown failures or persist data |
| `demo.py` | Caller selects policy, constructs fixtures, displays a controlled result or known error category | Expose raw input from rejected records or raw traceback at an outward boundary |
| `test_lab.py` | Independently verify public behavior and actual resource closure | Replace implementation with a mock or assume a success flag proves correctness |

Function names are the recommended contract used by the examples and verification instructions. You may choose different names only if you document equivalent interfaces and adapt the demonstration/test commands consistently. The opener and reader are trusted test seams (callables supplied by your code, never arbitrary user input). A successful opener transfers ownership of a standard file handle to `process_file`; the reader borrows it. No custom context-manager implementation is necessary.

### 5.2 Control flow and ownership

```text
caller chooses policy and authorized scratch path
    |
    validate configuration (before open)
    |
    acquire read-only file --> expected acquisition failure: SourceError
    |
    WITH file (owner: process_file)
        read bounded text --> expected read/decode failure: SourceError
        check source limits and frame rows
        for each row:
            try only record validation
                known RecordError --> caller's policy: reject or abort
                unexpected failure --> propagate
            on success: append validated record, update total
        construct reconciled report
    EXIT context (close attempted on ordinary exits)
    |
    only after successful exit: return complete report
```

Use the narrow `try` around record validation, not the entire source read and accounting workflow. Use a helper to translate only known acquisition failures around the `open` call and a separate helper to translate expected read failures around the `read` call. No intervening user processing between successful acquisition and context entry. An exception from closure itself must propagate; it is not a rejected row and must not produce a success report. A cleanup attempt is not a guarantee that cleanup succeeds in every environment. A hard process kill or power loss is beyond this lab.

## 6. Input and output contract

### 6.1 Source representation and limits

This is a minimal delimiter-separated **lab format**, not CSV. No header, quoting, escapes, multi-line records or arbitrary delimiters. Each row is `ID|QUANTITY_TEXT`; precisely one `|` is required. Open using UTF-8 with default universal newline handling (`newline=None`), strict decoding and mode `r`. LF, CRLF and CR are normalized to LF. Reject decoding failures at the source boundary. A UTF-8 BOM is not stripped: if it appears before the ID, that ID violates the ASCII allowlist.

Read at most 4097 decoded characters. A length greater than 4096 is a fatal source error. This is a character limit after newline normalization, not a byte limit or a guarantee about total interpreter memory. Do not use an unrestricted `read()`. For this bounded fixture, split the complete accepted text on `\n`; remove exactly one trailing empty segment if the text ends in `\n`. An empty file contains zero rows. An empty line within the source, including a file containing only a newline, is an invalid row. A final row without a newline is valid. Do not use `strip()` on the whole source or `splitlines()` (the latter recognizes other line separators). Validate the maximum 100 rows before any row processing. Positions are one-based physical framed-row numbers. Source framing is separate from individual record validation. The fixture is stable throughout processing; concurrent modification and hostile files are not supported.

### 6.2 Field constraints and pure parser

| Field | Accepted representation | Rejected examples |
|---|---|---|
| ID | Exact string, 1–16 characters; ASCII letters, digits and hyphen only. No normalization or trimming. Labels may repeat; no uniqueness semantics. | Empty, `A B`, underscore, Unicode letters, 17 characters |
| Quantity text | Exact `str`, at most 32 characters before conversion; use ordinary base-10 `int(raw)` grammar, including surrounding whitespace, sign, valid underscores and Unicode decimal digits | `''`, `'abc'`, `'1.5'`, `'0x10'`, 33 characters, non-string inputs |
| Parsed quantity | Exact `int`, 0–1000 inclusive | `-1`, `1001`; no Boolean, float, implicit rounding or default value |

Direct `parse_quantity` called with a non-string (including `True`, `1`, `None`) raises `TypeError('quantity must be supplied as text')`; this is an API representation error, not a text row error. In a valid framed text row the quantity field is always a string. A structured-record validator from File 07 instead requires actual integers; this lab has a text-to-domain adapter. Do not change the previously frozen contracts.

Check length before conversion. Convert with `int(raw)` only inside a narrow `try`; if it raises `ValueError`, raise `RecordError('QTY_FORMAT') from original`. Check the integer range outside that conversion handler. The range and length failures are direct validation raises without invented explicit causes. Do not catch `TypeError` from unrelated code as a known record failure. For all row errors attach a safe note such as `record 3` using `add_note` and preserve the exception with bare `raise`; do not duplicate the note in each layer. For direct parser calls no record number is available. A note is internal diagnostic context, not required in the public result.

### 6.3 Reason codes and precedence

Define simple project-local classes `RecordError(ValueError)`, `ConfigurationError(ValueError)`, `SourceError(ValueError)` and `BatchRejected(ValueError)`. They are distinct siblings, not a broad catch target. Use fixed codes as messages as below. `RecordError` is only for known invalid row values. Do not let arbitrary externally supplied exceptions provide public codes.

| Rule (in evaluation order) | Exception message / code |
|---|---|
| Invalid number of separators (including empty row) | `RecordError('RECORD_FIELDS')` |
| ID length outside 1–16 | `RecordError('ID_LENGTH')` |
| ID contains a disallowed character | `RecordError('ID_FORMAT')` |
| Quantity text exceeds 32 characters | `RecordError('QTY_LENGTH')` |
| `int()` rejects text | `RecordError('QTY_FORMAT')` with original `ValueError` as cause |
| Parsed number outside 0–1000 | `RecordError('QTY_RANGE')` |

Report the first failing rule; no claim that all problems were collected. Validated output is a new dictionary with exactly `id` and `qty`. The position argument to `parse_record` is a trusted positive integer generated by traversal, not an external input; direct non-string `line` or invalid position usage is out of its row-level contract and must not be quarantined. The pure parser is separately tested for wrong-type arguments.

### 6.4 Configuration and source failures

| Condition | Required exception / code | Boundary |
|---|---|---|
| Mode not exact `str` equal to `strict` or `quarantine` | `ConfigurationError('MODE_INVALID')` | Before opening |
| Rejection budget not exact `int` in 0–100 | `ConfigurationError('BUDGET_INVALID')` | Before opening; even strict mode validates it |
| Missing file | `SourceError('SOURCE_MISSING')` from `FileNotFoundError` | Only around opening |
| Permission denied | `SourceError('SOURCE_DENIED')` from `PermissionError` | Around opening or reading, specific before OSError |
| Other ordinary open/read `OSError` | `SourceError('SOURCE_IO')` from original | Narrow open/read operation |
| Invalid UTF-8 | `SourceError('SOURCE_ENCODING')` from `UnicodeDecodeError` | Around reading, not quantity parsing |
| More than 4096 decoded characters | `SourceError('SOURCE_LENGTH')` | Before row processing |
| More than 100 framed rows | `SourceError('SOURCE_ROWS')` | Before row processing |
| First invalid row in strict mode | `BatchRejected('STRICT_REJECTION')` from the `RecordError` | Within record handler |
| First rejection beyond budget in quarantine | `BatchRejected('REJECTION_BUDGET')` from the `RecordError` | Within record handler |
| Unexpected `RuntimeError`, `TypeError`, `KeyboardInterrupt`, closure failure | Original exception propagates | No broad catch or fake result |

The table specifies the normal implementation's translation helpers. A trusted injected opener/reader used to exercise translation should either be placed beneath the relevant helper or follow its public contract; a test replacing the helper itself does not verify the helper's translation logic. Document the distinction. On read-side `FileNotFoundError`, if artificially injected, use the other read `OSError` classification rather than assuming the original path is missing. Do not promise to recover from an unreadable source or retry an invalid row.

### 6.5 Recovery policy and complete report

Choose a policy explicitly before processing. In `strict`, one invalid row aborts the whole operation; no report is returned, even if earlier rows were valid. In `quarantine`, keep valid records and retain one safe rejection entry per invalid row. The budget is the maximum tolerated count: exactly the budget is allowed; the next rejection aborts. Budget zero therefore rejects the first invalid row. A fatal source/configuration failure or unexpected processing failure aborts regardless of policy. The source is read once into bounded memory; no output file, database transaction or persistent quarantine store is required.

A successful report is a new dictionary with exactly the following fields. The word `complete` describes traversal and successful context exit, not an assertion that all rows were valid.

| Key | Type / required value |
|---|---|
| `status` | `complete` if no rejected rows, otherwise `complete_with_rejections` |
| `observed` | Integer number of framed rows |
| `accepted_count`, `rejected_count` | Integer counts of accepted and rejected rows |
| `total_quantity` | Integer sum of accepted quantities only |
| `accepted` | List of validated `{'id': str, 'qty': int}` dictionaries in input order |
| `rejected` | List of `{'position': int, 'code': str}` dictionaries in input order |
| `reason_counts` | Dictionary mapping each observed rejection code to its positive count; empty when no rejections |

Required reconciliation: `observed == accepted_count + rejected_count`; counts match list lengths; sum of reason counts equals rejected count; total equals sum of accepted values. These are acceptance conditions, not optional assumptions. If your implementation includes a runtime reconciliation check, use an explicit exception for mandatory integrity, not `assert`. Return no report on abort or cleanup failure. Retain only safe synthetic accepted IDs; rejected entries omit raw ID, raw quantity, file path, notes and traceback. The report is an in-memory object, not an authenticated external API or durable audit log.

## 7. Observable examples and expected results

The following are **expected** examples, not results of your implementation. Create these fixtures yourself. The literal pipe is part of the file format.

```text
A-1|0
A-2|1000
B-1| 12
```

Strict mode, any valid budget: `status=complete`, `observed=3`, accepted 3, rejected 0, total 1012; accepted IDs remain A-1, A-2, B-1 in order. The space in the quantity is accepted by the chosen parser grammar.

```text
A-1|0
BAD|abc
A-2|1000
NO|1001
```

Quarantine mode, budget 2, expected report (Python dictionary representation, not JSON):

```text
{'status': 'complete_with_rejections', 'observed': 4,
 'accepted_count': 2, 'rejected_count': 2, 'total_quantity': 1000,
 'accepted': [{'id': 'A-1', 'qty': 0}, {'id': 'A-2', 'qty': 1000}],
 'rejected': [{'position': 2, 'code': 'QTY_FORMAT'},
              {'position': 4, 'code': 'QTY_RANGE'}],
 'reason_counts': {'QTY_FORMAT': 1, 'QTY_RANGE': 1}}
```

Strict mode on this fixture raises `BatchRejected('STRICT_REJECTION')` at row 2, chained from `RecordError('QTY_FORMAT')`, whose explicit cause is a conversion `ValueError`. Quarantine budget 1 raises `BatchRejected('REJECTION_BUDGET')` at row 4; the prior valid and rejected rows do not constitute a returned report. For the empty file, the complete report has all counts and total zero, empty lists and an empty reason-count dictionary. For `\n` alone there is one invalid row. Do not silently skip it.

## 8. Guided preparation — verify primitives, not a solution

Run the following small standalone probe in your scratch directory. It intentionally injects a `RuntimeError` after a real read. It does **not** implement the project parser, report or policy. It teaches how to retain a reference and inspect its `closed` attribute after leaving a context. Use a temporary directory under your scratch working directory; `write_text` creates only a fresh file in the new directory.

```python
# cleanup_probe.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory(dir='.') as folder:
    path = Path(folder) / 'probe.txt'
    path.write_text('A-1|0\n', encoding='utf-8')
    handle = None
    try:
        with path.open('r', encoding='utf-8') as handle:
            print('inside closed:', handle.closed)
            print('read:', handle.read(33).rstrip('\n'))
            raise RuntimeError('injected failure')
    except RuntimeError as error:
        print('observed:', type(error).__name__)
    print('after closed:', handle.closed)
```

Expected output:

```text
inside closed: False
read: A-1|0
observed: RuntimeError
after closed: True
```

Run `python -E cleanup_probe.py`, `python -E -O cleanup_probe.py`, and optionally `python -E -OO cleanup_probe.py`. Explain why the reference remains accessible but the underlying file is closed. The exception handler exists here only to display the observation; in the actual project the injected unexpected error must reach the test caller. Do not reuse this broad observation scope as your domain recovery policy. If the acquisition fails there is no acquired handle to inspect. Retaining a reference prevents automatic object destruction from hiding a missing explicit close.

Next, write down the expected outcome of `int('0')`, `int('1_0')`, `int('１２')`, `int('abc')`, `int('1.0')`. Run these individually at the Python prompt, catch nothing for the two invalid inputs, and inspect the final traceback line. Use only synthetic literals. Explain why conversion errors need translation but wrong bounds do not need a fabricated cause. Before implementation, compare your predicted batch results with section 7.

## 9. Independent implementation milestones

These milestones specify what to achieve, not the code to copy. Start with the pure core, then compose the file and policy layers. Make a small test fail before changing code where practical. Keep a short decision record for each milestone.

| Milestone | Work | Evidence to retain before advancing |
|---|---|---|
| M1 — contract | Write your own contract and decision table. Choose the caller's default policy and justify it. Preserve the fixed public behavior above. | Expected results for zero, upper boundary, invalid text, strict abort and quarantine continuation |
| M2 — pure parsing | Implement custom classes, pure quantity parser, framed-row validator and safe note. Use specific errors and explicit causes only where meaningful. | Parser and row tests, including type, grammar, length, format, range, cause and note |
| M3 — configuration and source | Validate configuration first; implement minimal opener and bounded reader. Translate only defined errors. Frame accepted text and enforce limits. | Temporary-file fixtures, missing-file/invalid-UTF-8 tests, no open on invalid config |
| M4 — orchestration | Implement context-managed processing and the two policy branches. Restrict the recovery handler to record validation; success accounting outside it. | Complete report comparisons, budget boundary and unexpected-error propagation |
| M5 — ownership | Implement a trusted recording opener and a failing reader. Observe real file handles inside and after managed execution, including abort paths. | Retained handles with `closed` observations; failure identity and cleanup evidence |
| M6 — independent verification | Implement the remaining test matrix. Run normal and optimized processes; introduce and restore two controlled defects in a disposable copy. | Original tests, actual exit statuses, redacted outputs, failed mutant tests, restored pass |
| M7 — explain and deliver | Write documentation, reproduce from a clean scratch directory and defend choices without AI. | Implementation, tests, notes, proof of independent reasoning and known limitations |

At M4, the caller chooses strict/quarantine, but the orchestrator enforces that decision. Do not silently change modes mid-run. At M5, record every successfully acquired actual handle and keep references until after assertions. A failing reader should read a small amount first and then raise a preconstructed synthetic `RuntimeError`; the test should check that the caught exception is that same object and the handle is closed. Test a valid report and strict record rejection with the same observation method. If a trusted opener itself fails, demonstrate zero acquired handles. If you also inject a closure failure, use a controlled test double only to exercise propagation; this does not prove real operating-system closure failure handling. Never force disk or permission failures outside the scratch fixtures.

## 10. Test design and verification matrix

Write your own `unittest` tests. Use `self.assertEqual`, `self.assertRaises`, `self.assertIs` and `self.assertTrue` methods rather than Python `assert` statements for required test checks. These methods are ordinary calls, not compiler-removed assertions. Check exact values and categories, not merely that some exception occurred. Use subtests for related boundary cases if helpful; record actual method and case counts separately. The following is the minimum observable scenario matrix, not a supplied suite.

| ID | Scenario | Required observation |
|---|---|---|
| T01 | Direct parser `'0'`, `'1000'`, `'42'` | Exact integer results |
| T02 | Direct parser `'-1'`, `'1001'` | `RecordError`, `QTY_RANGE` |
| T03 | `''`, `'abc'`, `'1.5'`, `'0x10'` | `QTY_FORMAT`, explicit `ValueError` cause |
| T04 | `True`, `1`, `1.5`, `None` | Exact expected `TypeError`, no coercion |
| T05 | 32-character zero-padded valid 1; 33-character counterpart | 1 accepted; `QTY_LENGTH` rejected |
| T06 | `' +2 '`, `'1_0'`, `'１２'` | 2, 10, 12 respectively |
| T07 | ID lengths 1, 16, 0, 17; hyphen allowed; space, underscore, non-ASCII rejected | Exact first failing code, safe record note |
| T08 | No separator, two separators, empty row, invalid ID plus invalid qty | `RECORD_FIELDS` or `ID_LENGTH`/`ID_FORMAT` per precedence; no raw content |
| T09 | Valid fixture from §7 | Entire report equality; total 1012; correct order |
| T10 | Mixed fixture, strict | `STRICT_REJECTION`, correct cause chain; no report |
| T11 | Mixed fixture, quarantine budget 2 | Exact report from §7; equality and reconciliation |
| T12 | Mixed fixture, quarantine budgets 1 and 0 | `REJECTION_BUDGET`, no completed report |
| T13 | All invalid rows within budget | Complete with rejections, total 0, accepted empty; reasons counted |
| T14 | Empty file vs lone newline; trailing newline vs no trailing newline | Zero rows vs one invalid row; same results for otherwise identical valid row |
| T15 | CRLF, CR and LF fixtures | Identical logical rows; no embedded CR in ID |
| T16 | Invalid mode, bool budget, negative and >100 budget, invalid strict budget | Correct ConfigurationError before opener called |
| T17 | Real missing path; simulated permission denial beneath open helper | SourceError correct code/cause; zero acquired handles |
| T18 | Real file with invalid UTF-8 (e.g. bytes `b'\xff'`) | SOURCE_ENCODING with cause; acquired handle closed |
| T19 | Source length exactly 4096 vs 4097 | First passes source cap; second SOURCE_LENGTH before row validation |
| T20 | 100 valid rows vs 101 valid rows | Complete report of 100 vs SOURCE_ROWS before row processing |
| T21 | Real handle on valid processing | Open during read; closed afterward, with reference retained |
| T22 | Real handle on strict invalid record; rejection-budget abort | Correct abort and closed handle on both paths |
| T23 | Injected RuntimeError after read begins | Same object propagates; handle closed; no report |
| T24 | Invalid input containing synthetic sentinel `SENSITIVE_MARKER` | No marker or raw path in controlled rejection/public error transcript; cause may contain it internally |
| T25 | Unexpected programming failure during successful processing or injected validator | Propagates unchanged; not transformed into rejected row; actual handle closed |
| T26 | Simulated read OSError beneath read helper | SOURCE_IO and original cause; no report; real handle closed if acquired |
| T27 | Repeated ID and multiple same-code invalid rows | ID repeats allowed; stable accepted order; reason count increments correctly |
| T28 | All required checks repeated in normal and `-O` | Same contract and actual handle observations in both |

For T19 construct a valid 4096-character source with 100 rows, all with ID `ABCDEFGHIJ` (10 characters), one separator, a quantity consisting of spaces followed by `1`, and a terminating LF. Use 96 rows with 29-character quantity text and four rows with 28-character quantity text. Including LF, the row lengths are 41 and 40; 96 × 41 + 4 × 40 = 4096. The expected total is 100. Add one space inside the first quantity text for the 4097-character case (still a valid individual field). Verify fixture lengths and row count before calling the project. You may construct an equivalent valid fixture. The goal is a valid source at the cap, not a malformed source that happens to be long.

### 10.1 Test commands and evidence

From the learner-owned scratch directory containing `test_lab.py`:

```text
python -E -m unittest -v test_lab
python -E -O -m unittest -v test_lab
python -E -OO -m unittest -v test_lab
```

Normal and `-O` are mandatory; `-OO` is an additional useful run (required if you claim support for it). Run the exact same test suite and input fixtures; do not edit expected values between modes. Check the process exit status (`$?` immediately after the command in a POSIX shell, `$LASTEXITCODE` in PowerShell). An exit status zero alone is insufficient: check discovered test count, individual outcomes, and meaningful assertions. Record any skips honestly. On a test failure, preserve the failure transcript, identify the failing input, predict the smallest fix, edit implementation, rerun the failing test and the full suite. Do not change expected results to match a defect.

### 10.2 Mutation and independent debugging

In a disposable copy, introduce each defect separately: (A) replace required range validation with `assert` or silently accept out-of-range values; (B) replace the managed acquisition with an unmanaged file left open after an injected failure. Keep the tests unchanged. Run at least the relevant tests, including optimized execution for A. Demonstrate a meaningful non-passing result, not an unrelated syntax/import failure. For B retain a reference to the actual handle and close it in test-owned cleanup even if the assertion fails, so the experiment itself does not leak a file. Restore the original implementation, verify the diff or original bytes, and rerun all tests. Document exactly what failed and why. Do not deliberately weaken the real project or leave a mutation in your submission.

## 11. Engineering considerations and troubleshooting

Let L be the number of decoded source characters (maximum 4096 for accepted input), N be framed rows (maximum 100). Reading and framing take O(L) work for this simple representation; checking each row and converting a bounded quantity takes work proportional to its bounded field length. Report construction and reconciliation require O(N) entries; with fixed field limits the overall algorithm is O(L + N) time and O(L + N) auxiliary/report storage, not constant-memory streaming. The read sentinel bounds decoded text in the returned read result; interpreter buffers, exceptions, fixtures and runtime overhead are not included in this abstract estimate. Do not claim a benchmark, OS resource guarantee or byte-based cap without measurement. No parallelism, caching, retries or optimization infrastructure is necessary. Prioritize correctness, understandable control flow and resource ownership over micro-optimizations.

| Typical mistake | Symptom / diagnostic | Corrective direction |
|---|---|---|
| Use assert for external range check | Invalid amount accepted with `-O` | Explicit exception; test both modes |
| Use broad `except Exception` around batch | Unexpected programming error becomes rejected row | Restrict catch to own RecordError and record parsing |
| Catch ValueError around file read | Decode error mistaken for quantity error | Separate source translation from conversion |
| Catch OSError before PermissionError | Wrong diagnostic category | Put specific handler first |
| Open then forget cleanup | Success seems correct; failure leaves handle open | Context owner; retain actual handle in tests |
| Strip entire text or drop all empty rows | Count mismatch and hidden invalid rows | Follow exact framing rules |
| Use budget `>=` rather than `>` | Exact budget aborts | Test equality and next rejection |
| Print `str(original)` or traceback publicly | Synthetic marker/path exposed | Fixed outward category; internal evidence redaction |
| Return partial report from finally | Failure suppressed | No return in finally; allow propagation |
| Mock file closure instead of observing it | Test passes while real resource leaks | Actual temporary-file handle, controlled injection only |

Fail-fast maximizes assurance that a complete result contains only valid input but may interrupt processing at the first recoverable problem. Quarantine supports data-quality workflows where independent records may be skipped, but requires explicit policy, accounting, a threshold and downstream awareness. Neither mode repairs unknown failures. Preserving exception causes aids diagnosis but also preserves potentially sensitive content. Keep traceback inspection internal, redact all transcripts shared outside the scratch environment, and expose only defined categories. `from None` is not redaction. Never accept arbitrary Python callbacks from external users. A correctly closed file does not prove successful durable writes; this lab reads only. No external I/O, infrastructure cost or production security claim is part of the acceptance criteria.

## 12. Deliverables and reproducibility

Submit your learner-owned `lab.py`, `demo.py`, `test_lab.py` and `notes.md` (or documented equivalents), plus reproducible synthetic fixture generation. Do not claim these files already exist because the specification exists. Notes must contain: environment/version and commands; data contract and configuration; architecture and ownership explanation; decisions and trade-offs; expected versus actual report examples; tests run and actual exit statuses; redacted error transcript showing category and cause type; actual open/closed observations for normal and failure paths; mutation detection and restoration evidence; independent debug case and correction; AI assistance disclosure; limitations and reproduction steps. Record a known failure as a failure, not a completed milestone. Do not include credentials or actual sensitive records.

Demonstrate fresh execution in a clean scratch directory with the documented commands. Keep temporary files and directories scoped, no irreversible commands. For a public demonstration use controlled messages and synthetic IDs; for internal evidence record safe exception types, fixed codes, and safe record positions, not raw chained messages. If a class, helper or test is AI-generated, explain every line, predict behavior before running it, check dependencies, review the diff, independently reproduce tests, and verify that no assertions, tests or cleanup code were removed. Do not ask AI to generate the full implementation or full independent tests before your own attempt. Record prompts/changes without secrets. Reject an AI patch that weakens an acceptance requirement, swallows an exception or claims success without observed evidence.

## 13. Measurable acceptance gate

All mandatory gates must pass; no percentage compensates for a critical failure. The project specification is not a learner acceptance record. Fill in actual evidence references and status after implementation. The reviewer may ask for additional independent variations not disclosed beforehand.

| Gate | Mandatory evidence | Learner status |
|---|---|---|
| A1 — contract | Documented input, output, policies and limits; pure parser meets T01–T08 | Not assessed |
| A2 — source | T14–T20 and T26; invalid config before open; real missing file and real malformed encoding | Not assessed |
| A3 — correctness | T09–T13, T27; exact report and count reconciliation, no partial report on abort | Not assessed |
| A4 — resource lifetime | T21–T23, T25; actual retained handle closed after normal exit and failure; identity of injected exception retained | Not assessed |
| A5 — error contract | Distinct class/code, explicit cause for conversion and source translation, safe note; unexpected errors not swallowed | Not assessed |
| A6 — required validation | Same rejection behavior in normal and optimized tests; no assertion-based security, required accounting, validation or side effects | Not assessed |
| A7 — test integrity | All mandatory matrix scenarios pass; both deliberately introduced defects detected, restored suite passes | Not assessed |
| A8 — safety and reproducibility | T24, synthetic bounded scratch fixtures, clean run, actual results and limitations recorded | Not assessed |
| A9 — independent engineering | Explain, modify and debug implementation without AI; provide evidence and demonstrate an unseen input variation | Not assessed |

### Independent defence prompts

1. Trace a malformed quantity from `int()` through `RecordError` and a strict-policy abort. Why is the original exception retained? Which information may be exposed outward?
2. Show where configuration is validated and prove no file opens when it is invalid.
3. Explain why an unreadable source is fatal even in quarantine mode. Why is a missing file not equivalent to an empty file?
4. Demonstrate a real handle that is open during reading and closed after an injected exception. Why is deleting its reference insufficient evidence?
5. Explain why the quarantine budget uses a strict greater-than check and demonstrate both boundary outcomes.
6. Predict the effect of replacing range validation with `assert`. Demonstrate with normal and optimized execution, then restore correct code.
7. Independently add a new synthetic fixture with two different invalid reasons and duplicate valid IDs. Predict every field of the report before running it.
8. Explain which capabilities should be reused in a later CSV/JSON CLI or ML data pipeline and which features are intentionally deferred.

If any critical test fails, return to the relevant milestone, record the defect, fix and rerun the unchanged suite. Passing the author-provided preparation probe or completing the project documentation does not establish your implementation correctness. Only independently demonstrated work plus review can establish acceptance and mastery.

## 14. Next step and project status

Current status: **specification only — learner implementation, execution, acceptance and mastery not assessed**. Complete the lab before the module completion gate. The next scheduled curriculum file is `Projects/README.md` (10/88 category; 10/14 module), the project index; it is not a substitute for the implementation. The project-level documentation consistency review is performed after both project documents exist. Later module roadmap, practice questions and completion gate remain separate scheduled artifacts.
