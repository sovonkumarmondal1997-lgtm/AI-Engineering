# Lab 08 — Failed-pipeline detection and safe output publication

**Discipline / stage:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/` → `Labs/`  
**File:** `08-failed-pipeline-detection-and-safe-output-publication.md`  
**Scheduled position:** 47/59; eighth of eight numbered laboratories.  
**Version:** 1.0 — reviewed laboratory candidate; unconditional freeze withheld.  
**Suggested learning time:** 150–180 minutes, excluding prerequisite remediation.

## 1. Purpose, scope and prerequisites

The supplied module roadmap, §6, Lab 08 (lines 1329–1339), requires a previous published result, good and invalid inputs, a producer writing a partial line before exiting 7, a trusted private destination, explicit stage statuses, staged validation, rename, independent failure injection, repeat execution and cleanup. Insufficient space is simulated rather than created by filling a disk. This lab implements those requirements and consolidates Lessons 34–39 without re-teaching their full theory. The original prompt's 76 review labels appear in §9. The normalized module tree agrees exactly across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md` (59 files, 12 child directories). The exact earlier `Computer_Fundamentals(2).md` revision named in the prompt and the bodies of Lessons 01–19 are unavailable in this workspace. Do not infer their completion or mastery from this lab.

| Prerequisite | Entry diagnostic (answer without AI) |
|---|---|
| Module 01 Bash and streams | Explain `$?`, stdout, stderr, quoting, and why a pipe transfers bytes rather than records. |
| Module 02 files and permissions | Explain directory write permission, file inode, symbolic link and hard link. |
| Lesson 34 | Distinguish empty file, invalid record, duplicate ID and valid zero. |
| Lesson 35 | Explain why a streaming pipe does not bound the consumer's retained state. |
| Lesson 36 | Predict `PIPESTATUS` for a producer exiting 7 and a consumer exiting 0. |
| Lesson 37 | Distinguish atomic visibility, durability, idempotency and deterministic output. |
| Lessons 38–39 | State scratch-space needs and the difference between byte integrity and semantic correctness. |
| Lab 03 | Recalculate a count and sum independently of AWK. |

Return to the owning lesson for each failed entry check. This is a consolidation exercise before the three projects, not a new production deployment. No cloud, real customer data, root, installation, destructive fault injection, real disk exhaustion or cross-filesystem publication.

**Measurable outcomes:** reproduce a masked upstream failure; capture all pipeline statuses in one assignment; reject an apparently complete report with a failed stage; reject a successful pipeline that produced wrong data; preserve the previous result on every tested pre-commit failure; verify input hashes; publish one validated file by rename; demonstrate byte-identical repeat execution and distinguish it from exactly-once processing; independently modify the workflow and defend the result.

## 2. Engineering model and contract

```text
 trusted immutable input + independent expected report
                |
       byte/schema validation ---- failure -> stop
                |
      producer | transform | sink
                |                       capture all stage statuses
      private candidate  <--------------- all zero required
                |
       exact output + input integrity ---- failure -> clean candidate
                |
       compare with previous report
         |                      |
       identical            different
         |                      |
       no-op            same-directory rename
         |                      |
          verified published file
```

The published name is the commit boundary for this one-file exercise. The producer, transformer and sink can all finish independently. A pipeline's overall status by default comes from its last stage; enabling Bash `pipefail` selects the rightmost nonzero status, not necessarily the first failure. `PIPESTATUS` records each stage, but subsequent commands replace it. Capture `$?` and the array together, immediately. [S01–S02]

Use this explicit state machine: **prepared → staging → checked → committed** or **rejected**. A failed stage may leave bytes in a candidate. That candidate is not a result. A successful rename changes the name-to-inode mapping; already-open descriptors can continue reading old data. [S03–S05] A crash after rename but before confirmation has an uncertain outcome from the caller's perspective. Do not blindly delete the destination or assume rollback.

| Design constraint | Laboratory policy |
|---|---|
| Workspace | Fresh `mktemp -d`, ordinary Linux user, mode 0700, known fixture names, trusted directory, single writer, no concurrent mutation. |
| Input | ASCII `t` followed by one to six digits, one space, integer 0–1000000 with canonical decimal spelling, then LF. IDs unique. |
| Resource bounds | 1–100 records, 1–4096 input bytes, maximum sum 100000000; report at most 128 bytes. No hard whole-process memory cap or quota. |
| Output | Exactly `count=N` LF `sum=S` LF. No timestamps or volatile fields in the report. |
| Oracle | Hand-computed expected report saved separately; Python checker validates source byte grammar, not the aggregation algorithm. |
| Status policy | All three stages must return zero, even if their bytes equal the oracle. |
| Publication | Candidate created in `output/` with mode 0600; `mv --no-copy -T` to a fixed destination. Reject symlinks, directories, multi-link destinations. Identical bytes mean no-op. |
| Cleanup | EXIT trap removes only the named candidate; HUP/INT/TERM handlers exit through cleanup; SIGKILL, kernel crash and cleanup errors are not recoverable by traps. |
| Evidence | Separate sanitized per-run logs, trusted original SHA-256 ledger, byte comparisons, exit codes and failure matrix. |

The report's maximum actual size under the contract is 24 bytes (`count=100\n` = 10; `sum=100000000\n` = 14). The 128-byte gate is a conservative acceptance budget, not a hard limit on writes. At most 4096 input bytes are accepted per run; with a previous 24-byte report and 24-byte candidate, logical payload co-residence is 4144 bytes, excluding fixtures, filesystem metadata, block allocation and evidence. Reserve at least 1 MiB free for the small lab (not a quota); do not treat `df` as a reservation or an ENOSPC guarantee. Integer sums are small enough for exact ordinary double arithmetic. No floating-point money model is implied; these are synthetic integer units.

### 2.1 Predict first

For guided input `t1 10`, `t2 5`, `t3 20`: count = 3, sum = 10 + 5 + 20 = 35. The previous report deliberately says count = 1, sum = 99. It is a valid old snapshot but not the new expected output. Before running, predict the results of: partial producer + successful consumer; all stages succeed but sum is 36; valid run; repeated identical run. Keep the predictions in a learner notebook.

## 3. Guided execution (B01–B10)

Run the ten **bash** blocks in order in the same fresh Bash terminal. Each block is executable, and its `text` output below is the expected invariant stdout (paths/hashes/version details are stored in evidence files rather than printed). Do not paste the output fences. The author tested the blocks as a non-root user; your own execution and assessment remain pending. If an assertion fails, stop, inspect only the private workspace and correct the cause rather than removing checks. Start again with a new workspace if required. Shell setup creates no files outside the fresh directory apart from normal shell process activity.

### B01 — Admit the environment and create fixtures

