# Lab 04 — Safe batch processing with spaces in filenames

**File:** `04-safe-batch-processing-with-spaces-in-filenames.md`  
**Module:** `03-Linux-Text-and-Data-Processing/` → `Labs/`  
**Discipline / stage:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/`  
**Scheduled file:** 43/59 (fourth of eight numbered laboratories).  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Level:** Beginner reinforcement → independent, reliability-aware Linux practice.

## 1. Purpose, alignment and prerequisites

This laboratory applies SC06 lessons 18–21 and upstream filesystem `find` knowledge, not a new complete course on shell scripting or filesystem internals. The required task is read-only per-file byte counting with exact filename preservation. Build and independently verify a NUL-delimited inventory, compare per-file and batched invocations, prove every expected pathname has one result, test an empty selection, reject failures and preserve original bytes. A symbolic link to a synthetic file or directory outside the authorized input root must not be followed.

Source alignment: the attached `03-Linux-Text-and-Data-Processing(2).md`, `Pasted text(20261204-222516).txt` and available `Computer_Fundamentals(20261204-222049).md` have identical normalized module trees (59 Markdown files, 12 child directories). The exact `Computer_Fundamentals(2).md` revision named in the prompt is unavailable. Earlier lesson bodies 01–19 are not present; prerequisites are derived from roadmap topic specifications rather than claimed full lesson inspection. The roadmap's original `a space.txt` and `line` + LF + `break.txt` fixtures retain their one-byte payloads. Additional filenames, byte-count oracle, strict test protocol, Python verification helper and rubric are lab-design decisions.

| Required prior knowledge | Admission question |
|---|---|
| Module 01 shell and command line | Explain the difference between one quoted argument and several unquoted arguments. |
| Module 02 filesystem and administration | Distinguish regular file, directory, symlink, relative path and permissions. |
| Lesson 18 | What changes when `xargs -0 -r` replaces default xargs? |
| Lesson 19 | What does `find -P ... -type f -print0` select? What do `{} \;` and `{} +` mean? |
| Lessons 20–21 | Why is readable output not necessarily lossless machine-readable output? |
| Lessons 34–39 | Explain validation gates, pipeline status capture, staging, resource bounds and checksums. |

If you cannot answer these questions, revisit the relevant lessons first. No Python programming prerequisite: the supplied reference checker is a black-box learning aid with explained input/output behavior, not the implementation being assessed. Bash, GNU Findutils and Coreutils are required for native mastery. Estimated duration (planning estimate): 15 min admission, 60 guided, 25 fault tests, 35 independent, 15 review = 150 minutes. No paid compute, network or installation required.

**Learning outcomes:** predict shell argument boundaries; construct lossless inventories; use safe paths and `--` where applicable; batch read-only work without changing the result set; validate empty selection and symlink policy; distinguish child status from traversal status; independently reconcile exact paths, counts and content hashes; explain scope and concurrency limits; reproduce the exercise on a new corpus without copying the guided solution.

## 2. Mental model and data contract

A Linux pathname component can contain spaces, tabs, quotes, backslashes, wildcard characters, leading dashes and newline bytes. NUL cannot occur in a pathname; slash separates components. Not every filesystem or operating system supports the same names. The filename is metadata, not file content. Counting bytes in a file does not count bytes in its name. A zero-byte file is still one valid file.

```text
trusted input tree (regular pathname entries only)
          |
    find -P -type f -print0
          |
    NUL-delimited paths -- sort -z -- compare to hand-authored path inventory
          |
          +--> xargs -0 -r -n 1 / -n 2 --> quoted worker argv
          +--> find -exec worker {} ; / {} + --> quoted worker argv
          |
    [path NUL decimal-byte-count NUL] repeated
          |
    independent verifier: exact path set, multiplicity, size values
          |
    original hash recheck --> verified new output (no overwrite)
```

| Representation | Intended use | Risk / requirement |
|---|---|---|
| LF-delimited names | Human-oriented output only for restricted names | An embedded LF is indistinguishable from record framing. |
| NUL-delimited paths | Machine inventory | Each item ends with one NUL; no quoting convention is needed. |
| Shell argument vector | Passing each path as one argument | Preserve `"$@"` and `"$p"`; never reparse as shell code. |
| NUL-delimited path/count pairs | Machine report | Two consecutive items per record; validate framing and unique paths. |
| Escaped display (`printf '%q'`) | Human inspection in Bash | Presentation only. Do not evaluate or feed it back into a shell. |

Conceptual incorrect examples (DO NOT execute): splitting `$(find ...)` in a `for` loop, parsing `ls`, or piping newline-delimited names to default `xargs`. The first loses original argument boundaries and can expand wildcard patterns; the second is not a reliable filename protocol; the third uses whitespace and quote/backslash syntax. Quoting a whole command substitution yields a single aggregate string, not one argument per filename. NUL streams cannot be held in ordinary Bash variables; redirect to a file or consume as a stream. Use `read -r -d ''` for individual NUL-terminated items if needed; do not substitute the entire stream. [S1–S4]

### 2.1 Commands and execution mechanisms

| Command / option | Role | Trade-off |
|---|---|---|
| `find -P input/names -type f -print0` | Recursive traversal without following symlinks, regular files only; exact path bytes plus NUL | Filesystem traversal order is not guaranteed; errors must be checked. |
| `sort -z` | Sort NUL-delimited items, `LC_ALL=C` fixes byte order | Do not sort a mixed path/count pair stream as individual items. |
| `xargs -0 -r -n 1` | NUL input, skip empty input, at most one path per call | Many worker launches. |
| `xargs -0 -r -n 2 -P 1` | At most two paths per call, serial | Fewer launches; system argument-size constraints may further split batches. |
| `find ... -exec bash worker {} \;` | One worker call per selected path, no textual delimiter | A nonzero child status makes the predicate false; not necessarily a nonzero final find exit. |
| `find ... -exec bash worker {} +` | Batch paths as separate argv elements | Any failed child yields nonzero find status; no fixed batch size. |
| `wc -c < "$p"` | Read count of bytes from the selected file via stdin | No ambiguous filename in stdout; must check the read/redirection status. |
| `sha256sum -z --` | Hash each supplied file, NUL-delimited output | Compare like-for-like binary ledgers; not a `sha256sum -c` input format. |

`xargs` builds argv and invokes the named program; it does not interpret path arguments as shell source. The worker is fixed code; `for p in "$@"` iterates arguments exactly. Prefix paths with the trusted root (`input/names/...`) so a basename beginning with `-` cannot become a command option; use `--` for supported utilities receiving filenames. Quoting is still essential even with NUL transport because subsequent shell expansions can otherwise split or glob. Never embed filenames in `sh -c` code or use `eval`.

The operating system limits the combined argument and environment space for process execution. Batching handles that limit without building one giant command substitution. `-n 2` is a maximum, not a promise of two files per invocation. In the small fixture with short names and ordinary environment, ten files yield five invocations with `-n 2`; `-n 1` yields ten. The worker still calls `wc` once per path; this is a launch-count experiment, not a measured throughput benchmark. Avoid parallel execution here: multiple writers can interleave multi-part reports and change ordering. Parallel processing needs isolated per-job results and independent merging; not in scope. [S2–S5]

### 2.2 Scope, equality and byte-count oracle

The trusted single-owner tree is stable for the duration of the lab. `-P` prevents ordinary symlink traversal during discovery, not all possible pathname races between discovery and open. A symlink can be swapped after validation, a directory can be renamed, a hard link can share an inode, a mount can introduce another filesystem. We assume no adversarial or concurrent mutation, no special files or mounts inside the root, and no untrusted manifests. In general, safe concurrent traversal requires additional isolation and descriptor-relative, policy-aware opens; NUL delimiters alone do not supply authorization. This lab counts distinct path entries, not unique inode identities.

| Path below `input/names/` (display notation) | Exact payload | Bytes |
|---|---|---:|
| `a space.txt` | x | 1 |
| `line\nbreak.txt` | y | 1 |
| `-dash.txt` | ab | 2 |
| `quote's.txt` | abc | 3 |
| `double"quote.txt` | abcd | 4 |
| `glob*[?].txt` | abcde | 5 |
| `back\slash.txt` | abcdef | 6 |
| `tab\tname.txt` | empty | 0 |
| `nested/normal.txt` | abcdefg | 7 |
| `.hidden.txt` | abcdefgh | 8 |
| `outside-link`, `outside-dir` | symbolic links outside this selection root | excluded |

