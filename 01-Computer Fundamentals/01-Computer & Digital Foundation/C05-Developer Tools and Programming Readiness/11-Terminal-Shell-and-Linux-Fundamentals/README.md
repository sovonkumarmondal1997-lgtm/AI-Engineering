# 11 — Terminal, Shell and Linux Fundamentals

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Level:** Beginner; introductory operational competency  
**Estimated effort:** 40–62 focused hours, adjusted to demonstrated mastery

## 1. Start here

This module teaches you to interact with a computer through commands instead of relying entirely on graphical applications. A terminal supplies a text input/output interface. A shell interprets commands. The operating system manages processes, access to files, and hardware resources. Learning to distinguish these layers makes it possible to investigate data, diagnose failures and automate routine engineering work responsibly.

You do not need to know Python, write complex scripts or administer a Linux server before beginning. You do need the knowledge established in Modules 00–10 and an understanding that a command can have consequences even when its syntax is valid.

The essential habit throughout this module is:

> Understand the intent → predict the effect → verify authorization and scope → execute one safe operation → check status and output → independently verify → record and clean up.

This is a bridge from computer and operating system foundations to programming and the dedicated Linux stage. It is not a qualification in Linux administration or production incident response.

### 1.1 How a command reaches the computer

The following is a simplified educational model of ordinary interactive execution. Shell built-ins may act within the current shell rather than launch a separate executable.

```text
Learner
   | command text
   v
Terminal emulator (text input and display)
   | input
   v
Shell (parse syntax, expand words, resolve command)
   |                             |
   | built-in                    | external program, typically a child process
   v                             v
Shell-local state           OS-managed process
                                 |
                                 | system calls and access checks
                                 v
                            Files, memory, CPU and devices

Output and diagnostics ---> terminal or another selected destination
Completion status -------> shell
```

A command that returns zero may still analyze the wrong input or produce the wrong business result. Verification includes both the status and whether the intended outcome was achieved.

## 2. Prerequisites and entry readiness

| Prior module | Required knowledge to recall |
|---|---|
| `00-Stage-0-Overview/` | Safety, evidence labels, study order and 0–2 mastery. |
| `01-Computer-Systems-and-Digital-Literacy/` | OS versus application, input/output, local versus remote computing. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, UTF-8, LF/CRLF, binary/octal, KiB/MiB/GiB. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Boolean conditions and true/false decisions. |
| `04-CPU-Organization-and-Instruction-Execution/` | Program versus instruction, cores, hardware threads and execution time. |
| `05-Memory-Architecture-and-Hierarchy/` | RAM, storage, caches, latency and bandwidth. |
| `06-Storage-Devices-and-Data-Persistence/` | Capacity, safe free-space inspection and durability. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Drivers, interrupts, startup and privilege boundaries. |
| `08-Operating-Systems-and-Process-Management/` | Process, thread, PID, signals, child processes, status and IPC. |
| `09-Operating-System-Memory-Management/` | Virtual/resident memory, page cache, available memory, swap and pressure. |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, links, permissions, descriptors, text/binary, hashes and durability. |

### 2.1 Closed-notes entry diagnostic

Record your answers before consulting the key. This is a readiness assessment, not a command-execution exercise.

1. Convert 2 MiB to bytes.
2. What is LF?
3. How does an operating system differ from an application?
4. What is a PID, and why may it be reused?
5. How does a process differ from a thread?
6. What is a file descriptor?
7. Resolve `../logs/a.log` from `/lab/data` in an ordinary link-free POSIX directory tree.
8. Why is a link not an independent copy of a file?
9. What is a page cache?
10. Why does low free RAM alone not demonstrate harmful memory pressure?
11. Convert `rw-r-----` to its three-digit octal representation.
12. Why should a command not use the same file as input and redirected output?
13. What should you do if an exercise unexpectedly asks for elevated privileges?
14. Can a hash alone prove the origin of a file?
15. What must you check before deleting a sample file?

<details>
<summary>Answer key — open only after completing the diagnostic</summary>