```bash
set -euo pipefail
export LC_ALL=C
umask 077
uid=$(id -u)
[[ $uid != 0 ]]
for tool in bash id mktemp mkdir cat printf chmod awk python3 sort wc cmp sha256sum mv stat grep rm rmdir ln head yes timeout df; do
    command -v "$tool" >/dev/null
 done
mv --help > /dev/null
# Do not use grep -q on a live help pipeline with pipefail.
help_text=$(mv --help)
[[ $help_text == *--no-copy* ]]
LAB=$(mktemp -d "${TMPDIR:-/tmp}/lab08.XXXXXXXX")
cd -- "$LAB"
chmod 700 .
mkdir input oracle output evidence scripts
{
    id
    bash --version
    mv --version
    cmp --version
    python3 --version
    awk -W version 2>&1
    stat -f -c 'filesystem=%T' .
    df -Pk .
} > evidence/environment.txt
free_kib=$(awk 'END {print $4}' evidence/environment.txt)
[[ $free_kib =~ ^[0-9]+$ && $free_kib -ge 1024 ]]
printf 't1 10\nt2 5\nt3 20\n' > input/good.txt
printf 'count=3\nsum=35\n' > oracle/good.txt
printf 'count=1\nsum=99\n' > oracle/old.txt
cat oracle/old.txt > output/report.txt
printf 't1 0\n' > input/zero.txt
printf 'count=1\nsum=0\n' > oracle/zero.txt
printf 't1 10\nt1 20\n' > input/duplicate.txt
printf 't1 10\nt2 nope\n' > input/bad-number.txt
printf 't1 10' > input/no-lf.txt
printf 't1 10\r\n' > input/crlf.txt
printf 't1 10\000\n' > input/nul.txt
printf 't1 1000001\n' > input/range.txt
printf 't1 01\n' > input/leading-zero.txt
: > input/empty.txt
printf 't1 10 extra\n' > input/extra.txt
printf 't1 10\n\n' > input/blank.txt
printf 't3 20\nt1 10\nt2 5\n' > input/reordered.txt
printf 'count=3\nsum=36\n' > oracle/wrong.txt
printf 't7 0\nt8 7\nt9 13\nt10 20\n' > input/independent.txt
# Separate author-computed oracle; learner should calculate first.
printf 'count=4\nsum=40\n' > oracle/independent.txt
awk 'BEGIN {for(i=1;i<=100;i++)printf "t%d 1000000\n",i}' > input/max.txt
printf 'count=100\nsum=100000000\n' > oracle/max.txt
awk 'BEGIN {for(i=1;i<=101;i++)printf "t%d 1\n",i}' > input/too-many.txt
# Bounded oversize fixture; no filling disk.
awk 'BEGIN {for(i=0;i<4097;i++)printf "x"}' > input/oversize.txt
sha256sum -- input/*.txt oracle/*.txt > evidence/input.sha256
sha256sum -- output/report.txt > evidence/initial-report.sha256
[[ $(wc -c < input/good.txt) -eq 17 ]]
[[ $(wc -l < input/good.txt) -eq 3 ]]
printf 'prepared: 3 rows, 17 bytes; old report recorded\n'
```

Expected stdout:

```text
prepared: 3 rows, 17 bytes; old report recorded
```

The 17 bytes comprise 6 + 5 + 6 (including LF). `mktemp` makes a new private directory; never substitute a shared or production path. The ledger is generated before processing. It is evidence against subsequent changes, not a signature. [S06–S07] The environment log includes `df -Pk .` and the preflight requires at least 1024 KiB available. This is an observation, not a reservation. No disk-filling operation is needed.

### B02 — Expose masked failure, status ordering and intentional preview

```bash
(
    set +e
    set +o pipefail
    (printf 't1 1'; exit 7) | wc -c > evidence/partial.count
    snap=( "$?" "${PIPESTATUS[@]}" )
    [[ ${snap[*]} == '0 7 0' ]] || exit 1
    [[ $(cat evidence/partial.count) -eq 4 ]] || exit 1
    printf 'default: overall=%s stages=%s,%s bytes=4\n' "${snap[@]}"
    set -o pipefail
    (printf 't1 1'; exit 7) | wc -c > evidence/partial.count
    snap=( "$?" "${PIPESTATUS[@]}" )
    [[ ${snap[*]} == '7 7 0' ]] || exit 1
    printf 'pipefail: overall=%s stages=%s,%s\n' "${snap[@]}"
    (exit 9) | (exit 3) | cat > /dev/null
    snap=( "$?" "${PIPESTATUS[@]}" )
    [[ ${snap[*]} == '3 9 3 0' ]] || exit 1
    printf 'rightmost: overall=%s stages=%s,%s,%s\n' "${snap[@]}"
    # Bounded preview demonstration: outer test runner has a timeout.
    yes preview | head -n 1 > evidence/preview.txt
    snap=( "$?" "${PIPESTATUS[@]}" )
    [[ ${snap[*]} == '141 141 0' ]] || exit 1
    cmp -s evidence/preview.txt <(printf 'preview\n') || exit 1
    printf 'preview: overall=%s stages=%s,%s\n' "${snap[@]}"
)
```

Expected stdout on the tested Linux/Bash build:

```text
default: overall=0 stages=7,0 bytes=4
pipefail: overall=7 stages=7,0
rightmost: overall=3 stages=9,3,0
preview: overall=141 stages=141,0
```

`yes` writes until its reader closes; Bash reports the signal-derived status 128 + 13 = 141 on this Linux build. The preview is intentional and not a full scan. Do not globally suppress status 141: a prematurely closed consumer in a complete-report pipeline is a failure. [S01,S02,S08] `set +e` is local to a subshell so you can inspect failures; the outer terminal retains its options. Do not insert `echo`, `rc=$?`, or a test between pipeline and array capture. Process substitution is used only for a tiny fixed expected literal here, not an unchecked production stage.

### B03 — Install supplied byte validator and independently check fixture admission

The helper is supplied, not a Python-programming prerequisite. Read its contract: it rejects malformed bytes before the AWK transform and never echoes original records on rejection. The 4097-byte read is bounded. No general parser or adversarial filesystem defense is claimed.

```bash
cat > scripts/validate.py <<'PYCODE'
import pathlib, re, sys

def valid(path):
    with pathlib.Path(path).open('rb') as f:
        data = f.read(4097)
    if not 1 <= len(data) <= 4096 or not data.endswith(b'\n'):
        return False
    rows = data[:-1].split(b'\n')
    if not 1 <= len(rows) <= 100:
        return False
    seen = set()
    for row in rows:
        match = re.fullmatch(rb'(t[0-9]{1,6}) (0|[1-9][0-9]{0,6})', row)
        if not match or int(match[2]) > 1000000 or match[1] in seen:
            return False
        seen.add(match[1])
    return True

try:
    ok = valid(sys.argv[1])
except (OSError, IndexError):
    ok = False
if not ok:
    print('input contract failed', file=sys.stderr)
    sys.exit(64)
PYCODE
python3 scripts/validate.py input/good.txt
python3 scripts/validate.py input/zero.txt
python3 scripts/validate.py input/max.txt
bad=0
for name in duplicate bad-number no-lf crlf nul range leading-zero empty extra blank too-many oversize; do
    if python3 scripts/validate.py "input/$name.txt" 2> evidence/validator.err; then
        printf 'unexpected acceptance: %s\n' "$name" >&2; exit 1
    else
        rc=$?; [[ $rc == 64 ]]; bad=$((bad+1))
    fi
done
[[ $bad == 12 ]]
printf 'admission: 3 valid, %d invalid rejected\n' "$bad"
```