Expected file count = 10, total = 1+1+2+3+4+5+6+0+7+8 = 37 bytes. Outside sentinel is 8 bytes and excluded. LF/tab/backslash notation above describes names, not literal characters `\n` or `\t` except the actual backslash in `back\slash.txt`. The checksum ledger also includes the outside sentinel as a separately authorized synthetic control. Each legitimate result must match its own expected size, not just the total (two wrong values can cancel). Duplicate plus missing path could preserve count; compare multiplicities as well.

## 3. Environment and safety admission

Use authorized ordinary-user Linux or WSL2 guest-native filesystem in a private parent, or private unprivileged container; no sudo, personal files, real secrets, broad scans, recursive modification or installation. Never execute as root. Do not run these commands in a shared attacker-writable tree. The exercise has 10 selected files, each at most 8 bytes; the worker rejects files over 4096 bytes *after* counting, so this is not a hard read limit for arbitrary files. Only known fixtures are admitted. Keep scratch below 1 MiB for this bounded lab; check available space, inode availability and permissions first (`df -h .`, `df -i .` in the authorized parent). `timeout` wraps bounded discovery/counting demonstrations; not a full resource-isolation mechanism. Stop if a required command or GNU option is missing. Do not try a newline-based fallback. Record actual versions. No parallel or concurrent writers. All guided B01–B10 blocks use the same dedicated Bash session in order. Stop on unexpected output/status. Setup creates a fresh private lab; no automatic recursive cleanup is performed. All paths below are relative to that new lab root. Keep the lab for evidence; use approved manual cleanup of only the owned sandbox afterwards.

### B01 — Admit tools, create workspace

```bash
set -euo pipefail
export LC_ALL=C
umask 077
[[ $(id -u) != 0 ]]
for tool in bash find xargs sort cmp wc sha256sum mktemp ln python3 timeout readlink; do
    command -v "$tool" >/dev/null
done
LAB=$(mktemp -d "$PWD/nul-batch-lab.XXXXXXXX")
cd -- "$LAB"
mkdir -p input/names/nested input/empty outside expected work output
printf 'admission=pass\n'
```

Expected stdout:

```text
admission=pass
```

Record `find --version`, `xargs --version`, `sort --version`, `wc --version`, `bash --version`, `python3 --version`, OS and filesystem type. Confirm `pwd -P` points to the new lab. Do not collect full environment/history. GNU `-r` and `-z` are assumed; newer POSIX standardizes some NUL-safe interfaces but older platforms and utilities vary. Verify installed tools, especially BSD/macOS or WSL host-mounted paths. If unavailable, manually trace the oracle and mark execution pending.

### B02 — Construct exact synthetic corpus and independent oracle

```bash
printf %s x > 'input/names/a space.txt'
printf %s y > $'input/names/line\nbreak.txt'
printf %s ab > 'input/names/-dash.txt'
printf %s abc > "input/names/quote's.txt"
printf %s abcd > 'input/names/double"quote.txt'
printf %s abcde > 'input/names/glob*[?].txt'
printf %s abcdef > 'input/names/back\slash.txt'
: > $'input/names/tab\tname.txt'
printf %s abcdefg > 'input/names/nested/normal.txt'
printf %s abcdefgh > 'input/names/.hidden.txt'
printf %s 'OUTSIDE!' > outside/sentinel.txt
ln -s ../../outside/sentinel.txt input/names/outside-link
ln -s ../../outside input/names/outside-dir
# Hand-authored path/size oracle, not derived from find or wc.
printf '%s\0%s\0' \
    'input/names/a space.txt' 1 \
    $'input/names/line\nbreak.txt' 1 \
    'input/names/-dash.txt' 2 \
    "input/names/quote's.txt" 3 \
    'input/names/double"quote.txt' 4 \
    'input/names/glob*[?].txt' 5 \
    'input/names/back\slash.txt' 6 \
    $'input/names/tab\tname.txt' 0 \
    'input/names/nested/normal.txt' 7 \
    'input/names/.hidden.txt' 8 > expected/pairs0
printf '%s\0' \
    'input/names/a space.txt' $'input/names/line\nbreak.txt' \
    'input/names/-dash.txt' "input/names/quote's.txt" \
    'input/names/double"quote.txt' 'input/names/glob*[?].txt' \
    'input/names/back\slash.txt' $'input/names/tab\tname.txt' \
    'input/names/nested/normal.txt' 'input/names/.hidden.txt' \
    | sort -z > expected/paths0
# Hash selected originals in fixed order plus a separately authorized control.
{ xargs -0 -r sha256sum -z -- < expected/paths0
  sha256sum -z -- outside/sentinel.txt
} > expected/before.sha0
printf 'fixture=10 files, 37 bytes; outside control excluded\n'
```

