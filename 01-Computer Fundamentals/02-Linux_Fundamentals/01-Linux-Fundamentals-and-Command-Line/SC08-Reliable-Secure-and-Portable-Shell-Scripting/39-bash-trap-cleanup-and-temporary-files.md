# Bash traps, cleanup and temporary files

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC08-Reliable-Secure-and-Portable-Shell-Scripting/`  
**Original lesson:** 39 · **Scheduled position:** 40/62  
**Suggested study duration:** 100–150 minutes, plus independent practice.

## 1. Purpose: make the resource lifecycle reliable

Consider a script that creates a temporary file while preparing a dataset. On a normal run, it finishes reading the dataset and removes the temporary file. On a failed run, the read fails and the script exits before reaching its last command. On an interrupted run, the operator requests cancellation. If the script has no deliberate cleanup strategy, each failed attempt may leave scratch files behind. A retry can then consume extra disk space, read an outdated result, or collide with another execution.

The problem is bigger than deleting files. A reliable script must know which resources it owns, what state the work reached, whether it should release or retain each resource, and what status to communicate to its caller. It must not remove another run's work merely because a filename looks temporary. Cleanup is part of the task contract, not an optional final command.

In lesson 38 you learned to detect failures and preserve statuses. This lesson extends that knowledge to the **resource lifecycle**. You will learn how Bash registers actions for shell events and signals, how to create private temporary files and directories, and how to write cleanup that remains safe on success, failure and certain interruptions. The scope is bounded, local, single-user Bash automation, not a general process supervisor, distributed recovery engine or secure deletion system.

By the end, you should be able to:

- Explain a signal, a Bash trap and the special `EXIT` event, and distinguish their responsibilities.
- Register, inspect and remove trap actions; reason about when their code and expansions run.
- Use `mktemp` to create actual unique files and directories under an admitted parent, with appropriate permissions.
- Design a resource-ownership contract, install cleanup early, preserve the main status, and handle cleanup failures explicitly.
- Make cleanup repeatable for already-released resources without deleting arbitrary paths.
- Explain why `SIGKILL`, inherited ignored signals, process replacement, host failure, interrupted acquisition and concurrent writers limit cleanup guarantees.
- Demonstrate normal completion, deliberate failure, controlled self-signals, temporary creation failure and retained-resource recovery using synthetic fixtures.
- Verify resource absence or retention, input preservation and the actual exit status separately.

## 2. Prerequisites and scope boundaries

| Prerequisite lesson | Reuse in this lesson |
|---|---|
| [09 — mkdir, rmdir, touch and mktemp](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Creating real temporary resources and removing only empty directories |
| [10 — cp, mv, ln and safe rm](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [12 — file and path inspection](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Owned paths, links, deletion boundaries and inspection |
| [15 — quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve values and avoid early expansion |
| [17 — redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19 — chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Safe writes and immediate status capture |
| [25 — jobs and terminal sessions](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | Foreground process groups, cancellation and completion |
| [30 — script execution](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31 — parameters](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Child-shell boundaries, argument validation |
| [32 — tests](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33 — branching](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Explicit checks and allowlists |
| [35 — functions](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md), [38 — error handling](38-bash-set-options-pipefail-and-error-handling.md) | Local scope, status propagation, errexit exceptions |

Follow the [stage safe-command execution policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md). Revise only the missing skills. You should already be able to explain why `rm` does not move a file to a recycle bin, why `rmdir` refuses nonempty directories, how `$?` changes, and why a function may alter the calling shell. If not, revisit those lessons before executing the examples.

Later lessons own static analysis, secure input processing and portability in greater depth. Module 02 owns system administration and backup procedures; Module 04 owns remote session operations; Module 05 owns advanced incident and resource diagnosis. Do not modify system temporary-directory policies, services or production jobs to learn traps. No cloud account, GPU, package installation or privileged command is required.

**Learning method:** predict event → predict handler and final status → execute in the admitted lab → inspect exact filesystem state → compare evidence → explain the failure boundary → repeat independently.

## 3. Mental model: resource ownership and lifetime

A resource is something a program acquires and must manage: a file, directory, open descriptor, lock, session or child process. Here we acquire only temporary files/directories and ordinary short-lived commands. The term *temporary* means the application intends a limited lifetime; it does not imply the OS will automatically delete the resource when the application stops.

```text
admit authorized parent + validate input
                   |
initialize owned-resource variables to empty
                   |
register EXIT handler + chosen signal policy
                   |
acquire resource -- failure --> report, exit (nothing known to release)
                   |
record actual created path
                   |
perform bounded work -- failure/interruption --> record primary status
                   |
               exit request
                   |
       EXIT handler: release only owned resources
                   |
       preserve primary failure; report cleanup failure
                   |
            caller checks final status + evidence
