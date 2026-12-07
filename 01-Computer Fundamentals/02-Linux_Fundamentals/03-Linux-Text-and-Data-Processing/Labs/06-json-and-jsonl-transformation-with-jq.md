# Lab 06 — JSON and JSONL transformation with jq

**File:** `06-json-and-jsonl-transformation-with-jq.md`  
**Module:** `03-Linux-Text-and-Data-Processing/` → `Labs/`  
**Discipline / stage:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/`  
**Scheduled position:** 45/59 (sixth of eight numbered labs).  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Level:** Beginner reinforcement → independent reliability-aware practical work.

## 1. Purpose, admission and scope

Apply Lessons 28–31 and 34 in a guided and independently modified transformation workflow. The supplied roadmap specifically requires `events.json` and `events.jsonl`, encoding validation with iconv, strict JSONL record framing with `jq -R` and `fromjson`, compact output, typed ID and severity, field allowlisting, sorted grouping, two ERROR events and one INFO event, acceptance of a valid last line without LF, rejection of malformed/blank/multiple-value records, explicit null versus missing and duplicate ID policy. Evidence must include golden JSON, counts, rejection reasons without sensitive content, statuses and hashes. Optional YAML is separate.

The normalized original tree matches across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`: 59 Markdown files (39 lessons, eight labs, three projects, nine supporting documents), 12 child directories. Exact upstream revision `Computer_Fundamentals(2).md` named by the prompt remains unavailable. Lessons 28–31 and 34 were reopened; bodies of Lessons 01–19 are not available here. This lab adapts the original roadmap-level review to one file; it does not regenerate the curriculum.

| Prerequisite | Entry diagnostic |
|---|---|
| Lessons 01–03, 23–25 | Distinguish UTF-8 bytes, LF, CRLF, logical records and missing final newline. |
| Lesson 28 | Predict `.note`, `has("note")`, `type`, `jq -c` and `-e`. |
| Lesson 29 | Trace `map`, `select`, object construction and `//` on false. |
| Lesson 30 | Explain one array versus a stream of values, `group_by` and bounded slurp. |
| Lesson 31 | Identify which yq implementation is installed before optional YAML work. |
| Lesson 34 | Distinguish syntax, schema, semantics and missing-value policies. |
| Lessons 35–39 | Explain retained state, stage statuses, safe publication and trusted hashes. |
| Modules 01–02 | Use Bash, quoting, private directories, permissions and redirections. |

Remediate failed entry checks using their owner lessons. No Python programming prerequisite: the supplied helper is a black-box second parser and verification aid. No databases, cloud credentials, live logs or paid services. Suggested 150–175 minutes: admission 15, setup and predictions 15, guided work 45, fault tests 30, independent task 35, review 10–35. Learner mastery is not established by authoring tests.

**Outcomes:** independently validate encoding, framing, schema and ID uniqueness; project only approved fields while preserving types and presence; sort and group correctly; reconcile record counts and totals; distinguish valid zero-match filters from failure; reject corrupt inputs and incorrect outputs without publication; submit reproducible evidence. Project 03 later extends this to AI inference log analysis. Detailed YAML conversion, timestamps, large-scale streaming, and durable transactions remain owned by their respective lessons.

## 2. Record contract and design rationale

JSON is a serialization format for values; JSONL is a sequence of individually encoded values, one per physical line. A pretty-printed JSON array may span many lines but is one document. Ordinary `jq` accepts a stream of whitespace-separated JSON values, so parsing alone is not proof of JSONL framing. `jq -R` supplies each input line as text and `fromjson` parses it individually. Even this combination does not prove strict interoperability: some parsers accept extensions, duplicate object names or replacement characters. Use an explicit, narrower lab contract and a second parser.

```text
immutable events.json OR events.jsonl
  -> size/type/encoding check -> framing and schema check
  -> jq normalization to array -> jq projection and grouping
  -> independent golden comparison -> input hash recheck
  -> publish NEW report only (otherwise keep previous output)
```

| Rule | Accepted domain | Rejection rationale |
|---|---|---|
| File | Known regular non-symlink file in private workspace; 1–65536 bytes | Missing, special, zero-byte or oversized files unsupported. |
| Encoding | Strict UTF-8, no BOM, no NUL, no bare CR | Avoid ambiguous encoding or framing; iconv alone is not a complete conformance oracle. |
| JSON | Exactly one top-level array | Reject concatenated documents and non-array top levels. |
| JSONL | Each LF-delimited physical line contains exactly one JSON object; CRLF allowed; one optional final LF | Reject empty/whitespace lines, multiple values, multiline object framing. |
| Dataset | 1–100 events | Empty datasets rejected by policy, not because `[]` is invalid JSON. |
| Required keys | `id`, `level`, `enabled`, `latency_ms` | Missing keys rejected. |
| `id` | String `ev-` followed by exactly three ASCII digits; unique across file | Numeric IDs and duplicates rejected; no automatic deduplication. |
| `level` | Exact uppercase `ERROR`, `INFO`, `WARN` | No implicit case conversion or unknown levels. |
| `enabled` | JSON Boolean | Preserve false; do not coerce strings or numbers. |
| `latency_ms` | Integer token 0–1000000 (inclusive) | No floats, exponent notation, negatives, strings, Boolean or null. |
| Optional keys | `note` (null or string ≤64 Unicode code points), `message` (string ≤128 code points) | Absent note is distinct from explicit null. Message is deliberately excluded from published report. |
| Additional restrictions | No unexpected keys, duplicate object names, lone surrogate code points, non-finite values | Explicit lab policy; not a claim that all rejected forms violate RFC 8259. |
| Output | One object: projected events sorted by ID, groups sorted by level, total event count and latency sum | Deterministic in the specified jq environment; no raw message. |

Maximum latency sum = 100 × 1,000,000 = 100,000,000 ms; bounded integer values avoid precision difficulties for this dataset. This is the sum of measurements, not elapsed wall-clock duration. With N ≤ 100, an array and `group_by` are appropriate. In production, N and byte caps, key cardinality, retained state, parser depth and per-process resource limits must be independently addressed. This lab is not an arbitrary JSON sanitizer or privacy certification.

### 2.1 Predict the guided dataset before running

| ID | Level | Enabled | Latency (ms) | Note state | Note value |
|---|---|---|---:|---|---|
| ev-002 | ERROR | false | 20 | present | null |
| ev-001 | INFO | true | 0 | absent | — |
| ev-003 | ERROR | true | 30 | present | retry |

Expected count = 3; ERROR count = 2; INFO count = 1; ERROR latency sum = 20 + 30 = 50 ms; INFO sum = 0; overall sum = 50 ms. ERROR event proportion = 2/3 × 100 = 66.67% (rounded); this is not a request failure rate. ERROR mean = 25 ms, overall mean = 50/3 ≈ 16.67 ms, not the unweighted mean of group means (12.5 ms). Sort by ID gives 001, 002, 003. `note_present` distinguishes missing from null; `note` is null in both cases for a stable output schema. `enabled` remains false for ev-002; `message` must not appear.

## 3. Guided lab: setup and evidence

Run B01–B11 in sequence in one Bash session, not in an existing project or privileged terminal. Each block must finish successfully before continuing. Use a fresh private directory; keep inputs untouched. A failing test is evidence only when its intended rejection/status is confirmed. Do not run with `sudo`, install software automatically, scan real data, or print real raw events. The examples use synthetic records exclusively. The authoring runner also enforces a whole-suite timeout. `timeout` bounds runtime, not all memory or disk consumption. Required tools: Bash, jq 1.7 or compatible tested release, iconv, Python 3 standard library, GNU Coreutils (`mktemp`, `ln -T`, `sha256sum`, `wc`, `cmp`, `timeout`). Version differences must be recorded. No fallback to grep or naive splitting.

### B01 — create private fixtures and hand-written oracle

