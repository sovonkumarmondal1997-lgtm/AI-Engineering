# 05 — Grep: Extended Regular Expressions, Fixed Strings, and Recursive Search

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC02-Search-Pattern-Matching-and-Regular-Expressions/`  
**Suggested study time:** 3–5 hours, excluding prerequisite remediation and independent reassessment.

## 1. Purpose and learning outcomes

In lesson 04 you learned to ask grep which lines match a pattern. Now learn to control **what a pattern means** and **which files may be examined**. These are two independent engineering decisions. A perfect expression searched against the wrong set of files gives a misleading result; a correct file inventory searched with the wrong expression also gives a misleading result.

Imagine a developer investigates references to the configuration name `service.v1`. A dot in a regular expression means something different from a literal dot. Searching every directory can also include generated files, binaries, old copies, or files the developer is not authorized to inspect. This lesson develops the reasoning needed to avoid both errors.

By completion you should independently be able to:

- Distinguish Basic Regular Expressions (BRE), Extended Regular Expressions (ERE), fixed strings and optional Perl-compatible expressions (PCRE).
- Select a mode based on an explicit search contract and justify it; use `-F` for literal user-provided terms when no pattern language is intended.
- Predict matching lines and extracted nonempty matches, including false positives, false negatives and empty patterns.
- Apply `-E`, `-F`, `-e`, `-f`, `-x`, `-o`, `-r`, `-R`, `--include`, `--exclude`, `--exclude-dir`, `-I` and applicable GNU options safely.
- Distinguish shell globs, filename-selection globs and content regexes; explain how quoting preserves arguments.
- Define authorized recursive boundaries, reason about symlinks, special files, binary classification, hidden files, directory traversal and permission errors.
- Verify a search independently using a known fixture inventory and expected matching line set; distinguish a valid empty result from an unsuccessful or incomplete search.
- Estimate workload cost and choose a readable, bounded search; recognize when a real format-aware parser or a different tool is required.

This is a foundation for lesson 06 (constructing regular expressions), lesson 07 (ripgrep), Lab 01, later controlled redaction, dataset inspection and log analysis. It is not a lesson on implementing regex engines, malware scanning, full-text search indexing or advanced production observability.

## 2. Prerequisites and study progression

| Prerequisite | What to reuse | Admission diagnostic |
|---|---|---|
| Computer & Digital Foundation: byte representation, file formats, processes | Bytes, encoding, paths, stdout/stderr | Explain why a file extension does not guarantee text. |
| Linux overview and filesystem administration | Authorization, permissions, regular files, directories, symlinks, `find`, checksums | Explain the difference between a link and its target, and identify a private workspace. |
| Linux command-line module | Quoting, shell globbing, argument boundaries, redirection, exit status, pipelines | Explain why `'*.log'` reaches a program literally while an unquoted glob may expand first. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Text, binary, locale, LF and CRLF | Explain why CR before LF can defeat a whole-line match. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Counting and volume | Distinguish 3 selected lines from 5 occurrences. |
| [Lesson 03](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | Bounded previews and early termination | Explain why previewing a result cannot certify a complete scan. |
| [Lesson 04](04-grep-pattern-search-case-inversion-and-line-numbers.md) | Pattern selection, `-n`, `-i`, `-v`, `-c`, `-l`, `-q`, statuses | Give GNU grep's statuses for a match, no match and an input error. |

If a diagnostic fails, revise its prerequisite and demonstrate the answer on a small synthetic file before continuing. Do not assume reading a preceding lesson establishes mastery.

Recommended progression: understand the mode decision → predict line selection → compare dialects → use literal pattern lists → extract selected substrings → plan an authorized file inventory → search a known directory → reason about links and binary handling → verify status and completeness → troubleshoot independently. Before each practical block, predict stdout, stderr and exit status; afterward compare results with the listed oracle and alter one input in a fresh workspace.

## 3. Two independent dimensions of a search

```text
                     SHELL
 command text -> quoting / expansion -> argument vector
                                          |
                                          v
                              grep parses options
                          /                         \
              pattern mode                           input selection
         BRE / ERE / fixed / PCRE              operands / recursion
                   |                              / globs / links
                   |                                    |
                   +----------------+-------------------+
                                    v
                    read authorized selected input bytes
                    identify line boundaries / binary policy
                                    |
                             match each record
                                    |
                    output selected lines or matches
                         + status + diagnostics
                                    |
                      compare with independent oracle
