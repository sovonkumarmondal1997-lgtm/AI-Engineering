# 34 — Data validation: empty files, missing values and schema awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 34/59 · Version 1.0 · 2026-12-05 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, curriculum placement and learning outcomes

Data validation is the process of checking whether input or output satisfies an explicitly declared contract. A syntactically legal file can still contain the wrong data. A command may return success while silently omitting records. The goal is not to make every input pass, but to reliably distinguish acceptable data, unacceptable data and unavailable evidence.

The attached roadmap's File 34 requires checking byte emptiness, required columns/keys, field types, allowed categories, units, null policies, uniqueness, record counts and value ranges, with explicit rejection and independent output verification. The complete 59-file module tree (39 lessons, 8 labs, 3 projects and 9 supporting documents; 12 child directories) matches the attached `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` after removing ancestor indentation. The exact `Computer_Fundamentals(2).md` revision cited in the original prompt remains unavailable. The prompt's roadmap-level requirements are applied to this one lesson, not to regenerating the roadmap.

| Prerequisite | Required entry skill |
|---|---|
| Stage 0 digital data, filesystem and OS foundations | Explain bytes, encoding, file and process status |
| Stage 1 overview and Modules 01–02 | Use private directories, quoting, permissions, checksums and shell statuses |
| Files 01–03, 16 | Distinguish byte count, physical lines and logical records; validate before arithmetic |
| Files 26–27 | Explain why CSV needs a format-aware parser |
| Files 28–30 | Use jq types, `has`, `all`, `select`, JSONL framing |
| Files 31–33 | Recognize parser variation, incomplete decoded streams and invalid log fields |

If an entry skill is missing, revisit the relevant topic. Subsequent Files 35–39 deepen streaming/memory, failure propagation, staging and rename, large sorting and manifests. Lab 05/06 use parser validation; Lab 08 combines validation and safe publication. All three module projects reuse the checks here. Later data engineering owns distributed quality platforms and schema evolution at scale; ML curricula own statistical profiling and model-data evaluation. No Python programming, databases or cloud services are required to understand this lesson; a supplied reference helper is used as a test oracle, not a new programming prerequisite.

**Learning outcomes:** independently define a record contract; distinguish missing file, zero bytes, whitespace and legitimate empty data; separate missing, null, blank, zero and false; validate framing, types, required keys, ranges, uniqueness and cross-field rules; calculate rejection counts correctly; detect late failure; preserve old output and verify a derived report with a separate oracle.

Study sequence: read theory → predict examples → run in the private sandbox → compare statuses and bytes → inject failures → complete mini-project → independent task. Suggested time: 3–4 hours plus review (author estimate, not measured).

## 2. The validation stack

```text
Approved input path
   |  existence, type, readability, size, authorization
   v
Bytes -> encoding / framing -> parse -> schema -> semantic checks
   |          |                  |         |          |
   +----------+------------------+---------+----------+--> reject / diagnose
                                                      |
                                   complete valid records
                                                      v
                                   transform -> verify output
                                                      |
                                      publish only after all gates
```

A schema defines expected structure and types; an application contract also specifies units, allowed values, required counts, uniqueness, semantics, privacy and behavior on failure. A parser interprets bytes according to a format; it does not know the business meaning. A checksum compares bytes against a trusted reference, not correctness of values. [S1–S6]

| Layer | Example failure | Suitable first check |
|---|---|---|
| Access | File absent or permission denied | `test -f`, actual open, scoped path |
| Byte shape | Zero-length, bad UTF-8, unexpected BOM | `wc -c`, bounded byte/encoding inspection |
| Framing | Two documents instead of one; blank JSONL line | Format-aware reader with explicit document count |
| Syntax | Unclosed quote or object | Parser, full input read and status |
| Structural | Duplicate header, missing property, wrong array/object | Schema or explicit assertions |
| Semantic | Negative latency, unknown severity, duplicate ID | Range, vocabulary and uniqueness checks |
| Cross-field | End before start, status inconsistent with result | Compare related values under stated rules |
| Cross-dataset | Foreign key not present in approved reference | Validated key join and cardinality checks |
| Output | Correct shape but wrong total | Independent golden result and reconciliation |

Never confuse file size with logical record count. A JSON array can have zero entries and still be nonempty in bytes. A header-only CSV can be syntactically valid and intentionally empty. A missing file is not an empty dataset. A successful check of one preview is not validation of the full input. If record framing breaks before count is known, record the logical count as unknown, not zero.

### 2.1 Value semantics

| Input | Present? | Type | Meaning depends on contract |
|---|---|---|---|
| `{}` (field absent) | No | none | Missing property |
| `{"v":null}` | Yes | null | Explicit absence/unknown |
| `{"v":""}` | Yes | string | Empty string |
| `{"v":" "}` | Yes | string | Whitespace-only string |
| `{"v":0}` | Yes | number | Valid zero if allowed |
| `{"v":false}` | Yes | boolean | Valid negative Boolean |
| `{"v":"0"}` | Yes | string | String identifier or text, not numeric zero |
| `{"v":[]}` | Yes | array | Empty collection |

Do not normalize all eight into one category. `has` tests presence; `type` tests representation. jq's `//` falls back on false or null (and can use fallback for missing), so it is not a generic missing-only default. Use an explicit presence decision. CSV does not define a universal null token; empty fields, literal `NULL`, absent columns and whitespace need a dialect/contract. JSON Schema `required` is separate from a property's allowed types; `properties` does not by itself make them mandatory. `additionalProperties` controls unspecified properties. JSON Schema integer semantics allow 1.0 as integral; this lesson's stricter input contract later rejects decimal/exponent notation. [S1–S4, S7]

## 3. Safe laboratory admission and fixtures

Use a dedicated non-root Bash process in an approved local Linux/WSL guest-native directory or unprivileged container. No sudo, installations, production logs, personal data, real transaction data or network. Admit the actual `jq`, `python3`, `awk`, `cmp`, `wc`, `sha256sum`, `mktemp`, `ln`, `timeout` binaries from trusted packages; use local manuals and verify versions. Verify working directory, free space (`df -h .`), inode availability (`df -i .`) and ordinary-user identity. The fixtures are <64 KiB each; use a 64 KiB input cap and 1,000 records per document in the project, <1 MiB synthetic input total, 10 MiB scratch and 10-second timeout per tool invocation; allow 90 seconds for the full regression loop. These are teaching limits, not measured capacity. A timeout does not bound every resource. Do not process hostile input; sandbox memory/CPU restrictions beyond these are not implemented. Use fresh directories and do not rerun individual write blocks against valuable files.

Run the blocks in order in the same dedicated shell; stop if unexpected error, mismatch or unavailable tool. The setup enables `pipefail` and `errexit`; expected failing commands are deliberately handled in `if` or `||`. Preserve stdout and stderr separately. The author harness uses a fresh private directory, no profile, non-root user and bounded time. The following setup writes only synthetic files. `python3` in the fixture generator is supplied code; study the resulting data, not Python syntax.

### 3.1 Setup and synthetic inputs

