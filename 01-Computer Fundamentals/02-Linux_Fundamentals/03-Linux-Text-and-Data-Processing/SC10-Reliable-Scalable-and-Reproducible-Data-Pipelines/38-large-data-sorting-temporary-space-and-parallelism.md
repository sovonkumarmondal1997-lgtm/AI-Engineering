# 38 — Large-data sorting, temporary space and parallelism

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 38/59 · Version 1.0 · 2026-12-06 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, prerequisites and learning outcomes

Suppose an ML team needs a sorted index of training examples, or an operations engineer needs telemetry grouped by service and ordered by latency. A file may be larger than available RAM. Loading the entire file into memory can cause swapping, resource contention or process termination. External sorting uses memory and temporary storage together to produce ordered results. It is not free: temporary files consume storage capacity, disk I/O consumes time, and parallel workers may compete for CPU and memory.

The attached module roadmap §5, File 38, prescribes GNU `sort -S`, `-T`, `--parallel`, `-m`, resource admission, exact output verification and the 1,000-number demonstration. It explicitly does not claim that this small demonstration spills to disk. The present lesson expands that scope using authoritative documentation and controlled tests. The exact older `Computer_Fundamentals(2).md` named in the prompt is not supplied; the available curriculum tree, prompt and roadmap contain identical target subtrees (59 files). The prior lesson is File 37, not an invitation to redesign the module.

| Prerequisite | Entry diagnostic |
|---|---|
| Stage 0 memory hierarchy, OS memory, storage and filesystems | Explain RAM, filesystem cache, persistent storage, free blocks and inodes. |
| Stage 1 overview and Modules 01–02 | Create a private directory, check capacity and permissions, quote filenames and compute a checksum. |
| File 10, numeric and stable sorting; Files 08–11 | Distinguish numeric and lexical keys, stable order and uniqueness. |
| File 26 | Explain why physical lines are not necessarily CSV records. |
| Files 34–37 | Explain validation, retained state, pipefail, and staged atomic replacement. |

Revisit the corresponding upstream file if an entry diagnostic fails. No Python, SQL, distributed computing, cloud or GPU expertise is required. This is local command-line sorting, not a distributed shuffle, database index implementation or advanced performance-tuning course. File 39 owns full manifests and provenance; Module 05 owns deeper performance measurement. Lab 08 and the three module projects reuse the checked-output pattern.

**Outcomes:** explain external merge sorting; select and defend key and locale settings; calculate memory and disk estimates; safely choose scratch storage and worker counts; validate sortedness and record preservation separately; recognize spill, memory pressure, failure and misleading benchmarks; merge verified sorted inputs; produce an independently checked, repeatable output. Study theory → predict outputs → guided commands → measurement → independent mini-project → assessment. Suggested study time: 3–5 hours (estimate only).

## 2. Fundamental mechanisms

### 2.1 In-memory sorting versus external sorting

A sort establishes a comparison order and rearranges records. Unlike counting or filtering a record independently, a general sort needs knowledge of records that may arrive later. A pipe does not eliminate the need for storage. An in-memory algorithm retains records and ordering metadata in RAM. An external algorithm writes sorted subsets (runs) to scratch storage and merges them. GNU sort can use both approaches; it need not create disk runs for a small input [S1–S3].

Example: input `9, 3, 7, 1, 8, 2`; hypothetical memory holds three records at a time.

```text
Input stream:    9 3 7 | 1 8 2
                    |       |
RAM sort:        3 7 9   1 2 8
                    |       |
Scratch runs:      A       B
                     \     /
Merge (choose smaller available head)
                    1 2 3 7 8 9
                    |
              staged output
```

Trace the merge: compare 3 and 1 → emit 1; compare 3 and 2 → emit 2; compare 3 and 8 → emit 3; compare 7 and 8 → emit 7; compare 9 and 8 → emit 8; drain 9. Each run must already be sorted under exactly the same comparator. An implementation can merge more than two runs at once; it need not literally allocate three-record chunks or use this exact algorithm internally.

### 2.2 Complexity and storage traffic

For n records, comparison sorting often takes O(n log n) comparisons; variable-length keys and locale collation make each comparison's cost variable. A conceptual run size of m records yields ceil(n/m) initial runs. A merge with fan-in f uses roughly O(f) active input buffers/heads plus output buffering (not a prediction of total process RSS). A heap-based merge costs O(n log f) comparisons per full pass. Repeated merge passes can dominate I/O. GNU implementation details are version-dependent; do not infer a specific memory allocator or run count from this model alone.

```text
read input → sort runs → write scratch
                           ↓
                     merge run groups → scratch (if more passes needed)
                           ↓
                     final merge → candidate → validate → publish
```

A hypothetical 1,000,000 records × 120 bytes = 120,000,000 bytes = 120 MB ≈ 114.44 MiB. If an idealized 20 MB of *record payload* fits in one run, six initial runs result. With two-way merge, ceil(log2(6)) = 3 merge levels in a balanced model. A full read/write pass over 120 MB moves 240 MB of logical data. Initial run generation plus three full merge levels would move 4 × 240 = 960 MB of logical I/O, including the final output. This is a simplified upper-style full-pass illustration, not an observed GNU sort I/O count: singleton carry-forward, uneven runs, compression, caching and actual merge scheduling change traffic. `-S 20M` does not mean exactly 20 MB of payload; M denotes MiB and metadata/buffers matter.

### 2.3 Four separate resource constraints

| Resource | What can go wrong | Control or evidence |
|---|---|---|
| RAM | Allocation failure, swapping, OOM | Bounded input and line length, explicit `-S`, worker count, actual RSS; authorized hard limits where available |
| CPU | Slow jobs, contention, throttling | One worker baseline; compare two only if authorized; record effective quota |
| Scratch blocks and inodes | ENOSPC, quota or inode exhaustion | `df -B1`, `df -i`, private `-T` directory, conservative admission |
| Output storage | Partial output, overwrite, insufficient free space | Separate candidate, preserve old output, verify status and bytes before rename |

RSS is resident memory, not total virtual address space, nor total system page cache usage. Scratch logical file size and physical disk allocation can differ. A tmpfs scratch directory consumes memory-backed resources; it is not a free disk expansion. Available bytes are an observation, not a reservation: other jobs, quotas and container policies may change them. [S4–S7]

## 3. GNU sort controls and command selection

