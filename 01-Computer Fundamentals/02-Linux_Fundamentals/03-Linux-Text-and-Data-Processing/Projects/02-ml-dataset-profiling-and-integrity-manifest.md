# Project 02 — ML dataset profiling and integrity manifest

**Version:** 1.0 | **Status:** reviewed reference candidate; learner implementation and unconditional freeze pending

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`

## 1. Mission and business problem

A fictional ML platform team receives synthetic labeled text samples for a later training workflow. Before handing a snapshot to the modeling team, it needs an auditable inventory: how many samples exist, which labels occur, whether required values are missing, whether IDs repeat, and whether the bytes match the approved snapshot. A dataset that is syntactically readable can still be unsuitable. Build a local Linux pipeline that performs these checks, generates a deterministic profile and integrity manifest, rejects invalid batches and preserves the last valid published result. No model is trained and no feature engineering, sampling strategy, statistical inference, cloud service or real personal data is involved.

This project implements the original roadmap's **TSV or JSONL** choice using the simple TSV route. JSONL adaptation is an independent extension, not a second required implementation. CSV is a format-awareness exercise plus an optional native-parser extension. Read Lessons 01–03, 08–11, 17, 22–30, 34–39 and Labs 03, 05, 06, 08. They own the foundational theory; this project integrates their outputs. Project 01 owns transaction ETL; Project 03 owns AI inference logs. Do not reproduce those systems here.

### Entry check and learning outcomes

Before coding, explain: bytes versus Unicode characters versus logical records; why `wc -l` counts newline bytes; why `uniq` alone misses nonadjacent duplicates; why an empty field differs from a missing column; why a valid hash does not prove label correctness; why a pipeline can produce partial output on failure; why atomic rename is not durable multi-file commit. If any answer is unclear, revisit the corresponding upstream lesson. At completion, independently specify the schema, validate and reconcile a batch, measure deterministic counts, verify a trusted checksum, distinguish profile from run evidence, reproduce an output from a fresh workspace, and defend limitations.

Suggested learning allocation: 25 minutes contract/oracle, 40 minutes build, 45 minutes failure tests, 35 minutes manifests and reproduction, 55 minutes independent challenge and defense (200 minutes plus remediation). This is an estimate of learner effort, not a promised delivery time.

## 2. Requirements, scope and architecture

Functional requirements:

- Admit only private, synthetic input and bounded file sizes; retain raw bytes unchanged.
- Record byte count, LF count, logical data-row count, label frequencies, missing ID/label/text, invalid fields, duplicate-ID rows, union of invalid rows and actual batch acceptance/rejection counts.
- Reject the entire batch on any invalid row or structural failure. Do not silently drop records, impute labels, remove duplicates or repair encoding.
- Calculate using AWK, serialize with jq, compare an independent supplied Python oracle, and recheck raw bytes before publishing.
- Bundle the stable profile and manifest into a single JSON artifact; keep timestamps and run IDs in separate evidence files. Verify exact reruns and hash changes on altered copies.

Nonfunctional requirements: ordinary user only, no network/install, no private data or raw text in diagnostics, explicit C locale, fixed schema version, ≤1 MiB input, ≤10 MiB fixture/test workload, ≥10 MiB scratch admission, 1000 logical records, bounded 10-second stage timeouts, one writer in a private trusted local workspace. These are learning limits, not hard OS memory/disk quotas. No concurrent hostile mutation, signed provenance infrastructure or crash-consistency claims.

```text
immutable synthetic snapshot + declared schema
             |
       admission + hash + wc
             |
       structural / byte check ---- reject: counts unknown if unparseable
             |
       produce --> AWK profile --> jq -cS --> staged profile
          |            |               |
          +------------+---------------+  immediate PIPESTATUS
                                       |
           independent Python profile + reconciliation + input rehash
                                       |
                 invalid rows? -------+---- yes: diagnostic ledger, no publish
                                       no
                                       |
                 stable profile + manifest (one JSON document)
                                       |
                 same-directory stage + compare + rename/no-op
                                       |
                       verified published bundle
                                       |
              separate run audit (run ID, time, status, bundle hash)
```

One file is the atomic publication unit. Audit records are separate, so failure after rename requires reconciliation, not a claim that the old file is restored. A trusted private directory and single writer are prerequisites; path checks are not race-proof authorization. The project uses a synthetic source identity plus content hash, not a signed attestation.

## 3. Data contract and manual oracle

| Dimension | Contract version `samples-tsv-v1` |
|---|---|
| Format | Exact header `id<TAB>label<TAB>text`, literal TAB separator, exactly three columns, LF terminates every row |
| Encoding | Strict UTF-8 decoding first; v1 deliberately restricts bytes to printable ASCII plus TAB/LF (therefore no CR, NUL, BOM, non-ASCII characters or quote-based escaping) |
| ID | `s[0-9]{1,12}`, string identity; s01 and s1 distinct; valid IDs must be unique |
| Label | A or B, case sensitive; mutually exclusive |
| Text | 1–128 printable ASCII characters, not whitespace-only, no double quote; no embedded TAB or LF |
| Missing | Empty or all ASCII spaces in an existing field; absent columns are structural errors, not silently filled |
| Duplicate | Every later occurrence of a syntactically valid ID counts once, even if another field is invalid; no arbitrary winner; duplicate text under different IDs is permitted |
| Cardinality | 1–1000 data rows; header excluded; blank lines fail row width; mandatory final LF |
| Reject policy | Whole batch; even rows without individual defects are not accepted if any row fails |
| Output | `output/bundle.json`: compact sorted-key JSON, one LF; profile + manifest; no raw text or sample IDs |
| Provenance | Local relative source path, `synthetic-fixture` origin, source hash, schema, parameters, tool versions, script hashes, profile digest |

The structural checker refuses the entire batch when bytes/framing/width/header/cardinality are outside the contract; logical row and rejected-row counts are then recorded as **unknown**, not invented from LF counts. A validly framed dataset with invalid label/ID/text still has a known count and can be profiled diagnostically before being rejected. Missingness is a deliberate measurement rather than a replacement value. Empty text is not an empty file. The label vocabulary is fixed; no automatic case normalization. A valid label does not prove the annotation is correct in the real world. The text restriction is educational; real Unicode and multiline text require a format-aware versioned contract.

Baseline:

| id | label | text |
|---|---|---|
| s1 | A | alpha |
| s2 | B | beta |
| s3 | A | gamma |

Hand calculation: three logical data rows, four LF characters including header, 46 bytes (14 header + 11 + 10 + 11; verify exact lengths: `id` 2 + TAB 1 + `label` 5 + TAB 1 + `text` 4 + LF 1 = 14; s1 row 2+1+1+1+5+1=11, s2 row=10, s3 row=11; total 46). Label A count 2, B count 1. A proportion 2/3 ≈ 66.67%; B 1/3 ≈ 33.33%. Missing and duplicates 0. This is a descriptive frequency on the three rows, not evidence of population balance or model performance.

Reconciliation for structurally valid data:

- `records = label_A + label_B + missing_label + invalid_label` (label categories mutually exclusive).
- `invalid_rows` is the union of rows with at least one violation. Do not add overlapping missing/duplicate/invalid counters as if disjoint.
- `row_valid = records - invalid_rows`. If invalid_rows > 0, `accepted=0`, `rejected=records`; otherwise `accepted=records`, `rejected=0`.
- A structurally rejected file has unknown logical counts under this contract. Record physical bytes/LFs only when independently measured.
- `duplicate_id_rows` counts repeats after the first valid ID, not every member of a duplicate group nor distinct duplicated keys. It is not a near-duplicate text or train/test leakage detector.

For a single-byte change, file size and record counts can remain unchanged but SHA-256 changes. The 256-bit digest has 64 hex characters. Hash over bytes; it does not authenticate source or imply semantic validity. A deliberately wrong label can be hashed and its new checksum verified successfully. Profile hash is over the compact sorted-key JSON profile including final LF; this serialization is defined for this bounded integer/string schema, not claimed to be RFC 8785 canonical JSON.

## 4. Workspace and execution conventions

Run B01–B10 in order in the **same Bash session**. Read each block first. No sudo, installation or real dataset. A supplied Python helper is an independent reference route, not a Python curriculum prerequisite. Use a fresh private working directory, no symbolic links in parent directories, no other writers. Stop on unexpected results. All tests operate on generated inputs. Save evidence before cleanup. The author uses a separate outer timeout and non-root runner; your shell must also be non-root. Optional native CSV tools are not installed in the authoring environment; do not substitute comma splitting.

### B01 — environment admission

```bash
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $(id -u) != 0 ]]
for t in awk jq python3 wc sha256sum cmp mktemp mv stat timeout df du grep sort uniq cut cat cp mkdir chmod ln rm rmdir date find od; do
    command -v "$t" >/dev/null
