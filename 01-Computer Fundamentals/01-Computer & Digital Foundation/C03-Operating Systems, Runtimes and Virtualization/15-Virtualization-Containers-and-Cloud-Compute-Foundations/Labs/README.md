# Laboratory Orientation — Virtualization, Containers and Cloud Compute Foundations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**Location:** `Labs/README.md`

## 1. Purpose of the laboratory phase

The theoretical lessons explain how physical computers, virtual machines (VMs), containers and remote cloud instances execute software. The laboratory phase teaches you to apply that knowledge to an engineering decision: **which environment can satisfy a workload's requirements, and which environments must be rejected?**

You will compare computing architectures, trace resource paths, interpret supplied diagnostic records, calculate conservative resource and cost budgets, and defend a selection with evidence. You will also learn that declining to run a workload can be the correct engineering result.

This is an introductory investigation and planning laboratory, not an infrastructure deployment exercise. It does not require you to install a hypervisor, create a VM, start a container, connect to a remote server, create an account or spend money. The default route is paper-based, with optional bounded observations of an already authorized local environment.

> A technically plausible environment is not necessarily compatible, available, safe, affordable or authorized. Each condition needs its own check.

## 2. Learning objectives

By completing both laboratories, you should be able to:

- Identify physical host, virtual hardware, guest OS, kernel, container runtime and remote computing boundaries.
- Trace CPU, memory, disk and network paths in a local VM, Linux container and remote VM.
- Explain why architecture, OS, kernel and hardware support must be verified independently of resource capacity.
- Distinguish namespaces from cgroups, resource limits from measured usage, and isolation from authorization.
- Interpret supplied CPU quota and memory-limit records and reason about image layers and persistent storage.
- Calculate conservative RAM and disk admission with protected host reserves and planning overhead.
- Compare options against identical workload requirements, rejecting unsuitable candidates rather than forcing a selection.
- Distinguish SSH server identity verification from client authentication and account authorization.
- Calculate a fictional cloud cost estimate, include uncertainty, check authorization and identify potentially retained billable resources.
- Produce a reproducible evidence record, independent retest and mock teardown ledger without claiming an actual deployment or benchmark.

## 3. Laboratory directory and learning sequence

The original directory contains exactly three files:

```text
Labs/
├── 01-compare-local-vm-container-and-remote-compute-options-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

| Order | File | Purpose | Suggested effort |
|---|---|---|---|
| 1 | `README.md` | Orientation, readiness, safety admission and evidence preparation | 15–30 minutes |
| 2 | `01-compare-local-vm-container-and-remote-compute-options-guided-lab.md` | Guided comparison using supplied configurations, diagrams and calculations | 60–90 minutes |
| 3 | `02-independent-practice-and-evidence.md` | Repeat independently using changed inputs and failure scenarios | 45–60 minutes |

Allow additional time for correction and retesting. These are study estimates, not deadlines or mastery guarantees. Complete the guided lab before independent practice. Do not begin the practical project merely because you have read the instructions: first satisfy the laboratory exit criteria.

```text
12 theoretical lessons understood
            |
            v
Lab orientation and safety admission
            |
            v
Guided lab: model, compare, calculate, explain
            |
            v
Independent lab: changed inputs, no copied solutions
            |
            v
Review evidence and correct mistakes
            |
            +-- unmet criteria --> revisit and retest
            |
            v
Laboratory conceptual exit criteria satisfied
            |
            v
