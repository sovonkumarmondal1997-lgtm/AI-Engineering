# Projects — Linux Fundamentals and Command Line

> Computer Fundamentals · Linux Fundamentals · Linux Fundamentals and Command Line  
> Navigation and engineering implementation guide · `Projects/README.md` · Scheduled position 55/62  
> Use this guide with the three individual project specifications and the common acceptance contract. It is not a fourth project, a completed solution, or a record of your personal mastery.

## 1. Purpose, scope and intended engineering capabilities

The projects integrate the Linux command line and Bash fundamentals into small, local engineering utilities. They progress from creating a predictable workspace, to safely preparing selected synthetic dataset files, to executing a known job with verifiable logs. The emphasis is not the number of commands memorized: it is the ability to turn a bounded problem into a contract, implement the contract independently, detect failures, prove that the correct state exists, and explain the decisions behind the result.

A reproducible workspace gives an engineer a common local layout. A dataset organizer makes a controlled copy of approved input data without modifying the original. A job runner separates workload output, diagnostic messages, job status and recording status. In each case the implementation is small enough to inspect, test and defend without relying on generated code or external infrastructure. These are foundations for future software, AI, ML and data engineering assignments, not a model-training system, data platform, package manager, security sandbox or production scheduler.

By the end of this project sequence, independently demonstrate that you can:

- convert an engineering problem into explicit functional and non-functional requirements, including inputs, outputs, exit codes and scope boundaries;
- admit a normal-user Linux environment and verify the interpreter, command resolution, tool versions and authorized physical paths;
- design a small Bash CLI with clear function boundaries, validated arguments, bounded loops and literal data handling;
- acquire resources exclusively, preserve protected inputs, prevent accidental overwrite, and report partial work accurately;
- route standard streams correctly, capture status immediately, and distinguish workload outcomes from orchestration failures;
- verify bytes, object types, permissions, relative inventory and statuses against an independently defined oracle;
- produce a readable implementation, reproducible instructions, test evidence, an architecture decision and a precise recovery policy;
- reproduce the result on a fresh private fixture and defend the solution, trade-offs and known limitations without an answer key.

A completed guide is not a completed project. A successful command is not proof of project correctness. Actual learner evidence and the acceptance contract govern completion.

## 2. Inventory, sequence and study plan

| Scheduled position | File | Purpose |
|---|---|---|
| 52/62 | [P01 — Reproducible Engineering Workspace Bootstrap](01-reproducible-engineering-workspace-bootstrap.md) | Build a verified workspace layout and manifest. |
| 53/62 | [P02 — Interactive Dataset File Organizer with Safe Bash](02-interactive-dataset-file-organizer-with-safe-bash.md) | Preview and apply a validated copy-only file plan. |
| 54/62 | [P03 — Reliable Command-Line Job Runner with Logs and Exit Codes](03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) | Execute known jobs with separate streams and verified records. |
| 55/62 | [README.md](README.md) | This navigation and implementation guide. |
| 56/62 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Common evidence-based acceptance framework; scheduled separately. |

The filenames and order above belong to the existing curriculum tree. Learner artifacts described below belong in separate private workspaces, not as new curriculum files. Start by reading the individual project specification and the common acceptance contract before coding. If the scheduled acceptance file is not yet available, use the individual contract to plan and practice, then reconcile it before final assessment. Do not infer a final common grading rule from an absent file.

Recommended learning order:

```text
Owning theory + required live laboratory evidence
                 |
                 v
P01: admitted workspace and reproducibility
                 |
                 v  (required for P02)
P02: validated interactive plan and safe copy
                 |
                 v  (recommended preparation for P03)
P03: workload execution and verified run records
                 |
                 v
Common project acceptance review -> module mastery assessment
```

P03 has its own theory and laboratory dependencies; prior P01 and P02 experience is recommended, not a new direct data dependency. Use a fresh private fixture for each project and each independent reproduction. Never run the next project in a previous submission's retained evidence directory.

### Suggested active work (minutes)

| Project | Planning | Guided components | Independent build/test | Review/defense | Total |
|---|---:|---:|---:|---:|---:|
| P01 | 45–70 | 90–150 | 120–210 | 30–50 | 285–480 |
| P02 | 45–75 | 90–140 | 150–240 | 45–75 | 330–530 |
| P03 | 50–80 | 100–150 | 180–270 | 40–70 | 370–570 |
| **Total** | **140–225** | **280–440** | **450–720** | **115–195** | **985–1,580** |

This is 16 h 25 min–26 h 20 min of estimated active project work, in addition to theory, laboratory exercises, prerequisite remediation, environment admission and breaks. These are planning estimates from the individual project specifications, not deadlines, performance requirements or evidence of completed practice. If the available session is short, complete a single milestone, record current state, reconcile temporary resources and stop safely. Do not skip independent verification to meet a time budget.

