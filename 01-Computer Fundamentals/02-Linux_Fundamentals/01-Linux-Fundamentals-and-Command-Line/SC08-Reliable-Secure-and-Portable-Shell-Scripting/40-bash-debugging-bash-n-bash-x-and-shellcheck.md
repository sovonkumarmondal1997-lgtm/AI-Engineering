# Bash debugging: `bash -n`, `bash -x` and ShellCheck

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`  
**Original lesson:** 40 · **Scheduled position:** 41/62  
**Suggested study duration:** 100–150 minutes, plus independent practice.

## 1. Purpose and learning outcomes

Suppose a dataset-preparation script works when a filename is `sample.txt` but fails when the filename contains a space. The script reports completion even after its reader fails. Adding more logging without understanding the failure might make the incident harder to diagnose. The engineering objective is to establish a reproducible difference between what the script should do and what it actually does, find the responsible mechanism, repair it, and demonstrate that the repair works without introducing another problem.

Debugging is a systematic investigation of a defect, not a collection of commands to try randomly. It requires a specification, controlled inputs, observations and a falsifiable explanation. This lesson brings together the shell execution, quoting, file descriptors, functions, status handling and cleanup skills you have already learned.

After completing it, you should be able to:

- Classify syntax, runtime, semantic and environment-dependent defects.
- Reproduce a bug with a minimal authorized fixture and a precise expected result.
- Use `bash -n` to check syntax and interpret its exit status without running the script body.
- Use `bash -x`, `set -x`, `set +x`, `PS4` and a dedicated trace descriptor to observe expanded commands safely.
- Distinguish a trace from stdout, application diagnostics and the actual result.
- Use ShellCheck to identify potential defects, interpret diagnostic codes, select the correct dialect, and evaluate fixes rather than blindly applying suggestions.
- Test valid, invalid, boundary and operational-failure inputs; capture output and status independently.
- Recognize secret-exposure risks and avoid debugging live workloads with uncontrolled traces.
- Verify a corrected script, preserve original inputs, and communicate remaining uncertainty.

## 2. Prerequisites and scope

Reuse these lessons instead of relearning their full contents:

| Lesson | Required knowledge |
|---|---|
| [04 — syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md), [05 — documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Inspect help, distinguish options, operands, and status. |
| [09 — temporary files](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [10 — safe file operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Authorized paths, secure workspace, explicit deletion. |
| [13 — command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Tool resolution, argument splitting and globbing. |
| [16 — descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17 — redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19 — status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Stream isolation and immediate status capture. |
| [22 — startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [24 — substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Clean startup context and captured output. |
| [43 — terminal editing](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Edit a new synthetic script and verify it on disk. |
| [30 — script execution](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31 — parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Interpreter selection, `$#`, quoted positional parameters. |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — branches](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [34 — loops](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Explicit checks, return contracts and bounded processing. |
| [36 — arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37 — getopts](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Safe command vectors and CLI contracts. |
| [38 — error handling](38-bash-set-options-pipefail-and-error-handling.md), [39 — traps and cleanup](39-bash-trap-cleanup-and-temporary-files.md) | Failure propagation, option exceptions and resource ownership. |

Observe the [stage safe-command execution policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md). If you cannot explain why a successful `printf` can mask an earlier failed reader, revise lesson 38 before continuing. Lesson 41 owns deeper input security; lesson 42 owns portability decisions. Lab 07 integrates syntax checks, static analysis, traces, and cleanup. System performance instrumentation, service incidents and distributed tracing are deferred to later modules. No privileged operations, external services, real datasets, API calls, GPU or software purchase are needed here.

## 3. Mental model: where defects occur

```text
script text + interpreter + startup context
                  |
          tokenize / parse grammar    <-- syntax check
                  |
    select branch, expand arguments   <-- static analysis predicts some risks
                  |
       resolve command / redirect     <-- execution trace exposes shell-level activity
                  |
       command executes / returns
                  |
       output + diagnostics + status  <-- runtime observations
                  |
    compare against expected contract <-- functional tests and state checks
```

This is a conceptual sequence: Bash may parse and execute complete commands incrementally; it does not necessarily parse an entire normal script before executing anything. A syntax error late in a script can therefore occur after earlier actions have already run. Do not run a malformed file merely to see where it stops. A syntax check is an important pre-execution gate.

| Defect class | Example | Evidence to seek |
|---|---|---|
| Syntax | Missing `then` or closing `fi` | Parser diagnostic and nonzero syntax-check status |
| Runtime | Required input missing or command cannot read it | Error message, immediate status, relevant file state |
| Semantic / logical | Unquoted expansion produces two arguments instead of one | Exact expected versus actual data, trace of expansion |
| Environment-dependent | Wrong interpreter, working directory, locale or tool version | Minimal environment inventory and comparison with known good run |
| Integration | Failed pipeline producer hidden by successful consumer | Component statuses and result completeness |
| Lifecycle | Temporary file retained after failure | Resource ownership and filesystem state after exit |

These categories overlap; a quoting bug can produce an incorrect value for one input and a runtime error for another. Classify the observed symptom, then locate its cause. An error message might be a downstream effect, not the original defect.

### 3.1 A repeatable investigation method

1. Define the expected behavior: exact inputs, stdout bytes, stderr policy, exit status, allowed state changes, and cleanup obligations.
2. Stop unsafe writes and retries. Preserve a minimal redacted incident record, not a dump of the whole machine.
3. Confirm interpreter, working directory, command resolution and tool versions. Use the same authorized synthetic input on each run.
4. Check syntax. If it fails, inspect surrounding grammar and repair that first.
5. Run static analysis if available. Read the diagnostic code and rationale. A finding is a hypothesis, not a demonstrated failure.
6. Reproduce a failure with a small test; narrow the relevant command or branch.
7. Predict the cause. Trace only a safe synthetic reproduction if the prediction needs evidence.
8. Change one mechanism at a time, check syntax again, rerun the failing test and then regression cases.
9. Inspect output, status, diagnostics, original input and cleanup independently. Record what was tested and what remains unknown.

A useful test oracle is an independently specified expectation, not output from the script you are trying to validate. If both expected and actual are generated by the same faulty algorithm, they may agree for the wrong reason.

## 4. Lab admission and setup

Run in a dedicated normal-user Bash session in an admitted native Linux, VM or WSL Linux-home environment. A private directory is not a sandbox for arbitrary code. Do not use root, system directories, host-mounted folders, customer files, secrets or shared mutable workspaces. Before any command, verify you control the terminal and the authorized home directory; reject a symlinked or host-mounted lab root. Use a fresh session with trusted system binaries and no unreviewed startup scripts. Read the examples before execution. The blocks labeled `bash` are guided commands to run in order; the `text` blocks are illustrative expected output or diagrams, not commands. If anything differs unexpectedly, stop and diagnose before continuing. Exit commands in setup are intended only for the disposable lab shell.

In your admitted terminal, start a clean Bash child with selected environment variables cleared. `env -i` removes inherited environment variables including `BASH_ENV` and exported functions; this is a controlled reproduction, not a security sandbox. The trusted PATH below is the conventional system path on the target Linux lab. If it does not locate approved tools, stop rather than add untrusted directories. No configuration files are changed.

```bash
# Start a dedicated clean shell; exit it when the lesson is complete.
env -i HOME="$HOME" PATH=/usr/bin:/bin TERM="${TERM-dumb}" LC_ALL=C bash --noprofile --norc
```

Once inside that shell, confirm non-root status and tool availability. ShellCheck is optional for the demonstrations but its live mastery check cannot be marked complete without a real run. `cmp` is used only for byte-for-byte evidence; its deeper comparison capabilities belong to module 02. GNU `mktemp`, `head`, `cat`, `cmp`, `chmod`, `stat`, `mkdir`, `rm`, and `rmdir` are assumed for the Linux examples. If a required utility is missing, use the documentation and paper exercises until an approved lab is available. Do not install tools automatically.

```bash
[ "$(id -u)" -ne 0 ] || exit 1
for tool in bash env id mktemp mkdir cat head cmp chmod stat rm rmdir; do
    command -v "$tool" >/dev/null || exit 1
done
bash --version
if command -v shellcheck >/dev/null; then
    shellcheck --version
else
    printf '%s\n' 'ShellCheck unavailable: live static analysis pending'
fi
```

Create a new private workspace using the verified Linux home. `umask 077` limits permissions on newly created resources; it is not retroactive. `mktemp -d` creates the directory rather than simply suggesting a name. Review the printed physical path before proceeding.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-debug.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
pwd -P
mkdir -- input output logs || exit 1
printf 'alpha\nbeta\n' > input/sample.txt || exit 1
printf 'space-one\nspace-two\n' > 'input/with space.txt' || exit 1
printf 'dash-one\n' > input/-note.txt || exit 1
: > input/empty.txt || exit 1
printf 'keep-me\n' > input/sentinel.txt || exit 1
```

Keep all subsequent writes in this private workspace. The examples use known fresh file names; if a file already exists when it should be new, stop. Do not change the working directory except where a controlled child shell demonstrates it. Do not reuse a prior workspace to run the sequence. The fixture set is deliberately tiny (less than a kilobyte of input). Trace logs are bounded by these reviewed, finite scripts; never trace an unbounded loop. The workspace cleanup is in section 15. Do not execute commands from an unknown diagnostic or paste trace lines back into a shell.

## 5. Syntax checking with `bash -n`

`bash -n script` starts Bash in no-execution mode. It reads and parses shell input but does not execute the script's normal command body. `-n` is the invocation form of `set -n`; in interactive shells noexec is ignored. Use a separate noninteractive Bash to check a file; do not toggle your current interactive shell into a supposed safe analysis mode.

The parser checks grammar: matching quotes, reserved words, grouping, command separators and constructs such as `if`/`fi` and `for`/`done`. It cannot establish whether an external executable exists, a path is authorized, a condition is correct or output meets a specification. It does not execute a `source` command to check every sourced file or evaluate a dynamically generated shell program. Check relevant reviewed source files individually; never run unknown startup scripts or generated shell text as a syntax-testing strategy. Clean startup context still matters: noninteractive Bash may consult `BASH_ENV` and other inherited state. Use the admitted clean shell and inspect the file before any further execution.

General syntax:

```text
bash -n SCRIPT [ARG ...]
bash -n -c 'fixed reviewed shell text'
```

The extra script arguments do not exercise branches. The syntax check is not a dry-run of the business operation. Status 0 indicates no syntax error was detected in the parsed input; nonzero indicates a failure to check successfully, which may be a syntax error or another problem (e.g. an inaccessible script). Read diagnostics instead of assuming every nonzero value means the same thing.

### Guided activity A — a malformed script

Create a harmless malformed file. It is intentionally never executed.

```bash
cat > output/bad-syntax.sh <<'SCRIPT'
#!/usr/bin/env bash
if true; then
    printf 'unclosed conditional\n'
SCRIPT
if bash -n output/bad-syntax.sh 2> logs/syntax.err; then
    printf 'unexpected syntax success\n'
else
    rc=$?
    printf 'syntax failure status=%s\n' "$rc"
fi
cat -- logs/syntax.err
```

Expected: nonzero status (commonly 2) and a diagnostic about unexpected end of file. Exact wording and line number vary. The diagnostic may point near the end rather than where the missing `fi` belongs. Look backward for an unclosed construct. Write the correction into a separate file, leaving the original for comparison.

```bash
cat > output/good-syntax.sh <<'SCRIPT'
#!/usr/bin/env bash
if true; then
    printf 'conditional closed\n'
fi
SCRIPT
bash -n output/good-syntax.sh && printf 'syntax accepted\n'
bash output/good-syntax.sh
```

Expected:

```text
syntax accepted
conditional closed
```

The second command actually runs the corrected script. The first command does not. A syntax check's silence is normal; it is not output from the script.

### Guided activity B — syntax is not execution

```bash
cat > output/noexec-demo.sh <<'SCRIPT'
#!/usr/bin/env bash
printf 'created by execution\n' > output/marker.txt
SCRIPT
bash -n output/noexec-demo.sh || exit 1
[ ! -e output/marker.txt ] && printf 'no marker after syntax check\n'
bash output/noexec-demo.sh || exit 1
cat -- output/marker.txt
```

Expected: `no marker after syntax check` followed by `created by execution`. The marker is a synthetic proof of the difference, not proof that parsing untrusted code is a security boundary. The redirection would happen during execution; `bash -n` does not establish permission to create the marker. It also cannot guarantee that a future run under another interpreter is syntactically valid.

## 6. Execution tracing with `bash -x`

Xtrace is a shell-level observation facility. With `-x`, Bash prints traces of expanded commands and certain control constructs before their execution. By default they go to stderr, prefixed by the expanded `PS4` value. A command's trace appearance does not prove it succeeded: execution, redirection or the command itself may fail. Trace formatting may quote special strings for readability. It is not a faithful reconstruction of original source characters or a complete system-call trace. Internal operations of an external executable are not shown merely because Bash launched it.

| Mechanism | Behavior | Appropriate use |
|---|---|---|
| `bash -x script` | Executes script with tracing initially enabled | Small reviewed synthetic reproduction |
| `set -x` | Starts tracing within the current shell execution context | Narrow a reviewed section |
| `set +x` | Disables tracing in that context | End the narrow traced section |
| `bash -v script` | Prints input lines as Bash reads them, while still executing | Distinguish original input from expanded command; synthetic only |
| `PS4` | Trace prefix expanded for each trace record | Include line context with a simple reviewed format |
| `BASH_XTRACEFD` | Redirects xtrace to an open descriptor | Separate trace from real application errors |

### Guided activity C — reproduce argument splitting

The following deliberate bug prints synthetic strings only, not arbitrary filenames or commands. The unquoted expansion is for observation, not a pattern to copy.

```bash
cat > output/debug-bad.sh <<'SCRIPT'
#!/usr/bin/env bash
name='two words'
printf '<%s>\n' $name
SCRIPT
cat > output/debug.sh <<'SCRIPT'
#!/usr/bin/env bash
name='two words'
printf '<%s>\n' "$name"
SCRIPT
bash -n output/debug-bad.sh && bash -n output/debug.sh || exit 1
bash -x output/debug-bad.sh > logs/bad.out 2> logs/bad.trace
rc=$?
printf 'bad status=%s\n' "$rc"
cat -- logs/bad.out logs/bad.trace
bash -x output/debug.sh > logs/good.out 2> logs/trace.txt
rc=$?
printf 'fixed status=%s\n' "$rc"
cat -- logs/good.out logs/trace.txt
```

Illustrative output for the buggy case:

```text
bad status=0
<two>
<words>
+ name='two words'
+ printf '<%s>\n' two words
```

Illustrative output for the fixed case:

```text
fixed status=0
<two words>
+ name='two words'
+ printf '<%s>\n' 'two words'
```

Both scripts pass the grammar check and report status 0. The difference is the number of arguments received by `printf`. A format with one `%s` is reused for the additional argument, producing two lines in the first case. Quoting preserves the complete value as one argument. The trace gives evidence for the expansion hypothesis; output comparison establishes the contract violation.

```bash
printf '<two words>\n' > output/expected.txt
if cmp -s -- output/expected.txt logs/bad.out; then
    printf 'unexpected equality\n'
else
    rc=$?
    printf 'buggy comparison status=%s\n' "$rc"
fi
cmp -s -- output/expected.txt logs/good.out && printf 'fixed bytes match\n'
```

Expected: `buggy comparison status=1`, then `fixed bytes match`. `cmp` status 1 indicates a difference, whereas 2 indicates trouble comparing files. The test is meaningful only if both files are available and the comparison actually ran. Keep the expected fixture independent of the code under test.

### 6.1 Xtrace is not a dry-run

Every normal side effect of the script is still possible: writes, subprocesses, network requests, credentials in command arguments and background jobs. Do not turn on `-x` in production to discover whether a script is safe. Review source and dependencies first, constrain the input and use a separate admitted reproduction. Tracing can change timing and overhead, particularly in loops, so it is not a reliable benchmark or a comprehensive concurrency test.

## 7. Narrow traces and separate diagnostic streams

Normal stdout is the program's result channel. Stderr is the default channel for application diagnostics and xtrace. Redirection of stderr alone collects both; it cannot prove which records are generated by the shell and which come from the application. Use a dedicated descriptor if supported by the installed Bash version.

```text
script stdout (fd 1) --> logs/separate.out
script stderr (fd 2) --> logs/separate.err
Bash xtrace   (fd 3) --> logs/separate.trace
```

### Guided activity D — scoped trace

Create a reviewed child script. `PS4` is single-quoted when assigned so that the prefix is evaluated when each trace is emitted, not once at assignment. The format uses the script filename as reported by Bash and the current line number. Never populate `PS4` from untrusted values or embed command substitutions that perform work: prompt expansion can itself execute substitutions. The first character of the prefix can be repeated to show levels of indirection; exact formatting varies.

```bash
cat > output/scoped.sh <<'SCRIPT'
#!/usr/bin/env bash
PS4='+ ${BASH_SOURCE[0]}:${LINENO}: '
BASH_XTRACEFD=3
printf 'before\n'
set -x
value='synthetic value'
printf '<%s>\n' "$value"
printf 'synthetic diagnostic\n' >&2
set +x
printf 'after\n'
unset BASH_XTRACEFD
SCRIPT
bash -n output/scoped.sh || exit 1
bash output/scoped.sh > logs/separate.out 2> logs/separate.err 3> logs/separate.trace
rc=$?
printf 'scoped status=%s\n' "$rc"
cat -- logs/separate.out logs/separate.err logs/separate.trace
```

Expected status 0. `logs/separate.out` contains three lines: `before`, `<synthetic value>`, `after`. `logs/separate.err` contains only `synthetic diagnostic`. The dedicated trace contains the assignment, both traced `printf` calls, and `set +x`, with prefixes including line numbers. It does not trace the earlier and later untraced `printf` calls. The child receives fd 3 from the calling shell's redirection; `unset BASH_XTRACEFD` closes that dedicated descriptor. Do not assign `BASH_XTRACEFD=2` and then unset it: Bash can close stderr. Do not reuse a descriptor already owned by another component. The example is a child process so its descriptor changes and trace settings do not modify the parent.

If your version does not support `BASH_XTRACEFD`, omit this exercise and use the documented default stderr capture for a synthetic script. That alternative does not demonstrate dedicated-descriptor routing. Inspect `help set` and `man bash` in your environment before assuming options are present.

### 7.1 What if you need to inspect a value without xtrace?

For known synthetic values only, Bash `printf '%q\n' "$value"` gives a shell-escaped representation that can make whitespace visible. It does not hide a secret. Prefer reporting a safe classification (present/absent, validated/rejected, count, stage ID) rather than recording a complete value. For actual credentials, even length or presence may be sensitive; follow the organization's diagnostic policy. Do not dump `set`, `env`, command history, all arguments, `declare -p` or a real process environment to solve a narrow bug.

### 7.2 Security and privacy of trace evidence

- Trace files contain the expanded values that programs receive; setting `-x` before a token assignment or API command can disclose a credential even if stdout is harmless.
- `set +x` is only prospective. It does not remove earlier traces, logs from child processes, shell history or monitoring records. A script launched with `bash -x` may trace startup and earlier commands before reaching `set +x`. Never put actual credentials into these exercises.
- Do not assume a masking rule can recover all sensitive values, especially when quoting, encoded data or multiline output is involved. Design traces around synthetic substitutes.
- Use a private, least-privilege workspace; do not upload raw logs. Review every retained line for secrets, usernames, host identifiers, absolute paths and customer data. Report the minimum reproducible evidence.
- If an actual credential has already appeared, stop trace collection, restrict access, notify the appropriate owner and follow the credential revocation/rotation and incident-retention policy. Deleting a local file alone does not undo exposure; do not erase evidence required by policy.

## 8. ShellCheck: static analysis before execution

ShellCheck analyzes shell source text to identify likely bugs, suspicious constructs, portability concerns and style issues. It can reason about some shell semantics without executing the target program. It is not the Bash interpreter, a full formal proof, a security scanner for every attack, or a functional test runner. Results depend on version, dialect, options, directives, file visibility and supported analysis rules. It may report a false positive or miss a real bug. You still need the language manual and a behavioral test.

Typical workflow (where installed):

```text
shellcheck --version
shellcheck --help
shellcheck -s bash output/debug-bad.sh
shellcheck -s bash output/debug.sh
```

`-s bash` explicitly selects Bash syntax; normally the tool can infer the dialect from a supported shebang, directive or extension. For a genuine POSIX `sh` script, choose `-s sh` and test in the actual target interpreter. Do not lie about the dialect merely to suppress diagnostics. Consult the installed manual using `man shellcheck` when available. If unavailable, use approved distribution installation guidance and the project's official documentation; installing software is a separate authorized activity. Do not download and pipe an installer into a shell. The lab does not require installing it now.

### 8.1 Read diagnostic codes

A typical diagnostic reports a file, line/column location, severity, code such as `SC2086`, and explanatory text. Use the line to locate the expression, understand the mechanism, decide whether the code is applicable, then fix and retest. The following table is a **documented explanation**, not a claim that your installed version emitted these exact warnings.

| Code | Potential defect | Appropriate repair and verification |
|---|---|---|
| SC2086 | Unquoted expansion allows splitting/globbing | Quote the intended single argument; use an array for a list; test spaces, empty values and literal wildcard. |
| SC2155 | Declaration/export with command substitution can conceal the substitution's failed status | Declare separately, assign in a checked expression, then export if required. Test a producer that fails. |
| SC2164 | Unchecked `cd` can leave the script in an unintended directory | Check the status and stop dependent actions. Test an absent directory without performing writes. |
| SC2162 | `read` without `-r` interprets backslashes | Use `IFS= read -r` where the contract is one literal input line. Test whitespace and backslash preservation. |

For example, the SC2155 concern is not solved merely by splitting lines if the new assignment's failure is then ignored. Reuse the explicit assignment check from lesson 38. An intentionally unquoted expansion used to demonstrate word splitting may have a good reason; that does not make it appropriate for operational scripts.

### 8.2 Interpret tool status, not just visible messages

Common documented ShellCheck exit statuses: 0 means files scanned without findings under the chosen configuration; 1 means files scanned with findings; 2 means a file could not be processed; 3 indicates incorrect invocation syntax; 4 indicates bad option values (e.g. an unknown formatter). Check the installed manual for the version being used. Tool failures, absence and findings are different states. A missing binary is not a successful scan. In CI, do not hide the status with `|| true` or a successful downstream command.

### Guided activity E — compare static analysis before/after

Run only for these reviewed synthetic files. `--norc` ignores project/user configuration when supported; inspect local help for this flag. Remove inherited `SHELLCHECK_OPTS` in the child command. Do not enable external source following for arbitrary projects. If the flags are not supported, record the limitation and use an approved clean configuration rather than treating an invocation failure as a clean result.

```bash
if command -v shellcheck >/dev/null; then
    if env -u SHELLCHECK_OPTS shellcheck --norc -s bash output/debug-bad.sh > logs/lint-bad.txt 2> logs/lint-bad.err; then
        printf 'bad lint status=0\n'
    else
        printf 'bad lint status=%s\n' "$?"
    fi
    if env -u SHELLCHECK_OPTS shellcheck --norc -s bash output/debug.sh > logs/lint-good.txt 2> logs/lint-good.err; then
        printf 'fixed lint status=0\n'
    else
        printf 'fixed lint status=%s\n' "$?"
    fi
    cat -- logs/lint-bad.txt logs/lint-bad.err logs/lint-good.txt logs/lint-good.err
else
    printf 'static analysis pending: ShellCheck not installed\n'
fi
```

Expected if absent: the pending message, no lint output files. If a compatible version is installed, expect an unquoted-expansion finding for the bad script and its absence for the fixed version; do not claim exact severity or all findings until you observe them. A different result warrants inspection of version, configuration and the actual code. Record the real status. Do not suppress all warnings globally or mark a code clean based on a partial scan. A narrowly scoped disable directive may be warranted for an intentional construct after review; document the reason and a regression test. Suppression is not a fix by itself.

## 9. Debugging status propagation and the working environment

### Guided activity F — a failed command hidden by a later success

```bash
cat > output/masked.sh <<'SCRIPT'
#!/usr/bin/env bash
head -n 1 -- input/absent.txt
printf 'done\n'
SCRIPT
bash -n output/masked.sh || exit 1
bash -x output/masked.sh > logs/masked.out 2> logs/masked.err
rc=$?
printf 'masked status=%s\n' "$rc"
cat -- logs/masked.out logs/masked.err
```

Expected: status 0, stdout `done`, stderr includes an error for the absent file and trace lines. The reader did not succeed. `printf` was the last command and its status became the script status. This example makes no writes to any input and uses only a deliberately absent fixture.

```bash
cat > output/checked.sh <<'SCRIPT'
#!/usr/bin/env bash
if head -n 1 -- input/absent.txt; then
    printf 'done\n'
else
    rc=$?
    printf 'reader failed: status=%s\n' "$rc" >&2
    exit "$rc"
fi
SCRIPT
bash -n output/checked.sh || exit 1
bash output/checked.sh > logs/checked.out 2> logs/checked.err
rc=$?
printf 'checked status=%s\n' "$rc"
[ ! -s logs/checked.out ] && printf 'no success message\n'
cat -- logs/checked.err
```

Expected: nonzero reader status (GNU head typically 1), empty stdout, both the utility error and the explicit failure diagnostic on stderr. Capture `$?` first in the `else` branch; do not negate the command and then read the inverted status. A later `printf` must not turn an operational failure into success. This is the status handling learned in lesson 38, now applied to diagnosis.

### 9.1 Diagnose before changing the environment

When a script succeeds in your terminal and fails under another launcher, compare only relevant information: current working directory (`pwd -P`, redact before sharing), Bash version, target interpreter, resolution (`command -v head`, `type -a head`), known required environment settings, and existence/type of the authorized fixture. A shell path stored in `$SHELL` does not guarantee which interpreter executes the script. A different PATH or startup file can select different commands. Avoid solving this by making privileged changes or editing personal startup files. Use a clean, comparable child process, then record the difference.

```bash
( cd -- output || exit 1; if head -n 1 -- input/sample.txt; then printf 'unexpected\n'; else printf 'relative path resolved from child cwd\n'; fi )
head -n 1 -- input/sample.txt
```

Expected: a read error followed by the explanatory message, then `alpha` from the parent directory context. The subshell changes its own working directory, not the parent's. Do not mistake a missing relative path for an absent file everywhere.

## 10. Integrated guided workflow — repair a file-preview CLI

### 10.1 Specification

Imagine a small CLI used to preview the first record of a synthetic dataset before starting a local batch job. Its intended interface is `bash output/preview-fixed.sh NAME`. It accepts exactly one of the four fixture basenames `sample.txt`, `with space.txt`, `-note.txt`, `empty.txt`, plus `missing.txt` solely as a deliberate unavailable-input test. It requires the private lab root as the current directory, a real `input` directory, and a readable regular non-symlink input. The fixtures are controlled, small text files; the script is not a general-purpose arbitrary-path reader or a security boundary for a hostile filesystem. The filename allowlist is a pedagogical interface decision.

Contract: stdout is the first line including whatever newline is present (empty file produces no bytes); success status 0 only after the reader succeeds; invalid invocation status 2; unavailable authorized file status 1; otherwise propagate the reader's nonzero status. Stderr carries diagnostics. A reader may emit partial bytes before failure; a caller must quarantine captured output until the status is checked. No input or output file writes occur inside the CLI. Logs in the surrounding test harness are private. No action is taken on an invalid filename. The script assumes trusted Bash and utility resolution. Working-directory admission is the caller's responsibility; the `input` test alone does not authenticate the workspace.

### 10.2 Create the minimal faulty reproduction

Run this deliberately flawed version **only** with the fixed synthetic arguments shown here. The broken unquoted operand is an instructional example, not a reusable script.

```bash
cat > output/preview-bad.sh <<'SCRIPT'
#!/usr/bin/env bash
path="input/$1"
head -n 1 -- $path
printf 'preview complete\n'
SCRIPT
bash -n output/preview-bad.sh || exit 1
bash -x output/preview-bad.sh 'with space.txt' > logs/preview-bad.out 2> logs/preview-bad.err
rc=$?
printf 'broken preview status=%s\n' "$rc"
cat -- logs/preview-bad.out logs/preview-bad.err
```

Expected: status 0, stdout includes `preview complete`, and stderr reports missing operands caused by splitting the path into `input/with` and `space.txt`. The trace shows `head` receives two operands. `head` can print headers for multiple file operands, so do not assume its stdout contains only the completion message. In the fresh fixture neither split operand exists. The false status 0 is a second defect independent of quoting. The completion message is also a contract violation: it pollutes machine-readable stdout. There is no argument-count validation.

### 10.3 Fix root causes, not symptoms

```bash
cat > output/preview-fixed.sh <<'SCRIPT'
#!/usr/bin/env bash
if [ "$#" -ne 1 ]; then
    printf 'usage: preview-fixed.sh NAME\n' >&2
    exit 2
fi
case "$1" in
    sample.txt|'with space.txt'|-note.txt|empty.txt|missing.txt) ;;
    *) printf 'invalid fixture name\n' >&2; exit 2 ;;