```bash
set -euo pipefail
umask 077
export LC_ALL=C
for tool in jq iconv python3 mktemp ln sha256sum wc cmp timeout find cat cp rm mkdir; do
    command -v "$tool" >/dev/null
done
lab=$(mktemp -d "${TMPDIR:-/tmp}/jsonl-lab06.XXXXXXXX")
cd "$lab"
mkdir input bad golden work out
cat > input/events.jsonl <<'JSONL'
{"id":"ev-002","level":"ERROR","enabled":false,"latency_ms":20,"note":null,"message":"SYNTHETIC_CANARY_2"}
{"id":"ev-001","level":"INFO","enabled":true,"latency_ms":0}
{"id":"ev-003","level":"ERROR","enabled":true,"latency_ms":30,"note":"retry","message":"line\nnext"}
JSONL
cat > input/events.json <<'JSON'
[
  {"id":"ev-002","level":"ERROR","enabled":false,"latency_ms":20,"note":null,"message":"SYNTHETIC_CANARY_2"},
  {"id":"ev-001","level":"INFO","enabled":true,"latency_ms":0},
  {"id":"ev-003","level":"ERROR","enabled":true,"latency_ms":30,"note":"retry","message":"line\nnext"}
]
JSON
cat > golden/guided.json <<'JSON'
{
  "events": [
    {"id":"ev-001","level":"INFO","enabled":true,"latency_ms":0,"note_present":false,"note":null},
    {"id":"ev-002","level":"ERROR","enabled":false,"latency_ms":20,"note_present":true,"note":null},
    {"id":"ev-003","level":"ERROR","enabled":true,"latency_ms":30,"note_present":true,"note":"retry"}
  ],
  "groups": [{"level":"ERROR","count":2,"latency_sum_ms":50},{"level":"INFO","count":1,"latency_sum_ms":0}],
  "event_count":3,
  "latency_sum_ms":50
}
JSON
sha256sum input/events.json input/events.jsonl golden/guided.json > work/guided.sha256
printf 'fixtures ready\n'
```

Expected stdout:

```text
fixtures ready
```

Record `jq --version`, `bash --version`, `iconv --version`, `python3 --version`, `sha256sum --version`, `uname -srm` separately in your evidence. The two source files express identical values but have different bytes; their hashes need not match. Never generate the golden from the filter being tested.

### B02 — compare framing and compact representation

Predict the output before execution. `jq -c` serializes compact JSON; `-r` removes JSON string quoting and can expose physical line breaks. Keep `-c` when writing JSONL. `-R` does the opposite at input: reads text, not JSON. `-s` collects values into an array (with `-R` it instead collects raw text). A top-level array fed directly to `-s` becomes an array containing an array.

```bash
printf 'array count='; jq -e 'length' input/events.json
printf 'JSONL LF='; wc -l < input/events.jsonl
printf 'JSON physical LF='; wc -l < input/events.json
jq -c '.[]' input/events.json > work/from-array.jsonl
jq -Rce 'fromjson' input/events.jsonl > work/from-lines.jsonl
cmp work/from-array.jsonl work/from-lines.jsonl
printf 'equivalent compact records\n'
printf 'ordinary jq accepts two values: '
printf '{} {}\n' | jq -cs 'length'
printf 'escaped newline record lines='; jq -c '.[] | select(has("message") and .id=="ev-003")' input/events.json | wc -l
```

Expected stdout:

```text
array count=3
JSONL LF=3
JSON physical LF=5
equivalent compact records
ordinary jq accepts two values: 2
escaped newline record lines=1
```

The last record contains a decoded newline in `message`, but the serialized JSONL record contains `\n`, not a physical LF inside the JSON string. Note that the compact equality test assumes the same field order in these fixtures; compare parsed values for general JSON equivalence.

### B03 — missing, null, false and filtering

```bash
jq -c '.[] | {id, note_present:has("note"), note, enabled, unsafe_default:(.enabled // true)}' input/events.json
printf 'ERROR count='; jq '[.[] | select(.level=="ERROR")] | length' input/events.json
printf 'valid no-match count='; jq '[.[] | select(.level=="WARN")] | length' input/events.json
printf 'all on empty='; jq -n '[] | all(.[]; false)'
```

Expected stdout:

```text
{"id":"ev-002","note_present":true,"note":null,"enabled":false,"unsafe_default":true}
{"id":"ev-001","note_present":false,"note":null,"enabled":true,"unsafe_default":true}
{"id":"ev-003","note_present":true,"note":"retry","enabled":true,"unsafe_default":true}
ERROR count=2
valid no-match count=0
all on empty=true
```

`//` treats false and null as alternatives, not only absent fields. Use `has` before projection if presence matters. `all` on no elements is vacuously true, hence enforce dataset cardinality separately. `select` can legitimately emit no values; a collected empty array has meaning under an explicit policy. `jq -e` uses the last emitted value (non-false/non-null = 0, false/null = 1, no result = 4), so it is not an all-record validation gate.

### B04 — parse/status fault demonstrations (disposable outputs)

```bash
set +e
printf 'false\ntrue\n' | jq -e . > work/last-output.txt
s=("$?" "${PIPESTATUS[@]}")
printf 'last-output status=%s stages=%s,%s\n' "${s[@]}"
printf '{} {}\n' | jq -Rce 'fromjson' > work/multiple.partial 2>work/multiple.err
s=("$?" "${PIPESTATUS[@]}")
printf 'two values on one line rejected=%s\n' "$([[ ${s[0]} != 0 ]] && printf yes || printf no)"
[[ ${s[0]} != 0 ]] || exit 1
printf '{}\n\n' | jq -Rce 'fromjson' > work/blank.partial 2>work/blank.err
s=("$?" "${PIPESTATUS[@]}")
[[ ${s[0]} != 0 ]] || exit 1
printf 'blank rejected; partial output LF='; wc -l < work/blank.partial
jq -ne 'empty' > work/empty.partial
rc=$?
printf 'no result status=%s\n' "$rc"
set -e
[[ $rc == 4 ]]
printf 'duplicate-member parser observation: '; printf '{"id":1,"id":2}\n' | jq -c .
```

Expected stdout (jq 1.7):

```text
last-output status=0 stages=0,0
two values on one line rejected=yes
blank rejected; partial output LF=1
no result status=4
duplicate-member parser observation: {"id":2}
```

Capture pipeline and stage statuses together in a single assignment, before any other command. The deliberately malformed line follows a valid one: the first record may already have been written. Duplicate member names are a parser interoperability issue (RFC 8259 recommends uniqueness); jq's observed last-member behavior cannot detect duplicates after parsing. Never publish these partial artifacts. Error files in this lab contain only synthetic data; production diagnostics must avoid exposing raw records.

## 4. Build the validation and transformation workflow

### B05 — supplied independent validation helper

This small Python reference helper enforces the declared restricted contract before jq consumes input. It uses strict UTF-8 decoding, `object_pairs_hook` before dictionary construction, strict JSON decoding, rejection of fractional/exponent tokens, and type checks that distinguish Boolean from integer. A second invocation compares the candidate against a hand-written oracle, not against output derived by the jq filter. No Python study is required; read the contract and treat the helper as a supplied test instrument. It is bounded to known fixtures and is not a generic secure parser.