done
WORK=$(mktemp -d)
cd "$WORK"
mkdir input fixtures scripts output evidence
mv --help > evidence/mv-help.txt
grep -F -- '--no-copy' evidence/mv-help.txt >/dev/null
avail=$(df -Pk . | awk 'NR==2{print $4}')
[[ $avail =~ ^[0-9]+$ && $avail -ge 10240 ]]
printf 'workspace admission passed\n'
```

Expected stdout: `workspace admission passed`. Record tool versions (Bash, AWK implementation, jq, Python, coreutils) and filesystem. GNU rename-only option is required here; older versions need a separately tested rename-only equivalent, not silent copy fallback. `df` is an admission snapshot, not a reservation.

### B02 — baseline, independent fixture and negative tests

```bash
printf 'id\tlabel\ttext\ns1\tA\talpha\ns2\tB\tbeta\ns3\tA\tgamma\n' > input/samples.tsv
printf 'id\tlabel\ttext\ns10\tB\tdelta\ns11\tB\tepsilon\ns12\tA\tzeta\ns13\tB\tdelta\n' > fixtures/independent.tsv
python3 - <<'PY'
from pathlib import Path
h=b'id\tlabel\ttext\n'
base=Path('input/samples.tsv').read_bytes()
cases={
 'duplicate': base+b's1\tB\tdelta\n',
 'missing_label': h+b's1\t\talpha\n',
 'missing_text': h+b's1\tA\t\n',
 'missing_id': h+b'\tA\talpha\n',
 'space_label': h+b's1\t  \talpha\n',
 'space_text': h+b's1\tA\t   \n',
 'bad_label': h+b's1\tC\talpha\n',
 'case_label': h+b's1\ta\talpha\n',
 'bad_id': h+b'x1\tA\talpha\n',
 'long_id': h+b's1234567890123\tA\talpha\n',
 'long_text': h+b's1\tA\t'+b'x'*129+b'\n',
 'quoted_text': h+b's1\tA\t"alpha"\n',
 'overlap': h+b's1\tA\talpha\ns1\t\t\n',
 'empty': b'', 'header_only': h,
 'wrong_header': base.replace(b'id\tlabel',b'ID\tlabel',1),
 'short_row': h+b's1\tA\n', 'wide_row': h+b's1\tA\talpha\textra\n',
 'blank_row': base+b'\n', 'no_final_lf': base[:-1],
 'crlf': base.replace(b'\n',b'\r\n'),
 'invalid_utf8': h+b's1\tA\t\xff\n',
 'nonascii_utf8': h+'s1\tA\tcafé\n'.encode(),
 'nul': h+b's1\tA\ta\x00b\n', 'bom': b'\xef\xbb\xbf'+base,
 'oversize': b'x'*(1048577),
 'too_many': h+b''.join(f's{i}\tA\tx\n'.encode() for i in range(1001)),
 'boundary': h+b''.join(f's{i}\tA\t'.encode()+b'x'*128+b'\n' for i in range(1000)),
 'distinct_ids': h+b's01\tA\tx\ns1\tB\tx\n',
 'reordered': h+b's3\tA\tgamma\ns1\tA\talpha\ns2\tB\tbeta\n',
 'altered': base.replace(b'alpha',b'Alpha',1),
 'relabelled': base.replace(b's1\tA',b's1\tB',1),
}
for name,data in cases.items():
    Path(f'fixtures/{name}.tsv').write_bytes(data)
