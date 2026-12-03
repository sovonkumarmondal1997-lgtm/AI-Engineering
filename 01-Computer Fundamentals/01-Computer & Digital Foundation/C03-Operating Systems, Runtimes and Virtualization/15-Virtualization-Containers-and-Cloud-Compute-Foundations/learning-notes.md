# Module 15 — Learning Notes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `learning-notes.md`  
**Purpose:** Personal technical glossary, learning journal, architecture notebook, calculation workbook and mastery evidence record.

## 1. How to use this notebook

Read `README.md` and complete its readiness diagnostic first. This notebook is a companion to the twelve lessons, not a replacement for them. You do not need to understand all the terminology below before starting lesson 01. Return to the appropriate section as each concept is introduced.

The objective is to develop the habit of explaining **what a computing environment is, how it executes a workload, which resources and trust boundaries it uses, and what evidence supports an engineering decision**.

For each lesson:

1. Recall the relevant prerequisite concepts without looking at your notes.
2. Write your initial explanation in your own words. Mark uncertain statements as hypotheses.
3. Study the lesson and its worked examples.
4. Write a corrected definition, explain the mechanism, and redraw the architecture.
5. Reproduce an applicable calculation or conceptual demonstration independently.
6. Separate what you observed from what you calculated, simulated, or learned from documentation.
7. Attempt the lesson's mastery check without notes. Retain your mistakes and record corrections.
8. Revisit missed concepts using a different example before claiming mastery.

When possible, revisit the explanation the following day without consulting the answer. A completed journal is evidence of learning activity; it is not, by itself, proof of mastery or operational proficiency.

### 1.1 Initial learning baseline

Complete this before studying the first lesson. Do not copy the glossary definitions into your first attempt.

| Question | Initial answer | Corrected answer after study |
|---|---|---|
| What is a virtual machine? | | |
| What is a container? | | |
| What is a cloud compute instance? | | |
| What does an operating system kernel do? | | |
| Can software create additional physical RAM? | | |
| What makes remote access authorized? | | |

**Prerequisite gaps:** record any difficulty with CPU architecture, instruction sets, RAM and storage, process scheduling, kernels, filesystems, network communication, authentication or unit conversions. Revisit the relevant earlier module rather than installing new software to compensate for a conceptual gap.

## 2. Safety and privacy boundaries

This notebook is designed for a private, paper-first learning route. Use a notebook or existing approved plain-text editor and synthetic inputs. The default authorization is **zero new cloud spend**.

- No new downloads, installations, purchases, accounts, VM or container launches, remote SSH connections, firmware changes, administrator/root commands, privilege escalation or cloud provisioning are required.
- Optional local observations are permitted only in an already available, authorized environment, using the procedures and stop conditions specified in the relevant lesson or lab. Do not start a stopped VM, WSL distribution or Docker Desktop solely to obtain an observation.
- A Docker client may target a remote daemon. Do not query an unknown daemon or inspect unrelated containers. Use sanitized supplied artifacts or paper scenarios instead.
- Do not expose ports, change resource or security settings, mount host directories or the Docker socket, attach devices, bypass security controls or execute untrusted images.
- Do not inspect unrelated processes, files, environment variables, accounts, credentials or logs. Stop if permissions, context, compatibility, resource headroom or authorization are uncertain, or if the system is under pressure.
- Record only necessary aggregate system information. Never store private keys, passwords, API keys, tokens, real account identifiers, identifiable usernames, paths, hostnames, IP addresses or unredacted screenshots in this notebook.
- A later live activity would require separate explicit authorization, known ownership and target, verified compatibility, approved data, bounded resources, spend and duration, cleanup and reconciliation. Nothing in this notebook grants that authorization.

A blocked observation is an acceptable journal entry. It is not a reason to bypass a control. Use a synthetic alternative and state which capability remains unverified.

## 3. Evidence classification and interpretation

