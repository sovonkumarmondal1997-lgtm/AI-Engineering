# Independent Laboratory — Practice and Evidence (Case I)

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Labs/02-independent-practice-and-evidence.md`  
**Version:** 1.0

[Module orientation](../README.md) · [Learning journal](../learning-notes.md) · [Laboratory orientation](README.md) · [Guided laboratory](01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) · [Project orientation](../Projects/README.md)

> **Mandatory boundary:** ordinary-user learning, only small fictional fixtures in a fresh approved private local workspace. No production or personal logs, arbitrary scripts, elevated privilege, host mounts, shared folders, unbounded search, resource stress or actual package transaction. The directory is not a security sandbox. Stop if the environment or object identity is uncertain.

## 1. Purpose, prerequisites and independence contract

A fictional ingest pipeline emitted a new event log, Case I. Your assignment is to determine its severity distribution and which services emitted the ERROR records, while producing a reproducible investigation record and protecting the input bytes. This is a transfer exercise: the data differs from Case G, but the engineering principles do not. The log is not evidence of a real outage, an actual application or a service-level objective.

Entry requirement: guided phases A–F at mastery level 2, or the equivalent conceptual gate with explicitly documented live gaps. Review the 17 theoretical lessons as needed. Reserve 2–3 focused hours; split into sessions if needed. This is not a command timeout. Each ordinary foreground command has the 10-second stop rule; optional pager 30 seconds; sample process naturally exits within 30 seconds. Use the orientation's 5–8 hour overall laboratory budget.

### 1.1 Outcomes and deliverables

| Task | Required independent evidence | Prerequisite lessons |
|---|---|---|
| I1 | Environment and physical root, seven verified hashes, inventory, path predictions, one unfamiliar option explained from local help | 01–04 |
| I2 | Exact copy/rename/compare/removal sequence; preserved source and empty scratch after cleanup | 05 |
| I3 | First/last records, bounded search, literal and ERE results, statuses, independently verified sort/uniq/counts | 06–09 |
| I4 | Two constructed pipelines, intermediate outputs, frequencies and proportions, stream/failure trace, named outputs | 08–10 |
| I5 | Argument predictions, export trace, two command types, mode worksheet and safe sample mode verification or permitted fallback | 11–13 |
| I6 | Scope-aware resource interpretation, I-R arithmetic, job lifecycle and identity trace, optional owned natural completion | 14–15 |
| I7 | Package authorization decision, script line trace, syntax and good/bad execution evidence, final integrity and no remaining jobs | 16–17 |

M = mandatory mastery; A = awareness; D = deferred. All seven essential tasks must achieve level 2; optional observations may use only their approved fallback. A conceptual answer cannot replace required live Bash skills for Stage 1 readiness. Do not mistake instructor reference results for your observations.

### 1.2 Workflow and answer-key discipline

```text
Fresh Case I -> verify root / seven inputs -> predict independently
  -> execute one bounded stage -> capture stdout / stderr / status
  -> compare with independent manual calculation -> explain discrepancy
  -> verify intermediate and final output -> re-hash originals
  -> assess all seven tasks -> remediate -> project readiness decision
```

Read tasks 1–7 and write your predictions before opening the answer card in section 12. The fixture setup and hash ledger are available immediately because input verification is a safety requirement. Do not copy Case G command sequences or its output counts. Construct each analytical command yourself, consult the named lesson or local help if necessary, then compare your attempt with the reference. Safety-critical syntax and exact write targets are supplied even in independent practice; you must not improvise destructive operations. If you need a reference solution, mark the attempt level 1 and repeat independently in a fresh Case I workspace (do not overwrite outputs). No new curriculum files are required: use your existing private notebook or a small sanitized Markdown journal outside the curriculum tree; any workspace evidence file must be predeclared, counted and included in the budget.

## 2. Environment, safety and command conventions

Primary environment: existing native Linux, or approved existing WSL 2 Linux home or VM local filesystem; interactive GNU Bash 5.x, GNU Coreutils, GNU grep, GNU Findutils and procps-ng. Reference profile Debian GNU/Linux 13, Bash 5.2.37, Coreutils 9.7, grep 3.11, Findutils 4.10.0, procps-ng 4.0.4. These are reference versions, not instructions to install software. Use GNU diffutils `cmp`. Windows PowerShell 5.1/7 and macOS BSD-derived tools have different option and object/stream semantics. Use the orientation's permitted read-only alternatives and paper traces; do not transplant GNU options. See Lessons 02–03 for route selection, 14–17 for refined preflights.

| Bound | Required action |
|---|---|
| Identity and storage | Nonroot ordinary account; fresh private local owned root, no links/junctions, unexpected mounts, other writers or external data. |
| Size and inventory | ≤64 files, each ≤16 KiB, total ≤2 MiB logical bytes; include outputs; at least 100 MiB (102400 KiB) available before setup and writes. |
| Scope | No more than 3 levels of traversal; only exact known tiny tree; ≤20 lines per preview; no arbitrary binary or control bytes. |
| Duration | One command or bounded pipeline at a time; stop ordinary foreground observation at 10 s; no infinite follow or load generation. |
| Processes | Dedicated interactive shell, no other jobs; optional one owned `sleep 20` natural exit. No signaling required here; paper trace for suspend/resume. |
| Mutations | Only declared scratch and out targets; no elevation, wildcard removal, recursive/forced removal, system files, package refresh/install, profiles or PATH changes. |
| Privacy | Do not log full paths, IDs, host names, env, process args, private configuration, real logs or diagnostics containing secrets. Redact only personal fields, not result semantics. |

R = read-only investigation (access timestamps/caches may change); S = teaching-session state; W = named workspace write; P = bounded owned process. All Bash examples below inherit the primary profile, physical ROOT as working directory unless stated, ordinary privileges, C locale, trusted command resolution and known ASCII/LF input. Do not paste a whole block without checking each step. `$` in `$?`, `$$`, `$ROOT` is executable syntax, not a prompt. `--` ends options for the documented GNU utilities, not for all commands. Every W/P action requires a fresh successful safety check. Expect 0 for successful ordinary commands unless stated otherwise; capture immediately when relevant. If status, output or scope is unexpected, stop and investigate; do not continue a chain of writes.

### 2.1 Reusable checkpoint (before each write)

Use the orientation's setup; verify physical root, effective account, available space, actual parents, exact input and destination. Existing targets must be inspected with `ls -ld --` and GNU `stat`; confirm intended regular file, owner, single link, no symlink, known content. Inspect each path component, not just its final name. For a fresh target, verify both `! -e` and `! -L`; an existing dangling link is not absent. For every output in `out/`, ensure `out` is the known private directory. Recheck after each operation and before the next. Manual preconditions are required; the following test is not a general race-proof security mechanism.

```bash
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" ]]
pwd -P
id -u
df -Pk .
ls -ld -- logs data out scratch scripts
```

R: `[[ ]]` is Bash conditional; `-n` checks nonempty; command substitution captures physical path; `&&` requires both predicates. Status 0 for the first check, nonzero means stop. `id -u` displays effective UID privately (not 0); `df -Pk .` gives filesystem blocks of 1024 bytes, verify available ≥102400; `ls -ld` inspects directory objects rather than listing contents. Reject unexpected owner, mode, link, mounts or insufficient space. Do not record raw IDs or absolute paths. Do not rely on `noclobber` alone; no `>|`, no input-as-output, no permission changes on originals. If target already exists, preserve it and use a new fresh case, not an overwrite. For repeatable investigations, fresh case is the reset mechanism.

### 2.2 Evidence protocol

| Label | Meaning |
|---|---|
| O | Your actual observed output or measurement |
| D | Documented utility behavior |
| C | Independent calculation |
| S | Supplied fictional data, resource example or paper trace |
| V | Author/reference execution test, not learner observation |
| I | Inference or hypothesis, not a proven root cause |
| U | Unavailable or not performed, with explanation and next action |

Case I is the dataset, not evidence label I. Use exact commands and separate fields for stdout, stderr and status; a screenshot alone is insufficient. Predict and record intermediate output and check independently. For two pipeline status observations, immediately execute `printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"` as the next command, without an intervening assignment or inspection. The two expansions occur before printf changes status. A successful last stage does not prove earlier stages succeeded. Diagnostic text may differ between versions; sanitize private paths only. Do not present synthetic resource values as live measurements.

