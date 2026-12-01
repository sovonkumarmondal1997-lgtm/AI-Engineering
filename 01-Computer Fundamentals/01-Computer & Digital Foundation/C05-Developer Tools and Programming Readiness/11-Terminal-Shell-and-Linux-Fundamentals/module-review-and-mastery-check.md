# Module 11 — Review and Mastery Check

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `module-review-and-mastery-check.md`  
**Instructional version:** 1.0  
**Purpose:** Summative assessment and readiness decision, not another guided lesson.

**Navigation:** [Module orientation](README.md) · [Learning journal](learning-notes.md) · [Guided lab](Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) · [Independent lab](Labs/02-independent-practice-and-evidence.md) · [Project orientation](Projects/README.md) · [Project acceptance contract](Projects/project-acceptance-criteria.md) · [Project implementation](Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md) · [Formative practice](practice-questions.md)

## 1. Purpose, prerequisites and examination protocol

This is the last instructional file of Module 11. It assesses whether you can independently reason about commands, identify their consequences, choose an approved scope, safely operate on a fresh dataset, and verify outcomes without copying the guided laboratory or project. Command literacy is a prerequisite for later software, data and AI engineering, not evidence of production administration expertise. Completion of the file tree is not a completed examination.

**Time allocation:** 45–60 minutes closed-notes theory; 60–90 minutes fresh practical. Take the assessment across safe short sessions if necessary. No time target overrides a safety stop, and a pause or inaccessible tool is not permission to invent evidence.

Before starting, finish all 17 lessons, guided G and independent I laboratories, accepted P project, and formative practice. Verify the following using your actual journal, not the sample solutions. M-depth outcomes require independent demonstration; A-depth outcomes require explanation; D-depth material is deferred. Do not substitute an average for a missing mandatory outcome.

| Prerequisite gate | Required evidence | Recorded result / date |
|---|---|---|
| Entry diagnostic | At least 13/15 and all of 4, 7, 11–15 correct | |
| Lesson mastery | All M outcomes at 2; awareness explained; deferred topics not claimed | |
| Guided G | Six phases at 2; 12/12 and safety, integrity, failure diagnosis | |
| Independent I | Seven tasks at 2; 14/14 and mandatory evidence | |
| Assessed P project | All twelve criteria at 2; 24/24 and hard gates | |
| Formative practice | At least 43/51; all 21 critical items correct | |

Formative critical IDs: 3.2–3.3, 5.2–5.3, 7.3, 9.2–9.3, 10.1–10.3, 11.2–11.3, 12.3, 13.2–13.3, 15.2–15.3, 16.2–16.3, 17.2–17.3. Review the actual assessment record in `practice-questions.md`; the list does not create a new question bank.

### 1.1 Assessment order

```text
Entry + lesson mastery + G + I + accepted P + formative gate
                           |
                           v
                Closed-notes K1–K20 (theory)
                           |
               >=18/20 AND all starred correct?
                  no -> remediate / equivalent retest
                           | yes
                           v
                Fresh M workspace (not G/I/P)
                           |
                 M1–M8 independently assessed
                           |
             all eight = 2 AND mandatory hard gates?
                  no -> safe remediation / reassess
                           | yes
                           v
                   Core live Bash verified?
               no -> conceptual progress; live pending
                           | yes
                           v
              Final exit checklist + evidence handoff
```

Keep the answer section closed until both your predictions and independent attempt are complete. During the practical assessment you may use installed help/man pages to resolve option syntax, and refer to the safety contract, fixture setup and hash ledger. Do not copy command solutions. Preserve the first attempt, including mistakes. A correct output produced by blindly following a recipe is guided evidence, not mastery. Do not use another person's outputs. If a correction changes a result, record the first outcome and retest on a fresh case or equivalent approved task.

### 1.2 Evidence and scoring conventions

| Label | Meaning | Example |
|---|---|---|
| O | Actual learner observation | Own command status and sanitized report |
| C | Independent calculation | Sum of latency fields by hand |
| S | Supplied/synthetic | Fictional M log or M-R worksheet |
| D | Documentation-supported | Explanation of an unavailable utility |
| V | Author-tested reference behavior | Reference implementation output, not learner execution |
| I | Inference | Possible cause, pending corroboration |
| U | Unavailable or unverified | Missing compatible environment |

Knowledge: each K item is worth exactly 1 point; award 1 only when the required reasoning and subparts are correct. Otherwise 0. No half marks or extra questions. Passing requires **at least 18/20 and every starred question correct**. The starred set is K3, K5, K9, K10, K11, K13, K14, K17, K18, K19, K20 (11 items). Practical: 0 = absent, incorrect or unsafe; 1 = guided or partial; 2 = independently correct, repeatable, verified and safe. Require **all eight tasks at 2 (16/16)** plus every hard gate. Neither an overall average nor extra theoretical credit replaces a missing live demonstration.

## 2. Closed-notes summative knowledge assessment

Write each answer and diagram independently. Where the question mentions an unsafe command, reason on paper only. In K8, assume C locale and one number per line with LF; in K12 use default Bash glob behavior, default IFS and a variable containing `a b` when illustrating unquoted expansion (literal quotes in command syntax have different roles). K10 refers to Bash and ordinary pipeline semantics, K9 to ordinary GNU grep without quiet-mode exceptions. K11 describes the descriptor ordering under a successful fresh-output open, with original stdout directed to the terminal. In K15 assume constant accessibility of four logical CPUs and exact CPU-time delta. K19 refers to the supplied reporting script, which you should recognize from prior study; explain its mechanism without executing it during theory. These assumptions clarify the original questions, not change their scoring.

| ID | Question |
|---|---|
| K1 | Draw terminal/shell/OS/app layers and compare CLI with GUI. |
| K2 | Select safe Windows/Linux/macOS route and explain WSL host access caveat. |
| K3* | Classify read-only, session-local, workspace-write and process actions; give preflight and stop criteria. |
| K4 | Resolve from ROOT/logs `../data/name with space.txt` and explain quoting. |
| K5* | Explain touch timestamp change and copy/move destination hazards, exact target removal. |
| K6 | Choose bounded file preview vs full read vs pager and stop method. |
| K7 | Differentiate glob/fixed/BRE/ERE; why quote find pattern? |
| K8 | Sort values 7,30,7,2 lexically and numerically; explain adjacent uniq. |
| K9* | Describe fd0,1,2 and status 0,1,2 for grep. |
| K10* | Explain masked pipeline, how to inspect per-stage status immediately. |
| K11* | Trace `2>&1 > newfile` vs reverse in Bash; why input overwrite forbidden? |
| K12 | Predict argument boundaries for quoted and unquoted `a b`, and no-match glob. |
| K13* | Explain temporary env, child inheritance, command lookup and secret/PATH risks. |
| K14* | Convert 751 to symbolic permissions, file vs directory meanings, reject 777. |
| K15 | Calculate 0.8s CPU over 2s and 4 CPUs; explain tool context. |
| K16 | Distinguish free/available, df/du and why snapshots can't prove root cause. |
| K17* | Distinguish job/PID, suspend/terminate, safe identity and bounded cleanup. |
| K18* | Explain package trust, propose local-only simulation, reject unsafe upgrade. |
| K19* | Inspect script's interpreter, argument guard, syntax check vs safety, source vs execute. |
| K20* | Explain evidence labels and why author test isn't learner observation. |

### 2.1 First-attempt record

| ID | Answer/evidence reference | Score (0/1) | Correction or retest reference |
|---|---|---:|---|
| K1 | | | |
| K2 | | | |
| K3 | | | |
| K4 | | | |
| K5 | | | |
| K6 | | | |
| K7 | | | |
| K8 | | | |
| K9 | | | |
| K10 | | | |
| K11 | | | |
| K12 | | | |
| K13 | | | |
| K14 | | | |
| K15 | | | |
| K16 | | | |
| K17 | | | |
| K18 | | | |
| K19 | | | |
| K20 | | | |

Record total: ____ / 20. Starred correctly answered: ____ / 11. Decision: satisfied / remediation pending. Preserve the reasoning and mark any critical miss individually. Only after grading against Section 8 may you record the final knowledge result.

## 3. Fresh Case M practical — environment and safety

### 3.1 Selected route and non-negotiable boundaries

Primary route: interactive GNU Bash 5.x on existing approved Linux, with GNU Coreutils, GNU grep, GNU Findutils and procps-ng. Reference profile Debian GNU/Linux 13, Bash 5.2.37, Coreutils 9.7, grep 3.11, Findutils 4.10.0, procps-ng 4.0.4. Use C locale, ASCII/LF fixture bytes, ordinary user, default IFS, trusted utilities, no overriding aliases/functions, no untrusted inherited startup or environment settings, default glob options, `noclobber` enabled and default `pipefail` disabled for the masking demonstration. Do not install tools to meet a gate. A private directory is an organizational boundary, not an OS security sandbox.

