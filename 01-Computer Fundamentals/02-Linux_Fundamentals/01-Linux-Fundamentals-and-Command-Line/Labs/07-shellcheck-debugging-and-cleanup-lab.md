# Lab 07 — ShellCheck, Debugging and Cleanup

**Curriculum:** Computer Fundamentals → Linux Fundamentals → Linux Fundamentals and Command Line → Labs. **Scheduled file:** 50/62. **Version:** 1.0, reviewed candidate.

## 1. Mission and learning objectives

A batch job can finish with status zero while its producer has failed, a script can parse while its arguments are wrong, and a successful computation can still leave temporary resources behind. Your assignment is to turn a small, intentionally defective local runner into a bounded, observable, failure-aware runner. This is a practical integration of lessons 38–42, not a production scheduler, a security sandbox, or a complete testing framework. Use only the synthetic files supplied here.

On completion you should be able to reproduce a defect, distinguish parsing from static analysis and execution, trace a harmless command, verify both pipeline stages, handle acquisition and release failures, preserve the primary status, check bytes independently, and explain a portability decision. These capabilities transfer to data ingestion, ML dataset preparation, deployment wrappers and CI verification: a downstream success does not certify upstream data, and a log saying “success” is not a verified result.

Suggested guided practice: 100–150 minutes; independent work: 60–90 minutes; evidence review: 20–30 minutes. No network, GPU or paid resources are needed. ShellCheck is required for the live analyzer portion of mastery; if absent, mark that portion pending and continue with the other activities.

## 2. Prerequisite and owning-lesson map

Use the original lesson IDs when recording evidence. Review only the missing prerequisite rather than repeating the whole module.

| Source ID | Lesson and relevant skill |
|---|---|
| 38 | [Bash set options, pipefail and error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md): immediate status, PIPESTATUS, explicit checks, errexit exceptions |
| 39 | [Traps, cleanup and temporary files](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md): ownership, EXIT, mktemp, primary status |
| 40 | [Debugging, bash -n, bash -x and ShellCheck](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md): parser, tracer, analyzer, test oracle |
| 41 | [Safe shell scripting](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md): quoted argv, exact allowlists, fixed operations |
| 42 | [Portable POSIX shell vs Bash](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md): interpreter and utility contracts |
| Lab 03 | [Stream redirection and exit status experiments](03-stream-redirection-and-exit-status-experiments.md): separate stdout and stderr, pipeline experiments |
| Lab 06 | [Arguments, conditions, loops and functions](06-bash-arguments-conditions-loops-and-functions-lab.md): validated input, functions, arrays, test matrix |

Recall: why must `$?` be captured immediately? Why is `local value=$(false)` not equivalent to a checked assignment? Why does a quoted filename still require authorization? Why is `bash -n` not a test of data correctness? If you cannot answer these, revisit the owning lessons first. For the later [job-runner project](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md), retain your own corrected script, interface and test evidence, not a claim of deployment readiness.

## 3. Admission, environment and safety

Use an approved Ubuntu/Linux VM or WSL Linux filesystem with a normal user, Bash 5.x, `/bin/sh`, GNU coreutils and diffutils. Confirm actual versions; other distributions may differ. ShellCheck is an optional local tool for starting this lab, not an optional skill for final mastery. Do not install anything during the lab. Request a prepared environment if missing; never download an arbitrary binary, run a remote installation script, or bypass an organizational control. No root privileges, real logs, secrets, network requests, real training jobs or signals to other processes. Do not use `eval`, a user-provided command string, recursive removal or a predictable fallback scratch name.

Use a trusted Bash and env executable on the approved machine. The following starts a dedicated shell without ordinary startup files or inherited environment secrets. It does not remove filesystem permissions or protect against malicious executables. Ensure HOME is your approved, writable, physical Linux home, not a shared host mount, `/`, symlinked directory or another user's home. This lab assumes a trusted, stable single-user workspace; no hostile concurrent renames, hard-link substitution or arbitrary untrusted file contents. Restrict the physical home path to ordinary ASCII path components (letters, digits, slash, dot, underscore, hyphen); otherwise request a prepared lab environment.

```bash
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM-dumb}" HISTFILE=/dev/null /bin/bash --noprofile --norc -i
```

From now on run one block at a time in that child shell. `exit 1` in setup is confined to it. Inspect failure evidence before rerunning any writes. Do not source the runner: invoke it as a separate Bash process.

```bash
[ "$(id -u)" != 0 ] || exit 1
[[ $HOME =~ ^/[a-zA-Z0-9_./-]+$ && $HOME != / && -d $HOME && -w $HOME && ! -L $HOME ]] || exit 1
[ "$(realpath -e -- "$HOME")" = "$HOME" ] || exit 1
for tool in bash sh id env mktemp mkdir cat cmp sha256sum stat realpath rm rmdir chmod ls; do
    command -v "$tool" >/dev/null || exit 1
done
printf 'Bash %s\n' "$BASH_VERSION"
mktemp --version
if command -v shellcheck >/dev/null; then
    shellcheck --version
else
    printf 'PENDING: ShellCheck unavailable\n'
fi
set +e
set +u
set +C
set +f
set +o pipefail
set +o history
unset BASH_ENV ENV CDPATH GLOBIGNORE HISTFILE
shopt -u failglob dotglob nocasematch
shopt -s nullglob
umask 077
```

Check `help set`, `help trap`, `help printf`, `mktemp --help` and, if installed, `shellcheck --help`. Record tool versions and interpreter identity (not your full environment). The shell deliberately does not inherit errexit so expected failures can be measured; the fixed script sets the options it needs and checks each relevant operation. A debug trace includes expanded data and arguments; **never trace credentials**. Trace only this known synthetic runner. Do not record actual personal paths in shared evidence; replace them with a stable label while preserving status and relationships.

## 4. Controlled fixture and baseline

Initialize a fresh workspace exactly once. If any setup step fails, stop and inspect the incomplete directory. Do not repeat creation in an existing workspace. All files are small ASCII text, LF-terminated; the examples are not generic binary or adversarial text processors. No new curriculum-tree files are requested; the scripts below are local lab artifacts.

```bash
lab=$(mktemp -d -- "$HOME/linux-lab07.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
[ "$(pwd -P)" = "$lab" ] || exit 1
mkdir -- input scratch logs output || exit 1
printf 'alpha\nbeta\n' > input/sample.txt || exit 1
printf 'space one\nspace two\n' > 'input/with space.txt' || exit 1
printf 'KEEP\n' > input/sentinel.txt || exit 1
: > input/empty.txt || exit 1
protected=(input/sample.txt 'input/with space.txt' input/sentinel.txt input/empty.txt)
sha256sum -- "${protected[@]}" > logs/before.sha || exit 1
stat -c '%d:%i %a %h %s %n' -- "${protected[@]}" > logs/before.stat || exit 1
ls -la -- input scratch output
```

