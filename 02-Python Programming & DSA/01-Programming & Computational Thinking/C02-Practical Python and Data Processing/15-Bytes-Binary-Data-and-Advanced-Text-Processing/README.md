# Module 15 — Bytes, Binary Data and Advanced Text Processing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**File:** Module root `README.md` (category 71/88; module 13/16)  
**Target environment:** CPython 3.13, standard library only.  
**Estimated total study workload:** 22–34 hours, including the integrated project (estimated 7–11 hours). Time is a planning aid, not a mastery criterion.

Read this page before studying the module. Use it to find lessons, check readiness, plan independent practice and track evidence. It is not the project-specific [Projects/README.md](Projects/README.md), a substitute for the lessons, or a certification of completion.

## 1. Purpose and curriculum context

The purpose is **correct and bounded text/binary processing**. In earlier programming modules you learned Python values, errors, file I/O and standard library tools. Here you apply those foundations to data that must be interpreted according to a representation contract. Bytes are not automatically text; a read boundary is not necessarily a record boundary; a declared length is not proof of actual size; and a transformation may change meaning.

By the end of the module, independently demonstrate that you can:

- Choose `bytes`, `bytearray` or `memoryview` with a clear ownership and copying rationale.
- Read and write explicitly defined binary layouts with portable byte order and validated sizes.
- Distinguish code points, encoded bytes and user-perceived characters; select normalization and comparison policies without losing required information.
- Use bounded regular expressions and readable text utilities without treating similarity as equivalence or normalization as sanitization.
- Reconstruct UTF-8 across arbitrary short reads, finalize decoders at logical boundaries and reject malformed data.
- Distinguish safe data exchange from trusted Python-specific serialization; never deserialize unknown pickle, marshal or shelf data.
- Distinguish encoding, compression, integrity checks and authentication; enforce separate input and expanded-output budgets.
- Reject unsafe archive metadata and manage resources and partial failures under a defined extraction policy.
- Explain virtual versus resident memory and compare mapped access with buffered reads under controlled conditions.
- Integrate these capabilities into a tested binary-record parser, justify its limits, and independently repair defects.

These capabilities support streaming logs, network ingestion, data formats, multilingual search/NLP and inference inputs. They do not make the learner a production security, storage or performance specialist by themselves.

## 2. Readiness and prerequisites

| Prior knowledge | Readiness check (perform without copying a solution) | If not ready |
|---|---|---|
| C01 Python fundamentals: strings, lists, functions, conditions, loops, integers | Write a function that validates an integer length, loops over a short sequence and returns a value. Explain why Boolean values need an explicit policy in numeric contracts. | Revisit C01 before the affected lesson. |
| Computer Fundamentals: byte representation, numeric ranges, endian order, encodings | Derive the two bytes of 258 in big-endian and little-endian order; explain why UTF-8 byte count can differ from string length. | Revisit representation and encoding before SC01 and SC02. |
| Computer Fundamentals: storage and virtual memory | Explain why virtual address range size is not the same as physical RAM residency. | Defer SC04 mapping experiments. |
| Module 06 — Exceptions, Validation and Resource Management | Reject a bad input explicitly; explain exception propagation, context cleanup and why `assert` is not public-input validation. | Revisit Module 06 (including 06.05 for mapping). |
| Module 07 — Text Files, Structured Data and CLI Programs | Distinguish binary and text reads; explain encodings, safe structured data and short reads. | Revisit 07.04 for serialization contrast, 07.05 for bytes/Unicode, 07.10 for streaming. |
| Module 14 — Standard Library Toolkit | Create and clean a private temporary directory and write a small binary fixture using a context manager. | Revisit file/resource helpers, including 14.09 for compression/archive prerequisites. |
| Module 12 — Iterators and context managers | Explain iterator consumption and cleanup when an exception leaves a context. | Revisit before composing stream iterators or context-managed stages. |
| Module 17 — Security awareness | Explain why unknown serialized artifacts and unbounded expansion are unsafe, and why provenance matters. | Defer hostile-input/security exercises until the relevant prerequisites are ready. |

