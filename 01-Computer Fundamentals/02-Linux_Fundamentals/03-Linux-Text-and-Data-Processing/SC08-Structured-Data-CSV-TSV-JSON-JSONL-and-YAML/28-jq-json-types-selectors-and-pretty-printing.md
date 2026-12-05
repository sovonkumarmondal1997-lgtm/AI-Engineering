# 28 — jq JSON Types, Selectors and Pretty-Printing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `28-jq-json-types-selectors-and-pretty-printing.md`  
**Scheduled position:** 28/59 (28th of 39 numbered lessons)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 2–3 hours plus independent practice (estimate).

## 1. Curriculum context and learning contract

This lesson expands the exact File 28 entry of `03-Linux-Text-and-Data-Processing(2).md`, following the research, safety, progression and review requirements of `Pasted text(20261204-222516).txt`. Both attachments and the available `Computer_Fundamentals(20261204-222049).md` have identical target subtrees after removal of parent indentation: 59 Markdown files and 12 directories. The exact older `Computer_Fundamentals(2).md` revision named in the prompt is unavailable. Structural equivalence of the target does not establish verification of all upstream lesson bodies or mastery. The original tree is not changed.

```text
03-Linux-Text-and-Data-Processing/
└── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
    ├── 26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md
    ├── 27-csvkit-or-miller-for-structured-csv-processing.md
    ├── 28-jq-json-types-selectors-and-pretty-printing.md  <-- current
    ├── 29-jq-filter-map-select-and-object-construction.md
    ├── 30-jq-grouping-aggregation-and-jsonl-processing.md
    └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Prerequisites and ownership

| Reuse | Entry diagnostic |
|---|---|
| Stage 0 data representation, filesystems, processes and memory | Distinguish UTF-8 bytes, characters, logical records, memory and storage. |
| Module 00 lab admission; Module 01 shell and streams | Explain single quotes, stdin/stdout/stderr, redirection, exit status and `pipefail`. |
| Module 02 file integrity | Explain how a trusted SHA-256 reference detects byte changes. |
| Files 01–03, 08, 15–17, 20–27 | Explain why a line is not always a record; why delimiter splitting cannot parse quoted content; identify encoding and framing issues. |

If a diagnostic fails, revisit its owner. Here learn JSON, selectors, type/presence inspection and serialization; File 29 owns transformation with `map`, `select`, object construction and safe parameterization; File 30 owns grouping and JSONL framing; File 31 owns YAML. File 34 expands validation, Files 35–39 reliability, and Lab 06 and Project 03 reuse these skills. No Python programming, JavaScript, SQL or ML knowledge is required. A supplied Python helper is only an optional-in-theory, required-for-this-project verification aid, not a new programming lesson. No advanced JSON Schema, service integration or distributed processing is taught here.

### 1.2 Learning outcomes

After this lesson you should independently be able to:

- Describe all six JSON value types, nested structure, legal strings/numbers, object names and array order.
- Choose jq to inspect JSON rather than grep, sed, cut or basic AWK field splitting.
- Predict selector results including missing keys, explicit null, false, zero and empty string.
- Select correct output format (pretty, compact, raw, ASCII-escaped, sorted keys) without changing the original file.
- Distinguish parser acceptance, one-document framing, schema validity and verified semantic equality.
- Capture jq exit status, reject malformed inputs and preserve previous outputs.

Progression: theory → predict simple values → execute examples → diagnose edge cases → build a bounded configuration-intake report → independent practice and mastery.

## 2. JSON foundations: what and why

JSON (JavaScript Object Notation) is a textual interchange format. It is not JavaScript code, an executable program, a database, encryption or a schema by itself. APIs, application configuration, service responses, ML metadata and AI inference events often use JSON because nested values can be expressed explicitly. Unlike CSV, which is normally tabular and needs a dialect and field-type contract, JSON includes nested structure and explicit value types. [S1, S2]

| Type | Example | Meaning |
|---|---|---|
| object | `{"id":"001","enabled":false}` | Named members; names are strings. |
| array | `["cpu","gpu"]` | Ordered sequence; index starts at zero in jq. |
| string | `"001"` | Text, not a number; preserves leading zeros. |
| number | `12`, `-2.5`, `1e3` | Decimal numeral syntax; precision is implementation-dependent. |
| boolean | `true`, `false` | Logical values, not quoted text. |
| null | `null` | Explicit null value; application decides its meaning. |

A top-level value may be any of these six types. A particular API may restrict the top-level value to an object or array. Arrays can contain mixed types; object ordering is not a semantic ordering contract, while array ordering matters. Empty object `{}`, empty array `[]`, empty string `""`, null, false and zero are distinct. An absent property is not a seventh JSON value: it means no member with that name exists. [S1]

### 2.1 Syntax and interoperability

A small nested document:

```json
{
  "id": "001",
  "enabled": false,
  "retries": 0,
  "value": null,
  "model": {"name": "demo", "tags": ["cpu", "test"]},
  "build-version": "1.0",
  "label": "A\nB"
}
```

- Double quotes delimit strings and names; colon associates a name with a value; comma separates siblings. Square brackets enclose arrays; braces enclose objects.
- Whitespace outside strings (space, tab, LF, CR) can separate tokens. Inside strings whitespace is data. Escape `\"` for a quote, `\\` for a backslash, `\n` for newline, `\t` for tab and `\uXXXX` for a Unicode code unit. A supplementary character can be represented by a valid surrogate pair.
- `{"x":1,}` (trailing comma), `{'x':1}` (single quotes), `{x:1}` (unquoted name), comments, `01` (leading zero), `NaN` and `Infinity` are not standard JSON syntax. `"01"` is legal string text. A parser extension is not a change to the standard.
- Duplicate names are an interoperability hazard; RFC 8259 recommends unique names and describes divergent receiver behavior. The project below rejects duplicates as a stronger local policy. [S1, S2]
- For interoperable interchange use UTF-8; generators should not add a BOM to networked JSON. Avoid unpaired surrogates and do not assume every parser rejects malformed encoding. See Files 23 and 25.
- JSON number syntax does not guarantee exact integer or decimal arithmetic across implementations. The common exact-integer interoperability interval is from −(2^53−1) to +(2^53−1). Prefer strings for IDs; for numerical work define ranges, precision and units. [S1, S2]

