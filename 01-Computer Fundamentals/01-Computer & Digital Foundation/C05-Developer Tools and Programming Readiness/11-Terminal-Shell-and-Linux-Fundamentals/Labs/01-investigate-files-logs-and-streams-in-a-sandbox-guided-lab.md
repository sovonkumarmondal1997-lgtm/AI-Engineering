# Guided Laboratory — Investigate Files, Logs and Streams in a Sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md`  
**Version:** 1.0  
**Depth:** M (mandatory fundamentals), with A (awareness) alternatives as specified.

[Module orientation](../README.md) · [Learning journal](../learning-notes.md) · [Final theoretical lesson](../17-shell-script-reading-and-execution-awareness.md) · [Laboratory orientation and safety contract](README.md) · [Next: independent laboratory](02-independent-practice-and-evidence.md)

> **Mandatory boundary:** This is a fictional investigation, not a production incident. Use ordinary-user Bash in a fresh, privately owned, approved local workspace; do not use real logs, confidential files, shared or synced folders, host mounts, symbolic links, privileged commands, uncontrolled searches, real package transactions or arbitrary scripts. Stop at every failed safety check. A private folder is not an OS security sandbox. A supplied expected output is not evidence of your execution.

## 1. Context, objectives and entry gate

A fictional application generated eight short records. Your task is to identify the files, inspect the records, produce verified severity and ERROR-service tallies, explain failure behavior, interpret bounded resource observations and execute the exact reviewed reporting script. Do not change the source log or attempt to diagnose/fix a real service. Each record describes an event, not necessarily one request; the dataset is not representative performance telemetry. This is a guided rehearsal for independent Case I, not the assessed project.

By the end, you should be able to:

- Establish a safe environment; identify OS, terminal, shell and utility implementation; inspect help and verify physical paths.
- Create, inspect, copy, rename and remove only designated disposable objects; preserve all original input bytes, ownership and modes.
- Select files by name and text lines by content; predict and verify literal/regex results and command-specific statuses.
- Independently tally, sort, extract fields, count LF and bytes and cross-check pipeline stages; calculate simple latency summaries with stated units.
- Explain stdin, stdout, stderr and the separate completion-status channel; demonstrate safe redirection, status masking and descriptor order.
- Predict argument boundaries, use temporary variables, and explain command lookup without revealing secrets or altering PATH.
- Derive permission bits, change only the approved sample mode, interpret scoped CPU/memory/storage observations, verify one bounded owned child and evaluate a package proposal without installation.
- Read and trace a known script, check syntax, execute only the permitted invocations, compare the resulting report with manual calculations and establish final input integrity.

**Prerequisites:** all 17 theoretical lessons and their practice; Module 02 (encoding, binary/octal and units), Module 08 (processes and signals), Module 09 (memory) and Module 10 (filesystems, paths, metadata, integrity). Review the [laboratory orientation](README.md), especially Sections 3–6 and 7.3 before beginning. Use its exact route, limits and evidence classifications. If you cannot independently explain the distinction between command output and status, between a file and a directory, or identify the intended physical working directory, revisit the relevant lesson before practical work.

| Phase | Competency | Expected focused minutes (planning only) |
|---|---|---:|
| A | Workspace, navigation, safe modifications | 25–45 |
| B | File inspection and pattern searches | 15–25 |
| C | Verified data transformations | 20–35 |
| D | Streams, redirection, quoting and environment | 25–45 |
| E | Permissions, resources, jobs and package trust | 25–50 |
| F | Script, final verification and closure | 10–40 |

The original budget is **2–4 hours** across short sessions; the estimates total 120–240 minutes. No continuous long-running commands. Take breaks between phases, never leave a live sample job unattended. If remediation takes longer, prioritize safety and evidence over speed.

```text
A: verified Case G root and immutable input baseline
                         |
B: inspect + discover + search (manual row cross-check)
                         |
C: manual tally -> individual stages -> verified pipelines
                         |
D: controlled outputs + status and descriptor evidence
                         |
E: single sample mode + bounded observations + one owned child + package decision
                         |
F: exact script -> independent report comparison -> integrity + cleanup gate
```

## 2. Environment, safety and command-card conventions

Primary route: approved existing GNU/Linux (native, existing WSL2 Linux filesystem or existing isolated VM), interactive GNU Bash 5.x, GNU Coreutils, GNU Findutils, GNU grep, GNU cmp, procps-ng, optional `less` and locally available APT on approved Debian/Ubuntu. Reference profile: Debian 13, Bash 5.2.37, Coreutils 9.7, grep 3.11, Findutils 4.10.0, procps-ng 4.0.4. Versions are reference assumptions, not a latest-version requirement. An ordinary computer, existing terminal, local notebook/text editor and paper calculations suffice. No specialized hardware, network, installation or VM setup required. If only Windows PowerShell or macOS native tools are available, use documented platform alternatives in the lessons and labeled paper traces; do not transplant GNU flags. WSL host mounts such as `/mnt/c` are excluded. Do not claim a Bash competency from PowerShell or a synthetic trace. Obtain authorized live Bash remediation later.

### 2.1 Non-negotiable limits

| Limit | Requirement |
|---|---|
| Identity | Ordinary user only; no root, elevation or privilege bypass |
| Workspace | New empty private root, approved local filesystem, no other writers, no links/junctions, not shared/synced/network/host-mounted |
| Size | At most 64 files, each ≤16 KiB, total logical bytes ≤2 MiB including outputs; ≥100 MiB (102400 KiB) available before setup |
| Search | ≤3 levels; use named directories; inspect only supplied known data |
| Display | ≤20 lines per preview of trusted files; do not print unknown bytes, confidential logs, entire environment or process list |
| Runtime | One bounded command or pipeline at a time; foreground observation stop at 10 s; optional pager exit within 30 s; one owned sleep at a time, natural exit within 20 s for background exercise |
| Mutation | Exact fresh targets under scratch/out only after verification; no recursive/forced removal, wildcard mutation, output-as-input, symlink traversal, shell/profile or system changes |
| Privacy | Keep evidence locally, redact paths, usernames, hostnames, raw PIDs and internal repository details; use ROOT and child aliases |

**One command at a time** means a displayed compound command/pipeline is one intentional operation; the immediately following status inspection must be the next command. Do not paste an entire phase as a script. Check each result, including guard commands, before proceeding. `R` means read-only inspection (atime/cache may change), `S` session-local state, `W` exact workspace write, `P` bounded owned process action. Each Bash block inherits the route, versions, ordinary-user and C-locale assumptions, physical workspace role, size/time limits and troubleshooting rules in this section. For normal successful read operations expect status 0 unless explicitly stated. When a block has no explicit capture line, immediately record `printf 'rc=%s\n' "$?"` after the individual operation if status is evidence; for a pipeline use the simultaneous stage capture instead. For an explicitly shown status-capture line, use it directly, not an additional intervening capture. A printed status line is the status captured before that `printf`, not the status of `printf` itself. For Bash pipeline capture, the two expansions occur before `printf` executes. Never issue another command between the pipeline and capture. Avoid `set -e`/nounset/allexport or custom shell settings that change these exercises; use the Lesson 11/12 preflight and stop if inconsistent. Do not unset unrelated variables to bypass restrictions.

### 2.2 General safety checkpoint (repeat before each mutation)

1. Confirm you are in the exact physical recorded ROOT (not system root `/`) with `pwd -P` and the predicate below. Verify approved directory/ancestor identities privately; no links, no other writers, correct ownership and private mode. `ROOT` must come from successful `mktemp` setup, never set to a guessed folder.
2. Inspect exact parent with `ls -ld --` and existing object with `ls -ld --`; require expected directory/regular file, effective owner, no symlink, no unexpected hard link. `stat -c '%a %h %s' --` for regular files gives octal mode, link count and byte size. Check actual owner relation using `[[ -O path ]]` and optionally `id -u`/`stat -c '%u'`, without recording real IDs. Check existing content against the known expected bytes. Never print unknown input just to identify it.
3. For a new target, require `[[ ! -e path && ! -L path ]]` (both checks, since dangling links may fail `-e`); verify capacity and remaining object budget. A skipped replacement prompt is not proof of success. Never overwrite existing outputs, even if a prior run created them; use a new Case G root after documenting the mismatch. Only the named annotation append is permitted. Recheck ownership, content and target identity before each existing-object change.
4. After operation, capture status immediately, verify resulting exact target type/content/mode/inventory. Stop if unexpected. The checks are not a race-proof security mechanism; the approved exclusive workspace is essential.

