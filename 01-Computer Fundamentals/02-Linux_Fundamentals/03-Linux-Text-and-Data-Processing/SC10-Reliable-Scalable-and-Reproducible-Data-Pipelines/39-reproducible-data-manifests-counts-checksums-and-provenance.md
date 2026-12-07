# 39 — Reproducible data manifests, counts, checksums and provenance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/`  
**Scheduled file:** 39/59 · Version 1.0 · 2026-12-06 · Reviewed candidate; unconditional freeze withheld.

## 1. Purpose, curriculum context and learning outcomes

Imagine an ML team trains a model on a file named `training.tsv`. A week later, the same filename contains different bytes. The engineer cannot determine which samples were used, what validation rules were applied, or whether a changed model score resulted from data changes or training changes. A **manifest** is a structured inventory of artifacts and their relevant properties. A **provenance record** describes the origin and processing history of those artifacts. Together they make a run inspectable and repeatable; neither is a substitute for a trusted source or independent correctness checks.

This lesson expands the supplied roadmap §5, File 39, including its exact 14-byte `group.txt` example. The prompt, roadmap and available `Computer_Fundamentals(20261204-222049).md` have identical target subtrees (59 Markdown files). The exact older `Computer_Fundamentals(2).md` referenced by the prompt is unavailable; full equivalence outside the target subtree is not established. The earlier files are not redesigned. All datasets, resource budgets and exercise rubrics below are lesson-specific designs, not original upstream acceptance rules.

| Prerequisite | Entry diagnostic |
|---|---|
| Stage 0 number systems, data representation and storage | Explain byte, hexadecimal, file persistence and UTF-8. |
| Stage 1 overview and Modules 01–02 | Explain safe lab admission, quoting, paths, permissions, checksums and exit status. |
| Files 01–02, 18–19, 26, 28–30 | Explain newline counts, filename boundaries, CSV/JSONL framing and structured parsing. |
| Files 34–38 | Explain validation, streaming memory, failure propagation, staged rename and deterministic ordering. |

If a diagnostic fails, revise its owning lesson. No advanced Python, SQL, cryptography or ML is assumed. A small supplied Python reference checker is provided as a black-box oracle, not a programming prerequisite. This lesson owns local dataset manifests, not enterprise metadata catalogs, cryptographic signing infrastructure, distributed lineage systems or ML experiment tracking platforms. Those belong to later engineering disciplines. The following Labs 01–08 and Projects 01–03 reuse the earlier skills; Lab 08 and Projects 01–03 particularly reuse this verification workflow.

**Outcomes:** design a manifest with exact identity, bytes, physical newline counts, logical records, schema/encoding, digest, tool and configuration metadata; construct a deterministic representation; verify an independent checksum ledger; reconcile accepted/rejected counts; detect missing, extra and altered files; separate audit metadata from stable content; independently reproduce a small report; explain provenance trust and its limits. Learning progression: theory → hand calculations → guided commands → integrated project → independent practice → assessment. Suggested study time 3–5 hours (estimate only).

## 2. Fundamentals: identity, integrity, quality and provenance

A dataset is not identified reliably by a filename alone. A path is a location; an artifact ID is an identifier within a declared naming scheme; a content digest is a fingerprint of bytes. The same bytes may occur under different paths. A path may refer to different bytes at different times. File modification time can change without content changing and can be intentionally set. Do not treat mtime, file size or a friendly name as immutable identity.

| Concept | Question answered | What it does not prove |
|---|---|---|
| Inventory | Which artifacts are expected? | That they exist or are valid. |
| Size/count | How many bytes/records are present? | That the values are right. |
| SHA-256 | Do bytes match a trusted digest? | Correct labels, permission, authenticity or authorship. |
| Schema validation | Do values obey declared rules? | That the values describe reality. |
| Semantic oracle | Is this transformation correct for these inputs? | Universal correctness on all future inputs. |
| Provenance | What source and process are recorded? | Truthfulness of the recorded claims without trust evidence. |
| Reproducibility | Can the specified result be recreated? | That it is useful or secure. |

### 2.1 Hashing mechanism

SHA-256 maps a sequence of bytes to a 256-bit digest [S1–S3]. Internally, the standardized algorithm pads the message, processes blocks through a compression function and outputs a fixed-size state. The digest is normally represented as 64 hexadecimal characters (256 / 4 = 64). It is not reversible encryption and needs no decryption key. It is designed to make finding collisions and preimages computationally difficult; because arbitrary-length inputs map to finitely many digests, collisions exist in principle. A digest match supplies strong evidence of byte equality against a trusted reference, not a mathematical proof of equality or an authentication guarantee. Use `cmp` when both bounded files are available and exact byte equality is required.

```text
raw artifact bytes ── SHA-256 ──> calculated digest
                                     |
trusted expected digest ─────────> compare
                                     |
                         match / mismatch / read error
```

Hashes are over bytes, not abstract values. Spaces, record order, CRLF versus LF, a UTF-8 BOM and JSON pretty-printing may change a digest even when a parser returns equivalent values. A correct digest can cover malformed or deliberately mislabeled data. A malicious replacement of both artifact and unsigned manifest can pass checksum verification. Acquire the trusted expected digest separately; document its authority and immutable storage. Never hash passwords for public disclosure or treat a digest as anonymization.

### 2.2 Reproducibility and determinism

Deterministic output means the specified inputs, parameters and environment yield the same bytes. Reproducibility additionally requires the relevant artifacts and instructions to be available to another run or reviewer [S4]. A correct result may be semantically equivalent but byte-different if key order or formatting changes. Define the level of equivalence before verification. Idempotency (File 37) concerns repeated effects, not necessarily identical audit metadata.

Use sorted artifact order, explicit locale, schema version, serializer settings, code/config digests, pinned dependency versions, fixed numeric representations and explicit record ordering. Record environment differences; version strings alone do not identify the executable or full environment. Record immutable source snapshot IDs or versioned input hashes. A stable manifest should not contain wall-clock timestamps, temporary absolute paths or a new run ID if it is intended to compare byte-for-byte between runs.

```text
immutable input + contract + code + environment
                    |
           validate → transform → verify
                    |
          stable manifest + output report
                    |
              run-specific audit record
       (run ID, start/end UTC, outcome, manifest hash)
```

The stable manifest contains facts expected to remain constant for the same invocation contract. The audit record binds a particular run to the stable manifest's digest. A new audit record may be expected on every run; do not require its bytes to equal another run's. A run record is a claim, not a signed attestation. An independently retained digest, access-controlled immutable storage and verified signatures/attestations can strengthen trust; signing is a later topic [S5].

### 2.3 Provenance and lineage

Capture source identity, acquisition authority (synthetic or authorized), content digest, format/encoding, transformation identity, schema version, commands/configuration, environment and output digest. Lineage describes relationships (input → transform → output). Provenance supplies additional context and evidence about origin and processing. The lab records a synthetic fixture origin, not a real customer identity. Avoid raw prompts, access tokens, source credentials, personal paths and full environment dumps. A version identifier without accessible source is not enough to replay a run. Production requirements also include retention, trusted authorization, lineage completeness and access control; the local exercise does not implement these systems.

## 3. Command reference and engineering decisions

| Command | Meaning and expected behavior |
|---|---|
| `wc -c < FILE` | Count bytes, no filename in output. |
| `wc -l < FILE` | Count LF bytes, not logical records; final unterminated line contributes no LF. |
| `sha256sum -- FILE` | Hash file contents and print digest plus filename; nonzero on read failure. |
| `sha256sum < FILE` | Hash stdin; prints digest and stdin label, so no filename escaping in the digest field. |
| `sha256sum -c --strict LIST` | Verify a trusted GNU-formatted checksum list; malformed lines and failures cause nonzero. |
| `sha256sum -c --strict --quiet LIST` | Suppress successful per-file messages; still check status. |
| `sha256sum -z -- FILE` | NUL-terminate output and disable filename escaping; GNU's `-c` does not accept `-z`. |
| `find ROOT -type f -print0` | Enumerate file paths with unambiguous NUL boundaries. |
| `LC_ALL=C sort -z` | Sort NUL-terminated path records in byte order. |
| `xargs -0 -r sha256sum --` | GNU: pass complete path arguments in batches; skip empty input. |
| `cmp -s A B` | 0 identical; 1 different; 2 error (GNU cmp); [S13]. |
| `jq -n -S -c --arg key value ...` | Construct compact JSON with sorted object keys and safely supplied string values. |
| `date -u +%Y-%m-%dT%H:%M:%SZ` | Record UTC wall-clock time to seconds; not a uniqueness guarantee. |

