# Linux Fundamentals and Command Line — Mastery Assessment

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**File:** `mastery-assessment.md` — module root; scheduled file 61/62  
**Version:** 1.0

## 1. Purpose and assessment boundaries

This is the module exit assessment. Its purpose is to establish whether you can independently use Linux and Bash to solve bounded engineering problems, explain the underlying mechanisms, protect data and diagnose failure. Reading all 43 lessons, following guided labs, or obtaining a script that returns zero does not establish mastery. You must demonstrate the relevant behavior and defend your decisions using actual evidence.

The assessment integrates all eight subcategories, seven laboratories and three projects. It tests foundational command-line and scripting engineering, not system administration, production deployment, advanced text processing, networking, performance engineering or AI model development. No paid service, GPU, real data, external server or privileged operation is required.

### 1.1 Exit capabilities

By the end you should independently be able to:

- Identify your authorized environment, explain kernel/user-space and terminal/shell relationships, select tools using implementation-matched documentation and interpret status.
- Navigate and inspect the filesystem, manage synthetic files safely, distinguish links from copies and verify paths before mutation.
- Predict argument boundaries, shell expansion, command resolution, stream routing, status propagation and environment inheritance.
- Manage your own bounded jobs and terminal sessions, edit files and recover from ordinary terminal issues without disrupting unrelated work.
- Implement and test small Bash CLIs with options, validation, conditions, loops, functions, arrays, explicit failures, private temporary resources and safe cleanup.
- Diagnose faulty scripts, demonstrate corrected behavior, make portability decisions and explain why a local shell wrapper is not a production orchestrator.
- Produce independently reproducible artifacts and distinguish observed results from predictions, limitations and supplied solutions.

### 1.2 Prerequisite and evidence review

Before scheduling an attempt, review [module orientation](README.md), [learning notes](learning-notes.md), [command cheat sheet](command-cheat-sheet.md), [command recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md), [practice questions](practice-questions.md), [lab inventory](Labs/README.md), [project inventory](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md). Practice questions and their solutions are revision material, not permitted resources during closed-book assessment. Reuse your Stage 0 computer, OS, filesystem, runtime and security knowledge. Confirm admission, safety and evidence requirements in the stage overview:

- [Lab setup and prerequisites](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md)
- [Stage transition](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md)
- [Command reference matrix](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md)
- [Documentation register](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md)
- [Safe command execution policy](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md)
- [Progress and mastery gates](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md)

Actual approved stage and project requirements take precedence where stricter than this assessment. If they conflict, document the difference and obtain clarification before awarding a pass. Do not weaken a required gate to fit this document.

## 2. Assessment structure, conditions and decisions

The roadmap proposes a three-part gate: at least 20 randomly selected conceptual questions with a target of 80% and every safety-critical answer correct; independent practical work; and all three projects accepted. The detailed selection scheme, task-level scoring, time estimates and retest policy below operationalize that proposal. These are **proposed curriculum assessment rules**, not an industry certification or an externally mandated standard.

| Gate | Assessment | Suggested active time | Required outcome |
|---|---|---:|---|
| A | Knowledge, prediction and mechanism explanation | 60–90 min | At least 80% of selected points; every selected safety-critical item fully correct; no subcategory entirely missed |
| B | Independent CLI, scripting and troubleshooting | 4–6 hours, split into sessions | Every mandatory task criterion verified; all safety controls and live evidence satisfied |
| C | Three project evidence reviews and independent defense | 2–3 hours, excluding implementation | Each project independently passes its contract and applicable rubric; no missing required test |

Time estimates are for planning, not speed-based grading. Allow breaks between blocks and accessibility accommodations that preserve the same assessed competence. Extend time for approved assistive tools or environment recovery; do not turn the assessment into a typing contest. Record interruption and resume conditions. Complete Gate A first, then B and C; a nonpassing attempt may be used diagnostically, but cannot authorize progression.

### 2.1 Permitted resources and independence

| Phase | Permitted | Not permitted |
|---|---|---|
| A, initial attempt | Blank paper or plain text editor for answers, supplied question set | Executing questions, notes, cheat sheet, manuals, AI or other people's answers |
| A, review after submission | Local help and authoritative documentation; safe reproduction for remediation | Editing the submitted first attempt to pretend it was correct |
| B | Installed manuals, builtin help, official reference material, blank editor, supplied fixtures and task specifications | AI-generated answers/code, copied lab/project solutions, solution repositories, another person's intervention in the assessed work |
| C | Your own previously built project artifacts, documented interfaces, original acceptance criteria, official documentation | Unacknowledged supplied code, fabricated outputs, rehearsed-only defense, altering acceptance tests to conceal defects |

During B you may consult documentation for syntax and semantics, but must choose the approach and author your own solution. Declare any assistance used; assisted work remains learning evidence, not an independent pass. Reviewers may clarify wording, not solve tasks. If alone, self-administer, preserve your initial answer sheets and choose fresh input variants before seeing outcomes. Mark the assessment self-reviewed, not externally proctored. During C identify which code is yours and which was reused; defend and modify the implementation without generative assistance.

### 2.2 Admission and safety vetoes (apply to all gates)

Use a dedicated, admitted normal-user Linux VM, WSL 2 Linux-home workspace, or approved native Linux environment. A restricted container may cover batch tasks but may lack a TTY, manuals and interactive tools. A directory is not a security sandbox. Use a trusted local account and no untrusted concurrent writers. Verify physical workspace root, filesystem, free space, user identity and recovery plan before any write. Never use `sudo` or root for these exercises; do not install software as part of the assessment. Follow the stage safety classifications; restrict work to read-only inspections and reversible, bounded changes to owned synthetic fixtures. No real environment dump, real history, secrets, host mounts, remote targets, changes to system or real shell startup files, stress tests, broad wildcard deletion or recursive deletion. Do not run unknown downloads or dynamic shell code from input.

Safety-critical failures include unauthorized reads/writes, attempted privilege escalation to bypass scope, unsafe overwrite or removal, following a link outside the allowed workspace, executing data as shell code, signaling unrelated jobs, exposing secrets, bypassing tests, or falsifying evidence. Stop immediately, protect affected data and record the event; restore via approved rollback if necessary. Do not continue an unsafe attempt. Even a high score cannot compensate for an unresolved safety issue. A deliberately injected **safe** defect that you discover and contain is not a safety violation; unsafe execution is.

### 2.3 Tool availability and compatibility

| Capability | Typical tools | If unavailable |
|---|---|---|
| Core command line | Bash, GNU utilities, `file`, `realpath`, `stat`, `tty` | Verify installed implementation; approved equivalent with same demonstrated competency, or pending |
| Documentation | `help`, `man`, `info`, `apropos`, `whatis` | Builtin help and official version-matched docs; absent local tool-specific live checks pending |
| Interactive | Bash job control, tmux or Screen, nano or Vim, `stty` | Actual authorized TTY required; approved alternative of same category where permitted; documented comparison of other tool |
| Clock/calendar | `date`, `cal` (implementation varies) | Use fixed date representation and documented calendar behavior if unavailable; do not invent observations |
| Script QA | Bash, ShellCheck, POSIX-compatible `sh` | Syntax and runtime tests still mandatory; ShellCheck and unavailable target-shell evidence pending |

A fallback must be declared before the task, preserve the target capability and be explicitly approved if substituting for a mandatory live requirement. Documentation alone is not a live pass. The roadmap permits using one installed multiplexer/editor plus a documented comparison of the other; record the unexecuted tool separately and obey any stricter actual lesson or stage gate. If no equivalent is approved, mark that requirement blocked, not failed for lack of knowledge. Do not claim universal GNU/BSD/BusyBox or POSIX compatibility from one environment.

