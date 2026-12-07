# Practice questions — Linux Text and Data Processing

**Version:** 1.0 | **Status:** reviewed formative question bank; learner mastery and unconditional module freeze pending

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/practice-questions.md`

## 1. Purpose, scope and learning protocol

This is the final scheduled supporting document (59/59). Use it to develop independent command recall, reasoning, calculation, debugging and verification before the [mastery assessment](mastery-assessment.md). It is not the unseen summative assessment or a replacement for the owning lessons, labs or projects. The supplied roadmap §8 specifies 20 formative questions and a four-failure independent extension. Part A preserves those questions and answer cues; Parts B–D and the executable calibration are author-designed extensions. The exact 59-path module tree agrees across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`. The exact earlier named `Computer_Fundamentals(2).md` and bodies of Lessons 01–19 are not available; those topics are mapped from the roadmap, not falsely marked body-reviewed. Available owner references include the [module README](README.md), [cheat sheet](command-cheat-sheet.md), [troubleshooting drills](command-recall-and-troubleshooting-drills.md), [learning notes](learning-notes.md), [laboratory guide](Labs/README.md), [project guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md).

**Recommended progression:** 30 minutes Part A, 75–90 minutes Part B, 90–120 minutes Part C, 30–45 minutes Part D, 45–60 minutes independent extension; suggested total 270–345 minutes, excluding prerequisite remediation. This is a formative planning estimate, not additional mandatory hours in the module roadmap. Work in sessions; no need to finish at once.

1. Attempt each question without execution or looking at the key. Write your prediction, expected status and data assumptions.
2. Check the owning lesson and version-matched manual, then run only bounded authorized synthetic examples.
3. Compare actual output and status with the separately calculated expected answer; test a changed input and failure.
4. Explain why the answer is correct, when it fails, and what would prevent publication. Record evidence and revisit weak topics at 1, 3 and 7 days.
5. Mark missing native tools BLOCKED, not mastered. Python helpers in this document are supplied reference aids, not a Python prerequisite or substitute for native CSV/YAML tracks. Do not use this public question bank as an unseen assessment.

**Admission:** Linux, Bash, C locale, UTC, private non-root workspace, no real logs/credentials/PII or network. No installs or system changes. Public fixtures ≤64 KiB each, ≤100 records per structured input, ≤1 MiB original fixture workload, ≥10 MiB free scratch; use an admitted isolated environment; use 10-second timeouts for the independent extension stages (the author harness used a 30-second outer timeout for the complete tiny public sequence, not a separate per-command timeout). These are educational bounds, not hard resource quotas. Reject unknown formats and out-of-scope paths. Do not edit inputs in place or run as root. Keep candidate and final destination private, same filesystem, one writer. Retain evidence; remove only known owned temporary candidates. No production, durability, race-resistance or universal parser guarantees.

## 2. Question bank — attempt before reading answers

### Part A — 20 roadmap formative questions

| ID | Lessons | Question |
|---|---|---|
| A01 | 01–02 | Why can `wc -l` report one for `one\ntwo`? |
| A02 | 01–02 | How many UTF-8 bytes for A + é + LF? Does that equal display width? |
| A03 | 05–06 | Why does `grep -F 'a.b'` differ from ERE `a.b`? |
| A04 | 04 | What does grep exit 1 mean? |
| A05 | 07 | Why can rg and grep differ? |
| A06 | 08,26 | Why does cut fail for `1,"Doe, Jane"`? |
| A07 | 09 | Two duplicate left keys and three right keys: how many matched rows? |
| A08 | 10 | What is stable sorting? |
| A09 | 11 | How many records remain after raw uniq on a,b,a (one per line)? |
| A10 | 13–14 | Why is sed exit 0 not proof of replacement? |
| A11 | 17 | AWK group a has 10,20; group b has 5: counts and means? |
| A12 | 18–19 | Why use NUL delimiters for filenames? |
| A13 | 24 | Why do 5 input bytes become 8 Base64 characters? |
| A14 | 28–29 | What distinguishes missing JSON property and null? |
| A15 | 30 | Why does `jq -c .` not prove JSONL framing? |
| A16 | 35 | Does a pipe guarantee constant memory? |
| A17 | 36 | Why can producer exit 7 but pipeline exit 0? |
| A18 | 36 | Why can SIGPIPE be expected? |
| A19 | 37 | Why is same-filesystem rename not durable storage? |
| A20 | 39 | Does identical checksum prove correct provenance or labels? |

### Part B — 39 lesson-specific applied questions

Each B identifier matches the numbered lesson. In Markdown table code, `\|` is the Markdown escape for the literal pipe character; copy the rendered command, not the Markdown escape. Use the roadmap for missing bodies; restore those lessons before claiming complete reading.

| ID | Topic | Applied question |
|---|---|---|
| B01 | Bytes and encoding | Decode hex 41 c3 a9 0d 0a under UTF-8. How many bytes and code points? Is it LF-only? |
| B02 | Data volume | A file is 2 MiB + 128 bytes. Compute exact bytes and decimal MB. |
| B03 | Bounded preview | You need the last 2 lines of a 10 GiB regular log. Why not load the file into an array? Does a preview validate the rest? |
| B04 | Selection | Given INFO ok, ERROR slow, WARN retry on separate lines, select lines other than those starting ERROR with line numbers. |
| B05 | Regex modes | Select exact text `a+b` on a line; compare ERE `^a+b$` on a+b and aaab. |
| B06 | Anchors | Design a C-locale regex for IDs req- followed by 1–3 ASCII digits, full line. Reject req-12x and req-. |
| B07 | Search scope | A synthetic hidden or ignored file is omitted by rg. What evidence should you gather before widening scope? |
| B08 | Field extraction | In `x<TAB>10<TAB>east`, extract fields 1 and 3. Can cut reorder them with -f3,1? |
| B09 | Dataset combination | Left keys a,b; right b,c. Which comm -12 result? Which join keys match? What if duplicate b? |
| B10 | Sort | For `v2,v10,v1` (one line each), compare C-locale lexical and GNU version sorting. What about key ties? |
| B11 | Deduplication | For a,a,b,a, compare uniq -c and `sort \| uniq -c`. |
| B12 | Character transforms | Convert aaab__ to uppercase then squeeze underscores. Is squeezing all repeated characters appropriate? |
| B13 | Stream editing | Only on lines beginning WARN replace the first `slow` with `retry`. Give a sed expression and verify zero-match behavior. |
| B14 | Safe editing | A synthetic record `user=test token=CANARY-123` must retain user and redact token. How prove it? |
| B15 | AWK model | Input `a:10` then `b:20`; with FS=: what are NR, NF, $1 and $2 for second record? |
| B16 | Computed values | For `a:10`, `b:20`, filter values ≥ 15 and double them. What if input is 20ms? |
| B17 | Aggregation | Three east cents 0,10,20 and one west 40. Compute counts, totals, means and global mean. |
| B18 | Batching | 17 files, maximum 5 arguments per xargs batch: minimum invocations? Why not guaranteed? |
| B19 | Traversal | Two regular files named `-n` and `line<LF>break`. How count selected files without LF splitting? |
| B20 | Chunks | A 2,050-byte binary fixture is split by 1,024 bytes. How many chunks, and what sizes? How verify reconstruction? |
| B21 | Formatting | What happens when fold wraps a record into two lines before wc -l? Should column/nl be used as parsers? |
| B22 | Binary inspection | Hex bytes 00 41 0a ff: why is strings not complete evidence? |
| B23 | Encoding conversion | A source has a trailing C3 without continuation. What happens with strict UTF-8 conversion? Why avoid iconv -c? |
| B24 | Base64 | Compute encoded lengths for 0,1,2,3,4 raw bytes without wrapping or LF. |
| B25 | Newlines | Input bytes `a\r\nb\r\n`: size before and after CRLF→LF? What about lone CR? |
| B26 | Dialect | CSV header id,note and one quoted field containing an LF: how many logical records and LF characters if each physical line ends LF? |
| B27 | Native parser | How verify CSV projection and validation with csvkit or Miller without silently dropping malformed rows? |
| B28 | JSON types | Given {"n":0,"ok":false,"text":null}, distinguish all fields and absent `missing`. |
| B29 | jq filters | From [{"x":2},{"x":0},{"x":3}], extract array of doubled positive values. |
| B30 | JSONL aggregation | Events r1 ERROR, r1 INFO, r2 ERROR: event count, unique request count, error-event fraction and requests with an error? |
| B31 | YAML tools | Why not copy a yq command between machines? What must a YAML conversion preserve? |
| B32 | Compression | A 2,400-byte log compresses to 600 bytes. Compute ratio and reduction. Does successful grep on decoded prefix prove gzip integrity? |
| B33 | Log window | Window [10:00,11:00) UTC. Events 09:59:59,10:00:00,10:59:59,11:00:00 UTC. Which included? |
| B34 | Validation | Header-only, missing amount, amount 0, duplicate ID. Classify for Project 01 strict TSV contract. |
| B35 | Retained state | A stream contains 10 million rows and 9 million distinct grouping keys. Does AWK grouping use constant memory? |
| B36 | Status handling | Pipeline statuses (7,0,3). What is default overall vs pipefail? What must be captured? |
| B37 | Publication | A staged candidate equals the previous report. What is the correct no-op behavior? What if target is a directory or symlink? |
| B38 | External sort | A 2 GiB file must be sorted with a 64 MiB sort buffer. Is 32 runs guaranteed? What resource evidence matters? |
| B39 | Manifest | Which fields belong in stable manifest vs run audit? Why can a rehashed wrong report still fail? |