Expected stdout:

```text
fixture=10 files, 37 bytes; outside control excluded
```

`printf %s` avoids adding a newline to file content. Bash ANSI-C quoting (`$'...'`) creates a real newline/tab in a single filename. Both links point to synthetic controls within the lab but outside `input/names`. The oracle is explicit, not a second traversal with the same potential discovery bug. Original hash ledger is for integrity, not independent size correctness. NUL output avoids ambiguous newline names; compare with `cmp`, not `sha256sum -c` on this zero-terminated form.

### B03 — Discover, reconcile and inspect names safely

```bash
timeout 10s find -P input/names -type f -print0 | sort -z > work/paths0
cmp expected/paths0 work/paths0
# Use a display-only escaped view; no eval, no re-parsing.
while IFS= read -r -d '' p; do
    printf '%q\n' "$p"
done < work/paths0 > work/paths.display
# NUL count equals the number of path records, not newline count.
python3 - <<'PY'
from pathlib import Path
raw = Path('work/paths0').read_bytes()
assert raw.endswith(b'\0')
paths = raw[:-1].split(b'\0')
assert len(paths) == len(set(paths)) == 10 and all(paths)
assert b'input/names/outside-link' not in paths
assert not any(p.startswith(b'input/names/outside-dir/') for p in paths)
assert sum(b'\n' in p for p in paths) == 1
print('inventory=10 unique paths; symlink targets excluded')
PY
```

Expected stdout:

```text
inventory=10 unique paths; symlink targets excluded
```

Examine `work/paths.display` (e.g. `cat work/paths.display`): Bash escapes the spaces and special characters. Its ten human-readable lines are not the source inventory. The raw inventory includes LF as part of a filename and NUL as delimiter. `wc -l` would count embedded LF bytes, not path records. Do not use `sort -u` for the inventory: that would hide duplicates before checking multiplicity. `-P` comes before the start path. `-type f` excludes directories and symlink entries; hidden files are not automatically excluded by `find`. [S1, S3, S5]

### B04 — Build read-only worker and independent reference checker

```bash
cat > work/count-worker <<'SH'
#!/bin/bash
set -u
export LC_ALL=C
# One marker per invocation, never raw filenames in diagnostics.
printf 'call\n' >&2 || exit 70
(( $# > 0 )) || exit 64
for p in "$@"; do
    # The caller supplies only paths from a verified, trusted inventory.
    # These checks do not make arbitrary user-provided paths safe.
    case "$p" in input/names/*|input/independent/*) ;; *) exit 65;; esac
    [[ -f "$p" && ! -L "$p" ]] || exit 65
    n=$(wc -c < "$p") || exit 66
    [[ "$n" =~ ^[0-9]+$ ]] || exit 67
    (( n <= 4096 )) || exit 68
    printf '%s\0%s\0' "$p" "$n" || exit 69
done
SH
cat > work/verify.py <<'PY'
import re
import sys
from pathlib import Path

def parse(path):
    raw = Path(path).read_bytes()
    if not raw:
        return {}
    if len(raw) > 65536 or not raw.endswith(b'\0'):
        raise ValueError('bad report size/framing')
    parts = raw[:-1].split(b'\0')
    if len(parts) % 2:
        raise ValueError('unpaired field')
    result = {}
    for name, size in zip(parts[::2], parts[1::2]):
        if not name or name in result:
            raise ValueError('empty or duplicate path')
        if not re.fullmatch(rb'0|[1-9][0-9]{0,3}', size):
            raise ValueError('bad decimal size')
        value = int(size)
        if value > 4096:
            raise ValueError('size out of contract')
        result[name] = value
    return result

try:
    expected, observed = map(parse, sys.argv[1:])
    if expected != observed:
        raise ValueError('path membership or per-path byte count mismatch')
except (OSError, ValueError) as exc:
    print(f'verification rejected: {exc}', file=sys.stderr)
    sys.exit(2)
print(f'verified files={len(observed)} bytes={sum(observed.values())}')
PY
bash -n work/count-worker
printf 'worker-and-verifier=ready\n'
```

Expected stdout:

```text
worker-and-verifier=ready
```

Worker stdout is a machine stream; stderr is an invocation marker or error. The fixed program uses `"$@"`, so Bash does not split a newline, tab or space into separate arguments. `-f` follows symlinks in its test, therefore `! -L` explicitly rejects a symlink final component. A lexical prefix is not a secure path-containment mechanism; we depend on the verified inventory and stable private tree. The helper does not take untrusted commands or files. The reference checker uses raw bytes, verifies pair framing, canonical decimal counts, no duplicates and exact mapping equality. Its oracle is independently authored, not calculated from the candidate. It loads only these small reports; the length check is after read, not a hard memory bound for hostile inputs. It ignores ordering intentionally, because `find` traversal order can differ. For huge datasets, use a streaming/externally sorted pair-aware verification format and explicit resource limits. The helper is not a generic production security tool.

### B05 — Compare four processing modes

```bash
timeout 10s xargs -0 -r -n 1 -P 1 bash work/count-worker \
    < work/paths0 > work/x1.pairs0 2> work/x1.calls
timeout 10s xargs -0 -r -n 2 -P 1 bash work/count-worker \
    < work/paths0 > work/x2.pairs0 2> work/x2.calls
timeout 10s find -P input/names -type f -exec bash work/count-worker {} \; \
    > work/f1.pairs0 2> work/f1.calls
timeout 10s find -P input/names -type f -exec bash work/count-worker {} + \
    > work/fplus.pairs0 2> work/fplus.calls
for name in x1 x2 f1 fplus; do
    python3 work/verify.py expected/pairs0 "work/$name.pairs0"
done
cmp work/x1.pairs0 work/x2.pairs0
[[ $(wc -l < work/x1.calls) == 10 ]]
[[ $(wc -l < work/x2.calls) == 5 ]]
[[ $(wc -l < work/f1.calls) == 10 ]]
# The + form is allowed to split depending on platform/argument limits.
plus_calls=$(wc -l < work/fplus.calls)
(( plus_calls >= 1 && plus_calls <= 10 ))
printf 'xargs calls: one=10 two=5; find-per-file=10; find-batch=verified\n'
```

