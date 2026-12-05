# 33 — Log parsing: timestamps, levels and request identifiers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC09-Compressed-Streams-and-Log-Processing/`  
**Scheduled file:** 33/59 · Version 1.0 · 2026-12-05 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, placement and learning contract

A log is an event record emitted by software or its environment. Logs can describe a request arriving, an operation completing, an error occurring, a retry or a configuration change. A log line is evidence of a recorded event, not necessarily evidence of a completed user request, a correct model prediction or the root cause of an incident. This lesson teaches local, bounded inspection of synthetic logs, not enterprise observability deployment.

The original roadmap requires timestamp interpretation, severity mapping, correlation, JSONL parsing, schema checks, rejection accounting and privacy-preserving summaries. Its exact lesson demonstration is retained in §5. The module subtree (59 Markdown files, 12 child directories) matches the attached roadmap `03-Linux-Text-and-Data-Processing(2).md`, attached prompt `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` after removing ancestor indentation. The exact `Computer_Fundamentals(2).md` revision named in the original prompt is not available. This lesson applies the prompt's relevant requirements to one scheduled file; it does not regenerate the roadmap or claim prior learner mastery.

| Reuse | Required entry skill |
|---|---|
| Stage 0: encoding, filesystem and process foundations | Explain UTF-8, records, streams and exit codes |
| Stage 1 overview and Modules 01–02 | Quote shell values, use private workspaces, check permissions and hashes |
| File 04 and 06 | Distinguish substring matching from anchored field matching |
| File 17 | Calculate grouped counts and reconcile totals |
| Files 28–30 | Parse JSON types, use `select`, `group_by`, understand JSONL framing |
| File 32 | Explain why readable decompression output is not integrity proof |

If any entry skill is missing, revisit the indicated lesson, not a new curriculum. After this file, SC10 addresses general validation, streaming, pipeline failure, publication, large sorting and provenance. Lab 07 builds on compressed log processing; Project 03 integrates the log-analysis workflow. Later networking, performance, data engineering, DevOps, backend and AI engineering curricula extend this foundation. Do not implement distributed tracing, a SIEM, a log collector, a production observability stack or ML inference here.

### Learning outcomes and study method

By the end, independently (1) describe the grain and grammar of a log; (2) distinguish event, observation and processing times; (3) compare explicit offsets and UTC instants; (4) select severity and request IDs by exact field rather than arbitrary message text; (5) distinguish event counts from request counts and retry outcomes; (6) validate every record, including records outside the selected time window; (7) produce a minimal summary with explicit denominators, rejection counts and verified input preservation. Suggested time: 3–4 hours plus independent practice (author estimate, not measured).

Study in order: theory → predict small examples → execute commands → compare exact results/statuses → inject failures → complete mini-project → independent assessment. Read source references where indicated. All fixtures are synthetic. No real credentials, prompts, completions, IPs or customer logs are needed.

## 2. Log anatomy and processing model

```text
Application action -> event -> log writer -> encoded bytes -> local file
                          |                     |
                   event timestamp       framing / schema
                                                |
                         reader -> parse -> validate -> normalize time
                                                |
                   reject with reason <---------+----> valid records
                                                      |
                                   filter [start,end) -> group -> verify
                                                      |
                                      sanitized derived report (not raw logs)
```

An event is the semantic occurrence. A record is its serialized representation; one event can yield several records, and records can be repeated or lost. A physical line is separated by LF (possibly CRLF); a final unterminated record may still be valid. JSONL requires one JSON value per physical line; this lesson further restricts it to one object. Text logs are only parseable with a declared grammar. A plain message may contain words such as `ERROR` without being an error event. Multi-line stack traces need explicit framing and are outside the simple text grammar. Do not infer a universal log format from appearance.

| Field | Meaning | Example |
|---|---|---|
| event_time | Time assigned to occurrence | `2026-12-05T00:00:02Z` |
| observed_time | Time a collector observed it (if supplied) | event time plus ingestion delay |
| level | Producer's severity label | `ERROR` |
| request_id | Correlation key under stated scope | `req-002` |
| error_code | Bounded machine category, not message | `RATE_LIMIT` |
| latency_ms | Declared duration of this event's operation | `200` |
| message | Optional human description | `retry scheduled` |

A request ID is a correlation identifier, not intended as an authentication token; real identifiers may be sensitive or joinable. A trace ID identifies a distributed trace; span IDs identify operations within it. They need not equal a request ID. One request can cross services, generate multiple logs, have repeated attempts, and contain both error and success events. Correlation is not proof of causation. Define ID uniqueness, namespace (service/tenant where needed), retention and retry policy before counting. [S1, S2]

### Severity labels

| Example application label | Typical interpretation (contract-dependent) |
|---|---|
| DEBUG | Diagnostic detail |
| INFO | Routine event |
| WARN | Unexpected or degraded condition |
| ERROR | Recorded error |
| FATAL | Severe condition; semantics producer-specific |

Syslog RFC 5424 uses severity 0–7 (0 most severe, 7 debug; 3 error). OpenTelemetry has its own normalized severity ranges, not the syslog numbers. Do not compare arbitrary severity integers across schemas. This exercise allows INFO, WARN, ERROR only; all other labels are rejected rather than silently mapped. Real mappings must be documented and validated. [S1, S3]

## 3. Time semantics and worked calculations

Event time is assigned by the producer; observation/ingestion time is when an observer receives or records it; processing time is when the analysis runs. These may differ due to clock skew, buffering, retries or network delay. Ordering by file arrival is not necessarily event-time ordering. A negative observed-minus-event interval may indicate clock skew or inconsistent clocks, not negative network latency. A duration should be measured with an appropriate clock in the producing system; do not derive trustworthy latency from independent wall clocks alone.

RFC 3339 describes timestamps with explicit UTC relationship. For the examples below `Z` means UTC; `+05:30` is a numeric offset, not an IANA time-zone name. Subtract the offset to obtain UTC. Time-zone rules (including DST) may change; do not invent a zone from an offset. RFC 9557 extends timestamp representation and updates some offset semantics; this lab accepts a narrower profile. [S4, S5]