The sentinel is readable but not authorized for the runner. `scratch/` and `output/` must start empty, including hidden entries. `missing.txt` and `scratch/absent/` must not exist. The four input files contain 11, 20, 5 and 0 bytes respectively (36 bytes total). Modes should be 600, workspace mode 700, assuming ordinary permissions without extra ACLs. If these conditions do not hold, stop. Device and inode values vary; compare actual before and after rather than invent values. Atime may change through reading, so it is excluded from the preservation contract.

```text
linux-lab07.<unique>/
├── input/
│   ├── sample.txt
│   ├── with space.txt
│   ├── sentinel.txt
│   └── empty.txt
├── scratch/     private temporary files only
├── output/      remains empty
└── logs/        manifests, exact stdout/stderr, analyzer and trace evidence
```

## 5. Guided experiments — identify the failure before fixing it

### G1 — Parse error versus a successfully parsed wrong program

Create a malformed script that would have a harmless side effect only if its first command ran. Never execute this script normally. The here-document delimiter is quoted to preserve the script source.

```bash
cat > syntax-broken.sh <<'SCRIPT' || exit 1
#!/bin/bash
printf 'unexpected execution\n' > output/parser-marker.txt
if true; then
    printf 'missing closing fi\n'
SCRIPT
bash -n syntax-broken.sh > logs/syntax.out 2> logs/syntax.err
rc=$?
printf 'syntax_status=%s\n' "$rc"
[ "$rc" -ne 0 ] && [ ! -e output/parser-marker.txt ] && [ ! -L output/parser-marker.txt ] || exit 1
cat -- logs/syntax.err
```

Expect a nonzero syntax status (2 on the tested Bash); exact diagnostic wording and line number may differ. No marker may exist. `-n` parses commands without executing their bodies in noninteractive Bash; it does not validate the behavior of external programs, data or permissions. A separate invocation without `-n` could execute earlier complete commands before discovering a later syntax defect. The safe lesson is to parse first, not to assume all syntax errors prevent every side effect in ordinary execution.

### G2 — Preserve a deliberately flawed original runner

The original emits a fixed synthetic record, prints a misleading summary and masks a producer error in the pipeline status contract. It is deliberately defective but bounded and read-only. It cannot be used for real workloads. The `file` variable in its quoting demonstration is not externally controlled: arguments are ignored. Never generalize the intentionally unquoted line to arbitrary input.

```bash
cat > runner-original.sh <<'SCRIPT' || exit 1
#!/bin/bash
set +o pipefail
producer() {
    printf 'alpha\n'
    return 7
}
producer | cat
rc=$?
printf 'pipeline=%s\n' "$rc"
file='with space.txt'
printf 'word=<%s>\n' $file
SCRIPT
bash -n runner-original.sh || exit 1
bash runner-original.sh > logs/original.out 2> logs/original.err
rc=$?
cat -- logs/original.out
printf 'script_status=%s\n' "$rc"
```

Expected stdout (including the final status printed by the lab shell):

```text
alpha
pipeline=0
word=<with>
word=<space.txt>
script_status=0
```

The producer returns 7. `cat` drains the pipe and returns 0. Default pipeline status is the last component. The script's own last `printf` returns zero, which further masks the earlier status. Unquoted expansion creates two arguments; no actual filename was opened in this exercise. Preserve this source as the before-version. The correction will implement a real bounded file runner rather than treating `set -e` as a universal repair.

### G3 — Capture aggregate and component statuses together

Run the same finite pipeline in two subshells so options do not leak into the lab shell. `PIPESTATUS` is Bash-specific. Capturing `$?` in a standalone assignment first would overwrite `PIPESTATUS`; the single array assignment expands all required values before assignment. The numbers in `snapshot` are the aggregate, then the producer and consumer statuses.

```bash
(
    set +o pipefail
    (printf 'alpha\n'; exit 7) | cat
    snapshot=("$?" "${PIPESTATUS[@]}")
    printf 'default=%s stages=%s,%s\n' "${snapshot[@]}"
)
(
    set -o pipefail
    (printf 'alpha\n'; exit 7) | cat
    snapshot=("$?" "${PIPESTATUS[@]}")
    printf 'pipefail=%s stages=%s,%s\n' "${snapshot[@]}"
)
```

```text
alpha
default=0 stages=7,0
alpha
pipefail=7 stages=7,0
```

The bytes remain correct-looking under both settings. `pipefail` changes the aggregate, not the output already transferred. With multiple failures the aggregate is the rightmost nonzero stage's status, not necessarily the earliest failure in time. The runner will stage data in a private file and check this aggregate before publishing anything. Do not run infinite producers or early-closing consumers here; SIGPIPE can introduce timing-dependent outcomes outside the simple exercise.

### G4 — Show a masked assignment and its repair

```bash
(
    broken() { local value=$(exit 7); printf 'local_status=%s\n' "$?"; printf 'value=<%s>\n' "$value"; }
    repaired() { local value; if value=$(exit 7); then printf 'unexpected\n'; else return "$?"; fi; }
    broken
    repaired
    printf 'repaired_status=%s\n' "$?"
)
```

```text
local_status=0
value=<>
repaired_status=7
```

Declaration and assignment have different status semantics. A local declaration can hide the substitution's failure. In the repair the assignment itself is the condition and the `else` preserves its status. Do not use `if ! command; then rc=$?` to recover the original failure; that captures the negated status. Do not place a diagnostic before capturing `$?`.

## 6. Guided corrected implementation

### 6.1 Define the interface first

Run from the admitted workspace root using `bash runner-fixed.sh MODE FILE`. The mode is exactly one of `ok`, `producer-fail`, `consumer-fail`, `both-stages-fail`, `acquire-fail`, `cleanup-fail`, `work-and-cleanup-fail`. These are finite test switches, not externally executed commands. The only allowed file basenames are `sample.txt`, `with space.txt` and `empty.txt`; reject all other names, including the sentinel, before opening files. The input directory and scratch directory must be actual directories, not symlinks; file must be regular, readable, non-symlink, have the expected resolved name and at most 1024 bytes. Scratch belongs to this private lab. No authorization against a concurrent attacker is claimed. The script accepts only a known lab root directly under the approved HOME, not an arbitrary target supplied by an operand.