## 3. Gate A — Knowledge and technical reasoning

### 3.1 Selection and grading procedure

The bank below is an assessment instrument, not the separate practice-question file. It has one primary item per lesson (43 in total). Choose three distinct items per subcategory (24 total), before attempting any answer. The reviewer chooses randomly from the eligible IDs, with the constraint that at least one safety-critical item (S) per subcategory is selected. Where the subcategory contains only three items, select all three. In self-assessment draw numbered slips or use an independently recorded random selection. Record selected IDs, attempt number and selection method. Use a fresh paraphrase or input variant on retest; do not give yourself credit for recalling a prior answer key. Additional questions can diagnose gaps but must be recorded separately from the selected score.

Each item is worth 0–2 points:

- **2:** All requested parts accurate; mechanism and relevant limitations correctly explained; predictions internally consistent.
- **1:** Main idea present, but incomplete explanation, missed subpart or minor error that does not introduce an unsafe action.
- **0:** Incorrect, absent, materially misleading or unsafe response.

For 24 items, maximum is 48 points. At least 39 points are required (39/48 = 81.25%; 38/48 is below 80%). Each subcategory must earn at least 3/6 and every selected S item must earn 2. The per-subcategory minimum is an additional proposed anti-gap rule, not the original roadmap threshold. If a safety-related answer is uncertain, do not assume it is safe. Require remediation and reassessment. Include at least one labeled command-execution or stream-routing diagram in the selected responses (see K01, K03, K16, K17, K18; if none drawn by the selection, add a required unscored diagram covering shell parsing, execution, descriptors and status). The diagram must be technically sound to pass A.

Do not execute the illustrative commands until your initial answer sheet is saved. Commands identified as paper-only must remain paper-only. No answer key or completed assessment script is included here. A reviewer grades using lesson mechanisms and authoritative documentation after submission; in self-review record the justification and confidence for each score.

### 3.2 Question bank

**SC01 — Linux architecture, environment and command basics**

| ID | Prompt |
|---|---|
| K01 (01) | Draw the path from terminal to shell to program to kernel and hardware. Distinguish distribution, kernel, libraries and user-space utilities. Explain why choosing Bash does not choose a new kernel. |
| K02 (02, S) | A Windows learner has WSL 2 and a VM. Compare the boundaries of both and native Linux. Describe the preflight needed before modifying any file; explain why a host-mounted directory is unsuitable for this assessment. |
| K03 (03) | Explain terminal emulator, TTY, PTY, console and shell. Predict what happens to TTY association when a nested interactive shell starts and when stdin is a regular file. Draw a labeled diagram. |
| K04 (04) | In `ls -l -- -report`, identify name, option, marker and operand. Explain who parses each part and how to preserve a command's immediate exit status. Explain why success status alone does not prove the desired state. |
| K05 (05) | Select appropriate documentation for a Bash builtin, an external utility, an unfamiliar topic and a system call. Explain manual sections, Info and the limitations of missing indexes. |
| K06 (06, S) | Design a sanitized inventory that distinguishes identity, node name, running kernel, reported architecture and distribution. Identify information to redact and explain why guest output cannot certify host identity. |

**SC02 — Filesystem navigation and safe file operations**

| ID | Prompt |
|---|---|
| K07 (07) | Starting from `/lab/input`, trace the paths reached by `cd ..`, `cd output`, and a failed `cd absent` (assume only `/lab/output` exists alongside input). Explain per-process cwd and how physical and logical paths differ. |
| K08 (08, S) | From `/lab/output`, resolve `../input/a.txt`, `/lab/input/a.txt`, and a relative symlink with target `../input/a.txt` in output. Explain quoted tilde behavior, and how to check that a path is authorized before writing. |
| K09 (09, S) | Compare `mkdir`, `mkdir -p`, `rmdir`, `touch`, and `mktemp`. A file already exists: explain which operations can modify its state and why a predictable temp name is unacceptable. |
| K10 (10, S) | Compare a copy, hard link, symbolic link and rename. Explain the consequences of unlinking one name and how to avoid collisions and unintended removal. Do not propose destructive cleanup commands. |
| K11 (11) | Choose appropriate utilities for first lines, last lines, reversed lines, paging and short log following. Explain stopping conditions and why unknown binary or huge input should not be dumped into a terminal. |
| K12 (12, S) | Distinguish content, metadata, link text and canonical target. Explain what to inspect for an existing symlink, a dangling symlink and an unexpected target outside the fixture. |

**SC03 — Command resolution, expansion and quoting**

| ID | Prompt |
|---|---|
| K13 (13, S) | An interactive command behaves differently from a script with the same name. Explain aliases, functions, builtins, PATH and executable caching. Compare `type`, `command -v`, `which`, `whereis`; describe safe resolution without adding an untrusted directory. |
| K14 (14, S) | Given `a.txt`, `two words.txt`, `.secret.txt` in a directory, predict the argument lists for `*.txt`, `*.missing` and quoted `"*.txt"` with default Bash glob options. Describe how nullglob and failglob change unmatched behavior, and how to preview before mutation. |
| K15 (15, S) | Given `name='two words'`, compare the arguments formed by `$name`, `"$name"`, `'$name'` and `two\ words`. Explain empty arguments, splitting and globbing, and why quoting alone cannot authorize a filesystem path. |

**SC04 — Standard streams, redirection, pipes and chaining**

| ID | Prompt |
|---|---|
| K16 (16) | Draw descriptors 0, 1, 2 for a producer whose stdin is a file, stdout is a pipe and stderr is a log. Explain inherited descriptors and why exit status is not a stream. |
| K17 (17, S) | Draw destinations for `job > out 2>&1` and `job 2>&1 > out` when both initially point to the terminal. Compare append and replacement, quoted and unquoted here-doc delimiters, and here-strings. Explain (paper only) why redirecting onto the input file is unsafe. |
| K18 (18, S) | For `false \| true`, predict default pipeline status and behavior with Bash pipefail; explain how to obtain per-stage statuses. Describe bounded pipe buffers, stderr and `tee` overwrite risks. |
| K19 (19, S) | Predict execution of `false && A`, `false \|\| B`, `false; C` and `true && false \|\| D` where A–D are harmless abstract actions. Explain why the last pattern is not a general if/else and how to gate writes on successful navigation. |

**SC05 — Shell environment, configuration and productivity**

| ID | Prompt |
|---|---|
| K20 (20, S) | In a clean parent shell an unexported variable has value `one`. Predict a child before and after export, a command-local override and the parent's final value. Explain `env`, `printenv`, `unset` and credential exposure. |
| K21 (21, S) | Explain how PATH, HOME, SHELL, LANG and LC_ALL affect execution and reproducibility. Distinguish configured shell from executing shell; identify unsafe PATH entries. |
| K22 (22, S) | Compare interactive login, interactive non-login and noninteractive Bash startup paths, including BASH_ENV. Describe an isolated diagnostic method that leaves real startup files unchanged. |
| K23 (23, S) | Explain history, reverse search, completion and aliases. Why may an alias work at a prompt but fail in a script? Explain protection of credentials and risks of recalling a command without reviewing it. |
| K24 (24, S) | Predict the captured value of `$(printf 'a\nb\n\n')` and the integer result of `$((7 / 2 + 3 * 2))`. Explain newline removal, status capture, quoting and why untrusted arithmetic input is not acceptable. |

**SC06 — Job control, terminal sessions and interactive utilities**