```

This is a conceptual processing diagram, not a promise that all grep implementations first enumerate every file, or use the same buffering, order, matching algorithm or binary detection. A search may interleave traversal, reading and output. Output can appear before an error is discovered.

A **literal** is text whose characters are interpreted as themselves. A **regular expression** is a pattern written in a language whose operators describe sets of possible strings. A **glob** is a different pattern language often used to select pathnames. The three meanings of the dot/star combination are worth distinguishing now:

| Expression | Interpretation | Example |
|---|---|---|
| Fixed string `a.b` | Exactly the three characters `a`, `.`, `b` in sequence | matches `a.b`, not `axb` |
| BRE or ERE `a.b` | `a` + one matching character + `b` | matches `a.b` and `axb` |
| Filename glob `*.log` | Any matching name ending with `.log` | selects `app.log`, not `app.txt` |
| Regex `.*` | Zero or more matching characters | can match an empty string |
| Fixed string `.*` | A literal dot followed by a literal asterisk | does not mean “everything” |

Ordinary grep searches lines, excluding the terminating LF from the pattern match. It normally selects a line when a pattern matches anywhere within it. A search for `cat` can therefore select `catalog` and `concatenate`; `-F` changes pattern interpretation but not the substring-selection rule. Use `-x` to require the entire line to match. Case-insensitive matching requires a suitable locale and an explicit `-i` policy. The default examples below use `LC_ALL=C` for ASCII predictability, not because all data should be interpreted as ASCII.

## 4. Mode selection and syntax

The following is syntax notation, not a shell command to copy literally:

```text
grep [OPTIONS] -e PATTERN [FILE ...]
grep [OPTIONS] -f PATTERN_FILE [FILE ...]
grep -r [OPTIONS] -e PATTERN DIRECTORY
```

`-e` introduces a pattern argument explicitly, including a term beginning with `-`. `-f` reads patterns from a file, not data to search. File operands follow options; quote each variable or pathname. GNU `--` terminates options when necessary. An operand exactly `-` means standard input; use `./-` for a file actually named `-`. Standard input and stdout are byte streams; grep interprets lines on input and writes selected results. No file operand means standard input for a nonrecursive search; GNU recursive grep instead defaults to the working directory. Always specify the intended directory explicitly.

| Mode | Invocation | When to choose | Portability |
|---|---|---|---|
| BRE | `grep -e 'pattern' file` | A simple regex; existing POSIX BRE | Default in POSIX; explicit `-G` is GNU-style, not required by POSIX |
| ERE | `grep -E -e 'pattern' file` | Alternation, groups and repetitions with less escaping | POSIX `-E` |
| Fixed | `grep -F -e 'term' file` | Literal identifiers, paths, URLs, keywords, exact substrings | POSIX `-F` |
| PCRE | `grep -P -e 'pattern' file` | Specific PCRE feature unavailable in BRE/ERE | Optional GNU build capability; not POSIX |

Use only one mode per invocation. Avoid obsolete `egrep` and `fgrep` aliases in new scripts: use `grep -E` and `grep -F`. GNU and POSIX have overlapping but not identical pattern syntax. Do not assume that a pattern supported by GNU grep is supported by BusyBox, BSD grep, ripgrep or Python. GNU long options are not a POSIX portability contract. Local manual and version checks are essential. No internet access or package installation is needed for the core practice if GNU grep is already available.

### 4.1 BRE versus ERE: the same intention in different notation

Both provide regular expression matching; “basic” does not mean a substring search. GNU grep supports extensions that make its BRE and ERE feature sets similar, but portable POSIX syntax differs. Learn portable forms first. The table assumes the operators appear in ordinary valid positions outside bracket expressions; escaping rules inside brackets differ.

| Intention | Portable BRE example | Portable ERE example | Notes |
|---|---|---|---|
| One arbitrary matching character | `a.b` | `a.b` | Not a literal dot |
| Zero or more `a` characters | `a*` | `a*` | May match empty text |
| Start/end boundary | `^cat$` | `^cat$` | Whole line, excluding LF |
| One digit in C locale | `[[:digit:]]` | `[[:digit:]]` | Named character class inside brackets |
| Two digits | `[[:digit:]]\{2\}` | `[[:digit:]]{2}` | Interval notation |
| Grouping | `\(ab\)*` | `(ab)*` | Repeats group; zero repetitions possible |
| One or more `a` | `aa*` | `a+` | GNU BRE `a\+` is an extension |
| Optional `a` | `a\{0,1\}` | `a?` | GNU BRE `a\?` is an extension |
| Either ERROR or WARN | two `-e` patterns | `(ERROR\|WARN)` | GNU BRE backslash followed by a pipe is an extension, not portable alternation |
| Repeated captured text | `^\(ab\)\1$` | no portable POSIX ERE backreference | GNU ERE supports backreferences as an extension |

A capturing group records the substring it matched; a backreference refers to that substring, not merely to the pattern. For `^\([ab]\)\1$`, the first character must be `a` or `b`, and the second must be the same character. It accepts `aa` and `bb`, rejects `ab` and `ba`. Do not assume all regex engines allow backreferences. Lesson 06 develops systematic regex construction, character classes, anchors, groups and quantifiers in detail.

A common trap is treating `a+` as identical in both modes. In GNU's BRE, the unescaped plus is literal; in ERE it means one or more of the preceding atom. Parentheses and braces also differ. Do not add backslashes mechanically to convert arbitrary patterns: contexts and unsupported extensions matter. Prefer a clear ERE or fixed search when it expresses the requirement directly.

### 4.2 Pattern interpretation is separate from shell interpretation

The shell removes syntactic quotes before passing an argument. With `grep -E -e '^(ERROR|WARN)' file`, single quotes prevent the shell from treating parentheses, pipe and other characters as shell syntax. Grep receives the pattern `^(ERROR|WARN)` and interprets it using ERE. Quoting does **not** make the regex literal. `grep -F -e '^(ERROR|WARN)' file` looks for those characters as literal text instead.

Double quotes preserve a variable's expansion as one argument: `grep -F -e "$term" ./file`. They do not disable grep's own regex interpretation if `-F` is omitted. Avoid unquoted variables, interpolated shell programs, `eval`, and constructing regex programs from untrusted input. If a caller is supplying a literal search term, define whether empty terms or embedded newlines are allowed; an empty pattern selects every line and embedded LF separates patterns. Reject these inputs when the contract demands a single nonempty term, even with `-F`.

## 5. Practical admission and reusable fixtures

All guided examples are designed for GNU grep on a Linux filesystem in a dedicated ordinary-user Bash session. Run only with authorization in a private writable parent directory (for example an approved training directory in a VM or WSL guest filesystem), never as root. Do not run from a production repo, a home-directory scan, `/`, shared attacker-writable storage, an untrusted archive, or a host-mounted sensitive directory. Use a fresh workspace for each full run. All writes below create explicitly named synthetic files in that workspace, and links point only to synthetic files in that same workspace. Do not substitute real secrets, real source or real logs. If any setup command fails, stop, diagnose, and use a fresh workspace. No privileged package installation or internet access is required.

Admission: confirm non-root identity, working directory, available space/inodes (`df -h .`, `df -i .`), reasonable memory and CPU, and tool versions. Plan a synthetic input budget under 1 MiB, scratch budget 10 MiB and a 10-second limit per recursive link search. The timed link examples below explicitly enforce that limit; the other commands rely on the tiny known fixtures. For any expanded workload, use an approved time and resource limit. A timeout alone bounds neither memory nor output, and a process that ignores termination may require additional supervision. Do not scale to hostile inputs. Never create an uncontrolled recursive symlink cycle or read from a real device/FIFO. If a required tool or filesystem feature is missing, record a pending practical gate; do not force an installation or modify system settings. `LC_ALL=C` is confined to the dedicated shell.

### Guided block 01 — create fixtures and record integrity

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
for tool in id grep find sort wc od sha256sum mktemp mkdir ln printf timeout cmp; do
  command -v "$tool" >/dev/null || exit 1
done
grep_version=$(grep --version) || exit 1
case "$grep_version" in
  'grep (GNU grep)'*) ;;
  *) printf '%s\n' 'GNU grep required for this lab' >&2; exit 1 ;;
esac
umask 077
lab=$(mktemp -d ./grep-modes.XXXXXX) || exit 1
cd -- "$lab" || exit 1
export LC_ALL=C
set -o pipefail
mkdir -p input tree/src tree/logs tree/generated tree/.hidden outside evidence || exit 1
printf 'a.b\naxb\naab\na..b\n' > input/patterns.txt || exit 1
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\nWARN req-4 slow\nXERROR req-5 ignored\nERRORISH req-6 unknown\n' > input/log.txt || exit 1
printf 'a\naa\na+\nb\nab\n' > input/repeat.txt || exit 1
printf 'aa\nab\nba\nbb\n' > input/pairs.txt || exit 1
printf 'id=12 id=34\nid=9\nnone\n' > input/ids.txt || exit 1
printf 'a.b\n-urgent\n' > input/terms.txt || exit 1
printf 'a.b\naxb\n-urgent request\nno\n' > input/requests.txt || exit 1
printf 'service.v1\nserviceXv1\n' > tree/src/app.py || exit 1
printf 'service.v1\n' > 'tree/src/space name.py' || exit 1
printf 'service.v1\n' > tree/src/debug.tmp || exit 1
printf 'service.v1\n' > tree/logs/app.log || exit 1
printf 'service.v1\n' > tree/generated/old.py || exit 1
printf 'service.v1\n' > tree/.hidden/settings.py || exit 1
printf 'service.v1\n' > tree/notes.txt || exit 1
printf 'service.v1\n' > outside/linked.py || exit 1
printf '\000service.v1\n' > tree/src/blob.bin || exit 1
ln -s ../../outside/linked.py tree/src/link.py || exit 1
ln -s ../outside tree/linkdir || exit 1
ln -s tree/src rootlink || exit 1
printf 'id,name\n1,"service.v1, test"\n2,other\n' > input/quoted.csv || exit 1
printf '%s\n' '{"message":"ERROR","level":"INFO"}' '{"message":"ok","level":"ERROR"}' > input/events.jsonl || exit 1
# find -exec passes each pathname as a separate argument without whitespace splitting.
# Manifest uses a fixed private fixture inventory; the names have spaces, not LF here.
find input tree outside -type f -exec sha256sum -- {} + > evidence/input.sha256 || exit 1
sha256sum -c --status evidence/input.sha256 || exit 1
printf 'fixture files: '; wc -l < evidence/input.sha256
```

