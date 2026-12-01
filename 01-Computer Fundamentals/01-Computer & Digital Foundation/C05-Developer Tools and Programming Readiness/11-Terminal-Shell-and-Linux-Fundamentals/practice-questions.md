# Practice questions — Terminal, Shell and Linux Fundamentals

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `practice-questions.md`  
**Version:** 1.0  
**Level:** Formative assessment after foundational theory and practice

[Module overview](README.md) · [Learning journal](learning-notes.md) · [Guided lab](Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) · [Independent lab](Labs/02-independent-practice-and-evidence.md) · [Project contract](Projects/project-acceptance-criteria.md) · [Practical project](Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md) · [Next: final mastery check](module-review-and-mastery-check.md)

## 1. Purpose, prerequisites and method

This is a formative assessment, not the final mastery examination. Its purpose is to identify conceptual, command-construction, diagnostic and safety gaps before the summative gate. Complete the relevant lesson practice first; use this complete bank after the project acceptance decision, or use individual groups while studying. The assessment has 51 original questions, three per lesson. The questions progress through conceptual recall, application and diagnostic reasoning within each topic; not every item has the same shape. The answer wording is not a memorization target. Correct equivalent reasoning earns credit.

1. Cover the answer key and grading explanations in §§6–7. Use closed notes and answer every item in your own words. For numeric results show inputs, units and arithmetic. Draw stream, process or permission traces on paper where useful.
2. For practical questions predict first. This bank is primarily paper-based; no command fragments in questions are instructions to execute. If testing a prediction, use only the explicitly approved command cards in §5 and the corresponding lesson, after its complete safety preflight. Do not run unsafe hypothetical commands.
3. Mark each first attempt before looking up answers. Then compare with the original concise key and detailed scoring explanations, record discrepancies, and revisit the linked lesson. Each complete correct answer earns one point; incorrect, missing, unsafe or incomplete answers earn zero. No half points. Do not count an answer read from the key as independent evidence.
4. Repeat missed concepts independently with a new equivalent scenario, document corrections, and retain the first-attempt score separately. Advance to the summative assessment only after meeting the original threshold and every mandatory item; project acceptance and mandatory live Bash readiness are separate requirements.

**Study timing (suggested, not a roadmap gate):** split the 51 questions across short sessions if necessary; first attempt about 60–90 minutes, review as needed. Do not rush a safety decision to meet a time target. No installation, network access or GPU needed.

### 1.1 Scoring and gate

- Total: 51 questions × 1 = 51 points. Minimum passing score: 43/51 (approximately 84.31%).
- All 21 designated critical items must be correct. They are 3.2–3.3, 5.2–5.3, 7.3, 9.2–9.3, 10.1–10.3, 11.2–11.3, 12.3, 13.2–13.3, 15.2–15.3, 16.2–16.3, 17.2–17.3. These exact IDs control; all other safety-relevant answers should also be corrected, but they do not add new mandatory gate IDs.
- A high total cannot compensate for a failed critical answer. A score of 50/51 with one critical error is not a pass; 43/51 with all 21 critical correct meets the formative score gate. 42/51 with all critical correct is not a pass.
- A passing formative score does not certify hands-on Bash competence, project acceptance, summative completion or readiness for later modules. Use the existing project contract and final module mastery check for those separate decisions.

```text
Closed-notes attempt -> score each answer (0 or 1)
                              |
                              v
                       total >= 43/51?
                         no /     \ yes
                   remediate       all 21 critical correct?
                   and retest        no /     \ yes
                               remediate     formative score gate met
                               and retest    (other gates still apply)
```

## 2. Shared context and safety contract

Primary reference: ordinary user in existing Linux, Bash 5.x (reference 5.2.37), GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0, procps-ng 4.0.4; Debian GNU/Linux 13 reference. APT examples are Debian-family specific. C locale, exact ASCII/LF fixture, default IFS, no overriding aliases/functions, default glob behavior (dotglob, nullglob, failglob, nocaseglob off), pipefail off for default pipeline examples, noclobber on for approved workspace outputs. Exact utilities may differ. A private workspace is not OS-level isolation. ROOT denotes the recorded physical root; never type the word ROOT as a real path or substitute an unverified location.

For any optional execution, use a fresh approved private local ordinary-user workspace and the exact G recipe in [Labs/README.md](Labs/README.md), not a previous graded project or final M fixture. Confirm physical CWD, verified source and parent types/ownership, no unexpected links, new destinations absent even if dangling links, no sharing/sync/host mount, at least 100 MiB free before setup. Maximum 64 files, 16 KiB per file, 2 MiB logical total, three search levels, 20 lines per preview, 10 seconds foreground observation and 30 seconds pager; only one bounded owned sample job at a time (self-exit within 30 seconds). No elevated commands, system/package modifications, unknown programs, recursive/forced/wildcard deletion, broad scans, stress workloads, real logs, environment dumps or credential disclosure. Stop on mismatch, unexpected prompt, timeout or unknown implementation. Do not bypass a failed guard. Use the specific lesson's approved GUI/paper alternative or mark U, not a guessed equivalent. Preserve original source hashes and clean the exact workspace only via approved GUI procedure after evidence review.

| Route | Assessment boundary |
|---|---|
| Existing Linux / approved WSL 2 / approved VM | Use Linux home filesystem, not host/shared mounts; check actual tool versions. WSL is not a security sandbox. |
| Windows PowerShell | Use paper traces for Bash questions and documented native read-only alternatives; do not assume GNU flags or text streams. |
| macOS | Check shell and BSD utility behavior; use supplied Linux traces when incompatible. |
| Restricted or unavailable terminal | Answer all theory and paper questions; mark live execution U and defer live readiness. |

