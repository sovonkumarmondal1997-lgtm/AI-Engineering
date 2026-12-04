# 28 — printf, echo, read, and Terminal Input

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`

## 1. Purpose and learning objectives

A dataset-preparation command asks an operator to choose a mode, reads a label containing spaces, and prints a summary that another program consumes. An empty response might mean the operator pressed Enter; a failed read could mean input ended. A label containing `%s` must remain data, not become a formatting instruction. Reliable command-line interfaces make each of these distinctions explicit.

By the end of this lesson, you should be able to:

- Explain how Bash builtins receive arguments, read input and produce output.
- Use a fixed `printf` format with string, integer, width, precision and escape directives.
- Explain why `echo` is suitable for simple known messages but less predictable for arbitrary data.
- Read a complete text line with `IFS= read -r`, and explain separately what `IFS=` and `-r` accomplish.
- Distinguish an empty line, EOF, partial input and a successful nonempty response using status and value together.
- Use Bash's `read -p` prompt in a terminal, and keep results separate from diagnostics.
- Validate a response against a small allowlist before selecting an authorized operation.
- Demonstrate predictable output, safe handling of literal metacharacters, bounded input tests and controlled failure recovery.

Scope: small synthetic text inputs and local CLI interaction. No credentials, real datasets, arbitrary command execution, production log ingestion or terminal-mode changes. Full script construction, loops, functions, secure scripting and recovery of terminal settings belong to subsequent lessons.

## 2. Prerequisites and study method

| Prior lesson | Knowledge reused |
|---|---|
| [03 — Terminal and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal versus shell and terminal devices. |
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands and immediate status capture. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Inspect local builtins and external utilities. |
| [09 — Temporary workspaces](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fixtures. |
| [13 — Command discovery](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Builtin versus external executable. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve arguments and literal text. |
| [16 — Standard streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Input, output and diagnostics. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | File input, here strings and noclobber. |
| [18 — Pipelines](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | Stream composition and subshell awareness. |
| [19 — Exit status](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Guard dependent actions. |
| [20 — Variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Shell variable assignment and process scope. |
| [24 — Substitution and arithmetic](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture counts and validate numeric values. |

The original roadmap requires 15–17 and 20. Other links are reuse points. Follow the Stage 0 terminal/I/O foundations and Stage 1 overview safety policy; complete [lesson 02](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) before running examples. Small `if` and `case` recipes are introduced only to guard a read or select a known mode; their full treatment is deferred.

For each example, predict the source, input bytes, argument values, output bytes, status and permitted side effects. Run in a fresh fixture, compare evidence and explain differences before proceeding. All example results are **expected** or **illustrative**, not observations from your computer.

## 3. Mental model — input, data and formatting

A terminal emulator normally sends keyboard input through a pseudo-terminal (PTY). The kernel terminal interface may buffer a line, handle editing characters and echo typed characters. Bash or its builtin reads the resulting bytes. When input comes from a regular file or pipe, the terminal's keyboard and display rules do not apply to that input. The terminal's echo of keystrokes is distinct from the `echo` shell command.

```text
keyboard -> terminal emulator -> PTY / terminal line discipline
                                           |
file or pipe ---- alternative ----------> fd 0 (stdin)
                                           |
                                    Bash read builtin
                                           |
                                     shell variable
                                           |
             validation -> fixed format + quoted argument
                                           |
                                     printf builtin
                                     /           \
                              fd 1 result      fd 2 diagnostics
                                  (via explicit redirection)
