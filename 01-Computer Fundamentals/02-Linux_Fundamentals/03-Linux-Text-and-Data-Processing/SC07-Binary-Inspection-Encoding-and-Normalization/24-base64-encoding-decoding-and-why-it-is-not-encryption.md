# 24 — Base64 Encoding, Decoding, and Why It Is Not Encryption

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC07-Binary-Inspection-Encoding-and-Normalization/`  
**File:** `24-base64-encoding-decoding-and-why-it-is-not-encryption.md`  
**Scheduled position:** 24/59 (24th of 39 numbered lessons).  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 90–150 minutes, plus independent practice and remediation (planning estimate).

## 1. Curriculum alignment and learning contract

This lesson expands the exact File 24 entry in the attached `03-Linux-Text-and-Data-Processing(2).md`, using the design and review requirements in `Pasted text(20261204-222516).txt`. The 59-file module subtree matches both attachments and the available `Computer_Fundamentals(20261204-222049).md` after removing parent indentation. The prompt's specifically named `Computer_Fundamentals(2).md` is not available; the available revision is a structural corroboration, not proof of identical upstream lesson contents. The roadmap itself is a conditional candidate. Prior lessons' generation is not proof of learner mastery or freeze approval. No prior file is revised here.

```text
03-Linux-Text-and-Data-Processing/
└── SC07-Binary-Inspection-Encoding-and-Normalization/
    ├── 22-strings-od-xxd-and-hexdump-binary-inspection.md
    ├── 23-iconv-encoding-conversion-and-invalid-input.md
    ├── 24-base64-encoding-decoding-and-why-it-is-not-encryption.md  ← this lesson
    └── 25-dos2unix-unix2dos-and-line-ending-normalization.md
```

### 1.1 Prerequisites and entry diagnostic

| Reuse | Check before proceeding |
|---|---|
| Stage 0 number systems, bytes and digital data | Convert `0x41` to 65 and `01000001`; explain why 8 bits form one byte. |
| Stage 1 overview and Module 01 shell, streams, quoting and status | Explain why `printf '%s' 'ABC'` differs from `printf '%s\n' 'ABC'`; distinguish stdout and stderr. |
| Module 02 integrity and storage | Explain what `cmp` proves and why a trusted expected checksum is necessary. |
| Lessons 01–02, 20 and 22 | Distinguish bytes, LF, record counts, arbitrary chunks and hex inspection. |
| Lesson 23 encoding conversion | Explain why changing character encoding differs from wrapping arbitrary bytes in printable ASCII. |

If a check fails, revisit the owning topic, then retest. No Python, cryptography implementation, cloud or paid compute is required. This lesson teaches encoding and bounded safe transport, not cryptographic protocol design, authentication, JSON parsing, distributed storage or advanced streaming implementation. Later File 25 owns line-ending normalization; Files 26–31 own structured parsers; Files 34–39 own full pipeline validation, memory, failure propagation, publication and provenance.

### 1.2 Outcomes and sequence

By the end, independently explain the 64-symbol alphabet, map 24 bits to four six-bit values, derive padding and size, encode/decode binary data, distinguish standard and URL-safe alphabets, verify exact reconstruction, reject invalid/noncanonical input, and explain why a successful decode is neither confidentiality nor authenticity. Follow theory → hand calculation → guided commands → negative tests → mini-project → independent assessment. Predict results before running commands; document observed results separately from expected ones.

## 2. What Base64 is and why it matters

Computers store bytes, but some interfaces need printable text. Base64 represents arbitrary bytes using a restricted ASCII alphabet, allowing binary payloads to be carried in a text-oriented field. An image, compressed stream or arbitrary bytes may contain NUL (`00`), invalid UTF-8 or control bytes. Base64 does not interpret their meaning, validate their internal format or make them safe to execute. It changes representation, not the underlying payload when decoded correctly.

Analogy: writing a number in hexadecimal rather than decimal changes notation; anyone who knows the mapping can recover the number. Base64 similarly has a publicly known reversible mapping and needs no secret key.

```text
original bytes ──encode──> ASCII Base64 text ──transport──> ASCII text
       ↑                                                        │
       └────────────── exact decoded bytes <────decode───────────┘
                  verify with independent byte oracle
```

The encoded text may still require quoting/escaping and framing appropriate to its enclosing protocol. Encoding is not an input sanitization or privacy mechanism. See RFC 4648 §§3–5, 12 [S1].

| Operation | Main purpose | Reversible? | Security implication |
|---|---|---|---|
| Base64 | Byte-to-printable-text representation | Yes | No confidentiality, authenticity or integrity guarantee |
| UTF-8 encoding | Represent Unicode scalar values as bytes | Yes for valid encoded values | Not encryption |
| Compression | Reduce redundancy where possible | Yes for lossless methods | Not secrecy; size can increase |
| Encryption | Confidentiality using an algorithm and key | With appropriate key | Use authenticated encryption when integrity is also required |
| Cryptographic hash | Fixed-size digest of data | Not designed to be inverted | Comparison needs a trusted reference; not confidentiality or authentication by itself |
| MAC/signature | Authenticate data under appropriate key/trust model | Not a decoding operation | Verification depends on keys and protocol |

Never put passwords, API keys, user prompts or customer data in public logs merely because they are encoded. Use existing approved secret management and access controls; this lesson does not teach implementing encryption.

## 3. Internal mechanism: bits, alphabet, padding

### 3.1 Alphabet and indexing

| Index range | Symbols |
|---|---|
| 0–25 | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| 26–51 | `abcdefghijklmnopqrstuvwxyz` |
| 52–61 | `0123456789` |
| 62 | `+` |
| 63 | `/` |

Six bits represent 0–63 (2^6 = 64). `=` is a padding symbol, not a sixty-fifth data value. Standard Base64 is case-sensitive. For every three input bytes, the encoder views their 24 bits in most-significant-bit-first order and divides them into four six-bit groups. This is an abstract bit model, independent of host integer endianness. The decoder maps symbols back to six-bit values, assembles complete bytes and handles the final group according to the padding contract [S1].

### 3.2 Worked example: `ABC`

| Byte | Decimal | Hex | Binary |
|---|---:|---|---|
| A | 65 | 41 | 01000001 |
| B | 66 | 42 | 01000010 |
| C | 67 | 43 | 01000011 |

```text
01000001 01000010 01000011    3 × 8 = 24 input bits
010000   010100   001001   000011
  16       20        9        3
   Q        U        J        D
