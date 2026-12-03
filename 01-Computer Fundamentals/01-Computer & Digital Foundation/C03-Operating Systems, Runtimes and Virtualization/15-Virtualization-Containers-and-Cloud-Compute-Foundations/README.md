# Module 15 — Virtualization, Containers and Cloud Compute Foundations

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `README.md`  
**Purpose:** Module orientation, study navigation and readiness checklist.

## 1. Introduction

Until this point, you have studied how physical computers store information, execute instructions, manage processes and communicate over networks. Now you will learn how engineers create or select computing environments in which software can run.

Imagine that you have a Windows laptop and need to test a Linux application. You might use a local virtual machine (VM), an appropriate Linux container environment, or a remote Linux server. These options solve different problems. They differ in the kernel used, hardware compatibility, available resources, isolation, storage persistence and operating costs.

The central question of this module is:

**Where should a workload run, and what evidence shows that the proposed computing environment is suitable, safe and affordable?**

You will learn to answer that question before installing tools, renting servers or deploying applications. The default learning route requires no new installations, administrator access, hardware purchases or cloud expenditure.

## 2. Three essential ideas

| Concept | Introductory meaning | Example |
|---|---|---|
| Virtual machine | A software-defined machine environment presenting virtual hardware to a guest operating system. | A Linux guest running on an appropriately configured virtualization host. |
| Container | An isolated process environment that ordinarily shares its execution host's kernel. | A trusted Linux application packaged with its userspace dependencies. |
| Cloud compute instance | A provider-provisioned computing resource with a particular configuration and lifecycle. | A rented VM selected for a CPU-intensive data-processing job. |

A **kernel** is the core part of an operating system that mediates operations such as process scheduling, memory management and device access. A **hypervisor** coordinates execution of virtual machines and their access to physical resources. A **container runtime** prepares and manages container execution environments.

A cloud instance may be a VM or a physical server. A VM may host containers. Local and remote describe where execution takes place; VM and container describe different execution arrangements. They are not mutually exclusive categories.

### 2.1 Conceptual architecture preview

The diagrams below show simplified execution paths. They are not installation instructions or guarantees of security.

```text
Native execution
    Application
         |
    OS kernel
         |
    Physical hardware

Full virtual machine
    Application
         |
    Guest OS kernel
         |
    Virtual hardware
         |
    Virtualization layer + host-side I/O
         |
    Physical hardware

Typical native Linux container environment
    Container A         Container B
    Application A       Application B
    Userspace A         Userspace B
            \             /
             Linux kernel
                   |
             Physical hardware
```

In the VM model, the guest has its own OS kernel. In the usual Linux-container model, containers use the Linux kernel of their execution host. On Windows or macOS, a Linux-container environment may use a managed Linux VM; the physical desktop OS and the container's execution host are not necessarily the same.

```text
Remote execution
    Local client
         |
    Authorized network path
         |
    Remote execution environment
         |
    Provider or remote-owner infrastructure
```

A local client can access a remote computer using an authorized connection, such as SSH (Secure Shell). The remote workload executes on the remote system, not on the local client's CPU merely because the local terminal displays its output.

## 3. Why this module matters

| Engineering area | Example of the foundational skill |
|---|---|
| Software engineering | Choose a compatible, reproducible development or test environment. |
| Data engineering | Estimate capacity needed by a data-processing environment. |
| Backend and distributed systems | Identify the execution and network boundaries of a service. |
| DevOps and platform engineering | Understand the abstractions behind virtual build workers and container workloads. |
| Machine learning and MLOps | Separate CPU, system RAM and accelerator-memory requirements. |
| AI infrastructure engineering | Reason about resource contention, compatibility and compute selection. |
| Cloud and solution engineering | Explain workload fit, security boundaries, authorized spending and operational trade-offs. |

These are foundations. Production deployment, Kubernetes, infrastructure as code, advanced hypervisor configuration, distributed GPU training and enterprise cloud administration are covered later in the curriculum.

## 4. Learning objectives

By the end of the module, you should be able to:

