# Module 15 Projects — Unicode and Binary Record Parser

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Directory:** `Projects/`  
**Scheduled position:** Category 70/88; module 12/16.  
**Environment:** CPython 3.13; standard library only.

> Start here before implementing the project. This index is an orientation document, not a source-code repository, completed implementation, acceptance record or proof of learner mastery. Use the linked specification as the detailed contract. All learner status fields below begin pending.

## 1. Project index and purpose

| Project | Purpose | Status |
|---|---|---|
| [01 — Unicode and Binary Record Parser](01-unicode-and-binary-record-parser.md) | Build a bounded local parser for a toy binary format; validate frame sizes, decode UTF-8 incrementally, preserve original data and derive NFC, and verify compressed intake and resource cleanup. | Specification generated; learner implementation and acceptance pending |

This is the only project in this module's original tree. Read the specification before creating code or tests. It contains the wire contract, functional requirements F01–F08, non-functional requirements N01–N06, guided implementation, independent milestones, fixture matrices and evidence template. The README is a starting point and progress checkpoint; do not replace those requirements with this shorter summary.

The project simulates the intake boundary of a data ingestion system using small synthetic records. It teaches why framing, decoding, text normalization, validation and publication must be separate decisions. The same principles matter for multilingual data pipelines, log ingestion, binary model-input readers and AI text streaming, but this toy format is not a production protocol or a secure model loader.

**Estimated effort:** 7–11 hours, within the module's 22–34-hour estimated workload. Work at the pace needed for independent understanding; the estimate is not a mastery criterion.

### Learning objectives

By completing the project, you should be able to independently:

- Derive an explicit binary header, byte order, offsets and payload lengths from a wire contract.
- Read bounded binary chunks, distinguish short reads from EOF and reject malformed frames before publication.
- Decode strict UTF-8 with a separate incremental decoder for each frame, preserve raw bytes and original text, and derive NFC only for the designated field.
- Implement bounded multi-frame orchestration and a single-member gzip adapter without returning an accepted prefix on late failure.
- Manage caller-owned streams, private temporary stages, buffer views and optional read-only mappings correctly.
- Design independent fixtures, negative tests and regression tests, defend your code and document resource/security limitations.

## 2. Prerequisite readiness and lesson navigation

Complete the following diagnostic checks before the relevant milestone. If a prerequisite is missing, revisit it; do not mark it as learned merely because a file exists.

| Prerequisite | Demonstrate before proceeding |
|---|---|
| Computer Fundamentals — bytes, numeric representation, endianness, encoding and storage | Explain `258 = 0x0102` and represent it in two big-endian bytes; distinguish encoded bytes from code points. |
| Computer Fundamentals — virtual memory | Before M4, distinguish virtual mapped size from physical page residency. |
| Modules 06–07, including 07.04/05/10 | Use `with` for binary files, distinguish format rejection from `OSError`, and explain serialization and explicit decoding. |
| Module 14 — file/resource helpers | Create and clean a caller-owned temporary fixture safely. |
| Module 12 — iterators and context managers | Explain iterator consumption and cleanup on exceptional exit before composition work. |
| Module 17 — security awareness | Explain why unknown pickle files and unbounded decompression are forbidden before negative-input and security exercises. |

The following links use the original canonical directory layout. Read the technical lessons in the scheduled subcategory order; revisit relevant sections while implementing.

| Lesson | Apply to the project |
|---|---|
| [15.01 — Bytes, bytearray and memoryview](../SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md) | Bounded binary buffers; release views before resizing or closing exporters. |
| [15.02 — Struct and binary file formats](../SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md) | Q1 header `>2sH`, length and offset calculations; do not import BR fields. |
| [15.03 — Unicode normalization](../SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md) | NFC versus raw representation; preserve compatibility distinctions. |
| [15.04 — Advanced regular expressions](../SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md) | Optional bounded separate-label validation, not Q1 grammar. |
| [15.05 — Text utilities](../SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md) | Optional escaped diagnostics; similarity is not equivalence. |
| [15.09 — Text/binary boundaries and stream decoding](../SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md) | Short reads, partial characters and per-frame finalization. |
| [15.06 — Serialization risks](../SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md) | No unsafe deserialization or unknown artifact loading. |
| [15.07 — Compression](../SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md) | Reuse the guided `verified_stream` component with project-specific limits. |
| [15.10 — Archive resource limits](../SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md) | Private staging, aggregate limits and fail-closed behavior; no archive extraction in this project. |
| [15.08 — Memory mapping](../SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md) | Optional stable, read-only mapped comparison; not the MR01 format. |