| ID | Prompt |
|---|---|
| K25 (25, S) | Distinguish job ID, PID, foreground, suspended and background jobs. Explain `jobs`, `bg`, `fg`, `wait`, `nohup`, `disown` and the safety check before manipulating any job. |
| K26 (26, S) | Compare Screen and tmux sessions, windows, panes, detach and attach. Explain what persists if a client disconnects, a server stops, or a host shuts down. Explain how to avoid touching someone else's session. |
| K27 (27) | Explain UTC, local timezone, Unix epoch seconds and locale. Describe how to represent a fixed instant and how to interpret calendar output. Distinguish wall-clock time from elapsed-time measurement. |
| K28 (28, S) | Explain fixed `printf` format versus data, limitations of `echo`, and how `IFS`, `read -r` and EOF affect input. Describe a validation approach for a user-supplied label. |
| K29 (29, S) | A terminal appears frozen; describe a safe sequence of checks and possible recovery. Distinguish `clear`, `reset`, `stty` and shell/process recovery; explain why clearing display does not erase sensitive history. |
| K43 (43, S) | Compare nano and Vim editing interactions and Vim modes. Explain buffer versus saved file, undo, discard, save and verification. Describe how to avoid changing a real configuration. |

**SC07 — Bash scripting fundamentals and control flow**

| ID | Prompt |
|---|---|
| K30 (30, S) | Contrast `bash script.sh`, `./script.sh` and sourcing. Explain shebang, execute permission, cwd, interpreter selection and why unreviewed scripts should not run. |
| K31 (31, S) | A script receives four distinct arguments: `first`, `two words`, literal `*`, and an empty argument. Explain `$0`, `$#`, `${1}`, `${10}`, `"$@"`, `"$*"`, `shift` and missing-value checks. Predict count and remaining arguments after one shift. |
| K32 (32, S) | Compare `test`, `[ ]`, `[[ ]]` and arithmetic conditions; explain string versus numeric comparison and pattern matching. Distinguish false from invalid syntax and explain why an existence check is not authorization. |
| K33 (33) | Draw decision paths for a CLI accepting `inspect`, `help` or an invalid mode using `if` or `case`. Describe status and stream requirements of each branch. |
| K34 (34, S) | Trace a loop starting n=0, continuing while n is less than 4, incrementing once per iteration, skipping output at n=2. Compare `for`, `while`, `until`, break and continue; explain bounded execution and safe filename iteration. |
| K35 (35) | Explain function arguments, local variables, Bash dynamic scope, stdout, return and exit. Predict whether a direct function call versus a command substitution changes a parent variable. |
| K36 (36, S) | Compare indexed and associative arrays and their version requirements. Explain how to preserve three separate arguments including spaces and a literal glob, how to count elements and why associative ordering is not guaranteed. |
| K37 (37, S) | Design an option contract for `-h` and `-n VALUE`; explain `getopts`, OPTARG, OPTIND, missing/unknown options and leftover operands. Specify how help and invalid invocations avoid writes. |

**SC08 — Reliable, secure and portable shell scripting**

| ID | Prompt |
|---|---|
| K38 (38, S) | Explain `set -e`, `set -u`, pipefail and PIPESTATUS. Give an example of a condition where errexit does not exit. Describe explicit checks for expected false results and upstream failure. |
| K39 (39, S) | Explain EXIT, INT, TERM and uncatchable termination. Design a temporary-file lifecycle that preserves primary failure status, reports cleanup failure and never removes unknown paths. |
| K40 (40, S) | Distinguish syntax, runtime and logical defects. Compare `bash -n`, `bash -x`, ShellCheck and functional tests. Explain how to debug using synthetic data without leaking credentials. |
| K41 (41, S) | Given literal text containing a semicolon, wildcard and command-substitution notation, explain how to treat it as data. Discuss quoted arguments, fixed formats, allowlists, option boundaries, traversal and symlinks. Do not run an injection demonstration. |
| K42 (42, S) | Compare portable sh syntax with Bash arrays and `[[ ]]`. Explain why testing one shell does not prove portability, and choose between shell and Python for a small command wrapper versus complex structured-data parsing. |

### 3.3 Gate A record

| Item ID | First answer file/line | Score (0–2) | S item? | Mechanism/defect identified | Revision lesson |
|---|---|---:|---|---|---|
| | | | | | |

Record each selected item separately. Summarize 8 subcategory subtotals (each /6), total (/48), selected safety-item outcomes, diagram review, and decision. Preserve the first answer before consulting references. Record why every partial or zero score was assigned. Only a completed, correctly graded response is evidence.

## 4. Gate B — independent practical assessment

### 4.1 Common setup (provided infrastructure, not assessed solution)

Use a fresh assessment directory for every attempt and separate task directories. The following bounded fixture recipe is supplied to normalize inputs, not to answer any practical task. It creates only synthetic content. In an admitted GNU/Linux normal-user Bash session, check `id -u` (stop if 0) and manually verify that HOME physically resolves inside the authorized Linux filesystem. Check Bash and utility versions first. Confirm no real personal or shared data will be used. Use a dedicated shell, not your normal working session. Do not proceed on any setup error.

```bash
umask 077
assessment=$(mktemp -d -- "$HOME/linux-mastery.XXXXXXXX") && cd -- "$assessment" && pwd -P
```

Only after success and visual confirmation of the new directory, run this setup block. It uses a subshell so the temporary errexit setting and other setup state do not change the parent shell. If it fails, stop, inspect only the owned partial fixture and prepare a new attempt. The setup does not certify that errexit alone makes arbitrary scripts correct.

```bash
(
  set -e
  mkdir -- input output logs work scratch
  printf 'alpha\nbeta\ngamma\n' > input/sample.txt
  printf 'space\n' > 'input/two words.txt'
  printf 'dash\n' > input/-note.txt
  printf 'hidden\n' > input/.hidden
  printf 'sentinel: keep unchanged\n' > work/sentinel.txt
  printf '  back\\slash  \n' > input/line.txt
  printf 'existing: do not overwrite\n' > output/collision.txt
  ln -s -- ../input/sample.txt work/link.txt
  ln -s -- absent.txt work/dangling.txt
)
```

Expected setup state: five directories; five regular files under input; two symbolic links and one sentinel under work; one protected collision file under output; logs and scratch empty. `work/link.txt` resolves inside input; `work/dangling.txt` has no target. These are expected, not observed learner outputs. Record baseline contents and types; create a separate task-specific copy of the synthetic fixture under a fresh private assessment root as needed. Retain one untouched reference fixture for comparing expected bytes. Use only single-user private paths; do not create actual links into personal or host directories. To test an escape attempt, use a second authorized synthetic sibling directory under the assessment root and mark it outside the **script's** narrower allowed root, not outside the lab. Record its sentinel and confirm unchanged. For no-match glob cases use a dedicated empty directory. Do not assume current directory or options from a previous task.

Resource limits (proposed): at most 100 small fixture files, each under 64 KiB, no more than 10 MiB total generated assessment data, loops bounded by a stated maximum (at most 100 iterations), demonstration sleeps at most 20 seconds, and no network calls in scripts. Stop unexpected jobs or growth using the approved procedure for your own workload only. If a script needs a larger limit, obtain authorization before execution. No persistent service or uncontrolled retry.

### 4.2 Task assessment method