```

The encoded result is `QUJD`. To reverse it, map Q,U,J,D to 16,20,9,3, concatenate their six-bit forms and split into 8-bit groups. The resulting hex bytes are `41 42 43`.

### 3.3 Incomplete groups and canonical representation

- `A`: eight bits `01000001`. Split into `010000` and `01`; append four zero bits to the latter, making `010000`. Indexes 16 and 16 produce `QQ==`.
- `AB`: sixteen bits `0100000101000010`. Groups `010000 010100 0010`, add two zero bits to the final group → `001000` (8). Result `QUI=`.
- `ABC`: complete 24 bits → `QUJD`, no padding.

Unused low-order pad bits must be zero for canonical RFC 4648 encoding. A noncanonical string may decode to the same bytes under a permissive decoder, because unused bits are discarded. A receiving protocol can specify strict rejection. For example `Zg==` is canonical for byte `66` (letter f); `Zh==` has nonzero unused bits. A decoder may return an error after emitting f. Decoded bytes alone cannot distinguish these representations. The strict project in §10 accepts one canonical, padded, unwrapped standard Base64 message, not arbitrary MIME or URL-safe input.

| Input length modulo 3 | Data symbols in final group | Padding symbols |
|---:|---:|---:|
| 0 | 4 for a complete group; none for empty input | 0 |
| 1 | 2 | 2 |
| 2 | 3 | 1 |

### 3.4 Size calculations

For n input bytes, padded unwrapped length L = 4 × ceil(n/3), or integer arithmetic `4 * ((n+2)/3)` for bounded nonnegative integers in Bash. For nonempty valid padded data, decoded length = 3 × (L/4) − p, where p is trailing padding count (0, 1, or 2). For empty text, both lengths are zero. The formula assumes valid canonical data; do not use it to validate malformed input. Unpadded size = L − p only when the enclosing protocol permits omission.

| Raw bytes n | Groups ceil(n/3) | Unwrapped bytes L | Extra bytes | Overhead |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | Undefined percentage |
| 1 | 1 | 4 | 3 | 300% |
| 2 | 1 | 4 | 2 | 100% |
| 3 | 1 | 4 | 1 | 33.33% |
| 5 | 2 | 8 | 3 | 60% |
| 300 | 100 | 400 | 100 | 33.33% |
| 1,000,000 | 333,334 | 1,333,336 | 333,336 | 33.3336% |

For large n the overhead approaches one third, not 33% exactly for every input. 300 bytes becomes 400 bytes before wrapping. Default GNU wrap width 76 adds six LF bytes for this nonempty example, giving 406 bytes. For positive wrap width W, observed GNU 9.7 file length = L + ceil(L/W) for L > 0, and zero for empty input. This includes the last LF. Protocol-specific CRLF, headers, JSON syntax, HTTP metadata, compression and billing are separate. A 1 MB decimal input is 1,000,000 bytes; output here is 1.333336 MB, excluding overheads. LLM token counts cannot be inferred from this byte formula; tokenization is model-specific.

## 4. Utility syntax and compatibility

Target: GNU Coreutils `base64` and `basenc`; check your installed implementation. GNU reads bytes from the specified file or stdin, writes result to stdout and diagnostics to stderr; it does not edit the input file by itself. Redirection by the shell can destroy the input if the same path is used. The following table is summarized from [S2–S6] and the version-matched local help.

| Syntax | Purpose / constraint |
|---|---|
| `base64 [FILE]` | Encode; no operand or `-` reads stdin. GNU default wraps at 76 columns. |
| `base64 -w0 FILE` | Encode without inserted LF, including no trailing LF. |
| `base64 -w 4 FILE` | Wrap encoded output at four symbols (demonstration only). |
| `base64 -d FILE` | Decode standard alphabet; GNU accepts LF in input. |
| `base64 -d -i FILE` | Ignore nonalphabet garbage; recovery only, not validation. |
| `basenc --base64url -w0 FILE` | Encode URL-safe alphabet; padding retained. |
| `basenc --base64url -d FILE` | Decode URL-safe data. |
| `base64 --help`, `base64 --version` | Inspect supported flags and version. |

A zero exit status means the utility reported success; nonzero indicates failure. It does not prove your declared message contract, expected byte count, file type or provenance. The GNU `-w` and `-i` interface and default wrapping are not universal. On BSD/macOS/BusyBox and other implementations use local help/manuals; do not mechanically copy GNU flags. The lesson's executable examples require GNU, Bash and Linux user space; compatible WSL/VM/container may be used, subject to authorization and native private storage. `basenc` is optional; use the hand-mapped alphabet example if missing, but live variant mastery remains pending. No installation on primary machine or cloud purchase required.

### 4.1 Protocol selection

RFC 4648's general form does not insert LF unless the referring specification requires wrapping, and uses padding unless that specification permits omission. MIME uses a line-oriented transport convention (RFC 2045 §6.8 [S7]). Standard `+` and `/` can have special meanings in URLs; the URL-safe alphabet substitutes `-` and `_` at indexes 62 and 63. URL-safe does not mean unpadded, encrypted, authenticated or safe for every URL field. Some protocols explicitly use unpadded base64url; apply the actual specification, rather than stripping arbitrary padding or guessing the variant.

## 5. Authorized laboratory and fixture setup

Use a dedicated Bash session in an approved writable guest-native Linux directory, as an ordinary user. Check `id -u`, `pwd -P`, `df -h .`, and `df -i .` before proceeding. The session creates a new private directory; no existing data, real credentials, network calls, sudo, decompression, binary execution or host configuration changes. Keep each fixture below 1 MiB; this lesson uses at most a few KiB, with 100 MiB free scratch budget as a conservative admission threshold and a 10-second maximum per demo in the reference harness. For arbitrary large input, enforce independent memory, CPU, output, disk and concurrency limits; a timeout alone is not full isolation. Stop on unexpected status. The code blocks below are sequential; run from the newly created directory, once each. Do not rerun setup in an existing sandbox. Save approved evidence and clean only the recorded private directory using your lab cleanup policy.

**Demo 01 — Setup (run once).** `set -e` exits this dedicated shell on many unhandled failures, not all contexts; explicit checks still matter. `pipefail` prevents the last successful stage from masking an earlier failure. `umask 077` restricts new files. Known fixed paths are in a new private single-writer directory. `set -C` prevents accidental clobber of existing regular files via `>`; it is not a general sandbox/security mechanism.

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
umask 077
lab=$(mktemp -d ./base64-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
set -e
set -o pipefail
set -C
export LC_ALL=C
mkdir input output evidence
printf '%s' ABC > input/abc.txt
printf 'ABC\n' > input/abc-lf.txt
printf '\000\377\101\012\200' > input/sample.bin
printf '\373\377\377' > input/url.bin
: > input/empty.bin
printf '\303\251' > input/utf8.txt
printf '%s' AP9BCoA= > input/canonical.b64
printf '%s' AP9BCoA=! > input/garbage.b64
printf 'AP9BCoA=\n' > input/wrapped.b64
printf '%s' AP9BCoA > input/unpadded.b64
printf '%s' AP9BCoB= > input/padbits.b64
printf '%s' QUJD > input/wrong.b64
printf '%s' 'Zg==Zg==' > input/concatenated.b64
printf '%s' 'Zg===' > input/extrapad.b64
printf 'AP9BCoA=\r\n' > input/crlf.b64
sha256sum input/* > evidence/original.sha256
base64 --version | sed -n '1p'
printf 'workspace ready\n'
```