### 2.2 How parsing and selectors work

```text
UTF-8 bytes  --> lexical recognition --> nested values --> jq filter
                   strings, numbers     object/array     .model.tags[0]
                   punctuation, etc.    scalar values          |
                             |                              result value
                      syntax diagnostic                         |
                                              serializer (JSON or raw text)
                                                               |
                                                      stdout / staged file
```

This is a conceptual model, not a source-code-level description of jq internals. A parser must distinguish syntax punctuation from punctuation inside a quoted string; nested arrays/objects require retaining structure. For a normal jq invocation, each input value is parsed and supplied to the filter; a filter may produce zero, one or many results. Parsing one large value can consume memory beyond its raw byte size. `-s` collects all input values into an array, so it is deliberately bounded in this lesson. A pipe alone does not ensure constant memory. File 30 introduces JSONL, File 35 explores memory and File 36 explores failures. [S3, S4]

Trace `.model.tags[0]`: start at the root object → find `model` → find `tags` in that object → choose element 0 in the array → output the JSON string `"cpu"`. A dot between names is path syntax, not a literal dot in a name. For unusual names use bracket notation.

## 3. Lab admission and synthetic fixtures

Use an authorized ordinary-user Linux VM, guest-native WSL filesystem or unprivileged container/private local workspace; never real production logs, API tokens or private customer data. Check `id -u`, `pwd -P`, `df -h .`, `df -i .`, available RAM, `command -v jq` and `jq --version`. Use installed distro jq and matching docs; no installation is required here. If jq is missing, obtain it only from a trusted distro repository in an authorized lab, or do the manual predictions and mark live mastery pending. [S5] The reference environment is Debian 13, Bash 5.2.37, jq 1.7 (`jq --version`), GNU Coreutils 9.7 and CPython 3.13.5. No native Windows, macOS or other distro behavior is assumed. When using Windows-native jq from WSL, newline/quoting behavior may differ; use Linux jq for these examples.

Use a fresh Bash session in an approved writable parent. All subsequent `bash` blocks are intended to run in order in this same private workspace, once each; for reruns create a fresh workspace. Stop on any unexpected failure. Expected failures are captured explicitly. Use <=64 KiB per project input, <1 MiB total fixtures, 100 MiB available scratch and an external 20-second limit for the complete authoring run. These are proposed lesson limits, not measured capacities; lower them if necessary. No network access, privilege escalation, broad scans or production edits. Do not run arbitrary filters copied from untrusted input. `timeout` does not replace memory/CPU isolation. Never redirect into the input path, including aliases/hardlinks. `>` truncates before jq opens the file. Never print untrusted raw strings or unredacted diagnostics on a shared terminal.

### 3.1 Setup (B01)

```bash
set -e
set -o pipefail
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
command -v jq >/dev/null
command -v python3 >/dev/null
umask 077
lab=$(mktemp -d ./jq-basics.XXXXXX)
cd -- "$lab"
mkdir input output expected
export LC_ALL=C
cat > input/config.json <<'EOF'
{"id":"001","enabled":false,"retries":0,"value":null,"model":{"name":"demo","tags":["cpu","test"]},"build-version":"1.0","a.b":"literal","label":"A\nB","empty":""}
EOF
printf '%s\n' '{"id":"r1","value":null}' > input/object.json
printf '%s\n' '{"id":"r2"}' > input/missing.json
printf '%s\n' '["cpu",42,false,null,{},[]]' > input/array.json
printf '%s\n' '{"x":1,"x":2}' > input/duplicate.json
printf '%s\n' '{"x":1,}' > input/trailing.json
printf '%s\n' '{}' '{bad' > input/partial.json
printf '%s\n' '{"x":1}' '{"x":2}' > input/multiple.json
: > input/empty.json
printf '"\377"\n' > input/bad-utf8.json
printf '%s\n' '01' > input/leading-zero.json
printf '%s\n' 'NaN' > input/nan.json
printf '%s\n' '9007199254740993' > input/large-number.json
printf '%s\n' '"\u00e9"' > input/unicode.json
printf '%s\n' '"a\u0000b"' > input/nul-string.json
printf '%s\n' '"A\nB"' > input/newline-string.json
printf '%s\n' '"\u001b[31mDEMO"' > input/escape-string.json
sha256sum input/*.json > expected/baseline.sha256
printf '%s\n' 'fixtures ready'
```

Expected stdout: `fixtures ready`. The invalid UTF-8 and invalid JSON fixtures are intentional synthetic counterexamples. Do not inspect their raw content on a terminal. Save the workspace path; cleanup only these owned files via your approved lab policy. If Python is unavailable, the project verifier is pending; the jq-only blocks can be studied in a manually prepared equivalent private fixture directory. Do not replace strict preflight with naive `grep`.

## 4. jq invocation and serialization

Syntax: `jq [options] 'FILTER' [FILE ...]`. With no file operand jq reads stdin; single quotes keep filter punctuation and `$` expressions from being interpreted by Bash. The shell pipe `|` outside the quotes connects processes; jq's `|` inside quotes passes filter results within jq. `jq -n` supplies a null input without reading stdin; useful for tiny expressions. `.` is identity: it passes the value, not its original byte spelling, to the output serializer. [S3, S4]

| Option/filter | Purpose and caveat |
|---|---|
| `.` | Identity; JSON formatting normally changes whitespace. |
| `-c` | Compact JSON per output value; not proof of one document or JSONL input. |
| `-r` | Strings output as raw content; other types still JSON-formatted. Can introduce embedded LF/NUL/control bytes. |
| `-j` | Raw-style output without trailing LF between results; boundary ambiguity. |
| `-a` | ASCII-only JSON spelling with escapes for non-ASCII; not character deletion. |
| `-S` | Sort object keys when serializing; not array sorting or formal canonical JSON. |
| `-M` / `-C` | Force monochrome / color output; use `-M` for saved machine data. |
| `--indent N` | Set indentation (jq 1.7 supports up to 7); not schema. |
| `-e` | Status depends on result; not a substitute for explicit validation. |
| `-s` | Slurp all values into one array; only use on small bounded input here. |
| `-n` | Run with null input, useful for small constants. |
| `-R` | Treat input lines as raw strings, not parsed JSON; do not use to certify JSON syntax. |