Expected stdout (ordinary lab argument budget):

```text
verified files=10 bytes=37
verified files=10 bytes=37
verified files=10 bytes=37
verified files=10 bytes=37
xargs calls: one=10 two=5; find-per-file=10; find-batch=verified
```

If the second xargs count is not five but exact results match, examine `xargs --show-limits` in a private test environment; environment length and argument limits may reduce the batch size. Record the difference rather than claiming a bug. The fixed test expects the ordinary small-fixture environment. Per-file and batched xargs outputs are byte-identical here because both receive the same sorted input and run serially. Compare find reports by mapping, not raw order. A successful `find -exec ... \;` is not sufficient evidence of worker success; exact output validation catches omissions, and explicit failure handling is explored in B07.

### B06 — Prove empty selection causes no worker call

```bash
timeout 10s find -P input/empty -type f -print0 > work/empty.paths0
[[ ! -s work/empty.paths0 ]]
timeout 10s xargs -0 -r bash work/count-worker \
    < work/empty.paths0 > work/empty.x0 2> work/empty.x.calls
timeout 10s find -P input/empty -type f -exec bash work/count-worker {} \; \
    > work/empty.f1 2> work/empty.f1.calls
timeout 10s find -P input/empty -type f -exec bash work/count-worker {} + \
    > work/empty.fplus 2> work/empty.fplus.calls
for item in x0 x.calls f1 f1.calls fplus fplus.calls; do
    [[ ! -s "work/empty.$item" ]]
done
python3 work/verify.py work/empty.paths0 work/empty.x0
# Harmless negative control: omit -r. Worker refuses zero arguments.
if timeout 10s xargs -0 bash work/count-worker < work/empty.paths0 \
    > work/empty.bad 2> work/empty.bad.calls; then
    exit 1
else
    rc=$?
fi
[[ $rc == 123 && ! -s work/empty.bad && $(wc -l < work/empty.bad.calls) == 1 ]]
printf 'empty: three safe modes made zero calls; without -r status=123 calls=1\n'
```

Expected stdout:

```text
verified files=0 bytes=0
empty: three safe modes made zero calls; without -r status=123 calls=1
```

An empty *selection* is a successful report of zero paths; a selected zero-byte file is one path with count 0. An empty stream means no arguments; a stream containing a single NUL instead represents an empty argument, not zero arguments. Do not let untrusted inventories invoke a worker. GNU `xargs -r` is essential here; no-argument invocation is deliberately harmless. [S2, S4]

### B07 — Inject failures without modifying inputs

```bash
# Missing traversal root: downstream xargs sees no input and succeeds.
if find -P input/absent -type f -print0 2> work/find.err | \
    xargs -0 -r bash work/count-worker > work/bad-discovery.pairs0 2> work/discovery.calls; then
    stages=("${PIPESTATUS[@]}")
else
    stages=("${PIPESTATUS[@]}")
fi
[[ ${stages[*]} == '1 0' && ! -s work/bad-discovery.pairs0 ]]
printf 'missing traversal stages=%s\n' "${stages[*]}"
# A valid path is processed before a deliberately absent path.
printf '%s\0' 'input/names/a space.txt' 'input/names/absent.txt' > work/bad-list0
if xargs -0 -r -n 1 bash work/count-worker < work/bad-list0 \
    > work/partial.pairs0 2> work/partial.calls; then exit 1; else rc=$?; fi
[[ $rc == 123 && -s work/partial.pairs0 ]]
if python3 work/verify.py expected/pairs0 work/partial.pairs0 2> work/partial.err; then exit 1; fi
printf 'missing worker input: xargs=123; partial output rejected\n'
# Direct negative symlink control: worker must refuse it.
if bash work/count-worker input/names/outside-link > work/link.bad 2> work/link.err; then exit 1; else rc=$?; fi
[[ $rc == 65 && ! -s work/link.bad ]]
# A fixed false command isolates find's child-status semantics.
find -P 'input/names/a space.txt' -type f -exec false {} \;
if find -P 'input/names/a space.txt' -type f -exec false {} +; then exit 1; else rc=$?; fi
[[ $rc != 0 ]]
printf 'symlink rejected; find semicolon status=0; find plus status=nonzero\n'
```

Expected stdout:

```text
missing traversal stages=1 0
missing worker input: xargs=123; partial output rejected
symlink rejected; find semicolon status=0; find plus status=nonzero
```

`PIPESTATUS` must be captured immediately (both branches), before another simple command overwrites it. The missing root test gives producer failure despite a successful consumer. In the second case, the nonzero worker exit is translated into xargs status 123; the output can still contain a valid first record. GNU xargs documents status 124 for child 255, 125 for signal termination, 126 for not executable, 127 for missing command, and other failures; this lab directly tests 123 only. The semicolon predicate returning false is not a traversal failure, whereas the `+` form records a failed child in the final find status. Do not use the semicolon form alone as a publication gate. These tests are bounded, non-destructive, fixed paths; no unsafe whitespace-splitting experiment is executed. [S2, S4, S6]

### B08 — Validate report correctness independently of status

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('work/x2.pairs0').read_bytes()[:-1].split(b'\0')
# Five deliberate candidate defects; all writes stay in work/.
variants = {
    'duplicate': p + p[:2],
    'missing': p[2:],
    'wrong-size': [p[0], b'9'] + p[2:],
    'unexpected': [b'input/names/not-in-oracle', p[1]] + p[2:],
    'unpaired': p[:-1],
}
for name, fields in variants.items():
    Path(f'work/reject-{name}.pairs0').write_bytes(b'\0'.join(fields) + b'\0')
Path('work/reject-truncated.pairs0').write_bytes(b'\0'.join(p))
PY
for defect in duplicate missing wrong-size unexpected unpaired truncated; do
    if python3 work/verify.py expected/pairs0 "work/reject-$defect.pairs0" \
        > work/reject.stdout 2> work/reject.stderr; then exit 1; else rc=$?; fi
    [[ $rc == 2 && ! -s work/reject.stdout ]]
