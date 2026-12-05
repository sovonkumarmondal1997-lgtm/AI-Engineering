# 30 — jq Grouping, Aggregation and JSONL Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `30-jq-grouping-aggregation-and-jsonl-processing.md`  
**Scheduled position:** 30/59 (30th of 39 numbered lessons)  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested duration:** 2–4 hours plus independent practice (estimate).

## 1. Curriculum context and learning contract

This lesson expands the File 30 specification in `03-Linux-Text-and-Data-Processing(2).md` using `Pasted text(20261204-222516).txt`. The complete 59-file, 12-child-directory subtree matches the prompt and the available `Computer_Fundamentals(20261204-222049).md` after stripping parent indentation. The original `Computer_Fundamentals(2).md` reference named in the prompt remains unavailable; this is not verification of that exact revision. No prior lesson is changed. Synthetic data, contracts, resource limits and rubrics here are newly authored. Prior freeze limitations carry forward.

```text
03-Linux-Text-and-Data-Processing/
└── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
    ├── 28-jq-json-types-selectors-and-pretty-printing.md
    ├── 29-jq-filter-map-select-and-object-construction.md
    ├── 30-jq-grouping-aggregation-and-jsonl-processing.md  <-- current
    └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Admission and prerequisites

| Reuse | Diagnostic |
|---|---|
| Stage 0 data representation, processes and memory | Distinguish byte, character, record and process memory. |
| Module 00 safety; Module 01 Bash | Explain quoting, standard streams, redirection, status and pipefail. |
| Module 02 file integrity | Explain what `cmp` and a trusted hash can and cannot establish. |
| Files 01–03, 15–17 | Explain physical LF count, AWK grouping, counts and sums. |
| Files 22–25 | Recognize malformed UTF-8, LF, CRLF and BOM. |
| Files 26–29 | Distinguish structured parsing from delimiter splitting; trace jq filters, types and projection. |

Revisit failed prerequisites first. File 31 owns YAML; File 33 owns log timestamp/request interpretation; Files 34–39 own deeper validation, resource measurement, failure propagation, publication and provenance. Lab 06 and Project 03 reuse today's framing and aggregation evidence. Do not introduce distributed streaming engines, SQL, model inference internals or Python programming as prerequisites. A supplied standard-library verification helper is an executable oracle, not a programming lesson.

### 1.2 Learning outcomes

By the end, independently explain grouping keys, event grain, count/sum/min/max/mean, array versus record stream, strict line framing, retained state, numeric bounds and valid empty-result policies. Predict and verify grouping and reducer output; detect malformed lines, duplicate keys, missing properties, wrong types and late failures. Demonstrate complete input validation, exact output reconciliation, input immutability and rejection without publication.

Learning sequence: theory → hand calculation → B01–B07 demonstrations → B08–B11 integrated project → independent tasks → mastery review. Do not proceed on copied results alone.

## 2. Grouping and aggregation: what, why and how

A group is a collection of records sharing an explicitly chosen key. Aggregation summarizes records in a group. Consider a synthetic service returning one event per processing attempt. The ID may repeat because attempts can refer to the same request. Counting events is not counting unique requests.

| Event | ID | Level | Latency (ms) |
|---:|---|---|---:|
| 1 | r1 | INFO | 100 |
| 2 | r2 | ERROR | 200 |
| 3 | r2 | ERROR | 300 |
| 4 | r3 | INFO | 0 |

For the ERROR group, count = 2, sum = 200 + 300 = 500 ms, minimum = 200 ms, maximum = 300 ms, mean = 500/2 = 250 ms. INFO: count 2, sum 100 ms, min 0, max 100, mean 50 ms. Overall count = 4, sum = 600 ms, mean = 150 ms. Error event proportion = 2/4 = 0.5 = 50%. Unique IDs = 3, not 4; no claim about user failure rate. Zero latency is allowed by this synthetic contract; missing latency is not zero.

```text
validated records          partition by key          summarize
r1 INFO 100 ────────┐
r2 ERROR 200 ───┐   ├── INFO  [100, 0]    ── count 2, sum 100
r2 ERROR 300 ───┤   │
r3 INFO 0 ──────│───┘
                └────── ERROR [200, 300] ── count 2, sum 500
                                              |
                                      reconcile totals
