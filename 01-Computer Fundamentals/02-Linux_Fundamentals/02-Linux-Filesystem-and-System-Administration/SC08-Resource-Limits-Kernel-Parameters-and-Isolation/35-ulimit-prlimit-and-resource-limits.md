# 35 — `ulimit`, `prlimit`, and Linux process resource limits

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/`  
**Scheduled file:** 37/70 · Lesson identifier: 35

## 1. Purpose, prerequisites and learning outcomes

Imagine a data worker that reads hundreds of dataset shards, writes results and communicates with a local service. It starts successfully, but later reports `Too many open files`. The machine still has free memory and disk space. Why can a program fail when the machine has spare resources? Linux enforces several different kinds of resource boundaries; the process may have reached one of those boundaries without exhausting the machine.

This lesson teaches the process resource-limit mechanism (rlimits), not general performance tuning. You will learn to find the actual limit of a process, interpret its units, distinguish capacity from consumption, and apply a reversible reduction to a child process. You will not raise host limits, stress the machine or modify service policies.

| Prerequisite | Reuse |
|---|---|
| [Process identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | UID, effective identity, process context. |
| [Special permission bits](../SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) and [least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Different privileges and why root is not a suitable ordinary test identity. |
| [Virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `/proc` as a live kernel interface. |
| [Storage capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Disk capacity and actual consumption are different from configured limits. |
| [Custom systemd services](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) and [journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Launch context, service process, diagnosis by evidence. |
| [Scheduled jobs](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) and [system time](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | Noninteractive execution contexts and wall time versus elapsed or CPU time. |
| Stage 0 and Module 01 | Processes, fork/exec concepts, memory and virtual address space, file I/O, shell built-ins, subshells, redirection, status checks and binary units. |

**Entry diagnostic:** explain a PID versus UID; predict what happens to an ordinary shell variable changed in parentheses; describe the difference between RAM, virtual memory and disk; explain why a process with an open file needs a handle; convert 4 KiB to bytes. If any answer is unclear, revisit the corresponding upstream material. Do not proceed to a mutation until you can identify the current process and scope of the operation.

After studying this file, you should be able to:

- Draw the kernel resource-limit model, including inheritance and enforcement.
- Explain the soft limit, hard limit, infinity representation and privilege requirements.
- Inspect and cross-check limits using Bash, util-linux `prlimit` and procfs.
- Interpret file descriptor, CPU, file size, process/thread, address-space, stack, locked-memory and core-dump limits.
- Calculate units correctly, including the difference between Bash's normal and POSIX modes.
- Safely reduce a soft limit for a short-lived child, verify the child and prove the parent remains unchanged.
- Distinguish process limits from group-level controls and machine capacity; diagnose likely causes from supplied evidence.
- Explain the different launch paths through shells, PAM sessions, services and scheduled jobs.

**Study plan (proposed):** 2–3 hours plus remediation; theory → prediction → local manual → observational commands → child-only experiment → simulated incident → independent exercise → mastery review. No cloud, GPU, new packages or paid resources are needed if Bash is available.

**Evidence convention:** D = documented behavior; I = illustrative values, calculations and outputs; S = simulated incident; E = actual observation in an identified environment; P = pending practical verification. All outputs in the lesson are I/S unless you independently collect E. Reading this file does not demonstrate practical mastery.

## 2. Resource limits: the operating-system mental model

### 2.1 Resources, consumption and limits

A resource is something a program needs to operate. Examples include file descriptors, address space, processor time and permission to create another thread. A limit is a rule that constrains a particular activity. It is not an allocation, a reservation, a measurement, or an entitlement to consume all of the stated amount.

For example, if a process has a soft file descriptor limit of 256, Linux has not opened 256 files for it. The process may hold only 8 descriptors. It still has to compete for kernel objects and may hit other constraints. Conversely, a process can retain descriptors that were opened before its limit was reduced. A low limit is not an automatic reclamation tool.

| Concept | Example (I) | Question answered |
|---|---|---|
| Actual consumption | 48 file descriptors held | What is the workload using now? |
| Soft limit | 256 | What boundary applies to ordinary future operations? |
| Hard limit | 4096 | How far can an ordinary process raise its soft limit? |
| Group control | Memory cap for a worker group | What combined workload constraint applies? |
| Machine capacity | Available RAM or filesystem blocks | What resources does this environment have? |

An rlimit is recorded in the kernel as a process attribute. Different resources have different enforcement mechanisms. Linux threads within one process share the limits; an independent child gets an inherited copy. Some limits, notably `RLIMIT_NPROC`, use accounting across a real UID even though each caller has its own limit value. Do not mistake every rlimit for a private per-process usage counter.

### 2.2 Soft and hard limits

For a given resource, think of the pair `(soft, hard)` as two values with the invariant:

```text
0 <= soft <= hard
```

Infinity is a special representation rather than a very large ordinary number. `RLIM_INFINITY` in the kernel API can be displayed as `unlimited` by the tools. It means that this particular rlimit is not imposing a finite cap, not that resources are infinite. Physical capacity, other limits and policy still apply. Do not configure unlimited values for this course.

```text
       hard ceiling 4096  ----------------------
                          range of permitted soft values
       soft limit   256   ----------------------
                          ordinary operating region
       zero                ----------------------
```

An ordinary process may adjust its own soft limit within its hard ceiling; it can reduce its hard ceiling too, but may be unable to raise it again. Linux generally requires `CAP_SYS_RESOURCE` in the initial user namespace for unrestricted changes to the hard limit, subject to resource-specific constraints. Root inside a container is not necessarily privileged in the host namespace. Permission to modify another process has additional identity/capability checks. This lesson does not exercise such changes.

**Worked example (I):** Starting pair `(256, 4096)`:

| Requested pair | Normal unprivileged result | Reason |
|---|---|---|
| `(128, 4096)` | permitted | Reduces only soft limit. |
| `(512, 4096)` | permitted in principle | Within existing hard ceiling; not a lab instruction to raise it. |
| `(4097, 4096)` | rejected | Soft exceeds hard. |
| `(128, 128)` | may succeed | Lowers hard ceiling; future ordinary restoration to 4096 is not possible. |
| `(256, 8192)` | not ordinarily permitted | Raises hard ceiling. |

The kernel can reject a change for other reasons too. The table isolates the pair constraints; it does not promise that a given shell, capability set or platform supports every change.

### 2.3 How the kernel enforces limits

A process calls library functions that eventually request kernel operations. Linux exposes `getrlimit` and `setrlimit` for the calling process, and `prlimit` for querying or setting a selected process subject to permission checks. At an appropriate operation, the kernel compares the request or accumulated use to the relevant rule. Some resources return errors; others generate signals. The exact rule matters.

```text
Application / shell
  |  open file / allocate address space / create task
  v