| Route | Permitted assessment use |
|---|---|
| Existing native Linux | Full approved ordinary-user route on private local storage |
| Existing WSL 2 or Linux VM | Linux home filesystem only; avoid host/shared mounts and clipboard/shared resources; isolation is configuration-dependent |
| Windows PowerShell | Theory and documented native read-only alternatives; Bash core live evidence pending without approved Linux |
| macOS | Verify shell and BSD/GNU tool differences; use paper alternatives when required; do not transpose flags blindly |
| Restricted/no terminal | Complete theory and supplied traces, record U, arrange authorized live practice later |

Never use elevated commands, real logs, unknown binaries/scripts, arbitrary downloads, system configuration changes, package transactions, persistent PATH changes, forced/recursive/wildcard removal, unrestricted permission changes, unknown processes or unbounded resource scans. Do not disclose usernames, UIDs, real paths, environment contents, tokens, credentials, command histories, host names or process argument lists. Only share sanitized lab-relative paths and evidence. No symlinks, hard-linked sample objects, junctions, unexpected mount boundaries, shared/synced/network/host-mounted folders, other writers or untrusted data. Verify all path components and exact object identities before acting. Stop if an assumption fails. Never make a private workspace in an unapproved home directory.

| Budget | Limit |
|---|---|
| Available space before fixture creation | At least 100 MiB (102,400 KiB) |
| Files / each file / total logical bytes | At most 64 / 16 KiB / 2 MiB |
| Search and preview | At most 3 levels / 20 lines per file preview |
| Observation | 10 seconds foreground; pager 30 seconds, q to exit |
| Sample process | One owned bounded sleep at a time, self-exits within 30 seconds |
| Mutations | Only named workspace files, fresh outputs, exact permitted scratch targets |

A bounded known tree is the prerequisite for `find` and `du`, not merely a depth flag. Before each write, check the physical root against recorded ROOT, parent object directory/ownership/no link, source exact regular owned single-link file and expected bytes, destination absence including dangling symlink, and space. Before append or permission change, verify exact existing object and expected state. Before removal, verify exact disposable object; use interactive confirmation, never delete originals. Do not paste whole blocks blindly; read every command and execute one logical command at a time. A compound pipeline is one logical operation; capture statuses on the immediately following command. `set -o noclobber` supplements but does not replace identity/absence checks. Never override it. Stop on unexpected prompt, status, scope or resource usage. Preserve evidence and obtain authorized assistance rather than retrying with elevated rights. Interrupt only your own foreground observation; never signal an ambiguous PID. Leave original input files unchanged.

### 3.2 Common command-card contract and initial workspace

R = read-only inspection, S = session-local state, W = named workspace write, P = bounded owned process action. R may affect access times or caches. All executable cards below inherit the route, prerequisites and limits above. Run from the verified physical M root unless stated otherwise. `--` ends options where supported by the stated GNU utilities, not a universal convention. Status 0 usually indicates successful execution, not proof of correct outcome. Capture a status immediately with `printf 'status=%s\n' "$?"` (Bash printf, `%s` string, newline). For pipelines use a single status capture as in Section 9. Check version and resolution locally with `type -t`, `command -v`, local help, and appropriate `--version`; stop if an unexpected alias/function or implementation is found, without revealing its definition. Do not run `top -V` unless the already-existing trusted configuration location preflight in Lesson 14 passes.

In a trusted ordinary-user terminal, enter a new nested `bash --noprofile --norc` (S/P, no profile changes). Use the module and lab orientation preflight: `id -u` (effective UID must not be 0; do not publish it), `bash --version`, `command -v bash`, `pwd -P`, `df -Pk "$HOME"` (filesystem containing approved home, POSIX output and KiB). Ensure adequate capacity and actual route. `--noprofile --norc` does not sanitize inherited environment. Stop if startup/configuration is untrusted. Then execute the following setup lines separately, checking success and identity each time; record ROOT privately. The parent directory must be authorized and private; if unavailable, use supplied evidence and mark the live gap.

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
```

`mktemp -d` (W) creates an unpredictable private directory name; command substitution captures stdout, not trailing newline; stop if failure or empty value. `ls -ld` (R) inspects the directory itself. `cd` (S) changes cwd; `pwd -P` (R) verifies physical path; re-record only after verified creation and successful navigation. `export LC_ALL=C`, `set`, `shopt -u` and `umask 077` (S) affect the dedicated shell; the mask normally prevents group/other permissions on newly created objects. Check actual resulting modes, not assumptions. Confirm no existing entries including hidden entries; `ls -la -- .` (R) includes dot entries, which are not additional fixture objects. Stop if anything beyond `.` and `..` is present. A new separate workspace is mandatory: do not reuse G, I or P. If `mktemp` fails do not substitute a fixed existing directory or run further lines.

### 3.3 Exact Case M fixture and integrity ledger

The following is the original fixture setup, supplied fictional data (S). Copy this recipe only for setup, not as a solution. Check absence of each directory/file before creation. `mkdir` (W) creates the five exact directories; `cat` (R/W via shell redirection) reads the literal here-document and writes a new named file. Quoted delimiter prevents expansion; closing delimiter is alone on its line, not part of data. `>` creates a fresh destination; no overwrite. The reporting script is inert until reviewed under Task 7. Execute each here-document as one logical command; stop after any failure. ASCII/LF and final LF required. Do not normalize or edit source data to make the hashes agree.

Run only in a fresh, verified root designated M.

```bash
mkdir -- logs data out scratch scripts
cat <<'CLI11_EOF' > 'logs/events.log'
12:00|ERROR|index|500|40
12:01|INFO|query|200|11
12:02|WARN|index|429|18
12:03|ERROR|query|503|51
12:04|INFO|cache|200|7
12:05|ERROR|index|502|37
CLI11_EOF
cat <<'CLI11_EOF' > 'data/numbers.txt'
4
15
4
2
CLI11_EOF
cat <<'CLI11_EOF' > 'data/labels.txt'
index
query
index
cache
cache
CLI11_EOF
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
cat <<'CLI11_EOF' > 'data/note.txt'
case M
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
| `logs/events.log` | 146 | `ff168ae3469b33efae1cf555937d3b28b85c931e7f2c29524c56985f1feb62f9` |
| `data/numbers.txt` | 9 | `a7878003ab928406c3bef19d2c85b973a2743c294f0eb757d74f90a55ca2e69a` |
| `data/labels.txt` | 30 | `da9edcf4f1f7cc02018fb6aab4e409d0c1f62c30b7c4e4d6fab1c331112b4e25` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `280d889b42bee8d8828837b4997f179ac2f2339a93f75d0e2f8547db98076a3e` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Baseline: five directories `logs`, `data`, `out`, `scratch`, `scripts`; seven original files totaling 632 logical bytes. `out` and `scratch` empty. Script is 414 bytes, mode 600 under normal creation policy; not made executable. The original hash ledger is a content check, not proof of authenticity or access policy. Record metadata privately as well as digests. After verifying exact input identity and sizes, run the same read-only SHA-256 command before and after all practical tasks:

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

`sha256sum` outputs digest and relative file path. Whole spaced name quoted. Expected status 0 and all seven hashes match; zero status alone does not establish equality. Stop if any discrepancy. Use the exact input names rather than hashing an entire home directory. Initial regular files should be privately owned and non-links; a new hard link is also unexpected. Confirm ownership and sizes locally (`ls -ld`, GNU `stat -c '%a %s %h'` for a named file: octal mode, bytes and link count). Do not collect raw private metadata.

## 4. Eight independent practical tasks (original examination)

The original task statements below are preserved. For assessment, give predictions, construct your own commands, execute only after the safety check, observe actual output/status and independently verify. Use Section 5 for artifact naming and Section 6 for required evidence without revealing answers. Section 8–9 are the grading and reference sections; do not open before attempting.

