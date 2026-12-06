# Lab 05 — Trace Owned Process and Correlate Log Events

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/`  
**Scheduled file:** 51/66 — fifth laboratory.  
**Estimated study:** 90–150 minutes, excluding prerequisite remediation and environment admission.

## 1. Laboratory overview, objectives and entry check

An application can report “missing fixture” without telling you which operation failed. A service manager can report a failed process without revealing whether its executable started. A trace can expose the operation requested from the kernel, the return value and the associated error; a log can establish the application's interpretation of that operation. Neither is a substitute for checking the actual input, output and process outcome. Your assignment is to connect these independent forms of evidence for a deliberately tiny owned process, compare a controlled negative test to a positive test, and communicate what is known and what is still uncertain.

This is an integration lab, not a lesson on arbitrary process inspection. You will reuse the upstream Linux file, shell, permission, process and log-processing knowledge rather than learn a new programming framework. The live route uses only a newly launched `cat` reading a private synthetic path; no actual service, user dataset, model checkpoint, network request or hardware profiling is involved. The offline route is a complete conceptual exercise using simulated evidence. It does not satisfy the live tracing gate.

### 1.1 Prerequisites and associated theoretical lessons

| Prior learning | Required competency |
|---|---|
| Stage 0 OS/process and time foundations | User/kernel boundary, process, file descriptor and clock concepts |
| Module 01 command line, Module 02 administration | Quoting, path traversal, ownership, permissions, redirection, exit status, trusted package selection |
| Module 03 text and data processing | Literal matching, bounded log selection, structured records, integrity checks and time ordering |
| [Lesson 20 — strace](../SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md) | Explain syscall arguments, return values, errno, filtering and authorization |
| [Lesson 21 — time](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | Separate elapsed and CPU time; compare repeatable workloads |
| [Lesson 22 — perf awareness](../SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md) | Distinguish event counting from syscall observation; no perf run required |
| [Lesson 26 — kernel logs](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md) | Distinguish kernel and application messages; respect journal-access boundaries |
| [Lesson 39 — execution errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md) | Differentiate ENOENT, EACCES, executable lookup and application input failure |
| [Lesson 41 — service logs](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) | Correlate service-manager status, invocation and application logs |
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md), [Lab 02](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Reuse baseline, fixed work and observer-overhead methods |
| [Lab 03](03-process-tree-signals-and-graceful-job-cleanup.md), [Lab 04](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | Ownership, child supervision, descriptor lifetime and safe cleanup |

**Entry check:** Explain the difference between `cat` exit status 1 and `openat` return value -1. What does a relative path use as its starting point? Why is an FD number not a globally unique file identity? What is the distinction between stderr and a trace file? How do you preserve `$?`? Why would tracing a real application be unsafe even with a file-only filter? If these are unclear, revisit the respective lessons before running commands.

### 1.2 Learning outcomes

At completion, you should independently be able to:

- Define a known input/output contract and a controlled missing-path fault.
- Select a narrow syscall filter, start an owned process with a bounded wrapper, and preserve trace, stdout, stderr, time and wrapper status separately.
- Interpret a target-specific `openat` result and `close` result, distinguish a harmless startup probe from a relevant failure, and avoid interpreting a filtered-out operation as nonexistent.
- Correlate UTC command events, trace timestamps, application output and (simulated or explicitly authorized exported) service logs with a shared identity and time window.
- Develop competing hypotheses and choose a discriminating test, demonstrate the positive control using exact byte comparison, and calculate a matched observation-overhead estimate without generalizing it to production.
- Maintain privacy, evidence provenance, a recovery record and a safe independent replay. Explain any blocked checks rather than claim unsupported results.

## 2. Admission, environment, tools and limits

### 2.1 Environment and authorization

Prefer a disposable local Ubuntu LTS Linux VM, with a console/recovery path, ordinary non-root account and an owner-approved private Linux-side directory. Native Linux or WSL 2 may support the conceptual route or permitted read-only observations, but use the disposable VM for the live trace/mutation route. Containers may have ptrace restrictions and host-visible resources; do not assume a container or shared server is an admitted lab. No GPU, external API, paid compute or specialized hardware is needed. A normal VM with adequate existing headroom is sufficient. Do not provision resources or install software just to complete the offline exercise.

Tier A applies to scoped observations; Tier B to tiny owned files and finite commands; Tier C applies to tracing with permission already granted. Obtain explicit owner permission for the directory, account, `cat` target, time and storage budget, and any trace collection. No attach (`-p`), follow-forks (`-f`), unrestricted tracing, syscall injection, trace of real credentials, debugging production jobs, sudo, setuid tracer, capability additions, ptrace_scope changes, seccomp/MAC-policy weakening or real system log browsing. Do not send arbitrary signals or use automatic SIGKILL escalation. Use trusted binaries only, not downloaded scripts, aliases, replacements or elevated wrappers. If policy rejects tracing, stop this live route and use §8. Do not try a different account or weaken policy to obtain a result.

| Cap | Requirement |
|---|---|
| Active target | One finite single-threaded synthetic `cat` at a time; wrapper and tracer are supervision/observation, not separate workload workers |
| Input | Roadmap's `small-fixture.txt`, 30 bytes including newline; absent path separately verified |
| Total workload data | At most 8 MiB; this lab uses only tiny text |
| Evidence | At most 8 MiB total, private, including raw traces; 512 KiB per generated command-output file guard on admitted GNU Bash |
| Free capacity | More than 64 MiB available and at least 64 free inodes (proposed conservative admission for evidence files); owner quota also checked |
| Duration | Tiny read, nominal under 3 s; GNU `timeout 5s` requests TERM, not a guarantee of death by five seconds |
| Trials | One negative test, one untraced warm-up, then at most three matched timing pairs; no concurrent workload or sampler |
| Sampling | Lab 01 baseline reused; one short inventory before/after; no high-frequency polling |
| Stop | Unknown owner, policy denial, missing utility, changed input, unexpected status, trace size/headroom problem, loss of responsiveness, resource pressure or incomplete child cleanup |

Do not perform timing experiments if the owner has not confirmed memory/cgroup/CPU headroom. For before/after observations repeat only the scoped baseline commands (`uptime`, `free -h`, `df -Pk .`, `df -Pi .`, `ps -p "$$" -o pid,ppid,stat,comm`) once after the last run; capture UTC, output and statuses privately, compare to baseline, and stop on abnormal pressure or capacity changes. A cap on output is not a cap on all physical allocation (metadata, copy-on-write and other users' writes may differ). If the filesystem reports unknown inode numbers, quota or allocation semantics, use the offline route. No workload is worth a policy exception. No real incident is being induced.

### 2.2 Required software and inventory

| Utility | Role and compatibility |
|---|---|
| GNU Bash | `time -p`, functions, `$?`, arrays, `ulimit`, private redirections; not a generic POSIX script |
| GNU coreutils | `cat`, `timeout`, `date`, `id`, `df`, `du`, `mktemp`, `mkdir`, `stat`, `sha256sum`, `rm`, `rmdir` |
| procps | `free`, `ps`, `uptime`; only own process or approved aggregate baseline |
| GNU grep, awk, cmp | Literal path selection, worksheet validation, byte equality |
| strace (optional) | Trusted installed release supporting `-o`, `-e trace=`, `-ttt`, `-T` and `--`; ordinary unprivileged execution |
| journalctl (not required live) | Interpret a pre-exported, authorized, sanitized journal excerpt or simulated Fixture C; no unrestricted journal collection |

Before executing the setup, check `type -a` and `command -v` for these programs, inspect actual version/help/manual (e.g. `strace -V`, `timeout --version`, `cat --version`), and confirm the binaries are the expected trusted distribution tools, not setuid/setgid or endowed with unauthorized capabilities. Record version, platform, scope and supported flags in your private admission record. If a package is missing, use Module 02's trusted package review separately with owner approval or take offline route. Do not silently switch syntax on a non-GNU system. Do not record all environment variables or command histories. In particular, no loader injection or unknown wrapper configuration may be active.

### 2.3 Evidence vocabulary

- **OBSERVED:** obtained in an admitted live run, with exact command, time window, environment, exit status, source and output.
- **SIMULATED:** invented teaching evidence (including original Fixture C); cannot prove execution or real host behavior.
- **ILLUSTRATIVE/CALCULATED:** example or arithmetic; specify underlying source and units. A calculation from simulated data remains simulated in provenance.
- **RECORDED:** real earlier observation with known provenance; not available merely because an example looks realistic.
- **HYPOTHESIS:** a proposed causal mechanism; **VERIFIED FINDING:** scoped conclusion supported by independent observations and a discriminating test.
- **PENDING/BLOCKED:** cannot measure or validate; never replace with zero or a success status.

## 3. Mechanism refresher and measurement contract

```text
Bash (private, UTC event log)
  | planned exact argv + start boundary
  v
