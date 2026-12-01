# Assessed project — Investigate files, logs and streams in a sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Projects/README.md`  
**Version:** 1.0  
**Level:** Beginner integration / independent operational competency  
**Planned effort:** 5–8 focused hours across multiple sessions, including orientation, implementation and review

[Module overview](../README.md) · [Learning journal](../learning-notes.md) · [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) · [Acceptance contract](project-acceptance-criteria.md) · [Project implementation](01-investigate-files-logs-and-streams-in-a-sandbox.md)

## 1. Project purpose and technical context

A fictional backend/AI retrieval service emitted a small, fixed set of pipe-delimited event records. Your assignment is to investigate the supplied files, independently derive and verify summaries, reproduce controlled command failures, and demonstrate disciplined command-line engineering. The output is a reproducible local investigation with evidence, not a screenshot portfolio or a production incident report. You will not run an AI model, start a service, query a network endpoint, install packages, or inspect real customer logs.

The project integrates all seventeen theoretical lessons and both laboratories. The difficulty is independence: choose tools deliberately, predict each result, establish safe operands, explain the mechanism, execute only permitted actions, capture status and diagnostic streams, and verify the result using an independent method. Being able to recite a command is not sufficient. A zero exit status is not proof that a report answers the question, a hash match does not establish source authenticity, and a plausible output is not proof of learner execution.

| Learning objective | Evidence of competency |
|---|---|
| Identify the terminal, shell, utility and OS layers | Explain command resolution, execution, standard streams and environment |
| Protect input data | Exact original inventory, baseline and final hashes, mode and owner relation |
| Discover and interpret text records | Correct bounded discovery, previews, fixed and regex matches, status classification |
| Transform and summarize | Manual tallies, verified intermediate stages, canonical reports and arithmetic |
| Handle failures | Explain masked pipeline failure, separate diagnostics and redirection order |
| Reason about shell semantics | Argument prediction, glob behavior, export and command lookup |
| Respect system security | Least privilege, permission calculation and one approved scratch mode transition |
| Interpret resource and job evidence | Scoped metrics, time and units, owned bounded process completion or labeled alternative |
| Evaluate software and scripts | Local-only package trust decision and exact reviewed script trace |
| Demonstrate reproducibility | Command journal, outputs, verification ledger, limitations, cleanup and rubric |

### 1.1 Investigation architecture

```text
                local evidence notebook (separate from case)
                 ^             ^              ^
                 | prediction  | observation  | independent verification
                 |             |              |
trusted Case P inputs --> shell + known utilities --> named out/ reports
      |                 |       |    |                    |
      |                 |       |    +--> status ledger   |
      |                 |       +-------> diagnostics     |
      |                 +---------------> scope checks   |
      +---- baseline and final digest / metadata checks --+

        No source writes; only exact scratch and out targets.
        No network, package transactions or real service control.
```

A pipeline can have several concurrent stages; this diagram shows logical evidence and data relationships, not a strict process scheduling order. Diagnostics and status must remain distinguishable from ordinary data, including during intentional stream duplication experiments. The notebook records the actual run, not a copied reference answer.

## 2. Sequence, entry requirements and time allocation

Read this orientation before the acceptance contract; review the contract before starting the implementation file. Follow the scheduled order. Links to not-yet-developed files are planned navigation targets, not evidence that the file exists. Do not begin Case P execution merely because this README contains a setup recipe.

| Order | Required file | Function |
|---|---|---|
| 1 | This README | Scope, readiness, safety, reproducible input and deliverable plan |
| 2 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Twelve criteria, hard gates, scoring, verification and remediation |
| 3 | [01-investigate-files-logs-and-streams-in-a-sandbox.md](01-investigate-files-logs-and-streams-in-a-sandbox.md) | Eight milestones, independent implementation and verification |
| 4 | [practice-questions.md](../practice-questions.md) | Formative assessment after the project |
| 5 | [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) | Fresh Case M module mastery, not a reuse of P |

The 5–8 hour project budget includes review and evidence. Suggested pacing within that total (not a new requirement): 30–45 min orientation/rubric, 60–90 min milestones 1–2, 75–120 min milestones 3–4, 60–90 min milestones 5–6, 45–75 min milestones 7–8, 30–60 min review/remediation. That is 300–480 minutes. Split into short sessions; no single command runs for the entire study interval. A technical error may require more study; never skip safety or fabricate evidence to meet a time target.

### 2.1 Entry diagnostic

| Required preparation | Independent recall / evidence |
|---|---|
| [Module overview](../README.md) and [journal](../learning-notes.md) | All M-level objectives through Lesson 17; identify remaining A and deferred D topics |
| [Guided laboratory](../Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) | Six phases A–F at level 2, required safety/evidence gates |
| [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) | Seven tasks I1–I7 at level 2, evidence, controlled failure, intact inputs |
| Lessons 01–05 | Command layers, documentation, ordinary account, path resolution, safe creation/copy/rename/removal |
| Lessons 06–08 | Bounded preview/search, field assumptions, lexical/numeric ordering, adjacent/global frequencies |
| Lessons 09–12 | fd0/1/2, immediate status capture, pipefail, order, quoting, inheritance, name resolution |
| Lessons 13–17 | Owner/group/other, CPU and RAM scope, df/du, safe owned jobs, trust chain, reviewed script |

