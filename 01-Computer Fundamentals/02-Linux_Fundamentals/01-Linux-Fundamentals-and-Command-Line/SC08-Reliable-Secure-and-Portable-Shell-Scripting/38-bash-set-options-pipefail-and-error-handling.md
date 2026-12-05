# Bash `set` options, `pipefail` and error handling

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`  
**Original lesson:** 38 · **Scheduled position:** 39/62  
**Suggested study time:** 100–150 minutes, plus independent practice.

## 1. Purpose and learning outcomes

A script can produce convincing output and return success even when an earlier command failed. Imagine a data preparation job that could not read its input but still produced a report containing zero records. If a scheduler only sees exit status 0, the next stage may accept that report as valid. The engineering problem is not merely making commands run; it is defining what counts as success, recognizing failures, preserving the relevant status, and avoiding misleading results.

This lesson begins the reliable scripting subcategory. You will learn to reason about Bash execution options instead of memorizing a so-called strict-mode header. You will deliberately exercise harmless failures inside disposable child shells, compare pipeline statuses, and implement a bounded read-only CLI with a clear result contract. Later lessons handle signal cleanup, static analysis, hostile input and portability in depth.

After completing this lesson, you should be able to:

- Inspect, enable and disable shell execution options without changing your normal shell configuration.
- Explain the behavior and limitations of `set -e`, `set -u` and `set -o pipefail` separately and together.
- Identify contexts in which `errexit` is ignored, including a function invoked as a conditional test.
- Distinguish an expected false predicate, an invalid invocation, an operational failure and an incorrect result with a successful status.
- Calculate a pipeline's aggregate status and capture its individual statuses using `PIPESTATUS`.
- Handle required and optional variables deliberately, preserving the difference between unset and empty.
- Capture failure statuses before another command overwrites them and report errors on stderr.
- Explain why `ERR` traps, `inherit_errexit` and `pipefail` do not replace explicit checks.
- Write and test a small CLI that does not report successful data when an upstream or downstream pipeline command fails.
- Select fail-fast or best-effort processing according to the actual engineering contract.

## 2. Prerequisites and scope

| Lesson to revisit | Skill reused |
|---|---|
| [04 — command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Meaning of success and failure |
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve data and argument boundaries |
| [16 — standard streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17 — redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Separate results and diagnostics |
| [18 — pipes and tee](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md), [19 — command chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Pipeline flow, short circuiting and immediate status capture |
| [24 — substitution and arithmetic](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Assignment, captured output and arithmetic truth |
| [25 — jobs](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | Launch versus completion |
| [30 — scripts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31 — parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Interpreter, argument count and defaults |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — branching](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Predicate results and explicit decisions |
| [34 — loops](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Bounded processing and return contracts |
| [36 — arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37 — getopts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Capture component statuses and define CLI usage |

Use the [stage safe-command policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md). If the prerequisite concepts are unfamiliar, revise only the relevant lessons before progressing. The kernel, process and terminal foundations from Stage 0 are assumed. This lesson does not teach production orchestration, distributed rollback, service management, security-hardening frameworks or advanced text processing. The next lesson owns traps and temporary-resource lifecycle management; here an `ERR` trap is only a small diagnostic demonstration.

Learning method: predict the status and output → execute a bounded example → capture status immediately → compare actual with prediction → explain why → repeat independently with a changed condition.

## 3. Mental model: failure is information, not an exception object

The operating system gives Bash information about process termination. Bash exposes a numeric exit status, normally 0 for success and a nonzero value for some other outcome. Shell builtins and compound commands also produce statuses. The shell uses these statuses for conditional execution. A status is not the command's stdout, and stderr is not automatically proof of failure.

```text
caller → Bash → parse / expand / redirect → command or pipeline
                                          |                 |
                                    stdout / stderr    termination status
                                          |                 |
                                    data / messages    shell control flow
                                          |                 |
                                    validate result    decide next action