Kernel operation
  |  consult caller's resource limits + other relevant rules
  |  check credentials, global capacity and workload controls
  +--> operation permitted --> resource may be acquired
  +--> operation denied    --> error / signal / application handling

Separate management path:
  ulimit (shell builtin) / prlimit (external utility)
      --> kernel limit API --> process soft/hard attributes
```

A successful limit-setting command only proves the request was accepted, not that a workload is healthy. Verify the resulting values through an independent interface and inspect actual application results.

### 2.4 Inheritance: why the launch path matters

A child created through `fork` inherits the parent's limit values. Replacing its program through `execve` preserves those values. Changes in the child do not normally propagate back to the parent or already-running sibling processes. Threads of the same process share the attributes, however; a thread changing them can affect its peer threads.

```text
Parent shell          soft=256, hard=4096
  | fork
  +-- child shell     soft=256, hard=4096
  |     | lower soft to 64
  |     +-- exec app  soft=64, hard=4096
  |
  +-- existing sibling soft=256, hard=4096 (unchanged)

After child exits: parent remains 256/4096.
```

This explains why running an external utility to set its own limits cannot modify the calling shell. It also explains why the limit visible in your terminal may be unrelated to a daemon that was launched by systemd hours earlier. A shell is only one possible parent. A PAM-enabled login session, cron daemon, systemd manager or container runtime can provide different initial settings.

In Bash, parentheses create a subshell environment. `$$` is still the original invoking Bash PID inside many subshell constructs. `$BASHPID` identifies the current Bash process. For an independent kernel observation use `/proc/$BASHPID/limits` in the actual child; do not accidentally inspect the parent using `$$`. `/proc/self` is resolved for the process opening it: `cat /proc/self/limits` reports `cat`'s own limits, usually inherited from the shell, not a direct snapshot of the shell itself.

## 3. File descriptors and file-handle budgets

### 3.1 What a file descriptor represents

A file descriptor (FD) is a nonnegative integer used by a process to refer to an open resource. It can represent a regular file, directory, pipe, socket, terminal or other supported kernel object. The descriptor table is distinct from the inode and the underlying open file description. Several descriptors can refer to the same open file description; a child can inherit descriptors; separate opens of the same file need not share file position.

```text
Process descriptor table        Kernel open objects
  0  stdin ------------------> terminal or input pipe
  1  stdout -----------------> output stream
  2  stderr -----------------> error stream
  3  dataset ----------------> open file description --> inode/data
  4  socket -----------------> socket object
  5  duplicate of 3 ---------> same open file description as 3