Expected stdout:

```text
admission: 3 valid, 12 invalid rejected
```

The grammar is deliberately narrower than CSV, TSV or JSON. Do not replace strict validation with implicit numeric coercion (`nope` can become zero). The separate byte validator handles NUL and line endings, not merely AWK field counts. This implements Lesson 34's validation gate. The report oracle remains separately hand-calculated, not generated by the same algorithm.

### B04 — Write the staged publisher

Read each function before running. Use `set -u -o pipefail` without relying on `errexit`; explicit checks control all critical operations. `fail` exits the script, and EXIT cleanup preserves failure status unless cleanup itself is the only failure. The script assumes execution from this fresh trusted laboratory root. It is not safe for arbitrary users or concurrent changes. The `fault` argument is a fixed educational switch, never a shell command or production feature.

```bash
cat > scripts/publish.sh <<'BASHCODE'
#!/usr/bin/env bash
set -u -o pipefail
export LC_ALL=C
umask 077
candidate=''
fail() { printf 'reject: %s\n' "$2" >&2; exit "$1"; }
cleanup() {
    local rc=$?
    trap - EXIT
    if [[ -n $candidate ]]; then
        if ! rm -f -- "$candidate"; then
            printf 'cleanup failed\n' >&2
            if ((rc == 0)); then rc=76; fi
        fi
    fi
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 129' HUP
trap 'exit 130' INT
trap 'exit 143' TERM
[[ $# == 3 ]] || fail 64 usage
src=$1; expected=$2; fault=$3
uid=$(id -u) || fail 64 uid-check
[[ $uid != 0 ]] || fail 64 non-root-required
[[ $src =~ ^input/[a-z0-9-]+\.txt$ && $expected =~ ^oracle/[a-z0-9-]+\.txt$ ]] || fail 64 path-contract
case $fault in normal|partial|complete-fail|wrong|sink|before-commit) ;; *) fail 64 fault-name;; esac
for d in input oracle output scripts; do
    [[ -d $d && ! -L $d ]] || fail 73 directory-contract
done
[[ -f $src && ! -L $src && -f $expected && ! -L $expected ]] || fail 64 file-contract
# The known oracle is a small, trusted fixture. Verify both inputs in the run.
expected_size=$(wc -c < "$expected") || fail 74 oracle-read
[[ $expected_size -ge 1 && $expected_size -le 128 ]] || fail 64 oracle-size
python3 scripts/validate.py "$src" || fail 64 schema
before=$(sha256sum -- "$src" "$expected") || fail 74 input-hash
out=output/report.txt
if [[ -e $out || -L $out ]]; then
    [[ -f $out && ! -L $out ]] || fail 73 destination-type
    links=$(stat -c '%h' -- "$out") || fail 73 destination-stat
    [[ $links == 1 ]] || fail 73 destination-links
fi
candidate=$(mktemp output/.stage.XXXXXXXX) || fail 72 staging
produce() {
    case $fault in
        partial) printf 't1 1'; return 7;;
        complete-fail) cat -- "$src" || return $?; return 7;;
        *) cat -- "$src";;
    esac
}
transform() {
    local wrong=0
    if [[ $fault == wrong ]]; then wrong=1; fi
    awk -v wrong="$wrong" '
        {n++; sum+=$2}
        END {printf "count=%d\nsum=%.0f\n",n,sum+wrong}
    '
}
sink() {
    cat || return $?
    if [[ $fault == sink ]]; then return 28; fi
    return 0
}
# Stage only; no write to the published filename.
produce | transform | sink > "$candidate"
snap=( "$?" "${PIPESTATUS[@]}" )
printf 'overall=%s stages=%s,%s,%s\n' "${snap[@]}" >&2 || fail 74 diagnostic-write
[[ ${snap[*]} == '0 0 0 0' ]] || fail 70 pipeline
size=$(wc -c < "$candidate") || fail 74 candidate-read
[[ $size -ge 1 && $size -le 128 ]] || fail 71 candidate-size
cmp -s -- "$candidate" "$expected"
rc=$?
case $rc in 0) ;; 1) fail 71 oracle-mismatch;; *) fail 74 oracle-compare;; esac
after=$(sha256sum -- "$src" "$expected") || fail 74 input-rehash
[[ $before == "$after" ]] || fail 74 input-changed
if [[ $fault == before-commit ]]; then fail 75 simulated-precommit-failure; fi
if [[ -e $out ]]; then
    cmp -s -- "$candidate" "$out"
    rc=$?
    case $rc in
        0) printf 'unchanged\n'; exit 0;;
        1) ;; # Different bytes: allowed replacement, only after verification.
        *) fail 74 previous-compare;;
    esac
fi
mv --no-copy -T -- "$candidate" "$out" || fail 75 rename
candidate='' # Ownership transferred; cleanup must not touch the published path.
printf 'published\n'
BASHCODE
chmod 700 scripts/publish.sh
bash -n scripts/publish.sh
printf 'publisher syntax: passed\n'
```

Expected stdout:

```text
publisher syntax: passed
```

`cmp -s` returns 0 for equal bytes, 1 for differences and 2 for trouble; a read error is not permission to overwrite. [S09] The candidate is created beside the destination; `--no-copy` prevents cross-filesystem copy fallback and `-T` treats the target as a path, not a directory to move into. [S04] The script intentionally does not call `fsync`: this is a single-file atomic visibility lab, not a crash-durable transaction. [S05] A failure printing final stdout after rename is a post-commit communication failure, not proof of no publication. Reconcile actual output against the expected hash if that happens. `mv` does not preserve the old inode or its metadata; this exercise chooses private mode 0600 and a controlled destination. If `--no-copy` is not available, stop and record a compatibility blocker rather than silently dropping the guard. The output check is exact bytes, which implies the specific expected schema/count/values only because the oracle itself was reviewed independently.

### B05 — Establish the rejection harness and prove old output protection