```

`read` is a builtin because it can assign variables in the shell execution context that invoked it. An ordinary external executable cannot assign a parent shell variable merely by changing its own memory. A subshell can assign its own variables but does not propagate those changes back. `printf` and `echo` are commonly builtins, and external utilities with the same names may also be installed. Resolve the actual implementation before assuming its flags or output.

There are three independent interpretation layers:

1. **Shell syntax:** the parser and expansions build words and arguments. Quoting protects argument boundaries.
2. **Utility grammar:** `printf` interprets its format operand; `read` interprets its options and separators.
3. **Application policy:** a response can be well-formed but unauthorized. A mode or path must still be validated.

For example, a quoted variable containing the characters `%s` is one shell argument; if passed as the format it is still a directive. If passed as data to a fixed `%s` format it is printed literally. Neither a prompt nor a successful read proves the response is authorized.

## 4. printf — predictable formatted output

### 4.1 Format and arguments

The common syntax is `printf FORMAT [ARGUMENT ...]`. A format combines literal text, backslash escapes and percent conversions. Unlike `echo`, `printf` does not automatically add a newline. The first argument is the format, not automatically a data item. Use a developer-controlled format beginning with a normal character or `%`; Bash and external implementations support different options (Bash also accepts `-v`).

| Format element | Interpretation | Example result |
|---|---|---|
| `%s` | String | `demo sample` |
| `%d` | Signed decimal integer output | `3` |
| `%06d` | Minimum width six, zero padded | `000003` |
| `%8s` | Minimum width eight, right aligned | `    test` |
| `%-8s` | Minimum width eight, left aligned | `test    ` |
| `%.3s` | At most three bytes for ordinary Bash `%s` in the C locale | `sam` from `sample` |
| `%.2f` | Floating output with two fractional digits | `1.25` from `1.25` in C locale |
| `%%` | Literal percent sign, consumes no data argument | `%` |
| `%b` | Interpret backslash escapes in the supplied argument | `a\nb` written as two lines when the argument contains one backslash followed by n |
| `%q` | Bash diagnostic representation quoted for shell reuse | `demo\ sample` is one possible representation |

For a format `name=%s count=%d\n`, the first argument supplies the name and the second the count. The `\n` in the format supplies a line terminator. A width is a **minimum**, not a maximum. String precision can truncate data; byte counts and displayed column widths are not generally equivalent for Unicode. Floating formatting is presentation, not an exact decimal-arithmetic engine. Locale may alter numeric formatting; use `LC_ALL=C` when the output contract requires it.

A fixed-format command may reuse its format to consume additional operands. Missing operands can silently become empty strings or zero. Therefore, a successful exit status alone does not prove the record has the intended fields. Count arguments and validate values before generating structured records.

### 4.2 Escapes and literal data

| Escape in trusted format | Effect |
|---|---|
| `\n` | Line feed (LF) |
| `\t` | Horizontal tab |
| `\\` | Literal backslash |
| `\r` | Carriage return; may reposition a terminal cursor |
| `\b` | Backspace; terminal presentation may change |

Only LF, tab and literal backslash are used in guided output experiments. Do not emit arbitrary control bytes to a terminal. With `printf '%s\n' "$value"`, a value containing the two characters backslash and n stays that way. With `%b`, those characters are interpreted; escape sequences may even terminate output or generate control bytes. Reserve `%b` for deliberately trusted escape-containing data, not arbitrary user input.

### 4.3 Numbers, errors and security

Bash `printf` numeric conversions parse their argument as a numeric constant (including base conventions such as octal). For example, the string `010` used with `%d` is interpreted as eight, not ten. Invalid numbers can produce a diagnostic and nonzero status **after output has already been generated**. For a decimal quantity from an operator, reuse the bounded decimal validation in lesson 24 before numeric conversion. Use `%s` for identifiers such as `007` whose leading zeros are meaningful. Do not treat the formatted result as proof the input was valid.

Never use an uncontrolled value as the format operand. The unsafe form `printf "$input"` is shown here only for recognition, not execution. It allows percent directives and escapes to be interpreted; in Bash some directives (such as `%n`) can have effects on variables. A fixed `%s` format avoids this interpretation but is not a complete sanitizer: real newline, tab or terminal-control characters in a value are still data that can corrupt logs or affect display. Restrict/encode untrusted data according to the destination protocol. Never feed output back into `eval`, `source` or `bash -c` as generated code. `%q` is a Bash debugging representation, not JSON encoding or authorization.

Bash `printf -v NAME FORMAT ...` assigns formatted output to a fixed writable variable instead of writing it to stdout. This differs from command substitution, which removes trailing newlines. Do not let untrusted input select variable names. For learning, use fixed names and synthetic data.

## 5. echo — simple messages, implementation differences

`echo` usually joins its arguments with spaces and adds a newline. Use it for a known simple literal such as `echo 'hello'`. Option-like text and backslash-containing text are less predictable. Bash's builtin supports `-n`, `-e` and `-E`; its `xpg_echo` setting affects escape interpretation. GNU external echo and other shells may implement different defaults. `--` is not a reliable universal end-of-options marker for echo.

| Need | Recommended form |
|---|---|
| Known simple literal | `echo 'hello'` or `printf '%s\n' 'hello'` |
| Arbitrary string, including `-n` | `printf '%s\n' "$value"` |
| Explicit newline-free prompt | `printf '%s' 'Mode: ' >&2` |
| Stable numeric formatting | Fixed `printf` numeric format with validated value |
| Debug argument boundaries | Bash `printf '<%q>\n' "$value"` for known synthetic values |

`type -a printf echo read`, `help printf`, `help echo`, `help read`, `man printf` and `man echo` help distinguish providers. `man printf` can document an external utility or a C library function depending on section selection; use `man 1 printf` for the utility. `read` in this lesson is the Bash builtin. Quoting a value does not prevent the target utility from recognizing its own options.

## 6. read — from input to a shell variable

### 6.1 The whole-line contract

`read` normally consumes one line from stdin, removes its terminating newline and assigns the result to one or more named variables. Default splitting uses `IFS` and backslash handling. With a single ordinary name, surrounding default IFS whitespace is removed; the last name receives remaining fields. Without `-r`, backslash can escape the next character, and a backslash-newline pair can continue the logical line. To preserve an ordinary text line:

```text
IFS= read -r line
 |       |    |
 |       |    fixed destination variable
 |       disable backslash processing
 disable field splitting / trimming for this read