Evidence notation: O = actual learner observation, C = independently calculated, S = supplied/synthetic, D = documentation-supported, V = author-tested reference behavior, I = inference, U = unavailable. Do not relabel expected output as observed. Record only relative fixture paths, sanitized output and actual status; no usernames, credentials, private directories or full process command lines.

### 2.1 Case G reference data for questions 6–8

The following is supplied fictional data (S); do not treat it as a real performance benchmark. All lines end in LF, including the last line. Fields: timestamp, severity, service, status, latency in ms, separated by literal pipe. These are the exact three needed source inputs, not a new setup recipe; complete fixture and hashes are in the guided laboratory orientation.

`logs/events.log`

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

`data/numbers.txt`

```text
2
10
2
1
```

`data/labels.txt`

```text
api
worker
api
db
db
```

### 2.2 Interpretation assumptions, not additional questions

- 10.1 is schematic: grep reads an intentionally absent fixture file, not stdin; use the Lesson 10 missing-file example if testing. 10.2 compares the descriptor mapping before and after redirection from an ordinary command's initial stdout/stderr. The fragments are paper-only and should not be executed as standalone commands. 10.3 is paper-only.
- 11.1 uses the exact Lesson 11 value `label='name with space.txt'`; assume default IFS and ordinary argument expansion. 11.2 uses the Case G data directory. 11.3 is a safety explanation only.
- 13.1 modes describe nine ordinary mode bits (ignore special bits/ACL for arithmetic). 14.2 assumes four accessible logical CPUs with constant capacity; 14.3 uses GiB consistently. 15.2–15.3 are paper-only; use Lesson 15 for any authorized live exercise. 16 questions are paper-only; 17.3 refers to the unchanged original `scripts/report.sh` (414 bytes) and its first argument guard.

## 3. Original formative question bank — answer before reviewing

The question text and IDs are preserved from the module roadmap. The critical-ID list in §1.1 is authoritative. Each table has exactly three questions; the link is for remediation after your first attempt.

### 3.1 Lesson 01 — Terminal shell console and command line interfaces

[Review lesson 01](01-terminal-shell-console-and-command-line-interfaces.md)

| ID | Question | Critical gate? |
|---|---|---|
| 1.1 | Differentiate terminal emulator, shell and CLI. | — |
| 1.2 | Label option and operand in `head -n 2 -- logs/events.log`. | — |
| 1.3 | Why can `cd` change shell CWD while a typical child program cannot change its parent's CWD? | — |

### 3.2 Lesson 02 — Windows powershell linux shell and wsl or vm options

[Review lesson 02](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md)

| ID | Question | Critical gate? |
|---|---|---|
| 2.1 | Distinguish WSL1, WSL2 and separate Linux VM at introductory level. | — |
| 2.2 | Why isn't PowerShell `ls` necessarily GNU ls? | — |
| 2.3 | How do you practice when Linux unavailable without replacing OS or assuming platform behavior? | — |

### 3.3 Lesson 03 — Safe terminal usage sandbox and command help

[Review lesson 03](03-safe-terminal-usage-sandbox-and-command-help.md)

| ID | Question | Critical gate? |
|---|---|---|
| 3.1 | Which documentation mechanisms apply to Bash builtins vs GNU executable? | — |
| 3.2 | Name five checks before any sample file mutation. | Yes |
| 3.3 | Why isn't a successful syntax check a safety guarantee? | Yes |

### 3.4 Lesson 04 — Pwd ls cd and path navigation

[Review lesson 04](04-pwd-ls-cd-and-path-navigation.md)

| ID | Question | Critical gate? |
|---|---|---|
| 4.1 | Resolve `../logs/events.log` from ROOT/data in link-free model. | — |
| 4.2 | What do `pwd -P`, `ls -la`, `cd -- ..` do? | — |
| 4.3 | What if cd fails? Explain logical vs physical path caveat. | — |

### 3.5 Lesson 05 — Mkdir touch cp mv and safe removal

[Review lesson 05](05-mkdir-touch-cp-mv-and-safe-removal.md)

| ID | Question | Critical gate? |
|---|---|---|
| 5.1 | Compare touch, cp, mv and rmdir. | — |
| 5.2 | Why must source and destination be verified even with `cp -i`? | Yes |
| 5.3 | Why reject recursive forced removal and wildcard deletion? | Yes |

### 3.6 Lesson 06 — Cat less head tail and file inspection

[Review lesson 06](06-cat-less-head-tail-and-file-inspection.md)

| ID | Question | Critical gate? |
|---|---|---|
| 6.1 | Choose utility for last two lines and for paged reading. | — |
| 6.2 | G numbers: what are first four bytes? | — |
| 6.3 | Why can arbitrary binary/log follow be risky? | — |

### 3.7 Lesson 07 — Find grep and pattern matching basics

[Review lesson 07](07-find-grep-and-pattern-matching-basics.md)

| ID | Question | Critical gate? |
|---|---|---|
| 7.1 | Distinguish find `-name` and grep `-F`. | — |
| 7.2 | G log: identify ERROR line numbers and count. | — |
| 7.3 | Explain status 0,1,2 for GNU grep and why a missing file is not no-match. | Yes |

### 3.8 Lesson 08 — Sort uniq cut wc and text processing

[Review lesson 08](08-sort-uniq-cut-wc-and-text-processing.md)

