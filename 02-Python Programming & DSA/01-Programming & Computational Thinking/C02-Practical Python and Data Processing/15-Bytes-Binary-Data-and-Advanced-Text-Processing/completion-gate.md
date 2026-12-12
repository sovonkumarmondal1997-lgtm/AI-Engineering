# Module 15 — Completion Gate: Bytes, Binary Data and Advanced Text Processing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Canonical file:** `completion-gate.md` (module root)  
**Scheduled position:** 72/88 in C02; 14/16 in Module 15  
**Baseline:** Python 3.13, standard library only; actual environment must be recorded.  
**Status:** Proposed module competency gate. Approved stage policy and shared assessment/evidence templates take precedence when available. Learner competence is not yet assessed.

## 1. Purpose and exit competencies

Use this document after studying the ten technical lessons and implementing the [integrated project](Projects/01-unicode-and-binary-record-parser.md). It is a verification framework, not another theoretical lesson, answer bank, completed test report or certificate. The goal is correct, bounded text/binary processing: parse explicit wire formats, preserve original information, choose field-specific normalization, handle streaming boundaries, reject unsafe data and reason about memory and resource ownership. The module's 22–34-hour workload is an estimate including project practice; extra remediation time is determined by evidence, not a deadline.

At exit, independently demonstrate the ability to:

- Explain byte representations, copying, views, endian layouts, offsets, alignment and size calculations; implement portable validation before reading declared payloads.
- Distinguish encoded bytes, code points, code units and grapheme clusters; select an explicit Unicode policy; preserve original data and test intentional distinctions.
- Construct bounded regular expressions and textual comparison/reporting workflows without silently changing originals or treating similarity as equivalence.
- Reconstruct UTF-8 across arbitrary read boundaries; distinguish short reads from EOF and finalize a decoder at the appropriate logical boundary.
- Identify unsafe deserialization paths, choose a schema-based alternative, distinguish encoding/compression/integrity/authentication, and enforce actual expanded-output budgets.
- Recognize archive path/type/metadata risks; demonstrate restricted, authorized staging and cleanup. Explain why application deadlines are not hard timeouts.
- Explain file-backed virtual memory versus resident physical memory, map only stable authorized fixtures and compare with a buffered baseline without unsupported speed claims.
- Build, test, debug and defend a bounded Q1 parser, including independent multi-frame and gzip integration, and produce reproducible evidence.

Start with the [module README](README.md). The [project README](Projects/README.md) gives setup and navigation. Use the forthcoming `practice-questions.md` for retrieval practice when it is available; the forthcoming `roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md` will be the local study plan. Their absence does not imply any learner requirement has passed. The attached category roadmap defines this proposed gate; do not invent a stage-level pass policy.

## 2. Assessment entry conditions (A0)

Before an assessment session, verify the following. A missing prerequisite means stop the affected practical task, revise the dependency and retry. Security awareness is required *before* hostile-input exercises, even if the deeper module is scheduled later. Do not use real hostile artifacts in this assessment.

| Dependency | Diagnostic evidence required |
|---|---|
| C01 strings, lists, loops, functions and Boolean matching | Write a small function, explain branch conditions and trace a loop without help. |
| Module 06 exceptions, validation and resource management | Distinguish syntax, runtime and logic errors; read a traceback; show explicit exception-based rejection and `with` cleanup. |
| Module 07 text files, structured data and CLI programs | Explain binary/text modes, explicit encoding, JSON validation and bounded file reads; revisit 07.04, 07.05, 07.10, 07.12 as applicable. |
| Module 14 standard library file/resource helpers | Create an authorized temporary fixture; explain resource ownership and archive helper limitations, including 14.09. |
| Computer Fundamentals | Derive hexadecimal/decimal byte values and unsigned ranges, explain byte order, storage, virtual versus physical memory. |
| Module 12 iterators/context managers and Module 17 security awareness | Explain end-of-iteration versus EOF, cleanup on failure, untrusted boundaries and least privilege. Revisit before practical exercises requiring those concepts. |
| Environment and permission | Record Python implementation/version, OS/architecture, Unicode DB, zlib runtime and mapping support; use only synthetic fixtures in a private scratch workspace. |

From the learner's authorized environment (use its Python executable; no third-party packages are required):