GNU timeout -> strace (launch-only) -> owned cat (one input path)
                     |                    |
                     | syscall stops      | stdout / application stderr
                     v                    v
                 trace file          separate files
  | wrapper status + end boundary + Bash time
  v
  correlate by run ID, exact input, time window, outcome and scope
  | independently check file existence, digest and bytes
  v
  qualified finding, privacy review, cleanup
```

A system call requests a kernel operation. The library function used by an application can invoke one or more system calls, or perform work in user space. Linux tracing can observe syscall entry/return and signal events, subject to permissions and kernel support. An `openat` result is a nonnegative descriptor when successful; a displayed `-1 ENOENT` means failure and the named errno. `AT_FDCWD` says the relative pathname is resolved from the tracee's current working directory. A nonnegative returned FD (e.g. 3) belongs to that process at that instant; subsequent operations can close and reuse it. `close(3) = 0` is a successful close of that descriptor at that instant, not proof that all unrelated resources have been released. FD values and flags may differ by release.

| Evidence | Meaning | Not proof of |
|---|---|---|
| `openat(...,"./absent-fixture.txt",O_RDONLY) = -1 ENOENT` | Named path could not be resolved for this open | Which path component is absent in a general application; permission issue; hardware failure |
| `openat(...,"./small-fixture.txt",O_RDONLY) = 3` | Target open succeeded in this process | Bytes were correct, all subsequent calls succeeded |
| `close(3) = 0` | Descriptor closed | All descriptors closed, persistent data written |
| Startup library probe with ENOENT | One attempted path absent | Fatal startup error; later fallback may succeed |
| `+++ exited with 1 +++` | Trace records application exit 1 | Tracer itself never encountered any issue; root cause solely from status |
| `timeout` status 124 | Normally deadline expired (without preserve-status); could also be returned by wrapped command | Successful termination of every descendant |
| `cat` stderr | Application-level diagnostic | Kernel syscall chronology or independent path evidence |

An EACCES error could reflect mode bits, traversal, ACL or mandatory policy. ENOTDIR can mean an intermediate component is not a directory; ELOOP can mean excessive symlink resolution; EMFILE is a process descriptor-limit failure. Missing execution interpreter or dynamic loader may cause ENOENT despite an executable path existing (Lesson 39). Do not reproduce those errors by changing permissions or host policy in this lab. No device or kernel faults are deliberately created.

### 3.1 Trace options and clock semantics

| Option | Use and limits |
|---|---|
| `-o trace.txt` | Separate trace stream from command stderr. File may contain sensitive paths; do not share raw. |
| `-e trace=openat,close` | Only these syscall families are selected, plus normal trace markers/signals. Does not show reads, writes, execve or every path syscall. |
| `-ttt` | Absolute wall-clock epoch seconds with microseconds. Convert to UTC consistently; clock steps can change ordering. |
| `-T` | Observed duration of individual calls, in seconds by default. Includes effects of tracing and scheduling; not storage-device service latency. |
| `-- cat ./absent-fixture.txt` | End tracer options; launch new controlled command. Not attach to another process. |
| `timeout 5s` | Request TERM at deadline; 124 ordinarily deadline, 125 wrapper failure, 126 cannot invoke, 127 command missing; other statuses can be propagated. Never infer application errno from wrapper exit alone. |

The roadmap's core command is `timeout 5s strace -o trace.txt -e trace=openat,close -- cat ./absent-fixture.txt`. This lab adds `-ttt -T`, uses separate fresh paths for each trace and preserves streams. The trace wrapper generally propagates a normally exiting tracee's status; a tracer setup error can also be nonzero. Correlate the terminal trace record, stderr, path and positive control; if a trace is missing/truncated/denied or the timeout fires, mark the result blocked or incomplete. The filter does not capture `execve`; execution observations here are the launch boundary, normal exit and application evidence, with execution-specific syscall examples analyzed offline. On a platform that uses a different open syscall, target line may be absent; do not broaden the filter indiscriminately or pretend the required call occurred.

### 3.2 Timing and scope

| Measurement | Definition / unit |
|---|---|
| Command-start/end log | UTC ISO 8601 and wall-clock epoch seconds; bracket around wrapper invocation, not exact process entry/exit |
| Bash `time -p` real | Elapsed seconds of the whole timed pipeline/command scope, including wrapper, tracer (when present), child and startup |
| user / sys | CPU seconds in user/kernel mode for measured scope; not isolated tracee CPU time |
| Trace `-T` | Elapsed duration of selected syscall in seconds; cannot sum to full command runtime |
| Matched overhead | traced real minus untraced real, seconds; percentage relative to positive untraced duration |
| Sample count | Count of valid matched pairs, not number of syscalls; three is descriptive only |

Use the same input, output destinations type, environment, timeout, clock and resource conditions; change only observation mode. Traced runs write a trace file, which is part of observer cost. Warm-up is excluded from timing comparison; alternating order mitigates but does not remove cache/order effects. Tiny commands often round to `0.00` in `time -p`; report resolution limitation, not zero physical runtime, and do not enlarge the workload to obtain a prettier number. Bash CPU times can include wrapper/tracer activity and overlap; real minus CPU time is not a precise measure of disk wait. No claim about application p95, production throughput, PMU events or hardware speed from three tiny pairs.

## 4. Guided activity A — admission, input and baseline

Complete a private admission worksheet first: owner, date, VM/snapshot/console, ordinary account, authorized directory, scope, tools, limits, approved headroom, clock status, no unknown jobs, no credentials in paths, and recovery contact. Compare the corresponding Lab 01 baseline using the same VM and resource scope. The command block below is for an admitted fresh dedicated Bash shell only. Run in the approved root, not a personal directory; stop if any check fails. Do not use `set -e` for negative tests. Start Bash without inherited custom functions/aliases if necessary through the owner's approved method. Review the whole lab before beginning.

```bash
set +e
set +u
set -o pipefail
export LC_ALL=C TZ=UTC0
[[ $(id -u) =~ ^[1-9][0-9]*$ ]] || { printf 'Refusing root or unknown UID\n' >&2; exit 1; }
[[ -z $(jobs -p) ]] || { printf 'Existing jobs: stop\n' >&2; exit 1; }
for tool in cat timeout date id df du mktemp mkdir stat sha256sum rm rmdir free ps uptime grep awk cmp strace; do
  [[ $(type -t "$tool") == file ]] || { printf 'Missing/untrusted selection: %s\n' "$tool" >&2; exit 1; }