Expected stdout (count whitespace may differ):

```text
fixture files: 18
```

The 18 regular files consist of 9 in `input/`, 8 in `tree/` and 1 in `outside/`. Links are not hashed as regular files because default `find` does not dereference them. Record the link targets separately if they are relevant to the evidence contract. Hashes detect byte changes against this trusted synthetic manifest; they do not prove a pattern or selection is correct. The manifest is outside search roots. Use a fresh dedicated shell and retain it for blocks 02–12. In the following examples, `|| exit 1` prevents continuing on an unexpected failure; deliberate negative tests capture status explicitly. Exiting this shell does not delete the lab. No `set -e` assumption is needed.

## 6. Guided pattern-mode comparisons

### Guided block 02 — literal dot versus regex dot

```bash
grep -n -F -e 'a.b' input/patterns.txt || exit 1
grep -n -e 'a.b' input/patterns.txt || exit 1
grep -n -E -e 'a\.b' input/patterns.txt || exit 1
```

Expected stdout (three consecutive result groups):

```text
1:a.b
1:a.b
2:axb
3:aab
1:a.b
```

Reasoning: fixed mode selects line 1. Default BRE sees the dot operator, so it accepts lines 1–3. Line 4 (`a..b`) contains two dots between `a` and `b`, so no three-character substring meets the pattern. The ERE with an escaped dot selects only line 1. Each command exits 0. The original roadmap's literal `a.b` example is retained; this richer fixture adds two boundary cases.

### Guided block 03 — repetition and grouping

```bash
grep -n -x -e 'a+' input/repeat.txt || exit 1
grep -n -E -x -e 'a+' input/repeat.txt || exit 1
grep -n -x -e 'a\{2\}' input/repeat.txt || exit 1
grep -n -E -x -e 'a{2}' input/repeat.txt || exit 1
grep -n -e '^\([ab]\)\1$' input/pairs.txt || exit 1
```

Expected stdout:

```text
3:a+
1:a
2:aa
2:aa
2:aa
1:aa
4:bb
```

`-x` forces full-line matching, so `ab` cannot pass merely because it contains `a`. The first command uses the literal BRE plus, the second uses ERE repetition. The interval examples select exactly two `a` characters. The final BRE compares a captured character with itself. Backreferences in general are more expressive than ordinary finite-state matching; backreferences may require expensive fallback algorithms. Avoid complex user-provided regexes on large inputs. Do not benchmark pathological patterns to demonstrate the risk.

### Guided block 04 — alternatives and explicit record boundaries

```bash
grep -n -E -e '^(ERROR|WARN)' input/log.txt || exit 1
grep -n -E -e '^(ERROR|WARN)[[:space:]]' input/log.txt || exit 1
grep -n -e '^ERROR[[:space:]]' -e '^WARN[[:space:]]' input/log.txt || exit 1
```

Expected stdout:

```text
2:ERROR req-2 rate
3:ERROR req-3 timeout
4:WARN req-4 slow
6:ERRORISH req-6 unknown
2:ERROR req-2 rate
3:ERROR req-3 timeout
4:WARN req-4 slow
2:ERROR req-2 rate
3:ERROR req-3 timeout
4:WARN req-4 slow
```

The first pattern matches at the beginning of a line but allows the next character to be anything; it unintentionally includes `ERRORISH`. The second adds a whitespace boundary, appropriate for this declared log grammar (severity followed by at least one whitespace character). The third uses two portable BRE patterns joined logically by OR through repeated `-e` options. `XERROR` is excluded by the anchor. Compare these outputs to a manually prepared list of the allowed severity fields. Do not infer unique failed requests or causes from these selected events. Log formats with quoted fields, nested JSON or multiline exceptions require a format-specific contract and parser.

## 7. Fixed strings, pattern lists, and extracted matches

### Guided block 05 — literal user terms and pattern-file semantics

```bash
term='-urgent'
grep -n -F -e "$term" input/requests.txt || exit 1
grep -n -F -f input/terms.txt input/requests.txt || exit 1
# A single empty pattern selects all lines; count only the harmless fixture.
grep -F -c -e '' input/requests.txt || exit 1
# Empty pattern file has no patterns (GNU grep); no selection is intentional.
: > evidence/empty-patterns.txt || exit 1
if grep -F -f evidence/empty-patterns.txt input/requests.txt; then
  printf '%s\n' 'unexpected match' >&2; exit 1
else
  rc=$?; [ "$rc" -eq 1 ] || exit 1; printf 'empty list status=%s\n' "$rc"
fi
```

Expected stdout:

```text
3:-urgent request
1:a.b
3:-urgent request
4
empty list status=1
```

`-e` prevents the leading dash from becoming a grep option. Two patterns in `input/terms.txt` mean match either; a line matching both is printed once (ordinary selected-line output). A pattern file with no patterns selects nothing on GNU grep, while a file with an empty line contains a null pattern selecting every line. A literal pattern containing LF is a list of patterns, not a multiline substring search. This distinction matters when terms come from configuration or a user interface. An empty term can expose every line of a file; validate the input first.

For a single nonempty literal argument, a Bash guard may test `[ -n "$term" ]` and reject embedded LF with a `case` pattern such as `*$'\n'*`. This is an input-contract check, not a sanitization guarantee. Pass the value through `-e` and quote it. Never interpolate a user-provided path into a shell command string. Path authorization remains a separate problem.

### Guided block 06 — matching lines versus extracting substrings

```bash
grep -n -E -e 'id=[0-9]+' input/ids.txt || exit 1
grep -o -E -e 'id=[0-9]+' input/ids.txt || exit 1
grep -c -E -e 'id=[0-9]+' input/ids.txt || exit 1
grep -o -E -e 'id=[0-9]+' input/ids.txt | wc -l || exit 1
```

Expected stdout:

```text
1:id=12 id=34
2:id=9
id=12
id=34
id=9
2
3
```

