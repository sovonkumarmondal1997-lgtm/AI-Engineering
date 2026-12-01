# 07 — find, grep and Pattern Matching Basics

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](06-cat-less-head-tail-and-file-inspection.md) · [Next lesson](08-sort-uniq-cut-wc-and-text-processing.md)

> **Safety boundary:** Discover only approved, small, learner-owned synthetic files inside the verified Case G workspace. Never automatically act on search results, follow unexpected links, search personal or system directories, expose confidential logs, or execute text retrieved from files. All live searches in this lesson are read-only in intent; no elevation or installation is required.

## 1. Introduction, prerequisites and learning objectives

### 1.1 The problem we are solving

Imagine that an application has produced several files. You want to identify the log file and find the records reporting errors. Opening every file would waste time and could expose information you do not need. Two different questions must be answered:

- **Where is the relevant file?** Search the directory tree for names and object properties with `find`.
- **What relevant records does that file contain?** Search the contents of a verified text file with `grep`.

A file called `errors.log` might contain no errors. A file called `events.log` might contain several. File names and file contents are independent sources of information. Neither utility establishes why an error occurred. The search results are observations from which you can form a hypothesis, not a diagnosis.

The goal is to learn to specify what you are looking for, restrict the search, predict the outcome, distinguish matches from failures and verify results. These skills are important when investigating application logs, locating source files, inspecting datasets, troubleshooting deployment failures and validating inputs to automation.

### 1.2 Prerequisites and entry diagnostic

Recall Module 10 (paths, directory entries, regular files, links and permissions), Module 02 (ASCII, UTF-8, bytes, LF and CRLF), Module 08 (processes and exit status), Lessons 03–04 (safety, quoting, path navigation) and Lesson 06 (bounded text inspection). No programming, advanced regex or Linux administration is assumed.

Answer before live practice:

1. From the recorded physical workspace root, where does `logs/events.log` resolve?
2. Why is a filename not a guarantee of the file's contents?
3. Why is a symbolic link not the same as a regular file?
4. What does the LF byte represent in the Case G text files?
5. Why should a filename containing spaces be passed as one quoted operand?
6. What should you do if a sample path is unexpectedly missing or a tool requests elevated privileges?

**Expected reasoning:** The path resolves to the `events.log` file under `ROOT/logs` in the link-free model; names describe labels rather than contents; a symbolic link references another path; LF is byte `0A` and separates fixture lines; quoting preserves argument boundaries; stop, preserve sanitized evidence, verify the path and permissions or use an authorized fallback. Correct all six before attempting the guided examples.

### 1.3 Learning objectives and scope

| Depth | By the end of this lesson you should be able to... |
|---|---|
| M | Explain directory traversal, basename filtering and content-based line selection. |
| M | Construct a bounded GNU `find` search using an explicit starting directory, `-P`, `-maxdepth`, `-type`, `-name` and `-print`. |
| M | Use `grep -F`, `-n`, `-i`, `-v`, `-c` and introductory BRE/ERE patterns on known files. |
| M | Differentiate shell globbing, `find` name patterns, literal matching, basic regular expressions and extended regular expressions. |
| M | Predict the exact selected Case G paths and log lines and verify them independently. |
| M | Interpret GNU grep statuses 0, 1 and 2 and distinguish successful empty discovery from failure. |
| M | Apply quoting, argument boundaries, least privilege, privacy, input-size and traversal limits. |
| A | Explain case-folding, encoding, binary detection, filesystem permissions, link handling and cross-platform differences. |
| D | Defer complex regex, automatic search-result execution, advanced recursive discovery, large-scale indexing, parsing structured records, production log aggregation and search optimization. |

M means independent mastery, A means awareness and explanation, D means implementation is deferred. Lesson 08 will cover text transformations and counts in more detail. Lessons 09–11 will expand streams, pipelines and shell expansion. The dedicated `02-Linux_Fundamentals/` stage provides deeper text-processing and administration skills. Do not try to learn all of those subjects here.

## 2. The mental model: filesystem discovery versus text selection

### 2.1 Filesystem discovery

A directory contains names associated with filesystem objects. A name can refer to a directory, regular file, link or another object. Directory traversal means visiting the entries of a directory and, within the permitted scope, visiting entries of its child directories.

`find` is a program that starts at one or more named paths and evaluates an expression against the objects it encounters. It can use information such as object type and basename (the last path component), and perform an action such as printing a matching path. It does not, by default, read the text content of each matching regular file to decide whether it contains a word.

```text
Simplified directory discovery model

 Explicit start: logs/                depth 0
          |
          +-- events.log              depth 1
                 |
                 v
         Evaluate object tests
           regular file?    yes
           basename *.log? yes
                 |
                 v
         Print path: logs/events.log
```

Directory depth is measured from the named starting path, not necessarily from the filesystem root. The starting object itself is depth zero. Directory enumeration order is not guaranteed to be alphabetical. `find` does not promise a stable snapshot of a concurrently modified tree.

### 2.2 Content-based selection

`grep` reads input, normally considers each line in the input and selects lines according to a matching rule. It may print the complete selected lines, annotate them with line numbers or report the count of selected lines. Unless other options request a different output, it prints a selected line once even if the pattern occurs several times within it.

```text
Simplified text search model

 known file logs/events.log --> open/read bytes --> identify lines
                                                     |
                                               matching rule
                                               /           \
                                      selected             not selected
                                         |                       |
                                  print/count line         omit line
                                         |
                                  output + exit status
```

The utility's input comes from a verified file or standard input (stdin). This lesson supplies an explicit file operand every time. Without it, ordinary nonrecursive `grep` may wait for input from your terminal. Standard output (stdout) carries results; standard error (stderr) carries diagnostics; the shell receives an exit status. These channels are distinct; an error message is not a selected record.

### 2.3 Compare the two tasks

| Question | Tool | Input to the matching operation | Output in this lesson |
|---|---|---|---|
| Which files in `logs` end in `.log`? | `find` | Basenames and type information | Matching paths |
| Which lines in `events.log` contain the exact text `ERROR`? | `grep -F` | Text lines | Selected lines |
| Which lines have a timestamp-shaped prefix followed by WARN or ERROR? | `grep -E` | Text lines | Selected lines |
| How many lines contain the fixed text `worker`? | `grep -cF` | Text lines | Number of selected lines |

A line count is not a file count. A matching pathname is not proof of matching file content. To investigate a log, first discover the expected name, check its type and identity, then inspect its content with an explicit operand. Do not automatically run another program for every discovery result.

## 3. Execution context and mandatory safety

All live Bash examples inherit the approved environment from Lesson 03, navigation safeguards from Lesson 04 and inspection limits from Lesson 06. Reuse the verified Case G root. Do not recreate the original fixture or overwrite anything to make a failed check succeed.

| Item | Required context for all primary commands |
|---|---|
| OS and shell | Approved existing Linux, GNU Bash 5.x; reference profile Debian GNU/Linux 13, Bash 5.2.37. |
| Utility family | GNU Findutils 4.10.0, GNU grep 3.11, GNU Coreutils 9.7 reference profile; inspect your actual local versions and supported options. |
| Dependencies | `find`, `grep`, `ls`, `id`, Bash `pwd`, `printf`, `command`; optional `sha256sum`, `head`, `wc` from earlier lessons. |
| Workspace | Current physical path equals the recorded `ROOT` from Lesson 03; all selected parents and files are approved, owned and link-free. |
| Inputs | Case G synthetic regular files only; ASCII-compatible UTF-8, LF, final LF, no BOM, control sequences or secrets. |
| Locale | `LC_ALL=C` inherited from the teaching shell. Default Bash glob behavior from Lesson 03; no untrusted alias/function overrides. |
| Effects | R = read-only inspection in intent (access times and caches may change); S = session-local state/check. No source writes, package changes or elevation. |
| Bounds | At most 64 files; each at most 16 KiB; at most 2 MiB total logical workspace data; at most 3 directory levels per search (examples use at most 2 from explicit start); at most 20 lines per preview; at least 100 MiB available before fixture setup. |
| Time and resources | Execute one command at a time; stop own foreground observation within 10 seconds. No stress testing, process loops, background scanning, recursion over system data or network access. |
| Alternatives | Existing approved WSL 2 Linux filesystem or approved Linux VM with matching tools. PowerShell/macOS alternatives in §11; paper tasks if no compatible environment. |