### 4.1 Pretty, compact and byte counts (B02)

Predict both serializations of the same object before running:

```bash
jq -M . input/object.json > output/object.pretty.json
jq -cM . input/object.json > output/object.compact.json
cat output/object.pretty.json
cat output/object.compact.json
wc -c < output/object.pretty.json
wc -c < output/object.compact.json
jq -cSM . output/object.pretty.json > output/pretty.normalized.json
jq -cSM . output/object.compact.json > output/compact.normalized.json
cmp output/pretty.normalized.json output/compact.normalized.json
```

Expected stdout (default indent two):

```text
{
  "id": "r1",
  "value": null
}
{"id":"r1","value":null}
34
25
```

The byte calculations: opening `{`+LF=2; `  "id": "r1",`+LF=14; `  "value": null`+LF=16; `}`+LF=2. Check the actual lengths: first member has 13 printable bytes including spaces/comma, second has 15. Sum = 2+14+16+2=34 bytes; compact has 24 bytes before LF, total 25. Pretty and compact representations have different hashes; normalized comparison here is adequate for these tiny unique-key, simple-number fixtures, not universal canonicalization or proof of exact bytes. 

### 4.2 String and escaping behavior (B03)

```bash
jq -M .label input/config.json
jq -rM .label input/config.json | od -An -tx1
jq -aM . input/unicode.json
jq -M . input/unicode.json | od -An -tx1
jq -rM . input/nul-string.json | od -An -tx1
jq -M . input/escape-string.json
```

Expected stdout (hex spacing can vary):

```text
"A\nB"
 41 0a 42 0a
"\u00e9"
 22 c3 a9 22 0a
 61 00 62 0a
"\u001b[31mDEMO"
```

`A`, newline, `B`, final output newline = 4 bytes. The escaped JSON string has quotes and backslash-n rather than literal newline inside it. `é` is U+00E9, two UTF-8 bytes c3 a9, but its ASCII escape uses six ASCII characters; surrounding quotes and LF add 3 bytes. Raw output can include NUL, literal newlines and terminal control bytes. Prefer JSON output for data exchange. `--raw-output0` in jq 1.7 is a documented option for NUL-separated results and fails for string results containing NUL; check local version before use. Never put arbitrary NUL strings in shell variables or use raw output as shell code. [S3]

## 5. Selectors and types

| Filter | Behavior on fixture |
|---|---|
| `.id` | `"001"` |
| `.model.name` | `"demo"` |
| `.model.tags[0]` | `"cpu"` |
| `.model.tags[-1]` | `"test"` (last element, jq indexing feature) |
| `.model.tags[0:1]` | `["cpu"]` (end excluded) |
| `.["build-version"]` | `"1.0"` |
| `.["a.b"]` | `"literal"` (literal dot in key) |
| `.missing` | `null` on object with no such member |
| `.model.tags[9]` | `null` for out-of-range array index |
| `.model.tags[]` | Two separate output strings, not a new array |
| `type` | Type name as a JSON string |
| `keys` | Sorted names on object; indices on array |
| `length` | Array elements, object members, string code points (not byte count); other types have different rules. |
| `has("value")` | Boolean presence test on object |

### 5.1 Guided selector practice (B04)

```bash
jq -cM '.id, .model.name, .model.tags[0], .model.tags[-1], .model.tags[0:1], .["build-version"], .["a.b"], .missing, .model.tags[9]' input/config.json
jq -cM '.model.tags[]' input/config.json
jq -cM 'keys' input/object.json
jq -cM '.[0]' input/array.json
```

Expected stdout:

```text
"001"
"demo"
"cpu"
"test"
["cpu"]
"1.0"
"literal"
null
null
"cpu"
"test"
["id","value"]
"cpu"
```

The comma in a jq filter emits results separately; comma in JSON syntax separates members/elements. `.[0]` applied to an array selects its first item; it is not a CSV column operation. `.x` on a number may error, while `.x?` can suppress that error and produce no result. Optional selection is convenient for exploration but may hide malformed data; do not use it as validation.

### 5.2 Type and presence (B05)

```bash
jq -cM '.[] | type' input/array.json
jq -cM '.id | type' input/config.json
jq -cM '.retries | type' input/config.json
jq -cM '.enabled | type' input/config.json
jq -cM '.empty | length' input/config.json
jq -cM '.value, has("value")' input/object.json
jq -cM '.value, has("value")' input/missing.json
jq -cM '{id, present:has("value"), value:.value}' input/object.json
```

Expected stdout:

```text
"string"
"number"
"boolean"
"null"
"object"
"array"
"string"
"number"
"boolean"
0
null
true
null
false
{"id":"r1","present":true,"value":null}
```

The last filter is the exact roadmap demonstration, with monochrome output made explicit. It creates a small inspection object; full object-construction techniques belong to File 29. `has` requires the appropriate container type. Missing and null look identical with `.value`; `has` restores the distinction. False is a valid Boolean, zero is a number, empty string is text. Do not substitute defaults with `//` blindly: jq treats false and null as alternatives for that operator; further study belongs to File 29. [S3]

## 6. Status, framing and parser limitations

### 6.1 Exit status and one-document framing (B06)

Use this probe only for synthetic input. Captures stdout and stderr separately, prints status and byte count. `if` deliberately allows failure even under `set -e`.

