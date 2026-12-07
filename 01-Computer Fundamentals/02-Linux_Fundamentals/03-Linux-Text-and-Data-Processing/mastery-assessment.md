# Mastery assessment — Linux Text and Data Processing

**Version:** 1.0 | **Status:** reviewed assessment candidate; learner assessment and unconditional freeze pending

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/mastery-assessment.md`

## 1. Purpose and authority

This is the final module assessment required by the supplied roadmap §8 (`mastery-assessment.md`). Assess whether you can independently select, execute, diagnose and verify Linux data-processing workflows, not whether you remember a particular command or have copied a reference implementation. The proposed weights and thresholds come from the original roadmap. Task IDs, calibration fixtures, timing, marking detail, assessor workflow and evidence forms below are author-designed operationalizations; they do not change the owner lesson, lab or project contracts.

The exact 59-file tree agrees across `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and `Computer_Fundamentals(20261204-222049).md`. The exact earlier named `Computer_Fundamentals(2).md` revision and local lesson bodies 01–19 are unavailable. Mapping those lessons uses roadmap titles and coverage, not body-level review. No previous file is modified.

### 1.1 Learning outcomes

On completion, demonstrate that you can:

- reason about bytes, characters, line boundaries, record formats, regular expressions and memory behavior;
- choose a search scope, preserve shell argument boundaries, handle filenames safely and classify status codes;
- join, sort, deduplicate and aggregate according to a declared contract;
- parse quoted CSV and strict JSONL, distinguish absent/null/false/zero, reject unsupported records and reconcile counts;
- decode bounded compressed input, detect partial output and stage a verified report;
- demonstrate stable output, input hashes, trustworthy independent expected results, provenance and failure recovery;
- defend your choices without AI or copied answers and carry evidence into later Linux, data, software and AI engineering modules.

### 1.2 Required references and entry gates

| Reference | Purpose |
|---|---|
| [Module README](README.md) | Prerequisites, original tree, module sequence and readiness |
| [Command cheat sheet](command-cheat-sheet.md) | Preparation only; not permitted as an answer key in the independent phase |
| [Recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md) | Formative remediation |
| [Learning notes](learning-notes.md) | Dated reflection and error evidence |
| [Laboratory guide](Labs/README.md) | Required lab gates and native-tool distinctions |
| [Project guide](Projects/README.md) | Three separate project workspaces |
| [Project acceptance criteria](Projects/project-acceptance-criteria.md) | G1–G8 and E01–E08 / M01–M08 / I01–I08 |

`practice-questions.md` is the next scheduled file; use it for preparation once generated. Until then it is pending, not a broken navigation link or a completed prerequisite. Confirm all earlier lessons are restored and reviewed for full curriculum freeze. An assessor may conduct partial practice before that, but record the source gap. No marks for author-side tests.

## 2. Assessment protocol

Suggested planning allowance: 180 minutes for the independent assessment (30 conceptual, 45 commands, 45 data correctness, 60 reliability and defense), plus prior lab/project work, environment admission and remediation. This is an instructional estimate, not a deadline or external exam standard.

| Stage | Allowed material | Required action |
|---|---|---|
| Preparation | Lessons, cheat sheet, drills, guided code | Complete prerequisites and lab/project evidence |
| Public calibration | This entire document | Predict, execute, compare against public key; no summative marks |
| Independent attempt | Task specification, admitted tools and their manuals only; assessor-supplied fixtures/helpers | No AI, copied solutions, prior notes or public answer key. Write own commands and explanations. |
| Review | Learner evidence and assessor's separate oracle | Assess correctness, statuses, safety, reasoning and reproducibility |
| Remediation | Owning lessons and references | Correct gaps; reattempt with a new unseen fixture |

The assessor must construct fresh synthetic data and compute the expected results independently *before* giving the learner the input. Do not use this document's public fixtures or answer key as a supposedly unseen test. Do not put the oracle, grading code or expected output in the learner's writable directory. A supplied read-only strict-format helper is allowed only if it is part of the task specification, does not solve the assessed transformation and is available to every learner. Python here is a supplied reference aid, not a new programming prerequisite. Self-study without independent assessor review can demonstrate practice progress, not independent sign-off.

### 2.1 Admission and safety

- Private non-root workspace; synthetic data only; no real tokens, prompts, personal data, production logs or network access.
- Verify actual Bash and utility implementations/options. Use C locale and UTC where specified; record versions. Do not install software in the assessment or use elevated privileges.
- Calibration workload: at most 64 KiB per source or decoded input, at most 100 logical records, 1 MiB total synthetic fixture workload, at least 10 MiB free scratch, 10-second timeout for admitted processing stages. Assessor unseen tasks must use these bounds or narrower bounds stated in their contract. Existing lab/project limits remain authoritative for those separate exercises.
- No in-place source changes. Do not follow outside-scope symlinks. Only named authorized paths, read-only input and independent oracle; no concurrent writer, no hostile filesystem. Use safe temporary staging, validate before publication, capture statuses immediately, clean only known owned candidates. Do not deliberately exhaust storage or simulate power loss on a real system.
- These admission limits are not hard whole-process memory, CPU or filesystem quotas. Use an admitted isolated environment and stop when a limit or unknown format is encountered. A missing native tool is a blocked required task, not evidence of success.

## 3. Scoring and mandatory decisions

| Category | Maximum points | Minimum at 70% | Tasks |
|---|---:|---:|---|
| A — Conceptual reasoning | 20 | 14 | A01–A05 (4 each) |
| B — Independent command tasks | 25 | 17.5 | B01–B05 (5 each) |
| C — Data correctness | 25 | 17.5 | C01–C05 (5 each) |
| D — Reliability and projects | 30 | 21 | D01–D06 (5 each) |
| Total | 100 | 80 overall | 21 tasks |

Score each task against its stated criteria, not speed or similarity to the reference. Award one point per satisfied criterion (A has four, B/C/D five); partial criterion earns zero unless assessor has recorded an explicit consistent half-point policy before the exam. With integer-only scoring B and C need at least 18 points. Do not round category percentages upward. Category percent = earned / maximum × 100; overall points are the sum of earned points (max 100), not the unweighted mean of category percentages.