Example: `2026-12-05T10:00:00+05:30` is 04:30 UTC on December 5. `2026-12-05T05:00:00Z` is later by 30 minutes = 1,800 seconds. Sorting the raw timestamp text instead places `05:00` before `10:00`. For `2026-12-05T00:15:00+05:30`, subtracting the offset gives `2026-12-04T18:45:00Z` (previous day). Lexical sorting works for the chosen fixed-width UTC seconds profile in C locale; arbitrary offset strings, precision, leap seconds and inconsistent separators need normalization and a policy.

Window contract: `[start,end)` includes the start and excludes the end. Adjacent windows do not double-count a boundary event. Do not confuse a one-minute window with the current time; all fixtures have fixed synthetic timestamps. A report with no in-window events has count zero and undefined error proportion (JSON null), not 0% or a failed read. No leap seconds, fractional seconds or time-zone aliases are accepted in the mini-project; these restrictions are local policy, not the complete RFC grammar.

## 4. Safe laboratory admission and fixtures

Use an authorized native Linux/VM/WSL guest filesystem or private unprivileged container. No root, host data, remote servers, live logs, packages or cloud costs. Check tools: `command -v bash jq python3 date awk grep sort uniq sha256sum cmp mktemp ln timeout gzip zcat head wc find`; inspect local versions and `df -h .`. GNU utilities and Bash are assumed in executable examples; do not substitute BSD options blindly. Python is a supplied independent reference checker, not a programming prerequisite. If absent, study the manual examples and mark the project live gate pending; do not use naive parsing as fallback. Use private directory, synthetic files and a single writer. Budget: 64 KiB per project input, 4 KiB per physical record, at most 200 records, 1 MiB proposed scratch allowance (not an enforced filesystem quota), 10-second processing-command budget, 90 seconds for complete regression suite. These small chosen limits are not full process isolation; run on a constrained authorized lab, no untrusted compressed inputs, no network, no production workload. Never redirect to original input. All code blocks marked `bash` run sequentially in one fresh dedicated Bash session, not in your daily shell. Stop on unexpected error. Expected outputs are predictions until run; author evidence is separate in §12.

### Block 01 — setup and golden inputs

```bash
set -euo pipefail
[ "$(id -u)" -ne 0 ] || { printf 'non-root required\n' >&2; exit 1; }
umask 077
export LC_ALL=C TZ=UTC
lab=$(mktemp -d ./log33.XXXXXX)
cd -- "$lab"
mkdir input output scripts expected
cat > input/events.jsonl <<'EOF'
{"id":"r1","level":"INFO"}
{"id":"r2","level":"ERROR"}
{"id":"r3","level":"ERROR"}
EOF
cat > input/plain.log <<'EOF'
2026-12-05T00:00:00Z INFO req-001 no ERROR occurred
2026-12-05T00:00:02Z ERROR req-002 rate limit
2026-12-05T00:00:03Z WARN req-002 retry scheduled
2026-12-05T00:00:04Z INFO req-002 retry completed
EOF
cat > input/service.jsonl <<'EOF'
{"event_time":"2026-12-05T00:00:00Z","request_id":"req-001","level":"INFO","error_code":null,"latency_ms":100,"message":"normal"}
{"event_time":"2026-12-05T00:00:02Z","request_id":"req-002","level":"ERROR","error_code":"RATE_LIMIT","latency_ms":200}
{"event_time":"2026-12-05T00:00:03Z","request_id":"req-002","level":"WARN","error_code":null,"latency_ms":0}
{"event_time":"2026-12-05T00:00:04Z","request_id":"req-002","level":"INFO","error_code":null,"latency_ms":120}
{"event_time":"2026-12-05T00:00:05Z","request_id":"req-003","level":"ERROR","error_code":"TIMEOUT","latency_ms":300}
{"event_time":"2026-12-05T00:00:06Z","request_id":"req-003","level":"ERROR","error_code":"TIMEOUT","latency_ms":310}
{"event_time":"2026-12-05T00:01:00Z","request_id":"req-004","level":"ERROR","error_code":"TIMEOUT","latency_ms":999}
EOF
cat > expected/report.json <<'EOF'
{"start":"2026-12-05T00:00:00Z","end":"2026-12-05T00:01:00Z","input_records":7,"accepted":7,"rejected":0,"outside_window":1,"events":6,"error_events":3,"unique_requests":3,"requests_with_error":2,"error_event_fraction":0.5,"levels":{"ERROR":3,"INFO":2,"WARN":1},"error_codes":{"RATE_LIMIT":1,"TIMEOUT":2}}
EOF
sha256sum input/* > output/baseline.sha256
printf 'fixture setup complete\n'
```

Expected stdout: `fixture setup complete`. Input records are intentionally in event-time order only for ease of reasoning; the project must also work for reordered inputs.

## 5. Guided practice: from text search to field-aware parsing

### Block 02 — roadmap demonstration

```bash
jq -c 'select(.level=="ERROR") | {id,level}' input/events.jsonl
```

Expected stdout:

```text
{"id":"r2","level":"ERROR"}
{"id":"r3","level":"ERROR"}
```

`jq -c` emits compact JSON. `select` emits matching inputs; object construction limits the returned fields. This is a small known-valid fixture, not a validation workflow. Missing fields, duplicate keys and invalid UTF-8 can produce surprising results (Files 28–30). An ordinary jq parser accepts multiple whitespace-separated values, so it is not enough to establish JSONL framing. [S6–S8]

### Block 03 — why searching for words is not parsing fields

```bash
printf 'substring matches: '
grep -c -F 'ERROR' input/plain.log
printf 'severity matches: '
awk '$2=="ERROR" {n++} END{print n+0}' input/plain.log
awk '$3=="req-002" {print $1,$2,$3}' input/plain.log
```

Expected stdout:

```text
substring matches: 2
severity matches: 1
2026-12-05T00:00:02Z ERROR req-002
2026-12-05T00:00:03Z WARN req-002
2026-12-05T00:00:04Z INFO req-002
```

