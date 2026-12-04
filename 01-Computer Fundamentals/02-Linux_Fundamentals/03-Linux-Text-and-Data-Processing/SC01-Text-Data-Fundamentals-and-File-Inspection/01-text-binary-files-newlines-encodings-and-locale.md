# 01 — Text and Binary Files, Newlines, Encodings, and Locale

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC01-Text-Data-Fundamentals-and-File-Inspection/`  
**Level:** Foundation → intermediate operational reasoning  
**Suggested study time:** 2–3 hours, including independent practice (adjust to mastery).

## 1. Purpose and learning outcomes

Before counting, filtering, joining or transforming data, you must understand what a file actually contains and how a program interprets it. A command may run successfully while reading the wrong encoding, mistaking a physical line for a record, or treating a binary artifact as text.

By the end of this lesson, you should be able to:

- Explain the distinction between a byte sequence and its interpretation as text or structured binary data.
- Distinguish ASCII, Unicode, UTF-8, code points, code units and grapheme clusters.
- Predict the bytes of small text fixtures and identify LF, CRLF, NUL, a missing final newline and a UTF-8 BOM.
- Explain the difference between physical lines and logical records.
- Inspect bounded, authorized files without displaying arbitrary raw bytes on a terminal.
- Explain how `LANG`, `LC_ALL` and individual `LC_*` settings affect participating programs.
- Reproduce a small comparison under byte-oriented and UTF-8 locales, record evidence, and decide when to stop rather than guess the encoding.

### 1.1 Prerequisite diagnostic

Reuse the preceding curriculum instead of studying it again from scratch.

| Upstream reference | What you should already know | Check yourself |
|---|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` (Stage 0) | Binary, hexadecimal, bytes, Unicode basics | Convert hex `41` to decimal and binary. |
| `10-Filesystems-Files-and-Data-Formats/` (Stage 0) | File contents versus metadata | Explain why renaming a file does not change its content. |
| `00-Stage-1-Overview/` | Authorized sandbox, evidence and tool admission | Explain how to establish a private non-root lab. |
| `01-Linux-Fundamentals-and-Command-Line/` | Quoting, stdin/stdout/stderr, redirection, exit status and locale basics | Explain why `>` can truncate a file and why single quotes preserve backslashes for `printf`. |
| `02-Linux-Filesystem-and-System-Administration/` | Regular files, symbolic links, permissions, integrity checks | Explain why inspecting an untrusted symlink is different from inspecting a known fixture. |

If you cannot answer, revisit the corresponding upstream material before proceeding. For the first check, `41` hex = 65 decimal = `01000001` binary. Explain the remaining checks in your own words. No Python, SQL, machine learning, root access, or paid cloud services are needed.

## 2. Foundation: all regular files store bytes

A bit has two possible states. A byte on Linux consists of eight bits and can hold an unsigned value from 0 to 255. Hexadecimal represents a byte compactly using two digits.

| Binary | Hexadecimal | Decimal | Possible ASCII interpretation |
|---|---|---:|---|
| `01000001` | `41` | 65 | A |
| `00110001` | `31` | 49 | digit 1 |
| `00001010` | `0a` | 10 | LF |
| `00001101` | `0d` | 13 | CR |
| `00000000` | `00` | 0 | NUL |
| `11111111` | `ff` | 255 | not an ASCII character |

A byte has no intrinsic meaning. `31` hex could encode the text digit `1`, be the integer 49 in a one-byte binary field, or form part of an instruction or other format. The format contract specifies how to interpret it.

```text
regular file
    |
    +-- bytes: 41 0a
           |
           +-- text decoder (ASCII or UTF-8) --> A followed by LF
           |
           +-- binary parser (hypothetical) --> integers 65 and 10
```

A filesystem supplies bytes and metadata; a program applies an interpretation. On Linux, ordinary file reads do not automatically convert CRLF into LF or decode UTF-8 into characters. A language runtime or application may perform those operations separately.

### 2.1 Text versus binary