1. 2,097,152 bytes (2 × 1,024 × 1,024).
2. Line feed, byte `0A` in ASCII/UTF-8.
3. The OS manages resources and provides services; an application uses those services.
4. A process identifier in a particular environment at a particular time; the OS may assign it again after exit.
5. A process provides a resource/address-space context; threads are execution units within it.
6. A process-local reference to an open object, represented by an integer in the Unix model.
7. `/lab/logs/a.log`.
8. A link refers to an object or path rather than creating independent file bytes.
9. Memory used to cache file data.
10. Cached memory may be reclaimable; workload, available memory, activity and trends matter.
11. `640`: owner read/write, group read, others none.
12. Output redirection can truncate the file before the command reads it.
13. Stop; use an authorized nonprivileged or supplied alternative.
14. No. A trusted reference and appropriate authenticity mechanism are also needed.
15. Verify physical workspace, exact owned disposable target, absence of links or important data, and authorization.

</details>

**Entry gate:** at least 13/15, including all of questions 4, 7 and 11–15. Revisit the corresponding prior module and retry an equivalent question if you miss a required item. Do not equate prior roadmap coverage with demonstrated knowledge.

## 3. Learning objectives and depth

By the end, independently demonstrate safe navigation and file operations, bounded file inspection, discovery and matching, verified text transformations, stream and exit-status reasoning, quoting and argument prediction, command discovery and temporary environment configuration, introductory access controls, resource interpretation, one bounded owned job, package trust decisions and approved script tracing.

Depth labels used across the module:

| Label | Meaning | Completion expectation |
|---|---|---|
| M | Master | Explain, predict, independently demonstrate or trace, and verify. |
| A | Awareness | Explain accurately and recognize relevant limitations. |
| D | Deferred | Recognize the boundary; implementation belongs to a later module. |

All safety controls, practical result checks and introductory calculations are M. Advanced shell programming, server administration, system-wide package changes, kernel tuning, advanced regex, `awk`/`sed` programming, ACL administration and infrastructure automation are deferred.

## 4. Exact module tree

