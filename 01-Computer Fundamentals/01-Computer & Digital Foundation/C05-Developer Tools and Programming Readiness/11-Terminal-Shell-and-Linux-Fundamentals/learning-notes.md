# Learning Notes — Module 11: Terminal, Shell and Linux Fundamentals

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `learning-notes.md`  
**Version:** 1.0 — learner-maintained journal template

## 1. Purpose and how to use this journal

This is your ongoing, learner-completed engineering notebook, not a substitute for the seventeen lessons or a collection of completed lab answers. Start after [README.md](README.md), and return to this journal during each lesson, guided laboratory, independent practice, project and mastery review. Its purpose is to make your reasoning reproducible: explain what you expect, demonstrate what actually happens, and justify why the result is trustworthy. Empty cells are intentionally uncompleted. Do not mark a task complete because an example or expected output exists.

Use a local text editor; maintain your own local copy of this journal. Do not put practice fixtures in the curriculum directory. Keep notes outside the disposable workspace so you can retain sanitized evidence after cleanup. Record one entry per concept or command investigation, using the reusable record in §5. For repeated attempts append a dated record with a distinct ID; preserve the original prediction and failed attempt. Do not overwrite observations to fit an answer key. No external service or real logs are needed.

```text
Recall prerequisite → explain concept → draw mechanism → predict result
    → verify authorization, context and safety → execute one approved step
    → capture actual output/error/status → independently cross-check
    → explain any difference → record evidence → score mastery → revisit
```

Study order: readiness and journal → Lessons 01–17 → guided G → independent I → assessed project P → practice and fresh mastery M. Use the lesson links below only in order and only when the corresponding file has been developed. Do not skip ahead merely to fill a journal row. Learning and implementation are separate from author review.

## 2. Entry readiness and learning context

Complete the diagnostic in README before hands-on practice. Scores are not prefilled.

| Entry check | Your record |
|---|---|
| Date / session ID | |
| Entry diagnostic score (out of 15; require ≥13) | |
| Questions 4, 7, 11–15 all correct? | |
| Prior gaps and specific module to revisit (00–10) | |
| Reassessment date / evidence ID | |
| Approved learning route (existing native Linux / WSL 2 / VM / fallback) | |
| OS/distribution, shell and utility versions (sanitized) | |
| Ordinary account verified, not root? | |
| Approved private local workspace role (ROOT only; no personal path) | |
| Available space preflight (KiB; ≥102400) | |
| Selected evidence storage location (role only) | |
| Limitations / deferred live practice | |
| Entry gate passed independently? | |

Reference profile: interactive GNU Bash 5.x on an existing approved Linux environment with GNU coreutils, GNU grep, GNU findutils and procps-ng. The roadmap's tested profile is Debian 13, Bash 5.2.37, coreutils 9.7, grep 3.11, findutils 4.10.0 and procps-ng 4.0.4; this does not establish your versions. Use C locale, synthetic ASCII-compatible UTF-8/LF data with final LF, default IFS, ordinary Bash glob settings and verified command identity. Use the exact setup procedure from README and Lesson 03 when ready. No installation or host changes required. macOS and PowerShell are not GNU Bash equivalents. If access is restricted, use supplied/documentation-based exercises and label mandatory live Bash tasks pending.

### 2.1 Prerequisite recall register

| Module | Recall / explain without notes | Evidence ID or gap |
|---|---|---|
| 00 | Safety, evidence labels, mastery scale | |
| 01 | Computer/OS/application, local/remote, input/output | |
| 02 | UTF-8, LF/CRLF, bytes, octal and units | |
| 03 | Boolean decisions | |
| 04 | Program/instruction, core/thread, execution time | |
| 05 | Cache/RAM/storage, latency/bandwidth | |
| 06 | Capacity, free space, durability | |
| 07 | Devices, boot and privilege boundaries | |
| 08 | Process/thread, PID reuse, descriptors, status, IPC, signals | |
| 09 | Virtual/resident memory, available RAM, page cache, swap | |
| 10 | Paths, links, permissions, metadata, text/binary, hashes | |

## 3. Safety checklist — before every practical entry

- [ ] Existing authorized environment, ordinary user, no elevated privileges; correct shell, command identity, local help/version.
- [ ] Private, empty-at-creation, disposable case root; physical cwd checked against recorded root; all path operands explicit and quoted where necessary.
- [ ] Exact source and destination inspected, expected object type/ownership/content, parents checked, new destination absent including dangling links, no symlinks/junctions or shared/host-mounted/synced/network folders.
- [ ] Scope and consequences predicted; only sample files; separate fresh output names; noclobber/confirmation where appropriate, not relied on alone.
- [ ] At most 64 files, each ≤16 KiB, total logical workspace ≤2 MiB, search depth ≤3, preview ≤20 lines, initial free space ≥100 MiB; one bounded command at a time.
- [ ] Foreground observation ≤10 seconds; pager ≤30 seconds; at most one owned sample sleep at a time, naturally exits within 30 seconds. No stress tests or process-spawning loops.
- [ ] No recursive/forced/wildcard deletion, arbitrary downloads, sudo, startup/profile/PATH persistence, service changes, unapproved package operations or arbitrary PID actions.
- [ ] No private logs, usernames, hostnames, actual home paths, full environment, history, process command lines or credentials retained. No untrusted binary/control-byte output.
- [ ] Stop on unexpected path, link, prompt, privilege request, output, status, resource use or identity; use approved read-only diagnosis, document limitation, never bypass protection.
- [ ] Verify postconditions and cleanup: original sample bytes unchanged, no active sample jobs, exact owned scratch target only; use approved GUI trash for final disposable workspace cleanup.