Our teaching text grammar is `timestamp SPACE level SPACE request_id SPACE message`, where first three fields contain no whitespace. AWK's default field separation also accepts runs of whitespace, so it does not enforce that exact grammar. Use it only on the known fixture; for actual admission enforce the grammar and calendar, or use the structured log contract. Never use `$0` or full messages for shared reports without a privacy policy. Exact field matching avoids `req-002` also matching `req-0029`. A grep exit 1 is no match; exit 2 is error in GNU grep. Treat these explicitly, not with blanket `|| true`.

### Block 04 — normalize timestamps and diagnose jq's date behavior

```bash
for t in '2026-12-05T10:00:00+05:30' '2026-12-05T05:00:00Z' '2026-12-05T00:15:00+05:30'; do
    date -u -d "$t" '+%FT%TZ'
done
jq -nr '"2026-02-30T00:00:00Z" | fromdateiso8601 | todateiso8601'
if jq -n '"2026-12-05T10:00:00+05:30" | fromdateiso8601' > output/offset-probe.txt 2> output/offset-probe.err; then
    printf 'offset accepted\n'
else
    printf 'offset rejected\n'
fi
```

Expected on the reference build:

```text
2026-12-05T04:30:00Z
2026-12-05T05:00:00Z
2026-12-04T18:45:00Z
2026-03-02T00:00:00Z
offset rejected
```

GNU `date -d` accepts many input forms; use it for conversion of already validated timestamps, not as the sole strict validator. The jq probe demonstrates normalization of an invalid calendar date on this version, and rejection of a numeric offset by the tested builtin. Neither observation is a promise on other builds. For strict UTC seconds in the project, validate exact grammar and actual calendar independently. [S4, S6, S9]

### Block 05 — count events versus requests

```bash
jq -s -c --arg start '2026-12-05T00:00:00Z' --arg end '2026-12-05T00:01:00Z' '
  map(select(.event_time >= $start and .event_time < $end)) |
  {events:length, error_events:map(select(.level=="ERROR"))|length,
   unique_requests:map(.request_id)|unique|length,
   requests_with_error:map(select(.level=="ERROR")|.request_id)|unique|length}
' input/service.jsonl
```

Expected: `{"events":6,"error_events":3,"unique_requests":3,"requests_with_error":2}`.

All seven events exist in the input, six are inside the window, one exactly at the end is excluded. Counts: INFO 2, WARN 1, ERROR 3; 2+1+3=6. Error categories: RATE_LIMIT 1 + TIMEOUT 2 = 3. Event error fraction 3/6=0.5 (50%). Distinct requests: req-001, req-002, req-003. Two have an ERROR event, 2/3≈66.67%. This second percentage means observed requests with at least one error, not final failure rate: req-002 also has an INFO completion. Duplicate or retry event semantics are not deduced from a request ID. The log's completeness and outcomes are unknown. Do not label either fraction as SLA or model accuracy. `-s` reads all parsed values into an array; bounded fixture only. [S6]

## 6. Mini-project — validated local log summary

### 6.1 Requirements and contract

Build a local report for one synthetic service and one fixed half-open UTC window. Every input object must satisfy the contract, even outside the window. Stop on any rejected input; report a sanitized line-number/reason ledger to stderr and publish no summary. On success report `accepted` = total valid input records, `rejected` = 0, `outside_window` + `events` = accepted. On fatal framing/encoding/resource errors do not invent counts. The project is deliberately strict: exactly the required fields plus optional `message`; allowed IDs `req-` plus three ASCII digits; event_time calendar-validated UTC seconds, year 0001–9999 (no leap seconds); INFO/WARN require null error_code; ERROR requires RATE_LIMIT or TIMEOUT; latency_ms integer 0–60000, not boolean; optional message string up to 256 characters and no surrogate code points. Nonempty dataset, UTF-8 without BOM, no blank lines, LF or CRLF, final LF optional. No duplicate object names, nonstandard JSON constants, floating numeric latency or additional arbitrary keys. The JSON language itself permits other shapes and numbers; this is a local semantic contract. Accept repeated request IDs; no event-level deduplication without a documented event ID. Validate full input before filtering. [S7, S8, S10]

```text
bounded source -> reference parse/validate -> normalized safe JSONL (no message)
                    | failure -> line/reason -> no publication
safe JSONL -> jq window + group -> staged report -> independent reference report
                                                        |
                                          compare exact semantic object
                                                        |
                                         no-clobber local publication
```

We use a supplied Python checker for strict parsing and an independent aggregation implementation. It is a small bounded reference, not a new programming course or universal validator. It intentionally excludes raw messages from normalized records and reports; raw bytes and decoded messages can exist transiently in the bounded parser memory. The project accepts only a private regular file under `input/` (fixed learner paths); do not pass attacker-controlled paths, device files, symlinks or concurrent writers. Create stage in `output/`; hard-link creation publishes a completed regular file without replacing a pre-existing destination on this GNU/Linux filesystem. This is not a durable transaction or portable promise; advanced rename is File 37.

### Block 06 — supplied reference validator and oracle

