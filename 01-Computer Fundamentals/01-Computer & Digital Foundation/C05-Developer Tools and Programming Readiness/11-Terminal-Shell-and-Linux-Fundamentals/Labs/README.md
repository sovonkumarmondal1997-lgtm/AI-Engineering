# Laboratory Orientation — Investigate Files, Logs and Streams in a Sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `Labs/README.md`  
**Version:** 1.0

[Module orientation](../README.md) · [Learning journal](../learning-notes.md) · [Final theoretical lesson](../17-shell-script-reading-and-execution-awareness.md) · [Guided lab](01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) · [Independent practice](02-independent-practice-and-evidence.md)

> **Mandatory boundary:** This laboratory is an ordinary-user exercise on small, fictional, trusted text files. It is not a production incident, security test, Linux administration task or installation guide. No elevated shell, real logs, confidential data, shared or synced workspace, links, host mounts, recursive deletion, uncontrolled searches, resource stress, actual package transactions or arbitrary scripts. If any precondition cannot be verified, stop and use the documented paper or approved alternative. A private directory is an organizational boundary, not OS isolation.

## 1. Purpose and learning outcomes

The theoretical lessons introduced individual commands and mechanisms. The laboratory phase connects them into a repeatable engineering investigation: establish the environment, identify inputs, predict behavior, observe small files, transform selected records, check streams and statuses, verify results independently, and preserve the inputs. A successful command does not prove the task was completed correctly. Your evidence must demonstrate that the result answers the intended question.

A fictional application emits a small pipe-delimited event log. You are asked to inspect its contents, identify severity and service patterns, produce summaries, explain a controlled failure, and verify that your investigation did not damage the source. You will also interpret permissions, resource observations, owned job completion, a package proposal and a prewritten report script. These are teaching tasks, not a basis for production diagnosis or performance conclusions.

By the end of both labs, you should independently demonstrate the module's M (mandatory mastery) outcomes, explain the A (awareness) outcomes, and leave D (deferred) topics for downstream study. In particular:

| Competency | Observable result |
|---|---|
| Environment and workspace | Approved route, verified physical root, known command implementations, bounded scope |
| File operations | Exact paths and names, before/after inventory, safe disposable copies, unchanged originals |
| Inspection and searching | Select the right preview and matching mechanism, distinguish absent match from error |
| Text processing | Correct sorted sequences, field selections, frequencies and independent arithmetic |
| Streams and pipelines | Predict data flow, capture statuses, preserve separate diagnostics, explain masking |
| Quoting and environment | Predict argument boundaries, demonstrate temporary inheritance, resolve command types |
| Security | Interpret ownership and modes, explain least privilege, restrict changes to approved sample |
| Resources and jobs | State scope and units, distinguish observations from hypotheses, verify owned completion |
| Packages and scripts | Review trusted-source proposal without installation, inspect and run only the reviewed script |
| Reproducibility | Evidence labeled correctly, expected versus actual compared, remediation and cleanup recorded |

## 2. Sequence, prerequisites and time budget

| Order | File | Case | Purpose | Planned focused time |
|---|---|---|---|---|
| 1 | This README | None until setup | Orientation, route, safety, evidence contract | Included in lab budget |
| 2 | [Guided lab](01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) | G | Follow guided phases A–F, explain and independently verify results | 2–4 hours |
| 3 | [Independent practice](02-independent-practice-and-evidence.md) | I | Construct your own workflow on fresh data; diagnose and verify | 2–3 hours |

Allow 5–8 focused hours for orientation, both labs and review together, across short sessions. These are study estimates, not limits on a single command. A command must remain within its own much shorter safety bound. Take breaks between phases; record state before closing the teaching shell.

After both lab gates, read [project orientation](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) before attempting the assessed project. Case P belongs to that later project; Case M belongs to the fresh module mastery check. Neither is a laboratory substitute. Do not prepare them now or use their results as lab evidence.

### 2.1 Entry diagnostic

Complete all 17 theoretical lessons and their practice before integration. Without looking at worked outputs, explain each question below. If you need help, revisit the linked lesson group and repeat a small permitted exercise.