Consult the version-matched local `--help`/manual [S2,S3,S6–S9]. Use `--argjson` only for trusted, validated JSON values (e.g. integer counts); string IDs such as `001` must remain strings. `jq -S -c` defines a useful deterministic serialization under the restricted lab contract; it is **not RFC 8785 JCS**, which has precise number and Unicode key-order rules [S10]. Sorting JSON keys does not sort arrays. Use a declared order for array entries. No command guarantees semantic validity just by exiting zero.

**Trust boundary:** `sha256sum -c` opens paths specified in the manifest relative to its working directory (or absolute if listed); it is not a sandbox or path validator. Never pass an untrusted external manifest to it. First verify allowed path set, reject traversal, absolute paths, symlinks, duplicate/missing entries and unauthorized locations. The lab trusts its own private directory and known list; no hostile concurrent modification. The checksum list excludes itself and audit metadata to avoid self-reference. If a manifest contains its own digest, filling that digest changes the bytes being hashed; store the digest externally instead. `--ignore-missing` is inappropriate when every expected artifact is mandatory. `--strict` does not verify completeness of expected inventory.

### 3.1 Counts and schema awareness

Use a parser appropriate to the input contract. A physical line count does not measure logical CSV records with embedded newlines. JSONL requires one JSON value per physical line, UTF-8 and no blank lines; a valid final record need not end with LF [S11]. Ordinary JSON may span many lines. For the project's strict TSV subset, one header and each data record end in LF; fields cannot contain newline, tab, quote or escapes. Under that contract, data records = physical LF count − 1, only **after** validation. A malformed header or missing terminator invalidates this shortcut. For fatal syntax errors that prevent counting logical records, record the count as unknown, not zero. Distinguish header rows, blank rows, rejected records and filtered-out valid records.

## 4. Worked calculations and trade-offs

1. `a:10\na:20\nb:5\n` occupies 5 + 5 + 4 = 14 bytes; three LF bytes, three simple records, two distinct keys. `a` sum 30 and `b` sum 5; total 35. SHA-256 produces a 64-character hexadecimal digest irrespective of 14-byte input size.
2. `one\ntwo` has 7 bytes (3 + 1 + 3) and one LF, but two text records under a contract accepting an unterminated final record. `one\ntwo\n` has 8 bytes and two LF. Different hashes do not indicate corruption when a declared normalization intentionally changes bytes.
3. 1,000,000 records × 120 bytes = 120,000,000 bytes = 120 MB ≈ 114.44 MiB. A full digest must process all bytes. If a measured read throughput were 50 MB/s, reading alone would take roughly 120/50 = 2.4 s; this is a theoretical estimate, not a benchmark or guarantee. Two independent full reads account for 240 MB of logical read traffic; caches may change actual device I/O. Avoid unnecessary duplicate scans on large data while preserving correctness and a stable snapshot.
4. For a recoverable parse of 1,000 data records, 980 accepted + 20 rejected = 1,000; rejection proportion 20/1,000 = 2%. If 100 accepted records are filtered out, 880 retained + 100 filtered = 980 accepted. For grouping, output rows need not equal retained input rows: sum of group counts should reconcile to retained records if groups are mutually exclusive and exhaustive. Do not fabricate an accepted count for an aborted parse.
5. For 10,000 artifacts with 64 hex digits each, digest characters alone occupy 640,000 ASCII bytes (625 KiB), before names, delimiters, counts and JSON overhead. Hashing all inputs is O(total bytes); a streaming hash has fixed algorithmic state plus I/O buffering; full manifest sorting/in-memory JSON construction may require O(number of entries) memory or external sorting (File 38). These are conceptual complexity statements, not measured RSS.

## 5. Private lab and guided practice

Use a dedicated ordinary-user Bash session on an authorized Linux VM, native Linux filesystem or WSL guest-native storage. Do not use production logs, home-directory scans, root, paid compute or untrusted mounts. Use approved installed tools only. Missing optional Python helper means its live gate is pending; manual golden output still supports theory. All examples use tiny synthetic fixtures. Check free bytes and inodes and allocate a 1 MiB per-project-input limit, 100 MiB total scratch budget, 1000 records maximum, and 10 s per single command demo. These are proposed admission bounds, not OS quotas. For untrusted data use additional isolation, fixed snapshot, memory/CPU/file-size limits and authorization; this course does not run hostile inputs. Stop on unexpected errors. Run blocks 1–10 in order in the same dedicated shell; stop if a block fails. No `sudo`, no deletion of arbitrary paths. Leave the private directory for evidence and remove only after checking its contents under the lab policy.

### Block 1 — admission and fixture preparation

```bash
# In an authorized writable parent directory, ordinary user only.
if [[ $(id -u) == 0 ]]; then exit 1; fi
for tool in bash wc sha256sum cmp find sort xargs jq awk python3 mktemp mv date od tail df cp rm rmdir; do
  command -v "$tool" >/dev/null || exit 1
done
umask 077
export LC_ALL=C TZ=UTC
set -o pipefail
lab=$(mktemp -d ./manifest-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output runs names scripts || exit 1
# Admission check; free capacity is not a reservation.
free=$(df -Pk . | awk 'NR==2{print $4}') || exit 1
[[ $free =~ ^[0-9]+$ ]] && (( free >= 102400 )) || exit 1
freei=$(df -Pi . | awk 'NR==2{print $4}') || exit 1
[[ $freei =~ ^[0-9]+$ ]] && (( freei >= 100 )) || exit 1
printf 'a:10\na:20\nb:5\n' > input/group.txt || exit 1
printf 'one\ntwo' > input/no-final.txt || exit 1
printf 'one\ntwo\n' > input/final.txt || exit 1
printf 'id,name\n1,"Doe, Jane"\n2,"two\nlines"\n' > input/quoted.csv || exit 1
printf 'id\tlabel\ttext\ns1\tA\talpha\ns2\tB\tbeta\ns3\tA\tgamma\n' > input/samples.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tC\talpha\n' > input/bad-label.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tA\talpha\ns1\tB\tbeta\n' > input/duplicate.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tA\t\n' > input/missing.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tA\talpha' > input/unterminated.tsv || exit 1
printf 'id\tlabel\ttext\n' > input/header-only.tsv || exit 1
printf 'name\tlabel\ttext\ns1\tA\talpha\n' > input/bad-header.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tA\t\377\n' > input/bad-byte.tsv || exit 1
printf 'id\tlabel\ttext\ns1\tA\talpha\textra\n' > input/wide.tsv || exit 1
printf 'id\tlabel\ttext\r\ns1\tA\talpha\r\n' > input/crlf.tsv || exit 1
: > input/empty.tsv || exit 1
printf x > 'names/a space' || exit 1
printf y > $'names/line\nbreak' || exit 1
printf z > 'names/back\slash' || exit 1
printf w > names/-dash || exit 1
sha256sum -- input/* > output/original-input.sha256 || exit 1
printf 'private fixtures ready\n'
```

Expected: `private fixtures ready`. Record your actual versions (`bash --version`, `sha256sum --version`, `jq --version`, `awk -W version` on mawk, `python3 --version`) and scope. No pre-existing file is overwritten because setup creates a new directory. The supplied commands use GNU-specific options where stated.

### Block 2 — exact roadmap demonstration

