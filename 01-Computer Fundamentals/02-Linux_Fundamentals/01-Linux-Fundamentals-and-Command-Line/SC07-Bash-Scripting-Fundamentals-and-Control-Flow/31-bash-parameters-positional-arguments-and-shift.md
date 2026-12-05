# 31 — Bash Parameters, Positional Arguments and Shift

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| File | `31-bash-parameters-positional-arguments-and-shift.md` |
| Scheduled position | 32 of 62 (original lesson number 31) |
| Level | Beginner → advanced within foundational argument handling |
| Suggested study effort | 100–140 minutes, plus independent practice and remediation |

## 1. Purpose and learning outcomes

In the previous lesson you created and executed Bash scripts. A script that always prints the same message can be useful, but engineering tools usually need different inputs on different runs. A dataset preparation tool may receive a dataset name and a destination; an experiment launcher may receive an experiment label followed by several options. Rather than editing the script each time, its caller supplies arguments.

This lesson teaches the boundary between the caller and the script. You will learn not just how to retrieve arguments but how to preserve their number, order and exact values, distinguish missing from empty input, apply defaults intentionally, consume arguments without accidentally losing data, and communicate invalid usage with a meaningful exit status. These skills underpin the rest of Bash scripting and eventually reliable command-line interfaces for software, data and AI workloads.

By the end you should be able to:

- Explain parameters, variables, positional arguments and Bash's special parameters.
- Interpret `$0`, `$1`, `$2`, `${10}`, `$#`, `$@` and `$*` in an executed script.
- Predict how quoting and shell expansion affect the arguments reaching a script and a downstream command.
- Preserve whitespace, empty values, literal wildcard characters and leading hyphens when passing data.
- Distinguish an absent parameter, an empty parameter and a nonempty parameter.
- Choose between `${parameter-word}` and `${parameter:-word}` and understand related default, presence and required-value forms.
- Use `set --` in a disposable shell context and apply `shift` with an explicit count guard.
- Validate a small fixed argument contract before side effects; report errors on stderr and return an agreed nonzero status.
- Test a script with zero, one, multiple, ten or more, empty, invalid and unusual arguments; verify both output and status independently.
- Identify scope, security and portability limits without prematurely implementing a general option parser or complex automation system.

## 2. Prerequisites and study sequence