```bash
cat > work/check.py <<'PY'
import json, re, sys
from pathlib import Path

LIMIT = 65536

class ContractError(ValueError):
    pass

def require(ok, reason):
    if not ok:
        raise ContractError(reason)

def reject_number(_):
    raise ContractError('numeric token outside integer contract')

def pairs(items):
    d = {}
    for k, v in items:
        require(k not in d, 'duplicate object member')
        d[k] = v
    return d

def decode(s):
    obj = json.loads(s, object_pairs_hook=pairs,
                     parse_constant=reject_number, parse_float=reject_number)
    # Strict UTF-8 serialization rejects escaped lone surrogates too.
    json.dumps(obj, ensure_ascii=False, allow_nan=False).encode('utf-8')
    return obj

def load_text(name):
    p = Path(name)
    require(p.is_file() and not p.is_symlink(), 'not regular input')
    with p.open('rb') as f:
        raw = f.read(LIMIT + 1)
    require(1 <= len(raw) <= LIMIT, 'byte budget')
    require(not raw.startswith(b'\xef\xbb\xbf'), 'BOM')
    require(b'\x00' not in raw and b'\r' not in raw.replace(b'\r\n', b''), 'NUL or bare CR')
    return raw.decode('utf-8', errors='strict')

def records(name, kind):
    s = load_text(name)
    if kind == 'json':
        rows = decode(s)
        require(type(rows) is list, 'expected array')
    elif kind == 'jsonl':
        lines = s.split('\n')
        if lines[-1] == '':
            lines.pop()                 # optional final LF, not a blank record
        require(1 <= len(lines) <= 100, 'line budget')
        rows = []
        for line in lines:
            require(bool(line.strip(' \t\r')), 'blank record')
            rows.append(decode(line))   # exactly one JSON value per physical line
    else:
        raise ValueError('unknown mode')
    require(1 <= len(rows) <= 100, 'record budget')
    ids = set()
    required = {'id', 'level', 'enabled', 'latency_ms'}
    for r in rows:
        require(type(r) is dict, 'expected object')
        require(required <= r.keys() <= required | {'note', 'message'}, 'key contract')
        require(type(r['id']) is str and re.fullmatch(r'ev-[0-9]{3}', r['id']), 'ID type or format')
        require(r['id'] not in ids, 'duplicate ID')
        ids.add(r['id'])
        require(type(r['level']) is str and r['level'] in ('ERROR', 'INFO', 'WARN'), 'level')
        require(type(r['enabled']) is bool, 'enabled type')
        n = r['latency_ms']
        require(type(n) is int and 0 <= n <= 1000000, 'latency type or range')
        if 'note' in r:
            require(r['note'] is None or (type(r['note']) is str and len(r['note']) <= 64), 'note')
        if 'message' in r:
            require(type(r['message']) is str and len(r['message']) <= 128, 'message')
    return rows

def canonical(obj):
    # Type-aware comparison: unlike Python ==, true and 1 serialize differently.
    return json.dumps(obj, sort_keys=True, ensure_ascii=True, separators=(',', ':'), allow_nan=False)

try:
    mode, *args = sys.argv[1:]
    if mode == 'validate' and len(args) == 2:
        records(*args)
    elif mode == 'compare' and len(args) == 2:
        actual, expected = (decode(load_text(p)) for p in args)
        require(canonical(actual) == canonical(expected), 'golden mismatch')
    else:
        raise ValueError('usage')
except (ValueError, OSError, RecursionError, OverflowError) as e:
    # No raw input or field value in diagnostics.
    print('validation rejected: ' + (str(e) if type(e) is ContractError else type(e).__name__), file=sys.stderr)
    sys.exit(65)
PY
python3 work/check.py validate input/events.json json
python3 work/check.py validate input/events.jsonl jsonl
printf 'reference checks accepted both inputs\n'
```

Expected stdout:

```text
reference checks accepted both inputs
```

`decode` uses JSON syntax validation rather than a regex to parse objects. The ID regex is only a field-level constraint. A `ContractError` raised by the explicit `require` carries a fixed reason; JSONDecodeError and Unicode errors are reported by type, not raw input. Python's `strict=True` default is not a duplicate-key or non-finite-number guarantee; the hooks implement extra rules. The byte cap precedes reading the payload; the shell workflow below assumes files are stable and the directory is not writable by other actors. Optional YAML input must be validated separately before conversion.

### B06 — jq filter, complete schema gate and safe publication function

The main transformation remains jq. Its input is a validated array from either representation. The filter repeats key shape/type/range/uniqueness guards as defense in depth; jq cannot recover duplicate members or original number-token spellings once parsed. `map` preserves one event per input. `group_by(.level)` sorts groups by key. `add` operates on bounded numeric arrays; nonempty groups ensure no accidental null total.

```bash
cat > work/report.jq <<'JQ'
def row_ok:
  if type != "object" then false else
    has("id") and has("level") and has("enabled") and has("latency_ms")
    and ((keys_unsorted - ["id","level","enabled","latency_ms","note","message"]) | length == 0)
    and (.id | if type == "string" then test("^ev-[0-9]{3}$") and length == 6 else false end)
    and (.level | . == "ERROR" or . == "INFO" or . == "WARN")
    and (.enabled | type == "boolean")
    and (.latency_ms | if type == "number" then floor == . and . >= 0 and . <= 1000000 else false end)
    and (if has("note") then (.note | . == null or (type == "string" and length <= 64)) else true end)
    and (if has("message") then (.message | type == "string" and length <= 128) else true end)
  end;
if type != "array" then error("array required")
elif length < 1 or length > 100 then error("record budget")
elif (all(.[]; row_ok) | not) then error("row schema")
elif ([.[].id] | unique | length) != length then error("duplicate ID")
else
  map({id,level,enabled,latency_ms,note_present:has("note"),note}) | sort_by(.id)
  | . as $events
  | {events:$events,
     groups:($events | group_by(.level) | map({level:.[0].level,count:length,latency_sum_ms:(map(.latency_ms)|add)})),
     event_count:($events|length),latency_sum_ms:($events|map(.latency_ms)|add)}
end
JQ
cat > work/publish.sh <<'BASH'
# Source from the fresh private lab. Only known fixture paths are permitted.
publish() (
    set -o pipefail
    local src=$1 kind=$2 oracle=$3 dest=$4
    local tmp before after bytes
    [[ -f $src && ! -L $src && -f $oracle && ! -L $oracle ]] || return 60
    [[ ! -e $dest && ! -L $dest ]] || return 61
    bytes=$(wc -c < "$src") || return 62
    [[ $bytes -ge 1 && $bytes -le 65536 ]] || return 62
    before=$(sha256sum -- "$src") || return 63
    timeout 5s iconv -f UTF-8 -t UTF-8 "$src" >/dev/null 2>/dev/null || return 64
    timeout 5s python3 work/check.py validate "$src" "$kind" || return 65
    tmp=$(mktemp out/.candidate.XXXXXXXX) || return 66
    trap 'rm -f -- "$tmp"' EXIT
    # Capture every stage; a later successful consumer cannot excuse a failure.
    if [[ $kind == jsonl ]]; then
        if timeout 5s jq -Rce 'fromjson' "$src" | timeout 5s jq -sec -f work/report.jq > "$tmp"; then
            stages=("${PIPESTATUS[@]}")
        else
            stages=("${PIPESTATUS[@]}")
        fi
        [[ ${stages[*]} == '0 0' ]] || return 67
    else
        timeout 5s jq -ec -f work/report.jq "$src" > "$tmp" || return 67
    fi
    timeout 5s python3 work/check.py compare "$tmp" "$oracle" || return 68
    after=$(sha256sum -- "$src") || return 69
    [[ $before == "$after" ]] || return 69
    # Same-directory hard-link publication, new destination only; no -f.
    ln -T -- "$tmp" "$dest" || return 70
)
BASH
source work/publish.sh
publish input/events.json json golden/guided.json out/array.json
publish input/events.jsonl jsonl golden/guided.json out/lines.json
cmp out/array.json out/lines.json
jq -c '{event_count,latency_sum_ms,groups}' out/lines.json
printf 'array and JSONL report bytes equal\n'
```

Expected stdout:

```text
{"event_count":3,"latency_sum_ms":50,"groups":[{"level":"ERROR","count":2,"latency_sum_ms":50},{"level":"INFO","count":1,"latency_sum_ms":0}]}
array and JSONL report bytes equal
```

Function runs in a subshell; EXIT trap removes only its candidate. `ln -T` links the completely verified file to a new name in the same private output directory; existing names are never intentionally replaced. This is a create-only publication policy, not a transactional replacement protocol or fsync durability guarantee. Caller must supply known paths under the controlled workspace, not arbitrary user paths. No concurrent writers or mutable input aliases are supported; before/after hashes cannot detect an adversary that changes and restores input. Error codes 60–70 belong to the wrapper, not jq; timeout failures map to stage failure. Log the returned code, never assume success from readable output. Use distinct output names for reruns and compare bytes; an existing destination is a collision, not permission to overwrite.