### Part C — eight executable practice tasks (public calibration)

Do not read C00–C09 until you have written expected outputs from the fixture descriptions below. C00 is part of the public answer key and contains original and oracle bytes; run it only after prediction. For every task submit command, stderr/status, expected vs actual, original hash evidence and a one-sentence failure disposition. These are short formative tasks, not the full laboratory suites.

| ID | Task | Evidence / linked lab |
|---|---|---|
| C01 | Count bytes, LF and accepted final unterminated text records; identify UTF-8 bytes. | Exact counts and hex; Lab 01. |
| C02 | Compare literal and ERE searches, classify no-match/missing file, redact one synthetic token. | Status vector and full expected redaction; Labs 01–02. |
| C03 | Join duplicate-key inputs, compare adjacent/global dedup and calculate grouped integer totals. | Exact joined rows, explicit manual count and sorted golden; Lab 03. |
| C04 | Inventory two unusual paths, normalize CRLF, reconstruct binary fragments and Base64 roundtrip. | Exact path cardinality/bytes and byte comparisons; Lab 04, SC06–07. |
| C05 | Parse quoted multiline CSV; demonstrate why physical LF count and cut projection differ. | Logical rows and exact field values, malformed rejection; Lab 05 native extension separately. |
| C06 | Distinguish absent/null/false, summarize JSONL at event and request grain and reject blank line. | Independent golden, parser status and partial-output guard; Lab 06. |
| C07 | Decode gzip and Zstandard; detect truncated gzip and compare data volumes. | Byte equality, decoder statuses; Lab 07. |
| C08 | Use a restricted TSV pipeline with four failure cases: bad encoding, malformed record, missing key and failed producer. Also reject a successful pipeline with incorrect output. Preserve a verified report and prove identical-content no-op. | Full pipeline statuses, independent golden, hash/inode and cleanup; Lab 08. |

**Public fixture descriptions (prediction inputs, not answers):**

| Task | Synthetic source description |
|---|---|
| C01 | `one\ntwo` without final LF; UTF-8 `Aé\n`. |
| C02 | Lines `a.b` and `axb`; absent search term, nonexistent path; `user=test token=CANARY-123` synthetic record. |
| C03 | Left `k L1`, `k L2`; right `k R1`, `k R2`, `k R3`; duplicate stream a,b,a; amounts a:10,a:20,b:5. Each record ends LF. |
| C04 | Paths `two words` (bytes ab) and `line\nbreak` (byte c); `a\r\nb\r\n`; binary hex 00 41 0a ff 00; split into 2-byte chunks. |
| C05 | Header `id,note`; row `1,"Doe, Jane"`; row `2,"line\nbreak"`; LF endings; second fixture has unterminated quote. |
| C06 | Three objects with ok=false, ok=null, then missing ok; events r1 ERROR 2 ms, r1 INFO 4 ms, r2 ERROR 6 ms; blank line between two otherwise valid objects. |
| C07 | Exact event JSONL from C06 compressed with gzip and Zstandard; a gzip copy missing its final four bytes. Sizes are measured, not predicted from format alone. |
| C08 | Header `id<TAB>amount`, t1=10, t2=20. Separate invalid fixtures: t2 amount truncated UTF-8 C3, t2 amount 20ms, missing t2 ID, valid producer emitting then returning 7. One structurally valid alternative has t2=21 but must not match baseline golden. |

### Part D — three integrated engineering reasoning cases

**D01 (ETL).** In Project 01's strict TSV contract, four rows arrive: t1 east 1200, t2 west 800, t3 east 300, t3 west 50. Assume exact header and framing. What are valid-batch counts and totals if the last row is removed? What should happen with all four present? How prove an earlier report was preserved?

**D02 (ML profiling).** Samples s1 A alpha, s2 B beta, s3 A gamma, s4 B alpha have valid IDs and text under the restricted TSV contract. Calculate label counts and duplicate-ID count; is repeated text a duplicate-ID failure? If s4 is replaced with s1 and a missing label, explain per-field defect counts versus invalid rows and batch rejection. What changes in a stable manifest if records are reordered?

**D03 (Inference operations).** Within a UTC window, req-1 INFO 100 ms, req-2 ERROR RATE_LIMIT 200 ms, req-2 INFO 150 ms, req-3 ERROR TIMEOUT 300 ms. All other fields satisfy Project 03's schema. Compute events, requests, error-event fraction, requests containing an error, counts per code, total and mean event latency. Can you infer final request failures? What if a malformed event appears outside the window?

## 3. Separate answer key — use only after independent prediction

### Part A answer cues

