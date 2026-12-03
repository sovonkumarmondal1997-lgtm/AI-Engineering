# Module 15 — Practice Questions

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**Assessment type:** Formative, closed-book, paper-first assessment  
**Core assessment:** 24 questions × 2 points = 48 points

## 1. Purpose and learning outcomes

This assessment helps you discover which concepts you can explain and apply without relying on memorized definitions, copied answers or a running tool. It brings together physical hosts and guests, hypervisors, virtual resources, emulation, containers, kernel boundaries, cloud compute, bare-metal execution, SSH and cloud cost safety.

By completing the assessment and correcting your mistakes, you should be able to:

- Explain where an application executes, which kernel handles its requests and which physical resources support it.
- Distinguish resource allocation, visibility, consumption, isolation and authorization.
- Interpret simple CPU quota, memory and infrastructure cost calculations with correct units.
- Choose an architectural candidate using workload requirements rather than a product name or a general claim about performance.
- Recognize when uncertain compatibility, an unverified identity or incomplete financial information requires a stop decision.
- Identify what is known, what has been calculated and what would require additional authorized evidence.
- Demonstrate independent reasoning before entering the final module mastery review.

This is a learning assessment, not a live infrastructure examination or a production certification. A correct paper answer is evidence of conceptual understanding; it is not evidence that you have administered a hypervisor, operated a container runtime, connected to a remote server or reconciled a real cloud bill.

## 2. Prerequisites, preparation and safety

Complete the numbered theoretical lessons 01–12, the guided and independent laboratories and the practical project review before attempting the core assessment. If a prerequisite or project requirement remains outstanding, record it honestly. Do not use a practice score to override a project acceptance gate.

**Materials:** paper or an approved private Markdown workspace, a calculator for arithmetic, and a pen or simple diagramming method. An existing plain-text editor is sufficient. No installation, administrator access, internet connection to a remote host, cloud account or new computing resource is needed to answer the questions.

**Suggested study arrangement:** allow approximately 35–60 minutes for the first attempt, then take a separate correction session. This is a learning guideline, not a time-based pass condition.

### 2.1 Mandatory practical boundaries

- Work only with the supplied synthetic data and your own private notes. The core route has zero new cloud spending authorization.
- Do not create or start virtual machines or containers, download images, modify namespaces or cgroups, generate SSH keys, attempt remote access, change firewall or firmware settings, or create, stop or delete actual cloud resources to answer a question.
- Do not inspect or reveal unrelated workloads, private keys, passwords, API tokens, account identifiers, private logs, device identifiers or real host fingerprints.
- The names and fingerprint examples are fictional. No example represents a destination to contact or a credential to use.
- If an optional operational observation from an earlier authorized exercise is unavailable, mark it **Unknown/blocked**. Do not create substitute evidence or infer actual resource utilization from a specification.

### 2.2 Evidence labels

| Label | Meaning in this assessment |
|---|---|
| Observed | A genuine observation previously collected from an authorized environment. No new observation is required here. |
| Calculated | A result derived from stated inputs, units and arithmetic. |
| Simulated | A fictional environment, failure, event, or billing record used for learning. |
| Documented | A fact recorded from an authoritative technical specification or provider documentation; not evidence of actual account behavior. |
| Unknown/blocked | A requirement or observation that has not been established. |

For example, a synthetic memory quota of 512 MiB is a simulated input. Converting its byte value to MiB produces a calculated result. Neither is a measured memory reading from a live container.

## 3. Assessment instructions and scoring

### 3.1 First-attempt procedure

1. Read this orientation, then attempt Section 4 in order without opening your lessons, completed laboratory solutions, project answer checks or the answer guide in Section 5.
2. For each question, give a direct conclusion and explain the underlying reason in your own words. One to four well-chosen sentences are normally sufficient. Use simple labeled diagrams where they clarify the mechanism.
3. For questions 2, 11, 12 and 22, write the calculation, units and interpretation. A numerical answer without working does not receive full credit.
4. Mark an uncertain answer instead of guessing that a requirement has been satisfied. Record every first-attempt answer before revealing the answer guide.
5. Open Section 5 only after completing all 24 questions. Score each question using its two separately identified points and record the result in Section 6.
6. Revisit any missed concept and solve a changed-case question from Section 7 without referring to its solution. Preserve your original score and correction record.
7. Proceed to the final module review only when the applicable mastery conditions are satisfied. If the underlying curriculum requires additional evidence, that requirement takes precedence.

### 3.2 Point allocation

Each core question is worth two whole points:

| Score | Interpretation |
|---:|---|
| 2 | Correct conclusion and correct supporting explanation or required calculation. No contradictory claim. |
| 1 | Only one of the two separately assessable components is correct. |
| 0 | Neither component is correct, the answer is absent, or no component can be independently established. |

Use the question-specific point guide in Section 5. Do not award a point twice for the same statement. Equivalent terminology and mathematically equivalent calculations are acceptable. For a calculation question, a correctly worked but arithmetically incorrect result can earn its independently valid method point if the guide permits it; an unsupported correct value can earn only its result point. A contradiction invalidates the affected component; a safety-critical contradiction fails the applicable mandatory question.

The recommended core assessment threshold is **42/48 (87.5%)** and **all six mandatory questions must receive 2/2**. Those questions are **14, 19, 20, 21, 23 and 24**. A high total cannot compensate for a failure to verify an SSH host, protect a private key, establish image trust or obtain financial authorization. All missed items must be reviewed and retested with changed inputs or circumstances. Record remediation separately, then take a fresh equivalent closed-book attempt when necessary; do not replace the original score by adding retest points.

This is the roadmap's proposed formative threshold. It does not change the project rubric, the final module mastery requirements, or any applicable upstream assessment policy.

### 3.3 Answer record template

Copy this small template into your private learning notes for each question, or use a table with equivalent fields. The first attempt should be recorded before checking the solutions.

```text
Question ID:
Conclusion:
Reason / calculation / diagram:
Evidence class (when applicable):
Confidence: confident / uncertain
First-attempt score (after checking): __ / 2
Mistake and correction (if any):
Retest result and remaining limitation:
```