```

The common standard descriptor numbers are 0, 1 and 2, but they may be closed or redirected by a launcher. A pipe generally needs two descriptors when both ends are created in one process. Network connections often use descriptors too. A process can use many descriptors even when it has very few distinct ordinary files open.

`RLIMIT_NOFILE` constrains the descriptor number space: the numeric limit is one more than the highest descriptor number that an ordinary new allocation can use. With a limit of 64, ordinary allocation is constrained to 0 through 63. Existing descriptors above the new boundary can survive a reduction. Since Linux 4.5 this limit also constrains certain descriptors an unprivileged process passes in flight via UNIX-domain sockets. Do not infer a count of currently usable slots merely from `64 - current descriptor count` without considering descriptor numbers, shared references and other constraints.

### 3.2 Worked budgeting example

Consider a hypothetical dataset worker with soft limit 256 and no unusual inherited high-number descriptors. Suppose we budget:

| Component | Assumed descriptors |
|---|---:|
| Standard streams | 3 |
| Logs and runtime files | 9 |
| Concurrent network connections | 32 |
| Temporary pipes and control channels | 12 |
| Safety margin | 40 |
| Total reserved in this model | 96 |

The arithmetic is `3 + 9 + 32 + 12 + 40 = 96`, leaving `256 - 96 = 160` slots in this simplified planning model. If a shard requires two simultaneous descriptors, `floor(160 / 2) = 80` shards is a theoretical maximum under these assumptions. A concurrency target of 60 shards uses 120 of those slots, leaving 40 additional slots within the model. This is **not** a measured capacity or an operational recommendation. Real libraries may open more files, pool connections, create additional threads or reserve descriptors. Measure actual peaks and preserve headroom.

Now suppose there are four independent worker processes, each with the same FD ceiling. The ceiling is not automatically divided by four. Each process can have its own descriptor table and inherited rlimit. The total possible references can be much greater than one process's limit, and the host has separate kernel constraints. Conversely, threads in one process typically share the descriptor table, so four threads are not four independent budgets.

### 3.3 Failure modes and evidence

- `EMFILE`: the caller cannot allocate another descriptor under its process limit. Often rendered as `Too many open files`.
- `ENFILE`: a system-wide open-file constraint is encountered. Often rendered as `Too many open files in system`.
- `EBADF`: a bad or closed descriptor, not evidence of a high descriptor count.
- An application may wrap these failures in its own message; the actual errno or traceback is stronger evidence than a vague string.

Opening a file can fail for many unrelated reasons (permissions, missing paths, storage failures). Confirm the exact process and operation. Linux also has `fs.nr_open`, a ceiling relevant to hard `RLIMIT_NOFILE` changes, and `fs.file-max`, a system-level file-handle control. They are different from a process limit and from the number of bytes on disk. Read-only awareness only; kernel tuning belongs to lesson 48.

Use bounded read-only inspection of a **known authorized process**. `/proc/PID/fd` contains descriptor entries; the directory names are descriptor numbers. Access can be restricted and the listing changes while a process runs. Do not follow descriptor symlinks or dump targets from unrelated processes; they can reveal sensitive paths and sockets. For a busy process, repeated observation is a sample, not an exact time-series proof. Detailed FD leak diagnosis belongs to Module 05.

## 4. Other process resource limits and their units

The following table is scoped to Linux with Bash and util-linux. Options are resource selectors; commands without a value are queries. Use `help ulimit` and `prlimit --help` on the installed versions. Some selectors may be unsupported elsewhere. Bash size selectors below normally use 1024-byte units except as stated; `prlimit` generally reports underlying bytes for size resources. Always verify the displayed units, including POSIX mode.

| Kernel resource | Bash selector | `prlimit` selector | Typical unit and meaning | Possible symptom |
|---|---|---|---|---|
| `RLIMIT_NOFILE` | `-n` | `--nofile` | descriptor-number ceiling | EMFILE |
| `RLIMIT_FSIZE` | `-f` | `--fsize` | file size: Bash KiB normally, prlimit bytes | SIGXFSZ / EFBIG |
| `RLIMIT_CPU` | `-t` | `--cpu` | CPU seconds, not elapsed time | SIGXCPU, eventual SIGKILL at hard limit |
| `RLIMIT_AS` | `-v` | `--as` | virtual address space: Bash KiB, prlimit bytes | ENOMEM / failed mapping |
| `RLIMIT_DATA` | `-d` | `--data` | data segment and applicable allocations | ENOMEM |
| `RLIMIT_STACK` | `-s` | `--stack` | stack size | stack-growth failure, possible SIGSEGV |
| `RLIMIT_MEMLOCK` | `-l` | `--memlock` | bytes permitted to be locked under applicable accounting | failed memory locking |
| `RLIMIT_NPROC` | `-u` | `--nproc` | task/thread accounting for caller's real UID on Linux | EAGAIN on fork/task creation |
| `RLIMIT_CORE` | `-c` | `--core` | core dump size subject to dump configuration | missing/truncated core dump |
| `RLIMIT_RSS` | `-m` | `--rss` | resident-set limit field; not useful modern Linux RAM enforcement | do not diagnose RAM cap from it |

Additional selectors for signals, message queues, scheduling priority and realtime CPU time exist. They are awareness only; do not modify them. The scheduler's CPU-time controls, filesystem quotas and memory cgroups are different mechanisms.

### 4.1 CPU seconds versus wall time

A process consuming 5 seconds of CPU time over 20 seconds of elapsed time has not necessarily consumed 20 CPU seconds. Waiting for disk or network often uses little CPU. Threads can run concurrently: if two threads each use 3 CPU seconds in a 4-second elapsed interval, a simplified total is 6 CPU seconds, assuming no other CPU usage. `RLIMIT_CPU` accounts CPU time of the process, not a recurring CPU-rate allowance. At the soft threshold Linux can deliver `SIGXCPU`; continued consumption can eventually reach the hard threshold and be terminated. Do not demonstrate this by spinning a CPU or setting a tiny CPU limit. Use arithmetic and simulated evidence instead.

### 4.2 File size versus disk capacity

A file-size limit governs how large a file the process may extend, not total directory size or total write throughput. A process can still create multiple files within its individual file-size bound, and a filesystem can fill long before a large configured limit. A write that attempts to extend beyond the allowed size can receive `SIGXFSZ` and, if handled, fail with `EFBIG`; partial writes and application behavior matter. Do not generate large files or deliberately provoke termination.

**Worked conversion (I):** normal Bash `ulimit -Sf` reporting 8192 means 8192 × 1024 = 8,388,608 bytes = 8 MiB. In Bash POSIX mode `-f` and `-c` instead use 512-byte blocks, so 8192 represents 4,194,304 bytes = 4 MiB. The same numeric display is not necessarily the same configured byte value. `prlimit --fsize` and `/proc/PID/limits` normally show bytes; compare with the correct conversion. This is why `ulimit -f 8192` is not a universal 8 MiB prescription, even aside from the dangerous implicit both-limit setting.

### 4.3 Memory limits and misleading assumptions

Address space is the range of virtual addresses available to a process's mappings; physical memory is the RAM actually resident. A mapping can reserve addresses without immediately allocating all corresponding physical pages. `RLIMIT_AS` can reject a new mapping even when RAM is free; a memory cgroup can impose pressure or OOM handling even if `RLIMIT_AS` is large or unlimited. `RLIMIT_DATA` is narrower in purpose but also affects applicable mappings on modern Linux. Neither is a simple guarantee of a RAM reservation. `RLIMIT_STACK` constrains stack growth and can affect argument/environment space on Linux; it does not govern every application's entire heap. `RLIMIT_MEMLOCK` restricts memory locking for applicable operations; privileged behavior and accounting vary. Some AI runtime operations have additional driver or device constraints. GPU VRAM is not directly capped by these ordinary rlimits.

Example: 2 GiB address-space ceiling = 2 × 1024 × 1024 × 1024 = 2,147,483,648 bytes = 2,097,152 KiB. A process with 1.9 GiB of mappings may be unable to map another 0.2 GiB, even if the machine reports 16 GiB free. These are conceptual quantities, not a suggestion to set a 2 GiB limit or allocate memory. Modern Linux does not use `RLIMIT_RSS` as a general resident-memory limiter; inspect cgroup and memory evidence instead. Core dumps are also subject to dumpability, core pattern/handlers, storage and security; a core-size limit alone does not prove absence of sensitive dumps.

### 4.4 User task accounting

On Linux `RLIMIT_NPROC` is checked against the number of tasks (including threads) associated with the caller's real UID. A process with limit 128 may fail to create a task when other workloads of that UID already account for 128 tasks. Another UID has its own accounting. UID 0 and specified privileged capabilities are exempt from this check. A service account shared by unrelated jobs can therefore experience cross-job interference. Do not experiment by starting many processes or threads. A task-creation failure may also come from a cgroup PID cap, system-wide task limit, or memory constraints. Observe and diagnose; do not run fork bombs or change limits for an entire account.

## 5. Bash `ulimit`: inspection and safe scope

`ulimit` is a shell built-in, not a normal executable you should expect to locate at `/usr/bin/ulimit`. It can modify the shell's own limits, which descendants inherit. Its syntax is shell-specific. For this lesson use GNU Bash in its ordinary mode, with locally verified options.

```bash
type ulimit
help ulimit
ulimit -Sa
ulimit -Ha
ulimit -Sn
ulimit -Hn
ulimit -Sf
ulimit -St
ulimit -Sv
```

These queries are class R (read-only). `-S` selects soft, `-H` selects hard, `-a` lists all. `-n`, `-f`, `-t`, `-v` select specific resources. Omitting a value queries; Bash defaults to soft for queries and to the file-size resource when no resource selector is present. An unqualified setting in Bash can set both soft and hard limits: never omit `-S` for a deliberate soft-only exercise. `ulimit -n` is not the same operation as `ulimit -n 64`. The former queries; the latter changes both limits. Do not execute the latter here.

Bash returns zero on a successful query or change and nonzero for errors, e.g. invalid arguments or denied changes. Capture `$?` immediately; a subsequent `printf` changes it. Output `unlimited` is a token, not a number; do not feed it directly to arithmetic. Do not parse human tables with fixed row positions or treat local `help` output as a universal standard. In Bash POSIX mode file/core sizes use 512-byte units; other shells may use different units and flags. Check `shopt -oq posix` if you need to distinguish Bash mode; a status of 0 indicates the option is enabled.

A query inside an existing shell is safe under the stated authorization rules. A change in the interactive parent can affect all future commands and possibly lock you out of useful shell operations. A change in a bounded child is class F here, provided it can only reduce soft limits, uses a non-root identity, and exits immediately. No startup file changes, hard-limit modifications or elevated commands are required.

## 6. util-linux `prlimit` and independent kernel observations

### 6.1 Query syntax

`prlimit` is a Linux utility supplied by util-linux where installed. It can query a selected PID or launch a command with limits. It is not the same as the kernel API despite the similar name. First inspect `command -v prlimit`, `prlimit --version` and `prlimit --help`. Missing tool: use Bash and procfs, record the prlimit skill as pending. Do not install packages on the primary host for this exercise.

```bash
prlimit --pid "$BASHPID"
prlimit --pid "$BASHPID" --nofile
prlimit --pid "$BASHPID" --nofile --noheadings --output SOFT,HARD
prlimit --pid "$BASHPID" --fsize --output RESOURCE,SOFT,HARD,UNITS
cat "/proc/$BASHPID/limits"
```

These inspect the current authorized Bash process, not a chosen stranger. At top-level Bash `$$` is also suitable; use `$BASHPID` for precise child scope. A command substitution can itself create a subshell: if you need to refer to the parent from within it, capture the target PID first in a variable. `prlimit` without an explicit target normally queries its own process (or applies to the command it launches). It may have inherited similar values; similarity does not prove that you queried the intended process.

Illustrative output (I):

```text
RESOURCE  SOFT  HARD UNITS
NOFILE     256  4096 files
```

And a corresponding procfs row (I):

```text
Limit                     Soft Limit  Hard Limit  Units
Max open files            256         4096        files
```

The rows describe the same kernel state for the same target and moment; they do not show how many files are open. Kernel procfs metadata is live; an exited process disappears, PIDs can be reused, namespaces change which PIDs are visible. Never apply a PID-based mutation merely because an earlier PID matched a process. Do not collect unrelated `/proc` information.

### 6.2 Modification semantics (learn the syntax; only run the gated child exercise)

The util-linux resource-option argument uses a colon to distinguish the two values:

| Form | Meaning | Safety in this lesson |
|---|---|---|
| `--nofile` | query | R |
| `--nofile=64:` | change soft only, keep hard | F only for a fresh bounded child after checks |
| `--nofile=:4096` | change hard only | not executed |
| `--nofile=64:4096` | set both | not executed |
| `--nofile=64` | set both to 64 | not executed; can irreversibly lower hard limit |

The following is syntax illustration, **not an instruction to run on an existing PID**: `prlimit --pid PID --nofile=SOFT:HARD`. Changing another process requires the kernel's applicable matching-credential rules or capability in the target's user namespace; hard-limit raises face further checks. Even with permission, a running service can be harmed by a limit change. The course intentionally avoids that path. Use the launch-command form with a soft-only lower value and a short-lived command instead (section 8). If the change or command fails, inspect error and exit status; success of the wrapper alone is not proof of the intended child state.

## 7. Launch policy, configuration files and other resource controls

### 7.1 Session policy versus service policy

Resource limits may originate from multiple launch contexts. This is an awareness section, not a host configuration recipe.

```text
Login service with PAM          systemd manager         scheduler/runtime
  | pam_limits if enabled         | unit Limit...=        | inherited / policy
  v                               v                        v