| Evidence class | Meaning | Example for this module |
|---|---|---|
| Observed | Directly recorded in an approved environment | A permitted aggregate memory-capacity reading from an existing local system |
| Calculated | Derived from stated inputs, units and a method | Planned memory demand of 13 GiB from hypothetical resource values |
| Simulated | Fictional scenario, supplied synthetic fixture or illustrative output | A mock SSH host-key mismatch |
| Documented | Information established from applicable documentation | A description of a specific provider's instance lifecycle |
| Unknown/blocked | Not available or not safely verifiable | Whether a particular uninspected host supports a required virtualization feature |

Evidence classes can be combined. For example, a cost calculation based on fictional rates is **Calculated from Simulated inputs**. It is not an observed expense. A statement about how an implementation should behave is not evidence that your environment behaved that way.

### 3.1 Evidence record template

Copy this block for each significant calculation, supplied fixture or permitted observation.

```text
Evidence ID:
Date / lesson / evidence class:
Source ID or lesson identifier / applicable version (if known):
Environment scope: paper / native host / VM / container / remote scenario / unknown
Authorization and allowed operation (if applicable):
Question being investigated:
Inputs, units and assumptions:
Result or supplied information:
Interpretation:
What this evidence establishes:
What this evidence does not establish:
Unresolved limitations and safe next verification:
```

Use private local evidence identifiers and sanitized metadata; do not paste external research references or sensitive information here. A version that was not established should be marked unknown, not invented.

### 3.2 Reasoning example

**Illustrative case:** a worksheet describes a VM with 4 GiB configured guest RAM.

- Known input (Simulated): configured guest RAM = 4 GiB.
- Inference: the guest is intended to have approximately that configured memory capacity, subject to its configuration and implementation.
- Unknown: actual host memory consumption, current guest usage, overhead and performance.
- Invalid conclusion: the VM currently consumes exactly 4 GiB of physical RAM.
- Safe verification: use the relevant lesson's supplied data or authorized aggregate observations; no new workload needs to be started.

## 4. Technical glossary

These are concise recall aids. Expand them with your own explanations after studying the relevant lesson. Implementation details vary; the glossary describes foundational models rather than universal product behavior.

### 4.1 Hosts, guests and virtualization (lessons 01–04)

| Term | Meaning |
|---|---|
| Physical host | A real computing system whose processors, RAM, storage and devices provide execution resources. |
| Host OS | The operating system used on the host side, where the architecture includes one; it may be a management OS or a system supporting virtualization software. |
| Guest / guest OS | A computing environment and its operating system running within a virtual machine. |
| Virtual machine (VM) | A machine-like execution environment with virtual hardware on which a guest OS can run. |
| Hypervisor / VMM | Virtualization software or layer responsible for coordinating VM execution and resource access. |
| Type 1 / Type 2 | Introductory models for native hypervisors and hosted hypervisors; real architectures can have additional layers. |
| Hardware-assisted virtualization | Processor and platform capabilities used with virtualization software to support controlled guest execution. |
| Virtual hardware | Guest-visible logical representations of processors, memory and devices. |
| Physical core / logical processor | A hardware processing core / an execution context exposed by the processor to system software. A core may expose multiple logical processors. |
| vCPU | A virtual processor execution context; not a guarantee of an exclusively assigned physical core. |
| Guest RAM | Memory capacity presented to the guest. Its configuration is not the same as measured host physical-memory usage. |
| Virtual memory | An OS-managed address-space abstraction for processes; distinct from the RAM assigned to a VM. |
| Virtual disk | A guest-visible storage device backed by host-side storage resources. |
| Thin provisioning | A storage allocation approach in which backing space can grow as needed rather than being fully occupied initially. Maximum capacity and current consumption differ. |
| Virtual NIC | A guest-visible network interface connected through a virtualization networking arrangement. |
| ISA | Instruction set architecture: the machine-level instruction interface understood by compatible processors and software. |
| Emulation | Modeling another execution system in software, potentially translating instructions for a different ISA. |
| Language-level VM | A runtime execution abstraction for a programming language; not necessarily a full virtual computer with its own guest OS. |

### 4.2 Containers and kernels (lessons 05–08)