The numerical limits are teaching policies, not hard resource-enforcement mechanisms. `-maxdepth` limits depth, not the number of objects at one level or the number of bytes read. `grep -c` reduces printed output, not necessarily scanning cost. `-P` changes symlink handling but does not create a security sandbox, prevent all path-resolution races or enforce authorization. The private workspace is not OS-level isolation. Do not use host mounts, shared/synced/network folders or production logs. Do not search outside the workspace, including home directories, system paths, other users' files, devices or special files. Do not use `sudo`, recursive content searches, `find` deletion or command-execution actions, or automatic processing of unknown results.

### 3.1 Re-establish the approved environment

Run these separately in the existing trusted teaching shell. The first verifies effective UID (user ID); 0 means root and must stop the activity. The second prints the physical CWD (current working directory). The third prints the existing root variable privately for comparison. `printf` uses `%s` for a string and `\n` for LF. The double quotes preserve the variable as one argument. Never assign `ROOT` to an arbitrary current directory to bypass a mismatch.

```bash
id -u
pwd -P
printf '%s\n' "$ROOT"
```

Expected: a nonzero numeric UID, and both path observations equal the recorded approved physical root. Each command normally returns status 0 on success. Do not share your real UID, home path or prompt in evidence. If a new teaching shell is needed, follow Lesson 03 rather than reusing unverified shell state. Do not execute the remaining examples until the root is established.

Verify the implementations (R/S). `command -v` resolves a name; inspect each result separately, since a multiple-name invocation does not necessarily prove all names exist. `--version` is a GNU utility option, not a universal convention. Review local help using Lesson 03 when an option is unfamiliar.

```bash
command -v find
command -v grep
find --version
grep --version
```

Expected: trusted executable paths, GNU version information and status 0 for each successful check. If a name resolves to an unexpected alias or function, a different utility family, or is missing, stop live practice and consult the documented fallback. Do not install packages to meet this check.

### 3.2 Recheck fixture names, types and bytes

```text
ROOT/                              recorded physical path
├── data/
│   ├── .note                      14 B
│   ├── labels.txt                 21 B
│   ├── name with space.txt        12 B
│   ├── note.txt                    7 B
│   └── numbers.txt                 9 B
├── logs/
│   └── events.log                185 B
├── out/                           no writes for this lesson
├── scratch/                       prior authorized disposable work only
└── scripts/
    └── report.sh                 414 B (do not execute here)
```

The seven original files are preserved. A prior scratch copy is not a source fixture and is outside our search start paths. `ls -ld` inspects directory or file entries themselves rather than listing directory contents. `--` ends option parsing for this GNU `ls`. First inspect the exact parent directories, then the exact file entries. Confirm ordinary regular files (`-` in the first mode position), directories (`d`), expected ownership, no links (`l` would require stopping), and known sizes. In addition, verify directory inventories before searching: if extra/unexpected entries exist, stop and do not investigate them.

```bash
ls -ld -- . data logs scripts
ls -la -- data logs scripts
ls -ld -- data/.note data/labels.txt 'data/name with space.txt' data/note.txt data/numbers.txt logs/events.log scripts/report.sh
```

Metadata is environment-dependent. A successful listing does not by itself certify type, owner, safety or content. Check each criterion manually. Quoting the space-containing name keeps one operand. Never rely on textual path prefixes alone to guarantee confinement; trust the approved private environment and the exact verified path chain. If anything differs, stop and use the remediation in Lesson 03.

For independent content verification, compare the hashes to the known reference, not merely to a second run of the same search. Use `sha256sum` only if already available and trusted. Each filename is a fixed verified operand.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

| Original input | Bytes | Expected SHA-256 (supplied reference) |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Expected: each digest and size matches the Lesson 03 baseline. Successful exit status means the hashing operation succeeded, not that the digest automatically matched a reference. Hash equality is strong byte-integrity evidence, not proof of trusted origin. If hashing is unavailable, verify known text and sizes as in Lesson 06 and mark hash evidence unavailable. Do not invent measurements.

### 3.3 Per-command operating protocol

Before each live command: verify CWD, exact start directory and input files, ownership, type, no links, known content, size limits and tool identity; read every option and quote; predict the result. Execute one command; capture status immediately when required. Inspect output and compare it against the predictions and independent fixture trace. On unexpected output or an unexpected error, stop. If a process waits, interrupt only your own foreground operation with Ctrl+C (see Lesson 03); do not use force termination or elevation as automatic recovery. No cleanup is needed for the read-only examples. Record evidence outside the sample tree in the learning journal.

## 4. `find` — bounded filesystem discovery

### 4.1 Syntax and mechanism

The following is **syntax notation**, not a command to type literally:

```text
find [link-handling option] START_PATH [tests] [action]
```

The optional portions are shown in square brackets. `START_PATH` is an explicit actual directory name in the approved workspace, not a placeholder to enter. In the reference GNU implementation, put `-P` before the start path, and the expression after the path. This placement matters; GNU `find` has its own argument grammar. Do not assume a universal `--` convention will fix ambiguity in arbitrary `find` invocations. Our starting paths are fixed names without leading dashes.

| Component | Role | Meaning |
|---|---|---|
| `find` | Program | Traverse and evaluate filesystem objects. |
| `-P` | Link-handling option | Default GNU behavior; do not dereference encountered symlinks for the tests used here. |
| `logs` | Starting path | Search only the approved `logs` subtree. |
| `-maxdepth 2` | Depth limit | Examine objects at depths 0, 1 or 2 relative to `logs`. |
| `-type f` | Test | Select regular files; `f` is the regular-file type code. |
| `-type d` | Alternative test | Select directories; `d` is the directory type code. |
| `-name '*.log'` | Test | Match the basename against the supplied wildcard pattern. |
| `-print` | Action | Print each matching path, followed by a newline. |

The tests used together imply logical AND: the object must satisfy all of them to reach `-print`. In a simple educational model, `find` enumerates directory entries, obtains the metadata needed to test them and emits paths for selected objects. Exact system calls, optimizations and traversal order depend on implementation and filesystem; the model is not a syscall trace.

`-maxdepth 2` is a GNU-supported option, not assumed portable to every platform. It is not a substitute for the file-count, privacy and size limits. `-P` will not make an untrusted start path safe if an intermediate component resolves through a link; nor does it enforce a mount boundary. The lab excludes links and untrusted ancestors in the first place. A matched path can change after discovery in a mutable tree; the private, controlled fixture is required for reproducible results.

### 4.2 Guided example: locate the log file (R)

Start at the verified Case G root; the input is the single-file `logs` directory. Use one bounded search, no writes or elevation.

```bash
find -P logs -maxdepth 2 -type f -name '*.log' -print
```

Expected stdout [C/S]:

```text
logs/events.log
```

Expected status: 0. Reasoning:

1. `logs` is visited at depth zero. It is a directory, so it fails `-type f`.
2. `logs/events.log` is visited at depth one. It is a regular file.
3. Its basename `events.log` ends in `.log`, so the name test succeeds.
4. The print action emits its path. No further entries are expected.

The pattern `*.log` means any sequence of zero or more characters followed by the literal suffix `.log` in this basename-pattern context. Single quotes prevent the shell from trying to match the wildcard in the current directory. The quotes themselves are not delivered as literal characters in the argument.

Verify against the known directory inventory from §3.2. If a different name is returned, do not inspect it automatically. If zero paths are printed, use status and the expected inventory to diagnose whether the selection or the input is wrong. No cleanup is required.

### 4.3 Other controlled name and type selections (R)