```bash
[[ -n "${ROOT-}" && "$(pwd -P)" == "$ROOT" && -d "$ROOT" && -O "$ROOT" && ! -L "$ROOT" ]]
printf 'workspace-check=%s\n' "$?"
```

R: the Bash test checks the recorded physical directory and owner relation; expected `workspace-check=0`. A nonzero result means stop, not manufacture a ROOT value. `-O` tests effective ownership, `-d` directory, `-L` symlink; `!` negates and `&&` requires each check. This does not replace the manual inspection. For expected deliberate errors in B/D/F, proceed only after verifying the known absence or exact invalid argument; all other failures stop the current phase. Never remove an input to manufacture a missing-file error.

### 2.3 Evidence protocol

Use the local notebook template from [Labs/README.md](README.md), §8. Labels: **O** actual learner observation, **D** documentation-supported, **C** manual calculation/prediction, **S** supplied synthetic input or trace, **V** independently tested reference (not learner outcome), **I** inference/hypothesis, **U** unavailable/unresolved. Case I is a dataset, not the evidence label I. Before each task write the intended command, effect class, scope, expected stdout/stderr/status and predicted result; afterward record actual output and status, difference, independent cross-check and safety/cleanup. Do not paste raw identifying paths. A planned expected result in this lab is C/S, never O until you measure it. Record versions and relative timing, not sensitive host fields. Store notebook separately from both fixture and curriculum. A screenshot alone is not sufficient.

## 3. Phase A — setup and source identity (M)

**Deliverable G-A:** environment/help record, before/after tree, exact seven-input ledger, navigation trace, copy verification and cleanup record.

### A1. Identify and prepare the route

Use a trusted existing terminal/login session, ordinary account and approved home; read the orientation §5.1 before launching nested Bash. Confirm trusted command resolution (`command -v bash` privately), no untrusted startup hooks (including `BASH_ENV`), and no unapproved inherited settings. Run `bash --noprofile --norc` only in the approved terminal. This is session-local and does not sanitize every inherited setting. To avoid saving lab history to a profile, in the dedicated nested shell unset `HISTFILE` and use `set +o history` (session-local); do not erase existing history. Check `id -u` is nonzero; do not retain the value in evidence. If route cannot be verified, use S/C paper procedure and mark U for live setup. Review `df -Pk "$HOME"` privately before root creation and require 102400 KiB available. Do not use a different destination to bypass the requirement.

```bash
id -u
bash --version
command -v bash
df -Pk "$HOME"
```

R: `id -u` effective UID; `--version` implementation, `command -v` shell resolution (redact path), `df -P` POSIX-style report and `-k` 1024-byte blocks for filesystem containing HOME. Do not run if root or HOME unapproved. Version/help output may be longer than a small fixture preview; inspect only relevant version/help portions privately, do not collect unrelated host data. Record terminal name, route, distribution version from approved system information, shell version, utility versions and locale C. Verify trusted utilities using orientation §5.3; the classification `file` is not provenance proof. Review local options before using them.

```bash
ROOT=$(mktemp -d "$HOME/cli11.XXXXXXXX")
ls -ld -- "$ROOT"
cd -- "$ROOT"
pwd -P
ROOT=$(pwd -P)
export LC_ALL=C
set -o noclobber
set +o pipefail
shopt -u dotglob nullglob failglob nocaseglob
umask 077
unset CDPATH
```

W/S/R: one line at a time, verify nonempty freshly created owned directory before cd. `mktemp -d` creates a new directory from the eight-X template; substitution captures path, assignment saves it; `cd --` changes cwd; physical `pwd -P` verifies identity; `export` sets locale for child utilities; `set` enables overwrite guard and disables pipefail for the masking experiment; `shopt -u` clears four glob options; `umask` restricts new modes; `unset CDPATH` prevents alternate directory lookup in this shell. Review Lesson 11 for IFS and extra glob settings. Expected status 0 for each. Verify only `.` and `..` with `ls -la -- .`, private mode, owner and adequate space with `df -Pk .`; do not run setup in an existing root. If creation/verification fails, leave safely isolated and seek authorized help. No cleanup by recursive shell deletion.

### A2. Prepare exact Case G bytes

All seven inputs are supplied fictional ASCII-compatible UTF-8 with LF, no BOM and trailing LF. Five folders; `out` and `scratch` start empty. After creating folders, verify each exact parent and each absent file path, including dangling links, before executing its quoted here-document. `cat` consumes supplied literal stdin until the quoted `CLI11_EOF` marker; `>` opens the new file under noclobber; the marker is not data. The script stays inert until F. If an unterminated marker prompts, interrupt only the owned foreground command and inspect; do not retry into an existing file. Do not add blank lines or CRLF. No other case in this root.

Run only in the fresh, verified root designated G. Each mkdir and here-document is a separate action; stop after a failed action. The ledger below is a supplied reference, not observed learner evidence.

```bash
mkdir -- logs data out scratch scripts
cat <<'CLI11_EOF' > 'logs/events.log'
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
CLI11_EOF
cat <<'CLI11_EOF' > 'data/numbers.txt'
2
10
2
1
CLI11_EOF
cat <<'CLI11_EOF' > 'data/labels.txt'
api
worker
api
db
db
CLI11_EOF
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
cat <<'CLI11_EOF' > 'data/note.txt'
case G
CLI11_EOF
cat <<'CLI11_EOF' > 'data/.note'
hidden sample
CLI11_EOF
cat <<'CLI11_EOF' > 'scripts/report.sh'
#!/bin/bash
# Print level counts for the one supplied fixture file.
if [[ $# -ne 1 || $1 != logs/events.log ]]; then
    printf '%s\n' 'usage: report.sh logs/events.log' >&2
    exit 2
fi
if [[ ! -d logs || -L logs || ! -f logs/events.log || -L logs/events.log ]]; then
    printf '%s\n' 'sample log missing or unsafe' >&2
    exit 2
fi
set -o pipefail
cut -d '|' -f 2 -- logs/events.log | LC_ALL=C sort | uniq -c
CLI11_EOF
```

Expected SHA-256 values for exact UTF-8/LF bytes (calculated from supplied data):

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |


### A3. Baseline inventory and help

```bash
find -P . -maxdepth 2 -type f -print
ls -la -- data
ls -la -- out scratch
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

R: `find -P` physical traversal, `.` starting root, `-maxdepth 2` bounds descent, `-type f` selects regular files, `-print` emits relative names. Verify all five expected directories, no unexpected objects or links (inspect each known parent and entry privately; listing only regular files alone cannot prove absence of links). `ls -la` displays long format including hidden names; `sha256sum --` computes exact file hashes, quoting the space-containing path. Compare all seven to supplied ledger (total 662 B). Hash is content evidence, not permission or provenance proof. Record actual sizes/modes/owner relation/link count separately with `ls -l`/`stat -c '%a %h %s'` for exact files, including `.note`; expect private 600 regular files on ordinary basic-mode FS, one link each; unexpected ACL/policy or size mismatch stops live changes. Hash mismatches are not repaired by editing inputs. Confirm data contains four visible `.txt` entries and `.note`; hidden names are not access control. Traversal order unspecified; compare sets.

```text
ROOT/
  data/ (.note, labels.txt, name with space.txt, note.txt, numbers.txt)
  logs/events.log
  out/ (empty)
  scratch/ (empty)
  scripts/report.sh