```

A tool can print warnings and succeed, fail without printing anything, or return success with semantically wrong output. For example, `printf '42\n'` can return 0 even if a task required the value 43. The task contract must therefore define output correctness separately from execution success.

| Outcome | Example | Appropriate response |
|---|---|---|
| Success | Valid file processed as required | Continue after checking the result |
| Expected false | `[ -f input/missing.txt ]` returns 1 | Select the intended alternative |
| Invalid usage | Missing required argument | Print usage diagnostic; return a documented nonzero status |
| Operational failure | A required command cannot read a file | Preserve failure, stop dependent work or record it according to policy |
| Partial failure | Producer fails but consumer accepts the bytes received | Inspect both stages and reject the incomplete result |
| Semantic failure | Command returns 0 but generated output violates requirements | Fail the task using an explicit validation rule |

A script may choose a convention such as 0 for success, 2 for invalid input and 1 for an operational prerequisite failure. These are application choices, not meanings enforced universally by Linux. Bash commonly uses 126 for a found command it cannot execute and 127 for an unresolved command. When a command terminates from signal N, Bash conventionally represents that as 128 + N; a numerical value alone cannot establish whether a signal or an explicit exit produced it. Preserve underlying codes where appropriate and document any translation.

## 4. Admission and reproducible workspace

Use a dedicated normal-user Bash terminal in your admitted Linux VM, native Linux or WSL Linux home. No root shell, personal files, customer data, API keys, host-mounted data, network request, package installation or system configuration change is needed. A private directory is an organizational boundary, not a security sandbox against a hostile process running under the same identity.

Inspect the environment first:

```bash
id -u
bash --version
command -v bash
command -v mktemp
command -v mkdir
command -v ln
command -v sh
command -v head
command -v wc
command -v cat
command -v cmp
command -v rm
command -v rmdir
command -v env
```

Stop if the UID is 0, the environment is not authorized, the home path is not the approved Linux home, or a required command is missing. Check each command individually; the last status does not summarize every command in a list. Use GNU utilities for the examples, and check their local help when uncertain. `wc -l` is introduced solely as a simple counting consumer; detailed text-processing utilities belong to Module 03.

Start an isolated shell with a minimal environment (only after confirming `/usr/bin:/bin` contains the trusted tools and that `$HOME` is the approved Linux home). This prevents personal Bash startup files, imported shell functions and exported option settings from affecting the demonstrations. Do not use the recipe to run unknown programs.

```bash
env -i HOME="$HOME" PATH=/usr/bin:/bin TERM="${TERM-dumb}" bash --noprofile --norc
```

After the new prompt appears, verify the UID and tool availability again inside the clean shell; it may resolve tools differently. The following blocks use this clean lab shell, with default options unless a child explicitly changes them. The option experiments run separate Bash children, so deliberate failures cannot close your working shell. Do not source those experiments or type their inner `exit` statements into your interactive shell. Run blocks one at a time; if setup or a write fails, stop rather than continuing with partially prepared inputs.

Create a new workspace; never reuse a previous lab directory.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-errors.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Confirm success, that the displayed path is the newly created private directory and that the location is authorized. Only then initialize these small, known text fixtures. The chained operations prevent later fixture creation after an earlier command failure. `>` writes or truncates, so use only the fresh directory.

```bash
mkdir -- input output &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\ntwo\n' > 'input/with space.txt' &&
: > input/empty.txt &&
ln -s -- sample.txt input/link.txt &&
printf 'alpha\nbeta\ngamma\n' > output/expected-sample.txt
```

Check that `input` and `output` are real directories, that `input/link.txt` is the intended synthetic link, and that no unexpected names are present. If `ln` is unavailable or symbolic links are unsupported, the link fixture and its rejection test remain pending; do not substitute a real link. Record version information without publishing your real home path or host name. The `lab` variable is used only for navigation and cleanup; do not reassign it during the lesson.

Expected contents are three newline-terminated lines in `sample.txt`, two in `with space.txt`, and zero bytes in `empty.txt`. All later output examples in this lesson are documented expectations for these fixtures and a clean Bash environment, not a claim about your machine.

## 5. `set`: controlling the shell, not controlling all programs

`set` is a shell builtin. Its execution-option flags modify the current shell's behavior. It does not set a global operating-system mode or retroactively affect other processes. `set --` instead replaces positional parameters, as covered in lesson 31; do not confuse it with changing execution options.

| Enable | Disable | Meaning |
|---|---|---|
| `set -e` or `set -o errexit` | `set +e` | Exit on certain unhandled nonzero statuses |
| `set -u` or `set -o nounset` | `set +u` | Treat many expansions of unset parameters as errors |
| `set -o pipefail` | `set +o pipefail` | Use the rightmost failing command in a pipeline for its aggregate status |
| `set -E` or `set -o errtrace` | `set +E` | Inherit an installed `ERR` trap in additional execution contexts |
| `set -C` or `set -o noclobber` | `set +C` | Restrict ordinary `>` overwrites of existing regular files; not a complete write-safety policy |
| `set -x` | `set +x` | Trace expanded commands; studied in lesson 40; sensitive data can leak |

`set -o` with no option name reports option states. `$-` is a compact string of active single-letter shell flags, not a complete option inventory: it does not report `pipefail` by name. `help set` documents the builtin. `set` without options can print variables and function definitions; do not dump that output from a real environment because it may reveal credentials. `shopt` is another Bash builtin controlling additional shell behaviors, such as `inherit_errexit`.

Guided inspection (child only):

```bash
bash -c 'set -o; printf "flags=%s\n" "$-"'
bash -c 'set -eu; set -o pipefail; set -o; set +e +u; set +o pipefail; set -o'
```

Expect the three named options to change from off to on and back to off in the second child. The exact other flags and formatting depend on the installed version. A parenthesized subshell can also isolate option changes; braces alone do not create that isolation. A newly invoked Bash may read exported `SHELLOPTS` or startup configuration if the environment permits, which is why these examples use the clean parent.

## 6. `set -e` (`errexit`): selective automatic termination

Without `errexit`, a simple sequence normally keeps running after a failed command. If the last command succeeds, that status can hide the earlier failure from a caller. `errexit` changes what happens in many unhandled failure contexts, but it is not a general-purpose exception mechanism.

### 6.1 First experiment

Predict the stdout and the child status for both commands. In the clean parent, `$?` is captured immediately after each child.

```bash
bash -c 'printf "begin\n"; false; printf "after\n"'
printf 'default_status=%s\n' "$?"
bash -c 'set -e; printf "begin\n"; false; printf "after\n"'
printf 'errexit_status=%s\n' "$?"
```

Expected:

```text
begin
after
default_status=0
begin
errexit_status=1
```

`false` is a harmless command that returns 1. In the first child, the final `printf` returns success. In the second, Bash terminates at the unhandled failure before `printf` can run. The parent is not running with `-e`, so it can display both results.

### 6.2 Context exceptions

Bash cannot treat every nonzero status as fatal: conditions intentionally test whether a command succeeded. Common contexts where `-e` is ignored for a failure are:

| Context | Example | Reason |
|---|---|---|
| `if` / `elif` test lists | `if false; then ...; fi` | Status chooses a branch |
| `while` / `until` condition lists | `while false; do ...; done` | Status decides iteration |
| AND/OR lists except the command after their final operator | `false && ...` or `false || ...` | Status drives short-circuiting |
| Pipeline components other than the last | `false | true` | Aggregate pipeline status is evaluated separately |
| Negation | `! true` | Explicitly inverts status |
| Function or compound command invoked in an ignored context | `if task; then ...; fi` | Ignored context can apply throughout the body |

The pipeline itself can still cause termination if its aggregate status is nonzero in a context where `-e` applies. A compound command other than a subshell that returns nonzero because of a failure occurring while `-e` was ignored can also avoid automatic exit. Do not extrapolate a one-line experiment into a universal exception rule for arbitrary nesting.

Run these deliberately simple children:

```bash
bash -c 'set -e; if false; then :; fi; printf "condition survived\n"'
bash -c 'set -e; false && printf "skipped\n"; printf "AND survived\n"'
bash -c 'set -e; false || printf "alternative\n"; printf "OR survived\n"'
bash -c 'set -e; ! true; printf "negation survived\n"'
bash -c 'set -e; while false; do :; done; printf "loop survived\n"'
bash -c 'set -e; true && false; printf "unreachable\n"'
printf 'final_AND_status=%s\n' "$?"
```

Expected stdout is `condition survived`, `AND survived`, `alternative`, `OR survived`, `negation survived`, `loop survived`, then `final_AND_status=1`, each on its own line. The final AND list has a failure in its last command, not in a tested prefix. The unreachable message never appears.

### 6.3 The function-call trap

A function can behave differently depending on how the caller uses it. This example is deliberately defective and operates only on stdout; never reuse it to perform writes.

```bash
bash -c 'set -e; task() { false; printf "continued inside task\n"; }; task'
printf 'direct_status=%s\n' "$?"
bash -c 'set -e; task() { false; printf "continued inside task\n"; }; if task; then printf "reported success\n"; fi'
printf 'tested_status=%s\n' "$?"
```

Expected:

```text
direct_status=1
continued inside task
reported success
tested_status=0
```

In the second child the conditional call suppresses automatic termination inside the function body. Its final successful `printf` masks the failure. Explicitly guard each required step instead; the same function should be correct when used directly, as an `if` condition or on the right side of another conditional expression.

```bash
bash -c 'set -e; task() { false || return "$?"; printf "unreachable\n"; }; if task; then printf "unexpected success\n"; else rc=$?; printf "task failed=%s\n" "$rc" >&2; exit "$rc"; fi'
printf 'checked_status=%s\n' "$?"
```

Expected diagnostic `task failed=1` on stderr and `checked_status=1` on stdout. This is an explicit error contract, not dependence on the caller's `-e` setting. Use `return` in a function, not `exit`, unless terminating the entire script is the intended contract.

## 7. `set -u` (`nounset`): unset is not empty

An unset variable does not have a value. An assigned empty string is a value of length zero. `nounset` detects many attempts to expand unset parameters (including missing positional parameters); Bash reports an error and a noninteractive shell exits. It does not detect every invalid input, wrong path, unexpected number or empty string. There are exceptions such as the special parameters `@` and `*`; array details also vary by Bash version.

```bash
bash -c 'unset DEMO; printf "value=<%s>\n" "$DEMO"'
printf 'default_status=%s\n' "$?"
bash -c 'set -u; unset DEMO; printf "value=<%s>\n" "$DEMO"; printf "unreachable\n"'
printf 'nounset_status=%s\n' "$?"
bash -c 'set -u; DEMO=""; printf "empty=<%s>\n" "$DEMO"'
```

Expected: `value=<>`, `default_status=0`, a diagnostic about an unbound variable, a nonzero `nounset_status` (127 in the tested Bash 5.2.37 build), then `empty=<>`. Exact diagnostics and expansion-error status can differ across shell builds; do not interpret 127 as definitive proof of a missing executable without inspecting the diagnostic. The unset expansion is a shell error before the intended `printf` executes. The default status is captured in the parent, not inside the terminated child.

### 7.1 Choose defaults according to the interface

The parameter expansion rules from lesson 31 still apply under `nounset`:

| Expansion | Unset | Set to empty | Set to `train` |
|---|---|---|---|
| `${DEMO-default}` | `default` | empty | `train` |
| `${DEMO:-default}` | `default` | `default` | `train` |
| `${DEMO+x}` | empty | `x` | `x` |
| `${DEMO:+x}` | empty | empty | `x` |
| `${DEMO?required}` | expansion error | empty | `train` |
| `${DEMO:?required}` | expansion error | expansion error | `train` |

The colon distinguishes unset-or-null from unset-only in these examples. The required-value forms can terminate a noninteractive shell before a command executes. They may not produce your CLI's chosen usage status; use explicit validation when that contract matters.

```bash
bash -c 'set -u; unset DEMO; printf "unset=<%s>\n" "${DEMO-default}"; DEMO=""; printf "empty=<%s> fallback=<%s>\n" "${DEMO-default}" "${DEMO:-default}"; DEMO=train; printf "set=<%s>\n" "${DEMO:-default}"'
bash -c 'set -u; unset DEMO; printf "%s\n" "${DEMO:?required}"'
printf 'required_status=%s\n' "$?"
```

Expected stdout: `unset=<default>`, `empty=<> fallback=<default>`, `set=<train>`, a nonzero `required_status` (127 in the tested Bash 5.2.37 build). The required expansion produces a diagnostic on stderr.

### 7.2 Validate arguments before reading them

```bash
bash -c 'set -u; printf "%s\n" "$1"' demo
printf 'missing_status=%s\n' "$?"
bash -c 'set -u; if [ "$#" -ne 1 ] || [ -z "$1" ]; then printf "exactly one nonempty argument required\n" >&2; exit 2; fi; printf "arg=<%s>\n" "$1"' demo
printf 'validated_status=%s\n' "$?"
bash -c 'set -u; if [ "$#" -ne 1 ] || [ -z "$1" ]; then printf "exactly one nonempty argument required\n" >&2; exit 2; fi; printf "arg=<%s>\n" "$1"' demo 'two words'
```

The missing argument in the first child causes an expansion error and a nonzero `missing_status` (127 in the tested Bash 5.2.37 build). In the second, `||` short-circuits once the count check succeeds, so `$1` is not expanded when absent. The script returns the intended 2 instead. The third prints `arg=<two words>`. A default such as `${1-}` is appropriate only when the interface actually permits absence; do not silently replace required configuration with a guessed value. For a required numeric value, also validate format and range before arithmetic (lesson 32).

## 8. Pipeline statuses and `pipefail`

Revisit the pipeline model: the producer writes bytes to a pipe; the consumer reads bytes. The commands can run concurrently. EOF means the write side has closed, not that the producer completed successfully. In an ordinary foreground pipeline Bash waits for all pipeline commands to complete. By default its status is the last stage's status. With `pipefail`, it is the rightmost nonzero status in pipeline order, or zero when all stages succeeded. This is not the first failure in time, not the maximum code and not a count of failures.

```text
producer (status 7) → bytes → transform (status 3) → bytes → consumer (status 0)