A private folder is not an OS-enforced sandbox. Mark each applicable check per evidence record, not once for the whole course. If any mandatory check fails, stop; record U or a sanitized failure and remediate. No unsafe reenactment is required.

## 4. Evidence labels, command effects and mastery

| Label | Meaning | Example |
|---|---|---|
| O | Actual learner observation | Your own measured output, version and status after a safe run. |
| D | Documentation-supported | A specific documented behavior for the relevant installed version. |
| C | Calculated/manual expected | Hand-calculated count or predicted argument list. |
| S | Supplied synthetic data/trace | Provided fictional log or paper resource example. |
| V | Independently tested reference implementation | Author/reference test, not your personal run. |
| I | Inference/hypothesis | Possible cause of an observed mismatch, requiring corroboration. |
| U | Unavailable | Tool, environment or result not accessible; record reason. |

Case identifiers G/I/P/M mean guided, independent, project and mastery; they are distinct from the evidence label I (inference) and depth notation M (master independently), A (awareness), D (defer). Do not confuse depth D with documentation evidence D. Use both fields separately. Command effect R = read-only inspection (access timestamps/caches may change), S = session-local state, W = named workspace write, P = bounded owned-process action. A prohibited action must not be performed. S and P here are effect classifications, not evidence or case labels.

Score each outcome: **0** = cannot explain/do, incorrect or missing; **1** = partial or guided; **2** = independently correct with reasoning and evidence. Leave unassessed scores blank. A documented/supplied alternative may support conceptual competency when the roadmap permits it, but never converts to O or satisfies mandatory live Bash demonstration. Use a new equivalent task for remediation; do not simply copy the worked answer. All safety gates remain mandatory regardless of score.

## 5. Reusable dated learning and command record

Copy the following structure within your local journal for each new investigation. Use unique IDs such as G-07-01 (case, lesson, attempt). A single record may contain several related commands only if each is individually predicted and checked. Do not type placeholder text or shell prompt symbols. Actual runnable commands come from the corresponding lesson and verified environment; a blank record is not a command.

### Entry ID: [fill in]

| Field | Your record |
|---|---|
| Date/time (local; no private metadata), case, lesson and attempt | |
| Concept in own words; prerequisite recalled | |
| Intended outcome / real engineering problem | |
| Diagram or hand trace (below) | |
| Depth M/A/D; task type live or paper | |
| OS/distro, shell, utility implementation/version, local help consulted | |
| Exact fixture role, relative path, file format/bytes, case identity | |
| Physical working-directory role; authorization and applicable preflight checks | |
| Command text (or paper-only trace) | |
| Parsed command name, options, values, operands and resulting argument boundaries | |
| Effect R/S/W/P; expected side effects; no elevation | |
| Expected stdout [C/S], stderr [C/S], immediate status [C/S] | |
| Expected intermediate stages, output paths and resource/time limits | |
| Actual stdout, stderr, immediate status [O] or reason [U] | |
| Actual per-stage statuses if pipeline; actual output paths | |
| Independent manual count, comparison, hash or other verification | |
| Difference between expected and actual; hypothesis [I] and corroboration | |
| Corrected misconception; safe troubleshooting / fresh retry ID | |
| Cleanup, unchanged inputs, no ongoing jobs | |
| Relevant authoritative source ID or local help/version; applicable limitation | |
| Score 0/1/2; next action and revisit date | |

Diagram/trace (replace with your own drawing):

```text
[inputs / context] → [command or mechanism] → [output, error, status]
```

Separate the expected and observed streams even when one is empty. Write `not collected [U]` rather than assuming an empty stream or a zero status. Capture the status of the command under investigation immediately, and record the status-capture command separately if needed. A successful final pipeline stage is not proof of successful input processing. When capturing both aggregate and per-stage Bash status, use the same immediate capture action as taught in Lesson 10; another command may overwrite them.

## 6. Worked journal example — masked pipeline (reference only)

Use this example only after lessons 07–10, not as an entry diagnostic or a substitute for your own work. It is a **paper trace**, based on the roadmap §9.1 example. No command needs to be executed to understand the record. The supplied G fixture is fictional and the named sample input is intentionally missing. The actual learner-observation fields are left unfilled.