| Lessons | Recall task before starting |
|---|---|
| [01](../01-terminal-shell-console-and-command-line-interfaces.md), [02](../02-windows-powershell-linux-shell-and-wsl-or-vm-options.md), [03](../03-safe-terminal-usage-sandbox-and-command-help.md) | Distinguish terminal, shell, executable and OS; choose an authorized route; name five safety checks. |
| [04](../04-pwd-ls-cd-and-path-navigation.md), [05](../05-mkdir-touch-cp-mv-and-safe-removal.md) | Resolve `../logs/events.log` from ROOT/data; explain a safe copy, rename and exact-target removal. |
| [06](../06-cat-less-head-tail-and-file-inspection.md), [07](../07-find-grep-and-pattern-matching-basics.md), [08](../08-sort-uniq-cut-wc-and-text-processing.md) | Select preview, discovery and matching tools; distinguish sorting, adjacent duplicates, fields and LF counts. |
| [09](../09-stdin-stdout-stderr-and-exit-codes.md), [10](../10-pipes-and-input-output-redirection.md) | Draw fd 0,1,2 and status; explain why a final stage may succeed when an earlier one fails. |
| [11](../11-shell-quoting-globbing-and-escaping.md), [12](../12-environment-variables-path-and-command-resolution.md) | Explain quoting, one argument versus three, PATH order and parent/child environment. |
| [13](../13-users-groups-permissions-chmod-and-least-privilege.md), [14](../14-ps-top-free-df-du-and-resource-inspection.md) | Derive octal 640; distinguish directory search access, available RAM, process CPU scope, df and du. |
| [15](../15-jobs-background-processes-and-safe-process-termination.md), [16](../16-package-installation-and-updates-from-trusted-sources.md), [17](../17-shell-script-reading-and-execution-awareness.md) | Explain verified child identity, signal versus completion, repository trust, syntax check versus safe execution. |

Entry gate: the earlier module prerequisites and theoretical safety-critical competencies must be satisfied. Record incomplete M tasks, revisit the relevant lesson and resolve them before attempting live integration. For a restricted route, explicitly distinguish conceptual preparation from live practice pending; never mark the gap complete merely because you can read a supplied answer.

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
| procps-ng `ps`, `top`, `free` | Scoped measurements | Synthetic G-R/I-R; approved GUI alternatives without exposing private process lists |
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

Use the detailed procedure in Lesson 03. This section is the common integration setup; do not reuse the theory workspace or the G workspace for I. Before starting, identify approved physical home storage privately, confirm no untrusted shell setup or executable overrides, and ensure no existing jobs in the dedicated teaching session. Do not open a child shell from an untrusted environment. `--noprofile --norc` alone is not a complete environment sanitizer; follow Lessons 12 and 17 for the `BASH_ENV`/`ENV` precautions. Never print their values.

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

## 6. Common fixture contract and exact setup recipes

The following tree is **runtime sample data**, not the curriculum tree. Create it only in the fresh approved case root. Each case starts with five directories and seven original regular files. `out` and `scratch` are initially empty. All seven original files are protected throughout the lab; only named output or scratch objects may change. The script is inert text until the explicit authorized Lesson 17 execution exercise; do not source it or grant executable permission.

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

The recipes below are the original supplied case bytes. Select **only G** for guided practice; select **only I** after the guided gate, in a different fresh root. Do not create both within one ROOT. Do not paste an entire recipe blindly. Run the first `mkdir` command only after confirming all five names absent (including dangling links), then inspect all five new owned directories using `ls -ld -- logs data out scratch scripts`. For each subsequent here-document, recheck physical root, exact approved parent (directory, owned, nonlink), target absent including dangling link (`[[ ! -e path && ! -L path ]]` with the actual quoted literal path), and remaining capacity. Stop if anything differs. Never replace an existing case. For example, to verify the first new target (after confirming the logs parent):

```bash
[[ ! -e logs/events.log && ! -L logs/events.log ]]
printf 'new-target-check=%s\n' "$?"
```

R: `-e` tests existence (follows links), `-L` tests symbolic link, `!` negates, `&&` requires both. Status 0 means both negative tests passed; this is not a race-proof guard. Use exact checks for each destination. Do not execute if a parent is untrusted or any link is present. Keep the workspace private and without concurrent writers.

