# Sed: Capture Groups, Multiple Expressions, and Safe File Edits

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC04-Text-Transformation-and-Stream-Editing/`  
**File:** `14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md`  
**Scheduled position:** 14/59 · Version 1.0 · Reviewed candidate  
**Suggested study time:** 4–6 hours, excluding remediation. Advance by demonstrated mastery rather than elapsed time.

## 1. Purpose and learning outcomes

In file 13, you learned to select a line and substitute a matching substring. In this lesson you will preserve the parts of a match that matter, rearrange fields, compose transformations, and verify that edited results are safe to use. For example, a synthetic record `user=demo token=SYNTHETIC123` must become `user=synthetic token=[REDACTED]` without accidentally exposing the token or modifying unrelated fields. A command that exits successfully is not enough: the output must satisfy a declared contract.

By completing the lesson, you should independently be able to:

- Identify complete matches and capture groups; distinguish a matching backreference from a replacement backreference.
- Use BRE and ERE grouping, `&`, escaped literals and alternative delimiters correctly.
- Compose ordered transformations through `-e` and `-f`, tracing intermediate pattern space and explaining why order matters.
- Explain shell quoting, regex parsing and replacement parsing as separate layers.
- Explain GNU and other sed implementations' in-place editing, backup and filesystem implications without executing in-place edits in this course.
- Construct separate, private outputs; verify source preservation, output correctness and recovery from failure.
- Implement a narrowly defined synthetic redaction policy, reject unsupported input, and demonstrate positive and negative tests.
- Choose an appropriate tool for data formats, manage resource budgets, and distinguish evidence of execution from evidence of correctness.

The target is safe local text transformation, not production anonymization, a general structured-data parser, distributed transactions, or advanced sed programming. Later lessons own encoding conversion, structured parsing, validation, pipeline failures and robust publication. No real credentials or customer data are used.

## 2. Prerequisites and learning sequence

| Prerequisite | Entry diagnostic |
|---|---|
| Stage 0 data representation, storage and filesystem fundamentals | Explain file bytes, a pathname, an inode and a directory entry. |
| Stage 1 overview, command-line and filesystem administration modules | Explain quoting, output redirection, file permissions, links, backups, pipeline status and `mktemp`. |
| [01 — Encoding and locale](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Explain why UTF-8 characters may span bytes and why LC_ALL=C is useful for ASCII contracts. |
| [02 — wc](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Explain why a missing final LF affects newline counts. |
| [04 — grep](../SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md) and [06 — regex](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Construct a whole-line ASCII pattern and distinguish no match from an error. |
| [08 — cut](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md) | State the grammar needed before extracting delimiter-separated fields. |
| [12 — tr](12-tr-translation-deletion-and-squeezing.md) | Distinguish character mapping from substring replacement. |
| [13 — sed basics](13-sed-addresses-substitution-and-stream-editing.md) | Predict automatic printing, `-n`, `p`, `d`, first and global substitution. |

Revisit the relevant prerequisite if you cannot explain a diagnostic. The previous files' existence does not establish learner mastery. Study in this order: matching and capturing → replacement grammar → composition → safe output and backup reasoning → strict redaction contract → fault tests → independent exercises. Before each practical block, predict the bytes, exit status and filesystem effects. Then compare actual observations against a separately reasoned expected result.

## 3. Capture groups: preserve structure while changing text

### 3.1 Complete match versus captured subexpression

A regular expression describes matching text. Parentheses group subexpressions. A capturing group remembers the substring matched by that part of the expression for the current match. In BRE use escaped parentheses `\(` and `\)`; in ERE (`sed -E`) use ordinary parentheses. The shell must pass those characters intact.

Consider the record `req-12:ERROR` with pattern `^(req-[0-9]+):([A-Z]+)$` in ERE under the C locale.

```text
Pattern:  ^ (req-[0-9]+) : ([A-Z]+) $
             group 1         group 2
Input:      req-12      :    ERROR
Whole match: req-12:ERROR
Group 1:     req-12
Group 2:     ERROR
Replacement: \2 \1
Result:      ERROR req-12
```

The anchors constrain the start and end of the pattern space but consume no characters. The colon is a literal separator. `[0-9]+` requires one or more ASCII digits under the stated locale. `[A-Z]+` requires one or more uppercase ASCII letters. This pattern recognizes a syntactic shape; it does not prove that the ID exists or that ERROR is an allowed severity. Use a separate domain contract when needed.

Group numbers follow opening-parenthesis order, not closing order. For `((ab)(cd))`, group 1 is `abcd`, group 2 is `ab`, group 3 is `cd`. Parentheses used for grouping may therefore alter later group numbers. Standard sed replacement references use digits 1–9. Do not interpret `\10` as a portable reference to group ten; it can mean group 1 followed by a literal zero. POSIX sed BRE has no general noncapturing-group syntax; do not copy `(?:...)` from a PCRE example.

### 3.2 Matching backreference versus replacement backreference

In the pattern, a backreference asks the engine to match the previously captured text again. In the replacement, it inserts the captured substring. These are different actions.

| Dialect | Group syntax | Example of pattern backreference | Replacement references |
|---|---|---|---|
| POSIX BRE | `\(abc\)` | `^\([a-z][a-z]*\):\1$` | `\1`, ..., `\9` |
| ERE in GNU sed | `(abc)` | `^([a-z]+):\1$` | `\1`, ..., `\9` |
| Portable ERE | `(abc)` | Do not rely on pattern backreferences | Captured groups in sed replacement are supported in implementations with ERE mode |
| PCRE-style engines | Engine-specific | Often `\1`, named groups may exist | Replacement syntax is API/tool specific |

In the example `abc:abc` the second field equals the first and matches the BRE. `abc:abd` fails. The pattern `^([a-z]+):([a-z]+)$` in ERE simply captures two independently matching words; it does not enforce equality. Captures are local to each regex evaluation. A second `-e` expression cannot borrow a capture from the first one. An optional group may participate with an empty match or not participate at all; GNU sed's replacement of an unmatched existing group is empty. A reference to a group that does not exist in the pattern can be a script error. Do not assume the same rules in other engines.

### 3.3 Building a capture-based transformation

1. Define the accepted record format with positive and negative examples.
2. Identify what must be retained, removed and reordered.
3. Construct an anchored pattern, starting with the simplest grammar.
4. Mark groups in left-to-right opening-parenthesis order.
5. Write the replacement in terms of those group numbers, not field positions.
6. Predict what happens to lines that do not match. Plain `s` leaves them unchanged; `-n` with `s///p` suppresses them, which can hide rejected records if used carelessly.
7. Verify both the matching policy and the entire resulting dataset.