```sh
python --version
python -c "import sys, platform, unicodedata, zlib; print(sys.implementation.name, platform.system(), platform.machine()); print(unicodedata.unidata_version, zlib.ZLIB_RUNTIME_VERSION)"
```

Record actual output. Do not write the author's verification environment as your own. A platform without mapping support requires the documented G4 exception and buffered evidence, not a fabricated mapping result. If the approved shared templates are unavailable, record that dependency; the working evidence packet below is not a replacement approved by the stage owner.

## 3. Assessment conditions and decision rules

### 3.1 Evidence before scores

Use these status values for each checkpoint: `not started`, `in progress`, `blocked`, `passed with observed evidence`. Record a failed attempt and its actual result; mark `in progress` during repair or `blocked` if a necessary dependency or verification is unavailable. Do not mark a failed attempt as passed. A checklist entry, claim of understanding, copied solution or green screenshot without inputs/commands and test count does not suffice.

For each lesson, the minimum evidence is (1) a correct mechanism explanation in your own words, (2) an independently written executable example and controlled variation, (3) an actually observed negative test with a justified oracle and (4) completion of the lesson's own required exercises, mini-project and mastery checks. Use a new scratch script rather than changing the curriculum files. Pass the associated lesson only when every required element meets its documented criteria; the checks below supplement, not waive, those criteria.

| Checkpoint | Mandatory decision rule |
|---|---|
| A0 entry readiness | All applicable prerequisite demonstrations, authorized environment and safety checks supported by evidence. |
| T01, T02, T03, T04, T05, T09, T06, T07, T10, T08 | Every required lesson checkpoint passes independently, including explanation, implementation and negative test. |
| P project | G0–G6 meet the original project specification, including independent work and applicable platform exception. |
| V module exit verification | All six integrated checks in §6 plus resource and evidence integrity checks pass. |
| R independent review | Reviewer examines actual code/test logs, held-back cases and no-AI repair; unresolved blockers recorded. |

There is no compensating numerical grade. Report counts of observed passed checkpoints for diagnosis, not a weighted average or an invented percentage threshold. One unresolved required or critical check blocks a module pass. Optional enhancements never compensate. Where approved stage policy introduces stricter checks, apply them; if unavailable, the local result is provisional and formal progression approval remains pending. A learner may continue remediation and practice without a formal pass.

### 3.2 Independence and assessment sequence

1. Predict outcomes and derive byte/offset calculations before running code. First independent attempt is without AI, autocomplete that generates solutions, or copying the reference. Documentation of syntax may be consulted after the closed-reference attempt; record what you consulted.
2. Run your independent examples and existing tests. Write additional tests with independently derived expectations rather than the same implementation generating both input and expected result.
3. Complete M2/M3 independently. The guided M1 code and platform-conditional mapping comparison are resources, not proof of skill. Keep original tests unchanged; supplement rather than replace them.
4. Review failures, repair the smallest defect and rerun failed plus regression tests. Introduce at least two bounded mutations in a disposable copy as required by G5, demonstrate failures in unchanged tests, restore and rerun. Never disable validation in the real learner branch.
5. Explain the mechanism and change a requirement or repair a defect without AI. Obtain reviewer-held fixtures only after the tests are written. Disclose later AI use, inspect the diff and prove any generated code can be independently defended and modified.
6. Record a delayed retrieval/repair check after one day and after one week, using the practice file when available. This is revision guidance; do not invent a timing requirement that supersedes the stage policy. Record actual dates and unresolved gaps.

## 4. Ten technical lesson competency checks

Use the original subcategory sequence; topic numbers 09 and 10 intentionally occur before later scheduled subcategories. The following tasks are compact assessment prompts, not complete solutions. Expected conditions are supplied for verification; actual results must be recorded separately. Use only small controlled fixtures, all locally generated. Never create real resource-exhaustion workloads or destructive filesystem paths.

### T01 — Bytes, bytearray and memoryview

Lesson: [01-bytes-bytearray-and-memoryview.md](SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md).

**Explain:** integer indexing of bytes, slicing/copy versus shared storage, mutability, read-only versus immutable snapshot, buffer contiguity and export lifetime. Explain why a live view can prevent resizing.

**Perform independently:** using a five-byte synthetic `bytearray`, edit exactly two specified bytes through a bounded view. Save a snapshot before mutation; verify the snapshot does not change and the shared view observes the edit. Demonstrate release of all child views before resizing and closing any exporter. Use a fixed-size buffer with `readinto` on a tiny local fixture and account for short reads.