| Aspect | Text-oriented file | Structured binary file |
|---|---|---|
| Interpretation | Decode bytes into text using an encoding; then parse the text | Interpret bytes according to a binary format |
| Examples | Bash source, plain logs, CSV, JSON, YAML | ELF executable, PNG image, gzip stream, many model-weight files |
| Inspection | Known safe text can be rendered; inspect unknown bytes first | Use bounded hexadecimal inspection and a format-aware parser |
| Typical risk | Wrong encoding, hidden control characters, misunderstood record boundaries | Wrong byte order, corrupt header, unsafe parser, executing untrusted code |

This is an application-level distinction, not a universal filesystem flag. Some formats combine text and binary sections; some valid text encodings contain NUL bytes. An empty file contains no evidence of its encoding. File extensions, magic bytes and `file` output are clues, not proof. Never execute an unknown executable to discover its type.

## 3. Characters and character encodings

### 3.1 Vocabulary

- **Character repertoire:** a collection of abstract characters.
- **Coded character set:** associates characters with numerical identifiers.
- **Code point:** a numerical position in a coded character space, written as `U+0041` in Unicode notation. Not every Unicode code point is an assigned character.
- **Encoding:** a rule that represents text using code units and, for serialized data, bytes.
- **Code unit:** the basic unit of an encoding form; eight bits in UTF-8, sixteen in UTF-16 and thirty-two in UTF-32.
- **Grapheme cluster:** a useful approximation to a user-perceived character; it can contain multiple code points.

ASCII assigns 128 values (0–127), including letters, digits, punctuation and control characters. In an ordinary ASCII file, these values are stored in bytes with the high bit clear. ASCII cannot represent all languages.

Unicode defines a much broader coded character space (`U+0000` through `U+10FFFF`) and associated text-processing properties. UTF-8 is one encoding of Unicode, not another name for Unicode. UTF-8 encodes Unicode scalar values: code points excluding the surrogate range `U+D800`–`U+DFFF`.

### 3.2 UTF-8: variable-length representation

| Scalar-value range | Bytes | Bit-pattern layout |
|---|---:|---|
| `U+0000`–`U+007F` | 1 | `0xxxxxxx` |
| `U+0080`–`U+07FF` | 2 | `110xxxxx 10xxxxxx` |
| `U+0800`–`U+FFFF`, excluding surrogates | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| `U+10000`–`U+10FFFF` | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

The `x` positions carry the scalar value's bits. A decoder also checks legal ranges, rejects overlong forms and excludes surrogate values. Merely matching a leading-byte pattern is insufficient to validate UTF-8. Every valid ASCII byte sequence is also valid UTF-8.

| Text | Unicode | UTF-8 hexadecimal bytes |
|---|---|---|
| A | `U+0041` | `41` |
| é | `U+00E9` | `c3 a9` |
| অ (Bengali letter A) | `U+0985` | `e0 a6 85` |
| 😀 | `U+1F600` | `f0 9f 98 80` |

If your display cannot render a glyph, use the code-point and byte columns; a missing glyph is not automatically an encoding error.

**Worked calculation — é:** `U+00E9` is decimal 233. Its binary payload, padded to eleven bits, is `00011101001`. Split into `00011` and `101001`. Insert these into the two-byte patterns: `11000011` and `10101001` = `c3 a9`.

A different encoding can represent the same text differently. ISO-8859-1 encodes é as one byte `e9`; UTF-8 encodes it as `c3 a9`. A standalone `e9` is not a valid complete UTF-8 sequence. UTF-16 and UTF-32 also represent Unicode, but their serialized byte order matters. Detailed conversion belongs to lesson 23.

### 3.3 Bytes, code points, visual characters and display width

Consider two spellings of the same visible accented letter:

| Representation | Code points | UTF-8 bytes | Default grapheme clusters |
|---|---:|---|---:|
| Precomposed é | 1 (`U+00E9`) | `c3 a9` (2) | 1 |
| e + combining acute accent | 2 (`U+0065 U+0301`) | `65 cc 81` (3) | 1 |

They are canonically equivalent in Unicode, but their bytes differ. A checksum of one is not a checksum of the other. Normalization can change bytes and code-point sequences; do not apply it silently to identifiers or artifacts. Terminal column width is yet another concept and can vary by rendering environment. Counting bytes or code points is not the same as counting grapheme clusters, display columns or model tokens.