| Field | Example entry |
|---|---|
| ID | G-10-example (reference; not learner evidence) |
| Purpose | Detect a failure hidden by a successful final pipeline stage. |
| Prerequisites | Lessons 03, 07, 08, 09 and 10; Bash/GNU tools and descriptor awareness. |
| Environment | Reference interactive Bash 5.x / GNU grep and wc; default pipeline status (pipefail off); C locale; verified G root. |
| Inputs | `scratch/missing-lesson.txt` intentionally absent, no links, no real logs. |
| Effect | R, read-only inspection; no elevation, no file writes. |
| Syntax (paper only) | `grep -F -- 'ERROR' scratch/missing-lesson.txt` followed by a pipe to `wc -l`. |
| Meaning | `-F` selects literal matching; `--` ends grep options; quotes delimit one pattern; the file operand is the input path; pipe sends fd 1 of grep to fd 0 of wc; `-l` counts newline bytes. |
| Predicted stdout [C] | One line containing `0`. |
| Predicted stderr [C] | GNU grep missing-file diagnostic (wording varies); stderr is not sent down the ordinary pipe. |
| Predicted per-stage statuses [C] | grep 2, wc 0. Aggregate default status 0. |
| Actual stdout/stderr/status [O] | Not observed by learner [U]. |
| Independent check [C] | A missing file is an input error, not a valid dataset with zero matches. `wc` receives no lines, so its count does not prove the search succeeded. |
| Correction | Confirm intended source, capture statuses together as taught in Lesson 10; do not publish count. Retry only against a verified existing sample in a new entry. |
| Limits / stop | One small sample-only inspection; ≤10 seconds; no writes; stop if anything other than intended missing-input diagnostic occurs. |
| Cleanup | Paper exercise; none. For a later live check, verify inputs and no changes. |
| Source slot | Roadmap §9.1; local version-specific Bash pipeline help and GNU grep status documentation when studying lesson. |
| Score | Not assessed; learner must demonstrate an independent example. |

```text
missing sample → grep (status 2) ── empty stdout ──→ wc -l (status 0) → 0
                         │
                         └── stderr: missing-input diagnostic
Default aggregate status: 0; data result must be rejected.
```

The independent check must use a different reasoning path from merely repeating the command. For example, read the small verified input and tally selected lines manually, then compare the count and per-stage status with the pipeline output. Do not read the answer key before writing your prediction.

## 7. Lesson-by-lesson journal

For each lesson, fill the dedicated prompts below and add one or more full §5 records. At minimum retain one independent explanation, diagram/trace, predicted argument list (or explicit not-applicable paper case), test or trace, safety check and self-assessment for every lesson. Record the date, source and revisit plan. The prompts are study cues, not answers to the lessons or permission to execute commands before their prerequisites. All entries start unassessed.

### 7.1 Lesson 01 — Terminal, shell and command interpretation

[Open 01-terminal-shell-console-and-command-line-interfaces.md](01-terminal-shell-console-and-command-line-interfaces.md)

**Prerequisites to recall:** 01, 08, 10.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain terminal emulator, console, CLI, shell, GUI, built-in, alias, function and executable in your own words. Draw the input → parsing/expansion/resolution → process or built-in → streams/status trace. | |
| Prediction before execution: Label command name, option, option value and operand in the lesson’s head example. Explain why cd normally changes the current shell rather than a child. | |
| Evidence and independent check: Record a command identity inspection and a simple output/status check after lesson instruction. Distinguish shell identity from prompt text. | |
| Safety and common misconception: Prompt symbol alone does not establish privilege; a successful status does not establish the intended result. | |
| Independent mastery task: Repeat the trace without notes; identify two command types and explain why a child cannot ordinarily change its parent’s cwd. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.2 Lesson 02 — Platform selection and portability

[Open 02-windows-powershell-linux-shell-and-wsl-or-vm-options.md](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md)

**Prerequisites to recall:** 01, 08, 10; lesson 01.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Compare native Linux, WSL 1, WSL 2, an approved VM, Windows PowerShell and macOS. Draw host/guest/shell/utility relationships; distinguish object streams from byte streams. | |
| Prediction before execution: Choose your existing environment; predict which help mechanism and utility family apply. Explain two non-equivalences of apparently similar commands. | |
| Evidence and independent check: Record shell/utility version and route using approved read-only inspections; label unavailable routes U, and supported alternatives D or S. | |
| Safety and common misconception: WSL and VMs may expose host files; do not install or alter system configuration. | |
| Independent mastery task: Explain WSL1 vs WSL2, object vs byte pipeline and your safe fallback. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.3 Lesson 03 — Safety and documentation

[Open 03-safe-terminal-usage-sandbox-and-command-help.md](03-safe-terminal-usage-sandbox-and-command-help.md)

**Prerequisites to recall:** 00, 06, 08, 10; lessons 01–02.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw intent → command identity/help → scope → predict → execute → verify. Classify read-only, session-state, workspace-write, owned-process and prohibited operations. | |
| Prediction before execution: Predict outcomes for an exact new copy and a deliberately missing sample path; identify prerequisites, option semantics and stop conditions. | |
| Evidence and independent check: Record the preflight, selected help excerpt in your own words, and an expected missing-file diagnostic/status; do not create the missing file to hide the error. | |
| Safety and common misconception: Syntax correctness, confirmation and a private folder are not complete security guarantees. | |
| Independent mastery task: Independently explain six effect classifications, preflight and three stop conditions. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.4 Lesson 04 — Working directory and paths

[Open 04-pwd-ls-cd-and-path-navigation.md](04-pwd-ls-cd-and-path-navigation.md)