| Term | Meaning |
|---|---|
| Kernel | The privileged OS core that manages processes, memory and devices and mediates system calls. |
| Userspace | The environment in which ordinary applications and supporting libraries execute outside kernel space. |
| Container | An isolated process environment that ordinarily shares the kernel of its execution host. |
| Container runtime | Software that prepares the container execution environment and manages its process lifecycle. |
| Namespace | Linux kernel mechanism for providing isolated views of selected resources, such as process IDs, mounts or networks. |
| cgroup | Linux control group: a mechanism for organizing processes and accounting for or controlling their resource use. |
| CPU quota / CPU weight | A CPU-time bandwidth limit / a relative scheduling share under contention. Neither alone reserves an exclusive core. |
| Memory limit | A configured boundary on accounted memory usage; enforcement can lead to reclamation or out-of-memory handling. |
| Image | A packaged artifact containing filesystem layers and configuration from which a container can be created. |
| Registry / repository | A service hosting images / a named collection of related images within that service. |
| Tag | A human-readable image reference that can be reassigned; it does not guarantee identical content over time. |
| Digest | A content-derived identifier; it establishes content identity when verified, not trustworthiness by itself. |
| Manifest / image index | Metadata describing an image's components / a collection of references to manifests, potentially for different platforms. |
| Writable layer | Container-specific mutable filesystem state in a common layered storage arrangement. |
| Volume | Storage managed separately from the container's writable layer; its actual persistence depends on its lifecycle and configuration. |
| Bind mount | A mapping of an existing host path into a container; understand the concept only, without creating one in this module. |
| Provenance | Information about the origin and creation history of an artifact, distinct from its content identity. |
| WSL 1 | Windows Subsystem for Linux architecture using a translation mechanism instead of a booted Linux guest kernel. |
| WSL 2 | WSL architecture using a managed lightweight VM with a Linux kernel. |

### 4.3 Cloud compute, remote access and cost (lessons 09–12)

| Term | Meaning |
|---|---|
| Cloud compute instance | A provider-provisioned compute resource with a particular configuration and lifecycle; it can be virtualized or physical. |
| Instance family / type | A group or configuration of compute offerings with particular resource characteristics; names and capabilities vary by provider. |
| Region / zone | Provider-defined geographic and infrastructure placement abstractions; exact failure and availability characteristics depend on the provider. |
| Bare metal | An execution arrangement in which the workload OS runs on physical hardware without the ordinary guest-VM CPU virtualization layer for that workload. Provider-managed components may still exist. |
| Dedicated tenancy | A placement or resource-sharing arrangement; a dedicated physical host can still run VMs. |
| Accelerator / VRAM | A specialized computing device / graphics-device memory. Device memory and system RAM are separate capacity considerations. |
| Control plane | The management interface and mechanisms that coordinate resource provisioning and configuration. |
| SSH | Secure Shell: a protocol used for secure remote communication, including remote login and command execution. |
| SSH host key / fingerprint | Server identity key / a compact representation of a key used for comparison against a trusted expected identity. |
| Public-key authentication | A method in which the client proves possession of a private key and the server checks authorization for the corresponding public key. |
| Private key | Secret authentication material. It must remain protected; it is not sent to the remote server to prove possession. |
| Authorization | Permission to perform an operation; successful authentication does not imply unlimited permission. |
| Quota | A provider- or system-defined constraint on resource quantities, usage or request rates; not a guarantee of available capacity or maximum spend. |
| Budget / alert | A financial planning threshold / a notification when configured conditions are met. An alert alone does not stop spending. |
| Spending control | A mechanism intended to restrict expenditure or resource activity within its supported scope; enforcement can be partial or delayed. |
| Cost meter | A defined billable quantity, such as compute time, storage or data transfer. |
| Teardown | The authorized process of releasing temporary resources and verifying their intended final state. |
| Billing reconciliation | Comparing expected and recorded charges and checking for delayed or residual billable usage. |

### 4.4 My glossary additions

| Term | Lesson | My definition | Example or non-example | Correction needed? |
|---|---|---|---|---|
| | | | | |
| | | | | |