```

A grouping key defines the granularity of the result. Grouping by level gives one group per distinct level. Grouping by `[.level,.id]` produces a composite key. Missing keys and explicit null can collapse together if `.level` alone is used; check presence and type before grouping. Mixed-type keys are distinct, e.g. numeric `1` vs string `"1"`. `unique_by(.id)` removes repeated keys and is not an event aggregation; it may discard meaningful attempts.

### 2.1 jq operations and syntax

| Expression | Meaning in this lesson | Caution |
|---|---|---|
| `group_by(.level)` | Partition an input array; order groups by key | Requires an array; materializes groups |
| `map({level:.[0].level,n:length})` | One summary per group | `.` is the current group array |
| `map(.latency_ms) \| add` | Sum values | Validate numbers; `add` on empty array yields null |
| `min`, `max`, `length` | Extrema and count | `length` depends on input type |
| `sort_by(.level)` | Arrange output rows | Not a substitute for validation |
| `reduce EXP as $r (INIT; UPDATE)` | Update accumulator for every emitted record | State can grow with keys or collected data |
| `to_entries` | Convert object to key/value entries | Choose explicit sort for result array |
| `jq -s` | Read all parsed values into an array | Not bounded by pipe buffer |
| `jq -R` | Read physical lines as strings | Does not validate JSON by itself |
| `jq -Rn` | Start once with null; consume lines via `inputs` | `-n` prevents implicit first-record consumption |
| `fromjson` | Decode JSON text inside a string | Parser acceptance is not strict RFC compliance |
| `jq --stream` | Emit structural path/value and end events | Different interface, not one JSONL row per event |

See [S1]. `|` inside the quoted jq program connects jq filters, not shell processes. In `reduce`, the update's `.` is the accumulator, while `$r` is the record. For arithmetic on validated integers, enforce bounds before summation. This lesson limits latency to 1,000,000 ms and events to 1,000, so sum ≤ 1,000,000,000 ms, safely below 2^53. Do not assume arbitrary decimal precision; mean can be nonterminating. Keep numerator and denominator in the canonical report and round only in a presentation view when requested.

### 2.2 Empty groups and correct denominators

`[] | length` yields 0; `[] | add` yields null; choose explicit zero for an empty sum if the contract permits. An average over zero records is undefined; do not divide by zero or publish zero as if it were measured. `group_by` emits only groups that exist. If a report requires zero-count categories, generate them from the declared category universe and represent unavailable means as null. The project below requires at least one event and emits only observed groups. Avoid averaging group averages without weighting them: if group A has 1 event at 100 ms and group B has 3 events at 20 ms each, the overall average is (100+60)/4 = 40 ms, not (100+20)/2 = 60 ms.

## 3. JSON versus JSON Lines

JSON is a structured value syntax. A JSON array containing four objects is one JSON value. JSONL is a text framing convention: UTF-8, no BOM, one valid JSON value per physical line. A blank line is invalid; JSON null is a syntactically valid value, although our event schema rejects it. LF separates records; CRLF is compatible with JSON surrounding whitespace. A final LF is recommended but not required. [S2, S3]

```text
JSON array                       JSONL
[                                {"id":"r1","level":"INFO"}
  {"id":"r1","level":"INFO"},    {"id":"r2","level":"ERROR"}
  {"id":"r2","level":"ERROR"}
]
1 top-level value                2 top-level values, 2 records
```

Do not count physical lines in pretty JSON as records. A JSON string containing escaped `\n` stays on one physical line; a literal unescaped LF inside a string is invalid. A multiline object may be valid JSON but not JSONL. Two objects on one physical line can be parsed by ordinary jq as separate values but violate the framing contract. `jq -c .` makes emitted values compact; it does not prove the original file was valid JSONL. `wc -l` counts LF bytes, so it reports one fewer than the record count if the last record has no LF. Concatenating files whose last record is unterminated may glue two records together. [S1, S3, S6]

### 3.1 Validation layers

```text
bounded regular file
   -> UTF-8 decode and BOM policy
   -> physical line boundary (LF)
   -> exactly one JSON value per line
   -> required keys, types, ranges, domain policy
   -> complete validated record count
   -> aggregate -> independent oracle -> publish