**Prerequisites to recall:** 10; lesson 03.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain absolute/relative, root/home, logical/physical cwd, dot/dot-dot, tilde and symlink caveat. Draw the approved fixture tree. | |
| Prediction before execution: Predict physical location after each permitted navigation step; resolve ../logs/events.log from ROOT/data, and a spaced name as one operand. | |
| Evidence and independent check: Record before/after cwd roles, listing interpretation, one invalid path and unchanged location on failure. | |
| Safety and common misconception: Do not assume successful navigation; no links, host mounts or guessed paths. | |
| Independent mastery task: Independently navigate approved sample folders and return to verified root; explain two path errors. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.5 Lesson 05 — Scoped filesystem changes

[Open 05-mkdir-touch-cp-mv-and-safe-removal.md](05-mkdir-touch-cp-mv-and-safe-removal.md)

**Prerequisites to recall:** 06, 10; lessons 03–04.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Compare directory creation, touch timestamp behavior, copy, move/rename and exact removal. Draw before/after tree; explain same-filesystem rename versus cross-filesystem move. | |
| Prediction before execution: Predict source and destination types, new filenames, effect and overwrite risk for each operation from lesson 05. | |
| Evidence and independent check: Record checks before each mutation and before/after tree, byte comparison and unchanged source hashes. | |
| Safety and common misconception: No forced, recursive or wildcard removal; never overwrite input or operate on unapproved paths. | |
| Independent mastery task: Independently perform approved create/copy/rename/remove workflow and explain three stop conditions. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.6 Lesson 06 — Bounded text inspection

[Open 06-cat-less-head-tail-and-file-inspection.md](06-cat-less-head-tail-and-file-inspection.md)

**Prerequisites to recall:** 02, 10; lesson 05.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Compare full display, pager, beginning/end and line/byte counts. Explain encoding, LF/CRLF, binary/control bytes, following logs and rotation awareness. | |
| Prediction before execution: Predict first/last two lines and select the smallest sufficient preview; explain bounded follow on paper. | |
| Evidence and independent check: Record verified preview, input size/format and pager alternative or U; preserve source. | |
| Safety and common misconception: Never display unknown binary or sensitive logs; preview ≤20 lines, pager ≤30 seconds. | |
| Independent mastery task: Choose correct inspection utility and explain bounded inspection and stop behavior. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.7 Lesson 07 — Discovery and pattern matching

[Open 07-find-grep-and-pattern-matching-basics.md](07-find-grep-and-pattern-matching-basics.md)

**Prerequisites to recall:** 10; lesson 06.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Distinguish filename traversal, literal text, shell glob, BRE and ERE. Draw shell pattern handling versus utility matching. | |
| Prediction before execution: Predict matching filenames, ERROR line numbers, WARN/ERROR selection and no-match/missing-input statuses. | |
| Evidence and independent check: Record bounded find and grep results, exact line numbers, status and manual matching cross-check. | |
| Safety and common misconception: Quote patterns; do not traverse outside ROOT or follow unexpected links. | |
| Independent mastery task: Reproduce literal and regex matching and explain GNU grep 0/1/2 conventions. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.8 Lesson 08 — Text processing

[Open 08-sort-uniq-cut-wc-and-text-processing.md](08-sort-uniq-cut-wc-and-text-processing.md)

**Prerequisites to recall:** 02, 10; lesson 07.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain lexicographic/numeric sort, adjacent uniq, field extraction and newline/word/byte counts. Draw each transformation stage. | |
| Prediction before execution: Calculate expected lexical/numeric order, adjacent/global label frequencies and field counts before using the ledger. | |
| Evidence and independent check: Record intermediate outputs, exact counts and manual tally; note locale, delimiter and trailing LF assumptions. | |
| Safety and common misconception: A line-oriented delimiter split is not a general CSV/JSON parser; uniq alone does not remove all duplicates. | |
| Independent mastery task: Independently reconcile totals, duplicate handling and byte/newline distinction. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.9 Lesson 09 — Standard streams and status

[Open 09-stdin-stdout-stderr-and-exit-codes.md](09-stdin-stdout-stderr-and-exit-codes.md)

**Prerequisites to recall:** 08, 10; lesson 08.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw fd 0/1/2, input, output, diagnostic paths and separate exit-status reporting. Explain process status versus displayed text. | |
| Prediction before execution: Predict match/no-match/error and stdout/stderr separately; distinguish an error from empty output. | |
| Evidence and independent check: Record each stream and immediate status; label stderr paraphrases and sanitized paths. | |
| Safety and common misconception: Do not run another command before recording the status; do not suppress errors to claim success. | |
| Independent mastery task: Draw the descriptors and independently classify each outcome. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.10 Lesson 10 — Pipes and redirection

[Open 10-pipes-and-input-output-redirection.md](10-pipes-and-input-output-redirection.md)

**Prerequisites to recall:** 08, 10; lessons 08–09.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw pipeline stages and fd mappings; explain buffering, backpressure, input/output routing, overwrite/append and left-to-right redirection. | |
| Prediction before execution: Predict intermediate counts and default vs pipefail aggregate status; trace the two descriptor duplication orders on paper. | |
| Evidence and independent check: Record manual totals, per-stage statuses and named outputs, verify original hashes and diagnose the missing-input example. | |
| Safety and common misconception: Distinct new outputs only; noclobber is secondary protection; never input-as-output. | |
| Independent mastery task: Independently verify a three-stage pipeline and explain masked failure and redirection order. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.11 Lesson 11 — Quoting, globbing and escaping

