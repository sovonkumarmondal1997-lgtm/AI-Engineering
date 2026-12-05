# 31 — yq, YAML processing and implementation differences

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `31-yq-yaml-processing-and-implementation-differences.md` (31/59)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 3–5 hours plus remediation (planning estimate, not measured).

## 1. Purpose, curriculum alignment and learning outcomes

YAML is widely used to express application configuration, infrastructure declarations and automation settings. In this lesson, learn to inspect and transform small, authorized YAML documents without confusing YAML presentation with its underlying values or confusing two incompatible programs called `yq`.

The attached module roadmap (§5, File 31) requires nested mappings, sequences, scalars, indentation, document markers, anchors, aliases, tags, YAML 1.1/1.2 differences, both yq implementations, safe parsing, bounded resources, and independent type/range/document-count verification. Its original example is `yq '.service.port' input/config.yaml` with expected value 8080. The earlier prompt governs source verification, safe practice, assessment and freeze. The current lesson implements that scope, not a redesign of the module. The 59 file entries and 12 directory entries agree in order and name across the supplied module roadmap, prompt and available dated Computer Fundamentals tree; the exact earlier `Computer_Fundamentals(2).md` revision named by the prompt is not present. The actual upstream lesson bodies and learner mastery evidence are not all supplied. Treat these references as intended coverage, not proof of competence.

```text
01-Computer Fundamentals/
└── 02-Linux_Fundamentals/
    └── 03-Linux-Text-and-Data-Processing/
        └── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
            └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Prerequisite check

| Reuse | Before proceeding, demonstrate |
|---|---|
| Stage 0 data representation and filesystems | UTF-8 bytes differ from characters; text is stored as bytes |
| Stage 1 overview and command-line module | private non-root workspace, quoting, stdin/stdout/stderr, pipefail, exit status |
| Filesystem/system administration | original file preservation, checksums, authorized paths |
| Files 01, 08, 22–25 | distinguish lines, fields, bytes, encoding and newline normalization |
| Files 26–27 | why a delimiter-only parser cannot parse all structured records |
| Files 28–30 | JSON types, null vs missing, jq selectors, `map`, `select`, `-e`, document vs stream |

If a check fails, revise the named prerequisite and retest. No prior Python, YAML programming, Kubernetes, cloud service or infrastructure-as-code expertise is assumed. A supplied reference helper uses Python solely as a black-box verification aid; the learning target remains Linux and yq. No paid compute.

### 1.2 Outcomes and scope

After studying, you should independently be able to:

- Explain YAML representation, serialization, scalar resolution, nesting and presentation styles using a hand-traced example.
- Identify the installed yq implementation and select its supported syntax instead of guessing from the executable name.
- Extract a nested field, inspect its type, select sequence elements and construct a small sanitized configuration view.
- Explain why quoted ports, false values, duplicate keys, aliases, multiple documents, unknown tags and schema differences matter.
- Validate input and output using a declared contract, compare JSON values independently, and detect failures without overwriting configuration.
- Demonstrate the selected native yq workflow and independently defend your result before claiming mastery.

Study sequence: conceptual model → handwritten examples → implementation admission → guided queries → validation and negative cases → mini-project → independent exercises → assessment. This is the final structured-data lesson of SC08. File 32 introduces compressed streams; Files 33–39 extend log analysis, quality checks, streaming, publication and manifests. Later DevOps, Data Engineering, MLOps and AI infrastructure courses own deployment semantics, configuration management, schemas at scale and production orchestration. Do not deploy or modify any live service here.

## 2. What YAML represents and why engineers use it

YAML (YAML Ain't Markup Language) is a serialization language: a way to represent data in text that a parser can turn into values or a graph of nodes. It is not a shell script and does not itself deploy a service. An application decides what the parsed values mean. For example:

```yaml
service:
  name: inference-demo
  port: 8080
  enabled: false
  replicas: 2
  deployment_id: '001'
  note: null
routes:
  - /health
  - /predict
```

The root is a mapping (key/value associations). `service` is a nested mapping. `routes` is a sequence (ordered collection). `8080` is an integer; `false` is a Boolean; `'001'` is a string; `null` is an explicit null. The values are illustrative synthetic settings, not a deployed system. Quoting the identifier protects its textual representation across the declared subset. A port is a value here, not an open socket.

| Concept | Example | Interpretation |
|---|---|---|
| Mapping | `port: 8080` | Named field with an associated value |
| Sequence | `- /health` | One ordered element |
| Scalar | `false` | Single value, resolved using a schema |
| Nested value | `service.port` | Traversal path; the dot is selector syntax, not a literal YAML key separator |
| Flow collection | `{port: 8080}` or `[/health, /predict]` | Alternate compact representation |
| Comment | `# demo only` | Presentation annotation, not ordinary data |
| Document start/end | `---` / `...` | Document boundary indicators |

YAML permits more than JSON's tree of objects and arrays: tags, aliases and non-string mapping keys can require special handling. Conversion into JSON may lose information or fail. A restricted JSON-compatible subset is deliberately chosen for this lesson. See YAML 1.2.2 [S01], change notes [S02], and PyYAML reference [S08].

### 2.1 From bytes to typed data

```text
UTF-8 text -> scanner/parser -> events -> compose node graph
                                           |
                           schema resolves scalar tags/types
                                           |
                         construct values / evaluate query
                                           |
                         YAML or JSON serialization
                                           |
                       application contract validation
```

This is a conceptual pipeline; implementations may combine stages or apply resolution during composition. Indentation expresses structure in block collections. Use spaces consistently (two per level here), not tabs for indentation. Quoted scalars and flow collections have their own grammar. A colon followed by space separates mapping keys and values; a `#` in a quoted string is not a comment. Never search for a nested field with a regex and assume that nesting, comments or block strings were interpreted correctly.

Trace `service.port`: the selector starts at the root, retrieves the value under `service`, then looks up `port`. A missing key may produce null-like output, depending on the tool. The printed text `8080` cannot distinguish a string from a number. Check presence and type explicitly.

### 2.2 Scalar styles and line breaks

```yaml
literal: |
  alpha
  beta
folded: >
  alpha
  beta
stripped: |-
  alpha
  beta
quoted: "alpha\nbeta"
```

For these exact examples with a final LF, the values are respectively `alpha\nbeta\n`, `alpha beta\n`, `alpha\nbeta`, and `alpha\nbeta` (backslash notation denotes an actual newline). Literal style retains the internal newline; folded style folds these ordinary adjacent lines to a space; `-` strips the final line break; double quotes recognize escapes. More-indented lines, blank lines and chomping modifiers have additional rules; do not extrapolate the simple folding rule to every block. See [S01], [S08].

Worked byte calculation: ASCII `alpha` = 5 bytes, `beta` = 4 bytes. Literal value = 5 + 1 + 4 + 1 = 11 UTF-8 bytes. Folded value is also 11 bytes in this example, but the sixth byte is space (`20`) instead of LF (`0a`). Stripped value = 10 bytes. Equal byte counts do not imply equal content. Serialized YAML bytes also include keys, indentation and indicators; these counts are decoded values, not file sizes.

### 2.3 Schema and type resolution: YAML 1.1 versus 1.2

The schema in this discussion is a set of tag-resolution rules, not an application validation schema. YAML 1.2 core resolves plain `true`/`false` (including specified case variants) as Boolean; `yes`, `no`, `on`, `off` are strings under the core schema. YAML 1.1-style resolution commonly treats the latter as Booleans. Older octal notation and timestamps are additional compatibility traps. YAML 1.2 core uses `0o` for octal. Quoted strings are not automatically integers simply because their characters are digits. Explicit tags can change the interpretation of quoted scalars. See [S01], [S02], [S08], [S09].

