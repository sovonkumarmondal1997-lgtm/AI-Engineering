# 36 — Pipeline failures, SIGPIPE, pipefail and partial output

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 36/59 · Version 1.0 · 2026-12-06 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, prerequisites and learning outcomes

Imagine a machine that sends transaction records to a calculator. It sends one record, breaks down, and closes its output. The calculator correctly totals the one record it received. Its arithmetic is correct, but the business report is incomplete. This is a classic pipeline failure: **success of the last command is not proof that all preceding work succeeded.**

The attached roadmap specifies Bash default pipeline status, `pipefail`, immediate `PIPESTATUS` capture, SIGPIPE, intentional early previews versus unexpected truncation, and partial-output hazards. This lesson expands exactly that scope. The complete 59-file subtree (39 lessons, eight labs, three projects, nine support documents; 12 child directories) matches across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`. The exact earlier `Computer_Fundamentals(2).md` referenced by the prompt is unavailable. The module-level prompt is adapted to this individual file, not a redesign of the module.

| Prerequisite | Entry diagnostic |
|---|---|
| Stage 0 OS processes, terminal and shell | Explain process termination, standard streams and exit status |
| Stage 1 overview, Modules 01–02 | Use Bash, private directories, quoted paths, redirection, permissions and checksums |
| Files 03–04 | Explain early previews and grep's no-match outcome |
| Files 15–20 | Trace an AWK aggregation and explain tee's separate outputs |
| Files 28–34 | Distinguish parser failure, valid empty result and schema error |
| File 35 | Explain bounded pipes, buffering and per-stage retained memory |

Revisit failed diagnostics before practical work. File 37 owns atomic rename, durable persistence distinctions and idempotency; this lesson stops at a validated **candidate**, never replaces a published result. File 38 owns external sorting and File 39 owns manifests. Module 05 owns detailed system performance investigation. Lab 08 and the three integrated projects reuse this lesson's failure contracts. No advanced programming, root privileges or cloud resources are required.

By completion, you should independently predict pipeline and stage statuses; explain EOF, SIGPIPE and EPIPE; recognize hidden failures; handle meaningful nonzero statuses without suppressing errors; distinguish partial bytes from validated complete records; preserve prior outputs; and diagnose producer, transformer and sink failures using independently checked evidence.

## 2. From a command to a pipeline

A program writes data to stdout (file descriptor 1), diagnostics ordinarily to stderr (2), and returns an exit status on termination. The shell uses the status to decide success or failure; the meaning of a particular code is defined by the program. A pipe connects the producer's output to the next process's input (0). The data and status channels are different.

```text
                        bounded kernel byte buffer
 producer stdout (1) -----------> [ pipe ] -----------> consumer stdin (0)
 producer stderr (2) --> diagnostics                     consumer stderr --> diagnostics
 producer status -----> shell wait/status bookkeeping <--- consumer status
                               |
                               +--> aggregate pipeline status
                               +--> Bash PIPESTATUS array
```

Processes generally execute concurrently. Bytes may reach the consumer long before the producer exits. Once all write descriptors close, a reader can see EOF after draining the buffered bytes. EOF says there are no more bytes from that channel, not that the producer achieved its business goal. The pipe does not add record delimiters, transaction markers or error records. Reuse File 35's backpressure model; a writer may block when a buffer fills, and a reader may block waiting for input. [S1, S2]

### 2.1 What can go wrong?

| Failure layer | Example | Observable evidence |
|---|---|---|
| Input access | missing or unreadable file | diagnostic, nonzero producer status |
| Input interpretation | malformed JSON, invalid encoding | parser error, potentially earlier output |
| Processing | validation error or bad computation | stage status or independent result mismatch |
| Downstream consumer | early close or failed transform | stage status, SIGPIPE/EPIPE upstream |
| Output sink | directory used as file, insufficient space | write error, possibly partial destination |
| Orchestration | deadline exceeded, status overwritten | wrapper status, missing or stale evidence |
| Semantic correctness | valid but wrong totals | golden output, reconciliation, schema checks |

A status 0 is necessary for normal success under a zero-only contract, but not sufficient for semantic correctness. Some legitimate outcomes use nonzero codes. Never interpret every nonzero as the same failure.

## 3. Bash pipeline status rules

For a synchronous foreground pipeline `A | B | C`, Bash waits for the stages. Without `pipefail`, the reported status is C's status. With `pipefail`, it is the status of the rightmost failing stage, or zero if none failed. Rightmost means **position in the pipeline**, not most recently terminated, largest code, or root cause. `!` logically inverts the aggregate status. Background pipelines need explicit waiting and a separate design; the immediate background-launch status is not completion evidence. [S1, S3]

| A | B | C | Default | With pipefail |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 | 7 |
| 9 | 3 | 0 | 0 | 3 |
| 7 | 0 | 2 | 2 | 2 |
| 141 | 0 | 0 | 0 | 141 |

For example, a status vector `[9,3,0]` has two failures. The last nonzero at index 1 is 3. Do not add these codes (12) or take the maximum (9). A single aggregate status loses information; retain the vector.

### 3.1 Syntax reference

| Syntax | Meaning and limit |
|---|---|
| `set -o pipefail` | Enable for the current Bash shell; does not undo writes |
| `set +o pipefail` | Disable in current shell; use only for controlled contrast |
| `set -o` | Inspect options; itself replaces previous status |
| `$?` | Status of most recent command/pipeline; capture immediately |
| `${PIPESTATUS[@]}` | Separate stage statuses in Bash array order |
| `${PIPESTATUS[*]}` | Joined display form within double quotes |
| `snapshot=( "$?" "${PIPESTATUS[@]}" )` | Capture aggregate and stage vector in one assignment |
| `2>file` | Direct diagnostic stream to a separate file; file may be created/truncated |
| `2>&1` or `|&` | Merge diagnostics into data stream; unsuitable for structured records unless explicitly intended |
| `if pipeline; then ...; else ...; fi` | Explicit branch on aggregate status; capture vector first in the selected branch |

`PIPESTATUS[0]` is the first stage, not the aggregate. A shell assignment, `printf`, `test`, or another pipeline can replace this array. Read both status channels in the same expansion before anything else. `PIPESTATUS` is Bash-specific; do not run these scripts with arbitrary `sh`. Test local support for `pipefail`; shell versions differ. [S1, S3]

### 3.2 `set -e` is not a reliability framework

`errexit` has exceptions in conditions, logical lists, negation and pipeline positions; a failure in a tested function can behave differently from an untested invocation. An ERR trap has related exceptions and inheritance rules. Do not rely on either to enforce validation or cleanup automatically. `set -u` detects some unset expansions but does not validate data. Use explicit branches and returned statuses for critical work, and keep each failure demo in a subshell. The project below deliberately uses explicit status checks, not a blanket `set -e`. [S1, S3]

## 4. Safe lab admission and fixture creation

Use a fresh, dedicated, ordinary-user Bash session with no inherited custom traps or startup options on a native Linux filesystem, authorized Linux VM or WSL guest filesystem. An isolated unprivileged container may work with the same tools. Do not run as root, against live services, confidential logs, shared mutable directories or important files. No installation, network access, special devices, disk filling, unbounded `yes`, signal delivery to other processes, or production workload is required. Work in an approved writable parent. Budget: 100 MiB available scratch, 1 MiB per demonstration input, 10 seconds per demonstration. The bounded sequence below emits at most 588,895 bytes. Timeout is a runtime guard, not comprehensive memory, CPU or child-process isolation. Stop if any tool is absent, the workspace is not private, or capacity is insufficient.

Check `df -h .`, `df -i .`, available memory, permissions, Bash version and local manuals in advance. If a utility is unavailable, use the expected output for theory and mark that live exercise pending. Never install untrusted software merely to complete a lesson. Run the following setup once in a fresh lab. All subsequent runnable blocks assume the same lab directory. Each is a subshell or explicit script invocation; the authoring harness ran them in separate Bash processes in the same private lab.

<!-- RUN 01 -->
```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
for tool in bash awk cat cmp grep gzip head mkdir mktemp rm rmdir seq sha256sum sleep tee timeout wc; do
    command -v "$tool" >/dev/null || exit 1
