# Lab 03 — AWK aggregation and sort deduplication

**File:** `03-awk-aggregation-and-sort-deduplication.md`  
**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/` · **Directory:** `Labs/`  
**Scheduled file:** 42/59 · **Lab:** 03/08 · **Version:** 1.0 — reviewed candidate, freeze conditional.  
**Review date:** 2026-12-06.

## 1. Purpose, prerequisites and learning contract

Apply lessons 08–17 to a reproducible, bounded data-processing workflow. Produce group counts, sums and arithmetic means from synthetic integer measurements; explain how exact duplicates, repeated keys and join multiplicity differ; verify output against a separately authored oracle rather than trusting command success.

The available roadmap `03-Linux-Text-and-Data-Processing(2).md` §6, `Labs/03-awk-aggregation-and-sort-deduplication.md`, explicitly requires `group.txt`, `fields.txt`, malformed numbers, duplicate keys, zero, AWK/sort/uniq/join, stable ordering, per-stage statuses, manual counts and staged output. The guided targets are a: count 2, sum 30, mean 15; b: count 1, sum 5, mean 5; grand sum 35. The original prompt `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` match the normalized roadmap subtree (59 Markdown files; 12 child directories). The exact named `Computer_Fundamentals(2).md` revision is not available. Lessons 01–19 are not present as lesson bodies here; prerequisites are grounded in the roadmap, not claimed as inspected lessons. The expanded fixtures, grammar, caps, manual oracle, helper and scoring below are instructional choices.

| Prerequisite | Admission check |
|---|---|
| Lessons 08–09 | Extract fields with `cut`; explain sorted join keys and unmatched records. |
| Lessons 10–11 | Explain numeric versus lexical sort; distinguish stable sorting, adjacent deduplication and global deduplication. |
| Lessons 12–14 | Recall literal/regular-expression transformations and why raw inputs are kept unchanged. |
| Lessons 15–17 | Explain `FS`, `OFS`, `NF`, `NR`, pattern/action, `BEGIN`, `END`, associative arrays and `printf`. |
| Lessons 34–39 | Reuse schema validation, retained state, pipeline statuses, candidate publication, resource caps and checksums. |
| Upstream Linux command-line | Explain single quotes, Bash arrays, redirection, exit status and file permissions. |

Remediate missing prerequisites before running the lab. Suggested learning duration: 15 minutes admission + 55 guided + 25 negative testing + 40 independent + 20 review = 155 minutes. No paid compute, package installation or Python programming knowledge is required. A supplied Python standard-library byte gate is used as a supporting tool, not as the aggregation implementation. Native AWK, GNU sort, uniq and join are mandatory for live mastery.

**Learning outcomes:** derive and defend a record contract; manually calculate group totals and weighted means; distinguish numeric coercion from validation; implement bounded associative-array aggregation; verify deterministic ordering and explicit duplicate semantics; predict join row counts; capture each pipeline stage; preserve originals and previous results; independently reproduce the workflow on a changed corpus.

## 2. Mental model and input contract

```text
immutable synthetic input -> byte/framing gate -> AWK grammar + numeric gate
   -> count/sum per group -> deterministic sort -> private candidate
   -> independently authored golden comparison -> original hash recheck
   -> new output name only (reject collision)
```

A physical record is one LF-terminated line. `group.txt` has no header, one ASCII lowercase letter as a group, one ASCII space, then a canonical nonnegative integer. Accepted numbers are `0` or a nonzero digit followed by at most six digits, and the value must be at most 1,000,000. `10ms`, `1e2`, `+1`, `-1`, `01`, `NaN`, decimal fractions, empty fields and extra whitespace are rejected. A value of zero is valid and contributes one observation, not a missing value. The byte gate rejects tabs, CR, NUL, non-ASCII, missing final LF, empty inputs and bytes beyond the cap. The AWK gate rejects blank lines and grammar violations. No real financial records or personal data.

| Limit | Rationale |
|---|---|
| 4096 bytes, 1–100 records | Bound input and test work; reject oversize before full read. |
| 8 distinct groups | Bound associative-array entries. |
| 0–1,000,000 integer units per record | Total at most 100 × 1,000,000 = 100,000,000. |
| C locale | Reproducible ASCII ordering and decimal point. |
| Report TSV, four columns | group, count, sum, mean shown to two decimal places; `TOTAL` first in C collation. |

The quantity is synthetic measurement units, not monetary currency. Integer totals within this small range are exactly representable in ordinary binary64 arithmetic. Division need not be exact; displayed means round to two decimal places using the admitted implementation. Avoid floating-point currency; use validated minor units and a separately specified rounding rule or a suitable decimal arithmetic system for real money. Do not generalize these small bounds to unlimited data.

### 2.1 Manual oracle — before running AWK

| Record | Group | Value | Running a count/sum | Running b count/sum |
|---|---|---:|---|---|
| 1 | a | 10 | 1/10 | 0/0 |
| 2 | b | 5 | 1/10 | 1/5 |
| 3 | a | 20 | 2/30 | 1/5 |

- Group a: count = 2; sum = 10 + 20 = 30; mean = 30/2 = 15.00.
- Group b: count = 1; sum = 5; mean = 5/1 = 5.00.
- Total count = 3; total sum = 35; global mean = 35/3 ≈ 11.67.
- Incorrect global mean = (15 + 5)/2 = 10, because the groups have unequal sizes. A weighted group mean = (2×15 + 1×5)/3 = 35/3. Use exact sums and counts rather than rounded group means.
- Adding `a 0` yields a count 3, sum 30, mean 10.00; total count 4, sum 35, mean 8.75.

### 2.2 Record identity and duplicate policy

Repeated group keys are normal measurements. The group report intentionally counts every valid row, including byte-identical rows. Without a unique event ID, two equal rows might represent two separate observations. Never automatically deduplicate measurements. `fields.txt` is a separate tab-separated teaching corpus for key/record identity; its columns are synthetic ID, group, value. Here, exact duplicates can be removed **only under the declared demonstration policy**; different payloads sharing an ID are conflicts to investigate, not arbitrary rows to discard.

| Operation | Meaning |
|---|---|
| `uniq` | Remove adjacent equal whole lines. |
| `sort -u` with no explicit keys | Under C locale, remove globally identical whole lines, changing order. |
| `sort -s -t "$tab" -k1,1` | Sort by first field while preserving input order among equal keys. |
| `sort -u -t "$tab" -k1,1` | Treat comparison-key equality as duplicate; may silently discard distinct payloads. Not our conflict policy. |
| `awk '!seen[$0]++'` | First occurrence of each exact record, preserving original order, with state proportional to unique lines. |
| `join -t "$tab" --check-order ...` | Inner join on first field by default; inputs must be ordered on compatible keys. |

With m matching rows on the left and n on the right for a key, an inner join produces m×n pairs. For a unique dimension, require one matching right row per required left key; check unmatched keys separately. `join` defaults to dropping unmatched rows. Neither a successful join nor a sorted output proves the intended cardinality. See [S2–S5].

## 3. Admission, safety and execution conventions

Use an ordinary-user authorized Linux VM, WSL2 guest-native filesystem or private container. No sudo, root execution, real records, network, production directories, concurrent writers or in-place changes. The working directory must be a trusted private parent (not a hostile shared location). The lab assumes local filesystem hard links and Bash. Reject symlinks and existing output names; do not point commands at user data. The byte checks are not a race-proof sandbox. All tests operate on a bounded synthetic corpus. All Bash blocks B01–B10 must be run sequentially in the **same shell**; do not run separate login shells between them. Begin in a directory you own, with free disk space (a few MiB is sufficient for this lab's files; not a formal quota). Stop on unexpected status or output; do not continue with a partly created setup. Review expected output before execution. GNU tools and `/usr/bin/env` assumed; no installation instructions if missing. `mawk -W version` is implementation-specific; `gawk --version` is appropriate for GNU awk. Record actual versions rather than claiming portability.

### B01 — Admit tools and create a private workspace

```bash
set -euo pipefail
export LC_ALL=C
umask 077
[[ $(id -u) != 0 ]]
for tool in awk sort uniq join cut wc cmp sha256sum mktemp ln python3 find xargs timeout; do
    command -v "$tool" >/dev/null