### 3.4 Incorrect decoding

```text
original Unicode text: é
         UTF-8 encode: c3 a9
        correct decode: U+00E9
   ISO-8859-1 decode: U+00C3 U+00A9
```

The last interpretation produces mojibake: the bytes were decoded using the wrong rule. Other symptoms include invalid-sequence errors, replacement characters (`U+FFFD`), or unreadable output. A replacement character may also be intentionally present in the source text. Diagnose with original bytes and a trusted encoding declaration; do not guess from the visible symptom alone.

A successful decoding is not proof of intended meaning. For example, single-byte encodings can assign meanings to bytes that were originally intended as UTF-8.

## 4. Newlines, line endings and record boundaries

LF (line feed, `U+000A`) and CR (carriage return, `U+000D`) are control characters. In UTF-8 and ASCII they are stored as `0a` and `0d`.

| Convention | Bytes in UTF-8 | Typical context |
|---|---|---|
| LF | `0a` | Linux and modern Unix-style text |
| CRLF | `0d 0a` | Common Windows text convention and some protocols |
| CR | `0d` | Legacy or format-specific use; not a general Linux newline |

For ASCII or UTF-8 text containing `a` and `b`:

| Content | Exact bytes | Byte count | LF count |
|---|---|---:|---:|
| `a\nb\n` | `61 0a 62 0a` | 4 | 2 |
| `a\r\nb\r\n` | `61 0d 0a 62 0d 0a` | 6 | 2 |
| `a\nb` | `61 0a 62` | 3 | 1 |
| empty | none | 0 | 0 |

Here `\n` and `\r` are notation for actual control characters, not two literal printable characters. A CRLF file may leave a trailing CR in tools that split only on LF. A Bash script with a CRLF interpreter line can fail on Linux because the interpreter path may include the CR byte. Mixed line endings can violate a declared file contract.

In the formal POSIX terminology, a line ends with a newline; the trailing fragment without one is an incomplete line. Many tools and editors also handle an unterminated final fragment, but their behavior may differ. Never infer logical record count solely from LF count; the next lesson develops this distinction further.

```text
CSV example (display view)
id,note
1,"first
second"
2,"done"

Physical lines: 4 (assuming each ends with LF)
Logical CSV records: 3 including header, 2 data records
```

The newline inside a quoted CSV field belongs to a single field. In a simple line-oriented log contract, by contrast, one physical line may represent one event. You need the format and dialect before counting, not just the filename.

## 5. Byte Order Mark (BOM) and invisible bytes

A BOM is associated with `U+FEFF` at the beginning of certain encoded streams. UTF-8 has no endianness choice; its optional BOM is the signature `ef bb bf`. Some consumers accept it, others reject it or include it in the first field if not handled. UTF-16 BOM bytes can signal little-endian (`ff fe`) or big-endian (`fe ff`) serialization when the protocol permits it.

Do not remove every occurrence of `U+FEFF`; an initial signature and an embedded code point are different situations. A BOM-free UTF-8 file is entirely normal. A NUL byte (`00`) is also distinct from the digit zero (`30`), a blank line (`0a`), an empty file and an absent field.

Example: `ef bb bf 69 64 0a` is six bytes: UTF-8 BOM, `i`, `d`, LF. An unaware parser may treat the BOM as part of the header. The correct response depends on the contract, not on blanket stripping.

## 6. Locale: the interpretation environment

A locale defines conventions that programs may use for character handling, ordering, numbers, time and messages. It does not alter file bytes, automatically detect encodings, or force every application to use those conventions.

| Setting | Role when the program honors it |
|---|---|
| `LANG` | Default locale for categories without an overriding setting |
| `LC_ALL` | Overrides all locale categories when nonempty |
| `LC_CTYPE` | Character decoding/classification, case handling and multibyte interpretation |
| `LC_COLLATE` | Collation (sorting), and some regular-expression range/equivalence behavior |
| `LC_NUMERIC` | Numeric formatting, including decimal separator |
| `LC_TIME` | Date/time formatting conventions |
| `LC_MESSAGES` | Localized diagnostic/message conventions |
| `LC_MONETARY` | Monetary formatting conventions |