```bash
cat > scripts/check.py <<'PY'
import collections, datetime as dt, json, pathlib, re, sys
MAX_BYTES, MAX_LINE, MAX_ROWS = 65536, 4096, 200
KEYS = {'event_time','request_id','level','error_code','latency_ms'}
LEVELS = {'INFO','WARN','ERROR'}
CODES = {'RATE_LIMIT','TIMEOUT'}

def fail(reason):
    raise ValueError(reason)

def pairs(items):
    result = {}
    for k,v in items:
        if k in result: fail('duplicate_key')
        result[k] = v
    return result

def constant(_):
    fail('nonstandard_constant')

def stamp(s):
    if type(s) is not str or not re.fullmatch(r'[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z', s):
        fail('timestamp_format')
    try:
        dt.datetime.strptime(s, '%Y-%m-%dT%H:%M:%SZ')
    except ValueError:
        fail('timestamp_calendar')
    return s

def validate(row):
    if type(row) is not dict or not KEYS <= row.keys() or not row.keys() <= KEYS | {'message'}:
        fail('schema_keys')
    stamp(row['event_time'])
    if type(row['request_id']) is not str or not re.fullmatch(r'req-[0-9]{3}', row['request_id']):
        fail('request_id')
    level, code = row['level'], row['error_code']
    if type(level) is not str or level not in LEVELS: fail('level')
    if level == 'ERROR':
        if type(code) is not str or code not in CODES: fail('error_code')
    elif code is not None: fail('unexpected_error_code')
    ms = row['latency_ms']
    if type(ms) is not int or not 0 <= ms <= 60000: fail('latency_ms')
    if 'message' in row:
        m = row['message']
        if type(m) is not str or len(m)>256 or any(0xd800<=ord(c)<=0xdfff for c in m):
            fail('message')
    return {k: row[k] for k in sorted(KEYS)}

def load(path):
    p = pathlib.Path(path)
    if not p.is_file() or p.is_symlink(): fail('regular_file_required')
    with p.open('rb') as f: data = f.read(MAX_BYTES+1)
    if not data or len(data)>MAX_BYTES: fail('file_size')
    if data.startswith(b'\xef\xbb\xbf'): fail('bom')
    lines = data.split(b'\n')
    if lines[-1] == b'': lines.pop()
    if len(lines)>MAX_ROWS: fail('row_limit')
    rows, rejected = [], 0
    for n, raw in enumerate(lines,1):
        try:
            if len(raw)>MAX_LINE: fail('line_limit')
            text = raw.decode('utf-8','strict')
            if not text.strip(' \t\r'): fail('blank_record')
            row = json.loads(text, object_pairs_hook=pairs, parse_constant=constant)
            rows.append(validate(row))
        except (ValueError, RecursionError) as exc:
            rejected += 1
            # Never include input text or parser exception text in diagnostics.
            allowed = {'duplicate_key','nonstandard_constant','timestamp_format',
                       'timestamp_calendar','schema_keys','request_id','level',
                       'error_code','unexpected_error_code','latency_ms','message',
                       'line_limit','blank_record'}
            reason = str(exc) if type(exc) is ValueError and str(exc) in allowed else 'invalid_json_or_encoding'
            print(f'line={n} reason={reason}', file=sys.stderr)
    if rejected:
        print(f'accepted={len(rows)} rejected={rejected}', file=sys.stderr)
        fail('rejected_records')
    return rows

def summary(rows, start, end):
    stamp(start); stamp(end)
    if start>=end: fail('window_order')
    selected = [r for r in rows if start <= r['event_time'] < end]
    errors = [r for r in selected if r['level']=='ERROR']
    return dict(start=start,end=end,input_records=len(rows),accepted=len(rows),rejected=0,
        outside_window=len(rows)-len(selected),events=len(selected),error_events=len(errors),
        unique_requests=len({r['request_id'] for r in selected}),
        requests_with_error=len({r['request_id'] for r in errors}),
        error_event_fraction=len(errors)/len(selected) if selected else None,
        levels=dict(collections.Counter(r['level'] for r in selected)),
        error_codes=dict(collections.Counter(r['error_code'] for r in errors)))

def main():
    mode, path, *args = sys.argv[1:]
    rows = load(path)
    if mode == 'normalize' and not args:
        for r in rows: print(json.dumps(r, separators=(',',':'), allow_nan=False))
    elif mode == 'oracle' and len(args)==2:
        print(json.dumps(summary(rows,*args), allow_nan=False))
    else: fail('usage')

try: main()
except (ValueError, OSError, RecursionError) as exc:
    safe = {'regular_file_required','file_size','bom','row_limit','rejected_records',
            'timestamp_format','timestamp_calendar','window_order','usage'}
    print(str(exc) if type(exc) is ValueError and str(exc) in safe else 'input_failure', file=sys.stderr)
    sys.exit(2)
PY
python3 scripts/check.py normalize input/service.jsonl > output/normalized-preview.jsonl
wc -l < output/normalized-preview.jsonl
```

Expected `7`. Split on actual LF bytes, decode strict UTF-8, parse each record, reject duplicate names, validate calendar and types, project approved fields. CRLF works as surrounding JSON whitespace. The helper holds bounded data in memory; it is not a general conformance validator. Fixed-width regex plus calendar validation prevents loose matching. [S8, S10, S11]

### Block 07 — jq aggregation and no-clobber publication

```bash
cat > scripts/report.jq <<'JQ'
def counts(f): group_by(f) | map({key:(.[0]|f),value:length}) | from_entries;
length as $total |
map(select(.event_time >= $start and .event_time < $end)) as $window |
($window | map(select(.level=="ERROR"))) as $errors |
{start:$start,end:$end,input_records:$total,accepted:$total,rejected:0,
 outside_window:($total-($window|length)),events:($window|length),
 error_events:($errors|length),unique_requests:($window|map(.request_id)|unique|length),
 requests_with_error:($errors|map(.request_id)|unique|length),
 error_event_fraction:(if ($window|length)==0 then null else ($errors|length)/($window|length) end),
 levels:($window|counts(.level)),error_codes:($errors|counts(.error_code))}
JQ
cat > scripts/report.sh <<'SH'
#!/bin/bash
set -euo pipefail
[ "$(id -u)" -ne 0 ] || exit 1
[ "$#" -eq 4 ] || exit 1
src=$1; dest=$2; start=$3; end=$4
[[ $src =~ ^input/[A-Za-z0-9._-]+\.jsonl$ && $dest =~ ^output/[A-Za-z0-9._-]+\.json$ ]] || exit 1
[[ ! -e $dest && ! -L $dest ]] || { printf 'destination exists\n' >&2; exit 1; }
tmp=$(mktemp -d output/.stage.XXXXXX)
trap 'rm -f -- "$tmp/normalized" "$tmp/report" "$tmp/oracle" "$tmp/a" "$tmp/b"; rmdir -- "$tmp"' EXIT
timeout 10s python3 scripts/check.py normalize "$src" > "$tmp/normalized"
timeout 10s python3 scripts/check.py oracle "$src" "$start" "$end" > "$tmp/oracle"
timeout 10s jq -s -e --arg start "$start" --arg end "$end" -f scripts/report.jq "$tmp/normalized" > "$tmp/report"
jq -cS . "$tmp/report" > "$tmp/a"
jq -cS . "$tmp/oracle" > "$tmp/b"
cmp -s "$tmp/a" "$tmp/b" || { printf 'report mismatch\n' >&2; exit 1; }
ln -T -- "$tmp/report" "$dest"
SH
start='2026-12-05T00:00:00Z'; end='2026-12-05T00:01:00Z'
bash scripts/report.sh input/service.jsonl output/report.json "$start" "$end"
jq -cS . output/report.json > output/actual.sorted
jq -cS . expected/report.json > output/golden.sorted
cmp -s output/actual.sorted output/golden.sorted
jq -c '{events,error_events,unique_requests,requests_with_error,rejected}' output/report.json
```

