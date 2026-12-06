# Linux Fundamentals and Command Line

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**File:** `README.md` (module root) · **Scheduled position:** 57/62 · **Version:** 1.0 — reviewed candidate

## 1. Module overview, objectives and how to use this guide

Start here before executing any command. This is the central orientation and navigation document for the module, not a replacement for the owning lessons, laboratories or projects. The intended outcome is independent, safe, version-aware use of the Linux command line and maintainable local Bash automation. A learner should be able to explain why a command behaves as it does, predict its effects, reproduce them on a small authorized fixture, detect failures and prove the resulting state. This is a foundation for AI engineering, not a production Linux administration qualification.

On successful completion, demonstrate that you can:

- identify the execution layers (terminal, shell, user-space utility, operating system) and select a trusted command using version-matched documentation;
- navigate and manipulate synthetic files without unintended writes, distinguish paths and filesystem objects, and independently verify bytes and metadata;
- reason about command lookup, expansion, quoting, streams, descriptor routing and command-specific exit statuses;
- diagnose environment inheritance, configuration differences and startup modes in isolated shells;
- manage bounded owned jobs and terminal sessions, edit a synthetic file and recover the terminal safely;
- implement a Bash CLI with validated arguments, control flow, functions, arrays and option handling;
- detect masked failures, use syntax checks, static analysis and bounded tracing, manage temporary resources and explain portability limits;
- independently implement three engineering projects, verify positive and negative behavior, document evidence and defend the engineering decisions.

Use this guide as a map: complete admission (section 3), follow the ordered theory and practical path (sections 4–7), implement the projects (section 8), consolidate with the supporting files (section 9), and apply the mastery gates (section 11). Revisit it at the end, with actual evidence links. A generated document, completed reading or copied output is not proof of competency.

## 2. Original module tree and structural boundaries

The tree below is the original curriculum inventory. It contains 43 theory files, seven practical labs plus a lab guide, three project specifications plus a project guide and acceptance criteria, and six root supporting files. Total: 43 + 8 + 5 + 6 = 62 Markdown files. The learner's scripts, notes and evidence are separate artifacts in authorized workspaces; they do not alter this tree. File identifiers and scheduled generation positions are distinct from study order and actual learner progress. Lesson 43 is intentionally inside SC06, before SC07 and SC08. Do not renumber it.

```text
01-Linux-Fundamentals-and-Command-Line/
├── SC01-Linux-Architecture-Environment-and-Command-Basics/
│   ├── 01-linux-distributions-kernel-user-space-and-shell.md
│   ├── 02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md
│   ├── 03-terminal-shell-console-and-tty.md
│   ├── 04-command-syntax-options-arguments-and-exit-status.md
│   ├── 05-help-man-info-apropos-whatis-and-command-help.md
│   └── 06-whoami-id-hostname-uname-and-os-release.md
├── SC02-Filesystem-Navigation-and-Safe-File-Operations/
│   ├── 07-pwd-ls-cd-and-directory-navigation.md
│   ├── 08-absolute-relative-paths-dot-dot-and-home.md
│   ├── 09-mkdir-rmdir-touch-and-mktemp.md
│   ├── 10-cp-mv-ln-and-safe-rm.md
│   ├── 11-cat-tac-less-more-head-and-tail.md
│   └── 12-file-stat-readlink-and-realpath.md
├── SC03-Command-Resolution-Expansion-and-Quoting/
│   ├── 13-which-type-command-whereis-and-path.md
│   ├── 14-shell-expansion-globbing-and-hidden-files.md
│   └── 15-single-double-quotes-escaping-and-whitespace.md
├── SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/
│   ├── 16-stdin-stdout-stderr-and-file-descriptors.md
│   ├── 17-redirection-append-here-documents-and-here-strings.md
│   ├── 18-pipes-tee-and-command-composition.md
│   └── 19-exit-status-and-command-chaining-and-or-semicolon.md
├── SC05-Shell-Environment-Configuration-and-Productivity/
│   ├── 20-shell-variables-export-env-printenv-and-unset.md
│   ├── 21-path-home-shell-and-locale-configuration.md
│   ├── 22-bash-startup-files-profile-bashrc-and-login-shells.md
│   ├── 23-history-reverse-search-tab-completion-and-aliases.md
│   └── 24-command-substitution-and-arithmetic-expansion.md
├── SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/
│   ├── 25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md
│   ├── 26-screen-and-tmux-session-management.md
│   ├── 27-date-cal-timezones-and-timestamps.md
│   ├── 28-printf-echo-read-and-terminal-input.md
│   ├── 29-clear-reset-stty-and-terminal-recovery.md
│   └── 43-terminal-text-editing-with-nano-and-vim.md
├── SC07-Bash-Scripting-Fundamentals-and-Control-Flow/
│   ├── 30-bash-scripts-shebang-execution-and-arguments.md
│   ├── 31-bash-parameters-positional-arguments-and-shift.md
│   ├── 32-bash-test-brackets-comparisons-and-exit-codes.md
│   ├── 33-bash-if-elif-else-and-case.md
│   ├── 34-bash-for-while-until-and-loop-control.md
│   ├── 35-bash-functions-local-variables-and-return-status.md
│   ├── 36-bash-indexed-and-associative-arrays.md
│   └── 37-bash-getopts-and-script-help.md
├── SC08-Reliable-Secure-and-Portable-Shell-Scripting/
│   ├── 38-bash-set-options-pipefail-and-error-handling.md
│   ├── 39-bash-trap-cleanup-and-temporary-files.md
│   ├── 40-bash-debugging-bash-n-bash-x-and-shellcheck.md
│   ├── 41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md
│   └── 42-portable-posix-shell-vs-bash-and-when-to-use-python.md
├── Labs/
│   ├── 01-terminal-navigation-and-help-scavenger-hunt.md
│   ├── 02-safe-file-operations-in-a-sandbox.md
│   ├── 03-stream-redirection-and-exit-status-experiments.md
│   ├── 04-environment-path-and-shell-startup-diagnosis.md
│   ├── 05-persistent-terminal-session-and-background-job-lab.md
│   ├── 06-bash-arguments-conditions-loops-and-functions-lab.md
│   ├── 07-shellcheck-debugging-and-cleanup-lab.md
│   └── README.md
├── Projects/
│   ├── 01-reproducible-engineering-workspace-bootstrap.md
│   ├── 02-interactive-dataset-file-organizer-with-safe-bash.md
│   ├── 03-reliable-command-line-job-runner-with-logs-and-exit-codes.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── command-cheat-sheet.md
├── command-recall-and-troubleshooting-drills.md
├── learning-notes.md
├── mastery-assessment.md
└── practice-questions.md
```