```bash
if [ "$(id -u)" -eq 0 ]; then echo 'Non-root lab required' >&2; exit 1; fi
set -euo pipefail
umask 077
export LC_ALL=C
for tool in jq python3 awk cmp wc sha256sum mktemp ln timeout find cut cp mv; do
  command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./validation-lab.XXXXXX)
cd -- "$lab"
mkdir input output scratch
: > input/empty.json
printf ' \n\t' > input/whitespace.json
printf '[]\n' > input/empty-array.json
printf '[{"id":"r1","level":"INFO"},{"id":"r2","level":"ERROR"}]\n' > input/events.json
printf 'false\ntrue\n' > input/two-docs.json
printf 'id\tamount_cents\n001\t0\n002\t1200\n' > input/simple.tsv
printf 'id\tamount_cents\n003\t\n' > input/missing.tsv
printf 'id\tamount_cents\n' > input/header-only.tsv
printf 'id,name\n1,"Doe, Jane"\n' > input/quoted.csv
python3 - <<'PY2'
import json
from pathlib import Path
p = Path('input')
rows = [dict(id='r1', level='INFO', latency_ms=0, retry=False),
        dict(id='r2', level='ERROR', latency_ms=200, retry=True, note=None),
        dict(id='r3', level='INFO', latency_ms=100, retry=False, note='ok')]
def save(name, data):
    (p/name).write_text(json.dumps(data,separators=(',',':'))+'\n', encoding='utf-8')
save('valid.json',rows)
save('reordered.json',rows[::-1])
save('boundary.json',[dict(id='r9',level='ERROR',latency_ms=60000,retry=False)])
for name, change in {
    'bad-type': {'latency_ms':'0'}, 'bad-null': {'latency_ms':None},
    'bad-negative': {'latency_ms':-1}, 'bad-range': {'latency_ms':60001},
    'bad-float': {'latency_ms':1.0}, 'bad-bool-num': {'latency_ms':False},
    'bad-id': {'id':''}, 'bad-id-type': {'id':1}, 'bad-level': {'level':'WARN'},
    'bad-retry': {'retry':0}, 'bad-note': {'note':''}, 'bad-note-space': {'note':'  '},
    'bad-extra': {'secret':'synthetic'}, 'bad-duplicate-id': {'id':'r2'}
}.items():
    save(name+'.json',[dict(rows[0], **change),*rows[1:]])
save('bad-missing.json',[{k:v for k,v in rows[0].items() if k!='latency_ms'},*rows[1:]])
save('bad-nonobject.json',[False,*rows[1:]])
save('bad-root.json',rows[0])
(p/'bad-syntax.json').write_bytes(b'[{"id":')
(p/'bad-duplicate-key.json').write_bytes(b'[{"id":"r0","id":"r1","level":"INFO","latency_ms":0,"retry":false}]')
(p/'bad-nan.json').write_bytes(b'[{"id":"r1","level":"INFO","latency_ms":NaN,"retry":false}]')
(p/'bad-utf8.json').write_bytes(b'["\xff"]')
(p/'bad-bom.json').write_bytes(b'\xef\xbb\xbf'+(p/'valid.json').read_bytes())
(p/'bad-multi.json').write_bytes((p/'valid.json').read_bytes()+b'[]\n')
(p/'bad-oversize.json').write_bytes(b' '*65537)
save('bad-many.json',[dict(id=f'r{i}',level='INFO',latency_ms=0,retry=False) for i in range(1001)])
PY2
sha256sum input/* > scratch/original.sha256
fixture_count=$(find input -maxdepth 1 -type f | wc -l)
printf 'fixtures=%s\n' "$fixture_count"
```

Expected stdout (predicted; compare with §12):

```text
fixtures=37
```

The project fixtures include valid and intentionally invalid values. The first hash manifest is a snapshot of the exact synthetic inputs. This use of a glob is restricted to fixed author-created filenames in a private directory; it is not a general arbitrary-filename manifest protocol. File 39 owns that detail.

## 4. File presence, emptiness and record counts

`test -f` checks regular-file type (follows a symlink); `test -s` checks nonzero size, not content validity; `test -r` is a readability indication, not proof a later open will succeed. Actual opening can fail. Use a trusted single-owner tree; symlink and race handling require additional controls. The examples explicitly refuse symlink inputs in the project. `wc -c` counts bytes; `wc -l` counts LF bytes, not CSV records or JSON array entries. [S8, S9, S11]

### 4.1 Distinguish empty, missing and nonempty

```bash
for f in input/absent.json input/empty.json input/whitespace.json input/empty-array.json; do
  if [ ! -f "$f" ]; then printf '%s: absent-or-not-regular\n' "$f"
  elif [ ! -s "$f" ]; then printf '%s: zero bytes\n' "$f"
  else printf '%s: %s bytes\n' "$f" "$(wc -c < "$f")"; fi
done
jq -c 'length' input/empty-array.json
```

Expected stdout (predicted; compare with §12):

```text
input/absent.json: absent-or-not-regular
input/empty.json: zero bytes
input/whitespace.json: 3 bytes
input/empty-array.json: 3 bytes
0
```

The bytes in `[]
` are `5b 5d 0a`, length 3, yet its parsed record count is 0. Whitespace also occupies three bytes, but does not form a complete JSON value. A source may legitimately deliver no events in a time window; accept `[]` only when that contract allows it. This mini-project requires a nonempty batch. If source emptiness is unexpected, escalate rather than fabricating a zero-count report.

## 5. jq schema checks and failure modes

The roadmap's original example uses a Boolean predicate. `jq -e FILTER FILE` gives a nonzero status when the last output is false/null, or when no result was produced; parse/runtime errors are separately nonzero. `all(generator; condition)` evaluates each generated item and is true on an empty generator. Use an explicit size condition when zero records are not allowed. [S1]

### 5.1 Original roadmap demonstration and vacuous truth

```bash
jq -e 'type=="array" and length>0 and all(.[]; type=="object" and (.id|type=="string") and (.level=="INFO" or .level=="ERROR"))' input/events.json
jq 'all(.[]; type=="object")' input/empty-array.json
if jq -e 'length>0 and all(.[]; type=="object")' input/empty-array.json; then exit 1; else printf 'empty-array status=%s\n' "$?"; fi
if jq -e . input/two-docs.json; then echo 'last-result status=0'; else exit 1; fi
jq -s -e 'length==1' input/two-docs.json || printf 'document-count status=%s\n' "$?"
```

Expected stdout (predicted; compare with §12):

```text
true
true
false
empty-array status=1
false
true
last-result status=0
false
document-count status=1
```

A successful exit with two documents is not proof of validity for a single-document input. A late parse error may also leave output; never publish streaming stdout before full status and checks. `-s` gathers parsed values, not a strict lexical JSON validator; it consumes memory proportional to input and is permitted here only after an explicit small size limit. A parser may discard duplicate keys or accept nonstandard numeric syntax. Strict duplicate detection must occur before those facts disappear. Reuse File 28's parser caveats.

### 5.2 Presence and type, not truthiness

```bash
printf '%s\n' '{}' '{"v":null}' '{"v":""}' '{"v":" "}' '{"v":0}' '{"v":false}' '{"v":"0"}' '{"v":[]}' |
  jq -c '{present:has("v"),type:(.v|type),value:.v}'
printf '%s\n' '{"v":false}' | jq -c '{naive:(.v//true),explicit:(if has("v") then .v else true end)}'
```