Missing prerequisites are not a reason to change the canonical tree. Start only with authorized controlled fixtures for activities you can safely perform. Record blockers and return to the appropriate prerequisite. Security exercises here use harmless small synthetic negative cases, not real hostile files. Learner readiness is not yet assessed.

## 3. Complete original module tree

The original names, numbering and subcategory order are preserved. There are four technical subcategories, ten topic files, two project documents, and four module-level documents (16 files in total). The canonical tree describes curriculum documentation, not an already implemented code repository.

```text
15-Bytes-Binary-Data-and-Advanced-Text-Processing/
├── SC01-Binary-Representation-and-Binary-Formats/
│   ├── 01-bytes-bytearray-and-memoryview.md
│   └── 02-struct-and-binary-file-formats.md
├── SC02-Unicode-Regex-and-Text-Utilities/
│   ├── 03-unicode-normalization-and-text-pitfalls.md
│   ├── 04-advanced-regular-expressions.md
│   ├── 05-difflib-textwrap-and-string-utilities.md
│   └── 09-text-binary-boundaries-and-stream-decoding.md
├── SC03-Serialization-Encoding-and-Compression-Safety/
│   ├── 06-pickle-marshal-and-shelve-risks.md
│   ├── 07-base64-zlib-gzip-and-stream-compression.md
│   └── 10-untrusted-archives-and-decompression-resource-limits.md
├── SC04-Memory-Mapped-and-Large-Binary-Files/
│   └── 08-mmap-and-large-binary-files.md
├── Projects/
│   ├── 01-unicode-and-binary-record-parser.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md
```

Separate review reports are QA evidence, not additional canonical module files. This document uses relative links for the canonical layout; place the downloaded Markdown files into their specified folders without renaming them.

## 4. Lesson navigation and recommended sequence

Begin with SC01, continue SC02 (including Topic 09), then SC03 (including Topic 10), and finish SC04. Topic numbers identify the original filenames; they do not override the subcategory dependency order. The following table is both a navigation index and a checkpoint for expected competencies. Each row links to the detailed theory, implementation, independent exercises and mastery checks; do not replace those activities with reading the table.

### SC01 — Binary Representation and Binary Formats

Read explicit byte layouts and validate sizes before decoding.

| Schedule (category / module) | Lesson and prerequisite | Practical evidence |
|---|---|---|
| 59/88 · 01/16 | [01 — Bytes, Bytearray and Memoryview](SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md). Computer Fundamentals bytes; 07.05. | Demonstrate a bounded edit, explain copy versus view, release views before resizing; exercise a negative case. |
| 60/88 · 02/16 | [02 — Struct and Binary File Formats](SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md). 15.01, numeric ranges and endian order. | Derive a portable header by hand, pack/unpack it, reject bad lengths and truncated records without reading outside the format. |

### SC02 — Unicode, Regex and Text Utilities

Preserve text meaning across normalization, comparison and chunk boundaries.

| Schedule (category / module) | Lesson and prerequisite | Practical evidence |
|---|---|---|
| 61/88 · 03/16 | [03 — Unicode Normalization and Text Pitfalls](SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md). 07.05 and 15.01. | Compare canonical equivalents and deliberately distinct strings; preserve raw data and document a field-specific policy. |
| 62/88 · 04/16 | [04 — Advanced Regular Expressions](SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md). C01 strings, 15.03, Boolean matching. | Extract named fields from a bounded synthetic log; test missing/extra fields, explain fullmatch and backtracking risks. |
| 63/88 · 05/16 | [05 — Difflib, Textwrap and String Utilities](SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md). 15.03, list/string operations. | Produce a readable configuration diff without changing originals; show limits of similarity and lossy transformations. |
| 64/88 · 06/16 | [09 — Text-Binary Boundaries and Stream Decoding](SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md). 15.01/03 and 07.10. | Decode a split multilingual fixture under bounded reads; reject an incomplete final sequence and distinguish byte chunks from frames. |

### SC03 — Serialization, Encoding and Compression Safety

Select representations according to trust boundaries and enforce input/output limits.

