# 15 — Single Quotes, Double Quotes, Escaping, and Whitespace

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC03-Command-Resolution-Expansion-and-Quoting/`

## 1. Purpose and learning objectives

A training dataset contains a file called `with space.txt`. A shell command that treats its name as two separate arguments may fail, inspect the wrong file, or, in a write operation, alter unintended data. Quoting is how an engineer tells the shell which characters are syntax and which belong to a value. It is essential for reliable automation, not merely a formatting convention.

After studying this lesson, you should be able to:

- Distinguish tokenization, expansion, word splitting, filename expansion and quote removal.
- Explain single quotes, double quotes and backslash escaping, including their differences.
- Predict literal and expanded text, including variable references, whitespace and empty strings.
- Trace actual argument boundaries rather than infer them from visually formatted output.
- Preserve paths containing whitespace, leading dashes and literal wildcard characters.
- Recognize why a variable containing quote characters is not a shell program.
- Separate shell quoting, utility option parsing, input validation and authorization.
- Repair and verify unsafe argument construction using controlled fixtures.

This is the final lesson of SC03. Full environment management, command substitution, arrays, functions and secure script design belong to later lessons. A few small supervised recipes introduce these concepts only as needed to explain quoting.

## 2. Prerequisites and learning method

| Prior learning | Reuse here |
|---|---|
| [04 — Command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Command names, options, operands, statuses |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Version-aware help |
| [07 — Navigation](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Working directory |
| [08 — Paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Home, tilde and relative paths |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private test fixtures |
| [10 — Safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | End-of-options markers and exact targets |
| [11 — Content inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Read known synthetic files |
| [12 — Metadata and links](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Canonical path checks |
| [13 — Command resolution](13-which-type-command-whereis-and-path.md) | Shell versus utility responsibilities |
| [14 — Expansion and globbing](14-shell-expansion-globbing-and-hidden-files.md) | Expansion order and no-match rules |

Reuse Stage 0 text, filesystem, processes and shell foundations, and the admission and safe-command policies in `00-Stage-1-Overview/`. Follow [lesson 02](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) before executing examples. If you cannot predict a glob or distinguish command syntax from a filename, revise lessons 04 and 14 first.

For each experiment: predict the number of arguments and exact values → inspect the relevant documentation → run the example → compare actual output and status → explain the mechanism → repeat independently. All outputs in this file are **expected** or **illustrative**, not observations from your machine.

## 3. From command text to arguments

### 3.1 Tokenization is not word splitting

Consider a typed command with the literal words `cat input/with space.txt`. Bash initially recognizes three words: the command name and two operands. The unquoted space acts as a separator during lexical analysis (tokenization). Quoting the complete pathname instead keeps it in one word.

```text
Typed source: cat -- "input/with space.txt"
                    |
             Lexical analysis / parsing
                    |
             Words: cat | -- | quoted pathname
                    |
             Expansions allowed by quoting context
                    |
             Quote removal
                    |
             Argument vector (external program):
             argv[0] = cat
             argv[1] = --
             argv[2] = input/with space.txt
                    |
             Utility parses options and operands
                    |
             Filesystem resolves the requested pathname