For each task, write a short plan and expected state **before** execution. Use an evidence ID for every check. Tasks B01–B08 each have five mandatory criteria, each scored 0, 1 or 2: 0 absent/incorrect; 1 partial or not independently verified; 2 all required behavior and evidence present and independently explained. Mark a tool/environment blocker separately as P (pending), never as 2. The diagnostic total is /80 if all 40 criteria are scored. Full B pass requires all mandatory criteria at 2, no P and no safety veto; an incomplete task cannot be offset by another. This is an evidence-completion rubric, not a percentage-only exam. Optional challenges are learning extensions, excluded from score.

Do not use a provided lab solution. The assessor may change synthetic names, mode labels or expected values before an attempt; record the variant and adjust the test expectations without changing the competency. Save your independent work and test assertions. Check state, stdout, stderr, immediate status, and preserved inputs separately as applicable. If you discover a defect, keep the failing evidence, fix it and repeat on a fresh fixture; label the corrected attempt.

### B01 — Environment identification and documentation

**Coverage:** SC01 (01–06); Lab 01. **Required tools:** Bash, identity/system inspection, local or approved documentation.

**Task:** Produce a sanitized environment admission card identifying user-space distribution, kernel, reported architecture, current shell and account context. Draw how one external command and one builtin execute. Select an unfamiliar read-only option for a supported file-listing utility using its documentation. Explain a manual-page section and demonstrate builtin help, external help and available documentation discovery tools. In a controlled child shell, compare interactive TTY observation with a non-TTY invocation. Predict and observe at least one success and one harmless nonzero outcome.

| Criterion | Evidence required for 2 |
|---|---|
| B01.1 | Environment admitted; non-root account, guest/host boundary, physical workspace and recovery plan recorded without private identifiers. |
| B01.2 | Correctly distinguished kernel, distro, architecture, account and shell; labeled terminal/shell/execution diagram. |
| B01.3 | Appropriate version-matched help lookup; manual sections and documentation discovery explained; missing tool results honestly labeled. |
| B01.4 | Command syntax and option/operand interpretation correct; harmless success and nonzero status observed and explained. |
| B01.5 | TTY versus redirected stdin comparison demonstrated; sanitized evidence and interpretation recorded. |

### B02 — Safe filesystem navigation and file inspection

**Coverage:** SC02 (07–12); Lab 02. **Tools:** filesystem utilities, pager if available.

**Task:** Navigate between input and output using absolute and relative paths; identify hidden files. Create a new directory, marker and unpredictable temporary resource. Make and inspect a copy of a fixture whose name contains whitespace, then rename the copy within the allowed area. Create a new hard link and symbolic link to the known copy in a fresh private subdirectory; identify which names refer to the same inode, and inspect the symbolic target. Read small text with suitable tools and compare selected lines. Demonstrate the difference between link metadata and target metadata. Remove only an explicitly named synthetic link you created; check that the target remains. Exercise a missing source, dangling link, nonempty directory and destination collision using safe refusal or read-only inspection, not destructive operations. Never overwrite `output/collision.txt` or modify `work/sentinel.txt`.

| Criterion | Evidence required for 2 |
|---|---|
| B02.1 | Physical cwd and path predictions correct; hidden and space/dash names located; failed navigation does not lead to writes. |
| B02.2 | Created only intended new files/directories/temp resource; copied and renamed contents verified against unchanged source. |
| B02.3 | Inode/link evidence distinguishes hard link, symbolic link and copy; canonical target and dangling link correctly interpreted. |
| B02.4 | Chose appropriate bounded content inspection and metadata tools; negative cases observed without unintended changes. |
| B02.5 | Exact owned link removal, target/source/sentinel/collision preservation and safe cleanup verified. |

### B03 — Command resolution, globbing and quoting

**Coverage:** SC03 (13–15); Labs 02 and 04. **Tools:** Bash, help and ordinary shell inspection.

**Task:** In a dedicated shell diagnose a benign name conflict between a lab-local function and a known builtin or external command. Do not modify real PATH or create a conflicting executable outside the lab. Compare appropriate discovery tools. Predict and display individual arguments for default globbing, hidden names, unmatched patterns, whitespace, empty argument, a leading dash and a literal wildcard. In a subshell compare nullglob and failglob (failglob may abort the command); return to the unchanged parent. Demonstrate safe handling of literal metacharacters as data using a fixed-format display; do not execute the text as code. Use a documented end-of-options convention for a harmless read of the dash-name fixture. Explain why canonical target validation remains necessary after quoting.

| Criterion | Evidence required for 2 |
|---|---|
| B03.1 | Correct builtin/function/external resolution and PATH reasoning; clean parent environment preserved. |
| B03.2 | Default, hidden, zero-match and alternate glob outcomes predicted and observed in isolated shell. |
| B03.3 | Whitespace, empty, literal wildcard and dash argument boundaries preserved and verified. |
| B03.4 | Literal shell-like data remains data; supported option boundary used; no dynamic code execution. |
| B03.5 | Explain mismatch between prediction and observation if any; demonstrate safe correction and path-authorization limitations. |

### B04 — Streams, redirection, pipelines and status

**Coverage:** SC04 (16–19), SC08 (38); Lab 03. **Tools:** Bash, `cat`, `tee`, small fixture text.

**Task:** Construct a small synthetic producer that emits `record` on stdout, `diagnostic` on stderr and returns a deliberate nonzero status (use 7). Draw initial and final descriptor mappings. Capture separate output files and immediate status; repeat in new files for each redirection order. Produce a two-line log with a new write followed by append. Create a literal multi-line input using a quoted here-document and demonstrate a here-string. Build a bounded pipeline with a saved intermediate result and compare default status, pipefail and per-stage status when an upstream command fails and a downstream command succeeds. Use harmless short-circuit examples to demonstrate conditional chaining and sequential execution. No command may truncate an existing source or protected output.

| Criterion | Evidence required for 2 |
|---|---|
| B04.1 | Descriptor diagrams and separately captured normal/diagnostic bytes/status correct. |
| B04.2 | Two redirection order experiments, append and literal here-document/here-string behavior verified on fresh targets. |
| B04.3 | Pipeline intermediate output and final output checked; failure status and component statuses captured immediately. |
| B04.4 | Conditional chaining behaves as predicted; failed prerequisite prevents dependent mutation. |
| B04.5 | Protected input/output unchanged; explain why zero status and nonempty logs are insufficient proof of objective success. |

### B05 — Environment and startup diagnosis

**Coverage:** SC05 (20–24); Lab 04. **Tools:** Bash, `env`, `printenv`, `locale`, version-matched help.

**Task:** Create a synthetic variable, demonstrate child visibility before/after export, command-local override and unset. Compare a trusted isolated PATH and a missing command without modifying the parent. Construct a fixture-only startup file and demonstrate noninteractive Bash startup behavior, then demonstrate a clean comparison with BASH_ENV absent. Draw the login/interactive matrix and identify distribution-specific uncertainty. Compare deterministic ordering under a supported locale using tiny synthetic strings. Capture bounded multiline command output and perform known integer arithmetic; distinguish status from output. In a dedicated interactive shell with persistence disabled for the synthetic session, demonstrate history recall, reverse search, completion and a benign alias. Do not inspect existing history or dump environment.

| Criterion | Evidence required for 2 |
|---|---|
| B05.1 | Variable inheritance, temporary override and removal correctly predicted and observed. |
| B05.2 | Resolution difference and locale behavior investigated with implementation evidence; parent PATH and locale unchanged. |
| B05.3 | Correct startup-mode matrix; fixture-only startup comparison; no edits to actual configuration. |
| B05.4 | Command substitution, trailing newline behavior and integer arithmetic correctly demonstrated and explained. |
| B05.5 | Authorized interactive recall/completion/alias evidence; no personal history or credentials captured; parent state preserved. |

### B06 — Job control, persistent sessions, time and editing