## 5. Reusable lesson journal

Copy the following entry for each of the twelve theoretical lessons. Keep your original answer and corrections together.

```text
Date / lesson / source ID and version:
Prerequisites recalled / gaps:
Concept in my own words (before study):
Corrected explanation (after study):
Why the concept matters:
How it works internally:
Architecture sketch and shared/separate boundaries:
Example calculation (inputs, units, result), or not applicable:
Practical application and alternative:
Trade-off, compatibility condition or limitation:
What I assumed / what I observed / what remains unknown:
Evidence class and private evidence ID:
Mistake and corrected explanation:
How I will verify the correction:
Closed-book mastery check result:
Changed-input retest / revisit date:
Status: Not started / In progress / Needs revisit / Conceptually demonstrated
```

### 5.1 Lesson index and learning prompts

Use the exact filenames below to label your journal entries. The prompts are recall aids, not substitutes for the lessons or their acceptance checks.

| Lesson file | What to explain or sketch from memory |
|---|---|
| `01-physical-hosts-guests-and-virtual-hardware.md` | Host, guest and virtual hardware; shared physical resources; guest disk read path |
| `02-hypervisors-type-1-type-2-and-hardware-assistance.md` | Classic hypervisor models; management layer; hardware-assisted guest execution; compatibility |
| `03-virtual-cpus-memory-disks-and-network-adapters.md` | Four resource paths; configured versus used capacity; host reserve and overhead |
| `04-virtual-machines-versus-emulation.md` | Native/compatible ISA acceleration versus foreign-ISA emulation; language-runtime distinction |
| `05-containers-versus-virtual-machines.md` | Native process, VM and shared-kernel container; kernel requirements and trust boundaries |
| `06-namespaces-cgroups-and-container-resource-isolation-intuition.md` | Isolated views versus resource controls; CPU quota and memory-limit interpretation |
| `07-container-images-versus-running-containers.md` | Image, digest, runtime state, writable layer and persistent storage; provenance |
| `08-host-kernel-guest-kernel-and-wsl-architecture-awareness.md` | WSL 1 versus WSL 2; kernel ownership and desktop container backend |
| `09-cloud-compute-instances-and-instance-types.md` | Workload requirements, instance family, control plane, capacity and compatibility |
| `10-bare-metal-versus-virtualized-compute.md` | Physical versus virtualized execution; tenancy; fair performance comparison |
| `11-remote-computers-ssh-and-key-based-access-concepts.md` | Encrypted transport, server identity, user authentication, authorization and mismatch response |
| `12-resource-quotas-billing-and-safe-cloud-usage.md` | Quotas, budget alerts, spending controls, residual costs and reconciliation |

## 6. Architecture sketch notebook

Reproduce the following **conceptual** reference sketches on paper after the relevant lessons, then explain each boundary without notes. These are deliberately simplified; they do not represent every product's implementation or prove a security guarantee.

### 6.1 Native process and full VM

```text
Native process                     Full VM
Application                        Guest application
    |                                    |
Host OS kernel                     Guest OS kernel
    |                                    |
Physical hardware                  Virtual hardware
                                         |
                                   Virtualization + host-side I/O
                                         |
                                   Physical hardware
```

Draw a second VM beside the first. Label its separate guest kernel, the shared physical resources and any host management components appropriate to the particular architecture. Explain why two guest operating systems do not create extra physical memory.

### 6.2 Typical Linux containers

```text
Container A                    Container B
App + userspace                App + userspace
Isolated resource views        Isolated resource views
           \                    /
            Shared Linux kernel
                      |
              Physical hardware
```

Add the runtime that establishes the container environment. Mark namespaces as resource-view isolation and cgroups as accounting/control. Note that additional policies are needed for security. In a desktop-managed Linux VM backend, the shared kernel sits inside that VM, not directly in the Windows or macOS kernel.

### 6.3 WSL architecture

```text
WSL 1                           WSL 2
Linux userspace                 Linux userspace
      |                               |
Translation mechanism           Actual Linux kernel
      |                               |
Windows kernel                  Managed lightweight VM
      |                               |
Physical hardware               Windows host + virtualization
                                      |
                                Physical hardware
```