Default aggregate:                         0
With pipefail:                             3
Individual statuses:                       7 3 0
```

| Component statuses, left to right | Default | `pipefail` |
|---|---:|---:|
| 0, 0, 0 | 0 | 0 |
| 7, 0, 0 | 0 | 7 |
| 0, 3, 0 | 0 | 3 |
| 7, 3, 0 | 0 | 3 |
| 7, 0, 9 | 9 | 9 |

Work through the fourth row: start at the right. The final zero is successful, so move left to 3, which is nonzero. Stop there. The value 7 is not the aggregate because another stage to its right also failed.

```bash
bash -c 'false | true; printf "default=%s\n" "$?"'
bash -c 'set -o pipefail; false | true; printf "pipefail=%s\n" "$?"'
bash -c 'set -o pipefail; (exit 7) | (exit 3) | true; printf "rightmost=%s\n" "$?"'
bash -c 'set -e; false | true; printf "default survived\n"'
bash -c 'set -e; set -o pipefail; false | true; printf "unreachable\n"'
printf 'combined_status=%s\n' "$?"
```

Expected stdout: `default=0`, `pipefail=1`, `rightmost=3`, `default survived`, `combined_status=1`. `pipefail` alone changes the aggregate status; it does not make the shell exit. The final child combines it with `errexit`, and the unhandled pipeline failure terminates that child.

### 8.1 `PIPESTATUS`: preserve all stages before inspecting them

Bash maintains `PIPESTATUS`, an indexed array of statuses from the most recent foreground pipeline, including one-command pipelines. Even an assignment or a `printf` is another command. A common mistake is to save `$?` and then read `PIPESTATUS` on the following line: the assignment has already replaced the pipeline's individual statuses. Capture both in a single assignment, with the aggregate as the first element and the component vector after it.

```bash
bash -c 'set -o pipefail; (exit 7) | (exit 3) | true; result=("$?" "${PIPESTATUS[@]}"); printf "aggregate=%s\n" "${result[0]}"; printf "stage=%s\n" "${result[@]:1}"'
bash -c 'set -o pipefail; false | true; rc=$?; printf "saved=%s component_count_now=%s\n" "$rc" "${#PIPESTATUS[@]}"'
```

Expected stdout:

```text
aggregate=3
stage=7
stage=3
stage=0
saved=1 component_count_now=1
```

The first array uses prior lesson 36. Its expansions happen before the assignment updates Bash's status state. `${result[@]:1}` selects the array elements from offset 1 onward. `PIPESTATUS` from a pipeline inside `$(...)` is local to the child context; a parent cannot retrieve those stages by inspecting its own `PIPESTATUS` after the substitution. If `-e` is active, place a potentially failing pipeline in a tested context and collect the snapshot immediately in the selected branch (including failure branch):

```bash
bash -c 'set -e -o pipefail; if (exit 7) | true; then s=("$?" "${PIPESTATUS[@]}"); else s=("$?" "${PIPESTATUS[@]}"); fi; printf "snapshot=%s\n" "${s[*]}"'
```

Expected `snapshot=7 7 0`. Here the join with `[*]` is only for display of numeric statuses, not for forwarding arbitrary arguments.

### 8.2 Intentional early consumer termination and SIGPIPE

A consumer such as `head -n 1` may stop reading before a producer has finished. On Linux, writing to a pipe whose read ends have closed generates SIGPIPE (or an EPIPE write error if the signal is ignored/handled appropriately). A producer may therefore terminate nonzero even though the preview is sufficient. Bash often reports 141 for termination by SIGPIPE on Linux (128 + 13). Small producers might complete before the consumer closes the pipe, so do not assert a deterministic SIGPIPE outcome based on a short demonstration. This is timing-dependent. No stress test or infinite producer is required here.

Use the following as a paper scenario: a preview is contractually allowed to consume just one line. The observed status vector is `141 0`. Would you accept it? Only if the actual producer, signal semantics and completeness requirement justify that policy. A different pipeline requiring every byte must reject incomplete output. Never indiscriminately ignore status 141 or add `|| true` to all pipelines. Prefer a tool that can read only the required amount directly when possible.

## 9. Reliable explicit checks and status propagation

A status is ephemeral; read it immediately after the command whose status matters. Prefer an `if command; then ...; else rc=$?; ...; fi` pattern when continuing after a failure. Use the failure branch before any `printf` or other command. Avoid `if ! command; then rc=$?; ...` when you need the original status: `$?` reflects the negated condition, not the original value. An `&&`/`||` chain with multiple tasks is not generally equivalent to if/else.

```bash
bash -c 'if (exit 7); then printf "success\n"; else rc=$?; printf "operation failed rc=%s\n" "$rc" >&2; exit "$rc"; fi'
printf 'outer=%s\n' "$?"
bash -c 'if ! (exit 7); then printf "negated=%s\n" "$?"; fi'
bash -c '(exit 7); printf "log message\n"; printf "lost=%s\n" "$?"'
```

Expected stderr `operation failed rc=7`; expected stdout `outer=7`, `negated=0`, `log message`, `lost=0`. The last example is deliberately incorrect: the status of the logging command has replaced the status of the operation. If a nonzero status is expected, translate it only after distinguishing it from other errors. For `[ ... ]` on valid operands, 1 often means false; an invalid expression can yield a higher nonzero status. Other utilities have their own status conventions.

A failure policy needs four decisions:

1. Which commands are required for the task? A diagnostic command can be optional only if loss of its evidence does not violate the contract.
2. What should happen when a required command fails? Stop dependent work; preserve its code or translate it to a documented application code.
3. What may already have been produced? Streaming output, file writes and remote actions may be partial; do not promise rollback merely because a nonzero status is returned.
4. How will the caller verify the result? Check expected content, record count, artifact integrity and status; do not trust a success message alone.

For a batch that must process all independent items, explicitly aggregate failures. For a fail-fast batch, stop when the first required operation fails. The following synthetic example demonstrates best-effort classification without reading or modifying files:

```bash
bash -c 'failed=0; for item in alpha missing beta; do if [ "$item" = missing ]; then printf "failed: %s\n" "$item" >&2; failed=1; continue; fi; printf "ok: %s\n" "$item"; done; exit "$failed"'
printf 'batch_status=%s\n' "$?"
```

Expected normal output `ok: alpha` and `ok: beta`, stderr `failed: missing`, and `batch_status=1`. This application deliberately uses a summary status rather than preserving every item code; per-item diagnostics identify failures. An empty batch needs its own explicit contract rather than assuming a zero-iteration loop proves success.

## 10. Subshells, command substitution and status masking

Bash command substitution captures stdout and removes trailing newlines. The assignment-only command `value=$(operation)` normally returns the last substitution's status. If a command such as `local`, `export`, `readonly` or `printf` surrounds the substitution, the outer command's own status can hide the inner failure. A substitution that internally fails and then succeeds can also report success. Splitting declaration from assignment is necessary but not sufficient if the operation itself hides a failure.

```bash
bash -c 'value=$(printf "partial"; exit 7); rc=$?; printf "value=<%s> status=%s\n" "$value" "$rc"'
bash -c 'f() { local value=$(false); printf "masked=%s\n" "$?"; }; f'
bash -c 'f() { local value; value=$(false) || return "$?"; printf "unreachable\n"; }; f; printf "propagated=%s\n" "$?"'
```

Expected `value=<partial> status=7`, `masked=0`, `propagated=1`. Do not use partial captured data after failure. The corrected function declares the local variable separately, then explicitly guards the assignment.

### 10.1 `inherit_errexit` and execution environments

In Bash's ordinary non-POSIX mode, command substitutions normally clear `-e` in the substitution environment unless `shopt -s inherit_errexit` is enabled (Bash 4.4 and later). POSIX mode enables this inheritance. Parenthesized subshells normally inherit the option, subject to the same ignored-context rules. The option does not fix a function invoked in a conditional test or a command that genuinely returns success after internally masking an error.

```bash
bash -c 'set -e; shopt -u inherit_errexit; value=$(false; printf "survived"); printf "captured=%s\n" "$value"'
bash -c 'set -e; shopt -s inherit_errexit; value=$(false; printf "unreachable"); printf "unreachable\n"'
printf 'inherited_status=%s\n' "$?"
bash -c 'set -e; (false; printf "unreachable\n"); printf "unreachable\n"'
printf 'subshell_status=%s\n' "$?"
```

Expected `captured=survived`, `inherited_status=1`, `subshell_status=1` on the target Bash. If the shopt option is unavailable, skip those two child comparisons and mark them pending rather than enabling an unsupported option on the working shell.

An asynchronous command is another separate context. The status of launching `command &` is not proof that it completed successfully. Retrieve completion with `wait` for the exact owned PID; do not signal or wait for unrelated work. This is a finite synthetic job with no external effects.

```bash
bash -c '(exit 7) & pid=$!; printf "launched\n"; if wait "$pid"; then printf "completed\n"; else rc=$?; printf "job_status=%s\n" "$rc"; exit "$rc"; fi'
printf 'caller_status=%s\n' "$?"
```

Expected `launched`, `job_status=7`, `caller_status=7`. The child is reaped by the same shell, with no remaining workload. Lesson 25 covers job-control mechanics.

## 11. `ERR` traps and why strict-mode headers are not guarantees

An `ERR` trap is Bash's diagnostic hook for certain nonzero statuses; it can run even without `set -e`. It shares important context exclusions with `errexit`, including tested conditions and nonfinal commands of AND/OR lists. `set -E` (`errtrace`) changes inheritance into functions, command substitutions and subshell environments. This does not make every expansion error, syntax error, signal or logical mistake trigger the trap. Do not assume one diagnostic per root cause: nested execution contexts can report more than once. A trap is not transactional cleanup. Lesson 39 covers EXIT and signal handling and preserving the primary failure during cleanup.

Guided diagnostic only: the trap has a fixed action, uses only a numeric status, and runs in a disposable child. It does not print environment variables, user data or command strings.

```bash
bash -c 'trap '\''printf "ERR status=%s\n" "$?" >&2'\'' ERR; false; printf "still running\n"'
bash -c 'set -e; trap '\''printf "ERR status=%s\n" "$?" >&2'\'' ERR; if false; then :; fi; printf "condition survived\n"; false; printf "unreachable\n"'
printf 'trapped_status=%s\n' "$?"
```

Expected: first child emits `ERR status=1` on stderr and `still running` on stdout. Second prints `condition survived`, then emits `ERR status=1` and exits 1; the expected false condition does not run the trap. Quoting uses the familiar single-quote escape pattern to pass a literal trap action to `bash -c`; it is fixed text, not generated from untrusted input. If a diagnostic trap is used in a real script, keep it simple and avoid dumping `BASH_COMMAND`, full arguments or secrets. Do not put a trap in your login configuration as part of this lesson.

### 11.1 Why `set -euo pipefail` is not universal strictness

The combined header is shorthand for enabling `errexit`, `nounset` and `pipefail`. It may be useful in a carefully reviewed Bash script, but each flag has different effects, and the combination has trade-offs.

| Risk | Why the header does not solve it | Better engineering response |
|---|---|---|
| Conditional function hides failure | `-e` is ignored in the tested context | Guard required commands inside the function |
| Required setting is empty | `-u` checks absence, not all invalid values | Validate type, presence and range explicitly |
| Consumer exits after reading enough | `pipefail` can report expected producer SIGPIPE | Define the pipeline's completeness contract |
| Incorrect data but status 0 | No option understands your business logic | Compare output with expected data |
| Already-written file after failure | Options do not undo side effects | Design staged writes and cleanup (lesson 39) |
| Secret exposure or malicious input | Options do not validate trust | Quote, allowlist, isolate, avoid dynamic code (lesson 41) |

One surprising harmless example involves arithmetic. `(( expression ))` is a command whose status is zero when the result is nonzero. `((n++))` evaluates to the old value, even though it updates `n`. Under `-e`, the first increment from zero can terminate the shell. For a simple bounded counter, assignment `n=$((n + 1))` avoids interpreting the arithmetic result as command success; invalid arithmetic can still fail.

```bash
bash -c 'set -e; n=0; ((n++)); printf "unreachable\n"'
printf 'postincrement_status=%s\n' "$?"
bash -c 'set -e; n=0; n=$((n+1)); printf "counter=%s\n" "$n"'
```

Expected `postincrement_status=1` and `counter=1`. Do not apply arithmetic to unvalidated input. Use `-e` intentionally, not because an online template included it; never globally disable it just to silence a failure. For scripts with explicit checks, `set -u` and `pipefail` may be appropriate without `-e`. The next section uses that design deliberately.

## 12. Guided integration — reliable preview line counter

### 12.1 Problem and contract

Build a CLI that counts the newline characters in the first N lines of an authorized synthetic text file. `head` produces the preview; `wc -l` counts newline characters in that preview. The two-stage pipeline is intentionally small so that we can reason about every failure. It does not count arbitrary dataset records, parse CSV, verify encoding, or inspect a production dataset. For the supplied newline-terminated fixtures, newline count equals the number of preview lines. An unterminated final line would not contribute a newline; do not use this result as a general record count.

| Interface | Contract |
|---|---|
| `bash output/count-preview.sh -h` | Print usage, return 0, no file processing |
| `bash output/count-preview.sh N NAME` | N is exactly 1, 2 or 3; NAME is an allowlisted synthetic fixture |
| stdout on successful operation | One line of the form `lines=2` (count varies) |
| stderr on failure | Concise diagnostic; a failed utility may also emit its own diagnostic |
| Status 2 | Invalid argument count or unsupported value |
| Status 1 | Input or tool prerequisite failure |
| Pipeline failure | Preserve the pipeline's aggregate status; no success line |
| Side effects | Read-only fixture inspection; no files created by the CLI |

For testability, the allowlist includes `missing.txt` (not created) and `link.txt` (intentionally a symlink). These names pass syntax validation but fail file-state validation. The private, single-user lab is assumed to have no concurrent changes. A check followed by a file open is not an atomic security guarantee. An untrusted same-user process could replace a checked object. The script is not a sandbox or production-grade file reader.

### 12.2 Implement the script

Use the existing fresh workspace from section 4. The here-document is quoted to prevent the authoring shell from expanding script variables. This write is permitted only to a new file in `output`; `(set -C; ...)` provides an extra overwrite safeguard for regular files. Manually verify the fresh path and directory before running. Stop if creation fails. No execute-permission change is required when invoking the script with Bash.

```bash
( set -C
cat > output/count-preview.sh <<'SCRIPT'
#!/usr/bin/env bash
# Count preview newlines in known synthetic files only.
set -u
set -o pipefail
export LC_ALL=C

usage() {
    printf '%s\n' 'Usage: count-preview.sh N NAME | -h' \
        'N: 1, 2 or 3' \
        'NAME: sample.txt, with space.txt, empty.txt,' \
        '      missing.txt or link.txt (last two are rejection fixtures)'
}

if [ "$#" -eq 1 ] && [ "$1" = -h ]; then
    usage
    exit "$?"
fi
if [ "$#" -ne 2 ]; then
    printf 'error: expected N and NAME; use -h\n' >&2
    exit 2
fi
limit=$1
name=$2
case "$limit" in
    1|2|3) ;;
    *) printf 'error: N must be 1, 2 or 3\n' >&2; exit 2 ;;