Command card for both recipes: Bash 5.x and trusted GNU `mkdir`/`cat`; ordinary user in verified fresh ROOT; W only for the named paths. `mkdir --` creates the five directories, with `--` ending option parsing. Each `cat <<'CLI11_EOF' > 'relative/path'` sends a literal here-document to cat's stdin and writes its stdout to the **new** named regular file. Quoting the marker suppresses shell expansion of the body; the closing marker must be alone at column one without spaces, and is not stored. Quoting the file name preserves spaces. `noclobber` must be on; do not bypass it. The here-document must be supplied as a complete single command (header, body, closing marker); do not type prompt symbols. Use LF UTF-8 without BOM and verify each command's status immediately. Expected status 0 and the exact ledger bytes; one failure means stop and inspect rather than retrying into an existing object. If marker is missing and shell waits, Ctrl+C, verify what exists, and restart only with a fresh approved case root. No installation or network. No deletion or modification of original files to repair an error. GUI alternative: create the exact files in a trusted plain-text editor that preserves bytes; record inability to preserve encoding as U and use paper trace rather than silently normalizing.

### 6.2 Case G — exact setup recipe and integrity ledger

Run only in a fresh, verified root designated G.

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

### 6.3 Case I — exact setup recipe and integrity ledger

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

### 6.4 Verify baseline and final fixture integrity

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

For all seven inputs, compare baseline and final SHA-256 values against the appropriate case ledger. Check each parent and named regular file, no links, ownership, and the bounded byte sizes before reading. These commands assume GNU Coreutils and exact relative paths. Hashes include the original script but do not execute it.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

R: `sha256sum` computes one digest per named file; `--` ends options; quoted name is a single argument. Expected status 0 and seven lines, exact values from the matching G or I ledger. Check each digest, path, expected size, object type and permissions. Match means strong evidence of equal bytes to a trusted reference, not authenticity, backup durability or proof that no temporary changes occurred. Hash equality alone does not prove unchanged metadata. Record owner relation (not identity) and modes separately. If unavailable use manual exact byte comparison where practical, label cryptographic verification U, and do not falsely claim a hash match. If any digest differs, preserve evidence, stop transformations and prepare a fresh case after diagnosing encoding, wrong input or incomplete setup. Never silently normalize or edit the originals.

For reproducibility, keep the initial inventory and digest ledger in your separate local evidence notebook, then repeat the seven-name check after the lab. A known source-only inventory is necessary but not sufficient: account for every created scratch/output object and verify no unexpected objects or live jobs remain. No broad hash or filesystem search is needed.

## 7. Laboratory workflow and expected deliverables

```text
Readiness and safety gate
        |
Fresh G -> baseline -> guided phases A-F -> verification -> guided gate
        |
Fresh I -> baseline -> independent tasks 1-7 -> verification -> independent gate
        |
Both gates + all live prerequisites resolved -> project orientation (later)
```

Do not copy reports from G into I or reuse a mutated G workspace. For both cases the process is prediction → bounded execution → immediate status → independent verification → record and review. This file supplies common setup and the evidence contract only; activity-specific command sequences and answer cards belong to the two scheduled laboratory files.

### 7.1 Guided Case G — phases A–F

| Phase | Apply | Required evidence |
|---|---|---|
| A — setup/source identity | Lessons 01–05: environment, help, physical paths, hidden entry, named disposable copy/move/removal | Before/after tree, version/help/route record, initial hashes, navigation and safe modification check |
| B — inspect and locate | Lessons 06–07: bounded preview, validate five fields, discover log, literal and ERE matching, present/absent/missing cases | Discovery paths, preview, selected records, immediate statuses and diagnostic distinctions |
| C — verified transformations | Lesson 08 and introductory pipelines: lexical/numeric sort, adjacent versus global counts, bytes/LF, severity and ERROR service tally, max and mean latency | Manual tally before execution, intermediate results, final counts, denominators, arithmetic and assumptions |
| D — stream investigation | Lessons 09–12: status masking, separate streams, safe named output, append, redirection order, quoting and temporary environment | Descriptor diagram, redirection trace, status ledger, exact argument predictions and results |
| E — security/resource awareness | Lessons 13–16: owner-only sample mode, scoped resource observations/G-R, one owned job, cached/synthetic package plan | Permission worksheet, scoped resource table, job identity/status and completion, authorization rationale |
| F — script and closure | Lesson 17: inspect exact script, predict valid/invalid invocation, syntax check, safe interpreter execution, compare with manual results | Script trace, stdout/stderr/status, final seven hashes, output/scratch inventory, no outstanding jobs, cleanup record |