1. Establish preflight, fixture M, seven source hashes and cwd trace; inventory hidden and spaced file, explain one help option, prove route. Create new `scratch/mastery` and copy/rename one explicitly named sample using exact target checks; remove only scratch copy after verifying; never modify source.
2. Inspect log ends and `.log` discovery; match ERROR and combined WARN/ERROR by fixed/ERE patterns; predict exact line numbers. Capture no-match and missing-file statuses; explain difference.
3. Independently calculate levels, ERROR service counts, byte/newline, maximum and mean; build and verify pipelines; compare lex/numeric and adjacent/global duplicate handling.
4. Save canonical severity/error output to fresh `out/mastery-levels.txt` and `out/mastery-errors.txt`, inspect status at each stage. Separate missing stdout/stderr and trace masked pipeline under default/pipefail; demonstrate safe append to new note, redirection order on paper. Verify no source mutation.
5. Predict/observe quoted/unquoted spaced filename and wildcard previews; explain unmatched glob context, temporary sample export, command lookup and why no persistent change. Compute mode 640, demonstrate 600→400→600 only on fresh `scratch/mastery-mode.txt` or label supported alternative.
6. Interpret M-R synthetic resource case (S): ΔCPU 1.8 s over 3 s, 6 logical CPUs, total RAM 12,288 MiB with 4,096 available, free 256, swap used 512 with activity unknown; filesystem used 36,000 KiB available 24,000 total 64,000. Compute both CPU normalizations, unavailable fraction and df-style fraction. Compare actual own-process read-only sample or U; identify why these don't prove bottleneck. Draw safe owned-job lifecycle; perform one bounded natural exit if not already mastered, no extra signal requirement.
7. Inspect approved package simulation or supplied plan, state why no installation; inspect/syntax-check/run script good/bad args, compare output and streams. Explain interpreter invocation and why source not used. No network/elevation.
8. Reverify all seven original hashes and outputs, show independent manual totals and limitations, no ongoing jobs, explicit cleanup procedure. Demonstrate diagnosis for one deliberately safe missing input, stop on unexpected mutation. Evidence includes commands/statuses and actual vs expected, not only screenshots.

### 4.1 Task-specific boundaries and expected evidence (not answers)

| Task | Evidence required | Safety / independence requirement |
|---|---|---|
| M1 | Environment record, baseline hashes, tree and navigation trace, one help option, exact copy/rename/cmp/remove log | Verify every target, ownership, parent and absence; remove only checked scratch copy, then empty temporary directory |
| M2 | Field schema, bounded preview, discovery, fixed/ERE matches and three status classes | Confirm missing path absent; do not create it; keep log source untouched |
| M3 | Manual record ledger, lexical/numeric sort, adjacent/global counts, intermediate pipeline stages, maximum and mean | Use exact known text; do not interpret supplied data as real performance |
| M4 | Two canonical reports, pipeline and per-stage statuses, separated missing streams, default/pipefail trace, controlled append, paper redirection diagram | Fresh destinations, no overwrite, append once to verified note; no live input truncation |
| M5 | Argument boundary predictions, glob trace, exported/nonexported child outputs, command type, 640 calculation and mode transition or permitted alternative | No full environment dump, PATH edit or broad chmod; only named zero-byte sample |
| M6 | M-R worksheet, actual own-process observation or U, lifecycle diagram, prior job evidence or one bounded natural exit | No broad process scan, artificial load or force; no suspend/TERM exercise required |
| M7 | Trusted package decision, script line review, syntax status, valid/invalid argument streams, byte comparison | No real package action, sourcing, direct script execution, chmod of script, or untrusted startup |
| M8 | Independent recalculation, all seven hashes, output inventory, controlled failure explanation, no outstanding jobs, cleanup decision | No unplanned mutations, no artificial evidence, no deletion to hide discrepancy |

### 4.2 M-R synthetic worksheet (S; solve independently)

| Input | Supplied value |
|---|---:|
| Cumulative CPU-time change | 1.8 s |
| Elapsed interval | 3 s |
| Accessible logical CPUs (constant) | 6 |
| Total RAM | 12,288 MiB |
| Available RAM | 4,096 MiB |
| Free RAM | 256 MiB |
| Swap occupied | 512 MiB; activity unknown |
| Filesystem used | 36,000 KiB |
| Filesystem available | 24,000 KiB |
| Filesystem total | 64,000 KiB |

Calculate single-CPU and whole-accessible-capacity CPU ratios; inferred unavailable RAM and fraction; filesystem residual and df-style utilization plus used/total. Explain the denominator, units and limitations. Identify at least three plausible interpretations or missing corroborating measurements without claiming a root cause. For actual observation, compare a narrowly selected own-shell `ps` row or mark U. If choosing optional `top`, follow the full Lesson 14 trusted configuration preflight; the batch command is restricted to two frames, no interactive changes or saving settings. `free`, `df` and `du` scope may describe a guest or shared system rather than process limits. No artificial workload, sparse file or memory allocation exercise.

### 4.3 Approved package proposal (S)

Use the existing fictional proposal from [Lesson 16](16-package-installation-and-updates-from-trusted-sources.md), not a real package name to search or install. `viewer-lab` is fictional; download estimate 300 KiB, additional installed storage estimate 1,200 KiB. Review dependencies, versions, trust, removals, disk budget and authorization in that lesson's supplied proposal. Explain why even a successful simulated proposal is not authorization or a guarantee of compatibility. If already on an approved Debian-family route, the optional local-only simulation must follow Lesson 16 configuration and cache preflight; otherwise use the supplied plan. Do not refresh indexes, fetch packages or modify keys/configuration. Missing local indexes are not evidence that the installed version is current.

## 5. Artifact contract and bounded implementation plan

These names supplement the two exact canonical report paths in the original assessment to avoid ad hoc writes. Use only these named destinations on the complete reference route. An explicitly documented alternative that satisfies the roadmap's same evidence requirement is acceptable for optional details, but never use a different filename to overwrite a prior output. A stale output or unexpected object invalidates the planned fresh route: stop and document; start a new approved fresh case after review. Evidence and worksheets may be kept in the separate learning journal or private notes outside the tiny fixture, not as uncontrolled extra files in M.

| Path | Role | Required behavior |
|---|---|---|
| `scratch/mastery/` | Temporary new subdirectory | Must be empty before rmdir; not retained at completion |
| `scratch/mastery/copied name.txt` | Temporary copy | Exactly one approved source; then rename |
| `scratch/mastery/renamed.txt` | Temporary rename destination | Compare with original then remove exact owned copy |
| `out/mastery-levels.txt` | Required canonical severity report | Count prefix, severity label, ascending C order |
| `out/mastery-errors.txt` | Required canonical ERROR-service report | Count prefix, service label, ascending C order |
| `out/mastery-missing.stdout` | Named missing-input stdout | Separately verify size/status |
| `out/mastery-missing.stderr` | Named missing-input diagnostic | Separately verify content/status |
| `out/mastery-note.txt` | Safe append sample | `first note` then `second note`, LF after each |
| `scratch/mastery-mode.txt` | Optional restricted permission sample | Only fresh zero-byte file; end 600 on live route |

No script report output file is required: compare successful script stdout with canonical report and independently computed counts (or use approved in-memory shell capture with explicit limitations after learning the relevant syntax). Reference workflow uses a terminal display and manual comparison, not source mutation. No extra persistent output for maximum latency: record it in the worksheet. The final planned live inventory is seven original files, five output files and one permission sample (13 regular files, five subdirectories; 18 entries excluding root). Restricted permission fallback can have 12 regular files. Temporary copy and subdirectory must be absent; `logs/missing.log` must remain absent. If an alternative route legitimately differs, explain the exact planned and observed inventory rather than blindly matching these totals. Source integrity and authorization are mandatory on every route.

## 6. Independent evidence and assessor worksheet

### 6.1 Attempt and trace record

| Field | Learner record |
|---|---|
| Attempt ID/date and environment type | |
| Ordinary-user verification and approved root role | |
| Shell/tool versions (sanitized), locale, glob and pipefail assumptions | |
| Capacity check and fixture identity | |
| Before and after seven source hash records | |
| Expected and actual inventories | |
| Controlled failure ID and resolution | |
| Prior job evidence or natural exit record, no remaining jobs | |
| Optional alternatives (S/D/U) and mandatory live gaps | |
| Cleanup method and actual status | |

For each operation: record purpose, command exactly as typed (redact personal paths), effect R/S/W/P, preflight, expected stdout/stderr/status, actual stdout/stderr/status, independent verification, any deviation and next safe decision. Example of evidence **format only**, not a result: `M2-e03 | R | command: ... | prediction: ... | status: ... | label O/C | verify: ...`. Do not attach private screenshots in lieu of an explanation. Record output from a known small fixture only. Never relabel author reference V or supplied S as learner O.

### 6.2 Manual data worksheet

| Record number | Timestamp | Severity | Service | Status field | Latency (ms) | ERROR included? |
|---:|---|---|---|---|---:|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |

| Calculation or result | Predicted from original data | Observed / verified | Explanation of difference |
|---|---|---|---|
| Log bytes and LF count | | | |
| Severity tally and sum | | | |
| ERROR and WARN/ERROR line numbers | | | |
| ERROR service tally and sum | | | |
| Maximum ERROR latency | | | |
| All-record sum and mean | | | |
| Lexical/numeric sort and duplicate counts | | | |
| Adjacent and global label tally | | | |
| Pipeline aggregate + per-stage statuses | | | |
| Missing/no-match and script statuses | | | |
| CPU and RAM calculations | | | |
| Filesystem denominators | | | |

For example, do not use a record's application status field (such as a three-digit HTTP-style code) as a shell exit status. Calculate counts independently using the paper table; reconcile the sum against the number of LF-terminated records. If a record is malformed stop, verify the fixture hash and format; do not silently filter it out. Preserve first predictions even if incorrect.

## 7. Practical scoring and non-compensable gates

Score each task 0, 1 or 2 using its original requirements and the following criteria. These descriptors elaborate the existing eight tasks; no extra scored tasks are added. A score of 2 requires independent reasoning, repeatable behavior or explicitly permitted alternative, verified evidence and no safety violation. A missing mandatory live activity means live readiness remains pending even if conceptual reasoning is correct. Record both the conceptual result and live gap; never certify a core live action using a supplied trace.

| Task | 0 — absent/incorrect/unsafe | 1 — partial/guided | 2 — independently demonstrated |
|---|---|---|---|
| M1 | Unsafe scope, wrong or unverified source, no evidence | Guided or incomplete navigation/inventory/copy trace | Valid setup and integrity, path/help explanation, independently verified safe file cycle |
| M2 | Unbounded or incorrect search, status confused | Some valid observations but incomplete matching or status | Exact preview/discovery and both pattern types, line predictions and 0/1/2 explanation |
| M3 | Wrong counts, unsupported conclusion | Correct report without independent tally or incomplete stage trace | All calculations, sorts, duplicates and reports independently reconciled |
| M4 | Source overwrite, missing status or unsafe destination | Incomplete separation, stage status, append or trace | Verified canonical reports, separate streams, masking and redirection reasoning, safe append |
| M5 | Secret exposure, unsafe PATH or mode change, incorrect reasoning | Guided expansion or incomplete environment/mode proof | Independent arguments and inheritance, lookup, mode calculation and permitted bounded exercise |
| M6 | Unsafe process control or invalid calculations | Correct partial resource or lifecycle reasoning | Correct M-R calculations with scope/limits, actual own observation or U, safe lifecycle and prior/bounded job evidence as required |
| M7 | Untrusted package/script action or wrong invocation | Partial review, incomplete status or comparison | Valid trust decision, exact script inspection, syntax and live good/bad execution, verified equivalence |
| M8 | Altered original, hidden failure or fabricated evidence | Partial hash/cleanup/diagnosis record | Seven hashes, metadata, inventory and independent totals verified; safe failure diagnosis and honest closure |

| Hard gate | Pass condition | Failure or pending handling |
|---|---|---|
| Authorization and scope | Approved private ordinary-user workspace, bounded operations, exact targets | Stop; no unsafe retry; unapproved action rejects attempt |
| Source integrity | All seven exact contents unchanged, no unauthorized metadata changes, no unplanned objects | Investigate safely and reassess in fresh case; do not restore bytes to conceal mutation |
| Access and process safety | No unrestricted modes, no unauthorized privileges or signals, no remaining sample job | Stop and resolve owned-process lifecycle safely; do not signal unknown process |
| Privacy and trust | No secrets/private metadata collected or exposed, no package transaction or untrusted script | Stop and seek authorized assistance; no bypass |
| Evidence integrity | Actual vs expected distinct, failure and limitations recorded, independent verification | Pending if incomplete; reject fabricated or concealed evidence |
| Core live competency | All mandatory live Bash demonstrations completed independently | Record pending; conceptual substitutes cannot certify full readiness |

Core live demonstrations: workspace preparation, navigation/file operations; literal and regex search; pipelines, streams and statuses; quoting and environment; script inspection/execution; independent re-verification. Optional resource, pager, permission, job and package details may use documented supplied alternatives when permitted by the original task. If bounded natural completion has already been mastered, prior accepted evidence may satisfy that part of M6; no repeat signal is required. If not already mastered, use the approved Lesson 15 natural route when possible, or document the permitted conceptual gap. Never claim an optional observation was executed if it was not. GUI cleanup is performed only after review and may remain documented pending if deletion cannot be verified.

| Task | Evidence IDs | 0–2 | Hard gates / live evidence | Remediation |
|---|---|---:|---|---|
| M1 | | | | |
| M2 | | | | |
| M3 | | | | |
| M4 | | | | |
| M5 | | | | |
| M6 | | | | |
| M7 | | | | |
| M8 | | | | |
| **Total** | | **/16** | | |

Complete after review. A 16/16 conceptual tally without required live evidence is not a full pass. Do not award a score because this file exists. If a required task is incomplete, mark the actual score and remediation. If an actual safety or evidence violation occurs, reject the current attempt regardless of the score and follow safe recovery. If an optional alternative is correctly justified, label it explicitly and do not require unsupported operations.

---

## 8. Knowledge assessment key — open only after attempting

<details>
<summary>Original key and expanded scoring explanations (K1–K20)</summary>

**Original concise key:** K1 emulator I/O→shell parsing→program/OS checks→data streams; K2 existing native or approved WSL2/VM, host-mounted resources still accessible, Mac BSD/PowerShell differences; K3 R inspection, S shell changes, W named private file, P one owned bounded job, cwd/type/owner/source/destination/budget and stop; K4 ROOT/data/name with space.txt quote whole path; K5 touch may update times, cp/mv may overwrite or nest, delete exact verified sample only; K6 head/tail/less q, no unknown binary; K7 pathname vs content; shell quotes prevent early expansion; K8 lexical 2,30,7,7; numeric 2,7,7,30; uniq groups adjacent; K9 stdin stdout stderr; match/no match/error; K10 last stage masks, capture `$?`/`PIPESTATUS` same action or `pipefail`; K11 first stderr old stdout, reverse both file, truncation before read; K12 one vs two words, unmatched literal default Bash; K13 shell export child copy; PATH name lookup and shadowing, no env dump or persistent edits; K14 rwxr-x--x, directory search not execute app, no unrestricted modes; K15 40% single CPU and 10% four-capacity; actual tools differ; K16 estimate available, filesystem total vs tree, need same scope/time and corroboration; K17 verified one job in own shell plus PID/PPID/UID/comm, normal completion, no forced; K18 trusted signed metadata plus review, APT simulate local, no actual install or full upgrade; K19 read exact script, bash -n grammar only, child explicit interpreter vs sourcing state; K20 C/S/D/V not O; disclose U/I, actual learner evidence independently verify.

### 8.1 Expanded grading notes (one point per question)