Expected stdout (predicted; compare with §12):

```text
{"present":false,"type":"null","value":null}
{"present":true,"type":"null","value":null}
{"present":true,"type":"string","value":""}
{"present":true,"type":"string","value":" "}
{"present":true,"type":"number","value":0}
{"present":true,"type":"boolean","value":false}
{"present":true,"type":"string","value":"0"}
{"present":true,"type":"array","value":[]}
{"naive":true,"explicit":false}
```

The missing field returns null on ordinary lookup; the explicit `present` flag preserves the distinction. Do not repair data by inventing defaults without policy. Defaults can turn missing latency into a false zero or a missing retry marker into false. Explicitly record any approved imputation as a derived value in later data engineering or ML work.

## 6. Tabular input and schema awareness

For simple TSV only, assume ASCII, LF, exactly two columns, literal tabs, no embedded tabs/newlines, exact ordered header, three-digit string IDs and integer cents 0–999999. This is a deliberately narrow grammar, not general TSV/CSV. AWK can validate it without type inference; the regex checks lexical form before arithmetic. A header-only file is rejected by this batch policy. CSV quoting requires a format-aware reader as taught in Files 26–27; never apply `-F ','` to arbitrary CSV. [S7, S12]

### 6.1 Bounded TSV validation and counterexample

```bash
cat > scratch/tsv-check.awk <<'AWK'
BEGIN { FS="\t" }
NR==1 { if ($0!="id\tamount_cents") bad=1; next }
{ if (NF!=2 || $1 !~ /^[0-9][0-9][0-9]$/ || $2 !~ /^[0-9]+$/ || length($2)>6 || seen["id:" $1]++) bad=1
  else { n++; total+=$2 } }
END { if (bad || n==0) exit 2; printf "rows=%d total_cents=%d\n",n,total }
AWK
awk -f scratch/tsv-check.awk input/simple.tsv
for f in input/missing.tsv input/header-only.tsv; do
  if awk -f scratch/tsv-check.awk "$f"; then exit 1; else printf '%s rejected status=%s\n' "$f" "$?"; fi
done
cut -d ',' -f2 input/quoted.csv
```

Expected stdout (predicted; compare with §12):

```text
rows=2 total_cents=1200
input/missing.tsv rejected status=2
input/header-only.tsv rejected status=2
name
"Doe
```

The final output is an intentional incorrect extraction: the real name is `Doe, Jane`. The TSV validator treats `001` as an identifier by prefixing its associative-array key, not a numeric value. It assumes the declared bounded fixture; for general files use a format-aware parser and check header uniqueness, missing and extra fields, encoding and record boundaries separately. The validator's sum is a teaching example (two records, total 1,200 cents); do not process arbitrary-sized or high-value financial data with unbounded AWK floating-point arithmetic. Actual money units must be specified; 1,200 cents = 12 currency units for a currency with 100 cents/unit.

## 7. Mini-project — validated AI service event-batch intake

**Problem:** a local service exports a JSON batch. A report must never turn malformed input into an apparent zero-event batch or a misleading success. Generate only a sanitized count report, no raw IDs or notes. This precursor to Projects 02–03 uses synthetic data, not operational inference logs.

### 7.1 Contract v1 (local teaching decision)

| Attribute | Required rule |
|---|---|
| File | Approved private regular file; not symlink; 1–65,536 bytes; UTF-8 without BOM |
| Document | Exactly one JSON array, 1–1,000 items; unique member names at every object level |
| `id` | Required ASCII string matching `r[0-9]{1,6}`, unique within this batch |
| `level` | Required string `INFO` or `ERROR` |
| `latency_ms` | Required integer token, 0–60,000 inclusive; unit milliseconds; reject decimal/exponent notation |
| `retry` | Required Boolean (false is valid) |
| `note` | Optional; absent or explicit null allowed and counted separately; otherwise 1–32 ASCII letters/digits/space/underscore/hyphen with a non-space character |
| Extra keys | Rejected; no unknown fields silently dropped |
| Failure | Reject entire batch; report reason category/index without raw values; no new published result |
| Output | Sorted-key compact JSON summary, one newline; no overwrite |

An ID must be unique here because the grain is one exported event per ID, not a request ID (File 33). Other datasets legitimately permit repeated request IDs. An integer-token restriction is intentionally stronger than generic JSON Schema integer semantics. Required does not mean non-null unless the value rule excludes null. A schema version in metadata does not certify compliance. Real evolution requires backward/forward compatibility decisions and explicit version migration, deferred to data engineering.

For reference, a JSON Schema fragment might say `{"type":"object","required":["id","level","latency_ms","retry"],"additionalProperties":false,"properties":{...}}`. The ellipsis denotes omitted property rules, not valid executable JSON. Full document count, duplicate-name detection, unique ID across rows and the integer-token rule are enforced separately in this lab. `uniqueItems` would compare entire array items, not just IDs. [S13] Do not install a schema engine here. [S2–S4]

### 7.2 Hand-calculated oracle

| id | level | latency_ms | retry | note state |
|---|---|---:|---|---|
| r1 | INFO | 0 | false | missing |
| r2 | ERROR | 200 | true | null |
| r3 | INFO | 100 | false | present text |

Input records = 3, accepted = 3, rejected = 0. INFO = 2, ERROR = 1, retry = 1, zero latency = 1, missing notes = 1, null notes = 1, non-null notes = 1. Total latency = 0+200+100 = 300 ms; mean = 300/3 = 100 ms. Error-event fraction = 1/3 ≈33.33%, not a customer failure rate. Maximum sum under our contract = 1,000 × 60,000 = 60,000,000 ms, exactly within ordinary binary64 safe integer range (2^53−1). The summary keeps integer counts and totals; calculate ratios downstream using declared rounding and denominator. A valid empty batch (not allowed here) would have undefined mean, not 0.

### 7.3 Independent parser and reference oracle

The supplied Python helper uses standard-library JSON to check original bytes, reject duplicate names and nonstandard constants, enforce document count and enforce this restricted contract. It refuses float tokens via a parser hook, including 1.0 and exponent notation. Python booleans are a subclass of integer, so `type(x) is int` is intentional. A strict UTF-8 decode precedes JSON parsing. The bounded flat schema excludes unpaired surrogate escapes via allowlisted string checks. It does not claim general JSON conformance, adversarial resource isolation or arbitrary schema support. Source version and interface: [S5]. Read its inputs, outputs and rejection categories; no Python programming knowledge required. The helper calculates an expected report independently of jq. Both validators share the declared contract, so independent implementation does not eliminate a shared specification mistake: compare with hand-calculated values too.

### 7.4 Create the supplied reference checker