Do not open the guided answer card before making each prediction. Repeat any phase you cannot explain independently. A completed guided phase is not evidence of transferable independent mastery.

### 7.2 Independent Case I — tasks 1–7

| Task | Independent expectation |
|---|---|
| 1 | Fresh I root, verified inputs, inventory/navigation and a documented unfamiliar option |
| 2 | Safe exact-name copy/rename/compare/removal in `scratch/independent`, no wildcard or source mutation |
| 3 | Preview, discover, literal/ERE searches, present/no-match/missing statuses, sort/uniq/count verification |
| 4 | Build severity and ERROR-service pipelines independently, calculate proportions using error-record denominator, separate clean reports/diagnostics, controlled append and failure reasoning |
| 5 | Predict arguments, quoting, glob behavior and inheritance, inspect two command types; calculate permissions and use only the designated owner-restrictive sample or allowed fallback |
| 6 | Scope-aware live or synthetic I-R resource reasoning, safe job trace and optional one natural-completion sample |
| 7 | Review unapproved fictional package proposal, inspect and syntax-check exact script, validate permitted invocations, compare outputs and final hashes, confirm no jobs left |

The independent lab asks you to construct your own commands and reason before comparing its key. Do not memorize G results or use its outputs as I evidence. Record at least one controlled mismatch and its correction without permission weakening. If an optional observation is unavailable, use its specified synthetic alternative; if core Bash execution is unavailable, record live remediation pending. The later I file supplies its detailed tasks and withheld answer card.

### 7.3 Cross-lesson safety refinements that remain binding

| Lesson | Required integration rule |
|---|---|
| 05, 10 | New output names only; check absent including dangling links; append only to known named practice output; preserve canonical reports unannotated. No input-as-output. |
| 06, 07 | Trusted text only; `less` optional with bounded exit, no shell escapes; no unbounded follow or uncontrolled search; stop on unexpected input. |
| 09, 10 | Capture `$?` and `${PIPESTATUS[*]}` immediately in the same expansion after a pipeline when both matter; no intervening command. Check default versus scoped `pipefail`. |
| 11, 12 | Literal format for `printf`; no unquoted path expansions in mutations; no PATH modification; use non-sensitive test variables and approved child environment, never dump secrets. |
| 13 | Only exact sample mode file, verify owner/type/link count/identity before each change; 600 → 400 → 600; no originals or permissions broadening. |
| 14 | `top` may initialize configuration directories even for a version request; require an existing trusted approved configuration location before any invocation, otherwise mark U and use G-R/I-R. GNU Coreutils 9.7 `du -sb` excludes directory metadata sizes; check implementation, distinguish apparent from allocated usage. |
| 15 | One verified owned sample; natural completion preferred. After `fg`, capture its status directly; use `wait` for the background-only route. Never signal an ambiguous or stale PID. Suspension and forced termination remain paper-only. |
| 16 | Only guarded local cached inspection/simulation (`-s --no-download` with applicable Lesson 16 preflight) or supplied plan; no refresh/install/remove. Local candidate equality does not prove remote freshness. |
| 17 | Inspect exact script bytes, all dependencies and path guards, use the explicit Bash interpreter and approved `env -u BASH_ENV -u ENV` route; `bash -n` is not proof of safety. No sourcing or changing execute mode. |

## 8. Evidence contract — what to record and why

Use the [learning journal](../learning-notes.md) and an approved private local notebook or text editor. Evidence is not a new curriculum file or folder; keep it outside the sample outputs, separately from source fixtures. Do not include sensitive identifiers, full raw resource reports or screenshots containing unrelated information. Record the case label (G or I), relative path roles such as ROOT/data, utility family/version, command purpose and actual syntax, relevant conditions, status and verification. Every task needs prediction before execution and a separate result afterward.

| Label | Meaning | Example |
|---|---|---|
| O | Actual learner observation with command, version, cwd role, sample, status, time and result | Your own observed output of a scoped command |
| D | Documentation-supported statement | A tool flag's documented meaning for its implementation |
| C | Calculated or manually predicted result | A tally derived from the supplied records |
| S | Supplied synthetic input or trace | G/I source text, G-R/I-R resource inputs |
| V | Independently tested reference implementation (author test, not learner outcome) | Reference command verification in a lesson |
| I | Inference/hypothesis, not established fact | Suspected cause of an unexpected count |
| U | Unavailable, unresolved or not performed | No approved Linux terminal or missing optional tool |

