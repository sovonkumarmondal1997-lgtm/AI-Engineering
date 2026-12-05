# 29 — jq Filter, Map, Select and Object Construction

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `29-jq-filter-map-select-and-object-construction.md`  
**Scheduled position:** 29/59 (29th of 39 numbered topics)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested time:** 2–3 hours plus independent practice (estimate).

## 1. Curriculum context and learning contract

This lesson expands File 29 in `03-Linux-Text-and-Data-Processing(2).md`, applying the attached `Pasted text(20261204-222516).txt` requirements to the individual lesson rather than redesigning the module. The target tree matches both attachments and `Computer_Fundamentals(20261204-222049).md` after removing parent indentation: 59 Markdown files, 12 directories. The older `Computer_Fundamentals(2).md` named in the original prompt is unavailable; exact upstream revision and mastery are not established. The lesson inherits the previous freeze restrictions. Examples and local validation rules below are newly authored, not claims about unseen upstream content.

```text
03-Linux-Text-and-Data-Processing/
└── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
    ├── 26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md
    ├── 27-csvkit-or-miller-for-structured-csv-processing.md
    ├── 28-jq-json-types-selectors-and-pretty-printing.md
    ├── 29-jq-filter-map-select-and-object-construction.md  <-- current
    ├── 30-jq-grouping-aggregation-and-jsonl-processing.md
    └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Prerequisite checks

| Reuse | Diagnostic before proceeding |
|---|---|
| Stage 0 data representation, processes, memory | Explain bytes, UTF-8, process streams and why arrays take memory. |
| Module 00 safety and mastery; Module 01 Bash | Explain single quotes, argument boundaries, redirects, exit status and pipefail. |
| Module 02 integrity checks | Explain what a trusted SHA-256 comparison establishes. |
| Files 08, 15–17 and 26–27 | Distinguish extraction, selection, projection and aggregation; explain why naive delimiter splitting fails on structured values. |
| Files 22–25 and 28 | Identify invalid encoding, JSON types, object keys, missing vs null, arrays, compact output and parser limitations. |

Revisit failed prerequisites before continuing. File 30 owns grouping, aggregation and JSONL; File 31 owns YAML; Files 34–39 own deeper validation, buffering, failure handling, publication and provenance. Lab 06 and Project 03 reuse today's projection and validation evidence. Do not introduce Python programming, distributed ETL, JSON Schema frameworks or AI model internals here. A supplied Python standard-library checker is a test oracle, not a programming prerequisite.

### 1.2 Outcomes and sequence

By completion, explain jq's value-stream model, trace `.` and `|`, distinguish iteration from collection, predict output cardinality, select records with explicit predicates, construct allowlisted objects, safely bind typed parameters and validate every input row before filtering. Demonstrate no accidental removal of false/zero values, no extra private fields, correct ordering, rejection of bad inputs and preservation of existing outputs.

Study sequence: theory → predict examples → execute B01–B08 → project B09–B12 → independent exercises → review. Learn the behavior, not only the spelling of commands.

## 2. What is a jq filter?

A filter receives a JSON value and emits zero, one or several JSON values. The current value is denoted by `.`; it changes as a composition advances. jq parses input into values, evaluates the filter and serializes results. The following is an observable conceptual model, not a claim about its internal VM implementation. [S1, S2]

```text
file bytes --> JSON parser --> current value (.) --> filter A
                                                    |
                                  zero / one / many output values
                                                    |
                                              filter B
                                                    |
                                           JSON serializer --> stdout
                         diagnostics --------------------------> stderr
```

For a single input object, `.id` emits one value. `.items[]` may emit several. `empty` emits none, not null. `null` is one actual JSON value. The jq operator `|` feeds each result into the next filter; shell `|` connects the stdout bytes of separate processes to stdin. Keep jq programs inside single quotes in Bash. [S1, S4]

### 2.1 Selection, projection and transformation

| Operation | Question | Example |
|---|---|---|
| Selection | Which records? | `select(.level == "ERROR")` |
| Projection | Which fields? | `{id,level}` |
| Transformation | Which derived or renamed values? | `{request_id:.id, duration_ms:.latency_ms}` |
| Collection | What output container? | `[.[] | select(...)]` |

Selection changes the set of records. Projection changes fields without necessarily changing record count. A general transform can change types and cardinality. Define these independently. An allowlist constructs known output keys, whereas removing one known field may leave unexpected confidential fields. Neither approach proves privacy without a validated output contract.

### 2.2 Worked trace

Input `[2,5,8]`. Filter `.[] | select(. >= 5) | . * 2`:

| Current input | Predicate | Emitted value |
|---:|---|---:|
| 2 | false | none |
| 5 | true | 10 |
| 8 | true | 16 |

Two output values, not one array. Wrap in brackets to collect `[10,16]`. Three input elements − one excluded = two retained. A filter that emits twice per element can increase cardinality, so never assume mapping means one result per input.

## 3. Safe lab admission and fixtures

Use an authorized ordinary-user Bash session inside native Linux, a Linux VM, WSL guest-native storage or an isolated unprivileged container. No sudo, real logs, tokens, paid compute, external services or broad file scans. Start in a private writable parent. Check `id -u`, `pwd -P`, `df -h .`, available memory and local tool versions. Required: jq, Bash, GNU coreutils; the project also uses Python 3 standard library. Read version-matched `man jq` if installed and `jq --help`. If a tool is absent, use the documented examples for theory; mark live mastery pending. Obtain tools only from approved trusted distribution packages in an authorized lab.

Bound each project input to 64 KiB, at most 100 records, scratch space 10 MiB and each transformation to a proposed 10-second timeout. These are local course limits, not universal benchmarks or a full sandbox for hostile data. Never run user-supplied jq programs, arbitrary imports or real data; use only synthetic fixtures. Start a dedicated Bash session; the blocks run in order in the same session. Stop at any unexpected nonzero status. Do not repeat setup in an existing directory. Never redirect onto input. Files in `input/` and `expected/` are immutable by policy; `output/` is private, single-writer and initially empty.

### B01 — setup (run once)

```bash
if [ "$(id -u)" -eq 0 ]; then echo 'Non-root lab required' >&2; exit 1; fi
set -e
set -o pipefail
umask 077
export LC_ALL=C
for tool in jq python3 sha256sum cmp mktemp timeout mv; do
  command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./jq-transform.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input expected output