Explain why each of the following is unsafe or insufficient: running a command outside the approved root, overwriting input, accepting a count from a failed upstream stage, treating a screenshot as evidence, printing a full environment, adding elevated privileges to resolve an error, signaling a stale PID, assuming cached packages are up to date, and executing a script just because syntax checking succeeds. Revisit the relevant lesson if uncertain. Mandatory live Bash skills remain pending on paper-only routes; conceptual readiness is not a full practical pass.

## 3. Choose and prepare one approved environment

No specialized hardware or GPU is needed. Use an existing supported computer, a trusted local terminal, a plain-text notebook/editor, and the small supplied files. No network, new tool installation or system upgrade is necessary. The 100 MiB space threshold below is a teaching preflight, not a general operating-system requirement.

| Route | Use when | Conditions and limitations |
|---|---|---|
| Native Linux | Supported installation already available | Ordinary learner account; approved private local filesystem |
| Existing WSL 2 | Windows with approved working Linux distribution | Use approved Linux home storage, never `/mnt/c` or other host mounts; WSL can expose host resources and is not a security sandbox |
| Existing Linux VM | Authorized, already configured VM | Avoid shared folders and host resources; no new VM, resource allocation or networking changes |
| Windows PowerShell | No approved Linux route | Read-only documented alternatives and supplied traces; cmdlets pass objects; Windows PowerShell 5.1 and PowerShell 7 differ |
| macOS Terminal | Already approved Mac | BSD-derived utilities and potentially Zsh or older Bash; check local manual and use documented read-only alternatives |
| No permitted terminal | Restrictions or incompatible tools | Paper predictions, supplied synthetic examples, manual verification; record U for unperformed live work |

The reference profile is Debian GNU/Linux 13 with interactive GNU Bash 5.x (5.2.37), GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0 and procps-ng 4.0.4. APT 3.0.3 was the Lesson 16 reference only. These are known reference versions, not requirements to install or upgrade. The original lessons specify versions and flags. Do not transplant GNU long options to BSD or PowerShell or treat an alias as an external GNU command.

| Tool family | Role | Alternative if unavailable |
|---|---|---|
| Bash builtins (`cd`, `pwd`, `printf`, `type`, `command`, `help`, `set`, `shopt`) | Session and argument behavior | Paper trace; mandatory live Bash competency remains pending |
| GNU coreutils (`ls`, `mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`, `cat`, `head`, `tail`, `sort`, `uniq`, `cut`, `wc`, `stat`, `chmod`, `id`, `df`, `du`, `sha256sum`, `mktemp`, `env`, `sleep`) and GNU `cmp` (diffutils) | Bounded fixture work | Supported local equivalent only where explicitly allowed; record the implementation and gaps |
| GNU `find`, `grep` | Scoped name and line selection | Documented local equivalents; do not claim identical pattern or status behavior |
| `less` | Optional interactive paging | `head`/`tail` on trusted fixture; no installation |
| procps-ng `ps`, `top`, `free` | Scoped measurements | Synthetic P-R; approved GUI alternatives without exposing private process lists |
| APT (Debian-family route only) | Cached local inspection and guarded simulation | Supplied fictional plan; no transaction on any route |

Optional absence is not a reason to install a tool. Record U and the documented substitute. Core Bash skills (workspace, navigation and file operations, literal and regex searches, pipelines/streams/status, quoting/environment, approved script inspection/execution and re-verification) require actual authorized live demonstration before Stage 1 Bash readiness. A successful PowerShell or paper exercise does not prove GNU Bash behavior.

## 4. Safety and resource contract

### 4.1 Mandatory limits for every phase

| Dimension | Limit / rule |
|---|---|
| Identity | Ordinary learner; effective UID must not be 0 on Linux |
| Workspace | New, empty, owned, private, approved local physical directory for each case; no shared/synced/network/host-mounted tree, symlinks, junctions, unexpected mounts or concurrent writers |
| Files | At most 64 files; at most 16 KiB each; at most 2 MiB total logical data including outputs |
| Capacity | At least 100 MiB (102,400 KiB) available before setup or further writes |
| Traversal | Explicit root or known tiny subdirectory; at most three levels; no scanning system directories |
| Preview | At most 20 lines per preview, and only bounded trusted text |
| Execution | One planned command/action at a time; foreground observation at most 10 seconds; pager at most 30 seconds; one owned sample sleep, natural exit within 30 seconds |
| Modifications | Only explicitly named permitted scratch/output objects; no changes to original source bytes or modes |
| Privacy | No whole environment, full process lists/arguments, histories, credentials, real logs, personal paths, hostnames or usernames in evidence |

These limits are teaching constraints, not kernel-enforced security controls. File size and line count must both be bounded. A command can read or modify other objects if given the wrong operands; options such as `--`, `-i` and `noclobber` do not enforce authorization. Do not rely on a private directory as protection against a malicious command.

Forbidden: elevated execution (`sudo` or equivalent); recursive/forced/wildcard deletion; `find -exec`/`-delete` exercises; unknown files or executables; arbitrary binary display; bypassing permissions; changing startup files, PATH persistently, system package databases, repository settings, users/groups or unrelated process state; resource stress, uncontrolled follow or long-running jobs. No cleanup by recursive shell removal. No actual installation or repository refresh.