```bash
cat > scratch/reference.py <<'PY2'
import json, re, sys
from pathlib import Path

def reject(reason):
    raise ValueError(reason)
def pairs(items):
    result = {}
    for key, value in items:
        if key in result: reject('duplicate-member')
        result[key] = value
    return result
def bad_float(_): reject('noninteger-token')
def bad_constant(_): reject('nonstandard-number')

def report(path):
    p = Path(path)
    if p.is_symlink() or not p.is_file(): reject('input-path')
    with p.open('rb') as f: raw = f.read(65537)
    if not 1 <= len(raw) <= 65536: reject('byte-limit')
    if raw.startswith(b'\xef\xbb\xbf'): reject('bom')
    rows = json.loads(raw.decode('utf-8', errors='strict'),
                      object_pairs_hook=pairs, parse_float=bad_float,
                      parse_constant=bad_constant)
    if type(rows) is not list or not 1 <= len(rows) <= 1000:
        reject('batch-shape-or-size')
    required = {'id','level','latency_ms','retry'}
    ids = set()
    counts = dict(records=0, accepted=0, rejected=0, errors=0, retries=0,
                  zero_latency=0, missing_note=0, null_note=0, latency_sum_ms=0)
    for i, row in enumerate(rows, 1):
        def fail(reason): reject(f'row-{i}:{reason}')
        if type(row) is not dict: fail('record-type')
        if not required <= row.keys() or row.keys()-required-{'note'}: fail('keys')
        rid = row['id']
        if type(rid) is not str or not re.fullmatch(r'r[0-9]{1,6}', rid): fail('id')
        if rid in ids: fail('duplicate-id')
        ids.add(rid)
        if row['level'] not in ('INFO','ERROR'): fail('level')
        ms = row['latency_ms']
        if type(ms) is not int or not 0 <= ms <= 60000: fail('latency')
        if type(row['retry']) is not bool: fail('retry')
        if 'note' not in row: counts['missing_note'] += 1
        elif row['note'] is None: counts['null_note'] += 1
        elif (type(row['note']) is not str or not re.fullmatch(r'[A-Za-z0-9 _-]{1,32}',row['note']) or not row['note'].strip()): fail('note')
        counts['records'] += 1
        counts['accepted'] += 1
        counts['errors'] += row['level'] == 'ERROR'
        counts['retries'] += row['retry']
        counts['zero_latency'] += ms == 0
        counts['latency_sum_ms'] += ms
    return counts
try:
    result = report(sys.argv[1])
except UnicodeDecodeError:
    print('reject: encoding', file=sys.stderr); sys.exit(2)
except json.JSONDecodeError:
    print('reject: syntax-or-framing', file=sys.stderr); sys.exit(2)
except (OSError, RecursionError, ValueError) as exc:
    # Only our fixed diagnostic codes are safe to display; never echo parser data.
    msg = str(exc)
    if not re.fullmatch(r'(?:input-path|byte-limit|bom|duplicate-member|noninteger-token|nonstandard-number|batch-shape-or-size|row-[0-9]+:[a-z-]+)',msg): msg='reader-failure'
    print('reject: '+msg, file=sys.stderr); sys.exit(2)
print(json.dumps(result, sort_keys=True, separators=(',',':')))
PY2
timeout 10s python3 scratch/reference.py input/valid.json
```

Expected stdout (predicted; compare with §12):

```text
{"accepted":3,"errors":1,"latency_sum_ms":300,"missing_note":1,"null_note":1,"records":3,"rejected":0,"retries":1,"zero_latency":1}
```

### 7.5 jq validation and independent transformation

The jq filter operates on a bounded slurped input after the reference preflight. It separately checks document count, array size, key shape, types, ranges, vocabulary, notes and unique IDs, then builds a report. Use exact anchors (`\A`, `\z` in jq string syntax; `\z` is absolute end, unlike some `$` behavior). Numeric tests check type before floor and range. Use `if` to avoid calling string or numeric operations on unsupported types. The preflight catches lexical issues that jq's parsed representation cannot recover. Both must succeed, then the reports must match exactly for this specific integer-only sorted-key output. Do not mistake `jq -S` for a universal canonical JSON standard.

### 7.6 Create and exercise jq filter

```bash
cat > scratch/validate.jq <<'JQ'
def goodrow:
  if type!="object" then false else
    (keys - ["id","level","latency_ms","retry","note"] | length==0) and
    has("id") and has("level") and has("latency_ms") and has("retry") and
    (.id | if type=="string" then test("\\Ar[0-9]{1,6}\\z") else false end) and
    (.level=="INFO" or .level=="ERROR") and
    (.latency_ms | if type=="number" then .>=0 and .<=60000 and .==floor else false end) and
    (.retry|type=="boolean") and
    (if has("note") then (.note | if .==null then true elif type=="string" then test("\\A[A-Za-z0-9 _-]{1,32}\\z") and test("[A-Za-z0-9_-]") else false end) else true end)
  end;
if length!=1 then error("document-count")
elif (.[0]|type)!="array" then error("batch-type")
else .[0] |
  if length<1 or length>1000 then error("batch-size")
  elif (all(.[];goodrow)|not) then error("row-contract")
  elif (map(.id)|unique|length)!=length then error("duplicate-id")
  else {records:length,accepted:length,rejected:0,
        errors:([.[]|select(.level=="ERROR")]|length),
        retries:([.[]|select(.retry==true)]|length),
        zero_latency:([.[]|select(.latency_ms==0)]|length),
        missing_note:([.[]|select(has("note")|not)]|length),
        null_note:([.[]|select(has("note") and .note==null)]|length),
        latency_sum_ms:(map(.latency_ms)|add)}
  end
end
JQ
# Keep the regex literal simple; no user-provided program text.
timeout 10s jq -cSe -s -f scratch/validate.jq input/valid.json
```

Expected stdout (predicted; compare with §12):

```text
{"accepted":3,"errors":1,"latency_sum_ms":300,"missing_note":1,"null_note":1,"records":3,"rejected":0,"retries":1,"zero_latency":1}
```

### 7.7 Safe orchestration (private single-writer lab)

Read-only inputs, new temporary directory inside output, compare reference and jq outputs, then create a destination via GNU `ln -T` without force. A hard link on the same filesystem creates a new name for the complete staged file and fails if the destination exists. This limited no-clobber mechanism assumes a trusted private filesystem with hard-link support. It is not a general atomic replacement, durability guarantee, multi-file transaction or concurrency protocol; File 37 owns those details. Trap cleanup removes only the two known files inside the owned staging directory; no recursive deletion. A failure cannot replace the existing destination. The script intentionally rejects a nonempty existing target rather than overwriting it. The source is immutable in the single-owner lab. If the environment cannot satisfy this trust or filesystem contract, stop. [S9, S10]

### 7.8 Create and run project script