| ID | Expected reasoning |
|---|---|
| A01 | It counts LF bytes, not application records. With the declared final-unterminated-record policy, there are two logical records. |
| A02 | 1 + 2 + 1 = 4 bytes; three code points. Display width depends on rendering; LF changes line, not a printable column. |
| A03 | Fixed search treats the dot literally; unescaped ERE dot matches one character in the applicable text context. |
| A04 | No selected lines. Distinguish 0 (selected) from 1 (no selected lines) and 2 (GNU grep error); quiet mode can mask some errors. |
| A05 | Ignore rules, hidden and binary-file handling, traversal and regex engines differ. Set and record authorized scope, not blanket ignore bypass. |
| A06 | Delimiter splitting sees the embedded comma as a separator. A declared CSV grammar recognizes quoted commas. |
| A07 | 2 × 3 = 6 matched combinations for that key. Validate uniqueness or multiplicity before joining. |
| A08 | For equal comparison keys, retain original relative order. It is not deduplication; GNU sort -s disables the last-resort whole-line comparison. |
| A09 | Three. uniq only collapses adjacent equal lines; global exact-line deduplication requires grouping equal lines first or separate seen-state. |
| A10 | The program may complete successfully without a match. Verify expected substitutions and absence of the synthetic canary separately. |
| A11 | a: count 2, sum 30, mean 15; b: count 1, sum 5, mean 5; overall sum 35, count 3, mean 35/3. Do not average group means unweighted. |
| A12 | LF, spaces and tabs may occur in pathnames. NUL cannot occur in Linux pathname bytes; pair find -print0 with xargs -0 or use -exec argument passing. |
| A13 | 4 × ceil(5/3) = 8 encoded ASCII characters, excluding wrapping or trailing LF. One padding =. Reversible encoding is not encryption. |
| A14 | Missing means no member; null is an explicit JSON value. Use has("key") plus type/value validation. False and 0 are different values. |
| A15 | It reads JSON texts separated by whitespace, including blank lines or more than one value per physical line. Validate each line, UTF-8, schema and required framing independently. |
| A16 | No. Kernel buffering is distinct from per-process retained state; sort, slurp and high-cardinality group tables can consume memory or scratch. |
| A17 | By default Bash uses the last command status. Enable pipefail and capture PIPESTATUS immediately; still apply semantic status policy. |
| A18 | A preview consumer may close after receiving enough data. A signal-related producer status is acceptable only under an explicit preview contract; not evidence of full validation. |
| A19 | Atomic namespace visibility differs from persistence after power loss. Durability needs file and directory synchronization and filesystem-specific validation; separate files are not one transaction. |
| A20 | No. Compare bytes to a trusted reference and separately verify semantics, identity and provenance. Rehashing altered bytes does not make them correct. |

### Part B answer cues

| ID | Expected reasoning / boundary |
|---|---|
| B01 | A, é, CR, LF: five bytes, four code points. CRLF is not the LF-only contract. Do not infer encoding solely from a successful decode. |
| B02 | 2×1,048,576+128=2,097,280 bytes=2.09728 MB. Physical size says nothing about record count. |
| B03 | Use tail -n 2 on the admitted path. Seekable inputs may be efficient; streams may need full consumption. Preview does not verify all records. |
| B04 | `grep -nvE '^ERROR([[:space:]]\|$)' file`; lines 1 and 3. Quote regex; report a no-match distinctly from missing input. |
| B05 | grep -Fx 'a+b' file selects literal a+b. ERE plus repeats a, so aaab matches and a+b does not. |
| B06 | grep -Ex 'req-[0-9]{1,3}' file. -x requires whole line; test valid boundaries 1 and 3 digits and four-digit negative. |
| B07 | Record cwd, version, explicit paths, ignore/hidden policy and authorized subtree. Compare explicit file search with default traversal; use scoped flags only when authorized. |
| B08 | GNU cut -f1,3 selects x and east in input order; -f3,1 still selects original order. For reordered fields use AWK on declared simple TSV. |
| B09 | With same C-locale sort order, comm -12 on one-key-per-line inputs outputs b. join matches b; duplicate pairs multiply. comm compares whole sorted lines, not keyed rows. |
| B10 | Lexical v1,v10,v2; sort -V gives v1,v2,v10. For stable keyed sort specify -s and exact key boundaries; sort -u is a separate duplicate policy. |
| B11 | Adjacent run counts 2 a, 1 b, 1 a. Sorted counts 3 a, 1 b. Global sorting changes original order. |
| B12 | LC_ALL=C tr '[:lower:]' '[:upper:]' then tr -s '_': AAAB_. Squeezing all repeats changes intended aaa. tr is character-oriented, not CSV-aware. |
| B13 | sed '/^WARN /s/slow/retry/' file; unchanged if absent and typically zero status. Use an independent expected file and count when substitutions are required. |
| B14 | For this restricted single-space format: sed -E 's/(token=)[^[:space:]]+/\1[REDACTED]/' input > private candidate. Compare full expected line, check canary absence with correct grep status, preserve raw hash; not universal secret detection. |
| B15 | NR=2, NF=2, $1=b, $2=20; $0=b:20. BEGIN before records, END after processing; default output formatting can vary with OFS. |
| B16 | Expected b:40 after strict field validation. Reject malformed numeric strings before coercion; no partial publication even if earlier lines were emitted. |
| B17 | East 3/30/10; west 1/40/40; overall 4/70/17.5 cents. Sum integer cents; specify display rounding only after aggregation. |
| B18 | ceil(17/5)=4. Argument byte limits can force more. GNU -r suppresses empty run; -0 preserves filename boundaries; check child and xargs statuses. |
| B19 | Use find within a private subtree, -type f -print0 and count NUL separators or -exec passing arguments. Prefix paths with ./, use -- where supported. A pathname inventory is not a concurrent snapshot. |
| B20 | Three: 1024,1024,2 bytes. Concatenate known chunk names in explicit order; cmp original versus reconstruction and trusted hash. Do not infer correct order from file count. |
| B21 | Display formatting can change physical lines and fields. Keep original machine-readable data separate. nl numbering modes and column implementation differ; absent native column remains pending. |
| B22 | Four bytes include NUL, A, LF, ff. strings selects printable runs by policy and may omit all here. od -An -tx1 -v provides byte inspection; xxd/hexdump native tracks pending. |
| B23 | Invalid/truncated sequence must reject; a prefix might already be output. -c may discard invalid data, violating no-silent-loss policy. Stage, check status and compare raw hash. |
| B24 | 0,4,4,4,8. Padding counts 0,2,1,0,2 respectively. Encoded overhead is not fixed for very small inputs; verify decoded bytes. |
| B25 | 6 → 4 bytes; two records if contract accepts them. Lone CR requires a defined rejection or normalization policy, not unconditional deletion. Native dos2unix/unix2dos pending. |
| B26 | One data record, two logical rows including header, three LF characters. Parser and dialect determine rows; validate header, arity, encoding and missing policy. |
| B27 | Admit specific parser version/dialect, parse a quoted multiline fixture, independently check field values and logical counts, test wrong header/width, record rejected rows and statuses. Python reference does not fulfill native track. |
| B28 | n number zero; ok boolean false; text explicit null; missing no property. jq has() distinguishes absent, type verifies expected schema. |
| B29 | `jq 'map(select(.x > 0) \| .x * 2)'` yields [4,6] for admitted numeric array. Validate type first; missing or nonnumeric fields must not silently disappear. |
| B30 | 3 events, 2 requests, 2/3 error-event fraction, 2 requests with error = 2/2. Final customer outcomes unknown. Validate strict per-line framing before aggregation. |
| B31 | Identify implementation/version (Mike Farah Go v4 vs Kislyuk jq wrapper), query/flags and output format. Test typed scalars, aliases/tags as applicable and semantic equality; comments/style may not round-trip. Both native tracks pending. |
| B32 | 4:1; reduction (2400−600)/2400=75%. A decoder can emit a prefix then fail. Bound decoded size/time, require decoder success and verify exact expected content. |
| B33 | Middle two. Validate actual timestamps, normalize timezone per contract, reject malformed records even outside the window if contract requires full input validation. |
| B34 | Header-only rejects, missing rejects, zero is valid if rest of row/batch valid, duplicate rejects entire batch. Do not interpret empty as zero; distinguish invalid row and rejected batch. |
| B35 | No. Per-key retained state grows with cardinality, not merely record length. Use bounds or partition/external sort/reduce under a reviewed design; no performance claim without measurement. |
| B36 | Default 3; pipefail 3, the rightmost nonzero. For (7,0,0), default 0 vs pipefail 7. Capture all statuses immediately with Bash array expansion and interpret expected no-match/preview separately. |
| B37 | Under private single-writer policy, cmp 0 permits removing candidate and preserving existing inode; cmp 1 differs, cmp 2 is comparison failure. Refuse unauthorized target type; no cross-filesystem fallback or durability promise. |
| B38 | 2 GiB/64 MiB=32 idealized chunks only. Actual allocation, run sizes, merge, key overhead and scratch vary; -S is not a hard RSS cap. Check free space, limits, tool version and statuses, avoid claiming exact run count. |
| B39 | Stable input/code digests, bytes, schema, versions, locale, deterministic parameters and output digest. Run ID/time in separate audit linked to digest. Trusted independent semantic oracle can reject wrong report even if its digest matches. |