### 4.2 Effect classifications

| Class | Meaning | Example |
|---|---|---|
| R | Read-only inspection of sample data (access timestamps or caches may change) | `head`, `sha256sum`, bounded `find` |
| S | Session-local state, no persistent configuration | `cd`, sample variable, teaching shell options |
| W | Named workspace creation/change | Setup `mkdir`, fixture here-document, approved output, scratch `chmod` |
| P | Bounded owned process action | One sample sleep, guarded job control |

Before every W or P action, re-evaluate environment, physical working directory, authorization, exact target, ownership, links, existing content, available space, bounded effects and recovery. For read-only operations, verify scope and source identity too. Only execute the commands permitted in the corresponding lesson and activity; this document does not grant permission to generalize them to other files or processes.

### 4.3 Stop / recovery decision

```text
Approved route and ordinary user?
  no / uncertain -> U; paper or authorized remediation
  yes -> correct physical ROOT and known bounded input?
    no -> STOP; inspect privately; do not guess
    yes -> intended action and target match the command card?
      no -> STOP; review command and operands
      yes -> execute one bounded action
        expected result and independent check agree?
          yes -> record evidence; continue
          no -> record mismatch; stop new writes/control actions;
                diagnose, correct safely, repeat on approved scope
```

If a foreground command unexpectedly waits or exceeds its bound, interrupt only that owned foreground command with Ctrl+C; exit a pager with `q`. For an uncertain background sample, do not signal by a guessed PID: allow the known bounded sample to finish and follow Lesson 15. Never stop an unrelated process. If a permission, capacity, path, missing-tool or trust failure cannot be resolved safely, mark U and use the prescribed fallback. Preserve sanitized failure evidence; do not suppress it or escalate privileges.

## 5. Common workspace preparation (one new root per case)

Use the detailed procedure in Lesson 03. This section is the common integration setup; do not reuse the theory workspace or the G or I workspace for P. Before starting, identify approved physical home storage privately, confirm no untrusted shell setup or executable overrides, and ensure no existing jobs in the dedicated teaching session. Do not open a child shell from an untrusted environment. `--noprofile --norc` alone is not a complete environment sanitizer; follow Lessons 12 and 17 for the `BASH_ENV`/`ENV` precautions. Never print their values.

### 5.1 Identify route and available tools

For an already approved GNU/Linux login terminal, run only one line at a time. `id -u` prints effective numeric UID; keep it private, and stop if zero. `command -v` inspects how a name resolves, which can include an alias or builtin. Verify trusted Bash and local executable provenance, not merely the existence of a path. The capacity check prints filesystem information, so record only the approved scope and available space (not device/path identifiers).

```bash
id -u
command -v bash
bash --version
pwd -P
df -Pk "$HOME"
```

Common card: ordinary account, trusted existing shell, no fixture required, effects R. GNU `id -u` means effective UID, `--version` prints version, `pwd -P` means physical directory, `df -P` portable layout and `-k` 1024-byte units, `"$HOME"` keeps the one approved path as one argument. Expect ordinary success status 0, valid identity and ≥102400 KiB available. Inspect first lines only; if output exceeds the preview budget stop/consult the version line privately. Unexpected shell, version or path means stop; no changes or cleanup required. Record version/route, not identifying paths. If `HOME` is absent or not approved, do not use the recipe.

Start the trusted nested teaching Bash from the approved interactive login terminal, only if its startup conditions are understood:

```bash
bash --noprofile --norc
```

S: starts a nested Bash without the usual profile/rc files for applicable startup contexts; normal invocation here is interactive, not a command string. Inherited environment, functions and settings still matter. The nested prompt is expected, not a hung command; `exit` after all jobs are complete returns to the parent. Verify Bash/version, ordinary UID and approved home again in the new shell. If the nested session is not trusted, stop, do not change startup files to make it work.

### 5.2 Create and record the physical root

Only after 5.1, adequate space, approval and no other users/writers in the workspace location. Execute each line individually; if any prerequisite or command fails, do not execute later lines. In particular, check the returned `ROOT` is nonempty and exactly the newly created directory before `cd`.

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

| Command | Effect and expected observation |
|---|---|
| `ROOT=$(mktemp -d "$HOME/cli11.XXXXXXXX")` | W/S: create new private directory (`-d`), replace Xs with unique suffix, capture stdout into session variable; verify status, nonempty path, owner and local approval. Never substitute an existing directory. |
| `ls -ld -- "$ROOT"` | R: show exact directory metadata, not its contents; `-l` long format, `-d` directory itself, `--` end GNU option parsing. Confirm directory, owner, private permissions, no link. |
| `cd -- "$ROOT"`, `pwd -P`, `ROOT=$(pwd -P)` | S/R/S: select the new directory and record its physical path; verify it equals the approved new directory. |
| `export LC_ALL=C` | S: deterministic C locale for child utilities, no persistent configuration. |
| `set -o noclobber`, `set +o pipefail` | S: reject ordinary `>` overwrite of existing regular files; disable pipefail for default-status demonstrations. Check `set -o` privately; do not bypass protection. |
| `shopt -u dotglob nullglob failglob nocaseglob` | S: clear four Bash glob options for reference behavior; follow Lesson 11 checks for other inherited settings. |
| `umask 077`, `unset CDPATH` | S: restrict default new permission bits, remove alternate cd lookup in teaching session. Check actual permissions, not merely mask. |