Label the system-call destination. Do not infer the physical host OS or available memory from a Linux shell alone.

### 6.4 Remote computing

```text
Local client <-- authorized encrypted SSH path --> Remote SSH server
                                                        |
                                                  Remote OS/kernel
                                                        |
                                                 Workload resources

Separate control path: authorized provider management requests
Separate cost path: usage meters -> estimated charges -> reconciliation
```

Identify the server identity check, client authentication and post-login permission boundary. Remote execution may use a VM or a physical server, and either can host containers where supported.

### 6.5 Blank architecture exercise

```text
Scenario:
Workload:
Where does execution occur?
Which kernel services its system calls?
Who manages virtual hardware, if any?
Which resources are physically shared?
How do CPU, memory, disk and network operations reach hardware?
What does the isolation boundary control, and what does it not prove?
Where does persistent data live?
Which components require separate authorization?
My diagram:
My remaining questions:
```

## 7. Calculation workbook

All numbers below are synthetic teaching inputs. Use a calculator or paper. They are not measurements or cloud quotes. Record each input's unit and evidence class, preserve the arithmetic, and explain the decision independently of the number.

### 7.1 Binary units and resource headroom

```text
1 MiB = 1,048,576 bytes
1 GiB = 1,024 MiB = 1,073,741,824 bytes
1 GB  = 1,000,000,000 bytes

MiB = bytes / 1,048,576
GiB = MiB / 1,024
```

Example: 268,435,456 bytes / 1,048,576 bytes per MiB = 256 MiB = 0.25 GiB.

For a conservative resource plan, use a consistent baseline and unit system. Account for all simultaneous workloads, including shared backend overhead only once where appropriate. Do not confuse total usable RAM with currently available RAM or count already accounted memory twice.

```text
Planned RAM = protected host RAM reserve + sum of planned workload RAM
              + additional overhead not already included
RAM margin = usable host RAM baseline - planned RAM

Planned disk = protected free-disk reserve + sum of maximum additional
               backing allocations + other additional disk allowances
Disk margin = baseline free disk - planned disk
```

**Worked example:** hypothetical host has 20 GiB usable RAM and 70 GiB free disk. Protect 9 GiB RAM and 20 GiB free disk. One candidate VM has 6 GiB guest RAM, 1.5 GiB additional RAM overhead and a maximum additional disk allocation of 35 GiB. Assume other additional disk overhead is already accounted for in that allocation.

- Planned RAM = 9 + 6 + 1.5 = 16.5 GiB; margin = 20 - 16.5 = 3.5 GiB.
- Planned disk = 20 + 35 = 55 GiB; margin = 70 - 55 = 15 GiB.
- Arithmetic result: both margins are nonnegative.
- Decision: resource-fit candidate only. ISA, platform support, current pressure, permissions, CPU and I/O contention remain unverified. Do not launch it.

If the maximum additional disk allocation were 55 GiB instead, the planned disk would be 75 GiB and the margin would be -5 GiB. Reject the plan on disk grounds even if its current thin-provisioned backing file is small.

### 7.2 cgroup v2 CPU and memory example

Treat the following as a fictional configuration record, not a live system reading. Do not write to cgroup files.

```text
cpu.max:  30000 100000
memory.max: 536870912
```

For the ordinary quota/period interpretation, with no additional burst allowance assumed:

```text
CPU-equivalent bandwidth = quota (microseconds) / period (microseconds)
                         = 30,000 / 100,000
                         = 0.3

Memory limit = 536,870,912 / 1,048,576
             = 512 MiB
             = 0.5 GiB
```

The CPU figure describes a CPU-time bandwidth limit, not exclusive ownership of 30% of a particular core or a promise of delivered throughput. Hierarchical limits, contention and scheduling can reduce effective access. A configured memory boundary is not the current usage; memory pressure and enforcement can cause allocation failure or out-of-memory handling. If a quota is represented as `max`, do not treat it as a numerical quota; it indicates no quota at that particular setting, not unlimited physical resources.