done
printf 'six incorrect report variants rejected\n'
```

Expected stdout:

```text
six incorrect report variants rejected
```

Wrong-size and unexpected-path variants preserve the number of pairs but fail the per-path contract. A duplicate report is not corrected by sorting/uniquing; it must fail. The oracle compares actual bytes of the pathname and independent byte totals. A complete pair with no terminal NUL is invalid under this contract even if a permissive consumer would accept it. A checker can itself contain bugs; use independent test mutations and a changed corpus, not only positive examples.

### B09 — Recheck inputs and publish one verified candidate

```bash
timeout 10s find -P input/names -type f -print0 | sort -z > work/after.paths0
cmp expected/paths0 work/after.paths0
{ xargs -0 -r sha256sum -z -- < work/after.paths0
  sha256sum -z -- outside/sentinel.txt
} > work/after.sha0
cmp expected/before.sha0 work/after.sha0
[[ $(readlink input/names/outside-link) == '../../outside/sentinel.txt' ]]
[[ $(readlink input/names/outside-dir) == '../../outside' ]]
python3 work/verify.py expected/pairs0 work/x2.pairs0
# Private same-filesystem new-name publication: no overwrite, no copy fallback.
ln -T -- work/x2.pairs0 output/report.pairs0
cmp work/x1.pairs0 output/report.pairs0
# Deliberately request collision with an incorrect report. Must fail.
if ln -T -- work/reject-wrong-size.pairs0 output/report.pairs0 2> work/collision.err; then exit 1; fi
cmp work/x1.pairs0 output/report.pairs0
printf 'input integrity=11 hashes and 2 symlink targets; collision=preserved\n'
```

Expected stdout:

```text
verified files=10 bytes=37
input integrity=11 hashes and 2 symlink targets; collision=preserved
```

The byte ledger has ten selected input entries and one sentinel entry, not eleven selected inputs. Hard linking a staged file to a new name is a no-overwrite publication mechanism on a filesystem supporting hard links. The two names refer to the same inode: after publication, never modify the candidate or output in place. This lab deliberately does not replace an existing result. No claim of crash durability, multi-file atomicity or concurrent-writer safety. Reuse File 37 for replacement/durability distinctions. If hard links are unsupported, stop rather than quietly copying into a public target. Before publishing another run, use a fresh output name or a fresh lab; do not remove a prior report to force success.

### B10 — Produce a human-readable evidence summary

```bash
python3 - <<'PY'
from pathlib import Path
import json
raw = Path('output/report.pairs0').read_bytes()
parts = raw[:-1].split(b'\0')
for path, count in zip(parts[::2], parts[1::2]):
    # Fixture names are ASCII including control bytes; JSON escapes them.
    print(json.dumps({'path': path.decode('ascii'), 'bytes': int(count)}, sort_keys=True))
PY
```

Expected stdout:

```text
{"bytes": 2, "path": "input/names/-dash.txt"}
{"bytes": 8, "path": "input/names/.hidden.txt"}
{"bytes": 1, "path": "input/names/a space.txt"}
{"bytes": 6, "path": "input/names/back\\slash.txt"}
{"bytes": 4, "path": "input/names/double\"quote.txt"}
{"bytes": 5, "path": "input/names/glob*[?].txt"}
{"bytes": 1, "path": "input/names/line\nbreak.txt"}
{"bytes": 7, "path": "input/names/nested/normal.txt"}
{"bytes": 3, "path": "input/names/quote's.txt"}
{"bytes": 0, "path": "input/names/tab\tname.txt"}
```

The escaped JSON lines are a display view of the already verified ASCII fixture. They are not the NUL inventory, nor a general arbitrary-byte pathname JSON encoder. For non-UTF-8 names, use an explicitly lossless encoding of path bytes (e.g. hex) or retain NUL-delimited bytes. Never publish raw control characters from arbitrary filenames to a terminal or log. JSONL processing is owned by later Lab 06; this supplied view is not a JSON parsing lesson.

## 4. Troubleshooting and recovery

| Symptom | Likely cause / discriminating check | Corrective action |
|---|---|---|
| Missing path or split names | LF framing, default xargs, unquoted expansion | Restore `-print0`, `-0`, quoted argv; compare exact NUL inventory. |
| Unexpected path opened | Symlink followed, wrong root, accidental shell glob | Stop; inspect trusted path root and traversal flags; rebuild expected scope. |
| Filename begins with dash | Option interpretation | Use prefixed path and `--` for supported programs, not a raw basename. |
| Correct totals, wrong files | Duplicate/omission or swapped counts | Require exact unique path-to-size mapping. |
| Zero-byte file skipped | Confusing empty file with empty selection | Validate presence and count separately. |
| Empty selection creates side effect | xargs invoked with zero args | GNU `-r` and defensive worker argument check. |
| find returns zero but report incomplete | Semicolon action false, worker failed | Inspect worker diagnostics, use `+` for failure propagation and verify all paths. |
| xargs returns 123 | At least one worker failed | Inspect bounded diagnostics, reject partial candidate, correct cause, rerun fresh. |
| `pipefail` reports upstream error | Discovery/read failure | Capture stage vector immediately; do not publish. |
| Batch output order differs | Traversal or concurrent scheduling | Compare by path; keep serial; canonicalize full pairs only if required. |
| Hash mismatch | Input changed or ledger order differs | Stop; compare exact inventory and fixed-order ledgers; investigate before rerun. |
| Output collision | Destination already exists | Preserve it; choose authorized fresh output name. |

Recovery procedure: halt, keep the original inputs and previous verified output, record sanitized error class/statuses (not arbitrary filenames or secrets), isolate the rejected candidate, check inventory and tool version, reproduce in a fresh private sandbox, then rerun from admission after correcting the cause. Clean only known owned candidates under the lab policy; never recursively remove a path computed from input. If concurrent mutation is suspected, stop and obtain a stable snapshot or other approved isolation, not another race-prone check.

## 5. Independent practical exercise (do without copying the guided commands)

Use a **fresh separate lab** created by the B01 admission method (or a new, previously absent private `input/independent` subdirectory and distinct work/output names in your existing lab). The fixed worker admits `input/independent/` too. Do not use the guided `expected/paths0`, `expected/pairs0` or overwrite `output/report.pairs0`. Recreate the worker/checker in the fresh lab if needed. Build these fixtures with exact payloads and no appended newline; do not use actual customer files.

| New pathname relative to `input/independent/` | Payload |
|---|---|
| `two words.dat` | AB |
| `second\nline.dat` (actual LF) | XYZ |
| `-option.dat` | empty |
| `both'".dat` | WXYZ |
| `sub/star*.dat` | 12345 |
| `foreign` (symlink to separately created synthetic sentinel outside input root) | excluded |