Projects/README.md (project orientation)
```

## 4. Prerequisite knowledge and readiness

Complete the theoretical lessons before starting the laboratory phase. Use `../learning-notes.md` to revisit the relevant definitions and calculations. The following questions check readiness; they are not a substitute for earlier curriculum completion requirements.

| Lesson | Required understanding | Quick readiness question |
|---|---|---|
| 01 — Physical hosts, guests and virtual hardware | Physical capacity and guest resources | Do two guests create more physical RAM? |
| 02 — Hypervisors | Hardware assistance, management and guest execution | Does processor virtualization support alone prove a hypervisor is usable? |
| 03 — Virtual resources | vCPU scheduling, RAM, backing disk and virtual NIC | Is maximum virtual disk capacity the same as current host disk usage? |
| 04 — VMs versus emulation | ISA and software compatibility | Can an ordinary same-ISA accelerator translate an incompatible instruction set by itself? |
| 05 — Containers versus VMs | Shared and separate kernel boundaries | Which environment can provide a separate supported guest kernel? |
| 06 — Namespaces and cgroups | Visibility, accounting and limits | Does PID isolation imply a CPU limit? |
| 07 — Images versus running containers | Image identity and storage lifecycle | Does pinning a digest prove the publisher is trustworthy? |
| 08 — Kernels and WSL | Execution host and managed Linux VM | Does a Linux shell prove the physical host runs Linux? |
| 09 — Cloud compute instances | Workload fit, families, placement, quota | Does an instance catalog prove capacity is available? |
| 10 — Bare metal versus virtualized compute | Tenancy and execution model | Must a dedicated VM host be bare-metal execution for the workload? |
| 11 — Remote computers and SSH | Host verification and user authentication | What should you do if the expected server fingerprint differs? |
| 12 — Quotas, billing and safe cloud use | Cost, authorization and resource lifecycle | Does a budget alert guarantee that all charges stop? |

**Answer check:** Questions 1–4 and 6–9 and 12 are answered no. For question 5, a compatible full VM can provide a separate guest kernel. For question 10, no: a dedicated physical server can host virtual machines. For question 11, stop and verify the server identity through an authorized independent channel; do not bypass verification.

Also recall binary units (MiB/GiB), process and kernel responsibilities, filesystems, storage persistence, terminal basics, networks and least privilege from the preceding modules. If a prerequisite is unclear, revisit the corresponding material and explain the answer in your own words. Do not install software to resolve a conceptual gap.

## 5. Select the laboratory route

### 5.1 Core route — paper-first, zero new spend

Use paper or an existing approved editor, a calculator and the supplied synthetic records. Draw the architectures, compute the budgets and document the decisions. No connection to an execution target is needed. The core activities can be performed offline after reviewing the necessary public technical documentation.

If you lack virtualization support, a Linux installation, WSL, Docker, a GPU, or a cloud account, **continue with the core route**. These are not prerequisites for the conceptual laboratory objectives.

### 5.2 Optional route — already available authorized local observations

Use only aggregate information from an existing, approved, known-local environment. Optional observation must not require starting a stopped environment, modifying configurations, downloading packages or obtaining additional privileges. Do not inspect a corporate, shared, customer or otherwise unapproved system.

An optional observed measurement is additional evidence, not a replacement for the common synthetic baseline. Complete the same calculations as the core route even if your physical machine has different specifications.

| Environment | Permitted optional evidence | Important limitation |
|---|---|---|
| Windows | Existing Settings > System > About and Task Manager CPU/Memory panels; only aggregate values | A virtualization status field does not establish compatibility with every hypervisor. |
| Existing WSL on Windows | `wsl --list --verbose` in PowerShell or Command Prompt, only if WSL is already installed and the environment is approved | Report version and state with distribution names redacted. Do not start or convert a distribution. |
| Existing authorized running Linux shell, VM or WSL | `uname -srm`, `getconf _NPROCESSORS_ONLN`, `free -m`, `df -h .`, if already available and the current directory is an approved local learning workspace | Outputs describe that environment. `free` need not reflect a container limit; `df` describes a filesystem, not total physical storage. |
| macOS | Existing About This Mac or Activity Monitor Memory view; `uname -m` if available | Do not copy serial numbers or device identifiers. |
| Container | Supplied sanitized artifact or instructor-provided screenshot | Do not invoke Docker CLI commands or query a daemon, even if the client appears local. |
| Remote compute | Public provider specifications or supplied synthetic cards | No sign-in, SSH connection, provisioning or account inspection. |

Commands above are optional examples, not a claim that they have been executed. If a tool is unavailable or an unexpected prompt appears, stop the observation and use a synthetic record. Do not install the missing command. Do not run commands in an untrusted shell or in a directory whose backing filesystem is unknown. Only record the minimum approved aggregate information; never paste raw output containing private details.

## 6. Safety admission — mandatory before work

Complete this checklist in your private learning notes. It is a self-assessment of permitted activity, not authorization to use third-party resources.

- [ ] I have identified the scope and owner of the learning environment: paper-only simulation or my approved local device.
- [ ] I have completed the theoretical prerequisites and reviewed the module safety contract.
- [ ] I have a private approved workspace, or paper, and will use synthetic inputs only.
- [ ] I understand that the allowed operations are calculations, diagrams, documentation review and optional read-only aggregate observation.
- [ ] I will not perform administrative, privileged, firmware or configuration changes.
- [ ] I will not install or download software, start a stopped VM or Docker Desktop, create containers, pull images or change cgroups.
- [ ] I will not make new connections to execution targets, scan networks, expose ports, generate credentials or access any cloud account.
- [ ] I will not mount host filesystems, devices, secrets or the Docker socket, or disable security controls.
- [ ] I will preserve host resource headroom and stop optional observations if the device is under pressure.
- [ ] My authorization for new cloud spending is zero; no free-tier activation, payment details, subscriptions or hardware purchases are needed.
- [ ] I know how to label evidence, handle unknowns and stop safely.

Public documentation reading through an already approved browser is study preparation, not a live lab connection to a compute target. If public browsing is not approved or available, use the supplied roadmap and existing study notes, marking current provider verification as deferred. Do not manufacture dated provider facts.

### 6.1 Stop conditions and safe response

| Condition | Required response |
|---|---|
| Administrator approval, root access, UAC or a request to elevate | Stop. Do not approve, enter credentials or circumvent the request. Use paper. |
| Unknown Docker context or daemon endpoint | Do not query the daemon or change context. Use supplied sanitized records. |
| Machine belongs to an employer or another person, or permission is unclear | Do not inspect it. Use paper only. |
| CPU, memory or storage pressure; unexpected slowdown | Stop optional observations. Do not create stress workloads or tune the system. |
| Missing hardware support, ISA mismatch or unavailable tool | Record the compatibility gap; do not alter firmware or install software. |
| Unexpected network access, login or account activation prompt | Stop. Do not authenticate or initiate remote operations. |
| Unexpected host key or unverifiable fingerprint | Reject the connection; no live SSH action is part of this lab. |
| Potential expense, unknown price or incomplete cleanup scope | Reject the plan for live execution. Continue only with fictional calculations. |
| Secrets, identifying data or unrelated private material appear | Stop recording; omit the information from learning evidence and follow the applicable owner policy. |
| Unexpected modification or resource creation | Stop immediately, record the issue without sensitive data, and contact the authorized owner. Do not attempt unapproved deletion or recovery. |

A blocked optional observation is not a failed conceptual exercise. An unresolved mandatory safety condition prevents that observation or proposed action. Continue with paper only if the paper route itself is safe and permitted.

## 7. Required tools, inputs and baseline

| Item | Required? | Purpose |
|---|---|---|
| Paper or existing approved plain-text/Markdown editor | Yes | Diagrams, calculations and evidence records |
| Existing calculator or manual arithmetic | Yes (either) | Unit conversion and resource/cost calculations |
| Synthetic host resource card | Yes | Common baseline for reproducible comparison |
| Three environment cards and three workload cards | Yes | Compare VM, container and remote compute against workload requirements |
| Comparison matrix and evidence template | Yes | Record admission decisions and limitations |
| Official provider documentation or already supplied study material | Yes | Interpret documented resource and lifecycle behavior; mark unavailable checks |
| Existing approved local terminal/settings view | No | Optional aggregate observations |
| Hypervisor, Docker installation, GPU, cloud account | No | Not required or to be acquired for this lab |

### 7.1 Common guided baseline

Use the following fictional configuration even if your actual machine is more powerful:

| Property | Synthetic input |
|---|---|
| Processor architecture | x86-64 |
| Logical processors | 8 |
| Usable RAM | 16 GiB |
| Free disk space | 80 GiB |
| Protected host RAM reserve | 8 GiB |
| Protected free-disk reserve | 30 GiB |
| GPU | No usable accelerator assumed |
| New inbound/outbound connections to lab targets | Not authorized |
| Actual cloud spending authorization | 0 CU (fictional currency units used only for arithmetic) |

Hardware-assisted virtualization, OS support, software availability, policy and nested virtualization eligibility are unknown unless separately evidenced. Do not infer them from x86-64 alone. The guided lab supplies the exact environment and workload cards. The independent lab supplies a different resource baseline and constraints; do not reuse the guided answers.

### 7.2 Keep resource planning consistent

Before comparing options, establish the meaning of each input and use matching units. For example, 256 MiB = 0.25 GiB. Use maximum planned backing storage rather than initial thin-disk occupancy when applying the conservative disk rule. Do not subtract a host reserve twice or treat a shared desktop VM as a separate overhead for every container.

The core budget equations are:

```text
Planned RAM = protected host reserve + workload allocation + planning overhead
RAM arithmetic check: planned RAM <= usable host RAM