esac
case "$name" in
    sample.txt|'with space.txt'|empty.txt|missing.txt|link.txt) ;;
    *) printf 'error: unsupported fixture name\n' >&2; exit 2 ;;
esac
if ! command -v head >/dev/null || ! command -v wc >/dev/null; then
    printf 'error: required utility unavailable\n' >&2
    exit 1
fi
path="input/$name"
if [[ ! -d input || -L input || ! -f "$path" || -L "$path" || ! -r "$path" ]]; then
    printf 'error: fixture unavailable or not an approved regular file\n' >&2
    exit 1
fi

if count=$(head -n "$limit" -- "$path" | wc -l); then
    # The fixtures are bounded; a valid count is one digit 0 through 3.
    case "$count" in
        0|1|2|3) ;;
        *) printf 'error: unexpected count format\n' >&2; exit 1 ;;
    esac
    if [ "$count" -gt "$limit" ]; then
        printf 'error: count exceeds preview limit\n' >&2
        exit 1
    fi
    printf 'lines=%s\n' "$count"
else
    rc=$?
    printf 'error: preview pipeline failed rc=%s\n' "$rc" >&2
    exit "$rc"
fi
SCRIPT
)
```

This script intentionally enables `nounset` and `pipefail` but not `errexit`; every required step with a meaningful failure path is explicitly checked. The CLI should be invoked as a new Bash process in the admitted clean shell, not sourced. `LC_ALL=C` stabilizes utility behavior; the expected count format is that of the GNU utilities used in this lab. `head` and `wc` resolve through the trusted PATH. Their availability checks do not certify their integrity; the trusted environment is a prerequisite. No untrusted option, executable name or format string is evaluated. Fixed patterns avoid path traversal and option injection, and the full constructed path starts with `input/`. The help branch executes before the input and tool checks, so help is usable even when an operational prerequisite is absent. The final `printf` is the last executed command in the successful branch, so a write failure can propagate through the `if` to the script's status. The diagnostic branches deliberately preserve their own documented failure code even if printing a diagnostic fails.

### 12.3 Trace the execution

For `bash output/count-preview.sh 2 sample.txt`, follow the steps in order:

1. `$#` is 2. The help branch is skipped. Both parameters exist, so their assignments are safe with `-u`.
2. `case` accepts `2` and `sample.txt` without arithmetic on untrusted data.
3. The private input directory and regular readable file pass the prechecks.
4. `head` emits the first two complete synthetic lines. `wc -l` counts two newline bytes. Both exit successfully.
5. The assignment captures `2` without its trailing newline. The conditional sees status 0. The numeric checks accept the result, then stdout contains `lines=2`.