Example: A=16, B=20, C=20, D=24 gives 80/100; all categories are 80%. A=20, B=25, C=17, D=30 gives 92/100 but fails C (68%). Missing evidence is PENDING, not a zero score substituted for unknown. An observed mandatory failure requires remediation even if numerical score is high.

### 3.1 Mandatory module gates

| ID | Requirement | Evidence |
|---|---|---|
| M1 | Authorization and safety | Private non-root scope, limits, no unauthorized read/write |
| M2 | Privacy | Synthetic-only; no real sensitive inputs, leakage or exposed payload |
| M3 | Complete processing | No silent record loss; explicit rejects, exact scope and count reconciliation |
| M4 | Correct data and arithmetic | Trusted independent oracle, exact schema and aggregates |
| M5 | Required parser/native evidence | Native CSV parser and applicable native lesson/lab tracks; no undocumented substitutions |
| M6 | Reliable publication | Per-stage statuses, staged comparison, original input and previous output protected on pre-commit failures |
| M7 | Laboratory/project gates | Owner rubrics and required checkpoints all independently passed |
| M8 | Independent evidence and defense | Unseen fixture, manuals-only work, actual logs, reviewer sign-off |

All eight are applicable to full module mastery; none may be marked N/A to conceal a blocker. A PASS requires reviewed evidence; FAIL denotes an observed violation; PENDING denotes missing, untested or unresolved evidence. The roadmap's safety/privacy/silent loss/incorrect aggregate/missing parser/failed publication veto applies regardless of score. An optional extension outside a selected track can be N/A only with a reason; it cannot waive a required module or lab gate. A failed negative input that was correctly rejected is a *passing test*, not a failed gate.

### 3.2 Preserve owner assessments

| Unit | Suggested minimum | Additional requirement |
|---|---:|---|
| Lab 01 | 80%, each category ≥70% | Native rg; fallback is partial |
| Lab 02 | 85/100 | Strict synthetic redaction and leakage checks |
| Lab 03 | 85/100 | Aggregation, ordering, duplicate and join correctness |
| Lab 04 | 85/100 | Exact path/multiplicity/byte reconciliation |
| Lab 05 | 80/100 | Native csvkit or Miller; reference checker alone insufficient |
| Lab 06 | 85/100 | JSON/JSONL required; optional yq extension separate |
| Lab 07 | 85/100 full track | gzip-only 77/90 plus applicable gates is partial full-track mastery |
| Lab 08 | 85/100 | Failure handling, old report, independent defense |
| Project 01 | 85/100 | G1–G8, E01–E08 and owner tests |
| Project 02 | 80/100 | G1–G8, M01–M08 (project-local IDs) and owner tests |
| Project 03 | 85/100 | G1–G8, I01–I08 and owner tests |

Module gate IDs M1–M8 in this document are distinct from Project 02 checkpoint IDs M01–M08. Do not average owner scores into the module score or use this assessment to override a stricter owner gate. Both native yq implementations in Lesson 31 have outstanding author verification; optional Lab 06 YAML work is distinct. Required native lessons must be reviewed under their owner requirements. No blanket equivalence between alternatives.

## 4. Independent assessment paper (learner-facing specifications)

The task descriptions apply to the assessor's fresh fixture, not to a fixed expected answer. The assessor supplies the contract, paths, admission bounds and any allowed helpers. Each criterion is a point; the final column lists the evidence to submit. Predicted outputs and counts are recorded before running. Use bounded private fixtures and do not look at §7 until calibration or review.

### A — Conceptual reasoning (20 points)

| ID | Question | Four one-point criteria |
|---|---|---|
| A01 | Given bytes for UTF-8 text with CRLF and an unterminated last record, explain differences in byte, character, LF and logical-record counts. | Exact byte count; encoding distinction; LF count; logical count under declared contract |
| A02 | Contrast fixed strings, BRE/ERE, shell quoting and grep no-match/error. | Literal vs regex; correct regex dialect; quoted argument; status interpretation |
| A03 | Explain when a delimiter is not a record parser, and compare missing, null, false, empty and zero. | CSV quoted-field case; JSONL framing; missing vs null; false/zero preservation |
| A04 | Explain stream memory, key cardinality, external sort and temporary storage. | Per-record state; key-state growth; spill/merge; buffer is not hard RSS limit |
| A05 | Explain gzip integrity, pipeline status, atomic rename and checksums. | Decoder completion; per-stage status; visibility vs durability; trusted digest vs correctness |

### B — Independent command tasks (25 points)

| ID | Task | Five one-point criteria |
|---|---|---|
| B01 | Find a literal and regex in an authorized tree, including an ignored-file control. | Correct allowlist; fixed string; anchored regex; exact matches; statuses and rg scope |
| B02 | Join two keyed tables and deduplicate with explicit policy. | Same locale/key; sorted input check; exact join multiplicity; adjacent/global distinction; preserve required payload |
| B03 | AWK aggregate nonnegative integer measurements by key; reject malformed numeric input. | Validate grammar; count; sum; mean/global reconciliation; deterministic order |
| B04 | Inventory and count bytes for filenames with spaces, LF and leading dashes. | NUL or direct argument passing; scoped regular files; exact multiplicity; exact byte counts; detect child failure |
| B05 | Perform synthetic stream transformation and reversible encoding/normalization. | Preserve source; correct sed/tr transformation; no token leakage; valid base64 round trip; explicit CRLF or encoding check |

### C — Data correctness (25 points)

| ID | Task | Five one-point criteria |
|---|---|---|
| C01 | Inspect a CSV containing comma, doubled quote and embedded LF; project fields. | Native csvkit/Miller; header/row checks; logical count; IDs as strings; exact parsed values |
| C02 | Validate JSONL input and project fields while preserving null, false and zero. | UTF-8/framing; strict parser evidence; key/type/range; duplicate policy; expected projection |
| C03 | Summarize event severity, error codes and unique requests. | Correct event count; unique requests; error grouping; integer sum; explicit denominators/empty case |
| C04 | Reconcile accepted and rejected records and identify malformed/unsupported batches. | Known vs unknown logical count; empty/missing distinction; correct batch policy; failure reason; no silent repair |
| C05 | Validate bounded compressed input and inspect format-specific byte counts. | Codec contract; complete decoder status; decoded limit; correct ratio/record count; rejected corrupt input |