```text
11-Terminal-Shell-and-Linux-Fundamentals/
├── 01-terminal-shell-console-and-command-line-interfaces.md
├── 02-windows-powershell-linux-shell-and-wsl-or-vm-options.md
├── 03-safe-terminal-usage-sandbox-and-command-help.md
├── 04-pwd-ls-cd-and-path-navigation.md
├── 05-mkdir-touch-cp-mv-and-safe-removal.md
├── 06-cat-less-head-tail-and-file-inspection.md
├── 07-find-grep-and-pattern-matching-basics.md
├── 08-sort-uniq-cut-wc-and-text-processing.md
├── 09-stdin-stdout-stderr-and-exit-codes.md
├── 10-pipes-and-input-output-redirection.md
├── 11-shell-quoting-globbing-and-escaping.md
├── 12-environment-variables-path-and-command-resolution.md
├── 13-users-groups-permissions-chmod-and-least-privilege.md
├── 14-ps-top-free-df-du-and-resource-inspection.md
├── 15-jobs-background-processes-and-safe-process-termination.md
├── 16-package-installation-and-updates-from-trusted-sources.md
├── 17-shell-script-reading-and-execution-awareness.md
├── Labs/
│   ├── 01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-investigate-files-logs-and-streams-in-a-sandbox.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

The tree contains 17 numbered lessons, three lab files, three project files and four root support files: 27 Markdown entries. The directory listing is not by itself the study order.

Temporary sample files, logs, scripts and your evidence journal belong in an approved learning workspace separate from this curriculum tree. Do not create extra curriculum files or alter the original names.

## 5. Study order and navigation

Read this README and pass the entry gate. Open [learning-notes.md](learning-notes.md) before Lesson 01; maintain it throughout the module. Work through lessons in numerical order, then complete the labs, project, practice and final mastery checks. Follow each lesson's own prerequisites and safety instructions.

| Lesson | Instructional file | Independent outcome |
|---|---|---|
| 01 | [Terminal, shell, console and CLI](01-terminal-shell-console-and-command-line-interfaces.md) | Identify interface, interpreter, command and OS process; predict command arguments and status. |
| 02 | [Windows PowerShell, Linux shells, WSL and VM](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md) | Select a compatible approved learning route; distinguish object pipelines from Unix byte streams. |
| 03 | [Safe terminal use and command help](03-safe-terminal-usage-sandbox-and-command-help.md) | Establish a private workspace, resolve command identity, classify effects and stop safely. |
| 04 | [Navigation: `pwd`, `ls`, `cd`](04-pwd-ls-cd-and-path-navigation.md) | Predict paths and verify physical working directory. |
| 05 | [File operations: `mkdir`, `touch`, `cp`, `mv`, removal](05-mkdir-touch-cp-mv-and-safe-removal.md) | Create, copy, rename and remove only verified disposable targets; compare before and after. |
| 06 | [Inspection: `cat`, `less`, `head`, `tail`](06-cat-less-head-tail-and-file-inspection.md) | Choose a bounded text preview and interpret line and byte context. |
| 07 | [Discovery and matching: `find`, `grep`](07-find-grep-and-pattern-matching-basics.md) | Limit traversal; distinguish pathname globbing, literal matching and regular expressions. |
| 08 | [Text processing: `sort`, `uniq`, `cut`, `wc`](08-sort-uniq-cut-wc-and-text-processing.md) | Verify sorting, adjacent duplicates, delimited fields and counts independently. |
| 09 | [Standard streams and exit codes](09-stdin-stdout-stderr-and-exit-codes.md) | Distinguish file descriptors 0/1/2, data, diagnostics and command-specific status. |
| 10 | [Pipes and redirection](10-pipes-and-input-output-redirection.md) | Build and check each pipeline stage; predict redirection order and prevent truncation. |
| 11 | [Quoting, globbing and escaping](11-shell-quoting-globbing-and-escaping.md) | Predict argument boundaries and expansion under the chosen shell. |
| 12 | [Environment and command resolution](12-environment-variables-path-and-command-resolution.md) | Explain export, child inheritance, PATH lookup and shadowing without exposing secrets. |
| 13 | [Users, groups, permissions and least privilege](13-users-groups-permissions-chmod-and-least-privilege.md) | Interpret symbolic and octal modes; restrict changes to a known owned sample. |
| 14 | [Process and resource inspection](14-ps-top-free-df-du-and-resource-inspection.md) | Distinguish process snapshots, memory estimates, filesystem capacity and directory usage. |
| 15 | [Jobs and safe process termination](15-jobs-background-processes-and-safe-process-termination.md) | Distinguish PID and shell job ID; supervise one bounded owned job. |
| 16 | [Trusted package management](16-package-installation-and-updates-from-trusted-sources.md) | Explain repositories, package signatures, dependency and update decisions; no installation required. |
| 17 | [Shell-script reading and execution awareness](17-shell-script-reading-and-execution-awareness.md) | Trace an approved script, distinguish syntax checking and execution, verify output and status. |

### 5.1 Integration and assessment order

| Sequence | File | Purpose |
|---|---|---|
| 1 | [Labs/README.md](Labs/README.md) | Lab orientation, fixture and evidence policy. |
| 2 | [Guided lab](Labs/01-investigate-files-logs-and-streams-in-a-sandbox-guided-lab.md) | Investigate case G with guidance and reproduce the results. |
| 3 | [Independent practice](Labs/02-independent-practice-and-evidence.md) | Investigate fresh case I without copying guided answers. |
| 4 | [Projects/README.md](Projects/README.md) | Read the project scope and submission contract. |
| 5 | [Project acceptance criteria](Projects/project-acceptance-criteria.md) | Understand the acceptance and hard gates before implementation. |
| 6 | [Assessed project](Projects/01-investigate-files-logs-and-streams-in-a-sandbox.md) | Complete fresh case P and submit reproducible evidence. |
| 7 | [Practice questions](practice-questions.md) | Closed-notes formative review and remediation. |
| 8 | [Module review and mastery check](module-review-and-mastery-check.md) | Closed-notes theory and fresh case M; complete exit checks. |

Use formative questions during study as well, without seeing final answers in advance. The final mastery check follows project acceptance.

### 5.2 Time budget

| Block | Focused hours |
|---|---:|
| README, readiness diagnostic and safety | 2–3 |
| Lessons 01–06 | 6–9 |
| Lessons 07–08 | 4–6 |
| Lessons 09–12 | 7–10 |
| Lessons 13–15 | 5–8 |
| Lessons 16–17 | 3–5 |
| Guided and independent labs | 5–8 |
| Assessed project | 5–8 |
| Practice, notes and final review | 3–5 |
| **Total** | **40–62** |

These are study estimates, not deadlines or mastery guarantees.

## 6. Select a compatible learning environment

The primary teaching profile is an interactive GNU Bash 5.x shell on an already available, supported Linux environment using GNU coreutils, GNU grep, GNU findutils and procps-ng. The roadmap reference profile is Debian GNU/Linux 13, Bash 5.2.37, coreutils 9.7, grep 3.11, findutils 4.10.0 and procps-ng 4.0.4. These are reference versions, not a requirement to install or upgrade them.

| Route | Appropriate use | Limitations and decision |
|---|---|---|
| Existing native Linux | Preferred when already available and approved. | Use an ordinary account and private local workspace. |
| Existing WSL 2 distribution | Windows learner with working WSL. | A Linux kernel runs in a managed VM; Windows files may still be accessible. Use approved Linux home storage, not `/mnt/c` or other host mounts. |
| Existing Linux VM | Approved VM with suitable resources. | Shared folders, clipboard and mounted host resources affect isolation. Do not create a new VM for this module. |
| Windows PowerShell | Linux unavailable. | Use explicitly supported read-only alternatives; object pipeline semantics differ from typical Unix utilities. Windows PowerShell 5.1 is Windows-only; modern PowerShell 7 is cross-platform. |
| macOS Terminal | Existing Mac. | Selected shell may be zsh or Bash; utilities often BSD-derived. Options differ; `free` is not normally supplied. |
| No approved terminal | Restricted machine or unavailable utilities. | Use supplied traces/manual reasoning, document the live gap and complete an authorized Bash session before declaring live readiness. |

WSL 1 implements Linux system call compatibility without the WSL 2 Linux-kernel VM architecture. Neither WSL nor a private folder should be treated as an enforced security sandbox.

No OS replacement, dual boot, partition changes, new virtualization setup, downloads, paid cloud resources or package installation are required. Platform-specific examples are not interchangeable. Check installed implementation and local help.

### 6.1 Record the route

In your notes record operating system family, chosen shell, utility family, supported tool versions, live or supplied-evidence route, workspace approval and known limitations. Omit usernames, machine names, actual private paths and unrelated environment details.

For an already approved GNU/Linux environment, these are orientation-only checks. Run them individually in the appropriate shell, not in PowerShell. If any is unavailable, stop and use the documented route.

| Command | Purpose and effect | Expected result / interpretation |
|---|---|---|
| `bash --version` | R: inspect Bash version; `--version` requests version information. | Installed version banner; not proof that the current interpreter is Bash. |
| `command -v bash` | R: query how Bash would resolve the name `bash`; `-v` reports the resolution. | Recognized command identity/path; redact private paths. |
| `id -u` | R: print effective numeric user ID. | Zero means root: stop. A nonzero ID alone does not establish authorization. |
| `pwd -P` | R: print physical working directory; `-P` resolves symbolic-link components. | Actual directory; do not share private path. |
| `df -Pk "$HOME"` | R: GNU `df` checks the filesystem containing HOME; `-P` uses portable output format, `-k` uses 1,024-byte blocks, and quotes preserve the argument. | Available space ≥102,400 KiB is required before fixture creation. Verify HOME is approved local storage. |

R = read-only inspection, although inspection may affect cache or access timestamps. These commands do not create a sandbox. Check command identity and local documentation; do not guess an unsupported flag or automatically install missing tools.

## 7. Mandatory safety contract

Read this before every live exercise. Detailed setup is provided in Lesson 03 and the approved fixture procedures in the guided lab.

### 7.1 Resource and authorization limits

| Control | Teaching limit |
|---|---|
| Account | Ordinary authorized user; no root, administrator shell or `sudo`. |
| Workspace | New empty privately owned directory on approved local storage; no shared/synced/network/host-mounted paths, other users, symbolic links or junctions. |
| Files | At most 64 files, each at most 16 KiB, total logical data including outputs at most 2 MiB. |
| Free space | At least 100 MiB (102,400 KiB) before creating fixtures. |
| Search and preview | Search depth at most three levels; preview at most 20 lines; only trusted small synthetic text. |
| Time and processes | Foreground observation up to 10 seconds, pager up to 30 seconds, sample job self-exits within 30 seconds; one sample sleep process at a time. |

These are conservative teaching limits, not universal OS guarantees. Do not stress CPU, allocate large memory, scan broad directories or spawn unbounded work.

### 7.2 Classify before running

| Class | Meaning | Example or action |
|---|---|---|
| R | Read-only inspection | Inspect help, sample data, or physical location. |
| S | Session-local state | Change the current shell's working directory or temporary setting. |
| W | Workspace write | Create a verified new output or edit a disposable owned sample. |
| P | Bounded process action | Observe/control the one approved job you created. |

Prohibited: elevated commands, recursive or forced removal, wildcard deletion, raw device access, unknown script execution, persistent PATH/profile modification, package transactions, critical process/service control, and uploading real logs or secrets.

### 7.3 Preflight and stop conditions

Before any W or P action:

- Confirm the ordinary account, approved environment and physical workspace root with `pwd -P`.
- Verify command identity, version and supported options. Identify every source, destination and argument.
- Inspect exact existing operands with `ls -ld --` followed by the explicit path; inspect the parent for new paths. Verify ownership, type, absence of links and expected content.
- For new outputs, verify the destination is absent, including dangling links. Use distinct names in `out/`, not the source as the output.
- Confirm budget, expected effects, intended result and permission. Only use one reviewed command at a time.
- Inspect status and actual result. If the path, status, prompt, output or permission differs from the expectation, stop. Do not blindly retry.

On unexpected behavior, preserve a sanitized diagnostic, check location and inputs, then consult help or obtain authorized support. Exit an approved pager with `q`. Ctrl+C may interrupt an owned foreground operation, but an interrupt is not a guarantee of termination. Do not signal an unidentified process. Prefer natural expiry of the bounded sample job.

Interactive confirmations and non-overwrite options are secondary guards. Bash `noclobber` helps protect existing regular files from `>` redirection, but is not an isolation boundary or substitute for path checks. Do not bypass it or intentionally overwrite input. Only append to explicitly verified disposable output when an exercise requires it.

### 7.4 Workspace setup

Complete Lesson 03 before executing the setup. The roadmap uses a fresh nested Bash (`bash --noprofile --norc`) from a trusted existing session; this avoids those startup files but does not sanitize all inherited state. Verify nonroot and approved HOME first. Its workspace is created using a unique `mktemp -d "$HOME/cli11.XXXXXXXX"` template, recorded as `ROOT`, and physically verified. The selected recipe also sets C locale, noclobber, default glob options and a restrictive creation mask, with default pipeline status for initial exercises.

Do not improvise the recipe if a step fails, reuse an existing workspace, or run it in a different shell. If HOME is not approved, obtain an authorized location or use a supplied trace. No fixture is created merely by reading this README.

## 8. Practical investigation and evidence

Each integration case has a separate fresh `ROOT` and the same logical layout:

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
├── out/               # initially empty
├── scratch/           # initially empty
└── scripts/
    └── report.sh
```

