# 35 — Bash Functions, Local Variables and Return Status

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC07-Bash-Scripting-Fundamentals-and-Control-Flow/` |
| Scheduled position | 36 of 62 (original lesson 35) |
| Level | Beginner to advanced within foundational Bash functions |
| Suggested effort | 90–140 minutes plus independent practice |

## 1. Purpose and outcomes

Imagine a dataset inspection script that checks six files. For each file it validates the name, checks its type, reads its first line and reports a failure if necessary. Copying the same commands six times is tedious and makes corrections risky: one copy may be fixed while another still contains the original defect. A function gives a named, reusable implementation to a particular responsibility. A loop can call that implementation repeatedly without duplicating it.

Functions are the next step from knowing commands and control flow to designing small, maintainable programs. They are not merely shortcuts: they need an interface, defined input, meaningful output, a status contract and understood side effects. A function that prints an error but returns success is not reliable, even when its code looks clean.

By the end, you should be able to define and invoke functions, pass and forward arguments without losing boundaries, explain global/local and dynamic scope, distinguish stdout from return status, capture textual results safely, preserve a failing command's status, and organize and independently test a small Bash CLI. You should also be able to predict which state changes survive a function call and identify when a separate process is a better boundary.

## 2. Prerequisites, scope and learning method

| Reuse | What you should already be able to do |
|---|---|
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve spaces, empty strings and literal metacharacters. |
| [16 — file descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [19 — status](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Separate streams; capture `$?` immediately. |
| [24 — substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture text with `$(...)`, not a status code. |
| [30 — scripts](30-bash-scripts-shebang-execution-and-arguments.md), [31 — parameters](31-bash-parameters-positional-arguments-and-shift.md) | Run a reviewed script explicitly with Bash; use `$#`, `$1`, `"$@"` and `shift`. |
| [32 — tests](32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — branches](33-bash-if-elif-else-and-case.md), [34 — loops](34-bash-for-while-until-and-loop-control.md) | Validate input; branch on command status; iterate over a finite list. |

Entry check: predict the two arguments passed by `demo 'two words' ''`; explain why `false; printf 'done\n'` can have status zero; explain why `$(...)` drops trailing newlines. If you cannot, revisit the corresponding lessons before this one. Review the stage overview's safe-command policy and admission requirements before practical execution.

Study each example by predicting output, status and state, then running it and comparing actual evidence. The Bash blocks below form one ordered guided session, not independent snippets; run them in order unless marked otherwise. All displayed results are **expected**, not claims about your machine. Independent tasks at the end have no complete solutions.

Scope: Bash functions and their interfaces, not object-oriented programming, general-purpose libraries, distributed services, recursive algorithm design or production orchestration. Arrays belong to [36](36-bash-indexed-and-associative-arrays.md); option parsing to [37](37-bash-getopts-and-script-help.md); strict-mode subtleties, traps, static analysis and secure scripting to [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md)–[41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md). Portability decisions are expanded in [42](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md).

## 3. Lab admission and reproducible setup

Use a dedicated normal-user Bash session on approved Linux, Ubuntu VM, or WSL 2 Linux home; a restricted container is acceptable for these noninteractive examples if authorized and not root. No network, cloud resources, installs, credentials, production files or `sudo` are needed. A private directory is a convenience boundary, not an adversarial sandbox. Do not use a shared or concurrently modified directory, Windows host mount, symlinked home or unknown data. Use a separate clean lab shell (see lesson 22), no untrusted startup configuration, exported functions or `BASH_ENV`. Do not copy prompt markers or expected output. Stop if any setup command fails.

Check prerequisites before creating files. `id -u` must be nonzero; do not proceed as root. Confirm `HOME` denotes your admitted Linux home, `PATH` is trusted and tools resolve as intended. Check version and help without printing full environment or command history. The examples assume ordinary Bash defaults with errexit, nounset, pipefail, nocasematch and lastpipe off; the lab shell is disposable, not a place to change your real session defaults.

```bash
id -u
printf 'Bash=%s\n' "$BASH_VERSION"
command -v bash head cat cmp mktemp mkdir rm rmdir ln chmod
command -v sh
```

The final `sh` check is optional; skip the portable comparison if it is unavailable. If a required tool is missing, use documentation and mark the relevant live check pending. No unapproved installation. In the dedicated session only, initialize these options and create a fresh private lab. `umask 077` restricts permissions of new objects; `mktemp -d` creates a unique directory instead of guessing a shared name. Verify the printed physical path before writing; do not reuse a previous fixture. The parent path is never a deletion target.

```bash
set +e +u
set +o pipefail
shopt -u nocasematch lastpipe
umask 077
lab=$(mktemp -d -- "$HOME/bash-functions.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after successful creation and verification, create these exact synthetic objects. The empty file, blank-first-line file, space-containing name, directory and symbolic link deliberately exercise different validation outcomes. The link points only to the owned fixture. No file contents are secret.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'two words\nsecond\n' > 'input/with space.txt'
printf '\nsecond\n' > input/blank.txt
: > input/empty.txt
mkdir -- input/folder
ln -s -- sample.txt input/link.txt
printf 'restricted\n' > input/unreadable.txt
chmod u-r -- input/unreadable.txt
```