```bash
sha256sum input/group.txt > output/checksums.sha256 || exit 1
sha256sum -c --strict output/checksums.sha256 || exit 1
wc -c < input/group.txt
wc -l < input/group.txt
```

Expected stdout:

```text
input/group.txt: OK
14
3
```

Compare with the hand calculation. The trusted list is generated in this controlled lab before modification tests, not externally authenticated.

### Block 3 — count bytes, LF and parsed records separately

```bash
for f in input/no-final.txt input/final.txt input/quoted.csv; do
  bytes=$(wc -c < "$f") || exit 1
  lf=$(wc -l < "$f") || exit 1
  printf '%s bytes=%s lf=%s\n' "$f" "$bytes" "$lf"
done
# Supplied CSV reference reader; no Python programming is required.
python3 - <<'PYCODE' || exit 1
import csv
with open('input/quoted.csv', encoding='utf-8', newline='') as f:
    rows = list(csv.reader(f, strict=True))
print('CSV header=1 data_records=' + str(len(rows)-1))
assert rows == [['id','name'],['1','Doe, Jane'],['2','two\nlines']]
PYCODE
```

Expected stdout (exact on the reference installation):

```text
input/no-final.txt bytes=7 lf=1
input/final.txt bytes=8 lf=2
input/quoted.csv bytes=36 lf=4
CSV header=1 data_records=2
```

Here the quoted CSV data includes a comma and embedded newline. Counting physical newlines minus header yields 3, not the correct 2. This specific reference reader behavior is not a claim of full RFC dialect conformance; revisit Files 26–27 for parser details. Do not count malformed CSV by blindly subtracting one.

### Block 4 — changed, missing and unlisted artifacts

```bash
cp -- input/group.txt output/copy.txt || exit 1
sha256sum output/copy.txt > output/copy.sha256 || exit 1
sha256sum -c --strict output/copy.sha256 || exit 1
printf 'a:99\na:20\nb:5\n' > output/copy.txt || exit 1
if sha256sum -c --strict --status output/copy.sha256; then exit 1; fi
[[ $(wc -c < output/copy.txt) == 14 ]] || exit 1
printf 'same size, changed digest: rejected\n'
mv -- output/copy.txt output/moved.txt || exit 1
if sha256sum -c --strict --status output/copy.sha256; then exit 1; fi
printf 'missing listed artifact: rejected\n'
# An unlisted file does not make the existing one-file ledger fail.
sha256sum -c --strict --status output/checksums.sha256 || exit 1
printf 'unlisted artifacts require independent inventory checks\n'
```

Expected:

```text
output/copy.txt: OK
same size, changed digest: rejected
missing listed artifact: rejected
unlisted artifacts require independent inventory checks
```

The error status is essential. Never treat a checksum check that reports only a subset as full dataset validation. Here moving a disposable copy is permitted; inputs remain untouched.

### Block 5 — filename boundaries and deterministic inventory

```bash
# Known private files, nonempty expected set, no symlinks or concurrent writers.
find names -type f -print0 | LC_ALL=C sort -z > output/names.nul || exit 1
[[ -s output/names.nul ]] || exit 1
xargs -0 -r sha256sum -- < output/names.nul > output/names.sha256 || exit 1
sha256sum -c --strict --status output/names.sha256 || exit 1
# Count the actual NUL records, not newline characters in paths.
python3 - <<'PYCODE' || exit 1
from pathlib import Path
b = Path('output/names.nul').read_bytes()
assert b.endswith(b'\0')
paths = b[:-1].split(b'\0')
assert paths == sorted([b'names/a space', b'names/line\nbreak', b'names/back\\slash', b'names/-dash'])
print('exact filenames=' + str(len(paths)))
PYCODE
sha256sum -z -- $'names/line\nbreak' > output/single.nul || exit 1
# GNU sha256sum's escaped line format can be checked; -z output is a different format.
if sha256sum -c -z output/single.nul > /dev/null 2>&1; then exit 1; fi
printf 'NUL digest output is not accepted by GNU -c -z\n'
```

Expected:

```text
exact filenames=4
NUL digest output is not accepted by GNU -c -z
```

GNU's default checksum list escapes problematic filename bytes, unlike naive `cut` or shell whitespace splitting. Do not parse it with arbitrary string splitting. NUL-delimited lists protect record boundaries but do not protect against malicious file replacement, traversal or unsafe symlink following. Use separate scope checks and a private snapshot. An empty `xargs -r` run can return success without hashing any files; explicitly reconcile expected inventory. A checksum list alone does not prove completeness.

### Block 6 — semantic equivalence, canonical bytes and false trust

```bash
printf '{"b":2,"a":1}\n' > output/json-a || exit 1
printf '{ "a": 1, "b": 2 }\n' > output/json-b || exit 1
cmp -s output/json-a output/json-b; rc=$?
[[ $rc == 1 ]] || exit 1
jq -S -c . output/json-a > output/json-a.stable || exit 1
jq -S -c . output/json-b > output/json-b.stable || exit 1
cmp -s output/json-a.stable output/json-b.stable || exit 1
cat output/json-a.stable
# A fresh checksum can faithfully describe wrong data.
printf 'A\t99\n' > output/wrong-report.tsv || exit 1
sha256sum output/wrong-report.tsv > output/wrong.sha256 || exit 1
sha256sum -c --strict --status output/wrong.sha256 || exit 1
printf 'wrong report and newly generated checksum agree\n'
printf 'A\t2\n' > output/expected-a.tsv || exit 1
cmp -s output/wrong-report.tsv output/expected-a.tsv; rc=$?
[[ $rc == 1 ]] || exit 1
printf 'independent expected value rejects wrong report\n'
```

Expected:

```text
{"a":1,"b":2}
wrong report and newly generated checksum agree
independent expected value rejects wrong report
```

JSON objects in the example have equal values despite different bytes; a general parser must also handle duplicate members and number/Unicode precision policies (File 28). Compact sorted-key JSON is not a universal canonicalization standard. A newly generated hash of invalid or corrupted content proves no trusted history.

## 6. Integrated mini-project — reproducible ML dataset profiling and integrity manifest

**Goal:** reuse Linux tools to validate a bounded synthetic TSV dataset, generate a deterministic label-frequency report, generate stable manifest and run audit files, and verify an independent clean rerun. This is a lesson-level exercise, not completion of the later full ML dataset profiling project.

### 6.1 Declared input/output contract

- Input: exact header `id<TAB>label<TAB>text<LF>`; ASCII subset of UTF-8, no BOM/CR, final LF required. IDs `s` + 1–6 decimal digits; labels A/B only; text 1–32 ASCII lowercase letters. Unique IDs, 1–1000 data rows, ≤1 MiB. No generic CSV quoting. Invalid run rejects the entire dataset; no partial output and no invented rejected-record count for an unparseable input.
- Output: `report.tsv`, header `label<TAB>count<LF>`, A then B, both groups even if count zero. Baseline `A=2, B=1, total=3`. Input and original ledger remain unchanged.
- Stable manifest: `manifest.json` with format/schema version, path/ID, bytes, LF count, data record count, accepted/rejected, input and output SHA-256, fixed transform parameters, tool versions, script and verifier hashes, locale, encoding/dialect, source origin. Stable content has no wall-clock values.
- Audit: `audit.json` with run ID, start/end UTC, status and manifest digest. Successful publication bundles the three files in a new run directory with an independently checked `checksums.sha256` list. Audit status `validated` means all prepublication checks completed; directory presence indicates publication in this lab, not crash durability. Failed runs emit sanitized status, no published bundle; external audit logging of failures is a separate exercise. No self-referential digest.
- Publication: trusted single writer, fresh private run directory under `runs/`, same filesystem, no replacement of an existing run ID; `mv --no-copy -T` supported in the reference GNU version. Use fixed files only and clean only the owned staging directory's known files on ordinary exit. No claim of multi-writer race freedom or power-loss persistence. Directory rename gives namespace visibility under the applicable filesystem conditions [S12,S14]; readers must use the immutable selected run directory. An external consumer may store the manifest digest separately; the audit file is not authenticated.

