# 11 — Shell Quoting, Globbing and Escaping

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](10-pipes-and-input-output-redirection.md) · [Next lesson](12-environment-variables-path-and-command-resolution.md)

> **Safety boundary:** Use only the approved, private, ordinary-user Case G workspace prepared in Lesson 03. All executable examples in this lesson are read-only inspections or session-local demonstrations. No file creation, deletion, permission changes, network operations, installation, arbitrary command substitution or execution of unknown strings is required. Never transfer an unquoted argument or wildcard preview into a file-modification command. Stop on unexpected paths, options, links, command identities, outputs or statuses. Paper-only examples are not instructions to execute.

## 1. Introduction, prerequisites and learning objectives

### 1.1 The problem this lesson solves

Imagine that a file is named `name with space.txt`. To a human, the name describes one file. To a shell, three unquoted words typed with spaces between them can represent three different arguments. The shell must distinguish the text that describes a path from the syntax that tells it what to do. A single pair of quotation marks can determine whether a program receives one filename or several separate operands.

Another common example is `data/*.txt`. The star may represent many filenames, a literal character, or part of a pattern that another program interprets. Which meaning applies depends on who interprets the expression and how it is quoted. If you understand the transformations before command execution, you can predict the actual arguments instead of trusting the visual appearance of a command line.

**Quoting** protects text from selected shell interpretations. **Escaping** protects an individual special character in an appropriate context. **Globbing** (pathname expansion) selects filesystem names using patterns. **Expansion** is the shell's transformation of eligible source words into values or other words. These mechanisms are fundamental to safe software builds, data processing, test execution, model training and automation.

### 1.2 Prerequisites

Recall Module 02 (character encoding, bytes and whitespace), Module 08 (process arguments and execution), Module 10 (paths and filesystem objects); Lessons 01–03 (shell, environment and safety), 04–05 (path and mutation safety), 06–08 (file inspection, patterns and text processing), 09–10 (streams, statuses, pipelines and redirection).

Before practical work, answer closed notes:

1. Why is Bash not the Linux kernel?
2. What is the difference between a command name, option and operand?
3. Why does a relative path depend on the current directory?
4. What does `grep -F` do that `grep -E` does not?
5. In `cut -d '|' -f 2`, which component interprets the vertical bar as a delimiter?
6. Why does `pwd -P` matter before a file operation?

Answers: Bash is an interpreter operating in user space; command name selects the implementation, options configure it, operands identify inputs/objects; the directory provides the starting point; fixed-string versus extended regex interpretation; `cut` receives a literal bar as a delimiter because the shell sees it quoted; physical path helps verify the intended location, although it is not a complete security guarantee. Resolve all six before live practice.

### 1.3 Outcomes and depth

| Depth | Outcome |
|---|---|
| M | Explain parsing, operators, argument boundaries and quote removal. |
| M | Predict single-quoted, double-quoted, unquoted and escaped word behavior. |
| M | Use a safe argument inspector to predict and verify all eight required Case G observations. |
| M | Explain glob `*`, `?`, bracket patterns, leading dots, matching order and default unmatched behavior. |
| M | Distinguish shell globbing, GNU find basename matching and grep fixed/regex matching. |
| M | Predict variable expansion, default whitespace splitting and subsequent pathname expansion. |
| M | Explain why quoting is essential but insufficient for authorization and safe mutation; keep all live tasks non-mutating. |
| A | Explain tilde, brace, arithmetic and command substitution at introductory depth; recognize configuration and shell differences. |
| A | Compare PowerShell string handling and Zsh unmatched-pattern behavior with the selected Bash profile. |
| D | Defer shell parser implementation, complex parameter expressions, arrays, extended globbing, process substitution, evaluation of generated code and production injection-prevention design. |

M = independently master; A = awareness/explain; D = defer implementation. Environment inheritance and executable search are developed in Lesson 12, and script reading in Lesson 17. This lesson does not require writing a script or completing the dedicated Linux stage.

## 2. Execution environment, fixtures and operational safety

### 2.1 Selected environment

Use GNU Bash 5.x on an already available, authorized Linux environment with GNU utilities. The module reference profile is Debian GNU/Linux 13, Bash 5.2.37, GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0 and procps-ng 4.0.4. These are reference assumptions, not installation or upgrade instructions. Native Linux, an existing WSL 2 Linux distribution on its approved Linux filesystem, and an approved Linux VM are supported routes. PowerShell and macOS alternatives are documentation/paper alternatives unless independently demonstrated. Do not alter host settings, install packages, or access host-mounted/shared/synced/network filesystems to complete this lesson.

The ordinary simple-command examples assume:

- `LC_ALL=C` and ASCII sample filenames, ordinary case-sensitive Bash globbing with `dotglob`, `nullglob`, `failglob` and `nocaseglob` off; globbing itself enabled (no `noglob`/`set -f`).
- Default IFS whitespace (space, tab, newline); no nonempty `GLOBIGNORE` filtering the fixture; no aliases/functions overriding the intended commands; ordinary interactive Bash mode. Check rather than assume custom startup settings.
- `noclobber` on, `pipefail` off per Lesson 03. No output redirection into files in this lesson. Do not use a shell with unexpected `errexit`/`nounset` behavior for error demonstrations; use paper alternatives instead of changing an important session.
- All inputs are trusted, small, ordinary files, ASCII-compatible UTF-8 with LF and final LF. No symlinks, dangling links, junctions, devices, untrusted control characters or personal filenames. All live patterns are constrained to the known `data/` directory. No recursive globbing.

### 2.2 Authoritative Case G fixture