General syntax: `sort [OPTIONS] [FILE ...]`. With stdin use no operand or `-`. Output normally goes to stdout; redirect to a **new** candidate, not the input. The shell opens redirected output before sort reads input. `sort -o` has specific implementation semantics, but using it to replace source data is not the course policy.

| Option | Meaning in GNU sort | Important limitation |
|---|---|---|
| `-S 1M` | Initial main sort-buffer size setting; 1 MiB | Not a hard RSS cap; a large record may cause growth. |
| `-T DIR` | Place temporary runs in designated directory | Directory must be writable and admitted; may create no runs. Multiple `-T` dirs do not guarantee even distribution. |
| `--parallel=1` or `--parallel=2` | Requested concurrent sort setting | Not a total process/thread/CPU quota; actual use depends on implementation/input. |
| `--batch-size=2` | Merge fan-in setting | Smaller fan-in can add passes; larger can use more descriptors and buffers. |
| `-m` | Merge presorted inputs | Does not independently verify them. |
| `-c`, `-C` | Check order (quiet with `-C`) | Sortedness does not establish membership, cardinality or schema. |
| `-t $'\t' -k2,2n` | Tab separator; numeric field 2 | Delimiter is not a quoting grammar; validate types before sorting. |
| `-k1,1` | Secondary field 1 key | Key boundary matters; `-k1` extends through the rest of the line. |
| `-s` | Preserve input order for equal specified keys | Stable is not unique; input order becomes a dependency. |
| `-u` | Emit one representative of equal keys | Can drop distinct records with equal numeric keys. Not appropriate for preservation here. |
| `--debug` | Show key-selection annotations | Debug stdout is not a canonical sorted dataset. |
| `--compress-program=PROG` | Optional temporary-run codec | Extra CPU, compatibility and executable-trust risks; documentation only, not required or executed here. |

GNU size suffix `K` = 1024, `M` = 1024², `G` = 1024³; specify explicitly. `-S` accepts other forms (including percentages) but avoid percentages on shared/container hosts because the reference memory basis may not be your allowed budget. GNU docs warn that parallel sorting increases memory usage; do not multiply by a universal factor. Use the installed manual and measure. `-m` and `-c` are portable concepts; do not assume GNU extensions in BusyBox, BSD/macOS or other implementations. See [S1–S3,S8].

GNU sort exit codes: 0 success (or sorted check); 1 disorder detected by check; 2 error. A timeout wrapper may return 124, 137 or another status; classify as failed job, not unsorted data. Never publish merely because a command printed some output. `sort -c -n` can accept a truncated but ordered file; `sort -c` must use the same comparator as the producer. LC_ALL=C gives deterministic ASCII byte collation for our synthetic identifiers, not the correct linguistic order for every dataset. GNU sort can supply a trailing LF for a final unterminated line, so byte-length invariance requires a contract with complete LF-terminated lines. [S1–S3,S9]

### 3.1 Choose the right operation

- Need only min/max/count/sum? Use an incremental operation (Files 17 and 35); do not sort unnecessarily.
- Need all records globally ordered? Sort with explicit validated keys.
- Already have ordered partitions? Verify each and merge; do not sort each again by habit.
- Need stable ties? Preserve source sequence or declare a deterministic secondary key. A primary numeric key alone normally permits GNU's last-resort whole-line ordering; `-s` suppresses that comparison.
- Need top-k? A bounded heap may be preferable in a later programming course. A `sort | head` preview can close the consumer early; it is not an independent full result check (File 36).
- Need multiline quoted CSV sorting? Use a format-aware parser (Files 26–27) and reserialize safely. `sort` is line-oriented, not a CSV parser. NUL-delimited filename lists require separate `-z` semantics (Files 18–19), not the present LF contract.

## 4. Resource planning and worked calculations

### 4.1 An explicit budget, not a universal multiplier

Assume an existing 1 GB input, an existing 1 GB published file and the same filesystem. Illustrative estimates: 1.5 GB peak temporary runs, 1 GB candidate, 0.5 GB safety margin. Additional free space required at admission = 1.5 + 1 + 0.5 = 3 GB. Existing files are already reflected in free space; don't double-count them when comparing *additional* demand to `df` availability. Total planned occupancy including both existing files and margin = 5 GB. If scratch and output are on different filesystems, one possible allocation is 2 GB on scratch (including the 0.5 GB margin) and 1 GB on output; choose and record an adequate margin for each filesystem; do not add unrelated device free-space numbers and treat that as a usable combined pool. Actual peak could exceed the illustrative scratch assumption; stop if budget cannot be established. Keep candidate beside destination for File 37's rename contract.

For the actual exercise, 100,000 rows × (6 ID bytes + 1 tab + 3 group bytes + 1 tab + 7 payload bytes + 1 LF) = 1,900,000 bytes ≈ 1.812 MiB. This is far below the roadmap's 10 MiB generated workload. A 100 MiB free-space admission floor is a conservative local choice, not a measured requirement or hard quota. The experiment uses at most two requested sort workers and a 1 MiB initial buffer. Its independent oracle is computed by generating group keys in ascending order and enumerating matching IDs mathematically, not by sorting with the same utility.

### 4.2 Benchmark design

Fix the input bytes, keys, locale, utility version, buffer setting, scratch filesystem, output contract and verification. Change only worker setting. Measure wall time and peak RSS for the sort process using GNU `/usr/bin/time`, not the shell's `time` keyword. `%e` is elapsed seconds, `%M` maximum RSS (Linux GNU time reports KiB); record the installed utility. For p workers, speedup = T1 / Tp, efficiency = speedup / p, only when comparable nonzero times are available. An illustrative 4 s versus 3 s yields 1.33× speedup and 66.67% two-worker efficiency. If T2 is worse, report slowdown, not a claimed speedup. One or two tiny repeated trials are not statistical benchmarks. OS caches, overlay filesystems, scheduler contention and timing granularity confound results. `nproc` can help identify available CPUs but may not describe every quota; obtain authorization rather than automatically choosing all cores. [S4,S10]

## 5. Private lab admission and setup

Use ordinary-user Bash in an authorized Linux VM or WSL guest-native filesystem. No sudo, packages, external data or cloud. Use a private parent directory with at least 100 MiB available and at least 100 free inodes, enough memory for a small local sort and permission to use at most two workers. Do not run in an attacker-writable directory or with concurrent writers. Stop on unexpected output or status. Execute the numbered blocks in order in the **same dedicated Bash session**, not a shared shell. All writes are to a newly created unique lab directory. On an unexpected failure preserve evidence and do not publish. Avoid repeating setup over existing data. The following blocks are bounded synthetic demonstrations; the harness ran them as a non-root user. `set -e` is a supplementary safeguard, not a substitute for explicit conditional checks (File 36).