### 6.2 Schema sketch

```text
manifest.json
  manifest_version, schema_version
  input: path, id, source, encoding, dialect, sha256, bytes, lf, records
  quality: accepted, rejected
  transform: command, parameters, code_sha256, verifier_sha256, locale
  environment: bash, awk, jq, coreutils, python, timezone
  output: path, sha256, bytes, lf, records

audit.json (separate)
  run_id, started_at, finished_at, status, manifest_sha256
```

The manifest is a versioned data contract. A field named `lf` explicitly denotes LF count. All paths are relative to their declared base (input path relative to lab; report path relative to run). Store source identity and exact script/config alongside the manifest in a real reproduction package. The lab preserves scripts in the private workspace and hashes their contents. Version and script digests do not capture all transitive dependencies, OS patches or device behavior. `TZ=UTC`, `LC_ALL=C`, fixed ordering and small integer counts make the bounded representation predictable. Note that `accepted=3` is a validation outcome and the two report data rows are grouped categories, not missing input records.

### Block 7 — independent checker (supplied verification aid)

The following code is deliberately separate from AWK and jq; it interprets the same restricted contract with Python's bytes and regular-expression operations. It also verifies the report and manifest counts using `hashlib` and a JSON reader. You need only understand inputs, assertions and failure status; later Python roadmap owns coding details. Run it only on the lab's small data, not arbitrary external manifests. The validator uses explicit failures rather than Python `assert` for its mandatory gates.

```bash
cat > scripts/verify.py <<'PYCODE' || exit 1
import hashlib, json, re, sys
from pathlib import Path

def require(ok, code):
    if not ok:
        raise SystemExit(code)

def sha(data):
    return hashlib.sha256(data).hexdigest()

src, folder = map(Path, sys.argv[1:])
b = src.read_bytes()
require(0 < len(b) <= 1048576 and b.endswith(b'\n'), 20)
lines = b[:-1].split(b'\n')
require(lines[0] == b'id\tlabel\ttext' and 1 <= len(lines)-1 <= 1000, 20)
seen, counts = set(), {b'A':0, b'B':0}
for row in lines[1:]:
    m = re.fullmatch(rb'(s[0-9]{1,6})\t([AB])\t[a-z]{1,32}', row)
    require(m is not None, 20)
    key, label = m.groups()
    require(key not in seen, 20)
    seen.add(key)
    counts[label] += 1
expected = b'label\tcount\n' + b''.join(k+b'\t'+str(v).encode()+b'\n' for k,v in counts.items())
report = (folder/'report.tsv').read_bytes()
require(report == expected, 21)
manifest = json.loads((folder/'manifest.json').read_text(encoding='utf-8'))
require(manifest['manifest_version']==1 and manifest['schema_version']=='samples-v1', 22)
require(manifest['input'] == {'path':str(src),'id':src.stem,'source':'synthetic-local-fixture',
    'encoding':'UTF-8 ASCII subset','dialect':'TSV LF strict','sha256':sha(b),
    'bytes':len(b),'lf':b.count(b'\n'),'records':len(seen)}, 22)
require(manifest['quality']=={'accepted':len(seen),'rejected':0},22)
require(manifest['output']=={'path':'report.tsv','sha256':sha(report),'bytes':len(report),
    'lf':report.count(b'\n'),'records':2},22)
require(manifest['transform']=={'command':'bash scripts/publish.sh INPUT RUN_ID',
    'parameters':'A,B counts; unique IDs; reject-all','locale':'C',
    'code_sha256':sha(Path('scripts/publish.sh').read_bytes()),
    'verifier_sha256':sha(Path('scripts/verify.py').read_bytes())},22)
require(set(manifest['environment'])=={'bash','awk','jq','coreutils','python','timezone'},22)
require(all(isinstance(v,str) and v for v in manifest['environment'].values()),22)
require(manifest['environment']['timezone']=='UTC',22)
print('independent report and manifest verified')
PYCODE
```

The checker verifies the actual input/output bytes, counts, declared rule and script identity. It checks environment field presence, not all tool identities independently; record that limitation. The code trusts its generated manifest's JSON structure after bounded construction; it is not a general untrusted JSON manifest validator. A maliciously altered pair of scripts is outside the trust contract. Use independently trusted code/config digests and a snapshot in real systems.

### Block 8 — implement the bounded publisher

```bash
cat > scripts/publish.sh <<'BASHCODE' || exit 1
#!/usr/bin/env bash
# Only within the private lab; trusted single writer, no concurrent input change.
set -o pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $(id -u) != 0 && $# == 2 ]] || exit 10
[[ $1 =~ ^[a-z][a-z0-9-]*\.tsv$ && $2 =~ ^run-[a-z0-9-]+$ ]] || exit 10
src=input/$1
final=runs/$2
[[ -f $src && ! -L $src && -d runs && ! -L runs ]] || exit 10
[[ ! -e $final && ! -L $final ]] || exit 11
bytes=$(wc -c < "$src") || exit 12
(( bytes > 0 && bytes <= 1048576 )) || exit 20
# Explicit final newline check before interpreting wc -l as records.
last=$(tail -c 1 -- "$src" | od -An -tu1) || exit 12
[[ $last =~ ^[[:space:]]*10[[:space:]]*$ ]] || exit 20
# A checked input snapshot is assumed immutable during the run.
lf=$(wc -l < "$src") || exit 12
(( lf >= 2 && lf <= 1001 )) || exit 20
hash() { local h; h=$(sha256sum < "$1") || return 1; printf '%s' "${h%% *}"; }
in_hash=$(hash "$src") || exit 12
code_hash=$(hash scripts/publish.sh) || exit 12
verify_hash=$(hash scripts/verify.py) || exit 12
start=$(date -u +%Y-%m-%dT%H:%M:%SZ) || exit 12
stage=$(mktemp -d runs/.stage.XXXXXX) || exit 12
cleanup() {
  rm -f -- "$stage/report.tsv" "$stage/manifest.json" "$stage/audit.json" "$stage/checksums.sha256"
  rmdir -- "$stage" 2>/dev/null || :
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
# GNU awk/mawk basic regex, no interval-count extension assumed.
awk -F '\t' '
NR==1 {if($0!="id\tlabel\ttext") bad=1; next}
NF!=3 || $1!~/^s[0-9]+$/ || length($1)>7 || $2!~/^[AB]$/ || $3!~/^[a-z]+$/ || length($3)>32 {bad=1;next}
seen[$1]++ {bad=1;next}
{count[$2]++; n++}
END {if(bad || n<1 || n>1000) exit 20; printf "label\tcount\nA\t%d\nB\t%d\n",count["A"],count["B"]}
' "$src" > "$stage/report.tsv" || exit 20
out_hash=$(hash "$stage/report.tsv") || exit 12
out_bytes=$(wc -c < "$stage/report.tsv") || exit 12
out_lf=$(wc -l < "$stage/report.tsv") || exit 12
core=$(sha256sum --version) || exit 12
awkv=$(awk -W version 2>&1) || exit 12  # reference mawk; adapt only after checking implementation
jqv=$(jq --version) || exit 12
pyv=$(python3 --version) || exit 12
jq -n -S -c \
 --arg path "$src" --arg id "${1%.tsv}" --arg ih "$in_hash" \
 --argjson bytes "$bytes" --argjson lf "$lf" --argjson records "$((lf-1))" \
 --arg oh "$out_hash" --argjson ob "$out_bytes" --argjson ol "$out_lf" \
 --arg code "$code_hash" --arg verifier "$verify_hash" \
 --arg bash "$BASH_VERSION" --arg awk "${awkv%%$'\n'*}" --arg jq "$jqv" \
 --arg core "${core%%$'\n'*}" --arg py "$pyv" \
 '{manifest_version:1,schema_version:"samples-v1",
 input:{path:$path,id:$id,source:"synthetic-local-fixture",encoding:"UTF-8 ASCII subset",
 dialect:"TSV LF strict",sha256:$ih,bytes:$bytes,lf:$lf,records:$records},
 quality:{accepted:$records,rejected:0},
 transform:{command:"bash scripts/publish.sh INPUT RUN_ID",parameters:"A,B counts; unique IDs; reject-all",
 code_sha256:$code,verifier_sha256:$verifier,locale:"C"},
 environment:{bash:$bash,awk:$awk,jq:$jq,coreutils:$core,python:$py,timezone:"UTC"},
 output:{path:"report.tsv",sha256:$oh,bytes:$ob,lf:$ol,records:2}}' \
 > "$stage/manifest.json" || exit 12
python3 scripts/verify.py "$src" "$stage" || exit 21
[[ $(hash "$src") == "$in_hash" ]] || exit 21
mh=$(hash "$stage/manifest.json") || exit 12
finish=$(date -u +%Y-%m-%dT%H:%M:%SZ) || exit 12
jq -n -S -c --arg run "$2" --arg start "$start" --arg finish "$finish" --arg mh "$mh" \
 '{run_id:$run,started_at:$start,finished_at:$finish,status:"validated",manifest_sha256:$mh}' \
 > "$stage/audit.json" || exit 12
( cd -- "$stage" && sha256sum report.tsv manifest.json audit.json > checksums.sha256 &&
  sha256sum -c --strict --status checksums.sha256 ) || exit 21
# Same parent, no copy fallback; no racing writers; fixed expected new name.
[[ ! -e $final && ! -L $final ]] || exit 11
mv --no-copy -T -- "$stage" "$final" || exit 23
trap - EXIT INT TERM
printf 'published %s\n' "$2"
BASHCODE
```