`chmod u-r` is deliberately restricted to this new synthetic file to demonstrate a read-permission failure. It must be restored with `chmod u+r` during cleanup. Never test permissions on real data. The expected unreadability depends on normal-user access, filesystem permission support and the absence of privileged bypass; if `test -r input/unreadable.txt` succeeds, mark that case unsupported and do not tighten permissions further. A failed setup must be diagnosed, not worked around with privilege escalation.

## 4. Function fundamentals: definition versus invocation

A function is a shell-managed name associated with a compound command. The definition registers the body; it does not execute the body. Calling the name makes the shell run the body. The common form is `name() { commands; }`. A newline or semicolon separates the last command from `}`; braces are reserved words and must be separated appropriately. The parentheses in the definition do not list formal parameters. Bash also supports `function name { ...; }` and `function name() { ...; }`; prefer the first common form for clarity and portability of the definition syntax.

```bash
lesson_greet() {
    printf 'hello\n'
}
printf 'defined\n'
lesson_greet
lesson_greet
```

Expected stdout:

```text
defined
hello
hello
```

The definition runs once and each invocation executes the body again. No executable file named `lesson_greet` is needed. Invoke with `lesson_greet`, not `lesson_greet()` or `./lesson_greet`. In Bash, an ordinary direct call executes in the current shell execution environment. It is not automatically a new process; external utilities called from the body still have their usual execution behavior. Aliases and command lookup rules from lesson 13 still matter. Use names that describe a responsibility and avoid names like `cat`, `head` or `test` that shadow ordinary commands. `type` identifies how a name resolves; `declare -f NAME` displays a Bash function definition; `declare -F NAME` lists its name. Do not dump all functions from a real shell, which may contain private configuration.

```bash
type -t lesson_greet
declare -F lesson_greet
```

Expected: `function`, then `lesson_greet` in this clean default shell. Function names exist in the defining shell until removed or that shell exits. A fresh Bash normally does not automatically receive ordinary functions; Bash has an export extension, but this course avoids exporting functions across trust boundaries. A function can be invoked only once its definition has executed. A script that calls a function before its definition has run may get command-not-found or resolve an unintended external command. Define helpers before the entry point.

## 5. Arguments and invocation frames

Functions take arguments like other commands: `greet 'two words'`. During the call, the shell temporarily supplies a new positional parameter list. `$#` counts function arguments, `$1` is its first argument, `"$@"` expands to the original individual arguments. `$0` remains the shell or script name, not the function name. Bash exposes `FUNCNAME` for diagnostics, but no such feature is required for the following interface.

```bash
lesson_args() {
    printf 'count=%s\n' "$#"
    local arg
    for arg in "$@"; do
        printf '<%s>\n' "$arg"
    done
}
lesson_args 'two words' '' '*'
lesson_args
```

Expected stdout: `count=3`, `<two words>`, `<>`, `<*>`, then `count=0` on separate lines. An explicitly empty string counts as one argument. With no arguments the loop runs zero times. Do not replace this loop with `for arg in $@`: splitting and globbing change the input. A format string is fixed, and user data is an operand, not a format or shell program.

Function calls can themselves call other functions. The caller's positional parameters are restored after return, even when a callee uses `shift` or `set --` to alter its own list.

```bash
lesson_consume() {
    if [ "$#" -eq 0 ]; then return 2; fi
    printf 'consume=%s\n' "$1"
    shift
    printf 'remaining=%s\n' "$#"
}
(
    set -- outer 'two words'
    lesson_consume inner next
    printf 'caller=%s count=%s\n' "$1" "$#"
)
```

Expected: `consume=inner`, `remaining=1`, `caller=outer count=2`. The parentheses intentionally isolate the demonstration's `set --` from your original lab shell. Within that subshell the function call itself is direct. Validate count before expanding `$1`; when nounset is enabled an absent parameter can abort the shell rather than return your desired usage status.

## 6. Local and global variables: the state model

A variable assigned outside a function is ordinarily visible inside it. A function assignment without a local declaration can change the existing visible variable; if no applicable variable exists it normally creates a shell-global variable. This is not identical to an exported environment variable: export controls what is supplied to child programs, while scope controls which shell binding a reference accesses. Neither is a credential vault.

```bash
lesson_label=parent
lesson_global_change() {
    lesson_label=changed
}
lesson_global_change
printf 'global=%s\n' "$lesson_label"
lesson_label=parent
lesson_local_change() {
    local lesson_label=temporary
    printf 'inside=%s\n' "$lesson_label"
}
lesson_local_change
printf 'outside=%s\n' "$lesson_label"
```