```bash
probe() {
  local title=$1 rc
  shift
  if "$@" > output/probe.stdout 2> output/probe.stderr; then rc=0; else rc=$?; fi
  printf '%s status=%s bytes=%s\n' "$title" "$rc" "$(wc -c < output/probe.stdout)"
}
probe empty-default jq -cM . input/empty.json
probe empty-e jq -ecM . input/empty.json
probe null-e jq -necM null
probe false-e jq -necM false
probe zero-e jq -necM 0
probe last-value jq -necM 'false,true'
probe no-result jq -necM empty
probe optional-wrong-type jq -necM '1 | .x?'
probe syntax-error jq -cM . input/trailing.json
probe late-error jq -cM . input/partial.json
probe multiple-default jq -cM . input/multiple.json
probe one-document-good jq -secM 'length == 1' input/object.json
probe one-document-multiple jq -secM 'length == 1' input/multiple.json
probe one-document-empty jq -secM 'length == 1' input/empty.json
```

Expected observations on the tested jq build (exact table in authoring log): empty default returns 0 with zero bytes; `-e` with empty input returns 4; false or null returns 1; zero returns 0; the last value of `false,true` returns 0; optional wrong type produces no result and status 4 with `-e`; malformed syntax returns nonzero (5 in this build); a valid first value may be emitted before later malformed input. `-s -e 'length == 1'` rejects zero and multiple parsed values, but does not itself enforce RFC grammar or object schema. `-e` is not “all values are true”. Usage/compile/parse/runtime errors are distinct; use actual status and sanitized diagnostics instead of assuming one universal failure code. [S3, S4]

### 6.2 Parser acceptance is not standards conformance (B07)

```bash
jq -cM . input/duplicate.json
jq -cM . input/leading-zero.json
jq -cM . input/nan.json
jq -cM . input/bad-utf8.json | od -An -tx1
jq -cM . input/large-number.json
jq -cM '. + 0' input/large-number.json
```

Observed reference output, to be confirmed on your build:

```text
{"x":2}
1
null
 22 ef bf bd 22 0a
9007199254740993
9007199254740992
```

The tested jq build retains the last duplicate key, accepts nonstandard leading-zero and NaN tokens, replaces an invalid UTF-8 byte with U+FFFD and preserves the literal large integer until arithmetic rounds it. These are observations, not portable promises. A parsed object may already have lost duplicates; `keys` after parsing cannot recover them. Comparing jq-normalized output with itself cannot detect changes that occurred during the initial parse. The precision difference is one: 9,007,199,254,740,993 minus 9,007,199,254,740,992 = 1. Identifiers should be strings, not numbers on which arithmetic is performed. [S1–S4]

### 6.3 Pipeline failure (B08)

```bash
if (printf '%s\n' '{"id":"r1"}'; exit 7) | jq -cM . > output/partial-stage.json; then
  printf '%s\n' 'unexpected success' >&2; exit 1
else
  printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
fi
wc -c < output/partial-stage.json
```

Expected stdout:

```text
pipeline=7 stages=7 0
12
```

jq parsed the valid first value and returned 0. The producer failed; `pipefail` reveals that failure. Partial output remains in the private staged file; it is not publishable. Without `pipefail`, the pipeline would appear successful. Capture `PIPESTATUS` immediately (other commands reset it). File 36 owns deeper pipeline failure handling; File 37 owns safe publication and durability. [S8]

## 7. Guided mini-project — verified synthetic JSON configuration intake

**Problem:** an engineering team receives a small JSON configuration and needs a readable validated copy without losing types, accepting malformed input or overwriting an existing report. This is a local practice workflow, not a production ingestion service.

### 7.1 Contract and independent oracle

- Exactly one UTF-8 JSON document, <=65,536 bytes; no BOM, duplicate object names (including escaped spellings of the same name), nonstandard constants or invalid strings. Reject malformed input. For this *restricted exercise* numeric tokens must be integers in the range ±(2^53−1); fractional/exponent spellings are deliberately disallowed even when valid general JSON. This is not full JSON conformance validation.
- Top-level object contains exactly required `id`, `enabled`, `retries` and optional `value`. `id` is a string of three ASCII digits; `enabled` is Boolean; `retries` is integer 0–5; `value`, when present, is null or a string up to 40 code points. Empty string is allowed. Do not default a missing `value` to null.
- Source stays immutable. Output is a monochrome pretty-printed, sorted-key JSON document; output must have the same parsed values and types, not necessarily same whitespace. Destination is initially absent and in a private same-filesystem single-writer directory. No existing output replacement. Golden expected document for valid `good`:

```json
{"enabled":false,"id":"001","retries":0,"value":null}
```

### 7.2 Independent verification aid (B09)

A supplied Python standard-library helper performs a bounded strict preflight independently of jq and compares parsed input/output. No Python programming skill is assumed; read the comments as a data contract. CPython's default decoder accepts NaN/Infinity and duplicate names unless configured; hooks make these explicit errors. Strict UTF-8 decoding precedes parsing. Re-encoding strings as UTF-8 rejects unpaired surrogates; a bound and exception handling are not a hardened hostile-data sandbox. This helper is intentionally narrower than general JSON and not a complete I-JSON or Unicode conformance checker. [S1, S2, S6]

```bash
cat > verify-json.py <<'PYCODE'
import json
import sys

MAX_BYTES = 65536
MAX_INT = 2**53 - 1

def unique(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError('duplicate name')
        result[key] = value
    return result

def reject_number(token):
    raise ValueError('unsupported numeric token')

def safe_int(token):
    value = int(token)
    if not -MAX_INT <= value <= MAX_INT:
        raise ValueError('integer outside local precision policy')
    return value

def read(path):
    with open(path, 'rb') as stream:
        raw = stream.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError('size limit')
    value = json.loads(raw.decode('utf-8'), object_pairs_hook=unique,
                       parse_constant=reject_number, parse_float=reject_number,
                       parse_int=safe_int)
    # Ensure all decoded strings and keys can be encoded as UTF-8.
    return json.dumps(value, ensure_ascii=False, sort_keys=True,
                      separators=(',', ':'), allow_nan=False).encode('utf-8')

try:
    if len(sys.argv) not in (2, 3):
        raise ValueError('usage')
    first = read(sys.argv[1])
    if len(sys.argv) == 3 and first != read(sys.argv[2]):
        raise ValueError('semantic difference')
except (ValueError, UnicodeError, OSError, RecursionError):
    print('verification rejected', file=sys.stderr)
    sys.exit(2)
PYCODE
python3 verify-json.py input/object.json output/object.pretty.json
if python3 verify-json.py input/duplicate.json; then exit 1; fi
if python3 verify-json.py input/bad-utf8.json; then exit 1; fi
printf '%s\n' 'independent verification aid ready'
```