```

Quote delimiters are not ordinarily passed as part of the value. The utility receives the pathname with its space intact. An external executable typically receives an argument vector through the process execution interface; a shell builtin receives arguments internally. The kernel does not interpret shell quoting.

**Word splitting** is a different, later operation: Bash can split the results of unquoted parameter, command and arithmetic expansions using the characters in `IFS` (internal field separator). The usual default delimiters are space, tab and newline. With the default, consecutive delimiters and leading/trailing delimiters in expanded text do not create extra empty fields. Changing `IFS` changes these rules; do not change your real shell environment for this lesson.

### 3.2 Expansion order in ordinary command arguments

Reuse the expansion sequence from lesson 14:

1. Bash recognizes words and operators and records quoting context.
2. Brace expansion occurs where applicable.
3. Tilde, parameter, arithmetic and command substitution occur where permitted, with process substitution on supporting systems.
4. Unquoted expansion results may undergo word splitting.
5. Unquoted glob patterns may undergo pathname expansion.
6. Syntactic quote characters are removed.

This is an ordinary simple-command model, not a complete grammar specification. Redirection, assignments, conditional expressions and special parameters have additional rules. An ordinary scalar assignment such as `name=$other` does not undergo normal word splitting or pathname expansion on its right-hand side; the same unquoted expansion used as a command operand can split. Detailed variables follow in lesson 20.

### 3.3 Trace a concrete example

Assume the value of `name` is `input/with space.txt`.

| Source operand | Expansion result | Final operands (excluding command and options) |
|---|---|---|
| `input/with space.txt` | Two source words | `input/with`, `space.txt` |
| `$name` | Unquoted value, split at space | `input/with`, `space.txt` |
| `"$name"` | Value protected against splitting/globbing | `input/with space.txt` |
| `'$name'` | Literal characters | `$name` |
| `input/with\ space.txt` | Escaped source space | `input/with space.txt` |

The resulting text alone does not reveal its argument boundaries. Use a known diagnostic format and an explicit argument count.

## 4. Single quotes — literal text

Single quotes preserve the characters between their delimiters. Whitespace, `$`, `*`, `?`, backslash and shell operators inside them remain literal. The backslash has no special escaping effect inside ordinary single quotes.

| Source | Resulting single argument |
|---|---|
| `'two words'` | `two words` |
| `'$HOME'` | `$HOME` |
| `'*.txt'` | `*.txt` |
| `'a\b'` | `a\b` |
| `'a; b'` | `a; b` |

You cannot put an ordinary single quote directly inside a single-quoted segment, even by preceding it with a backslash. To express an apostrophe, use double quotes if their expansion behavior is acceptable, or concatenate a single-quoted segment with an escaped quote outside it. For example, `'it'\''s'` is one word, composed of `it`, an escaped literal apostrophe, and `s`.

Use single quotes for fixed literal text, including the fixed `printf` format. Do not quote a command and all its options as one word: the shell would attempt to resolve that entire word as a command name.

## 5. Double quotes — expand values while preserving boundaries

Double quotes allow normal parameter expansion (`$name`, `${name}`), command substitution (`$(...)` and legacy backticks) and arithmetic expansion (`$((...))`). For ordinary scalar expansions they protect the result from word splitting and pathname expansion. They also preserve spaces already present in the source.

| Source (assume `label=demo`) | Result |
|---|---|
| `"$label"` | `demo` |
| `"${label}_01"` | `demo_01` |
| `"$label_01"` | Value of the different variable `label_01` (empty if unset and nounset disabled) |
| `"*.txt"` | Literal `*.txt` |
| `"\$label"` | Literal `$label` |
| `"say \"hello\""` | `say "hello"` |

Braces delimit a variable name when adjacent characters could otherwise be part of that name. They do not themselves prevent splitting; quote the resulting expansion too.

Double quoting does not prevent every interpretation. In interactive Bash with history expansion enabled, `!` can be special even inside double quotes (POSIX mode differs). A backslash before `!` in double quotes suppresses history expansion but is retained. Prefer ordinary single quotes for a fixed literal exclamation mark. Our clean noninteractive lab has history expansion disabled.