Run one at a time after the same preflight. These are all bounded searches using the identical GNU profile and Case G data. `-maxdepth 1` permits the starting directory and its immediate children only; the `-type f` test prevents a starting directory from being printed as a regular file. `-name` compares basenames, not the full path or file contents.

```bash
find -P data -maxdepth 1 -type f -name '*.txt' -print
```

Expected set of four paths [C/S], in no guaranteed order:

```text
data/labels.txt
data/name with space.txt
data/note.txt
data/numbers.txt
```

Expected status 0; four paths, not five: `.note` has no `.txt` suffix. Compare the set by eye, not by assuming alphabetical output. A path with spaces is still one printed line in this fixture. Arbitrary filenames may contain newlines, so line-oriented path processing is not a safe general-purpose protocol. Do not split unknown search results on whitespace or act on them automatically.

Find a particular basename containing spaces:

```bash
find -P data -maxdepth 1 -type f -name 'name with space.txt' -print
```

Expected exactly `data/name with space.txt`, status 0. The whole name is one pattern argument. Find's pattern rules are still active within the argument; quoting for the shell is not equivalent to disabling matching metacharacters inside `find`.

Find the hidden sample by its exact basename (ordinary GNU `find` name matching can include dot-prefixed names; it does not follow Bash's default pathname-expansion exclusion rule):

```bash
find -P data -maxdepth 1 -type f -name '.note' -print
```

Expected exactly `data/.note`, status 0. A leading dot is a naming convention, not a permission or encryption boundary.

Look for the start directory itself, using `-maxdepth 0`:

```bash
find -P logs -maxdepth 0 -type d -print
```

Expected exactly `logs`, status 0; no descent. This illustrates object selection independently of content.

### 4.4 No-match versus error (R)

Predict a search for a suffix that is absent from the verified Case G directory. Run the status check immediately after the search; `$?` is Bash's previous-command status, not a count of output lines. The `printf` format prints the status followed by LF.

```bash
find -P logs -maxdepth 2 -type f -name '*.csv' -print
printf 'status=%s\n' "$?"
```

Expected stdout is empty for `find` and `status=0` for `printf`. A successful traversal with no matching path is a valid outcome. If the start directory does not exist or cannot be traversed, GNU `find` normally reports diagnostics and a nonzero status. Do not equate a partial result with a complete successful search. For permission or traversal failures use the paper scenario in §10; never create inaccessible directories or change permissions merely to reproduce an error. `find` status does not share grep's match/no-match convention.

### 4.5 Scope boundaries

Other `find` expressions can filter based on size or timestamps and perform more complex actions. Those are awareness only here. Do not use `-exec`, `-delete`, recursion outside the known sample directories or link-following options. Even a read-only tree search may reveal sensitive paths, encounter inaccessible objects or consume substantial I/O. Advanced metadata predicates, safe machine-readable filename handling, index-based search and production data discovery belong downstream.

## 5. `grep` — literal text and matching lines

### 5.1 Fundamentals and options

`grep` searches input for patterns and selects lines. A literal pattern is text to be matched as written. A regular expression (regex) is a formal description of a set of matching strings. By default GNU `grep` interprets a pattern as a basic regular expression (BRE). For exact ordinary text use `-F`; for the introductory extended regular expression (ERE) rules in §7 use `-E`.

Syntax notation, not executable placeholders:

```text
grep [OPTIONS] -- PATTERN FILE
```

`--` marks the end of option processing in GNU grep; a pattern beginning with a hyphen will not be mistaken for an option after it. In this syntax the pattern is one argument, then the explicitly named file. `--` does not prevent wildcard expansion by the shell or regex interpretation inside the utility; correct quoting and mode are separate requirements.

| Option | Meaning | Important detail |
|---|---|---|
| `-F` | Fixed strings | Characters such as `.`, `*` and `\|` have no regex meaning in the pattern. |
| `-G` | Basic regular expressions | GNU default; explicit `-G` can make the choice visible. |
| `-E` | Extended regular expressions | Enables ERE notation for grouping, alternatives and repetition. |
| `-n` | Show line number | One-based source line numbers precede selected lines. |
| `-i` | Ignore case distinctions | Locale and encoding may affect behavior. |
| `-v` | Invert selection | Select lines that do not match the pattern. |
| `-c` | Count selected lines | Not total substring occurrences; with `-v` counts nonmatching lines. |

Short options can be combined when compatible: `-Fn` means `-F -n`. Choose the pattern mode intentionally; do not mix `-F`, `-G` and `-E` in one exercise. Normal grep selects an entire line if any substring matches; `-n` adds the source line number. It does not necessarily parse fields, check a schema or enforce whole-record equality. Avoid recursive grep, quiet mode and output-suppression options in this module because they complicate input bounds and diagnostics.

### 5.2 The exact Case G log (supplied synthetic input)

The log consists of eight fictional records, each with five fields separated by ASCII `|`: HH:MM, uppercase severity, lowercase service, three-digit illustrative status code, integer latency in milliseconds. There is no header. Each record ends in LF. There are no embedded delimiters, quoted fields, tabs, ANSI control characters or secrets. Here a record counts as an error when its severity is exactly `ERROR`; the illustrative code alone is not the definition of error.

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

Number the records on paper (1–8), not by altering the file. Trace the severity field independently before executing a search:

| Source line | Severity | Service | ERROR selected? | WARN or ERROR selected? |
|---:|---|---|---|---|
| 1 | INFO | api | No | No |
| 2 | ERROR | worker | Yes | Yes |
| 3 | WARN | api | No | Yes |
| 4 | INFO | db | No | No |
| 5 | ERROR | api | Yes | Yes |
| 6 | INFO | worker | No | No |
| 7 | ERROR | worker | Yes | Yes |
| 8 | WARN | db | No | Yes |

Manual totals: 3 ERROR, 2 WARN, 3 INFO; 3 + 2 + 3 = 8. Five records are WARN or ERROR, the complement of INFO for this exact three-level fixture. Do not assume this complement in arbitrary production data: additional severities or malformed rows may exist.

### 5.3 Guided fixed-string search (R)

Goal: find the records containing the exact delimited text `|ERROR|`. Verify the named `logs/events.log` file and run from ROOT with the common context and limits in §3.

```bash
grep -Fn -- '|ERROR|' logs/events.log
```

Expected stdout [C/S]:

```text
2:09:01|ERROR|worker|503|80
5:09:04|ERROR|api|500|45
7:09:06|ERROR|worker|502|60
```

Expected status 0. `-F` tells grep to match the bars and letters literally; `-n` adds source line numbers and a colon. `--` ends options. Single quotes preserve the vertical bars as part of one pattern, instead of shell pipeline operators. The `2:`, `5:`, `7:` prefixes are output metadata added by the program, not bytes stored in the log. Verify against the manual table. Within this constrained fixture, the delimiters identify the severity field. In a more general schema the same substring could appear in another field, so this is not a universal field parser.

### 5.4 Case-insensitive and inverted selection (R)

Search for lowercase `error`, ignoring case with `-i` and adding numbers with `-n` (default BRE here contains no special regex characters). Under the C locale, ASCII letters compare case-insensitively as expected.

```bash
grep -in -- 'error' logs/events.log
```

Expected stdout [C/S] is the same three numbered lines from §5.3; status 0. Without `-i`, the lowercase fixed string `error` has no match in this dataset. Do not assume all Unicode case mappings follow the same simple rules, or that changing locale leaves all search results unchanged.

Invert a fixed-string selection. `-vF` means select lines not containing the literal `|INFO|`. There is no `-n` here, so no source line-number prefixes are printed.

```bash
grep -vF -- '|INFO|' logs/events.log
```

Expected stdout [C/S]:

```text
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:04|ERROR|api|500|45
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

Expected status 0. Verify by rejecting the three INFO rows and retaining rows 2, 3, 5, 7, 8. The result is a complement with respect to the eight input lines, not proof that every retained row is valid.

### 5.5 Count matching lines, not occurrences (R)

```bash
grep -cF -- '|ERROR|' logs/events.log
```

Expected stdout `3` followed by LF; status 0. This is a count of selected lines. On the supplied fixture, the number of ERROR records equals this count because the input has one record per line and a constrained field format.

Paper example (do not create a new file): If a two-line text contains `error error` on the first line and `ok` on the second, `grep -cF` for `error` counts **1 selected line**, not 2 occurrences. With `-v` it counts the one line that does not contain `error`. If there are no matches, `grep -cF` prints `0` for the single input file and returns status 1, not 0.

### 5.6 Exact filename operands and sample datasets (R)

A filename with spaces must be quoted independently of the pattern. Search the known 12-byte sample file for the literal text `sample name`:

```bash
grep -Fn -- 'sample name' 'data/name with space.txt'
```

Expected stdout `1:sample name` followed by LF; status 0. Both the pattern and the filename are separate single arguments. Do not use unquoted filenames, guessed variables or automatically parsed path strings. Verify with the supplied text from Lesson 03.

Search the label dataset for `api`:

```bash
grep -Fn -- 'api' data/labels.txt
```

Expected stdout [C/S]:

```text
1:api
3:api
```

Expected status 0. The source lines are `api`, `worker`, `api`, `db`, `db`. Literal search does not deduplicate records. This prepares for Lesson 08's adjacent versus global duplicate reasoning.

## 6. Three different pattern languages and the shell's role

### 6.1 Pattern context matters

A single punctuation mark can mean different things in different languages. Before entering a pattern, identify which component interprets it.

| Pattern and context | Interpretation | Example reasoning |
|---|---|---|
| Bash unquoted glob `*.log` | Expand matching pathnames before invoking the utility | Looks in the applicable current directory/path component. |
| `find -name '*.log'` | Match the basename of each visited object | Can find a nested file because traversal and matching are separate. |
| `grep -F 'a.b'` | Match three literal characters | The dot is a literal period, not a wildcard. |
| `grep -E '^ERROR'` | Match ERROR at the start of a line | No G log row begins with ERROR; timestamp comes first. |
| `grep -E '[0-9]+'` | Match one or more digits in C locale | Every G log row has at least one digit; does not validate the whole line. |
| `grep -E 'WARN$'` | Match WARN at the end of a line | No G log row ends with WARN; each ends in latency digits. |

The inline fragments above are explanatory pattern notation, not complete executable commands. Use the full examples with explicit known inputs in this lesson.

A shell glob matches pathnames and usually works on individual path components; `find -name` applies a wildcard pattern to basenames. A regex generally matches a substring of a line unless anchors or other constraints say otherwise. In a shell glob `*` stands for any sequence of characters (including empty), while in a regex `*` repeats the preceding atom zero or more times. In a regex `.` usually matches a single character, not a literal period. A shell glob `?` matches a single character; in ERE `?` makes the preceding atom optional. They are not interchangeable.

### 6.2 The two-stage interpretation model

```text
User types: find -P logs -maxdepth 2 -type f -name '*.log' -print
                               |
                        Bash parses input
                        single quotes protect *
                               |
                        executable receives arguments
                        ... -name, *.log, -print
                               |
                        GNU find traverses logs
                        applies its own wildcard test
                               |
                        logs/events.log
```

```text
User types: grep -Fn -- '|ERROR|' logs/events.log
                               |
                        Bash parses input
                        quotes protect vertical bars
                               |
                        grep receives argv elements
                        -Fn, --, |ERROR|, logs/events.log
                               |
                        GNU grep fixed-string mode
                        selects matching text lines
                               |
                        source line numbers + text
```

`argv` refers to the argument vector supplied to a program. The executable name is conventionally its first element; the diagrams focus on the arguments after it. The diagrams are simplified for introductory reasoning, not complete shell grammar.

When a pattern is unquoted, the shell may expand wildcards into zero/one/many pathname words depending on settings and matches. In the module's default Bash configuration, an unmatched glob remains unchanged, so an unquoted wildcard might appear to work by accident. Under `nullglob` it may disappear; under `failglob` it can cause expansion failure. Other shells may behave differently. The success of one unquoted example is not evidence of portability or safety. Always quote patterns intended for the utility.

### 6.3 Quoting and escaping are not the same as literal matching

Single quotes in Bash preserve the literal characters inside them, including backslashes, dollar signs and wildcard characters (a single quote itself cannot occur directly inside a single-quoted string). Double quotes preserve word boundaries but allow certain expansions, including variables and command substitutions. For constant search patterns here, prefer single quotes. Quoting does not make the regex itself literal; `grep -E 'a.b'` still interprets dot as a regex metacharacter. `grep -F 'a.b'` matches a literal dot because of `-F`.

In the Case G ERE `'\|'`, the shell preserves the backslash and vertical bar; grep interprets the backslash as escaping its regex alternation metacharacter. A bare `|` within a quoted ERE remains an alternation operator for the regex engine, but not a shell pipeline. Do not remove quotes or add backslashes mechanically.

Paper trace only: a pattern `-sample` might be mistaken for an option if positioned before the end-of-options marker; `grep -F -- '-sample' FILE` illustrates the intended argument separation. `FILE` is explanatory notation; no such input is created or searched here. With `find`, use the documented expression syntax and explicit safe start names rather than borrowing grep's option conventions.

Full quoting, escaping and expansion rules are deferred to Lesson 11. The minimum mastery here is predicting the actual pattern argument and selecting the right matching mode.

## 7. Regular-expression foundations (BRE and ERE)

### 7.1 Build patterns from small components

A regex describes a matching condition on text. Start with literal letters and digits, then introduce limited operators. An atom is a basic matching unit such as a literal character, a character class or a parenthesized group. Repetition applies to the preceding atom. Anchors match positions, not characters.

| ERE construct | Meaning in this lesson | Example |
|---|---|---|
| `ERROR` | Literal sequence | Matches a substring containing those letters. |
| `^` | Start of line | `^09:` requires that prefix. |
| `$` | End of line | `200$` requires ending digits 200, not necessarily a status code. |
| `.` | A single character in ordinary text, excluding line separator in these line searches | `a.i` can match `api`. |
| `[0-9]` | One digit from 0 through 9 in C locale | `[0-9][0-9]` matches two adjacent digits. |
| `[abc]` | One of a, b or c | Not the three-character string `abc`. |
| `[^0-9]` | One character outside that digit range | Position of `^` inside class changes meaning. |
| `*` | Zero or more preceding atoms | `a*` can match an empty string. |
| `+` | One or more preceding atoms | `[0-9]+` matches a digit sequence. |
| `?` | Zero or one preceding atom | `colou?r` accepts color or colour. |
| `{2}` | Exactly two repetitions | `[0-9]{2}` is two digits. |
| `(WARN\|ERROR)` | Group and alternation | Match either literal word. |
| `\\|` | Literal vertical bar in ERE | A field delimiter in this fixture. |

This table teaches selected GNU grep ERE constructs, not every regex dialect. Avoid patterns that unintentionally match an empty string or are insufficiently constrained. A regex with an empty match can select every input line. A digit range is not full numeric validation; the timestamp-shaped prefix `[0-9]{2}:[0-9]{2}` would accept values such as `99:99`. We rely on the fixture's already validated data format, not on regex alone to enforce valid times or codes.

### 7.2 Basic versus extended regular expressions

BRE is GNU grep's default. ERE is requested with `-E`. For the operators in this lesson, they mainly differ in notation; some familiar ERE metacharacters are ordinary characters in BRE unless escaped. GNU BRE also supports extensions not guaranteed by every BRE implementation. Do not assume Python, JavaScript, .NET, Perl-compatible and POSIX-style regex dialects are identical.

| Desired matching rule | GNU BRE notation | ERE notation |
|---|---|---|
| Start of line | `^` | `^` |
| Two digits | `[0-9]\{2\}` | `[0-9]{2}` |
| One or more digits | `[0-9]\+` (GNU extension) | `[0-9]+` |
| Group | `\(WARN\)` | `(WARN)` |
| Alternative | `WARN\\|ERROR` (GNU extension) | `WARN\|ERROR` |
| Literal vertical bar | bare `\|` in BRE | `\\|` in ERE |

Choose the documented mode rather than guessing whether a metacharacter needs escaping. BRE and ERE syntax can be written differently while expressing the same matching condition. Use the ERE mode for grouped alternatives in this lesson, and practice BRE with one small, portable-style repetition example.

### 7.3 Worked BRE and ERE comparison (R)

The exact Case G numbers file contains four lines: `2`, `10`, `2`, `1`, each ending with LF. Predict the line whose complete content consists of exactly two digits. The anchors prevent a longer line from satisfying the condition merely because it contains two adjacent digits. `-G` explicitly chooses BRE; `-E` chooses ERE; `-n` adds line numbers.

```bash
grep -Gn -- '^[0-9]\{2\}$' data/numbers.txt
grep -En -- '^[0-9]{2}$' data/numbers.txt
```

Run separately; both are expected to print `2:10` followed by LF, status 0. Verify by comparing the four original lines. The expected output equality for this input is not a promise of universal regex-dialect compatibility.

For an ERE using dot as a single-character wildcard, predict the matches in the label file:

```bash
grep -En -- '^a.i$' data/labels.txt
```

Expected `1:api` and `3:api` on separate lines; status 0. The anchors restrict the whole line to three characters, starting with `a` and ending with `i`. This would match other three-character strings fitting the condition, not just `api`. Use fixed string matching if the exact word is the intended predicate.

### 7.4 Guided ERE: WARN or ERROR after a timestamp (R)

The roadmap's exact pattern is:

```bash
grep -En -- '^[0-9]{2}:[0-9]{2}\|(WARN|ERROR)\|' logs/events.log
```

Expected stdout [C/S]:

```text
2:09:01|ERROR|worker|503|80
3:09:02|WARN|api|429|25
5:09:04|ERROR|api|500|45
7:09:06|ERROR|worker|502|60
8:09:07|WARN|db|429|30
```

Expected status 0. Understand the expression before executing:

```text
 ^   [0-9]{2}  :  [0-9]{2}  \|  (WARN|ERROR)  \|
 |       |     |      |      |        |        |
 start  2      colon  2    literal   one of   literal
        digits        digits bar    two levels bar

 Example prefix:
       09      :      01     |      ERROR      |
```

The `-E` selects ERE notation, `-n` prints source line numbers, `--` ends options. The first `^` anchors the start of the line. `[0-9]{2}` consumes exactly two digits, `:` is literal, and the second digit pair follows. Each `\|` matches a literal separator; `(WARN|ERROR)` groups two alternatives. The expression does not require the remainder of the record to match the full five-field schema. It is correct for selecting the defined severity field in this specific verified fixture, not for proving full log validity. Compare with the manual severity table independently; the five selected rows must be exactly 2, 3, 5, 7, 8. No file is changed.

### 7.5 Anchoring and deliberate nonmatches (R)

A pattern can be syntactically valid but semantically wrong. Predict whether the following patterns find anything in the known log. Run the two commands separately; the status print must immediately follow the preceding search.

```bash
grep -E -- '^ERROR' logs/events.log
printf 'status=%s\n' "$?"
```

Expected no selected lines and `status=1`: the timestamp starts each line.

```bash
grep -E -- 'WARN$' logs/events.log
printf 'status=%s\n' "$?"
```

Expected no selected lines and `status=1`: latency digits end each line. A valid regex may return no matches because the requested text position does not correspond to the data layout. Revisit the format rather than treating absence of output as a tool crash.

## 8. Exit-status reasoning and diagnostics

### 8.1 Interpret search outcomes correctly

| Utility and outcome | Reference GNU status | Output expectation | Your decision |
|---|---:|---|---|
| grep selects at least one line, no error | 0 | Selected lines or count (depending on options) | Verify selected records against the intended predicate. |
| grep selects no lines, no error | 1 | No lines in ordinary mode; `-c` prints zero for one file | Valid empty selection; confirm data and pattern. |
| grep encounters an error | 2 | Diagnostic on stderr; partial output may exist in other scenarios | Stop and diagnose; do not publish as a no-match result. |
| find completes search | 0 | Any number of matching paths, including zero | Check path list and intended scope. |
| find encounters a traversal/processing error | Nonzero | Diagnostic; partial paths may be present | Treat discovery as incomplete. |

Other grep implementations can use error statuses greater than 1, not necessarily exactly 2. This module uses GNU grep's normal status conventions, not a generic promise across all tools and flags. Quiet mode (`-q`) has special behavior when a match is found despite an error; we avoid it so diagnostics and normal outcome distinctions remain visible. Shell errors such as a missing command or interruption may produce other status values. Exit status is not a count and does not prove correctness, data freshness or completeness.

### 8.2 Deliberate no-match test (R)

Confirm the known eight-line log contains no `ABSENT_TOKEN` by reading the supplied data, then run:

```bash
grep -F -- 'ABSENT_TOKEN' logs/events.log
printf 'status=%s\n' "$?"
```

Expected: no grep stdout or stderr in the valid normal case, followed by `status=1` from printf. An intentionally absent token is not an unexpected error. Keep this observation distinct from a file-not-found condition. `$?` is overwritten by subsequent commands, including another status-printing command. Capture it immediately; the `printf` call's own success does not change the already printed search status.

### 8.3 Deliberate missing-input test (R)

Only perform this after confirming `logs` is the approved parent and `logs/missing.log` is absent (including no dangling symlink) in the known inventory. It is a deliberately missing path, not a file to create. Do not substitute another missing system path. No elevation or writes.

```bash
grep -F -- '|ERROR|' logs/missing.log
printf 'status=%s\n' "$?"
```

Expected: grep prints a missing-file diagnostic to stderr, no matching stdout, and the status print reports `status=2`. Exact diagnostic text and path presentation may vary. Treat this as evidence of an unsuccessful search, not evidence that no ERROR records exist. If the path unexpectedly exists, do not run the example or read it. Stop, record the discrepancy and follow Lesson 03's procedure.

### 8.4 Compare the three outcomes as independent observations

Use §5.3 for status 0, §8.2 for status 1 and §8.3 for status 2. To capture status 0 in a fresh safe repeat:

```bash
grep -Fn -- '|ERROR|' logs/events.log
printf 'status=%s\n' "$?"
```

Expected three numbered lines and `status=0`. Record actual stdout, stderr and status separately for each case. In later automation, treating every nonzero status as the same condition can hide a data problem or incorrectly treat an expected no-match as a failure. Conversely, ignoring all nonzero statuses may publish false results. Lesson 09 will expand this reasoning; do not combine tools into automated pipelines yet.

## 9. Guided workflow: predict, execute, verify

### 9.1 Procedure

Use the command cards already provided, in this order. Do not execute a new step if a prerequisite check fails. No new output files are created. Start at the exact verified Case G root.

| Step | Intent / reference | Predicted result [C/S] | Verification |
|---:|---|---|---|
| 1 | §3 preflight | Approved nonroot root; exact input identity, counts and sizes | Compare to recorded setup and original hash ledger. |
| 2 | §4.2 find the log | `logs/events.log`, status 0 | Compare to actual approved inventory. |
| 3 | §5.3 literal ERROR selection | Rows 2, 5, 7, status 0 | Manual severity table and exact text. |
| 4 | §7.4 grouped ERE | Rows 2, 3, 5, 7, 8, status 0 | Independent severity tally. |
| 5 | §5.4 case-insensitive selection | Rows 2, 5, 7, status 0 | Compare original case in fixture. |
| 6 | §5.4 inverse INFO selection | Five unnumbered lines, status 0 | Complement of rows 1, 4, 6. |
| 7 | §8.2 expected absence | No selected lines, status 1 | Manual check for absent token. |
| 8 | §8.3 missing input | Diagnostic, status 2 | Confirm absent path before execution. |
| 9 | §5.5 count | 3, status 0 | Count manually, not merely by rerunning grep. |
| 10 | §3.2 repeat integrity check | Original seven hashes unchanged | Compare to original ledger and preflight. |

Capture statuses immediately whenever required using the method in §8; for steps not shown with an adjacent status print, use the same `printf` command immediately after the search. Do not run the print after some other check and attribute it to the search. Compare outputs on content and numbers, not colors, incidental terminal formatting or real machine paths.

### 9.2 Independent arithmetic and interpretation

Given eight total records and three selected ERROR records, the sample ERROR record fraction is `3/8`. Multiplying by 100 gives 37.5%. The WARN-or-ERROR fraction is `5/8 = 62.5%`. These are exact proportions of this synthetic file, not service error rates, probabilities or representative production measurements. A real error-rate metric requires a defined denominator (for example, completed requests), a time window, coverage and data-quality checks. A log record need not correspond one-to-one to a request. Learn to state what you counted.

The following checks should reconcile: ERROR (3) + WARN (2) + INFO (3) = 8; WARN or ERROR (5) = 8 − 3 INFO. The inverse search equals the grouped search only under the known fixture assumptions. A mismatch could indicate a wrong file, a wrong pattern, a fourth level, a corrupted row or unexpected locale/utility behavior. Do not change source data merely to force agreement.

### 9.3 Evidence and cleanup

Record the command, arguments, case identifier, shell and utility version, physical root role (not actual private path), predicate and expected result. Record your observed output and status, compare manually and explain any discrepancy. Repeat the original SHA-256 check from §3.2 if available. If a hash differs, stop and retain sanitized evidence rather than regenerating the original. Read-only file inspection may change access timestamps or cache state; the hash check verifies bytes, not unchanged metadata. No source writes, cleanup commands or new files are required. Preserve Case G for Lesson 08. Do not copy personal logs into the fixture or publish private output.

## 10. Troubleshooting, limitations and common misconceptions

### 10.1 Diagnose systematically

```text
Unexpected result
       |
       v
 Stop further actions --> Verify approved root and file identity
       |                  Verify tool/version and argument boundaries
       v
 Inspect status + diagnostic + known fixture text
       |
       +-- status 1 grep, valid input? --> examine predicate and intended absence
       +-- nonzero error? -------------> diagnose safely, no elevation
       +-- status 0, wrong rows? ------> check predicate, mode, fields, locale
       |
       v
 Re-run one bounded read-only check if safe; record correction
```

| Symptom | Possible cause | Safe response |
|---|---|---|
| `find` prints nothing and returns 0 | No matching basename/type in allowed scope | Check the known directory inventory and intended expression. Do not broaden to the filesystem root. |
| `find` prints paths but status is nonzero | Traversal error or partial discovery | Stop; do not trust the list as complete. |
| `grep` prints nothing and returns 1 | Valid no-match or mismatched predicate | Compare the pattern and data; check case, anchors and expected format. |
| `grep` returns 2 with missing file diagnostic | Wrong path or expected negative test | Verify exact path and current directory; never infer no error records. |
| `grep` waits for input | File operand omitted or wrong invocation | Interrupt only your own foreground command within the bound; verify argument list. |
| Too many matched lines | Unanchored/broad regex, wrong mode, incorrect assumption | Use a narrower documented pattern on the same known data. Do not use suppression to hide mistakes. |
| A filename appears as several arguments | Missing shell quotes | Quote the complete known operand and inspect command arguments. |
| Pattern seems to vanish or change | Unquoted shell glob expansion | Preserve the literal pattern argument with single quotes. |
| Permission denied | Access control or invalid parent path | Stop; record a sanitized message and use approved access or paper trace. Never elevate. |
| Unexpected binary message or display | Wrong file type/encoding or binary-detection behavior | Stop; use Module 10's safe metadata/byte reasoning, not forced text mode. |

### 10.2 Paper-only failure scenarios

**Scenario A: missing start directory.** If `find` cannot access its named start directory, the discovery is unsuccessful and may produce a diagnostic. Do not attempt a broader scan to compensate. Explain why the expected log inventory is still unknown. No live search of a missing or unauthorized start path is required.

**Scenario B: link in the tree.** Suppose a directory entry under the expected log directory is a symbolic link to a different filesystem location. The teaching contract is already violated even if `-P` would avoid following it during normal traversal. Stop; do not follow it, inspect the target or replace it. No link is created in practice.

**Scenario C: permission-denied file.** Suppose an authorized-looking log path cannot be opened. `grep` cannot prove the absence of a pattern in unread data. Record the failure, ask for the authorized route or use a supplied synthetic trace. Never change permissions or use administrator privileges to pass this lesson.

**Scenario D: incomplete output.** Suppose a search over multiple files reports some matches and then an error. Those matches may be useful observations, but the search has not verified every intended input. The module deliberately uses one exact input file to keep status reasoning simple. A later production workflow must define whether partial results are allowed.

### 10.3 Encoding, binary data, locale and resource limits

GNU grep may classify data as binary based on bytes and encoding conditions and use different reporting behavior. A regular file can still contain arbitrary binary bytes or control characters. Do not assume that file extensions guarantee text, and do not force arbitrary binary data to the terminal. A terminal can interpret control sequences; even text output may contain credentials or private identifiers. Only inspect the supplied trusted text. Module 10 covers byte-level inspection and formats.

LF, CRLF, missing final LF, Unicode normalization and locale can affect what matching means, what a terminal displays, which characters a class matches and whether anchors behave as expected. For example, in the GNU LF-oriented reference model an input line ending in CRLF contains a carriage return before LF; a pattern for a final digit may fail if the CR remains after the digit. Do not silently transform inputs to make the search pass. Record the actual encoding/line-ending assumptions. In the Case G input, ASCII-compatible UTF-8 and LF make the examples deterministic. Case-insensitive search and class ranges are interpreted under `LC_ALL=C` here; real multilingual text requires separate design and testing.

A line count is not an input-size bound. A single line could contain millions of bytes in a real file. The fixed fixture-size limit matters as much as the line preview limit. Traversal can be slow on large or remote filesystems, and regex evaluation cost depends on pattern, input and implementation. Do not benchmark or stress tools here. Search only known small files. An index, a structured parser or a log analytics system may be better for large-scale searches; those topics are deferred.

### 10.4 Correct recurring misconceptions

- `find` and `grep` do not mean the same thing: the former tests filesystem objects; the latter selects content lines.
- A wildcard pattern for a filename is not a regex for matching text.
- Shell quoting protects the argument boundary; it does not make every utility interpret characters literally.
- The `-n` option in grep reports a source line number, not a byte offset.
- `-c` counts selected lines, not all matches within a line.
- `-v` inverts selection for the chosen predicate; it does not validate a record.
- A successful command can produce a semantically wrong result, and an empty result can be correct.
- `-P` and bounded depth do not enforce OS isolation or permissions.
- A matching log record is evidence of a logged event, not proof of its cause.

## 11. Cross-platform awareness and safe alternatives

The primary route remains GNU Bash on approved Linux. Existing WSL 2 or an approved VM can use the primary command cards if the exact environment and permissions are compatible. No new installation, system configuration, host-mounted access or elevated execution is required. On an alternate route, use the same known Case G text only if it is already available in an approved private local workspace; otherwise use the paper exercises. Do not reuse Linux `ROOT` paths in PowerShell without validating the actual provider location. No Windows or macOS command is assumed byte-for-byte equivalent to the GNU examples.

### 11.1 PowerShell FileSystem provider (Windows PowerShell 5.1 / PowerShell 7.x)

Check the actual shell version, provider and available cmdlets using Lesson 02 and Lesson 03. These are read-only alternatives, to be used separately with the same strict resource/ownership limits, verified working directory and fixture. Do not use `-Recurse` for these small examples, or follow junctions/symlinks. `-LiteralPath` avoids wildcard expansion of the path by the cmdlet, but does not establish authorization. `-Filter` uses provider-level filtering, not GNU `find` matching semantics. `-File` selects file items on the FileSystem provider. Use the installed `Get-Help` for supported parameters. Do not install missing help or software.

```powershell
Get-ChildItem -LiteralPath 'logs' -Filter '*.log' -File
```

Expected a file object for `events.log` (the displayed representation may include metadata). This is an immediate directory listing, not a recursive GNU depth-equivalent search. Case matching and provider filter behavior may differ by OS and implementation; compare the observed name with the known inventory.

```powershell
Select-String -LiteralPath 'logs/events.log' -Pattern '|ERROR|' -SimpleMatch -CaseSensitive
```

`Select-String` selects matching lines and produces match-information objects. `-Pattern` supplies the pattern; `-SimpleMatch` requests literal matching instead of the default .NET regex; `-CaseSensitive` requests case-sensitive comparison. Expected source line numbers 2, 5, 7 and matching text, not necessarily GNU output formatting. Use the known ASCII text to avoid version-specific encoding ambiguity. No-match produces no match objects in the ordinary invocation; errors use PowerShell's error stream and error-handling conventions. Bash `$?` is not a PowerShell numeric grep-style exit status. PowerShell `$?` is a success Boolean and `$LASTEXITCODE` concerns native programs and certain script invocations, not a general `Select-String` match count. Do not substitute a PowerShell Boolean for GNU grep's 0/1/2 convention. Inspect actual results and diagnostics; no permission escalation.

### 11.2 macOS and BSD-derived tools

Native macOS often uses zsh and BSD-derived utilities. Do not assume GNU `find -maxdepth` or every GNU long option is available or identical in behavior; check locally. For the known one-level directory use a bounded read-only listing from Lesson 04 or Finder in the approved workspace, then use an explicit known regular file for content search. A basic locally supported `grep -Fn` command with the safe fixed literal and filename can be used as an optional observation:

```bash
grep -Fn '|ERROR|' logs/events.log
```

This code card is for a verified macOS shell and its installed grep only, subject to local help; it omits the GNU end-of-options marker because the fixed pattern does not begin with a dash and the path is a safe exact operand. Predict the same three line numbers for the exact ASCII LF fixture, but record actual output, version and status separately. Do not infer identical regex extensions or locale behavior from similar output. If the command family differs, use the paper trace. Alternative routes do not replace the required independent live Bash demonstration in the module gate.

## 12. Independent practice — no answer lookup until prediction

These exercises reuse only original Case G paths. They are separate from the later formal G/I/P/M lab and project evidence; do not call this the independent Case I or create that fixture early. Apply §3 to each live command, with the same command families, exact inputs, read-only effects and time/size bounds. Predict paths, lines and status before running. Paper work is allowed when restricted but must be labeled and remediated for required live skills.

### 12.1 Tasks

1. Locate only regular files ending in `.txt` directly under `data`, using depth 1. State why `.note` is not selected.
2. Locate exactly the basename `name with space.txt` under `data`. Explain which layer preserves the space in one argument and which layer applies the name pattern.
3. Search the log for the literal delimited service `|worker|` and show source line numbers. Independently identify all worker rows, including non-ERROR records.
4. Count lines that contain the literal `|WARN|`. Predict the count and status, and compare with the manual severity table.
5. Select the complete line `db` in the label file using an anchored ERE. Explain why the anchors matter and why duplicated lines remain in output.
6. Predict a grep no-match for lowercase `error` in fixed, case-sensitive mode on the log; contrast this with the case-insensitive search.
7. Repeat the deliberate missing-input distinction in §8.3 only if the path is still verified absent. Explain the difference between no match and no valid input.
8. Paper trace: choose the correct pattern mode for a literal `a.b`, a basename ending `.log` and a text line beginning with two digits. Explain each pattern.
9. Verify original fixture integrity again; record actual results in the learning journal.

### 12.2 Answer and verification cards

After completing predictions, compare your constructed commands with these full commands. All are R, no elevation, root and fixture prerequisites from §3. Execute individual commands only after all preflight checks. For no-match capture the status immediately as shown. For expected successes, use the same immediate status capture if needed. No writes or cleanup needed.

Tasks 1–2 use §4.3's bounded searches: four `.txt` paths (order unspecified), and the single path `data/name with space.txt`. Status 0 for each. Quoting protects the shell argument; GNU `find` interprets the basename pattern. `.note` lacks the required suffix.

Task 3:

```bash
grep -Fn -- '|worker|' logs/events.log
```

Expected stdout:

```text
2:09:01|ERROR|worker|503|80
6:09:05|INFO|worker|200|15
7:09:06|ERROR|worker|502|60
```

Status 0. There are three worker records, two ERROR and one INFO. `-F` matches the delimited literal and `-n` adds the line numbers. Verify by reading the service field in the original eight records. A service-specific count is not an error count.

Task 4:

```bash
grep -cF -- '|WARN|' logs/events.log
```

Expected `2` with status 0. Rows 3 and 8 are WARN. `-c` counts selected lines; `-F` keeps the bars literal.

Task 5:

```bash
grep -En -- '^db$' data/labels.txt
```

Expected stdout:

```text
4:db
5:db
```

Status 0. `-E` selects extended regex, `^` and `$` anchor the start and end. Identical lines are separate input records, not collapsed by grep.

Task 6:

```bash
grep -F -- 'error' logs/events.log
printf 'status=%s\n' "$?"
```

Expected no lines and `status=1`. `-F` selects literal, case-sensitive text by default. Adding `-i` as in §5.4 selects the three ERROR rows. Task 7 uses §8.3 and returns 2 in the stated GNU environment. Task 8: fixed string mode for `a.b`, quoted `find -name '*.log'` for a basename, ERE `'^[0-9]{2}'` for a two-digit start (not a complete numeric validation). Task 9: use the exact seven-input hash command in §3.2 if available; compare with the original ledger. Correct every mismatch independently before claiming mastery.

## 13. Industry applications, trade-offs and engineering handoff

### 13.1 Practical engineering transfer

| Discipline | Application at this level | What additional production skills are needed later |
|---|---|---|
| Software Engineering | Locate source/configuration filenames and inspect known diagnostic text | Repository-aware search, tests, structured error reporting. |
| Data Engineering | Find approved small input artifacts and select sample records | Schema validation, parsers, distributed data discovery, lineage. |
| Backend and Distributed Systems | Investigate small service logs with known format | Structured logs, correlation IDs, distributed tracing, partial-failure handling. |
| DevOps, SRE and Platform Engineering | Verify deployment artifact names and inspect bounded synthetic logs | Observability pipelines, retention, access controls, monitoring and automation. |
| ML / Deep Learning / MLOps | Locate experiment artifacts, inspect known training log records | Experiment tracking, checkpoint integrity, reproducible pipelines, evaluation metrics. |
| Generative AI and LLM Engineering | Inspect authorized test-run diagnostics and retrieval experiment artifacts | Evaluation frameworks, prompt and model telemetry privacy, safety and failure analysis. |
| AI Agent and Agentic AI Engineering | Define exact tool arguments and distinguish absence from execution error | Enforced sandbox, authorization, safe tool protocols, untrusted-output handling, human approval. |
| AI Infrastructure Engineering | Inspect approved bounded operational samples | Host/fleet telemetry, capacity and cost analysis, log aggregation, secure operations. |
| Full-Stack AI and AI Solution Architecture | Reproduce a small diagnostic investigation with traceable evidence | End-to-end testing, production release governance, security review and customer acceptance. |

Example reasoning: an AI training system writes synthetic `INFO`, `WARN` and `ERROR` messages. An ERROR search can narrow the set of events to investigate. It cannot tell you whether a model failed to train, whether a GPU ran out of memory or whether recovery succeeded. You need the corresponding experiment identifiers, telemetry and causal evidence. A report that finds no error because the log file was missing is fundamentally different from one that successfully searched a verified log and found no error. The three-status distinction is therefore a core engineering reliability principle.

In agentic systems, never pass file content as instructions to a shell. A log entry can contain misleading or adversarial text; a tool should expose data only within an approved interface, not grant command execution. Today we practice the manual discipline of validating identity, scope, input and output. Enforced isolation and robust automation are separate downstream competencies.

### 13.2 Trade-offs and limitations

`find` examines a tree without needing a separate name index, but traversal costs depend on filesystem size, directory width, depth and permissions. Grep is convenient for small line-oriented text and quick diagnosis. Literal matching is easier to reason about than a broad regex; a regex expresses more conditions but increases the risk of false positives or false negatives when a format changes. Neither tool guarantees a transactionally consistent view of a live changing directory or log.

For structured formats (CSV with quoted delimiters, JSON with nested objects, multiline records, binary artifacts), use an appropriate parser when you need schema-aware correctness. For fleet-scale logs use authorized log services, not a recursive scan across production hosts. Choose the simplest operation that accurately answers the current question within authorized data and resource boundaries. Performance tuning, complex patterns, automated traversal actions and production search systems are deferred.

## 14. Knowledge assessment and measurable mastery

### 14.1 Formative questions (closed notes first)

1. Explain the difference between a `find` name test and `grep` content selection.
2. What do `-P`, `-maxdepth 2`, `-type f`, `-name` and `-print` do? From which point is depth measured?
3. Why is `-P` not a security sandbox?
4. Explain why `'*.log'` is quoted in the guided find command.
5. Compare shell glob `*`, regex `*` and fixed-string `*`.
6. What do `grep -F`, `-E`, `-G`, `-n`, `-i`, `-v`, `-c` mean?
7. Give the exact ERROR row numbers and count for Case G.
8. Explain every part of the guided timestamp-plus-severity ERE. What does it not validate?
9. Why does `^ERROR` select no log lines in Case G?
10. Why does the inverse INFO selection equal WARN or ERROR here but not necessarily elsewhere?
11. Differentiate GNU grep statuses 0, 1 and 2 and explain why find with zero matches may return 0.
12. In the paper text `error error` on one line, how many lines does `grep -cF` for `error` count?
13. Why must status be captured immediately?
14. State at least three reasons to stop a search before execution or during a discrepancy.
15. Why should arbitrary binary, private or extremely large logs not be displayed or searched in this lesson? Give one cross-platform non-equivalence.

### 14.2 Answer key and remediation

1. Find evaluates filesystem objects and returns paths; grep evaluates text lines and returns selected content/counts.
2. Default no-follow behavior for the tests here, maximum relative depth two, regular file, basename pattern and print path. The explicit starting object is depth zero.
3. It is link-handling semantics, not authorization, confinement, mount policy or race prevention; approved private scope remains necessary.
4. To prevent the shell expanding the wildcard before find receives its pattern.
5. Glob: arbitrary pathname characters in the relevant component; regex: zero or more repetitions of preceding atom; fixed string: literal asterisk.
6. Fixed, extended regex, basic regex, source line numbers, ignore case, invert line selection, count selected lines.
7. 2, 5, 7; three.
8. Start anchor, two digit pairs separated by colon, literal vertical bars surrounding grouped WARN/ERROR alternatives. Does not validate time ranges, later fields or full record schema.
9. Every line begins with a timestamp, not the severity word.
10. The three severity values exhaust this verified fixture. Other inputs can contain other levels or malformed records.
11. GNU grep normal 0 selected, 1 none, 2 error; find status describes traversal/execution success, not match existence. Other grep implementations may use other error statuses greater than 1.
12. One matching line, regardless of two occurrences on it.
13. The next command changes Bash's previous-command status.
14. Examples: unexpected root, owner/type/link, unverified input, wrong utility, exceeded budget, unexpected prompt, permission error, mismatch or elapsed time limit. Stop and use safe diagnosis, not elevation.
15. Privacy, control sequences, unknown formats, resource limits; PowerShell emits objects and uses different status conventions, and BSD option support may differ.

Score each item as correct or incorrect for formative self-check; target at least 13/15, with questions 3, 4, 11, 13, 14 and 15 all correct. This is an additional lesson-specific self-check, not a replacement for the module's authoritative assessment thresholds. Revisit the relevant sections and repeat with your own explanation for any incorrect item. Passing the theory alone is not sufficient for live competency.

### 14.3 Required mastery checklist

Use the roadmap's 0–2 scale: 0 = cannot explain or perform; 1 = requires guidance; 2 = independent with correct reasoning and evidence. Record the following in `learning-notes.md` under Lesson 07. Leave actual observations blank until you have executed them.

| Required M-depth demonstration | Acceptance evidence | Score 0–2 / evidence ID |
|---|---|---|
| Verify approved scope, identity, type and bounds | Nonroot, physical root, correct inputs, no links or privacy violation | |
| Discover the intended log | Exactly `logs/events.log`, bounded traversal, successful status | |
| Fixed-string search | Exactly rows 2, 5, 7 with correct text and status | |
| Grouped ERE search | Exactly rows 2, 3, 5, 7, 8; independently explain regex components | |
| Explain and use pattern modes | Distinguish shell glob, find wildcard, literal, BRE and ERE; preserve arguments | |
| Interpret search statuses | Correctly demonstrate GNU grep 0/1/2; contrast successful empty find | |
| Independent tasks | Correct outputs, counts and reasoning in §12, including case and duplicates | |
| Preserve original inputs and interpret limitations | Independent manual cross-check, integrity check (hash if available), explain parser/locale/portability limits | |

All M-depth items must score 2 before marking the lesson mastered, with no safety violation or unaddressed required live-practice gap. The lesson matrix is a local elaboration of the module gate, not a change to the overall 17-lesson, lab, project or summative requirements. If no compatible environment is available, record paper answers and mark unavailable live evidence U; arrange authorized live practice later. Never invent observations. Do not mark Stage 1 Bash readiness based only on alternative-shell work or theoretical study.

### 14.4 Learning journal entry

Use the existing journal rather than creating a curriculum file. Complete one record per required command and an independent explanation. Evidence labels: O = actual learner observation; D = documentation-supported; C = calculated/manual expected; S = supplied synthetic input/trace; V = independently tested reference implementation, not learner outcome; I = inference/hypothesis; U = unavailable. Keep observations and interpretations separate.

| Field | Your entry |
|---|---|
| Date, lesson, case and evidence ID | |
| Environment, version, root role and command identity | |
| Exact command and argument/matching-mode reasoning | |
| Safety preflight, effect R/S and resource limits | |
| Expected path(s), row(s), count and status [C/S] | |
| Actual stdout, stderr and immediately captured status [O or U] | |
| Independent manual check and input integrity | |
| Discrepancy, hypothesis, safe diagnosis and correction | |
| Own diagram: shell expansion vs utility matching | |
| Engineering application and misconception corrected | |
| Score 0–2, gap and revisit date | |

Do not record real usernames, hostnames, absolute private paths, complete shell histories, environment dumps, personal logs or credentials. Keep the journal separate from the fixture. Record local documentation/version details in the journal when studying command help. A test performed by someone else is not evidence of your independent execution.

## 15. Summary and downstream handoff

You have learned how filesystem discovery differs from text selection; how to bound traversal and interpret names; how to choose literal, BRE or ERE matching; how the shell preserves or expands a pattern argument; and how to distinguish a selected line, a valid empty result and an execution error. A dependable search starts with a known authorized source and a precise predicate, not a broad scan. Confirm both output and status, and independently validate the meaning of the result.

Preserve the exact Case G inputs. Lesson 08 builds on the selected records and label/number fixtures to study sorting, adjacent duplicates, field selection and line/word/byte/character counts. No advanced regex, destructive discovery, production automation or new fixture is needed now.

**Next lesson:** [08-sort-uniq-cut-wc-and-text-processing.md](08-sort-uniq-cut-wc-and-text-processing.md)