Path('fixtures/multiline.csv').write_bytes(b'id,label,text\r\ns1,A,"alpha\r\nbeta"\r\ns2,B,gamma\r\n')
PY
printf 'bytes=%s LF=%s\n' "$(wc -c < input/samples.tsv)" "$(wc -l < input/samples.tsv)"
[[ $(wc -c < input/samples.tsv) -eq 46 && $(wc -l < input/samples.tsv) -eq 4 ]]
# Fixed fixture paths, all synthetic. Record initial hashes before analysis.
sha256sum input/*.tsv fixtures/*.tsv fixtures/*.csv > evidence/inputs.sha256
[[ $(du -sk input fixtures | awk '{s+=$1} END{print s}') -le 10240 ]]
printf 'fixtures ready\n'
```

Expected stdout:

```text
bytes=46 LF=4
fixtures ready
```

The two `wc` substitutions are illustrative; the publisher explicitly checks their command statuses. The `du` test measures allocated blocks and is not a hard quota. Inspect bytes using `od -An -tx1 -N 32 input/samples.tsv`; never dump production records. The multiline CSV has two logical data rows but four LF bytes including header and embedded newline. Its proper parsing is demonstrated in B10. The fixture ledger is made before any analysis; the source path and checksum in a manifest are not a substitute for this independently retained ledger.

### B03 — independent framing and semantic oracle

```bash
cat > scripts/oracle.py <<'PY'
import csv, io, json, re, sys
from pathlib import Path

# Supplied bounded checker; no dynamic evaluation or external packages.
def fail():
    print('structural validation failed; logical counts unknown', file=sys.stderr)
    raise SystemExit(65)

def read_rows(path):
    try:
        with Path(path).open('rb') as f:
            raw=f.read(1048577)
        if not 0 < len(raw) <= 1048576:
            fail()
        raw.decode('utf-8', errors='strict')
        if any(b not in (9,10) and not 32 <= b <= 126 for b in raw):
            fail()
        if not raw.endswith(b'\n'):
            fail()
        rows=list(csv.reader(io.StringIO(raw.decode('ascii'), newline=''),
                             delimiter='\t', quoting=csv.QUOTE_NONE, strict=True))
        if not rows or rows[0] != ['id','label','text']:
            fail()
        rows=rows[1:]
        if not 1 <= len(rows) <= 1000 or any(len(r)!=3 for r in rows):
            fail()
        return rows
    except (OSError, UnicodeError, csv.Error):
        fail()

def profile(rows):
    p=dict.fromkeys(('records','label_A','label_B','missing_id','missing_label',
                     'missing_text','invalid_id','invalid_label','invalid_text',
                     'duplicate_id_rows','invalid_rows','row_valid','accepted','rejected'),0)
    seen=set()
    for ident,label,text in rows:
        p['records']+=1
        bad=False
        if not ident.strip(' '):
            p['missing_id']+=1; bad=True
        elif not re.fullmatch(r's[0-9]{1,12}',ident):
            p['invalid_id']+=1; bad=True
        else:
            if ident in seen:
                p['duplicate_id_rows']+=1; bad=True
            seen.add(ident)
        if not label.strip(' '):
            p['missing_label']+=1; bad=True
        elif label in ('A','B'):
            p['label_'+label]+=1
        else:
            p['invalid_label']+=1; bad=True
        if not text.strip(' '):
            p['missing_text']+=1; bad=True
        elif len(text)>128 or '"' in text:
            p['invalid_text']+=1; bad=True
        p['invalid_rows']+=int(bad)
    p['row_valid']=p['records']-p['invalid_rows']
    p['accepted']=p['records'] if not p['invalid_rows'] else 0
    p['rejected']=p['records']-p['accepted']
    assert p['records']==sum(p[k] for k in ('label_A','label_B','missing_label','invalid_label'))
    return p

if len(sys.argv)!=2:
    raise SystemExit(64)
print(json.dumps(profile(read_rows(sys.argv[1])), sort_keys=True, separators=(',',':')))
PY
cat > fixtures/expected-baseline.json <<'EOF'
{"accepted":3,"duplicate_id_rows":0,"invalid_id":0,"invalid_label":0,"invalid_rows":0,"invalid_text":0,"label_A":2,"label_B":1,"missing_id":0,"missing_label":0,"missing_text":0,"records":3,"rejected":0,"row_valid":3}
EOF
cat > fixtures/expected-independent.json <<'EOF'
{"accepted":4,"duplicate_id_rows":0,"invalid_id":0,"invalid_label":0,"invalid_rows":0,"invalid_text":0,"label_A":1,"label_B":3,"missing_id":0,"missing_label":0,"missing_text":0,"records":4,"rejected":0,"row_valid":4}
EOF
python3 scripts/oracle.py input/samples.tsv > evidence/oracle-baseline.json
cmp -s fixtures/expected-baseline.json evidence/oracle-baseline.json
python3 scripts/oracle.py fixtures/independent.tsv > evidence/oracle-independent.json
cmp -s fixtures/expected-independent.json evidence/oracle-independent.json
sha256sum fixtures/expected-*.json >> evidence/inputs.sha256
printf 'two hand-authored oracle comparisons passed\n'
```

Expected stdout: `two hand-authored oracle comparisons passed`. The Python checker reads bounded input in memory, which is acceptable for ≤1 MiB, but is not an enterprise-scale validator. It uses csv.reader with TAB delimiter and quoting disabled; it does not infer CSV quoting for the simple TSV. Both implementations share the specification; correlated specification mistakes are still possible. Independently authored fixtures mitigate this risk. The report includes aggregate counts only.

### B04 — primary AWK profiler and jq serializer

```bash
cat > scripts/profile.awk <<'AWK'
BEGIN { FS="\t"; OFS="\t" }
NR==1 { if ($0!="id\tlabel\ttext") { fatal=1; exit 65 }; next }
{
    if (NF!=3) { fatal=1; exit 65 }
    n++; if (n>1000) { fatal=1; exit 65 }
    bad=0
    if ($1 ~ /^ *$/) { mi++; bad=1 }
    else if ($1 !~ /^s[0-9]+$/ || length($1)>13) { ii++; bad=1 }
    else { if ($1 in seen) { dup++; bad=1 }; seen[$1]=1 }
    if ($2 ~ /^ *$/) { ml++; bad=1 }
    else if ($2=="A") { a++ }
    else if ($2=="B") { b++ }
    else { il++; bad=1 }
    if ($3 ~ /^ *$/) { mt++; bad=1 }
    else if (length($3)>128 || index($3,"\"")>0) { it++; bad=1 }
    if (bad) badrows++
}
END {
    if (fatal || n<1) exit 65
    print "records",n+0
    print "label_A",a+0; print "label_B",b+0
    print "missing_id",mi+0; print "missing_label",ml+0; print "missing_text",mt+0
    print "invalid_id",ii+0; print "invalid_label",il+0; print "invalid_text",it+0
    print "duplicate_id_rows",dup+0; print "invalid_rows",badrows+0
    print "row_valid",n-badrows
    print "accepted",(badrows?0:n); print "rejected",(badrows?n:0)
}
AWK
cat > scripts/profile.jq <<'JQ'
[inputs | split("\t") | {key:.[0],value:(.[1]|tonumber)}] | from_entries
JQ
awk -f scripts/profile.awk input/samples.tsv | jq -RncS -f scripts/profile.jq > evidence/awk-baseline.json
cmp -s evidence/awk-baseline.json fixtures/expected-baseline.json
awk -f scripts/profile.awk fixtures/independent.tsv | jq -RncS -f scripts/profile.jq > evidence/awk-independent.json
cmp -s evidence/awk-independent.json fixtures/expected-independent.json
# Demonstrate nonadjacent duplicate IDs using sort before uniq; no deletion.
cut -f1 fixtures/duplicate.tsv | sort | uniq -d > evidence/duplicate-ids.txt
[[ $(cat evidence/duplicate-ids.txt) == s1 ]]
printf 'two AWK profiles match; nonadjacent duplicate detected\n'
```

Expected stdout: `two AWK profiles match; nonadjacent duplicate detected`. `FS="\t"` preserves empty fields whereas whitespace splitting is inappropriate. The `END` guard prevents output on structural failure. `jq -Rn` reads raw lines via `inputs`; `-cS` fixes compact representation and key order. `from_entries` would overwrite repeated keys; the fixed producer emits each key once and the independent comparison checks the result. AWK retains O(K) ID state where K≤1000, counters O(1). Python and jq materialize bounded data; no hard memory promise. The diagnostic ID example is synthetic-only and not part of the published report.

### B05 — build the reference publisher

The function of each stage: admit path/type/size, capture raw hash and physical counts, obtain the oracle, execute the profile pipeline and capture statuses in one array assignment, compare, emit sanitized diagnostic profile, reject invalid batch, build a stable manifest, compare the old bundle, and publish by rename. `producer`, `wrong-profile` and `precommit` are controlled test-only switches. No failure after rename is described as a pre-commit rollback. Run stdout is a sanitized ledger; the caller redirects it to a new evidence file, never the published bundle.

```bash
cat > scripts/publish.sh <<'BASH'
#!/usr/bin/env bash
set -u -o pipefail
export LC_ALL=C TZ=UTC
umask 077
fail() { printf 'decision=reject reason=%s\n' "$1" || exit 74; exit "${2:-65}"; }
[[ $# -ge 1 && $# -le 2 ]] || fail arguments
src=$1; mode=${2:-normal}; dest=output/bundle.json
case "$mode" in normal|producer|wrong-profile|precommit) ;; *) fail mode;; esac
uid=$(id -u) || fail identity
[[ $uid != 0 ]] || fail root
[[ $src =~ ^(input|fixtures)/[a-z0-9_]+\.tsv$ ]] || fail path
for d in input fixtures output scripts; do [[ -d $d && ! -L $d ]] || fail directory; done
[[ -f $src && ! -L $src ]] || fail input_path
links=$(stat -c %h -- "$src") || fail input_stat
[[ $links == 1 ]] || fail input_links
if [[ -e $dest || -L $dest ]]; then
    [[ -f $dest && ! -L $dest ]] || fail destination
    links=$(stat -c %h -- "$dest") || fail destination_stat
    [[ $links == 1 ]] || fail destination_links
fi
bytes=$(wc -c < "$src") || fail count
lf=$(wc -l < "$src") || fail count
printf 'bytes=%s LF=%s\n' "$bytes" "$lf" || exit 74
if ! [[ $bytes =~ ^[0-9]+$ && $bytes -le 1048576 ]]; then
    printf 'logical_records=unknown accepted=unknown rejected=unknown\n' || exit 74
    fail size
fi
avail=$(df -Pk output | awk 'NR==2{print $4}') || fail space
[[ $avail =~ ^[0-9]+$ && $avail -ge 10240 ]] || fail space
hash=$(sha256sum < "$src") || fail hash
hash=${hash%% *}
stage=$(mktemp -d output/.stage.XXXXXXXX) || fail staging
cleanup() { rm -f -- "$stage/oracle" "$stage/profile" "$stage/bundle"; rmdir -- "$stage"; }
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
if ! timeout 10s python3 scripts/oracle.py "$src" > "$stage/oracle"; then
    printf 'logical_records=unknown accepted=unknown rejected=unknown\n' || exit 74
    fail framing
fi
produce() {
    timeout 10s cat -- "$src" || return $?
    if [[ $mode == producer ]]; then return 7; fi
    return 0
}
produce | timeout 10s awk -f scripts/profile.awk | timeout 10s jq -RncS -f scripts/profile.jq > "$stage/profile"
st=("${PIPESTATUS[@]}")
printf 'stages=%s,%s,%s\n' "${st[0]}" "${st[1]}" "${st[2]}" || exit 74
[[ ${st[*]} == '0 0 0' ]] || fail pipeline
if [[ $mode == wrong-profile ]]; then
    printf '{}\n' > "$stage/profile" || fail injected_write
fi
cmp -s "$stage/profile" "$stage/oracle" || fail oracle
printf 'profile=' || exit 74
cat -- "$stage/profile" || exit 74
# Reject semantic violations before publication, but retain diagnostic counts.
jq -e '.records == (.label_A+.label_B+.missing_label+.invalid_label) and .records == (.accepted+.rejected) and .invalid_rows == 0 and .accepted == .records and .rejected == 0' "$stage/profile" >/dev/null || fail quality
ph=$(sha256sum < "$stage/profile") || fail profile_hash; ph=${ph%% *}
ah=$(sha256sum < scripts/profile.awk) || fail code_hash; ah=${ah%% *}
jh=$(sha256sum < scripts/profile.jq) || fail code_hash; jh=${jh%% *}
oh=$(sha256sum < scripts/oracle.py) || fail code_hash; oh=${oh%% *}
sh=$(sha256sum < scripts/publish.sh) || fail code_hash; sh=${sh%% *}
# Record version strings of the actual admitted implementation.
# mawk version option differs from GNU awk; fail if neither succeeds.
av=$(awk -W version 2>&1) || av=$(awk --version 2>&1) || fail awk_version
av=${av%%$'\n'*}
jv=$(jq --version) || fail jq_version
pv=$(python3 --version) || fail python_version
cv=$(sha256sum --version) || fail coreutils_version; cv=${cv%%$'\n'*}
mvver=$(mv --version) || fail mv_version; mvver=${mvver%%$'\n'*}
jq -ncS --slurpfile p "$stage/profile" --arg source "$src" --arg hash "$hash" \
  --arg ph "$ph" --arg ah "$ah" --arg jh "$jh" --arg oh "$oh" --arg sh "$sh" \
  --arg av "$av" --arg jv "$jv" --arg pv "$pv" --arg cv "$cv" --arg mvver "$mvver" \
  --arg bash "$BASH_VERSION" --argjson bytes "$bytes" --argjson lf "$lf" \
  '{profile:$p[0],manifest:{schema:"samples-tsv-v1",format:"TSV",encoding:"UTF-8 ASCII subset",record_terminator:"LF",header:true,origin:"synthetic-fixture",source:$source,input_sha256:$hash,input_bytes:$bytes,physical_lf:$lf,logical_records:$p[0].records,profile_sha256:$ph,locale:"C",timezone:"UTC",parameters:{max_bytes:1048576,max_records:1000,max_text_chars:128,labels:["A","B"],reject_policy:"whole-batch",stage_timeout_seconds:10},tools:{awk:$av,jq:$jv,python:$pv,sha256sum:$cv,mv:$mvver,bash:$bash},code_sha256:{awk:$ah,jq:$jh,oracle:$oh,publisher:$sh}}}' > "$stage/bundle" || fail manifest
# Validate the assembled candidate against the independently checked profile.
jq -ecS '.profile' "$stage/bundle" | cmp -s - "$stage/oracle" || fail bundle
now=$(sha256sum < "$src") || fail rehash; now=${now%% *}
[[ $hash == "$now" ]] || fail input_changed
[[ $mode != precommit ]] || fail injected_precommit
if [[ -e $dest ]]; then
    cmp -s "$stage/bundle" "$dest"; cs=$?
    case $cs in 0) printf 'decision=noop\n' || exit 74; exit 0;; 1) ;; *) fail compare;; esac
fi
mv --no-copy -T -- "$stage/bundle" "$dest" || fail rename
# If the diagnostic write fails here, publication may already have occurred.
printf 'decision=published\n' || exit 74
BASH
chmod 700 scripts/publish.sh
bash -n scripts/publish.sh
printf 'publisher syntax passed\n'
```

Expected stdout: `publisher syntax passed`. `mv --no-copy -T` refuses copy fallback and treats the destination as a file. `cmp` distinguishes identical (0), different (1), error (>1). The trap cleans the known stage files, not arbitrary directory trees. A termination such as SIGKILL can leave stage residue; this is not crash durability or a guarantee of cleanup on every storage failure. The publisher uses explicit status checks rather than trusting `set -e`. Caller-side evidence must be saved and checked separately. The entire profile and manifest are committed together as a single bundle. The tool version strings and code hashes increase traceability but do not identify every library or filesystem dependency. No timestamp belongs in the stable manifest.

### B06 — publish baseline and independently verify metadata

```bash
scripts/publish.sh input/samples.tsv > evidence/run-baseline.log
[[ $(grep '^decision=' evidence/run-baseline.log) == decision=published ]]
jq -ecS '.profile' output/bundle.json > evidence/published-profile.json
cmp -s evidence/published-profile.json fixtures/expected-baseline.json
cat > scripts/verify_bundle.py <<'PY'
import hashlib, json, sys
from pathlib import Path

def digest(data): return hashlib.sha256(data).hexdigest()
source, bundle, expected = map(Path,sys.argv[1:])
raw=source.read_bytes()
b=json.loads(bundle.read_bytes())
p=b['profile']; m=b['manifest']
assert p==json.loads(expected.read_bytes())
serialized=(json.dumps(p,sort_keys=True,separators=(',',':'))+'\n').encode()
assert m['profile_sha256']==digest(serialized)
assert m['input_sha256']==digest(raw) and m['source']==str(source)
assert m['input_bytes']==len(raw) and m['physical_lf']==raw.count(b'\n')
assert m['logical_records']==len(raw.split(b'\n'))-2==p['records']
assert m['schema']=='samples-tsv-v1' and m['origin']=='synthetic-fixture'
assert m['format']=='TSV' and m['encoding']=='UTF-8 ASCII subset'
assert m['record_terminator']=='LF' and m['header'] is True
assert m['locale']=='C' and m['timezone']=='UTC'
assert m['parameters']==dict(max_bytes=1048576,max_records=1000,max_text_chars=128,
                              labels=['A','B'],reject_policy='whole-batch',stage_timeout_seconds=10)
assert all(isinstance(v,str) and v for v in m['tools'].values())
for key,name in [('awk','profile.awk'),('jq','profile.jq'),('oracle','oracle.py'),('publisher','publish.sh')]:
    assert m['code_sha256'][key]==digest(Path('scripts',name).read_bytes())
assert p['records']==p['label_A']+p['label_B']+p['missing_label']+p['invalid_label']
assert p['records']==p['accepted']+p['rejected'] and p['rejected']==0
print('bundle independent verification passed')
PY
python3 scripts/verify_bundle.py input/samples.tsv output/bundle.json fixtures/expected-baseline.json
cp -- output/bundle.json evidence/baseline.bundle.json
sha256sum output/bundle.json > evidence/baseline.sha256
stat -c %i output/bundle.json > evidence/baseline.inode
jq -c '.profile|{records,label_A,label_B,missing_label,duplicate_id_rows}' output/bundle.json
```

Expected stdout:

```text
bundle independent verification passed
{"records":3,"label_A":2,"label_B":1,"missing_label":0,"duplicate_id_rows":0}
```

The independent verifier checks all core digest/size/count/schema relationships and code hashes using Python hashlib, plus a separate golden profile. It does not certify tool binaries, validate hostile manifest JSON or verify a cryptographic signature. It is used only on known bounded local artifacts. Run with ordinary Python, not `python -O` (assertions disabled). Tool version strings are recorded and reviewed, not independently authenticated.

### B07 — reject invalid batches and verify preservation

```bash
preserved() {
    sha256sum -c --strict --quiet evidence/baseline.sha256
    [[ $(stat -c %i output/bundle.json) == $(cat evidence/baseline.inode) ]]
    [[ -z $(find output -maxdepth 1 -name '.stage.*' -print -quit) ]]
}
quality=(duplicate missing_label missing_text missing_id space_label space_text bad_label case_label bad_id long_id long_text quoted_text overlap)
structural=(empty header_only wrong_header short_row wide_row blank_row no_final_lf crlf invalid_utf8 nonascii_utf8 nul bom oversize too_many)
for c in "${quality[@]}"; do
    if scripts/publish.sh "fixtures/$c.tsv" > "evidence/reject-$c.log" 2>&1; then exit 1; else rc=$?; fi
    [[ $rc == 65 ]]
    grep -Fx 'decision=reject reason=quality' "evidence/reject-$c.log" >/dev/null
    grep '^profile=' "evidence/reject-$c.log" | cut -d= -f2- | jq -e '.invalid_rows>0 and .accepted==0 and .rejected==.records and .records==(.label_A+.label_B+.missing_label+.invalid_label)' >/dev/null
    preserved
done
for c in "${structural[@]}"; do
    if scripts/publish.sh "fixtures/$c.tsv" > "evidence/reject-$c.log" 2>&1; then exit 1; else rc=$?; fi
    [[ $rc == 65 ]]
    grep -Fx 'logical_records=unknown accepted=unknown rejected=unknown' "evidence/reject-$c.log" >/dev/null
    if [[ $c == oversize ]]; then
        grep -Fx 'decision=reject reason=size' "evidence/reject-$c.log" >/dev/null
    else
        grep -Fx 'decision=reject reason=framing' "evidence/reject-$c.log" >/dev/null
    fi
    preserved
done
# The same row violates three rules but contributes only one invalid row.
grep '^profile=' evidence/reject-overlap.log | cut -d= -f2- | jq -e '.records==2 and .duplicate_id_rows==1 and .missing_label==1 and .missing_text==1 and .invalid_rows==1 and .row_valid==1 and .rejected==2' >/dev/null
printf 'quality=%s structural=%s preserved\n' "${#quality[@]}" "${#structural[@]}"
```

Expected stdout: `quality=13 structural=14 preserved`. The oversized file is refused at admission; every tested structural/admission failure explicitly records unknown logical counts. The overlap fixture has two rows: only the second is individually invalid, but both are rejected because batch acceptance is all-or-none. It has A=1, B=0, missing label=1, invalid label=0. The union is 1, not 3. A rejection ledger is not a substitute for published valid data.

### B08 — injected failures, path and destination collisions

```bash
for mode in producer wrong-profile precommit; do
    if scripts/publish.sh input/samples.tsv "$mode" > "evidence/fault-$mode.log" 2>&1; then exit 1; else rc=$?; fi
    [[ $rc == 65 ]]; preserved
done
grep -Fx 'stages=7,0,0' evidence/fault-producer.log >/dev/null
grep -Fx 'decision=reject reason=oracle' evidence/fault-wrong-profile.log >/dev/null
grep -Fx 'decision=reject reason=injected_precommit' evidence/fault-precommit.log >/dev/null
for path in ../outside.tsv input/missing.tsv; do
    if scripts/publish.sh "$path" > evidence/path-reject.log 2>&1; then exit 1; fi
    preserved
done
ln -s samples.tsv input/link.tsv
if scripts/publish.sh input/link.tsv > evidence/link-reject.log 2>&1; then exit 1; fi
rm -- input/link.tsv
ln input/samples.tsv input/alias.tsv
if scripts/publish.sh input/alias.tsv > evidence/alias-reject.log 2>&1; then exit 1; fi
rm -- input/alias.tsv
preserved
# Destination collisions in disposable paths; the valid bundle is temporarily moved aside.
mv --no-copy -T output/bundle.json output/saved.json
ln -s saved.json output/bundle.json
if scripts/publish.sh input/samples.tsv > evidence/dest-symlink.log 2>&1; then exit 1; fi
[[ -L output/bundle.json ]]; rm -- output/bundle.json
ln -s absent.json output/bundle.json
if scripts/publish.sh input/samples.tsv > evidence/dest-dangling.log 2>&1; then exit 1; fi
[[ -L output/bundle.json ]]; rm -- output/bundle.json
mkdir output/bundle.json
if scripts/publish.sh input/samples.tsv > evidence/dest-dir.log 2>&1; then exit 1; fi
rmdir output/bundle.json
ln output/saved.json output/bundle.json
if scripts/publish.sh input/samples.tsv > evidence/dest-hardlink.log 2>&1; then exit 1; fi
[[ $(stat -c %h output/saved.json) == 2 ]]; rm -- output/bundle.json
mv --no-copy -T output/saved.json output/bundle.json
preserved
printf '3 fault, 4 input path, 4 destination collision tests passed\n'
```

Expected stdout: `3 fault, 4 input path, 4 destination collision tests passed`. During the collision exercise the old report is deliberately moved inside the private workspace and restored; do not do this on a shared/live destination. The producer emits the full correct input and exits 7: a correct candidate alone cannot authorize publication. A faulty profile with successful stages is rejected by semantic comparison. Precommit injection is not actual rename or disk-exhaustion testing. Parent-directory trust is assumed; symlink checks are not complete TOCTOU protection.

### B09 — deterministic reruns, valid boundaries and independent audit

```bash
run_audit() {
    local run start finish hash rc=0
    run=$(mktemp -d evidence/run.XXXXXXXX) || return 1
    start=$(date -u +%FT%TZ) || return 1
    scripts/publish.sh input/samples.tsv > "$run/ledger.txt" 2>&1 || rc=$?
    finish=$(date -u +%FT%TZ) || return 1
    if [[ $rc != 0 ]]; then printf 'run failed: %s\n' "$rc" >&2; return "$rc"; fi
    hash=$(sha256sum < output/bundle.json) || return 1; hash=${hash%% *}
    jq -ncS --arg run "${run##*/}" --arg start "$start" --arg finish "$finish" --arg hash "$hash" \
       '{run_id:$run,started_utc:$start,finished_utc:$finish,outcome:"success",bundle_sha256:$hash}' > "$run/audit.json" || return 1
    printf '%s\n' "$run"
}
r1=$(run_audit); r2=$(run_audit)
[[ $r1 != "$r2" ]]
for r in "$r1" "$r2"; do
    grep -Fx 'decision=noop' "$r/ledger.txt" >/dev/null
    jq -e --arg hash "$(cut -d' ' -f1 evidence/baseline.sha256)" '.bundle_sha256==$hash and .outcome=="success"' "$r/audit.json" >/dev/null
