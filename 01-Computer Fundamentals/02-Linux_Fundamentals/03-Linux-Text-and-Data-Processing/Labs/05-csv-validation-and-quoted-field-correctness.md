# Lab 05 — CSV validation and quoted-field correctness

**File:** `05-csv-validation-and-quoted-field-correctness.md`  
**Module:** `03-Linux-Text-and-Data-Processing/` → `Labs/`  
**Discipline / stage:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/`  
**Scheduled position:** 44/59 (fifth of eight numbered labs).  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Level:** Beginner reinforcement → independent reliability-aware practice.

## 1. Purpose and admission

Apply Lessons 26–27 and 34 to a real parser-aware workflow. The original roadmap specifies `id,name`, a quoted comma, doubled quotes, an embedded newline, malformed quoting, duplicate header, short row and leading-zero identifier. Project columns, validate uniqueness and row width, reconcile LF counts with logical records, document the selected parser's behavior, and preserve originals and a known-good prior result. Never use `cut` as a correct substitute for a CSV parser.

The normalized 59-file module tree (39 topics, eight labs, three projects, nine supporting documents, 12 child directories) agrees across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`. The exact `Computer_Fundamentals(2).md` revision named in the prompt remains unavailable. Lessons 26, 27 and 34 were reopened; earlier lesson bodies 01–19 are unavailable. This lab is not a rewrite of those lessons or a new module tree.

| Prerequisite | Entry diagnostic |
|---|---|
| Lesson 02 | Does `wc -l` count logical CSV rows? |
| Lesson 26 | Hand-parse `001,"Doe, Jane"` and `002,"A ""quote"""`. |
| Lesson 27 | Identify csvkit or Miller and explain the danger of type inference. |
| Lesson 34 | Differentiate valid syntax, required header, width and unique ID. |
| Lessons 36–39 | Explain stage statuses, candidate output, checksum and independent oracle. |
| Module 01/02 | Use quoting, redirection, private directories and non-root execution. |

If any diagnostic fails, revisit its owner. Estimated time: 15 min admission, 50 min guided, 25 min negative tests, 25 min native parser, 35 min independent, 15 min review = 165 min, excluding remediation. Native mastery requires one installed, authorized parser (csvkit or Miller); no installation is performed automatically. A supplied Python 3 standard-library checker provides bounded reference evidence, not a replacement for required native mastery and not a Python programming prerequisite. Work without real customer names, credentials or uploaded datasets. No network or paid compute is required for the reference route.

**Outcomes:** declare a dialect; hand-trace record boundaries; preserve quoted values and textual identifiers; reject malformed CSV and schema violations before transformation; verify projected rows against a separately authored oracle; record native parser version and observed failure modes; recover without modifying raw data; reproduce independently.

## 2. Mental model and contract

CSV serializes a table. A comma inside a quoted field is data rather than a delimiter; doubled quotes inside a quoted field represent one quote. LF inside quotes belongs to the field. RFC 4180 describes a common CRLF-based convention and is informational, not a guarantee of all software behavior [S1]. The lab explicitly admits LF or CRLF as record endings and permits an omitted final terminator. It preserves embedded LF/CRLF as field data. UTF-8 is a declared lab choice. No automatic dialect detection, trimming, repair, missing-value conversion or numeric coercion is allowed.

```text
UTF-8 bytes → quote/framing validation → CSV parser → header and row checks
                 |                          |              |
                 +--------------------------+--------------+→ reject
                                                          ↓
                         fixed projection (name,id) → parsed-value oracle
                                                          ↓
                                 original hash check → publish new result
```

| Rule | Acceptance policy |
|---|---|
| File scope | Known ordinary files in a private, stable, single-owner workspace; no symlinks |
| Input size | 1–65,536 bytes; at most 100 data records |
| Encoding | Strict UTF-8, no BOM or NUL; no bare CR; no control characters other than LF and CRLF |
| CSV dialect | Comma, double quote, doubled quote escape, no backslash escape, no skipinitialspace |
| Header | Exactly `id,name` (in that order), unique, case-sensitive |
| Rows | Exactly two fields; no blank records; 1–100 records |
| id | Exactly three ASCII digits, string, unique; `001` and `000` legal |
| name | 1–256 Unicode code points, not whitespace-only; preserve spaces, comma, quotes and line endings |
| Output | Header `name,id`; unchanged string values, original row order; no omissions or extra rows |
| Failure | Nonzero; do not publish; preserve known-good output and original bytes |

The checker also rejects Unicode C0 controls and DEL except CR/LF as declared. It is a restricted lab grammar, not a full RFC-conformance checker. It does not perform Unicode normalization, deduplicate names or interpret identity. CSV does not store an intrinsic string-vs-number schema; preserving the characters `001` and declaring them a string is the contract. Spreadsheet import can reinterpret these values or execute formula-like cells; do not open untrusted CSV in a spreadsheet. The lab is not a spreadsheet-export sanitizer.

### 2.1 Parser states (conceptual)

| State | Comma | Quote | Record terminator | Other character |
|---|---|---|---|---|
| Field start | Empty field | Enter quoted | End record | Enter unquoted |
| Unquoted | End field | Reject | End record | Continue field |
| Quoted | Literal comma | Tentatively close | Literal newline | Continue field |
| After closing quote | End field | Doubled quote; return to quoted | End record | Reject |

At EOF an open quoted field is invalid; a completed field/record can end without LF. Spaces after a closing quote are rejected by this grammar, while spaces within ordinary fields are data. The lexical guard below enforces those transitions before using the standard reader. `strict=True` alone is not proof of exact lexical conformance: some quote misuse in unquoted fields is accepted by CPython, as tested later. Do not build general CSV parsing with regex, `awk -F,` or repeated line splitting. [S1,S2]

## 3. Guided lab — setup and manual oracle