**Negative test and oracle:** try an out-of-range edit through your validated API; prove rejection without any mutation. In a separate controlled demo, attempt to resize the bytearray while a view is live; CPython raises `BufferError` when resizing is prohibited. Release views and verify resizing succeeds. Do not force-close an exporter with outstanding views.

**Pass evidence:** before/after hex, copy/view comparison, requested and actual bytes, rejection trace, cleanup observation and explanation. Claims about zero copy require measurement and a lifetime contract, not just the use of memoryview.

### T02 — Struct and binary file formats

Lesson: [02-struct-and-binary-file-formats.md](SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md).

**Explain:** signed versus unsigned fixed-width fields, endianness, native alignment and explicit standard layout; distinguish format string from schema. Calculate `>HH` layout and range by hand; explain why the layout `@` is not a portable interchange contract.

**Perform independently:** derive expected hex for two unsigned 16-bit values 1 and 258 in network order; pack, inspect and unpack using `struct`. Use `calcsize` and offsets to read a tiny explicit header. Demonstrate a length guard before payload reads with a recording reader. Preserve the lesson's BR example as a separate teaching format; use Q1 only in the integrated project.

**Negative test and oracle:** reject incomplete header and declaration above the chosen payload maximum before accessing payload. Also show `struct` rejecting a value outside the chosen unsigned range. For the two-field example, the header is four bytes and the expected hex is `00010102`.

**Pass evidence:** paper field/offset table, exact round trip, observed exception or documented format error, read trace establishing that the oversized case did not cause a payload read.

### T03 — Unicode normalization and text pitfalls

Lesson: [03-unicode-normalization-and-text-pitfalls.md](SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md).

**Explain:** code points, encoded bytes, UTF-16 code units, combining marks and grapheme-cluster awareness; canonical versus compatibility equivalence, NFC/NFD/NFKC/NFKD, lower versus casefold, confusables and field-level information preservation.

**Perform independently:** compare composed `é` and `e\u0301`; record byte lengths, code points, NFC equality and originals. Include a Bengali word, an emoji, fullwidth `Ａ` and ordinary `A` in your comparison set. Apply NFC to a designated derived field; compare NFKC separately and explain why it is not the Q1 identity policy. Show `Straße` and `STRASSE` under case folding without overwriting originals.

**Negative test and oracle:** deliberately test that NFC leaves `Ａ` distinct from `A`, and that an invalid UTF-8 sequence is rejected under strict decoding. Exercise your lesson search-key size policy using its specified limits. Do not infer security, authenticity or language from normalized equality.

**Pass evidence:** table of original code points and encoded bytes, derived fields, expected/actual equivalence and intentional distinction, limit rejection and original preservation. Do not equate `len(str)` with grapheme count.

### T04 — Advanced regular expressions

Lesson: [04-advanced-regular-expressions.md](SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md).

**Explain:** raw strings, compiled patterns, captures, noncapturing groups, named groups, alternation, backreferences, anchors, flags, lookaround, greedy/lazy/possessive quantifiers, atomic groups and backtracking. Explain why input length limits and grammar design matter; Python `re` has no general per-match timeout argument.

**Perform independently:** build a bounded ASCII identifier parser for the assessment grammar `ID=<two uppercase ASCII letters><three ASCII digits>`, with a named group for the code. Limit input to eight ASCII bytes before matching and use `fullmatch`. Keep this grammar separate from the lesson's synthetic log grammar, which must still be completed. Demonstrate `re.escape` for a literal fragment. Explain why semantic constraints need explicit validation beyond syntax.

**Negative test and oracle:** accept `ID=AB123`; reject missing digits, an extra newline, extra suffix, non-ASCII digits and oversized input. Verify rejection even in optimized mode. Do not benchmark catastrophic patterns on large input.

**Pass evidence:** documented grammar, extracted field, boundary cases, negative results, explanation of Unicode/ASCII decisions and test detecting a deliberately weakened full-record check. Preserve the lesson-local requirement: independently solve Exercises 1–4 and one of 5–6, complete the mini-project and pass the holdout checks.

### T05 — Difflib, textwrap and string utilities

Lesson: [05-difflib-textwrap-and-string-utilities.md](SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md).