Expected on reference GNU 9.7: version line and `workspace ready`. All input files are synthetic, regular and named explicitly or via a bounded trusted glob. Input checksums are written before any transformation. Use `printf` rather than `echo` because shell-specific escape and newline behavior can change bytes. Never put raw binary in a Bash variable or command substitution (NUL cannot be represented there); use files and pipes. Avoid `cat` of decoded binary to the terminal. Learn `od` from File 22.

## 6. Guided demonstrations — basic to intermediate

**Demo 02 — First encode/decode.** Compare the bit derivation with the command. The extra `printf '\n'` only makes the terminal display readable; it is not part of the encoding.

```bash
base64 -w0 input/abc.txt
printf '\n'
printf '%s' QUJD | base64 -d
printf '\n'
```

Expected stdout:

```text
QUJD
ABC
```

**Demo 03 — Newline and UTF-8 bytes.** Predict both outputs before running. The input `é` is exactly `c3 a9` (two UTF-8 bytes), not one byte.

```bash
base64 -w0 input/abc-lf.txt; printf '\n'
base64 -w0 input/utf8.txt; printf '\n'
od -An -tx1 input/utf8.txt
wc -c < input/abc-lf.txt
```

Expected:

```text
QUJDCg==
w6k=
 c3 a9
4
```

A trailing LF changes the payload. Base64 encodes bytes irrespective of locale/character interpretation. It cannot repair invalid UTF-8, identify encoding or normalize CRLF; those are distinct operations.

**Demo 04 — Binary round trip.** Input 5 bytes: `00 ff 41 0a 80`. Hand derive first group `00 ff 41` → indexes 0,15,61,1 → `AP9B`; final `0a 80` → indexes 2,40,0 → `CoA=`. Compare encoded text with the literal golden fixture, then decode and compare raw bytes. The output is not trusted until both commands and comparisons pass.

```bash
base64 -w0 input/sample.bin > output/sample.b64
cmp -s output/sample.b64 input/canonical.b64
base64 -d output/sample.b64 > output/recovered.bin
cmp -s output/recovered.bin input/sample.bin
od -An -tx1 output/recovered.bin
wc -c < output/sample.b64
wc -c < output/recovered.bin
printf 'round trip verified\n'
```

Expected:

```text
 00 ff 41 0a 80
8
5
round trip verified
```

`cmp -s` exit 0 means equal bytes, 1 means different, greater than 1 indicates error (GNU normally 2). It is not a checksum collision issue; it compares bytes. `sha256sum` is useful for manifest verification when the expected digest is trusted. Neither establishes semantic validity or origin. A round trip can share an implementation defect; compare to separately derived known output as above.

**Demo 05 — Wrapping.** Use a four-character width to make line boundaries visible. Decode the wrapped stream and verify it against the original. LF belongs to the transport representation, not the recovered bytes.

```bash
base64 -w4 input/sample.bin > output/wrapped4.b64
cat output/wrapped4.b64
wc -l < output/wrapped4.b64
wc -c < output/wrapped4.b64
base64 -d output/wrapped4.b64 > output/wrapped4.bin
cmp -s output/wrapped4.bin input/sample.bin
```

Expected stdout:

```text
AP9B
CoA=
2
10
```

**Demo 06 — Formula verification and boundary cases.** For each small n, encode bytes from `/dev/zero` under bounded `head`; `/dev/zero` is an explicitly chosen safe byte source, never an unbounded read. The pipeline only produces n bytes. Test 0, 1, 2, 3, 5, 57, 58 and 300 bytes. `wc -c` measures output; integer arithmetic supplies an independent length oracle.

```bash
for n in 0 1 2 3 5 57 58 300; do
    raw=$((4 * ((n + 2) / 3)))
    wrapped=$((raw + (raw + 75) / 76))
    a=$(head -c "$n" /dev/zero | base64 -w0 | wc -c)
    b=$(head -c "$n" /dev/zero | base64 | wc -c)
    [ "$a" -eq "$raw" ] && [ "$b" -eq "$wrapped" ] || exit 1
    printf '%s %s %s\n' "$n" "$a" "$b"
done
```

Expected columns: input bytes, unwrapped bytes, GNU default wrapped bytes.

```text
0 0 0
1 4 5
2 4 5
3 4 5
5 8 9
57 76 77
58 80 82
300 400 406
```

**Demo 07 — URL-safe alphabet.** Optional `basenc` must be checked separately. Input bytes `fb ff ff` correspond to indexes 62,63,63,63. Both encodings represent the same three bytes; they are different alphabets, not different confidentiality levels.