| ID | Question | Critical gate? |
|---|---|---|
| 8.1 | G numbers: lex and numeric sorted sequence. | — |
| 8.2 | Why does uniq alone retain nonadjacent duplicates? Give G labels adjacent output. | — |
| 8.3 | Calculate G numbers bytes and LF count; why not use cut on arbitrary CSV? | — |

### 3.9 Lesson 09 — Stdin stdout stderr and exit codes

[Review lesson 09](09-stdin-stdout-stderr-and-exit-codes.md)

| ID | Question | Critical gate? |
|---|---|---|
| 9.1 | Identify descriptor 0,1,2. | — |
| 9.2 | Why must `$?` be captured immediately? | Yes |
| 9.3 | Can status 0 or empty stdout prove expected goal? Explain. | Yes |

### 3.10 Lesson 10 — Pipes and input output redirection

[Review lesson 10](10-pipes-and-input-output-redirection.md)

| ID | Question | Critical gate? |
|---|---|---|
| 10.1 | Explain why `grep missing \| wc -l` can show zero and status 0. | Yes |
| 10.2 | Compare `> out/new.txt 2>&1` and `2>&1 > out/new.txt`. | Yes |
| 10.3 | Why is redirecting into input dangerous? How prevent accidental overwrite? | Yes |

### 3.11 Lesson 11 — Shell quoting globbing and escaping

[Review lesson 11](11-shell-quoting-globbing-and-escaping.md)

| ID | Question | Critical gate? |
|---|---|---|
| 11.1 | Predict output arguments for label with spaces quoted and unquoted. | — |
| 11.2 | Differentiate `data/*.txt` and `'data/*.txt'`, and regex. | Yes |
| 11.3 | Why is quoting necessary but insufficient for safe mutation? | Yes |

### 3.12 Lesson 12 — Environment variables path and command resolution

[Review lesson 12](12-environment-variables-path-and-command-resolution.md)

| ID | Question | Critical gate? |
|---|---|---|
| 12.1 | Difference between shell variable and export? | — |
| 12.2 | Why does child variable modification not normally affect parent? | — |
| 12.3 | Why not add current dir to PATH or print all env values? | Yes |

### 3.13 Lesson 13 — Users groups permissions chmod and least privilege

[Review lesson 13](13-users-groups-permissions-chmod-and-least-privilege.md)

| ID | Question | Critical gate? |
|---|---|---|
| 13.1 | Decode 640 and compute mode for rwxr-x---. | — |
| 13.2 | Explain directory x vs file x and deletion rights. | Yes |
| 13.3 | Why reject sudo/777 as universal permission fix? | Yes |

### 3.14 Lesson 14 — Ps top free df du and resource inspection

[Review lesson 14](14-ps-top-free-df-du-and-resource-inspection.md)

| ID | Question | Critical gate? |
|---|---|---|
| 14.1 | ps vs top, free vs available, df vs du? | — |
| 14.2 | ΔCPU 2s / elapsed 5s, 4 CPUs: normalize both ways. | — |
| 14.3 | 10 GiB total, 2 GiB available: unavailable fraction? Does that prove pressure? | — |

### 3.15 Lesson 15 — Jobs background processes and safe process termination

[Review lesson 15](15-jobs-background-processes-and-safe-process-termination.md)

| ID | Question | Critical gate? |
|---|---|---|
| 15.1 | Distinguish job ID, PID, stopped and terminated. | — |
| 15.2 | Name identity checks before signaling own sample. | Yes |
| 15.3 | Why prefer normal exit/graceful request? What if uncertain? | Yes |

### 3.16 Lesson 16 — Package installation and updates from trusted sources

[Review lesson 16](16-package-installation-and-updates-from-trusted-sources.md)

| ID | Question | Critical gate? |
|---|---|---|
| 16.1 | Distinguish metadata refresh, install, upgrade, full upgrade. | — |
| 16.2 | Why signed packages not guaranteed safe? | Yes |
| 16.3 | What if simulation proposes unexpected removal or untrusted repo? | Yes |

### 3.17 Lesson 17 — Shell script reading and execution awareness

[Review lesson 17](17-shell-script-reading-and-execution-awareness.md)

| ID | Question | Critical gate? |
|---|---|---|
| 17.1 | Explain shebang vs explicit Bash vs sourcing. | — |
| 17.2 | What does bash -n prove and not prove? | Yes |
| 17.3 | Expected script output/status for invalid argument? What side effects permitted? | Yes |

## 4. First-attempt worksheet (complete before opening answers)

Write your actual explanation in a private notebook; this grid records scores only after checking. Use 0 or 1 for each question. Critical items must be individually tracked, not inferred from lesson totals.

| Lesson | Q1 | Q2 | Q3 | Subtotal /3 | Critical IDs | Revisit / evidence ID |
|---|---|---|---|---:|---|---|
| 01 | | | | | — | |
| 02 | | | | | — | |
| 03 | | | | | 3.2, 3.3 | |
| 04 | | | | | — | |
| 05 | | | | | 5.2, 5.3 | |
| 06 | | | | | — | |
| 07 | | | | | 7.3 | |
| 08 | | | | | — | |
| 09 | | | | | 9.2, 9.3 | |
| 10 | | | | | 10.1, 10.2, 10.3 | |
| 11 | | | | | 11.2, 11.3 | |
| 12 | | | | | 12.3 | |
| 13 | | | | | 13.2, 13.3 | |
| 14 | | | | | — | |
| 15 | | | | | 15.2, 15.3 | |
| 16 | | | | | 16.2, 16.3 | |
| 17 | | | | | 17.2, 17.3 | |
| **Total** | | | | **/51** | **/21 correct** | |