| Status | Meaning in this test contract | stdout |
|---|---|---|
| 0 | Valid work and cleanup | Exact selected fixture bytes |
| 2 | Invalid mode, argument count or filename | Empty |
| 1 | Failed resource admission or ordinary acquisition failure on tested tools | Empty |
| 7 | Simulated producer failure, also primary work failure in combined case | Empty |
| 8 | Simulated consumer failure (rightmost if both stages fail) | Empty |
| 9 | Simulated cleanup failure with otherwise successful work | May contain valid result bytes |
| Other nonzero | Actual utility or output failure | Empty before publish; may be partial after publish |

Status 9 for cleanup-only failure deliberately follows publication. This is a teaching choice: a caller must treat the final status as part of the result contract, even if the result bytes are correct. For a workflow that requires no publication until cleanup succeeds, explicitly release the scratch file before writing stdout, using a trap as a failure fallback. Neither approach makes writing to an arbitrary downstream stream atomic.

### 6.2 Draw and inspect the resource lifecycle

```text
validate fixed request and workspace
    | reject -> exit (no resource acquired)
initialize empty ownership variable; install EXIT trap
    |
create unique scratch file (mktemp)
    | failure -> exit primary status; no fallback
producer | consumer > scratch file
    | capture aggregate and stage statuses immediately
    | failure -> diagnostics, exit primary status
copy complete scratch bytes to stdout (checked)
    |
EXIT trap: capture original status, release exact owned file
    | release succeeds -> keep original status
    | release fails -> report retention; keep prior failure, else cleanup status
```

The primary status is the failure of work or output publication. Cleanup has its own status. Preserve both in diagnostics when appropriate, with a deterministic final-status policy. The acquired path is never supplied by an external operand. No broad removal, no fallback to a predictable filename. In simulated cleanup-failure modes, removal is deliberately not attempted; recovery remains a separate authorized action. Real removal failure is handled with the utility's actual status.

### 6.3 Implement the corrected runner

Read every line before executing. This program has no network access requirements, uses only small fixed local fixtures and finite operations, and is Bash-specific by design. Signal traps for HUP, INT and TERM exit with conventional Bash/Linux statuses; EXIT performs cleanup. They cannot handle SIGKILL, SIGSTOP or host loss. There is also a small acquisition window between external file creation and receipt of its pathname, so even graceful cleanup is not a universal guarantee. Do not send signals during this lab. Discuss interruption as a design issue; actual signal exercises belong to lesson 39.

```bash
cat > runner-fixed.sh <<'SCRIPT' || exit 1
#!/bin/bash
set +e
set -u
set -o pipefail
shopt -u nocasematch
umask 077
if [[ $# -ne 2 ]]; then
    printf 'usage: runner-fixed.sh MODE FILE\n' >&2
    exit 2
fi
mode=$1
name=$2
case "$mode" in
    ok|producer-fail|consumer-fail|both-stages-fail|acquire-fail|cleanup-fail|work-and-cleanup-fail) ;;
    *) printf 'usage error: invalid mode\n' >&2; exit 2 ;;
esac
case "$name" in
    sample.txt|'with space.txt'|empty.txt) ;;
    *) printf 'usage error: unauthorized filename\n' >&2; exit 2 ;;
esac
if [[ $EUID -eq 0 || ! ${HOME-} =~ ^/[a-zA-Z0-9_./-]+$ || ${HOME-} == / || -L $HOME ]]; then
    printf 'resource error: invalid identity or home\n' >&2
    exit 1
fi
if root=$(pwd -P); then :; else exit "$?"; fi
if [[ ${root%/*} != "$HOME" || ${root##*/} != linux-lab07.???????? || ! -O $root || -L input || ! -d input || -L scratch || ! -d scratch || ! -O scratch ]]; then
    printf 'resource error: invalid workspace\n' >&2
    exit 1
fi
path="input/$name"
if [[ -L $path || ! -f $path || ! -r $path ]]; then
    printf 'resource error: invalid file\n' >&2
    exit 1
fi
if resolved=$(realpath -e -- "$path"); then :; else exit "$?"; fi
if [[ $resolved != "$root/$path" ]]; then
    printf 'resource error: path mismatch\n' >&2
    exit 1
fi
if size=$(stat -c '%s' -- "$path"); then :; else exit "$?"; fi
if [[ ! $size =~ ^[0-9]{1,4}$ ]] || (( 10#$size > 1024 )); then
    printf 'resource error: size limit\n' >&2
    exit 1
fi
owned=''
release() {
    case "$mode" in
        cleanup-fail|work-and-cleanup-fail) return 9 ;;
    esac
    rm -- "$owned"
}
cleanup() {
    local primary=$1 release_rc=0
    trap - EXIT
    if [[ -n $owned ]]; then
        if release; then
            owned=''
        else
            release_rc=$?
            printf 'cleanup error: status=%s retained=%s primary=%s\n' "$release_rc" "$owned" "$primary" >&2
        fi
    fi
    if (( primary != 0 )); then exit "$primary"; fi
    exit "$release_rc"
}
trap 'cleanup "$?"' EXIT
trap 'exit 129' HUP
trap 'exit 130' INT
trap 'exit 143' TERM
template='scratch/job.XXXXXXXX'
if [[ $mode == acquire-fail ]]; then
    if [[ -e scratch/absent || -L scratch/absent ]]; then
        printf 'resource error: failure fixture not absent\n' >&2
        exit 1
    fi
    template='scratch/absent/job.XXXXXXXX'
fi
if owned=$(mktemp -- "$template"); then
    :
else
    rc=$?
    owned=''
    printf 'acquire error: status=%s\n' "$rc" >&2
    exit "$rc"
fi
producer() {
    if cat -- "$path"; then :; else return "$?"; fi
    case "$mode" in
        producer-fail|both-stages-fail|work-and-cleanup-fail) return 7 ;;
    esac
    return 0
}
consumer() {
    if cat; then :; else return "$?"; fi
    case "$mode" in
        consumer-fail|both-stages-fail) return 8 ;;
    esac
    return 0
}
producer | consumer > "$owned"
snapshot=("$?" "${PIPESTATUS[@]}")
if (( snapshot[0] != 0 )); then
    printf 'work error: aggregate=%s stages=%s,%s\n' "${snapshot[@]}" >&2
    exit "${snapshot[0]}"
fi
if cat -- "$owned"; then
    exit 0
else
    rc=$?
    printf 'publish error: status=%s\n' "$rc" >&2
    exit "$rc"
fi
SCRIPT
bash -n runner-fixed.sh || exit 1
```