### Block 1 — admission and fixtures

```bash
[ "$(id -u)" -ne 0 ] || { printf 'Non-root lab required\n' >&2; exit 1; }
set -euo pipefail
umask 077
export LC_ALL=C
lab=$(mktemp -d ./sort-lab.XXXXXX)
cd -- "$lab"
mkdir input output scratch evidence
for tool in sort awk seq cmp wc head tail df du sha256sum timeout mktemp mv stat find grep sed cut paste; do
    command -v "$tool" >/dev/null || exit 1
done
sort --version | sed -n '1p'
# Check actual free space, not merely filesystem total capacity.
avail=$(df -B1 --output=avail . | awk 'NR==2 {print $1}')
inodes=$(df --output=iavail . | awk 'NR==2 {print $1}')
[[ $avail =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]]
(( avail >= 104857600 && inodes >= 100 ))
printf 'admission=ok\n'
seq 1000 -1 1 > input/numbers.txt
seq 1 1000 > input/numbers.expected
printf 'b\t2\na\t2\nc\t1\n' > input/ties.tsv
printf '1\n3\n5\n' > input/odd.txt
printf '2\n4\n6\n' > input/even.txt
printf '4\n2\n6\n' > input/disordered.txt
printf '1\n2\n' > input/incomplete.txt
printf '1\n1\n2\n' > input/duplicates.txt
printf 'id,name\n1,"Doe, Jane"\n2,"line\nbreak"\n' > input/quoted.csv
printf 'id\tcents\nt003\t20\nt001\t10\nt002\t20\nt004\t0\n' > input/transactions.tsv
printf 'id\tcents\nt004\t0\nt001\t10\nt002\t20\nt003\t20\n' > input/transactions.expected
printf 'id\tcents\nt001\t-1\n' > input/bad-amount.tsv
printf 'id\tcents\nt001\t1\nt001\t2\n' > input/bad-id.tsv
printf 'id\tcents\nt001\t1' > input/no-lf.tsv
printf 'id\tcents\n' > input/header-only.tsv
printf 'id\tamount\nt001\t1\n' > input/bad-header.tsv
printf 'id\tcents\nt001\t1\textra\n' > input/bad-width.tsv
printf 'id\tcents\nt001\t1\n' > input/wrong-valid.tsv
: > input/empty.tsv
awk 'BEGIN {for(i=100000;i>=1;i--) printf "%06d\t%03d\tpayload\n",i,i%100}' > input/workload.tsv
awk 'BEGIN {for(g=0;g<100;g++) for(i=(g==0?100:g);i<=100000;i+=100) printf "%06d\t%03d\tpayload\n",i,g}' > input/workload.expected
sha256sum input/* > evidence/input.sha256
printf 'workload rows=%s bytes=%s\n' "$(wc -l < input/workload.tsv)" "$(wc -c < input/workload.tsv)"
```

Expected in the reference environment (version varies):

```text
sort (GNU coreutils) 9.7
admission=ok
workload rows=100000 bytes=1900000
```

If `df` reports unknown inode counts, this lab's admission intentionally stops; use an admitted local filesystem. Check local help for GNU `--no-copy`, `--parallel`, `-S` and `-T` before later blocks. No resource limit is inferred from the admission alone.

### Block 2 — the roadmap demonstration and an exact oracle

```bash
mkdir output/sorttmp
seq 1000 -1 1 | sort -n -S 1M -T output/sorttmp --parallel=1 > output/sorted.txt
sort -c -n output/sorted.txt
cmp output/sorted.txt input/numbers.expected
head -n 1 output/sorted.txt
tail -n 1 output/sorted.txt
wc -l < output/sorted.txt
```

Expected: `1`, `1000`, `1000` on separate lines. The roadmap command is retained with an added exact comparison and count. This does not establish disk spill. Sort reads from the pipe while the producer runs, but output cannot be assumed complete until the pipeline exits successfully.

### Block 3 — tie semantics and data-loss counterexample

```bash
sort -t $'\t' -k2,2n input/ties.tsv > output/default-ties.tsv
sort -s -t $'\t' -k2,2n input/ties.tsv > output/stable-ties.tsv
sort -t $'\t' -k2,2n -k1,1 input/ties.tsv > output/key-ties.tsv
printf 'default: '; cut -f1 output/default-ties.tsv | paste -sd ',' -
printf 'stable: '; cut -f1 output/stable-ties.tsv | paste -sd ',' -
cmp output/default-ties.tsv output/key-ties.tsv
sort -u -t $'\t' -k2,2n input/ties.tsv > output/unique-ties.tsv
printf 'unique rows=%s original rows=%s\n' "$(wc -l < output/unique-ties.tsv)" "$(wc -l < input/ties.tsv)"
```

Expected `default: c,a,b`, `stable: c,b,a`, `unique rows=2 original rows=3`. Note that `cut` and `paste` are reused from earlier topics; their input is simple TSV, not CSV. A stable ordering with different input partition order can differ. Key uniqueness is not row equality.

### Block 4 — verify then merge

```bash
sort -c -n input/odd.txt
sort -c -n input/even.txt
sort -m -n -T scratch -- input/odd.txt input/even.txt > output/merged.txt
seq 1 6 > output/merge.expected
cmp output/merged.txt output/merge.expected
if sort -c -n input/disordered.txt 2> evidence/disorder.err; then
    printf 'unexpected sorted input\n' >&2; exit 1
else
    rc=$?; [ "$rc" -eq 1 ]; printf 'disorder=%s\n' "$rc"
fi
sort -m -n input/odd.txt input/disordered.txt > output/bad-merge.txt
if sort -c -n output/bad-merge.txt 2> evidence/bad-merge.err; then
    printf 'unexpected sorted merge\n' >&2; exit 1
else
    rc=$?; [ "$rc" -eq 1 ]; printf 'unchecked merge disorder=%s\n' "$rc"
fi
```

Expected `disorder=1`, `unchecked merge disorder=1`. A merge can return success on unsorted input; validate every run under the same ordering first. Do not merge files with repeated headers; handle metadata once before merging body records.

### Block 5 — sortedness is insufficient