Use the existing root recorded as `$ROOT` in Lesson 03. `ROOT` in diagrams is a redacted role, not a path to type. Lesson 10 may have generated known files in `out/`; they are not inputs here and must not be removed or overwritten.

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/events.log
├── out/             (prior authorized lesson outputs may exist)
├── scratch/         (prior authorized disposable contents may exist)
└── scripts/report.sh
```

Expected `data/` inventory (only the five supplied regular files):

| Name | Bytes | Input content or purpose |
|---|---:|---|
| `.note` | 14 | `hidden sample` and LF |
| `labels.txt` | 21 | Five service labels, one per LF-terminated line |
| `name with space.txt` | 12 | `sample name` and LF |
| `note.txt` | 7 | `case G` and LF |
| `numbers.txt` | 9 | `2`, `10`, `2`, `1`, each followed by LF |

The log contains eight records; `scripts/report.sh` is an inert text fixture, not an executable to run now. If any input differs, stop and use the exact Case G setup in Lesson 03 in a fresh approved root. Do not rename files to force a match. The lab I, project P and mastery M cases are reserved for later independent work.

### 2.3 Preflight and command-card conventions

Before executing any command, use the Lesson 03 checklist. In particular verify the ordinary user, exact physical root, owner and type of `data/`, known five filenames, no unexpected links or extra entries, actual implementation and shell settings. Confirm at least 100 MiB (102400 KiB) available before any separate fixture preparation. Budgets remain at most 64 files, 16 KiB per file, 2 MiB logical workspace data, search depth at most 3, at most 20 lines per preview, 10-second foreground observation, 30-second pager and bounded job limits from Lesson 03. No resource-intensive tasks. This lesson creates zero output files and no background jobs. Run commands individually; stop at the first unexpected result. A sandbox folder is not OS isolation.

If returning to an existing approved teaching session, do not guess `$ROOT` if missing. Recover the verified case through Lesson 03, not by trying random paths. The following inspections assume `$ROOT` is already known and verified, and that current directory is the root. Do not print private path/identity details into the evidence journal. Check locally and redact.

```bash
id -u
pwd -P
ls -ld -- . data
ls -la -- data
type -a printf
command -v find
command -v grep
```

These are R (read-only observations); `type` and `command -v` are Bash inspection builtins. Expected: effective UID is not 0, physical cwd matches recorded root, both directories are owned and ordinary directories, five files exactly match the fixture, no links, `printf` resolves to trusted Bash builtin, and GNU `find` and `grep` resolve to trusted installed implementations. Exact path, UID, time, permission display and owner names are machine-dependent. `ls -la` also lists `.` and `..` and may show a `total` line; these are not additional regular files. `-l` long listing, `-a` hidden entries, `-d` lists directory itself, `--` ends GNU utility option parsing. Status 0 is expected for each successful inspection; stop on nonzero or conflicting identity. Do not use `sudo` to resolve a failure.

Inspect shell options locally using `set -o` and `shopt -p dotglob nullglob failglob nocaseglob`. The latter may return nonzero when options are disabled; its printed settings, not an assumed status 0, establish the state. Review only relevant options without sharing your environment. The following harmless conditional tests provide a compact check without exposing actual IFS or GLOBIGNORE values.

```bash
[[ $IFS == $' \t\n' ]]
printf 'default IFS test=%s\n' "$?"
[[ -z ${GLOBIGNORE-} ]]
printf 'no glob filter test=%s\n' "$?"
```

Expected two lines with `=0` under the selected profile. `[[ ... ]]` is a Bash conditional expression (awareness only), `==` compares with the quoted expected value, `$' \t\n'` is Bash ANSI-C quoting for space, tab and LF, `-z` tests empty string, `${GLOBIGNORE-}` supplies an empty value when unset. These tests do not set the variables. Do not paste them in a shell with unknown settings. Stop if the state differs; use the paper trace or re-establish the approved nested teaching shell under Lesson 03, rather than modifying a login profile. If IFS is unset, Bash uses default splitting behavior, but the first check is deliberately for the explicit default value in this reference profile.

All Bash command blocks below use the same environment and working directory. R = non-mutating inspection, S = session-local state, W = named workspace write, P = bounded owned process action. This lesson requires only R/S; read access can affect cache/access metadata. Commands expect status 0 unless explicitly stated. The displayed outputs are expected fixture results [C/S], not your observations [O]. Record each immediate status separately when needed; do not execute prompt symbols. If a command is unavailable, use local help or supplied paper result; do not install it.

## 3. How the shell turns input into arguments

### 3.1 Words, operators and argument boundaries

A shell first reads source text. Unquoted spaces, tabs and newlines can separate words; unquoted operators such as a pipe or redirection have grammatical meaning. Quoting can keep a space within a word or prevent a special character from acting as an operator. The shell identifies assignments, command names, ordinary words and redirections according to context. It then transforms eligible words before invoking the selected command.

For example, compare the following three **paper traces** (do not use arbitrary paths in actual file operations):

| Source text | Intended words after shell interpretation | Meaning |
|---|---|---|
| `cat data/name with space.txt` | `cat`, `data/name`, `with`, `space.txt` | Three filename operands, not the intended single file. |
| `cat 'data/name with space.txt'` | `cat`, `data/name with space.txt` | One filename operand. |
| `cat data/name\ with\ space.txt` | `cat`, `data/name with space.txt` | Escaped spaces join the path into one word. |

The surrounding quotes in the second example are shell syntax; they are not characters stored in the resulting filename. A program receives a sequence of arguments, not necessarily the original source line. For an external Unix-like executable, the argument vector conventionally includes its invocation name at index 0 followed by arguments. A shell builtin receives arguments internally without necessarily creating a separate process. This model does not require programming knowledge.

### 3.2 Operators versus literal text

In Lesson 10, the shell interprets an unquoted vertical bar as a pipe operator. In `cut -d '|' -f 2 -- logs/events.log`, the bar is quoted and becomes a one-character delimiter argument for `cut`. The operator and the delimiter look alike in text but have different roles. Similarly, quoted `>` is a literal character rather than a redirection operator in a simple argument position.

```text
Source: cut -d '|' -f 2 -- logs/events.log
                       shell parses words
                             |
                             v
Command: cut
Arguments: [-d] [|] [-f] [2] [--] [logs/events.log]
                             |
                             v
cut interprets its own options and the delimiter
```

Square brackets in the diagram mark argument boundaries; they are not part of the argument or executable syntax. The shell does not decide the meaning of the `-d` option: the selected utility does. Similarly, the shell does not interpret a quoted regular expression according to grep's regex rules. Those are a later layer of interpretation.

### 3.3 Expansion ordering: simplified Bash ordinary-word model

```text
Typed source text
      |
      v
Recognize grammar: words, quotes, operators, assignments
(alias/history handling can occur in applicable contexts)
      |
      v
Brace expansion (eligible unquoted source syntax)
      |
      v
Tilde / parameter and variable / arithmetic / command substitution
(applicable expansions in left-to-right order; process substitution
 is outside this lesson)
      |
      v
Word splitting of eligible unquoted expansion results
      |
      v
Pathname expansion of eligible unquoted patterns
      |
      v
Quote removal of syntactic quote/escape characters
      |
      v