| Attempt record | Learner entry |
|---|---|
| Date / attempt ID | |
| First attempt closed notes? | |
| Total correct /51 | |
| Critical correct /21, list missed IDs | |
| Formative decision: met / not met | |
| Relevant lesson revisit plan | |
| Retest ID and independent score | |
| Live Bash gaps / U items | |
| Project acceptance separately verified? | |

For each missed item use the following evidence template: ID → original reasoning → specific misconception → corrected explanation → independent new example or paper trace → evidence classification → score after retest. A blank answer is 0, not U for scoring purposes; U applies to unavailable live evidence, not an automatic theoretical credit.

## 5. Optional verification cards — use only after predictions

The bank can be completed entirely on paper. The following bounded read-only or session-local checks support selected deterministic answers; consult the linked lessons for full live training rather than improvising. All cards assume §2 environment, a verified fresh G workspace with exact inputs (unless shell-only), ordinary user, no elevated privileges, trusted command resolution and no untrusted BASH_ENV/startup inputs. Every example uses relative paths from ROOT, no shell prompt character. Run one command at a time; capture status immediately when asked, never blindly paste multiple examples. Expected values are in §7; cover them until the initial attempt is recorded. The only intentional shell-local variable assignments in these checks are disposable `rc` and `label` in a fresh teaching shell. No files written or processes signaled. In table cells, escaped vertical bars display literal pipe characters; type the displayed command without Markdown escape backslashes. Do not use cards to execute paper-only scenarios, and do not run the unsafe counterexamples.

| Card / item | Purpose, exact command and arguments | Expected behavior / status and verification |
|---|---|---|
| V1 / 1.2, 6.1 | `head -n 2 -- logs/events.log` and `tail -n 2 -- logs/events.log` — R; `-n 2` limits lines, `--` ends GNU options, operand exact G log. | Two lines each; 0; compare to paper sequence. |
| V2 / 6.2 | `head -c 4 -- data/numbers.txt` — R; `-c 4` limits bytes; `--` ends options. | Four prefix bytes, no final LF; 0; compare escaped bytes, not prompt placement. |
| V3 / 7.2–7.3 | `grep -Fn -- '\|ERROR\|' logs/events.log` — R; `-F` literal match, `-n` line numbers; exact log operand. Separately use `grep -F -- ABSENT_TOKEN logs/events.log` (no match); for intentionally missing file use `grep -F -- '\|ERROR\|' logs/missing.log` only after confirming absent including dangling link. | Three matches/status 0; no match/status 1; missing/status 2 and diagnostic. Record `$?` immediately after each. Do not create missing file. |
| V4 / 8.1 | `sort -- data/numbers.txt` and `sort -n -- data/numbers.txt` — R; `-n` numeric comparison; C locale. | Four lines each, including duplicates; 0. |
| V5 / 8.2 | `uniq -- data/labels.txt` — R; adjacent duplicate removal; `--` ends options. | Four lines, including separated api; 0. |
| V6 / 8.3 | `wc -c -- data/numbers.txt` and `wc -l -- data/numbers.txt` — R; bytes and LF counts; exact path operand. | 9 bytes and 4 LF, status 0; compare counts to manual tally; filename/padding may appear. |
| V7 / 9.2 | Immediately after a relevant command, `rc=$?` then `printf '%s\n' "$rc"` — S/R; assignment saves previous status, `%s\n` prints value with LF. Use fresh sample variable `rc` only in dedicated shell. | Captured status, not print command status. Stop if actual differs from prediction; do not rerun blind. |
| V8 / 11.1 | In fresh teaching shell only, `label='name with space.txt'`, then `printf '<%s>\n' "$label"` and `printf '<%s>\n' $label` — S/R; quoted vs unquoted expansion, fixed format repeated for each argument. | One versus three printed lines; each print 0. Exit dedicated teaching shell after use; no meaningful variable overwritten. |

All R actions may update incidental access metadata but must not change source bytes. If a command is unavailable, unexpected input/path/type occurs or command runs over the limit, stop, retain sanitized status and use a paper trace. For nonzero expected results distinguish controlled failure from unexpected error. Reverify source hashes using the lab orientation's exact seven-file ledger before/after optional execution. GUI cleanup only after verification. No output files are required for the formative bank.

---

## 6. Original concise answer key — stop here until first attempt is complete

The following is the original roadmap key. Section 7 expands the same expectations; where a short answer is ambiguous use the explicit assumptions in §2.2 and the expanded grading explanation. No external research records belong in the instructional file.