## 3. Task I1 — establish a new workspace and verify input identity

Start a trusted dedicated Bash session using the orientation setup, after confirming the ordinary-user approved home filesystem and ≥102400 KiB available. Do not reuse G, an old I case, or an existing directory. Do not launch a noninteractive Bash with untrusted `BASH_ENV` or imported shell functions. Stop if uncertain. The common setup below is inherited, not a new administrative task. Review each line separately.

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
unset CDPATH
umask 077
```

W/S/R: `mktemp -d` creates a unique private directory; check nonempty success before `ls` and `cd`. `ROOT` stores verified physical path; `export` makes C locale available to children; `set -o noclobber` rejects ordinary regular-file replacement by `>`; default `pipefail` off for later comparison; `shopt -u` disables listed glob options; `unset CDPATH` avoids alternate directory lookup; `umask 077` restricts new objects (verify actual modes). No persistent changes. Check trusted default IFS and unset/unset-like GLOBIGNORE (do not print values; use orientation). Use a separate shell if inherited settings differ; do not blindly change real user configuration. Check file/dir owner and mode before setup. The workspace is empty, with approved local storage; only the recipe below writes the original data, once.

### 3.1 Exact Case I setup and baseline

Run only in a fresh, verified root designated I.

```bash
mkdir -- logs data out scratch scripts
cat <<'CLI11_EOF' > 'logs/events.log'
10:00|WARN|ingest|429|14
10:01|INFO|ingest|200|6
10:02|ERROR|parse|500|23
10:03|INFO|store|200|10
10:04|ERROR|store|503|41
10:05|INFO|parse|200|9
10:06|WARN|parse|429|17
CLI11_EOF
cat <<'CLI11_EOF' > 'data/numbers.txt'
3
12
3
2
12
CLI11_EOF
cat <<'CLI11_EOF' > 'data/labels.txt'
parse
store
parse
ingest
ingest
CLI11_EOF
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
cat <<'CLI11_EOF' > 'data/note.txt'
case I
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
| `logs/events.log` | 170 | `447a5453080eced626b79c30d435b05d1fb9c71f05e332694c66426ee3e65540` |
| `data/numbers.txt` | 12 | `f31f86615716ef34664bfefec478a072340e5f8475db3f3d4e62580248b92f34` |
| `data/labels.txt` | 32 | `82a57227c72bddc4494f60a78dd2b699271847868755f4ebfa12ebd7594882db` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `233d977650adf4eb8fd587776708d3b32e075a4f6e5e6eb029a311f5ba1020f2` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Recipe W: `mkdir --` creates the five known fresh directories; quoted here-document delimiter prevents expansion of text; `cat` copies the literal text through stdout and `>` creates each exact new file. The final LF is significant; the script is inert until task 7. Verify each absent destination and parent; stop on failure, do not recreate into a partial tree. Baseline: seven regular files, five directories beneath ROOT, 661 logical content bytes; source modes normally 600 and directory modes 700 under reference assumptions. File sizes and hashes are exact independent checks; ownership and mode must also be inspected locally. No executing or sourcing script during setup.

Construct a bounded inventory using known paths and/or GNU find with `-P`, explicit `.` and `-maxdepth 3`; use `ls -la -- data` for the hidden file. Verify no unexpected object type or link and no extras, including hidden entries. Use the exact path list for the hash check (repeat at end of tasks 2, 4 and 7 as directed):

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

R: `sha256sum` computes digest of each named regular input; `--` separates options; quotes preserve the space-containing operand. Match every digest and byte count against the ledger; `wc -c <` on each named file gives exact logical bytes; do not infer hashes from size or time. A mismatch is a stop, not a reason to edit the expected ledger. Record original ownership/mode and inventory in private journal, no raw account details. Inspect `command -v` and `type` for a trusted utility and read its documented option using `help` for builtin or `--help`/local manual for external tool. Do not execute unfamiliar commands or collect entire help output; select only relevant option in private reading. Record option, meaning and applicable implementation.

Navigation challenge: predict path for `data/name with space.txt` from ROOT and from ROOT/data, then reach data with relative path, logs using an absolute path built from quoted `$ROOT`, and return to ROOT. Inspect directories first; use `pwd -P` at each stage, no mutation until back at ROOT. Explain why `../logs/events.log` works from data in this known link-free tree and why it differs from `logs/events.log` from ROOT. Use root-relative labels in journal. Gate I1: seven matches, exact baseline, path reasoning and documentation evidence; if setup not valid, no later execution.

## 4. Task I2 — safe filesystem operations with a space-containing name

Plan before executing: copy only `data/name with space.txt` into fresh `scratch/independent/copied name.txt`; rename to `scratch/independent/renamed.txt`; compare to original, remove only named verified copy, then empty directory. Both original and copied data are small; no mutation to source. Predict before/after tree, content and status. Use the exact safety-critical sequence below one line at a time, with checkpoint repeated before each W step. No wildcard, no recursive deletion. `rm -i` confirmation is not automatic authorization; read exact prompt and confirm only if object verified.

