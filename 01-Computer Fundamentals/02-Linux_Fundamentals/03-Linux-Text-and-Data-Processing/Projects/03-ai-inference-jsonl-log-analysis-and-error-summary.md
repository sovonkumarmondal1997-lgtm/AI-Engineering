# Project 03 — AI inference JSONL log analysis and error summary

**Version:** 1.0 | **Status:** reviewed reference candidate; learner implementation and unconditional freeze pending.

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`

## 1. Mission, prerequisites and learning outcomes

A fictional AI inference service emits one structured event per log record. Its operations team needs to know how many events and distinct requests appeared in a specified UTC window, how many events were errors, and which error categories occurred. An operator must not mistake a retry for an independent request or infer customer failures from error-event counts. Build an offline Linux batch analyzer that validates every input record, calculates a sanitized summary, verifies it independently and publishes a reproducible artifact without replacing the last good result on pre-commit failure.

This is a Linux data-processing project, not a model-training, observability backend, distributed tracing, incident response or billing system. Reuse Lessons 04, 17, 28–30, 32–39 and Labs 06–08; review Lesson 33 for timestamp and correlation semantics, and Project 02 for manifest design. No production logs, real credentials, prompts, completions, user identities or API calls. The schema and allowed error categories are fictional and do not model a particular provider's API. Downstream MLOps, AI infrastructure and platform engineering can extend this foundation with instrumentation, streaming storage, trace correlation, SLOs and access controls.

Before starting, explain (without AI assistance): JSON object versus JSONL record; why plain `grep ERROR` is not a field filter; why `jq -e` alone does not prove every record passed; event versus request grain; UTC half-open intervals; null versus absent; duplicate object names versus repeated request IDs; why a pipeline can emit useful bytes before failure; why a hash cannot prove correctness; why atomic rename does not imply durability. Remediate gaps in the referenced lessons first.

By completion you should independently define a metric contract, validate JSONL, apply jq projections and grouping, count unique IDs, calculate a reproducible error summary, reject malformed input and failed pipelines, verify with an independent oracle, stage and publish a single artifact, and explain limitations. Suggested learner allocation: 25 min contract, 45 min reference build, 45 min failure tests, 35 min evidence, 60 min independent implementation and defense (210 min, excluding remediation).

## 2. Requirements and architecture

| Requirement | Acceptance evidence |
|---|---|
| Authorized inputs | Private synthetic files only; regular non-symlink files; limited names and size |
| Strict validation | UTF-8, one JSON object per physical line, exact schema, valid calendar timestamp, type and vocabulary checks; no silent repair |
| Metrics | Explicit UTC window and event denominator; separate distinct request count; severity and error-code counts; latency sum |
| Privacy | No raw prompt/completion/token/payload; exact input keys and whitelisted output keys; sanitized diagnostics |
| Reliability | All pipeline statuses checked; report compared to independent oracle; source hash rechecked; stage cleaned before commit on failure |
| Reproducibility | Fixed schema, parameters, locale, dependency versions and code/source hashes; deterministic serialization; identical rerun no-op |
| Evidence | Manual oracle, test logs, run audit and manifest; fresh-run review independent of jq algorithm |

```text
private JSONL (or optional gzip)
  |  admission / source digest / bounded snapshot
  v
strict UTF-8 + per-line parse + schema + calendar validation (all rows)
  |                                  | failure -> sanitized rejection
  +--------------------+-------------+
  |                    |
  v                    v
jq raw-line parse      Python independent count oracle
  | select window      | datetime comparison + Counter
  | project whitelist  |
  | group + count      |
  +---------+----------+
            | exact comparison + manual fixture golden + source recheck
            v
     stable summary + manifest (single JSON bundle)
            | same-directory candidate, compare, rename or no-op
            v
     output/bundle.json ----> separate run evidence
```

Scope: one writer in a private trusted local directory, no hostile mutation of paths, no concurrent writers, no external network, no privilege escalation. Resource policy: source and decoded bytes each ≤1 MiB; total fixtures/test workspace ≤10 MiB as a planning budget, at least 10 MiB free before admission; max 1,000 records and 1,000 distinct IDs (the latter follows from record cap); line ≤4,096 bytes excluding LF; 10-second processing-stage timeouts. Fixture sizes are small; one bounded over-limit file is intentional. `head -c` limits captured decoder output, not total decoder resources. These are not hard cgroup memory/disk quotas. Stop if the required Bash/jq/Python/GNU tools are missing; gzip is optional and its tests can be skipped with pending status, not silently passed.

## 3. Data contract and metrics

| Dimension | `inference-jsonl-v1` |
|---|---|
| Encoding | Strict UTF-8, no BOM, no CR or NUL bytes; LF after every record (narrower than general JSON Lines) |
| Record | Exactly one JSON object per line; no blank lines, duplicate member names, nonstandard numeric constants or float/exponent lexical numbers |
| Keys | Exactly `event_time`, `request_id`, `level`, `error_code`, `latency_ms`; no extras, even if ignored by downstream projection |
| event_time | `YYYY-MM-DDTHH:MM:SSZ`, valid Gregorian calendar, UTC seconds, year 0001–9999; no leap second, fractional seconds or offsets in v1 |
| request_id | string `req-[0-9]{1,12}`, repeated IDs allowed; leading zeroes significant |
| level | `INFO` or `ERROR`, case sensitive |
| error_code | explicit JSON null for INFO; `RATE_LIMIT` or `TIMEOUT` for ERROR; no missing key, other codes or empty strings |
| latency_ms | integer token, 0–1,000,000 inclusive; false, strings, decimal/exponent tokens rejected (lexical contract); total ≤1,000,000,000 |
| Window | `[2026-01-01T00:00:00Z, 2026-01-01T01:00:00Z)`; validate all rows before selection |
| Rejection | Entire batch on any malformed/invalid record; no partial acceptance, no deduplication; counts unknown if framing/syntax fails; known count on schema failure after successful framing |
| Output | Compact sorted-key JSON + LF; summary with fixed severity/error-code buckets and counts, latency sum, exact numerator/denominator pairs; stable manifest in same bundle |

A record is one event; request_id is a correlation key, not an event identifier. Multiple events per request may represent retries or other observations. Identical records are counted as events under this contract: there is no event_id to prove replay duplication. The project reports **requests with at least one observed ERROR within the window**, not final request failures. A later INFO does not by itself prove customer success. A complete attempt/final-outcome schema would be required for that metric. Distinct requests observed in a window are not the total number of requests that started then. A request can cross window boundaries. No model quality or service availability metric is inferred.

Fixed uniform UTC timestamps sort chronologically as strings after validation. Offsets and inconsistent precision invalidate that shortcut; see Lesson 33. The Python oracle compares parsed datetime values while jq compares validated uniform strings. Do not use jq's date conversion as strict calendar validation. The window includes its start, excludes its end, and can contain zero events even when input is nonempty.

Baseline (all within window):

| event_time UTC | request_id | level | error_code | latency_ms |
|---|---|---|---|---:|
| 00:00:00 | req-1 | INFO | null | 100 |
| 00:10:00 | req-2 | ERROR | RATE_LIMIT | 200 |
| 00:20:00 | req-3 | ERROR | TIMEOUT | 300 |

Manual oracle: input/accepted=3, rejected=0, selected=3, outside=0, unique requests=3, ERROR events=2, requests with error=2, INFO=1, RATE_LIMIT=1, TIMEOUT=1, latency sum=600 ms. Error-event proportion 2/3 ≈66.67%; observed requests with error 2/3 ≈66.67%. The equality is coincidental. Add an INFO retry for req-2 with 150 ms: 4 events, 3 distinct IDs, 2 ERROR events, 2 requests containing error, sum 750 ms. Error-event proportion 2/4=50%; request-with-error proportion 2/3≈66.67%. Empty window yields numerator and denominator 0; display proportion as undefined, not 0%. Retain integer pairs instead of rounded floating-point values in the machine artifact. A latency sum over events is not end-to-end customer latency; arithmetic mean of event latencies is 600/3=200 ms for baseline, not a percentile. `accepted = selected + outside`, `input = accepted + rejected` on successful runs. `INFO + ERROR = selected`, `RATE_LIMIT + TIMEOUT = ERROR`, `requests_with_error ≤ unique_requests ≤ selected`.

## 4. Guided implementation

Run B01–B09 sequentially in the same fresh Bash session. Read each block before running; stop on unexpected results. All paths are relative to a private project directory created by B01. Do not run as root. Python helpers are supplied verification tools, not a new Python curriculum. The author runs an additional outer timeout under a non-root user. Do not change permissions or install tools to force a pass. Commands deliberately fail in tests; distinguish the expected failing command from the enclosing successful assertion block.

### B01 — environment and workspace admission

```bash
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $(id -u) != 0 ]]
for x in bash jq python3 timeout sha256sum stat mktemp mv cmp head cat wc df awk od cp find grep tac ln rm rmdir date mkdir id; do
    command -v "$x" >/dev/null