```bash
assert_clean() (
    shopt -s nullglob
    staged=(output/.stage.*)
    [[ ${#staged[@]} == 0 ]]
)
# Check the specific prior report; do not regenerate the baseline after failure.
assert_old() {
    cmp -s -- output/report.txt oracle/old.txt &&
    sha256sum --check --strict --status evidence/initial-report.sha256 && assert_clean
}
reject_case() {
    local label=$1 src=$2 oracle=$3 mode=$4 want=$5 rc
    if bash scripts/publish.sh "$src" "$oracle" "$mode" > "evidence/$label.out" 2> "evidence/$label.err"; then
        printf 'unexpected publication: %s\n' "$label" >&2; return 1
    else
        rc=$?
    fi
    [[ $rc == "$want" ]] && assert_old
}
reject_case partial input/good.txt oracle/good.txt partial 70
reject_case complete-fail input/good.txt oracle/good.txt complete-fail 70
reject_case wrong input/good.txt oracle/good.txt wrong 71
reject_case sink input/good.txt oracle/good.txt sink 70
reject_case before-commit input/good.txt oracle/good.txt before-commit 75
reject_case wrong-oracle input/good.txt oracle/wrong.txt normal 71
# The whole publisher (not just the helper) must reject malformed inputs.
for name in duplicate bad-number no-lf crlf nul range leading-zero empty extra blank too-many oversize; do
    reject_case "$name" "input/$name.txt" oracle/good.txt normal 64
done
grep -Fx 'overall=7 stages=7,0,0' evidence/partial.err >/dev/null
grep -Fx 'overall=7 stages=7,0,0' evidence/complete-fail.err >/dev/null
grep -Fx 'overall=0 stages=0,0,0' evidence/wrong.err >/dev/null
grep -Fx 'overall=28 stages=0,0,28' evidence/sink.err >/dev/null
grep -Fx 'reject: simulated-precommit-failure' evidence/before-commit.err >/dev/null
printf 'old report and cleanup: 18/18 precommit rejections passed\n'
```

Expected stdout:

```text
old report and cleanup: 18/18 precommit rejections passed
```

`partial` emits a line fragment and then status 7; the AWK stage may still process it. `complete-fail` emits the full correct input and then returns 7. `wrong` generates a plausible report with the wrong sum, all statuses zero. `sink` deliberately returns 28 after writing the candidate. This is a **simulated sink failure**, not a real ENOSPC errno or disk-full test. Program exit values are not automatically errno values. The `before-commit` switch is a simulated late failure, not a kernel rename failure. The independently recorded old hash and exact comparison must pass after each rejection; mere presence of a previous file is insufficient.

### B06 — Test staging refusal and destination collision boundaries

```bash
# Permission denial in the private output directory; non-root is required.
chmod 500 output
if bash scripts/publish.sh input/good.txt oracle/good.txt normal > evidence/staging.out 2> evidence/staging.err; then
    rc=0
else
    rc=$?
fi
chmod 700 output
[[ $rc == 72 ]]
assert_old
# Separate disposable paths: never move or overwrite arbitrary user files.
mv -T -- output/report.txt output/saved.txt
ln -s -- saved.txt output/report.txt
if bash scripts/publish.sh input/good.txt oracle/good.txt normal > evidence/link.out 2> evidence/link.err; then rc=0; else rc=$?; fi
[[ $rc == 73 && -L output/report.txt ]]
cmp -s output/saved.txt oracle/old.txt
rm -- output/report.txt
ln -- output/saved.txt output/report.txt
if bash scripts/publish.sh input/good.txt oracle/good.txt normal > evidence/hardlink.out 2> evidence/hardlink.err; then rc=0; else rc=$?; fi
[[ $rc == 73 ]]
cmp -s output/saved.txt oracle/old.txt
rm -- output/report.txt
mkdir output/report.txt
if bash scripts/publish.sh input/good.txt oracle/good.txt normal > evidence/directory.out 2> evidence/directory.err; then rc=0; else rc=$?; fi
[[ $rc == 73 && -d output/report.txt ]]
rmdir output/report.txt
ln -s -- absent.txt output/report.txt
if bash scripts/publish.sh input/good.txt oracle/good.txt normal > evidence/dangling.out 2> evidence/dangling.err; then rc=0; else rc=$?; fi
[[ $rc == 73 && -L output/report.txt ]]
rm -- output/report.txt
mv -T -- output/saved.txt output/report.txt
assert_old
printf 'staging denied: 1/1; destination conflicts: 4/4\n'
```

Expected stdout:

```text
staging denied: 1/1; destination conflicts: 4/4
```

These checks are meaningful only in the private single-writer namespace. A malicious concurrent process could change a pathname after the check; `-L`/`stat` checks are not an adversarial race defense. Production code may require directory-descriptor-relative operations, appropriate access controls and concurrency coordination. The lab changes permissions only on its own output directory and restores them immediately. On interruption restore `chmod 700 output` in the confirmed lab directory before inspecting; do not use recursive permission changes. The test temporarily relocates the previous report to exercise collision cases; it is a controlled fixture manipulation, not normal publisher behavior.

### B07 — Commit and observe old versus new readers

```bash
assert_old
exec 3< output/report.txt
old_inode=$(stat -c '%i' -- output/report.txt)
result=$(bash scripts/publish.sh input/good.txt oracle/good.txt normal 2> evidence/commit.err)
[[ $result == published ]]
cat <&3 > evidence/open-reader.txt
exec 3<&-
cmp -s evidence/open-reader.txt oracle/old.txt
cmp -s output/report.txt oracle/good.txt
new_inode=$(stat -c '%i' -- output/report.txt)
[[ $new_inode != "$old_inode" ]]
[[ $(stat -c '%a' -- output/report.txt) == 600 ]]
assert_clean
sha256sum -- output/report.txt > evidence/committed.sha256
printf 'commit: old reader=old; new open=new; candidate removed\n'
```

Expected stdout:

```text
commit: old reader=old; new open=new; candidate removed
```

An open descriptor refers to the old file object, even after replacing the pathname. [S03] This is a controlled before/after observation, not a concurrent stress test of all reader interleavings. A reader that opens the pathname twice may see different generations; multiple files are not made transactional by a sequence of renames.

### B08 — Prove idempotency, ordering invariance and post-commit failure safety

```bash
stable_inode=$(stat -c '%i' -- output/report.txt)
for name in good reordered; do
    result=$(bash scripts/publish.sh "input/$name.txt" oracle/good.txt normal 2> "evidence/repeat-$name.err")
    [[ $result == unchanged ]]
    [[ $(stat -c '%i' -- output/report.txt) == "$stable_inode" ]]
    sha256sum --check --strict --status evidence/committed.sha256
    assert_clean
done
if bash scripts/publish.sh input/good.txt oracle/good.txt complete-fail > evidence/late.out 2> evidence/late.err; then rc=0; else rc=$?; fi
[[ $rc == 70 ]]
sha256sum --check --strict --status evidence/committed.sha256
assert_clean
printf 'repeat: 2 byte-identical no-ops; committed report survived failure\n'
```

Expected stdout:

```text
repeat: 2 byte-identical no-ops; committed report survived failure
```

The second input has a different record order and therefore a different input hash, but the aggregate is order invariant. That is not a claim that every transformation is order invariant. The identical-input run demonstrates idempotent effect; `cmp` avoids replacement and retains the inode. A retry still executes the pipeline and may generate logs, so this does not imply exactly-once execution or side-effect freedom.

### B09 — Valid zero, exact numerical maximum and genuine rename refusal