## 3. Prerequisite mapping and readiness

Use [Labs/README.md](../Labs/README.md) for the full seven-lab execution order, individual rubric and evidence registers. Every required owning lesson below has a numeric ID matching the original path. Complete the required practical skills, including relevant live gates, rather than counting files read. A supporting refresher clarifies a dependency but is not an extra standalone prerequisite unless the individual project says so.

### P01 — Reproducible Engineering Workspace Bootstrap

**Owning theory:** [07](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [10](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [11](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md), [12](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md), [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [14](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), [20](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [21](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md), [22](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [23](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md), [24](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md), [30](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md), [32](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [34](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md), [36](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md), [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md), [39](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md), [40](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md), [41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md), [42](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md).

**Supporting refreshers (not new required lesson ranges):** [16](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [19](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md), [43](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md).

**Owning laboratory evidence:** [L01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md), [L02](../Labs/02-safe-file-operations-in-a-sandbox.md), [L03](../Labs/03-stream-redirection-and-exit-status-experiments.md), [L04](../Labs/04-environment-path-and-shell-startup-diagnosis.md), [L06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md), [L07](../Labs/07-shellcheck-debugging-and-cleanup-lab.md).

Bring command discovery and path admission from L01; verified creation, collision and link checks from L02; checked streams and statuses from L03; environment diagnosis from L04; function/CLI tests from L06 and recovery/trace evidence from L07. Before coding, explain why an existing dangling link cannot be treated as an absent root and why a correct-looking manifest is not a completion verdict.

### P02 — Interactive Dataset File Organizer with Safe Bash

**Owning theory:** [07](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md), [08](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md), [09](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [10](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md), [11](../SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md), [12](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md), [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [14](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md), [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), [16](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [18](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md), [19](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md), [28](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md), [30](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md), [32](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [34](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md), [36](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md), [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md), [39](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md), [40](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md), [41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md), [42](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md).

**Owning laboratory evidence:** [L02](../Labs/02-safe-file-operations-in-a-sandbox.md), [L03](../Labs/03-stream-redirection-and-exit-status-experiments.md), [L06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md), [L07](../Labs/07-shellcheck-debugging-and-cleanup-lab.md).

Complete P01 independently first. Reuse its verified layout and fail-on-existing policy, not its existing filesystem. Bring safe copy and preservation from L02, separate streams and guarded writes from L03, arrays and parser tests from L06, and owned-resource cleanup from L07. Explain why a quoted filename can still be unauthorized, why incomplete confirmation at EOF is not approval, and why all sources must pass validation before copying.

### P03 — Reliable Command-Line Job Runner with Logs and Exit Codes

**Owning theory:** [16](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md), [17](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md), [18](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md), [19](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md), [20](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [21](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md), [22](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md), [23](../SC05-Shell-Environment-Configuration-and-Productivity/23-history-reverse-search-tab-completion-and-aliases.md), [24](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md), [25](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md), [26](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md), [27](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md), [28](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md), [29](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md), [30](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md), [31](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md), [32](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md), [33](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md), [34](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md), [35](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md), [36](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md), [37](../SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md), [38](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md), [39](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md), [40](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md), [41](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md), [42](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md).

**Supporting refreshers (not new required lesson ranges):** [09](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md), [12](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md), [13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md), [15](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md), [43](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md).

**Owning laboratory evidence:** [L03](../Labs/03-stream-redirection-and-exit-status-experiments.md), [L04](../Labs/04-environment-path-and-shell-startup-diagnosis.md), [L05](../Labs/05-persistent-terminal-session-and-background-job-lab.md), [L06](../Labs/06-bash-arguments-conditions-loops-and-functions-lab.md), [L07](../Labs/07-shellcheck-debugging-and-cleanup-lab.md).

Use P01 and P02 as recommended preparation; the explicit P03 prerequisites remain lessons 16–42 and L03–L07. Bring stream and pipeline reasoning, clean PATH, bounded job/session knowledge, argument contracts, and trap/trace/static-analysis practice. P03 does not consume P02 copies. Explain why identical stdout can accompany different job statuses and why a redirection failure before invocation is not a job failure.


### Entry check before each independent build

| Check | Demonstrate without copying a solution |
|---|---|
| Location and authorization | Explain the physical path, operator-approved parent, owner, mode and why a path check is not authorization by itself. |
| Interpreter and tools | Identify the real Bash and required executables; show the local version and relevant help for a command you will use. |
| Argument and data handling | Explain whitespace, leading-hyphen operands, exact options, quoting and why fixed operations do not use eval. |
| Status and streams | Describe which process emits which stream, capture status before another operation changes it, and identify an expected failure. |
| Ownership and recovery | Identify what was actually acquired and how to reconcile only those resources. |
| Verification and independence | Produce an expected result before running, compare it independently, and explain what a passing parser or analyzer does not prove. |

If any entry check is incomplete, use the linked lab and lesson as remediation. Guided component practice may be possible even while an independent project's readiness is pending. Record the gap and do not convert a documented-only exercise into a practical pass. An unavailable command in L01, an unverified multiplexer exercise in L05, or missing live ShellCheck in L07 must be resolved according to the owning lab's gates. Prior lab scores are not project scores.

## 4. Target environment, tool inventory and admission

Use an approved Ubuntu LTS Linux guest VM, WSL 2 in its Linux-native filesystem, or an approved native Linux/disposable Linux container. The projects assume a stable, private, single-user Linux filesystem with conventional permissions, trusted Bash 5.x and GNU utilities, and no unusual default ACLs or hostile concurrent writers. A Linux command on a Windows-mounted or shared filesystem may exhibit different permissions and naming behavior; that is outside these contracts. Do not alter real HOME permissions, host configurations, ACLs, shell profiles, packages or PATH just to force a test to pass. Use a disposable admitted environment or record a blocker. An approved private directory is not an isolation boundary against arbitrary scripts.

| Tool/capability | P01 | P02 | P03 |
|---|---|---|---|
| Bash 5.x, conditions, functions, fixed printf, checked statuses | Required | Required | Required |
| Trusted env, command discovery and local help | Required | Required | Required |
| mkdir, mktemp, rmdir, rm; realpath, stat, id | Required | Required | Required |
| pwd, ls, cat, sha256sum, cmp | Required for fixture/verification | Required for fixture/verification | Inspection/digest/verification as specified |
| readlink, chmod, ln | Link/permission fixtures | Link/permission fixtures | Link/permission negative cases per specification |
| read, getopts and quoted arrays | As needed for own contract | Required | Fixed CLI; arrays/status capture where applicable |
| cp and bounded fixture generation | Not required to implement bootstrap | Required | Test artifacts only where needed |
| date, mv, wc | As specified by fixture | As specified by fixture | UTC, record publication and verification |
| timeout and bounded sleep | No scheduler required | Bounded tests | timeout for test harness; sleep optional context |
| Approved editor | Required to construct code | Required | Required |
| ShellCheck | Optional project analyzer; record availability | Actual output when available; pending otherwise | Actual analyzer required by A34/mastery gate |

This matrix is a routing summary, not a replacement for each project's exact admission list. Verify every utility needed by the chosen implementation, independent verifier, fixture and recovery procedure. Do not assume a binary's name proves its identity or functionality. Inspect trusted `/usr/bin:/bin`, the actual Bash interpreter and version-matched help before using the clean launch in the owning project. The project fixtures use C locale, private creation with `umask 077` and explicitly admitted canonical paths. Keep changes inside a dedicated child shell. An environment cleared by `env -i` reduces inherited settings but does not reduce filesystem permissions. Startup suppression alone is not equivalent to a cleared environment. Run the new script as a process, never by sourcing it in the original shell.

**Admission record:** project ID, attempt ID, authorization, ordinary UID confirmation, physical HOME and workspace (redacted in shared copies), interpreter/version, trusted path, filesystem type/permissions, relevant utility versions and availability, applicable live-tool status and exact setup guard results. Do not paste the entire environment, command history or host inventory. The individual project gives the executable setup procedure; this guide supplies no new launcher or implementation script. Stop if the selected project has a stricter condition (for example P03's mode-700 HOME condition) that is not satisfied.

No root access, package installation, network connection, GPU, subscription, real dataset, cloud instance or external service is necessary for the guided core projects. An unavailable optional tool is not a reason to install software on an unapproved host. If a live required gate is blocked, arrange an approved environment with that capability through your normal lab procedure and retest. Do not substitute a web analyzer by uploading real data or code with credentials.

## 5. Project-specific contracts and output boundaries

Consult §4 in each individual specification for exact grammar and streams. Do not combine the three interfaces into one script or silently change a version-one contract. The following interface shapes are documentation, not executable instructions; run the actual scripts only after their construction and admission.

| Contract | P01 bootstrap | P02 organizer | P03 runner |
|---|---|---|---|
| Script | bootstrap.sh | organize.sh | runner.sh |
| Help | --help alone | -h alone | -h alone |
| Valid operation | One restricted workspace name | -p or -a; optional trailing --, no operands | One mode: ok or fail |
| Configuration | BOOTSTRAP_PARENT | ORGANIZER_WORKSPACE | RUNNER_WORKSPACE |
| Physical CWD | Admitted parent | Admitted workspace root | Admitted workspace root |
| Write boundary | One fresh root and fixed children | Fresh output/selected only after literal confirmation | Fresh unique run root under logs |
| Existing state | Refuse any existing target, including dangling link | Refuse existing output root; no adoption | Allocate distinct run identity; never reuse previous logs |
| Successful stdout | One absolute physical path + LF | Ordered PLAN, TOTAL and COMPLETE after apply | RUN= locator after acquisition, not a success record |
| Status 0 | Help or verified creation | Help or verified apply | Help or fully recorded ok |
| Status 1 | Operational failure or collision | Operational failure or collision | Operational runner failure |
| Status 2 | Invalid name or usage | Invalid usage or selection | Invalid usage |
| Status 3 | Not defined | Preview, cancellation, EOF | Not defined |
| Status 7 | Not defined | Not defined | Fully recorded deliberate fail job |

### P01: deterministic workspace, not an environment lockfile

The version-one name grammar is 1–32 ASCII characters, first character alphanumeric or underscore, remaining characters alphanumeric, underscore or hyphen. Reject a leading hyphen, traversal, whitespace and arbitrary path operands. The configured parent is canonical, authorized and private; missing configuration is not permission to fall back to the current directory. Acquire a single new root with plain mkdir, then create four children: input, output, logs and docs. The exact seven-line LF-terminated manifest is in the project specification: 130 bytes, mode 600, under docs/manifest.txt. The root and four children are mode 700 in the stated environment. The manifest contains fixed layout, fixture/schema and capability data; machine-specific versions belong in separate sanitized evidence. Do not introduce timestamps or absolute paths into the deterministic record. Reproduce in two fresh parents and compare relative inventory, types, contents and required modes, not inode numbers across different roots.

A repeat invocation deliberately fails without modifying prior content. This is a fail-on-existing policy, not successful idempotent reconciliation. Distinguish state preservation on a rejected repeat from a system that converges to the desired state on repeated successful invocations. If work fails after acquisition, report the owned state and inspect it; do not treat a partial root as a completed workspace or destroy a preexisting root.

### P02: plan, confirm, copy and verify

The supported protocol is short ASCII LF-terminated lines. Collect exact allowed filenames with spaces or a leading hyphen intact; do not trim, split or reinterpret them. Finish selection with literal done; cancel or EOF yields the intentional no-apply status 3. A partial final line with a nonzero read status is not complete input. Reject duplicate choices, unknown names, hidden/unsupported files, links, directories, traversal, absolute paths, controls and over-limit input within the supported text protocol. This is not a hostile binary parser; do not feed NUL/binary streams. The max is 20 distinct files, each at most 1 MiB (1,048,576 bytes), or 20 MiB copied payload plus metadata and evidence. The boundary fixture includes 17 additional numbered files; use the exact fixture instructions rather than repeat a name to test the count cap.

Display the complete plan before any apply write; a valid preview itself returns 3. In apply mode only a complete literal yes authorizes work. No writes by the organizer in preview/cancel/invalid-input paths, including temporary manifests or persistent logs. A separate test harness may record evidence in its admitted control area. After confirmation revalidate, exclusively acquire output/selected, acquire a temporary owned plan manifest, copy only selected files, verify each byte comparison and count only verified copies. Compare the exact final inventory, including hidden entries, preserve originals and release the manifest before reporting COMPLETE. A copy can have left bytes even if it failed; preserve the attempted state for supervised reconciliation. Do not automatically resume or delete partial copies.

### P03: job status versus runner status

The two allowlisted modes run a fixed synthetic workload synchronously with stdin from /dev/null. The normal output is exactly `result=synthetic` with LF (17 bytes) in both modes; fail adds `synthetic failure` with LF (18 bytes) to job stderr. The expected actual job status is 0 or 7, respectively. Runner stdout is a checked run locator, not the job's stdout or a success announcement. Distinct run roots retain separate stdout.txt, stderr.txt, events.txt and, only on complete verified recording, status.txt. Event records contain start/end UTC; the six-line final record records schema, mode, start_utc, end_utc, job_status and runner_outcome. Actual timestamps and directory IDs differ between runs and are not deterministic; wall-clock UTC is not a monotonic duration measurement.

A runner error before execution must not invent a job status. A recording, verification or cleanup failure after job execution returns 1 while preserving the actual known job status in diagnostics. In a fully recorded fail invocation the caller sees 7, not 1 or 0. This project-specific priority differs from L07's primary-work-status example; the common rule is preserve the work failure as evidence and use the public status contract for that particular CLI. Release scratch before staged publication of a completed status record. A same-directory rename under the private stable-root assumptions is a namespace operation, not a crash-durable commit or concurrent no-clobber guarantee. Retain incomplete runs for inspection, not blind cleanup. Follow the 32-run retention and 10-second ordinary harness bounds; these are exercise policies, not production quotas or service deadlines.

## 6. Shared safety, security and resource lifecycle

| Control | What to do before and during execution |
|---|---|
| Authorization | Work only on named synthetic resources inside an operator-admitted private fixture. Validate owner, mode, type and physical path; no arbitrary customer path or privileged execution. |
| Input | Treat input as data, not shell code. Use exact allowlists, explicit operands, fixed formats and quoted argument/array boundaries. No eval, sourcing untrusted records, user-derived command names or unsafe dynamic globbing. |
| Acquisition | Check each creation result and track actual ownership. Refuse existing and dangling-link targets. A generated name alone is not proof of acquisition. |
| Write scope | No state-changing action until prerequisites and any required confirmation pass; no recursive copy/removal, force overwrite, uncontrolled truncation or unbounded retries. |
| Preservation | Record protected sentinels, original bytes, object identity, mode/ownership, link targets and relevant timestamps before and after; explain expected exclusions such as atime. |
| Failure | Capture original status before another command; record stage, attempted object, verified count and known owned state. Stop further dependent work. |
| Cleanup | Release only exact owned temporary files and known empty directories. Verify absence and preservation. Restore intentionally modified test permissions; never chmod a real home or shared file to bypass a test. |
| Unexpected termination | Traps cannot guarantee cleanup after SIGKILL, host loss or interruption windows. Do not deliberately kill unrelated jobs or reboot a host; explain, retain evidence, and reconcile exact owned resources. |
| Privacy | No actual customer input, logs, credentials, private history, full environment dumps or tracing secrets. Redact shared evidence while retaining a distinct private original. |
| Cost and resources | Finite synthetic work, no unbounded loops, background workloads or costly compute. Respect per-project caps and stop on an unexpected timeout or resource discrepancy. |

A canonical-path check or a file predicate can become stale before use. These projects deliberately assume stable private directories and trusted tools. They do not defend against hostile concurrent rename, link substitution, adversarial bind mounts, unusual ACLs, compromised binaries or real storage failures. Do not test such cases against real resources. Production isolation, concurrency control, transactional state, hardened parsing, access control and operational recovery are future engineering topics.

### Recovery procedure for an unexpected result

1. Stop dependent operations. Do not rerun until success or use a broader cleanup command to hide the failure.
2. Record the last known stage, observed status (if actually captured), stream paths, fixture ID and exact resource that may have been acquired. Distinguish `not-run`, known failure and unknown outcome.
3. Inspect the authorized root and protected baseline using read-only checks. Treat existing objects as unowned until acquisition evidence establishes otherwise. Do not remove a path solely because it matches a filename pattern.
4. Compare observed and expected state. If the state differs from the controlled fixture or authorization is uncertain, preserve it and seek authorized review. Restore a disposable guest snapshot only with permission and after preserving evidence.
5. Apply the exact recovery steps of the owning project. Verify deletion/absence of the known temporary resource and preservation of sentinels independently. Retain incomplete output or run evidence as specified; do not label it complete.
6. Create a fresh private test fixture after the cause is understood. Retain the failed attempt and rerun the full applicable matrix; a corrected single case is not full regression.

## 7. Implementation workflow — from guided components to independent code

Follow the project-specific milestones, using the following shared engineering sequence. Each step has an exit criterion so that code volume is not confused with progress.

| Milestone | Action | Evidence to advance |
|---|---|---|
| M1 — Plan | State the bounded problem, inputs, output/exit contract, state machine, assumptions and constraints. Define expected tests first. | Problem statement, diagram, architecture decision, proposed test matrix. |
| M2 — Admission and interface | Inspect environment; implement help, input grammar, status and dependency checks. | Help/usage no-write tests; actual tool inventory; no hidden dependencies. |
| M3 — Owned resources | Work through supplied manual component experiments, then write your acquisition/processing functions. | Actual component outputs, resource identity and preservation; own implementation reviewed. |
| M4 — Integrate | Connect functions, explicit status checks, publication and cleanup. | Integrated candidate with exact output boundary and failure policy. |
| M5 — Verify and remediate | Independently test success, expected failure, boundary, resource state and recovery. | Versioned actual evidence for every mandatory case and subcase; fixes plus regression. |
| M6 — Reproduce and defend | Rebuild a fresh fixture; run independently; document decisions and explain the full flow. | Fresh-run comparison, complete submission, technical defense and applicable gates. |

Do the guided component experiments as written in the project, not a guessed variation. Their outputs are expected examples until you execute them. Guided snippets demonstrate only a component: they do not constitute the integrated application. Build the final `bootstrap.sh`, `organize.sh`, `runner.sh` and their independent test harnesses yourself. Before asking for assistance, state the problem, prediction, observed result and which owning lesson you consulted. If you use hints, record what was supplied and then repeat the affected capability on a new fixture without that assistance. Review generated or copied code rather than executing it blindly; for independent implementation and defense, follow the project's no-supplied-solution rule. An AI assertion that a test passes is not evidence.

### Reuse without bypassing learning

Reuse the tested contract or small understood component, not an entire unexplained solution. Record the source project/lab and candidate version, the reused behavior, changed assumptions, why it still fits and fresh tests in the new context. Preserve P01's manifest and layout in newly generated fixtures, P02's approval and collision rules, and P03's separate runner/job statuses. Do not transfer a cleanup policy unchanged if its public status contract differs. In particular, do not convert P02's intentional preview result into a generic failure, or interpret a successful P03 record as proof that the job succeeded. If earlier evidence is absent, re-demonstrate the component and mark the prerequisite pending until verified.

## 8. Deliverables and documentation requirements

Use a separate authorized control area for each project. This is a proposed learner artifact structure, not an expansion of the curriculum tree and not a command to create over an existing directory.

```text
control/
├── bootstrap.sh | organize.sh | runner.sh  (one script for this project)
├── README.md
├── architecture.md
├── test-plan.md
├── test-results.md
├── environment.txt
└── evidence/
```

| Artifact | Minimum submission content |
|---|---|
| Project script | Readable Bash, small functions, fixed interface, validated data, checked operations and exact owned-resource policy. |
| README.md | Purpose, prerequisites, supported versions, authorization, setup, invocation, exact CLI/stream/status contract, reproduction, limitations, cleanup and recovery. |
| architecture.md | Component responsibilities, flow and state transitions, write and trust boundaries, failure policy, one architecture decision with alternatives and consequences. |
| test-plan.md | Mandatory case IDs and subcases, preconditions, independent expected status/streams/bytes/state, fault seams and safety checks, written before execution. |
| test-results.md | Actual observations linked to captures, comparisons, verdict, failure cause, fix and regression; pending cases remain visible. |
| environment.txt | Sanitized environment, interpreter and relevant utility versions, availability, locale, admission result and fixture identity. |
| evidence/ | Small input specifications, separate expected/actual artifacts, checksums or cmp evidence, before/after inventories, safe trace excerpts, cleanup records and version/digest. |

Documentation must allow another authorized learner to reproduce a successful invocation and an expected failure without guessing undocumented variables. Include an architecture decision record with context, chosen decision, alternatives, trade-offs, verification and conditions under which the decision would need revision. P01's decision may compare fail-on-existing with merging, P02's may compare copy-only with destructive movement, P03's may compare preserving a job outcome with reporting an operational runner error. These are prompts for independent reasoning, not answer keys.

Record exact tested script version or SHA-256 digest and distinguish the final candidate from disposable fault-injected copies. P03 explicitly requires the final candidate digest and a retained evidence manifest; applying the same evidence convention to P01/P02 is recommended and does not change their mandatory contracts. Keep code and evidence local or publish only reviewed synthetic content. Do not include credential strings, actual private paths or raw command history in shared submissions.

## 9. Test execution, oracle and evidence integrity

Use the actual case matrix in each specification. The following map routes case families rather than replacing their exact expectations. Counts are acceptance groups; groups can contain multiple distinct subcases. A group does not pass when one convenient subcase passes. The 94 total groups are not a numerical rubric or a count of executed author tests.

| Project | Required case range | Groups | Essential evidence |
|---|---|---:|---|
| P01 | A01–A28 | 28 | Exact layout and manifest; no-write help/rejections; repeat refusal, links and permission error; controlled partial state, fresh recreation and preservation. |
| P02 | A01–A32 | 32 | Valid preview/cancel/EOF; literal confirmation; special names, duplicates, 20/21 and 1 MiB boundaries; collision, partial copy and manifest failures; live interaction and recreation. |
| P03 | A01–A34 | 34 | No job on pre-invocation failure; actual job status/streams; distinct IDs; timestamp, event/record, scratch and cleanup faults; independent verifier and actual ShellCheck. |
| **Total** | | **94** | Independent integrated candidate execution remains the learner's task. |

### Verification method

Separate the candidate from the test harness and the expected-result oracle. A function that generates its own expected output is not an independent verifier. Write the expected result using the contract and finite synthetic fixture before the test. Record exact input/argv or LF protocol, stdout, stderr and immediate exit status. Check each required state dimension independently: bytes (cmp or digest), type, mode, owner, relevant object identity and link targets, exact relative inventory (including hidden entries), prohibited artifact absence, and prior resource preservation. A digest of a record is not evidence that its assertions are true. Directory timestamps can change during permitted allocations; compare the fields required by each project and note allowed differences explicitly.

A negative test passes if the expected failure and state contract are independently verified. Do not require every case to return zero. P02 preview legitimately returns 3 without writes. P03 fail legitimately returns 7 with a completed record. P01 repeated creation returns 1 without changes. Conversely status 0 with bad bytes, unexpected files or missing mandatory evidence is a failed test. Parser validation and static analysis are different from runtime execution; neither proves the complete behavior. Use actual Bash syntax checks, actual ShellCheck when applicable, small synthetic traces where specified, positive and negative functional tests, boundary cases and a fresh independent regression run. Record analyzer version, dialect, diagnostics and any narrow justified suppression; never fabricate output or blanket-disable checks. Missing required live analysis remains pending.

### Evidence classifications

| Classification | Meaning | How to record |
|---|---|---|
| Expected | Predicted from contract before running | Independent test plan; not observed output. |
| Documented | Behavior described by version-matched reference | Reference/version in private evidence; not a live pass. |
| Illustrative | Example path, timestamp or output in a lesson | Label example; do not copy as an observation. |
| Simulated fault | Controlled fault seam in a disposable copy | Record exact seam, version, observed effect and limits. |
| Actual fault | Real bounded operation fails in the admitted fixture | Record operation, status, diagnostics, state and restoration. |
| Authoring observation | Component verification by material author | Not your learner evidence or integrated CLI acceptance. |
| Learner observation | Your actual run with independently checked result | Capture version, input, streams, status, state and comparison. |
| Blocked/pending | Required capability or evidence unavailable | Reason, owner, next safe action; not Pass. |

### Blank per-case evidence record

| Field | Learner entry |
|---|---|
| Project / case ID / subcase / attempt | |
| Candidate version or digest / disposable test-copy difference | |
| Authorization / fixture ID / interpreter and relevant versions | |
| Expected status, stdout, stderr, state and protected objects | |
| Exact invocation or input protocol / fault seam | |
| Actual status / capture paths / observed state | |
| Independent oracle and comparison result | |
| Protected input, sentinel and previous-output comparison | |
| Acquired resources / cleanup or retained-state reconciliation | |
| Verdict / limitation / correction / regression link | |
| Reviewer (self or actual authorized reviewer) | |

Record failed cases rather than rewriting their outcomes. A correction changes the candidate version; preserve old evidence, rerun affected and full required regression cases, compare clean fixtures and update the final evidence manifest. An unavailable tool requires a documented remediation path, not a fabricated status. Keep actual raw synthetic captures privately; redacted or normalized shared copies are not byte-identical originals and should be marked as such. Never claim independent external review if only self-reviewed.

## 10. Troubleshooting and remediation routing

| Symptom | First question / safe investigation | Owning resource |
|---|---|---|
| Command not found or unexpected executable | Did the admitted PATH and actual interpreter change? Inspect trusted resolution, not a downloaded replacement. | L01/L04; lessons 13, 20–24 |
| Path seems correct but existing object is a link | Is the link itself present? Compare type, physical parent and target without following it into writes. | L02; lessons 08, 10, 12 |
| Help modifies state | Is help handled before resource acquisition and unnecessary configuration admission? | P01–P03 §4 and L06 |
| Preview or canceled organizer leaves files | Where did the first write occur? Compare pre/post inventory outside the harness evidence area. | P02 §4, §9; L02/L03 |
| Correct bytes but wrong status | Which operation produced the status? Did a later command or negation replace it? | L03/L07; lessons 19, 38 |
| Output contains unexpected progress or trace text | Which stream should carry the message? Trace only the synthetic case. | L03/L07; lessons 16–18, 40 |
| Copy count differs from actual inventory | Is the count of verified copies, attempted writes or merely visible names? | P02 acceptance matrix; L02/L06 |
| Partial workspace or leftover scratch | Which exact resource was acquired? Is recovery authorized and safe? | P01/P02/P03 recovery sections; L07 |
| P03 has locator but no final record | Did the runner reach verification, cleanup and publication? Determine whether job ran before assigning job status. | P03 §4 and §9 |
| Missing ShellCheck or terminal tool | Is this optional component evidence or a required live gate? Use owning rules; do not mark absent capability as passed. | L05/L07; individual project assessment |
| Test hangs or exceeds budget | Is the input finite? Is there an unexpected prompt or retry? Stop safely, preserve evidence, inspect bounded harness. | L05/L06; P02/P03 resource policy |

For any discrepancy, describe expected behavior, observed behavior, earliest divergent stage, suspected cause, safe verification and correction. Do not advance on the basis of a workaround that disables validation, changes permissions on real files, removes evidence or weakens the contract.

## 11. Acceptance, mastery and progress register

The individual projects and original roadmap use a **proposed** common ten-dimension 20-point framework. Consult [project-acceptance-criteria.md](project-acceptance-criteria.md) when available; this guide does not replace its detailed definitions. Score 0 for absent, 1 for partial, 2 for complete verified evidence. The proposed threshold is at least 16/20, correctness and safety/security both 2, all mandatory cases and applicable live gates demonstrated, and no unresolved hard veto. This is not the 100-point individual laboratory assessment. Do not add lab points and project points or average projects to pass a failed mandatory gate.

| Dimension | Full-score evidence | Max |
|---|---|---:|
| Scope and prerequisites | Admitted environment, purpose, bounded requirements, applicable prior evidence | 2 |
| CLI contract | Exact help, arguments, modes, streams, status and no-write rules | 2 |
| Correctness | Independently verified required success and negative outcomes | 2 |
| Safety/security | Authorized normal-user execution, no unsafe paths or data loss, sentinels preserved | 2 |
| Reproducibility | Fresh fixtures, versions, instructions, equivalent required state | 2 |
| Reliability | Checked failure propagation, preserved primary evidence and verified recovery | 2 |
| Maintainability | Clear functions, names, comments, literal boundaries and explicit responsibilities | 2 |
| Testing | Syntax, applicable actual static analysis, edge/fault cases and independent regression | 2 |
| Evidence integrity | Expected/actual/illustrative/simulated distinctions, limitations and failures retained | 2 |
| Explanation | Independent defense of architecture, trade-offs and limits | 2 |
| **Total** | | **20** |

Hard vetoes include unauthorized action, possible data loss, exposed or undisclosed secrets, unexpected writes, fabricated output, unsafe command construction or missing required live evidence. A mandatory case not executed remains pending regardless of score. Even a perfect self-assessed numerical score cannot clear a veto. Fix the cause, preserve the original evidence and reassess with a fresh fixture. Optional improvements (extra documentation, approved alternative platform checks, additional negative tests or optional static analysis where the individual contract permits) cannot substitute for a mandatory case. Do not mark an absent optional tool passed; record it accurately. P03's actual analyzer evidence is mandatory, and L07's live gate is a separate prerequisite for all three projects. P02 must demonstrate actual live interactive preview, cancellation and confirmation; a finite-input harness is additional evidence, not a replacement.

### Project status register (blank learner entries)

| Project | Prerequisite evidence | Candidate/version | Mandatory groups passed / total | Score /20 | Veto or blocked gate | Verdict / next action |
|---|---|---|---|---|---|---|
| P01 | | | /28 | | | |
| P02 | | | /32 | | | |
| P03 | | | /34 | | | |

Use states such as Not started, Admission blocked, Guided practice, Independent implementation, Verification in progress, Live gate pending, Remediation required, and Complete verified. These are suggested tracking states, not evidence by themselves. For each project, complete the owning acceptance matrix, review the actual candidate, reproduce on a fresh fixture, reconcile exact owned resources and retained artifacts, submit the evidence manifest and independently answer its technical-defense questions. Record the final score and gate verdict only after inspecting the relevant evidence. If any required check is missing, use pending rather than guessing. Do not remove prior failures from the register.

## 12. Downstream handoff and final navigation

The intended progression is workspace reproducibility -> controlled dataset copy -> reliable local execution. It teaches contract-based thinking, checked filesystem operations, observability, independent tests and technical defense. Later Python and data engineering can extend bounded processing to structured data and stronger validation; DevOps/SRE can extend local resource lifecycle to deployment and supervision; ML engineering/MLOps can use reproducible environments, experiment records and workload orchestration. These are downstream learning contexts, not claims that the current three scripts implement those systems. Do not add Git hosting, cloud provisioning, distributed scheduling, checkpointing, advanced concurrent filesystem security, production logging services or model training to meet these foundational assignments.

After all three independent project contracts and common acceptance gates have been demonstrated, use the module's supporting resources for revision and assessment:

- [Module README](../README.md) — scope, tree, prerequisites and completion navigation.
- [Command cheat sheet](../command-cheat-sheet.md) — reference, not a substitute for actual practice.
- [Command recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md) — targeted remediation and independent retrieval.
- [Learning notes](../learning-notes.md) — consolidate observations and decisions.
- [Practice questions](../practice-questions.md) — conceptual and applied revision.
- [Mastery assessment](../mastery-assessment.md) — module-level readiness; project completion alone does not imply the whole module is mastered.

Some links point to scheduled files that may not yet be present in your local checkout. They are intentional references to the original curriculum paths; restore missing prior materials from your authorized curriculum copy and wait for the scheduled support files before relying on their detailed requirements. The completed sequence preserves the original 62-file tree; your implementations and evidence are separate artifacts. No project is marked complete by this README. Return to the common project acceptance contract and module mastery assessment with your actual results, not a generation-progress counter.
