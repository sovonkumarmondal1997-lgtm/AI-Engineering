# 42 — Portable POSIX shell vs Bash and when to use Python

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`  
**Learning sequence:** 43/62 — final theoretical lesson before the practical laboratories.  
**Suggested learning time:** 100–140 minutes, followed by independent practice.  
**Environment:** an authorized, non-root Linux lab with Bash, `sh`, dash (if available), and basic utilities. No Python installation, network access, administrative changes, or cloud resources are required.

## 1. Purpose and learning outcomes

A competent engineer does not merely write a script that works on one laptop. They choose a language whose behavior, dependencies, security requirements, and maintenance cost match the environments in which the automation will run. This lesson consolidates the preceding Bash lessons into that decision-making skill. It introduces the Portable Operating System Interface (POSIX) as a language and utility compatibility baseline, contrasts it with Bash, and explains when to stop extending shell scripts and choose Python instead.

After completing the lesson, you should be able to:

- Explain the difference between a standard, an implementation, a command name, an interpreter path, and an installed version.
- Select a truthful interpreter declaration, and predict which interpreter is selected by direct execution and explicit invocation.
- Identify portable syntax and commonly used Bash extensions; replace an extension when compatibility is genuinely required.
- Explain why utility flags, file formats, environment settings, and error semantics matter independently of syntax.
- Run the same small portable script under multiple shells, record actual versions and statuses, and compare output bytes.
- Diagnose a parser failure, a missing command, an unsupported option, and a semantic mismatch rather than treating them as the same bug.
- Decide between POSIX shell, Bash, Python, and an existing specialized utility using stated requirements and trade-offs.
- Write an Architecture Decision Record (ADR) explaining the choice and its limitations.

Study in order: establish the mental model, inspect the admitted environment, execute the controlled compatibility experiments, compare two small implementations, then defend your own language choice without assistance. Completion means demonstrated reasoning and evidence, not merely reading the examples.

## 2. Prerequisites and scope boundaries

This lesson builds on lessons 30–41. Before continuing, check that you can predict the effects of `bash file`, `./file`, and sourcing; explain argument boundaries; use a conditional status check; and verify a script against an independently determined expected result.

| Prior lesson | Knowledge reused here |
|---|---|
| [30 — Scripts and interpreters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | Interpreter selection and executable permission |
| [31 — Parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | `"$@"`, `shift`, missing versus empty arguments |
| [32 — Tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | Conditions and status contracts |
| [33 — Branches](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Fixed action selection |
| [34 — Loops](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | Safe word iteration |
| [35 — Functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Function interfaces and state |
| [36 — Arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | Structured command arguments |
| [37 — Option parsing](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Explicit CLI contracts |
| [38 — Error handling](38-bash-set-options-pipefail-and-error-handling.md) | Explicit status checks, pipeline failure |
| [39 — Cleanup](39-bash-trap-cleanup-and-temporary-files.md) | Resource ownership and controlled removal |
| [40 — Debugging](40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | Parser, static and execution checks |
| [41 — Security](41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | Data boundaries, path validation, least privilege |

If you cannot explain why `"$@"` is preferred to `$*` for forwarding arguments, revisit lesson 31 before the first practical. If you cannot explain why status zero does not prove correct output, revisit lesson 40. If the environment is unfamiliar, return to [lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) and [command discovery](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md).

The goal is language-selection judgment. Python syntax, object-oriented programming, algorithm design, package environments, advanced concurrency, production service architecture, and full data pipelines belong to later disciplines. Do not implement a Python CSV parser during this lesson. The labs and projects that follow will reinforce the shell capabilities already learned.

## 3. What POSIX shell actually means

POSIX is a family of interface specifications intended to make software less dependent on a particular operating system implementation. Its shell and utilities specification describes a command language, utility interfaces, expected behavior, and areas where implementations may differ. It is not a downloadable shell called POSIX, a Linux distribution, or a guarantee that every Unix-like system has identical tools.

An implementation is actual software. Bash, dash, ksh and several other shells implement many of the same language constructs and may offer additional behavior. The command `sh` identifies an interface or executable selected on a system; it does not establish which implementation is behind that name. On many Debian-derived systems `/bin/sh` is dash, while another environment may use Bash or BusyBox ash. Do not change that link to make your script work. Doing so can break the operating system's own scripts.

A useful mental model:

```text
                 portability requirement
                           |
          chosen standard / feature baseline
                           |
              script language constructs
                           |
            selected shell implementation
                           |
               builtins / utility calls
                           |
              operating system and files