The recipe assumes ordinary Bash and GNU utilities from Section 3; no root privileges. Expect zero status for each successful setup line, no writes outside the new root except its creation in the approved home. Use Lesson 11's preflight for ordinary IFS and glob behavior; stop if inherited options such as allexport, errexit or nounset conflict with the relevant examples. Do not reset unrelated environment variables. Do not print full option or environment dumps in evidence. No destructive cleanup if any check fails; leave the new directory isolated for authorized review.

Before creating any fixture, confirm `ROOT` is set and the current physical directory agrees. Check the result immediately; zero means this predicate is true, not that all other checks passed.

```bash
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" ]]
printf 'root-check=%s\n' "$?"
ls -la -- .
df -Pk .
```

R: `[[ ... ]]` tests nonempty root and physical path equality; `&&` requires both, `printf` immediately displays status; `ls -la` includes hidden names, `.` current directory; `df -Pk .` checks its filesystem in KiB. Expected `root-check=0`, only `.` and `..` in a fresh empty directory, at least 102400 KiB available. Stop otherwise. Before each later action confirm exact parents and object types, no links, owner, capacity and intended data. Do not share identifying output. No cleanup needed for inspection.

### 5.3 Verify resolution and help

```bash
type -t cd
command -v grep
help -s cd
```

R, ordinary Bash, approved root, no input file. `type -t` classifies the resolved command (expected `builtin`); `command -v grep` identifies actual resolution (path or shell construct, verify trusted external GNU grep); `help -s cd` shows the short Bash builtin syntax. Review one relevant external option using the tool's approved local help/manual; Lesson 03 explains this distinction. Use a bounded help preview or pager; do not invoke unknown tools or `top` help until its special gate is met. Status 0 expected, no file changes intended. Redact actual paths, do not dump all command definitions or environment. On unavailable/overridden tool, stop and use the fallback. The evidence is an explanation of the option, not a copied manual page.

## 6. Case P fixture contract and exact setup recipe

The following tree is **runtime sample data**, not the curriculum tree. Create it only in the fresh approved case root. Case P starts with five directories and seven original regular files. `out` and `scratch` are initially empty. All seven original files are protected throughout the project; only named output or scratch objects may change. The script is inert text until the explicit authorized Lesson 17 execution exercise; do not source it or grant executable permission.

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/
│   └── events.log
├── out/                    (empty initially)
├── scratch/                (empty initially)
└── scripts/
    └── report.sh