```

`IFS=` is a temporary empty value for this invocation in ordinary Bash; do not globally change IFS. `-r` preserves literal backslashes. These controls are independent. The newline delimiter itself is removed; ordinary Bash variables cannot represent NUL bytes and Bash `read` normally skips NULs (with exceptions for delimiter handling). This is a text interface, not a general binary transport. Input may contain control characters or be very large; the exercises use small trusted text fixtures only.

### 6.2 Options and input state

| Form | Purpose and limitation |
|---|---|
| `IFS= read -r line` | Read one whole ordinary text line into `line`. |
| `read -r first rest` | Split fields using the active IFS, assigning the remainder to the last name. |
| `IFS= read -r -p 'Mode: ' mode` | Bash prompt without newline, displayed when input is a terminal. |
| `IFS= read -r -t 5 line` | Bash timeout for a terminal, pipe or similar input; not a regular-file timeout. |
| `IFS= read -r -e line` | Bash Readline editing for terminal input; keybindings vary. |
| `read -r` | Without a name, Bash uses `REPLY`; use explicit names here. |

Bash also has `-s`, which suppresses terminal input echo when reading from a terminal. It does not encrypt or protect the assigned value from logging, tracing, process access or application disclosure. It is not exercised here; never type secrets into these labs. Do not change terminal settings to simulate a problem.

| Input condition | Typical Bash outcome for a simple writable `line` variable |
|---|---|
| `abc` followed by LF | Status 0; value `abc` |
| LF alone | Status 0; value empty |
| EOF before any bytes | Nonzero; empty value in the ordinary tested case |
| `abc` followed by EOF without LF | Nonzero; partial value `abc` may have been assigned |
| Timeout before complete line | Status greater than 128; partial input may be available |
| Invalid descriptor or assignment error | Nonzero; diagnose rather than assume EOF |

Check status immediately or use `if IFS= read -r line; then ...`. A nonzero status is not automatically an EOF diagnosis. For a file format requiring newline-terminated records, reject an incomplete final record; for a format that permits an unterminated final record, deliberately handle the partial value. General record-reading loops are deferred. Never silently treat partial input as a complete validated response.

In a typical canonical terminal, pressing Enter submits a line (often converted to LF). Ctrl-D on an empty pending line commonly causes the waiting read to receive EOF; it is not the insertion of a literal EOF byte. With pending text it can deliver buffered text instead. Terminal settings vary. Do not press Ctrl-D at an ordinary shell prompt for this exercise: it may exit the shell. At a waiting `read` prompt use only the indicated key; if uncertain use the file-based tests instead. Ctrl-C commonly interrupts foreground work. Recovery is lesson 29.

### 6.3 Prompting, validation and scope

A Bash `read -p` prompt is written to stderr when stdin is a terminal; redirected input suppresses that prompt. An explicit `printf '%s' 'Mode: ' >&2` followed by `IFS= read -r mode` is a portable-style alternative (it displays the prompt even for redirected input unless you add an explicit terminal check). Keep prompts, diagnostics and machine-readable results on separate streams. A pipeline normally executes Bash stages in subshells, so `printf ... | read ...` does not normally leave the value in the parent. Bash `lastpipe` is an exception under suitable conditions. Use redirection into `read` when you need the variable in the current shell.

A robust CLI first checks the read status, then validates the complete value against its expected grammar, then selects a fixed known operation. An empty input is not automatically a default; define that policy. Avoid dynamic command names, untrusted paths, shell fragments and format strings. The integrated exercise uses only two literal mode names and fixed authorized paths. It validates the decoded text value, not the original byte stream: Bash can discard NULs, and terminal line processing can transform input. Do not use this recipe to authenticate an arbitrary binary or hostile input stream. The recipe explicitly disables case-insensitive matching inside the subshell so mode spelling is exact. The `case` syntax is a supervised preview: each pattern selects a branch, `;;` terminates it, `*` handles all remaining values. Full branching and loops come later.

## 7. Laboratory admission and standard fixture

Use an authorized Linux normal-user Bash session following lesson 02. Confirm `id -u` is not 0, confirm HOME is the approved real Linux home (not a symlink or host share), and inspect `type -a printf echo read`. Prefer a fresh dedicated Bash without personal startup files (see lesson 22); do not load untrusted configuration. Verify ordinary default shell behavior (no `errexit`, nounset or lastpipe surprises); the controlled examples explicitly set options where needed. Use the C locale for reproducible ASCII formatting. Stop on unexpected output, a failed setup command, a symlink, or an unapproved location. For interactive exercise 10, ensure `test -t 0` and `test -t 2` succeed; otherwise use the documented redirected-input alternative. Never type real credentials, personal paths or arbitrary pasted terminal escape sequences. Do not install packages or use root.

For each experiment independently, create the standard workspace:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Check the new path physically and proceed only on success. Create the fixture:

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Check each result. The workspace is a safety convention, not a sandbox for arbitrary code. Each guided block is independent; run once in a fresh fixture. Only the named files below may be created. The initial synthetic inputs must not be overwritten. Optional external `echo`/`printf` comparison requires `/usr/bin/echo` and `/usr/bin/printf`; if unavailable record a documented-only result. No package changes are required.

## 8. Guided practical experiments

### Experiment 1 — Roadmap baseline

Predict exact output including spaces and the literal backslash. The fixture path is new, so this one write is authorized.

```bash
printf 'name=%s count=%d\n' 'demo sample' 3
printf '  back\\slash  \n' > input/line.txt
IFS= read -r line < input/line.txt
printf '<%s>\n' "$line"
echo 'hello' || :
```

Expected:

```text
name=demo sample count=3
<  back\slash  >
hello
```

`echo 'hello' || :` is the original roadmap example: `:` succeeds if the echo fails, so it is not a failure-propagating pattern. Inspect the read and write status separately when collecting evidence. `input/line.txt` is 15 bytes: two spaces + four letters + one backslash + five letters + two spaces + LF. `line` is 14 ASCII characters without LF.

### Experiment 2 — Width, precision and repeated formats

```bash
(
    export LC_ALL=C
    printf '<%8s>\n<%-8s>\n' 'test' 'test'
    printf 'id=%06d short=%.3s ratio=%.2f progress=100%%\n' 3 sample 1.25
    printf '[%s]\n' alpha beta gamma
    printf 'missing=<%s> count=%d\n'
)
```

Expected:

```text
<    test>
<test    >
id=000003 short=sam ratio=1.25 progress=100%
[alpha]
[beta]
[gamma]
missing=<> count=0
```

The last example intentionally supplies no data. The format still produces fields; this is why a plausible output line cannot establish the presence of inputs. The fixed ASCII field widths are eight characters, excluding delimiters.

### Experiment 3 — Fixed formats and literal data

```bash
value='label=%s; $(not-executed) \n *'
printf '<%s>\n' "$value"
printf '%s\n' '-n'
printf '%s\n' 'a\nb'
printf '%b\n' 'a\nb'
printf -v captured '%s\n' 'demo'
printf 'length=%d\n' "${#captured}"
```

Expected:

```text
<label=%s; $(not-executed) \n *>
-n
a\nb
a
b
length=5
```

The harmless text that resembles shell syntax is never evaluated. The `%b` operand is a deliberately trusted literal. The variable `captured` retains LF as its fifth character; command substitution would remove it. No unsafe format is executed.

### Experiment 4 — echo implementation comparison

```bash
(
    shopt -u xpg_echo
    builtin echo 'a\nb'
    builtin echo -e 'a\nb'
    shopt -s xpg_echo
    builtin echo 'a\nb'
    printf '<%s>\n' 'a\nb'
    if test -x /usr/bin/echo && test -x /usr/bin/printf; then
        env -u POSIXLY_CORRECT /usr/bin/echo 'a\nb'
        /usr/bin/printf '<%s>\n' 'a\nb'
    else
        printf '%s\n' 'external comparison unavailable'
    fi
)
```

Expected for ordinary non-POSIX Bash and GNU external echo with the indicated environment:

```text
a\nb
a
b
a
b
<a\nb>
a\nb
<a\nb>
```

If the external branch is unavailable, its two final lines are replaced by the fallback message. Different implementations may produce different results; record version and actual output. The `shopt` changes occur only inside the subshell. No personal configuration is modified.

### Experiment 5 — Isolate IFS from backslash handling

```bash
(
    IFS=$' \t\n'
    printf '  back\\slash  \n' > input/line.txt
    read ordinary < input/line.txt
    read -r raw < input/line.txt
    IFS= read preserved_spaces < input/line.txt
    IFS= read -r complete < input/line.txt
    printf 'ordinary=<%s>\nraw=<%s>\nspaces=<%s>\ncomplete=<%s>\n' \
        "$ordinary" "$raw" "$preserved_spaces" "$complete"
)
```

Expected:

```text
ordinary=<backslash>
raw=<back\slash>
spaces=<  backslash  >
complete=<  back\slash  >
```

`$' \t\n'` is Bash ANSI-C quoting and sets the usual whitespace delimiters in this private subshell. Only the last form preserves both types of information. Inspect the unchanged input file separately.

### Experiment 6 — Field reading versus whole-line reading

```bash
(
    IFS=$' \t\n'
    read -r first rest <<< 'alpha beta gamma'
    printf 'first=<%s> rest=<%s>\n' "$first" "$rest"
    IFS= read -r whole <<< 'alpha beta gamma'
    printf 'whole=<%s>\n' "$whole"
    IFS=: read -r key value <<< 'mode:preview'
    printf 'key=<%s> value=<%s>\n' "$key" "$value"
)
```

Expected:

```text
first=<alpha> rest=<beta gamma>
whole=<alpha beta gamma>
key=<mode> value=<preview>
```

A here string supplies a newline after its value. The final example is a deliberately simple two-field record, not a general CSV, JSON or delimiter-escaping parser. Validate field count and grammar when designing real formats.

### Experiment 7 — Empty line, EOF and partial record

```bash
printf '\n' > input/empty-line.txt
: > input/empty-file.txt
printf '%s' 'partial' > input/partial.txt
IFS= read -r line < input/empty-line.txt
status=$?
printf 'empty-line status=%d value=<%s>\n' "$status" "$line"
IFS= read -r line < input/empty-file.txt
status=$?
printf 'empty-file status=%d value=<%s>\n' "$status" "$line"
IFS= read -r line < input/partial.txt
status=$?
printf 'partial status=%d value=<%s>\n' "$status" "$line"
```

Expected in the admitted Bash environment:

```text
empty-line status=0 value=<>
empty-file status=1 value=<>
partial status=1 value=<partial>
```

Run without `errexit`; the two failed reads are intentional and immediately inspected. The three inputs contain one, zero and seven bytes respectively. Status distinguishes the two visually empty values. Do not accept the third as a complete newline-terminated record.

### Experiment 8 — Assignment scope and pipeline boundary

```bash
(
    shopt -u lastpipe
    line=parent
    printf '%s\n' 'from pipeline' | IFS= read -r line
    printf 'after-pipe=<%s>\n' "$line"
    IFS= read -r line < input/sample.txt
    printf 'after-redirection=<%s>\n' "$line"
)
```

Expected:

```text
after-pipe=<parent>
after-redirection=<alpha>
```

The pipeline's `read` succeeds in a separate execution context, but that context's assignment is lost when it finishes. The redirected `read` runs inside the enclosing subshell and changes its variable. The remaining two lines are not assigned by this one read. Reopening the file later starts from the beginning.

### Experiment 9 — Prompts and numeric conversion failures

```bash
(
    IFS= read -r -p 'This prompt is suppressed: ' line < input/sample.txt
    printf 'line=<%s>\n' "$line"
    printf 'octal=%d\n' 010
    printf 'identifier=%s\n' 007
    printf 'number=%d\n' 'invalid' > output/number.txt 2> logs/number.err
    status=$?
    printf 'conversion-status=%d\n' "$status"
    cat -- output/number.txt
    if test -s logs/number.err; then
        printf '%s\n' 'diagnostic-present'
    fi
)
```

Expected on Bash 5.2 in the C locale:

```text
line=<alpha>
octal=8
identifier=007
conversion-status=1
number=0
diagnostic-present
```

The diagnostic text itself is implementation-dependent. Do not publish `output/number.txt` as valid numeric output: conversion failed despite producing bytes. The read prompt is absent because stdin is a regular file. Use only the literal invalid test token; do not experiment with arbitrary arithmetic expressions or uncontrolled formats.

### Experiment 10 — Integrated validated CLI workflow

This is a small guarded interactive recipe, not a production script. Confirm your working directory and the terminal preflight. Paste only the complete parenthesized block, wait for the prompt, and then type the synthetic response `summary` followed by Enter. Do not paste the response together with the program. If no terminal is available, save the exact block as a new private text file `output/demo-cli.bash` using a quoted here document (lesson 17), inspect and syntax-check it with `bash -n`, then use `printf '%s\n' summary | bash --noprofile --norc output/demo-cli.bash` in the admitted environment with `BASH_ENV` unset. This redirected-input alternative does not prove terminal behavior. The helper file is optional and included in cleanup.

```bash
(
    shopt -u nocasematch
    if IFS= read -r -p 'Mode [preview/summary]: ' mode; then
        case "$mode" in
            preview)
                cat -- input/sample.txt || exit "$?"
                ;;
            summary)
                count=$(wc -l < input/sample.txt) || exit "$?"
                set -o noclobber
                printf 'mode=summary\nrecords=%s\n' "$count" > output/summary.txt || exit "$?"
                cat -- output/summary.txt || exit "$?"
                ;;
            *)
                printf '%s\n' 'Invalid mode; choose preview or summary.' >&2
                exit 2
                ;;
        esac
    else
        printf '%s\n' 'Input ended or read failed; no action.' >&2
        exit 3
    fi
)
```

After the prompt, expected stdout for `summary` (the terminal may also echo typed keys):

```text
mode=summary
records=3
```

The summary is 23 bytes (`mode=summary` + LF = 13; `records=3` + LF = 10). Its source has three newline-terminated records. `preview` emits only the original three lines, with no summary file. Invalid or empty mode exits 2 and writes a diagnostic only. EOF before a complete response exits 3; partial text is not accepted. Missing source causes failure and no new summary. A preexisting ordinary summary file triggers noclobber refusal, preserving it. All statuses apply to the parenthesized block; capture `$?` immediately afterward. For a repeat-write test reuse only the intentionally generated summary and rerun the block with `summary`, then verify that its bytes and identity are unchanged. Otherwise use fresh fixtures per branch. No arbitrary path, command or format comes from the input.

If testing Ctrl-D, do it only at the waiting read prompt with no pending text; if that is uncertain, use empty redirected input instead. Do not press it at the shell prompt. The prompt does not appear in stdout redirected to a result file, and prompts are suppressed for the pipe alternative. In real applications, define TTY/non-TTY policy explicitly and use a structured serializer for nontrivial data. A write can fail after creating partial output; noclobber prevents a class of overwrites, not transactional publication. The example is scoped to a private trusted directory without concurrent writers or symlinks.

## 9. Troubleshooting, compatibility and safety

| Symptom | Likely mechanism | Safe verification or response |
|---|---|---|
| Spaces disappear | Default IFS trimming or unquoted expansion | Compare delimited output from the two independent read options. |
| Backslashes disappear | Missing `-r` or deliberate `%b` interpretation | Read with `IFS= read -r`; display using fixed `%s`. |
| Literal `-n` is missing | Echo treated it as an option | Use fixed `printf` format. |
| No newline after message | Format omitted LF or echo option | Add `\n` explicitly where the protocol requires it. |
| Input is empty | Empty line, EOF or error | Check read status and input source; do not guess. |
| Prompt is absent | Input redirected or prompt on stderr | Verify terminal descriptors and capture streams separately. |
| Parent value unchanged | Read happened in a pipeline subshell | Use redirection into current shell; don't rely on lastpipe. |
| Numeric result unexpected | Numeric-base or conversion failure | Check status; preserve IDs as strings; validate decimal input first. |
| Log contains broken records | Data contains delimiters/control bytes or incorrect format | Validate or serialize for the log schema; don't print untrusted controls. |
| Read appears stuck | Waiting for delimiter or data | Check source; for controlled terminal/pipe reads consider a bounded timeout. Interrupt only your own foreground operation. |

The portable-style core is fixed-format `printf`, `IFS= read -r NAME`, and explicit redirection. Bash features such as `read -p/-t/-e`, `printf -v`, `printf %q`, `shopt` and here strings are not a universal POSIX shell baseline. Even where another shell implements some, compare its manual. Locale, terminal settings, shell startup and utility versions can affect outputs. Avoid relying on `echo -e` or `echo --` for portability. `read -t` is not a general cancellation policy; ensure data size and time budgets at the application boundary. Do not intentionally switch off terminal echo or change line discipline here.

## 10. Engineering applications and trade-offs

| Engineering context | Useful pattern | Limitation / decision |
|---|---|---|
| Dataset preparation | Whole-line read for synthetic labels containing spaces | For arbitrary filenames use a filename-safe protocol; newline-delimited input is insufficient for all Linux filenames. |
| ML experiment metadata | Fixed string and validated integer formats | Prefer explicit structured formats for nested metadata; no automatic escaping by `%s`. |
| CI/CD and reproducible tests | Redirect inputs, compare stdout/stderr and exit status independently | Avoid waiting for interactive input in automation; set explicit noninteractive policy. |
| AI service operations | Allowlist a local diagnostic mode before any action | Successful prompt/validation does not grant authorization to production resources. |
| Human-readable status | Fixed format with widths and precision | Unicode display width and terminal rendering may differ; never truncate data silently. |
| Security-aware tooling | Treat input as data, avoid eval and uncontrolled formats | Real credentials require dedicated secret-management mechanisms; hidden input alone is insufficient. |

Example contract: a synthetic pipeline consumes `records=3` plus LF. A prompt on stdout would introduce unexpected bytes. Printing the prompt to stderr preserves the output contract; checking the exit status prevents a failed run's partial result from being accepted. For ten successful three-record batches, the count is 30; a pretty status line is not evidence the batches actually completed. Verify source, record schema, status and downstream interpretation separately.

## 11. Independent practice (attempt before consulting guided examples again)

Use a fresh fixture per task, small synthetic values and no personal data. Record predictions before execution. No full solutions are supplied.

1. Format a synthetic model name containing two spaces and a numeric run count with a minimum width of five; verify exact delimiter placement.
2. Produce a literal percent sign, a tab-separated pair of known ASCII values and one LF. Predict the bytes and verify with a read-only byte-counting command.
3. Compare the behavior of a fixed string format and a trusted escape-interpreting format for a synthetic backslash-containing value; explain why arbitrary input belongs only in the former.
4. Compare two available echo providers or settings for option-like and backslash-containing literals. If a provider is missing, record that limitation, not a live pass.
5. Build a new private line fixture containing leading and trailing spaces, a backslash and two internal spaces. Isolate the effects of each read option and document the preserved value.
6. Create three private text fixtures representing a blank line, an empty file and a nonempty final line without LF. Predict status and value independently, then verify.
7. Demonstrate how field separation differs from whole-line reading with two known delimiters. Explain why your example is not a complete CSV parser.
8. Design a harmless read-and-report workflow that keeps a variable in the desired execution context. Compare with a pipeline version and explain any differences.
9. Design a two-choice CLI for inspecting two preapproved synthetic files. Define valid, invalid, empty and incomplete-response behavior, with distinct result and diagnostic streams. Do not accept arbitrary paths.
10. Develop a noninteractive test plan for task 9, including exact expected output, failure status, absence of unintended output, and an actual terminal test if available. Explain how you would handle timeout and EOF without conflating them.

Name extra independent-practice files explicitly in your notes before creation. Remove only those exact authorized synthetic files after inspection. No wildcard or recursive deletion.

## 12. Evidence, explicit cleanup and mastery gate

For each task record tool/version and shell mode, source/TTY type, command, predicted argument or input bytes, expected status, observed stdout/stderr/status, file inventory and bytes, interpretation and any recovery. Use delimiters and byte counts rather than visual spaces alone. For terminal tests record the synthetic key sequence and observed result without capturing unrelated terminal activity. Redact real home paths, hostnames and user information; do not collect environment dumps, personal history or credentials. A documented fallback is not a live pass.

After recording evidence, remain in the original verified lab and inspect the directory listing (including hidden files). The following cleanup names only files created by the guided recipes. `rm -f` is used solely for these optional known synthetic files (missing names are harmless); do not replace with globs. If unexpected entries or symlinks are present, stop and investigate. Remove independent-practice files only by exact recorded names first. Run:

```bash
rm -f -- input/line.txt input/empty-line.txt input/empty-file.txt input/partial.txt \
    output/number.txt logs/number.err output/summary.txt output/demo-cli.bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
