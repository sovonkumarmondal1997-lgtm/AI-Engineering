# 37 — Safe output staging, atomic rename and idempotency

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 37/59 · Version 1.0 · 2026-12-06 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, prerequisites and learning outcomes

Imagine a dashboard reading a daily report. A batch job opens the report for writing, erases yesterday's content, writes half of today's rows and fails. The dashboard now sees a broken report even though the previous report was correct. Instead, create a separate candidate, check it completely, and replace the public name only after the candidate passes. This is **safe output staging**.

The attached roadmap, §5, File 37, requires `mktemp` beside the destination, a checked pipeline, independent validation, same-filesystem rename, single-writer authorization, explicit overwrite policy, cleanup and repeat-run checks. Its Lab 08 and three projects reuse this pattern. The original module-level prompt is applied to this individual lesson, not used to redesign the tree. The three available reference trees are compared in §12; the exact older `Computer_Fundamentals(2).md` named in the prompt is not available. Technical explanations below expand the roadmap using the cited documentation and bounded tests.

| Prerequisite | Admission diagnostic |
|---|---|
| Stage 0 filesystems, storage, OS processes | Explain path, inode, descriptor, cache and persistent media |
| Stage 1 overview and Modules 01–02 | Create private temporary files, quote paths, use checksums and distinguish rename from durable persistence |
| Files 08–17 | Explain simple-field validation, deterministic sorting and aggregation |
| File 20 | Explain why `tee` can create partial output |
| Files 34–36 | Reject invalid data; capture pipeline failure and verify candidates; explain bounded state |

If you cannot explain why redirecting to an existing filename can destroy its previous contents, revisit Module 01 redirection. If you cannot distinguish a syntactically valid result from a correct result, revisit File 34. Do not proceed until you can diagnose a producer failure as in File 36. This lesson introduces only local single-file publication; File 38 owns large sorting and File 39 owns complete provenance and manifests. Later Linux performance, DevOps and data-platform modules deepen monitoring, locking, storage and transactions. No advanced programming or cloud infrastructure is required.

By completion you can design and defend a stage → validate → publish workflow, explain namespace atomicity and durability, recognize filesystem and metadata constraints, recover safely from known failures, prove input preservation, compare repeat outputs, and distinguish idempotency from deterministic execution and exactly-once effects.

**Learning sequence:** read §§2–5, predict each outcome, run the numbered blocks, compare bytes and statuses, complete the mini-project, inject failures and finish the independent assessment. Approximately 3–5 hours is a proposed study estimate, not a measured completion time.

## 2. The problem: direct writes versus staged writes

A pathname is a directory entry used to find a filesystem object. Opening an existing regular file with truncating redirection (`>`) normally reduces it to length zero before the command starts writing. If a producer fails midway, the bytes already written are not automatically rolled back. `pipefail` reports failure but does not restore the old file. Reuse File 36 rather than treating exit codes as transactions.

```text
Unsafe direct write:
reader -> report.tsv (old complete bytes)
writer opens report.tsv with truncation
reader -> report.tsv (empty or partial new bytes)
writer fails -> old result is gone

Staged single-file publication:
reader -> report.tsv (old complete bytes)
writer -> .stage.ABC123 (private candidate)
                 | pipeline OK? schema OK? independent oracle OK?
                 +-- no --> discard candidate; keep old report
                 +-- yes -> rename within same filesystem
reader -> report.tsv (new complete bytes)
```

The candidate must be a separate file, not a hard link to the destination. The candidate directory is private; a leading dot in its name is merely a naming convention, not a security mechanism. Use separate input, output and evidence paths. Do not create a temporary name with `mktemp -u` and then open it later; create the file immediately with `mktemp` [S3]. Never redirect to a source filename, reuse a shared scratch filename, or run cleanup against a wildcard in a real directory.

### 2.1 Working vocabulary

| Term | Meaning in this lesson |
|---|---|
| Raw input | Immutable source bytes used by the job |
| Candidate / stage | Unpublished result, not yet authoritative |
| Validation gate | Checks that must pass before publishing |
| Published result | One agreed pathname readers may consume |
| Commit point | Successful rename for the namespace change |
| Rollback | Explicit recovery procedure using a verified previous result; not supplied automatically by rename |
| Atomic visibility | Readers opening the published name see one complete version or the other, under the declared contract |
| Durability | Ability to survive failures such as a crash, subject to filesystem/device guarantees |

## 3. How rename works internally

On a suitable local filesystem, a successful `rename(old,new)` updates names without requiring application-level copying of file contents. Replacing an existing target is an atomic name operation; a reader that already opened the old file can continue using its old descriptor. Other hard links to that old object also remain references to it. This is not a global snapshot and cannot make independent file replacements into one transaction [S1, S5]. A destination symlink is itself replaced by rename; nevertheless this lesson refuses symlink destinations as an explicit policy.

```text
Before commit:  published.tsv --> inode A --> OLD
                .stage.XYZ    --> inode B --> NEW
                reader fd 3   --> inode A
After commit:   published.tsv --> inode B --> NEW
                reader fd 3   --> inode A --> OLD until closed
```

The atomicity claim assumes an existing normal destination, a candidate completely written and closed, compatible same-filesystem rename semantics, and no interfering writer. A previously absent target remains absent until successful creation of its name. A reader that opens the pathname twice may see two versions. A reader that enumerates a directory may see temporary names. A job that reads two separate outputs may observe a mixed generation. Do not modify the candidate after rename, including through an already-open writing descriptor. Readers must open the published name once per coherent read.

### 3.1 Filesystems and `mv`

GNU `mv` is a command, not the rename system call. By default it may copy and then remove a source when rename across filesystems cannot be performed. That fallback does not provide the same atomic replacement guarantee. GNU `mv -T` prevents interpreting an existing destination directory as a container; it does not prove the destination is safe. On the reference Coreutils 9.7 use `mv --no-copy -T -- "$tmp" "$dest"` to refuse copying [S2]. Check local `mv --help` first; do not assume this flag on BSD, BusyBox or older versions. On an admitted older GNU version, the roadmap uses `mv -T` with a trusted same-directory ordinary-file target; no cross-filesystem or mount-point targets. If this contract cannot be established, stop rather than improvise a copy. `stat -c %d` compares device IDs, a useful diagnostic but not proof of rename eligibility across mount boundaries. Avoid destinations that are bind mounts or separately mounted files.

### 3.2 Atomic visibility is not durability