Tasks (write your own commands before reading the answer key):

1. Predict exact paths, individual byte counts, total count and total bytes. Build a NUL inventory oracle and separate path/count oracle by hand.
2. Discover only regular paths without symlink traversal. Compare sorted NUL manifests byte-for-byte. Generate escaped display; demonstrate by explanation why LF parsing fails.
3. Implement both a per-file and a batched read-only `wc -c` workflow with properly quoted arguments; use `-n 2 -P 1`, compare by path, and explain expected invocation counts. Compare at least one `find -exec ... +` implementation. No unsafe examples are executed.
4. Verify empty selection makes zero calls. Reject a missing path and an omitted record while preserving prior output. Reject an injected symlink as direct worker argument. Include a duplicate and a same-count/wrong-value report test.
5. Reconcile input hashes before/after, preserve the sentinel, publish under a new output name only after verification, then rerun into a separate candidate and compare.
6. Submit all evidence in section 6; explain assumptions, `-r`, `-P`, `-0`, `-print0`, `-exec` terminators, `PIPESTATUS` and why filename safety does not eliminate TOCTOU races. Do not claim production certification.

### Independent answer key — open only after attempting

Five selected regular paths, with respective sizes 2, 3, 0, 4, 5; total 14 bytes. One LF-containing name, no symlink. Per-file xargs calls = 5, expected batch calls = ceil(5/2) = 3 under ordinary argument budget. Grouping order is irrelevant for correctness; the exact map is mandatory. The `+` mode must yield the same five pairs, not a promised number of calls. Empty set makes zero invocations with `-r`. Missing-path xargs returns 123 in the admitted GNU version; direct symlink rejection uses worker code 65. Omitted, duplicate, wrong-value and other-path results fail the independent comparison even if successful commands generated them. Input hash ledgers are equal, including the separately authorized sentinel. A fresh result can be published with a new-name hard link; a collision must fail. Report the actual statuses and escaped path identities. If a real observed status differs, investigate version or invocation conditions; do not alter your evidence to match the key.

### Additional reasoning drills

- What happens if a file is named literally `-`? Answer: unprefixed utility-specific stdin/option behavior can be dangerous; pass `input/names/-` and appropriate argument quoting; use redirection with quoted path for byte count.
- Why is `xargs -0` alone insufficient for empty input? Answer: GNU xargs defaults to running the command at least once; `-r` suppresses that invocation.
- Why is `sort -z` appropriate for an inventory but not directly for the report? Answer: report has paired items; independent sorting of each item destroys path/value association.
- If 1000 files are processed in batches of at most 20, what is the minimum number of nonempty invocations? Answer: ceil(1000/20) = 50; actual can be larger due to size constraints. Each worker still processes all files in its batch.
- Is a checksum of the report enough? Answer: it proves byte identity against a trusted expected digest, not semantic correctness; verify exact per-path values and input set.
- Is `find -P` a full containment sandbox? Answer: no; assumptions include trusted stable paths, no mounts/adversarial updates, no malicious hard links. A separate security design is necessary for hostile trees.

## 6. Evidence and mastery gate