```bash
sort -c -n input/incomplete.txt
if cmp -s input/incomplete.txt output/merge.expected; then exit 1; else
    rc=$?; [ "$rc" -eq 1 ]; printf 'ordered but incomplete rejected\n'
fi
sort -c -n input/duplicates.txt
printf 'duplicates retained=%s\n' "$(wc -l < input/duplicates.txt)"
printf 'CSV physical lines=%s\n' "$(wc -l < input/quoted.csv)"
```

Expected `ordered but incomplete rejected`, `duplicates retained=3`, `CSV physical lines=4`. The CSV contains two data records and a header; the embedded newline adds a physical line. Do not sort it by raw line. Use parser-aware sorting in a later exercise. For arbitrary data, independently compare exact record multisets (including multiplicity) or an independently generated sorted oracle; count, sum and checksum of the entire raw file alone cannot establish equivalence after reordering.

## 6. Bounded external-sort experiment

Run only the 1.9 MB generated fixture. Before comparing two workers ensure explicit authorization and adequate RAM/CPU. The time program is optional; if absent, run the same `timeout sort` commands without time and mark performance evidence pending. The test machine has GNU time. A 10-second timeout with a 1-second kill grace bounds these small sort invocations, not overall system resources. Scratch disk quotas and process limits are separate. Two repetitions each are enough to practice recording evidence, not make broad claims.

### Block 6 — measurements, order and membership

```bash
[ -x /usr/bin/time ] || { printf 'GNU time unavailable; use correctness-only route\n' >&2; exit 1; }
for run in 1 2; do
    for workers in 1 2; do
        tag="r${run}-p${workers}"
        mkdir "scratch/$tag"
        /usr/bin/time -f 'elapsed_s=%e peak_rss_KiB=%M' -o "evidence/$tag.time" \
            timeout -k 1s 10s sort -S 1M -T "scratch/$tag" --parallel="$workers" \
            -t $'\t' -k2,2n -k1,1 -- input/workload.tsv > "output/$tag.tsv"
        sort -c -t $'\t' -k2,2n -k1,1 "output/$tag.tsv"
        cmp "output/$tag.tsv" input/workload.expected
        [ "$(wc -l < "output/$tag.tsv")" -eq 100000 ]
        leftovers=$(find "scratch/$tag" -mindepth 1 -maxdepth 1 -print -quit)
        [ -z "$leftovers" ]
        printf '%s verified\n' "$tag"
    done
done
cmp output/r1-p1.tsv output/r1-p2.tsv
cmp output/r2-p1.tsv output/r2-p2.tsv
```

Expected verification lines in order `r1-p1 verified`, `r1-p2 verified`, `r2-p1 verified`, `r2-p2 verified`. Timing values are machine-dependent; see actual authoring evidence in §10. Time wraps `timeout` and the sort child; reported maximum RSS is not sum of concurrent process RSS or filesystem cache. Scratch directory empty after successful completion does not prove it was never used. The authoring harness separately observed temporary-file creation events with inotifywait while running a bounded sort; it did not measure exact peak disk occupancy. Do not poll only after a run and infer no spill. `du -s -B1 scratch` can inspect current allocated blocks; `du -sb scratch` estimates apparent bytes; a live sample can miss the peak and directory sizes include metadata. `df -B1 scratch`, `df -i scratch` describe the filesystem, not per-job use.

If you cannot use two workers, skip that condition and record it as pending; compare one worker across identical input and buffer conditions. If you cannot use GNU time, run sort directly with identical args under timeout, check expected bytes and record no measured RSS or timing. No need to purchase compute.

### Block 7 — smaller buffer and controlled merge fan-in

```bash
mkdir scratch/fanin
sort -S 256K -T scratch/fanin --parallel=1 --batch-size=2 \
    -t $'\t' -k2,2n -k1,1 input/workload.tsv > output/fanin.tsv
sort -c -t $'\t' -k2,2n -k1,1 output/fanin.tsv
cmp output/fanin.tsv input/workload.expected
printf 'fan-in result verified\n'
```

Expected `fan-in result verified`. Actual merge pass count is not asserted. Lower buffers and fan-in may increase temporary I/O; they need not reduce total memory proportionally. To inspect key parsing use `sort --debug` on the three-row ties fixture only and discard diagnostic output, not a production result. Optional compression of temporary files has a CPU/storage trade-off and requires trusted codec compatibility; not needed here.

### Block 8 — controlled error and status classification

```bash
if sort -n input/does-not-exist.txt > output/missing.candidate 2> evidence/missing.err; then
    exit 1
else
    rc=$?; [ "$rc" -eq 2 ]; printf 'missing input status=%s\n' "$rc"
fi
if sort -n -S 1M -T scratch/does-not-exist --parallel=1 input/workload.tsv \
    > output/bad-scratch.candidate 2> evidence/scratch.err; then
    exit 1
else
    rc=$?; [ "$rc" -eq 2 ]; printf 'scratch error status=%s\n' "$rc"
fi
if (printf '2\n1\n'; exit 7) | sort -n > output/partial.candidate; then
    exit 1
else
    rc=$?; [ "$rc" -eq 7 ]; printf 'producer failure status=%s\n' "$rc"
fi
cmp output/partial.candidate input/incomplete.txt
printf 'ordered candidate still rejected\n'
```

Expected `missing input status=2`, `scratch error status=2`, `producer failure status=7`, `ordered candidate still rejected`. Scope of the scratch test: the workload contains TSV, `-n` orders by leading ID; it is used only to provoke scratch creation, not as a valid project result. A tiny input might succeed without ever consulting `-T`; the 1.9 MB bounded fixture is used to induce spill on the reference build. If the build behaves differently, mark this fault scenario pending, not a pass. Actual ENOSPC is deliberately not induced; never fill disk to test error handling. Inspect sanitized stderr and retain only synthetic failure evidence. No candidate from this block is published.

## 7. Integrated mini-project — bounded transaction sorting and publication

### 7.1 Contract and design

Goal: create an ordered simple TSV report of synthetic transactions, retaining all four data records including zero amount, with ties resolved by transaction ID. The header is exactly `id<TAB>cents`, data records contain exactly two fields, ID `t` plus three ASCII digits, unique IDs, integer cents 0–9999 with no leading zeros except zero; LF terminator mandatory, no blank rows, 1–1000 data records, at most 64 KiB input. These are lesson-specific rules, not a general CSV/TSV grammar. Fixed golden result is for the known input; a different legitimate input requires a new independently justified oracle. No partial output, no silent duplicate deletion. Single authorized writer and immutable fixtures. Reject directory, symlink and multiply linked destination. Atomic replacement only inside this private directory; no durability claim.