| Plain spelling | YAML 1.2 core interpretation | PyYAML 6.0.3 reference behavior (tested below) |
|---|---|---|
| `yes` | string | Boolean true |
| `off` | string | Boolean false |
| `012` | decimal integer 12 | integer 10 (octal) |
| `0o12` | integer 10 | string |
| `2026-01-01` | string | date object |
| `'012'` | string | string |
| `null` | null | null |
| `false` | Boolean false | Boolean false |

Do not claim that all yq builds implement exactly one schema. Verify the actual implementation on representative inputs. Our project accepts only canonical decimal integers without leading zeros, lowercase `true`, `false`, `null`, and recommends explicit quoted strings for ambiguous literals. The reference helper rejects unsupported resolved types, and the native model comparison rejects conversion differences. This narrower policy is an engineering choice, not a claim that other valid YAML is invalid in general.

### 2.4 Documents, anchors, aliases, tags and duplicate keys

```yaml
---
defaults: &base
  retries: 2
worker: *base
---
service:
  port: 8081
```

Here the first document contains an anchored mapping and an alias referring to it; the second is a separate document. Anchors identify nodes within a document, not a filesystem reference. Aliases may create shared or recursive graphs. Merge-key behavior (`<<`) is an extension/legacy convention whose support and precedence depend on implementation; do not use it without testing. JSON cannot directly represent shared graph identity or cycles. Expansion may consume substantial memory; even safe constructors do not provide a resource sandbox. The project rejects all anchors, aliases, explicit tags, directives, merge keys and extra documents before transformation.

Tags identify a node's intended type, for example `!!str 8080`. Custom tags may carry application-specific meanings. Do not instantiate arbitrary objects, evaluate expressions from data, expand untrusted includes or execute content. An unknown tag may be accepted, ignored or rejected by different processors. Duplicate equal keys violate mapping uniqueness [S01]; permissive parsers may silently keep one value. Quoted and unquoted key spellings can represent the same string, so check the parsed key values before constructing a mapping. A successful parse alone is not proof of unique keys or application validity.

## 3. Identify the implementation before using yq

Two widely used tools share the executable name but do not share a command language or all options. This lesson selects either one for live mastery, not both as mandatory installations. [S03–S07]

| Aspect | Mike Farah yq v4 | Kislyuk yq |
|---|---|---|
| Architecture | Go CLI operating on YAML nodes; jq-like expression language | Python YAML-to-JSON adapter invoking external jq |
| Basic query | `yq eval '.service.port' file.yaml` | `yq '.service.port' file.yaml` |
| Default document output | YAML for YAML input, subject to flags and scalar rendering | jq JSON output |
| JSON serialization | `-o=json` | Default; use jq `-c` if compact is required |
| YAML output | YAML output format (e.g. `-o=yaml`) | `-y` |
| Inspect type | `.service.port | tag` (`type` is an alias for tag) | `.service.port | type` (jq JSON types) |
| All documents together | `eval-all` loads documents for combined expression | jq slurp `-s` over transcoded inputs |
| Preserve styles/tags | Node-aware operations; comments/styles may change | `-Y` encodes extra round-trip metadata into JSON; filters must account for it |
| In-place editing | `-i` | `-i` with suitable YAML-output mode; avoid |
| Exit behavior | `-e` makes null/false/no match unsuccessful | jq statuses forwarded; YAML parse error reported as 1 |

Do not use `-y`, `-Y`, `-o=json`, `eval-all`, `--arg` or `strenv` interchangeably without checking the chosen tool's documentation. Mike Farah's `type` is not jq's `type`. In Kislyuk `-Y`, injected metadata can change an array's apparent length or introduce extra mapping keys; comments are not a generally preserved round-trip guarantee. Both serializers can change layout; retain the original file and verify parsed values instead of assuming text identity. See [S03], [S04], [S05], [S06], [S07].

Admission commands (inspect only, not an installation recipe):

```text
command -v yq
type -a yq
yq --version
yq --help
command -v jq
jq --version
```

If `yq` is absent, do not execute the native blocks. Record it as pending. If present, identify the upstream project, actual version, resolved path and package provenance, compare its help with the relevant source, then choose one track. A package named `yq` is not sufficient evidence of identity; Debian trixie's documented `yq` package is the Kislyuk wrapper [S07]. If a trusted administrator authorizes installation into a disposable VM or approved virtual environment, obtain the selected version through trusted distribution or upstream release channels and verify provenance. Do not use `sudo`, unreviewed shell installers, or install over another yq on a primary workstation. The reference environment lacks both native implementations; no installation was attempted. Documented native outputs below are unexecuted expectations, not observed results.

## 4. Safe laboratory and fixtures

Use an authorized private local Linux workspace (ordinary user, no production or personal configuration, no shared attacker-writable directory). WSL guest-native Linux storage or an isolated VM/container may work if the utilities are installed; permission and link semantics may differ. Do not mount real secrets. Initial inputs below are tiny; project admission limits are 16 KiB input, 200 YAML events, nesting depth 12, at most 8 routes. These are pedagogical limits, not universal resource capacities. Use a 10-second timeout for each ordinary bounded demonstration (and each rejection case); allow up to 45 seconds for the full regression loop, sufficient free space (at least 10 MiB for these fixtures), and an appropriate memory/CPU sandbox for hostile input (not covered; do not parse hostile files here). `timeout` does not cap memory. Do not print actual tokens, environment dumps, real service configs, or untrusted terminal control sequences.

Start a dedicated Bash session in an approved parent directory; create a new workspace using `umask 077; lab=$(mktemp -d ./yaml-lab.XXXXXX) && cd -- "$lab"` and stop if creation fails. Check `id -u`, `pwd -P`, `df -h .`, tool versions and authorization. The following blocks assume this empty workspace. Run in order, stop on unexpected failure, never copy a command into an important directory. Commands are non-root. The authoring harness runs each reference block in the same fresh private workspace (separate Bash invocations). Each block uses strict Bash settings or explicitly captures an intended failure. References to `python3` require an already admitted interpreter and PyYAML; otherwise perform the manual predictions and defer live reference checks. The helper is supplied, not a programming assignment.

<!-- test: fixtures -->
```bash
set -euo pipefail
[ "$(id -u)" -ne 0 ]
umask 077
export LC_ALL=C
mkdir input output expected scripts
cat > input/config.yaml <<'YAML'
service:
  name: inference-demo
  port: 8080
  enabled: false
  replicas: 2
  deployment_id: '001'
  note: null
routes:
  - /health
  - /predict
YAML
cat > input/styles.yaml <<'YAML'
literal: |
  alpha
  beta
folded: >
  alpha
  beta
stripped: |-
  alpha
  beta
quoted: "alpha\nbeta"
YAML
cat > input/types.yaml <<'YAML'
- yes
- off
- 012
- 0o12
- 2026-01-01
- '012'
- null
- false
YAML
printf 'port: 8080\nport: 9090\n' > input/duplicate-demo.yaml
printf '%s\n' '---' 'port: 8080' '---' 'port: 9090' > input/multi-demo.yaml
printf 'base: &a [1, 2]\nother: *a\n' > input/alias-demo.yaml
printf 'port: !!str 8080\n' > input/tag-demo.yaml
printf 'service: [\n' > input/malformed-demo.yaml
printf '{"name":"inference-demo","port":8080,"enabled":false,"route_count":2}\n' > expected/summary.json
printf 'fixtures ready\n'
```

Expected stdout: `fixtures ready`. The setup creates only new files; repeating it in the same workspace fails at `mkdir`. No original source file is overwritten.

## 5. Native yq guided learning (choose one track)

All code in this section is documentation-based, Bash syntax-checked only. It must be tested with an identified version on the learner's approved lab. Use the synthetic `input/config.yaml` only. Each block assumes the matching yq implementation is on PATH; do not run both tracks with the same executable. Set `LC_ALL=C` and use `set -euo pipefail` in Bash. Commands are read-only on input; output goes to stdout. Do not run native examples on malformed fixtures unless you have deliberately admitted a bounded negative test.