Exit policy: 10 invalid invocation/path; 11 destination conflict; 12 setup/tool/read failure; 20 invalid input or AWK failure; 21 verification failure; 23 publication failure. These are this lab's own codes, not universal Linux conventions. Before the commit point, any detected failure must prevent publication; do not infer exact cause from code 20 alone. After a successful rename, a failed acknowledgment or abrupt termination may leave a valid published bundle despite a nonzero caller status. Inspect the intended run ID and verify its contents before retrying; do not assume rollback. The script is explicitly GNU/mawk-specific; on other AWK versions the version probe must be adapted and retested. The final-byte probe uses a checked pipeline with pipefail; decimal 10 is LF. The independent verifier and stable-source assumption remain mandatory. No secret material or personal filesystem paths appear in the generated manifest. An exit trap is not reliable after SIGKILL, system crash or an uncatchable fault; stale stages must be reviewed manually. There is no automatic cleanup of arbitrary existing run directories.

### Block 9 — valid runs, reproducibility and independent golden report

```bash
bash scripts/publish.sh samples.tsv run-one || exit 1
bash scripts/publish.sh samples.tsv run-two || exit 1
printf 'label\tcount\nA\t2\nB\t1\n' > output/golden.tsv || exit 1
cmp -s runs/run-one/report.tsv output/golden.tsv || exit 1
cmp -s runs/run-two/report.tsv output/golden.tsv || exit 1
cmp -s runs/run-one/manifest.json runs/run-two/manifest.json || exit 1
cmp -s runs/run-one/audit.json runs/run-two/audit.json; rc=$?
[[ $rc == 1 ]] || exit 1
( cd runs/run-one && sha256sum -c --strict --status checksums.sha256 ) || exit 1
( cd runs/run-two && sha256sum -c --strict --status checksums.sha256 ) || exit 1
jq -e '.quality.accepted==3 and .quality.rejected==0 and .input.records==3 and .output.records==2' runs/run-one/manifest.json > /dev/null || exit 1
jq -c '{bytes:.input.bytes,lf:.input.lf,records:.input.records,accepted:.quality.accepted,rejected:.quality.rejected,output_records:.output.records}' runs/run-one/manifest.json
printf 'stable manifest equal; run audits differ\n'
```

Expected:

```text
independent report and manifest verified
published run-one
independent report and manifest verified
published run-two
{"bytes":46,"lf":4,"records":3,"accepted":3,"rejected":0,"output_records":2}
stable manifest equal; run audits differ
```

The input has 46 bytes (14-byte header + 11 + 10 + 11). The CSV example has 36 bytes (8 + 14 + 14). The report has 20 bytes (12-byte header + 4 + 4), 3 LF and 2 data rows; label counts sum to 3. Run IDs differ even if wall-clock timestamps coincide. A second run directory is a new audit side effect, so do not call the overall operation idempotent; deterministic report and manifest bytes are the verified property. A retry using an existing ID must not replace that bundle. If a downstream consumer needs a stable pointer, design and verify its update separately (File 37). An external reviewer needs the original fixture, code, contract and environment to reconstruct outputs independently.

### Block 10 — failure injection, trusted reference and original data protection

```bash
# Independent expected hash ledger, captured before the rejected runs.
sha256sum runs/run-one/report.tsv runs/run-one/manifest.json runs/run-one/audit.json runs/run-one/checksums.sha256 > output/prior-run.sha256 || exit 1
for f in bad-label duplicate missing unterminated header-only bad-header bad-byte wide crlf empty; do
  if bash scripts/publish.sh "$f.tsv" "run-bad-$f" > output/reject.stdout 2> output/reject.stderr; then exit 1; fi
  [[ ! -e runs/run-bad-$f && ! -L runs/run-bad-$f ]] || exit 1
done
printf '10 invalid datasets rejected\n'
if bash scripts/publish.sh samples.tsv run-one > /dev/null 2>&1; then exit 1; fi
printf 'existing run ID rejected\n'
# Test independent oracle against incorrect but freshly rehashed report in a disposable copy.
mkdir output/tampered || exit 1
cp runs/run-one/{report.tsv,manifest.json,audit.json,checksums.sha256} output/tampered/ || exit 1
printf 'label\tcount\nA\t1\nB\t2\n' > output/tampered/report.tsv || exit 1
( cd output/tampered || exit 99; sha256sum -c --strict --status checksums.sha256 ); rc=$?
[[ $rc == 1 ]] || exit 1
( cd output/tampered && sha256sum report.tsv manifest.json audit.json > checksums.sha256 && sha256sum -c --strict --status checksums.sha256 ) || exit 1
if python3 scripts/verify.py input/samples.tsv output/tampered > /dev/null 2>&1; then exit 1; fi
printf 'tampered report passes regenerated ledger but fails independent oracle\n'
sha256sum -c --strict --status output/prior-run.sha256 || exit 1
sha256sum -c --strict --status output/original-input.sha256 || exit 1
sha256sum -c --strict --status output/names.sha256 || exit 1
stale=$(find runs -maxdepth 1 -type d -name '.stage.*' -print) || exit 1
[[ -z $stale ]] || exit 1
printf 'original inputs and prior run unchanged; no stale stage\n'
```

Expected:

```text
10 invalid datasets rejected
existing run ID rejected
tampered report passes regenerated ledger but fails independent oracle
original inputs and prior run unchanged; no stale stage
```

The wrong report has the same total and number of output rows as the correct one. A matching regenerated checksum and reconciled total do not prove the label distribution. The independent reference checks the entire report. Failed runs do not produce invented complete manifests; a real failure ledger should record validated counts only where known, sanitized reason, attempted source ID and nonzero status, without leaking content. This lab's sanitized rejection status is sufficient for the exercise but not a production audit trail.

## 7. Troubleshooting, resource and industry applications