Input: t003 20, t001 10, t002 20, t004 0. Expected ordered IDs t004, t001, t002, t003. Count 4, total 0 + 10 + 20 + 20 = 50 cents. Header plus four rows = 5 LF characters. Under this contract an exact oracle proves expected bytes, order and multiplicity. In production, use scalable independent validation appropriate to the dataset, rather than storing a second full dataset blindly.

### Block 9 — implement the fixed-contract publisher

```bash
cat > sort-report.sh <<'BASH'
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
umask 077
# Authorized single-writer lab only; arguments are fixed synthetic basenames.
case ${1-} in
  transactions.tsv|bad-amount.tsv|bad-id.tsv|no-lf.tsv|header-only.tsv|bad-header.tsv|bad-width.tsv|wrong-valid.tsv|empty.tsv) ;;
  *) exit 10;;
esac
src="input/$1"
dst=output/published.tsv
[[ -f $src && ! -L $src ]] || exit 11
bytes=$(wc -c < "$src") || exit 11
(( bytes > 0 && bytes <= 65536 )) || exit 11
# cmp reads the final byte; empty or unterminated input must fail.
if ! tail -c 1 "$src" | cmp -s - <(printf '\n'); then exit 12; fi
if [[ -L $dst || ( -e $dst && ! -f $dst ) ]]; then exit 13; fi
if [[ -e $dst ]]; then
    links=$(stat -c %h "$dst") || exit 13
    [[ $links == 1 ]] || exit 13
fi
# Admission: both directories are on this authorized lab filesystem.
avail=$(df -B1 --output=avail output | awk 'NR==2 {print $1}') || exit 14
inodes=$(df --output=iavail output | awk 'NR==2 {print $1}') || exit 14
[[ $avail =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || exit 14
(( avail >= 104857600 && inodes >= 100 )) || exit 14
# Private candidates and private scratch; never overwrite input.
tmp=$(mktemp -d output/.sort-scratch.XXXXXX) || exit 15
candidate=''
cleanup() {
    if [[ -n $candidate ]]; then rm -f -- "$candidate" || :; fi
    rmdir -- "$tmp" 2>/dev/null || :  # Leave unexpected scratch remnants for review.
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
candidate=$(mktemp output/.sort-candidate.XXXXXX) || exit 15
# ASCII grammar rejects non-ASCII, control bytes, bad headers, extra fields,
# empty records, duplicate IDs and invalid amounts. Header not passed to sort.
if ! {
    printf 'id\tcents\n' &&
    awk -F '\t' '
      NR==1 {if($0!="id\tcents") bad=1; next}
      {n++; if(NF!=2 || $1 !~ /^t[0-9][0-9][0-9]$/ ||
          $2 !~ /^(0|[1-9][0-9]*)$/ || length($2)>4 || seen[$1]++ || n>1000) {bad=1; next}
       print}
      END {if(bad || n<1) exit 2}
    ' "$src" | timeout -k 1s 10s sort -S 1M -T "$tmp" --parallel=1 -t $'\t' -k2,2n -k1,1
} > "$candidate"; then exit 16; fi
# Full byte oracle, then separately verify body sortedness and row count.
if ! cmp -s "$candidate" input/transactions.expected; then exit 17; fi
if ! tail -n +2 "$candidate" | sort -c -t $'\t' -k2,2n -k1,1; then exit 17; fi
rows=$(wc -l < "$candidate") || exit 17
[[ $rows == 5 ]] || exit 17
if [[ -e $dst ]]; then
    if cmp -s "$candidate" "$dst"; then printf 'unchanged\n'; exit 0
    else rc=$?; [[ $rc == 1 ]] || exit 18; fi
fi
mv --no-copy -T -- "$candidate" "$dst" || exit 19
printf 'published\n'
BASH
bash -n sort-report.sh
bash sort-report.sh transactions.tsv
cmp output/published.tsv input/transactions.expected
printf 'project bytes=%s\n' "$(wc -c < output/published.tsv)"
```

Expected `published`, `project bytes=40`. The `awk` may emit earlier valid records before discovering an invalid later row. `pipefail` and explicit branch reject the entire candidate. `timeout` limits sort, not the entire process tree or disk consumption. The input is small and validated against the declared length and grammar. The candidate's mode is private under umask; no metadata preservation guarantee. `mv --no-copy -T` is GNU/version-specific and must be available. Source paths fixed by allowlist; no `eval`, untrusted shell interpolation or real logs. Do not use this script as a production multi-writer transaction engine. `printf` after rename could fail even though commit already occurred; inspect actual published state before retrying. Trap cannot handle SIGKILL or power loss. File 37 discusses these limits.

### Block 10 — prove rejection, prior output protection and idempotency

```bash
sha256sum output/published.tsv > evidence/published.sha256
inode=$(stat -c %i output/published.tsv)
bash sort-report.sh transactions.tsv
[ "$(stat -c %i output/published.tsv)" = "$inode" ]
for bad in bad-amount.tsv bad-id.tsv no-lf.tsv header-only.tsv bad-header.tsv bad-width.tsv wrong-valid.tsv empty.tsv; do
    if bash sort-report.sh "$bad" > evidence/rejected.out 2> evidence/rejected.err; then
        printf 'unexpected acceptance: %s\n' "$bad" >&2; exit 1
    else
        rc=$?
        case $bad in
            no-lf.tsv) [ "$rc" -eq 12 ];;
            empty.tsv) [ "$rc" -eq 11 ];;
            wrong-valid.tsv) [ "$rc" -eq 17 ];;
            *) [ "$rc" -eq 16 ];;
        esac
        sha256sum -c --status evidence/published.sha256
        [ "$(stat -c %i output/published.tsv)" = "$inode" ]
        printf '%s rejected=%s\n' "$bad" "$rc"
    fi
done
leftovers=$(find output -maxdepth 1 \( -name '.sort-candidate.*' -o -name '.sort-scratch.*' \) -print -quit)
[ -z "$leftovers" ]
sha256sum -c --status evidence/input.sha256
printf 'all input and prior output hashes preserved\n'
```

Expected `unchanged`; eight rejection lines with codes 16,16,12,16,16,16,17,11; final preservation message. Hash proves unchanged bytes relative to trusted baseline, inode check proves no replacement in the no-op run. Neither proves crash durability. Failure evidence stores sanitized local status, not real record contents. If the temp directory contains unexpected remnants after failure, stop, inventory only that owned directory, and remove only known files with permission. Do not use broad recursive deletion.

