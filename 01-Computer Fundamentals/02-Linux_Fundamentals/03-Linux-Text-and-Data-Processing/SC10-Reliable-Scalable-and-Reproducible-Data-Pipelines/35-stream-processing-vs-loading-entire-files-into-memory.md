# 35 — Stream processing vs loading entire files into memory

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 35/59 · Version 1.0 · 2026-12-06 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, curriculum alignment and learning outcomes

A file can be larger than the RAM available to a program. A well-designed processor can often read a small portion, update a result, and release that portion before reading the next. This is **stream processing**. Other operations need to retain many records, keys, or intermediate values. Knowing which approach a command uses is critical to reliable Linux engineering.

The attached module roadmap specifically requires the distinction between bounded kernel pipes and per-stage memory; long-record risks; AWK grouping state; jq slurping versus incremental reduction; external sorting awareness; worked data-volume and cardinality estimates; and modest local measurements. This lesson implements that scope. The 59-file subtree (39 numbered lessons, eight labs, three projects, nine support files and 12 child directories) was compared exactly across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`. The exact earlier `Computer_Fundamentals(2).md` revision named in the prompt is not supplied. The roadmap-level prompt is adapted to a single topic; the tree and other lessons are not redesigned.

| Upstream prerequisite | Entry diagnostic |
|---|---|
| Stage 0 memory architecture and OS memory management | Explain RAM, virtual memory, resident pages and disk storage |
| Stage 0 OS processes and filesystems | Explain process, file descriptor, stdin, stdout and EOF |
| Stage 1 overview and Modules 01–02 | Use a private workspace, quoting, exit statuses, checksums, storage checks |
| Files 01–03 | Distinguish bytes, physical lines, logical records and partial previews |
| Files 15–17 | Trace AWK records and counters; calculate grouped totals |
| Files 26–30 | Explain format-aware parsing, jq `inputs`, `reduce`, `group_by`, JSONL framing |
| Files 32–34 | Recognize compressed-stream failure, explicit schema and data-validation gates |

Revisit any failed entry diagnostic before doing the independent tasks. File 36 owns detailed failure propagation and SIGPIPE; File 37 owns atomic rename and idempotency; File 38 owns detailed sort spilling and parallelism; File 39 owns manifests and provenance. Module 05 owns detailed profiling and performance troubleshooting. Lab 07 and Lab 08 and the three module projects reuse this lesson's resource-aware processing choices. No distributed-stream platform, advanced profiling, Python programming or ML training is required.

By completion you should be able to:

- Explain what is streamed, what is buffered and what is retained as state.
- Distinguish input size from record length, number of distinct keys and memory footprint.
- Select incremental counting, aggregation, slurping or external sorting according to a contract.
- Calculate data size and state estimates, then identify what remains unmeasured.
- Verify output equivalence, detect invalid data and preserve original inputs.
- Measure a bounded process with the available GNU time executable and interpret the limitations.
- Design a small, fail-closed aggregation pipeline with explicit byte, row, record and key limits.

## 2. Begin with the mental model

Imagine reading a 1,000-page ledger. For a total, you can maintain a running sum while reading each page. For a list of every transaction sorted by amount, you generally need to know about later transactions before deciding which appears first. The difference is not the ledger itself: it is the information the algorithm must keep.

| Term | Meaning in this lesson |
|---|---|
| Input size B | Bytes available from the entire input |
| N | Number of logical records according to the format |
| L | Maximum record length in bytes, including any relevant framing allowance |
| K | Number of distinct grouping keys retained at once |
| Buffer | Temporary area holding bytes or values between operations |
| State | Information the algorithm keeps after consuming a record |
| Working set | Memory actively needed by a process for its computation |
| RSS | Resident physical memory attributed to a process at a point in time |
| Peak RSS | Maximum observed resident-set size over its lifetime (not total pipeline memory) |
| EOF | End of input; not in itself proof that an upstream producer succeeded |

### 2.1 Full materialization

```text
file --> parse every record --> [r1, r2, ... rN] in memory
                                   |
                                   v
                           transform / aggregate --> result
```

Materialization is convenient for small inputs, repeated passes, global comparisons and certain complex operations. Memory includes parsed strings, objects, array references, allocator overhead and temporary copies, not just original file bytes. A large JSON array is one JSON value; a normal jq filter may have to parse that entire value before it can iterate its elements.

### 2.2 Incremental processing

```text
file --> read next record --> parse --> update state --> release record
              ^                              |
              +--------- next record --------+
                                             |
                               EOF --> final result
```

Some programs emit a transformed record immediately; others consume records incrementally but emit only after EOF. A running sum is incremental even if there is no output until the end. Incremental does not mean each record is a fixed-size object or that the result is immediately available.

### 2.3 Pipes and backpressure

```text
producer process              kernel                 consumer process
[read/decode buffers] -> [bounded byte pipe] -> [parse buffer + state]
         stdout                                        stdout -> result
         stderr                                        stderr -> diagnostics