A common trap is to use `.*` for a field whose separator also appears later. For `a:b:c`, `(.*):(.*)` can capture `a:b` and `c` under POSIX leftmost-longest rules. If exactly two nonempty colon-separated fields are required, use `^([^:]+):([^:]+)$` instead. Do not let a loosely specified pattern become your data contract.

## 4. Replacement syntax, delimiters and escaping

The basic syntax is `s<delimiter>pattern<delimiter>replacement<delimiter>flags`. In sed's replacement grammar, `&` expands to the complete matched text; `\1` expands to the first capture. The unmatched prefix and suffix outside the whole match remain in pattern space, so `s/ab/[&]/` changes `xxabyy` to `xx[ab]yy`, not merely `[ab]`.

| Replacement fragment | Meaning |
|---|---|
| `&` | Entire matched substring |
| `\1` | Group 1 substring |
| `\2-\1` | Group 2, a hyphen, group 1 |
| `\&` | Literal ampersand |
| `\\` | Literal backslash |
| Escaped chosen delimiter | Literal delimiter |
| Empty replacement | Remove matching substring |

GNU sed also supports nonportable replacement case modifiers such as `\L`, `\U`, `\l`, `\u`, and `\E`. These are not the same as ERE mode `-E`. They operate on replacement text and have scope rules; this lesson does not depend on them. For arbitrary Unicode case conversion, case folding and normalization, choose a tool that implements the required text semantics.

### 4.1 Separate the three parsing layers

```text
Shell source:       sed -E 's/^([a-z]+):([0-9]+)$/\2:\1/' input.txt
                              |
Shell argv:         s/^([a-z]+):([0-9]+)$/\2:\1/
                              |
Regex engine:       ^([a-z]+):([0-9]+)$
                              |
Replacement:       group 2 + ':' + group 1
```

Single quotes around a constant script prevent the shell from interpreting backslashes, dollar signs, glob characters and command substitutions. They are not passed as literal quote bytes to sed. Double quotes still allow expansion and may change backslashes in specific contexts. Quote file paths separately: `sed -E -e 's/old/new/' -- "$input"` on GNU sed. The `--` terminates option parsing but does not turn a lone `-` into an ordinary filename; use a known path such as `./-` if necessary.

A slash is conventional, not mandatory. A delimiter such as `#` is often easier for paths. `s#/old/path#/new/path#` avoids escaping both path slashes. If your delimiter appears in the pattern or replacement, escape it in the correct layer. Use a fixed, reviewed program rather than constructing a script from untrusted search or replacement values. Escaping just one character is not a general solution to script injection. In particular, untrusted `&` can reproduce sensitive matches, a delimiter can end a replacement, and GNU commands or flags can read files, write files or execute shell programs. GNU `--sandbox` disables sed's auxiliary read/write and execution commands, but it is not an OS sandbox or protection from expensive regexes.

### 4.2 Flags and matching behavior

The default `s` replaces the first match per pattern space. `g` replaces all nonoverlapping matches; a numeric flag selects a numbered match; `p` prints if a substitution took place. `-n` suppresses automatic printing, not substitutions. Without `-n`, using `s///p` can produce duplicates. A successful substitution may leave the same bytes (e.g. replace `a` with `a`). Sed success status is not a count of changed records. When validating a transformation, compare expected records independently rather than using successful status alone.

## 5. Multiple expressions and script files

### 5.1 Ordered execution

`sed -e SCRIPT1 -e SCRIPT2 FILE` constructs one editing program. `sed -f SCRIPTFILE FILE` loads commands from a trusted file. You can combine options: `sed -e FIRST -f SCRIPTFILE -e LAST FILE`. Commands are appended in specified order. Under the simple cycle from file 13, every input line enters the program and flows through the ordered commands before normal printing. It is not three independent reads of the file. Address selection sees the current pattern space, which can already be modified by earlier commands. Commands such as `d` can terminate the cycle before later commands execute.

```text
read original line
  -> command 1 checks address and transforms current pattern space
  -> command 2 checks address on that updated space
  -> command 3 may print or transform again
  -> default output unless -n or a command changes the cycle
```

Example with original `old`: `s/old/new/` followed by `s/new/final/` produces `final`. Reversing the order produces `new`. This is a dependency, not a cosmetic ordering preference. Similarly, if you redact tokens *after* discarding their labels, a label-based rule may no longer match. Define the policy before composing commands.

### 5.2 Script-file design

A small trusted script is easier to review and version than a long inline command. Use one command per line, explanatory comments and meaningful script names. Maintain explicit dialect and locale requirements. A script file contains sed syntax, not Bash syntax: do not surround each command with shell single quotes inside the file. `cat <<'SED' ... SED` creates a literal here-document in Bash; quoting the delimiter prevents shell expansion of its contents. Review scripts before running them. Never execute a downloaded or AI-generated sed script merely because it looks short. Prefer constant scripts using only the required commands.

| Composition choice | Advantage | Cost or limitation |
|---|---|---|
| Single substitution | Easy to reason about | Cannot express unrelated transformations cleanly |
| Multiple `-e` options | Small, readable composition | Order interactions require explicit tests |
| `-f` script | Versionable, reviewable and reusable | Requires trusted script provenance and deployment |
| Separate pipeline stages | Each stage can have its own verification | Additional processes, pipe failures and intermediate exposure risk |
| Format-aware program | Handles actual data structure and complex validation | More implementation and testing effort |

Do not choose sed just because it is a shell utility. If a transformation requires parsing nested JSON or handling a quoted multiline CSV field, use an appropriate parser in later lessons. A text substitution may produce syntactically valid yet semantically incorrect data.

## 6. File editing, backups and filesystem semantics

### 6.1 Read–transform–write is not necessarily in-place editing

By default, sed reads a source and sends transformed text to stdout. `>` is a shell operation: if it points to an existing input path (or an alias of the same inode), the shell can truncate that file before sed begins. Never use source-to-source redirection. Reading through a pipe does not prevent the truncation hazard.