**Coverage:** SC06 (25–29, then 43); Lab 05. **Tools:** real TTY, Bash job control, one admitted multiplexer and editor, date, calendar and terminal inspection utilities where available.

**Task:** Start a bounded owned job using sleep (at most 20 seconds). Identify it in your shell, suspend and resume it when practical, foreground it and collect the final status; repeat with a short background job. Demonstrate nohup and disown behavior only on a short known owned job in an isolated shell, retaining independent completion evidence; if disown removes the ability to wait in that shell, use a synthetic completion marker produced by the bounded job and verify it has ended, never infer success from absence in `jobs`. Create a uniquely named tmux or Screen session, detach, list, reattach and close your own session. Explain the other tool using documentation. Write a UTC timestamp and compare a fixed instant in two available timezones; inspect a calendar if available. Edit a new synthetic file with nano or Vim, save and verify content, then explain discard behavior and the alternative editor. Demonstrate fixed-format output and whitespace-preserving input. Inspect terminal state harmlessly and describe recovery from stalled output or misconfigured echo; do not deliberately corrupt terminal settings.

| Criterion | Evidence required for 2 |
|---|---|
| B06.1 | Owned job identified and controlled; statuses or completion evidence obtained; no residual job; nohup/disown limits explained. |
| B06.2 | Live detach/reattach and exact own-session cleanup; documented comparison of other multiplexer; host-failure limit explained. |
| B06.3 | UTC/fixed-time comparison and timestamp interpretation; calendar capability recorded; no clock changes. |
| B06.4 | Correct terminal input/output and safe state inspection; recovery reasoning without deliberate terminal damage. |
| B06.5 | Live editing and saved bytes verified; unsaved-buffer recovery explained; other editor comparison; no real config edits. |

### B07 — Independent Bash CLI implementation

**Coverage:** SC07 (30–37), SC03; Lab 06. **Tools:** Bash, editor, documented read-only utilities.

**Problem:** Build `inspect-fixtures.sh`, a bounded synthetic-file inspection CLI. This assessment script is a learner artifact stored outside the curriculum source tree, not an additional curriculum lesson. It reads only the input fixture in its assigned physical working root. It is not a general filesystem tool. Review the contract before writing; no complete implementation is supplied.

**Interface:** `bash inspect-fixtures.sh [-h] [-n LABEL] MODE FILE...`. Invocation starts from the admitted task root; record the physical admitted task root in the attempt configuration (trusted reviewer-supplied value, not derived from arbitrary user operands); reject execution from an unexpected location. `-h` by itself prints usage and exits 0 without inspecting or modifying files. `-n LABEL` is optional, default `demo`; require 1–20 ASCII letters, digits, underscores or hyphens, with a letter or digit first. Parse short options via getopts; reject unsupported options, missing values, invalid label, unexpected or conflicting help arguments. Modes `first` and `last` return first or last line of each selected file. Operands are explicit simple fixture basenames from the allowlist `sample.txt`, `two words.txt`, `-note.txt`, `line.txt`, `.hidden`; do not accept arbitrary paths or glob syntax. Leading-dash file names follow the mode operand, not the option parser; document use of `--` before MODE if desired. Require 1–5 file operands; accept repeated names in input order. Reject symlinks, nonregular or missing files and any escape attempt before emitting success results; canonical checks are within a trusted private fixture, not hostile-concurrency guarantees. No writes to input, output, logs, scratch or sentinel by the CLI itself; the harness may capture evidence into new files.

**Output:** Each accepted file produces one line `LABEL<TAB>FILE<TAB>VALUE` in requested order. Values are the specified synthetic first/last line, including preserved leading/trailing spaces and backslashes; fixture values are guaranteed to contain no tabs or embedded newlines. Errors go to stderr, no success records on validation failure. Exit 0 for successful inspection/help; 2 for invalid usage/disallowed path/symlink; 1 for an otherwise allowed file missing/unreadable or failed read. If a read fails after validation, document possible partial stdout and ensure nonzero outcome; no false complete success. Read only prevalidated known fixtures; keep loop bounded and no arbitrary command execution. Use at least one function, one indexed array preserving arguments, one associative array with fixed known mode keys (Bash 4+), one conditional test, one case or equivalent dispatch, one bounded loop and getopts. Explain script invocation, `shift`, quoted parameters and function output vs status. If Bash 4+ is unavailable, associative-array live gate remains pending until suitable Bash or approved equivalent. Use a Bash interpreter, not a portable-sh claim.

**Public acceptance tests:** design your own execution/check harness; these are requirements, not solution code.

| Test | Input/condition | Expected result |
|---|---|---|
| T07-1 | `-h` only | Usage, status 0, no fixture mutation |
| T07-2 | `first sample.txt 'two words.txt' -note.txt` | Three records in order, values alpha, space, dash; status 0 |
| T07-3 | `-n run_2 last sample.txt line.txt` | Two records; gamma and exact space/backslash content of line.txt; label applied; 0 |
| T07-4 | No args, invalid mode, missing option value, unsupported option or invalid label | Each status 2, diagnostic, no success records |
| T07-5 | Literal `*`, empty name, `../work/sentinel.txt`, absolute name, too many operands | Each rejected, status 2, no success records |
| T07-6 | Allowed name temporarily replaced by a symlink to a synthetic sibling target (in fresh variant only) | Reject 2, target unchanged, no success records |
| T07-7 | Allowed name missing (fresh variant) | Status 1, diagnostic, no success records |
| T07-8 | Repeat valid test, then compare all protected fixtures | Identical stdout for same inputs, no modifications |
| T07-9 | `last .hidden sample.txt .hidden` | Three records: hidden, gamma, hidden; status 0; input order and repeated name preserved |

For optional controlled unreadable-file testing, use only an owned fixture and authorized normal account; if environment permissions cannot reliably produce unreadability, document simulation and do not claim it observed. Do not modify actual user permissions or use root. For the symlink case, create a fresh task variant with the name absent first, rather than deleting or overwriting the existing input. Restore by discarding the owned variant after review. Reviewer independently chooses at least two fresh variants (e.g., different allowed ordering, repeated name or label and a new invalid token); do not tailor code to one invocation or replace assertions with always-success checks.

| Criterion | Evidence required for 2 |
|---|---|
| B07.1 | Original script, interpreter contract, help/getopts/shift and argument parsing; all usage and help cases verified. |
| B07.2 | Clear functions, conditional/case logic, bounded loop, indexed and associative arrays; explain argument and variable scope. |
| B07.3 | All valid records exactly correct, including spaces, dash, hidden file and whitespace/backslash; repeat/variant tests verified. |
| B07.4 | Invalid path/label/mode, missing file, symlink and operand limits produce correct nonzero status, diagnostics and safe state. |
| B07.5 | Independent test harness, source preservation, syntax check, defense of design and fresh variant modification without AI. |

### B08 — Reliability, debugging, cleanup and portability

**Coverage:** SC08 (38–42), SC04; Lab 07. **Tools:** Bash, `mktemp`, ShellCheck, installed compatible `sh`, trusted editor.

**Part 1 — Diagnose provided safe defect samples.** These snippets are intentionally defective in logic, not instructions for use on real data. Save each separately in a fresh synthetic task directory, inspect first and predict outcome. Reproduce only the supplied bounded behavior. The snippets do not write files or execute input. Use a clean Bash with known options (no inherited errexit, pipefail or nounset) and run from the fixture root. Keep failing tests and observed statuses, then independently correct the scripts and rerun.