```

This diagram is conceptual. There is a small acquisition-to-recording window: a temporary resource might be created just before an interruption prevents the shell from recording its name. Installing a trap first reduces exposure but cannot make the entire acquisition atomic with shell state updates. Do not claim a script is leak-proof.

Different resources have different owners and lifetimes:

| Resource | Typical owner | What happens when the shell exits? |
|---|---|---|
| Shell variable | Shell execution environment | Normally disappears with that environment. |
| Open descriptor in that process | Process | Kernel releases that process's descriptor references; other processes may still hold references. |
| Named scratch file | Application that created it | Name can remain on the filesystem until explicitly removed or an applicable external policy acts. |
| Temporary directory | Application | May remain along with its contents. |
| Output promised to another stage | Workflow/product owner | Must not automatically be treated as scratch. |
| Child process | Launching application / supervisor | May continue; exiting a parent is not a universal child-termination mechanism. |

A useful distinction is **release versus rollback**. Removing an owned scratch file releases a resource. It does not undo a database write, restore a previously overwritten file, reverse an API call or recover a model checkpoint. Such operations need their own transaction, compensation, publication or recovery design in later disciplines. Never register a permanent output for deletion just because it was produced by a script.

## 4. Signals, traps and Bash execution boundaries

### 4.1 What is a signal?

A signal is an OS notification delivered to a process (or selected threads within a process, in the broader OS model). A signal can request termination, report an event or affect execution. The receiving process's disposition determines whether it takes the default action, ignores the signal or handles it when permitted. Signal delivery is not the same as sending a line of text to stdin. It is also not a promise that application cleanup has completed.

| Name | Common purpose on Linux | Lesson policy |
|---|---|---|
| `SIGINT` (`INT`) | Interrupt; commonly generated by Ctrl-C for the terminal foreground process group | Handle in owned child scripts and choose status 130. |
| `SIGTERM` (`TERM`) | Request orderly termination | Handle in owned child scripts and choose status 143. |
| `SIGHUP` (`HUP`) | Hangup notification, historically tied to terminal disconnection | Optional explicit handler; choose status 129 in the integrated lab. |
| `SIGQUIT` (`QUIT`) | Quit request; default may produce a core dump | Awareness only; do not exercise. |
| `SIGKILL` (`KILL`) | Forced termination | Cannot be caught or ignored; never send it for this lesson. |
| `SIGSTOP` (`STOP`) | Stop execution | Cannot be caught or ignored; not a cleanup event. |
| `SIGPIPE` (`PIPE`) | Write to a pipe with no readers | Reuse lesson 38; not a general cleanup trigger. |

Bash commonly reports a command terminated by signal number `N` using `128 + N`. On Linux, INT is 2, TERM 15, HUP 1, so the corresponding numbers are 130, 143 and 129. In the examples we explicitly choose those numbers with `exit`. A numeric exit code alone cannot distinguish an explicit `exit 143` from every signal-related termination path. Do not assign unrelated application outcomes these conventional interruption codes without documenting your contract. Use signal names rather than memorizing numbers for sending signals.

### 4.2 What is a trap?

`trap` is a Bash builtin that associates a shell action with a signal or special shell event. Bash receives the relevant event and runs the registered action at an appropriate execution point. It is not an OS service, and it does not install your shell functions into external programs. It is scoped to the shell execution environment.

| Syntax (Bash) | Meaning |
|---|---|
| `trap 'action' EXIT` | Register shell code for ordinary shell exit. `0` also denotes this event. |
| `trap cleanup EXIT` | Register a fixed function name as the action. Define the function before the event can occur. |
| `trap 'exit 143' TERM` | Explicitly request shell exit after the TERM trap runs. |
| `trap -p EXIT` | Print the current registered EXIT action, if any. |
| `trap -l` | List signal names and numbers on the installed system. |
| `trap - EXIT` | Remove the EXIT action. For an OS signal, `-` resets its disposition to the shell's original value rather than necessarily forcing the OS default. |
| `trap '' INT` | Ignore INT where permitted; do not use this to make a workload uncancellable. |

An `EXIT` trap is not an operating-system signal. It is a Bash event associated with the shell leaving its execution environment. `ERR` is another special event (introduced in lesson 38); its conditional exceptions mean it is not a universal resource-cleanup mechanism. Bash also supports `DEBUG` and `RETURN`, useful in specialized debugging or instrumentation; they are not required for this lesson.

A signal handler that only prints a message does not necessarily terminate the script. For an orderly-cancellation contract, explicitly request an exit after recording the event. A single `EXIT` handler then centralizes cleanup. Avoid registering the same deletion action independently for INT, TERM and EXIT without reasoning about repeated invocation.

### 4.3 Timing, foreground commands and children

If Bash is waiting for a foreground command when a trapped signal arrives, the shell generally defers executing its trap until that command finishes. When waiting using Bash's `wait` builtin for an asynchronous command, a trapped signal can interrupt the wait and run the trap promptly. An interrupted `wait` is not proof that the child has stopped. The child may still be writing. You must not remove a shared temporary directory while a surviving worker is using it. Worker shutdown and reaping require their own ownership and synchronization protocol. Our examples deliberately launch no persistent workers.

A new Bash or a subshell does not simply inherit all active handlers. Caught signal dispositions are generally reset in subshell execution environments, and ignored dispositions can persist. In particular, a noninteractive Bash cannot trap a signal that was ignored when it started. Asynchronous commands without job control can inherit ignored INT/QUIT. Hence the live self-signal tests below are foreground child scripts, not background jobs or commands sent to unrelated processes. Trap settings in the learner's parent shell must remain unchanged.

Never source a training script that calls `exit`; a sourced script runs in the current shell. Use `bash path/to/script.sh` instead. A successful `exec` that replaces the shell with another program also cannot be relied upon to execute its EXIT trap first. Reuse the execution boundaries from lessons 25 and 30.

## 5. Lab admission and safe workspace

Use a previously admitted, normal-user Linux lab: native Linux, Ubuntu guest VM or WSL 2 in Linux home. A restricted container is suitable only with a writable private synthetic home and the required tools. No host mounts, secrets, personal files, shared directories, production data or actual configuration edits. The directory convention is not isolation from malicious code or concurrent same-user modification. Use a single learner with no other writers.

Start a dedicated clean Bash (from your normal shell, run `env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C bash --noprofile --norc` in the admitted environment). If your tools are installed elsewhere, first verify their trusted locations and adapt the path. Do not copy an untrusted PATH. Ensure `$HOME` is the authorized Linux home, not a host share or unexpected symlink; verify physically. The examples use GNU `mktemp`, `rm`, `rmdir`, `stat`, `cmp` and Bash. Check `bash --version`, `mktemp --version`, `help trap`, `help kill` and `command -v` for the utilities. If an option is absent, use the local manual, not a guess. If the environment is root or an untrusted parent, do not execute.

All following fenced `bash` blocks form a **sequential guided lab** (unless clearly noted), in this dedicated shell. Each child Bash is isolated from the parent. Displayed expected output is not input. Commands are small and bounded. Review each outcome before continuing. If setup fails or any unexpected state appears, stop and inspect, rather than pasting the remaining steps.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf 'stop: non-root lab required\n' >&2
    exit 1
fi
umask 077
lab=$(mktemp -d -- "$HOME/linux-trap.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
lab=$(pwd -P) || exit 1
mkdir -- input output || exit 1
printf 'alpha\nbeta\n' > input/sample.txt || exit 1
printf 'preserve me\n' > output/sentinel.txt || exit 1
printf 'alpha\nbeta\n' > output/expected-input.txt || exit 1
printf 'preserve me\n' > output/expected-sentinel.txt || exit 1
```

Expected state: a fresh private root with `input/sample.txt` and three known regular files under `output`. The exact directory name is environment dependent. `umask 077` limits permissions on new objects in this shell and descendants; it does not repair existing permissions or override ACL/host policy. The laboratory parent should already be private and authorized. Do not create the examples under `/mnt/c`, `/`, a repository containing valuable files or a production work directory.

## 6. First trap experiments (no file changes)

### 6.1 EXIT on normal completion and deliberate failure

```bash
bash -c 'trap '\''printf "exit handler saw %s\n" "$?"'\'' EXIT; printf "work\n"; exit 0'
printf 'caller status=%s\n' "$?"
bash -c 'trap '\''printf "exit handler saw %s\n" "$?"'\'' EXIT; exit 7'
printf 'caller status=%s\n' "$?"
```