In GNU sed, the option `-i[SUFFIX]` directs output to a temporary file, which is then used to replace the original pathname. With a suffix, the original pathname is renamed to a backup name before the temporary file is installed. Without a suffix there is no automatic backup. The input inode is not simply edited byte by byte. A hard-linked alias may still point to the old inode, a symlink may be replaced rather than followed by default, and open descriptors can refer to the old file. GNU `--follow-symlinks` changes symlink behavior and may target a file outside the intended path; it does not preserve hard-link identity. GNU sed can create a backup even when the transformation does not change the bytes. A backup is not proof of correct new content, and a backup created alongside a source shares many of its failure and confidentiality risks.

**Course rule:** Do not execute in-place sed editing. Learn the syntax and risks conceptually; every practical exercise uses separate files in a private sandbox. Even if a suffix is present, do not execute the in-place forms in this lesson.

| Implementation | Conceptual option syntax (not an execution instruction) | Compatibility notes |
|---|---|---|
| GNU sed 4.9 | `-i[SUFFIX]`, e.g. attached `.bak` suffix | Optional argument is attached; `-i` alone has no backup. `-i` implies per-file separation (`-s`). |
| OpenBSD sed | `-i[extension]` | Nonportable extension; per-file state resets documented. Zero-length extension means no backup. |
| Other BSD/macOS variants | Check local `man sed`; some require an explicit extension operand | An empty quoted operand can mean no backup on variants requiring an argument; do not transfer GNU syntax blindly. |
| POSIX core | No portable `-i` requirement | Use stdout and explicit staging instead. |

GNU short-option combination is ambiguous if you assume every following letter is a separate option. For example, `-Ei` means ERE plus in-place without suffix; `-iE` means in-place with backup suffix `E` in GNU sed. Avoid both. Combining `-n` and `-i` without explicit output can replace a source with an empty file. Multi-file editing is not a transaction: one file may change before another fails. Backups may be overwritten on subsequent runs or collide with existing names. Tool exit success does not prove correct metadata, ACLs, extended attributes, ownership or link behavior.

### 6.2 What changes at the filesystem level?

```text
Before replacement:    path A --------> inode 100 (original bytes)
                       hard-link B ---> inode 100
                       open FD -------> inode 100
                       stage ---------> inode 200 (validated bytes)

After same-filesystem rename of stage over A:
                       path A --------> inode 200
                       hard-link B ---> inode 100
                       open FD -------> inode 100
```

The numbers are illustrative, not measured. Rename can provide atomic namespace visibility for a single file on the same filesystem: a new opener sees the old or new file rather than an intermediate byte sequence. It does not make a group of files transactional, prevent competing writers, guarantee persistence after power loss, preserve metadata or update existing file descriptors. A durable design may require synchronizing file contents and the containing directory, and filesystem-specific behavior must be checked. Moving across filesystems may copy then remove rather than rename. Use a same-directory stage and trusted single-writer workspace; file 37 deepens publication and idempotency.

### 6.3 Backup versus staged output versus recovery

- A backup is a separate known-good copy of the original or previously accepted version. Validate its bytes against the source, record its digest, restrict access and ensure it can be restored. A checksum verifies byte equality against a trusted reference, not provenance authenticity.
- A staged output is a candidate result, not yet published. It can be incomplete even when the producer generated some bytes. Validate status, schema, record counts, expected content and permitted changes before publishing.
- A recovery action restores a known-good output when required, through a fresh checked stage. Do not overwrite the only recovery copy, or assume that a failed edit automatically rolls back.

For an explicitly authorized edit, independently copy the original to a fresh private backup path and verify it with `cmp` and a trusted digest before any replacement. In these exercises the input is never replaced, and the backup protects only a disposable previous output. Use a new, uniquely named backup and temporary file; never follow arbitrary destination symlinks. The course's lab uses only privately owned files without concurrent mutation. `test -f` follows symlinks, so check `-L` as well, and never treat these checks as race-safe in an attacker-controlled directory. Stop if the target is not the intended regular file or absent. Avoid broad scans, global permissions changes and privileged operations. In a shared environment, escalate to a reviewed deployment mechanism with locking, version control, audit and metadata preservation requirements rather than copying a lab recipe.

## 7. Controlled redaction is a data contract, not an assurance claim

Redaction replaces or removes sensitive content under a policy. Masking one field does not make a dataset anonymous. Remaining fields, timestamps, request identifiers, payloads and correlations may still identify people or disclose confidential information. Redaction must cover all allowed input forms or fail closed when the input is unsupported. Prefer minimizing sensitive data at collection and using structured field whitelisting when possible. Never use actual tokens, passwords, personal information, production logs or customer data in this lesson.

The roadmap demonstration is deliberately narrow:

```text
Input:  user=demo token=SYNTHETIC123
Rule 1: (token=)[^ ]+    -> \1[REDACTED]
Rule 2: user=demo        -> user=synthetic
Output: user=synthetic token=[REDACTED]
```

`(token=)` captures the label, `[^ ]+` matches one or more non-space characters, and the replacement preserves the label but discards the captured value. The second replacement changes the user field. Neither rule checks an entire record or understands escaping. The literal-space negation can match a tab, a CR or a quote. A token label can appear in another field. For that reason the bare demonstration is used only for the known synthetic input; do not run it on unknown or confidential logs.

### 7.1 Strict exercise grammar

For the controlled pipeline below, define input as a nonempty bounded ASCII text file, LF-terminated, with one record per line, exactly two fields in the following order:

```text
user=<one or more lowercase ASCII letters> token=SYNTHETIC<one or more ASCII digits>\n
```

One ASCII space separates the fields. No extra spaces, tabs, quotes, CR, additional fields or multiline continuations are accepted. IDs and labels are explicitly synthetic. The allowed records are recognized by `user=[a-z]+ token=SYNTHETIC[0-9]+` using full-line ERE matching under LC_ALL=C. The transformation changes only `user=demo` to `user=synthetic`, preserves every other valid user and replaces the complete token value with `[REDACTED]`. Record order and count must remain unchanged. Input grammar rejects already redacted data; repeating the workflow on the same original is deterministic, but the original-to-output contract does not accept the output as fresh raw input.