rmdir -- input output logs
cd -- "$HOME" && rmdir -- "$lab"
```

Check each status and stop on failure; do not escalate privileges or use recursive removal. If safe cleanup cannot be verified, retain the private fixture for authorized review.

| Mastery criterion | Required evidence |
|---|---|
| Format control | Predict literal, conversion, repeated-format and missing-operand results. |
| Whitespace and backslashes | Explain and independently demonstrate the two read controls. |
| EOF and error policy | Distinguish empty success from failed/partial read and show intentional handling. |
| Scope and streams | Explain builtin assignment scope, prompt placement and separate results/diagnostics. |
| Safe input contract | Reject invalid responses, preserve literal input, avoid uncontrolled formats and shell evaluation. |
| Practical independence | Complete exercises 1–10 without copying a finished workflow; explain decisions and verify fixture safety. |
| Terminal interaction | Demonstrate a live prompt and a valid/invalid or EOF response in an admitted terminal; otherwise record this gate as pending. |

Pass only when all applicable criteria have demonstrated evidence, no unsafe or unintended modifications occurred, and the learner can explain the failures independently. Reading the lesson or obtaining a plausible line of output does not establish mastery.

## 13. Key takeaways and next lesson

- Use fixed `printf` formats with quoted data; do not confuse shell quoting with format interpretation.
- Use echo for simple known messages; implementation differences matter for option-like and escaped data.
- `IFS= read -r` preserves ordinary text whitespace and backslashes, not the delimiter or arbitrary binary bytes.
- Successful read, nonempty input and valid/authorized response are distinct conditions.
- Separate diagnostic prompts from data, check status, and verify side effects.

Next: [29 — Clear, reset, stty, and terminal recovery](29-clear-reset-stty-and-terminal-recovery.md). It will build on the input and terminal behavior discussed here. Do not deliberately damage terminal settings to prepare for it.