### B07 — equivalent valid boundaries

Create CRLF and no-final-LF variants from the synthetic fixture. Test a valid zero and maximum latency separately with a known independent boundary oracle. This distinguishes allowed formatting variation from unsupported record framing.

```bash
python3 - <<'PY'
from pathlib import Path
p=Path('input/events.jsonl').read_bytes()
Path('input/crlf.jsonl').write_bytes(p.replace(b'\n', b'\r\n'))
Path('input/no-final-lf.jsonl').write_bytes(p[:-1])
PY
cat > input/bound.jsonl <<'JSONL'
{"id":"ev-999","level":"WARN","enabled":false,"latency_ms":1000000,"note":""}
JSONL
cat > golden/bound.json <<'JSON'
{"events":[{"id":"ev-999","level":"WARN","enabled":false,"latency_ms":1000000,"note_present":true,"note":""}],"groups":[{"level":"WARN","count":1,"latency_sum_ms":1000000}],"event_count":1,"latency_sum_ms":1000000}
JSON
for name in crlf no-final-lf; do
    publish "input/$name.jsonl" jsonl golden/guided.json "out/$name.json"
    cmp out/lines.json "out/$name.json"
done
publish input/bound.jsonl jsonl golden/bound.json out/bound.json
printf 'valid boundary cases=3\n'
printf 'no-final-LF physical LF='; wc -l < input/no-final-lf.jsonl
printf 'logical records='; jq -Rce 'fromjson' input/no-final-lf.jsonl | jq -s 'length'
```

Expected stdout:

```text
valid boundary cases=3
no-final-LF physical LF=2
logical records=3
```

A final unterminated but valid record is accepted by JSON Lines conventions. Do not add a blank record to make the physical count agree. CRLF support must be checked against the actual implementation, not assumed on arbitrary platforms. Empty note string is different from explicit null and missing note.

## 5. Failure injection and independent verification

### B08 — reject invalid datasets before publication

Create a separate malformed corpus. Each invalid case has exactly one intended defect unless otherwise noted. Generate faults only in `bad/`; never edit the original. Preserve a trusted copy of the known-good report and hash every fixture before running negative tests. The wrapper checks encoding and strict validation before transformation; failures should return 62, 64 or 65 for these fixtures, never a collision or later report mismatch. `bad/invalid-utf8.jsonl` should fail iconv or the strict decoder.

```bash
python3 - <<'PY'
import json
from pathlib import Path
p=Path('bad')
r={'id':'ev-001','level':'INFO','enabled':True,'latency_ms':0}
b=json.dumps(r,separators=(',',':')).encode()
def put(name, data):
    (p/name).write_bytes(data)
def row(name, **changes):
    put(name, json.dumps(r | changes,separators=(',',':')).encode()+b'\n')
put('empty.jsonl',b'')
put('blank.jsonl',b+b'\n\n')
put('whitespace.jsonl',b+b'\n \t\n')
put('malformed.jsonl',b+b'\n{"id":\n')
put('multi.jsonl',b+b' '+b+b'\n')
put('multiline.jsonl',json.dumps(r,indent=2).encode()+b'\n')
put('scalar.jsonl',b'null\n')
put('duplicate-id.jsonl',b+b'\n'+b+b'\n')
put('duplicate-key.jsonl',b.replace(b'"enabled":true',b'"enabled":false,"enabled":true')+b'\n')
put('missing.jsonl',json.dumps({k:v for k,v in r.items() if k!='id'}).encode()+b'\n')
row('null-id.jsonl',id=None)
row('numeric-id.jsonl',id=1)
row('bad-level.jsonl',level='error')
row('null-level.jsonl',level=None)
row('enabled-number.jsonl',enabled=1)
row('negative.jsonl',latency_ms=-1)
row('over-range.jsonl',latency_ms=1000001)
row('float.jsonl',latency_ms=1.0)
row('null-latency.jsonl',latency_ms=None)
row('extra-key.jsonl',unexpected=True)
row('note-number.jsonl',note=1)
row('surrogate.jsonl',note='\ud800')
row('nan.jsonl',latency_ms=float('nan'))
put('invalid-utf8.jsonl',b.replace(b'INFO',b'INF\xff')+b'\n')
put('bom.jsonl',b'\xef\xbb\xbf'+b+b'\n')
put('bare-cr.jsonl',b+b'\r')
put('over-bytes.jsonl',b' '*65537)
put('over-records.jsonl',b'\n'.join(json.dumps(r | {'id':f'ev-{i:03}'},separators=(',',':')).encode() for i in range(101))+b'\n')
put('empty-array.json',b'[]\n')
put('two-documents.json',b'['+b+b'] ['+b+b']\n')
put('object.json',b+b'\n')
PY
sha256sum input/* golden/* bad/* > work/fixtures.sha256
cp out/lines.json work/previous.json
n=0
for f in bad/*; do
    kind=${f##*.}
    if publish "$f" "$kind" golden/guided.json out/rejected.json 2>work/reject.err; then
        printf 'unexpected acceptance\n' >&2; exit 1
    else
        rc=$?
    fi
    case $rc in 62|64|65) ;; *) printf 'unexpected rejection stage %s\n' "$rc" >&2; exit 1;; esac
    [[ ! -e out/rejected.json && ! -L out/rejected.json ]]
    printf '%s status=%s\n' "${f##*/}" "$rc" >> work/rejections.txt
    n=$((n+1))
done
[[ $n == 31 ]]
cmp out/lines.json work/previous.json
sha256sum --check --status work/fixtures.sha256
printf 'invalid fixtures rejected=%s; original report unchanged\n' "$n"
```

Expected stdout:

```text
invalid fixtures rejected=31; original report unchanged
```

Inspect `work/rejections.txt` (only fixture basenames and wrapper codes). Reason categories: byte/encoding, framing, shape, missing/null field, wrong type/range, duplicate member/ID, unsupported key, cardinality. In production capture safe reason codes and counts rather than unredacted stderr. On failure stop, preserve the prior report and diagnose the failed gate; do not filter out invalid rows silently or retry with looser validation.

### B09 — reject incorrect reports, check pipeline status and destination collision

A syntactically valid report may be semantically wrong. Deliberately corrupt five candidates and require rejection by the independent comparator. Use a bad oracle to force wrapper post-transform rejection; a valid input and successful jq do not excuse mismatch. Inject an upstream failure without touching originals. Finally test create-only collision behavior.

```bash
jq '.events[0].enabled=1' out/lines.json > work/type-wrong.json
jq '.events[0].note_present=true' out/lines.json > work/presence-wrong.json
jq '.groups[0].count=1' out/lines.json > work/count-wrong.json
jq '.events[1].message="SYNTHETIC_CANARY_2"' out/lines.json > work/leak-wrong.json
jq '.events |= reverse' out/lines.json > work/order-wrong.json
n=0
for f in work/*-wrong.json; do
    if python3 work/check.py compare "$f" golden/guided.json 2>/dev/null; then exit 1; else rc=$?; fi
    [[ $rc == 65 ]]; n=$((n+1))
done
[[ $n == 5 ]]
if publish input/events.jsonl jsonl work/count-wrong.json out/bad-oracle.json 2>/dev/null; then exit 1; else rc=$?; fi
[[ $rc == 68 && ! -e out/bad-oracle.json ]]
if publish input/events.jsonl jsonl golden/guided.json out/lines.json; then exit 1; else rc=$?; fi
[[ $rc == 61 ]]
set +e
{ cat input/events.jsonl; exit 7; } | jq -sc -f work/report.jq > work/failed.partial
s=("$?" "${PIPESTATUS[@]}")
set -e
[[ ${s[*]} == '7 7 0' ]]
# The output can match the golden despite producer failure; status is mandatory too.
python3 work/check.py compare work/failed.partial golden/guided.json
cmp out/lines.json work/previous.json
[[ -z $(find out -maxdepth 1 -name '.candidate.*' -print -quit) ]]
sha256sum --check --status work/fixtures.sha256
printf 'incorrect candidates=%s; wrapper verification and collision rejected\n' "$n"
printf 'pipeline=%s; stages=%s,%s; partial not published\n' "${s[@]}"
```