| Schedule (category / module) | Lesson and prerequisite | Practical evidence |
|---|---|---|
| 65/88 · 07/16 | [06 — Pickle, Marshal and Shelve Risks](SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md). 07.04, 15.01 and trust-boundary awareness. | Use only self-generated trusted samples for serialization demos; reject forbidden external formats and justify a validated JSON schema. |
| 66/88 · 08/16 | [07 — Base64, Zlib, Gzip and Stream Compression](SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md). 15.01/06 and 14.09. | Verify Base64 length and round trips; enforce compressed and expanded budgets; reject incomplete or corrupted streams. |
| 67/88 · 09/16 | [10 — Untrusted Archives and Decompression Resource Limits](SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md). 15.07, 14.09, 07.12 and security prerequisites. | Use restricted local synthetic fixtures; reject unsafe names/types/duplicates, enforce member and aggregate limits, verify private staging cleanup. |

### SC04 — Memory-Mapped and Large Binary Files

Compare mapping with buffered access on stable controlled files without unsupported performance claims.

| Schedule (category / module) | Lesson and prerequisite | Practical evidence |
|---|---|---|
| 68/88 · 10/16 | [08 — Mmap and Large Binary Files](SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md). 15.01/02, 06.05 and OS virtual memory. | Validate an aligned read-only window, compare results with buffered reads, release mapping and views; explain residency and portability limitations. |

### Projects and module-level documents

| Schedule (category / module) | File | Purpose and availability |
|---|---|---|
| 69/88 · 11/16 | [01-unicode-and-binary-record-parser.md](Projects/01-unicode-and-binary-record-parser.md) | Integrated project requirements, guided single-frame code, independent extensions, test matrices and acceptance gates. Generated provisional specification. |
| 70/88 · 12/16 | [Projects/README.md](Projects/README.md) | Project orientation, setup, entry points, deliverables, testing and progress. Generated provisional index; read before implementing. |
| 71/88 · 13/16 | `README.md` (this page) | Module overview, prerequisites, navigation, safety and progress. |
| 72/88 · 14/16 | [completion-gate.md](completion-gate.md) | Forthcoming: evidence-based competency verification and remediation; actual stage policy takes precedence. |
| 73/88 · 15/16 | [practice-questions.md](practice-questions.md) | Forthcoming: retrieval practice, coding modifications and delayed review. |
| 74/88 · 16/16 | [roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md](roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md) | Forthcoming: detailed prerequisite-aware study plan. Use the attached category roadmap until available. |

Documentation production order is distinct from study order. Read this page and the local roadmap (when available) first, then the lessons, project, practice and completion gate. Keep advanced branches conditional on prerequisites. The three forthcoming documents are planned link targets, not currently delivered files.

## 5. Environment, dependencies and working practices

Use a maintained CPython 3.13 installation, terminal, editor and a private writable working directory. No third-party package, GPU, notebook kernel, cloud service, paid API or external dataset is necessary. The controlled reference examples were reviewed using CPython 3.13.5 on Linux x86-64; do not treat that historical test environment as the only supported platform or assume Windows/macOS execution was tested. Record your actual interpreter, operating system and relevant runtime versions.

Run these read-only environment checks (the commands assume `python` selects your interpreter; adapt to your installed launcher):

```sh
python --version
python -c "import sys,platform,unicodedata,zlib; print(sys.implementation.name,platform.system(),platform.machine()); print(unicodedata.unidata_version,zlib.ZLIB_RUNTIME_VERSION)"
```

| Area | Built-ins / standard library | Notes |
|---|---|---|
| Binary | `bytes`, `bytearray`, `memoryview`, `struct`, `io` | Explicit formats, bounds and lifetimes |
| Unicode and strings | `str`, `unicodedata`, `codecs`, `re`, `difflib`, `textwrap`, `string` | Explicit encodings and field policy |
| Serialization | `pickle`, `marshal`, `shelve`, `json`, `dbm` | Trusted examples only for Python-specific formats; backend/version differences |
| Encoding and compression | `base64`, `binascii`, `zlib`, `gzip` | Bound expanded bytes; no authenticity claim from checksum |
| Archive safety | `zipfile`, `tarfile`, `tempfile`, `pathlib`, `time` | Restricted synthetic fixtures; distinguish cooperative deadline from enforced timeout |
| Mapping | `mmap`, `os`, `struct`, `io` | Platform-dependent support and offsets; mandatory buffered baseline |
| Test and evidence | `unittest`, `dataclasses`, `tempfile`, `platform`, `sys` | Actual results, ownership, test discovery and independent review |