```bash
cat > scratch/intake.sh <<'BASH'
#!/bin/bash
set -euo pipefail
umask 077
export LC_ALL=C
[ "$(id -u)" -ne 0 ] || exit 2
[ "$#" -eq 2 ] || exit 2
src=$1
name=$2
[[ $src =~ ^input/[A-Za-z0-9_-]+\.json$ && $name =~ ^[A-Za-z0-9_-]+\.json$ ]] || exit 2
[ ! -L input ] && [ ! -L output ] && [ -d output ] || exit 2
[ -f "$src" ] && [ ! -L "$src" ] || exit 2
[ ! -e "output/$name" ] && [ ! -L "output/$name" ] || exit 3
stage=$(mktemp -d output/.stage.XXXXXX)
trap 'rm -f -- "$stage/expected" "$stage/actual"; rmdir -- "$stage"' EXIT
if ! timeout 10s python3 scratch/reference.py "$src" > "$stage/expected"; then exit 2; fi
if ! timeout 10s jq -cSe -s -f scratch/validate.jq "$src" > "$stage/actual"; then exit 2; fi
cmp -s "$stage/actual" "$stage/expected" || exit 4
ln -T -- "$stage/actual" "output/$name" || exit 3
BASH
bash scratch/intake.sh input/valid.json report.json
cat output/report.json
bash scratch/intake.sh input/reordered.json reordered.json
cmp output/report.json output/reordered.json
bash scratch/intake.sh input/boundary.json boundary.json
cat output/boundary.json
```

Expected stdout (predicted; compare with §12):

```text
{"accepted":3,"errors":1,"latency_sum_ms":300,"missing_note":1,"null_note":1,"records":3,"rejected":0,"retries":1,"zero_latency":1}
{"accepted":1,"errors":1,"latency_sum_ms":60000,"missing_note":1,"null_note":0,"records":1,"rejected":0,"retries":0,"zero_latency":0}
```

## 8. Failure injection and evidence

A rejection is a successful validation outcome for invalid data, not a successful ingestion. Check the exact expected error class and absence of published output. In a reject-all design, a malformed document may prevent determining input record count; do not invent accepted/rejected totals. A quarantine design could retain authorized valid records after recoverable row-level errors, but must separately account for every framed record and protect reject data. Never dump real reject records into public logs. Store reason and record index only. For a known 100-record batch with 97 valid and 3 rejected under a quarantine policy, 97+3=100, rejection fraction 3/100=3%. Under reject-all, no records are published; validation-stage classification may still be 97/3, but published count is 0. For fatal syntax where record count cannot be established, report unknown. Do not count a header as a data row.

### 8.1 Negative tests and preservation

```bash
sha256sum output/report.json > scratch/published.sha256
count=0
for f in input/bad-*.json input/empty.json input/whitespace.json input/empty-array.json input/absent.json; do
  if bash scratch/intake.sh "$f" rejected.json > scratch/reject.out 2> scratch/reject.err; then
    echo 'unexpected acceptance' >&2; exit 1
  else
    status=$?
    [ "$status" -eq 2 ] || exit 1
  fi
  [ ! -e output/rejected.json ] || exit 1
  count=$((count+1))
done
printf 'rejections=%s\n' "$count"
if bash scratch/intake.sh input/bad-type.json report.json; then exit 1; else [ "$?" -eq 3 ]; fi
sha256sum -c --status scratch/published.sha256
printf 'previous-report-preserved\n'
sha256sum -c --status scratch/original.sha256
printf 'all-input-hashes-preserved\n'
stale=$(find output -maxdepth 1 -name '.stage.*' -print)
[ -z "$stale" ]
printf 'no-staging-leftovers\n'
```

Expected stdout (predicted; compare with §12):

```text
rejections=29
previous-report-preserved
all-input-hashes-preserved
no-staging-leftovers
```

The existing-destination test exits before parsing. To prove validation fails even when a previous report exists elsewhere, the negative loop targets a fresh name and verifies the original report remains unchanged. The next test forces an otherwise successful jq transformation to produce a wrong report, showing that exit status alone is insufficient. It changes only the owned synthetic filter in a subshell and restores it with a trap.

### 8.2 Semantic output mismatch and late failure

```bash
(
  cp scratch/validate.jq scratch/validate.saved
  trap 'mv -- scratch/validate.saved scratch/validate.jq' EXIT
  printf '%s\n' '{records:999}' > scratch/validate.jq
  if bash scratch/intake.sh input/valid.json wrong.json; then exit 1; else [ "$?" -eq 4 ]; fi
  [ ! -e output/wrong.json ]
  printf 'wrong-output rejected\n'
)
if (printf 'partial\n'; exit 7) | wc -l > scratch/partial-count; then exit 1; else printf 'pipeline-status=%s\n' "$?"; fi
cat scratch/partial-count
sha256sum -c --status scratch/published.sha256
printf 'previous-report-still-preserved\n'
```

Expected stdout (predicted; compare with §12):

```text
wrong-output rejected
pipeline-status=7
1
previous-report-still-preserved
```

The faulty jq filter still exits successfully and creates JSON. `cmp` rejects its semantic discrepancy against the independent expected report. A failed producer may still deliver a plausible count, so pipeline status and complete output validation are different gates. See File 36 for detailed `PIPESTATUS` and SIGPIPE.

### 8.3 Direct jq rejection and path checks

These tests isolate jq from the Python preflight so that parsed-value checks are not credited merely because the earlier stage rejects input. Lexical-only restrictions remain the responsibility of the reference checker. The maximum-record-count fixture is separately confirmed to fit the byte budget.

```bash
# Test jq's parsed-value checks directly on known small synthetic fixtures.
# These cases deliberately exclude lexical-only restrictions (e.g. 1.0).
count=0
for name in bad-type bad-null bad-negative bad-range bad-bool-num bad-id bad-id-type bad-level bad-retry bad-note bad-note-space bad-extra bad-duplicate-id bad-missing bad-nonobject bad-root bad-many bad-multi empty-array; do
  if timeout 10s jq -cSe -s -f scratch/validate.jq "input/$name.json" > scratch/direct.out 2> scratch/direct.err; then exit 1; else [ "$?" -eq 5 ]; fi
  [ ! -s scratch/direct.out ]
  count=$((count+1))
done
printf 'direct-jq-rejections=%s\n' "$count"
# Ensure the record-count test really reaches the row-count gate, not byte limit.
[ "$(wc -c < input/bad-many.json)" -le 65536 ]
if timeout 10s python3 scratch/reference.py input/bad-many.json > scratch/direct.out 2> scratch/direct.err; then exit 1; else [ "$?" -eq 2 ]; fi
printf 'reject: batch-shape-or-size\n' | cmp - scratch/direct.err
printf 'row-count-gate-reached\n'
# Only synthetic links within this lab, no access to external files.
ln -s valid.json input/link.json
if bash scratch/intake.sh input/link.json rejected.json; then exit 1; else [ "$?" -eq 2 ]; fi
[ ! -e output/rejected.json ]
rm -- input/link.json
ln -s report.json output/link.json
if bash scratch/intake.sh input/valid.json link.json; then exit 1; else [ "$?" -eq 3 ]; fi
[ -L output/link.json ]
rm -- output/link.json
sha256sum -c --status scratch/published.sha256
printf 'symlink-cases-rejected\n'
sha256sum -c --status scratch/original.sha256
printf 'all-input-hashes-preserved\n'
```

Expected stdout (predicted; compare with §12):

```text
direct-jq-rejections=19
row-count-gate-reached
symlink-cases-rejected
all-input-hashes-preserved
```

## 9. Troubleshooting, engineering trade-offs and industry use