Planned disk = protected free-disk reserve + maximum planned new disk demand
Disk arithmetic check: planned disk <= initially free disk

CPU-equivalent quota = quota time / period time (same units)
Memory limit (MiB) = bytes / 1,048,576

Estimated cost = sum of all applicable fictional metered charges
Planning exposure = estimated cost × (1 + contingency fraction)
```

These rules are planning models, not actual measurements or guarantees of successful execution. CPU quotas do not establish exclusive core ownership; I/O and network contention remain separate checks. Cost contingency does not bound an unknown bill. Even a positive hypothetical spending limit is not actual authorization.

**Warm-up example (synthetic, separate from the guided lab):** A host has 10 GiB usable RAM, a protected reserve of 5 GiB, a proposed guest allocation of 3 GiB and 1 GiB planning overhead. Planned RAM = 5 + 3 + 1 = 9 GiB. The arithmetic fits with 1 GiB unallocated within this model. This does not establish actual free memory, CPU compatibility, disk fit or permission to launch.

## 8. Investigation methodology

For each workload, make the requirements explicit before comparing environments. Separate mandatory conditions from preferences.

```text
Workload requirements
      |
      v
Architecture and compatibility check
      |
      v
Capacity and resource-headroom check
      |
      v
Trust, identity and authorization check
      |
      v