Within double quotes, a backslash is removed before `$`, backtick, `"`, `\` or newline; before most other characters it is retained. For example `"a\q"` contains a literal backslash followed by `q`. Double quotes alone do not turn `\n` into a newline. The receiving program may interpret escape sequences according to its own syntax.

Command substitution is a separate parsing context: quoting its result does not automatically quote variables used by commands inside `$(...)`. For now use only the controlled `printf` substitution in the lab; lesson 24 teaches its status and trailing-newline behavior.

## 6. Escaping, adjacent segments and special whitespace

Outside quotes, an unquoted backslash protects the next character. A backslash immediately followed by a newline is the exception: the pair is removed as a line continuation, not replaced with a space. Trailing spaces after the backslash prevent the intended continuation.

| Source | Argument value |
|---|---|
| `two\ words` | `two words` |
| `\*` | Literal `*` |
| `\$name` | Literal `$name` |
| `a\\b` | `a\b` |
| `"pre"'mid'\ end` | `premid end` |

Adjacent quoted and unquoted fragments without an intervening separator form one shell word. In `"$dir"/*.txt`, the directory value is protected, but the unquoted wildcard can expand. In `"$dir/*.txt"`, the wildcard is literal. Choose intentionally based on whether you need a single exact path or a controlled set of names.

Bash's ANSI-C quoting `$'...'` is another syntax which decodes escapes such as `\t` and `\n`. It is useful for a supervised whitespace demonstration; support in older shells varies. Ordinary `'...'` does not decode those escapes. Do not deliberately emit arbitrary terminal-control bytes. Linux filenames can contain newlines and tabs, but not a NUL byte or slash within a component. Shell variables cannot reliably represent embedded NUL bytes; command-line arguments are not suitable for arbitrary binary data.

## 7. Empty arguments, literal data and program boundaries

### 7.1 Zero arguments is different from one empty argument

If `empty=''`, ordinary unquoted `$empty` contributes no argument; `"$empty"` contributes one argument whose length is zero. A literal `''` also contributes one empty argument. Many APIs and CLI tools distinguish omitted values from explicitly empty values.

```text
zero data arguments:    []
one empty argument:     [""]
one whitespace value:   [" "]
two values:             ["", "x"]
```

These brackets are explanatory notation, not shell array syntax. For a reliable count, the guided experiments use `bash -c` with a constant diagnostic program and a fixed placeholder for `$0`. The subsequent arguments become `$1`, `$2`, etc.; `$#` counts them. `"$@"` forwards each separately. No dynamic program text is used. Lesson 31 provides the detailed positional-parameter model.

A `printf` format like `'<%s>\n'` can print an empty-looking line even if no data argument was supplied, because a missing string conversion argument is treated as empty. That is why the diagnostic recipe also prints the count and loops over actual arguments. The loop is a supervised recipe; control flow is covered in lesson 34.

### 7.2 Quotes inside data are not syntax

Suppose a variable stores the literal string `"two words"`, including the quote characters. Expanding it unquoted does not cause Bash to reparse those quotes as delimiters. It may split into two fields containing literal quote characters. Expanding it quoted preserves the entire value, including those characters. The same rule applies to a literal semicolon or text resembling a command substitution: ordinary parameter expansion does not reparse its result as shell source code.

This does not make arbitrary text safe for every use. A program can interpret a supplied argument as an expression, option, path or program in its own language. Never use `eval` or pass untrusted text as the program argument to `bash -c`. Do not build command lines by concatenating strings and inserting quote characters. Use distinct arguments; later lesson 36 teaches arrays and lesson 41 teaches validation and secure execution.

### 7.3 Safe format, options and paths are separate controls

`printf '%s\n' "$value"` keeps format instructions fixed and treats the value as data. Do not use a data value as the format argument. Even with correct quoting, a string such as `-n` may be interpreted as an option by a utility. For utilities that support it, `--` terminates options. For a known relative filename beginning with a dash, prefixing `./` or an explicit directory also avoids a leading option character.

Quoting does not validate path scope. A quoted `../outside.txt` can still resolve outside the lab; a symbolic link can redirect a path. Verify the authorized directory, exact pathname and link status before mutation. A private workspace is not a security sandbox for hostile code. Do not test on real user data, system paths or credentials.

## 8. Laboratory admission and fixture

Use GNU Bash on an approved Linux environment as a normal user. Reuse lesson 02 admission, confirm a trusted `PATH`, `id -u` not 0, a private Linux home (not a host share), and a bounded local workspace. No `sudo`, installation, real configuration edits or network access are needed. The examples assume GNU Coreutils, normal Bash options, default `IFS`, and C locale. Start a fresh dedicated shell using `env -u BASH_ENV bash --noprofile --norc` (only with a trusted existing environment; inherited variables/functions can still affect execution). Check `bash --version`, `type printf`, `command -v cat` and `pwd -P`. If the environment is not admitted, stop; documentation-only learning cannot satisfy the live gate.

Run this initialization once per experiment in that dedicated shell. The guards stop that shell on failure. Inspect the printed path and verify it is the new private lab directory before proceeding. These are supervised setup operations previously studied in lessons 02 and 09.

```bash
[ "$(id -u)" -ne 0 ] || exit 1
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
```

Only after manual confirmation, initialize the standard synthetic files and two small additions. No existing files should be present. Set the demonstration options only in this dedicated shell. The C locale provides stable ASCII sorting; locale details follow in lesson 21. The `argv` function calls a new Bash with fixed program text; it does not evaluate its input as code. Its use of `%q` displays escaped Bash representations (not a portable serialization format) so tabs and newlines remain readable.

```bash
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\n' > 'input/with space.txt' || exit 1
printf 'hidden\n' > input/.hidden || exit 1
printf 'dash\n' > input/-note.txt || exit 1
printf 'star\n' > 'input/star*.txt' || exit 1
printf 'hyphen\n' > input/-n || exit 1
export LC_ALL=C
unset GLOBIGNORE
IFS=$' \t\n'
set +f
set +u
set +e
set +H
shopt -u nullglob failglob dotglob nocaseglob
argv() { bash --noprofile --norc -c 'printf "argc=%s\n" "$#"; for arg in "$@"; do printf "arg=%q\n" "$arg"; done' arg-demo "$@"; }
```

Fixture: `input/` contains the six exact files above; `output/` and `logs/` are empty. Do not add any files to the guided experiments. Use fresh fixtures for independent exercises and record any additions separately. No wildcard is used for a state-changing action. The intentionally unquoted expansions below are exclusively diagnostic.

## 9. Guided experiments

Each experiment is independent. Prepare the fixture first, predict the exact argument list and count, run the example, and compare. `%q` output represents argument values using reusable Bash quoting where possible; representation details can vary between Bash releases. Do not copy displayed escaped values as literal filenames without understanding them.

### 9.1 Source whitespace versus protected whitespace

```bash
argv input/with space.txt
argv 'input/with space.txt'
argv input/with\ space.txt
```

Expected: first call has two arguments (`input/with`, `space.txt`); the remaining calls each have one argument (`input/with space.txt`). The displayed escaped form of that single argument is typically `input/with\ space.txt`. No fixture file is opened by this argument preview.

### 9.2 Roadmap demonstration — variable expansion

```bash
name='input/with space.txt'
printf '<%s>\n' "$name"
printf '<%s>\n' $name
printf '%s\n' '$name' "$name"
printf '%s\n' input/with\ space.txt
argv "$name"
argv $name
```

Expected first lines: `<input/with space.txt>`, then `<input/with>` and `<space.txt>`, then literal `$name`, then the pathname twice. The argument counts are 1 and 2 respectively. This reproduces the roadmap demonstration and verifies the actual boundaries. Do not use the unquoted form with file-writing commands.

### 9.3 Literal and expanded characters

```bash
label=demo
argv '$label' "$label" "${label}_01" '\n' "\$label"
argv "say \"hello\"" 'it'\''s' "a\q" "a\\b"
```

Expected: first call has five values `$label`, `demo`, `demo_01`, literal backslash-n, `$label`. Second call has four: `say "hello"`, `it's`, `a\q`, `a\b`. Explain which backslashes are consumed by the shell.

### 9.4 Adjacent segments and line continuation

```bash
argv "pre"'mid'\ end
argv alpha\
beta
argv alpha \
beta
```

Expected: one `premid end`, one `alphabeta`, then two `alpha` and `beta`. The second example has no separator after removal of backslash-newline; the third retains the preceding space.

### 9.5 Empty arguments and whitespace

```bash
empty=''
argv $empty
argv "$empty" '' ' '
spaces=$'  alpha\tbeta\n gamma  '
argv "$spaces"
argv $spaces
```

Expected counts: 0, 3, 1, 3. The last call has values `alpha`, `beta`, `gamma` under the default whitespace IFS; the third call retains leading/trailing spaces, tab and newline as one value. The diagnostic output escapes embedded newlines rather than emitting them directly.

### 9.6 Globs — intentional pattern versus literal name

```bash
dir=input
pattern='input/*.txt'
argv "$pattern"
argv $pattern
argv "$dir"/*.txt
argv "$dir/*.txt"
argv 'input/star*.txt'
```

Expected counts: 1, 4, 4, 1, 1. The matching values in C locale are `input/-note.txt`, `input/sample.txt`, `input/star*.txt`, `input/with space.txt`. The literal asterisk in an actual matched filename is not expanded a second time. Hidden `.hidden` and `-n` do not match this particular pattern. The unquoted variable here is a deliberate demonstration, not a safe general pattern API.

### 9.7 Quote characters and shell-like text stored as data

```bash
stored='"two words"'
argv $stored
argv "$stored"
payload='$(printf SHOULD_NOT_RUN); *'
argv "$payload"
printf '%s\n' "$payload"
```

Expected: two values `"two` and `words"`, then one value `"two words"`, then one literal payload value. The final line prints exactly `$(printf SHOULD_NOT_RUN); *`. There is no execution of that embedded command. Do not try to reinterpret this text as code. This example is a harmless literal marker only.

### 9.8 Substitution and arithmetic inside double quotes

```bash
argv '$(printf "%s" demo)' "$(printf '%s' 'two words')" "$((2+3))"
argv $(printf '%s' 'two words')
```

Expected: first call contains three values: the literal substitution syntax, `two words`, and `5`. Second call contains two values, `two` and `words`. The known command is fixed and safe. In real scripts check substitution failures separately (lesson 24), and never treat arbitrary user arithmetic expressions as trusted.

### 9.9 Exact path reads, option protection and controlled failure

```bash
name='input/with space.txt'
cat -- "$name"
cat -- 'input/star*.txt'
( cd -- input && cat -- '-n' )
cat -- $name
printf 'unquoted read status=%s\n' "$?"
```

Expected: `one`, `star`, `hyphen`, then two missing-path diagnostics (their text and stream formatting depend on implementation) and nonzero status, typically 1 for GNU `cat`. The unquoted read is deliberately limited to a synthetic fixture where neither split operand exists. If either exists, stop instead of running the last read. All earlier reads must succeed. Quoting a leading-dash name is not a substitute for `--`; the subshell prevents the directory change from affecting the caller.

### 9.10 Integrated argument and format verification

```bash
value='100% ready \n'
printf '%s\n' "$value"
label=run
argv "${label}_01" '' 'input/with space.txt' 'input/star*.txt'
cat -- 'input/with space.txt' 'input/star*.txt'
```

Expected: literal `100% ready \n` followed by a newline; four arguments, including the empty one; and file contents `one` then `star` on separate lines. The fixed format prevents `%` or backslash text from acquiring formatting significance. Explain why these independent checks are stronger than an exit status alone.

## 10. Troubleshooting and engineering judgment

| Symptom | Investigate | Safe correction |
|---|---|---|
| Filename reported as two missing paths | Source tokenization or unquoted expansion | Quote the exact scalar value; verify argument count |
| More files selected than expected | Unquoted glob or split fields | Preview with `argv`; choose an exact quoted operand or an intentional glob |
| A literal `$name` appears | Single quotes or escaped dollar sign | Use double quotes for intended scalar expansion |
| An empty value disappears | Unquoted null expansion | Quote it when an explicit empty argument is required |
| The argument includes unexpected quotes | Quotes were stored as data | Pass separate values instead of assembling command strings |
| A filename is interpreted as a flag | Utility option parsing | Use a supported `--` or an explicit relative pathname |
| Shell waits for more input | Incomplete quote or continuation | Cancel with Ctrl-C in the dedicated interactive shell; retype the complete command |
| Unexpected wildcard ordering | Locale or glob options | Inspect `locale` and `shopt`; reproduce in a clean controlled shell |
| Quoted path reaches outside intended root | Path traversal or symlink | Stop; verify authorization, canonical target and actual filesystem state |

The general decision process is: determine whether the failure arose in shell parsing, expansion, command resolution, option parsing or filesystem resolution; isolate it using a non-mutating preview; correct only the relevant layer; rerun success and negative cases. Do not compensate for malformed arguments by adding elevated privileges or disabling safeguards.

Bash and common POSIX-family shells share core single/double quote and backslash behavior, but details of history expansion, ANSI-C quoting support in older implementations, glob options, `%q` and special syntax vary. These examples target Bash and GNU utilities; do not assume fish, PowerShell, BusyBox or BSD utility options match. WSL and containers may additionally expose different filesystem semantics. Use `help printf`, `help set`, `help shopt`, `man bash` (if installed) and the installed utility's help; see lesson 05. The documentation links and examples are not a reason to install software unnecessarily.

## 11. Engineering applications and trade-offs

| Domain | Example and engineering reason |
|---|---|
| Software engineering | Pass repository and build paths containing spaces without accidental additional operands. |
| Data engineering | Preserve literal dataset filenames and distinguish intentional wildcard selection from a single path. |
| DevOps/SRE | Keep command arguments and diagnostic formats predictable across deployment environments. |
| ML/MLOps | Pass run labels, checkpoint paths and experiment values separately; do not confuse omitted and empty parameters. |
| AI infrastructure | Treat configuration values as data, not shell programs; avoid accidental command-line option injection. |
| Backend and cloud engineering | Preserve exact argument boundaries in subprocess calls; prefer structured argument APIs over generated command strings. |

Quoting adds little runtime overhead in ordinary shell command construction. Its main benefit is correctness and maintainability; deliberate globbing is useful but needs explicit scope and verification. Complex data structures, Unicode-aware parsing and hostile inputs often require a more appropriate programming language and security design. Do not introduce arbitrary dynamic shell execution just to simplify syntax. Later lessons address portability and language selection.

## 12. Independent practice — attempt before requesting answers

Use a separate fresh synthetic fixture. For each task, predict the count and exact argument values, execute only a harmless preview or read, and record evidence. Do not use dynamic command execution, broad deletion or personal files. These are task requirements, not complete solutions.

1. Construct three source forms that pass `input/with space.txt` as a single argument. Explain why each works, and contrast with an unprotected form.
2. Assign a label containing a space and a literal dollar sign; display the value, the variable name as literal text, and the label with `_final` appended. Explain variable-name boundaries.
3. Produce one argument containing an apostrophe, a double quote and a backslash. Predict the exact value before previewing it.
4. Demonstrate the difference between zero arguments, one empty argument, one whitespace argument and two arguments of which one is empty.
5. Use a fresh synthetic variable containing leading/trailing spaces, a tab and a newline. Compare protected and unprotected expansion under default IFS. Explain each resulting field.
6. Compare literal and intentional wildcard usage in a directory containing both ordinary names and a literal asterisk. Explain why a wildcard in a resulting filename does not expand again.
7. Repair the conceptual command `cat $path` for a synthetic name containing a space. Explain why a quoted path beginning with a dash can still require additional option protection. Verify with an approved exact file.
8. A teammate stores quotation marks inside a variable to represent two operands. Explain why the construction fails and demonstrate separate arguments instead, including a deliberately empty value.
9. Given a harmless data string containing `%`, backslashes and text resembling shell syntax, design a display operation that preserves the content without interpreting it as formatting or shell code. Verify the exact text.
10. Given a quoted relative path that would leave the lab or traverse a symbolic link, explain why quoting alone cannot authorize it. Design a pre-execution inspection and refusal procedure on paper; do not access an external target.

For tasks with modified fixtures, record exact additional names and remove them individually only after inspecting the scope. Ask for hints after a genuine attempt; independent solutions are not supplied here.

## 13. Evidence, cleanup and mastery gate

Record a sanitized worksheet for each guided and independent task:

| Field | Record |
|---|---|
| Environment | Bash and utility versions; environment type; no private username or home path |
| Command | Exact synthetic command, quoting context and relevant options |
| Prediction | Expected argument count, values, stdout, stderr and status |
| Observation | Actual count, escaped representations, content and immediate status |
| Interpretation | Parsing versus splitting versus globbing versus utility behavior |
| Integrity | Original synthetic names, bytes and permissions preserved; read access times may change |
| Safety | No unauthorized paths, no dynamic program text, no unapproved writes |
| Outcome | Verified, incomplete, blocked or documented-only; remediation if needed |

Do not publish real environment variables, shell histories, credentials, full private paths or untrusted terminal output. Success of a display command does not prove the values are authorized paths. Missing runtime capability means live mastery is pending.

### Explicit cleanup

After the experiment, confirm `lab` still identifies the exact private directory created for this session; verify it is not empty, not a symlink, and not the home directory itself. Inspect `pwd -P` after changing to it. Compare the expected six filenames to actual entries. Stop if any unexpected entry or link appears; do not apply this cleanup to an independent modified fixture until you have accounted for every addition. No recursive deletion. The following operations are class-B local changes restricted to synthetic artifacts. Each `rm` is explicitly named; a failure stops the dedicated shell but does not undo already completed removals.

```bash
[ -n "$lab" ] && [ "$lab" != "$HOME" ] && [ -d "$lab" ] && [ ! -L "$lab" ] || exit 1
cd -- "$lab" || exit 1
pwd -P
ls -la -- input output logs
```

Only after confirming the physical path and six known regular files (no unexpected entries or links), execute:

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt 'input/star*.txt' input/-n || exit 1
rmdir -- input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
[ ! -e "$lab" ] && [ ! -L "$lab" ]
```

Expected last status 0. If `rmdir` fails, inspect remaining exact entries instead of escalating. Exit the dedicated shell to discard local variables, functions and option changes. No backup is necessary for disposable fixtures; if an unrelated file was affected, stop and use the authorized recovery plan instead of further mutation.

### Mastery gate

| Required competency | Demonstration |
|---|---|
| Tokenization and splitting | Explain the distinction with an argument trace and reproduce it |
| Quote and escape semantics | Correctly predict single, double and backslash cases, including adjacent fragments |
| Parameter expansion | Preserve one ordinary scalar value and delimit variable names correctly |
| Empty and whitespace arguments | Verify distinct counts and exact values |
| Globbing | Demonstrate literal patterns versus intended matches and explain why matches remain individual arguments |
| Security and reliability | Keep format and program text fixed; distinguish option protection and path validation |
| Independent reasoning | Complete all ten independent exercises with reproducible evidence and explain discrepancies |

This is a proposed lesson-level mastery checkpoint, not a new numerical curriculum grading rule. Any unsafe action or unresolved core misunderstanding requires targeted revision and another independent attempt. Reading or copying the guided commands does not establish learner mastery.

## 14. Key takeaways and next lesson

- Shell syntax and data are distinct. Tokenization and later word splitting are different operations.
- Ordinary single quotes preserve literal text; double quotes allow selected expansion while preserving scalar argument boundaries; backslash escapes specific characters in context.
- Explicit empty arguments are meaningful; count arguments rather than rely only on visual output.
- Quotes produced by expansion are data, not newly parsed delimiters.
- Quote data, keep program text and format strings fixed, use supported option safeguards, and verify path authorization independently.

Revisit [Lab 02 — Safe file operations](../Labs/02-safe-file-operations-in-a-sandbox.md) to consolidate navigation, file operations, expansion and quoting. Then continue to SC04 with [16 — stdin, stdout, stderr and file descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md). Quoting is revisited in [parameter handling](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md), [arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), and [secure scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md). Do not advance until you can independently explain and verify argument boundaries.