| Symptom | Likely cause | Evidence-first resolution |
|---|---|---|
| `test -s` true, jq produces nothing | Whitespace-only file | Inspect byte size and parsed document count; reject missing document |
| `all` returns true for empty batch | Vacuous truth | Add explicit count constraint based on business contract |
| `jq -e` status 0 after false | Later true output | Require one document or validate/reconcile every record |
| Zero latencies disappear | Treating zero as missing, bad conversion | Check presence and numeric type separately; compare original and output |
| False becomes true | `//` default | Use `has` and explicit null/false policy |
| Same ID appears twice | Wrong grain or duplicate input | Decide uniqueness scope, then reject or explicitly reconcile |
| Duplicate JSON name not detected | Parser kept last value | Inspect original using a duplicate-aware parser before normalization |
| Numeric-looking string accepted or coerced | Type inference or coercion | Enforce representation before arithmetic; preserve ID strings |
| Count mismatch in CSV | Quoted newline or header | Use declared parser; count logical data rows, not physical LF |
| Nonzero command but report exists | Partial output or stale destination | Separate stdout/stderr/status, stage and validate; do not read old output as new |
| Report mismatch despite success | Incorrect grouping or unit | Independent arithmetic/golden data; isolate one stage and rerun |
| Input too large | Violates bounded contract | Reject; use streaming strategy studied next, not unbounded slurp |

Diagnostic loop: verify authority/path and version → inspect bounded bytes → confirm dialect/encoding/framing → check explicit schema and semantics → isolate failing stage → compare with independently predicted output → correct one issue → rerun positive and negative cases → record evidence. Stop on unknown format, uncertain authorization, unsupported utility or possible sensitive values. Do not fix validation errors by disabling controls.

**Trade-offs:** Full rejection is simple and avoids partial acceptance but can delay valid data. Quarantine can improve availability but complicates reconciliation, privacy and downstream consistency. Schema checks add CPU and latency but prevent silent corruption and expensive downstream reprocessing; validation should occur as early as possible without redundant parsing. The two implementations here are pedagogical redundancy, not a recommendation to double-parse all production inputs. Bounded slurp is readable but uses memory proportional to input. Uniqueness needs state proportional to distinct IDs; a stream alone does not guarantee constant memory. For huge inputs use appropriate external state or format-aware incremental validation (Files 35/38, later data engineering). Do not extrapolate performance from these tiny tests.

**Industry applications:** software/API request validation; data engineering ingestion gates and rejection ledgers; DevOps/SRE configuration and log sanity checks; ML dataset intake (missing labels vs true negative/zero; stable identifiers); MLOps artifact metadata checks; GenAI inference telemetry units and required fields; backend and distributed systems event contract validation at boundaries. None of these local exercises proves production readiness, model quality, legal compliance or distributed exactly-once processing. No hardware purchase or cloud expense is needed.

### Evidence template and recovery

Record input ID/hash, source authorization, schema revision, byte and logical record count (unknown when framing fails), admitted tool/version, locale, expected and actual stdout/stderr/status, reason codes, accepted/rejected/published counts, output hash, independent expected output, fault results and limits. Keep only synthetic evidence. On failure preserve known-good report, inspect reason and correct the source or contract through an explicit change, rerun with a fresh destination. Never overwrite raw files, reuse a stale result as current or promise rollback that has not been tested. Cleanup: exit the dedicated shell, confirm the unique lab directory, then remove only owned synthetic files according to your approved lab policy; no broad deletion command is supplied. For WSL, native Linux, container and BSD differences, check binary variants and hard-link support. If jq or Python is missing, trace hand-calculated outputs and use documentation, then execute later in an authorized compatible VM; do not mark live mastery complete.

## 10. Independent practice and assessment

First predict without AI or execution; then use manuals and run the test in a fresh private workspace. Do not copy the mini-project unchanged.

1. Classify absent file, zero bytes, whitespace-only, `[]`, `[null]`, `{}`, and a header-only CSV. Which checks fail and why? State two distinct policies for an empty array.
2. Create six records with a field absent, null, empty string, whitespace, zero and false. Use `has` and `type` to distinguish them; verify no default silently changes false.
3. Demonstrate `all` on empty input and a stream of false then true. Write a single-document predicate requiring nonempty records.
4. For simple TSV with header `id<TAB>amount_cents`, create valid rows 007/0, 008/500, 009/300, then add a duplicate ID and a missing amount. Manually predict sum and rejection. Explain why quoted CSV requires a different parser.
5. Define a new batch contract with `event_id`, `start_ms`, `end_ms`, `ok` and optional `reason`. Require `end_ms>=start_ms`; decide whether false requires a nonempty reason. Include type/range/uniqueness and count policy. This is a cross-field exercise, not a timestamp parser.
6. Create an unseen valid fixture of four records, including zero, false, missing optional property and explicit null. Write a manual golden summary. Modify one row at a time to include malformed syntax, duplicate member, wrong type, missing required key, duplicate ID, out-of-range value and unsupported property. Verify no publication on every invalid case.
7. Simulate a successful but incorrect summary; demonstrate independent check detects it. Inject a late failure and preserve a known-good output hash.
8. Explain why `1.0` can be a valid JSON Schema integer and still fail this lesson's lexical contract; distinguish strict grammar from schema and semantic checks.

**Answer cues:** `[]` has a document with zero rows, unlike whitespace; `all` over no values is true; a successful jq status may describe only its last result; TSV sum = 800 cents, valid count 3; adding invalid rows under reject-all yields no published batch; `false` and `0` are present values; a checksum cannot prove semantic correctness. For the unseen cross-field exercise, provide independently computed expected results before running code, not after observing output.

| Assessment | Points | Required evidence |
|---|---:|---|
| Concepts and distinctions | 20 | Explain validation layers and six value states |
| Command proficiency | 20 | Independently write and run presence, count and type checks |
| Contract and arithmetic | 25 | Correct schema, units, unique key, golden totals and denominator |
| Failure handling and preservation | 25 | Invalid cases rejected, no new bad output, prior hash unchanged |
| Communication and evidence | 10 | Versions, status, limitations and reproducibility notes |

Suggested pass: 80/100 and all safety/correctness vetoes satisfied. A silent invalid acceptance, incorrect total, overwritten original, unauthorized data use or unverified required execution prevents mastery regardless of score. Record learner execution separately; the author tests do not certify learner mastery. Rerun failed tasks with a fresh unseen fixture. Later Lab 08 and Projects 01–03 require broader integration; do not claim they are completed here.

## 11. Technical source register

Consulted 2026-12-05 through retrieved sections; source-based claims are cross-checked with installed tools wherever applicable. These links are for independent study, not a claim every page was read in full. Version-specific local behavior takes precedence over generalized examples when documenting observations.