Expected stdout:

```text
incorrect candidates=5; wrapper verification and collision rejected
pipeline=7; stages=7,0; partial not published
```

The injected producer deliberately emits complete-looking data then exits 7. Both semantic verification and pipeline status checks are necessary. A comparator may accept an output yet the processing run must fail. No candidate remains in `out/` after these ordinary failure paths. The check does not model SIGKILL, power loss, filesystem races or storage exhaustion.

## 6. Independent practical exercise

**Do not read the answer key until you have predicted and attempted the task.** Create the fresh fixture below, derive the oracle manually, reuse the supplied helpers, and adapt the workflow yourself. Test both representations, one missing final LF, explicit null, missing note, false, zero, and unknown level. Use `--arg` if constructing a dynamic jq predicate; never interpolate untrusted data as jq code. Add an independent check for the selected ERROR records. Record predicted and observed counts, total, groups, unique IDs, presence flags, and input hashes. Demonstrate rejection before publication for duplicate ID and extra value on one physical line. Preserve previous report and demonstrate reproducibility with a new destination. Do not copy the guided oracle or edit any input to make a test pass.

Independent input (four physical records):

```jsonl
{"id":"ev-104","level":"INFO","enabled":false,"latency_ms":0,"note":null}
{"id":"ev-101","level":"WARN","enabled":true,"latency_ms":15,"note":""}
{"id":"ev-103","level":"ERROR","enabled":false,"latency_ms":45,"message":"SYNTHETIC_PRIVATE"}
{"id":"ev-102","level":"INFO","enabled":true,"latency_ms":10,"note":"ready"}
```

Tasks:

1. Calculate counts and sums for each level, total count and sum, ERROR proportion, and sorted IDs. Explain why zero and false must survive.
2. Create two representations (JSONL and array), independently compare their parsed values. Calculate logical record count and physical LF count when the last LF is omitted.
3. Build your own golden report before running jq. Use an allowlist, include `note_present`, preserve null and false, sort events by ID and groups by level. Verify the candidate with the helper and the hand-authored oracle.
4. Inject unknown level, duplicate ID and extra value on the final line; record exact failure status and ensure no rejected output appears. Inject a wrong group total and verify the comparator rejects it.
5. Generate a new output name, compare bytes and check hashes. Explain why byte equality alone is not proof of correctness or authenticity. Demonstrate the no-overwrite policy.
6. Challenge: use `jq -Rnc 'reduce (inputs|fromjson) as $r (...)'` on a strictly prevalidated bounded JSONL file to count level frequencies without retaining whole events. Compare counts to your golden. Discuss retained state, duplicate-ID state and why the prevalidation helper itself retains rows. The challenge is conceptual extension unless you execute and record your own solution; not part of the authoring test count.

### B10 — reference answer key and authoring regression (after independent attempt)

Expected: ERROR count 1/sum 45, INFO count 2/sum 10, WARN count 1/sum 15; total count 4/sum 70 ms; ERROR proportion 25%; IDs ev-101, ev-102, ev-103, ev-104. Overall mean 17.5 ms. INFO mean 5 ms. `note_present` for ev-103 false, ev-104 true; enabled false for both. Without final LF, `wc -l` reports 3, but there are four logical records. Below is a reference solution and test fixture; use it only after your own attempt. The authoring regression tests the answer key, not learner performance.

```bash
cat > input/independent.jsonl <<'JSONL'
{"id":"ev-104","level":"INFO","enabled":false,"latency_ms":0,"note":null}
{"id":"ev-101","level":"WARN","enabled":true,"latency_ms":15,"note":""}
{"id":"ev-103","level":"ERROR","enabled":false,"latency_ms":45,"message":"SYNTHETIC_PRIVATE"}
{"id":"ev-102","level":"INFO","enabled":true,"latency_ms":10,"note":"ready"}
JSONL
cat > golden/independent.json <<'JSON'
{"events":[{"id":"ev-101","level":"WARN","enabled":true,"latency_ms":15,"note_present":true,"note":""},{"id":"ev-102","level":"INFO","enabled":true,"latency_ms":10,"note_present":true,"note":"ready"},{"id":"ev-103","level":"ERROR","enabled":false,"latency_ms":45,"note_present":false,"note":null},{"id":"ev-104","level":"INFO","enabled":false,"latency_ms":0,"note_present":true,"note":null}],"groups":[{"level":"ERROR","count":1,"latency_sum_ms":45},{"level":"INFO","count":2,"latency_sum_ms":10},{"level":"WARN","count":1,"latency_sum_ms":15}],"event_count":4,"latency_sum_ms":70}
JSON
jq -Rce 'fromjson' input/independent.jsonl | jq -s . > input/independent.json
python3 - <<'PY'
from pathlib import Path
p=Path('input/independent.jsonl').read_bytes()
lines=p.splitlines()
Path('input/independent-no-lf.jsonl').write_bytes(p[:-1])
Path('bad/ind-level.jsonl').write_bytes(p.replace(b'"WARN"',b'"DEBUG"'))
Path('bad/ind-duplicate.jsonl').write_bytes(p+lines[0]+b'\n')
Path('bad/ind-multi.jsonl').write_bytes(p[:-1]+b' '+lines[0]+b'\n')
PY
sha256sum input/independent* golden/independent.json bad/ind-*.jsonl > work/independent.sha256
publish input/independent.jsonl jsonl golden/independent.json out/independent.json
publish input/independent.json json golden/independent.json out/independent-array.json
publish input/independent-no-lf.jsonl jsonl golden/independent.json out/independent-no-lf.json
cmp out/independent.json out/independent-array.json
cmp out/independent.json out/independent-no-lf.json
jq -ec --arg level ERROR '[.events[] | select(.level==$level) | .id] == ["ev-103"]' out/independent.json
n=0
for f in bad/ind-*.jsonl; do
    if publish "$f" jsonl golden/independent.json out/ind-rejected.json 2>/dev/null; then exit 1; else rc=$?; fi
    [[ $rc == 65 && ! -e out/ind-rejected.json ]]; n=$((n+1))
done
[[ $n == 3 ]]
jq '.latency_sum_ms=71' out/independent.json > work/ind-wrong.json
if python3 work/check.py compare work/ind-wrong.json golden/independent.json 2>/dev/null; then exit 1; else rc=$?; fi
[[ $rc == 65 ]]
sha256sum --check --status work/independent.sha256
sha256sum --check --status work/fixtures.sha256
sha256sum --check --status work/guided.sha256
cmp out/lines.json work/previous.json
jq -c '{event_count,latency_sum_ms,groups}' out/independent.json
printf 'independent invalid inputs=%s; wrong total rejected; checksums OK\n' "$n"
```

Expected stdout:

```text
true
{"event_count":4,"latency_sum_ms":70,"groups":[{"level":"ERROR","count":1,"latency_sum_ms":45},{"level":"INFO","count":2,"latency_sum_ms":10},{"level":"WARN","count":1,"latency_sum_ms":15}]}
independent invalid inputs=3; wrong total rejected; checksums OK
```

### B11 — regression at the declared resource boundaries and direct jq guard

This additional regression checks the defense-in-depth jq guard separately from the Python reference parser. It also constructs a 100-event JSONL file padded with legal spaces to exactly 65,536 bytes; expected count and total are derived from fixture construction, not jq. All events have the maximum latency, and the first note contains genuine UTF-8 including a supplementary-plane character. The oracle is independently constructed in Python for the repeated-data boundary, rather than manually listing 100 near-identical records.