### 7.3 Synthetic cloud cost example

CU means fictional currency units. Keep decimal GB here because the fictional meter is defined in GB, not GiB.

| Meter | Quantity and rate | Calculated amount |
|---|---|---:|
| Compute | 3 hours × 4 CU/hour | 12 CU |
| Storage | 20 GB × 1 day × 0.15 CU/GB-day | 3 CU |
| Egress | 2 GB × 0.75 CU/GB | 1.5 CU |
| Ancillary | Assumed amount | 1 CU |
| Subtotal | 12 + 3 + 1.5 + 1 | 17.5 CU |
| Contingency | 17.5 × 20% | 3.5 CU |
| Planning estimate | 17.5 + 3.5 | 21 CU |

A hypothetical approval of 20 CU would fail the numerical check. A hypothetical approval of 25 CU would pass that numerical check only. The actual module authorization remains zero new spend, so neither case authorizes a cloud launch.

A contingency is not a guaranteed maximum liability. Actual pricing depends on applicable service terms, billing units, region, account and usage. Quota, capacity availability, authorization, budget alerts and enforceable controls are separate checks. A stopped VM may leave persistent resources or other meters billable. Verify all resource states and later billing before making any real cost claim.

### 7.4 My resource and cost worksheet

| Field | Value, unit and evidence class |
|---|---|
| Workload requirements and OS/ISA | |
| Host usable capacity / free-disk baseline | |
| Host RAM and free-disk reserves | |
| Planned VM or container allocations | |
| Additional overhead / possible backing growth | |
| RAM and disk margins | |
| CPU quota/weight, observed use or unknown | |
| GPU/VRAM requirement and availability | |
| Compute, storage, network and other cost meters | |
| Rates, billing units, duration and contingency | |
| Planning estimate / authorized ceiling | |
| Unresolved eligibility, capacity, isolation or cost checks | |
| Decision and safe next verification | |

## 8. Architecture decisions and trade-offs

When choosing an environment, begin with workload requirements, not with a preferred tool. A local or remote location is independent of the VM or container execution model.

| Decision dimension | Native process | Local VM | Typical local Linux container | Remote VM / bare metal |
|---|---|---|---|---|
| Kernel | Existing OS kernel | Guest kernel | Linux execution host kernel | Remote guest / native workload kernel |
| Main purpose | Simple execution | Separate guest OS and machine abstraction | Repeatable userspace and isolated process views | Access to remote capacity or capabilities |
| Resource consideration | Host demand | Guest resources plus host-side overhead | Process limits plus runtime/backend overhead | Provider resources, independent lifecycle and cost |
| Compatibility check | OS, ISA, libraries | Host support, guest ISA/OS and virtual devices | Image platform, kernel, libraries and runtime | OS/ISA, instance capabilities, location and availability |
| Critical limitation | Shared host environment | Finite host capacity; isolation not absolute | Shared kernel; resource limit is not complete security isolation | Authorization, trust, billing, network and cleanup |

These are typical trade-offs, not universal rankings of performance, cost or security.

### 8.1 Decision record template

```text
Decision ID / date:
Workload and purpose:
Mandatory requirements (OS, ISA, kernel, resources, network, data):
Candidates considered:
Evidence and assumptions for each:
Compatibility and resource-fit result:
Isolation / authority / trust boundaries:
Cost and lifecycle checks:
Rejected alternatives and reasons:
Decision: candidate only / denied / unknown pending verification
What could invalidate the decision?
Safe next check:
```

### 8.2 Worked reasoning prompt

A trusted Linux utility needs ordinary Linux userspace libraries, but no special kernel. A same-ISA Linux container could be a candidate if the runtime is available, authorized and sufficiently resourced. A test requiring a separate guest kernel has a different requirement: an ordinary shared-kernel container does not satisfy it, although an appropriate VM might. If the VM is incompatible or exceeds the host's resource budget, record no admissible option rather than bypassing the requirement.

### 8.3 Mock teardown ledger

