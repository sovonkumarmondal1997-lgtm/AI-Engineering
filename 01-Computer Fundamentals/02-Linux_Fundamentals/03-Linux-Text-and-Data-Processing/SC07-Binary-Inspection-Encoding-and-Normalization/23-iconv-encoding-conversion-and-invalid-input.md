# 23 — iconv: Encoding Conversion and Invalid Input

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC07-Binary-Inspection-Encoding-and-Normalization/`  
**File:** `23-iconv-encoding-conversion-and-invalid-input.md`  
**Schedule:** 23/59 (23 of 39 numbered lessons)  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 2–3 hours including independent practice (estimate).

## 1. Curriculum context and outcomes

```text
03-Linux-Text-and-Data-Processing/
└── SC07-Binary-Inspection-Encoding-and-Normalization/
    └── 23-iconv-encoding-conversion-and-invalid-input.md
```

The complete `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` were read. Their module subtrees match exactly after removing parent indentation (72 lines including root; 59 Markdown files and 12 directories). The prompt's exact `Computer_Fundamentals(2).md` revision is not available under that name. Only the compared subtree, not equivalence of entire revisions or underlying lesson content, is established. The roadmap requires explicit source/target encodings, malformed-input rejection, reverse comparison and safe staging. Fixtures, timings, resource bounds and rubric below are designed for this lesson; prior mastery and freeze approvals are not established.

A dataset may arrive in Windows-1252, Latin-1, UTF-16 or UTF-8. Treating every file as UTF-8 can corrupt names, identifiers and training samples. `iconv` changes text representation between encodings. The engineer must establish the source encoding, preserve meaning, diagnose failures and prove that complete output is correct.

**Learning outcomes:** explain byte representations, use `-f`, `-t`, `-l` and streams; distinguish malformed, incomplete and unrepresentable text; interpret BOM and locale; calculate byte sizes; verify reversible conversions; understand the dangers of lossy flags and limitations of UTF-8 identity conversion; build a bounded, fail-closed synthetic intake workflow.

**Prerequisite diagnostic:** Interpret `41 c3 a9 0a` (A, é, LF; four bytes, three scalar values); explain how `>` differs from `2>`; explain why a command can succeed despite upstream failure, and why `cmp` is stronger than a visual comparison. Revisit lessons 01, 02, 08, 20, 22 and prior shell/filesystem modules if you cannot answer. Follow theory → prediction → guided command → independent oracle → negative tests → project → assessment. Defer Base64 to 24, line endings to 25, structured parsing to 26–31 and full reliable publication to 34–39. No Python, SQL or ML prerequisite; no advanced NLP or distributed processing here.

## 2. What encoding conversion means

Files store bytes. An encoding defines how text is represented by bytes/code units. Unicode code points are integers in a defined codespace; scalar values exclude surrogates. A user-perceived character can be a sequence of scalars. Display is not proof of bytes or validity. Think of transcoding as reading a message with one agreed representation and writing the same message using another; the number of bytes can change. [S04–S06]

| Text | ASCII | ISO-8859-1 | UTF-8 | UTF-16LE without BOM |
|---|---|---|---|---|
| A (U+0041) | 41 | 41 | 41 | 41 00 |
| é (U+00E9) | Not representable | e9 | c3 a9 | e9 00 |
| € (U+20AC) | Not representable | Not representable | e2 82 ac | ac 20 |
| 🙂 (U+1F642) | Not representable | Not representable | f0 9f 99 82 | 3d d8 42 de |
| LF (U+000A) | 0a | 0a | 0a | 0a 00 |

All table byte values are hexadecimal. ASCII has a 7-bit repertoire. Latin-1 maps all 256 byte values to U+0000–U+00FF, including controls. Windows-1252 differs, especially in the 80–9f range: 80 means € in Windows-1252 and U+0080 (a control) in Latin-1. A successful conversion of a mislabeled file can still be wrong. An extension, `file` heuristic, terminal preview or UTF-8 locale cannot establish source encoding.

Modern UTF-8 encodes a scalar in 1–4 bytes, with ASCII unchanged. UTF-16 uses one or two 16-bit units; byte order matters. UTF-32 uses one 32-bit code unit per scalar. U+1F642 in UTF-16 uses surrogate pair D83D DE42 (little-endian bytes 3d d8 42 de). A lone surrogate is not a scalar. [S04–S06]

### 2.1 Worked arithmetic: é

U+00E9 = 14×16 + 9 = 233 decimal. Latin-1 uses e9. UTF-8 two-byte form: `110xxxxx 10xxxxxx`. Write 233 in 11 bits `00011101001`, group `00011 | 101001`, add prefixes → `11000011 10101001` = c3 a9. Reverse: 3×64 + 41 = 233. For `Aé\n`, Latin-1 is 3 bytes and UTF-8 is 4. Growth (4−3)/3×100 = 33.33%. One LF and three scalars remain.

A hypothetical Latin-1 file of 800,000 ASCII and 200,000 high bytes yields 800,000 + 2×200,000 = 1,200,000 UTF-8 bytes (1.2 MB ≈ 1.1444 MiB), 20% growth. Worst case for this encoding pair is 2× input size; not a universal expansion bound or performance measurement. Budget for input, stage, reverse comparison and logs.

### 2.2 What transcoding is not

| Operation | Distinction |
|---|---|
| Unicode normalization | NFC/NFD changes scalar sequence according to canonical equivalence; iconv does not promise normalization [S08]. |
| Line-ending conversion | CRLF and LF are separate text/record contracts (lesson 25). |
| Structured parsing | Encoding validity does not establish CSV quoting, JSON syntax or schema. |
| Compression, Base64, encryption, hashing | Different operations with different purposes; no confidentiality from encoding conversion. |
| Encoding detection | Conversion needs declared source encoding, not a guess. |

Composed é (c3 a9) and decomposed e + combining acute (65 cc 81) may look identical. Transcoding alone does not unify them. A checksum proves byte equality against a trusted reference, not correct meaning.

## 3. Lab admission and synthetic fixtures

Use an authorized private Linux/VM/WSL guest-native workspace or isolated container, ordinary user, trusted executable path, no sudo, real logs, secrets, network or important files. Confirm permissions, free space and resource budget; proposed scratch budget 100 MiB, fixture input under 1 MiB and per-demo timeout 10 seconds in a supervised lab. Timeout does not bound memory/disk. Stop if admission fails. Do not set `GCONV_PATH` from untrusted data; glibc may load modules from that path. Check manuals/version; GNU options are not universal. [S01–S03]

Run the following Bash blocks in order in one **dedicated** lab session. `set -e` stops simple unexpected failures, expected failures are handled explicitly; it is not a general error-handling guarantee. `set -o pipefail` helps detect failed stages, `set -C` prevents ordinary redirection from clobbering existing regular files (not a universal race/link defense). Use a fresh workspace for a full repeat. `exit` stops the lab session.

<!-- T01 -->
```bash
[ "$(id -u)" -ne 0 ] || { echo 'Non-root lab required' >&2; exit 1; }
set -e
set -o pipefail
set -C
umask 077
export LC_ALL=C
unset GCONV_PATH
for t in iconv od cmp wc sha256sum mktemp mv rm rmdir mkdir df grep; do
    command -v "$t" >/dev/null || exit 1