esac
if [ -L input ] || [ ! -d input ]; then
    printf 'input directory unavailable\n' >&2
    exit 1
fi
path="input/$1"
if [ -L "$path" ] || [ ! -f "$path" ] || [ ! -r "$path" ]; then
    printf 'fixture unavailable\n' >&2
    exit 1
fi
if head -n 1 -- "$path"; then
    exit 0
else
    rc=$?
    printf 'reader failed: status=%s\n' "$rc" >&2
    exit "$rc"
fi
SCRIPT
bash -n output/preview-fixed.sh && printf 'fixed preview syntax accepted\n'
```

Explain each repair before testing: the count check occurs before accessing `$1`; `case` contains fixed literal choices; the path is assembled from a known basename and a fixed directory; `-L` rejects symlinks including dangling links; `-f` rejects directories and special files; `-r` is a preliminary access check; quoting preserves one argument; `--` ends option parsing for GNU head; the reader's status is explicit, and diagnostic output stays on stderr. The initial checks do not prevent a concurrent modification between check and open. No adversarial writer is admitted in this lab. Do not generalize this to a production file service without stronger design.

### 10.4 Test the corrected script with an independent oracle

Test cases have three dimensions: status, result bytes, and diagnostic behavior. An expected blank file is not the same as an expected blank line (one newline byte). The test harness below uses `cmp` for exact bytes. Its expected bytes are literal values specified from the fixtures, independent of the CLI. The harness runs in a child subshell so it cannot alter the learner's parent functions. The four log files are newly created here and intentionally overwritten for each case within this one private test harness. The resulting log files reflect the **last** test only; retain per-case sanitized summaries, or use distinct authorized names if you need raw evidence.

```bash
(
    failures=0
    check_case() {
        local expected_rc=$1 expected_text=$2 expected_err=$3 name=$4 rc err_ok=0
        shift 4
        printf '%s' "$expected_text" > logs/expected.out || return 1
        printf '%s' "$expected_err" > logs/expected.err || return 1
        bash output/preview-fixed.sh "$@" > logs/actual.out 2> logs/actual.err
        rc=$?
        if cmp -s -- logs/expected.err logs/actual.err; then err_ok=1; fi
        if [ "$rc" -eq "$expected_rc" ] && [ "$err_ok" -eq 1 ] && cmp -s -- logs/expected.out logs/actual.out; then
            printf 'PASS %s\n' "$name"
        else
            printf 'FAIL %s (status=%s)\n' "$name" "$rc" >&2
            return 1
        fi
    }
    check_case 0 $'alpha\n' '' ordinary sample.txt || failures=$((failures+1))
    check_case 0 $'space-one\n' '' whitespace 'with space.txt' || failures=$((failures+1))
    check_case 0 $'dash-one\n' '' dash -note.txt || failures=$((failures+1))
    check_case 0 '' '' empty-file empty.txt || failures=$((failures+1))
    check_case 1 '' $'fixture unavailable\n' missing missing.txt || failures=$((failures+1))
    check_case 2 '' $'usage: preview-fixed.sh NAME\n' no-args || failures=$((failures+1))
    check_case 2 '' $'usage: preview-fixed.sh NAME\n' extra sample.txt empty.txt || failures=$((failures+1))
    check_case 2 '' $'invalid fixture name\n' traversal ../sample.txt || failures=$((failures+1))
    check_case 2 '' $'invalid fixture name\n' wildcard '*' || failures=$((failures+1))
    check_case 2 '' $'invalid fixture name\n' empty-arg '' || failures=$((failures+1))
    printf 'failed=%s\n' "$failures"
    [ "$failures" -eq 0 ]
)
```

Expected: ten `PASS` lines and `failed=0`, with subshell status 0. If a check fails, stop. Review the last relevant captures and rerun that case in isolation, comparing actual to independently specified expected bytes. Do not change expected outputs merely to match a faulty implementation. Do not re-run a write block without checking which files it will overwrite. The function treats any comparison error as failure, not equality.

### 10.5 Verify preservation and a representative permission failure

The next block changes only the mode of the newly created `input/sample.txt` owned by the learner. It demonstrates permission rejection in a normal-user Linux lab. Do not perform this test as root or on an unrelated file. Record the original mode mentally from setup (600 under `umask 077` on a typical Linux filesystem, subject to ACL behavior); in an environment where the fixture is not owned by you or mode is not 600, skip this optional mode test, record why, and do not force permissions. The child shell attempts to restore mode on normal exit and handled INT/TERM interruption; an unsuccessful restoration, another signal, a forced termination or host failure could still leave the mode changed, in which case manually restore only this known synthetic file.

```bash
(
    [ ! -L input/sample.txt ] && [ -f input/sample.txt ] && [ -O input/sample.txt ] || exit 1
    original_mode=$(stat -c '%a' -- input/sample.txt) || exit 1
    [ "$original_mode" = 600 ] || exit 1
    trap 'chmod u+r -- input/sample.txt' EXIT
    trap 'exit 130' INT
    trap 'exit 143' TERM
    chmod u-r -- input/sample.txt || exit 1
    bash output/preview-fixed.sh sample.txt > logs/perm.out 2> logs/perm.err
    rc=$?
    printf 'permission test status=%s\n' "$rc"
    [ "$rc" -eq 1 ] && [ ! -s logs/perm.out ] || exit 1
    printf 'fixture unavailable\n' > logs/perm.expected
    cmp -s -- logs/perm.expected logs/perm.err || exit 1
) || exit 1
[ -r input/sample.txt ] && printf 'fixture readable again\n'
```

Expected status 1 from the CLI, then readable again after the child exits. The subshell itself should return zero if its assertions and cleanup work. On an ACL or filesystem implementation with different access rules, do not claim a permission test passed. Restore the original mode and record the limitation. `stat -c` and `-O` are GNU/Bash-specific choices here, not a generic POSIX recipe.

Check all original regular fixture bytes without relying on the corrected preview program. Process substitution below is a Bash technique that exposes a finite producer's output as an input path; the producers are reviewed literal `printf` calls. Their output is compared using `cmp` and the whole conjunction must succeed. The deeper portable alternatives belong to lesson 42.

```bash
cmp -s -- input/sample.txt <(printf 'alpha\nbeta\n') &&
cmp -s -- 'input/with space.txt' <(printf 'space-one\nspace-two\n') &&
cmp -s -- input/-note.txt <(printf 'dash-one\n') &&
cmp -s -- input/empty.txt <(printf '%s' '') &&
cmp -s -- input/sentinel.txt <(printf 'keep-me\n') &&
printf 'all five fixture contents preserved\n'
```

Expected: the preservation message. These comparisons prove bytes matched at the time checked; they do not prove arbitrary concurrent safety. For operational failure after a reader starts, test with a controlled fake reader only in an isolated test harness and trusted temporary PATH, or use a simulated status on paper. Do not disconnect a real disk or interfere with a service. Test both partial output and nonzero status: a caller must not commit it. The example intentionally avoids adding a production fault-injection feature to the CLI.

## 11. Build a verification gate, not a collection of green badges

| Gate | What it answers | What it does not establish |
|---|---|---|
| Review source and context | Is this code appropriate to run in the admitted lab? | Runtime correctness |
| `bash -n` | Can Bash parse the checked source? | Valid input, tool presence, output correctness, side-effect safety |
| ShellCheck | Are supported static checks satisfied under these settings? | Every defect is absent, every branch was tested |
| Targeted `bash -x` | Which expanded commands were attempted on this run? | All branches, external internals, absence of credentials, correctness |
| Behavioral tests | Did selected cases match an independent oracle? | All possible cases, all platforms, concurrency correctness |
| State / cleanup checks | Were the selected resources preserved/released as required? | Durable rollback or universal recovery |

For an actual CI pipeline, make syntax, required static analysis, and runtime tests distinct gates. If the static analyzer is unavailable, record a blocked gate rather than silently turning absence into success. A trace is ordinarily a developer diagnostic tool, not a default CI artifact. Avoid generating full traces in routine successful runs. Pin tool versions according to project policy, test on intended runtimes, and preserve statuses and evidence for failures. Do not run a real deployment simply to see if a checker was right. A script that passes every selected check still has a bounded assurance claim.

### Example engineering decision

A teammate offers to "fix" an unreliable job runner by adding `set -euo pipefail` and enabling xtrace everywhere. Evaluate the proposal: it may expose selected hidden failures, but `errexit` exceptions, valid false predicates, cleanup status, secret exposure and missing semantic tests remain. First reproduce the actual failure, establish a precise contract and apply a small explicit repair. Add option settings only when their behavior matches that contract. Use targeted synthetic trace if necessary, and verify output and state before declaring success.

## 12. Troubleshooting decision table and compatibility

| Observation | First action | Follow-up |
|---|---|---|
| Parser reports unexpected EOF | Inspect previous open quotes, `if`, `case`, loop or function delimiters | Fix syntax in a copy and rerun `bash -n`; do not execute malformed source. |
| Syntax passes, command reports missing operand | Check trace for expansion and argument boundaries with synthetic input | Quote the value or use an array as appropriate; retest spaces and empty values. |
| Command not found | Inspect interpreter and `command -v` in admitted context | Verify installed implementation; do not change global PATH or install random packages. |
| Trace says command attempted but status nonzero | Read stderr, save immediate status and inspect prerequisites | Do not assume an attempted command completed. |
| Status zero with wrong output | Compare bytes to independent oracle | Trace branch selection and expansion; fix logic rather than swallowing diagnostics. |
| Stderr contains both trace and application errors | Separate trace descriptor or compare a normal run | Never strip all stderr to hide warnings. |
| `bash -x` outputs nothing useful | Check whether tracing is disabled or program is external | Inspect only relevant shell context; external instrumentation belongs later. |
| `ShellCheck` absent | Mark pending | Use syntax, source review and tests now; arrange approved static analysis later. |
| ShellCheck reports unexpected dialect error | Read shebang and check target dialect/version | Select correct dialect; don't rewrite to satisfy an unrelated target. |
| Source not followed by static analyzer | Check approved file inventory and analyzer options | Analyze known source files explicitly; don't permit unrestricted source resolution. |
| Suspected credential exposure | Stop trace and sharing | Follow incident and credential policy; use synthetic reproducer. |

Compatibility: Bash invocation flags and xtrace behavior must be checked against the installed version. `BASH_SOURCE`, `BASH_XTRACEFD`, `[[ ]]`, arrays and process substitution are Bash-oriented features, not universal `sh` constructs. `sh -n`/`sh -x` check or execute the selected sh implementation, not Bash. WSL 2 and a Linux VM generally supply a Linux userspace, but host-mounted files can differ in permission and line-ending behavior. Containers may lack documentation, utilities or a writable home; no privilege escalation or bind-mounting host data to complete this lesson. CRLF may cause confusing parse or execution behavior, particularly in shebangs; inspect a synthetic copy and use an approved editor to save LF, rather than batch-changing real files. ShellCheck is a separate executable, independent of whether Bash is installed. Its host platform and supported dialects need not match your target exactly. Record versions and repeat tests on intended deployment environments rather than claiming universal conformance.

## 13. Industry applications and trade-offs

| Discipline | Application | Evidence of a good repair |
|---|---|---|
| Software/backend | CLI wrapper passes incorrect arguments to a service utility | Exact argv-oriented tests and preserved status |
| Data engineering | Dataset path contains spaces, missing input or empty file | Correct input classification, output checks and no source mutation |
| DevOps/SRE | Build step fails but deployment wrapper reports success | Explicit failure propagation and a blocked downstream action |
| MLOps | Experiment launcher silently uses wrong configuration | Validated configuration, version inventory and reproducible synthetic run |
| AI infrastructure | GPU job wrapper logs sensitive environment or repeats failed work | Scoped diagnostic traces and bounded failure behavior without exposing credentials |
| GenAI and agentic systems | Generated shell code passes syntax but implements the wrong task | Independently reviewed code, synthetic tests and safety gates; agent claims are not proof |

Static analysis is generally cheap relative to repeatedly executing a workload; it can find defects early but cannot replace targeted tests. Runtime tracing increases observability at the cost of time, storage, potentially changed timing, and privacy. A small synthetic reproducer costs less and is safer than tracing a real training job. Maintainability improves when functions have explicit contracts and diagnostics, rather than relying on a global tracing flag. If the shell logic grows into complex parsing or application control, revisit language choice in lesson 42. The goal is appropriate assurance for the operation, not maximal logging.

## 14. Independent exercises and mastery checks

Attempt these without copying a complete solution. Use fresh synthetic workspaces separate from the guided fixture, and retain only redacted evidence. Do not execute any known malformed script. Keep independent implementations separate from the supplied examples.

### Exercise A — grammar diagnosis

Write a three-line conditional with one missing grammar token in a new file. Predict whether `bash -n` accepts it. Check the diagnostic, correct a copy and verify syntax and expected output. Acceptance: nonzero parser result on the malformed file, no side effects, corrected file passes and produces the specified output. Explain why a line number may point after the actual error.

### Exercise B — diagnose a quoting failure

Create a new script that prints one argument in brackets, with a deliberate unquoted expansion used only for synthetic printing. Use a spaced value, empty string and literal wildcard. Set up two small files in the private lab so wildcard expansion is visible. Compare trace and exact output against your own expected fixtures. Repair it, run static analysis where available and retest. Acceptance: exactly one bracketed value for each invocation, including the empty string; no file modifications. Explain why a clean syntax check did not find the bug.

### Exercise C — failure propagation

Develop a reviewed synthetic producer that prints one line and returns a chosen nonzero status. A wrapper must report failure without presenting the captured bytes as a successful result. Define the status contract and a success case independently. Use a failure test and a regression test. Acceptance: actual primary status is propagated, success result withheld on failure, diagnostics separate. No arbitrary commands or dynamic evaluation. Hint: use a checked assignment and the immediate status in its `else` branch.

### Exercise D — trace separation and privacy

Use a child script with two untraced operations and two traced synthetic operations. Route stdout, stderr and trace to three separate files if your Bash supports it. Make the trace prefix include line context. Explain descriptor ownership and why unsetting `BASH_XTRACEFD=2` would be dangerous. Acceptance: only intended operations are traced; no real sensitive values, no inherited configuration changes. If unavailable, demonstrate ordinary stderr trace and mark the dedicated descriptor exercise pending.

### Exercise E — static analysis triage

Review a synthetic script containing one of the documented warning patterns from section 8. Predict the relevant diagnostic. Run ShellCheck in an approved environment, record version, exact code and outcome, justify a correction and verify behavior. If missing, explain the warning from the local/official documentation and leave the live gate pending. Do not invent a ShellCheck transcript or disable warnings to obtain a green result.

### Exercise F — extend the preview test matrix

Design three additional tests in a separate private lab: one valid input variant, one invalid usage case and one operational failure (a missing or denied synthetic fixture, or a controlled mock). Include exact stdout, stderr and status expectations, and compare original input bytes afterward. Explain the limits of the test. Do not use actual I/O faults, real data or external services.

### Conceptual questions (attempt before requesting feedback)

1. Why can an invalid script with a grammar error late in the file have already changed state during normal execution?
2. How does `bash -n` differ from a tool's application-level dry-run option?
3. Why do two scripts with status zero and different byte output require a functional test?
4. Which descriptor receives xtrace by default, and what problem occurs when it shares the error stream?
5. Why should `PS4` be single-quoted when assigned a line-number expansion?
6. What does ShellCheck status 1 mean versus status 2? What if it is not installed?
7. Why does `local result=$(command)` potentially hide a failure? What is the safer design?
8. Can quoting alone enforce filesystem authorization? Why not?
9. Why can a trace record show a command that did not succeed?
10. How would you verify that a repaired script didn't change its original input or leak temporary files?

## 15. Cleanup, rollback and evidence

Save only a sanitized summary of your results in your approved learning notes. Do not move raw traces outside the lab. Before cleanup, confirm `pwd -P` equals the recorded physical lab root, inspect the directory contents, confirm the current directory is the new private workspace, and ensure no unrelated files or processes exist. All paths below are exact synthetic paths created by the guided sequence. `rm -i` prompts before deleting; `-f` is deliberately not used. Missing optional logs are normal, so inspect and remove only those that exist. If a listed path is unexpected or a directory, stop and investigate rather than using recursion. If an exercise generated additional files, inspect and release those separately by exact name. Do not delete preserved evidence required by an incident policy. This is a teaching lab, not a live incident.

```bash
[ "$(pwd -P)" = "$lab" ] || exit 1
# Review the exact known file list and respond to each confirmation.
for file in input/sample.txt 'input/with space.txt' input/-note.txt input/empty.txt input/sentinel.txt \
    output/bad-syntax.sh output/good-syntax.sh output/noexec-demo.sh output/marker.txt \
    output/debug-bad.sh output/debug.sh output/expected.txt output/scoped.sh \
    output/masked.sh output/checked.sh output/preview-bad.sh output/preview-fixed.sh \
    logs/syntax.err logs/bad.out logs/bad.trace logs/good.out logs/trace.txt \
    logs/separate.out logs/separate.err logs/separate.trace logs/lint-bad.txt logs/lint-bad.err \
    logs/lint-good.txt logs/lint-good.err logs/masked.out logs/masked.err logs/checked.out logs/checked.err \
    logs/preview-bad.out logs/preview-bad.err logs/expected.out logs/expected.err logs/actual.out logs/actual.err \
    logs/perm.out logs/perm.err logs/perm.expected; do
    if [ -L "$file" ]; then printf 'unexpected link: stop\n' >&2; exit 1; fi
    if [ -e "$file" ]; then
        [ -f "$file" ] || exit 1
        rm -i -- "$file" || exit 1
        [ ! -e "$file" ] || exit 1
    fi