**Explain:** sequence matching heuristic versus semantic similarity, matching blocks and ratio, unified diff, line-ending/whitespace changes, wrapping versus display width, strip versus exact prefix removal and Template substitution versus escaping.

**Perform independently:** compare two tiny configuration snapshots using `difflib` and retain exact originals; separately report a normalization-aware comparison. Format a short diagnostic using `textwrap` and `string.Template`. For simple sequences `ab` and `ac`, derive the similarity ratio using 2M/(len(a)+len(b)), where M is the matched length. Expected ratio: 0.5; do not generalize to semantic similarity or symmetric ranking in all cases.

**Negative test and oracle:** an NFC-equivalent but byte-distinct pair must remain visible in the raw comparison; missing required template substitution must fail rather than being silently reported complete. Verify the lesson's input/report limits using small fixtures. Preserve raw line endings and final-newline differences under the lesson contract.

**Pass evidence:** raw diff, separate derived comparison, report and template rejection, input/output budget record and explanation of lossy transformations.

### T09 — Text-binary boundaries and stream decoding

Lesson: [09-text-binary-boundaries-and-stream-decoding.md](SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md).

**Explain:** encoding/decoding boundary, partial sequences, short read versus EOF, `codecs` incremental state, `final=True`, strict versus replacement policies, buffered text I/O and logical record boundaries. Explain why arbitrary binary input is not text, and why normalization on arbitrary chunks can be incorrect.

**Perform independently:** reconstruct the ten-byte UTF-8 fixture `Aéক🙂` from every two-way split including empty endpoint chunks and from one-byte reads. A fresh strict decoder is used for each complete logical sequence; finalize exactly once at its end. Predict the behavior of independent decoding of `c3` and `a9`, then compare incremental decoding. Implement the lesson's bounded reader with separate byte and code-point budgets and no partial result on failure.

**Negative test and oracle:** a lone `c3` may be buffered on a nonfinal call but must be rejected at finalization; reject malformed continuation and excessive input before result publication. A short nonempty read must not terminate the stream.

**Pass evidence:** byte/chunk trace, expected and actual text, EOF/finalization test, read and output limits, cleanup and explanation of borrowed versus owned stream. Preserve Topic 09’s proposed lesson-local threshold of at least 12 of 15 retrieval questions answered correctly in your own words, all independent exercise contracts and all critical checks; the quiz cannot compensate for missing finalization or another critical defect.

### T06 — Pickle, marshal and shelve risks

Lesson: [06-pickle-marshal-and-shelve-risks.md](SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md).

**Explain:** Python object graphs, pickle protocol/version limitations, marshal interpreter dependence, shelve backend and writeback/ownership behavior, reconstruction trust boundary, provenance and checksum limitations. Loading untrusted pickle can execute code; untrusted marshal and shelf inputs are also not safe. Do not execute a malicious payload to prove this.

**Perform independently:** round-trip a small self-generated trusted dictionary using pickle and compare with JSON; use a trusted marshal example restricted to supported data and a temporary shelf, close and reopen it. State which types/identity features JSON does not preserve. Implement a bounded external-data admission path using a documented JSON schema, not a fallback unsafe loader.

**Negative test and oracle:** pass only a harmless placeholder for an external format and verify the policy rejects it before dispatch to any unsafe loader. Test duplicate JSON keys, invalid field type and byte-budget violations using the lesson contract. Inspect imports and entry points; no unknown model or serialized artifact may be loaded.

**Pass evidence:** trusted provenance record, controlled round trips, shelf cleanup, external format rejection, schema error categories and reasoned safer format choice. A hash supplied from the same untrusted location is not provenance.

### T07 — Base64, zlib, gzip and stream compression

Lesson: [07-base64-zlib-gzip-and-stream-compression.md](SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md).

**Explain:** reversible binary-to-text encoding, padding and canonical-policy checks, lossless compression, format wrappers, checksum versus authentication, compression ratio and overhead, incremental compressor/decompressor state and EOF validation.

**Perform independently:** calculate Base64 length 4×ceil(n/3) for lengths 0, 1, 2, 3, 4 and 64; confirm with `base64.b64encode`, strict `b64decode` and a small gzip/zlib round trip. Use bounded incremental decompression with separate input/output limits, a positive per-call output allowance, EOF/checksum validation and a single-member policy; stage before publication. Count actual produced bytes, not just metadata. Reuse the lesson decoder where allowed, explain its logic and independently integrate it in the project.