[Open 11-shell-quoting-globbing-and-escaping.md](11-shell-quoting-globbing-and-escaping.md)

**Prerequisites to recall:** 02, 10; lesson 10.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw parse → expansion → argument boundaries; compare literal, single-quoted, double-quoted and escaped words. Explain unmatched glob with reference shell settings. | |
| Prediction before execution: Predict argument counts for spaced text, quoted and unquoted patterns and variable values. | |
| Evidence and independent check: Record harmless argument previews and compare with predicted argv; distinguish pathname patterns from regex. | |
| Safety and common misconception: Never use wildcard previews as deletion commands or interpret untrusted log strings as code. | |
| Independent mastery task: Explain every argument boundary in an independent example and verify without mutation. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.12 Lesson 12 — Environment and command resolution

[Open 12-environment-variables-path-and-command-resolution.md](12-environment-variables-path-and-command-resolution.md)

**Prerequisites to recall:** 08; lessons 01, 11.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain shell variable, exported environment, inheritance, PATH and command lookup including shadowing. Draw parent → child environment. | |
| Prediction before execution: Predict temporary export visibility and command identity; explain why SHELL does not prove current interpreter. | |
| Evidence and independent check: Record selected non-sensitive variable test and resolved command type; use sanitized paths and no full environment dumps. | |
| Safety and common misconception: No persistent PATH/profile edits, credential export, unknown executable or history disclosure. | |
| Independent mastery task: Independently demonstrate temporary inheritance and explain lookup and security risks. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.13 Lesson 13 — Permissions and least privilege

[Open 13-users-groups-permissions-chmod-and-least-privilege.md](13-users-groups-permissions-chmod-and-least-privilege.md)

**Prerequisites to recall:** 02, 08, 10; lesson 12.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain users/groups, owner/group/other, file vs directory rwx, symbolic and octal modes. Draw access categories. | |
| Prediction before execution: Calculate 640, 750, 400 and 600 via 4/2/1; explain directory search and why parent permissions matter for removal. | |
| Evidence and independent check: Record authorized sample-only 600→400→600 transition or D/S alternative; check owner and mode without private identifiers. | |
| Safety and common misconception: No sudo, broad grants, recursive changes or access to other users’ resources. | |
| Independent mastery task: Independently convert modes, explain directory behavior and reject unrestricted permissions. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.14 Lesson 14 — Resource inspection

[Open 14-ps-top-free-df-du-and-resource-inspection.md](14-ps-top-free-df-du-and-resource-inspection.md)

**Prerequisites to recall:** 04–06, 08–09; lesson 13.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Compare ps/top snapshots, free/available, df/du, logical size/allocation and CPU normalization. Explain host/guest scope. | |
| Prediction before execution: Compute CPU time/wall time and total-capacity percent, memory unavailable estimate and filesystem used/available denominator. | |
| Evidence and independent check: Record a scoped observation or U, unit, time window, environment, denominator, calculation and corroboration needed. | |
| Safety and common misconception: No stress workload, arbitrary process command lines or claims of root cause from a snapshot. | |
| Independent mastery task: Independently calculate and interpret metrics with limitations. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.15 Lesson 15 — Jobs and safe process control

[Open 15-jobs-background-processes-and-safe-process-termination.md](15-jobs-background-processes-and-safe-process-termination.md)

**Prerequisites to recall:** 08; lessons 13–14.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw foreground/background job lifecycle; distinguish shell job number, PID, process group, parent, signal and exit. Explain PID reuse. | |
| Prediction before execution: Predict one bounded owned job’s natural completion and explain suspension versus termination on paper. | |
| Evidence and independent check: Record one permitted owned-job observation, verified identity, completion and wait status; no ongoing jobs after cleanup. | |
| Safety and common misconception: One bounded sleep at a time, self-exits within 30 seconds; do not signal an ambiguous process or force termination. | |
| Independent mastery task: Explain safe identity verification, natural exit, interrupt and recovery limits. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.16 Lesson 16 — Trusted package operations

[Open 16-package-installation-and-updates-from-trusted-sources.md](16-package-installation-and-updates-from-trusted-sources.md)

**Prerequisites to recall:** 07, 08, 10; lessons 12–13.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Explain repository, package, dependency, signed metadata, trust chain, cache refresh, install and upgrade distinctions. | |
| Prediction before execution: Compare supported package-manager approaches from lesson 16 and predict a documented local-only proposal without installation. | |
| Evidence and independent check: Record documented package plan or approved read-only/local simulation evidence, stale-cache caveat and authorization boundary. | |
| Safety and common misconception: No network, elevation, repository changes, actual installs or upgrades; do not bypass signature checks. | |
| Independent mastery task: Explain why trusted distribution and simulation do not guarantee safe installation. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

### 7.17 Lesson 17 — Script reading and execution awareness