Expected stdout: `independent verification aid ready`; two deliberate `verification rejected` messages on stderr. The helper compares deterministic serialization of parsed values with sorted names, retaining Boolean vs number vs string vs null and array order under its restricted integer-only policy. It is not a signature or RFC 8785 canonicalization implementation. It cannot validate application field types alone; that is jq's schema gate below. The actual lesson fixtures are synthetic, known and small; never run this on hostile arbitrary files without isolation.

### 7.3 Create the project workflow (B10)

```bash
cat > intake.sh <<'BASHCODE'
#!/usr/bin/env bash
set -e
set -o pipefail
umask 077
# Run only in the fresh private lab directory with known synthetic files.
[ "$(id -u)" -ne 0 ] || exit 2
[ "$#" -eq 1 ] || exit 2
name=$1
case "$name" in ''|*[!a-z0-9-]*) exit 2;; esac
src="input/$name.json"
dest="output/$name.pretty.json"
[ -f "$src" ] && [ ! -L "$src" ] || exit 2
[ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 3
python3 verify-json.py "$src" || exit 4
# Slurp deliberately bounded input and emit exactly one Boolean decision.
if ! jq -seM '
  if length != 1 then false
  elif (.[0] | type) != "object" then false
  else .[0] |
    ((keys == ["enabled","id","retries"]) or
     (keys == ["enabled","id","retries","value"])) and
    (.id | if type == "string" then length == 3 and test("^[0-9]{3}$") else false end) and
    (.enabled | type == "boolean") and
    (.retries | if type == "number" then . >= 0 and . <= 5 and floor == . else false end) and
    (if has("value") then (.value | if type == "string" then length <= 40 else type == "null" end) else true end)
  end' "$src" > /dev/null; then
  printf '%s\n' 'schema rejected' >&2; exit 5
fi
stage=$(mktemp output/.json-stage.XXXXXX)
trap 'rm -f -- "$stage"' EXIT
jq -SM . "$src" > "$stage"
python3 verify-json.py "$src" "$stage" || exit 6
# Check destination again; no concurrent writers permitted by the contract.
[ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 3
mv -T -- "$stage" "$dest"
printf '%s\n' 'accepted'
BASHCODE
bash -n intake.sh
printf '%s\n' '{"id":"001","retries":0,"enabled":false,"value":null}' > input/good.json
printf '%s\n' '{"id":"002","retries":5,"enabled":true}' > input/no-value.json
printf '%s\n' '{"id":"003","retries":1,"enabled":true,"value":""}' > input/empty-value.json
printf '%s\n' '{"enabled":false,"id":"001","retries":0,"value":null}' > expected/good.json
sha256sum input/good.json input/no-value.json input/empty-value.json > expected/project.sha256
bash intake.sh good
bash intake.sh no-value
bash intake.sh empty-value
python3 verify-json.py expected/good.json output/good.pretty.json
jq -cM '.value, has("value")' output/no-value.pretty.json
jq -cM '.value, has("value")' output/empty-value.pretty.json
```

Expected stdout:

```text
accepted
accepted
accepted
null
false
""
true
```

`jq -seM` reads a small sequence into an array, then produces exactly one Boolean. It checks shape, names, presence, types and numerical range. The strict helper catches grammar issues before jq discards information. Independent semantic comparison and manually specified golden file catch unexpected changes. Sorting keys affects presentation, not array order or field values. The script uses an authorized private directory, rejects symlink sources and existing destinations, uses a staged file and removes only its own temporary file. The single-owner/no-concurrent-writer premise is essential; this is not adversarial race protection or crash durability. `mv -T` is GNU-specific. File 37 owns deeper atomicity and persistence. `trap` is not guaranteed on SIGKILL. Keep stderr separate and private; this fixture uses sanitized known content only.

### 7.4 Negative cases and final evidence (B11)

```bash
printf '%s\n' '{"id":1,"retries":0,"enabled":false}' > input/numeric-id.json
printf '%s\n' '{"id":"001","retries":0,"enabled":"false"}' > input/string-bool.json
printf '%s\n' '{"id":"001","retries":6,"enabled":false}' > input/bad-range.json
printf '%s\n' '{"id":"001","retries":0.0,"enabled":false}' > input/decimal.json
printf '%s\n' '{"id":"001","retries":0,"enabled":false,"extra":1}' > input/extra.json
printf '%s\n' '{"id":"001","enabled":false}' > input/missing-required.json
printf '%s\n' '{"id":"001","retries":0,"enabled":false,"value":42}' > input/bad-value.json
printf '%s\n' '{"id":"001","retries":0,"enabled":false,"value":"\ud800"}' > input/surrogate.json
printf '%s\n' '{"id":"001","retries":0,"enabled":false,"\u0069d":"002"}' > input/escaped-duplicate.json
printf '%s\n' '[]' > input/not-object.json
head -c 65537 /dev/zero | tr '\000' ' ' > input/oversize.json
sha256sum input/*.json > expected/all-inputs.sha256
sha256sum output/good.pretty.json > expected/previous.sha256
for case_name in duplicate trailing partial multiple empty bad-utf8 leading-zero nan numeric-id string-bool bad-range decimal extra missing-required bad-value surrogate escaped-duplicate not-object oversize; do
  if bash intake.sh "$case_name" > output/reject.stdout 2> output/reject.stderr; then
    printf 'unexpected acceptance: %s\n' "$case_name" >&2; exit 1
  else
    rc=$?
  fi
  case "$rc" in 4|5) ;; *) exit 1;; esac
  [ ! -e "output/$case_name.pretty.json" ] && [ ! -L "output/$case_name.pretty.json" ]
  printf 'rejected %s (%s)\n' "$case_name" "$rc"
done
if bash intake.sh good > output/collision.stdout 2> output/collision.stderr; then exit 1; else [ "$?" -eq 3 ]; fi
sha256sum -c expected/previous.sha256
sha256sum -c expected/baseline.sha256 >/dev/null
sha256sum -c expected/project.sha256 >/dev/null
sha256sum -c expected/all-inputs.sha256 >/dev/null
stale=$(find output -maxdepth 1 -name '.json-stage.*' -print)
[ -z "$stale" ]
printf '%s\n' 'input integrity and staging checks passed'
```