| Step | Syntax and operational effect | Check before proceeding |
|---|---|---|
| Create | `mkdir -- scratch/independent` (W; new directory, no `-p`) | Parent owned/no links; new path absent; confirm created directory privately. |
| Copy | `cp -i -- 'data/name with space.txt' 'scratch/independent/copied name.txt'` (W; `-i` prompt on replacement) | Source verified and destination absent including link. Unexpected prompt: decline and stop. Compare copied bytes. |
| Rename | `mv -i -- 'scratch/independent/copied name.txt' scratch/independent/renamed.txt` (W; `-i` prompt on replacement) | Source is exact copied regular file; destination absent. Old name absent, new name present; compare. |
| Compare | `cmp -- 'data/name with space.txt' scratch/independent/renamed.txt` (R; byte comparison) | Expect empty stdout/stderr, status 0; 1 differs, greater than 1 error. Do not delete if not identical. |
| Remove | `rm -i -- scratch/independent/renamed.txt` (W; interactive exact-target removal) | Recheck owner, one link, expected bytes, parent, no link; answer yes only to correct prompt. Inspect absence. |
| Remove directory | `rmdir -- scratch/independent` (W; empty directory only) | Confirm empty, including hidden entries. If nonempty, stop; never escalate to recursive deletion. |

Use `ls -ld --` for each existing target and `[[ ! -e ... && ! -L ... ]]` with the literal named operand for missing-target checks (ellipsis here is notation, not executable). `stat -c '%u %h %a %s' --` with exact target reports owner UID, hard-link count, numeric mode, bytes; compare privately to `id -u`; report owner matches, link count 1, mode, size. `cmp` success and hash identity are separate checks; source timestamps may change on reads. `-i` can decline and still return 0; verify actual filesystem result. If unexpected file exists, stop without deleting. Record each before/after inventory. Re-hash all seven originals. Final scratch empty, no copied file retained. Gate I2: show preserved source hash, verified removal, no extra objects; no repeated `rm` if already absent.

## 5. Task I3 — inspect, discover and transform the new log

Work only from verified ROOT. Use local help and lessons rather than the guided lab's commands. Before each group predict result and statuses on paper. The source recipe is the manual reference; do not open section 12 until you have written predictions and your own results.

### 5.1 Inspection and matching (R)

| Required operation | Construct a command using | Verification |
|---|---|---|
| First and last two log records | `head -n`, `tail -n` with exact filename | Compare timestamps and full lines against original text. |
| Find `.log` files | GNU `find -P`, start `logs`, `-maxdepth 2`, `-type f`, `-name`, `-print` | Quote pattern, predict path(s), record status separately from match count. |
| Literal ERROR selection | GNU `grep -F`, `-n`, quoted `\|ERROR\|` as literal vertical-bar-delimited field (do not include escaping backslashes in fixed string) | Exact selected lines, line numbers and manually counted services. |
| WARN or ERROR pattern | GNU `grep -E`, `-n`, anchored timestamp and severity alternation, literal pipe delimiters | Predict exact matching line numbers, explain ERE grouping/alternation/repetition. |
| Three status cases | Fixed search for `\|ERROR\|`, `ABSENT_TOKEN`, same fixed search on confirmed absent `logs/missing.log` | Record stdout, stderr and immediate GNU grep status. Never create missing file. |

`-n` supplies line numbers in grep; in head/tail selects count. `-F` is fixed string, `-E` extended regex; quote patterns to prevent shell expansion. The table's escaped pipes are Markdown display syntax; the literal fixed pattern is exactly `|ERROR|`. `-P` before starting path prevents following symlink targets (still reject any unexpected link); `-maxdepth 2` bounds descent, `-name` tests basename glob, `-print` emits selected paths. Scope: 7 trusted records, 1 known log; no recursive grep, no unknown text or other directories. Capture `printf 'rc=%s\n' "$?"` immediately after status exercises. Expected GNU conventions: 0 selected, 1 none, 2 ordinary error. Check absence including dangling link before missing-path test. This is an intentionally controlled failure, not a request to repair or create that file.

### 5.2 Transform and count (R)

Write predictions for all of the following. Build your own command with exact source operands and options from lesson 08. Explain each option in your journal. `sort` uses C-locale lexical comparison, `-n` numeric, `-r` reverse; `uniq` groups adjacent equal lines, `-c` counts group members; `cut -d '|' -f N` selects field N of this simple delimited schema; `wc -l` counts LF, `-c` bytes, `-w` words, `-m` characters. Use finite named input or `<` with known file. No transformations rewrite sources.

| Input | Required results to predict and observe | Independent verification |
|---|---|---|
| `data/numbers.txt` | Lexical, numeric and reverse numeric sequences, adjacent `uniq`, sorted `uniq -c` | Compare digits by character vs integer value; manually count repeated numbers. |
| `data/labels.txt` | Adjacent `uniq`, sorted global counts, word and LF counts | Tally each label independently, sum frequencies. |
| `logs/events.log` | Severity field, service field, last latency field, LF and byte counts | Inspect all five fields per record, count 7 records manually, sum latency and maximum ERROR latency. |
| `data/numbers.txt` | Byte, LF and character counts | Sum digit bytes + one LF per record. ASCII LF assumption. |

Schema: timestamp | level | service | status | latency_ms. No header or quoted/multiline fields; exactly five fields per record. Reject malformed input. `cut` is not a CSV parser; `wc -l` is not universally a count of logical records. A file containing `abc` without LF has 3 bytes and 0 LF. Unicode characters may occupy more than one byte; use appropriate locale and tool version; no Unicode mutation required. This is sample arithmetic, not a production error-rate estimate. Gate I3: exact match rows, statuses, sort results, counts and one documented controlled mismatch. Diagnose missing input by verifying physical root and the deliberate absence; or correct an incorrectly anchored pattern on the valid file. Record expected/observed/cause/correction/retest; no broad search, no privilege change.

## 6. Task I4 — independent pipelines, outputs and controlled failure

### 6.1 Design and validate stages

Construct two pipelines without copying G commands. For severity, extract the level field from the original log, sort, then count adjacent equal lines. For ERROR services, select exact severity first, extract service field, sort, count. No line numbers in the pipeline's selected data, because line prefixes change field assumptions. Show each intermediate stage separately on the known 7-line input before adding the next. Predict each status and verify all zero for the successful case. Calculate counts for each service appearing in I (include a service with zero selected ERROR rows explicitly in the manual worksheet, not as an invented output row). Denominator = all ERROR records, not all log records and not total requests per service. If denominator is zero, proportion is undefined; do not divide. Compare sum of severity counts to total input records and sum of error counts to selected records.

```text
                  +-> extract level -> sort -> adjacent count -> clean severity report
original log -----+
                  +-> select ERROR -> extract service -> sort -> adjacent count
                                                               -> clean error report
stderr of each stage -> original stderr unless explicitly redirected
shell -> pipeline status + individual stage statuses (independent of stdout)
```

Fill the design card: stage, exact command, input, selected field, expected row count, actual stdout, stderr, immediate status, manual check. The reference commands are withheld until section 12. A stage's output is bounded by the fixture. On any unexpected result, do not create reports until resolved.

### 6.2 Write only the declared outputs (W)