```bash
base64 -w0 input/url.bin; printf '\n'
if command -v basenc >/dev/null 2>&1; then
    basenc --base64url -w0 input/url.bin > output/url.b64
    cat output/url.b64; printf '\n'
    basenc --base64url -d output/url.b64 > output/url.bin
    cmp -s output/url.bin input/url.bin
else
    printf 'basenc live check pending\n'
fi
```

Expected with compatible GNU basenc:

```text
+///
-___
```

## 7. Decoder failure modes and canonical input

A decoder reads and may emit bytes incrementally before it encounters an invalid symbol or end-of-input error. Never publish the direct output of decoding untrusted data. `-i` can hide errors and recover a different stream; it is inappropriate for strict ingestion. Do not blindly remove all whitespace or repair padding. The consuming protocol determines permitted syntax. GNU's documented LF tolerance is not a guarantee of strict RFC 4648 message conformance. [S1–S6]

**Demo 08 — Inspect actual statuses and partial bytes.** The following is a controlled failure exercise: capture status using `if`, preserve stderr separately, and inspect only lengths of private synthetic outputs. `output/probe-*` files are intentionally retained for evidence, never released. The expected table is specific to the reference environment, not a universal guarantee.

```bash
for name in canonical garbage wrapped unpadded padbits wrong concatenated extrapad crlf; do
    if base64 -d "input/$name.b64" > "output/probe-$name.bin" 2> "evidence/$name.err"; then
        rc=0
    else
        rc=$?
    fi
    printf '%s %s %s\n' "$name" "$rc" "$(wc -c < "output/probe-$name.bin")"
done
```

Reference GNU 9.7 expected stdout (observed during authoring; see §14):

```text
canonical 0 5
garbage 1 5
wrapped 0 5
unpadded 0 5
padbits 1 5
wrong 0 3
concatenated 0 2
extrapad 1 1
crlf 1 5
```

What this means: `wrong` is a syntactically valid encoding of ABC but not our expected sample. `unpadded` and `concatenated` are accepted by the installed utility yet violate this lesson's canonical single-message contract. `garbage`, `padbits`, `extrapad`, and CRLF produce nonzero status but still leave output. A length or successful status alone is not a validation gate. Other versions may reject earlier or accept different forms; compare observed results locally, not by assuming these codes or byte counts. Never generalize this table to all decoders.

**Demo 09 — Garbage recovery is not correctness.** A known synthetic invalid trailing `!` is deliberately ignored; then compare bytes. This is a recovery demonstration, not a recommendation for accepting malformed messages.

```bash
base64 -d -i input/garbage.b64 > output/recovered-garbage.bin
cmp -s output/recovered-garbage.bin input/sample.bin
printf 'recovered this synthetic fixture; original message remains invalid\n'
```

Expected: `recovered this synthetic fixture; original message remains invalid`. The same setting could accept inserted corruption, so reject it in the project.

**Demo 10 — Failure propagation.** A simulated upstream producer emits valid encoded bytes and then fails. The decoder can succeed while the overall operation is invalid. The immediately captured Bash status vector shows both stages; `PIPESTATUS` must be read before another command resets it.

```bash
if (printf '%s' QUJD; exit 7) | base64 -d > output/failed-pipeline.bin; then
    printf 'unexpected pipeline success\n' >&2; exit 1
else
    printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
fi
wc -c < output/failed-pipeline.bin
```

Expected:

```text
pipeline=7 stages=7 0
3
```

The three bytes exist despite failure; do not release them. `pipefail` detects a stage error, not all semantic faults, and cannot roll back writes. File 36 expands on SIGPIPE and status policy.

## 8. Streaming, chunk boundaries and cost

Base64's abstract algorithm works group by group (retain up to two unencoded bytes at a chunk boundary, or partial symbols on decode). Implementations buffer reads/writes; do not infer exact peak memory from the abstract algorithm. A shell pipe transports bytes, not logical messages. Holding a complete Base64 string in a shell variable, JSON document or an HTTP request can require additional buffers and copies. Decode output can have arbitrary bytes; encoded inputs and decoded output both consume resources. A 3 MB raw artifact plus 4 MB unwrapped representation plus another 3 MB decoded copy is already about 10 MB of file contents, excluding metadata, errors, temporary files and filesystem blocks. Plan admission, quota and bounds before use.

Do not Base64-encode arbitrary chunks separately and blindly concatenate their padded outputs as one canonical message. Encoding `AB` and `C` independently produces `QUI=Qw==`, not `QUJD`. Use a single encoder stream, choose chunk boundaries divisible by three when safe and specified, or make independent framed messages with order/length/hash metadata. Decoder acceptance of concatenation varies and is not validation. File 20 owns general splitting/reassembly and File 35 owns streaming versus retained state.

### 8.1 Practical industry scenarios

| Domain | Appropriate application | Main caution |
|---|---|---|
| Software/backend | Carry a small binary blob in a documented text field | Match API alphabet, padding, message limits and content type; use approved parser later. |
| Data engineering | Preserve arbitrary bytes while transporting through a text-only interface | Validate framing, source bytes and expected format after decoding. |
| DevOps/platform/SRE | Inspect synthetic configuration values or artifact digests | Encoded credentials remain secrets; do not log them. |
| ML/MLOps | Transfer tiny fixture bytes and compare reproducible artifacts | Do not encode huge tensors unnecessarily or treat hash as model validation. |
| Generative AI | API-defined small multimodal attachment field | Follow provider protocol; avoid unnecessary tokenization or logging. |
| Cloud/AI infrastructure | Compare binary upload versus text envelope | Consider expansion, bandwidth, CPU, copies, and cost; do not assert a universal cost saving. |

Prefer native binary transport or references to authorized stored artifacts when the protocol allows them. Base64 is useful when text compatibility is required, not as a universal storage optimization. Never decode an unknown executable and run it; use safe file inspection and separately authorized format validation.

## 9. Troubleshooting decision table