### Part D answer cues

- **D01:** With last row removed: east 2/1500, west 1/800, total 3/2300 cents. All four together violate unique ID; accepted batch rows zero, rejected four; do not publish partial counts. Compare trusted previous digest and inode before/after rejection, original input hash, diagnostic status and candidate cleanup. The report content and inode together are bounded single-writer evidence, not durable storage.
- **D02:** A=2, B=2, 4 records, no duplicate IDs or missing values. Repeated text alone is permitted. Replacing the fourth ID with s1 and its label with missing produces one duplicate-ID row and one missing-label defect, but one individually invalid row and four rejected batch records (accepted zero). A=2,B=1,missing=1 across the batch. Reordering valid records leaves counts unchanged but changes source bytes/hash; stable manifest reflects the new source identity even if profile bytes match. Separate run timestamps from stable content.
- **D03:** 4 events, 3 unique requests, 2 errors, error-event fraction 2/4=50%, requests with an error 2/3 (about 66.67%), RATE_LIMIT=1, TIMEOUT=1. Total latency 100+200+150+300=750 ms, event mean 750/4=187.5 ms. No terminal outcome evidence; retries are events, not new request IDs. Malformed record outside window violates Project 03 full-input validation; reject batch, preserve previous bundle.

## 4. Part C — fixture setup and reference solutions

Run C00, C01–C08 and C09 in order in the **same Bash shell**. Do not paste fragments into a production shell. All paths after C00 are relative to the private workspace; do not substitute your own files. Each block uses explicit assertions and a short exact expected stdout. A failed assertion stops the sequence; preserve the diagnostic, correct the cause and begin in a fresh private workspace. New data may be staged but never edit originals. The public goldens were hand-calculated; the execution check compares them to actual outputs. In this exercise the learner can see the oracle; independent assessment requires a separate unseen oracle outside learner control.

### C00 — create bounded private fixtures
The setup generates all source and reference bytes locally, uses a private directory and checks the basic tool and scratch admission gates. It uses only tiny trusted generated fixtures; do not use these checks as a general admission policy for arbitrary data.

```bash
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $(id -u) != 0 ]] || { printf 'non-root required\n' >&2; exit 77; }
for tool in awk base64 cat cmp cut df find grep gzip id jq join mkdir mktemp mv od python3 rm sed sha256sum sort split stat tr uniq wc xargs zstd; do
  command -v "$tool" >/dev/null || { printf 'missing %s\n' "$tool" >&2; exit 69; }
done
free_kib=$(df -Pk "${TMPDIR:-/tmp}" | awk 'NR==2 {print $4}')
[[ $free_kib =~ ^[0-9]+$ ]] && (( free_kib >= 10240 )) || exit 75
PQ=$(mktemp -d "${TMPDIR:-/tmp}/linux-practice.XXXXXXXX")
cd -- "$PQ"
mkdir -p input/paths oracle evidence output work
printf 'one\ntwo' > input/partial.txt
printf 'A\303\251\n' > input/utf8.txt
printf 'a.b\naxb\n' > input/search.txt
printf 'user=test token=CANARY-123\n' > input/redact.txt
printf 'k L1\nk L2\n' > input/left.txt
printf 'k R1\nk R2\nk R3\n' > input/right.txt
printf 'a\nb\na\n' > input/duplicates.txt
printf 'a:10\na:20\nb:5\n' > input/amounts.txt
printf 'ab' > 'input/paths/two words'
printf 'c' > "input/paths/"$'line\nbreak'
printf 'a\r\nb\r\n' > input/crlf.txt
printf '\000\101\012\377\000' > input/binary.bin
printf 'id,note\n1,"Doe, Jane"\n2,"line\nbreak"\n' > input/quoted.csv
printf 'id,note\n1,"unterminated\n' > input/bad.csv
printf '{"ok":false}\n{"ok":null}\n{}\n' > input/values.jsonl
printf '{"id":"r1","level":"ERROR","ms":2}\n{"id":"r1","level":"INFO","ms":4}\n{"id":"r2","level":"ERROR","ms":6}\n' > input/events.jsonl
printf '{"id":"r1"}\n\n{"id":"r2"}\n' > input/blank.jsonl
gzip -n -c input/events.jsonl > input/events.jsonl.gz
zstd -q -c input/events.jsonl > input/events.jsonl.zst
python3 - <<'PYFIX'
from pathlib import Path
p=Path('input/events.jsonl.gz').read_bytes()
Path('input/truncated.gz').write_bytes(p[:-4])
PYFIX
printf 'id\tamount\nt1\t10\nt2\t20\n' > input/valid.tsv
printf 'id\tamount\nt1\t10\nt2\t\303\n' > input/bad_encoding.tsv
printf 'id\tamount\nt1\t10\nt2\t20ms\n' > input/bad_record.tsv
printf 'id\tamount\nt1\t10\n\t20\n' > input/missing_key.tsv
printf 'id\tamount\nt1\t10\nt2\t21\n' > input/wrong_total.tsv
printf 'user=test token=[REDACTED]\n' > oracle/redact.txt
printf 'k L1 R1\nk L1 R2\nk L1 R3\nk L2 R1\nk L2 R2\nk L2 R3\n' > oracle/join.txt
printf 'a:2:30\nb:1:5\n' > oracle/aggregate.txt
printf 'a\nb\n' > oracle/normalized.txt
printf '[false,null,true]\n' > oracle/values.json
printf '{"events":3,"errors":2,"requests":2,"sum_ms":12}\n' > oracle/events.json
printf 'count\tamount\n2\t30\n' > oracle/report.tsv
find input oracle -type f -print0 | sort -z | xargs -0 -r sha256sum > evidence/original.sha256
printf 'C00: ready\n'
```

Expected stdout (exact):

```text
C00: ready
```

### C01 — record and byte inspection

Expected `one` (3)+LF (1)+`two` (3)=7. Under the declared text contract AWK recognizes the final unterminated record. UTF-8 A (1)+é (2)+LF (1)=4.

```bash
[[ $(wc -c < input/partial.txt) -eq 7 ]]
[[ $(wc -l < input/partial.txt) -eq 1 ]]
[[ $(awk 'END {print NR}' input/partial.txt) -eq 2 ]]
[[ $(wc -c < input/utf8.txt) -eq 4 ]]
hex=$(od -An -tx1 -v input/utf8.txt | tr -d ' \n')
[[ $hex == 41c3a90a ]]
printf 'C01: bytes=7 LF=1 records=2 UTF8=4 hex=%s\n' "$hex"
```

Expected stdout (exact):

```text
C01: bytes=7 LF=1 records=2 UTF8=4 hex=41c3a90a
```

### C02 — search status and redaction

The restricted synthetic grammar makes this replacement verifiable. No-match status is expected only for the canary check; errors must fail. This is not a general secret scanner.

```bash
[[ $(grep -Fc 'a.b' input/search.txt) -eq 1 ]]
[[ $(grep -Ec 'a.b' input/search.txt) -eq 2 ]]
if grep -F 'absent' input/search.txt > work/search.none; then exit 1; else no=$?; fi
if grep -F 'a' input/not-present.txt > work/search.missing 2> evidence/search.err; then exit 1; else missing=$?; fi
[[ $no == 1 && $missing == 2 ]]
sed -E 's/(token=)[^[:space:]]+/\1[REDACTED]/' input/redact.txt > work/redacted.txt
cmp -s oracle/redact.txt work/redacted.txt
if grep -F 'CANARY-123' work/redacted.txt >/dev/null; then exit 1; else rc=$?; fi
[[ $rc == 1 ]]
printf 'C02: literal=1 ERE=2 no-match=1 missing=2 canary-absent\n'
```