**Walkthrough:** The count check precedes positional expansion under nounset. `case` handles fixed alternatives; no name becomes a program. The root and file checks limit the intended location but assume no concurrent hostile changes. `stat` produces decimal size; a short decimal grammar precedes arithmetic and `10#` explicitly selects base ten. A private temporary file is created by the real utility; its path is recorded only after success. The consumer drains all input before the simulated failure, keeping this test deterministic. `PIPESTATUS` is captured in the same assignment as the aggregate. `cat` publishes exact fixture bytes only when both stages succeed, avoiding command-substitution newline loss. `cleanup` saves the original status passed in by the single-quoted EXIT trap, disables recursive EXIT handling and reports a release error without overwriting a primary failure. If cleanup succeeds after a failed run, the original work status still survives. Normal publication can fail, too; an actual output failure may leave partial output. The caller must check final status and validate bytes before accepting the artifact.

## 7. Guided functional and negative tests

### G5 — Independent expectations and exact comparisons

Build a small test helper in the dedicated lab shell. The expected bytes below are literal independent test oracles, not derived from the runner's output. `cmp` is a byte comparison, not a visual inspection. `check_case` overwrites only four named, owned log files as each case runs; copy sanitized evidence out or record the summary if you need individual results. Stop on a mismatch. The deterministic failure modes do not actually damage files. All paths are fixed by the guide.

```bash
check_case() {
    local expected_rc=$1 expected_out=$2 expected_err=$3 actual_rc
    shift 3
    printf '%s' "$expected_out" > logs/expected.out || return 1
    printf '%s' "$expected_err" > logs/expected.err || return 1
    bash runner-fixed.sh "$@" > logs/actual.out 2> logs/actual.err
    actual_rc=$?
    if [[ $actual_rc != "$expected_rc" ]] || ! cmp -s -- logs/expected.out logs/actual.out || ! cmp -s -- logs/expected.err logs/actual.err; then
        printf 'FAIL: expected status=%s actual=%s\n' "$expected_rc" "$actual_rc" >&2
        return 1
    fi
    local remaining=(scratch/* scratch/.[!.]* scratch/..?*)
    [[ ${#remaining[@]} -eq 0 ]] || return 1
    printf 'PASS status=%s mode=%s\n' "$actual_rc" "${1-absent}"
}
check_case 0 $'alpha\nbeta\n' '' ok sample.txt || exit 1
check_case 0 $'space one\nspace two\n' '' ok 'with space.txt' || exit 1
check_case 0 '' '' ok empty.txt || exit 1
check_case 7 '' $'work error: aggregate=7 stages=7,0\n' producer-fail sample.txt || exit 1
check_case 8 '' $'work error: aggregate=8 stages=0,8\n' consumer-fail sample.txt || exit 1
check_case 8 '' $'work error: aggregate=8 stages=7,8\n' both-stages-fail sample.txt || exit 1
check_case 2 '' $'usage: runner-fixed.sh MODE FILE\n' || exit 1
check_case 2 '' $'usage: runner-fixed.sh MODE FILE\n' ok sample.txt extra || exit 1
check_case 2 '' $'usage error: invalid mode\n' unknown sample.txt || exit 1
check_case 2 '' $'usage error: unauthorized filename\n' ok sentinel.txt || exit 1
check_case 2 '' $'usage error: unauthorized filename\n' ok ../sample.txt || exit 1
check_case 2 '' $'usage error: unauthorized filename\n' ok '$(printf harmless)' || exit 1
check_case 2 '' $'usage error: unauthorized filename\n' ok '' || exit 1
check_case 2 '' $'usage error: unauthorized filename\n' ok '-n' || exit 1
```

Expected: 14 PASS lines, in order, with statuses `0 0 0 7 8 8 2 2 2 2 2 2 2 2`. A negative test passes when the expected rejection occurs. The scratch inventory must be empty after every one of these requests. The literal metacharacter operand is data only, never reparsed. The unauthorized sentinel remains unopened by the runner; checksum reading by the verifier is permitted. This does not prove system-call-level non-access. Note the difference between output verification and exit status. A file containing zero bytes is a valid empty result here, not evidence of failure by itself.

### G6 — Real acquisition failure with no fallback

A nonexistent parent directory forces the real `mktemp` invocation to fail. Do not create it or change permissions to manufacture a failure. Verify the absence before and after. The diagnostic from `mktemp` depends on implementation and language; record it, then independently check the fixed acquisition message and no output. Expected nonzero status, normally 1 for GNU mktemp in this case.

```bash
[[ ! -e scratch/absent && ! -L scratch/absent ]] || exit 1
bash runner-fixed.sh acquire-fail sample.txt > logs/acquire.out 2> logs/acquire.err
rc=$?
printf 'acquire_status=%s\n' "$rc"
cat -- logs/acquire.err
remaining=(scratch/* scratch/.[!.]* scratch/..?*)
[[ $rc -ne 0 && ! -s logs/acquire.out && ${#remaining[@]} -eq 0 && ! -e scratch/absent && ! -L scratch/absent ]] || exit 1
printf 'acquire error: status=%s\n' "$rc" > logs/acquire.expected || exit 1
# Check the final diagnostic without relying on the preceding utility's wording.
last=''
while IFS= read -r line; do last=$line; done < logs/acquire.err
[[ $last == "acquire error: status=$rc" ]] || exit 1
printf 'acquisition failure left no resource\n'
```

No creation success means no owned pathname for cleanup. Do not fall back to `scratch/job.txt`, `$$`-based names or the user's current directory. The failure path must be explicit. If creation succeeds despite your expected missing directory, stop and inspect the environment; never broaden deletion to “fix” the test.

### G7 — Cleanup-only failure and simultaneous primary failure

Run one mode at a time, beginning with empty scratch. The release routine deliberately returns 9 without removing the resource. The expected outcome is exactly one retained private regular file. Check its location, identity, mode, bytes, and matching diagnostic before any removal. Preserve evidence first. `rm -- "$retained"` below is only for the exact new file in the current verified private scratch directory. If the directory inventory differs, stop and inspect rather than deleting. No wildcard is passed to `rm`.