```bash
python3 - <<'PY'
import json
from pathlib import Path
rows = [dict(id=f'ev-{i:03}', level='INFO', enabled=False, latency_ms=1000000) for i in range(100)]
rows[0]['note'] = 'café \U0001f600'
raw = b'\n'.join(json.dumps(r,ensure_ascii=False,separators=(',',':')).encode('utf-8') for r in rows)
assert len(raw)<65535
Path('input/max.jsonl').write_bytes(raw+b' '*(65535-len(raw))+b'\n')
expected = [dict(r, note_present=(i==0), note=('café \U0001f600' if i==0 else None)) for i,r in enumerate(rows)]
Path('golden/max.json').write_text(json.dumps(dict(events=expected, groups=[dict(level='INFO',count=100,latency_sum_ms=100000000)],event_count=100,latency_sum_ms=100000000)),encoding='utf-8')
# Bypass the outer validator only in disposable direct filter tests, not publication.
names = ['bad-level','null-level','numeric-id','null-id','missing','enabled-number','negative','over-range','null-latency','extra-key','note-number','scalar','duplicate-id','over-records']
for n in names:
    data = [json.loads(line) for line in Path(f'bad/{n}.jsonl').read_text().splitlines()]
    Path(f'work/direct-{n}.json').write_text(json.dumps(data))
PY
sha256sum input/max.jsonl golden/max.json > work/max.sha256
publish input/max.jsonl jsonl golden/max.json out/max.json
printf 'maximum input bytes='; wc -c < input/max.jsonl
jq -c '{event_count,latency_sum_ms}' out/max.json
n=0
for f in work/direct-*.json; do
    if jq -ec -f work/report.jq "$f" > work/direct.partial 2>/dev/null; then exit 1; else rc=$?; fi
    [[ $rc != 0 && ! -s work/direct.partial ]]; n=$((n+1))
done
[[ $n == 14 ]]
sha256sum --check --status work/max.sha256
sha256sum --check --status work/fixtures.sha256
sha256sum --check --status work/independent.sha256
cmp out/lines.json work/previous.json
printf 'direct jq invalid arrays rejected=%s\n' "$n"
```

Expected stdout:

```text
maximum input bytes=65536
{"event_count":100,"latency_sum_ms":100000000}
direct jq invalid arrays rejected=14
```

These tests establish the stated boundary in the reference environment only. The direct filter is not a replacement for strict input framing, UTF-8 decoding, duplicate-member detection or lexical numeric validation. The byte cap is an application input limit, not a process RSS limit.

### Optional separate YAML extension (not required for JSONL mastery)

Reopen Lesson 31 before proceeding. On an authorized machine, identify the actual installed yq implementation (`command -v yq`, `yq --version`, help), create a small synthetic YAML mapping with explicit strings and Booleans, inspect scalar types, and compare its parsed JSON output with a handwritten equivalent. Mike Farah yq v4 and Kislyuk yq have distinct options, parsing/serialization semantics and dependencies. Do not feed YAML directly to jq or assume a YAML-to-JSON conversion preserves comments, anchors, tags, duplicate members, or original scalar representation. Apply a separate YAML admission policy. Native yq exercise is optional, not part of tested blocks; both implementations were unavailable during earlier Lesson 31 verification and current presence is checked in the authoring evidence below. No new YAML commands are prescribed as mandatory.

## 7. Troubleshooting, recovery and trade-offs

| Symptom | Likely cause | Diagnostic / corrective action |
|---|---|---|
| `jq -e` returns zero after earlier false | Last-output policy | Collect exactly one Boolean decision and require cardinality and all rows. |
| Ordinary jq accepts two objects on a line | Whitespace-separated stream rather than JSONL framing | Validate physical lines with raw input and `fromjson`; independent strict decoder. |
| `jq -R` sees blank input record | Extra newline or whitespace line | Reject; inspect synthetic fixture bytes; do not silently discard. |
| UTF-8 conversion succeeds but parser rejects | Encoding and syntax differ; implementation extensions | Check both gates; avoid `iconv -c` because it can discard input. |
| Missing field and explicit null appear identical | `.note` alone conflates them | Use `has("note")` before projection. |
| False becomes true | Defaulting via `// true` | Preserve typed field directly. |
| Count of groups wrong | Filter misuses `group_by`, `map`, or input shape | Trace one row and compare against handwritten totals. |
| JSON array gets wrapped again | Slurp applied to single array document | For JSON input use direct array filter; for JSONL collect values deliberately. |
| `wc -l` is one less than records | Valid final record without LF | Count parsed logical records, not only LF. |
| Duplicate ID or duplicate member | Conflicting identity or parser collapse | Reject according to policy before transformation; never choose first/last implicitly. |
| Output appears valid but pipeline failed | Partial writes or upstream exit failure | Capture per-stage status; reject all candidates for failed run. |
| Output type mismatch | Numeric/Boolean coercion, accidental raw output | Compare parsed typed values with independent oracle. |
| Existing destination | Create-only policy | Keep old output; use a fresh name and compare. |
| Large workload fails budget | Deliberate lab limit | Do not increase limits blindly. Use Lesson 35 for memory-state reasoning and later engineering for resource isolation. |

Recovery: stop on unexpected status or output. Keep immutable fixtures and prior published report. Record versions, input name, size, expected gate, actual status and sanitized reason. Diagnose the first failing gate, create a fresh synthetic corrected fixture rather than editing the evidence, rerun validation, transformation and comparison. Remove only your owned disposable workspace after retaining the requested evidence; never use recursive deletion of a guessed or unquoted path. No automated cleanup of the whole workspace is required.

Engineering application: AI inference events, data-pipeline diagnostics, service telemetry and dataset ingestion commonly use JSONL. An event count differs from request count, a report hash differs from semantic correctness, and a syntactic parser differs from a schema validator. Whitelisting fields limits output exposure but is not sufficient for arbitrary sensitive text (e.g., a `note` may itself carry sensitive content); design data minimization at source and use format-specific policies. Distributed processing, durable event stores, schema registries, access control and privacy testing are downstream topics.

## 8. Evidence and mastery assessment

Record this evidence for each guided and independent run. Do not include raw sensitive content or actual credentials. Record UTC date/time, actual environment and command versions, input representation, expected and actual bytes and logical rows, expected counts/sums, exact status vectors, candidate comparison result, original hashes before/after, output hash and publication outcome. Keep the handwritten oracle and rejection ledger. A hash checks byte equality relative to a trusted baseline, not authenticity. Do not report measurements you did not perform.

| Evidence item | Learner result |
|---|---|
| Tool versions, private workspace and authorization | pending |
| Predictions before execution (counts/sums/ID ordering) | pending |
| Guided JSON/JSONL equivalent report comparison | pending |
| Boundary tests (CRLF, missing LF, zero, null and false) | pending |
| Rejection ledger (fixture, gate, status, no publication) | pending |
| Original and output checksums, previous report comparison | pending |
| Independent oracle, transformed report, negative tests | pending |
| Explanation of parser vs schema vs semantic checks | pending |
| Resource limits, failure recovery and residual risks | pending |

100-point mastery rubric:

| Criterion | Points | Acceptance |
|---|---:|---|
| Admission, safety, reproducible setup | 10 | Correct tools, private non-root workspace, synthetic-only data. |
| JSON vs JSONL framing and encoding | 15 | All valid variants accepted; all assigned malformed framing/encoding cases rejected. |
| Schema and missing-value policy | 15 | ID, level, Boolean, integer, presence and uniqueness correctly handled. |
| jq projection and aggregation | 20 | Correct allowlist, group counts/sums, ordering and preserved types. |
| Failure handling and publication | 15 | Status vector captured, partial outputs not published, collisions preserve old output. |
| Independent golden and checksum verification | 15 | Independent expected outputs, exact comparisons and immutable input hashes. |
| Troubleshooting, resource and conceptual explanation | 10 | Explain all assigned failure modes and memory/safety limits without AI assistance. |
| Total | 100 | ≥85 plus mandatory gates below. |

Mandatory gates irrespective of score: no real sensitive inputs; all assigned invalid cases rejected at intended gate; no false/zero/null loss; correct independent group counts and sums; no publication after failure; original input and previous report preserved; genuine learner execution evidence. If any gate fails, remediate and rerun before claiming mastery. Answer key execution by the author is not learner completion.