GNU `-o` emits each nonempty matched part on a separate output line. In this fixture there are 2 selected lines and 3 nonoverlapping extracted matches. It does not emit empty matches and does not return an overlapping occurrence count. For example `ana` occurs at two overlapping positions in `banana`, but an ordinary `grep -o -F -e 'ana'` emits only one match. `-c` counts selected lines even if a line contains several matches. `-o` is not a portable POSIX grep option; do not use it as a general record parser or assume an exact correspondence between output lines and input data entities. With multiple files, GNU grep may prefix filenames; use `-h` only when losing provenance is intentional.

With pipefail enabled, the last pipeline fails if the producer fails, including valid no-match status 1. A complete workflow must classify status 1 separately; it must not blindly label every nonzero pipeline result a fault. See lesson 04 and section 12 below.

## 8. Recursive search and authorized inventory

A directory contains entries that refer to files, other directories or special objects. Recursion visits directories nested under a chosen root. A command-line root is the starting point, not automatically a security sandbox. Without an explicit boundary, search may include huge generated directories, hidden configuration, mounts, secrets, caches, logs or links to other data.

Our synthetic layout (paths relative to the private lab):

```text
tree/
  src/
    app.py
    space name.py
    debug.tmp
    blob.bin
    link.py -> ../../outside/linked.py
  logs/app.log
  generated/old.py
  .hidden/settings.py
  notes.txt
  linkdir -> ../outside
outside/linked.py
rootlink -> tree/src
```

`outside/` is outside the `tree/` search root but still inside the authorized lab. This deliberate distinction demonstrates why a link can expand the traversal boundary. No real system paths are linked. GNU grep does not automatically obey `.gitignore` or skip dot directories. File extension is not proof of content type. Use `find` as a read-only inventory in the private tree, not as a destructive command.

| GNU option | Effect | Limit |
|---|---|---|
| `-r` / `--recursive` | Recursion; dereference links explicitly named on command line, skip links discovered during recursion | Does not guarantee a filesystem boundary |
| `-R` / `--dereference-recursive` | Recursion with links followed more broadly | Can escape intended tree, revisit objects and encounter cycles |
| `-D skip` / `--devices=skip` | Skip devices, FIFOs and sockets when applicable | Does not make an untrusted directory safe |
| `-d skip` | Skip directory operands | Different from recursion |
| `--include=GLOB` | Restrict files using name globs | Not a content filter; cannot prove authorization |
| `--exclude=GLOB` | Skip file names matching glob | Last matching include/exclude wins |
| `--exclude-dir=GLOB` | Skip directories matching glob | Not an access-control mechanism |
| `--exclude-from=FILE` | Read exclusion globs from a file | Review trusted list; not a regex file |
| `-I` | Treat files recognized as binary as having no matching remaining data | Classification heuristic, may skip desired content |
| `-H` / `-h` | Force/suppress filename prefix | Keep prefix for multi-file human diagnostics |
| `-l` / `-Z` | List matching filenames; GNU `-Z` uses NUL after filenames | `-l` can stop reading a file early; not full validation |

On GNU grep, `-r` normally skips special objects encountered during recursion; `-R` and explicit operands can read such objects by default. Set `-D skip` deliberately and never use special files as ordinary text inputs. Even with `-r -D skip`, mount points can be traversed, hard links may alias the same inode, and a directory can change while being searched. File type filters and symlink rules are not a sandbox. Keep the tree private and single-writer for the demonstration. Do not scan `/proc`, `/sys`, `/dev`, a home directory, container host mounts or production network storage. In an enterprise environment, obtain a read-only authorized snapshot or explicit manifest first; do not treat `realpath` or an earlier inventory as sufficient protection against concurrent changes. Use `find -xdev` only when applicable and understood: it limits filesystem descent but does not by itself enforce authorization or stop all bind-mount/path alias cases.

### Guided block 07 — recursive baseline and independently inspect inventory

```bash
find tree -type f -print | LC_ALL=C sort || exit 1
grep -r -D skip -I -n -H -F -e 'service.v1' tree > evidence/baseline.txt || exit 1
LC_ALL=C sort evidence/baseline.txt || exit 1
```

Expected stdout (first eight inventory entries, then seven matching lines):

```text
tree/.hidden/settings.py
tree/generated/old.py
tree/logs/app.log
tree/notes.txt
tree/src/app.py
tree/src/blob.bin
tree/src/debug.tmp
tree/src/space name.py
tree/.hidden/settings.py:1:service.v1
tree/generated/old.py:1:service.v1
tree/logs/app.log:1:service.v1
tree/notes.txt:1:service.v1
tree/src/app.py:1:service.v1
tree/src/debug.tmp:1:service.v1
tree/src/space name.py:1:service.v1
```

The inventory uses newline output only for these known synthetic names, which do not contain LF. For arbitrary filenames, use NUL-separated inventories and `-lZ` where supported; do not split filenames with command substitution or whitespace. The baseline visits the seven text files with a matching line and excludes the NUL-containing fixture through `-I`. It does not descend through discovered symlinks. Sorting the captured result **after** a successful grep makes display deterministic, but actual grep traversal order is not a contract. A matched-file list alone does not enumerate all files searched. A `find` inventory is an independent approximation of eligible regular files in this controlled static tree, not a trace of every file opened by grep. Document deliberate omissions and errors.

## 9. Filename globs: includes, excludes and directory exclusions

A content pattern is applied to file contents after file selection. Filename globs are matched against names (or documented path suffixes for certain command-line exclusions). In recursive GNU grep, file filters match basenames of discovered files and directory exclusions match subdirectory basenames. `*.py` is a filename glob and does not mean the regex `.*\.py`. Quote the glob so grep receives it; the shell must not expand it against the current working directory. GNU wildcard matching for these filters supports `*`, `?`, bracket patterns and escaping; do not assume shell-specific brace expansion or recursive globstar semantics.

Include and exclude file options can be combined, and the last matching rule wins. If no file rule matches, GNU grep includes the file unless the first include/exclude rule is an include. Consequently, an exclusion followed by an include is not necessarily a whitelist. Start with an include for explicit allowlisting, then place exclusions later when they are intended to override includes. Directory exclusions prune traversal independently of file inclusion rules. A `.py` include does not avoid walking every eligible directory, and it does not prevent the selected file from being binary or sensitive.

### Guided block 08 — filter with explicit allowlist

```bash
grep -r -D skip -I -n -H -F --include='*.py' --include='*.log' \
  --exclude-dir=generated --exclude-dir=.hidden -e 'service.v1' tree > evidence/filtered.txt || exit 1
LC_ALL=C sort evidence/filtered.txt || exit 1
```

Expected stdout:

```text
tree/logs/app.log:1:service.v1
tree/src/app.py:1:service.v1
tree/src/space name.py:1:service.v1
```