Expected: `global=changed`, `inside=temporary`, `outside=parent`. The local binding shadows the existing variable for the call. After return, the previous binding is visible again; no manual restoration assignment is needed. A local variable that has no outer counterpart goes out of scope after the function completes. `local` is a Bash builtin for functions; using it at top level is an error. `local name=value` is appropriate for simple literal assignments; for a command substitution that can fail, split declaration and assignment (section 10). Do not assume a bare `local name` is a meaningful initialized value; set a known default or assign before reading, especially under nounset and differing inheritance options.

### Dynamic scope — a called function can see the caller's local

Unlike languages with lexical local scope, Bash resolves ordinary variables through the active chain of calls. A helper can read or write a caller's local variable if it does not create its own shadowing binding. This matters even if the helper was defined earlier, outside the caller.

```bash
lesson_context=global
lesson_show_context() {
    printf 'visible=%s\n' "$lesson_context"
}
lesson_nested_context() {
    local lesson_context=outer-local
    lesson_show_context
}
lesson_show_context
lesson_nested_context
lesson_show_context
```

Expected: `visible=global`, `visible=outer-local`, `visible=global`.

```text
Global frame: lesson_context = global
  call lesson_nested_context
    local binding: lesson_context = outer-local
    call lesson_show_context
      no own binding -> resolve caller's local -> outer-local
    return from show
  return from nested -> local binding disappears
Global frame: lesson_context = global
```

A helper that writes `lesson_context=...` without its own local can modify the nearest visible binding. Prefer explicit arguments, local scratch names and documented outputs rather than hidden dependencies. The following demonstrates how passing a value explicitly makes the dependency visible, while a new local binding protects the caller.

```bash
lesson_format_context() {
    if [ "$#" -ne 1 ]; then return 2; fi
    local lesson_context="$1"
    printf 'context=%s\n' "$lesson_context"
}
lesson_context=global
lesson_format_context 'explicit data'
printf 'after=%s\n' "$lesson_context"
```

Expected: `context=explicit data`, `after=global`. Passing a string is not pass-by-reference. Advanced indirection, namerefs and variable-name-based output parameters can create surprising collisions and injection risks; they are not needed here. Avoid using arbitrary input as variable names, arithmetic expressions or executable code.

## 7. Execution environments and side effects

Functions can change more than variables. They may change the current directory, shell options, traps, definitions, files or external services. `local` protects a variable binding, not the filesystem or other state. The current working directory is a property of the shell process; a direct function call that runs `cd` changes the caller's directory unless it explicitly returns or uses a subshell.

```bash
lesson_change_dir() {
    cd -- input || return 1
}
(
    lesson_change_dir || exit 1
    printf 'direct=%s\n' "${PWD##*/}"
)
printf 'caller=%s\n' "${PWD##*/}"
```

Expected: `direct=input`, then `caller=bash-functions.<random suffix>`. The outer demonstration parentheses protect the original lab directory. Another way is to define the function with a subshell compound body `name() ( ... )` so changes to shell state stay within that execution environment. That has process/setup overhead and should not be used as a substitute for understanding scope.

```bash
lesson_state=original
lesson_change_state() {
    lesson_state=modified
    printf 'payload\n'
}
lesson_change_state
printf 'direct=%s\n' "$lesson_state"
lesson_state=original
lesson_result=$(lesson_change_state)
printf 'captured=%s parent=%s\n' "$lesson_result" "$lesson_state"
( lesson_change_state )
printf 'subshell-parent=%s\n' "$lesson_state"
```

Expected: `payload`, `direct=modified`, `captured=payload parent=original`, `payload`, `subshell-parent=original`. The ordinary `$(...)` form runs in a subshell environment; it returns text through stdout, not the changed shell variables. Filesystem changes made in a subshell still affect shared files; this is not rollback or security isolation.

Under the Bash defaults set for this lab, pipeline elements execute in separate subshell environments. The `lastpipe` option can allow the final element to run in the current shell under specific conditions (job control inactive); do not rely on implicit pipeline state sharing. Backgrounded functions similarly run asynchronously in a separate execution environment; use `wait` for status of owned jobs, not immediate `$?` as proof of completion. See lessons 25 and 34. Keep this lesson's function calls synchronous and bounded.

| Invocation | Shell variable changes visible to caller? | How result is conveyed |
|---|---|---|
| `fn arg` | Yes, for nonlocal bindings, unless outer context isolates it | stdout, stderr and status |
| `( fn arg )` | No | streams and subshell status |
| `value=$(fn arg)` | No | captured stdout and assignment status |
| `fn arg > file` | Normally yes for a direct call | file receives stdout; status still available |
| `fn arg \| consumer` | Generally no for fn (pipeline element) | stream to consumer; default pipeline status is consumer's |

## 8. Return status, output and `exit`