| Earlier lesson | Reuse here |
|---|---|
| [30 — Script execution](30-bash-scripts-shebang-execution-and-arguments.md) | Interpreter selection, script creation, execution versus sourcing, status and working directory. |
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Arguments, options, operands and immediate status capture. |
| [09 — Temporary resources](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private fresh fixture directories. |
| [14 — Expansion and globbing](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Splitting, globbing, argument boundaries. |
| [16 — Standard streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19 — Chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Fixed output/error streams and guarded execution. |
| [20 — Variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [22 — Startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [24 — Expansion](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Variable state, inheritance, clean startup, arithmetic. |
| [28 — printf and read](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md), [43 — Nano and Vim](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Fixed formats, input distinctions and editing. |

Reuse Stage 0 process and runtime knowledge and the admission and safe-command policies of `00-Stage-1-Overview/`. If you cannot yet explain why `"two words"` is a single operand, revise lesson 15 first. If you cannot execute a small script and capture `$?` immediately, revise lesson 30.

Study the conceptual model first, then predict, run a bounded demonstration, compare expected/actual bytes and statuses, explain each discrepancy, and repeat independently. The minimal `[ ... ]`, `if ... fi` and `for ... done` recipes used here are explained only as much as needed for argument processing. Their full language semantics belong to lessons 32–34. Arrays, functions, `getopts`, strict-mode behavior and comprehensive hostile-input handling are later topics.

## 3. Mental model: the argument vector

### 3.1 A parameter is not always a named variable

A shell parameter holds a value. Named shell variables such as `label` are one category. Numeric positional parameters and special parameters are other categories. Positional parameters have an order determined by how the shell is invoked or by subsequent operations on its positional list. They are not named environment variables.

Suppose you type:

```text
bash output/args.sh train 'small dataset' '' '*'
```

The calling shell recognizes the command and its words, performs applicable expansions, and removes syntactic quotes. It invokes Bash with separate argument strings. Bash recognizes the script operand and initializes the script's positional list from the subsequent arguments. The following diagram is conceptual, not a process trace:

```text
caller shell source text
    bash output/args.sh train 'small dataset' '' '*'
             |
             v
caller parses and expands command words
    [bash] [output/args.sh] [train] [small dataset] [] [*]
             |
             v
Bash invoked to interpret output/args.sh
    $0 = output/args.sh         invocation name
    $1 = train                  first supplied value
    $2 = small dataset          one value containing a space
    $3 = (empty string)         present, zero characters
    $4 = *                      literal asterisk
    $# = 4                      number of supplied values
             |
             v
script expands its parameters when forming downstream commands
```

The quotes used in the caller's syntax are not passed as literal quote characters unless deliberately included as data. An argument can contain whitespace, newline, punctuation or no characters at all. Ordinary Unix argument strings cannot contain an embedded NUL byte because the operating-system interface uses NUL-terminated strings. Arguments are not an arbitrary binary transport. There are also OS-dependent limits on argument and environment size; large datasets belong in files, streams or suitable storage, not huge command-line arguments.

When passing parameters onward, the script performs its own expansion. Correct quoting at the caller cannot rescue a later unquoted expansion inside a script. Both boundaries matter.

### 3.2 Parameter reference table

| Expression | Meaning | Important constraint |
|---|---|---|
| `$0` | Shell or script invocation name | Not counted by `$#`; not necessarily an absolute path or trusted identity. |
| `$1`, `${1}` | First argument | Unset if none supplied. |
| `$2`, `${2}` | Second argument | Unset when fewer than two supplied. |
| `$9` | Ninth argument | Last position accessible with a single unbraced digit. |
| `${10}`, `${11}` | Tenth, eleventh argument | Braces required for multi-digit positions. |
| `$#` | Number of currently available positional parameters | Includes explicitly empty arguments; changes after `shift` and `set --`. |
| `"$@"` | Positional list as separate arguments | Use as a standalone word for exact forwarding. No arguments yields no words. |
| `"$*"` | Positional list joined as one string | Separator depends on `IFS`; boundaries are lost. |
| `$?` | Most recent foreground pipeline status | Capture immediately; not an argument count. |

`$0` is normally the script operand in explicit `bash file` execution. It may be relative or absolute depending on invocation; renaming or invoking through another path can change it. It is not proof of the physical file location, authorization or working directory. In `bash -c 'commands' name arg1 arg2`, the word `name` becomes `$0` and `arg1`, `arg2` become `$1`, `$2`. Sourcing differs from ordinary script invocation as discussed in lesson 30. Do not use sourcing for these exercises.

A named variable can be assigned with `label=value`; you cannot assign to `$1` using a normal assignment statement. Use `set --` to replace the list or `shift` to remove leading entries in the current shell context. The positional list is not automatically exported as such to a child shell. You explicitly pass the child arguments you intend it to receive.

## 4. Argument count versus character count

`$#` counts arguments, not words in their text and not bytes. Compare the following invocations of a hypothetical argument inspector:

| Invocation suffix | Count | First parameter | Second parameter |
|---|---:|---|---|
| (nothing) | 0 | unset | unset |
| `''` | 1 | empty | unset |
| `'alpha beta'` | 1 | alpha beta | unset |
| `alpha beta` | 2 | alpha | beta |
| `alpha ''` | 2 | alpha | empty |
| `'*'` | 1 | literal `*` | unset |

These predictions assume exactly the displayed quoting. An unquoted `*` depends on filenames and shell options. An argument count of two is not evidence that the two arguments have valid contents. Conversely, one empty argument is not the same as zero arguments.

Braces establish an unambiguous parameter name or position. `$10` means the expansion of `$1` followed by the literal character `0`, not the tenth argument. If the first argument is `A`, `$10` becomes `A0`; `${10}` retrieves position ten. With a named variable, `${label}_run` appends a literal suffix while `$label_run` refers to a different variable.

## 5. Safe workspace and tool admission

Use the existing admitted Ubuntu VM, WSL 2 Linux home, or another authorized native Linux environment. A private directory limits accidental writes but is not a security isolation boundary. Use a normal non-root account; do not use `sudo`, host-mounted drives, real repositories, credentials or production data. No network access, GPU, paid service or package installation is required. A container can support the noninteractive exercises if it provides Bash and the GNU utilities used here, has an approved writable private home and no sensitive host mounts.

In a fresh dedicated Bash shell, verify the account and tools. Do not publish actual identifying paths or usernames. Stop if any admission check fails. A clean shell here means a trusted shell with known startup behavior, normal splitting/globbing defaults and no unexpected aliases/functions. If startup settings are uncertain, use the approved clean-shell procedure from lesson 22; in particular, noninteractive Bash may consult `BASH_ENV`. Do not change personal startup files for this exercise.

```bash
id -u
bash --version
command -v bash
command -v mktemp
command -v mkdir
command -v cmp
command -v cat
command -v rm
command -v rmdir
```

Confirm the first output is not `0`, verify the reported commands are the intended trusted implementations and the authorized `$HOME` is a physical Linux directory. Use GNU utilities for the given options. Run the following only after admission:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only continue if the command succeeds and the displayed physical path is the new private workspace. `umask 077` restricts permissions of new objects; it is temporary within this dedicated shell, not a retroactive permission fix. All following guided activities use this **same fresh workspace** in the listed order. Do not paste a later block into an unrelated directory. Check that each creation succeeds; stop on unexpected file state. A failed command should not be followed by a dependent write.

```bash
mkdir -- input output logs
printf 'alpha\n' > input/a.txt
printf 'beta\n' > input/b.txt
printf 'sentinel\n' > input/sentinel.txt
```

The expected fixture has three small text files in `input/`, and empty `output/` and `logs/`. These are synthetic. Never rerun a redirection that truncates an existing file unless you have deliberately created a fresh lab. All writes here target known new fixture paths. No execute-bit modification is needed: scripts are passed explicitly to Bash. Use a quoted here-document delimiter so the calling shell does not expand the script body during file creation. Inspect every script before invoking it. All displayed outputs in this lesson are **documented expected or illustrative**, not claims about your execution.

## 6. Guided activity A — Inspect the positional list

### A1. Build the inspector

```bash
cat > output/inspect.sh <<'SCRIPT'
#!/usr/bin/env bash
# Inspect synthetic arguments without interpreting them as commands.
printf 'script=%s\n' "$0"
printf 'count=%s\n' "$#"
printf 'first=<%s>\n' "${1-<absent>}"
printf 'second=<%s>\n' "${2-<absent>}"
index=1
for arg in "$@"; do
    printf 'arg[%s]=<%s>\n' "$index" "$arg"
    index=$((index + 1))
done
SCRIPT
cat -- output/inspect.sh
bash -n output/inspect.sh
```

The `for` recipe visits each supplied value once, in order; `index` is a separate counter initialized to 1. Arithmetic expansion adds one after each visit. It does not alter the positional list. The full loop lesson is 34. `${1-<absent>}` uses an absent-only fallback, explained in section 9. It makes the difference between missing and empty visible. The angle brackets are diagnostic delimiters, not part of the input. They are not an unambiguous serialization for arbitrary strings containing delimiters or newlines; section 8 introduces a safer diagnostic view.

`bash -n` checks syntax but does not prove correct behavior. Run only after reading the whole known script and checking syntax status.

### A2. Predict then run three cases

```bash
bash output/inspect.sh
bash output/inspect.sh ''
bash output/inspect.sh train 'small dataset' '' '*'
```

Expected output for zero arguments:

```text
script=output/inspect.sh
count=0
first=<<absent>>
second=<<absent>>
```

For one empty argument:

```text
script=output/inspect.sh
count=1
first=<>
second=<<absent>>
arg[1]=<>
```

For four arguments:

```text
script=output/inspect.sh
count=4
first=<train>
second=<small dataset>
arg[1]=<train>
arg[2]=<small dataset>
arg[3]=<>
arg[4]=<*>
```

Expected status is 0 for each in the admitted environment with writable stdout. Count the observed argument records and verify the actual values; do not infer correctness from a zero status alone. In the four-argument case, count four values, not five words. The loop has zero iterations when `"$@"` contains zero arguments. This property is useful for a genuine empty list.

### A3. Multi-digit positions and the `bash -c` boundary

Use only the fixed, reviewed inline code shown. The caller's single quotes prevent premature expansion; the new Bash expands its own parameters. Never replace the code string with untrusted data.

```bash
bash -c 'printf "name=%s count=%s first=%s tenth=%s mistaken=%s\n" "$0" "$#" "$1" "${10}" "$10"' demo A B C D E F G H I J
```

Expected: `name=demo count=10 first=A tenth=J mistaken=A0`. In this invocation `demo` is the chosen `$0`; if it were omitted, `A` would occupy `$0` and the remaining list would contain only nine arguments. Avoid constructing a `bash -c` string dynamically from an input value. Inline Bash is not necessary for ordinary argument forwarding.

## 7. Why `"$@"` and `"$*"` are different

### 7.1 Two distinct data structures

An argument vector is an ordered collection of strings. Joining those strings makes a single string, which need not preserve the information necessary to reconstruct the original collection. For example, the two input lists `['a b', 'c']` and `['a', 'b c']` both become `a b c` when joined with a space. A subsequent split cannot tell which list was intended.

| Expansion as a standalone command argument | Nonempty list behavior | Zero-list behavior |
|---|---|---|
| `"$@"` | One downstream argument per original parameter; empty values retained | Zero downstream arguments |
| `"$*"` | One downstream argument containing the joined values | One empty downstream argument |
| `$@` | In ordinary command-word contexts, values may split and glob; empty values may vanish | Zero words |
| `$*` | In ordinary command-word contexts, values may split and glob; empty values may vanish | Normally zero words |

These rules concern ordinary command argument positions. Assignment contexts and other special syntactic contexts have different expansion rules; do not generalize the table to assignments. A standalone `"$@"` is the clearest forwarding form. When embedded inside a larger quoted word, the surrounding prefix and suffix can attach to the first and last arguments; avoid such constructs for transparent forwarding.

### 7.2 The role of `IFS`

`IFS` is the shell's internal field separator. For unquoted expansion in contexts that perform word splitting, its characters govern splitting. Default whitespace behavior recognizes spaces, tabs and newlines. For `"$*"`, the first character of `IFS` serves as the joining delimiter. If `IFS` is unset, the delimiter is a space. If `IFS` is set to the empty string, joining uses no separator. These rules do not turn `"$*"` into a reversible encoding. `"$@"` continues to forward the separate strings in a normal command position regardless of the delimiter.

Use a subshell to isolate changes to `IFS` and positional parameters. A subshell is a separate shell execution environment; changes in it do not change the parent's positional list. `set --` replaces the current list with the operands after `--`. Here `--` terminates option interpretation by the `set` builtin; `set --` with nothing following clears the positional list. Never experiment with `set --` or `shift` in a caller whose argument state must be preserved.

```bash
(
    set -- 'a b' c ''
    IFS=:
    printf 'joined=<%s>\n' "$*"
    printf 'separate=<%s>\n' "$@"
    unset IFS
    printf 'unset IFS=<%s>\n' "$*"
    IFS=
    printf 'empty IFS=<%s>\n' "$*"
)
```

Expected:

```text
joined=<a b:c:>
separate=<a b>
separate=<c>
separate=<>
unset IFS=<a b c >
empty IFS=<a bc>
```

The trailing separator in the joined display comes from the explicitly empty third value. The last line has no joining separators but retains the space inside `a b`. Changing `IFS` globally could break unrelated parsing; use only the isolated experiment above.

### 7.3 Guided activity B — Compare the actual receiving script

Run all four calls only against the harmless inspector. Use the specified fresh fixture so wildcard matches are known. The unquoted call is an intentionally incorrect demonstration, never a pattern for a file-changing operation.

```bash
(
    unset IFS
    set +f
    shopt -u nullglob failglob nocaseglob dotglob
    export LC_ALL=C
    set -- 'a b' '' 'input/*.txt'
    bash output/inspect.sh "$@"
    bash output/inspect.sh "$*"
    bash output/inspect.sh $@
    bash output/inspect.sh $*
)
```

Expected summary of the receiver's arguments:

| Call | Count | Received values in order |
|---|---:|---|
| Quoted at-sign | 3 | `a b`, empty, `input/*.txt` |
| Quoted asterisk | 1 | `a b  input/*.txt` (two intervening spaces after `b`) |
| Unquoted at-sign | 5 | `a`, `b`, `input/a.txt`, `input/b.txt`, `input/sentinel.txt` |
| Unquoted asterisk | 5 | Same five values for this fixture and normal options |

The two unquoted forms happen to match in this controlled case; do not infer equivalence across all contexts or separator settings. Splitting turns `a b` into two values; the unquoted empty expansion disappears; filename expansion replaces the pattern with three names. `LC_ALL=C` stabilizes the sort order for these names. If you observe different values, inspect the actual fixture and shell options before rerunning. Do not change global shell configuration.

Prove zero-list behavior separately, because a bare `printf '<%s>\n' "$@"` can print `<>` even when no arguments were supplied to the conversion. `printf` fills a missing string conversion with an empty value; this is not proof of one positional argument.

```bash
(
    set --
    bash output/inspect.sh "$@"
    bash output/inspect.sh "$*"
)
```

Expected counts 0 and 1 respectively. The first has no `arg[...]` lines, the second has one empty argument record. A receiver-side count is stronger evidence than visually inspecting a joined string.

## 8. Preserve argument boundaries and treat data as data

### 8.1 A fixed-target forwarding wrapper

The caller may want to invoke a known script while preserving the caller's argument list. A forwarding wrapper must not rebuild a string and ask the shell to parse it again. Use a fixed executable, a known target and separate argument words.

```bash
cat > output/forward.sh <<'SCRIPT'
#!/usr/bin/env bash
# Contract: launch from this lesson's private lab root.
bash output/inspect.sh "$@"
SCRIPT
cat -- output/forward.sh
bash -n output/forward.sh
bash output/forward.sh 'two words' '' '*' '-n'
```

Expected: the receiver reports count 4, then the values `two words`, empty, literal `*`, and `-n`. The caller's `$0` is not forwarded; the receiving script's `$0` identifies its own invocation. The wrapper returns its final command's status in this simple example. The relative target path is a deliberate launch-directory contract, not a general executable lookup mechanism. Reuse lesson 30 to understand the dependence on cwd. Do not run this wrapper from an unrelated directory.

Quoting does not stop a downstream utility from treating an argument beginning with `-` as an option. For a known GNU command accepting the delimiter, `cat -- "$file"` distinguishes following operands from options. `--` is a feature of the receiver, not magic that protects every command. A filename can also refer outside your lab or resolve through a symlink; quoting does not authorize it. In this lesson the wrapper performs no user-selected filesystem operation, and its target is fixed. Real path validation and secure scripting are taught later. Do not execute arbitrary commands supplied as arguments.

### 8.2 Inspect difficult values without executing them

Human-readable output is useful for small known values. Bash `printf '%q'` displays a shell-escaped representation suitable for diagnostics; the precise representation may vary with version and locale. It is not a reason to feed output into an interpreter. A newline inside a value may make ordinary logs ambiguous, and terminal control characters can affect display. The next diagnostic uses only known, synthetic values.

```bash
(
    set -- 'two words' '' '*' '-n' $'line1\nline2' '%s' '$(printf DEMO)'
    printf 'count=%s\n' "$#"
    for arg in "$@"; do
        printf 'escaped=%q\n' "$arg"
    done
)
```

Expect count 7, seven escaped records and no separately executed `printf DEMO`. The characters `$(` and `)` in the last value are merely data passed into the fixed `printf` format. Do not use `eval`, dynamic shell code, untrusted arithmetic expressions or a data value as the format string. Do not use this diagnostic to display secrets. Quoting is not a comprehensive validation mechanism. Robust structured log serialization and general untrusted-input processing belong to later modules.

## 9. Missing, empty and default values

### 9.1 Three states

A positional argument may be absent (position unset), present with an empty string, or present with nonempty text. Your interface decides whether these states have different meanings. For example, an absent optional label may select a default, while an explicitly empty label might be invalid. Never silently choose a default for a required input simply to avoid an error.

A named variable can have the same three states. For positional parameters, inspect the argument count to decide whether a position exists. For example, if `$#` is zero, `$1` is absent. With one argument `''`, `$1` is set but empty. In ordinary Bash without nounset, quoting an unset scalar expansion usually yields an empty argument; this can obscure the difference. With `set -u` an unguarded unset expansion may raise an error. Lesson 38 explains its wider behavior. Do not globally enable nounset just for this lesson.

### 9.2 Default and presence forms

| Expansion | Unset | Set empty | Set to `train` |
|---|---|---|---|
| `"${p-default}"` | default | empty | train |
| `"${p:-default}"` | default | default | train |
| `"${p+x}"` | empty | x | x |
| `"${p:+x}"` | empty | empty | x |

The colon in these forms changes whether the empty value is treated like an unset value. The default forms substitute a result without assigning it back to the original parameter. Presence forms substitute the alternate word according to the same distinction. Use quotes around the entire expansion when passing it as an ordinary argument. The fallback word is itself expanded when needed, so keep defaults fixed and reviewed, not dynamically evaluated shell code.

Two related forms are useful to recognize but must be used carefully:

| Expansion | Purpose | Limitation |
|---|---|---|
| `${p:=default}` | Assign a default to an unset or empty named variable, and substitute it | Cannot assign defaults to positional or special parameters this way. Without colon, assignment is absent-only. |
| `${p:?message}` | Require a nonempty value; emit an error if unset or empty | Noninteractive Bash exits with nonzero status on that expansion error. Without colon, only absence is rejected. Do not rely on it for a custom usage exit code. |

Do not use the assignment or error forms on a live personal shell to experiment. An expansion error can terminate a noninteractive shell; explicit argument validation is generally preferable when a script needs stable diagnostics and documented statuses. The following controlled examples are in subshells or a child Bash.

### 9.3 Guided activity C — Verify the default truth table

```bash
(
    unset label
    printf 'unset: <%s> <%s> <%s> <%s>\n' "${label-default}" "${label:-default}" "${label+x}" "${label:+x}"
    label=
    printf 'empty: <%s> <%s> <%s> <%s>\n' "${label-default}" "${label:-default}" "${label+x}" "${label:+x}"
    label=train
    printf 'value: <%s> <%s> <%s> <%s>\n' "${label-default}" "${label:-default}" "${label+x}" "${label:+x}"
)
```

Expected:

```text
unset: <default> <default> <> <>
empty: <> <default> <x> <>
value: <train> <train> <x> <x>
```

Apply the same logic to positional parameters:

```bash
bash -c 'printf "count=%s absent-only=<%s> absent-or-empty=<%s>\n" "$#" "${1-default}" "${1:-default}"' demo
bash -c 'printf "count=%s absent-only=<%s> absent-or-empty=<%s>\n" "$#" "${1-default}" "${1:-default}"' demo ''
bash -c 'printf "count=%s absent-only=<%s> absent-or-empty=<%s>\n" "$#" "${1-default}" "${1:-default}"' demo train
```

Expected:

```text
count=0 absent-only=<default> absent-or-empty=<default>
count=1 absent-only=<> absent-or-empty=<default>
count=1 absent-only=<train> absent-or-empty=<train>
```

Observe the assignment form separately:

```bash
(
    unset label
    printf 'chosen=%s\n' "${label:=baseline}"
    printf 'stored=%s\n' "$label"
)
bash -c ': "${1:?label required}"; printf "accepted\n"' demo ''
rc=$?
printf 'required-value status=%s\n' "$rc"
```

Expected `chosen=baseline` and `stored=baseline`; the child prints a diagnostic containing `label required`, does not print `accepted`, and returns nonzero. `:` is the shell's no-op builtin; argument expansion occurs before it runs. The parent shell captures the failure immediately. Exact diagnostic prefix and numeric failure status are implementation/context dependent; do not assert a portable exact value. The admitted lab shell must not have an automatic exit-on-error policy for these supervised failure tests; if it does, stop and use a clean disposable shell. An alternative with explicit validation is given in section 11.

## 10. Consuming positional parameters with `shift`

### 10.1 The operation

`shift` is a shell builtin; it does not launch a separate process or move data in the filesystem. It removes a prefix of the current positional list and renumbers the remaining positions. It leaves `$0` alone. The syntax is `shift [n]`, where omitting `n` means one. Use only a known nonnegative integer no larger than the current argument count. `shift 0` leaves the list unchanged. On ordinary Bash, attempting to shift more arguments than exist fails with a nonzero status and leaves the positional list unchanged. Other shell modes/implementations may treat invalid operands as fatal, so do not depend on recovery after an invalid shift in real scripts.

Trace a list of four values:

```text
before:          $1=first   $2=two words   $3=*   $4=(empty)   $#=4
shift 1:         $1=two words  $2=*      $3=(empty)           $#=3
shift 2:         $1=(empty)                                   $#=1
shift 1:         no positional parameters                      $#=0
```

For an original count N and a valid shift k, the remaining count is N − k. Each new position i corresponds to the old position i + k. For N=4 and k=2, the new count is 2 and the new first value is the old third. An empty string still occupies a position; it is removed like any other argument. Do not use a nonempty-value test as a substitute for a count guard.

`shift` is destructive to the current positional list. If you need its prefix later, first copy the relevant value into a named variable. If you need all original values later, prefer nonmutating iteration or use an array after lesson 36. Avoid flattening to `original="$*"` as a backup. There is no automatic undo. A subshell can isolate exploratory shifts from the caller.

### 10.2 Guided activity D — The roadmap's argument-consuming example

```bash
cat > output/args.sh <<'SCRIPT'
#!/usr/bin/env bash
printf 'count=%s first=%s\n' "$#" "${1-}"
if [ "$#" -gt 0 ]; then shift; fi
for arg in "$@"; do printf '<%s>\n' "$arg"; done
SCRIPT
cat -- output/args.sh
bash -n output/args.sh
bash output/args.sh first 'two words' '*' ''
bash output/args.sh
```

The `[ "$#" -gt 0 ]` recipe evaluates whether the count is greater than zero. A true test has status zero and permits the `then` command. With zero count the body is skipped. This guard is deliberately simple; lessons 32 and 33 teach tests and branching fully. The `for` recipe visits the remaining arguments without consuming them.

Expected first invocation:

```text
count=4 first=first
<two words>
<*>
<>
```

Expected second invocation:

```text
count=0 first=
```

The zero-count case does not execute `shift`. Notice that `${1-}` supplies an empty string when absent; the preceding count disambiguates absence from presence. In real interfaces prefer a documented label or explicit validation when the distinction matters.

### D2. Trace `shift 2`, `shift 0` and an invalid shift

```bash
(
    set -- alpha 'two words' '' omega
    shift 2
    printf 'after two: count=%s first=<%s> second=<%s>\n' "$#" "$1" "$2"
    shift 0
    printf 'after zero: count=%s\n' "$#"
    shift 3
    rc=$?
    printf 'invalid shift: status=%s count=%s first=<%s>\n' "$rc" "$#" "$1"
    shift 2
    printf 'after all: count=%s\n' "$#"
)
```

Expected in ordinary non-POSIX-mode Bash with automatic exit-on-error disabled:

```text
after two: count=2 first=<> second=<omega>
after zero: count=2
invalid shift: status=1 count=2 first=<>
after all: count=0
```

A diagnostic may also appear on stderr depending on shell mode/options. Status 1 is the expected ordinary Bash result for this particular too-large count; treat only nonzero as the general failure contract. The test intentionally uses a known invalid count in an isolated shell, not an uncontrolled value. A noninteractive shell in POSIX mode may terminate on some invalid builtin operations; do not run the negative test there. Check `help shift` in your installed Bash if behavior differs. Real code guards the count and handles any unexpected shift failure.

## 11. Validate arguments before operations

A script is a small interface with a contract. Define required arguments, optional ones, accepted values, output format, usage/error messages and exit meanings before implementing it. Check count before reading missing positions. Check content before passing data to an operation. Do not assume a valid count implies a valid action. The following sample has no file or process side effects other than printing; it demonstrates a safe boundary rather than a production launcher.

### 11.1 Contract: synthetic run label preview

- Invocation: `bash output/preview.sh MODE [LABEL]`.
- MODE is required and must be exactly `inspect` or `plan`. These names identify preview categories only; they do not execute commands.
- LABEL is optional: absent means `baseline`; supplied empty is invalid. Nonempty labels are data, not paths or commands. For this small exercise restrict labels to `baseline`, `trial`, or `small dataset`, an explicit allowlist with a whitespace case.
- Zero or more than two operands is invalid. A leading hyphen or unknown mode/label is not accepted. General options and `--` handling belong to lesson 37.
- Success emits exactly one line on stdout and exits 0 (assuming successful output); invalid usage writes a diagnostic on stderr, nothing on stdout and exits 2. Unexpected output failure should propagate a nonzero status from the final `printf`.
- No actual dataset, job, account, path or credential is supplied. This is a dry conceptual preview, not an implemented training action.

### 11.2 Guided activity E — Implement and verify the contract

```bash
cat > output/preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Preview an allowlisted synthetic label, not a real workload.
if [ "$#" -lt 1 ] || [ "$#" -gt 2 ]; then
    printf 'usage: preview.sh MODE [LABEL]\n' >&2
    exit 2
fi
mode=$1
shift || exit 1
label=${1-baseline}
if [ "$mode" != inspect ] && [ "$mode" != plan ]; then
    printf 'invalid mode\n' >&2
    exit 2
fi
if [ "$label" != baseline ] && [ "$label" != trial ] && [ "$label" != 'small dataset' ]; then
    printf 'invalid label\n' >&2
    exit 2
fi
printf 'mode=%s label=%s\n' "$mode" "$label"
SCRIPT
cat -- output/preview.sh
bash -n output/preview.sh
```

Read the flow carefully. The initial two comparisons reject all counts except 1 and 2. Only then is `$1` assigned to `mode`, followed by a guarded shift. One required value has been consumed. If no optional value remains, the absent-only default selects `baseline`; if a caller supplied an empty label, that empty value remains and fails the allowlist. `!=` means string inequality inside `[ ... ]`; `&&` means the following test runs only after success, while `||` means the following test runs only after failure. A chain of inequalities is true only when the input differs from every allowed value. The script neither interprets the user's string as an executable nor echoes unknown data to the terminal. The explicit error convention 2 is a local interface decision, not a universal Linux error code. Full condition syntax is in the next two lessons.

Run these cases separately and capture the immediate status after each. The following table is the expected contract, not evidence that you ran it.

```bash
bash output/preview.sh inspect
printf 'status=%s\n' "$?"
bash output/preview.sh plan 'small dataset'
printf 'status=%s\n' "$?"
bash output/preview.sh
printf 'status=%s\n' "$?"
bash output/preview.sh inspect ''
printf 'status=%s\n' "$?"
bash output/preview.sh unknown
printf 'status=%s\n' "$?"
bash output/preview.sh inspect trial extra
printf 'status=%s\n' "$?"
bash output/preview.sh inspect '-n'
printf 'status=%s\n' "$?"
bash output/preview.sh inspect '*'
printf 'status=%s\n' "$?"
```

| Input | Expected stdout | Expected stderr | Status |
|---|---|---|---:|
| inspect | `mode=inspect label=baseline` | empty | 0 |
| plan, small dataset | `mode=plan label=small dataset` | empty | 0 |
| no arguments | empty | usage message | 2 |
| inspect, empty | empty | invalid label | 2 |
| unknown | empty | invalid mode | 2 |
| inspect, trial, extra | empty | usage message | 2 |
| inspect, -n | empty | invalid label | 2 |
| inspect, literal * | empty | invalid label | 2 |

Terminal display may interleave normal and diagnostic messages; capture streams separately for evidence rather than inferring destinations from the screen.

### 11.3 Independently verify bytes, failure state and sentinel preservation

Use newly created evidence files only. `cmp -s` is used here as a small byte-comparison verification utility, not as a lesson on the full `cmp` interface (owned by the next Linux module). Check its local help. For GNU `cmp`, status 0 means equal, 1 means different, and 2 means trouble; distinguish mismatch from comparison failure. If unavailable, use a permitted known-fixture content comparison and leave exact-byte verification pending.

```bash
printf 'mode=plan label=small dataset\n' > output/expected.txt
bash output/preview.sh plan 'small dataset' > logs/valid.stdout 2> logs/valid.stderr
rc=$?
printf 'valid status=%s\n' "$rc"
cmp -s -- output/expected.txt logs/valid.stdout
printf 'valid byte comparison=%s\n' "$?"
bash output/preview.sh inspect '' > logs/invalid.stdout 2> logs/invalid.stderr
rc=$?
printf 'invalid status=%s\n' "$rc"
printf 'invalid label\n' > output/expected-error.txt
cmp -s -- output/expected-error.txt logs/invalid.stderr
printf 'error byte comparison=%s\n' "$?"
[ ! -s logs/valid.stderr ]; printf 'valid stderr empty=%s\n' "$?"
[ ! -s logs/invalid.stdout ]; printf 'invalid stdout empty=%s\n' "$?"
printf 'sentinel\n' > output/expected-sentinel.txt
cmp -s -- output/expected-sentinel.txt input/sentinel.txt
printf 'sentinel byte comparison=%s\n' "$?"
```

The expected status values in order are 0, 0, 2, 0, 0, 0, 0. `[ ! -s file ]` checks that the named file is not nonempty; it also succeeds if the file is absent, so verify the files actually exist before concluding emptiness. The redirections should have created each named regular file, even when the program returns nonzero. Inspect them with `ls -l -- logs` and check there are no unexpected entries. Preserve the original input. A matching sentinel is one scoped check, not proof that a program can never write elsewhere. Here the complete reviewed script contains no file mutation at all.

## 12. Troubleshoot systematically

| Symptom | Likely explanation | Evidence-first correction |
|---|---|---|
| Count is larger than expected | Caller or receiver used unquoted expansion | Use the inspector at both boundaries; pass quoted arguments and forward standalone `"$@"`. |
| Empty argument disappears | Unquoted expansion removed empty data | Compare an explicitly empty argument with omitted input. |
| Pattern becomes several filenames | Filename expansion occurred | Quote the literal at the caller and receiver; inspect matching names using the lab fixture only. |
| Every argument arrives as one string | `"$*"` or scalar concatenation was used | Use a list-preserving invocation; do not try to reconstruct it by splitting. |
| `${10}` appears empty but `$10` shows text | Tenth argument missing; unbraced form reads first plus zero | Check count, use `${10}` only with sufficient input or a meaningful default. |
| Wrong first argument after shifting | Prefix was consumed or shifted too many times | Trace the remaining count/list; save needed values first. |
| `shift` returns nonzero | Invalid count, including too-large or negative count | Check `help shift`, validate count before mutation, stop on unexpected failure. |
| Default overrides an explicitly empty value | Colon default tests empty as well as absent | Decide interface policy, choose the appropriate form. |
| Missing input causes unbound-variable error | A shell option such as nounset detects an unset expansion | Guard count or use a deliberately selected default, rather than disabling safety globally. |
| `-n` behaves like an option downstream | Quoting preserved the string but receiver parses options | Read receiver syntax, use supported `--` or an allowlist as appropriate. |
| Wrapper runs but output is wrong | Last command status not sufficient for semantic success | Compare exact inputs and expected/actual outputs; test negative cases. |
| Different behavior in CI/WSL | Interpreter, startup, cwd, filesystem or utility differences | Record trusted interpreter/version, shell options and cwd; reproduce in the admitted environment. |

Stop any mutation if a diagnosis suggests the wrong file or path. Preserve sanitized evidence, correct one cause, then repeat both success and negative tests on a fresh fixture when needed. Do not fix a data/argument defect with `sudo`, a broader permission change, or repeated execution of unknown code.

## 13. Engineering applications, trade-offs and compatibility

| Engineering context | Appropriate application | Boundary of this lesson |
|---|---|---|
| Software/backend engineering | Forward explicit operands to a fixed build or test command; validate CLI usage | Do not implement a generic untrusted command executor. |
| Data engineering | Preserve dataset identifiers or filenames containing spaces in wrappers | Real path authorization, collision handling and structured data processing are later topics. |
| DevOps, SRE and platform engineering | Pass deployment labels and fixed operation modes; ensure invalid input fails early | No deployment, service modification or production credentials in this lab. |
| ML/MLOps | Separate run label, configuration selection and model/training arguments | No training process, GPU or model deployment required. |
| LLM and agent infrastructure | Ensure reviewed wrappers pass discrete validated parameters rather than a model-generated command string | Quoting is not an agent safety policy, sandbox or authorization system. |
| Cloud/distributed systems | Keep command interfaces stable and distinguish usage failure from operational failure | Distributed execution, retry semantics and orchestration are later disciplines. |

Positional interfaces are concise for a small ordered set of values. With many optional settings, positional ordering becomes brittle; named options and help (lesson 37) improve clarity. For a list of many independent operands, `"$@"` forwarding is preferable to constructing an aggregate string. `shift` is useful for sequential consumption but discards earlier positions; a nonmutating loop or later array may be easier to reason about when reuse is necessary. For complex structured or large inputs, use files, streams or a suitable programming language; do not build a general serialization protocol from `$*`.

Core positional parameter and shift mechanisms are available in widely used POSIX-style shells. Bash-specific diagnostics such as `printf %q`, `shopt` and the exact examples using Bash should not be assumed to work in every `/bin/sh`. Other shells and POSIX modes can differ in error behavior. Use the interpreter selected in lesson 30, verify the deployed versions and consult local `help shift`, `help set`, `help printf` and `man bash` where installed. Portability testing is covered in lesson 42. Ubuntu, native Linux, WSL 2 and a Linux container running equivalent Bash can support these local noninteractive examples, subject to permission, startup and utility availability. VM shutdown or container exit may remove temporary files. Use the authorized workspace, not a host drive. Missing tools can be studied with paper traces and manuals, but leave live gates pending.

Argument values may be exposed through shell history, process inspection, tracing, diagnostics or orchestration metadata; access depends on platform and configuration. Never pass API keys or credentials in these exercises. Even escaped representations may reveal sensitive text. A private lab does not justify disclosing personal paths or environment information. Appropriate production credential handling is a separate topic. There is no need to buy hardware, run a cloud workload or install an extra library for this lesson.

## 14. Independent practice (no complete solutions supplied)

Use a fresh private workspace for independent exercises; do not overwrite guided scripts or their evidence. Read local documentation where needed, but attempt the implementation without copying the guided solution. Keep the scripts read-only with respect to any supplied data; outputs are synthetic stdout/stderr and explicitly created test evidence. Every task must capture statuses and explain the behavior.

### Exercise 1 — Argument census

Write a script with an invocation-name display, exact count and one diagnostic record per supplied value. Test zero, one empty, one containing spaces, ten arguments, a literal wildcard and a leading hyphen. Prove the ten-argument case uses the real tenth position and explain why the displayed string may not be a serialization. Do not test secrets or hostile terminal escape sequences. Acceptance: receiver-side counts and values match the original expected vector, with no fabricated extra record for zero input.

### Exercise 2 — Boundary-preserving wrapper

Write a fresh wrapper invoking a fixed inspector. Design two argument vectors that become identical if joined by spaces. Demonstrate that the correct forwarding retains their differences, including an empty value. Test zero arguments and report the child's status. Acceptance: no dynamic command string, no user-selected executable, no lost or added values, and a documented cwd contract.

### Exercise 3 — Consume a prefix safely

Design a script that requires two leading synthetic labels and permits zero or more trailing operands. Preserve the labels, then consume exactly two positions and inspect the remaining list. Reject insufficient input before shifting. Demonstrate a trailing empty value, an empty required value (declare the policy), and an exact two-argument case. Acceptance: correct remaining count, stable error status, no writes on invalid usage, no unintended changes to the caller's parameters. Hint: revise section 10 for the count formula.

### Exercise 4 — Defaults as interface policy

Design a label-selection script where omitted input chooses a default but explicitly empty input is rejected. Then on a separate fixture write a variant whose explicit contract treats empty as default. Verify both contracts with absent, empty and nonempty cases; distinguish extra-argument handling. Acceptance: predicted outputs and statuses for each case, explicit justification of the default policy and no unquoted forwarding.

### Exercise 5 — Negative test and evidence review

Write a fixed-target preview interface with exactly one required allowlisted value and one optional value. Define the permitted values before writing code. Test success, unknown value, no args, empty, extra operand, literal metacharacters and a leading hyphen. Check stderr/stdout separately, compare expected outputs, and verify a synthetic sentinel is unchanged. Acceptance: invalid input triggers the documented nonzero status and no dependent operation. Do not implement filesystem mutations or general option parsing; these are not needed to demonstrate mastery here.

## 15. Knowledge checks and reasoning

Attempt these before reading the relevant sections again. The questions intentionally omit independent answer keys.

1. What is a positional parameter, and how does it differ from a named variable or an exported environment variable?
2. Why is `$0` excluded from `$#`? Why is `$0` insufficient to determine an authorized physical path?
3. Draw the argument vector for a script invoked with `alpha 'beta gamma' '' '*'`.
4. Explain why `$10` and `${10}` differ. What does `$10` expand to if `$1` is `job`?
5. How does an explicitly empty value differ from an absent position? What does a count of one establish?
6. Compare standalone `"$@"`, `"$*"`, `$@` and `$*` in ordinary command argument positions. What happens with no parameters?
7. Why can two different vectors become the same string after joining? Can changing `IFS` alone solve that problem for arbitrary inputs?
8. Why can `printf '<%s>\n' "$@"` display an empty conversion when no parameters exist? How would you verify the true count?
9. Explain the two stages at which whitespace or wildcard data may be changed if quotes are omitted.
10. Predict `${1-default}` and `${1:-default}` for no input, empty input and a nonempty value. Does either assign back to `$1`?
11. Why is the assignment-default form inappropriate for positional parameters? When could the required-value form terminate a script?
12. Start with `[red, green, empty, blue, yellow]`. Trace count and positions after a valid `shift 2`, then `shift 0`, then `shift 3`.
13. Why must a count guard precede a shift? Why is testing for a nonempty `$1` insufficient for counting arguments?
14. Why is quoting insufficient to prevent option injection or authorize a filesystem path?
15. Explain why an argument containing the text `$(...)` need not execute code when expanded as data into a fixed-format command.
16. Explain how a wrapper's final command status differs from proving the receiver saw the intended arguments.
17. What evidence would convince you that an invalid argument did not reach a dependent operation?
18. When should positional interfaces give way to named options or structured input? Which subsequent lesson owns option parsing?

## 16. Evidence, cleanup and mastery gate

### 16.1 Evidence record

Use a private local log or worksheet; do not publish real account identifiers, full environment, actual home paths or credentials. Record actual tool versions and test context. The table below is a template, not prefilled evidence. Do not confuse illustrative outputs with observed outputs.

| Test | Synthetic invocation / environment | Expected count, values, streams, status | Observed count, values, streams, status | Interpretation / remediation |
|---|---|---|---|---|
| A — zero/empty/multiple | | | | |
| A — multi-digit | | | | |
| B — forwarding and IFS | | | | |
| C — defaults | | | | |
| D — shift | | | | |
| E — validation | | | | |
| E — byte comparison and sentinel | | | | |
| Independent tasks | | | | |

Retain reviewed scripts, a sanitized input-vector description (separate values), status evidence, output comparisons and the resulting fixture state. A failure is a valid observation; explain and remediate it. If you could not execute an activity, record it as documented-only or pending. No numerical score or duration here is a pre-existing mandatory curriculum threshold.

### 16.2 Cleanup and rollback

Before cleanup, save the evidence you are authorized to retain outside the temporary workspace in your approved lab notes. Verify `pwd -P` is the original guided lab root and inspect `ls -la -- input output logs`. Confirm that every listed path is a known synthetic fixture, with no unexpected symlinks or files and no open editors or running jobs using it. If an activity was skipped, omit its absent names. Stop on discrepancies; never use broad wildcard removal or recursive force deletion. Each `rm -i` is a real deletion; read the prompt and decline if in doubt.

```bash
rm -i -- output/inspect.sh output/forward.sh output/args.sh output/preview.sh \
    output/expected.txt output/expected-error.txt output/expected-sentinel.txt \
    logs/valid.stdout logs/valid.stderr logs/invalid.stdout logs/invalid.stderr \
    input/a.txt input/b.txt input/sentinel.txt
```

After verifying each directory is empty, remove them with the nonrecursive utility:

```bash
rmdir -- input output logs
```

If anything remains, inspect and stop instead of escalating. Verify that `$lab` is still the exact newly created root and `$HOME` is the admitted parent before using the following command:

```bash
cd -- "$HOME" && rmdir -- "$lab"
```

This removes only an empty root. It fails harmlessly if evidence remains. Apply the same explicit-inventory procedure to each independent workspace or revert a separately authorized disposable VM snapshot. Close the dedicated shell when finished; temporary variables and umask changes in that shell end. No global configuration or permissions have been modified.

### 16.3 Mastery checklist

- [ ] Explain the caller → argument vector → script → downstream argument vector model.
- [ ] Demonstrate `$0`, `$1`, `$2`, `$#` and `${10}` and the unbraced multi-digit trap.
- [ ] Preserve whitespace, empty, literal wildcard and leading-hyphen data when forwarding.
- [ ] Explain the `IFS` joining rule and distinguish zero arguments from one empty argument.
- [ ] Choose defaults based on the difference between absent and empty input.
- [ ] Safely consume a known prefix with `shift` and verify its count/state effect.
- [ ] Reject insufficient, excessive and invalid values before dependent operations.
- [ ] Demonstrate stdout/stderr separation, exact expected outputs and appropriate statuses.
- [ ] Independently complete the five exercises without relying on generated complete solutions.
- [ ] Preserve synthetic input, protect sensitive information, explain portability limits and clean up safely.

All safety-critical checks must be satisfied. For any unmet item, revise the corresponding section and repeat on a fresh independent fixture. Reading or completing guided demonstrations does not establish independent mastery. If live execution is unavailable, do the conceptual work but do not mark the practical gate passed.

## 17. Curriculum handoff

The next scheduled lesson is [32 — Bash test, brackets, comparisons and exit codes](32-bash-test-brackets-comparisons-and-exit-codes.md). It formalizes the comparison recipes used in this lesson. Lessons 33–37 subsequently deepen branching, loops, functions, arrays and option processing; lessons 38–42 deepen error handling, cleanup, debugging, secure scripting and portability. [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) integrates SC07, and [Project 02](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [Project 03](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) reuse these argument contracts. Do not substitute this foundation for advanced option parsing, secure filesystem traversal, production orchestration or Python programming. Preserve the original file numbering and sequence.