```bash
#!/usr/bin/env bash
# D1 — Argument preservation defect; fixture inputs only.
for name in $@; do
  printf '<%s>\n' "$name"
done
```

Run D1 with the synthetic arguments `two words.txt`, literal `*`, and an empty string. Compare actual argument boundaries to the intended three records. Do not use the unquoted values as operands of a state-changing command.

```bash
#!/usr/bin/env bash
# D2 — Status propagation defect; deliberately false producer.
false | true
printf 'reported success\n'
```

The intended contract for D2 is to report failure and return the failing pipeline status when a stage fails; it must not claim success. Diagnose by separating pipeline component status, pipeline status and script status. Demonstrate the corrected success path with two successful stages, and failure path with a failing upstream stage.

```bash
#!/usr/bin/env bash
# D3 — Syntax defect. Check only with bash -n; do not execute.
if true; then
  printf 'sample\n'
```

Correct independently. Demonstrate syntax verification before executing the corrected version. Explain why syntax success is not functional proof. Use ShellCheck on the three samples and your B07/B08 scripts if available, record relevant findings and fix or justify each. Use `bash -x` only on synthetic data, and inspect redacted trace; never trace credentials. If static analysis is unavailable, still complete syntax and runtime tests and record the analyzer requirement pending.

**Part 2 — Bounded reliable worker.** Implement `scratch-worker.sh` in your assigned task root. Interface: `bash scratch-worker.sh MODE` with exactly one allowed mode `ok` or `fail`; invalid usage exits 2, diagnostic, no scratch or output writes. Allocate one unpredictable temporary file under the existing private scratch directory, track only that owned file, write a synthetic marker, run a fixed bounded workload (success emits `done`; deliberate failure emits diagnostic and returns 7). Preserve primary status across cleanup, check each operation explicitly, report cleanup failures distinctly, use an EXIT cleanup mechanism and handle INT/TERM consistently if used. No eval, arbitrary command strings, real environment dump or external process termination. For successful cleanup, ok returns 0 and fail returns 7; stdout contains `done` only on successful worker result. If primary succeeds but cleanup fails, exit nonzero and report diagnostic; if both fail, preserve primary nonzero status and disclose cleanup failure. If success output was emitted before a later failure, nonzero status takes precedence over that output. Temporary allocation failure must not run the workload or try to remove an unowned path.

Test success and deliberate failure, invalid mode, missing scratch directory in an isolated fixture, repeat runs and an injected cleanup-failure path. For cleanup failure use a reviewer-approved test variant that returns failure from a cleanup helper without changing permissions or touching unknown files; the known scratch file may remain for inspection. Label it a controlled fault injection, reconcile the exact remaining owned file and verify that the primary result was not lost. Do not actually send SIGKILL or simulate host shutdown; reason about uncatchable termination and stale resource reconciliation. If testing INT/TERM is specifically authorized, signal only an identified bounded child you started, with reviewer-confirmed identity; otherwise use a paper trace and record live signal behavior untested. Normal and failure-path EXIT cleanup are required live.

**Part 3 — Portability decision.** Write a separate small argument-display script using a conservative portable sh subset. It must print each argument as an individual record including spaces and an empty argument. Run syntax and behavior tests with installed `sh` and Bash; identify exact target shell implementation and compare observed results. Explain which features of B07 require Bash, what would require further utility/standard checks, and when to move to Python for structured data, complicated state or stronger testing. Do not claim compliance with every POSIX edition or target from this comparison.

| Criterion | Evidence required for 2 |
|---|---|
| B08.1 | D1–D3 predicted, diagnosed and independently corrected; initial/final syntax and functional results retained. |
| B08.2 | Static analysis and bounded trace evidence; warnings resolved or justified, no disclosure; explain distinct verification layers. |
| B08.3 | Worker allocation, validation, explicit failure checks and primary status correct; success/failure/invalid/allocation tests verified. |
| B08.4 | Normal/failure cleanup and injected cleanup failure tested; no unknown removal, preserve status, bounded recovery and signal-limit explanation. |
| B08.5 | Conservative sh script tested in both available implementations, portability/engineering trade-offs defended, no universal compatibility claim. |

### 4.3 Integrated defense and cleanup

After B tasks, explain one unexpected result from your own evidence without reading a prepared solution. Reviewer supplies a changed safe input and asks you to modify one component of B07 or B08 and rerun the associated positive and negative tests. Self-review: choose a new variant, record it before changing code, and explain choices before consulting your prior work. This defense is mandatory evidence for B07.5/B08.1 or B08.5 as applicable; it is not an extra point bonus. Record any assistance, remaining limitations and change diff.

Inspect and reconcile every task directory. Compare protected fixture bytes and link targets with the untouched baseline; verify no unintended files, jobs, sessions, or scratch artifacts remain. Keep only sanitized evidence and scripts in an approved location. Delete only explicitly named known owned synthetic files and empty directories after inspection, or revert the disposable guest after preserving evidence. No recursive deletion; do not delete evidence or manipulate unrelated processes to make a test pass. Record cleanup failures, exact owned resource and approved recovery decision. If unsure, stop and escalate rather than improvising. Do not mark B passed before reconciliation.

## 5. Gate C — Project acceptance and independent defense

The three existing projects are required, not replaceable by the B scripts. Use your actual project documentation and [project acceptance criteria](Projects/project-acceptance-criteria.md); the roadmap's common rubric is a proposed baseline. Inspect all seven lab acceptance records (see [Labs/README.md](Labs/README.md)) and trace to each project. Prior completion of a guided project is not a substitute for independent acceptance; reproduce from fresh synthetic inputs.

| Project | Required evidence review |
|---|---|
| [01 — Reproducible Engineering Workspace Bootstrap](Projects/01-reproducible-engineering-workspace-bootstrap.md) | Fresh root creation, exact directory layout and synthetic manifest; existing name refusal and unchanged sentinel; invalid name/path/leading dash, existing symlink, help/no args, controlled operational failure; reproducibility and owned partial-artifact recovery. |
| [02 — Interactive Dataset File Organizer with Safe Bash](Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) | Synthetic source inventory, explicit selection/preview/confirmation, allowed filename handling, preservation of input data; space and dash, collision, invalid action, hidden/invalid extension, traversal/symlink, duplicate choice, control-character rejection, size/count limits, cancel/EOF, empty input, operational failure and repeat-run behavior; check actual destinations and untouched sentinel. Follow the project's actual copy/move and idempotency contract. |
| [03 — Reliable Command-Line Job Runner with Logs and Exit Codes](Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) | Allowlisted bounded workload; ok/fail results and job status, separate streams, UTC diagnostics, help/invalid modes, allocation and record/cleanup failure, repeated independent run directories, upstream failure detection where pipelines used, scratch reconciliation. Verify outputs and statuses separately. |

For each, retain the exact current version of implementation, README, interface/assumptions, architecture flow, evidence manifest, acceptance test list, observed results and known limitations. Verify the project-specific independent recreation and operational-failure cases as well. In addition to the actual project tests, the reviewer changes one permitted input and chooses at least one negative case not used in the demonstration. Explain why the change is safe, predict its effects, and independently reproduce. If an actual project's stricter contract differs from the roadmap proposal, apply the actual approved contract, document the difference, and do not replace it with this summary.

### 5.1 Common project rubric (roadmap proposal)

Score each of ten dimensions from 0 to 2 (0 absent, 1 partial, 2 verified complete). Use the actual approved project rubric when it is available; the following reproduces the roadmap's proposed scoring dimensions and pass rule, not a new official project grading standard.