Bash functions behave like commands. A call produces an integer exit status; normally 0 means success and nonzero represents failure or another documented condition. A function can print text and still fail, or return success without printing anything. It does not return a Python-like object. Its data interface is a stream or intentionally documented side effect. `return N` stops the current function and supplies a status to its caller. Use explicit integers in 0–255; Bash uses the low eight bits of a supplied numeric status, so `return 256` can look successful. Do not encode application values such as a file count or a sum as status.

```bash
lesson_reject() {
    printf 'invalid input\n' >&2
    return 2
}
lesson_reject
printf 'rejected=%s\n' "$?"
lesson_ok() {
    return 0
}
lesson_ok
printf 'accepted=%s\n' "$?"
```

Expected stderr: `invalid input`. Expected stdout: `rejected=2`, `accepted=0`. `>&2` sends the diagnostic to descriptor 2. `return` with no operand uses the last executed command's status; reaching the end of a function also normally uses the last executed command's status. A later successful log command can hide an earlier failure.

```bash
lesson_bad_status() {
    false
    printf 'finished but failed earlier\n'
}
lesson_bad_status
printf 'masked=%s\n' "$?"
lesson_keep_status() {
    false
    local rc=$?
    printf 'failure recorded\n' >&2
    return "$rc"
}
lesson_keep_status
printf 'preserved=%s\n' "$?"
```

Expected stdout: `finished but failed earlier`, `masked=0`, `preserved=1`; stderr: `failure recorded`. In the second function the expansion of `$?` occurs before `local` executes, so rc captures the preceding failure. For clarity prefer declaring `local rc` before the operation, then `rc=$?` immediately after it. Do not execute another command between the failure and the capture. In production, also decide what happens if writing the diagnostic itself fails.

`exit N` terminates the current shell execution environment rather than merely returning to a caller. In a directly called function it can terminate the entire script or interactive shell. Reserve `exit` for the top-level program boundary and use `return` in reusable helpers. `return` is also valid to finish a sourced file; it is not the normal way to terminate a standalone script. To compare safely use subshells only:

```bash
(
    lesson_return_demo() { return 7; }
    lesson_return_demo
    printf 'continued=%s\n' "$?"
)
(
    lesson_exit_demo() { exit 7; }
    lesson_exit_demo
    printf 'unreachable\n'
)
printf 'subshell-exit=%s\n' "$?"
```

Expected `continued=7`, `subshell-exit=7`; no `unreachable` line. Never call the exit demonstration directly in an important shell.

## 9. Designing function contracts and capturing results

Define input type/count, outputs, statuses and side effects before writing a function. The roadmap's first-line helper is a good example. A basic file predicate alone is not a security boundary, so this teaching version admits only known synthetic fixture names and validates their types. Empty files and blank first lines deliberately have successful empty captures. A first-line preview is not proof of full file validity. Read only these small owned fixtures, not arbitrary binary files or logs containing control characters or secrets.

```bash
first_line() {
    if [ "$#" -ne 1 ]; then
        printf 'expected one fixture name\n' >&2
        return 2
    fi
    local path="$1"
    case "$path" in
        input/sample.txt|'input/with space.txt'|input/blank.txt|input/empty.txt|input/missing.txt|input/unreadable.txt|input/link.txt|input/folder) ;;
        *) printf 'unsupported fixture\n' >&2; return 2 ;;
    esac
    if [ -L "$path" ] || [ ! -f "$path" ]; then
        printf 'missing or invalid file\n' >&2
        return 2
    fi
    if [ ! -r "$path" ]; then
        printf 'unreadable file\n' >&2
        return 1
    fi
    command head -n 1 -- "$path"
}
if value=$(first_line input/sample.txt); then
    printf 'value=%s\n' "$value"
else
    rc=$?
    printf 'reader failed: %s\n' "$rc" >&2
fi
first_line input/missing.txt
printf 'status=%s\n' "$?"
```

Expected stdout: `value=alpha`, `status=2`; stderr: `missing or invalid file`. The final command's status is the helper's implicit status. `command head` avoids a same-named shell function under ordinary Bash resolution (trusted PATH still required). `--` terminates GNU head option processing. The checks reject symlinks and directories, but the parent `input` directory is trusted by lab admission; these checks cannot eliminate time-of-check/time-of-use races or bound the first line of an arbitrary file. Do not expand the allowlist to unknown data without redesigning the contract.

`value=$(...)` is an assignment without a command name. With one command substitution its status is that substitution's status. Capturing it in the `if` condition tests the operation itself. Stdout goes to `value`; stderr remains separate unless deliberately redirected. The trailing newline is stripped; use quoted expansion when printing. A multi-line result retains embedded newlines, but trailing newlines and NUL bytes cannot be faithfully represented by this technique. Use streams/files for byte-exact data or large results.

```bash
if value=$(first_line input/empty.txt); then
    printf 'empty succeeded: <%s>\n' "$value"
fi
if value=$(first_line input/blank.txt); then
    printf 'blank succeeded: <%s>\n' "$value"
fi
if value=$(first_line input/missing.txt); then
    printf 'unexpected success\n'
else
    rc=$?
    printf 'missing status=%s\n' "$rc"
fi
```