In contrast, if `head` fails after emitting one line and `wc` returns 0 after counting that line, `pipefail` makes the pipeline nonzero. The assignment may still contain a plausible count; the `else` branch discards it and reports failure. If `wc` itself fails, its nonzero status also makes the pipeline nonzero. This is a small example of result gating: do not publish captured data until required operations have passed their status checks and cheap result validations. It is not a proof of semantic correctness; a wrong but plausible count still requires comparison with known expected results.

### 12.4 Verify success, failure and non-mutation

First validate syntax (not a functional proof). Then test successful runs and immediately observe each status. These commands assume the private workspace and script creation succeeded. If the syntax check fails, stop before executing the following blocks.

```bash
bash -n output/count-preview.sh
printf 'syntax_status=%s\n' "$?"
```

Expected `syntax_status=0`.

```bash
bash output/count-preview.sh 2 sample.txt
printf 'sample_status=%s\n' "$?"
bash output/count-preview.sh 3 'with space.txt'
printf 'space_status=%s\n' "$?"
bash output/count-preview.sh 1 empty.txt
printf 'empty_status=%s\n' "$?"
```

Expected stdout:

```text
lines=2
sample_status=0
lines=2
space_status=0
lines=0
empty_status=0
```

```bash
bash output/count-preview.sh
printf 'missing_args_status=%s\n' "$?"
bash output/count-preview.sh 0 sample.txt
printf 'invalid_limit_status=%s\n' "$?"
bash output/count-preview.sh 2 ../sample.txt
printf 'traversal_status=%s\n' "$?"
bash output/count-preview.sh 2 missing.txt
printf 'missing_file_status=%s\n' "$?"
bash output/count-preview.sh 2 link.txt
printf 'link_status=%s\n' "$?"
```