1. Distinguish physical hosts, guest operating systems and virtual hardware, and trace CPU, memory, storage and network operations at a conceptual level.
2. Explain Type 1 and Type 2 hypervisor models, hardware assistance and why real implementations may not fit a simple taxonomy.
3. Distinguish virtual CPUs from physical processors, guest RAM from process virtual memory, virtual disks from physical storage and virtual NICs from physical interfaces.
4. Explain virtualization versus emulation, including instruction-set compatibility.
5. Compare VMs and containers, identify shared and separate kernel boundaries, and explain namespaces and cgroups.
6. Distinguish image content, running containers, writable layers and independently managed persistent storage.
7. Explain the different architectural approaches of WSL 1 and WSL 2.
8. Match workload requirements to local, remote, virtualized or bare-metal compute options.
9. Distinguish SSH server identity verification from user authentication, and explain safe handling of credentials.
10. Differentiate allocation, utilization, quotas, budgets, alerts, enforceable restrictions and actual billed costs.
11. Calculate conservative resource and cost estimates and reject options that fail mandatory requirements.
12. Produce an evidence-labelled comparison and defensible architecture decision, including limitations, rejected alternatives and a mock teardown plan.

## 5. Prerequisites and readiness diagnostic

Revisit only the concepts you cannot yet explain. The checks below are a study diagnostic, not a replacement for the upstream stage's formal completion requirements.

| Prior module | Readiness question |
|---|---|
| `00-Stage-0-Overview` | What device and workspace am I authorized to use? |
| `01-Computer-Systems-and-Digital-Literacy` | Can I distinguish hardware, software, firmware and an OS? |
| `02-Number-Systems-and-Digital-Data-Representation` | Can I convert between bytes and MiB, and distinguish GB and GiB? |
| `03-Digital-Logic-and-Computer-Building-Blocks` | Can I explain how digital hardware represents and processes information? |
| `04-CPU-Organization-and-Instruction-Execution` | Can I distinguish a CPU core, hardware thread and instruction set? |
| `05-Memory-Architecture-and-Hierarchy` | Can I distinguish memory capacity, latency and bandwidth? |
| `06-Storage-Devices-and-Data-Persistence` | Can I explain why disk data can persist after power is removed? |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Can I distinguish firmware, devices and the OS kernel? |
| `08-Operating-Systems-and-Process-Management` | Can I explain processes, threads and OS scheduling? |
| `09-Operating-System-Memory-Management` | Can I distinguish a process address space from physical RAM? |
| `10-Filesystems-Files-and-Data-Formats` | Can I explain file paths, permissions and persistence? |
| `11-Terminal-Shell-and-Linux-Fundamentals` | Can I safely use an existing terminal, or identify an offline alternative? |
| `12-Programs-Languages-and-Runtime-Foundations` | Can I explain executables, interpreters and runtime dependencies? |
| `13-Computer-Networks-and-Internet-Fundamentals` | Can I explain IP addresses, DNS, ports and local versus remote access? |
| `14-Computer-Security-Privacy-and-Reliability` | Can I explain least privilege, authentication and backups? |

### 5.1 Before you begin

Write three one-sentence definitions in your private learning notes, without copying section 2:

- What is a virtual machine?
- What is a container?
- What is a cloud compute instance?

Then draw an application, OS kernel and physical computer. Identify where the CPU, RAM, disk and network adapter belong.

Check these three calculations:

| Question | Self-check answer |
|---|---|
| How many bytes are in 256 MiB? | 256 × 1,048,576 = 268,435,456 bytes. |
| A host has 16 GiB usable RAM and you reserve 8 GiB. What is the remaining planning capacity before additional overhead? | 8 GiB. |
| A hypothetical service costs 5 fictional currency units per hour for 2 hours. What is its compute-only estimate? | 10 units; other costs are not included. |

If you cannot explain the results, revisit the relevant prerequisite before proceeding. No installation is a prerequisite for this diagnostic.

## 6. Complete module inventory