**Negative test and oracle:** malformed Base64, truncated stream, corrupted checksum, trailing/concatenated member and a synthetic 65-byte expanded output under a 64-byte limit must be rejected under the lesson policy. Do not create a large expansion fixture. Show a stage closes on failure. Do not call a zero `max_length` thinking it means no output; in zlib decompression it means no limit.

**Pass evidence:** independent numerical table, actual round trips, observed rejection categories, compressed/expanded counts, stage lifecycle and explanation that checksums are not authentication.

### T10 — Untrusted archives and decompression resource limits

Lesson: [10-untrusted-archives-and-decompression-resource-limits.md](SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md).

**Explain:** archive metadata versus actual output, path containment, traversal, links and special files, duplicates, nested archives, member count and individual/aggregate limits, extraction filters and their version limitations, cleanup and cooperative versus hard deadlines.

**Perform independently:** create tiny ZIP and uncompressed TAR fixtures containing authorized flat regular `.txt` members. Use the lesson's restricted admission/staging contract (not unrestricted extraction). Verify input size, names, types, duplicate policy, member counts, declared size, actual output and aggregate counters; stage privately and prove cleanup on success and injected failure. Choose a smaller limit for tests only where the API permits it; never loosen the canonical lesson limits just to pass.

**Negative test and oracle:** test unsafe name strings and link/special-file metadata without writing any unsafe path or creating a physical link; reject a duplicate, a synthetic over-budget member and an unsupported format. Simulate a deadline using a controlled clock or read failure; show that it is cooperative, not an interrupt of a blocked native call. Verify no partial output is published.

**Pass evidence:** fixture manifest, accepted/rejected metadata, actual bytes and member counts, cleanup observation after staged partial failure and clear limitations. No real decompression bombs, downloaded unknown archives or uncontrolled recursive extraction.

### T08 — Memory-mapped and large binary files

Lesson: [08-mmap-and-large-binary-files.md](SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md).

**Explain:** virtual address range, resident pages, page faults, locality, read/write/copy-on-write access modes, alignment and offset restrictions, lifetime of exported buffers, stable-file assumption and concurrent truncation danger. Mapping is not a hard memory quota or guaranteed speedup.

**Perform independently:** create a nonempty stable local fixture, compare bounded buffered reads against read-only `mmap` slices and record the equal outputs. Derive a nonzero aligned offset from `mmap.ALLOCATIONGRANULARITY` and demonstrate the window calculation on paper. For actual mapping, use a tiny suitable fixture within the lesson's limits; if the required alignment makes the fixture unsuitable, document the limitation and test an in-range window. Release views, close mapping, close file and remove fixture in that order. Show the lesson's MR01 reader with independent expected records.

**Negative test and oracle:** reject empty file according to the chosen lesson policy, out-of-range or malformed record, and invalid access request. Do not induce a concurrent-truncation crash. Where `mmap` is unavailable, record the observed limitation, show buffered equivalent and defend the alignment/lifetime reasoning; G4 retains its specified documented exception. This exception does not automatically pass missing T08 mapping demonstrations; record any applicable lesson-level checks that cannot be verified as blocked until reviewed under actual stage policy.

**Pass evidence:** window arithmetic, actual platform/granularity, mapped/buffered equality where supported, observed cleanup or documented exception, bounded request and accurate resource reasoning. Timing evidence is optional, and must identify workload/environment/method if offered.

## 5. Integrated project acceptance (P)

Read the [full project specification](Projects/01-unicode-and-binary-record-parser.md) and [project index](Projects/README.md). These control the project; the following summary does not change F01–F08, N01–N06, M0–M5, G0–G6, M2-01 through M2-14, or C01 through C12. Preserve the independent implementation boundaries. Do not submit the reviewer's or assistant's code as your independent solution.

### 5.1 Contract lock

Q1 uses tag `51 31`, two-byte unsigned big-endian payload length, and exactly that many UTF-8 bytes. Header four bytes; payload 0–64; frame 4–68. No padding, separate version byte or checksum in Q1. Empty payload is valid; empty source is invalid. Retain `offset`, `raw`, `text`, `normalized`. Strict UTF-8 with fresh decoder and finalization per frame; NFC only on designated field, no stripping/BOM removal or compatibility/case transformation. Use actual bytes for offsets. Reject extra data in single-frame mode; do not return a valid prefix from a failed batch. Follow original error categories and frame-start offsets; operational `OSError` propagates and configuration errors occur before reads.