Expected: `{"events":6,"error_events":3,"unique_requests":3,"requests_with_error":2,"rejected":0}`. The manual golden object, independent Python counting logic and jq grouping agree. The implementations share strict admission; this is not independent exhaustive parser verification. `jq -S` sorts keys but is not a universal canonicalizer. The bounded integer-count fraction uses ordinary floating division. Repeated reads assume immutable private input. No target overwrite, no crash durability or multi-file transaction claim. The trap removes only known owned temporary files; SIGKILL can leave residue. [S6, S10, S12]

### Block 08 — negative fixtures and rejection checks

```bash
python3 - <<'PY'
import json, pathlib
p=pathlib.Path('input'); raw=(p/'service.jsonl').read_bytes(); row=json.loads(raw.splitlines()[0])
def write(name, payload): (p/(name+'.jsonl')).write_bytes(payload)
def changed(name, **kw):
    write(name, json.dumps(row|kw).encode()+b'\n')
changed('bad-calendar',event_time='2026-02-30T00:00:00Z')
changed('bad-offset',event_time='2026-12-05T00:00:00+00:00')
changed('bad-id',request_id='req-001\nERROR')
changed('bad-level',level='FATAL')
changed('bad-code',level='ERROR',error_code=None)
changed('bad-info-code',error_code='TIMEOUT')
changed('bad-latency',latency_ms=True)
changed('bad-float',latency_ms=1.0)
changed('bad-range',latency_ms=60001)
changed('bad-key',secret='SYNTHETIC_ONLY')
changed('bad-message',message='\ud800')
write('bad-missing',json.dumps({k:v for k,v in row.items() if k!='level'}).encode()+b'\n')
write('bad-blank',raw+b'\n')
write('bad-late',raw+b'{broken\n')
write('bad-two',raw.splitlines()[0]+b' '+raw.splitlines()[0]+b'\n')
write('bad-duplicate',raw.splitlines()[0][:-1]+b',"level":"ERROR"}\n')
write('bad-utf8',raw.splitlines()[0].replace(b'normal',b'\xff')+b'\n')
write('bad-bom',b'\xef\xbb\xbf'+raw)
write('bad-empty',b'')
write('bad-outside',raw+json.dumps(row|{'event_time':'2026-12-05T00:02:00Z','latency_ms':-1}).encode()+b'\n')
write('bad-constant',raw.splitlines()[0].replace(b'100',b'NaN')+b'\n')
write('bad-large',b'x'*65537)
write('bad-longline',b' '*4097+b'\n')
write('bad-rowlimit',(raw.splitlines()[0]+b'\n')*201)
write('valid-crlf',raw.replace(b'\n',b'\r\n'))
write('valid-no-final-lf',raw.rstrip(b'\n'))
write('valid-reordered',b'\n'.join(reversed(raw.splitlines()))+b'\n')
PY
sha256sum input/* > output/inputs.sha256
n=0
for f in input/bad-*.jsonl; do
    name=${f##*/}; name=${name%.jsonl}
    if bash scripts/report.sh "$f" "output/$name.json" "$start" "$end" > "output/$name.stdout" 2> "output/$name.stderr"; then
        printf 'unexpected success: %s\n' "$name" >&2; exit 1
    fi
    [[ ! -e "output/$name.json" && ! -L "output/$name.json" ]]
    [[ -s "output/$name.stderr" ]]
    n=$((n+1))
done
printf 'rejected=%s\n' "$n"
```

Expected: `rejected=24`. Each failure must have diagnostic evidence, no output report and no input change. `cat output/bad-outside.stderr` should show line 8, `latency_ms`, accepted=7 rejected=1, and rejected_records. Filtering first would conceal this error. Rejecting unknown fields is not universal redaction. No raw rejected records are published.

### Block 09 — variants, empty window, collisions and input integrity

```bash
for name in valid-crlf valid-no-final-lf valid-reordered; do
    bash scripts/report.sh "input/$name.jsonl" "output/$name.json" "$start" "$end"
    jq -cS . "output/$name.json" > output/variant.sorted
    cmp -s output/variant.sorted output/golden.sorted
done
bash scripts/report.sh input/service.jsonl output/empty-window.json '2026-12-06T00:00:00Z' '2026-12-06T00:01:00Z'
jq -e '.events==0 and .error_events==0 and .unique_requests==0 and .outside_window==7 and .error_event_fraction==null' output/empty-window.json >/dev/null
if bash scripts/report.sh input/service.jsonl output/reversed-window.json "$end" "$start" 2> output/reversed-window.err; then exit 1; fi
[[ ! -e output/reversed-window.json ]]
if bash scripts/report.sh input/service.jsonl output/report.json "$start" "$end" 2> output/collision.err; then exit 1; fi
jq -cS . output/report.json > output/after-collision.sorted
cmp -s output/after-collision.sorted output/golden.sorted
sha256sum -c --quiet output/baseline.sha256
sha256sum -c --quiet output/inputs.sha256
staged=$(find output -maxdepth 1 -type d -name '.stage.*' -print)
[[ -z $staged ]]
printf 'variants, empty window, window rejection, collision, hashes and cleanup: OK\n'
```

Expected: `variants, empty window, window rejection, collision, hashes and cleanup: OK`. The inventory assignment is checked by `set -e`; do not treat a failed inventory as an empty result. Keep synthetic evidence; clean only the identified workspace following upstream policy after leaving it. Never recursively delete an arbitrary path.

### Block 10 — compressed-stream handoff