### 5.1 Track A — Mike Farah yq v4

Syntax: `yq eval EXPRESSION FILE [FLAGS]`. Expression is single-quoted so the shell does not expand it. `eval` acts on each document in sequence, not an assertion of exactly one document. `-o=json` chooses JSON output. `-e` is useful for predicates, not for extracting a valid false Boolean. [S03–S05]

<!-- native: farah-select -->
```bash
set -euo pipefail
yq eval '.service.port' input/config.yaml
yq eval '.service.port | tag' input/config.yaml
yq eval '.service.deployment_id | tag' input/config.yaml
yq eval '.routes[0]' input/config.yaml
```

Expected logical results in order: `8080`, `!!int`, `!!str`, `/health`. This is the original roadmap port example, with explicit `eval`. Scalar formatting may vary; record actual output. `tag` reveals what printing a scalar alone hides.

<!-- native: farah-project -->
```bash
set -euo pipefail
yq eval -o=json '{"name": .service.name, "port": .service.port, "enabled": .service.enabled, "route_count": (.routes | length)}' input/config.yaml
yq eval -e '(.service.port | tag) == "!!int"' input/config.yaml
```

Expected first result: a JSON object with name `inference-demo`, numeric port 8080, Boolean false, and route_count 2; second result: true with successful status. Whitespace/key order may differ. The predicate proves only one type condition, not the whole contract. Construct an allowlist rather than dumping every field. Avoid `-i`; a modification expression can be tried against stdout without altering input.

<!-- native: farah-update -->
```bash
set -euo pipefail
yq eval '.service.replicas = 3' input/config.yaml
```

Expected value of replicas in emitted YAML: 3. The original remains 2. Comments and style may change. This is not a deployment. Before any real authorized write, require input validation, known destination, staged output, independent parse and approval (File 37 covers publication in depth).

### 5.2 Track B — Kislyuk yq (jq wrapper)

Syntax: `yq [OPTIONS] JQ_FILTER [FILES]`. YAML is transcoded into JSON before jq executes. `-y` returns YAML; `-Y` carries round-trip metadata, so it is not a safe drop-in option for arbitrary counting filters. Do not assume the wrapper's YAML-to-JSON conversion preserves native tags or all graph semantics. [S06–S07], jq [S10].

<!-- native: kislyuk-select -->
```bash
set -euo pipefail
yq '.service.port' input/config.yaml
yq '.service.port | type' input/config.yaml
yq '.service.deployment_id | type' input/config.yaml
yq -r '.routes[0]' input/config.yaml
```

Expected results: `8080`, `"number"`, `"string"`, `/health`. Note the quotes around JSON strings without `-r`. The `type` operation is jq's, not a YAML tag query.

<!-- native: kislyuk-project -->
```bash
set -euo pipefail
yq -c '{name:.service.name,port:.service.port,enabled:.service.enabled,route_count:(.routes|length)}' input/config.yaml
yq -e '.service.port | (type=="number" and .==floor and .>=1 and .<=65535)' input/config.yaml
```

Expected JSON semantics match Track A; predicate prints true and returns success. JSON numbers do not preserve all YAML integer/float distinctions; range/integrality is checked here, but original YAML tags still require preflight. The wrapper forwards jq options; do not apply this syntax to the Go tool without verification.

<!-- native: kislyuk-update -->
```bash
set -euo pipefail
yq -y '.service.replicas = 3' input/config.yaml
```

Expected YAML semantics: replicas 3, all other values unchanged; presentation need not match. No in-place flag. Verify the unchanged input hash after execution. For `-Y`, study [S06] and predict how injected style/tag metadata can invalidate `length` or iteration before trying a version-matched example. Do not use it for the project's simple count.

### 5.3 Comparison and status interpretation

In either track `yq -e` should not be treated as a universal parser validator. A valid `.service.enabled` equals false; a missing key might also produce an unsuccessful status. Use a Boolean assertion of the condition you actually intend (`enabled` must exist and have Boolean type). Record stdout, stderr and status immediately. A stream with one valid document followed by a broken one can yield partial output; never publish on a successful-looking prefix. Native error codes and scalar output formatting must be checked on the installed version. A final successful query does not prove document count, key uniqueness or application semantics.

## 6. Controlled reference experiments (live-tested in authoring environment)

The following use PyYAML 6.0.3 and jq 1.7, **not yq**. They demonstrate format semantics and a narrow independent reference; they do not establish either native yq's behavior. All examples use authorized synthetic fixtures only. No unsafe object constructors are invoked.

<!-- test: style-and-types -->
```bash
set -euo pipefail
python3 - <<'PYCODE'
import yaml, json
from pathlib import Path
styles=yaml.safe_load(Path('input/styles.yaml').read_text(encoding='utf-8'))
for k,v in styles.items():
    print(k, json.dumps(v), len(v.encode('utf-8')))
for v in yaml.safe_load(Path('input/types.yaml').read_text(encoding='utf-8')):
    print(type(v).__name__, repr(v))
PYCODE
```

Expected stdout (exact in reference environment):

```text
literal "alpha\nbeta\n" 11
folded "alpha beta\n" 11
stripped "alpha\nbeta" 10
quoted "alpha\nbeta" 10
bool True
bool False
int 10
str '0o12'
date datetime.date(2026, 1, 1)
str '012'
NoneType None
bool False
```

Interpretation: the date is a Python date object, not automatically JSON serializable. These observed types are reference-loader behavior, not a prediction for both yq implementations. The 11-byte counts agree with the hand calculation.

<!-- test: graph-and-documents -->
```bash
set -euo pipefail
python3 - <<'PYCODE'
import yaml
from pathlib import Path
read=lambda name: Path('input/'+name).read_text(encoding='utf-8')
print('duplicate retained:',yaml.safe_load(read('duplicate-demo.yaml'))['port'])
print('document count:',len(list(yaml.safe_load_all(read('multi-demo.yaml')))))
a=yaml.safe_load(read('alias-demo.yaml'))
print('shared alias identity:',a['base'] is a['other'])
print('explicit tag type:',type(yaml.safe_load(read('tag-demo.yaml'))['port']).__name__)
try:
    yaml.safe_load(read('malformed-demo.yaml'))
except yaml.YAMLError:
    print('malformed: rejected')
else:
    raise SystemExit('unexpected acceptance')
PYCODE
```

Expected stdout:

```text
duplicate retained: 9090
document count: 2
shared alias identity: True
explicit tag type: str
malformed: rejected
```

The duplicate is intentionally invalid under YAML mapping uniqueness. This demonstrates why `safe_load` alone is insufficient, not why duplicates are allowed. The tiny alias fixture demonstrates identity; never experiment with uncontrolled expansion or recursion.

## 7. Integrated mini-project — validated configuration summary

### 7.1 Problem and contract

An AI service team needs a small sanitized configuration summary for a review. The source YAML must remain unchanged. The report includes only service name, port, enabled flag and route count, not deployment ID or note. No network requests, deployment, secrets or production configuration. Input is a single UTF-8 document with no BOM; plain canonical integers, lowercase Boolean/null spellings, string keys, no explicit tags/anchors/aliases/directives/merge keys, no duplicate keys. Only the following exact application schema is accepted:

| Field | Rule |
|---|---|
| Root | Exactly `service` and `routes` |
| `service` | Exactly `name`, `port`, `enabled`, `replicas`, `deployment_id`, `note` |
| `name` | Lowercase ASCII identifier `[a-z][a-z0-9-]{0,31}` |
| `port` | Integer (not Boolean), 1–65535 |
| `enabled` | Boolean, false is valid |
| `replicas` | Integer, 1–10 |
| `deployment_id` | String of exactly three ASCII digits, preserve leading zero |
| `note` | Explicit null or printable ASCII string of at most 80 characters |
| `routes` | 1–8 unique strings matching `/[a-z][a-z0-9-]{0,31}` |