Command resolution and invocation with resulting arguments
```

This is an educational model of a normal simple command. Assignment words, redirection operands, conditional expressions, special parameters and other grammar contexts have distinct rules; do not apply this sequence mechanically to all Bash syntax. The shell already recognizes quote context while parsing; it does not wait until quote removal to decide which expansions are protected. Quote removal strips syntax from the original word, not arbitrary quote characters that appear later in a variable's value. In interactive Bash, history expansion can take place before normal parsing, and `!` needs care even inside double quotes when that feature is enabled. This lesson avoids it in live commands.

Order matters. For example, splitting happens before pathname expansion. When a wildcard expands to a filename containing spaces, that filename is a single resulting argument; the shell does not split that result again simply because it contains spaces. Conversely, an unquoted variable containing spaces can split into several words before globbing. A literal semicolon arising from ordinary parameter expansion is not re-parsed into a command separator. Explicit evaluation of generated text would change the risk and is out of scope.

## 4. Quoting and escaping

### 4.1 Single quotes

Single quotes preserve the enclosed text literally, including `$`, `*`, spaces and backslashes. They do not permit an embedded single quote directly. For example, `'$label'` supplies six characters (dollar sign and five letters), not the value of the variable. `'data/*.txt'` supplies the literal pattern text; Bash does not expand it as a filename pattern. This is valuable when passing a pattern to `find` or `grep` for that utility to interpret.

### 4.2 Double quotes

Double quotes usually keep the result as one argument, while allowing variable expansion, command substitution and arithmetic expansion. Backslash has special behavior only before selected characters (`$`, backtick, `"`, backslash, newline) within double quotes; other backslashes are retained. History expansion, when enabled in interactive Bash, introduces another exception involving `!`. Do not assume double quotes disable all interpretation.

A common safe form is `"$label"`, which expands the variable but keeps an ordinary scalar value containing spaces or glob characters as one argument. Special parameters and array expansions such as `"$@"` have distinct behavior and are deferred.

### 4.3 Escape character and combined quoting

Outside quotes, an unquoted backslash protects the following character, except a backslash immediately followed by newline is a line continuation (both removed). The backslash is syntax, not part of the escaped result. Inside single quotes it is literal. Inside double quotes its effects are restricted as above.

| Source word | Interpretation under reference Bash |
|---|---|
| `a\ b` | One argument `a b` |
| `'a\ b'` | One argument containing `a`, backslash, space, `b` |
| `"a\ b"` | Backslash before space remains; one argument |
| `"\$label"` | Literal `$label` |
| `"a\"b"` | Literal `a"b` in one argument |
| `'a'"b"` | Adjacent quoted fragments concatenate to `ab` |
| `'it'\''s'` | One argument `it's`: close single quote, escape an apostrophe, reopen single quote |

Use straight ASCII quotation marks, not typographic curly quotes. A pasted smart quote may appear decorative but be interpreted as ordinary text in Bash. Never repair uncertain code by adding random escapes; predict the resulting argument instead.

### 4.4 A harmless argument inspector

Use the Bash builtin `printf` with a fixed format and data operands, rather than executing data as commands. `<` and `>` are literal characters inside the quoted format. `%s` prints one string, and `\n` produces an LF. The format is repeated to consume additional string operands. It does not inspect filenames or prove that any operand exists. A text with embedded LF could make output visually ambiguous, so restrict it to the trusted ASCII examples. Do not use variable data as the format string.

```bash
printf '<%s>\n' 'two words' 'second'
printf '<%s>\n' 'literal * $ | >'
printf '<%s>\n' 'it'\''s'
printf '<%s>\n' "a\"b"
printf '<%s>\n' "a\ b"
```

Expected output, in sequence:

```text
<two words>
<second>
<literal * $ | >>
<it's>
<a"b>
<a\ b>
```

The doubled closing `>` in the second result is the literal data bar/greater-than expression followed by the format's closing `>`, not redirection. Each command is R, has no input file, and normally returns 0. The inspector cannot reveal argument count merely by line count when values contain newlines or when no value is supplied; Bash `printf` substitutes an empty string for a missing `%s` operand. Section 7 uses a separate count to address this edge case.

## 5. Variables and argument construction

### 5.1 Assign and expand a sample variable

A variable is a name associated with a value. In Bash, `label='name with space.txt'` assigns the string to a shell variable. No spaces are allowed around `=` in this assignment syntax. It does not rename a file or create an environment variable automatically. Export and child inheritance are Lesson 12 topics. Here `label` is a disposable non-sensitive teaching variable in the dedicated shell; if that name is already in meaningful use, do not overwrite it in that session. Prepare a fresh approved teaching shell or use the paper trace.

```bash
label='name with space.txt'
printf '<%s>\n' "$label"
printf '<%s>\n' $label
printf '<%s>\n' '$label'
printf '<%s>\n' "${label}"
```

Expected:

```text
<name with space.txt>
<name>
<with>
<space.txt>
<$label>
<name with space.txt>
```

The assignment is S and the previews are R. No filename access occurs. Capture status if required; all are expected 0 in the reference state. The unquoted expansion is intentional only in the harmless inspector. Do not copy it to a command that accesses or modifies files. `${label}` delimits the variable name; `"${label}"` protects the result, just as `"$label"` does in this context.

```text
Source word          Expansion result         Resulting data arguments
"$label"             name with space.txt      [name with space.txt]
$label               name with space.txt      [name] [with] [space.txt]
'$label'             no variable expansion    [$label]
```

### 5.2 Word splitting and IFS

IFS (Internal Field Separator) is a Bash variable that influences splitting of eligible unquoted expansion results. With default whitespace, the spaces in the example separate the expansion into three arguments. Literal source whitespace is handled at parsing, not by the same expansion-result splitting step. Quoted ordinary scalar expansions avoid this step. If IFS or shell mode differs, predictions can differ.

An empty quoted scalar produces an empty argument; an unquoted empty scalar expansion can disappear. Do not confuse an empty argument with a missing one. Observe the difference with a harmless subshell that uses temporary positional parameters (explained in Section 7). Do not change IFS or use empty values in mutating commands.

### 5.3 Why braces matter

With `label='name with space.txt'`, `"${label}_copy"` combines the variable's value with `_copy` as one word. In `"$label_copy"`, Bash attempts to expand the different name `label_copy`. Do not rely on whether that second variable exists; this is a paper-only contrast. Braces identify the name boundary; they do not by themselves prevent splitting or globbing. Quote the entire intended word.

```bash
printf '<%s>\n' "${label}_copy"
```

Expected `<name with space.txt_copy>` and status 0. This does not create a copy. A file operation needs an independently checked destination as well.

### 5.4 Introductory tilde, brace, arithmetic and command substitution

| Source form (paper trace unless explicitly permitted below) | Meaning in ordinary Bash context |
|---|---|
| `~` | At eligible unquoted word start, expands to home (typically `HOME`); do not disclose the real path. |
| `'~'` or `"~"` | Literal tilde; no tilde expansion in this word. |
| `"$HOME"` | Variable expansion protected as one scalar value; distinct from quoted tilde. |
| `file{A,B}.txt` | Brace expansion forms `fileA.txt` and `fileB.txt` whether or not those files exist; Bash extension, not a glob search. |
| `$((2 + 3))` | Arithmetic expansion evaluates the expression to `5`. Complex expressions deferred. |
| `$(printf '%s' sample)` | Runs the supplied builtin and substitutes its stdout (`sample`), not its exit status. |