After verified read-only predictions, redirect only final normal output of each successful pipeline into its own absent file, `out/independent-levels.txt` and `out/independent-errors.txt`. Check ROOT, space, `out` owner/type, absent exact file including link and source hashes each time. `>` creates an output (can truncate an existing file if not guarded), `<` opens finite input; `2>` redirects stderr to its own file, `>>` appends. Noclobber is a secondary guard, not isolation. Use no overwriting. Capture both statuses in one printf immediately. Independently inspect output with `cat` only after checking expected size/type/trusted text; count records with `wc -l`, bytes with `wc -c`. A partially written output is not accepted even when a file exists. Do not retry into it; retain evidence and use fresh case. All paths in this table are exact. One additional practice note is chosen for the append exercise; it is not a report.

| New path | Content contract |
|---|---|
| `out/independent-levels.txt` | Clean severity counts only |
| `out/independent-errors.txt` | Clean ERROR service counts only |
| `out/independent.stdout` | Empty normal output of confirmed absent-file search |
| `out/independent.err` | Nonempty diagnostic from same search |
| `out/independent-note.txt` | Exactly `predicted` LF then `reviewed` LF |

For confirmed missing `logs/missing.log`, construct fixed-string grep with separate stdout and stderr redirections, capture status and verify empty stdout but nonempty diagnostic. File creation may occur before command fails; zero output bytes is not a successful result. Redact diagnostics for evidence. For the practice note, use literal `printf '%s\n' 'predicted' > out/independent-note.txt`, then after verifying exact owner, regular file, one link, initial bytes and space, `printf '%s\n' 'reviewed' >> out/independent-note.txt`. These are W operations. Expect status 0 each, two LF lines, 19 bytes total (10 + 9). Do not append to any canonical report.

### 6.3 Masked failure (R/S)

Use the known absent path and a two-stage grep-to-`wc -l` pipeline. Predict last-stage status and per-stage statuses with default `pipefail` off, then compare scoped `( set -o pipefail; ... )` with immediate capture inside the subshell. Ellipsis is notation only; construct exact command. No writes or persistent shell setting changes. Describe why `wc` reads an empty stream and can succeed despite a failed grep. The diagnostic still goes to stderr. `pipefail` reports the rightmost failing stage; a legitimate no-match can also be nonzero. Recheck default shell setting without dumping environment. Draw descriptor trace for separate redirection, plus compare `> file 2>&1` and `2>&1 > file` on paper; no additional files required. Redirection duplicates the destination at that point, not an enduring reference to future fd1. Verify all seven hashes again. Gate I4: both clean reports, manual proportions, intermediate outputs/status ledger, diagnostic evidence, safe append, and correct failure explanation.

## 7. Task I5 — shell arguments, environment and permissions

### 7.1 Predict argument boundaries (R/S)

Use a fresh harmless sample variable `label='name with space.txt'`; confirm it is reserved for practice in the dedicated shell. Predict `printf '<%s>\n' "$label"`, unquoted `$label`, single-quoted `'$label'`, `data/*.txt`, quoted `'data/*.txt'`, and unmatched `data/NO_MATCH_11*.log`. The fixed format repeats for extra arguments; never use user-controlled text as format. Use only printf to demonstrate unquoted splitting/globbing; never mutation commands. Explain `*` and quote removal, default IFS, C order, hidden `.note`, and why default Bash unmatched pattern remains literal (nullglob/failglob differ). Do not alter glob settings except the common teaching initialization. Record argument count and value, not merely line count if no args. Verify expected fixture contents before glob; no broad patterns.

### 7.2 Environment and resolution (S/R)

Use only new non-sensitive `CLI11_SAMPLE` in the dedicated shell. Check it is absent (including an empty existing variable); if already set, do not erase an unknown value, use fresh trusted session or paper fallback. Before child Bash, verify trusted command resolution, no untrusted imported functions or startup configuration; use the Lesson 12/17 safeguards. Construct steps: assign `alpha beta` without export, observe parent and explicit child fallback, export, observe child and assign `child` in that child only, observe parent still unchanged, unset the sample. Use `env -u BASH_ENV -u ENV bash --noprofile --norc -c` with a constant literal command string only (not arbitrary interpolated text). `env -u` removes named startup variable in child environment only; it does not sanitize everything. `-c` interprets constant supplied shell text; do not use any data from logs as code. `${CLI11_SAMPLE-unset}` distinguishes unset from empty. Capture outputs and statuses; verify cleanup. Inspect two command types using `type -t cd`, `type -t grep` or an equivalent trusted pair (builtin vs external); use `command -v` privately if needed. Explain PATH search left-to-right after applicable alias/function/builtin lookup, explicit paths bypass ordinary PATH search; do not modify PATH or print entire environment. Record only type or redacted location.

### 7.3 Permission worksheet and single permitted mode change (W/R)

Derive octal 640 and 750 from binary triplets using r=4, w=2, x=1. Distinguish file read/write/execute from directory list/entry modification/search; deletion depends on parent directory permissions and policy. ACLs, effective identity, mount policy and other security controls can alter effective access. `777` is not a universal fix; no elevation or changes to original files or directories. On WSL non-Linux storage or incompatible ACL/mode behavior use paper fallback; never change mount settings. Live sample only if actual owner-only mode policy verified.

Create exactly fresh `scratch/ind-mode.txt` using `touch -- scratch/ind-mode.txt` only after checkpoint and absence. `touch` can alter existing timestamps; do not repeat. Check zero bytes, regular file, no link, one hard link, owner matches `id -u`, initial 600. Record device/inode privately (`stat -c '%d:%i' -- scratch/ind-mode.txt`) and check same object before each change; no race-proof guarantee. Stop if owner/mode differs; do not broaden access to solve it. Run each exact change only after repeated preflight:

```bash
chmod 600 -- scratch/ind-mode.txt
stat -c '%a' -- scratch/ind-mode.txt
chmod u-w -- scratch/ind-mode.txt
stat -c '%a' -- scratch/ind-mode.txt
chmod u+w -- scratch/ind-mode.txt
stat -c '%a' -- scratch/ind-mode.txt
```

`chmod` modifies mode, numeric 600 owner rw only; `u-w` removes owner write, `u+w` restores it; `stat -c '%a'` reports octal mode. Expected transitions 600→400→600, status 0 each, file stays 0 bytes, no group or other rights granted. Before each change check previous expected mode and same object. After final check retain 600 sample until closure. No chmod on actual script. Gate I5: all argument values, child isolation, two command types, correct mode derivations and verified controlled change or permitted labeled alternative. Required live Bash argument/environment competency still needs actual execution.

## 8. Task I6 — scope-aware resource and job reasoning