Use a fresh Bash subshell (ordinary non-root account). Execute B01–B09 in order (B10 is the separate independent answer-key test), retaining the same shell and working directory. Do not execute the native exercises until their admission conditions are met. In authoring verification each block was syntax-checked and the ordered sequence run under `nobody` with a clean environment; native branches were not run. Never use sudo, target a real file, or run arbitrary cleanup against an unspecified path. The workspace is created by `mktemp`, mode restricted by `umask`. Keep it for evidence; later remove only the exact owned directory through your normal file-management workflow. Max planned synthetic workload is well under 1 MiB; no large input trials. `timeout` limits individual reference commands but is not complete sandboxing.

### B01 — Create private workspace and guided fixtures

```bash
set -euo pipefail
export LC_ALL=C
umask 077
[[ $(id -u) != 0 ]] || { printf 'Use a non-root account\n' >&2; exit 1; }
for c in python3 wc cut cmp sha256sum mktemp ln timeout; do
    command -v "$c" >/dev/null || exit 1
done
lab=$(mktemp -d "${TMPDIR:-/tmp}/csv-lab.XXXXXXXX")
cd -- "$lab"
mkdir input expected scripts stage output evidence fixtures
cat > input/people.csv <<'CSV'
id,name
001,"Doe, Jane"
002,"A ""quote"""
003,"Line one
Line two"
004,Plain
CSV
cat > expected/input.json <<'JSON'
[["id","name"],["001","Doe, Jane"],["002","A \"quote\""],["003","Line one\nLine two"],["004","Plain"]]
JSON
cat > expected/project.json <<'JSON'
[["name","id"],["Doe, Jane","001"],["A \"quote\"","002"],["Line one\nLine two","003"],["Plain","004"]]
JSON
printf 'workspace ready\n'
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
workspace ready
```

Predict the result first. The following table is a manually authored value oracle, not derived from tool output. The two JSON arrays preserve field order and explicit string type; JSON's `\n` notation represents an actual LF inside one string, not two records.

| ID (string) | Name (display notation) | Name length (code points) |
|---|---|---:|
| `001` | `Doe, Jane` | 9 |
| `002` | `A "quote"` | 9 |
| `003` | `Line one\nLine two` | 17 |
| `004` | `Plain` | 5 |

There are four data records plus one header. The embedded LF makes six physical LF-terminated lines. All guided characters are ASCII; byte count includes delimiters, quotes and terminators. Hand calculation: header 8, first row 16, second row 18, third row 24, fourth row 10 = 76 bytes. Confirm independently using `wc`, and retain the original before any projection.

### B02 — Compare byte count, physical lines and naive splitting

```bash
printf 'bytes='; wc -c < input/people.csv
printf 'LF='; wc -l < input/people.csv
printf 'manual-data-records=4\n'
printf 'naive second field (demonstration of WRONG method):\n'
cut -d, -f2 input/people.csv
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
bytes=76
LF=6
manual-data-records=4
naive second field (demonstration of WRONG method):
name
"Doe
"A ""quote"""
"Line one
Line two"
Plain
```

`cut` succeeds but emits a truncated quoted name, retains serialization quotes rather than parsed data, and treats a continuation as a separate record. Never publish this output. `wc -l` counts LF bytes, not rows; subtracting one for the header gives 5, an overcount of 1 (25% relative error against 4 data rows). A missing final LF can cause undercounting in other data. Do not use `wc -l` as a general record-count oracle. [S1,S2,S8]

## 4. Supplied bounded reference helper

This helper is deliberately separate from native projection. It performs strict decoding, lexical state validation, CSV parsing, width and uniqueness checks. It uses an ordered list for the rows and a set for IDs. The 64 KiB and 100-row caps make full materialization suitable here; this does not establish constant memory for arbitrary datasets. `newline=''` semantics are preserved by using `io.StringIO(..., newline='')`, so the reader sees original newline sequences. The checker compares parsed values, not serialized quotes or line endings. Source and output headers differ by intentional order. The independent JSON fixtures are authored separately from its transform. It emits only fixed diagnostic labels and never prints invalid field data. Read the code as a supplied artifact; no Python coding assessment required.

### B03 — Install the reference checker in the workspace (local text only)

```bash
cat > scripts/csv_ref.py <<'PYREF'
import csv, io, json, re, sys
from pathlib import Path

class Rejected(Exception):
    pass

def need(condition, label):
    if not condition:
        raise Rejected(label)

def read_rows(filename, header):
    path = Path(filename)
    need(not path.is_symlink() and path.is_file(), 'file')
    with path.open('rb') as f:
        raw = f.read(65537)
    need(0 < len(raw) <= 65536, 'byte-limit')
    try:
        text = raw.decode('utf-8', errors='strict')
    except UnicodeDecodeError:
        raise Rejected('encoding')
    need(not text.startswith('\ufeff'), 'BOM')
    need(not any((ord(c) < 32 and c not in '\r\n') or ord(c) == 127
                 for c in text), 'control')
    need('\r' not in text.replace('\r\n', ''), 'bare-CR')
    # Lexical gate: CRLF treated as a single record boundary outside quotes.
    # Inside quotes both characters remain literal data in the real reader.
    state = 'start'
    i = 0
    while i < len(text):
        c = text[i]
        if c == '\r':
            c = '\n'
            i += 1
        if state == 'quoted':
            if c == '"':
                state = 'after'
        elif c in ',\n':
            state = 'start'
        elif state == 'after':
            need(c == '"', 'after-quote')
            state = 'quoted'
        elif c == '"':
            need(state == 'start', 'unquoted-quote')
            state = 'quoted'
        else:
            state = 'plain'
        i += 1
    need(state != 'quoted', 'unterminated-quote')
    csv.field_size_limit(65536)
    try:
        rows = list(csv.reader(io.StringIO(text, newline=''), delimiter=',',
                               quotechar='"', doublequote=True,
                               escapechar=None, skipinitialspace=False,
                               strict=True))
    except csv.Error:
        raise Rejected('parser')
    need(bool(rows) and rows[0] == header, 'header')
    need(1 <= len(rows)-1 <= 100, 'record-limit')
    ids = set()
    for row in rows[1:]:
        need(len(row) == 2, 'row-width')
        identifier, name = (row if header == ['id','name'] else row[::-1])
        need(re.fullmatch(r'[0-9]{3}', identifier) is not None, 'id-format')
        need(identifier not in ids, 'duplicate-id')
        ids.add(identifier)
        need(1 <= len(name) <= 256 and bool(name.strip()), 'name')
    return rows

def main():
    mode, filename = sys.argv[1:3]
    header = ['name','id'] if mode == 'check-output' else ['id','name']
    rows = read_rows(filename, header)
    if mode in ('check-input','check-output'):
        with open(sys.argv[3], encoding='utf-8') as f:
            expected = json.load(f)
        need(rows == expected, 'oracle-mismatch')
        print(f'verified rows={len(rows)-1}')
    elif mode == 'validate':
        print(f'valid rows={len(rows)-1}')
    elif mode == 'project':
        # Fixed LF serialization, minimal quoting. All fields remain strings.
        sys.stdout.reconfigure(encoding='utf-8', newline='')
        writer = csv.writer(sys.stdout, lineterminator='\n', doublequote=True)
        writer.writerows(row[::-1] for row in rows)
    else:
        raise Rejected('mode')

try:
    main()
except (Rejected, OSError, ValueError, IndexError) as exc:
    label = str(exc) if isinstance(exc, Rejected) else 'reference-error'
    print('REJECT ' + label, file=sys.stderr)
    sys.exit(65)
PYREF
printf 'checker ready\n'
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
checker ready
```