```bash
result=$(bash scripts/publish.sh input/zero.txt oracle/zero.txt normal 2> evidence/zero.err)
[[ $result == published ]]
cmp -s output/report.txt oracle/zero.txt
result=$(bash scripts/publish.sh input/max.txt oracle/max.txt normal 2> evidence/max.err)
[[ $result == published ]]
cmp -s output/report.txt oracle/max.txt
assert_clean
# Actual refusal of a rename to a directory, outside the publisher's normal guard.
# Use only a disposable source and destination in the private lab.
mkdir output/rename-dir
printf 'disposable\n' > output/rename-source
if mv --no-copy -T -- output/rename-source output/rename-dir 2> evidence/rename.err; then rc=0; else rc=$?; fi
[[ $rc != 0 && -f output/rename-source && -d output/rename-dir ]]
cmp -s output/report.txt oracle/max.txt
rm -- output/rename-source
rmdir output/rename-dir
printf 'zero and maximum: accepted; actual invalid rename refused\n'
```

Expected stdout:

```text
zero and maximum: accepted; actual invalid rename refused
```

100 × 1,000,000 = 100,000,000. A nonempty input with a sum of zero is valid. The empty dataset is intentionally invalid. The actual rename refusal does not exercise a real publisher rename failure after all gates; the publisher's pre-commit failure switch provides a separate bounded demonstration. Do not simulate ENOSPC by filling a filesystem, changing mount configuration or affecting other users.

### B10 — Reproduce the independent answer key and verify original inputs

Do not read the answer key until attempting §5. The following block is author-side reference execution and learner self-check after independent work. Because setup contains the answer, use a new learner-designed fixture or an assessor-provided unseen fixture for genuine independent mastery.

```bash
result=$(bash scripts/publish.sh input/independent.txt oracle/independent.txt normal 2> evidence/independent.err)
[[ $result == published ]]
cmp -s output/report.txt oracle/independent.txt
sha256sum -- output/report.txt > evidence/independent.sha256
ind_inode=$(stat -c '%i' -- output/report.txt)
result=$(bash scripts/publish.sh input/independent.txt oracle/independent.txt normal 2> evidence/independent-repeat.err)
[[ $result == unchanged && $(stat -c '%i' -- output/report.txt) == "$ind_inode" ]]
for mode in partial complete-fail wrong sink before-commit; do
    case $mode in wrong) want=71;; before-commit) want=75;; *) want=70;; esac
    if bash scripts/publish.sh input/independent.txt oracle/independent.txt "$mode" > "evidence/ind-$mode.out" 2> "evidence/ind-$mode.err"; then rc=0; else rc=$?; fi
    [[ $rc == "$want" ]]
    sha256sum --check --strict --status evidence/independent.sha256
    assert_clean
done
sha256sum --check --strict --status evidence/input.sha256
assert_clean
printf 'independent: count=4 sum=40; 5 failures preserved result\n'
printf 'input/oracle ledger and final cleanup: passed\n'
```

Expected stdout:

```text
independent: count=4 sum=40; 5 failures preserved result
input/oracle ledger and final cleanup: passed
```

All failure logs are distinct from the result. `sha256sum --check --strict --status` verifies listed entries, not the absence of additional files or the trustworthiness of the ledger. [S07] The ledger is recorded before the tests and never rewritten. A content hash is not proof of semantic validity or authentic provenance. Refer to Lesson 39 for richer manifests. Review `evidence/*.err` only in this synthetic workspace. Do not copy arbitrary real log contents into your evidence.

## 4. Troubleshooting, failure matrix and recovery

