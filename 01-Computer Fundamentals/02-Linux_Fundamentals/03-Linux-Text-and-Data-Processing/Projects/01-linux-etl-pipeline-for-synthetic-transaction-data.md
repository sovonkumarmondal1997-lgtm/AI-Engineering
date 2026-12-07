# Project 01 — Linux ETL pipeline for synthetic transaction data

**Version:** 1.0 | **Status:** reviewed reference candidate; learner implementation and unconditional freeze pending

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`

## 1. Mission, business context and scope

A fictional service team receives a daily tab-separated transaction export. Operations needs a reliable regional transaction count and total amount in integer cents, not a spreadsheet assembled by hand. Build a small local ETL system that rejects invalid input, preserves the previous report when a pre-commit step fails, and supplies independently checkable evidence. ETL means **extract, transform, load**: here load means publishing one validated local file, not loading a database. This is a bounded learning system, not a payment platform, accounting ledger, regulated financial system or production guarantee.

Apply Lessons 08–17 (fields, joins, ordering, transformations, aggregation), 26–30 (structured input and parser choices), 34–39 (validation, memory, pipeline statuses, publication, sorting and provenance), Labs 03, 05 and 08. Review these first; do not repeat their entire theory. The numbered project files are independent deliverables; the common acceptance document is a later scheduled file. This project supplies its own provisional gates derived from the roadmap. The next project handles ML dataset profiling; do not expand this one into model training, databases, distributed orchestration, or cloud deployment.

### Outcomes and prerequisite check

By completion, independently explain the input dialect; design fail-closed validation; aggregate exact integer values; preserve every valid record; detect duplicate IDs; capture both stages of a pipeline; publish atomically under stated assumptions; verify reruns and document limitations. Before coding, answer: Why does `FS=" "` hide an empty field? Why is a successful `sort` not evidence of a successful `awk`? Why is a hash not proof of semantic correctness? Why must a quoted CSV field be parsed instead of split at commas? Why does rename not guarantee crash persistence? If any answer is unclear, revisit the corresponding lessons/labs above before proceeding.

Suggested allocation: 25 min contract and oracle, 40 min implementation, 45 min failure tests, 30 min evidence/reproduction, 50 min independent build and defense (190 min; remediation extra).

## 2. Requirements and architecture

Functional requirements: inspect immutable input; validate bytes, header and all data rows; reject the entire batch on any invalid record; aggregate count and cents by region; deterministically order by region; reconcile counts and cents; verify against a separate oracle; stage and publish one report; keep a sanitized run ledger and reproducibility manifest. Nonfunctional requirements: non-root, local synthetic-only, no network, no raw identifiers in diagnostics, bounded input and scratch, single authorized writer, no in-place edit, no accidental overwrite on a failed pre-commit gate.

```text
private immutable TSV + trusted hand-computed oracle
        |
        v
path, byte, resource and header checks --> reject (old report unchanged)
        |
        v
independent Python contract/oracle + strict AWK extraction
        |
        v
AWK counts/sums --> sort by region --> same-directory candidate
        |                              |
        +-- immediate PIPESTATUS ------+
                                       v
                     compare independent oracle + recheck input hash
                                       |
                     identical? -- yes --> no-op (preserve inode)
                          |
                         no
                          v
                same-filesystem rename (one report)
                          |
                          v
               separate evidence ledger / manifest
```

The evidence files are separate artifacts, not an atomic multi-file commit. A failure after a successful rename is an evidence/reconciliation problem, not a promise that old data can be restored. One writer and trusted private directory are required throughout. No hostile concurrent modifications are supported; symlink tests alone are not a defense against races. Use a disposable project workspace under a private directory, not a real repository, shared mount or production data.

## 3. Exact input/output contract and mathematical oracle

| Property | Version 1 contract |
|---|---|
| Input | Simple TSV, literal TAB separator, exact ASCII header `id<TAB>region<TAB>amount_cents`, LF after every record including final one |
| Encoding | ASCII printable bytes, TAB and LF only; no BOM, CRLF, NUL, quotes, multiline fields or escaping in this restricted dialect |
| ID | `t[0-9]{1,12}` (ASCII), string identity, unique; `t01` and `t1` distinct |
| Region | `east` or `west` exactly, case sensitive |
| Amount | Canonical decimal nonnegative integer, `0` or no leading zeros, maximum 1,000,000 cents; no signs, floats, exponents, whitespace |
| Cardinality | 1–1,000 data rows; exactly 3 fields; no blank rows |
| Limits | ≤1 MiB per input; fixture suite ≤10 MiB; 10 s per pipeline, 10 s per reference validator; scratch admission ≥10 MiB; single writer |
| Reject policy | Any invalid row/header/encoding rejects whole run; no quarantine or silent dropping in v1 |
| Output | ASCII LF TSV, `region<TAB>count<TAB>amount_cents`, one row per observed region, sorted under `LC_ALL=C`, no synthetic TOTAL row; absent region not emitted |
| Publication | One fixed `output/report.tsv`, old regular single-link file may be replaced only after all gates; symlinks/directories/multiple hard links rejected |

A region count is an event count, not a customer count. Amounts in cents avoid rounding: 1200 + 300 = 1500, 800 = 800; 1500 + 800 = 2300 cents (= 23.00 units of the fictional currency). Total count 2 + 1 = 3. East contributes 1500/2300 ≈ 65.22% of total amount, but 2/3 ≈ 66.67% of records. Valid zero counts as an accepted transaction, unlike missing amount. A header-only file has zero data rows and is rejected by this contract, not treated as a legitimate zero-valued transaction.

Maximum sum = 1000 × 1,000,000 = 1,000,000,000 cents, well below 2^53 (9,007,199,254,740,992), where binary64 integers are exact. The tested mawk uses ordinary floating-point numeric representation internally; integer-domain arithmetic remains exact here. Format with `%.0f` rather than introduce decimal currency or rely on implementation-specific integer printf limits. This is not a claim that arbitrary financial decimal calculations in AWK are exact. The ID set is O(N) retained state; region counters O(2). Input bound prevents unbounded group/ID state, not a hard process RSS cap.

Hand-computed baseline (actual tabs in setup):

| ID | Region | Cents |
|---|---|---:|
| t1 | east | 1200 |
| t2 | west | 800 |
| t3 | east | 300 |

Expected report: east count 2 sum 1500; west count 1 sum 800. Reconcile both dimensions independently. The output itself has two data rows, not three; sum of output counts equals three.

## 4. Environment and project workspace

Run the numbered Bash blocks in order in the **same** Bash session. Each is bounded; the authoring test harness uses an additional outer timeout. Read code before running. If a gate fails, stop, diagnose and rerun in a fresh workspace. Do not use sudo or install tools automatically. GNU `mv --no-copy` is required for this reference route; older versions need a separately verified equivalent rename-only implementation. Python is supplied as an independent checker, not a prerequisite programming lesson; review its contract and inputs, do not treat it as an infallible parser. Native CSV extensions are separate.

### B01 — admission and private workspace

```bash
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $(id -u) != 0 ]] || { echo 'non-root required' >&2; exit 1; }
for tool in awk sort sha256sum wc cmp mktemp mv stat timeout python3 df du find grep cat chmod cp ln id rm rmdir sed date mkdir; do
    command -v "$tool" >/dev/null || exit 1