The contract rejects many otherwise legal YAML documents, such as multiple documents or floating point numbers. That is a local policy, not a new YAML standard. Bounded trusted fixtures only. Unknown input should be quarantined or rejected according to approved policy, not automatically coerced. Output must equal the independently predicted object; count = 1 `/health` + 1 `/predict` = 2; 8080 within 1–65535, replicas 2 within 1–10, `false` retained. The manually written expected JSON in Section 4 is the golden result. `deployment_id` and `note` absent from summary by design.

```text
immutable YAML -> size/event/document/depth preflight
               -> parse nodes + duplicate/type checks
               -> application schema checks
               -> stage JSON-compatible representation
               -> selected query engine (native yq OR reference jq)
               -> independent expected-value comparison
               -> publish new report only if all gates pass
```

### 7.2 Supplied reference helper (read, do not memorize)

The helper implements a restricted data model using `yaml.parse` events followed by `yaml.compose` nodes with `SafeLoader`. It checks before constructing a Python mapping, avoiding duplicate overwrite. It rejects unsupported implicit types rather than silently normalizing them. It never uses arbitrary object constructors. Input is capped before parsing, events and depth bounded before composition. These limits are not comprehensive protections for hostile input, parsers or concurrent changes; the lab is a trusted single-writer workspace. Explicit type checks avoid Python's Boolean-as-integer trap. Expected values are calculated independently of jq's filter using the checked model. Python is an implementation aid, not an additional curriculum prerequisite.

<!-- test: helper -->
```bash
set -euo pipefail
cat > scripts/check_yaml.py <<'PYCODE'
import json, re, sys
from pathlib import Path
import yaml
from yaml.events import (DocumentStartEvent, CollectionStartEvent,
                         CollectionEndEvent, AliasEvent)
from yaml.nodes import MappingNode, SequenceNode, ScalarNode
TAG='tag:yaml.org,2002:'
def reject(reason):
    raise ValueError(reason)
def load(path):
    with open(path,'rb') as f:
        raw=f.read(16385)
    if not raw or len(raw)>16384 or raw.startswith(b'\xef\xbb\xbf'):
        reject('size or BOM')
    text=raw.decode('utf-8',errors='strict')
    depth=docs=0
    for n,e in enumerate(yaml.parse(text, Loader=yaml.SafeLoader),1):
        if n>200: reject('event budget')
        if isinstance(e,DocumentStartEvent):
            docs+=1
            if docs>1 or e.version or e.tags: reject('documents/directives')
        if isinstance(e,AliasEvent) or getattr(e,'anchor',None) is not None:
            reject('alias/anchor')
        if getattr(e,'tag',None) is not None: reject('explicit tag')
        if isinstance(e,CollectionStartEvent):
            depth+=1
            if depth>12: reject('depth')
        if isinstance(e,CollectionEndEvent): depth-=1
    if docs!=1: reject('document count')
    root=yaml.compose(text,Loader=yaml.SafeLoader)
    def convert(n):
        if isinstance(n,MappingNode) and n.tag==TAG+'map':
            result={}
            for k,v in n.value:
                if not isinstance(k,ScalarNode) or k.tag!=TAG+'str' or k.value=='<<':
                    reject('non-string or merge key')
                if k.value in result: reject('duplicate key')
                result[k.value]=convert(v)
            return result
        if isinstance(n,SequenceNode) and n.tag==TAG+'seq':
            return [convert(v) for v in n.value]
        if not isinstance(n,ScalarNode): reject('unsupported node')
        if n.tag==TAG+'str': return n.value
        if n.tag==TAG+'int' and re.fullmatch(r'0|-?[1-9][0-9]{0,8}',n.value):
            return int(n.value)
        if n.tag==TAG+'bool' and n.value in ('true','false'):
            return n.value=='true'
        if n.tag==TAG+'null' and n.value=='null': return None
        reject('unsupported or ambiguous scalar')
    return convert(root)
def validate(d):
    if type(d) is not dict or set(d)!={'service','routes'}: reject('root')
    s,r=d['service'],d['routes']
    if type(s) is not dict or set(s)!={'name','port','enabled','replicas','deployment_id','note'}:
        reject('service keys')
    if type(s['name']) is not str or not re.fullmatch(r'[a-z][a-z0-9-]{0,31}',s['name']): reject('name')
    if type(s['port']) is not int or not 1<=s['port']<=65535: reject('port')
    if type(s['enabled']) is not bool: reject('enabled')
    if type(s['replicas']) is not int or not 1<=s['replicas']<=10: reject('replicas')
    if type(s['deployment_id']) is not str or not re.fullmatch(r'[0-9]{3}',s['deployment_id']): reject('id')
    if s['note'] is not None and (type(s['note']) is not str or not re.fullmatch(r'[ -~]{0,80}',s['note'])): reject('note')
    if type(r) is not list or not 1<=len(r)<=8: reject('routes length/type')
    if any(type(x) is not str or not re.fullmatch(r'/[a-z][a-z0-9-]{0,31}',x) for x in r): reject('route')
    if len(set(r))!=len(r): reject('duplicate route')
    return {'name':s['name'],'port':s['port'],'enabled':s['enabled'],'route_count':len(r)}
def unique(pairs):
    d={}
    for k,v in pairs:
        if k in d: reject('duplicate JSON name')
        d[k]=v
    return d
def json_read(path):
    with open(path,'rb') as f: raw=f.read(32769)
    if len(raw)>32768: reject('JSON output budget')
    return json.loads(raw.decode('utf-8'),object_pairs_hook=unique,
                      parse_constant=lambda _: reject('nonstandard JSON constant'))
def same(a,b):
    return json.dumps(a,sort_keys=True,allow_nan=False)==json.dumps(b,sort_keys=True,allow_nan=False)
try:
    mode,path,*args=sys.argv[1:]
    d=load(path); report=validate(d)
    if mode=='normalize' and not args: print(json.dumps(d,allow_nan=False))
    elif mode=='expected' and not args: print(json.dumps(report,allow_nan=False))
    elif mode=='check-model' and len(args)==1:
        if not same(json_read(args[0]),d): reject('model mismatch')
    elif mode=='check-summary' and len(args)==1:
        if not same(json_read(args[0]),report): reject('summary mismatch')
    else: reject('usage')
except (ValueError, OSError, yaml.YAMLError, RecursionError):
    print('configuration or output rejected',file=sys.stderr)
    sys.exit(2)
PYCODE
python3 scripts/check_yaml.py expected input/config.yaml
```

Expected stdout: `{"name": "inference-demo", "port": 8080, "enabled": false, "route_count": 2}`. Exact spacing is from this Python serializer. The helper prints only a generic rejection reason externally, intentionally avoiding raw malformed values. It does not establish full YAML 1.2 conformance or validate every legal YAML grammar; its use is restricted to the declared contract and trusted fixtures. SafeLoader has its own schema resolution (Section 6); we deliberately reject ambiguous types. A new parser may resolve additional plain strings differently: compare complete normalized model for the native track, not only the final report. No mutation or arbitrary construction occurs.

### 7.3 Execute independent model and query checks

<!-- test: reference-query -->
```bash
set -euo pipefail
set -o noclobber
python3 scripts/check_yaml.py normalize input/config.yaml > output/model.json
jq -c '{name:.service.name,port:.service.port,enabled:.service.enabled,route_count:(.routes|length)}' output/model.json > output/query.json
python3 scripts/check_yaml.py check-model input/config.yaml output/model.json
python3 scripts/check_yaml.py check-summary input/config.yaml output/query.json
cmp -s expected/summary.json output/query.json
jq -c '[.service.port|type], [.service.deployment_id|type]' output/model.json
cat output/query.json
```

Expected stdout:

```text
["number"]
["string"]
{"name":"inference-demo","port":8080,"enabled":false,"route_count":2}
```