### D — Reliability and projects (30 points)

| ID | Task | Five one-point criteria |
|---|---|---|
| D01 | Inject a producer failure after partial/correct output. | Predicted statuses; immediate vector capture; reject despite valid consumer output; diagnostics; preserve previous output |
| D02 | Inject a wrong transformation with successful statuses. | Independent expected result; wrong result observed; compare fails; no publication; positive retest |
| D03 | Publish a correct result safely and rerun it. | Private same-directory stage; destination checks; verified rename-only commit; identical-content no-op; cleanup |
| D04 | Create a stable manifest and separate audit. | Input/output hashes and counts; code/config/versions; reproducible stable serialization; run-specific audit linkage; tamper check |
| D05 | Defend all three project implementations and their owner evidence. | ETL total; ML profile; inference summary; reviewed G1–G8 and checkpoints; limitations and optional-track dispositions |
| D06 | Diagnose an unseen incident and demonstrate recovery. | Minimal reproduction; root cause evidence; one justified correction; positive and negative retest; independent defense and downstream handoff |

## 5. Assessor-only unseen-fixture blueprint

Do not expose assessor-generated answers to the learner. The following describes fixture *properties*, not a secret test. Vary identifiers, row order, counts, key multiplicities, values and failure positions on each attempt. Keep all values within the published contract; never introduce hidden requirements. Include a valid zero and repeated key with distinct payload; use a separately computed count/sum oracle. Ensure a quoted multiline CSV with leading-zero ID; test native parser on an admitted version. For JSONL include missing required property, explicit null where allowed, false, duplicate object key, duplicate ID if uniqueness applies, blank line, invalid UTF-8, malformed number and a malformed record after valid data. For compression provide a good file, truncated copy and oversized decoded fixture within bounded test generation; no decompression bomb. For filename tasks provide actual space, LF and leading-dash names, and an excluded symlink to a disposable sentinel outside the selected tree. Include sorted and unsorted join inputs with duplicate keys on both sides. For reliability seed an old output and inject failure at producer, transform and sink (simulated status), wrong semantic result and destination conflict. A valid repeated run should produce the same stable bytes; no-op preserves inode if the owner contract requires it.

For each test record ID, contract/version, input digest, expected status class or exact status where version-defined, expected counts/values, expected publication decision, and previous output digest. Independently calculate goldens using manual arithmetic and a distinct implementation; avoid using the learner's commands to generate the oracle. Inspect exact path multiplicity, parsed values, status and output bytes rather than only counts. Hash the assessor's fixture and oracle before/after; if an assessor discovers a fixture error, invalidate that case, correct it and provide a fair fresh test, not a retroactive hidden grading rule.

## 6. Public calibration exercises (unscored)

These commands are supplied for preparation and verification of this assessment document, not answers to an unseen examination. Run calibration blocks K01–K05 in order in the same private Bash session. Each is labeled, with manually authored expected stdout. Copy no real data. Bash `set -e` is used for ordinary unexpected failure; expected-failure experiments temporarily disable it and explicitly inspect statuses. `timeout` is used for selected processing stages, not a global security boundary. The author harness runs the full sequence with an additional timeout. Source/expected files in the calibration are separate names, not secret examiner goldens.

### K01 — Setup and inventory

```bash
# K01
set -euo pipefail
[[ $(id -u) != 0 ]] || { printf 'non-root required\n' >&2; exit 77; }
export LC_ALL=C TZ=UTC
umask 077
for cmd in id mktemp mkdir printf grep sort uniq join awk find xargs wc cmp sha256sum jq python3 gzip mv stat timeout cat rm df head sh; do
  command -v "$cmd" >/dev/null || exit 69
done
work=$(mktemp -d) || exit 73
cd "$work" || exit 73
avail=$(df -Pk . | awk 'NR==2 {print $4}')
[[ $avail =~ ^[0-9]+$ ]] && (( avail >= 10240 )) || exit 73
mkdir input expected stage output
mkdir input/names
printf 'a 10\nb 5\na 20\n' > input/groups
printf 'a 10\na 20\nb 5\n' > input/left
printf 'a east\na north\nb west\n' > input/right
printf 'a\nb\na\n' > input/repeat
printf 'one\ntwo' > input/text
printf 'x' > 'input/names/a space'
printf 'yz' > "input/names/"$'line\nbreak'
printf 'abc' > 'input/names/-dash'
printf 'id,name\n001,"Doe, Jane"\n002,"two\nlines"\n' > input/names.csv
printf '%s\n' '{"id":"r1","level":"INFO","enabled":false,"latency":0}' '{"id":"r2","level":"ERROR","enabled":true,"latency":5}' '{"id":"r2","level":"ERROR","enabled":true,"latency":7}' > input/events.jsonl
{ cat input/events.jsonl; printf '\n'; } > input/bad.jsonl
printf 'a 2 30\nb 1 5\n' > expected/groups
printf 'count=3\nsum=35\n' > expected/report
printf 'count=1\nsum=99\n' > output/report
printf '%s\n' '{"events":3,"errors":2,"requests":2,"sum":12}' > expected/summary.json
gzip -n -c input/events.jsonl > input/events.gz
python3 - <<'PY'
from pathlib import Path
b=Path('input/events.gz').read_bytes()
Path('input/truncated.gz').write_bytes(b[:-4])
PY
find input expected -type f -print0 | sort -z | xargs -0 -r sha256sum > stage/original.sha256
printf 'admitted\n'
```

Expected:

```text
admitted
```

### K02 — Text, command and aggregation comparison