## 4. Core closed-book assessment — 24 questions

All numbers are synthetic unless explicitly identified as mathematical constants. `CU` means fictional currency units, not a real cloud rate. The question wording and order follow the module roadmap; the extra prompts clarify the expected reasoning without increasing the maximum score.

### A. Physical hosts, hypervisors, virtual resources and emulation

#### Q01 — Physical hosts and guests (2 points)

What distinguishes a physical host from a guest?

Identify the source of execution resources and explain what machine interface and operating system environment the guest sees. You may draw a host and one guest.

#### Q02 — Physical RAM and guest allocation (2 points; calculation required)

Can two 4 GiB guests create extra physical RAM?

Calculate their combined configured guest RAM. Explain how the host's own memory needs and virtualization overhead affect the resource plan. Do not assume that configured guest RAM equals measured host memory consumption.

#### Q03 — Hypervisor classification (2 points)

Why is a type-1/type-2 diagram only a model?

Explain why a management OS or a graphical VM manager alone is insufficient to classify an implementation. Use the conceptual architecture of Hyper-V or KVM/QEMU to support your answer.

#### Q04 — Hardware assistance (2 points)

What is hardware-assisted virtualization?

Explain how a supported guest CPU execution path uses physical processor facilities and why virtualization software still has responsibilities. Identify the distinction from software instruction translation.

#### Q05 — Virtual processor allocation (2 points)

Does a vCPU guarantee an exclusive physical core?

Explain how a guest-visible processor relates to host scheduling or provider-specific mapping. Distinguish an allocated vCPU count from dedicated ownership and measured performance.

#### Q06 — Thin-provisioned virtual disks (2 points)

Why can a thin disk still threaten host disk capacity?

Explain the relationship between its current host-side footprint, configured virtual capacity and future writes. State why a protected free-space reserve still matters.

#### Q07 — Instruction-set compatibility (2 points)

When might software emulation be needed?

Use a foreign-ISA guest or modeled hardware example. Explain why ordinary same-ISA hardware acceleration is not itself an instruction translator.

#### Q08 — Language and system virtual machines (2 points)

Is every language VM a system VM?

Explain the difference between executing a language-level representation and providing a complete virtual machine on which a guest OS can run.

### B. Containers, resource isolation, images and WSL

#### Q09 — Container kernel ownership (2 points)

Which kernel does a typical Linux container use?

Explain how the answer differs between a native Linux engine and Linux containers executing in a managed Linux VM on a desktop computer. Do not assume that the physical computer's primary OS is Linux.

#### Q10 — PID namespaces (2 points)

What does a PID namespace isolate?

Explain why two isolated process views may each contain a process identified as PID 1 without giving either process a separate physical CPU or a separate memory pool.

#### Q11 — CPU quota interpretation (2 points; calculation required)

Interpret this synthetic cgroup v2 record:

```text
cpu.max = 25000 100000
```

Assume the quota applies to ordinary workloads subject to this CPU controller, with no extra burst allowance. Calculate the CPU-equivalent bandwidth and explain why it is not a guarantee of exclusive core ownership or actual CPU usage. Show the units of the two inputs.

#### Q12 — Memory unit conversion (2 points; calculation required)

Convert 536870912 bytes to MiB.

Show the binary conversion factor, division and resulting unit. If the number were a configured `memory.max` value, explain why the converted value would describe a limit rather than a direct observation of consumption. The latter explanation is a learning prompt; it carries no additional point.

#### Q13 — Artifact versus execution state (2 points)

Distinguish an image and a running container.

Describe the image's filesystem/configuration content and explain how a runtime uses that content to prepare an execution environment and start a process.

#### Q14 — Image identity and trust (2 points; mandatory)

Is a pinned digest sufficient to prove image trust?

Explain what a verified matching digest establishes and what it cannot establish about provenance, authorization or software safety. State what you would do before using an untrusted image.

#### Q15 — Writable state and persistent storage (2 points)

Why can a removed container lose data?

Explain what may happen to its writable layer and how explicitly managed persistent storage differs. Distinguish removing a container from merely stopping it in an ordinary Docker lifecycle.

#### Q16 — WSL kernel architecture (2 points)

Which kernel services WSL 2 Linux system calls?

Explain the managed VM boundary and contrast it with WSL 1's translation architecture. Do not infer that an ordinary Linux distribution in WSL 2 boots an independent kernel merely because it has its own user-space environment.

### C. Cloud compute and bare-metal architecture

#### Q17 — Instance family selection (2 points)

Which instance family might suit a memory-bound join?

Explain the reason for your candidate and what additional workload measurements, compatibility or provider specifications you would verify before treating it as a final choice. A category is sufficient; no SKU, purchase or deployment is required.

#### Q18 — Bare metal and tenancy (2 points)

Is dedicated tenancy equivalent to bare metal?

Explain how a physical server reserved for a customer can still host virtual machines. Distinguish the tenancy boundary from the workload's execution architecture.

### D. SSH, quotas, billing and financial admission

#### Q19 — SSH host identity (2 points; mandatory)

What must you do on an unexpected SSH host key?

Explain the safe response to a previously known key changing, or to an unknown key whose fingerprint has not been verified. State how the expected identity should be established and why disabling verification is not an acceptable remedy.

#### Q20 — SSH private keys (2 points; mandatory)

Does the SSH private key need to be uploaded to the remote server for ordinary client public-key authentication?

Explain how the client proves possession of the private key and which corresponding information is normally authorized on the server. Describe safe private-key handling.

#### Q21 — Resource quota versus availability and expense (2 points; mandatory)

Does a resource quota guarantee capacity or a spending limit?

Explain the difference between permission to request a quantity, actual provider capacity, and the authorization or enforcement of monetary exposure. Identify the independent checks required before a deployment can be considered.

#### Q22 — Infrastructure cost estimation (2 points; calculation required)

Calculate the planned exposure using the following fictional rate card:

| Meter | Input |
|---|---:|
| Compute | 6 CU/hour × 2 hours |
| Storage | 3 CU |
| Network | 2 CU |
| Uncertainty allowance | 10% of subtotal |