Manually trace each inventory entry: `.hidden` and `generated` are pruned; `.txt`, `.tmp` and `.bin` are not allowed by file rules; the two `.py` files and the `.log` file are eligible. Discovered symlinks are skipped by `-r`. The literal term excludes the `serviceXv1` line inside `app.py`. Output includes the spaced filename intact. Search count is 3 matching lines across 3 files. If a future file has many matches, these numbers will diverge.

### Guided block 09 — precedence counterexample

```bash
grep -r -D skip -I -l -F --include='*.py' --exclude='app.py' \
  --exclude-dir=generated --exclude-dir=.hidden -e 'service.v1' tree > evidence/rule1.txt || exit 1
LC_ALL=C sort evidence/rule1.txt || exit 1
grep -r -D skip -I -l -F --exclude='app.py' --include='*.py' \
  --exclude-dir=generated --exclude-dir=.hidden -e 'service.v1' tree > evidence/rule2.txt || exit 1
LC_ALL=C sort evidence/rule2.txt || exit 1
```

Expected stdout:

```text
tree/src/space name.py
tree/logs/app.log
tree/notes.txt
tree/src/app.py
tree/src/debug.tmp
tree/src/space name.py
```

First result: `app.py` is included by the first rule, then excluded by the later matching rule. Unmatched extensions are excluded because the first rule is an include. Second result: `app.py` is re-included by the later matching rule, and nonmatching names such as `notes.txt` and `debug.tmp` remain eligible because the first rule was an exclude. The binary file is not listed because of `-I`, not because its name was excluded. This is an intentional counterexample, not a recommended broad production search. Use a small explicit allowlist and a known directory boundary; verify actual eligible scope before trusting a result.

## 10. Symlinks and binary-file policy

### Guided block 10 — controlled link behavior

All three commands below use only the fixture layout created in block 01. Do not substitute an existing tree, use `-R` on real data, or create an external link. The short timeout and device-skip option further bound this demonstration.

```bash
timeout 10s grep -r -D skip -I -l -F --include='*.py' \
  --exclude-dir=generated --exclude-dir=.hidden -e 'service.v1' tree > evidence/links-r.txt || exit 1
LC_ALL=C sort evidence/links-r.txt || exit 1
timeout 10s grep -R -D skip -I -l -F --include='*.py' \
  --exclude-dir=generated --exclude-dir=.hidden -e 'service.v1' tree > evidence/links-R.txt || exit 1
LC_ALL=C sort evidence/links-R.txt || exit 1
timeout 10s grep -r -D skip -I -l -F --include='*.py' \
  -e 'service.v1' rootlink > evidence/links-explicit.txt || exit 1
LC_ALL=C sort evidence/links-explicit.txt || exit 1
```

Expected stdout (three groups, sorted separately):

```text
tree/src/app.py
tree/src/space name.py
tree/linkdir/linked.py
tree/src/app.py
tree/src/link.py
tree/src/space name.py
rootlink/app.py
rootlink/space name.py
```

`-r` skips the nested symlinks. `-R` follows both links and finds the same `outside/linked.py` content through two different displayed paths. Counting matched pathnames is not counting distinct file objects. When the symlink `rootlink` is itself a command-line operand, `-r` follows it, but still skips the nested `link.py`. The explicit root link may point outside an intended boundary in real work; verify it before use. For the safest ordinary workflow, choose an authorized real directory, not a symlink, and keep `-r` with explicit filters. If a symlink traversal is specifically required in real engineering, a separately reviewed policy, cycle handling and resource limits are needed.

### Guided block 11 — binary classification and safe output

GNU grep's binary heuristic considers NUL bytes (when not using NUL-record mode) and, depending on locale and output, invalidly encoded data. Its default `--binary-files=binary` may suppress matched content and report a binary match; `-I` chooses a policy to omit matching remaining binary data; `-a` chooses text-mode processing. This is not a reliable file-format validator. Detection timing, buffering and encoding may affect behavior. For example, already-emitted output cannot necessarily be undone after binary detection. Binary classification can even change what counts as a line boundary under default mode. Do not force raw unknown binary data to a terminal. The GNU `-U` option concerns text-versus-binary I/O on certain platforms and is not the same as `-a`.

```bash
od -An -tx1 tree/src/blob.bin || exit 1
if grep -F -e 'service.v1' tree/src/blob.bin > evidence/bin.stdout 2> evidence/bin.stderr; then
  printf '%s\n' 'default: match status=0'
else
  rc=$?; printf 'default: unexpected status=%s\n' "$rc" >&2; exit 1
fi
# Inspect the size of captured output, not arbitrary binary contents.
printf 'default stdout bytes='; wc -c < evidence/bin.stdout
if grep -I -F -e 'service.v1' tree/src/blob.bin > evidence/bin-I.stdout; then
  printf '%s\n' 'unexpected binary selection' >&2; exit 1
else
  rc=$?; [ "$rc" -eq 1 ] || exit 1; printf 'skip status=%s\n' "$rc"
fi
grep -a -F -e 'service.v1' tree/src/blob.bin > evidence/bin-a.stdout || exit 1
cmp evidence/bin-a.stdout tree/src/blob.bin || exit 1
printf 'forced text stdout bytes='; wc -c < evidence/bin-a.stdout
```

Expected stdout on the reference GNU implementation, with possibly different `od` alignment:

```text
 00 73 65 72 76 69 63 65 2e 76 31 0a
default: match status=0
default stdout bytes=0
skip status=1
forced text stdout bytes=12
```

The byte sequence is NUL + 10 ASCII characters (`service.v1`) + LF = 12 bytes. Default diagnostic wording depends on locale/version; inspect `evidence/bin.stderr` only for this known synthetic file. A binary match does not prove text parsing is appropriate. `-I` produces status 1 for this fixture, a policy-induced omission, not proof that the bytes are absent. `-a` emits all 12 bytes to a private file and `cmp` checks exact byte equality. Prefer an approved format-aware inspector for binary artifacts. Even ASCII-looking extensions can be binary, and binary-looking extensions may contain plain text. For Unicode text use the appropriate installed locale; do not change locale just to bypass encoding errors.

## 11. PCRE awareness and implementation-specific capabilities

POSIX BRE and ERE are the portability baseline. GNU's `-P` selects Perl-compatible expressions when supported by its build (typically PCRE2 in modern GNU grep). PCRE is a different language and matching model, not merely a faster ERE. It supports constructs such as lookaround assertions (test context without consuming it) and lazy repetitions where supported. Not all PCRE options or versions have identical Unicode, digit-class, lookbehind or multiline semantics. GNU grep is still line-oriented by default even in `-P` mode. Do not assume a Perl, Python, JavaScript or ripgrep pattern transfers exactly.

Example intention: extract digits immediately after `id=` without including the prefix. A simple ERE `id=[0-9]+` extracts the prefix too. A PCRE lookbehind `(?<=id=)[0-9]+` checks the preceding literal `id=` but consumes only the digits. Use a fixed-width lookbehind here; variable-width lookbehind support is version-dependent. Prefer the simpler portable expression unless the requirement genuinely needs the extra feature. A real parser can identify named fields more reliably than matching text.