| Symptom | Likely explanation | Safe diagnostic and decision |
|---|---|---|
| Different output for same visible word | LF, encoding or hidden bytes differ | Inspect source with `od -An -tx1`; use `printf '%s'` for controlled input. |
| Decoder error after writing bytes | Bad symbol/padding or read/write failure | Check status and stderr, isolate staged output; do not publish. |
| Successful decode but wrong payload | Different valid message or unexpected framing | Compare against independent expected length and trusted bytes/hash. |
| `-w0` not recognized | Non-GNU or different version | Read local manual; use compatible VM or documented expected example. |
| Unexpected line count | GNU wraps output or input includes LF | Verify byte contract and wrapping option, not just `wc -l`. |
| URL-safe value fails standard decoding | Alphabet mismatch | Check protocol and use appropriate variant. |
| Terminal looks corrupted | Binary contains control bytes | Stop printing raw output, inspect bounded bytes via od. |
| Empty output with exit 0 | Empty input may be valid | Check contract: allow or reject explicitly; not proof of a missing record. |
| Re-encoding differs | Noncanonical form, alternate alphabet, wrapping, missing padding or different bytes | Reject under strict profile; do not silently normalize. |
| Output file already exists | Rerun or path collision | Stop; use fresh private directory or explicit approved replacement workflow. |

Diagnostic order: confirm scope and tool version → inspect bytes and declared alphabet/wrapping/padding → isolate encode/decode steps → capture status and stderr → compare independent oracle → reject or correct one known cause → repeat positive and negative tests. Never use `-i` simply to make a red test pass.

## 10. Integrated mini-project — verified Base64 artifact intake

**Problem:** a controlled synthetic transport sends a five-byte artifact as a single standard Base64 value. Accept it only if the textual form is canonical and the recovered bytes equal the independently known artifact. Produce exactly one new validated output; reject invalid input and preserve original bytes. This is a teaching simulation of artifact intake, not a generic secure upload service.

**Contract:** private single-owner directory, fixed known fixture paths (ordinary regular files, no symlinks), standard alphabet, required padding for partial groups, no LF/whitespace, exactly one message; max encoded size 1 MiB; empty input rejected for this specific five-byte artifact. No `-i`. Use trusted golden bytes `00 ff 41 0a 80` separately derived; a source-supplied hash is not trust. The staged result and re-encoding are in a private temporary directory on the same filesystem as the destination. No concurrent writers, malicious directory changes, existing targets or cross-filesystem moves. No claim of crash durability, arbitrary attacker-safe path handling or multi-file atomicity. Review File 37 later for broader publication design.

```text
approved input → scope / size check → decode into private staging
                                        │ error → reject, clean owned stage
                                        ↓
                 re-encode canonical standard form → exact encoded comparison
                                        │ mismatch → reject
                                        ↓
                         compare decoded bytes with trusted golden fixture
                                        │ mismatch → reject
                                        ↓
                             new validated artifact in output/
```

**Demo 11 — Implementation.** The function executes in a subshell; its EXIT trap removes only the two known scratch files and the scratch directory it just created. The output names are fixed by this exercise, not taken from external data. Destination is checked before and just before move. GNU `mv -T` is used inside the private single-writer scope; the existence check is not race-free against concurrent adversaries. Return codes are project-specific, not Base64 exit codes. For production use a secure path-resolution and concurrency design owned by later modules. Use file permissions from setup; no elevated access.

```bash
intake() (
    src=$1
    dest=$2
    [ -f "$src" ] && [ ! -L "$src" ] || exit 10
    [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 11
    size=$(wc -c < "$src") || exit 12
    [ "$size" -gt 0 ] && [ "$size" -le 1048576 ] || exit 13
    stage=$(mktemp -d output/.intake.XXXXXX) || exit 14
    trap 'rm -f -- "$stage/decoded" "$stage/canonical"; rmdir -- "$stage"' EXIT
    if ! base64 -d -- "$src" > "$stage/decoded"; then exit 20; fi
    if ! base64 -w0 -- "$stage/decoded" > "$stage/canonical"; then exit 21; fi
    cmp -s -- "$stage/canonical" "$src" || exit 22
    cmp -s -- "$stage/decoded" input/sample.bin || exit 23
    [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 11
    mv -T -- "$stage/decoded" "$dest" || exit 24
)
intake input/canonical.b64 output/accepted.bin
cmp -s output/accepted.bin input/sample.bin
printf 'artifact accepted\n'
```

Expected: `artifact accepted`. `cmp` error is also treated as rejection; finer distinction between mismatch and I/O failure can be added later. With a single trusted writer, rename gives final name visibility after checks, not an fsync guarantee. An unexpected cleanup failure must be investigated; it is not evidence of successful cleanup merely because decoded bytes were correct. The lab only controls ordinary execution, not crash behavior.

**Demo 12 — Acceptance and rejection tests.** Status 20 = decode failure, 22 = canonical comparison failure, 23 = golden byte mismatch, 10 = missing/nonregular input, 11 = destination collision, 13 = empty/oversize. Reference status assumptions for malformed input are implementation-specific; the critical invariant is rejection, no new destination, and unchanged accepted bytes. This matrix deliberately records exact expected reference codes and checks them; on another implementation diagnose differences rather than weakening the contract. Diagnostics go into evidence files.

```bash
for case in garbage:20 wrapped:22 unpadded:22 padbits:20 wrong:23 concatenated:22 extrapad:20 crlf:20 missing:10; do
    name=${case%:*}; expected=${case#*:}
    dest="output/rejected-$name.bin"
    if intake "input/$name.b64" "$dest" 2> "evidence/intake-$name.err"; then
        printf 'unexpected acceptance: %s\n' "$name" >&2; exit 1
    else
        rc=$?
    fi
    [ "$rc" -eq "$expected" ] && [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 1
    printf '%s rejected (%s)\n' "$name" "$rc"
done
if intake input/empty.bin output/rejected-empty.bin; then exit 1; else rc=$?; fi
[ "$rc" -eq 13 ] && [ ! -e output/rejected-empty.bin ] || exit 1
printf 'empty rejected (%s)\n' "$rc"
if intake input/canonical.b64 output/accepted.bin; then exit 1; else rc=$?; fi
[ "$rc" -eq 11 ] || exit 1
printf 'collision rejected (%s)\n' "$rc"
cmp -s output/accepted.bin input/sample.bin
leftover=$(find output -maxdepth 1 -type d -name '.intake.*' -print) || exit 1
[ -z "$leftover" ] || exit 1
printf 'previous output unchanged; no scratch directories remain\n'
```

