# Module 07 — Practice Questions: Text Files, Structured Data, and CLI Programs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Document:** Module-root `practice-questions.md` — category position 31/88; module position 17/18  
**Baseline:** CPython 3.13, standard library, private authorized local workspace  
**Assessment status:** Proposed question bank, aligned to the existing local completion gate; not learner evidence or formal approval.

## 1. How to use this bank

The purpose is independent retrieval and engineering transfer, not memorization. Complete the [module orientation](README.md), applicable prerequisites and the original lesson exercises first. Use [the completion gate](completion-gate.md) as the source of mandatory mastery requirements; the bank supplements those requirements, it does not waive or change them. The question-bank difficulty labels (foundation, intermediate, advanced-within-module) describe reasoning depth, not new advanced curriculum prerequisites. The final local roadmap is still scheduled and is not assumed approved.

There are 12 lesson sets of 10 questions each (120), followed by 12 integrated questions (132 total). For every lesson, first answer its four foundational retrieval questions closed-notes, then predict the intermediate trace before running, then perform the modification and independent build without copying a solution. The final question tests engineering judgment. The bank includes all five retrieval prompts from the category roadmap, with variations rather than copied solutions. A learner may be assigned a subset for remediation, but that does not remove original lesson, project or gate requirements. No answer key is supplied. After your attempt, use the linked owning lesson, its existing answer cues and your actual experiments to correct understanding; request review of your own attempt rather than a full solution before attempting. The review report records verification scope, not independent solutions.

### 1.1 Assessment workflow and evidence

| Phase | Action | Evidence |
|---|---|---|
| Retrieve | Answer Q01–Q04 in your own words; name mechanism, use, trade-off and failure | Closed-notes explanation |
| Predict | Q05–Q06: write exact expected output, state transitions, error class or data contract before execution | E-labelled prediction and dry run |
| Diagnose | Q07: isolate cause, distinguish observed facts from hypotheses, propose failing test | Reproduction and minimal repair plan |
| Modify | Q08: change a disposable copy of your own lesson implementation, predict differences, test and restore | Diff, normal/negative/boundary evidence, restored result |
| Implement | Q09: design and implement the new task independently | Own code, fixture and tests |
| Transfer | Q10 and integrated cases: explain decisions and limitations, solve unseen variations | Teach-back and independently authored holdouts |
| Review | Correct gaps, retry at one day and one week; preserve original test evidence | Review card and dated actual observations |

Use question IDs such as `L05-Q06` and `I01` to identify evidence. Question sets follow the dependency order, not filename numbering. Each independent build has a new toy contract, not a replacement for the original lesson or project. When a question deliberately changes a contract, keep the change in a disposable copy, write the new behavior before coding and restore the canonical baseline. Do not edit curriculum files to make an assessment pass.

### 1.2 Common practical contract (applies to every Q08/Q09 and integrated coding task)

- Purpose and prerequisite: demonstrate the named lesson competency after its original prerequisites; use the same local standard-library Python 3.13 baseline. Difficulty: intermediate for a controlled modification, advanced within Module 07 for an independent build. Read the owning lesson after an initial attempt if blocked. No cloud, account, paid service or network is required.
- Safety: create a fresh `TemporaryDirectory` or private learner-owned workspace with fixed synthetic files. Never overwrite existing data, follow untrusted links, access outside that workspace, print real secrets, deliberately exhaust disk, use elevation or attempt a filesystem race. Tests involving names like parent traversal send them to validation only. On an expected link test, link targets are also disposable entries in the workspace. If unavailable on the actual platform, record the capability gap and follow the gate. Do not simulate OS behavior and label it observed native behavior.
- Plan: identify inputs, outputs, types, invariants, budgets, error categories and state; decompose into small functions for boundary validation, processing and presentation as applicable. Write a dry run and a normal, exact-limit/edge, invalid, and failure case before coding. The question-specific contract supplies the data and acceptance requirements. For a redundant limit, show why it is redundant and use a separately identified reduced-budget variation if useful; do not imply impossible isolated boundaries. Include a complexity explanation (bytes/records processed and retained state) and compare an alternative.
- Graduated hints: (1) revisit the named lesson’s mechanism/API section and identify the first failing boundary; (2) write pseudocode or a table of state transitions, including missing/empty and boundary cases; (3) isolate the failing operation using a minimal fixture and consult the appropriate original worked demonstration only after an attempt. These hints do not give full solutions. Stop and remediate a prerequisite if you cannot explain the next step.
- Verification: make a normal, boundary and invalid/failure test with explicit expected values and side effects; use `unittest` or an equivalent simple documented check, actual child process invocation for CLI behavior and actual files for filesystem claims. Use the question-specific cases plus at least one fresh learner-authored holdout. For ordinary I/O failure that cannot safely be reproduced, inject a controlled exception at the intended boundary and label it. Verify context closure, cleanup of only owned artifacts, unchanged source/sentinel, no unexpected stdout or secret marker when relevant. `assert` is not an external-input validation policy. Where the original project or lesson requires it, run tests in both normal and optimized mode.
- Debug and recover: record the predicted versus observed mismatch, isolate one variable, classify the failure and repair the cause; rerun the failed and relevant regression tests. For a deliberate mutation, use a disposable copy and restore; check that a meaningful targeted test fails for the intended reason. No deleting tests, changing expected values to match faulty output, or hiding required I/O behind mocks.
- Deliverables and acceptance: preserve your own source/revision, synthetic fixture, test plan/actual command, expected/observed values, status and file bytes when applicable, explanation of resource bounds and failure ownership, and any open limitation. A task passes locally when the specific requirements and all meaningful normal/boundary/negative cases are observed, safety invariants hold and you can explain the mechanism independently. An unexecuted prediction, generated solution or test from another person is not mastery. Keep evidence outside the canonical curriculum tree.

### 1.3 Suggested pacing and reference map

Use the bank for retrieval immediately after each lesson, a focused practice session following each subcategory, and a cumulative session after the project. The number of questions is a design choice, not an approved new study-hour or scoring policy. Refer to the original gate for individual lesson mastery thresholds and the non-compensatory G1–G8 decision. This bank has no separate percentage that can override them. The original roadmap calls for one retrieval and one code-modification exercise per topic; Q01–Q04 and Q08 satisfy those roles, with additional independently authored variants at delayed review.

| Set | Owning lesson | Question IDs | Progress |
|---|---|---|---|
| L01 | [01-reading-and-writing-text-files.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md) | L01-Q01–Q10 | not started |
| L02 | [02-pathlib-and-portable-paths.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md) | L02-Q01–Q10 | not started |
| L05 | [05-encodings-and-newlines.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md) | L05-Q01–Q10 | not started |
| L12 | [12-safe-paths-file-overwrite-and-untrusted-input-basics.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md) | L12-Q01–Q10 | not started |
| L03 | [03-csv-files.md](SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md) | L03-Q01–Q10 | not started |
| L04 | [04-json-and-serialization.md](SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md) | L04-Q01–Q10 | not started |
| L10 | [10-streaming-files-line-by-line-and-large-file-safety.md](SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md) | L10-Q01–Q10 | not started |
| L11 | [11-jsonl-and-incremental-record-processing.md](SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md) | L11-Q01–Q10 | not started |
| L06 | [06-command-line-arguments-with-argparse.md](SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md) | L06-Q01–Q10 | not started |
| L07 | [07-standard-streams-and-exit-codes.md](SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md) | L07-Q01–Q10 | not started |
| L08 | [08-logging-versus-print.md](SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md) | L08-Q01–Q10 | not started |
| L09 | [09-environment-configuration-and-input-validation.md](SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md) | L09-Q01–Q10 | not started |