### Guided block 12 — optional PCRE capability, negative statuses and final integrity

```bash
# Probe a known valid simple pattern against known input, not help-text guessing.
if printf 'a\n' | grep -P -x -e 'a' > evidence/pcre-probe.txt 2> evidence/pcre-probe.err; then
  grep -P -o -e '(?<=id=)[0-9]+' input/ids.txt || exit 1
else
  rc=$?; printf 'PCRE probe failed (status=%s); practical gate pending\n' "$rc" >&2
fi
# No match is legitimate; an invalid regex or missing file is a failure.
if grep -F -e 'NOT_PRESENT' input/requests.txt; then exit 1; else
  rc=$?; [ "$rc" -eq 1 ] || exit 1; printf 'no-match status=%s\n' "$rc"
fi
if grep -E -e '[' input/requests.txt > evidence/invalid.out 2> evidence/invalid.err; then exit 1; else
  rc=$?; [ "$rc" -eq 2 ] || exit 1; printf 'invalid regex status=%s\n' "$rc"
fi
if grep -n -F -e 'a.b' input/patterns.txt input/not-present.txt > evidence/partial.out 2> evidence/partial.err; then exit 1; else
  rc=$?; [ "$rc" -eq 2 ] || exit 1; printf 'missing input status=%s\n' "$rc"
fi
printf 'partial result lines='; wc -l < evidence/partial.out
sha256sum -c --status evidence/input.sha256 || exit 1
printf '%s\n' 'input hashes unchanged'
```

Expected stdout when PCRE is supported on the reference GNU version:

```text
12
34
9
no-match status=1
invalid regex status=2
missing input status=2
partial result lines=1
input hashes unchanged
```

If PCRE is unavailable or the probe fails, do not assume that it is an unsupported build rather than another error; inspect the captured diagnostic and record optional live practice as pending. A failed probe does not invalidate the BRE, ERE or fixed-string concepts. `grep -P` is not required for the core learning outcome. The invalid bracket is deliberately malformed. The missing-file test demonstrates that stdout can contain a useful-looking partial result while status 2 indicates overall failure. Never publish that output as a complete search report. The final hash check covers the original regular-file bytes, not proof of correctness or link identity. For real audit work document path inventory, link policy, versions and status separately.

## 12. Failure semantics, completeness and safe automation

Reuse lesson 04's status contract: GNU grep returns 0 for selection, 1 for no selection and 2 for error, with important `-q` exceptions. POSIX specifies greater than 1 for errors, not necessarily exactly 2. Wrappers such as `timeout` introduce their own statuses (GNU timeout commonly returns 124 when its time limit expires). A script must distinguish a wrapper error from a no-match result. Keep stderr and stdout separate. Never suppress errors using `2>/dev/null` or `-s` just to make a report look clean. `-l` can stop reading a matched file; `-q` can succeed despite an encountered error when a match is found, and it stops early. Neither is evidence of a complete byte scan or data validation. For a full-selection report, avoid `-q`, `-l`, `-m`, and early-closing consumers when they undermine the requirement.

The conceptual control flow:

```text
verify authorized root + explicit scope + known input contract
                   |
             run bounded search
                   |
           capture status and diagnostics
             /            |             \
     status 0: match   status 1: none   other: failure
             |            |             |
       verify count   verify scope   quarantine partial result
             |            |             |
             +---- complete evidence    +-- diagnose/retry
```

Status 0 indicates selection, not zero matches. Status 1 indicates no selection; neither status is itself a count. To avoid ambiguity in reports use fields such as `status=0, selected_lines=3`. Even status 0 or 1 does not prove the authorized inventory is complete or that the pattern is semantically correct. A permission-denied directory, missing file, unexpected binary classification or excluded subtree can undermine the search objective. For a complete scan with GNU grep on a trusted private tree, save output to a new private temporary path, immediately capture the status, retain diagnostics and only accept the result after validating the scope and expected output. The later lessons 34–39 cover explicit validation, partial failures and safe publication. Do not overwrite prior accepted output here.

Example of an intentionally narrow workflow using Bash pseudocode (not an executable recipe):

```text
require known real authorized root, not arbitrary user path
require single nonempty literal term, no LF, explicit case policy
record fixed file and directory filters, binary policy, tool version, locale
run grep with -r -D skip -I -F and explicit root, within workload limit
store stdout and stderr privately in a fresh file pair
if status == 0: compare selected records and inventory against requirements
if status == 1: distinguish valid emptiness from omissions by scope checks
otherwise: mark incomplete, do not release, inspect diagnostics
```

If using pipes, capture component statuses immediately with Bash `PIPESTATUS`; any subsequent command can replace it. `set -o pipefail` detects an upstream nonzero but does not interpret its meaning or undo emitted bytes. A producer may get SIGPIPE when a downstream preview ends early; this is not always a processing fault, but it cannot certify a full scan. Lesson 36 develops the details. Do not feed raw results containing arbitrary filenames or control characters into a shell program; use structured or NUL-delimited records for machine processing where supported. `grep -lZ` writes matching filenames separated by NUL, while GNU `-z` changes input record delimiting to NUL. They are different options: `-z` may cause a large file with no NUL to be treated as a single record and require much more memory. Do not use `-z` merely to protect filename boundaries or to enable unbounded multiline search.

## 13. Resource-aware search and engineering trade-offs

For a complete scan of ordinary files, the total eligible bytes is a useful first-order workload measure. A search may also incur per-directory traversal, file-open, metadata, regex compilation, decoding, output formatting, memory, and storage-I/O costs. Cached reads can behave differently from cold reads; network storage, many small files, long lines and expensive patterns alter performance. No universal runtime or memory bound follows from the fact that grep reads a stream. It may optimize literal strings, ordinary regexes or use slower matching for features such as backreferences; implementation and workload determine actual behavior. An early-exit command may read fewer bytes, but it cannot establish a full-scan guarantee.

Worked example (hypothetical, not measured): an approved source snapshot has 200 source files averaging 40,000 bytes, 10 log files averaging 200,000 bytes, and 80 generated files averaging 250,000 bytes. Assume the three sets are disjoint and sizes are exact for this estimate.

| Set | Calculation | Estimated bytes |
|---|---:|---:|
| Source | 200 × 40,000 | 8,000,000 |
| Logs | 10 × 200,000 | 2,000,000 |
| Generated | 80 × 250,000 | 20,000,000 |
| Total | 8,000,000 + 2,000,000 + 20,000,000 | 30,000,000 |
| Allowed source + logs | 8,000,000 + 2,000,000 | 10,000,000 |