Case I is the independent dataset; evidence label I means inference. They are not interchangeable. You may record an S input and C calculation together but do not relabel them O because the predicted result is correct. A reference test V never proves your own execution. A resource observation is scope- and time-dependent; never copy a fixed number as if observed. An unresolved observation cannot earn live credit simply by quoting the answer key.

### 8.1 Task evidence record (copy into your approved notebook)

| Field | Learner record |
|---|---|
| Evidence ID / case / phase or task / date or relative time | |
| Purpose / relevant lesson / depth M or A | |
| Route, shell, utility version, locale, physical cwd role | |
| Safety check / R-S-W-P class / approved scope / time bound | |
| Exact command or paper procedure / input roles | |
| Predicted stdout, stderr, status, side effects (C) | |
| Observed stdout, stderr, status, time and effect (O), or labeled alternative | |
| Difference / explanation / hypothesis (I) if needed | |
| Independent cross-check (manual tally, inventory, hash, mode, status, calculation) | |
| Cleanup / remaining objects or jobs / remediation | |
| Mastery score 0–2 / live gap U if any | |

Example of evidence structure, not a performed task: S describes a synthetic two-line file, C predicts two LF characters, O is reserved for your eventual actual count and status, and a second manual count cross-checks the answer. If you cannot run the utility, record U and keep the C result. Do not invent observed output, time, status or hardware metrics.

### 8.2 Stream and failure ledger

| Command purpose | Prediction | Actual stdout | Actual stderr (sanitized) | Immediate status / stage statuses | Independent check | Resolution |
|---|---|---|---|---|---|---|
| Present match | | | | | | |
| Valid no match | | | | | | |
| Intentionally absent input | | | | | | |
| Successful pipeline | | | | | | |
| Earlier-stage failure | | | | | | |
| Script valid argument | | | | | | |
| Script invalid argument | | | | | | |

Expected GNU grep status conventions: 0 selected lines, 1 no selected lines, 2 ordinary error in the chosen exercises. Capture status before another command changes it; diagnose stderr separately. Do not assume all tools use grep's convention. The intentionally absent `logs/missing.log` must remain absent; verify absence before the relevant exercise. `ABSENT_TOKEN` is a supplied absent token. A zero final count does not distinguish absent input from a legitimate empty result unless the prior stage status and diagnostics are checked. Never hide errors simply to obtain a clean report.

### 8.3 Inventory and integrity record

| Relative input role | Baseline bytes/hash/mode | Final bytes/hash/mode | Owner relation and object type unchanged? | Difference / action |
|---|---|---|---|---|
| `logs/events.log` | | | | |
| `data/numbers.txt` | | | | |
| `data/labels.txt` | | | | |
| `data/name with space.txt` | | | | |
| `data/note.txt` | | | | |
| `data/.note` | | | | |
| `scripts/report.sh` | | | | |

List planned output and scratch objects separately, including expected sizes, whether retained or removed, and evidence of no unplanned changes. Preserve clean summaries separately from diagnostics and practice annotations. Do not treat a screenshot of a count as a complete investigation.

### 8.4 Calculation and resource evidence

Record original row numbers, selected fields, units, formulas, numerator/denominator, intermediate results and independent cross-check. Tally severity and service counts manually before running commands; count sum must agree with the intended record population. For proportions of ERROR services, denominator is total ERROR records, not total requests. For maximum and mean latency use manual arithmetic and label the sample scope. No advanced parser or scripting required. For resource tasks include environment type, tool/version, scope (process, guest, host, filesystem or directory), interval, unit and whether observation or synthetic. Never infer pressure or a bottleneck from one snapshot. See Lesson 14 and the corresponding case resource worksheet; the orientation does not reveal the case-specific answers.

## 9. Troubleshooting and recovery