```text
15-Virtualization-Containers-and-Cloud-Compute-Foundations/
├── 01-physical-hosts-guests-and-virtual-hardware.md
├── 02-hypervisors-type-1-type-2-and-hardware-assistance.md
├── 03-virtual-cpus-memory-disks-and-network-adapters.md
├── 04-virtual-machines-versus-emulation.md
├── 05-containers-versus-virtual-machines.md
├── 06-namespaces-cgroups-and-container-resource-isolation-intuition.md
├── 07-container-images-versus-running-containers.md
├── 08-host-kernel-guest-kernel-and-wsl-architecture-awareness.md
├── 09-cloud-compute-instances-and-instance-types.md
├── 10-bare-metal-versus-virtualized-compute.md
├── 11-remote-computers-ssh-and-key-based-access-concepts.md
├── 12-resource-quotas-billing-and-safe-cloud-usage.md
├── Labs/
│   ├── 01-compare-local-vm-container-and-remote-compute-options-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-compare-local-vm-container-and-remote-compute-options.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

All names and paths in this inventory are preserved. The two subdirectory README files have separate purposes from this module-level README.

## 7. Recommended learning sequence

The numbered theoretical lessons retain their original order. Supporting documents are used when needed rather than following alphabetical directory listing order.

Estimated study effort: **18–26 hours**, including 12–16 hours for theory, 3–4 for lab and independent practice, and 3–6 for project and assessment. Take longer wherever mastery requires it.

### Phase 0 — Orientation and learning notes

- [ ] `README.md` — understand the module's objectives, prerequisites, learning sequence and safety contract.
- [ ] `learning-notes.md` — establish a private glossary and evidence journal; continue using it throughout the module.

### Phase A — Full virtualization and emulation

| Done | Lesson file | Focus and checkpoint |
|---|---|---|
| [ ] | `01-physical-hosts-guests-and-virtual-hardware.md` | Draw a host with two guests and identify shared physical resources. |
| [ ] | `02-hypervisors-type-1-type-2-and-hardware-assistance.md` | Explain two architectural models and how hardware assistance supports guest execution. |
| [ ] | `03-virtual-cpus-memory-disks-and-network-adapters.md` | Trace four resource paths and calculate a conservative host budget. |
| [ ] | `04-virtual-machines-versus-emulation.md` | Explain why different CPU instruction sets may require emulation. |

**Phase exit:** explain the role of the guest kernel, virtualization layer and physical resources; distinguish configuration from measured utilization.

### Phase B — Containers, resource controls and kernel boundaries

| Done | Lesson file | Focus and checkpoint |
|---|---|---|
| [ ] | `05-containers-versus-virtual-machines.md` | Compare the guest-kernel and shared-kernel arrangements. |
| [ ] | `06-namespaces-cgroups-and-container-resource-isolation-intuition.md` | Distinguish resource visibility, accounting, limits and security. |
| [ ] | `07-container-images-versus-running-containers.md` | Explain image identity, execution state and persistence. |
| [ ] | `08-host-kernel-guest-kernel-and-wsl-architecture-awareness.md` | Draw WSL 1 and WSL 2 and identify the kernel boundary. |

**Phase exit:** draw a native Linux container environment and a desktop-managed Linux VM variant. Explain why an image does not provide its own Linux kernel in an ordinary Linux container.

### Phase C — Cloud compute, remote access and costs

| Done | Lesson file | Focus and checkpoint |
|---|---|---|
| [ ] | `09-cloud-compute-instances-and-instance-types.md` | Map workload requirements to candidate compute categories. |
| [ ] | `10-bare-metal-versus-virtualized-compute.md` | Compare hardware access, control, tenancy and performance trade-offs. |
| [ ] | `11-remote-computers-ssh-and-key-based-access-concepts.md` | Separate remote server identity from user authentication. |
| [ ] | `12-resource-quotas-billing-and-safe-cloud-usage.md` | Calculate itemized cost estimates and explain rejection and cleanup. |

**Phase exit:** make a workload selection that respects compatibility, resource headroom, trust, financial authorization and lifecycle constraints.

### Phase D — Laboratory and independent practice

- [ ] `Labs/README.md` — review allowed operations, materials, evidence requirements and stop conditions.
- [ ] `Labs/01-compare-local-vm-container-and-remote-compute-options-guided-lab.md` — follow the guided comparison and calculations.
- [ ] `Labs/02-independent-practice-and-evidence.md` — repeat independently with changed inputs and explain failure cases.

Complete the theory before beginning the formal lab. A simulated comparison is the default route; optional observations must be read-only and authorized.

### Phase E — Integrated project and final assessment

- [ ] `Projects/README.md` — understand the project objectives and expected evidence.
- [ ] `Projects/project-acceptance-criteria.md` — review the assessment contract before starting the project.
- [ ] `Projects/01-compare-local-vm-container-and-remote-compute-options.md` — produce the integrated decision dossier.
- [ ] `practice-questions.md` — complete the formative assessment without notes, then correct errors.
- [ ] `module-review-and-mastery-check.md` — demonstrate mastery and record remaining gaps.

This sequence covers all 22 Markdown files: 12 theory lessons and 10 supporting files. Use the actual acceptance documents when developed and approved; a checklist entry is not proof of mastery.

## 8. How to study each lesson

Use the same learning cycle throughout:

```text
Recall prerequisites
        |
Understand the fundamental concept
        |
Trace the mechanism and draw the architecture
        |
Work through examples and calculations
        |
Apply the concept in a safe exercise
        |