## 8. Troubleshooting, engineering applications and trade-offs

| Symptom | Likely cause | Evidence-first action |
|---|---|---|
| 10 before 2 | Lexical instead of numeric sort | Verify key bounds and numeric grammar; rerun `sort -c` under identical settings. |
| Header moves into data | Sorted whole table including header | Separate header, validate exact schema and append header once. |
| Some records disappear | `-u`, truncation, invalid parser or upstream failure | Compare counts and oracle; inspect stage statuses and reject. |
| Scratch path error | Missing directory, denied permission or resource exhaustion | Check explicit path, `df`, quota and inodes; do not escalate privilege or fill disk. |
| Process memory exceeds `-S` | Long lines, metadata, buffers, concurrency | Bound line lengths, reduce requested workers, record RSS and consider resource admission. |
| Two workers slower | CPU quota, cache, I/O contention, small dataset | Verify same input and output, repeat under comparable conditions; choose simpler setting. |
| Merge incorrect | Inputs unsorted or inconsistent key/locale | Run per-input `sort -c` and record comparator. |
| No temporary files after sort | Cleanup on completion | Live observation required to claim spill; no proof of no spill. |
| Report correct-looking but wrong | Invalid input or lost/misordered records | Independent golden comparison or exact multiset verification. |
| Partial candidate after timeout | Job terminated mid-output | Do not publish; preserve old report; clean owned temporary files. |

In data engineering, sort prepares merge joins, partitioned report outputs and consistent grouping; for CSV/JSON parse before forming a simple canonical sortable key. In MLOps, sorted dataset manifests improve deterministic comparisons; never sort text containing embedded LF without a format-aware representation. In DevOps/SRE and AI infrastructure, sort bounded sanitized error summaries rather than raw prompts; choose scratch disk only after permission and capacity review. Backend systems may prefer indexed queries rather than repeated file sorts. Parallel local sorting is not distributed shuffle; performance/cost decisions depend on measurement, resource quotas and correctness, not simply maximum workers. No production or large-scale benchmark was performed.

## 9. Independent practice, assessment and evidence

### Guided-to-independent tasks

1. Predict output for numeric keys 3, 10, 2 and verify with a three-line fixture. Add equal keys and compare stable versus secondary-key ordering.
2. Create two sorted four-record files including duplicate values; merge under numeric order. Make one unsorted and prove a check rejects it before merge.
3. Derive the exact oracle for 12 descending IDs grouped by `id % 3`, then run a single-worker sort. Show how many records per group and whether the final row is as expected.
4. Explain why a sorted subset can pass `sort -c`. Create a truncated candidate and prove an independent multiset/expected-output check rejects it.
5. Calculate a new storage budget: 400 MB existing input, 300 MB old report, 600 MB estimated temporary peak, 400 MB candidate and 200 MB reserve. What additional free space is required? Do not actually allocate these files.
6. Repeat the mini-project with a new approved synthetic input and hand-derived golden result. Adapt the allowlist and contract deliberately in your private copy, not this curriculum file. Include wrong-header, duplicate-key, zero and invalid numeric tests; verify original input and previous output hashes.
7. Design a measurement experiment varying buffer size while fixing worker count; state what you would measure and which factors confound comparisons. Execute only a bounded fixture within authorization. No timing estimate may be labeled observed unless actually measured.

### Knowledge checks and answer cues

| Question | Answer cue |
|---|---|
| Does a pipe mean the sort is constant memory? | No; sort retains state and may spill. |
| Does `-S 1M` enforce a 1 MiB process RSS cap? | No, initial buffer setting; records, metadata and other memory can increase it. |
| Does empty scratch after completion prove no disk runs? | No, runs may have been cleaned. |
| Why can `sort -m` succeed but yield wrong order? | It assumes sorted inputs. |
| What does sort check exit 1 mean? | Disorder; GNU status 2 is error. |
| Why can't `sort -u` be used to preserve all records? | Equal-key records may be removed. |
| What is the additional space in Task 5? | 600+400+200=1,200 MB; existing files already counted in occupancy. |
| What is the output count for Task 3? | 12, with four per group; last group 2 last ID 11 if secondary numeric ID ascending. |
| Does atomic rename prove crash persistence? | No; synchronization/storage guarantees separate. |

### Mastery gate (proposed rubric)

| Dimension | Points | Evidence |
|---|---:|---|
| Mechanism and key semantics | 20 | Explain run generation, merge and ties without notes. |
| Resource planning | 20 | Correct units and conservative free-space/worker admission. |
| Independent command execution | 25 | Fresh oracle, sortedness and exact comparisons, status interpretation. |
| Failure safety and publication | 25 | Rejections, old report and input preservation, no unsafe writes. |
| Evidence and explanation | 10 | Version, locale, input size/count, command, statuses, actual vs estimated resource use, limitations. |

Suggested minimum 80/100 and at least 70% of each category; any silent loss, unsafe overwrite, skipped mandatory validation or fabricated measurement is a veto. Missing GNU features or unavailable authorized environment means relevant live gate pending. Reading this lesson is not mastery. Save learning notes with fixture hash, actual results, diagnostics, resource budget, independent oracle and remediation. Lab 08 will reuse checked publication; the transaction ETL, ML dataset profiling and AI inference summary projects reuse stable keys and independent verification. File 39 will extend evidence into manifests. Keep evidence in the private lab; clean only owned artifacts after approval, using exact paths (do not recursively delete unknown paths).

## 10. Authoring execution evidence

**Observed, not hypothetical:** The authoring harness executed all ten Bash blocks from the lesson sequentially using `runuser` to drop to UID 65534, a newly created private directory, Bash without profiles, restricted PATH, C locale, and an outer 35-second harness timeout. Debian GNU/Linux 13, GNU Coreutils 9.7, Bash 5.2.37, GNU time (installed executable reports version UNKNOWN), OverlayFS. No package installation, network in execution, root learner commands or host changes. Harness syntax-checked each block before execution. Actual stdout matched all ten predicted outputs exactly; top-level stderr empty (expected diagnostic stderr was captured inside the lab). Source checks covered all 21 original fixture hashes. This establishes bounded reference behavior, not learner execution or full utility conformance.