```bash
for mode in cleanup-fail work-and-cleanup-fail; do
    remaining=(scratch/* scratch/.[!.]* scratch/..?*)
    [[ ${#remaining[@]} -eq 0 ]] || exit 1
    bash runner-fixed.sh "$mode" sample.txt > logs/retain.out 2> logs/retain.err
    rc=$?
    remaining=(scratch/* scratch/.[!.]* scratch/..?*)
    [[ ${#remaining[@]} -eq 1 ]] || exit 1
    retained=${remaining[0]}
    [[ $(pwd -P) == "$lab" && ! -L scratch && $retained == scratch/job.???????? && -f $retained && ! -L $retained && -O $retained ]] || exit 1
    [[ $(stat -c '%a %h' -- "$retained") == '600 1' ]] || exit 1
    printf 'alpha\nbeta\n' > logs/retained.expected || exit 1
    cmp -s -- "$retained" logs/retained.expected || exit 1
    if [[ $mode == cleanup-fail ]]; then
        [[ $rc == 9 ]] && cmp -s -- logs/retain.out logs/retained.expected || exit 1
        printf 'cleanup error: status=9 retained=%s primary=0\n' "$retained" > logs/retain.expected.err || exit 1
    else
        [[ $rc == 7 && ! -s logs/retain.out ]] || exit 1
        printf 'work error: aggregate=7 stages=7,0\ncleanup error: status=9 retained=%s primary=7\n' "$retained" > logs/retain.expected.err || exit 1
    fi
    cmp -s -- logs/retain.expected.err logs/retain.err || exit 1
    printf '%s status=%s retained and verified\n' "$mode" "$rc"
    # Authorized recovery of this one recorded artifact, after work has exited.
    rm -- "$retained" || exit 1
    [[ ! -e $retained && ! -L $retained ]] || exit 1
    printf 'reconciled exact retained artifact\n'
done
```

```text
cleanup-fail status=9 retained and verified
reconciled exact retained artifact
work-and-cleanup-fail status=7 retained and verified
reconciled exact retained artifact
```

This is a simulated release failure, not a real disk failure. In the first case output is correct but the overall operation failed because release failed. In the second case the primary work failure remains 7 despite cleanup's 9. A real filesystem refusal may leave more or fewer artifacts depending on the failure; do not assume the simulated shape. The recovery operation is a distinct, scoped action after the worker is finished. A stale file discovered after a crash requires owner, path, identity, active-use and retention-policy checks. Preserve unknown artifacts for review. SIGKILL cannot be caught and cannot trigger a shell trap; no actual process-killing experiment is needed.

## 8. Debugging, static analysis and portability verification

### G8 — Trace the known failure without changing the data contract

Run `bash -x` only on the reviewed synthetic script. This is real execution, not simulation. Capture stdout independently and route trace messages to descriptor 3, leaving stderr for application diagnostics. The `PS4` setting belongs to the new process; single quotes preserve the line-number expansion for that process. The redirection opens a new owned log. Bash closes the trace descriptor when it is no longer used; do not point `BASH_XTRACEFD` at descriptor 2 and later unset it in your actual interactive shell, because doing so can close stderr. Do not trace user secrets or real datasets. Stop if the script or fixture has changed.

```bash
BASH_XTRACEFD=3 PS4='+${LINENO}: ' bash -x runner-fixed.sh producer-fail sample.txt \
    > logs/trace.out 2> logs/trace.err 3> logs/trace.log
rc=$?
printf 'traced_status=%s\n' "$rc"
printf 'work error: aggregate=7 stages=7,0\n' > logs/trace.expected || exit 1
[[ $rc == 7 && ! -s logs/trace.out && -s logs/trace.log ]] || exit 1
cmp -s -- logs/trace.expected logs/trace.err || exit 1
remaining=(scratch/* scratch/.[!.]* scratch/..?*)
[[ ${#remaining[@]} -eq 0 ]] || exit 1
cat -- logs/trace.log
```

Expect `traced_status=7`, a separate exact error message in the diagnostic file, zero result bytes and a nonempty trace. Trace interleaving between pipeline stages is scheduling dependent; do not demand a fixed total order. Find the `snapshot` assignment, selected failure branch, EXIT cleanup, exact file removal and exit status. Trace prefixes can vary by shell or privileged invocation; verify useful line references in your environment rather than assuming a particular rendering. Explain the difference between source line, expanded argv, process status and file content. Neither tracing nor static analysis constitutes a security audit.

### G9 — ShellCheck before and after

Only if the approved utility exists, execute this block. The availability branch records a pending gate instead of inventing analyzer output. The analyzer's configuration and dialect are part of the reproducibility contract. `--norc` avoids inheriting a personal or repository configuration; the clean child shell also prevents inherited `SHELLCHECK_OPTS`. Do not enable arbitrary external source traversal. The original has a deliberate unquoted expansion, for which SC2086 is relevant; exact emitted codes and wording depend on analyzer version and analysis. SC2155 is relevant to the masked-local assignment exercise. Use the local manual and warning explanations to decide the fix rather than indiscriminately disabling warnings.

```bash
if command -v shellcheck >/dev/null; then
    shellcheck --version > logs/analyzer.version || exit 1
    shellcheck --norc -s bash runner-original.sh > logs/analyzer-original.out 2> logs/analyzer-original.err
    original_lint=$?
    shellcheck --norc -s bash runner-fixed.sh > logs/analyzer-fixed.out 2> logs/analyzer-fixed.err
    fixed_lint=$?
    printf 'original_lint=%s fixed_lint=%s\n' "$original_lint" "$fixed_lint"
    cat -- logs/analyzer-original.out logs/analyzer-original.err logs/analyzer-fixed.out logs/analyzer-fixed.err
else
    printf 'PENDING: no live ShellCheck evidence\n'
fi
```

For commonly deployed ShellCheck versions, 0 means scan completed without reported findings, 1 means findings, 2 means processing failure for at least one file, and 3/4 indicate invocation or option errors. Confirm with your version. A corrected script may still produce findings; do not claim clean analysis until you have run it, reviewed every diagnostic, corrected actual defects and rerun the behavioral matrix. A parse-success status and a clean analyzer result cannot prove runtime resource acquisition, file identity, correct output, or cleanup. The repair goal is no unresolved relevant findings; a justified exception must be documented with an independently tested reason. Do not fabricate an expected terminal transcript. The actual analyzer results belong in your evidence package, or mark the task pending.

### G10 — Compare a bounded POSIX subset with `sh`

This small separate script is intentionally not the full Bash runner. It uses POSIX function syntax, quoted arguments, `case`, `test`, and explicit sequential checks instead of Bash arrays or `PIPESTATUS`. The baseline uses neither `pipefail` nor shell extensions so it works with older deployments. It is intentionally a label-only comparison rather than a file reader; it still depends on the installed interpreter and a controlled invocation. Keep the working directory at the admitted lab root and never invoke it against a real directory. The Bash runner uses GNU `mktemp`, `stat`, `realpath` and Bash-specific syntax; a portable grammar alone would not make those utility contracts portable. Recent POSIX editions may specify `pipefail`; installed shells may implement it or not. Probe capabilities; do not infer them from `sh` or dash by name. Bash POSIX mode is not a complete portability checker.