done
umask 077
lab=$(mktemp -d ./pipeline-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output scratch || exit 1
export LC_ALL=C
printf 't1:10\nt2:20\nt3:30\n' > input/transactions.txt || exit 1
printf 'INFO req-1 ok\nERROR req-2 timeout\nINFO req-3 ok\n' > input/log.txt || exit 1
printf '3:60\n' > input/golden.txt || exit 1
printf '2:25\n' > output/published.txt || exit 1
printf '2:25\n' > input/previous.txt || exit 1
printf 't1:10\nt1:20\nt3:30\n' > input/duplicate.txt || exit 1
printf 't1:10\nt2:bad\nt3:30\n' > input/bad.txt || exit 1
printf 't1:10\nt2:20\n' > input/short.txt || exit 1
: > input/empty.txt || exit 1
gzip -c input/log.txt > input/log.gz || exit 1
head -c -1 input/log.gz > input/truncated.gz || exit 1
sha256sum input/* > scratch/inputs.sha256 || exit 1
printf 'setup OK\n'
pwd -P
```

Expected: `setup OK` and a unique absolute path. All data are synthetic. `output/published.txt` represents a prior report; it must remain untouched. The checksum manifest is generated before demonstrations. On repeated practice, create a new lab instead of overwriting evidence. Keep the original directory path; cleanup only that owned lab according to the stage safety policy, after checking its contents. No broad recursive deletion command is provided.

## 5. Guided failure experiments

The outputs in this section are expected values, with actual reference results separately recorded in §11. Read each block, predict the output and statuses, run it, compare, and change one input on an independent copy. `set +e` isolates intentional failures; the final block assertions are explicit. Use `LC_ALL=C` for reproducible diagnostics.

### 5.1 Masked failure versus detected failure (roadmap demonstration)

<!-- RUN 02 -->
```bash
(
    set +e
    set +o pipefail
    (printf 'partial\n'; exit 7) | wc -l
    printf 'status=%s\n' "$?"
    set -o pipefail
    (printf 'partial\n'; exit 7) | wc -l
    printf 'status=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
)
```

Expected:

```text
1
status=0
1
status=7 stages=7 0
```

`wc` correctly counted one newline in both cases. The producer explicitly failed with 7 after emitting it. Enabling `pipefail` changes the reported status, not the bytes delivered to the consumer. If three lines were required, the count is incomplete by two records (2/3 = 66.67% missing). That percentage relies on an independent expected record count, not on the status alone.

### 5.2 Two failures and immediate status capture

<!-- RUN 03 -->
```bash
(
    set +e
    set -o pipefail
    (exit 9) | (cat >/dev/null; exit 3) | cat
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'aggregate=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}"
    (exit 7) | cat
    rc=$?
    printf 'saved=%s stale-array=%s\n' "$rc" "${PIPESTATUS[*]}"
)
```

Expected:

```text
aggregate=3 stages=9 3 0
saved=7 stale-array=0
```

`rc=$?` is itself a successful assignment; the original stage array is gone. Save both in one command. `snapshot[0]` is the aggregate; the following entries correspond to pipeline stages. Do not use command substitution to recover the parent's array later.

### 5.3 Conditional handling and negation

<!-- RUN 04 -->
```bash
(
    set -e -o pipefail
    if (printf 'partial\n'; exit 7) | wc -l; then
        snapshot=( "$?" "${PIPESTATUS[@]}" )
    else
        snapshot=( "$?" "${PIPESTATUS[@]}" )
    fi
    printf 'conditional=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}"
    ! (exit 7) | cat
    printf 'negated=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
)
```

Expected:

```text
1
conditional=7 stages=7 0
negated=0 stages=7 0
```

The condition and negation prevent the intended failure from ending the demonstration under `errexit`. A negated pipeline's `$?` is inverted, so use a non-negated conditional when the original aggregate code is needed.

### 5.4 Meaningful nonzero status: grep

GNU grep normally uses 0 for selected lines, 1 for no selected lines and 2 for an error. An early `-q` match may return 0 despite a read error. Do not use `|| true` to normalize every error. Search a complete admitted input, inspect all stage statuses, and accept a no-match only when input access and processing are known successful. [S4]

<!-- RUN 05 -->
```bash
(
    set +e
    set -o pipefail
    cat input/log.txt | grep -F -e 'WARN' > scratch/no-match.txt
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'no-match=%s stages=%s bytes=%s\n' "${snapshot[0]}" "${snapshot[*]:1}" "$(wc -c < scratch/no-match.txt)"
    cat input/not-present 2>scratch/read.err | grep -F -e 'WARN' > scratch/read-failed.txt
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'read-failure=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}"
    test -s scratch/read.err || exit 1
    grep -q -F -e 'ERROR' input/not-present input/log.txt 2>scratch/quiet.err
    rc=$?
    printf 'quiet=%s diagnostic=' "$rc"
    if test -s scratch/quiet.err; then printf 'present\n'; else printf 'absent\n'; fi
)
```

Expected on GNU grep:

```text
no-match=1 stages=0 1 bytes=0
read-failure=1 stages=1 1
quiet=0 diagnostic=present
```

Both first pipelines return 1; their status vectors differ. In this specific full-scan contract, `[0,1]` means valid empty selection, `[1,1]` means failed producer and unknown search completeness. The quiet example is deliberately unsuitable for verifying full input. A match answers existence, not completeness.

### 5.5 Keep diagnostics separate from records

<!-- RUN 06 -->
```bash
(
    set +e
    set -o pipefail
    (printf 'record\n'; printf 'diagnostic\n' >&2; exit 7) 2>scratch/producer.err | wc -l
    printf 'separate=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    (printf 'record\n'; printf 'diagnostic\n' >&2; exit 7) 2>&1 | wc -l
    printf 'merged=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    cmp -s scratch/producer.err <(printf 'diagnostic\n') || exit 1
)
```

Expected:

```text
1
separate=7 stages=7 0
2
merged=7 stages=7 0
```

Merging stderr into stdout introduces a second line that is not a data record. Avoid this in JSONL and tabular pipelines. Preserve diagnostics privately; even error messages can disclose filenames or sensitive values. Bash process substitution `<(...)` is used only for a fixed tiny reference string here, not to run a critical untracked producer. Process-substitution failures are not represented as ordinary pipeline stages.

## 6. SIGPIPE and downstream closure

When the last reader descriptor closes, a later write to that pipe generates SIGPIPE. The usual signal disposition terminates the writer; a program that ignores or handles it can instead encounter a failed write with EPIPE. Linux SIGPIPE is signal 13; Bash normally represents termination by signal N as 128+N, hence 141. A program can also deliberately exit with 141, so the number alone is not proof of signal delivery. [S1, S2, S5, S6]

```text
writer --> bytes --> pipe --> head reads first line and exits
writer --> attempts later write --> no remaining reader --> SIGPIPE / EPIPE
shell  --> records writer result and head result
```

If the producer already finished writing before the reader closes, it may exit 0. Buffer capacity, scheduling, write sizes and implementation affect outcomes. A preview does not verify the unseen tail of a dataset. For a full scan, unexpected early closure is a failure regardless of whether the prefix looks correct.

### 6.1 Bounded preview versus complete consumption

<!-- RUN 07 -->
```bash
(
    set +e
    set -o pipefail
    seq 1 100000 | head -n 1 > scratch/preview.txt
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'preview=%s stages=%s first=%s\n' "${snapshot[0]}" "${snapshot[*]:1}" "$(cat scratch/preview.txt)"
    [[ ${snapshot[2]} == 0 && ( ${snapshot[1]} == 0 || ${snapshot[1]} == 141 ) ]] || exit 1
    seq 1 100000 | wc -l
    printf 'full=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
)
```

Expected first value 1; on the reference environment the preview stage vector was `141 0` with aggregate 141. `0 0` is also allowed by this **preview-only** contract, not for a full scan where 141 must be treated as incomplete. The full run prints `100000` then `full=0 stages=0 0`. Output volume calculation (maximum producer bytes if fully consumed): integers 1–9 contribute 9×2 bytes, 10–99 contribute 90×3, 100–999 contribute 900×4, 1000–9999 contribute 9000×5, 10000–99999 contribute 90000×6, 100000 contributes 7. Total 588,895 bytes, each newline included. This is a finite input, unlike unrestricted generators.

Do not blanket-ignore 141. A downstream parser could close because of malformed input, or an output sink could fail. Examine the consumer status, purpose of the run, diagnostics and intended record coverage. A preview is a distinct operation, not a way to certify a full ETL output.

## 7. Partial output and sink errors

A program may write useful bytes before detecting a failure (late parse error, checksum mismatch, write error). Regular-file redirection creates or truncates the target before the command completes. The shell does not automatically roll it back. Never redirect an unverified pipeline directly to a previous result, or overwrite its source. [S1, S6]

### 7.1 Late gzip failure from File 32

<!-- RUN 08 -->
```bash
(
    set +e
    set -o pipefail
    gzip -dc input/truncated.gz 2>scratch/gzip.err | wc -l
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'gzip=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}"
    [[ ${snapshot[0]} != 0 && ${snapshot[1]} != 0 && ${snapshot[2]} == 0 ]] || exit 1
    test -s scratch/gzip.err || exit 1
)
```

Expected reference output: `3` and `gzip=1 stages=1 0`. Exact number of bytes emitted and diagnostic wording depend on codec and corruption. The fixture is missing its final compressed byte. All three log newlines can appear before the decoder discovers that the stream is incomplete. A count alone cannot certify compressed integrity.

### 7.2 tee destination failure

<!-- RUN 09 -->
```bash
(
    set +e
    set -o pipefail
    mkdir scratch/not-a-file || exit 1
    printf 'one\ntwo\n' | tee scratch/not-a-file 2>scratch/tee.err | wc -l
    snapshot=( "$?" "${PIPESTATUS[@]}" )
    printf 'tee=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}"
    [[ ${snapshot[0]} != 0 && ${snapshot[1]} == 0 && ${snapshot[2]} != 0 && ${snapshot[3]} == 0 ]] || exit 1
    test -s scratch/tee.err || exit 1
    rmdir scratch/not-a-file || exit 1
)
```

Expected on GNU tee: `2` and `tee=1 stages=0 1 0`. Even though the last consumer counted two lines, a required side output was not produced. GNU `tee -p` and `--output-error` control write-error policies, including broken pipes; inspect exact local documentation before using them. They cannot ensure an upstream producer succeeded or that a failed file is valid. [S7]

### 7.3 Timeout is a separate failure channel

<!-- RUN 10 -->
```bash
(
    set +e
    timeout -k 1s 0.1s bash -c 'printf "partial\n"; sleep 1' > scratch/timed.txt
    rc=$?
    printf 'timeout=%s lines=%s\n' "$rc" "$(wc -l < scratch/timed.txt)"
    [[ $rc == 124 ]] || exit 1
)
```

Expected in the reference environment: `timeout=124 lines=1`. Very slow scheduling may prevent even the first line appearing. GNU timeout normally uses 124 on timeout (without preserve-status); inspect its other codes and remember a child can itself return the same number. The bounded synthetic child is not a production workload. A timeout does not undo output, guarantee durability or isolate all possible descendants. [S8]

## 8. Integrated mini-project — fail-closed transaction summary candidate

**Business problem:** A local transaction report must never be treated as complete if extraction or aggregation failed. Produce a candidate report from a known synthetic three-record dataset, capture stage statuses, reject invalid inputs or incorrect totals, and preserve the previous published result. No actual publication in this lesson. File 37 will implement the publication contract.

### 8.1 Contract and independent oracle

- Input is a fixed, private, trusted ASCII fixture ending in LF: `id:amount`, IDs `t1`–`t3` in any order, each exactly once; amount is one or two ASCII digits representing nonnegative integer units. Exactly three rows; no headers. Size at most 128 bytes. This intentionally narrow fixture contract is not CSV/JSON or a production parser. No arbitrary paths, no concurrent writers, no external commands constructed from input.
- Expected count 3 and sum 10+20+30=60; golden file `3:60\n` is handwritten, not produced by the aggregation implementation. Output candidate must exactly match it. A different valid dataset needs its own independently derived oracle. The contract assumes known LF-terminated synthetic fixtures, not a general-purpose byte-level admission parser; AWK may accept unterminated or otherwise unsupported data, so do not extend the scope without File 34-style validation.
- Failure codes for this project: 10 invalid mode or size/path preflight, 20 failed stage, 21 output mismatch, 22 staging/cleanup infrastructure failure. These are authored application codes, not universal Linux codes. Log the internal vector separately. Return success only after comparison; keep only the validated candidate in its unique scratch directory.
- Previous result `output/published.txt` is never opened for writing. Failure cleanup targets only known files inside an owned directory. Keep synthetic stderr separate in the demonstration, do not include raw real records in logs. On timeout or abrupt termination there may be residual scratch files; inspect and clean manually. No rollback or atomic publication promise.

### 8.2 Implement and inspect the project script

<!-- RUN 11 -->
```bash
cat > scratch/report.sh <<'BASH'
#!/usr/bin/env bash
set +e
set -o pipefail
export LC_ALL=C
umask 077
if [[ $(id -u) == 0 || $# != 1 ]]; then exit 10; fi
case $1 in
    good|upstream|consumer|wrong|sink) src=input/transactions.txt ;;
    duplicate) src=input/duplicate.txt ;;
    bad) src=input/bad.txt ;;
    short) src=input/short.txt ;;
    empty) src=input/empty.txt ;;
    *) exit 10 ;;
esac
[[ -f $src && ! -L $src ]] || exit 10
size=$(wc -c < "$src") || exit 10
[[ $size =~ ^[0-9]+$ && $size -le 128 ]] || exit 10
work=$(mktemp -d scratch/run.XXXXXX) || exit 22
# Only these exact paths were created in a new private directory.
keep=0
cleanup() {
    if [[ $keep == 0 ]]; then
        rm -f -- "$work/report.txt" "$work/producer.err" "$work/consumer.err" || return 22
        rmdir -- "$work" || return 22
    fi
}
# The EXIT handler preserves failure, but reports cleanup failure explicitly.
trap 'rc=$?; cleanup || rc=22; exit "$rc"' EXIT
produce() {
    cat -- "$src" || return 7
    if [[ $1 == upstream ]]; then return 7; fi
    return 0
}
aggregate() {
    awk -F ':' -v mode="$1" '
        NF != 2 || $1 !~ /^t[123]$/ || $2 !~ /^[0-9][0-9]?$/ { bad=1; next }
        seen[$1]++ { bad=1 }
        { n++; sum += $2 }
        END {
            if (bad || n!=3 || length(seen)!=3) exit 8
            if (mode=="wrong") sum++
            printf "%d:%d\n", n, sum
            if (mode=="consumer") exit 8
        }'
}
if [[ $1 == sink ]]; then
    # A directory is not a file. Demonstrate redirection failure safely.
    produce "$1" 2>"$work/producer.err" | aggregate "$1" 2>"$work/consumer.err" > "$work"
    snapshot=( "$?" "${PIPESTATUS[@]}" )
else
    produce "$1" 2>"$work/producer.err" | aggregate "$1" 2>"$work/consumer.err" > "$work/report.txt"
    snapshot=( "$?" "${PIPESTATUS[@]}" )
fi
printf 'aggregate=%s stages=%s\n' "${snapshot[0]}" "${snapshot[*]:1}" >&2
if [[ ${snapshot[0]} != 0 || ${snapshot[1]} != 0 || ${snapshot[2]} != 0 ]]; then
    exit 20
fi
# Independent reference comparison; distinguish mismatch from verification error.
cmp -s -- "$work/report.txt" input/golden.txt
rc=$?
if [[ $rc == 1 ]]; then exit 21; elif [[ $rc != 0 ]]; then exit 22; fi
# Retain the verified candidate and its private diagnostics, not a published file.
keep=1
printf '%s\n' "$work/report.txt" || exit 22
BASH
bash -n scratch/report.sh || exit 1
printf 'script ready\n'
```

Expected `script ready`. Read the script as four stages: fixed-input admission → producer and consumer pipeline → status gate → independent comparison. AWK counts and sums, detects duplicates, validates each row and rejects incorrect cardinality. `wrong` simulates a bug with status zero; `consumer` writes a report then fails; `upstream` sends the complete input then fails. Even complete-looking bytes cannot override failure. The sink test redirects to the owned run directory; the upstream status can depend on closure timing, but the consumer redirection must fail. `length(array)` is supported by the tested mawk; check other AWK versions. No runtime script accepts arbitrary file paths.

### 8.3 Execute positive and negative tests

<!-- RUN 12 -->
```bash
(
    set +e
    set -o pipefail
    sha256sum output/published.txt > scratch/previous.sha256 || exit 1
    candidate=$(timeout -k 1s 5s bash scratch/report.sh good 2>scratch/good.err) || exit 1
    cmp -s -- "$candidate" input/golden.txt || exit 1
    printf 'good=%s\n' "$(cat "$candidate")"
    for mode in upstream consumer wrong sink duplicate bad short empty unknown; do
        result=$(timeout -k 1s 5s bash scratch/report.sh "$mode" 2>"scratch/$mode.err")
        rc=$?
        case $mode in wrong) expected=21 ;; unknown) expected=10 ;; *) expected=20 ;; esac
        [[ $rc == "$expected" && -z $result ]] || exit 1
        printf '%s=%s\n' "$mode" "$rc"
        sha256sum -c scratch/previous.sha256 >/dev/null || exit 1
    done
    cmp -s output/published.txt input/previous.txt || exit 1
    sha256sum -c scratch/inputs.sha256 >/dev/null || exit 1
    printf 'input and prior report unchanged\n'
)
```

Expected:

```text
good=3:60
upstream=20
consumer=20
wrong=21
sink=20
duplicate=20
bad=20
short=20
empty=20
unknown=10
input and prior report unchanged
```

Acceptance is not just the final line. Inspect `scratch/good.err` for `aggregate=0 stages=0 0`, and the failed modes for their status vectors. `wrong` should show two zero stages but be rejected by the oracle. No output candidate path is returned on failure. The harness independently checks failed run directories are removed and previous output unchanged. A timeout that prevents cleanup is a separate unresolved scratch-management event, not a passing result. Record status and reason, preserve original input, diagnose one failure at a time, and rerun in a new private workspace. Do not promote the candidate until later publication rules are learned.

### 8.4 Independent variation (learner pending)

Create a fresh isolated lab with a new three-record input, amounts 0, 5, 99 and independently derive `3:104`. Recreate the golden reference by hand and run the good route. Make a distinct late-failing producer and a transformer that outputs a plausible but incorrect total. Predict aggregate status and vector before running. Add one malformed row that would otherwise be excluded by a later filter. Prove no candidate path on failures, preserve the original checksum, and explain why a previous published report is not evidence of current-run success. Do not change the reference lesson file itself.

## 9. Troubleshooting, engineering trade-offs and application

| Symptom | Diagnostic sequence | Corrective action |
|---|---|---|
| Last command succeeds but count low | inspect full vector, producer stderr, expected count | enable pipefail and explicit completeness gate |
| Aggregate status 1 | compare individual statuses and program-specific meanings | accept no-match only under declared policy |
| Status 141 | inspect consumer status and run intent; compare full scan | distinguish preview from unexpected closure |
| Error data appears in JSONL | inspect redirections and diagnostic stream | separate stderr; validate entire stream |
| Side file missing despite visible stdout | inspect tee status and sink paths | reject incomplete run; use new private outputs |
| `$PIPESTATUS` shows only zero | locate intervening assignment/command | capture aggregate and array together |
| Existing report appears valid after failure | distinguish previous run from staged result | preserve old report; never present it as new |
| Timeout or stalled pipeline | inspect bounded workload and stage diagnostics | stop, investigate consumer/blocking or resource budget |
| Successful pipeline with wrong total | compare independent arithmetic/schema | reject semantic mismatch; correct transformation |

A practical diagnosis loop: reproduce with synthetic input → state expected results and statuses → isolate each stage with its own input and output → check scope, versions, file paths, resource budgets and diagnostics → capture vector immediately → independently reconcile output → fix one cause → rerun positive and negative tests. Preserve evidence without leaking credentials. Escalate unknown permissions, resource limits or untrusted input rather than disabling safeguards.

| Design choice | Benefit | Cost/limit |
|---|---|---|
| Direct pipeline | avoids intermediate full files | concurrent failures, limited inspectability |
| Explicit stage files | allows inspecting and replaying each stage | extra disk, I/O, privacy and cleanup burden |
| pipefail + status vector | detects hidden stage failures | still not semantic validation or rollback |
| Complete validation scan | verifies all admitted input | consumes time and resources; preview is cheaper but insufficient |
| Golden output check | detects plausible wrong results | requires independent oracle; cannot generalize a fixed fixture |
| Bounded timeout | limits selected runtime | not whole-system resource isolation |

Industry applications: software build/test log processing (do not let tee mask failing tests), data engineering ETL (reject truncated exports), DevOps/SRE incident summaries (distinguish no incidents from failed log retrieval), MLOps dataset intake (reconcile accepted rows), AI inference log analysis (avoid reporting zero errors when the source failed), backend and distributed systems (understand local failures before retry/transaction design). These are local foundational patterns, not full distributed fault tolerance, production observability or model-quality evaluation. Reuse the status matrix in Lab 08 and project acceptance checks; defer transactional publication to File 37.

## 10. Revision, independent practice and mastery

Answer without notes, then verify in a fresh lab using local manuals.

1. Why can a consumer report success after an upstream failure?
2. Predict default and pipefail aggregate statuses for `[9,3,0]`.
3. What is wrong with `rc=$?; echo "${PIPESTATUS[*]}"`?
4. When can grep status 1 be accepted? Why is `grep -q` not a completeness check?
5. Why can a producer terminate with SIGPIPE even when the reader succeeds?
6. Does 141 conclusively prove SIGPIPE? Calculate 128+13.
7. What does EOF tell a reader? What does it not tell it?
8. Why is a line count insufficient for truncated compressed input?
9. Why can tee fail while wc returns zero status?
10. Does `set -e` remove the need for explicit branching?
11. Why can direct redirection destroy an earlier good result before the pipeline completes?
12. How would you reject a pipeline returning all zero statuses but producing the wrong sum?

**Answer cues:** 1 consumer sees only received bytes; 2 zero and 3; 3 assignment overwrites stage array; 4 declared successful full scan with no match, quiet mode stops early and may mask error; 5 reader closed, later write; 6 no, 141; 7 no remaining bytes/writers, not producer success; 8 late integrity failure; 9 independent sink failure; 10 no, exceptions; 11 opens/truncates early; 12 independent oracle/contract checks.

### Independent mastery gate

| Task | Points |
|---|---:|
| Explain byte channel, status channel and EOF | 15 |
| Correctly predict and capture six status vectors including multi-failure | 20 |
| Diagnose valid empty, expected preview and unexpected closure | 20 |
| Build independently modified mini-project with separate golden reference | 25 |
| Demonstrate preservation of inputs/old report and failure rejection | 20 |

Proposed passing score 80/100, but all safety, completeness and status-capture gates mandatory. No averaging can compensate for hidden producer failure, corrupt input, unsafe overwrite or false success. Learner mastery is pending until actual independent evidence exists. Record date, platform, tool versions, exact commands, input hash, expected and observed stdout/stderr/statuses, resource budget, failure policy, candidate comparison, prior-output check, limitations and remediation. Reattempt weak skills before File 37. Never treat authoring tests as learner execution.

## 11. Authoring execution evidence

Reference runtime: Debian GNU/Linux 13 (trixie), Linux 6.18.64 x86-64, Bash 5.2.37, GNU Coreutils 9.7, GNU grep 3.11, GNU gzip 1.13, mawk 1.3.4 (20250131). No installation or network access during execution. Each runnable Markdown block was syntax-checked using `bash -n` and executed in its own fresh Bash process as `nobody` (UID 65534) in the shared private lab, with C locale, a restricted PATH, empty inherited environment, no profiles, and a 20-second outer test guard. The mini-project calls had their own 5-second limit. The harness used temporary files under `/tmp` and removed its owned sandbox after checking results. The 20-second authoring guard is distinct from the 10-second proposed learner demo budget. The harness compared exact stdout against independently specified expected strings (with the dynamic path normalized and the documented preview alternative allowed), required zero outer exit status and no outer stderr, and verified expected internal failure codes and redirected diagnostics. These are local bounded observations, not learner mastery or production guarantees.

| Runnable block | Result | Observed stdout (escaped; private path omitted) |
|---|---|---|
| 01 | PASS | `setup OK\n<private workspace>` |
| 02 | PASS | `1\nstatus=0\n1\nstatus=7 stages=7 0` |
| 03 | PASS | `aggregate=3 stages=9 3 0\nsaved=7 stale-array=0` |
| 04 | PASS | `1\nconditional=7 stages=7 0\nnegated=0 stages=7 0` |
| 05 | PASS | `no-match=1 stages=0 1 bytes=0\nread-failure=1 stages=1 1\nquiet=0 diagnostic=present` |
| 06 | PASS | `1\nseparate=7 stages=7 0\n2\nmerged=7 stages=7 0` |
| 07 | PASS | `preview=141 stages=141 0 first=1\n100000\nfull=0 stages=0 0` |
| 08 | PASS | `3\ngzip=1 stages=1 0` |
| 09 | PASS | `2\ntee=1 stages=0 1 0` |
| 10 | PASS | `timeout=124 lines=1` |
| 11 | PASS | `script ready` |
| 12 | PASS | `good=3:60\nupstream=20\nconsumer=20\nwrong=21\nsink=20\nduplicate=20\nbad=20\nshort=20\nempty=20\nunknown=10\ninput and prior report unchanged` |

Project diagnostics independently inspected (not inferred merely from the last block's status):

| Mode | Observed internal status/vector | Project result |
|---|---|---|
| good | aggregate=0 stages=0 0 | 0 |
| upstream | aggregate=7 stages=7 0 | 20 |
| consumer | aggregate=8 stages=0 8 | 20 |
| wrong | aggregate=0 stages=0 0 | 21 |
| sink | aggregate=1 stages=7 1 | 20 |
| duplicate | aggregate=8 stages=0 8 | 20 |
| bad | aggregate=8 stages=0 8 | 20 |
| short | aggregate=8 stages=0 8 | 20 |
| empty | aggregate=8 stages=0 8 | 20 |
| unknown | Preflight rejected before pipeline | 10 |

**Independent assertions:** 12/12 runnable blocks and 12/12 syntax checks passed; all nine rejection modes returned the exact expected codes and no candidate path; 10/10 original fixture SHA-256 digests independently recomputed; prior report independently compared byte-for-byte with `2:25\n`; exactly one candidate retained with bytes `3:60\n`; no other published output created; no failed-run directories remained in the completed test. Per-mode stage diagnostics were checked, including a zero-status wrong-output case. Independently generated numeric sequence length was 588,895 bytes. Previous 16 lesson files SHA-256 compared unchanged.

**Correction and re-review:** Added `sleep` to the explicit tool admission list, clarified the numeric sequence as maximum producer bytes and specified a fresh shell without custom options. Re-ran all 12 blocks after these changes. No failed bounded checks remained. This does not test abrupt process termination during cleanup, actual ENOSPC or disk faults, untrusted/concurrent directory mutation, arbitrary input encodings, all scheduling outcomes, or all shell/platform versions.

## 12. Technical source register

Research consulted 2026-12-06; source references support semantics, not claims of cross-platform execution. The direct GNU HTML chapters for pipelines, Bash variables, exit status, set, grep exit status and tee failed retrieval. The following authoritative manual pages and distribution documentation were retrieved instead. Local tests cover installed versions, not all variants. Review local `man`, `help set`, `help trap` and utility version output before use.

| ID | Source and contribution |
|---|---|
| S1 | [GNU Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — pipeline status, PIPESTATUS, signal exit convention, errexit exceptions, redirection |
| S2 | [Linux pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html) — byte stream, EOF, blocking, SIGPIPE/EPIPE |
| S3 | [Debian trixie Bash manual](https://manpages.debian.org/trixie/bash/bash.1.en.html) — distribution-matched corroboration of pipeline semantics (search extract) |
| S4 | [GNU grep manual page](https://man7.org/linux/man-pages/man1/grep.1.html) — exit status and quiet-mode exceptions |
| S5 | [Linux signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html) — signal dispositions, Linux signal numbering |
| S6 | [Linux write(2)](https://man7.org/linux/man-pages/man2/write.2.html) — partial writes and EPIPE |
| S7 | [GNU tee manual page](https://man7.org/linux/man-pages/man1/tee.1.html) — output error policies |
| S8 | [GNU timeout manual page](https://man7.org/linux/man-pages/man1/timeout.1.html) — runtime limit, termination and status semantics |

Cross-check: S1/S3 on Bash semantics; S2/S5/S6 on reader closure and writes; S1/S4/S7/S8 plus controlled execution on command-specific status policies. GNU Bash and Debian documents may share upstream text, not independent implementations. Not every claim is corroborated by two independently authored complete sources. gzip behavior is a bounded local observation from File 32 and this lesson, not a universal codec-conformance claim. Cross-platform/other-shell testing remains pending.

## 13. Mandatory review and freeze assessment

The original prompt's 76 roadmap-level criteria are retained in a scoped register. A criterion outside this lesson's ownership is deferred to its scheduled file; this is not a claim of module completion. Structural pass means exact tree/filename verification; bounded pass means executed assertions under the stated contract; addressed means reviewed content; conditional means outstanding evidence. No criterion is silently omitted.

| # | Original criterion | Status | Basis |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | One-file adaptation; strict freeze blockers remain |
| 2 | Curriculum alignment | Addressed | §1 upstream/downstream alignment |
| 3 | Project tree coverage | Structural pass | 59-file subtree exact across three available sources; only target generated |
| 4 | Topic completeness | Addressed | §§2–10 cover roadmap requirements for File 36 |
| 5 | Technical accuracy | Bounded pass | §11 tested examples; other platforms pending |
| 6 | Source verification | Conditional | §12 retrieved manuals and alternatives; exhaustive corroboration pending |
| 7 | Learning sequence | Addressed | §§1–10 progression |
| 8 | Beginner accessibility | Addressed | Ledger analogy and worked examples |
| 9 | Technical depth | Addressed | Status vectors, EOF, SIGPIPE, write and semantic failures |
| 10 | Text and binary data accuracy | Addressed | §2 byte stream, §6 record/newline counts |
| 11 | Character encoding accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 12 | Data-volume calculation accuracy | Bounded pass | §5.1 missing-record calculation; §6.1 sequence bytes |
| 13 | Large-file inspection | Bounded pass | §6 preview vs full scan |
| 14 | Grep accuracy | Bounded pass | §5.4 GNU grep statuses and quiet behavior |
| 15 | Regular expression accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 16 | Shell quoting accuracy | Addressed | Fixed quoted paths and no shell interpolation |
| 17 | Ripgrep accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 18 | Field-extraction accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 19 | Dataset combination accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 20 | Sorting accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 21 | Locale-dependent behavior | Addressed | LC_ALL=C for admitted ASCII fixtures |
| 22 | Deduplication accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 23 | Character transformation | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 24 | Sed accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 25 | Safe file editing | Addressed | §7 and §8 never write to prior result |
| 26 | AWK processing accuracy | Bounded pass | §8 AWK validation and aggregation |
| 27 | AWK transformation accuracy | Bounded pass | §8 wrong-output and malformed-row checks |
| 28 | Aggregation accuracy | Bounded pass | Golden total 60 and rejection tests |
| 29 | Bulk-processing accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 30 | Filename-handling safety | Addressed | Fixed known filenames only; arbitrary filename handling upstream |
| 31 | Stream splitting and formatting | Bounded pass | §7.2 tee failure |
| 32 | Binary inspection accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 33 | Encoding-conversion accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 34 | Base64 accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 35 | Line-ending normalization | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 36 | CSV and TSV accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 37 | Structured CSV parsing | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 38 | JSON format accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 39 | Jq processing accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 40 | JSONL processing accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 41 | YAML processing accuracy | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 42 | Yq implementation compatibility | Deferred | Owned by other scheduled lessons; no new verification claimed |
| 43 | Compressed-stream processing | Bounded pass | §7.1 truncated gzip test |
| 44 | Log-processing accuracy | Addressed | §5.4 and §7.1 log examples; full parsing upstream |
| 45 | Data-validation accuracy | Bounded pass | §8 row, type, duplicate and count checks |
| 46 | Data-transformation correctness | Bounded pass | §8 independent golden comparison |
| 47 | Streaming and memory behavior | Addressed | §2 and §6 bounded pipe; detailed memory study File 35 |
| 48 | Pipeline failure handling | Bounded pass | §§5–8 stage failure, SIGPIPE, partial outputs, timeouts |
| 49 | Safe output publication | Addressed | Candidate only; actual publication owned by File 37 |
| 50 | Idempotency and reproducibility | Deferred | File 37 owns idempotency; no final publication here |
| 51 | Large-data processing | Deferred | File 38 owns large-data sorting and parallelism |
| 52 | Data provenance accuracy | Deferred | File 39 owns provenance and manifests |
| 53 | Data-integrity verification | Bounded pass | 10 fixture hashes, prior report and exact candidate comparison |
| 54 | ETL project accuracy | Addressed | Mini-project foundational transaction summary; full ETL project deferred |
| 55 | ML dataset profiling | Addressed | §9 ML intake handoff, full project deferred |
| 56 | AI inference log-analysis project | Addressed | §9 AI inference log handoff, full project deferred |
| 57 | Command and pipeline verification | Bounded pass | 12/12 Bash syntax checks and executed blocks |
| 58 | Platform compatibility | Conditional | §4 and §12 tested Debian only |
| 59 | Troubleshooting methodology | Addressed | §9 diagnostic loop |
| 60 | Evidence integrity | Addressed | §11 actual vs expected, limitations |
| 61 | Practical applicability | Addressed | §§5–10 guided and independent tasks |
| 62 | Practical safety and accessibility | Bounded pass | Non-root private lab; full isolation pending |
| 63 | Data protection | Bounded pass | Input/previous output preserved, cleanup checks |
| 64 | Security and privacy | Addressed | Synthetic data, private diagnostics, no real secrets |
| 65 | Redaction correctness | Deferred | Redaction owned by File 14 and Lab 02 |
| 66 | Resource and cost awareness | Addressed | §4 finite data, time and storage budgets; no paid resources |
| 67 | Laboratory coverage | Deferred | Lab 08 handoff; full lab pending |
| 68 | Practical project coverage | Addressed | Mini-project tested; full module projects pending |
| 69 | Supporting document coverage | Deferred | Supporting documents scheduled separately |
| 70 | Prerequisite management | Conditional | §1 diagnostics; exact upstream revision missing |
| 71 | Scope management | Addressed | No re-teaching File 35 or 37–39 |
| 72 | Learning outcomes | Addressed | §1 outcomes |
| 73 | Assessment coverage | Addressed | §10 mastery rubric and independent practice |
| 74 | Industry relevance | Addressed | §9 industry relevance |
| 75 | Structural consistency | Structural pass | Exact requested path and filename |
| 76 | Objective fulfillment | Conditional | Reviewed candidate, not frozen |

**Finalization:** Version 1.0 is a reviewed candidate. Unconditional freeze withheld: exact named upstream revision, exhaustive multi-source corroboration, all-platform/utility-version compatibility, full resource isolation, full module labs/projects and learner mastery remain outstanding. The synthetic fixture, narrow fixed-data contract, failure codes, scratch-candidate workflow, time limits and assessment rubric were designed for this lesson. No actual publication, atomic rename, crash durability or production readiness is claimed. Earlier files are unchanged; existing freeze blockers remain. Modify only with explicit authorization and versioned re-review.

**Next scheduled file (37/59), subject to outstanding freeze requirements:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`. Generate only on request.