`cmp` is appropriate only because the chosen golden serialization matches the reference command exactly. In the native tracks use typed semantic comparison because whitespace and order may vary. JSON distinguishes false from numeric zero; the checker compares serialized typed values, not Python loose equality. The reference file is private intermediate output, not the approved summary.

### 7.4 Stage, verify and publish without overwrite

The project script accepts `reference`, `farah`, or `kislyuk` as explicit engine choices. Native modes remain untested. First run strict preflight; then run the selected yq only on admitted original input. Validate its complete JSON representation against the independent model; then perform the same jq transformation on the verified model. This makes native yq an intake step, while the native direct projections in Section 5 teach its query language. Do not switch engines silently. Use a trusted single-writer directory, regular known source file, and a private local filesystem with hard-link support. A hard link from a fully checked staged file to an absent destination avoids overwrite; GNU `ln -T` treats the destination as a file. This is a bounded demonstration of publication, not a multi-file transaction, hostile-path defense, or crash-durability guarantee. Only the private stage is cleaned. File 37 owns deeper publication and recovery. No privileged operations.

<!-- test: publish-script -->
```bash
set -euo pipefail
cat > scripts/summarize.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail
umask 077
export LC_ALL=C
[ "$#" -eq 3 ] || exit 2
mode=$1; src=$2; dest=$3
# Caller uses authorized immutable regular inputs and private output/ paths.
[[ "$src" =~ ^input/[A-Za-z0-9][A-Za-z0-9._-]*\.yaml$ && -f "$src" && ! -L "$src" ]] || exit 2
[[ "$dest" =~ ^output/[A-Za-z0-9][A-Za-z0-9._-]*\.json$ ]] || exit 2
[[ ! -e "$dest" && ! -L "$dest" ]] || exit 2
stage=$(mktemp -d output/.yaml-stage.XXXXXX)
trap 'rm -f -- "$stage/model.json" "$stage/summary.json"; rmdir -- "$stage"' EXIT
python3 scripts/check_yaml.py normalize "$src" > "$stage/model.json"
case "$mode" in
 reference) ;;
 farah) yq eval -o=json '.' "$src" > "$stage/model.json" ;;
 kislyuk) yq '.' "$src" > "$stage/model.json" ;;
 *) exit 2 ;;
esac
python3 scripts/check_yaml.py check-model "$src" "$stage/model.json"
jq -c '{name:.service.name,port:.service.port,enabled:.service.enabled,route_count:(.routes|length)}' "$stage/model.json" > "$stage/summary.json"
python3 scripts/check_yaml.py check-summary "$src" "$stage/summary.json"
ln -T -- "$stage/summary.json" "$dest"
SH
bash scripts/summarize.sh reference input/config.yaml output/report.json
cmp -s expected/summary.json output/report.json
cat output/report.json
```

Expected stdout: `{"name":"inference-demo","port":8080,"enabled":false,"route_count":2}`. The script must be run only with fixed lab paths as demonstrated; the lexical path checks are not a general pathname sandbox. The original input and other outputs are not changed. Failure before link creation leaves the destination absent; existing destination is refused. A crash may leave private staging files; inspect and remove only owned known files after diagnosis. No promise of durable storage, atomic multi-file publication, race freedom outside the trusted single-writer assumption, or rollback after successful publication.

Native project admission (run only after identifying the correct implementation; choose exactly one command, using a fresh destination):

<!-- native: farah-intake -->
```bash
set -euo pipefail
bash scripts/summarize.sh farah input/config.yaml output/farah-report.json
cmp -s expected/summary.json output/farah-report.json
```

<!-- native: kislyuk-intake -->
```bash
set -euo pipefail
bash scripts/summarize.sh kislyuk input/config.yaml output/kislyuk-report.json
cmp -s expected/summary.json output/kislyuk-report.json
```

Expected status 0 for the matching supported version and fixture; no stdout. Compare the full model and report, record version and any differences. The native runs are pending, not substituted by reference jq success. If yq does not match the preflight data model, reject and investigate schema, tags, document framing or version. Never weaken the comparator merely to obtain success.

### 7.5 Negative fixtures and regression checks

Predict before running: each case below violates the local contract; none may create a report. The generation script uses only a synthetic base file and deterministic mutations. Preserve every fixture for investigation. A malformed document is not repaired by silently deleting lines.

<!-- test: negative-fixtures -->
```bash
set -euo pipefail
python3 - <<'PYCODE'
from pathlib import Path
p=Path('input'); base=(p/'config.yaml').read_text()
cases={
 'quoted-port':base.replace('port: 8080','port: "8080"'),
 'bool-port':base.replace('port: 8080','port: true'),
 'range-port':base.replace('port: 8080','port: 65536'),
 'zero-port':base.replace('port: 8080','port: 0'),
 'ambiguous-bool':base.replace('enabled: false','enabled: no'),
 'numeric-id':base.replace("'001'",'001'),
 'missing-key':base.replace('  note: null\n',''),
 'extra-key':base.replace('  note: null','  note: null\n  extra: 1'),
 'duplicate-key':base.replace('  port: 8080','  port: 8080\n  "port": 9090'),
 'duplicate-route':base.replace('/predict','/health'),
 'empty-routes':base.replace('routes:\n  - /health\n  - /predict','routes: []'),
 'multiple-docs':base+'---\n'+base,
 'anchor':base.replace('service:','service: &x',1),
 'explicit-tag':base.replace('port: 8080','port: !!int 8080'),
 'bad-syntax':'service: [\n',
 'empty':'',
 'large':base+'#'+'x'*16384,
 'deep':'x: '+'['*15+'0'+']'*15+'\n',
 'events':'x: ['+','.join(['0']*210)+']\n',
 'bad-utf8':b'\xff\n',
 'bom':b'\xef\xbb\xbf'+base.encode(),
}
for name,data in cases.items():
    (p/f'bad-{name}.yaml').write_bytes(data if isinstance(data,bytes) else data.encode())
print('negative fixtures:',len(cases))
PYCODE
sha256sum input/*.yaml > expected/input.sha256
n=0
for f in input/bad-*.yaml; do
  dest="output/reject-${f##*/}.json"
  if timeout 10 bash scripts/summarize.sh reference "$f" "$dest" > output/reject.stdout 2> output/reject.stderr; then
    printf 'unexpected acceptance\n' >&2; exit 1
  else
    rc=$?
    [ "$rc" -eq 2 ]
  fi
  [ ! -e "$dest" ] && [ ! -L "$dest" ] || exit 1
  n=$((n+1))
done
printf 'rejected without publication: %s\n' "$n"
sha256sum -c --status expected/input.sha256
```

Expected stdout:

```text
negative fixtures: 21
rejected without publication: 21
```

No parser diagnostics containing fixture values need be published. This verifies every named negative case produces status 2 and no destination; the checksum comparison verifies all fixtures are unchanged during the rejection loop. An actual pipeline failure outside this set can return a different status: treat any nonzero as failure, not specifically 2 universally.

<!-- test: fault-checks -->
```bash
set -euo pipefail
# Existing destination must remain unchanged.
if bash scripts/summarize.sh reference input/config.yaml output/report.json 2> output/collision.stderr; then exit 1; fi
cmp -s expected/summary.json output/report.json
# Type corruption: false is not 0.
printf '{"name":"inference-demo","port":8080,"enabled":0,"route_count":2}\n' > output/wrong.json
if python3 scripts/check_yaml.py check-summary input/config.yaml output/wrong.json 2> output/wrong.stderr; then exit 1; fi
# An apparently correct first document does not excuse a second.
cat expected/summary.json expected/summary.json > output/two.json
if python3 scripts/check_yaml.py check-summary input/config.yaml output/two.json 2> output/two.stderr; then exit 1; fi
# Duplicate JSON key in a purported native model must fail.
printf '{"service":{},"service":{},"routes":[]}\n' > output/duplicate.json
if python3 scripts/check_yaml.py check-model input/config.yaml output/duplicate.json 2> output/duplicate.stderr; then exit 1; fi
# Failure of producer cannot be hidden by a successful jq filter.
if (printf '%s\n' '{"x":1}'; exit 7) | jq -c . > output/partial.json; then exit 1; fi
[ "$(cat output/partial.json)" = '{"x":1}' ]
# Confirm no ordinary-exit stage remains.
leftover=$(find output -maxdepth 1 -type d -name '.yaml-stage.*' -print)
[ -z "$leftover" ]
sha256sum -c --status expected/input.sha256
printf 'six fault/boundary checks passed\n'
```

