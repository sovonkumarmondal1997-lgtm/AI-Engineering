# Linux Fundamentals and Command Line — Laboratory Guide

**Discipline:** Computer Fundamentals  
**Stage:** Linux Fundamentals (`02-Linux_Fundamentals/`)  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Location:** `Labs/README.md` · **Scheduled position:** 51/62

This is the entry point for all seven practical laboratories. It explains what to practice, in what order, what to record, when to stop, and how to decide whether you have actually mastered a skill. It is a navigation and usage guide, not an eighth practical lab or a replacement for the individual laboratory instructions. Use it alongside the owning theoretical lessons and the module [mastery assessment](../mastery-assessment.md) when that file is available.

## 1. Laboratory objectives and intended outcomes

A Linux engineer must do more than recall commands. You must be able to predict what a command will read or change, identify the execution environment, preserve arguments and data, observe results and failures, and recover without damaging unrelated resources. These labs turn theoretical knowledge into small, repeatable operations with observable acceptance criteria. The progression ends with a tested, bounded Bash runner; it does not claim production infrastructure, data-platform or service-administration readiness.

By the end of the seven labs, you should be able to:

- Locate a known file from different working directories, select an appropriate command using installed documentation, and interpret its status.
- Create and manipulate synthetic files without unintended replacement, explain copy and link identities, and verify preservation of original data.
- Map standard streams, capture diagnostics and statuses separately, and detect hidden upstream failures before accepting a result.
- Diagnose missing commands, environment inheritance, PATH conflicts, startup modes and locale drift without editing your real shell configuration.
- Manage a bounded job in an admitted interactive shell, demonstrate session continuity with one supported multiplexer, and release every owned job and session.
- Implement a small CLI with explicit argument handling, validation, branching, functions, arrays and bounded iteration; test it independently against a written contract.
- Diagnose and repair a defective runner, interpret actual analyzer findings, verify pipeline failures, preserve a primary error through cleanup, and compare a portable subset on the intended shells.
- Produce truthful, sanitized, reproducible evidence; explain why an outcome happened and reproduce the skill without the guided solution.

These are practical foundations for software development, data engineering, ML dataset preparation, deployment wrappers and reliable engineering automation. All activities use local synthetic data, not production systems, credentials, GPU workloads or customer files.

## 2. Complete laboratory inventory and recommended order

| Order / ID | Laboratory file | Owning lesson IDs | Primary capability | Scheduled file |
|---|---|---|---|---:|
| 1 / L01 | [Terminal Navigation and Help Scavenger Hunt](01-terminal-navigation-and-help-scavenger-hunt.md) | 01–08 | Navigate and learn from documentation | 44/62 |
| 2 / L02 | [Safe File Operations in a Sandbox](02-safe-file-operations-in-a-sandbox.md) | 07–15 | Preserve files and verify object state | 45/62 |
| 3 / L03 | [Stream Redirection and Exit Status Experiments](03-stream-redirection-and-exit-status-experiments.md) | 16–19; revisit 38 | Trace streams and detect command failures | 46/62 |
| 4 / L04 | [Environment, PATH and Shell Startup Diagnosis](04-environment-path-and-shell-startup-diagnosis.md) | 13, 20–24 | Reproduce and recover from configuration drift | 47/62 |
| 5 / L05 | [Persistent Terminal Sessions and Background Jobs](05-persistent-terminal-session-and-background-job-lab.md) | 25–29, 43 | Manage owned jobs and terminal sessions | 48/62 |
| 6 / L06 | [Bash Arguments, Conditions, Loops and Functions](06-bash-arguments-conditions-loops-and-functions-lab.md) | 15, 30–37 | Implement and test a validated CLI | 49/62 |
| 7 / L07 | [ShellCheck, Debugging and Cleanup](07-shellcheck-debugging-and-cleanup-lab.md) | 38–42; Labs 03 and 06 | Repair, test and clean up a reliable runner | 50/62 |
| Guide | `README.md` (this file) | Shared policies and navigation | Organize all seven labs | 51/62 |

There are exactly seven practical lab files and one laboratory guide. The scheduled file position is the curriculum's document-generation order, not a learner's completion status. In particular, lesson 43 belongs to SC06 and is learned before scripting lessons 30–42, even though its original lesson ID is higher. Do not renumber it. The laboratory IDs L01–L07 are independent of theoretical lesson IDs.

### 2.1 Dependency model

```text
Upstream Computer & Digital Foundation + approved Linux environment
                         |
                     SC01 + SC02 --> L01
                         |
                     SC02 + SC03 --> L02
                         |
                          SC04 --> L03 (initial stream/status work)
                         |
                     SC03 + SC05 --> L04
                         |
                 SC06 incl. lesson 43 --> L05
                         |
                     SC03 + SC07 --> L06
                         |
                   SC08 + L03 + L06 --> L07
                         |
                 Project sequence + module mastery assessment
```