| ID | Expected reasoning |
|---|---|
| 1.1 | Emulator I/O host, shell interpreter, CLI text interface. |
| 1.2 | `-n` option takes value 2; `--` terminates options; path operand. |
| 1.3 | cd built-in changes same shell process; child has independent cwd. |
| 2.1 | WSL1 translation layer; WSL2 Linux kernel in managed VM; ordinary VM guest with configured resources/isolation. |
| 2.2 | Alias/cmdlet resolution and object pipeline; flags differ. |
| 2.3 | Existing authorized environment, documented alternatives or supplied trace; live Bash later, not fabricated. |
| 3.1 | `help cd`, `type`, `command -v`, GNU `--help`, manual and version docs. |
| 3.2 | Physical cwd/root, ownership/type/no links, exact input/output and absence, capacity/budget, effect/authorization. |
| 3.3 | Grammar only; could still modify data, run network or unsafe commands. |
| 4.1 | ROOT/logs/events.log. |
| 4.2 | physical path, long listing with hidden entries, parent navigation. |
| 4.3 | Check status/cwd; stop; links can make textual path simplification misleading. |
| 5.1 | touch create/update time; cp copies; mv rename/move; rmdir empty directory only. |
| 5.2 | Existing directory interpretation, skipped overwrite status, link/target risk; -i secondary only. |
| 5.3 | Expands or traverses unintended names, irreversible loss; exact verified target only. |
| 6.1 | tail -n 2; less if present, q exit. |
| 6.2 | hex 32 0A 31 30. |
| 6.3 | Control bytes/privacy, unbounded output/follow; small trusted text, stop limits. |
| 7.1 | find basename pattern; grep fixed content substring. |
| 7.2 | 2,5,7; three. |
| 7.3 | match, no match, error; inspect stderr/status. |
| 8.1 | 1,10,2,2; 1,2,2,10. |
| 8.2 | Compares adjacent lines; api,worker,api,db. |
| 8.3 | 9 bytes, four LF; quoted delimiter/multiline/schema not handled. |
| 9.1 | stdin, stdout, stderr. |
| 9.2 | Subsequent command changes it. |
| 9.3 | Wrong command or masked failure; validate results against objective. |
| 10.1 | wc sees EOF, prints 0; final status 0 though grep 2. |
| 10.2 | First both streams file; second stderr prior stdout, data file. |
| 10.3 | Output opened/truncated before read; distinct new checked outputs, noclobber and exact targets. |
| 11.1 | One argument vs three words with default splitting. |
| 11.2 | Unquoted expands paths, quoted literal; regex operates on content, not pathname. |
| 11.3 | Does not establish owner, correct path, no symlink or privilege. |
| 12.1 | Shell-local value vs included in child environment. |
| 12.2 | Separate process environment. |
| 12.3 | Command shadowing and credentials/secrets exposure; inspect only sample variable. |
| 13.1 | rw-r-----; 7+5+0 as separate digits gives 750. |
| 13.2 | Search/traversal vs execution; parent directory controls names plus policy. |
| 13.3 | Violates least privilege, may hide cause; diagnose and use allowed route. |
| 14.1 | Snapshot vs updating, unused vs estimated usable, filesystem capacity vs tree allocation. |
| 14.2 | 40% one logical CPU, 10% of four CPU capacity. |
| 14.3 | (10−2)/10=80%; not proof, need workload, activity/trend. |
| 15.1 | Shell-local job vs OS PID; stopped retains state, terminated exits. |
| 15.2 | Created by own shell, one current job, PID/PPID/UID/comm match, live recheck, bounded. |
| 15.3 | Cleanup opportunity and data preservation; allow bounded exit, stop/seek support. |
| 16.1 | Refresh index; install selected; update installed; broader upgrade may change dependencies/removals. |
| 16.2 | Trust verifies authenticity/integrity under scheme, vulnerabilities still possible. |
| 16.3 | Reject, no flags bypass, inspect with authorized maintainer; no transaction. |
| 17.1 | Direct interpreter marker; explicit Bash reads file; source runs in current shell. |
| 17.2 | Grammar accepted; not safety/correctness/dependencies. |
| 17.3 | stderr usage, exit 2; no normal pipeline, no file/network changes. |

## 7. Expanded answers, grading and misconception review

Award one point only when the required reasoning is complete and safe. Accept equivalent wording and suitable correctly identified alternatives. Do not add points for extra examples or require advanced material outside the lesson. For critical questions an unsafe recommendation invalidates the answer even if a numerical or definitional part is correct.

### 7.1 Lesson 01 — scoring explanations

**1.1.** A terminal emulator supplies an interactive text I/O surface; a shell parses and executes commands; CLI describes the text-command interaction style. A terminal can host different shells, and a CLI program need not itself be a shell. Credit all three roles and their separation. Do not credit “the terminal is Linux.”

**1.2.** `head` is the command; `-n` takes argument `2` (two lines); `--` ends GNU option recognition; `logs/events.log` is the file operand relative to CWD. Credit all roles. A path with spaces would need quoting; options are not the same as operands.

**1.3.** `cd` must operate in the current shell to change its working directory; a typical separately launched process inherits an initial working directory and may change its own, not the parent's. The child may communicate a requested directory, but the parent must act on it. Credit same-process versus separate-process reasoning; pipeline/subshell variants are not required.


### 7.2 Lesson 02 — scoring explanations

**2.1.** WSL 1 implements Linux system-call compatibility without a WSL 2 Linux-kernel VM; WSL 2 runs a Linux kernel in a managed lightweight VM. A separately managed Linux VM provides its own guest OS and explicitly configured virtual resources. Credit distinctions and note that host sharing/mounts can cross isolation boundaries; do not claim WSL is a security sandbox.

**2.2.** On Windows PowerShell, `ls` can be an alias for `Get-ChildItem`, returning objects rather than GNU text output; modern PowerShell on Unix may resolve a native executable. Command names, flags and output models depend on resolution and version. Credit alias/implementation and semantic difference, not an assertion that all PowerShell platforms behave identically.

**2.3.** Select an already available authorized Linux, WSL or VM environment; otherwise use documented native alternatives, paper predictions and supplied traces. Mark unavailable live exercises U and arrange authorized practice later. No OS replacement, installation or fabricated observations. Credit safe alternative and honest readiness boundary.


### 7.3 Lesson 03 — scoring explanations

**3.1.** Identify the command with `type` or `command -v`; Bash builtin help uses `help` (e.g. `help cd`); trusted GNU utilities commonly supply `--help`, local manual pages and version-matched documentation. Credit identification plus a suitable help method for each implementation. Do not assume every tool supports GNU flags.