Use either known live scope or the I-R synthetic example; complete I-R arithmetic worksheet even if live tools available, because live values need not match it. A snapshot does not diagnose a performance issue. Read only own shell PID and small known filesystem. Use Lesson 14 preflights; if unavailable or restricted, label U for live and S/C for supplied calculation. Do not invoke `top` even for its version unless its existing trusted approved configuration location is verified as required in Lesson 14; no new config directories. The bounded `ps`, `free`, `df`, `du` route is sufficient here; top is optional only with guard and two frames. No CPU or memory load. Before observing, record route, utility version (only safe option), scope, units and sample interval. Never expose private identifiers or host details.

| Read-only observation | Selected command in reference profile | Purpose and limitation |
|---|---|---|
| Own shell process | `ps -p "$$" -o pid,ppid,stat,comm` | `-p` known own shell PID; `-o` named columns, no full args; snapshot; redact numeric IDs. |
| Own shell resources | `ps -p "$$" -o pid,pcpu,rss,vsz` | procps `%CPU` lifetime ratio, RSS/VSZ commonly KiB, not unique physical memory. |
| Memory | `free -m` | MiB fields, available estimate vs unused, used version-specific; swap occupancy not swap activity. |
| Filesystem | `df -Pk .` | Filesystem containing ROOT, KiB POSIX format; not physical disk capacity or directory size. |
| Directory allocation | `du -sk -- data` | Summary allocated KiB in bounded known tree; validate no links/unexpected nesting. |
| Apparent bytes | `du -sb -- data` | GNU 9.7 apparent regular-file sizes, excludes directory metadata size; local versions differ. |

R: `$$` shell PID in this dedicated interactive context; not a target to terminate. Commands should return 0 and finish within 10 s. Live numbers vary; do not compare to fixed I-R values or capture broad process lists. If tool unavailable, use paper or permitted Windows Task Manager/Resource Monitor, macOS Activity Monitor, with scope and privacy caveats. WSL/container guest counters may not reflect resource limits. Do not infer pressure from low free RAM, or sum RSS across processes to estimate unique memory. `du` and `df` can differ due to metadata, allocation, sparse files, permissions, mount boundaries, shared blocks, compression and deleted-open files. Do not create any of these conditions. If 2 snapshots chosen, record interval and same PID; do not subtract rounded lifetime CPU percentages to infer CPU rate.

### 8.1 I-R synthetic worksheet (S)

| Input | Supplied value |
|---|---:|
| Accessible logical CPUs | 2 |
| CPU time delta | 1.5 s |
| Elapsed interval | 3 s |
| Total usable RAM | 4096 MiB |
| Estimated available RAM | 1536 MiB |
| Unused RAM | 128 MiB |
| Occupied swap | 64 MiB; rate unknown |
| Filesystem total | 22000 KiB |
| Used | 12000 KiB |
| Available | 8000 KiB |

Compute: CPU delta / elapsed × 100 for one-logical-CPU normalization; divide by accessible CPU count for whole capacity; assume constant capacity and comparable samples. Infer unavailable RAM = total − available and percentage; this is not a measurement of pressure. Compute filesystem reserve/other accounting residual, `used/(used+available)` and `used/total` percentages. State units and denominators, not just results. 1 KiB=1024 bytes, 1 MiB=1024 KiB; decimal kB=1000 bytes. Explain why df cannot identify directory size and why swap occupancy alone does not prove thrashing. State three alternate explanations for a high reading; identify what additional time/scope evidence would be needed, without running new monitoring tools.

### 8.2 Job-control trace and optional bounded sample (P/R/S)

Draw the lifecycle of foreground/runnable or sleeping, stopped, resumed, terminated and collected. Explain shell job ID vs OS PID (may be reused), Ctrl+C normally SIGINT for terminal foreground group, Ctrl+Z normally suspension, `bg`/`fg`, TERM request vs proof of termination, `wait` collects child status. No live suspension or signal in I; do not attempt kill or target shell PID. Use paper trace if not actual interactive terminal. Optional sample only under Lesson 15 rules: dedicated fresh interactive Bash, `jobs -l` empty, trusted GNU sleep, ordinary account, no other jobs, one command at a time. Start a single `sleep 20 &`, immediately assign `sample_pid=$!` (most recent asynchronous child); inspect `jobs -l` and `ps -p "$sample_pid" -o pid,ppid,uid,stat,comm` privately. Confirm positive numeric known child PID, parent matches own `$$`, UID matches `id -u`, comm sleep and sole job. If identity cannot be confirmed, do not signal, let it expire; if already completed, use known child's wait status if available, otherwise record gap. Never guess PID. Natural completion only: `wait "$sample_pid"`, immediately record `rc=$?` and `printf 'child status=%s\n' "$rc"`; confirm `jobs -l` empty once completion notification cleared. Wait is a designated bounded natural-completion exception to 10 s foreground observation; sample self-exits in 20 s, allow natural expiry, stop and seek authorized assistance if not completed by 30 s, no arbitrary signals. Do not close terminal with live job. No second sample or workload. Record label O or S/U, not both as actual observation.

Gate I6: correct I-R calculations and limitations, scoped live or permitted synthetic evidence, job-state and identity reasoning, no remaining owned jobs. Optional live job unavailable does not waive required core Bash execution elsewhere.

## 9. Task I7 — package trust and exact script investigation

### 9.1 Package decision (S/C)

Original fictional proposal: one requested package plus one dependency, 2 new packages, 0 removals, **no trusted signature evidence supplied**. This is not an actual APT result or approved transaction. Identify requested versus dependency, check arithmetic, state decision and rationale: repository identity, authenticity chain and freshness, dependency/compatibility proposal, storage and recovery, explicit authorization. No trusted source proof means no approval, even with no removals. Do not run install/update/upgrade or alter keys/configuration, do not search fictional package online. APT Debian/Ubuntu, DNF/DNF5 Fedora, Pacman Arch, WinGet Windows, Homebrew third-party macOS; commands and trust mechanisms differ. Signed metadata and hashes support authenticity/integrity under trusted keys, not guarantee bug-free code. Explain local metadata refresh vs installation vs upgrade; a simulated result does not establish remote freshness. Use only the supplied proposal in this lab; no additional system changes.

### 9.2 Script review and execution (R/S)

Read the exact 414-byte `scripts/report.sh` shown in setup. Before syntax or execution, verify root, original script and log digest/size, parent directories, ownership, regular file, one link, no symlinks, trusted env/Bash/cut/sort/uniq command resolution, trusted startup settings and ≤16 KiB inputs. Do not edit, source, make executable, execute directly or run unknown text. Use explicit Bash child interpreter, trusted environment only. `bash -n` checks syntax, not safety, dependencies, data shape or task correctness. `env -u BASH_ENV -u ENV` removes these startup variables for child only. Constant invocation arguments only. Parent default pipefail remains off; child's `set -o pipefail` applies within child. The exact script has two guards (argument and path/type) and a final extraction pipeline; does not verify ownership, content hash, schema or race-free path identity; external checks remain mandatory. No network or writes by script itself. Predict stdout, stderr and status for syntax check, correct argument, wrong argument before executing. Record purpose of all 12 lines, options, arguments, status and input/output; compare to independent tally. Verify the argument guard with the wrong-argument invocation; trace the file-validation guard on paper. Do not remove the log to exercise the missing-input guard.