| Input form | Expected decision | Reason |
|---|---|---|
| `user=demo token=SYNTHETIC123` | Accept | Exact grammar |
| `user=alice token=SYNTHETIC7` | Accept | Other valid user preserved |
| `user=demo TOKEN=SYNTHETIC123` | Reject | Unsupported label |
| `user=demo api_key=SYNTHETIC123` | Reject | Different secret field |
| `user=demo token="SYNTHETIC123"` | Reject | Unsupported quoted value |
| `user=demo token=SYNTHETIC\ 123` | Reject | Escaped whitespace not supported |
| `user=demo token=` | Reject | Missing value |
| `user=demo token=SYNTHETIC123 note=extra` | Reject | Extra field |
| Record missing final LF | Reject | Input framing contract |
| Empty file | Reject | Nonempty input contract |

False negative: a sensitive value is missed, e.g. a rule only matches lowercase `token=` and the input uses `TOKEN=`. False positive: a benign substring is transformed, e.g. matching `token=` inside `not_token=` or changing a literal label in a quoted message. A full-line allowlist prevents these examples from entering this particular pipeline. It cannot prove that arbitrary future formats contain no sensitive fields. For real systems, use reviewed schema-based policies, approved data handling, representative adversarial testing and appropriately qualified security review.

### 7.2 Verification design

```text
bounded immutable input
    -> check framing, size, grammar and accessibility
    -> reject entire run on unsupported record or I/O failure
    -> transform into private stage
    -> check output shape and exact expected permitted changes
    -> check counts and original integrity
    -> publish known target only on success
    -> retain sanitized evidence; dispose of scratch per policy
```

A leak search alone is insufficient: it could succeed because every record was dropped, or because it searched only one spelling. Count reconciliation alone is insufficient: records can be corrupted with no count change. Compare expected bytes or independently parsed field values, check order and preserve input hashes. For a declared small fixture, a manually constructed golden output is a strong independent oracle. Do not generate the oracle with the same sed expressions you are trying to verify.

## 8. Practical environment and admission

The guided work assumes GNU sed 4.9 behavior, Bash, GNU coreutils and GNU grep in an authorized local Linux environment. Use a non-root user in a private directory on a Linux-native filesystem; WSL Linux guest storage or an authorized VM is suitable if the requirements hold. On Windows-mounted WSL paths, containers and network filesystems, permissions, symlinks, rename and metadata can differ. Do not install packages or change system configuration merely to follow this lesson. Check local `man sed` and `sed --version` first. If GNU options are unavailable, use the portable conceptual exercises and mark GNU-specific live verification pending.

The example workspace is small: each fixture is well below 1 KiB, total initial input below 1 MiB, scratch budget 100 MiB, single user and single writer. Work in an approved private parent, check free blocks and inodes (`df -h .`, `df -i .`), available memory, and command provenance (`command -v`). Limit any independent fixture to 10 MiB and execute bounded, short tests (suggested 10 seconds per command with GNU `timeout` where applicable). Timeout is not a hard memory, CPU or disk sandbox; do not attempt resource exhaustion. Use fresh workspaces for reruns. If any setup or expected check fails, stop and diagnose. Do not run untrusted scripts, inspect unrelated system logs, or publish sensitive output. Shell examples are instructional; expected outputs below are not claims of execution on your machine.

### Guided block 01 — Build immutable fixtures

Run this setup once in a dedicated Bash session, in an approved writable parent. It starts a unique workspace. All following blocks assume you are in that workspace. `set -e` helps stop simple unexpected failures in this controlled session; it is not a general exception handler. Expected failures below are explicitly checked.

```bash
# GUIDED 01
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
for tool in sed grep tr tail od wc cmp diff sha256sum mktemp cp mv rm chmod mkdir cat stat df id; do
  command -v "$tool" >/dev/null || exit 1
done
umask 077
export LC_ALL=C
set -e
set -o pipefail
version=$(sed --version) || exit 1
[[ $version == *'GNU sed'* ]] || exit 1
lab=$(mktemp -d ./sed-capture-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output scripts expected
printf 'req-12:ERROR\nreq-03:INFO\ninvalid\n' > input/records.txt
printf 'abc:abc\nabc:abd\nxy:xy\n' > input/repeated.txt
printf 'xxabyy\n' > input/amp.txt
printf '/old/path/file\n' > input/path.txt
printf 'old\n' > input/order.txt
printf 'user=demo token=SYNTHETIC123\n' > input/redact.txt
printf 'user=demo token=SYNTHETIC123\nuser=alice token=SYNTHETIC7\n' > input/valid.txt
printf 'user=demo TOKEN=SYNTHETIC123\n' > input/bad-case.txt
printf 'user=demo token="SYNTHETIC123"\n' > input/bad-quote.txt
printf 'user=demo token=SYNTHETIC\\ 123\n' > input/bad-escape.txt
printf 'user=demo api_key=SYNTHETIC123\n' > input/bad-label.txt
printf 'user=demo token=SYNTHETIC123' > input/no-lf.txt
printf 'user=demo token=SYNTHETIC123\r\n' > input/crlf.txt
printf 'user=demo token=SYNTHETIC123\nextra continuation\n' > input/bad-multiline.txt
printf 'user=demo token=SYNTHETIC123 note=extra\n' > input/bad-extra.txt
: > input/empty.txt
printf 'id,note\n1,"literal token=SYNTHETIC123, keep"\n' > input/quoted.csv
printf 'user=synthetic token=[REDACTED]\nuser=alice token=[REDACTED]\n' > expected/redacted.txt
printf 'previous verified report\n' > expected/previous.txt
sha256sum -- input/* > expected/input.sha256
chmod 400 -- input/*
printf 'fixtures=%s\n' "$(wc -l < expected/input.sha256)"
```

Expected stdout:

```text
fixtures=17
```

The fixture inventory is trusted and all names are simple fixed paths, so the glob is bounded to the newly created directory. `chmod 400` is a useful accidental-write guard, not a strong immutability or authorization mechanism; the owner could change the mode and directory permissions can permit replacement. Never use the setup in a preexisting directory. Record the physical path separately if needed for authorized cleanup.

## 9. Guided practice — capture and composition

### Guided block 02 — BRE and ERE groups

```bash
# GUIDED 02
sed -n 's/^\(req-[0-9][0-9]*\):\([A-Z][A-Z]*\)$/\2 \1/p' input/records.txt
sed -En 's/^(req-[0-9]+):([A-Z]+)$/\2 \1/p' input/records.txt
```

Expected stdout:

```text
ERROR req-12
INFO req-03
ERROR req-12
INFO req-03
```