done
df -h . >&2
lab=$(mktemp -d ./iconv-lab.XXXXXX)
cd -- "$lab"
mkdir input output oracle
printf 'A\351\n' > input/latin.txt
printf 'A\303\251\n' > oracle/latin.utf8
printf 'A\200\n' > input/windows.txt
printf 'A\342\202\254\n' > oracle/windows.utf8
printf 'A\377B\n' > input/bad.txt
printf 'A\342\202' > input/truncated.txt
printf 'A\303\251B\n' > input/unrepresentable.txt
printf '\377\376A\000\351\000\012\000' > input/utf16-bom.txt
printf '\357\273\277A\n' > input/utf8-bom.txt
printf 'A\000B\n' > input/nul.txt
printf '\300\200' > input/overlong.txt
printf '\355\240\200' > input/surrogate.txt
printf '\364\220\200\200' > input/out-of-range.txt
printf '\370\210\200\200\200' > input/five-byte.txt
printf '\364\217\277\277' > input/max-scalar.txt
printf 'A\r\n' > input/crlf.txt
printf 'caf\351\ncr\350me\n' > input/records.latin
printf 'caf\303\251\ncr\303\250me\n' > oracle/records.utf8
printf 'incorrect\n' > oracle/wrong.utf8
printf '' > input/empty.txt
sha256sum input/* > oracle/input.sha256
printf '%s\n' 'fixtures ready'
```

Expected stdout: `fixtures ready`; disk information is environment-specific stderr. The glob matches only synthetic inputs created here. The oracle files specify expected bytes independently of iconv. Keep the unique workspace path privately for eventual authorized cleanup. Do not dump raw unknown binary/control bytes to the terminal.

## 4. Syntax and how iconv works

```text
iconv -f FROM_ENCODING -t TO_ENCODING [INPUT_FILE]
iconv -l
```

| Option | Meaning / constraint |
|---|---|
| `-f` | Source encoding; declare explicitly |
| `-t` | Target encoding; follow consumer contract |
| `-l` | Supported names/aliases; list format and pairs vary |
| `-o FILE` | GNU output option; writes file, not a safe in-place operation |
| `-c` | Omit certain invalid/unconvertible data; potentially lossy |
| `//IGNORE` | GNU-family suffix; can discard data |
| `//TRANSLIT` | GNU-family suffix; approximates characters, can vary by locale |
| `-s` | POSIX suppression option; glibc CLI documents it as ignored |

Without operand, reads stdin. Normally writes stdout and diagnostics to stderr. Omitted encoding options can use locale defaults; specify both. Prefer trusted literal/allowlisted encoding names rather than shell program construction from metadata. [S01,S02]

```text
immutable source bytes
  -> decode source (reject illegal/incomplete sequence)
  -> conceptual scalar representation (not necessarily full memory buffer)
  -> encode target (reject unrepresentable scalar)
  -> stage output -> independent check -> accepted output
                       failure -> remove owned stage; preserve raw input
```

At library level `iconv_open()` sets up a conversion descriptor. `iconv()` updates input/output pointers, counts and conversion state; stateful encodings may consume shift sequences. `EILSEQ` indicates invalid data or (in strict implementations) unrepresentable output; `EINVAL` at conversion indicates an incomplete tail; `E2BIG` means insufficient output buffer. `EINVAL` at descriptor creation can mean unsupported pair. A caller must carry incomplete bytes across buffer boundaries and reject incomplete input at EOF. The library return value on success counts nonreversible conversions, not bytes; errno is not a shell exit code. CLI may emit a prefix before failure. No claim every conversion internally passes through Unicode or uses constant memory. [S03,S07]

<!-- T02 -->
```bash
iconv --version > output/version.txt
iconv -l > output/encodings.txt
grep -E '(^|[[:space:]])UTF-8(//)?([[:space:]]|$)' output/encodings.txt
```

Expected reference output `UTF-8//`. Listing format varies; inspect `output/version.txt` and local help. If GNU version option is absent, use implementation documentation. A listed alias is not proof every conversion pair works. These demonstrations target glibc Linux.

## 5. Guided correct conversions

### 5.1 Latin-1 to UTF-8 and reverse

Predict before running. `od -An -tx1` shows individual hex bytes without offsets; `cmp` compares exact bytes and returns 0 on equality. Independent oracle uses predefined bytes.

<!-- T03 -->
```bash
od -An -tx1 input/latin.txt
iconv -f ISO-8859-1 -t UTF-8 input/latin.txt > output/latin.utf8
od -An -tx1 output/latin.utf8
cmp -- output/latin.utf8 oracle/latin.utf8
iconv -f UTF-8 -t ISO-8859-1 output/latin.utf8 > output/latin.back
cmp -- input/latin.txt output/latin.back
printf 'source=%s target=%s\n' "$(wc -c < input/latin.txt)" "$(wc -c < output/latin.utf8)"
```

Expected stdout (spacing may vary):

```text
 41 e9 0a
 41 c3 a9 0a
source=3 target=4
```

A round trip verifies reversibility for this declared pair/fixture. It cannot prove correct source labeling: a wrong bijective interpretation can also round-trip. Some encodings have alternative representations or signature differences, so exact byte round trip is not universally appropriate; define semantic and byte equivalence requirements separately.

### 5.2 Same source, two interpretations

<!-- T04 -->
```bash
iconv -f WINDOWS-1252 -t UTF-8 < input/windows.txt > output/windows.utf8
iconv -f ISO-8859-1 -t UTF-8 < input/windows.txt > output/wrong-label.utf8
od -An -tx1 output/windows.utf8
od -An -tx1 output/wrong-label.utf8
cmp -- output/windows.utf8 oracle/windows.utf8
if cmp -s -- output/windows.utf8 output/wrong-label.utf8; then exit 1; else
    rc=$?; [ "$rc" -eq 1 ] || exit 1
fi
```

Expected `41 e2 82 ac 0a` vs `41 c2 80 0a`. Both succeed; only first preserves intended € under the declared Windows-1252 contract. If metadata is unknown, quarantine/seek provider clarification; never try encodings until one passes. Mixed encodings require explicit segment contracts or upstream repair.

### 5.3 BOM and byte order

A UTF-8 BOM, where used as signature, is ef bb bf (not byte order). UTF-16 may have ff fe (LE) or fe ff (BE). U+FEFF can also be content; do not strip indiscriminately. [S04–S06]

<!-- T05 -->
```bash
od -An -tx1 input/utf16-bom.txt
iconv -f UTF-16 -t UTF-8 input/utf16-bom.txt > output/utf16.utf8
iconv -f UTF-16LE -t UTF-8 input/utf16-bom.txt > output/explicit-le.utf8
iconv -f UTF-8 -t UTF-8 input/utf8-bom.txt > output/utf8-bom-copy.txt
od -An -tx1 output/utf16.utf8
od -An -tx1 output/explicit-le.utf8
od -An -tx1 output/utf8-bom-copy.txt
cmp -- output/utf16.utf8 oracle/latin.utf8
cmp -- input/utf8-bom.txt output/utf8-bom-copy.txt
```

Reference output:

```text
 ff fe 41 00 e9 00 0a 00
 41 c3 a9 0a
 ef bb bf 41 c3 a9 0a
 ef bb bf 41 0a
```

Generic UTF-16 consumed signature; explicit UTF-16LE preserved leading scalar. Identity conversion preserved UTF-8 BOM. These are observed glibc results, not universal behavior. Avoid guessing generic UTF-16 default byte order for BOM-less input. Specify endian and BOM policy based on producer/consumer contracts. Round-trip equality may change when signature handling differs.

## 6. Invalid input, target limitations and partial output

| Input bytes (hex) | Declared conversion | Cause | Correct decision |
|---|---|---|---|
| 41 ff 42 0a | UTF-8 → UTF-8 | Illegal byte ff | Reject malformed input |
| 41 e2 82 | UTF-8 → UTF-8 | Incomplete sequence at EOF | Reject; retrieve intact input |
| 41 c3 a9 42 0a | UTF-8 → ASCII | Valid é not representable in target | Choose capable target or explicitly approved loss policy |
| Any | Unknown encoding name | Unsupported configuration | Fix declaration; not evidence of bad bytes |

Capture status immediately and keep stderr separate. A correct rejection is a passing negative test. The exact diagnostic text, offset and partial output are implementation-dependent; do not parse stderr as a portable protocol. CLI 0 means success according to the implementation, nonzero means failure, not necessarily invalid source. [S01–S03]

<!-- T06 -->
```bash
for fixture in bad truncated unrepresentable; do
    target=UTF-8
    [ "$fixture" != unrepresentable ] || target=ASCII
    if iconv -f UTF-8 -t "$target" "input/$fixture.txt" \
        > "output/$fixture.partial" 2> "output/$fixture.err"; then
        printf 'unexpected success: %s\n' "$fixture" >&2; exit 1
    else
        rc=$?
        printf '%s: status=%s bytes=' "$fixture" "$rc"
        wc -c < "output/$fixture.partial"
    fi
    od -An -tx1 "output/$fixture.partial"
    rm -- "output/$fixture.partial"
done
```

Expected on glibc: each status 1, output byte 41, one byte emitted. `bad.txt` diagnostic refers to position 1 (zero-based after A); the incomplete fixture produces a different diagnostic. Partial output length is not guaranteed on other systems. No completed output may be published. Remove only the owned stage; retain original and sanitized diagnostics. Never expose real error payloads.

<!-- T07 -->
```bash
if iconv -f NO_SUCH_ENCODING_23 -t UTF-8 input/latin.txt \
    > output/unsupported.partial 2> output/unsupported.err; then
    exit 1
else
    rc=$?; printf 'unsupported configuration: status=%s\n' "$rc"
fi
rm -- output/unsupported.partial
```

Expected nonzero (1 in reference). Diagnose supported encodings before declaring content invalid.

### 6.1 Lossy options are not repair

`-c` and `//IGNORE` may drop data; `//TRANSLIT` may approximate a scalar. Deleting an identifier or separator can change meaning. A lossy export requires explicit permission, a measured/reconciled loss policy and original preservation; never use silently for dataset intake. POSIX specifies utility behavior, GNU implementations provide extensions, and actual fallback/status behavior is not identical across environments. [S01–S03,S09,S10]

<!-- T08 -->
```bash
if iconv -c -f UTF-8 -t ASCII input/unrepresentable.txt \
    > output/drop.ascii 2> output/drop.err; then rc=0; else rc=$?; fi
printf 'drop status=%s\n' "$rc"
od -An -tx1 output/drop.ascii
if iconv -f UTF-8 -t UTF-8//IGNORE input/bad.txt \
    > output/ignore.utf8 2> output/ignore.err; then rc=0; else rc=$?; fi
printf 'ignore status=%s\n' "$rc"
od -An -tx1 output/ignore.utf8
if iconv -f UTF-8 -t ASCII//TRANSLIT input/unrepresentable.txt \
    > output/translit.ascii 2> output/translit.err; then rc=0; else rc=$?; fi
printf 'translit status=%s\n' "$rc"
od -An -tx1 output/translit.ascii
```

Reference glibc 2.41 in C locale:

```text
drop status=1
 41 42 0a
ignore status=1
 41 42 0a
translit status=0
 41 3f 42 0a
```

The question mark (3f) does not equal é. A UTF-8 locale may transliterate to e (65); exact output varies. These are deliberately lossy comparison artifacts, not acceptable published data. Status 0 alone does not establish information preservation.

## 7. Strict UTF-8: critical implementation caveat

RFC 3629/Unicode exclude overlong sequences, surrogates, scalars above U+10FFFF and five-/six-byte forms. Encoding validity is separate from application policy; NUL and the highest scalar U+10FFFF are encodable, but a particular format may disallow them. [S04–S06]

| Bytes | Interpretation | Modern UTF-8 valid? |
|---|---|---|
| c0 80 | Overlong NUL | No |
| ed a0 80 | Surrogate U+D800 | No |
| f4 90 80 80 | Above U+10FFFF | No |
| f8 88 80 80 80 | Obsolete five-byte form | No |
| f4 8f bf bf | U+10FFFF (noncharacter) | Yes; policy may reject |
| 41 00 42 0a | A, NUL, B, LF | Yes; record policy may reject |

**Observed authoring limitation:** the installed glibc 2.41 `iconv -f UTF-8 -t UTF-8` accepts the out-of-range and five-byte fixtures. Therefore the same-encoding conversion is not a complete RFC 3629 validator in this environment. UTF-8→UTF-32LE rejected those cases here. Do not infer the internal cause, universal behavior or full conformance of the alternate path from these bounded tests. For production use a qualified, conformance-tested strict decoder and separate format/schema validation. This alternate path is a bounded teaching probe, not a universal strict validation guarantee.

<!-- T09 -->
```bash
for fixture in overlong surrogate out-of-range five-byte max-scalar nul; do
    if iconv -f UTF-8 -t UTF-8 "input/$fixture.txt" >/dev/null 2> "output/probe.same.$fixture.err"; then
        same=0
    else same=$?; fi
    if iconv -f UTF-8 -t UTF-32LE "input/$fixture.txt" >/dev/null 2> "output/probe.scalar.$fixture.err"; then
        scalar=0
    else scalar=$?; fi
    printf '%s identity=%s scalar=%s\n' "$fixture" "$same" "$scalar"
done
```

Observed reference output (not the definition of validity):

```text
overlong identity=1 scalar=1
surrogate identity=1 scalar=1
out-of-range identity=0 scalar=1
five-byte identity=0 scalar=1
max-scalar identity=0 scalar=0
nul identity=0 scalar=0
```

If identity rejects more invalid cases on your system, that is desirable. If the alternate path accepts any known-invalid fixture or rejects valid fixtures, stop; don't use it as a gate. Keep versions and locale in evidence. A successful round trip, terminal rendering, checksum or iconv status alone cannot prove Unicode conformance or application correctness. Independent standards-based tests are necessary.

### 7.1 Encoding conversion is not line-ending cleanup

<!-- T10 -->
```bash
iconv -f UTF-8 -t UTF-8 input/crlf.txt > output/crlf-copy.txt
iconv -f UTF-8 -t UTF-8 input/nul.txt > output/nul-copy.txt
od -An -tx1 output/crlf-copy.txt
od -An -tx1 output/nul-copy.txt
cmp -- input/crlf.txt output/crlf-copy.txt
cmp -- input/nul.txt output/nul-copy.txt
```

Expected `41 0d 0a` and `41 00 42 0a`. CRLF and NUL remain. Never dump arbitrary binary/control sequences to a terminal. Valid decoding does not establish safe display, execution or structured parsing.

## 8. Pipeline and operational safety

Never redirect onto the original source, including aliases such as hard links and symlinks: the shell may truncate before the converter opens the source. `-o` does not guarantee safe in-place editing. Keep raw input immutable; use fresh stage, trusted destination, least privilege, independent oracle, original checksum and explicit publication decision. Do not merge stderr into data. Pipeline status is necessary but not sufficient for semantic correctness.

<!-- T11 -->
```bash
if iconv -f UTF-8 -t UTF-8 input/bad.txt 2> output/pipeline.err | wc -c; then
    printf 'unexpected pipeline success\n' >&2; exit 1
else
    printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
fi
```

Expected reference output `1` followed by `pipeline=1 stages=1 0`. `wc` counted the partial prefix successfully; Bash pipefail exposed upstream failure. Expand statuses immediately before another command resets them. Without pipefail the last stage's success can mask failure. Never use a partial preview as complete validation. Lesson 36 deepens this mechanism.

| Symptom | Diagnose | Action |
|---|---|---|
| Illegal sequence | Inspect bounded bytes around offset (`od -j OFFSET -N COUNT -An -tx1`); verify metadata | Reject malformed source or identify target limitation |
| Incomplete sequence | Check final bytes and trusted transfer size/hash | Retrieve intact file; don't invent bytes |
| Mojibake (e.g. Ã©) | Check producer's encoding contract, expected bytes/scalars | Correct declared encoding; no repeated guessing |
| Unsupported pair | Inspect implementation, aliases, version and installed modules | Use authorized compatible runtime |
| Correct-looking but incorrect bytes | Compare independent oracle, BOM and counts | Reject and diagnose before publish |
| Empty successful result | Check empty-file policy | Accept only when explicitly valid |
| Partial output | Capture pipeline statuses and diagnostic separately | Discard owned partial output; preserve previous result |
| Write error / no space | Inspect destination permissions/capacity | Stop; do not fill disk to test or escalate privileges |

## 9. Mini-project: verified legacy dataset intake

**Problem:** A synthetic exporter produces two Latin-1 LF-terminated records `café` and `crème`; downstream ML intake expects UTF-8. Build a local conversion gate that keeps raw bytes, refuses incorrect results and releases only a complete verified output. No Python or ML knowledge needed. Exact oracle prepared from independently specified UTF-8 bytes. This is not a general production schema validator.

**Contract:** private single-owner workspace, fixed named fixtures, regular non-symlink nonempty source 1–4096 bytes, explicit ISO-8859-1 or UTF-8, golden expected UTF-8 bytes (no BOM), two nonempty LF-terminated records in accepted fixture, exact reverse comparison, no lossy flags, unchanged source hash, new destination in same filesystem. Before use verify alternate scalar probe against §7; the golden-byte comparison is the final correctness oracle for this tiny known dataset. A single-writer private directory is required; no concurrent attacker, external links or existing destination. Output staging anticipates lesson 37; rename does not prove durability.

```text
raw input + encoding declaration + independent oracle
   -> admit bounded source -> input checksum
   -> reject malformed UTF-8 if declared -> convert to private stage
   -> verify target bytes + scalar probe + line count + reverse bytes
   -> verify unchanged source + destination -> rename one staged output
   -> report decision and remove owned stage
```

The function is a subshell, so traps and variables are local. The application statuses 20–26 are lab-defined codes, not iconv status meanings. Explicit guards remain necessary even when Bash errexit is suppressed in conditional contexts. Cleanup is best effort on normal EXIT, not SIGKILL/power loss. `mv -T` is GNU-specific; absence check is not concurrency protection. Do not extend this function to arbitrary untrusted filenames or real data without redesign and validation.

<!-- T12 -->
```bash
convert_fixture() (
    src=$1; from=$2; expected=$3; dest=$4
    case "$src" in
        input/records.latin|input/bad.txt|input/truncated.txt|input/out-of-range.txt|input/empty.txt) ;;
        *) exit 20 ;;
    esac
    case "$from" in ISO-8859-1|UTF-8) ;; *) exit 20 ;; esac
    case "$expected" in oracle/records.utf8|oracle/wrong.utf8) ;; *) exit 20 ;; esac
    case "$dest" in output/accepted.utf8|output/rejected.utf8) ;; *) exit 20 ;; esac
    [ -f "$src" ] && [ ! -L "$src" ] && [ -s "$src" ] || exit 21
    [ -f "$expected" ] && [ ! -L "$expected" ] || exit 21
    [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 22
    size=$(wc -c < "$src") || exit 21
    [ "$size" -le 4096 ] || exit 21
    before=$(sha256sum -- "$src") || exit 21
    stage=$(mktemp -d output/.convert.XXXXXX) || exit 23
    trap 'rm -f -- "$stage/converted" "$stage/back"; rmdir -- "$stage"' EXIT
    if [ "$from" = UTF-8 ]; then
        iconv -f UTF-8 -t UTF-32LE "$src" >/dev/null || exit 24
    fi
    iconv -f "$from" -t UTF-8 "$src" > "$stage/converted" || exit 24
    iconv -f UTF-8 -t UTF-32LE "$stage/converted" >/dev/null || exit 25
    cmp -s -- "$expected" "$stage/converted" || exit 25
    lines=$(wc -l < "$stage/converted") || exit 25
    [ "$lines" -eq 2 ] || exit 25
    iconv -f UTF-8 -t "$from" "$stage/converted" > "$stage/back" || exit 25
    cmp -s -- "$src" "$stage/back" || exit 25
    after=$(sha256sum -- "$src") || exit 25
    [ "$before" = "$after" ] || exit 25
    [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 22
    mv -T -- "$stage/converted" "$dest" || exit 26
)
convert_fixture input/records.latin ISO-8859-1 oracle/records.utf8 output/accepted.utf8
cmp -- output/accepted.utf8 oracle/records.utf8
od -An -tx1 output/accepted.utf8
printf 'source=%s target=%s lines=%s\n' \
    "$(wc -c < input/records.latin)" "$(wc -c < output/accepted.utf8)" \
    "$(wc -l < output/accepted.utf8)"
```

Expected bytes `63 61 66 c3 a9 0a 63 72 c3 a8 6d 65 0a` (od may wrap by row). Latin-1: 5+6=11 bytes; UTF-8: 6+7=13 bytes; 2 LF lines, growth 2/11×100≈18.18%. Line count is a valid record count only for this declared simple format. Exact golden byte comparison proves this expected dataset, not arbitrary input semantics.

### 9.1 Negative testing and evidence

<!-- T13 -->
```bash
expect_failure() {
    want=$1; shift
    if "$@"; then printf 'unexpected acceptance\n' >&2; return 1; else rc=$?; fi
    [ "$rc" -eq "$want" ] || return 1
    printf 'rejected status=%s\n' "$rc"
}
expect_failure 24 convert_fixture input/bad.txt UTF-8 oracle/records.utf8 output/rejected.utf8
expect_failure 24 convert_fixture input/truncated.txt UTF-8 oracle/records.utf8 output/rejected.utf8
expect_failure 24 convert_fixture input/out-of-range.txt UTF-8 oracle/records.utf8 output/rejected.utf8
expect_failure 25 convert_fixture input/records.latin ISO-8859-1 oracle/wrong.utf8 output/rejected.utf8
expect_failure 21 convert_fixture input/empty.txt UTF-8 oracle/records.utf8 output/rejected.utf8
expect_failure 20 convert_fixture input/records.latin UNKNOWN oracle/records.utf8 output/rejected.utf8
expect_failure 22 convert_fixture input/records.latin ISO-8859-1 oracle/records.utf8 output/accepted.utf8
[ ! -e output/rejected.utf8 ] && [ ! -L output/rejected.utf8 ]
cmp -- output/accepted.utf8 oracle/records.utf8
sha256sum -c oracle/input.sha256
shopt -s nullglob dotglob
stages=(output/.convert.*)
[ "${#stages[@]}" -eq 0 ]
printf '%s\n' 'input integrity and failure isolation verified'
```

Expected rejection codes 24,24,24,25,21,20,22; checksums OK for all 16 original fixtures; no rejected output or stage remains; accepted result byte-identical to oracle. Negative-case diagnostics are expected. `cmp -s` nonzero means reject whether mismatch or I/O error. No multi-file transaction, race-free no-clobber or crash-durability guarantee. Retain original and prior good output on failure, diagnose and rerun in a new private attempt. Keep workspace for evidence, then remove only explicitly authorized synthetic files using upstream safe cleanup policy; no broad recursive deletion command needed. Independent learner implementation and reproduction remain pending.

## 10. Engineering applications, trade-offs and portability

| Discipline | Application | Key decision |
|---|---|---|
| Software/backend/full-stack | Read legacy data before UI or API serialization | Declare encoding and schema, not file extension |
| Data engineering | Stage vendor export as UTF-8 before structured parsing | Preserve raw bytes, manifest and rejection evidence |
| DevOps/SRE/platform | Convert authorized log copies before local diagnostics | Preserve raw evidence; minimize sensitive output |
| ML/MLOps/LLM/agent engineering | Ingest training documents, evaluation text and synthetic logs | Protect labels, identifiers and text semantics; normalization separate |
| AI infrastructure/cloud | Intake multiple data sources | Budget for expansion, verify resource use and failures before scaling |
| Distributed systems | Interoperable message boundary | Protocol-specific validity and loss policy; advanced design deferred |

Buffered conversion can avoid materializing all text but state and buffering still cost memory; disk output grows with representation. Pipe use does not guarantee constant memory. Exact reverse comparison costs additional read/write/CPU but is appropriate for these small reversible inputs. For nonbijective encodings or signature changes, use explicit semantic checks. Strict rejection trades remediation effort for data correctness. Lossy export is acceptable only with a separately authorized policy and measured loss; never silently change training data. No performance or cost savings are claimed from the calculations. Estimate space, then measure on bounded synthetic data; do not fill storage or benchmark real secrets.

GNU glibc and GNU libiconv, BSD, musl-based and minimal BusyBox environments can differ in supported pairs, `-o`, suffixes, aliases and fallback behavior. POSIX defines portable options but some error handling is implementation-dependent. Local Linux manual and version-matched tests take priority for implementation specifics, Unicode/RFC for normative validity. A UTF-8 locale does not establish file encoding; default encodings and transliteration may vary by locale. WSL uses the guest's installed tools, with filesystem differences on host mounts; VM or native guest storage is preferred. Minimal containers may omit modules and locale data. Do not use untrusted conversion modules. [S01–S03,S07,S09,S10]

If `iconv` is unavailable, trace hex fixtures by hand, consult the cited manuals, then repeat in an authorized Linux VM or compatible local environment. No new hardware or paid cloud is required. Install only from trusted distro packages with permission if necessary; no unsupported substitute such as `sed`/`tr` for general transcoding. Live mastery remains pending until actual execution. Do not claim cross-platform verification from one runtime.

## 11. Independent practice and assessment

Use fresh synthetic fixtures in a new admitted lab. Predict the bytes, status and expected counts before running. Complete independently without copying the guided result.

1. Convert Latin-1 `43 61 66 e9 0a` to UTF-8. Calculate expected bytes, count, growth and reverse check. Explain why code-point count is unchanged.
2. Create Windows-1252 byte 80. Convert with correct and incorrect labels. Explain why both may succeed; compare independent oracle and reject wrong result.
3. Create valid UTF-8 for `Aé` plus truncated three-byte sequence. Capture status and partial output, separate diagnostics and prevent publication. Explain downstream `wc` success.
4. Convert valid emoji to ASCII and UTF-8; distinguish target representability from source validity. Do not use loss flags in accepted pipeline.
5. Recreate the §7 corpus, including maximum scalar and NUL. Compare implementation against the modern UTF-8 definition; explain application policy separately.
6. Adapt the mini-project to a different two-record Latin-1 fixture and independently authored oracle, with a new destination. Demonstrate success, incorrect oracle rejection, malformed-input rejection, empty file and collision protection. Repeat in a new workspace. Prove original unchanged and explain limits.

### 11.1 Recall and troubleshooting questions (answer before consulting cues)

| Question | Answer cue |
|---|---|
| Is Unicode the same as UTF-8? | Unicode defines characters/properties/encoding forms; UTF-8 is a representation. |
| What do -f and -t mean? | Source and target encoding. |
| Why is Latin-1 a poor guessing fallback? | Every byte maps; success is not provenance. |
| Is e9 alone complete UTF-8? | No, it requires two continuation bytes. |
| Can conversion fail after writing data? | Yes; reject partial output. |
| Does -c repair data safely? | No, it can discard information. |
| What is a UTF-8 BOM? | EF BB BF, optional signature under a format contract, not byte order. |
| Does exact reverse conversion establish original encoding? | No, a wrong reversible interpretation can round-trip. |
| Why not trust UTF-8 identity conversion alone? | Reference glibc accepted two invalid sequences. |
| What do E2BIG and EINVAL mean? | Output buffer lacks space; incomplete input at conversion (unsupported pair possible at descriptor open); not shell exit codes. |
| Does valid UTF-8 prove valid JSON? | No; syntax, schema and semantics separate. |
| Why not redirect onto source? | Shell may truncate before reading; raw data destroyed. |

### 11.2 Assessment and mastery gate

| Component | Weight | Required evidence |
|---|---:|---|
| Concepts and arithmetic | 25 | Explain representations, BOM, growth and validity distinction |
| Independent conversion | 25 | Declared source, expected bytes, reverse verification |
| Failure diagnosis and compatibility | 25 | Distinguish malformed/incomplete/unrepresentable, document implementation limits |
| Safe workflow | 25 | Fresh stage, unchanged hashes, negative tests, no overwrite, reproducibility |

Proposed threshold 80/100 and at least 70% of each category, plus all safety/correctness gates. Silent loss, unsafe overwrite, incorrect output or unverified claimed conformance veto mastery regardless of score. Record version, locale, trusted source/target encoding, fixture hex, predicted and observed stdout/stderr/status, independent expected bytes, original/output hash, count, failures, resource limit and remediation. Repeat with only manuals, no AI/copied solution, and explain every command. Learner assessment remains pending. Carry encoding-contract and byte-oracle evidence into lessons 25–31, Labs 05–08, Projects 01–03 and later engineering disciplines; do not replace original lab/project files. Next scheduled lesson: `24-base64-encoding-decoding-and-why-it-is-not-encryption.md`.

## 12. Technical source register

Targeted online research consulted 2026-12-05. Sources corroborate major concepts, not every possible implementation/version or conversion pair. References in this file are authored summaries, with no claim of external certification.

| ID | Source | Verified scope |
|---|---|---|
| S01 | [Linux iconv(1)](https://man7.org/linux/man-pages/man1/iconv.1.html) | CLI options, stdout, status, suffixes and GCONV_PATH (opened) |
| S02 | [POSIX iconv(1p), 2017 edition mirror](https://man7.org/linux/man-pages/man1/iconv.1p.html) | Utility interface, locale, -c/-s and implementation behavior (opened) |
| S03 | [Linux iconv(3)](https://man7.org/linux/man-pages/man3/iconv.3.html) | State, errno, nonreversible counts, implementation differences (opened) |
| S04 | [RFC 3629 §§3–6,10](https://www.rfc-editor.org/rfc/rfc3629.html) | UTF-8 grammar, scalar limits, invalid sequences, BOM/security (opened) |
| S05 | [Unicode Consortium UTF FAQ](https://www.unicode.org/faq/utf_bom.html) | UTF forms, byte order, BOM (opened) |
| S06 | [Unicode Standard v17 Chapter 2](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-2/) | Encoding forms and BOM context (search extract) |
| S07 | [Linux iconv_open(3)](https://man7.org/linux/man-pages/man3/iconv_open.3.html) | Conversion descriptor and unsupported pairs (opened) |
| S08 | [Unicode UAX #15](https://www.unicode.org/reports/tr15/) | Normalization distinct from transcoding (search extract) |
| S09 | [GNU libiconv project](https://www.gnu.org/software/libiconv/) | Alternative implementation and transliteration (search extract) |
| S10 | [Red Hat engineering analysis of glibc iconv error paths](https://developers.redhat.com/blog/2021/04/23/solving-the-mystery-of-hanging-character-set-conversions-in-glibcs-iconv-utility) | Historical implementation-specific error handling (search extract; not current defect evidence) |

Cross-check groups: S01/S02 CLI, S03/S07 library, S04/S05/S06 validity and BOM, S01/S03/S09/S10 loss and implementation behavior. Windows-1252 mapping and byte arithmetic independently checked via Python codecs during authoring, not a learner dependency. Identity-conversion caveat is local test evidence contrasted with the normative grammar, not an attribution to a particular upstream bug. No source audit determined its internal cause. No universal conformance claim for alternative path.

## 13. Controlled execution and calculation verification

**Reference environment:** Debian GNU/Linux 13, x86_64, glibc iconv 2.41 (Debian 2.41-12+deb13u3), Bash 5.2.37, GNU Coreutils 9.7, C locale; independent oracle Python 3.13.5. A fresh private temporary directory was owned by the non-root `nobody` user. Actual 13 Bash blocks extracted from this Markdown were executed in sequence in one dedicated Bash session, isolated from user data, with restricted PATH, clean environment, no profile, no network or installation, and a 12-second whole-session timeout. The harness stops on unexpected failure and compares each block stdout with an independently specified whitespace-normalized expected string; code guards, separate artifact bytes and SHA-256 comparisons also checked. Harness returned 0. This is bounded authoring evidence, not the learner's machine or a full resource/conformance test.

| Block | Test | Result | Observed stdout (normalized) |
|---|---|---|---|
| T01 | Fixture admission and creation | PASS | `fixtures ready` |
| T02 | Tool list | PASS | `UTF-8//` |
| T03 | Latin-1 conversion and reverse | PASS | `41 e9 0a 41 c3 a9 0a source=3 target=4` |
| T04 | Windows-1252 vs Latin-1 | PASS | `41 e2 82 ac 0a 41 c2 80 0a` |
| T05 | UTF-16 and BOM | PASS | `ff fe 41 00 e9 00 0a 00 41 c3 a9 0a ef bb bf 41 c3 a9 0a ef bb bf 41 0a` |
| T06 | Three strict rejection cases | PASS | `bad: status=1 bytes=1 41 truncated: status=1 bytes=1 41 unrepresentable: status=1 bytes=1 41` |
| T07 | Unsupported configuration | PASS | `unsupported configuration: status=1` |
| T08 | Lossy flag observations | PASS | `drop status=1 41 42 0a ignore status=1 41 42 0a translit status=0 41 3f 42 0a` |
| T09 | Six-case validity matrix | PASS | `overlong identity=1 scalar=1 surrogate identity=1 scalar=1 out-of-range identity=0 scalar=1 five-byte identity=0 scalar=1 max-scalar identity=0 scalar=0 nul identity=0 scalar=0` |
| T10 | CRLF and NUL preservation | PASS | `41 0d 0a 41 00 42 0a` |
| T11 | Failed producer status | PASS | `1 pipeline=1 stages=1 0` |
| T12 | Golden project output | PASS | `63 61 66 c3 a9 0a 63 72 c3 a8 6d 65 0a source=11 target=13 lines=2` |
| T13 | Seven rejection cases, hashes, cleanup | PASS | `rejected status=24,24,24,25,21,20,22; 16 fixture checksum OK lines; input integrity and failure isolation verified` |

Expected negative diagnostics were captured in each fixture-specific stderr log. T13 stderr: illegal sequence at position 1; incomplete character/shift sequence at end of buffer; illegal sequence at position 0. T01 stderr is disk information. Other block-level stderr empty; command-specific logs remain distinct. T09 PASS means observations matched the reference expectations, including two invalid identity acceptances; **not** that identity is conformant. No run used root privileges for the lesson commands.

**Independent checks (all passed):** project raw bytes and published UTF-8 independently encoded from café/crème using Python codecs; Windows-1252 and Latin-1 outputs independently computed and compared; Latin-1 simple output compared to independent UTF-8 oracle; all six validity cases checked using Python strict UTF-8 decoding; all five rows of representation table verified for UTF-8/UTF-16LE; all 16 fixture hashes recomputed independently; no rejected destination or staging directory remained. Seven project rejection codes matched exactly. All tested arithmetic: 233 decimal, 1,200,000/1,048,576≈1.1444 MiB, 33.33% and 18.18%. The 20% growth calculation follows directly from 200,000 additional bytes per 1,000,000 bytes. No measured performance claim.

**Correction and re-review:** initial roadmap-level suggestion of UTF-8→UTF-8 validation was narrowed after the out-of-range and five-byte acceptance was observed. Added standards-based validity matrix, UTF-32LE probe and explicit golden byte check; reran all 13 Markdown blocks with independent codec/hash assertions. Corrected fixture-count statement to 16 based on actual inventory. No remaining failed assertions in the bounded suite. Unknown versions, architecture behavior, all encoding aliases, large files, crash recovery, exhaustive malformed sequences and learner exercises are not verified.

## 14. Mandatory quality review and freeze status

The attached prompt's 76 module-level criteria are retained as an applicability register; other-file requirements are out of scope, not falsely passed. A bounded pass is specific to the recorded environment and fixtures. The review is internal, not an independent external certification.

| # | Original criterion | Status | Basis / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Entire lesson; exact upstream revision and exhaustive verification pending. |
| 2 | Curriculum alignment | Verified structure | §1 exact target subtree; upstream bodies unavailable. |
| 3 | Project tree coverage | Verified structure | §1 module inventory matched; only target file generated. |
| 4 | Topic completeness | Addressed | §§2–11 all target concepts, examples and assessment. |
| 5 | Technical accuracy | Conditional | §§2–9,13; bounded tests, implementation-dependent conformance caveat. |
| 6 | Source verification | Conditional | §12 cross-checked primary sources; exhaustive verification pending. |
| 7 | Learning sequence | Addressed | §1 progression and §11 independent practice. |
| 8 | Beginner accessibility | Addressed | §2 beginner analogy and worked arithmetic. |
| 9 | Technical depth | Addressed | §§4–9 library mechanism, failure modes and implementation-specific checks. |
| 10 | Text and binary data accuracy | Bounded pass | §2, T03–T05, T09–T10. |
| 11 | Character encoding accuracy | Bounded pass | §§2,5–7; independent codecs and validity matrix. |
| 12 | Data-volume calculation accuracy | Bounded pass | §§2,9,13 arithmetic checked. |
| 13 | Large-file inspection | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 14 | Grep accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 15 | Regular expression accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 16 | Shell quoting accuracy | Addressed | §§3–9 quoted fixed operands; no eval. |
| 17 | Ripgrep accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 18 | Field-extraction accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 19 | Dataset combination accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 20 | Sorting accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 21 | Locale-dependent behavior | Addressed | §§3,6,10 C locale; other locale behavior not exhaustively tested. |
| 22 | Deduplication accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 23 | Character transformation | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 24 | Sed accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 25 | Safe file editing | Bounded pass | §§8–9, T12–T13 source preserved and collision rejected. |
| 26 | AWK processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 27 | AWK transformation accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 28 | Aggregation accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 29 | Bulk-processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 30 | Filename-handling safety | Addressed | §§3,9 fixed allowlisted paths; no arbitrary bulk operations. |
| 31 | Stream splitting and formatting | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 32 | Binary inspection accuracy | Bounded pass | §§5–7 od used for inspection; full binary inspection owned by 22. |
| 33 | Encoding-conversion accuracy | Bounded pass | T03–T10, T12–T13; version-specific identity limitation documented. |
| 34 | Base64 accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 35 | Line-ending normalization | Bounded pass | T10 preservation only; normalization owned by 25. |
| 36 | CSV and TSV accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 37 | Structured CSV parsing | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 38 | JSON format accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 39 | Jq processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 40 | JSONL processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 41 | YAML processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 42 | Yq implementation compatibility | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 43 | Compressed-stream processing | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 44 | Log-processing accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 45 | Data-validation accuracy | Bounded pass | §§7,9; golden fixture validation, not general schema validation. |
| 46 | Data-transformation correctness | Bounded pass | T03–T05, T12–T13 exact bytes and reverse. |
| 47 | Streaming and memory behavior | Addressed | §§4,10 buffering caveat; no memory benchmark. |
| 48 | Pipeline failure handling | Bounded pass | T06,T11,T13. |
| 49 | Safe output publication | Bounded pass | T12–T13 single-writer staging; no crash durability claim. |
| 50 | Idempotency and reproducibility | Addressed | Fresh reruns defined; no blanket idempotency guarantee. |
| 51 | Large-data processing | Addressed | §§2,10 expansion and bounded work; large workloads deferred. |
| 52 | Data provenance accuracy | Addressed | §§5,11 source label and evidence; full manifest lesson deferred. |
| 53 | Data-integrity verification | Bounded pass | T13 and independent hash checks, byte oracle. |
| 54 | ETL project accuracy | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 55 | ML dataset profiling | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 56 | AI inference log-analysis project | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 57 | Command and pipeline verification | Bounded pass | 13/13 blocks and separate checks in §13. |
| 58 | Platform compatibility | Conditional | §10 implementation differences; other platforms not execution-tested. |
| 59 | Troubleshooting methodology | Addressed | §8 diagnosis and recovery table. |
| 60 | Evidence integrity | Addressed | §§6–7,11–13 observed vs expected, estimates and pending activities separated. |
| 61 | Practical applicability | Addressed | §§5–9,11 guided and independent practice. |
| 62 | Practical safety and accessibility | Addressed | §§3,8–10 admitted private ordinary-user lab and alternatives. |
| 63 | Data protection | Bounded pass | T13 input checksum and no overwrite; no general race/crash claim. |
| 64 | Security and privacy | Addressed | §§3,6–10 synthetic-only, trusted tools, diagnostic separation. |
| 65 | Redaction correctness | Out of scope | Owned by another numbered lesson or integrated module deliverable. |
| 66 | Resource and cost awareness | Addressed | §§2,3,10 budget and no unnecessary expenses. |
| 67 | Laboratory coverage | Addressed for target | §11 handoff; original lab files not generated in this turn. |
| 68 | Practical project coverage | Addressed for target | §9 mini-project; original projects separately scheduled. |
| 69 | Supporting document coverage | Out of scope | Original supporting files are separately scheduled; this file supplies evidence guidance. |
| 70 | Prerequisite management | Addressed | §1 entry diagnostic, §11 handoff; upstream mastery unverified. |
| 71 | Scope management | Addressed | §1 boundaries; no unrelated lessons generated. |
| 72 | Learning outcomes | Addressed | §§1,11 observable outcomes. |
| 73 | Assessment coverage | Addressed | §11 independent exercises, recall and rubric; learner evidence pending. |
| 74 | Industry relevance | Addressed | §10 discipline-specific applications and engineering tradeoffs. |
| 75 | Structural consistency | Verified structure | §1 exact filename/path and tree preserved. |
| 76 | Objective fulfillment | Conditional | Target candidate created and bounded checks passed; freeze constraints remain. |

**Final disposition:** reviewed lesson candidate, unconditional freeze **withheld**. Outstanding: exact upstream reference revision and underlying upstream lesson/approval evidence; exhaustive research and cross-platform/encoding-pair tests; observed nonconforming identity conversion (explicitly documented and not used as a strict validity gate); complete formal conformance test for alternate path not performed; learner mastery pending. The golden-byte oracle makes the mini-project deliberately bounded, not a generic production validator. Lab datasets, 4096-byte intake limit, suggested study time and scoring policy are author-designed choices. No previous or next files modified. Freeze requires resolution or explicit authorized acceptance of applicable limitations; no silent waiver.