Review questions (answer before consulting explanations): Why can `jq .` accept input that is invalid JSONL? Why does `fromjson` not establish schema validity? How do `has` and `//` differ? Why can an empty array pass `all`? Why check duplicate ID separately from duplicate member? Why does an apparently correct partial report still require rejection on pipeline failure? What is the worst-case retained state of grouping, and how would a count-only reducer differ? Why is atomic create-only publication not crash durability?

## 9. Technical source register

Sources retrieved during authoring; claims checked against official documentation and actual installed versions where applicable. These are references rather than a claim of full multi-implementation conformance.

| ID | Source | Verification purpose |
|---|---|---|
| S1 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | Raw input, compact output, slurp, `fromjson`, `group_by`, alternative operator, exit status and schema filters; matched installed jq 1.7. |
| S2 | [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html) | JSON grammar, types, UTF-8, duplicate names, numeric interoperability. |
| S3 | [JSON Lines](https://jsonlines.org/) | UTF-8, no BOM, one valid value per line, line terminator convention. |
| S4 | [Python 3.13 json documentation](https://docs.python.org/3.13/library/json.html) | Decoder hooks, non-finite values, repeated members, type handling. |
| S5 | [Linux iconv(1)](https://man7.org/linux/man-pages/man1/iconv.1.html) | Encoding conversion and failure handling; local glibc implementation tested. |
| S6 | [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Default and pipefail pipeline return policy. |
| S7 | [Bash variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | `PIPESTATUS` capture. |
| S8 | [Bash set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) | `errexit` conditional limitations. |
| S9 | [GNU Coreutils link invocation](https://www.gnu.org/software/coreutils/manual/html_node/link-invocation.html) | GNU hard-link creation and no-target-directory semantics, corroborated by local `ln --help` and collision tests. |

Optional YAML reference: Lesson 31's documented implementation distinctions; native yq commands not part of this lab's authoring execution. Source verification does not replace command testing; platform-specific evidence is bounded to the installed GNU/Linux toolchain. The exact upstream revision remains a separate curriculum alignment blocker.

## 10. Authoring execution evidence and correction/re-review

**Executed environment:** Debian GNU/Linux 13 (trixie), Linux 6.18.64, GNU Bash 5.2.37, jq 1.7, glibc iconv 2.41, CPython 3.13.5, GNU Coreutils 9.7. Native yq absent. The extracted B01–B11 Bash blocks were syntax-checked individually and executed sequentially as the unprivileged `nobody` account in a fresh private directory with a cleared environment, restricted PATH, `LC_ALL=C`, `umask 077` and 60-second outer timeout. The publication helper uses a 5-second limit for each validator/transform command. All eleven exact stdout comparisons matched the independently specified expected outputs and the overall script exited zero. No live logs, external services or privileged commands were used in the learner workflow. The authoring harness used administrative ability only to launch the unprivileged subprocess.

| Test category | Final measured result |
|---|---|
| Bash syntax and execution | 11/11 syntax checks; 11/11 exact stdout matches |
| Guided invalid datasets | 31/31 rejected, two status 62 (byte budget), one status 64 (invalid UTF-8), 28 status 65 (strict reference validation) |
| Independent invalid datasets | 3/3 rejected at status 65 |
| Direct jq guard invalid arrays | 14/14 rejected with nonzero exit and zero output |
| Valid boundaries | 4/4 (CRLF, missing final LF, single event at maximum latency, combined 100-row/65,536-byte/UTF-8 maximum-input case) |
| Successful report candidates | 9/9 compared with independent goldens; guided two representations, three small boundary variants, three independent representations, one maximum-size case |
| Incorrect report rejection | 6/6 deliberately wrong reports (five guided, one independent); an additional wrapper test rejected a wrong oracle at 68 |
| Pipeline failure | status vector 7,0; candidate matched golden but was not published |
| Destination collision | 1/1 rejected at 61; previous report byte-identical |
| Input and oracle checksums | 47/47 distinct files (38 guided fixtures and goldens + 7 independent + 2 maximum-boundary); all rechecked after processing |
| Prior generated Markdown files | 25/25 SHA-256 comparisons unchanged |

Actual input sizes, useful for the learner's count/volume evidence:

| Fixture | Bytes | Physical LF count / logical events |
|---|---:|---|
| events.json (array) | 281 | 5 LF / 3 events |
| events.jsonl | 269 | 3 LF / 3 events |
| CRLF JSONL | 272 | 3 LF / 3 events |
| No-final-LF JSONL | 268 | 2 LF / 3 events |
| Single-event boundary JSONL | 78 | 1 LF / 1 event |
| Independent JSONL | 317 | 4 LF / 4 events |
| Independent no-final-LF JSONL | 316 | 3 LF / 4 events |
| Independent pretty JSON array | 464 | 30 LF / 4 events (jq 1.7 serialization; byte size observed) |
| Maximum padded JSONL | 65,536 | 100 LF / 100 events |

The measured guided report is two ERROR and one INFO with total latency 50 ms; independent result one ERROR, two INFO, one WARN with total 70 ms; maximum-case result 100 INFO with total 100,000,000 ms. Expected outputs were written before testing. All verified candidate comparisons are parsed, type-aware exact comparisons, not just checksums or count checks. Field order in JSON objects is not semantic; deterministic byte equality applies only to the identical controlled transformation. Counts above are authoring evidence, not claims of learner mastery.

**Correction log:** Initial B01–B10 execution succeeded. Review identified two opportunities to strengthen the draft: explicitly check the return status of `wc -c` before comparing the byte budget (rather than embedding the command substitution in a conditional), and expose only explicit contract error messages rather than arbitrary `ValueError` strings. Both were corrected, and B11 was added to exercise the exact byte/record boundary and the direct jq schema guard independently. An authoring-script here-document delimiter conflict interrupted the first attempt to insert the supplement; corrected the insertion script before running the final lab. No earlier lesson files were modified. The complete revised B01–B11 sequence passed in a fresh unprivileged workspace, including the 31 negative fixtures at their permitted early gates. Two direct Coreutils documentation URLs were inaccessible; available GNU link documentation and installed help/runtime tests were used instead. These are disclosed rather than treated as exhaustive corroboration.

## 11. Mandatory quality assurance and freeze review

The following register preserves every criterion label from the original roadmap-level prompt. **Addressed** means reviewed within this lab; **Bounded pass** means tested or checked in the stated scope, not universal conformance; **Conditional / pending** means evidence or a dependency is missing; **Outside this file** means owned by another scheduled file, not a module-wide pass. No unconditional approval is implied.

| # | Original review criterion | Status | Lab-specific evidence or scope |
|---:|---|---|---|
| 1 | Instruction compliance | Bounded pass | Target file only; original roadmap-level requirements adapted to lab; freeze withheld. |
| 2 | Curriculum alignment | Conditional / pending | Available trees agree; exact named upstream revision not supplied. |
| 3 | Project tree coverage | Bounded pass | 59-file inventory and lab position checked; other files not redesigned. |
| 4 | Topic completeness | Bounded pass | All mandatory Lab 06 procedure and expected-result items covered; optional YAML separate. |
| 5 | Technical accuracy | Bounded pass | Version-matched manual and B01–B11 execution; not exhaustive conformance. |
| 6 | Source verification | Conditional / pending | Nine sources, two direct Coreutils retrieval failures; full multi-source corroboration pending. |
| 7 | Learning sequence | Addressed | Admission → framing → projection → verification → faults → independent exercise. |
| 8 | Beginner accessibility | Addressed | Explicit contract, hand calculations and supplied black-box checker. |
| 9 | Technical depth | Addressed | Status, parser extensions, memory, strict admission and publication covered within lab scope. |
| 10 | Text and binary data accuracy | Bounded pass | LF versus logical records; exact byte counts measured. |
| 11 | Character encoding accuracy | Bounded pass | iconv and strict UTF-8, invalid bytes/BOM/surrogates and valid Unicode tested. |
| 12 | Data-volume calculation accuracy | Bounded pass | Input bytes and LF counts observed; totals and ratios recalculated. |
| 13 | Large-file inspection | Outside this file | Lesson 03 owns head/tail; complete input checks required here. |
| 14 | Grep accuracy | Outside this file | Labs 01–02 and Lessons 04–05 own grep. |
| 15 | Regular expression accuracy | Bounded pass | Field-level ASCII ID regex with length and type checks; regex not JSON parser. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted variables, literal here-documents and --arg demonstrated. |
| 17 | Ripgrep accuracy | Outside this file | Lesson 07 and Lab 01 own ripgrep. |
| 18 | Field-extraction accuracy | Outside this file | Lesson 08 and Lab 05 own delimiter extraction; JSON requires parser. |
| 19 | Dataset combination accuracy | Outside this file | Lesson 09 and Lab 03 own dataset joins. |
| 20 | Sorting accuracy | Bounded pass | sort_by and group_by deterministic keys; external sort is Lesson 38. |
| 21 | Locale-dependent behavior | Addressed | LC_ALL=C and explicit ASCII ID policy; no universal locale claim. |
| 22 | Deduplication accuracy | Bounded pass | Reject duplicate IDs rather than silently deduplicate; duplicate object names separately rejected. |
| 23 | Character transformation | Outside this file | Lesson 12 owns tr. |
| 24 | Sed accuracy | Outside this file | Lessons 13–14 and Lab 02 own sed. |
| 25 | Safe file editing | Bounded pass | Immutable fixtures and new candidate, checksum and previous report checked. |
| 26 | AWK processing accuracy | Outside this file | Lessons 15–17 and Lab 03 own AWK. |
| 27 | AWK transformation accuracy | Outside this file | AWK transformations are not the jq lab target. |
| 28 | Aggregation accuracy | Bounded pass | Three guided records, four independent records, 100 maximum records; exact sums/counts. |
| 29 | Bulk-processing accuracy | Outside this file | Lessons 18–19 and Lab 04 own batching. |
| 30 | Filename-handling safety | Bounded pass | Fixed known fixture paths, quoted arguments; no arbitrary filename claim. |
| 31 | Stream splitting and formatting | Outside this file | Lessons 20–21 own stream splitting/formatting. |
| 32 | Binary inspection accuracy | Outside this file | Lesson 22 owns binary inspection. |
| 33 | Encoding-conversion accuracy | Bounded pass | iconv gate plus strict second decoder; no lossy conversion. |
| 34 | Base64 accuracy | Outside this file | Lesson 24 owns Base64. |
| 35 | Line-ending normalization | Bounded pass | LF, CRLF, optional final LF and bare CR policy tested. |
| 36 | CSV and TSV accuracy | Outside this file | Lessons 26–27 and Lab 05 own CSV/TSV. |
| 37 | Structured CSV parsing | Outside this file | csvkit/Miller outside this lab. |
| 38 | JSON format accuracy | Bounded pass | Single document, types, null, missing, members and number-token policy checked. |
| 39 | Jq processing accuracy | Bounded pass | jq -R/-c/-e/fromjson, map/select, group_by, sort_by, --arg, 14 direct guard tests. |
| 40 | JSONL processing accuracy | Bounded pass | Physical-line contract, blank/multi/multiline/late failures, CRLF/no LF. |
| 41 | YAML processing accuracy | Conditional / pending | Optional separate YAML extension; native exercise not executed. |
| 42 | Yq implementation compatibility | Conditional / pending | Lesson 31 implementation distinctions reused; no installed yq. |
| 43 | Compressed-stream processing | Outside this file | Lessons 32 and Lab 07 own compressed streams. |
| 44 | Log-processing accuracy | Addressed | Synthetic severity/ID/latency only; timestamp/request semantics owned by Lesson 33. |
| 45 | Data-validation accuracy | Bounded pass | 31 guided + 3 independent invalid inputs, 4 boundary cases. |
| 46 | Data-transformation correctness | Bounded pass | Nine reports independently compared; six wrong reports rejected. |
| 47 | Streaming and memory behavior | Addressed | Bounded slurp and retained-state explanation; reducer challenge learner-executed only. |
| 48 | Pipeline failure handling | Bounded pass | Immediate PIPESTATUS; successful-looking output with upstream failure rejected. |
| 49 | Safe output publication | Bounded pass | New-name hard-link publication, collision and cleanup; not fsync/crash proof. |
| 50 | Idempotency and reproducibility | Bounded pass | Equivalent inputs and independent reruns compare equal; create-only collision policy. |
| 51 | Large-data processing | Outside this file | Lesson 38 owns large sorting and temporary-space measurements. |
| 52 | Data provenance accuracy | Addressed | Evidence versions, input/output sizes, status, hashes; full provenance project separate. |
| 53 | Data-integrity verification | Bounded pass | 47 distinct fixture/oracle checksums; semantic golden and status required. |
| 54 | ETL project accuracy | Outside this file | Project 01 owned separately; no ETL completion claim. |
| 55 | ML dataset profiling | Outside this file | Project 02 owned separately; no profiling completion claim. |
| 56 | AI inference log-analysis project | Addressed | Prepares Project 03 with event-level grouping and severity; project not completed. |
| 57 | Command and pipeline verification | Bounded pass | 11/11 syntax and exact output checks; yq and learner reducer challenge pending. |
| 58 | Platform compatibility | Conditional / pending | GNU/Linux reference only; other shells/platforms unverified. |
| 59 | Troubleshooting methodology | Addressed | Symptom/cause/correction table and safe recovery. |
| 60 | Evidence integrity | Bounded pass | Prewritten oracle, exact outputs, explicit statuses, no invented measurements. |
| 61 | Practical applicability | Addressed | Service telemetry, dataset intake and inference event analysis applications. |
| 62 | Practical safety and accessibility | Bounded pass | Private non-root synthetic workspace, bounded fixture sizes and timeout. |
| 63 | Data protection | Bounded pass | Immutable inputs, verified checksums, no overwrite. |
| 64 | Security and privacy | Bounded pass | Message excluded, synthetic-only, sanitized validator diagnostics; no generic privacy claim. |
| 65 | Redaction correctness | Outside this file | Lab 02 owns redaction; field allowlist is not full redaction. |
| 66 | Resource and cost awareness | Bounded pass | 64 KiB, 100 records, 5-second stage timeout; no full resource isolation or paid compute. |
| 67 | Laboratory coverage | Bounded pass | Guided sequence, independent task, reference and evidence template present; learner pending. |
| 68 | Practical project coverage | Outside this file | Three standalone projects remain later scheduled files. |
| 69 | Supporting document coverage | Outside this file | Nine supporting documents remain separately scheduled. |
| 70 | Prerequisite management | Addressed | Lessons 28–31 and 34 reused, upstream admission and remediation. |
| 71 | Scope management | Addressed | No Python programming, cloud, timestamp or distributed pipeline curriculum expansion. |
| 72 | Learning outcomes | Addressed | Observable outcomes tied to practical evidence. |
| 73 | Assessment coverage | Conditional / pending | 100-point rubric, 85 threshold and mandatory gates; learner performance not assessed. |
| 74 | Industry relevance | Addressed | AI event telemetry and structured data reliability; scope limitations explicit. |
| 75 | Structural consistency | Bounded pass | Exact target path and consistent lab organization; 25 old files verified unchanged. |
| 76 | Objective fulfillment | Conditional / pending | Bounded authoring objective met; unconditional freeze and learner mastery withheld. |

### Finalization decision

**Reviewed candidate, version 1.0. Unconditional freeze withheld.** The eleven bounded execution blocks and defined acceptance tests passed. Outstanding: exact unavailable upstream revision; exhaustive cross-platform and parser conformance; full multi-source corroboration; process resource isolation; concurrent mutation, adversarial filesystem races, abrupt termination and crash durability; optional native yq exercise; learner execution and mastery. The byte limit, schema, synthetic records, handwritten or independently generated goldens, verification helper, create-only publication policy, timeout and rubric are author-selected instructional decisions, not original roadmap requirements beyond its specified core. No module-wide freeze or production certification is asserted. The final version preserves all existing lesson files.

Next scheduled file (46/59), subject to outstanding freeze requirements: `Labs/07-compressed-log-streaming-and-volume-analysis.md`. Do not begin it until explicitly requested.