Solve an independent changed-input problem
        |
Assess understanding and correct mistakes
```

For each lesson:

1. Predict the answer to its central question before reading.
2. Identify new terms and explain them in simple language.
3. Redraw the architecture without copying labels blindly.
4. Trace one operation across the relevant components.
5. Recalculate examples using explicit units.
6. Explain one trade-off and one misconception.
7. Record assumptions, observations and unresolved questions in `learning-notes.md`.
8. Complete the mastery check independently. If you fail, revisit the concept and test again with a different example.

Do not move ahead solely because you have read the lesson. Understanding means you can explain the mechanism and reason about a new scenario.

## 9. Practical learning environment and safety contract

### 9.1 Core materials

The default route needs only paper or an existing private text editor, a calculator, the supplied lesson materials and synthetic configurations. Review relevant study materials before offline practice.

| Available environment | Suitable approach |
|---|---|
| No hypervisor, container runtime or cloud account | Use diagrams, synthetic cards, mock evidence and calculations. |
| Authorized Windows or macOS personal device | Use the same paper-first route; optional existing read-only system information only. |
| Existing authorized Linux shell, VM or WSL environment | Optional read-only observations, where the individual lesson explicitly allows them. |
| Existing container evidence | Interpret a supplied, sanitized artifact; do not query an unknown or shared daemon. |
| Employer-managed or unknown environment | Do not investigate or change it for this module. Use the offline route. |

### 9.2 Mandatory boundaries

- Default authorization is **zero new cloud spend** and no cloud account creation or provisioning. A free-tier label is not proof that every associated resource is free.
- Do not install software, pull images, start a VM or container solely for this module, change firmware, modify system settings or use administrator/root access.
- Do not bypass denied permissions, modify firewalls, expose services, scan networks, mount host directories or the Docker socket, attach devices, or run privileged or unfamiliar containers.
- Do not make live SSH connections or generate credentials for the core route. If a hypothetical server's identity differs from the expected trusted identity, the correct decision is to stop and verify with its owner.
- Use synthetic data. Do not inspect unrelated files, accounts, processes, containers, private logs, keys or environment variables.
- Keep notes private. Exclude passwords, private keys, API keys, tokens, identifiable hostnames, IP addresses and account identifiers.
- Stop optional observations if the target, permission, resource headroom, compatibility or context is uncertain, or if the system is already under pressure.
- If a later live exercise is explicitly authorized, it requires separate approval, a known owner and target, verified compatibility and pricing, bounded resources and duration, safe cleanup and billing reconciliation.

Never weaken the safety contract to complete a checklist. Record blocked activities honestly and use the paper alternative.

## 10. Engineering decision preview

Before you compare environments, define the workload requirements:

| Requirement | Question to ask |
|---|---|
| OS and instruction set | Is the required software compatible with this environment? |
| Kernel | Does the workload need a different kernel, or only different userspace libraries? |
| Compute and memory | Are CPU, system RAM and any accelerator memory sufficient? |
| Storage and network | Where does data persist, and what connectivity is needed and authorized? |
| Isolation and trust | What must be isolated, and who is authorized to access it? |
| Cost and lifecycle | What charges may remain, and how will resources be released and verified? |

### 10.1 Worked resource-planning example

**Synthetic example — not a measurement of your computer.**

A hypothetical host has 16 GiB usable RAM and 80 GiB free disk. Protect 8 GiB of RAM and 30 GiB of free disk for the host. A proposed VM has 4 GiB guest RAM, a 1 GiB planning allowance for overhead and a 25 GiB maximum backing-storage allocation.

```text
Planned RAM = host reserve + guest allocation + overhead
            = 8 + 4 + 1
            = 13 GiB

Remaining RAM against planning bound = 16 - 13 = 3 GiB

Planned disk = protected free space + maximum backing allocation
             = 30 + 25
             = 55 GiB