Expected stdout: `empty succeeded: <>`, `blank succeeded: <>`, `missing status=2`. The missing diagnostic goes to stderr. An empty result is not failure. A nonempty result is not necessarily success. If distinguishing empty files from blank lines matters, capture the actual bytes in a file and compare, or design an explicit data protocol. Do not use `if [ -n "$value" ]` as a substitute for testing the command status.

## 10. Common masking errors and reliable composition

A common mistake is combining declaration and a fallible substitution. The declaration builtin's status can replace that of the command being captured. In the intentionally defective example below only `false` is called; no real workload is run.

```bash
lesson_masked_capture() {
    local value=$(false)
    printf 'declaration-status=%s\n' "$?"
}
lesson_masked_capture
lesson_checked_capture() {
    local value rc
    if value=$(false); then
        printf 'unexpected success\n'
    else
        rc=$?
        printf 'capture failed: %s\n' "$rc" >&2
        return "$rc"
    fi
}
lesson_checked_capture
printf 'checked-status=%s\n' "$?"
```

Expected stdout: `declaration-status=0`, `checked-status=1`; stderr: `capture failed: 1`. Split `local value` and `value=$(...)`. Similarly, `printf '%s\n' "$(fn)"` normally reports `printf`'s status rather than the function's. Test the assignment first. Do not combine stdout and stderr merely to get a single variable; that makes parsing unreliable and can expose diagnostics as data.

When using a guard, `operation || return "$?"` is compact and propagates the failed status immediately. When you need to record the failure, use `if operation; then ...; else rc=$?; ...; return "$rc"; fi`. Avoid `if ! operation; then rc=$?` when you need the original failure: the `!` has already inverted the status. `set -e` is not a universal error handler; a function invoked as an `if` condition can have errexit suppressed throughout its body. Explicit checks make the behavior predictable. Detailed shell option behavior is studied in lesson 38.

## 11. Integrated guided exercise — a small read-only preview CLI

Problem: a local engineering tool must preview up to three named synthetic input files, stopping at the first failure. It must not modify inputs, execute arbitrary commands or report success for a failed preview. Refactor the validation, reporting and orchestration into functions. Each function has one responsibility and an explicit contract. The small limit is a teaching choice, not a general production performance policy.

| Component | Contract |
|---|---|
| `report_error` | Receives a fixed diagnostic message; writes stderr. |
| `validate_name` | Maps a known fixture name to an allowed relative path by validation only; returns 2 for invalid name/type, 1 for unreadable, 0 for admissible. |
| `preview_one` | Receives one name, validates, reads first line to stdout, preserves underlying reader status. |
| `main` | One to three names, processed in order; fail fast; returns 2 for invalid count; propagates the first nonzero helper status. |
| Entry point | Calls main once, exits with its status. |

Partial successful output before a later failure is intentional; caller must not treat it as an atomic batch result. The tool accepts only a fixed private fixture set, rejects links/directories and has no arbitrary path, recursive scan, dynamic command evaluation or writes. Invoke from the admitted lab root only. An authorized caller chooses the working directory; no hostile changes to the working directory or its files are allowed. For production use, stronger path ownership, race-safe I/O, timeouts, byte limits, structured results and error contracts would be required. These are deferred rather than claimed here.

```text
argv -> main (count check)
          -> loop over "$@"
               -> preview_one -> validate_name
                      | invalid -> report_error -> nonzero
                      | valid   -> head -> stdout + status
               -> nonzero? stop and propagate
          -> all succeeded -> 0
```

Create only this new script in the previously created output directory. Quoted here-document delimiter keeps the script text literal until executed. Read it before invoking; do not source it. Explicit Bash invocation requires read permission, not executable permission. No need to change mode or PATH.

```bash
cat > output/preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Read-only preview of a bounded, private synthetic fixture set.
# Run from the admitted lab root; no concurrent writers.
shopt -u nocasematch
report_error() {
    printf '%s\n' "$1" >&2
}
validate_name() {
    if [ "$#" -ne 1 ]; then
        report_error 'expected one name'
        return 2
    fi
    local name="$1" path
    case "$name" in
        sample.txt|'with space.txt'|blank.txt|empty.txt|missing.txt|unreadable.txt|link.txt|folder) ;;
        *) report_error 'unsupported fixture'; return 2 ;;
    esac
    path="input/$name"
    if [ -L "$path" ] || [ ! -f "$path" ]; then
        report_error 'missing or invalid file'
        return 2
    fi
    if [ ! -r "$path" ]; then
        report_error 'unreadable file'
        return 1
    fi
    return 0
}
preview_one() {
    if [ "$#" -ne 1 ]; then
        report_error 'expected one name'
        return 2
    fi
    local name="$1" rc
    validate_name "$name" || return "$?"
    if command head -n 1 -- "input/$name"; then
        return 0
    else
        rc=$?
        report_error 'reader failed'
        return "$rc"
    fi
}
main() {
    if [ "$#" -lt 1 ] || [ "$#" -gt 3 ]; then
        report_error 'usage: preview.sh NAME [NAME ...] (1 to 3)'
        return 2
    fi
    local name
    for name in "$@"; do
        preview_one "$name" || return "$?"
    done
    return 0
}
main "$@"
exit "$?"
SCRIPT
bash -n output/preview.sh && bash output/preview.sh sample.txt 'with space.txt'
```