| Symptom | Likely explanation | Safe response |
|---|---|---|
| `sha256sum -c` reports missing file | Wrong working directory, missing artifact or changed name | Check authorized root and expected inventory; do not regenerate reference merely to make it pass. |
| Same size, different digest | Different bytes | Compare a bounded trusted copy; inspect encoding and record changes. |
| Digest matches but schema fails | Trusted digest identifies invalid bytes | Reject on contract; ask data owner to correct and issue new version. |
| Count discrepancy | Headers, missing final LF, embedded newline or invalid framing | Parse under correct dialect and reconcile logical records. |
| Manifest hashes vary between identical datasets | Run timestamp, order, serialization, tool version or code changed | Compare stable fields, check explicit ordering and environmental dependencies. |
| Unknown extra files | Ledger incomplete | Compare exact inventory independently before hashing and verification. |
| `-c -z` fails | Different GNU record serialization | Use escaped GNU checksum list or a purpose-built NUL reader; don't translate arbitrary path bytes naively. |
| Input changes during read | Snapshot assumption violated | Stop; use immutable version or controlled snapshot. Before/after hash checks cannot eliminate TOCTOU. |
| Prior run ID exists | Retry or collision | Verify existing bundle and decide explicit new ID; never overwrite arbitrarily. |
| Recomputed audit digest matches | The record is internally consistent | Establish trust separately; check signature/immutable external anchor when available. |

**Trade-offs:** SHA-256 adds CPU and read I/O; content-addressed storage can avoid unnecessary duplicate processing but requires metadata and trust. A streaming digest has bounded working state but an inventory or JSON array may grow with file count. Hash compressed bytes for transport integrity and optionally separately hash decoded canonical content for semantic dataset identity; declare which representation the digest covers. Never assume equal compressed size or checksum means identical decoded contents under a different codec. Normalize only authorized data with a stated contract. For large pipelines, calculate admission, keep original input read-only, bound scratch, avoid scanning outside scope, and record stable environment/configuration. Failure must not publish partial output. Manifest logs must not expose secrets or personal data; even filenames and hashes may be sensitive.

**Applications:** In software engineering, reproducible build artifacts can be compared against independently produced hashes. In data engineering, a snapshot manifest identifies ingestion batches and schema contracts. In DevOps/SRE, release inventories and log summaries help diagnose changes. In ML/MLOps, dataset IDs, label counts and preprocessing version distinguish data changes from model changes. In AI inference infrastructure, a sanitized evaluation dataset and metric report can be bound to the same input snapshot and configuration. In cloud and distributed systems, immutable object version IDs, authenticated provenance and managed metadata systems extend these foundations; their concurrency, access-control and distributed consistency mechanisms are beyond this lesson. A manifest alone cannot guarantee regulatory compliance or model quality.

## 8. Independent practice, assessment and evidence

### Guided-to-independent exercises

1. Predict the size, LF and logical count of `x\ny\nz` and `x\ny\nz\n`; run a fresh fixture and verify. Explain the different hashes.
2. Add one synthetic file with a newline and leading dash in its basename under a new private tree. Construct NUL-safe inventory, independently enumerate the exact expected paths, and check a trusted checksum list. Add an unlisted file and show why the old list still passes; detect it with the separate inventory check.
3. Build an alternate valid dataset of four unique samples with counts A=1 B=3. Predict report bytes, label totals and manifest counts. Run publisher using a new approved run ID, verify with manual golden output, reproduce twice. Use a fresh lab; do not modify original fixture.
4. Inject duplicate ID, bad label, missing field and missing final LF. Predict rejection, record stderr/status, verify existing bundle and input hashes unchanged. Add an all-B dataset and explain why A=0 is valid rather than missing.
5. Alter only audit time in a disposable copy. Compare manifest and audit digests; explain why the stable report can remain equivalent while the audit integrity ledger changes. Do not alter published original.
6. Propose a manifest for compressed JSONL input, distinguishing compressed byte count/hash, decompressed byte count/hash, parsed event count, rejection count and unique request count. Explain what must be independently verified and what can be unknown after failure. No real logs.
7. Design an out-of-band trusted root: identify who supplies expected manifest digest, which artifact/version it binds, and where the evidence is retained. Explain why a digest stored next to untrusted content is insufficient. Conceptual only; no signing keys or secret retrieval needed.

### Knowledge checks with answer cues

| Question | Answer cue |
|---|---|
| Why 64 hexadecimal characters? | 256 bits / 4 bits per hex character. |
| Does same file size imply same digest? | No; bytes may differ at same length. |
| Why count logical records with a parser? | Quoted multiline fields and framing change line/record relation. |
| Can a correct hash identify a malformed dataset? | It identifies bytes, not validity. |
| Does `--strict` check expected inventory? | No; checks list grammar and listed files, not expected membership. |
| Why exclude timestamps from stable manifest? | They vary between runs independent of input content. |
| Is jq sorted compact JSON RFC 8785? | No; precise canonicalization rules differ. |
| Why is a regenerated hash not authenticity evidence? | An attacker can update unsigned content and reference together. |
| What is unknown when parsing fails before complete framing? | Logical count may be unknown; never invent it. |
| Why hash scripts and config? | Bind processing identity; versions alone are insufficient. |
| Does same report imply reproducible overall run? | Not necessarily; verify input, contract, environment and intended equivalence. |
| Does directory rename imply durable publication? | No; synchronization and filesystem/storage guarantees are separate. |

### Mastery gate (proposed)

Score 100: concept distinctions 20; count/size/digest calculations 15; safe filename/inventory handling 15; manifest schema and provenance design 15; independent report/reproduction 20; failure tests and preservation 15. Minimum 80 overall, at least 70% per category (rounding defined by assessor); any unsafe action, unverifiable provenance claim, missing required checksum/record validation, silent loss or failed publication protection is a veto. Theory alone cannot pass live mastery. Use unseen fixture and manual oracle, consult manuals after predicting results, defend your design without AI. Reattempt weak categories before labs/projects. Evidence: command/version/locale register; input fixture digest and scope; expected counts; actual stdout/stderr/status; manifest and audit artifacts; exact comparison of stable outputs; negative test matrix; failure cleanup and limits. Record learner status as pending until performed. Never submit real sensitive data.

## 9. Authoring execution evidence

**Actual reference execution, not learner execution:** Debian GNU/Linux 13, Bash 5.2.37, GNU Coreutils 9.7, jq 1.7, mawk 1.3.4 (20250131), CPython 3.13.5. Each full suite ran in a new private temporary directory as UID 65534 (nobody), with restricted PATH, LC_ALL=C, TZ=UTC, no network or installations. All ten Bash fences were extracted from this document and syntax-checked, then executed in order in one dedicated Bash process (20-second aggregate harness timeout; supplemental harness 15 seconds). The 10-second single-demo budget is a learner planning recommendation, not an individually enforced timeout in this run. No host configuration changes or prior lesson edits. No actual memory or throughput benchmarks. The harness cleaned only its owned temporary workspace after checks.

| Block | Observed result | Review |
|---|---|---|
| 1 | Private fixtures ready; 15 input files in baseline checksum ledger | Pass |
| 2 | `input/group.txt: OK`, 14 bytes, 3 LF | Pass |
| 3 | 7/1 and 8/2 bytes/LF for final-newline pair; CSV 36/4 and 2 data records | Pass |
| 4 | Modified same-size copy and missing listed copy rejected; unrelated extra artifact not rejected by one-file ledger | Pass |
| 5 | Four exact sorted NUL path records, escaped checksum list checked; `-c -z` rejected | Pass |
| 6 | Equal normalized JSON bytes; incorrect report passes its newly created ledger but fails golden comparison | Pass |
| 7 | Independent verification helper created | Pass |
| 8 | Publisher script created, exercised by Blocks 9–10 | Pass |
| 9 | Two successful runs, 46 bytes, 4 LF, 3 accepted, 0 rejected, 2 output data rows; exact golden report and stable manifest equality; different audit bytes | Pass |
| 10 | 10 invalid datasets and existing run ID rejected; regenerated ledger passes tampered report, oracle rejects; original 15 inputs, four named fixtures and prior bundle verified; no stale staging directory | Pass |

**Exact stdout:** all ten final blocks matched the expected outputs (empty stdout for Blocks 7 and 8, as they create scripts). All ten block statuses were 0. The intentional missing-file test emitted `sha256sum: output/copy.txt: No such file or directory` on stderr even with `--status`; do not assume every diagnostic is suppressed. Project error messages were redirected to the private sanitized rejection evidence files; no raw log payloads used. Tests check specific scenarios and do not certify all shell commands, file formats or storage behavior.