done
preserved
if cmp -s "$r1/audit.json" "$r2/audit.json"; then exit 1; else [[ $? == 1 ]]; fi
scripts/publish.sh fixtures/independent.tsv > evidence/run-independent.log
python3 scripts/verify_bundle.py fixtures/independent.tsv output/bundle.json fixtures/expected-independent.json
scripts/publish.sh fixtures/boundary.tsv > evidence/run-boundary.log
jq -e '.profile.records==1000 and .profile.label_A==1000 and .profile.accepted==1000' output/bundle.json >/dev/null
scripts/publish.sh fixtures/distinct_ids.tsv > evidence/run-distinct.log
jq -e '.profile.records==2 and .profile.duplicate_id_rows==0 and .profile.label_A==1 and .profile.label_B==1' output/bundle.json >/dev/null
scripts/publish.sh fixtures/reordered.tsv > evidence/run-reordered.log
jq -ecS '.profile' output/bundle.json | cmp -s - fixtures/expected-baseline.json
# Same semantic profile, different raw content and source identity.
jq -e --arg h "$(jq -r '.manifest.input_sha256' evidence/baseline.bundle.json)" '.manifest.input_sha256!=$h' output/bundle.json >/dev/null
scripts/publish.sh input/samples.tsv > evidence/run-restored.log
cmp -s output/bundle.json evidence/baseline.bundle.json
printf '2 no-ops; 4 valid variants; stable baseline reproduced\n'
```

Expected stdout:

```text
bundle independent verification passed
2 no-ops; 4 valid variants; stable baseline reproduced
```

No-op preserves the inode only when comparing identical current bytes. Restoring the original bundle after publishing other data yields identical bytes, not necessarily the original inode. Run audit records differ even if both start in the same second because their IDs differ. Audit generation is after commit; its failure is explicitly a separate evidence issue. The boundary of 1000 rows uses 128-byte texts; it is not an RSS benchmark. Independent fixture is A=1, B=3 and permits duplicate text `delta` under distinct IDs. Reordering changes source bytes and hash, but the profile stays identical. Exact manifest reproduction applies to the same source path, bytes, settings and versions.

### B10 — tamper test, multiline CSV and final integrity checks

```bash
# Compare an altered copy with the independently retained original hash.
cp input/samples.tsv evidence/altered-copy.tsv
printf '%s  %s\n' "$(jq -r '.manifest.input_sha256' evidence/baseline.bundle.json)" evidence/altered-copy.tsv > evidence/copy.sha256
sha256sum -c --strict --quiet evidence/copy.sha256
cp fixtures/altered.tsv evidence/altered-copy.tsv
[[ $(wc -c < evidence/altered-copy.tsv) == $(wc -c < input/samples.tsv) ]]
if sha256sum -c --strict --quiet evidence/copy.sha256 > evidence/tamper.log 2>&1; then exit 1; fi
python3 scripts/oracle.py evidence/altered-copy.tsv | cmp -s - fixtures/expected-baseline.json
# A syntactically allowed but deliberately wrong label yields a valid new digest.
sha256sum fixtures/relabelled.tsv > evidence/relabelled.sha256
sha256sum -c --strict --quiet evidence/relabelled.sha256
python3 scripts/oracle.py fixtures/relabelled.tsv > evidence/relabelled-profile.json
jq -e '.label_A==1 and .label_B==2 and .invalid_rows==0' evidence/relabelled-profile.json >/dev/null
if cmp -s fixtures/expected-baseline.json evidence/relabelled-profile.json; then exit 1; else [[ $? == 1 ]]; fi
# Format-aware illustration only, not the TSV production route.
python3 - <<'PY'
import csv
from pathlib import Path
p=Path('fixtures/multiline.csv')
with p.open(encoding='utf-8',newline='') as f:
    rows=list(csv.reader(f,strict=True))
