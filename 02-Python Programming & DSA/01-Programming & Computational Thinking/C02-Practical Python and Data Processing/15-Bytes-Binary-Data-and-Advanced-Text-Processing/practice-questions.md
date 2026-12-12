# Module 15 — Practice Questions: Bytes, Binary Data and Advanced Text Processing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Canonical file:** `practice-questions.md` (module root)  
**Scheduled position:** 73/88 in C02; 15/16 in Module 15  
**Baseline:** Python 3.13, standard library only. Record your actual environment.  
**Assessment status:** Practice bank; no learner answers or mastery results are recorded.

## 1. Purpose and how to use this bank

This bank revisits all ten technical lessons in the original dependency-aware study order. It is not another lesson, a replacement for the existing exercises, a completed solution set or the formal progression policy. Use the [module README](README.md) for readiness, the [project specification](Projects/01-unicode-and-binary-record-parser.md) and [project README](Projects/README.md) for the unchanged Q1 contract, and the [completion gate](completion-gate.md) for required assessment evidence. The local `roadmap-Bytes-Binary-Data-and-Advanced-Text-Processing.md` is the next scheduled document and is not yet available at this design position.

The 112 questions comprise 100 lesson-specific activities (ten per topic) and 12 integrated activities. The six original roadmap retrieval prompts are explicitly tagged **Retrieval — roadmap**. Every lesson also has other retrieval questions and one code-modification exercise. The order intentionally places Topic 09 before Topic 06 and Topic 08 after Topic 10. Within each lesson, work from foundational recall and simple predictions to independent coding, debugging and engineering review. Some intermediate numerical tasks require a paper calculation before execution.

### 1.1 Practice method

1. Attempt a question from memory without AI, reference solutions or running code; write your own prediction and mechanism explanation. For code-reading tasks assume necessary standard-library imports (`struct`, `re`, etc.) are present, but include them in your scratch script. Python escapes such as `\u0301`, `\n`, and `\xff` are notation in the shown literal, not extra characters in the resulting value.
2. For implementation and modification tasks write your own executable code in a learner-owned scratch workspace. Define exact inputs, outputs, resource limits and failure behavior first. Execute with tiny synthetic fixtures, and record the expected and actual result. For each implementation produce at least one meaningful negative test; do not substitute a successful run for verification.
3. Only after the first independent attempt consult the short answer cues at the end. They are intentionally incomplete: no complete independent coding solutions, unseen assessment fixtures or official pass answers are supplied. Consult the original lesson to remediate. Ask for targeted feedback on your own attempt instead of copying a generated solution.
4. Re-run the failed case after repairing code; retain failing evidence and regression tests. Re-explain the repaired mechanism without AI. For AI-assisted review after the independent attempt, record prompts, code changes and your independent verification; never weaken tests to make a result pass.
5. Retry each selected question after one day and after one week without looking at previous notes or cues. Use a fresh small variation with an independently calculated oracle. Record persistent gaps and revisit prerequisites.

### 1.2 Working conditions and safety

Use only authorized local fixtures (for example `io.BytesIO` or `tempfile.TemporaryDirectory`) and the specific budgets in the exercises. No network access, private/production data, unknown serialized files, malicious archive extraction, real decompression bombs, unsafe paths, physical symbolic links, live concurrent truncation or adversarial regex stress tests are required. Archive threat cases are paper or metadata-only simulations unless explicitly using tiny benign archive fixtures. Trusted serialization exercises may load only bytes produced in the same controlled lab; never attempt to make untrusted pickle, marshal or shelf loading safe. Use explicit exceptions for input checks, not `assert`; assertions in test cases are appropriate. Do not edit the canonical lessons or project documents. Separate malformed input from operational failures; use context managers and document borrowed versus owned resources. Exercise-specific limits are isolated practice decisions, not amendments to the original Q1 specification or to the completion gate.

Record environment with `python --version` and `python -c "import sys,platform,unicodedata,zlib; print(sys.implementation.name, platform.system(), platform.machine()); print(unicodedata.unidata_version, zlib.ZLIB_RUNTIME_VERSION)"`. If mapping is unavailable, use the documented buffered comparison path and report the platform limitation. No extra packages required.

### 1.3 Coverage and checkpoint map

| Topic | Practice IDs | Completion gate |
|---|---|---|
| [01 — Bytes, bytearray and memoryview](SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md) | Q01.01–Q01.10 | T01 |
| [02 — Struct and binary file formats](SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md) | Q02.01–Q02.10 | T02 |
| [03 — Unicode normalization and text pitfalls](SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md) | Q03.01–Q03.10 | T03 |
| [04 — Advanced regular expressions](SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md) | Q04.01–Q04.10 | T04 |
| [05 — Difflib, textwrap and string utilities](SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md) | Q05.01–Q05.10 | T05 |
| [09 — Text-binary boundaries and stream decoding](SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md) | Q09.01–Q09.10 | T09 |
| [06 — Pickle, marshal and shelve risks](SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md) | Q06.01–Q06.10 | T06 |
| [07 — Base64, zlib, gzip and stream compression](SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md) | Q07.01–Q07.10 | T07 |
| [10 — Untrusted archives and decompression resource limits](SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md) | Q10.01–Q10.10 | T10 |
| [08 — Memory-mapped and large binary files](SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md) | Q08.01–Q08.10 | T08 |
| Integrated Q1 and engineering review | I01–I12 | P (G0–G6), V, R |

## 2. Lesson-specific practice

### Topic 01 — Bytes, bytearray and memoryview