Use the relative file links in the rest of this guide. Some scheduled supporting files may not yet be delivered and earlier files may need to be restored from your curriculum copy. If a destination is missing, record a navigation blocker instead of substituting an unrelated resource or marking that material complete. The tree describes required paths, not an assertion that every file exists in the current environment.

## 3. Curriculum context, prerequisites and admission

### 3.1 Reuse the Computer & Digital Foundation stage

The parent discipline contains `01-Computer & Digital Foundation/` (Stage 0) and `02-Linux_Fundamentals/` (Stage 1). Reuse the earlier foundational knowledge rather than restarting the whole stage. The following upstream map gives the intended prerequisite contribution, not a claim that every upstream document has been verified. Retrieve your actual upstream learning records.

| Stage 0 module (original name) | Reuse in this module |
|---|---|
| `00-Stage-0-Overview/` | Safe workspace and mastery records. |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware vs software, OS and applications. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Text, bytes, encodings and numbers. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Boolean thinking; no circuit work. |
| `04-CPU-Organization-and-Instruction-Execution/` | CPU architecture and executable compatibility. |
| `05-Memory-Architecture-and-Hierarchy/` | Memory and caching awareness. |
| `06-Storage-Devices-and-Data-Persistence/` | Persistence and safe I/O. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Boot context; no firmware changes. |
| `16-GPU-and-AI-Accelerator-Architecture/` | Accelerator awareness; no GPU needed. |
| `08-Operating-Systems-and-Process-Management/` | Kernel/user space, process lifecycle, scheduling. |
| `09-Operating-System-Memory-Management/` | Resource limits and memory awareness. |
| `10-Filesystems-Files-and-Data-Formats/` | Files, paths, metadata, persistence and integrity. |
| `12-Programs-Languages-and-Runtime-Foundations/` | Interpreters, execution, errors. |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Guest/host boundaries and isolation. |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Local vs remote; networking deferred. |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, data rights and recovery. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Basic terminal, files, help and streams; deepen through deliberate practice. |
| `18-Developer-Workstation-and-Programming-Readiness/` | Workspace and tool inventory. |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Evidence-first diagnosis. |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Retrieve exit and remediation evidence. |

For entry, explain in your own words the distinction between hardware, kernel, user program and interpreter; process and file; absolute and relative path; persistent and temporary state; host and guest; authorized and privileged operations. Interpret a short Boolean condition and distinguish a text byte count from a character count. Demonstrate safe documentation lookup and a recovery plan. If you cannot do so, revisit the relevant Stage 0 owner and produce a fresh example before attempting dependent practical work.

### 3.2 Stage 1 overview entry map

Use the nine existing overview entries before live admission. They own the stage-wide planning and safety policy. These paths are relative to the module root and are intended for the full discipline repository.

| Overview file | Entry action |
|---|---|
| [learning-plan.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md) | Plan the stage and learning order. |
| [prerequisites-and-linux-lab-setup.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) | Verify prerequisites and lab admission. |
| [stage-0-to-stage-1-transition.md](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) | Retrieve upstream readiness and remediation evidence. |
| [command-reference-and-installation-matrix.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) | Record command provider, version and installation availability. |
| [official-linux-reference-and-documentation-register.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) | Find authoritative version-matched documentation. |
| [safe-command-execution-policy.md](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) | Apply the governing safe-command policy. |
| [progress-tracker-and-mastery-gates.md](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) | Record actual progress, gates and blockers. |
| [role-wise-linux-skill-map.md](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) | Map verified skills to downstream roles. |
| [README.md](../00-Stage-1-Overview/README.md) | Orient yourself to the stage and its scope. |

Do not infer the exact upstream safety-class policy from this README. Retrieve and follow it; the roadmap permits the admitted A/B exercises, defers C/D system-changing activities, and requires separate approval for installation. Where stricter owning instructions apply, they take precedence. If the upstream policy or authorization is unavailable, do documentation-only preparation until resolved.

### 3.3 Readiness checks before live work

| Check | Evidence | Stop or remediation |
|---|---|---|
| Host versus guest | Identify which environment will receive commands and where files reside | Resolve ambiguous host mounts or interpreter first |
| Ordinary user | Locally verify effective UID is not zero | Do not use root or sudo to bypass the gate |
| Command discovery | Identify Bash and trusted utility paths and installed versions | Stop on untrusted or missing mandatory tools |
| Storage boundary | Approved physical Linux home, owned private parent, no shared mount or symlink escape | Use a compatible authorized workspace |
| Recovery | Known synthetic fixtures, bounded actions, exact cleanup and approved recovery method | Do not proceed if ownership or rollback is uncertain |
| Resources | Available CPU, memory, disk, terminal and tool capabilities recorded | Reduce exercise size or use a documented fallback |
| Evidence privacy | Redaction plan for identities, paths, logs and traces | No secrets or full real environment/history in evidence |