done
WORK=$(mktemp -d)
cd "$WORK"
mv --help > mv-help.txt
grep -F -- '--no-copy' mv-help.txt >/dev/null
rm -- mv-help.txt
mkdir input fixtures output scripts tests evidence
avail=$(df -Pk . | awk 'NR==2 {print $4}')
[[ $avail =~ ^[0-9]+$ && $avail -ge 10240 ]]
printf 'workspace admission passed\n'
```

Expected stdout: `workspace admission passed`. Record versions with `bash --version`, `awk -W version` on mawk (gawk uses `--version`), `sort --version`, `mv --version`, `python3 --version`, `stat -f -c %T .`. Keep this private path until all exercises finish. Do not print real user data.

### B02 — construct synthetic fixtures and separate hand-authored oracles

```bash
printf 'id\tregion\tamount_cents\nt1\teast\t1200\nt2\twest\t800\nt3\teast\t300\n' > input/transactions.tsv
printf 'region\tcount\tamount_cents\neast\t2\t1500\nwest\t1\t800\n' > tests/baseline.tsv
printf 'region\tcount\tamount_cents\neast\t1\t0\n' > tests/zero.tsv
printf 'region\tcount\tamount_cents\neast\t1\t99\n' > tests/old.tsv
printf 'id\tregion\tamount_cents\nt8\teast\t0\n' > fixtures/zero.tsv
python3 - <<'PY'
from pathlib import Path
h = b'id\tregion\tamount_cents\n'
f = Path('fixtures')
cases = {
 'duplicate': h+b't1\teast\t1\nt1\twest\t2\n',
 'malformed': h+b't1\teast\t12ms\n', 'missing_region': h+b't1\t\t2\n',
 'wrong_header': b'id\tarea\tamount_cents\nt1\teast\t2\n',
 'empty': b'', 'header_only': h, 'bad_region': h+b't1\tnorth\t3\n',
 'negative': h+b't1\teast\t-1\n', 'float': h+b't1\teast\t1.5\n',
 'leading_zero': h+b't1\teast\t01\n', 'missing_amount': h+b't1\teast\t\n',
 'extra_field': h+b't1\teast\t2\tx\n', 'bad_id': h+b'1\teast\t2\n',
 'blank': h+b't1\teast\t2\n\n', 'crlf': h.replace(b'\n',b'\r\n')+b't1\teast\t2\r\n',
 'nul': h+b't1\teast\t2\0\n', 'utf8': h+b't1\teast\t\xc3\xa9\n',
 'no_lf': h+b't1\teast\t2', 'overflow': h+b't1\teast\t1000001\n',
 'too_many': h+b''.join(f't{i}\teast\t1\n'.encode() for i in range(1001)),
 'too_large': b'x' * 1048577,
 'late_bad': h+b't1\teast\t2\nt2\twest\tbad\n',
 'quoted': h+b't1\t"east"\t2\n',
 'exponent': h+b't1\teast\t1e2\n',
 'reordered': h+b't3\teast\t300\nt1\teast\t1200\nt2\twest\t800\n',
 'max': h+b''.join(f't{i}\teast\t1000000\n'.encode() for i in range(1000)),
 'independent': h+b't9\twest\t0\nt02\teast\t125\nt2\teast\t75\nt10\twest\t200\n',
}
for name, data in cases.items(): (f/(name+'.tsv')).write_bytes(data)
PY
printf 'region\tcount\tamount_cents\neast\t1000\t1000000000\n' > tests/max.tsv
printf 'region\tcount\tamount_cents\neast\t2\t200\nwest\t2\t200\n' > tests/independent.tsv
cp tests/old.tsv output/report.tsv
sha256sum -- input/*.tsv fixtures/*.tsv tests/*.tsv > evidence/original.sha256
[[ $(du -sb input fixtures tests | awk '{n+=$1} END {printf "%.0f",n}') -le 10485760 ]]
printf 'baseline bytes=%s lines=%s\n' "$(wc -c < input/transactions.tsv)" "$(wc -l < input/transactions.tsv)"
```

Expected stdout: `baseline bytes=60 lines=4`. Count physical LF only because v1 prohibits multiline records and requires final LF; `wc -l` on arbitrary CSV is not record counting. `evidence/original.sha256` uses controlled simple paths. Use `sha256sum --strict -c` only on trusted ledgers, not arbitrary external manifests. The old report deliberately has an unrelated sum of 99, enabling detection of accidental replacement. All data is fictional.

## 5. Implement the reference system in stages

### B03 — AWK extraction, validation and aggregation

```bash
cat > scripts/aggregate.awk <<'AWK'
BEGIN { FS=OFS="\t" }
function bad() { failed=1; exit 65 }
NR==1 {
    if ($0 != "id\tregion\tamount_cents") bad()
    next
}
{
    if (NF!=3 || $1 !~ /^t[0-9]+$/ || length($1)>13 ||
        ($2!="east" && $2!="west") ||
        $3 !~ /^(0|[1-9][0-9]*)$/ || length($3)>7 ||
        $3+0>1000000 || ($1 in seen) || NR>1001) bad()
    seen[$1]=1; count[$2]++; cents[$2]+=$3+0
}
END {
    if (failed || NR<2) exit 65
    for (r in count) printf "%s\t%.0f\t%.0f\n",r,count[r],cents[r]
}
AWK
awk -f scripts/aggregate.awk input/transactions.tsv | sort -t $'\t' -k1,1 > evidence/body.tsv
printf 'east\t2\t1500\nwest\t1\t800\n' > evidence/expected-body.tsv
cmp evidence/body.tsv evidence/expected-body.tsv
cat evidence/body.tsv
```

Expected stdout (tabs): `east  2  1500` then `west  1  800`. AWK default associative-array iteration order is not a stable report order. `sort` orders the body only, so the header stays first. `bad()` sets a flag because AWK's `END` block still runs after `exit`; the flag prevents misleading aggregate emission. This AWK alone does not validate every byte/framing detail; the separate gate below is mandatory. Integer lexical validation precedes numeric coercion (`12ms` would otherwise coerce to 12 in common AWK implementations).

### B04 — independent contract and result oracle

```bash
cat > scripts/oracle.py <<'PY'
import pathlib, re, sys
# Bounded reference checker: independent of AWK and sort; all diagnostics generic.
def compute(path):
    with path.open('rb') as f:
        raw = f.read(1048577)
    if not raw or len(raw)>1048576 or not raw.endswith(b'\n'):
        raise ValueError('framing or size')
    if any(x not in (9,10) and not 32<=x<=126 for x in raw):
        raise ValueError('byte contract')
    lines=raw[:-1].split(b'\n')
    if lines[0]!=b'id\tregion\tamount_cents' or not 2<=len(lines)<=1001:
        raise ValueError('header or count')
    records=[]; ids=set()
    for line in lines[1:]:
        parts=line.split(b'\t')
        if len(parts)!=3: raise ValueError('width')
        tid,region,amount=parts
        if not re.fullmatch(rb't[0-9]{1,12}',tid) or tid in ids:
            raise ValueError('ID')
        if region not in (b'east',b'west') or not re.fullmatch(rb'0|[1-9][0-9]{0,6}',amount):
            raise ValueError('region or amount')
        n=int(amount)
        if n>1000000: raise ValueError('range')
        ids.add(tid); records.append((region,n))
    result=b'region\tcount\tamount_cents\n'
    for region in (b'east',b'west'):
        values=[n for r,n in records if r==region]
        if values: result+=region+b'\t'+str(len(values)).encode()+b'\t'+str(sum(values)).encode()+b'\n'
    return result
try:
    sys.stdout.buffer.write(compute(pathlib.Path(sys.argv[1])))
except (OSError, ValueError, IndexError):
    print('REJECT contract or I/O',file=sys.stderr); sys.exit(65)
PY
timeout 10s python3 scripts/oracle.py input/transactions.tsv > evidence/oracle.tsv
cmp tests/baseline.tsv evidence/oracle.tsv
cat evidence/oracle.tsv
```

Expected header followed by the two hand-calculated rows. Python uses integer sums and explicitly enumerates the two legal regions; it does not reuse AWK output or its grouping logic. Its output is compared to the fixed hand-authored report as a second independent anchor. It reads at most 1 MiB + 1; this deliberately materializes the bounded data for verification, not a scalable streaming design. Shared contract mistakes can affect both implementations; negative tests and hand calculation are essential.

### B05 — Bash publisher (single output commit)

Write the script in your private workspace. The fault modes are explicitly test-only, chosen from a fixed list, never arbitrary shell code. `source` means fixture path, not the Bash `source` command. The caller must run from the admitted workspace; fixed internal directory names are trusted. The script never reads external paths or real data. All stage diagnostics are suppressed in this synthetic exercise, and the ledger uses sanitized reason codes instead. Production observability needs secure, access-controlled diagnostics.

```bash
cat > scripts/publish.sh <<'BASH'
#!/usr/bin/env bash
set -u -o pipefail
export LC_ALL=C TZ=UTC
umask 077
src=${1:-}; fault=${2:-normal}
dest=output/report.tsv
stage=''; ref=''; rows=unknown
reject() {
    printf 'REJECT reason=%s accepted=0 rejected=%s\n' "$1" "$rows" >&2
    exit 65
}
cleanup() {
    [[ -z $stage ]] || rm -f -- "$stage"
    [[ -z $ref ]] || rm -f -- "$ref"
}
trap cleanup EXIT
trap 'reject interrupted' HUP INT TERM
uid=$(id -u) || reject uid
[[ $uid != 0 ]] || reject root
[[ $src =~ ^(input|fixtures)/[a-z_]+\.tsv$ ]] || reject path
case $fault in normal|producer|transform|sink|wrong|rename) ;; *) reject mode;; esac
for dir in input fixtures output scripts; do
    [[ -d $dir && ! -L $dir ]] || reject directory
done
[[ -f $src && ! -L $src ]] || reject source
if [[ -e $dest || -L $dest ]]; then
    [[ -f $dest && ! -L $dest ]] || reject destination
    links=$(stat -c %h -- "$dest") || reject stat
    [[ $links == 1 ]] || reject destination
fi
size=$(wc -c < "$src") || reject size
[[ $size =~ ^[0-9]+$ && $size -gt 0 && $size -le 1048576 ]] || reject size
avail=$(df -Pk output | awk 'NR==2 {print $4}') || reject space
[[ $avail =~ ^[0-9]+$ && $avail -ge 10240 ]] || reject space
before=$(sha256sum -- "$src") || reject hash
ref=$(mktemp output/.reference.XXXXXXXX) || reject staging
stage=$(mktemp output/.candidate.XXXXXXXX) || reject staging
timeout 10s python3 scripts/oracle.py "$src" > "$ref" 2>/dev/null || reject contract
lf=$(wc -l < "$src") || reject count
rows=$((lf-1)) # only after complete validation
producer() {
    timeout 10s cat -- "$src" || return "$?"
    [[ $fault != producer ]] || return 7
}
transform() {
    timeout 10s awk -f scripts/aggregate.awk || return "$?"
    [[ $fault != transform ]] || return 23
}
sink() {
    printf 'region\tcount\tamount_cents\n' || return "$?"
    if [[ $fault == wrong ]]; then
        # Deliberately wrong report; consume whole input before replacing it.
        timeout 10s cat >/dev/null || return "$?"
        printf 'east\t1\t99\n' || return "$?"
    else
        timeout 10s sort -t $'\t' -k1,1 || return "$?"
    fi
    [[ $fault != sink ]] || return 28
}
# No errexit: capture the complete vector immediately, even on failure.
producer | transform | sink > "$stage"
status=("$?" "${PIPESTATUS[@]}")
[[ ${status[*]} == '0 0 0 0' ]] || reject "pipeline_${status[0]}_${status[1]}_${status[2]}_${status[3]}"
# Compare bytes, including the exact header, ordering, counts and integer sums.
cmp -s -- "$stage" "$ref" || reject oracle_mismatch
after=$(sha256sum -- "$src") || reject hash
[[ $before == "$after" ]] || reject input_changed
if [[ -f $dest ]]; then
    cmp -s -- "$stage" "$dest"
    rc=$?
    case $rc in
        0) printf 'NOOP accepted=%s rejected=0\n' "$rows"; exit 0;;
        1) ;; # legitimate difference
        *) reject destination_read;;
    esac
fi
[[ $fault != rename ]] || reject simulated_rename
# Rename only; never copy fallback. Same-directory staging, one private writer.
mv -T --no-copy -- "$stage" "$dest" || reject rename
stage=''
# Commit already happened. A subsequent audit-write failure is not a rollback.
printf 'PUBLISHED accepted=%s rejected=0\n' "$rows"
BASH
chmod 700 scripts/publish.sh
bash -n scripts/publish.sh
printf 'publisher syntax passed\n'
```

Expected: `publisher syntax passed`. The pipeline vector contains overall status followed by each stage; do not execute a separate command between the pipeline and array assignment. Quoting preserves paths; the allowlist constrains the supported paths, and the fixed workspace is a trust assumption. `timeout` bounds individual stages, not the entire shell's memory or all possible descendant lifetimes. Real write errors propagate through `printf`/`sort` and status checks. The sink fault is a deliberate status simulation, not disk exhaustion. The rename fault is a pre-rename simulated rejection, not a failed kernel rename syscall. `trap` handles ordinary exits and selected signals, not SIGKILL, sudden power loss or arbitrary crashes. Inspect cleanup evidence separately; no general claim of cleanup under all failures.

### B06 — baseline publication and idempotency

```bash
# Existing report begins with the hand-authored old total.
cmp output/report.tsv tests/old.tsv
sha256sum output/report.tsv > evidence/old.sha256
bash scripts/publish.sh input/transactions.tsv > evidence/baseline.log
cat evidence/baseline.log
cmp tests/baseline.tsv output/report.tsv
cat output/report.tsv
sha256sum output/report.tsv > evidence/baseline.sha256
inode=$(stat -c %i output/report.tsv)
bash scripts/publish.sh input/transactions.tsv > evidence/repeat.log
cat evidence/repeat.log
sha256sum --strict -c evidence/baseline.sha256 >/dev/null
[[ $(stat -c %i output/report.tsv) == "$inode" ]]
bash scripts/publish.sh fixtures/reordered.tsv > evidence/reordered.log
cat evidence/reordered.log
[[ $(stat -c %i output/report.tsv) == "$inode" ]]
[[ -z $(find output -maxdepth 1 -name '.*' -print -quit) ]]
printf 'baseline and repeat verified\n'
```

Expected: PUBLISHED accepted=3 rejected=0; exact baseline TSV; two NOOP accepted=3 rejected=0 lines; `baseline and repeat verified`. Reordered input has different raw bytes, yet the same aggregate. Its manifest must not claim identical raw input. This distinguishes determinism of output under order-independent aggregation from byte-level input identity. Idempotency here means the committed report stays unchanged for the same verified result, not that audit logs never change.

### B07 — fault matrix: bad data, successful-but-wrong result, partial failure

```bash
# Record explicit status per test. A rejected run must retain old hash and inode.
reject_case() {
    local name=$1 path=$2 mode=$3 rc=0
    bash scripts/publish.sh "$path" "$mode" > "evidence/$name.stdout" 2> "evidence/$name.stderr" || rc=$?
    [[ $rc == 65 && ! -s evidence/$name.stdout && -s evidence/$name.stderr ]] || return 1
    sha256sum --strict -c evidence/baseline.sha256 >/dev/null || return 1
    [[ $(stat -c %i output/report.tsv) == "$inode" ]] || return 1
    [[ -z $(find output -maxdepth 1 -name '.*' -print -quit) ]] || return 1
    printf '%s\t%s\n' "$name" "$rc" >> evidence/rejections.tsv
}
printf 'case\tstatus\n' > evidence/rejections.tsv
bad=(duplicate malformed missing_region wrong_header empty header_only bad_region negative float leading_zero missing_amount extra_field bad_id blank crlf nul utf8 no_lf overflow too_many too_large late_bad quoted exponent)
for name in "${bad[@]}"; do reject_case "$name" "fixtures/$name.tsv" normal; done
for mode in producer transform sink wrong; do reject_case "fault_$mode" input/transactions.tsv "$mode"; done
# Different valid content ensures the pre-rename fault does not take the no-op path.
reject_case fault_rename fixtures/zero.tsv rename
reject_case missing fixtures/absent.tsv normal
reject_case path_escape ../outside.tsv normal
for spec in 'producer:7_7_0_0' 'transform:23_0_23_0' 'sink:28_0_0_28'; do
    name=${spec%%:*}; vector=${spec#*:}
    grep -Fx "REJECT reason=pipeline_$vector accepted=0 rejected=3" "evidence/fault_$name.stderr" >/dev/null
done
grep -Fx 'REJECT reason=oracle_mismatch accepted=0 rejected=3' evidence/fault_wrong.stderr >/dev/null
grep -Fx 'REJECT reason=simulated_rename accepted=0 rejected=1' evidence/fault_rename.stderr >/dev/null
printf 'rejected datasets=%s additional faults=7\n' "${#bad[@]}"
printf 'rejection rows=%s\n' "$(( $(wc -l < evidence/rejections.tsv)-1 ))"
```

Expected 24 invalid-dataset cases and 7 additional cases (31 total). Each pre-commit failure preserves the baseline hash and inode; no staging entries remain after these normal exits. Input validation fails before rows are known for malformed data, so the ledger reports `rejected=unknown`. On valid data that fails the pipeline, the rejected count is the number of validated rows. A rejection is not partial success; accepted=0. For malformed batches, optionally count framing-valid logical records in a separate diagnostic pass, but never invent counts if framing is invalid. Do not sum rejected batch counts as distinct transactions across retries.

### B08 — boundary, collision and independent reference tests

```bash
# Valid boundary cases and a different input exercise, each with hand-computed oracle.
for name in zero max independent; do
    bash scripts/publish.sh "fixtures/$name.tsv" > "evidence/valid_$name.log"
    cmp "tests/$name.tsv" output/report.tsv
    cat "evidence/valid_$name.log"
done
# Restore baseline through the verified publisher, not through an unsafe overwrite.
bash scripts/publish.sh input/transactions.tsv > evidence/restored.log
cmp tests/baseline.tsv output/report.tsv
# Use separate private scratch output namespace for conflict demonstrations.
# The good report is moved out temporarily; these tests are not live-system procedures.
mv -T --no-copy output/report.tsv output/hold.tsv
collision() {
    local rc=0
    bash scripts/publish.sh input/transactions.tsv > evidence/collision.stdout 2> evidence/collision.stderr || rc=$?
    [[ $rc == 65 && ! -s evidence/collision.stdout ]]
}
ln -s hold.tsv output/report.tsv
collision
[[ -L output/report.tsv ]]; rm -- output/report.tsv
ln -s nonexistent output/report.tsv
collision
[[ -L output/report.tsv ]]; rm -- output/report.tsv
mkdir output/report.tsv
collision
[[ -d output/report.tsv ]]; rmdir output/report.tsv
ln output/hold.tsv output/report.tsv
collision
[[ $(stat -c %h output/report.tsv) == 2 ]]; rm -- output/report.tsv
mv -T --no-copy output/hold.tsv output/report.tsv
cmp tests/baseline.tsv output/report.tsv
printf 'valid boundaries=3 destination collisions=4\n'
```

Expected: three PUBLISHED ledger lines (accepted=1,1000,4 respectively) and `valid boundaries=3 destination collisions=4`. Independent dataset `t9 west 0`, `t02 east 125`, `t2 east 75`, `t10 west 200` verifies distinct string IDs including leading zeros in the ID suffix, valid zero amounts and both regions' totals. Its oracle is east 2/200, west 2/200; four rows, 400 cents. Do not copy this reference when attempting the fresh independent build in Section 8. The collision tests deliberately interrupt availability in a disposable workspace; they are not an atomic live migration. Neither reader behavior nor crash persistence is proven by these tests; see Lesson 37 and Lab 08.

### B09 — stable manifest and separate audit evidence

```bash
# Record environment/configuration as explicit stable dependencies. No real paths or secrets.
{
    printf 'schema=tsv-v1\nlocale=%s\ntimezone=%s\n' "$LC_ALL" "$TZ"
    printf 'bash=%s\n' "$BASH_VERSION"
    awk -W version 2>&1 | sed -n '1p'
    sort --version | sed -n '1p'
    mv --version | sed -n '1p'
    python3 --version
    printf 'rows_max=1000\nbytes_max=1048576\namount_max=1000000\n'
} > evidence/config.txt
manifest() {
    printf 'provenance=synthetic hand-authored fixture\n' || return 1
    local bytes lines report_lines
    bytes=$(wc -c < input/transactions.tsv) || return 1
    lines=$(wc -l < input/transactions.tsv) || return 1
    report_lines=$(wc -l < output/report.tsv) || return 1
    printf 'input_bytes=%s\ninput_records=%s\nreport_rows=%s\n' \
        "$bytes" "$((lines-1))" "$((report_lines-1))" || return 1
    sha256sum -- input/transactions.tsv output/report.tsv scripts/aggregate.awk scripts/oracle.py scripts/publish.sh evidence/config.txt tests/baseline.tsv
}
manifest > evidence/manifest.first
bash scripts/publish.sh input/transactions.tsv > evidence/manifest-rerun.log
manifest > evidence/manifest.second
cmp evidence/manifest.first evidence/manifest.second
# Verify the original fixture and hand-authored oracle ledger, not a regenerated one.
sha256sum --strict -c evidence/original.sha256 > evidence/integrity.log
printf 'manifest rerun matched; fixture and oracle hashes verified=%s\n' "$(wc -l < evidence/integrity.log)"
```

Expected: `manifest rerun matched; fixture and oracle hashes verified=34`. This is a readable manifest with tagged metadata plus hash lines, not directly a `sha256sum -c` ledger. The separate original ledger is checkable. `manifest()` is intended only after successful validation and publication; compare with a trusted baseline, not an attacker-supplied regenerated hash. In a production system use a typed schema and atomically publish a versioned manifest/report pair via a separate protocol. Evidence generation here is tested in a healthy private workspace; post-commit failure must be recorded separately. `awk -W version` is mawk-specific; on another implementation record its correct version command and do not claim identical environment. The version pipeline uses a fully consuming filter (`sed -n '1p'`) to avoid an intentional early reader closure. The final script uses no real secrets.

### B10 — final reconciliation and audit trail

```bash
# Reconcile actual report, not just successful command status.
awk -F '\t' 'NR>1 { n+=$2; c+=$3 } END { printf "rows=%.0f cents=%.0f\n",n,c }' output/report.tsv > evidence/reconcile.txt
printf 'rows=3 cents=2300\n' > evidence/reconcile.expected
cmp evidence/reconcile.expected evidence/reconcile.txt
cat evidence/reconcile.txt
printf 'run_id=baseline-reference\nstatus=verified\n' > evidence/audit.txt
printf 'observed_utc=%s\n' "$(date -u +%FT%TZ)" >> evidence/audit.txt
sha256sum evidence/manifest.first >> evidence/audit.txt
cmp output/report.tsv tests/baseline.tsv
sha256sum --strict -c evidence/original.sha256 >/dev/null
[[ -z $(find output -maxdepth 1 -name '.*' -print -quit) ]]
printf 'final reconciliation passed\n'
```

Expected `rows=3 cents=2300` and `final reconciliation passed`. The audit timestamp and run ID are deliberately outside the stable manifest; it references the manifest hash. The audit is local unsigned evidence, not proof of external authenticity. Preserve workspace evidence before cleanup. Rollback in this exercise means no change before commit on failure. After commit, reverting requires an explicitly approved prior trusted version processed through the same validation/publication process; a hash alone cannot recover lost bytes.

## 6. Test matrix, troubleshooting and failure recovery

| Category | Cases and expected outcome | Mandatory evidence |
|---|---|---|
| Baseline | 3 records; east 2/1500, west 1/800; publish | Golden cmp, row and amount reconciliation |
| Valid boundaries | Zero 1/0; max 1000/1,000,000,000; independent 4/400 | Exact separate hand-authored report for each |
| Repeat | Baseline repeated; reordered rows; manifest rerun | NOOP ledger, unchanged baseline inode in B06, identical manifest in B09 |
| Malformed schema | Duplicate, malformed number, missing region/amount, wrong header, empty, header-only, bad region, negative, float, noncanonical leading zeros, extra field, bad ID, blank, quoted, exponent, late bad row | Whole-batch rejection; generic reason, no staged output |
| Bytes and limits | CRLF, NUL, non-ASCII, missing final LF, overflow, too many rows, oversized input | Rejection and prior report unchanged |
| Pipeline faults | Producer returns 7, transform returns 23, sink returns 28 after otherwise complete data | Overall and individual status vector; no publication even if report would match |
| Semantic fault | All stages succeed; wrong report | Independent oracle mismatch |
| Pre-rename fault | Valid different output, simulated refusal | Old report unchanged; temporary files gone |
| Path errors | Missing file, path escape | Rejection; no outside reads |
| Destination conflicts | Symlink, dangling symlink, directory, hard-link alias | All rejected; protected report restored only in disposable test |
| Integrity | Original source and oracles after all tests | Original ledger verifies; not regenerated |

Diagnostic playbook:

| Symptom | Likely explanation | Minimal safe investigation |
|---|---|---|
| Wrong header | Comma delimiter or wrong field name | Inspect synthetic bytes with `od`; verify dialect before parser selection |
| Count seems one too high | Header included in physical count | Recompute `wc -l` minus header only under validated LF TSV contract |
| Amount 0 from malformed token | AWK implicit numeric conversion | Test lexical pattern before `+0`; reproduce with `12ms` |
| Repeated ID changes count | Deduplication policy violated | Check exact string IDs; reject rather than choose arbitrary first/last record |
| Different group order | AWK array traversal or locale | Sort validated body, set `LC_ALL=C`, do not sort header |
| Pipeline returns failure yet output looks correct | Producer emitted all bytes before failure | Inspect recorded status vector; reject even if oracle matches |
| All statuses zero yet report wrong | Defective transform/contract | Compare hand oracle and independent checker; inspect grouping and keys |
| No-op unexpectedly publishes | Changed bytes or noncanonical formatting | `cmp`, version and configuration comparison; check input digest |
| Rename refused | Unsupported option, wrong destination or filesystem | Verify tool version and private destination; never silently copy over live report |
| Audit write fails after rename | Commit succeeded but evidence incomplete | Stop; verify current report and manifest status; reconcile; do not claim rollback |

Recovery sequence: record stage and failure code; verify old hash when pre-commit; remove only known staging paths inside the private workspace; reproduce smallest synthetic failure; change one cause; rerun positive and negative tests. If evidence is missing or publication state is uncertain, mark incomplete and inspect the actual committed bytes. Never disable validation to make a demonstration pass. If `df` is insufficient, stop; no disk filling tests. Use `find` read-only to list workspace files before removing anything. Retain requested evidence then delete only the known private workspace through a trusted file manager or remove known files individually. Do not run recursive deletion against user-controlled paths.

## 7. Deliverables and acceptance gates

The authoritative curriculum tree is unchanged. The following is a suggested **local implementation workspace**, not additional curriculum files to generate in this turn:

```text
private-workspace/
├── README.md                 # learner-written run/recovery instructions
├── input/transactions.tsv    # immutable baseline
├── fixtures/                 # synthetic negative and boundary inputs
├── scripts/                  # aggregate.awk, oracle.py, publish.sh
├── output/report.tsv         # single committed artifact
├── tests/                    # independently authored expected reports
└── evidence/                 # ledger, manifest, run logs, status and integrity checks
```

README template (fill with your actual evidence, not this reference's observations): project objective; requirements and non-goals; setup/version commands; exact dialect and field bounds; input provenance; algorithm and pipeline diagram; run commands; expected reports and invariants; failure matrix with observed statuses; actual resource measurements (or explicitly not measured); publication and no-op policy; cleanup and recovery; known limitations; author, reviewer and date. Include the schema from Section 3, Bash and AWK code, test fixtures, oracle, stable manifest, run-specific logs and rejected ledger. For every test record `case | fixture SHA-256 | expected decision | observed stage statuses | published hash before/after | stage cleanup | pass/fail | correction`. For invalid inputs record accepted=0; report rejected count only if established; unknown is not zero. Track logical input count separately from committed output row count. For valid published or no-op inputs accepted + rejected must equal validated row count (header excluded). For valid input rejected after transformation, accepted=0 and rejected=validated row count under this batch policy.

| Mandatory gate | Pass condition | Evidence |
|---|---|---|
| Authorization and resource admission | Synthetic-only, non-root, private same-filesystem destination, verified tool versions, bounded workload | Setup log and resource budget |
| Input quality | Whole-batch rejection for every declared invalid case; valid zero accepted | Test matrix and sanitized ledger |
| Correctness | Independent expected report matches actual; 3/2300 reconciliation; independent fixture matches | Golden files, comparisons and arithmetic |
| Reliability | Producer, transform, sink and oracle failure reject; old report intact; staging removed in normal failure | Per-stage statuses, hashes, inode and staging inventory |
| Safety and privacy | Original hashes unchanged; no symlink/directory overwrite, no external paths | Original ledger, collision results |
| Reproducibility | Stable manifest repeated; no-op report unchanged; dependencies recorded | Manifest comparison, run-specific audit linkage |
| Documentation and recovery | README, schema, script, fixtures, test log, rollback and cleanup notes | Reviewable evidence folder |
| Independent review | Fresh run against separate hand-calculated oracle; defend implementation unaided | Reviewer or self-review record |

All gates mandatory; a high numeric assessment score cannot override any mandatory correctness or safety failure. Optional CSV mastery is a separate pending gate, not a TSV pass. Actual learner deliverables and evidence must be produced by the learner, not inferred from this author-tested reference.

## 8. Independent implementation and professional extensions

### Fresh challenge — do not copy the reference script

Create a new private workspace and a contract-compatible fixture with `t11 west 400`, `t12 east 0`, `t13 west 100`, `t14 east 250`, `t15 east 50`. Predict group and global results before running anything. Build your own strict TSV extractor, validation gate and aggregator; sort deterministically, verify a separate expected report, publish through staging, record hashes and repeat. Add a duplicate ID with a conflicting amount, a missing amount, a malformed exponent, valid zero and a producer failure after all bytes are emitted. Add one unannounced new case from a reviewer. Do not modify existing oracles to make tests pass. Record the exact old report after each failure and justify the final decision. Produce README, manifest and evidence ledger according to Section 7.

**Answer key — reveal only after your independent implementation:** east count 3, cents 300; west count 2, cents 500; total 5 and 800 cents. The zero amount is a valid event. East share of amount 37.5%, share of record count 60%. A duplicate or malformed input rejects the complete batch. A repeat of the correct input is a no-op. The answer key is independently hand calculated; the fresh learner solution has not been executed by the author. A separate four-row reference fixture is tested in B08.

### Optional CSV extension (not executed; native-parser verification pending)

Reuse Lab 05. Admit either csvkit or Miller after checking its version and native dialect and type-inference options. Use a synthetic CSV input with quoted region values and a separately defined extra descriptive field containing `"note, with comma"` or an escaped quote; validate exact four-column CSV header/width and data types *before* projecting to the restricted three-field TSV. Parse logical CSV rows using a format-aware parser; no `cut -d,`, `awk -F,`, or blind replacement. Explicitly validate the projected TSV again, preserve string IDs and canonical integer amounts, and compare report with an equivalent hand-authored TSV oracle. Test quoted commas, escaped quotes, multiline quoted fields, malformed records, missing fields, duplicate IDs, and inference that may alter values. Document the exact native command and test output; do not label the extension passed until native execution and independent comparison succeed. This is a proposed design extension, not an installed-tool claim. No new production data, tools or costs are required for the core project.

Advanced discussion (no implementation required): How would you scale beyond the 1 MiB/1,000 row contract? Consider partitioned validation with global uniqueness, external sort, memory budget per stage, durable commit, a lock or single-writer coordinator, versioned artifacts, and a trusted manifest. Explain why per-partition uniqueness is insufficient for global duplicate detection. Record peak RSS and scratch occupancy only if actually measured. A real ETL system also needs access controls, source snapshots, monitoring, retry policy, retention, schema evolution and operational owners. None of these are proven by this local project.

## 9. Assessment and review

| Competency | Points | Required demonstration |
|---|---:|---|
| Contract and prerequisites | 10 | Dialect, bounds, exact header, missing vs zero |
| Extraction and validation | 20 | Strict field/byte checks and duplicate rejection |
| Transformation and arithmetic | 20 | Independent correct regional and global counts/cents |
| Failure and publication design | 20 | Status vectors, rejected partial/incorrect candidate, old output preserved |
| Safety and resource discipline | 10 | Non-root private workspace, original hashes, no outside paths |
| Reproducibility and evidence | 10 | Stable manifest, no-op, separate audit and run log |
| Independent defense | 10 | Explain solution, fix unseen failure unaided |
| Total | 100 | Suggested ≥85 and all mandatory gates passed |

Command recall without notes: write AWK code that rejects an empty amount before conversion; write an exact key sort; capture overall status and `PIPESTATUS` in one assignment; explain `mv -T --no-copy`; verify the original checksum ledger. Explain why a successful report hash from an untrusted ledger is not proof of correctness. Explain why a zero-valued event still contributes one count, and why an empty region is invalid rather than a third region. Explain whether same output after reordering implies identical input bytes (no). Demonstrate a pre-commit failure and a valid-but-wrong output; show evidence rather than assertions. Review the code line by line with a human reviewer or a fresh-run self-review and document any corrections. Learner mastery remains pending.

## 10. Author execution evidence and source register

Controlled reference: Debian GNU/Linux 13.3, Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4 20250131, CPython 3.13.5. All runnable blocks extracted from this Markdown, syntax checked and executed in sequence as an unprivileged user in a newly created isolated private temporary directory, with clean environment, C locale and an outer timeout. No packages installed. Reference tests are not learner execution. No actual disk exhaustion, hard resource isolation or forced crash was tested.

| Observation | Actual reference result |
|---|---|
| Baseline raw | 60 bytes, 4 LF, 3 data rows |
| B03/B04 | Exact hand oracle comparisons passed |
| Baseline publish | PUBLISHED accepted=3 rejected=0; east 2/1500, west 1/800 |
| Repeat and reorder | Two NOOP results, same inode and hash |
| Invalid data | 24/24 rejected |
| Additional fault/path cases | 7/7 rejected; total 31 pre-commit rejection records |
| Pipeline faults | Overall/stages 7/7,0,0; 23/0,23,0; 28/0,0,28 |
| Successful but wrong | Oracle mismatch, no publish |
| Valid zero, max, independent | 3/3 expected output comparisons, accepted 1/1000/4 respectively |
| Destination conflicts | 4/4 rejected |
| Manifest rerun | Stable manifest compared equal; separate audit timestamp |
| Original fixture and oracle ledger | 34/34 SHA-256 checks passed |
| Reconciliation | rows=3 cents=2300 |
| Bash blocks | 10 syntax checks, 10 execution blocks |

Reference results are scoped to the tested implementation and synthetic cases. No measured peak RSS, scratch occupancy, concurrency, crash durability, cross-filesystem replacement or authentic signed provenance. No claim of general CSV conformance. Native csvkit/Miller unavailable; TSV is permitted by the roadmap, CSV extension pending. The exact upstream revision named in the original prompt (`Computer_Fundamentals(2).md`) was not available; the available dated Computer Fundamentals file, roadmap and prompt module trees matched exactly (59 Markdown entries, 12 child directories). Earlier lesson bodies not present cannot be independently verified. The curriculum path and file name are preserved. No claims of whole-module completion/freeze.

### Correction and re-review

Initial execution passed all ten blocks. Inspection found that the stage-vector diagnostic used spaces rather than the intended underscore separator, and manifest count extraction needed explicit command-status checks. The diagnostic was corrected and exact vector assertions added; manifest count collection and dependency admission were strengthened. All ten revised blocks matched their independently specified stdout, with empty stderr at the outer harness level. All 28 existing generated Markdown files were preserved by SHA-256 comparison.

### Technical sources (retrieved web search results and local behavior, accessed 2026-12-06)

| Source | Verification relevance and limits |
|---|---|
| [GNU Bash — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Overall status and pipefail; Bash 5.2 actual execution corroborates |
| [GNU Bash — Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | PIPESTATUS; actual immediate-capture tests corroborate |
| [POSIX awk manual reproduction](https://man7.org/linux/man-pages/man1/awk.1p.html) | Fields, numeric strings, associative arrays; tested mawk, not gawk |
| [GNU AWK — locale and conversions](https://www.gnu.org/software/gawk/manual/html_node/Locale-influences-conversions.html) | Locale affects conversions; use C, implementation differences remain |
| [GNU Coreutils — sort](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | Sort keys and locale; online version newer than installed 9.7, test installed behavior |
| [Debian trixie mv(1)](https://manpages.debian.org/trixie/coreutils/mv.1.en.html) | `--no-copy` availability; local help and rename execution |
| [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | Atomic replacement semantics, filesystem boundary |
| [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html) | Synchronizing file vs directory; crash durability not tested |
| [Python CSV documentation](https://docs.python.org/3/library/csv.html) | Format-aware parsing and newline considerations for optional extension; not native csvkit/Miller proof |

Sources are paraphrased; source snippets support core claims and local version-matched execution provides bounded evidence. Exhaustive full-page/multiple independent source verification remains pending; do not confuse current online manual version with the installed release. Original curricular basis: `03-Linux-Text-and-Data-Processing(2).md`, Project 01 section and shared acceptance gates; `Pasted text(20261204-222516).txt`, original review register; available `Computer_Fundamentals(20261204-222049).md`, module tree. Reference implementation choices made for this lesson: ASCII TSV restrictions, allowed east/west, canonical integer grammar, 1,000 row and 1,000,000 cent limits, fault modes, independent checker, fixture/oracle construction, single-writer policy, assessment allocation. These are curriculum design choices, not claims that they were prescribed exactly by the original roadmap.

## 11. Mandatory review register (all 76 original labels)

Review scope: this single project file, not all topics in the parent module. **Bounded pass** means applicable content and controlled tests support the criterion within the stated contract. **Reviewed** means design or conceptual review, not execution. **Pending** means verification incomplete. **Outside scope** means upstream or downstream topic deliberately not re-taught. No label certifies the entire roadmap. Conditional freeze remains withheld until outstanding gates and independent learner/reviewer requirements are resolved.

| # | Original criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Reviewed | One scheduled file; scope, assessment, evidence and freeze disclosure. |
| 2 | Curriculum alignment | Reviewed | Project 01 roadmap scope and prerequisite mapping. |
| 3 | Project tree coverage | Bounded pass | Three available trees match 59 Markdown entries; original named upstream revision pending. |
| 4 | Topic completeness | Reviewed | ETL, contract, independent oracle, publication, evidence and optional extension included. |
| 5 | Technical accuracy | Bounded pass | Executed 10 blocks; limited implementation contract. |
| 6 | Source verification | Pending | Nine retrieved source entries and local tests; exhaustive corroboration and version coverage incomplete. |
| 7 | Learning sequence | Reviewed | Contract → oracle → stages → negative tests → independent build. |
| 8 | Beginner accessibility | Reviewed | Worked counts, definitions, setup and prerequisite gate. |
| 9 | Technical depth | Reviewed | Exact arithmetic, state size, atomicity versus durability, failure semantics. |
| 10 | Text and binary data accuracy | Bounded pass | ASCII byte contract tested with NUL and non-ASCII negatives. |
| 11 | Character encoding accuracy | Bounded pass | Restricted ASCII; not full UTF-8 conformance. |
| 12 | Data-volume calculation accuracy | Bounded pass | 60 bytes, 4 LF, 3 data rows measured. |
| 13 | Large-file inspection | Outside scope | File inspection taught in SC01; input bounded here. |
| 14 | Grep accuracy | Bounded pass | Fixed grep patterns for status assertion; no search curriculum repetition. |
| 15 | Regular expression accuracy | Bounded pass | ID and amount patterns tested on malformed and valid cases. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted paths and fixed scope; no arbitrary pathname claim. |
| 17 | Ripgrep accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 18 | Field-extraction accuracy | Bounded pass | Exact TAB fields and width validated. |
| 19 | Dataset combination accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 20 | Sorting accuracy | Bounded pass | Sorted body, exact report comparison. |
| 21 | Locale-dependent behavior | Bounded pass | C locale pinned and documented. |
| 22 | Deduplication accuracy | Bounded pass | Duplicate ID rejects; no arbitrary record elimination. |
| 23 | Character transformation | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 24 | Sed accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 25 | Safe file editing | Bounded pass | Separate candidate, no in-place edit. |
| 26 | AWK processing accuracy | Bounded pass | Native mawk tested. |
| 27 | AWK transformation accuracy | Bounded pass | Regional count and integer cents. |
| 28 | Aggregation accuracy | Bounded pass | Manual totals, maximum and independent case. |
| 29 | Bulk-processing accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 30 | Filename-handling safety | Reviewed | Private workspace fixed paths; unrestricted filenames outside scope. |
| 31 | Stream splitting and formatting | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 32 | Binary inspection accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 34 | Base64 accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 35 | Line-ending normalization | Bounded pass | CRLF and absent final LF rejected. |
| 36 | CSV and TSV accuracy | Bounded pass | Simple TSV contract verified; CSV extension pending. |
| 37 | Structured CSV parsing | Pending | Optional csvkit/Miller missing; no native verification. |
| 38 | JSON format accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 39 | Jq processing accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 40 | JSONL processing accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 41 | YAML processing accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 42 | Yq implementation compatibility | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 43 | Compressed-stream processing | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 44 | Log-processing accuracy | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 45 | Data-validation accuracy | Bounded pass | 24 malformed datasets and explicit whole-batch policy. |
| 46 | Data-transformation correctness | Bounded pass | Independent Python and hand report comparisons. |
| 47 | Streaming and memory behavior | Reviewed | O(N) ID state and bounded oracle materialization; no RSS test. |
| 48 | Pipeline failure handling | Bounded pass | Explicit stage vector and simulated faults. |
| 49 | Safe output publication | Bounded pass | Same-directory rename, collision rejection; crash/concurrency pending. |
| 50 | Idempotency and reproducibility | Bounded pass | NOOP, manifest equality and documented dependencies. |
| 51 | Large-data processing | Reviewed | Bounded local data only; scaling extension not executed. |
| 52 | Data provenance accuracy | Reviewed | Stable manifest plus audit; unsigned provenance. |
| 53 | Data-integrity verification | Bounded pass | 34 original hashes checked. |
| 54 | ETL project accuracy | Bounded pass | Core ETL reference matches roadmap fixed oracle; learner pending. |
| 55 | ML dataset profiling | Outside scope | Project 02 next. |
| 56 | AI inference log-analysis project | Outside scope | Project 03 later. |
| 57 | Command and pipeline verification | Bounded pass | 10 extracted blocks syntax and execution; no exhaustive test. |
| 58 | Platform compatibility | Pending | One Linux environment; no cross-platform or old mv verification. |
| 59 | Troubleshooting methodology | Reviewed | Diagnostic playbook and failure matrix. |
| 60 | Evidence integrity | Bounded pass | Measured results separated from proposed/untested cases. |
| 61 | Practical applicability | Reviewed | Fictional operations ETL, no production claim. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root private synthetic run; no real disk exhaustion. |
| 63 | Data protection | Bounded pass | Original source hash and old report checks. |
| 64 | Security and privacy | Reviewed | Trusted private paths, sanitized errors; no adversarial race claim. |
| 65 | Redaction correctness | Outside scope | Owned by other module lessons/labs; not re-taught or certified by this project. |
| 66 | Resource and cost awareness | Reviewed | Input/row/amount/time/scratch admission; no cost or hard RSS claim. |
| 67 | Laboratory coverage | Reviewed | Labs 03/05/08 reused; their mastery not certified. |
| 68 | Practical project coverage | Reviewed | This project has implementation, test gates and evidence; other projects pending. |
| 69 | Supporting document coverage | Reviewed | Local README, schema, logs, manifest requirements; scheduled supporting files untouched. |
| 70 | Prerequisite management | Reviewed | Explicit prerequisites and next project boundary. |
| 71 | Scope management | Reviewed | No databases/cloud/ML or upstream theory repetition. |
| 72 | Learning outcomes | Reviewed | Observable objectives and pass criteria. |
| 73 | Assessment coverage | Reviewed | Guided tests, independent challenge, 100-point rubric; learner pending. |
| 74 | Industry relevance | Reviewed | Reliable ETL, exact cents, manifests and operational limitations. |
| 75 | Structural consistency | Bounded pass | Exact target path and unchanged earlier artifacts. |
| 76 | Objective fulfillment | Pending | Reference core implemented and tested; full freeze and learner project completion pending. |

**Finalization:** Reviewed reference candidate; core TSV tests passed. Native CSV extension, comprehensive standards/platform verification, adversarial filesystem isolation, actual disk exhaustion, abrupt interruption, durability, independent learner implementation and exact original upstream revision remain outstanding. Do not freeze unconditionally. Next scheduled file: `Projects/02-ml-dataset-profiling-and-integrity-manifest.md`.