If advanced prerequisites are not ready, work only on the basic guided single-frame activity using controlled local fixtures. Defer corresponding extensions and record the blocker. Do not experiment with unknown files to learn error handling.

## 3. Environment and workspace setup

Use a local Python 3.13 interpreter, a text editor and terminal. No external packages, downloads, accounts, paid compute, network access or GPU are required. Use a maintained security-patched interpreter outside the controlled lab. Select the command for your platform (`python`, or the installed Python 3.13 launcher). Record actual OS and architecture, Python version, Unicode DB and zlib runtime. On a platform without working `mmap`, keep the buffered baseline and document the limitation.

Run these commands in your own authorized working directory; the examples assume `python` invokes the selected interpreter.

```sh
python --version
python -c "import unicodedata,zlib; print(unicodedata.unidata_version,zlib.ZLIB_RUNTIME_VERSION)"
```

Required libraries: `bytes`, `bytearray` and `memoryview` built-ins; `struct`, `codecs`, `unicodedata`, `io`, `dataclasses`, `gzip`, `zlib`, `tempfile`, `pathlib`, `unittest`; `mmap` for the conditional comparison. Optional `re` and `difflib` apply only to the separate reporting variation. No `pip install` is needed.

Create your own `q1-parser-lab/` workspace outside the canonical curriculum directories. The following is the proposed structure from specification §3, not a list of already delivered source files:

```text
q1-parser-lab/
├── q1_single.py
├── q1_multi.py
├── q1_compressed.py
├── bounded_stream.py
├── test_q1_single.py
├── test_q1_multi.py
├── test_q1_compressed.py
├── mapping_compare.py
└── evidence.md
```

| File | How to obtain it |
|---|---|
| `q1_single.py` | Retype and explain the guided reference in specification §5. |
| `test_q1_single.py` | Preserve the guided suite in §6, including its original negative cases. |
| `q1_multi.py`, `test_q1_multi.py` | Independently implement and test §7. |
| `bounded_stream.py` | Reuse the guided verified-stream module from lesson 15.07 after understanding its contract. |
| `q1_compressed.py`, `test_q1_compressed.py` | Independently implement and test §8. |
| `mapping_compare.py` | Retype the controlled comparison in §9, where supported. |
| `evidence.md` | Record your own observations using §11.1; never copy expected results as actual observations. |

Implementation link (learner-owned repository or local revision): **pending — enter after creation**. Do not add a fictitious URL, change the canonical curriculum tree, or create a second project README in place of the scheduled module landing page.

## 4. Project contract at a glance