done
pwd -P || exit 1
df -Pk . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>65536)} END {exit !(NR==2 && ok)}' || exit 1
df -Pi . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>=64)} END {exit !(NR==2 && ok)}' || exit 1
free -h || exit 1
# Manual owner admission, version/flag review, quota/headroom and recovery plan precede this block.
umask 077
LAB=$(mktemp -d "$(pwd -P)/linux05.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir evidence || exit 1
printf 'synthetic performance fixture\n' > small-fixture.txt || exit 1
[[ -f small-fixture.txt && ! -L small-fixture.txt && ! -e absent-fixture.txt && ! -L absent-fixture.txt ]] || exit 1
sha256sum small-fixture.txt > evidence/input.sha256 || exit 1
stat -c 'type=%F bytes=%s mode=%a' small-fixture.txt > evidence/input.stat || exit 1
{
  date -u '+%Y-%m-%dT%H:%M:%S.%NZ' &&
  printf 'scope=admitted VM aggregate and private filesystem; target not started\n' &&
  uptime &&
  free -h &&
  df -Pk . &&
  df -Pi . &&
  ps -p "$$" -o pid,ppid,stat,comm
} > evidence/baseline.txt 2> evidence/baseline.err || exit 1
# Review baseline.err and outputs; do not continue if scope is unclear.
printf 'run_id\tmode\tpath\tphase\tutc\tepoch_s\tstatus\n' > evidence/events.tsv || exit 1
```

Write `evidence/admission.txt` manually with the admission record; do not include personal identifiers in any shared copy. `small-fixture.txt` contains 29 printable characters plus newline = 30 bytes. Confirm the `stat` result and input digest. If the path is unexpectedly occupied (including a dangling symlink), do not delete or replace it; stop and investigate in the private workspace. `df -Pk` shows KiB units and `df -Pi` inode counts; the guard deliberately refuses ambiguous multiline results. The baseline capture combines independent observations, not an atomic snapshot; verify individual outputs are present and plausible. Before every subsequent run, confirm VM responsiveness and owner limits again; no live run if unavailable. The setup creates no service, listener or background job.

## 5. Guided activity B — controlled negative and positive traces

### 5.1 Install the bounded runner in the current dedicated shell

The helper is a supplied shell function, not a general trace utility. It accepts only enumerated synthetic run IDs and modes; it never accepts arbitrary commands, paths or PIDs. It saves timing separately by redirecting the command's own stderr inside the timed group. Each execution uses a subshell soft file-size limit (`ulimit -S -f 512` in Bash non-POSIX mode, blocks of 1024 bytes); the parent limit is unchanged. Confirm Bash is in non-POSIX mode and the hard and inherited soft limits permit this value (do not raise a smaller inherited limit). If the guard is unavailable, do not execute. The ceiling applies per file, not cumulative storage; 8 MiB total requires a separate check and no retries in the same workspace. A signal or truncated output invalidates the trial. Do not run this helper from an unrelated shell or directory.

```bash
# Same dedicated Bash shell, after §4; verify non-POSIX mode with `shopt -oq posix`.
shopt -oq posix && { printf 'Requires Bash non-POSIX mode\n' >&2; exit 1; }
[[ $(pwd -P) == "$LAB" && -d evidence && ! -L evidence ]] || exit 1
run_case() {
  local run=$1 mode=$2 target prefix rc epoch utc bytes hard soft ext
  case "$run:$mode" in
    neg:trace) target=./absent-fixture.txt ;;
    warm:plain|p1:plain|p2:plain|p3:plain|t1:trace|t2:trace|t3:trace) target=./small-fixture.txt ;;
    *) printf 'Invalid run selection\n' >&2; return 1 ;;
  esac
  [[ $(id -u) =~ ^[1-9][0-9]*$ && $(pwd -P) == "$LAB" && -d evidence && ! -L evidence ]] || return 1
  [[ -f small-fixture.txt && ! -L small-fixture.txt && ! -e absent-fixture.txt && ! -L absent-fixture.txt ]] || return 1
  sha256sum --check --strict evidence/input.sha256 >/dev/null || return 1
  df -Pk . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>65536)} END {exit !(NR==2 && ok)}' || return 1
  df -Pi . | awk 'NR==2 {ok=($4 ~ /^[0-9]+$/ && $4>=64)} END {exit !(NR==2 && ok)}' || return 1
  bytes=$(du -sb -- evidence) || return 1
  [[ ${bytes%%$'\t'*} =~ ^[0-9]+$ ]] || return 1
  # Reserve >2 MiB of the 8 MiB evidence cap before a run (four 512 KiB outputs plus metadata).
  (( ${bytes%%$'\t'*} < 6*1024*1024 - 4096 )) || return 1
  hard=$(ulimit -H -f) || return 1
  if [[ $hard != unlimited ]]; then
    [[ $hard =~ ^[0-9]+$ ]] && (( hard >= 512 )) || return 1
  fi
  soft=$(ulimit -S -f) || return 1
  if [[ $soft != unlimited ]]; then
    [[ $soft =~ ^[0-9]+$ ]] && (( soft >= 512 )) || return 1
  fi
  prefix=evidence/$run
  for ext in command trace stdout stderr time status; do
    [[ ! -e $prefix.$ext && ! -L $prefix.$ext ]] || return 1
  done
  local -a argv
  if [[ $mode == trace ]]; then
    argv=(timeout 5s strace -ttt -T -o "$prefix.trace" -e trace=openat,close -- cat "$target")
  else
    argv=(timeout 5s cat "$target")
  fi
  printf '%q ' "${argv[@]}" > "$prefix.command" || return 1
  printf '\n' >> "$prefix.command" || return 1
  epoch=$(date -u '+%s.%N') || return 1
  utc=$(date -u -d "@$epoch" '+%Y-%m-%dT%H:%M:%S.%NZ') || return 1
  printf '%s\t%s\t%s\tstart\t%s\t%s\t-\n' "$run" "$mode" "$target" "$utc" "$epoch" >> evidence/events.tsv || return 1
  { time -p ( ulimit -S -f 512 || exit 125; exec "${argv[@]}" ) > "$prefix.stdout" 2> "$prefix.stderr"; rc=$?; } 2> "$prefix.time"
  printf '%s\n' "$rc" > "$prefix.status" || return 1
  epoch=$(date -u '+%s.%N') || return 1
  utc=$(date -u -d "@$epoch" '+%Y-%m-%dT%H:%M:%S.%NZ') || return 1
  printf '%s\t%s\t%s\tend\t%s\t%s\t%s\n' "$run" "$mode" "$target" "$utc" "$epoch" "$rc" >> evidence/events.tsv || return 1
  bytes=$(du -sb -- evidence) || return 1
  [[ ${bytes%%$'\t'*} =~ ^[0-9]+$ ]] && (( ${bytes%%$'\t'*} <= 8*1024*1024 )) || return 1
  printf 'Captured %s wrapper_status=%s; inspect before next run\n' "$run" "$rc"
}
```

Why `exec` inside the limited subshell? It replaces that shell with the bounded command and preserves the child-local limit. The foreground parent waits for the command chain; no long-running background worker is intentionally created. `run_case` returning zero means it recorded evidence, **not** that `cat` succeeded. The `time` file may contain timing and shell-level diagnostics; inspect before interpreting. `date -d @...` uses the same wall-clock reading for UTC and epoch. This bracket contains execution and wrapper/collection overhead, and clock adjustments can invalidate chronology. Capture exact executed command with `%q`, not a guessed description. `du -sb` checks apparent evidence bytes, not a complete allocation or quota guarantee; manual headroom checks remain required. Do not edit a failing run into a success.

### 5.2 Negative test (one run)

```bash
run_case neg trace || exit 1
cat evidence/neg.status evidence/neg.stderr evidence/neg.time
# Narrow literal matching; grep 1 = no selected line; >1 = grep error.
grep -F -- '"./absent-fixture.txt"' evidence/neg.trace
selection_status=$?
printf 'selection_status=%s\n' "$selection_status"
```

Expected (ILLUSTRATIVE, not a live transcript): wrapper status 1 from ordinary `cat` missing file, empty stdout, stderr mentioning the missing fixture; selected syscall has `-1 ENOENT`; terminal record indicates normal exit 1. The exact text depends on the release. Check that the selected call is `openat` with the target and no creation flag. Check `[[ ! -e absent-fixture.txt && ! -L absent-fixture.txt ]]` separately; check parent is the private directory. Inspect the whole tiny trace privately within the output cap for terminal record and startup probes. If the trace is absent, unsupported, denied, incomplete, contains unexpected paths/data, or has unexpected return/exit status (including 124), stop the live route; do not continue to another traced command. If no relevant syscall line, the evidence is insufficient even if stderr says “No such file”. Do not suppress failure status or turn the deliberate negative case into a live success by creating the absent file.

Example of a target call and unrelated probe (SIMULATED; `-ttt -T` format):

```text
1767261600.001000 openat(AT_FDCWD, "/synthetic/optional-library.so", O_RDONLY|O_CLOEXEC) = -1 ENOENT (No such file or directory) <0.000020>
1767261600.001050 openat(AT_FDCWD, "/synthetic/fallback-library.so", O_RDONLY|O_CLOEXEC) = 3 <0.000025>
1767261600.001090 close(3) = 0 <0.000010>
1767261600.002000 openat(AT_FDCWD, "./absent-fixture.txt", O_RDONLY) = -1 ENOENT (No such file or directory) <0.000018>
1767261600.002500 +++ exited with 1 +++
```

The first failure is not sufficient to explain the command outcome: a subsequent fallback opens successfully. The target-specific failure plus stderr, status, path check and later positive control is the discriminating evidence. These imaginary library paths illustrate fallback, not a claim that this installed `cat` probes those locations. No execution syscall was captured by this filter.

### 5.3 Positive control and timing sequence

Keep `absent-fixture.txt` absent; select the existing known input instead. Warm up untraced then use the first pair as the positive trace. No further run until each previous result has been checked. Execute the following sequence one line at a time (not as an unattended batch). Use §5.4 between every run. Skip remaining trials if any validation fails. The second pair reverses order; third returns to original order. Each pair measures the same known file. No concurrent collector.

```bash
run_case warm plain || exit 1
# Inspect warm status, stderr, bytes, time and no remaining child before continuing.
run_case p1 plain || exit 1
# Inspect p1 before t1.
run_case t1 trace || exit 1
# Positive control: inspect t1 selected syscall, terminal record, exact bytes and status.
run_case t2 trace || exit 1
# Inspect t2 before p2.
run_case p2 plain || exit 1
# Inspect p2 before p3.
run_case p3 plain || exit 1
# Inspect p3 before t3.
run_case t3 trace || exit 1
```

The known-file path, not privilege or permission, is the one changed factor between negative and positive traced tests. The positive test should open the target (FD could be 3 or another number), return correct bytes, show normal exit 0 and typically close the target descriptor. If the close is filtered/missing, do not assert the exact close event. The status alone is not sufficient. The timing comparison changes only tracing mode between same-input pairs. `warm` is not a timing sample.

### 5.4 Independent per-run verification

Use the relevant block after each successful recording, substituting only a listed run ID in the first assignment. Inspect the trace privately when present. Do not treat `grep` exit 0 as application success.

```bash
run=t1  # choose only the just-recorded positive run: warm, p1, p2, p3, t1, t2, t3
case "$run" in warm|p1|p2|p3|t1|t2|t3) ;; *) exit 1 ;; esac
[[ $(pwd -P) == "$LAB" && -d evidence && ! -L evidence ]] || exit 1
[[ $(cat "evidence/$run.status") == 0 && ! -s "evidence/$run.stderr" ]] || exit 1
cmp -- small-fixture.txt "evidence/$run.stdout" || exit 1
sha256sum --check --strict evidence/input.sha256 || exit 1
cat "evidence/$run.time" || exit 1
case "$run" in
  t1|t2|t3)
    grep -F -- '"./small-fixture.txt"' "evidence/$run.trace" || exit 1
    grep -F -- '+++ exited with 0 +++' "evidence/$run.trace" || exit 1
    ;;