### B04 — Verify manual input and reference projection

```bash
timeout 5s python3 scripts/csv_ref.py check-input input/people.csv expected/input.json
timeout 5s python3 scripts/csv_ref.py project input/people.csv > stage/reference.csv
timeout 5s python3 scripts/csv_ref.py check-output stage/reference.csv expected/project.json
cat stage/reference.csv
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
verified rows=4
verified rows=4
name,id
"Doe, Jane",001
"A ""quote""",002
"Line one
Line two",003
Plain,004
```

The reference projection reverses the two field positions, demonstrating a real transformation while preserving both fields. The native tools should produce the same ordered string values, even if quoting or CRLF serialization differs. Do not compare raw CSV bytes when the output dialect is not fixed. To compare exact bytes, use a fixed writer, or compare separately normalized artifacts after validating both original outputs. This is not an instruction to normalize embedded line endings.

## 5. Fault fixtures and verification

The following synthetic fixtures target independent validation layers. Negative testing must assert the expected nonzero status and diagnostic, not just any failure. A missing dependency or timeout must not be counted as correct data rejection. The source hash ledger is generated after all fixtures are prepared and before processing or publication tests. All fixture paths are fixed and owned.

### B05 — Generate malformed and boundary fixtures; record baseline hashes

```bash
python3 - <<'PYFIX'
from pathlib import Path
p = Path('fixtures')
cases = {
 'empty': b'', 'header-only': b'id,name\n',
 'duplicate-header': b'id,id\n001,A\n', 'wrong-header': b'name,id\nA,001\n',
 'short': b'id,name\n001\n', 'long': b'id,name\n001,A,B\n',
 'unclosed': b'id,name\n001,"A\n', 'stray-quote': b'id,name\n001,A"B\n',
 'after-quote': b'id,name\n001,"A"x\n', 'duplicate-id': b'id,name\n001,A\n001,B\n',
 'numeric-id': b'id,name\n1,A\n', 'blank-name': b'id,name\n001,\n',
 'space-name': b'id,name\n001,   \n', 'blank-row': b'id,name\n001,A\n\n',
 'invalid-utf8': b'id,name\n001,\xff\n', 'bom': b'\xef\xbb\xbfid,name\n001,A\n',
 'nul': b'id,name\n001,A\x00B\n', 'bare-cr': b'id,name\r001,A\r',
 'name-over': b'id,name\n001,' + b'x'*257 + b'\n',
 'byte-over': b'x'*65537,
 'row-over': b'id,name\n' + b''.join(f'{n:03},A\n'.encode() for n in range(101)),
 'no-final': b'id,name\n000,Plain',
 'crlf': b'id,name\r\n001,"A\r\nB"\r\n',
 'unicode': 'id,name\n001,Ångström\n'.encode(),
 'name-max': b'id,name\n001,' + b'x'*256 + b'\n',
 'row-max': b'id,name\n' + b''.join(f'{n:03},A\n'.encode() for n in range(100)),
}
for name, data in cases.items():
    (p / (name+'.csv')).write_bytes(data)
PYFIX
sha256sum -- input/people.csv fixtures/*.csv expected/*.json > evidence/inputs.sha256
printf 'fixtures='; find fixtures -type f -name '*.csv' | wc -l
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
fixtures=26
```

### B06 — Reject invalid input, accept valid boundary cases

```bash
expect_reject() {
    local name=$1 label=$2 rc
    if timeout 5s python3 scripts/csv_ref.py validate "fixtures/$name.csv" \
         > stage/reject.stdout 2> stage/reject.stderr; then
        printf 'unexpected acceptance: %s\n' "$name" >&2; return 1
    else rc=$?; fi
    [[ $rc == 65 && ! -s stage/reject.stdout ]] || return 1
    printf 'REJECT %s\n' "$label" > stage/expected.stderr
    cmp -s stage/expected.stderr stage/reject.stderr
}
count=0
while read -r name label; do
    expect_reject "$name" "$label"
    count=$((count+1))
done <<'CASES'
empty byte-limit
header-only record-limit
duplicate-header header
wrong-header header
short row-width
long row-width
unclosed unterminated-quote
stray-quote unquoted-quote
after-quote after-quote
duplicate-id duplicate-id
numeric-id id-format
blank-name name
space-name name
blank-row row-width
invalid-utf8 encoding
bom BOM
nul control
bare-cr bare-CR
name-over name
byte-over byte-limit
row-over record-limit
CASES
printf 'invalid-rejected=%s\n' "$count"
for name in no-final crlf unicode name-max row-max; do
    printf '%s: ' "$name"
    timeout 5s python3 scripts/csv_ref.py validate "fixtures/$name.csv"
done
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
invalid-rejected=21
no-final: valid rows=1
crlf: valid rows=1
unicode: valid rows=1
name-max: valid rows=1
row-max: valid rows=100
```