done
rmdir -- input output logs || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
[ ! -e "$lab" ] && printf 'guided workspace released\n'
```

The cleanup is intentionally interactive. Do not pipe automatic confirmations into `rm` as a learner. If you decline, `rm -i` may return success even though the file remains; the existence check stops the sequence. `rmdir` refuses nonempty directories; inspect remaining items, do not escalate to recursive deletion. The final existence check verifies name absence, not secure erasure of storage. Exit the dedicated clean shell manually when finished, taking care not to close an unrelated terminal. If the session is interrupted before cleanup, identify the exact owned workspace and inspect before resuming; use lesson 39's resource-ownership reasoning rather than deleting any similarly named directory.

Suggested evidence record (fill in observed results, do not copy expectations as evidence):

| Field | Learner observation |
|---|---|
| Lab environment and versions, redacted | |
| Test ID and intended contract | |
| Expected status/stdout/stderr/state | |
| Actual status/stdout/stderr/state | |
| Hypothesis and minimal reproducer | |
| Syntax and static-analysis status, including pending | |
| Trace observation, sanitized | |
| Correction and regression results | |
| Input preservation and cleanup | |
| Remaining uncertainty / next revision | |

## 16. Mastery gate and next lesson

The proposed lesson-level gate is evidence-based; it does not replace the module mastery assessment. Before proceeding, demonstrate that you can independently classify a syntax, runtime and semantic defect; identify one minimal reproducible test; explain why each check answers a different question; fix an argument-boundary defect; propagate an operational failure; independently compare expected output and preserve original inputs; and show safe cleanup. Complete the trace separation exercise where available and perform live ShellCheck analysis in an approved environment. Missing tools or absent evidence leave the relevant practical requirement pending. Guided completion alone does not establish independent competence. Review lessons 15, 17, 31, 35, 38 or 39 according to the specific gap. Do not move on if you cannot explain the difference between a successful status and a correct result or if your debugging process exposes sensitive values.

Continue with [41 — safe shell scripting, quoting, untrusted input and no eval](41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) and later [42 — portable shell versus Bash and Python](42-portable-posix-shell-vs-bash-and-when-to-use-python.md). Reuse this verification workflow in [Lab 07 — ShellCheck, debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md), and the [reliable command-line job runner project](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). They integrate prior lessons rather than introducing unreviewed production changes here.