For a program initializing its locale from the environment, effective precedence for a category is nonempty `LC_ALL`, then nonempty corresponding `LC_*`, then nonempty `LANG`; defaults and unsupported locale handling depend on implementation. GNU gettext can additionally use `LANGUAGE` for translated messages. `LC_TIME` is not a time-zone setting.

```text
stored bytes (unchanged) --> program reads bytes
                             |
                  locale / explicit encoding rules
                             |
                 decoding, classification, ordering
                             |
                    output and diagnostic behavior
```

The `C` (also `POSIX`) locale is useful for explicit ASCII/byte-oriented operations and deterministic byte ordering of simple keys with GNU utilities. A UTF-8 locale permits character-aware operations for tools that implement them. `C.UTF-8` or `C.utf8` is available on many Linux systems, but not guaranteed. A language-specific locale such as `en_US.UTF-8` may require separate installation. Check `locale -a`; do not assume names or install locales on a shared machine.

A UTF-8 locale does not turn a Latin-1 file into UTF-8. Conversely, selecting `C` does not change any UTF-8 byte sequences into ASCII text. Use explicit format-specific encoding settings when a parser provides them. Pin a locale for a documented reproducibility contract only when its semantics suit the task.

## 7. Guided practical work

### 7.1 Safe environment and tool admission

Use an approved Ubuntu LTS VM, WSL 2 guest-native filesystem, or isolated native Linux workspace with Bash and ordinary-user permissions. An authorized unprivileged Linux container is also suitable for these local examples. BusyBox/BSD tools and other shells can differ. Windows PowerShell is not the target shell. No system configuration changes, package installation, external network, root, or expensive compute are required.

Work in a trusted, private, writable parent directory, not in a production repository or a shared writable tree. Use only the tiny synthetic fixtures below. Avoid device files, sockets, FIFOs, unknown symlinks and confidential content. All byte dumps are capped at 64 bytes per file. The generated data occupy much less than 1 KiB; allow at least 1 MiB of free space and adequate inodes. Do not apply these examples to untrusted compressed inputs. If a command fails unexpectedly, stop the exercise and diagnose; do not continue from a partially created fixture.

In the following dedicated Bash shell, run setup once. The setup changes the working directory and umask only in this session. `exit` terminates that shell on an admission failure.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Non-root lab required' >&2
    exit 1
fi
pwd -P
df -h .
df -i .
for tool in id df mkdir od file locale mktemp wc grep sort sha256sum; do
    command -v "$tool" || exit 1