### B07 — Probe strict parser limitations and embedded newline preservation

```bash
python3 - <<'PYPROBE'
import csv, io
from pathlib import Path
for name in ['stray-quote','unclosed']:
    with open('fixtures/'+name+'.csv', encoding='utf-8', newline='') as f:
        try:
            rows=list(csv.reader(f, strict=True))
            print(name+': reader accepted')
        except csv.Error:
            print(name+': reader rejected')
with open('fixtures/crlf.csv', encoding='utf-8', newline='') as f:
    rows=list(csv.reader(f, strict=True))
assert rows[1] == ['001','A\r\nB']
print('embedded CRLF preserved')
assert Path('fixtures/no-final.csv').read_bytes().count(b'\n') == 1
print('no-final: LF=1, logical records including header=2')
PYPROBE
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
stray-quote: reader accepted
unclosed: reader rejected
embedded CRLF preserved
no-final: LF=1, logical records including header=2
```

The strict reader's acceptance of a stray quote here is a measured CPython behavior, not a guarantee for other readers. A parser's exit status and syntactic tolerance do not replace the declared grammar. Duplicate column labels may be silently collapsed when building dictionaries; validate the raw header list first. A short row is not equivalent to a row with an empty last field. Reject both under this contract, with different reasons.

## 6. Native parser admission — choose one track (pending in authoring environment)

Both csvkit and Miller were absent at authoring time (`command -v csvcut`, `csvclean`, `mlr` unsuccessful). The following documentation-based commands are **not execution-tested** here. Do not mark native skill complete until you execute one track in an approved Linux environment and record exact version, help flags, exit statuses, stdout/stderr, parsed-value comparison and negative-case results. No installation is required for the reference exercises. Ask an administrator for an authorized tool rather than running unreviewed installation commands.

### Track A — csvkit 2.2 documentation

`csvcut` projects columns by name or index. Current docs explicitly warn that extra columns may be truncated; `csvclean` can report length mismatches or repair/drop rows, but repair is not authorized here. Do not reuse `-I` from a command that supports inference on one that does not. The roadmap's illustrative `csvcut -I` is conditional on installed help; the current `csvcut` docs do not list that option as a command-specific flag. Check supported common options and use explicit delimiter and quote settings. [S3–S5]

```bash
# Native exercise A (not part of the executed B-block suite).
# Run in the same private workspace only after csvcut/csvclean admission.
command -v csvcut && command -v csvclean
csvcut --version
csvcut --help
csvclean --help
# Confirm -d, -q, -e, -c are supported by installed csvcut.
timeout 5s python3 scripts/csv_ref.py check-input input/people.csv expected/input.json
timeout 5s csvcut -d ',' -q '"' -e utf-8 -c name,id input/people.csv > stage/native-a.csv
timeout 5s python3 scripts/csv_ref.py check-output stage/native-a.csv expected/project.json
```

Expected parsed-value check: `verified rows=4`. If the tool applies type conversion, null conversion, header normalization or incorrect order, the oracle must reject it. Do not assume option compatibility across versions; record and resolve before proceeding. If supported and needed, disable sniffing with `--snifflimit 0` and disable type inference with `--no-inference` only on utilities listing those options. Do not pass `--omit-error-rows`, `--join-short-rows` or `--fill-short-rows` to fix these fixtures.

Native error probe (run only against a synthetic short-row copy, not a real file):

```bash
if timeout 5s csvclean --length-mismatch fixtures/short.csv     > stage/native-a-short.csv 2> evidence/native-a-short.stderr; then
    printf 'csvclean status=0
'
else
    printf 'csvclean status=%s
' "$?"
fi
```

Documentation for csvkit 2.2 shows length mismatch reporting and nonzero status for reported errors. Verify locally; record whether any candidate bytes were emitted. Repeat with `long`, `unclosed`, `duplicate-header` and `duplicate-id` using the chosen parser in diagnostic mode, then verify the guard rejects them before any publication. Do not equate a native tool accepting a syntactically valid duplicate ID with correct schema acceptance.

### Track B — Miller 6.23.1 documentation

Use full CSV, not CSV-lite. `--infer-none` (`-S`) retains data as strings, and `cut -o -f name,id` sets output field order; `cut -f` alone follows input order. Disable user startup configuration with documented `--norc`; the example also uses a fresh isolated HOME. Verify the installed option before execution. No `-I`: in Miller it means in-place modification, which is prohibited. [S6,S7,S10]

```bash
# Native exercise B (not part of the executed B-block suite).
command -v mlr
mlr --version
mlr --help
mlr cut --help
mkdir -p stage/mlr-home
timeout 5s python3 scripts/csv_ref.py check-input input/people.csv expected/input.json
HOME="$lab/stage/mlr-home" timeout 5s mlr --norc --csv --infer-none     cut -o -f name,id input/people.csv > stage/native-b.csv
timeout 5s python3 scripts/csv_ref.py check-output stage/native-b.csv expected/project.json
```

Expected parsed-value check: `verified rows=4`. If `--infer-none` is not available, read version-matched help; do not guess. Do not enable ragged input, lazy quotes, trimming or automatic repair. Probe the same five malformed/semantic fixtures using the same native parser in diagnostic mode:

```bash
for name in short long unclosed duplicate-header duplicate-id; do
    if HOME="$lab/stage/mlr-home" timeout 5s mlr --norc --csv --infer-none         cut -o -f name,id "fixtures/$name.csv" > "stage/native-b-$name.csv"         2> "evidence/native-b-$name.stderr"; then
        rc=0
    else rc=$?; fi
    printf '%s status=%s
' "$name" "$rc"
done
```