Documented expected output:

```text
work
exit handler saw 0
caller status=0
exit handler saw 7
caller status=7
```

The nested shell's single-quoted command string contains a literal single-quoted trap action, assembled using Bash's ` '\'' ` quoting technique from lesson 15 (the displayed spaces here are explanatory, not part of the actual command). The `printf` in the handler sees the status at the time the trap starts. For ordinary shell exit, the trap's last command does not automatically replace the original status; an explicit `exit` in the handler can. We will use that explicit exit to handle cleanup failures deliberately. Parent-side `printf` must inspect `$?` immediately, before another command changes it.

### 6.2 Register, inspect, replace and remove

```bash
bash -c '
    first() { printf "first\n"; }
    second() { printf "second\n"; }
    trap first EXIT
    trap -p EXIT
    trap second EXIT
    trap -p EXIT
    trap - EXIT
    printf "no exit action remains\n"
'
```

Expected: two trap declarations (formatting may differ) followed by `no exit action remains`. Neither `first` nor `second` prints, because the second registration replaces the first, and the third removes it. Registrations do not automatically accumulate. If multiple modules acquire resources in one shell, they need one coordinated cleanup owner rather than competing trap assignments.

### 6.3 Trap expansion time

The action is shell code evaluated when the event occurs. Shell quoting during registration determines what is stored. Using double quotes around a trap string can expand variables or substitutions immediately, freezing an earlier value into the action text. Embedding arbitrary path or user data into code can also introduce a later interpretation problem. Prefer a fixed function name or single-quoted action containing quoted variable references.

```bash
bash -c '
    label=early
    trap "printf '\''%s\\n'\'' \"$label\"" EXIT
    label=late
'
bash -c '
    label=early
    report() { printf "%s\n" "$label"; }
    trap report EXIT
    label=late
'
```

Expected:

```text
early
late
```

These harmless constant strings illustrate timing; do not copy the double-quoted construction for deletion. A function registered by name reads the variable when called. Keep resource paths in variables and quote them as arguments, rather than interpolating them into executable trap strings.

### 6.4 Controlled self-signals

This demonstration sends only INT or TERM to the **fresh foreground child Bash itself** using its own `$BASHPID`. `kill` sends a signal; it does not necessarily terminate a process. Never replace the PID with a guessed process ID, `$$` in a subshell, zero, negative PID, process group or an unrelated job. Do not execute the inner commands separately in your main shell. If your environment starts Bash with the relevant signal ignored, the handler may not run; mark the live test pending and use the paper trace. No persistent jobs or forced termination are used.

```bash
bash -c '
    trap '\''printf "exit cleanup event\n"'\'' EXIT
    trap '\''exit 130'\'' INT
    kill -s INT "$BASHPID" || exit 1
    printf "unexpected: INT handler did not exit\n" >&2
    exit 1
'
printf 'INT status=%s\n' "$?"
bash -c '
    trap '\''printf "exit cleanup event\n"'\'' EXIT
    trap '\''exit 143'\'' TERM
    kill -s TERM "$BASHPID" || exit 1
    printf "unexpected: TERM handler did not exit\n" >&2
    exit 1
'
printf 'TERM status=%s\n' "$?"
```

Expected in a normal foreground Bash with neither signal ignored:

```text
exit cleanup event
INT status=130
exit cleanup event
TERM status=143
```

Trace TERM: the shell registers both actions, sends TERM to itself, runs the TERM action, requests `exit 143`, then runs the EXIT action before returning status 143. This is a deterministic small demonstration, not a claim about timing while arbitrary external commands are running.

## 7. Secure temporary-resource creation

A fixed scratch filename such as `output/task.tmp` can collide with another run or an existing link. A name chosen using `$$`, a timestamp or a guessed random number is not equivalent to securely creating a new file. A separate check followed by a write has a race between checking and opening. `mktemp` creates the resource and returns the created pathname. The operating system helps ensure the new name does not collide at creation. It does not secure an untrusted parent directory or prevent later modifications by the same account.

| Command form (GNU) | Meaning / boundary |
|---|---|
| `mktemp -- "$lab/output/task.XXXXXXXX"` | Create a file using the explicit template in the private parent. |
| `mktemp -d -- "$lab/output/run.XXXXXXXX"` | Create a directory. |
| `mktemp -p DIRECTORY TEMPLATE` | GNU option for selecting a parent; verify local implementation. We use explicit paths instead. |
| `mktemp -u ...` | Only generate a name; no resource created. Do not use it as a secure acquisition strategy. |
| `mktemp` with no explicit template | Default location can depend on implementation and `TMPDIR`; not our lab contract. |

GNU templates require at least three consecutive `X` characters in the last component under the usual template form; we choose eight. A random suffix is not authorization. GNU creates files with owner read/write and directories with owner read/write/search permissions, restricted further by umask. A private directory is often easier to reason about for several scratch files, because its children can use fixed names inside a freshly created parent. Check local permissions rather than assuming the exact mode under every filesystem and policy.

```bash
scratch=$(mktemp -- "$lab/output/task.XXXXXXXX") || exit 1
printf 'synthetic scratch\n' > "$scratch" || exit 1
stat -c 'file mode=%a' -- "$scratch"
cat -- "$scratch"
rm -- "$scratch" || exit 1
[ ! -e "$scratch" ] && [ ! -L "$scratch" ] || exit 1
scratch_dir=$(mktemp -d -- "$lab/output/run.XXXXXXXX") || exit 1
stat -c 'directory mode=%a' -- "$scratch_dir"
rmdir -- "$scratch_dir" || exit 1
[ ! -e "$scratch_dir" ] && [ ! -L "$scratch_dir" ] || exit 1
unset scratch scratch_dir
```

Expected with the stated GNU environment and umask: file mode 600, text `synthetic scratch`, directory mode 700. The two paths are unique and no longer exist at the end. This is a manual demonstration of acquire → use → release. If it is interrupted, inspect only the exact resources you recorded. The next section introduces automatic cleanup. `rm` removes a filesystem name; it is not guaranteed secure erasure or recovery to a recycle bin. The exercise removes only objects you just created and verified. `rmdir` is intentionally nonrecursive.

## 8. Design a cleanup function that preserves the primary status

### 8.1 The exit-status contract

The primary result is the status of the work or cancellation request. Cleanup has a separate outcome. A reasonable policy for a small local script is:

| Primary status | Cleanup result | Final status | Why |
|---:|---|---:|---|
| 0 | Success / nothing acquired | 0 | Work and resource lifecycle both satisfy the contract. |
| 7 | Success | 7 | Do not hide the original error. |
| 0 | Failure | 1 | Work succeeded, but the overall lifecycle contract failed. |
| 7 | Failure | 7 | Preserve the primary failure and separately diagnose cleanup failure. |
| 143 | Success or failure | 143 | Preserve the cancellation result; report any failed cleanup separately. |

Here 1 is a chosen generic operational-failure code, 2 denotes invalid usage, 7 is a synthetic work failure. These are script-specific, not universal Linux status definitions. A caller should check diagnostics and retained resources as well as the status. If a task has no cleanup requirement, its policy may differ, but it must be documented.

### 8.2 The safe sequence

1. Initialize resource variables to empty **before** installing a handler that reads them. With `set -u`, an uninitialized variable can cause a second failure in cleanup.
2. Define the handler. At exit, pass the original `$?` immediately. Do not print a message first and then attempt to recover the old status.
3. Install EXIT before acquisition. Register signal-specific exit handlers for the chosen cancellation policy.
4. Acquire using an explicit authorized parent and check status. Record the returned path, not a guessed name.
5. Release only resources known to belong to this run. Quote arguments and use end-of-options markers where supported. Do not accept a deletion target supplied directly by a user argument.
6. Disable the EXIT action when finalizing inside the handler, avoiding accidental repeated exit processing. Handle cleanup failures explicitly rather than trusting `set -e`.
7. Exit with the chosen final status. Use a fixed-format diagnostic on stderr; redact actual local paths before sharing evidence.

If release can be called more than once, it should treat a known resource already absent as released, without treating arbitrary absence as proof of ownership. This property is called *idempotence* with respect to the release operation's postcondition. `rm -f -- "$owned_file"` on a known file is a useful primitive: it tolerates a missing operand path, not permission failures or all other errors. `rmdir` normally fails when a path is missing, so explicitly distinguish absence, a real directory, and an unexpected type. Never use `rm -rf` as a fallback for a failed empty-directory removal. Unexpected contents are a reason to stop.

### 8.3 Roadmap example: one scratch file

Create a script in the private lab. It accepts only the two synthetic outcome values `0` and `7`. The path is absolute, derived from the admitted current directory. No real datasets or external worker processes are used. The script is intended to be invoked from this lab root, not from arbitrary directories. The code uses explicit checks; it does not need `set -e`. It demonstrates the roadmap's single-file cleanup pattern with guarded initialization and validation.

```bash
cat > output/cleanup.sh <<'END'
#!/usr/bin/env bash
umask 077
if [[ $# -ne 1 ]]; then
    printf 'usage: cleanup.sh 0|7\n' >&2
    exit 2
fi
case "$1" in
    0|7) result=$1 ;;
    *) printf 'invalid outcome\n' >&2; exit 2 ;;
esac
root=$(pwd -P) || exit 1
[[ -d output && ! -L output && -O output ]] || exit 1
tmp=''
cleanup() {
    local rc=$1
    trap - EXIT
    if [[ -n "$tmp" ]]; then
        if ! rm -f -- "$tmp"; then
            printf 'cleanup failed\n' >&2
            [[ $rc -ne 0 ]] || rc=1
        fi
    fi
    exit "$rc"
}
trap 'cleanup "$?"' EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
tmp=$(mktemp -- "$root/output/task.XXXXXXXX") || exit 1
printf 'fixture\n' > "$tmp" || exit 1
exit "$result"
END
bash -n output/cleanup.sh || exit 1
bash output/cleanup.sh 0
printf 'ok=%s\n' "$?"
bash output/cleanup.sh 7
printf 'fail=%s\n' "$?"
bash output/cleanup.sh invalid
printf 'usage=%s\n' "$?"
```

Expected stdout:

```text
ok=0
fail=7
usage=2
```

The invalid case emits `invalid outcome` on stderr. Check the filesystem independently:

```bash
(
    shopt -s nullglob
    remaining=(output/task.*)
    printf 'remaining scratch files=%s\n' "${#remaining[@]}"
    [ "${#remaining[@]}" -eq 0 ]
)
```

Expected count 0 and status 0. The glob here is inspection, never deletion. If it finds anything, stop and investigate. The single-file example assumes the unique path and its parent stay unchanged. An owned directory can still be replaced by another same-user process; the `-O` and `-L` checks are useful screening, not a race-proof boundary. No hostile writer is allowed in this lab.

## 9. Integrated practical: private run directory with explicit retention

### 9.1 Problem and contract

Build a small run-lifecycle simulator that copies known input into an owned scratch directory, then exercises different outcomes. The goal is to test cleanup, not to implement a production job runner. It has no permanent result and prints no success payload. The caller uses its final status and verifies the original inputs. The simulator reads only `input/sample.txt`, and accepts exactly one mode:

| Mode | Work outcome | Expected final status | Scratch directory afterward |
|---|---|---:|---|
| `ok` | Copy succeeds | 0 | Absent |
| `fail` | Deliberate work failure | 7 | Absent |
| `int` | Controlled child self-interrupt | 130 | Absent |
| `term` | Controlled child self-termination request | 143 | Absent |
| `hup` | Controlled child self-hangup | 129 | Absent |
| `already-removed` | Owned resource released once before EXIT | 0 | Absent |
| `cleanup-fail` | Work succeeds; deliberate extra synthetic file prevents directory release | 1 | Retained, only the extra file remains |
| `both-fail` | Work and release fail | 7 | Retained, only the extra file remains |
| Invalid/missing/excess arguments | Usage error, before acquisition | 2 | No new scratch directory |

The last two valid modes intentionally retain a resource so you can learn how to inspect and reconcile it. Do not replace the extra marker with a valuable file. The example never deletes that marker automatically. A caller-provided mode cannot specify an arbitrary filename. The lab script has no background jobs; cancellation is sent exclusively to its own foreground Bash process. HUP is tested the same way as INT and TERM; actual remote disconnections are deferred to the networking module.

### 9.2 Components and control flow

```text
main: check one mode + admitted input/output directories
  |
  +-- initialize work='' and define release_workspace / cleanup
  +-- register EXIT, INT, TERM, HUP
  +-- acquire new output/run.XXXXXXXX directory
  +-- copy known synthetic input to part.txt
  +-- perform selected finite scenario
  +-- exit with primary status
           |
           +-- cleanup: release_workspace
                remove only part.txt, then rmdir
                if unexpected contents remain, keep directory
           +-- select final status; diagnostics on stderr
```

Use absolute recorded paths so a later change of working directory cannot silently change the deletion target. `release_workspace` checks the recorded directory, refuses a symbolic-link replacement, releases the known `part.txt`, and removes the directory only if it is empty. It treats a previously removed owned directory as success. If release fails, it leaves the remaining resource for inspection. This is a single-user teaching contract, not a general-purpose deletion API.