Both patterns accept the same two valid lines. The third line is not printed because of `-n` and the conditional substitution flag. This is a teaching demonstration, not a complete validation pipeline; if the third line were unexpected input, suppressing it without recording a rejection would be data loss. `03` is kept as text, not converted to the number 3.

### Guided block 03 — Backreferences in patterns and nested captures

```bash
# GUIDED 03
sed -n '/^\([a-z][a-z]*\):\1$/p' input/repeated.txt
sed -En '/^([a-z]+):\1$/p' input/repeated.txt
printf 'abcd\n' | sed -E 's/((ab)(cd))/\3-\2-\1/'
```

Expected stdout:

```text
abc:abc
xy:xy
abc:abc
xy:xy
cd-ab-abcd
```

The second command uses a GNU ERE extension in its matching pattern. For portable equality matching use the BRE form or a real field comparison tool. The last command proves nested-group numbering. If a regex reference is moved to another command, captures do not persist across that command boundary.

### Guided block 04 — Whole match, literal ampersand, backslash and delimiter

```bash
# GUIDED 04
sed 's/ab/[&]/' input/amp.txt
sed 's/ab/\&/' input/amp.txt
sed 's/ab/\\/' input/amp.txt
sed 's#/old/path#/new/path#' input/path.txt
printf 'x\n' | sed 's#x#A\#B#'
```

Expected stdout:

```text
xx[ab]yy
xx&yy
xx\yy
/new/path/file
A#B
```

`&` expands to `ab`; `\&` is one literal ampersand; `\\` in the sed replacement is one literal backslash. The outer shell single quotes preserve the editing program. Changing delimiters simplifies path expressions but does not escape arbitrary dynamic data.

### Guided block 05 — Expression ordering and conditional addresses

```bash
# GUIDED 05
sed -e 's/old/new/' -e 's/new/final/' input/order.txt
sed -e 's/new/final/' -e 's/old/new/' input/order.txt
sed -e 's/old/new/' -e '/^new$/s/$/ accepted/' input/order.txt
printf 'a a a\n' | sed 's/a/[&]/g'
```

Expected stdout:

```text
final
new
new accepted
[a] [a] [a]
```

The address `^new$` sees the changed buffer, not the original `old`. The `g` flag applies to nonoverlapping matches within one substitution. Each new expression sees the result of previous expressions; it is not an independent transformation of the original line.

### Guided block 06 — Script files and mixed composition

```bash
# GUIDED 06
cat > scripts/rewrite.sed <<'SED'
# Transform the exact whole-line input shape.
s/^([a-z]+):([0-9]+)$/id=\2 user=\1/
SED
printf 'demo:007\n' | sed --sandbox -E -f scripts/rewrite.sed -e 's/^id=/request_id=/'
printf 'x\n' | sed -e 's/x/ab/' -e 's/\(a\)b/\1/'
```

Expected stdout:

```text
request_id=007 user=demo
a
```

The quoted here-document prevents shell expansion. The first script requires ERE and a matching contract. The second command uses BRE by default; its capture is defined in that expression. The `--sandbox` option is GNU-specific and not a substitute for authorized file access or an OS-level security boundary.

## 10. Guided practice — validation and safe publication

### Guided block 07 — Roadmap redaction demonstration and negative example

```bash
# GUIDED 07
sed -E -e 's/(token=)[^ ]+/\1[REDACTED]/g' -e 's/user=demo/user=synthetic/' input/redact.txt
sed -E -e 's/(token=)[^ ]+/\1[REDACTED]/g' input/bad-case.txt
printf 'not_token=SYNTHETIC999\n' | sed -E 's/(token=)[^ ]+/\1[REDACTED]/g'
```

Expected stdout (all sensitive-looking strings are synthetic):

```text
user=synthetic token=[REDACTED]
user=demo TOKEN=SYNTHETIC123
not_token=[REDACTED]
```

The second line demonstrates a false negative, and the third a false positive. These outputs are intentionally shown only in this synthetic experiment. Never print real rejected secrets to a diagnostic log. The next blocks validate whole input records before running a stricter transformation.

### Guided block 08 — Build and test the input-admission gate

The function is specific to this exercise: ordinary files inside the trusted private directory, bounded size, complete LF framing and a strict two-field ASCII grammar. It returns 2 for unsupported input, 3 for operational failures, and 0 only for accepted input. These are local policy statuses, not universal sed or grep statuses. `grep -v -x` selects invalid physical lines. Avoid quiet mode for the validation scan, because it can terminate early and mask later I/O failures. Redirect selected raw records away from the terminal. Treat status 1 as the expected no-invalid-line result and other errors explicitly.

```bash
# GUIDED 08
validate_raw() {
  local src=$1 size last status
  [[ ! -L $src && -f $src && -r $src ]] || return 3
  size=$(wc -c < "$src") || return 3
  (( size > 0 && size <= 1048576 )) || return 2
  last=$(tail -c 1 -- "$src" | od -An -tx1 | tr -d '[:space:]') || return 3
  [[ $last == 0a ]] || return 2
  if grep -aEvx -e 'user=[a-z]+ token=SYNTHETIC[0-9]+' -- "$src" >/dev/null; then
    return 2
  else
    status=$?
    [[ $status == 1 ]] && return 0
    return 3
  fi
}
validate_raw input/valid.txt
printf 'valid=accepted\n'
for name in bad-case bad-quote bad-escape bad-label no-lf crlf bad-multiline bad-extra empty; do
  if validate_raw "input/$name.txt"; then
    printf 'unexpected acceptance\n' >&2; exit 1
  else
    status=$?; [[ $status == 2 ]] || exit 1
    printf '%s=rejected\n' "$name"
  fi
done
if validate_raw input/absent.txt; then exit 1; else [[ $? == 3 ]] || exit 1; fi
printf 'absent=operational-failure\n'
```

Expected stdout:

```text
valid=accepted
bad-case=rejected
bad-quote=rejected
bad-escape=rejected
bad-label=rejected
no-lf=rejected
crlf=rejected
bad-multiline=rejected
bad-extra=rejected
empty=rejected
absent=operational-failure
```

`grep -a` makes GNU grep treat NUL-containing input as text rather than binary for this scan; the strict full-line ASCII allowlist rejects unexpected bytes. The final-byte check prevents a missing final LF from being accepted by a line-oriented tool. This gate assumes immutable input and a non-racing private environment. It is not a security parser for arbitrary files, and a real log format needs its own grammar and handling policy.