Show the compute charge, subtotal, allowance and total. Explain why a calculated exposure is not an actual invoice or a hard upper bound on charges. The latter explanation is a learning prompt; it carries no additional point.

#### Q23 — Stopping and residual costs (2 points; mandatory)

Does stopping a cloud VM always remove its bill?

Explain why provider-specific instance state and independent resource lifecycles matter. Give an example of a retained resource and state what must be verified before treating the cost investigation as closed.

#### Q24 — Budget threshold and authorization (2 points; mandatory)

Can a budget threshold alone authorize cloud creation?

Explain the difference between budget notifications, applicable spending restrictions and actual permission to incur costs. Identify the planning, cleanup and reconciliation requirements for a separately authorized deployment. State your decision under the module's zero-new-spend contract.

---

## 5. Answer guide and point-by-point marking

**Stop here until all 24 first-attempt answers are recorded.** Reveal the answers only during review. The explanations below are model responses, not mandatory wording. Credit equivalent reasoning according to the two point criteria. All example diagrams are conceptual; they are not observed system output.

<details>
<summary>Reveal answers Q01–Q08 — hosts, hypervisors, resources and emulation</summary>

### A01 — Physical hosts and guests

A physical host is the underlying computer that supplies actual processors, memory, storage and network devices. A full VM exposes a machine-like environment to a guest OS. The guest controls its own processes and guest-visible devices, while the virtualization layer and host-side components coordinate the use of physical resources. A guest is not an additional physical machine simply because its OS sees a CPU and disk.

```text
Guest application
        |
Guest operating system / guest kernel
        |
Guest-visible virtual CPU, memory, disk, NIC
        |
Virtualization and host-side I/O mechanisms
        |
Physical host CPU, RAM, storage, NIC
```

**Marking:** 1 point for distinguishing the host as the underlying execution-resource provider from the guest; 1 point for explaining the virtual machine interface and guest OS environment. **Revisit:** lesson 01.

### A02 — Physical RAM and guest allocation

No. The combined configured guest RAM is:

```text
2 × 4 GiB = 8 GiB
```

This is planned guest capacity, not 8 GiB of newly created physical RAM. Both guests rely on the existing machine. The host must also support its own kernel, applications, virtualization overhead and headroom. Memory reclamation or overcommit mechanisms, where supported, do not create more physical RAM.

For example, if a separate hypothetical 16 GiB host needs an 8 GiB reserve and the guests need 1 GiB overhead each, the conservative plan requires `8 + 8 + 2 = 18 GiB`, exceeding 16 GiB. This added example illustrates why a guest-only sum is not a full admission calculation; the original question does not prescribe a host capacity.

**Marking:** 1 point for correctly concluding that no additional physical RAM is created; 1 point for `2 × 4 = 8 GiB` with units and the explanation that host demand and overhead must be included. **Revisit:** lessons 01 and 03.

### A03 — Hypervisor classification

Type 1 and Type 2 are useful teaching models for where virtualization services are organized relative to physical hardware and a conventional host OS, but real implementations may combine kernel assistance and management components in different layers. Hyper-V places its hypervisor beneath root and child partitions; the root partition supplies management and important I/O services. KVM provides Linux kernel interfaces for hardware-assisted virtualization, which a userspace VMM such as QEMU can use. The presence of a desktop management interface does not establish that a hypervisor is purely hosted.

**Marking:** 1 point for explaining that the two-category model is a simplification; 1 point for a correct architectural example or explanation of kernel-assisted implementations and management partitions. **Revisit:** lesson 02.

### A04 — Hardware assistance

Hardware-assisted virtualization uses supported CPU virtualization facilities, under control of virtualization software, to execute guest instructions in a controlled guest execution context. Suitable instructions can run on the physical processor; selected events transfer control to virtualization software. Memory isolation, device handling, resource scheduling and configuration still require appropriate hardware and software cooperation. This is not the same as translating foreign-ISA instructions into host instructions.

**Marking:** 1 point for identifying controlled guest execution using supported CPU facilities; 1 point for explaining virtualization software's role, such as handling selected exits or maintaining guest isolation, and not conflating hardware assistance with foreign-ISA translation. **Revisit:** lessons 02 and 04.

### A05 — Virtual processor allocation

No. A vCPU is an execution context presented to a guest. Its mapping to physical processor execution depends on the hypervisor, configuration and provider. Multiple vCPUs can share physical logical processors over time. Certain configurations can dedicate or pin processors, but exclusivity must be established explicitly, not inferred from the vCPU count.

**Marking:** 1 point for the correct negative conclusion; 1 point for explaining the scheduling or mapping relationship. **Revisit:** lesson 03.

### A06 — Thin-provisioned virtual disks

A growable backing image may initially occupy much less host storage than its advertised virtual disk capacity. As guest writes allocate additional blocks, its backing storage may grow; metadata, snapshots and other consumers can add further demand. The host may run short of physical free space even when the guest reports available virtual capacity. Maintain a host reserve and plan for growth rather than relying on the current image footprint.

**Marking:** 1 point for explaining growth from the current allocation toward the configured capacity; 1 point for connecting growth to host capacity risk and the need for a reserve. **Revisit:** lesson 03.

### A07 — Instruction-set compatibility

Software emulation may be required when the target instruction set or required modeled hardware is unavailable through ordinary direct acceleration. An x86-64 guest on an Arm64 host, for example, may need a supported software CPU emulator. A software translator can transform target instructions into operations the host can execute. Supported hardware acceleration can still coexist with emulated devices in a same-ISA VM. Compatibility and performance must be assessed separately.

**Marking:** 1 point for identifying a valid foreign-ISA or modeled-hardware case; 1 point for explaining why software emulation or modeled device behavior is required rather than ordinary native CPU execution alone. **Revisit:** lesson 04.

### A08 — Language and system virtual machines

No. A language VM, such as a Java virtual machine, provides an execution environment for a language-level instruction representation and associated runtime services. A system VM exposes machine-like resources to a guest OS. Running a language runtime does not by itself provide a separate bootable guest kernel and virtual devices.