[Open 17-shell-script-reading-and-execution-awareness.md](17-shell-script-reading-and-execution-awareness.md)

**Prerequisites to recall:** 08, 10; lessons 09–13, 16.

| Learning cue | Your dated notes / evidence ID |
|---|---|
| Date / session / case | |
| Own explanation and diagram: Draw interpreter → argument guard → file validation → pipeline → status. Explain shebang, arguments, variables, syntax check, execute vs source. | |
| Prediction before execution: Read the exact supplied report script; predict good/bad argument behavior, streams and counts before using answer ledger. | |
| Evidence and independent check: Record line-by-line trace, syntax-check status, authorized execution outcome, manual cross-check, hashes and limitations. | |
| Safety and common misconception: Never execute unknown script or source it; grammar check is not authorization or safety proof. | |
| Independent mastery task: Independently explain every line and verify valid/invalid argument behavior in approved fixture. | |
| Engineering application and downstream relevance (your own example) | |
| Command record ID, version/source and depth (M/A/D) | |
| Expected vs observed discrepancy / correction | |
| Score 0–2, unresolved gap and revisit date | |

## 8. Personal command dictionary

This is an index to your verified command cards, not executable instructions. Fill it with exact supported options, meaning, required context, effect and limitations from your lessons. Command names alone do not establish implementation identity. Record each utility separately if multiple are grouped. Link to an evidence record rather than copying raw private output. Never use an unverified option from a different platform.

| Command family / notation | Actual type and version | Meaning / applicable options | Context and effect | Evidence ID / limitation |
|---|---|---|---|---|
| type, command -v, help, man | | | | |
| pwd, ls, cd | | | | |
| mkdir, touch, cp, mv, rm, rmdir | | | | |
| cat, less, head, tail | | | | |
| find, grep | | | | |
| sort, uniq, cut, wc | | | | |
| printf, exit status, PIPESTATUS | | | | |
| pipes, fd 0/1/2, redirection | | | | |
| quotes, glob patterns, escapes | | | | |
| export, PATH, command lookup | | | | |
| id, chmod, umask | | | | |
| ps, top, free, df, du | | | | |
| jobs, wait, sleep, kill (awareness / approved only) | | | | |
| package-manager read-only information / simulation | | | | |
| bash script inspection, syntax check, execution awareness | | | | |
| PowerShell/macOS alternatives (separate semantics) | | | | |

## 9. Evidence, errors and source register

### 9.1 Observation index

Retain sanitized evidence inline or in your separate local notes; no new curriculum files are required. Record status immediately and distinguish expected from actual. Use a new ID for each correction.

| ID / date | Case/lesson | Input identity / expected result [C/S] | Observed result [O] or U | Independent check and result | Score / disposition |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

### 9.2 Error and misconception index

| Category | Original prediction | Observed discrepancy or paper trace | Hypothesis [I], corroboration and safe remediation | Retest ID / status |
|---|---|---|---|---|
| Wrong cwd / path | | | | |
| Quoting / unexpected glob expansion | | | | |
| Locale or newline/encoding mismatch | | | | |
| Permission or ownership failure | | | | |
| Missing command / unsupported option | | | | |
| Masked pipeline failure / status overwritten | | | | |
| Output already exists / unsafe link | | | | |
| Resource scope, unit or denominator confusion | | | | |
| Unverified job identity / stale PID | | | | |
| Unsafe package source or unexpected transaction | | | | |
| Script syntax vs safety misconception | | | | |
| Other / unresolved | | | | |

Diagnosis order: stop → verify physical cwd and case → check identity/version/help → verify fixture bytes, encoding, locale and permissions → isolate a read-only stage → compare predicted/observed streams and status → independent cross-check → fresh safe retest. Never escalate privileges, suppress errors, or modify the source fixture to force success.

### 9.3 Learning-source record

Record only the references used for your study: relevant lesson, roadmap reference register ID, local help/man page or official version-specific documentation consulted. A source title or ID is enough for this journal; the full roadmap source register is the reference. A failed retrieval is U, not verification. A reference test V is not learner O. Do not copy full manuals or include sensitive machine identifiers.

| Date | Lesson / command | Source title or register ID | Applicable implementation/version | What it supports (own words) | Evidence D/V/U / unresolved gap |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

## 10. Lab, project and mastery evidence

### 10.1 Separate cases and fixture identity

Use a newly created approved private root for each case. The seven original source files are listed below; the synthetic logs have five fields (HH:MM, severity, service, three-digit illustrative status, latency in milliseconds), no header, ASCII-compatible UTF-8/LF, trailing LF, no embedded delimiters or secrets. Treat ERROR as exact severity, not a numeric status threshold. Do not invent data or use actual personal logs. `out/` and `scratch/` start empty. Reference hash values are in the roadmap fixture ledger and eventual lab/project instructions; do not alter the inputs or copy the guided answers into independent cases.

| Case | Activity | Preflight ID / separate ROOT role | Prediction record | Actual evidence / disposition |
|---|---|---|---|---|
| G | Guided lab | | | |
| I | Independent practice | | | |
| P | Assessed project | | | |
| M | Fresh mastery task | | | |