| Check | Observed result |
|---|---|
| Bash block syntax and execution | 10/10 each passed |
| Fixed-contract rejected inputs | 8/8 passed with expected codes; old hash and inode unchanged |
| Separate destination collision regression | 4/4 passed: directory, symlink, dangling symlink and hard link, status 13; known-good report restored and verified |
| Independent exact-output comparisons | 9/9: four timed outputs, fan-in, instrumented sort, 1,000 numbers, merge and transaction report |
| Original fixtures | 21/21 SHA-256 verified |
| Scratch creation observation | 7 CREATE and 7 DELETE events for a separate one-worker, 1 MiB-buffer workload, watched before sorting with installed inotifywait |
| Actual disk exhaustion / crash | Not attempted |

The additional independent oracle used a supplied Python harness to generate the mathematical ordering, not a Python learner prerequisite. The watcher was active before the separate sort started; CREATE/DELETE event counts indicate temporary-file activity, not exact peak simultaneous run count, allocated bytes, physical disk writes, or merge pass count. Watcher event loss is not exhaustively ruled out. Scratch files on OverlayFS may be cached. No claim of physical storage I/O measurement.

### Actual resource measurements

| Trial | Elapsed seconds | Peak RSS (KiB) | Correctness |
|---|---:|---:|---|
| r1-p1 | 0.04 | 2552 | Exact oracle match |
| r1-p2 | 0.03 | 2812 | Exact oracle match |
| r2-p1 | 0.03 | 2552 | Exact oracle match |
| r2-p2 | 0.03 | 2808 | Exact oracle match |

All trials used identical 1,900,000-byte input, C locale, 1 MiB buffer setting, separate scratch directories on the same filesystem, and identical keys. GNU time measured the timeout-wrapped command; not aggregate job RSS, system cache, or peak scratch use. The elapsed values are near timer resolution; there is no reliable speedup inference from these four tiny runs. Two requested workers used more peak RSS on both trials. Run order was fixed 1 then 2, twice, not randomized or cache-controlled. The 100 MiB admission check passed; available CPU count and quota are environment-dependent. This experiment is not a benchmark for enterprise workloads.

**Calculation check:** 1,900,000 / 1,048,576 ≈ 1.812 MiB; 120,000,000 / 1,048,576 ≈ 114.44 MiB; six runs, three two-way levels in the model, 960 MB full-pass logical traffic; 3 GB additional budget; 1,200 MB assessment budget; 50 cents and 40 bytes for the mini-project. Initial drafting caught an incorrect predicted report byte count; corrected to 40 and verified using `wc -c`, exact golden bytes and independent Python comparison. All available blocks then passed. The collision regression was run separately in the private synthetic lab, not against user files. No outstanding failed bounded tests.


## 11. Source register and verification boundary

Retrieved 2026-12-06. Sources are used for technical semantics; actual outputs apply to the installed build, not all Linux implementations. URLs are included for independent verification. Two direct authoritative pages failed retrieval; the GNU manual search extract and authoritative alternate manuals were available. No installation or destructive disk test performed.

- **S1 — GNU Coreutils sort invocation**: https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html — search extract (direct open failed), initial buffer growth, batching, ordering and parallel settings. Local help and tests corroborate options; retrieved online edition newer than 9.7.
- **S2 — GNU sort manual page**: https://man7.org/linux/man-pages/man1/sort.1.html — opened, command flags, statuses, collation.
- **S3 — Debian trixie sort manual**: https://manpages.debian.org/trixie/coreutils/sort.1.en.html — opened, distribution-matched command syntax.
- **S4 — GNU time manual page**: https://man7.org/linux/man-pages/man1/time.1.html — opened, elapsed and resident-memory reporting; installed GNU time measured separately.
- **S5 — GNU df manual**: https://man7.org/linux/man-pages/man1/df.1.html — opened, available blocks, inode counts, explicit units.
- **S6 — GNU du manual**: https://man7.org/linux/man-pages/man1/du.1.html — opened, apparent size versus allocated usage.
- **S7 — prior roadmap, Files 35–38 and generated File 37**: curriculum source and prior scope; not external independent verification.
- **S8 — POSIX sort manual mirror**: https://man7.org/linux/man-pages/man1/sort.1p.html — opened; direct Open Group Issue 8 page failed. POSIX sorting, merging and checks; GNU extensions explicitly distinguished.
- **S9 — GNU timeout manual**: https://man7.org/linux/man-pages/man1/timeout.1.html — opened, timeout and signal status.
- **S10 — GNU sort implementation source**: https://github.com/coreutils/coreutils/blob/master/src/sort.c — search extract; not a version-matched complete source audit. No claim about exact implementation internals beyond documented external-sort behavior.
- **S11 — Linux rename(2)**: https://man7.org/linux/man-pages/man2/rename.2.html — opened, same-filesystem namespace replacement; prior File 37 covers durability.

Cross-checks: S1–S3 and S8 plus local GNU sort 9.7 help and controlled execution; S4–S6 and S9 plus observed resource data; S11 plus the staged-publication test. External-merge diagrams and budget calculations are pedagogical models, not instrumented implementation traces. Full two-source verification of every individual statement and all platforms is not complete.

## 12. Mandatory QA, correction and freeze review

This register retains all 76 module-prompt criteria, applying only the relevant ones to File 38. “Reused,” “preparation only,” and “not assessed here” are not passes for the corresponding module-wide gate. The exact module subtree comparison covered all 59 filenames and 12 child directories; only the requested lesson is delivered.