Tilde results in eligible Bash contexts are treated as quoted for splitting/globbing purposes. Do not navigate outside the root to demonstrate it. Brace and arithmetic examples are awareness, not additional required command practice. A quoted command substitution normally preserves its resulting argument boundary; trailing LF characters in `$(...)` output are removed. Command substitution actually executes commands, so it is not a harmless string wrapper for unknown text. Only the supplied benign example is permitted here:

```bash
printf '%s\n' "$(printf '%s' sample)"
```

Expected `sample` and status 0 for the outer `printf`. The inner `printf` emits a string without LF, the substitution yields the string, the outer format adds LF. An outer command's success does not generally prove the inner command's success; advanced error handling is deferred. No external process, file or network access is requested by this example (Bash may use a subshell execution environment for the substitution). Do not insert external input into command substitution source text.

## 6. Globbing and matching systems

### 6.1 What pathname expansion does

A glob is a pattern used to form matching pathnames. In the selected Bash profile an eligible unquoted word containing pattern characters is matched against filesystem names after word splitting. The result can be zero, one or many existing names (subject to unmatched-pattern policy). It is not a search through file contents. A slash separates pathname components; `*` in an ordinary component does not recursively traverse across slashes. Do not use `**`, recursive patterns or broad searches here.

| Pattern form | Meaning in a pathname component | Case G example |
|---|---|---|
| `*` | Zero or more characters | `data/*.txt` selects four visible `.txt` names. |
| `?` | Exactly one character (ASCII fixture) | `data/n?te.txt` selects `data/note.txt`. |
| `[abc]` | Exactly one character from the set | `data/n[ou]*.txt` selects `data/note.txt`, `data/numbers.txt`. |
| `[0-9]` | Character range, locale-dependent | Paper example: `part[0-9].txt` matches `part3.txt`, not `part33.txt`. |
| `\*` or `'*'` | Protected literal star | `data/\*.txt` supplies the literal `data/*.txt` argument. |

Case sensitivity, range matching, locale and ordering depend on environment. The examples deliberately use C locale, ASCII and small fixed names; do not promise the same ordering on every shell version or configuration. Matching a name does not establish its ownership, type, safety or content. A pathname can refer to a link or directory as well as a regular file.

### 6.2 Matching inventory and spaces

```text
Pattern: data/*.txt
Directory: data/
Candidates (ordinary Bash, dotglob off):
  labels.txt            suffix matches
  name with space.txt   suffix matches (one pathname)
  note.txt              suffix matches
  numbers.txt           suffix matches
  .note                 excluded by leading-dot rule; also no .txt suffix

Expansion (C order):
[data/labels.txt] [data/name with space.txt] [data/note.txt] [data/numbers.txt]
```

The four names are four arguments, not six. The middle pathname contains spaces, but it is created by pathname expansion after word splitting. No additional splitting step follows. Quoting the entire pattern changes the result to exactly one literal argument; it does not return an automatically quoted list of matches.

### 6.3 Hidden names

With `dotglob` off, a wildcard at the start of a pathname component does not normally match a leading dot unless the pattern explicitly matches it. Therefore `data/*` selects the four visible files, while `data/.note` names the hidden file explicitly. Hidden is a naming convention, not a security control. Bash settings may change eligible dot names, and different shells and utilities differ. Do not rely on hidden status for access control.

```bash
printf '<%s>\n' data/*
printf '<%s>\n' data/.note
printf '<%s>\n' data/n[ou]*.txt
```

Expected:

```text
<data/labels.txt>
<data/name with space.txt>
<data/note.txt>
<data/numbers.txt>
<data/.note>
<data/note.txt>
<data/numbers.txt>
```

Each command is R, bounded to the known five-entry directory, status 0 expected. Do not execute if the inventory differs. These previews are not a deletion or copying workflow.

### 6.4 What happens when a glob has no matches?

The selected Bash settings retain an unmatched pattern as one literal word. Other settings change that outcome. The pathname `data/NO_MATCH_11*.log` deliberately matches none of the five Case G filenames.

| Shell/configuration | Effect of unmatched `data/NO_MATCH_11*.log` |
|---|---|
| Bash default here | Word stays literally `data/NO_MATCH_11*.log`; one operand. |
| Bash `nullglob` on, `failglob` off | Word is removed; zero operands from that word. |
| Bash `failglob` on | Expansion error; intended command does not execute. |
| Zsh ordinary default with `NOMATCH` | Unmatched filename generation generally raises an error; configuration can change this. |
| Quoted pattern | One literal word; no pathname expansion is attempted. |

These are shell behaviors, not `grep` no-match statuses. A literal unmatched argument can still cause an external program to fail if it expects a file. A removed word can lead to a missing-operand situation, or a program reading stdin rather than files. An expansion error occurs before the intended command runs. Do not use the error cases with a mutating or unbounded command. The required live case is the reference default. `nullglob` and `failglob` are compared through paper traces; a bounded count-only `nullglob` demonstration follows in Section 7. The learner need not enable `failglob` in the live session.

### 6.5 Three distinct matching systems

| Mechanism | Interpreter | Input domain | Example |
|---|---|---|---|
| Shell pathname expansion | Bash | Filesystem pathnames | `data/*.txt` becomes four arguments. |
| `find -name` | GNU find | Basename of each visited object | `-name '*.txt'` receives the pattern intact and tests visited names. |
| Fixed-string search | GNU grep `-F` | Text lines | `'-'` and metacharacters can be literal data in the pattern; options still require correct boundaries. |
| Regular-expression search | GNU grep `-E` | Text lines | `^(api\|db)$` (alternation, see executable example below): select exactly `api` or `db`. |

The last pattern is written in executable code below, avoiding confusion with Markdown table separators. A regex `.` matches a character (with applicable exceptions such as line terminators); regex `*` repeats the preceding expression, whereas shell glob `*` directly matches a sequence of filename characters. `grep -E 'x.*y'` looks for `x` then zero or more characters then `y`, not a filename search. A quoted regex is still interpreted by grep; quoting merely stops the shell from treating its metacharacters as shell syntax. GNU find basename patterns can match leading dots through wildcards, unlike Bash's default pathname expansion. This difference is deliberate and demonstrated with the known fixture.

```bash
find -P data -maxdepth 1 -type f -name '*' -print
```

Expected set (traversal order not promised): `data/.note`, `data/labels.txt`, `data/name with space.txt`, `data/note.txt`, `data/numbers.txt`. Status 0 expected. `-P` precedes the start directory and does not follow symlinks; `-maxdepth 1` bounds traversal; `-type f` selects regular files; `-name '*'` is a literal pattern passed to find; `-print` prints pathnames. Do not use a broader starting path, destructive action or untrusted directory. Compare the set with the fixture and distinguish it from `printf '<%s>\n' data/*`.