Expected stdout `alpha` and `two words`, each on its own line; status 0. `bash -n` only checks syntax. If it fails, stop and inspect. The final script exit status comes from main, captured before any intervening command. The helpers never call `exit`, which lets the caller decide whether to retry, aggregate failures or stop. Logging uses fixed messages to avoid control characters from untrusted input.

### Verify results, not just the exit code

Run both cases separately; status must be captured immediately. Redirect to these new synthetic evidence files only once. Review stdout and stderr independently. `cmp` compares bytes, including newline distinctions; it returns zero for equality, one for difference and a higher error status if comparison fails. A silent successful comparison is useful evidence but not a complete proof of the CLI contract.

```bash
bash output/preview.sh sample.txt 'with space.txt' > logs/success.out 2> logs/success.err
rc=$?
printf 'success=%s\n' "$rc"
printf 'alpha\ntwo words\n' > output/expected.txt
cmp -- output/expected.txt logs/success.out
printf 'equal=%s\n' "$?"
[ ! -s logs/success.err ]; printf 'stderr-empty=%s\n' "$?"
bash output/preview.sh sample.txt missing.txt 'with space.txt' > logs/failure.out 2> logs/failure.err
rc=$?
printf 'failure=%s\n' "$rc"
cat -- logs/failure.out logs/failure.err
```

Expected: `success=0`, `equal=0`, `stderr-empty=0`, `failure=2`, then `alpha` and `missing or invalid file`. The third name should not be processed after the failure. Record each status and both streams separately; the final `cat` is only a display step. The empty file and blank line deserve byte-level tests too, because command substitution makes their captures identical.

| Additional case (invoke `bash output/preview.sh` followed by arguments) | Status | stdout / stderr expectation |
|---|---:|---|
| No arguments | 2 | Empty / usage |
| `''` | 2 | Empty / unsupported fixture |
| `'with space.txt'` | 0 | `two words` plus newline / empty |
| `empty.txt` | 0 | Zero bytes / empty |
| `blank.txt` | 0 | One newline / empty |
| `missing.txt` | 2 | Empty / missing or invalid file |
| `link.txt` or `folder` | 2 | Empty / missing or invalid file |
| `unreadable.txt` | 1 | Empty / unreadable file (if permission test supported) |
| `'../sample.txt'`, `'-x'`, `'*'` | 2 each | Empty / unsupported fixture |
| Four valid names | 2 | Empty / usage |
| `missing.txt sample.txt` | 2 | Empty / missing or invalid file |

Do not fabricate an actual I/O fault on the operating system. To reason about operational failure, consider a reader returning 7 after validation; preview_one returns 7 even if its diagnostic succeeds. Test fault injection only in a separately authorized synthetic harness with a controlled mock, not by replacing real `head`, changing the real PATH or disrupting a filesystem. The review of a mock verifies propagation, not a real hardware failure.

## 12. Refactoring, organization and trade-offs

Start with two repeated code sequences; identify what varies (name) and what stays constant (validation and read). Extract the repeated behavior into a function, write its contract, change one call site, compare both streams and status to the old behavior, then change the other site. Keep function definitions near the top, separate reusable operations from top-level dispatch, use descriptive verbs and nouns, and avoid unrelated responsibilities in the same helper. Do not overabstract single obvious commands. A named function is useful if it expresses a meaningful policy or repeatedly used operation.

A helper that prints only a value is composable in command substitution; a predicate that prints nothing and uses statuses is ideal for `if`. A stateful helper may be appropriate for a deliberate counter, but document the shared state. A data-returning helper should never silently change working directory or shell options. If a function must acquire resources, design ownership and rollback; lesson 39 teaches traps. For this module keep everything bounded, sequential and predictable. Avoid recursion until you can prove a base case and resource limits; a function is not a reason to introduce unbounded recursion.

| Design choice | Benefit | Cost / limitation |
|---|---|---|
| Direct function call | Reusable code, small invocation overhead | Shared shell state and hidden coupling possible |
| Local scratch variables | Reduces collisions | Dynamic scope remains visible to called helpers |
| Command substitution | Easy scalar text capture | Subshell overhead, trailing newline loss, memory use |
| Stream/file output | Supports larger or byte-exact data | Requires separate status and resource management |
| Standalone reviewed script | Independent process interface, easier separate invocation | Startup overhead; cannot update parent variables normally |
| Python for complex logic | Better structured types, testing and richer interfaces | Additional runtime/dependencies; learned later |