Record the actual statuses and distinguish the application-specific rejection code (the script's exit status) from the individual tool's status. Do not compare one without the other.

| Injected or observed condition | Expected stage vector | Publisher status | Result / recovery |
|---|---|---:|---|
| Valid guided input | 0,0,0 | 0 | Commit; verify independent report. |
| Partial line then producer exit 7 | 7,0,0 | 70 | Discard candidate, retain prior hash, investigate producer. |
| Full correct input then producer exit 7 | 7,0,0 | 70 | Reject despite correct-looking content. |
| Deliberate wrong sum | 0,0,0 | 71 | Compare against independently calculated oracle; repair transform. |
| Simulated sink exit 28 | 0,0,28 | 70 | Reject even when all bytes were written; investigate sink in a real system. |
| Wrong oracle fixture | 0,0,0 | 71 | Resolve trusted expectation separately; do not simply regenerate from candidate. |
| Simulated failure before commit | 0,0,0 | 75 | Old output retained; safe to rerun after diagnosis. |
| Malformed or excessive input | Not started | 64 | Fix or quarantine source; never silently coerce. |
| Destination not writable | Not started | 72 | Restore lab permissions; verify old hash. |
| Symlink, hard link, directory, dangling link | Not started | 73 | Resolve only inside private laboratory; never follow link. |
| Identical verified result | 0,0,0 | 0 | No-op; existing bytes and inode unchanged. |
| Candidate/oracle read or hash failure | Depends on point | 74 | Treat as verification failure, not data difference. |
| Actual `mv` refusal | Pipeline not involved in B09 | Nonzero tool status | Source and directory remain; check stderr and destination type. |
| Cleanup failure | Depends on point | 76 if no earlier failure | Inspect only known owned candidate; do not erase published result. |
| HUP, INT, TERM | Depends on point | Intended 129,130,143 | Handler requests exit; cleanup and commit state need verification. |
| SIGKILL, host crash, power loss | Unknown | Unknown / signal-derived | Trap cannot run; outcome requires reconciliation and controlled recovery. |

The last three categories describe design or operating-system limits; no abrupt-signal, cleanup-error or crash tests are claimed. For a failed run:

1. Locate the relevant evidence file, capture the status and classify the failed gate. Do not print raw sensitive data in a real incident. The lab uses only synthetic data.
2. Verify the prior published hash using the ledger recorded **before** the attempt. Check input and oracle ledgers, then inspect for `.stage.*` candidates in the known private destination.
3. If the script returned success but the result differs from the oracle, stop. If the script failed after rename could have happened, inspect the committed name; do not assume it is old. Never retry a non-idempotent action blindly.
4. Correct the source, resource budget, transform, or permission problem without changing the oracle just to make the comparison pass. Repeat the exact failed case, then rerun the positive control and relevant regression cases.
5. Preserve the failure evidence and original inputs. Remove only your known disposable candidate after confirming no worker is active. If using a fresh workspace for retry, retain the old workspace until you have captured necessary evidence.

### 4.1 Atomic visibility is not crash durability

- A successful same-filesystem rename replaces a single name without an intermediate missing destination during normal observation. Existing open descriptors can still reference the old object. [S03]
- A durable protocol generally requires synchronizing the staged file before rename and synchronizing the containing directory after rename; errors must be handled and the storage stack's guarantees understood. [S05] Neither a successful `cmp` nor rename alone proves persistence through a power cut. The lab does not implement or test this protocol.
- The resource calculation counts logical bytes, not allocated blocks. Retained old file descriptors, hard links, journals, snapshots, write amplification and filesystem internals may increase physical occupancy.
- A lock or compare-and-swap generation protocol is needed if several writers may race. Our script assumes no other writer can change the paths. Multiple separate renames are not an atomic multi-file transaction. Object storage may require versioned objects and a conditional manifest/pointer update rather than POSIX rename.

### 4.2 Why this matters in AI systems

A feature-generation job, model-evaluation report or inference-log aggregator should not replace its last known good artifact merely because a final command succeeded. A corrupt or incomplete feature table may pass syntactic checks while changing a model's training distribution. A false evaluation summary may trigger an unsafe release. Separate execution success, semantic reconciliation, artifact identity and publish state; expose a failure metric and stable run identifier without overwriting the last valid artifact. A successful local lab is not a certification of an enterprise ML pipeline. The three module projects will reuse the same validation and publication pattern with domain-specific contracts.

## 5. Independent exercise — no copied solution

After B01–B09, create a **fresh private workspace** and choose a different four-to-eight-row synthetic transaction input, including one valid zero and an identifier that sorts differently lexically and numerically. Write a previous report distinct from the new expected output. Calculate count and total by hand before executing. Save the hand-calculated oracle and SHA-256 ledger. Do not derive your oracle using the aggregation under test.

### Required deliverables

- A small Bash publisher that validates the input contract, stages beside the destination, captures overall and individual statuses immediately, verifies the candidate independently and refuses publication on any invalid state. You may reuse the validator after explaining it; write the stage/control logic without copying B04.
- A test matrix covering valid run, repeat run, reordered input, missing final newline, duplicate ID, bad numeric value, partial and complete producer failure, a semantically incorrect successful result, a sink failure (simulated), failure just before commit and collision refusal. Include a genuine no-match or empty-selection decision in your written design; the transaction contract rejects an empty dataset.
- A proof that the previous output stays unchanged during rejection, that the result's hash and inode survive a verified identical rerun, and that input and oracle ledgers still pass. Record whether the candidate directory is clean after every normal exit. No real disk exhaustion or abrupt termination tests required.
- A brief design explanation of what would change for concurrent writers, multiple output files, crash durability, or object storage. Distinguish conceptual proposals from tested behavior.

### Independent reference corpus (read after attempting)

The separate author reference in B10 uses `t7 0`, `t8 7`, `t9 13`, `t10 20`. Manual calculation: four records, sum 0+7+13+20=40. The expected output is `count=4` followed by `sum=40`, each terminated by LF. All five injected pipeline/precommit failures are expected to leave this report unchanged. A repeated identical run is a no-op. This answer key is not unseen, so use a different dataset for mastery. No learner results are recorded by the author.

### Stretch work (design only; optional)

Explain how to extend the publisher to maintain a stable manifest and a separate run audit with status and hash, without promising an atomic two-file commit. Draw a state diagram for a crash after rename but before acknowledgment. Identify what `fsync` calls and versioned pointer operations would be required, which errors could be ambiguous, and which tests would require an authorized dedicated disposable environment. Do not perform power-loss tests or fill a shared disk.

## 6. Evidence and practical mastery assessment

Submit a private text evidence report, not just a screenshot. Use the following template. Replace placeholders with actual local observations; do not copy the author measurements into your learner record.

```text
Lab 08 learner evidence
OS / kernel / filesystem / Bash / coreutils / awk / Python:
UID (non-root), workspace and permission checks:
Input contract and hand-calculated expected report:
Input bytes / record count / expected sum / resource bounds:
Original SHA-256 ledger:
Previous result hash and inode:
Test label | producer | transformer | sink | overall | script rc
           | predicted outcome | observed outcome | hash preserved?
           | candidate cleaned? | evidence filename
Successful report hash, bytes and inode:
Repeat-run hash and inode:
Independent corpus calculation and test matrix:
Observed discrepancies, corrections and rerun evidence:
Limitations and design defense:
```

### 100-point scoring rubric

| Criterion | Points | Required evidence |
|---|---:|---|
| Environment admission and safe fixture scope | 10 | Non-root, private directory, versions, explicit limits. |
| Input contract and hand-calculated oracle | 15 | Valid zero, duplicate/invalid rejection, independent calculation. |
| Pipeline diagnosis | 20 | Default vs pipefail, full status vector, intentional preview policy. |
| Staging and precommit validation | 20 | Failed partial/full producer, wrong successful output, simulated sink rejection. |
| Publication and repeatability | 15 | Prior hash preserved, new valid output, identical rerun hash/inode, cleanup. |
| Independent implementation and troubleshooting | 15 | Fresh corpus and test matrix, recorded correction and rerun. |
| Design defense and honest evidence | 5 | Explain durability, concurrency and untested limitations. |
| **Total** | **100** | |

Passing threshold: at least 85/100 **and** every mandatory safety gate: no real data, no privileged operation, no publication after a failed stage or failed semantic comparison, prior result preserved on precommit failures, original inputs unchanged, cleanup verified, independent run and oral/written defense completed. A safety-gate failure cannot be offset by other points. Remediate and retest before advancing. This is an authored assessment rubric, not an official grading standard. Learner practical mastery remains pending.

### Knowledge check (answer before consulting key)

1. Why can a failed producer leave an apparently correct report? 2. What is the overall status for stages `9,3,0` with pipefail? 3. Why capture `$?` and `PIPESTATUS` in one assignment? 4. Why is exit 141 acceptable in the preview but not in the complete pipeline? 5. Does `cmp` status 2 permit replacement? 6. What is the difference between atomic visibility and durability? 7. Does a no-op rerun prove exactly-once execution? 8. What can a SHA-256 ledger establish, and what can't it establish?

**Answer key:** (1) downstream process can consume emitted bytes and return zero; even all expected bytes may precede a producer failure. (2) 3. (3) another simple command can overwrite status evidence. (4) early reader closure is deliberately expected only for preview. (5) no, it indicates trouble. (6) atomic visibility concerns name replacement, durability concerns persistence after failure. (7) no, work and other side effects may repeat. (8) byte integrity relative to a trusted ledger, not semantics, authenticity or exact-once guarantees.

## 7. Author-side execution evidence and review

The exact ten Bash fences were extracted, syntax-checked with `bash -n` individually, and run sequentially in a fresh private directory as `nobody` with a clean environment, `LC_ALL=C`, a restricted standard PATH and an outer 30-second timeout. stdout was compared byte-for-byte with the ten separately authored expected blocks. Exit status was 0; stderr of the outer harness was empty. The embedded publisher was also syntax-checked within B04. No root commands appear in the learner procedure; the author-side runner used the existing container's privilege to drop to `nobody` before executing the exercises. No installation was performed.

| Evidence | Final result |
|---|---|
| Available tree references | Three agree, 59 files / 12 child directories |
| Bash fence syntax and exact stdout comparisons | 10/10 each |
| Standalone input validator | 3 positive cases, 12/12 invalid cases rejected |
| Publisher precommit rejection suite (B05) | 18/18; each old report hash, exact bytes and cleanup verified |
| Actual staging permission denial (B06) | 1/1 |
| Destination conflicts (B06) | 4/4; symlink, hard link, directory, dangling symlink |
| Valid publication (B07,B09,B10) | 4/4 independently compared reports |
| Identical-content no-op (B08,B10) | 3/3; bytes and inode preserved, including reorder |
| Failure after earlier successful publication (B08) | 1/1 previous report preserved |
| Independent reference failures (B10) | 5/5 previous result and cleanup verified |
| Actual invalid rename (B09, standalone) | 1/1 rejected; not a publisher rename failure injection |
| Original input and oracle checksum entries (B10) | 23/23, independently recomputed by author with hashlib as well |
| Existing module Markdown files | 27/27 SHA-256 unchanged |

The groups overlap in purpose: the twelve standalone invalid cases are also tested through the publisher; do not count them as distinct input fixtures. The 29 publisher rejections comprise 18 B05 cases + 1 staging denial + 4 destination conflicts + 1 failure after a prior success + 5 independent reference failures. The four successful publications are guided, zero, numerical maximum and independent reference. No benchmark or performance speedup is claimed.

Reference environment: Debian GNU/Linux 13.3, Linux 6.18.64, Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4, CPython 3.13.5, OverlayFS; tests ran without root privileges. The small finite test suite does not establish exhaustive conformance, cross-platform behavior, system-wide isolation or production reliability.

### 7.1 Correction and re-review

The first extracted run passed all ten blocks. The subsequent review strengthened user-ID error handling, added actual free-space admission and tool/version evidence, made strict checksum-ledger verification explicit, checked diagnostic-write failure, and clarified that the answer key is not unseen. The complete revised suite passed all ten blocks again. No prior module file was edited. Cleanup on SIGKILL, concurrent mutation, actual disk exhaustion, and crash durability are not tested. No claim that a simulated exit status is a real storage failure.

## 8. Technical source register

Authoritative public references consulted for this lab; paraphrased rather than copied. Local version/help and execution are the evidence for implementation-specific behavior. The original supplied roadmap provides the curricular requirements, not proof that a command succeeds. Direct GNU Bash Variables and Coreutils `mv`/`mktemp` retrievals, and an attempted search within the Bash manual, were unavailable; the retrieved Bash pipeline excerpt, alternative manuals and local Bash/GNU tests support the relevant statements. Exhaustive multi-source corroboration is not claimed.

| ID | Source | Verification relevance |
|---|---|---|
| S01 | [GNU Bash Reference Manual — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Last command status, pipefail and pipeline behavior (retrieved search excerpt). |
| S02 | [Bash manual (Linux man-pages mirror)](https://www.man7.org/linux/man-pages/man1/bash.1.html) | Shell status semantics; PIPESTATUS behavior corroborated by local execution; retrieved search excerpt. |
| S03 | [Linux rename(2)](https://www.man7.org/linux/man-pages/man2/rename.2.html) | Atomic replacement, existing descriptors, destination restrictions (retrieved). |
| S04 | [GNU mv 9.7, Debian trixie manual](https://manpages.debian.org/trixie/coreutils/mv.1.en.html) | `--no-copy`, `-T`, move semantics (retrieved, version matched). |
| S05 | [Linux fsync(2)](https://www.man7.org/linux/man-pages/man2/fsync.2.html) | File and directory synchronization, storage error caveats (retrieved). |
| S06 | [GNU mktemp 9.7, Debian trixie manual](https://manpages.debian.org/trixie/coreutils/mktemp.1.en.html) | Safe creation and permissions (retrieved, version matched). |
| S07 | [GNU sha256sum 9.7, Debian trixie manual](https://manpages.debian.org/trixie/coreutils/sha256sum.1.en.html) | SHA-256, check/strict/status options (retrieved, version matched). |
| S08 | [Linux pipe(7)](https://www.man7.org/linux/man-pages/man7/pipe.7.html) | Reader closure and SIGPIPE/EPIPE (retrieved search excerpt). |
| S09 | [GNU cmp, Debian manual](https://manpages.debian.org/bookworm/diffutils/cmp.1.en.html) | Compare status 0/1/2 (retrieved search excerpt; local version evidence). |

No PDF contents were analyzed. For commands used in setup and auxiliary tests, local versions and exact execution results supplement the register. The lab depends on Bash arrays and GNU options; portability to other shells or BSD/macOS implementations is not assumed.

## 9. Mandatory original-prompt review register

All 76 original §5.1 criterion labels are preserved in order. A bounded pass is evidence for this file only; Reviewed means conceptual or scope review; Upstream/outside scope means another curriculum file owns the requirement; Conditional identifies unresolved evidence or freeze conditions. No status certifies all 59 files.

| # | Original criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Only scheduled lab delivered; full freeze gates open. |
| 2 | Curriculum alignment | Reviewed | §1 placement and prerequisites match roadmap. |
| 3 | Project tree coverage | Reviewed | Three trees agree; target only, not full module certification. |
| 4 | Topic completeness | Pass (bounded) | Guided procedure, precommit failure, independent work and evidence. |
| 5 | Technical accuracy | Pass (bounded) | Exact local execution, status vectors and rename observations. |
| 6 | Source verification | Conditional | Nine source entries; four retrieval failures; corroboration limited. |
| 7 | Learning sequence | Reviewed | Entry checks, guided, independent and assessment sequence. |
| 8 | Beginner accessibility | Reviewed | Plain-language model, supplied helper, predictable output. |
| 9 | Technical depth | Reviewed | Stage vectors, error policy, state model, durability caveats. |
| 10 | Text and binary data accuracy | Pass (bounded) | ASCII and LF byte contract; NUL, CRLF rejected. |
| 11 | Character encoding accuracy | Reviewed | ASCII restriction; full encoding scope Lessons 01/23. |
| 12 | Data-volume calculation accuracy | Pass (bounded) | 17-byte fixture and max sum/report size calculations. |
| 13 | Large-file inspection | Pass (bounded) | Intentional head preview and full-pipeline policy. |
| 14 | Grep accuracy | Pass (bounded) | Literal exact evidence status matches; broader grep Lab 01. |
| 15 | Regular expression accuracy | Pass (bounded) | Anchored byte grammar, numeric bounds; no general regex claim. |
| 16 | Shell quoting accuracy | Pass (bounded) | Quoted controlled paths, Bash array and argument validation. |
| 17 | Ripgrep accuracy | Upstream/outside scope | Ripgrep belongs to Lesson 07 and Lab 01. |
| 18 | Field-extraction accuracy | Pass (bounded) | AWK second field only after independent grammar validation. |
| 19 | Dataset combination accuracy | Upstream/outside scope | Join and dataset combination Lesson 09/Lab 03. |
| 20 | Sorting accuracy | Reviewed | Order-independent count and sum; external sorting Lesson 38. |
| 21 | Locale-dependent behavior | Reviewed | LC_ALL=C fixed; broader locale comparison not repeated. |
| 22 | Deduplication accuracy | Pass (bounded) | Duplicate ID rejection; general deduplication Lab 03. |
| 23 | Character transformation | Upstream/outside scope | Character transformation Lesson 12. |
| 24 | Sed accuracy | Upstream/outside scope | Sed Lessons 13–14/Lab 02. |
| 25 | Safe file editing | Pass (bounded) | Separate staging, no in-place source edits, old report preserved. |
| 26 | AWK processing accuracy | Pass (bounded) | AWK count and sum after admission. |
| 27 | AWK transformation accuracy | Pass (bounded) | Deterministic integer output. |
| 28 | Aggregation accuracy | Pass (bounded) | Independent count/sum oracle, zero and maximum cases. |
| 29 | Bulk-processing accuracy | Reviewed | Bounded fixture loop; general batch processing Lab 04. |
| 30 | Filename-handling safety | Reviewed | Known quoted filenames and restricted path grammar; arbitrary names Lab 04. |
| 31 | Stream splitting and formatting | Reviewed | Pipe and line fragment; stream splitting Lessons 20–21. |
| 32 | Binary inspection accuracy | Upstream/outside scope | Binary inspection Lesson 22. |
| 33 | Encoding-conversion accuracy | Upstream/outside scope | Encoding conversion Lesson 23. |
| 34 | Base64 accuracy | Upstream/outside scope | Base64 Lesson 24. |
| 35 | Line-ending normalization | Pass (bounded) | Missing LF and CRLF rejected, not silently normalized. |
| 36 | CSV and TSV accuracy | Upstream/outside scope | CSV and TSV Lesson 26/Lab 05; simple space-delimited grammar here. |
| 37 | Structured CSV parsing | Upstream/outside scope | Structured CSV Lab 05. |
| 38 | JSON format accuracy | Upstream/outside scope | JSON Lessons 28–30/Lab 06. |
| 39 | Jq processing accuracy | Upstream/outside scope | jq Lab 06. |
| 40 | JSONL processing accuracy | Upstream/outside scope | JSONL Lab 06. |
| 41 | YAML processing accuracy | Upstream/outside scope | YAML Lesson 31. |
| 42 | Yq implementation compatibility | Upstream/outside scope | yq compatibility Lesson 31. |
| 43 | Compressed-stream processing | Upstream/outside scope | Compressed streams Lab 07. |
| 44 | Log-processing accuracy | Upstream/outside scope | Log parsing Lessons 32–33/Lab 07. |
| 45 | Data-validation accuracy | Pass (bounded) | 12 invalid input fixtures, positive zero and max. |
| 46 | Data-transformation correctness | Pass (bounded) | Independent exact byte comparisons, wrong-output rejection. |
| 47 | Streaming and memory behavior | Reviewed | Bounded input and state, no whole-process memory guarantee. |
| 48 | Pipeline failure handling | Pass (bounded) | Four B02 vectors, 29 publisher rejection tests across categories. |
| 49 | Safe output publication | Pass (bounded) | Same-directory staging, permission and collision tests, open reader. |
| 50 | Idempotency and reproducibility | Pass (bounded) | Three no-op reruns, deterministic aggregate, no exactly-once claim. |
| 51 | Large-data processing | Reviewed | Logical co-residence budget; no large-data benchmark. |
| 52 | Data provenance accuracy | Reviewed | Run evidence, original and committed hashes, versions; not authentication. |
| 53 | Data-integrity verification | Pass (bounded) | 23/23 ledger entries and independent recomputation. |
| 54 | ETL project accuracy | Reviewed | Prepares Project 01; project itself scheduled separately. |
| 55 | ML dataset profiling | Reviewed | Prepares Project 02; no full profiling project claim. |
| 56 | AI inference log-analysis project | Reviewed | Prepares Project 03; no full inference project claim. |
| 57 | Command and pipeline verification | Pass (bounded) | 10/10 syntax and exact output, internal publisher syntax check. |
| 58 | Platform compatibility | Conditional | Single Linux/GNU environment; compatibility not exhaustive. |
| 59 | Troubleshooting methodology | Reviewed | Failure matrix, diagnostic steps, reconciliation and rerun. |
| 60 | Evidence integrity | Pass (bounded) | Separate predictions and execution evidence; no invented measurements. |
| 61 | Practical applicability | Reviewed | Feature, evaluation and inference report applications. |
| 62 | Practical safety and accessibility | Pass (bounded) | Non-root private workspace, simulated disk failure, bounded inputs. |
| 63 | Data protection | Pass (bounded) | Previous report and immutable fixture integrity preserved. |
| 64 | Security and privacy | Reviewed | No private data; trusted single-writer assumption explicit. |
| 65 | Redaction correctness | Upstream/outside scope | Redaction belongs to Lab 02. |
| 66 | Resource and cost awareness | Reviewed | Resource calculations and free-space preflight, not a quota. |
| 67 | Laboratory coverage | Pass (bounded) | Final guided lab with independent exercise and rubric. |
| 68 | Practical project coverage | Upstream/outside scope | Three project artifacts scheduled separately. |
| 69 | Supporting document coverage | Upstream/outside scope | Nine supporting documents scheduled separately. |
| 70 | Prerequisite management | Reviewed | Prerequisite diagnostics and remediation by owner. |
| 71 | Scope management | Reviewed | Focused on publication and failure; no unrelated theory. |
| 72 | Learning outcomes | Reviewed | Measurable objectives and concrete tasks. |
| 73 | Assessment coverage | Conditional | Reference tests passed, unseen learner assessment pending. |
| 74 | Industry relevance | Reviewed | AI data workflows and production reliability boundaries. |
| 75 | Structural consistency | Pass (bounded) | Exact target path and structure; 47/59 schedule. |
| 76 | Objective fulfillment | Conditional | Target delivered; learner and full freeze requirements unresolved. |

## 10. Finalization and freeze requirements

The requested laboratory is generated and reviewed, but unconditional freeze is withheld. The available source tree matches, while the exact upstream revision named in the prompt and the bodies of Lessons 01–19 remain unavailable. Broader Bash/utility conformance, platform portability, genuine storage exhaustion, actual post-validation publisher rename failure, abrupt termination, concurrent writers, adversarial pathname mutation, cleanup failure, crash durability and full resource isolation are untested. Learner independent execution and safety-gate acceptance are pending. The source register has bounded coverage rather than exhaustive corroboration.

Author-selected design decisions: the integer transaction fixture, byte/schema contract, bounds, hand-authored golden reports, supplied Python byte validator, single-writer restriction, explicit synthetic fault switches, GNU-specific rename guard, exact-content no-op and mastery rubric. These are instructional choices, not universal production policies. The previous 27 generated Markdown files are unchanged. Earlier freeze statuses are not altered.

All eight numbered labs have now been generated according to the reported schedule. This is not a claim that all labs have been executed by the learner or that all upstream material has been verified. The remaining schedule is three projects and nine supporting files. Assuming the established numbered-files-first order, the next scheduled file (48/59) is `Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`; the supporting `Labs/README.md` remains scheduled for the supporting-document phase. Generate only after explicit instruction.