```bash
# K02
[[ $(wc -c < input/text) -eq 7 ]]
[[ $(wc -l < input/text) -eq 1 ]]
[[ $(awk 'END {print NR}' input/text) -eq 2 ]]
[[ $(uniq input/repeat | wc -l) -eq 3 ]]
[[ $(sort -u input/repeat | wc -l) -eq 2 ]]
sort -c -k1,1 input/left
sort -c -k1,1 input/right
join --check-order input/left input/right > stage/join
[[ $(wc -l < stage/join) -eq 5 ]]
awk 'NF!=2 || $1 !~ /^[ab]$/ || $2 !~ /^[0-9]+$/ || length($2)>6 {bad=1;exit 2} {n[$1]++; s[$1]+=$2} END {if(bad)exit 2; for(k in n)printf "%s %d %.0f\n",k,n[k],s[k]}' input/groups | sort > stage/groups
cmp stage/groups expected/groups
find -P input/names -type f -print0 > stage/paths
python3 - <<'PY'
from pathlib import Path
p=Path('stage/paths').read_bytes().split(b'\0')
assert p[-1]==b''
assert sorted(p[:-1])==[b'input/names/-dash',b'input/names/a space',b'input/names/line\nbreak']
PY
[[ $(xargs -0 -r -n1 sh -c 'wc -c < "$1"' sh < stage/paths | awk '{s+=$1} END{print s}') -eq 6 ]]
printf 'text=7 bytes,1 LF,2 records; join=5; files=3 bytes=6\n'
cat stage/groups
```

Expected:

```text
text=7 bytes,1 LF,2 records; join=5; files=3 bytes=6
a 2 30
b 1 5
```

### K03 — Structured data reference and strict framing

Python CSV is a reference-only calibration: Lab 05 still requires native csvkit or Miller. This tiny JSONL contract allows repeated request IDs, exactly four keys, ASCII IDs r1/r2, INFO/ERROR, Boolean enabled and bounded nonnegative integer latency. The assessor's real contract may differ. Duplicate member names must be rejected before jq can overwrite them. The Python helper below checks this public fixture, not every JSON dialect.

```bash
# K03
python3 - <<'PY'
import csv
from pathlib import Path
with open('input/names.csv',encoding='utf-8',newline='') as f:
    rows=list(csv.reader(f,strict=True))
assert rows==[['id','name'],['001','Doe, Jane'],['002','two\nlines']]
assert Path('input/names.csv').read_bytes().count(b'\n')==4
print('CSV data records=2 LF=4 IDs=001,002')
PY
cat > stage/validate.py <<'PY'
import json,sys,re
from pathlib import Path
def unique(pairs):
    out={}
    for k,v in pairs:
        if k in out: raise ValueError('duplicate member')
        out[k]=v
    return out
def badconst(s): raise ValueError('nonstandard constant')
try:
    raw=Path(sys.argv[1]).read_bytes()
    if not 0<len(raw)<=65536: raise ValueError('size')
    lines=raw.decode('utf-8','strict').split('\n')
    if lines[-1]=='': lines.pop()
    if not 1<=len(lines)<=100: raise ValueError('count')
    for line in lines:
        if not line.strip(): raise ValueError('blank')
        o=json.loads(line,object_pairs_hook=unique,parse_constant=badconst)
        if type(o) is not dict or set(o)!={'id','level','enabled','latency'}: raise ValueError('keys')
        if type(o['id']) is not str or re.fullmatch('r[12]',o['id']) is None: raise ValueError('id')
        if o['level'] not in ('INFO','ERROR') or type(o['enabled']) is not bool: raise ValueError('fields')
        if type(o['latency']) is not int or not 0<=o['latency']<=1000000: raise ValueError('latency')
except (OSError,ValueError,TypeError,RecursionError):
    print('invalid synthetic input',file=sys.stderr); sys.exit(65)
PY
timeout 10s python3 stage/validate.py input/events.jsonl
if timeout 10s python3 stage/validate.py input/bad.jsonl 2>stage/validation.err; then exit 1; else rc=$?; fi
[[ $rc -eq 65 ]]
jq -Rnc 'inputs|fromjson' input/events.jsonl > stage/parsed.jsonl
jq -cs '{events:length,errors:map(select(.level=="ERROR"))|length,requests:map(.id)|unique|length,sum:map(.latency)|add}' stage/parsed.jsonl > stage/summary.json
cmp stage/summary.json expected/summary.json
jq -e -s '.[0].enabled==false and .[0].latency==0' stage/parsed.jsonl >/dev/null
printf 'blank rejected=65\n'
cat stage/summary.json
```

Expected:

```text
CSV data records=2 LF=4 IDs=001,002
blank rejected=65
{"events":3,"errors":2,"requests":2,"sum":12}
```

### K04 — Decoder integrity and publication gate calibration

This is a trusted tiny fixture experiment, not a general decoder admission implementation. The known original source and compressed copies were generated privately in K01; the decoded stream is bounded at 65,537 bytes using `head -c` and accepted only if within 65,536 bytes and both stages succeed. Test corrupt input with an explicit expected decoder failure; readable partial output is not valid. The private output directory is single-writer, and `mv --no-copy -T` is GNU-specific. Same-directory rename is atomic visibility, not crash durability.