Complete only on paper for fictional resources. Do not stop or delete real resources for this notebook.

| Resource (synthetic ID) | Owner / scope | Intended final state | Possible residual meter | How state and charge would be verified |
|---|---|---|---|---|
| Compute | | | | |
| Persistent disk | | | | |
| Snapshot | | | | |
| Allocated address | | | | |
| Other billable dependency | | | | |

If no live resources were created, state that fact. Do not infer that any unrelated cloud account has no charges. If billing evidence is unavailable, record reconciliation as unknown/not applicable to the paper exercise, not completed live reconciliation.

## 9. Misconception correction and troubleshooting journal

Distinguish a symptom from a possible cause and from a verified cause. A slow VM, for example, could reflect host contention, guest memory pressure, storage latency or another problem. Configuration alone is insufficient to determine which explanation is correct.

| Incorrect or incomplete claim | Corrected reasoning |
|---|---|
| Each VM creates more physical RAM. | VMs share finite physical resources; allocations and overhead require budgeting. |
| A hypervisor with a graphical interface must be Type 2. | A management interface does not determine the architecture of the virtualization layer. |
| A vCPU is a dedicated physical core. | It is a guest execution context; physical scheduling and assignment depend on the implementation. |
| A small thin disk cannot fill its host. | Its backing allocation can grow; plan for the maximum additional demand. |
| Virtualization and emulation are identical. | Hardware-assisted guest execution and software modeling/translation are distinct mechanisms that may coexist. |
| All containers have their own kernel. | Ordinary Linux containers share the kernel of their Linux execution host. |
| Namespace isolation guarantees resource limits. | Visibility and consumption control are separate mechanisms. |
| A memory limit is the actual memory usage. | A configured limit is not an observed measurement. |
| A pinned image digest proves the image is safe. | Content identity and provenance/trust are separate checks. |
| WSL 1 and WSL 2 use the same architecture. | WSL 2 runs a Linux kernel in a managed VM; WSL 1 uses translation. |
| Bare metal is always faster and more secure. | Performance and security depend on workload, implementation, configuration and threat model. |
| SSH encryption means I can ignore a host-key mismatch. | Verify the expected server identity independently; stop on mismatch and do not bypass the check. |
| The private SSH key must be uploaded. | The client proves possession without transmitting the private key to the server. |
| A quota or budget alert guarantees no excess charges. | Limits, notifications, scoped enforcement and financial authorization are different. |
| Stopping an instance deletes all its billable resources. | Lifecycle and residual charges must be checked separately. |

### 9.1 Correction record

```text
Date / lesson:
My original claim or symptom:
Evidence class and ID:
Why my original explanation is insufficient:
Alternative hypotheses (if relevant):
Corrected explanation:
What would distinguish the hypotheses safely?
Safe action or stop decision:
Changed-input retest:
Retest result and remaining limitation:
```

**Example (Simulated):** a fictional expected host fingerprint differs from the offered fingerprint. This is an identity mismatch, not proof of a particular attack or configuration cause. Stop; ask the authorized owner to verify the identity through a trusted independent channel. Do not connect, discard the existing trust record or disable host verification merely to continue the exercise.

## 10. Laboratory and project reflection

Use the journal to retain your reasoning while completing the original lab and project files. Their own instructions and acceptance criteria govern their deliverables. This section does not add new mandatory files or replace the independent assessment.

| Original path | Notes to retain |
|---|---|
| `Labs/README.md` | Allowed environment, scope, assumptions and stop conditions |
| `Labs/01-compare-local-vm-container-and-remote-compute-options-guided-lab.md` | Architecture diagrams, capacity checks, isolation interpretation, cost denial and mock cleanup |
| `Labs/02-independent-practice-and-evidence.md` | Changed-input calculations, first attempt, mistakes, corrections and independent conclusions |
| `Projects/README.md` | Project scope, prerequisites and proposed report contents |
| `Projects/project-acceptance-criteria.md` | Rubric outcomes, mandatory gate failures and corrective actions |
| `Projects/01-compare-local-vm-container-and-remote-compute-options.md` | Workload decisions, rejected alternatives, evidence and residual risks |