Expected status messages: 2, 2, 2, 1 and 1 respectively. Each failed CLI invocation emits a diagnostic on stderr, not a `lines=` result. Do not create `missing.txt` to make the test pass; its absence is the intended condition.

Verify exact output bytes in a new pair of files. As before, stop if any step fails; do not compare old evidence. `cmp -s` silently compares files and returns 0 when identical, 1 when different and a higher status for trouble on GNU `cmp`.

```bash
( set -C
printf 'lines=2\n' > output/expected-result.txt &&
bash output/count-preview.sh 2 sample.txt > output/actual-result.txt &&
cmp -s -- output/expected-result.txt output/actual-result.txt
)
printf 'output_comparison=%s\n' "$?"
cmp -s -- input/sample.txt output/expected-sample.txt
printf 'input_comparison=%s\n' "$?"
```

Expected 0 for both comparisons. Verify the other two original regular fixtures by inspection (`cat` for known text and `[ ! -s input/empty.txt ]` for the empty file). A comparison on the sample alone does not prove all files were preserved. Record their contents and file types before and after the exercise. No real logs, paths, credentials or system identifiers belong in the evidence.

## 13. Failure-matrix reasoning and controlled operational failures

To exercise a pipeline failure after input validation without modifying tools, forcing a real disk error or breaking permissions, use fixed simulated producers and consumers inside child shells. Here `printf 'alpha\n'` represents a partial preview, and explicit `exit` codes represent failures. This tests the policy mechanism, not a real `head`/`wc` malfunction.