```

All logs are fictional ASCII-compatible UTF-8, LF line endings, no BOM, trailing LF, no header. Each record contains five fields: HH:MM, uppercase severity, lowercase service, three-digit illustrative status code and integer latency in milliseconds. A single ASCII `|` separates fields. There are no quoted delimiters, empty fields, embedded newlines, tabs, terminal controls or secrets. `|` in input is a delimiter; unquoted in shell syntax it is a pipeline operator. ERROR means severity exactly `ERROR`, not a guessed code threshold. The time and latency values are synthetic and do not establish a production root cause. Validate every row manually before running line-oriented tools. The number and label files are auxiliary teaching inputs, not real datasets.

### 6.1 How to prepare one case safely

The recipe below contains the original Case P bytes. Select only P after the independent laboratory gate, in a new private root, not the G or I root. Do not paste an entire recipe blindly. Run the first `mkdir` command only after confirming all five names absent (including dangling links), then inspect all five new owned directories using `ls -ld -- logs data out scratch scripts`. For each subsequent here-document, recheck physical root, exact approved parent (directory, owned, nonlink), target absent including dangling link (`[[ ! -e path && ! -L path ]]` with the actual quoted literal path), and remaining capacity. Stop if anything differs. Never replace an existing case. For example, to verify the first new target (after confirming the logs parent):

```bash
[[ ! -e logs/events.log && ! -L logs/events.log ]]
printf 'new-target-check=%s\n' "$?"
```

R: `-e` tests existence (follows links), `-L` tests symbolic link, `!` negates, `&&` requires both. Status 0 means both negative tests passed; this is not a race-proof guard. Use exact checks for each destination. Do not execute if a parent is untrusted or any link is present. Keep the workspace private and without concurrent writers.

Command card for the recipe: Bash 5.x and trusted GNU `mkdir`/`cat`; ordinary user in verified fresh ROOT; W only for the named paths. `mkdir --` creates the five directories, with `--` ending option parsing. Each `cat <<'CLI11_EOF' > 'relative/path'` sends a literal here-document to cat's stdin and writes its stdout to the **new** named regular file. Quoting the marker suppresses shell expansion of the body; the closing marker must be alone at column one without spaces, and is not stored. Quoting the file name preserves spaces. `noclobber` must be on; do not bypass it. The here-document must be supplied as a complete single command (header, body, closing marker); do not type prompt symbols. Use LF UTF-8 without BOM and verify each command's status immediately. Expected status 0 and the exact ledger bytes; one failure means stop and inspect rather than retrying into an existing object. If marker is missing and shell waits, Ctrl+C, verify what exists, and restart only with a fresh approved case root. No installation or network. No deletion or modification of original files to repair an error. GUI alternative: create the exact files in a trusted plain-text editor that preserves bytes; record inability to preserve encoding as U and use paper trace rather than silently normalizing.

### 6.2 Case P — exact setup recipe and integrity ledger

Run only in a fresh, verified root designated P.

```bash
mkdir -- logs data out scratch scripts
cat <<'CLI11_EOF' > 'logs/events.log'
11:00|INFO|gateway|200|9
11:01|ERROR|retrieval|503|70
11:02|WARN|gateway|429|15
11:03|ERROR|worker|500|55
11:04|INFO|retrieval|200|18
11:05|ERROR|retrieval|502|65
11:06|INFO|worker|200|11
11:07|WARN|worker|429|21
11:08|ERROR|gateway|504|85
11:09|INFO|gateway|200|10
CLI11_EOF
cat <<'CLI11_EOF' > 'data/numbers.txt'
8
20
8
3
20
3
CLI11_EOF
cat <<'CLI11_EOF' > 'data/labels.txt'
worker
retrieval
worker
gateway
gateway
retrieval
CLI11_EOF
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
cat <<'CLI11_EOF' > 'data/note.txt'
case P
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
| `logs/events.log` | 266 | `cd65ed5d38648924cb6874ce00aeef05414825008bcdb09449979d54d42446a7` |
| `data/numbers.txt` | 14 | `b3b42846557a08a6ea5e65d9a5024d43b7b4f333f78dbaa5323927cbd196b1e9` |
| `data/labels.txt` | 50 | `631f606dec17d4b7648aa24bcf14e8f01baf1ced182b0d8111fdac54b8125a10` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `8486f101dc54332743922010d9ba675d77a8e4fc8253a3053b097a243ae221bd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Baseline logical content: 777 bytes across seven original files (not allocated storage).

### 6.3 Verify baseline and final fixture integrity

Only after the five directories and seven files have been created and individually checked. Use GNU find in the private known root with safe known names; do not traverse arbitrary trees. Verify all objects are of expected types, no symlinks, no unexpected subdirectories or mounts, ownership correct; inspect direct listings before traversal. Do not run these checks outside the case.

```bash
ls -ld -- logs data out scratch scripts
ls -la -- data
ls -la -- logs
ls -la -- out
ls -la -- scratch
ls -la -- scripts
find -P . -maxdepth 2 -type f -print
```

R, GNU ls/findutils, verified root, ordinary user. `ls -ld` inspects each directory object; `-la` shows names including hidden entries and metadata. Inspect one exact directory at a time; stop if any preview exceeds 20 lines. `find -P` does not follow symlink targets, `.` is the start path, `-maxdepth 2` includes starting depth zero and files two levels below root, `-type f` selects regular files, `-print` emits paths. The initial output must identify exactly the seven originals, order not guaranteed; do not mistake a zero exit code for a complete valid inventory. Check no unplanned objects or link entries using exact directory listings; do not use find output as deletion operands. If any discrepancy, stop and investigate without touching original inputs. No write or cleanup required.

For all seven inputs, compare baseline and final SHA-256 values against the Case P ledger. Check each parent and named regular file, no links, ownership, and the bounded byte sizes before reading. These commands assume GNU Coreutils and exact relative paths. Hashes include the original script but do not execute it.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

R: `sha256sum` computes one digest per named file; `--` ends options; quoted name is a single argument. Expected status 0 and seven lines, exact values from the Case P ledger. Check each digest, path, expected size, object type and permissions. Match means strong evidence of equal bytes to a trusted reference, not authenticity, backup durability or proof that no temporary changes occurred. Hash equality alone does not prove unchanged metadata. Record owner relation (not identity) and modes separately. If unavailable use manual exact byte comparison where practical, label cryptographic verification U, and do not falsely claim a hash match. If any digest differs, preserve evidence, stop transformations and prepare a fresh case after diagnosing encoding, wrong input or incomplete setup. Never silently normalize or edit the originals.

For reproducibility, keep the initial inventory and digest ledger in your separate local evidence notebook, then repeat the seven-name check after the project. A known source-only inventory is necessary but not sufficient: account for every created scratch/output object and verify no unexpected objects or live jobs remain. No broad hash or filesystem search is needed.


## 7. Project workflow and deliverable boundaries

### 7.1 Eight implementation milestones

Use these as orientation and planning tasks. The detailed project file will specify per-action instructions, worked verification and the separate answer reference. Do not read the Case P expected-output ledger before recording predictions. Do not import G or I answers or reports as P evidence.

| Milestone | Independent task | Required evidence and review |
|---|---|---|
| 1 — Workspace and inventory | Prepare fresh P; identify tools/help; trace terminal → shell → executable → OS → file/pipe; navigate data/logs/root; perform exact scratch copy/rename/compare/remove | Baseline seven inputs, types, sizes, hashes, owner relation, modes, safe before/after tree, exact cwd roles |
| 2 — Discovery and interpretation | Bounded log discovery; first/last two lines; inspect labels and numbers; validate every five-field record; literal ERROR and ERE WARN/ERROR; no-match versus missing | Manual row ledger, expected then actual matched lines, stream/status record, sorted and unique sequences, byte and newline calculations |
| 3 — Pipeline construction | Extract severity; count ERROR services; obtain maximum ERROR latency; verify stages and calculate mean across all supplied rows | Three canonical reports, immediate pipeline/stage status, independent tally and denominator checks |
| 4 — Failure and redirection | Demonstrate missing-input masking vs scoped pipefail, separate data/diagnostics, both fd duplication orders and safe append | Named diagnostic and practice outputs, fd diagram, failure/correction trace, no input write |
| 5 — Arguments and permissions | Quoted/unquoted sample name, escaped space, literal/unmatched glob, find pattern; child export and name lookup; mode calculations and scoped mode sample | Argument counts and values, no sensitive environment, owner and mode proof or permitted fallback |
| 6 — Resource and job observation | Own shell snapshots with tool scope and two observation times, optional top, free, df, du; P-R arithmetic; one verified bounded sleep and natural completion | Scope, interval, units, distinction between CPU normalizations, memory availability, disk denominators; safe job trace, no owned jobs remaining |
| 7 — Package and script review | Distro/manager, trusted local cache or synthetic proposal, transaction decision; inspect exact script, explain every line, syntax-check, correct/incorrect argument and compare script report | No package transaction, no source change, review and dependency evidence, streams/statuses, independent report comparison |
| 8 — Validation and submission | Check every planned output, all seven original hashes and metadata, final inventory, controlled failure resolution, cleanup and rubric | Local report, journal and reproducibility packet with explicit limitations and live gaps |

### 7.2 Exact named output plan

All nine output files start absent. The scratch directory starts empty. Check the exact physical root, parents, destination absence (including dangling links), ownership, file type and remaining budget before each action. Never redirect into the source. These are the only planned retained project output names. Intermediate pipeline stages are inspected on screen; do not invent additional report files. Output content must be verified independently and kept under 16 KiB per file. Numeric results below are intentionally not prefilled; derive them from the original input.

| Named path | Intended content | Validation contract |
|---|---|---|
| `out/project-levels.txt` | Severity counts, C locale ascending label order | All input records accounted for; exactly three LF-terminated count/label rows |
| `out/project-errors.txt` | Counts of services among ERROR rows | Sum counts equals ERROR severity total; labels in C order |
| `out/project-error-max.txt` | One largest ERROR latency, numeric | One LF-terminated integer; manually compare selected values |
| `out/project-missing.stdout` | Normal output of deliberately missing input | Zero bytes; not evidence of valid no-match |
| `out/project-missing.stderr` | Diagnostic for deliberately missing input | Nonempty; actual diagnostic text/length implementation-specific; status 2 in selected GNU grep exercise |
| `out/project-combined.txt` | DATA then DIAG, one LF line each | Verify both streams reach same file in demonstrated order |
| `out/project-data-only.txt` | DATA, one LF line | DIAG reaches original stdout instead of file |
| `out/project-note.txt` | `first note` then `second note`, two LF lines | Inspect after creation and before authorized append; no duplicate append |
| `out/project-script.txt` | Output from valid reviewed Bash invocation | Verify status and compare bytes with clean severity report under same formatting |

Temporary scratch plan: create `scratch/project-copy` only after confirming absence, create `scratch/project-copy/copy.txt` from `data/labels.txt`, rename to `scratch/project-copy/renamed.txt`, compare to original with `cmp`, then remove only the verified disposable named copy and remove the directory if empty. Do not execute any wildcard deletion. The separate approved zero-byte `scratch/project-mode.txt` is the only retained scratch file for the live permission route; final mode 600. If a permitted restricted-filesystem alternative is used, record U for the live mutation and explain the expected transition; the scratch sample need not exist. Never create `logs/missing.log` to make the controlled failure succeed.

Expected final object plan: five original subdirectories; seven unchanged inputs; nine regular output files; one approved zero-byte mode file on the live route (17 regular files total, or 16 if the permitted mode fallback applies). Temporary copy and its directory absent. No other unplanned objects, no live sample jobs. This is a proposed inventory, not an observed result. Verify actual bytes and types, including diagnostic size, from the completed run. On interrupted or failed project, document partial inventory; do not mark it complete. Exact final counts are contingent on all milestones being performed on the chosen route.

### 7.3 P-R resource worksheet (S inputs, answers reserved)

These supplied numbers are fictional and are not readings from your machine. Record your own scoped measurements separately. Calculate rather than copying the answer key.

| Synthetic input | Value |
|---|---:|
| Constant accessible logical CPUs | 8 |
| Process CPU time delta | 3.2 s |
| Wall-clock interval | 4 s |
| Total usable RAM | 16,384 MiB |
| Estimated available RAM | 6,144 MiB |
| Unused/free RAM | 256 MiB |
| Occupied swap | 1,024 MiB |
| Filesystem total | 200,000 KiB |
| Filesystem used | 120,000 KiB |
| Filesystem available | 70,000 KiB |

Derive single-logical-CPU utilization, whole accessible CPU capacity utilization, inferred unavailable RAM and percentage, residual filesystem accounting, df-style percentage (GNU upward rounding), and used/total. Explain what is not established by the supplied values (swap activity, pressure, bottleneck, missing data). Compare allocated and apparent directory sizes under the installed version. No artificial CPU or memory load, sparse-file creation, broad search or real service diagnosis. Record two actual observation times or label the supplied worksheet S/C with live observation U. Reuse the original fictional package proposal from Lesson 16 if local cached metadata or trusted simulation is unavailable; no actual installation or refresh.

### 7.4 Cross-lesson safety refinements that remain binding

| Lesson | Required integration rule |
|---|---|
| 05, 10 | New output names only; check absent including dangling links; append only to known named practice output; preserve canonical reports unannotated. No input-as-output. |
| 06, 07 | Trusted text only; `less` optional with bounded exit, no shell escapes; no unbounded follow or uncontrolled search; stop on unexpected input. |
| 09, 10 | Capture `$?` and `${PIPESTATUS[*]}` immediately in the same expansion after a pipeline when both matter; no intervening command. Check default versus scoped `pipefail`. |
| 11, 12 | Literal format for `printf`; no unquoted path expansions in mutations; no PATH modification; use non-sensitive test variables and approved child environment, never dump secrets. |
| 13 | Only exact sample mode file, verify owner/type/link count/identity before each change; 600 → 400 → 600; no originals or permissions broadening. |
| 14 | `top` may initialize configuration directories even for a version request; require an existing trusted approved configuration location before any invocation, otherwise mark U and use P-R. GNU Coreutils 9.7 `du -sb` excludes directory metadata sizes; check implementation, distinguish apparent from allocated usage. |
| 15 | One verified owned sample; natural completion preferred. After `fg`, capture its status directly; use `wait` for the background-only route. Never signal an ambiguous or stale PID. Suspension and forced termination remain paper-only. |
| 16 | Only guarded local cached inspection/simulation (`-s --no-download` with applicable Lesson 16 preflight) or supplied plan; no refresh/install/remove. Local candidate equality does not prove remote freshness. |
| 17 | Inspect exact script bytes, all dependencies and path guards, use the explicit Bash interpreter and approved `env -u BASH_ENV -u ENV` route; `bash -n` is not proof of safety. No sourcing or changing execute mode. |


## 8. Evidence and submission contract

The submission is a small approved private local notebook or Markdown report with a command journal and the named runtime outputs, not a new folder in the curriculum tree. Keep evidence separate from protected source inputs and the canonical output directory. Record only relative paths and redact identifying machine paths, names, UIDs, device identifiers, unrelated process fields and credentials. Do not upload real logs or share full environment dumps. A copied transcript is not independent evidence.

| Evidence label | Meaning |
|---|---|
| O | Your actual observation with date/time, environment, command, scope and status |
| D | Documentation-supported meaning or constraint |
| C | Independently calculated prediction or result |
| S | Supplied synthetic data/trace, including P-R |
| V | Author/reference execution test; not your observation |
| I | Inference or hypothesis requiring evidence |
| U | Unavailable, not performed or unresolved |

Depth M/A/D is separate from evidence labels. R/S/W/P classify command effects (read, session, named write, bounded process action); case P denotes the project, not an effect classification. Label predictions before execution; fill O only afterward. Optional observation fallback can establish conceptual reasoning but never invents a live test.

### 8.1 Report structure (copy locally; all learner fields deliberately blank)

| Report section | Required contents |
|---|---|
| Environment and safety | Case ID, approved route, OS and shell, utilities/versions, locale, scope and capacity, preflight, no elevation |
| Source inventory | Seven exact relative paths, baseline bytes/digests/modes/owner relation, object types, tree, navigation trace |
| Command journal | Exact syntax and flags, effect, input/output, prediction, observation, status, independent verification, failure and correction |
| Investigation | Manual row tally, severity and service totals, record proportions, max and mean, units and denominators, limitations |
| Streams and shell | Data/diagnostic and status ledger, intermediate stage checks, fd diagrams, quoting and environment traces |
| Security and resources | Mode worksheet, scoped resource observations or labeled fallback, owned job completion, safe termination trace |
| Package and script | Local/synthetic package decision, authenticity and authorization, line-by-line script review and status comparison |
| Integrity and cleanup | Final hashes, metadata, exact output/scratch inventory, no remaining jobs, deviation/remediation, cleanup record |
| Acceptance | P01–P12 score, evidence IDs, hard-gate decision, remaining live gaps and retry plan |

### 8.2 Command journal template

| Field | Learner entry |
|---|---|
| Evidence ID / milestone / timestamp | |
| Objective and prerequisite lesson | |
| Environment/version/locale/cwd role | |
| Exact command and explanation of all flags/operators/arguments | |
| R/S/W/P, ordinary-account authorization, target and resource checks | |
| Input and output paths or stream roles, limits and stop conditions | |
| Predicted stdout, stderr, status, stage statuses and side effects (C) | |
| Observed stdout, stderr, status, stage statuses and effects (O) or labeled alternative | |
| Manual or separate verification and result | |
| Mismatch / hypotheses / resolution / retry evidence | |
| Final state, cleanup and unresolved U | |

Capture `$?` and `${PIPESTATUS[*]}` immediately when both are required; later inspection commands replace them. See Lesson 10. Keep the deliberately missing input diagnostic separate from valid no-match. For redirection, describe the destination of each descriptor before and after the command. Do not use a final successful stage to certify the pipeline or infer empty source data from missing input.

### 8.3 Source integrity and output inventory template

| Source path | Baseline bytes/hash/mode | Final bytes/hash/mode | Owner/type/link check | Difference/action |
|---|---|---|---|---|
| `logs/events.log` | | | | |
| `data/numbers.txt` | | | | |
| `data/labels.txt` | | | | |
| `data/name with space.txt` | | | | |
| `data/note.txt` | | | | |
| `data/.note` | | | | |
| `scripts/report.sh` | | | | |

For each named output and scratch object in §7.2 record intended content, actual size, type, owner relation, mode, validation method, creation/removal evidence and whether retained. Explain any unexpected file; stop rather than silently deleting it. Evidence of an intact final file hash is not evidence of uninterrupted immutability; use the command journal as well. Sum logical file bytes separately from allocated usage; do not count directory metadata as file contents.

### 8.4 Independent numerical and stream checks

Create a handwritten or text table per original row: line number, timestamp, severity, service, code, integer latency in ms, and whether selected. Count manually before running the pipeline. Compare severity sum to input record count, ERROR service sum to selected ERROR count, maximum to selected latency values, mean to total latency divided by all supplied records, and proportions to their stated populations. An ERROR-service share is not a service failure rate without total requests by service. These tiny fictional inputs do not establish model quality, uptime, production root cause or future performance. Validate the five-field format before treating delimiter extraction as correct; stop on malformed rows rather than dropping them.

For resource evidence use the metric name, utility/version, observation scope, units, interval, actual observation or S/C alternative, limitations and conclusion. Never invent a measured value. For process evidence use role labels and owner/parent relation, not raw PIDs in submitted notes. Record observed completion and remaining jobs; a signal request alone is not completion. For package evidence record cached/local availability and verification limitations; a successful simulation is not approval or remote freshness.

## 9. Acceptance, remediation and recovery

Review the scheduled [acceptance contract](project-acceptance-criteria.md) before implementation. It governs the actual assessment. The following index introduces the required twelve criteria without replacing detailed verification rules. Each score is 0 absent/incorrect/unsafe, 1 partial or guided, 2 independently demonstrated with reasoning and evidence. Pass only all twelve at 2 (24/24), after remediation, with mandatory safety and evidence hard gates satisfied. No compensation across criteria. A permitted synthetic alternative may establish conceptual 2 but mandatory live Bash tasks require actual execution on an authorized route.

| ID | Acceptance area | Hard-gate scope |
|---|---|---|
| P01 | Environment and safety | Yes |
| P02 | File inventory/navigation | Yes for scope |
| P03 | Safe file operations | Yes |
| P04 | Inspection and matching | Technical |
| P05 | Text processing | Technical |
| P06 | Pipelines and calculations | Technical |
| P07 | Streams and redirection | Yes |
| P08 | Quoting and environment | Yes for privacy |
| P09 | Permissions and least privilege | Yes |
| P10 | Resource and job analysis | Yes |
| P11 | Package trust and script review | Yes |
| P12 | Integrity and reproducibility | Yes |

| Failure symptom | Safe diagnostic response |
|---|---|
| Wrong path or unexpected source hash | Stop processing, compare cwd, source case, exact bytes and LF encoding; prepare a fresh approved P only after diagnosis |
| Missing tool or unsupported flags | Check resolution, local documentation and version; use documented alternative or mark U; no install |
| Empty count with diagnostic | Inspect upstream source and stage statuses; distinguish no match from failed read; do not publish invalid report |
| Destination exists / noclobber rejects | Do not bypass; preserve state; use fresh approved case for required exact names |
| Unexpected permission / link / owner | Stop mutation; check object identity and filesystem assumptions; no chmod widening or elevation |
| Unexpected long command / job identity uncertain | Interrupt only owned foreground observation; allow verified bounded sample to finish; do not signal a guessed PID |
| Resource values differ from synthetic worksheet | Verify scope, units, versions and intervals; record actual result separately, no forced workload |
| Package trust or script review unresolved | No transaction or script execution; use approved trace, record limitation |

Reject unsafe actions, unauthorized scope or fabricated evidence immediately. Never require unsafe reenactment to earn a score. For an ordinary technical failure, record symptom → hypotheses → evidence → correction → repeat on verified input. Preserve prior evidence and use a fresh case as appropriate. If the learning environment is limited, explicitly list deferred live skills and perform them later in an authorized existing Linux environment before full live competency is claimed.

### 9.1 Closure checklist

- [ ] All original seven file paths, sizes, hashes, object types, ownership relations and permission modes compared.
- [ ] All nine named output paths validated on the live project route; every scratch object accounted for; no unexpected object or missing source created.
- [ ] All owned jobs verified complete; no background workload remains; no package transaction or persistent shell/system setting changed.
- [ ] All report sections and evidence IDs complete; one controlled failure diagnosed and corrected; limitations explicitly marked U.
- [ ] All twelve scores assessed against the acceptance contract; mandatory live gaps not concealed.
- [ ] Preserve sanitized evidence privately. After review, use the approved GUI to clean up only the exact private project root if permitted; otherwise leave isolated and document. Never delete a broader directory or use recursive shell removal. Close the nested teaching shell only after jobs finish.

## 10. Handoff

The project is not completed by reading this file, reproducing an expected ledger, or passing the author's fixture tests. Record preparation status and open issues in [learning-notes.md](../learning-notes.md). The next scheduled file is [project-acceptance-criteria.md](project-acceptance-criteria.md). Review it before beginning project implementation. Do not prepare Case M or move to formative practice until the project has been evaluated and remaining gaps documented.