Expected stdout (exact):

```text
C02: literal=1 ERE=2 no-match=1 missing=2 canary-absent
```

### C03 — joins, deduplication and aggregates

Two left × three right records = six combinations. Expected a count 2 sum 30; b count 1 sum 5. This AWK demonstration uses bounded trusted inputs; for arbitrary inputs validate exact grammar, amount bounds and record count before aggregation.

```bash
join --check-order input/left.txt input/right.txt > work/join.txt
cmp -s work/join.txt oracle/join.txt
[[ $(wc -l < work/join.txt) -eq 6 ]]
[[ $(uniq input/duplicates.txt | wc -l) -eq 3 ]]
[[ $(sort input/duplicates.txt | uniq | wc -l) -eq 2 ]]
awk -F: 'NF!=2 || $2 !~ /^[0-9]+$/ {bad=1; next} {n[$1]++; sum[$1]+=$2} END {if(bad)exit 65; for(k in n)printf "%s:%d:%d\n",k,n[k],sum[k]}' input/amounts.txt | sort > work/aggregate.txt
cmp -s work/aggregate.txt oracle/aggregate.txt
printf 'C03: join=6 adjacent=3 global=2 a=30 b=5 total=35\n'
```

Expected stdout (exact):

```text
C03: join=6 adjacent=3 global=2 a=30 b=5 total=35
```

### C04 — filenames, normalization, binary and Base64

NUL inventory and independent exact path comparison. For the five binary bytes, 2+2+1=5, Base64 4×ceil(5/3)=8. The normalized candidate is not the original; raw bytes remain intact.

```bash
find input/paths -type f -print0 | sort -z > work/paths.nul
[[ $(tr -cd '\000' < work/paths.nul | wc -c) -eq 2 ]]
python3 - <<'PYVERIFY'
from pathlib import Path
names=Path('work/paths.nul').read_bytes().split(b'\0')
assert names == [b'input/paths/line\nbreak', b'input/paths/two words', b'']
assert sum(Path(x.decode()).stat().st_size for x in names[:-1])==3
PYVERIFY
# This controlled fixture is known CRLF-only. No blanket deletion on unknown input.
sed 's/\r$//' input/crlf.txt > work/normalized.txt
cmp -s work/normalized.txt oracle/normalized.txt
[[ $(wc -c < input/crlf.txt) -eq 6 && $(wc -c < work/normalized.txt) -eq 4 ]]
split -b 2 -d -a 2 input/binary.bin work/chunk.
cat work/chunk.00 work/chunk.01 work/chunk.02 > work/rebuilt.bin
cmp -s work/rebuilt.bin input/binary.bin
[[ $(wc -c < work/chunk.02) -eq 1 ]]
base64 -w 0 input/binary.bin > work/encoded.txt
[[ $(wc -c < work/encoded.txt) -eq 8 ]]
base64 -d work/encoded.txt > work/decoded.bin
cmp -s work/decoded.bin input/binary.bin
printf 'C04: paths=2 bytes=3 CRLF=6 LF=4 chunks=2,2,1 base64=8\n'
```

Expected stdout (exact):

```text
C04: paths=2 bytes=3 CRLF=6 LF=4 chunks=2,2,1 base64=8
```

### C05 — quoted CSV (reference, not native track)

The supplied Python reference confirms the known dialect and expected logical records. Do not infer complete CSV conformance from strict=True; exact header, widths and semantic checks remain separate. Repeat the required native Lab 05 track with admitted csvkit or Miller; this example alone cannot pass it.

```bash
[[ $(wc -l < input/quoted.csv) -eq 4 ]]
[[ $(sed -n '2p' input/quoted.csv | cut -d, -f2) == '"Doe' ]]
python3 - <<'PYCSV'
import csv
from pathlib import Path
with Path('input/quoted.csv').open(encoding='utf-8',newline='') as f:
    rows=list(csv.reader(f,strict=True))
assert rows==[['id','note'],['1','Doe, Jane'],['2','line\nbreak']]
try:
    with Path('input/bad.csv').open(encoding='utf-8',newline='') as f:
        list(csv.reader(f,strict=True))
except csv.Error:
    pass
else:
    raise SystemExit('malformed CSV accepted')
PYCSV
printf 'C05: LF=4 data-rows=2 quoted-values-correct malformed-rejected\n'
```

Expected stdout (exact):

```text
C05: LF=4 data-rows=2 quoted-values-correct malformed-rejected
```

### C06 — JSON values and JSONL framing

Three events, two request IDs, two error events and latency 2+4+6=12. The blank line causes a runtime failure after one valid prefix in the tested jq 1.7 single-invocation mode. Neither ordinary parsing nor this raw-line example alone proves strict JSONL schema, duplicate-member or encoding validity. Do not publish the prefix.

```bash
jq -cs 'map(if has("ok") then .ok else true end)' input/values.jsonl > work/values.json
cmp -s work/values.json oracle/values.json
# The admitted fixture has known schema and UTF-8; this filter is not a full schema validator.
jq -cs '{events:length, errors:map(select(.level=="ERROR"))|length, requests:map(.id)|unique|length, sum_ms:map(.ms)|add}' input/events.jsonl > work/events.json
cmp -s work/events.json oracle/events.json
if jq -Rnc 'inputs | fromjson' input/blank.jsonl > work/blank.prefix 2> evidence/blank.err; then exit 1; else blank_rc=$?; fi
[[ $blank_rc == 5 && $(wc -l < work/blank.prefix) -eq 1 ]]
printf 'C06: false-null-missing distinct events=3 errors=2 requests=2 latency=12 blank-status=%s\n' "$blank_rc"
```

Expected stdout (exact):

```text
C06: false-null-missing distinct events=3 errors=2 requests=2 latency=12 blank-status=5
```

### C07 — compressed streams and integrity

Measure the observed sizes using the saved evidence, compute original/compressed ratio and percentage change; no universal ratio guarantee. The gzip footer truncation can leave readable decoded bytes but is still a failed stream. These tiny controlled inputs do not establish safe decompression of arbitrary untrusted archives.

```bash
gzip -dc input/events.jsonl.gz > work/gzip.decoded
zstd -q -dc input/events.jsonl.zst > work/zstd.decoded
cmp -s work/gzip.decoded input/events.jsonl
cmp -s work/zstd.decoded input/events.jsonl
if gzip -dc input/truncated.gz > work/truncated.prefix 2> evidence/gzip.err; then exit 1; else dec_rc=$?; fi
[[ $dec_rc != 0 ]]
[[ $(wc -c < input/events.jsonl) -gt 0 ]]
# Report measured compressed sizes in your own journal, not a fixed codec promise.
wc -c input/events.jsonl input/events.jsonl.gz input/events.jsonl.zst > evidence/volumes.txt
printf 'C07: gzip-and-zstd-byte-identical truncated-rejected\n'
```

Expected stdout (exact):

```text
C07: gzip-and-zstd-byte-identical truncated-rejected
```

### C08 — four-failure pipeline and safe decision

Two valid rows total 30; all three invalid fixtures fail the validator with 65. The injected producer emits the entire correct source then fails with 7; the consumer can still exit 0 and produce correct bytes. The status gate must reject it even though the independent comparison reports 0. A different valid input sums to 31, not the expected 30; the execution succeeds but the semantic gate rejects the candidate. This uses a fixed golden for a fixed practice contract, not a claim that the different valid dataset is intrinsically invalid. This is a small single-writer controlled-workspace exercise, not a general publisher; use Lab 08/Project 01 for more complete controls, diagnostic failure, resource and collision tests. The pipeline status vector is overall, producer, AWK.