done
[[ $(mv --help) == *--no-copy* ]]
ROOT=$(mktemp -d "${TMPDIR:-/tmp}/inference-lab.XXXXXXXX")
cd "$ROOT"
mkdir input fixtures scripts output evidence
free_k=$(df -Pk . | awk 'NR==2 {print $4}')
[[ $free_k =~ ^[0-9]+$ && $free_k -ge 10240 ]]
printf 'workspace admitted\n'
```

Expected stdout: `workspace admitted`. Record actual version outputs separately (`jq --version`, `bash --version`, `python3 --version`, `mv --version`, `gzip --version` if present). Keep cwd private; do not run these commands in a repository or production log directory.

### B02 — original fixtures and independently authored goldens

```bash
cat > input/events.jsonl <<'EOF'
{"event_time":"2026-01-01T00:00:00Z","request_id":"req-1","level":"INFO","error_code":null,"latency_ms":100}
{"event_time":"2026-01-01T00:10:00Z","request_id":"req-2","level":"ERROR","error_code":"RATE_LIMIT","latency_ms":200}
{"event_time":"2026-01-01T00:20:00Z","request_id":"req-3","level":"ERROR","error_code":"TIMEOUT","latency_ms":300}
EOF
cat > fixtures/golden.json <<'EOF'
{"accepted":3,"error_codes":{"RATE_LIMIT":1,"TIMEOUT":1},"error_event_fraction":{"denominator":3,"numerator":2},"error_events":2,"event_count":3,"input_records":3,"latency_sum_ms":600,"outside_window":0,"rejected":0,"request_error_fraction":{"denominator":3,"numerator":2},"requests_with_error":2,"severity":{"ERROR":2,"INFO":1},"unique_requests":3}
EOF
cp input/events.jsonl fixtures/retry.jsonl
printf '%s\n' '{"event_time":"2026-01-01T00:30:00Z","request_id":"req-2","level":"INFO","error_code":null,"latency_ms":150}' >> fixtures/retry.jsonl
cat > fixtures/retry-golden.json <<'EOF'
{"accepted":4,"error_codes":{"RATE_LIMIT":1,"TIMEOUT":1},"error_event_fraction":{"denominator":4,"numerator":2},"error_events":2,"event_count":4,"input_records":4,"latency_sum_ms":750,"outside_window":0,"rejected":0,"request_error_fraction":{"denominator":3,"numerator":2},"requests_with_error":2,"severity":{"ERROR":2,"INFO":2},"unique_requests":3}
EOF
wc -l < input/events.jsonl
```

Expected stdout: `3`. Inspect `wc -c` to measure bytes. The independently authored goldens are derived from the manual arithmetic, not from the jq output.

### B03 — strict parser and independent oracle

```bash
cat > scripts/oracle.py <<'PY'
import datetime as dt
import json, re, sys
from collections import Counter
from pathlib import Path

LIMIT = 1048576
START = '2026-01-01T00:00:00Z'
END = '2026-01-01T01:00:00Z'
KEYS = {'event_time','request_id','level','error_code','latency_ms'}

def fail(reason, count=None):
    n = 'unknown' if count is None else str(count)
    print(f'REJECT {reason} records={n} accepted=0 rejected={n}', file=sys.stderr)
    raise SystemExit(65)

def pairs(items):
    out = {}
    for k, v in items:
        if k in out:
            raise ValueError('duplicate member')
        out[k] = v
    return out

def bad_number(_):
    raise ValueError('unsupported numeric form')

def stamp(s):
    if type(s) is not str or not re.fullmatch(
            r'[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z', s):
        raise ValueError('time syntax')
    return dt.datetime.fromisoformat(s[:-1] + '+00:00')

def parse(path):
    try:
        with open(path, 'rb') as f:
            raw = f.read(LIMIT + 1)
        if not raw or len(raw) > LIMIT or not raw.endswith(b'\n'):
            fail('size-or-framing')
        if raw.startswith(b'\xef\xbb\xbf') or b'\r' in raw or b'\x00' in raw:
            fail('byte-contract')
        raw.decode('utf-8', errors='strict')
        lines = raw[:-1].split(b'\n')
        if len(lines) > 1000 or any(not line.strip() or len(line)>4096 for line in lines):
            fail('record-boundary')
        rows = [json.loads(line.decode('utf-8'), object_pairs_hook=pairs,
                           parse_float=bad_number, parse_constant=bad_number)
                for line in lines]
    except (OSError, UnicodeError, ValueError, RecursionError):
        fail('parse')
    for row in rows:
        try:
            if type(row) is not dict or set(row) != KEYS:
                raise ValueError('keys')
            stamp(row['event_time'])
            rid = row['request_id']
            if type(rid) is not str or not re.fullmatch(r'req-[0-9]{1,12}', rid):
                raise ValueError('id')
            level, code, latency = row['level'], row['error_code'], row['latency_ms']
            if not ((level == 'INFO' and code is None) or
                    (level == 'ERROR' and code in ('RATE_LIMIT','TIMEOUT'))):
                raise ValueError('severity-code contract')
            if type(latency) is not int or not 0 <= latency <= 1000000:
                raise ValueError('latency')
        except (ValueError, TypeError):
            fail('schema', len(rows))
    return rows

def report(rows):
    chosen = [r for r in rows if stamp(START) <= stamp(r['event_time']) < stamp(END)]
    severity = Counter(r['level'] for r in chosen)
    errors = [r for r in chosen if r['level'] == 'ERROR']
    codes = Counter(r['error_code'] for r in errors)
    requests = {r['request_id'] for r in chosen}
    bad_requests = {r['request_id'] for r in errors}
    n, e, q, b = len(chosen), len(errors), len(requests), len(bad_requests)
    return dict(input_records=len(rows), accepted=len(rows), rejected=0,
                event_count=n, outside_window=len(rows)-n, unique_requests=q,
                error_events=e, requests_with_error=b,
                severity={k:severity[k] for k in ('ERROR','INFO')},
                error_codes={k:codes[k] for k in ('RATE_LIMIT','TIMEOUT')},
                latency_sum_ms=sum(r['latency_ms'] for r in chosen),
                error_event_fraction=dict(numerator=e, denominator=n),
                request_error_fraction=dict(numerator=b, denominator=q))

if __name__ == '__main__':
    rows = parse(sys.argv[1])
    print(json.dumps(report(rows), sort_keys=True, separators=(',',':')))