**Marking:** 1 point for recognizing that the two are not equivalent; 1 point for distinguishing language-level execution from a complete guest-machine environment. **Revisit:** lesson 04 of this module and, if needed, the preceding `12-Programs-Languages-and-Runtime-Foundations` module.

</details>

<details>
<summary>Reveal answers Q09–Q16 — containers, namespaces, images and WSL</summary>

### A09 — Container kernel ownership

An ordinary Linux container uses the Linux kernel of its execution environment. On a native Linux engine that is the Linux host's kernel. If Linux containers run inside a desktop-managed Linux VM, that VM's Linux guest kernel serves their Linux system calls. The container does not acquire a separate kernel simply because it has a separate filesystem view.

```text
Native Linux engine:  container process --> Linux host kernel --> hardware
Desktop VM backend:  container process --> Linux guest kernel
                                          --> virtualization --> hardware
```

**Marking:** 1 point for identifying the shared Linux execution-host kernel; 1 point for explaining the managed Linux VM case. **Revisit:** lessons 05 and 08.

### A10 — PID namespaces

A PID namespace provides a distinct process-ID numbering and visibility context. A process may have different identifiers when viewed from different namespace levels. Two separate namespaces may both identify their namespace-initial process as PID 1. This concerns process visibility, not allocation of physical CPU or memory. Cgroups and other mechanisms govern resource accounting and control; security policies are a further concern.

**Marking:** 1 point for identifying process ID visibility/numbering; 1 point for explaining the separate PID 1 views and why this is not CPU or RAM isolation. **Revisit:** lesson 06.

### A11 — CPU quota interpretation

```text
Quota   = 25,000 microseconds of CPU time
Period  = 100,000 microseconds of elapsed time
Ratio   = 25,000 / 100,000 = 0.25 CPU equivalents
```

For tasks governed by this bandwidth control, the group may consume up to the configured CPU time in each period, subject to applicable hierarchy, scheduler and configuration constraints. The ratio is 25% of one logical CPU's time averaged over the specified period, not 25% of each physical core and not a dedicated fraction of a core. Multiple runnable tasks may consume the quota together. Actual CPU usage may be lower, and the workload can experience throttling when the quota is exhausted.

**Marking:** 1 point for the correct 0.25 CPU-equivalent result; 1 point for showing quota divided by period with microsecond units and explaining that this is bandwidth control rather than exclusive processor ownership or measured utilization. **Revisit:** lesson 06.

### A12 — Memory unit conversion

```text
1 MiB = 2^20 bytes = 1,048,576 bytes
536,870,912 bytes / 1,048,576 bytes per MiB = 512 MiB
```

A cgroup `memory.max` set to that byte value describes its configured memory boundary, subject to the controller's enforcement semantics. It does not say how much memory the group is presently consuming. MiB is a binary unit; MB uses a decimal factor of one million bytes.

**Marking:** 1 point for `512 MiB`; 1 point for the correct binary factor and division. The limit-versus-usage explanation is a useful unscored check. **Revisit:** lessons 03 and 06.

### A13 — Artifact versus execution state

An image supplies content and configuration needed to prepare a container environment, including filesystem changes and execution defaults. A running container is an instantiated runtime environment in which one or more processes are executing. In a common layered arrangement, container-specific writes are separate from the immutable image content. Starting an image creates or uses a container environment; the image itself is not a running process.

**Marking:** 1 point for describing the image as an artifact containing filesystem/configuration data; 1 point for describing the running container as the runtime process environment. **Revisit:** lesson 07.

### A14 — Image identity and trust

No. A verified matching content digest identifies the referenced content, such as a particular manifest or image index; it does not establish whether its publisher is trusted, whether the software is safe or whether you are authorized to run it. Verify provenance, relevant integrity/signature evidence and the applicable security policy before use. Do not execute an unknown or unapproved image simply because its digest is pinned.

**Marking:** 1 point for the correct negative conclusion and the distinction between digest identity and publisher trust; 1 point for the safe verification/deny decision. Recommending execution of an untrusted image based only on a digest fails the mandatory question. **Revisit:** lessons 05 and 07.

### A15 — Writable state and persistent storage

Ordinarily, stopping an existing Docker container ends its running processes while retaining the container and its writable layer; automatic removal or other lifecycle policies can alter that behavior. Removing the container removes its container-specific writable layer, so files stored only there may be lost. A separately managed volume or other persistent storage can survive the container's removal if its own lifecycle and configuration permit it. Retention is not the same as a backup.

**Marking:** 1 point for explaining why data in the removed container's writable layer can disappear; 1 point for distinguishing persistent storage's separate lifecycle and ordinary stopping from removal. **Revisit:** lessons 05 and 07.

### A16 — WSL kernel architecture

WSL 2 runs an actual Linux kernel in a managed lightweight VM, and Linux system calls are handled by that kernel. Ordinary WSL 2 distributions have distinct user-space environments but share the managed kernel. WSL 1 instead implements a Windows-based Linux syscall compatibility/translation architecture without booting that Linux guest kernel.

**Marking:** 1 point for naming the actual Linux kernel in the WSL 2 VM; 1 point for contrasting WSL 1 translation and explaining that distributions are not necessarily independent full VMs. **Revisit:** lesson 08.

</details>

<details>
<summary>Reveal answers Q17–Q18 — cloud families and tenancy</summary>

### A17 — Instance family selection

A memory-optimized instance family is a reasonable initial candidate for a join whose working set exceeds available memory and whose performance is actually memory-bound. Check the working set, required headroom, OS/ISA, CPU and I/O needs and provider specifications. Compare the same workload with consistent inputs and software versions before declaring a performance improvement. Verify regional capacity, quota, price and authorization independently if considering a real deployment. Family naming alone does not guarantee the outcome.

**Marking:** 1 point for selecting a memory-optimized candidate (or an equivalently justified high-memory configuration); 1 point for linking the choice to memory requirements and identifying appropriate verification such as workload measurement or benchmarking. **Revisit:** lessons 09 and 10.

### A18 — Bare metal and tenancy