```bash
find -P data -maxdepth 1 -type f -name '*.txt' -print
grep -En -- '^(api|db)$' data/labels.txt
grep -Fn -- 'api' data/labels.txt
```

Expected four `.txt` paths in unspecified find order; regex-selected lines and fixed-string results respectively:

```text
1:api
3:api
4:db
5:db
```

```text
1:api
3:api
```

Both grep examples return 0 in the fixture. `-E` selects extended regex, `-F` fixed strings, `-n` adds line numbers, `--` ends options. Regex `^` anchors start, `$` anchors end, parentheses group alternatives separated by `|`. The single quotes protect the pattern from shell expansion; the regex engine still interprets the operators. Neither command performs mutation. Find can return 0 with zero paths; grep 1 means no selected lines and 2 ordinary error in the tested GNU implementation. Refer to Lesson 07 for exact search semantics.

## 7. Guided practical exercise — argument predictions

### 7.1 Exact required sequence

**Task:** Independently predict every argument group before execution, then compare each with the expected result. Start at the verified Case G root, after the preflight in Section 2. Work in the dedicated shell, one line at a time. The assignment is S; each preview is R. Do not add commands that mutate files. Use fixed `printf` format only. Record output and status (expected 0) before moving on; if observing status explicitly, use `printf 'rc=%s\n' "$?"` immediately after the command. Status-printing is itself another command.

```bash
label='name with space.txt'
printf '<%s>\n' "$label"
printf '<%s>\n' $label
printf '<%s>\n' '$label'
printf '<%s>\n' data/name\ with\ space.txt
printf '<%s>\n' data/*.txt
printf '<%s>\n' 'data/*.txt'
printf '<%s>\n' data/NO_MATCH_11*.log
printf '<%s>\n' data/n?te.txt
```

Predict the following table before revealing the answer in Section 7.2. Count data arguments only (exclude the command name and fixed format argument).

| Step | What to predict | Your predicted argument count | Your observed evidence ID |
|---|---|---|---|
| G11-1 | Double-quoted variable | | |
| G11-2 | Unquoted variable | | |
| G11-3 | Single-quoted variable syntax | | |
| G11-4 | Escaped spaces in literal pathname | | |
| G11-5 | Unquoted glob | | |
| G11-6 | Quoted glob | | |
| G11-7 | Default unmatched glob | | |
| G11-8 | Single-character wildcard | | |

### 7.2 Answer card (expected fixture results)

```text
G11-1:
<name with space.txt>
G11-2:
<name>
<with>
<space.txt>
G11-3:
<$label>
G11-4:
<data/name with space.txt>
G11-5:
<data/labels.txt>
<data/name with space.txt>
<data/note.txt>
<data/numbers.txt>
G11-6:
<data/*.txt>
G11-7:
<data/NO_MATCH_11*.log>
G11-8:
<data/note.txt>
```

The labels `G11-1:` etc. are annotations, not stdout. Expected counts are 1, 3, 1, 1, 4, 1, 1, 1 (total 13 data arguments across the eight independent commands). Each complete command also receives the single fixed format operand. The assignment does not print anything. The shell removes syntax quotes and escapes from the original source words but retains the literal dollar in G11-3. The quoted glob and default unmatched glob print a literal star for different reasons: protection from matching versus no match under the selected settings.

### 7.3 Count independently: zero arguments versus one empty argument

A `printf` line alone is not a reliable argument count when no data arguments exist. For example, `printf '<%s>\n'` prints `<>` even with no value operand. The Bash builtin fills the missing `%s` with an empty string. To distinguish zero data arguments from an empty argument, use this carefully bounded instructor-supplied count-only demonstration. Parentheses create a subshell environment; `set --` sets temporary positional parameters to the words that follow. `$#` expands to their count; it does not include the command name. No persistent positional parameters or shell options are changed. These are simple demonstrations, not a scripting prerequisite.

```bash
( set -- "$label"; printf 'count=%s\n' "$#" )
( set -- $label; printf 'count=%s\n' "$#" )
( set -- data/*.txt; printf 'count=%s\n' "$#" )
( set -- data/NO_MATCH_11*.log; printf 'count=%s\n' "$#" )
( set -- ''; printf 'count=%s\n' "$#" )
( set --; printf 'count=%s\n' "$#" )
```

Expected counts: 1, 3, 4, 1, 1, 0, each printed as `count=N`. The empty argument in step 5 is a real argument of length zero, while step 6 has none. All six normally return 0. `set --` is only used within parentheses; do not run it in an important shell or with uncontrolled data. The semicolon in the source separates two commands inside the subshell; not all semicolons in data behave like source operators.

An optional bounded `nullglob` demonstration changes a single Bash option only inside a subshell and counts its result. Before running confirm failglob off and the pattern matches no sample files. The `shopt -s` option sets the named shell option. The `&&` operator runs the next command only on success; if setup fails, stop. This snippet touches no filesystem data except the glob's name lookup and does not affect the parent configuration.

```bash
( shopt -s nullglob && set -- data/NO_MATCH_11*.log && printf 'count=%s\n' "$#" )
( set -- data/NO_MATCH_11*.log; printf 'count=%s\n' "$#" )
```

Expected first count 0, second count 1. Status 0 for each. The second command proves the parent setting was not changed. If anything differs, stop and use the paper matrix. For `failglob`, paper trace: pattern finds no match → expansion error → intended command never runs; exact error wording and shell continuation can depend on context. No error-triggering command is required of the learner.

### 7.4 Verify and record

Record the predicted count and exact values, not just the printed line count. Compare each argument with the fixture inventory, and confirm all seven source file byte counts and SHA-256 values against Lesson 03 when `sha256sum` is available. Do not store actual absolute paths or owner names in evidence. No output files need cleanup. If repeating the exercise, inspect the same approved root and use only the non-sensitive sample variable; leave the teaching shell using the approved end-of-session procedure when finished, not an unrelated shell. Keep the original files for Lesson 12.

## 8. Security, operational reasoning and troubleshooting

### 8.1 Quoting protects boundaries, not authorization

Quoting does not make a path safe simply because the string is one argument. A quoted path can still contain `..`, point outside the approved root, identify a symbolic link, be an option-like operand, name another user's file or target an important output. Even the exact intended program may interpret special meanings itself. For GNU utilities with documented `--`, placing it before verified operands can help avoid option interpretation; `./-name` can disambiguate a relative dash-leading filename in applicable contexts. Neither is an authorization check. Do not create special test files for this lesson.

The safest workflow is not “quote everything and execute.” It is:

```text
Authorized task + known command implementation
                    |
                    v
Verify physical cwd, exact owned path, no links, effect and budget
                    |
                    v
Predict source syntax -> argument vector (literal/expansion layers)
                    |
                    v
Harmless preview with fixed printf format; validate count and values
                    |
                    v
For later approved actions: exact target and independent safety check
                    |
                    v
Execute only authorized action, verify status and result
```