Expected stdout: `six fault/boundary checks passed`. The partial output file is deliberately retained as private diagnostic evidence, never published. `pipefail` does not roll it back. The directory check runs under `set -e`, so failed find is not mistaken for empty output. The already published report remains byte-identical. Cleanup of other private files is manual under authorized lab policy; no recursive deletion of unknown paths. Keep a sanitized test record first.

## 8. Troubleshooting, trade-offs and real-world applications

| Symptom | Diagnose | Safe remedy |
|---|---|---|
| `yq: command not found` | `command -v yq`, approved package inventory | Study reference examples; native gate pending; trusted installation only if authorized |
| Unknown `eval` / `-o=json` flag | implementation/version mismatch | Read exact local help; choose the correct track |
| `8080` prints but app rejects | numeric vs quoted string or unexpected schema | inspect tag/type; validate range and presence |
| `false` produces nonzero with `-e` | extraction confused with predicate | assert Boolean type/presence, not truthiness of configuration value |
| Unexpected route count | extra document, metadata (`-Y`), wrong array | validate shape and framing; use plain data mode for counts |
| Duplicate settings disappear | parser constructs a mapping before rejecting duplicates | preflight parsed nodes; refuse duplicates before conversion |
| Ambiguous `on`/`off` or leading zeros | schema-specific resolution | quote intended strings; canonicalize under a declared migration policy, not blind coercion |
| YAML parse error | indentation, quotes, malformed collection, encoding | create minimal synthetic reproducer, inspect bytes, fix a copy |
| Output loses comment/anchor/tag | serialization changed presentation or graph model | retain original; use appropriate node-aware editing if fidelity is required, verify separately |
| Excessive memory/time | large scalar, aliases, nesting, buffering or slurp | stop; size admission and resource isolation; do not use unknown files |
| Successful-looking partial output | later parser/producer failure | check all statuses; stage, independently validate, refuse publication |

Troubleshooting method: define contract → verify executable and version → check input bytes and document count → reproduce with smallest authorized fixture → inspect node types → isolate conversion and query → capture status/stderr → compare known expected values → correct one assumption → rerun positive and negative cases. Do not bypass validation by ignoring errors or force-writing a destination.

**Resource model:** If a YAML file has B bytes, a parser may construct a representation with more than B bytes due to node objects, strings, indexes and parser overhead. A wrapper may also serialize to JSON and invoke another process. `eval-all` or slurp may retain many documents; alias expansion can amplify values. The project helper intentionally loads one small document, rather than claiming constant memory. A pipeline transports bytes, but doesn't bound every stage's memory. Example estimate: 100 files × 16 KiB = 1,638,400 raw bytes = 1.5625 MiB (not a RAM measurement); simultaneous parse structures can exceed that. No performance benchmark was performed. Choose explicit limits, not unrestricted concurrency. For large YAML inventories, consider per-file admission and sequential processing with explicit failure/reconciliation; later modules own production scaling.

**Applications:** Software/backend engineering: review service parameters and feature flags. Data engineering: validate job configuration shape before extracting summary fields. DevOps/SRE: inspect deployment descriptors and compare approved settings without deploying. MLOps and AI infrastructure: verify typed model-serving resource parameters and sanitized routing configuration. Cloud and platform engineering: identify parser/version drift in config pipelines. These are local foundational applications, not instructions to apply live manifests or an assertion that the given synthetic schema matches Kubernetes or any cloud provider. Treat configuration text as data; do not `source` it or interpolate it into executable code. Use allowlists, least privilege and independent validation before configuration changes.

## 9. Independent practice and mastery assessment

Complete theory and guided checks first; then perform these without copying the mini-project filter. Use manuals for exact syntax. Record predictions before execution and compare to a separately derived oracle. If the selected native implementation is absent, complete conceptual work and reference tests; native mastery stays pending.

1. Draw a node tree for `service` and `routes`. Label each scalar type, explain why the identifier is quoted, and count sequence elements.
2. Create a fresh configuration in a new workspace: name `batch-demo`, port 9000, enabled true, replicas 1, deployment_id `'007'`, note null, routes `/health`, `/jobs`, `/ready`. Predict JSON summary by hand. Run the selected native track and independent verifier, compare results and source hash.
3. Repeat with a valid false flag and compare extraction vs assertion semantics. Explain why `-e` on a false value is not a schema test.
4. Create new negative cases: negative replicas, quoted integer, unexpected key, duplicate routes, alias, second document and leading-zero identifier without quotes. Predict which gate rejects each. Preserve prior output and prove no new report exists. Do not use malicious files.
5. Demonstrate a presentation-only change (comment, key order, indentation) on a copy. Verify the parsed values match. Explain why byte equality and semantic equality are different checks.
6. Explain the two implementation architectures, `type`/`tag` distinction, `-Y` metadata implications and why neither tool's command name establishes identity. Defend your choice of tool and missing-tool remediation plan.
7. Independently produce a sanitized view with an additional approved field (e.g. replicas) and build a separate golden result. Define a new local contract and verifier rather than altering the existing reviewed example. Include at least one wrong-type output rejection and no-overwrite test.

### Knowledge check (answer before reading answer cues)

| Question | Answer cue |
|---|---|
| Why is YAML not a shell script? | It serializes data; applications assign behavior. |
| What is the difference between `8080` and `'8080'`? | Integer vs string under the declared grammar. |
| Why can plain `yes` differ between parsers? | Implicit tag resolution and schema version. |
| What is a document vs a physical line? | A YAML document can contain many lines; markers separate documents. |
| Why reject duplicates before construction? | A permissive mapping constructor may overwrite earlier values. |
| Why can aliases affect memory? | They express shared/recursive graph structure; expansion may amplify. |
| Why is `-Y` not a drop-in option for counting? | The wrapper can inject metadata into JSON data. |
| What does `-e` prove? | Tool-specific exit behavior for result/predicate, not complete semantic validity. |
| Does matching byte length imply same content? | No; literal/folded values both have 11 bytes but differ. |
| Why compare native JSON model and final report? | Full model detects conversion drift, report comparison detects wrong transformation. |

### Mastery rubric (proposed local assessment)

| Category | Points | Required evidence |
|---|---:|---|
| Conceptual YAML representation and type reasoning | 20 | correct tree, styles, scalar types, document boundaries |
| Native tool identification and query competence | 25 | admitted version, selected track, selectors/types, update-to-stdout |
| Input correctness and independent verification | 25 | golden summary, rejection matrix, type and document checks |
| Safety, reliability and recovery | 20 | source checksum, no overwrite, failure status, private paths |
| Communication and independent reasoning | 10 | explain implementation and limitations without AI assistance |

Suggested pass threshold 80/100 with at least 70% in every category and all safety/correctness gates. A missing native run, wrong summary, silent data loss, unauthorized input or overwritten source is a veto regardless of score. This is not the final module assessment. A reviewer can use a new fixture and independently compute the expected results. Authoring checks are not learner mastery.

Evidence template (copy to private learning notes): date; implementation/path/version; OS/shell/locale; authorization and resource cap; fixture contract/hash; predicted values; exact command; stdout/stderr/status; oracle and comparisons; negative results; source preserved; remaining limits; remediation and retest. Do not include sensitive data. For Lab 06 reuse framing/type validation and record this YAML exercise separately; for later projects reuse configuration and manifest evidence without re-teaching YAML syntax. Carry this into module review and File 32; no need to modify the project tree.