The authoritative project contract is [specification §2](01-unicode-and-binary-record-parser.md#2-project-scope-and-acceptance-contract). The Q1 tag identifies version 1; there is no additional version byte, checksum, delimiter or padding.

| Field | Requirement |
|---|---|
| Tag | ASCII `Q1` (`51 31`), exact match |
| Payload length | Unsigned 16-bit big-endian, 0–64 permitted bytes |
| Payload | Exactly L bytes, strict UTF-8 |
| Record size | 4-byte header + L; maximum 68 bytes |
| Empty policy | Empty payload valid, empty source invalid |
| Result | `Record(offset, raw, text, normalized)` with absolute frame offset relative to logical input start; original immutable bytes and original text retained, NFC derived separately |
| Source | Finite blocking binary `read(n)`; legal short nonempty reads; `b''` is EOF; source remains caller-owned |
| Acceptance | Return one complete record or all staged records only after whole-input verification. Reject trailing bytes in single-frame mode; no partial batch on failure. |

Known answer: `5131000365cc81` is seven bytes. Header `51 31 00 03` declares three payload bytes `65 cc 81`, representing `e` + U+0301. NFC produces U+00E9 (`é`, UTF-8 `c3 a9`), but the original length remains three. A second frame `5131000142` begins at byte 7, and the combined input ends at byte 12. Derive this by hand before executing. Do not use normalized length to advance offsets.

### Budget checkpoint

| Limit | Contract |
|---|---:|
| Header | 4 bytes |
| Payload per record | 64 bytes |
| Full record | 68 bytes |
| Read chunk | 1–16 bytes; default 4 |
| Normalized UTF-8 per record | 256 bytes |
| Records per batch | 8 |
| Accepted binary input per batch | 544 bytes |
| Normalized UTF-8 per batch | 2,048 bytes |
| Compressed input | 128 bytes |
| Expanded gzip output | 68 bytes (exactly one Q1 frame) |
| Read-only mapping comparison | 68 bytes maximum, nonempty stable fixture |

At the eight-record limit, at most one extra byte is read to establish EOF or `record_limit`; 545 bytes may therefore be observed when the first eight records occupy 544. Do not count the rejected probe as accepted input. The byte caps are educational application-level constraints, not OS memory quotas or hard timeouts. No new configurable aggregate knobs or wire fields are required.

Error policy: use the specification's `RecordError` categories and frame-start offsets; distinguish `StreamError` for compressed-envelope failures, invalid configuration (`ValueError` before reads), and propagated operational `OSError`. Use explicit validation, not runtime `assert`. Retain legitimate Unicode scalar sequences, including BOM and NUL; do not strip, replace, casefold or apply NFKC to the core field. Escape or omit raw payloads in diagnostics.

## 5. Recommended implementation sequence

| Milestone | Read in project specification | Action and evidence |
|---|---|---|
| M0 — Setup | §§1–3 | Record prerequisites, actual environment and hand-derived wire offsets. |
| M1 — Single frame | §§4–6 | Retype and explain the reference, preserve all 14 guided tests, derive independent fixtures and verify short reads and rejection. |
| M2 — Multiple frames | §7 | Implement `parse_many` yourself, using `read_frame` if understood; verify M2-01–M2-14 and at least two novel cases, private staging, limits and exact offsets. |
| M3 — Gzip intake | §8 | Implement `parse_gzip_single` yourself; reuse `verified_stream`, explicitly select gzip, verify before parsing inside the stage context, run C01–C12 and real stage-closure checks. |
| M4 — Mapping comparison | §9 | Compare `ACCESS_READ` to buffered access on the same nonempty stable fixture where supported; record equality and cleanup. Optional diagnostics are separate from acceptance. |
| M5 — Engineering review | §§10–12 | Run unchanged tests in both modes, perform at least two detected mutations and restore, document limits and complete independent assessment. |

No complete solution is provided here for M2 or M3. First implement independently. Follow §12 for the no-AI assessment, independent modification and held-back cases. A reviewed specification is not a replacement for writing code.

## 6. Run and verify

After creating the corresponding files, run these commands from the learner workspace. They are not commands to run from the curriculum `Projects/` directory. The Python reference file has a small known-answer entry point; the test files are discovered by their `test_*.py` names.

```sh
python q1_single.py
python -m unittest discover -v
python -O -m unittest discover -v
```

The guided suite is expected to contain 14 methods; independent tests increase the eventual count. Check that the suite actually discovers tests (a zero-test run is not evidence). Record counts, skips, failures and actual output in `evidence.md`. The `-O` run checks that public validation survives removal of Python assertions; it does not prove all security properties. Do not remove or weaken assertions in the test suite. For M4, after creating the script and confirming support, run:

```sh
python mapping_compare.py
```

Expected observations on a supported environment: mapping closed, same result as buffered reading, source closed, fixture removed. Record what actually happens; if unsupported, document the platform limitation and retain mandatory buffered evidence. Do not infer performance gains or physical-memory usage from an equality comparison.

### Required fixture and test inventory

Use the detailed [test matrix in §7.1](01-unicode-and-binary-record-parser.md#71-independent-test-matrix), [compression cases in §8](01-unicode-and-binary-record-parser.md#8-independent-milestone-m3--bounded-compressed-intake) and [integrated strategy in §10](01-unicode-and-binary-record-parser.md#10-integrated-test-strategy-and-engineering-constraints). These are expected outcomes, not your results.

| Category | Required checks |
|---|---|
| Known answer and bounds | Independent hex construction, 0–64 ASCII payload lengths, reject 65/65,535 declarations before body reads, all proper prefixes rejected. |
| Unicode and chunks | All four partitions of the three-byte known answer; composed/decomposed, Bengali, emoji, combining expansion, NUL/BOM and malformed or incomplete UTF-8. |
| Multi-frame | All 14 M2 rows, two additional independently designed cases, eight maximum frames, ninth-frame or late-failure rejection, offsets/read traces, no partial result. |
| Compressed | All 12 C rows (C06 has two variants), valid/empty/max frame, too-large input/output, truncation, corrupt checksum, trailing/concatenated data, malformed inner record and operational failure; real stage closure. |
| Resources | Caller owns source; stage closes on success/failure; mapping and views released before fixture deletion. |
| Regression | At least two bugs detected by unchanged tests; restore code and rerun; normal and optimized execution. |

Use error codes, offsets and observed side effects, not only a general exception expectation. Record whether a check is simulated or actually executed. If a case fails, reproduce the smallest fixture, inspect read requests and relevant traceback, preserve the failing test, repair code and rerun the regression suite. Do not change the wire format to make tests pass.

## 7. Safety, data and resource rules

- Work only with tiny self-generated fixtures in a private learner-owned directory or in memory. No production data, credentials, external archives, unknown binaries or remote service calls.
- Do not deserialize untrusted `pickle`, `marshal` or `shelve` data, including unknown model files. Do not auto-detect formats or fall back to another loader after rejection. A checksum is not proof of authenticity.
- Validate magic and declared length before allocating/reading the body; finalize the decoder at each payload boundary; preserve raw text and bytes; reject malformed input before returning results.
- Enforce compressed-input and actual expanded-output limits separately, verify EOF/checksum and reject trailing or concatenated members. Do not use unbounded `gzip.decompress` for intake; the specification's tiny self-generated demonstration is not the intake algorithm.
- No archive extraction, recursive expansion, actual decompression bombs, unsafe paths, or concurrent-truncation experiments. Use controlled malformed fixtures and deliberately low caps.
- Use context-managed temporary stages; never let a stage or live view escape its ownership boundary. Only map an exclusively owned stable nonempty file and close mapping before file/deletion. A size check does not prevent concurrent modification.
- Do not claim production readiness, hard deadlines, CPU/RSS/disk quotas, transactional external sinks or performance improvements. These require additional infrastructure and representative measurements.
- Review AI-generated code and shell commands before executing; do not install unverified dependencies, disclose sensitive data, or allow an assistant to delete or weaken tests.

## 8. Deliverables, acceptance and progress record

Submit the implementation and test files listed in §3 of this README, a wire-format table, fixture manifest, error-policy table and `evidence.md`. The tables/manifests may be sections in the evidence file; preserve a revision identifier and actual logs. Use the [specification's acceptance and evidence template](01-unicode-and-binary-record-parser.md#11-acceptance-and-delivery-checklist) as the authoritative checklist. Record format version, known-answer hex, expected versus actual outcomes, byte budgets, resource lifetimes, normal/optimized test commands, mutation failures and restoration, AI assistance and reviewer decision. Missing evidence stays pending or blocked.

| Gate | Required evidence | Initial learner status |
|---|---|---|
| G0 — Prerequisites | Diagnostic explanations, setup, version information | Pending |
| G1 — Single frame | Guided 14 tests unchanged; independent fixtures and truncation | Pending learner run |
| G2 — Multi-frame | M2-01–M2-14 + two novel cases; observed limits and offsets, no partial result | Pending independent implementation |
| G3 — Compression | C01–C12, EOF/checksum/budget policies, actual stage cleanup | Pending independent implementation |
| G4 — Mapping | Equal results and cleanup where supported; otherwise documented exception plus buffered baseline | Pending learner run |
| G5 — Review | Both test modes, two detected mutations, restored suite, ownership and limits review | Pending |
| G6 — Mastery | No-AI repair/implementation, teach-back and all three unseen fixture assessments | Pending |

Review all F01–F08 and N01–N06 in specification §2.5. A failed critical gate cannot be averaged away by passing others. Project acceptance requires observed evidence and independent review; learner mastery requires separate independent assessment. Keep optional features optional. A blocked requirement must have an explicit reason, not a fabricated pass.

### Independent work and AI assistance

Complete the no-AI scratch task in §12.1 before consulting the guided solution during that attempt. Independently implement the byte-only single-frame validation, then strict decoding and NFC. Modify multi-frame counting and add a late-failure regression test without AI. The reviewer supplies at least three unseen small cases (valid multilingual, invalid/truncated and late multi-frame failure) after you have written tests; derive expected outcomes independently and require all three to pass. Do not treat the public matrices as held-back evidence. If later using an AI tool, document its changes, review every diff, verify the original tests and independently explain and repair the code.

### Update after the lab

| Field | Learner entry |
|---|---|
| Repository location/revision | Pending |
| Environment and date | Pending |
| Last completed milestone | Not started |
| Test evidence location | Pending |
| Acceptance gate status | Pending |
| Independent review/mastery status | Pending |
| Blockers and next action | Pending |

Use `not started`, `in progress`, `blocked`, or `passed with observed evidence` as appropriate. Do not infer project acceptance, mastery or production validation from documentation status.

## 9. Curriculum navigation

Return to the [module landing page](../README.md) and use the [module completion gate](../completion-gate.md) once those scheduled documents are available. They are planned canonical files, not yet generated at this position. The next scheduled file is the module-level `README.md` (category 71/88, module 13/16); it is distinct from this project index. Continue to the module supporting documents according to the original schedule. No change to the project specification or original tree is implied by this README.