```bash
bash -c 'set -o pipefail; if count=$( (printf "alpha\n"; exit 7) | wc -l ); then printf "unexpected=%s\n" "$count"; else rc=$?; printf "rejected=%s\n" "$rc"; exit "$rc"; fi'
printf 'producer_case=%s\n' "$?"
bash -c 'set -o pipefail; if count=$(printf "alpha\n" | (cat >/dev/null; exit 9)); then printf "unexpected=%s\n" "$count"; else rc=$?; printf "rejected=%s\n" "$rc"; exit "$rc"; fi'
printf 'consumer_case=%s\n' "$?"
```

Expected `rejected=7`, `producer_case=7`, `rejected=9`, `consumer_case=9`. The first consumer has counted valid partial output; the status check prevents its publication. The second consumes the whole small input and then fails deterministically. Neither test changes the real utilities. Use stdout for these numeric educational observations only; the integrated CLI uses stderr for its errors.

| Scenario | Expected decision | Evidence to retain |
|---|---|---|
| Producer succeeds, consumer succeeds | Publish validated result | Output bytes and status 0 |
| Producer fails, consumer succeeds | Reject result | Producer failure status; no success line |
| Producer succeeds, consumer fails | Reject result | Consumer failure status; no success line |
| Both stages fail | Reject; aggregate is rightmost failure | Both component statuses when captured in the pipeline shell |
| Predicate returns false as intended | Choose alternative; not necessarily an error | Branch taken and resulting status |
| Missing required argument or unset value | Reject before use | Usage diagnostic and nonzero status |
| Valid empty input | Accept zero count if contract permits | `lines=0`, status 0 |
| Command succeeds with wrong output | Reject on verification | Expected vs actual comparison, not just exit code |

For a real workflow, decide whether operations are safe to retry and whether partial side effects exist. A failed deployment might have already changed a subset of resources; blindly retrying could duplicate work. This lesson's simulation and read-only CLI require neither rollback nor retries. The next lesson introduces temporary resources and cleanup; production transactions, idempotency and orchestration are later engineering topics.

## 14. Troubleshooting and compatibility

Start by reproducing the smallest authorized failure, not by changing every option. Identify the exact shell, invocation mode, command and versions. Capture stderr, stdout and status separately. Inspect the selected condition, pipeline component vector and expected result. Change one cause, rerun the success case and the negative case, and retain only sanitized evidence.

| Symptom | Likely cause and diagnostic | Correction |
|---|---|---|
| Script exits at a false test | Untested predicate under `-e` | Use an explicit condition; distinguish false from operational error |
| Function continued despite `-e` | Called in `if`, `||` or another ignored context | Explicitly check required steps inside the function |
| `unbound variable` | Parameter absent under `-u` | Validate count/presence; use an intentional default if optional |
| Expected empty result rejected | Confusion between absent and empty | Define semantics; select correct colon or no-colon expansion |
| Pipeline returns zero despite upstream error | Default last-stage status | Set `pipefail` and inspect component statuses |
| Only one `PIPESTATUS` element remains | A later command replaced the array | Snapshot immediately with aggregate status in one assignment |
| Failure status becomes 0 in a handler | `!`, log statement or declaration masked it | Preserve original code in the `else` branch or guarded assignment |
| Substitution reports success after an internal failure | Later internal success; `-e` cleared or ignored | Guard internal operations; capture and test assignment status |
| Pipeline reports status 141 | Possible intentional early reader termination | Check completeness contract and actual stage behavior; do not suppress blindly |
| Script reports success but counts are wrong | Logic defect, input assumptions or incorrect tool | Compare fixture result; validate format and semantics |
| `Illegal option -o pipefail` | Interpreter does not support option | Select Bash explicitly or use a portable design |
| Debug output reveals arguments | Trace contains expanded values | Stop tracing and protect credentials; study lesson 40 |

### Portability and environment decisions

`set -e` and `set -u` exist in POSIX-style shells, but exact edge behavior, shell version and context matter. Do not assume `pipefail` is available in deployed `/bin/sh` implementations; support varies with shell and standard edition. Do not assume a script with a `#!/bin/sh` shebang supports Bash arrays, `PIPESTATUS`, `[[ ... ]]`, `shopt` or `ERR` trap semantics. Target the actual shell and test its documented capabilities. The Bash-specific examples use `bash` explicitly. `bash --version`, `help set`, `help trap`, `help shopt`, `man bash` and `man wc` are functional documentation entry points. A local shell's documentation is relevant to the installed version, while online manuals may describe a newer release.

A portable alternative to a pipeline is to execute and validate separate steps; if intermediate data must be stored, use the secure temporary-resource pattern taught in lesson 39. For small text-only results, a checked assignment can be sufficient. This example uses `sh`, no Bash-specific syntax and no files; `sh` must be available.

```bash
sh -c 'if value=$(printf "ready"); then printf "value=%s\n" "$value"; else rc=$?; exit "$rc"; fi'
sh -c 'if value=$(exit 7); then printf "unexpected\n"; else rc=$?; exit "$rc"; fi'
printf 'portable_status=%s\n' "$?"
```

Expected `value=ready` then `portable_status=7`. This demonstrates the checked assignment pattern, not complete POSIX conformance certification.

Native Linux, Linux VMs and WSL Linux user space can generally run Bash if installed, but utility versions, filesystem mounts, permissions and startup environments vary. A minimal container may lack Bash or the required utility. Do not install packages or run a privileged container merely to satisfy the lesson. If no admitted environment supports the tools, perform paper traces and mark live execution pending. A clean lab should have negligible CPU, memory and storage usage; no cloud or GPU costs are required.

## 15. Engineering applications and trade-offs

- **Software/backend engineering:** build scripts must stop when compilation or required tests fail; verify generated artifacts instead of printing success unconditionally. A CI runner interprets exit status, but it does not know whether the intended test suite was actually executed.
- **Data engineering:** a reader can fail midway through a pipeline and a downstream counter or writer can still exit zero. Require a complete input contract and validation of record counts or checksums appropriate to the format.
- **DevOps/SRE/platform engineering:** automation needs stable exit contracts for supervisors, explicit separation of diagnostic and machine-readable output, and clear handling of partial changes. The shell options do not replace orchestration state, transactions or alerting.
- **ML/MLOps and AI engineering:** training-launch wrappers, dataset preparation and evaluation jobs should reject missing configuration rather than silently defaulting to the wrong experiment, collect real job completion statuses and verify artifacts before reporting success. Never log API keys or tokens to demonstrate error handling.