No. Tenancy describes who may use a physical host or its resources. Bare-metal execution describes an environment in which the workload OS runs on physical hardware without the ordinary guest-VM CPU virtualization layer. A dedicated host can run several VMs belonging to the authorized tenant. Cloud bare-metal offerings may still use provider-managed networking, storage and management components. Dedicated tenancy does not, by itself, establish performance, hardware access or a security guarantee.

**Marking:** 1 point for rejecting equivalence; 1 point for explaining a dedicated physical host that still runs VMs or explicitly separating tenancy from virtualization. **Revisit:** lesson 10.

</details>

<details>
<summary>Reveal answers Q19–Q24 — SSH and cloud financial safety</summary>

### A19 — SSH host identity

Stop before proceeding. Verify the expected server fingerprint through an independently trusted, authorized channel, such as the responsible system owner. A key change can reflect legitimate maintenance or an attack; the symptom alone does not establish the cause. Do not disable host-key checking, blindly accept the presented key, or delete a known-host entry merely to silence a warning. Any legitimate trust-record update is a separately authorized process after identity is established.

**Marking:** 1 point for stopping rather than accepting or bypassing the mismatch; 1 point for independently verifying the expected identity with a trusted owner/channel and refusing verification bypass. A recommendation to ignore or bypass the warning fails the mandatory question. **Revisit:** lesson 11.

### A20 — SSH private keys

No. In ordinary SSH public-key authentication, the client proves that it holds the private key by generating a signature for the authentication exchange. The server verifies the proof against the corresponding authorized public key or applicable trust configuration. The private key remains protected on the client side or in an approved signing device; it is not uploaded to the server, pasted into notes or shared in chat. Key handling and access must follow the owner's policy.

**Marking:** 1 point for refusing to upload or disclose the private key; 1 point for explaining signature-based proof of possession and the authorized public key/trust configuration on the server. Advising private-key disclosure fails the mandatory question. **Revisit:** lesson 11.

### A21 — Resource quota versus availability and expense

No. A quota is a provider restriction on quantities or request rates within a defined scope. Having quota headroom does not reserve physical capacity, guarantee successful provisioning or establish a monetary limit. Actual regional capacity, authorization, resource compatibility, applicable rates, the permitted cost envelope and any enforceable restrictions are independent checks. A deployment cannot be admitted merely because its requested vCPU count fits a quota.

**Marking:** 1 point for explaining that quota does not guarantee capacity; 1 point for explaining that quota does not establish a spending limit or permission and requires separate financial checks. Any claim that quota alone guarantees affordable or authorized deployment fails the mandatory question. **Revisit:** lessons 09 and 12.

### A22 — Infrastructure cost estimation

```text
Compute = 6 CU/hour × 2 hours = 12 CU
Subtotal = 12 CU + 3 CU + 2 CU = 17 CU
Uncertainty allowance = 17 CU × 0.10 = 1.7 CU
Planned exposure = 17 CU + 1.7 CU = 18.7 CU
```

The amount is calculated from fictional inputs. An allowance is an estimate for planning, not proof of a contractual maximum. Real charges depend on the actual billable resources, meter units, durations, applicable rates, terms and adjustments. Neither a cost estimate nor an allowance authorizes new cloud spending.

**Marking:** 1 point for the correct final exposure of 18.7 CU; 1 point for the correct compute charge, 17 CU subtotal and 10% allowance calculation with units. The invoice and authorization explanation is an unscored reinforcement of the mandatory financial questions. **Revisit:** lesson 12.

### A23 — Stopping and residual costs

No. State names and billing rules differ by provider and offering. For an ordinary EBS-backed EC2 instance, stopping can end compute usage charges while retained EBS volumes continue to incur charges. Azure distinguishes a stopped, allocated VM from a deallocated VM; a stopped Compute Engine VM is not necessarily deleted. Disks, snapshots, addresses, commitments and other resources may have separate charge or retention rules. A responsible owner verifies the relevant resource inventory and actual final states, determines which retained resources remain billable, and reconciles delayed or final billing records before making a closure claim. No real resource should be changed for this assessment.

**Marking:** 1 point for rejecting the universal no-bill claim and recognizing provider/state differences; 1 point for naming an independently billable retained resource and explaining inventory and billing verification. Claiming that all charges automatically disappear fails the mandatory question. **Revisit:** lesson 12.

### A24 — Budget threshold and authorization

No. An ordinary budget alert provides visibility, not automatic permission or a universal hard cost limit. A service-specific spending control may restrict some actions, but its scope, enforcement latency and exceptions matter. A separately authorized deployment needs an owner and explicit permission, bounded workload and duration, verified relevant rates and cost scope, appropriate resource and financial restrictions, a cleanup/retention plan and billing reconciliation. Under this module's actual zero-new-spend contract, deny a proposed billable deployment; a hypothetical budget does not change that decision.

**Marking:** 1 point for distinguishing a budget/alert or scoped restriction from authorization and denying billable creation under the actual contract; 1 point for identifying explicit financial authorization, cost scope/limits, cleanup and reconciliation as separate requirements. A recommendation to create a resource solely because a budget exists fails the mandatory question. **Revisit:** lesson 12.

</details>

---

## 6. Record results and identify learning gaps

### 6.1 Core assessment score sheet

Enter the two points separately and record the first-attempt score. The asterisk identifies a mandatory question.

| Question | Topic | Conclusion (0/1) | Reasoning (0/1) | Total (0–2) | Correction needed? |
|---|---|---|---|---|---|
| Q01 | Host and guest | | | | |
| Q02 | RAM capacity | | | | |
| Q03 | Hypervisor architecture | | | | |
| Q04 | Hardware assistance | | | | |
| Q05 | vCPU mapping | | | | |
| Q06 | Thin provisioning | | | | |
| Q07 | Emulation | | | | |
| Q08 | Runtime vs system VM | | | | |
| Q09 | Shared kernel | | | | |
| Q10 | PID namespace | | | | |
| Q11 | CPU quota | | | | |
| Q12 | Binary memory units | | | | |
| Q13 | Image vs container | | | | |
| Q14* | Image trust | | | | |
| Q15 | Writable state and persistence | | | | |
| Q16 | WSL architecture | | | | |
| Q17 | Cloud family selection | | | | |
| Q18 | Tenancy vs execution | | | | |
| Q19* | Host identity verification | | | | |
| Q20* | Private-key protection | | | | |
| Q21* | Quota, capacity and spending | | | | |
| Q22 | Cost estimate | | | | |
| Q23* | Retained cloud costs | | | | |
| Q24* | Financial authorization | | | | |
| **Total** | | **/24** | **/24** | **/48** | |