### Guided block 09 — Transform separately and independently verify

```bash
# GUIDED 09
cat > scripts/redact.sed <<'SED'
s/^(user=[a-z]+ token=)SYNTHETIC[0-9]+$/\1[REDACTED]/
s/^user=demo /user=synthetic /
SED
validate_raw input/valid.txt
sed --sandbox -E -f scripts/redact.sed -- input/valid.txt > output/preview.txt
cmp -- expected/redacted.txt output/preview.txt
[[ $(wc -l < input/valid.txt) == "$(wc -l < output/preview.txt)" ]]
if grep -aF -e SYNTHETIC -- output/preview.txt >/dev/null; then exit 1; else [[ $? == 1 ]] || exit 1; fi
printf 'preview=verified\n'
cat -- output/preview.txt
```

Expected stdout:

```text
preview=verified
user=synthetic token=[REDACTED]
user=alice token=[REDACTED]
```

The golden output was defined independently during setup. `cmp` checks exact bytes including newlines and ordering. For a human preview of changes, use a unified diff only on authorized synthetic files; `diff -u` returns 1 when files differ and greater than 1 for errors. A visual diff is not a substitute for the independently defined output contract, and diff output can disclose original tokens, so do not save or display raw production diffs. The leak check is additional evidence for the declared synthetic token grammar, not a universal privacy guarantee. The `demo` replacement is anchored to a complete user field so other values are preserved.

### Guided block 10 — Backup and staged replacement of a disposable output

Create a previous report and a separate known-good backup. Only the new private destination is intended for replacement. Do not replace files in `input/`. The function stages the candidate beside the destination, validates bytes, and renames only on success. It is an introductory single-file exercise, not a production-grade publisher.

```bash
# GUIDED 10
cp -- expected/previous.txt output/published.txt
cp -- output/published.txt output/previous.backup
cmp -- expected/previous.txt output/previous.backup
publish_fixture() (
  local src=$1 dest=output/published.txt tmp
  [[ ! -L $dest && -f $dest ]] || exit 3
  validate_raw "$src" || exit $?
  tmp=$(mktemp output/.stage.XXXXXX) || exit 3
  trap 'rm -f -- "$tmp"' EXIT
  sed --sandbox -E -f scripts/redact.sed -- "$src" > "$tmp" || exit $?
  cmp -s -- expected/redacted.txt "$tmp" || exit 4
  mv -T -- "$tmp" "$dest" || exit $?
)
publish_fixture input/valid.txt
cmp -- expected/redacted.txt output/published.txt
cmp -- expected/previous.txt output/previous.backup
printf 'published=verified\nbackup=verified\n'
```

Expected stdout:

```text
published=verified
backup=verified
```

A Bash subshell isolates the temporary-file cleanup trap. `mktemp` creates a uniquely named private stage; its location in `output/` keeps it on the same filesystem as the fixed destination. The private single-writer assumption prevents races on these paths for the exercise. `mv -T` is GNU-specific and treats the target as a file operand rather than an implicit directory target. Replacing a file with a fresh stage can change metadata. This lab neither preserves arbitrary metadata nor claims crash durability. The backup contains the previous report, not raw tokens; retain it only according to the lab policy.

### Guided block 11 — Fault injection and recovery

First reject an unsupported input. Next simulate a producer that emits a valid-looking record but exits 7; sed alone may finish successfully. Pipefail must prevent treating that stage as complete. Finally restore the verified previous report from the backup through a fresh stage. All write actions remain confined to disposable output paths.

```bash
# GUIDED 11
before=$(sha256sum -- output/published.txt)
if publish_fixture input/bad-case.txt; then exit 1; else [[ $? == 2 ]] || exit 1; fi
[[ $(sha256sum -- output/published.txt) == "$before" ]]
printf 'bad-input=old-output-preserved\n'
if (
  set -o pipefail
  tmp=$(mktemp output/.stage.XXXXXX) || exit 3
  trap 'rm -f -- "$tmp"' EXIT
  (printf 'user=demo token=SYNTHETIC123\n'; exit 7) |
    sed --sandbox -E -f scripts/redact.sed > "$tmp" || exit $?
  exit 0
); then exit 1; else [[ $? == 7 ]] || exit 1; fi
[[ $(sha256sum -- output/published.txt) == "$before" ]]
printf 'producer-failure=old-output-preserved\n'
(
  [[ ! -L output/published.txt && -f output/published.txt ]] || exit 3
  tmp=$(mktemp output/.restore.XXXXXX) || exit 3
  trap 'rm -f -- "$tmp"' EXIT
  cp -- output/previous.backup "$tmp" || exit $?
  cmp -s -- expected/previous.txt "$tmp" || exit 4
  mv -T -- "$tmp" output/published.txt || exit $?
)
cmp -- expected/previous.txt output/published.txt
printf 'recovery=verified\n'
```

Expected stdout:

```text
bad-input=old-output-preserved
producer-failure=old-output-preserved
recovery=verified
```

A failed pipeline may have written nonempty staging output; the failed producer status is propagated and the stage removed. This verifies one bounded scenario, not all failures. `set -e` is not enough, especially inside conditional contexts; explicit checks are used where the failure is relevant. Trap cleanup cannot run after SIGKILL or power loss. On unexpected failures, stop, inspect only the owned workspace, protect the known-good output, and do not blindly rerun an overwrite command.

### Guided block 12 — Final checks, repeatability and structured-data counterexample

```bash
# GUIDED 12
publish_fixture input/valid.txt
first=$(sha256sum -- output/published.txt)
publish_fixture input/valid.txt
[[ $(sha256sum -- output/published.txt) == "$first" ]]
cmp -- expected/redacted.txt output/published.txt
sha256sum -c --status expected/input.sha256
printf 'repeatability=verified\nsource-hashes=verified\n'
printf 'input-bytes='; wc -c < input/valid.txt
printf 'output-bytes='; wc -c < output/published.txt
sed -E 's/(token=)[^ ]+/\1[REDACTED]/g' input/quoted.csv
```

Expected stdout:

```text
repeatability=verified
source-hashes=verified
input-bytes=57
output-bytes=60
id,note
1,"literal token=[REDACTED] keep"
```