```

Each layer has a separate contract. A script can use standard shell syntax but depend on a nonstandard utility flag. A script can use a Bash array while invoking only standard external utilities. A change of interpreter need not change the Linux kernel at all. Conversely, the same shell and script can behave differently when permissions, locale, filesystem semantics or available programs change.

### 3.1 Standard editions versus installed implementations

Standards evolve. A feature described as an extension in older material can enter a newer edition. POSIX.1-2024 introduced `pipefail` and dollar-single-quote syntax into its specified shell language; deployed shells may implement only older editions, add backported features, or implement extensions independently. Do not infer that a command is universally supported from either a standard's publication date or a shell's name. In this lesson the portable baseline deliberately avoids those features to support a wider set of existing `sh` implementations. No assertion of full conformance with any edition is made for the test environment.

Portability should always be a claim with a defined scope: for example, “tested on the approved Linux images with their documented `/bin/sh` and Bash interpreters, using the stated common utility interfaces.” That is a much stronger engineering statement than “works everywhere.” A standards reference is evidence of intended interface behavior; a test is evidence about a particular installation; neither proves universal behavior alone.

## 4. Lab admission and environment inventory

Use a private, stable, approved Linux home directory on a native Linux filesystem, not a shared or synchronized folder, Windows-mounted host path, or a production directory. The same admission applies in a VM, WSL or container; container root is still root for this exercise. Do not install utilities or change the operating system to force an example to work. Use only trusted installed tools; if the required baseline is absent, record the experiment as blocked and use an approved alternative environment. No real secrets, personal files or network requests belong in the lab.

Start a clean child shell from an already trusted terminal (do not run this in a compromised parent environment). All subsequent Bash command blocks run inside this child unless explicitly stated otherwise. This clears inherited shell startup environment, but is not a security sandbox. Use the fixed PATH only if it refers to approved system executables in your environment.

```bash
# First: start the admitted interactive lab shell.
env -i HOME="$HOME" PATH=/usr/bin:/bin TERM="${TERM-dumb}" LC_ALL=C bash --noprofile --norc
```

```bash
[ "$(id -u)" -ne 0 ] || exit 1
[[ $HOME == /* && $HOME != / && ! -L $HOME && -d $HOME ]] || exit 1
[[ $(cd -- "$HOME" && pwd -P) == "$HOME" ]] || exit 1
for tool in bash sh env id mktemp mkdir cat head wc cut cmp chmod ls rm rmdir; do
    command -v "$tool" >/dev/null || exit 1
done
printf 'Bash: %s\n' "$BASH_VERSION"
command -v sh
command -v bash
ls -l /bin/sh
```

Record the actual Bash version, shell paths, `/bin/sh` identity and OS image. `ls -l` may show a symbolic link or a regular executable. `command -v sh` describes resolution in the current environment, not a version. Consult the installed package inventory and local manual if the implementation lacks a version flag. Do not assume `sh --version` is supported. The `$SHELL` variable, if set, usually reflects a preferred login shell, not necessarily the interpreter executing the current script. `uname` identifies the kernel rather than the shell. The lab's fixed `LC_ALL=C` reduces locale-dependent variation for the ASCII fixtures; it is not a recommended default for arbitrary multilingual user data.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-portable.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\ngamma\n' > input/sample.txt || exit 1
printf 'one\nsecond\n' > 'input/with space.txt' || exit 1
printf 'dash\n' > input/-note.txt || exit 1
: > input/empty.txt || exit 1
printf 'keep-me\n' > input/sentinel.txt || exit 1
```

Confirm that the printed physical directory is the newly created path beneath the approved home. All names are new. Do not reuse previous lesson directories. The setup itself uses Bash and GNU-style utility syntax, following the earlier lessons; it is not the portable deliverable being tested. If `mktemp` or another required utility is unavailable, stop rather than invent a predictable temporary name. These examples use tiny files and finite commands. They do not require GPU compute, cloud subscriptions, or elevated privileges.

## 5. Interpreter selection and execution mechanics

The interpreter reads the script and determines which language grammar and semantics apply. In Linux direct execution of an executable script with a suitable shebang causes the kernel to request the specified interpreter. The first line of a script is therefore an important deployment interface. The shell invoking the script does not automatically determine the new script's language.

| Invocation | Interpreter / context | Consequence |
|---|---|---|
| `sh output/portable.sh` | Executable resolved as `sh` | Reads script as sh; shebang does not override explicit invocation |
| `bash output/portable.sh` | Bash | Reads script using Bash rules; may hide reliance on extensions |
| `bash --posix output/portable.sh` | Bash with POSIX mode enabled | Changes selected behavior; not a proof that extensions are absent |
| `./output/portable.sh` | Interpreter selected through Linux shebang | Requires appropriate permissions and available interpreter |
| `./output/bash-only.sh` with `#!/usr/bin/env bash` | `/usr/bin/env` resolves Bash via PATH | Requires trusted PATH and compatible Bash version |
| `. output/portable.sh` | Current shell | Executes in existing context, can change caller state; not a portable-execution test |

Prefer `#!/bin/sh` when the body intentionally uses the portable baseline and the target system provides `/bin/sh`. Prefer `#!/bin/bash` when the deployment guarantees that path and Bash version. `#!/usr/bin/env bash` is useful when installation paths vary and a controlled PATH is part of the contract. It is not inherently safer: an untrusted PATH changes what is selected. A shebang is an operating-system execution convention rather than a complete proof of POSIX source portability; invoking `sh file` can be useful when the target shell path is known through the environment.

A `.sh` filename is a naming convention, not a language selector. An executable bit does not repair a grammar error, and changing file permissions is not a substitute for choosing the right interpreter. Never run unfamiliar scripts just to discover what they do. Inspect first, check provenance, and test only synthetic approved inputs.

## 6. Portable language baseline and Bash extensions

The following comparison is a practical baseline for widely deployed shells, not an exhaustive standards reference. Bash is not inferior because it offers additional features; choosing a guaranteed interpreter often makes an implementation simpler and more maintainable.

| Need | Broadly portable baseline | Bash-specific or less broadly portable alternative |
|---|---|---|
| Literal comparison | `[ "$a" = "$b" ]` | `[[ $a == "$b" ]]` |
| Pattern dispatch | `case "$value" in ... esac` | `[[ $value == pattern ]]` |
| Integer comparison | `[ "$n" -gt 0 ]` after validation | `(( n > 0 ))` with validated operands |
| Arithmetic expansion | `n=$((n + 1))` | Arithmetic command `((n += 1))` |
| Argument iteration | `for arg in "$@"; do ...; done` | `for arg in "${items[@]}"; do ...; done` |
| Multiple stored values | Positional parameters, bounded text formats or a different language | Indexed/associative arrays |
| Function definition | `name() { ...; }` | `function name { ...; }`, `local` (not universal sh) |
| Include trusted shell code | `. ./file` | `source ./file` |
| Command substitution | `$(command)` | Same construct; avoid backticks for readability |
| Text input | `read -r`, redirection, here document | `read -a`, `mapfile`, here string `<<<` |
| Input/output composition | Pipes, file redirection, checked sequential stages | Process substitution `<(command)` / `>(command)` |
| Pipeline error handling | Explicit stage checks; common baseline has last-stage status | `PIPESTATUS`, `set -o pipefail` where supported |
| Debugging | `sh -n`, `sh -x` | `BASH_SOURCE`, `BASH_LINENO`, `BASH_XTRACEFD` |
| Fixed output | `printf '%s\n' "$value"` | Bash `%q` useful for debugging, not a portable output format |

In particular, Bash `[[ ... ]]` is not equivalent to invoking the `[` utility with more brackets. Its grammar has different word-splitting, pattern and arithmetic behavior. Simply removing one bracket from each side can create incorrect code. Re-evaluate the intended condition and quote operands. The portable `[ ... ]` syntax requires spaces and a closing `]`. Use `=` for literal string equality. Preserve all arguments through `"$@"`; neither Bash nor POSIX portability excuses unquoted splitting.

Arrays illustrate a deeper design choice. Positional parameters are useful for forwarding one argument list. They do not provide a general substitute for multiple independent arrays or maps. Repeatedly serializing data into strings with guessed separators adds escaping rules, collision risks and maintenance burden. If Bash arrays are enough and Bash is guaranteed, use them honestly. If the data requires several collections, records, schema checks or complex relationships, Python may be a better language rather than forcing the problem into portable shell.

## 7. Guided A — prove the portable argument contract

Create the exact small script from the roadmap. Its job is to print every provided argument as one displayed item. Its implementation intentionally does not depend on Bash arrays.

```bash
cat > output/portable.sh <<'END' || exit 1
#!/bin/sh
for name in "$@"; do
  printf '<%s>\n' "$name"
done
END
sh -n output/portable.sh || exit 1
bash -n output/portable.sh || exit 1
sh output/portable.sh 'two words' '*' || exit 1
bash output/portable.sh 'two words' '*' || exit 1
```

Expected stdout (two lines from each invocation):

```text
<two words>
<*>
<two words>
<*>
```

The quoted caller arguments create two elements, not three. Quoted `"$@"` expands to those separate elements, even if a value contains whitespace or a wildcard. A fixed format avoids interpreting the value as a format string. The first word is a filename only when some later code gives it that meaning. In this script it is merely text.

Now use exact byte comparisons rather than relying on what the terminal appears to show. An explicit empty argument must produce `<>`; zero arguments must produce no output.

```bash
printf '<two words>\n<*>\n<>\n<-note.txt>\n' > output/expected-args.txt || exit 1
sh output/portable.sh 'two words' '*' '' '-note.txt' > output/sh-args.txt || exit 1
bash output/portable.sh 'two words' '*' '' '-note.txt' > output/bash-args.txt || exit 1
bash --posix output/portable.sh 'two words' '*' '' '-note.txt' > output/posix-args.txt || exit 1
cmp output/expected-args.txt output/sh-args.txt || exit 1
cmp output/expected-args.txt output/bash-args.txt || exit 1
cmp output/expected-args.txt output/posix-args.txt || exit 1
sh output/portable.sh > output/no-args.txt || exit 1
[ ! -s output/no-args.txt ] || exit 1
chmod u+x -- output/portable.sh || exit 1
./output/portable.sh 'two words' '*' '' '-note.txt' > output/direct-args.txt || exit 1
cmp output/expected-args.txt output/direct-args.txt || exit 1
printf 'argument contract: PASS\n'
```

Expected stdout: `argument contract: PASS`. A successful `cmp` is silent. If a comparison fails, stop and inspect the actual bytes or rerun the exact invocation in the private workspace. Do not substitute one script's output as the independent expected value. The four invocation paths above may share an implementation; record which actual interpreters were tested rather than claiming four distinct shells.

## 8. Guided B — discover a real compatibility difference

The following script declares its Bash dependency honestly. It holds three elements in an indexed array, then uses Bash's quoted array expansion. Both the empty value and literal wildcard should be preserved.

```bash
cat > output/bash-only.sh <<'END' || exit 1
#!/usr/bin/env bash
items=('two words' '*' '')
for item in "${items[@]}"; do
    printf '<%s>\n' "$item"
done
END
bash -n output/bash-only.sh || exit 1
bash output/bash-only.sh || exit 1
if sh -n output/bash-only.sh 2> logs/sh-array.err; then
    printf 'sh parser accepted array syntax; check implementation\n'
else
    rc=$?
    printf 'sh parser rejected array syntax: %s\n' "$rc"
fi
bash --posix output/bash-only.sh || exit 1
```

Expected first and last output groups in Bash (three lines each):

```text
<two words>
<*>
<>
```

The middle line depends on the selected `sh`. Dash versions without arrays typically reject the assignment in parsing; Bash used as `sh` may accept it. Read the captured diagnostic if rejected. The exact diagnostic wording and status are implementation-specific. Acceptance under `bash --posix` is a useful counterexample: POSIX mode alters Bash's semantics in specified contexts but does not act as a complete language-subset validator. Never change the script's shebang to `sh` merely because Bash accepts it in that mode.

### 8.1 Grammar errors versus unsupported commands

Some unsupported features are parsed as ordinary commands and fail only during execution. With a shell that does not implement `[[`, a simple double-bracket expression may be parsed as a command named `[[`. In contrast, the Bash array assignment above may be a parser error. Therefore `sh -n` can accept syntax while `sh file` still fails.

```bash
if sh -c '[[ x = x ]]' 2> logs/sh-test.err; then
    printf 'selected sh supports this double-bracket test\n'
else
    rc=$?
    printf 'selected sh did not run the test successfully: %s\n' "$rc"
fi
sh -c '[ x = x ]' || exit 1
printf 'portable test: PASS\n'
```

The first result is an observation, not a universal expectation. On a dash installation lacking `[[`, the failure often has status 127. The final line must be `portable test: PASS`. For a production compatibility check, inspect the interpreter, error text, documented semantics and functional test results together; a single feature probe cannot establish full conformance.

## 9. Guided C — pipeline compatibility and explicit failures

Recall that the ordinary pipeline status is normally the final command's status when `pipefail` is disabled. A feature probe must happen in a child process because an unsupported `set` option may terminate a noninteractive shell. Use a fixed test program, never a string constructed from user input. The probe below does not alter the parent shell or the actual system configuration.

```bash
sh -c 'false | true; printf "default sh pipeline=%s\n" "$?"'
if sh -c 'set -o pipefail; false | true; rc=$?; [ "$rc" -ne 0 ]' 2> logs/sh-pipefail.err; then
    printf 'selected sh: pipefail behavior observed\n'
else
    printf 'selected sh: pipefail unavailable or behavior not confirmed\n'
fi
bash -c 'set -o pipefail; false | true; printf "Bash pipefail pipeline=%s\n" "$?"'
```

Expected first line is `default sh pipeline=0` for the clean ordinary shells admitted here; expected last line is `Bash pipefail pipeline=1`. The middle line must match the behavior of the actual target. Do not memorize a fixed answer for dash or BusyBox: distributions may carry patches, and POSIX editions differ. A pipeline can fail because a downstream process intentionally stops reading, or because a stage actually failed; interpret statuses according to the operation's contract. Do not add `set -euo pipefail` to a portable script and assume all failures are detected.

For small bounded workflows that must support older sh deployments, an alternative is sequential processing with explicitly checked stages. When an intermediate file is required, create it inside a private workspace, check each producer and consumer, and clean up only owned artifacts. The following demonstrates the status logic without creating an actual failed intermediate file:

```bash
sh -c '
if false; then
    printf "stage 1 succeeded\n"
else
    rc=$?
    printf "stage 1 failed: %s\n" "$rc" >&2
    exit "$rc"
fi
printf "stage 2 should not run\n"
' > output/stage.out 2> logs/stage.err
rc=$?
printf 'checked stage status=%s\n' "$rc"
[ "$rc" -eq 1 ] && [ ! -s output/stage.out ] || exit 1
printf 'stage 1 failed: 1\n' > output/expected-stage.err || exit 1
cmp output/expected-stage.err logs/stage.err || exit 1
```

Expected stdout: `checked stage status=1`. Sequential checks can cost extra storage, latency and I/O compared with a streaming pipeline. They can also make stage boundaries explicit. For large workloads, avoid unbounded temporary buffering; select a runtime or orchestration tool that can handle streaming, cancellation, retries and backpressure deliberately. Revisit [error handling](38-bash-set-options-pipefail-and-error-handling.md) and [cleanup](39-bash-trap-cleanup-and-temporary-files.md) for the full mechanisms.

## 10. Utility portability is a separate problem

Changing shell syntax is not enough if your script relies on GNU-specific utility options. For example, GNU `stat -c` is not the same interface as BSD `stat` formatting. `date -d`, `readlink -f`, `sed -i`, `grep -P`, `find` options, `mktemp` templates and long options differ in availability or semantics across implementations. Some newer standards add individual features; always consult the target's documentation. `--` is useful when the particular utility recognizes it but is not a universally accepted argument in all commands. When calling a file utility with an operand starting with a hyphen, a controlled relative prefix such as `input/` can make it an unambiguous path without relying on a long-option convention.

Prefer common forms such as `printf`, `head -n 2`, `wc -l`, `cut -d ',' -f 2`, `cmp file1 file2` where their specific semantics meet the requirement. Common does not mean appropriate for all data. `wc -l` counts newline characters, not arbitrary logical records. `cut` with a delimiter does not understand a structured grammar such as CSV. `echo` has implementation-dependent treatment of backslashes and some options; prefer a fixed `printf` format for predictable text.

Other compatibility surfaces:

| Surface | Example failure | Engineering response |
|---|---|---|
| Utility availability | Minimal image lacks `head` or `cmp` | Explicit dependency list; approved image or fail clearly |
| Locale | Pattern ranges, sort order, diagnostic language differ | Set or record the intended locale; test multilingual data separately |
| Encoding / line endings | CRLF script fails on direct Linux invocation | Use LF source files; confirm target encoding and input contract |
| Filesystem | Case sensitivity, symlinks, ownership or permission semantics differ | Test on the actual approved filesystem; avoid shared-mount assumptions |
| Environment | Different PATH, cwd or startup variables | Define launch context; inspect actual interpreter and executable resolution |
| Runtime version | Feature absent despite expected executable name | Pin and test supported versions, or implement a documented alternative |
| Exit status | Utility reports false, not found, or I/O failure differently | Document statuses and test successful and failing cases |

Avoid guessing from `uname` or testing operating system names with a growing series of branches. A small validated feature check or a fixed supported-image contract is usually easier to maintain. If support requires many special cases, reconsider the language or packaging choice. A container image can make dependencies repeatable, but it does not prove the code behaves identically on arbitrary hosts; host mounts, architecture and permissions still matter.

## 11. Guided D — same read-only CLI, two language choices

### 11.1 Contract before code

We will implement one simple preview wrapper twice, keeping the interface identical. This is a comparison exercise rather than a comprehensive production filesystem boundary. All execution is limited to the newly created private lab with stable fixtures; no adversarial concurrent modification, privileged access or externally supplied executables are allowed. The wrapper accepts exactly two arguments: a line limit (`1` or `2`) and one of the listed synthetic filenames. It rejects other actions and paths before opening files. It does not create or overwrite input files. `head` output is the only successful stdout. Validation failures go to stderr.

| Condition | Required behavior |
|---|---|
| Exactly two arguments, valid limit and allowed regular readable fixture | Print at most requested lines; return 0 when reader succeeds |
| Wrong argument count, invalid limit or unapproved name | No successful stdout; status 2; fixed usage diagnostic |
| Missing, symbolic-link or unreadable fixture; invalid input directory | No successful stdout; status 1; fixed diagnostic |
| Reader returns nonzero after validation | Propagate actual reader status; output may be partial |

The caller must check both status and output; this is a streaming preview, not an atomic result publisher. The fixed directory and filename allowlist make the comparison bounded for this lab. They do not establish confinement against hostile hard links, replacement races or compromised executables. For those requirements, use appropriate process isolation and filesystem interfaces instead of expanding this exercise. The line limit bounds records, not bytes for arbitrary files; the only admitted inputs are the tiny synthetic fixtures. A real service needs independent size/time limits.

### 11.2 Implement the portable baseline

```bash
cat > output/preview-sh.sh <<'END' || exit 1
#!/bin/sh
# Read-only comparison exercise: run only in the admitted private lab.
usage() {
    printf 'usage: preview LIMIT NAME (LIMIT=1 or 2; synthetic name only)\n' >&2
}
if [ "$#" -ne 2 ]; then
    usage
    exit 2
fi
case $1 in
    1|2) lines=$1 ;;
    *) usage; exit 2 ;;
esac
case $2 in
    sample.txt|'with space.txt'|-note.txt|empty.txt) path=input/$2 ;;
    *) usage; exit 2 ;;
esac
if [ ! -d input ] || [ -L input ] || [ -L "$path" ] || [ ! -f "$path" ] || [ ! -r "$path" ]; then
    printf 'fixture unavailable\n' >&2
    exit 1
fi
# Controlled prefix makes a leading-hyphen basename a path, not an option.
head -n "$lines" "$path"
END
sh -n output/preview-sh.sh || exit 1
bash -n output/preview-sh.sh || exit 1
```

The grammar is the common baseline: `name() { ...; }`, `[ ... ]`, `case`, `||`, quoted variable expansion and ordinary command execution. Assignment context preserves the supplied filename in `path=input/$2`; the later use is quoted. The final reader is the final command, so its exit status is the script's exit status. No pipeline or `set -e` is needed. If you add a success message after the reader, you must capture or check the reader status first, or the message may mask failure.

### 11.3 Implement the Bash variant

```bash
cat > output/preview-bash.sh <<'END' || exit 1
#!/usr/bin/env bash
# Same contract as preview-sh.sh; Bash is an explicit dependency.
usage() {
    printf 'usage: preview LIMIT NAME (LIMIT=1 or 2; synthetic name only)\n' >&2
}
if (( $# != 2 )); then
    usage
    exit 2
fi
case $1 in
    1|2) lines=$1 ;;
    *) usage; exit 2 ;;
esac
case $2 in
    sample.txt|'with space.txt'|-note.txt|empty.txt) path=input/$2 ;;
    *) usage; exit 2 ;;
esac
if [[ ! -d input || -L input || -L $path || ! -f $path || ! -r $path ]]; then
    printf 'fixture unavailable\n' >&2
    exit 1
fi
reader=(head -n "$lines" "$path")
"${reader[@]}"
END
bash -n output/preview-bash.sh || exit 1
```

The second script replaces the numeric count test and file predicates with Bash syntax and builds a command vector. Its fixed reader and validated path remain data-safe within the stated contract. The array becomes valuable when optional flags must be added while preserving boundaries. For this small fixed command it is not inherently better than direct quoted invocation. Avoid using Bash simply because a feature exists; choose it when the feature materially reduces complexity and the dependency is acceptable.

### 11.4 Differential tests and independent expected results

A differential test runs multiple implementations against the same test vector. This detects disagreement but both implementations can share the same defect. Therefore compare each result with independent expected bytes, exact status and appropriate error output. Run the POSIX variant with actual `sh` and Bash, and the Bash variant with Bash. Do not invoke the Bash variant via `sh` as a supported use case.

```bash
printf 'alpha\nbeta\n' > output/expected-preview.txt || exit 1
sh output/preview-sh.sh 2 sample.txt > output/preview-sh.out 2> logs/preview-sh.err || exit 1
bash output/preview-sh.sh 2 sample.txt > output/preview-sh-bash.out 2> logs/preview-sh-bash.err || exit 1
bash output/preview-bash.sh 2 sample.txt > output/preview-bash.out 2> logs/preview-bash.err || exit 1
for result in output/preview-sh.out output/preview-sh-bash.out output/preview-bash.out; do
    cmp output/expected-preview.txt "$result" || exit 1
done
for diagnostic in logs/preview-sh.err logs/preview-sh-bash.err logs/preview-bash.err; do
    [ ! -s "$diagnostic" ] || exit 1
done
printf 'same preview contract: PASS\n'
```

Expected stdout: `same preview contract: PASS`. Next, test a filename containing a space, a leading-hyphen basename, an empty file, invalid limit, unapproved readable sentinel, traversal, and missing arguments. This guided harness is Bash; it does not pretend to be part of the portable deliverable. Its `check` function receives a fixed expected status, expected output file and expected diagnostic file before the actual command vector. `"$@"` forwards the vector unchanged. Each test writes only the two harness-owned files in the private workspace, reusing them intentionally.

```bash
printf 'one\nsecond\n' > output/expected-space.txt || exit 1
printf 'dash\n' > output/expected-dash.txt || exit 1
: > output/expected-empty.txt || exit 1
printf 'usage: preview LIMIT NAME (LIMIT=1 or 2; synthetic name only)\n' > output/expected-usage.err || exit 1
printf 'fixture unavailable\n' > output/expected-fixture.err || exit 1
check() {
    local want=$1 expected_out=$2 expected_err=$3 got
    shift 3
    "$@" > output/check.out 2> logs/check.err
    got=$?
    [ "$got" -eq "$want" ] || return 1
    cmp "$expected_out" output/check.out || return 1
    cmp "$expected_err" logs/check.err || return 1
}
for implementation in sh bash; do
    if [ "$implementation" = sh ]; then
        script=output/preview-sh.sh
    else
        script=output/preview-bash.sh
    fi
    check 0 output/expected-space.txt output/expected-empty.txt "$implementation" "$script" 2 'with space.txt' || exit 1
    check 0 output/expected-dash.txt output/expected-empty.txt "$implementation" "$script" 1 -note.txt || exit 1
    check 0 output/expected-empty.txt output/expected-empty.txt "$implementation" "$script" 2 empty.txt || exit 1
    check 2 output/expected-empty.txt output/expected-usage.err "$implementation" "$script" 3 sample.txt || exit 1
    check 2 output/expected-empty.txt output/expected-usage.err "$implementation" "$script" 1 sentinel.txt || exit 1
    check 2 output/expected-empty.txt output/expected-usage.err "$implementation" "$script" 1 ../input/sample.txt || exit 1
    check 2 output/expected-empty.txt output/expected-usage.err "$implementation" "$script" || exit 1
    printf '%s: seven cases PASS\n' "$implementation"
done
```

Expected stdout:

```text
sh: seven cases PASS
bash: seven cases PASS
```

The checks pass only if stdout, stderr and status agree. The sentinel is deliberately readable yet not authorized by the wrapper; its rejection illustrates the difference between filesystem permissions and application-level authorization. Never use real private files as a rejection test. To test an unavailable input directory without changing the original fixtures, use a controlled separate directory containing no `input` folder:

```bash
mkdir -- output/no-input || exit 1
(
    cd -- output/no-input || exit 1
    sh ../preview-sh.sh 1 sample.txt
) > output/missing-sh.out 2> logs/missing-sh.err
rc=$?
[ "$rc" -eq 1 ] || exit 1
cmp output/expected-empty.txt output/missing-sh.out || exit 1
cmp output/expected-fixture.err logs/missing-sh.err || exit 1
(
    cd -- output/no-input || exit 1
    bash ../preview-bash.sh 1 sample.txt
) > output/missing-bash.out 2> logs/missing-bash.err
rc=$?
[ "$rc" -eq 1 ] || exit 1
cmp output/expected-empty.txt output/missing-bash.out || exit 1
cmp output/expected-fixture.err logs/missing-bash.err || exit 1
printf 'missing-directory contract: PASS\n'
```

Expected stdout: `missing-directory contract: PASS`. This demonstrates that scripts using relative paths depend on the launch directory, not the location of the script file. To support arbitrary launch locations, specify a trusted absolute root or deliberately derive one with an appropriate, tested path-resolution strategy. That is a separate interface requirement; do not silently change the example's contract.

## 12. When shell automation becomes the wrong abstraction

Shell is excellent at launching commands, connecting streams, applying small conditional decisions, and orchestrating operating-system workflows. Bash extends that capability with arrays and more expressive syntax. The fundamental model is still command and stream oriented: a variable is generally a string (or collection of strings), commands communicate using arguments, streams, file state and exit statuses, and process lifecycle is explicit. Complex structured state, typed validation, detailed exceptions and application-level invariants can require increasingly elaborate conventions in shell.

Python is a general-purpose programming language with a different abstraction: native data structures, functions and modules, exceptions, structured parsers, testing libraries, and OS APIs. It can still invoke external tools while retaining structured program logic. Its `csv` and `json` libraries handle specified data formats; `pathlib` models platform path conventions; `subprocess` supports passing structured argument sequences and obtaining return codes; tests can directly exercise functions without launching an entire script every time. None of these automatically solve security, correctness or concurrency. Input must still be authorized, validated and bounded. Avoid shell reparsing of user data, including Python subprocess interfaces configured to run shell commands. Keep explicit command vectors and verify subprocess return values.

### 12.1 A concrete CSV counterexample

A common beginner assumption is that CSV can always be parsed by splitting on commas and processing one line per record. A CSV dialect can allow a comma inside a quoted field and a newline inside a quoted field. The following synthetic file has a header and two logical records, one with an embedded newline. We are not implementing a parser now; we are proving why a simplistic string approach does not satisfy the requirement.

```bash
cat > input/example.csv <<'END' || exit 1
id,city,note
1,"New York, NY",ok
2,Delhi,"first line
second line"
END
printf 'physical newline count: '
wc -l < input/example.csv || exit 1
cut -d ',' -f 2 input/example.csv || exit 1
```

Expected output on the admitted GNU utilities (some other implementations pad the number with spaces):

```text
physical newline count: 4
city
"New York
Delhi
second line"
```

The second data record spans two physical lines. A logical-record count would be three including the header, or two excluding it. `wc` is correct about newlines; it is simply answering the wrong question. `cut` correctly extracts the second delimiter-separated field where a delimiter exists and, without `-s`, prints a line with no delimiter unchanged. It does not track CSV quote state. The desired city values are `New York, NY` and `Delhi`; the output plainly fails that semantic contract. Even adding more regular expressions can produce a fragile parser when escaping, dialects, missing values and malformed records matter.

For the eventual implementation, select a real CSV-aware library or trusted specialized tool; define the dialect, encoding, newline handling, header validation, record-size limits, malformed-record policy and output contract. Python's standard library is an appropriate candidate for that later discipline, not an automatic answer to every data-processing task. A specialized utility may suffice if it already supports the exact format and error semantics. This lesson stops at the design decision and test evidence; there is no Python implementation to memorize.

### 12.2 Engineering complexity and resource trade-offs

| Dimension | POSIX shell | Bash | Python |
|---|---|---|---|
| Deployment | Often present in minimal Unix-like systems; verify | Requires Bash and expected version | Requires Python runtime and compatible dependencies |
| Best-fit workload | Small, portable command orchestration | Richer bounded command workflows | Structured application logic, parsing, larger state |
| Data | Arguments and text streams; positional parameters | Adds arrays and richer conditions | Lists, dictionaries, structured records and libraries |
| Errors | Status and explicit checks | Status, `PIPESTATUS`, traps and options | Exceptions, explicit results and subprocess status |
| Testability | Process-level inputs/outputs, small functions | Same plus richer shell constructs | Direct unit tests, integration tests and richer isolation patterns |
| Performance | Efficient for a few existing native tools | Similar for orchestration; avoid unnecessary process launches | Can avoid repeated process launches; may add startup/runtime cost |
| Cross-platform | Requires compatible sh and utilities | Requires Bash and target tools | Language often portable; filesystem and external command assumptions still need tests |
| Maintenance | Clear for small flows; complexity rises with ad hoc encoding | More expressive when Bash is guaranteed | More explicit structures for growing application logic; packaging adds obligations |
| Security | Careful quoting and strict boundaries essential | Arrays help preserve arguments, not authorization | Structured APIs reduce some quoting pitfalls, not trust or validation requirements |

A rough performance model illustrates why implementation choice is contextual. If a loop starts 1,000 external processes, and an assumed process-launch overhead is 2 ms per launch, launch overhead alone would be about 2,000 ms (2 seconds). This is hypothetical, not a measured benchmark. If an existing tool can handle all records in one invocation, the launch overhead component may be much lower. A Python implementation might process records in one process, but a native streaming tool could still be faster than Python. Measure representative input, CPU time, memory, I/O, process count and end-to-end correctness before claiming a performance improvement. Do not launch 1,000 processes as a lesson exercise.

Concurrency is similar: shell background jobs are useful for small, supervised tasks but robust cancellation, bounded parallelism, timeouts, backpressure and retry state can become difficult to maintain. Python has libraries for those needs, but complex orchestration or durable distributed execution may require dedicated systems. Do not confuse a longer script with a reliable service.

## 13. Language selection as an engineering decision

Start with requirements, not the language you most recently learned. Ask: What are the target environments? Which runtime is guaranteed? Is input a simple list of trusted filenames or structured records? How many errors and recovery paths are there? What must be tested? How will deployment, updates and incident diagnosis work? Does the operation require multi-user security or durable state? Which tool already implements the required semantics?

```text
Is this primarily a small, bounded command orchestration task?
  |-- yes: is broad sh compatibility a real deployment requirement?
  |         |-- yes: use common sh baseline + verified utility interfaces
  |         `-- no: use Bash if it materially simplifies the workflow
  `-- no: is a trusted existing tool sufficient for the data contract?
            |-- yes: use it; wrap only as needed
            `-- no: prefer Python for structured application logic

At every branch: verify authorization, failure behavior, dependencies,
resource bounds, maintainability, and the actual supported environment.
```

There is no magic threshold such as 50 or 100 lines that determines when to migrate. A 20-line shell script can be dangerously complex if it manipulates hostile data or coordinates recovery; a longer but linear wrapper may still be clear. Useful migration signals include repeated parsing hacks, several interacting collections, nested retry/state rules, increasing platform-specific branches, difficult testing, and a need to model domain concepts explicitly.

### 13.1 Worked ADR: ten-command local wrapper

**Context:** A team needs a local wrapper that checks a directory, launches about ten fixed approved commands, reports failures and cleans up a private temporary directory. The target deployment is a controlled Linux image with `/bin/sh` and basic utilities. Input is a small known argument list. No structured record parsing is needed.

**Decision:** Use portable sh with explicitly checked stages if all ten utility interfaces are available and portable enough for the target images. If a later requirement needs several optional argument vectors or Bash-only features and every target can guarantee Bash, a documented Bash dependency may be preferable to fragile string reconstruction.

**Alternatives:** Bash could provide arrays and richer status handling; Python could provide richer tests and structures. Both add runtime requirements not needed for the current bounded task. An existing job runner may already satisfy the workflow, eliminating bespoke scripting.

**Consequences:** Small dependency footprint and clear command-level failure boundaries. Need to verify utility versions, permissions, cwd, cleanup and all failure cases. Do not require `pipefail` without verified support. For intermediate files use a secure resource lifecycle. If the wrapper needs persistent state or multiple recovery strategies, reassess.

**Verification:** Run actual target `sh` implementations and compare stdout, stderr, statuses, input preservation and cleanup across normal, missing-input and command-failure cases. Record the supported environment matrix, including untested images. Reject deployment if mandatory gates are missing.

### 13.2 Worked ADR: complex CSV validation and transformation

**Context:** A data-engineering job must validate large CSV inputs with quoted delimiters, embedded newlines, encoding requirements, numeric field constraints and duplicate identifiers. It must distinguish invalid records from storage failures and report deterministic rejection counts.

**Decision:** Use a CSV-aware parser in Python or an existing data-processing utility that demonstrably satisfies the full data contract. Prefer Python if the team must implement evolving validation rules, structured reports and reusable tests. Keep any shell wrapper small, responsible only for approved environment setup and invocation.

**Alternatives:** Portable shell with `cut` and line loops is unsuitable for the given grammar; Bash arrays can preserve fields once parsed, but do not supply a CSV parser. A vetted specialized utility may be simpler if all constraints are supported.

**Consequences:** Requires a managed Python runtime and dependency policy, schema and format definitions, explicit error handling, bounded memory and tests. Parser correctness, streaming behavior and security remain responsibilities, not automatic benefits.

**Verification:** Include commas inside quotes, embedded newlines, invalid encodings, missing fields, duplicates, malformed records and I/O errors. Independently determine expected accepted/rejected records and failure statuses. Defer implementation to the Python and data-processing stages.

### 13.3 Applications across the curriculum

| Discipline | Useful shell role | When to switch or delegate |
|---|---|---|
| Software / backend engineering | Build/test entrypoint, developer setup | Application routing, validation and domain logic |
| Data engineering | Trigger a known ingestion tool, inspect files | CSV/JSON/schema processing, reconciliation and large data structures |
| DevOps / SRE / platform | Bounded health-check or release wrapper | Durable deployment state, multi-node coordination, complex retries |
| ML / MLOps | Launch an approved training job, check artifacts | Data validation, model evaluation, experiment tracking and orchestration |
| Generative AI / agents | Start a vetted local process with fixed arguments | Tool authorization, structured model outputs, state and untrusted user input |
| Cloud / AI infrastructure | Controlled local inventory and provisioning entrypoints | Resource lifecycle, concurrency, cost budgets and access controls at scale |

A secure AI tool wrapper is not made safe by switching from Bash to Python. Do not allow model-generated strings to become arbitrary programs. Keep approved actions, explicit argument interfaces, human authorization where required and independently verified outcomes. The security principles from lesson 41 remain relevant in every language.

## 14. Validation workflow and troubleshooting

A release claim should include three kinds of evidence: source compatibility (language and documented utility interfaces), deployment compatibility (actual interpreters and versions), and functional compatibility (verified behavior under valid and invalid inputs). Syntax checking is necessary but insufficient. Run the interpreter's own syntax check before execution, then run ShellCheck with the correct dialect if approved and available. Static analysis does not execute your script or prove portability. In particular, an older ShellCheck warning about `pipefail` may reflect an older POSIX baseline. Match warnings to the actual supported standard and target behavior; do not suppress compatibility findings just to obtain a green report.

```bash
if command -v shellcheck >/dev/null 2>&1; then
    shellcheck --version
    shellcheck -s sh output/portable.sh output/preview-sh.sh
    sh_lint=$?
    shellcheck -s bash output/bash-only.sh output/preview-bash.sh
    bash_lint=$?
    printf 'static analysis statuses: sh=%s bash=%s\n' "$sh_lint" "$bash_lint"
else
    printf 'ShellCheck unavailable: static-analysis gate pending\n'
fi
```

The optional block is a diagnostic, not a complete release gate. Nonzero statuses must be investigated. If ShellCheck is missing, do not install software in this lab merely to pass. Follow approved installation guidance separately from [debugging lesson 40](40-bash-debugging-bash-n-bash-x-and-shellcheck.md), then perform the missing check. No output or clean lint result is promised for an untested tool/version. Never trace scripts containing real credentials; tracing executes commands and can expose values.

| Symptom | Likely cause | First safe diagnostic or correction |
|---|---|---|
| `Syntax error` near `(` | Bash array used under an incompatible sh | Inspect shebang; run target `sh -n` and `bash -n` on reviewed file |
| `[[` not found | Shell interpreted it as a command | Identify shell; use a correct portable test or require Bash |
| Illegal `set` option | Deployment shell lacks feature | Check standard baseline and actual option support in a child shell |
| `bad interpreter` | Interpreter path unavailable or CRLF | Inspect first line and file format; do not change `/bin/sh` |
| Unknown utility option | Different utility implementation | Read its local manual, record version and use approved interface |
| File with spaces splits | Unquoted expansion | Restore quoted arguments and verify empty/space/wildcard cases |
| Script status 0 but result wrong | Semantic bug or masked failure | Independent expected bytes and explicit stage checks |
| `Permission denied` | Execute/read permission or mount restriction | Verify intended file and mount; do not escalate privileges |
| Works interactively but fails in CI | Different shell, PATH, cwd, locale or image | Compare actual launch contract and dependency inventory |
| Bash POSIX mode succeeds but dash fails | Bash still accepts extensions | Test real target shell; change code or dependency declaration |
| Python installed but program fails elsewhere | Dependencies, encoding, OS APIs, paths differ | Manage runtime versions and test target environments in later discipline |

A portability matrix is a living artifact. Record each row separately (for example, actual sh, actual Bash, optional dash, optional BusyBox ash, and target OS image). Include interpreter path, package/version, flags, fixture checks and untested features. Native Linux, Ubuntu VM, WSL and containers may have distinct filesystems and versions; passing a Debian container does not automatically verify those environments. If an optional interpreter is not installed, record “not tested” rather than installing or pretending to have executed it.

## 15. Independent practice — do not copy a complete solution

Perform these activities in a fresh admitted synthetic workspace using the same safety rules. Do not run against earlier work or real datasets. Write your predictions before running the tests, and preserve evidence before cleanup.

**Exercise 1 — portable argument receiver.** Write a portable `sh` script accepting zero or more arguments, emitting one fixed-format line per element with an index. Include empty, space-containing, leading-hyphen and wildcard values. Derive expected output independently. Run it with actual target `sh`, Bash and direct execution where admitted. Explain why testing only Bash would be insufficient. Acceptance: same expected bytes and status for all supported invocations, no argument loss and no external side effects.

**Exercise 2 — repair a compatibility defect.** Design a tiny Bash-only script using one array and a double-bracket condition; declare Bash. Then design a portable counterpart with the same small single-list interface. Do not attempt to encode a general multi-array data structure in one string. Predict a syntax or runtime incompatibility when using the wrong interpreter; test only the harmless synthetic script. Acceptance: accurate explanation of the failure stage, correct shebangs, independent expected results and documented differences.

**Exercise 3 — failure contract.** Extend a read-only wrapper in a fresh workspace so it checks two sequential stages. Use a deterministic failing child command rather than damaging a file or system resource. Demonstrate no success message after stage one fails, preserve the original failure status, and verify stderr. Compare the behavior under target `sh` and Bash. Acceptance: explicit stage handling without assuming pipeline options; no unintended modifications.

**Exercise 4 — utility interface review.** Pick three utilities from this module and inspect their installed documentation. Identify one option whose portability is uncertain; compare the documented target interfaces without executing a destructive command. Write a matrix with supported, unsupported and not-tested entries. Acceptance: separate language and utility claims; cite the actual consulted manuals in your own evidence notes, no universal assertion.

**Exercise 5 — ADR.** Prepare two concise ADRs of your own: a small ten-command local engineering wrapper and a complex CSV parser/validator. Use the following headings: context, requirements, decision, alternatives, consequences, verification, reassessment trigger. Include a different target environment or constraint from the guided ADRs. Acceptance: justified runtime choice, explicit failure model and test plan, realistic resource and maintenance trade-offs, no Python implementation required.

## 16. Knowledge checks and mastery gate

Answer before looking back at the explanations. Use the earlier lessons for remediation, not a supplied complete independent solution.

1. Is POSIX an installed shell? What does the name `sh` tell you and what does it not tell you?
2. A file starts with `#!/bin/bash`; which interpreter reads it when executed as `sh file`? Why does the shebang not win?
3. Why can `bash --posix` accept an array? Why does that not prove an array is portable?
4. What happens to a literal `*` and an empty argument in `for value in "$@"`? How does this differ from unquoted expansion?
5. Which type of failure can be missed by `sh -n`? Give an example from the guided test.
6. Why is `pipefail` a deployment feature to verify rather than simply an old “Bash-only” label?
7. Can a standard shell script depend on a nonstandard utility? Give a concrete example.
8. Why is matching the outputs of two implementations weaker than comparing each against independent expected bytes?
9. Why does `wc -l` not count logical CSV records? Why is `cut -d ','` not a general CSV parser?
10. What security controls still matter when rewriting shell code in Python?
11. How would you decide whether Bash or Python is appropriate for a command wrapper with several independent data maps and evolving retry policies?
12. What must be recorded before claiming portability to a new CI environment?

Self-assess each response: 0 = unable to explain, 1 = partially correct, 2 = clear explanation with mechanism and appropriate limitation. There are 12 questions, so the maximum is 24. A suggested threshold is 20/24 (83.33%), with no zero on questions 2, 3, 4, 6, 8, 9 or 10. The numerical threshold alone is not sufficient: all five independent exercises must meet their acceptance criteria, and the learner must demonstrate safe execution, evidence integrity and the ability to defend language choice. If optional static analysis or a required target shell cannot be tested, record that gate as pending rather than claiming completion. A portability claim restricted to the verified environment may still be documented; a broader deployment claim must remain pending. These are lesson-level criteria, not a substitute for the module assessment or Stage 1 mastery gates.

## 17. Evidence, cleanup and next steps

The printed results in this lesson are expected behavior for the given fixtures or explicitly environment-dependent alternatives. Your own observed results must be recorded separately. Before cleanup, record: interpreter resolution and versions, environment type, selected feature baseline, utility assumptions, syntax-check results, actual output/status comparisons, rejection tests, optional static-analysis status, limitations, ADRs and unresolved questions. Do not copy sensitive environment dumps. Use a learner-approved evidence location or your private notes; do not place new evidence into the cleanup directory without updating its explicit cleanup plan. The following checks validate that the original input fixtures remain unchanged by the guided preview activities. The separately introduced CSV fixture has independently specified bytes as well.

```bash
printf 'alpha\nbeta\ngamma\n' | cmp - input/sample.txt || exit 1
printf 'one\nsecond\n' | cmp - 'input/with space.txt' || exit 1
printf 'dash\n' | cmp - input/-note.txt || exit 1
[ -f input/empty.txt ] && [ ! -s input/empty.txt ] || exit 1
printf 'keep-me\n' | cmp - input/sentinel.txt || exit 1
printf 'id,city,note\n1,"New York, NY",ok\n2,Delhi,"first line\nsecond line"\n' | cmp - input/example.csv || exit 1
printf 'six fixtures preserved: PASS\n'
```

Expected stdout: `six fixtures preserved: PASS`. If any check fails, preserve the workspace and investigate; do not clean up and declare success. No independent practice artifacts are included in the guided cleanup below. Use a separate fresh workspace for independent practice, and clean it only according to your own reviewed inventory.

Only after evidence is retained and the current physical path is confirmed as the exact new lab directory, remove the explicitly named synthetic artifacts. This is the Bash lab wrapper, not part of the portable script. The check prevents obvious path mistakes but is not an adversarial-race security guarantee. `rm -i` requests confirmation for each named file; read each prompt, confirm only the expected fixture and answer no to anything unfamiliar. If an unexpected file exists, leave it for inspection. No `rm -r`, wildcard removal, privilege escalation, forced removal, or changes to actual home/configuration files are needed.

```bash
[[ -n ${lab-} && $lab == "$HOME"/linux-portable.* && $(pwd -P) == "$lab" ]] || exit 1
printf 'cleanup target: %s\n' "$lab"
rm -i -- input/sample.txt 'input/with space.txt' input/-note.txt input/empty.txt input/sentinel.txt input/example.csv \
  output/portable.sh output/bash-only.sh output/expected-args.txt output/sh-args.txt output/bash-args.txt output/posix-args.txt output/no-args.txt output/direct-args.txt \
  output/stage.out output/expected-stage.err output/preview-sh.sh output/preview-bash.sh output/expected-preview.txt output/preview-sh.out output/preview-sh-bash.out output/preview-bash.out \
  output/expected-space.txt output/expected-dash.txt output/expected-empty.txt output/expected-usage.err output/expected-fixture.err output/check.out output/missing-sh.out output/missing-bash.out \
  logs/sh-array.err logs/sh-test.err logs/sh-pipefail.err logs/stage.err logs/preview-sh.err logs/preview-sh-bash.err logs/preview-bash.err logs/check.err logs/missing-sh.err logs/missing-bash.err || exit 1
rmdir -- output/no-input input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
unset lab
printf 'guided workspace released\n'
```

If a step fails, inspect the exact named path and reason. `rmdir` refuses nonempty directories, so a skipped confirmation or unexpected content is not silently destroyed. The child shell may now be closed using `exit` (only after confirming it is the clean lab child). No installation or configuration restoration is required because none was performed. Revisit [safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) and [temporary-resource cleanup](39-bash-trap-cleanup-and-temporary-files.md) if uncertain.

This completes the theoretical sequence of the module. It does not establish learner mastery or authorize skipping the practical assessments. The next scheduled file is [Lab 01 — Terminal navigation and help scavenger hunt](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md). Later, [Lab 06 — Bash arguments, conditions, loops and functions](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) and [Lab 07 — ShellCheck, debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) reinforce the scripting checks. The [reliable command-line job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) applies the language and failure contracts in a larger project. Complete the [module mastery assessment](../mastery-assessment.md) at the appropriate point. The module's theoretical progression has prepared you to choose an interpreter deliberately, build a safe command interface and know when a broader programming language or specialized tool is justified.