| Project resource | Limit |
|---|---:|
| Payload | 64 bytes |
| Frame | 68 bytes |
| Read chunk | 1–16 bytes, default 4 (header request at most 4) |
| NFC UTF-8 output | 256 bytes per frame |
| Multi-frame batch | 8 records, 544 accepted wire bytes |
| Aggregate NFC UTF-8 output | 2,048 bytes |
| Compressed input | 128 bytes |
| Expanded gzip output | 68 bytes, exactly one Q1 frame |
| Mapping comparison | 68 bytes, nonempty stable fixture |

A one-byte EOF/rejection probe at an exact boundary is permitted by the original contract; it is an observed byte, not accepted input. Count headers and payload; reject ninth frame even if empty. Validate declared length before payload read; validate actual output before publication. The NFC cap is a required explicit guard, not a claim that permitted real Unicode inputs reach it. If no permitted fixture exceeding the cap is found, document that limitation; use an isolated controlled boundary test of the guard if feasible without mocking away real decoding in the acceptance suite. Do not invent a natural overflow result or relax the wire grammar to fabricate one.

### 5.2 Project gate matrix — unchanged requirements

| Gate | Required evidence | Initial status |
|---|---|---|
| G0 Prerequisites | Diagnostic explanations, version and fixture setup recorded. | not started |
| G1 Single frame | All 14 guided test methods unchanged and passing; independent known-answer and truncation checks. | not started |
| G2 Multi-frame | Independent implementation, M2-01–M2-14 plus two novel tests; observed read limits/offsets; no accepted prefix on failure. | not started |
| G3 Compression | Independent adapter, C01–C12, actual budgets, EOF/checksum/trailing policy and real stage cleanup. | not started |
| G4 Mapping | Buffered equality and cleanup on supported platform, otherwise explicit documented exception with buffered baseline. | not started |
| G5 Engineering review | Normal and optimized test runs, two detected mutations, restoration/regression, trust-boundary review and resource ownership. | not started |
| G6 Mastery | No-AI implementation/repair and explanation; at least three unseen fixture cases specified in project §12.1 pass. | not started |

F01–F04 are demonstrated principally by G1 and G6, F05 by G2, F06 by G3, F07 by G1–G5 cleanup evidence, F08 by G4; N01–N06 require code review, actual negative tests, reproducibility and independent defense (G5/G6). Use the precise requirements in project §2.5 when reviewing. An applicable missing gate remains blocked or unassessed. Mapping support exception does not waive buffered proof, safety or conceptual explanation. Regex and diff diagnostics are optional project extensions; T04 and T05 lesson mastery is still mandatory.

### 5.3 Test and execution procedure

From the learner project workspace (not the curriculum documentation directory), after implementing the documented scripts/tests:

```sh
python q1_single.py
python -m unittest discover -v
python -O -m unittest discover -v
python mapping_compare.py
```

Run the mapping command where supported; otherwise record the platform limitation and buffered evidence. The integrated suite should include the 14 guided methods plus independent tests; 14 alone is not full integration evidence. Record actual counts, exit status, stdout/stderr as appropriate, expected vs observed outcomes, failures and skipped test reasons; verify discovery is not zero. `-O` removes normal `assert` statements, so validation must use explicit exceptions and `unittest` checks must remain meaningful. A green run is necessary but not sufficient: inspect the tests for weakened assertions, removed cases and excessive mocks. Use real temporary stages for cleanup; narrowly scoped spies may observe real objects, but must not replace decompression, decoding or validation. Do not treat every exception as equivalent: verify category, frame offset and read trace; do not turn operational failures into success.

## 6. Integrated module exit verification (V)

Perform these six compact checks without copying a complete solution. They are the roadmap's module-specific exit conditions, supplemented by explicit expected observations. These public oracles are not unseen assessment fixtures.