```bash
cat > portable.sh <<'SCRIPT' || exit 1
#!/bin/sh
if [ "$#" -ne 2 ]; then
    printf 'usage error\n' >&2
    exit 2
fi
case "$1" in
    ok|fail) ;;
    *) printf 'usage error\n' >&2; exit 2 ;;
esac
case "$2" in
    sample.txt|'with space.txt'|empty.txt) ;;
    *) printf 'usage error\n' >&2; exit 2 ;;
esac
# This small comparison emits a label only, not file contents.
# Its operand is a literal allowed fixture name, not a pathname to open.
step() {
    if [ "$1" = fail ]; then return 7; fi
    return 0
}
if step "$1"; then
    printf 'accepted=%s\n' "$2"
else
    rc=$?
    printf 'step failed=%s\n' "$rc" >&2
    exit "$rc"
fi
SCRIPT
sh -n portable.sh || exit 1
bash -n portable.sh || exit 1
for interpreter in sh bash; do
    "$interpreter" portable.sh ok 'with space.txt' > "logs/$interpreter.port.out" 2> "logs/$interpreter.port.err"
    ok_rc=$?
    "$interpreter" portable.sh fail sample.txt > "logs/$interpreter.fail.out" 2> "logs/$interpreter.fail.err"
    fail_rc=$?
    printf '%s ok=%s fail=%s\n' "$interpreter" "$ok_rc" "$fail_rc"
    [[ $ok_rc == 0 && $fail_rc == 7 && ! -s logs/$interpreter.port.err && ! -s logs/$interpreter.fail.out ]] || exit 1
done
printf 'accepted=with space.txt\n' > logs/portable.expected || exit 1
printf 'step failed=7\n' > logs/portable.fail.expected || exit 1
for interpreter in sh bash; do
    cmp -s -- logs/portable.expected "logs/$interpreter.port.out" || exit 1
    cmp -s -- logs/portable.fail.expected "logs/$interpreter.fail.err" || exit 1
done
if sh -n runner-fixed.sh > logs/sh-bash.out 2> logs/sh-bash.err; then
    printf 'installed sh accepted syntax; this is not a portability proof\n'
else
    printf 'installed sh rejected Bash syntax\n'
fi
if sh -c 'set -o pipefail' > logs/pipeprobe.out 2> logs/pipeprobe.err; then
    printf 'installed sh supports pipefail option\n'
else
    printf 'installed sh does not accept pipefail option\n'
fi
```

Expected first two lines: `sh ok=0 fail=7` and `bash ok=0 fail=7`. The remaining two lines are environment-dependent. Syntax rejection is an expected result on shells without the Bash extensions; do not execute the Bash-specific runner using an incompatible interpreter. `sh -c` runs a disposable shell for the feature probe. If ShellCheck is installed, also run the following and record the actual outcome; otherwise mark pending.

```bash
if command -v shellcheck >/dev/null; then
    shellcheck --norc -s sh portable.sh > logs/analyzer-portable.out 2> logs/analyzer-portable.err
    rc=$?
    printf 'portable_lint=%s\n' "$rc"
    cat -- logs/analyzer-portable.out logs/analyzer-portable.err
else
    printf 'PENDING: portable static analysis unavailable\n'
fi
```

Create your portability table using your actual environment, not just the expected outcome. Include interpreter path/version or package identity, parser result, success result, failure result, option-probe result, and static-analysis status. For the full runner, mark other shells unsupported unless separately ported and tested. Use shell for a small controlled command wrapper; consider Python for structured data, complex lifecycle state, richer error classification or substantial unit tests, as in lesson 42. Do not rewrite the full runner in Python in this lab.

## 9. Troubleshooting and engineering judgment

| Symptom | Diagnostic reasoning | Safe next action |
|---|---|---|
| `bash -n` rejects source | Grammar is malformed | Inspect named script, repair matching delimiters; reparse before execution |
| Syntax passes, output still wrong | Syntax is not semantics | Compare exact bytes and status against the contract; reproduce with one fixture |
| Original pipeline returns 0 | Last stage succeeded | Capture PIPESTATUS immediately, enable pipefail where supported, check explicit status |
| Unexpected status after logging | `$?` overwritten by diagnostic | Capture it before logging or use conditional assignment |
| `set -e` not exiting within condition | Context-dependent exceptions | Use explicit checks and preserve original status |
| Scratch file missing during successful work | Creation or identity contract failed | Stop; never choose a predictable substitute |
| Scratch directory nonempty after failure | Retention or cleanup defect | Inspect exact object, mode, owner, active use and diagnostics; do not recursively remove |
| Output valid but status 9 | Cleanup-only failure after publication | Do not accept as complete success; reconcile retained resource separately |
| Actual rm error rather than mock | Utility failure may have different state | Capture real status, inspect known file and parent, stop if uncertain; no permission escalation |
| `shellcheck` unavailable | No static-analysis result | Mark pending, obtain approved environment later |
| ShellCheck status 2–4 | Tool/input problem, not clean scan | Diagnose invocation and path; rerun after repair |
| Trace contains unexpected personal data | Scope/privacy boundary violated | Stop tracing, restrict local access, redact before sharing; do not upload raw trace |
| `sh -n` fails on array | Interpreter mismatch | Keep Bash shebang or redesign using portable syntax |
| Result differs across hosts | Tool, shell, locale or filesystem differences | Record versions and a minimal synthetic reproducer; do not force global configuration |

In CI, run a parser check, a static-analysis check, then independently specified functional and negative tests, with explicit failure reporting and artifact retention. A mock is evidence about the program's controlled branch, not proof of real hardware fault recovery. A private workspace and a finite input allowlist reduce accidental damage; they are not complete defense against an attacker with equal filesystem privileges. Do not claim that the program is production-ready solely because all these tests pass. A production job runner also needs concurrency and cancellation semantics, storage and process isolation, structured logging, retries, observability and a recovery policy; those are outside the scope of this lab.

## 10. Independent practical assessment — no supplied solution

Use a **fresh** workspace. Do not modify the guided runner or its evidence. First complete section 11 verification and section 12 guided cleanup, then set up the independent fixture in the same dedicated shell (or start a fresh admitted shell and repeat section 3). The guided runner is not a solution for this new contract: its admitted root and allowlist differ. You must design the revised code yourself. Setup is supplied; complete independent implementation and expected output transcripts are intentionally withheld.

```bash
independent=$(mktemp -d -- "$HOME/linux-lab07-independent.XXXXXXXX") || exit 1
cd -- "$independent" || exit 1
[[ $(pwd -P) == "$independent" ]] || exit 1
mkdir -- input scratch logs output || exit 1
printf 'red\nblue\n' > 'input/new sample.txt' || exit 1
printf 'green\n' > 'input/-batch.txt' || exit 1
printf 'KEEP-IND\n' > input/sentinel.txt || exit 1
: > input/zero.txt || exit 1
sha256sum -- 'input/new sample.txt' input/-batch.txt input/sentinel.txt input/zero.txt > logs/before.sha || exit 1
stat -c '%d:%i %a %h %s %n' -- 'input/new sample.txt' input/-batch.txt input/sentinel.txt input/zero.txt > logs/before.stat || exit 1
```