| # | Original criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | §§1–12; original module-wide prompt adapted to one file, remaining freeze gates below |
| 2 | Curriculum alignment | Verified structure | §1; three exact target subtrees, 59 files each |
| 3 | Project tree coverage | Verified target only | §1; module tree unchanged; other files not generated here |
| 4 | Topic completeness | Reviewed | §§2–9, all File 38 roadmap requirements addressed |
| 5 | Technical accuracy | Bounded pass / conditional | §§2–7,10–11; tested build, not exhaustive |
| 6 | Source verification | Conditional | §11; targeted corroboration, direct retrieval limits |
| 7 | Learning sequence | Addressed | §§1,5–9 prerequisite-first progression |
| 8 | Beginner accessibility | Addressed | §§1–4 plain-language models and guided tracing |
| 9 | Technical depth | Addressed | §§2–7 external sorting, fan-in, resource constraints |
| 10 | Text and binary data accuracy | Addressed where relevant | §§3,5,7 LF records and ASCII contract |
| 11 | Character encoding accuracy | Reused | File 23; §7 restricts input to ASCII, no encoding conversion |
| 12 | Data-volume calculation accuracy | Bounded pass | §§4,5,7,10 exact sizes and counts |
| 13 | Large-file inspection | Reused | §5 head/tail only after successful sort, independent oracle |
| 14 | Grep accuracy | Not assessed here | Files 04–05 own grep; no grep transformation in this lesson |
| 15 | Regular expression accuracy | Reused | §7 anchored ASCII AWK validation; regex foundations File 06 |
| 16 | Shell quoting accuracy | Bounded pass | §§5–7 quoted fixed paths, tab separator |
| 17 | Ripgrep accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 18 | Field-extraction accuracy | Reused | §§3,5 tab key selection; CSV limitation |
| 19 | Dataset combination accuracy | Addressed | §5 sorted-input verification and merge, joins File 09 |
| 20 | Sorting accuracy | Bounded pass | §§3,5–7,10 sort flags, key order and merge |
| 21 | Locale-dependent behavior | Addressed | §3 C locale pinned; other collation not tested |
| 22 | Deduplication accuracy | Bounded pass | §5 tie and -u counterexample |
| 23 | Character transformation | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 24 | Sed accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 25 | Safe file editing | Reused | §7 staged replacement, original input checks; File 37 |
| 26 | AWK processing accuracy | Reused | §5 AWK fixture generation and §7 grammar validation |
| 27 | AWK transformation accuracy | Bounded pass | §§5,7 AWK outputs and contract validation |
| 28 | Aggregation accuracy | Reused | §7 hand sum; group aggregation belongs to File 17 |
| 29 | Bulk-processing accuracy | Not assessed here | Files 18–19 own batching; fixed fixture paths only |
| 30 | Filename-handling safety | Reused | §§3,5 safe fixed paths; File 18–19 own arbitrary names |
| 31 | Stream splitting and formatting | Reused | §5 CSV physical lines vs records; File 20–21 own splitting/formatting |
| 32 | Binary inspection accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 33 | Encoding-conversion accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 34 | Base64 accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 35 | Line-ending normalization | Reused | §3 LF contract, File 25 owns conversion |
| 36 | CSV and TSV accuracy | Bounded pass | §§3,5,7 simple TSV grammar and CSV counterexample |
| 37 | Structured CSV parsing | Reused | Files 26–27 own CSV parsers; no native CSV sorting claim |
| 38 | JSON format accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 39 | Jq processing accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 40 | JSONL processing accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 41 | YAML processing accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 42 | Yq implementation compatibility | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 43 | Compressed-stream processing | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 44 | Log-processing accuracy | Not assessed here | Separate topic in the original module roadmap; no live mastery or coverage claim for that topic |
| 45 | Data-validation accuracy | Bounded pass | §7 fixed grammar, size, uniqueness, header and count |
| 46 | Data-transformation correctness | Bounded pass | §§5–7,10 exact output checks |
| 47 | Streaming and memory behavior | Reviewed | §§2,4,6 state, I/O and actual RSS limits |
| 48 | Pipeline failure handling | Bounded pass | §§5–7 producer, scratch and input failures |
| 49 | Safe output publication | Bounded pass | §7 same-directory candidate, no-copy rename; no durability claim |
| 50 | Idempotency and reproducibility | Bounded pass | §§5–7 repeated exact output and no-op inode check |
| 51 | Large-data processing | Bounded pass / conditional | §§2–6,10 real small workload and scratch events; large benchmark pending |
| 52 | Data provenance accuracy | Reused / downstream | §§5,9 evidence hashes; File 39 owns full provenance |
| 53 | Data-integrity verification | Bounded pass | §§5,7,10 exact oracle and original hashes |
| 54 | ETL project accuracy | Preparation only | §7 bounded transaction report; full ETL project pending |
| 55 | ML dataset profiling | Preparation only | §§8–9 manifest sorting, full ML project pending |
| 56 | AI inference log-analysis project | Preparation only | §§8–9 log summary relevance, full project pending |
| 57 | Command and pipeline verification | Bounded pass | §10 10 syntax/execution checks and separate regression |
| 58 | Platform compatibility | Conditional | §§3,5,11 GNU version limits, no other platform live tests |
| 59 | Troubleshooting methodology | Addressed | §8 evidence-first troubleshooting |
| 60 | Evidence integrity | Addressed | §§4,6,10 explicit actual vs illustrative measurements |
| 61 | Practical applicability | Addressed | §§5–9 guided, independent, mini-project |
| 62 | Practical safety and accessibility | Bounded pass / conditional | §§5–7 non-root private workspace; no hard quota |
| 63 | Data protection | Bounded pass | §7 old output, inputs, destination collisions |
| 64 | Security and privacy | Addressed | §§5,7–9 synthetic data, no secrets or unsafe shell construction |
| 65 | Redaction correctness | Not assessed here | Files 14 and 33 own redaction; no real sensitive data |
| 66 | Resource and cost awareness | Addressed / conditional | §§2,4,6–7 resource budget, limits, measured RSS |
| 67 | Laboratory coverage | Preparation only | §9 Lab 08 handoff, full module labs separate |
| 68 | Practical project coverage | Preparation only | §§7–9 mini-project and handoffs, full projects separate |
| 69 | Supporting document coverage | Preparation only | §9 evidence guidance; supporting files later |
| 70 | Prerequisite management | Addressed | §1 explicit upstream diagnostics and downstream boundary |
| 71 | Scope management | Addressed | §1,3,8–9 avoid distributed sorting/advanced profiling |
| 72 | Learning outcomes | Addressed | §1,9 observable objectives |
| 73 | Assessment coverage | Addressed | §9 independent tasks and proposed rubric |
| 74 | Industry relevance | Addressed | §8 industry context; no production claim |
| 75 | Structural consistency | Verified structure | §1 exact filename and original tree preserved |
| 76 | Objective fulfillment | Conditional | Applicable bounded tests passed; no unconditional freeze |

**Freeze decision:** reviewed candidate only; unconditional freeze withheld. Remaining blockers: exact upstream reference revision absent; exhaustive multi-source corroboration and all-platform tests incomplete; whole-process hard resource caps and peak scratch occupancy not verified; real disk exhaustion, concurrent writer, cross-filesystem and crash-durability tests not performed; no large-scale or statistically rigorous repeated benchmarking. Learner mastery, full Labs and Projects remain pending. The fixed synthetic contracts, budget floor, optional two-worker test, golden oracles and rubric are author-designed. Do not modify prior files or this candidate without explicit authorization; review required before freeze approval.

**Next scheduled file:** 39/59 — `39-reproducible-data-manifests-counts-checksums-and-provenance.md` in `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`, subject to outstanding freeze requirements.