There are seven original files. Use only the exact case-specific supplied fixture bytes from the lab/project/review instructions. Do not create this tree within the curriculum or invent replacement input. Logs are fictional, ASCII-compatible UTF-8, LF terminated, no header, five fields separated by ASCII `|`: time (HH:MM), severity, service, illustrative status code and latency in milliseconds. No quoted delimiters, empty fields, embedded newlines or secrets.

ERROR means severity exactly ERROR, not a guessed interpretation of the status code. These small clean fixtures are suitable for learning line tools, not a general structured-data parser.

| Case | Role | Evidence rule |
|---|---|---|
| G | Guided | Predict each stage and verify against the supplied ledger. |
| I | Independent | Fresh input, commands and outputs; no copying G answers. |
| P | Assessed project | Fresh project input; demonstrate all acceptance criteria. |
| M | Fresh mastery | New case after project; work independently without copying answers. |

Preserve all seven original inputs. Validate initial and final hashes against the case ledger when supported, independently verify counts and calculations, and separate canonical output from diagnostics. A matching hash supports byte equality against a trusted reference; it does not establish origin or durable storage.

### 8.1 Evidence labels

| Label | Meaning |
|---|---|
| O | Actual learner observation with context, status and verification. |
| D | Documentation-supported statement. |
| C | Calculated or manually predicted result. |
| S | Supplied synthetic data or trace. |
| V | Independently tested reference behavior, not a learner observation. |
| I | Inference or hypothesis requiring corroboration. |
| U | Unavailable, unresolved or not performed. |