```

```bash
type cd
command -v grep
help cd
```

R/S inspection: `type` identifies builtin `cd`; `command -v grep` reports resolved command (expected trusted executable on reference route, path varies); `help cd` is Bash builtin help. For one external help example, review `head --help` privately (GNU only; no installation); record meaning of `-n` and `--` rather than copying whole help. Stop if command resolves to an unexpected alias/function or unknown executable. Review trusted `grep`, `find`, `sort`, `uniq`, `cut`, `wc`, `cmp`, `stat`, `sha256sum`, `env` and Bash by name before exercises; no external `which` alone as proof.

### A4. Navigate and verify

Predict: ROOT → ROOT/data → ROOT/logs → ROOT. Run each line, stop after failed `cd` except the explicitly absent directory case. Do not paste a path beginning with ROOT; ROOT is a role alias in evidence.

```bash
pwd -P
cd -- data
pwd -P
ls -l -- 'name with space.txt'
cd -- ../logs
pwd -P
cd -- "$ROOT"
pwd -P
```

S/R: relative `data` and `../logs` resolve from current physical location; quoted `"$ROOT"` is absolute recorded root. `--` terminates documented options; quoted filename is one argument. Expected exact roles and one 12-byte text file; status 0 per normal operation. Before intentionally trying `cd -- missing-directory`, verify absence (including link) in ROOT; expect failure and unchanged cwd. Record sanitized stderr and immediate status; then `pwd -P` confirms ROOT. The failure is optional if another controlled failure is already documented; never create missing-directory. Filesystems differ in case sensitivity; do not assume names differing in case are distinct.

### A5. Exact disposable scratch exercise

Review Lesson 05. Require empty scratch, verified root, directory owner, no links. For every new target, re-run root check and exact absent-target predicate with the named path; check parent exists and is private. For each mutation record status immediately; for `cp -i` and `mv -i`, unexpected prompt means decline and stop. Never copy onto originals. The blocks below are sequences to execute line by line; no blind paste. `mkdir` creates directory, `touch` creates an empty absent file (would update existing timestamps), `cp -i` copies with interactive replacement guard, `mv -i` renames with guard, `cmp` verifies byte equality. No chmod on originals.

```bash
[[ ! -e scratch/lesson05 && ! -L scratch/lesson05 ]]
mkdir -- scratch/lesson05
[[ ! -e scratch/lesson05/a.txt && ! -L scratch/lesson05/a.txt ]]
touch -- scratch/lesson05/a.txt
[[ ! -e scratch/lesson05/b.txt && ! -L scratch/lesson05/b.txt ]]
cp -i -- data/labels.txt scratch/lesson05/b.txt
[[ ! -e scratch/lesson05/c.txt && ! -L scratch/lesson05/c.txt ]]
mv -i -- scratch/lesson05/b.txt scratch/lesson05/c.txt
ls -la -- scratch/lesson05
cmp -- data/labels.txt scratch/lesson05/c.txt
printf 'cmp-status=%s\n' "$?"
```

R/W: every test must succeed before next mutation, including manual parent/source checks. Confirm `data/labels.txt` is exact 21 B with one link, owner unchanged before copy. Before move verify b regular, expected bytes/owner, c absent; after move b absent. `cmp` returns 0 equal, 1 different, >1 error; expected no ordinary output and `cmp-status=0`. Result: a 0 B, c 21 B, b absent. Temporary peak logical content 683 B. Record tree before and after.

Now individually verify ownership, type, one link and expected bytes of a and c, and exact parent; manually authorize only each disposable removal. `rm -i` prompts; answer yes only if exact intended path, not any unexpected prompt. If no is chosen, stop and record; do not force. `rmdir` only if empty (verify actual empty tree). Do not use wildcards or recursive removal.

```bash
rm -i -- scratch/lesson05/a.txt
rm -i -- scratch/lesson05/c.txt
rmdir -- scratch/lesson05
ls -la -- scratch
```

W/R: `rm -i` removes named entry with confirmation; `rmdir` removes empty dir; expected scratch empty. No claim of secure erasure. Recheck all source hashes; no source changes. Gate A: independently repeat explanation and path predictions; before/after ledger complete; no unresolved safety check.

## 4. Phase B — inspect and locate (M)

**Deliverable G-B:** preview lines, five-field schema validation, discovery list, search results and status/error evidence. Verify root and exact trusted inputs. No writes. Choose `head`/`tail` rather than whole display if size uncertain; here full 8 lines allowed only after exact hash check.

```bash
head -n 2 -- logs/events.log
tail -n 2 -- logs/events.log
cat -- logs/events.log
head -c 4 -- data/numbers.txt
```

R: `head -n 2` first two lines; `tail -n 2` last two; `cat` reads known text to stdout; `head -c 4` exact bytes. Expected first and last:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
```

```text
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

The first four numbers bytes are hex `32 0A 31 30`; there is no final LF in that preview, so prompt may follow `10`. Do not mistake display layout for bytes. Optional `less` only if present and approved; use Lesson 06 `LESSSECURE=1 less -- logs/events.log`, q within 30 s, no shell escapes or external commands; use bounded head/tail fallback otherwise. No unknown binary/control bytes.

Manually validate **all eight** rows before extraction: five nonempty fields, exactly four ASCII `|` delimiters, time HH:MM, severity INFO/WARN/ERROR uppercase, service lowercase, three-digit illustrative status, nonnegative integer latency ms. No header or quoted/multiline fields. The file extension is a name convention, not proof of format. If mismatch, stop and compare fixture hash/encoding (LF, no CRLF/BOM); never normalize silently. Here ERROR means exact severity, not status code threshold. Mark field meanings and row numbers on paper.

```bash
find -P logs -maxdepth 2 -type f -name '*.log' -print
grep -Fn -- '|ERROR|' logs/events.log
grep -En -- '^[0-9]{2}:[0-9]{2}\|(WARN|ERROR)\|' logs/events.log
```

R: `find` scoped physical traversal, basename glob preserved by single quotes; expected one `logs/events.log`, status 0. `grep -F` literal, `-n` prefix line numbers; `-E` extended regex, `^` anchor, `[0-9]{2}` exact two ASCII digits under C locale, `\|` literal bar, `(WARN|ERROR)` group alternation. `--` ends options; named file prevents waiting on stdin. Regex validates prefix only, not entire schema. Expected literal rows 2,5,7 and combined 2,3,5,7,8; compare exact rows from supplied log. Both status 0. No recursive grep or broad search.

```text
2:09:01|ERROR|worker|503|80
5:09:04|ERROR|api|500|45
7:09:06|ERROR|worker|502|60
```

Now predict deliberate no-match and missing-input behavior. Verify absence of `logs/missing.log` (do not create or remove it), trusted `logs` parent, and original log bytes. Stop if the predicate is false.

```bash
grep -F -- 'ABSENT_TOKEN' logs/events.log
printf 'no-match rc=%s\n' "$?"
[[ ! -e logs/missing.log && ! -L logs/missing.log ]]
grep -F -- '|ERROR|' logs/missing.log
printf 'missing rc=%s\n' "$?"
```

R: expect no selected lines/status 1 for absent token with empty stderr; missing file yields no stdout, diagnostic on stderr, status 2 on GNU grep. Diagnostic text can vary; record sanitized wording. A successful `find` traversal with no paths can return 0; grep's status is not universal. Record controlled failure: missing path is intentionally absent, no elevation; correction is to use exact approved `logs/events.log`, rerun fixed-string search and compare three rows. Never create the absent file to make status 0. Gate B: exact previews, schema and matching rows correct, all three grep meanings explained.

## 5. Phase C — independently verified transformations (M)

**Deliverable G-C:** manual tally sheet, independent stage outputs, status ledger, final reports in evidence notebook, arithmetic and assumptions. All operations here are R; pipe outputs go to terminal, not files. Each pipeline is bounded by the small trusted fixture. Verify source root/bytes and locale C first. Predict before revealing/checking expected outputs.

### C1. Number ordering and duplicate handling

```bash
sort -- data/numbers.txt
sort -n -- data/numbers.txt
uniq -- data/numbers.txt
sort -- data/numbers.txt | uniq -c
uniq -- data/labels.txt
sort -- data/labels.txt | uniq -c
wc -l < logs/events.log
wc -w < data/labels.txt
wc -c < data/numbers.txt
wc -m < data/numbers.txt
```

`sort` default lexical collation (C locale); `-n` numeric; `uniq` combines adjacent identical lines, not all equal values; `-c` prefixes count; `|` connects stdout to stdin of next command; `<` opens named input as fd0; `wc -l` counts LF, `-w` words, `-c` bytes, `-m` characters under locale. Inspect independent `sort` outputs before combined counts; record per-stage statuses immediately after any pipeline using the capture in C2. Do not insert a capture after a subsequent command. Expected outcomes (C):

| Operation | Result in line order (commas here denote separate lines) |
|---|---|
| lexical numbers | 1, 10, 2, 2 |
| numeric numbers | 1, 2, 2, 10 |
| numbers uniq alone | 2, 10, 2, 1 |
| sorted number counts | 1:1, 10:1, 2:2 (label:count) |
| adjacent labels uniq | api, worker, api, db |
| global label counts | api:2, db:2, worker:1 |
| log LF count | 8 |
| labels words | 5 |
| number bytes / characters | 9 / 9 |

Numbers have 4 LF and 5 digit bytes: `(1+1)+(2+1)+(1+1)+(1+1)=9`. An unterminated editor line may contain zero LF; multibyte UTF-8 code points can occupy more than one byte. Do not use `cut` as arbitrary CSV parser or deduplicate repeated events without business justification.

### C2. Severity frequency, manual first

Complete a manual worksheet: row number, severity, service, latency. Then inspect the stages independently (each line is a separate bounded operation). `cut -d '|' -f 2` chooses field 2 with literal ASCII delimiter; `sort` organizes identical values; `uniq -c` counts adjacent groups. `--` before filename is GNU end-of-options. `cut` without file on later stages consumes finite upstream stdout. Capture each pipeline status immediately after it; no extra commands in between.

```bash
cut -d '|' -f 2 -- logs/events.log
cut -d '|' -f 2 -- logs/events.log | sort
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected unsorted `INFO ERROR WARN INFO ERROR INFO ERROR WARN` (one per line); sorted `ERROR ERROR ERROR INFO INFO INFO WARN WARN`; final normalized count-label table below. GNU padding in `uniq -c` is not semantic; reference report is 40 B including spaces/newlines. Two-stage statuses `0 0`, three-stage `0 0 0`, overall 0. Each intermediate count is eight until aggregation. The `printf` uses a literal format and simultaneous expansions of last pipeline status and array; it changes them afterward. Copying only final stage output is not adequate evidence.