```bash
# K04
set +e
timeout 10s gzip -dc input/events.gz | head -c 65537 > stage/decoded
s=("$?" "${PIPESTATUS[@]}")
set -e
[[ ${s[*]} == '0 0 0' && $(wc -c < stage/decoded) -le 65536 ]]
cmp input/events.jsonl stage/decoded
set +e
timeout 10s gzip -dc input/truncated.gz 2>stage/gzip.err | head -c 65537 > stage/partial
s=("$?" "${PIPESTATUS[@]}")
set -e
[[ ${s[1]} -eq 1 && ${s[2]} -eq 0 && ${s[0]} -eq 1 ]]
old=$(sha256sum output/report)
inode=$(stat -c '%i' output/report)
# Candidate is deliberately correct even though producer fails.
set +e
{ cat expected/report; exit 7; } | cat > stage/fail
s=("$?" "${PIPESTATUS[@]}")
set -e
[[ ${s[*]} == '7 7 0' ]]
cmp stage/fail expected/report
[[ $(sha256sum output/report) == "$old" && $(stat -c '%i' output/report) == "$inode" ]]
rm -- stage/fail
# Separate semantic failure with successful execution.
printf 'count=3\nsum=34\n' > stage/wrong
if cmp -s stage/wrong expected/report; then exit 1; else rc=$?; fi
[[ $rc -eq 1 && $(sha256sum output/report) == "$old" ]]
rm -- stage/wrong
# Verified positive path: destination is the previously created owned regular file.
[[ -f output/report && ! -L output/report && $(stat -c '%h' output/report) -eq 1 ]]
candidate=$(mktemp output/.candidate.XXXXXX)
trap '[[ -z ${candidate:-} ]] || rm -f -- "$candidate"' EXIT
awk '{n++;sum+=$2} END{printf "count=%d\nsum=%.0f\n",n,sum}' input/groups > "$candidate"
cmp "$candidate" expected/report
sha256sum -c --strict stage/original.sha256 > stage/integrity
mv --no-copy -T -- "$candidate" output/report
candidate=''
cmp output/report expected/report
published_inode=$(stat -c '%i' output/report)
candidate=$(mktemp output/.candidate.XXXXXX)
awk '{n++;sum+=$2} END{printf "count=%d\nsum=%.0f\n",n,sum}' input/groups > "$candidate"
cmp "$candidate" expected/report
cmp "$candidate" output/report
rm -- "$candidate"; candidate=''
[[ $(stat -c '%i' output/report) == "$published_inode" ]]
printf 'gzip valid; truncated rejected\nproducer=7,0 rejected; wrong report rejected\npublication verified; identical no-op\n'
cat output/report
```

Expected:

```text
gzip valid; truncated rejected
producer=7,0 rejected; wrong report rejected
publication verified; identical no-op
count=3
sum=35
```

### K05 — Stable digest and assessment decision tests

```bash
# K05
sha256sum input/groups output/report > stage/stable.1
sha256sum input/groups output/report > stage/stable.2
cmp stage/stable.1 stage/stable.2
sha256sum -c --strict stage/stable.1 > stage/stable.check
# A regenerated digest can match an incorrect result.
printf 'count=3\nsum=34\n' > stage/altered
sha256sum stage/altered > stage/altered.sha256
sha256sum -c --strict stage/altered.sha256 >/dev/null
if cmp -s stage/altered expected/report; then exit 1; else rc=$?; fi
[[ $rc -eq 1 ]]
python3 - <<'PY'
from fractions import Fraction as F
maxima=(20,25,25,30)
def decide(scores,gates):
    if len(scores)!=4 or len(gates)!=8 or any(g not in ('PASS','FAIL','PENDING') for g in gates): return 'INVALID'
    if any(s is not None and (type(s) not in (int,F) or not 0<=s<=m) for s,m in zip(scores,maxima)): return 'INVALID'
    if 'FAIL' in gates: return 'REMEDIATE'
    if any(s is None for s in scores): return 'PENDING'
    if sum(scores)<80 or any(s*10<m*7 for s,m in zip(scores,maxima)): return 'REMEDIATE'
    return 'PENDING' if 'PENDING' in gates else 'ELIGIBLE'
p=['PASS']*8
cases=[((16,20,20,24),p,'ELIGIBLE'),((20,25,17,30),p,'REMEDIATE'),((14,F(35,2),F(35,2),30),p,'REMEDIATE'),((15,F(35,2),F(35,2),30),p,'ELIGIBLE'),((20,25,25,30),['FAIL']+p[1:],'REMEDIATE'),((20,25,25,30),['PENDING']+p[1:],'PENDING'),((None,25,25,30),p,'PENDING'),((21,25,25,30),p,'INVALID'),((20,25,25,30),p[:-1],'INVALID'),((20,25,25,30),['N/A']+p[1:],'INVALID')]
for s,g,want in cases: assert decide(s,g)==want,(s,g,want)
print('10 decision assertions passed')
PY
sha256sum -c --strict stage/original.sha256 > stage/final.check
printf 'stable digest verified; altered semantic result rejected\n'
printf 'original and oracle checks=%s\n' "$(wc -l < stage/final.check)"
```

Expected:

```text
10 decision assertions passed
stable digest verified; altered semantic result rejected
original and oracle checks=16
```

The stable digest pair here is a miniature integrity demonstration, not a complete production manifest; D04 still requires source identity, configuration, code versions, counts, tool versions and separate audit. Preserve evidence inside the private workspace; only remove the named workspace after inspecting its absolute path and deciding no evidence is needed. No recursive cleanup command is supplied.

## 7. Public answer key and marking guidance (read after attempt)

### 7.1 Conceptual answers

- A01: `one\ntwo` contains 7 ASCII bytes, 1 LF and 2 records under the plain-text contract that admits an unterminated final record. UTF-8 characters can occupy multiple bytes; CRLF occupies two bytes. Character counts depend on encoding/locale; CSV logical records are not LF counts.
- A02: literal `a.b` matches a dot, whereas regex `a.b` matches a single intervening character. Use `grep -F -- 'a.b' file` for the literal and `grep -E -- '^a.b$' file` for a complete three-character record. Single quotes protect the pattern from shell expansion. GNU grep status 0=selected, 1=no selected lines, 2=error; inspect producer separately in a pipeline.
- A03: quoted CSV commas and newlines require format-aware parsing; JSONL requires one value per line and explicit encoding and schema. `has("key")` distinguishes missing from explicit null; jq `//` substitutes for false as well as null. Empty string and zero may be valid; validate against contract.
- A04: incremental sum/count retains bounded scalar state but keyed aggregation retains O(K) state for K distinct keys; slurp can grow with N records. External sort writes sorted runs then merges. Scratch, output coexistence, largest record and implementation overhead matter; `sort -S` is not a hard memory cap.
- A05: a corrupt decoder can emit correct-looking bytes then fail; inspect every required stage status. Same-filesystem rename changes namespace atomically but not persistence under crash; a digest compares bytes to a trusted reference, not semantic correctness or authenticity.

### 7.2 Public calibration arithmetic and solution mapping