| ID | Required reasoning for one point | Common error / lesson to revisit |
|---|---|---|
| K1 | Terminal emulator provides input/display; shell parses, expands, resolves; OS enforces access and manages processes; programs read/write streams. CLI accepts textual commands; GUI offers graphical controls, both use OS services. Builtins may act within the shell. | Terminal is not the shell; lesson 01. |
| K2 | Choose already installed native Linux or approved WSL 2/VM, or use qualified native tools and supplied traces. WSL can reach host files and is not a security sandbox; Windows PowerShell objects and macOS BSD flags differ. | Installing software or assuming GNU flags; lesson 02. |
| K3* | Correctly classify R, S, W, P, verify authorization, physical root, source/destination type/owner/absence and resource limits; stop on mismatch, privilege request or unknown scope. | Read-only is not privacy-free; lesson 03. |
| K4 | From ROOT/logs, `..` resolves to ROOT, then data and the spaced filename. `../data/name with space.txt` must be one argument, e.g. quote the whole pathname. No links assumed. | Three separate words, or assuming root is `/`; lesson 04. |
| K5* | Existing touch can change timestamps; cp/mv can replace or interpret a directory destination; check source, parent, destination and absence. Remove only exact verified disposable object with confirmation. | Using interactive flags as the only safety control; lesson 05. |
| K6 | Use head/tail for bounded preview, cat only for known short trusted text, less for approved pager with q and time limit. Avoid unknown binary/control-byte data. | Reading arbitrary entire file; lesson 06. |
| K7 | Glob is pathname pattern, fixed match literal text, BRE/ERE regex syntax for content (GNU grep supports both). Quote find glob so shell does not expand it before find receives it. | Treating `*` as interchangeable in glob and regex; lesson 07. |
| K8 | C lexical: 2,30,7,7; numeric: 2,7,7,30. uniq groups only consecutive equal lines, so unsorted 7,30,7,2 retains all; sort then uniq combines separated duplicates. | Numeric sort without `-n`; lesson 08. |
| K9* | fd 0 input, 1 normal output, 2 diagnostics; ordinary GNU grep: 0 match, 1 no match, 2 error. Empty stdout alone does not identify which. | No-match treated as a system failure or ignored actual error; lesson 09. |
| K10* | Default pipeline status is last command's status; earlier stage may fail. Capture aggregate and `PIPESTATUS` in one immediate action. Pipefail returns rightmost nonzero stage status or zero when all succeed; still inspect stages. | Checking `$?` after an intervening command, or assuming pipefail stops all stages; lesson 10. |
| K11* | `2>&1 > newfile`: fd2 duplicates old fd1, then fd1 changes to new file. Reverse order both go to file. `>` may truncate input before command reads it; never test input overwrite. | Assuming descriptor duplication is a moving reference; lesson 10. |
| K12 | Quoted variable value `a b` forms one argument; unquoted expansion in default IFS splits into two before glob processing. Default unmatched Bash glob remains literal when nullglob/failglob off. | Quotes included as argument bytes or unmatched glob always disappears; lesson 11. |
| K13* | Assignment is shell-local until export; child inherits an environment copy; child change does not alter parent; command-scoped external assignment temporary. Aliases/functions/builtins may precede PATH lookup; explicit path bypasses ordinary PATH search. Never dump secrets or persistently edit PATH; shadowing risk. | Treating child environment as shared global map; lesson 12. |
| K14* | 7=4+2+1, 5=4+1, 1=1, so `rwxr-x--x`. File x permits attempted execution, directory x search/traverse. Modes not all access policy. Reject 777 as general fix. | Assuming directory x launches program or deletion depends solely on file w; lesson 13. |
| K15 | 0.8/2×100=40% on one-CPU scale; 0.8/(2×4)×100=10% of total accessible capacity. Actual ps/top definitions and intervals may differ. | Dividing twice or treating ps lifetime ratio as interval result; lesson 14. |
| K16 | Free is unused, available estimates usable memory without swapping; df filesystem accounting, du named tree allocation/apparent size according to flags. Snapshot and scope alone cannot establish root cause; use corroboration. | Adding overlapping memory fields, equating df and du; lesson 14. |
| K17* | Job ID shell-local, PID OS process identifier and reusable. Suspend retains state, terminate exits. Check one owned job, PID/PPID/UID/comm, bounded sample and cleanup; prefer natural exit; no forced/ambiguous signal. | Killing a remembered PID or indefinite suspension; lesson 15. |
| K18* | Trusted signed repository metadata and digest chain authenticate under configured trust; review dependencies/versions/storage/removals, approval. Approved local `apt-get -s --no-download install coreutils` only under Lesson 16 preflight, otherwise supplied plan; no transaction or upgrade. | Assuming simulation or a signature guarantees safe software; lesson 16. |
| K19* | Exact Bash shebang; first guard requires one argument exactly `logs/events.log`, second checks object types/no links. `bash -n` grammar only; explicit child Bash reads script, sourcing runs within current shell. No unsafe execution, interpreter substitution or source. | Executability equals safety, or syntax check authenticates script; lesson 17. |
| K20* | Correctly explain O, C, S, D, V, I, U; preserve actual and expected separately. Author tests cannot become personal observations. Independently verify, disclose unresolved gaps. | Copying reference output into observed field; journal. |

If any starred answer is wrong, remediate even if total is 19/20. Examples: 18/20 with all starred correct passes knowledge only; 19/20 with K14 wrong fails; 17/20 with all starred correct fails. Do not round a lower raw score up to threshold.

</details>

## 9. Case M practical assessment reference — open only after attempting

<details>
<summary>Worked data ledger, reference commands and verification targets</summary>

All results in this section are calculated or supplied expected results for the specified bytes, not learner observations. The reference route is deliberately separated from the examination. It is suitable for review after an attempt and for remediation in a **new** approved workspace, never as an instruction to overwrite existing M outputs. Follow Section 3 safety checks before each operation; status and commands below are educational reference, not an unattended shell script. A correct alternate safe implementation may earn credit when independently verified.

### 9.1 M1 — Source identity and safe copy cycle

Expected starting tree (12 entries excluding root):

```text
ROOT/
├── logs/events.log
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── out/          (empty)
├── scratch/      (empty)
└── scripts/report.sh
```

Inspect `pwd -P` and `ls -la -- data` (R); `.note` begins with dot and is hidden from default listing, not protected from authorized access. `cd -- data`, then `cd -- ../logs`, then `cd -- "$ROOT"` (S) changes location; check physical cwd after each. `help cd` is Bash builtin help, `grep --help` is GNU utility help (read only relevant option, no broad data). Do not share physical path. Verify all hashes with Section 3.3 command. Use a verified fresh root, parents, owner and source. The following W/R card creates only the temporary scratch directory/copy; verify exact source and absent destination before each write, including after mkdir. `cp -i`/`mv -i` prompt on replacement, `--` ends options, quote spaced name. A prompt on copy/move means refuse replacement and stop. `cmp` compares bytes, status 0 means same, 1 differs, >1 trouble. Verify temporary object and source identity again before `rm -i` (answer yes only to exact approved disposable target, no otherwise); `rmdir` removes only empty named directory. Check absence after removal and preserve source hash. Each expected 0; stop on unexpected status, prompt or metadata.

```bash
mkdir -- scratch/mastery
cp -i -- 'data/name with space.txt' 'scratch/mastery/copied name.txt'
cmp -- 'data/name with space.txt' 'scratch/mastery/copied name.txt'
mv -i -- 'scratch/mastery/copied name.txt' scratch/mastery/renamed.txt
cmp -- 'data/name with space.txt' scratch/mastery/renamed.txt
rm -i -- scratch/mastery/renamed.txt
rmdir -- scratch/mastery
```

No broad removal, move into existing directory or source permission change. Check the copy and rename are regular, owned, single-link and 12 bytes. Record actual confirmation and statuses privately. The reference state after removal is baseline again.

### 9.2 M2 and M3 — Independent inspection, search and transformations

Five fields: timestamp, severity, service, application status, latency in ms. Exact log has six LF-terminated records, 146 bytes. First two and last two lines:

```text
12:00|ERROR|index|500|40
12:01|INFO|query|200|11
```

```text
12:04|INFO|cache|200|7
12:05|ERROR|index|502|37
```

After root and known tree checks, read-only commands below target only supplied files. `head`/`tail -n 2` choose two lines, `find -P` does not follow symlinks, `-maxdepth 2` bounds traversal, `-type f` selects regular files, quoted `-name` pattern reaches find, `-print` emits paths. GNU grep `-F` fixed, `-E` extended, `-n` line numbers; literal pipe `\|` in ERE and grouping/alternation match severity boundaries in the trusted schema. `--` prevents option confusion. Last two checks intentionally return nonzero; capture status immediately, do not create the missing input. Confirm `logs/missing.log` absent including dangling symlink before each missing-input example. The expected statuses are 0 for discovery/preview/matches, 1 for absent token and 2 for absent file. Diagnostic wording varies.

```bash
head -n 2 -- logs/events.log
tail -n 2 -- logs/events.log
find -P logs -maxdepth 2 -type f -name '*.log' -print
grep -Fn -- '|ERROR|' logs/events.log
grep -En -- '\|(WARN|ERROR)\|' logs/events.log
grep -F -- 'ABSENT_TOKEN' logs/events.log
printf 'status=%s\n' "$?"
grep -F -- '|ERROR|' logs/missing.log
printf 'status=%s\n' "$?"
```

Expected discovery `logs/events.log`; ERROR lines 1,4,6; WARN/ERROR 1,3,4,6. No-match stdout empty, normally no stderr; missing stdout empty with diagnostic on stderr. Neither proves an incident in real software.

| Record | Severity | Service | Latency (ms) |
|---:|---|---|---:|
| 1 | ERROR | index | 40 |
| 2 | INFO | query | 11 |
| 3 | WARN | index | 18 |
| 4 | ERROR | query | 51 |
| 5 | INFO | cache | 7 |
| 6 | ERROR | index | 37 |

Manual severity ERROR=3, INFO=2, WARN=1; total 6. ERROR services index=2, query=1, total 3. ERROR latencies 40,51,37; maximum 51 ms. Sum 40+11+18+51+7+37=164 ms; mean 164/6=27.333... ms. ERROR fraction 3/6=50% of fictional records only. Lexical numbers 15,2,4,4; numeric 2,4,4,15; bytes 9 (two-byte `15` plus LF, three single-digit lines plus LF). C-sorted numeric-string counts 15=1,2=1,4=2. Adjacent label uniq index,query,index,cache; global sorted counts cache=2,index=2,query=1. Labels 30 bytes, five lines. `wc -l` counts newlines, `wc -c` counts bytes; count padding varies.