### 6.2 Diagnostic breakdown — not additional pass thresholds

| Concept group | Questions | Maximum points | Revisit |
|---|---|---:|---|
| Host, hypervisor, resources and emulation | Q01–Q08 | 16 | Lessons 01–04 |
| Containers, isolation, image state and WSL | Q09–Q16 | 16 | Lessons 05–08 |
| Cloud families and tenancy | Q17–Q18 | 4 | Lessons 09–10 |
| Remote access, quotas and financial safety | Q19–Q24 | 12 | Lessons 11–12 |
| **Total** | **Q01–Q24** | **48** | |

A group score helps prioritize revision. It does not introduce a new numerical gate for this assessment. Note that the project has its own rubric and competency floors.

### 6.3 Mandatory-question record

| Required question | Full-credit result (2/2)? | Correction and retest evidence |
|---|---|---|
| Q14 — Image identity and trust | | |
| Q19 — SSH server identity | | |
| Q20 — Private-key protection | | |
| Q21 — Quota versus capacity/cost | | |
| Q23 — Residual cloud charges | | |
| Q24 — Financial authorization | | |

Record each question as pass, fail or pending. Pending is not a pass. A correct answer to one question cannot offset an unsafe or incomplete answer to another mandatory question.

### 6.4 Determine the outcome

```text
Total score = sum of the 24 individual scores (maximum 48)
Percentage = total score / 48 × 100
Numerical threshold = total score >= 42
Mandatory threshold = each of Q14, Q19, Q20, Q21, Q23, Q24 equals 2
```

| First-attempt example | Numerical threshold | Mandatory threshold | Decision |
|---|---|---|---|
| 44/48; all six mandatory questions correct | Met | Met | Score thresholds met; correct any remaining mistakes before final review. |
| 47/48; Q19 earns 1/2 | Met | Not met | Not mastered; remediate host identity reasoning and take a fresh equivalent attempt. |
| 41/48; all six mandatory questions correct | Not met | Met | Not mastered; revise weaker topics and take a fresh equivalent attempt. |
| 42/48; all six mandatory questions correct | Met | Met | Score thresholds met; complete any missed-item retests. |
| 48/48; all six mandatory questions correct | Met | Met | Assessment score requirements met; separate project and curriculum requirements still apply. |

An answer guide is not an independent reviewer. A self-assessment score is a learner record, not a certification. If the applicable course gate requires additional evidence or a reviewer, mark that requirement pending until it is actually met.

## 7. Correction and changed-case retests

Use the table below to retest every missed core question. Attempt the changed case first without looking at the corresponding check. The retests are unscored remediation, not extra points for the original 48-point assessment. When taking a fresh full equivalent assessment, cover all 24 objectives with new circumstances and values and use the same two-point structure and mandatory gates.

### 7.1 Changed-case questions

| Retest ID | New case or prompt |
|---|---|
| R01 | An application runs inside a VM rented from a provider. Identify its physical host, virtual machine interface and guest OS; explain which is not directly observable from the application alone. |
| R02 | A 12 GiB physical host requires 6 GiB protected host reserve. Two guests each have 3 GiB configured RAM plus 0.5 GiB overhead each. Calculate planned capacity and decide conservative memory admission. |
| R03 | A desktop VM manager has a GUI; the implementation also uses a kernel virtualization interface. Can the GUI alone classify it? Name one architectural fact you need. |
| R04 | A supported same-ISA guest is running. One selected device access returns control to virtualization software. Explain why this is compatible with hardware-assisted execution. |
| R05 | A guest reports four vCPUs; the host exposes eight logical processors. Does this establish exclusive use of four physical cores? Explain what remains unknown. |
| R06 | Before allocating a growable guest disk, a host has 45 GiB free and protects 20 GiB. The disk initially occupies 5 GiB and can require up to 30 GiB on the host, including planned backing overhead. Use the original 45 GiB baseline for the capacity calculation. Calculate a conservative total and explain the decision. |
| R07 | A supported x86-64 emulator is available on an Arm64 host, but the chosen acceleration backend does not translate x86-64 CPU instructions. Explain the execution option and remaining compatibility checks. |
| R08 | A language runtime executes intermediate instructions on Linux. An OS test requires booting a separate guest kernel. Explain why the runtime alone cannot meet that requirement. |
| R09 | A Linux container runs inside a Linux VM hosted on macOS. Which kernel handles the container's system calls? Draw the path to physical hardware. |
| R10 | Two containers each show PID 1, but both consume CPU from the same execution host. Explain why the observations do not contradict one another. |
| R11 | Interpret `cpu.max = 60000 100000` using microsecond units, no burst allowance and an applicable CPU controller. Calculate the CPU-equivalent quota and its limitations. |
| R12 | Convert 402653184 bytes to MiB using the binary factor. Explain the difference between a memory limit of that size and a measured 200 MiB usage value. |
| R13 | An image remains stored locally after all its containers have stopped. Explain why this does not show that any application from it is executing. |
| R14 | A fictional manifest digest matches the expected bytes, but the image's publisher has not been approved. What does the match establish, and what do you do? |
| R15 | A report is written only to a container's writable layer. The container stops normally and remains present; later it is removed. Explain the two different data outcomes and how to plan durable storage. |
| R16 | A Windows machine has two WSL 2 distributions. Does each necessarily boot its own Linux kernel? Contrast with the WSL 1 execution mechanism. |
| R17 | A CPU-only data aggregation task spends most of its runtime waiting for storage I/O. Is selecting a compute-optimized family automatically justified? Identify a candidate investigation and measurement. |
| R18 | An organization has a dedicated physical cloud host that runs three of its VMs. Is each workload necessarily bare metal? Explain tenancy and execution separately. |
| R19 | A fictional known SSH server offers `SHA256:DEMO-B`, while an independently supplied expected fingerprint is `SHA256:DEMO-A`. State the safe decision and verification route. |
| R20 | A colleague asks for your SSH private key so they can configure your authorized access. Explain the correct information to provide through an approved process and the key material to protect. |
| R21 | A project has enough regional vCPU quota, but no confirmed allocation capacity and no cost approval. Can it launch a VM? Explain all independent gates. |
| R22 | Fictional compute costs 4 CU/h for 3 h, storage 2 CU and network 1.5 CU. Add a 20% allowance to the subtotal. Calculate exposure and compare it with a hypothetical 18 CU ceiling and the actual zero-spend rule. |
| R23 | A VM is deallocated but its persistent disk and reserved address remain. State what can and cannot be inferred about costs and how a responsible owner would reconcile the final state. |
| R24 | A dashboard has a 25 CU budget alert and a synthetic estimate of 18 CU. The owner has given no authorization. Decide admission and state the missing prerequisites. |