done
LAB=$(mktemp -d "$PWD/awk-lab.XXXXXXXX")
cd -- "$LAB"
mkdir input expected work output
printf 'admission=pass\n'
```

Expected stdout:

```text
admission=pass
```

Record Bash version (`printf '%s\n' "$BASH_VERSION"`), OS, `sort --version`, `uniq --version`, `join --version`, AWK implementation and `python3 --version` in the evidence template. `umask 077` makes newly created private files inaccessible to other ordinary users by default. The temporary workspace stays available for inspection; no automatic recursive deletion is used. If admission fails, stop and arrange a permitted environment, not a silently substituted tool. For offline theory, manually solve the tables and mark native execution pending.

### B02 — Construct controlled fixtures and hand-authored oracle

```bash
printf 'a 10\nb 5\na 20\n' > input/group.txt
printf 'a 10\nb 5\na 20\na 0\n' > input/zero.txt
printf 't2\ta\t10\nt1\tb\t5\nt2\ta\t10\nt2\ta\t20\nt3\ta\t0\n' > input/fields.txt
printf 'a\tleft2\nb\tleft3\na\tleft1\nc\tleft4\n' > input/left.tsv
printf 'a\tright2\nb\tright3\na\tright1\nd\tright4\n' > input/right.tsv
printf 'TOTAL\t3\t35\t11.67\na\t2\t30\t15.00\nb\t1\t5\t5.00\n' > expected/group.tsv
printf 'TOTAL\t4\t35\t8.75\na\t3\t30\t10.00\nb\t1\t5\t5.00\n' > expected/zero.tsv
printf 'a 12\nc 0\na 8\nc 4\nb 6\n' > input/independent.txt
printf 'TOTAL\t5\t30\t6.00\na\t2\t20\t10.00\nb\t1\t6\t6.00\nc\t2\t4\t2.00\n' > expected/independent.tsv
printf 'group_records=%s group_bytes=%s\n' "$(wc -l < input/group.txt)" "$(wc -c < input/group.txt)"
```

Expected stdout:

```text
group_records=3 group_bytes=14
```

The byte calculation is 5 + 4 + 5 = 14, counting LF in each record. The golden files use literal tab escapes in `printf`, not visual spacing. Their contents were specified independently of AWK results.

## 4. Guided processing and duplicate investigations

### B03 — Observe coercion and inspect fields

```bash
awk '{print NR, NF, $1, $2}' input/group.txt
printf 'bad 12ms\nbad nope\n' | awk '{printf "coerced=%d\n", $2+0}'
cut -f1,3 input/fields.txt
```

Expected stdout:

```text
1 2 a 10
2 2 b 5
3 2 a 20
coerced=12
coerced=0
t2	10
t1	5
t2	10
t2	20
t3	0
```

AWK reads records, then splits fields; default whitespace splitting is broader than our exact space grammar, so inspecting `NF` alone does not enforce it. The `+0` examples are deliberately unsafe coercions for diagnosis only: the tested implementation turns a numeric prefix into a number and a nonnumeric string into zero. This can corrupt sums while producing apparently plausible reports. Validate the entire textual number before conversion. `cut` defaults to a tab delimiter; this fixture has no quoting or embedded tabs inside a field. Do not apply this method to general CSV.

### B04 — Compare adjacency, global identity and key equality

```bash
tab=$'\t'
uniq input/fields.txt > work/adjacent.tsv
sort -u input/fields.txt > work/global.tsv
awk '!seen[$0]++' input/fields.txt > work/first.tsv
sort -u -t "$tab" -k1,1 input/fields.txt > work/key-only.tsv
printf 'raw=%s adjacent=%s global=%s first=%s key_only=%s\n' \
  "$(wc -l < input/fields.txt)" "$(wc -l < work/adjacent.tsv)" \
  "$(wc -l < work/global.tsv)" "$(wc -l < work/first.tsv)" "$(wc -l < work/key-only.tsv)"