Case I and evidence label I are distinct: the first denotes the independent fixture; the second denotes an inference.

Record the environment/version, intended action, effect class, sanitized relative paths, expected output, observed or supplied output, immediate status, difference, independent check, and cleanup. Do not present supplied output as actual learner execution. Avoid screenshots of sensitive system information, full process listings, raw shell history or entire environment dumps.

## 9. How to study each lesson

1. Recall the relevant prerequisite without notes.
2. Explain the concept in your own words and draw a simple mechanism or trace.
3. Read the worked example and predict command identity, argument list, inputs, outputs, status and effects.
4. Check the operating environment and safety classification.
5. Execute only an approved bounded example, or explicitly use a supplied/manual alternative.
6. Check the result independently; diagnose any mismatch.
7. Complete a different independent exercise.
8. Update learning notes, mastery score and revisit needs.

Use a 0–2 scale: 0 = cannot explain or perform; 1 = needs guidance; 2 = independently demonstrates with reasoning and evidence. Do not average away a safety failure. For missing core live practice, record U and plan authorized remediation; do not claim full Bash competency.

### 9.1 Orientation exercise — predict before executing

The following three examples require no sample files or mutation. They are intended for an already approved interactive Bash environment. Do not execute them if that environment is unavailable. The `$` in `$?` is shell syntax, not a prompt.