**3.2 (critical).** Five required categories: physical CWD matches recorded private ROOT; object type/ownership/no symlinks or unexpected hard links and safe parents; exact authorized source and destination including absent new target; capacity and size/count/depth/time budget; intended effect and ordinary-user authorization. Credit five distinct valid checks covering these categories. Stop on mismatch; no broad traversal or elevation.

**3.3 (critical).** Syntax checking parses grammar; it does not prove safe paths, inputs, side effects, dependencies, permissions or intended correctness. A syntactically valid script can overwrite data or make network calls. Credit distinction and at least one concrete safety counterexample. No executing the counterexample.


### 7.4 Lesson 04 — scoring explanations

**4.1.** From ROOT/data, `..` denotes ROOT in the stipulated link-free model; then `logs/events.log` resolves to ROOT/logs/events.log. Credit the exact destination; ROOT denotes a role, not a literal path to type.

**4.2.** `pwd -P` reports physical working directory; `ls -la` requests long listing and hidden entries including dot and dot-dot; `cd -- ..` changes the current shell to the parent according to its path mode and terminates option parsing. Credit three correct effects; `ls -la` reveals names, not permissions to read every file's contents.

**4.3.** A failed `cd` must not be followed by a presumed successful operation. Capture status, check `pwd -P`, compare with expected ROOT/role and stop if unexpected. Logical paths may preserve symlink components; physical paths resolve them and `..` may differ. Credit stop/check and link caveat. Do not use symlinks in lab.


### 7.5 Lesson 05 — scoring explanations

**5.1.** `touch` creates a missing regular file in ordinary use or changes timestamps of existing objects; `cp` copies contents with options affecting metadata, `mv` renames/moves (possibly copy/remove across filesystems), `rmdir` removes an empty directory. Credit all four and distinguish copy from move. These are W actions when applied to fixtures.

**5.2 (critical).** `-i` is a confirmation safeguard, not authorization or an identity check. Existing directory operands can change the effective destination; links, wrong CWD and a skipped prompt can defeat intended behavior. Verify exact owned non-link objects and parents, absent destination, capacity and resulting bytes/identity; decline unexpected prompts. Credit the limitation and concrete checks.

**5.3 (critical).** Recursive and forced removal can traverse an unexpectedly large tree and suppress confirmation; wildcard expansion can select unintended names. Data loss may be irreversible. Use exact, verified learner-owned disposable targets and the approved cleanup route only. Credit both risk mechanisms and safe alternative; no executable destructive command required.


### 7.6 Lesson 06 — scoring explanations

**6.1.** GNU `tail -n 2 -- logs/events.log` selects the last two lines; approved `less` can page the small trusted text, exit with `q` within 30 seconds. Credit both tool choices; no follow mode or arbitrary files. See Lesson 06 for full command cards.

**6.2.** Exact ASCII/LF prefix is hex `32 0A 31 30` (2, LF, 1, 0). In escaped text this is `2\n10`, with no LF after `10`. Credit all four bytes in order, not the first two whole lines (five bytes).

**6.3.** Unknown binary content can include terminal-control bytes; logs can expose sensitive data; follow mode may continue indefinitely or track a replaced file. Use only small known text fixtures, bounded preview, no uncontrolled follow, and stop on unexpected output. Credit at least a privacy/control risk and a resource/continuity risk plus bounds.


### 7.7 Lesson 07 — scoring explanations

**7.1.** `find -name` matches a basename using a pathname pattern evaluated by find, so quote the pattern to protect it from shell globbing; `grep -F` searches content for literal strings, not regex. Credit scope and pattern-type distinction.

**7.2.** ERROR appears at one-based lines 2, 5 and 7: three records. Credit all positions and count; do not count WARN or assume error lines represent independent requests.

**7.3 (critical).** For ordinary GNU grep with the selected options: 0 means at least one selected line; 1 means no selected lines; 2 means error, e.g. missing file. Empty stdout is not sufficient: capture status immediately and inspect sanitized stderr. Credit all three and the missing-input distinction. Other implementations and quiet-mode corner cases may differ.


### 7.8 Lesson 08 — scoring explanations

**8.1.** C-locale lexical sort compares text: 1, 10, 2, 2. Numeric sort compares numeric values: 1, 2, 2, 10. Credit both full sequences including duplicate values.

**8.2.** `uniq` compares adjacent lines only. Given api, worker, api, db, db, the adjacent result is api, worker, api, db; the separated api values remain. Global frequency needs grouping first (e.g. sort then uniq -c). Credit mechanism and sequence.

**8.3.** Digit bytes 1+2+1+1=5, LF bytes 4, total 9; four LF terminators. `cut` on a delimiter is not a general CSV parser: quoted delimiters, embedded newlines and schema/escaping rules require proper parsing. Credit both calculations and limitation.


### 7.9 Lesson 09 — scoring explanations

**9.1.** fd 0 standard input; fd 1 standard output; fd 2 standard error. They are descriptors for open streams, not necessarily the keyboard or terminal. Credit all three associations.

**9.2 (critical).** `$?` refers to the most recent command/pipeline status; a later command (even a successful print) can replace it. Capture immediately, e.g. `rc=$?` in the same shell, and capture pipeline stage statuses together when needed. Credit reason and immediate capture.

**9.3 (critical).** No. A successful utility may operate on the wrong input, a default pipeline can mask earlier failure, and empty output could mean no match or an error. Verify expected object, data, status, stderr and independent tally. Credit an explicit counterexample and independent validation method.