### 9.3 Implementation

```bash
cat > output/workspace-run.sh <<'END'
#!/usr/bin/env bash
# Run only inside the admitted single-user lab, using foreground Bash.
umask 077
if [[ $# -ne 1 ]]; then
    printf 'usage: workspace-run.sh MODE\n' >&2
    exit 2
fi
mode=$1
case "$mode" in
    ok|fail|int|term|hup|already-removed|cleanup-fail|both-fail) ;;
    *) printf 'invalid mode\n' >&2; exit 2 ;;
esac
root=$(pwd -P) || exit 1
if [[ ! -d output || -L output || ! -O output ||
      ! -d input || -L input || ! -f input/sample.txt ||
      -L input/sample.txt || ! -r input/sample.txt ]]; then
    printf 'invalid lab fixture\n' >&2
    exit 1
fi
work=''
release_workspace() {
    # Empty means no recorded acquisition. Absent means already released.
    [[ -n "$work" ]] || return 0
    if [[ -L "$work" ]]; then
        printf 'refuse replaced workspace link\n' >&2
        return 1
    fi
    [[ -e "$work" ]] || return 0
    if [[ ! -d "$work" || ! -O "$work" ]]; then
        printf 'refuse unexpected workspace type or owner\n' >&2
        return 1
    fi
    # No recursive or wildcard deletion. Only our named scratch file.
    rm -f -- "$work/part.txt" || return 1
    rmdir -- "$work" || return 1
    return 0
}
cleanup() {
    local primary=$1
    local final=$primary
    trap - EXIT
    if release_workspace; then
        :
    else
        printf 'cleanup failed; retained workspace: %s\n' "$work" >&2
        if [[ $primary -eq 0 ]]; then final=1; fi
    fi
    exit "$final"
}
trap 'cleanup "$?"' EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
trap 'exit 129' HUP
work=$(mktemp -d -- "$root/output/run.XXXXXXXX") || exit 1
# Fixed, known path inside the freshly created directory.
if cp -- "$root/input/sample.txt" "$work/part.txt"; then
    :
else
    printf 'copy failed\n' >&2
    exit 1
fi
case "$mode" in
    ok) exit 0 ;;
    fail) printf 'simulated work failure\n' >&2; exit 7 ;;
    already-removed) release_workspace || exit 1; exit 0 ;;
    cleanup-fail|both-fail)
        printf 'retain for inspection\n' > "$work/keep.txt" || exit 1
        if [[ $mode == both-fail ]]; then
            printf 'simulated work failure\n' >&2
            exit 7
        fi
        exit 0 ;;
    int) kill -s INT "$BASHPID" || exit 1 ;;
    term) kill -s TERM "$BASHPID" || exit 1 ;;
    hup) kill -s HUP "$BASHPID" || exit 1 ;;
esac
# A signal handler that did not exit is an unexpected result.
printf 'expected self-signal handler did not exit\n' >&2
exit 1
END
bash -n output/workspace-run.sh || exit 1
```

A cleanup function is best treated like any other function: define its inputs, postcondition, error reporting and side effects. Here it uses `work` as shared script state intentionally, so the acquired path is available when the trap runs. It does not expose `release_workspace` as a general external interface. `local primary=$1` receives the already captured status; `local final=$primary` stores the policy result. The EXIT trap disables itself and exits once. `release_workspace` explicitly checks each release command even when used in an `if`, so it does not depend on the unreliable assumption that `errexit` catches everything. If `rm` fails, we do not proceed to remove the directory. A successful `rmdir` establishes emptiness at that point; it does not prove no other resource exists elsewhere.

`keep.txt` is an intentionally retained synthetic marker, not a file the cleanup handler promises to release. Its presence makes `rmdir` fail. In a real system this might indicate an unexpected artifact, another worker, or a failed migration; do not blindly remove it. If repeated signals interrupt cleanup, the script still may leave resources or terminate with a different outcome. This example intentionally does not suppress further INT/TERM/HUP during cleanup, so cancellation remains possible. Stronger shutdown protocols are outside this bounded contract. A trap cannot guarantee an atomic acquire/release transaction.

### 9.4 Success, failure and interruption tests

Run the following in the same admitted lab shell. Verify the output and inspect the directory afterward. The loop iterates only six fixed modes; it launches each script in the foreground, never sends signals to another process, and does not retry automatically.

```bash
for mode in ok fail int term hup already-removed; do
    if bash output/workspace-run.sh "$mode"; then
        rc=0
    else
        rc=$?
    fi
    printf '%s=%s\n' "$mode" "$rc"
done
(
    shopt -s nullglob
    remaining=(output/run.*)
    printf 'remaining run directories=%s\n' "${#remaining[@]}"
    [[ ${#remaining[@]} -eq 0 ]]
)
```

Expected stdout on the admitted signal-compatible environment:

```text
ok=0
fail=7
int=130
term=143
hup=129
already-removed=0
remaining run directories=0
```

The `fail` case reports `simulated work failure` on stderr. The interruption cases exit by the selected trap policy. If an expected interruption is not supported (for example, a signal is inherited as ignored), stop, record the discrepancy, and use an approved foreground shell or paper trace. Do not change global signal settings to force a pass. A zero count must be interpreted alongside the six statuses. If there is any residue, inspect it rather than continuing with the next controlled obstruction test.

### 9.5 Demonstrate cleanup failure and safely reconcile retained files

Start only if the previous inspection confirmed no `output/run.*` entries. Each iteration creates exactly one new private run directory, intentionally leaves `keep.txt`, checks its contents, and manually releases only that identified directory. This is a guided recovery recipe, not a production garbage collector. Before execution, confirm that the lab is still private, the current physical directory equals `$lab`, and the only writer is you. If any check fails, the subshell exits; stop the lab rather than proceeding.