Expected: 19 rejected cases, prior output checksum OK, and final integrity message. Exit 4 denotes independent preflight rejection; exit 5 denotes jq schema rejection. The precise statuses are listed in the authoring log. All inputs remain byte-identical to their manifests; no rejected final file or stale stage. The oversize fixture is 65,537 bytes, one byte beyond admission; no uncontrolled disk filling. A collision is deliberately rejected, not overwritten. Check both statuses and independent output values before accepting. Counts and hashes alone do not establish semantic correctness.

## 8. Troubleshooting and engineering trade-offs

| Symptom | Likely explanation / action |
|---|---|
| `jq: command not found` | Check executable and PATH; use authorized distro environment or mark pending. |
| Shell interprets brackets or `$` | Use single-quoted filter; never concatenate untrusted data into filter code. File 29 covers parameter binding. |
| Missing key yields null | Check parent type and `has`, distinguish absent vs explicitly null. |
| `.key` fails on array | Inspect `type`, choose an index or iterate deliberately. |
| A key contains dash, space or dot | Bracket with quoted name, e.g. `.["a.b"]`. |
| `-r` output appears as multiple rows | String may contain LF; retain JSON serialization or choose a documented framing contract. |
| `jq .` prints nothing | Could be empty input or zero filter results; inspect status, input size and declared framing. |
| `-e` reports failure on null/false | Those are valid data; evaluate an explicit Boolean predicate for a validation gate. |
| Pretty file differs in SHA-256 | Formatting changes bytes; compare parsed semantic values independently under a declared profile. |
| Duplicate name no longer visible | Parser collapsed it; enforce policy before jq, not after. |
| jq printed data before error | Stage and check all statuses; never publish partial output. |
| Number changed after arithmetic | Check build, numeric range and operation; preserve identifiers as strings. |
| Memory use grows | A document can be huge; slurp retains all values. Reduce workload and choose appropriate later streaming tools. |
| Color/control bytes in file | Use `-M`, avoid raw untrusted strings; preserve original data for diagnosis. |

Decision guide: use jq for JSON shape inspection, not regular expressions on serialized text. Use `-c` for a compact JSON value, `-r` only when downstream contract explicitly needs a string, `-S` for readable stable key order and `-M` for machine files. `-S` does not establish a formal canonical representation; don't compute protocol signatures from arbitrary jq serialization. [S7] Avoid whole-file slurp at scale; don't equate compressed or compact output with low memory use. Estimate storage from observed sizes and fixture count: for 1,000 independent 25-byte compact records, raw payload = 25,000 bytes (25 kB, about 24.41 KiB); this is a size calculation, not a benchmark or a JSON array length calculation. Pretty formatting typically adds whitespace; measure, don't assume a constant multiplier. For source integrity preserve original bytes/hash, verify content with a separate oracle, and document jq version/build and locale.

### Industry applications (foundational scope)

| Domain | Example |
|---|---|
| Software/backend engineering | Inspect synthetic API responses; distinguish missing pagination token from explicit null. |
| Data engineering | Validate incoming configuration/record shape before downstream parsing or ETL. |
| DevOps/SRE/platform | Read a small generated service-status object; verify boolean flags without raw secrets. |
| ML/MLOps | Inspect model metadata and version IDs, retaining leading zeros. |
| GenAI/agent engineering | Inspect sanitized synthetic tool-response JSON, distinguishing false from missing approval flag; never execute data as instructions. |
| AI infrastructure/cloud | Inspect bounded resource configuration and counters; no cloud costs or access required. |

Actual production schemas, orchestration, credentials, observability and runtime policies belong to later roadmaps. Do not rely on jq inspection as an authorization decision or security boundary.

## 9. Independent practice and mastery assessment

First complete guided blocks B01–B11. Then close the examples and construct your own tiny synthetic object in a fresh authorized lab. Predict results manually before running. Keep private stdout/stderr, status, expected vs observed, input checksum, version and failure evidence. If a tool is missing, mark live completion pending. Do not claim mastery from authoring results.

| Exercise | Required result |
|---|---|
| E1 Type identification | Explain six types, including scalar top-level values, and why `"007"` differs from `7`. |
| E2 Nested selectors | Create object with array of two strings, key `run.id` and a nested object; extract first/last item and literal key. |
| E3 Presence matrix | Predict `.value`, `has("value")`, and type for absent, null, false, zero and empty string. |
| E4 Serialization | Compare pretty, compact and raw string output for a value containing an escaped LF; show exact bytes and original hash. |
| E5 Status | Compare zero inputs, two values, malformed trailing content, and false under `-e`; capture actual status. |
| E6 Strict preflight | Show duplicate names, invalid UTF-8 and a nonstandard number are rejected under the project contract. |
| E7 Independent mini-project | Extend the contract to allow three new synthetic valid configurations and three new invalid cases; predict golden values and verify no prior output changed. |

Self-check answers: absent → `.value` null, `has` false; present null → null, true; false → false, true; zero → 0, true; empty string → `""`, true. JSON array order is meaningful; object key order is not a semantic ordering guarantee. A string containing escaped LF remains a single JSON string but raw output contains literal LF. A parser may accept duplicate names or nonstandard tokens; a one-document check counts parsed values, not grammar conformance. For the precision example, arithmetic loses one unit on the reference build. Status 0 does not establish correct schema or complete prior pipeline stages.

Suggested rubric (local design, not official upstream mastery policy): theory 25%, selectors and type/presence 25%, output/status reasoning 20%, independent mini-project evidence 30%. Aim >=80% and >=70% per category. Mandatory veto on unsafe execution, real data exposure, overwritten source, undetected malformed input, false acceptance, missing live evidence or unsupported claims. Explain and repair failures, then retest with an unseen fixture. Carry forward jq syntax reference, presence matrix, golden JSON, strict preflight limitations and failure evidence to File 29 and Lab 06. No subsequent topic is generated here.

