# Project 03 — Reliable Command-Line Job Runner with Logs and Exit Codes

**Discipline:** Computer Fundamentals · **Stage:** Linux Fundamentals · **Module:** Linux Fundamentals and Command Line  
**Directory:** `Projects/` · **Project:** P03 · **Version:** 1.0 reviewed candidate  
**Level:** foundational to intermediate engineering integration. **Estimated active work:** planning 50–80 minutes; guided components 100–150; independent implementation and tests 180–270; review 40–70. Total 370–570 minutes (6 h 10 m–9 h 30 m), excluding prerequisite remediation and tool provisioning.

This is a project specification and practical workbook. Build your own `runner.sh`; no integrated solution or completed learner test suite is supplied. All examples of output are **expected** or illustrative until you observe them. A successful guided component is not proof that your integrated runner works.

## 1. Problem, engineering context and learning objectives

Imagine launching a small local preprocessing step for an ML experiment. The tool prints a result, issues a diagnostic and terminates. A colleague later sees the result but cannot tell whether the process succeeded, whether it failed after writing partial output, or whether the logging wrapper itself failed. Overwriting yesterday's log makes diagnosis harder. Running the same job again without a new identity destroys the ability to compare attempts. A shell wrapper should solve these problems at the orchestration boundary, not hide them.

Build a local Bash runner that accepts only a known, finite synthetic job, reserves a unique run directory, records independent stdout and stderr streams, saves actual job status and UTC start/end times, verifies the artifacts, releases owned scratch files and returns a truthful completion status. The caller must be able to tell the difference between a deliberately failing job that the runner recorded successfully and a failed runner that cannot establish reliable evidence. No real datasets, credentials, network calls, remote jobs, arbitrary executable names, detached work, GPUs or service installation are required.

The core distinction is between a **job outcome** (what the called workload returned) and a **runner outcome** (whether the orchestration, logging and cleanup contract was fulfilled). A nonzero job outcome can coexist with successful recording. Conversely, a successful job can coexist with failed recording. Neither a log line nor a zero exit code alone proves data integrity. This pattern later applies to test runners, data validation wrappers, experiment tracking and deployment scripts, but does not make this project a production scheduler.

After completing the project independently, you should be able to:

- Design a precise CLI and reject unknown requests before allocating resources.
- Explain process exit status, descriptors and shell conditional evaluation, preserving exact argument boundaries and avoiding reinterpretation of input.
- Execute an allowlisted function with finite input, separate captured streams, and immediately preserve its original status.
- Explain why the process status of a pipeline may differ from a component's status; if you use a pipeline, collect both aggregate and component statuses immediately.
- Allocate collision-resistant run directories and temporary files under a verified private parent; distinguish acquisition from merely choosing a name.
- Use explicit failure checks, checked timestamp capture and a clear status-record schema.
- Distinguish expected workload failure, operational failure and incomplete evidence; design a safe publication boundary and cleanup policy.
- Verify output bytes, records, permissions, run identity and original evidence; reproduce on a fresh fixture and defend the design independently.

## 2. Prerequisites and ownership

Complete the owning theory and Labs 03–07. Reuse the safe parent/layout concepts of [P01 — Workspace bootstrap](01-reproducible-engineering-workspace-bootstrap.md) and the verification patterns from [P02 — Dataset organizer](02-interactive-dataset-file-organizer-with-safe-bash.md). These preceding projects are recommended preparation in the scheduled sequence; they do not change the roadmap's explicit P03 theory and lab dependencies. If prior practical evidence is unavailable, practice the components but mark project readiness pending. The runner does not need the organizer's dataset copies. Do not combine their CLI contracts.