For each case, copy and complete the following table, retaining reference, initial and final hashes separately. A hash match supports byte equality, not authenticity, durability or proof of origin. If hashes are unavailable, record U and any permitted independent byte comparison; do not claim a hash result.

| Relative source path | Expected bytes/hash [C/S] | Initial observed bytes/hash [O/U] | Final observed bytes/hash [O/U] | Match / limitation |
|---|---|---|---|---|
| `logs/events.log` | | | | |
| `data/numbers.txt` | | | | |
| `data/labels.txt` | | | | |
| `data/name with space.txt` | | | | |
| `data/note.txt` | | | | |
| `data/.note` | | | | |
| `scripts/report.sh` | | | | |

### 10.2 Numeric reasoning and pipeline worksheet (copy per case)

| Measurement | Prediction and calculation [C] | Observed value [O/U] | Verification / discrepancy |
|---|---|---|---|
| Log record/newline count, byte count | | | |
| ERROR, INFO, WARN counts and sum | | | |
| ERROR and WARN/ERROR matching line numbers | | | |
| ERROR count per service and reconciliation | | | |
| Maximum ERROR latency (ms) | | | |
| Sum and arithmetic mean of all latencies (ms) | | | |
| Lexicographic and numeric number order | | | |
| Adjacent and global duplicate counts | | | |
| Each pipeline stage output/status and aggregate status | | | |
| Original input hashes before/after | | | |

Mean latency = sum of included latency values divided by number of included records; label empty-set mean undefined, not zero. Severity and service totals must reconcile to the corresponding selected records. Verify the delimiter and input schema before using line tools. Keep exact numerator/denominator and units; round only for display.

### 10.3 Resource, permission, job and script reasoning worksheet

| Topic | Record context, prediction/calculation, actual observation or U, and limitation |
|---|---|
| CPU: CPU time delta ÷ elapsed wall seconds × 100 (one-CPU basis); divide by logical CPU capacity for total-capacity basis | |
| Memory: (total − available) ÷ total × 100; distinguish available estimate, free, cache and swap activity | |
| Filesystem: used ÷ (used + available) × 100 for df-style reasoning; compare with used ÷ total; distinguish df vs du | |
| Scope: host/guest, process vs system, snapshot/time window, units, source/version and corroboration needed | |
| Permission: owner/group/other rwx, 4/2/1 sum, before/after sample mode, ownership and alternative | |
| Owned job: one bounded sample, verified identity, natural completion, status, no ongoing job; paper alternative if allowed | |
| Package trust: proposed source, local-only query/simulation, verification, no real package change | |
| Script: interpreter, exact file identity, arguments, line-by-line trace, syntax status, good/bad argument outcomes, input hashes | |

The formulas are introductory manual reasoning models, not guarantees that every tool displays an identical percentage. Zero denominators are undefined. Use only the supplied synthetic cases or approved scoped observations; no workload generation to obtain metrics. A resource snapshot supports observations and hypotheses, not a root-cause conclusion.

### 10.4 Guided and independent practice

Read [Labs/README.md](Labs/README.md), then [guided lab](Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) and [independent practice](Labs/02-independent-practice-and-evidence.md) in order. Track separate G and I evidence, scores and remediation. Do not treat a guided success as independent mastery.

| Activity | Evidence IDs | Safety / evidence gate | Score / pending tasks | Remediation and retest |
|---|---|---|---|---|
| G guided lab | | | | |
| I independent practice | | | | |

### 10.5 Assessed project

Study [Projects/README.md](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md) before attempting [the assessed project](Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md) on a fresh P case. This journal supplements, not replaces, the official rubric. Score all criteria 0–2; require every criterion = 2 (24/24) plus mandatory hard gates. Where the roadmap permits documented alternatives, record conceptual competency and explicitly mark any missing mandatory live demonstration pending.

| Criterion | Evidence ID / independent verification | Score (0–2) | Remediation / hard-gate status |
|---|---|---|---|
| P01 Environment and safety | | | |
| P02 File inventory/navigation | | | |
| P03 Safe file operations | | | |
| P04 Inspection and pattern search | | | |
| P05 Text processing | | | |
| P06 Pipelines | | | |
| P07 Streams/redirection | | | |
| P08 Quoting and environment | | | |
| P09 Permissions and least privilege | | | |
| P10 Resource and job analysis | | | |
| P11 Package trust and script reading | | | |
| P12 Evidence integrity/reproducibility | | | |
| Total (out of 24) | | | |

## 11. Mastery tracker and remediation

### 11.1 Per-lesson scorecard

All independently mastered outcomes must be 2 before module exit; keep awareness/deferred depth separate. Evidence must show reasoning, not merely command screenshots. This is a learner tracker, not pre-awarded credit.