No `pip install` is needed. Keep each practice program and test in a learner-owned scratch workspace, not in the canonical documentation folders. Use the file-specific instructions for naming and execution; the integrated project has its own proposed workspace in its README.

## 6. How to learn and practice

For every lesson, first explain the mechanism in your own words and predict the output before running any code. Retype the demonstration, compare actual results against the expected output, then change one controlled condition. Implement at least one independent example, run a meaningful negative test, explain the observed failure and repair it. Complete the exercises and mini-project in each lesson according to its own instructions. Preserve original tests and record the actual test count, environment and results. Revisit a prerequisite when a failure is conceptual rather than syntactic.

Use the supplied tests as a baseline, not as a substitute for your own tests. Run both normal and optimized mode where the lesson provides a suite; validation must not disappear when assertions are optimized out. A zero-test discovery run is not evidence. From the learner workspace containing the appropriate test files, use the lesson-specific commands; the integrated project uses:

```sh
python -m unittest discover -v
python -O -m unittest discover -v
```

Do the first independent attempt without AI. If AI assistance is subsequently used, document the change, inspect the diff, preserve tests, explain the code independently and rerun negative cases. Do not accept a generated solution you cannot debug. For review practice, answer before opening answer cues; retry after one day and one week, record errors and remediation. Advance on demonstrated competence rather than elapsed study hours.

## 7. Integrated project — Unicode and Binary Record Parser

Read the [project index](Projects/README.md), then follow the [project specification](Projects/01-unicode-and-binary-record-parser.md). Build a small format-aware parser; the project is not a deployed ingestion service or a prebuilt repository.

The authoritative wire contract is the specification. Summary: exact tag `Q1`, unsigned 16-bit big-endian payload length L, L UTF-8 bytes (0–64), header 4 bytes, maximum frame 68 bytes. Empty payload is valid; empty source is invalid. Strict UTF-8 and frame-level finalization are required; preserve the original bytes and text, derive NFC separately for the designated field. The example `5131000365cc81` is seven bytes: `51 31 00 03` followed by `65 cc 81` (three bytes, e + combining acute). NFC is `é`; the original byte length remains three. Do not substitute the BR or MR01 teaching formats for Q1.

| Project milestone | Required work |
|---|---|
| M0 | Prerequisite assessment, environment and wire layout |
| M1 | Guided single-frame parser; preserve the 14 guided test methods |
| M2 | Independent bounded multi-frame parser, no partial batch return |
| M3 | Independent bounded single-member gzip integration; verify before parsing |
| M4 | Read-only mapping comparison on a nonempty stable fixture where supported; buffered evidence mandatory |
| M5 | Tests, independent debugging, detected mutations, restoration and review |

Project limits are educational, not production quotas: read chunk 1–16 bytes (default 4); 8 records; 544 accepted binary bytes per batch; 256 normalized UTF-8 bytes per record, 2,048 aggregate; 128 compressed bytes, 68 expanded bytes for one Q1 frame. At the batch limit the specification permits a one-byte EOF/rejection probe, not an additional accepted record. The mapping comparison is capped at 68 bytes. Follow the specification for exact rejection categories, offsets, stage ownership, G0–G6 acceptance and the M2/C test matrices. No archive extraction is required in the project. Regex and diagnostic diff exercises are optional extensions, not core grammar or acceptance checks.

Deliver implementation and tests in your own repository, fixture manifest, wire-format table, error policy, environment and evidence log. Record real cleanup on success and failure. Independent M2/M3 implementation, unseen cases and no-AI repair are mandatory for the corresponding project gates. A reviewed project specification does not establish project acceptance.

## 8. Safety and engineering boundaries