## 4. Learning sequence and planning

The study order follows the roadmap. Read the module README first even though its scheduled authoring position is 57. Consult the lab and project navigation guides before their practical phases. The schedule is not a mandate to complete every activity in a single sitting.

| Learning block | Recommended order | Broad roadmap hours | Checkpoint |
|---|---|---:|---|
| Admission + SC01 | 01–06; prepare L01 | 4–6 | Admitted environment and help lookup |
| SC02 | 07–12; complete L01; prepare L02 | 6–9 | Correct location and safe file operations |
| SC03 | 13–15; complete L02 | 4–6 | Literal argument boundaries |
| SC04 | 16–19; L03 initial activities | 5–8 | Separate streams and statuses |
| SC05 | 20–24; L04 | 5–8 | Isolated configuration diagnosis |
| SC06 | 25–29, then 43; L05 | 5–8 | Bounded jobs, sessions and editing |
| SC07 | 30–37; L06 | 8–12 | Validated script interface |
| SC08 | 38–42; revisit L03; L07 | 7–11 | Reliable failure and cleanup |
| Integration | P01–P03; revision and mastery | 12–20 | Independent project and exit review |
| Total | Original broad planning estimate | 56–88 | All applicable gates |

The broad estimate is inherited from the roadmap, not a time limit or a revised sum of later detailed specifications. The laboratory guide estimates 1,080–1,645 minutes (18h–27h25m) of active lab work; the project guide estimates 985–1,580 minutes (16h25m–26h20m) of active project work. The latter exceeds the roadmap's 12–20-hour integration range even before additional module revision. This is a planning discrepancy, not a reason to shorten acceptance work. Use the detailed owner estimates for practical scheduling and the roadmap for broad progression; do not add them to the 56–88 hours as if the roadmap excluded practical work. No reconciled total for theory-only work, preparation and assessment is specified. Adjust after actual practice, environment setup and remediation.

### 4.1 Learning method for each theory file

1. Read the objectives, prerequisites and concepts. Explain the problem solved and the mechanism in your own words.
2. Predict the exact command, arguments, interpreter, data flow, status and intended state changes before running a guided example.
3. Consult installed help/man/Info as appropriate and record the provider and relevant version. Compare a version-matched manual when local documentation is absent.
4. Execute only the bounded example in the owning admitted environment. Read its expected results but label them expected, not observed.
5. Capture actual status immediately, separate relevant streams and independently compare the expected result and protected state.
6. Explain any discrepancy. Change one input at a time, reproduce a negative case and record the correction. Do not copy the guide's result as your own.
7. Complete the independent task with a fresh fixture and without the supplied solution. Explain the result and limitations; route unresolved gaps to their owner.

Early supervised recipes can use basic quoting, printf, variable references and conditional guards before their formal lessons. Understand enough to execute safely; revisit the actual mechanism at its designated lesson. Do not advance with unremediated safety gaps. A mentor may permit an unaffected activity to proceed when another tool is blocked, but blocked evidence stays pending.

## 5. Theoretical lesson navigation — all eight subcategories

Every row links to the owning lesson and summarizes its intended contribution. Use the actual lesson for examples, technical depth, exercises and verification. The summaries do not establish that a lesson has been read or tested by the learner.

### 5.1 SC01 — Linux Architecture, Environment and Command Basics

**Purpose:** Understand how commands reach the operating system and admit the environment.