The final CSV output is intentionally incorrect: the comma within the quoted value has been consumed along with the token because the regex does not understand CSV grammar. The output can still be valid CSV syntax and yet be semantically damaged. A format-aware parser is required to identify and transform the intended field. The repeated run demonstrates identical bytes for the same immutable input, fixed script, locale and expected result. It is not a claim of exactly-once processing or distributed transaction safety.

## 11. Mathematical reasoning, performance and resource requirements

A substitution's byte effect is local when the encoding and matched text are known. For one match, `output length = input length - matched length + replacement length`. For multiple nonoverlapping substitutions, sum the individual deltas, accounting for any later expressions that match modified text. Count newline bytes separately if record framing can change.

For the two synthetic valid records, reason by components:

| Component | First row | Second row |
|---|---:|---:|
| `user=` | 5 | 5 |
| Original user value | 4 | 5 |
| Space and `token=` | 7 | 7 |
| Original token value | 12 | 10 |
| LF | 1 | 1 |
| Original row bytes | 29 | 28 |
| New user value | 9 | 5 |
| Redacted token value | 10 | 10 |
| New row bytes | 32 | 28 |

The input is 57 bytes and output is 60 bytes for these exact rows. First row grows by 3 bytes (+5 from user expansion and -2 from token replacement); second is unchanged in length. Byte growth is 3/57 × 100 ≈ 5.26%. Both inputs and outputs contain two LF-terminated records, so byte change alone is neither data loss nor proof of correctness. A different synthetic token length changes the delta. Byte counts are not character counts for general UTF-8.

For a hypothetical 1,000,000 ASCII records averaging 120 bytes including LF, raw input occupies 120 MB (about 114.44 MiB). If a verified transformation adds an average of 8 bytes per record, output would be 128 MB (about 122.07 MiB). If retaining the source, one full backup and one staged output, those three together require about 368 MB (350.95 MiB) before extra reports, metadata, allocation overhead or concurrent activity. This is an estimate, not a benchmark; account for available filesystem blocks, inodes, quotas and other workloads. If a previously published output is also retained separately, add its size. Never deliberately fill storage to test failure.

Sed's ordinary line-at-a-time execution typically holds a working record, not the complete input; memory can still grow with very long lines, commands that accumulate data, captures and regex engine state. Backreferences can be expensive and pattern performance is not guaranteed linear. Avoid unbounded or adversarial patterns, especially over untrusted inputs, and prefer anchored simple grammar with bounded data. Multiple commands in a single sed process can reduce subprocess and I/O overhead compared with multiple separate passes, but command interactions increase testing complexity. A separate stage and independent check require additional disk and passes over input/output, trading time and capacity for safety. Do not optimize away validation on the basis of unmeasured throughput. Use the module's later resource and pipeline lessons for systematic measurement.

## 12. Failure interpretation and troubleshooting

| Symptom | Likely explanation | Safe diagnostic and corrective approach |
|---|---|---|
| Parentheses appear literally or nothing changes | BRE/ERE mismatch | Check dialect and inspect the exact constant script. Test on a single known record. |
| Invalid reference error | Group missing or incorrect numbering | Count opening parentheses, confirm dialect and test capture with a simple fixture. |
| Unexpected inserted source text | Unescaped `&` in replacement | Use literal `\&` only when intended. Do not interpolate unknown replacement values. |
| Script file fails to parse | Shell quotes copied into sed file, wrong escaping or unsupported option | Review script text, verify syntax on tiny fixture; do not execute an untrusted program. |
| Output printed twice | Automatic output plus explicit `p` | Decide whether default printing or selective output is intended; verify counts. |
| Valid-looking records missing | `-n` with `s///p` hid nonmatching records | Validate whole input first; distinguish rejected lines from intentional selection. |
| Expected second rule did not match | Earlier rule removed its required field | Trace intermediate pattern space and reorder or redesign based on contract. |
| No substitution but exit 0 | No match is not a sed execution error | Compare expected bytes, required field count and transformation invariants. |
| CRLF fixture fails anchor | CR remains before LF; `$` is after CR | Inspect bytes; reject unsupported framing or use the later normalization lesson with a defined contract. |
| Output is nonempty despite failure | An input, command or producer failed after writing some data | Check individual status, stderr and pipefail; do not publish stage. |
| Unexpected backup or missing metadata | In-place semantics or replacement path differs | Stop; inspect authorized copies and metadata; recover from known-good backup using reviewed workflow. |
| Token still visible | Grammar not covered or rule order wrong | Reject entire unsupported input; improve contract rather than broadening regex blindly. |
| Valid CSV but changed meaning | Regex consumed a quoted delimiter or multiline field | Use a format-aware parser; compare parsed field values, not just syntax. |

GNU sed status 0 indicates no reported execution error. GNU status 1 typically indicates syntax/regex/command usage error; 2 indicates one or more input files could not be opened (other inputs may have been processed); 4 indicates a serious I/O/runtime error. GNU `q` and `Q` can specify custom statuses, outside this lesson's script subset. Other implementations may differ. Read the status immediately; never infer successful transformation from status 0. `cmp` returns 0 for equal bytes, 1 for differences and greater than 1 for errors; both nonzero cases block publication. `grep` status 1 means no selected line, not a tool error. Treat stdout as data and stderr as diagnostics, and avoid printing raw rejected data. Pipeline `pipefail` indicates a command failure, not semantic correctness or rollback.

## 13. Real-world engineering applications and boundaries

| Discipline | Appropriate use | Important boundary |
|---|---|---|
| Software engineering | Normalize a declared plain-text fixture, transform known test output | Preserve code semantics; use language-aware tools for AST or source refactoring. |
| Data engineering | Rename or rearrange fields in strictly delimited ASCII records | Use CSV/JSON parsers, schema checks and rejection ledgers for arbitrary data. |
| DevOps / SRE / platform engineering | Preview a synthetic log normalization or config-template rewrite | Production config edits require review, deployment validation, rollback and authorization. |
| ML and MLOps | Normalize a known metadata record format, preserve textual identifiers | Do not apply blind regex changes to dataset labels, multilingual text or model artifacts. |
| GenAI and agentic AI | Remove a known synthetic debug field before generating a test report | Prefer structured whitelisting and privacy-aware instrumentation; no claim of comprehensive redaction of prompts or tool payloads. |
| Backend and AI infrastructure | Build deterministic local diagnostics from declared text records | Avoid uncontrolled edits to live logs, concurrent writers or persistent configuration. |