| Symptom | Safe diagnosis | Do not do |
|---|---|---|
| Working directory unexpected | Verify physical root, read the exact intended path, stop if mismatch | Create or remove files in an unverified directory |
| Fixture byte/hash mismatch | Check exact case, LF/BOM, missing marker, wrong name; preserve evidence and create fresh approved root | Silently edit originals to fit expected counts |
| Search returns no lines | Distinguish pattern, absence and status; compare with manual scan | Assume empty means missing file or success |
| Pipeline shows zero or unexpectedly succeeds | Review each stage and immediate status, use scoped pipefail example | Suppress stderr or accept the last status alone |
| Redirection rejected | Preserve existing target; use the allowed fresh-case/name route after review | Bypass noclobber or overwrite an input |
| Permission denied | Verify owner, mode, path and policy; use approved alternative | Elevate, chmod 777, recursively change permissions |
| Utility unavailable/implementation differs | Check applicable local documentation and route, label U; use supplied trace | Install, upgrade or guess unsupported flags |
| Resource reading differs | Check scope, units, interval, implementation and synthetic versus observed | Diagnose production bottleneck from one number |
| Job not clearly identifiable | Do not signal; let the bounded known sample finish; follow Lesson 15 | Kill a guessed/reused PID or use forced termination |
| Package source not verified | Reject proposal; use paper decision | Refresh, install, clear locks or change repositories |
| Script review or syntax check fails | Stop, verify exact bytes and trusted environment | Run unknown code, source it or grant execution permission |

A controlled failure is useful evidence. Record expected and actual behavior separately, explain the correction, re-run only the approved bounded operation, and independently verify the result. A real unexpected system problem is not a laboratory exercise; seek authorized assistance rather than improvising an administrative fix.

## 10. Completion, mastery and handoff

Score each applicable task using the original 0–2 scale:

| Score | Meaning |
|---:|---|
| 0 | Cannot explain or demonstrate; result unverified |
| 1 | Requires guidance or has incomplete verification |
| 2 | Independently demonstrates or, where explicitly permitted, explains using a labeled fallback with reasoning and evidence |

All safety and evidence requirements are mandatory hard gates, not points that can be averaged away. For U tasks, document the gap, allowed alternative, remediation and retest. A permitted conceptual substitute is not a live observation; core live Bash gaps must be resolved before Stage 1 readiness.

| Gate | Required result |
|---|---|
| Guided G | All six phase groups A–F independently repeatable at 2 (12/12), one documented safe failure and resolution, all seven source inputs unchanged, no unplanned mutation or unsafe process control |
| Independent I | Every essential independent task at 2, complete independent journal, one diagnosed controlled mismatch, verified original inputs, all safety/evidence gates passed |
| Laboratory closure | All required tasks checked, any U documented with authorized remediation, no sample job left, outputs accounted for, evidence retained privately |
| Stage 1 readiness boundary | Mandatory live Bash tasks demonstrated; later project, formative practice and final mastery gates still required according to module README |

### 10.1 Before leaving a case

- [ ] Compare final input hashes/bytes, metadata and ownership relation against the baseline and reference ledger; label unavailable checks accurately.
- [ ] Confirm only planned scratch/output objects were created; inspect only the exact approved tree.
- [ ] Verify expected statuses and diagnostics, manual calculations and independent cross-checks.
- [ ] Verify the single owned sample completed and no jobs remain in the dedicated teaching shell; preserve its completion evidence.
- [ ] Save sanitized notebook evidence outside the case outputs and outside the curriculum tree. Do not upload real logs or private identifiers.
- [ ] Review cleanup plan. Prefer GUI trash of the **exact** private case directory only after checking its physical identity, ownership, contents, evidence preservation and no live sample jobs. Leave safely isolated and document if deletion cannot be verified; no recursive shell deletion.
- [ ] Close the nested teaching shell normally only after work and jobs are complete; `exit` returns to the parent shell when invoked in the correct nested session. Do not exit an important unrelated terminal.

Keep G and I evidence separate. Do not mark any lab complete on the basis of this orientation, the supplied fixtures, an author verification report, or study time. Update the module learning journal with scores, safety/evidence gate results and outstanding gaps.

### 10.2 Next scheduled file

Begin [01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md](01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) only after the orientation and readiness checks. Use the exact G recipe in Section 6.2 when the guided file instructs you to prepare the fresh workspace. Proceed to the independent file only after completing the guided gate or its explicitly documented conceptual alternative, with live gaps carried forward. Do not start the assessed project from this README.