- **[S1]** [jq 1.7 manual](https://jqlang.org/manual/v1.7/) — filters, type, has, all, slurp, comparison and exit status; matches installed major/minor version.
- **[S2]** [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.txt) — JSON grammar, encoding, number interoperability, object member uniqueness guidance (names SHOULD be unique; local contract rejects duplicates).
- **[S3]** [JSON Schema object reference](https://json-schema.org/understanding-json-schema/reference/object) — required, properties, additional properties.
- **[S4]** [JSON Schema null reference](https://json-schema.org/understanding-json-schema/reference/null) and [numeric reference](https://json-schema.org/understanding-json-schema/reference/numeric) — absence versus null; integer semantics.
- **[S5]** [Python 3.13 json documentation](https://docs.python.org/3.13/library/json.html) — parser hooks, decoding, duplicate/default behavior and size caution; version family matches reference runtime.
- **[S6]** [JSON Lines](https://jsonlines.org/) — framing, UTF-8, blank line restriction.
- **[S7]** [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) — informational CSV conventions including quoting and header; does not define universal null semantics.
- **[S8]** [test(1)](https://man7.org/linux/man-pages/man1/test.1.html) — file predicates; corroborate with local Bash help.
- **[S9]** [bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html) — quoting, conditional checks, redirections, pipefail and status.
- **[S10]** [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) — hard links, no-force behavior and `-T`; see local version help.

- **[S11]** [wc(1)](https://man7.org/linux/man-pages/man1/wc.1.html) — physical LF and byte counts.
- **[S12]** [POSIX awk(1p)](https://man7.org/linux/man-pages/man1/awk.1p.html) — record/field processing and exit behavior.
- **[S13]** [JSON Schema array reference](https://json-schema.org/understanding-json-schema/reference/array) — array items, count and whole-item uniqueness.

Cross-checks: JSON grammar against JSON Schema/Python distinction; jq exit behavior against Bash and measured results; CSV conventions against prior parser lesson; input integrity against exact checksum comparisons. Source verification is targeted and not exhaustive; complete cross-platform and standard conformance remain pending.

## 12. Authoring execution evidence and correction/re-review

Reference environment: Debian GNU/Linux 13, Bash 5.2.37, jq 1.7, GNU Coreutils 9.7, mawk 1.3.4 (20250131) and CPython 3.13.5. Actual tests ran as ordinary user `oai` in a fresh private directory with a restricted PATH, C locale, no startup profiles, no network access used by commands and a 95-second external suite timeout. The enclosing test harness had privilege solely to drop to the non-root account; learner commands require no privilege escalation. No packages installed. The examples use synthetic data only.

Each actual Bash block in this document was syntax-checked with `bash -n`, executed in order in a shared fresh Bash session, and compared with its independently authored expected stdout (exact bytes, including newlines). The complete suite exited 0 with empty uncaptured stderr; expected failing subcommands had their statuses checked and/or diagnostic output redirected to private scratch. Passing a block does not independently certify every utility option or all possible inputs.

| Block | Observed evidence | Result |
|---|---|---|
| 1: 3.1 Setup and synthetic inputs | 37 fixtures created and hashed | Bounded pass |
| 2: 4.1 Distinguish empty, missing and nonempty | Absent, zero-byte, 3-byte whitespace and 3-byte empty array distinguished; logical count 0 | Bounded pass |
| 3: 5.1 Original roadmap demonstration and vacuous truth | Original roadmap predicate true; empty all true; strict count false/status 1; false then true status 0; multi-doc count status 1 | Bounded pass |
| 4: 5.2 Presence and type, not truthiness | Eight presence/type cases and false-default counterexample matched | Bounded pass |
| 5: 6.1 Bounded TSV validation and counterexample | Two valid TSV rows total 1200; two invalid batches rejected status 2; quoted comma counterexample | Bounded pass |
| 6: 7.4 Create the supplied reference checker | Reference parser/summary matched hand-predicted totals | Bounded pass |
| 7: 7.6 Create and exercise jq filter | jq summary exactly matched expected compact JSON | Bounded pass |
| 8: 7.8 Create and run project script | Three published reports; baseline/reordered byte-identical, boundary 60000 | Bounded pass |
| 9: 8.1 Negative tests and preservation | 29 invalid input cases status 2; existing target rejected; all source hashes and previous output preserved | Bounded pass |
| 10: 8.2 Semantic output mismatch and late failure | Incorrect report rejected status 4; partial pipeline count 1/status 7; previous output preserved | Bounded pass |
| 11: 8.3 Direct jq rejection and path checks | 19 direct jq rejections status 5; row-count gate reached; two symlink cases rejected; source hashes preserved | Bounded pass |

**Final observed totals:** 11/11 Bash syntax checks and 11/11 exact-output execution blocks passed; 29/29 project rejection cases, 19/19 direct jq parsed-value rejection cases, 37/37 original synthetic input checksum checks and 3/3 independent hand-derived report comparisons passed. Additional destination collision, incorrect-result, producer failure, record-count gate and two symlink checks passed (overlap with block counts; do not sum as independent experiments). Three report files remained and no stage directories remained in the test workspace. The direct jq tests are a subset of invalid cases, not an additional independent dataset.

**Corrections before final review:** moved the baseline report hash capture before negative tests; compacted the 1,001-record fixture because its initial serialization exceeded the 64 KiB cap, then separately confirmed that it triggers the record-count gate. Replaced an unchecked nested fixture-count command substitution with an assignment whose pipeline status is checked under `pipefail`. Added direct jq tests and scoped symlink tests; simplified the ID regular expression. Re-executed all 11 actual final Bash blocks; exact expected stdout and exit status matched. Verified arithmetic separately: 3 records, sum 300, mean 100, 1/3 ≈33.33%; 1,000 × 60,000 = 60,000,000; TSV sum 1,200 cents, independent exercise 800 cents. Re-read scope, source register and final Markdown. Checked SHA-256 of all 14 pre-existing Files 20–33 before and after generation; no changes. No measured scalability results, exhaustive standards conformance, cross-platform tests, hostile-input security tests or learner assessment are claimed.

## 13. Mandatory review and quality assurance

All 76 original prompt criteria are accounted for below, applying them to this individual lesson rather than duplicating the entire module. **Structural pass** = source tree/path verified; **Bounded pass** = specific tests verified in reference runtime; **Addressed** = explanation/design reviewed; **Reused/deferred** = owned by other scheduled lesson or lab/project; **Conditional** = verification obligations remain. These are author review findings, not external certification.

| # | Original criterion | Review status | Scope/evidence |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Relevant prompt adapted; exact upstream revision and exhaustive verification unavailable |
| 2 | Curriculum alignment | Conditional | Prerequisite and downstream map §1; unavailable original revision |
| 3 | Project tree coverage | Structural pass | 59-file subtree matches all three available references; only File 34 generated |
| 4 | Topic completeness | Addressed | Validation stack, byte emptiness, values, schema, semantic checks §§2–8 |
| 5 | Technical accuracy | Bounded pass | 11 runnable examples and independent oracles; not universal conformance |
| 6 | Source verification | Conditional | 13 source register entries; targeted research only |
| 7 | Learning sequence | Addressed | Theory to independent practice §§1–10 |
| 8 | Beginner accessibility | Addressed | Tables, examples and supplied helper; no Python prerequisite |
| 9 | Technical depth | Addressed | Document/row semantics, lexical/parsed distinctions and bounded intake |
| 10 | Text and binary data accuracy | Addressed | Bytes versus parsed counts §§2–4 |
| 11 | Character encoding accuracy | Bounded pass | Strict UTF-8/BOM rejection; encoding theory reused |
| 12 | Data-volume calculation accuracy | Bounded pass | Byte counts and record/count arithmetic §§4,7,12 |
| 13 | Large-file inspection | Reused | File 03 owns large-file previews; preview is not a validation gate |
| 14 | Grep accuracy | Reused | Files 04–07 own grep; not needed to parse JSON |
| 15 | Regular expression accuracy | Bounded pass | Restricted ID/note and TSV regex tests; general regex File 06 |
| 16 | Shell quoting accuracy | Bounded pass | Quoted fixed paths, literal heredocs; 11 blocks syntax-checked |
| 17 | Ripgrep accuracy | Reused | File 07 owns ripgrep |
| 18 | Field-extraction accuracy | Bounded pass | TSV checks and deliberate cut failure §6 |
| 19 | Dataset combination accuracy | Reused | File 09 owns joins; cross-dataset key checks introduced §2 |
| 20 | Sorting accuracy | Reused | File 10 owns sorting; jq sorted report keys only |
| 21 | Locale-dependent behavior | Addressed | C locale and ASCII contracts; other locales untested |
| 22 | Deduplication accuracy | Bounded pass | Duplicate ID checks; full deduplication File 11 |
| 23 | Character transformation | Reused | File 12 owns tr; no mutation of originals |
| 24 | Sed accuracy | Reused | Files 13–14 own sed |
| 25 | Safe file editing | Bounded pass | No in-place input edits; prior hashes preserved |
| 26 | AWK processing accuracy | Bounded pass | Simple TSV field count, header, regex and sum |
| 27 | AWK transformation accuracy | Bounded pass | Validated TSV arithmetic; no malformed coercion |
| 28 | Aggregation accuracy | Bounded pass | Hand-calculated summaries and totals; full aggregation Files 17/30 |
| 29 | Bulk-processing accuracy | Reused | Files 18–19 own batching |
| 30 | Filename-handling safety | Addressed | Fixed synthetic paths, quoting, path and symlink checks; no arbitrary bulk names |
| 31 | Stream splitting and formatting | Reused | Files 20–21 own splitting/formatting; readable output not validity proof |
| 32 | Binary inspection accuracy | Reused | File 22 owns binary inspection |
| 33 | Encoding-conversion accuracy | Reused | File 23 owns encoding conversion; UTF-8 validation tested here |
| 34 | Base64 accuracy | Reused | File 24 owns Base64 |
| 35 | Line-ending normalization | Reused | File 25 owns line endings; TSV declared LF |
| 36 | CSV and TSV accuracy | Addressed | CSV quoting/header/empty semantics; full dialect Files 26–27 |
| 37 | Structured CSV parsing | Deferred | File 27 native parser blockers unchanged; no naive CSV parser claimed |
| 38 | JSON format accuracy | Bounded pass | Document count, parser hooks, types and lexical restrictions |
| 39 | Jq processing accuracy | Bounded pass | jq all/has/type and summary validation |
| 40 | JSONL processing accuracy | Reused | File 30 owns JSONL framing; one document contract here |
| 41 | YAML processing accuracy | Reused | File 31 owns YAML |
| 42 | Yq implementation compatibility | Deferred | Native yq pending in File 31; no new claim |
| 43 | Compressed-stream processing | Reused | File 32 owns compressed-stream processing |
| 44 | Log-processing accuracy | Reused | File 33 owns timestamp/log/request semantics; event batch used |
| 45 | Data-validation accuracy | Bounded pass | 29 rejects, 19 direct jq rejects, zero/null/missing policy |
| 46 | Data-transformation correctness | Bounded pass | Exact golden reports and wrong-result rejection |
| 47 | Streaming and memory behavior | Addressed | Slurp bounded; distinct ID state; File 35 owns scaling |
| 48 | Pipeline failure handling | Bounded pass | Late failure and partial count; File 36 deepens |
| 49 | Safe output publication | Bounded pass | Private no-clobber hard-link staging; File 37 owns rename/durability |
| 50 | Idempotency and reproducibility | Bounded pass | Reordered result identical; no claim of transactional idempotency |
| 51 | Large-data processing | Deferred | File 38 owns large sorting; no benchmark |
| 52 | Data provenance accuracy | Addressed | Evidence template §9; File 39 owns provenance |
| 53 | Data-integrity verification | Bounded pass | 37 input hashes and 3 semantic oracles |
| 54 | ETL project accuracy | Deferred | Module ETL project not implemented; TSV precursor |
| 55 | ML dataset profiling | Deferred | Module profiling project not implemented; schema checks precursor |
| 56 | AI inference log-analysis project | Addressed | Local event-batch mini-project; module Project 03 deferred |
| 57 | Command and pipeline verification | Bounded pass | 11 syntax and exact stdout checks, non-root controlled execution |
| 58 | Platform compatibility | Conditional | Debian reference only; WSL/BSD alternatives documented |
| 59 | Troubleshooting methodology | Addressed | Diagnostic table and recovery §9 |
| 60 | Evidence integrity | Bounded pass | Observed results distinct from predictions/estimates §12 |
| 61 | Practical applicability | Addressed | Practical mini-project and independent work |
| 62 | Practical safety and accessibility | Conditional | Private non-root bounded labs; full resource isolation unverified |
| 63 | Data protection | Bounded pass | Previous report and original inputs preserved; no-clobber |
| 64 | Security and privacy | Addressed | Synthetic data, no raw reject values, private workspace |
| 65 | Redaction correctness | Reused | File 14 owns redaction; allowlisted count report here |
| 66 | Resource and cost awareness | Addressed | 64 KiB/1,000 row caps; no paid resources or benchmark |
| 67 | Laboratory coverage | Deferred | Lab 05/06/08 handoff; not completed here |
| 68 | Practical project coverage | Addressed | Bounded mini-project passed; module projects deferred |
| 69 | Supporting document coverage | Deferred | Supporting files scheduled separately |
| 70 | Prerequisite management | Conditional | Entry diagnostics and dependencies §1; original revision missing |
| 71 | Scope management | Addressed | No duplicate advanced ETL, memory, rename or provenance topics |
| 72 | Learning outcomes | Addressed | Explicit learning outcomes §1 |
| 73 | Assessment coverage | Addressed | Eight exercises, cues and rubric §10 |
| 74 | Industry relevance | Addressed | Practical engineering applications §9 |
| 75 | Structural consistency | Structural pass | Exact filename, category, module preserved |
| 76 | Objective fulfillment | Conditional | Reviewed candidate; unconditional freeze withheld |

**Finalization and freeze:** Version 1.0 is a reviewed, bounded learning candidate. Unconditional freeze approval is withheld: the original named upstream revision is unavailable, exhaustive JSON and utility conformance, independent comprehensive multi-source review, cross-platform execution and full resource isolation remain outstanding. Prior file freeze blockers are unchanged. The synthetic data, strict contract (including integer-token restrictions), Python reference helper, hard-link no-clobber mechanism, resource limits and assessment rubric are author-selected teaching decisions, not requirements claimed to come from unseen lesson bodies. Learner execution and module projects remain pending. No previous files modified. Do not change this candidate without authorization; corrections require versioning and re-review.

**Next scheduled file (35/59), subject to outstanding freeze requirements:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`. Generate only on request.