Complete the following eight tasks without copying the guided solution verbatim. Record predictions before execution, actual status immediately after each command, and independently expected bytes. Keep all inputs immutable and all output local. Do not create a failure by modifying the host or killing a process.

1. **Contract and defects.** Design a runner for the three permitted new basenames, with a fixed success operation and finite failure modes. Define 0, 2, a chosen nonzero work failure and a distinct cleanup failure. Create an intentionally defective original version using only fixed synthetic data, showing unquoted splitting and a masked producer failure. Preserve that original. Draw the corrected control flow and resource ownership diagram before coding.
2. **Parser and analyzer.** Create a harmless syntax-error variant that would write a synthetic marker if executed. Use no-execution parsing only, verify marker absence, then correct a copy. If ShellCheck is available, capture its version, dialect, actual findings and statuses on original and corrected code. Explain at least one actual diagnostic and repair it. If missing, mark this required evidence pending; do not invent findings.
3. **Pipeline and explicit checks.** Demonstrate a finite failing producer with a successful consumer, then a case where both fail. Compare default and pipefail; record aggregate and per-stage status, and prove no success result is published when work fails. Correct the runner using explicit checks, not only a strict-mode incantation.
4. **Input boundaries.** Preserve the whitespace and leading hyphen in the approved names. Reject empty, missing, excess, unauthorized, path-like and literal metacharacter operands before any file is opened. Do not echo raw rejected input in errors; use fixed formats. Include a linked-file rejection test using only a new internal synthetic link and remove that exact link after verification.
5. **Acquisition and cleanup.** Implement secure acquisition, no predictable fallback, EXIT cleanup and a deliberate controlled cleanup-failure mode. Force acquisition failure using a nonexistent parent. Prove no resource exists on acquisition failure and no scratch file remains after ordinary success and work failure. In the simulated release failure, record exact retained name, bytes, mode and primary/cleanup statuses. Recover the known artifact only after the process is finished. Preserve the primary work status when both stages of the lifecycle fail.
6. **Trace and regression.** Capture trace and diagnostics separately for the synthetic failure. Show line-level evidence for the branch, cleanup and exit. Change the work-failure status in the contract, adjust expected results before modifying code and rerun all cases. Do not accept a changed test merely because it matches the implementation.
7. **Portability.** Write a small POSIX subset using fixed labels, quoted arguments and explicit sequential checks. Run it with `sh` and Bash on success and failure. Record parser results and option probes, and analyzer dialect results where available. Explain why the full runner is Bash-specific and when Python would be justified.
8. **Evidence and release.** Deliver original and fixed scripts, a short local README, expected/actual test matrix (at least 12 distinct cases including both failure modes), cleanup manifest, actual analyzer evidence or pending marker, portability table and sanitized trace. Prove baseline checksums and modes unchanged, forbidden paths absent, scratch empty after reconciliation, and all owned resources accounted for. After saving evidence, remove only individually reviewed names; use `rmdir` for empty directories. Demonstrate the corrected workflow again without the guide.

No point is awarded for merely copying command output or changing a test oracle to hide a failure. A successful independent run must preserve the original synthetic input state and respect all safety gates. Ask for review after attempting the work rather than reading a complete solution first.

## 11. Evidence, independent verification and technical reasoning

Before cleanup, compare original inputs independently of the runner. Capture manifests with the same explicit inventory, compare them, and verify the byte contents from literal expectations. Use `nullglob` from admission for accurate empty directory inventory. The before/after manifests are useful evidence, not proof that no write was ever attempted; inode, modes and content are the specific checked properties. Stop if any assertion fails.

```bash
sha256sum -- "${protected[@]}" > logs/after.sha || exit 1
stat -c '%d:%i %a %h %s %n' -- "${protected[@]}" > logs/after.stat || exit 1
cmp -s -- logs/before.sha logs/after.sha || exit 1
cmp -s -- logs/before.stat logs/after.stat || exit 1
printf 'alpha\nbeta\n' | cmp -s -- - input/sample.txt || exit 1
printf 'space one\nspace two\n' | cmp -s -- - 'input/with space.txt' || exit 1
printf 'KEEP\n' | cmp -s -- - input/sentinel.txt || exit 1
[[ -f input/empty.txt && ! -s input/empty.txt ]] || exit 1
remaining=(scratch/* scratch/.[!.]* scratch/..?* output/* output/.[!.]* output/..?*)
[[ ${#remaining[@]} -eq 0 ]] || exit 1
[[ ! -e scratch/absent && ! -L scratch/absent ]] || exit 1
printf 'preserved four original files; scratch and output empty\n'
```

### Evidence package

Record the following in your own local notes or README before deleting the temporary workspace. Keep a sanitized copy in an explicitly approved learning repository, never using an unreviewed broad copy operation. Retain both script versions and the independently implemented code. If you cannot safely retain evidence outside the workspace, defer cleanup and keep the private workspace with a clear retention note.

| Evidence ID | Required artifact and verification |
|---|---|
| E01 | Environment and authorization: UID nonzero, Bash and utility versions, actual `sh` implementation and approved path label |
| E02 | Original and corrected sources, interface, control-flow diagram, reasons for each correction |
| E03 | Syntax-error status, marker absence, corrected parser status |
| E04 | Original versus fixed pipeline aggregate and stage status, predicted versus actual, exact output comparisons |
| E05 | Test matrix: argument vector, expected and actual status, stdout/stderr evidence, expected and actual scratch state |
| E06 | Acquisition failure diagnostic and empty inventory, cleanup-only status and combined primary status, retained resource identity and recovery result |
| E07 | Sanitized trace with branch and cleanup explanation, actual ShellCheck version/findings/status or pending marker |
| E08 | Portability matrix, Bash and sh outcomes, feature probe, shell-dialect analyzer result or pending |
| E09 | Before/after checksums, device/inode/mode/link-count/size checks, independent byte comparison, no unintended writes in checked inventory |
| E10 | Independent script, README, regression results, reasoning answers, scoped cleanup manifest and final absence check |

Use columns: test ID, source lesson ID, command/argv, prediction, actual status, stdout evidence, stderr evidence, state before/after, verdict, limitation. Separate documented expectation from authoring-environment results and your own observations. A pending experiment is not a pass. Do not change raw evidence to make a test succeed; append a correction and rerun, retaining the failed observation.

### Technical reasoning questions

Answer in your own words, using actual observed evidence wherever possible.