In Lesson 11 the workflow ends at harmless preview/inspection; no mutation is authorized. A wildcard preview is not an authorization list. Even if the preview is correct, the filesystem could change before a subsequent action; real production code needs additional safeguards.

### 8.2 Treat data as data

A log line, user-provided value, file name, API result or AI-generated string is not automatically executable shell syntax. An unsafe automation design may assemble a command string and ask an interpreter to evaluate the whole string. That introduces a new interpretation boundary, where data may acquire syntactic meaning. The foundation is to keep the command and approved argument data separate, avoid evaluating arbitrary text, validate paths and allowed operations, and use least privilege. Do not use `eval`, shell execution of unknown strings, or command substitution built from external input.

A harmless demonstration of ordinary expansion (not re-parsing) uses a supplied literal sample string containing a semicolon and a bar:

```bash
( sample='alpha; beta | gamma'; printf '<%s>\n' "$sample" )
```

Expected `<alpha; beta | gamma>` and status 0. The shell already parsed the `printf` command and the value is a single protected argument. The semicolon and bar within the value are data, not extra commands. A substitution present literally in source inside double quotes would still execute; this is why quoting a whole arbitrary command string is not a general solution. Advanced secure subprocess interfaces and sandbox enforcement belong to software engineering, security and agentic system design, not this lesson.

### 8.3 Error taxonomy and recovery

| Observation | Likely category | Safe response |
|---|---|---|
| Expected one operand, preview shows three | Unquoted variable expansion or literal source splitting | Compare argument vector and use a quoted scalar in the intended context. |
| Glob prints literal text | Quoted pattern, default unmatched pattern, disabled globbing or filtering | Check known inventory and shell settings; do not guess. |
| Glob prints no operand in count trace | `nullglob` or unquoted empty expansion | Inspect state; distinguish count from empty `printf` output. |
| Unmatched pattern raises shell error | `failglob`, Zsh `NOMATCH` or another shell policy | Stop; identify interpreter/settings; use paper alternative. |
| Hidden file missing from `data/*` | Default leading-dot rule | Compare explicit `.note` and find behavior; hidden does not mean inaccessible. |
| Unexpected path or number of matches | Wrong cwd, changed fixture, alternate locale or options | Stop, verify root and inventory, do not modify anything to force a match. |
| Quote prompt continues on next line | Unclosed quote or incomplete grammar | Interrupt the owned incomplete input with Ctrl+C if appropriate; inspect the source without executing. |
| Quoted regex matches more than expected | Regex semantics, not shell globbing | Review grep mode/anchors and known sample lines; compare `-F` when literal matching intended. |
| Status 0 but wrong result | Command ran, objective not achieved | Validate count and each argument independently, not status alone. |
| Unknown executable or option | Command resolution/version mismatch | Use `type`, `command -v`, applicable help; no installation/elevation. |

Do not retry blindly, enable permissive options globally, change PATH, weaken permission settings or disclose shell history. Record expected and observed results separately. An actual unexpected error is not a failed learning opportunity, but it must not be misrepresented as expected success.

## 9. Cross-platform differences

### 9.1 PowerShell awareness

PowerShell uses its own grammar and object-oriented command interface. Single-quoted strings are generally literal; double-quoted strings interpolate values and permit specific expansion mechanisms. A backtick is its escape character in relevant contexts, not Bash's general backslash behavior. A single quote inside a single-quoted PowerShell string can be doubled. Do not assume a PowerShell scalar expansion splits like an unquoted Bash scalar, nor that its wildcard handling occurs in the same shell phase. Cmdlets and filesystem providers decide whether a parameter supports wildcard paths; `-LiteralPath` is designed to accept a literal path, even if it contains wildcard characters. Quoting a string alone does not turn a wildcard-capable cmdlet parameter into a literal one.

The following examples are **documentation-supported alternatives**, not Bash commands or required live competencies. Use only existing Windows PowerShell 5.1 or PowerShell 7.x in an approved private workspace containing the same trusted small fixture. No PowerShell installation, provider changes or writes. These examples are independent of the Bash session.

```powershell
$label = 'name with space.txt'
Write-Output "$label"
Write-Output '$label'
Get-Content -LiteralPath 'data/name with space.txt'
```

Expected logical outputs: the sample label, the literal `$label`, and `sample name` from the trusted file. `Write-Output` emits objects through PowerShell's success stream, not the Bash `printf` argument-vector demonstration. `Get-Content` returns text content according to its provider and decoding behavior; it is not a byte-level equivalent. Check the actual platform, FileSystem provider, command identity and `Get-Help` before executing. A cmdlet parameter that supports `-Path` may interpret wildcards even if its string is quoted; use a documented `-LiteralPath` alternative for exact names. Native executable argument passing has version- and platform-dependent behavior (including changes in PowerShell 7.3); do not transfer Bash quoting/escaping rules to it. `$?` and `$LASTEXITCODE` follow PowerShell rules from Lesson 09.

| Topic | Reference Bash | PowerShell awareness |
|---|---|---|
| Single-quoted string/word | Literal source text within single quotes | Literal string; doubled apostrophe can represent one apostrophe. |
| Double quotes | Ordinary scalar expansion stays one argument; selected substitutions remain active | Expandable string with PowerShell interpolation rules. |
| Escape | Backslash in applicable contexts | Backtick in applicable contexts. |
| Wildcard interpretation | Bash pathname expansion for eligible unquoted words | Often parameter/provider-specific; `-LiteralPath` where supported. |
| External argument transfer | Unix-style argument vector; command receives resulting words | Depends on native invocation mechanism, version and operating system. |

### 9.2 macOS, Zsh and POSIX-style shells

macOS Terminal is an application, often hosting Zsh, not necessarily GNU Bash. Zsh ordinarily reports an error for an unmatched pattern with `NOMATCH`, while Bash in this module retains it by default; shell options may alter both. Zsh's scalar splitting defaults also differ from Bash. BSD-derived utilities and locale behavior need local documentation. Do not run `shopt` in Zsh or claim GNU-only flags work on BSD. The portable core idea is to reason about the selected interpreter and utility separately; the exact Bash profile and exercises are intentionally not universal POSIX conformance tests. If only macOS/Zsh or PowerShell is available, solve the Bash traces on paper and record the live requirement as pending until an approved compatible environment is available.

## 10. Independent practical exercises and answer cards

Use the same reference environment and known Case G files; do not reuse guided predictions as evidence of independent performance. Write the count and argument values before each command. No file writes, broad matches, elevation or unknown source text. Compare results with the answer card only after recording predictions. All commands below are R or isolated S; status 0 expected except a paper-only expansion error.

### 10.1 Tasks A–D