```text
Application write -> kernel cache -> storage device
                fsync(candidate) -> request durable file contents/metadata
                rename(candidate, final) -> namespace commit
                fsync(parent directory) -> request durable directory entry
```

This is a conceptual sequence for a same-directory durable publication implementation, not an executable durability guarantee. Check every operation, including close/write errors and synchronization failures. File `fsync` alone does not necessarily persist the directory entry; directory synchronization matters [S4]. `mv` success alone is not that protocol. Shell `sync` is not a substitute for a verified application-level error-handling and storage contract. Filesystems, virtual disks, devices, NFS and other remote systems differ; a remote error may even be ambiguous about whether the rename took place [S1]. An error after the rename may mean the new file is already visible. Report that as a post-commit or ambiguous outcome and inspect the published state; never assume the old report survived. This lesson does not simulate power loss or claim crash consistency.

### 3.3 Permissions, metadata and concurrent writers

Replacing a pathname normally publishes the candidate's inode and metadata, not the old inode's permissions, owner, ACLs, xattrs or security labels. A temporary file created by `mktemp` with `umask 077` is private; our report policy is mode 0600, appropriate only for this single-user lab. In production explicitly set and validate intended permissions, ownership and access controls before commit, with authorization. Do not make files world-writable to fix an error. Directory permissions and sticky-bit rules also matter.

Two writers can each create a valid candidate and each successfully rename; the later replacement can overwrite the earlier update. Atomic rename is not isolation or a compare-and-swap operation. This lab assumes one authorized writer in a private directory, no adversarial changes, no mount changes and immutable inputs. A cooperating local process can use `flock` on a separate stable lock file held throughout read/validate/commit, not on the replaced report inode. Locks are advisory and remote behavior varies [S8]. Do not delete/recreate a lock file while another participant might hold its old inode. Full lock protocols and distributed transactions belong to later modules. A pre-check for symlinks or permissions cannot remove a time-of-check/time-of-use race in an attacker-writable directory.

## 4. Idempotency, determinism and reproducibility

**Idempotency** means repeating an operation with the same intended input and operation identity does not compound its intended effect. In state notation, for a fixed input x, F(F(S,x),x) = F(S,x) under the defined state contract. Replacing a derived report with the same bytes is content-idempotent; appending the same records again generally is not. A deterministic operation yields the same output given the same specified inputs/settings. Reproducibility additionally requires recording and controlling the relevant environment and inputs (File 39).

| Example | Deterministic? | Idempotent under stated contract? |
|---|---|---|
| Append fixed three records each run | Yes for same initial state | No: six rows after two runs |
| Replace with fixed sorted report | Yes for fixed input, locale and versions | Yes for content, not necessarily metadata |
| Replace only if verified bytes differ | Yes for fixed contract | Repeated equal content does not replace the inode |
| Write current run timestamp into result | Not deterministic with time omitted from inputs | Content may change on every run |

Idempotency is not exactly-once processing. Network retries, external billing, notifications and database writes need separate operation keys/transaction protocols. Our no-op comparison avoids rewriting unchanged bytes but reading the old file may change access time; diagnostics/audit entries may also grow. We claim only content idempotency and no replacement on an equal valid result, not that every aspect of system state stays unchanged. `cmp -s` exit 0 indicates equality, 1 difference, 2 trouble [S7]; only 1 authorizes replacing a differing validated report under this policy. Treat comparison errors as stop conditions.

### 4.1 Worked calculations and cost

Three transactions of 1200, 800, and 300 cents total 2300 cents. East has 2 rows and 1500 cents, west has 1 row and 800 cents. A correct summary has 2 data rows plus one header. Appending the report twice would create repeated headers and duplicate summary rows; replacing a verified report twice preserves 2 rows and the same 2300-cent total. Never aggregate unvalidated numbers.

For an illustrative 120 MB source, 20 MB existing output and 20 MB candidate, steady storage for these files during staging is 160 MB, or about 152.59 MiB (160,000,000 / 1,048,576). Incremental additional space relative to the original 140 MB state is at least 20 MB plus metadata, temporary sorting space, logs and possible backup overhead. Old versions may remain allocated while readers hold them open. If a separate 20 MB rollback copy also exists, the simple sum is 180 MB (~171.66 MiB). These are theoretical lower-bound file-size calculations, not actual allocation measurements. `df -h .`, `df -i .` and an explicit budget are admission checks, not a guarantee against quotas or concurrent allocation. For small unchanged results, `cmp` can require reading both files; compare time and I/O versus unnecessary replacement. No universal performance improvement is claimed.

## 5. Command reference and safe lab admission

| Command | Intent | Important limitations |
|---|---|---|
| `mktemp output/.stage.XXXXXX` | Create unique file beside destination | Status must succeed; path must be trusted |
| `mktemp -d ./lab.XXXXXX` | Create private workspace | Do not use `-u`; ordinary user only |
| `trap '...' EXIT` | Cleanup on normal shell exit | Not SIGKILL, kernel crash or guaranteed power-loss recovery |
| `cmp -s -- A B` | Byte equality | Distinguish difference from error |
| `mv --no-copy -T -- A B` | Rename with no copy fallback (GNU 9.7) | Explicitly authorized replacement; no cross-FS fallback |
| `stat -c '%d:%i:%a' FILE` | Inspect device, inode and mode | GNU formatting; not a durability proof |
| `sha256sum -c MANIFEST` | Check input bytes against recorded hash | Reference must be trusted; not semantic validation |
| `flock -n FILE COMMAND` | Optional cooperative lock | Advisory; not a substitute for an authorized private tree |

Before setup, inspect `df -h .` and `df -i .` in your approved parent and verify the budget below. Use a dedicated Bash session in an authorized writable private parent on guest-native Linux or an authorized VM/WSL Linux filesystem. No sudo, install, real production data, remote mounts or expensive compute. All examples operate only on synthetic fixtures. Resource policy: at most 64 KiB per project input, at most 100 records, amounts ≤ 999999 cents, scratch budget 10 MiB, allow at least 10 MiB free space and enough inodes, per-demo timeout 10 seconds (test-suite timeout 30 seconds). These bounds are local design decisions, not a full process sandbox. Use trusted installed tools; record versions. On absent `--no-copy`, study documented outputs and use the roadmap's controlled `-T` alternative only under its assumptions; native mastery remains pending on untested environments. Do not install anything just for this lesson.