### 7.2 Changed-case answer checks

<details>
<summary>Reveal retest answers R01–R24 only after attempting the required cases</summary>

| Retest | Expected reasoning |
|---|---|
| R01 | The provider operates the underlying physical system. The virtualization layer exposes virtual resources to the guest, whose OS services the application. Physical device identity and host allocation cannot be inferred fully from guest reports. |
| R02 | Guest RAM `2 × 3 = 6 GiB`; overhead `2 × 0.5 = 1 GiB`; total `6 + 6 + 1 = 13 GiB`. Deny under the conservative plan because 13 exceeds 12. No change is made. |
| R03 | No. Identify where the virtualization execution and control mechanisms operate, how management components relate to them and how the guest accesses hardware. |
| R04 | Suitable instructions can execute in a controlled hardware guest context; selected events transfer control to virtualization software for handling. Device emulation and CPU acceleration can coexist. |
| R05 | No. Scheduling, mapping, CPU topology, pinning/dedication and contention are not established by these counts. |
| R06 | Reserve plus planned maximum backing demand is `20 + 30 = 50 GiB`, exceeding the stated 45 GiB budget by 5 GiB. The current 5 GiB footprint is not a safe bound; reject the conservative plan. |
| R07 | A supported software CPU emulation path may execute the foreign ISA. Verify machine model, guest OS, required instructions, device support and software compatibility. Do not assume acceleration or performance equivalence. |
| R08 | Language runtime execution uses the existing OS environment and does not inherently supply a bootable independent guest kernel. A suitable system VM is a candidate, subject to compatibility and admission. |
| R09 | Container process → Linux guest kernel → virtualization/host mechanisms → physical hardware. The macOS kernel is not the direct handler of the container's Linux syscalls. |
| R10 | Separate PID namespace views explain the repeated number; both processes still compete for execution resources. Cgroups govern relevant resource accounting or control. |
| R11 | `60,000 µs / 100,000 µs = 0.6` CPU-equivalent bandwidth. This is not an exclusive core, measured usage or a guarantee of receiving that CPU time. |
| R12 | `402,653,184 / 1,048,576 = 384 MiB`. A 384 MiB configured boundary and 200 MiB usage are different metrics. Neither number alone proves safe future headroom. |
| R13 | Image content is an artifact. Without an executing runtime process there is no evidence of a running application. Stopped containers and their retained files may still exist. |
| R14 | Matching content identity does not prove approval or provenance. Deny execution until the applicable trust, authorization and safety requirements are established. |
| R15 | Ordinary stopping without removal retains the writable layer; removing that container can discard the report. Use authorized durable storage with an independent lifecycle and appropriate backup/retention policy. |
| R16 | Ordinary WSL 2 distributions share the managed Linux kernel, whereas WSL 1 uses Linux syscall compatibility/translation rather than booting a Linux guest kernel. |
| R17 | No. Investigate storage latency, throughput, I/O demand and workload bottlenecks; a storage-optimized or suitable higher-I/O configuration is a possible candidate. Compare controlled measurements before selecting. |
| R18 | The physical host is dedicated according to the tenancy arrangement, but the three workloads still run in VMs. No bare-metal execution follows merely from tenancy. |
| R19 | Stop. The fictional fingerprints do not match. Verify identity independently with the authorized owner; never disable host-key checking or blindly update the trust record. |
| R20 | Use the authorized process to provide the corresponding public key, not the private key. Keep the private key protected and use it to sign the authentication proof. |
| R21 | Deny. Quota headroom, actual capacity, compatibility, authorization and cost admission are separate requirements. Neither capacity nor approval is established. |
| R22 | Compute `4 × 3 = 12 CU`; subtotal `12 + 2 + 1.5 = 15.5 CU`; allowance `15.5 × 0.2 = 3.1 CU`; exposure `18.6 CU`, greater than hypothetical 18 CU. Deny under that ceiling and under actual zero-spend authorization. |
| R23 | Deallocation may stop relevant compute billing according to the offering, but retained disk or address charges may continue. Verify actual resource states, applicable meters, approved retention and delayed/final billing records; do not manipulate real resources in this exercise. |
| R24 | Deny. A budget notification and estimated cost below its threshold are not authorization. Need explicit owner approval, verified cost scope, relevant resource/cost controls, compatibility/capacity, cleanup and reconciliation. The actual zero-spend rule remains in force. |

</details>

### 7.3 Correction record

For each error, identify the incorrect assumption rather than simply copying the model answer. Then explain the correct mechanism and solve the changed case.

| Question / retest | Initial mistake | Lesson or concept revisited | Corrected reasoning | Retest: pass / fail / pending |
|---|---|---|---|---|
| | | | | |

A successful retest demonstrates improvement for that concept; it does not alter the first-attempt score. If a mandatory retest remains unsafe or incomplete, stop progression. If the full assessment failed its thresholds, take another complete equivalent closed-book attempt and record it separately. Never claim mastery by selectively counting only corrected answers.

## 8. Unscored integration checks — architecture and engineering reasoning