1. Why can a malformed script fail `bash -n` without creating its marker, yet ordinary execution might have side effects before discovering a later syntax error?
2. What defect does SC2086 describe? Why does quoting not authorize a file?
3. Why did the original producer's 7 become aggregate 0, and then script status 0?
4. Why does the capture array contain both `$?` and `PIPESTATUS` in one assignment?
5. Why is the rightmost nonzero stage status not necessarily the first failure in time?
6. Why can `local value=$(exit 7)` hide a failure? How is the status recovered?
7. Why use explicit conditions instead of relying only on errexit?
8. Why is `mktemp -u` insufficient for ownership? What state must exist before cleanup may remove anything?
9. What does EXIT represent? Why can it not recover from SIGKILL or power loss?
10. Explain how a work failure of 7 and cleanup failure of 9 produce final status 7.
11. Why can the cleanup-only failure return 9 even with correct stdout? What should the caller do?
12. How would you redesign publication if cleanup must precede it? Would that guarantee atomic output?
13. How do trace, static analysis and functional tests complement each other? What can each miss?
14. What does the sh feature probe prove, and what does it not prove?
15. What does the checksum and metadata evidence establish? Why does it not eliminate filesystem races?
16. When should a shell wrapper become a Python program, and what costs does that introduce?

## 12. Cleanup, rollback and recovery

Only after collecting evidence, remove the known guided artifacts. This procedure assumes you ran all guided steps exactly as given, including reconciliation of both simulated retained files. If you stopped early, inspect the actual inventory and remove only known owned artifacts individually; do not execute this full list blindly. Optional analyzer artifacts may be absent, and the exact list below handles those separately. Do not remove unknown files, traverse symlinked directories, use a recursive command or apply broad permission changes. The cleanup verifies the root, user ownership and expected directory types before deletion. Inspect the listing and compare with the names in the list before running the deletion block.

```bash
[[ $(pwd -P) == "$lab" && ${lab%/*} == "$HOME" && ${lab##*/} == linux-lab07.???????? && -O $lab ]] || exit 1
for d in input scratch logs output; do
    [[ -d $d && ! -L $d && -O $d ]] || exit 1
done
ls -la -- . input scratch logs output
```

The authorized list contains only files created by this lab. If unexpected entries exist, stop before deleting anything. Missing mandatory files signal incomplete execution; preserve and reconcile the workspace. Do not delete evidence before retaining the required copy.

```bash
owned_files=(
    syntax-broken.sh runner-original.sh runner-fixed.sh portable.sh
    input/sample.txt 'input/with space.txt' input/sentinel.txt input/empty.txt
    logs/before.sha logs/before.stat logs/after.sha logs/after.stat
    logs/syntax.out logs/syntax.err logs/original.out logs/original.err
    logs/expected.out logs/expected.err logs/actual.out logs/actual.err
    logs/acquire.out logs/acquire.err logs/acquire.expected
    logs/retain.out logs/retain.err logs/retained.expected logs/retain.expected.err
    logs/trace.out logs/trace.err logs/trace.log logs/trace.expected
    logs/sh.port.out logs/sh.port.err logs/sh.fail.out logs/sh.fail.err
    logs/bash.port.out logs/bash.port.err logs/bash.fail.out logs/bash.fail.err
    logs/portable.expected logs/portable.fail.expected
    logs/sh-bash.out logs/sh-bash.err logs/pipeprobe.out logs/pipeprobe.err
)
optional_files=(logs/analyzer.version logs/analyzer-original.out logs/analyzer-original.err logs/analyzer-fixed.out logs/analyzer-fixed.err logs/analyzer-portable.out logs/analyzer-portable.err)
for f in "${optional_files[@]}"; do
    if [[ -e $f || -L $f ]]; then owned_files+=("$f"); fi
done
for f in "${owned_files[@]}"; do
    [[ -f $f && ! -L $f && -O $f ]] || exit 1
done
# Require the exact known inventory before removing even a known file.
shopt -s dotglob
actual=( * input/* scratch/* logs/* output/* )
shopt -u dotglob
[[ ${#actual[@]} -eq $((${#owned_files[@]} + 4)) ]] || exit 1
rm -- "${owned_files[@]}" || exit 1
rmdir -- input scratch logs output || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$lab" || exit 1
[[ ! -e $lab && ! -L $lab ]] || exit 1
printf 'guided workspace released\n'
```

If removal fails, record the exact status and inspect what remains; do not blindly retry against a broadened path. `rmdir` refuses nonempty directories and therefore leaves unexpected contents available for review. For independent cleanup, build and review your own exact manifest from the artifacts you created; no solution list is supplied. Do not use a wildcard in a deletion command. Before exiting the dedicated shell verify you are back at the approved home and both workspace lifecycles are accounted for. Exit only the lab shell, not your original terminal session. If retaining an incomplete workspace for review, record why and the exact approved location; do not claim cleanup complete.

## 13. Acceptance criteria and mastery review

Score from verified learner evidence, not from reading this file or authoring tests. Suggested score threshold 85/100, with all mandatory safety and skill gates below satisfied. If a live analyzer or required environment is missing, record pending; do not turn a fallback into mastery credit.

| Criterion | Points | Required evidence |
|---|---:|---|
| Admission, authorization and safety | 10 | E01; safe private workspace, normal user, no real data |
| Syntax and diagnostic reasoning | 15 | E02–E03; explain parser versus execution and actual defect |
| Pipeline and explicit error handling | 20 | E04–E05; all aggregate/stage and output expectations match |
| Acquisition, cleanup and status policy | 20 | E06; no fallback, exact cleanup, primary status survives combined failure |
| Tracing and static analysis | 15 | E07; safe trace and actual analyzer findings reviewed or pending |
| Portability and engineering reasoning | 10 | E08; live sh comparison and justified language choice |
| Independent implementation and preservation | 10 | E09–E10; fresh implementation, regression, exact cleanup and truthful evidence |
| **Total** | **100** | All applicable gates in addition to numerical score |

Mandatory gates: non-root authorized execution; no secrets in trace or evidence; no arbitrary command execution or destructive fallback; correct status capture and failure propagation; verified temporary-file absence after ordinary success/work failure; correct retained-resource recovery and preserved primary status; exact input bytes and checked metadata unchanged; actual ShellCheck use and diagnostic interpretation; live sh comparison; independent implementation and regression without supplied solution; safe cleanup or explicit pending retention with no false completion claim. Any unsafe operation or fabricated evidence blocks completion regardless of score. Documented-only portions remain pending until the relevant practical exercise is performed. Explain each outcome and reproduce it without the guide before marking mastery. Then consult [the laboratory navigation guide](README.md) once available; do not skip to the projects solely because the theoretical files have been generated.