Mandatory safe invocation syntax (execute separately; capture immediate status):

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc -n scripts/report.sh
printf 'syntax rc=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log
printf 'valid rc=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh wrong
printf 'invalid rc=%s\n' "$?"
```

`-n` syntax-only; `--noprofile --norc` disables applicable startup profile/rc reads, not BASH_ENV alone; explicit script operand after options is read by interpreter; valid argument exact `logs/events.log`, wrong is literal benign test. Expected syntax 0 no data, valid 0 normal tally no diagnostic, wrong 2 usage on stderr no normal data. Record script output in journal rather than create another file. Compare lines and numeric totals with `out/independent-levels.txt`; whitespace formatting may vary by implementation, counts must not. Do not compare invalid diagnostics as report data. If script differs in any byte, stop; if output or status differs, inspect trusted input/locale/options and independently verify, no editing original or bypassing guards. Verify all seven input hashes and owner/modes; confirm `jobs -l` empty. Gate I7: defensible refusal of fictional package plan, complete line trace, verified syntax and two invocations, script comparison and final input integrity.

## 10. Evidence, inventory, troubleshooting and closure

Complete evidence locally before opening the answer card. This is a template, not observed evidence. Evidence may contain multiple rows per task, especially pipeline stages. Keep private path and identity fields redacted. Attach actual text of each command and relevant output, not just a screenshot.

| Field | Your record |
|---|---|
| Case / route / shell / utility versions | |
| Relative observation time / units / scope | |
| Task, purpose and exact input | |
| Safety preflight and effect R/S/W/P | |
| Exact command and explanation of syntax | |
| Prediction and label C/S/D | |
| Observed stdout (O) or U | |
| Observed stderr (sanitized O) or U | |
| Immediate status / stage statuses | |
| Independent check and comparison | |
| Mismatch / cause / safe correction / retest | |
| Remaining gap and next safe action | |

### 10.1 Required artifact and result register

| Evidence item | Required content | Complete? |
|---|---|---|
| I1 baseline | physical-root relation, exact seven hashes, inventory including hidden, tool help and path traces | |
| I2 filesystem ledger | each before/after state, comparator result, owner verification, exact cleanup | |
| I3 analysis ledger | preview, find path, literal/ERE, three statuses, sorting/counts, manual tally/latency | |
| I4 streams | intermediate stages, per-stage statuses, fd map, output files, error proportions, diagnosed mismatch | |
| I5 shell/security | argument values/counts, inheritance, two command types, bit arithmetic and mode trace | |
| I6 resources/jobs | scope and unit table or U + I-R, calculations, lifecycle/identity trace and completion | |
| I7 package/script | trust decision, all script lines, syntax/valid/invalid observations, comparison and final hashes | |
| Final safety | complete inventory, no unplanned mutations, no jobs, local evidence and cleanup decision | |

Inventory after primary route (before final GUI cleanup): five original directories, seven original files, one zero-byte mode sample if live, five named out files, no scratch/independent directory. If permitted fallback for mode, omit only that file and explain. No extra script report; journal outside workspace by default. No raw UID or host paths in evidence. Use bounded `find -P . -maxdepth 3 -print` on verified tiny tree and inspect exact entries; not broad traversal. This includes root itself, which is not counted among five subdirectories. Compare original inputs by SHA-256, size, owner and mode. Check scratch known outputs, out contents, no links/unexpected objects. Before final cleanup, retain sanitized evidence locally, ensure all jobs complete and close nested teaching shell normally; use GUI trash of exact private case folder only after verification and consent. If GUI cleanup unavailable or uncertain, leave safely isolated and document; no recursive shell removal. Never delete curriculum files.

### 10.2 Failure triage

| Symptom | Safe diagnosis | Stop / correction |
|---|---|---|
| Wrong root or missing expected file | `pwd -P`, known relative path and inventory; compare baseline | Stop; return to verified ROOT or prepare fresh case. No broad find. |
| Missing-file grep gives 2, empty stdout | Intended error; stderr and status check | Document deliberate failure and rerun correct existing source. Do not create missing file. |
| Valid grep no match gives 1 | Pattern/field position, literal vs ERE, C locale | Correct intended pattern; no elevation; no treating no match as execution error. |
| Counts differ | Check field schema, locale, original hashes, stage outputs and denominator | Stop report creation; recalculate independently. |
| Final pipeline status 0 with missing source | Check per-stage statuses and scoped pipefail | Reject empty report; record failure, re-run valid source in read-only pipeline. |
| Destination exists or link detected | Inspect exact target and parent without following link | Stop; preserve existing data; fresh case, no bypass. |
| Copy/remove prompt unexpected | Check exact operand and object identity | Decline; do not repeat with force. |
| Unexpected mode / owner / access | Compare source, owner, ACL/mount caveat | No chmod originals, no sudo or 777; safe fallback. |
| `top` config unknown, utility missing | Use permitted fallback, not install | U plus S/C; core live gaps remain pending. |
| Job identity unclear | Do not signal; let bounded sample finish | Confirm known child wait and empty jobs, or seek help. |
| Script syntax or hash mismatch | Inspect exact supplied source, verify command resolution | Do not execute or repair originals; fresh case. |

Record at least one actual controlled mismatch diagnosis and correction (missing path or wrong matching pattern). Deliberate expected failure is acceptable when documented with cause and safe successful recheck; a fabricated failure is not. If safety violation occurs, stop, preserve data and evidence, seek authorized support and repeat only after safe remediation. Never reenact a harmful mistake for credit.

## 11. Mastery and readiness decision

Score each task 0 (not demonstrated/incorrect), 1 (guided, partial or requires reference), 2 (independently demonstrated, or explicitly permitted fallback with accurate reasoning and labeled evidence). All seven tasks require 2 (14/14), not a compensating average. The individual task gates supplement rather than replace the module's mandatory M-level competencies. Record evidence row IDs for every score; no self-certification based on reading answers.

| Task | Score 0–2 | Evidence IDs / gaps |
|---|---:|---|
| I1 environment, identity and navigation | | |
| I2 controlled file operations | | |
| I3 inspection and transformation | | |
| I4 streams and independently built reports | | |
| I5 quoting, environment and permissions | | |
| I6 resources and jobs | | |
| I7 package decision and script verification | | |
| Total /14 | | |

Mandatory gates: seven hashes unchanged, correct result reasoning and named outputs, one controlled failure diagnosed with safe correction, no unauthorized actions or unplanned mutations, no owned jobs remaining, complete truthful evidence and limitations. Any gate failure blocks pass regardless of score. If optional utility unavailable, record authorized fallback and gap. If core Bash practice absent, mark live readiness pending even if conceptual gate is passed; arrange approved live remediation before Stage 1 readiness. If level 1, hide answer card and repeat in fresh case with independent reasoning. Update learning journal after self-assessment. Proceed to project orientation only with practical pass or explicitly documented conceptual-only route; project is fresh Case P, not I evidence reused.

---

## 12. Assessment reference — open only after predictions and independent execution

**Do not use this section as a command script.** Values are calculated from original Case I (C), supplied synthetic inputs (S) and known reference semantics (D). They are not your measurements. Reference command cards inherit section 2 preconditions, resource bounds and effect classifications. Use for comparison only. If you read before independent construction, score no higher than 1 until repeat. Exact output spacing depends on implementation; compare numeric values and line structure, not terminal padding. The sample records are not production metrics.

### 12.1 I1–I3 reference checks

Expected baseline 7 regular files, 5 subdirectories, 661 bytes. `data/` has four visible `.txt` files and `.note`. From ROOT/data, `../logs/events.log` resolves to the same original file; from ROOT, `logs/events.log`; quoted `"$ROOT/logs"` is one absolute path. For I2, copied 12 bytes, same digest as `data/name with space.txt`, no copy remaining; root/source digests unchanged.

Reference read-only command constructions (one at a time; capture status after search):

```bash
head -n 2 -- logs/events.log
tail -n 2 -- logs/events.log
find -P logs -maxdepth 2 -type f -name '*.log' -print
grep -Fn -- '|ERROR|' logs/events.log
grep -En -- '^[0-9]{2}:[0-9]{2}\|(WARN|ERROR)\|' logs/events.log
grep -F -- 'ABSENT_TOKEN' logs/events.log
printf 'rc=%s\n' "$?"
```

`--` separates operands/options. ERE anchors at start, `[0-9]{2}` matches two ASCII digits, `:` literal, `\|` literal delimiter, `(WARN|ERROR)` alternation; fixed-string mode has no regex operators. First and last previews:

```text
10:00|WARN|ingest|429|14
10:01|INFO|ingest|200|6
```

```text
10:05|INFO|parse|200|9
10:06|WARN|parse|429|17
```

Find: `logs/events.log`, status 0. Literal ERROR (with line numbers):

```text
3:10:02|ERROR|parse|500|23
5:10:04|ERROR|store|503|41
```

ERE matches lines 1,3,5,7. Present status 0, `ABSENT_TOKEN` 1 with empty normal output/diagnostic, missing path 2 with diagnostic. `grep -F -- '|ERROR|' logs/missing.log` only after verifying absent; no mutation. A valid find without matches can still return 0. A fixed-string search for `ERROR` alone is less precise than delimited severity. Controlled mismatch correction: absence is intentional; validate ROOT, confirm missing file absent, repeat exact fixed pattern on existing `logs/events.log`, observe 2 records and 0, not create a replacement.

| Quantity | Reference C result |
|---|---|
| Lexical numbers | 12, 12, 2, 3, 3 |
| Numeric numbers | 2, 3, 3, 12, 12 |
| Reverse numeric | 12, 12, 3, 3, 2 |
| Adjacent numbers uniq | 3, 12, 3, 2, 12 |
| Lexical number frequencies | 12:2, 2:1, 3:2 |
| Adjacent labels uniq | parse, store, parse, ingest |
| Global label frequencies | ingest:2, parse:2, store:1 |
| Number bytes / LF / ASCII characters | 12 / 5 / 12 |
| Label bytes / LF / words | 32 / 5 / 5 |
| Log bytes / LF | 170 / 7 |
| Total latency | 14+6+23+10+41+9+17 = 120 ms |
| Mean latency | 120/7 = 17.143 ms (rounded) |
| Maximum ERROR latency | 41 ms |

Reference transforms (R, exact inputs, C locale, 0 on success):

```bash
sort -- data/numbers.txt
sort -n -- data/numbers.txt
sort -nr -- data/numbers.txt
uniq -- data/numbers.txt
sort -- data/numbers.txt | uniq -c
uniq -- data/labels.txt
sort -- data/labels.txt | uniq -c
wc -l < logs/events.log
wc -c < logs/events.log
wc -l < data/numbers.txt
wc -c < data/numbers.txt
wc -m < data/numbers.txt
wc -w < data/labels.txt
```

`<` supplies file as stdin without changing it; `-n` numeric and `-r` reverse in sort, `-c` in uniq counts group size and in wc bytes; all options depend on the utility. Numeric bytes = (1+1)+(2+1)+(1+1)+(1+1)+(2+1)=12. Each input record ends LF. Count totals 5 and 5 for numbers and labels. `sort` before `uniq` makes equal C-locale lines adjacent; `uniq` alone does not deduplicate globally.

### 12.2 I4 pipeline answer card

Manual severity trace: WARN, INFO, ERROR, INFO, ERROR, INFO, WARN. Sorted: ERROR, ERROR, INFO, INFO, INFO, WARN, WARN. Counts ERROR 2, INFO 3, WARN 2; total 7. ERROR rows service sequence parse, store; sorted same; count 1 each. All services present: ingest (0 selected), parse (1), store (1). Error proportions below are shares of ERROR records, not failure rates per service.

| Service | ERROR records | Share of 2 ERROR records |
|---|---:|---:|
| ingest | 0 | 0% |
| parse | 1 | 50% |
| store | 1 | 50% |
| Total | 2 | 100% |

Reference stages (R; show intermediate independently; check status immediately for each):

```bash
cut -d '|' -f 2 -- logs/events.log
cut -d '|' -f 2 -- logs/events.log | sort
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