| Lesson | Own explanation/diagram ID | Test or trace ID | Safety check | Score 0–2 | Revisit date / unresolved gap |
|---|---|---|---|---|---|
| [01](01-terminal-shell-console-and-command-line-interfaces.md) | | | | | |
| [02](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md) | | | | | |
| [03](03-safe-terminal-usage-sandbox-and-command-help.md) | | | | | |
| [04](04-pwd-ls-cd-and-path-navigation.md) | | | | | |
| [05](05-mkdir-touch-cp-mv-and-safe-removal.md) | | | | | |
| [06](06-cat-less-head-tail-and-file-inspection.md) | | | | | |
| [07](07-find-grep-and-pattern-matching-basics.md) | | | | | |
| [08](08-sort-uniq-cut-wc-and-text-processing.md) | | | | | |
| [09](09-stdin-stdout-stderr-and-exit-codes.md) | | | | | |
| [10](10-pipes-and-input-output-redirection.md) | | | | | |
| [11](11-shell-quoting-globbing-and-escaping.md) | | | | | |
| [12](12-environment-variables-path-and-command-resolution.md) | | | | | |
| [13](13-users-groups-permissions-chmod-and-least-privilege.md) | | | | | |
| [14](14-ps-top-free-df-du-and-resource-inspection.md) | | | | | |
| [15](15-jobs-background-processes-and-safe-process-termination.md) | | | | | |
| [16](16-package-installation-and-updates-from-trusted-sources.md) | | | | | |
| [17](17-shell-script-reading-and-execution-awareness.md) | | | | | |

### 11.2 Formative and summative gate record

Use [practice questions](practice-questions.md) and [module review and mastery check](module-review-and-mastery-check.md) for actual assessment content, after project acceptance. Do not fill these scores from the answer key. Critical question requirements are those specified in the roadmap, not an optional average-score target.

| Gate | Required outcome | Your evidence / score / status |
|---|---|---|
| Entry | ≥13/15; all of 4, 7, 11–15 correct | |
| 17 lessons | All M-depth outcomes independently 2 | |
| G and I | Accepted independent evidence and mandatory safety | |
| P project | All 12 criteria = 2; 24/24; hard gates passed | |
| Formative practice | ≥43/51; all specified safety/stream critical items correct | |
| Summative theory | ≥18/20; all starred K items correct | |
| Fresh M practical | Eight tasks independently 2; 16/16; hard gates | |
| Core live Bash | All required demonstrations complete; no mandatory practical gaps | |
| Final exit | All preceding gates satisfied and notes/evidence traceable | |

Formative critical IDs: 3.2–3.3, 5.2–5.3, 7.3, 9.2–9.3, 10.1–10.3, 11.2–11.3, 12.3, 13.2–13.3, 15.2–15.3, 16.2–16.3, 17.2–17.3. Summative starred IDs: K3, K5, K9, K10, K11, K13, K14, K17, K18, K19, K20. Check the corresponding assessment file for the exact question and grading criteria.

| Fresh M task | Evidence ID / score 0–2 | Independent verification / pending gap |
|---|---|---|
| 1 — Environment, inventory, safe operations | | |
| 2 — Inspection, patterns and statuses | | |
| 3 — Counts, fields, pipelines and numerical reasoning | | |
| 4 — Streams, redirection and masked failure | | |
| 5 — Quoting, environment, permissions | | |
| 6 — Resource interpretation and owned-job lifecycle | | |
| 7 — Package trust and script reading/execution | | |
| 8 — Hashes, evidence, safe diagnosis and cleanup | | |
| Total out of 16 | | |

Core live demonstrations: approved workspace, navigation and file operations; literal and regex searching; pipelines/streams/status; quoting and environment; script inspection and execution; independent re-verification. A paper fallback is useful but cannot satisfy these mandatory live requirements. Document optional platform resource, pager, permissions, job and package alternatives when permitted by the roadmap.

### 11.3 Open questions and remediation log

| Gap ID | Concept / why it matters | Prior lesson or module to revisit | New equivalent test and evidence | Retest date / result |
|---|---|---|---|---|
| | | | | |
| | | | | |

## 12. Engineering handoff and reflection

Write a short independent explanation of how one safe command workflow becomes a reliable engineering workflow: define intended input, verify permissions and identity, isolate transformations, capture errors, independently validate outputs, and preserve evidence. Explain why a successful command status is not proof of correctness or authorization.

| Downstream area | Your transfer example / what remains deferred |
|---|---|
| Software Engineering / Backend / Distributed Systems | |
| Data Engineering | |
| DevOps / SRE / Platform Engineering | |
| ML / Deep Learning / MLOps | |
| GenAI / LLM Engineering / Agentic AI | |
| AI Infrastructure / Full-Stack AI | |
| AI Solution Engineering and Architecture | |

Future modules expand program/runtime fundamentals, networking, security, virtualization, accelerators, performance, developer tooling and integrated readiness. The dedicated `02-Linux_Fundamentals/` stage covers deeper Linux operations, administration, scripting, text processing, networking and troubleshooting. This journal records introductory command literacy, not professional certification or readiness for those advanced responsibilities. Do not claim readiness for the entire stage solely from Module 11.

### Final learner reflection (complete only after assessment)

- Concepts I can explain without notes:
- Commands/workflows I can safely reproduce:
- Misconceptions I corrected:
- Independent evidence supporting my conclusions:
- Unresolved limitations and deferred topics:
- Final mastery status and date:

Stop here until explicitly instructed to advance. For now, after setting up this journal and passing the entry gate, the next lesson is [01-terminal-shell-console-and-command-line-interfaces.md](01-terminal-shell-console-and-command-line-interfaces.md).