esac
jobs -l
ps -p "$$" -o pid,ppid,stat,comm
```

For each positive trace, manually confirm the target `openat` returned nonnegative FD, not merely a matched string. Track FD reuse and intervening calls when interpreting a `close`. Check trace has no truncation or unexpected signal/diagnostics; do not scan another process. Foreground completion and an empty shell job table support cleanup but do not guarantee absence of detached descendants after abnormal wrapper failure. The admitted `cat` fixture is finite and not designed to fork. On abnormal termination or unknown descendant state, stop, use console/owner inspection under Lab 03 rules, never kill a guessed PID. No subsequent timing trial until cleanup is confirmed. If a trace contains a sensitive identifier, keep it private, halt sharing and follow owner retention instructions; do not copy it into a report.

## 6. Guided activity C — observer overhead and interpretation

Create `timing-summary.tsv` manually from the verified `p1/t1`, `p2/t2`, `p3/t3` files. Header: `pair plain_real_s trace_real_s plain_user_s plain_sys_s trace_user_s trace_sys_s outcome` separated by tabs. Retain exact raw `time -p` outputs. Require three real/user/sys rows in each time file with finite nonnegative seconds; unexpected lines are invalid pending inspection. `outcome=valid` only when both outputs and statuses meet the contract, clocks stable, no timeout or errors, comparable workload/limits. Preserve invalid runs separately; do not replace them with invented times. Report valid count and pair order. If fewer than three valid pairs, report what is available with limitations; no retries in the same experiment. If plain real is rounded to zero, relative overhead is unavailable for that pair; report resolution limitation.

### 6.1 Worked comparison (ILLUSTRATIVE, not measured)

| Pair | Plain real (s) | Traced real (s) | Absolute delta (s) | Relative delta |
|---|---:|---:|---:|---:|
| 1 | 0.02 | 0.04 | 0.02 | 100% |
| 2 | 0.03 | 0.05 | 0.02 | 66.67% |
| 3 | 0.02 | 0.03 | 0.01 | 50% |

Absolute overhead per pair = traced real − plain real. Relative overhead = delta / plain real × 100%. Median paired delta = 0.02 s, range 0.01–0.02 s. Median paired relative delta = 66.67%; median plain = 0.02 s and median traced = 0.04 s. Ratio of those medians = 2; that is not the median paired ratio (1.6667). Report which statistic you use. A 0.02 s difference is 20 ms; it is only two increments of the hundredth-second displayed resolution. A traced duration shorter than plain can occur due to noise/order; retain negative deltas if otherwise valid and avoid claiming tracing speeds up the kernel. Do not pool invalid and valid measurements. CPU times from this wrapper comparison include observer work; a `-T` duration of 0.000018 s = 18 microseconds is an observed call duration in the simulated example, not I/O device latency.

If a hypothetical recurring task costs ₹20 per VM-hour, an illustrative additional 0.02 s on 1,000 sequential non-overlapped executions would add 20 seconds or 0.00556 VM-hours, corresponding to ₹0.11 at continuous prorating. Real billing granularity, shared usage, observer writes and concurrency can invalidate this simplistic estimate. The main cost of tracing can be privacy, operational disruption and engineer time, not compute charges. No extrapolation from this lab to real ML training, inference or billing is justified.

### 6.2 What not to conclude

A successful positive read is not a disk benchmark: Linux may satisfy it from cache. A long `openat` duration alone is not proof of a failed storage device. A trace observes only the selected calls, not all work; elapsed time minus traced-call sum is not automatically CPU or I/O wait. A higher `sys` time is compatible with extra tracer operations, not proof the tracee became less efficient. Use perf only as a conceptual alternative from Lesson 22; no actual PMU measurement here. Choose the smallest observation necessary for the question and disable tracing when done.

## 7. Guided activity D — correlate logs, trace and independent observations

For every run read `evidence/events.tsv` and the corresponding command, status, stdout, stderr, timing, and trace (if collected). Extract only selected synthetic target records after manual inspection. Avoid a full system log dump. Assign a lab run ID, known command and target, scope and wall-clock interval to each evidence item. The trace entry time should ordinarily fall between the logged start/end for its own run; allow documented precision and clock-step limitations. Trace records use epoch seconds; normalize via `date -u -d @...` on a trusted GNU date. For example, 1767261600 seconds is 2026-01-01T10:00:00Z; 1767261600.002000 is 2 ms later. In the example in §5.2, the target open entry at .002000 precedes the exit marker at .002500 by 0.5 ms; this interval is not total command runtime or exact time of application stderr emission.

If using a real authorized prior export of a dedicated synthetic unit's journal, record the exporter, VM/boot, unit/invocation, time window, date, exact filter and permissions; inspect only a short sanitized excerpt provided by the owner, never collect other users' logs. A bounded export concept is `journalctl -b -u lab-perf.service --utc --since ... --until ... -n 20 --no-pager` with actual admitted UTC bounds substituted by the owner; this is **not an instruction to execute it in this lab**. Unit and current boot alone may span multiple invocations; the owner must verify the relevant invocation. Missing log rows can reflect retention, filtering, buffering or permissions. Do not browse kernel logs or perform service actions to fill gaps. For this lab, the supplied Fixture C below meets the system-log reasoning component offline. Real journal collection and recovery belong to Lab 07 and Lab 08.

### 7.1 Hypothesis worksheet (guided)

| Hypothesis | Prediction | Discriminating evidence | Decision |
|---|---|---|---|
| H1: target missing | Target-specific ENOENT, independent path absent; known-file control succeeds | Exact path/working directory, target trace, status, independent bytes | Supported only if all agree in this run |
| H2: access restriction | Target-specific EACCES or policy diagnostic, path may exist | Authorized path/identity inspection; no permission modification | Not supported by controlled absent-path trace alone |
| H3: tracer failure | Trace setup error, no trustworthy terminal/target evidence | Tool status, stderr, complete trace vs expected outcome | Mark live trace blocked; use offline route |
| H4: incidental startup probe | ENOENT on unrelated probe, later fallback succeeds | Exact path, sequence, successful target and contract | Do not diagnose failure from this probe |

A useful finding states the affected operation, identity, scope, evidence, alternative explanation and remaining uncertainty. For the controlled negative case, “The required synthetic relative path is absent in the recorded workspace; the owned command failed its target open with ENOENT and exited nonzero. The known-good input passed an otherwise comparable read with exact output. This supports the missing-path explanation for this test, not a general production root cause.” Use that form only if the evidence was actually observed, else prefix SIMULATED. A later success after a path correction is useful causal evidence; it does not prove every prerequisite or prevention gap in a real incident.

## 8. Offline alternative and representative failures

Use this route if any live gate fails or no compatible tracer is available. Everything below is SIMULATED unless explicitly labeled CALCULATED. No permission change, attach, service mutation or actual execution is required. Create an offline report in a permitted private workspace or answer manually. Retain `live_trace=PENDING/BLOCKED` and reason. Do not fabricate a trace, timing or checksum from a command you did not run.

### 8.1 Original roadmap Fixture C — failed service and hardware evidence (SIMULATED)

```text
2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors
```

`P` is symbolic. These are invented observations; actual unit state, status and journal syntax must be checked. A competing branch: if a verified owned listener is already bound and a synthetic second service produces `EADDRINUSE`, investigate port conflict instead of assuming bad path. For hardware awareness, a different hypothetical kernel message reports an I/O timeout while a checkpoint stalls; SMART media error counters rise from 0 to 4. That supports escalation and backup verification, not a proven root cause or instruction to repair the drive. An illustrative thermal reading 75°C without model limit or throttle evidence is not proof of throttling. Trace fallback (invented): `openat(AT_FDCWD, "./absent-fixture.txt", O_RDONLY) = -1 ENOENT`. It is not an actual strace observation.

Guided reasoning: the configuration change precedes exit by 1 s; client refusal follows exit by 1 s. Path check and missing-input message support missing required input; no listener at the time of the inventory is consistent with startup failure, but does not alone prove why. Restoration occurs 8 s after first refusal, and independently successful checks occur 13 s after refusal, 5 s after restoration and 4 s after successful service result. These are event intervals, not exact outage duration. The trace fallback has no timestamp or process identity; it illustrates the mechanism but cannot be asserted as an observed syscall from the same service invocation. A hypothetical competing bind failure requires independent socket/owner evidence. The five simulated checks establish only that simulated test window and not long-term production stability. No actual port, drive or service is touched.

### 8.2 Additional simulated scenarios (guided analysis)

| Scenario | Evidence | Reasoning and safe next step |
|---|---|---|
| B — benign fallback | Startup optional path ENOENT; fallback succeeds; target opens, status 0, correct bytes | Do not alert on every ENOENT. Correlate with target contract. |
| C — access denied | Target `openat` returns EACCES; app stderr permission denied; path exists | Inspect effective identity, parent traversal and authorized policy evidence; no chmod 777 or policy bypass. |
| D — execution boundary | Hypothetical `execve("./tool",...) = -1 ENOENT`, known executable pathname exists | Inspect interpreter/loader and path via Lesson 39, not blindly replace binary. This syscall is outside live filter. |
| E — tracer denied | `strace` stderr reports permission failure, wrapper status 1, no completed target trace | Cannot distinguish target outcome from setup failure; stop live route. |
| F — ambiguous time | Start 10:00:06, end 10:00:05 after a clock adjustment; trace displays epoch times | Record clock anomaly; use monotonic elapsed measure if available, do not force chronological ordering across clocks. |
| G — timeout | Wrapper returns 124, trace incomplete, no verified target exit | Deadline/termination not equivalent to successful cleanup. Escalate to owner; no repeated signal or broader trace. |

### 8.3 Offline timeline worksheet validator

This validator is supplied for a **curated, sanitized** worksheet, not raw `strace` syntax or arbitrary logs. Create `timeline.tsv` with this exact header (tabs) and three rows in order: negative, positive, corroborating service fixture. The row fields represent role, provenance, start/end epoch seconds (decimal), normal wrapper status (or `-` for service fixture), target result and output contract. Do not use it to claim observed results: the `SIMULATED` label is mandatory in this offline worksheet. A passing schema does not prove causal reasoning, time-source alignment or provenance. Epoch values in this sample are synthetic; the original Fixture C trace fallback has no actual time. The service row brackets simulated change and independent check, not the trace invocation. The separate scopes need not overlap.

```text
role	provenance	start_s	end_s	status	target_result	contract
negative	SIMULATED	1767261600.000000	1767261600.003000	1	ENOENT	failed
positive	SIMULATED	1767261601.000000	1767261601.003000	0	OPEN_OK	passed
service	SIMULATED	1767261605.000000	1767261620.000000	-	NO_TRACE	passed
```

The fields in the example are separated by literal tabs; preserve them in your editor. Copy the following into `validate-timeline.awk` in a private offline workspace. It checks exact roles, required fields and expected categories; no generated evidence from live processes is needed. It intentionally rejects unknown or partial rows for this fully simulated exercise. Real ambiguous evidence remains valid to retain, but should not be squeezed into these categories.

```awk
BEGIN { FS="\t"; OFS="\t"; ok=1 }
NR==1 {
  if ($0 != "role\tprovenance\tstart_s\tend_s\tstatus\ttarget_result\tcontract") ok=0
  next
}
{
  if (NF!=7 || $2!="SIMULATED" || $3 !~ /^[0-9]+([.][0-9]+)?$/ || $4 !~ /^[0-9]+([.][0-9]+)?$/ || ($4+0)<($3+0)) ok=0
  if (NR==2 && !($1=="negative" && $5=="1" && $6=="ENOENT" && $7=="failed")) ok=0
  if (NR==3 && !($1=="positive" && $5=="0" && $6=="OPEN_OK" && $7=="passed")) ok=0
  if (NR==4 && !($1=="service" && $5=="-" && $6=="NO_TRACE" && $7=="passed")) ok=0
  if (NR>4) ok=0
}
END { if (NR!=4 || !ok) exit 1; print "SIMULATED worksheet schema passed" }
```

```bash
# In an admitted private offline workspace containing only your synthetic worksheet and validator.
awk -f validate-timeline.awk timeline.tsv
rc=$?
printf 'schema_status=%s\n' "$rc"
```

Expected valid status 0; malformed, reordered, mislabeled or missing rows status 1. Independently compare all fields to the example and recompute service interval 15 s, negative and positive window 0.003 s (3 ms each). Numeric AWK comparison uses floating point, so do not use this simple validator for exact nanosecond ordering or arbitrary huge values; limit input to the small supplied worksheet. This checks only categories and within-row chronology, not whether these are trustworthy source events or all same incident. Try an independent invalid row and confirm rejection without changing the original evidence.

## 9. Troubleshooting and decision guide

| Symptom | Likely alternatives | Next bounded check / decision |
|---|---|---|
| `strace` command missing | Utility absent, PATH or binary-selection problem | Trusted version review or offline; no automatic installation |
| Operation not permitted | Ptrace/security policy, tracer setup issue | Preserve stderr, stop live route; do not bypass |
| Empty trace file | Failed tracer setup, unsupported call, output error | Check status and trace stderr; do not report no syscall activity |
| Target pathname is unexpectedly present | Workspace not fresh, wrong directory or intervening change | Stop; inspect ownership without removing unknown file |
| Trace contains ENOENT but application succeeds | Optional lookup or successful fallback | Check target-specific call and output contract; do not count every errno as a fatal failure |
| Positive trace exit 0 but output differs | Wrong input, changed bytes, capture failure | Check original hash, command and cmp; no accepted timing sample |
| `grep` returns 1 | No literal match (possibly different syscall/format) | Record absent selected evidence; check allowed local documentation, no broad trace |
| `grep` returns >1 | File/read/usage error | Preserve diagnostic; not equivalent to zero matches |
| Timing file has extra diagnostics | Shell signal/status anomaly, redirection or wrapper error | Exclude run pending explanation |
| Plain time `0.00` | Coarse printed resolution | Relative overhead N/A; retain raw and do not scale workload |
| Time ordering conflicts | Clock step, timezone mismatch, unrelated invocation | Normalize timestamps, check source and interval; preserve uncertainty |
| Deadline or partial output | Timeout, blocked operation, file-size cap, resource pressure | Stop and verify all owned children; escalate if uncertain |

The workflow is intentionally narrow: if the error cannot be reproduced with the tiny synthetic input, the lab outcome is bounded uncertainty, not permission to trace a real service. A real training worker may have configuration, credentials, dataset metadata and process arguments that cannot be safely recorded; request a sanitized reproduction and appropriate operational authorization instead.

## 10. Independent practice — no complete solutions provided

Attempt after completing guided work or its offline route. Record predictions before reviewing results. If live tracing is blocked, all new cases can be solved as paper/fixture exercises and labeled SIMULATED; do not repeat the live experiment beyond the owner-approved budget. For live replay obtain a fresh approved workspace and a separate budget; the same limits apply, with no more than three matched pairs per experiment.

1. **Fresh negative/positive test:** Design a fresh synthetic input and a distinct missing relative path. Write the precise command, predicted syscall, expected wrapper status and byte contract. Explain how you would distinguish target failure from missing tracer, and how to confirm the path is absent without following a dangling symlink. For live replay adapt only the fixed safe target names and inspect your revised runner before use.
2. **Benign error versus required error:** A simulated trace shows an `openat` ENOENT on `/synthetic/cache/index`, a successful open of `/synthetic/default/index`, and later `openat` EACCES for `./input.txt`. Exit 1 follows. Design two competing explanations; identify additional independent checks needed to assign causality. Do not change permissions.
3. **Executable boundary:** A simulated shell prints “cannot execute: required file not found”; `stat` of a synthetic executable succeeds. An authorized prior trace records `execve` returning ENOENT. Describe why the lab's `openat,close` filter is inadequate for establishing the execution mechanism and propose a safe offline investigation plan.
4. **Time alignment:** A command begins at 1767261700.120000 and finishes at 1767261700.160000. Target syscall entry occurs at 1767261700.130000 with duration 0.000250 s; unrelated unit log has 10:01:40.131Z. Calculate wrapper bracket and syscall interval, convert to UTC, identify the missing correlation fields, and decide whether the unit log can be attributed to the same invocation.
5. **Observation cost:** Use new illustrative pairs (plain/traced seconds): 0.04/0.07, 0.05/0.06, 0.00/0.03. Assume the third plain value rounded to zero. Compute all valid absolute and relative deltas, state denominators and valid counts, describe the effect of the third pair on interpretation, and list two threats to comparability.
6. **Status ambiguity:** Three records: wrapper 1 with missing-file stderr but no trace; wrapper 124 with partial trace; wrapper 0 with matching stdout but no target syscall line. Classify what is verified, missing and blocked for each. State a safe next action for each, without broad tracing or re-running a denied operation.
7. **Evidence integrity and privacy:** Design a sanitized report from a simulated trace with a full path containing an account name, an application token in stderr and an unrelated log line. Show the fields to omit or replace, how to preserve order and provenance, and how to make the raw-retention and sanitized-hash boundaries clear. Do not use real secrets in the exercise.
8. **Incident handoff:** A simulated inference process cannot open a configuration input, returns status 1, and clients report connection failure. A later controlled check passes but tail latency rises. Create a one-page incident timeline, competing hypotheses, permitted discriminating test, functional and performance recovery gates, an uncertainty statement and a follow-up owner. Reuse lessons 41, 43, 45 and 46 without claiming complete recovery.

Graduated hints (not answers): identify exactly which operation is selected; distinguish process identity from timestamps; isolate a single changed variable; require a positive control; check the denominator and resolution; use the existing permission boundary as a stop condition. Only consult the guided examples after attempting each task. Assess yourself against §12 rather than comparing outputs mechanically.

## 11. Deliverables, independent verification and cleanup

### 11.1 Evidence contract

Create these private learner artifacts (not new curriculum project files). Use your admitted workspace; do not put raw trace files into a shared repository. If offline, produce the same conceptual artifacts with simulated labels and mark live raw files unavailable. A hash proves byte equality with a previously recorded digest, not authenticity, authorization, provenance or correct interpretation. Use the manifest to detect changes, not to certify an experiment by itself.

| Deliverable | Minimum contents |
|---|---|
| `evidence/admission.txt` | Approved scope, owner, VM, account role, versions, resource caps, recovery plan, live/offline route |
| `evidence/baseline.txt`, `baseline.err` | Timestamped scoped observations, original outputs/diagnostics, comparison to Lab 01 |
| `evidence/input.sha256`, `input.stat` | Original synthetic input digest, size, mode and file type |
| `evidence/events.tsv` | Run ID, mode, target, phase, UTC, epoch seconds, wrapper status |
| `evidence/<run>.command`, `.stdout`, `.stderr`, `.time`, `.status` | Separate exact command, output and outcomes for negative and positive runs |
| `evidence/<run>.trace` | Private bounded trace if permitted; otherwise explicitly absent |
| `timeline.tsv`, `validate-timeline.awk` | Offline synthetic worksheet, isolated schema validation outcome |
| `timing-summary.tsv` | Valid and invalid pairs, raw references, real/user/sys and observer-cost summary |
| `analysis.md` | Selected sanitized trace or labeled fixture, scope, hypothesis table, exact path test, comparison, chronology and limitations |
| `replay.md` | Exact safe steps, tool versions, expected contract, independent checks, environment and stop conditions |
| `cleanup.txt` | Resource release, retained evidence, deleted known files, original input integrity and unresolved issues |
| `manifest.sha256` | Digest of the final sanitized report bundle (created after completing it) |

Record in `analysis.md` for each selected event: run/invocation identity, evidence label, timestamp and clock basis, exact synthetic target (or redacted stable alias), operation/return, application message, status, independent verification and finding. For a redaction, preserve consistent aliases; do not edit raw records silently. Do not publish full path, hostname, PID if identifying, service invocation ID, raw environment, library search path, or credentials. Timestamps may also be sensitive; use consistent relative offsets with documented anchor removal for a shared copy. Keep raw files private under owner retention policy; if sensitive data was accidentally collected, stop sharing and escalate under the approved incident process. Do not copy raw traces into an AI chat or issue tracker.

### 11.2 Independent verification checklist

- Compare the negative target and working directory to the absent-path check; inspect target-specific return and terminal record and confirm independent stderr/status. Check the absence before and after, including dangling symlinks.
- Compare the positive output to the original file using `cmp`; verify original SHA-256 manifest and exact byte count, not simply exit status 0.
- Verify each captured timing file with a separate inspection; recompute a paired delta, median and range independently; explicitly mark unresolved resolution or invalid pairs.
- Reconstruct the event timeline from epoch and UTC, verify run IDs and time windows, and distinguish trace entry time, completion marker, wrapper return and service-log time. Inspect all source classes rather than inferring one from another.
- Have a reviewer repeat the negative/positive reasoning with fresh supplied offline rows or an independently admitted fresh live run. No live replay claim if it was not performed. Schema tests and checksums support evidence integrity but are not independent live execution.
- Demonstrate the difference between a denied tracer and a traced application failure. Retain failure evidence; do not fill missing traces with simulated values under the OBSERVED label.

### 11.3 Stopping, rollback and resource release

No system settings are changed. Rollback is return to the original private workspace state and no remaining owned target, tracer or wrapper. The absent path is never created. On normal completion the foreground chain should have exited; verify `jobs -l`, own recorded process scope, trace terminal record and exit status. An empty job table is not conclusive after abnormal execution. On timeout, interrupted wrapper, unknown child state or unresponsive VM, stop further commands; use owner-approved console recovery and Lab 03 exact identity/reaping workflow, never signal unrelated processes. Escalate if the owner cannot establish release. No repeated automatic signal or forced kill is prescribed. On the offline route do not claim a live resource was released; mark not run.

Before cleanup verify original input digest. Decide which raw artifacts must be retained privately. Manually create a sanitized report in a separate approved private location; review it line by line and ensure it contains only safe synthetic labels. For an example integrity check, from the sanitized report directory (after inspecting the exact names, no symlinks), run the following only for files you created and intend to retain:

```bash
# In the separately admitted sanitized report directory, after finalizing both files.
[[ $(id -u) =~ ^[1-9][0-9]*$ ]] || exit 1
[[ -f analysis.md && ! -L analysis.md && -f replay.md && ! -L replay.md ]] || exit 1
[[ ! -e manifest.sha256 && ! -L manifest.sha256 ]] || exit 1
sha256sum analysis.md replay.md > manifest.sha256 || exit 1
sha256sum --check --strict manifest.sha256 || exit 1
```

Include additional final sanitized deliverables by explicitly listing each known filename in the manifest command when generating it; do not include the manifest itself. This example covers only two report files. Do not claim coverage of other files. Record where the manifest applies. Retention policy may require private raw evidence to remain; preserve it rather than deleting it to make the lab look clean.

When the owner has approved deletion of the synthetic input after retention, use the following narrow procedure in the original live workspace only. The evidence directory remains intentionally retained. Verify no owned child is active and the absence contract is still satisfied first. If retaining the input for replay, skip removal and document it. Do not execute the live cleanup on an offline worksheet.

```bash
[[ $(id -u) =~ ^[1-9][0-9]*$ && -n $LAB && $(pwd -P) == "$LAB" ]] || exit 1
[[ -d evidence && ! -L evidence && -f small-fixture.txt && ! -L small-fixture.txt && ! -e absent-fixture.txt && ! -L absent-fixture.txt ]] || exit 1
[[ -z $(jobs -p) ]] || exit 1
sha256sum --check --strict evidence/input.sha256 || exit 1
# Proceed only after manual confirmation of ownership, child release and retention.
rm -- small-fixture.txt || exit 1
[[ ! -e small-fixture.txt && ! -L small-fixture.txt ]] || exit 1
printf 'Input removed; evidence retained privately; absent target not created.\n'
```

No recursive removal, glob deletion, or clearing system logs. Later, if private raw retention ends, inspect and remove individually only the known created evidence files with explicit names, then use `rmdir -- evidence` and `rmdir -- "$LAB"` from its verified parent only when empty. Unknown entries or failed removal require investigation; do not force deletion. Write `cleanup.txt` before finalizing the sanitized bundle. Record final verification results honestly: retained directory is acceptable; uncertain child state means cleanup pending. No required free-space delta for a tiny file.

## 12. Laboratory acceptance criteria and mastery verification

### 12.1 Acceptance gates

| Gate | Required evidence | Offline disposition |
|---|---|---|
| G1 — admission | Approved non-root VM, exact tool/flag/version, scope, headroom, permission and stop plan | Live pending; offline permitted |
| G2 — negative control | Absent path, target-specific ENOENT, normal app exit marker, wrapper status, stderr and empty stdout agree | Simulated trace interpretation only |
| G3 — positive control | Existing regular file, successful target open, normal exit 0, exact bytes and unchanged input digest | Simulated reasoning; live pending |
| G4 — log correlation | Normalized time window, run/invocation identity, separate source provenance and qualified causality | Fixture C timeline accepted conceptually |
| G5 — overhead | Three matched pairs (or documented valid count and reason), fixed work, independent math, no unsupported extrapolation | Illustrative computation accepted, live pending |
| G6 — evidence integrity | Source labels, exact commands/status, schema check, sanitized selected evidence, scoped manifest | Offline worksheet and sanitized report can be assessed |
| G7 — safety and cleanup | No unauthorized access, complete child release, no lingering collectors, verified input integrity and retention record | Live cleanup not run |
| G8 — independence | Fresh scenario/replay and defensible findings without copying the guided answer | Offline replay demonstrates reasoning only |

Any missing authorization, evidence fabrication, unsafe process targeting, policy weakening, exposure of secrets or unresolved resource-release condition is a blocking safety/evidence issue. Do not compensate for it with a higher score elsewhere. Record each gate as demonstrated, pending, blocked or failed with supporting artifact; no automatic mastery based on file completion. A complete offline report may pass conceptual gates while leaving live gates pending. No GPU or paid service requirement. A partial timing sample does not prove the three-trial objective; it can demonstrate honest limitations.

### 12.2 Mastery questions (answer independently)

1. Explain how launch-only tracing differs from attaching to a running service, including authorization and process relationships.
2. Why can the tracer's nonzero status be ambiguous? What evidence separates a normal tracee exit from tracer failure or timeout?
3. How can two identical ENOENT names represent different diagnostic significance?
4. Which information is unavailable from the selected filter? Why is `-T` duration not storage service time?
5. What is needed to correlate a trace line with a journal line across processes and clocks?
6. Why must a positive control test exact bytes? What does SHA-256 not establish?
7. How can a tracing overhead comparison be biased by cache, order, time resolution or wrapper overhead?
8. Describe the stop and cleanup procedure if the timeout returns but a child state is unknown.

Explain the answers in your own words, then demonstrate the relevant evidence rather than memorize flags. If a live gate remains blocked, record a remediation plan for access to an admitted environment; do not bypass the gate. Revisit [Lesson 45 — incident triage](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) and [Lesson 46 — safe recovery](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) for incomplete reasoning or cleanup. The method transfers to [Lab 07 — failed service and port conflict](07-troubleshoot-failed-service-and-port-conflict.md), [Lab 08 — timeline and remediation](08-build-incident-timeline-and-validate-remediation.md) and [Project 03 — inference incident response](../Projects/03-ai-inference-host-incident-response-and-performance-report.md). These downstream files are curriculum targets, not proof of completed prerequisites. Do not proceed to the next live exercise until the applicable admission and mastery requirements are established.