cut -f1 input/fields.txt | sort | uniq -c
printf 'conflicting_ids:\n'
awk -F '\t' '{if ($1 in payload && payload[$1] != $0) conflict[$1]=1; else if (!($1 in payload)) payload[$1]=$0} END {for (id in conflict) print id}' input/fields.txt | sort
```

Expected stdout (GNU `uniq -c` pads counts):

```text
raw=5 adjacent=5 global=4 first=4 key_only=3
      1 t1
      3 t2
      1 t3
conflicting_ids:
t2
```

The nonadjacent exact `t2,a,10` row is not removed by adjacent `uniq`; global full-record dedup removes one row. Key-only uniqueness removes a different payload (`t2,a,20`) as well. This is not acceptable conflict resolution. `seen` retains one key per distinct exact line, so memory grows with cardinality. The conflict detector retains the first full row per ID and flags mismatches; the bounded corpus is already known-valid TSV. Never use bare `sort -u -k1,1` as a general business-rule deduplicator.

### B05 — Stable order and join cardinality

```bash
sort -s -t "$tab" -k1,1 input/fields.txt > work/stable.tsv
printf 'stable_t2_values:\n'
awk -F '\t' '$1=="t2" {print $3}' work/stable.tsv
sort -s -t "$tab" -k1,1 input/left.tsv > work/left.tsv
sort -s -t "$tab" -k1,1 input/right.tsv > work/right.tsv
join -t "$tab" --check-order work/left.tsv work/right.tsv > work/join.tsv
printf 'joined_rows=%s\n' "$(wc -l < work/join.tsv)"
cat work/join.tsv
printf 'left_only:\n'
join -t "$tab" --check-order -v 1 work/left.tsv work/right.tsv
printf 'right_only:\n'
join -t "$tab" --check-order -v 2 work/left.tsv work/right.tsv
if join -t "$tab" --check-order input/left.tsv work/right.tsv > work/unsorted.partial 2> work/unsorted.err; then
    exit 1
else
    printf 'unsorted_join=rejected\n'
fi
```

Expected stdout (tab separated):

```text
stable_t2_values:
10
10
20
joined_rows=5
a	left2	right2
a	left2	right1
a	left1	right2
a	left1	right1
b	left3	right3
left_only:
c	left4
right_only:
d	right4
unsorted_join=rejected
```

Manual cardinality: a = 2×2 = 4; b = 1×1 = 1; c and d = zero matching pairs; total = 5. This is an intentionally many-to-many example, not a recommended dimension table. The sorted files share the same tab delimiter and C locale; stable sort preserves order of same-key rows before joining. The exact same-key pair enumeration is an observed result of this GNU join build, not a universal SQL ordering guarantee. The rejected unsorted run may have emitted partial output; never treat its candidate as valid. For a real left enrichment, validate uniqueness of right IDs and prove each required key matches exactly one row before comparing input and output counts.

## 5. Build a bounded, verified aggregation pipeline

### B06 — Install the supplied local helpers (no packages)

The byte gate is deliberately small and independent of AWK field parsing. It uses Python only for exact framing. The learner should understand its input/return contract; Python syntax mastery is not tested. The AWK program uses canonical grammar and checks numeric bounds before conversion. `exit` in an AWK action still allows `END` to run; the `bad` flag prevents output. Arrays store O(K) group counters and sums; input reads are O(N), sorting the K+1 output rows is typically O(K log K), with bounded K. A full-file byte gate intentionally materializes no more than 4097 bytes; this is not a general constant-memory ingestion design.

```bash
cat > work/bytes.py <<'PY'
import sys
from pathlib import Path
p = Path(sys.argv[1])
if p.is_symlink() or not p.is_file():
    sys.exit(2)
with p.open('rb') as f:
    data = f.read(4097)
if not (1 <= len(data) <= 4096 and data.endswith(b'\n')):
    sys.exit(2)
if not all(b == 10 or 32 <= b <= 126 for b in data):
    sys.exit(2)
if not 1 <= data.count(b'\n') <= 100:
    sys.exit(2)
PY
cat > work/group.awk <<'AWK'
BEGIN { OFS="\t" }
function reject() { bad=1; exit 2 }
{
    if ($0 !~ /^[a-z] (0|[1-9][0-9]*)$/ || NF != 2) reject()
    if (length($2)>7 || ($2+0)>1000000) reject()
    key=$1
    if (!(key in count) && ++groups>8) reject()
    value=$2+0
    count[key]++; sum[key]+=value; n++; total+=value
}
END {
    if (bad || n==0) exit 2
    for (key in count)
        printf "%s\t%d\t%d\t%.2f\n", key,count[key],sum[key],sum[key]/count[key]
    printf "TOTAL\t%d\t%d\t%.2f\n",n,total,total/n
}
AWK
cat > work/publish.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
umask 077
src=$1; golden=$2; dst=$3
# Paths are fixed by this lab's caller, in a private workspace.
[[ -f $src && ! -L $src && -f $golden && ! -L $golden ]] || exit 10
[[ ! -e $dst && ! -L $dst ]] || exit 11
before=$(sha256sum -- "$src") || exit 12
stage=$(mktemp -d work/stage.XXXXXXXX) || exit 12
trap 'rm -f -- "$stage/report.tsv"; rmdir -- "$stage"' EXIT
if ! python3 work/bytes.py "$src"; then
    printf 'byte_gate=reject\n' >&2; exit 13