Remaining disk against planning bound = 80 - 55 = 25 GiB
```

Both arithmetic checks pass. That does not prove that the VM can run, that performance is sufficient, or that starting it is authorized. CPU compatibility, virtualization support, actual resource pressure and permissions remain independent checks.

### 10.2 Worked cost-planning example

**Synthetic rate card — not actual cloud prices.** CU means fictional currency units.

| Meter | Calculation | Estimated cost |
|---|---|---:|
| Compute | 5 CU/hour × 2 hours | 10 CU |
| Storage | 0.20 CU/GB-day × 10 GB × 1 day | 2 CU |
| Network egress | 1 CU/GB × 3 GB | 3 CU |
| Ancillary charge | Assumed | 2 CU |
| Subtotal | 10 + 2 + 3 + 2 | 17 CU |
| Planning allowance | 17 × 25% | 4.25 CU |
| Total planning estimate | 17 + 4.25 | 21.25 CU |

The actual module authorization is zero new spend; reject the proposed remote environment. Even a hypothetical approved ceiling of 20 CU would fail this arithmetic check. The allowance is an illustrative estimate, not a guarantee of maximum liability.

A quota is not a financial authorization. An alerts-only budget does not automatically prevent expenditure. Actual enforcement and lifecycle rules depend on the provider and service. Stopping compute may leave separately billable resources behind. Learn the details in lesson 12 before considering any later authorized live activity.

## 11. Learning evidence and integrity

Use these evidence classes consistently:

| Class | Meaning | Example |
|---|---|---|
| Observed | Directly recorded in an authorized environment. | A permitted aggregate RAM capacity observation. |
| Calculated | Derived from stated inputs and a calculation. | 13 GiB planned RAM from the synthetic card above. |
| Simulated | Fictional input, scenario or illustrative output. | A mock remote server identity mismatch. |
| Documented | Information obtained from applicable technical documentation. | A description of a provider's resource lifecycle. |
| Unknown/blocked | Information not available or not safely verifiable. | Whether nested virtualization is supported on an uninspected host. |

Use combinations where appropriate: for example, a cost estimate calculated from simulated rates is **calculated from synthetic inputs**, not an observed bill. A planned capacity, hypothetical peak memory use or illustrative command output does not establish actual system behavior.

For each learning entry, record the concept, inputs, units, evidence class, result, interpretation, assumptions and limitations. Do not record sensitive identifiers.

## 12. Expected project and assessment outcomes

The integrated project is a comparison and decision dossier for a CPU-only data utility, an OS/kernel compatibility test and a hypothetical accelerator workload. It is not a production deployment.

The dossier should contain:

- Workload requirements and compatibility checks.
- Native, VM, container, WSL/backend and remote execution diagrams.
- Comparison of local and remote options, including rejected alternatives.
- Conservative resource and synthetic cost calculations.
- Trust boundaries and an SSH identity-verification explanation.
- A mock resource lifecycle and teardown ledger.
- Explicit evidence classes, limitations and remaining unknowns.

The roadmap proposes an 85/100 project pass, at least 70% within each of the first five rubric categories and no mandatory safety failures. It proposes 42/48 for practice questions, with every safety-critical question correct. Use these as learning targets pending the actual approved assessment files and upstream requirements.

A simulated exercise can demonstrate conceptual reasoning; it does not prove hands-on operational proficiency, real performance, security or billing accuracy.

## 13. Module completion and mastery checklist

- [ ] Prerequisite diagnostic completed and gaps addressed.
- [ ] All 12 theoretical lessons understood and individually assessed.
- [ ] Learning notes contain corrected explanations and evidence classifications.
- [ ] Guided laboratory and independent changed-input practice completed.
- [ ] Project evaluated against its acceptance contract.
- [ ] Practice assessment passed with all critical safety concepts correct.
- [ ] Native, VM, container, WSL and cloud architectures can be redrawn and explained independently.
- [ ] Resource and cost rejection decisions can be justified with new inputs.
- [ ] No unsupported live claims, unapproved actions or safety vetoes.
- [ ] Remaining limitations and deferred operational skills recorded.
- [ ] Final mastery assessment completed; failed checks corrected and retested.

Completion is not a claim of production readiness. Follow the approved curriculum gates, including any independently required evidence, before marking the module mastered.

## 14. Connection to subsequent learning

This module prepares you for `16-GPU-and-AI-Accelerator-Architecture`, `17-System-Performance-Measurement-and-Troubleshooting`, developer-workstation and programming-readiness modules, and `02-Linux_Fundamentals/`. Its concepts are reused in data engineering, DevOps, ML engineering, backend systems, full-stack AI, enterprise cloud and governed AI workflow engineering.

Deeper tool configuration, orchestration, security enforcement, cloud operations, benchmarking and production deployment remain deferred to their designated learning areas.

## 15. Start here

Finish your initial definitions and readiness diagnostic. Establish your private notes convention using `learning-notes.md`.

The first theoretical lesson is:

`01-physical-hosts-guests-and-virtual-hardware.md`

Your objective in that lesson will be to understand how a physical computer can support guest computing environments without creating additional physical resources.