For production work, define who owns the data, who can approve edits, what metadata must survive, how outputs are validated, how secrets are prevented from entering logs, and how failures are recovered. Version the program, preserve immutable raw inputs under access policy, and review changes in a safe environment. A local sed example is not a deployment authorization.

## 14. Independent practice — attempt before asking for solutions

Use new synthetic inputs in a fresh authorized sandbox. Record the input contract, predicted output, actual output/status, independent oracle, source hash, and any limitations. Do not use real secrets or `sed -i`. Do not reuse the guided oracle as the output for your independent variation.

1. Create five `id:level` records, including two invalid ones. Design BRE and ERE grouping expressions that accept exactly the intended shapes; preserve leading zeros, and account explicitly for rejected lines.
2. Construct a three-group nested regex. Predict numbering, then rearrange the fields using captures and `&` without changing the source. Demonstrate an invalid group reference on a harmless fixture.
3. Create equal and unequal two-field values. Demonstrate a pattern backreference for BRE and explain why the same syntax is not universally portable ERE. Test both positive and negative records.
4. Produce a literal ampersand, a backslash, a delimiter and an inserted whole match in separate transformations. Write down the exact shell argument and replacement grammar before running.
5. Build a two-rule transformation whose output changes when you reverse the rules. Implement one version with `-e` and one with a trusted `-f` file; independently compare equivalent ordering.
6. Extend the synthetic grammar with a request identifier (define length and ASCII policy). Specify which fields can change and which must not. Create positive and negative tests with uppercase labels, alternate labels, quotes, escaped values, extra fields, NUL, CRLF and missing LF. Reject unsupported inputs without publishing them.
7. Create a quoted CSV record for which an apparently reasonable regex produces a structurally valid but semantically wrong field value. Explain the appropriate parser choice and defer the complete parser implementation to SC08.
8. Build a separate-output workflow with a unique backup, exact manually constructed golden output and an independent count reconciliation. Demonstrate that an existing authorized result is preserved on both validation failure and a controlled producer failure.
9. In a disposable private workspace, create a hard-linked alias to a synthetic report (reuse filesystem lesson knowledge). Use a validated separate stage and rename only the explicitly authorized destination; inspect old/new contents and inode/link counts. Do not edit real files or use in-place sed. Explain why the alias retains its original inode. If links are unsupported, use the conceptual diagram and mark the practical check pending.
10. Estimate source, backup and stage sizes for a 2 MiB synthetic dataset with a known average byte expansion. Verify actual counts on a much smaller representative fixture. Explain what additional evidence would be required to extrapolate safely.

### Evidence and independent verification checklist

For each exercise capture a concise, sanitized record: purpose; synthetic input specification; selected dialect; utility versions and locale; source/output hashes; predicted and actual outputs; stderr and statuses; record counts and byte calculations; positive/negative test outcomes; permitted changes and rejected records; safety assumptions; cleanup and recovery results. Do not record actual tokens or personal data. Where commands are not available, explicitly mark the exercise not executed, rather than inventing output. Any issue with source integrity, unauthorized modification, unexpected disclosure, invalid input being published or an unaccounted record is a failure that must be corrected before progression.

## 15. Reasoning questions and mastery gate

Answer without copying a solution. Local manuals may be consulted to verify syntax, but explain the reasoning in your own words.

1. What is the difference between a complete match and a captured group?
2. Why does a matching backreference enforce equality but a replacement backreference does not?
3. How do nested groups determine numbering?
4. Why is `(abc)` not a capture in default BRE?
5. What does `&` insert, and how would you request a literal ampersand?
6. Why are single quotes useful for a fixed sed script, and why do they not solve arbitrary dynamic script injection?
7. Why does changing a substitution delimiter not make a regex literal?
8. Why can two valid substitutions produce different results if their order changes?
9. What happens to later commands when `d` starts a new cycle?
10. Why is an exit code of zero not evidence that a transformation occurred?
11. Why is redirecting a transformation into the input file dangerous?
12. Why might a hard link still show old content after a path is replaced?
13. Why are a backup, staging output and recovery action different things?
14. Why is same-filesystem rename not a guarantee of crash durability?
15. Why does `token=` substring matching cause both false positives and false negatives?
16. Why is verifying no known token substring remains insufficient on its own?
17. What must happen to prior output when a producer fails after emitting partial data?
18. How can a regex transform a syntactically valid CSV file into semantically incorrect data?

**Proposed file-level mastery gate:** All safety-critical and correctness-critical checks must pass. Complete at least the capture, ordering, strict redaction, failure/recovery and resource exercises independently, explain the remaining exercises, and remediate any gaps. Specifically demonstrate exact permitted field preservation, rejection of unsupported data, original hash preservation, independently verified output, detection of producer and input failures, and recovery of a prior known-good result. Explain dialect and filesystem limitations without relying on the guided solution. Reading or running all guided commands alone is not mastery. No numerical passing score is imposed by the original roadmap for this individual file; the above is a proposed measurable checkpoint.

Cleanup only the unique workspace created by your own setup, according to the Stage 1 safe-command policy. First inspect its physical path, confirm ownership and that no required evidence remains solely inside it; retain only approved sanitized evidence, and remove explicitly owned temporary artifacts. Do not use broad deletion patterns or cleanup against a path you did not create. If uncertain, leave the private workspace and ask for authorized cleanup guidance.

## 16. Summary and downstream handoff

Capture groups identify the text to preserve. Matching backreferences impose equality, replacement backreferences insert captured text, and `&` inserts the whole match. Ordered commands operate on changing pattern space. Separate shell quoting, regex syntax and replacement syntax. `-e` and `-f` help compose reviewed transformations. GNU in-place editing is not a portable safe-editing guarantee and is prohibited in this course. Protect original data, create and verify independent outputs, preserve a known-good recovery copy, and stage publication only after all checks succeed. Redaction is a narrow data-handling policy: accept only defined formats and reject unsupported ones; never promise anonymization from a regex.

Continue with `15-awk-records-fields-and-pattern-action-model.md` in SC05 for programmable field-oriented processing. Apply the current lesson in `Labs/02-regex-and-sed-redaction-on-synthetic-data.md` after the relevant prerequisites. Later SC08 lessons own format-aware parsing; SC10 lessons 34, 36, 37 and 39 extend validation, pipeline failure analysis, safe publication and reproducibility. Do not skip the current mastery gate when moving to these topics.