```

The pipe's capacity is finite and implementation/configuration dependent. When a blocking writer fills the pipe, it must wait for a reader to consume bytes. This is a local form of backpressure. It does not constrain what either process allocates in its own address space. A pipe does not preserve application record boundaries, and pipe reads need not correspond to individual writes. On Linux, a common historical default is 16 memory pages, but the actual capacity varies; do not assume 64 KiB for every pipe. [S1]

A regular file can be revisited or seeked; a pipe is sequential and cannot be seeked like a regular file. A program may copy pipe data to memory or a temporary file if it needs another pass. A downstream early exit may close the pipe and cause upstream failure; File 36 treats this in detail. Use `pipefail` and check the complete result rather than treating a successful last command as proof of upstream success. [S1, S7]

### 2.4 Buffering and latency

A library may accumulate output in a user-space buffer before writing it. A consumer may wait for a newline, closing brace, or complete logical record before parsing. Therefore a pipeline can appear idle while producing or buffering data. `jq --unbuffered` can flush output after each JSON value; it does not remove the parser's memory requirement or force a reducer to emit intermediate results. Avoid claiming that every pipeline is real-time.

### 2.5 Memory is not just the input file

On Linux a file read can populate the filesystem page cache. Resident process pages may include libraries and shared mappings; virtual address space includes mappings not resident in RAM. Peak RSS is neither the byte count of a file nor a measure of all kernel/cache memory. Multiple concurrent pipeline stages can consume memory simultaneously. Adding independent peak RSS numbers is not a reliable measurement of simultaneous pipeline peak: the peaks can occur at different times, and shared pages can be counted more than once. [S5, S6]

## 3. Algorithm choice and complexity

Assume bounded records unless stated; big-O describes how retained state scales, not exact bytes or runtime measurements. Ordinary sequential reading must inspect the relevant input bytes. A fixed number of machine-sized counters is constant state for the stated bounded numeric range.

| Operation | Retained algorithmic state | Output availability | Important constraint |
|---|---|---|---|
| `wc -l` | Bounded buffers and counters | EOF | Counts LF, not arbitrary logical records |
| Line filter with grep/awk | Current record + matching state | Incremental, buffering permitting | Very long lines, regex and output can be costly |
| AWK running sum | Counters + current record, approximately O(1) in N | EOF | Validate numeric input and bound exact arithmetic |
| AWK grouped count/sum | O(K) entries + current record | EOF | Key size, values and hash-table overhead matter |
| Exact distinct IDs | O(K) keys in ordinary in-memory set | EOF | K can equal N; disk-backed alternatives exist |
| `jq -s` on JSONL | All parsed values, often proportional to total input structure | After reading input | Parsed size can exceed raw bytes |
| `jq -n 'reduce inputs ...'` | Current complete JSON value + accumulator | EOF | Accumulator itself may grow |
| `jq --stream` | Parser/path state + largest relevant leaf + accumulator | Path events incremental | Not equivalent to whole objects; deep paths/large strings still matter |
| Global sort | Whole ordering problem, memory and/or disk runs | Typically after enough input to determine order | External merge may use temporary disk |
| Join on two sorted streams | Current records plus matching duplicate groups | Incremental where supported | A large duplicate group can require more memory |

`O(1)` here is in N, not necessarily in record length L. A file with one huge line can defeat line-based processing even if it has only one record. A reducer accumulating an array of every record is a full materialization despite consuming input incrementally. An exact group count over a high-cardinality request-ID column can become as expensive as a record-level operation. [S2, S3, S4]

### 3.1 Worked example: running total

For 1, 2, 3, 4, 5, track two counters:

| Record | Count | Sum |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |
| 5 | 5 | 15 |

Average = 15 / 5 = 3. For numbers 1 through 1000, pair 1+1000, 2+999 and so on: 500 pairs each equal 1001. Sum = 500 × 1001 = 500500. Do not keep all numbers just to calculate count and sum. For an empty input, count is zero and the mean is undefined, not zero.

### 3.2 Worked example: raw bytes and grouping state

Suppose 1,000,000 records average exactly 120 bytes **including their record terminator**. Raw data = 1,000,000 × 120 = 120,000,000 bytes = 120 MB ≈ 114.44 MiB. If the raw data is compressed, decompressed size rather than compressed storage size determines the amount read by the parser.

For an illustrative state estimate, assume each retained key plus counters takes 256 bytes on average. This is an assumption, not a measured AWK/jq object size.

| Distinct keys K | Assumed bytes per entry | Estimated key state |
|---:|---:|---:|
| 100 | 256 | 25,600 B = 25 KiB |
| 10,000 | 256 | 2,560,000 B = 2.56 MB ≈ 2.44 MiB |
| 100,000 | 256 | 25,600,000 B = 25.6 MB ≈ 24.41 MiB |
| 1,000,000 | 256 | 256,000,000 B = 256 MB ≈ 244.14 MiB |

A 10× increase in keys increases this estimated state component by 10×. It need not increase measured total RSS by 10× because baseline, allocator, bucket capacity, record buffers and keys can differ. A 10× increase in records with the same four short keys does not imply a 10× increase in key state. It still increases processing work. Avoid extrapolating performance from one tiny experiment.

### 3.3 Resource estimation before execution

Estimate input bytes, maximum record size, expected/worst-case K, output size, intermediate storage and concurrency. Budget headroom for runtime overhead and other processes. If only a 200 MiB process budget is available, the illustrative 244.14 MiB key-state estimate alone exceeds it; redesign rather than attempting the workload. A multi-stage pipeline needs a process-group or container budget, not just one process limit. Resource limits prevent overload, not incorrect results.

## 4. Command selection reference

| Syntax | Meaning / input contract | Pitfall |
|---|---|---|
| `awk '{n++;s+=$1} END{print n,s}' file` | Consume one numeric record at a time | AWK coercion can hide invalid text; validate first |
| `awk -F '\t' '{n[$1]++;s[$1]+=$2}'` | Update associative arrays by simple TSV key | Array state grows with distinct keys |
| `jq -c '.[]' array.json` | Emit elements of one JSON array | Output is incremental but the array is parsed first |
| `jq -s 'length' events.jsonl` | Count parsed JSON values after collecting them | Not strict JSONL validation; full slurp |
| `jq -n 'reduce inputs as $r (0; .+1)' events.jsonl` | Count JSON values without collecting an array | Use `-n` so the first value is not consumed as implicit input |
| `jq -Rn 'reduce inputs as $line (0; ($line\|fromjson) as $r \| .+1)' events.jsonl` | Parse each physical line | jq permissiveness still requires stricter validation if contract demands it |
| `jq --stream -c '.' array.json` | Emit path/leaf and end-marker events | Different structure from normal record objects |
| `sort -n input/numbers.txt` | Globally order numeric text lines | May retain or spill data; external sort controls in File 38 |
| `/usr/bin/time -f 'rss_kib=%M elapsed_s=%e' -o scratch/run.time COMMAND ...` | GNU time reports target command statistics separately | GNU-specific; not the shell keyword; not a whole-pipeline memory measurement |

Source basis: [S2–S7]. In any real data workflow verify format, limits and tool version first. Exit status 0 does not establish semantic correctness. `jq -e` depends on output values and is not a generic framing/schema check. For arbitrary CSV with quoted multiline fields use a CSV parser, not line processing. Files 26–34 own the full parsing and validation foundations.

## 5. Practical environment and admission

Use an authorized local Linux VM, WSL guest-native filesystem, or unprivileged Linux container with a dedicated non-root account. No sudo, cloud service, downloads or installation required. Use only synthetic data. Confirm `id -u` is nonzero, `pwd -P` is an approved directory, and `df -h .`, `df -i .`, `free -h` (if available) show sufficient headroom. Keep at least 100 MiB scratch capacity and enough available memory for modest tests; choose a smaller workload or skip measurement if uncertain. Do not run on shared production systems or untrusted data.

In a dedicated Bash session, create and enter a fresh private directory with `umask 077; lab=$(mktemp -d ./stream-lab.XXXXXX) && cd -- "$lab"`. Stop if any step fails. Use `set -euo pipefail` in this dedicated lab shell, not your normal interactive shell; expected failures below are explicitly guarded. Export `LC_ALL=C`. Run the blocks in order once in the same workspace. Every block uses fixed synthetic paths. If interrupted, start with a new private workspace instead of overwriting output. The authoring harness independently executes each code block in one common fresh directory with the same shell flags, non-root identity and timeouts.

Required: Bash, seq, awk, jq, sort, wc, cmp, sha256sum, timeout, mktemp, ln, rm, tail, od, tr, find, cat, mkdir, id. GNU `/usr/bin/time` is optional; if absent skip measurement block, use conceptual estimates only, and mark the live measurement exercise pending. `command -v` and local help/version are the authority for installed options; native Windows utilities, BSD time/sort, BusyBox and alternate awk/jq versions may differ.

Workload choices for this lesson: generated fixtures under 10 MiB total; benchmark rows 1,000 and 50,000; grouping comparison at 20,000 rows; individual benchmark command timeout 10 seconds; regression blocks up to 30 seconds. Mini-project inputs limited to 64 KiB, 1,000 records, 64 bytes per body line excluding LF, 8 keys, and small values. These are author-chosen teaching limits, not universal production recommendations. They are not hard memory or CPU isolation; a timeout alone is not an OS sandbox. No intentionally huge allocation or OOM exercise. All outputs are new files in private directories. Only owned temporary files are cleaned by the script. Retain original inputs for checksum comparison.

### B01 — Create fixtures

```bash
# In the newly created, empty, private lab directory only.
[[ $(id -u) -ne 0 ]] || exit 1
umask 077
export LC_ALL=C
mkdir input output scratch scripts
printf 'east\t12\nwest\t8\neast\t3\nwest\t0\n' > input/events.tsv
printf 'east\t2\t15\nwest\t2\t8\n' > input/golden.tsv
printf 'a\t0\n' > input/zero.tsv
printf 'a\t1\t0\n' > input/zero-golden.tsv
printf '{"group":"east","value":12}\n{"group":"west","value":8}\n{"group":"east","value":3}\n{"group":"west","value":0}\n' > input/events.jsonl
printf '[10,20]\n' > input/array.json
printf 'a\t1\nb\t2\nc\t3\nd\t4\ne\t5\nf\t6\ng\t7\nh\t8\ni\t9\n' > input/too-many-keys.tsv
printf 'east\t12\nwest\tbad\n' > input/bad-number.tsv
printf 'east\t12\textra\n' > input/extra-field.tsv
printf 'east\t01\n' > input/leading-zero.tsv
printf 'east\t-1\n' > input/negative.tsv
printf 'east\t10000\n' > input/out-of-range.tsv
printf 'east\t\n' > input/missing.tsv
printf 'east\t1\n\n' > input/blank.tsv
printf 'bad key\t1\n' > input/bad-key.tsv
printf 'east\t1\000\n' > input/nul.tsv
printf 'east\t1\r\n' > input/crlf.tsv
printf 'east\t1' > input/no-final-lf.tsv
: > input/empty.tsv
seq 1001 | awk '{print "east\t1"}' > input/too-many-rows.tsv
awk 'BEGIN {for(i=0;i<65;i++)printf "a"; print "\t1"}' > input/long-line.tsv
awk 'BEGIN {for(i=0;i<65537;i++)printf "x"}' > input/too-many-bytes.tsv
printf 'east\t2\t16\nwest\t2\t8\n' > input/wrong-golden.tsv
for n in 1000 50000; do
    seq "$n" | awk '{printf "{\"group\":\"g%05d\",\"value\":1}\n",($1-1)%4}' > "input/bench-$n.jsonl"