- Use tiny, self-generated fixtures in a private directory or memory. Never load unknown serialized objects, model files or external archives. Do not execute real decompression bombs, destructive path tests, or concurrent truncation experiments.
- Validate format, sizes, offsets, member types and actual expanded output. A checksum or a claimed size is not proof of trustworthiness. No automatic fallback to unsafe loaders.
- Preserve original data when a derived representation is needed. Strict decoding and normalization are different operations; neither is authorization or sanitization. Bound pattern and input sizes; no arbitrary untrusted regex execution.
- Keep file/stream/mapping ownership explicit; release views before closing exporters; close resources on success and exceptions. Stage results privately until validation completes. Only map stable authorized files; a size check does not protect against concurrent changes.
- Enforce the limit appropriate to each lesson; do not apply a toy limit as a universal production recommendation. Cooperative time checks cannot interrupt a blocked native operation. Production deployment additionally needs isolation, hard timeouts, resource quotas and representative testing.
- Never include private text, credentials or production logs in fixtures or evidence. Review commands and AI-generated changes before executing; no weakened tests or fabricated evidence.
- Do not promise zero copying, low RSS or speed improvements without measuring the relevant workload, environment and method. Mapping size is not resident memory usage.

## 9. Assessment, completion and progress

Use the forthcoming [completion gate](completion-gate.md) for detailed module-level assessment once delivered. Until then, the category roadmap's proposed gate and project specification govern the following checkpoints; they are not a new approved stage policy. For every required lesson, provide an independently written example, mechanism explanation and observed negative test. Record environment, fixture inputs, expected/actual results, test logs, resource bounds, cleanup and remediation. Run the project tests and inspect acceptance evidence. A failed critical requirement cannot be averaged away. Apply approved shared evidence and code review templates when available.

Module exit checks: hand-derive Q1 known-answer bytes; reconstruct split UTF-8 identically; reject wrong headers, oversized declarations, truncation and malformed UTF-8; show NFC original preservation; enforce actual expanded-output limits before publication; prohibit untrusted pickle loading; compare stable read-only mapped and buffered outputs where supported. Verify no secrets or uncontrolled resource consumption. If a check fails, reproduce the smallest case, identify the lesson/prerequisite, repair it, rerun the failed and regression cases, and explain the fix without AI. A self-review is not independent peer approval.

### Learner evidence tracker

| Area | Evidence location / revision | Initial status |
|---|---|---|
| Prerequisite diagnostic and environment | Pending | Not assessed |
| SC01 (2 lessons) | Pending | Not assessed |
| SC02 (4 lessons) | Pending | Not assessed |
| SC03 (3 lessons) | Pending | Not assessed |
| SC04 (1 lesson) | Pending | Not assessed |
| Project G0–G6 | Pending | Independent implementation and assessment pending |
| Practice and delayed review | Pending | Not assessed |
| Module completion gate | Pending | Forthcoming document; mastery not assessed |
| Independent reviewer decision and remediation | Pending | Not assessed |

Use `not started`, `in progress`, `blocked`, or `passed with observed evidence`. Record dates and revision identifiers. Before claiming completion, verify every listed lesson link resolves in your canonical folder, record evidence for every required activity, and resolve critical blockers. Formal documentation freeze is separate from learner mastery. At this scheduled position, 13 of 16 documents have been generated provisionally (ten lessons, two project documents, this README); the three remaining module-level files are pending. Earlier governance verification and formal freeze remain unresolved.

## 10. Downstream curriculum relationships

The module builds the foundation for later streaming log and network ingestion workflows, real data formats and model/artifact readers. Module 17 handles deeper security; Module 21 handles memory and performance profiling. The subsequent category module 25 — Data Visualization and Notebook Workflows — focuses on reliable analytical presentation and reproducible notebook execution; carry forward input-validation and evidence habits rather than treating formatted data as inherently correct. Later data engineering covers real columnar formats; NLP and inference pipelines apply explicit text policies and streaming boundaries. These are relationships, not additional required topics in this module.

After this page, the scheduled documentation work is `completion-gate.md` (72/88, 14/16), then `practice-questions.md` and the module roadmap. Do not skip independent practice or mark any learner competency complete merely because the documentation exists.