Expected reference stdout: nine named malformed/missing cases rejected with the listed codes, then `empty rejected (13)`, `collision rejected (11)`, and `previous output unchanged; no scratch directories remain`. These checks deliberately retain the previously accepted output. Test actual oversize admission separately in the authoring harness; learner may do so with an approved 1,048,577-byte zero fixture within budget, never by filling disk. No legitimate data is overwritten.

**Demo 13 — Final integrity evidence.** Compare the original fixture manifest and the released output against the known input. This is a byte integrity check within a trusted synthetic lab, not origin authentication.

```bash
sha256sum -c evidence/original.sha256
cmp -s output/accepted.bin input/sample.bin
printf 'integrity checks passed\n'
```

Expected: each of the 15 input paths reports OK; final message `integrity checks passed`. Keep the original directory and manifest private. Stop if any comparison or check fails. Do not delete arbitrary files, rerun with overwrites, or weaken validation. Clean the owned lab directory only after reviewing its recorded absolute path and preserving approved evidence. The test harness cleans only its own unique temporary directory.

### 10.1 Acceptance evidence and independent extension

Deliver a short README describing purpose, protocol profile, fixture origins, tool version/locale, resource limits, exact commands, golden bytes, size predictions, stdout/stderr/status table, negative results, original and accepted hashes, cleanup and limitations. An independent reviewer can reconstruct `00 ff 41 0a 80` from the hex values rather than trusting the output of the encoder under test. Recreate a new directory and use a different six-byte fixture; derive expected symbols by hand, test a malformed value, a valid different value and a collision. Do not reuse the prior golden file for the changed artifact. Compare all inputs unchanged and all rejected output names absent. Failure of any safety or correctness gate requires remediation before learner completion.

## 11. Independent exercises, assessment and mastery

Complete without copying the worked solutions first; consult manuals as needed. All examples are synthetic. Record predictions and actual output separately.

1. Convert `0x4d 0x61 0x6e` into four six-bit indexes and Base64 symbols; reverse it.
2. Derive padding and unwrapped byte counts for 0, 1, 2, 7, 1024 and 1048576 bytes. Explain why percentage overhead for zero is undefined.
3. Encode the ASCII text `hello` with and without LF; show bytes before and after, and explain the difference.
4. Create a six-byte fixture containing NUL and `ff`, write a golden encoding independently, decode into a fresh file, verify exact bytes and original checksum.
5. Compare standard and URL-safe encodings of `fb ff ff`; explain why URL-safe alone says nothing about padding policy.
6. Compare malformed alphabet, missing padding, valid but wrong bytes and valid empty input; distinguish utility status from message validity.
7. Simulate producer failure with a valid prefix; explain why `pipefail` alone is insufficient and stage the output.
8. Repeat the mini-project with a fresh six-byte golden artifact. Test an existing destination and show it stays unchanged. Explain what the design does not guarantee.

### 11.1 Answer cues (review after attempting)

1. `010011 010110 000101 101110` → 19,22,5,46 → `TWFu`.
2. Lengths 0,4,4,12,1368,1398104; padding 0,2,1,2,2,2 respectively. 1024 = 3×341+1; 1048576 = 3×349525+1.
3. `aGVsbG8=` vs `aGVsbG8K`; LF is an additional byte.
4. Independent hex/bit-derived golden value plus `cmp` and original checksum verification; no terminal printing of raw bytes.
5. `+///` and `-___`; only indexes 62 and 63 change; padding depends on the contract.
6. A decoder can report success on data that does not meet contract and can emit partial bytes on error. Empty may be valid representation of zero bytes but invalid for required artifact.
7. Capture producer/consumer status and reject staged bytes on failure; semantic validation remains necessary.
8. Correct independent oracle, reject paths absent, prior hash unchanged, no unexpected scratch, no race/crash durability claims.

### 11.2 Mastery rubric (proposed lesson-specific, not replacement for module assessment)

| Area | Points | Required evidence |
|---|---:|---|
| Bit-level mechanism and security distinctions | 25 | Correct alphabet, grouping, padding and why no key/confidentiality |
| Calculation and command proficiency | 25 | Correct independent size/byte predictions and both wrapping modes |
| Verification and negative tests | 30 | Exact bytes, canonical check, expected status, output preservation |
| Independent mini-project and explanation | 20 | Reproduce on new fixture and defend safety/limitations without AI assistance |

Suggested pass: ≥80/100 and ≥70% per category (round thresholds up if using whole points); all safety and correctness gates mandatory. Reject any silent corruption, secret exposure, overwritten input, malformed acceptance, fabricated evidence or release of partial output irrespective of score. Missing live optional variant is pending rather than passed. Learner mastery remains unassessed until actual evidence is recorded. Revisit earlier relevant lessons if a gate fails; reattempt with an unseen synthetic fixture. Add the validated byte-count/variant decision to the future command cheat sheet and learning notes. File 25 will address CRLF/LF conversion, not Base64 repair.

## 12. Source register and verification boundaries

Consulted 2026-12-05. Source-based semantics were checked against RFC sections, GNU manuals or extracts, Debian package manuals and local help/tests. The original pedagogical examples, synthetic fixtures and rubric are authored for this lesson. References are summarized, not reproduced verbatim at length.