A short wrapper can be easier to maintain with a small number of explicit checks. A larger shell script with multiple stages, retries, concurrent workers and data structures may benefit from Python or another language with structured error handling and testing; lesson 42 addresses selection. `pipefail` helps detection, not speed. Buffering captured output prevents premature publication but consumes memory and removes trailing newlines; this lesson captures only a tiny numeric result. For large or binary output, use a carefully designed staged-file or streaming protocol rather than capturing everything into a Bash variable.

Fail-fast is appropriate for dependent operations because later steps need valid earlier results. Best-effort aggregation is appropriate for independent operations when the contract permits partial results and a nonzero final status. Neither approach is universally better. Choose explicitly, document which effects have happened, and avoid logging secrets or retrying an operation whose safety has not been established.

## 16. Independent practice and knowledge checks

Attempt these after completing the guided work. The questions deliberately omit full solutions. Use a fresh private workspace for independent scripts; never overwrite guided evidence. All data should be synthetic and bounded. Use local documentation when needed. Record expected behavior before running, then compare actual status, output and resulting state.

### Foundational reasoning

1. Explain in your own words why `false | true` returns 0 by default. What changes with `pipefail`?
2. A pipeline has stage statuses `2 0 5 0`. Calculate both aggregate statuses and show your reasoning.
3. Explain why reading `PIPESTATUS` after `rc=$?` is not a valid way to capture the original stages.
4. Describe the difference between `set -e` and `set -u`. Give one invalid value that `-u` would not detect.
5. Predict the status and stdout of a child running `set -e; if false; then :; fi; printf 'done\n'`. Explain why.
6. What happens to the original status if you inspect `$?` in the body of `if ! operation; then ...; fi`? Describe a safer pattern.
7. Explain why a successful final `printf` can hide an earlier function failure, and why `if task` changes the effect of `-e` inside a task.
8. Explain the difference between `ERR` and EXIT traps at an awareness level. Why is an ERR handler not a transaction?

### Intermediate practical task — status snapshot

Create a bounded three-stage pipeline of fixed synthetic Bash commands, with at least two nonzero statuses in different positions. Run it with and without `pipefail` in separate child shells. Capture the aggregate and component statuses together; compare to your paper trace. Repeat with all stages successful. Acceptance: exact component order, correct rightmost-failure calculation, no reliance on timing or uncontrolled streams.

### Intermediate practical task — configuration contract

Write a script that accepts exactly one label, either `train` or `test`, and one optional environment variable `DEMO_LIMIT` (allowed values 1, 2 or 3; choose and document a default for unset). Explicitly decide whether an empty value is valid. Enable `nounset`, validate before using either input, and print a deterministic result. Test no arguments, extra arguments, empty label, invalid label, unset variable, empty variable, valid variable and invalid variable. Acceptance: no accidental unbound-variable exit, documented statuses, no success result on invalid input, no personal environment data displayed.

### Advanced-within-scope task — independently implement result gating

Create an independent bounded CLI for a synthetic two-stage text operation. Choose a small, fixed allowlist, a usage interface and a result format. Use `pipefail` and explicit checks rather than relying on `errexit`. For testing only, use a fixed synthetic failing stage in a separate child or a controlled local stub under your own lab path; never alter real executables or the global PATH. Demonstrate success, upstream failure after partial output, downstream failure, missing input, valid empty input and a wrong-but-successful result. Verify that failures do not print a successful result, that the status contract is preserved and that the original fixtures remain unchanged. Explain when you would choose fail-fast versus best effort. No complete implementation is provided for this assessment.

## 17. Evidence, cleanup and mastery gate

Collect a short record with columns: case ID, version, command or synthetic fixture, predicted stdout/stderr/status, observed stdout/stderr/status, file-state check, explanation and remediation. For interactive work, do not capture unrelated shell history or real home paths. Clearly distinguish simulated operational failure (fixed exit codes) from an actual observed command failure. Label unexecuted checks pending. A sample evidence row is illustrative, not actual learner execution:

| Case | Predicted | Observed | Explanation |
|---|---|---|---|
| Pipeline upstream false, last true | aggregate 1 with pipefail | fill after execution | Last nonzero component is the upstream 1 |

Clean only the exact guided fixtures, after checking their contents, your current physical directory and the saved `lab` path. Retain sanitized notes separately if desired. Do not delete independently created files with this list, and do not add recursive deletion or globbing when something remains. The following command assumes every preceding guided write completed; if one was skipped, inspect and remove only existing known fixtures individually instead. Run cleanup only from the same clean lab shell, with the original `lab` variable intact. Verify manually that the path is the unique private lab you created. The test below is an additional guard, not authorization or protection against concurrent changes.

```bash
if [ -n "${lab-}" ] && [ "$(pwd -P)" = "$lab" ]; then
    rm -- input/sample.txt 'input/with space.txt' input/empty.txt input/link.txt \
        output/expected-sample.txt output/count-preview.sh \
        output/expected-result.txt output/actual-result.txt &&
    rmdir -- input output && cd -- "$HOME" && rmdir -- "$lab"
else
    printf 'stop: unexpected workspace\n' >&2
fi
```

Only if all cleanup steps succeeded, confirm the unique lab directory no longer exists. If `rmdir` refuses a nonempty directory, inspect it and remove only explicitly authorized synthetic artifacts or preserve it for review. Unset the lab variable after successful cleanup, then leave the dedicated clean shell with `exit` (confirm it is the nested lab shell, not your main session). No privileged operation is needed. If the lab is interrupted, the learner must inspect the owned artifacts manually; automatic cleanup is taught next.

Before progressing, independently demonstrate all of the following (these lesson-level checks operationalize the roadmap; they are not a numerical course grading threshold):

- Correctly trace the default and `pipefail` status of a multi-stage pipeline and preserve `PIPESTATUS` before it is overwritten.
- Demonstrate an `errexit` exception and correct a function that otherwise masks failure.
- Distinguish an unset parameter, an explicitly empty value and an invalid value, using safe validation under `nounset`.
- Preserve the original status through diagnostics and reject partial output after a required stage fails.
- Run the independent CLI against both success and negative cases, compare output and verify fixture preservation.
- Explain the limitations of strict-mode flags, command substitution, `ERR` traps and portability, without relying on memorized slogans.
- Complete the safety and cleanup requirements and retain truthful evidence of the work. If an applicable live test remains unexecuted, record it as pending rather than claiming mastery.

Revisit specific gaps before continuing. These skills feed [Lab 07 — debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md), [Project 03 — reliable job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) and the [module mastery assessment](../mastery-assessment.md). The next scheduled lesson is [39 — Bash traps, cleanup and temporary files](39-bash-trap-cleanup-and-temporary-files.md). It extends explicit failure contracts into resource lifecycle management; do not treat this lesson alone as a production-grade recovery strategy.