| Lesson | Purpose |
|---|---|
| [01-linux-distributions-kernel-user-space-and-shell.md](SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md) | Distinguish distribution, kernel, user space and shell; explain the execution stack. |
| [02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md](SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Choose and admit a local Linux VM, WSL or approved equivalent; create a private synthetic workspace. |
| [03-terminal-shell-console-and-tty.md](SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Distinguish terminal emulator, console, TTY and shell; recognize interactive execution. |
| [04-command-syntax-options-arguments-and-exit-status.md](SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Separate command, options and operands; predict command-specific statuses. |
| [05-help-man-info-apropos-whatis-and-command-help.md](SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Select builtin help, manual sections, Info and keyword discovery; document installed behavior. |
| [06-whoami-id-hostname-uname-and-os-release.md](SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Identify account, group, host and OS/kernel facts without disclosing real identifiers. |

**Checkpoint:** Explain the execution stack; identify trusted tools and demonstrate documentation lookup.

### 5.2 SC02 — Filesystem Navigation and Safe File Operations

**Purpose:** Operate on authorized synthetic filesystem objects with known effects.

| Lesson | Purpose |
|---|---|
| [07-pwd-ls-cd-and-directory-navigation.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Navigate and inspect directories; verify physical working directory before writes. |
| [08-absolute-relative-paths-dot-dot-and-home.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Resolve absolute and relative paths, dot, parent and home; detect ambiguous location. |
| [09-mkdir-rmdir-touch-and-mktemp.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Create exact directories, empty files and unique temporary resources; remove empty directories safely. |
| [10-cp-mv-ln-and-safe-rm.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Copy, move, link and remove authorized files; prevent overwrites and verify identities. |
| [11-cat-tac-less-more-head-and-tail.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md) | Choose bounded text viewers and paging; avoid uncontrolled or unknown binary output. |
| [12-file-stat-readlink-and-realpath.md](SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | Inspect file types, metadata, symlink targets and canonical paths; distinguish path from object. |

**Checkpoint:** Prove navigation, copy/link identity, preservation and scoped cleanup.

### 5.3 SC03 — Command Resolution, Expansion and Quoting

**Purpose:** Predict the actual command and argument vector rather than trusting visual appearance.

| Lesson | Purpose |
|---|---|
| [13-which-type-command-whereis-and-path.md](SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Resolve commands, builtins and external executables; diagnose PATH and lookup differences. |
| [14-shell-expansion-globbing-and-hidden-files.md](SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Predict expansions, unmatched globs and hidden-file behavior before executing. |
| [15-single-double-quotes-escaping-and-whitespace.md](SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve argument boundaries using quoting and escaping; avoid unintended splitting. |

**Checkpoint:** Explain command selection and preserve spaces, leading hyphens and literal wildcard names.

### 5.4 SC04 — Standard Streams, Redirection, Pipes and Command Chaining

**Purpose:** Compose commands while treating data flow and status flow separately.

| Lesson | Purpose |
|---|---|
| [16-stdin-stdout-stderr-and-file-descriptors.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Map stdin, stdout, stderr and descriptors; distinguish data from completion status. |
| [17-redirection-append-here-documents-and-here-strings.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Route streams, append or truncate deliberately; reason about descriptor duplication and here input. |
| [18-pipes-tee-and-command-composition.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | Compose bounded pipelines and tee; verify data flow and component failures. |
| [19-exit-status-and-command-chaining-and-or-semicolon.md](SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Capture status immediately; reason about conditional and sequential command execution. |

**Checkpoint:** Draw descriptor mappings; reproduce masked pipeline failure and guarded writes.

### 5.5 SC05 — Shell Environment, Configuration and Productivity

**Purpose:** Explain reproducible environments and diagnose configuration drift.

| Lesson | Purpose |
|---|---|
| [20-shell-variables-export-env-printenv-and-unset.md](SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Distinguish shell-local and exported variables; test inheritance and removal. |
| [21-path-home-shell-and-locale-configuration.md](SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | Diagnose PATH, HOME, SHELL and locale differences without changing real configuration. |
| [22-bash-startup-files-profile-bashrc-and-login-shells.md](SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | Classify shell modes and startup files; investigate with synthetic profiles. |
| [23-history-reverse-search-tab-completion-and-aliases.md](SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md) | Use history, completion and aliases responsibly; keep secrets out of shell records. |
| [24-command-substitution-and-arithmetic-expansion.md](SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture command output and status; reason about arithmetic expansion and integer constraints. |

**Checkpoint:** Compare isolated child shells; verify original shell state remains unchanged.

### 5.6 SC06 — Job Control, Terminal Sessions and Interactive Utilities

**Purpose:** Control owned jobs, persist terminal sessions and edit synthetic notes.

| Lesson | Purpose |
|---|---|
| [25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | Identify and manage owned foreground/background jobs; collect status and understand hangup limits. |
| [26-screen-and-tmux-session-management.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) | Create, detach, reattach and close an owned Screen or tmux session; distinguish session from host survival. |
| [27-date-cal-timezones-and-timestamps.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) | Record UTC events and distinguish wall-clock formatting from elapsed-time guarantees. |
| [28-printf-echo-read-and-terminal-input.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Use fixed printf formats and literal read input; distinguish echo implementation behavior. |
| [29-clear-reset-stty-and-terminal-recovery.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) | Inspect terminal settings and recover a dedicated terminal without affecting unrelated sessions. |
| [43-terminal-text-editing-with-nano-and-vim.md](SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Edit and save synthetic text in Nano or Vim; verify saved bytes and distinguish editor modes. |

**Checkpoint:** Show live bounded job transitions, session continuity, terminal recovery and saved bytes.

### 5.7 SC07 — Bash Scripting Fundamentals and Control Flow

**Purpose:** Convert a precise CLI contract into readable, bounded Bash logic.

| Lesson | Purpose |
|---|---|
| [30-bash-scripts-shebang-execution-and-arguments.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md) | Choose an interpreter and invocation method; build a small script contract. |
| [31-bash-parameters-positional-arguments-and-shift.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md) | Validate positional parameters, preserve quoted arguments and consume them with shift. |
| [32-bash-test-brackets-comparisons-and-exit-codes.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md) | Use file predicates and appropriate string/integer comparisons; interpret test statuses. |
| [33-bash-if-elif-else-and-case.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md) | Use if/elif/else and case to implement explicit branching and validation. |
| [34-bash-for-while-until-and-loop-control.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md) | Write bounded for, while and until loops; reason about loop exits. |
| [35-bash-functions-local-variables-and-return-status.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md) | Separate function arguments, local scope, stdout and return status. |
| [36-bash-indexed-and-associative-arrays.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md) | Preserve indexed/associative array elements and iteration boundaries; check Bash compatibility. |
| [37-bash-getopts-and-script-help.md](SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md) | Implement help and short-option processing using getopts, OPTIND and OPTARG. |

**Checkpoint:** Build a small validated CLI with arguments, branches, loops, functions, arrays and options.

### 5.8 SC08 — Reliable, Secure and Portable Shell Scripting

**Purpose:** Make failures observable, clean up owned resources and define interpreter boundaries.

| Lesson | Purpose |
|---|---|
| [38-bash-set-options-pipefail-and-error-handling.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md) | Detect and propagate errors explicitly; understand set options and pipefail limitations. |
| [39-bash-trap-cleanup-and-temporary-files.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) | Acquire and track owned temporary resources; implement checked trap cleanup and status policy. |
| [40-bash-debugging-bash-n-bash-x-and-shellcheck.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md) | Distinguish syntax checks, static analysis, traces and functional testing. |
| [41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md) | Treat untrusted input as data; validate exact paths and avoid eval or dynamic command construction. |
| [42-portable-posix-shell-vs-bash-and-when-to-use-python.md](SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md) | Compare a portable shell subset with Bash; decide when a more suitable language is warranted. |

**Checkpoint:** Diagnose a broken runner, verify explicit status handling, static analysis and portable subset.

## 6. Computing environments, tools and safe-command execution

### 6.1 Choose an admitted local Linux environment

| Environment | Appropriate use | Required limitation check |
|---|---|---|
| Ubuntu LTS guest VM | Preferred broad Linux practice with an interactive terminal and disposable recovery | Check host capacity, supported release, virtualization and snapshot policy; avoid host shares |
| Ubuntu on WSL 2 | Windows learner using a Linux shell | Work in the authorized Linux filesystem, not Windows drive mounts; shutdown can stop sessions |
| Native Linux | Authorized ordinary-user practice | Private directory is not an isolation boundary; no system changes |
| Approved container/restricted lab | Small noninteractive examples and compatible utilities | Controlling TTY, manuals, editors or multiplexers may be absent; no privileged container or host mounts |
| Documentation-only | Preparation when a runtime or required utility is absent | Mark every affected live gate pending; no fabricated terminal transcript |

No GPU, cloud subscription or paid server is required. Read lesson 02 for setup and the upstream stage admission rules before installing anything. Installation, OS configuration, package changes and host virtualization changes require separate approval and a recovery plan. Use official distribution/publisher instructions and supported versions; do not pipe downloaded scripts into a shell. Distinguish Windows-side PowerShell administration from Linux Bash. Check actual filesystem permission/link behavior rather than assuming a host mount is compatible.

### 6.2 Tool families and evidence requirements

| Tool family | Examples and purpose | Missing capability |
|---|---|---|
| Bash and POSIX sh | Bash 5.x for intended scripts; compatible sh for portable subset | Record actual interpreter; don't run Bash-only syntax under arbitrary sh |
| GNU Coreutils | File/navigation, metadata, temporary creation, date, streams, checksums | Inspect provider and supported options; don't assume BSD/BusyBox equivalence |
| Documentation | Bash help, man, apropos, whatis, Info | Version-matched documentation can support reasoning; mandatory live lookup remains pending |
| Text viewing and file identification | less, more, file, bounded text viewers | Use known text and supported fallback only as owner permits |
| Process and terminal | ps, jobs, bg, fg, wait, nohup, disown, stty, clear, reset | Require interactive capability where applicable; no unrelated process manipulation |
| Sessions | tmux or GNU Screen | One supported live multiplexer as L05 requires; paper trace alone is not completion |
| Editors | Nano or Vim | One supported live editor as required; verify saved bytes |
| Diagnostic and comparison | cmp, diff, Bash syntax/trace, ShellCheck | Parser and runtime tests are not substitutes for required actual static analysis |
| Utility/provider variation | which, whereis, hostname, locale, cal | Record installed provider and availability; choose approved equivalent only |

The exact per-activity tool list and setup are in the owner files. Inventory command availability with `command -v`, builtin/external classification with `type`, and version flags only when documented for that tool. Record environment kind, actual Bash version, installed utilities and locale. Do not paste the complete environment or shell history. `SHELL` is not proof of the current interpreter. No new executable setup recipe is supplied here; use lesson 02 and the owning lab/project setup rather than mixing recipes from different files.

### 6.3 Shared safety checklist

| Before an operation | Required behavior |
|---|---|
| Authorization | Use an approved ordinary-user Linux environment; no privilege escalation to force success |
| Target | Check exact physical workspace, intended operands, object types and ownership |
| Expansion | Predict argument boundaries; quote data; use end-of-options delimiters only where supported |
| Write scope | Use only named synthetic fixtures in a fresh private directory; avoid real data, host shares and system settings |
| Collisions | Refuse unexpected existing objects, including dangling symlinks; do not silently overwrite or adopt them |
| Read scope | Use finite known text; avoid printing unknown binary or sensitive files into the terminal |
| Execution | Review code first; no eval of untrusted data, arbitrary commands or unreviewed downloads |
| Failure | Stop the dependent action; capture diagnostic and status; inspect actual state before retry |
| Recovery | Release only exact owned files, directories, jobs and sessions; no wildcard/recursive deletion exercises |
| Resource budget | Bound inputs, loops, runtime and retained artifacts; do not stress test or deliberately exhaust storage |

Use the owning setup, restrictive `umask` and exact file names. A quoted or canonical path is not proof of authorization; a private directory is not a security sandbox against hostile concurrent processes. Protect originals with independent baselines, preserve useful failure evidence and report retained resources instead of deleting unknown state. Don't edit real shell startup files or expose real environment variables, credentials, identities or command history. Tracing is restricted to synthetic material. A failed setup is not authorization to select a fallback directory. No real production activity is needed.

### 6.4 Learning flow when a command fails

```text
Expected result known?
  no  -> read owning lesson and define an independent expectation
  yes -> check admitted interpreter, command resolution and physical path
         -> inspect argument boundaries, streams and immediate status
         -> inspect intended output and protected state
         -> identify the smallest reproducible cause
         -> correct in a fresh authorized fixture
         -> re-run negative and positive cases; retain evidence
         -> stop and record a blocker if safety or ownership is uncertain
```

Syntax success, a zero exit code, a clean-looking trace and correct output bytes each answer different questions. None establishes complete correctness by itself. Inspect the relevant status, both streams, resulting state and cleanup. ShellCheck helps diagnose code; it is not an execution or security certification. Review failure behavior as carefully as success.

## 7. Practical laboratories — seven exercises and guide

Begin with the [laboratory navigation guide](Labs/README.md). Complete the owning prerequisites before the guided exercise; then attempt the independent section without the solution. Record predicted and observed outcomes, protected-state verification and recovery. The individual lab owns the fixture, time limits and acceptance criteria.

| Lab | Owning theory | Required practical contribution |
|---|---|---|
| [L01 — terminal navigation and help scavenger hunt](Labs/01-terminal-navigation-and-help-scavenger-hunt.md) | 01–08; supporting 13 | Navigation trace, help/documentation scavenger hunt, reference card and status predictions. |
| [L02 — safe file operations in a sandbox](Labs/02-safe-file-operations-in-a-sandbox.md) | 07–15 | Safe creation/copy/move/link/removal, declined overwrite, metadata and byte preservation. |
| [L03 — stream redirection and exit status experiments](Labs/03-stream-redirection-and-exit-status-experiments.md) | 16–19; revisit 38 | Separate streams, redirection order, append/truncate, pipeline masking and guarded writes. |
| [L04 — environment path and shell startup diagnosis](Labs/04-environment-path-and-shell-startup-diagnosis.md) | 13, 20–24 | Inheritance, PATH conflicts, startup-mode reasoning, locale and parent-state preservation. |
| [L05 — persistent terminal session and background job lab](Labs/05-persistent-terminal-session-and-background-job-lab.md) | 25–29, 43 | Live job control, bounded nohup, detach/reattach, timestamps, terminal settings and saved note. |
| [L06 — bash arguments conditions loops and functions lab](Labs/06-bash-arguments-conditions-loops-and-functions-lab.md) | 15, 30–37; supporting 43 | Validated first-line preview CLI with option parsing, functions, arrays, loops and independent tests. |
| [L07 — shellcheck debugging and cleanup lab](Labs/07-shellcheck-debugging-and-cleanup-lab.md) | 38–42; L03 and L06 | Original and corrected runner, syntax/trace/static analysis, failure injection, cleanup and portability. |

Each lab has an individual 100-point rubric and suggested threshold of 85/100, plus mandatory gates. Apply the owning rubric; do not average across labs or trade a safety failure for another score. The learner must demonstrate the applicable live capabilities, independent reproduction and cleanup. L03's pipefail extension is revisited after lesson 38. L05 requires actual interactive session continuity using an approved installed multiplexer and a saved note using an approved editor. L07 requires actual ShellCheck evidence. Reading documentation can prepare a blocked learner but cannot clear those live gates. See the lab guide for per-lab evidence, exact dependencies, timing and remediation.

## 8. Engineering projects — integration and acceptance

Read [Projects/README.md](Projects/README.md) and [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) before implementation. These guide the work and common assessment; they are not additional engineering projects. Complete the three scripts independently, using fresh private fixtures rather than operating on a preceding project's submission.

| Project | Theory and lab requirements | Required outcome | Mandatory groups |
|---|---|---|---:|
| [P01 — reproducible engineering workspace bootstrap](Projects/01-reproducible-engineering-workspace-bootstrap.md) | 07–15, 20–24, 30–42; L01–04, L06–07 | Verified workspace layout, deterministic manifest, exclusive creation and repeat refusal. | 28 |
| [P02 — interactive dataset file organizer with safe bash](Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) | 07–19, 28, 30–42; L02, L03, L06, L07; P01 required | Interactive copy-only plan, write-free preview/cancel, literal confirmation and verified copies. | 32 |
| [P03 — reliable command line job runner with logs and exit codes](Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) | 16–42; L03–07; P01/P02 recommended | Fixed bounded workloads, unique run directories, separate streams, checked records and cleanup. | 34 |
| Total | Three independent implementations | Required subcases remain governed by owner | 94 |

| Interface | P01 bootstrap | P02 organizer | P03 runner |
|---|---|---|---|
| Script | `bootstrap.sh` | `organize.sh` | `runner.sh` |
| Configuration | `BOOTSTRAP_PARENT` | `ORGANIZER_WORKSPACE` | `RUNNER_WORKSPACE` |
| Help | `--help` | `-h` | `-h` |
| Main modes | Workspace name | `-p`, `-a` | `ok`, `fail` |
| Repeat policy | Refuse existing root | Refuse existing destination | New run directory |
| Status 0 | Help or verified creation | Help or verified apply | Help or recorded successful job |
| Status 1 | Operational failure | Operational failure | Runner failure |
| Status 2 | Invalid usage | Invalid usage/selection | Invalid usage |
| Status 3 | Not defined | Preview/cancellation/EOF | Not defined |
| Status 7 | Not defined | Not defined | Recorded deliberately failing job |

These statuses describe project contracts, not universal Linux conventions. P02 limits the selection to 20 distinct files of at most 1 MiB each; this bounds selected payload to 20 MiB, not total disk usage. P03 preserves actual job status when the runner completes successfully; a separate operational runner failure returns 1 and records known job status if available. Never treat all nonzero results as incorrect tests. Assess each result against its explicit oracle.

For each project, independently produce the script, README, architecture decision and diagram, test plan, actual test results, sanitized environment inventory and evidence package. Include required independent extension/technical defense from the owner. Reconcile the original 28 + 32 + 34 = 94 acceptance groups including all required subcases. The shared proposed rubric is ten dimensions, 0–2 points each, with at least 16/20, correctness and safety both at 2, all mandatory cases/gates and no hard veto. The owner assessment defines the applicable live-tool requirements; for example P03 requires actual ShellCheck and P02 live interactive behavior. Do not replace required execution with a document. The full common framework supplies exact scoring anchors, hard vetoes, case registers and remediation; use it, not a shorter summary as a substitute.

## 9. Root supporting documents and independent revision

These six files serve distinct purposes. Use them alongside the owning theory and evidence. The links are the original names, even when the scheduled files are not yet available.

| File | Purpose and when to use |
|---|---|
| [README.md](README.md) | This central orientation: scope, tree, progression, admission, checkpoints, all file purposes and final handoff. Read first and revisit at exit. |
| [command-cheat-sheet.md](command-cheat-sheet.md) | Version-aware recall of commands, syntax, safe examples, limitations and status behavior. Build familiarity as you study; verify against installed help before using an unfamiliar flag. |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | Practice retrieval and diagnosis using fresh authorized cases, hypotheses, negative tests and verified recovery. Use next day, then suggested 3- and 7-day review, adapted to actual gaps. |
| [learning-notes.md](learning-notes.md) | Maintain your own concept explanations, predictions, diagrams, version information, actual observations, errors, fixes and downstream lessons. Keep failed attempts. |
| [mastery-assessment.md](mastery-assessment.md) | The module-level knowledge, practical, scripting, troubleshooting and safety gates. Use for final independent assessment and reassessment. |
| [practice-questions.md](practice-questions.md) | Progressive conceptual, syntax, reasoning, debugging, security and integrated exercises. Attempt closed-book before checking any separately provided explanations. |

The roadmap proposes the above uses; the detailed scheduled supporting files govern their exact implementation when delivered. Do not invent a question bank, final exam rubric or answer key to replace a missing owner. Do not let a later supporting document silently weaken a mandatory lab or project gate.

## 10. Progress register, evidence and targeted revision

### 10.1 Evidence labels

| Label | Meaning |
|---|---|
| Documented expected | Behavior derived from version-matched documentation or a written contract; not an observation |
| Illustrative | Explanatory sample, diagram or hypothetical output |
| Simulated | Deliberate controlled representation or fault injection; specify whether actual execution occurred |
| Observed (authoring environment) | Historical authoring verification in another environment; not learner evidence |
| Observed (learner lab) | Actual authorized execution with recorded environment, status and verified state |

Retain sanitized inputs, exact command or candidate version, prediction, actual streams/status, independent comparisons, interpretation, protected state, cleanup, reviewer identity (self or actual reviewer) and remaining limitations. Store sensitive originals only if explicitly authorized; shared evidence must omit real secrets, identities and unrelated logs. No complete real environment dump. A self-review is not an independent human review; an independent oracle is separate from the candidate code. Avoid labeling a blocked command, documented fallback or guessed result as observed. Preserve failures and corrections rather than replacing history with a success-only transcript.

### 10.2 Learner register (blank template)

Use one row per actual lesson or case; expand this template using the 43 lesson links, seven labs, three projects and revision resources. The aggregate register is for navigation, not a substitute for individual evidence.

| Block | Required material | State | Evidence / blocker / next revision |
|---|---|---|---|
| SC01 | 01, 02, 03, 04, 05, 06 | Not recorded | — |
| SC02 | 07, 08, 09, 10, 11, 12 | Not recorded | — |
| SC03 | 13, 14, 15 | Not recorded | — |
| SC04 | 16, 17, 18, 19 | Not recorded | — |
| SC05 | 20, 21, 22, 23, 24 | Not recorded | — |
| SC06 | 25, 26, 27, 28, 29, 43 | Not recorded | — |
| SC07 | 30, 31, 32, 33, 34, 35, 36, 37 | Not recorded | — |
| SC08 | 38, 39, 40, 41, 42 | Not recorded | — |
| Labs | L01–L07 | Not recorded | — |
| Projects | P01–P03, all 94 groups/subcases | Not recorded | — |
| Revision and mastery | Root supporting documents and live exit gates | Not recorded | — |

| Record field | Learner entry |
|---|---|
| Lesson/lab/project and case ID | |
| Attempt date and version/digest | |
| Authorized environment, tool/provider versions | |
| Exact synthetic fixture and expected behavior | |
| Observed stdout, stderr, status and state | |
| Independent comparison and safety evidence | |
| Explanation and root cause (if any) | |
| Recovery/cleanup and protected-state check | |
| Reviewer and verdict | |
| Next independent task or remediation | |

Suggested learner states: not started, reading, guided practice, independent pending, live-tool pending, remediation required, verified within scope. A file-generation count or reading count is not a mastery count. Record separate case-group and actual subcase results. Return to the relevant owning guide for completion criteria.

### 10.3 Targeted remediation

| Symptom | Owning route |
|---|---|
| Cannot explain command resolution or quote an operand | SC03; repeat L02 with different special filenames |
| Output looks correct but status is wrong | SC04, SC08; L03 and L07 |
| Interactive and automated environments differ | SC05; L04 isolated shell diagnosis |
| Cannot reconnect to or safely release owned job/session | SC06; L05 in an admitted interactive environment |
| CLI accepts invalid operands or loses array elements | SC07; L06 with fresh negative cases |
| Scratch state remains or a failure is hidden | SC08; L07, then applicable project recovery cases |
| Project result not reproducible | Project acceptance criteria, exact fixture and regression suite |

Identify the weakest mechanism; read the relevant owner/manual, explain it, reproduce a tiny controlled case, correct the negative test, run an independent variant and update the evidence register. Retry the failed gate without discarding prior evidence. A missing tool is an environmental blocker, not automatically a knowledge deficit. Resolve it in an approved environment or record the pending live requirement. Never use a remediation shortcut to bypass safety or independent work.

## 11. Module-level mastery and progression gates

The roadmap proposes three complementary gates. The separately scheduled [mastery assessment](mastery-assessment.md) will own exact assessment tasks and conditions. The following thresholds are the roadmap's proposed policy, not a new certification or a replacement for that file.

| Gate | Proposed requirement | Required evidence |
|---|---|---|
| Knowledge | At least 20 selected questions across all eight subcategories; target at least 80%; all safety-critical answers correct | Independent explanation and one execution/stream diagram; actual answers and score |
| Independent practical | Fresh authorized fixture; no copied complete solution | Navigation/help; safe file operations with space and dash names; separate streams and chaining; environment lookup; bounded owned job/session; edited file; script with arguments, condition, loop and function; negative test and injected bug diagnosis; verification and cleanup |
| Projects | All three project-specific acceptance matrices and common rubric | Verified success and failure, no unexpected modifications, environment and tool evidence, independent implementation and defense |

In addition, complete the seven laboratory owner requirements (each suggested 85/100 with mandatory gates); do not use a project result to waive an unverified required lab. A perfect numerical score is insufficient when safety-critical understanding or required live evidence is missing. No averaging of project scores across projects to clear a deficient project. The module-level knowledge target is distinct from the lab thresholds and project thresholds. At 20 questions, 80% is 16 correct; if more questions are selected apply the percentage to the actual denominator and require all safety-critical answers. Record actual results and the assessment conditions, not just a tick mark.

### Final exit checklist

- [ ] Stage admission and prerequisite evidence established; gaps remediated.
- [ ] All 43 theoretical topics understood and independently explained at their applicable checkpoints.
- [ ] All seven laboratories completed under their owner contracts, including live documentation, session, editing and analyzer gates as applicable.
- [ ] All three projects independently implemented, 94 case groups and required subcases verified, mandatory gates and rubric thresholds met.
- [ ] Supporting documents used for retrieval, independent practice, notes and revision.
- [ ] Actual module mastery assessment completed; knowledge, practical and project gates satisfied.
- [ ] No unresolved safety issue, unauthorized action, unexpected write, fabricated evidence or missing mandatory live evidence.
- [ ] Evidence package sanitized, reproducible and reconciled; remaining limitations accurately documented.
- [ ] Handoff reviewed before advancing to the next Linux module.

If an assessment file or required upstream rule is unavailable, mark that part pending. Do not declare full module mastery from this README. Learning readiness and authoring freeze are separate: a reviewed curriculum candidate can still have unresolved authoring checks, while learner mastery always requires actual learner evidence. A missing mandatory gate blocks progression as defined by the stage policy; unaffected preparatory learning may be allowed without marking the module complete.

## 12. Subsequent Linux modules and industry application

Reuse the evidence and competencies from this module; do not repeat the full curriculum or prematurely perform privileged administration.

| Original module | Dependency and scope boundary |
|---|---|
| `00-Stage-1-Overview/` | Admission and evidence; prerequisite to live lab. |
| `01-Linux-Fundamentals-and-Command-Line/` | This roadmap; file navigation, shell semantics, Bash. |
| `02-Linux-Filesystem-and-System-Administration/` | Reuse path/link and status skills; teach permissions, mounts, packages, services, scheduling, backups, recovery and security there. |
| `03-Linux-Text-and-Data-Processing/` | Reuse streams, quoting and loops; defer regex, grep/sed/awk, structured data and scalable pipelines to that module. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Reuse session and environment skills; defer SSH, TLS, networking, remote access and firewall changes. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Reuse statuses, jobs, logs and evidence; defer process metrics, tracing, resource pressure and GPU diagnosis. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Reuse all verified lab/project artifacts for integrated assessment, not a substitute for it. |

The next owner is `02-Linux-Filesystem-and-System-Administration/`, after applicable entry and module-exit review. Carry your file-operation tests, metadata reasoning, command inventory, safety and recovery records, and validated script patterns. Mounts, system services, package management, scheduling and administration belong there. Later text/data processing owns regex and structured pipelines; networking owns SSH and firewalls; performance owns deeper metrics and accelerator diagnostics. The integrated capstone reuses your verified artifacts rather than replacing them. Use the actual downstream prerequisites before starting a live task.

| Role or discipline | Reusable evidence | Later depth (not taught here) |
|---|---|---|
| Python/software/backend | CLI contract, interpreter and environment record, test cases | Python application design, APIs and distributed systems |
| Data engineering | Protected input copies, exact manifests, bounded stream processing | Structured formats, scalable pipelines and orchestration |
| DevOps/SRE/platform | Explicit failure statuses, trace logs, reproducible workspace and recovery | CI/CD, service supervision, infrastructure automation and incident response |
| ML/MLOps/AI infrastructure | Bounded job runner, unique run directory and environment inventory | Training, serving, accelerator profiling and cost governance |
| Cloud/full-stack/solution delivery | Safe configuration, reproducible demos and evidence package | IAM, deployments, networking, service integration and acceptance |

The curriculum also includes AI product/business, portfolio and agentic workflow material. Reuse traceable requirements, reproducible evidence, cost awareness and honest scope reporting, rather than claiming that this module teaches those disciplines. The goal at this point is reliable local command-line engineering, not production readiness across the entire AI stack.

Return to the exit checklist once all supporting files and independent artifacts are available. Advance only after the applicable gates are reviewed. Keep this README as the navigation index and use its owning references for detailed technical work.