```bash
# Supplied strict validator for this tiny declared ASCII TSV grammar.
cat > work/validate.py <<'PYVALID'
import re,sys
from pathlib import Path
b=Path(sys.argv[1]).read_bytes()
try:
    if len(b)>65536 or not b.endswith(b'\n'): raise ValueError
    text=b.decode('utf-8',errors='strict')
    lines=text[:-1].split('\n')
    if lines[0]!='id\tamount' or not 1<=len(lines)-1<=100: raise ValueError
    seen=set()
    for line in lines[1:]:
        if not re.fullmatch(r't[0-9]{1,3}\t(?:0|[1-9][0-9]{0,3})',line): raise ValueError
        ident,amount=line.split('\t')
        if ident in seen: raise ValueError
        seen.add(ident)
except (UnicodeError,ValueError):
    print('invalid bounded TSV',file=sys.stderr); sys.exit(65)
sys.stdout.buffer.write(b)
PYVALID
# Private output directory created in C00, single writer; target absent or owned regular file.
target=output/report.tsv
[[ ! -e $target && ! -L $target ]]
produce() {
  python3 work/validate.py "$1" || return "$?"
  if [[ $2 == fail ]]; then return 7; fi
}
# Demonstration: explicitly disable errexit only for immediate status capture.
# Validation and AWK output may be partial; stage is not the published file.
attempt() {
  local src=$1 mode=$2 stage rc oracle_rc
  local -a snap
  stage=$(mktemp output/.stage.XXXXXXXX) || return 75
  set +e
  produce "$src" "$mode" 2> "evidence/${src##*/}.${mode}.err" | awk -F '\t' 'NR>1{n++;s+=$2} END {printf "count\tamount\n%d\t%d\n",n,s}' > "$stage"
  snap=( "$?" "${PIPESTATUS[@]}" )
  set -e
  if cmp -s "$stage" oracle/report.tsv; then oracle_rc=0; else oracle_rc=$?; fi
  if ! printf '%s | oracle=%s\n' "${snap[*]}" "$oracle_rc" >> evidence/pipeline-statuses.txt; then
    rm -- "$stage" || return 74
    return 74
  fi
  if [[ ${snap[*]} != '0 0 0' || $oracle_rc != 0 ]]; then
    rm -- "$stage" || return 74
    return 65
  fi
  if [[ -L $target || ( -e $target && ! -f $target ) ]]; then rm -- "$stage" || return 74; return 73; fi
  if [[ -f $target ]]; then
    if cmp -s "$stage" "$target"; then rm -- "$stage" || return 74; return 0; else rc=$?; fi
    if [[ $rc != 1 ]]; then rm -- "$stage" || return 74; return 74; fi
  fi
  if ! mv --no-copy -T -- "$stage" "$target"; then rm -- "$stage" || return 74; return 74; fi
}
# Functions are called as conditional tests, so do not rely on implicit errexit
# for critical operations. This public demonstration assumes owned paths and no
# concurrent writer; diagnostic and cleanup operations are explicitly checked.
# Disk exhaustion, collisions and interrupted writes are not tested here.
attempt input/valid.tsv ok
cmp -s "$target" oracle/report.tsv
before=$(sha256sum -- "$target")
inode=$(stat -c '%d:%i' -- "$target")
for src in bad_encoding bad_record missing_key; do
  if attempt "input/$src.tsv" ok; then exit 1; else rc=$?; fi
  [[ $rc == 65 && $(sha256sum -- "$target") == "$before" && $(stat -c '%d:%i' -- "$target") == "$inode" ]]
done
if attempt input/valid.tsv fail; then exit 1; else rc=$?; fi
[[ $rc == 65 && $(sha256sum -- "$target") == "$before" && $(stat -c '%d:%i' -- "$target") == "$inode" ]]
if attempt input/wrong_total.tsv ok; then exit 1; else rc=$?; fi
[[ $rc == 65 && $(sha256sum -- "$target") == "$before" && $(stat -c '%d:%i' -- "$target") == "$inode" ]]
attempt input/valid.tsv ok
[[ $(stat -c '%d:%i' -- "$target") == "$inode" ]]
cmp -s "$target" oracle/report.tsv
[[ $(cat evidence/pipeline-statuses.txt) == $'0 0 0 | oracle=0\n65 65 0 | oracle=1\n65 65 0 | oracle=1\n65 65 0 | oracle=1\n7 7 0 | oracle=0\n0 0 0 | oracle=1\n0 0 0 | oracle=0' ]]
shopt -s nullglob
stages=(output/.stage.*)
[[ ${#stages[@]} == 0 ]]
printf 'C08: valid=2/30 five-rejections-preserved no-op-inode-preserved\n'
```

Expected stdout (exact):

```text
C08: valid=2/30 five-rejections-preserved no-op-inode-preserved
```

### C09 — original fixture and reference verification

All original and oracle hashes must match. The author harness also independently reconciles the setup ledger with the final exact file inventory and SHA-256. Keep `$PQ` for evidence; once reviewed, remove only known files and the owned workspace using your upstream safe cleanup procedure. Do not delete an arbitrary path from a copied variable.

```bash
sha256sum -c evidence/original.sha256 > evidence/checks.txt
# Count manifest entries, not diagnostic LF from arbitrary filenames.
expected=$(find input oracle -type f -printf '.' | wc -c)
[[ $expected -eq 32 ]]
printf 'C09: %s original-and-oracle hashes verified\n' "$expected"
```

Expected stdout (exact):

```text
C09: 32 original-and-oracle hashes verified
```

## 5. Independent extension — required roadmap practice

Construct a **different** tiny dataset and contract, with one independently hand-calculated accepted golden and at least these four separate failure fixtures: invalid encoding, malformed record, missing key and a producer failure after emitting valid data. The public C08 calibration is one example, not the independent answer. Use a different number of records, IDs and amounts; keep the same small resource envelope or narrower one. Write expected accepted/rejected counts and sums before running. Reject entire batch on any contract defect (unless a new, explicit owner-approved contract specifies quarantine). Preserve the previous report and original input digests in each negative case, record statuses and stage cleanup; repeat the successful run and show deterministic bytes or inode-preserving no-op. Include one additional successful-execution-but-wrong-output case to test semantic rejection. An independent reviewer must compute the oracle before seeing the implementation for summative use. Do not reuse C08 as the unseen test.

### Evidence template (copy for each task)

| Field | Learner entry |
|---|---|
| Date / question ID / attempt | |
| Source scope and tool versions | |
| Encoding, schema, bounds, rejection policy | |
| Independently predicted output/status | |
| Exact command and actual output/status | |
| Trusted expected comparison and input digest | |
| Negative case and candidate/publication disposition | |
| Misconception, correction and retest | |
| Reviewer / remaining gaps / next review | |

### Formative evaluation (author-designed, not a new mastery threshold)

Score each attempted task 0–4: 1 for correct contract and prediction, 1 for technically sound solution/explanation, 1 for independent verification or reasoned evidence, 1 for boundary/failure and safety reasoning. For purely conceptual questions, a justified counterexample or manual reasoning substitutes for execution evidence, not for a native-tool task. Record partial attempts, blocked tools and unattempted questions separately. Suggested remediation target ≥3/4 on each attempted question with no unresolved safety or correctness defect. Do not add these scores to summative results. Full module assessment remains 20/25/25/30, ≥80 overall, ≥70% per category and all applicable lab/project/mandatory gates. No score can compensate for silent loss, privacy or failed publication. Use the owner documents for exact thresholds and independent requirements.