```bash
(
    shopt -s nullglob
    [[ $(pwd -P) == "$lab" ]] || exit 1
    for mode in cleanup-fail both-fail; do
        before=(output/run.*)
        [[ ${#before[@]} -eq 0 ]] || exit 1
        if bash output/workspace-run.sh "$mode"; then
            rc=0
        else
            rc=$?
        fi
        printf '%s=%s\n' "$mode" "$rc"
        if [[ $mode == cleanup-fail ]]; then
            [[ $rc -eq 1 ]] || exit 1
        else
            [[ $rc -eq 7 ]] || exit 1
        fi
        retained=(output/run.*)
        [[ ${#retained[@]} -eq 1 ]] || exit 1
        owned=${retained[0]}
        [[ -d "$owned" && ! -L "$owned" && -O "$owned" ]] || exit 1
        [[ ! -e "$owned/part.txt" && ! -L "$owned/part.txt" ]] || exit 1
        [[ -f "$owned/keep.txt" && ! -L "$owned/keep.txt" ]] || exit 1
        printf 'retained marker: '
        cat -- "$owned/keep.txt" || exit 1
        [[ $(cat -- "$owned/keep.txt") == 'retain for inspection' ]] || exit 1
        rm -- "$owned/keep.txt" || exit 1
        rmdir -- "$owned" || exit 1
        [[ ! -e "$owned" && ! -L "$owned" ]] || exit 1
        printf 'reconciled=%s\n' "$mode"
    done
)
```

Expected stdout:

```text
cleanup-fail=1
retained marker: retain for inspection
reconciled=cleanup-fail
both-fail=7
retained marker: retain for inspection
reconciled=both-fail
```

Expected stderr includes a nonempty-directory diagnostic and a retained-workspace diagnostic in both runs, plus a work-failure diagnostic in `both-fail`. Exact wording and generated paths vary. The retained path was not guessed: the private lab was empty of run directories before each synchronous invocation, exactly one appeared, its type and owner were checked, and the fixed synthetic marker was inspected. We did not expand the glob into a deletion command. If there were any additional files, `rmdir` would still refuse to remove the directory. Do not generalize this technique to shared directories, stale resources from unknown runs or hostile concurrent changes. If there is uncertainty, preserve the directory and escalate to the lab owner.

### 9.6 Invalid input and missing prerequisite

```bash
bash output/workspace-run.sh unknown
printf 'unknown=%s\n' "$?"
bash output/workspace-run.sh
printf 'missing=%s\n' "$?"
bash output/workspace-run.sh ok extra
printf 'extra=%s\n' "$?"
(
    cd -- input || exit 1
    bash ../output/workspace-run.sh ok
)
printf 'wrong directory=%s\n' "$?"
```

Expected stdout:

```text
unknown=2
missing=2
extra=2
wrong directory=1
```

Invalid mode and usage diagnostics go to stderr; the wrong-directory case reports `invalid lab fixture`. No scratch directory should be created. A usage error must not cause mutation merely because cleanup is registered: this program validates before resource acquisition. In real programs validation may itself acquire resources; move cleanup registration early enough for the first acquisition.

### 9.7 Verify original state

```bash
cmp -- input/sample.txt output/expected-input.txt || exit 1
cmp -- output/sentinel.txt output/expected-sentinel.txt || exit 1
(
    shopt -s nullglob
    remaining=(output/task.* output/run.*)
    printf 'remaining owned scratch resources=%s\n' "${#remaining[@]}"
    [[ ${#remaining[@]} -eq 0 ]]
) || exit 1
printf 'original fixtures preserved\n'
```

Expected stdout:

```text
remaining owned scratch resources=0
original fixtures preserved
```

`cmp` returns success only for byte-identical inputs in this example. The sentinel is deliberately outside the owned scratch directory; its survival checks that cleanup did not use a broad wildcard. These comparisons and the inspection complement the exit-status observations. They do not establish absence of changes outside the admitted lab, and they do not prove security under concurrent or adversarial modification.

## 10. Reason about failure windows and safe recovery

The integrated CLI intentionally makes acquisition simple and synchronous. It does not guarantee recovery from every failure. A resource may be left behind even if the handler is technically correct.

| Failure window | Possible outcome | Recovery judgment |
|---|---|---|
| Before acquisition | Nothing created | Report validation or acquisition failure. |
| During creation or before path is recorded | Resource created but unknown to handler | Preserve parent and investigate; do not infer ownership solely from a prefix. |
| After creation, work fails | Handler releases known resource | Verify status and absence. |
| During cleanup | Some resources released, others remain | Preserve primary failure when possible; record remaining artifacts. |
| Host failure / forced termination | No handler may run | Reconcile on the next authorized startup or with the owner. |
| Successful process replacement by `exec` | Original shell gone | Release before replacement or explicitly transfer ownership. |
| Worker continues after parent exits | Child may still use data | Confirm worker completion before release; use proper supervision. |

A `SIGKILL` or power loss is not an opportunity for a last trap. Do not demonstrate either on a real machine. Work through a paper scenario: imagine the shell created `output/run.X` and the machine failed before it could run its handler. On restart, `output/run.X` appears, but there is no reliable manifest stating who created it. You should not immediately delete it. Consider whether it is the expected admitted directory, whether an owner still needs it, whether recovery evidence is required, and whether you have independent proof that no live run uses it. A filename prefix or old modification time alone is not proof of ownership or inactivity. PIDs can be reused, clocks can change, and a deleted directory entry does not prove a worker stopped.

### 10.1 Practical stale-resource reconciliation checklist

1. Stop automatic retry or deletion affecting the questionable resource. Keep the original data intact.
2. Verify the environment, physical path and authorization. Separate the actual resource from symlinks, aliases, mount boundaries and paths belonging to another job.
3. Inspect only relevant metadata and known synthetic text. Identify run ID, owner, lifecycle evidence and intended retention. Do not publish secrets or full machine paths.
4. Establish whether the relevant work has completed; if unclear, ask the resource owner or operator. Do not kill an unknown process or assume age implies inactivity.
5. Decide whether to retain for diagnosis, recover a valid result using an approved workflow, or release individually identified scratch objects. For this lesson use exact named files and `rmdir` only. Retain unknown contents. Never use recursive deletion as an automatic response.
6. Verify the decision's result and update the evidence record. A subsequent retry creates a new unique workspace rather than reusing an unverified old one.

For production, a job record, per-run ownership manifest, retention policy, durable transaction protocol and external reconciliation process can make this systematic. Their design belongs to later platform and systems modules. A trap cannot substitute for those mechanisms.

### 10.2 Scope and security considerations

- Do not use an arbitrary `$TMPDIR`, user-supplied deletion path, predictable filename or untrusted executable search path. Explicit parent selection and correct quoting are necessary, not sufficient.
- A private directory restricts access by other users under normal permissions, but the owner and privileged processes can still modify it. Same-user concurrency and filesystem replacement races require stronger techniques than these shell checks.
- Avoid storing credentials in temporary text files, process arguments, diagnostics or trace output. Removing a file does not guarantee secure erasure from SSDs, backups, snapshots or open file descriptors.
- Never make cleanup unconditional `rm -rf "$some_path"`. Empty or incorrect path variables, unexpected symbolic links, mount changes and accidental globs have serious consequences. The lesson intentionally uses no recursive removal, even for failed tests.
- Avoid relying on `set -e`, `ERR`, `trap` or `mktemp` as security boundaries. Explicit validation, least privilege, trusted code and independently verified postconditions remain essential.
- Do not use broad signal targets. The self-signal examples are confined to a foreground Bash child with no persistent workers; do not adapt them to process groups or production services.
- Do not change system `/tmp` settings, retention jobs, ACLs, mount flags or root-owned resources. If a policy or permission problem blocks your lab, use a different admitted environment or stop.