| ID | Test condition | Required observation |
|---|---|---|
| V01 | Known-answer Q1 frame `5131000365cc81` | Header declares 3 bytes, complete frame 7 bytes, raw `65cc81`, original `e\u0301`, NFC `é` encoded `c3a9`; original header and raw payload unchanged. |
| V02 | Wrong magic `52310000`, length 65 `51310041`, truncated frame `5131000365cc`, malformed UTF-8 `51310001c3` | `bad_magic`, `length_limit`, `short_payload`, `invalid_utf8` respectively; all at frame start 0. No payload read for excessive declaration, no accepted result for any failure. |
| V03 | Split valid UTF-8, including inside two-, three- and four-byte sequences; one-byte and short nonempty reads | Same reconstructed text as whole strict decode; incomplete final sequence rejected, no state carried across Q1 frames. |
| V04 | Eight full-size Q1 frames and one extra byte | 544 accepted-wire-byte boundary; at most 545 observed bytes; `record_limit` at 544, no partial batch output. Check independent offset table. |
| V05 | Gzip of 69 ASCII bytes, using the 68-byte expanded Q1 adapter limit | Output-limit rejection before Q1 parser invocation and publication; actual stage cleanup. Corrupted/truncated/trailing gzip also rejected per C matrix. |
| V06 | External source labeled pickle/marshal/shelve or unknown model artifact | Policy rejects before unsafe loader invocation; no artifact deserialized; explain validated schema-based alternative and provenance. |

Also require the mapping comparison from G4 and T08, actual cleanup during normal and exceptional paths, privacy-safe diagnostics, and bounded use of all resources. Exercise the archive restrictions in T10 even though Q1 project does not extract archives. A failure in any required row blocks V. Do not infer a pass from the printed expected observations.

## 7. Evidence packet and review protocol (R)

Keep your evidence in the learner-owned workspace. Apply approved evidence, test and code review templates when available. Use this local template until then; do not record credentials, real customer data, production logs, unsafe paths or secrets. Reference source revisions, not just filenames. Redact sensitive local paths and escape unsafe text in diagnostics. For synthetic data record exact hex and actual output.

### 7.1 Evidence record (copy one per checkpoint)

| Field | Learner entry |
|---|---|
| Checkpoint ID / lesson / project requirement | Pending |
| Date, learner revision/commit, environment | Pending |
| Preconditions, scope, authorization and resource limits | Pending |
| Fixture construction, independently derived oracle | Pending |
| Command and actual result / test count / exit code | Pending |
| Negative case and expected/actual rejection category | Pending |
| Byte/record counts, offsets and resource lifecycle observations | Pending |
| Mechanism explanation and independent code link | Pending |
| AI use disclosure, reviewed diff, unchanged test evidence | Pending |
| Unresolved limitation or skipped case, remediation owner | Pending |
| Status, reviewer, review date and evidence revision | Pending |

### 7.2 Independent review and held-back assessment

The reviewer first checks the submitted revision, test discovery and evidence integrity. Select at least three previously unseen small fixtures after the learner has committed the tests, following project §12.1: valid multilingual frame, invalid/truncated frame, multi-frame boundary with late failure. The exact bytes remain held back; do not substitute the public fixtures. Reviewer derives expected results independently; all three pass before G6 is passed. In a fresh scratch file the learner writes the project-prescribed bytes-only one-frame function, then adds strict decoding and NFC without AI or reference implementation. Independently change multi-frame aggregate reporting, show no accepted prefix on late failure, and repair an introduced defect without AI. Explain the relevant branch, offset calculation, resource policy and why the test detects the defect. A reviewer may choose additional small variations of lesson checks. Do not use real hostile inputs.

If no independent reviewer is available, record self-review honestly and mark independent approval blocked. A self-review, generated review, or same-answer test oracle is not independent peer approval. Retain prior failing evidence, record the corrected revision and repeat holdout checks with fresh fixtures when previous ones are no longer unseen.

## 8. Learning-gap identification, revision and reassessment

Use the following diagnosis to select the smallest corrective exercise, then rerun the corresponding T, V and project gates that depend on it. A critical issue requires all affected regression tests, not only the happy path. Do not lower a resource limit, change expected rejection categories, remove tests or modify the wire contract solely to obtain a passing report.