## 6. Curriculum and practical cross-reference

| Subcategory | B questions | Key lab/bridge |
|---|---|---|
| SC01 | B01–B03 | Lab 01; byte/record semantics |
| SC02 | B04–B07 | Lab 01 and Lab 02; scoped search |
| SC03 | B08–B11 | Lab 03; joins and deterministic counts |
| SC04 | B12–B14 | Lab 02; transformation and redaction |
| SC05 | B15–B17 | Lab 03; strict aggregation |
| SC06 | B18–B21 | Lab 04; path and stream handling |
| SC07 | B22–B25 | Encoding and normalization before Lab 05 |
| SC08 | B26–B31 | Labs 05–06; format-aware parsing |
| SC09 | B32–B33 | Lab 07; compressed log analysis |
| SC10 | B34–B39 | Lab 08; safe output and reproducibility |

The three integrated cases D01–D03 prepare for the corresponding project defenses. Carry your verified command reference, dataset manifest, sanitized log report and failure-detection evidence into remote Linux administration, system-performance troubleshooting and the integrated Linux capstone. Later data engineering, software engineering, ML/AI engineering and operations reuse the same contracts and evidence principles; no new cloud, SQL, ML training or distributed-processing prerequisites introduced here.

## 7. Technical references and verification boundary

New targeted documentation search extracts (2026-12-06; consult installed-version manual before running; current online manuals may differ):