fi
if awk -f work/group.awk "$src" | sort -t $'\t' -k1,1 > "$stage/report.tsv"; then
    stages=("${PIPESTATUS[@]}")
else
    stages=("${PIPESTATUS[@]}")
fi
printf 'stages=%s,%s\n' "${stages[0]}" "${stages[1]}"
[[ ${stages[0]} == 0 && ${stages[1]} == 0 ]] || exit 14
cmp -s -- "$golden" "$stage/report.tsv" || exit 15
after=$(sha256sum -- "$src") || exit 12
[[ $before == "$after" ]] || exit 16
ln -T -- "$stage/report.tsv" "$dst" || exit 17
printf 'publication=pass\n'
SH
printf 'helpers=ready\n'
```

Expected stdout:

```text
helpers=ready
```

Run through Bash explicitly, not by sourcing the publisher (the EXIT trap is scoped to the child shell). The hard link publishes a new name in the same filesystem without overwriting an existing target. This is not a replacement transaction, durability guarantee or hostile-path solution. The trap cleans the known candidate and stage directory on ordinary shell exit, not SIGKILL or a machine crash. The private directory and single-writer assumption are essential; neither `is_file` nor hash recheck removes TOCTOU. `PIPESTATUS` is captured as the first command in both conditional branches, because another command changes it. All expected codes below are this script's policy, not AWK or Bash universal error codes. [S6–S8]

| Script exit code | Meaning | Recovery |
|---|---|---|
| 10 | Missing or disallowed input/oracle | Inspect authorized paths. |
| 11 | Existing destination | Preserve old file; choose a new name. |
| 12 | Hash/stage operation failed | Inspect permissions and free space. |
| 13 | Byte/framing gate failed | Correct fixture or contract through deliberate redesign. |
| 14 | AWK or sort failure | Inspect per-stage vector; do not use partial data. |
| 15 | Golden comparison failed or comparison error | Recompute independent expected rows; inspect candidate in a disposable diagnostic run. |
| 16 | Input hash changed | Stop; restore immutable baseline or acquire a new snapshot. |
| 17 | Publication failed | Inspect local filesystem/link conditions. |

A valid checksum is byte identity relative to a baseline, not correctness; the manually authored oracle supplies semantic evidence. Never generate the oracle by copying the result under test. A complete application-level contract should check exact count and sum invariants as well as equality to an independent reference. No unrestricted `eval`, no user-supplied AWK program, no production inputs.

### B07 — Run positive cases and verify deterministic outputs

```bash
timeout 10s bash work/publish.sh input/group.txt expected/group.tsv output/group.tsv
cat output/group.tsv
timeout 10s bash work/publish.sh input/zero.txt expected/zero.tsv output/zero.tsv
cat output/zero.tsv
timeout 10s bash work/publish.sh input/group.txt expected/group.tsv output/repeat.tsv
cmp -- output/group.tsv output/repeat.tsv
printf 'repeat=byte-identical\n'
```

Expected stdout (report columns separated by tabs):

```text
stages=0,0
publication=pass
TOTAL	3	35	11.67
a	2	30	15.00
b	1	5	5.00
stages=0,0
publication=pass
TOTAL	4	35	8.75
a	3	30	10.00
b	1	5	5.00
stages=0,0
publication=pass
repeat=byte-identical
```

`timeout` is a wall-clock safeguard, not memory isolation. A timeout is not a success or an assurance that abrupt termination cleaned all resources. Reuse of the same destination is intentionally refused; byte-identical output under a new name establishes determinism for this input, not exactly-once execution or universal reproducibility.

### B08 — Create negative cases and immutable fixture inventory

```bash
mkdir input/bad
printf 'a 10\nb nope\n' > input/bad/number
printf 'a 12ms\n' > input/bad/suffix
printf 'a -1\n' > input/bad/negative
printf 'a 01\n' > input/bad/leadingzero
printf 'a 1e2\n' > input/bad/exponent
printf 'a 1.5\n' > input/bad/decimal
printf 'a 1000001\n' > input/bad/range
printf 'a 1 2\n' > input/bad/extra
printf 'a  1\n' > input/bad/spacing
printf 'a 1\n\n' > input/bad/blank
printf 'a\t1\n' > input/bad/tab
printf 'a 1\r\n' > input/bad/crlf
printf 'a 1' > input/bad/nolf
printf 'a 1\0\n' > input/bad/nul
: > input/bad/empty
printf 'a 1\nb 1\nc 1\nd 1\ne 1\nf 1\ng 1\nh 1\ni 1\n' > input/bad/groups
awk 'BEGIN{for(i=1;i<=101;i++) print "a 1"}' > input/bad/records
awk 'BEGIN{for(i=1;i<=4097;i++) printf "x"; print ""}' > input/bad/bytes
find input -type f -print0 | sort -z | xargs -0 -r sha256sum -- > work/input.sha256
sha256sum --check --strict work/input.sha256 > work/baseline.check
sha256sum -- output/group.tsv > work/prior.sha256
printf 'fixtures=%s\n' "$(wc -l < work/input.sha256)"
```

Expected stdout:

```text
fixtures=24
```

Six valid input files plus 18 negative fixtures. The inventory is captured before the failure tests; B07 already checked source hashes around publication. `find -print0` and NUL-safe sorting and batching avoid splitting names on whitespace. The ledger's line count is appropriate for these controlled simple filenames. It is not a general filename parser or authenticated inventory. The lab's expected files are independent manually authored fixtures, not output generated by the implementation.

### B09 — Reject bad inputs, mismatches and collisions

```bash
for name in number suffix negative leadingzero exponent decimal range extra spacing blank groups; do
    if timeout 10s bash work/publish.sh "input/bad/$name" expected/group.tsv "output/bad-$name" > "work/$name.log" 2>&1; then
        exit 1
    else
        rc=$?; [[ $rc == 14 ]]
    fi
    [[ ! -e output/bad-$name && ! -L output/bad-$name ]]