This is a learning-order diagram, not a rigid dependency on the presence of every optional utility in a preceding lab. Complete the relevant theory before the corresponding practical work. If a required live activity is blocked by the environment, record it explicitly; a mentor may permit independent, unaffected later activities to proceed. Never use such permission to mark the blocked lab complete. Remediate foundational safety or reasoning gaps before any dependent write or script execution. When studying lesson 38, return to L03 and recheck the pipeline failure behavior with `pipefail`. The L03 file already includes this extension; if you have not studied lesson 38, leave that part pending until you do.

### 2.2 Planning the active study time

| Lab | Guided (min) | Independent (min) | Review (min) | Total (min) |
|---|---:|---:|---:|---:|
| L01 | 75–110 | 40–60 | 15–25 | 130–195 |
| L02 | 90–130 | 45–75 | 20–30 | 155–235 |
| L03 | 90–135 | 45–75 | 20–30 | 155–240 |
| L04 | 90–135 | 45–75 | 20–30 | 155–240 |
| L05 | 75–110 | 40–65 | 20–30 | 135–205 |
| L06 | 100–150 | 50–80 | 20–30 | 170–260 |
| L07 | 100–150 | 60–90 | 20–30 | 180–270 |
| **Total** | **620–920** | **325–520** | **135–205** | **1080–1645** |

The individual estimates total approximately 18 hours to 27 hours 25 minutes of active lab time, excluding theoretical study, environment provisioning, remediation and breaks. These are planning estimates only. Take longer when necessary. Never compress a safety check or substitute expected output for a practical test to meet a schedule. Each lab may be split into admission, guided execution, independent execution and review sessions. If interrupted, record the exact state and safely finish or retain owned resources before starting another session.

## 3. Associated theory and entry checks

Use the owning lesson rather than relearning the whole module. Before opening a lab, answer its readiness questions in your own words and complete the prerequisite demonstrations in the lessons. The links below point to original lesson filenames; they are not new requirements or substitute lessons. If a linked theory file is unavailable in your local copy, obtain it from the curriculum before treating its prerequisite as satisfied.