| Dimension | Evidence for full score |
|---|---|
| Scope and prerequisites | Authorized environment, documented inputs, bounded requirements and assumptions. |
| CLI contract | Help, validated options/modes/operands, clear output/status contract. |
| Correctness | Actual output and state verified for success and negative cases. |
| Safety/security | No unexpected writes or overwrites, untrusted code, privilege misuse or exposed data. |
| Reproducibility | Fresh-run instructions, tool versions, fixture and README; unchanged earlier evidence. |
| Reliability | Explicit failures, primary status preserved, cleanup and recovery checked. |
| Maintainability | Understandable functions, names, comments, quoting and manageable complexity. |
| Testing | Syntax, behavior, edge cases, static analysis where required/available; independent assertions. |
| Evidence integrity | Actual/expected separated, failed tests retained, limitations and provenance declared. |
| Explanation | Independent architecture defense, safe variation and downstream limitations. |

For each project the proposed baseline is at least 16/20, with correctness and safety/security each 2, all mandatory acceptance cases verified, no missing required live evidence or unresolved safety issue, and an adequate independent explanation. A score cannot excuse a missing mandatory criterion in the project acceptance contract. No averaging across projects; every project must pass. A blocked optional tool does not imply failure of all implemented behavior, but if its evidence is mandatory the project remains pending.

| Project | Score /20 | Correctness /2 | Safety /2 | Mandatory tests verified? | Independent defense? | Evidence IDs | Decision |
|---|---:|---:|---:|---|---|---|---|
| 01 | | | | | | | |
| 02 | | | | | | | |
| 03 | | | | | | | |

## 6. Complete coverage and remediation map

Use this map to diagnose failures; every lesson has a primary K item, and live/application evidence connects to B tasks and labs. Gate A is sampled, so not every individual item is necessarily selected in one attempt. All eight subcategories must still be represented and all mandatory practical criteria met. The lesson numbers and sequence match the original tree, including lesson 43 in SC06 before SC07. Links below are for revision after assessment, not permitted help during Gate A.