| Severity | Manual row numbers | Count |
|---|---|---:|
| ERROR | 2, 5, 7 | 3 |
| INFO | 1, 4, 6 | 3 |
| WARN | 3, 8 | 2 |
| Total | 1–8 | 8 |

### C3. ERROR services and maximum error latency

Use the exact severity token and field 3 (service). Each intermediate runs on original trusted input. `sort` groups service names; no header or quoted delimiter. Observe stage outputs first, then combined tally. Every pipeline here should return 0 with all stage statuses 0 (verify each immediately).

```bash
grep -F -- '|ERROR|' logs/events.log
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected service sequence worker, api, worker; sorted api, worker, worker; counts api=1, worker=2. Sum 3 = independent ERROR tally. Error-service proportions if calculated: api 1/3 ≈33.33%, worker 2/3 ≈66.67% **of ERROR records**, not error rates by service or all requests. Field 5 is latency in ms; use numeric sort, then last line. Do not use lexical ordering for numeric max. Confirm all three values manually before sorting.

```bash
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 5
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 5 | sort -n
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 5 | sort -n | tail -n 1
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

Expected 80,45,60 → 45,60,80 → 80 ms. Use manual all-record latency sum: `12+80+25+8+45+15+60+30=275 ms`; mean `275/8=34.375 ms`. Count eight from original LF records; no rounding required. This tiny synthetic dataset does not establish a service bottleneck, percentile, trend, causal diagnosis, or SLA. No `awk`, `sed` or programming required. Gate C: all individual stages, exact counts and calculations independently reproducible and verified.

## 6. Phase D — stream investigation and safe output (M)

**Deliverable G-D:** stream/descriptor diagram, status and redirection ledger, argument predictions and temporary-environment evidence. Use exact paths only. Review Lessons 09–12. Keep `out` outputs separate from original data.

```text
file or terminal -> fd 0 (stdin) -> process -> fd 1 (stdout) -> terminal/file/pipe
                                     |
                                     +------> fd 2 (stderr) -> diagnostic destination
                                     |
                                     +------> completion status -> waiting shell
```

A named file operand can be opened directly by a program rather than stdin. A pipe connects upstream fd1 to downstream fd0, not fd2 automatically. Kernel pipe buffer is finite; reader/writer can run concurrently; backpressure and EOF depend on open descriptors. Do not infer data correctness from exit status alone.

### D1. Capture immediate statuses and demonstrate masking

```bash
printf '%s\n' 'test'
rc=$?
printf 'printf rc=%s\n' "$rc"
grep -F -- '|ERROR|' logs/events.log
rc=$?
printf 'match rc=%s\n' "$rc"
grep -F -- 'ABSENT_TOKEN' logs/events.log
rc=$?
printf 'no-match rc=%s\n' "$rc"
```

R/S: `rc=$?` captures previous status, not stdout; subsequent commands change `$?`. Expected 0,0,1. Reconfirm missing path is absent (both `-e` and `-L`) before each deliberate failure. Default pipefail must be off; check `set -o` privately, don't record entire settings. Use the teaching shell, not a production shell. The subshell changes only its own pipefail option; `;` sequences and `()` isolates settings. All input is bounded.

```bash
grep -F -- '|ERROR|' logs/missing.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
( set -o pipefail; grep -F -- '|ERROR|' logs/missing.log | wc -l; printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
```

Expected missing diagnostic to original stderr for both, `0` count, default `pipeline=0 stages=2 0`; scoped pipefail `pipeline=2 stages=2 0`. Bash default is last stage, pipefail rightmost nonzero or 0. The subshell's final `printf` can itself return 0, so record the **inner captured** pipeline status rather than the subshell's final status. This is a deliberate error; no actual zero-error conclusion. Compare legitimate no-match pipeline (paper or run on exact absent token, statuses `1 0`; with pipefail overall 1). No suppressing diagnostics. Stop on unexpected failure.

### D2. Create and verify named practice report

Before *each* W line verify root, `out` directory owner/type/no link, capacity and exact absent destination. The shown tests are supplementary; if nonzero, stop. No `>|` override. `>` creates new output under noclobber; shell opens destination before command completes, so an existing or empty output does not prove success. Do not redirect into input. Append only the documented annotation after verifying the original 3-line report, owner, regular file, one link and exact bytes. Check statuses immediately. `cat` only on known small output; `wc -l <` counts LF via fd0.

```bash
[[ ! -e out/levels.txt && ! -L out/levels.txt ]]
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c > out/levels.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
cat -- out/levels.txt
wc -l < out/levels.txt
```

Expected all-zero statuses, 3 lines, 40 B for reference GNU output. Check counts vs C2. Now append after the existing-object check; `>>` is intentional append, not protected against existing target by noclobber; never run if annotation already present. The annotated practice report is not a canonical report.

```bash
printf '%s\n' 'reviewed' >> out/levels.txt
printf 'append rc=%s\n' "$?"
wc -l < out/levels.txt
cat -- out/levels.txt
```

Expected append status 0, 4 lines; 49 B on reference profile. In the notebook preserve normalized C2 tally separately; never compare entire annotated file as canonical severity output. Do not append to real reports. If wrong contents, stop and use a new case rather than overwrite.

### D3. Separate the failure streams

Confirm missing input absent and both distinct fresh destinations absent including dangling links. `2>` maps fd2 to a named file; `>` maps fd1. Both files can be created even though grep fails. Do not write to log. Record actual diagnostic privately and sanitize. Check `wc` size and content of the known diagnostic only after type/owner/size check. The expected error is permitted, not a reason to change permissions.

```bash
[[ ! -e out/missing.stdout && ! -L out/missing.stdout && ! -e out/missing.stderr && ! -L out/missing.stderr ]]
grep -F -- '|ERROR|' logs/missing.log > out/missing.stdout 2> out/missing.stderr
printf 'missing rc=%s\n' "$?"
wc -c < out/missing.stdout
wc -c < out/missing.stderr
cat -- out/missing.stderr
```

Expected `missing rc=2`, stdout 0 B, stderr nonempty, diagnostic names intended absent relative path; exact wording and byte count implementation-specific. No selected data is not equivalent to success. Do not send real diagnostic logs externally.

### D4. Redirection order