Expected result is a ledger of observations, not a preclaimed exact status vector. Any timeout is a tooling failure, not valid rejection. Native results must be interpreted alongside the contract, and none of the negative candidates may be published. Record if a malformed record is silently padded, truncated, accepted, or produces partial bytes. This probes native differences rather than asserting behavior that has not been run here.

After the selected native command completes successfully and every parsed-value check passes, recheck `sha256sum -c --status evidence/inputs.sha256` before publication. In the same private workspace, use `ln -T -- stage/native-a.csv output/native-a.csv` (or the corresponding `native-b.csv` paths for Miller) only for that verified candidate. Record output hash; never reuse an old candidate after an unsuccessful command. Repeat in a new staging filename, not by modifying the inode linked into output. Preserve the first publication and verify the second candidate semantically. These native publication steps are pending.

If neither parser is present, retain the manual oracle, the reference check evidence and mark **native parser / learner mastery pending**. Continue the bounded reference path; never label it as csvkit or Miller execution.

## 7. Safe publication and independent fault checks

Only a validated reference or admitted native candidate may be published. The guided reference is explicitly labeled `reference.csv`; native output must receive its own name and evidence. The fixed private output directory uses same-filesystem hard-link creation (`ln -T`), which refuses an existing path, followed by removal of the stage name if desired. This is single-file no-clobber publication, not a claim of crash durability, multi-file atomicity or safe concurrent writers. In this lab keep the candidate as evidence and do not modify its inode after publication. [S9]

The tests below deliberately alter candidate copies without touching the original input or published file. A successful projection that loses a name or changes ID must not pass the oracle.

### B08 — Publish verified reference; reject corrupted candidates

```bash
timeout 5s python3 scripts/csv_ref.py check-output stage/reference.csv expected/project.json
ln -T -- stage/reference.csv output/reference.csv
sha256sum -- output/reference.csv > evidence/known-good.sha256
python3 - <<'PYBAD'
from pathlib import Path
base=Path('stage/reference.csv').read_bytes()
for label,data in {
 'lost': base.replace(b'Plain,004\n',b''),
 'changed-id': base.replace(b',001\n',b',005\n'),
 'changed-name': base.replace(b'Doe, Jane',b'Doe Jane'),
 'reordered': b'name,id\nPlain,004\n'+base.split(b'\n',1)[1].replace(b'Plain,004\n',b''),
 'extra': base+b'Extra,005\n',
}.items():
    Path('stage/'+label+'.csv').write_bytes(data)
PYBAD
for name in lost changed-id changed-name reordered extra; do
    if timeout 5s python3 scripts/csv_ref.py check-output "stage/$name.csv" expected/project.json \
       > stage/fault.stdout 2> stage/fault.stderr; then exit 1
    else rc=$?; fi
    [[ $rc == 65 && ! -s stage/fault.stdout ]]
    printf 'REJECT oracle-mismatch\n' > stage/expected.stderr
    cmp -s stage/expected.stderr stage/fault.stderr
    printf '%s rejected\n' "$name"
done
if ln -T -- stage/changed-id.csv output/reference.csv 2> stage/collision.stderr; then exit 1; fi
sha256sum -c --status evidence/known-good.sha256
sha256sum -c --status evidence/inputs.sha256
printf 'collision rejected; published output and originals unchanged\n'
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
verified rows=4
lost rejected
changed-id rejected
changed-name rejected
reordered rejected
extra rejected
collision rejected; published output and originals unchanged
```

### B09 — Repeat and reconcile the output contract

```bash
timeout 5s python3 scripts/csv_ref.py project input/people.csv > stage/repeat.csv
cmp -s stage/repeat.csv output/reference.csv
timeout 5s python3 scripts/csv_ref.py check-output output/reference.csv expected/project.json
sha256sum -c --status evidence/inputs.sha256
printf 'identical repeat; baseline verified\n'
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
verified rows=4
identical repeat; baseline verified
```

## 8. Independent exercise (do before reading answer key)

Use a fresh private lab workspace or the owned `independent/` subtree below. You may reuse the supplied checker, but independently predict logical rows, fields, LF count, ID semantics, projection order and rejection reasons before execution. Choose one native parser if available. Do not copy the guided expected values. The reference answer key is intentionally separated. Create the following corpus:

```text
id,name
007,"Rao, Sam"
008,"She said ""hi"""
009,"north
south"
000,Zero
```

Tasks:

1. Specify the dialect and string ID policy. Calculate bytes, LF count, data records and total fields manually. State why `cut` is incorrect.
2. Write the independent expected input and `name,id` projection as JSON arrays with string IDs. Compare parser values, not visual alignment.
3. Use a chosen native parser to project columns, or record native unavailable and run only the reference path. Verify actual output against the oracle; no mutation of input.
4. Make separate malformed copies: duplicate `007`, short row, unclosed quote, wrong header, invalid ID. Predict the validation layer and reason for each.
5. Create a valid-but-wrong projected result that swaps two rows. Show it fails the exact value oracle even if count and schema pass. Prove previous published output unchanged with hashes; demonstrate collision refusal.
6. Rerun and compare normalized content or fixed writer bytes, record versions/statuses, and explain at least three limitations. Do not mark learner mastery merely from authoring tests.

### Independent answer key (reveal after predictions)

| Metric | Expected |
|---|---:|
| Bytes | 72 |
| LF count | 6 |
| Data records | 4 |
| Logical records including header | 5 |
| Data fields | 8 |
| Unique ID strings | 4 |

Expected projected data: `Rao, Sam` / `007`, `She said "hi"` / `008`, `north\nsouth` / `009`, `Zero` / `000`. The five invalid cases must fail for `duplicate-id`, `row-width`, `unterminated-quote`, `header`, `id-format` respectively. The reordered candidate must fail `oracle-mismatch`. The independently tested answer-key block is provided below for reproducibility, not for copying before attempting the task.

### B10 — Independent answer-key reference verification (after attempting)