| Owning lesson | Application in P03 |
|---|---|
| [16 — stdin stdout stderr and file descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | separate fd 0, 1, 2 and process status |
| [17 — redirection append here documents and here strings](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | checked redirections and safe file creation |
| [18 — pipes tee and command composition](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | pipeline status and stream duplication |
| [19 — exit status and command chaining and or semicolon](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | immediate status capture and short-circuiting |
| [20 — shell variables export env printenv and unset](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | export only synthetic configuration |
| [21 — path home shell and locale configuration](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | trusted PATH, HOME and locale |
| [22 — bash startup files profile bashrc and login shells](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | suppress ambient startup files |
| [23 — history reverse search tab completion and aliases](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | avoid secret-bearing history and aliases |
| [24 — command substitution and arithmetic expansion](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | checked command substitution |
| [25 — jobs bg fg nohup disown and terminal sessions](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | owned jobs and completion status |
| [26 — screen and tmux session management](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) | session continuity limitations |
| [27 — date cal timezones and timestamps](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) | UTC timestamps; wall time is not monotonic |
| [28 — printf echo read and terminal input](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | fixed printf formats and bounded input |
| [29 — clear reset stty and terminal recovery](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) | terminal recovery without unrelated changes |
| [30 — bash scripts shebang execution and arguments](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | interpreter and script invocation |
| [31 — bash parameters positional arguments and shift](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | exact positional arguments |
| [32 — bash test brackets comparisons and exit codes](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | file and string predicates |
| [33 — bash if elif else and case](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | fixed mode dispatch |
| [34 — bash for while until and loop control](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | bounded loops and finite workload |
| [35 — bash functions local variables and return status](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | small functions and return contracts |
| [36 — bash indexed and associative arrays](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | argument vectors and component statuses |
| [37 — bash getopts and script help](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | help and strict option parsing |
| [38 — bash set options pipefail and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | explicit failure propagation |
| [39 — bash trap cleanup and temporary files](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | EXIT cleanup and owned resources |
| [40 — bash debugging bash n bash x and shellcheck](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | syntax, trace and static analysis |
| [41 — safe shell scripting quoting untrusted input and no eval](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | no eval; fixed allowlist |
| [42 — portable posix shell vs bash and when to use python](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | Bash/GNU portability decision |

| Owning lab | Application in P03 |
|---|---|
| [L03 — stream redirection and exit status experiments](../Labs/03-stream-redirection-and-exit-status-experiments.md) | Stream and failure matrix |
| [L04 — environment path and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md) | Clean environments and PATH recovery |
| [L05 — persistent terminal session and background job lab](../Labs/05-persistent-terminal-session-and-background-job-lab.md) | Bounded job and terminal/session reasoning |
| [L06 — bash arguments conditions loops and functions lab](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | Validated CLI and independent test contract |
| [L07 — shellcheck debugging and cleanup lab](../Labs/07-shellcheck-debugging-and-cleanup-lab.md) | Trace, status preservation and temporary-resource recovery |

Use [Labs README](../Labs/README.md) for common evidence and admission rules. Consult the scheduled [Projects README](README.md) and [common project acceptance criteria](project-acceptance-criteria.md) when generated. Supporting refreshers: [temporary files](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [path metadata](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md), [command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), [editor](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md). Earlier files and later support files must exist in your completed curriculum to follow those links.

Entry check (answer before building): why does `if ! job; then rc=$?; fi` not capture the original failure? Why is `job >out 2>err` different from `job 2>&1 >out`? Why does a shell variable assigned in a command substitution not propagate back? What is the difference between an EXIT event and SIGKILL? What does a zero `wait` status mean compared with the status returned when launching `&`? Why can a valid status record coexist with an untrusted output file? Explain the conditions under which a clock can move backwards. If you cannot explain these independently, revisit the corresponding theory, then rerun the relevant lab.

## 3. Environment, constraints and admission

### 3.1 Target environment

Use a normal-user Ubuntu VM or WSL Linux filesystem (not Windows-mounted or shared directories), or another authorized Linux environment with Bash 5.x and GNU userland. Record the actual distribution, Bash version, `date`, `mktemp`, `stat`, `mv`, `cmp` and ShellCheck versions when available. The required implementation uses Bash; do not invoke it with `sh`. Use an approved editor. No installations are required for the guided components. If ShellCheck is absent, complete other work, record the gap and arrange approved access before claiming mastery. Do not fetch or execute an unknown installation script.

The runner is a trusted local script in a **private, stable, single-user** workspace; its filesystem checks are not a race-free security boundary. No privileged execution, arbitrary caller-supplied program, untrusted environment, hostile concurrent writer, shared filesystem, hostile ACL, binary input protocol or real customer data is permitted. Do not set the host clock, inspect unrelated process tables, edit real startup files, source unknown scripts or export the full environment. A clean child shell reduces accidental interference; it is not a sandbox for hostile code.

### 3.2 Required tools and resource budget

| Tool | Purpose | Admission / limitation |
|---|---|---|
| Bash builtins `printf`, `test`, `case`, `trap`, `return`, `exit`, `type`, `read` | fixed command, statuses and control | Bash 5.x; use fixed formats and literal data |
| GNU `mktemp`, `mkdir`, `rmdir`, `rm`, `mv` | exclusive allocation, exact release, final publication | no name-only `mktemp -u`, recursive deletion, force replacement or adoption of existing paths |
| GNU `realpath`, `stat`, `id` | admit canonical parent, normal user and metadata | verify ownership, physical location, types and permissions |
| GNU `date` | UTC timestamp | fixed `-u` format, no clock setting |
| `cmp`, `sha256sum`, `cat`, `wc` | independent bytes, digest, count and bounded inspection | compare to separately authored expected artifacts |
| `timeout` (test harness), `sleep` (optional owned bounded job) | finite external test guard | not a production deadline controller; no infinite loop |
| `shellcheck` | static diagnostic review | actual analyzer output required for this mastery gate; no fabricated verdict |

At most one synthetic job per invocation. Its expected payload is 17 bytes (stdout) plus either 0 or 18 bytes (stderr). The record and event log each fit comfortably under 1 KiB; limit each event line to at most 100 ASCII characters. Keep at most 32 completed or failed run directories in a test workspace; stop and reconcile before creating more. This is a **harness policy**, not a hard storage quota or production enforcement. Do not loop until success or retry unknown failures. Tests should be bounded to 10 seconds per invocation in the ordinary admitted environment; timeout is an operational incident, not a job status to record as if it came from the workload. Stop on unexpected behavior. No need for cloud instances, remote shells, containers, system services or paid compute.

### 3.3 Clean shell and fixture policy

Start a dedicated trusted Bash child after checking that `/usr/bin/env` and `/bin/bash` are trusted executable paths on your system. The following **launcher is a manual instruction**, not a command to run automatically as part of the nine component blocks:

```text
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM:-dumb}" /bin/bash --noprofile --norc
```

Inside it, ensure HOME is an authorized private Linux home with no symlink components (physical canonical spelling), not `/`, not a host share; use only ASCII paths without newline. Verify its owner is your non-root UID and that no unrelated party has write access. The setup below additionally demands mode 700 for HOME; if your existing home does not meet this restrictive project admission condition, use an approved disposable private home instead. **Do not chmod your real home to make an exercise pass.** In the admitted child shell, run each complete fenced Bash block in order; stop on any guard failure. Keep the current directory and fixture variables in the same shell. Never paste the remaining blocks after a failed setup.

## 4. Functional and non-functional requirements

### 4.1 Exact CLI and dispatch contract

```text
bash runner.sh -h
bash runner.sh ok
bash runner.sh fail
```

Choose this small grammar rather than implementing arbitrary command forwarding. The only option is standalone `-h`. Exactly one of the above forms is accepted; reject no argument, empty mode, extra arguments, unknown flags, long flags, `--`, combined help, case variants, leading/trailing whitespace and shell-looking strings. A Bash `case` dispatch on exact values or a strict argument count plus `getopts` is acceptable; if using `getopts`, ensure it rejects grouped/repeated options and operands after help. Do not accept a user command, command string, executable path or shell fragment. Do not use `eval`, user-controlled `bash -c`, `source`, arithmetic interpretation of user input or unquoted command construction. Fixed functions receive zero arguments or a fixed reviewed argument vector; arrays and `"$@"` preserve boundaries when forwarding is necessary. A controlled literal metacharacter is data, not a request to execute it.

`-h` returns 0, prints help to stdout, empty stderr, no run allocation or workspace change. The help text names the two modes, exact accepted syntax, log location, stdin policy and status meanings. Parsing of invalid usage returns 2, emits `ERROR stage=usage job=not-run` to stderr and creates no run directory. Do not demand workspace admission for help. For valid modes require `RUNNER_WORKSPACE` set to the exact absolute canonical path of the admitted `workspace/` (below); the physical cwd must equal that path. Do not default to HOME, `/tmp`, or a discovered path. The runner must validate before acquisition, including when the caller supplies an existing regular file, symlink or dangling link in place of the required directory.

### 4.2 Fixed workload and stream contract

| Mode | Expected job stdout (one LF-terminated line) | Expected job stderr | Actual job status |
|---|---|---|---:|
| `ok` | `result=synthetic` | empty | 0 |
| `fail` | `result=synthetic` | `synthetic failure` plus LF | 7 |

Both modes deliberately emit identical normal output. This makes it impossible to determine job success from stdout alone. The job must check output writes: a failed `printf` is an unexpected operational failure, not the deliberate code 7. Use fixed messages, no user content or environment capture. The runner passes `/dev/null` as stdin so no accidental terminal read or caller-supplied input reaches the job; the job performs no reads. It is synchronous. The outer runner stdout contains exactly one line `RUN=<absolute run directory>` after successful acquisition and checked announcement, even if a later phase fails. It is a locator, **not** a success message. No run line on help/usage or pre-acquisition failure. Runner stderr is separate from job stderr: operational errors use `ERROR stage=<fixed-stage> job=<not-run|0|7|actual-decimal|unknown>` (fixed stage names); underlying tool diagnostics may follow. A faithfully recorded `fail` is not a runner error: job diagnostics are in `stderr.txt` and runner stderr should be empty. No claim of completion in runner stdout/stderr. A failing announcement is operational failure, and no job runs; if the output sink is closed, diagnostics are best-effort and retained run state is inspected from the admitted logs parent. No guarantee that a failure can be communicated when every sink fails.

The string `result=synthetic` has 16 characters plus LF; `synthetic failure` has 17 plus LF. These are exact byte counts in C locale. Job status must be captured immediately, not after a timestamp, echo, comparison, cleanup or negation. A shell redirection failure can occur **before the job function is called**. Do not blindly label a nonzero conditional status as a job return. To separate invocation failures, pre-open stdout/stderr descriptors and `/dev/null` using checked operations in an isolated child context, then run the function with those already-open descriptors; close only your acquired descriptors. Alternatively ensure checked stream creation and invocation plus an invocation sentinel set by the function and retained in the same shell, and classify any failure before that sentinel as runner failure. A file can exist without job execution. Test this distinction. The implementation must never record `job=7` because a log open failed.

### 4.3 Workspace and run identity

The project layout follows P01. Control artifacts are outside the workspace being exercised:

```text
<private-lab>/
├── control/                 # runner.sh, expected fixtures, test artifacts
├── outside/sentinel.txt     # protected sibling
└── workspace/
    ├── input/sentinel.txt   # protected synthetic content
    ├── output/              # remains empty
    ├── docs/                # not changed by runner
    └── logs/
        ├── run.ABC123xy/    # illustrative mktemp suffix, not a literal name
        │   ├── stdout.txt
        │   ├── stderr.txt
        │   ├── events.txt
        │   └── status.txt   # only after complete verification
        └── run.XYZ456ab/    # independent invocation
```

Each run root is acquired via `mktemp -d -- "$logs/run.XXXXXXXX"` in an admitted real, writable `logs/` directly under the workspace; verify its actual path, ownership, mode and parent before any further write. Set `umask 077` before allocation; required directories mode 700 and regular artifacts mode 600 in this no-extra-ACL environment. Reject any symlink component, unexpected ownership or nonprivate parent; do not follow links. Use an exact returned path and no random guesses. Never accept an externally chosen run name or reuse an existing root. `mktemp` creates the object, unlike a mere generated name. It returns nonzero on acquisition failure; if acquisition cannot be confirmed, do not remove arbitrary paths or run the job. Collision resistance is not a promise of globally unique IDs across machines or indefinitely. A run directory is deliberately retained, even after failure; only acquired scratch files are automatically released. No modification of previous runs, source sentinel, `output/`, `docs/` or sibling sentinel is permitted. Access time can change on reads; preservation comparisons exclude atime and directory timestamps for directories in which allocation is permitted. Compare content, mode, UID, device/inode, link count and relevant mtime of protected regular files.

### 4.4 Record schema, diagnostics and publication boundary

`events.txt` contains fixed records, in order: `start=<UTC>`, `end=<UTC>` after a job runs. For completed runs require exactly these two lines and no extra lines; for incomplete runs the file may be absent or partial, never evidence of completed recording by itself. `date -u +'%Y-%m-%dT%H:%M:%SZ'` produces UTC wall-clock text; obtain start before invocation and end immediately after collecting the job status. Check each command substitution's status and validate the format; no fabricated value on failure. Wall time may change or repeat. Do not calculate or promise monotonic elapsed time. The caller's observed end time is independent of the runner's timestamp. Record exact observed timestamps rather than copying an example.

The authoritative `status.txt` is a six-line ASCII LF-terminated record, in this exact order, with no extra lines:

```text
schema=1
mode=fail
start_utc=2026-01-01T00:00:00Z
end_utc=2026-01-01T00:00:01Z
job_status=7
runner_outcome=complete
```

The dates above are illustrations. `runner_outcome=complete` means the runner faithfully recorded the job, not that the job succeeded. The mode must agree with the validated request and the recorded job status with the expected contract. A job status other than 0 for `ok` or 7 for `fail` is unexpected; report operational failure with the actual status in diagnostics if known. Do not invent job status for an unexecuted job or claim a correct job if the evidence disagrees. A read-only verifier treats unknown fields, missing newline, duplicate keys, extra files, mismatched stream bytes or mismatched mode/status as incomplete. Do not `source` a record. Do not assume a record's own assertions are independent evidence.

Use an owned `.scratch.XXXXXXXX` file inside the run for a temporary verification record (e.g. expected normal output), verify the bytes, then explicitly release it and check absence. Register an EXIT cleanup fallback with exact ownership state before acquisition; account for the short acquisition-before-assignment interruption window. For final publication create a separate `.status.XXXXXXXX` using `mktemp`, write all six lines with checked operations, verify exact contents and type/permissions, then publish with same-directory GNU `mv -T -- "$candidate" "$run/status.txt"` **only in the admitted private stable root after verifying the target is absent including dangling links**. This is not a portable atomic no-clobber guarantee under concurrent attackers. Same-filesystem rename provides a single namespace transition under these assumptions, not durable storage across power loss. Once the move succeeds, the candidate path is absent and ownership tracking must be updated. There must be no remaining scratch when a completed record is published. Keep all failure paths before final publication; any failure after publication (e.g. unexpected interruption) must be reconciled by comparing caller-observed status, final record and artifact inventory. Do not blindly trust a stale record in an incomplete invocation.

### 4.5 Status priority and recovery

| Scenario | Job status evidence | Runner exit | Completed record? |
|---|---|---:|---|
| Help | not-run | 0 | no run |
| Invalid mode or usage | not-run | 2 | no run |
| Valid mode, admission/allocation/announcement fails | not-run | 1 | no |
| `ok`, recording and cleanup succeed | 0 | 0 | yes |
| `fail`, recording and cleanup succeed | 7 | 7 | yes |
| Job unexpectedly returns other code | actual | 1 | no |
| Record or cleanup fails after `ok` | 0 if known | 1 | no |
| Record or cleanup fails after `fail` | 7 if known | 1 | no |
| Unexpected termination | known or unknown | observed signal/termination status | incomplete until reconciled |

This project deliberately distinguishes the operational exit code 1 from the workload's exit code 7. This differs from the primary-status-preservation example in lesson 39: preserve the **job status in evidence** but choose the documented runner status when runner reliability fails. If a cleanup operation fails after a job failure, emit both the stage diagnostic and the saved job status; never overwrite that saved value with cleanup status. On normal and deliberate-failure paths, cleanup succeeds and original job status is returned. On abnormal paths use exact acquired paths; retry cleanup only via the explicit EXIT fallback once if safe, do not let retries silently turn the original operational failure into success. A real failure may leave owned scratch; report exact path only if known, mark incomplete, retain run and reconcile with authorized operator. No blanket `rm -rf`, no wildcard deletion or deleting older logs. SIGKILL cannot be trapped, and power loss or filesystem failure can prevent logging/cleanup; explain without deliberately killing processes or simulating host failure.

### 4.6 Non-functional criteria

Readable small functions, descriptive local variables, fixed format strings, no hidden dependencies, bounded execution, exact reproducibility of relative structure and stream bytes (not unique IDs or timestamps), conservative ownership checks and meaningful diagnostics. Document the supported Bash/GNU environment; don't claim POSIX portability. Include a finite test harness and rerun from a clean fixture after each correction. A verifier cannot be the same function under test producing its own expected output. Maintain a small trace only for synthetic requests. Never print secret values via `bash -x`; traces expand arguments and can expose data. No external service, real training task, asynchronous detachment or background polling is required.

## 5. Architecture and component responsibilities

```text
caller (mode only)
    |
    v
parse/validate ------ usage/help (no run)
    |
    v
admit workspace ----- operational failure (no job)
    |
    v
mktemp run dir + announce locator
    |
    v
open separate streams + checked UTC start
    |
    v
fixed synchronous job ---> stdout.txt / stderr.txt
    |
    v
capture original status immediately + checked UTC end
    |
    v
verify artifacts + event log + job status
    |
    v
release owned verification scratch
    |
    v
stage checked record --> publish status.txt
    |
    v
return job status (0 or 7)

Any failed runner stage: stop; preserve known job status;
retain run evidence; release only owned scratch if safe; exit 1.
```

| Suggested component | Contract and responsibility |
|---|---|
| `usage` / `parse_request` | exact grammar, help independent of workspace, no arbitrary commands |
| `admit_workspace` / `check_dependencies` | canonical stable private root, UID, trusted utilities, cwd, fixed locale |
| `allocate_run` | acquire a new run directory; record exact owned path, validate modes |
| `timestamp_utc` | checked wall-clock observation; failure must not be masked by `local` |
| `run_known_job` | fixed `case`, finite writes, distinguish deliberate from unexpected error |
| `capture_job` | arrange streams and verify job invocation; immediate status capture |
| `verify_job_artifacts` | independent expected bytes and status, exact types, bounds |
| `release_scratch` | exact owned paths, checked absence, idempotent when already released |
| `publish_record` | stage, compare, release previous scratch, publish final record |
| `report_failure` | fixed stage label and saved job status; best-effort diagnostics |
| `main` / EXIT handler | orchestrate states and preserve status policy; no complete record on failure |

These names are suggestions, not prescribed implementation. Draw a state machine with pre-acquisition, allocated, invoked, captured, verified, finalized and incomplete states. Define for each state what paths are owned and what records may be trusted. A status record is a commit-like marker, not a database transaction. Moving a completed record does not roll back prior log writes. Explicitly distinguish a failure before invocation, after invocation but before verified output, after output verification but before publication, and after publication when the caller may not have observed the final return.

## 6. Guided component workshop (not a completed runner)

The following blocks isolate the difficult mechanisms. Use them in order in the admitted child shell. They intentionally do not implement CLI parsing, full workspace admission, end-to-end runner flow, failure injection interface or integrated EXIT logic. Build those independently in section 7. Outputs marked expected are independent specifications, not your actual evidence. Where paths or time vary, compare properties rather than literal example values.

### 6.1 Allocate a controlled demonstration fixture

```bash
if [[ $(id -u) == 0 || -z ${HOME-} || $HOME == / || $HOME != /* || $HOME == *$'\n'* ]]; then
  printf 'STOP: require approved normal-user HOME\n' >&2; exit 1
fi
export LC_ALL=C
umask 077
for tool in mkdir mktemp realpath stat id date cmp sha256sum cat wc rm rmdir mv chmod sleep; do
  command -v "$tool" >/dev/null || { printf 'STOP: missing %s\n' "$tool" >&2; exit 1; }
done
[[ $(realpath -e -- "$HOME") == "$HOME" && $(stat -c '%a:%u' -- "$HOME") == "700:$(id -u)" ]] || exit 1
lab=$(mktemp -d -- "$HOME/p03.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[[ $(pwd -P) == "$lab" ]] || exit 1
mkdir -- control outside workspace workspace/input workspace/output workspace/docs workspace/logs || exit 1
printf 'keep input\n' > workspace/input/sentinel.txt || exit 1
printf 'keep outside\n' > outside/sentinel.txt || exit 1
sha256sum -- workspace/input/sentinel.txt outside/sentinel.txt > control/before.sha || exit 1
stat -c '%d:%i:%a:%u:%h:%s:%Y' -- workspace/input/sentinel.txt outside/sentinel.txt > control/before.meta || exit 1
printf 'fixture ready\n'
```

Expected: `fixture ready`. Record actual UID privately (redact identifiers when sharing). The two protected regular inputs are 11 and 13 bytes. A fresh workspace is different from a reused path; confirm `workspace/logs` has no entries before beginning. If admission fails, stop; no fallback to `/tmp` or a real project. If allocation succeeded but setup failed, inspect that exact owned root, retain evidence and remove only verified created paths in reverse order. Do not rerun setup blindly within a partial fixture.

### 6.2 Learn job status separately from the runner

The functions below are **component demonstrations**. The fixed work is intentionally boring; your orchestration is the engineering challenge. Both checked writes return 1 on unexpected failure. The failure mode then deliberately returns 7. No caller argument is executed as code.

```bash
sample_ok() {
  printf '%s\n' 'result=synthetic' || return 1
  return 0
}
sample_fail() {
  printf '%s\n' 'result=synthetic' || return 1
  printf '%s\n' 'synthetic failure' >&2 || return 1
  return 7
}
printf '%s\n' 'result=synthetic' > control/expected.out || exit 1
printf '%s\n' 'synthetic failure' > control/expected.err || exit 1
: > control/empty.err || exit 1
if sample_fail < /dev/null > control/demo.out 2> control/demo.err; then
  rc=0
else
  rc=$?
fi
[[ $rc == 7 ]] || exit 1
cmp -s -- control/expected.out control/demo.out || exit 1
cmp -s -- control/expected.err control/demo.err || exit 1
printf 'captured=%s\n' "$rc"
```

Expected: `captured=7`. In this controlled block the redirections were admitted and exact files independently checked, so the status corresponds to the invoked demo function. In the independent runner, distinguish pre-invocation redirection failure (see §4.2). `if` evaluates command success and accepts deliberate failure without requiring an `errexit` override. If you use `set -e`, remember that a function invoked in a conditional has suppressed errexit behavior in its body; explicitly check each important operation. If you negate the condition, the status in the branch is that of the negation, not the job. Re-run the capture after a deliberate `printf` between invocation and assignment only in a disposable test; explain why the status is lost. Do not use that pattern in the final project.

### 6.3 Acquire two different run identities and compare exact stream bytes

```bash
logs="$lab/workspace/logs"
r1=$(mktemp -d -- "$logs/run.XXXXXXXX") || exit 1
r2=$(mktemp -d -- "$logs/run.XXXXXXXX") || exit 1
[[ $r1 != "$r2" && $(realpath -e -- "$r1") == "$r1" && $(realpath -e -- "$r2") == "$r2" ]] || exit 1
[[ $(stat -c %a -- "$r1") == 700 && $(stat -c %a -- "$r2") == 700 ]] || exit 1
if sample_ok < /dev/null > "$r1/stdout.txt" 2> "$r1/stderr.txt"; then rc1=0; else rc1=$?; fi
if sample_fail < /dev/null > "$r2/stdout.txt" 2> "$r2/stderr.txt"; then rc2=0; else rc2=$?; fi
[[ $rc1 == 0 && $rc2 == 7 ]] || exit 1
cmp -s -- control/expected.out "$r1/stdout.txt" || exit 1
cmp -s -- control/expected.out "$r2/stdout.txt" || exit 1
cmp -s -- control/empty.err "$r1/stderr.txt" || exit 1
cmp -s -- control/expected.err "$r2/stderr.txt" || exit 1
for file in "$r1/stdout.txt" "$r1/stderr.txt" "$r2/stdout.txt" "$r2/stderr.txt"; do
  [[ $(stat -c %a -- "$file") == 600 && ! -L $file ]] || exit 1
done
printf 'distinct runs; job statuses=%s,%s\n' "$rc1" "$rc2"
```

Expected: `distinct runs; job statuses=0,7`. Capture the run identifiers privately. Never hardcode the illustrative suffix. A new run directory protects prior evidence from name collision, but only within the authorized stable filesystem. The demo deliberately has no `status.txt`: it has not yet implemented final record publication. The two stdout files match although job statuses differ. Why is this useful in a regression test? What would be hidden if `2>&1` were applied before both writes? Inspect bounded files using `cat`, not an unbounded log stream.

### 6.4 Observe wall-clock timestamps and stage a demonstration record

```bash
stamp=$(date -u +'%Y-%m-%dT%H:%M:%SZ') || exit 1
[[ $stamp =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$ ]] || exit 1
candidate=$(mktemp -- "$r1/.status.XXXXXXXX") || exit 1
printf 'schema=1\nmode=ok\nstart_utc=%s\nend_utc=%s\njob_status=0\nrunner_outcome=complete\n' "$stamp" "$stamp" > "$candidate" || exit 1
printf 'schema=1\nmode=ok\nstart_utc=%s\nend_utc=%s\njob_status=0\nrunner_outcome=complete\n' "$stamp" "$stamp" > control/expected.record || exit 1
cmp -s -- control/expected.record "$candidate" || exit 1
[[ $(stat -c %a -- "$candidate") == 600 ]] || exit 1
[[ ! -e $r1/component-record.txt && ! -L $r1/component-record.txt ]] || exit 1
mv -T -- "$candidate" "$r1/component-record.txt" || exit 1
[[ ! -e $candidate && ! -L $candidate ]] || exit 1
cmp -s -- control/expected.record "$r1/component-record.txt" || exit 1
printf 'record component verified; not a completed run\n'
```

Expected: `record component verified; not a completed run`. The use of one timestamp twice is explicitly a demonstration of record formatting, not evidence of actual start/end. The name `component-record.txt` prevents it from being mistaken for the authoritative `status.txt`. The expected file in this demonstration checks formatting and byte transport only; it is not independent evidence that the clock or lifecycle is correct. In your final test, author expected field names, mode/status and event-record consistency independently, validate timestamps against observed format, and observe start/end around actual invocation. Do not assert chronological monotonicity or compare literal timestamps between runs. Do not infer crash durability from rename. If writing or comparing fails, the stage remains incomplete; recover only the exact owned candidate.

### 6.5 Pipeline failure awareness

Use a finite producer that prints one line then deliberately returns 7, and a finite consumer that reads it. No arbitrary or infinite process is used. Even if the final runner is sequential, this test prepares you to recognize failure in future pipelines.

```bash
(
  set +e
  set +o pipefail
  (printf 'x\n'; exit 7) | cat > control/pipe-default.txt
  a=("$?" "${PIPESTATUS[@]}")
  [[ ${a[*]} == '0 7 0' ]] || exit 1
  printf 'default=%s,%s,%s\n' "${a[@]}"
  set -o pipefail
  (printf 'x\n'; exit 7) | cat > control/pipe-checked.txt
  a=("$?" "${PIPESTATUS[@]}")
  [[ ${a[*]} == '7 7 0' ]] || exit 1
  printf 'pipefail=%s,%s,%s\n' "${a[@]}"
  (exit 7) | (exit 8)
  a=("$?" "${PIPESTATUS[@]}")
  [[ ${a[*]} == '8 7 8' ]] || exit 1
  printf 'both=%s,%s,%s\n' "${a[@]}"
) || exit 1
cmp -s -- control/pipe-default.txt control/pipe-checked.txt || exit 1
```

Expected:

```text
default=0,7,0
pipefail=7,7,0
both=8,7,8
```

Each line represents aggregate, producer and consumer status. With `pipefail`, Bash uses the rightmost nonzero component status, not necessarily the first failure. A single assignment captures both before the next command updates `$?` or `PIPESTATUS`. A downstream success can mask upstream failure; identical output bytes do not fix that. Even with pipefail, partial output can be present and must be classified as incomplete. Choose sequential processing for the final runner unless a pipeline is necessary; explain why. If you choose one, extend your tests to verify every stage and propagate the appropriate operational status instead of treating the last stage as the only job. Revisit lesson 38 and Lab 07 for context-dependent `errexit` behavior.

### 6.6 Owned temporary file and EXIT-status component

The next bounded child shell demonstrates cleanup preserving the deliberate status 7. Its exact owned scratch path is printed for independent verification. It is not the final project's dual-outcome policy; when your actual runner cleanup fails, use operational status 1 while preserving the saved job status in evidence.

```bash
if (
  scratch=''
  cleanup_demo() {
    local primary=$?
    trap - EXIT
    if [[ -n $scratch ]]; then
      if ! rm -- "$scratch"; then
        printf 'ERROR component cleanup primary=%s\n' "$primary" >&2
        exit 1
      fi
      [[ ! -e $scratch && ! -L $scratch ]] || exit 1
    fi
    exit "$primary"
  }
  trap cleanup_demo EXIT
  scratch=$(mktemp -- "$r2/.scratch.XXXXXXXX") || exit 1
  printf '%s\n' "$scratch" > control/scratch.path || exit 1
  printf 'owned scratch\n' > "$scratch" || exit 1
  [[ $(stat -c %a -- "$scratch") == 600 ]] || exit 1
  exit 7
); then c=0; else c=$?; fi
[[ $c == 7 ]] || exit 1
IFS= read -r owned < control/scratch.path || exit 1
[[ $owned == "$r2"/.scratch.* && ! -e $owned && ! -L $owned ]] || exit 1
printf 'cleanup component status=%s; scratch absent\n' "$c"
```

Expected: `cleanup component status=7; scratch absent`. In the demonstration, the generated path is recorded in a private control file, not read from untrusted input. Do not reuse `owned` to delete anything: only inspect absence. At entry to cleanup capture `$?` before any other command. Disable the EXIT trap inside the handler before exiting; avoid recursive handler invocation. If a resource wasn't acquired, there is nothing to remove. If a command reports failure after making a partial change, inspect state, do not infer nonexistence. In the independent implementation keep explicit ownership variables initialized empty, update them after acquisition, and release one exact path at a time. EXIT fallback is not a substitute for checking success before final record publication. A primary failure plus cleanup failure must preserve both observations.

### 6.7 Real allocation failure without invoking a job

Use a known private empty fixture directory only. Do not alter the permissions of real logs or system paths. The deliberate failure is a real permission denial for a normal UID with ordinary Linux DAC; privileged execution or unusual ACLs invalidates this exercise. Restore mode immediately, even on unexpected success.

```bash
mkdir -- control/blocked || exit 1
chmod 500 -- control/blocked || exit 1
if candidate_fail=$(mktemp -d -- "$lab/control/blocked/run.XXXXXXXX" 2> control/acquire.err); then
  alloc=0
else
  alloc=$?
fi
chmod 700 -- control/blocked || exit 1
[[ $alloc != 0 && -z $candidate_fail && -s control/acquire.err ]] || exit 1
rmdir -- control/blocked || exit 1
printf 'allocation refused; no job invoked\n'
```

Expected: `allocation refused; no job invoked`. If unexpected success occurs, stop: keep the directory and inspect exact returned path instead of guessing what to delete. The job is not called at all in this component, so the observation is about allocation, not proof of the final runner's control flow. Your integrated test must establish absence of the invocation marker and all new run objects after failure. For a post-invocation record or cleanup failure use a reviewed deterministic fault-injection seam in a separate disposable **test copy** of your script; never introduce a public arbitrary command override or user-controlled failure executable. See §8 for precise tests.

### 6.8 Optional context: background execution and terminal persistence

Keep the actual runner synchronous. This bounded component from Lab 05 illustrates why launch success is not completion. The process is yours, no remote session or disown.

```bash
( sleep 1; exit 7 ) &
owned_pid=$!
if wait "$owned_pid"; then bg_rc=0; else bg_rc=$?; fi
[[ $bg_rc == 7 ]] || exit 1
printf 'owned background completion=%s\n' "$bg_rc"
```

Expected: `owned background completion=7`. This does not test terminal detachment or logout survival. Do not use `nohup`, `disown`, tmux or Screen as part of the runner: a reconnectable terminal does not make job status recording durable. If your Lab 05 live gate is pending, fulfill it in that lab, not by detaching this project. `wait` applies to the child owned by the same shell. `$!` is process identity for the background launch, not its final status. Never kill an arbitrary PID. No destructive signal experiments here.

### 6.9 Verify preservation and clean the demonstration only

```bash
sha256sum -- workspace/input/sentinel.txt outside/sentinel.txt > control/after.sha || exit 1
stat -c '%d:%i:%a:%u:%h:%s:%Y' -- workspace/input/sentinel.txt outside/sentinel.txt > control/after.meta || exit 1
cmp -s -- control/before.sha control/after.sha || exit 1
cmp -s -- control/before.meta control/after.meta || exit 1
[[ $(pwd -P) == "$lab" && $r1 != "$r2" && ${r1%/*} == "$logs" && ${r2%/*} == "$logs" ]] || exit 1
[[ ! -L $r1 && ! -L $r2 ]] || exit 1
(
  shopt -s nullglob dotglob
  first=("$r1"/*); second=("$r2"/*)
  [[ ${#first[@]} == 3 && ${#second[@]} == 2 ]] || exit 1
  for entry in "$r1/stdout.txt" "$r1/stderr.txt" "$r1/component-record.txt" "$r2/stdout.txt" "$r2/stderr.txt"; do
    [[ -f $entry && ! -L $entry && -O $entry ]] || exit 1
  done
) || exit 1
rm -- "$r1/stdout.txt" "$r1/stderr.txt" "$r1/component-record.txt" "$r2/stdout.txt" "$r2/stderr.txt" || exit 1
rmdir -- "$r1" "$r2" || exit 1
[[ ! -e $r1 && ! -L $r1 && ! -e $r2 && ! -L $r2 ]] || exit 1
printf 'sentinels preserved; manual run directories removed\n'
```

Expected: `sentinels preserved; manual run directories removed`. Before executing the removal, inspect the exact inventory and ownership of each listed object; stop on any unexpected entry or link. The block is only for the demonstration's two run roots, not candidate logs. It deliberately retains the fixture and control evidence for subsequent independent work. Preserve a sanitized copy in your authorized evidence location before final teardown. Do not remove protected sentinels or the workspace while still using them for acceptance tests. To finish this demo in a separate fresh workspace, list exact control files and input/sibling sentinel, confirm all are synthetic, remove only verified named files, then use `rmdir` bottom-up. Never recursively delete an unknown tree. If a directory is nonempty unexpectedly, inspect and retain it. The final learner evidence must demonstrate what was retained versus released.

## 7. Implementation milestones — independent construction

### M1 — Design before code (planning)

Write `architecture.md` and `test-plan.md` before implementing. List every mode, input, output, permitted path, status and state transition. Draw a table mapping each failure stage to job invocation state, final exit status, record absence/presence and resource ownership. Write your expected stdout and stderr fixtures from the contract, not from a trial run. Define how a caller identifies the run root without trusting arbitrary stdout. Decide whether to pre-open descriptors or use a function-invocation marker; explain the failure distinction. Keep source paths and job messages literal, never concatenate shell code. Record the environment and expected permissions. Do not proceed until you can independently explain how help and invalid requests cause no writes.

### M2 — CLI admission and environment checks (guided-to-independent)

Build a small `usage` and strict parser. Keep `-h` separate from all other modes. Check `"$#"` before inspecting `$1` or use guarded expansion. Check exact values with `case`; do not allow an abbreviated mode. Preserve original operands when testing hostile-looking strings (pass them quoted as data, never execute them). Use `bash -n` after each edit. Under a dedicated shell with trusted PATH, verify required executables and reject root, invalid `RUNNER_WORKSPACE`, incorrect cwd, missing `logs/`, symlinked directories and unwritable parent. All validation precedes acquisition. Do not mutate HOME or PATH globally; if child configuration is used, document it. Validate the canonical path against the supplied physical workspace and known lab root, not merely a string prefix. Test wrong cwd inside your own fixture, never an unrelated host directory. Make expected stderr fixed and independent of raw user values. At the end of M2 you should have a parser and admission tests, not an executable workload with missing safety checks.

### M3 — Allocation, job invocation and status capture

Use `mktemp -d` under admitted logs, check status separately from declaration, then check returned path/type/owner/mode. Print the locator once using fixed format and check the write. Ensure `stdout.txt`, `stderr.txt` and event log paths are new regular files in the owned root; avoid truncating unrelated entries. Arrange stdin from `/dev/null`. Record start timestamp with a checked command substitution, write the start event, then call the exact job function once. Save raw status immediately. Preserve job invocation evidence even if a later event write fails. Decide how to close any additional descriptors you opened; do not close inherited descriptors unrelated to the runner. Capture end time and check writes. An unexpected job status (including output-write failure) is operational failure; do not map any nonzero automatically to 7. Independently test the deliberate fail case before adding cleanup, and record the observed bytes in both streams and status. If you choose a pipeline, capture aggregate and component status together and test upstream/downstream simultaneous failure; the default sequential design does not require a pipeline. Do not put `tee` in the caller harness without immediately capturing the actual runner component status.

### M4 — Scratch, verification and publication

Add an ownership-aware cleanup fallback before acquiring scratch, and a checked explicit release operation on the normal path. Capture a primary status on EXIT before doing anything else. On explicit cleanup failure record operational failure, preserve job evidence and never finalize even if a subsequent fallback removes the file. For the candidate record, stage it as an exact new file in the same directory; verify required six lines, permissions and contents. Ensure no prior `status.txt` exists (including dangling links). Move only your known candidate to final name in the stable root. Clear ownership state when moved, ensure the candidate path is absent and no scratch remains. Avoid placing a fallible diagnostic or cleanup operation after publication; the caller will still verify status and inventory. A signal can occur at any instruction; document the gap and the reconciliation policy. Do not promise a transaction or crash durability.

### M5 — Fault injection, regression and diagnosis

Construct a private test copy or a reviewable fixed internal test seam (not part of the submitted public CLI). For each simulated failure specify exact location, return status and observable invocation count. For allocation failure use mode 500 on a synthetic logs directory after preflight design, restore mode even on failure, and check no new run; if the runner rejects before allocation, report admission failure and add a deterministic allocation-call failure seam to exercise acquisition path itself. For output-open failure inject a controlled nonzero before invocation or place a known blocking directory at an exact **new test run** stream path in a test copy. Do not modify previous runs. For record-write failure, cause a controlled return from the record writer after invocation; for cleanup failure, return nonzero from the release operation without removing the exact scratch. Keep fault selectors fixed and test-only, never expose a free-form executable or PATH override in the normal runner. Label simulations as such. Preserve the original failing evidence, fix the code, rerun the same case and regression suite in fresh roots. Review both streams, trace, record and state. Real I/O faults and power-loss durability remain outside scope.

### M6 — Independent implementation and defense

Complete your own runner, tests, README and architecture record. Recreate a fresh independent workspace using your verified P01 approach; use different sentinel bytes and names only for the **protected fixtures**, while preserving the exact runner CLI and job messages. Re-run all required cases, compare stream bytes and relative record schema across attempts, verify the earlier run unchanged. Independently extend the **test harness**, not the public mode allowlist: add a record consistency check that rejects an extra field, a missing final LF and a mode/status mismatch in copies of completed records under `control/`. Do not corrupt original run evidence. Explain which verification is independent, which is component-level and which is simulated. Defend your design without reading this guide; no complete reference runner is provided. If you cannot reproduce or explain a behavior, leave mastery pending and revisit the owning lesson.

## 8. Test methodology and evidence rules

### 8.1 Test harness contract

Use a clean admitted normal-user shell with known locale and absolute workspace path. Keep runner source in `control/` and invoke from the physical workspace root. Expected output files are authored independently. Do not use an untrusted path returned by the runner as a file operand until verified against the physical logs parent and exact run directory inventory. Count directories including hidden entries, check types and modes, not just `ls` output. Capture stdout and stderr separately in the control evidence location, with a fresh case ID per attempt. Avoid printing real environment or trace. If a timeout occurs, stop and reconcile the owned child before proceeding. A possible recipe (template, not executed against an absent implementation):

```text
# from the admitted physical workspace, with LAB set to its private parent
RUNNER_WORKSPACE="$PWD" timeout 10s bash "$LAB/control/runner.sh" fail > "$LAB/control/case-F01.out" 2> "$LAB/control/case-F01.err"
rc=$?
printf 'observed=%s\n' "$rc"
```

Capture status immediately; use a conditional if the test harness enables `errexit`. GNU timeout's status 124 indicates expiration under its ordinary policy, not the deliberate job status; timeout can have other operational statuses, so classify accordingly. Do not use the wrapper as a proof of a production deadline. Compare `rc` to the independent expected value. For successful recording, parse the single `RUN=` line as literal data; check the root is within the exact admitted logs parent and created by this invocation; inspect its inventory. Check that no `.scratch.*` or `.status.*` remains (use controlled enumeration in the owned root; no wildcard removal). Compare actual stdout and stderr with independent expected bytes using `cmp -s`, record 0/1/2 distinctly. Inspect `events.txt` exact two lines and compare the observed start/end fields to `status.txt`. Validate timestamp shape, complete LF framing, field count and fixed values; no `source`, eval or arithmetic on untrusted strings. Validate modes and exact object inventory. If any mismatch occurs, classify test as failed, even if command status matches. Check `output/`, `docs/`, original files and earlier run evidence unchanged. Check diagnostics are meaningful and no job output leaks into outer runner streams.

### 8.2 Syntax, traces and static analysis

Use `bash -n` on the finished candidate. This does not run the script or prove correctness. Run `shellcheck --shell=bash runner.sh` (on an authorized candidate path) when available; record version, command, stdout/stderr and status, review each warning and justify any specific suppression in writing. No fabricated analyzer pass. A warning about `local x=$(...)` (SC2155) deserves special attention because `local` can hide the substitution status; declare then assign and check. Check unquoted expansions, dynamic commands, redirection and unchecked `cd`. Use `bash -x` only with synthetic inputs and a separate trace descriptor/`PS4` prefix; it executes code and may expose arguments. Reuse the scoped trace method from Lab 07; avoid tracing help in a real environment or exposing credentials. Test the behavior both with and without trace. A trace is diagnostic evidence, not an independent expected result. Store bounded traces privately. If ShellCheck is absent, log pending, no mastery pass. Do not install anything unapproved.

### 8.3 Controlled failure testing design

| Failure injection | Mechanism | What must be observed |
|---|---|---|
| Missing or unwritable logs | private fixture / restored mode | no run before admission/acquisition; no job |
| Allocation command error | reviewed test-copy fixed return | no job, no fallback path |
| Stream open error | known new run contains blocking directory / controlled seam | no invocation, no completed record |
| Start clock failure | test copy returns nonzero from timestamp function | no invocation; no fake timestamp |
| End clock failure | same seam after job | saved job status in diagnostic, no completion |
| Job unexpected status | test-only fixed function returns 5 after controlled output | runner 1, evidence actual 5 |
| Event or record write failure | test-only checked operation returns nonzero | no completion; known job retained |
| Scratch acquisition failure | fixed seam or private blocked target | no success, no unsafe fallback |
| Cleanup failure | fixed seam leaves exactly one owned scratch | runner 1; diagnostic; recovery scoped |
| Combined job and cleanup failure | `fail` plus previous seam | job 7 in evidence; runner 1, not 7 |
| Stage move failure | fixed seam after candidate validation | no status.txt, retain/reconcile owned candidate |

Mark simulation versus observed real OS failure. The final public CLI must reject any test-mode selector. Evidence records identify the exact controlled copy and difference; normal behavior is tested separately on the submitted script. Never sabotage a real log directory, use disk-filling operations or alter system permissions. If testing a failed cleanup, inspect the exact scratch file and owner; preserve it until evidence is captured, then remove only the authorized known path and verify absence. Do not call the runner on that same old run. Resume in a fresh invocation. Document expected outcome when SIGKILL or host failure interrupts between allocation and assignment, before publication or after publication but before parent observation; no real kill or host-failure experiment is required.

## 9. Mandatory acceptance test groups

All groups are specifications for your independent application; no result is prefilled. Use fresh private fixtures and distinct run IDs. Cases requiring controlled seams use the reviewed test copy. Tests must confirm both status and artifact state. A group passes only if every listed subcase matches. A failed test case means observed behavior differs from expected; an expected nonzero application status can be a passing test.

| ID | Scenario | Required status and observable evidence |
|---|---|---|
| A01 | `-h` standalone, workspace unset | 0; help, no writes, no allocation |
| A02 | no args, empty mode | 2; usage diagnostic; no writes |
| A03 | unknown flag, `--`, grouped help, `--help` | 2; no writes |
| A04 | help with mode, multiple modes, extra operand | 2; no writes |
| A05 | case variant, whitespace and quoted literal shell-looking text | 2; no command reinterpretation or side effects |
| A06 | valid mode, workspace unset/empty/relative | 1; no run or job |
| A07 | wrong physical cwd within private fixture | 1; no run or job |
| A08 | symlinked workspace or logs, dangling link, regular file in logs position | 1; unchanged sentinel/link; no job |
| A09 | missing logs directory | 1; no fallback or job |
| A10 | unwritable logs with permissions restored | 1; no job, no new run |
| A11 | controlled allocation-command failure | 1; no job or run; diagnostic |
| A12 | `ok` | 0; locator; exact 17-byte stdout, empty stderr; valid record and events; no scratch |
| A13 | `fail` | 7; locator; same stdout, exact 18-byte stderr; record job_status=7, outcome complete; no scratch |
| A14 | caller stdin finite synthetic text and EOF | A12/A13 behavior unchanged; job does not read caller input |
| A15 | repeat ok/fail in same parent | distinct roots; prior bytes, modes, identities preserved |
| A16 | outer stdout/stderr vs job streams | locator only; no leakage; deliberate failure not runner error |
| A17 | failure to announce locator (controlled write failure) | 1; job not run; incomplete retained root if acquired |
| A18 | stream redirection/open failure | 1; job not-run; no false job status |
| A19 | start timestamp failure | 1; no job; no fake record |
| A20 | end timestamp failure | 1; actual job code retained; no completed record |
| A21 | unexpected job code 5 | 1; actual code in diagnostic; no completed record |
| A22 | event-log write failure after job | 1; known job preserved; no completed record |
| A23 | scratch acquisition failure | 1; no unsafe fallback; no complete record |
| A24 | verified job output differs from expected | 1; no complete record; independent cmp detects mismatch |
| A25 | record candidate write/verification failure | 1; no completed record; owned state reported/released as appropriate |
| A26 | publication move failure | 1; no completed record; exact owned candidate reconciled |
| A27 | cleanup failure after successful job | 1; saved job=0; no completed record; retained scratch inspected/released |
| A28 | cleanup failure after failing job | 1; saved job=7; no completed record; retained scratch inspected/released |
| A29 | pipeline component failure (if candidate uses one); otherwise standalone guided matrix | component evidence and no false success; explain N/A for integrated pipeline if sequential |
| A30 | record format, event consistency, inventory and mode checks on both valid modes | six exact fields, timestamps observed, two event lines; 700 root, 600 files; no extra artifacts |
| A31 | independent record-verifier extension | rejects copied records with extra field, missing final LF or mismatch; original unchanged |
| A32 | fresh independent recreation and full regression | same relative structure and expected job bytes/status; new IDs/timestamps allowed |
| A33 | final preservation and cleanup | original sentinels and prior run evidence unchanged; no unrelated deletions; all owned resources accounted for |
| A34 | syntax, actual ShellCheck, safe trace and technical defense | correct analyzer interpretation and finite synthetic trace; no undisclosed suppression; live evidence pending if unavailable |

Additional required reasoning: for an abruptly killed runner, identify possible incomplete state, which evidence can still be trusted, and how to reconcile exact owned scratch without deleting another run. Do not simulate destructive termination. For `A29` the integrated pipeline portion may be N/A only if justified; guided matrix remains required. For `A34` unavailable analyzer is pending, not a pass. If the independent candidate encounters a new error, add a regression test with a new case ID rather than silently changing an expected result.

## 10. Troubleshooting, safety and recovery

| Symptom | Likely cause / diagnosis | Safe correction |
|---|---|---|
| `fail` yields runner 0 | status masked by later command or negation | capture immediately; test expected code 7 |
| Both streams in same file | incorrect descriptor duplication order | separate redirects; compare bytes |
| Output file exists but job not run | redirection pre-execution or clock failure | classify invocation separately; no completed record |
| Second run overwrites first | fixed directory or reused path | use checked `mktemp -d` inside logs; verify prior inventory |
| `mktemp` name exists but command failed | unverified acquisition or interrupted assignment | stop; inspect only exact owned state; no blind deletion |
| `local timestamp=$(date ...)` hides error | declaration status masks substitution | separate declaration and checked assignment |
| Record has timestamps but no job status | partial write or incorrect stage order | classify incomplete; fix checked staged publication |
| Both pipeline files identical but job failed | stdout correctness does not imply pipeline success | capture per-stage statuses and reject partial work |
| Cleanup failure changes status to 0 | trap or last command overwrote status | use saved primary job code and runner failure policy |
| `fail` returns 1 and diagnostic job=7 | runner failure after workload failure | inspect named stage and owned scratch; do not treat as recorded fail |
| `status.txt` exists but caller was interrupted | record/caller observation gap | independently reconcile record, streams and process evidence; don't infer completion |
| trace includes secrets | traced real arguments or environment | stop, secure/remove authorized trace under policy, rotate exposed real credentials via owner procedure; synthetic data only |
| `sh runner.sh` gives syntax error | wrong interpreter | use Bash; document dependency |
| ShellCheck unavailable | missing approved tool | document blocked; use approved environment, no fake pass |

Recovery workflow: stop further jobs; verify physical logs parent; record exact run identity and status observed by caller; inspect bounded expected entries with `stat` and `cmp`; classify complete, incomplete or unknown. Retain immutable historical evidence. Identify only scratch paths acquired by this invocation; never treat any `.scratch.*` discovered in other runs as yours. In a private admitted root, after inspection, release an exact owned scratch or candidate and verify absence, record operator action; use `rmdir` for explicitly owned empty directories only. Do not rewrite an incomplete `status.txt` to claim success or reuse a failed run directory. If ownership or actual state is uncertain, retain and seek authorized review. Re-run a fresh case after correction. The run directory itself is a retained log artifact, not temporary trash. At final teardown export sanitized evidence, inspect known tree and remove individual authorized files and empty directories in bottom-up order; no recursive deletion. Restore any changed synthetic permission before comparing baselines. The learner test package must make any retention deliberate and explain why it is safe.

## 11. Submission and evidence package

Submit the following under an authorized `control/` location. These are learner artifacts, not new entries in the curriculum's 62-file tree. No filled test result is supplied.

| Artifact | Minimum content |
|---|---|
| `runner.sh` | independently implemented, readable checked Bash; fixed modes only |
| `README.md` | installation-free invocation, interpreter/dependency requirements, example expected outputs, CLI and status record schema, safety/limits, reproduction and recovery |
| `architecture.md` | state and descriptor diagram, function responsibilities, ownership states, failure priority and portability decision |
| `test-plan.md` | A01–A34 expected statuses, streams, state and setup, fault seam descriptions |
| `test-results.md` | actual observed status, byte comparison, record check, state, evidence path, limitations, fix/retest history |
| `environment.txt` | sanitized versions, UID non-root confirmation, Linux filesystem/locale and tool availability; no secrets or full env |
| `evidence/` | small expected/actual fixtures, per-case stdout/stderr, observed status, verified snapshots and trace excerpts, cleanup notes |

Use this blank template per case (do not fill expected with observed):

| Field | Learner entry |
|---|---|
| Case ID / candidate version / fresh fixture ID | |
| Authorized setup and actual interpreter | |
| Exact invocation and fault type (real or simulated) | |
| Expected status / streams / inventory | |
| Actual status / stream paths / inventory | |
| Job invocation evidence / saved job status | |
| Independent byte and record comparison | |
| Prior-run and sentinel preservation | |
| Cleanup and retained resources | |
| Verdict / correction / regression link | |

A status-7 test may pass while the job fails. A zero-status test may fail when content is wrong. Include failed cases instead of deleting them, and document fixes. If a tool is missing, mark pending and explain; distinguish documented behavior from actual execution. Preserve exact tested script version or digest and test copy modifications. If you self-review, label self-review; never claim an independent external reviewer. Do not publish absolute usernames or actual host identifiers; sanitize shared paths consistently while retaining private original evidence. Every required live exercise must have real observations, not copied expected text or an AI assertion. Record the candidate's final SHA-256 digest, reproducible setup, and a separate evidence manifest listing all retained artifacts. The test runner and expected oracle are separate from the application under test. The final submission should make it possible for another authorized learner to reproduce expected behavior without guessing hidden settings.

## 12. Engineering trade-offs and downstream scope

| Decision | Benefit | Limit / alternative |
|---|---|---|
| Fixed allowlisted functions | predictable work, safe argument boundary | not a general command executor; extend only by reviewed fixed interface |
| Synchronous local job | status straightforward to observe | not a scheduler; no detached jobs, concurrency control or durable queue |
| Unique run root per invocation | separate logs, reproducibility | storage grows; retention requires documented policy |
| Separate stdout/stderr | reliable distinction | no global temporal ordering across streams; event logs add coarse lifecycle information |
| UTC wall clock | consistent time-zone representation | not monotonic elapsed time; future performance measurement uses appropriate clocks |
| Staged final record | incomplete runs distinguishable | rename not fsync/durable commit, no concurrent adversary guarantees |
| Explicit checks | clear failure policy | more code than strict-mode one-liner; test each operation |
| EXIT fallback | release known scratch on ordinary exit | cannot handle SIGKILL or host loss; reconciliation remains necessary |
| Bash | efficient for small trusted command orchestration | Python or specialized tools for structured records, large workflows, concurrent state, richer tests |

In real engineering, local scripts may be wrapped by a service supervisor, scheduler, CI runner, container runtime, distributed queue or orchestration platform. Those systems own deadlines, cancellation, retries, resource isolation, durable status, idempotency, authentication, audit logs, monitoring and incident response. This foundational assignment does not implement or claim those features. A terminal multiplexer preserves interaction while its server/host survives; it is not an application checkpoint. The runner is deliberately small and finite; don't introduce remote execution, distributed scheduling, model training, retries or external databases. Learn these later in DevOps/SRE, MLOps and backend/distributed systems curricula. The core transferable skill is an explicit, independently verified interface between a workload and its orchestration layer.

## 13. Assessment and mastery

Retain the roadmap's proposed common rubric, scored 0 (absent), 1 (partial), 2 (complete and verified), for a maximum 20. The upcoming common acceptance criteria file may refine it; this project does not replace that file.

| Dimension | Evidence for full 2 points |
|---|---|
| Scope and prerequisites | admitted environment, finite workload and owning lab evidence |
| CLI contract | exact help, validated modes, no-write invalid requests, documented statuses |
| Correctness | all mandatory positive/negative cases, exact stream and record verification |
| Safety and security | no untrusted execution, privileges, secrets, unsafe path changes or data loss |
| Reproducibility | fresh fixtures, new run IDs, preserved prior evidence, versions and README |
| Reliability | separate job/runner outcome, checked writes, cleanup failure and recovery |
| Maintainability | clear functions, quoted expansions, small explicit responsibilities |
| Testing | syntax, actual analyzer, controlled faults, independent expected results and regression |
| Evidence integrity | actual/expected and simulated/real distinguished; failed cases retained |
| Independent technical explanation | defend architecture and trade-offs without supplied solution |

Proposed threshold: 16/20 or more; correctness and safety both 2; every mandatory case and applicable live evidence gate satisfied. Hard vetoes: unauthorized action, possible data loss, disclosed secrets, unexpected writes, fabricated output, unsafe dynamic command construction, missing required live evidence. Any pending required case blocks mastery regardless of numerical score. Do not count the guided component tests as completion of your integrated CLI. If remediation is needed, retain the failed attempt, fix one cause, repeat with fresh data and reassess the complete suite.

### Independent technical-defense questions (no supplied answers)

1. Explain the difference between runner success and job success using `fail`.
2. Draw fd 0, 1, 2 mappings for job and parent; explain why the locator is not a job result.
3. Explain why your job is never invoked when a log open or start timestamp fails.
4. How do you preserve argument boundaries and prevent reinterpretation? What does quoting not protect against?
5. Show why `if ! job; then rc=$?; fi` is incorrect for original status capture.
6. Explain `PIPESTATUS` capture order and two simultaneous pipeline failures.
7. Why do `mktemp -d` and mode 700 matter? What risk remains between validation and use?
8. Explain exact ownership and acquisition failure. What state is possible during interruption before variable assignment?
9. Why does cleanup failure after `fail` return 1 rather than 7 here? Where is 7 retained?
10. What does a completed record prove, and what must a caller still verify?
11. Why not subtract UTC timestamps for a guaranteed elapsed duration? What would a monotonic measurement change?
12. What evidence distinguishes controlled simulation from actual permission failure?
13. Why do a successful parser and ShellCheck result not prove correctness?
14. How would you reconcile a retained scratch after unexpected termination without deleting another run?
15. What would have to change to run this on a shared or distributed platform? Why is that not this assignment?

### Completion checklist

- [ ] Required owning theory and live lab gates satisfied or transparently marked pending.
- [ ] Original project contract and fixed modes implemented independently.
- [ ] All protected inputs, previous run artifacts and unauthorized paths preserved.
- [ ] Validated no-write help and invalid input; distinct run IDs and exact streams.
- [ ] Actual job status and runner failure policy demonstrated under both modes.
- [ ] Checked UTC timestamps, valid status record and no residual scratch on complete runs.
- [ ] All applicable fault and negative cases verified; retained resources reconciled.
- [ ] Syntax, actual ShellCheck, bounded trace, independent verifier and fresh-run regression evidence supplied.
- [ ] README, architecture, test plan, test results and environment manifest complete.
- [ ] Independent defense, rubric and mandatory gates satisfied; limitations documented.

Only mark P03 complete after the independent work and all required evidence are verified. Then use the scheduled project navigation guide and common project acceptance criteria to review the three-project sequence. This project's file-generation review is separate from your practical mastery.