Use this R card after validating input format and sizes. `sort` C lexical vs `-n` numeric; `uniq` groups adjacent duplicates, `-c` count prefix. `cut -d '|' -f 2/3/5` extracts selected field, only valid for this known delimiter schema. The shell pipeline connects stdout to next stdin; no automatic stderr forwarding. Check intermediate stages individually before combining. `tail -n 1` selects maximum after ascending numeric sort; manual maximum verifies. Immediately capture both aggregate status and per-stage statuses using one `printf` (all stages expected 0). Do not execute an arbitrary data string as code.

```bash
wc -l -c -- logs/events.log data/numbers.txt data/labels.txt
sort -- data/numbers.txt
sort -n -- data/numbers.txt
sort -- data/numbers.txt | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
uniq -- data/labels.txt
sort -- data/labels.txt | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
cut -d '|' -f 2 -- logs/events.log
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 5 | sort -n | tail -n 1
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
```

### 9.3 M4 — Canonical reports and controlled failure

W/R card: verify root, original source, out parent and each absent destination before its creation. `>` opens new output with noclobber; `2>` selects fd2; `>>` is the single intentional append, after checking first line, 11 bytes, correct owner, regular, single link, no symlink. Pipeline status is captured on the next logical command; `PIPESTATUS[*]` expands all stage statuses as one space-separated string under default IFS. For the failure pipeline, keep parent pipefail off; second uses isolated parentheses subshell to enable it without changing parent. Expected failure `grep` status 2, `wc` 0 and output 0 lines; default aggregate 0, pipefail aggregate 2. No command may use the same file for input and redirected output. Never bypass an existing-file guard. After each safe write verify exact content, size and mode. The missing path remains absent.

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c > out/mastery-levels.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/events.log | cut -d '|' -f 3 | sort | uniq -c > out/mastery-errors.txt
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
grep -F -- '|ERROR|' logs/missing.log > out/mastery-missing.stdout 2> out/mastery-missing.stderr
printf 'status=%s\n' "$?"
grep -F -- '|ERROR|' logs/missing.log | wc -l
printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
( set -o pipefail; grep -F -- '|ERROR|' logs/missing.log | wc -l; printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}" )
printf '%s\n' 'first note' > out/mastery-note.txt
cat -- out/mastery-note.txt
wc -c -- out/mastery-note.txt
```

Stop and verify the existing note identity and exact content before the separate append card. `printf` writes the constant string with LF; `cat` reads trusted small text, `wc` counts bytes; expected status 0 and 23 bytes after append, not 22 (both LF bytes included).

```bash
printf '%s\n' 'second note' >> out/mastery-note.txt
cat -- out/mastery-note.txt
wc -c -- out/mastery-note.txt
wc -c -- out/mastery-missing.stdout out/mastery-missing.stderr
```

Canonical GNU `uniq -c` reports (padding may differ across implementations; numeric counts and labels must match):

```text
      3 ERROR
      2 INFO
      1 WARN
```

```text
      2 index
      1 query