## 11. Troubleshooting and common mistakes

| Symptom | Likely reason | Safe diagnostic and response |
|---|---|---|
| Trap prints stale value | Expansion occurred during registration | Inspect `trap -p EXIT` in the disposable shell; use fixed function or single-quoted action. |
| Exit status unexpectedly becomes 0 | Handler captures `$?` after logging or `exit 0` overwrites it | Pass `$?` immediately to cleanup; compare work and cleanup results. |
| Trap never runs | Handler overwritten, removed, shell replaced, signal ignored or abrupt death | Inspect trap definitions, execution context and event; do not send more signals blindly. |
| INT handler prints but work continues | Handler does not explicitly request termination | Define an exit/cancellation policy; use child-shell self-signal tests. |
| TERM handler appears delayed | Bash waiting for foreground command | Review process relationship and duration; do not assume the trap has finished. |
| `mktemp` fails | Invalid template, missing parent, permission or resource issue | Read diagnostics, inspect admitted parent, do not fall back to a fixed filename. |
| A file remains after cleanup | Acquisition window, failed command or interrupted cleanup | Inspect exact owned path and remaining contents; report rather than force deletion. |
| `rmdir` reports not empty | Unexpected child, possibly intentional marker | Inspect, preserve unknown children, reconcile only authorized named artifacts. |
| `rm -f` succeeds but work failed | Release succeeded independently of work | Preserve the primary status; success of cleanup cannot turn failed work into successful work. |
| Parent trap unexpectedly changed | Code was sourced instead of executed | Use child Bash; stop and recover the dedicated lab shell if altered. |
| Temporary path points somewhere unexpected | Parent/cwd/configuration is wrong | Stop before writing; re-admit the environment and check the physical location. |
| Unset variable error during cleanup | Handler reads resource variable that was never initialized | Initialize to empty before registering; use explicit resource-state checks. |

Read `help trap`, `help kill`, `help wait`, `man 1 bash`, `man 1 mktemp`, `man 1 rm` and `man 1 rmdir` where available. Check the installed version, not merely a copied web snippet. If local manuals are unavailable, use trusted documentation for that implementation. Advanced debugging and ShellCheck are the next scheduled lesson; do not trace real credentials or install tools solely to complete this exercise.

## 12. Compatibility and engineering trade-offs

| Environment or design | What changes | Practical decision |
|---|---|---|
| Bash on native Linux / Linux VM | Actual filesystem policy and signal environment may differ | Use normal-user private home and local version checks. |
| Bash on WSL 2 | Linux shell semantics, but Windows drives and shutdown behavior differ | Use Linux filesystem, avoid host mounts, do not test host shutdown. |
| Container / CI | No controlling terminal may exist, inherited signal settings can differ, entrypoint supervision matters | Noninteractive tests can still run; verify self-signal assumptions, do not test container stop in this module. |
| POSIX shell | Basic `trap`, `EXIT`/`0`, functions and case patterns are common; Bash `[[ ]]`, `local` and `$BASHPID` are not portable baseline | Use Bash for these examples. Test actual target shell before portability claims. |
| BSD/BusyBox utilities | `mktemp` flags, `stat` formats and other options may differ | Read local documentation; do not assume GNU syntax. |
| One temp file | Simple acquisition and release; few components | Good for one bounded scratch object. |
| Private temp directory | Group ownership and fixed children, additional cleanup and storage accounting | Good for a run with several scratch outputs. |
| Fail closed on unexpected artifacts | May retain extra disk usage and require operator review | Prefer safe retention and explicit failure over destructive guesses. |
| Automatic cleanup | Fewer ordinary leaks but not a durable guarantee | Pair with documented recovery and monitoring as the system grows. |

A short portable concept can be exercised separately from the Bash-specific scripts. Here `sh` is the installed shell. It does not signal another process or create resources.

```bash
sh -c 'trap '\''printf "portable exit action\n"'\'' 0; exit 7'
printf 'portable status=%s\n' "$?"
```

Expected:

```text
portable exit action
portable status=7
```

This verifies the concept for the installed `sh` only; it is not a claim of universal POSIX conformance. `mktemp` is a utility with implementation-specific interfaces, so portability requires utility validation in addition to shell syntax. See lesson 42 later for language selection and portability.

## 13. Engineering applications

In software engineering, build and test scripts often need a disposable staging directory. Use an owned directory per run, separate actual release artifacts, and retain failed-test evidence according to policy rather than deleting everything. A successful build followed by failed cleanup may need a nonzero status or a warning depending on the interface contract; decide deliberately.

In data engineering, a temporary extraction or transformed sample may be incomplete if a read fails. Resource cleanup should not publish partial data. Separate scratch from the published result; validate the upstream and downstream status before handing a result to another component. A local Bash handler cannot roll back a remote database transaction.

In ML engineering and MLOps, experiment launchers may create short-lived configuration copies and local scratch data. A model checkpoint may be valuable and should not automatically be deleted when an experiment is interrupted. Durable checkpoints and job resumption require a separate contract; use unique run IDs and avoid storing actual API credentials in scratch files.

In DevOps and SRE, local CLI wrappers and CI steps need repeatable cleanup, diagnostics and status propagation. Cancellation in a scheduler or container may have a grace period; a shell trap alone does not ensure all descendants stop before a platform deadline. Operators need explicit completion evidence and a reconciliation plan for leaked artifacts.

In backend, GenAI, agentic and AI infrastructure engineering, temporary directories may hold request-local staging or bounded test results. Uncontrolled residue can increase disk cost or expose sensitive content. Real multi-tenant systems require strong isolation, quota/retention policies and lifecycle ownership outside this lesson; do not treat a shell script with `mktemp` as a multi-tenant security design.

## 14. Independent practical tasks (do not read a solution before attempting)

Complete the following in a **separate fresh admitted lab** with synthetic files, using the setup principles above. No complete solutions are provided. Retain only sanitized evidence. Never use the cleanup list for the guided lab against your independently created workspace.

### Task A — One-file cleanup contract