```bash
mkdir independent
cat > independent/input.csv <<'CSV'
id,name
007,"Rao, Sam"
008,"She said ""hi"""
009,"north
south"
000,Zero
CSV
cat > independent/expected.json <<'JSON'
[["name","id"],["Rao, Sam","007"],["She said \"hi\"","008"],["north\nsouth","009"],["Zero","000"]]
JSON
sha256sum -- independent/input.csv independent/expected.json > evidence/independent.sha256
printf 'independent bytes='; wc -c < independent/input.csv
printf 'independent LF='; wc -l < independent/input.csv
timeout 5s python3 scripts/csv_ref.py project independent/input.csv > independent/candidate.csv
timeout 5s python3 scripts/csv_ref.py check-output independent/candidate.csv independent/expected.json
ln -T -- independent/candidate.csv independent/published.csv
sha256sum -- independent/published.csv > evidence/independent-good.sha256
python3 - <<'PYIND'
from pathlib import Path
p=Path('independent')
for name,data in {
 'duplicate': b'id,name\n007,A\n007,B\n',
 'short': b'id,name\n007\n',
 'unclosed': b'id,name\n007,"A\n',
 'header': b'id,id\n007,A\n',
 'id': b'id,name\n7,A\n',
 'reordered': b'name,id\nZero,000\n"Rao, Sam",007\n"She said ""hi""",008\n"north\nsouth",009\n',
}.items():
    (p/(name+'.csv')).write_bytes(data)
PYIND
while read -r name label; do
    if timeout 5s python3 scripts/csv_ref.py validate "independent/$name.csv" > stage/ind.stdout 2> stage/ind.stderr; then exit 1
    else rc=$?; fi
    [[ $rc == 65 && ! -s stage/ind.stdout ]]
    printf 'REJECT %s\n' "$label" > stage/expected.stderr
    cmp -s stage/expected.stderr stage/ind.stderr
done <<'CASES'
duplicate duplicate-id
short row-width
unclosed unterminated-quote
header header
id id-format
CASES
if timeout 5s python3 scripts/csv_ref.py check-output independent/reordered.csv independent/expected.json > stage/ind.stdout 2> stage/ind.stderr; then exit 1
else rc=$?; fi
[[ $rc == 65 && ! -s stage/ind.stdout ]]
printf 'REJECT oracle-mismatch\n' > stage/expected.stderr
cmp -s stage/expected.stderr stage/ind.stderr
if ln -T -- independent/reordered.csv independent/published.csv 2> stage/ind-collision.stderr; then exit 1; fi
sha256sum -c --status evidence/independent.sha256
sha256sum -c --status evidence/independent-good.sha256
sha256sum -c --status evidence/inputs.sha256
printf 'independent: 5 invalid, 1 wrong output, collision rejected; originals unchanged\n'
```

Expected stdout (exact for the reference environment unless marked otherwise):

```text
independent bytes=72
independent LF=6
verified rows=4
independent: 5 invalid, 1 wrong output, collision rejected; originals unchanged
```

## 9. Troubleshooting and production relevance

| Symptom | Diagnose first | Safe recovery |
|---|---|---|
| Number of LF exceeds row count | Quoted newlines; inspect parsed row count | Use a parser, not `wc -l` minus header |
| Output ID becomes `1` | Inference or downstream spreadsheet conversion | Recheck explicit string policy and exact oracle; never restore zeros by guess |
| Header missing or duplicated | Read header as ordered list | Reject input, correct upstream contract |
| Parser accepts a ragged row | Default padding/truncation or lenient grammar | Validate before projection; do not silently repair |
| Unexpected CR/LF differences | Serialization vs field-data change | Compare parsed values first; distinguish record endings and embedded newlines |
| Valid-looking partial output | Process stopped early or pipeline error | Check full status, reject staged bytes |
| Checksum mismatch | Input or previous output changed | Stop, retain evidence, do not regenerate trusted baseline |
| Missing utility | Check `command -v` and version | Use reference exercise; native mastery stays pending |
| Output collision | Existing destination or symlink | Do not force overwrite; use a new authorized path |

Industry applications: data engineers ingest vendor exports with inconsistent dialects; ML engineers must preserve identifier strings when joining labels; AI engineers may export evaluation datasets with multiline prompts and quoted text. Losing one quote or identifier can silently change label alignment or evaluation counts. Keep raw data immutable; define parse and semantic contracts at ingestion; maintain independent tests. For very large files, replace bounded full materialization with reviewed streaming and external uniqueness checks; distributed processing belongs to the Data Engineering roadmap. Production ingest additionally needs authenticated provenance, access controls, resource isolation, concurrency controls, failure recovery and privacy review. Do not treat this toy contract as a universal parser or certified pipeline.

## 10. Evidence and mastery assessment

Record in an owned evidence file (do not copy sensitive contents from real inputs):

| Evidence item | Learner entry |
|---|---|
| Environment, date, utility version and config | ___ |
| Contract and manually predicted values | ___ |
| Input/output SHA-256 and record counts | ___ |
| Native parser path / reason unavailable | ___ |
| Exact command, exit status, diagnostic for each rejection | ___ |
| Independent corpus and pre-run oracle | ___ |
| Wrong-output and destination collision tests | ___ |
| Rerun equality and prior-report integrity | ___ |
| Known limitations and remediation | ___ |

| Assessment category | Points | Required evidence |
|---|---:|---|
| Prerequisite understanding and dialect | 15 | Correct hand trace and LF vs row explanation |
| Native parser configuration and execution | 20 | One admitted parser, version, valid projection, native diagnostics |
| Strict validation | 20 | Width, header, uniqueness, quoting, encoding and boundary negatives |
| Independent output oracle | 20 | Correct projected values and rejection of wrong result |
| Failure safety and integrity | 15 | Input hashes, prior output preservation, status and collision check |
| Independent explanation and reproducibility | 10 | New corpus, rerun, limitations |

Pass threshold (author-designed): 80/100 plus mandatory gates: native parser actually run, no raw input changes, all required rejection tests verified, no publication of incorrect output, independent corpus completed without copying answer. Missing native tool = incomplete mastery even if reference exercises pass. Remediate and repeat with new fixtures. Authoring review is not learner assessment.

### Review questions (answer after practice)