A. Explain why a glob stored in a variable is different from a quoted variable and why an expanded filename containing spaces remains one argument. Predict both previews and their counts. The subshell isolates the supplied variable.

```bash
( pattern='data/*.txt'; printf '<%s>\n' "$pattern"; printf '<%s>\n' $pattern )
```

B. Predict the difference between the following literal, escaped, and bracket-pattern arguments, then run one at a time.

```bash
printf '<%s>\n' data/\*.txt
printf '<%s>\n' data/n[ou]*.txt
printf '<%s>\n' "data/name with space.txt"
```

C. Explain empty versus absent scalar arguments by comparing count-only previews in separate subshells. The variable is deliberately empty and local to the subshell.

```bash
( empty=''; set -- "$empty"; printf 'count=%s\n' "$#" )
( empty=''; set -- $empty; printf 'count=%s\n' "$#" )
```

D. Predict the exact arguments that `find` receives (including the pattern) and compare expected sets of filenames. Then explain why GNU find includes the hidden name when its pattern is `*` whereas Bash `data/*` does not. Use the bounded find example from Section 6.5 and the following single-name pattern, which must return exactly one path:

```bash
find -P data -maxdepth 1 -type f -name 'name with space.txt' -print
```

### 10.2 Answer card

A. Quoted variable produces exactly `<data/*.txt>`; unquoted variable produces the four pathnames in G11-5. The expansion result contains a star and can undergo pathname expansion if unquoted. The matched name with spaces is one argument because splitting has already occurred.

B. Expected outputs, in sequence:

```text
<data/*.txt>
<data/note.txt>
<data/numbers.txt>
<data/name with space.txt>
```

C. Counts are 1 and 0; the first is one empty argument and the second no argument. Do not infer counts from the number of `%s` lines.

D. The command name is `find`; ordinary arguments are `-P`, `data`, `-maxdepth`, `1`, `-type`, `f`, `-name`, `name with space.txt`, `-print`. The path and name pattern remain distinct operands. Expected output `data/name with space.txt`. GNU find `-name '*'` tests basenames and includes `.note` for the given profile, whereas ordinary Bash glob excludes it at the start of a component. `-P`, root and depth limits do not independently authorize unknown directories.

### 10.3 Paper-only diagnostic challenge

For each scenario, explain the effect, the risk and a safe correction without executing a mutation.

1. A developer uses unquoted `$label` as a path in a copy command. The inspector shows three data arguments.
2. A search pattern `*.txt` is passed unquoted to `find -name`, and several names already match in the current directory.
3. A no-match glob disappears when nullglob is enabled and a tool normally reads stdin if no operands remain.
4. A quoted filename is actually a link to an important file outside the approved root.
5. A variable contains quotation marks as part of its value and an engineer expects those marks to restore argument grouping during an unquoted expansion.
6. A team assumes a successful wildcard preview is permission to delete all the listed names.

Answer reasoning: protect the scalar with double quotes and independently check the path; quote the pattern so find receives one pattern; check count and shell settings, do not launch the unbounded tool; stop on any link regardless of quoting; quote characters introduced by expansion are data and do not provide source quote protection, so quote the variable itself; previews are not authorization, require exact independently verified disposable target and separate approval. These diagnoses do not require executing unsafe commands or adjusting production settings.

## 11. Engineering evidence and verification

### 11.1 Evidence template

Use [the learning journal](learning-notes.md), Lesson 11 record. Evidence labels: O = actual learner observation, D = documentation-supported, C = calculated/manual expected, S = supplied synthetic trace, V = independently tested reference behavior (author, not learner), I = inference, U = unavailable. Keep learner observation fields blank until execution.

| Field | Learner record |
|---|---|
| Date, case, lesson, route and command implementation/version | |
| Physical workspace role verified (not actual absolute path) | |
| Exact command source and R/S classification | |
| Expected argument values and count [C/S] | |
| Actual output/status [O], or unavailable [U] | |
| Independent count or set comparison | |
| Explanation of parsing, splitting, globbing and quote removal | |
| Safety decision, mismatch and correction | |
| Mastery score 0–2 and revisit date | |

### 11.2 Original fixture preservation

After the exercises compare all original paths and bytes using the approved Lesson 03 hash ledger. The following R command reads exactly seven small files and prints hashes and relative names; run only after the same root/inventory/link checks. GNU `sha256sum` is required and `--` terminates options. If absent, use a documented manual content comparison and record the limitation. Status 0 means hashing completed, not that a trusted expected hash was matched; compare independently.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

| Relative path | Bytes | Expected SHA-256 of exact supplied bytes |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Total original logical bytes = 185 + 9 + 21 + 12 + 7 + 14 + 414 = 662. A hash match against the trusted expected fixture is strong evidence of byte equality, not proof of authenticity, authorization, unchanged timestamps or physical durability. If a mismatch occurs, stop and diagnose; do not overwrite the fixture or mark an observation as passed. Prior outputs may remain, but this lesson adds none.

## 12. Engineering applications, trade-offs and boundaries

| Discipline | Foundational application |
|---|---|
| Software Engineering | Pass source and test paths as distinct arguments, distinguish literal option values from shell syntax. |
| Data Engineering | Bound filename selection and validate dataset inventory before ingestion; pass regex to the correct processor. |
| Backend and Distributed Systems | Treat configuration values and request-derived paths as data, not shell code. |
| DevOps, SRE and Platform Engineering | Predict shell argument construction in build/deploy tooling; avoid ambiguous wildcard operations. |
| ML and Deep Learning | Preserve paths to datasets and checkpoints containing whitespace; avoid unintentionally selecting multiple inputs. |
| MLOps and ML Platforms | Validate artifact selection, configuration boundaries and execution arguments before running a pipeline. |
| Generative AI and LLM Engineering | Keep prompts, document text and model-generated values separate from executable shell syntax. |
| Agentic AI Engineering | Restrict tool arguments to authorized operations and exact paths; verify before dispatch, never treat retrieved text as trusted commands. |
| AI Infrastructure Engineering | Understand shell-dependent commands and safe log/dataset selectors across environments. |
| Full-Stack AI Engineering | Reason about build arguments, frontend/backend configuration and runtime inputs without unintended expansions. |
| AI Solution Engineering | State the shell/platform assumptions for reproducible demonstrations and validate evidence rather than promising universal compatibility. |

Trade-offs: globbing is concise for known small sets but a wrong working directory or changed settings can radically change the target set. Exact literal operands are less concise but make the intended target explicit. Double quoting is appropriate when expanding a known scalar into one argument, while single quoting is ideal for literal pattern text passed to another interpreter. Quoting can improve correctness without guaranteeing authorization. Shell portability can improve deployment reproducibility but requires verifying the exact dialect and utilities. Advanced secure process invocation, production scripting, complex regex, structured configuration parsing and enterprise policy enforcement are downstream topics.