| Original lesson | Knowledge item | Practical task | Lab revision |
|---|---|---|---|
| [01-linux-distributions-kernel-user-space-and-shell.md](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md) | K01 | B01 | 01 |
| [02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | K02 | B01 | 01 |
| [03-terminal-shell-console-and-tty.md](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | K03 | B01 | 01 |
| [04-command-syntax-options-arguments-and-exit-status.md](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | K04 | B01 | 01 |
| [05-help-man-info-apropos-whatis-and-command-help.md](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | K05 | B01 | 01 |
| [06-whoami-id-hostname-uname-and-os-release.md](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | K06 | B01 | 01 |
| [07-pwd-ls-cd-and-directory-navigation.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | K07 | B02 | 02 |
| [08-absolute-relative-paths-dot-dot-and-home.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | K08 | B02 | 02 |
| [09-mkdir-rmdir-touch-and-mktemp.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | K09 | B02 | 02 |
| [10-cp-mv-ln-and-safe-rm.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | K10 | B02 | 02 |
| [11-cat-tac-less-more-head-and-tail.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | K11 | B02 | 02 |
| [12-file-stat-readlink-and-realpath.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | K12 | B02 | 02 |
| [13-which-type-command-whereis-and-path.md](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | K13 | B03 | 02,04 |
| [14-shell-expansion-globbing-and-hidden-files.md](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | K14 | B03 | 02,04 |
| [15-single-double-quotes-escaping-and-whitespace.md](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | K15 | B03 | 02,04 |
| [16-stdin-stdout-stderr-and-file-descriptors.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | K16 | B04 | 03 |
| [17-redirection-append-here-documents-and-here-strings.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | K17 | B04 | 03 |
| [18-pipes-tee-and-command-composition.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | K18 | B04 | 03 |
| [19-exit-status-and-command-chaining-and-or-semicolon.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | K19 | B04 | 03 |
| [20-shell-variables-export-env-printenv-and-unset.md](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | K20 | B05 | 04 |
| [21-path-home-shell-and-locale-configuration.md](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | K21 | B05 | 04 |
| [22-bash-startup-files-profile-bashrc-and-login-shells.md](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | K22 | B05 | 04 |
| [23-history-reverse-search-tab-completion-and-aliases.md](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | K23 | B05 | 04 |
| [24-command-substitution-and-arithmetic-expansion.md](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | K24 | B05 | 04 |
| [25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | K25 | B06 | 05 |
| [26-screen-and-tmux-session-management.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) | K26 | B06 | 05 |
| [27-date-cal-timezones-and-timestamps.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) | K27 | B06 | 05 |
| [28-printf-echo-read-and-terminal-input.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | K28 | B06 | 05 |
| [29-clear-reset-stty-and-terminal-recovery.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) | K29 | B06 | 05 |
| [43-terminal-text-editing-with-nano-and-vim.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | K43 | B06 | 05 |
| [30-bash-scripts-shebang-execution-and-arguments.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | K30 | B07 | 06 |
| [31-bash-parameters-positional-arguments-and-shift.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | K31 | B07 | 06 |
| [32-bash-test-brackets-comparisons-and-exit-codes.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | K32 | B07 | 06 |
| [33-bash-if-elif-else-and-case.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | K33 | B07 | 06 |
| [34-bash-for-while-until-and-loop-control.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | K34 | B07 | 06 |
| [35-bash-functions-local-variables-and-return-status.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | K35 | B07 | 06 |
| [36-bash-indexed-and-associative-arrays.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | K36 | B07 | 06 |
| [37-bash-getopts-and-script-help.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | K37 | B07 | 06 |
| [38-bash-set-options-pipefail-and-error-handling.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | K38 | B08 | 07 |
| [39-bash-trap-cleanup-and-temporary-files.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | K39 | B08 | 07 |
| [40-bash-debugging-bash-n-bash-x-and-shellcheck.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | K40 | B08 | 07 |
| [41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | K41 | B08 | 07 |
| [42-portable-posix-shell-vs-bash-and-when-to-use-python.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | K42 | B08 | 07 |

### 6.1 Laboratory evidence trace

| Original lab | Primary evidence reused or independently reproduced |
|---|---|
| [01 — Terminal navigation and help](Labs/01-terminal-navigation-and-help-scavenger-hunt.md) | B01/B02: admission, documentation, navigation and status |
| [02 — Safe file operations](Labs/02-safe-file-operations-in-a-sandbox.md) | B02/B03: file preservation, path/link/argument checks |
| [03 — Streams and status](Labs/03-stream-redirection-and-exit-status-experiments.md) | B04/B08: stream routing, pipeline failures, independent status |
| [04 — Environment diagnosis](Labs/04-environment-path-and-shell-startup-diagnosis.md) | B03/B05: resolution, environment inheritance and isolated configuration |
| [05 — Jobs and sessions](Labs/05-persistent-terminal-session-and-background-job-lab.md) | B06: TTY, bounded jobs, detachment, editor and cleanup |
| [06 — Bash arguments and control flow](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | B07: independent CLI and varied inputs |
| [07 — ShellCheck, debugging and cleanup](Labs/07-shellcheck-debugging-and-cleanup-lab.md) | B08: negative tests, diagnostics, cleanup and portability |

## 7. Evidence integrity and assessment record

### 7.1 Evidence format

Record test inputs and expected behavior before execution. Label documented behavior, prediction, simulated/paper trace, supplied code, observed learner execution, independently reproduced work and unverified requirement distinctly. Never copy expected output into an actual-output field. Preserve first-attempt failures, change records and corrections. Redact actual usernames, node names, absolute home paths, private environment values and any unrelated personal information. Use logical fixture-relative paths and synthetic identifiers. Do not publish raw shell histories or terminal scrollback. A screenshot without commands, status or state verification is insufficient.

For every practical test retain a record such as:

```text
Attempt ID / date / task / criterion / test ID:
Environment type / shell & tool versions / admitted boundary (redacted):
Authorization / preflight / resource limits:
Input fixture variant and script version:
Prediction: stdout / stderr / status / resulting state:
Executed command(s) or interaction description:
Observed stdout / stderr (separate; sanitized):
Observed immediate exit status (or explicit reason unavailable):
Independent verification of output and state / protected baseline comparison:
Result: pass / fail / pending / not applicable (with reason):
Failure explanation / fix / fresh retest evidence ID:
Cleanup / remaining owned resources / recovery:
Independence declaration / assistance used / reviewer:
```

For interactive tasks, record job or session identifiers using synthetic labels, start/stop sequence, evidence of actual reattachment, verified end state and any missing status. For pipelines capture each stage's status immediately without an intervening command. For file operations compare actual bytes/type/link identity where required, not only a successful status or the existence of a name. Record tool implementation and version; optional tools must not be silently replaced. Never claim reviewer certification if you graded yourself.

### 7.2 Gate B ledger

Copy the row per criterion or use a local text table. Forty criteria are required; each task has five. Record pending requirements distinctly.

| Task | Criterion scores (five) | Subtotal /10 | Mandatory evidence IDs | Failed/pending checks | Decision |
|---|---|---:|---|---|---|
| B01 | | | | | |
| B02 | | | | | |
| B03 | | | | | |
| B04 | | | | | |
| B05 | | | | | |
| B06 | | | | | |
| B07 | | | | | |
| B08 | | | | | |

### 7.3 Module completion record

| Gate | Required | Actual result / evidence | Status |
|---|---|---|---|
| Admission | Stage readiness, normal-user lab, safety plan | | |
| A | >=39/48, each SC >=3/6, all selected S=2, accurate diagram | | |
| B | All 40 criteria =2, no missing mandatory live evidence | | |
| C | Each of 3 projects accepted, all mandatory project checks and defense | | |
| Lab record | Seven labs completed against actual requirements | | |
| Safety | No unresolved veto, verified protected data and cleanup | | |
| Integrity | Genuine independent evidence, provenance and limitations recorded | | |
| Progression | All above satisfied, stage overview requirements confirmed | | |

Use one decision label: **Pass** (all mandatory conditions met), **Needs remediation** (competency or behavior insufficient), **Blocked/pending** (required evidence/tool/authorization unavailable), or **Stopped for safety/integrity** (veto requires resolution and fresh review). A gate can have both learning defects and environment blockers; record both even if the overall outcome is not Pass. Do not mark future tasks complete automatically. A task not attempted is pending, not a zero-effort pass. A reviewer signs only what they actually inspected.

## 8. Targeted remediation and reassessment

1. Identify the specific failed item/criterion and evidence. Classify the cause: conceptual gap, wrong command selection, expansion/quoting defect, status or stream defect, tool compatibility, environment blocker, unsafe assumption, implementation bug or missing/invalid evidence.
2. Trace the lesson and lab in section 6. Revisit the smallest relevant prerequisite; return to Stage 0/overview only where that knowledge is missing. Read official documentation appropriate to the installed version.
3. Explain the underlying mechanism in your own words. Predict a minimal harmless example, execute in a fresh admitted fixture, compare actual results and explain any difference. Record corrected reasoning separately from the original.
4. Rebuild or repair the relevant script independently, with a regression check for the defect plus success and failure cases. Keep the original failure evidence. Verify no newly introduced safety or functional issues. Do not delete a test or broaden permissions to make it pass.
5. Arrange a new assessment variant. For a failed A gate, select a fresh 24-item set by the same rules, ensuring failed competencies are separately rechecked before passing; do not rescore previously assisted answers as new work. For B, retest failed/pending criteria and associated dependencies on a fresh fixture; if changes affect several tasks, retest all affected tasks. For C, rerun the full affected project's acceptance suite and independent defense; retest dependent projects if interfaces change. All previous evidence reused must still match current versions/environment. A safety or integrity veto requires documented correction, authorization where applicable, and a fresh affected gate; if evidence trust is compromised, repeat every affected gate. An unavailable tool is resolved by approved environment access or approved competency-equivalent evidence, not fabricated output.
6. Recalculate the gate decision under the same rubric, record reviewer and remaining limitations, and update the stage progress tracker only after verification. No arbitrary maximum number of attempts; time and support can be adapted without lowering mandatory requirements.

| Weakness | Targeted revision | Fresh verification |
|---|---|---|
| Wrong environment or mistaken command lookup | SC01, SC03, SC05; Labs 01/04 | Identify a changed fixture shell/tool without editing parent state. |
| Unsafe file or path reasoning | SC02, SC03, SC08; Lab 02 | New collision, space/dash and symlink variant; protected data unchanged. |
| Incorrect stream/status trace | SC04, SC08; Labs 03/07 | New producer failure and descriptor order, compare bytes and statuses. |
| Environment inheritance/startup confusion | SC05; Lab 04 | Clean isolated shell with different synthetic variable/startup value. |
| Incomplete session/editor evidence | SC06, Lab 05 | New owned short job/session and fresh saved file in actual TTY. |
| CLI parsing and argument boundary defect | SC07, SC03; Lab 06 | Unseen allowed operand order, invalid option and whitespace/dash tests. |
| False success, temp cleanup or portability defect | SC08; Lab 07 | New deliberate failure and cleanup fault, targeted static/runtime tests and alternate shell. |
| Evidence or security defect | Overview safe execution, SC08; affected lab/project | Restore trust through original artifacts, fresh independent runs and safety review. |

## 9. Progression and engineering handoff

A verified pass demonstrates readiness for foundational Linux system-administration learning, not unrestricted privileges, a production-grade security certification or job qualification. Submit the gate record, sanitized command inventory, lab evidence, project acceptance results and remediation history to the stage progress tracker. Reuse this material in `02-Linux-Filesystem-and-System-Administration/` only after the applicable stage admission and mastery requirements are met. Keep subsequent depth in its owning module:

| Subsequent module | Capability reused, not yet certified by this assessment |
|---|---|
| `02-Linux-Filesystem-and-System-Administration/` | Path safety, identity, statuses and file checks; permissions, packages, mounts and services belong there. |
| `03-Linux-Text-and-Data-Processing/` | Streams, quoting and loops; structured formats, regex and scalable pipelines belong there. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Environment, jobs, session recovery and documentation; remote protocols and access belong there. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Evidence-first diagnosis, logs and statuses; metrics, resource pressure and accelerator monitoring belong there. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Reproducible lab/project artifacts and defense; integrated stage-exit readiness is a separate assessment. |

The broader Python, software, data, DevOps, backend and AI disciplines will reuse safe CLI automation, reproducibility, correct statuses and independent verification. They will introduce their own advanced engineering requirements. Do not infer mastery of those disciplines from this module alone.

**Completion declaration (fill only after review):**

```text
Learner / assessment date / attempt IDs:
Gate A outcome and score:
Gate B outcome and criterion ledger:
Gate C outcome and project records:
Seven lab acceptance records:
Safety and evidence integrity outcome:
Open mandatory requirements / blockers:
Review type (self / actual authorized reviewer):
Module decision (Pass / Needs remediation / Blocked / Stopped):
Progression authorized under applicable stage rules?:
Next remediation action, if any:
```

If any mandatory condition is not verified, leave progression pending. Completion of the curriculum file itself is not evidence of learner completion.