PY
timeout 10s python3 scripts/oracle.py input/events.jsonl > evidence/oracle.json
cmp evidence/oracle.json fixtures/golden.json
printf 'strict parser and manual oracle agree\n'
```

Expected stdout: `strict parser and manual oracle agree`. The helper reads at most limit+1 bytes, rejects BOM/CR/NUL and strict-decodes, parses every line separately, refuses duplicate keys, nonstandard constants and float tokens. It deliberately rejects CRLF and missing final LF although broader JSONL workflows may permit them. It rejects an invalid calendar date rather than normalizing it. `type(x) is int` excludes Python booleans. Error messages contain only fixed reasons/counts, never raw values. Counts are unknown on structural/parse failure, even if a physical LF count is available. Schema failure after successful parsing reports known rejected count. An OS failure can also prevent a diagnostic; never infer acceptance from missing diagnostics.

### B04 — jq transformation and grouping

```bash
cat > scripts/summary.jq <<'JQ'
# Raw mode + inputs: one JSON value per line, after independent validation.
[inputs | fromjson | {event_time,request_id,level,error_code,latency_ms}] as $all
| [$all[] | select(.event_time >= $start and .event_time < $end)] as $events
| [$events[] | select(.level == "ERROR")] as $errors
| ($events | map(.request_id) | unique | length) as $q
| ($errors | map(.request_id) | unique | length) as $b
| ($events | length) as $n
| ($errors | length) as $e
| ($events | group_by(.level) | map({key:.[0].level,value:length}) | from_entries) as $s
| ($errors | group_by(.error_code) | map({key:.[0].error_code,value:length}) | from_entries) as $c
| {input_records:($all|length), accepted:($all|length), rejected:0,
   event_count:$n, outside_window:(($all|length)-$n), unique_requests:$q,
   error_events:$e, requests_with_error:$b,
   severity:{ERROR:($s.ERROR // 0), INFO:($s.INFO // 0)},
   error_codes:{RATE_LIMIT:($c.RATE_LIMIT // 0), TIMEOUT:($c.TIMEOUT // 0)},
   latency_sum_ms:($events | map(.latency_ms) | add // 0),
   error_event_fraction:{numerator:$e,denominator:$n},
   request_error_fraction:{numerator:$b,denominator:$q}}
JQ
START=2026-01-01T00:00:00Z; END=2026-01-01T01:00:00Z
export START END
timeout 10s jq -RncS --arg start "$START" --arg end "$END" -f scripts/summary.jq input/events.jsonl > evidence/jq.json
cmp evidence/jq.json fixtures/golden.json
printf 'jq report matches manual oracle\n'
```

Expected stdout: `jq report matches manual oracle`. `-R` returns raw lines, `-n` starts without implicitly consuming the first one, `inputs` reads all lines, `fromjson` parses one value per line. `-cS` makes this bounded integer/string report compact and key-sorted. `group_by` collects same-key records and sorts groups, `unique` deduplicates projected IDs (not event rows). Missing group buckets default to 0; `//` here is safe because counts are nonnegative numbers or absent/null, never booleans. Empty latency list uses 0 rather than null. jq is not the sole validator: normal jq accepts whitespace-separated JSON values and duplicate names may collapse, and raw line mode alone does not enforce calendar/schema checks. The bounded materialization uses O(N) record storage; grouping/sorting may require O(N log N) work; unique request state grows with K. A scalable incremental counter may reduce retained state to O(K + fixed buckets) but requires a separately tested design and record bounds (Lesson 35). No benchmark is claimed.

### B05 — manifest, audit and safe publisher

```bash
cat > scripts/bundle.py <<'PY'
import hashlib, json, os, subprocess, sys
from pathlib import Path

def digest(p):
    return hashlib.sha256(Path(p).read_bytes()).hexdigest()

def version(cmd):
    return subprocess.check_output(cmd, text=True, timeout=5).splitlines()[0]

source, decoded, report = sys.argv[1:]
summary = json.loads(Path(report).read_text())
manifest = dict(schema='inference-jsonl-v1', origin='synthetic-fixture',
                source=source, source_sha256=digest(source),
                source_bytes=Path(source).stat().st_size,
                decoded_sha256=digest(decoded), decoded_bytes=Path(decoded).stat().st_size,
                lf_count=Path(decoded).read_bytes().count(b'\n'),
                summary_sha256=digest(report), records=summary['input_records'],
                accepted=summary['accepted'], rejected=summary['rejected'],
                window_start='2026-01-01T00:00:00Z', window_end='2026-01-01T01:00:00Z',
                max_bytes=1048576, max_records=1000, max_line_bytes=4096,
                max_latency_ms=1000000, max_distinct_ids=1000,
                levels=['INFO','ERROR'], codes=['RATE_LIMIT','TIMEOUT'],
                policy='reject-batch; count repeated request IDs as events',
                locale=os.environ['LC_ALL'], timezone=os.environ['TZ'],
                tools={'jq':version(['jq','--version']), 'python':version(['python3','--version']),
                       'bash':version(['bash','--version']), 'mv':version(['mv','--version'])},
                code_sha256={p:digest(p) for p in ['scripts/oracle.py','scripts/summary.jq',
                                                   'scripts/bundle.py','scripts/publish.sh']})
if source.endswith('.gz'):
    manifest['tools']['gzip']=version(['gzip','--version'])
print(json.dumps(dict(summary=summary,manifest=manifest), sort_keys=True,separators=(',',':')))
PY
cat > scripts/publish.sh <<'SH'
#!/usr/bin/env bash
set -uo pipefail
export LC_ALL=C TZ=UTC
umask 077
bad() { printf 'REJECT %s\n' "$1" >&2; exit 65; }
uid=$(id -u) || exit 65
[[ $uid != 0 && $# -ge 1 && $# -le 2 ]] || bad admission
src=$1; fault=${2:-none}; dest=output/bundle.json
case $fault in none|producer|transform|sink|wrong|precommit) ;; *) bad fault;; esac
[[ $src =~ ^(input|fixtures)/[A-Za-z0-9_-]+\.jsonl(\.gz)?$ ]] || bad source-path
for d in input fixtures scripts output; do
    [[ -d $d && ! -L $d && -O $d ]] || bad directory
 done
[[ -f $src && ! -L $src && -O $src ]] || bad source-type
[[ $(stat -c %h -- "$src") == 1 ]] || bad source-links
if [[ -e $dest || -L $dest ]]; then
    [[ -f $dest && ! -L $dest && -O $dest ]] || bad destination-type
    [[ $(stat -c %h -- "$dest") == 1 ]] || bad destination-links
fi
size=$(stat -c %s -- "$src") || bad size
[[ $size =~ ^[0-9]+$ && $size -gt 0 && $size -le 1048576 ]] || bad size
free=$(df -Pk output | awk 'NR==2 {print $4}') || bad space
[[ $free =~ ^[0-9]+$ && $free -ge 10240 ]] || bad space
original=$(sha256sum -- "$src") || bad hash
stage=$(mktemp -d output/.stage.XXXXXXXX) || bad stage
candidate=''
cleanup() {
    # Only generated files in this private, single-writer stage.
    [[ -z $candidate ]] || rm -f -- "$candidate"
    rm -f -- "$stage/raw" "$stage/oracle" "$stage/report"
    rmdir -- "$stage"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
if [[ $src == *.gz ]]; then
    command -v gzip >/dev/null || bad gzip-unavailable
    magic=$(od -An -N2 -tx1 -- "$src") || bad magic
    [[ $magic == ' 1f 8b' ]] || bad magic
    timeout 10s gzip -dc -- "$src" 2>/dev/null | head -c 1048577 > "$stage/raw"
    v=("${PIPESTATUS[@]}")
    [[ ${v[*]} == '0 0' ]] || bad decoder-status
else
    timeout 10s head -c 1048577 -- "$src" > "$stage/raw" || bad snapshot
fi
bytes=$(stat -c %s -- "$stage/raw") || bad decoded-size
(( bytes > 0 && bytes <= 1048576 )) || bad decoded-size
timeout 10s python3 scripts/oracle.py "$stage/raw" > "$stage/oracle" || bad validation
produce() {
    cat -- "$stage/raw" || return 66
    [[ $fault != producer ]] || return 7
}
transform() {
    if [[ $fault == transform ]]; then return 23; fi
    if [[ $fault == wrong ]]; then
        timeout 10s jq -cS '.latency_sum_ms += 1' "$stage/oracle"
    else
        timeout 10s jq -RncS --arg start '2026-01-01T00:00:00Z' \
            --arg end '2026-01-01T01:00:00Z' -f scripts/summary.jq 2>/dev/null
    fi
}
sink() {
    cat > "$stage/report" || return 28
    [[ $fault != sink ]] || return 28
}
produce | transform | sink
v=("${PIPESTATUS[@]}")
printf 'stages=%s,%s,%s\n' "${v[@]}" >&2 || exit 65
[[ ${v[*]} == '0 0 0' ]] || bad pipeline
cmp -s -- "$stage/oracle" "$stage/report" || bad oracle-mismatch
now=$(sha256sum -- "$src") || bad rehash
[[ $now == "$original" ]] || bad input-changed
candidate=$(mktemp output/.bundle.XXXXXXXX) || bad candidate
timeout 10s python3 scripts/bundle.py "$src" "$stage/raw" "$stage/report" > "$candidate" || bad manifest
now=$(sha256sum -- "$src") || bad rehash
[[ $now == "$original" ]] || bad input-changed
[[ $fault != precommit ]] || bad precommit
if [[ -f $dest ]]; then
    cmp -s -- "$dest" "$candidate"; rc=$?
    case $rc in 0) printf 'unchanged\n'; exit 0;; 1) ;; *) bad compare;; esac
fi
mv --no-copy -T -- "$candidate" "$dest" || bad rename
candidate=''
printf 'published\n'
SH
bash -n scripts/publish.sh
printf 'publisher syntax checked\n'
```

Expected stdout: `publisher syntax checked`. Run via `bash scripts/publish.sh ...`, not `source`. The publisher explicitly checks status, rather than depending on `set -e` inside conditionals. `PIPESTATUS` must be captured immediately. The simulated wrong report, producer and sink failures are synthetic harness modes, never production configuration. Failure diagnostics have fixed text, and jq/gzip input-dependent diagnostics are suppressed in the publisher; investigate only with synthetic copies. A trusted private workspace, single writer and bounded local filesystem are assumptions, not defenses against a malicious concurrent writer. Snapshot and source rehash detect ordinary changes but do not solve TOCTOU. `mv --no-copy -T` refuses fallback copy and directory interpretation; one same-directory file is the commit unit. No multi-file atomicity or crash durability claim. Cleanup traps cannot run after SIGKILL/power loss. After a commit, a failure writing stdout/audit cannot undo the rename: reconcile the published artifact and record an evidence failure. The separate audit is not a second atomic commit. Code hashes are stable identity evidence, not executable attestation. No raw event fields or IDs are exported in the summary.

### B06 — publish, compare, repeat and audit

```bash
bash scripts/publish.sh input/events.jsonl 2> evidence/baseline.log
jq -cS '.summary' output/bundle.json > evidence/actual.json
cmp evidence/actual.json fixtures/golden.json
# Independently verify metadata using bytes, not the bundle's own assertions.
cat > scripts/verify_bundle.py <<'PY'
import hashlib, json, sys
from pathlib import Path
p = Path(sys.argv[1]); src = Path(sys.argv[2]); decoded = Path(sys.argv[3]); golden = Path(sys.argv[4])
b = json.loads(p.read_bytes()); m=b['manifest']; s=b['summary']
def sha(p): return hashlib.sha256(p.read_bytes()).hexdigest()
assert s == json.loads(golden.read_bytes())
assert m['source'] == str(src) and m['source_sha256'] == sha(src)
assert m['decoded_sha256'] == sha(decoded)
assert m['source_bytes'] == src.stat().st_size and m['decoded_bytes'] == decoded.stat().st_size
assert m['lf_count'] == decoded.read_bytes().count(b'\n') == s['input_records']
assert m['records'] == s['input_records'] == s['accepted'] and m['accepted'] == s['accepted']
assert m['rejected'] == s['rejected'] == 0
assert s['input_records'] == s['event_count'] + s['outside_window']
assert s['event_count'] == sum(s['severity'].values())
assert s['error_events'] == s['severity']['ERROR'] == sum(s['error_codes'].values())
assert s['requests_with_error'] <= s['unique_requests'] <= s['event_count']
assert s['error_event_fraction'] == dict(numerator=s['error_events'], denominator=s['event_count'])
assert s['request_error_fraction'] == dict(numerator=s['requests_with_error'], denominator=s['unique_requests'])
serialized=(json.dumps(s,sort_keys=True,separators=(',',':'))+'\n').encode()
assert m['summary_sha256'] == hashlib.sha256(serialized).hexdigest()
assert set(m['code_sha256']) == {'scripts/oracle.py','scripts/summary.jq','scripts/bundle.py','scripts/publish.sh'}
for f,h in m['code_sha256'].items(): assert sha(Path(f)) == h
assert m['schema']=='inference-jsonl-v1' and m['origin']=='synthetic-fixture'
assert m['window_start']=='2026-01-01T00:00:00Z' and m['window_end']=='2026-01-01T01:00:00Z'
PY
timeout 10s python3 scripts/verify_bundle.py output/bundle.json input/events.jsonl input/events.jsonl fixtures/golden.json
cp output/bundle.json evidence/baseline.bundle.json
inode=$(stat -c %i output/bundle.json)
run_start=$(date -u +%Y-%m-%dT%H:%M:%SZ)
bash scripts/publish.sh input/events.jsonl 2> evidence/rerun.log
run_end=$(date -u +%Y-%m-%dT%H:%M:%SZ)
[[ $(stat -c %i output/bundle.json) == "$inode" ]]
cmp output/bundle.json evidence/baseline.bundle.json
hash=$(sha256sum output/bundle.json); hash=${hash%% *}
jq -ncS --arg id 'synthetic-rerun-001' --arg start "$run_start" --arg end "$run_end" --arg h "$hash" \
    '{run_id:$id,start:$start,finish:$end,status:"verified-unchanged",bundle_sha256:$h}' > evidence/rerun.audit.json
[[ $(jq -r .bundle_sha256 evidence/rerun.audit.json) == "$hash" ]]
printf 'baseline, rerun and audit verified\n'
```

Expected stdout:

```text
published
unchanged
baseline, rerun and audit verified
```

`verify_bundle.py` checks the manual golden and independently recalculates selected manifest properties; it is a bounded educational checker, not a general untrusted manifest validator or authenticated provenance system. Run it without Python optimization (assertions must be enabled). Preserve the verified bundle and diagnostics before the next experiments. The fixed audit ID is unique within this teaching run only, not a distributed run-ID scheme. The stable manifest excludes timestamps. Hash equality refers to exact bytes; key-sorted compact JSON in this schema is not a universal canonicalization standard.

### B07 — malformed inputs and injected failures

```bash
python3 - <<'PY'
import json
from pathlib import Path
p=Path('fixtures'); raw=Path('input/events.jsonl').read_bytes(); first=raw.splitlines()[0]
r=json.loads(first)
def put(name,data): (p/(name+'.jsonl')).write_bytes(data)
def obj(name,**changes): put(name,(json.dumps(dict(r,**changes))+'\n').encode())
put('empty',b'')
put('blank',raw+b'\n')
put('missing-lf',raw[:-1])
put('crlf',raw.replace(b'\n',b'\r\n'))
put('bad-utf8',raw+b'\xff\n')
put('bom',b'\xef\xbb\xbf'+raw)
put('nul',raw+b'\x00\n')
put('malformed',raw+b'{\n')
put('two-values',first+b' '+first+b'\n')
put('multiline',b'{\n'+first[1:]+b'\n')
put('duplicate-member',first[:-1]+b',"level":"INFO"}\n')
put('missing-code',(json.dumps({k:v for k,v in r.items() if k!='error_code'})+'\n').encode())
obj('false-latency',latency_ms=False)
obj('string-latency',latency_ms='100')
obj('negative',latency_ms=-1)
obj('excess-latency',latency_ms=1000001)
obj('fraction',latency_ms=1.5)
put('exponent',first.replace(b'100}',b'1e2}')+b'\n')
put('nan',first.replace(b'100}',b'NaN}')+b'\n')
obj('bad-date',event_time='2026-02-30T00:00:00Z')
obj('offset',event_time='2026-01-01T05:30:00+05:30')
obj('bad-id',request_id='req-')
obj('bad-level',level='WARN')
obj('wrong-code',error_code='TIMEOUT')
obj('null-error',level='ERROR',error_code=None)
obj('unknown-code',level='ERROR',error_code='OTHER')
obj('private-field',prompt='SYNTHETIC_CANARY_NOT_A_SECRET')
obj('outside-invalid',event_time='2026-01-01T01:00:00Z',latency_ms=-1)
put('too-many', (first+b'\n')*1001)
put('long-line',first+b' '*4096+b'\n')
put('oversize',b' '*1048577)
PY
sha256sum input/events.jsonl fixtures/*.jsonl fixtures/*golden.json > evidence/input.sha256
reject() {
    local name=$1; shift
    local rc=0
    bash scripts/publish.sh "$@" > "evidence/$name.out" 2> "evidence/$name.err" || rc=$?
    [[ $rc == 65 ]]
    [[ ! -s evidence/$name.out ]]
    cmp -s output/bundle.json evidence/baseline.bundle.json
    [[ $(stat -c %i output/bundle.json) == "$inode" ]]
    [[ -z $(find output -maxdepth 1 -name '.stage.*' -o -name '.bundle.*') ]]
}
invalid=(empty blank missing-lf crlf bad-utf8 bom nul malformed two-values multiline duplicate-member missing-code false-latency string-latency negative excess-latency fraction exponent nan bad-date offset bad-id bad-level wrong-code null-error unknown-code private-field outside-invalid too-many long-line oversize)
for n in "${invalid[@]}"; do reject "invalid-$n" "fixtures/$n.jsonl"; done
# Known count for schema failure, unknown for malformed syntax.
grep -Fxq 'REJECT schema records=1 accepted=0 rejected=1' evidence/invalid-outside-invalid.err
grep -Fxq 'REJECT parse records=unknown accepted=0 rejected=unknown' evidence/invalid-malformed.err
for f in producer transform sink wrong precommit; do reject "fault-$f" input/events.jsonl "$f"; done
grep -Fxq 'stages=7,0,0' evidence/fault-producer.err
grep -Fxq 'stages=0,0,28' evidence/fault-sink.err
grep -Fxq 'REJECT oracle-mismatch' evidence/fault-wrong.err
grep -Fxq 'REJECT precommit' evidence/fault-precommit.err
# No source content from rejected extra field in evidence or published bundle.
if grep -Fq 'SYNTHETIC_CANARY_NOT_A_SECRET' evidence/invalid-private-field.err output/bundle.json; then exit 1; else [[ $? == 1 ]]; fi
sha256sum --check --strict --status evidence/input.sha256
printf 'invalid=%s faults=5; old bundle preserved\n' "${#invalid[@]}"
```

Expected stdout: `invalid=31 faults=5; old bundle preserved`. The failure tests distinguish false from 0, explicit null from missing, a duplicate member from a repeated request ID, invalid time from a valid but excluded event. The extra-field fixture contains only a fictional canary; it is rejected rather than passed through a whitelist after counting. The whole run fails even when the bad event is outside the requested window. The `wrong` fault deliberately bypasses the real transform to return an arithmetically wrong report with exit zero; independent verification must catch it. Producer emits correct bytes and then exits 7, showing why exact content alone is also insufficient. `transform` may cause upstream SIGPIPE depending on scheduling; require failure, not a universal upstream status. The sink fault is simulated, not actual ENOSPC. These tests preserve the old bundle's hash (exact comparison) and inode and check stage cleanup.

### B08 — retry, boundary cases and independent corpus

```bash
# Independent fixture has one before start, one at start, one just before end,
# one exactly at end, and a repeated ID. Manual expectation below.
cat > fixtures/independent.jsonl <<'EOF'
{"event_time":"2025-12-31T23:59:59Z","request_id":"req-9","level":"ERROR","error_code":"TIMEOUT","latency_ms":8}
{"event_time":"2026-01-01T00:00:00Z","request_id":"req-01","level":"INFO","error_code":null,"latency_ms":0}
{"event_time":"2026-01-01T00:59:59Z","request_id":"req-1","level":"ERROR","error_code":"RATE_LIMIT","latency_ms":400}
{"event_time":"2026-01-01T01:00:00Z","request_id":"req-2","level":"ERROR","error_code":"TIMEOUT","latency_ms":9}
{"event_time":"2026-01-01T00:50:00Z","request_id":"req-1","level":"INFO","error_code":null,"latency_ms":100}
EOF
cat > fixtures/independent-golden.json <<'EOF'
{"accepted":5,"error_codes":{"RATE_LIMIT":1,"TIMEOUT":0},"error_event_fraction":{"denominator":3,"numerator":1},"error_events":1,"event_count":3,"input_records":5,"latency_sum_ms":500,"outside_window":2,"rejected":0,"request_error_fraction":{"denominator":2,"numerator":1},"requests_with_error":1,"severity":{"ERROR":1,"INFO":2},"unique_requests":2}
EOF
head -n 1 fixtures/independent.jsonl > fixtures/no-window.jsonl
cat > fixtures/no-window-golden.json <<'EOF'
{"accepted":1,"error_codes":{"RATE_LIMIT":0,"TIMEOUT":0},"error_event_fraction":{"denominator":0,"numerator":0},"error_events":0,"event_count":0,"input_records":1,"latency_sum_ms":0,"outside_window":1,"rejected":0,"request_error_fraction":{"denominator":0,"numerator":0},"requests_with_error":0,"severity":{"ERROR":0,"INFO":0},"unique_requests":0}
EOF
python3 - <<'PY'
import json
from pathlib import Path
r=json.loads(Path('input/events.jsonl').read_bytes().splitlines()[0]); r['latency_ms']=1000000
with open('fixtures/max.jsonl','w') as f:
    for i in range(1000):
        r['request_id']=f'req-{i}'; f.write(json.dumps(r)+'\n')
PY
cat > fixtures/max-golden.json <<'EOF'
{"accepted":1000,"error_codes":{"RATE_LIMIT":0,"TIMEOUT":0},"error_event_fraction":{"denominator":1000,"numerator":0},"error_events":0,"event_count":1000,"input_records":1000,"latency_sum_ms":1000000000,"outside_window":0,"rejected":0,"request_error_fraction":{"denominator":1000,"numerator":0},"requests_with_error":0,"severity":{"ERROR":0,"INFO":1000},"unique_requests":1000}
EOF
for n in retry independent no-window max; do
    bash scripts/publish.sh "fixtures/$n.jsonl" 2> "evidence/$n.log"
    timeout 10s python3 scripts/verify_bundle.py output/bundle.json "fixtures/$n.jsonl" "fixtures/$n.jsonl" "fixtures/$n-golden.json"
    cp output/bundle.json "evidence/$n.bundle.json"
done
# Reordered events: same report, distinct input bytes.
tac input/events.jsonl > fixtures/reordered.jsonl
bash scripts/publish.sh fixtures/reordered.jsonl 2> evidence/reordered.log
timeout 10s python3 scripts/verify_bundle.py output/bundle.json fixtures/reordered.jsonl fixtures/reordered.jsonl fixtures/golden.json
[[ $(jq -r .manifest.source_sha256 output/bundle.json) != $(jq -r .manifest.source_sha256 evidence/baseline.bundle.json) ]]
bash scripts/publish.sh input/events.jsonl 2> evidence/restore-baseline.log
cmp output/bundle.json evidence/baseline.bundle.json
inode=$(stat -c %i output/bundle.json)
printf 'five variant bundles verified; baseline restored\n'
```

Expected stdout: six lines `published` followed by `five variant bundles verified; baseline restored`. Independent fixture: 5 valid rows, 2 outside, 3 selected, 2 unique selected IDs (req-01 and req-1 are different strings), 1 error and 1 request containing error, total 500 ms. The before-start and at-end ERROR events are validated but excluded. 1/3 = 33.33% event error proportion, 1/2 = 50% observed request-with-error proportion. Zero-window artifact deliberately has 0/0 fraction pairs and zero latency sum. The max fixture shows 1,000 distinct IDs and a sum of 1,000 × 1,000,000 = 1,000,000,000; exact in this bounded integer range. Reordering affects provenance even when the report is identical. The baseline is restored through the publisher, not a direct overwrite. The independent corpus is a worked verification case, not the learner's unassisted assessment.

### B09 — optional gzip and final integrity checks

```bash
if command -v gzip >/dev/null; then
    gzip -n -c -- input/events.jsonl > fixtures/events.jsonl.gz
    gzip -t -- fixtures/events.jsonl.gz
    bash scripts/publish.sh fixtures/events.jsonl.gz 2> evidence/gzip.log
    timeout 10s python3 scripts/verify_bundle.py output/bundle.json fixtures/events.jsonl.gz input/events.jsonl fixtures/golden.json
    cp output/bundle.json evidence/gzip.bundle.json
    # Copy and truncate trailer; never mutate original compressed artifact.
    size=$(stat -c %s fixtures/events.jsonl.gz)
    head -c "$((size-4))" fixtures/events.jsonl.gz > fixtures/truncated.jsonl.gz
    gzip -n -c -- fixtures/oversize.jsonl > fixtures/over-limit.jsonl.gz
    cp input/events.jsonl fixtures/plain.jsonl.gz
    sha256sum fixtures/*.jsonl.gz > evidence/compressed.sha256
    bash scripts/publish.sh input/events.jsonl 2> evidence/restore-after-gzip.log
    inode=$(stat -c %i output/bundle.json)
    reject gzip-truncated fixtures/truncated.jsonl.gz
    reject gzip-limit fixtures/over-limit.jsonl.gz
    reject gzip-magic fixtures/plain.jsonl.gz
    sha256sum --check --strict --status evidence/compressed.sha256
    printf 'gzip valid=1 rejected=3\n'
else
    printf 'gzip execution pending\n'
fi
# Path and destination conflict tests operate only in this private directory.
ln -s ../input/events.jsonl fixtures/link.jsonl
reject source-symlink fixtures/link.jsonl
rm -- fixtures/link.jsonl
reject source-traversal input/../input/events.jsonl
ln input/events.jsonl fixtures/hard.jsonl
reject source-hardlink fixtures/hard.jsonl
rm -- fixtures/hard.jsonl
# Isolate the published report before exercising conflicting destination types.
mv -T -- output/bundle.json output/saved.json
ln -s saved.json output/bundle.json
rc=0; bash scripts/publish.sh input/events.jsonl > evidence/collision.out 2> evidence/collision.err || rc=$?
[[ $rc == 65 && -L output/bundle.json ]]
rm -- output/bundle.json
mkdir output/bundle.json
rc=0; bash scripts/publish.sh input/events.jsonl > evidence/collision-dir.out 2> evidence/collision-dir.err || rc=$?
[[ $rc == 65 && -d output/bundle.json ]]
rmdir output/bundle.json
mv -T -- output/saved.json output/bundle.json
cmp output/bundle.json evidence/baseline.bundle.json
sha256sum --check --strict --status evidence/input.sha256
# Retain final checksum inventory; do not claim newly created fixtures were hashed before their creation.
sha256sum input/events.jsonl fixtures/*.jsonl fixtures/*golden.json scripts/*.py scripts/*.jq scripts/*.sh > evidence/final.sha256
sha256sum --check --strict --status evidence/final.sha256
printf 'three source-path and two destination tests passed; integrity verified\n'
```

Expected stdout with gzip: `published`, `published`, `gzip valid=1 rejected=3`, `three source-path and two destination tests passed; integrity verified` on separate lines. Without gzip: `gzip execution pending` and the final line only. GNU gzip is optional; report the missing executable and skip rather than fake a codec result. Gzip input is checked by magic and full decoder/consumer statuses; magic alone does not establish a valid stream. The decoded snapshot is bounded to limit+1; truncation can emit all expected data before failure. The over-limit fixture uses only about 1 MiB of raw data, not a harmful decompression bomb. Gzip validates member integrity during decoding, but format conformance and authenticity are separate. Concatenated members are acceptable if the resulting bytes obey v1; mixed codecs, arbitrary gzip metadata, and Zstandard publication are not tested here. The optional Zstandard design extension should reuse Lesson 32 and Lab 07 rather than introduce unchecked commands.

## 5. Evidence, deliverables and acceptance

Suggested learner implementation workspace (not a change to the curriculum tree):

```text
private-workspace/
├── README.md
├── schema.md
├── input/events.jsonl
├── fixtures/
├── scripts/
│   ├── oracle.py
│   ├── summary.jq
│   ├── bundle.py
│   ├── publish.sh
│   └── verify_bundle.py
├── output/bundle.json
└── evidence/
```

Submit README with exact reproduction commands, prerequisites, dependency versions, contract and scope, schema with types and allowed values, synthetic input, jq filter, publisher, separate verification helper, independently predicted report, published bundle, failure ledger, privacy review, stable manifest, separate run audit, and explanation of limits. The schema is specified in §3; copy it into schema.md as a learner deliverable, not a new curriculum file. Record exact command, predicted vs observed stdout, stderr category, per-stage statuses, overall status, source hash, old/new report hash and inode, stage cleanup, whether publication occurred. Capture actual tool versions and UTC run timestamps; no fabricated outputs. On admission or decoder failure record logical count unknown; on parser framing failure record unknown; on known schema failure record zero accepted and full batch rejected. On downstream operational failure record no publication, distinguish processing eligibility from actual committed records. Do not infer committed counts from an old report or diagnostic alone. Record input/accepted/rejected reconciliations for successes and known schema failures. For audit failure after commit record commit state unknown until checked and reconcile, never retry append blindly.

| Mandatory gate | Pass evidence | Failure disposition |
|---|---|---|
| G1 Authorization | Synthetic-only private workspace, non-root, approved paths, tools and resource admission | Stop |
| G2 Validation | Strict framing, types, code/null relation, valid timestamp, allowed fields; all known invalid cases reject | No publish |
| G3 Metrics | Baseline, retry, independent and empty-window goldens; selected and request counts reconciled | No publish |
| G4 Reliability | Producer/sink/transform failures and correct-looking wrong report rejected; old bytes/inode preserved | No publish |
| G5 Privacy | No payloads or raw IDs in exported summary; canary absent from rejection diagnostics | Veto |
| G6 Integrity/reproducibility | Input digest checks, independently verified manifest, identical rerun no-op, source-order distinction | Remediate |
| G7 Documentation | Schema, scripts, tests, run audit, commands, recovery and limitations | Remediate |
| G8 Independence | Fresh-workspace implementation and unassisted defense; independent reviewer or fresh-run self-review | Pending until demonstrated |

Every applicable gate mandatory; a numerical score cannot compensate for a correctness, privacy or safety failure. Optional gzip and future codec extensions are separate from base JSONL mastery. Actual author execution is not evidence of learner completion.

## 6. Independent implementation challenge (learner work)

Close the reference solution. Build the same contract from scratch in a fresh private directory, using jq and a separately authored oracle. Use the following new valid cases; calculate every metric before executing. Timestamps share the fixed date and window above.

| time UTC | ID | severity | code | latency ms |
|---|---|---|---|---:|
| 00:00:00 | req-10 | ERROR | TIMEOUT | 40 |
| 00:01:00 | req-10 | ERROR | RATE_LIMIT | 60 |
| 00:02:00 | req-10 | INFO | null | 10 |
| 00:59:59 | req-20 | INFO | null | 20 |
| 01:00:00 | req-30 | ERROR | TIMEOUT | 90 |

Add separately: missing error_code, explicit null with ERROR, valid INFO null, invalid calendar date, extra synthetic prompt field, duplicate member, malformed final line, producer failure after valid bytes, incorrect output with successful stages, existing symbolic-link destination. Never use real logs. Defend why repeated req-10 is not deduplicated and why its last INFO does not prove success. Demonstrate new manifest differs after reordering input while aggregate report stays the same. Compare the results from your independent implementation with hand calculations before consulting the reference code. Ask a reviewer to choose a previously unseen small fixture and verify exact counts. If no reviewer, recreate from scratch against a sealed manual oracle; do not claim independent human review.

<details>
<summary>Answer cue — open after independent calculation</summary>

5 accepted records, 0 rejected, 4 selected, 1 outside, 2 unique selected request IDs, 2 error events, 1 request with error, 2 INFO, TIMEOUT=1, RATE_LIMIT=1, latency sum=130 ms, event fraction=2/4, observed request-with-error fraction=1/2. Both are 50% by coincidence. No final request failure rate or model-quality claim. All invalid fixtures should prevent publication; on known schema failure zero accepted, rejected equal to known batch size. On malformed framing/syntax count unknown. The valid explicit-null fixture must be accepted if all other fields obey the contract.

</details>

## 7. Troubleshooting, trade-offs and professional applications

| Symptom | Diagnostic approach | Corrective action |
|---|---|---|
| jq reads values but framing test fails | Inspect bounded synthetic bytes and per-line parse | Fix the upstream export contract; never join lines arbitrarily |
| ERROR count larger than distinct requests | Compare event grain with projected unique IDs | Preserve both metrics; do not dedup events by request_id |
| Missing error_code treated as null | Inspect presence before projection | Reject missing key; explicit null only for INFO |
| Wrong window boundary | Check validated UTC precision and inclusive/exclusive policy | Test both start and end boundary; no timezone guessing |
| Calendar date normalized by utility | Compare strict calendar parser | Validate before lexical filter |
| jq status 0 but wrong totals | Compare manual oracle and independent calculations | Investigate grouping keys, type and denominators |
| Partial decode or producer failure | Capture PIPESTATUS immediately; isolate decoder | Reject even if counts match |
| No output or stale output | Check stage and publisher statuses and old hash | Preserve previous result, rerun only after fixing cause |
| Hash differs with identical counts | Compare original bytes/order/config | Record new input identity; do not silently rewrite provenance |
| Memory pressure | Check record/byte/ID caps, slurp and retained state | Lower bounded test size or design incremental method; no uncontrolled large logs |
| Unexpected sensitive field | Stop; do not print payload | Reject and correct synthetic contract; real workflow needs source-side minimization |

A single-process bounded batch is easy to reproduce and suitable for learning or small approved diagnostic snapshots. It is not a streaming observability platform. Incremental aggregation reduces retained rows but distinct-ID state grows with cardinality; approximate algorithms trade accuracy for memory and are outside scope. Large production deployments also require access-controlled ingestion, retention, encrypted transport/storage, versioned schemas, reliable delivery, late/out-of-order handling, event identifiers, clock uncertainty and privacy review. In AI inference cost engineering, latency sums and RATE_LIMIT frequencies are useful debugging indicators but do not measure token charges, inference throughput or capacity by themselves. Do not log raw prompts, completions, access tokens, headers, private payloads or sensitive request metadata; minimize at the source. Logs are data, not shell commands or instructions. Avoid shell interpolation of log fields. Verify only on authorized synthetic inputs.

## 8. Learner assessment (100 points)

| Dimension | Points | Evidence |
|---|---:|---|
| Contract, prerequisites and scope | 15 | Explain strict framing, type, calendar and privacy choices |
| jq transformation and reconciliation | 25 | Exact baseline, retry, independent and zero-window totals |
| Failure handling and publication | 25 | Per-stage statuses, rejection tests, old output preserved, cleanup |
| Integrity and reproducibility | 15 | Manifest, audit linkage, independent hash and rerun |
| Independent implementation and troubleshooting | 20 | Unseen fixture, no-AI defense and fresh-run evidence |

Suggested mastery threshold 85/100 AND all mandatory gates passed; score is not a substitute for safety. Learner must perform practical work. Questions: (1) What does ERROR event proportion mean? (2) Why is repeated request_id valid? (3) Why reject out-of-window invalid data? (4) Why can `jq -e` mislead? (5) What does an empty denominator mean? (6) What is retained state with K IDs? (7) Why compare oracle AND stage statuses? (8) What does same-filesystem rename guarantee? (9) Why keep audit outside stable manifest? (10) Why does an updated digest not prove correct data? Answer cues: (1) ERROR events / selected events; (2) request correlation not event identity; (3) all input must obey contract; (4) last output status isn't all-record validation; (5) undefined; (6) grows with K; (7) separate content and execution gates; (8) atomic namespace visibility under supported local filesystem, not crash durability; (9) avoid run-specific bytes in deterministic artifact; (10) checksum against trusted reference proves byte integrity, not meaning/authenticity.

## 9. Technical source register

Targeted web verification in this turn and actual local tests support the examples. Links are primary documentation/specifications; the lesson's contract and synthetic fixtures are original design choices, not claims that the sources mandate these restrictions.

| ID | Source | Verified scope |
|---|---|---|
| S1 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | Raw input, fromjson, group_by, unique, exit status and filters |
| S2 | [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html) | JSON syntax, UTF-8 and duplicate name interoperability |
| S3 | [JSON Lines](https://jsonlines.org/on_the_web) | One valid JSON value per line, UTF-8; v1 imposes narrower framing |
| S4 | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339.html) | Timestamp format and UTC; v1 restricts seconds, offsets and leap seconds |
| S5 | [Python 3.13 json documentation](https://docs.python.org/3.13/library/json.html) | Parser hooks and JSON decoding; local version separately verified |
| S6 | [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [Bash variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) | pipefail and immediate PIPESTATUS |
| S7 | [GNU gzip invocation](https://www.gnu.org/software/gzip/manual/html_node/Invoking-gzip.html) | Decode and integrity tests |
| S8 | [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | Atomic namespace replacement; local GNU mv option checked in installed help |
| S9 | [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | Sensitive-data exclusions, sanitization and protection of logs |

Source limitations: documentation retrieval used indexed excerpts, not exhaustive line-by-line standards verification. Actual behavior is bounded to the installed versions and fixtures. Native zstd publication, general RFC conformance and cross-platform variations are not tested. Exact original upstream `Computer_Fundamentals(2).md` is unavailable; available dated tree and the original prompt/roadmap agree exactly. No claim about contents of unseen upstream lessons.

## 10. Author execution and correction/re-review evidence

Actual environment: Debian GNU/Linux 13.3, Linux 6.18.64, OverlayFS, Bash 5.2.37, GNU Coreutils 9.7, jq 1.7, CPython 3.13.5, GNU gzip 1.13. All nine Bash blocks syntax-checked individually and executed sequentially under `nobody` with a restricted environment and 90-second outer timeout. The complete initial run and the corrected run matched the authored stdout expectations (B01–B09). The final run exited successfully; author-created fixtures and evidence are test artifacts, not learner submissions.

| Actual check | Result |
|---|---|
| Bash syntax and guided execution | 9/9 each |
| Invalid input cases in B07 | 31/31 rejected |
| Injected faults in B07 | 5/5 rejected |
| Baseline and five variant report comparisons (B06, B08) | 6/6 passed |
| Identical-input no-op | 1/1, same bytes and inode |
| Native gzip valid report and invalid inputs | 1/1 valid, 3/3 rejected |
| Source path and destination conflicts | 3/3 and 2/2 rejected |
| Pre-rejection input/golden checksum ledger | 35/35 verified unchanged |
| Final regular input/golden/code checksum ledger | 47/47 verified (includes previous 35; not 47 original fixtures) |
| Compressed fixture ledger | 4/4 verified unchanged |
| Baseline raw and gzip sizes | 342 and 168 bytes; raw/compressed = 2.0357:1; savings 50.88% (single synthetic measurement, not a general codec benchmark) |
| Additional author checks | Supplemental privacy grep and independent challenge answer-cue assertion passed; baseline restored and ledgers rechecked |
| Earlier generated files | 30/30 SHA-256 comparisons unchanged |

Corrections made during review: expanded tool admission, made status-diagnostic write failure a pre-commit rejection, added a separate gzip fixture ledger, and removed the synthetic symlink after the path test so the final ledger contains ordinary files rather than following that link. All nine revised blocks were rerun; supplemental challenge and privacy checks passed afterward. The no-gzip branch is specified but was not executed in a restricted-PATH run. No native Zstandard publication, actual disk exhaustion, full parser standards suite, hostile concurrency, hard process isolation, SIGKILL/power-loss or durable commit tests were performed. No untested behavior is labeled observed. Tests cannot establish production readiness or learner mastery.

## 11. Mandatory prompt review register

The following uses the 76 original prompt criteria, scoped to this one project file. “Addressed” means design/targeted review, “Bounded pass” means relevant local execution evidence, “Conditional” means remaining verification required, and “Outside scope” means the original criterion belongs to other module files and has not been re-certified here. This is not approval of the entire curriculum.

| # | Original review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | One scheduled file; exact original upstream revision unavailable. |
| 2 | Curriculum alignment | Addressed | §1 prerequisites and downstream boundaries. |
| 3 | Project tree coverage | Conditional | Three available 59-file trees match; only current file generated; earlier 01–19 not inspected here. |
| 4 | Topic completeness | Addressed | §§1–8 cover exact project objective and required deliverables. |
| 5 | Technical accuracy | Bounded pass | Source checks and B01–B09; no exhaustive conformance. |
| 6 | Source verification | Conditional | §9 indexed authoritative excerpts; full multi-source verification pending. |
| 7 | Learning sequence | Addressed | Prerequisites → manual oracle → build → failure tests → independent exercise. |
| 8 | Beginner accessibility | Addressed | Definitions, manual arithmetic, steps and expected output. |
| 9 | Technical depth | Addressed | Metric grain, schema, parser, staging and reproducibility trade-offs. |
| 10 | Text and binary data accuracy | Bounded pass | B03/B07 byte and record-framing cases. |
| 11 | Character encoding accuracy | Bounded pass | Strict UTF-8, BOM and invalid byte tests B03/B07. |
| 12 | Data-volume calculation accuracy | Bounded pass | B02/B09 measured bytes and LF; §3 reconciliation. |
| 13 | Large-file inspection | Addressed | Bounded snapshots and previews; no large-file benchmark. |
| 14 | Grep accuracy | Bounded pass | B07 exact fixed diagnostic and canary grep. |
| 15 | Regular expression accuracy | Bounded pass | B03 timestamp and ID grammar and rejection cases. |
| 16 | Shell quoting accuracy | Bounded pass | B01–B09 syntax and quoted arguments. |
| 17 | Ripgrep accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 18 | Field-extraction accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 19 | Dataset combination accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 20 | Sorting accuracy | Addressed | jq group/unique and deterministic serialization; GNU sort owned upstream. |
| 21 | Locale-dependent behavior | Bounded pass | Fixed locale/timezone B01/B05. |
| 22 | Deduplication accuracy | Bounded pass | Repeated IDs and duplicate member distinctions B07/B08. |
| 23 | Character transformation | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 24 | Sed accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 25 | Safe file editing | Bounded pass | Private stage and no direct overwrite B05–B09. |
| 26 | AWK processing accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 27 | AWK transformation accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 28 | Aggregation accuracy | Bounded pass | Manual baseline, retry and independent arithmetic B02–B08. |
| 29 | Bulk-processing accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 30 | Filename-handling safety | Bounded pass | Restricted source names, path and link checks B09; arbitrary filenames owned upstream. |
| 31 | Stream splitting and formatting | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 32 | Binary inspection accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 34 | Base64 accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 35 | Line-ending normalization | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 36 | CSV and TSV accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 37 | Structured CSV parsing | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 38 | JSON format accuracy | Bounded pass | Strict parser and jq behavior B03/B04/B07. |
| 39 | Jq processing accuracy | Bounded pass | jq transformation matches manual and independent report B04/B06/B08. |
| 40 | JSONL processing accuracy | Bounded pass | Line-level strict parsing B03/B07. |
| 41 | YAML processing accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 42 | Yq implementation compatibility | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 43 | Compressed-stream processing | Bounded pass | Native gzip valid and three rejection cases B09; zstd extension pending. |
| 44 | Log-processing accuracy | Bounded pass | Timestamp, level, request grain and window B07/B08. |
| 45 | Data-validation accuracy | Bounded pass | 31 invalid fixture tests and resource boundaries. |
| 46 | Data-transformation correctness | Bounded pass | Report oracle and privacy checks; no event loss within contract. |
| 47 | Streaming and memory behavior | Addressed | §4 memory/cardinality model; no large benchmark. |
| 48 | Pipeline failure handling | Bounded pass | Five injected faults, PIPESTATUS, no partial publication. |
| 49 | Safe output publication | Bounded pass | Same-filesystem staging, rename, collision tests; crash/concurrency pending. |
| 50 | Idempotency and reproducibility | Bounded pass | Identical run preserves inode and bytes; stable manifest. |
| 51 | Large-data processing | Addressed | Bounded resource budget and algorithm trade-offs; external sorting owned upstream. |
| 52 | Data provenance accuracy | Bounded pass | Manifest and audit-to-bundle linkage B05/B06. |
| 53 | Data-integrity verification | Bounded pass | Independent report and trusted-reference hashes, with limits. |
| 54 | ETL project accuracy | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 55 | ML dataset profiling | Outside scope | Owned by corresponding earlier lesson/lab; not re-certified by this JSONL project. |
| 56 | AI inference log-analysis project | Bounded pass | Complete project reference implementation, tests, evidence and learner challenge. |
| 57 | Command and pipeline verification | Bounded pass | 9/9 syntax and execution; installed GNU tools. |
| 58 | Platform compatibility | Conditional | Single Linux environment; optional gzip absence path not executed. |
| 59 | Troubleshooting methodology | Addressed | §7 diagnostic table and safe recovery. |
| 60 | Evidence integrity | Addressed | §10 actual versus pending, manual oracle and estimates separated. |
| 61 | Practical applicability | Addressed | Synthetic inference service business problem and deliverables. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root, private directory, capped workload, no network. |
| 63 | Data protection | Bounded pass | Old report/inode, input digests and cleanup tests. |
| 64 | Security and privacy | Bounded pass | No real payloads; extra field rejected, canary absent; no privacy certification. |
| 65 | Redaction correctness | Addressed | No regex redaction claim; reject unknown fields; Lab 02 owns redaction. |
| 66 | Resource and cost awareness | Addressed | Resource budget and bounded tests; no hard quotas or billing measurement. |
| 67 | Laboratory coverage | Addressed | Reuse Labs 06–08; other laboratory coverage not re-certified. |
| 68 | Practical project coverage | Addressed | This project acceptance and reference implementation; other projects not re-reviewed. |
| 69 | Supporting document coverage | Conditional | Supporting documents not generated in this turn. |
| 70 | Prerequisite management | Addressed | §1 entry checks and upstream references. |
| 71 | Scope management | Addressed | No model training, billing or observability backend duplication. |
| 72 | Learning outcomes | Addressed | §1 outcomes, §5 gates. |
| 73 | Assessment coverage | Conditional | §§6,8 independent learner assessment pending. |
| 74 | Industry relevance | Addressed | Operational log analysis and ML/AI infrastructure relevance. |
| 75 | Structural consistency | Bounded pass | Exact filename and available tree alignment; earlier files preserved. |
| 76 | Objective fulfillment | Conditional | Reference candidate fulfills bounded project objective; learner and freeze pending. |

## 12. Finalization and freeze status

**Reviewed reference candidate, not unconditionally frozen.** The 76 criteria have been individually classified at this file's scope. The current artifact is internally consistent with the available roadmap, source prompt and dated Computer Fundamentals tree, with 59 Markdown entries. The exact original upstream revision `Computer_Fundamentals(2).md` is not available. Source coverage, cross-platform verification, full resource isolation, parser/codec conformance, real disk exhaustion, concurrent writer safety, abrupt termination, crash durability, authenticated provenance and optional Zstandard route are outstanding. The gzip-absent branch is untested. Learner independent implementation, live assessment, review by a separate reviewer and module supporting documents remain pending. Do not label the module frozen or the project mastered based on author execution. Preserve this candidate and previous files; update only with explicit authorization.

Design decisions made for this file: synthetic January 2026 UTC window, narrow LF-only/strict integer JSONL contract, full-batch rejection policy, fixed error-code vocabulary, bounded materialization, supplied Python oracle, optional gzip decoding, exact integer fraction pairs, single-writer one-file bundle, separate run audit, resource limits, acceptance and assessment rubric. These choices are educational implementations of the original roadmap, not universal production policies.