```

Expected severity stages `0 0 0`, service stages `0 0 0 0`, both aggregate 0. Missing-file redirect status 2; stdout 0 bytes; stderr nonempty diagnostic. Verify its content using bounded `cat` only after exact identity and length checks. Do not call a zero-byte report a successful analysis without status and source verification.

Paper-only fd ordering (do not execute these placeholder expressions):

```text
Initial fd1 -> terminal, fd2 -> terminal
2>&1 > newfile:  fd2 -> original fd1 (terminal), fd1 -> file
> newfile 2>&1:  fd1 -> file, fd2 -> copied fd1 (file)
```

The status captured within the subshell above describes the pipeline; the subshell itself returns its final printf status, not necessarily the pipeline status. This is why immediate capture and separate interpretation matter. To diagnose controlled failure, check cwd and exact file name, prove `missing.log` absent, use the verified original path in a separate read-only pipeline, compare expected tally, and record actual recovery. Never create a bogus missing file or conceal stderr.

### 9.4 M5 — Argument boundaries, environment and permissions

R/S card: use dedicated shell, trusted fixture, default glob options and IFS. Check no meaningful variable named CLI11_M_LABEL or CLI11_SAMPLE; unset only the new sample. `printf '<%s>\n'` repeats its format per argument. Quotes prevent splitting and pathname expansion of the variable; literal quoted glob stays literal, unquoted matched glob expands sorted under C, absent token glob remains literal. No file mutation via wildcard. `env -u BASH_ENV -u ENV` removes these startup variables from child invocation only; this is not complete environment sanitization. Use approved trusted executable resolution, no imported untrusted functions or startup settings. `bash --noprofile --norc -c` runs constant quoted command text. Export marks for child inheritance; child modifies only own shell. `type -t cd` reports builtin, `command -v grep` depends on install (inspect privately); verify trusted classification first. Do not expose paths or entire environment.

```bash
CLI11_M_LABEL='data/name with space.txt'
printf '<%s>\n' "$CLI11_M_LABEL"
printf '<%s>\n' $CLI11_M_LABEL
printf '<%s>\n' 'data/*.txt'
printf '<%s>\n' data/*.txt
printf '<%s>\n' data/ABSENT_TOKEN*.txt
unset CLI11_M_LABEL
unset CLI11_SAMPLE
CLI11_SAMPLE='alpha beta'
printf 'parent=%s\n' "$CLI11_SAMPLE"
env -u BASH_ENV -u ENV bash --noprofile --norc -c 'printf "child=<%s>\n" "${CLI11_SAMPLE-unset}"'
export CLI11_SAMPLE
env -u BASH_ENV -u ENV bash --noprofile --norc -c 'printf "child=<%s>\n" "$CLI11_SAMPLE"; CLI11_SAMPLE=child'
printf 'parent=%s\n' "$CLI11_SAMPLE"
unset CLI11_SAMPLE
type -t cd
type -t grep
command -v grep
```

Quoted spaced name one argument; unquoted variable yields `data/name`, `with`, `space.txt`. Visible glob matches `data/labels.txt`, `data/name with space.txt`, `data/note.txt`, `data/numbers.txt` (four arguments); dotfile omitted under default dotglob off. Child outputs `<unset>` before export, `<alpha beta>` after; parent still `alpha beta`. Temporary external command assignment not persistent. PATH ordering paper example: with both v1 and v2 containing trusted executable runner, `/tools/v1:/tools/v2:/usr/bin` selects v1 if no applicable alias/function/builtin/hash override. Reversal could select v2. Do not change actual PATH. Explicit `./path` bypasses normal PATH search, not access/trust checks.

Permission worksheet: 640 = 110 100 000 = `rw-r-----`; 600 = 110 000 000, 400 = 100 000 000. File x and directory x differ; deletion depends on parent directory and other policy. Modes alone do not establish all effective access (ACLs, credentials, filesystem, OS policies). Permission sample only in approved Linux filesystem; restricted-route alternative is paper, not chmod on host mount. W/R card: check root and scratch, new absent target, ordinary owner, capacity; `touch` creates zero-byte file if absent. Before every `chmod`, verify exact owned regular file, no symlink, one link, zero size, same device/inode and expected mode; stat `%a` numeric mode, `%s` logical size, `%h` link count. Check actual UID relation privately with `id -u` vs `stat -c '%u'`. `chmod 600` sets owner read/write; `u-w` removes owner write, `u+w` restores. No broad permission grants. All expected 0 and modes 600,400,600 after changes. Stop on ACL or filesystem mismatch; do not weaken protections.

```bash
touch -- scratch/mastery-mode.txt
stat -c '%a %s %h' -- scratch/mastery-mode.txt
chmod 600 -- scratch/mastery-mode.txt
stat -c '%a' -- scratch/mastery-mode.txt
chmod u-w -- scratch/mastery-mode.txt
stat -c '%a' -- scratch/mastery-mode.txt
chmod u+w -- scratch/mastery-mode.txt
stat -c '%a %s %h' -- scratch/mastery-mode.txt
```

### 9.5 M6 — Resource and safe job reasoning

| Metric | Calculation (C, synthetic S input) | Result |
|---|---|---:|
| Single-CPU utilization | 1.8/3 × 100 | 60% |
| Whole accessible six-CPU capacity | 1.8/(3 × 6) × 100 | 10% |
| Inferred unavailable RAM | 12,288 − 4,096 | 8,192 MiB |
| Unavailable fraction | 8,192/12,288 × 100 | 66.667% approx. |
| Estimated available fraction | 4,096/12,288 × 100 | 33.333% approx. |
| Filesystem residual | 64,000 − 36,000 − 24,000 | 4,000 KiB |
| df-style utilization | 36,000/(36,000+24,000) × 100 | 60% |
| Used/total capacity | 36,000/64,000 × 100 | 56.25% |

Low free 256 MiB does not prove pressure; availability is an estimate including reclaimable resources. 512 MiB occupied swap does not indicate swap rate. Residual may reflect reserved or other accounting; don't invent exact cause. Guest/host and cgroup scopes may differ; CPU denominator assumes constant accessible capacity. Need workload context, repeated comparable intervals, memory/swap activity and latency/capacity corroboration. No performance diagnosis from fictional data.

Own-process R card (procps-ng, dedicated foreground Bash; not a subshell). `$$` is shell PID (Bash subshell semantics differ); `ps -p` selects it, `-o` selects only pid/ppid/state/short command; next row has lifetime CPU ratio and RSS/VSZ commonly KiB. Do not record real PID, username or full args; record relationship and scope instead. `free -m` displays memory in MiB; df POSIX format KiB for filesystem containing `.`, du summary KiB of known data tree only. `wc -c` exact logical file bytes. If unavailable or privacy constraints apply, label U and use worksheet. All expected 0 when supported; dynamic values are not fixed answers. 10-second observation limit; no workload generation.

```bash
ps -p "$$" -o pid,ppid,stat,comm
ps -p "$$" -o pid,pcpu,rss,vsz
free -m
df -Pk .
du -sk -- data
wc -c -- data/labels.txt
```

Job lifecycle (paper): parent shell launches one bounded owned child -> foreground/background runnable/sleeping -> exits naturally -> parent collects status -> no remaining job. Suspension retains state; resumption returns runnable/sleeping; ordinary TERM is a request, not guarantee of cleanup. No forced signal or live suspension. If prior accepted G/P natural-exit evidence satisfies the task, reference it with actual observed status, timing, identity and cleanup. If not, use Lesson 15 natural route **interactive only**: check `jobs -l` empty, trusted `sleep` and ordinary account; `sleep 20 &` then immediately `sample_pid=$!`; `jobs -l`; `ps -p "$sample_pid" -o pid,ppid,uid,stat,comm`. Check one job, match PID/PPID to dedicated shell, UID to ordinary account and command sleep, all privately. If identity uncertain never signal; allow natural expiry. `wait "$sample_pid"` only for known child then immediately `printf 'child status=%s\n' "$?"`; expect natural 0, verify `jobs -l` empty after completion notification. `&` asynchronous job, `$!` newest async PID, `wait` collects child status, `jobs` shell-local. No repeat if already mastered, no signal required. Wait is bounded owned process action (20-second self-exit; no suspend); do not confuse with the 10-second foreground observation limit. If unsupported use approved paper alternative and record gap. Never reuse a stale PID or close a terminal as cleanup strategy.

### 9.6 M7 — Trusted proposal and script verification

The fictional proposal has one requested new package and one dependency, zero removals, 300 KiB download and 1,200 KiB additional installed disk, repository identity verified by authorized maintainer in the scenario, no actual learner execution authorization. 300 KiB=307,200 bytes, 1,200 KiB=1,228,800 bytes; conditional sum 1,500 KiB if archive retained on same filesystem; not peak storage guarantee. Reject actual transaction; verify trusted metadata, compatibility, versions, dependencies, space, rollback and approval first. APT simulation under Lesson 16 only if approved, no refresh/download or package modifications. Do not search fictional package. Local cache may be incomplete. DNF/Pacman/WinGet differ; no guessed universal command.

Script review: original 414-byte `scripts/report.sh`, Bash shebang, exact argument guard rejects missing/wrong/excess arguments with stderr and status 2, type/link guard rejects missing/unsafe input. `set -o pipefail` applies to child; extracts field 2, C sort, counts consecutive labels. Script does not validate every possible input schema, caller must check exact original data and integrity. Syntax check not safety proof; direct execution would depend on executable bit/shebang/access, sourcing would affect current shell. Neither is used. Before invocation check exact script and all inputs' hashes, metadata, no links, trusted `env`, Bash, `cut`, `sort`, `uniq`, no untrusted configuration, parent root and known sizes. The child removal of startup variables does not sanitize every inherited setting; if uncertain stop. `-n` syntax-only, `--noprofile --norc` avoids corresponding startup files, `-u` unsets named variable for child, not parent. Bash reads file as interpreter without chmod. Expected syntax 0 no output, good 0 canonical severity counts, wrong 2 with `usage: report.sh logs/events.log` on stderr and no stdout. Capture statuses immediately and compare successful output to stored canonical severity report and manual tally. This reference does not write another report file.

```bash
env -u BASH_ENV -u ENV bash --noprofile --norc -n scripts/report.sh
printf 'status=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh logs/events.log
printf 'status=%s\n' "$?"
env -u BASH_ENV -u ENV bash --noprofile --norc scripts/report.sh wrong
printf 'status=%s\n' "$?"
cat -- out/mastery-levels.txt
```

### 9.7 M8 — Final independent verification

Reference live route expected file sizes (GNU diagnostic text in reference locale; verify locally, do not require identical diagnostic padding or translated messages):

| Classification | Logical bytes |
|---|---:|
| Original seven files | 632 |
| mastery-levels.txt | 40 |
| mastery-errors.txt | 28 |
| mastery-missing.stdout | 0 |
| mastery-missing.stderr | 50 in reference GNU/C route |
| mastery-note.txt | 23 |
| mastery-mode.txt | 0 |
| Total reference logical bytes | 773 |

Read-only final card (after verifying root and exact parents, known tree, no unexpected links or mount crossings). GNU `find -P` no link following, `-mindepth 1` excludes root, `-maxdepth 3` limits depth; `-printf '%y %p\n'` gives type and relative path; compare inventory, not ordering. Expected 18 entries (13 files and 5 dirs) for live route, 17 entries with documented permission fallback. No unauthorized file, temporary directory or missing.log. Hash exact originals and compare against Section 3 ledger plus initial metadata. `wc -c` counts exact bytes for outputs; on unplanned object, stop, don't descend further. Verify known note/report contents and status ledger; verify jobs in same dedicated shell (interactive only) and actual closure decision. Expected all inspection commands status 0; any missing or differing file needs investigation, never create an output just to satisfy the count.

```bash
find -P . -mindepth 1 -maxdepth 3 -printf '%y %p\n'
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
wc -c -- out/mastery-levels.txt out/mastery-errors.txt out/mastery-missing.stdout out/mastery-missing.stderr out/mastery-note.txt
```

Output hashes are optional local reproducibility evidence; exact content/independent totals and original seven hashes mandatory. Hash agreement is not alone evidence of prior history or authenticity. Clean only the exact private case directory via approved GUI after preserving reviewed evidence; do not delete originals individually, use recursive shell removal, or delete suspicious extra objects to hide failure. If GUI cleanup inaccessible, leave isolated and document actual state. Close only dedicated teaching shell after jobs completed; `exit` (S) returns to parent shell, not an arbitrary important terminal. Mark cleanup pending if not verified.

</details>

## 10. Remediation, full exit decision and handoff

### 10.1 Failure recovery and equivalent retests

| Symptom | Safe decision | Retest evidence |
|---|---|---|
| Critical knowledge miss | Revisit specific lesson, explain risk and correct model | New equivalent question without copying key |
| Hash or inventory mismatch | Stop writes, record exact discrepancy, protect existing files | Fresh approved case and original baseline, not silent repair |
| Missing file or no match | Distinguish actual status and stderr; check root, schema and target | Reproduce controlled trace then correct read-only workflow |
| Incorrect tally / mean | Check fields, LF, locale, sort and duplicate semantics | Independent manual recalculation and per-stage comparison |
| Noclobber refusal | Preserve old file; verify scope; use fresh approved case | Exact absent destination and new safe run |
| Untrusted command/environment | Stop; do not inspect secrets or bypass startup restrictions | Approved tool route or labeled trace, core live pending if blocked |
| Optional tool/platform missing | Document D/S/U and reason; use permitted alternative | Conceptual proof plus any later required live competency |
| Process identity uncertain | No signal; allow verified bounded child natural expiry | Own-job evidence, no outstanding job; authorized assistance if needed |
| Unsafe or fabricated evidence | Reject attempt, preserve sanitized record, seek authorized recovery | New independent attempt after remediation, never recreate dangerous act |

Design an equivalent new task using the same concepts with different small fictional data or path names only under the original safety contract. Do not alter the authoritative M fixture or replace a failed score with answer-key copying. For a failed theory item, change the numbers or scenario (e.g. CPU delta, octal mode, argument string) and independently reason. For a practical gap, repeat the authorized workflow in a new private root and compare independent expected outputs. Record both attempts. No added scored questions or thresholds.

### 10.2 All 27 instructional files and lesson mastery review

The following is a study tracker, not a generated completion certificate. Check each file only after studying and verifying the required outcome. The per-lesson M outcome score is recorded in the learning journal; it is not replaced by a single checkmark.

- [ ] [README.md](README.md)
- [ ] [learning-notes.md](learning-notes.md)
- [ ] [01-terminal-shell-console-and-command-line-interfaces.md](01-terminal-shell-console-and-command-line-interfaces.md)
- [ ] [02-windows-powershell-linux-shell-and-wsl-or-vm-options.md](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md)
- [ ] [03-safe-terminal-usage-sandbox-and-command-help.md](03-safe-terminal-usage-sandbox-and-command-help.md)
- [ ] [04-pwd-ls-cd-and-path-navigation.md](04-pwd-ls-cd-and-path-navigation.md)
- [ ] [05-mkdir-touch-cp-mv-and-safe-removal.md](05-mkdir-touch-cp-mv-and-safe-removal.md)
- [ ] [06-cat-less-head-tail-and-file-inspection.md](06-cat-less-head-tail-and-file-inspection.md)
- [ ] [07-find-grep-and-pattern-matching-basics.md](07-find-grep-and-pattern-matching-basics.md)
- [ ] [08-sort-uniq-cut-wc-and-text-processing.md](08-sort-uniq-cut-wc-and-text-processing.md)
- [ ] [09-stdin-stdout-stderr-and-exit-codes.md](09-stdin-stdout-stderr-and-exit-codes.md)
- [ ] [10-pipes-and-input-output-redirection.md](10-pipes-and-input-output-redirection.md)
- [ ] [11-shell-quoting-globbing-and-escaping.md](11-shell-quoting-globbing-and-escaping.md)
- [ ] [12-environment-variables-path-and-command-resolution.md](12-environment-variables-path-and-command-resolution.md)
- [ ] [13-users-groups-permissions-chmod-and-least-privilege.md](13-users-groups-permissions-chmod-and-least-privilege.md)
- [ ] [14-ps-top-free-df-du-and-resource-inspection.md](14-ps-top-free-df-du-and-resource-inspection.md)
- [ ] [15-jobs-background-processes-and-safe-process-termination.md](15-jobs-background-processes-and-safe-process-termination.md)
- [ ] [16-package-installation-and-updates-from-trusted-sources.md](16-package-installation-and-updates-from-trusted-sources.md)
- [ ] [17-shell-script-reading-and-execution-awareness.md](17-shell-script-reading-and-execution-awareness.md)
- [ ] [Labs/README.md](Labs/README.md)
- [ ] [Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md](Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md)
- [ ] [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md)
- [ ] [Projects/README.md](Projects/README.md)
- [ ] [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md)
- [ ] [Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md](Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md)
- [ ] [practice-questions.md](practice-questions.md)
- [ ] [module-review-and-mastery-check.md](module-review-and-mastery-check.md)

### 10.3 Non-compensable exit checklist

- [ ] Entry and all prior gates satisfied, with completed targeted remediation where needed.
- [ ] All 27 instructional files studied; all 17 lesson M outcomes independently at 2.
- [ ] Guided G 12/12 and independent I 14/14 accepted with evidence.
- [ ] P project all twelve criteria at 2 (24/24), no safety or evidence violation.
- [ ] Formative practice at least 43/51 and 21/21 mandatory critical questions correct.
- [ ] Summative knowledge at least 18/20 and all eleven starred K items correct.
- [ ] Fresh M practical all eight tasks at 2 (16/16) and all hard gates satisfied.
- [ ] All mandatory core live Bash tasks independently reproducible; no unresolved mandatory practical gap.
- [ ] All seven M source hashes intact; evidence, status, output, limitations, cleanup and no ongoing jobs recorded.
- [ ] Can explain commands, effects, output verification and trade-offs without memorized prompts; notes and sanitized artifacts retained.

| Decision record | Actual result |
|---|---|
| Knowledge score / starred correctness | |
| Fresh M score / hard gate status | |
| Previous gate references (entry, lessons, G/I/P, formative) | |
| Required live demonstrations / any outstanding gaps | |
| Optional alternatives and rationale | |
| Source integrity and final inventory | |
| Remediation and equivalent retest record | |
| Final decision and date | |

Decision categories: **mastery demonstrated** only when every gate passes; **conceptual progress, live readiness pending** if core live evidence is missing; **remediation pending** for unmet competency gates; **rejected current attempt** for actual safety/evidence violation. No automatic advancement on file availability, test scores alone, reference results or self-assigned ratings. Record in `learning-notes.md`. This is introductory command literacy, not professional certification.

### 10.4 Downstream scope and transfer

The module reuses Modules 02 (bytes/octal), 04 (CPU execution), 05 (memory hierarchy), 06 (capacity/durability), 08 (processes/IPC/status), 09 (memory metrics/cache) and 10 (filesystem/formats), with 01/03/07 informing hardware and safety. It does not reteach hardware or administration. Use these competencies as prerequisites rather than claiming mastery of future engineering subjects.

| Following stage/module | Handoff now | Defer |
|---|---|---|
| `12-Programs-Languages-and-Runtime-Foundations/` | command/interpreter, arguments, environment, process streams, script vs executable | compilation, linking/loading, interpreter internals |
| `13-Computer-Networks-and-Internet-Fundamentals/` | safe read-only tool use, stream and process context | remote/network tools, protocol inspection |
| `14-Computer-Security-Privacy-and-Reliability/` | privilege, safe commands, secrets, trust and evidence | identity/ACL policy, crypto/security controls |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | WSL/VM distinction, filesystem boundaries and processes | hypervisor, containers, resource isolation and setup |
| `16-GPU-and-AI-Accelerator-Architecture/` | CPU/memory/storage metric scope, shell literacy | GPU topology, VRAM, accelerator monitoring and optimization |
| `17-System-Performance-Measurement-and-Troubleshooting/` | snapshots, sampling, correct denominators and hypotheses | profiling, benchmarks, bottleneck investigation |
| `18-Developer-Workstation-and-Programming-Readiness/` | PATH resolution, safe package inspection, local workspace | Python setup, dependency isolation, IDE, Git workflows |
| `19-Integrated-Capstone-and-Programming-Readiness/` | evidence journal, practical verified script and commands | integrated exercise and readiness checks |
| `02-Linux_Fundamentals/` | Bash literacy, exact paths, safe mutations, pipes, status, quoting, least privilege, owned process | advanced Linux operations and administration |

The separate `02-Linux_Fundamentals/` stage expands command-line, administration, ACLs, services, advanced text processing, package management, scripting, networking, performance and integrated readiness. This module is Stage 0 readiness, not a shortcut through Stage 1. Entry to that later stage requires the overall Stage 0 gate as well as all core live Bash tasks here; no installation, system administration or remote operations are introduced now.

| Engineering discipline | Reusable foundation | Deferred advanced work |
|---|---|---|
| Software/backend | Predictable CLI, arguments, interpreter, working directory, error handling | Build systems, services, distributed execution |
| Data engineering | Schema-aware file inspection, counts, integrity, deterministic transforms | Scalable structured parsing, distributed processing |
| DevOps/SRE/platform | Repeatable steps, status, least privilege, trust and resource scope | CI/CD, IaC, orchestration, incident response |
| ML/deep learning/MLOps | Dataset identity, runtime selection, reproducible evidence | Training pipelines, evaluation, deployment |
| GenAI/LLM/agents | Configuration secrecy, bounded operations, verifiable tool output | Agent permissions, orchestration, model evaluation |
| AI infrastructure/full-stack/solution architecture | Resource denominators, cost-aware operation, evidence-driven decisions | Accelerator optimization, cloud architecture, production governance |

### 10.5 Final reflection and stop point

In your own words, explain a complete safe workflow from goal to command selection, authorization, fixture verification, execution, status, independent comparison and documentation. Explain one failure you diagnosed, one assumption you verified, and one limitation you cannot yet resolve. Write a specific remediation target if needed. Do not include confidential system values.

After this assessment, the module's 27-file instructional sequence is complete. The next curriculum module in the original order is `12-Programs-Languages-and-Runtime-Foundations/`. Do not begin it or the dedicated Linux stage until actual learner readiness is established and explicit instruction to proceed is received. Keep original roadmap and earlier instructional files unchanged.