A library of trusted functions can be loaded with `source` or `.` from a reviewed explicit path. Sourcing executes the file, not just declarations, in the current shell; a file can overwrite functions, change variables or exit the shell. Do not source untrusted code or the entry-point script above. Organizing a library with definition-only content, explicit versioning and a reviewed caller is later work. No `eval`, dynamic shell strings, secret logging or command-name selection from user input. Always quote data and validate it separately. A function boundary is not a privilege boundary.

## 13. Compatibility and diagnostic reference

Bash supports both definition spellings, `local`, dynamic scope, `declare -f`, and `FUNCNAME`. The `name() { ...; }` form, positional parameters, `return`, `exit`, quoted arguments and ordinary command substitution are part of the traditional POSIX-compatible subset. `local` is not a portable baseline guarantee, although some other shells implement it as an extension. Do not claim a Bash script is portable just because it ran once under Bash or dash. Use Bash explicitly for this lesson. GNU `head -n 1 -- FILE` and other flags need implementation checks on minimal environments. WSL 2 and VMs can run the examples on a normal Linux filesystem; containers may lack Bash, GNU utilities or a meaningful private home. Do not assume installation, elevated permission or host access. Use a paper trace and mark live mastery pending if unavailable.

A tiny comparison in a child shell (optional if trusted `sh` is installed) uses only a portable function definition, literal args, `printf` and return. It changes no parent state.

```bash
sh -c 'say() { printf "%s\n" "$1"; return 0; }; say "two words"'
```

Expected `two words`, status 0. Check the installed shell independently; this is not a standards certification. For functional help consult `help local`, `help return`, `help exit`, `help declare`, `man bash` (FUNCTIONS and COMMAND EXECUTION ENVIRONMENT), `man head` or `head --help`. Version-match the behavior to your environment.

| Symptom | Likely cause | Safe diagnosis / repair |
|---|---|---|
| Command not found | Definition not executed or wrong shell | Check `type -t NAME`; put reviewed definition before call. |
| Syntax error near `}` | Missing separator or malformed body | Run `bash -n` on saved script; ensure newline or semicolon. |
| `$1` unbound | Function called without required arguments | Validate `$#` before reading `$1`. |
| Unexpected global value | Missing local or dynamic scope collision | Trace call chain with synthetic values; pass explicit arguments. |
| Counter unchanged after capture | Function ran in command substitution/subshell | Use direct invocation or explicit data/status contract. |
| Empty result despite success | Empty file/blank output or trailing newline stripping | Check status and compare file bytes. |
| Error printed but status 0 | Last log or declaration masked failure | Capture immediately, return saved status, test caller. |
| Script terminates before caller resumes | Helper used `exit` instead of `return` | Reproduce only in disposable child; move exit to entry point. |
| Missing file even though script exists | Wrong current directory | Check `pwd -P`; do not assume script directory equals cwd. |
| Permission failure | Inaccessible file or unsuitable environment | Check authorized file type and read access; never escalate for this lab. |

When an operation fails, stop dependent writes, preserve sanitized status/streams, isolate a tiny reproducer and fix one cause. Do not run broad traces or dump credentials. `bash -n` cannot detect scope mistakes or incorrect status contracts. Later lessons teach ShellCheck and controlled tracing; neither substitutes for execution and independent result comparison.

## 14. Industry applications

- **Software and backend engineering:** reuse CLI input validation and repeatable smoke checks; avoid a logging helper returning success on behalf of failed work.
- **Data engineering:** validate approved local dataset manifests and preview small samples; actual data quality, distributed processing and scalable filename traversal belong to later modules.
- **DevOps, SRE and platform engineering:** separate check, action and report steps in a deployment wrapper; a function's nonzero status must reach the CI/job boundary. Production changes need authorization, rollback and operational runbooks beyond this lesson.
- **ML, MLOps and AI infrastructure:** reuse version checks, fixture preparation and experiment launch helpers. Preserve training job failure status; avoid capturing unbounded model logs in shell variables or logging API keys. Functions do not supervise distributed GPU jobs or supply durable checkpoints.
- **Generative AI and agents:** wrap fixed authorized utilities rather than constructing executable text from generated commands. Validate input and treat model output as data. Secure tool isolation, monitoring and policy enforcement are later disciplines.

The engineering value is in making responsibilities and failure behavior explicit. Reuse reduces duplicated maintenance, but shared global state can increase hidden coupling. Choose the smallest reliable abstraction; do not introduce Bash for complex structured data simply because functions are available.

## 15. Independent exercises (attempt before requesting solutions)