done
printf '%s\n' "$BASH_VERSION"
od --version
file --version
wc --version
grep --version
sort --version
locale -a
```

Check the displayed directory and capacity yourself before continuing. Require each inspection command to succeed; if an unexpected nonzero status appears, inspect stderr and stop. In particular, the setup uses explicit failure checks rather than depending on Bash errexit. Version and locale outputs vary; record them rather than expecting exact strings. If `file` or a UTF-8 locale is absent, the relevant live exercise is pending until available in an authorized lab; do not bypass admission with administrator access.

```bash
umask 077
lab=$(mktemp -d ./text-bytes.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input || exit 1
set -o pipefail
# Use explicit status checks; the grep exercise intentionally returns 1.
set +e

printf 'a\nb\n' > input/lf.txt || exit 1
printf 'a\r\nb\r\n' > input/crlf.txt || exit 1
printf 'a\nb' > input/no-final-lf.txt || exit 1
printf 'a\r\nb\n' > input/mixed.txt || exit 1
printf 'A\303\251\r\n' > input/utf8.txt || exit 1
printf '\145\314\201' > input/combining.txt || exit 1
printf '\351' > input/latin1.txt || exit 1
printf '\357\273\277id\n' > input/bom.txt || exit 1
printf '\000ABC\377' > input/binary.bin || exit 1
printf '' > input/empty.txt || exit 1

sha256sum input/* > input-before.sha256 || exit 1
pwd -P
```

`printf` interprets octal escapes in its fixed format string; `\303` is octal for hex `c3`. This makes fixture generation independent of editor encoding. Never use untrusted text as a `printf` format string; for arbitrary literal strings use `printf '%s' "$value"`. The redirections above create new files in the newly created directory; they must not target existing valuable files. The glob for the checksum manifest is restricted to this known, nonempty synthetic directory with fixed names.

### 7.2 Experiment A — inspect bytes rather than render them

```bash
od -An -tx1 -v -N 64 input/utf8.txt
od -An -tx1 -v -N 64 input/combining.txt
od -An -tx1 -v -N 64 input/latin1.txt
od -An -tx1 -v -N 64 input/bom.txt
od -An -tx1 -v -N 64 input/binary.bin
```

Illustrative expected stdout, one output line per command:

```text
41 c3 a9 0d 0a
65 cc 81
e9
ef bb bf 69 64 0a
00 41 42 43 ff
```

`od` displays the bytes without writing their original control characters to the terminal. Its usual success status is 0; unreadable input or invalid options produce a nonzero status and may produce partial output. After each inspection, use `printf 'status=%s\n' "$?"` immediately if you need to record the status.

| Option | Meaning |
|---|---|
| `-An` | Suppress printed file offsets |
| `-tx1` | Hexadecimal, one byte per output element |
| `-v` | Print repeated output groups rather than abbreviating them |
| `-N 64` | Read at most 64 input bytes |

GNU syntax permits the compact option forms shown. Use `od -Ax -tx1 -N 64 FILE` when you need hexadecimal offsets. The display is a representation, not a converted file or an encoding validator. A capped prefix cannot establish whole-file validity.

For the roadmap's stdin example:

```bash
printf 'A\303\251\r\n' | od -An -tx1
```

Expect `41 c3 a9 0d 0a`. Count five bytes and four Unicode code points (A, é, CR, LF). The line ending is CRLF. With `pipefail` enabled, check the status of the pipeline immediately if executing it independently.

### 7.3 Experiment B — inspect the newline contract

```bash
od -An -tx1 -v -N 64 input/lf.txt
od -An -tx1 -v -N 64 input/crlf.txt
od -An -tx1 -v -N 64 input/no-final-lf.txt
od -An -tx1 -v -N 64 input/mixed.txt
od -An -tx1 -v -N 64 input/empty.txt
wc -l -c < input/no-final-lf.txt
```

Expected byte dumps:

```text
61 0a 62 0a
61 0d 0a 62 0d 0a
61 0a 62
61 0d 0a 62 0a
```

The final command reports `1 3` (spacing may vary): one LF and three bytes. `wc -l` counts LF on these fixtures, not unterminated logical fragments. Lesson 02 covers full counting semantics. For `empty.txt`, the byte dump with suppressed offsets is empty; empty output is a valid observation, not proof of an execution failure.

### 7.4 Experiment C — classification is a clue

```bash
file -b -- input/utf8.txt
file -b --mime-encoding -- input/utf8.txt
file -b -- input/latin1.txt
file -b -- input/binary.bin
file -b -- input/empty.txt
```

`file` examines file metadata and content using tests, magic patterns and text/language heuristics. `-b` suppresses filename prefixes; `--mime-encoding` reports its encoding classification. A common result for the UTF-8 fixture is UTF-8 text with CRLF line terminators, and its MIME encoding classification is `utf-8`. The other labels depend on version and magic database. Record actual output, not a forced label.

`file` may successfully report an error-like classification for an inaccessible operand unless error-handling options are used; inspect diagnostics and do not use its default exit status alone as a validation gate. For this lesson, inspect only known tiny regular files in the private directory. Do not use `file` as a security scanner or blindly decompress unknown files. Do not use `cat` to display an unknown binary or raw secret-containing text.

### 7.5 Experiment D — compare locales without modifying the files

```bash
locale
LC_ALL=C locale charmap
locale -a
```

Typical `C` charmap on glibc: `ANSI_X3.4-1968` (ASCII). Select a UTF-8 locale from the actual list; the next commands assume `C.utf8` is installed. If a different UTF-8 locale is listed, substitute its exact name throughout.

```bash
utf_locale=C.utf8
LC_ALL="$utf_locale" locale charmap
```

Require UTF-8 output with no locale warning before continuing. If unavailable, skip the UTF-8 portion and record the live verification gap.

```bash
LC_ALL=C wc -c < input/utf8.txt
LC_ALL="$utf_locale" wc -c < input/utf8.txt
LC_ALL="$utf_locale" wc -m < input/utf8.txt
```

On GNU `wc` with a working UTF-8 locale, expected values are `5`, `5`, `4`. Byte counts remain constant. The character count includes A, é, CR and LF. Do not infer grapheme count or record count from it.

Compare classification of one known non-ASCII letter. `grep` and its regex syntax are introduced formally in SC02; here the pattern simply asks whether the entire line is a single alphabetic character.

```bash
printf '\303\251\n' > input/letter.txt || exit 1
LC_ALL=C grep -x '[[:alpha:]]' input/letter.txt
printf 'status=%s\n' "$?"
LC_ALL="$utf_locale" grep -x '[[:alpha:]]' input/letter.txt
printf 'status=%s\n' "$?"
```

Expected on GNU grep with glibc `C` and `C.utf8`: first command emits no matching line and status 1; second prints é and status 0. This intentional no-match is not a failure to read input. Status 2 indicates an error in GNU grep. Capture status immediately; subsequent commands change `$?`. The exact classification can depend on locale/implementation. No need to install another locale to force a result.

Ordering illustration:

```bash
printf 'b\nA\na\n' > input/keys.txt || exit 1
LC_ALL=C sort input/keys.txt
```

Expected:

```text
A
a
b
```

A different locale may collate these keys differently; a UTF-8 locale need not produce different ordering for every fixture. Lesson 10 explains sorting keys and stability. Use command-local assignments rather than globally changing your login environment.

### 7.6 Verify integrity, record evidence and close the lab

```bash
sha256sum -c input-before.sha256
```

Expected: each of the ten initial files reports `OK`. The two later files were intentionally created after the baseline, so they are not covered by it. A checksum verifies the bytes against this baseline, not semantic correctness, authorization or trusted origin.

Record the following in your private learning notes: tool versions, installed locale, exact commands, fixture names, expected and observed bytes, exit statuses, discrepancies, and original-file checksum result. Include a separate entry for any skipped exercise. Do not record your full environment or personal absolute paths in evidence intended for sharing.

Keep your fixtures for the independent exercise or close the dedicated shell (`exit`) after recording evidence. To clean up later, verify the exact lab directory and ownership and remove only the known synthetic files and directory using the upstream safe-cleanup procedure; do not use broad recursive deletion. If a setup step failed, preserve the error and recreate a fresh workspace rather than overwriting the incomplete one.

## 8. Engineering troubleshooting and decisions

| Symptom | Possible explanation | Safe next step |
|---|---|---|
| Visible accented text is garbled | Decoder selected wrong encoding; display issue | Inspect original bytes, compare declared encoding and terminal support |
| UTF-8 parsing fails | Invalid/truncated sequence or wrong declared encoding | Preserve original, identify offending bytes using a bounded inspection; defer conversion to lesson 23 |
| First header does not match `id` | Initial BOM or other invisible bytes | Inspect beginning; confirm consumer's BOM policy |
| Shell script fails to find interpreter | CRLF on interpreter line, wrong interpreter or other cause | Inspect shebang bytes without executing it; verify environment |
| Two tools disagree on count | Different units, locale, final LF or structured record rules | Compare byte, character, LF and format-aware counts |
| Search results differ between machines | Locale, regex implementation, encoding, versions or scope differ | Record exact environment and compare on a fixed synthetic input |
| File named `.txt` appears binary | Extension is inaccurate or content has unusual encoding | Inspect metadata and bounded bytes, then consult format declaration |
| Locale warning | Requested locale not installed or invalid | Inspect `locale -a`; choose an admitted locale, not system-wide modifications |

Follow this sequence for a newly encountered authorized dataset:

1. Confirm permission, file type and resource scope.
2. Preserve input and obtain its declared format, encoding and record conventions.
3. Inspect a bounded prefix in hex and compare against expectations.
4. Select the correct decoder/parser and locale explicitly where relevant.
5. Perform full validation when correctness is required; a preview is not enough.
6. Record assumptions, anomalies, tool versions and verified results. Stop if the contract remains uncertain.

### 8.1 Trade-offs and applications

| Engineering area | Example of this lesson's importance |
|---|---|
| Software/backend engineering | Diagnose interpreter-line failures, malformed request text or unexpected headers |
| Data engineering | Avoid misreading quoted records, losing identifiers or corrupting multilingual ingestion |
| DevOps/SRE/platform engineering | Keep command output and diagnostic filtering reproducible across servers |
| ML/MLOps/Generative AI | Preserve multilingual dataset bytes, distinguish code points from model tokens, and recognize binary model artifacts |
| AI agents and infrastructure | Inspect synthetic tool output and log encoding before automation; do not grant broad filesystem access |

Byte-level inspection is cheap and reliable for small known prefixes but cannot prove full semantic correctness. Unicode-aware processing better reflects text semantics but can change matching and ordering behavior relative to the C locale. Explicit encoding validation and format-aware parsing cost engineering effort, but prevent silent corruption. Do not confuse these foundational techniques with full production-grade data validation, model monitoring or distributed pipelines.

## 9. Independent practice (attempt before requesting solutions)

Use a fresh admitted sandbox and synthetic inputs. Predict results before running any command. Do not copy the guided output into your evidence.

1. Construct a fixture containing `B`, a Bengali letter `অ`, and LF. Predict every UTF-8 byte, total bytes and code points; verify with `od`.
2. Create three files with the same two printable records: LF terminated, CRLF terminated and no final LF. Predict each byte count and LF count. Explain the discrepancies.
3. Construct precomposed and decomposed versions of an accented letter. Compare bytes and character counts under an admitted UTF-8 locale. Explain why visually similar content can have different hashes.
4. Create a deliberately invalid UTF-8 fragment and a valid ASCII fixture. Inspect only bounded byte dumps and explain why the invalid fragment cannot be accepted as a complete UTF-8 string. Do not silently repair it.
5. Compare a known synthetic header with and without a UTF-8 BOM. Propose a parser admission rule; do not modify the source.
6. Use a different synthetic non-ASCII alphabetic character to test the locale-sensitive grep example; predict statuses and document any environment-specific difference.
7. Design a CSV example in which LF count differs from the number of logical records. Explain which parser property is needed to obtain a correct record count (formal CSV tooling follows in SC08).
8. Write a short intake decision for an unknown `.txt` file whose prefix contains NUL bytes. Explain what is known, what is unknown, and what must be verified before processing it.

## 10. Mastery gate and next lesson

Do not advance just because the commands ran. The lesson is complete when you can independently provide all of the following:

| Mandatory lesson evidence | Acceptance condition |
|---|---|
| Concepts | Correctly distinguish byte, code point, grapheme, encoding, format, line and record |
| Byte reasoning | Predict and verify independent UTF-8, LF/CRLF, BOM and NUL fixtures |
| Locale reasoning | Explain precedence and demonstrate a controlled C versus available UTF-8 locale comparison |
| Safety | Non-root, authorized bounded workspace; no raw unknown binary display or modifications to existing data |
| Validation | Explain why a heuristic or byte prefix cannot certify whole-file validity |
| Reproducibility | Record tool versions, locale, statuses, expected vs observed bytes and checksum evidence |
| Independent transfer | Complete the exercises without copying a complete solution and explain the results |

If any required tool or locale is unavailable, mark that practical component pending. Revisit the relevant concept and repeat the independent exercise after remediation. No guided completion alone establishes mastery.

**Next lesson:** [02-wc-line-word-byte-counts-and-data-volume.md](02-wc-line-word-byte-counts-and-data-volume.md). It expands the byte, character and newline distinctions into accurate data-volume estimates and count reconciliation.

**Later connections:** Lesson 03 covers bounded previews; SC02 covers search and regex semantics; SC07 deepens binary inspection, encoding conversion and line-ending normalization; SC08 introduces format-aware parsing; SC10 integrates validation and reproducibility. Return to this lesson when an encoding or record-boundary assumption becomes uncertain.