done
seq 20000 | awk '{printf "g%05d\t1\n",($1-1)%4}' > input/low-keys.tsv
seq 20000 | awk '{printf "g%05d\t1\n",$1}' > input/high-keys.tsv
sha256sum input/* > scratch/original.sha256
printf 'fixtures=%s\n' "$(wc -l < scratch/original.sha256)"
```

Expected: `fixtures=27`. All inputs are synthetic. The project accepts LF-terminated ASCII TSV only; CRLF and unterminated rows are intentionally rejected even though other contracts may permit them. The benchmarks are separate JSONL/TSV files and do not pass through the smaller project limits.

## 6. Guided command demonstrations

### B02 — Running total (roadmap's exact example)

```bash
seq 1 1000 | awk '{n++;s+=$1} END{printf "%d %.0f\n",n,s}'
```

Expected stdout:

```text
1000 500500
```

`seq` is the producer; AWK receives successive text records. For each record it increments `n` and adds the first field to `s`. At EOF it prints once. This particular producer is trusted and bounded; copying the same program to an arbitrary dataset without numeric validation is unsafe. A fixed counter count is not proof of exact arithmetic for unbounded totals.

### B03 — Low cardinality grouping versus record retention

```bash
awk -F '\t' '{n[$1]++;s[$1]+=$2} END{for(k in n)printf "%s\t%d\t%.0f\n",k,n[k],s[k]}' input/events.tsv | sort
awk -F '\t' '{seen[$1]=1;n++} END{for(k in seen)g++;printf "rows=%d keys=%d\n",n,g}' input/low-keys.tsv
awk -F '\t' '{seen[$1]=1;n++} END{for(k in seen)g++;printf "rows=%d keys=%d\n",n,g}' input/high-keys.tsv
```

Expected:

```text
east	2	15
west	2	8
rows=20000 keys=4
rows=20000 keys=20000
```

The first two lines are tab-delimited. Manual oracle: east=12+3=15, west=8+0=8, rows=4, total=23. The two larger inputs have equal record counts, but different K. Iteration order is not guaranteed, so the small report is sorted for deterministic comparison. The `sort` stage may retain rows of its own; here it sees only two groups. The two cardinality examples retain a set, not complete rows. [S2, S4]

### B04 — Slurp versus incremental jq reduction

```bash
jq -c -s '{rows:length,total:(map(.value)|add)}' input/events.jsonl
jq -nc 'reduce inputs as $r ({rows:0,total:0}; .rows+=1 | .total+=$r.value)' input/events.jsonl
jq -nc 'reduce inputs as $r ([]; .+[$r]) | length' input/events.jsonl
jq -c -s 'group_by(.group)|map({group:.[0].group,count:length,total:(map(.value)|add)})' input/events.jsonl
```

Expected:

```text
{"rows":4,"total":23}
{"rows":4,"total":23}
4
[{"group":"east","count":2,"total":15},{"group":"west","count":2,"total":8}]
```

The first command collects all JSON values. The second uses a two-counter object. The third uses `reduce` but accumulates an array of all records, demonstrating that streaming consumption alone is not a memory guarantee. The last groups a materialized array. These fixtures are known valid. `add` on an empty array yields null; the first and second programs have different empty-input semantics as written, so specify a policy before claiming general equivalence. [S3]

### B05 — Input framing, large values and path-based streaming

```bash
jq -c --stream '.' input/array.json
printf '1 2\n' | jq -c '.'
if printf '1 2\n' | jq -Rc 'fromjson' > scratch/bad-framing.out 2> scratch/bad-framing.err; then
    printf 'unexpected framing acceptance\n' >&2; exit 1
else
    printf 'line parser rejected multiple values\n'
fi
printf '1\n2\n' | jq -nc 'reduce inputs as $v (0; .+$v)'
```

Expected:

```text
[[0],10]
[[1],20]
[[1]]
1
2
line parser rejected multiple values
3
```

The final path-only event is not another value. `--stream` is a different representation useful for large nested documents, not a drop-in replacement for object-oriented filters. Do not blindly count path events as records. A JSONL physical line must contain one JSON value; ordinary jq accepts multiple whitespace-separated values. `fromjson` addresses framing but does not itself guarantee strict RFC or duplicate-name validation (Files 28–34). A giant string or long line can still require substantial memory. [S3, S8]

### B06 — Global ordering and late producer failure

```bash
printf '10\n2\n1\n' | sort -n
if (printf '1\n2\n'; exit 7) | awk '{n++;s+=$1} END{printf "%d %.0f\n",n,s}' > scratch/partial.txt; then
    printf 'unexpected pipeline success\n' >&2; exit 1
else
    rc=$?
    printf 'pipeline_status=%s\n' "$rc"
fi
cat scratch/partial.txt
```

Expected:

```text
1
2
10
pipeline_status=7
2 3
```

Global sorting has to establish the correct order, not merely emit whichever row arrives next. GNU sort can write sorted runs to temporary storage and merge them; File 38 covers controls and verification. The second pipeline emitted a plausible total even though its producer failed. Do not publish it. The demonstration intentionally leaves the partial file in scratch as evidence; it is not a valid report. File 36 expands this failure model. [S4, S7]

## 7. Bounded performance observation: measure, do not guess

### 7.1 Measurement protocol

Use the same input, locale, target output and comparison oracle for each pair. Generate once; do not include fixture generation in one timed operation but exclude it from another. Do not flush system caches or change kernel settings. Record command versions, bytes, record counts, target command, measurement flags, exit status and metric units. Run in sequence, not concurrently. A single run is illustrative; repeat 3–5 times in fresh output paths for learning, report spread, and state cache/order effects. Small times near zero are below useful resolution. No performance claims for production.

GNU `/usr/bin/time -f` formats statistics; `-o` separates the measurement file from target stdout. `%M` gives peak resident-set size (on Linux, KiB); `%e` elapsed seconds, `%U` user CPU seconds and `%S` system CPU seconds. The shell's `time` keyword differs. Here `timeout` wraps each measured single command; only that command's measurement is interpreted, not the pipeline's aggregate memory. Successful command completion and equal outputs are separate requirements. [S5, S6]

### B07 — Compare slurp and reducer on identical JSONL

```bash
if [[ ! -x /usr/bin/time ]]; then
    printf 'GNU time unavailable: measurement pending\n'
else
    for n in 1000 50000; do
        f="input/bench-$n.jsonl"
        printf '{"rows":%s,"total":%s}\n' "$n" "$n" > "scratch/expected-$n.json"
        timeout 10s /usr/bin/time -f 'rss_kib=%M elapsed_s=%e user_s=%U sys_s=%S' -o "scratch/slurp-$n.time" \
            jq -c -s '{rows:length,total:(map(.value)|add)}' "$f" > "output/slurp-$n.json"
        timeout 10s /usr/bin/time -f 'rss_kib=%M elapsed_s=%e user_s=%U sys_s=%S' -o "scratch/reduce-$n.time" \
            jq -nc 'reduce inputs as $r ({rows:0,total:0}; .rows+=1|.total+=$r.value)' "$f" > "output/reduce-$n.json"
        cmp "scratch/expected-$n.json" "output/slurp-$n.json"
        cmp "scratch/expected-$n.json" "output/reduce-$n.json"
        printf 'rows=%s bytes=%s both_outputs_verified\n' "$n" "$(wc -c < "$f")"
    done
fi
```

Expected for the supplied fixture with GNU time available:

```text
rows=1000 bytes=29000 both_outputs_verified
rows=50000 bytes=1450000 both_outputs_verified
```

Each JSONL record has 29 bytes including LF; verify with `wc -c`. Read `scratch/slurp-1000.time`, `scratch/reduce-1000.time` and their 50000 counterparts. The actual numbers vary; no exact timing or RSS expectation is imposed. These commands deliberately compare two implementations of the same result. `map(.value)` adds temporary state to the slurp example, so do not attribute all difference solely to parser memory. A reducer may use more CPU for per-record object updates; memory and elapsed time are different objectives.

### B08 — Isolate key-cardinality impact

```bash
if [[ ! -x /usr/bin/time ]]; then
    printf 'GNU time unavailable: measurement pending\n'
else
    for kind in low high; do
        f="input/$kind-keys.tsv"
        timeout 10s /usr/bin/time -f 'rss_kib=%M elapsed_s=%e user_s=%U sys_s=%S' -o "scratch/$kind.time" \
            awk -F '\t' '{a[$1]++;n++;s+=$2} END{for(k in a)g++;printf "%d %d %.0f\n",n,g,s}' "$f" > "output/$kind.txt"
    done
    printf '20000 4 20000\n' > scratch/low.expected
    printf '20000 20000 20000\n' > scratch/high.expected
    cmp scratch/low.expected output/low.txt
    cmp scratch/high.expected output/high.txt
    printf 'low_keys: '; cat output/low.txt
    printf 'high_keys: '; cat output/high.txt
    printf 'bytes=%s,%s\n' "$(wc -c < input/low-keys.tsv)" "$(wc -c < input/high-keys.tsv)"
fi
```

Expected:

```text
low_keys: 20000 4 20000
high_keys: 20000 20000 20000
bytes=180000,180000
```

Read `scratch/low.time` and `scratch/high.time`. The key strings have equal length; cardinality is the intended differing variable. Both datasets have the same byte size and sum. In a small process the baseline can dominate, so even a near-identical RSS reading is not a contradiction of O(K) state. Key-count limits and key-length limits are independent controls. No claimed memory savings unless observed in the measurement table in §11.

## 8. Integrated mini-project: bounded streaming transaction summary

### 8.1 Problem and contract

Build a local summary of transaction amounts by group, using simple headerless TSV. This is a miniature, synthetic precursor to the module's ETL project, not a production ETL platform. No real financial records. The value is a small nonnegative integer unit; for actual money use an explicitly declared integer minor-unit contract and appropriate exact arithmetic.

| Field / limit | Policy |
|---|---|
| Input path | Known regular file in trusted private `input/`; no symlink; single writer |
| Format | ASCII subset, exactly two tab-separated fields, LF terminator required for every row, no header |
| Group | Lowercase ASCII letter followed by up to 15 lowercase ASCII letters/digits/underscores |
| Value | Canonical decimal integer 0–9999; no sign, leading zeros, empty or fractions |
| Source size | 1–65,536 bytes, preflight before parsing |
| Records | 1–1,000, each <=64 bytes excluding LF |
| Distinct keys | 1–8; reject a new ninth key, do not silently drop it |
| Output | Sorted TSV: group, count, integer sum; no header |
| Numeric bound | Total <= 1,000 × 9,999 = 9,999,000, exactly representable in the tested AWK |
| Failure | Stop publication on any invalid row, wrong oracle, tool failure, or existing destination |

This contract intentionally rejects empty files, missing final LF, CRLF and otherwise legitimate formats. Those are local policy decisions, not universal TSV validity rules. It keeps the key table bounded while still reading every row. Only the current record and up to eight aggregate entries are needed by AWK. The post-aggregation sort receives at most eight rows. The source byte cap also bounds allocation before the record check; a line-length check after reading a huge record would be too late without the earlier size limit.

### 8.2 Independent oracle

For `input/events.tsv`, manually calculate east count 2, sum 15; west count 2, sum 8. Total counts 4, total value 23. For `input/zero.tsv`, a count 1, sum 0. The fixture `input/golden.tsv` was written from these hand calculations, not from the aggregation algorithm. The project requires a trusted independently created oracle, which is appropriate for a learning test; real pipelines need broader independently justified acceptance criteria. A matching oracle is not proof of general semantic correctness.

### B09 — Implement the bounded pipeline

```bash
cat > scripts/summarize.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
umask 077
[[ $(id -u) -ne 0 ]] || exit 2
[[ $# -eq 3 ]] || exit 2
src=$1; oracle=$2; dest=$3
# Accept only fixed-layout paths within an authorized private workspace.
[[ $src =~ ^input/[a-z0-9-]+\.tsv$ && $oracle =~ ^input/[a-z0-9-]+\.tsv$ && $dest =~ ^output/[a-z0-9-]+\.tsv$ ]] || exit 2
[[ -d input && ! -L input && -d output && ! -L output ]] || exit 2
[[ -f $src && ! -L $src && -f $oracle && ! -L $oracle ]] || exit 2
[[ ! -e $dest && ! -L $dest ]] || exit 5
bytes=$(wc -c < "$src") || exit 2
[[ $bytes -ge 1 && $bytes -le 65536 ]] || exit 2
# The ASCII byte 10 is LF. Check the last byte without relying on command substitution to preserve LF.
last=$(tail -c 1 -- "$src" | od -An -tu1 | tr -d '[:space:]') || exit 2
[[ $last == 10 ]] || exit 2
stage=$(mktemp output/.summary.XXXXXX) || exit 2
trap 'rm -f -- "$stage"' EXIT
if ! timeout 10s awk -F '\t' '
    NR>1000 || length($0)>64 || NF!=2 ||
      $1 !~ /^[a-z][a-z0-9_]*$/ || length($1)>16 ||
      $2 !~ /^(0|[1-9][0-9]*)$/ || length($2)>4 {bad=1;next}
    !($1 in n) {if(k>=8){bad=1;next};k++}
    {n[$1]++;s[$1]+=$2}
    END{if(bad || NR==0)exit 2;for(g in n)printf "%s\t%d\t%.0f\n",g,n[g],s[g]}
' "$src" | sort > "$stage"; then
    printf 'rejected input or processing failure\n' >&2
    exit 3
fi
if ! cmp -s -- "$oracle" "$stage"; then
    printf 'independent output mismatch\n' >&2
    exit 4
fi
# Same-filesystem, no-clobber hard link from completed stage to final file.
# Trusted private directory, single writer; no crash durability claim.
if ! ln -T -- "$stage" "$dest"; then exit 5; fi
SCRIPT
bash scripts/summarize.sh input/events.tsv input/golden.tsv output/summary.tsv
cmp input/golden.tsv output/summary.tsv
bash scripts/summarize.sh input/zero.tsv input/zero-golden.tsv output/zero-summary.tsv
cmp input/zero-golden.tsv output/zero-summary.tsv
cat output/summary.tsv output/zero-summary.tsv
```

Expected (tabs):

```text
east	2	15
west	2	8
a	1	0
```

The `!` wraps the entire pipeline with `pipefail` active. The AWK program validates before updating state, remembers invalidity and returns nonzero without printing group totals if any invalid row occurred. The fixed byte cap prevents unbounded reads of a private immutable source; it is not protection against concurrent changes or an attacker-writable directory. A successful `cmp` verifies exact report bytes. [S9, S10] `ln -T` is GNU-specific, fails for existing output names without overwrite, and requires suitable filesystem hard-link support. Stage and destination are in the same directory. Cleanup removes only the temporary name; a published hard link retains the file data. No promise of power-loss durability, crash cleanup or multi-file transactions. File 37 teaches rename-based replacement separately. If the platform does not support the mechanism, stop and mark that exercise pending rather than remove safeguards.

### B10 — Test invalid inputs, output mismatch, collision and unchanged inputs

```bash
sha256sum output/summary.tsv > scratch/published.sha256
for name in too-many-keys bad-number extra-field leading-zero negative out-of-range missing blank bad-key nul crlf no-final-lf empty too-many-rows long-line too-many-bytes; do
    if bash scripts/summarize.sh "input/$name.tsv" input/golden.tsv "output/reject-$name.tsv" > scratch/reject.out 2> scratch/reject.err; then
        printf 'unexpected acceptance: %s\n' "$name" >&2; exit 1
    else
        rc=$?
        case $name in crlf) expected=3;; no-final-lf|empty|too-many-bytes) expected=2;; *) expected=3;; esac
        [[ $rc -eq $expected ]] || exit 1
    fi
    [[ ! -e output/reject-$name.tsv && ! -L output/reject-$name.tsv ]] || exit 1
    printf 'rejected %s\n' "$name"
done
if bash scripts/summarize.sh input/events.tsv input/wrong-golden.tsv output/wrong.tsv 2> scratch/wrong.err; then
    exit 1
else
    [[ $? -eq 4 ]] || exit 1
fi
[[ ! -e output/wrong.tsv ]] || exit 1
if bash scripts/summarize.sh input/events.tsv input/golden.tsv output/summary.tsv 2> scratch/collision.err; then
    exit 1
else
    [[ $? -eq 5 ]] || exit 1
fi
sha256sum -c scratch/published.sha256 > scratch/published-check.txt
sha256sum -c scratch/original.sha256 > scratch/input-check.txt
leftovers=$(find output -maxdepth 1 -name '.summary.*' -print) || exit 1
[[ -z $leftovers ]] || exit 1
printf 'wrong oracle and collision rejected; original and published checksums unchanged; no staged leftovers\n'
```

Expected: sixteen `rejected NAME` lines in the given order, then the final confirmation line. The `find` status is checked separately from its empty result. The test deliberately uses a wrong oracle to prove that a successful aggregation cannot bypass output verification. The preserved published report is verified after failures. A failure due to missing tooling or permission is different from invalid data; interpret the diagnostic and status before deciding recovery.

### 8.3 Extend independently (do not copy the oracle from the script)

Create a fresh private fixture with eight keys, exactly 1,000 rows, values at 0 and 9999, and one key repeated. Predict totals first. Generate one new oracle by a separate manual calculation (e.g. repeated value patterns). Test the ninth key, row 1001, one malformed value in the last record and a valid zero. Test a valid source with a changed row ordering, using a fresh destination and equivalent oracle. The independent exercise has not been performed by the learner. Do not use large real data to force an out-of-memory event.

## 9. Engineering decisions, troubleshooting and industry relevance

| Symptom | Investigation | Safe response |
|---|---|---|
| Memory grows despite a pipe | Identify each stage and retained arrays, key sets, parser values | Reduce retained state; bound cardinality, record and input size |
| One record consumes excessive memory | Inspect framing and record-size contract on a bounded sample | Reject or use an appropriate incremental parser; preflight byte limits |
| jq reducer grows with input | Inspect accumulator for arrays or ever-growing objects | Keep only needed counters or use approved disk-backed state |
| Unexpected first record missing | Inspect `jq inputs` with/without `-n` | Make input consumption explicit and verify count |
| Slurp fails but reducer succeeds | Confirm identical semantics, document limits and compare outputs | Use reducer if correct; do not just retry with more RAM |
| No output for a long time | Check bounded runtime, buffering, EOF requirement, producer status | Diagnose each stage; do not equate silence with deadlock |
| Numeric total looks wrong | Validate types, range, empty case, precision and expected totals | Reject invalid values; use exact arithmetic appropriate to contract |
| Temp storage grows | Check `df`, scratch scope, sort input and outputs | Stop under budget; defer tuning to File 38 |
| Timing report missing | Check actual executable, command status, timeout and output paths | Mark measurement pending; do not invent statistics |
| Successful status but incorrect report | Compare independent expected outputs and counts | Discard staged output, correct logic and retest |
| Existing output or symlink | Check path and ownership without following untrusted target | Stop; use a fresh authorized destination |

### 9.1 When to choose which approach

- **Streaming:** simple counts, filters, sums, min/max, format-aware record projection, bounded per-group statistics. Good when one pass and limited state suffice. Trade-off: some operations cannot revisit input; error may be detected late.
- **Full materialization:** small validated configurations or bounded arrays where readability and global operations outweigh memory cost. Trade-off: larger memory, latency to first output and potential allocation failure.
- **External storage / sorted streaming:** exact high-cardinality grouping, global ordering, larger-than-memory datasets. Trade-off: disk, I/O, temporary-file lifecycle and sorting cost. Do not invent a fixed disk multiplier; File 38 covers measurement and controls.
- **Approximate aggregation:** possible in later engineering disciplines when exact answers are not required and error bounds are explicitly accepted. Do not substitute approximate distinct counts for an exact project requirement.

### 9.2 Applied scenarios

| Engineering discipline | Example decision |
|---|---|
| Software/backend | Count validated HTTP log statuses incrementally; do not store full request payloads |
| Data engineering | Stream simple TSV aggregates; select parser for multiline CSV; spill/sort for unbounded keys |
| DevOps/SRE/platform | Analyze bounded compressed log streams; distinguish decompressed bytes and output correctness |
| ML/MLOps | Compute label distribution and dataset counts without loading full training data; bound vocabulary/key state |
| GenAI/agentic engineering | Aggregate sanitized inference events by small service or error-category set, not raw prompts or every request ID |
| AI infrastructure/cloud | Estimate memory and scratch requirements before scheduling a workload; measure locally before paying for compute |

This is foundational local Linux processing. It does not implement distributed streaming, windowing, stream joins across services, exactly-once processing, data orchestration or model training. Those have separate ownership later.

### 9.3 Evidence and cleanup

Record source path/contract, byte and record count, maximum intended record length, cardinality policy, exact command, tool versions, locale, expected vs actual output, status, timing metrics, input hashes, failure cases and unresolved limitations. Use synthetic data only; do not include real credentials, user text, tokens, or raw rejected payloads. Preserve diagnostic reason without exposing contents. `sha256sum` checks byte identity against a trusted baseline, not semantic accuracy. After reviewing, retain required sanitized evidence, exit the lab shell, and remove only the unique owned sandbox using the approved stage cleanup procedure; no wildcard deletion or host filesystem changes. No recovery by overwriting the raw file.

## 10. Assessment and mastery gate

Answer before executing; use manuals afterward. These questions require explanation, not merely a command name.

1. Does a bounded kernel pipe imply bounded consumer memory? Draw the three buffer/state locations.
2. Calculate the sum of 1 through 2000, and explain what is retained.
3. For 2,000,000 records of 80 bytes including LF, calculate MB and MiB.
4. At an assumed 320 bytes per group, estimate state for 5,000 and 50,000 keys; explain what is not included.
5. Why may `jq -c '.[]'` on a single large array still load that array? How does JSONL differ?
6. Write a reducer that counts only valid records under a declared schema; what failure policy prevents silent dropping?
7. Why can `reduce inputs as $x ([]; .+[$x])` be memory intensive?
8. Interpret an RSS measurement of 12,000 KiB. Is this the whole pipeline's RAM use? What about shared pages?
9. Why is `wc -l` not necessarily the logical record count of CSV? What happens for an unterminated final line?
10. Choose a design for exact counts over a million unique IDs under a 100 MiB memory budget; explain trade-offs without running the workload.
11. Explain why the wrong-oracle test and existing-destination test are separate.
12. Predict what happens when the ninth new key appears, followed by more valid rows, and why the pipeline must reject the entire run.

### Answer cues (consult only after independent attempt)

1. No; producer buffers, kernel pipe and consumer state are separate. 2. 2000×2001/2 = 2,001,000; two counters plus record/parser state. 3. 160 MB ≈152.59 MiB. 4. 1,600,000 B (1.6 MB) and 16,000,000 B (16 MB); excludes baseline, buffers, allocator overhead and key-size variability. 5. A single parsed JSON array is a complete value; JSONL has separate framed values. 6. Validate every record and fail explicitly on invalid data, reconcile counts; exact filter depends on contract. 7. It retains all values. 8. About 11.72 MiB peak resident process memory; not a combined process-group measure. 9. Embedded newline can split a logical row; last unterminated line contributes no LF. 10. Use bounded external sort/merge or approved disk-backed exact set; budget I/O and storage, verify results; do not use a naive in-memory set. 11. Semantic output and safe destination are distinct gates. 12. `bad` is set and END exits without emitting report, even if later rows are valid.

### Independent practical assessment

Use the independent fixture described in §8.3, compare a two-counter reducer and a materialized approach on a small equivalent JSONL dataset, document predicted state scaling and actual measurement if available, inject a malformed last row and prove no publication. Defend tool selection, numeric range, limits, output oracle and pipeline statuses without AI assistance; manuals permitted. Do not advance on an unresolved correctness or safety failure.

| Criterion | Points |
|---|---:|
| Explain pipe, buffers, memory and record framing | 20 |
| Correct calculations and algorithm choice | 20 |
| Independent working command composition and verification | 25 |
| Negative tests, preservation and bounded execution | 25 |
| Evidence quality and interpretation | 10 |

Proposed gate: at least 80/100, at least 70% in each category, all safety/correctness checks passed; missing required live evidence remains pending. Authoring tests do not demonstrate learner mastery. Revisit weak points and repeat with a fresh input before proceeding. No module-wide assessment or project is declared completed.


## 11. Authoring execution evidence and calculation review

Reference environment: Debian GNU/Linux 13.3 (trixie), Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4 (20250131), jq executable reports 1.7 (Debian package 1.7.1-6+deb13u1), GNU time Debian package 1.9-0.2. `time --version` reported UNKNOWN, so package metadata is used. The harness dropped privileges to UID 65534, used a fresh private directory, restricted environment/PATH, LC_ALL=C, Bash no startup profiles and `-euo pipefail`; individual blocks capped at 35 seconds externally and measured commands at 10 seconds. No installation, network access or host configuration changes during execution. These are controlled authoring tests, not execution on the learner machine.

### 11.1 Actual measurement observations (one run per command)

| Operation | Records | Keys | Input bytes | Peak RSS (KiB) | Elapsed (s) | User (s) | System (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| slurp-1000 | 1,000 | 4 | 29,000 | 1,792 | 0.00 | 0.00 | 0.00 |
| reduce-1000 | 1,000 | 4 | 29,000 | 1,920 | 0.01 | 0.01 | 0.00 |
| slurp-50000 | 50,000 | 4 | 1,450,000 | 31,156 | 0.08 | 0.06 | 0.02 |
| reduce-50000 | 50,000 | 4 | 1,450,000 | 1,920 | 0.38 | 0.37 | 0.00 |
| low | 20,000 | 4 | 180,000 | 1,152 | 0.00 | 0.00 | 0.00 |
| high | 20,000 | 20,000 | 180,000 | 2,944 | 0.00 | 0.00 | 0.00 |

All six timed outputs matched independent expected bytes. For the 50,000-row case the observed reducer had lower peak RSS but greater elapsed time. For 20,000 rows the high-cardinality AWK case had larger peak RSS than the low-cardinality case. The small-case measurements are dominated by baseline and timer resolution; no fitted complexity, repeated-run distribution, cross-machine inference or whole-pipeline memory claim. These observed numbers belong only to this single reference run. The 256-byte-per-key examples in §3 are hypothetical estimates, not derived from these readings.

### 11.2 Test evidence

| Block | Status | Actual result summary |
|---|---|---|
| B01 | PASS | 27 fixtures created |
| B02 | PASS | 1000 500500 |
| B03 | PASS | two exact groups; 4 vs 20000 keys |
| B04 | PASS | two equivalent totals; array retention and groups |
| B05 | PASS | path events; framing rejected; sum 3 |
| B06 | PASS | sorted result; producer status 7 despite partial total |
| B07 | PASS | two dataset sizes, four outputs matched |
| B08 | PASS | equal size, distinct keys and two outputs matched |
| B09 | PASS | two project reports matched |
| B10 | PASS | 16 rejections, wrong oracle, collision, checksums, cleanup |

All 10 Bash blocks passed syntax checks and actual exit-status, exact stdout and empty stderr checks (expected failures redirected into scratch). The source fixture hash manifest verified 27/27 original fixture files. Independent golden comparisons: 4 jq timed outputs, 2 AWK timed outputs, 2 project reports = 8/8. Additional authoring checks (not extra learner code blocks): five passed — exact maximum 1,000 rows/8 keys/9999 value, reordered rows, source symlink, dangling destination symlink, existing destination directory. The original 27 fixture hashes and prior report were checked again after these five tests. The 16 invalid-input cases and two separate failure cases (wrong oracle and existing file) passed. Mathematical checks recalculated 500500, 2,001,000, 9,999,000, 1,249,875, raw MB/MiB and state estimates. The 15 previously generated lessons (20–34) matched their pre-generation SHA-256 digests. No earlier files changed.

### 11.3 Correction and re-review
The final review expanded the required utility list, escaped jq pipe characters in the Markdown command-reference table, added authoritative timeout/link references, and explicitly separated the single-command measurement from pipeline-wide memory. These documentation-only corrections did not alter any runnable Bash block. The exact executable blocks were rechecked against the recorded results; no unresolved mismatch in the tested outputs. Additional boundary and path checks were performed to strengthen the contract. Native-platform equivalence, exhaustive malformed-input testing, system-wide profiling and repeat-run statistics are not established.

## 12. Authoritative source register
Consulted 2026-12-06; documentation describes supported interfaces and constraints, and actual behavior is separately checked above. Version differences remain possible.

- **[S1] [Linux pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)** — capacity, byte framing, blocking, EOF.
- **[S2] [POSIX awk(1p)](https://man7.org/linux/man-pages/man1/awk.1p.html)** — records, associative arrays, pattern-action rules.
- **[S3] [jq 1.7 manual](https://jqlang.org/manual/v1.7/)** — slurp, raw input, inputs, reduce, streaming path events.
- **[S4] [GNU sort(1) manual](https://man7.org/linux/man-pages/man1/sort.1.html)** — ordering, buffer and temporary-directory options.
- **[S5] [time(1) Linux manual](https://man7.org/linux/man-pages/man1/time.1.html)** — elapsed time, CPU and maximum RSS.
- **[S6] [Linux getrusage(2)](https://man7.org/linux/man-pages/man2/getrusage.2.html)** — Linux resource metrics and maximum RSS units.
- **[S7] [Bash(1) manual](https://man7.org/linux/man-pages/man1/bash.1.html)** — pipeline status and pipefail.
- **[S8] [JSON Lines format](https://jsonlines.org/)** — one value per line, UTF-8 and terminators.
- **[S9] [GNU timeout(1)](https://man7.org/linux/man-pages/man1/timeout.1.html)** — time limits and status; not full isolation.
- **[S10] [GNU ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html)** — no-clobber default and -T.
- **[S11] [Debian trixie GNU time manual](https://manpages.debian.org/trixie/time/time.1.en.html)** — -o, -f and resource metric format.

Cross-checks: GNU time documentation and Linux resource accounting plus actual local readings; jq manual and JSON Lines contract plus live raw/normal parser tests; POSIX AWK semantics plus actual mawk behavior; pipe(7) plus Bash manual and failure test. The direct GNU AWK arrays, GNU sort invocation, GNU time manual and mawk man7 retrievals failed, so alternate manuals and installed execution evidence were used. No claim that every sentence has two independently complete sources or that all platform-specific behavior is verified.

## 13. Mandatory quality assurance register
The 76 roadmap-level criteria are retained as a traceable register. For this single lesson, Reused/Deferred means the criterion is owned by another file and is not approved by this review. Bounded pass denotes concrete evidence, Addressed denotes reviewed teaching coverage, Conditional denotes unresolved verification.

| # | Original criterion | Review status | Basis / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Single-topic adaptation; freeze limits below |
| 2 | Curriculum alignment | Conditional | Exact available subtree; upstream revision missing |
| 3 | Project tree coverage | Structural pass | 59-file subtree matched; only File 35 generated |
| 4 | Topic completeness | Addressed | Roadmap File 35 requirements covered in §§1–10 |
| 5 | Technical accuracy | Bounded pass | 10 runnable blocks and documented limitations |
| 6 | Source verification | Conditional | 11 sources, alternate retrievals; exhaustive review pending |
| 7 | Learning sequence | Addressed | Mental model to labs and independent assessment |
| 8 | Beginner accessibility | Addressed | Definitions, trace tables, examples |
| 9 | Technical depth | Addressed | State growth, buffering, measurement and trade-offs |
| 10 | Text and binary data accuracy | Reused | Files 01–03; byte/record distinction here |
| 11 | Character encoding accuracy | Reused | Files 22–25; ASCII/JSONL contract |
| 12 | Data-volume calculation accuracy | Bounded pass | §3 and §11 arithmetic |
| 13 | Large-file inspection | Reused | File 03; bounded input and preview limits |
| 14 | Grep accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 15 | Regular expression accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 16 | Shell quoting accuracy | Bounded pass | Quoted paths and Bash tests |
| 17 | Ripgrep accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 18 | Field-extraction accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 19 | Dataset combination accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 20 | Sorting accuracy | Bounded pass | Numeric order, deterministic group report; File 38 deepens |
| 21 | Locale-dependent behavior | Bounded pass | LC_ALL=C fixed |
| 22 | Deduplication accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 23 | Character transformation | Reused | Owned by earlier topic; not independently reapproved here |
| 24 | Sed accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 25 | Safe file editing | Bounded pass | No input overwrite, fresh destinations |
| 26 | AWK processing accuracy | Bounded pass | Record-level AWK tests |
| 27 | AWK transformation accuracy | Bounded pass | Field validation, bounded state |
| 28 | Aggregation accuracy | Bounded pass | Manual totals and eight output comparisons |
| 29 | Bulk-processing accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 30 | Filename-handling safety | Addressed | Private fixed paths; no arbitrary filename parsing |
| 31 | Stream splitting and formatting | Reused | Files 20–21; bounded pipes distinguished |
| 32 | Binary inspection accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 33 | Encoding-conversion accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 34 | Base64 accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 35 | Line-ending normalization | Reused | Owned by earlier topic; not independently reapproved here |
| 36 | CSV and TSV accuracy | Addressed | Declared TSV grammar; CSV parser caveat |
| 37 | Structured CSV parsing | Reused | Owned by earlier topic; not independently reapproved here |
| 38 | JSON format accuracy | Reused | File 28; JSON value vs record |
| 39 | Jq processing accuracy | Bounded pass | jq slurp/reduce/path tests |
| 40 | JSONL processing accuracy | Bounded pass | Raw line framing test; strict parsing caveat |
| 41 | YAML processing accuracy | Reused | Owned by earlier topic; not independently reapproved here |
| 42 | Yq implementation compatibility | Reused | Owned by earlier topic; not independently reapproved here |
| 43 | Compressed-stream processing | Reused | File 32; decompressed size awareness |
| 44 | Log-processing accuracy | Reused | File 33; low-cardinality log examples |
| 45 | Data-validation accuracy | Bounded pass | 16 invalid cases and boundary tests |
| 46 | Data-transformation correctness | Bounded pass | Exact reports and wrong-oracle rejection |
| 47 | Streaming and memory behavior | Bounded pass | Six measurements; O(K) analysis; no universal memory guarantee |
| 48 | Pipeline failure handling | Bounded pass | Late producer failure and pipefail; File 36 deepens |
| 49 | Safe output publication | Bounded pass | Private no-clobber link; File 37 owns rename |
| 50 | Idempotency and reproducibility | Bounded pass | Reordered report equivalent; not general idempotency |
| 51 | Large-data processing | Addressed | External sort concept; modest workload; File 38 owns tuning |
| 52 | Data provenance accuracy | Reused | Evidence template; File 39 owns provenance |
| 53 | Data-integrity verification | Bounded pass | 27 fixture checksums and eight golden comparisons |
| 54 | ETL project accuracy | Addressed | Bounded TSV precursor; full ETL project deferred |
| 55 | ML dataset profiling | Addressed | Label counts scenario; full profiling project deferred |
| 56 | AI inference log-analysis project | Addressed | Sanitized category summary scenario; full project deferred |
| 57 | Command and pipeline verification | Bounded pass | 10 syntax + exact-output checks |
| 58 | Platform compatibility | Conditional | One Linux environment; compatibility not exhaustively tested |
| 59 | Troubleshooting methodology | Addressed | Diagnostic table §9 |
| 60 | Evidence integrity | Bounded pass | Actual measurements separate from estimates |
| 61 | Practical applicability | Addressed | Practical mini-project and independent work |
| 62 | Practical safety and accessibility | Conditional | Non-root private lab; full isolation pending |
| 63 | Data protection | Bounded pass | Original hashes, collision and symlink checks |
| 64 | Security and privacy | Addressed | Synthetic, bounded, private and sanitized |
| 65 | Redaction correctness | Reused | Owned by earlier topic; not independently reapproved here |
| 66 | Resource and cost awareness | Bounded pass | Modest workloads and six actual measurements |
| 67 | Laboratory coverage | Deferred | Lab 07/08 handoff; not completed |
| 68 | Practical project coverage | Addressed | Mini-project tested; full projects deferred |
| 69 | Supporting document coverage | Deferred | Support documents scheduled separately |
| 70 | Prerequisite management | Conditional | Entry diagnostics; upstream revision missing |
| 71 | Scope management | Addressed | No duplicate advanced profiling or sort tuning |
| 72 | Learning outcomes | Addressed | Explicit outcomes §1 |
| 73 | Assessment coverage | Addressed | 12 questions, independent practical and rubric |
| 74 | Industry relevance | Addressed | Industry applications §9 |
| 75 | Structural consistency | Structural pass | Exact filename and placement |
| 76 | Objective fulfillment | Conditional | Reviewed candidate, not frozen |

**Finalization and freeze status:** Version 1.0 is a reviewed candidate. Unconditional freeze withheld because the exact named upstream revision, exhaustive multi-source verification, utility/platform compatibility, full resource isolation and comprehensive repeated/large-scale performance evaluation are outstanding. The original module roadmap itself remains conditional. The synthetic fixtures, workload sizes, restricted TSV contract, no-clobber publication mechanism, assessment rubric and single-run measurement design were authored for this lesson. No learner mastery, module lab completion or production readiness is claimed. Prior freeze blockers remain unchanged; modify only with explicit authorization and versioned re-review.

**Next scheduled file (36/59), subject to outstanding freeze requirements:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`. Generate only on request.