## 2. L01 — Text files and file lifetime

**Associated lesson:** [01-reading-and-writing-text-files.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L01-Q01.** Explain the difference between a filesystem entry, an open file object, a text string and the bytes stored on disk. Trace the path from a Python string to storage and back.

**L01-Q02.** Compare `r`, `w`, `a`, `x` and their `+` variants: when does opening create, truncate, fail or permit both reading and writing? Choose modes for a new report, a read-only audit and a deliberate append. Explain why append does not make a multiwriter log transactional.

**L01-Q03.** Compare `read(n)`, `readline()`, iteration, `write()` and `writelines()`. What distinguishes EOF from a blank line? Explain the units of text read/write results, cursor movement and when `seek(0)` is useful.

**L01-Q04.** Explain how `with` interacts with exceptions, `close()` and buffering. Distinguish successfully closing a file from a guarantee of power-loss durability. Classify missing input, existing target, permission denial and an operation on a closed handle.

### Intermediate tracing and diagnosis

**L01-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
with TemporaryDirectory() as directory:
    path = Path(directory) / "events.txt"
    with path.open("x", encoding="utf-8", newline="\n") as f:
        print(f.write("up\n\ndown\n"))
    with path.open("r", encoding="utf-8") as f:
        print(repr(f.readline()), repr(f.readline()))
        print(repr(f.read()), repr(f.read()))
        f.seek(0)
        print(repr(f.readline()))
    print(f.closed)
```

**L01-Q06.** A private file initially contains `b"old\n"`. For each independent attempt (reset fixture first), trace opening with `x`, `a`, or `w` and then writing `"new\n"` in UTF-8 with `newline="\n"`. For `w` also trace an exception immediately after open. Predict resulting bytes and failure before running. Which operations are permitted only on a disposable fixture?

**L01-Q07.** A proposed report function opens the destination in `w` before reading the input, then catches every `Exception` and returns success. Trace a missing-source case and an existing sentinel case. Identify the earliest unsafe operation, the proper ownership and failure boundary, and tests that would distinguish a repair.

### Independent implementation and engineering transfer

**L01-Q08. Controlled code modification.** In a copy of your L01 status-file demonstration, change its contract so a second invocation appends one status line to an existing disposable report but refuses missing input. Predict the exact final bytes, implement the change, exercise blank input and an injected exception, and restore the original contract. Explain any changed no-clobber semantics; never apply this variation to canonical output files. Follow §1.2.

**L01-Q09. Independent practical task.** **Build: status-file audit.** Create a UTF-8 LF report from at most 8 supplied status lines, each at most 32 characters and containing no CR/LF. Accept only `ready`, `busy`, `offline` (empty list is valid). Inputs are a private `Path` and list of strings; return the number written. Validate the complete list before exclusive creation. Use fixed filenames in a private temporary directory and verify independent read-back. Tests: two statuses in order; zero statuses; 8 and 9 entries; invalid status or embedded newline; existing sentinel; missing parent. State what remains if a write fails after creation; either clean up your own partial file or document the failure honestly. Do not silently overwrite. Acceptance: exact bytes, count, no mutation of existing target, observed exceptions and closed resources. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L01-Q10. Engineering judgment.** A nightly data job writes a report and logs completion before the `with` block exits. Review when success may be announced, how a closing error changes the result and what a caller should verify. Describe a specific difference between the course lab and production durability requirements.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 3. L02 — Portable paths and filesystem identity

**Associated lesson:** [02-pathlib-and-portable-paths.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L02-Q01.** Define absolute path, relative path, working directory, project directory, parent, filename, stem and suffix. Give an example where the working directory differs from the directory containing a script.

**L02-Q02.** Explain what `Path` construction, `/`, `.parent`, `.name`, `.stem`, `.suffix`, `.with_suffix()` and `.parts` do. Which operations are lexical and which access the filesystem?

**L02-Q03.** Compare `.exists()`, `.is_file()`, `.is_dir()`, `.mkdir()`, `.glob()`, `.absolute()` and `.resolve(strict=True)`. Explain what a missing path, directory collision or symbolic link can change. Why sort a glob result for a reproducible manifest?

**L02-Q04.** Compare `PurePosixPath`, `PureWindowsPath` and native `Path`. Explain why parsing a Windows path on Linux does not demonstrate actual Windows filesystem behavior, and why case sensitivity and permissions need platform evidence.

### Intermediate tracing and diagnosis

**L02-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
from pathlib import PurePosixPath, PureWindowsPath
p = PurePosixPath("data/archive.tar.gz")
print(p.name, p.stem, p.suffix)
print(p.parent / p.with_suffix(".json").name)
print(PurePosixPath("data") / "/report.txt")
w = PureWindowsPath(r"C:orders.csv")
print(w.drive, w.is_absolute())
```

**L02-Q06.** On a POSIX scratch filesystem assume `root/in/a.txt` exists, `root/work/` is the CWD, and `root/missing.txt` does not exist. Draw lexical components and resolved results for `../in/a.txt`, `./a.txt`, and `../missing.txt`. Explain the distinction between `strict=False` and `strict=True` without assuming that lexical containment authorizes access.

**L02-Q07.** A script uses `Path("data") / "report.txt"` and works when invoked from its own directory, but writes elsewhere when launched from another directory. Diagnose how to reproduce safely using two temporary subdirectories. Propose an explicit base-directory contract and a test that would fail if the implementation silently depends on CWD.

### Independent implementation and engineering transfer

**L02-Q08. Controlled code modification.** Modify your portable manifest to accept a trusted base `Path` parameter instead of using the process CWD. In two scratch directories, invoke it with the same base. Compare manifest names/order, resolved base and unchanged CWD; add a missing-base test and restore the baseline. Follow §1.2.

**L02-Q09. Independent practical task.** **Build: deterministic text manifest.** Input: trusted directory `Path` containing at most 12 ordinary files/subdirectories in a private fixture. Return sorted names of immediate regular `.txt` files only, excluding directories and symlinks (no recursive traversal). Use native `Path` operations, explicit directory validation and actual I/O error handling; do not treat existence as authorization. Fixtures: `b.txt`, `a.txt`, `notes.csv`, a directory `fake.txt`; empty folder; missing base; directory collision and a private link where supported. Compare results from two CWDs, restore CWD even on failure. State why a large directory would need additional enumeration budgets. Acceptance: correct deterministic names, no writes, explicit failure on invalid base, documented platform limitations. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L02-Q10. Engineering judgment.** An ML artifact loader receives a string path from a config file. Explain why path parsing, actual open, link policy and input authorization are different layers. Compare portable path construction to hardcoded separators without claiming security from portability.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 4. L05 — Encodings and line endings

**Associated lesson:** [05-encodings-and-newlines.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L05-Q01.** Explain Unicode, code point, UTF-8 byte sequence, string length, byte length and user-perceived character. Give an example of why counting characters is not a raw-byte budget.

**L05-Q02.** Compare ASCII, UTF-8, Latin-1 and UTF-16 at awareness level: representable values, variable-width encoding and BOM. Explain `str.encode()` and `bytes.decode()` and why a successful decode can still use the wrong encoding.

**L05-Q03.** Compare strict, replace and ignore error policies. When may replacement be appropriate for display, and when would it be a violation of ingestion correctness? Explain why an encoding cannot generally be inferred uniquely from bytes.

**L05-Q04.** Explain LF, CRLF and CR, and the difference between `newline=None`, `newline=""` and `newline="\n"` for text I/O. Explain why CSV needs its own newline policy and why BOM acceptance is a format/application decision.

### Intermediate tracing and diagnosis

**L05-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
from io import BytesIO, TextIOWrapper
s = "Aক\n"
print(len(s), len(s.encode("utf-8")), s.encode("utf-8").hex())
for policy in (None, ""):
    with TextIOWrapper(BytesIO(b"a\r\nb\r"), encoding="utf-8", newline=policy) as f:
        print(repr(f.read()))
try:
    b"\xff".decode("utf-8")
except UnicodeDecodeError as exc:
    print(type(exc).__name__)
```

**L05-Q06.** Using a byte table, compute the UTF-8 lengths of ASCII `A`, Bengali `ক` (U+0995), LF and CRLF, then calculate the length of a two-line fixture `Aক\r\nB\r\n`. Compare lengths before and after decoding with universal newline translation. Predict whether a 9-byte inclusive input budget accepts the raw fixture.

**L05-Q07.** A program reads malformed UTF-8 using `errors="ignore"`, normalizes newlines, then checks the length of the resulting text to enforce a byte budget. Explain two ways its result can be wrong, which data is lost, and how to design independent exact/+1 raw-byte and invalid-sequence tests without revealing genuine data.

### Independent implementation and engineering transfer

**L05-Q08. Controlled code modification.** Modify a copy of the lesson text-ingestion demo to accept only UTF-8 without BOM and emit UTF-8 LF. Feed `Aক` with CRLF, LF, a UTF-8 BOM and an invalid byte. Contrast with a separately stated `utf-8-sig` acceptance contract. Preserve source bytes, compare final exact bytes and restore the original policy. Follow §1.2.

**L05-Q09. Independent practical task.** **Build: UTF-8 newline normalizer.** Input: private regular file, maximum 64 raw bytes, strict UTF-8, no BOM; output: new UTF-8 file with CRLF and CR normalized to LF, no extra newline appended. Validate before exclusive output creation. Demonstrate mixed ASCII/Bengali, empty input, exact 64 and 65 bytes, invalid UTF-8, BOM and existing output. State byte and decoded-text allocations and distinguish newline translation from codec conversion. Acceptance: exact predicted bytes, no output on invalid input, unchanged source and sentinel; safe handling of own partial output failure. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L05-Q10. Engineering judgment.** A multilingual ML dataset displays mojibake although no exception was raised. Design a diagnostic investigation using known producer encoding, raw bytes, strict decoding and reference characters. Explain why changing error handlers or normalizing Unicode blindly is not a proof of correctness; advanced normalization is deferred.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 5. L12 — Safe file access and publication

**Associated lesson:** [12-safe-paths-file-overwrite-and-untrusted-input-basics.md](SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L12-Q01.** Explain trusted root, untrusted filename, path traversal, allowlist, lexical checks and resolved containment. Give a portable single-component filename policy and explain why removing disallowed characters can cause collisions.

**L12-Q02.** Explain symbolic links, dangling links, hard links and directory aliases at awareness level. Why are `resolve()`, `.is_relative_to()` and link checks not sufficient against concurrent filesystem changes?

**L12-Q03.** Compare exclusive creation, intentional truncation, authorized replacement and temporary staging. What happens when the final target already exists? Distinguish no-overwrite, atomic visibility, cleanup and durability.

**L12-Q04.** Explain permissions, file versus directory ownership, check-then-use (TOCTOU), `FileExistsError`, `PermissionError` and ordinary `OSError`. Define which resources your invocation owns and may clean up. Why should ordinary exercises run without elevation?

### Intermediate tracing and diagnosis

**L12-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
with TemporaryDirectory() as directory:
    root = Path(directory)
    target = root / "result.txt"
    with target.open("xb") as f:
        f.write(b"original")
    try:
        with target.open("xb") as f:
            f.write(b"new")
    except FileExistsError as exc:
        print(type(exc).__name__)
    print(target.read_bytes())
    print((root / "sub" / ".." / "result.txt").is_relative_to(root))
```

**L12-Q06.** Use the project filename grammar (project §7.2). On paper classify `orders.csv`, `orders.csv.csv`, `CON.csv`, `a_b-2.csv`, `../orders.csv`, `C:orders.csv`, `com1.csv`, `a\b.csv` as input names. Then classify a valid filename pointing at a directory or hard-linked source separately. Which checks are lexical and which require actual I/O?

**L12-Q07.** A proposed copy routine checks `not target.exists()`, then opens `w`, and on any exception deletes `target`. Identify why a pre-existing sentinel may be lost even when validation appears correct. Design two separate tests: existing target refusal and injected failure after own creation. Discuss TOCTOU using a paper timeline only; no race experiment.

### Independent implementation and engineering transfer

**L12-Q08. Controlled code modification.** Modify your bounded safe-copy exercise to reject a second permitted extension rather than silently stripping it. Exercise a valid name, a multi-extension name, a traversal-shaped string passed only to validation, an existing target and an injected write exception. Keep link tests inside the fixture and restore the original allowlist. Follow §1.2.

**L12-Q09. Independent practical task.** **Build: private report copier.** Input: trusted root and two names matching the project single-component grammar but with `.txt` extension; source must be a regular non-linked file (reject final symlink and hard-link count other than one where supported), target a different name. Maximum 64 raw bytes, strict UTF-8 without BOM. Copy unchanged validated bytes using exclusive creation; attempt cleanup only for own failed output. Use a private stable root, not adversarial directories. Test valid and empty, exact/+1 bytes, invalid name strings without access, same name, link where supported, existing sentinel and injected write failure. Acceptance: byte equality, source/sentinel preservation, bounded read, correct failure classification and explicit cleanup limitations. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L12-Q10. Engineering judgment.** Explain to a reviewer whether a successful staged `xb` copy is atomic and crash durable. If a destination is created then close fails, distinguish ownership, attempted cleanup, cleanup failure and caller recovery. Contrast this with an explicitly authorized replace policy without implementing it.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 6. L03 — CSV grammar and record validation

**Associated lesson:** [03-csv-files.md](SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L03-Q01.** Define delimiter, header, field, logical record, physical line, dialect, quote character, doubled quote and escape character. Explain why splitting each line by comma is not a CSV parser (roadmap retrieval question).

**L03-Q02.** Compare `csv.reader`, `csv.writer`, `csv.DictReader` and `csv.DictWriter`. Explain string field values, `fieldnames`, missing and surplus fields, and how `line_num` relates to physical lines rather than record count.

**L03-Q03.** Explain how `newline=""`, explicit encoding, delimiter and quoting configuration affect round trips. Compare `QUOTE_MINIMAL` with a policy quoting every field. What does `strict=True` detect, and what does it not guarantee?

**L03-Q04.** Distinguish format syntax, header validation, record shape, lexical conversion and domain constraints. Explain when a malformed logical record can be rejected and when a parser error requires aborting; why is spreadsheet formula interpretation a separate security concern?

### Intermediate tracing and diagnosis

**L03-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import csv
from io import StringIO
source = 'id,qty\r\n"a,b",3\r\n"two\r\nlines",2\r\nc\r\nd,4,extra\r\n'
reader = csv.DictReader(StringIO(source, newline=""), strict=True)
print(reader.fieldnames)
for row in reader:
    print(row, reader.line_num)
```

**L03-Q06.** Trace the project schema with a header `id,qty` followed by `a,-1`, `a,0002`, `a,3`, `B,1001`, `c,1001`, `d`, `e,1,extra`, and `f,0`. Predict accepted typed values, primary reason for each rejected row, insertion order and strict-mode stopping point. Include blank physical lines in a separate variant and describe their effect.

**L03-Q07.** A converter calls `csv.DictReader` but accepts `int(row["qty"])` alone, ignores extra columns and places every ID into the seen set before validation. Identify failing inputs under the project grammar and tests for each. Explain why malformed quoting is not a fifth-column or quantity error.

### Independent implementation and engineering transfer

**L03-Q08. Controlled code modification.** Modify your CSV lesson parser to use a semicolon delimiter and fields `code;units` in a separate toy contract. Preserve quoted semicolons, embedded newline and doubled quotes as parser data, then reject domain-incompatible fields. Test one ragged row and an unterminated quoted field; restore the original CSV dialect and schema. Follow §1.2.

**L03-Q09. Independent practical task.** **Build: bounded CSV stock-quality checker.** Use a private source of at most 256 raw bytes, strict UTF-8, exact `id,qty` header and at most 8 parsed data records. Reuse the project ID and quantity grammar and deterministic reason order; return accepted ordered records and fixed rejection counts in quarantine mode. Abort on invalid header, strict parser error or budget failure. Test quoted comma/newline parse versus domain rejection, duplicate after earlier invalid row, valid zero/1000, ragged rows, empty versus header-only, exact/+1 input budget, malformed quoting. Use actual `csv` APIs and no spreadsheet opening. Acceptance: independently derived counts and record order, source intact, no raw rejected list, correct failure category. Output may remain in memory; no publication required for this task. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L03-Q10. Engineering judgment.** Compare a trustworthy CSV parser with manual delimiter splitting for a data-ingestion service. Explain why good parser tests should include quoted multi-line records but why that alone does not prove schema validity or safe spreadsheet export.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 7. L04 — JSON serialization and schema

**Associated lesson:** [04-json-and-serialization.md](SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L04-Q01.** Define serialization, deserialization, encoding and decoding. Map JSON objects, arrays, strings, numbers, Boolean and null to Python types, including what happens to tuples and non-string dictionary keys.

**L04-Q02.** Compare `json.load`, `loads`, `dump`, `dumps`, `ensure_ascii`, `indent`, `separators` and `sort_keys`. Explain why two serializations can represent equal values but different bytes.

**L04-Q03.** Explain syntax validity versus application validation, repeated member names, non-finite numbers and the difference between exact integer type and Boolean. Why is `isinstance(True, int)` insufficient for an integer-only schema?

**L04-Q04.** Explain numeric precision/interoperability, why JSON is not a framed protocol, and why input byte/depth limits matter. Compare Python arbitrary-precision integers with a consumer using binary64 without requiring advanced numerical programming.

### Intermediate tracing and diagnosis

**L04-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import json
v = json.loads('{"qty":1,"qty":2,"ok":true,"missing":null}')
print(v)
print(type(v["ok"]).__name__, isinstance(v["ok"], int))
print(json.dumps({"city":"ক", "pair":(1,2)}, ensure_ascii=False, separators=(",", ":")))
try:
    json.dumps({"bad": {1, 2}})
except TypeError as exc:
    print(type(exc).__name__)
```

**L04-Q06.** For each document `{"qty":true}`, `{"qty":2.0}`, `{"qty":2}`, `{"qty":null}`, `{"qty":2,"qty":3}`, `{"qty":NaN}`, `{"qty":1001}`, `[]`, determine separately default decoder behavior and acceptance by a strict object schema requiring exactly one `qty` integer 0–1000, no repeated members or non-finite numbers. Do not assume decoder acceptance implies correctness.

**L04-Q07.** A service uses `json.load` on an arbitrary file, then tests `isinstance(obj["qty"], int)` and writes with `json.dump` into a pre-existing report. Identify resource, schema, duplicate-member and publication defects, and propose tests before implementing any changes.

### Independent implementation and engineering transfer

**L04-Q08. Controlled code modification.** Modify a copy of the bounded JSON lesson transformer to use an object with exactly two keys `code` and `enabled`, where `code` is a lowercase ASCII letter followed by up to three ASCII digits and `enabled` must be Boolean. Retain byte and nesting policy and exclusive output. Verify wrong native types, repeated keys, unsupported root and an existing target. Restore original schema. Follow §1.2.

**L04-Q09. Independent practical task.** **Build: bounded JSON settings validator.** Input: private regular UTF-8 document at most 128 bytes, no BOM; root object with exactly `id` (one lowercase ASCII letter) and `qty` (integer 0–1000 excluding Boolean). Reject duplicate keys, non-finite literals, invalid grammar, unknown/missing keys and wrong types. Emit compact JSON plus LF in a new file only after validation. Tests: 0 and 1000, Boolean, float, duplicate and escaped duplicate, malformed input, non-finite constant, exact/+1 bytes (use JSON whitespace), existing target. Explain post-parse validation and why a byte cap is not a universal parser resource guarantee. Acceptance: correct typed output, deterministic error classification, byte/source/sentinel preservation. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L04-Q10. Engineering judgment.** An API consumer rounds the integer 9007199254740993 to a nearby value. Explain the interoperability issue, how a schema can prevent it, and why changing to a string is a contract change rather than an invisible fix. Do not claim every JSON consumer uses the same number representation.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 8. L10 — Streaming and large-file safety

**Associated lesson:** [10-streaming-files-line-by-line-and-large-file-safety.md](SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L10-Q01.** Explain sequential file access, iteration, buffering, chunk reading, incremental parsing and EOF. Compare `read()`, `readlines()`, iteration and binary `read(n)` / `readline(n)` for a large regular file.

**L10-Q02.** Explain why `for line in f` may still allocate a large record, and why text read lengths are not raw-byte lengths. What is a record-framing contract? Distinguish a complete invalid record, oversized record and incomplete final record.

**L10-Q03.** Explain byte, record and state budgets. Why does a cap require an extra byte to distinguish equality from excess? Why must rejected records count toward a record limit?

**L10-Q04.** Compare retained state for fixed counters, all accepted rows, distinct identifiers and an unbounded list of errors. Describe time and auxiliary memory as functions of input bytes, maximum record size and distinct keys; distinguish asymptotic reasoning from measured RSS.

### Intermediate tracing and diagnosis

**L10-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
from io import BytesIO
with BytesIO(b"12\n3456\n7") as f:
    for _ in range(5):
        data = f.readline(4)
        print(repr(data), len(data))
```

**L10-Q06.** A toy binary LF reader accepts at most 4 bytes per physical record including LF and at most 9 bytes in total. Trace the individual bounded read requests and counters for `b"1\n22\n333\n"`, then independently for `b"1234\n"` and `b"12"`. Treat missing final LF as fatal and do not attempt to resynchronize after oversized framing. Explain which limit fires first under your stated check order.

**L10-Q07.** A batch loops over a file and appends every valid row to a list, keeps every unique ID in a set, and stores all rejected raw lines for later reporting. Review why its memory is not bounded merely by iteration. Propose bounded diagnostic and aggregation alternatives, and when uniqueness requires an explicitly bounded state or a different architecture.

### Independent implementation and engineering transfer

**L10-Q08. Controlled code modification.** Modify your lesson incremental count/sum to retain separate sums for two fixed categories `ok` and `retry` rather than all events. Choose a fresh small valid fixture and one invalid category, enforce raw record and total-byte budgets, and verify that increasing valid record count does not add new aggregation keys. Restore baseline; do not benchmark production-size files. Follow §1.2.

**L10-Q09. Independent practical task.** **Build: bounded quantity stream.** Input: private binary file; each record is 1–3 ASCII digits followed by LF, value 0–100; no CR. Max physical record 4 bytes, total 24 bytes, max 10 observed records. Use bounded reads of at most 5 bytes and a fixed total/accepted/rejected/sum state. Reject complete invalid records in quarantine; abort on oversized, incomplete or exceeded budgets, and return no successful summary on fatal failure. Define check order explicitly. Tests: `0`, `100`, invalid token, blank LF, exact/+1 record length, exact/+1 byte limit with valid record counts, exact/+1 count with short records, empty input. Acceptance: exact independently calculated summary, no accumulating raw records, closure and explicit fatal outcomes; verify requested read size with a controlled probe in addition to actual files. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L10-Q10. Engineering judgment.** Choose between whole-document JSON, bounded CSV snapshot and line-framed stream for three workloads: 4 KiB config, 50 KiB order import, and a multi-gigabyte event history. Explain how record sizes, uniqueness state, output publication and restart requirements determine the design; defer profiling and durable checkpoints to later modules.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 9. L11 — JSON Lines and incremental transformation

**Associated lesson:** [11-jsonl-and-incremental-record-processing.md](SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L11-Q01.** Explain JSON Lines versus a JSON array (roadmap retrieval question). Compare UTF-8, one valid value per physical line, blank lines, BOM, LF/CRLF and optional final LF in the format with the lesson’s mandatory final-LF application policy.

**L11-Q02.** Explain incremental JSONL reading and writing using `loads` and `dumps`. Distinguish a literal newline in serialized text from an escaped newline inside a JSON string. Why is `json.dump` repeatedly into one JSON file not automatically a valid JSON document?

**L11-Q03.** Explain object-only schema validation versus general valid JSON values, duplicate-member policy, strict UTF-8 and finite numeric policy. Why are scalar `null` and `true` format-valid but potentially application-invalid?

**L11-Q04.** Explain malformed complete line isolation, fatal framing limits, bounded diagnostics, record counting and staged publication. Describe why retaining every rejected line or accepted ID can defeat bounded memory.

### Intermediate tracing and diagnosis

**L11-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import json
from io import BytesIO
source = BytesIO(b'{"id":"a","qty":2}\r\nnull\n\n{"id":"b","qty":3}')
with source:
    for number, raw in enumerate(source, 1):
        try:
            value = json.loads(raw.decode("utf-8"))
            print(number, type(value).__name__, raw.endswith(b"\n"))
        except json.JSONDecodeError:
            print(number, "invalid", raw.endswith(b"\n"))
```

**L11-Q06.** For an object-only `id,qty` JSONL policy, consider four complete lines `{"id":"c","qty":4}`, `{"id":"d","qty":true}`, `{"id":"e","qty":0}`, `{"id":"f","qty":1}`. Use exact integer validation and unique keys, no deduplication of record IDs in this toy task. Predict quarantine accounting and a transformed `qty` doubled output. Then remove the last LF: distinguish JSON Lines validity from the lesson’s fatal completeness policy.

**L11-Q07.** A transformer calls `json.load` once on a multi-record JSONL stream, catches a parsing error and writes the raw rejected line to logs; it publishes output during parsing. Explain the framing, privacy and partial-output defects. Design tests with a malformed complete record and an incomplete final record to distinguish policies.

### Independent implementation and engineering transfer

**L11-Q08. Controlled code modification.** Modify the JSONL lesson pipeline in a disposable copy to accept final complete records without LF, while retaining byte limits and strict UTF-8. Write a new contract stating how complete versus incomplete final JSON is classified; test valid no-LF, malformed no-LF, exact limit and prior fatal framing cases. Restore the canonical mandatory-LF lesson policy. Follow §1.2.

**L11-Q09. Independent practical task.** **Build: bounded JSONL quantity transformer.** Source: at most 512 bytes, each physical record at most 64 bytes including LF, at most 8 records, UTF-8 no BOM (initial BOM is fatal), LF required (CRLF permitted). Read at most 65 bytes per physical frame, checking cumulative bytes, framing and count before parsing. Parse each complete line strictly with duplicate-key and nonfinite rejection. Define a deterministic primary-reason order for your fixed counters before coding. Accept exactly `id` (one lowercase ASCII letter) and `qty` (integer 0–100 excluding Boolean); repeated IDs are permitted. Transform qty to twice its value, serialize compact JSONL with LF, and count invalid complete lines by fixed reasons; retain at most first two line numbers. Stage output within a 512-byte budget, publish exclusively only after successful scan. Tests: three good plus one bad, blank, malformed UTF-8, scalar, duplicate key, CRLF, final missing LF, exact/+1 record and cumulative limits (the +1 cumulative case necessarily also exceeds a record or count limit under this contract; use a separately stated reduced cumulative budget for an isolated test), existing target. Acceptance: valid parseable lines, correct order/count, no fatal publication, source preservation, bounded diagnostics and cleanup. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L11-Q10. Engineering judgment.** Design a record quality report for a model evaluation event stream: fixed reason counters, first few failure indices, total counts and separate structured results. Explain why a fatal framing error prevents trustworthy completion and how a downstream consumer should distinguish complete from partial runs.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 10. L06 — CLI arguments and parsing

**Associated lesson:** [06-command-line-arguments-with-argparse.md](SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L06-Q01.** Define terminal, shell, command, process, program, interpreter switches and application arguments. Explain `sys.argv[0]`, `sys.argv[1:]` and why token lists preserve a quoted path containing spaces.

**L06-Q02.** Compare positionals, required options, optional flags, default values, `choices`, `type`, `nargs`, `action="store_true"`, `--` and long-option abbreviation. Explain generated usage/help.

**L06-Q03.** Explain parser construction versus invocation and execution. Why separate `build_parser`, argument parsing, cross-field validation and main processing? How can one test a parser using a supplied token list?

**L06-Q04.** Explain subcommands and required subparsers, parse errors versus application errors, help status and safe handling of arbitrary tokens. Why does parsing a filename not authorize opening it?

### Intermediate tracing and diagnosis

**L06-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import argparse
p = argparse.ArgumentParser(prog="plan", allow_abbrev=False)
p.add_argument("input")
p.add_argument("-o", "--output", required=True)
p.add_argument("--mode", choices=("strict", "quarantine"), default="strict")
p.add_argument("--limit", type=int, default=10)
p.add_argument("--pretty", action="store_true")
for tokens in (["a.csv", "-o", "b.json"], ["a b.csv", "--output", "c.json", "--limit", "0", "--pretty"]):
    print(vars(p.parse_args(tokens)))
```

**L06-Q06.** For the trace parser, predict whether `--help`, `a.csv`, `a.csv -o b.json --mode other`, `a.csv -o b.json --lim 2`, and `a.csv -o b.json --limit 0` parse successfully or terminate. Distinguish parser-level behavior from an application rule restricting limit to 1–1000. Describe stdout/stderr and expected status classes; avoid dependence on exact usage formatting.

**L06-Q07.** A CLI splits a combined command string on spaces, uses `type=bool` for `--dry-run false`, allows abbreviations and opens files as part of parser construction. Explain four failure modes and design independent token-list and actual child process tests that detect them.

### Independent implementation and engineering transfer

**L06-Q08. Controlled code modification.** Modify your plan-only parser to add `inspect` and `convert` subcommands with distinct required parameters. Do not perform file I/O. Test help for each, missing subcommand, unknown options and valid paths containing spaces at the parsing layer; explain which path validation remains deferred. Restore original plan contract. Follow §1.2.

**L06-Q09. Independent practical task.** **Build: report plan CLI.** Positional input, required `-o/--output`, `--mode` strict/quarantine default strict, `--limit` integer 1–20 default 5, `--pretty` flag. Disable abbreviation and reject empty paths and lexical equality of input/output. Valid invocation prints a JSON plan (not a conversion); help is human-readable; usage errors status 2 with a controlled diagnostic. No file opens or writes. Test default, override, 1/20, 0/21, invalid mode, missing/unknown args, help, paths with spaces and sentinel unchanged. Use parser tests and actual `subprocess` calls with timeouts, no shell interpolation. Acceptance: correct values, statuses, stream separation and no file effects. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L06-Q10. Engineering judgment.** An engineer wants a shell command builder using interpolated user text. Explain why an explicit argument list is safer for child invocation; compare shell quoting with argparse token processing. Defer advanced process management to Module 14.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 11. L07 — Standard streams, redirection and process status

**Associated lesson:** [07-standard-streams-and-exit-codes.md](SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L07-Q01.** Define stdin, stdout, stderr, standard stream objects and process exit status. Why send diagnostics to stderr (roadmap retrieval question)? Explain why writing stderr text does not by itself imply failure.

**L07-Q02.** Compare `input()`, `sys.stdin.readline()`, text and binary standard streams, EOF and blank lines. Explain encoding, buffering, `flush=True` and when standard streams should not be closed by library code.

**L07-Q03.** Explain `sys.exit`, `SystemExit`, returning from `main`, the common status convention 0/nonzero and the lesson’s local 0/1/2/3 contract. Explain why status width, signal termination and shutdown failures are platform dependent.

**L07-Q04.** Explain Bash `<`, `>`, `2>`, `2>&1`, `|`, `$?` and `pipefail`. Compare with PowerShell/Windows command syntax at awareness level. Why can a successful consumer mask a producer failure and why is output redirection not a no-clobber guarantee?

### Intermediate tracing and diagnosis

**L07-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import subprocess, sys
child = subprocess.run([sys.executable, "-c", "import sys; print('data'); print('notice', file=sys.stderr); sys.exit(3)"], capture_output=True, timeout=5)
print(repr(child.stdout))
print(repr(child.stderr))
print(child.returncode)
```

**L07-Q06.** In Bash (paper trace), a producer emits one valid JSON result, emits a warning to stderr and exits 3; a consumer parses the result and exits 0. Compare `producer | consumer`, the same with `set -o pipefail`, and separate redirections to fresh files. Predict pipeline status and destinations. Explain why redirecting `2>&1` may break the consumer. Use actual small synthetic scripts only if practising.

**L07-Q07.** A `main()` returns 3 after a quarantined row, but the entry point merely calls `main()`. Another `print("done")` follows the JSON result. Diagnose the reported process status and parse failure; design process tests that check actual stdout, stderr and return code, not a direct function result alone.

### Independent implementation and engineering transfer

**L07-Q08. Controlled code modification.** Modify your stream CLI to add an optional pretty-print format without changing semantic JSON fields, stderr or status. Test clean, rejects, invalid usage and fatal framing, using explicit subprocess input bytes and a timeout. Discuss why a broken stdout consumer cannot roll back earlier output; restore original compact format. Follow §1.2.

**L07-Q09. Independent practical task.** **Build: bounded stream sum CLI.** Accept LF-terminated ASCII integers 0–9, one digit per record, input at most 20 raw bytes, at most 8 observed records; line max 2 bytes including LF, bounded read at most 3. Expose `--mode strict|quarantine` (default strict) as in the lesson. Strict stops on a rejected complete record; quarantine counts it and continues. Successful complete scan prints one JSON object with total/accepted/rejected/sum and one aggregate stderr warning if needed. Use 0 clean, 3 completed rejects, 1 fatal input/ordinary handled failure, 2 usage. No JSON before successful scan. Test valid/blank/invalid one-byte tokens, exact/+1 count, oversize or incomplete record, help and invalid mode, independently captured status. Note that the 20-byte cap is redundant for successful scans under the 8-record limit; exercise a separately stated lower cap to test equality independently, not by weakening the primary contract. Acceptance: correct streams/status/accounting, explicit error handling and no false rollback claim. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L07-Q10. Engineering judgment.** Design a data-processing pipeline interface for another engineer: define stdout schema, stderr messages, status handling and consumer response to 3. Explain what can be proven by subprocess capture versus a native shell run, and which failure modes remain if a pipe closes during output.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 12. L08 — Logging, severity and diagnostic integrity

**Associated lesson:** [08-logging-versus-print.md](SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L08-Q01.** Explain when `print` is appropriate for application results or simple interaction and when logging is appropriate for diagnostic events. Define log record, logger, handler, formatter, filter, root logger and propagation.

**L08-Q02.** List DEBUG, INFO, WARNING, ERROR and CRITICAL in numeric order and give a data-ingestion event for each. Explain the distinction between severity, process status and a business rejection.

**L08-Q03.** Explain logger and handler thresholds, effective logger level, formatting, destinations, `basicConfig`, duplicate handlers and propagation. Why may changing one threshold not change the observed logs?

**L08-Q04.** Explain parameterized logging and deferred formatting versus eager function argument evaluation; compare `logger.exception` with ordinary `error`. Explain how exception text, raw rejected records and control characters can leak sensitive data.

### Intermediate tracing and diagnosis

**L08-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import io, logging
sink = io.StringIO()
logger = logging.getLogger("practice.threshold")
logger.setLevel(logging.DEBUG)
logger.propagate = False
handler = logging.StreamHandler(sink)
handler.setLevel(logging.WARNING)
handler.setFormatter(logging.Formatter("%(levelname)s:%(message)s"))
logger.addHandler(handler)
try:
    logger.debug("start")
    logger.info("count=%d", 3)
    logger.warning("rejected=%d", 2)
    logger.error("failed")
    print(repr(sink.getvalue()))
finally:
    logger.removeHandler(handler)
    handler.close()
```

**L08-Q06.** For a logger with effective level INFO and a handler at ERROR, list emitted levels for five calls DEBUG through CRITICAL. Repeat with logger WARNING and handler DEBUG. Then reason about a child logger with its own handler and propagation enabled to an ancestor handler; when could a message appear twice?

**L08-Q07.** A data CLI logs each rejected raw row with `logger.warning(f"bad {row}")`, logs full exceptions and adds a handler every time `main()` runs. Review privacy, unbounded volume, duplicate configuration and stdout risk. Use a synthetic marker only and specify tests that fail if it appears in either stream at any supported level.

### Independent implementation and engineering transfer

**L08-Q08. Controlled code modification.** Modify your logging-aware quantity CLI to add a single bounded INFO completion event that includes only the accepted count. Compare INFO and WARNING invocations and all five levels for secret-marker omission, ensure the result and exit status are unchanged, and test repeated logger setup without duplicates. Restore original event contract. Follow §1.2.

**L08-Q09. Independent practical task.** **Build: safe batch event reporter.** Accept zero to eight synthetic positional tokens through argparse and optional `--log-level` with the five standard uppercase choices, default INFO. More than eight tokens is a fatal application limit, invalid options are usage errors with a fixed, non-sensitive diagnostic. Accept values `ok` and `retry`; classify other tokens as rejects without retaining/logging their content. On a completed run print compact JSON with integer `total`, `accepted`, `rejected` counts on stdout. Configure a named logger once at CLI entry with stderr handler and deterministic formatter. Use INFO start and completion, one WARNING for aggregate rejects, fixed fatal error diagnostics independent of log threshold, and local statuses 0/1/2/3. Test zero/8/9 tokens, invalid marker, invalid log level and help, five levels, no duplicate events after repeated setup, captured JSON/status, injected ordinary processing error with marker text (do not leak it). Acceptance: predictable bounded event count, severity behavior, unchanged public result across levels and no marker in diagnostics. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L08-Q10. Engineering judgment.** Explain why filtered or unavailable logging sinks cannot guarantee audit-grade persistence. A production incident has a failed job and no logs: distinguish application status, stream delivery and retention. Propose local synthetic tests, not production deployment.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 13. L09 — Environment and configuration validation

**Associated lesson:** [09-environment-configuration-and-input-validation.md](SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md)  
**Prerequisites:** Original lesson prerequisites and its own guided work; see the module README and completion gate.  
**Evidence target:** independent explanation, prediction, actual variation and negative test; preserve applicable lesson-specific criteria.

### Foundational retrieval

**L09-Q01.** Define process environment, environment variable, configuration file, CLI override, built-in default and secret. Compare `os.environ[key]`, `.get()` and `os.getenv()` for missing versus explicitly empty values. Explain parent/child inheritance without claiming child edits change the parent.

**L09-Q02.** Explain why environment values are strings, why `bool("false")` is not a Boolean parser and why integer lexical/range validation must be explicit. Contrast JSON native Boolean and integer types with textual settings.

**L09-Q03.** Explain per-key precedence defaults → file → environment → CLI, source provenance, absence versus explicit false, and why this module validates every supplied recognized layer even if overridden. Is that precedence a Python guarantee or application policy?

**L09-Q04.** Compare `.env` files with actual process variables and JSON config files. Explain explicit loading, safe defaults, required values, unknown and duplicate keys, bounded config reads, no secret dumps and why `.gitignore` alone cannot revoke a previously exposed credential.

### Intermediate tracing and diagnosis

**L09-Q05. Predict the output.** Before running this complete probe in a fresh interpreter, record each line of stdout, any stderr or exception, and the mechanism. Explain which observations are platform-dependent. Run only in the stated private synthetic context and compare with your prediction. This is a trace exercise, not a solution to Q09.

```python
import os
from unittest.mock import patch
with patch.dict(os.environ, {"PRACTICE_LIMIT": "", "PRACTICE_FLAG": "false"}, clear=True):
    print(repr(os.getenv("PRACTICE_LIMIT", "10")))
    print(repr(os.getenv("PRACTICE_MISSING", "10")))
    print(bool(os.getenv("PRACTICE_FLAG")))
    print("PRACTICE_MISSING" in os.environ)
```

**L09-Q06.** For the lesson’s plan schema, row_limit default 100; file 20; environment `50`; CLI `80`. Enumerate all 8 presence/absence combinations of the three optional sources and the selected value/source. Then replace environment with `""` or `"bad"` while CLI remains 80. Trace validation and explain why no successful plan should be emitted under the existing policy. Trace `dry_run` default true and explicit false override separately; this is not a project converter setting.

**L09-Q07.** A resolver uses `cli_value or env_value or file_value or default`, validates only the winner, prints the entire environment on error and accepts arbitrary JSON keys. Identify defects with explicit false, empty text, invalid lower layer and secrets; design cases with synthetic markers and separate public provenance.

### Independent implementation and engineering transfer

**L09-Q08. Controlled code modification.** Modify your plan-only config resolver to add a public `format` setting (default `compact`, choices `compact` or `pretty`) consistently across file, environment and CLI. Test all eight presence combinations, invalid lower layer, duplicate JSON key and unknown key. Do not add this field to the canonical converter contract; restore baseline after the variation. Follow §1.2.

**L09-Q09. Independent practical task.** **Build: validated retry-plan config.** Inputs: default `attempts=2`, `enabled=true`; optional private UTF-8 JSON object at most 128 bytes with only recognized keys (any subset, including empty), no BOM/duplicate keys/nonfinite values; environment mapping `PRACTICE_ATTEMPTS`, `PRACTICE_ENABLED`; optional CLI values via argparse (`--config`, `--attempts`, `--enabled true|false`); reject an explicitly selected missing config. `attempts` JSON integer (not Boolean) or text of 1–2 ASCII digits, range 1–5; `enabled` JSON Boolean or exact `true`/`false` text. Missing inherits, explicit invalid fails even if overridden. Resolve per key and emit only typed public values and provenance; no actual retries or external calls. Test eight precedence cases for each key, explicit false, invalid empty or lower value, unknown/duplicate keys, exact/+1 bytes, secret marker omission and process status. Acceptance: correct resolution, controlled diagnostics and no environment mutation; use a temporary child mapping or `patch.dict` restored automatically. Follow §1.2, including a written decomposition, own tests and recorded remediation.

**L09-Q10. Engineering judgment.** Explain why a configuration change should not require code edits yet must not disable core safety invariants. Propose a startup validation boundary for a local ML batch tool. Distinguish synthetic public config from genuine secret storage, and avoid requiring any external secret-management service.

**Retry cue:** Review the corresponding lesson’s theory, debugging and mastery sections only after your first attempt. On the delayed attempt, change fixture content, not the baseline safety requirements.


## 14. Integrated module practice — cross-topic engineering problems

Use the [original project specification](Projects/01-csv-to-json-cli-with-malformed-record-handling.md) and [project navigation guide](Projects/README.md) as the normative contract. These cases are supplemental; the existing public suite and A1–A8 acceptance gates are unchanged. In each case identify applicable lesson IDs, predict before running, and create fresh synthetic evidence. For actual project execution first finish your own implementation. Where a problem asks for design or trace only, do not claim runtime evidence. For a coding problem apply §1.2, and keep altered contracts separate from the canonical converter.

### Intermediate integrated cases

**I01. Reconcile a fresh CSV batch (L03, L04, L07).** Consider the exact UTF-8 LF bytes represented by `id,qty\nz,0\nk,1001\nk,0010\nz,2\nm,\np,7\n`. Predict accepted records in order, primary reason counts, total, acceptance/rejection fractions, output array, exact compact file byte count including LF, stdout summary fields and process status in quarantine. Repeat for strict mode and specify whether the scan completed. Create the fixture independently, run your converter with both modes in separate fresh directories, capture actual child status, parse the data file and stdout separately, compare unchanged source bytes. Do not invent counts for rows the strict scan has not observed.

**I02. Physical versus logical record boundaries (L03, L05, L10).** Create a UTF-8 CSV fixture with CRLF header and a quoted ID containing a comma, then a quoted ID containing CRLF, followed by one valid row without final newline. Predict parser output, physical line numbers, application acceptance and reason counts. Compare with an unterminated quoted field at EOF. Decide why CSV and JSONL cannot blindly share a per-physical-line parser. Test a blank physical line between data records versus a delimiter-only row. Do not remove CR/LF globally before parsing.

**I03. Configuration conflict (L06, L09).** For the project’s three-setting schema, file `{"row_limit":20,"mode":"quarantine","log_level":"WARNING"}`, environment `ROW_LIMIT=50`, `ORDER_LOG_LEVEL=ERROR`, CLI `--row-limit 80 --mode strict`: derive effective values and provenance. Then introduce `ROW_LIMIT=bad` while keeping CLI 80. Predict status and whether data reading begins. Test an empty supplied value, a duplicate config member and an invalid CLI value separately; distinguish usage errors from configuration errors under project §8. Do not introduce `dry_run` from the plan-only lesson into the converter.

**I04. Exact byte and state bounds (L05, L10, L04).** Design fixtures at 65,536 and 65,537 bytes using the project’s permitted blank physical lines and a valid small record. Calculate the raw bytes before execution; verify parsed-record count versus byte budget. Create a valid 1,000-record case with unique 16-character IDs and qty 1000. Derive the maximum serialized array size including commas, brackets and final LF, then verify the file length and each typed value. Show why the input, decoded snapshot, list, uniqueness set and serialization coexist in memory; distinguish a configured bound from measured resident memory. Use only the tiny course budgets, not production-sized files.

**I05. Publication and delivery (L01, L12, L07).** Draw an ownership timeline for a source, staging file, final target and stdout. Compare existing-target refusal, pre-output parse failure, injected copy-write failure after exclusive creation, injected cleanup failure and successful publication followed by failed stdout delivery. Predict which entries remain, which belong to the current invocation, expected diagnostics/status and what can be safely retried. Use controlled failure injection only in your private implementation; never delete an entry your invocation did not create. Explain why a completed scan does not prove publication and why an already published valid file may remain after delivery failure.

**I06. Diagnostic separation (L07, L08, L09).** On a three-row batch containing one synthetic invalid marker (not real sensitive data), compare the project’s five log thresholds. Predict which normal diagnostic events are emitted, how mandatory fatal diagnostics differ, whether JSON data or status changes, and how to detect a raw marker leak. Run isolated actual child processes, compare data bytes, stdout schema, stderr and status. Create a test that fails when a warning moves to stdout or when a raw rejected value is logged; do not weaken the public harness.

### Advanced within-module integration

**I07. Test inventory and independent oracle (L03, L04, L10, L11; gate G6).** Choose at least ten fresh independent cases for the original project, in addition to its 15 public methods and all applicable T01–T32. Map each case to a contract clause and A gate, write predictions before code review, and use an independent handwritten table of accepted/rejected rows to determine expected outputs. Include competing primary reasons, an invalid earlier duplicate candidate, exact/+1 bytes and rows, existing sentinel, an incomplete scan and a publication failure. Record actual method/case counts, skipped cases, runner and child statuses. Run the required baseline in both modes and explain why mocks cannot replace mandatory actual file tests.

**I08. Defect detection challenge (L01, L03, L04, L10, L12; gate G6).** After writing holdouts, select two distinct plausible defects in disposable copies of your own converter: one safety defect (e.g. accidental overwrite of a disposable sentinel), one correctness defect (e.g. counting only accepted rows against the limit). Predict targeted failure; execute only bounded synthetic fixtures; explain whether the failing assertion proves the intended cause. Restore, rerun the required full baseline in both modes and document the revision. If a mutation survives, strengthen your independent tests rather than edit the canonical public harness.

**I09. Fresh stream redesign (L10, L11, L04).** Design a separate JSONL export for a small bounded event feed with a different explicitly documented schema from the CSV project. Choose a fixed set of event categories and at most 64 records, 128 bytes per physical record and 4,096 bytes total. Require LF for the local batch policy and UTF-8 without BOM; separate format validity from schema. Plan a bounded transformation, fixed-size counters, at most two diagnostic indices, and safe exclusive publication only after a complete scan. Explain output byte budget and staging needs; test valid, malformed complete, missing LF, exact/+1 bounds, duplicate member and existing target. No new canonical project or change to the converter’s JSON-array output. Acceptance: your chosen written contract, independently verified counts/records and no fatal publication.

**I10. Independent rule change (L06, L09, L03; gate G7 and project A8).** After completing the baseline project, perform the independent modification required by the project specification; use the exact A8 instructions and retain the unchanged baseline. For supplemental transfer, design a separate toy plan setting that caps quantity (public integer 0–1000) with explicit precedence and invalid lower-layer rejection. Predict effect of zero, absent and invalid overrides. Implement only in a disposable plan-only variation, not the canonical converter. Show the contract diff, new tests and restored baseline. Explain what a reviewer would need to verify before incorporating this kind of change into a real data contract.

**I11. Code review and recovery triage (all subcategories).** Review a hypothetical tool whose author claims: “It is streaming because it iterates over rows; it is safe because `resolve()` succeeded; `int()` validates quantities; JSON can be written with `w`; `print` is enough logging; all tests pass because exceptions return 0.” For each assertion, identify the false or incomplete premise, affected contract, minimal reproducing case, test oracle, correction strategy and residual limitation. Prioritize safety and data correctness before cosmetic refactoring. Explain why the author’s self-review is not independent approval and why merely reproducing the claim in a generated report is not evidence.

**I12. Design defense and transfer (gate G1–G8).** Without AI or copied solutions, draw the original converter’s data/control flow from configuration through output, including all failure paths, limits, ownership and data/diagnostic channels. Then choose one fresh transfer task from completion gate §9.2 with new fixture content not used in this bank or public suite. Explain which APIs and invariants are reused, implement independently, test normal/boundary/negative behavior and defend the change. Classify evidence and unresolved gaps. Discuss what is deferred to Modules 14, 15, 17, 21 and 25; do not present this small local utility as production-grade ETL. Completion is judged by the existing gate, not by answering this question alone.

## 15. Assessment review, remediation and retention

Use the original [completion gate](completion-gate.md) §4 rubric: 0 not demonstrated, 1 partial understanding, 2 competent, 3 transfer. It is a proposed local rubric and not an approved stage policy. Every required lesson outcome needs an independent example, mechanism explanation and observed negative test plus its original requirements. The bank deliberately does not define a competing pass percentage. A critical safety, data correctness, verification or governance failure cannot be offset by strong answers elsewhere.

### 15.1 Evidence record (copy per question or grouped exercise)

```text
Question ID(s), owning lesson, applicable gate / project contract:
Attempt date, difficulty, closed-notes or reference-assisted:
My independent answer / prediction / dry run (E):
Own design, revision, test plan and fixture:
Actual environment, command, result/status and file effects (O):
Negative/boundary test and expected versus actual:
Failure explanation, repair and regression observation:
Resource bound, privacy/safety checks and unresolved limitations:
Assistance or hints used, independent holdout, simulation/history/unavailable labels:
Rubric level and reviewer/self-review (no invented approval):
Status: not started / in progress / blocked / passed with observed evidence
One-day retry date and observed result (or pending):
One-week retry date and observed result (or pending):
Next remediation action:
```

### 15.2 Remediation routing

| Symptom | Revisit | Fresh retry requirement |
|---|---|---|
| Wrong modes, bytes or cursor | L01 | Fresh append/read-back and existing sentinel |
| Wrong CWD or path meaning | L02 | Two working directories, missing path |
| Mojibake, silent decode or wrong size | L05 | Different multilingual fixture and exact byte check |
| Overwrite, link or cleanup defect | L12 | Own disposable failure and sentinel; paper TOCTOU reasoning |
| Wrong row boundaries or schema | L03 | Quoted logical record plus ragged/grammar failure |
| Wrong JSON types or duplicate handling | L04 | Fresh nested value and Boolean/duplicate negative test |
| Growing state or ignored size cap | L10 | New bounded trace, exact/+1 and memory reasoning |
| Wrong JSONL record isolation | L11 | Fresh three-valid/one-invalid and fatal framing variation |
| Wrong argument/default handling | L06 | Independent token lists and actual help/usage status |
| stdout contamination or status defect | L07 | Separate actual child captures and pipeline explanation |
| Logging threshold or marker leak | L08 | Five-level test, aggregate events and controlled diagnostics |
| Precedence/empty/false defect | L09 | Eight presence combinations and invalid lower layer |
| Integrated defect or missing evidence | I01–I12 | Repair the contract failure, run required baseline and fresh independent case |

### 15.3 Retention plan and progression

Immediately after the first attempt, classify gaps and revisit only the owning material. After one day, answer at least one retrieval question and retry the code modification for each lesson with changed synthetic values; after one week repeat with a new fixture and explain the mechanism without notes. Write actual dates and outcomes; pending future sessions are not completed observations. If you cannot defend a result, return to the owning prerequisite and repeat the negative case. Complete the integrated project and applicable assessments before formal progression. Use the non-compensatory G1–G8 decision and project A1–A8, not the number of questions answered. Independent implementation and learner mastery remain to be demonstrated; formal advancement remains subject to approved governance. The next scheduled curriculum document is the local module roadmap; it is not supplied here.