### 10.1 Reflection template

```text
Activity / date:
What question was I trying to answer?
What evidence was available, and how was it classified?
What candidate did I reject and why?
What did I learn from an error or changed input?
What has not been demonstrated?
Did any safety or authorization condition block an activity?
Cleanup: no live resources created / applicable authorized cleanup evidence
Follow-up concept or independent retest:
```

## 11. Learning progress and mastery record

Use the following tracker throughout the module. The suggested status labels are personal study aids; they do not supersede the actual assessment gates.

| File or phase | Study status | Evidence ID / date | Revisit or retest needed |
|---|---|---|---|
| `README.md` | Not started | | |
| `learning-notes.md` | Not started | | |
| Lesson 01 | Not started | | |
| Lesson 02 | Not started | | |
| Lesson 03 | Not started | | |
| Lesson 04 | Not started | | |
| Lesson 05 | Not started | | |
| Lesson 06 | Not started | | |
| Lesson 07 | Not started | | |
| Lesson 08 | Not started | | |
| Lesson 09 | Not started | | |
| Lesson 10 | Not started | | |
| Lesson 11 | Not started | | |
| Lesson 12 | Not started | | |
| `Labs/README.md` | Not started | | |
| Guided laboratory | Not started | | |
| Independent laboratory | Not started | | |
| `Projects/README.md` | Not started | | |
| Project acceptance contract | Not started | | |
| Integrated practical project | Not started | | |
| `practice-questions.md` | Not started | | |
| `module-review-and-mastery-check.md` | Not started | | |

### 11.1 End-of-module recall checklist

Attempt these independently after studying the relevant lessons. A checked box requires an explanation or recorded evidence, not simply recognition of the terminology.

- [ ] I can draw the native, VM, container, WSL and remote execution architectures, labeling their kernel and hardware boundaries.
- [ ] I can explain the host, guest, hypervisor, hardware-assisted execution and emulation distinctions without treating product-specific characteristics as universal.
- [ ] I can trace CPU, memory, storage and network operations and calculate conservative resource headroom.
- [ ] I can distinguish namespaces from cgroups, interpret illustrative CPU and memory limits, and explain image identity, runtime state and storage persistence.
- [ ] I can compare workload requirements with instance capabilities, distinguish bare metal from dedicated VM tenancy, and identify the controls required for a fair performance comparison.
- [ ] I can explain SSH host identity and client authentication, keep credentials protected and refuse an unexpected host key.
- [ ] I can calculate itemized fictional cloud costs and reject an unauthorized or insufficiently bounded plan.
- [ ] I can distinguish observed, calculated, simulated, documented and unknown/blocked evidence.
- [ ] I can explain at least one corrected misconception, reproduce the reasoning with different inputs and state remaining limitations.

### 11.2 Final learning reflection

```text
Date:
Theory checkpoints completed:
Guided and independent lab outcomes:
Project rubric score and mandatory gate results:
Practice score and critical-question results:
Final mastery check result:
Corrected errors and changed-case retests:
Optional operational evidence not available:
Prerequisite gaps or deferred skills:
Next authorized revisit:
```

The roadmap proposes a project target of at least 85/100, at least 70% in each of its first five assessment categories, and no mandatory gate failures. The proposed practice target is 42/48 with all mandatory questions correct. Treat those as provisional targets until the corresponding approved assessment documents are available; the applicable curriculum requirements take precedence.

Never invent a completion result, remove evidence of a failed check, or treat optional observations that were not performed as live demonstrations. A fully labeled simulation can demonstrate conceptual reasoning but does not establish operational proficiency, actual performance, security or real billing results.

## 12. Begin the theoretical lessons

Complete your initial baseline and establish the private journal format. Keep the remaining sections available for later use rather than attempting to fill them in advance.

The next scheduled file is:

`01-physical-hosts-guests-and-virtual-hardware.md`

During that lesson, focus on explaining how a physical host provides resources to guest computing environments and why virtual hardware does not create new physical capacity.