| Task | Expected interpretation / solution direction |
|---|---|
| B01 | `grep -F`, `grep -E`, `rg --files` and explicit scope; inspect status before any other command. No new search fixture is run in K02; use Lab 01 and drills D01/D02 for public practice. |
| B02 | Left a has 2 rows and right a has 2: 4 pairs; b has 1×1=1; total 5. `uniq` only collapses adjacent equal lines; `sort -u` collapses globally under selected comparison. |
| B03 | a: count 2, sum 30, mean 15; b: count 1, sum 5, mean 5; global 35/3 ≈11.67, not (15+5)/2=10. K02 exercises counts/sums; Lab 03 owns malformed and mean tests. |
| B04 | Three exact paths, 1+2+3=6 bytes. NUL delimitation preserves LF and spaces; quoted `$1` protects arguments. A path list alone is not authorization or race resistance. |
| B05 | Use Lab 02's declared synthetic grammar, no retained canaries and exact unaffected-field oracle; Base64 length 4×ceil(5/3)=8 characters excluding line wraps; decode and compare bytes; inspect CRLF at bytes, normalize only a candidate. Not a new K-block test. |
| C01 | 2 data records, 3 logical records including header, 4 LF; IDs `001`,`002`; values `Doe, Jane` and `two\nlines`. `cut -d,` not a CSV parser. Python calibration not native-tool mastery. |
| C02 | Valid repeated request ID here (not unique event ID); 3 records; explicit false and zero preserved; blank record rejected. Duplicate JSON member names forbidden. |
| C03 | 3 events, 2 distinct requests, 2 ERROR events, total latency 12; error-code grouping requires a separate independent fixture and is not exercised here; 2/3≈66.67% event error proportion; 1/2=50% of requests contain an error. Neither is final request failure rate. |
| C04 | Blank record invalidates entire batch; do not count unknown logical records as zero or drop it. Zero latency valid. Correct schema and explicit rejects required. |
| C05 | Complete decoder succeeds and bytes match input; truncation fails even if data emitted. Calculate U/C and (1−C/U)×100 from measured byte counts; no universal codec ratio. |
| D01 | Status vector 7,0 and pipeline status 7 with pipefail; matching candidate must still be rejected. |
| D02 | Sum 34 differs from independent 35; execution success does not justify publication. |
| D03 | Initial output sum 99; after valid commit sum 35; repeated identical candidate removed, existing inode retained. |
| D04 | Matching stable digest ledgers; altered report digest can be regenerated but differs from trusted expected report. Full manifest/audit evidence required in actual project. |
| D05 | Owner baselines: Project 01 3 transactions / 2,300 cents; Project 02 3 samples A=2 B=1 / no missing or duplicate IDs; Project 03 3 events / 3 unique requests / 2 errors RATE_LIMIT and TIMEOUT. Review actual owner gates and new independent work. |
| D06 | State observation, minimal reproducer, stage-specific status, independent check, correction and regression test; no unsupported “fixed” claim. Learner must independently diagnose a fresh failure. |

### 7.3 Topic-to-task traceability

| Topic IDs | Assessment coverage |
|---|---|
| 01–03 | A01, B04, C04 (bytes, counts and preview) |
| 04–07 | A02, B01 (search and regex scope) |
| 08–11 | B02 (field extraction, joins, sorting, deduplication) |
| 12–14 | B05 (tr, sed, captures, safe edits) |
| 15–17 | B03, C03 (records, arithmetic and aggregation) |
| 18–21 | B04, B05, D03 (NUL, batching, split/format/stage; owner exercises for split/csplit/fold/column/nl) |
| 22–25 | A01, B05 (binary inspection, conversion, Base64 and line endings) |
| 26–27 | A03, C01 (CSV/TSV parser track) |
| 28–30 | A03, C02–C03 (JSON/JSONL) |
| 31 | A03, M5 (implementation-specific YAML, native owner evidence; not replaced by JSON) |
| 32–33 | A05, C03, C05 (compressed streams, log semantics) |
| 34–39 | A04–A05, C04, D01–D04 (validation, streaming, failure, publication, sort resources, manifests) |

Coverage mapping is not proof that each utility option has been assessed. Use owner lab/lesson records for individual native exercises and missing optional-tool verification.

## 8. Evidence submission, review and remediation

Create one evidence record per attempt. Keep examiner oracle separate and read-only. Do not include personal details, real credentials, prompts or secret paths. Record timestamps with explicit timezone, versions, exact command arguments, locale and declared contract. An unknown or not-run result must remain unknown or pending.

```text
Attempt ID / UTC date / synthetic fixture ID:
Contract version / allowed paths / resource admission:
Tool implementations and versions / locale / timezone:
Input manifest digest / independent oracle identity:
Task ID / predicted result / observed result / execution statuses:
Expected reject reason / actual reason / diagnostic evidence:
Input hashes before and after / previous output hash and inode:
Publication state (not attempted / rejected / committed / no-op / unknown):
Positive control and changed-input regression result:
Points earned and criterion evidence (A, B, C, D):
Gate M1–M8 state and evidence links:
Lab 01–08 / Project 01–03 owner gate records:
Defect, severity, root cause, correction and new fixture reattempt:
Learner defense / reviewer sign-off / decision / pending limitations:
```

Decision priority: invalid record → correct assessment record; observed mandatory failure → remediate; unknown marks/evidence → pending; below any numerical threshold → remediate; all marks and gates satisfied → eligible for reviewer sign-off. Eligibility is not the same as module freeze. A post-commit audit failure requires reconciling actual output before retry, not asserting the old file necessarily remains. Review affected tests, positive controls and cross-stage consequences. Retest failed skills with fresh unseen input; retain earlier attempts; never edit away evidence of failure. Do not average repeated attempts to conceal a failed gate.

### 8.1 Blank scoring sheet

| Category | Earned / maximum | Percent | Reviewer |
|---|---|---|---|
| A | — / 20 | — | Pending |
| B | — / 25 | — | Pending |
| C | — / 25 | — | Pending |
| D | — / 30 | — | Pending |
| Total | — / 100 | — | Pending |

| Gate | State | Evidence / corrective action |
|---|---|---|
| M1 | PENDING | |
| M2 | PENDING | |
| M3 | PENDING | |
| M4 | PENDING | |
| M5 | PENDING | |
| M6 | PENDING | |
| M7 | PENDING | |
| M8 | PENDING | |