Create a small script that accepts exactly one permitted action: `success` or `failure`. It must acquire one temporary file under a private output directory, write a harmless marker, and clean up on ordinary exit. Define a specific nonzero failure code. Install cleanup early and preserve the primary status. Invalid input must not create a resource. Verify exact status, stdout/stderr, scratch absence, and a sentinel outside scratch.

Acceptance: all three outcomes (success, failure, invalid usage) match your documented contract; no unnecessary files are created and the sentinel remains byte-identical. Hint: record the acquired absolute path and pass `$?` to the EXIT handler before any other command changes it.

### Task B — Idempotent directory release

Extend your own implementation to acquire one directory containing two fixed synthetic child files. Develop a release function that returns success on a second call when the directory is already absent. In a separate controlled test, intentionally add a third marker that your cleanup does not own. The first release should leave the directory because it is not empty, report failure, and preserve evidence. Manually reconcile the exact marker only after confirming ownership. Repeat the test with an independent work failure and explain the selected final status.

Acceptance: normal release and repeated release behave as documented; unexpected content is not removed automatically; both failure types are observable. Hint: use individual named deletion and empty-directory removal, not recursive deletion. Do not use user-supplied paths for removal.

### Task C — Cancellation and acquisition failure

Use a fresh foreground child Bash script, not a sourced script or background job. Create a temporary file and test an INT or TERM self-signal after the resource path is recorded. Verify the final status and absence of scratch. Separately design a controlled invalid-parent test for `mktemp` that cannot create anything outside your private lab. If a signal was ignored on shell entry, record the live signal test as pending rather than changing global settings.

Acceptance: interruption contract demonstrated or explicitly pending for the unavailable capability; acquisition failure reports a nonzero status and does not guess a fallback path. Draw the acquire-to-record race and explain why a later reconciliation policy remains necessary.

### Task D — Recovery paper exercise

Imagine two prior run directories in an admitted private parent after a simulated host failure. One has a reliable ownership record and a completed-job record; the other is unfamiliar. No actual host failure is performed. Write a decision table for retention, investigation and release. Explain what evidence is needed to avoid deleting a still-active worker's files. Explain why age and a prefix alone are insufficient.

Acceptance: distinguish releasable known scratch from unresolved ownership; include operator escalation, verification and preservation of evidence. Do not write an automated stale-file removal script.

## 15. Knowledge checks and mastery gate

Attempt these before revisiting the explanations:

1. Is `EXIT` an operating-system signal? What happens when `trap - EXIT` executes?
2. A signal trap prints a message but does not exit. Can the script continue? Why?
3. Why might a TERM trap be delayed while an external foreground command runs? What is different about `wait`?
4. Why is `mktemp -u` insufficient to acquire a secure temporary resource?
5. What is the difference between `umask 077` and changing permissions of a preexisting directory?
6. What status should a handler preserve if work exits 7 and cleanup also fails under our contract? Where should the secondary diagnostic go?
7. Why is `rm -f` on a verified owned file not the same as recursive cleanup of an arbitrary directory?
8. Why can repeated release be safe while repeated acquisition creates distinct resources?
9. Explain how an inherited ignored INT affects a noninteractive Bash script. Why should these self-signal tests be foreground children?
10. If a script has an EXIT trap, can a forced termination or power loss still leave scratch files? Explain the acquisition window as well.
11. Why is deleting a scratch file not equivalent to securely erasing its bytes or rolling back a database write?
12. A directory is nonempty after cleanup. What evidence is required before removing any remaining item?

**Evidence template (fill in actual observations):**

| Case | Predicted primary/final status | Observed status | Expected/observed resource state | Diagnostic / verification |
|---|---|---|---|---|
| Normal completion | 0 / 0 | Record | Scratch absent | Compare sentinel |
| Deliberate failure | 7 / 7 | Record | Scratch absent | Work error visible |
| Controlled interruption | 143 / 143 (TERM example) | Record or pending | Scratch absent | Handler contract |
| Cleanup failure | 0 / 1 | Record | Marker retained | Cleanup error |
| Combined failure | 7 / 7 | Record | Marker retained | Both errors |
| Acquisition failure | Nonzero | Record | No known acquired scratch | Inspect parent |
| Repeat release | 0 / 0 | Record | Absent | No unintended changes |

Label actual results as observed in your learner lab, expected results as documented/illustrative, and paper scenarios as simulated. Do not share actual usernames, home paths, generated scratch paths, complete environment or sensitive logs. Distinguish author-provided examples from independently implemented work. Record your shell and utility versions, test mode, status, fixture comparison, remaining limitation and cleanup result.

Before progressing, demonstrate that you can explain the trap lifecycle, create and release a unique private scratch resource, preserve primary status even if cleanup fails, validate an interruption contract in a supported lab, recover a controlled retained artifact and identify limitations. Complete at least the independent one-file and directory tasks and the recovery reasoning exercise. A live test that cannot be performed is pending; guided example execution is not independent mastery. These lesson-level checks operationalize the roadmap and are not a new numerical module pass threshold.

## 16. Guided lab cleanup and downstream integration

Return to the original guided lab shell. Verify the saved `lab` path and current physical location manually. The following cleanup list applies only if you ran the entire guided sequence, with no extra files and no remaining run/scratch resources. If any step was skipped, inspect and remove only the explicitly known existing files; do not widen the deletion list. The two scripts are your own synthetic examples; retain sanitized copies elsewhere if needed before removal.

```bash
if [[ -n ${lab-} && $(pwd -P) == "$lab" ]]; then
    rm -- input/sample.txt output/sentinel.txt output/expected-input.txt \
        output/expected-sentinel.txt output/cleanup.sh output/workspace-run.sh &&
    rmdir -- input output && cd -- "$HOME" && rmdir -- "$lab"
else
    printf 'stop: unexpected workspace\n' >&2
    false
fi
```

Expected: status 0, the named files and private lab directory absent. If `rmdir` refuses, inspect the remaining entries and retain anything unresolved. Never replace this with a recursive deletion. After successful cleanup, verify the saved lab path no longer exists, unset `lab`, and leave only the dedicated child shell with `exit`. No privileged actions or production changes were made by the learner examples.

This lesson feeds [Lab 07 — ShellCheck, debugging and cleanup](../Labs/07-shellcheck-debugging-and-cleanup-lab.md), [Project 03 — reliable command-line job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) and the [module mastery assessment](../mastery-assessment.md). Use the same ownership, failure, safety and evidence principles there. The next scheduled lesson is [40 — Bash debugging, syntax checks, tracing and ShellCheck](40-bash-debugging-bash-n-bash-x-and-shellcheck.md). It builds on explicit failure contracts and cleanup functions; do not advance until you understand the current lesson's resource-lifecycle boundaries.