Complete the following evidence template (actual learner outputs, never the author's test results). Save in your private lab as a separate learning artifact, not a new curriculum file.

| Evidence field | Learner record |
|---|---|
| OS, filesystem, Bash/Findutils/Coreutils/Python versions | pending |
| Ordinary-user authorization and lab boundary | pending |
| Oracle paths, per-path sizes, predicted file/byte totals | pending |
| Original NUL inventory / escaped display path | pending |
| Exact inventory comparison status | pending |
| Per-file, batch and find report comparisons | pending |
| Invocation count and argument-budget explanation | pending |
| Empty selection, missing input, symlink and malformed-report statuses | pending |
| Per-stage status vector on discovery failure | pending |
| Before/after original checksums, link target checks | pending |
| Independent dataset expected/actual results | pending |
| Publication collision and no-overwrite check | pending |
| Differences, diagnosis, corrective action and retest | pending |
| Scope limitations and learner defense | pending |

| Assessment dimension | Points |
|---|---:|
| Accurate admission, isolated synthetic scope, input contract | 10 |
| Exact NUL inventory and escaped presentation | 20 |
| Per-file, batch and find invocation correctness | 20 |
| Exact path/count mapping, duplicate detection, empty set | 15 |
| Failure status, partial output and symlink checks | 15 |
| Input integrity, new-name publication and recovery | 10 |
| Independent exercise and verbal defense | 10 |
| Total | 100 |

Proposed pass threshold 85/100 plus all critical gates: no root/unauthorized paths, no input changes, exact path set/multiplicity/byte values, zero empty-set side effects, no symlink target traversal, failures rejected before publication, independent corpus completed. Any critical failure requires remediation and retest regardless of score. Learner practical mastery remains pending until their own evidence is reviewed. Author test evidence does not award learner points. Reuse later Labs 05–08 and Projects 01–03 for format-aware validation and reliable publication; do not advance without resolving prerequisite gaps.

## 7. Source and technical verification register

The following authoritative references were retrieved as search evidence and corroborated by local version/help and bounded execution where relevant. The web editions may differ from the installed version. Paraphrased claims and tested observations are distinguished. Direct retrieval attempts for the GNU pages Safe File Name Handling, Multiple Files, Invoking xargs, Single File and wc invocation failed in this environment; no claim of having inspected those full pages is made. Alternative GNU documentation and Debian/upstream manpage excerpts were retrieved. Local manpage files were not installed; local `--help` and version output were available. No exhaustive standards audit.

| ID | Reference | Applied coverage |
|---|---|---|
| S1 | GNU Findutils, [Unusual Characters in File Names](https://www.gnu.org/software/findutils/manual/html_node/find_html/Unusual-Characters-in-File-Names.html) | Exact NUL-delimited names; display risk |
| S2 | Debian trixie, [xargs(1)](https://manpages.debian.org/trixie/findutils/xargs.1.en.html) | GNU argument handling, batching and statuses |
| S3 | GNU Findutils, [Invoking find](https://www.gnu.org/software/findutils/manual/html_node/find_html/Invoking-find.html) | Traversal invocation and exit status |
| S4 | Upstream Findutils manual page, [xargs(1)](https://man7.org/linux/man-pages/man1/xargs.1.html) | Empty-input behavior and status mapping |
| S5 | GNU Coreutils, [sort invocation](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html) | NUL framing and sorting |
| S6 | Upstream Findutils manual page, [find(1)](https://man7.org/linux/man-pages/man1/find.1.html) | `-exec` and failure semantics |
| S7 | GNU Coreutils, [FAQ](https://www.gnu.org/software/coreutils/faq/coreutils-faq.html) | Argument-space limit and batching |
| S8 | GNU Findutils, [manual index](https://www.gnu.org/software/findutils/manual/html_node/find_html/index.html) | Safe filename and xargs security topics |
| S9 | GNU Findutils, [conflicting xargs options](https://www.gnu.org/software/findutils/manual/html_node/find_html/Conflicting-xargs-options.html) | Avoid combining incompatible batching modes |
| S10 | Local GNU tool version and help output; controlled B01–B10 execution | Installed option behavior, output/status verification |

## 8. Author execution evidence and limitations

**Actual test environment:** Debian GNU/Linux 13 (trixie), Bash 5.2.37, GNU Findutils 4.10.0 (`find`, `xargs`), GNU Coreutils 9.7, CPython 3.13.5, C locale. The authoring process had elevated privileges in the container; all practical code was run as ordinary user `nobody` with a fresh private workspace, minimal PATH and clean environment, no network, and an outer timeout (40 seconds for all guided blocks; 30 seconds for the independent reference). The lab itself explicitly rejects root. Only synthetic data were accessed. The actual extracted Markdown blocks ran consecutively in one shell. Each was separately checked with `bash -n`; stdout was compared byte-for-byte with the authored expected output. No fabricated learner evidence or performance claims.

| Executed check | Actual observed outcome |
|---|---|
| B01–B10 syntax and execution | 10/10 syntax checks, 10/10 exact stdout matches; final exit 0 |
| Guided inventory | 10 unique regular paths, 257 inventory bytes; one LF-containing name, both outside-scope symlinks excluded |
| Four guided processing modes | 4/4 independent mapping comparisons passed; 10 paths, 37 bytes each |
| xargs `-n 1` / `-n 2` | 10 / 5 worker invocations; byte-identical sorted-input reports |
| find per-file / `+` | 10 / 1 actual worker invocations; no general promise that `+` uses one call |
| Empty input | 3/3 safe modes made zero calls; without `-r`, one call and xargs status 123 |
| Missing traversal root | Captured stages 1,0; empty partial candidate rejected as failed run |
| Missing worker path | xargs 123; valid first pair remained; independent comparison rejected partial candidate |
| Direct symlink worker input | Status 65, no report bytes |
| Fixed false child | `find -exec ... ;` exit 0; `find -exec ... +` nonzero |
| Deliberately defective report variants | 6/6 rejected (duplicate, omitted, wrong-size, unexpected path, unpaired, truncated) |
| Integrity | 11/11 SHA-256 ledger entries equal (10 inputs + 1 sentinel); 2/2 link targets unchanged |
| New-name publication and collision | Success with 277-byte report; existing name not replaced by defective candidate |
| Independent corpus author reference | 5 files, 14 bytes; 3/3 mode comparisons; xargs calls 5/3; empty selection zero calls; missing path and direct symlink rejected; 5/5 defective report comparisons rejected including partial; 6/6 checksum entries unchanged (5 new inputs + shared control); symlink target unchanged; collision protection and rerun comparison passed |
| Curriculum artifact preservation | 23/23 pre-existing Markdown file hashes unchanged before final publication |

**Correction and re-review:** First extracted run passed all ten blocks. Review strengthened B09's post-collision comparison: rather than compare against the staged candidate sharing the published inode, compare against the separately generated per-file report. The revised ten blocks were rerun in a fresh non-root workspace; all ten expected outputs matched again. The independent reference ran separately after that corrected suite. This is a check of the answer key, not the learner's independent implementation. Exact argument batching, filesystem behavior and performance are environment-dependent. No throughput timing, actual disk-exhaustion, adversarial mutation, inode-alias, invalid UTF-8 filename, non-GNU platform or crash durability experiment was performed. The small data caps and trusted stable tree are essential for the bounded evidence.

## 9. Mandatory quality review (original prompt criteria)

This register adapts the original module-wide 76 criteria to Lab 04. A bounded pass is evidence within the admitted corpus/environment, not comprehensive conformance; outside-scope criteria are preserved for the owning files, not claimed complete. A conditional criterion identifies outstanding review or execution requirements.

| # | Original review criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Bounded pass | Only the scheduled lab created; review, evidence, limitations and next file included. |
| 2 | Curriculum alignment | Bounded pass | Parent stage and discipline and roadmap Lab 04 scope match. |
| 3 | Project tree coverage | Conditional | Three available inventories match 59 paths; exact named upstream revision absent; other deliverables not generated here. |
| 4 | Topic completeness | Bounded pass | All required Lab 04 operations, fixtures, oracle, negatives and independent task covered. |
| 5 | Technical accuracy | Bounded pass | Native GNU tests pass; general conformance not established. |
| 6 | Source verification | Conditional | Ten-source register, authoritative excerpts and local help/execution; five full page retrieval failures. |
| 7 | Learning sequence | Addressed | Prerequisite gate then prediction, guided work, failure tests, independent assessment. |
| 8 | Beginner accessibility | Addressed | Defines argv, paths, delimiters and zero-byte file; worked example. |
| 9 | Technical depth | Addressed | Bounded batching, byte-level framing, status propagation, scope assumptions. |
| 10 | Text and binary data accuracy | Bounded pass | Path bytes vs file-content bytes and LF/NUL framing distinguished. |
| 11 | Character encoding accuracy | Bounded pass | C-locale byte paths, ASCII escaped view, non-UTF8 limitation explicit. |
| 12 | Data-volume calculation accuracy | Bounded pass | 10/37 and 5/14 manually calculated and verified. |
| 13 | Large-file inspection | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 14 | Grep accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 15 | Regular expression accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted argv, ANSI-C literals, leading-dash paths; unsafe split only conceptual. |
| 17 | Ripgrep accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 18 | Field-extraction accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 19 | Dataset combination accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 20 | Sorting accuracy | Bounded pass | sort -z orders path items; no pair-stream corruption. |
| 21 | Locale-dependent behavior | Bounded pass | LC_ALL=C fixed for byte ordering; locale variation noted. |
| 22 | Deduplication accuracy | Bounded pass | Duplicate reports rejected instead of masking them with sort -u. |
| 23 | Character transformation | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 24 | Sed accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 25 | Safe file editing | Bounded pass | Inputs read-only, staged new outputs; no in-place edits. |
| 26 | AWK processing accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 27 | AWK transformation accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 28 | Aggregation accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 29 | Bulk-processing accuracy | Bounded pass | Four processing modes, -n, -r, -0, exec forms tested. |
| 30 | Filename-handling safety | Bounded pass | Spaces, newline, tab, quotes, dash, glob, backslash and hidden path tested; no hostile-tree guarantee. |
| 31 | Stream splitting and formatting | Addressed | NUL machine streams vs escaped human-readable report; reuse formatting lessons. |
| 32 | Binary inspection accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 33 | Encoding-conversion accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 34 | Base64 accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 35 | Line-ending normalization | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 36 | CSV and TSV accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 37 | Structured CSV parsing | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 38 | JSON format accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 39 | Jq processing accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 40 | JSONL processing accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 41 | YAML processing accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 42 | Yq implementation compatibility | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 43 | Compressed-stream processing | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 44 | Log-processing accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 45 | Data-validation accuracy | Bounded pass | Empty selection, zero-byte file, missing path, paired report validation. |
| 46 | Data-transformation correctness | Bounded pass | Exact path/count map and independently authored oracle; six defective report variants. |
| 47 | Streaming and memory behavior | Addressed | Argv budgeting, streaming vs bounded checker materialization, no general resource claim. |
| 48 | Pipeline failure handling | Bounded pass | Stage vector, xargs 123, find child status, partial candidate rejected. |
| 49 | Safe output publication | Bounded pass | New-name hard link only, collision refused; crash/multifile guarantees not claimed. |
| 50 | Idempotency and reproducibility | Bounded pass | Fixed locale/order and identical rerun; no exactly-once execution claim. |
| 51 | Large-data processing | Addressed | Argument limit and small fixture bounds; large sorting owned by File 38. |
| 52 | Data provenance accuracy | Addressed | Input/output evidence template, version and invocation configuration. |
| 53 | Data-integrity verification | Bounded pass | Exact inventory and before/after 11-entry SHA ledger, independent semantics. |
| 54 | ETL project accuracy | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 55 | ML dataset profiling | Addressed | Path manifest foundation reused by ML profiling project; full project deferred. |
| 56 | AI inference log-analysis project | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 57 | Command and pipeline verification | Bounded pass | 10/10 actual Bash blocks and syntax checks, independent reference and fault tests. |
| 58 | Platform compatibility | Conditional | GNU/Linux reference environment only; non-GNU/WSL mount cases untested. |
| 59 | Troubleshooting methodology | Addressed | Symptom/cause/check/fix table and recovery. |
| 60 | Evidence integrity | Bounded pass | Author observations, planning estimates and pending learner evidence separated. |
| 61 | Practical applicability | Addressed | Practical file ingestion, integrity, bounded automation and troubleshooting. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root private workspace, no destructive operations, no optional paid tools. |
| 63 | Data protection | Bounded pass | No overwrite, input hashes and sentinel checked; no in-place writes. |
| 64 | Security and privacy | Bounded pass | Synthetic-only, scoped paths and explicit TOCTOU/security limitations. |
| 65 | Redaction correctness | Outside scope | Owned by other scheduled lessons, labs or projects; not claimed complete in Lab 04. |
| 66 | Resource and cost awareness | Addressed | Small dataset, serial execution, timeouts, scratch recommendation; no hard isolation claim. |
| 67 | Laboratory coverage | Bounded pass | Guided + independent Lab 04, evidence and acceptance; other labs separate. |
| 68 | Practical project coverage | Addressed | Prerequisite links to integration projects; no new project files created. |
| 69 | Supporting document coverage | Addressed | Evidence template and next scheduled file, no supporting-file modifications. |
| 70 | Prerequisite management | Addressed | Upstream and downstream dependencies explicit; previous lesson bodies unavailable. |
| 71 | Scope management | Addressed | No repetition of full scripting, structured parsing or atomic-replace lessons. |
| 72 | Learning outcomes | Addressed | Measurable path, count, status and independent defense outcomes. |
| 73 | Assessment coverage | Conditional | 100-point rubric and critical gates; learner performance pending. |
| 74 | Industry relevance | Addressed | Dataset ingestion and file integrity, application to reliable automation. |
| 75 | Structural consistency | Bounded pass | Exact filename, directory and schedule; available tree preserved. |
| 76 | Objective fulfillment | Conditional | Reviewed lab candidate within tested scope; freeze withheld pending requirements. |

## 10. Finalization and freeze status

**Reviewed candidate; unconditional freeze withheld.** The exact upstream `Computer_Fundamentals(2).md` revision remains unavailable. Full cross-platform and multi-source verification, exhaustive pathname-byte and filesystem conformance, concurrent/adversarial mutation safety, comprehensive resource isolation, disk exhaustion/crash testing, and production-scale performance validation remain outside the bounded evidence. The private-tree policy is essential, not optional. The tests count paths rather than deduplicate inodes; hard-link aliases and mount-boundary policies are not exhaustively tested. The lab is not a hostile-path sandbox, production publication framework or learner certification. Direct GNU documentation retrieval failures are recorded in section 7. No prior files are modified. Do not change unrelated lesson or supporting documents during this generation step.

**Next scheduled file (44/59):** `Labs/05-csv-validation-and-quoted-field-correctness.md`, subject to outstanding freeze requirements and user instruction.