| Command | Predict | Classification |
|---|---|---|
| `type cd` | Bash reports that `cd` is a shell builtin under the reference command-resolution assumptions. | R |
| `printf '%s\n' 'hello terminal'` | Prints one line containing `hello terminal`. | R |
| `pwd -P` | Prints the current physical directory; does not change it. | R |

Here `type` identifies command interpretation; `printf` formats output (`%s` substitutes the supplied string and `\n` emits a newline); `pwd -P` inspects location. In a fresh normal Bash, successful commands return zero. To inspect the `printf` status, run `printf '%s\n' "$?"` **immediately after** that command, before another command changes it. The expected output is `0` for success. Diagnostic wording, paths and command shadowing can differ; verify rather than assume.

### 9.2 Orientation completion checklist

- [ ] Pass the entry diagnostic.
- [ ] Locate all 27 file entries using this README's links/tree.
- [ ] Explain terminal versus shell versus OS process.
- [ ] Record an approved primary or fallback route.
- [ ] Explain the three orientation commands' effects without executing them.
- [ ] Explain why a private folder is not a security sandbox.
- [ ] Identify the preflight and stop conditions.
- [ ] Open learning notes and record readiness gaps.

## 10. Module completion gates

| Gate | Required outcome |
|---|---|
| Lesson mastery | All M outcomes at 2 independently; A outcomes explained; D topics deferred. |
| Guided G | All A–F task groups at 2, one documented safe failure/resolution, inputs unchanged. |
| Independent I | Every essential task at 2; evidence accepted, all safety gates passed. |
| Formative practice | At least 43/51 and all designated critical questions correct. |
| Project P | 24/24 across 12 criteria, plus safety and evidence hard gates. |
| Final knowledge | At least 18/20 and every marked critical item correct. |
| Fresh M practical | 16/16 across eight tasks and all hard gates. |
| Readiness | All mandatory live Bash gaps resolved, verified notes/artifacts retained, no unplanned mutations or jobs left. |