Reference: [Bytes, bytearray and memoryview](SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q01.01 — Retrieval.** Define bit, byte, bytes-like object and hexadecimal notation. How many possible byte values exist? Why can a byte represent part of a character rather than an entire character?

**Q01.02 — Retrieval.** Contrast `bytes`, `bytearray` and `memoryview` in terms of ownership, mutation and copying. When is a read-only view not an immutable snapshot?

**Q01.03 — Trace.** Predict the types and values of `b"ABC"[1]`, `b"ABC"[1:2]`, `bytes([0, 255]).hex()` and `bytes(3)`. Explain each constructor and operation.

**Intermediate application and tracing**

**Q01.04 — Trace / exception.** Trace the following in order: `a = bytearray(b"abc"); v = memoryview(a); s = bytes(v); v[1] = 88`. What are `a`, `s`, and `v.tobytes()`? What happens if `a.append(0)` is attempted before `v.release()`? Repeat after release.

**Q01.05 — Trace.** For `v = memoryview(bytearray(b"abcdef"))[::2]`, predict `len(v)`, `v.nbytes`, `v.tobytes()` and `v.c_contiguous`. Explain why arbitrary views cannot be assumed contiguous or castable. Release the view.

**Q01.06 — Boundary review.** A bounded in-place editor receives `offset=-1`, `offset=len(buf)`, and a replacement of 256. Which should be rejected under a nonnegative, existing-byte-index policy? Why is validation with `assert` inadequate?

**Independent implementation and engineering review**

**Q01.07 — Code modification.** Modify your Topic 01 editor in a new scratch file to replace exactly two existing bytes, with a maximum buffer of 32 bytes and no resizing. Require exact bytearray and reject bool offsets. Provide tests for first/last valid pair, out-of-range pair, invalid types and unchanged input on rejection.

**Q01.08 — Independent coding.** Design a reusable 3-byte `readinto` buffer for a finite blocking binary fixture of seven bytes. Trace the bytes actually received after each read and EOF. Explain why using the entire buffer after a short read would be wrong. Implement and test with an empty file.

**Q01.09 — Engineering.** A teammate claims a `memoryview` pipeline is zero-copy and therefore always faster. Identify hidden copying and lifetime costs at slicing, conversion, parsing and I/O boundaries. Propose a fair comparison and a test for alias mutation.

**Q01.10 — Debugging.** Debug a retained child view that survives its parent release. Explain how you would reproduce the blocked resize on a tiny fixture, release every view, and prove that a previously copied snapshot remains valid.

### Topic 02 — Struct and binary file formats

Reference: [Struct and binary file formats](SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q02.01 — Retrieval — roadmap.** Why use an explicit format prefix with `struct` for a portable binary protocol? Compare `@`, `=`, `<`, `>` and `!` for size, byte order and alignment.

**Q02.02 — Retrieval.** What distinguishes a format string from a complete schema? Explain field names, signedness, magic/version, length checks and semantic validation.

**Q02.03 — Numerical.** Derive the signed and unsigned ranges of a 16-bit field, and the two’s-complement bytes for -2 in big-endian order. Why does `struct.pack(">H", -2)` fail?

**Intermediate application and tracing**

**Q02.04 — Trace / calculation.** Predict `struct.calcsize(">BHI")`, `struct.pack(">HH", 1, 258).hex()` and `struct.unpack("<H", bytes.fromhex("0102"))`. Label the field offsets of the first layout; compare with `@BHI` on your actual machine, not a guessed ABI.

**Q02.05 — Numerical / verification.** A toy telemetry record has layout `>HhB`: identifier 513, signed temperature -2, flag 1. Calculate its complete hex and size by hand. Confirm using both packing and independent literal bytes.

**Q02.06 — API / exception.** Explain the exact-size requirement of `unpack`, offset/buffer requirement of `unpack_from`, and record-multiple requirement of `iter_unpack`. For a 5-byte buffer and format `>H`, which calls can succeed at offset 0 or 3 where applicable? What about offset 4?

**Independent implementation and engineering review**

**Q02.07 — Code modification.** Modify your fixed-width batch reader to admit at most six records of `>HB` and reject a trailing byte before any batch result. Use separate tests for zero records, six records, seven records and partial final records.

**Q02.08 — Independent coding.** Independently implement a parser for a small toy header `>HH` (version=1, payload byte length up to 12). Borrow a blocking binary reader; accept short nonempty reads, reject wrong version, missing header/body and any extra bytes. Show that a declared length of 13 does not trigger payload reading.

**Q02.09 — Debugging.** A developer advances a wire offset with `len(decoded_text)` rather than the validated length field. Demonstrate the defect with a three-byte decomposed accent. Explain why decoding or NFC must not affect the next header offset.

**Q02.10 — Engineering / testing.** Review a claim that a packed record is safe because `struct.unpack` succeeds. Design tests for numeric out-of-range at packing, valid layout but wrong version, truncated input and a plausible oversized declaration. Specify expected error categories.

### Topic 03 — Unicode normalization and text pitfalls

Reference: [Unicode normalization and text pitfalls](SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q03.01 — Retrieval — roadmap.** Does NFC make text safe? Distinguish normalization, sanitization, authorization and confusable detection.

**Q03.02 — Retrieval.** Define code point, encoded byte, code unit, combining mark and grapheme cluster. Explain why `len(str)` is not a display-width or user-perceived-character count.

**Q03.03 — Retrieval.** Compare NFC, NFD, NFKC and NFKD. What is canonical equivalence versus compatibility equivalence? Why can a compatibility transformation be inappropriate for identifiers?

**Intermediate application and tracing**

**Q03.04 — Trace / numerical.** Predict the code-point counts and UTF-8 hex of `"é"`, `"e\u0301"`, `"অ"` and `"🙂"` (interpret the Python escapes). Compare the first two before and after NFC, and calculate the UTF-16 code-unit count and little-endian encoded bytes for the emoji without a BOM.

**Q03.05 — Trace / design.** Predict `unicodedata.normalize("NFKC", "Ａ①")` and the NFC result for the same string. Compare `"Straße".lower()` and `.casefold()`. Which policy would you choose for a search key versus an immutable source identifier?

**Q03.06 — API.** Inspect `unicodedata.category`, `name`, `combining` for `"A"` and U+0301. Does combining class alone identify every grapheme boundary? Compare a Latin A with Cyrillic А without claiming that normalization catches spoofing.

**Independent implementation and engineering review**

**Q03.07 — Code modification.** Modify your search-key lab to report NFC and original UTF-8 sizes for each of at most four synthetic fields. Keep original values separate; set a 16-byte input and 32-byte derived-output cap for this isolated exercise. Test a decomposed accent, fullwidth A, invalid type and an over-limit input.

**Q03.08 — Independent coding.** Implement a small collision audit over `"é"`, `"e\u0301"`, `"Ａ"`, `"A"`, `"ß"`, `"ss"`. Report NFC groups and separate casefold search groups without dropping any source records. Include an empty collection and a duplicate exact string.

**Q03.09 — Debugging.** Explain why normalizing chunks `"e"` and `"\u0301"` independently and joining may differ from normalizing their concatenation. Design a tiny comparison and state when a complete bounded field is required.

**Q03.10 — Engineering.** For a multilingual model-ingestion service, propose separate policies for user display text, search keys, security identifiers and original training evidence. State how you would pin the Unicode DB version and test compatibility changes without assuming locale-aware collation.

### Topic 04 — Advanced regular expressions

Reference: [Advanced regular expressions](SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q04.01 — Retrieval.** Distinguish `search`, `match` and `fullmatch`; explain compiled patterns, raw string notation and named groups. When is fullmatch preferable?

**Q04.02 — Retrieval.** Contrast capturing and noncapturing groups, alternation, backreferences, positive and negative lookahead/lookbehind. Why is a fixed-width constraint relevant to Python lookbehind?

**Q04.03 — Trace.** Predict `re.fullmatch(r"[A-Z]{2}[0-9]{3}", "AB123") is not None` and the same expression for `AB123x`, `ab123`, `AB১২৩`. Compare `re.fullmatch(r"\d+", "১২৩")` with `re.ASCII`.

**Intermediate application and tracing**

**Q04.04 — API / trace.** Predict the group dictionary for `re.fullmatch(r"(?P<key>[a-z]+)=(?P<value>[0-9]+)", "rate=12")`. What would `findall` return for this pattern on `rate=12 cost=3`?

**Q04.05 — Trace.** Compare `re.search(r"a+", "aaa").group()` and `re.search(r"a+?", "aaa").group()`. Compare fullmatch for `a+a`, `a++a`, `(?>a+)a` on `aaa` under Python 3.13. Why can possessive or atomic constructs change correctness?

**Q04.06 — Trace.** Explain `MULTILINE`, `DOTALL`, `IGNORECASE`, `ASCII` and `VERBOSE`. Predict `re.findall(r"^x$", "x\ny\nx", re.M)` and why using `$` is not equivalent to a whole-record contract.

**Independent implementation and engineering review**

**Q04.07 — Code modification.** Modify a scratch copy of your bounded log validator to accept the toy grammar `ID=AB123;OK=0` or `OK=1` only (ASCII, at most 16 bytes). Use named captures, then convert the flag to bool explicitly. Test exact matches, extra text, newline, wrong flag, non-ASCII digits and over-limit length.

**Q04.08 — Independent coding.** Implement a literal search over at most eight 32-code-point lines with a keyword of at most eight code points. Use `re.escape` if using regex; include `a.b`, `[x]` and empty keyword policy. Report indices without altering lines.

**Q04.09 — Security / review.** Explain how ambiguous repeated groups can cause expensive backtracking. Review the pattern `(a+)+` on paper only; do not run adversarial timing experiments. Propose a simpler grammar for a bounded all-a field and explain why a size cap alone is not a hard deadline.

**Q04.10 — Debugging.** A test suite passes after replacing `fullmatch` with `match`. Diagnose missing test coverage, add a negative suffix case, preserve existing tests, and explain the difference between shape validation and application-level validation.

### Topic 05 — Difflib, textwrap and string utilities

Reference: [Difflib, textwrap and string utilities](SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q05.01 — Retrieval.** Distinguish equality, sequence similarity, normalized equality and semantic equivalence. Why can a high score be misleading for configuration or security fields?

**Q05.02 — Retrieval.** What is `SequenceMatcher`, what do matching blocks and opcodes represent, and what can the autojunk heuristic change? Explain why similarity can depend on argument order.

**Q05.03 — Numerical.** Calculate the `SequenceMatcher(None, "abcd", "abXd", autojunk=False).ratio()` using the matched-element formula. Predict the score for two empty strings; why should a score not replace an exact comparison?

**Intermediate application and tracing**

**Q05.04 — Trace.** For `list(difflib.unified_diff(["a\n", "b\n"], ["a\n", "c\n"], fromfile="old", tofile="new"))`, describe the file headers, hunk and changed lines. How would missing final newlines complicate human presentation?

**Q05.05 — Trace.** Predict `textwrap.wrap("one two three", width=7)`, `textwrap.dedent("  a\n  b\n")`, and `textwrap.shorten("one two three", width=9, placeholder="...")`. Why can wrapping alter whitespace and fail to represent terminal columns accurately?

**Q05.06 — Trace.** Predict `"ababXba".strip("ab")`, `"ababXba".removeprefix("ab")`, and `string.Template("$x/$y").safe_substitute(x="v")`. Explain why `safe_substitute` is not a security escaping function.

**Independent implementation and engineering review**

**Q05.07 — Code modification.** Modify your snapshot reviewer for two inputs of at most 64 UTF-8 bytes each: add a raw exact-equality flag and separate NFC equality flag. Reject excess size before comparison and cap the generated display report at 256 UTF-8 bytes. Test an accent collision and an extra newline.

**Q05.08 — Independent coding.** Implement a bounded human-readable comparison of two synthetic lists of at most eight lines, each at most 24 code points. Provide a unified diff and a line count summary without mutating originals; test no changes and one inserted line. Do not infer meaning from similarity.

**Q05.09 — Debugging.** A generated diff seems to show no change even though bytes differ. Investigate normalization, line splitting, whitespace removal and diff options. Reproduce a one-line difference and retain the raw data as evidence.

**Q05.10 — Engineering.** A review service compares long snapshots and interpolates values in a report. Explain limits on comparison inputs and output, possible quadratic behavior, template trust, and safe logging of synthetic versus real values.

### Topic 09 — Text-binary boundaries and stream decoding

Reference: [Text-binary boundaries and stream decoding](SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q09.01 — Retrieval — roadmap.** Why might decoding each binary chunk separately fail even for a valid UTF-8 stream? Explain partial multibyte sequences and retained decoder state.

**Q09.02 — Retrieval.** Distinguish byte EOF, a short nonempty read, empty decoded text, line boundary and record boundary. Why must a decoder be finalized at a logical payload boundary?

**Q09.03 — Trace / exception.** Trace `d = codecs.getincrementaldecoder("utf-8")(); d.decode(b"\xc3"); d.getstate(); d.decode(b"\xa9", final=True)`. Predict the two returned strings and buffered bytes. Compare a fresh decoder receiving only `b"\xc3"` with `final=True`.

**Intermediate application and tracing**

**Q09.04 — Numerical.** Derive the UTF-8 hex and byte widths of `"Aéঅ🙂"`. Write a table of offsets and identify two splits that break independent per-chunk decoding. How many nonempty contiguous partitions of this ten-byte fixture exist?

**Q09.05 — Trace.** Predict decoding of `b"A\xffB"` under `strict`, `replace`, `ignore`, `surrogateescape`. Explain which results can safely be used for display only and which should be used for Q1.

**Q09.06 — API.** Explain `utf-8` versus `utf-8-sig`, `TextIOWrapper` buffering and newline translation. Predict what binary and text reads return from a synthetic CRLF file. Why is a text-stream position not necessarily a byte index?

**Independent implementation and engineering review**

**Q09.07 — Code modification.** Modify your bounded reader to use a 12-byte input budget, a 4-code-point output budget and chunk sizes 1–3. Accept a finite blocking byte stream, reject over-budget and invalid/truncated input without returning partial text. Test exactly at each independent cap.

**Q09.08 — Independent coding.** Implement a partition-independence test generator for `"é🙂".encode("utf-8")`: enumerate every nonempty contiguous partition (at most 32), use a new strict decoder per partition, compare with the literal expected text, and reject a truncated final byte.

**Q09.09 — Debugging.** Debug a two-frame reader that reuses decoder state after a truncated payload. Construct two tiny independent fixtures, explain why carrying a pending lead byte into the next payload violates framing, and propose a fresh-decoder policy.

**Q09.10 — Engineering.** For a streamed LLM response or socket ingestion, explain what incremental decoding does and does not provide. Specify byte, code-point and logical-message budgets, EOF semantics, cancellation and backpressure at a design level. Do not use a real endpoint.

### Topic 06 — Pickle, marshal and shelve risks

Reference: [Pickle, marshal and shelve risks](SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q06.01 — Retrieval — roadmap.** Why prohibit untrusted pickle loading? Explain object reconstruction and arbitrary code execution conceptually, without producing an executable exploit.

**Q06.02 — Retrieval.** Distinguish serialization, compression and persistence; compare pickle protocols, marshal format versions, and a shelf backed by a dbm store. Why is marshal not a durable interchange format?

**Q06.03 — Trace.** For a self-generated fixture `x=[]; original=[x,x]; restored=pickle.loads(pickle.dumps(original, protocol=4))`, predict `restored[0] is restored[1]` and `restored is original`. Explain object graph memoization. Do not load externally supplied bytes.

**Intermediate application and tracing**

**Q06.04 — Trace.** For a self-generated `{"pair": (1, 2)}`, compare JSON and pickle round-trip types. What happens if a set is passed to default `json.dumps`? Why do JSON field schemas still matter?

**Q06.05 — API / review.** Describe `marshal.dumps`/`loads` for a tiny trusted integer tuple and why code object compatibility depends on interpreter version. What does `allow_code=False` restrict in Python 3.13, and why is it not a general trust bypass?

**Q06.06 — Trace / lifecycle.** In a private temporary shelf with default `writeback=False`, compare `db["x"] = [1]; db["x"].append(2)` with fetching, modifying and reassigning the list. What survives close/reopen? What are the memory trade-offs of writeback?

**Independent implementation and engineering review**

**Q06.07 — Code modification.** Modify your external JSON importer for an isolated 128-byte UTF-8 record with exactly `id` (integer 1–9, not bool) and `label` (string of 1–8 code points). Reject duplicates, unknown keys, invalid UTF-8 and extra data; no fallback to pickle, marshal or shelf. Test every rule and prove forbidden dispatch is not called.

**Q06.08 — Independent coding.** Implement a decision-only function for synthetic source metadata: external JSON may proceed to schema validation, external pickle/marshal/shelf/unknown must reject. Self-generated pickle demo is a separate trusted lab path, never an external fallback. Test labels and spoofed trust claims. Do not create or open unknown artifacts.

**Q06.09 — Security / review.** Review a proposal to accept a downloaded model checkpoint if its filename ends in `.pkl` and the adjacent SHA-256 file matches. Identify what is missing from provenance, authorization and format policy.

**Q06.10 — Engineering.** Design a migration decision record from trusted legacy shelves to schema-validated JSON: include inventory, compatibility, allowed types, staged conversion, cleanup and independent reconciliation. Do not run a migration on real data.

### Topic 07 — Base64, zlib, gzip and stream compression

Reference: [Base64, zlib, gzip and stream compression](SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q07.01 — Retrieval.** Distinguish Base64 encoding, lossless compression, encryption, hashing and authentication. Why is Base64 not secrecy?

**Q07.02 — Retrieval — roadmap.** Why cap actual expanded bytes instead of trusting compressed length or declared output size? Distinguish a checksum from authentication and explain why gzip and zlib wrappers are not identical.

**Q07.03 — Numerical.** Derive the padded Base64 length formula for n bytes. Calculate lengths and padding counts for n=0,1,2,3,4,7. Predict `base64.b64encode(b"hi")` and explain the bit grouping.

**Intermediate application and tracing**

**Q07.04 — Trace.** Compare `base64.b64decode(b"YQ==", validate=True)` with `b"YQ!!=="` and the noncanonical `b"YR=="` under strict alphabet validation. Why can re-encoding be necessary for a canonical representation policy?

**Q07.05 — Numerical.** A controlled fixture has 80 expanded bytes and 25 compressed bytes. Calculate compressed/original ratio, expanded/compressed ratio and percent size reduction. How should an empty original be reported?

**Q07.06 — API.** Describe `compressobj`, `decompressobj`, `flush`, `eof`, `unused_data`, `unconsumed_tail` and `max_length`. Why is max_length=0 not a zero-output limit? What should happen to a stream truncated before its trailer?

**Independent implementation and engineering review**

**Q07.07 — Code modification.** Modify your bounded decoder in a scratch copy to permit one zlib member with 48 compressed bytes and 16 expanded bytes. Reject trailing data and incomplete member; stage output and close on failure. Use only tiny self-generated data and test exactly 16 and 17 output bytes.

**Q07.08 — Independent coding.** Write a streaming Base64 encoder for at most 12 input bytes split into chunks of 1–4 bytes. Carry incomplete groups until finalization. Test all lengths 0–12 against independently known short fixtures and the standard encoder. Explain the output cap.

**Q07.09 — Security / debugging.** A colleague calls gzip.decompress on an unknown file, then checks length. Review the order of operations, concatenated-member policy, corrupted checksum handling and staging. Demonstrate only with a tiny trusted fixture where a trailer is truncated.

**Q07.10 — Engineering.** Design a text intake chain for Base64-wrapped compressed data: decide the order of alphabet, compressed-byte, expanded-byte, strict UTF-8 and schema checks. Describe operational failure versus malformed input, safe error categories and ownership.

### Topic 10 — Untrusted archives and decompression resource limits

Reference: [Untrusted archives and decompression resource limits](SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q10.01 — Retrieval.** Distinguish an archive from a compressed stream. Compare ZIP and uncompressed TAR metadata and explain the trust boundary at extraction.

**Q10.02 — Retrieval.** Why are absolute paths, parent traversal, duplicate names, symbolic links, hardlinks and special files relevant to safe extraction? Discuss on paper only.

**Q10.03 — Numerical.** For a ten-member limit, 256 KiB member limit and 1 MiB aggregate limit, calculate whether four 256 KiB members and a fifth one-byte member are admissible. Repeat for eleven empty files. Distinguish input archive size from expanded bytes.

**Intermediate application and tracing**

**Q10.04 — API / review.** Why can declared metadata be useful for early rejection but insufficient for acceptance? What can ZIP checksum and TAR extraction filters establish, and what can they not establish? Compare Python 3.13 and 3.14 filter defaults at a conceptual level.

**Q10.05 — Boundary reasoning.** Given a proposed flat regular-text-file policy, classify ordinary `note.txt`, a duplicate `note.txt`, a directory, a link-type entry and a member named `nested.zip`. Explain why an accepted `.txt` name does not prove text content and why this lab never recursively extracts. Use abstract metadata only; do not create unsafe paths or links. Justify each classification.

**Q10.06 — Retrieval / architecture.** Explain why a cooperative check using `time.monotonic()` before and after reads cannot interrupt a blocked read or native decompressor. What would a production worker need in addition?

**Independent implementation and engineering review**

**Q10.07 — Code modification.** Modify your restricted staging lab to accept at most two flat regular `.txt` members, 8 bytes each, 12 aggregate actual bytes. Use small synthetic ZIP and TAR fixtures, ensure no member is published on any error, and test exact cap, over cap and simulated read failure after a prior member. Keep the earlier lesson’s other restrictions.

**Q10.08 — Independent coding.** Independently implement a metadata-only admission simulator taking at most five synthetic descriptors with name, type and declared length. Reject duplicates, nonregular types and out-of-budget lengths before returning a plan. Test empty policy explicitly; no filesystem extraction in this exercise.

**Q10.09 — Debugging.** A batch intake tool reports success before the final member CRC is checked. Diagnose the publication bug using a tiny controlled fixture or simulated read failure. Record staged and published counts; test cleanup without malicious archives.

**Q10.10 — Engineering.** Write a deployment review for archive intake: input cap, member count, actual per-member and aggregate expansion, depth, time, memory, disk/inode quotas, worker isolation and cleanup after crash. Mark which protections the educational implementation actually enforces.

### Topic 08 — Memory-mapped and large binary files

Reference: [Memory-mapped and large binary files](SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md). These questions supplement, not replace, the lesson’s own mastery requirements.

**Foundation and retrieval**

**Q08.01 — Retrieval — roadmap.** Does mmap guarantee low RAM or better speed? Explain virtual address space, file-backed pages, residency, page faults and locality.

**Q08.02 — Retrieval.** Contrast `ACCESS_READ`, `ACCESS_WRITE` and `ACCESS_COPY`. Distinguish closing, flushing, shared visibility and durability. Why should exercises use stable temporary fixtures?

**Q08.03 — Numerical.** For a hypothetical allocation granularity 4096, compute aligned map offset, relative offset and mapping length for a requested byte window [4103, 4120). Explain why the actual granularity must be queried.

**Intermediate application and tracing**

**Q08.04 — Trace.** On a stable nonempty private fixture of `b"abcdef"`, predict a read-only mapping’s `mm[1]` and `mm[1:3]`, then describe what a memoryview slice changes about ownership. Release all views before closing.

**Q08.05 — API / lifecycle.** Describe the effect of changing one byte using `ACCESS_COPY` on a disposable file, compared with a separate `ACCESS_WRITE` demo. Confirm via rereading the closed file; do not claim the result is crash durable.

**Q08.06 — Boundary review.** What happens when a mapping is empty, misaligned or closed with an exported view? Which outcomes are platform dependent? Why is concurrent truncation dangerous? Do not simulate truncation while mapped.

**Independent implementation and engineering review**

**Q08.07 — Code modification.** Modify your fixed-record window reader for an isolated headerless file of `>H` values: at most 32 records, return at most 4 requested records, reject odd length and out-of-range windows, return empty selection without mapping. Map only a validated aligned window; test with buffered baseline.

**Q08.08 — Independent coding.** Implement a bounded buffered scan for the marker `b"XYZ"` with read chunks of four bytes and a 32-byte source cap. Handle marker spanning chunks and record its absolute offset. Compare with a read-only mapping on the same stable file if available.

**Q08.09 — Debugging.** A developer returns a live view from a context manager that closes the mapping. Explain the lifetime failure and propose a copied result or explicit owning context contract. Include an exceptional-exit cleanup test on a small local fixture.

**Q08.10 — Engineering.** Design a fair buffered versus mmap comparison: same fixture, read pattern, output equality, environment, repeated measurements and warm/cold cache caveat. Explain why Python allocation metrics alone cannot establish resident memory or total native memory.

## 3. Integrated practice — Q1 and engineering verification

Use the project contract exactly as documented: `Q1` magic/version tag, four-byte header, unsigned big-endian payload length, maximum 64 bytes, strict UTF-8 with fresh per-frame decoder, NFC for the designated field and preservation of original bytes/text. Empty payload is accepted; empty input is rejected. For M2 the batch admits at most eight records / 544 wire bytes, 256 normalized UTF-8 bytes per record / 2,048 aggregate; M3 admits one gzip member of at most 128 compressed bytes and 68 expanded bytes containing exactly one Q1 frame. Mapping comparison is read-only, nonempty, stable and at most 68 bytes. Borrowed streams remain caller-owned. Use the project's named error categories and frame offsets; do not invent extra grammar restrictions. These are public practice scenarios, not the held-back G6 fixtures. The actual M2 and M3 implementations must still be written independently.

**I01 — Beginner.** Calculate a Q1 frame for payload `"অ"` by hand: header, original UTF-8 byte length, full hexadecimal record, and normalized text. Explain why `Q1` is the magic/version tag and not an instruction to guess an encoding.

*Alignment:* T01/T02/T03; F01/F04.

**I02 — Beginner.** For `5131000365cc815131000142`, produce an absolute offset table for both Q1 frames, their payload byte counts and NFC byte counts. Is a valid two-frame sequence a valid single-frame input?

*Alignment:* T02/T03; F01/F05.

**I03 — Intermediate.** For `51310000`, `51310002c3`, `51310001c3`, `51310041`, `52310000` classify each under the one-frame parser and state the frame start offset. Explain the distinction between a short payload and invalid UTF-8.

*Alignment:* T02/T09; V01/V02.

**I04 — Intermediate.** Design a recording blocking reader returning short nonempty reads. Use the Q1 known-answer fixture to independently test chunk sizes 1–4, then simulate a reader returning text or too many bytes. Specify the source-contract error and prove parser does not close the borrowed source.

*Alignment:* T01/T09; F02/F07.

**I05 — Advanced.** In your independent M2 implementation, test eight full-size Q1 records, an extra byte, a ninth empty frame and an empty stream. Derive the accepted and observed-byte limits and offsets. Require no published prefix on rejection.

*Alignment:* F05/N04; G2/V04.

**I06 — Advanced.** For the independent M3 single-member gzip adapter, design a test table for a valid 68-byte Q1 frame, gzip of 69 ASCII bytes, valid gzip containing invalid Q1, truncated gzip, corrupted checksum and concatenated members. Document whether Q1 parsing should be invoked and what cleanup to observe.

*Alignment:* F06/F07; G3/V05.

**I07 — Advanced.** Review an attempted integration that applies NFKC and strips whitespace to every record before computing offsets. Give a fixture showing lost distinction and a fixture showing wrong offset; specify exact original and derived fields to retain.

*Alignment:* F04/F05; V02.

**I08 — Advanced.** Plan an optional Q1 diagnostic report that uses literal regex field checks and diffs of original versus NFC text without changing admission. Bound the report, preserve newlines and avoid printing unsafe controls. Explain why a similarity threshold cannot replace strict parsing.

*Alignment:* T04/T05; N05.

**I09 — Advanced.** Compare two Q1 intake designs: trusted immutable local snapshot via buffered or mapped read; externally supplied bytes via bounded parser. Decide where mapping is prohibited, where staging is owned, and where provenance is enforced. Explain no fallback deserialization.

*Alignment:* F07/F08/N01; G4/V06.

**I10 — Advanced.** Design a mutation-review protocol for your Q1 project: independently introduce a removed length guard and omitted finalization in separate scratch revisions; run unchanged tests with negative cases, restore code and rerun normally and with -O. Do not perform any unsafe deserialization.

*Alignment:* G5/R.

**I11 — Advanced.** Assess a claimed complete project report with only expected outputs, an unexplained AI-generated parser, no negative cases and missing environment details. Identify gaps, propose the smallest independent repair exercise, and specify what a separate reviewer must see before accepting G6.

*Alignment:* G0/G5/G6/R.

**I12 — Advanced.** Prepare a resource-budget and publication design for a small multilingual dataset ingestion service: use the exact Q1 contract for its wire format, document every layer’s caps and ownership, and distinguish proven educational behavior from production gaps. No network, archives or model artifacts required.

*Alignment:* F01–F08/N01–N06; V/R.

## 4. Evidence, delayed practice and remediation

### 4.1 Record an attempt

| Field | Your entry |
|---|---|
| Question ID / associated T, F, G or V | Pending |
| Attempt date, independent/no-AI status | Pending |
| Initial prediction and reasoning | Pending |
| Fixture, expected result and why | Pending |
| Actual command, environment, actual result | Pending |
| Negative case and observed error category | Pending |
| Resource/ownership observations | Pending |
| Gap, root cause, revision and regression result | Pending |
| Day +1 retry date/result | Pending |
| Day +7 retry date/result | Pending |
| Reviewer/feedback and unresolved limitation | Pending |

Track practice self-assessment as `not started`, `in progress`, `blocked`, or `passed with observed evidence` for each activity. A self-scored practice question is not independent reviewer approval. For purely conceptual questions an observed result is your written explanation checked against the relevant lesson and a fresh teach-back. For a code-reading question record the predicted and actual output; for a numerical task include arithmetic and an independent check; for a design review document assumptions, limitations and testable acceptance rules. No universal percentage threshold is added to the completion gate.

### 4.2 Targeted revision map

| Symptom | Revisit | Evidence of repair |
|---|---|---|
| Byte/type confusion or stale alias | Q01.03–Q01.10 | Correct prediction plus a view/copy experiment and release test |
| Incorrect length or endian layout | Q02.03–Q02.10, I01–I03 | Hand-derived literal hex and negative guard test |
| Accidental Unicode identity merge | Q03.05–Q03.10, I07 | Preserve original and show deliberately distinct values |
| Partial regex match or weak guard | Q04.07–Q04.10 | Bounded full-record negative case and mutation detection |
| Lossy change report | Q05.07–Q05.10, I08 | Raw diff and derived report separately |
| Incomplete UTF-8 accepted | Q09.03–Q09.09, I04 | Finalization rejection and partition invariance |
| Unsafe fallback | Q06.07–Q06.10, I09 | Dispatch policy rejects without loading anything external |
| Expanded cap or checksum ignored | Q07.06–Q07.10, I06 | Exact cap and over-cap or truncated fixture; no publication |
| Unsafe member or partial extraction | Q10.05–Q10.10 | Metadata rejection, actual counts and cleanup evidence |
| Mapping window or lifetime mistake | Q08.03–Q08.10 | Offset derivation, buffered equivalence and safe cleanup |
| Copied solution or weak test | I10–I12 | Independent rewrite, unchanged regression tests and teach-back |

A critical safety, correctness or resource failure blocks the applicable completion-gate check regardless of the number of correct practice answers. Follow the original lesson's exercise-selection and retrieval requirements (including Topic 04's local exercise-choice rule and Topic 09's local proposed 12-of-15 retrieval threshold). Use the exact requirements in `completion-gate.md`; no new compulsory score or study duration is introduced here. The module estimate remains 22–34 hours; delayed practice and remediation may require additional time. Return to the project gates and reviewer-led unseen assessment only after independent practice, not by reading these cues.

## 5. Answer cues — consult only after attempting

These are short orientation cues, not full worked solutions or acceptance evidence. Close this section before retrying. For code-writing tasks the cues name a mechanism or invariant, leaving design, implementation and tests to you. For exact prediction tasks derive the complete answer yourself and compare with actual execution. Never use these public prompts as the project's held-back fixtures.

### Topic 01 cues

- **Q01.01:** Eight bits; 256 values; hex uses two digits per byte; encoding determines meaning.
- **Q01.02:** A view may alias writable storage; take an explicit bytes snapshot when isolation matters.
- **Q01.03:** Integer versus sequence; zero initialization; verify exact hex and lengths.
- **Q01.04:** Shared mutation versus copy; live exported buffer can block resizing.
- **Q01.05:** Strides, element count and byte count are different concepts; check contiguity.
- **Q01.06:** Validate indices and byte range before mutation; public guards must survive -O.
- **Q01.07:** Check type and entire range first; use a view or same-length assignment. No reference solution.
- **Q01.08:** Use the returned count, not the capacity; EOF is zero under this contract.
- **Q01.09:** Separate API semantics from measured allocations and elapsed time; keep the input stable.
- **Q01.10:** Child exports can retain the exporter; close all borrowers before resizing.

### Topic 02 cues

- **Q02.01:** Standard layouts avoid native padding; = still uses native byte order.
- **Q02.02:** Layout alone does not enforce meaning or trust.
- **Q02.03:** Compute using powers of two and modular representation; unsigned cannot hold -2.
- **Q02.04:** Standard widths 1, 2, 4; endianness matters; native result is platform dependent.
- **Q02.05:** Unsigned 16, signed 16, unsigned 8; offset table precedes execution.
- **Q02.06:** Offset and remaining capacity matter; iter_unpack requires an exact multiple.
- **Q02.07:** Three bytes per record; count and remainder validation before publication.
- **Q02.08:** Check header before body; use a recording reader; no complete solution.
- **Q02.09:** Offsets use original byte counts only.
- **Q02.10:** Syntactic parsing is not semantic validation; separate resource, format and operational failures.

### Topic 03 cues

- **Q03.01:** NFC supplies canonical representation, not security policy.
- **Q03.02:** Representations and segmentation are distinct layers.
- **Q03.03:** Composition/decomposition and compatibility choices; preserve original information.
- **Q03.04:** Use code-point inspection and explicit encodings; surrogate pair in UTF-16.
- **Q03.05:** Compatibility/caseless transformations may merge distinctions.
- **Q03.06:** Properties are not a full segmentation or spoofing algorithm.
- **Q03.07:** Field-specific policy; strict admission and actual derived size checks.
- **Q03.08:** Group rather than overwrite; document policy and retain all origins.
- **Q03.09:** Normalization and decoding both have boundaries, but they solve different problems.
- **Q03.10:** Retain provenance, test intentional distinctions; no automatic identity merging.

### Topic 04 cues

- **Q04.01:** Whole-record validation versus locating a substring; raw strings affect Python escaping.
- **Q04.02:** Captures store matched spans; assertions consume no characters; lookbehind restrictions.
- **Q04.03:** ASCII ranges differ from Unicode digit classes; fullmatch rejects suffix.
- **Q04.04:** Named captures versus tuple of captures in findall.
- **Q04.05:** Backtracking can surrender characters; atomic commitment may prevent a match.
- **Q04.06:** Flags alter anchor/class behavior; fullmatch enforces total consumption.
- **Q04.07:** Validate before matching; fixed grammar and semantic conversion.
- **Q04.08:** Treat user keyword as data, not grammar; direct substring search may be simpler.
- **Q04.09:** Avoid overlapping repetition; bound inputs and use external isolation for hard timeouts.
- **Q04.10:** Mutation should fail on unconsumed suffix; separately validate meanings.

### Topic 05 cues

- **Q05.01:** A heuristic score is not a business invariant.
- **Q05.02:** Matching blocks form an algorithm-specific alignment; record settings and direction.
- **Q05.03:** Use 2M/T, with empty/empty special case.
- **Q05.04:** Keep raw input and line endings; diff is a display artifact.
- **Q05.05:** Presentation functions are not byte-preserving or grapheme-width algorithms.
- **Q05.06:** Character-set stripping differs from literal prefix; missing placeholder can survive.
- **Q05.07:** Raw changes remain visible; derived display has its own budget.
- **Q05.08:** Preserve inputs; use explicit labels and known-answer changes.
- **Q05.09:** Compare exact bytes/text before transformations; diagnose lossy presentation.
- **Q05.10:** Bound time/memory work; output formatting does not escape SQL, HTML or terminal control text.

### Topic 09 cues

- **Q09.01:** Chunk boundaries need not align with code points; incremental decoder carries pending bytes.
- **Q09.02:** No decoded text is not EOF; finalization detects incomplete terminal sequences.
- **Q09.03:** Pending lead byte; strict terminal error on incomplete input.
- **Q09.04:** There are nine possible cut positions; each is chosen or not.
- **Q09.05:** Strict rejects; replace/ignore lose information; surrogateescape is a specialized round-trip policy, not Q1 text.
- **Q09.06:** Encoding and newline policy are separate; text seek cookies can be opaque.
- **Q09.07:** Finalize before returning; count actual bytes and code points separately.
- **Q09.08:** Five internal cut positions; independent oracle, not only round trip.
- **Q09.09:** Finalize each frame before moving forward; do not merge malformed records.
- **Q09.10:** Decoder state is not message framing; hard transport deadlines need a separate layer.

### Topic 06 cues

- **Q06.01:** Loading is not merely interpreting inert data; trust is required before invocation.
- **Q06.02:** Version/interpreter and backend constraints; all three loaders require trusted data.
- **Q06.03:** Shared references can survive within the reconstructed graph; new outer object.
- **Q06.04:** JSON array becomes list; default encoder rejects sets; syntax is not schema.
- **Q06.05:** Restricts code-object support; not a safe external parser.
- **Q06.06:** Mutation of fetched object is not automatically persisted by default; reassignment is explicit.
- **Q06.07:** Admit bytes and explicit format first; schema and duplicate-key policy next.
- **Q06.08:** Trust is supplied by the caller’s authorized context, not an untrusted flag.
- **Q06.09:** A same-source digest is not authentication; verify trusted provenance independently.
- **Q06.10:** Controlled authorized environment; preserve semantics; avoid claiming atomic shelf transactions.

### Topic 07 cues

- **Q07.01:** Reversible representation versus size reduction, confidentiality, fingerprinting and provenance.
- **Q07.02:** Compression expansion is data-dependent; checksums detect some corruption, not origin.
- **Q07.03:** Groups of three bytes become four symbols; remainder determines padding.
- **Q07.04:** Validation of alphabet/padding is not necessarily canonical pad-bit validation.
- **Q07.05:** Specify direction and units; division by zero is undefined.
- **Q07.06:** Distinguish finish state from bytes produced; bound each call and require completion.
- **Q07.07:** Keep per-call output limited and distinguish exact EOF from overflow.
- **Q07.08:** Groups of three, remainder flushed once; no repeated padding in the middle.
- **Q07.09:** After-the-fact check cannot prevent expansion; single-member contract needs explicit validation.
- **Q07.10:** Each transformation has an independent cap and validation boundary.

### Topic 10 cues

- **Q10.01:** Archives add member names/types/metadata; compression controls alone are insufficient.
- **Q10.02:** Member metadata can redirect or change filesystem effects; restrict types and names.
- **Q10.03:** Check count and both actual output budgets separately.
- **Q10.04:** Metadata is untrusted; filters reduce some filesystem risk, not all resource risks; explicit policy.
- **Q10.05:** Admit only the documented subset, not every valid archive entry.
- **Q10.06:** Elapsed time check versus enforced deadline and OS quotas.
- **Q10.07:** Validate metadata first and actual stream sizes while copying; private stage cleans up on exit.
- **Q10.08:** Plan validation is necessary but not sufficient; actual reads still need limits.
- **Q10.09:** Do not publish prefixes before all checks complete; verify cleanup on exception.
- **Q10.10:** Application budgets differ from system-level controls; no claim of comprehensive attack resistance.

### Topic 08 cues

- **Q08.01:** Mapped pages can enter RAM; speed depends on access pattern, OS and measurement.
- **Q08.02:** Read-only/copy-on-write/shared modifications have distinct semantics; flush is not an entire durability protocol.
- **Q08.03:** Round the start down; account for prefix before wanted bytes.
- **Q08.04:** Index integer, slice bytes copy; view aliases mapped storage.
- **Q08.05:** Copy-on-write does not update the underlying file; write mapping can.
- **Q08.06:** Check platform and length before mapping; exporter lifetime and stable file contract.
- **Q08.07:** Compute byte geometry from validated count; no escaping views.
- **Q08.08:** Retain a bounded suffix of two bytes; compare exact offsets, not performance assumptions.
- **Q08.09:** Keep owner alive while borrowed; explicit copies may be right.
- **Q08.10:** Measure instead of promising speed or zero RAM; report uncertainty.

### Integrated cues

- **I01:** Four-byte header, strict UTF-8, actual byte length.
- **I02:** Next offset follows original bytes; single-frame rejects trailing data.
- **I03:** Empty payload is allowed; compare declared versus received bytes before decoding completion.
- **I04:** Validate read type/count; distinguish source ownership from parser-owned stage.
- **I05:** 544 accepted bytes; one-byte probe; record-count cap even with empty frames.
- **I06:** Finish bounded decompression before parse; no stage escapes on failure.
- **I07:** Q1 preserves raw and decoded text; NFC derived only; wire counts immutable.
- **I08:** Optional downstream processing, not changes to Q1 acceptance.
- **I09:** Only stable authorized file mapping; external format is explicit; no unknown loader.
- **I10:** Tests must fail for intended defect; restoration and real discovery matter.
- **I11:** Evidence and independent explanation, not test counts or copied code.
- **I12:** Explicit trust and size boundaries; retain source evidence; hard quotas/deadlines are separate.

## 6. Next study action

Review your error log and return to the relevant lessons. Complete independent project milestones M0–M5 and the original G0–G6 and module exit requirements using the completion gate. If a reviewer or approved shared template is unavailable, report the dependency; do not convert self-review into independent approval. Once the local module roadmap is available, use it for the complete study sequence. This question bank alone establishes neither mastery nor formal progression.