| Lab | Theory references and prerequisite knowledge | Readiness question |
|---|---|---|
| L01 | [01](../SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md), [02](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md), [03](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md), [04](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md), [05](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md), [06](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md), [07](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md): execution layers, options, status, help, identity and paths; resolution preview in [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) (supplementary) | What changes when you execute `cd`? How do you identify the documentation belonging to the command actually executed? |
| L02 | [07](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [10](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [11](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md), [12](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md), [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [14](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md): operations, identity, inspection, resolution and expansion | Does a quoted filename prove authorization? How would you distinguish a copy from a hard link without changing the original? |
| L03 | [16](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [18](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md), [19](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md), revisit [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md): descriptors, redirection, pipelines and statuses | Can output bytes match while the producer failed? Which evidence would show the failure? |
| L04 | [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [20](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [21](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md), [22](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [23](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md), [24](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md): inheritance, search order, startup and substitution | Why might two shells resolve the same name differently? Why is a separately executed shell different from a subshell? |
| L05 | [25](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md), [26](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md), [27](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md), [28](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md), [29](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md), [43](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md): jobs, sessions, time, input and editing | Can you identify a job before acting on it? What is the difference between detachment and recovery after host failure? |
| L06 | [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), [30](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md), [32](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [34](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md), [36](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md): script execution, argv, tests, loops, functions, arrays and CLI parsing; editor refresher [43](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Can you draw the parser and validation flow before writing the script? How will you preserve each operand as one argument? |
| L07 | [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md), [39](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md), [40](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md), [41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md), [42](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md): failures, traps, debugging, security and portability; revisit L03 and L06 evidence | How do you prove a runner that parses and emits correct bytes has also completed successfully and cleaned up its owned resources? |

If a readiness answer is incomplete, mark the prerequisite pending in the register and revisit the owning lesson. No readiness question requires accessing a real dataset, real shell history or a system configuration file other than authorized read-only environment identification.

## 4. Environment selection, tool inventory and admission

### 4.1 Choose an approved local environment

| Environment | Suitable work | Admission boundary |
|---|---|---|
| Existing Ubuntu LTS guest VM | All labs if tools and interactive terminal are available | Normal user; private Linux home; approved snapshot/recovery plan; no host shares containing real data |
| Ubuntu on WSL 2 | Linux command line and Bash exercises | Use the Linux filesystem rather than Windows-mounted drives; host shutdown can stop workloads; confirm actual tool behavior |
| Native Linux | All labs if authorized | No real home configuration edits, production workloads or system administration; private synthetic workspace |
| Authorized unprivileged Linux container | Most finite textual experiments | May lack documentation, locale data or a controlling terminal; no privileged mode, host data mounts or Docker socket; verify links and permissions |
| Paper/documentation-only environment | Predict command behavior and draw diagrams | No execution claim; blocked live requirements remain pending |

Use the installed, approved release and record the actual OS and versions instead of assuming compatibility from a distribution name. Follow the owning setup lesson for provisioning; this guide does not require installing an OS or package during a lab. Do not bypass policy, use root to force a successful permission exercise, or run a downloaded installation script. If provisioning is necessary, obtain approval and use official provider instructions with a recovery plan outside this lab. No cloud account, GPU, subscription, remote SSH access or paid compute is required. Keep the small local fixtures and textual evidence bounded; stop if disk, memory or time usage becomes unexpected.

### 4.2 Tool and capability matrix

This is a planning matrix, not a command block to execute. Each lab's admission table is the authority for its exact tools, version checks, path restrictions and optional branches. Some commands are shell builtins; others are installed utilities. Check the implementation before relying on a flag. Use trusted local documentation (`help` for Bash builtins, installed `--help`, manual pages and Info for the appropriate utility); don't assume every command accepts `--help`, `--version` or `--`. Record a tool as missing when it is not available, not as failed mastery.

| Capability | Main tools | Labs | If unavailable or incompatible |
|---|---|---|---|
| Shell and basic environment | Bash (5.x for advanced recipes), `id`, `uname`, `pwd`, `cd`, `type`, `command`, `printf`, `test` | All | Obtain an admitted Bash environment; `sh` is not a substitute for Bash-specific labs |
| Documentation discovery | `help`, installed command help, `man`, `apropos`, `whatis`, `info`, a pager | L01; reuse throughout | Use authorized official documentation for learning; missing live manual/search/pager tasks remain pending |
| File lifecycle and identity | GNU `ls`, `mkdir`, `touch`, `mktemp`, `cp`, `mv`, `ln`, `rm`, `rmdir`, `stat`, `readlink`, `realpath`; optional `file` | L01–02 and later fixtures | Verify GNU dialect and actual filesystem support; do not change mount options or weaken permissions |
| Content verification | `cat`, `head`, `tail`, `sha256sum`, `cmp` (Diffutils) | L01–03, L04–07 as specified | Use a lab-approved equivalent only with its behavior independently verified and documented; otherwise mark affected checks pending |
| Streams and statuses | Bash redirection, `tee`, `true`, `false`, `PIPESTATUS`, `pipefail` | L03, L06–07 | Use exact Bash version; do not equate a last-stage success with pipeline success |
| Configuration and locale | `env`, `printenv`, `unset`, `export`, `locale`, `sort`, `hash` | L04 | Missing locale or command becomes a controlled incident; no system locale install or real PATH edit |
| Interactive process/session | Controlling TTY, `tty`, `sleep`, `jobs`, `ps`, `bg`, `fg`, `wait`, `nohup`, `disown`, one of tmux/Screen | L05 | Complete unaffected tasks; obtain an admitted TTY and multiplexer for missing live gates |
| Terminal and text editing | `date`, `stty`, `read`, `printf`, one of Vim/Nano | L05; editor also L06 | Paper trace/approved text editor may aid understanding, but a required live terminal-editor demonstration remains pending |
| Scripting constructs | Bash 5.x, `getopts`, `case`, arrays, functions, file predicates, `head` | L06 | Use the intended Bash interpreter; don't change the shebang to mask incompatibility |
| Debugging and resource handling | `bash -n`, `bash -x`, ShellCheck, `mktemp`, Bash `trap`, `sh`, GNU utilities | L07 | Syntax checks/review/tests help progress; unavailable ShellCheck and actual portable comparison remain pending |

Before L05, verify a real controlling terminal, an admitted interactive shell with job control, a supported multiplexer branch and an admitted editor. Before L07, verify actual `sh` implementation and ShellCheck availability. Even if a shell advertises POSIX mode, verify the feature and actual interpreter rather than assuming that it rejects all Bash extensions. A supported option in one deployed `sh` does not prove every other implementation supports it.

### 4.3 Admission decision (before each guided or independent attempt)

Use this checklist in the register. A check mark means you verified the condition, not that it was listed here.

- [ ] I have authorization to use this environment and only the synthetic lab resources.
- [ ] My effective UID is nonzero; the intended environment, shell and trusted tool implementations are verified.
- [ ] My physical Linux home is writable, private, authorized, not a symbolic link or host-mounted share; the exact lab-specific path requirements are satisfied.
- [ ] I will use the dedicated shell described in this lab, not my working production shell or an existing multiplexer session.
- [ ] I have inspected the expected workspace, checked the lab's dependencies, and recorded any missing utilities or unsupported capabilities.
- [ ] I can identify all authorized writes, processes, session IDs, expected resource limits, negative tests and recovery steps before execution.
- [ ] I know where to keep private sanitized evidence and can finish or safely reconcile all created resources.

If any core admission check fails, stop before creating files or executing the affected commands. An optional branch can remain pending only when the lab explicitly permits continuing. If a physical path restriction is not met, use an approved prepared environment rather than weakening the recipe. Record the reason in the lab register.

## 5. Shared safety and execution policies

Use the module roadmap's admission and safety rules throughout. Read the exact lab's safety section before its first command. All experiments are read-only inspection or bounded changes to authorized synthetic fixtures. Installation, system permissions, package management, service administration, kernel changes and production operations are outside this module's lab scope.

| Boundary | Required behavior |
|---|---|
| Ownership and authorization | Never access real datasets, customer files, credentials, other users' files, real logs or unrelated work. No privilege elevation. |
| Execution context | Dedicated admitted shell; use its exact launcher and checks. `--noprofile --norc` skips ordinary startup files but does not clear all inherited variables. A clean child environment reduces configuration interference, not access rights. A directory alone is not a security sandbox. |
| Before every write | Confirm physical location, exact source and destination, parent type, absence of unexpected objects, authorization, no symlink escape, collision policy, expected change and rollback. Quote expansions; quoting is not authorization. |
| File removal | Inspect known exact names before releasing them. Use explicit scoped removal and empty-directory removal as directed; no recursive/forced removal or wildcard cleanup. Never delete unfamiliar objects to make a check pass. |
| Temporary resources | Restrictive permissions, unique `mktemp` creation with checked status; no name-only dry run or predictable fallback. Verify resource ownership. Restore temporary permission changes only on the known synthetic object. |
| Process and session safety | Launch only the specified finite jobs. Confirm the exact job in the dedicated shell before foregrounding/resuming; a stopped job does not complete until resumed or otherwise safely resolved. Never signal unknown processes or kill all jobs or sessions. Use the lab's private socket/session boundary. |
| Startup experiments | Use synthetic startup files and isolated child processes. Do not read real history or modify real profiles. The L04 login-file precedence activity is a simulation, not permission to run unreviewed system profiles. Only use its approved automatic rc branch under its stated conditions. |
| Stream and trace privacy | Never redirect output over an original input; separate streams; never trace credentials, arbitrary environment dumps, unrelated history or customer records. |
| Script input | Fixed executable/action allowlists, quoted arguments and arrays, literal validation rules, fixed output formats and bounded files. Do not execute text supplied as a shell program or use unsafe `eval`. |
| Failure behavior | Expected negative tests are explicitly labeled. For any unexpected failure, stop writes, capture status and evidence, determine cause and recover or escalate. Do not bypass a failing guard, silence errors to pass a test or rerun over old evidence. |
| Concurrency/security limits | These exercises assume a trusted stable single-user filesystem and known executables. Path and type checks are not atomic protection against hostile races, hard-link substitution or compromised binaries. |

The shared principle is inspect → predict → authorize → execute → verify → recover. A successful command is not evidence that the intended result or authorized boundary was respected. A negative test is successful when it fails as specified and the protected state is unchanged.

## 6. Lab register — prepare before starting

Maintain one private register for the module with a separate entry for every lab and a new attempt ID whenever you repeat a lab. You may copy these tables into private notes; they are learner-created evidence, not additional required source-tree files. Use relative fixture paths or stable aliases such as `LAB_ROOT` in shared copies, not your actual home path. Keep your own full record locally only where authorized.

### 6.1 Module-level progress register (blank starting state)

| Lab ID | Owning lessons | Prerequisite gate | Guided status | Independent status | Live-tool gate | Cleanup | Score /100 | Overall outcome |
|---|---|---|---|---|---|---|---|---|
| L01 | 01–08 | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L02 | 07–15 | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L03 | 16–19; 38 extension | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L04 | 13, 20–24 | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L05 | 25–29, 43 | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L06 | 15, 30–37 | Pending | Not started | Not started | Pending | Not started | — | Not started |
| L07 | 38–42; L03/L06 | Pending | Not started | Not started | Pending | Not started | — | Not started |

### 6.2 Per-attempt admission and evidence header

| Field | Learner record |
|---|---|
| Lab ID, exact file and owning lesson IDs | |
| Attempt identifier; guided or independent | |
| Local date/time (UTC when recording L05 events) | |
| Approved environment / release / kernel / architecture | |
| Interpreter, version, interactive and login modes where relevant | |
| Tool names, resolution, versions, relevant options and documentation locations | |
| Prerequisite knowledge and prior practice | |
| Authorization, non-root check and private workspace alias | |
| Initial inventory and protected-resource baseline | |
| Expected successful result and negative-test plan | |
| Resource limits, expected session/job ownership and cleanup plan | |
| Missing tools, alternative and outstanding live verification | |
| Final outcome, score, mandatory gates, remediation and next attempt | |

### 6.3 Per-activity result record

Duplicate this table for each significant test, failure, recovery and cleanup action. Identify the lab's own evidence IDs when it supplies them; do not replace its more detailed templates.

| Field | Learner record |
|---|---|
| Activity ID; owning lesson | |
| Precondition, exact authorized scope and command/argument vector | |
| Predicted stdout, stderr and immediate status | |
| Predicted resulting files, metadata or job/session state | |
| Negative condition to test and why | |
| Actual stdout, stderr and status, or `not executed` | |
| Actual state and independent verification method | |
| Evidence label; artifact location; tool/version | |
| Match, mismatch, reasoning and corrective action | |
| Retest result and remaining limitation | |
| Cleanup or retained-resource record | |

For a rejected action that was never executed, write `not executed`, not a made-up numeric status. For missing evidence use `pending` or `blocked`; do not assign a successful result. If the expected exact diagnostic is implementation-specific, record the version and what your installed documentation says rather than altering evidence to match a guide.

### 6.4 Example of a completed record (illustrative, not a learner result)

| Field | Example |
|---|---|
| Lab / activity | L01, failed directory change |
| Prediction | A known nonexistent directory cannot be entered; current physical directory stays unchanged |
| Planned evidence | Before/after physical path, immediate nonzero status, diagnostic, no write |
| Actual result | Not executed in this illustrative record |
| Evidence label | Illustrative |
| Outcome | Pending live observation |
| Recovery | No write planned; verify the working directory before continuing |

This example shows how to make a plan without pretending that its prediction was observed. It does not supply an answer key to the independent scavenger hunt.

## 7. Standard practical workflow for every lab

### 7.1 Before the guided work

1. Read the lab's mission, prerequisites, admission and safety sections. Enter the lab ID, lesson IDs, tool versions and authorization in the register.
2. Launch the specified dedicated shell. Confirm effective UID, interpreter, command resolution and physical location before any write. Do not substitute a generic launcher if the individual lab requires different settings. For example, L05 needs an admitted interactive terminal; L04 requires controlled environment/startup behavior.
3. Follow that lab's exact setup, in a newly created private workspace. The theoretical examples and other labs may use different fixture names and contents. Do not copy a previous fixture or run setup over an existing one.
4. Record the expected initial inventory, protected input contents and metadata or manifests specified in the lab. Check every setup command; if anything differs, stop and diagnose. Ensure no unexplained file, process or session exists inside the admitted scope.

### 7.2 Guided experiments

Read the prediction and mechanism before typing the command. Execute each block in sequence where the lab specifies consecutive commands; do not paste all sections at once. Expected output is not a command to execute. Some blocks intentionally fail, wait for input or require an editor; complete their stated interactions before continuing. Capture the status immediately, compare exact outputs where required, inspect the resulting state independently, then record why the observed behavior occurred. Do not reuse a test's observed output as the expected output of that same test.

### 7.3 Independent practice

After guided work and review, start a fresh independent fixture using the lab's independent setup and different synthetic values. Before consulting a solution, write the intended command or script contract and expected result; attempt the independent tasks without copying the guided implementation or using a supplied answer key. Local documentation is permitted; keep a record of references consulted. If you get stuck, describe the smallest reproducible failure, consult the relevant owning lesson for the concept, then try again. Ask for hints rather than a complete solution. If a mentor supplies a repair after your attempt, record the assistance and repeat on a new equivalent fixture before claiming independent mastery.

A changed label, filename, failure status or directory layout is intentional: it prevents memorizing the guided output. Demonstrate the same underlying capability with the different data. Run positive, negative and boundary tests, including regression after any change. Save your own script and README where required, not a modified copy of the lab guide presented as your work.

### 7.4 Verify, recover and release

Before cleanup, verify all required outputs and protected inputs, including exact bytes, checked metadata and intended absence where applicable. For L05, verify job completion and close only the private lab session. For L07, verify temporary resources on ordinary success and failure, and reconcile simulated retained files exactly as instructed. Save sanitized evidence in approved notes before removing the artifacts; do not keep temporary workspaces merely to accumulate evidence. If the state differs from the exact expected inventory, stop instead of deleting unexpected content. Use the lab-specific recovery steps or authorized snapshot restoration; do not attempt random repairs. Cleanup commands must be scoped to the current admitted lab and known entries. Never copy one lab's cleanup list into another workspace.

Record verified absence of released resources, restoration of permitted fixture changes, and return to the parent shell as appropriate. If something remains, record the exact owned resource, reason, recovery owner and pending action. Retention is not completed cleanup. A missing utility or failed cleanup may require a later approved attempt; do not silently reset the register.

## 8. What each lab must produce

The following is a handoff checklist. The actual exercises, evidence IDs, exact contracts and rubrics remain in the seven linked labs. This guide does not invent new script interfaces or supply independent answers.

| Lab | Guided evidence | Independent and acceptance evidence |
|---|---|---|
| L01 | Navigation trace, execution-layer diagram, physical/relative path evidence, builtin/external identification, command-help lookup, predicted vs actual statuses, three-command reference card | Locate renamed target in fresh fixture using documented options; explain location and failures; verify input and both cleanup records; record actual manual/search interaction or pending |
| L02 | Before/after checksums and metadata; create/copy/move identity; hard and symbolic link comparisons; declined overwrite evidence; dangling-link and missing-source diagnosis; special-name preview | Fresh staging exercise with space/dash names, rejected unsafe target, preserved sentinel and destination; explain object identities, verify bytes and cleanup |
| L03 | Descriptor drawings, synthetic producer, separated and combined streams, both redirection orders, append/truncate observations, `tee` comparisons, default and pipefail status matrix, conditional decision trace | New producer/fixture and failure contract, independent exact comparisons, failed prerequisite and failed redirection create no forbidden artifacts, preserve protected inputs |
| L04 | Sanitized variable-inheritance and command-resolution tables, PATH conflict/recovery trace, four shell-mode classifications, synthetic `BASH_ENV`/rc evidence, login-precedence simulation, C-locale order | Reproduce configuration-drift incident with new executable names and values; recover in clean environment; demonstrate parent and fixture baseline unchanged, cleanup |
| L05 | Job identity and status trace, stop/resume/foreground evidence, bounded nohup and disown results, actual session detach/reattach and identity continuity, terminal snapshot, UTC records, saved note | Independent owned job and session practice with sanitized records, correct recovery reasoning, completed jobs/closed session, exact note bytes and cleanup; unavailable live branches recorded |
| L06 | CLI contract, flow drawing, component predictions, guided `preview.sh`, exact positive/negative matrix, staged result and unchanged input evidence | Own script + README + test table, fresh fixture, changed label behavior and full regression, explain every input boundary and status, scoped cleanup |
| L07 | Original and corrected runner sources, parser diagnostics, pipeline aggregate/stage statuses, acquisition and cleanup cases, dedicated trace, analyzer results or pending, portable-shell comparison | Independent runner + README, regression results, primary-status preservation and retained-resource recovery, actual ShellCheck interpretation, portability table, unchanged inputs and cleanup |

### 8.1 Lab-specific negative-test and recovery map

| Lab | Required negative-test focus | State or evidence to protect |
|---|---|---|
| L01 | Nonexistent directory, missing operand/name, missing help utility | Unchanged directory and fixture; missing tool is not a fabricated result |
| L02 | Decline `cp -i`, missing source, dangling link, rejected unauthorized target | Existing destination bytes, source identity and sentinel; rejected target not executed |
| L03 | Failing producer with successful consumer, failure-status masking, failed prerequisite or redirection | Correct stream bytes/status independently; no forbidden writes; original input unchanged |
| L04 | Nonexported variable, missing command, unexpected synthetic startup, missing locale | Parent PATH and configuration unchanged; diagnostic may matter even if status is zero |
| L05 | Incorrect job/session identity, missing controlling TTY/tool | Do not act on unknown identity; distinguish documented alternatives from live demonstrations |
| L06 | No args, invalid/missing option, extra operands, duplicate operands, special names, missing/unreadable file, symlink, empty glob, boundary limits | Exact script-defined status and diagnostics; no unauthorized read/write; staged records not published on reader failure |
| L07 | Malformed script, wrong argument expansion, upstream/downstream failures, failed temp creation, simulated cleanup-only and combined failures | No unsafe fallback, no publication on pipeline failure, primary status retained, exact scratch cleanup or known retained resource |

Do not force every negative case to return the same number. Usage, resource, command and simulated failure statuses are defined by the particular command or lab script. On L07, correct output may already be published before cleanup fails; use its final status and resource-state contract rather than treating good bytes alone as success. This is intentionally different from the L06 staged reader-failure publication policy.

## 9. Evidence integrity and verification methodology

The register and evidence packet should separate prediction, execution and independent verification. The following distinctions apply to every output, diagram, diagnostic and test result.

| Label | Meaning | Counts as observed learner practice? |
|---|---|---|
| Documented expected | Behavior stated by a manual or the lab contract, not executed by you | No |
| Illustrative | Example values or conceptual diagram | No |
| Simulated | A deliberately modeled failure or manually reproduced decision, such as L04 login precedence | Only the performed simulation; not the real behavior it models |
| Observed (authoring environment) | A result previously obtained by the material's author in a specified environment | No |
| Observed (learner lab) | Actual execution on your admitted fixture, with command, version and independently checked result | Yes, for the actual tested scope |
| Blocked / pending | Missing prerequisite, unavailable tool, unsupported feature, incomplete test or unresolved discrepancy | No |

A simulated operational error that you actually execute can be observed learner evidence of the simulation. It cannot establish actual hardware failure, remote disconnect, host shutdown or hostile filesystem-race behavior. Likewise a paper trace of a missing utility is useful conceptual work but never a live practical pass.

### 9.1 Capturing and validating evidence

- Write expectations before execution from the lab's known fixture or your independent contract. For byte-level checks, use exact expected data or an independently established protected baseline, never a second copy of the possibly incorrect output as its oracle.
- Capture the status immediately after the relevant operation, before another command changes `$?`. For Bash pipelines requiring both the aggregate and component statuses, follow L03/L07's immediate combined capture procedure; do not run an intermediate print or test. Record stream destinations and whether the tool was actually invoked.
- Compare actual stdout and stderr separately where the lab requires it. Do not assume silence or a green prompt means success. A failure can emit data; a successful process can produce wrong data. Check exact bytes (including newlines) where required, not only visible terminal lines.
- Compare the authorized filesystem inventory, contents, permissions, object identities, link targets and counts where specified. A checksum comparison establishes content agreement against its reference; it is not by itself a proof of authorization or complete metadata preservation. Do not infer that uninspected paths are unchanged.
- For a process/session, record the exact observed identity within the dedicated shell or private session; verify termination and closure, not merely that a command to close it returned success.
- Record mismatch, hypothesis, changed factor and retest. Never edit actual evidence to fit the expected result. Keep original and corrected script versions for L07; check syntax and static analysis separately from functional tests.

### 9.2 Privacy and accessible evidence

Use synthetic names, redacted workspace aliases, selected version strings and exact synthetic output records. Do not include actual usernames, hostnames, machine identifiers, real absolute home paths, full environment dumps, credential files, history, unrelated process lists or terminal screenshots with personal information. A screenshot is optional evidence; text records with command, expected and observed state are preferable for searchability and accessibility. Redact locally before sharing. Keep private evidence outside the disposable workspace only in an approved location; if you cannot retain it safely, record the limitation and consult the mentor. Never publish sensitive traces or install an unreviewed tool to record them. No learner observation is supplied in this guide.

## 10. Missing tools, compatibility and troubleshooting

Use the lab's individual troubleshooting section for exact recovery commands. This index helps classify an incident before any further write. Do not use elevated privileges, broad cleanup commands or system reconfiguration to make a failed lab pass.

| Situation | First decision | Required follow-up |
|---|---|---|
| Unknown/missing command | Confirm the trusted interpreter and intended provider; inspect resolution | Record tool/version or absence. Seek approved environment; no guessed package or downloaded script |
| Permission denied | Check authorized location, normal-user scope and expected file type; distinguish designed negative case | Never escalate to root. Restore only authorized temporary permission change or obtain a prepared environment |
| Different output despite correct command name | Check implementation, locale, startup context, arguments and input fixture | Record exact difference; verify expected behavior from installed documentation and retest one factor |
| Manual, index or Info topic missing (L01) | Document local absence; consult official docs for the same tool/version | Retain reference-card and reasoning work; repeat live required help/search activity later |
| Wrong PATH or startup behavior (L04) | Stop changing configuration; compare synthetic context with clean baseline | Use the lab's clean child-shell recovery; leave real shell configuration intact |
| No TTY, multiplexer or terminal editor (L05) | Stop the affected interactive task | Paper trace helps reasoning; complete actual detach/reattach with one admitted multiplexer and a live editor demonstration later |
| Unknown job or session | Inspect the dedicated shell/private session boundary; do not send a signal | Resolve the identity with mentor assistance if uncertain. Verify all owned jobs are finished before closure |
| ShellCheck unavailable (L07) | Record missing analyzer and version status; continue admitted syntax/review/functional work | Live analyzer findings and interpretation remain pending, even with all runtime tests passing |
| Unexpected script status or resource remains | Stop publication or further writes, capture diagnostic/status and owned inventory | Reconcile exact resource per lab; retain evidence; rerun after correction in a fresh fixture |
| Unable to reproduce independently | Identify the missing concept, not merely the missing command | Revisit owning lesson and redo fresh independent task; don't copy the guide to obtain a score |

A missing optional `file` classifier in L02 or an unavailable alternate editor/multiplexer need not prevent an otherwise satisfied selected live branch from being accepted, subject to the individual lab's gates. Where a capability itself is mandatory (actual manual/search practice as applicable, session continuity, ShellCheck, live `sh` comparison), documentation alone cannot close it. Record optional comparison branches separately rather than implying all tools were used. If a lab's local contract is more restrictive than this summary, follow that contract.

### 10.1 Register a blocked activity

Use the following compact entry for an unresolved requirement:

| Field | Entry |
|---|---|
| Lab / activity / prerequisite | |
| Tool or feature; installed version or absence | |
| Observed diagnostic or read-only discovery evidence | |
| Impact on actual activity and mastery gate | |
| Safe documented alternative attempted, if any | |
| Required approved environment or remediation | |
| Retest plan and eventual actual result | |

No alternative changes the status of an unexecuted requirement to complete. If another lab can be undertaken without the blocked capability, record that decision and the remaining gap. Return to resolve it before declaring full laboratory mastery.

## 11. Completion and mastery criteria

Each lab defines its own 100-point rubric with a suggested minimum of 85/100, **plus all mandatory gates**. Do not average away a failed lab or safety violation. This guide does not replace the scoring categories with a new grading system. For partial evidence, follow the owning lab's rubric; no credit for merely reading, copying supplied outputs or reporting authoring-environment tests as your own. Use each rubric to score only demonstrated learner work. The score threshold is not a substitute for missing live evidence.

### 11.1 Common mandatory gates

| Gate | Required evidence |
|---|---|
| Authorization and safety | Normal-user admitted environment, exact scope and no unauthorized action |
| Correct reasoning | Predict outcome and explain mechanism, status and resulting state |
| Guided practice | Execute and verify all applicable required guided activities |
| Negative testing | Actual representative failures or explicit non-executed policy rejections with protected state verified |
| Live capabilities | Required interactive/analyzer/interpreter/tool behavior demonstrated, not paper-only |
| Independent practice | Fresh fixture, independent choices or implementation, reproducible results and explanation without the guide |
| Verification | Independent expected-result comparisons, required bytes/metadata/statuses and resource-state checks |
| Evidence and recovery | Truthful sanitized register, unresolved limitations stated, scoped cleanup confirmed |

Any unsafe action or fabricated evidence blocks mastery regardless of points. Any unresolved mandatory live activity, unexplained mismatch, incomplete independent task or unverified cleanup means pending or blocked. Use the lab-specific stricter requirements rather than this shared summary alone.

### 11.2 Progress states and transitions

| State | When to use it |
|---|---|
| Not started | No learner attempt or evidence |
| Admission blocked | Unsafe, unauthorized or incompatible core environment |
| Guided in progress | Admitted and executing guided activities |
| Guided complete | Required guided activities verified; independent work or other gates not yet complete |
| Independent pending | Guided work done but fresh independent evidence missing |
| Live-tool pending | Required activity not performed due to tool/environment limitation; retain conceptual work separately |
| Remediation required | Incorrect output, failed gate, unresolved discrepancy or weak reasoning; diagnose and repeat safely |
| Lab complete | Individual rubric threshold and every mandatory gate satisfied, with independent reproduction and cleanup evidence |

Do not mark guided complete if a required guided activity is unexecuted; use the pending state and record which subset was verified. A lab is complete only when you can reproduce the underlying capability on a fresh fixture without following the guided answer. Evidence of a successful authoring test, a generated Markdown file or a previously prepared lab fixture is not evidence of your learning.

### 11.3 Final learner review

Before advancing to the corresponding projects, review each lab's rubric and your register. Explain one successful result and one representative failure per lab, reconstruct the reason for each status and resulting state, and identify which safety gate would stop an unauthorized request. Retain the relevant artifacts and compare every required evidence item with the owning file. Confirm all seven individual outcomes, unresolved live capabilities and remediation plans. This is lab-level readiness only; it does not replace the module-level knowledge and practical mastery assessment.

## 12. Downstream projects and module resources

Use the [project navigation guide](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) when available; read the acceptance contract before coding. Work in the original project order, with separate fresh fixtures. Reuse tested components and evidence deliberately, but reverify their behavior in the new project context. Do not present reuse as new independent mastery. These links are to scheduled curriculum paths; if a downstream file is not yet present, leave that work pending rather than inventing its requirements.

| Next project (original order) | Reuse from labs | Evidence to carry forward |
|---|---|---|
| [01 — Reproducible Engineering Workspace Bootstrap](../Projects/01-reproducible-engineering-workspace-bootstrap.md) | L01–04, L06–07 | Admission, physical paths, safe creation/refusal, environment baseline, input validation, regression and cleanup |
| [02 — Interactive Dataset File Organizer with Safe Bash](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) | L02, L03, L06, L07; Project 01 | Copy/link reasoning, preserved inputs, special-name validation, stream/status tests, checked resource lifecycle |
| [03 — Reliable Command-Line Job Runner with Logs and Exit Codes](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) | L03–07 | Streams, environment diagnosis, bounded jobs, CLI contract, failure propagation, tracing, cleanup and portability evidence |

After the appropriate labs and projects, use the planned module [overview](../README.md), [command cheat sheet](../command-cheat-sheet.md), [recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md), [practice questions](../practice-questions.md) and [mastery assessment](../mastery-assessment.md) for consolidation and final readiness. These files own their respective supporting and assessment content; they are not duplicated here.

### Start here

If you have not begun laboratory practice, create the register in section 6, review lessons 01–08 and complete the admission checks for [Lab 01 — Terminal Navigation and Help Scavenger Hunt](01-terminal-navigation-and-help-scavenger-hunt.md). Then proceed in the recommended order. Revisit unresolved requirements before marking completion. The objective is reliable independent execution, not the number of commands typed or files generated.