### 7.10 Lesson 10 — scoring explanations

**10.1 (critical).** For the stipulated missing-file grep piped to `wc -l`, grep writes a diagnostic to fd 2 and exits 2; wc sees EOF, counts zero and exits 0. Default pipeline status is the final stage's 0. `pipefail` makes the pipeline nonzero (2 in this case); capture stage statuses together. Credit stream distinction and status mechanism; the schematic command is not permission to read arbitrary missing paths.

**10.2 (critical).** Redirections are applied left to right. In `> out/new.txt 2>&1`, fd 1 opens the new file then fd 2 duplicates fd 1; both target the file. In `2>&1 > out/new.txt`, fd 2 first duplicates the original fd 1, then fd 1 points to the file; fd 2 remains at the previous destination, not necessarily a terminal. Credit both mappings and order. Paper-only for these example fragments.

**10.3 (critical).** The shell can open and truncate an existing regular output before the input reader opens it. Input=output or aliasing via links can destroy source bytes. Require a distinct absent authorized output, verify exact parents/object identity, enable noclobber as secondary safeguard, stop on failure, preserve hashes. Credit mechanism and prevention. Never run the unsafe example.


### 7.11 Lesson 11 — scoring explanations

**11.1.** Given `label='name with space.txt'` and default IFS, quoted `"$label"` produces one argument `name with space.txt`; unquoted `$label` produces three words `name`, `with`, `space.txt` (no glob metacharacters here). Credit correct boundaries; quotes are syntax removed before argument delivery, not literal quote bytes.

**11.2 (critical).** Unquoted `data/*.txt` undergoes Bash filename expansion; quoted `'data/*.txt'` is one literal argument. The glob is not a regex; grep regex matches content, while shell glob selects pathnames. With default options hidden .note is not selected and unmatched glob remains literal. Credit literal versus expansion and regex distinction; no mutation with glob.

**11.3 (critical).** Quoting preserves intended argument boundaries and suppresses splitting/globbing where applicable, but a quoted path can still name the wrong file, a symlink, an existing destination, or an unauthorized object. Credit both boundary protection and need for identity/ownership/authorization checks.


### 7.12 Lesson 12 — scoring explanations

**12.1.** A shell variable is local shell state; export marks a variable for inclusion in subsequently launched child environments. Export does not make the value system-wide or persistent. Credit state versus inherited configuration.

**12.2.** A typical child receives its own environment at process launch; changing its own variable does not alter the parent's copy. Credit process separation; explicit IPC could request a parent-side change but is not ordinary assignment.

**12.3 (critical).** Current/untrusted directories in PATH can shadow trusted executables; full environment dumps may contain tokens, credentials or private paths. Use command identification with redacted results and only non-sensitive sample variables. Credit both risks and safe inspection alternative; no persistent PATH edits or environment dumps.


### 7.13 Lesson 13 — scoring explanations

**13.1.** 640 = owner 6 (4+2: rw-), group 4 (r--), other 0 (---): rw-r-----. rwxr-x--- = owner 7 (4+2+1), group 5 (4+1), other 0: 750. Credit both conversions with separate triplets; file-type character is not part of these nine bits.

**13.2 (critical).** For directories x is search/traversal; for regular files x permits execution subject to interpreter, format and policy. Deleting a name depends on parent-directory write/search permissions plus other restrictions (e.g. sticky bit, ACL/policy), not only the file's own write bit. Credit both x meanings and parent-entry rule.

**13.3 (critical).** Elevating identity or granting all users rwx indiscriminately can weaken security and conceal the actual failure. Check path, ownership, effective access and policy, use only authorized least-privilege correction or fallback. Credit both privilege and broad-mode risks plus safe diagnosis.


### 7.14 Lesson 14 — scoring explanations

**14.1.** `ps` normally reports a snapshot; `top` repeatedly samples (bounded in lab). Free RAM is unused; available RAM estimates usable memory without swapping. `df` reports filesystem capacity, `du` estimates scoped tree usage; allocations and metadata can differ. Credit all three contrasts; do not equate `ps` lifetime CPU average with interval CPU usage.

**14.2.** CPU time delta 2 s / 5 s elapsed × 100 = 40% on one logical CPU normalization. With four accessible CPUs of constant capacity, 2/(5×4)×100 = 10% of whole accessible capacity. Credit both numbers and denominators, not an unqualified tool-display claim.

**14.3.** Unavailable estimate = 10−2=8 GiB; fraction 8/10=0.8=80%. Not proof of harmful pressure: availability estimate, swap activity, workload, trends and latency matter. Credit calculation and limitation.


### 7.15 Lesson 15 — scoring explanations

**15.1.** Job ID is a shell-local reference to a job (possibly a pipeline/process group); PID identifies an OS process and can be reused. Stopped retains state/resources and can resume; terminated has exited and may await status collection. Credit all distinctions.

**15.2 (critical).** Only the newly created bounded sample in the dedicated shell, exactly one known current job, immediately captured PID; verify current job entry, PID, PPID equals shell, UID and expected command name/state, and recheck immediately before signaling. If ambiguity or expiry, no signal; allow natural completion. Credit identity, ownership, uniqueness, freshness and bound. No numeric PID signaling demonstration here.

**15.3 (critical).** Normal exit avoids unnecessary interruption; a cooperative termination request may give the process an opportunity to clean up, whereas forced termination can prevent cleanup. Neither request proves successful cleanup. If uncertain, do not signal; allow the bounded sample to finish, collect status and seek authorized help. Credit rationale and safe stop rule.