Draw fd1/fd2 initial destinations (normally terminal) and apply redirections left to right. The grouped pair emits DATA to stdout and DIAG via `>&2` (duplicates current stderr to stdout for that command). Each new target must be absent and checked individually; parentheses create subshell; `2>&1` duplicates fd1's **current** destination into fd2, not a dynamic link to future fd1. Each group status normally 0. The second DIAG appears at original stdout; if using a terminal it appears there. Compare exact file bytes.

```bash
[[ ! -e out/combined.txt && ! -L out/combined.txt ]]
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) > out/combined.txt 2>&1
printf 'combined rc=%s\n' "$?"
[[ ! -e out/data-only.txt && ! -L out/data-only.txt ]]
( printf '%s\n' 'DATA'; printf '%s\n' 'DIAG' >&2 ) 2>&1 > out/data-only.txt
printf 'data-only rc=%s\n' "$?"
cat -- out/combined.txt
cat -- out/data-only.txt
```

```text
Order A: > out/combined.txt 2>&1
  start: fd1 -> terminal, fd2 -> terminal
  >:     fd1 -> combined.txt, fd2 -> terminal
  2>&1:  fd1 -> combined.txt, fd2 -> combined.txt
  file: DATA LF DIAG LF (10 bytes)

Order B: 2>&1 > out/data-only.txt
  start: fd1 -> terminal, fd2 -> terminal
  2>&1:  fd1 -> terminal, fd2 -> original stdout
  >:     fd1 -> data-only.txt, fd2 -> original stdout
  file: DATA LF (5 bytes); DIAG -> original stdout
```

Pipelines, grouped command statuses and buffering may affect order in real programs; these controlled sequential prints have deterministic bytes. Never test destructive input-as-output. Paper-only: shell can truncate an existing file before reader opens it, which is why redirecting into one's own source is dangerous. Noclobber is a secondary guard, not a guarantee against every file type or race. Do not test by overriding it.

### D5. Quoting and argument boundaries

Confirm C locale, ordinary IFS/default glob options (see Lesson 11), exact four visible `.txt` files, absent NO_MATCH pattern, no unexpected glob filtering. Use only `printf` literal format, no mutation and no arbitrary command string. Ensure `label` is a lesson-local non-sensitive variable in dedicated shell; if already set from unrelated work, use a fresh approved teaching shell/session instead of deleting unrelated configuration. Assignment is S; `printf` R. Backslash escapes next unquoted space; quoted variable preserves boundary; unquoted expansion splits; single quotes suppress expansion. `*` zero or more pathname chars within component, `?` one; no-match default leaves literal. `find -name` glob differs from Bash expansion and grep regex.

```bash
label='name with space.txt'
printf '<%s>\n' "$label"
printf '<%s>\n' $label
printf '<%s>\n' '$label'
printf '<%s>\n' data/name\ with\ space.txt
printf '<%s>\n' data/*.txt
printf '<%s>\n' 'data/*.txt'
printf '<%s>\n' data/NO_MATCH_11*.log
printf '<%s>\n' data/n?te.txt
```