Full input is 30 MB = approximately 28.61 MiB; the approved subset is 10 MB = approximately 9.54 MiB. Potential input-volume reduction is `(30,000,000 - 10,000,000) / 30,000,000 × 100 ≈ 66.67%`. This is **not** a guaranteed 66.67% runtime, CPU or cloud cost reduction. At an assumed effective 5 MB/s, the approved input would take 10 MB ÷ 5 MB/s = 2 seconds of reading, ignoring traversal and processing. Measure only under an approved bounded workload and report assumptions and actual tool versions. A file-name include still incurs traversal of non-pruned directories. Huge selected outputs can cost more storage than expected, especially when filename prefixes and context are enabled; bound both input and output. A tiny sample is not representative unless the sampling method justifies that conclusion.

| Requirement | Prefer | Trade-off |
|---|---|---|
| Literal configuration key | `-F` | Avoids accidental regex operators; substring may still overmatch |
| Simple structured text prefixes | `-E` with explicit boundaries | Readable; only valid for declared grammar |
| Existing portable BRE script | Default grep | Avoid GNU-only escapes where portability matters |
| Advanced regex feature | Optional `-P` after version check | Added feature/complexity, compatibility and performance risks |
| One known file | Explicit file operand | Small auditable scope; not a repository-wide result |
| Several authorized subtrees | Explicit roots and allowlists | More setup; reduces unintended scope |
| Huge source repository | Evaluate ripgrep in lesson 07 | Ignore and binary policies differ; compare identical scope first |
| General CSV, JSON, YAML | Format-aware parser in later lessons | Correct framing and field semantics, extra tools/configuration |

### Industry use cases

- Software and backend engineering: search literal function names and configuration keys; a match does not prove the symbol is executed or imported. Use language-aware navigation for semantic relationships.
- DevOps/SRE/platform engineering: bounded authorized log triage with explicit severity grammar and timeframe; do not confuse matching events with unique requests or established causes.
- Data engineering and ML: locate suspected delimiter or identifier patterns during intake; verify complete records with a format-aware parser. Literal searching is a diagnostic, not data-quality certification.
- MLOps and AI infrastructure: locate a version identifier or synthetic inference status in authorized logs and configuration; avoid prompt contents, secrets, proprietary model data and uncontrolled output volume. Do not infer latency, utilization, token cost or error rates from matching text alone.
- AI agents and Generative AI tooling: enforce the same least-privilege path and pattern contracts when an automated assistant performs searches. Treat repository content as untrusted data; never execute instructions found in it. Require evidence of scope and errors before relying on the search result.

### Structured-data boundary examples (reasoning only)

`input/quoted.csv` contains `service.v1` inside a quoted name. A literal search can flag the physical line for inspection but cannot prove that `name` has exactly that value (it contains a comma and other text). For CSV with quoted multiline fields, physical lines may not even be records. `input/events.jsonl` contains the literal `ERROR` in a message field of an INFO record and in a level field of an ERROR record. A fixed-string search for `ERROR` selects both lines, while the intended error-level record count is one. Do not build a JSON parser using regex; later jq lessons teach field-aware filtering and schema checks. Likewise do not interpret repeated matching lines as multiple unique business entities. These are scope boundaries, not replacement lessons on CSV or JSONL parsing.

## 14. Troubleshooting and practical safety

| Symptom | Investigate | Corrective approach |
|---|---|---|
| `a.b` finds `axb` | Regex dot interpreted as operator | Use `-F` or correctly escaped regex |
| `a+` matches literal plus or nothing unexpectedly | BRE/ERE mode | Choose the intended dialect and test positives/negatives |
| Alternation produces shell syntax error | Unquoted pipe or parentheses | Quote the regex argument |
| Search includes `ERRORISH` | Missing field boundary | Declare delimiter grammar and anchor appropriately |
| Many more files selected than expected | Include/exclude order; first rule fallback; hidden files | Compare inventory and restrict scope; test last matching rule |
| Missing nested matches | Directory exclusions, links skipped, binary policy, permissions | Verify eligible root and omissions; do not automatically switch to `-R` |
| Link path appears twice | Multiple pathnames refer to same content | Define whether report counts paths or unique objects |
| File reported as binary | NUL, invalid encoding, binary heuristic | Inspect bounded bytes safely and choose format-aware tool; avoid `-a` to terminal |
| `-P` unavailable | Version/build or environment failure | Inspect diagnostic, use suitable ERE or parser, record pending optional exercise |
| Zero output | No match, empty input, excluded files, error or `-q` | Inspect statuses, stderr, input and eligible inventory |
| Positive output plus nonzero status | Partial results after input/processing failure | Do not release as complete; preserve diagnostic and repair |
| Output seems truncated | Preview, `-m`, `-l`, `-q`, binary handling, timeout or pipe closure | Distinguish an intentional preview from incomplete full scan |
| Unexpected locale matching | `LC_ALL`, `LC_CTYPE`, collation and encoding | Verify intended locale, compare approved fixtures; do not silently reinterpret data |
| Filename with spaces appears broken in script | Unquoted variables or newline/whitespace splitting | Preserve argument boundaries and use NUL-safe inventory where needed |
| Slow or hanging search | Large tree, special object, network mount, huge line, complex regex | Stop safely, narrow scope, use approved static snapshot and resource cap |

Safety checklist before any recursive command: verify permissions and consent, real directory and physical path, private tree ownership, explicitly allowed file types, expected input size, no unwanted mounts or sensitive files, correct pattern mode, no empty literal terms, locale and encoding policy, binary policy and time budget. Preview a small synthetic input first. Keep diagnostics private and minimize returned fields. No `sudo`, recursive modifications, deletion of arbitrary inputs, real credentials or uncontrolled scans. No pattern-based search alone guarantees anonymization or privacy. For cleanup exit the dedicated lab shell, retain evidence in an authorized location, then remove only the specific lab directory using the approved local cleanup policy after verifying its path and ownership. Do not run broad recursive deletion commands copied from generic examples. If a failure occurred, preserve input hashes and relevant diagnostics, diagnose, create a fresh workspace and repeat; do not pretend a failed run is successful.

## 15. Independent exercises (attempt before asking for solutions)

Use fresh synthetic data under the same authorization and workload boundaries. No complete solutions are supplied. Write predicted selected line numbers, expected statuses and an independent file inventory before executing. Keep result counts and diagnostics separately; preserve input hashes. Change one variable at a time.