All numbered Bash blocks are runnable in order in the dedicated shell. Each is self-checking and returns nonzero on unexpected results; stop after any unexpected status. Subshells isolate demonstration settings. Expected output shown is a learning oracle; §12 records actual execution in a separate environment. Do not copy snippets onto personal files. Commands writing to output paths intentionally create/replace only the named synthetic files.

### B01 — Create the lab and golden fixtures

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
umask 077
export LC_ALL=C
lab=$(mktemp -d ./linux-stage37.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input expected output evidence || exit 1
printf 'b\nc\n' > input/set2.txt || exit 1
printf 'old\n' > input/old.txt || exit 1
printf 'id\tregion\tamount_cents\nt1\teast\t1200\nt2\twest\t800\nt3\teast\t300\n' > input/transactions.tsv || exit 1
printf 'id\tregion\tamount_cents\nt1\teast\t1200\nt1\twest\t800\n' > input/duplicate.tsv || exit 1
printf 'id\tregion\tamount_cents\nt1\teast\tbad\n' > input/bad.tsv || exit 1
printf 'id\tregion\tamount_cents\n' > input/empty.tsv || exit 1
printf 'id\tregion\tamount_cents\nt1\tnorth\t0\n' > input/region.tsv || exit 1
printf 'region\tcount\tamount_cents\neast\t2\t1500\nwest\t1\t800\n' > expected/report.tsv || exit 1
sha256sum input/*.txt input/*.tsv expected/report.tsv > evidence/input.sha256 || exit 1
printf 'lab ready\n'
```

Expected: `lab ready`. Record `pwd -P`, tool versions, capacity and `stat -f -c %T .` in your private notes. The fixture hashes are recorded before any exercise. They do not prove the fixture semantics; the golden report is hand-calculated.

## 6. Guided demonstrations: failure, staging and atomic visibility

### B02 — Observe the unsafe pattern on a disposable copy only

```bash
(
  cp input/old.txt output/unsafe.txt || exit 1
  (printf 'partial\n'; exit 7) > output/unsafe.txt
  rc=$?
  [ "$rc" -eq 7 ] && [ "$(cat output/unsafe.txt)" = partial ] || exit 1
  printf 'producer=%s disposable-copy=%s\n' "$rc" "$(cat output/unsafe.txt)"
)
```

Expected: `producer=7 disposable-copy=partial`. This is an intentionally wrong publication approach. Do not use it for the actual report. The original `input/old.txt` remains intact. A failing producer already changed its destination.

### B03 — Roadmap demonstration with explicit copy-fallback prevention

```bash
(
  set -o pipefail
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  if LC_ALL=C sort input/set2.txt > "$tmp" && cmp -s "$tmp" input/set2.txt; then
    mv --no-copy -T -- "$tmp" output/published.txt || exit 1
  else
    exit 1
  fi
) && cat output/published.txt
```

Expected:

```text
b
c
```

This is the roadmap's fixed-path demonstration strengthened by GNU `--no-copy`. The first destination is absent in a fresh workspace. If rerunning this block in the same trusted lab, replacement of this specific synthetic path is authorized. The conditional `&& cat` prevents reading an old output after a failed staging subshell. For a production-quality cleanup policy see §8; this simple trap does not handle cleanup errors or signals comprehensively. The already sorted source is the independent expected result in this bounded case.

### B04 — Observe the old descriptor after rename

```bash
(
  printf 'old\n' > output/reader.txt || exit 1
  exec 3< output/reader.txt || exit 1
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  printf 'new\n' > "$tmp" || exit 1
  [ "$(stat -c %d -- "$tmp")" = "$(stat -c %d -- output/reader.txt)" ] || exit 1
  mv --no-copy -T -- "$tmp" output/reader.txt || exit 1
  IFS= read -r old <&3 || exit 1
  exec 3<&-
  new=$(cat output/reader.txt) || exit 1
  [ "$old" = old ] && [ "$new" = new ] || exit 1
  printf 'already-open=%s newly-opened=%s\n' "$old" "$new"
)
```

Expected: `already-open=old newly-opened=new`. This controlled descriptor observation supports the rename model [S1, S5]; it is not an exhaustive concurrent reader stress test.

### B05 — Inspect hard links and metadata on disposable files

```bash
(
  printf 'old\n' > output/meta.txt || exit 1
  chmod 640 output/meta.txt || exit 1
  ln -- output/meta.txt output/old-link.txt || exit 1
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  printf 'new\n' > "$tmp" || exit 1
  mv --no-copy -T -- "$tmp" output/meta.txt || exit 1
  [ "$(stat -c %a -- output/meta.txt)" = 600 ] || exit 1
  [ "$(cat output/old-link.txt)" = old ] || exit 1
  printf 'published-mode=600 old-link=%s\n' "$(cat output/old-link.txt)"
)
```

Expected: `published-mode=600 old-link=old`. The project later refuses multiply linked targets to reduce surprises. This exercise intentionally demonstrates the underlying behavior on disposable files.

### B06 — Compare append versus replace

```bash
(
  printf 'record\n' > output/append-demo.txt || exit 1
  printf 'record\n' >> output/append-demo.txt || exit 1
  [ "$(wc -l < output/append-demo.txt)" -eq 2 ] || exit 1
  printf 'append-lines=2\n'
  printf 'record\n' > output/content-demo.txt || exit 1
  printf 'record\n' > output/content-demo.txt || exit 1
  [ "$(wc -l < output/content-demo.txt)" -eq 1 ] || exit 1
  printf 'replace-lines=1\n'
)
```

Expected: two lines `append-lines=2` and `replace-lines=1`. Direct redirection here illustrates only mathematical content behavior on a scratch copy; it is not a safe replacement algorithm.

## 7. Failure model and safe decision policy

| Failure point | Expected old result | Required action |
|---|---|---|
| Input missing, unauthorized or invalid | Unchanged | Reject before staging |
| Candidate creation failure | Unchanged | Stop; inspect path, permissions and capacity |
| Producer/consumer failure | Unchanged | Discard candidate; preserve per-stage evidence |
| Candidate differs from golden output | Unchanged | Reject; investigate transformation, not just syntax |
| Comparison trouble | Unchanged before commit | Stop, do not treat as different |
| Destination symlink, directory or hard-link conflict | Unchanged | Reject; do not follow or overwrite |
| Rename fails before commit on the admitted local filesystem | Existing target remains | Record error; inspect actual state before retry |
| Signal or error after commit | New result may be visible | Inspect actual published result; record uncertainty |
| SIGKILL before commit | Old target normally remains; stage may survive | Inspect owned stale file only after proving no live writer |
| Power failure | Not determined by this lesson | Storage-specific recovery and durability protocol |

Signals: `trap` can handle ordinary shell exits and selected catchable signals, but SIGKILL and SIGSTOP cannot be caught [S6]. Avoid indiscriminate `rm output/.stage.*`; another run may own a matching name. An operator should identify ownership, run identity and writer liveness; only then remove an explicitly approved stale file. Do not claim rollback from an unverified backup. Keep independent backups if required, validate their bytes and document restore policy. Restoring a backup should itself use a validated publication operation. A report can be committed even if a subsequent logging or cleanup step fails; do not conflate return status after commit with the old report being preserved.

## 8. Integrated mini-project — publish a validated transaction summary

### 8.1 Problem, contract and design

Business scenario: a synthetic batch generates a regional transaction summary for a downstream dashboard. The public report must never be replaced with a partial or invalid result. The exact data contract is a bounded simple ASCII TSV (not general CSV or arbitrary TSV): one known header, three fields, ID `t` followed by 1–5 ASCII digits, unique ID, region east/west, nonnegative integer cents in canonical form (no leading zeros except zero), 1–100 records, max 64 KiB. Rows must end in LF for this contract. No tabs inside fields or quoting. Reject all unexpected data; do not silently skip invalid records. The supplied oracle is the fixed three-record fixture, so this is a **fixture-specific verified workflow**, not a general transaction service. A new dataset requires a separately calculated new expected report. For arbitrary inputs a separate trusted semantic verifier must replace the golden-fixture gate; do not generate the oracle from the same implementation being tested.

Output: `region\tcount\tamount_cents` header, deterministic C-locale region order, counts and integer sums. Output policy: explicitly authorized replacement of only `output/report.tsv` under a trusted private single-writer workspace. Existing target must be a plain owned regular file, single hard link, mode 0600; symlinks (including dangling) and directories refused. All other files are preserved. Staging and target are ordinary files in the same output directory. Explicit failure injection uses known modes, never dynamically evaluates commands from input.

```text
input file -> preflight size/framing -> strict AWK schema and aggregation
              -> sort -> separate candidate -> compare hand-calculated oracle
              -> compare current report (equal = no-op; trouble = stop)
              -> verify target policy -> rename -> published report
```

### B07 — Create the project script and seed the authorized old report

```bash
cat > publish.sh <<'BASH'
#!/usr/bin/env bash
set -o pipefail
export LC_ALL=C
umask 077
[ "$(id -u)" -ne 0 ] || exit 10
[ "$#" -eq 2 ] || exit 10
case "$1" in transactions|duplicate|bad|empty|region|missing|large|unterminated) ;; *) exit 10;; esac
case "$2" in normal|producer-fail|wrong-output) ;; *) exit 10;; esac
src="input/$1.tsv"
mode=$2
dest=output/report.tsv
# All paths are relative to the admitted private lab; never run in another tree.
[ -d output ] && [ ! -L output ] && [ -O output ] || exit 11
[ "$(stat -c %a -- output)" = 700 ] || exit 11
[ -f "$src" ] && [ ! -L "$src" ] && [ -r "$src" ] || exit 12
size=$(wc -c < "$src") || exit 12
[ "$size" -gt 0 ] && [ "$size" -le 65536 ] || exit 12
# Inspect final byte without command-substitution loss of newline/NUL.
last=$(tail -c 1 -- "$src" | od -An -tu1) || exit 12
[ "${last//[[:space:]]/}" = 10 ] || exit 12
safe_target() {
  [ ! -L "$dest" ] || return 1
  if [ -e "$dest" ]; then
    [ -f "$dest" ] && [ -O "$dest" ] || return 1
    [ "$(stat -c %h -- "$dest")" = 1 ] || return 1
    [ "$(stat -c %a -- "$dest")" = 600 ] || return 1
  fi
}
safe_target || exit 13
tmp=$(mktemp output/.stage.XXXXXX) || exit 14
cleanup() {
  rc=$?
  trap - EXIT
  if ! rm -f -- "$tmp"; then
    printf 'stage cleanup failed; inspect commit state\n' >&2
    [ "$rc" -ne 0 ] || rc=19
  fi
  exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
produce() {
  if [ "$mode" = producer-fail ]; then
    printf 'east\t2\t1500\n'
    return 7
  fi
  if [ "$mode" = wrong-output ]; then
    printf 'east\t2\t1501\nwest\t1\t800\n'
    return 0
  fi
  awk -F '\t' '
    NR==1 { if ($0!="id\tregion\tamount_cents") bad=1; next }
    { if (NR>101 || NF!=3 || $1 !~ /^t[0-9]+$/ || length($1)>6 ||
          ($2!="east" && $2!="west") ||
          $3 !~ /^(0|[1-9][0-9]*)$/ || length($3)>6 || seen[$1]++) {bad=1; next}
      n[$2]++; s[$2]+=$3 }
    END { if (bad || NR<2) exit 2;
          for (k in n) printf "%s\t%d\t%d\n",k,n[k],s[k] }
  ' "$src"
}
# The header and pipeline are one checked group; stdout is only candidate data.
if ! { printf 'region\tcount\tamount_cents\n' && produce | sort; } > "$tmp"; then
  exit 15
fi
cmp -s -- "$tmp" expected/report.tsv || exit 16
safe_target || exit 13
if [ -e "$dest" ]; then
  cmp -s -- "$tmp" "$dest"
  comparison=$?
  case "$comparison" in
    0) printf 'unchanged\n'; exit 0;;
    1) ;; # authorized replacement of different bytes
    *) exit 17;;
  esac
fi
# GNU Coreutils 9.7: explicitly forbid copy fallback.
mv --no-copy -T -- "$tmp" "$dest" || exit 18
printf 'published\n'
BASH
bash -n publish.sh || exit 1
cp input/old.txt output/report.tsv || exit 1
chmod 600 output/report.tsv || exit 1
printf 'project ready\n'
```

Expected: `project ready`. The AWK state is bounded by the declared input size and unique ID limit; amounts are small integers whose sums are exactly representable. A 100-row maximum gives 100 × 999999 = 99,999,900 cents, below the exact integer limit of common double-based AWK arithmetic. The script deliberately keeps no dynamic path from untrusted records. The grouped command depends on Bash `pipefail` and an explicit checked conditional; `set -e` alone would not be sufficient. The sort order is pinned by `LC_ALL=C`. The signal traps handle ordinary INT/TERM, not every abnormal termination. Cleanup operates on only the exact temporary pathname. There is a small interval between creation and trap installation, and a signal after rename is a potential ambiguous success. No adversarial or concurrent writers are allowed.

| Project exit | Meaning |
|---|---|
| 10–11 | Admission or workspace policy failure |
| 12 | Source or framing/size failure |
| 13 | Unsafe destination |
| 14 | Candidate creation failure |
| 15 | Candidate pipeline failure |
| 16 | Golden-report comparison failed |
| 17 | Comparison with existing report failed |
| 18 | Rename command failed |
| 19 | Cleanup failed (when no earlier failure code) |
| 130 / 143 | INT / TERM trap requested exit; inspect commit state |
| 0 | Candidate accepted and either published or unchanged |

### B08 — Inject pre-commit failures and prove preservation

```bash
(
  old=$(sha256sum -- output/report.tsv) || exit 1
  assert_reject() {
    name=$1; mode=$2; wanted=$3
    bash publish.sh "$name" "$mode"
    rc=$?
    [ "$rc" -eq "$wanted" ] || exit 1
    [ "$(sha256sum -- output/report.tsv)" = "$old" ] || exit 1
    leftover=$(find output -maxdepth 1 -name '.stage.*' -print) || exit 1
    [ -z "$leftover" ] || exit 1
    printf '%s/%s rejected=%s old=unchanged\n' "$name" "$mode" "$rc"
  }
  assert_reject transactions producer-fail 15
  assert_reject transactions wrong-output 16
  assert_reject duplicate normal 15
  assert_reject bad normal 15
  assert_reject empty normal 15
  assert_reject region normal 15
  assert_reject missing normal 12
  head -c 65537 /dev/zero > input/large.tsv || exit 1
  printf 'id\tregion\tamount_cents\nt1\teast\t1' > input/unterminated.tsv || exit 1
  assert_reject large normal 12
  assert_reject unterminated normal 12
)
```

Expected: nine rejection lines in the order above, each with the specified status and `old=unchanged`. The fault modes test pipeline and semantic rejection separately. The two added synthetic inputs are created only in the private workspace and are not part of the initial immutable manifest. The script never opens the published report with truncating redirection. The first seven checks and the last two generated boundary fixtures all prove the same prior hash and no owned stage leftover after normal exit.

### B09 — Publish, rerun and prove content idempotency

```bash
(
  bash publish.sh transactions normal || exit 1
  cmp -s -- output/report.tsv expected/report.tsv || exit 1
  old=$(sha256sum -- output/report.tsv) || exit 1
  identity=$(stat -c '%d:%i' -- output/report.tsv) || exit 1
  bash publish.sh transactions normal || exit 1
  [ "$(sha256sum -- output/report.tsv)" = "$old" ] || exit 1
  [ "$(stat -c '%d:%i' -- output/report.tsv)" = "$identity" ] || exit 1
  [ "$(wc -l < output/report.tsv)" -eq 3 ] || exit 1
  printf 'same-bytes-and-inode\n'
  cat output/report.tsv
)
```

Expected (tabs represented as `\t` below):

```text
published
unchanged
same-bytes-and-inode
region	count	amount_cents
east	2	1500
west	1	800
```

The first successful run replaces the old report; the second skips the rename entirely because the validated candidate is byte-identical. The identity check does not by itself prove the absence of a rename (inodes can be reused); here it corroborates the explicit no-op path and exact byte comparison. The three-line count is the header plus two rows, not three transaction events.

### B10 — Reject unsafe destination types and preserve the accepted report

```bash
(
  mv --no-copy -T -- output/report.tsv output/saved-report.tsv || exit 1
  trap 'if [ ! -e output/report.tsv ] && [ ! -L output/report.tsv ]; then mv --no-copy -T -- output/saved-report.tsv output/report.tsv; fi' EXIT
  ln -s -- ../input/old.txt output/report.tsv || exit 1
  bash publish.sh transactions normal; rc=$?
  [ "$rc" -eq 13 ] && [ -L output/report.tsv ] || exit 1
  [ "$(cat input/old.txt)" = old ] || exit 1
  rm -- output/report.tsv || exit 1 # remove only the lab symlink, not its referent
  ln -s -- nonexistent output/report.tsv || exit 1
  bash publish.sh transactions normal; rc=$?
  [ "$rc" -eq 13 ] && [ -L output/report.tsv ] || exit 1
  rm -- output/report.tsv || exit 1
  mkdir output/report.tsv || exit 1
  bash publish.sh transactions normal; rc=$?
  [ "$rc" -eq 13 ] && [ -d output/report.tsv ] || exit 1
  rmdir output/report.tsv || exit 1
  ln -- output/saved-report.tsv output/report.tsv || exit 1
  bash publish.sh transactions normal; rc=$?
  [ "$rc" -eq 13 ] && [ "$(stat -c %h output/report.tsv)" -eq 2 ] || exit 1
  rm -- output/report.tsv || exit 1
  mv --no-copy -T -- output/saved-report.tsv output/report.tsv || exit 1
  trap - EXIT
  cmp -s -- output/report.tsv expected/report.tsv || exit 1
  printf 'symlink dangling-symlink directory hard-link: rejected; report restored\n'
)
```

Expected: `symlink dangling-symlink directory hard-link: rejected; report restored`. This deliberately swaps only the synthetic report pathname in a dedicated test, with no live reader. It is a fault-injection exercise, not a production recovery pattern. If any check fails, stop and inspect the exact named paths; the EXIT trap restores only when the destination is absent. No real symlinks or shared data are involved. A wrong-mode destination may be tested separately without loosening access permissions on a real file.

### B11 — Verify original input and final output

```bash
(
  sha256sum -c evidence/input.sha256 || exit 1
  cmp -s -- expected/report.tsv output/report.tsv || exit 1
  leftover=$(find output -maxdepth 1 -name '.stage.*' -print) || exit 1
  [ -z "$leftover" ] || exit 1
  printf 'input and golden output verified; no stage leftovers\n'
)
```

Expected: 8 checksum OK lines and `input and golden output verified; no stage leftovers`. Keep private synthetic evidence until review. When finished, exit the dedicated shell and remove only the explicitly identified lab directory using the upstream safe cleanup policy after confirming its absolute path, ownership, no live processes and no valuable content. No broad deletion command is necessary.

## 9. Troubleshooting and engineering applications

| Symptom | Diagnostic | Correct action |
|---|---|---|
| Empty or partial public output | Check whether redirection targeted final file | Recover from verified backup; stage future writes |
| Nonzero pipeline but candidate has plausible rows | Inspect File 36 per-stage statuses | Reject candidate regardless of appearance |
| `mv` copies unexpectedly | Check destination filesystem/mount and flags | Stop; stage beside target; use supported no-copy guard |
| Destination is directory | Inspect exact path and symlinks | Refuse; use `-T` only after admission |
| Permission denied | Inspect owner/mode and directory permissions | Request authorized access or use private lab; no sudo workaround |
| Repeated run changes output | Compare bytes, input hashes, locale, headers and time-dependent fields | Stabilize contract and separate run metadata |
| Report replaced but command reports later error | Inspect actual report checksum and evidence | Record post-commit uncertainty; do not blindly retry side effects |
| Leftover stage after crash | Verify ownership/run identity and process liveness | Clean only explicitly owned abandoned stage |
| Old reader sees old data | Inspect descriptor lifetime | Reopen for next coherent version; not evidence of rename failure |
| Two reports disagree | Review generation IDs and reader protocol | Single-file atomicity is insufficient; later versioned publication protocol |

Diagnostic sequence: reproduce on small authorized fixtures → confirm environment, paths and resource budget → inspect pipeline statuses → independently compare candidate → inspect destination type and policy → identify commit phase → verify actual final bytes → document and retest. Never repair by suppressing errors, deleting prior good results or bypassing validation.

Industry handoffs: software/backend engineering uses safe generated configuration replacement; data engineering uses validated local ETL outputs and versioned dataset manifests; DevOps/SRE uses staged reports and release artifacts with explicit rollback; ML/MLOps uses dataset manifests and model metadata without exposing incomplete versions; GenAI and agentic systems publish sanitized evaluation summaries with bounded side effects. Model weights, object stores, databases and distributed workflows need their own publication/transaction protocols. Do not treat object-store rename emulation as local POSIX rename. For AI infrastructure, staging may temporarily increase disk use and old readers may retain large objects; budget and measure later. Reuse this workflow in Lab 08 and Projects 01–03, not as a substitute for their full acceptance criteria.

## 10. Independent practice, assessment and mastery gate

Work without copying the project answer. Use a fresh lab and synthetic data only.

1. Given `east: 10, 20; west: 5` in integer cents, calculate count and sum per region by hand; create a new golden report independently. Adapt the validator to the declared simple format and reject malformed/duplicate rows.
2. Seed a known old report. Produce one valid record then fail. Demonstrate unchanged old hash, nonzero status and no stage leftover on normal exit.
3. Produce syntactically valid but wrong totals with status zero. Demonstrate that the golden comparison rejects the result before rename.
4. Publish a correct report, then rerun with identical input. Prove byte equality and a no-op by explicit status and inode observations. Change one valid input value and independently update the expected oracle; publish again only when both agree.
5. In a separate disposable directory, open an old reader descriptor before replacement. Predict what existing and new descriptors read. Explain why this does not guarantee multi-file consistency.
6. Explain what happens if the target directory becomes unavailable, if a signal arrives after rename, or if a crash happens before directory synchronization. These are conceptual cases; do not fill disks, remount filesystems, kill unrelated processes or simulate power failures.

### Knowledge check (answer before reading cues)

| Question | Answer cue |
|---|---|
| Does `pipefail` restore old bytes? | No, detection only |
| Why stage beside the destination? | Avoid copy fallback and satisfy rename filesystem requirement |
| Does `mv -T` prevent replacement? | No; it changes destination interpretation |
| Why not `mktemp -u`? | Does not reserve/create the file; race risk |
| Can an open reader still see old data? | Yes, descriptor references old object |
| Is rename a durable transaction? | No; file and directory synchronization and storage contract matter |
| What does `cmp` status 2 mean? | Trouble, not ordinary difference |
| Are repeated appends idempotent? | No for the record-count/content contract |
| Do equal hashes prove correct totals? | Only byte equality against trusted reference; independent semantic oracle needed |
| Are traps sufficient after SIGKILL? | No |
| Is one successful rename enough for multiple outputs? | No |
| Can successful duplicate content change metadata? | Yes, unless the no-op policy avoids replacement; even reads may update atime |

### Proposed rubric and evidence

| Criterion | Points | Evidence |
|---|---:|---|
| Mechanism and scope reasoning | 20 | Explain name/inode/descriptor, atomicity vs durability, single writer |
| Safe workspace and staging | 20 | Non-root, private path, safe temp creation, target checks, no unsafe cleanup |
| Failure handling and independent validation | 30 | Golden result, at least two different failure classes, prior report preservation |
| Idempotency and correct publication | 20 | Two repeat runs, no-op proof, authorized changed-input case |
| Documentation and troubleshooting | 10 | Version, locale, commands, observed statuses, limitations and recovery |

Pass proposal: at least 80/100, at least 70% in each category, and all mandatory correctness/safety gates. Any unsafe overwrite, unvalidated publication, missing failure evidence or false durability claim vetoes mastery. If required tools are missing, study source-based demonstrations but mark live mastery pending. Record actual commands, stdout/stderr/status, input/output hashes, independent totals, exact resource budget, failure matrix, cleanup and limitations. No learner execution is asserted. Revisit failed exercises before moving to File 38. Repeat the lab independently after 1–3 days as an optional revision plan.

## 11. Technical source register

Retrieved 2026-12-06; links are authoritative documentation/manuals, cross-checked selectively with local command behavior. Statements are paraphrased, with local observed behavior limited to the reference build.

- [S1] Linux [rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html): atomic replacement, old descriptors/hard links, errors and remote caveats.
- [S2] GNU [mv(1)](https://man7.org/linux/man-pages/man1/mv.1.html): `-T`, `--no-copy`, replacement options. Local `mv --help` corroborates flags in 9.7.
- [S3] GNU [mktemp(1)](https://man7.org/linux/man-pages/man1/mktemp.1.html): unique file/directory creation, permissions and unsafe dry-run behavior.
- [S4] Linux [fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html): file synchronization and parent directory distinction.
- [S5] Linux [open(2)](https://man7.org/linux/man-pages/man2/open.2.html): open descriptors and relationship to paths, creation/truncation.
- [S6] Linux [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html): signal behavior and uncatchable signals.
- [S7] GNU [cmp(1)](https://man7.org/linux/man-pages/man1/cmp.1.html): byte comparison and statuses.
- [S8] util-linux [flock(1)](https://man7.org/linux/man-pages/man1/flock.1.html): cooperative locking interface and filesystem limitations; conceptual only here.
- [S9] GNU [bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html): redirection, traps, pipelines and statuses.
- [S10] GNU [stat(1)](https://man7.org/linux/man-pages/man1/stat.1.html): inode/device/mode/link-count inspection.

Direct retrieval of GNU mv, mktemp, Bash builtins chapters and the POSIX Open Group rename page failed. Alternative authoritative manuals and local execution evidence were used. Not all sources are independent implementations, and exhaustive line-by-line multi-source corroboration remains pending. Documentation may be newer than the installed release; local version/help and tests delimit the demonstrated behavior. No external source establishes the particular synthetic project contract or rubric; those are lesson-specific design choices.

## 12. Authoring execution evidence and correction review

**Environment and method:** Debian GNU/Linux 13 (trixie), Bash 5.2.37, GNU Coreutils 9.7, local overlayfs workspace. The authoring harness created a private directory, dropped to UID/GID 65534 (ordinary unprivileged account), used a minimal PATH, C locale, umask 077 and no shell startup files. Each of the 11 actual Bash blocks was syntax-checked and executed in order in that workspace, with a 30-second harness timeout per block and a 10-second timeout on each additional check. The harness independently compared exact stdout and empty stderr for the main blocks, and verified the final report using a separate Python CSV reader and integer summation. The user does not need Python to complete the lesson. No installations, mount changes, real data or production writes were used. Temporary authoring data was cleaned after the tests. These observations are not learner-machine results.

**Source/tree review:** Entire available module roadmap (1670 lines), attached prompt (897 lines), and Computer Fundamentals tree (942 lines) were read programmatically; the original 72-line subtree, including its root, was extracted and normalized only for parent indentation. The three matched exactly: 39 lessons, eight labs, three projects, nine support documents = 59 Markdown files, 12 child directories. The exact older named upstream revision is not available. The preceding File 36 was inspected for scope alignment. No previous lesson was modified; all 17 available previous files (20–36) match their pre-work SHA-256 digests.

| Block | Observed exit | Actual output (escaped, selected where lengthy) |
|---|---:|---|
| B01 | 0 | `'lab ready\n'` |
| B02 | 0 | `'producer=7 disposable-copy=partial\n'` |
| B03 | 0 | `'b\nc\n'` |
| B04 | 0 | `'already-open=old newly-opened=new\n'` |
| B05 | 0 | `'published-mode=600 old-link=old\n'` |
| B06 | 0 | `'append-lines=2\nreplace-lines=1\n'` |
| B07 | 0 | `'project ready\n'` |
| B08 | 0 | `9 expected rejection lines, old hash unchanged, no stage leftovers` |
| B09 | 0 | `'published\nunchanged\nsame-bytes-and-inode\nregion\tcount\tamount_cents\neast\t2\t1500\nwest\t1\t800\n'` |
| B10 | 0 | `'symlink dangling-symlink directory hard-link: rejected; report restored\n'` |
| B11 | 0 | `8 checksum OK lines; final equality and no stage leftovers` |

**Additional authoring-only checks:** These were not extra required learner code blocks. Four checks passed: wrong target mode rejected (13), absent-target publication succeeded, direct rename of a disposable regular file onto a directory rejected while preserving both names, and simulated `mv` failure (a fixed stub in a private test PATH returned 77) yielded project exit 18, preserved old bytes and removed the stage. The last test injects a command failure rather than reproducing a kernel rename error. The direct directory collision is an actual native `mv` failure. Final successful retry restored the independently verified report. The two different test types must not be conflated.

Independent oracle: east 2/1500, west 1/800, 3 input records and 2300 cents total. The reference reader computed the same report bytes as the hand-written golden file and actual output. All eight initial fixture/reference hashes matched after the extra tests. B08 covered nine rejected input or pipeline modes, B10 four destination types; the extra wrong-mode and simulated rename checks are additional. B04 confirmed old/new descriptor values; B05 confirmed mode 0600 and unchanged old hard link. B09 confirmed equal content and inode identity on the explicit no-op path. No actual power-loss, mount-boundary, NFS, concurrent writer, full disk, SIGKILL or durability test was performed.

**Arithmetic review:** 120+20+20=160 MB; 160,000,000 / 1,048,576 ≈ 152.59 MiB; 180,000,000 / 1,048,576 ≈ 171.66 MiB; 100 × 999999 = 99,999,900; 1200+300+800=2300. File-size examples are theoretical lower bounds, not measured disk allocation.

**Correction and re-review:** The roadmap command was strengthened with version-checked `--no-copy`. The main project differentiates ordinary byte difference from comparison trouble, rejects nonregular/symlink/multiply linked or wrong-mode targets, preserves the original output on pre-commit failure, and skips equal content rather than replacing the inode. Review clarified that the fixed golden report constrains the project to its declared fixture, and that errors after commit do not prove rollback. The final runnable blocks were tested after these choices; no failed main or additional checks remain. Full portability and durability verification are explicitly incomplete.

## 13. Mandatory quality assurance and freeze review

The original prompt contains 76 module-level checks. Each is classified below for this individual file. Structural pass = exact inventory/path; bounded pass = specified local tests only; addressed = teaching guidance, not exhaustive verification; conditional = outstanding verification; deferred = owned by another scheduled file. A deferred criterion is not a verified module-wide pass.

| # | Original review criterion | Status | Basis |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Individual lesson adaptation; exact upstream and exhaustive verification pending |
| 2 | Curriculum alignment | Structural pass | §§1,12 three matching trees |
| 3 | Project tree coverage | Structural pass | §12 exact 59-file subtree; only scheduled File 37 created |
| 4 | Topic completeness | Addressed | §§2–10 all requested File 37 topics, not full module |
| 5 | Technical accuracy | Bounded pass | §§2–8 sources and local execution; durability not tested |
| 6 | Source verification | Conditional | §11 ten retrieved manuals, four direct retrieval failures |
| 7 | Learning sequence | Addressed | §1 prerequisites → concepts → lab → assessment |
| 8 | Beginner accessibility | Addressed | §§1–4 beginner analogies and diagrams |
| 9 | Technical depth | Addressed | §§3–8 metadata, descriptors, atomicity, durability, idempotency |
| 10 | Text and binary data accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 11 | Character encoding accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 12 | Data-volume calculation accuracy | Bounded pass | §§4,12 storage and transaction arithmetic |
| 13 | Large-file inspection | Deferred | Outside File 37 scope; retained in original module schedule |
| 14 | Grep accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 15 | Regular expression accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 16 | Shell quoting accuracy | Bounded pass | §§5–8 quoted fixed paths and explicit statuses |
| 17 | Ripgrep accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 18 | Field-extraction accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 19 | Dataset combination accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 20 | Sorting accuracy | Bounded pass | §§6,8 fixed C-locale sort; advanced sorting File 38 |
| 21 | Locale-dependent behavior | Bounded pass | LC_ALL=C pinned in setup and project |
| 22 | Deduplication accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 23 | Character transformation | Deferred | Outside File 37 scope; retained in original module schedule |
| 24 | Sed accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 25 | Safe file editing | Bounded pass | §§6–8 staged edits and preservation; no direct project write to published file |
| 26 | AWK processing accuracy | Bounded pass | §8 simple record/field parsing and schema checks |
| 27 | AWK transformation accuracy | Bounded pass | §8 integer aggregation and formatting |
| 28 | Aggregation accuracy | Bounded pass | §12 independent integer oracle |
| 29 | Bulk-processing accuracy | Deferred | Bulk processing belongs to Files 18–19 |
| 30 | Filename-handling safety | Addressed | Fixed quoted names only; arbitrary filenames owned by 18–19 |
| 31 | Stream splitting and formatting | Deferred | Stream splitting/formatting belongs to Files 20–21 |
| 32 | Binary inspection accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 33 | Encoding-conversion accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 34 | Base64 accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 35 | Line-ending normalization | Deferred | Outside File 37 scope; retained in original module schedule |
| 36 | CSV and TSV accuracy | Addressed | §8 restricted simple ASCII TSV contract; general CSV covered in 26–27 |
| 37 | Structured CSV parsing | Deferred | Outside File 37 scope; retained in original module schedule |
| 38 | JSON format accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 39 | Jq processing accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 40 | JSONL processing accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 41 | YAML processing accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 42 | Yq implementation compatibility | Deferred | Outside File 37 scope; retained in original module schedule |
| 43 | Compressed-stream processing | Deferred | Outside File 37 scope; retained in original module schedule |
| 44 | Log-processing accuracy | Deferred | Outside File 37 scope; retained in original module schedule |
| 45 | Data-validation accuracy | Bounded pass | §8 strict TSV, missing/empty/duplicate/size cases |
| 46 | Data-transformation correctness | Bounded pass | §8 golden comparison and negative tests |
| 47 | Streaming and memory behavior | Addressed | §4 disk budget and bounded state; File 35 owns streaming analysis |
| 48 | Pipeline failure handling | Bounded pass | §8 producer failure, status propagation and stage cleanup |
| 49 | Safe output publication | Bounded pass | §§3,6–8 same-directory staging, rename, 4 target collision tests; crash behavior untested |
| 50 | Idempotency and reproducibility | Bounded pass | §§4,8 repeat-run bytes and no-op inode observation; full reproducibility File 39 |
| 51 | Large-data processing | Deferred | File 38 owns large sorting and parallelism |
| 52 | Data provenance accuracy | Deferred | File 39 owns full manifests/provenance |
| 53 | Data-integrity verification | Bounded pass | 8 fixture hashes, prior report, independent output |
| 54 | ETL project accuracy | Addressed | §8 foundational transaction mini-project; complete ETL project pending |
| 55 | ML dataset profiling | Addressed | §9 downstream ML dataset manifest handoff |
| 56 | AI inference log-analysis project | Addressed | §9 downstream AI inference summary handoff |
| 57 | Command and pipeline verification | Bounded pass | §12 11 syntax/execution and four extra checks |
| 58 | Platform compatibility | Conditional | GNU 9.7 Linux only; other environments pending |
| 59 | Troubleshooting methodology | Addressed | §9 diagnostic loop and recovery |
| 60 | Evidence integrity | Addressed | §12 actual vs expected, simulated vs observed |
| 61 | Practical applicability | Addressed | §§6–10 practical and independent work |
| 62 | Practical safety and accessibility | Bounded pass | §5 non-root private lab; full resource isolation pending |
| 63 | Data protection | Bounded pass | §8 prior report preserved and target collision tests |
| 64 | Security and privacy | Addressed | Private synthetic data; no adversarial concurrency claimed |
| 65 | Redaction correctness | Deferred | Outside File 37 scope; retained in original module schedule |
| 66 | Resource and cost awareness | Addressed | §§4–5 finite budget and illustrative estimates |
| 67 | Laboratory coverage | Deferred | Lab 08 is scheduled separately; handoff §9 |
| 68 | Practical project coverage | Addressed | Mini-project tested; three full projects pending |
| 69 | Supporting document coverage | Deferred | Supporting documents scheduled separately |
| 70 | Prerequisite management | Conditional | §1 prerequisites; exact older revision missing |
| 71 | Scope management | Addressed | §1 boundaries; avoids reteaching File 36 and 38–39 |
| 72 | Learning outcomes | Addressed | §1 outcomes |
| 73 | Assessment coverage | Addressed | §10 mastery rubric |
| 74 | Industry relevance | Addressed | §9 relevant industry patterns |
| 75 | Structural consistency | Structural pass | Exact requested path and original tree |
| 76 | Objective fulfillment | Conditional | Reviewed candidate; unconditional freeze withheld |

**Finalization:** Version 1.0 is a reviewed lesson candidate, not an unconditionally frozen version. The exact named older upstream revision, exhaustive multi-source corroboration, cross-platform/utility-version verification, crash durability, multi-writer behavior, full resource isolation and full module laboratory/project/learner mastery evidence remain outstanding. The synthetic inputs, fixed golden report, strict schema, failure codes, GNU `--no-copy` choice, resource limits, single-writer policy and assessment rubric were designed specifically for this lesson. Do not treat bounded local checks as proof of production readiness. No prior files modified; previous freeze blockers remain. Further revisions require explicit authorization and a versioned review.

**Next scheduled file (38/59), subject to outstanding freeze requirements:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md`. Generate only on request.