## 10. Technical source register

Targeted internet research, retrieved 2026-12-05. Official sources are used for documented behavior; native execution remains pending. The source register is not a claim that every page or every implementation branch was exhaustively read or tested. Verify local documentation for the installed release.

| ID | Source | Use and verification boundary |
|---|---|---|
| S01 | [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/) | Representation, styles, core resolution, keys, graph/document model; retrieved search extracts |
| S02 | [YAML changes](https://yaml.org/spec/1.2.2/ext/changes/) | 1.1/1.2 schema differences; retrieved search extract |
| S03 | [Mike Farah yq upstream repository](https://github.com/mikefarah/yq) | v4 CLI, output formats, supported architecture; retrieved search extract |
| S04 | [Mike Farah evaluate](https://mikefarah.gitbook.io/yq/commands/evaluate) | Per-document execution, flags, syntax; opened |
| S05 | [Mike Farah tag operator](https://mikefarah.gitbook.io/yq/operators/tag) | Tag and type alias; opened |
| S06 | [Kislyuk yq official documentation](https://kislyuk.github.io/yq/) | Wrapper, output modes, metadata and status; opened, corroborated by upstream README [S11] |
| S07 | [Debian trixie yq(1)](https://manpages.debian.org/trixie/yq/yq.1.en.html) | Distribution wrapper identity and options; retrieved search extract |
| S08 | [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) | Safe constructors, styles, tags, graph behavior; retrieved search extracts; local tests |
| S09 | [PyYAML project description](https://pyyaml.org/wiki/PyYAML) | YAML 1.1 lineage; retrieved search extract; actual behavior checked locally |
| S10 | [jq 1.7 manual](https://jqlang.org/manual/v1.7/) | Filters, JSON type semantics; opened; installed jq tests |
| S11 | [Kislyuk upstream README](https://github.com/kislyuk/yq/blob/main/README.rst) | jq status forwarding, parse failure, style and metadata constraints; retrieved search extract |

Cross-checks: YAML specification and change notes against observed PyYAML resolution (not equivalence); Mike Farah repository against evaluate/tag references; Kislyuk docs against README and Debian manual; jq manual against actual jq reference execution. Direct tests distinguish documentation, illustrative output, observed output and hand calculations. No native yq output is represented as measured. No claim about latest package releases or deployment compatibility.

## 11. Authoring execution and correction record

Reference environment: Debian GNU/Linux 13 (trixie), Bash 5.2.37, jq 1.7, CPython 3.13.5, PyYAML 6.0.3. `yq` was not found on PATH. Both native tracks were withheld rather than emulated. The authoring harness extracted the actual labeled Bash blocks from this document, ran `bash -n` on each, then executed reference blocks in sequence as the unprivileged `nobody` account in a unique 0700 temporary directory, using a restricted PATH, LC_ALL=C, no Bash startup files, captured stdout/stderr and timeout. No installations, network access or host changes were performed by the execution suite. The harness compared stdout exactly against manually authored expected strings and required exit 0 and empty stderr for each reference block. Intended error diagnostics were redirected within the exercise. Each individual rejection case had a 10-second limit; the full regression loop had 45 seconds. Authoring results do not describe the learner's machine.

| Block | Syntax check | Actual execution |
|---|---|---|
| `fixtures` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `farah-select` | Pass | Pending — native yq missing |
| `farah-project` | Pass | Pending — native yq missing |
| `farah-update` | Pass | Pending — native yq missing |
| `kislyuk-select` | Pass | Pending — native yq missing |
| `kislyuk-project` | Pass | Pending — native yq missing |
| `kislyuk-update` | Pass | Pending — native yq missing |
| `style-and-types` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `graph-and-documents` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `helper` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `reference-query` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `publish-script` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `farah-intake` | Pass | Pending — native yq missing |
| `kislyuk-intake` | Pass | Pending — native yq missing |
| `negative-fixtures` | Pass | Reference pass, exit 0, exact stdout, empty stderr |
| `fault-checks` | Pass | Reference pass, exit 0, exact stdout, empty stderr |

**Final results:** 16/16 Bash syntax checks; 8/8 reference execution blocks; 8 native blocks not executed. 21/21 rejection cases returned status 2 with no new destination. 29/29 synthetic YAML fixture checksums matched after the rejection and fault loops; all eight initial fixtures also independently matched their hashes from setup. Six fault/boundary checks passed (existing destination, false-vs-zero mismatch, multiple JSON values, duplicate JSON keys, producer failure, no ordinary-exit staging residue). The two independent port boundary cases (1 and 65535 with true and quoted `007`) passed against literal expected JSON. Three independently predetermined project report values were verified (baseline and two boundary cases). The baseline query and published result matched the handwritten golden JSON exactly. All 11 prior Markdown lessons were SHA-256 checked against their pre-task snapshot; unchanged. No native command flags, native output types or native failure statuses are claimed as observed.

**Calculation review:** decoded literal/folded = 5+1+4+1=11 bytes; stripped/quoted = 5+1+4=10; two routes; port 8080 in 1–65535; 100×16×1024=1,638,400 bytes, divided by 1,048,576=1.5625 MiB. The size estimate is not a memory measurement.

**Correction and re-review:** The initial harness could not resolve `runuser` under the restricted PATH; the absolute administrative wrapper path was used to drop privileges, not to run examples as root. The first execution of the full rejection loop exceeded a 10-second block limit; the corrected harness uses per-case limits and a 45-second regression budget. Tightened accepted source/destination filename patterns, added no-clobber protection to the standalone reference query, and clarified that the helper rejects unsupported resolved types rather than implementing every YAML 1.2 resolution rule. Reran all reference blocks, syntax checks and positive boundaries successfully. No unresolved failure in the final bounded reference suite. Native execution, exhaustive standards and platform verification remain pending.


## 12. Mandatory review and finalization

The original prompt contains 76 roadmap-level criteria. Apply every criterion to the exact lesson scope: unrelated commands and future projects are explicitly out of scope, not independently verified in this lesson. The following register distinguishes relevant reviewed coverage, bounded tests, conditional gaps and upstream/downstream ownership. A reviewed candidate is not a frozen release. No overall pass is asserted if a mandatory gate remains incomplete.

| # | Original review criterion | Lesson-level status | Basis / boundary |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | §§1–12; native checks and exact historical reference pending |
| 2 | Curriculum alignment | Reviewed | §1; exact available tree alignment |
| 3 | Project tree coverage | Structural pass | §1; 59 files and 12 directories match; only File 31 authored |
| 4 | Topic completeness | Conditional | §§2–9; full native operation still pending |
| 5 | Technical accuracy | Conditional | §§2–7,10–11; reference tests passed; native behavior not measured |
| 6 | Source verification | Conditional | §10; targeted official references, not exhaustive independent verification |
| 7 | Learning sequence | Reviewed | §1 learning sequence |
| 8 | Beginner accessibility | Reviewed | §§1–4,9; beginner examples and supplied helper |
| 9 | Technical depth | Reviewed | §§2–8; bounded depth |
| 10 | Text and binary data accuracy | Reviewed | §2 byte/value distinction; binary inspection upstream |
| 11 | Character encoding accuracy | Bounded pass | §7 rejects invalid UTF-8 and BOM under local contract |
| 12 | Data-volume calculation accuracy | Bounded pass | §§2.2,8,11; verified calculations |
| 13 | Large-file inspection | Out of scope | File 03 owns detailed coverage; not re-taught or certified here |
| 14 | Grep accuracy | Out of scope | Files 04–05 owns detailed coverage; not re-taught or certified here |
| 15 | Regular expression accuracy | Bounded pass | §7 anchored full-match schema and filename predicates; full regex theory upstream |
| 16 | Shell quoting accuracy | Reviewed | §§4–7 quoting; actual Bash syntax checks |
| 17 | Ripgrep accuracy | Out of scope | File 07 owns detailed coverage; not re-taught or certified here |
| 18 | Field-extraction accuracy | Conditional | §5 native selectors pending; §7 reference queries passed |
| 19 | Dataset combination accuracy | Out of scope | File 09 owns detailed coverage; not re-taught or certified here |
| 20 | Sorting accuracy | Out of scope | File 10 and File 38 owns detailed coverage; not re-taught or certified here |
| 21 | Locale-dependent behavior | Conditional | §§2.3,4,11; C locale tested only, YAML schema not locale |
| 22 | Deduplication accuracy | Out of scope | File 11 owns detailed coverage; not re-taught or certified here |
| 23 | Character transformation | Out of scope | File 12 owns detailed coverage; not re-taught or certified here |
| 24 | Sed accuracy | Out of scope | Files 13–14 owns detailed coverage; not re-taught or certified here |
| 25 | Safe file editing | Reviewed | §§4–7 avoid in-place updates, stage private files |
| 26 | AWK processing accuracy | Out of scope | File 15 owns detailed coverage; not re-taught or certified here |
| 27 | AWK transformation accuracy | Out of scope | File 16 owns detailed coverage; not re-taught or certified here |
| 28 | Aggregation accuracy | Bounded pass | §7 two-route count, reference only; native pending |
| 29 | Bulk-processing accuracy | Out of scope | Files 18–19 owns detailed coverage; not re-taught or certified here |
| 30 | Filename-handling safety | Reviewed | §7 restricted fixed paths, not general arbitrary filename processing |
| 31 | Stream splitting and formatting | Out of scope | Files 20–21 owns detailed coverage; not re-taught or certified here |
| 32 | Binary inspection accuracy | Out of scope | File 22 owns detailed coverage; not re-taught or certified here |
| 33 | Encoding-conversion accuracy | Out of scope | File 23 owns detailed coverage; not re-taught or certified here |
| 34 | Base64 accuracy | Out of scope | File 24 owns detailed coverage; not re-taught or certified here |
| 35 | Line-ending normalization | Out of scope | File 25 owns detailed coverage; not re-taught or certified here |
| 36 | CSV and TSV accuracy | Out of scope | File 26 owns detailed coverage; not re-taught or certified here |
| 37 | Structured CSV parsing | Out of scope | File 27 owns detailed coverage; not re-taught or certified here |
| 38 | JSON format accuracy | Bounded pass | §§6–7 JSON model/output, duplicate/nonstandard rejection; earlier JSON lessons own full format |
| 39 | Jq processing accuracy | Bounded pass | §7 jq 1.7 transform and verification |
| 40 | JSONL processing accuracy | Out of scope | File 30 owns detailed coverage; not re-taught or certified here |
| 41 | YAML processing accuracy | Conditional | §§2–7; tested reference subset, native conformance pending |
| 42 | Yq implementation compatibility | Conditional | §§3,5,10; both native implementations unavailable |
| 43 | Compressed-stream processing | Out of scope | File 32 owns detailed coverage; not re-taught or certified here |
| 44 | Log-processing accuracy | Out of scope | File 33 owns detailed coverage; not re-taught or certified here |
| 45 | Data-validation accuracy | Bounded pass | §7; 21 negative cases and positive boundaries |
| 46 | Data-transformation correctness | Bounded pass | §7; independent golden summaries; native pending |
| 47 | Streaming and memory behavior | Reviewed | §8; bounded full document and no constant-memory claim |
| 48 | Pipeline failure handling | Bounded pass | §7.5; pipefail and partial output |
| 49 | Safe output publication | Bounded pass | §7; private local link publication and collision refusal |
| 50 | Idempotency and reproducibility | Reviewed | §§7,11; pinned versions, known fixtures; collision refusal not idempotent overwrite |
| 51 | Large-data processing | Out of scope | File 38 owns detailed coverage; not re-taught or certified here |
| 52 | Data provenance accuracy | Reviewed | §9 evidence template; full manifest owned by File 39 |
| 53 | Data-integrity verification | Bounded pass | §§7,11; checksums and independent value checks |
| 54 | ETL project accuracy | Out of scope | Projects/01 owns detailed coverage; not re-taught or certified here |
| 55 | ML dataset profiling | Out of scope | Projects/02 owns detailed coverage; not re-taught or certified here |
| 56 | AI inference log-analysis project | Out of scope | Projects/03 owns detailed coverage; not re-taught or certified here |
| 57 | Command and pipeline verification | Conditional | §11; 8/8 reference runs; 8 native blocks pending |
| 58 | Platform compatibility | Conditional | §§3–4,11; one runtime only |
| 59 | Troubleshooting methodology | Reviewed | §8 diagnostic workflow |
| 60 | Evidence integrity | Reviewed | §§5–7,10–11 distinguish expected and observed |
| 61 | Practical applicability | Reviewed | §§7–9 practical lesson and transfer |
| 62 | Practical safety and accessibility | Reviewed | §4 non-root small private fixtures; missing tool alternative |
| 63 | Data protection | Bounded pass | §7,11; source and previous files preserved |
| 64 | Security and privacy | Reviewed | §§2.4,4,7,8; safe subset, no real secrets |
| 65 | Redaction correctness | Reviewed | §7 allowlist not regex redaction; full redaction owned by earlier lesson |
| 66 | Resource and cost awareness | Reviewed | §§4,8 explicit budgets and no paid compute |
| 67 | Laboratory coverage | Reviewed | §9 Lab 06 handoff only; full lab authored separately |
| 68 | Practical project coverage | Conditional | §7 local mini-project reference passed; native pending; listed module projects authored separately |
| 69 | Supporting document coverage | Reviewed | §9 evidence template and module review handoff; supporting files authored separately |
| 70 | Prerequisite management | Reviewed | §1.1 prerequisites and downstream |
| 71 | Scope management | Reviewed | §1.2 scope; no deployment or orchestration |
| 72 | Learning outcomes | Reviewed | §1.2 measurable outcomes |
| 73 | Assessment coverage | Reviewed | §9 questions, independent tasks and veto gates |
| 74 | Industry relevance | Reviewed | §8 applications within local scope |
| 75 | Structural consistency | Structural pass | §1 exact path, hierarchy and filename |
| 76 | Objective fulfillment | Conditional | §12 freeze withheld; native live mastery and wider verification pending |


### Freeze disposition

- **Generated and internally reviewed:** yes, for this exact Markdown lesson. Available reference examples were tested as recorded in Section 11.
- **Unconditional freeze:** withheld. Both yq implementations are unavailable in the reference environment; their native command blocks and native project paths need live version-matched verification. Reference PyYAML/jq tests are not a substitute for native tests. Exhaustive YAML conformance, all dialect/version combinations, platform-specific behavior and full source-level upstream lesson verification remain uncompleted. The exact historical upstream revision named by the attached prompt is unavailable; the dated tree and supplied roadmap/prompt agree on this module.
- **Remediation:** in an approved non-root Linux VM, identify the selected yq implementation, run its four native blocks and repeat the positive/negative native path tests (including type resolution, document count, style, aliases, duplicate handling and model comparison), record version/output/status and reconcile docs. For the other implementation, use an independently admitted environment or retain an explicit pending compatibility gate. Re-review before freezing. Do not mutate previously generated lessons without authorization. Learner mastery remains pending until demonstrated.
- **Decisions made for this lesson:** two alternative tracks, restricted portable input contract, supplied reference helper, 16 KiB/200 event/12-depth limits, synthetic configuration, no-overwrite hard-link publication, local rubric and time estimate. These are scoped instructional choices, not new module tree entries or production guarantees.

## Next scheduled file — subject to outstanding freeze requirements

**Start — Next Scheduled File (32/59)**  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC09-Compressed-Streams-and-Log-Processing/`  
**File:** `32-compressed-streams-zcat-zgrep-and-zstdcat.md`

Do not start the next lesson automatically; continue only on learner instruction.