Supplemental execution checks (separate non-root invocation after the ten blocks):

| Case | Expected / observed |
|---|---|
| Existing dangling symlink run ID | Exit 11; symlink remains |
| Path traversal input argument | Exit 10; no run directory |
| Manifest with incorrect record count and unchanged report | Independent verifier exit 22 |
| Valid all-B dataset | Report `A=0, B=1` matches exact manual oracle |
| Malformed checksum ledger containing one otherwise valid entry | GNU `--strict` returned 1 |
| Missing file with another listed present file | `--ignore-missing` returned 0; do not use for mandatory complete inventories |

Two SHA-256 known-answer vectors checked: empty input → `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`; `abc` (no LF) → `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. These are bounded known-answer tests, not exhaustive algorithm conformance.

Independent harness recomputed three successful bundles' manifest SHA-256 values, verified the corresponding audit link, checked input hashes with Python hashlib, confirmed audit run ID/status and exact three-item checksum-list membership. Three report oracles: baseline run one, baseline run two and all-B supplemental run. Two stable manifest files were byte-identical. Example actual input digest for samples.tsv: `a8c012be73279b87e251c291cfc818274237a05b82394f7882ead391e685dc7f`; actual report digest: `28ae0067306a504b5a20d23b43ec3ee133eec14b079576f86e4fcbb344ba93ff`. These values bind the particular fixture bytes, not trust in their provenance.

**Independent arithmetic review:** 14=5+5+4, CSV 36=8+14+14, TSV 46=14+11+10+11, report 20=12+4+4; 120,000,000/1,048,576=114.44091796875; 120/50=2.4; 20/1000=0.02; 980−100=880; 640,000/1024=625; 256/4=64. Baseline group reconciliation: 2+1=3. No performance estimate represented as a measurement.

**Correction and re-review:** first execution identified predicted CSV and TSV sizes of 33 and 44 that were wrong. Corrected to 36 and 46, then verified exact stdout. Replaced process-substitution final-byte test with a checked tail/od pipeline, made count reads and fixture/helper creation failures explicit, required `cmp` difference status 1 rather than accepting arbitrary errors, and distinguished precommit failures from postcommit acknowledgment failures. Added independent checks of the audit binding and missing/malformed checksum list behavior. Reran all ten blocks and supplemental checks after corrections. All 19 prior generated Markdown files (20–38) were compared to SHA-256 digests captured before authoring and are unchanged. No unresolved known failed bounded test remains. Broader verification remains conditional as specified below.

## 10. Source register and verification boundary

Research date: 2026-12-06. The following sources were retrieved as search extracts or opened pages. References are targeted corroboration, not a claim that every document was read in full. Local GNU version behavior takes precedence over untested newer features. The direct GNU sha2 utilities and checksum-options HTML pages failed retrieval; corroborating distribution and Linux manuals, NIST and execution checks were used instead.

- [S1] NIST FIPS 180-4 Secure Hash Standard (search extract): https://csrc.nist.gov/pubs/fips/180-4/upd1/final — standardized SHA-2 digest algorithms; NIST glossary https://csrc.nist.gov/glossary/term/sha_256.
- [S2] Debian GNU `sha256sum(1)` (search extract, unstable; verify installed version): https://manpages.debian.org/unstable/coreutils/sha256sum.1.en.html — list/check options and output format.
- [S3] Linux `sha256sum(1)` (search extract): https://man7.org/linux/man-pages/man1/sha256sum.1.html — strict verification, filename escaping, text/binary mode. Ubuntu corroboration https://manpages.ubuntu.com/manpages/noble/man1/sha256sum.1.html.
- [S4] Reproducible Builds definition (search extract): https://reproducible-builds.org/docs/definition/ — inputs, environment and instructions for bitwise reproduction; applied here by analogy to local datasets.
- [S5] SLSA provenance v1.2 (search extract): https://slsa.dev/spec/v1.2/build-provenance — build provenance and trusted builder; lesson is not a SLSA-compliant attestation.
- [S6] Debian GNU `wc(1)` (search extract): https://manpages.debian.org/trixie/coreutils/wc.1.en.html — counts newlines and bytes.
- [S7] GNU Findutils unusual filenames (search extract): https://www.gnu.org/software/findutils/manual/html_node/find_html/Unusual-Characters-in-File-Names.html — NUL-safe path enumeration; Debian find https://manpages.debian.org/trixie/findutils/find.1.en.html.
- [S8] GNU sort invocation (search extract, newer manual): https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html — NUL records and sorting; tested installed GNU version separately.
- [S9] jq 1.7 reference (search extract): https://jqlang.org/manual/v1.7/ — compact output, key ordering, parameter binding; corroborating source https://github.com/jqlang/jq/blob/master/docs/content/manual/v1.7/manual.yml.
- [S10] RFC 8785 JCS (search extract): https://www.rfc-editor.org/rfc/rfc8785.html — exact canonicalization distinct from jq serialization; RFC 8259 https://www.rfc-editor.org/rfc/rfc8259.html — JSON types, unordered objects and interoperability.
- [S11] JSON Lines format (opened): https://jsonlines.org/ — UTF-8, per-line JSON, LF/CRLF and optional final LF.
- [S12] Linux rename(2) (search extract): https://man7.org/linux/man-pages/man2/rename.2.html — namespace semantics and filesystem restrictions; durability is not tested and is covered in File 37.

- [S13] GNU cmp manual via Linux man-pages (search extract): https://man7.org/linux/man-pages/man1/cmp.1.html — byte equality and statuses.
- [S14] Debian trixie GNU mv manual (search extract): https://manpages.debian.org/trixie/coreutils/mv.1.en.html — no-copy behavior; option verified locally.
- [S15] Python hashlib 3.13 reference (search extract): https://docs.python.org/3.13/library/hashlib.html — SHA-256 reference checker; Python CSV reference https://docs.python.org/3/library/csv.html (search extract; version may differ).
- [S16] GNU Bash Pipelines (search extract): https://www.gnu.org/software/bash/manual/html_node/Pipelines.html — pipefail; command substitution https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html.

Source verification limitations: not every command behavior independently corroborated from two complete primary texts. SHA-256 implementation correctness is checked against bounded known vectors, not full cryptographic conformance; no signing or attestation verification, platform equivalence or adversarial concurrency test. See final freeze gate.

## 11. Mandatory QA, correction and freeze review

Scope-specific review uses all original prompt criteria. Module-wide criteria not owned by File 39 are explicitly deferred to the owning lesson/lab/project; they are **not** reported as passes. Structural match of three available target subtrees does not verify contents of all earlier files. Tested = bounded authoring observations only, Reviewed = design/content checked, Conditional = outstanding verification, Deferred = outside this individual lesson's ownership. No learner mastery claim.

| # | Original review criterion | Status | Basis / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | File-specific requirements addressed; strict freeze not satisfied. |
| 2 | Curriculum alignment | Reviewed | §1 prerequisites and downstream handoff. |
| 3 | Project tree coverage | Structural pass | 59-entry target tree matches all three available references; no full module-content claim. |
| 4 | Topic completeness | Reviewed | §§1–8 cover assigned File 39 objectives. |
| 5 | Technical accuracy | Conditional | Documentation and bounded tests; exhaustive behavior verification outstanding. |
| 6 | Source verification | Conditional | §10 targeted corroboration; two direct GNU pages unavailable. |
| 7 | Learning sequence | Reviewed | §1 progression; §5 guided blocks then §6 independent oracle. |
| 8 | Beginner accessibility | Reviewed | Byte/count explanations and supplied helper, no Python prerequisite. |
| 9 | Technical depth | Reviewed | Stable manifest, provenance trust and resource trade-offs within scope. |
| 10 | Text and binary data accuracy | Tested | §5 Blocks 2–3 distinguish byte and LF counts. |
| 11 | Character encoding accuracy | Reviewed | ASCII subset of UTF-8, BOM/CR changes digest; full encoding belongs to SC07. |
| 12 | Data-volume calculation accuracy | Tested | §4 and §9 hand calculations corrected and checked. |
| 13 | Large-file inspection | Reviewed | §4 full hash scan versus limited previews; detailed lesson 03 reused. |
| 14 | Grep accuracy | Deferred | Owned by Files 04–05; not re-taught or certified here. |
| 15 | Regular expression accuracy | Tested | Restricted ASCII grammar in project, negative fixtures. |
| 16 | Shell quoting accuracy | Tested | Quoted path arguments and explicit argument checks, §5–6. |
| 17 | Ripgrep accuracy | Deferred | Owned by File 07; not re-taught or certified here. |
| 18 | Field-extraction accuracy | Tested | AWK exact TSV fields and independent reference. |
| 19 | Dataset combination accuracy | Deferred | Owned by File 09; not re-taught or certified here. |
| 20 | Sorting accuracy | Tested | C locale NUL path ordering, Block 5. |
| 21 | Locale-dependent behavior | Reviewed | Explicit LC_ALL=C and TZ=UTC; other locales not tested. |
| 22 | Deduplication accuracy | Tested | Duplicate sample ID rejects in project; no deduplication by hash. |
| 23 | Character transformation | Deferred | Owned by File 12; not re-taught or certified here. |
| 24 | Sed accuracy | Deferred | Owned by Files 13–14; not re-taught or certified here. |
| 25 | Safe file editing | Tested | Private staging only; existing inputs and published bundle preserved. |
| 26 | AWK processing accuracy | Tested | AWK header and field validation in Block 8. |
| 27 | AWK transformation accuracy | Tested | AWK label counts; independent byte oracle. |
| 28 | Aggregation accuracy | Tested | Counts A=2 B=1; all-B boundary case. |
| 29 | Bulk-processing accuracy | Tested | find/sort/xargs NUL pipeline on four paths. |
| 30 | Filename-handling safety | Tested | Space, newline, backslash and dash path examples; not race-proof. |
| 31 | Stream splitting and formatting | Deferred | Owned by Files 20–21; not re-taught or certified here. |
| 32 | Binary inspection accuracy | Tested | Final byte od probe, byte counts; binary inspection depth belongs to File 22. |
| 33 | Encoding-conversion accuracy | Deferred | Owned by File 23; not re-taught or certified here. |
| 34 | Base64 accuracy | Deferred | Owned by File 24; not re-taught or certified here. |
| 35 | Line-ending normalization | Tested | CRLF rejection, final-LF distinctions; conversion not re-taught. |
| 36 | CSV and TSV accuracy | Tested | CSV record count and restricted TSV contract, not exhaustive dialect conformance. |
| 37 | Structured CSV parsing | Reviewed | Supplied Python reference for fixed CSV; csvkit/Miller execution remains File 27 gate. |
| 38 | JSON format accuracy | Reviewed | JSON serialization and distinct RFC 8785 requirements; exhaustive conformance deferred. |
| 39 | Jq processing accuracy | Tested | jq construction, sorted compact keys, safe argument binding. |
| 40 | JSONL processing accuracy | Reviewed | JSONL count distinctions and compressed JSONL exercise; no new full parser. |
| 41 | YAML processing accuracy | Deferred | Owned by File 31; not re-taught or certified here. |
| 42 | Yq implementation compatibility | Deferred | Owned by File 31; not re-taught or certified here. |
| 43 | Compressed-stream processing | Reviewed | Compressed versus decompressed hash scope; full codec tests belong to File 32. |
| 44 | Log-processing accuracy | Reviewed | Log manifest handoff; no new full log parser. |
| 45 | Data-validation accuracy | Tested | 10 invalid datasets; independently verified counts and format. |
| 46 | Data-transformation correctness | Tested | Wrong distribution with identical total rejected. |
| 47 | Streaming and memory behavior | Reviewed | Hash fixed algorithmic state; whole inventory may grow; no RSS measurement. |
| 48 | Pipeline failure handling | Tested | Checked stages and failures, prior run preserved; File 36 reused. |
| 49 | Safe output publication | Tested | Same-parent directory publication, rejection and collision checks; no durability claim. |
| 50 | Idempotency and reproducibility | Tested | Two stable manifests byte-identical; separate audit IDs; no overall run idempotency claim. |
| 51 | Large-data processing | Reviewed | Hash full scan estimates and external inventory sort handoff; no large benchmark. |
| 52 | Data provenance accuracy | Reviewed | Provenance scope, authority and trust boundary; no authentication claim. |
| 53 | Data-integrity verification | Tested | Tamper, missing paths, regenerated ledger and independent semantic checks. |
| 54 | ETL project accuracy | Deferred | Full transaction ETL belongs to Projects/01. |
| 55 | ML dataset profiling | Tested | Lesson-level synthetic profiling report and manifest; full Projects/02 pending. |
| 56 | AI inference log-analysis project | Deferred | Full AI log project belongs to Projects/03. |
| 57 | Command and pipeline verification | Tested | 10/10 actual Bash blocks, supplemental tests and syntax checks; bounded only. |
| 58 | Platform compatibility | Conditional | GNU/mawk reference environment only; other platforms require retest. |
| 59 | Troubleshooting methodology | Reviewed | §7 diagnostics and safe escalation. |
| 60 | Evidence integrity | Reviewed | §9 actual results separate from predictions, estimates and pending work. |
| 61 | Practical applicability | Reviewed | Guided project and independent practical exercises. |
| 62 | Practical safety and accessibility | Conditional | Private non-root fixtures and alternative theory; hard isolation not tested. |
| 63 | Data protection | Tested | 15 original inputs, four named fixtures, prior bundle and previous lessons preserved. |
| 64 | Security and privacy | Reviewed | No secrets or real datasets; path trust and TOCTOU limits explicitly stated. |
| 65 | Redaction correctness | Deferred | Owned by File 14 and Lab 02; not re-taught or certified here. |
| 66 | Resource and cost awareness | Reviewed | Bounded 1 MiB input, 100 MiB proposed scratch and time budgets; no paid resources. |
| 67 | Laboratory coverage | Deferred | Lab files generated separately; §1 describes reuse. |
| 68 | Practical project coverage | Deferred | Full projects not implemented in this topic; only lesson mini-project tested. |
| 69 | Supporting document coverage | Deferred | README, cheat sheet and assessment support files scheduled separately. |
| 70 | Prerequisite management | Conditional | Available references used; exact older upstream revision unavailable. |
| 71 | Scope management | Reviewed | §1 scope avoids enterprise provenance and distributed systems. |
| 72 | Learning outcomes | Reviewed | Observable learning outcomes §1. |
| 73 | Assessment coverage | Reviewed | Independent practice and mastery rubric §8; learner results pending. |
| 74 | Industry relevance | Reviewed | §7 applied local engineering contexts and trade-offs. |
| 75 | Structural consistency | Structural pass | Exact requested filename, location and original tree retained. |
| 76 | Objective fulfillment | Conditional | Assigned design and bounded tests complete; unconditional freeze withheld. |

**Review totals:** Conditional: 7; Deferred: 16; Reviewed: 25; Structural pass: 2; Tested: 26. All 76 criteria accounted for; not all are passed.

**Freeze decision:** reviewed candidate, unconditional freeze withheld. Outstanding exact older curriculum reference revision, exhaustive multi-source and cross-platform checks, full parser and cryptographic conformance, hostile filesystem/race testing, actual durability, complete resource isolation, independent environment pinning and signed provenance verification. Larger and full module lab/project assessments remain pending. Do not modify the original module tree or preceding files. Any later corrections require explicit authorization, versioning and re-review. The numbered topic files end here; remaining labs, projects and supporting files must still be generated and reviewed one at a time. Next scheduled file: `Labs/01-search-and-filter-source-and-log-files.md` (40/59, subject to unresolved freeze requirements).