```

Failure at any layer rejects the run under this lesson's policy. Do not skip invalid rows with `fromjson?`, `try ... catch empty`, `select(type=="object")`, or by suppressing stderr. Silent loss changes the denominator. Per-line `fromjson` catches many framing errors, but jq can accept some nonstandard tokens and duplicate object names, and invalid UTF-8 may be replaced (File 28). The independent checker below rejects these cases for the restricted local schema. RFC 8259 recommends unique names for interoperability; the lesson makes uniqueness mandatory as a local policy. Strict JSON syntax alone does not establish the business schema.

### 3.2 Memory and engineering trade-offs

| Approach | State and use |
|---|---|
| `jq -s 'group_by(...)'` | Retains all parsed records and grouped arrays; easy to inspect; bounded small files |
| `jq -R -s 'split("\n") ...'` | Retains all raw text and derived values; useful for roadmap demonstration, not large input |
| `jq -Rn 'reduce (inputs\|fromjson) ...'` | Reads lines incrementally; accumulator grows with distinct keys and retained fields |
| `jq --stream` | Structural path events for large nested JSON values; reconstruction is a separate task |

For N records and K distinct group keys, an all-record grouping retains state proportional to N records (plus grouping/sorting overhead); a reducer retaining fixed fields per key uses state proportional to K, plus current record and parser/runtime buffers. Sorting costs depend on implementation and data; no formal jq complexity or measured RSS is asserted. If K=N, the reducer can still grow linearly. A single enormous record can consume substantial memory. A pipe alone is a byte channel, not a memory cap. [S1, S5]

Worked estimate: 1,000,000 records × 120 bytes = 120,000,000 bytes = 120 MB ≈ 114.44 MiB raw input. At an illustrative 256 bytes of retained state per group, 10,000 groups use 2,560,000 bytes ≈ 2.44 MiB before runtime overhead. These are estimates, not benchmarks; actual object sizes and input buffering vary. Do not run this large workload here. Averages can be maintained with sum and count; exact median/percentiles may require storing values or another algorithm. Do not average partition medians or unweighted means.

## 4. Lab admission and fixture setup

Use a private authorized Linux VM, native Linux or WSL guest-native directory, ordinary user and Bash; no root, no network or package installation during practice. Check `id -u`, `pwd -P`, `df -h .`, `df -i .`, available memory, `command -v jq python3 timeout`, `jq --version`, `python3 --version`. Use trusted distro packages only with authorization if missing. This reference uses jq 1.7, Bash 5.2, GNU Coreutils and CPython 3.13. If jq absent, study predicted outputs and postpone live mastery. If Python absent, use manual oracle for theory; strict project gate remains pending until checker runs. Neither substitute constitutes native verification.

Create a new private sandbox from an approved writable parent (`umask 077; lab=$(mktemp -d ./jq30.XXXXXX) && cd -- "$lab"`); stop if either step fails. Use a dedicated Bash session, no `sudo`, no existing files, no real logs, no shared directory or attacker-controlled paths. Below run blocks B01–B11 in order in that fresh directory. Do not rerun setup in an existing directory. Project input limit 64 KiB per file, per-record ≤4096 bytes including terminator, ≤1,000 rows, allowed group keys INFO/ERROR/WARN, 10 MiB scratch and 8-second test timeout. Keep directory private, single-writer, immutable inputs, no symlinks; inspect paths before writing. `timeout` does not impose a hard memory/disk limit; use appropriate isolated environment for such limits. No real customer data, credentials, raw prompts or sensitive diagnostic output.

### B01 — Setup and known fixtures

```bash
set -euo pipefail
[ "$(id -u)" -ne 0 ] || exit 1
umask 077
export LC_ALL=C
mkdir input output scripts expected
cat > input/events.jsonl <<'EOF'
{"id":"r1","level":"INFO","latency_ms":100}
{"id":"r2","level":"ERROR","latency_ms":200}
{"id":"r2","level":"ERROR","latency_ms":300}
{"id":"r3","level":"INFO","latency_ms":0}
EOF
jq -s . input/events.jsonl > input/events.json
printf '%s' '{"id":"r1","level":"INFO","latency_ms":100}' > input/no-final.jsonl
printf '{"id":"r1","level":"INFO","latency_ms":100}\r\n' > input/crlf.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":100}' '' > input/blank.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":100} {"id":"r2","level":"ERROR","latency_ms":200}' > input/two.jsonl
printf '%s\n' '{' '"id":"r1","level":"INFO","latency_ms":100}' > input/multiline.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":100}' '{broken' > input/late.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","level":"ERROR","latency_ms":100}' > input/duplicate.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":01}' > input/leading-zero.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":NaN}' > input/nan.jsonl
printf '{"id":"r\377","level":"INFO","latency_ms":100}\n' > input/utf8.jsonl
printf '\357\273\277{"id":"r1","level":"INFO","latency_ms":100}\n' > input/bom.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":true}' > input/bool.jsonl
printf '%s\n' '{"id":"r1","level":"INFO"}' > input/missing.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":null}' > input/null-field.jsonl
printf '%s\n' '{"id":"r1","level":"DEBUG","latency_ms":100}' > input/unknown-level.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":-1}' > input/negative.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":1000001}' > input/range.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":1.0}' > input/decimal.jsonl
printf '%s\n' '{"id":"r1","level":"INFO","latency_ms":100,"payload":"SYNTHETIC"}' > input/extra.jsonl
printf '%s\n' 'null' > input/scalar.jsonl
: > input/empty.jsonl
sha256sum input/* > expected/input.sha256
printf 'fixtures ready\n'
```

Expected stdout: `fixtures ready`. Setup writes only new synthetic files. `printf` emits explicit bytes. The three valid JSONL cases are events, no-final and crlf. The JSON array fixture is not JSONL. Input hashes establish preservation of these exact bytes, not semantic truth. The later independent checker reads the original raw JSONL, not jq's serialized copy.

## 5. Guided aggregation and framing demonstrations

### B02 — Observe groups, then compute summaries

```bash
jq -c 'group_by(.level) | map(map(.id))' input/events.json
jq -c 'group_by(.level) | map({level:.[0].level,n:length,total_ms:(map(.latency_ms)|add),min_ms:(map(.latency_ms)|min),max_ms:(map(.latency_ms)|max)})' input/events.json
jq -c '{events:length,unique_ids:(map(.id)|unique|length),total_ms:(map(.latency_ms)|add)}' input/events.json
```

Expected stdout:

```text
[["r2","r2"],["r1","r3"]]
[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]
{"events":4,"unique_ids":3,"total_ms":600}
```

The first filter produces nested groups; `map(map(.id))` reveals membership. Next map constructs one object per group. Count repeated IDs as events. Exact group member ordering above is the observed reference output, not a portability promise. Group keys are sorted; use a declared sort for stable presentation if within-group ordering matters.

### B03 — Means and empty-input policy

```bash
jq -c 'group_by(.level) | map({level:.[0].level,mean_ms:(map(.latency_ms)|add/length)})' input/events.json
jq -nc '[] | {count:length,sum:add,mean:(if length==0 then null else add/length end)}'
jq -nc '[1,1,"1",null] | group_by(.) | map({key:.[0],n:length})'
```

Expected stdout:

```text
[{"level":"ERROR","mean_ms":250},{"level":"INFO","mean_ms":50}]
{"count":0,"sum":null,"mean":null}
[{"key":null,"n":1},{"key":1,"n":2},{"key":"1","n":1}]
```

A string key is not a number. In the first filter `add/length` receives the latency array on both sides. In the empty example, guard division and preserve unavailable values. A zero sum may be appropriate when defined; an unknown mean is not zero.

### B04 — Ordinary jq is not a JSONL framing checker

```bash
jq -s 'length' input/two.jsonl
jq -s 'length' input/multiline.jsonl
jq -s 'length' input/blank.jsonl
lf=$(wc -l < input/no-final.jsonl)
records=$(jq -s 'length' input/no-final.jsonl)
printf 'LF=%s records=%s\n' "$lf" "$records"
printf '%s\n' '{"note":"first\nsecond"}' | jq -c .
```

Expected stdout:

```text
2
1
1
LF=0 records=1
{"note":"first\nsecond"}
```

These successes are intentional counterexamples. Ordinary JSON parsing accepts surrounding whitespace and multiple JSON texts. It doesn't assert one value per physical line. Compact serialization repairs presentation, not the original contract. The escaped newline stays represented by backslash and n in serialized JSON.

### B05 — Physical-line parsing and failure status

```bash
jq -Rc 'fromjson' input/no-final.jsonl
jq -Rc 'fromjson' input/crlf.jsonl
for name in blank two multiline late; do
    if jq -Rc 'fromjson' "input/$name.jsonl" > "output/$name.partial" 2> "output/$name.err"; then
        printf 'unexpected success: %s\n' "$name" >&2; exit 1
    else
        emitted=$(wc -l < "output/$name.partial")
        printf '%s rejected; emitted=%s\n' "$name" "$emitted"
    fi
done
```

Expected stdout:

```text
{"id":"r1","level":"INFO","latency_ms":100}
{"id":"r1","level":"INFO","latency_ms":100}
blank rejected; emitted=1
two rejected; emitted=0
multiline rejected; emitted=0
late rejected; emitted=1
```

The loop checks command status, not exact numeric code (varies with error type/build). These `.partial` files are diagnostic scratch, never valid outputs. In a long stream earlier rows can already be emitted. Do not use `fromjson?` to hide errors. A malformed input after an apparently successful row must invalidate the entire summary.

### B06 — Roadmap bounded slurp example

```bash
jq -R -s -c 'split("\n") | if .[-1]=="" then .[:-1] else . end | map(fromjson) | group_by(.level) | map({level:.[0].level,n:length})' input/events.jsonl
jq -R -s -c 'split("\n") | if .[-1]=="" then .[:-1] else . end | map(fromjson) | group_by(.level) | map({level:.[0].level,n:length})' input/no-final.jsonl
```

Expected stdout:

```text
[{"level":"ERROR","n":2},{"level":"INFO","n":2}]
[{"level":"INFO","n":1}]
```

Split creates an extra empty string after a terminal LF; remove exactly one trailing empty item, not all blanks. A true blank line must remain and fail. This is the roadmap method adapted to our four-event fixture. It is intentionally not the scalable solution and does not independently validate Unicode or schema.

### B07 — Incremental reduction and structural streaming

```bash
jq -Rnc 'reduce (inputs|fromjson) as $r ({}; .[$r.level] += 1) | to_entries | sort_by(.key) | map({level:.key,n:.value})' < input/events.jsonl
jq -Rnc 'reduce (inputs|fromjson) as $r (0; .+$r.latency_ms)' < input/events.jsonl
printf '%s\n' '[{"n":1},{"n":2}]' | jq -c --stream .
```

Expected stdout:

```text
[{"level":"ERROR","n":2},{"level":"INFO","n":2}]
600
[[0,"n"],1]
[[0,"n"]]
[[1,"n"],2]
[[1,"n"]]
[[1]]
```

Here missing accumulator entries start as null and jq arithmetic makes `null + 1` equal to 1. The project uses explicit initialization for clarity. `-n` runs a single top-level reduction, `inputs` reads all lines including the first; omitting `-n` can consume a first input implicitly. `--stream` produces structural events, including end markers, not original event objects. It is a preview, not an alternate JSONL parser. Do not interpret its output line count as event count.

## 6. Integrated mini-project — verified JSONL event summary

### 6.1 Problem, contract and acceptance

Produce a deterministic summary of synthetic inference-service events by level. Count attempts, not unique users or requests. No real inference or network needed. Reject the entire run if any record is malformed or outside the declared contract; no quarantine mode here. Each line must be strict UTF-8 with no BOM, one JSON object, exactly `id`, `level`, `latency_ms`, unique names, id ASCII `r[0-9]{1,8}`, level INFO/ERROR/WARN, integer token only (no decimals/exponents/booleans), range 0–1,000,000. Repeated IDs allowed. CRLF and an unterminated final record allowed, empty file and blank lines rejected. A negative zero integer token is numerically zero and allowed by this policy. Limit 64 KiB, ≤4096 bytes/line, ≤1000 records. This is deliberately narrower than JSON or JSONL in general. Unknown fields rejected, not redacted silently. Report only level, event count, total, min and max in sorted order; averages can be derived later. Output uses a single compact JSON array ending in LF, no private identifiers.

```text
immutable JSONL -> independent reference checker -> staged expected report
       |                                            |
       +--> jq incremental reduction -> stage ------+-- cmp --> new report
                                              failure -> no publish
```

The independent checker calculates expected values from the source, not from jq output. It uses Python only as a supplied fixture verification tool. Read its comments and run as supplied; implementation knowledge is not a prerequisite. The checker retains bounded state and rejects extra fields and duplicate names before any grouping. The source is read twice, so the immutable, private, single-writer assumption is essential. This does not guard against malicious concurrent writers.

### B08 — Independent checker (supplied test aid)

```bash
cat > scripts/reference.py <<'PYCODE'
import json, re, sys
from pathlib import Path

def reject(_):
    raise ValueError("unsupported numeric token")

def unique(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate name")
        result[key] = value
    return result

def main(path):
    p = Path(path)
    if p.is_symlink() or not p.is_file() or p.stat().st_size > 65536:
        raise ValueError("input admission")
    groups = {}
    n = 0
    with p.open("rb") as f:
        while True:
            raw = f.readline(4097)
            if not raw:
                break
            n += 1
            if n > 1000 or len(raw) > 4096:
                raise ValueError("record budget")
            text = raw.decode("utf-8", errors="strict")
            if text.startswith("\ufeff"):
                raise ValueError("BOM")
            row = json.loads(text, object_pairs_hook=unique,
                             parse_constant=reject, parse_float=reject)
            if type(row) is not dict or set(row) != {"id", "level", "latency_ms"}:
                raise ValueError("schema")
            ident, level, latency = row["id"], row["level"], row["latency_ms"]
            if type(ident) is not str or re.fullmatch(r"r[0-9]{1,8}", ident) is None:
                raise ValueError("id")
            if type(level) is not str or level not in ("INFO", "ERROR", "WARN"):
                raise ValueError("level")
            if type(latency) is not int or not 0 <= latency <= 1000000:
                raise ValueError("latency")
            g = groups.setdefault(level, [0, 0, latency, latency])
            g[0] += 1
            g[1] += latency
            g[2] = min(g[2], latency)
            g[3] = max(g[3], latency)
    if n == 0:
        raise ValueError("empty input")
    result = [dict(level=k, n=v[0], total_ms=v[1], min_ms=v[2], max_ms=v[3])
              for k, v in sorted(groups.items())]
    assert sum(x["n"] for x in result) == n
    print(json.dumps(result, separators=(",", ":"), allow_nan=False))

try:
    main(sys.argv[1])
except (OSError, ValueError, RecursionError, IndexError):
    print("reference: rejected input", file=sys.stderr)
    sys.exit(2)
PYCODE
python3 scripts/reference.py input/events.jsonl
```

Expected stdout:

```text
[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]
```

Independent parser hooks reject duplicate names and non-JSON constants, and the integer-only policy rejects decimal tokens. Exact type checks avoid Python's Boolean-as-integer subclass pitfall. Raw-byte line length is limited before decoding. The ASCII schema excludes escaped lone surrogates from accepted values. `json.loads` alone is not sufficient; the hooks and local schema are necessary. [S4] The script is not a universal secure parser for hostile data. The file-size admission check assumes immutable inputs; no race resistance or hard RSS guarantee.

### B09 — jq reducer and gated publication

```bash
cat > scripts/aggregate.jq <<'JQCODE'
reduce (inputs | fromjson) as $r
  ({};
   $r.level as $k | $r.latency_ms as $v |
   if has($k) then
      .[$k] |= (.n += 1 | .total_ms += $v |
                .min_ms = ([.min_ms,$v]|min) |
                .max_ms = ([.max_ms,$v]|max))
   else
      .[$k] = {n:1,total_ms:$v,min_ms:$v,max_ms:$v}
   end)
| to_entries | sort_by(.key)
| map({level:.key,n:.value.n,total_ms:.value.total_ms,
       min_ms:.value.min_ms,max_ms:.value.max_ms})
JQCODE
cat > scripts/run.sh <<'SHCODE'
#!/bin/bash
set -euo pipefail
umask 077
[ "$#" -eq 2 ] || exit 64
src=$1; dst=$2
# Only explicit simple paths in this private synthetic workspace.
[[ $src =~ ^input/[a-z0-9-]+\.jsonl$ && $dst =~ ^output/[a-z0-9-]+\.json$ ]] || exit 64
[[ -d input && ! -L input && -d output && ! -L output ]] || exit 64
[[ -f $src && ! -L $src && ! -e $dst && ! -L $dst ]] || exit 64
work=$(mktemp -d output/.stage.XXXXXX) || exit 1
trap 'rm -f -- "$work/expected" "$work/actual"; rmdir -- "$work"' EXIT
if ! timeout 8s python3 scripts/reference.py "$src" > "$work/expected"; then
    printf 'validation failed\n' >&2; exit 2
fi
if ! timeout 8s jq -Rnc -f scripts/aggregate.jq < "$src" > "$work/actual"; then
    printf 'aggregation failed\n' >&2; exit 3
fi
if ! cmp -s -- "$work/expected" "$work/actual"; then
    printf 'oracle mismatch\n' >&2; exit 4
fi
# GNU ln -T, no -f: new destination only; same filesystem, private directory.
ln -T -- "$work/actual" "$dst" || exit 5
printf 'published %s\n' "$dst"
SHCODE
bash scripts/run.sh input/events.jsonl output/summary.json
cat output/summary.json
```

Expected stdout:

```text
published output/summary.json
[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]
```

The reducer holds one summary per observed key. `to_entries` creates key/value pairs; the final mapping gives a stable schema and explicit key ordering. The validator runs first over all rows; only after success does jq run. `cmp` enforces the exact serialization contract, including LF. The publication uses a hard link from a fully written file in the same private directory tree to a previously absent path; no force option, no overwrite. Cleanup removes only named files and the owned temporary directory. This is a local new-file publication technique, not crash-durable storage, concurrent-writer safety, rollback, or multi-file atomicity. If hard links or `ln -T` are unavailable, this script rejects publication and cleans its stage. Study the verified report through a separate reference-only run and mark publication pending; do not substitute an unsafe overwrite. File 37 owns replacement via rename. [S5, S7]

### B10 — Positive and rejection cases

```bash
bash scripts/run.sh input/no-final.jsonl output/no-final.json
bash scripts/run.sh input/crlf.jsonl output/crlf.json
cmp output/no-final.json output/crlf.json
for name in blank two multiline late duplicate leading-zero nan utf8 bom bool missing null-field unknown-level negative range decimal extra scalar empty; do
    if bash scripts/run.sh "input/$name.jsonl" "output/rejected-$name.json" > /dev/null 2> "output/reject-$name.err"; then
        printf 'unexpected success: %s\n' "$name" >&2; exit 1
    else
        rc=$?
        [[ $rc -eq 2 && ! -e output/rejected-$name.json && ! -L output/rejected-$name.json ]] || exit 1
        printf '%s rejected\n' "$name"
    fi
done
```

Expected stdout starts with two `published` lines and then 19 rejection lines, one per named case in loop order. All rejected cases return project status 2, independent of native jq parser status. The CRLF and no-final inputs yield identical semantic and byte-level summary output.

| Rejection class | Cases | Expected reason |
|---|---|---|
| Framing | blank, two, multiline, late | Not one complete JSON value per line |
| JSON policy | duplicate, leading-zero, nan | Duplicate name or invalid/unsupported token |
| Encoding | utf8, bom | Strict UTF-8 or no-BOM policy |
| Schema | bool, missing, null-field, unknown-level, negative, range, decimal, extra, scalar | Wrong type, keys, category or numeric domain |
| Dataset | empty | No records under this contract |

### B11 — Check independent hand oracle, collision and preservation

```bash
printf '%s\n' '[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]' > expected/summary.json
printf '%s\n' '[{"level":"INFO","n":1,"total_ms":100,"min_ms":100,"max_ms":100}]' > expected/single.json
cmp expected/summary.json output/summary.json
cmp expected/single.json output/no-final.json
cmp expected/single.json output/crlf.json
if bash scripts/run.sh input/events.jsonl output/summary.json > /dev/null 2>&1; then exit 1; else [[ $? -eq 64 ]] || exit 1; fi
cmp expected/summary.json output/summary.json
sha256sum -c expected/input.sha256 > output/hash-check.txt
stages=$(find output -maxdepth 1 -type d -name '.stage.*' -print) || exit 1
[[ -z $stages ]] || exit 1
printf 'golden outputs, collision and input hashes verified\n'
```

Expected stdout: `golden outputs, collision and input hashes verified`. Successful `cmp` is silent. Compare all three against hand-constructed independent golden data. Check all source bytes; no existing result overwritten. Never treat a failed `find` as an empty set. The evidence checks do not certify production readiness.

### 6.2 Failure and recovery contract

| Failure | Disposition |
|---|---|
| Missing tool or unavailable approved workspace | Stop; theory only, live gate pending |
| Source missing, path unsupported, destination already exists | Reject admission (status 64) |
| Bad encoding, framing, schema, count or size | Reject whole run (2) |
| jq fails after validation | Do not publish (3) |
| Oracle differs despite successful jq | Do not publish (4) |
| Link fails | Do not publish new result (5); inspect path/permissions |

On failure keep the original input, sanitized diagnostic and previously valid output. Do not copy partial output into a final path. Fix the cause in a new synthetic copy, rerun in a fresh destination and compare. Do not use `rm -rf` or wildcard cleanup. Only remove named, owned lab files after preserving evidence and authorization. A trap does not run after SIGKILL and cannot prove durable data persistence. Retain workspace if cleanup is uncertain.

## 7. Troubleshooting and common mistakes

| Symptom | Likely cause | Diagnosis / correction |
|---|---|---|
| `Cannot index array with string` | Wrong current value | Inspect `type`, then trace `.[]` or group context |
| Groups unexpectedly merged | Missing/null keys or mixed types | Check presence, type and domain before grouping |
| Wrong count | Event/request confusion or physical LF count | Reconcile independent logical record count and grouping grain |
| `jq -s` uses too much memory | Slurp all records | Use bounded per-record input and reducer with explicit K cap |
| Reducer loses first row | Missing `-n` with `inputs` | Compare count against hand oracle; use `-Rn` |
| No output but apparent success | Empty generator or suppressed error | Validate output cardinality, schema, statuses |
| Zero average on no events | Invalid default | Represent undefined mean as null or reject empty |
| Invalid rows disappear | `?`, `try ... empty` or premature filtering | Reject entire input before aggregation |
| JSONL passes `jq -c .` but fails intake | Multiple values per line or blank/multiline data | Raw line parse plus independent strict checker |
| Output partial on error | Late producer failure | Stage, verify status, discard incomplete output |
| Different ordering or bytes | Unpinned program/versions or serialization | Compare semantic data separately; enforce declared byte contract |

Troubleshoot in order: reproduce minimal synthetic fixture → verify allowed path, version and locale → inspect bytes and record boundaries → independently validate every row → isolate each filter → capture stdout/stderr/status → compute expected result manually → change one cause → rerun positive and negative tests. Avoid printing untrusted real values to a terminal. `set -o pipefail` only reports process failures, not semantic correctness. A successful producer and consumer can still yield the wrong total. [S5]

## 8. Applications and boundaries

| Discipline | Reuse of this lesson | Deferred depth |
|---|---|---|
| Software/backend engineering | Summarize synthetic API events by level and count | Full observability architecture |
| Data engineering | Validate JSONL batch framing and group totals | Distributed ETL, schema registries and streaming platforms |
| DevOps/SRE/platform | Summarize approved test logs; distinguish errors from missing data | Incident management and tracing |
| ML/MLOps | Count labels and reconcile training-data manifest totals | Statistical validation and feature engineering |
| Generative AI/AI infrastructure | Report synthetic inference attempts and latency totals | Token accounting, serving metrics, GPU optimization |

Select tools according to format and scale: simple declared TSV may be suitable for AWK; JSON and JSONL require format-aware parsing; jq works well for bounded local transformations. Move to more appropriate parser/system only when data scale, failure handling, state, schema or maintainability requires it. No cloud or hardware purchase needed here. CPU/memory estimates are illustrative; later profiling measures actual resource use.

## 9. Independent exercises and mastery assessment

Complete without copying the guided output. Predict before running; local manuals allowed. Use fresh synthetic input and separate destination. Keep evidence of actual command, status, expected/observed result, hashes and remediation.

1. Add one WARN event with 50 ms and a repeated r1 ID to a new copy. Predict group counts, sums, min/max, total and event error proportion. Run both array grouping and reducer and compare.
2. Produce composite grouping by level and ID. Explain why event counts remain unchanged but number of groups changes.
3. Construct a valid JSONL record with an escaped newline in a non-project string and an invalid multiline JSON document. Explain why the project schema also rejects an extra string key.
4. Compare a two-value physical line, blank line, valid CRLF and no-final-LF case using ordinary jq and raw-line parsing. Explain the statuses and count discrepancy.
5. Predict the results of reducing an empty stream and a stream with one zero-valued record. Explain why empty dataset policy is not the same as zero latency.
6. Change one record to an invalid type late in the file. Prove no new result is published and prior output stays identical. Change a valid summary in a synthetic scratch copy and prove the independent comparison fails.
7. Explain memory growth when K=3 and N increases, and when K=N. State why the lab cannot prove constant memory or production scalability.

Answer cues (consult only after attempting): exercise 1: groups ERROR (2,500,200,300), INFO (2,100,0,100), WARN (1,50,50,50), totals 5 and 650 ms; 2/5 = 40%, 3 distinct IDs; mean 130 ms. Exercise 2 baseline has three composite keys `(ERROR,r2)`, `(INFO,r1)`, `(INFO,r3)` and four events. Exercise 3 distinguish escaped representation from literal LF and business schema. Exercise 4 ordinary jq accepts several invalid framings; raw-line parse rejects them; LF count undercounts final unterminated record. Exercise 5 reducer returns its initial state for empty; schema policy rejects empty; zero remains valid. Exercise 6 compare prior hash and absent destination. Exercise 7 key cardinality and line size dominate retained state, not pipe alone.

| Assessment | Weight | Evidence |
|---|---:|---|
| Concepts and framing | 20 | Explain data grain, JSON vs JSONL, count semantics |
| Commands and calculation | 25 | Correct group/reduce outputs and independent totals |
| Validation and failure | 30 | Reject negative cases; no silent data loss |
| Independent project | 25 | Reconciled report, hashes, status log and safe publication |

Proposed mastery threshold ≥80/100 and at least 70% in each category; all safety, correctness, failure and preservation gates mandatory. No score can override a failed gate. Learner execution is pending. Revisit weak skills and reattempt with an unseen fixture. Carry results into Lab 06, command recall, learning notes, Project 03 and the module mastery assessment; do not mark those files completed here.

Evidence template: date; OS/tool versions; sandbox and authorization; input format/contract and SHA-256; commands/filters; hand predictions; actual stdout/stderr/status; count/sum reconciliation; positive/negative tests; output hash; cleanup; remaining limits. Keep synthetic evidence only. Record separately observed results, documented behavior, illustrative examples, estimates and unexecuted learner work.

## 10. Technical source register

Targeted authoritative research accessed 2026-12-05. Use local version-matched help; do not infer all versions from one installation. Source text is paraphrased; diagrams, exercises and local contracts are authored for this lesson.

- [S1] [jq 1.7 manual](https://jqlang.org/manual/v1.7/) — invocation, raw input, slurp, stream, `fromjson`, grouping, reduce, comparison and arithmetic. Retrieved relevant sections and cross-checked through local jq execution.
- [S2] [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) — JSON grammar, numbers, Unicode, object names and interoperability. Retrieved RFC Editor text.
- [S3] [JSON Lines format](https://jsonlines.org/) — UTF-8, no BOM, valid line value, LF/CRLF and final LF convention; retrieved.
- [S4] [Python 3.13 json documentation](https://docs.python.org/3.13/library/json.html) — decoding and hooks, interoperability caveats and resource warnings; retrieved; helper execution confirms bounded behavior.
- [S5] [Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) and [pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html) — status, pipes and byte stream; retrieved.
- [S6] [GNU wc manual](https://www.gnu.org/software/coreutils/manual/html_node/wc-invocation.html) — direct retrieval failed; local `wc` and reference fixture checks establish newline behavior; [wc(1)](https://man7.org/linux/man-pages/man1/wc.1.html) retrieved as corroboration (newer 9.11 manual, reference execution 9.7).
- [S7] [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) — GNU new-link behavior and `-T`; retrieved 9.11 manual, local 9.7 command tests corroborate.

No exhaustive RFC or implementation conformance claimed. Cross-checks combine standards/conventions, versioned jq documentation, reference checker and actual local results. Native WSL, macOS, BusyBox, alternative jq builds and large-scale resource measurements were not tested. Source scope and inherited blockers preclude unconditional freeze.

## 11. Authoring execution evidence and correction review

Reference environment: Debian GNU/Linux 13, jq 1.7, Bash 5.2.37, GNU Coreutils 9.7, CPython 3.13.5. The authoring harness extracted every Bash block from the revised lesson, checked syntax with `bash -n`, then ran it as UID 65534 in a fresh private directory with restricted PATH, C locale, no profile, pipefail, and a 15-second outer timeout per block. Project commands have 8-second timeouts. No installations, network access during tests, or host configuration changes. This is not the learner environment.

All 11 Bash blocks returned 0, matched independently authored expected stdout byte for byte and produced no unexpected stderr at the block level (intentionally failing commands redirected their diagnostics). B10 expected lines were built from the stated rejection list. Internal command failures are tested explicitly rather than assumed from the enclosing status.

| Block | Result | Observed stdout (escaped Python representation) |
|---|---|---|
| B01 | PASS | `'fixtures ready\n'` |
| B02 | PASS | `'[["r2","r2"],["r1","r3"]]\n[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]\n{"events":4,"unique_ids":3,"total_ms":600}\n'` |
| B03 | PASS | `'[{"level":"ERROR","mean_ms":250},{"level":"INFO","mean_ms":50}]\n{"count":0,"sum":null,"mean":null}\n[{"key":null,"n":1},{"key":1,"n":2},{"key":"1","n":1}]\n'` |
| B04 | PASS | `'2\n1\n1\nLF=0 records=1\n{"note":"first\\nsecond"}\n'` |
| B05 | PASS | `'{"id":"r1","level":"INFO","latency_ms":100}\n{"id":"r1","level":"INFO","latency_ms":100}\nblank rejected; emitted=1\ntwo rejected; emitted=0\nmultiline rejected; emitted=0\nlate rejected; emitted=1\n'` |
| B06 | PASS | `'[{"level":"ERROR","n":2},{"level":"INFO","n":2}]\n[{"level":"INFO","n":1}]\n'` |
| B07 | PASS | `'[{"level":"ERROR","n":2},{"level":"INFO","n":2}]\n600\n[[0,"n"],1]\n[[0,"n"]]\n[[1,"n"],2]\n[[1,"n"]]\n[[1]]\n'` |
| B08 | PASS | `'[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]\n'` |
| B09 | PASS | `'published output/summary.json\n[{"level":"ERROR","n":2,"total_ms":500,"min_ms":200,"max_ms":300},{"level":"INFO","n":2,"total_ms":100,"min_ms":0,"max_ms":100}]\n'` |
| B10 | PASS | `'published output/no-final.json\npublished output/crlf.json\nblank rejected\ntwo rejected\nmultiline rejected\nlate rejected\nduplicate rejected\nleading-zero rejected\nnan rejected\nutf8 rejected\nbom rejected\nbool rejected\nmissing rejected\nnull-field rejected\nunknown-level rejected\nnegative rejected\nrange rejected\ndecimal rejected\nextra rejected\nscalar rejected\nempty rejected\n'` |
| B11 | PASS | `'golden outputs, collision and input hashes verified\n'` |

Additional controlled checks (separate synthetic harness): injected jq failure (status 3, no output); wrong but valid JSON summary (status 4, no output); oversized input, long physical line and >1000 rows (status 2, absent destinations); existing dangling symlink and directory destinations (status 64, unchanged); final prior-output, original-input hashes and stage cleanup. All eight checks passed. The harness restored the trusted jq script after injection. No adversarial filesystem race or crash tests performed.

**Verification counts:** 11/11 runnable blocks, 11/11 syntax checks, 19/19 rejection fixtures, 3/3 hand-golden published output comparisons, 23/23 initial fixture hashes, 8/8 additional checks. Ten previously generated Markdown files (20–29) remained byte-identical by SHA-256. Arithmetic reviewed independently: 500/2=250; 100/2=50; 600/4=150; 2/4=50%; weighted 160/4=40; 120,000,000/1,048,576≈114.44; 2,560,000/1,048,576≈2.44; upper bound 1,000,000,000 < 2^53; independent exercise 650/5=130 and 2/5=40%. No measured resource performance asserted.

**Correction and re-review:** Initial runs passed. Review identified two command substitutions used directly inside `printf` that could conceal a failed count/read operation. Replaced with checked standalone assignments under `set -e`, reran all blocks and additional checks, verified expected outputs exactly. Clarified unsupported hard-link handling (stage is cleaned, not retained). Added the retrieved alternative wc manual; no claim that newer manual alone establishes 9.7 behavior. No known failing bounded tests remain. Unverified environment, source revision and comprehensive conformance obligations are not waived.


## 12. Mandatory quality assurance and freeze review

All 76 original prompt criteria are accounted for individually. **Bounded pass** means specified evidence was checked, not all implementations. **Addressed** means lesson coverage exists. **Outside scope** means another scheduled file owns the topic. **Conditional** means an outstanding verification requirement remains. This is a lesson review, not certification of the entire module.

| # | Mandatory criterion | Status | Basis / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Applicable requirements addressed; unavailable upstream and conformance checks remain. |
| 2 | Curriculum alignment | Conditional | Prerequisite and downstream mapping; exact upstream revision unavailable. |
| 3 | Project tree coverage | Bounded pass | 59-file, 12-child-directory tree matches three available references; current file only. |
| 4 | Topic completeness | Addressed | Grouping, aggregation, JSONL, incremental processing and independent verification. |
| 5 | Technical accuracy | Bounded pass | Versioned sources, exact-output checks, negative tests and arithmetic. |
| 6 | Source verification | Conditional | Targeted research; GNU wc direct retrieval failed, alternative manual and tests used. |
| 7 | Learning sequence | Addressed | Theory, B01–B11, project and independent assessment. |
| 8 | Beginner accessibility | Addressed | Definitions, diagrams, hand trace, commands and expected results. |
| 9 | Technical depth | Addressed | Grouping, accumulator state, strict framing, trade-offs and project. |
| 10 | Text and binary data accuracy | Addressed | Physical lines vs records, raw bytes vs parsed values. |
| 11 | Character encoding accuracy | Bounded pass | UTF-8 and BOM rejection; not complete Unicode conformance. |
| 12 | Data-volume calculation accuracy | Bounded pass | LF count and data-size calculations checked. |
| 13 | Large-file inspection | Addressed | Bounded inspection and no preview-as-validation; deeper file preview elsewhere. |
| 14 | Grep accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 15 | Regular expression accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 16 | Shell quoting accuracy | Addressed | Quoted jq programs, explicit paths and trusted scripts. |
| 17 | Ripgrep accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 18 | Field-extraction accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 19 | Dataset combination accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 20 | Sorting accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 21 | Locale-dependent behavior | Addressed | C locale, version-specific serialization and ordering caveats. |
| 22 | Deduplication accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 23 | Character transformation | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 24 | Sed accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 25 | Safe file editing | Addressed | Input preservation and private staging; no in-place edit. |
| 26 | AWK processing accuracy | Addressed | Reuse prior AWK grouping model; no new AWK lesson. |
| 27 | AWK transformation accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 28 | Aggregation accuracy | Bounded pass | Hand counts, sums, extrema, means, weighted averages and exact reports. |
| 29 | Bulk-processing accuracy | Outside scope | Owned by another scheduled lesson; no bulk-operation mastery claim. |
| 30 | Filename-handling safety | Addressed | Restricted path and symlink checks; arbitrary filename inventory deferred. |
| 31 | Stream splitting and formatting | Outside scope | Owned by Files 20–21; no module-wide pass claimed. |
| 32 | Binary inspection accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 34 | Base64 accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 35 | Line-ending normalization | Addressed | LF/CRLF and no-final-line cases; converters owned by File 25. |
| 36 | CSV and TSV accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 37 | Structured CSV parsing | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 38 | JSON format accuracy | Bounded pass | JSON grammar, duplicate names, types and explicit integer policy. |
| 39 | Jq processing accuracy | Bounded pass | jq group_by, map, reduce and raw-line parsing tested. |
| 40 | JSONL processing accuracy | Bounded pass | JSONL framing, negative cases, no-final-LF and CRLF; reducer tested. |
| 41 | YAML processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 42 | Yq implementation compatibility | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 43 | Compressed-stream processing | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 44 | Log-processing accuracy | Addressed | Synthetic event-level log summaries; timestamps deferred to File 33. |
| 45 | Data-validation accuracy | Bounded pass | 19 rejected input fixtures plus size/count/line boundary tests. |
| 46 | Data-transformation correctness | Bounded pass | Three published golden outputs and oracle-mismatch rejection. |
| 47 | Streaming and memory behavior | Addressed | Retained N vs K state, line limits and illustrative memory estimate, no RSS measurement. |
| 48 | Pipeline failure handling | Bounded pass | Partial output on late parse, explicit command failure injection and stage cleanup. |
| 49 | Safe output publication | Bounded pass | New-file publication, no overwrite, collision and symlink/directory checks; no durability claim. |
| 50 | Idempotency and reproducibility | Addressed | Deterministic report and reject-existing policy; no general idempotency guarantee. |
| 51 | Large-data processing | Addressed | Incremental processing and workload limits; production benchmarking deferred. |
| 52 | Data provenance accuracy | Addressed | Fixture hashes and evidence; full manifests File 39. |
| 53 | Data-integrity verification | Bounded pass | 23 original input fixture checksums and three hand-golden comparisons. |
| 54 | ETL project accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 55 | ML dataset profiling | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 56 | AI inference log-analysis project | Addressed | Synthetic inference event summary mini-project; full Project 03 deferred. |
| 57 | Command and pipeline verification | Bounded pass | 11 syntax checks and exact stdout/status checks, 8 additional checks. |
| 58 | Platform compatibility | Conditional | Reference Debian only; other platforms/builds untested. |
| 59 | Troubleshooting methodology | Addressed | Troubleshooting table and failure recovery. |
| 60 | Evidence integrity | Bounded pass | Expected vs observed results, estimates and unexecuted work separated. |
| 61 | Practical applicability | Addressed | Practical guided and independent tasks. |
| 62 | Practical safety and accessibility | Addressed | Private non-root execution and bounded fixtures, learner admission pending. |
| 63 | Data protection | Bounded pass | 23 fixture hashes, prior report preservation, no force publication. |
| 64 | Security and privacy | Addressed | Synthetic data and explicit schema, no private IDs in output. |
| 65 | Redaction correctness | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 66 | Resource and cost awareness | Addressed | 64 KiB input, 4096-byte lines, 1000 records, 3 keys, 8s timeout; no paid compute. |
| 67 | Laboratory coverage | Addressed | Lab 06 handoff only, separate lab file. |
| 68 | Practical project coverage | Addressed | Mini-project tested; full project files not generated here. |
| 69 | Supporting document coverage | Addressed | Evidence template and supporting document handoff. |
| 70 | Prerequisite management | Conditional | Prerequisite mapping present; exact original upstream revision unavailable. |
| 71 | Scope management | Addressed | No YAML, distributed ETL, timestamp interpretation or deep resource profiling. |
| 72 | Learning outcomes | Addressed | Measurable outcomes listed. |
| 73 | Assessment coverage | Addressed | Seven independent exercises and proposed rubric with safety veto. |
| 74 | Industry relevance | Addressed | Engineering role applications within Linux foundational scope. |
| 75 | Structural consistency | Bounded pass | Original path verified and ten prior file hashes unchanged. |
| 76 | Objective fulfillment | Conditional | Reviewed lesson; outstanding freeze requirements and learner mastery pending. |

**Finalization and freeze:** reviewed lesson candidate; unconditional freeze withheld. Exact upstream reference revision, exhaustive standards conformance and platform compatibility remain outstanding; earlier unresolved native-tool and curriculum freeze gates remain open. No previous file modified. The fixture, schema, oracle, resource budget, hard-link publication technique and rubric are lesson-specific choices. Learner mastery is pending. Modify the lesson only with explicit authorization and renewed review.

**Next scheduled file (31/59), subject to outstanding freeze requirements:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/31-yq-yaml-processing-and-implementation-differences.md`.