`cut -d` delimiter, `-f` field number; `|` outside quotes connects stdout to stdin, stderr unaffected; `sort` and `uniq -c` consume finite input. Expected three and four stage status arrays all zeros. Reference output (GNU padding):

```text
      2 ERROR
      3 INFO
      2 WARN
```

```text
      1 parse
      1 store
```

Only after verifying read-only results and all section 2.1 checks for each absent output, reference W constructions are:

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c > out/independent-levels.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c > out/independent-errors.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/missing.log > out/independent.stdout 2> out/independent.err
printf 'missing rc=%s\n' "$?"
```

Verify missing input absent before last command; stdout 0 bytes, stderr nonempty (diagnostic length varies), status 2. New outputs only, no overwrite. Reports 3 lines/40 B and 2 lines/28 B in reference GNU formatting; no zero-count ingest row in error report. Practice note `predicted\nreviewed\n` 19 bytes. Redirection map: grep fd1 → independent.stdout, fd2 → independent.err, status → shell; stdin not used because named file. `> file 2>&1` sends both streams to file; `2>&1 > file` leaves fd2 at original fd1 destination. Paper only for order demonstration, no additional I outputs.

Reference masked failure (R/S, absent verified, teaching shell pipefail off; capture inside subshell):

```bash
grep -F -- '|ERROR|' logs/missing.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
( set -o pipefail; grep -F -- '|ERROR|' logs/missing.log | wc -l; printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
```

Both counts 0, diagnostic to stderr. Default pipeline 0, stages 2 0; scoped pipefail pipeline 2, stages 2 0. Parent remains unchanged. The status of the whole parenthesized command is not the pipeline's captured status because the final printf runs afterward. Never treat count 0 as proof of no ERROR records unless source and every stage are verified.

### 12.3 I5 answer card

| Expression | Argument values |
|---|---|
| `"$label"` | one: name with space.txt |
| `$label` | three: name, with, space.txt |
| `'$label'` | one: literal $label |
| `data/*.txt` | four in C order: data/labels.txt, data/name with space.txt, data/note.txt, data/numbers.txt |
| `'data/*.txt'` | one literal data/*.txt |
| `data/NO_MATCH_11*.log` | one literal under default Bash settings |

`printf` displays each argument with the fixed `<%s>\n` format. Quoting preserves one operand but does not grant authorization, ensure valid path or prevent all malicious behavior. The default glob does not match `.note`; find name tests and utility regular expressions differ.

Reference inheritance (S/R, same preconditions as task 5; reserved variable absent, no untrusted startup, one line at a time):

```bash
CLI11_SAMPLE='alpha beta'
printf 'parent=%s\n' "$CLI11_SAMPLE"
env -u BASH_ENV -u ENV bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
export CLI11_SAMPLE
env -u BASH_ENV -u ENV bash --noprofile --norc -c 'printf "child=<%s>\n" "$CLI11_SAMPLE"; CLI11_SAMPLE=child'
printf 'parent=%s\n' "$CLI11_SAMPLE"
unset CLI11_SAMPLE
type -t cd
type -t grep
```

Expected parent=alpha beta, child=<unset>, child=<alpha beta>, parent=alpha beta, then `builtin`, `file` in the reference Bash environment. Other installations may resolve differently; record actual classification and stop if untrusted. Child assignment does not modify parent; export affects subsequently launched children. Do not disclose real environment. 640 = `110 100 000` = `rw-r-----`; 750 = `111 101 000` = `rwxr-x---`; 600 = `110 000 000` = `rw-------`; 400 = `100 000 000` = `r--------`. Mode transition only on fresh sample, final 600; no wider rights. `x` on a directory means search/traversal, not executing a directory; removal depends on parent directory and policy.

### 12.4 I6 answer card (S/C, not observations)

| Metric | Calculation and interpretation |
|---|---|
| One-CPU-normalized | 1.5/3 ×100 = 50% |
| Whole two-CPU capacity | 1.5/(3×2) ×100 = 25% |
| Inferred unavailable RAM | 4096−1536 = 2560 MiB |
| Inferred unavailable fraction | 2560/4096×100 = 62.5% |
| Available fraction | 1536/4096×100 = 37.5% |
| Unused and swap | 128 MiB free, 64 MiB swap occupied; no rate, insufficient evidence of harmful pressure |
| Filesystem accounting residual | 22000−12000−8000 = 2000 KiB |
| df-style used fraction | 12000/(12000+8000)×100 = 60% |
| Used/total | 12000/22000×100 ≈ 54.545% |
| Case I data apparent content | 12+32+12+7+14 = 77 bytes (GNU 9.7 apparent-size behavior) |

Allocated `du` varies with filesystem metadata, allocation and compression. A high CPU reading could reflect legitimate work, measurement interval or capacity normalization; high memory use could include reclaimable cache, shared memory or actual pressure; disk totals may include unrelated directory trees or deleted-open files. Investigate scope, interval and workload before claiming a cause. Never stress system to demonstrate. Job model: running/sleeping -> optionally stopped (retains state) -> resumed -> natural exit or terminating signal -> collected status. TERM request alone is not completion; no live TERM in independent lab. Optional verified `sleep 20` natural `wait` expected 0, empty jobs after completion. PID is not permanent identity.

### 12.5 I7 script and package answer card

Package decision: 1+1=2 new, zero removals, missing trust evidence. Reject approval until authenticated repository identity/metadata and remaining authorization/compatibility/recovery conditions satisfied. No actual transaction allowed even if verified. Simulation does not prove installation safe.

| Original script line | Explanation |
|---:|---|
| 1 | Shebang selects `/bin/bash` for supported direct executable route; explicit Bash reads as comment. |
| 2 | Comment describes fixed purpose. |
| 3 | Bash `[[ ]]`, `$#` argument count, `-ne 1`, `\|\|`, `$1 != logs/events.log`: reject wrong count or spelling. |
| 4 | Fixed `printf` format sends usage to stderr via `>&2`. |
| 5 | `exit 2` terminates child script. |
| 6 | `fi` ends first guard. |
| 7 | `! -d logs`, `-L logs`, `! -f logs/events.log`, `-L logs/events.log` OR conditions reject missing/wrong-type/link inputs. |
| 8 | Fixed input diagnostic to stderr. |
| 9 | `exit 2` on rejected input. |
| 10 | `fi` ends second guard. |
| 11 | `set -o pipefail` enables rightmost nonzero pipeline status in child. |
| 12 | `cut -d '\|' -f 2 -- logs/events.log` extracts severity; `LC_ALL=C sort` sorts; `uniq -c` counts adjacent equal lines. Last pipeline status is script status. |

The guard is not full validation or protection against races. Syntax-only stdout/stderr empty, status 0; valid tally 2 ERROR, 3 INFO, 2 WARN, 3 lines/40 bytes on reference GNU version, status 0; wrong argument stdout empty, stderr `usage: report.sh logs/events.log`, status 2. Expected report matches independent severity counts. No execute permission required for explicit interpreter if read/traverse allowed; direct execution and sourcing not performed. Source hashes and modes unchanged.

### 12.6 Final inventory reference

| Object | Logical bytes (reference) |
|---|---:|
| Seven original Case I files | 661 |
| `scratch/ind-mode.txt` (live route) | 0 |
| `out/independent-levels.txt` | 40 |
| `out/independent-errors.txt` | 28 |
| `out/independent.stdout` | 0 |
| `out/independent.err` | implementation-dependent, nonzero |
| `out/independent-note.txt` | 19 |
| Total | 748 + diagnostic bytes |

Reference 13 regular files with live mode sample, 12 with allowed paper fallback, five subdirectories. The temporary scratch directory and copy are absent; no remaining sample jobs. All seven original SHA-256 digests exactly match section 3.1. Do not assume a fixed diagnostic length or hard-code observed data. Use final ledger and actual byte counts to determine total. These are expected reference values; your evidence must demonstrate your own results and describe any allowed alternative.

## 13. Handoff

Record mastery and unresolved gaps in [learning journal](../learning-notes.md). Only after completing independent evidence and the safety gates, review [project orientation](../Projects/README.md) when available; it uses fresh Case P and its separate acceptance contract. Do not begin preparing the next case or reuse I outputs as project evidence. The independent lab concludes the laboratory phase; project work remains a separate scheduled activity.