assert rows==[['id','label','text'],['s1','A','alpha\r\nbeta'],['s2','B','gamma']]
assert p.read_bytes().count(b'\n')==4
print('CSV physical LF=4, logical data rows=2')
PY
sha256sum -c --strict --quiet evidence/inputs.sha256
python3 scripts/verify_bundle.py input/samples.tsv output/bundle.json fixtures/expected-baseline.json
[[ -z $(find output -maxdepth 1 -name '.stage.*' -print -quit) ]]
printf 'tamper, relabelling and original integrity checks passed\n'
```

Expected stdout:

```text
CSV physical LF=4, logical data rows=2
bundle independent verification passed
tamper, relabelling and original integrity checks passed
```

The altered copy has the same size and profile but different bytes. A regenerated hash for relabelled data verifies, yet independent label expectations differ. Neither hash nor schema proves annotation truth. Use a separately trusted expected snapshot and quality checks. `csv.reader` illustrates quoted multiline logical rows (RFC 4180 is informational, real dialects vary). It is not native csvkit/Miller verification or exhaustive CSV conformance. The CSV is not allowed through the TSV route. No actual model training or data leakage claim is made.

## 5. Evidence and deliverable layout

```text
private-workspace/
├── input/samples.tsv
├── fixtures/                       # hand-authored goldens, negative and positive tests
├── scripts/
│   ├── oracle.py
│   ├── profile.awk
│   ├── profile.jq
│   ├── publish.sh
│   └── verify_bundle.py
├── output/bundle.json              # profile and manifest together
└── evidence/                       # hashes, run ledgers, audit records, comparisons
```

For your submission, add a local README, contract version, tool inventory (`bash --version`, `awk -W version` or implementation-specific equivalent, `jq --version`, `python3 --version`, `sha256sum --version`, `mv --version`, `stat -f -c %T .`), exact reproduction instructions, limitations, test matrix and sanitized logs. Preserve independently authored expected counts. Record elapsed time and peak RSS only if actually measured; no fabricated benchmarks. Record actual run ID, UTC start/end, exit status, bundle digest and reviewer identity/role without personal information. For failed runs, retain rejected ledger and record previous bundle digest; unknown counts must remain unknown. Baseline manifest includes fixed source path and raw digest, schema/encoding policy, physical and logical counts, code/config, version strings and profile digest. Its trust depends on preserving reference digests separately and controlling access. Do not use a hash as anonymization.

### Acceptance test matrix

| Case | Expected disposition | Evidence |
|---|---|---|
| Baseline | 3 rows, A=2/B=1, accepted 3 | Golden + independent manifest check |
| Missing/invalid value | Whole batch rejected; report diagnostic counts | 13 quality cases incl overlap |
| Framing/encoding/size | No publish; logical count unknown | 14 structural/admission cases |
| Duplicate ID | Reject; count repeats after first | Nonadjacent test, overlap test |
| Valid repeated text | Accepted if IDs unique | Independent corpus |
| 1000 / 1001 data rows | Accept / reject | Boundary and too_many |
| 128 / 129 text bytes | Accept / reject | Boundary and long_text |
| s01 vs s1 | Distinct | distinct_ids |
| Producer fails with correct bytes | Reject | `7,0,0` and old hash/inode |
| Wrong candidate with all stages zero | Reject | Oracle mismatch |
| Precommit failure | Reject | Old report and no stage residue |
| Unauthorized path/symlink/hardlink | Reject | Path/collision tests |
| Same stable rerun | No-op | Same hash/inode, different audit IDs |
| Reordered rows | Same profile, distinct input hash | Compare profile and manifest |
| Altered byte | Trusted checksum fails | Copy ledger |
| Relabelled with new checksum | Valid hash; wrong original expectation | Independent golden |
| Multiline CSV | Two logical data rows, four LF | Reference CSV reader |

## 6. Optional parser extension and trade-offs

For a JSONL adaptation use Lessons 28–30 and Lab 06: strict UTF-8, one JSON value per physical line, exact key presence, strings, duplicate member rejection and one object per record. A missing key differs from explicit null; define both before converting into a normalized form. `jq -R` and `fromjson` enforce per-line parsing for the bounded contract but do not independently detect duplicate keys or every encoding violation. Use a separate oracle and repeat all applicable gates. Do not claim this extension completed.

For native CSV use the version-specific commands from Lessons 26–27 and Lab 05. Select csvkit or Miller after checking availability, use parser-aware projection and type-preserving options, verify quoted comma, doubled quote, embedded newline, missing/extra columns and ID retention against parsed-value expectations. The simple TSV `awk -F '\t'` cannot parse general CSV. Native parsers absent in reference environment; native CSV mastery pending. A Python reader demonstration is not a substitute for this optional native track.

Trade-offs: TSV with strict framing makes LF counts meaningful but excludes general multiline/Unicode text; JSONL offers explicit field names and escapes but needs JSON-specific schema validation; CSV supports quoting but dialect drift and type inference can corrupt meaning. In-memory oracle is acceptable at 1 MiB, while production datasets may require streaming validation, external sorted duplicate detection or a keyed store; each has memory, disk, consistency and privacy implications. This project deliberately does not introduce a database or feature engineering. A label histogram is descriptive, not a quality score, causal conclusion or ML evaluation. A fixed snapshot hash can help downstream lineage, but training reproducibility needs code, dependencies, seeds, split membership and environment beyond this project.

## 7. Independent implementation challenge (learner work, not completed)

Without copying the reference publisher, implement the same contract and report for a fresh private workspace. First calculate the expected output from the independent fixture (s10 B delta, s11 B epsilon, s12 A zeta, s13 B delta). Then independently build a new fixture with at least six records: include both labels, one valid repeat of text, a distinct leading-zero ID, and at least one missing label and repeated ID in a separate invalid variant. Predict label counts, missingness, duplicate-ID repeats, invalid-row union, batch accepted/rejected counts, byte count, LF count and output hash procedure before running. Do not copy the expected profile from your implementation. For a structurally valid invalid variant, reconcile label counts including missing and invalid labels. For unparseable bytes, explicitly record unknown logical count.

Required tasks:

1. Write your own Bash admission and pipeline, AWK or equivalent declared Linux parser, deterministic serializer and separate oracle. No automatic repair; protect previous output.
2. Create independent good/bad fixtures and a hand-computed oracle. Include invalid UTF-8, empty file, missing label, duplicate ID, wrong-width row and multiline CSV comparison.
3. Run two independent valid runs and compare exact stable bundle hashes with separate audit records. Demonstrate a changed source hash with equal size; demonstrate semantic mismatch despite regenerated checksum.
4. Inject producer failure after correct bytes and wrong output after successful stages; verify both prevent publication and preserve old report. Check no temporary residue under normal handled failures.
5. Present a new reviewer-facing README and evidence matrix with exact commands, expected/observed output, statuses, hashes, known limitations and reproduction procedure. Have a reviewer reproduce in a fresh private workspace, or conduct a fresh-run self-review using independent hand-calculated expectations. Do not self-certify merely from reading this reference.

**Reference answer for the supplied independent fixture:** 4 rows, A=1, B=3, all missing/invalid/duplicate counters zero, row_valid=accepted=4, rejected=0. Label A proportion 25%, B 75%. Duplicate text is allowed by ID policy. The extra learner-authored fixture has no predetermined answer; supply your independent calculations. If asked to adapt to another format, change the schema version and repeat tests, rather than pretending a different dialect is equivalent.

### Troubleshooting and recovery

| Symptom | Diagnose | Corrective action |
|---|---|---|
| LF count disagrees with logical rows | Inspect header, final LF, dialect, embedded newlines | Reject unsupported frame; use parser-aware count |
| Empty label missed | Inspect TAB field separation and whitespace policy | Preserve empty columns, no `FS=" "` |
| Duplicate not found | Check order, key definition, type inference | Exact ID set or sort+uniq on ID column, not whole row |
| Sum of defects exceeds invalid rows | Overlapping rules | Count invalid-row union separately |
| Correct profile, failed pipeline | Inspect immediate PIPESTATUS | Reject, do not use partial stage |
| Hash matches but label wrong | Trusted reference? Independent annotation expectations? | Verify provenance and golden semantic values |
| Manifest differs across reruns | Path, source bytes, version, code, locale, serializer | Compare stable fields, exclude wall-clock data |
| Stage cannot be created | Permissions, free space, destination type | Stop; do not escalate or overwrite |
| Audit fails after rename | Publication may already have happened | Reconcile actual bundle hash; record audit failure |
| Stage remains after interruption | Inspect private workspace, known stage paths | Review owner/contents; remove only known disposable stages after stopping all writers |

Recovery policy: on handled precommit failure, leave last valid bundle in place and rerun on corrected independently authorized input. Do not overwrite raw data or regenerate trusted baseline hashes after an unexplained mismatch. Keep a known verified previous bundle if version rollback is needed, then validate and republish it as a new authorized operation. Crash durability, concurrent writers, NFS and multi-artifact transactions are outside this reference. After completing the lab, retain evidence or copy it to an authorized private location, then remove the exact known disposable workspace manually; no broad recursive cleanup command is supplied.

## 8. Learner acceptance and assessment

All safety and correctness gates are mandatory; no average score overrides them. Score out of 100 only after evidence exists.

| Criterion | Points | Required evidence |
|---|---:|---|
| Contract and safe admission | 15 | Dialect, limits, permissions, source authorization |
| Logical counts, missingness and duplicate policy | 20 | Manual reconciliation and overlapping-defect test |
| Linux implementation and error handling | 15 | AWK/jq or declared route, immediate statuses |
| Independent semantic and checksum verification | 15 | Separate oracle, tamper and relabel tests |
| Safe publication and repeatability | 15 | Rejection, old hash, deterministic rerun, audit linkage |
| Documentation and reproducibility | 10 | README, versions, fixture hashes, test evidence |
| Independent defense | 10 | Explain trade-offs and unseen fixture without AI |

Suggested pass threshold 80/100 plus **every mandatory gate**. Any exposure of real data, silent record loss, acceptance of invalid input, unsafe overwrite, hidden pipeline failure or fabricated evidence is a veto. Learner practical assessment pending. Project acceptance criteria common file is later in the schedule; this is a project-specific provisional rubric, not a replacement for it.

Review questions: (1) Why is label A 2/3 but not proof of population balance? (2) How do invalid-row union and batch rejection differ? (3) Why can a missing field and an absent column differ? (4) Why does a regenerated digest not authenticate data? (5) Why does row reordering change raw hash but not histogram? (6) What does one-file rename guarantee and not guarantee? (7) What does the manifest omit that an enterprise training system needs? (8) How would you bound memory for a billion IDs? Expected answers follow from sections 2–6. Explain in your own words and demonstrate on an unseen small fixture.

## 9. Technical reference register

Source-backed mechanisms are distinguished from the project-specific design decisions above. Accessed during authoring; sources are not proof of test execution.

| ID | Source | Relevant verification |
|---|---|---|
| S1 | [GNU Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Last status versus pipefail |
| S2 | [GNU Bash manual](https://www.gnu.org/software/bash/manual/bash.html) | Bash variables, PIPESTATUS, traps and quoting |
| S3 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | Raw input, inputs, compact/sorted output, object construction |
| S4 | [Python csv documentation](https://docs.python.org/3/library/csv.html) | Dialect, quoting, newline-aware reader; installed 3.13.5 tested separately |
| S5 | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html) | Informational CSV conventions, quoted line breaks |
| S6 | [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | Replacement, same mounted filesystem, open descriptors, NFS limitation |
| S7 | [W3C PROV overview](https://www.w3.org/TR/prov-overview/) | Provenance concepts; no claim of PROV conformance |
| S8 | Local GNU coreutils 9.7 `wc`, `sha256sum`, `mv`, `sort`, `uniq` and GNU Diffutils `cmp` help/version and bounded execution | Count, digest, comparison, rename-only behavior; direct GNU wc/sha2/mv manual retrieval unavailable |
| S9 | Local mawk 1.3.4 `-W version` and bounded execution | Exact TAB field split, associative arrays, counters; direct POSIX AWK page unavailable |

The four failed direct documentation retrievals are explicit source-verification limitations. GNU coreutils and POSIX AWK claims here are scoped to the observed installed tools and established curriculum; exhaustive multiple-source corroboration is not claimed. Optional native parser instructions are inherited from the referenced upstream files and are not re-verified as new native execution in this project.

## 10. Author execution and review evidence

Reference environment: Debian GNU/Linux 13.3, Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4, jq 1.7, CPython 3.13.5, OverlayFS. A fresh private temporary workspace was executed as UID 65534 with sanitized PATH, no user startup files and a 90-second outer timeout. Each of the ten extracted Bash blocks passed Bash syntax checks and ran in order in the same session. All ten stdout blocks were compared exactly with their documented expectations; overall exit status 0, no uncaptured stderr. Negative test diagnostics were redirected to private evidence logs. No learner assessment is claimed.

| Check | Observed result |
|---|---|
| Bash syntax and execution | 10/10 each, exact stdout |
| Hand-authored baseline and independent fixture comparisons | 4/4 (two oracle + two AWK) |
| Quality-invalid datasets | 13/13 rejected, diagnostics reconciled |
| Structural/admission-invalid datasets | 14/14 rejected, unknown logical counts recorded |
| Fault, input-path and destination-collision tests | 3/3, 4/4, 4/4 respectively |
| No-op reruns and audit linkages | 2/2 each, same inode/hash, distinct audit files |
| Valid variants | 4/4 (independent, boundary, distinct IDs, reordered) |
| Independent bundle verification | 3/3 (baseline, independent, final baseline) |
| Fixture and oracle hashes | 37/37 verified |
| Tamper/semantic checks | Same-size edit detected; new digest for relabelled file verified but baseline expectation differed |
| Multiline CSV reference | Four LF, two logical data rows |
| Existing generated curriculum files | 29/29 preserved via SHA-256 |

Observed baseline raw SHA-256: `a8c012be73279b87e251c291cfc818274237a05b82394f7882ead391e685dc7f`. Profile SHA-256: `a334bb06bf820f3f3ed64d6ed207eca2e0d1ca291ca69b1a50196e274136b4ac`. Final bundle SHA-256: `13728fa764f1bc465a27b9bede18fdecf0850e53986b29c36f440adcb4a1d19b` (specific to this script revision and tool environment). The bundle equals the initial baseline bytes after restoration. Hashes recorded here are reference evidence, not a signature or a required hash for a different implementation or environment.

Correction cycle: initial B01–B06 passed, but B07 stopped because the filename allowlist excluded digits and `invalid_utf8.tsv` never reached its encoding validator. Expanded the safe basename character class to permit digits, emitted explicit unknown counts for oversized input, and reran the full ten blocks successfully. Added explicit format, encoding, header and terminator manifest fields, strengthened failure-diagnostic status handling and independent manifest checks, then reran all ten blocks with exact expected stdout. No native optional parser execution, actual disk-full test, concurrent mutation test or hard-memory enforcement was performed. Tests are bounded samples, not exhaustive conformance.


## 11. Mandatory review register (76 original criteria)

Disposition applies only to this target file. Outside-scope rows preserve upstream ownership; conditional rows do not constitute unconditional pass.

| # | Original criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Addressed | Target only; staged generation and unresolved freeze recorded. |
| 2 | Curriculum alignment | Addressed | Exact available roadmap/discipline/module subtree verified. |
| 3 | Project tree coverage | Conditional / pending | 59 Markdown entries match; only target generated; module-wide content audit pending. |
| 4 | Topic completeness | Addressed | Project-specific roadmap requirements covered; optional extensions pending. |
| 5 | Technical accuracy | Bounded pass | Bounded tests and documented mechanisms; not exhaustive. |
| 6 | Source verification | Conditional / pending | Nine entries; four unavailable direct retrievals; corroboration bounded. |
| 7 | Learning sequence | Addressed | Prerequisites, manual oracle, build, tests, independent defense. |
| 8 | Beginner accessibility | Addressed | Explicit terms, small synthetic corpus and supplied helper. |
| 9 | Technical depth | Addressed | Failure semantics, retained state, atomicity and trust boundaries. |
| 10 | Text and binary data accuracy | Addressed | B02/B03 raw bytes, LF and ASCII subset. |
| 11 | Character encoding accuracy | Addressed | B03 strict UTF-8 and ASCII restriction; invalid UTF-8 test. |
| 12 | Data-volume calculation accuracy | Addressed | 46 bytes, four LF, three data rows; independently checked. |
| 13 | Large-file inspection | Bounded pass | Bounded 1 MiB admission; earlier large-file lessons own deeper coverage. |
| 14 | Grep accuracy | Addressed | Fixed diagnostic grep and status checks in B07/B08. |
| 15 | Regular expression accuracy | Addressed | Declared ID/text rules, path allowlist and rejection cases. |
| 16 | Shell quoting accuracy | Addressed | Quoted arguments, fixed heredocs, validated relative paths. |
| 17 | Ripgrep accuracy | Outside this file | Earlier search lab owns ripgrep; not needed here. |
| 18 | Field-extraction accuracy | Addressed | B04 TAB fields and ID extraction. |
| 19 | Dataset combination accuracy | Outside this file | Joins belong to prior lesson and transaction ETL; not used. |
| 20 | Sorting accuracy | Addressed | B04 sort before uniq; jq sorted keys. |
| 21 | Locale-dependent behavior | Bounded pass | LC_ALL=C fixed, timezone UTC recorded; other locales not tested. |
| 22 | Deduplication accuracy | Addressed | Exact ID repeat policy and nonadjacent duplicate case. |
| 23 | Character transformation | Outside this file | No automatic text transformation; character policy explicit. |
| 24 | Sed accuracy | Outside this file | Sed/redaction lab owns stream editing; not used. |
| 25 | Safe file editing | Addressed | Immutable inputs, separate stage, safe rename. |
| 26 | AWK processing accuracy | Addressed | AWK field rules and associative ID state B04. |
| 27 | AWK transformation accuracy | Addressed | Fixed key/value emission, independent comparison. |
| 28 | Aggregation accuracy | Addressed | Label counts and overlapping-defect union verified. |
| 29 | Bulk-processing accuracy | Bounded pass | Batch accepts/rejects entire dataset; bulk path operations owned by Lab 04. |
| 30 | Filename-handling safety | Bounded pass | Trusted private workspace, basename allowlist, link checks; races out of scope. |
| 31 | Stream splitting and formatting | Outside this file | No split/tee formatting workflow; prior lessons own. |
| 32 | Binary inspection accuracy | Bounded pass | Bounded od inspection recommended; B02 raw fixtures. |
| 33 | Encoding-conversion accuracy | Bounded pass | Strict decode/reject, no lossy conversion; File 23 owns conversion. |
| 34 | Base64 accuracy | Outside this file | Base64 outside project scope. |
| 35 | Line-ending normalization | Addressed | CRLF and missing LF rejected by declared contract, no implicit normalization. |
| 36 | CSV and TSV accuracy | Bounded pass | Strict TSV route and multiline CSV demonstration tested. |
| 37 | Structured CSV parsing | Conditional / pending | Reference csv.reader tested; native csvkit/Miller pending. |
| 38 | JSON format accuracy | Bounded pass | Compact JSON profile and manifest; bounded schema. |
| 39 | Jq processing accuracy | Addressed | jq serialization, validation and extraction tested. |
| 40 | JSONL processing accuracy | Conditional / pending | JSONL adaptation described; not implemented or execution verified. |
| 41 | YAML processing accuracy | Outside this file | YAML not required; File 31 owns. |
| 42 | Yq implementation compatibility | Outside this file | yq not required; File 31 owns native differences. |
| 43 | Compressed-stream processing | Outside this file | Compressed input outside project; Lab 07 owns. |
| 44 | Log-processing accuracy | Outside this file | Log-processing Project 03 owns event/request semantics. |
| 45 | Data-validation accuracy | Addressed | 27 invalid datasets, valid boundaries, explicit unknown counts. |
| 46 | Data-transformation correctness | Addressed | AWK result and independent oracle compare. |
| 47 | Streaming and memory behavior | Bounded pass | O(K) ID set and bounded materialization; RSS not measured. |
| 48 | Pipeline failure handling | Bounded pass | Producer failure 7 with correct data and wrong-profile case; status capture. |
| 49 | Safe output publication | Bounded pass | Single-bundle rename, old hash/inode preservation; durability pending. |
| 50 | Idempotency and reproducibility | Bounded pass | Two no-ops, audit links and baseline restored. |
| 51 | Large-data processing | Conditional / pending | Bounded 1000 rows and 1 MiB admission; large-scale sorting not tested. |
| 52 | Data provenance accuracy | Bounded pass | Stable source, code hashes, schema/version/locale, separate audit. |
| 53 | Data-integrity verification | Bounded pass | 37 hashes, altered-copy failure, semantic counterexample. |
| 54 | ETL project accuracy | Outside this file | Project 01 owns ETL; only integration context here. |
| 55 | ML dataset profiling | Bounded pass | Baseline, quality profiling, counts, digest, provenance, rerun, independent challenge. |
| 56 | AI inference log-analysis project | Outside this file | Project 03 owns inference analysis; not generated here. |
| 57 | Command and pipeline verification | Bounded pass | 10/10 syntax/execution and exact stdout; scoped environment. |
| 58 | Platform compatibility | Conditional / pending | GNU/Linux reference only; native optional formats/other platforms pending. |
| 59 | Troubleshooting methodology | Addressed | Troubleshooting and recovery table, unknown counts and ledger. |
| 60 | Evidence integrity | Bounded pass | Actual execution and manual oracle; no fabricated performance figures. |
| 61 | Practical applicability | Addressed | Synthetic ML platform snapshot handoff, realistic constraints. |
| 62 | Practical safety and accessibility | Bounded pass | Private non-root and bounded fixtures; no installation/network. |
| 63 | Data protection | Bounded pass | Source unchanged, aggregate output, restricted diagnostics. |
| 64 | Security and privacy | Bounded pass | Synthetic only, hashes not anonymization, no concurrency/authenticity claims. |
| 65 | Redaction correctness | Outside this file | Redaction belongs to Lab 02; no actual private data. |
| 66 | Resource and cost awareness | Bounded pass | 1 MiB and 10 MiB budgets, timeout, no cloud cost; not hard quotas. |
| 67 | Laboratory coverage | Conditional / pending | Prior lab reuse, no learner mastery assertion. |
| 68 | Practical project coverage | Conditional / pending | Project 02 reference complete within TSV scope; independent work pending. |
| 69 | Supporting document coverage | Outside this file | Supporting documents scheduled later, not generated here. |
| 70 | Prerequisite management | Addressed | Explicit upstream lesson/lab prerequisites and entry check. |
| 71 | Scope management | Addressed | No model training, feature engineering, real data or database. |
| 72 | Learning outcomes | Addressed | Outcomes mapped to execution and defense. |
| 73 | Assessment coverage | Conditional / pending | 100-point rubric plus mandatory gates; learner pending. |
| 74 | Industry relevance | Addressed | Dataset readiness, reproducibility and trust relevant to ML platforms. |
| 75 | Structural consistency | Addressed | Exact filename, module/project placement, Markdown structure. |
| 76 | Objective fulfillment | Conditional / pending | Core TSV project reference meets bounded requirements; unconditional freeze withheld. |

## 12. Finalization and freeze requirements

This file is a reviewed reference candidate, not an approved production system. The exact target path and file count were compared against the attached roadmap, original prompt and available Computer Fundamentals tree. Those three module subtrees matched; the older exact `Computer_Fundamentals(2).md` named in the original prompt is unavailable. Prior lesson bodies not present in the current workspace have not been independently revalidated. File-generation completion is not learner mastery. No other curriculum file is modified by this project.

Outstanding: exhaustive parser/encoding/utility conformance, multi-platform and filesystem compatibility, hard resource isolation, concurrent filesystem mutation and multiwriter safety, actual disk exhaustion and rename-failure injection at commit, abrupt termination and crash durability, cryptographically authenticated provenance, comprehensive source corroboration and optional native CSV/JSONL extension verification. The Python checker and AWK implementation are independent at implementation level but share a contract; neither establishes annotation truth. Learner implementation and independent defense pending. **Unconditional freeze approval withheld.**

Next scheduled numbered project: `Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md` (50/59), subject to outstanding freeze requirements. Do not generate it until requested.