login shell -> child             service process          job process
       \_________________________  kernel rlimits  _______/
```

A PAM stack that invokes `pam_limits` can read `/etc/security/limits.conf` and appropriate `limits.d/*.conf` files. Distribution and PAM release determine lookup/precedence (newer versions may also have vendor directories). These settings apply to sessions that actually use that module; they do not automatically alter already-running processes or all services. The four-field syntax is domain, type, item, value. Example candidate on paper only:

```text
# I — example of syntax, not recommended values or an installable policy
labworker soft nofile 256
labworker hard nofile 512
```

Here a fictional login user's proposed starting soft and hard descriptor limits are 256 and 512. `nofile` uses descriptor units; other items have their own units (e.g. PAM file-size and memory fields are commonly KiB, CPU minutes). Do not assume the PAM CPU unit equals Bash seconds. Confirm `man limits.conf`, `man pam_limits` and the actual PAM service stack before any authorized change. User, group and wildcard domains differ; avoid broad defaults. Editing a file does not prove the policy applies. A new approved test login, actual target process observation and functional test would be required. No real PAM edits or new accounts are part of this lesson.

A systemd service can receive limits through `[Service]` directives such as `LimitNOFILE=`, `LimitCPU=`, `LimitAS=`, `LimitFSIZE=` and `LimitNPROC=`. It can use a single value for both limits or an explicit soft:hard pair; supported time and size suffixes differ by directive. Manager defaults and user-manager inherited ceilings also matter. An illustrative paper fragment:

```ini
# I — fragment only, not an installable unit or recommended production setting
[Service]
LimitNOFILE=256:512
```

This proposes a service launch policy. It does not change an already-running process merely by being saved or reloaded. Changes require approved configuration review, manager reload where relevant and a controlled new process launch, followed by actual process and functional verification. User managers cannot arbitrarily exceed inherited hard limits. Applications may adjust their own soft limits within their ceiling after launch. Configured values, manager-reported properties and actual process state can differ. Do not restart or reconfigure any service for this lesson.

For an authorized test unit created under lesson 47, the read-only diagnostic pattern is `systemctl --user show UNIT -p MainPID -p LimitNOFILE -p LimitNOFILESoft` after replacing the placeholder UNIT with the exact known unit name. Do not paste literal placeholders. A zero MainPID or vanished process means there is no live main process to inspect. When a real authorized PID exists, correlate its identity and observation time with `/proc/PID/limits` and journal evidence. No system-manager bus: mark this live competency pending and use simulated evidence. Never query arbitrary production units or assume a terminal `ulimit` changes them.

### 7.2 Process limits versus cgroups

A cgroup organizes workloads in a hierarchy and applies accounting and controls to groups of tasks. Rlimits constrain operations under process attributes (with specific shared-account rules). The two coexist.

| Question | Resource limits | Cgroup controls |
|---|---|---|
| How many descriptor numbers may a process allocate? | `RLIMIT_NOFILE` | No general equivalent FD-count cap in common cgroup v2 controllers |
| How much address space can a process map? | `RLIMIT_AS` | Memory controller accounts charged memory, not a simple virtual-address ceiling |
| How much memory may a workload group use? | Not a group RAM budget | `memory.max`, subject to controller semantics |
| How many tasks may a group have? | `RLIMIT_NPROC` uses real UID accounting | `pids.max` limits group tasks |
| CPU time over process lifetime versus CPU allocation per interval | `RLIMIT_CPU` | `cpu.max` bandwidth control |

Consider two workers under a group memory budget of 512 MiB. Each might have an address-space rlimit of 2 GiB. The workload can still encounter group memory pressure when the charged memory approaches the group boundary. Conversely, a worker may fail an address-space allocation while the group remains well below its cap. A namespace changes the visible view of resources; it is not itself a resource budget. Full cgroup controls and namespaces are owned by [lesson 36](36-cgroups-namespaces-and-container-resource-awareness.md); runtime kernel parameters belong to [lesson 48](48-kernel-parameters-and-sysctl-awareness.md). Do not modify either in this lesson.

## 8. Guided practical work: observe, lower, verify, restore by exit

### 8.1 Admission, resource budget and stop rules

Use a dedicated normal-user Bash session in an authorized disposable Linux VM or a normal-user Linux-native private environment for the child-only exercises. No root, sudo, host mounts, package installation, background jobs or live service modifications. Confirm the environment and authorization first. An ordinary directory is not a security sandbox for untrusted code. Use only the provided trusted commands and synthetic fixture. Limit the exercise to one tiny script, a few short commands, no deliberate exhaustion and no workload exceeding seconds of normal execution. Do not run it inside an important active shell or automation runner. If any precheck fails, stop; use paper simulation and mark the affected live gate pending.

| Operation | Class | Risk and recovery |
|---|---|---|
| Query own limits and procfs | R | Read only; redact identity and process metadata. |
| Create a private synthetic fixture and script | F | Small owned files only; remove exact paths after verifying directory. |
| Soft-only child reduction to 64 when both current limits permit it | F | Child startup could fail if environment has unusual inherited descriptors; stop, child exit restores parent scope. |
| `prlimit` command-mode soft-only child launch | F | Same gate; verify parent unchanged, never target external PID for writes. |
| PAM, service or hard limit modifications | V/H, not executed | Require separate guest approval and recovery; paper plans only. |

Preflight in a dedicated Bash shell:

```bash
uid=$(id -u) || exit 1
test "$uid" -ne 0 || { printf 'STOP: non-root required\n' >&2; exit 1; }
type ulimit
printf 'Bash version: %s\n' "$BASH_VERSION"
ulimit -Sn
ulimit -Hn
cat "/proc/$BASHPID/limits"
```

Confirm Bash and readable procfs. Record actual initial values privately. If `prlimit` is available, query the same target and compare; a mismatch needs investigation before proceeding. If the soft or hard value is below 64 or cannot be interpreted, stop rather than raise it. If it is exactly 64 the exercise can demonstrate inheritance but not a reduction; record the no-op honestly. A finite hard ceiling need not be changed. Do not lower the value further to manufacture a change.

### 8.2 Observe a bounded FD example without exhausting resources

In a fresh dedicated non-root shell, create a private fixture (confirm the physical home is approved and Linux-native first):

```bash
cd -- "$HOME" || exit 1
pwd -P
# Visually confirm the approved physical home before proceeding.
umask 077
LAB=$(mktemp -d -- "$HOME/rlimit-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'synthetic sample\n' > sample.txt || exit 1
```

The file is 17 bytes including newline. Open one read descriptor in a child, read one line and close it. Only a single synthetic file is accessed; no loop opens files.

```bash
(
    exec 9<sample.txt || exit 1
    IFS= read -r sample <&9 || exit 1
    printf '%s\n' "$sample"
    exec 9<&-
)
```

Expected (I): `synthetic sample`, exit zero, no descriptor opened in the parent by this child. Verify the file still contains the original bytes. The chosen FD 9 belongs only to this disposable child; the command may replace an inherited FD 9 in that child, which is why the exercise must not run in a critical execution context. No stress or forced limit failure is necessary.

### 8.3 A guarded, independently verifiable child-limit experiment

The following script is a complete guided implementation. Save exactly as `check-limits.sh` in the new private fixture using an editor. Run with `bash check-limits.sh`, not `source check-limits.sh` (sourcing executes in your shell). This script checks the soft/hard pair, lowers only the soft FD boundary of a subshell, checks kernel procfs, confirms inheritance across a new Bash executable, optionally checks `prlimit` separately, and verifies the original pair after the subshell. It rejects insufficient limits rather than raising them. No persistent settings are changed.

<!-- BEGIN GUIDED SCRIPT -->
```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C

fail() { printf 'FAIL: %s\n' "$*" >&2; exit 1; }
uid=$(id -u) || fail 'cannot determine identity'
[[ $uid =~ ^[0-9]+$ && $uid != 0 ]] || fail 'non-root required'
[[ -n ${BASH_VERSION:-} ]] || fail 'Bash required'

# Only accept the expected Bash numeric or unlimited representation.
at_least_64() {
    [[ $1 == unlimited ]] && return 0
    [[ $1 =~ ^[0-9]+$ ]] || return 1
    # Avoid arithmetic overflow from arbitrary strings: normalize leading zeros
    # and compare decimal lengths before a small integer comparison.
    local n=$1
    while [[ $n == 0* && ${#n} -gt 1 ]]; do n=${n#0}; done
    [[ ${#n} -gt 2 ]] && return 0
    (( 10#$n >= 64 ))
}

before_soft=$(ulimit -Sn) || fail 'cannot read soft limit'
before_hard=$(ulimit -Hn) || fail 'cannot read hard limit'
at_least_64 "$before_soft" || fail 'soft below 64 or unknown'
at_least_64 "$before_hard" || fail 'hard below 64 or unknown'

(
    ulimit -Sn 64 || fail 'soft-only change rejected'
    [[ $(ulimit -Sn) == 64 ]] || fail 'child soft mismatch'
    [[ $(ulimit -Hn) == "$before_hard" ]] || fail 'child hard mismatch'

    child_pid=$BASHPID
    # /proc row: Max open files SOFT HARD files
    kernel_pair=$(awk '$1=="Max" && $2=="open" && $3=="files" {print $4, $5}' \
        "/proc/$child_pid/limits") || fail 'procfs query failed'
    [[ $kernel_pair == "64 $before_hard" ]] || fail 'kernel pair mismatch'

    # An external Bash instance inherits the child limits. Bypass startup files.
    inherited=$(env -u BASH_ENV -u ENV bash --noprofile --norc -c 'ulimit -Sn; ulimit -Hn') \
        || fail 'descendant query failed'
    [[ $inherited == $'64\n'"$before_hard" ]] || fail 'descendant pair mismatch'

    if command -v prlimit >/dev/null 2>&1; then
        pair=$(prlimit --pid "$child_pid" --nofile --noheadings --output SOFT,HARD) \
            || fail 'prlimit query failed'
        read -r psoft phard extra <<< "$pair"
        [[ $psoft == 64 && $phard == "$before_hard" && -z $extra ]] \
            || fail 'prlimit pair mismatch'
        printf 'prlimit query: verified\n'
    else
        printf 'prlimit query: pending (tool missing)\n'
    fi
    printf 'child soft=64; hard preserved; descendant verified\n'
) || fail 'child experiment failed'

[[ $(ulimit -Sn) == "$before_soft" ]] || fail 'parent soft mismatch'
[[ $(ulimit -Hn) == "$before_hard" ]] || fail 'parent hard mismatch'
if [[ $before_soft == 64 ]]; then
    printf 'baseline already 64: no reduction demonstrated\n'
fi
printf 'parent limits preserved\n'
```
<!-- END GUIDED SCRIPT -->

Before running, confirm `awk` is available (`command -v awk`) and that `/proc` is readable. The script uses Linux procfs and GNU-compatible `env -u`; if not available, do not improvise privileged workarounds. Run:

```bash
bash -n check-limits.sh || exit 1
before_soft=$(ulimit -Sn) || exit 1
before_hard=$(ulimit -Hn) || exit 1
bash check-limits.sh
rc=$?
printf 'script status=%s\n' "$rc"
ulimit -Sn
ulimit -Hn
```

Expected (I), when the tool is present and all checks succeed:

```text
prlimit query: verified
child soft=64; hard preserved; descendant verified
parent limits preserved
script status=0
```

Compare the last two values to your own saved baseline; do not simply trust the script's messages. If the script exits nonzero, stop subsequent practical steps, preserve the diagnostic, and investigate. A missing prlimit is explicitly pending even if script returns zero. If baseline equals 64, reduction itself is not demonstrated. The test validates values and inheritance, not the enforcement boundary by exhausting descriptors.

**How the script works:** `at_least_64` checks an exact token or a nonnegative decimal string, avoiding unsafe arithmetic on `unlimited` and avoiding large-number overflow. It does not assume unlimited means an operational allowance. `ulimit -Sn` targets only the soft FD limit. `child_pid` captures the real subshell PID before command substitution. `awk` selects the exact kernel row rather than relying on an arbitrary line number. The descendant Bash runs without startup files and with `BASH_ENV`/`ENV` removed, reducing unexpected startup changes. `read` splits the two displayed values and detects unexpected extra fields. Each check returns a diagnostic on mismatch. The outer script exits normally, and the shell that invoked it is independently checked by the learner. The checks are not a defense against a malicious shell or hostile local environment.

### 8.4 `prlimit` launch mode: same idea, different interface

Run only after section 8.3 passed, the same baseline gates still hold and local `prlimit --help` confirms command mode and soft-only syntax. If baseline values are below 64, unknown, or tool absent, skip. Use the same dedicated shell; the launch command does not use `--pid` for modification.

```bash
prlimit --nofile=64: env -u BASH_ENV -u ENV bash --noprofile --norc -c '
    soft=$(ulimit -Sn) || exit 1
    hard=$(ulimit -Hn) || exit 1
    printf "child soft=%s hard=%s\n" "$soft" "$hard"
    cat "/proc/$BASHPID/limits"
'
rc=$?
printf 'launch status=%s\n' "$rc"
ulimit -Sn
ulimit -Hn
```

Expected (I): child soft 64; hard unchanged; matching procfs row; parent matches its original pair. The `env` and new Bash inherit the requested child setting. If the executable cannot start or the query fails, stop, do not increase the limit or rerun as root. Record the actual outcome separately from wrapper status. No PID-targeted modification was performed.

### 8.5 Bounded negative test and cleanup

For a safe negative test, use **only** a valid child launch with a lower pre-existing soft limit, without trying to exhaust it. This is optional and only after the main exercise passes with a baseline of at least 64. A short-lived Bash with soft limit 32 launches the guard script, which should refuse to increase to 64. Do not use a smaller limit or start a workload.

```bash
(
    ulimit -Sn 32 || exit 1
    bash check-limits.sh
    result=$?
    printf 'guard test status=%s\n' "$result"
    [[ $result -eq 1 && $(ulimit -Sn) == 32 ]]
)
```

Expected (I): `FAIL: soft below 64 or unknown`, then `guard test status=1`. The enclosing child status should be zero if its final check succeeds. Verify the parent separately and rerun the original guided experiment only if baseline remains intact. If startup or some other check fails, the same status is not sufficient: the diagnostic must match the expected guard. This tests admission logic, not kernel enforcement of a limit. It creates no extra files, and no service or global change is made.

Collect minimal redacted evidence, then remove only the exact files created in the fixture. First verify `pwd -P` equals the recorded private LAB path, that the directory contains only the two expected files and neither is an unexpected link or directory. If anything differs, stop and inspect; do not recursively delete. Then:

```bash
rm -- sample.txt check-limits.sh || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
[[ ! -e $LAB ]] && printf 'fixture removed\n'
```

Do not run cleanup against a reused variable or a different directory. Exit the dedicated lab shell; do not close the primary workstation's terminal by accident. There is no hard-limit or persistent configuration rollback because none was modified. The recovery action for a child failure is to let it exit and verify the parent's values. If an unintended parent hard limit was changed, stop and start a new authorized session from a known launcher; do not try to restore by escalating privileges. Record unexpected results and ask the environment owner for help if necessary.

## 9. Troubleshooting: diagnose before changing a limit

### 9.1 Evidence-driven workflow

1. Identify the workload, exact failing operation, time, user, process and launch path; distinguish a current process from a previous failed instance.
2. Collect the exact error from a scoped log or supplied evidence. Redact names, paths, secrets and identifiers before sharing.
3. Read the affected process's limit pair using a trusted authorized inspection method. A terminal's values are not sufficient.
4. Compare actual use and the relevant units/threshold, keeping sampling limitations in mind.
5. Check other mechanisms: permissions, storage, group controls, global capacity, workload concurrency and application behavior.
6. Form a hypothesis and choose the smallest authorized remedy. For a leak, fix resource lifecycle rather than raising the ceiling to conceal it. For valid concurrency requirements, measure and review a scoped budget before any owner-approved policy change.
7. Verify both the changed configuration and functional outcome; compare baseline, error rate, resource use and cleanup. A temporary relief from an error does not establish that a root cause has been resolved.

### 9.2 Guided simulated incidents (S)

**Case A — data worker:** A process with soft FD limit 128 and hard 4096 reports EMFILE. A sampled descriptor list shows 127 descriptors and the application repeatedly opens input shards without closing them. The shell from which the operator connects has soft limit 1024. The correct next step is to verify the worker's own descriptors and closure behavior. The terminal value is irrelevant. The sample is suggestive, not proof that the next allocation was blocked: timing, descriptor numbers and current usage can differ. Reproduce with a tiny controlled test in a later programming exercise and fix close/lifecycle logic. Do not raise the limit by default.

**Case B — training preparation:** A mapping operation fails ENOMEM. The process has a 2 GiB address-space limit, maps about 1.9 GiB, and requests another 300 MiB. A group memory report shows plenty of room. Convert to consistent units; the requested mapping may exceed its address-space ceiling. Check mapping type, process architecture and competing constraints. This is not necessarily system OOM or GPU VRAM exhaustion. No allocation test is required here.

**Case C — scheduled batch job:** A job works in a terminal but fails at night when opening sockets. Compare its actual launch context with the terminal: cron's daemon and job may inherit different limits and environment. Review the job's own error and limit observation, not the interactive shell. Do not change cron configuration for this incident exercise. Lesson 31 owns scheduled-job setup.

**Case D — worker cannot spawn:** A real UID's task count is 126, configured NPROC soft limit is 128 and a service tries to create several threads. The service's cgroup may separately be capped at 64 tasks. EAGAIN is compatible with multiple causes. Inspect both boundaries, identify accounting scope and actual failure time. A service-specific group cap and a UID-wide count answer different questions. No spawning loop or privilege bypass.

**Case E — file-write failure:** A process with file-size cap 8 MiB tries to extend a 7 MiB file by 2 MiB. The final requested size is 9 MiB, exceeding the cap. It may receive partial progress or a signal/error depending on the write and handling. If the application instead reports ENOSPC, inspect disk/inode capacity and quota; do not assume the configured limit is responsible. Never test this on an important file.

| Symptom | Candidate mechanisms | Safe discriminating evidence |
|---|---|---|
| Too many open files | FD boundary, leak, concurrency | errno, actual target limit, sampled descriptor usage |
| Too many open files in system | global file objects | authorized global inventory and kernel logs; escalate |
| Cannot allocate memory | AS/DATA cap, RAM/cgroup pressure, allocation failure | actual process pair, mapping summary, scoped group/OS evidence |
| Resource temporarily unavailable | NPROC, cgroup pids, system task cap, other causes | real UID accounting and group scope; no stress |
| File too large | FSIZE, filesystem/operation-specific limits | actual file size, units, errno |
| Killed | signal, CPU hard boundary, OOM, operator action | exit/signal and correlated logs; do not infer solely from status 137 |
| Core file absent | CORE, dumpability, handler, storage or policy | configured dump policy; never generate core dumps to learn |

### 9.3 Change review and rollback (paper plan only)

For an owner-approved service change in a future disposable guest: record exact unit, user, version, current launch configuration and observed process pair; define a measured need and expected concurrency; estimate group and system impact; preserve original configuration and verify recovery console/snapshot; review a narrow candidate; validate with local documentation; plan controlled restart and health check; record rollback trigger, restore original configuration and validate the replacement process. A syntax-valid policy is not necessarily safe. Raising ceilings can worsen memory use or descriptor leaks. Lowering limits can block work. Rollback may not undo partial application writes or failed requests, so account for application data. This lesson deliberately does not execute these changes.

## 10. Compatibility and engineering applications

| Environment | Appropriate learning path | Limitation |
|---|---|---|
| Supported Linux VM | Full child-only experiment and read-only queries | Record actual shell/kernel/utility versions; no host shares. |
| Native Linux | R and F in approved dedicated non-root session | No PAM/service/global changes. |
| WSL 2 | Linux-native home, Bash queries and child experiment if supported | Host/guest boundaries and manager support vary; do not change WSL or Windows settings. |
| Restricted container | Non-root child test if tools/procfs permitted | Host and namespace PID/capability views differ, inherited limits may be constrained. No privileged container or host mounts. |
| Other shell / non-Linux | Consult local shell docs; use theory or equivalent safe query | Do not assume Bash syntax, Linux procfs or util-linux. |
| Missing tools | Bash-only observation; paper simulation of other steps | Record missing practical gates; no installation solely to force pass. |

**Applications:** software engineering needs deterministic child execution and robust closure of files; data engineering needs bounded concurrency for partitions and sockets; backend engineering needs FD budgets for connections and worker pools; DevOps/SRE needs evidence-driven limit diagnosis and change review; ML/MLOps needs reliable data loaders, checkpoint writes and separate host/GPU resource reasoning; AI infrastructure must consider group-level budgets as well as per-process limits. Generative AI services and agents may open network connections, logs and artifact files, but provider API token budgets and GPU VRAM controls are different layers. Do not confuse operating-system resource limits with rate limits, billing quotas, memory quotas or security isolation.

Engineering trade-off: a low cap can limit accidental damage but also break legitimate work; a high cap may accommodate concurrency but amplify a leak or contention. Limits are useful guardrails, not a substitute for correct lifecycle, timeouts, backpressure, monitoring and application error handling. Tune based on observed requirements, not universal internet values. Raising `RLIMIT_NOFILE` beyond 1024 can also expose older software using Linux `select()` with its fixed descriptor-set boundary; assess application compatibility rather than blindly increasing it.

## 11. Independent exercises (attempt before asking for solutions)

**Beginner:** Explain soft/hard with a diagram and classify six provided resources as descriptor, CPU, address-space or storage concepts. On paper compute bytes represented by normal Bash `-f` value 6144 and POSIX mode 6144. Explain why unlimited is not a number suitable for arithmetic and why a successful query is not a usage measurement. Identify which command queries versus changes: `ulimit -Sn`, `ulimit -Hn`, `prlimit --nofile`, and the paper-only `ulimit -n 128`.

**Intermediate:** In an admitted non-root session collect current soft/hard FD pair from three interfaces and reconcile the units and target PID. Predict the exact output of the gated child exercise before running. Record whether you demonstrated an actual reduction or a no-op. Explain how the descendant inherits the child setting, and why `$$` may identify the wrong process in a subshell. Repeat with the same bounded target after a guard failure, not a lower cap. Do not modify hard limits.

**Advanced within scope:** Given a fictional worker with 512 descriptor ceiling, a baseline of 37 descriptors, 12 two-ended pipes, 64 connection descriptors and safety headroom of 75, calculate a planning budget for shards requiring 3 descriptors each. State assumptions and why it is not measured capacity. Given a fictitious service whose PAM login limit differs from the service's actual process pair, design a read-only diagnosis and paper change/rollback plan. Explain how you would distinguish a UID task boundary from a group PID boundary without creating tasks. Write an incident note for a synthetic ENOMEM failure with both address-space and cgroup evidence. No complete independent solutions are supplied here.

## 12. Practical evidence and mastery verification

Record a separate evidence sheet using the stage evidence convention. Use synthetic data, redact personal paths, account IDs, PIDs and process details, and keep evidence local unless authorized. Never publish full `/proc` dumps, environment variables, credentials or unrelated system logs.

| Evidence item | Acceptance check |
|---|---|
| Environment and admission | Non-root, dedicated session, authorized boundary, versions and available tools recorded. |
| Concept model | Correct soft/hard invariant, inheritance diagram and UID-accounting exception explained independently. |
| Limit observations | Bash and procfs pair agree for actual target; prlimit comparison where available; units stated. |
| Guided experiment | Child reports 64, hard unchanged, descendant agrees, parent remains original; note no-op baseline if applicable. |
| Launch mode | Soft-only child prlimit syntax, actual child pair and parent verification; pending if absent. |
| Negative test | Expected guard message and status, no parent change; recovery rerun passes or discrepancy documented. |
| Arithmetic | Unit conversion and descriptor budget shown with assumptions. |
| Troubleshooting | At least one simulated incident identifies evidence, alternative causes and smallest safe next action. |
| Cleanup | Only fixture files removed; no scheduled jobs, service config or host changes. |
| Independent explanation | Without copying the lesson, defend scope, why a limit is not usage and why cgroups differ. |

Proposed mastery gate: all applicable safety and evidence checks must pass, and you should be able to complete the independent reasoning and live exercises without step-by-step assistance. If prlimit or procfs is unavailable, the relevant practical evidence remains P. Do not mark it complete based on a paper exercise; use a suitable admitted environment later. If the baseline is already 64, state that actual lowering is undemonstrated; do not decrease further or raise a limit for the purpose of passing. Service/PAM policy changes and exhaustion tests are intentionally outside the live acceptance criteria. No numerical score or pass percentage is imposed by the source roadmap for this lesson.

## 13. Knowledge consolidation and next step

Before progressing, explain aloud: why the same soft limit can have different implications across processes; why changing a child's limit does not change the parent; why a process can run out of descriptors while storage is free; why `RLIMIT_NPROC` is not a per-service task limit; why Bash's `-S` and util-linux's trailing colon matter; and why an unlimited rlimit is not infinite resource capacity. Keep the kernel, launcher, process, group and machine layers distinct.

The next lesson is [36 — cgroups, namespaces and container resource awareness](36-cgroups-namespaces-and-container-resource-awareness.md). It owns group accounting and resource enforcement, and will build on this process-level distinction. Later [48 — kernel parameters and sysctl awareness](48-kernel-parameters-and-sysctl-awareness.md) addresses kernel configuration separately. Module 05 owns detailed resource-use and FD leak troubleshooting. Review the [module mastery assessment](../mastery-assessment.md) when it becomes available; generated files and learner mastery are separate milestones. Stop here until instructed to advance.