| Reference | Relevance |
|---|---|
| [GNU Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | A17, B36, C08: pipeline status and pipefail |
| [Bash variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | immediate PIPESTATUS capture |
| [GNU sort invocation](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | stable sort, keys, resource caveats |
| [GNU Coreutils FAQ](https://www.gnu.org/software/coreutils/faq/coreutils-faq.html) | sorted join fields and locale |
| [GNU base64 invocation](https://www.gnu.org/software/coreutils/manual/html_node/base64-invocation.html) | encoding and decoding |
| [Python csv documentation](https://docs.python.org/3/library/csv.html) | declared dialect, newline handling, reference only |
| [JSON Lines](https://jsonlines.org/) | per-line JSON value, UTF-8, blank line invalid |
| [jq manual](https://jqlang.org/manual/) | filters, raw input and streams; online 1.8 versus local 1.7 |

The roadmap, cheat sheet and owning lessons already register GNU grep/sed/AWK/findutils, ripgrep, iconv, RFC 4648, CSV, JSON, YAML, gzip/Zstandard, Linux rename/fsync and versioned yq documentation. Those are inherited references, not all freshly retrieved here. Actual tests are scoped to C00–C09 only; all conceptual/applied answers were checked for consistency with the roadmap, not executed as exhaustive native examples. Missing native tools, full parser conformance, complete source corroboration, platform and resource verification remain outstanding.

## 8. Author review and execution evidence

Reference runtime: Debian GNU/Linux 13.3, Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4 (20250131), jq 1.7, CPython 3.13.5, GNU gzip 1.13, Zstandard 1.5.7. The exact ten extracted Bash blocks passed `bash -n` and ran in order in a fresh private workspace as `nobody`, empty inherited environment, explicit PATH `/usr/bin:/bin`, HOME/TMPDIR, C locale and UTC, no profiles, 30-second outer timeout. All final stdout messages matched the independent predictions exactly; expected command errors were captured in evidence files and outer stderr was empty. C00 separately refused root with status 77. No packages installed, no network in execution. The original setup checksum ledger and final exact input/oracle inventory were independently reconciled: 25 input files and 7 oracle files, 32 digests matched. This does not establish hard quotas, arbitrary parser conformance or learner mastery.

| Block | Observed result | Disposition |
|---|---|---|
| C00 | Private fixture setup, root refusal separately | Passed |
| C01 | 7 bytes, 1 LF, 2 records; UTF-8 4 bytes | Passed |
| C02 | Literal 1, ERE 2, status 1 vs 2, exact redaction | Passed |
| C03 | 6 joins; adjacent 3 vs global 2; sums 30 and 5 | Passed |
| C04 | 2 paths / 3 bytes, CRLF 6→4, chunks 2/2/1, Base64 8 | Passed |
| C05 | 4 LF, 2 CSV data records, malformed quoted row rejected | Reference passed; native pending |
| C06 | False/null/missing, 3 events / 2 requests / 2 errors / sum 12; blank status 5 | Passed |
| C07 | 104-byte original, gzip 71 bytes, zstd 73 bytes; exact decoding; truncated gzip rejects | Passed |
| C08 | 2 rows / 30 cents; 5 rejections, previous output hash/inode unchanged; successful no-op | Passed |
| C09 | All 32 digests matched | Passed |

C07 measured ratios: 104/71 ≈ 1.4648:1 and reduction 33/104 ≈ 31.73% for gzip; 104/73 ≈ 1.4247:1 and reduction 31/104 ≈ 29.81% for Zstandard. These results concern only this tiny fixture and installed codecs, not performance or storage guarantees.

C08 observed pipeline vectors and independent candidate comparison (overall, producer, AWK; cmp status):

| Input/condition | Vector | Oracle cmp | Decision |
|---|---|---:|---|
| Baseline valid | 0,0,0 | 0 | Publish |
| Bad UTF-8 | 65,65,0 | 1 | Reject |
| Malformed amount | 65,65,0 | 1 | Reject |
| Missing key | 65,65,0 | 1 | Reject |
| Failed producer after complete data | 7,7,0 | 0 | Reject |
| Wrong total relative to golden | 0,0,0 | 1 | Reject |
| Baseline identical rerun | 0,0,0 | 0 | No-op |

**Correction and re-review:** Initial ten blocks passed with 31 digests. Review identified that candidate-oracle comparisons and per-case diagnostics were not separately recorded for failed pipelines. Strengthened logging and explicit cleanup-status checks, recorded independent comparison even for failed producer, and added the valid-but-wrong-total fixture. All ten revised blocks reran successfully with exact expected stdout, 32 matching digests, 5 rejection cases and root refusal. The new tests do not cover actual logging or cleanup failure injection. Clarified public fixture descriptions, table escaping and timeout limits; those prose changes do not alter executed blocks. The prior owner suites were not rerun; independent learner extension remains pending.

## 9. Mandatory review register (76 original criteria)

Reviewed = checked at question-bank design level; Mapped = referred to owner exercise, not newly executed; Bounded pass = explicitly tested/calculated; Conditional = outstanding requirement. This does not certify learner mastery or module freeze.

| # | Original review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Reviewed | Exact scheduled filename and question-bank scope. |
| 2 | Curriculum alignment | Reviewed | Roadmap §8 and prior module guides; source gap disclosed. |
| 3 | Project tree coverage | Bounded pass | Three available trees agree; 59 paths mapped, local inventory incomplete. |
| 4 | Topic completeness | Reviewed | 20 source questions, 39 applied, 8 practical, 3 integrated. |
| 5 | Technical accuracy | Bounded pass | C00–C09 and manual answers; not exhaustive. |
| 6 | Source verification | Conditional | Eight targeted references; exact earlier revision and full corroboration pending. |
| 7 | Learning sequence | Reviewed | Recall, applied, practical, integrated, independent extension. |
| 8 | Beginner accessibility | Reviewed | Prerequisite review, short predictions, answer cues. |
| 9 | Technical depth | Reviewed | Semantic reasoning, trade-offs, failure cases and defense. |
| 10 | Text and binary data accuracy | Bounded pass | A01/B01/C01/C04. |
| 11 | Character encoding accuracy | Bounded pass | A02/B01/B23, C01 and C08 bad encoding. |
| 12 | Data-volume calculation accuracy | Bounded pass | B02/B20/B24/B25, C01/C04 and volume formulas. |
| 13 | Large-file inspection | Mapped | B03 preview; no large-file execution. |
| 14 | Grep accuracy | Bounded pass | A03/A04/B04–B06/C02. |
| 15 | Regular expression accuracy | Bounded pass | A03/B05/B06 and C02 literal/ERE. |
| 16 | Shell quoting accuracy | Bounded pass | C04 NUL paths and quoted args. |
| 17 | Ripgrep accuracy | Mapped | A05/B07 and Lab 01; no new rg test. |
| 18 | Field-extraction accuracy | Bounded pass | B08/C05 quoted comma counterexample. |
| 19 | Dataset combination accuracy | Bounded pass | A07/B09/C03 six combinations. |
| 20 | Sorting accuracy | Bounded pass | B10/C03 sorted grouping. |
| 21 | Locale-dependent behavior | Bounded pass | C locale set; other locales untested. |
| 22 | Deduplication accuracy | Bounded pass | A09/B11/C03 adjacent/global. |
| 23 | Character transformation | Reviewed | B12 and C04 tr byte filtering. |
| 24 | Sed accuracy | Bounded pass | A10/B13/B14/C02/C04. |
| 25 | Safe file editing | Reviewed | No in-place source edit; staged candidates. |
| 26 | AWK processing accuracy | Bounded pass | B15 and C03 field count. |
| 27 | AWK transformation accuracy | Bounded pass | B16/C03 strict numeric example; malformed C08 validation. |
| 28 | Aggregation accuracy | Bounded pass | A11/B17/C03/C06/D01–D03. |
| 29 | Bulk-processing accuracy | Bounded pass | B18/B19/C04 and C00 inventory. |
| 30 | Filename-handling safety | Bounded pass | C04 exact unusual paths. |
| 31 | Stream splitting and formatting | Bounded pass | B20/B21/C04 split/rebuild; column pending. |
| 32 | Binary inspection accuracy | Bounded pass | B22/C01/C04 byte checks; xxd/hexdump pending. |
| 33 | Encoding-conversion accuracy | Bounded pass | B23/C08 invalid UTF-8; iconv conversion owner test not rerun. |
| 34 | Base64 accuracy | Bounded pass | A13/B24/C04 roundtrip. |
| 35 | Line-ending normalization | Bounded pass | B25/C04 known CRLF; native converters pending. |
| 36 | CSV and TSV accuracy | Bounded pass | A06/B26/C05 and C08 restricted TSV. |
| 37 | Structured CSV parsing | Conditional | C05 Python reference; csvkit/Miller pending. |
| 38 | JSON format accuracy | Bounded pass | B28/C06 admitted JSON values. |
| 39 | Jq processing accuracy | Bounded pass | B29/C06 jq transformations. |
| 40 | JSONL processing accuracy | Bounded pass | A15/B30/C06 blank rejection; full schema separate. |
| 41 | YAML processing accuracy | Conditional | B31 YAML owner track pending. |
| 42 | Yq implementation compatibility | Conditional | Both yq implementations pending. |
| 43 | Compressed-stream processing | Bounded pass | B32/C07 gzip/zstd equality and truncation. |
| 44 | Log-processing accuracy | Bounded pass | B33/C06/D03 event/request metrics; timestamps reasoned. |
| 45 | Data-validation accuracy | Bounded pass | B34/C05/C06/C08 bounded negatives. |
| 46 | Data-transformation correctness | Bounded pass | C02/C03/C06/C08 independent goldens. |
| 47 | Streaming and memory behavior | Reviewed | A16/B35; no RSS trial. |
| 48 | Pipeline failure handling | Bounded pass | A17/A18/B36/C08 vector and rejection. |
| 49 | Safe output publication | Bounded pass | A19/B37/C08 single-writer publication; race/durability untested. |
| 50 | Idempotency and reproducibility | Bounded pass | C08 exact no-op inode and hash. |
| 51 | Large-data processing | Mapped | B38 scratch estimates; no performance benchmark. |
| 52 | Data provenance accuracy | Reviewed | A20/B39/D02 stable manifest and audit. |
| 53 | Data-integrity verification | Bounded pass | C09 original and oracle hash ledger. |
| 54 | ETL project accuracy | Reviewed | D01 and C08; owner project not rerun. |
| 55 | ML dataset profiling | Reviewed | D02 label and defect reconciliation; no project rerun. |
| 56 | AI inference log-analysis project | Reviewed | D03 event/request distinction; no project rerun. |
| 57 | Command and pipeline verification | Bounded pass | Ten Bash syntax and exact output checks. |
| 58 | Platform compatibility | Conditional | Debian GNU/Bash reference only; missing native utilities. |
| 59 | Troubleshooting methodology | Reviewed | Prediction, isolate, compare, correct, retest. |
| 60 | Evidence integrity | Bounded pass | C09 and prior hash comparison; no learner evidence fabricated. |
| 61 | Practical applicability | Reviewed | Industry cases and practical handoff. |
| 62 | Practical safety and accessibility | Bounded pass | Root refusal; private bounded fixtures; no hard quotas. |
| 63 | Data protection | Bounded pass | Original hashes and published target preservation. |
| 64 | Security and privacy | Reviewed | Synthetic only, private scope, no credentials. |
| 65 | Redaction correctness | Bounded pass | C02 exact synthetic canary and golden. |
| 66 | Resource and cost awareness | Reviewed | Small resource budget, no paid infrastructure. |
| 67 | Laboratory coverage | Reviewed | All eight lab bridges; full owner suites not rerun. |
| 68 | Practical project coverage | Reviewed | Three project reasoning cases; independent work pending. |
| 69 | Supporting document coverage | Reviewed | Eight support links; this last scheduled file. |
| 70 | Prerequisite management | Conditional | Restore 01–19, satisfy native prerequisites. |
| 71 | Scope management | Reviewed | No unrelated programming, deployment or training. |
| 72 | Learning outcomes | Reviewed | Recall through independently verified reasoning. |
| 73 | Assessment coverage | Reviewed | 70 public questions and independent extension; summative separate. |
| 74 | Industry relevance | Reviewed | ETL, ML data and AI inference operations. |
| 75 | Structural consistency | Bounded pass | Exact filename/tree/labels/links/prior digests. |
| 76 | Objective fulfillment | Conditional | Scheduled generation complete; local inventory and freeze unresolved. |

## 10. Finalization and module inventory

**Final scheduled document generated; reviewed candidate, unconditional freeze withheld.** Reported schedule: 59/59 (39 lessons, 8 labs, 3 projects, 9 supporting documents). Locally available after this file: 40/59, including all labs/projects/supporting files and 20 numbered lessons (20–39). The 19 reported earlier lesson bodies (01–19) remain unavailable; restore them, verify their actual content and exact path coverage rather than regenerate or claim they were reviewed. The earlier exact reference revision is still unavailable. Verify native column, xxd, hexdump, dos2unix, unix2dos, csvcut/csvclean or Miller and both yq implementations where applicable; resolve optional extensions separately. Outstanding: exhaustive source and parser/option corroboration, cross-platform compatibility, resource isolation, concurrent-writer safety, crash durability and authenticated provenance where applicable, and actual independent learner assessment/reviewer sign-off. Do not claim production certification or readiness based on author execution.

Author decisions: question IDs, additional applied/practical/integrated cases, public fixtures, timing, formative rubric, evidence forms and answer-key organization. Original roadmap questions, independent extension, owner contracts and mastery thresholds preserved. No earlier file changed. No additional scheduled file exists in this module. Next action before unconditional freeze: restore and review missing lessons, complete outstanding native/source/platform checks and learner evidence; do not advance to a new module without learner instruction.