Learner sign-off: pending. Reviewer sign-off: pending. Final learner mastery decision: pending. No learner assessment was performed in authoring.

### 8.2 Downstream handoff

Carry a verified command reference, validated dataset manifest, sanitized synthetic log report, failure-detection and recovery evidence, and a list of remaining tool/version limitations. These artifacts support later Linux networking/performance/development and data/ML/AI engineering practice. Do not claim production certification or move to a new module based solely on generated files. Revisit the roadmap and original freeze register; all relevant blockers require resolution or authorized explicit disposition.

## 9. Technical source and verification record

The assessment design is grounded in the provided roadmap and owner guides. The following external sources were retrieved through indexed authoritative documentation for technical corroboration; version differences matter and local tests are scoped to installed utilities. No full standards conformance or exhaustive multi-source corroboration is asserted.

| Source | Application |
|---|---|
| [GNU Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Last stage vs pipefail |
| [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | PIPESTATUS, status capture and shell options |
| [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | inputs, raw framing, fromjson, aggregation |
| [Python CSV documentation](https://docs.python.org/3/library/csv.html) | newline handling and CSV dialect caveats; native parser still required |
| [GNU sort manual](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | Sort order and checking; implementation-specific resource behavior |

Existing detailed technical references and native verification from owning lessons/labs/projects are inherited, not rerun in this turn. The new calibration only verifies the explicitly exercised cases. The assessor blueprint, native CSV assessment, fresh unseen implementation, yq and optional extensions are not executed as new assessments. Author test results cannot certify learner mastery.

### 9.1 Actual authoring tests and corrections

Reference runtime: Debian GNU/Linux 13 (trixie), GNU Bash 5.2.37, GNU Coreutils 9.7, jq 1.7, mawk 1.3.4 (20250131), CPython 3.13.5 and gzip 1.13. All five extracted Bash blocks passed `bash -n` and ran in order in a fresh private workspace owned by `nobody`, with an empty inherited environment, explicit PATH/HOME/TMPDIR/locale, no shell profiles and a 30-second outer timeout. Final stdout was compared exactly with manually authored expected output for each block. Stderr was empty (expected diagnostics captured into stage files). K01 root invocation was separately refused with exit 77. No installations or network operations took place during execution.

| Check | Observed outcome |
|---|---|
| K01 setup/admission | PASS |
| K02 text, joins, aggregation, inventory | PASS, 5 join rows and 3 paths totaling 6 bytes |
| K03 structured reference and framing | PASS, 2 logical CSV rows, 3 JSONL records, blank rejected with 65 |
| K04 decoder and publication | PASS, truncated rejected; failed producer and wrong report rejected; old output protected; no-op inode preserved |
| K05 digest and scoring | PASS, 10 decision assertions and 16 fixture/oracle digest checks |
| Exact stdout and Bash syntax | 5/5 each |
| Root refusal | 1/1 (77) |
| Native CSV and both yq implementations | Absent / pending |

Correction: initial execution succeeded but the predicted ledger count (14) disagreed with 16 observed entries. Corrected the count and strengthened admission (id, head, sh); all five blocks were rerun and matched exact expected outputs. The final structural count was narrowed to the scored-task section rather than also counting answer-key rows. The public calibration is smaller than the independent assessment: no claim that every assessed command, parser case or all 21 tasks were executed. Prior execution suites were not rerun.

## 10. Mandatory review register (76 original criteria)

Reviewed = assessed at document or assessment-design level. Mapped = covered by owner/independent task, not newly executed. Bounded pass = specifically tested example or structural check. Conditional = blocker remains. None constitutes learner sign-off or unconditional freeze.

| # | Original review criterion | Disposition | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Reviewed | Exact scheduled file 58 and filename. |
| 2 | Curriculum alignment | Reviewed | Roadmap and available owner guides; source gap disclosed. |
| 3 | Project tree coverage | Bounded pass | Three available trees agree on 59 paths; local inventory incomplete. |
| 4 | Topic completeness | Reviewed | All 39 topics mapped; owner tasks retained. |
| 5 | Technical accuracy | Bounded pass | Five calibration blocks and calculations; not exhaustive. |
| 6 | Source verification | Conditional | Five indexed authoritative references; exact upstream and corroboration pending. |
| 7 | Learning sequence | Reviewed | Preparation, calibration, independent attempt, remediation. |
| 8 | Beginner accessibility | Reviewed | Entry gates and examples; no new programming prerequisite. |
| 9 | Technical depth | Reviewed | Reasoning, trade-offs and failure defense. |
| 10 | Text and binary data accuracy | Bounded pass | K02 physical/logical count; binary owner coverage separate. |
| 11 | Character encoding accuracy | Reviewed | K03 strict UTF-8 decoder; exhaustive encoding tests not rerun. |
| 12 | Data-volume calculation accuracy | Bounded pass | 7 bytes, 1 LF, 2 records; 6 selected bytes. |
| 13 | Large-file inspection | Mapped | A04 and owner preview tasks; no new large-file test. |
| 14 | Grep accuracy | Mapped | A02/B01; no new grep execution. |
| 15 | Regular expression accuracy | Mapped | A02/B01/B05 and owner regex tests. |
| 16 | Shell quoting accuracy | Bounded pass | K02 quoted argument handling. |
| 17 | Ripgrep accuracy | Mapped | B01 and native rg Lab 01 requirement. |
| 18 | Field-extraction accuracy | Mapped | B02/C01 and native projection task. |
| 19 | Dataset combination accuracy | Bounded pass | K02 five join rows. |
| 20 | Sorting accuracy | Bounded pass | K02 sorted-order check and group ordering. |
| 21 | Locale-dependent behavior | Bounded pass | C locale set; other locales not tested. |
| 22 | Deduplication accuracy | Bounded pass | K02 adjacent 3, global 2. |
| 23 | Character transformation | Mapped | B05 and owner tr exercises. |
| 24 | Sed accuracy | Mapped | B05 and Lab 02; no new sed tests. |
| 25 | Safe file editing | Reviewed | No in-place edits, staged verification. |
| 26 | AWK processing accuracy | Bounded pass | K02 AWK fields and aggregate. |
| 27 | AWK transformation accuracy | Bounded pass | K02 counts/sums; malformed test in independent task. |
| 28 | Aggregation accuracy | Bounded pass | K02 and K03 totals; manual means. |
| 29 | Bulk-processing accuracy | Bounded pass | K02 find/xargs; batch failures not rerun. |
| 30 | Filename-handling safety | Bounded pass | Three exact unusual paths; concurrent mutation untested. |
| 31 | Stream splitting and formatting | Mapped | B05 and owner split/format tasks. |
| 32 | Binary inspection accuracy | Mapped | A01/B05 and owner binary inspection; missing tools disclosed. |
| 33 | Encoding-conversion accuracy | Mapped | B05 and owner conversion tasks. |
| 34 | Base64 accuracy | Mapped | B05 and Base64 arithmetic; no new codec test. |
| 35 | Line-ending normalization | Mapped | A01/B05 and normalization owners. |
| 36 | CSV and TSV accuracy | Bounded pass | K02 keyed text and K03 logical CSV values. |
| 37 | Structured CSV parsing | Conditional | Python CSV reference only; native parser pending. |
| 38 | JSON format accuracy | Bounded pass | K03 restricted JSON schema; duplicate-member guard not separately fault-tested. |
| 39 | Jq processing accuracy | Bounded pass | K03 jq summary and false/zero check. |
| 40 | JSONL processing accuracy | Bounded pass | Blank record rejection; broader cases in blueprint. |
| 41 | YAML processing accuracy | Conditional | Lesson 31 mapped; native YAML pending. |
| 42 | Yq implementation compatibility | Conditional | Both yq implementations unavailable. |
| 43 | Compressed-stream processing | Bounded pass | K04 gzip complete/truncated; zstd owner evidence separate. |
| 44 | Log-processing accuracy | Bounded pass | K03 event/request counts; error-code/timestamp assessment separate. |
| 45 | Data-validation accuracy | Bounded pass | K03 schema and blank rejection, not comprehensive negatives. |
| 46 | Data-transformation correctness | Bounded pass | Group and event golden outputs; wrong report rejection. |
| 47 | Streaming and memory behavior | Reviewed | A04 retained state; no new RSS experiment. |
| 48 | Pipeline failure handling | Bounded pass | K04 vector 7,0 and decoder failure. |
| 49 | Safe output publication | Bounded pass | K04 rename and reject paths; durability/concurrency untested. |
| 50 | Idempotency and reproducibility | Bounded pass | K04 inode-preserving no-op and K05 stable digest. |
| 51 | Large-data processing | Mapped | A04 and Lesson 38; no disk-exhaustion/performance trial. |
| 52 | Data provenance accuracy | Reviewed | D04 provenance requirements; no signed provenance. |
| 53 | Data-integrity verification | Bounded pass | K05 16 digests; rehashed wrong output rejected semantically. |
| 54 | ETL project accuracy | Mapped | D05 and E01–E08; no new project run. |
| 55 | ML dataset profiling | Mapped | D05 and M01–M08; no new project run. |
| 56 | AI inference log-analysis project | Mapped | D05 and I01–I08; no new project run. |
| 57 | Command and pipeline verification | Bounded pass | Five syntax and exact stdout checks in non-root workspace. |
| 58 | Platform compatibility | Conditional | Debian GNU/Bash only; other platforms untested. |
| 59 | Troubleshooting methodology | Reviewed | D06 diagnosis and remediation. |
| 60 | Evidence integrity | Bounded pass | Separate public oracle, digests and evidence limits. |
| 61 | Practical applicability | Reviewed | Unseen blueprint and practical handoff. |
| 62 | Practical safety and accessibility | Bounded pass | Root refusal 77; small private workload. |
| 63 | Data protection | Bounded pass | Original hashes and previous result preservation. |
| 64 | Security and privacy | Reviewed | Synthetic-only, scope, privacy veto; no certification. |
| 65 | Redaction correctness | Mapped | B05 and Lab 02 canary/field evidence; not rerun. |
| 66 | Resource and cost awareness | Reviewed | Bounded fixtures, timeout and scratch; no hard quotas. |
| 67 | Laboratory coverage | Reviewed | All 8 lab thresholds/tracks preserved; learner pending. |
| 68 | Practical project coverage | Reviewed | All 3 project thresholds and owner gates; learner pending. |
| 69 | Supporting document coverage | Reviewed | Seven existing support links; practice questions scheduled. |
| 70 | Prerequisite management | Conditional | Entry gates preserved; missing early lessons and tools. |
| 71 | Scope management | Reviewed | No training/deployment/certification. |
| 72 | Learning outcomes | Reviewed | Explicit outcomes and criterion-level scoring. |
| 73 | Assessment coverage | Bounded pass | 21 tasks, 10 decision assertions; unseen assessment pending. |
| 74 | Industry relevance | Reviewed | ETL, ML data and AI operations mapped. |
| 75 | Structural consistency | Bounded pass | Tree, links, weights and prior hashes checked. |
| 76 | Objective fulfillment | Conditional | Assessment candidate generated; mastery and freeze unresolved. |

## 11. Finalization and freeze disposition

**Reviewed candidate; unconditional freeze withheld.** Restore and review Lessons 01–19 and the exact unavailable upstream revision; resolve missing native-tool evidence (including column, xxd/hexdump, dos2unix/unix2dos, native CSV and both yq implementations), applicable optional tracks, exhaustive source and implementation corroboration, platform and resource verification, crash durability and concurrent filesystem safety where applicable, and actual independent learner assessment and reviewer sign-off. No prior author evidence substitutes for a native or learner gate.

Author decisions: task IDs, 180-minute planning estimate, criterion-level scoring, M1–M8 labels, bounded calibration datasets, reviewer forms, unseen-fixture protocol and sample decision assertions. Existing source weights, thresholds, vetoes and owner rubrics remain unchanged. All 38 prior Markdown files were hashed before and after; none modified. Actual local inventory after this file: 39/59; reported generation 58/59 includes 19 locally unavailable earlier lessons. One supporting document remains scheduled.

Next scheduled file (59/59): module root `practice-questions.md`, subject to outstanding freeze requirements.