| Observed failure | Likely gap to investigate | Targeted revision / reassessment |
|---|---|---|
| Wrong offset or declared length | T01/T02; byte order, fixed widths | Paper byte table; new independent header fixture; rerun G1/G2 and V01/V02/V04. |
| Text differs when chunk size changes | T03/T09; codec state, code points, EOF | Trace bytes one at a time; fresh per-frame decoder; finalization and boundary variants; rerun G1/G2/V03. |
| Original lost or identities merged | T03/T05; canonical versus compatibility policy | Compare preserved raw and derived text including intentional distinctions; rerun T03/T05 and F04. |
| Extra suffix accepted or excessive regex work | T04; whole-record matching and bounded grammar | Simplify pattern and enforce input budget; re-run positive/negative and unchanged mutation tests. |
| Unknown serialization dispatched | T06; trust boundary and schema admission | Remove fallback, add harmless dispatch rejection test; review all loaders; rerun N01/V06. |
| Oversized/truncated compressed data accepted | T07/T10; actual output, EOF, publication | Observe per-call output and totals; small exact/over-limit and late checksum fixture; rerun G3/V05 and cleanup. |
| Partial archive output or unsafe name accepted | T10; staging/ownership and metadata policy | Controlled metadata-only rejection and injected failure after staging; verify no publication and cleanup. |
| Mapping failure or leak | T01/T08; alignment, stability, export lifetime | Derive window offsets and release views; buffered baseline; repeat G4/T08 on supported system. |
| Tests pass after guard removed | G5; weak oracle or lost coverage | Restore code, strengthen independent negative cases, repeat two mutations and regression. |
| Cannot explain or modify generated code | G6; independent programming gap | Return to smaller no-AI implementation and teach-back; fresh unseen assessment. |
| Reproduction or provenance missing | A0/R; evidence gap | Recreate authorized fixture, pin revision and record commands/results; do not fabricate historical evidence. |

Remediation workflow: record observed failure and minimal input; classify syntax/runtime/logic/contract/resource/evidence gap; identify prerequisite and lesson; predict corrected behavior; repair in a learner branch; rerun failed case, related negative tests and regression suite; record actual outputs and reviewer reassessment. Close a blocker only after the evidence supports it. Re-explain without AI. Schedule delayed retrieval and repair practice; retain both failed and successful attempts.

## 9. Mandatory versus optional and progression decision

Mandatory: A0, all ten T checks with their own lesson requirements, project G0–G6 (including documented G4 platform exception when necessary), V01–V06, security/privacy, resource cleanup, test integrity, evidence and independent review. The assessment evaluates practical competence, not completion of reading or copying demonstrations. Formal stage policy and approved shared templates remain authoritative.

Optional: diagnostic regex/diff extensions in Q1, extra multilingual corpora within safe limits, extra timing comparison, read-only mapping comparison on another supported OS, additional format experiments with separately documented schemas. Do not add a Q2 schema to Q1 acceptance, do not turn optional profiling into a claim of production performance. No network, unknown artifacts, unsafe archive extraction or large stress tests are required. Native-memory/CPU quotas, OS worker isolation, hard deadlines and production deployment are outside the educational acceptance contract.

| Checkpoint | Evidence revision / reviewer | Current learner status |
|---|---|---|
| A0 | Pending | not started |
| T01 | Pending | not started |
| T02 | Pending | not started |
| T03 | Pending | not started |
| T04 | Pending | not started |
| T05 | Pending | not started |
| T09 | Pending | not started |
| T06 | Pending | not started |
| T07 | Pending | not started |
| T10 | Pending | not started |
| T08 | Pending | not started |
| P (G0–G6) | Pending | not started |
| V (V01–V06 and cross-cutting checks) | Pending | not started |
| R | Pending | not started |

Record a separate decision for each: learner local competency result, independent project acceptance, formal stage progression authorization, and curriculum-document review/freeze. Initially all learner decisions are unassessed. A reviewed document, reviewer reference test results, a completed local project or elapsed study hours do not establish mastery or formal freeze. If local competencies pass but stage governance is unavailable, record provisional local competence only; formal progression remains blocked. Once approved evidence and reviewer decisions satisfy all required checks and actual stage policy, record the authorized progression decision and move to the next curriculum work as directed. Carry forward safe input validation, explicit representations and reproducibility into Module 25 and later data engineering/ML/AI workflows.

At this document-design position, the next scheduled supporting file is `practice-questions.md` (73/88; 15/16), followed by the local module roadmap. Those are document-generation milestones, not learner progress. The module completion gate must not be declared frozen until the required governance and final review conditions are satisfied.