## 10. Technical source register

Sources consulted 2026-12-05, with version-matched jq documentation, distro manual and standards cross-check. Explanations are original teaching material; local observations have separate evidence. No claim of exhaustive standards conformance.

| ID | Source | Verification scope |
|---|---|---|
| S1 | [RFC 8259 — JSON](https://www.rfc-editor.org/rfc/rfc8259) | Opened; grammar, types, unique-name recommendation, numbers, encoding and interoperability. |
| S2 | [RFC 7493 — I-JSON](https://www.rfc-editor.org/rfc/rfc7493) | Opened; stronger interoperability guidance. Local project is a narrower contract, not claimed I-JSON conformance. |
| S3 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | Opened and selected sections inspected: invocation, filters, raw output, has, exit status and precision. |
| S4 | [Debian trixie jq(1)](https://manpages.debian.org/trixie/jq/jq.1.en.html) | Opened; cross-check invocation and options; local build behavior takes priority for observations. |
| S5 | [Official jq download and distribution packages](https://jqlang.org/download/) | Opened; trusted distro package availability; no install performed. |
| S6 | [Python JSON library](https://docs.python.org/3.13/library/json.html) | Opened; independent verification helper, decoder hooks and resource cautions. Version-family documentation (3.13); patch release differs, tests verify used features. |
| S7 | [RFC 8785 — JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785) | Opened; canonicalization requires more than sorted object names. |
| S8 | [GNU Bash reference — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Search extract verified; direct retrieval failed. Corroborated by [bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html) and B08. |

Review source register against local versions. Standards and implementation docs serve different roles. In particular, JSON grammar forbids leading zero, NaN and Infinity even where a parser accepts them. No exhaustive reading of all related standards, source code or cross-platform behavior is claimed. The Python helper's exact behavior is verified in this environment, not inferred from rolling documentation alone.

## 11. Authoring execution evidence and correction/re-review

### 11.1 Execution method

Executed all 11 Bash blocks extracted from this Markdown in order in a fresh temporary directory as UID/GID 65534 with supplementary groups cleared, Bash without startup profiles, `LC_ALL=C`, restricted PATH and 20-second overall timeout. The tests did not install software or access real datasets. Shell setup enabled `errexit` and `pipefail`; expected failures were explicit. Captured stdout/stderr separately per block; verified expected output and statuses, then independently compared the three project results against Python literals. Reference jq `--version` reports `jq-1.7`; the build configuration references jq-1.7.1 packaging. Do not infer universal behavior from this build. These are authoring tests, not learner execution.

| Block | Result | Evidence |
|---|---|---|
| B01 | PASS | 17 initial fixtures created and hashed. |
| B02 | PASS | Pretty 34 bytes, compact 25; normalized copies equal. |
| B03 | PASS | Escaped, raw, UTF-8 and NUL byte representations match. |
| B04 | PASS | 13 selector outputs match. |
| B05 | PASS | Type and presence results match the independent expectations. |
| B06 | PASS | 14 status/byte-count pairs match. |
| B07 | PASS | Six observations (including parser permissiveness and arithmetic rounding). |
| B08 | PASS | Pipeline status 7, stages 7 and 0, partial output 12 bytes. |
| B09 | PASS | Positive comparison and two deliberate helper rejections. |
| B10 | PASS | Three accepted configurations; missing/empty retained. |
| B11 | PASS | 19 rejections, collision rejection, no stale stage, all 31 fixture hashes unchanged. |

B06 observed stdout:

```text
empty-default status=0 bytes=0
empty-e status=4 bytes=0
null-e status=1 bytes=5
false-e status=1 bytes=6
zero-e status=0 bytes=2
last-value status=0 bytes=11
no-result status=4 bytes=0
optional-wrong-type status=4 bytes=0
syntax-error status=5 bytes=0
late-error status=5 bytes=3
multiple-default status=0 bytes=16
one-document-good status=0 bytes=5
one-document-multiple status=1 bytes=6
one-document-empty status=1 bytes=6
```

B11 observed stdout:

```text
rejected duplicate (4)
rejected trailing (4)
rejected partial (4)
rejected multiple (4)
rejected empty (4)
rejected bad-utf8 (4)
rejected leading-zero (4)
rejected nan (4)
rejected numeric-id (5)
rejected string-bool (5)
rejected bad-range (5)
rejected decimal (4)
rejected extra (5)
rejected missing-required (5)
rejected bad-value (5)
rejected surrogate (4)
rejected escaped-duplicate (4)
rejected not-object (5)
rejected oversize (4)
output/good.pretty.json: OK
input integrity and staging checks passed
```

The first draft incorrectly listed 32 bytes for pretty output; exact byte counting and local execution showed 34. Corrected the expected result and reconciled the line-by-line calculation. The 25-byte compact result is correct; extra whitespace = 9 bytes; relative increase = 9/25 × 100 = 36%. 25,000/1024 = 24.4140625 KiB. The precision example difference is one. Reviewed strict preflight scope so it is not misrepresented as universal JSON or I-JSON conformance. Re-ran all blocks after correction, checked Bash syntax and compared all eight earlier lesson SHA-256 hashes. No claim of exhaustive grammar, platform, crash, concurrency or hostile-input verification.


## 12. Mandatory quality assurance and freeze review

The original prompt has 76 module-level criteria. The following register applies each at File 28 scope; unrelated topics remain with their original owners. **Addressed** means reviewed instructional coverage, not independent certification. **Bounded pass** means specific tests passed. **Conditional** means further verification required. **Outside scope** means not re-taught here; it is not a claim of module-wide completion.

| # | Original criterion | Status | File 28 evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Lesson-specific requirements reviewed; module-wide freeze obligations unresolved. |
| 2 | Curriculum alignment | Bounded pass | Exact target subtree matches all three available sources. |
| 3 | Project tree coverage | Bounded pass | 59 files and 12 directories checked; only File 28 created. |
| 4 | Topic completeness | Addressed | Sections 2–9 cover roadmap File 28 outcomes. |
| 5 | Technical accuracy | Conditional | Standards and tests; exhaustive conformance not established. |
| 6 | Source verification | Conditional | Eight register entries; direct Bash retrieval failed, corroborated by manual and tests. |
| 7 | Learning sequence | Addressed | Prerequisites, guided examples, independent practice. |
| 8 | Beginner accessibility | Addressed | Six types, path traces and annotated commands. |
| 9 | Technical depth | Addressed | Parser versus schema, status, precision and independent oracle. |
| 10 | Text and binary data accuracy | Addressed | Bytes, raw strings, document versus line. |
| 11 | Character encoding accuracy | Bounded pass | B03, B07, B09: encoding and escaping. |
| 12 | Data-volume calculation accuracy | Bounded pass | B02, B03, B06, B08 and arithmetic review. |
| 13 | Large-file inspection | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 14 | Grep accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 15 | Regular expression accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 16 | Shell quoting accuracy | Addressed | Single quotes, shell versus jq pipes, no interpolation. |
| 17 | Ripgrep accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 18 | Field-extraction accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 19 | Dataset combination accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 20 | Sorting accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 21 | Locale-dependent behavior | Conditional | C locale and explicit UTF-8; other locales not tested. |
| 22 | Deduplication accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 23 | Character transformation | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 24 | Sed accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 25 | Safe file editing | Addressed | Private staged outputs; no original edits. |
| 26 | AWK processing accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 27 | AWK transformation accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 28 | Aggregation accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 29 | Bulk-processing accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 30 | Filename-handling safety | Addressed | Restricted project basenames; quoted paths; private directory. |
| 31 | Stream splitting and formatting | Addressed | Raw vs serialized output; no arbitrary line splitting. |
| 32 | Binary inspection accuracy | Addressed | Reuse od for inspection, not general binary lesson. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 34 | Base64 accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 35 | Line-ending normalization | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 36 | CSV and TSV accuracy | Addressed | JSON contrasted with CSV; File 26 owns CSV grammar. |
| 37 | Structured CSV parsing | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 38 | JSON format accuracy | Bounded pass | Six types, presence, syntax, precision, B04–B07 and B10–B11. |
| 39 | Jq processing accuracy | Bounded pass | Identity, selectors, output, has, type; transforms deferred to 29–30. |
| 40 | JSONL processing accuracy | Addressed | Document versus sequence/JSONL boundary; File 30 owns strict framing. |
| 41 | YAML processing accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 42 | Yq implementation compatibility | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 43 | Compressed-stream processing | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 44 | Log-processing accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 45 | Data-validation accuracy | Bounded pass | Application contract and rejection matrix B09–B11. |
| 46 | Data-transformation correctness | Bounded pass | Independent semantic comparison of three outputs. |
| 47 | Streaming and memory behavior | Addressed | Slurp and per-value buffering; no benchmark. |
| 48 | Pipeline failure handling | Bounded pass | B06, B08, B11: partial output and pipefail. |
| 49 | Safe output publication | Bounded pass | Private staging, collision and cleanup; durability and race limits. |
| 50 | Idempotency and reproducibility | Addressed | Sorted-key display and no-overwrite policy; no canonicalization or universal idempotency claim. |
| 51 | Large-data processing | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 52 | Data provenance accuracy | Addressed | Fixture manifest and version evidence; full provenance owned by File 39. |
| 53 | Data-integrity verification | Bounded pass | 31 input hashes, three golden comparisons. |
| 54 | ETL project accuracy | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 55 | ML dataset profiling | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 56 | AI inference log-analysis project | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 57 | Command and pipeline verification | Bounded pass | 11 blocks, 14 status pairs, 19 rejected inputs and three independent outputs. |
| 58 | Platform compatibility | Conditional | Reference Linux jq only; other builds/platforms untested. |
| 59 | Troubleshooting methodology | Addressed | Section 8 troubleshooting and negative cases. |
| 60 | Evidence integrity | Bounded pass | Expected, observed, estimates and pending distinguished. |
| 61 | Practical applicability | Addressed | Guided mini-project and independent practice. |
| 62 | Practical safety and accessibility | Addressed | Authorized ordinary-user lab, synthetic bounded fixtures. |
| 63 | Data protection | Bounded pass | 31 fixture hashes, collision and rejection checks. |
| 64 | Security and privacy | Addressed | No secrets; avoid raw control bytes, untrusted filters and unsafe destinations. |
| 65 | Redaction correctness | Outside scope | Owned by other scheduled topics; no module-wide pass claimed. |
| 66 | Resource and cost awareness | Addressed | 64 KiB cap, scratch budget, no paid resources, timeout limits. |
| 67 | Laboratory coverage | Addressed | Lab 06 handoff; full lab not generated. |
| 68 | Practical project coverage | Addressed | Bounded lesson mini-project; module projects not executed. |
| 69 | Supporting document coverage | Addressed | Carry forward evidence; supporting documents separate. |
| 70 | Prerequisite management | Conditional | Prerequisites mapped; exact older reference unavailable. |
| 71 | Scope management | Addressed | Files 29–31 and 34–39 ownership preserved. |
| 72 | Learning outcomes | Addressed | Measurable outcomes in section 1. |
| 73 | Assessment coverage | Addressed | Independent exercises and rubric with veto. |
| 74 | Industry relevance | Addressed | Foundational engineering applications. |
| 75 | Structural consistency | Bounded pass | Exact path and earlier-file hashes. |
| 76 | Objective fulfillment | Conditional | Lesson objectives addressed; full module and external verification pending. |

**Finalization:** reviewed candidate only. **Unconditional freeze withheld** pending exact upstream reference revision, exhaustive JSON conformance/portability and any outstanding module/previous-file gates. The bounded local project is not production-certified; learner mastery remains pending. Synthetic datasets, local schema, resource budget, helper and rubric are lesson-specific design decisions. No earlier files or curriculum paths have been modified. Only explicit authorization permits subsequent revisions, with version and evidence update.

**Next scheduled file (29/59), subject to outstanding freeze requirements:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`.