| ID | Source | Verification scope |
|---|---|---|
| S1 | [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648), §§3–5,10,12 | Opened; alphabet, padding, pad bits, variants, vectors, security |
| S2 | [GNU Coreutils: base64 invocation](https://www.gnu.org/software/coreutils/manual/html_node/base64-invocation.html) | Search extract; direct retrieval failed; options and zero/nonzero status cross-checked locally |
| S3 | [Debian trixie base64(1)](https://manpages.debian.org/trixie/coreutils/base64.1.en.html) | Opened; version-matched package 9.7 options and LF tolerance |
| S4 | [Linux base64(1)](https://man7.org/linux/man-pages/man1/base64.1.html) | Opened; GNU 9.11 manual corroboration, not installed version |
| S5 | [Debian trixie basenc(1)](https://manpages.debian.org/trixie/coreutils/basenc.1.en.html) | Opened; `--base64url` and common flags |
| S6 | [Linux basenc(1)](https://man7.org/linux/man-pages/man1/basenc.1.html) | Opened; variant examples and options |
| S7 | [RFC 2045](https://www.rfc-editor.org/rfc/rfc2045), §6.8 | Opened; MIME-specific transport context |
| S8 | [Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) | Opened; shell pipeline/status and redirection reference, targeted local checks |
| S9 | [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Search extract; broader command reference, cross-checked with installed tools |

Direct GNU `basenc` and Bash pipeline chapter retrieval also failed; version-matched Debian manual pages, man7 and local tests substitute for the specific demonstrated behaviors. Not all documents were read line-by-line, not all implementations were tested, and no exhaustive RFC conformance suite, filesystem crash test, cryptographic validation or large-file performance benchmark was run. RFC examples and local status observations serve different purposes. Portability claims are conditional. No current source revision is assumed to match all installed versions. Read the version-matched manual before executing.

## 13. Review and correction method

Structural verification compares the complete 59-file subtree; this lesson only teaches File 24. Review the 76 original prompt criteria individually for applicability (see §15). Criteria belonging to other topics remain deferred, not passed for those files. Practical checks use a fresh isolated non-root session, independent bit/byte/length oracles and actual status capture. A successful bounded check is not comprehensive platform certification. Identify defects, correct, rerun all affected blocks and report unresolved limitations. Never declare learner mastery or an unconditional freeze from authoring tests.

## 14. Authoring execution evidence

Reference runtime: Debian GNU/Linux 13 (trixie), GNU Coreutils 9.7 (`base64`, `basenc`, `od`, `sha256sum`, `mv`), GNU Diffutils `cmp`, Bash 5.2.37; C locale, restricted PATH, no shell profile. Execution as `nobody` (UID 65534) in a newly allocated private directory, with a 10-second timeout for the combined Bash session. No network, package installation or host configuration changes during testing. The authoring harness ran all 13 Bash blocks extracted directly from the draft in order, with pass markers and checked final status. It compared exact stdout (excluding marker framing) for blocks 02–12 against the expected outputs, verified the 15 source hashes independently with Python's hashlib and compared released bytes to a separately constructed hexadecimal oracle. The Python harness is authoring verification only, not a learner prerequisite.

| Block | Observed result | Check |
|---|---|---|
| 01 | `base64 (GNU coreutils) 9.7`; `workspace ready` | Pass |
| 02 | `QUJD`, `ABC` | Pass |
| 03 | `QUJDCg==`, `w6k=`, ` c3 a9`, `4` | Pass |
| 04 | `00 ff 41 0a 80`, lengths 8 and 5, round-trip message | Pass |
| 05 | `AP9B`, `CoA=`, two lines, ten bytes; cmp success | Pass |
| 06 | All eight rows exactly as §6 | Pass |
| 07 | `+///`, `-___`; cmp success | Pass |
| 08 | All nine rows exactly as §7 | Pass |
| 09 | Synthetic garbage recovery comparison success | Pass |
| 10 | `pipeline=7 stages=7 0`, output length 3 | Pass |
| 11 | `artifact accepted`; cmp success | Pass |
| 12 | All eleven rejection cases matched exact codes, accepted bytes unchanged, zero scratch directories | Pass |
| 13 | 15 checksum OK lines and final integrity message | Pass |

**Additional checks:** Three more private negative cases passed: size 1,048,577 bytes rejected with 13, symlink source rejected with 10, dangling symlink destination rejected with 11 (link preserved). Combined with block 12, 14/14 project rejection cases passed. All seven RFC 4648 test vectors (empty, f, fo, foo, foob, fooba, foobar) passed exact encoding and decoding comparisons against the RFC literal outputs and independent Python standard-library encoding. Seven independent length calculations (0, 1, 2, 7, 1024, 1048576, 1000000) passed using independently encoded zero bytes. No tests failed; these checks overlap with the lesson blocks and must not be summed into a claim of distinct universal behaviors.

**Calculation review:** 3×8=24=4×6; 5 bytes→8; 300→400+6 LF=406; 1,000,000→1,333,336; 1,048,576→1,398,104. Overhead examples use (encoded−raw)/raw×100. The reference decoder's acceptance of omitted padding and concatenated padded groups was first isolated in probes, then incorporated into the canonical re-encoding gate and rechecked using actual lesson blocks. All tested malformed/noncanonical or wrong-artifact cases produced no new published file. The harness observed no remaining intake scratch directory. These are controlled checks, not exhaustive canonicality, streaming, hostile filesystem, or portability proofs. Learner execution and mastery remain pending.

## 15. Mandatory review register

Status meanings: **Structural match** = source-tree equality; **Bounded pass** = specific execution checks passed; **Reviewed** = instructional design/content review, not universal verification; **Reused** = applicable prerequisite without reteaching; **Deferred** = belongs to another scheduled file, not certified; **Conditional** = mandatory verification remains incomplete.

| # | Original prompt criterion | File-level status | Evidence / boundary |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | File-specific adaptation; missing exact upstream revision and exhaustive checks. |
| 2 | Curriculum alignment | Structural match | §1 and three matching module trees; upstream contents not fully supplied. |
| 3 | Project tree coverage | Structural match | 59 files matched; only scheduled lesson generated. |
| 4 | Topic completeness | Reviewed | §§2–11 cover the specified Base64 scope; not exhaustive RFC implementation. |
| 5 | Technical accuracy | Bounded pass | §14, RFC and version-matched documentation; implementation-specific findings labeled. |
| 6 | Source verification | Conditional | §12; nine references, direct GNU retrieval limitations, no exhaustive multi-source audit. |
| 7 | Learning sequence | Reviewed | §1.2, theory to independent project and assessment. |
| 8 | Beginner accessibility | Reviewed | §§2–6 examples start with individual ASCII bytes. |
| 9 | Technical depth | Reviewed | §§3–10 pad bits, variants, pipeline and canonical validation. |
| 10 | Text and binary data accuracy | Bounded pass | §§2–3, demos 03–04; byte-level comparison. |
| 11 | Character encoding accuracy | Reused | §6 UTF-8 fixture; File 23 owns conversion and Unicode conformance. |
| 12 | Data-volume calculation accuracy | Bounded pass | §3.4, demo 06 and independent calculations in §14. |
| 13 | Large-file inspection | Deferred | File 03 owns previews; only bounded byte inspection here. |
| 14 | Grep accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 15 | Regular expression accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 16 | Shell quoting accuracy | Bounded pass | Demos 01–13 use quoted paths and fixed arguments; no eval. |
| 17 | Ripgrep accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 18 | Field-extraction accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 19 | Dataset combination accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 20 | Sorting accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 21 | Locale-dependent behavior | Reviewed | C locale pinned; Base64 operates on bytes; other locale-sensitive tools not tested. |
| 22 | Deduplication accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 23 | Character transformation | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 24 | Sed accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 25 | Safe file editing | Bounded pass | Private fixtures, noclobber and project output checks. |
| 26 | AWK processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 27 | AWK transformation accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 28 | Aggregation accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 29 | Bulk-processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 30 | Filename-handling safety | Reviewed | Fixed safe names in private tree; arbitrary filename traversal deferred to Files 18–19. |
| 31 | Stream splitting and formatting | Reused | §8 explains three-byte boundaries and wrapping; File 20 owns general splitting. |
| 32 | Binary inspection accuracy | Reused | `od` bounded output in demos 03–04; File 22 owns broader inspection. |
| 33 | Encoding-conversion accuracy | Reused | §6 distinguishes byte envelope from character conversion; File 23 owns iconv. |
| 34 | Base64 accuracy | Bounded pass | §§2–10; 13 blocks, seven RFC vectors and rejection checks; exhaustive conformance pending. |
| 35 | Line-ending normalization | Reused | CRLF rejection in demo 08; normalization belongs to File 25. |
| 36 | CSV and TSV accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 37 | Structured CSV parsing | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 38 | JSON format accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 39 | Jq processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 40 | JSONL processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 41 | YAML processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 42 | Yq implementation compatibility | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 43 | Compressed-stream processing | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 44 | Log-processing accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 45 | Data-validation accuracy | Bounded pass | §10 canonical form, golden bytes, input type/size checks. |
| 46 | Data-transformation correctness | Bounded pass | Demos 04, 05, 07; independent exact output oracle. |
| 47 | Streaming and memory behavior | Reviewed | §8 algorithmic buffering model; no memory benchmark. |
| 48 | Pipeline failure handling | Bounded pass | Demo 10 and malformed partial output in demo 08. |
| 49 | Safe output publication | Bounded pass | §10 private single-writer staging; no crash-durability claim. |
| 50 | Idempotency and reproducibility | Reviewed | Fresh deterministic golden outputs; collision rejected; not generic idempotent publication. |
| 51 | Large-data processing | Deferred | §8 bounded resource discussion only; Files 35, 38 own large-data work. |
| 52 | Data provenance accuracy | Reused | Trusted golden fixture and evidence; full provenance deferred to File 39. |
| 53 | Data-integrity verification | Bounded pass | Original hashes and independent bytes verified in §14. |
| 54 | ETL project accuracy | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 55 | ML dataset profiling | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 56 | AI inference log-analysis project | Deferred | Outside File 24 scope; corresponding original lesson or module assessment retains ownership. |
| 57 | Command and pipeline verification | Bounded pass | All 13 runnable blocks; no regex/parser examples required for this topic. |
| 58 | Platform compatibility | Conditional | §4 GNU/Linux reference only; alternative implementations and environments not live-tested. |
| 59 | Troubleshooting methodology | Reviewed | §9 diagnostic sequence and failure decision table. |
| 60 | Evidence integrity | Reviewed | Expected, observed, simulated and pending labels; §14 actual outcomes. |
| 61 | Practical applicability | Reviewed | §8 industry examples, §10 project and §11 transfer exercises. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root harness, private fixtures, controlled timeout and explicit resource assumptions. |
| 63 | Data protection | Bounded pass | 15 source hashes, collision and symlink destination checks. |
| 64 | Security and privacy | Reviewed | §2, §5, §8 and §10; synthetic data, no real credentials or raw binary execution. |
| 65 | Redaction correctness | Deferred | File 14 and Lab 02 own redaction; Base64 explicitly not redaction. |
| 66 | Resource and cost awareness | Reviewed | §§3.4, 5, 8; expansion/copies estimated; no measured throughput or cloud pricing. |
| 67 | Laboratory coverage | Deferred | Module Labs generated separately; guided lesson activities provided here. |
| 68 | Practical project coverage | Reviewed | §10 mini-project with rejection tests; three scheduled module projects deferred. |
| 69 | Supporting document coverage | Deferred | Original support files generated separately; §11 provides handoff evidence. |
| 70 | Prerequisite management | Conditional | §1 prerequisite diagnostic; exact upstream policy contents not verified. |
| 71 | Scope management | Reviewed | §1 explicit ownership boundaries; no unrelated lesson generated. |
| 72 | Learning outcomes | Reviewed | §1.2 outcomes tied to §11 mastery. |
| 73 | Assessment coverage | Reviewed | §11 independent tasks, cues, rubric and mandatory gates; learner pending. |
| 74 | Industry relevance | Reviewed | §8 engineering applications and costs without invented performance results. |
| 75 | Structural consistency | Structural match | Exact filename, position, subcategory and stage; all other files unchanged. |
| 76 | Objective fulfillment | Conditional | Topic candidate and bounded checks complete; unresolved freeze requirements listed in §16. |

## 16. Finalization and freeze status

**Status:** reviewed lesson candidate (Version 1.0). Unconditional freeze withheld because exact upstream reference revision, comprehensive cross-platform compatibility and exhaustive conformance/independent verification remain outstanding. Reference execution checks are bounded, and learner completion is pending. This lesson does not resolve any earlier file's outstanding freeze gate. No changes to other curriculum files. Any later modification requires explicit authorization; retain this version and its evidence as supplied. Do not treat generation progress as mastery or as approval of the entire module.

**Next scheduled file — subject to outstanding freeze requirements:** `SC07-Binary-Inspection-Encoding-and-Normalization/25-dos2unix-unix2dos-and-line-ending-normalization.md` (25/59). Do not begin without learner instruction.