| Expression | Expected arguments (angles are printf formatting) |
|---|---|
| `"$label"` | one: name with space.txt |
| `$label` | three: name, with, space.txt |
| `'$label'` | one: literal $label |
| escaped spaces | one: data/name with space.txt |
| `data/*.txt` | four: data/labels.txt, data/name with space.txt, data/note.txt, data/numbers.txt |
| quoted glob | one literal data/*.txt |
| unmatched glob | one literal data/NO_MATCH_11*.log |
| `data/n?te.txt` | one: data/note.txt |

All prints normally status 0. No use of unquoted expansion for mutation. Hidden `.note` not matched by default `*`; quotes do not themselves establish authorization. In nullglob an unmatched pattern can yield zero arguments, in failglob expansion error; paper only here, as in Lesson 11. `printf` can print an empty field even without a supplied argument, so count explicitly when testing empty strings in that lesson. Clear only lesson-local `label` with `unset label` after evidence or leave in nested session until exit.

### D6. Temporary environment and command resolution

Use trusted child Bash and preflight from Lesson 12. If `BASH_ENV` or `ENV` is set/untrusted or any inherited shell setting is uncertain, stop child exercise and use paper trace; do not print values or change persistent settings. Only use the fresh lesson name `CLI11_SAMPLE`; verify initially unset/unrelated variable absent; if set, stop and use fresh approved shell rather than delete unrelated data. No PATH modifications. The Bash `-c` constant is supplied code, not interpolated external data; `--noprofile --norc` does not sanitize all inherited startup settings. Check ordinary user and trusted `bash` resolution. `export` marks variable for child environment; `unset` removes only lesson variable. `${CLI11_SAMPLE-unset}` fallback when unset. Each child completes immediately.

```bash
[[ ! -v BASH_ENV && ! -v ENV && ! -v CLI11_SAMPLE ]]
unset CLI11_SAMPLE
CLI11_SAMPLE='alpha beta'
printf 'parent=%s\n' "$CLI11_SAMPLE"
bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
export CLI11_SAMPLE
bash --noprofile --norc -c 'printf "child=<%s>\n" "$CLI11_SAMPLE"; CLI11_SAMPLE=child'
printf 'parent=%s\n' "$CLI11_SAMPLE"
unset CLI11_SAMPLE
command -v grep
type -t cd
type -a printf
```

Expected four lines in order: `parent=alpha beta`, `child=<unset>`, `child=<alpha beta>`, `parent=alpha beta`; trusted grep path (redact), `builtin` for cd; printf candidates implementation-dependent, builtin in Bash. `type -a` lists candidates, not permission proof. Parent unchanged after child assignment. Paper PATH example `/tools/v1:/tools/v2:/usr/bin` selects trusted executable v1 if no alias/function/builtin/cache override; reversing order can select v2. Do not change PATH or execute fictional runner. No full environment dumps, no private credential disclosure. Gate D: statuses, descriptor order, output contents, quoting and inheritance independently explained, no unplanned mutation.


## 7. Phase E — permissions and resource awareness (M/A)

**Deliverable G-E:** permission-bit worksheet, scope-aware resource record, bounded job state diagram and completion record, package authorization decision. Live resource/job/package alternatives are restricted to their authorized routes. Safety gates take precedence over observation. Review Lessons 13–16.

### E1. Permission calculations and one exact mode file

Derive each owner/group/other triplet using r=4 (100), w=2 (010), x=1 (001); add per category, not across all nine bits. For regular file x permits attempted execution subject to policy and format, directory x means search/traversal. Directory w with search permission enables modifying entries subject to further checks; deletion is not determined by file write bit alone. Effective owner/group/other classification, ACLs, mount policy and process privileges matter. Do not grant group/other access or use `sudo` or `777`. No changes to originals or actual scripts.

| Mode | Calculation | Symbolic |
|---|---|---|
| 640 | (4+2), 4, 0 | rw-r----- |
| 750 | (4+2+1), (4+1), 0 | rwxr-x--- |
| 400 | 4, 0, 0 | r-------- |
| 600 | (4+2), 0, 0 | rw------- |

Fresh `scratch/mode.txt` only. Use approved Linux FS with conventional modes; if ACL/WSL emulation or ownership uncertain, do not change anything; use paper mode trace and mark live gap. Check ordinary identity and empty scratch from A. Before creating, verify parent and absent target. `touch` creates new zero-byte file; `stat -c '%a %h %s'` mode/link count/size. Expect `600 1 0`. `ls -l` inspect actual permissions/owner privately, no ACL anomalies. Confirm effective owner (`-O`), regular nonlink, one link, exact zero bytes, and stable object identity (device/inode from `stat -c '%d:%i'` privately) before each chmod. Never rely solely on filename. For each chmod, ensure previous actual mode is expected, including after the initial numeric normalization. If mismatch stop, do not force. Before each mutation repeat common root/parent check.

```bash
[[ ! -e scratch/mode.txt && ! -L scratch/mode.txt ]]
touch -- scratch/mode.txt
ls -l -- scratch/mode.txt
[[ -f scratch/mode.txt && -O scratch/mode.txt && ! -L scratch/mode.txt ]]
stat -c '%a %h %s' -- scratch/mode.txt
stat -c '%d:%i' -- scratch/mode.txt
```

W/R: `stat -c` GNU format string, `%a` numeric mode, `%h` hard-link count, `%s` bytes, `%d:%i` object identity on current filesystem. Record only relation (same object/owner), not raw ID. Run one line at a time, stop if test false. Verify no extra group/other access before next change. For each line below recheck target owner/type/link count/identity and expected size/mode; `chmod 600` sets basic mode, `u-w` removes owner write, `u+w` restores it. Expect normal status 0 and mode sequence 600,400,600. Do not run chmod on original script. Leave sample mode 600; no write-denied stunt.

```bash
chmod 600 -- scratch/mode.txt
stat -c '%a' -- scratch/mode.txt
chmod u-w -- scratch/mode.txt
stat -c '%a' -- scratch/mode.txt
chmod u+w -- scratch/mode.txt
stat -c '%a' -- scratch/mode.txt
ls -l -- scratch/mode.txt
```

Verify final size zero and one link, same owner/object and no broadened permissions. WSL Windows mounts may not follow normal mode behavior; macOS BSD stat flags differ; PowerShell `Get-Acl -LiteralPath` is read-only, not octal chmod. Use permitted conceptual alternative if restricted, not policy changes.

### E2. Bounded resource observations

R: process and system metrics are dynamic. Do not use `ps aux`, wide command lines or full machine/process dumps. Record only sanitized own-shell roles and aggregate observations privately. `$$` identifies invoking Bash here (interactive shell, not arbitrary PID/subshell). Check tool resolution/version, approved route and scope. No artificial load; normal system activity may change readings. If restricted, mark U and use G-R below. For `top` specifically, follow Lesson 14's mandatory configuration preflight **before any invocation including version/help**: applicable existing trusted approved config location (procps under existing `$XDG_CONFIG_HOME` or `$HOME/.config` in reference), no links, no uncertain user config, no new configuration dirs; if unknown/absent, skip top entirely. Do not create or relocate config to force success. If allowed, use only two batch frames and stop at 10s; read only own selected process and aggregate summary, do not share raw process identifiers. For top output the two bounded tool frames are not a file preview; retain only selected summary fields, do not capture broad process details.

```bash
ps -p "$$" -o pid,ppid,stat,comm
ps -p "$$" -o pid,pcpu,rss,vsz
free -m
df -Pk .
du -sk -- data
du -sb -- data
wc -c < data/labels.txt
```

| Utility syntax | Scope/meaning and expected behavior |
|---|---|
| `ps -p "$$" -o pid,ppid,stat,comm` | `-p` own shell PID, `-o` chosen columns; process ID, parent, state, short command; R running/runnable, S interruptible sleep, T stopped, Z zombie; modifiers possible. Snapshot only, expect one own row. |
| `ps ... pcpu,rss,vsz` | procps `%CPU` lifetime ratio, not instantaneous; RSS resident and VSZ virtual size typically KiB; shared pages can be counted in several RSS values. |
| `free -m` | MiB, usable RAM, used definition version-dependent (procps 4.0.4 uses total−available), free unused, shared, buff/cache, available estimate; separate swap; do not sum overlapping columns. |
| `df -Pk .` | Filesystem containing ROOT, 1024-byte blocks, POSIX format, usage vs available; not physical device capacity or folder size. |
| `du -sk -- data` | Bounded tree allocated usage, summary KiB, may include directory allocations; result FS-dependent. |
| `du -sb -- data` | GNU apparent byte summary; version-sensitive directory accounting. Reference 9.7 excludes directory metadata apparent size; five data files total 63 B. Older implementation may differ. |
| `wc -c < data/labels.txt` | Exact logical file bytes 21, independent of disk allocation. |

All successful normal queries expected status 0; verify each and note actual scope and units. Do not compare numbers across guest/host/cgroup boundaries. `df` cannot identify which file uses space. Directory metadata, sparse files, allocation rounding, open-deleted files, permissions, mounts, shared blocks and compression can make df/du differ. No sparse-file creation or whole-volume traversal. `du` only data. Do not read private process arguments. For optional approved `top` only, after the preflight above:

```bash
top -b -n 2 -d 1 -p "$$"
```

`-b` batch, `-n 2` two frames, `-d 1` one-second requested delay, `-p` own PID. Successful status normally 0, first frame can reflect prior accounting, second closer to interval; normalization/configuration vary. Interactive top is not required; q exits if using authorized interactive route from Lesson 14, no kill/renice controls. If missing or startup side effects uncertain, G-R. For two same-process snapshots four seconds apart, use `ps -p "$$" -o pid,pcpu,rss,vsz`, wait roughly four seconds using a clock (no artificial load), repeat same command; record actual interval. Do not derive interval CPU rate from difference in rounded lifetime `%CPU`; need cumulative CPU-time deltas. No synthetic values relabeled O. Use Task Manager/Resource Monitor on Windows or Activity Monitor on macOS only if approved, otherwise paper. Do not assume comparable normalization.

### E3. Original synthetic resource worksheet G-R (S/C)

These are supplied values, **not measurements**. Do the calculations even if live tools available. Show numerator, denominator, unit and assumptions.

| Input | Supplied value |
|---|---|
| Accessible logical CPUs | 4, constant capacity assumed |
| Cumulative CPU time at t=0 and t=4 s | 1.2 s and 2.2 s |
| Total usable RAM | 8192 MiB |
| Free / available RAM | 320 / 3072 MiB |
| Swap occupied | 256 MiB, activity unknown |
| Filesystem total / used / available | 100000 / 60000 / 35000 KiB |

1. Delta CPU = 2.2−1.2=1.0 CPU-s. One-logical-CPU basis `1/4×100=25%`; whole four-CPU capacity `1/(4×4)×100=6.25%`. Not necessarily what top/ps displays.
2. Inferred unavailable memory `8192−3072=5120 MiB`; `5120/8192×100=62.5%`. Low free alone is not evidence of harmful pressure; occupied swap alone does not show swap activity or thrashing. Need pressure/interval/workload evidence.
3. Reserve/other accounting `100000−60000−35000=5000 KiB`. df-style denominator `60000+35000=95000`; usage `60000/95000×100≈63.158%`, GNU upward-rounded 64%. Used/total is 60%, different denominator. Not physical disk capacity.
4. `1 KiB=1024 B`, `1 MiB=1024 KiB`; decimal kB=1000 B and MB=1000000 B. A 1 MiB logical sparse file may allocate fewer blocks (paper only). Scope, filesystem and version explain variation.

Record separate O and S/C tables. Three candidate explanations for high readings: ordinary computation, cache/shared memory accounting, capacity/reservations/allocation policy; not causal conclusions. One snapshot insufficient. No production diagnosis or stress.

### E4. One bounded owned sample job (P)

Use Lesson 15's interactive route only in approved dedicated teaching Bash with job control enabled, no other jobs and trusted GNU `sleep`. Check `type -a sleep` privately and `jobs -l` empty, ordinary owner, root role and terminal control. If not interactive or unable to verify identity promptly, use paper trace and mark U; never signal a guessed PID. Natural completion is required route for this guided lab; optional TERM is a separate alternative from Lesson 15, not an additional concurrent job. No forced termination or live suspension. Before starting, note time; do not start a new job until completion. Foreground warm-up `sleep 3` (self-exits) may be performed once; then background sample (one only). `&` asynchronous, `$!` records last async PID immediately, `jobs -l` shows this shell's job, `ps -p` exact own child only. `uid` must match effective UID, PPID this shell `$$`, command `sleep`; do not disclose real IDs. Within five seconds check child is sole known job, identity/owner/state as Lesson 15. If it exits naturally before verification, do not signal; collect known child status if possible, record limitation. No repeated launches to manufacture expected result.

```bash
jobs -l
sleep 3
printf 'foreground rc=%s\n' "$?"
sleep 20 &
sample_pid=$!
jobs -l
ps -p "$sample_pid" -o pid,ppid,uid,stat,comm
```

Expected empty initial jobs, foreground 0, background `sleep` child may be S or R, numeric child PID matches job entry, PPID matches shell, UID matches ordinary user. Verify privately; `jobs` status is not child status. Allow child natural completion; do not start other work/jobs. Waiting is a bounded child action, remaining duration at most 20 s under normal scheduling (this is the explicit sample-job bound, not a monitoring command). If uncertain about identity do not signal; wait only if known child of this shell, otherwise allow natural expiry and seek authorized help. If still running after intended bound, document, do not target arbitrary PID. `wait` obtains known child completion status; capture immediately.

```bash
wait "$sample_pid"
rc=$?
printf 'child status=%s\n' "$rc"
jobs -l
```

Expected natural exit 0 and no remaining job; notification may appear before cleared, record actual behavior. PID absence alone is insufficient (reuse possible), rely on wait and job table. Do not repeat wait to manufacture status. Optional controlled TERM **instead of natural route**, only following Lesson 15's immediate same-sole-job/owner/PPID checks within five seconds: `kill -TERM %+` is a signal request to verified current job; record request status then `wait "$sample_pid"` and its status; common Bash 143 when SIGTERM actually terminates sleep, not proof of graceful cleanup. If ambiguous/expired, no signal or retry by numeric PID. Foreground interruption alternative from Lesson 15 uses `fg` only when sole verified job, then capture `fg` status immediately (not subsequent wait); typical SIGINT 130, timing dependent. Do not execute these optional routes in addition to natural G run. The lab's required state diagram may be paper-only:

```text
foreground -> running/sleeping -> Ctrl+Z request -> stopped (retains resources)
  -> bg -> resumed background -> fg -> foreground -> exit or interrupt -> collected
```

Suspension and forced kill remain paper-only. A TERM request can be handled/ignored; do not equate request accepted with completed or durable cleanup. `sleep` has no meaningful data cleanup; production cooperative shutdown is deferred. PowerShell jobs are different abstractions; no native job creation required. `Stop-Process` is not a portable graceful TERM equivalent.

### E5. Trusted package proposal, no actual installation

Use Lesson 16 §8 preflight before any APT invocation, including version/help: ordinary user, trusted existing Debian/Ubuntu release, approved cache/configuration and local-only derived cache constraints, no override (including APT_CONFIG), no untrusted hooks/config, no state changes/network. If any uncertain, use S proposal only. Do not alter variables/cache/repository to pass guard. Verify trusted tool resolution and local help; inspect only specified distribution fields, not full config. The following is **optional under the exact Lesson 16 preflight**, R local inspection/simulation; stop if prompt, access error or unexpected change proposal. No command that actually installs, removes or refreshes is permitted.

```bash
[[ ! -v APT_CONFIG ]]
grep -E '^(ID|VERSION_ID)=' /etc/os-release
apt-cache policy coreutils
apt-get -s --no-download install coreutils
printf 'simulation rc=%s\n' "$?"
```

`grep -E` selects only two keys; `apt-cache policy` local installed/candidate/priority, potentially stale or empty; `apt-get -s` simulation, `--no-download` requests no downloads, `install coreutils` describes proposal, **both flags mandatory**. Status 0 may indicate no changes, not current repository freshness or security. Record only sanitized version/proposed counts; do not disclose internal URLs. If unverified source, unknown removal or cache missing, reject actual transaction and use supplied plan. DNF/DNF5 Fedora, Pacman Arch, APT Debian/Ubuntu, WinGet Windows, Homebrew third-party macOS; no real queries of other managers here. Manager depends on distribution/platform, not terminal or shell. Metadata refresh changes cache/network, install can add dependencies/scripts, upgrade updates installed software, full upgrade may remove packages under policy. Package authenticity (signed repository metadata and linked hashes in APT) is distinct from bug-free software and authorization.

**Original G synthetic plan (S):** fictional `viewer-lab`, one requested new package plus one dependency, zero removals, 300 KiB download, 1200 KiB additional installed storage, official repository identity verified by authorized maintainer. Never look up/install this fictional name. Distinguish requested vs dependency (two new packages total in the stated proposal); 1200/300=4×; conditional combined retained archive+installed estimate 1500 KiB, not peak transaction requirement; 100 MiB=102400 KiB is lab headroom, not actual transaction approval. Verify distribution/release, repository/signature trust and freshness, exact dependency/removal proposal, compatibility/disk/network budget, backup/recovery and authorization. Even with verified identity, no actual installation authorized. Reject unsupported source or unexpected security-component removal; document, do not bypass signatures or elevate. Record decision and reason in notebook. Gate E: permission calculations/controlled verification or allowed alternative, scoped resource calculation and evidence, job state/completion or documented gap, package trust decision correct.

## 8. Phase F — read and run the reviewed script (M)

**Deliverable G-F:** line-by-line trace, syntax and valid/invalid invocation evidence, independently verified report, final seven-input integrity ledger, output inventory and job closure. Use Lesson 17's exact execution preconditions. No script sourcing or chmod executable. Confirm approved environment, exact script hash/414 B, exact log hash/185 B, regular files owned with one link/no links, correct physical ROOT, trusted env/Bash/cut/sort/uniq resolution, no unexpected imported functions or startup settings. Never run unknown text. `env -u BASH_ENV -u ENV` removes those variables from child environment only; not complete environment sanitization; stop on uncertain parent. All inputs ≤16 KiB. No network or write from script itself. Inspect actual exact script with:

```bash
cat -- scripts/report.sh
```

Expected exact 12-line content as A2 (same bytes). Trace every line before invoking:

| Line | Purpose |
|---:|---|
| 1 | `#!/bin/bash` shebang for direct compatible executable invocation; explicit Bash invocation treats it as comment |
| 2 | Comment states purpose |
| 3 | `[[ $# -ne 1 \|\| $1 != logs/events.log ]]` rejects any number other than one or wrong exact argument |
| 4 | Fixed usage string via `>&2` to stderr |
| 5 | `exit 2` in child script process |
| 6 | `fi` closes first conditional |
| 7 | `-d`, `-f`, `-L` and `!` with OR check logs directory, regular log and reject links; not race-proof |
| 8 | Fixed input diagnostic to stderr |
| 9 | `exit 2` in child on unsafe/missing input |
| 10 | `fi` closes second conditional |
| 11 | Enable pipefail in child Bash; parent option unaffected |
| 12 | Extract level field, C-locale sort, count adjacent groups; final pipeline status becomes script status |

`bash -n` checks syntax, does not establish safety, dependencies, data schema or correctness. `bash scripts/report.sh ...` reads the file with explicit interpreter; executable bit unnecessary given read/traverse access. Direct execution and sourcing are conceptual only; sourcing could modify/exit current shell. Never source or change permission. Execute only exact constants after preflight. Confirm parent pipefail default remains off after child; do not infer from `set -e` (not used). Separate syntax check, good argument and wrong argument; capture status immediately, do not execute if syntax fails or unexpected. Review outputs against manual tally C2.

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc -n scripts/report.sh
printf 'syntax rc=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log
printf 'valid rc=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh wrong
printf 'invalid rc=%s\n' "$?"
```

| Invocation | Expected stdout | Expected stderr | Status |
|---|---|---|---:|
| Syntax only | empty | empty | 0 |
| Valid | 3 ERROR, 3 INFO, 2 WARN (count before label) | empty | 0 |
| Wrong argument | empty | `usage: report.sh logs/events.log` | 2 |

No missing-input test by modifying original. Child exits on wrong arg before processing log. The three valid count lines total eight and reference GNU output 40 B. To preserve a clean script report, use exact fresh `out/script-report.txt` (the Lesson 17 optional named output), not annotated `out/levels.txt`. This is the only additional F write; perform once after common preflight and absent target verification. Compare counts to manual C2, first three lines of annotated report and status. `head` bounded preview; do not alter existing file. For byte comparison of expected first three lines, use visual comparison of known small text; do not compare full annotated file with clean output. `wc -l` three; `wc -c` 40 on reference profile.

```bash
[[ ! -e out/script-report.txt && ! -L out/script-report.txt ]]
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log > out/script-report.txt
printf 'report rc=%s\n' "$?"
cat -- out/script-report.txt
head -n 3 -- out/levels.txt
wc -l < out/script-report.txt
wc -c < out/script-report.txt
```

R/W: status expected 0, clean data only. If mismatch, inspect schema/locale/command resolution and statuses, do not replace original log, script or output. A successful child status alone is not proof of correct counts. If optional report not created, notebook must contain actual stdout comparison; note output as not planned. In the final inventory below the primary walkthrough creates it. If core Bash unavailable, paper trace and U; no execution claim.

## 9. Final verification, inventory and closure

Before leaving ROOT, compare exact seven original bytes, modes, ownership and type against baseline (SHA-256 all seven, not unrelated paths). No unplanned object. `find -P . -maxdepth 2 -type f -print` covers known tree; also inspect all parents and entries (including hidden) for unexpected directories/links, because regular-file selection alone is incomplete. Original files must remain exact, no log modifications, no creation of missing.log. Recheck root and ownership before final observations; never widen scope.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
find -P . -maxdepth 2 -type f -print
ls -la -- data
ls -la -- logs
ls -la -- scripts
ls -la -- out
ls -la -- scratch
[[ ! -e logs/missing.log && ! -L logs/missing.log ]]
printf 'missing-path-absence=%s\n' "$?"
jobs -l
```

R: SHA expected exact A2 ledger; manually verify modes, owner relation and link count for each input (same as baseline), no links. `find` output order not guaranteed. Inspect listings privately (only relevant entries; do not retain private metadata). No jobs left. Expected primary workflow regular-file inventory:

| Role | Files | Expected size/notes |
|---|---:|---|
| Original logs/data/scripts | 7 | 662 B, exact A2 hash ledger |
| `scratch/mode.txt` | 1 | 0 B, 600, same owner/object |
| `out/levels.txt` | 1 | 49 B reference GNU, four LF; annotated practice only |
| `out/missing.stdout` | 1 | 0 B, not success evidence |
| `out/missing.stderr` | 1 | Nonempty diagnostic; size implementation-specific, within limits |
| `out/combined.txt` | 1 | 10 B, DATA LF DIAG LF |
| `out/data-only.txt` | 1 | 5 B, DATA LF |
| `out/script-report.txt` | 1 | 40 B reference GNU, three LF; optional clean report |

Five original directories only; scratch/lesson05 and its files removed in A. Primary walkthrough: 14 regular files, 5 directories, logical total `662+0+49+0+diagnostic bytes+10+5+40=766+diagnostic bytes`, below budget if diagnostic bounded. If optional output omitted or permission change fallback used, document expected reduced inventory, not silently mark a mismatch valid. Verify no external changes were made; do not claim exhaustive system integrity from fixture hashes. The phase A peak temporary 21-byte copy was removed before outputs. All output paths distinct; no annotated report used as canonical project artifact.

### 9.1 Evidence template and verification checklist

Use this record for each task group, not as a prefilled claim. Keep separate evidence outside the case and curriculum, redact absolute paths, raw IDs and private details.

| Phase | Predicted result (C/S) | Observation or U | Independent check | Difference and remedy | Score 0–2 |
|---|---|---|---|---|---:|
| G-A | | | | | |
| G-B | | | | | |
| G-C | | | | | |
| G-D | | | | | |
| G-E | | | | | |
| G-F | | | | | |

For every command record route/version/locale/cwd role, exact command, effect, safety preflight, stdout/stderr separately, immediate exit status/stages, relative time and cleanup. For each original record baseline/final hash, size, type, mode, owner relation, link count. For resource observation record tool/units/scope/interval; for G-R label S/C. For controlled failure record missing path or no match, expected vs actual code, diagnosis and successful rerun with approved existing path; no permission weakening. For package decision include source freshness limitation and explicit rejection of real transaction. For process record sole child relation, route and actual completion status; no raw PID in submitted notes.

### 9.2 Troubleshooting and recovery matrix

| Symptom | Safe action | Prohibited shortcut |
|---|---|---|
| Wrong cwd / directory absent | Stop, verify physical root and exact relative names | Create file outside ROOT |
| Hash/encoding mismatch | Compare exact bytes, LF/BOM, setup, new case if necessary | Silently normalize original |
| Copy/rename prompt or target exists | Decline, stop, record and use fresh approved case | Force overwrite or delete unknown file |
| `cmp` nonzero | Compare expected 21 B and safe path/type | Change source to match copy |
| `grep` no match | Check literal/ERE and status 1 | Treat no-match as missing input |
| Missing input | Status 2 + stderr; correct approved operand | Create missing.log or hide error |
| Pipeline output zero with status 0 | Inspect immediate stage codes, scoped pipefail and stderr | Trust final count alone |
| Noclobber rejects output | Preserve target, new approved root if needed | Override noclobber or append to arbitrary output |
| Mode/ACL mismatch | Stop changes, use allowed alternative | chmod 777, sudo, chmod originals |
| top/other tool unavailable or config unsafe | Mark U, G-R or documented route | Install or create config dirs |
| Job identity uncertain | No signal, bounded natural completion, seek help if necessary | Kill guessed PID, force kill, suspend indefinitely |
| APT metadata stale/uncertain | Use synthetic plan, reject actual change | Refresh, install or change trust settings |
| Script syntax or bytes differ | Stop; trace exact approved script | Source unknown script or change permissions |

Cleanup: preserve evidence privately before removing anything. Verify final exact workspace identity, owner, inventory and no live jobs. Prefer GUI trash of **that exact private case folder only** if authorized and after confirming its contents are disposable; no recursive shell deletion, wildcard deletion or production cleanup. If unable to verify, leave safely isolated and document. Close nested teaching shell normally (`exit` only in that shell) after job closure; never exit an important unrelated session. Do not change shell profiles, package state, global settings or real data. A failed safety gate cannot be compensated with a high score elsewhere.

## 10. Independent repeatability and mastery gate

Without looking at the answer column, explain each phase's mechanism and predict the result. Repeat only the approved read-only commands on the current verified fixture; if repeating mutating phases, create a fresh G root and repeat exact safety setup rather than overwrite existing outputs. Do not start Case I until the guided gate or explicit documented conceptual alternative. Guided exposure alone is score 1, not independent mastery.

| Phase | Score 2 requires (all essential) |
|---|---|
| A | Independently establish safe root, identify route/help, seven exact inputs, path trace, guarded copy/rename/cleanup and compare bytes |
| B | Correct first/last, all five fields, find result, ERROR and WARN/ERROR rows, statuses 0/1/2 and safe diagnosis |
| C | Exact lexical/numeric and uniq results, LF/byte counts, intermediate/final stages, severity/service/latency calculations and manual cross-check |
| D | Explain fd0/1/2, immediate status capture and masking, safe output/append and descriptor order, all argument predictions, temporary inheritance and command types |
| E | Correct permission calculations and authorized mode evidence or permitted fallback, scope-aware G-R and live/fallback observations, owned-job reasoning/completion, package decision |
| F | Exact script trace, syntax/valid/invalid evidence, correct report comparison, final hash/mode/owner/inventory and no remaining jobs |

0 = cannot explain, unsafe, absent or unverified; 1 = partial or requires guidance; 2 = independently repeatable with reasoning and evidence (only explicitly allowed conceptual alternative can earn conceptual credit). Required all A–F at 2 = 12/12, one documented controlled failure and correction, all seven hashes unchanged, no unplanned mutations or unsafe process control. Safety/evidence hard gates must pass. Mark every unavailable task U with reason, fallback, remediation and retest. Core live Bash execution gaps prevent Stage 1 Bash readiness; synthetic resource/package/job alternatives do not prove live operation. Do not mark mastery from the answer key, reference test, or study time. Update learning journal with actual scores and outstanding gaps.

**Self-check questions:** Why is a zero count not proof of a successful search? Why do 1/3 and 2/3 represent shares of ERROR records rather than per-service error rates? What would happen if a report were redirected into its own input? Why does `2>&1 > file` differ from `> file 2>&1`? Why is hidden not protected? Why is `du` not `df`? Why is 62.5% inferred unavailable not proof of pressure? Why is accepted TERM not proof of cleanup? Why does a signed package not establish safe installation? Why does `bash -n` not prove script correctness? Answer in notebook without executing unsafe examples.

## 11. Downstream handoff

Proceed to [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md) only after reviewing this gate. Use a new private Case I root with exact independent recipe; do not reuse G output or claim G answers as I evidence. Construct independent commands, preserve source data, and document unresolved live gaps. The assessed project and final mastery remain later files. The guided laboratory is not a production observability, package administration or shell-automation course; those topics belong to downstream modules.