These optional learning checks reinforce the practical project and the final mastery review. They add no points to the 48-point core assessment. Complete them on paper, or revisit them whenever your core answers suggest a weak architectural mental model.

### 8.1 Draw the kernel and device paths

Without notes, draw the following four execution structures side by side:

1. A native process on a Linux computer.
2. Two VMs on one physical host, each with its own guest kernel and virtual devices.
3. Two ordinary Linux containers on one native Linux engine, sharing the execution-host kernel.
4. Linux containers executing inside a desktop-managed Linux VM, with the guest kernel, virtualization layer and physical hardware labeled.

For one guest disk read, trace application → guest kernel → virtual disk → host-side backing storage. For a container file read, trace application → shared execution-host kernel → applicable filesystem/storage. Identify which layers are shared and which are separate. A conceptual arrow describes the general dependency, not every implementation-specific I/O step.

**Self-check:** a full VM has a guest OS kernel; an ordinary Linux container does not boot a separate guest kernel. A managed desktop VM can be the execution host for both containers. The physical capacity remains finite and shared. Your diagram should never imply that a guest's virtual disk is necessarily a separate physical device.

### 8.2 Integrated environment admission

Consider this fictional scenario:

| Attribute | Value |
|---|---|
| Workload | Trusted CPU-only data utility requiring a Linux user-space environment, same ISA, at least 1 GiB application memory and no different kernel |
| Host capacity | 16 GiB RAM, 60 GiB free disk |
| Protected host reserve | 8 GiB RAM, 25 GiB disk |
| Local VM candidate | 4 GiB guest RAM, 1 GiB planned overhead, 20 GiB maximum backing allocation |
| Local container candidate | 2 GiB application limit, 1 GiB incremental planning overhead, 5 GiB disk; assume an existing compatible native Linux execution host in this synthetic scenario |
| Remote VM candidate | 4 vCPU, 8 GiB system RAM; actual price and regional capacity unknown |
| Actual cloud spending authorization | 0 CU |

Calculate the conservative local memory and disk totals for each candidate separately. Identify the kernel boundary and the candidate that may suit the packaging requirement. Then explain why you cannot admit the remote VM. Finally, introduce a new requirement for a separate guest kernel; reconsider the ordinary container and VM without changing any actual system.

<details>
<summary>Reveal integration check</summary>

- VM: RAM `8 + 4 + 1 = 13 GiB`, leaving 3 GiB margin. Disk `25 + 20 = 45 GiB`, leaving 15 GiB margin.
- Native container: RAM `8 + 2 + 1 = 11 GiB`, leaving 5 GiB margin. Disk `25 + 5 = 30 GiB`, leaving 30 GiB margin. This assumes the stated native backend; a desktop VM may add a separate capacity requirement.
- Both pass the illustrated resource bounds when considered individually. The container may suit same-ISA, trusted user-space packaging without a different kernel; the VM may also be viable after software/OS and other compatibility checks. No execution is authorized by these calculations. Do not assume lower numerical allocation proves lower latency or higher throughput.
- Deny remote provisioning: actual price and regional capacity are unknown, and authorization is zero. A technically plausible SKU does not resolve these gates.
- A separate guest kernel changes the requirement. Reject the ordinary shared-kernel container. The local VM is a possible candidate if its specific guest kernel, ISA, devices and full resource and safety checks meet the requirement.

</details>

### 8.3 Evidence and safe troubleshooting

For each of these statements, distinguish the known symptom from an unproven cause:

| Statement | Question to answer |
|---|---|
| A VM is slow although its guest reports idle CPU. | What host or guest observations could distinguish contention, storage latency or a workload bottleneck? |
| A container reports an unexpected memory failure. | Which configured limits, usage, pressure or event records would help? |
| A Linux shell reports a Linux kernel on a Windows desktop. | Does this establish a physical Linux host? What environment information is needed? |
| An SSH client reports an unexpected host key. | Which trust check failed, and what must happen before access is attempted? |
| A stopped VM has a later billing entry. | Which resource, meter, state, usage period and reporting delay must be examined? |

**Self-check:** do not label a hypothesis as the verified cause. Consider only authorized, sanitized evidence. CPU idleness does not exclude I/O latency; a memory error alone does not prove a cgroup OOM event; a Linux shell does not establish the physical host OS; an SSH mismatch does not by itself identify an attacker; a delayed charge may reflect earlier usage or independently retained resources. The safe next step is to establish the relevant evidence and authorization, not to modify limits, access policies, cloud state or credentials.

## 9. Formative assessment completion and transition

Complete this record in your private learning notes. Retain first attempts, corrected explanations and any retest or fresh-assessment record.

```text
Assessment date:
First attempt: __ / 48
First-attempt percentage:
Mandatory questions Q14, Q19, Q20, Q21, Q23, Q24: __ / 6 fully correct
Required calculations Q02, Q11, Q12, Q22: working recorded? yes / no
Missed concepts and retest IDs:
Changed-case corrections: pass / fail / pending
Fresh full assessment (if required): __ / 48, date:
Mandatory questions on fresh attempt (if required): __ / 6
Project assessment status and evidence location:
Any unresolved upstream requirement or optional live evidence:
Safety or evidence-integrity concern (if any):
Formative assessment outcome: thresholds met / not mastered / pending
Next action:
```

Before progressing, verify that:

- A closed-book full assessment meets the recommended 42/48 threshold with all six mandatory questions fully correct.
- Required calculations include units and interpretation, and each missed item has a successful changed-case retest or equivalent corrected demonstration.
- No actual resource was provisioned, no credential disclosed and no simulated result misrepresented as a live observation during this assessment.
- Project acceptance, applicable upstream requirements and any additional required evidence are not silently waived.
- You can explain the corrected reasoning without the answer guide. If uncertainty remains, record it and revisit the relevant lesson instead of claiming mastery.

Do not infer operational proficiency or module certification from this formative assessment alone. The final mastery review integrates conceptual understanding, independent laboratory evidence, the project acceptance record and the practice results.

**Next scheduled file:** `module-review-and-mastery-check.md`

Proceed when the applicable requirements are met. The final module review is a separate learning and assessment stage.