## 13. Knowledge assessment and mastery criteria

### 13.1 Closed-notes questions

Answer before reading Section 13.2. One point per question; explain reasoning, not just the output.

1. Why does the shell need to parse command text before executing a program?
2. Distinguish a source word, an operator and a resulting argument.
3. Why is `cut -d '|'` not a pipe at that point?
4. What is quote removal, and when do quotes still appear as data?
5. What do single and double quotes protect or allow for ordinary Bash scalar variables?
6. Why does `data/name\ with\ space.txt` represent one argument?
7. Explain why backslash before a space inside double quotes is different from unquoted backslash-space.
8. With the supplied label value, predict `$label`, `"$label"` and `'$label'` as arguments.
9. What does IFS affect, and why do the reference settings matter?
10. Draw the normal expansion order and explain why glob-generated filenames containing spaces stay intact.
11. Predict the four `data/*.txt` matches and their C order.
12. Compare `data/*.txt`, `'data/*.txt'`, `data/n?te.txt` and `data/n[ou]*.txt`.
13. Compare default Bash, nullglob, failglob and ordinary Zsh unmatched behavior.
14. Why is `.note` not in ordinary `data/*` but is in GNU find `-name '*'` results?
15. Why is `printf '<%s>\n'` alone insufficient to prove the number of arguments?
16. Explain the purpose of `$(...)`, what its expansion contains, and why unknown substitutions are unsafe.
17. Explain why quoting alone cannot authorize a path or prevent option interpretation.
18. Contrast shell glob, GNU find basename pattern, fixed-string grep and ERE.
19. Why should external data never automatically be evaluated as shell code? What happens to a semicolon introduced by ordinary scalar expansion?
20. Give two PowerShell/Bash differences and explain why native invocation behavior is version-sensitive.

### 13.2 Answer key

1. It distinguishes grammar, words, expansions and command invocation; program receives interpreted arguments.
2. Source word is grammatical input; operator changes shell grammar; resulting argument is the value passed to a command after applicable transformations.
3. The quoted bar is a literal delimiter operand; the shell does not construct a pipe there.
4. Syntactic quotes/escapes in the original source word are removed; literal quote characters protected in source or introduced as data may remain.
5. Single quotes retain literal content, double quotes allow scalar variable substitution while protecting boundaries (other selected substitutions remain active).
6. Each unquoted backslash protects the following space, preventing it from separating words.
7. Outside quotes it protects the space and is removed; inside double quotes a backslash before space is not a special escape and remains.
8. Unquoted: `name`, `with`, `space.txt`; double: one `name with space.txt`; single: literal `$label`.
9. Splitting of eligible unquoted expansion results; reference default whitespace and glob settings determine expected outcomes.
10. Parse, eligible brace, tilde/parameter/arithmetic/command substitution, splitting, pathname expansion, quote removal, invocation (simplified). Splitting precedes pathname expansion.
11. `data/labels.txt`, `data/name with space.txt`, `data/note.txt`, `data/numbers.txt`.
12. Four paths, one literal pattern, one note path, two paths (`note`, `numbers`) respectively (full relative paths as above).
13. Literal retained, word removed, expansion error, normally unmatched-pattern error respectively; configuration can change behavior.
14. Bash default leading-dot rule versus GNU find basename pattern semantics.
15. Missing `%s` argument is filled with empty string; count with an independent positional parameter trace, and avoid ambiguous newline-containing data.
16. Executes the enclosed command and substitutes stdout minus trailing LF characters, not status; unknown commands can have side effects.
17. Path may be outside root, a link, unauthorized or option-like; exact target, no links, ownership, documented option handling and least privilege are distinct safeguards.
18. Shell expands pathnames; find tests visited names; grep fixed strings match literal text; ERE interprets regex metacharacters in text lines.
19. A new interpretation boundary can turn data into executable syntax. Ordinary scalar expansion does not re-parse a semicolon into a command operator; quoted data remains one operand.
20. Backtick versus backslash and object/cmdlet provider wildcard handling versus Bash expansion; native argument transfer differs by PowerShell version and platform.

### 13.3 Measurable lesson mastery gate

The authoritative roadmap requires every guided argument and count correct, ability to compare the three matching systems, and no unquoted path operands in mutations. The following formative rubric supplements those requirements without changing the module-wide gate.

| Mastery requirement | Observable evidence | Score 0–2 |
|---|---|---|
| Safety and environment | Independently confirms root, nonroot, fixture, commands, locale and glob state; no unexpected file access. | |
| Parsing and quote mechanisms | Draws source-to-argument diagram and explains source operator versus literal data. | |
| Guided G11-1–8 | All eight argument groups and counts predicted correctly and verified. | |
| Globbing and no-match | Correctly explains dot names, C order, wildcard syntax and default/nullglob/failglob distinctions. | |
| Count verification | Independently distinguishes zero from one empty argument and explains printf limitation. | |
| Utility matching | Compares Bash pathname expansion, GNU find patterns and grep literal/ERE results correctly. | |
| Independent exercises | Tasks A–D predicted before execution, correct results and diagnoses. | |
| Evidence and preservation | Original inputs unchanged; notes label observations versus expected outputs and unresolved gaps. | |

0 = cannot do/explain; 1 = needs guidance; 2 = independent with reasoning and evidence. Formative target: at least 17/20 closed-notes answers, with 8, 10–19 correct, all eight mastery items at 2, and no safety violation. These thresholds are lesson-specific teaching criteria; the original 51-question practice, lab, project and fresh mastery case remain separate. Paper work establishes conceptual competency only; if required live Bash practice is unavailable, mark that competency U and complete it later in an authorized environment rather than claiming live mastery. Remediate each gap before advancing.

## 14. Summary and downstream handoff

The shell parses source grammar and transforms eligible words before invoking a command. Single quotes protect literal text, double quotes protect ordinary scalar argument boundaries while allowing selected expansions, and backslash behavior depends on context. Word splitting and pathname expansion are separate steps; a glob match containing spaces remains one resulting pathname. Quoted patterns can be interpreted by a utility even when the shell leaves them literal. Default Bash unmatched patterns remain literal, but settings and other shells can change this. A harmless fixed-format argument preview plus independent count helps verify intended arguments; it does not establish authorization or filesystem safety. Keep data separate from executable source and use only authorized exact paths.

Update the learning journal with your predictions, actual observations, errors, corrections and mastery scores. Lesson 12 will explain shell-local versus exported variables, inheritance, `PATH`, executable resolution and safe inspection of configuration. Do not change PATH or shell profiles here, and do not advance until the required checks are complete.

[Previous: pipes and I/O redirection](10-pipes-and-input-output-redirection.md) · [Next: environment variables, PATH and command resolution](12-environment-variables-path-and-command-resolution.md)