Core live competencies include workspace establishment, navigation and file operations, literal and regex searches, pipelines/streams/status, quoting and environment, approved script inspection/execution and re-verification. Document-supported optional alternatives may establish conceptual competence for platform-dependent pager, permissions, resource metrics, job or package details. They do not replace the required core live tasks.

If a gate fails, return to the corresponding lesson, diagnose the gap, complete a fresh equivalent task and reassess. Do not advance on the basis of study hours or copied output.

## 11. Engineering relevance and boundaries

| Engineering area | How the current skill transfers |
|---|---|
| Software engineering | Navigate repositories, inspect files, run tools and verify exit status. |
| Data engineering and architecture | Inspect sample datasets, validate input scope, count records and reason about pipelines. |
| Backend and distributed systems | Understand application arguments, child processes, stdout/stderr and service diagnostics. |
| DevOps, SRE and platform engineering | Read command help, reason about repeatability, least privilege, failure handling and resource scope. |
| ML and deep learning | Inspect experiment inputs/logs and understand CPU, RAM and storage observations. |
| MLOps and ML platforms | Verify CLI task contracts, artifacts and pipeline outcomes. |
| Generative AI and LLM engineering | Inspect safe local configuration, logs and inference workload observations. |
| Agentic AI | Understand argument validation, tool authorization, output checking and why untrusted log strings must never become executable instructions. |
| AI infrastructure | Recognize host/guest boundaries, resource metrics and later capacity concerns. |
| Full-stack AI and solution architecture | Use reproducible development workflows and communicate bounded engineering evidence. |

The later modules on programming and runtime foundations, networking, security, virtualization, GPU architecture, system performance, developer workstation readiness and integrated assessment provide their own dedicated depth. Do not assume those modules have already been completed.

The separate `02-Linux_Fundamentals/` stage expands system administration, shell scripting, networking, services, text processing, secure remote access and performance troubleshooting. This introductory module supplies readiness, not a shortcut past that stage or the remaining Stage 0 requirements.

## 12. Small glossary

| Term | Meaning |
|---|---|
| CLI / GUI | Command-line interface / graphical user interface. |
| Terminal emulator | Application providing a text interaction endpoint. |
| Shell | Command interpreter; Bash and PowerShell are examples. |
| Console | Physical or logical system console, or colloquially a terminal interface. |
| Kernel | Core OS component managing resources and providing mechanisms for programs. |
| CWD / ROOT | Current working directory / the recorded private workspace root in this module. |
| PID | Process identifier; not a permanent identity. |
| stdin / stdout / stderr | Standard input / standard output / standard error. |
| File descriptor | Process-local numeric reference to an open object in the Unix model. |
| Exit status | Numeric completion information from a command or shell operation. |
| Pipeline | Connection of command output to another command's input under applicable shell semantics. |
| Glob | Shell pathname-matching pattern, distinct from a regular expression. |
| PATH | Search-path variable used for eligible executable lookups. |
| Least privilege | Use only the access necessary for the authorized task. |
| WSL / VM | Windows Subsystem for Linux / virtual machine. |
| Fixture | Controlled, known sample data and files used for reproducible practice. |

## 13. Next learning step

Complete the orientation checklist, then open [learning-notes.md](learning-notes.md) to establish your ongoing journal before studying [Lesson 01](01-terminal-shell-console-and-command-line-interfaces.md).

Do not move to the next module until all applicable completion gates are satisfied and the next step is explicitly authorized.