```bash
gzip -c -- input/service.jsonl > output/service.jsonl.gz
zcat -- output/service.jsonl.gz > output/recovered.jsonl
cmp -s input/service.jsonl output/recovered.jsonl
size=$(wc -c < output/service.jsonl.gz)
head -c "$((size-4))" output/service.jsonl.gz > output/truncated.gz
if (set -o pipefail; zcat -- output/truncated.gz | wc -l) > output/truncated.count 2> output/truncated.err; then
    printf 'unexpected successful full decode\n' >&2; exit 1
fi
printf 'late decode failure detected; do not publish\n'
```

Expected: `late decode failure detected; do not publish`. File 32 owns compressed-stream integrity and budgets. This locally generated tiny fixture is not permission to decompress unknown files. A count may be produced despite decoder failure. [S13]

## 7. Engineering trade-offs and troubleshooting

`group_by` retains an array and produces sorted groups. `unique` removes duplicate IDs, not entire events. For a comparison-sort model, time is typically O(n log n) and retained elements O(n); implementation details vary. Incremental counting from File 30 can reduce state to O(k) category keys, but exact unique request counts still retain O(u) distinct IDs or external state. At an illustrative 128 bytes per ID, 10,000 IDs need 1,280,000 bytes ≈1.22 MiB before overhead (not a measured allocation). A 64 KiB input limit is not a memory limit; parsed objects and sorting add overhead. Prefer correct parsing over superficially faster text grep. No unbounded slurp or large-scale benchmark here.

| Symptom | Diagnose | Corrective action |
|---|---|---|
| More errors than expected | Severity field vs message text | Exact typed selector after validation |
| Wrong time order | Offsets, precision, producer clocks | Normalize to agreed UTC profile |
| Impossible date apparently parsed | Calendar oracle | Strict grammar + calendar check |
| No output with status zero | Empty selection vs empty input | Check accepted and window counts |
| Request count differs from logs | Repeated IDs, retries, namespace | Declare grain; do not deduplicate blindly |
| Malformed line after valid data | Stage statuses and stderr | Reject run; retain sanitized reason |
| Unknown severity | Schema revision | Stop and reconcile mapping |
| CRLF or no final LF | Bytes and framing | Parse by format, not global CR deletion |
| Destination conflict | Path and permissions | Fresh owned destination; no sudo |
| Oversized input | Bytes, row length/cardinality | Reject or use authorized bounded workflow |
| Tool missing or options differ | Version and manual | Compatible lab; mark pending |

## 8. Safety, privacy and real-world engineering use

Logs may contain credentials, personal data, access tokens, raw model inputs, completions or confidential paths. Never use them in this lab. Use allowlisted fields and restricted access; hashing is not anonymization. Avoid raw `jq -r` of untrusted messages at a terminal (control sequences can alter display). Treat log data as data, not instructions or shell code. Injected newlines can imitate separate plain-text events; producer-side structured encoding and sanitization help, but parsing alone cannot prove authenticity. For real forensic evidence use authorized original retention and chain-of-custody processes. [S2, S14]

| Discipline | Application |
|---|---|
| Backend/software | Examine retries and errors across request logs |
| Data engineering | Validate framing, schema and window grain before ETL |
| DevOps/SRE/platform | Summarize operational events and preserve diagnostics |
| ML/MLOps | Distinguish job failures from prediction-quality metrics |
| Generative AI/infrastructure | Count timeouts and rate limits without revealing prompts |
| Distributed systems/cloud | Interpret clock skew and correlation; advanced tracing later |

Three ERROR events are not proof of three failed customers, a model defect or an SLA breach. Root-cause claims require corroboration outside this module.

## 9. Independent exercises and acceptance

Create a fresh private fixture with 8 events, 4 request IDs, a retry, one ERROR at the end boundary and one WARN at the start. Calculate the expected counts by hand. Shuffle arrival order; introduce an invalid out-of-window record and prove refusal. Add the word ERROR to a normal message and compare text vs field search. Add missing severity and a request ID containing a line break; prove sanitized rejection. Verify zero-event window and destination collision. Keep command/version/locale, window, schema, byte and LF counts, logical count, accepted/rejected (unknown on fatal framing/resource errors), manual golden report, statuses, hashes and limitations. Reuse evidence in Lab 07 and Project 03; this does not complete those files.

Acceptance: all records validated before filtering; exact half-open boundaries; event/request distinction; reconciled counts and categories; correct null denominator; no raw messages; input hashes unchanged; failure prevents publication; prior result unchanged on collision; independent oracle agrees; private authorized workspace. Safety or correctness failure vetoes mastery.

## 10. Knowledge assessment and answer key

Answer before running commands.

1. Distinguish event, observation and processing time. Why might they disagree?
2. Convert `2026-12-05T00:15:00+05:30` to UTC.
3. Why does raw lexical sorting fail on mixed offsets?
4. What does `grep -c ERROR` count in the plain fixture?
5. Is one ERROR record one failed request? Explain request vs event identity.
6. Calculate the two in-window error proportions.
7. Why does `jq .` not enforce JSONL framing?
8. Why validate records outside the window?
9. Distinguish zero events from failed input.
10. What does a checksum establish, and what does it not?
11. Why is the tested `fromdateiso8601` insufficient as strict calendar validator?
12. Why can readable decompressed output still be invalid for publication?

Answer cues: 1 producer/observer/processor clocks; skew and buffering; 2 Dec 4 18:45Z; 3 offset changes instant; 4 two matching lines, one true severity match; 5 correlation not event identity or outcome; 6 3/6=50%, 2/3≈66.67% (not final failures); 7 whitespace-separated values permitted; 8 invalid records would be hidden; 9 null fraction on zero count, reject malformed input; 10 byte equality against trusted reference, not authenticity or semantics; 11 normalization of February 30; 12 late decoder errors.

Suggested score: theory 25, guided interpretation 20, unseen fixture 35, safety/evidence 20. Target ≥80/100 plus all veto gates. Local proposed rubric does not amend module assessment. Learner mastery pending until independently demonstrated. Explain the result without AI assistance.

## 11. Source register

Consulted 2026-12-05; primary documentation links and local execution provide targeted verification, not exhaustive conformance. The lesson's examples and contracts are original synthetic teaching material.