done
for name in tab crlf nolf nul empty records bytes; do
    if timeout 10s bash work/publish.sh "input/bad/$name" expected/group.tsv "output/bad-$name" > "work/$name.log" 2>&1; then
        exit 1
    else
        rc=$?; [[ $rc == 13 ]]
    fi
    [[ ! -e output/bad-$name && ! -L output/bad-$name ]]
done
if timeout 10s bash work/publish.sh input/group.txt expected/zero.tsv output/wrong > work/wrong.log 2>&1; then
    exit 1
else
    [[ $? == 15 ]]
fi
[[ ! -e output/wrong ]]
if timeout 10s bash work/publish.sh input/zero.txt expected/zero.tsv output/group.tsv > work/collision.log 2>&1; then
    exit 1
else
    [[ $? == 11 ]]
fi
if timeout 10s bash work/publish.sh input/missing.txt expected/group.tsv output/missing > work/missing.log 2>&1; then
    exit 1
else
    [[ $? == 10 ]]
fi
[[ ! -e output/missing ]]
sha256sum --check --strict work/prior.sha256 >/dev/null
sha256sum --check --strict work/input.sha256 >/dev/null
[[ -z $(find work -maxdepth 1 -type d -name 'stage.*' -print) ]]
printf 'grammar_rejects=11 byte_rejects=7 wrong_oracle=1 collision=1 missing=1\n'
printf 'previous_report=unchanged inputs=unchanged staging=clean\n'
```

Expected stdout:

```text
grammar_rejects=11 byte_rejects=7 wrong_oracle=1 collision=1 missing=1
previous_report=unchanged inputs=unchanged staging=clean
```

Review `work/number.log`: `stages=2,0` in the tested environment. The sort may exit zero even though AWK failed; both stages are checked. Review `work/wrong.log`: `stages=0,0` but the script refuses publication. Do not mistake a checksum comparison for verifying actual sums. Rejecting entire files is the lab policy; silently dropping invalid rows would change the population. A production quarantine approach would require counts and explicit rejected-record semantics.

## 6. Independent practical exercise — solve first, then compare

Do not open the independent golden file or reuse the guided AWK code until you have independently derived a report and written a solution in your own private `work/learner.awk`. The setup includes a fixed independent corpus for the reference verifier; in your own submission choose a second fresh fixture as well. The supplied program is available only after you attempt the exercise. The independent input is:

```text
a 12
c 0
a 8
c 4
b 6
```

Tasks: (1) calculate all per-group and global counts, sums and means by hand; (2) write a strict AWK program with the declared caps and explain why zero remains valid; (3) choose a locale, sort order, exact duplicate policy and join cardinality policy; (4) stage output, capture statuses, compare to your hand oracle; (5) add one malformed number and one ninth distinct group and show they cannot publish; (6) independently modify `fields.txt` in a new fixture with a nonadjacent duplicate and conflicting ID; predict counts of adjacent, global and key-only uniqueness before running; (7) build two new join files with both duplicate and unmatched keys, predict `sum(m_k*n_k)` before execution; (8) demonstrate repeat equality and previous-report checksum preservation. Do not modify the fixture ledger's originals. Submit your solution and actual evidence, not a transcript copied from this guide.

### B10 — Reference check after independent work

```bash
timeout 10s bash work/publish.sh input/independent.txt expected/independent.tsv output/independent.tsv
cat output/independent.tsv
sha256sum --check --strict work/input.sha256 >/dev/null
printf 'independent_reference=pass\n'
```

Expected stdout:

```text
stages=0,0
publication=pass
TOTAL	5	30	6.00
a	2	20	10.00
b	1	6	6.00
c	2	4	2.00
independent_reference=pass
```

Answer key: a 12+8=20, count 2, mean 10; b 6, count 1, mean 6; c 0+4=4, count 2, mean 2. Total 30, count 5, mean 6. The arithmetic mean of the three group means happens also to be 6 here; this coincidence does not validate the unweighted method. For a second corpus, use group sizes 1 and 3 with distinct means; predict the correct weighted result. A reference pass is not learner mastery. The learner must show their own code, fresh corpus, manual predictions and failure evidence.

## 7. Troubleshooting, recovery and engineering application

| Symptom | Diagnosis | Safe action |
|---|---|---|
| `nope` becomes 0 | Implicit coercion without grammar validation | Validate full number before adding; reject record/file by contract. |
| Mean of means differs | Unequal group counts or rounded intermediate means | Sum original values and divide by original counts. |
| Group order changes | Associative-array traversal or locale-dependent sorting | Explicit C locale and deterministic sort; never rely on array traversal. |
| `uniq` misses duplicate | Rows not adjacent | Choose global record equality or a first-seen map; record the order trade-off. |
| Key-only unique drops payload | Comparison key not whole-record identity | Preserve conflicting rows and review domain policy. |
| Join count unexpectedly grows | Repeated key on both sides | Inventory multiplicities; predict pairs; validate dimension uniqueness. |
| Inner join silently loses rows | Missing match | Compare unmatched keys and reconcile expected population. |
| AWK errors, sort succeeds | Failure upstream of last stage | Inspect immediate per-stage vector and refuse publish. |
| Both stages succeed, wrong values | Semantic error | Compare independent golden; examine count/sum invariants. |
| Existing destination | Intentional collision | Keep original; choose new destination. |
| Unexpected temporary files after interruption | Trap did not complete or process killed | Confirm no process is active; inspect only the specific lab-owned candidate path; remove only known disposable artifacts. Never run broad cleanup. |

Engineering application: inference latency grouping by model or request class, ETL transaction counts in integer minor units, dataset label distribution and event-rate summaries. Request IDs, timestamps, null policy, units and business duplicate semantics must be defined by the actual schema. This lab intentionally uses a simpler synthetic grammar. Structured CSV requires a real parser; JSONL and timestamps reuse lessons 26–34. Distributed joins, large-data benchmarking and production exactly-once guarantees belong later. Group maps scale with unique keys; sorting full records may spill to disk (lesson 38); a tiny successful lab is not evidence of production throughput. Prefer bounded local tests to unnecessary cloud compute.

## 8. Evidence record and acceptance assessment

Fill this record with actual observations. Do not insert predicted stdout into an actual-output column or fabricate timestamps, exit codes, versions or hashes.

| Evidence item | Learner entry |
|---|---|
| Lab identifier and execution date | Pending |
| Authorized private workspace and environment | Pending |
| Bash, AWK, GNU tools, Python versions; locale | Pending |
| Input manifest, bytes, records and baseline hashes | Pending |
| Manual counts, sums, means and weighted derivation | Pending |
| Commands/programs used and rationale | Pending |
| Guided expected vs observed stdout/stderr/status | Pending |
| Exact duplicate vs key-conflict decision | Pending |
| Join multiplicity prediction, actual rows, unmatched keys | Pending |
| Pipeline status vector and malformed-data rejection ledger | Pending |
| Oracle comparison and output hash | Pending |
| Previous-output preservation, staging cleanup | Pending |
| Fresh independent corpus and handwritten solution | Pending |
| Limitations, remediation and retest evidence | Pending |

| Assessment | Points | Evidence required |
|---|---:|---|
| Admission and fixture contract | 10 | Explain limits and zero policy; versions and authorization. |
| Manual totals and global weighted mean | 15 | Correct calculations before execution. |
| AWK grammar and aggregation | 20 | Own code validates before conversion, prevents partial END output. |
| Deterministic sort and duplicate policy | 15 | Exact vs key equality, nonadjacent duplicate, stable order. |
| Join cardinality and unmatched keys | 15 | Predict multiplicities; reconcile actual pairs. |
| Failure tests and safe publication | 15 | Invalid number, resource cap, mismatch, collision; stage statuses and unchanged hashes. |
| Fresh independent solution and explanation | 10 | Unseen fixture and reproducible evidence; no copying. |
| **Total** | **100** | Suggested pass: at least 85 plus all mandatory safety/correctness gates. |

Mandatory gates (no compensation by score): correct group and global totals, no silent invalid-row acceptance, explicit duplicate policy, correct join multiplicity, all required fault cases detected, original hashes unchanged, no overwritten old output, learner-authored independent solution. Native missing tool => live mastery pending, even if theory passes. If failed, remediate the relevant prerequisite, create a new bounded fixture and repeat. Record the actual outcome; do not claim learner mastery from author tests.

Recall without looking at the solution: Why does `awk 'END{...}'` risk emitting on an earlier `exit`? What is the maximum total here? Why does `sort -u -k1,1` differ from `sort | uniq`? Why can a join grow even with correct syntax? What does the `PIPESTATUS` array contain and why must it be captured immediately? Why does identical output under a new filename not establish crash durability? Explain each answer in your own words.

## 9. Technical references and verification limits

Source register (retrieved search excerpts, authoritative manuals and locally checked behavior; no claim of full text review where inaccessible). References checked on 2026-12-06. GNU online Coreutils manual version may differ from installed 9.7; gawk documentation is not proof that every extension works in mawk. Only common AWK syntax was used. The source summaries are paraphrases.

| ID | Reference | Verified scope |
|---|---|---|
| S1 | [GNU AWK User's Guide — expressions](https://ftp.gnu.org/old-gnu/Manuals/gawk-3.0.3/html_chapter/gawk_8.html), [arrays](https://ftp.gnu.org/old-gnu/Manuals/gawk-3.0.3/html_chapter/gawk_12.html) | Numeric/string treatment and associative arrays; behavior checked with mawk. Historical manuals. |
| S2 | [GNU sort invocation](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | Key-scoped comparisons, stable sorting and uniqueness distinctions; search excerpt and actual local execution. |
| S3 | [GNU uniq invocation — historical manual](https://ftp.gnu.org/old-gnu/Manuals/coreutils-4.5.4/html_node/coreutils_29.html) | Adjacent duplicate semantics; current native test. |
| S4 | [GNU join invocation — historical manual](https://ftp.gnu.org/old-gnu/Manuals/coreutils-4.5.4/html_node/coreutils_42.html) | Compatible ordered inputs; current native pair and unmatched tests. |
| S5 | [GNU AWK array sorting](https://www.gnu.org/software/gawk/manual/html_node/Array-Sorting.html) | Implementation-specific ordering features; lab uses external sort instead. |
| S6 | [Bash Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Default and pipefail return status. |
| S7 | [Bash Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | Immediate `PIPESTATUS` capture. |
| S8 | [Bash Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) | Conditional contexts and errexit caveats. |

Five direct retrieval attempts (current GNU uniq, join, ln, GNU AWK Conversion, POSIX awk) returned inaccessible results; the corresponding claims are bounded to alternative excerpts and locally executed behavior. `ln -T` collision behavior here means a new hard link, not rename; no claim of a full portability audit. Verify the actual installed tool documentation if using a different environment. No PDF analysis was needed.

## 10. Author execution evidence and correction/re-review

Reference environment: Debian GNU/Linux 13, Linux 6.18.64, Bash 5.2.37, mawk 1.3.4 (20250131), GNU Coreutils 9.7, CPython 3.13.5. Tests ran as `nobody` in a freshly created private directory under `/tmp`, with a clean environment and C locale, sequentially in a single Bash process with a 45-second suite limit. Each publisher run used a 10-second timeout. These are local author tests, not learner results. No network, real records, root commands within the lab, package installation or paid compute. The test harness created the temporary directory and switched to the ordinary user outside the learner commands.

| Check | Actual result |
|---|---|
| Extracted Bash code block syntax (`bash -n`) | 10/10 passed |
| Sequential B01–B10 exact expected stdout | 10/10 passed; suite status 0, no unexpected stderr |
| Guided positive publications | Group, zero and repeat: success, stage vector 0,0; repeat byte-identical |
| Independent reference publication | Count 5, sum 30, mean 6.00; golden comparison passed |
| Hand-authored report comparisons | 4/4 (guided, zero, repeat and independent) |
| Whole-file dedup, stable-order and join comparisons | 5/5 independently specified byte comparisons (adjacent, global, first, stable, join) |
| Invalid grammar/range/group-count cases | 11/11 rejected with code 14 |
| Invalid framing/size/count cases | 7/7 rejected with code 13 |
| Wrong oracle, existing output, missing source | 3/3 rejected with codes 15, 11, 10 respectively |
| Invalid number pipeline | AWK 2, sort 0; rejected |
| Valid pipeline with incorrect oracle | AWK 0, sort 0; rejected |
| Unsorted join | Rejected by GNU join --check-order; partial candidate excluded |
| Original inputs / old output checksums | 24/24 fixture entries and prior report verified after negative and supplemental tests |
| Ordinary-exit staging cleanup | No `stage.*` directories after suite |

Additional author-only fault and boundary tests (performed on separate synthetic fixtures under `work/extra`, not required setup files):

| Test | Independent expectation | Actual |
|---|---|---|
| 100 records each 1,000,000 | Count 100, sum 100,000,000, mean 1,000,000.00 | Accepted; exact golden |
| Exactly 8 distinct groups, each value 1 | Eight group rows and total 8/8 = 1.00 | Accepted; exact golden |
| Fresh corpus `a 10`, `b 4`, `a 10`, `a 10` | Repeated exact measurement rows retained; a count 3 sum 30; b count 1 sum 4; total 4/34/8.50 (unweighted means would give 7) | Accepted; exact golden |
| Source symbolic link | Code 10, no output | Passed |
| Existing directory destination | Code 11 | Passed |
| Destination symlink | Code 11 | Passed |
| Dangling destination symlink | Code 11 | Passed |
| Injected sort program consumes input, writes partial row, exits 23 | Stage vector 0,23, code 14, no output | Passed |

Eight supplemental checks passed; source and previous-output hashes were rechecked. The injected program was confined to a private test-only PATH, not installed or substituted for normal GNU sort in the guided lab. A failing upstream and a failing downstream are both covered, but the lab has not simulated actual disk exhaustion or hostile concurrent modifications. Additional valid fixtures do not establish an exhaustive grammar proof.

**Correction and re-review:** the draft's expected-output text was normalized to remove accidental leading spaces before execution; the exact expected lines remained manually authored. All extracted commands passed syntax and exact execution comparison on the resulting draft. Review also clarified the hard-link publication description and the distinction between independent reference testing and learner work. The author verified all 22 previously generated Markdown files against their pre-generation SHA-256 snapshots. The available three module trees match; no earlier file was edited. Full original-revision identity, broad portability and source-conformance coverage remain unresolved.

## 11. Mandatory quality review register (76 original criteria)

Each criterion from the original prompt is dispositioned for this **single lab**, not a claim of passing all module requirements. Addressed = instructional coverage reviewed; bounded pass = specific local evidence; conditional = unresolved verification; outside scope = intentionally owned by another file.

| # | Review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Addressed | Only scheduled Lab 03; no other lesson edited. |
| 2 | Curriculum alignment | Addressed | Roadmap §6 lab purpose and exact totals; §1. |
| 3 | Project tree coverage | Bounded pass | 59-file normalized tree matched in three available references; unavailable exact revision. |
| 4 | Topic completeness | Addressed | All required Lab 03 tasks in §§2–6. |
| 5 | Technical accuracy | Bounded pass | Native mawk/GNU execution and arithmetic; no exhaustive conformance. |
| 6 | Source verification | Conditional | Eight register entries; five direct retrieval failures; §9. |
| 7 | Learning sequence | Addressed | Admission → prediction → guided → faults → independent → review. |
| 8 | Beginner accessibility | Addressed | Explicit prerequisites, examples, supplied byte helper. |
| 9 | Technical depth | Addressed | Coercion, memory state, key equality, multiplicity, stage failures. |
| 10 | Text and binary data accuracy | Bounded pass | ASCII/LF framing and NUL rejection in B06/B09. |
| 11 | Character encoding accuracy | Bounded pass | ASCII contract; no general Unicode decoding claim. |
| 12 | Data-volume calculation accuracy | Bounded pass | 14-byte guided fixture; count and maximum sum derivations. |
| 13 | Large-file inspection | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 14 | Grep accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 15 | Regular expression accuracy | Bounded pass | AWK whole-record ERE and invalid variants. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted variables, literal AWK scripts, Bash tab delimiter. |
| 17 | Ripgrep accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 18 | Field-extraction accuracy | Bounded pass | B03 cut and AWK field inspection. |
| 19 | Dataset combination accuracy | Bounded pass | B05 2×2 join, unmatched rows and unsorted rejection. |
| 20 | Sorting accuracy | Bounded pass | B04/B05 key sorting and stable ties; exact file checks. |
| 21 | Locale-dependent behavior | Bounded pass | Explicit C locale throughout; other locales not tested. |
| 22 | Deduplication accuracy | Bounded pass | B04 adjacent/global/first/key distinction and conflict policy. |
| 23 | Character transformation | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 24 | Sed accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 25 | Safe file editing | Bounded pass | No in-place editing; private staging and no-overwrite link. |
| 26 | AWK processing accuracy | Bounded pass | B03/B06 AWK fields, associative arrays, END rejection. |
| 27 | AWK transformation accuracy | Bounded pass | B06 deterministic TSV output; independent byte comparison. |
| 28 | Aggregation accuracy | Bounded pass | Guided/zero/fresh totals and exact limit tests. |
| 29 | Bulk-processing accuracy | Bounded pass | B08 NUL-safe ledger batching only. |
| 30 | Filename-handling safety | Bounded pass | Quoted paths, NUL-safe manifest, fixed trusted names. |
| 31 | Stream splitting and formatting | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 32 | Binary inspection accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 33 | Encoding-conversion accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 34 | Base64 accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 35 | Line-ending normalization | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 36 | CSV and TSV accuracy | Bounded pass | Restricted TSV; general quoted CSV intentionally excluded. |
| 37 | Structured CSV parsing | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 38 | JSON format accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 39 | Jq processing accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 40 | JSONL processing accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 41 | YAML processing accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 42 | Yq implementation compatibility | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 43 | Compressed-stream processing | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 44 | Log-processing accuracy | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 45 | Data-validation accuracy | Bounded pass | 18 rejected inputs; strict record and group caps. |
| 46 | Data-transformation correctness | Bounded pass | Independent exact golden report and record checks. |
| 47 | Streaming and memory behavior | Addressed | O(K) group state, bounded read helper, sorting trade-offs. |
| 48 | Pipeline failure handling | Bounded pass | Immediate PIPESTATUS, failed AWK and injected sort, wrong oracle. |
| 49 | Safe output publication | Bounded pass | Private candidate and new-name hard link; no durability claim. |
| 50 | Idempotency and reproducibility | Bounded pass | Repeated bytes identical; collision rejected; no exactly-once claim. |
| 51 | Large-data processing | Addressed | Resource caps and link to lesson 38; no benchmark claim. |
| 52 | Data provenance accuracy | Bounded pass | Input ledger, tool versions and learner evidence template. |
| 53 | Data-integrity verification | Bounded pass | 24 baseline hashes, prior report hash, independent semantic checks. |
| 54 | ETL project accuracy | Outside scope | ETL application connection only; dedicated project later. |
| 55 | ML dataset profiling | Outside scope | ML label distribution application only; dedicated project later. |
| 56 | AI inference log-analysis project | Outside scope | Inference grouping application only; dedicated project later. |
| 57 | Command and pipeline verification | Bounded pass | Ten syntax and live blocks; local version only. |
| 58 | Platform compatibility | Conditional | GNU/Linux Bash and mawk; other implementations not tested. |
| 59 | Troubleshooting methodology | Addressed | §7 diagnostic/recovery matrix. |
| 60 | Evidence integrity | Addressed | Predicted vs actual explicitly separated; §10 author evidence. |
| 61 | Practical applicability | Addressed | Guided and independently modified workflow. |
| 62 | Practical safety and accessibility | Bounded pass | Ordinary user, synthetic-only, bounded local execution; no hostile path defense. |
| 63 | Data protection | Bounded pass | Hash checks, collision and symlink rejection, cleanup. |
| 64 | Security and privacy | Addressed | No sensitive data, no sudo; trusted workspace and limits. |
| 65 | Redaction correctness | Outside scope | Dedicated earlier/later topic; not re-taught or claimed validated in Lab 03. |
| 66 | Resource and cost awareness | Addressed | 4096-byte/100-row/8-group limits and timeouts; not hard isolation. |
| 67 | Laboratory coverage | Addressed | Lab 03 guided/independent tasks, oracle, rubric; learner pending. |
| 68 | Practical project coverage | Outside scope | No project files generated in this turn. |
| 69 | Supporting document coverage | Outside scope | Supporting documents reserved for scheduled files. |
| 70 | Prerequisite management | Addressed | §1 prerequisites, downstream links; absent earlier bodies disclosed. |
| 71 | Scope management | Addressed | Narrow TSV/integer grammar; no repeated theory modules. |
| 72 | Learning outcomes | Addressed | Measurable outcomes in §1. |
| 73 | Assessment coverage | Addressed | Independent practical tasks, recall, 100-point rubric; learner pending. |
| 74 | Industry relevance | Addressed | ETL, ML profiling, inference metrics applications and limitations. |
| 75 | Structural consistency | Bounded pass | Exact name and path; matching normalized available trees. |
| 76 | Objective fulfillment | Conditional | Author candidate meets bounded lab tests; unresolved freeze gates and learner mastery. |

## 12. Finalization and freeze decision

**Reviewed candidate — unconditional freeze withheld.** All locally runnable guided blocks and bounded acceptance checks passed; this does not certify the entire module, exact original upstream revision, cross-platform behavior, exhaustive AWK numeric and regex conformance, complete resource isolation, concurrent-writer safety, crash durability or real disk exhaustion. Five source retrieval failures were documented; not all technical claims have two independently retrieved authoritative sources. Learner execution, independently authored code and fresh-corpus acceptance remain pending. No unconditional completion or mastery declaration is justified. Retest against the missing exact upstream revision and admitted target systems before freeze, and address any observed discrepancies.

Only this scheduled file was generated. The next scheduled file (43/59) is `Labs/04-safe-batch-processing-with-spaces-in-filenames.md`. Do not start it until requested.