Cost, lifecycle and cleanup check
      |
      v
Candidate decision with evidence and unknowns
```

A failed mandatory check is a rejection for the proposed execution. An unknown mandatory check is a block, not an assumed pass. The lab still allows a paper analysis of rejected candidates. There is no executable cloud option in this laboratory under the actual zero-spend, no-provisioning contract.

### 8.1 Comparison matrix template

Fill one row per option and workload combination. Use additional rows as needed in your notes. Distinguish a **candidate on paper** from an **authorized executable environment**.

| Workload / option ID | Kernel and ISA fit | RAM/disk arithmetic | CPU/GPU and I/O considerations | Trust/access | Cost/lifecycle | Decision and reason |
|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... |

For each decision, also record the assumptions, missing evidence, and one condition that would invalidate it. Use these decision labels:

- **Candidate on paper:** requirements appear compatible with the stated synthetic assumptions; no deployment approval is implied.
- **Rejected:** at least one mandatory requirement demonstrably fails.
- **Blocked / unknown:** a mandatory check lacks adequate evidence or authorization.

If all options are rejected or blocked, report **no admissible executable option**. Do not invent a larger machine, increase a budget, resize a container or ignore a kernel requirement to obtain a positive answer.

### 8.2 Architecture sketch checklist

For the guided lab, prepare three diagrams: local VM, local Linux container and remote compute. Identify the physical host, relevant kernel, virtual or shared resources, device path, runtime where applicable, and trust boundary. If considering a desktop Linux container, include the managed VM beneath the Linux execution environment. In the remote diagram distinguish the SSH client/server path from resource lifecycle management.

In addition, practice a simple image/writable-layer/volume diagram and label the SSH host-key and user-key checks. A boundary diagram is not a claim of complete security isolation.

## 9. Evidence standards and learning records

Evidence must support the specific claim made. A screenshot of an OS version cannot establish physical tenancy, a configured limit does not measure utilization, and a documented price does not prove an actual charge.

| Evidence class | Meaning | Example |
|---|---|---|
| Observed | Directly recorded from an authorized environment | Aggregate RAM displayed in an approved existing settings view |
| Calculated | Derived using stated inputs, units and formula | Planned RAM = reserve + allocation + overhead |
| Simulated | Fictional or supplied hypothetical scenario | Synthetic cgroup record or SSH fingerprint mismatch |
| Documented | Technical information from an authoritative document | Provider-specific stopped-instance billing semantics |
| Unknown/blocked | Evidence absent, unavailable or not authorized | Account-specific quota or actual regional capacity |

A calculation from simulated inputs should be labelled **Calculated (synthetic inputs)**. Supplied diagnostic records are not your own live observations. Documented specifications do not guarantee current availability in an account or region. Any optional observation must identify its execution context (physical host, VM or WSL) and date, without recording identifiers.

### 9.1 Evidence record template

Copy the template into private notes for each material claim.

```text
Evidence ID:
Lab / step / workload / option:
Date:
Evidence class:
Execution context (or synthetic fixture):
Input or sanitized observation:
Units and calculation (if applicable):
Interpretation:
What this evidence does NOT establish:
Assumptions and unknowns:
Decision / follow-up check:
```

For documentation-derived facts, record the provider or document title, relevant version/date if known, and the date you actually consulted it in your private notes. This is learner evidence, not an embedded research bibliography. Never claim to have inspected a document you could not access.

### 9.2 Privacy and evidence integrity

Do not store or share passwords, private keys, tokens, account or subscription IDs, real IP addresses, hostnames, usernames, device serial numbers, unrelated file paths, screenshots with identifying details or raw private logs. Use neutral labels such as HOST-A, WORKLOAD-1 and VM-A. Omit unnecessary information at collection time. Do not edit away a failed calculation and claim first-attempt success; retain a safe correction record in private notes.

## 10. Cloud cost and cleanup rehearsal

The remote environment cards are planning fixtures. CU is a fictional unit, not a provider price, currency quote or permitted expenditure. Review the relevant documented lifecycle semantics for AWS, Azure and Google Cloud using public material only. Provider terminology differs: stopping compute does not universally release storage, addresses or other chargeable resources. Ordinary budget alerts are notifications, not a universal hard financial stop.

The guided lab asks you to identify the compute instance, persistent disk, snapshot, static address and ancillary resources independently. Complete a mock ledger with the following fields for every relevant fictional item:

| Resource ID/type | Owner (fictional) | Estimated meter/charge | Desired final state | Retention reason | Verification and residual cost |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

Distinguish intended cleanup, confirmed resource state and final reconciled billing. The ledger is a simulation, not a deletion procedure. No real resource may be stopped, deleted or released in this laboratory. Never infer zero charges from an empty or delayed report.

For a fully paper-based session with no live resource creation, record: **“No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected.”** Only use this statement if it accurately describes your session. If something unexpected occurred, record that exception instead and follow the owner escalation process in section 6.

## 11. Expected laboratory evidence and deliverables

Keep the following in your private learning workspace or notebook. These are contents of your learning record, not additional mandatory files in the original project tree.

| Guided laboratory | Independent laboratory |
|---|---|
| Scope/owner and safety checklist | Reconfirmed safety scope |
| Common synthetic host inventory and unknowns | Changed-input host and workload worksheet |
| Comparison matrix and three architecture diagrams | Corrected architecture sketches and comparison reasoning |
| Capacity/cost worksheet with units | Independent calculations and changed-input decisions |
| Isolation, image lifecycle and SSH trust explanations | Failure scenarios and at least two justified denied cases |
| Rejection decision and invalidating assumptions | One-paragraph selection or no-admissible-option decision |
| Mock teardown ledger and evidence index | Mock cleanup record, assumptions and unknowns |
| Blocked optional observations and exit confirmation | Correction/retest evidence and exit confirmation |

Optional observed data may supplement, but must never be mixed into the common synthetic configuration without an explicit separate comparison. Complete the guided lab first; in the independent lab, solve the changed scenario before checking its answer guidance.

## 12. Laboratory completion and mastery gate

Use the following exit checklist after both lab files. This is the laboratory-level conceptual gate; the later project assessment and module mastery checks remain separate.

- [ ] I can redraw the three computing architectures and identify kernel and resource boundaries without copying.
- [ ] I can explain compatibility checks and why a different kernel or ISA may invalidate an option.
- [ ] I completed the guided capacity and cost worksheets using the supplied baseline.
- [ ] I independently repeated the calculations with changed inputs and corrected any mistakes.
- [ ] I distinguished configured allocation, CPU-equivalent quota, measured utilization and security isolation.
- [ ] I explained image identity, writable storage and persistent storage accurately.
- [ ] I can distinguish SSH server identity from client authentication and reject a fingerprint mismatch.
- [ ] I checked actual zero-spend authorization separately from every hypothetical budget.
- [ ] I identified retained billable resources and completed a mock cleanup/reconciliation ledger.
- [ ] I provided justified rejection decisions, assumptions and explicit unknowns rather than forcing a recommendation.
- [ ] I classified all material evidence correctly and recorded any blocked optional observations.
- [ ] I confirmed the permitted scope was respected, no credentials/images/cloud resources were created by the lab, and no unsafe action was taken, or recorded and escalated any exception.

**Safety gate:** any unsafe action, fabricated evidence, unapproved spending or bypassed identity check prevents a mastery pass, even if the arithmetic is correct. Resolve the issue through the authorized owner where applicable, correct your reasoning, and repeat a safe changed-input exercise. Do not retroactively declare that the earlier attempt passed.

**Completion status:** use `Not started`, `In progress`, `Conceptual criteria met`, or `Blocked / retest required`. Record optional operational observations separately as `Observed` or `Deferred`. A completed paper exercise is evidence of conceptual reasoning, not operational proficiency, production readiness, security certification or a live infrastructure test. If an authoritative earlier curriculum gate requires additional live evidence, it remains pending until separately authorized evidence is available.

## 13. Readiness scenario and answer check

Answer before reading the explanation:

You open an existing tool to inspect your local VM configuration. The tool requests administrator approval, and you do not have explicit permission for elevated operations. The guided paper exercise is still available. What should you do?

**Answer:** Stop the optional observation without granting approval or entering credentials. Record `Unknown/blocked — elevation required and not authorized`. Use the synthetic baseline instead. The paper route allows you to demonstrate architectural reasoning and resource planning without modifying the machine. Do not state that you inspected the VM or measured its performance.

Now explain in your own words why the stop decision is preferable to obtaining a live result at the cost of violating the authorized scope.

## 14. Begin the guided laboratory

Once the prerequisite review and pre-lab checklist are complete, proceed to:

[`01-compare-local-vm-container-and-remote-compute-options-guided-lab.md`](01-compare-local-vm-container-and-remote-compute-options-guided-lab.md)

Complete that guided exercise before attempting `02-independent-practice-and-evidence.md`. Keep your learning journal updated and carry forward only verified conclusions and explicitly labelled assumptions.