| ID | Source and scope |
|---|---|
| S1 | [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) — event and observed timestamps, severity, correlation |
| S2 | [OpenTelemetry Traces Data Model](https://opentelemetry.io/docs/specs/otel/trace/data-model/) — trace/span relationships |
| S3 | [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424) and [IANA syslog registry](https://www.iana.org/assignments/syslog-parameters) — severity |
| S4 | [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339) — offsets, ordering and timestamp syntax |
| S5 | [RFC 9557](https://www.rfc-editor.org/rfc/rfc9557.html) — timestamp extensions |
| S6 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) — filters, slurp, grouping, dates |
| S7 | [JSON Lines](https://jsonlines.org/) — framing, encoding, CRLF and final LF |
| S8 | [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) — JSON grammar and interoperability |
| S9 | GNU date input formats — direct GNU manual retrieval failed; [date(1)](https://man7.org/linux/man-pages/man1/date.1.html), bounded local tests and RFC 3339 substantiate examples |
| S10 | [Python json](https://docs.python.org/3.13/library/json.html) — parser hooks and limits; installed version tested separately |
| S11 | [Python datetime](https://docs.python.org/3.13/library/datetime.html) — date/time parsing; installed version tested separately |
| S12 | [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html), [cmp(1)](https://man7.org/linux/man-pages/man1/cmp.1.html), [bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html) — no-clobber link, comparisons, shell status; local execution |
| S13 | gzip and Bash pipeline behavior — File 32 source register and fresh local tests; direct gzip(1) retrieval failed, see S12 for shell semantics |
| S14 | [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — privacy and log injection |

## 12. Authoring evidence and correction/re-review

**Reference runtime:** Debian GNU/Linux 13; Bash 5.2.37; GNU Coreutils 9.7; jq 1.7; gzip 1.13; CPython 3.13.5. The authoring harness extracted the ten Bash blocks from this Markdown, ran `bash -n` on each, then ran them sequentially under `nobody` in a fresh private temporary directory with C locale, UTC, restricted PATH and 90-second overall timeout. No installations, network or user environment changes during execution. Controlled execution only; not the learner's machine.

| Block | Observed result |
|---|---|
| 01 | Setup complete, initial three fixture hashes captured |
| 02 | Exact roadmap output: r2 and r3 ERROR |
| 03 | 2 substring matches, 1 severity match; 3 exact req-002 records |
| 04 | UTC 04:30, 05:00, previous day 18:45; invalid February 30 normalized to March 2; numeric offset rejected by jq probe |
| 05 | 6 events, 3 errors, 3 requests, 2 requests with errors |
| 06 | 7 normalized records |
| 07 | Exact manual golden report matched; rejected=0 |
| 08 | 24/24 rejected inputs; sanitized diagnostics; no publication |
| 09 | Three equivalent report variants, empty window, reversed-window rejection, collision, input hashes and cleanup |
| 10 | Exact recovery from valid gzip; truncated decoder failed with seven counted lines |

**Totals:** 10/10 Bash syntax checks, 10/10 executable blocks with exact expected stdout and no unexpected outer stderr, 24/24 rejection cases, 30/30 input fixture checksum comparisons (including initial baseline recheck), 5/5 independent semantic golden comparisons (baseline, three variants, empty window). The external harness verified the out-of-window rejection ledger, absence of the synthetic secret in the diagnostic, seven lines despite truncated decoder failure, and SHA-256 equality of the 13 previously generated files. Negative-case stderr is saved in the synthetic workspace, not considered unexpected outer stderr.

Calculations: 30×60=1800 seconds; +05:30 offset subtracts 5h30m; 7=6+1, 6=2+1+3, 3=1+2, 3/6=0.5, 2/3≈0.6667, 1,280,000/1,048,576≈1.2207 MiB. No measured performance asserted.

**Correction and re-review:** The initial draft described raw messages as not retained; clarified that the checker holds them transiently in memory, never in derived output. Captured baseline hashes before first processing and rechecked in final block. The initial artifact-writing attempt was interrupted by a heredoc delimiter collision; reconstructed the draft, extracted and executed the actual final blocks. The jq timestamp anomaly is an observed behavior, not assumed standard. Final tests rerun after these corrections. No full RFC conformance suite, independent external reviewer, native Windows/macOS/WSL portability, cross-filesystem linking, concurrent mutation, crash durability, production log access, or learner execution performed.


## 13. Mandatory prompt review and freeze status

All 76 original roadmap review criteria are mapped below at lesson scope. “Bounded pass” is limited to cited tests; “Addressed” means instructional coverage, not full independent validation; “Reused/Deferred” identifies other curriculum owners rather than claiming those topics were recreated. “Conditional” is an outstanding obligation.

| # | Original review criterion | Status | Basis |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | File-specific adaptation; upstream exact revision and exhaustive verification outstanding |
| 2 | Curriculum alignment | Conditional | Tree match and dependencies §§1, 9; upstream bodies not fully available |
| 3 | Project tree coverage | Structural pass | 71 matching subtree entries; 59 Markdown files; only File 33 authored |
| 4 | Topic completeness | Addressed | Timestamp, severity, ID, framing, security, exercises §§2–10 |
| 5 | Technical accuracy | Bounded pass | Source review plus exact command and reference tests §12 |
| 6 | Source verification | Conditional | Targeted authoritative references; two direct pages unavailable; not exhaustive |
| 7 | Learning sequence | Addressed | Theory to guided and independent practice §§1–10 |
| 8 | Beginner accessibility | Addressed | Simple fixtures first; supplied helper avoids programming prerequisite |
| 9 | Technical depth | Addressed | Offsets, grain, grouping and resource trade-offs §§3, 7 |
| 10 | Text and binary data accuracy | Addressed | LF vs logical record §2 |
| 11 | Character encoding accuracy | Bounded pass | UTF-8 rejection, BOM, surrogate tests §6 |
| 12 | Data-volume calculation accuracy | Bounded pass | Counts, durations, fractions and memory estimate §12 |
| 13 | Large-file inspection | Reused | File 03/32 own previews and integrity; no large workload |
| 14 | Grep accuracy | Bounded pass | grep field-vs-message contrast §5 |
| 15 | Regular expression accuracy | Bounded pass | Anchored ID/date grammar §6 |
| 16 | Shell quoting accuracy | Bounded pass | Quoted args and Bash syntax checks |
| 17 | Ripgrep accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 18 | Field-extraction accuracy | Bounded pass | AWK extraction and jq allowlist |
| 19 | Dataset combination accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 20 | Sorting accuracy | Addressed | Uniform UTC lexical ordering vs offset ordering §3 |
| 21 | Locale-dependent behavior | Addressed | C locale and UTC pinned; other locales untested |
| 22 | Deduplication accuracy | Bounded pass | Distinct IDs versus repeated events §5–6 |
| 23 | Character transformation | Deferred | Outside File 33; original module owner retained; no new claim |
| 24 | Sed accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 25 | Safe file editing | Bounded pass | Private staged output; no original modification |
| 26 | AWK processing accuracy | Bounded pass | Known simple plain-text fixture §5 |
| 27 | AWK transformation accuracy | Bounded pass | Exact selected fields §5 |
| 28 | Aggregation accuracy | Bounded pass | Five golden report comparisons §12 |
| 29 | Bulk-processing accuracy | Addressed | Bounded regression on fixed private glob only |
| 30 | Filename-handling safety | Addressed | Restricted paths, quotes; no untrusted traversal |
| 31 | Stream splitting and formatting | Reused | File 20–21 own splitting and formatting |
| 32 | Binary inspection accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 33 | Encoding-conversion accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 34 | Base64 accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 35 | Line-ending normalization | Bounded pass | CRLF and no-final-LF variants §6 |
| 36 | CSV and TSV accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 37 | Structured CSV parsing | Deferred | Outside File 33; original module owner retained; no new claim |
| 38 | JSON format accuracy | Bounded pass | Restricted JSON grammar and types, rejection matrix |
| 39 | Jq processing accuracy | Bounded pass | jq selector/grouping/date probe and report execution |
| 40 | JSONL processing accuracy | Bounded pass | One object per LF-framed record, invalid cases rejected |
| 41 | YAML processing accuracy | Deferred | Outside File 33; original module owner retained; no new claim |
| 42 | Yq implementation compatibility | Deferred | Outside File 33; original module owner retained; no new claim |
| 43 | Compressed-stream processing | Bounded pass | Known gzip copy and late failure §6 |
| 44 | Log-processing accuracy | Bounded pass | Time window, severity, request counts and diagnostics |
| 45 | Data-validation accuracy | Bounded pass | 24 negative cases; full admission before selection |
| 46 | Data-transformation correctness | Bounded pass | Projection, oracle and golden comparisons |
| 47 | Streaming and memory behavior | Addressed | Bounded slurp and state estimates; no performance claims |
| 48 | Pipeline failure handling | Bounded pass | Late decoder failure; report failure propagation |
| 49 | Safe output publication | Bounded pass | Private hard-link no-clobber and collision; no durability claim |
| 50 | Idempotency and reproducibility | Bounded pass | Reordered input equivalent, repeat with new destinations; no overwrite |
| 51 | Large-data processing | Reused | Files 35 and 38 own large-scale work; local limits only |
| 52 | Data provenance accuracy | Addressed | Record window, versions, input hashes and evidence |
| 53 | Data-integrity verification | Bounded pass | 30 fixture checksums, semantic oracle |
| 54 | ETL project accuracy | Deferred | Module Project 01 owns ETL |
| 55 | ML dataset profiling | Deferred | Module Project 02 owns profiling |
| 56 | AI inference log-analysis project | Addressed | Local log summary precursor; Project 03 not completed |
| 57 | Command and pipeline verification | Bounded pass | All ten Bash blocks tested; exact expected stdout |
| 58 | Platform compatibility | Conditional | Debian only; other environments untested |
| 59 | Troubleshooting methodology | Addressed | Symptom/diagnosis/remediation §7 |
| 60 | Evidence integrity | Bounded pass | Actual observations distinguished from examples and estimates |
| 61 | Practical applicability | Addressed | Guided mini-project and independent fixture |
| 62 | Practical safety and accessibility | Conditional | Non-root sandbox and bounded tests; portability/resource isolation pending |
| 63 | Data protection | Bounded pass | Baseline and full fixture hashes, destination collision |
| 64 | Security and privacy | Addressed | No raw sensitive records; safe input scope and diagnostics |
| 65 | Redaction correctness | Addressed | Allowlisted projection, no universal redaction guarantee |
| 66 | Resource and cost awareness | Addressed | Input caps, timeout, no costs; no measured benchmark |
| 67 | Laboratory coverage | Deferred | Lab 07/08 handoff; not generated or completed here |
| 68 | Practical project coverage | Addressed | Mini-project tested; module projects deferred |
| 69 | Supporting document coverage | Deferred | Supporting files scheduled separately |
| 70 | Prerequisite management | Conditional | Prerequisite mapping; exact upstream original unavailable |
| 71 | Scope management | Addressed | Advanced observability, ETL, pipeline detail deferred |
| 72 | Learning outcomes | Addressed | Seven learning outcomes §1 |
| 73 | Assessment coverage | Addressed | Exercises, answer cues and mastery gates §§9–10 |
| 74 | Industry relevance | Addressed | Engineering applications §8 |
| 75 | Structural consistency | Structural pass | Exact module/category/file path preserved |
| 76 | Objective fulfillment | Conditional | Reviewed lesson candidate; unconditional freeze withheld |

**Finalization and freeze:** Reviewed version 1.0 is suitable as a bounded learning candidate, not unconditional approval. All available tests passed; exact upstream `(2)` revision, exhaustive multi-source verification, full JSON/timestamp/codec conformance, cross-platform execution and resource isolation remain outstanding. Earlier freeze blockers remain unchanged. Synthetic dataset, UTC-only schema, severity and code vocabularies, no-clobber hard-link method, independent Python checker, resource budgets and rubric are author-selected local teaching decisions. No earlier files altered; learner execution and module project mastery pending. Do not change this candidate or earlier files unless authorized. Any correction requires versioning and re-review.

**Next scheduled file (34/59), subject to outstanding freeze requirements:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`. Do not generate it until requested.