1. Why is `001` not necessarily the number 1? **Answer:** it is a three-character identifier under the schema; conversion loses identity representation.
2. Why can `csvcut` produce valid output from invalid input? **Answer:** projection may omit extra fields; prevalidate complete input, not only selected columns.
3. Why compare arrays of parsed strings rather than CSV bytes? **Answer:** different legal quoting and record terminators can serialize equal values; preserve embedded newlines as values.
4. Why does parser success not establish uniqueness? **Answer:** parser handles grammar, not application identity constraints.
5. Why can't a checksum detect an incorrect but unchanged transformation? **Answer:** byte integrity is distinct from semantic correctness; compare a trusted oracle.
6. What is the recovery procedure after a late failure? **Answer:** retain old verified report, reject candidate, inspect status and contract, rerun into new staging, verify before publishing.

## 11. Technical source register and evidence scope

References consulted on this turn (documentation, not proof of installed behavior):

| ID | Authority and URL | Scope |
|---|---|---|
| S1 | RFC Editor, [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html) | Common quoting/record conventions; informational |
| S2 | Python, [3.13 csv library](https://docs.python.org/3.13/library/csv.html) | Reader, writer, newline handling, dialect, strict flag |
| S3 | csvkit, [csvcut 2.2](https://csvkit.readthedocs.io/en/latest/scripts/csvcut.html) | Projection order, extra-field truncation |
| S4 | csvkit, [common arguments](https://csvkit.readthedocs.io/en/latest/common_arguments.html) | Explicit format, option support varies |
| S5 | csvkit, [csvclean 2.2](https://csvkit.readthedocs.io/en/latest/scripts/csvclean.html) | Length checks, error reporting and repair options |
| S6 | Miller, [6.23.1 flags](https://miller.readthedocs.io/en/6.23.1/reference-main-flag-list/index.html) | `--infer-none` and version-specific flags |
| S7 | Miller, [6.23.1 verbs](https://miller.readthedocs.io/en/6.23.1/reference-verbs/) | `cut -o` field order |
| S8 | GNU Coreutils 9.7 local `wc --help`, `cut --help` and executed examples | Byte/LF counts and delimiter extraction |
| S9 | GNU Coreutils 9.7 local `ln --help`, `sha256sum --help`; GNU Diffutils `cmp` execution | No-overwrite publication and checksums |
| S10 | Miller, [6.23.1 manual](https://miller.readthedocs.io/en/6.23.1/manpage/) | Startup configuration and in-place mode |

The local environment is Debian GNU/Linux 13.3, Bash 5.2.37, CPython 3.13.5, GNU Coreutils 9.7. Native optional parsers unavailable; their documentation-based commands are pending. No comprehensive external conformance suite or cross-platform trials. Original upstream tree revision remains unavailable. The input fixtures, strict validation dialect, row and byte caps, reference helper, publication mechanism, independent answer key and assessment are author-designed extensions of the roadmap's lab scope.


## 12. Authoring verification and correction record

| Actual verification | Result |
|---|---|
| Ordered reference B01–B10, non-root, clean environment | 10/10 exit success and exact expected stdout on corrected run |
| Bash syntax checks, all fenced Bash blocks | 14/14 (10 runnable reference blocks, 4 native documentation examples) |
| Guided invalid fixtures | 21/21 expected status 65 and exact reason; no stdout |
| Valid boundary fixtures | 5/5 accepted (no final LF, CRLF, UTF-8, max name length, max row count) |
| Guided wrong-output candidates | 5/5 rejected with oracle-mismatch |
| Independent input negatives | 5/5 rejected with expected reason |
| Independent wrong-output candidate | 1/1 rejected |
| Publication collisions | 2/2 refused (guided and independent) |
| Guided input/fixture/oracle checksums | 29/29 verified |
| Independent input/oracle checksums | 2/2 verified |
| Published output checksums | 2/2 verified after collision and failure cases |
| Guided repeat | Byte-identical to the fixed reference serialization |
| Native csvkit and Miller commands | 4 fenced blocks syntax checked only; execution pending |
| Prior generated Markdown files | 24/24 SHA-256 unchanged |

The initial execution passed all commands but revealed two documentation errors: guided bytes predicted 75 instead of 76 (the doubled-quote row was 18, not 17 bytes); independent bytes predicted 74 instead of 72 (8 + 15 + 22 + 18 + 9 = 72). Corrected the totals, expected stdout and explanation, then repeated the entire 10-block suite in a fresh non-root workspace. All ten exact stdout comparisons passed. Rechecked all 14 Bash blocks, including the documented native exercises, for syntax; this does not prove native command semantics. No csvkit or Miller was installed or executed. Reviewed native flag selection against version-specific documentation, including the Miller field-order flag and startup configuration, and retained version admission and oracle checks. Full RFC conformance, hard limits on all process resources, crash recovery and cross-platform behavior are not claimed.

## 13. Mandatory review register — file-specific application

The original prompt defines 76 module-wide review criteria. Each is retained verbatim by label below, but evaluated only for Lab 05. “Outside scope” means owned by another scheduled file, not module-wide completion; “conditional” means verification or learner work remains outstanding. Bounded pass refers only to documented tests and assumptions. No review row implies the original module is frozen.

| # | Original review criterion | File-specific result and evidence |
|---:|---|---|
| 1 | Instruction compliance | Conditional — current lab only; native and upstream revision gates remain. |
| 2 | Curriculum alignment | Bounded pass — section 1, exact curriculum placement. |
| 3 | Project tree coverage | Bounded pass — all three available tree inventories agree; not all contents reviewed. |
| 4 | Topic completeness | Conditional — all specified fixtures and tasks included; native execution pending. |
| 5 | Technical accuracy | Bounded pass — sections 2–8, corrected reference tests. |
| 6 | Source verification | Conditional — S1–S10; native documentation verified, live tests pending. |
| 7 | Learning sequence | Addressed — prerequisites, hand trace, guided, native, independent, assessment. |
| 8 | Beginner accessibility | Addressed — state table, oracle, diagnostic and supplied helper. |
| 9 | Technical depth | Addressed — grammar, parser differences, semantic checks and limitations. |
| 10 | Text and binary data accuracy | Bounded pass — B02, B07; physical lines vs logical records. |
| 11 | Character encoding accuracy | Bounded pass — UTF-8, invalid encoding, BOM and Unicode boundary cases. |
| 12 | Data-volume calculation accuracy | Bounded pass — corrected B02/B10 and manual counts. |
| 13 | Large-file inspection | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 14 | Grep accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 15 | Regular expression accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 16 | Shell quoting accuracy | Bounded pass — quoted paths and here-docs in B01–B10. |
| 17 | Ripgrep accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 18 | Field-extraction accuracy | Bounded pass — B02 proves cut cannot parse CSV. |
| 19 | Dataset combination accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 20 | Sorting accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 21 | Locale-dependent behavior | Addressed — explicit C locale and UTF-8 decode; no locale-dependent inference. |
| 22 | Deduplication accuracy | Addressed — duplicate ID rejected, no arbitrary deduplication. |
| 23 | Character transformation | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 24 | Sed accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 25 | Safe file editing | Bounded pass — no in-place editing; collision and hash checks. |
| 26 | AWK processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 27 | AWK transformation accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 28 | Aggregation accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 29 | Bulk-processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 30 | Filename-handling safety | Addressed — fixed private paths, quoted arguments; unusual names owned by Lab 04. |
| 31 | Stream splitting and formatting | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 32 | Binary inspection accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 33 | Encoding-conversion accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 34 | Base64 accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 35 | Line-ending normalization | Bounded pass — CRLF preserved; no blind normalization. |
| 36 | CSV and TSV accuracy | Bounded pass — quoted commas, doubled quotes, multiline and width; TSV owned by Lesson 26. |
| 37 | Structured CSV parsing | Conditional — reference checker tested; csvkit/Miller documentation-only. |
| 38 | JSON format accuracy | Addressed — JSON arrays used as typed, ordered manual oracle; full JSON owned by Lesson 28. |
| 39 | Jq processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 40 | JSONL processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 41 | YAML processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 42 | Yq implementation compatibility | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 43 | Compressed-stream processing | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 44 | Log-processing accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 45 | Data-validation accuracy | Bounded pass — B05–B07, B10 invalid fixture and boundary checks. |
| 46 | Data-transformation correctness | Bounded pass — B04/B08/B09/B10, exact parsed-value comparison. |
| 47 | Streaming and memory behavior | Addressed — bounded full materialization, no constant-memory claim. |
| 48 | Pipeline failure handling | Bounded pass — explicit status checks and rejected candidates; SIGPIPE owned by Lesson 36. |
| 49 | Safe output publication | Bounded pass — same-filesystem new-path link and collision; no crash guarantee. |
| 50 | Idempotency and reproducibility | Bounded pass — guided repeat, fixed serialization and original hash check. |
| 51 | Large-data processing | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 52 | Data provenance accuracy | Addressed — versions/config, record counts and hash evidence; full manifests owned by Lesson 39. |
| 53 | Data-integrity verification | Bounded pass — original hashes and independent semantic oracle distinguished. |
| 54 | ETL project accuracy | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 55 | ML dataset profiling | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 56 | AI inference log-analysis project | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 57 | Command and pipeline verification | Conditional — 10/10 exact runnable outputs; 14/14 syntax; native commands pending. |
| 58 | Platform compatibility | Conditional — Debian/GNU/Bash/Python scope stated, other platforms not tested. |
| 59 | Troubleshooting methodology | Addressed — section 9 recovery and diagnostics. |
| 60 | Evidence integrity | Bounded pass — section 12 separates observations, predictions, documentation and pending work. |
| 61 | Practical applicability | Addressed — data ingestion, ML identifier and evaluation records. |
| 62 | Practical safety and accessibility | Conditional — non-root synthetic workspace; native tool needed for mastery. |
| 63 | Data protection | Bounded pass — hashes and collision tests, no raw-file mutation. |
| 64 | Security and privacy | Addressed — synthetic names only, fixed paths, no real data; spreadsheet and race limitations. |
| 65 | Redaction correctness | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 66 | Resource and cost awareness | Addressed — 64 KiB/100 rows, timeout, no paid compute; full isolation pending. |
| 67 | Laboratory coverage | Conditional — Lab 05 guided and independent requirements covered, native and learner gates pending. |
| 68 | Practical project coverage | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 69 | Supporting document coverage | Outside scope — retained in its original lesson, lab or project owner; no completion claimed. |
| 70 | Prerequisite management | Addressed — Lesson 26–27/34 admission and later project reuse. |
| 71 | Scope management | Addressed — scope restricted to CSV lab, no redundant roadmap. |
| 72 | Learning outcomes | Addressed — section 1 outcomes. |
| 73 | Assessment coverage | Conditional — rubric and independent answer key verified, learner mastery pending. |
| 74 | Industry relevance | Addressed — production intake, label alignment and evaluation data. |
| 75 | Structural consistency | Bounded pass — exact filename and parent tree preserved. |
| 76 | Objective fulfillment | Conditional — reference workflow verified; native mastery and freeze outstanding. |

## 14. Finalization and freeze requirements

**Status: reviewed candidate; unconditional freeze withheld.** Only this scheduled Markdown file is generated. Before unconditional approval: execute at least one authorized native parser against valid and malformed fixtures; record version-matched flags, status and partial-output behavior; independently verify leading-zero preservation and parsed values; complete native and learner independent assessment; reconcile the unavailable exact upstream revision and earlier unseen lesson contents; run platform-specific checks wherever deployment is intended. Comprehensive CSV conformance, complete resource isolation, adversarial/concurrent path mutation, abrupt termination and crash durability remain untested. No previous freeze blocker is silently cleared.

Next scheduled file (45/59): `Labs/06-json-and-jsonl-transformation-with-jq.md`. Do not begin that file within this lab.