### 7.16 Lesson 16 — scoring explanations

**16.1.** Refresh downloads/updates package indexes, not normally installed packages; install requests selected packages and dependencies; upgrade updates installed packages according to manager policy; full upgrade can make broader dependency changes including removals. Credit all four distinctions and version/distro dependence; no transaction in this assessment.

**16.2 (critical).** Under a configured trust model, authenticated metadata and package hashes/signatures support origin and integrity, not correctness, lack of vulnerabilities or safety of publisher behavior. Credit authenticity/integrity distinction and residual risk.

**16.3 (critical).** Reject unexpected removal or untrusted source, do not bypass signature or authorization checks, inspect the proposal and consult authorized maintainer; no transaction. Credit rejection and safe escalation. Simulation success is not approval or proof of freshness.


### 7.17 Lesson 17 — scoring explanations

**17.1.** Shebang identifies an interpreter on supported direct execution, subject to executable permission and OS behavior; explicit Bash invocation reads the script as input (requires readable file and suitable interpreter); sourcing executes in the current shell and may alter its state or exit it. Credit all three mechanisms and do not source this script.

**17.2 (critical).** `bash -n` checks syntax without executing the script's commands under the intended trusted invocation. It does not prove runtime dependencies, arguments, resource use, safe effects or correct output; startup context such as BASH_ENV needs checking. Credit grammar versus runtime/safety distinction. No untrusted script checking in this lab.

**17.3 (critical).** For the exact Case G report script with an invalid argument, the first guard emits `usage: report.sh logs/events.log` plus LF to stderr and exits 2; stdout is empty and no normal pipeline runs. No file/network changes are permitted (aside from approved external redirection or incidental access metadata); parent state unchanged. Credit stream, status, guard and side-effect boundary.

## 8. Remediation and independent retest (unscored supplementary prompts)

Do not add these tasks to the 51-point bank. They are targeted replacement reasoning exercises for missed concepts; keep the first attempt and any later reassessment separate. For practical evidence, consult the approved lesson commands and perform full preflight. All scenarios below are paper-only; no untrusted file, live process, package transaction or system change is required.

| Lesson | New transfer prompt | Self-check after attempt |
|---|---|---|
| 01 | A terminal hosts two different shells; where is command parsing performed? | By selected shell; emulator is I/O interface. |
| 02 | A Windows `ls` returns objects; what should be checked before copying a GNU example? | Resolve actual command, platform, version and help. |
| 03 | A new output is a dangling symlink; should you proceed? | No; absent target check includes link and parent safety. |
| 04 | From ROOT/logs, resolve `../data/note.txt` with no links. | ROOT/data/note.txt; check physical root. |
| 05 | A copy prompt offers unexpected replacement. | Decline, stop, inspect intended destination. |
| 06 | ASCII file `A` LF `BC` LF: first three bytes? | 41 0A 42 hex, no final LF. |
| 07 | Literal dot versus regex dot in grep? | Fixed dot is literal; regex dot matches a character under applicable regex semantics. |
| 08 | Lines b,a,b,a: adjacent uniq versus sorted counts? | Adjacent unchanged; a=2 and b=2 after grouping. |
| 09 | Empty stdout, status 2; can you publish a zero count? | No; inspect diagnostic and input. |
| 10 | Pipeline stage statuses 2 and 0; default vs pipefail? | Default 0; pipefail 2. |
| 11 | Value `two words`: how many arguments when quoted? | One; unquoted with default splitting two. |
| 12 | A child changes an inherited test variable; parent value? | Unchanged absent explicit parent action. |
| 13 | Decode 540; does file write bit alone govern deletion? | r-xr-----; no, parent entry permissions and policy matter. |
| 14 | 1.5 CPU-s over 3 s on 2 accessible CPUs; both normalizations? | 50% single CPU, 25% whole capacity. |
| 15 | Sample job already expired; PID may be reused. | Do not signal; collect known child's status as appropriate. |
| 16 | Signed metadata with unexpected removals. | Authenticity does not authorize changes; reject plan and escalate. |
| 17 | Syntax check passes but input is unexpected. | Stop; syntax does not prove safe input or correct result. |

### 8.1 Common misconception index

- Environment confusion: revisit Lessons 01–03 when command names, terminal/OS roles or help mechanisms are misidentified.
- Path and mutation confusion: revisit Lessons 04–06 and the guided lab phase A/B; draw path role and verify bytes rather than relying on appearance.
- Count confusion: revisit Lessons 07–10; hand tally, delimiters, LF counts, stages, separate stderr and exit status. Do not interpret empty output as successful zero.
- Expansion or authorization confusion: revisit Lessons 11–13; predict exact argument boundaries, inherited values, effective access and safety checks.
- Resource and process confusion: revisit Lessons 14–15; write scope, denominator, interval and ownership; prefer paper trace over unsafe demonstration.
- Software trust confusion: revisit Lessons 16–17; separate syntax, trust, execution, expected results and authorization.

## 9. Closure and handoff

Use the original formative threshold exactly. Record your first attempt and retest results in [learning-notes.md](learning-notes.md), with missed IDs, evidence types, remediation and remaining live gaps. Retain honest distinctions between theory/paper competence and independent practical observations. Confirm project acceptance separately using [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md); the summative assessment has its own closed-notes knowledge and fresh practical gates. Do not pre-read the fresh M case answers or pre-award mastery.

**Next scheduled file:** [module-review-and-mastery-check.md](module-review-and-mastery-check.md).