cat > input/events.json <<'JSON'
[
  {"id":"001","level":"INFO","latency_ms":100,"cached":true,"note":"SYNTHETIC-A"},
  {"id":"002","level":"ERROR","latency_ms":240,"cached":false,"note":"SYNTHETIC-B"},
  {"id":"003","level":"ERROR","latency_ms":80,"cached":false,"note":"SYNTHETIC-C"},
  {"id":"004","level":"WARN","latency_ms":0,"cached":false,"note":"SYNTHETIC-D"}
]
JSON
printf '%s\n' '[]' > input/empty-array.json
printf '%s\n' '[{"cached":false},{"cached":null},{}]' > input/presence.json
printf '%s\n' '[{"latency_ms":"240"},{"latency_ms":20},{"latency_ms":null}]' > input/mixed.json
printf '%s\n' '{"id":"a","level":"ERROR"}' '{broken' > input/partial.json
sha256sum input/*.json > expected/initial.sha256
jq --version
```

Expected: version string (reference `jq-1.7`). All subsequent paths are relative to this new workspace. Exit status 0 indicates setup succeeded, not that the fixture schema is valid. Do not execute subsequent blocks outside it.

## 4. Filter composition and array cardinality

### B02 — pipe, comma, iterator, collector

```bash
jq -cn '[2,5,8] | .[] | select(. >= 5) | . * 2'
jq -cn '[2,5,8] | [.[] | select(. >= 5) | . * 2]'
jq -cn '[2,5,8] | map(select(. >= 5) | . * 2)'
jq -cn '[2,5] | map(., . * 10)'
jq -cn '[null, false] | map(empty)'
```

Expected stdout (exact for reference):

```text
10
16
[10,16]
[10,16]
[2,20,5,50]
[]
```

`-n` supplies null as initial input so the program can build its own fixture without reading stdin. `-c` compactly serializes each output value. The comma inside `map(., . * 10)` produces two results per element, not a tuple; the array collects all four results. `map(empty)` discards all results. A literal array used with `-n` is not an input file. [S1, S2]

### 4.1 map vs select vs map_values

For arrays `map(f)` and `[.[] | f]` have equivalent result collection. `map` also operates on object values, returning an array rather than preserving keys. `map_values` is an update-style operator that keeps object keys when results exist and uses only the first output per value; it can remove keys when the filter emits none. Do not substitute it for general `map` without understanding output shape. [S1]

### B03 — arrays versus objects

```bash
jq -cn '[1,2] | map(.+10)'
jq -cn '{a:1,b:2} | map(.+10)'
jq -cn '{a:1,b:2} | map_values(.+10)'
jq -cn '{a:1,b:2} | map_values(select(.>1))'
```

Expected:

```text
[11,12]
[11,12]
{"a":11,"b":12}
{"b":2}
```

Object traversal order here is the observed order, not a cross-system business ordering guarantee. Array order is significant; the examples preserve the order of emitted elements. `map` needs to construct the output array, so do not use unbounded input or infer constant memory merely from a shell pipe.

## 5. Record predicates and type-aware conditions

Use `==`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not` and parentheses. A filter with a single Boolean predicate is easiest to audit. jq regards only false and null as false-like in conditionals; `0`, `""` and `[]` are not false-like. Comparisons are type-sensitive; ordering can compare different types without numeric conversion. Validate types before numeric range comparisons rather than trusting a visually plausible threshold. [S1, S2]

### B04 — select, order, comparison hazards

```bash
jq -c '.[] | select(.level == "ERROR") | {id,level}' input/events.json
jq -c 'map(select(.level == "ERROR" and .latency_ms >= 100) | {id})' input/events.json
jq -c 'map(select(.latency_ms >= 100))' input/mixed.json
jq -c 'map(select((.latency_ms|type)=="number") | select(.latency_ms >= 100))' input/mixed.json
jq -cn '[false,null,0,"",[],{}] | map(select(.))'
```

Expected:

```text
{"id":"002","level":"ERROR"}
{"id":"003","level":"ERROR"}
[{"id":"002"}]
[{"latency_ms":"240"}]
[]
[0,"",[],{}]
```

The third command admits a string because jq's cross-type order is not a numeric threshold. The fourth illustrates a *filter* that excludes invalid data, not a dataset validator: a strict application must reject malformed rows, including those outside the requested severity. Never silently discard bad rows to obtain an attractive report.

### 5.1 Null, absence and false

File 28 introduced `has`. Reuse it here when defaulting fields. `//` is not a null-only coalescing operator; false, null and no results on its left can trigger a fallback. A legitimate cache miss is false, not missing. An explicit null may mean unknown; absence may mean an incompatible schema. [S1]

### B05 — preserve meaningful false

```bash
jq -c 'map({present:has("cached"),value:.cached,fallback:(.cached // true)})' input/presence.json
jq -c 'map({cached:(if has("cached") then .cached else "ABSENT" end)})' input/presence.json
jq -cn '[0,"",[],false,null] | map(. // "DEFAULT")'
```

Expected:

```text
[{"present":true,"value":false,"fallback":true},{"present":true,"value":null,"fallback":true},{"present":false,"value":null,"fallback":true}]
[{"cached":false},{"cached":null},{"cached":"ABSENT"}]
[0,"",[],"DEFAULT","DEFAULT"]
```

Use a deliberate presence/type policy. The project requires `cached` to be an actual Boolean, so null and absence are both rejected rather than defaulted. `?` can suppress certain errors and yield no result; it is not a reliable strict-validation policy.

## 6. Object construction and safe parameters

Use `{id, level}` as shorthand for `{id:.id, level:.level}`. An explicit key can rename or compute a value. Missing input fields can yield null in an output object, so an object constructor is not a schema assertion. An expression inside parentheses can compute a value; `as $name` binds a value for later use without replacing the original pipeline input. [S1, S2]

### B06 — projection, derivation and context

```bash
jq -c 'map({request_id:.id, severity:.level, elapsed_ms:.latency_ms, cached})' input/events.json
jq -c 'map(.latency_ms as $ms | {id, latency_ms:$ms, slow:($ms>=100)})' input/events.json
jq -c '.[0] | {id, missing:.unlisted}' input/events.json
```

Expected:

```text
[{"request_id":"001","severity":"INFO","elapsed_ms":100,"cached":true},{"request_id":"002","severity":"ERROR","elapsed_ms":240,"cached":false},{"request_id":"003","severity":"ERROR","elapsed_ms":80,"cached":false},{"request_id":"004","severity":"WARN","elapsed_ms":0,"cached":false}]
[{"id":"001","latency_ms":100,"slow":true},{"id":"002","latency_ms":240,"slow":true},{"id":"003","latency_ms":80,"slow":false},{"id":"004","latency_ms":0,"slow":false}]
{"id":"001","missing":null}
```

The report intentionally excludes `note`. All identifiers remain strings: `"001"` is not integer 1. The threshold is inclusive. For a displayed duration in seconds, 240 ms / 1000 = 0.24 s; keep integer ms as the authoritative unit here to avoid unnecessary floating representation. Do not perform financial arithmetic or large integer arithmetic without precision requirements.

### B07 — pass data, not code

```bash
wanted=ERROR
minimum=100
jq -c --arg wanted "$wanted" 'map(select(.level == $wanted)|{id,level})' input/events.json
jq -c --argjson minimum "$minimum" 'map(select(.latency_ms >= $minimum)|{id})' input/events.json
jq -cn --arg v 100 --argjson n 100 '{s:$v, n:$n, equal:($v==$n)}'
value='" | empty #'
jq -cn --arg text "$value" '{text:$text}'
```

Expected:

```text
[{"id":"002","level":"ERROR"},{"id":"003","level":"ERROR"}]
[{"id":"001"},{"id":"002"}]
{"s":"100","n":100,"equal":false}
{"text":"\" | empty #"}
```

`--arg` binds a string; `--argjson` asks jq to parse the supplied argument as a JSON value. Check its allowed type and range separately; malformed text can cause invocation failure, and permissive parsing can accept nonstandard representations. Keep the filter program fixed and trusted. Do not construct it by concatenating untrusted text, `eval`, or shell interpolation. Double-quote shell argument expansions. Arguments can appear in process listings; never pass secrets this way. Use `-f trusted-filter.jq` for maintainable complex filters; audit the file and imports. [S1, S4]

### 6.1 Useful command reference

| Syntax | Purpose | Caution |
|---|---|---|
| `jq -c 'FILTER' FILE` | Compact output per result | Not proof of JSONL input framing. |
| `jq -e 'FILTER' FILE` | Status based on last result | `[]` is a successful value; not a nonempty check. |
| `jq -n 'FILTER'` | Generate values without reading input | Not suitable for checking a file was processed. |
| `jq -r '.id' FILE` | Raw string output | Escaped newlines/control bytes become literal; avoid on untrusted content. |
| `jq --arg k "$k" '.[ $k ]' FILE` | Dynamic key lookup | Validate allowed key names and presence. |
| `jq --argjson n "$n" 'FILTER' FILE` | Typed parameter | Validate JSON grammar, numeric range and meaning. |
| `jq -f filter.jq FILE` | Read trusted program | Audit code, don't execute untrusted filters. |

### B08 — empty results and partial failure

```bash
# Preserve exact statuses even for intentional failures.
if jq -ce '.[]|select(.level=="DEBUG")' input/events.json > output/no-values.json; then
  status=0
else
  status=$?
fi
printf 'no values: status=%s bytes=%s\n' "$status" "$(wc -c < output/no-values.json)"
[ "$status" -eq 4 ]
jq -ce 'map(select(.level=="DEBUG"))' input/events.json
if jq -c '{id,level}' input/partial.json > output/partial.json 2>output/partial.err; then
  echo 'Unexpected parser acceptance' >&2; exit 1
else
  status=$?
fi
printf 'partial parse: status=%s lines=%s\n' "$status" "$(wc -l < output/partial.json)"
[ -s output/partial.json ] && [ -s output/partial.err ]
```

Expected on jq 1.7:

```text
no values: status=4 bytes=0
[]
partial parse: status=5 lines=1
```

`-e` with no emitted value differs from emitting an empty array, which yields 0. Other `-e` outcomes for otherwise successful processing: last false or null → 1, last other value → 0. Parser/compile/invocation errors can have different nonzero statuses; do not treat every code 4 as a valid no-match. Earlier output may precede a late parse error; never publish the partial file. [S1, S2]

## 7. Integrated mini-project — safe AI service event projection

This is a local synthetic event-array intake and transformation exercise, not live inference monitoring. The problem: prepare an allowlisted severity report for engineering review without exporting diagnostic notes or silently losing malformed records.

### 7.1 Input/output contract and independently calculated oracle

Input: one UTF-8 JSON array (no BOM), 0–100 objects, maximum 65,536 bytes; no duplicate names, nonstandard numbers or trailing documents. Each row must have exactly `id`, `level`, `latency_ms`, `cached`, `note`.

| Field | Rule |
|---|---|
| id | exactly three ASCII digits, unique, string |
| level | string in INFO, WARN, ERROR |
| latency_ms | JSON integer literal, 0–60000 inclusive; no Boolean or floating syntax |
| cached | Boolean, required, false valid |
| note | printable ASCII string, at most 80 characters, synthetic |

Requested severity is from the same enum. Threshold is an ASCII canonical integer in range, inclusive. Output is one JSON array of `{request_id,severity,latency_ms,cached}` only; preserve input ordering and types. Empty selection is valid `[]`, and a malformed unselected row invalidates the entire run. All rows are validated before transformation. No existing destination may be replaced in this lesson.

Manual oracle for ERROR with minimum 100:

| id | level | ms | retained? | reason |
|---|---|---:|---|---|
| 001 | INFO | 100 | no | wrong severity |
| 002 | ERROR | 240 | yes | meets both conditions |
| 003 | ERROR | 80 | no | below minimum |
| 004 | WARN | 0 | no | wrong severity |

4 validated, 1 selected, 3 excluded, 0 rejected for the successful run. Selection fraction = 1/4 = 25%; not an error rate. ERROR with minimum 0 selects 002 and 003 (2/4 = 50%). WARN with minimum 1 selects none. The project checks exact expected field values, not just length.

```text
private immutable input --> independent parse + contract check (all rows)
                                | invalid --> reject, no publication
                                v
                     fixed jq program + typed parameters
                                v
                      private temporary output
                                v
                     independent expected-value check
                                | mismatch --> discard stage
                                v
                 same-directory rename, new report only
```

### B09 — supplied independent checker and golden fixtures

The checker is an opaque provided verification aid for a beginner: understand its contract and tests, not Python syntax. It rejects duplicate names before normalization, disallows float/nonstandard numbers under this particular integer-only schema, and compares canonical serialization of parsed values so Boolean and integer equality cannot be confused. The Python decoder is not by itself a universal strict JSON validator. The schema's ASCII restrictions also reject lone surrogates in accepted fields. [S3, S5]

```bash
cat > check.py <<'PYCODE'
import json, re, sys
from pathlib import Path

def need(ok):
    if not ok:
        raise ValueError('contract violation')

def bad_number(value):
    raise ValueError('non-integer number')

def pairs(items):
    result = {}
    for k, v in items:
        need(k not in result)
        result[k] = v
    return result

def load(path):
    with open(path, 'rb') as f:
        data = f.read(65537)
    need(len(data) <= 65536 and not data.startswith(b'\xef\xbb\xbf'))
    return json.loads(data.decode('utf-8'), object_pairs_hook=pairs,
                      parse_float=bad_number, parse_constant=bad_number)

def records(path):
    rows = load(path)
    need(type(rows) is list and len(rows) <= 100)
    ids = set()
    for r in rows:
        need(type(r) is dict and set(r) == {'id','level','latency_ms','cached','note'})
        need(type(r['id']) is str and re.fullmatch('[0-9]{3}', r['id']) is not None)
        need(r['id'] not in ids)
        ids.add(r['id'])
        need(type(r['level']) is str and r['level'] in ('INFO','WARN','ERROR'))
        need(type(r['latency_ms']) is int and 0 <= r['latency_ms'] <= 60000)
        need(type(r['cached']) is bool)
        need(type(r['note']) is str and re.fullmatch('[ -~]{0,80}', r['note']) is not None)
    return rows

def canonical(value):
    return json.dumps(value, sort_keys=True, ensure_ascii=True,
                      separators=(',',':'), allow_nan=False)

try:
    mode, source, severity, minimum, *rest = sys.argv[1:]
    need(severity in ('INFO','WARN','ERROR'))
    need(re.fullmatch('0|[1-9][0-9]{0,4}', minimum) is not None)
    n = int(minimum)
    need(n <= 60000)
    rows = records(source)
    if mode == 'verify':
        need(len(rest) == 1)
        expected = []
        for r in rows:
            if r['level'] == severity and r['latency_ms'] >= n:
                expected.append(dict(request_id=r['id'], severity=r['level'],
                                     latency_ms=r['latency_ms'], cached=r['cached']))
        need(canonical(load(rest[0])) == canonical(expected))
    else:
        need(mode == 'validate' and not rest)
except (ValueError, OSError, TypeError, RecursionError):
    print('rejected by local JSON contract', file=sys.stderr)
    sys.exit(2)
PYCODE
printf '%s\n' '[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":false}]' > expected/one.json
printf '%s\n' '[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":false},{"request_id":"003","severity":"ERROR","latency_ms":80,"cached":false}]' > expected/two.json
printf '%s\n' '[]' > expected/none.json
cat > report.jq <<'JQ'
map(select(.level == $wanted and .latency_ms >= $minimum)
    | {request_id:.id,severity:.level,latency_ms,cached})
JQ
```

Expected: no stdout, status 0. The oracle uses the standard-library decoder and independent procedural selection instead of the jq program. It checks parsed values, including array order and exact key set; the hand-written golden fixtures provide a separate byte oracle for baseline cases. It is still bounded, not independently certified.

### B10 — validated publication function and successful outputs

```bash
make_report() (
  set -o pipefail
  source=$1; wanted=$2; minimum=$3; destination=$4
  # Only simple names of owned synthetic input and output files.
  [[ $source =~ ^input/[a-zA-Z0-9_-]+\.json$ ]] || exit 2
  [[ $destination =~ ^output/[a-zA-Z0-9_-]+\.json$ ]] || exit 2
  [[ -f $source && ! -L $source ]] || exit 2
  [[ ! -e $destination && ! -L $destination ]] || exit 2
  timeout 10s python3 check.py validate "$source" "$wanted" "$minimum" || exit 2
  tmp=$(mktemp output/.stage.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  timeout 10s jq -c --arg wanted "$wanted" --argjson minimum "$minimum" \
      -f report.jq "$source" > "$tmp" || exit 1
  timeout 10s python3 check.py verify "$source" "$wanted" "$minimum" "$tmp" || exit 2
  # This is an owned, private, single-writer directory, not a race-safe protocol.
  [[ ! -e $destination && ! -L $destination ]] || exit 2
  mv -T -- "$tmp" "$destination" || exit 1
)
make_report input/events.json ERROR 100 output/one.json
make_report input/events.json ERROR 0 output/two.json
make_report input/events.json WARN 1 output/none.json
make_report input/empty-array.json ERROR 0 output/empty-source.json
cmp output/one.json expected/one.json
cmp output/two.json expected/two.json
cmp output/none.json expected/none.json
cmp output/empty-source.json expected/none.json
cat output/one.json output/two.json output/none.json output/empty-source.json
```

Expected:

```text
[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":false}]
[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":false},{"request_id":"003","severity":"ERROR","latency_ms":80,"cached":false}]
[]
[]
```

Each run uses a new destination. `mktemp` creates the owned stage in the destination directory; `mv -T` treats the destination as a file path. The local single-writer premise prevents a collision between the last check and rename in this exercise; this is not an adversarial race guarantee, multi-file transaction, or crash-durability guarantee. Inputs must not change during validation and transformation. A timeout bounds elapsed runtime, not total memory or output bytes; the small admitted data and fixed program bound these demonstrations. No claim of production hardening.

### B11 — negative fixtures and rejection evidence

```bash
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"cached":false,"note":"a"},{"id":"002","level":"INFO","latency_ms":"20","cached":false,"note":"b"}]' > input/bad-unselected.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"note":"a"}]' > input/missing.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"cached":null,"note":"a"}]' > input/null.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":true,"cached":false,"note":"a"}]' > input/bool-number.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":60001,"cached":false,"note":"a"}]' > input/range.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":1.0,"cached":false,"note":"a"}]' > input/float.json
printf '%s\n' '[{"id":"001","id":"002","level":"ERROR","latency_ms":100,"cached":false,"note":"a"}]' > input/dup-key.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"cached":false,"note":"a"},{"id":"001","level":"INFO","latency_ms":0,"cached":true,"note":"b"}]' > input/dup-id.json
printf '%s\n' '[{"id":1,"level":"ERROR","latency_ms":100,"cached":false,"note":"a"}]' > input/id-type.json
printf '%s\n' '[{"id":"001","level":"DEBUG","latency_ms":100,"cached":false,"note":"a"}]' > input/bad-level.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"cached":false,"note":"a","extra":1}]' > input/extra.json
printf '%s\n' '[] []' > input/multiple.json
printf '%s\n' '[{"id":' > input/broken.json
printf '%s\n' '{}' > input/wrong-root.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":NaN,"cached":false,"note":"a"}]' > input/nan.json
printf '\377' > input/bad-utf8.json
printf '%s\n' '[{"id":"001","level":"ERROR","latency_ms":100,"cached":false,"note":"\ud800"}]' > input/surrogate.json
: > input/empty-file.json
sha256sum input/*.json > expected/input.sha256
for name in bad-unselected missing null bool-number range float dup-key dup-id id-type bad-level extra multiple broken wrong-root nan bad-utf8 surrogate empty-file; do
  if make_report "input/$name.json" ERROR 100 output/rejected.json 2>output/rejection.err; then
    echo "Unexpected acceptance: $name" >&2; exit 1
  else
    [ "$?" -eq 2 ] || exit 1
  fi
  [[ ! -e output/rejected.json && ! -L output/rejected.json ]] || exit 1
  printf 'rejected: %s\n' "$name"
done
for bad in 01 -1 60001 true; do
  if make_report input/events.json ERROR "$bad" output/rejected.json 2>output/rejection.err; then exit 1; fi
  [[ ! -e output/rejected.json && ! -L output/rejected.json ]] || exit 1
done
if make_report input/events.json DEBUG 0 output/rejected.json 2>output/rejection.err; then exit 1; fi
[[ ! -e output/rejected.json && ! -L output/rejected.json ]]
if make_report input/events.json ERROR 100 output/one.json; then exit 1; fi
cmp output/one.json expected/one.json
sha256sum -c expected/initial.sha256 > output/initial-integrity.log
sha256sum -c expected/input.sha256 > output/integrity.log
printf 'input hashes verified: %s\n' "$(wc -l < output/integrity.log)"
```

Expected: 18 `rejected: NAME` lines in loop order, then `input hashes verified: 23`. Four invalid thresholds, invalid severity and existing destination are additionally rejected. The most important case is `bad-unselected`: filtering first would hide the malformed INFO row. Capture status immediately inside `else` and distinguish contract failure from execution failure. A hash comparison demonstrates byte preservation relative to a trusted baseline, not semantic validity. The first manifest is created in B01 before any transformations; the second includes the additional negative fixtures. Both are checked after execution. Authoring independently compared the initial fixtures and all manifest hashes.

### B12 — verification must catch semantically wrong but valid output

```bash
printf '%s\n' '[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":0}]' > output/wrong.json
if python3 check.py verify input/events.json ERROR 100 output/wrong.json 2>output/verify.err; then exit 1; fi
printf '%s\n' '[{"request_id":"002","severity":"ERROR","latency_ms":240,"cached":false,"note":"SYNTHETIC-B"}]' > output/leak.json
if python3 check.py verify input/events.json ERROR 100 output/leak.json 2>output/verify.err; then exit 1; fi
printf '%s\n' '[]' > output/wrong-empty.json
if python3 check.py verify input/events.json ERROR 100 output/wrong-empty.json 2>output/verify.err; then exit 1; fi
cmp output/one.json expected/one.json
stage_files=$(find output -maxdepth 1 -name '.stage.*' -print)
[ -z "$stage_files" ]
printf '%s\n' 'wrong type, unexpected field, missing record rejected; no stage remains'
```

Expected:

```text
wrong type, unexpected field, missing record rejected; no stage remains
```

Evidence is not just a successful command: demonstrate wrong-type, extra-field and missing-record rejection by the checker. The project does not claim production privacy, external review, concurrency protection or durability. Do not use cleanup patterns on shared directories; keep the lab for review and later remove only its identified owned workspace according to module policy.

## 8. Troubleshooting and engineering decisions

| Symptom | Likely cause | Diagnostic and fix |
|---|---|---|
| Unexpected separate JSON values | `.[]` emitted a stream | Predict cardinality; collect with `map` or brackets when a single array is required. |
| Empty file with successful status | `select` produced no results | Compare with contract; count parsed outputs; use `-e` appropriately. |
| `[]` with status 0 | Valid empty array | Do not classify as failure unless nonempty is required. |
| String latency passes threshold | Cross-type ordering | Check type and range before numeric comparisons; reject malformed input. |
| Cache miss becomes true | Used `// true` | Explicit presence and Boolean validation; do not replace false. |
| Field appears as null | Missing selector or actual null | `has`, type check, reject if required. |
| Output loses ID leading zeros | Numeric conversion | Keep ID as string, verify expected type and value. |
| Extra private field appears | Blocklist missed a new field | Construct exact output keys and independently verify. |
| jq compile error | Missing quotes/braces or invalid expression | Reduce to one trusted literal and inspect stderr; check version. |
| Variable not found | Shell expanded `$wanted` or wrong binding | Single-quote jq code; use named arguments. |
| Output exists despite error | Late parse/write error | Separate stage from final report; discard failed stage. |
| Memory grows | Large input/output array | Bound data; choose a format-aware record stream in later lessons. |

Troubleshooting sequence: reproduce using minimal synthetic input → record version and scope → inspect encoding and parsed types → test each filter and predicted cardinality → capture exit status/stderr → verify full expected values and counts → correct one cause → rerun positive and negative cases. Never repair a report by silently dropping malformed rows.

## 9. Industry applications and trade-offs

- Software/backend: select only API response fields needed for a diagnostic; maintain type and ordering contracts.
- Data engineering: project and normalize a bounded extract before handing off to the correct ETL tool; preserve provenance and reject bad records before filtering.
- DevOps/SRE/platform: extract health or status attributes from synthetic service reports; never use raw untrusted values as shell commands or logs.
- ML/MLOps: preserve string dataset identifiers and labels, explicitly handle null and zero; no feature training here.
- AI/LLM/agent infrastructure: produce allowlisted event summaries without prompts, credentials or raw completions; event selection is not a request-level rate or privacy guarantee.

jq is convenient for compact, readable transforms of bounded JSON. A larger program may be preferable for complex schema enforcement, audited libraries, stateful processing or richer tests. `map` materializes results; a pipeline may allocate additional copies, and per-record output still requires parsing the input value. For example 100 records × assumed 256 serialized bytes = 25,600 bytes ≈ 25 KiB, excluding container syntax and memory overhead; this is a calculation, not measured RSS. Choose filters for clarity and correctness, measure later (Files 35 and 38). No benchmark or production-scale claim. Native Linux, WSL, VM and containers require locally verified versions, permissions and filesystem behavior; examples are Bash/GNU-oriented, not PowerShell/cmd or generic POSIX shell scripts. Other jq builds and platforms untested.

## 10. Independent practice, recall and mastery

Complete without copying the guided solution; predict values first, then consult the manual and execute in a new private workspace.

1. For `[1,3,5]`, predict `.[]|select(.>2)`, `[.[]|select(.>2)]`, and `map(., .+1)`. Record how many JSON values and array elements each produces.
2. Build a new five-event array with leading-zero IDs, two ERROR records at 0 and 500 ms, a WARN at 500 ms, two INFO rows and both Boolean values. Filter ERROR at inclusive 500 ms and construct only the four output fields. Write an independent expected array before executing.
3. Add an invalid INFO row whose `cached` is a string. Prove your strict preflight rejects it even when selecting ERROR. Compare the original input hashes.
4. Demonstrate missing versus null versus false using `has` and a conditional. Explain why `// true` is incorrect for a Boolean cache result.
5. Use an arbitrary synthetic string containing quotes, spaces and `$` through `--arg`; prove it is returned as data. Explain why `--argjson` is wrong for a raw non-JSON string.
6. Construct a valid zero-match case and a malformed input case. Record exit statuses, output shapes and the publication decision. Add a wrong expected output and verify rejection.
7. Explain the difference between a single compact JSON array and multiple compact JSON objects. Do not claim JSONL framing until File 30.

### Answer cues (read only after attempting)

1. Two values 3 and 5; one array `[3,5]`; one array `[1,2,3,4,5,6]`.
2. One retained ERROR at 500; the WARN with identical duration is excluded. No `note` field. IDs and Boolean values unchanged.
3. Entire run rejected, no new final output. Source hash unchanged. Rejecting malformed unselected data is mandatory.
4. Absence detected by `has`, explicit null remains null, false remains Boolean false.
5. String binding preserves text rather than evaluating it. Typed input must be valid JSON plus application constraints.
6. Valid empty array is a successful value; malformed input must not publish even if it produced partial output.
7. One array is one value, while each emitted object is a separate value. Serialization alone does not prove record framing.

### Assessment rubric (proposed lesson-local gate)

| Criterion | Points | Evidence |
|---|---:|---|
| Filter semantics and cardinality | 20 | Trace inputs and output values manually. |
| Selection, projection and typing | 25 | Independent exact output and threshold boundary. |
| Safe parameters and missing/null/false | 15 | Correct bind and default policy. |
| Failure handling and data integrity | 25 | Invalid unselected row, collision, wrong output and hashes. |
| Explanation and reproducibility | 15 | Version, commands, assumptions, statuses, limitations. |

Minimum 80/100 overall and all safety/correctness gates. Veto on silent rejection, unintended overwrite, unexpected data exposure, wrong output accepted, or unsupported claim of verified behavior. Learner results remain pending. Evidence template: date, lab path (sanitized), tool versions, input contract, expected result, actual stdout/stderr and status, record counts, hashes, negative cases, remediation and remaining limitations. Carry to Lab 06, learning-notes and command recall; do not mark entire module mastered from this exercise.

## 11. Technical sources and verification boundaries

Retrieved 2026-12-05; targeted checks of version-matched documentation and related references, not exhaustive line-by-line standards certification. Original examples and calculations are independently authored. Official jq manual and Debian's manual corroborate core jq operations; RFC 8259 establishes JSON grammar and interoperability limits; Bash documentation corroborates quoting and pipeline status; Python's documentation supports the supplied oracle's hooks. Local execution provides version-specific evidence.

- [S1] jq 1.7 manual — https://jqlang.org/manual/v1.7/ — filters, `map`, `map_values`, `select`, operators, `as`, `--arg`, `--argjson`, `-e`, quoting. Opened and relevant sections located.
- [S2] Debian trixie jq(1) — https://manpages.debian.org/trixie/jq/jq.1.en.html — corroborating syntax, select, output model and flags. Opened and relevant sections located.
- [S3] RFC 8259 — https://www.rfc-editor.org/rfc/rfc8259 — JSON types, number grammar, encoding, member uniqueness recommendation, interoperability. Opened.
- [S4] GNU Bash reference manual — https://www.gnu.org/software/bash/manual/bash.html — single quoting, pipeline exit behavior. Search extract; corroborating Debian manual https://manpages.debian.org/trixie/bash/bash.1.en.html (search extract).
- [S5] Python 3.13 json documentation — https://docs.python.org/3.13/library/json.html — decoding, object_pairs_hook, parse_float, parse_constant, resource cautions. Opened; patch version differs from local interpreter.

- [S6] mktemp(1) — https://man7.org/linux/man-pages/man1/mktemp.1.html — temporary file creation. Opened.
- [S7] mv(1) — https://man7.org/linux/man-pages/man1/mv.1.html — rename and target-file option. Opened.

Direct retrieval of GNU `mktemp` and `mv` manual pages failed. Alternative manual pages and local execution were used; no claim of exhaustive filesystem behavior. Relevant prior lessons supply foundational context; exact upstream reference revision unavailable. No external dataset, hardware or installation used.

## 12. Authoring execution evidence and review

Reference environment: Debian GNU/Linux 13 (trixie), jq 1.7, Bash 5.2.37, GNU Coreutils 9.7, CPython 3.13.5. Execution used an isolated temporary directory owned by `nobody`, a clean environment, restricted system PATH, C locale, no profiles, no network or installation, and a 35-second outer process timeout. The complete 12 Bash blocks were extracted from the actual Markdown and syntax-checked, then executed in sequence in one shell. Results are from the authoring environment, not the learner's machine.

| Block | Result | Observed evidence |
|---|---|---|
| B01 | Pass | jq-1.7; five initial fixtures hashed. |
| B02 | Pass | 10, 16, collected array, multi-result map, empty array. |
| B03 | Pass | Object/array map and map_values behavior. |
| B04 | Pass | Two ERROR events, inclusive threshold, string comparison hazard, truthiness. |
| B05 | Pass | False/null/absence distinction and fallback. |
| B06 | Pass | Exact projected and derived field values. |
| B07 | Pass | Typed parameter and literal quoted text preserved. |
| B08 | Pass | No output status 4, empty array status 0, late parse failure status 5 with one output line. |
| B09 | Pass | Trusted filter and independent checker created. |
| B10 | Pass | Four output files match golden bytes and independent semantic oracle. |
| B11 | Pass | 18 malformed or incompatible inputs, four invalid thresholds, invalid severity, existing destination rejected; 23 hashes. |
| B12 | Pass | Three syntactically valid but incorrect outputs rejected; no owned stage remains. |

All 12 blocks completed, all 12 `bash -n` checks passed, and all 12 expected stdout sequences matched exactly after correction. B11's 23 input hashes were independently recomputed using Python SHA-256; five initial fixtures were also compared with independently reconstructed expected content. Four successful reports were compared to the hand-written byte oracles and an additional independently calculated semantic oracle. Existing destination preserved. The 18 bad-input cases include malformed syntax, multiple documents, invalid UTF-8, unpaired surrogate, wrong root, nonstandard numbers, wrong types, missing/extra fields and duplicate names/IDs. No learner exercise or module-wide project run is claimed.

### Additional fault and boundary checks (separate private test workspace)

| Test | Observed result |
|---|---|
| Trusted test filter emits `[]`, then raises a synthetic error | Status 1 from wrapper; no final report. |
| Trusted test filter returns incorrect `[]` successfully | Checker rejects; wrapper status 2, no final report. |
| Input exceeds 65,536 bytes | Rejected, status 2. |
| Array contains 101 records | Rejected, status 2. |
| Destination is a symlink | Rejected, status 2; symlink retained. |
| Destination is a directory | Rejected, status 2; directory retained. |

Six of six additional checks passed. The separate harness changed only its own disposable filter copy, restored it, and confirmed baseline output, initial hashes and no stage remaining. This is fault injection, not a real production failure. All nine earlier lesson files were SHA-256-compared before/after this authoring task and were unchanged.

### Calculation and correction/re-review

- Three inputs minus one excluded = two retained; two outputs per two inputs = four results.
- 1/4 = 25%; 2/4 = 50%; 240/1000 = 0.24 seconds; 100 × 256 = 25,600 bytes = 25 KiB, not a measured memory figure.
- First execution showed B08's late parser error returned 5, not the draft's 4. Corrected the expected status, clarified that `-e` value statuses presume otherwise successful processing, and added the pre-transform hash manifest. Reran all 12 blocks and exact stdout comparisons successfully. Ran the six additional fault/boundary cases separately. No known discrepancy remains in the tested outputs. General jq conformance, other platforms, concurrent writers, crash behavior, full module/prerequisite review and learner performance remain unverified.


## 13. Mandatory quality assurance register

All 76 criteria from the attached module-level prompt are enumerated below with lesson-specific applicability. **Bounded pass** means tested in this reference environment only. **Addressed** means instructional coverage, not exhaustive validation. **Conditional** means a verification requirement remains open. **Outside scope** means owned by other scheduled files, not a module-wide pass.

| # | Review criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Applicable requirements addressed; exact upstream and exhaustive verification unavailable. |
| 2 | Curriculum alignment | Bounded pass | Exact target subtree matches three available references. |
| 3 | Project tree coverage | Bounded pass | 59-file module inventory and exact target path; other files not generated here. |
| 4 | Topic completeness | Addressed | All File 29 roadmap objectives included; external comprehensive review pending. |
| 5 | Technical accuracy | Bounded pass | 12 actual runnable blocks and extra checks; version-specific. |
| 6 | Source verification | Conditional | Seven targeted source entries; direct GNU pages unavailable; full cross-source review pending. |
| 7 | Learning sequence | Addressed | Prerequisites, progressive blocks and independent assessment. |
| 8 | Beginner accessibility | Addressed | Plain language, traces and supplied oracle; no Python learning prerequisite. |
| 9 | Technical depth | Addressed | Cardinality, object shape, parameter types and validation trade-offs. |
| 10 | Text and binary data accuracy | Addressed | Reuse bytes and values; no binary re-teaching. |
| 11 | Character encoding accuracy | Bounded pass | UTF-8 and surrogate rejection in restricted contract. |
| 12 | Data-volume calculation accuracy | Addressed | Selection fractions and volume calculation checked. |
| 13 | Large-file inspection | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 14 | Grep accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 15 | Regular expression accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 16 | Shell quoting accuracy | Bounded pass | Fixed filters, quoted named arguments; B07. |
| 17 | Ripgrep accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 18 | Field-extraction accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 19 | Dataset combination accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 20 | Sorting accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 21 | Locale-dependent behavior | Addressed | Pinned C locale, ASCII schema; other locales untested. |
| 22 | Deduplication accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 23 | Character transformation | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 24 | Sed accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 25 | Safe file editing | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 26 | AWK processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 27 | AWK transformation accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 28 | Aggregation accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 29 | Bulk-processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 30 | Filename-handling safety | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 31 | Stream splitting and formatting | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 32 | Binary inspection accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 34 | Base64 accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 35 | Line-ending normalization | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 36 | CSV and TSV accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 37 | Structured CSV parsing | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 38 | JSON format accuracy | Bounded pass | JSON types reused; strict local parse policy and typed equality. |
| 39 | Jq processing accuracy | Bounded pass | B02–B10 filter/map/select/object construction and parameter tests. |
| 40 | JSONL processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 41 | YAML processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 42 | Yq implementation compatibility | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 43 | Compressed-stream processing | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 44 | Log-processing accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 45 | Data-validation accuracy | Bounded pass | All-row validation; 18 invalid-input cases, parameter rejection and caps. |
| 46 | Data-transformation correctness | Bounded pass | Four golden outputs and three deliberately incorrect outputs rejected. |
| 47 | Streaming and memory behavior | Addressed | Input/output array memory and bounded workload; no measured RSS. |
| 48 | Pipeline failure handling | Bounded pass | B08 late parse and extra injected late transform failure. |
| 49 | Safe output publication | Bounded pass | Private staging; failure, collision, symlink and directory checks; durability deferred. |
| 50 | Idempotency and reproducibility | Addressed | Stable array order, no overwrite; reproducibility conditions and limits. |
| 51 | Large-data processing | Addressed | Bounded array workload; large-data design owned by later files. |
| 52 | Data provenance accuracy | Addressed | Input hash manifest and evidence; full provenance File 39. |
| 53 | Data-integrity verification | Bounded pass | 23 fixture hashes plus five initial fixture checks; four golden outputs. |
| 54 | ETL project accuracy | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 55 | ML dataset profiling | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 56 | AI inference log-analysis project | Addressed | Foundational event projection, not full Project 03. |
| 57 | Command and pipeline verification | Bounded pass | 12 syntax and exact stdout checks; six additional fault/boundary checks. |
| 58 | Platform compatibility | Conditional | Reference Debian GNU/Linux only; WSL and other builds untested. |
| 59 | Troubleshooting methodology | Addressed | Section 8 troubleshooting sequence and negative tests. |
| 60 | Evidence integrity | Bounded pass | Observed outputs, predictions, estimates and limits distinguished. |
| 61 | Practical applicability | Addressed | Guided project and independent exercises. |
| 62 | Practical safety and accessibility | Addressed | Private non-root sandbox, bounded data; learner admission pending. |
| 63 | Data protection | Bounded pass | Input hashes and no overwrite; failure cleanup. |
| 64 | Security and privacy | Addressed | Allowlisted fields, synthetic data, fixed trusted programs; no universal privacy guarantee. |
| 65 | Redaction correctness | Outside scope | Owned by another scheduled lesson or module; no module-wide pass claimed. |
| 66 | Resource and cost awareness | Addressed | 64 KiB, 100 rows, 10 MiB scratch and timeout; no paid compute. |
| 67 | Laboratory coverage | Addressed | Lab 06 handoff only; lab file separate. |
| 68 | Practical project coverage | Addressed | Mini-project completed in test environment; module projects pending. |
| 69 | Supporting document coverage | Addressed | Evidence template and supporting file handoff. |
| 70 | Prerequisite management | Conditional | Dependencies mapped; exact prior upstream revision unavailable. |
| 71 | Scope management | Addressed | Grouping/JSONL, YAML and pipeline depth deferred. |
| 72 | Learning outcomes | Addressed | Measurable outcomes. |
| 73 | Assessment coverage | Addressed | Seven independent tasks and rubric with veto. |
| 74 | Industry relevance | Addressed | Relevant engineering applications within foundational scope. |
| 75 | Structural consistency | Bounded pass | Original path and nine prior file hashes verified. |
| 76 | Objective fulfillment | Conditional | Lesson reviewed; outstanding portability and upstream requirements. |

**Finalization and freeze:** reviewed lesson candidate; unconditional freeze withheld pending exact upstream reference revision, exhaustive conformance and cross-platform verification, and inherited outstanding gates. The course's previous unresolved native utility tests remain unresolved. Learner mastery is pending. The synthetic fixtures, input/output contract, independent checker, resource budgets and rubric are lesson-specific decisions. Only explicit authorization permits subsequent modification with a new review. No earlier files modified.

**Next scheduled file (30/59), subject to outstanding freeze requirements:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`.