1. Implement a `describe_args` function that accepts up to three arguments and prints each on its own line with an explicit position. Reject too many arguments with a diagnostic and status 2. Test no args, empty string, whitespace and literal wildcard. Explain how the loop and quoting preserve boundaries.
2. Write two nested functions using the same scratch variable name. Predict and then demonstrate the difference when the inner function declares its own local binding and when it does not. Show the global value before and after. Keep the scenario purely synthetic.
3. Design a predicate `is_allowed_label` for exactly `train` and `test`. It should print nothing for true or false, use documented status values, and reject missing arguments separately. Demonstrate use from an `if` branch. Do not execute a label as a command.
4. Extend the preview workflow in a **new** fixture (not the supplied script or evidence files) so a batch continues after invalid input and reports an aggregate failure. Decide on output semantics and document how partial results differ from fail-fast behavior. Test two valid names with an invalid name between them; preserve all original input bytes. Limit to three known fixture names.
5. Diagnose a hypothetical helper that executes `local result=$(some_reader)` and prints success after an error. Build a harmless reproduction using `false` and prove that the corrected helper returns a nonzero status. Separately show that a caller using `if ! helper` sees the inverted status.
6. Explain a situation where a function should stream output rather than return it via command substitution. Design a contract for a small synthetic multi-line result without losing trailing newlines. Do not use a real dataset.

For each exercise, write a short interface contract and prediction before coding. Run in a new authorized private lab, use only small fixtures, and keep expected and observed results separate. For failures, verify stdout, stderr and status; for stateful tests verify the caller's state; for file tests compare bytes. Keep a sanitized record and clean up only explicitly owned objects. No complete solutions are supplied to these independent tasks.

## 16. Knowledge checks and mastery gate

Answer without relying on an AI-generated solution. You may consult the installed manual after your first attempt.

- What is registered when Bash executes a function definition? When does the body execute?
- Why do function definition parentheses not list parameters? What is `$0` during a call?
- If a callee calls `shift`, does it alter the caller's positional parameters? Explain.
- How do `local` and `export` solve different problems? What is dynamic scoping?
- What happens to a global variable changed by a direct call versus `$(fn)`? What happens to a file written by either?
- Why can successful output contain no bytes? Why can nonempty output accompany failure?
- What status does a function have if its final command is a successful diagnostic after an earlier failure? How would you prevent masking?
- Why does `local value=$(false)` not reliably report the substitution's failure?
- Why does `return` differ from `exit` in a direct call? What changes inside a subshell?
- Why is a symlink test not sufficient to secure paths against concurrent modifications?

Proposed mastery evidence (not a replacement for module assessment): pass each item, not merely a numeric aggregate. Demonstrate one direct local-shadowing test, one dynamic-scope test, one safe argument forwarding test, one correct text capture including an empty successful result, one failure propagation test with separate streams, and one independently written bounded function-based workflow. Explain the contracts and show exact expected vs observed results. Verify original files and clean up. If a utility or environment is missing, mark the affected practical item pending and retry in an admitted environment. Guided completion alone is not mastery.

| Evidence field | Learner record |
|---|---|
| Environment and versions (redacted) | Pending |
| Test ID and input / predicted result | Pending |
| Actual stdout, stderr, status | Pending |
| Caller state or file verification | Pending |
| Interpretation, correction and retest | Pending |
| Cleanup and independent demonstration | Pending |

## 17. Guided cleanup and next step

Before cleanup, retain only sanitized evidence. Check that `pwd -P` is the newly created lab root, `lab` is the exact same recorded directory, and all listed targets belong to this exercise. Verify they have not been replaced or redirected through links (the known `input/link.txt` is a symlink to remove, not follow). If uncertain, stop; do not run cleanup. Restore the one deliberately changed permission. Remove only the named synthetic files and empty directories. No recursive deletion, wildcard removal or force flags. If a command fails, inspect rather than escalating. Unrelated contents must remain untouched.

```bash
chmod u+r -- input/unreadable.txt
rm -- input/sample.txt 'input/with space.txt' input/blank.txt input/empty.txt input/link.txt input/unreadable.txt output/preview.sh output/expected.txt logs/success.out logs/success.err logs/failure.out logs/failure.err
rmdir -- input/folder input output logs
cd -- "$HOME" && rmdir -- "$lab"
```

Expected successful cleanup if the exact guided sequence was completed and no extra files remain. `rmdir` refuses nonempty directories; if you produced extra evidence or exercised independent tasks, inspect and clean only your own known files or retain the directory safely. Do not rerun commands on missing paths. End the disposable shell normally to release its function definitions and variables; do not alter a real shell's startup settings. If a step is skipped, cleanup may need manual adjustment limited to verified owned objects.

The central principle: a function is a named command with three distinct interfaces—input arguments, output streams and return status—and an execution environment that determines its side effects. Once you can demonstrate the mastery gate, proceed to [36 — Bash indexed and associative arrays](36-bash-indexed-and-associative-arrays.md). Reuse these function contracts in [Lab 06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md), the [workspace bootstrap project](../Projects/01-reproducible-engineering-workspace-bootstrap.md), [dataset organizer](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). Those deliverables integrate additional later lessons and are not completed merely by finishing this topic.