| Exercise | Task | Evidence / mastery check |
|---|---|---|
| 1 — Literal vs regex | Build 6 lines containing a dot, `+`, `[]`, and similar nonmatching strings. Search a literal key and an intended regex. | Explain each matching and nonmatching line; test whole-line vs substring. |
| 2 — Dialect translation | Write a portable BRE and ERE for exactly three ASCII digits after `req-`, entire line only. Include too-short, too-long and prefixed cases. | Same selected-line set; explain escapes and locale. |
| 3 — Severity grammar | Create INFO, ERROR, WARN, ERRORISH and a leading-space case. Define allowed record format; find ERROR and WARN only. | Verify two equivalent pattern-list approaches; explain excluded records. |
| 4 — Pattern list and empty inputs | Test a nonempty list, empty pattern file, empty line in a pattern file, and a term beginning with a dash. | Record statuses and selected counts; design a rejection policy for empty user terms. |
| 5 — Occurrence distinction | Create a line with repeated identifiers, one with overlapping candidates, and one with no match. | Show selected-line vs extracted-match counts; justify nonoverlap behavior. |
| 6 — Filename allowlist | Create `.py`, `.log`, `.tmp`, hidden and generated synthetic paths. Define a strict scope and use recursive search. | Manual inventory, eligible files, match set and explanation of rule order. |
| 7 — Symlink boundary | Create a private sibling fixture and link inside the search root. Compare safe recursive selection to the same root with an explicit link operand; optionally use `-R` only within this isolated lab. | Explain whether each path is eligible and why a path count may duplicate data. |
| 8 — Binary handling | Create a tiny NUL-containing fixture with a known text fragment. Capture default and skip behavior, inspect bytes with `od`. | No raw binary to terminal; record policy, stdout/stderr/status; preserve original bytes. |
| 9 — Failure and recovery | Search a known matching input and a deliberately missing filename; compare with a legitimate no-match case. | Detect partial output, reject incomplete result, demonstrate successful retry with correct inputs. |
| 10 — Engineering scenario | A synthetic service repo contains old logs, generated output and a version key with a dot. Define authorization, exact pattern mode, locale, file types, directory exclusions, resource budget and validation. | Produce a complete search plan, results, known omissions and a reasoned limitation; no production claims. |

Optional PCRE extension: if the probe passes, design a fixed-width lookaround extraction from a tiny declared text format and compare it with an ERE-based selection. If unavailable, explain the intended semantics without claiming live completion. Avoid expensive regex stress tests.

## 16. Reasoning questions (closed-book attempt first)

1. Why is `grep -F 'a.b' file` not necessarily a whole-line match? What option adds that constraint?
2. Explain both levels of interpretation in `grep -E -e '^(ERROR|WARN)' file`.
3. Why does `a+` behave differently in default GNU BRE and ERE? Give a portable BRE equivalent for one or more `a` characters.
4. What is the difference between `\|` in GNU BRE and `|` in POSIX ERE? How can you express alternatives portably without BRE alternation?
5. Why might an empty pattern file and a pattern file containing one blank line produce radically different results?
6. A line contains `id=1 id=2 id=3`. How many lines does `-c` count and how many nonempty matches does `-o` emit for the expression `id=[0-9]+`? Explain assumptions.
7. Why should a filename glob supplied to `--include` be quoted? How is it different from the content regex?
8. Suppose `--exclude='app.py'` precedes `--include='*.py'`. What happens to `app.py` under GNU grep? What happens to an unmatched `.txt` name? Explain the first-rule fallback.
9. Explain `-r` versus `-R` and why `-r` can still follow a command-line symlink.
10. Why does a matching filename list fail to prove that all eligible bytes were read? What other evidence is needed?
11. Why is `-I` not proof that the omitted file contains no matching byte sequence? Why is `-a` potentially unsafe for terminal display?
12. What does status 1 mean for an ordinary GNU grep command? What does status 2 mean when one matching line has already been emitted?
13. Why does scanning 10 MB rather than 30 MB not guarantee a proportional runtime reduction? Identify three additional costs.
14. Why is `grep -F ERROR` on JSONL not necessarily a count of ERROR-level events? What must a correct parser validate?
15. When might a PCRE feature be appropriate, and why should you avoid making it the default for every search?
16. What should an AI coding agent record when it claims a repository contains no occurrence of a specific configuration key? Describe scope, exclusions, status and evidence.

## 17. Mastery evidence and progression gate

Create a small private evidence record for the lesson (not a change to the curriculum directory structure). Suggested fields: purpose; authorized root and real path; tool and shell versions; filesystem/environment; locale; input encoding and record grammar; link and binary policies; expected file set; actual eligible inventory; expected matches and actual matches; stdout/stderr and statuses; byte counts; negative test cases; input hashes; known omissions; corrective actions; limitations; cleanup. Use only synthetic paths and data. Keep human-readable path listings separate from machine-readable NUL inventories when filenames can contain newlines. Do not include real environment dumps, secrets, user logs or private repository contents. A verified fixture result is not evidence about a different machine or production system.

### Suggested file-level assessment

These are proposed measurable checks for this individual lesson, not an established curriculum-wide numerical grading rule. Pass every required check; redo any failed one independently. Optional PCRE execution may be pending when unsupported, but explain the capability boundary correctly. The next lesson does not require PCRE to be installed.

| Required gate | Observable evidence |
|---|---|
| Mode selection | Correctly select and explain BRE/ERE/fixed mode in at least 5 new scenarios; no false assumption that fixed means whole-line. |
| Pattern accuracy | Positive and negative cases for literal metacharacters, repetition, and explicit record boundaries; results equal independent expected sets. |
| Portability | Correctly identify POSIX options versus GNU-specific examples and explain PCRE dependency. |
| Recursive scope | Independently list eligible files in a new private tree, predict include/exclude results and link behavior, reconcile actual paths. |
| Binary policy | Explain default and skip behavior with byte evidence; no unsafe binary terminal output. |
| Error handling | Demonstrate match, no-match, invalid regex and missing-input outcomes; reject partial results. |
| Resource and safety | State bounded search plan, least privilege, authorized root, no unsafe symlink traversal, input/output budget. |
| Independent reasoning | Answer reasoning questions without copying commands; explain discrepancies and correct them. |
| Integrity | Input checksums unchanged and search evidence reproducible for a fresh known fixture. |

A successful guided execution alone does not establish mastery. If a required utility or platform feature is missing, study its documented behavior and retest later in an authorized environment; do not mark that live gate passed. If your shell environment differs, record differences and consult its own manual. If you cannot explain why a pattern matches, revise sections 3–7. If the file set is wrong, revise sections 8–10. If a partial output is accepted as complete, revisit lesson 04 and section 12 before advancing.

## 18. Consolidation and next scheduled lesson

- Choose literal matching for literal requirements; regex mode only when the pattern language is needed.
- Quote both pattern and filename arguments; distinguish shell quoting from regex escaping and from glob syntax.
- Explicitly bound recursive roots and choose conservative link, binary and special-file policies; include/exclude rules are not security barriers.
- Count selected lines, occurrences and filenames according to their actual meaning; verify expected matches with an independent oracle.
- Retain diagnostics and reject incomplete search results; avoid equating status success with semantic correctness.
- Prefer portable constructs where appropriate; treat GNU extensions and PCRE features as version-specific.

Next: [06-regular-expressions-anchors-classes-groups-and-quantifiers.md](06-regular-expressions-anchors-classes-groups-and-quantifiers.md). Use this lesson's understanding of mode selection and file scope to build and test progressively more precise expressions. Then lesson 07 compares ripgrep's scope and matching model. [Lab 01](../Labs/01-search-and-filter-source-and-log-files.md) integrates the search skills after the applicable lessons. Its scheduled file is not yet designed; use the roadmap's evidence and safety requirements until available.
