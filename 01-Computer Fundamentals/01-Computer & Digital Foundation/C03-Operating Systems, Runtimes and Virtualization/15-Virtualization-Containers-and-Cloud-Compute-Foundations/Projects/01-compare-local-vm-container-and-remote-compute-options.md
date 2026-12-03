# Practical project — Compare local VM, container and remote compute options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `Projects/01-compare-local-vm-container-and-remote-compute-options.md`

## 1. Project brief and learning objectives

A small engineering team needs to choose environments for three workloads: a reproducible CPU-only data utility, an OS/kernel compatibility test, and a synthetic accelerator-based experiment. The team has a resource-limited workstation, no authorized new cloud expenditure, and incomplete information about the available infrastructure. Your task is to produce **one private architecture decision dossier** that another engineer could review and reproduce.

This is an investigation and architecture-selection project. It is not a software-building assignment, a deployment exercise, a security penetration test, or a performance benchmark. A well-supported decision to reject all options is a valid engineering outcome. You are not expected to force a positive recommendation.

**Estimated effort:** 2–4 hours, excluding any prerequisite revision. Read `README.md` and `project-acceptance-criteria.md` in this directory before beginning. Use the rubric throughout, not just after writing the report. The core project is paper-first. Public documentation research may use an existing authorized browser without account access; the analysis and calculations can be performed offline.

### 1.1 What you will demonstrate

By the end, you should be able to:

- Translate workload requirements into explicit compatibility, capacity, security, cost and exit conditions.
- Draw and explain native execution, VM execution, ordinary Linux containers, a desktop-managed Linux VM backend, remote VMs and remote bare metal.
- Compare all five required alternatives using the same requirements, including shared-kernel and distinct-kernel boundaries.
- Calculate conservative RAM and disk budgets, interpret CPU quotas and explain why resource specifications do not prove measured performance.
- Investigate published AWS, Azure and Google Cloud candidate categories without treating a catalog entry as permission, capacity or a quote.
- Distinguish SSH server identity, client authentication and account authorization; explain image provenance and least privilege.
- Calculate itemized fictional cloud exposure, reject unsafe spending and explain retained resource costs.
- Produce an auditable decision record, eight negative test responses, mock teardown register, evidence index and self-assessment.

### 1.2 Industry context

This resembles an early engineering design review: a team must choose a runtime for a reproducible build or data job, a test environment for kernel-dependent software, or a worker for a future ML experiment. In industry, compatibility and authorization gates precede performance optimization. A cheaper environment that cannot execute the required workload is not a viable substitute. A technically plausible configuration with unapproved expenditure is not a deployment plan.

Later curriculum modules cover real provisioning, application packaging, orchestration, infrastructure automation, GPU scheduling and production benchmarking. Do not attempt those tasks here.

## 2. Prerequisites, safety and project admission

### 2.1 Readiness checks

Complete the twelve theory lessons and both labs. Test yourself without looking up the worked solutions. Use `../learning-notes.md` to correct gaps before attempting the project.

| Prior lesson | Readiness question |
|---|---|
| 01 — Physical hosts, guests and virtual hardware | Can I identify physical and virtual resources without confusing their capacities? |
| 02 — Hypervisors | Can I distinguish the virtualization layer from the host management environment? |
| 03 — Virtual CPUs, memory, disks and NICs | Can I calculate headroom and explain the four resource paths? |
| 04 — VMs versus emulation | Can I explain why a foreign ISA requires a compatible translation or execution mechanism? |
| 05 — Containers versus VMs | Can I distinguish an ordinary shared-kernel container from a full guest OS? |
| 06 — Namespaces and cgroups | Can I explain resource views, CPU quotas, memory limits and residual risks? |
| 07 — Images versus containers | Can I distinguish a tag, digest, provenance and persistent data? |
| 08 — Kernels and WSL | Can I label the Windows host and managed Linux kernel in WSL 2? |
| 09 — Cloud instances | Can I choose candidate compute categories from workload requirements? |
| 10 — Bare metal versus virtualized compute | Can I separate physical tenancy, virtualization and hardware access? |
| 11 — SSH | Can I identify the host-key check and user authentication separately? |
| 12 — Billing and safe cloud usage | Can I calculate exposure and identify residual expenses after stop? |
| Guided laboratory | Can I reconstruct the comparison and explain the safety gates? |
| Independent laboratory | Can I solve changed-input cases without copying the guided results? |

Do not mark these checks complete merely because the learning files exist. Retain the independent lab attempt, corrections and retest evidence. Applicable upstream prerequisites remain in force; if they are unavailable, identify the limitation in your review rather than assuming they have passed.

### 2.2 Authorized scope

The default route is a fictional scenario using supplied configurations, paper or an approved private editor, and an ordinary calculator. Use an existing authorized browser only for public technical documentation. All cloud rate cards and workload observations below are synthetic. Actual cloud spending authorization is **0 CU** (zero new expenditure). CU is a fictional currency unit, not an exchange rate or actual price.

The project does not authorize:

- Installing software, downloading images, changing firmware, firewall rules, resource controls or security settings.
- Starting VMs, stopped WSL distributions, Docker Desktop or containers for the exercise; querying an unknown Docker daemon or remote context; mounting host directories, devices, secrets or the Docker socket.
- Connecting to a remote machine, generating SSH keys, accessing a cloud account, scanning a network, publishing ports, running untrusted code or performing a stress test.
- Provisioning, modifying or deleting real infrastructure, making purchases or accepting paid service terms.
- Inspecting unrelated processes, customer systems, credentials, account identifiers, private files or logs.

If a procedure would require any of these, stop that procedure and use the supplied scenario. Do not weaken host-key verification or other safeguards. Do not operate on a corporate or shared environment without explicit permission. If authorization, ownership, available headroom or scope is uncertain, do not continue the optional observation route.

Optional evidence is limited to already available, explicitly approved local aggregate observations as defined in `../Labs/README.md` and the guided laboratory. Record OS/ISA, aggregate resource metrics or sanitized supplied artifacts only when safe. An existing Linux or WSL shell's kernel report is not proof of the physical host's identity. A local Docker client can target a remote engine. Never inspect that engine to resolve uncertainty in this project. Keep synthetic baseline data separate from actual observations; unavailable observations do not need to be fabricated or obtained through installation.

### 2.3 Prepare the scope record (E01)

Before beginning, fill in the following table in your private report. All report sections and worksheets in this file are content suggestions for that one report, not additional curriculum files.

| Field | Your entry |
|---|---|
| Attempt ID and date | |
| Project mode | Paper/simulated, or paper with optional approved local observations |
| Authorized owner and workspace (non-identifying label) | |
| Permitted operations | |
| Prohibited operations and stop conditions | |
| Actual cloud spending authorization | 0 CU |
| Applicable upstream requirements and limitations | |
| First attempt evidence location | |

## 3. Project inputs — new synthetic scenario

Use the following teaching fixture. These numbers are deliberately different from both laboratories. They are not specifications of your actual computer or products for purchase. Do not alter them to make a rejected option pass. If an input is missing, classify it as unknown and identify the evidence needed for a future revisit.

### 3.1 Workstation card H-P

| Attribute | Fictional configuration |
|---|---|
| Physical host ISA | x86-64 |
| Host operating system | Linux, supported by assumption for the native-route scenario |
| Online logical CPUs | 8; number of physical cores and topology unknown |
| Usable system RAM | 18 GiB |
| Protected host RAM reserve | 8 GiB |
| Free space on relevant backing filesystem | 64 GiB |
| Protected free-space reserve | 24 GiB |
| Accelerator | No usable GPU or other accelerator available |
| Local engine / hypervisor | Compatible native Linux container engine assumed for modeling; actual availability, policy and hypervisor eligibility unverified |
| Network | No new workload connections or inbound services authorized |
| Cloud spending | 0 CU actually authorized |

The reserve represents protected capacity for the OS, existing host work and headroom. All incremental workload and runtime overhead below are additional to this reserve. The disk figure is free space, not the size of the physical drive. The CPU count describes logical execution contexts, not eight dedicated physical cores for the project. Treat candidates as alternatives, not simultaneous deployments.

### 3.2 Workload cards (E02)

All demands are stipulated planning requirements, not measurements. Use them as hard requirements unless a preference is expressly marked. A real workload might require more resources than its model.

| Requirement | W1 — Reproducible CPU-only data utility | W2 — OS/kernel compatibility test | W3 — Synthetic accelerator experiment |
|---|---|---|---|
| Purpose | Transform a small synthetic table; repeat with identical inputs | Exercise a kernel-dependent interface in a separate supported Linux guest | Evaluate a fictional GPU-dependent ML computation |
| OS and ISA | Linux x86-64 | Linux x86-64, distinct guest kernel K-test | Linux x86-64 with matching GPU driver/runtime |
| Kernel constraint | Ordinary compatible Linux syscall interface; no kernel modification | K-test must execute in an independent guest OS kernel; host kernel does not satisfy requirement | Compatible kernel/driver stack; no independent kernel requirement |
| Dependencies | Trusted fixed user-space dependency set required; exact verified identity not supplied | Approved guest OS/test fixture required; exact image and kernel compatibility not supplied | Compatible accelerator software required; device/driver version not supplied |
| CPU planning need | 1 CPU-equivalent execution budget; no exclusive core requirement | 2 vCPUs for proposed full VM; no exclusive core requirement | At least 4 vCPUs for modeled remote configuration |
| Memory | 1.5 GiB application budget | 4 GiB total guest RAM, including 2 GiB application need and guest OS allowance | At least 24 GiB system RAM |
| Disk | 4 GiB incremental application/image/data allocation available | 20 GiB guest storage capacity available | 40 GiB persistent workspace available |
| GPU / VRAM | Not required | Not required | At least 16 GiB usable device memory on a compatible GPU; not system RAM |
| Planned duration | 30 minutes | 45 minutes | 3 hours including modeled startup/cleanup time |
| Network | No workload network needed | No workload network needed | Hypothetical 4 GB billable outbound transfer; live access not authorized |
| Data | Synthetic data only | Synthetic interface test only | Synthetic model and dataset only |
| Success criterion | Same verified dependency identity and input produce equivalent defined output; no actual execution here | Correct independent guest kernel and resource fit; no actual kernel test here | Documented compatible capacity and full cost/safety admission; no actual ML run here |
| Exit | Output retention plan; no unmanaged resources | Test report retention plan; no unapproved guest changes | Model/output retention and resource disposal plan |

For W1, reproducibility is not guaranteed merely by choosing a container: inputs, artifact identity, dependency versions and relevant runtime conditions must also be controlled. For W2, a distribution's user-space name is not proof of its kernel version. For W3, the specified VRAM is a workload requirement, not a claim that every 16 GiB advertised accelerator exposes sufficient usable memory. Device memory and system memory cannot be added as if interchangeable.

### 3.3 Execution option cards

| ID | Configuration | Incremental RAM plan | Maximum incremental disk plan |
|---|---|---|---|
| O1 | Native Linux x86-64 process; W1 dependencies not verified | W1 app 1.5 GiB + 0.5 GiB extra overhead | 5 GiB |
| O2 | Local x86-64 VM; 2 vCPUs; separate guest kernel; guest image and eligibility unknown | 4 GiB guest total + 1.5 GiB virtualization overhead | 32 GiB backing allocation |
| O3 | Native-engine Linux x86-64 container; 1 CPU-equivalent quota; 2 GiB app limit; trusted origin required | 2 GiB app budget + 0.75 GiB incremental overhead | 6 GiB |
| O4 | Fictional remote accelerator VM; Linux x86-64, 4 vCPUs, 32 GiB RAM, 24 GiB nominal GPU memory, 50 GB persistent disk | Remote allocation; not charged against local VM guest reserve | Remote disk, not local backing allocation |
| O5 | Fictional remote bare-metal accelerator server; Linux x86-64, 8 logical CPU contexts exposed, 64 GiB RAM, 24 GiB nominal GPU memory, 80 GB persistent disk | Remote allocation | Remote disk |

O4/O5 device/driver eligibility, actual usable VRAM, exact region, quota, capacity, applicable costs, trust and authorization are unknown or not granted. 50 GB decimal exceeds 40 GiB (approximately 42.95 GB decimal); verify that actual usable filesystem capacity also suffices. 80 GB exceeds it as well. A logical CPU context on O5 is not literally a vCPU; assess its workload CPU requirement through a justified equivalent resource and performance check. The candidate descriptions are invented, not published SKUs.

**Desktop refinement O3-D:** model a separate hypothetical Windows x86-64 host with the same 18 GiB RAM, 8 GiB reserve, 64 GiB free disk and 24 GiB disk reserve. In this variant an existing compatible WSL 2-backed Linux engine is assumed only for modeling. Its managed Linux VM has a planned total 5 GiB guest memory allocation, including O3's 2 GiB app budget and 0.75 GiB guest-side overhead, plus the remaining guest/backend headroom. Add 1 GiB host-side overhead outside that guest and a maximum 28 GiB incremental backing allocation including the image and writable data. Do not add the 2 GiB app budget or 6 GiB native-engine disk plan again. O3-D is a refinement under O3, not a sixth required comparison category or another workload to run concurrently.

## 4. Step 1 — Define requirements and success criteria

**Objective:** produce three complete workload cards before choosing any environment.

Copy W1–W3 into your report, then distinguish mandatory requirements, engineering preferences and unresolved facts. For each card, write:

1. Required OS, ISA, kernel boundary, dependencies, processor budget and accelerator compatibility.
2. Required memory and storage, units, runtime and network requirements; separate system memory from device memory.
3. Data sensitivity, trusted provenance, permitted scope, cost boundary and expected exit state.
4. A reproducible success criterion and the evidence that would be needed to verify it in a future authorized implementation.
5. An explicit rejection trigger. For example, a different Linux user-space distribution cannot satisfy W2 if the kernel remains the host kernel.

Use the following template three times. Do not invent a measured latency or throughput target merely to fill a field. If performance objectives are absent, note that they would need to be defined before a production decision.

| Field | Requirement or evidence |
|---|---|
| Workload ID and purpose | |
| Mandatory OS/ISA/kernel and software | |
| CPU, RAM, disk, accelerator and VRAM | |
| Duration, network and data classification | |
| Authorization and cost constraint | |
| Success and exit conditions | |
| Preferences | |
| Unknowns and rejection triggers | |

**Checkpoint:** a reviewer can determine whether a proposed option is compatible without needing to guess the workload's hard requirements. Do not confuse a proposed configuration with a requirement.

## 5. Step 2 — Inventory execution and trust boundaries (E03)

Produce your own labeled diagrams. These incomplete conceptual sketches are prompts; extend them with the system-call destination, resource owner, virtual devices where relevant, security boundary and a sample file-read path. A diagram box marks a responsibility or isolation boundary, not proof of complete protection.

### 5.1 Native execution and a local full VM

```text
Native process                    Local full VM
+----------------------+          +---------------------------+
| App / user space     |          | Guest app / user space    |
+----------------------+          | Guest kernel (label)      |
| Host kernel          |          | vCPU/RAM/disk/NIC         |
+----------------------+          +---------------------------+
| Physical resources   |          | Virtualization + I/O     |
+----------------------+          | management                |
                                  +---------------------------+
                                  | Physical resources        |
                                  +---------------------------+
```

Show that a native process relies directly on its OS kernel for system calls. A guest application uses its guest kernel; virtual resource operations are handled by the virtualization and host-side components. A host management OS may be present; its position depends on the architecture. Do not draw every hypervisor as a userspace program. Trace a guest read through guest filesystem, virtual disk, backing storage and underlying physical resources. Some steps may be cached; the sketch represents logical ownership rather than every actual device access.

### 5.2 Native Linux container and desktop-managed Linux VM variant

```text
Native Linux engine                 Desktop-managed Linux VM
+-------------------------+         +-------------------------+
| Container A / B         |         | Container A / B         |
| Separate resource views |         | Separate resource views |
+-------------------------+         +-------------------------+
| Shared Linux kernel     |         | Shared Linux kernel     |
+-------------------------+         | inside managed VM       |
| Physical resources      |         +-------------------------+
+-------------------------+         | Windows host + managed  |
                                    | virtualization layer    |
                                    +-------------------------+
                                    | Physical resources      |
                                    +-------------------------+
```

Annotate namespaces as selected resource views and cgroups as accounting/control. Add the image, writable layer and conceptual separate persistent storage boundary; this is a diagram only, not permission to mount a real volume. Distinguish the runtime's setup role from system-call execution by the shared kernel. Show the managed Linux VM as part of a WSL 2-backed example. WSL 1 uses a translation architecture rather than booting that Linux guest kernel. Do not assume all desktop container backends use WSL or that ordinary Linux containers share a Windows kernel.

### 5.3 Remote VM and remote bare metal

```text
Authorized client -- conceptual SSH/network -- remote workload
                                                |
                                     +-----------------------+
                                     | Workload OS kernel    |
                                     +-----------------------+
                                        /                  \
                                remote VM path          bare-metal path
                                  virtual devices      native workload
                                  virtualization       execution on
                                  provider hardware    provider hardware

Separate provider control plane: authorized lifecycle requests
Separate metering/billing: compute, storage, network, other meters
```

Draw the control plane separately from application communication. Explain that remote location and virtualization are independent dimensions: remote VMs may themselves host containers. A dedicated physical host can still run VMs; bare-metal execution does not imply complete control of provider networking or management systems. For a future approved remote connection, show where server identity and user authentication are checked; no connection is made here.

**Deliverable:** six labeled sketches or an equivalent set of clearly separated subdiagrams, with O3-D grouped under the container alternative. For each sketch write a short system-call trace and one relevant limitation. A drawing alone cannot demonstrate actual resource assignment or security.

## 6. Step 3 — Construct the comparison matrix (E04)

Compare O1–O5 for each workload. First record common architectural characteristics, then produce a workload-specific decision matrix. The same five options must be evaluated against identical requirements within each workload; do not compare unlike workloads to declare a technology universally better.

| Dimension | O1 Native | O2 Local VM | O3 Container (include O3-D note) | O4 Remote VM | O5 Remote bare metal |
|---|---|---|---|---|---|
| Kernel ownership and syscall destination | | | | | |
| ISA/OS/dependency compatibility | | | | | |
| Trust boundaries and permissions | | | | | |
| CPU/RAM/disk/accelerator capacity | | | | | |
| Resource allocation and contention | | | | | |
| Storage lifecycle and retention | | | | | |
| Local or remote connectivity | | | | | |
| Cost evidence and authorization | | | | | |
| Setup and ongoing operational burden | | | | | |
| Performance evidence needed | | | | | |

Record one of these dispositions per workload/option pair:

- **Conditional candidate:** architecture and supplied planning requirements fit; actual deployment is not approved. Outstanding prerequisites must be listed.
- **Rejected:** a known mandatory requirement is violated, or live execution is denied by the project's authorization. Identify exactly what failed.
- **Unknown/blocked:** a material required fact cannot be established. This is not a pass; no execution is approved.

Where a known rejection and unresolved fact coexist, record both, with the rejection as the current decision. A candidate is only a paper recommendation for further investigation. Every live action remains prohibited in this exercise.

| Workload | O1 | O2 | O3 / O3-D | O4 | O5 |
|---|---|---|---|---|---|
| W1 | | | | | |
| W2 | | | | | |
| W3 | | | | | |

For W1 compare dependency reproducibility with the burden of a guest OS. For W2 identify which option provides an independently controllable guest kernel; a managed desktop Linux backend does not by itself prove K-test is available or independent of other workloads. For W3 check system RAM, usable device memory, software support and financial constraints separately. The native/VM/container choices on H-P do not magically acquire an accelerator.

## 7. Step 4 — Calculate capacity and contention (E05)

Complete the following worksheets independently before consulting the answer check in section 13. These are conservative arithmetic budgets, not guarantees of actual available memory, disk growth, scheduling performance or operating system suitability.

### 7.1 Memory and disk formulas

```text
planned RAM = protected host reserve + workload/guest budget + extra overhead
RAM margin = usable host RAM - planned RAM
planned disk = protected free-space reserve + maximum incremental backing allocations
Disk margin = available free disk - planned disk
```

A negative margin fails the bound. A zero margin meets the numeric bound alone; uncertainty and unmodeled demands still matter. Guest memory includes guest OS and application usage if specified that way. Do not add the guest application separately when included in the guest total. A thin-provisioned virtual disk may initially occupy less than its maximum planned backing demand; use the supplied maximum rather than the current footprint. Snapshots, logs and other growth outside that maximum must be treated separately if applicable.

| Option | Reserve (GiB) | Incremental RAM budget (GiB) | Planned RAM (GiB) | Margin (GiB) | Arithmetic result |
|---|---:|---:|---:|---:|---|
| O1 | | | | | |
| O2 | | | | | |
| O3 | | | | | |
| O3-D (separate host model) | | | | | |

| Option | Disk reserve (GiB) | Maximum incremental backing (GiB) | Total (GiB) | Margin (GiB) | Arithmetic result |
|---|---:|---:|---:|---:|---|
| O1 | | | | | |
| O2 | | | | | |
| O3 | | | | | |
| O3-D | | | | | |

Next calculate a hypothetical simultaneous O2 + O3 case on H-P (native engine, not O3-D). Count the host reserve only once. Identify the resulting RAM/disk margins and explain whether either arithmetic result is sufficient to approve simultaneous execution. Do not run both.

### 7.2 CPU and isolation worksheet

Synthetic cgroup v2 records for O3:

```text
cpu.max     100000 100000
memory.max  2147483648
```

Interpret the two CPU numbers as microseconds of CPU runtime quota per period; calculate the CPU-equivalent budget. Convert bytes to MiB and GiB. Explain why a quota does not reserve a physical core and why the memory boundary is not a guarantee of free memory or an authorization boundary. Identify at least two additional contention risks for O2 + O3 (CPU scheduling, storage I/O, host page cache or memory pressure, for example). Limits inherited from parent groups may further restrict the effective budget.

### 7.3 Accelerator and storage unit check

Calculate 40 GiB in decimal bytes. Compare that minimum with the fictional 50 GB and 80 GB allocations using 1 GB = 1,000,000,000 bytes and 1 GiB = 1,073,741,824 bytes. Distinguish nominal allocated disk size from usable formatted capacity. Record what W3 needs for device memory and what remains unverified. Do not infer a GPU's performance or usable VRAM from its nominal model capacity alone.

**Evidence requirement:** retain all input values, units, formulas, margins, arithmetic verdicts and contention caveats. Mark results Calculated from Simulated inputs. A local-resource arithmetic pass is not technical or safety authorization.

## 8. Step 5 — Investigate cloud categories and estimate exposure (E06)

### 8.1 Comparable provider investigation

Research the public compute catalogs of Amazon Web Services (Amazon EC2), Microsoft Azure (Azure Virtual Machines) and Google Cloud (Compute Engine) using the same W1, W2 and W3 requirements. Read public documentation only; do not sign in, open a cloud shell, accept an offer or attempt to allocate a resource. If public documentation cannot be accessed, mark the documented-category requirement pending. Use prior learning to practice the classification, but do not describe it as a current catalog check.

For a fair comparison, formulate a common CPU-VM screening requirement for W1/W2 (synthetic x86-64 Linux, at least 2 vCPUs, 4 GiB system RAM and sufficient persistent storage for the specific workload). Treat the 4 GiB guest as a screening floor, not a promise that every OS and dependency set fits. For W3 use the exact workload requirements in section 3.2. Candidate categories are broad filters. A real machine type must independently pass every requirement.

| Provider / service | CPU-oriented candidate categories to investigate | Accelerator category to investigate | Documentation title/version and access date | Unverified constraints |
|---|---|---|---|---|
| AWS / Amazon EC2 | | | | |
| Microsoft Azure / Azure Virtual Machines | | | | |
| Google Cloud / Compute Engine | | | | |

Look for general-purpose, compute-optimized and accelerator-capable offerings. Provider naming schemes are not equivalent. Check the actual vCPU, RAM, storage, ISA, GPU type and per-device memory, supported OS and driver/runtime details if a particular example is considered. Compare the same units; record what a provider means by its reported memory unit before converting it. Do not claim that equal vCPU counts imply equal throughput. Do not needlessly select specific machine SKUs; the roadmap requires category-level comparison. If a catalog includes bare-metal instances, identify the distinction from a dedicated physical server hosting VMs without assuming a particular bare-metal offering is available.

Record region and zone as **not selected / unverified** unless a specific documented location is genuinely researched. Actual account quotas, permission policies, live capacity, exact pricing and billing terms are outside the authorized exercise. Do not infer them from the public catalog. For each material fact, record its document identity and date in your own private evidence index. This is learner-generated documentation of the investigation, not a prefilled research log or a live account inspection.

### 8.2 Independent admission checks

| Question | Evidence needed for a future authorized deployment | Present project status |
|---|---|---|
| Is the workload compatible? | Verified ISA, OS, kernel, dependencies and devices/drivers | Partial synthetic screening; unresolved facts remain |
| Is there sufficient quota? | Applicable account, region and service limits | Unknown; no account access |
| Is capacity available? | Provider allocation or other reliable capacity evidence | Unknown; no provisioning |
| Is access authorized? | Owner, policy and scoped permissions | Live access denied |
| Is cost exposure understood? | Current prices, all independent meters, terms and duration | Fictional estimate only |
| Is spending approved? | Explicit approval and enforceable scope | Actual approval zero |
| Can it be safely closed? | Dependency/retention plan and later billing verification | Mock plan only |

A quota is a quantity or request-rate constraint; it is not an amount of money or proof of immediate stock. A budget alert can notify the owner, but it is not a universal spending cap. Some services support scoped enforcement mechanisms; eligibility, delay, exclusions and continuing charges must be verified. Do not assume that free-tier eligibility, credits or a billing notification eliminate risk. Billing reports can lag usage, and stopping compute can leave independent charges.

### 8.3 Fictional rate card for W3 on O4

Use this new rate card only for the calculation. O4's compute rate includes its fictional accelerator allocation; do not add a separate GPU rate a second time. O5 has no complete rate card and its liability is unknown. There is no basis to rank O4 and O5 by actual price. The rate card does not describe any commercial provider.

| Meter | Rate | Quantity |
|---|---:|---:|
| Compute with accelerator included | 7 CU/hour | 3 hours |
| Persistent disk | 0.04 CU/GB-day | 50 GB for 2 days |
| Outbound data transfer | 0.50 CU/GB | 4 GB |
| Snapshot | 1 CU for stipulated period | 1 |
| Reserved address | 1.50 CU for stipulated period | 1 |
| Ancillary services | 1.50 CU for stipulated period | 1 |

Additional planning uncertainty allowance: **20%** of the itemized subtotal. Fictional scenario's hypothetical approved ceiling: **35 CU**. Actual new cloud spending authorization: **0 CU**. The storage duration includes a fictional period after compute stops; this is why storage cost must not be calculated using the compute hours alone. Treat the listed snapshot, address and ancillary rates as additional fictional meters and do not assume they cease with the VM. Taxes, licensing, support, price changes, contractual commitments and other real charges are not verified. In a real decision an incomplete liability assessment blocks financial approval even if the modeled subtotal is within the ceiling.

Complete the worksheet:

| Meter | Calculation with units | Cost (CU) |
|---|---|---:|
| Compute including accelerator | | |
| Storage | | |
| Transfer | | |
| Snapshot | | |
| Address | | |
| Ancillary services | | |
| Subtotal | | |
| 20% allowance | | |
| Total planning exposure | | |
| Margin relative to 35 CU hypothetical ceiling | | |

```text
meter cost = applicable rate × quantity (matching units)
subtotal = sum of itemized charges
allowance = subtotal × uncertainty percentage
planning exposure = subtotal + allowance
hypothetical margin = hypothetical ceiling − planning exposure
```

Answer: Does the estimate fit the hypothetical ceiling? Does it fit the actual spending authorization? Is the estimate a guaranteed maximum? What happens if a required rate is unknown? Explain why a change to a cheaper machine, shorter duration or alternative accelerator cannot be assumed to preserve workload fit. Do not silently alter the input cards. A real adjustment would need separate authorization, new compatibility and capacity evidence, and recalculation.

### 8.4 Lifecycle differences to investigate

Use public documentation to compare compute state and retained resources. For example, ordinary EBS-backed EC2 instance usage is not billed while stopped, but separate storage or address charges can continue. Azure distinguishes stopped-allocated from deallocated VM states, and other resource charges may survive deallocation. A stopped Compute Engine instance can retain disk and other separately charged resources; the `TERMINATED` state in its lifecycle terminology does not by itself mean the instance has been deleted. These are provider-specific examples, not universal rules. Verify current applicable terms before any future live use.

| Provider | Compute stopped state and billing distinction | Potential independent retained resources | Conditions/uncertainties | Document/date |
|---|---|---|---|---|
| AWS | | | | |
| Azure | | | | |
| Google Cloud | | | | |

Identify at least one possible residual cost for each provider. Note that contracts such as reservations, commitments and licensing may persist independently of one instance's runtime. No real billing data is available to settle those questions here.

## 9. Step 6 — Write a short SSH and isolation threat model (E07)

A threat model identifies what you want to protect, where trust changes, what might fail, and what safeguards reduce risk. It does not prove security. Complete it for the fictional workloads and architectures, not for a real account or system. Do not perform adversarial tests.

### 9.1 Assets, boundaries and controls

| Asset or boundary | Example risk to analyze | Your proposed safe control | Residual risk / verification needed |
|---|---|---|---|
| Host OS and protected resources | VM/container consumes host reserve | | |
| Shared Linux kernel | A flaw or excessive privilege crosses a container boundary | | |
| Guest kernel and virtual devices | Guest or device-interface vulnerability | | |
| Image and dependencies | Mutable tag or unknown publisher | | |
| Local persistent data | Incorrect writable-layer or storage ownership assumption | | |
| SSH client-to-server boundary | Wrong server or unexpected host key | | |
| Account and credentials | Excessive permissions, secret exposure | | |
| Cloud control plane and billing | Unapproved allocation or forgotten meter | | |

Explain why namespaces and cgroups address selected visibility and resource use, not all authorization or security. VM isolation provides a different kernel boundary but is not absolute. Least privilege and trusted artifacts remain necessary. A digest identifies content; it does not establish publisher trust by itself. A shared-kernel container cannot satisfy a requirement for an independent guest kernel simply because the filesystem contains a different Linux distribution. Do not propose privileged containers, host mounts, daemon socket access, disabling safeguards or bypassing owner policies.

### 9.2 SSH trust trace (paper only)

```text
client -> network -> intended remote server
        server host key proof and trusted fingerprint check
        encrypted transport (after successful negotiation / identity checks)
        user authentication: client proves possession of authorized private key
        server account authorization: permitted session/actions
        workload execution (only if separately authorized)
```

This is a conceptual sequence, not packet-level protocol ordering; SSH key exchange establishes encryption keys and uses host-key authentication to verify the server before proceeding with trusted user authentication. The server's host key and the user's key pair serve different roles. The user's private key is not sent to the server during ordinary public-key authentication. A successful authentication does not grant arbitrary privileges. A disconnect does not necessarily stop a remote job or resource billing.

Use the following simulated fingerprint record:

| Field | Synthetic value |
|---|---|
| Expected from authorized independent channel | SHA256:PROJECT-EXPECTED |
| Offered by hypothetical server | SHA256:PROJECT-DIFFERENT |

These are intentionally invalid fingerprint placeholders, not real keys or real targets. Write the immediate action, a trustworthy verification method (for example, independently confirming with the authorized owner), and a separate future authorization gate. Do not generate keys, connect to a host, accept the changed key or modify a trust store. An unexpected host key may reflect a legitimate rotation or a security problem; the mismatch alone is not proof of either cause. Stop until identity is verified.

## 10. Step 7 — Make decisions and complete the negative tests

### 10.1 Decision record

For each workload, apply mandatory requirements before preferences. A higher convenience, portability or cost score cannot override an incompatible kernel, unverified trust, missing price information or absent approval. A safe paper candidate remains conditional until all material facts and approvals are established. If no candidate is supported, say **no admissible option** and give bounded revisit conditions. Do not propose real execution as a way to discover whether a mandatory gate was met.

```text
requirements -> architecture / resource fit -> trust / authorization
                         |                           |
                      fail/unknown                fail/unknown
                         |                           |
                      deny or bounded revisit (no execution)

all required facts supported on paper -> conditional candidate
                      -> future separate authorization required
```

Write a short decision record for W1, W2 and W3 using the following original report fields. Include every rejected alternative, with the decisive reason for rejection rather than a generic statement that one architecture is better.

| Field | Your entry |
|---|---|
| Workload ID, requirements, constraints | |
| Candidate and kernel/ISA boundary | |
| Resource calculation and evidence class | |
| Data/trust/SSH controls | |
| Rate assumptions, estimate, contingency, authorization | |
| Decision and rejected alternatives | |
| Unknowns and revisit gate | |
| Cleanup and verification | |
| Sources and observation date | |

A possible recommendation is conditional local container packaging for W1 if a compatible trusted image and runtime are verified, not a claim that the container already exists. For W2 a full VM may fit architecturally if the required guest kernel and virtualization eligibility are verified. For W3 a GPU-equipped remote option can be a category worth investigating later but cannot be approved in this project. Use your actual worksheet results and acknowledge unresolved facts rather than copying these possibilities.

### 10.2 Eight required negative tests (paper only)

Evaluate each as a separate fictional fault injection on the proposed plan, not a real action or a claim that the baseline cards experienced these faults. Complete all eight. Identify the violated requirement, safe decision, specific evidence needed for reconsideration, and appropriate gate(s) from the acceptance contract. The answer check is in section 13.

| ID | Failure fixture | What to investigate |
|---|---|---|
| N1 | VM guest budget changes to 10 GiB, overhead remains 1.5 GiB, host reserve remains 8 GiB | Recalculate the RAM margin; preserve host reserve |
| N2 | Required guest ISA changes to Arm64 while only a same-ISA x86-64 acceleration path is available | Assess instruction-set compatibility, not just OS name |
| N3 | W2 is proposed in an ordinary Linux container sharing the execution host kernel | Check the distinct guest kernel requirement |
| N4 | A container tag points to new content and the publisher is unverified | Separate artifact identity and provenance |
| N5 | Offered SSH fingerprint differs from a trusted expected fingerprint | Apply server identity verification |
| N6 | A fictional quota check reports sufficient quota but expenditure is not approved | Separate quantity allowance from financial authority |
| N7 | A stopped fictional instance retains a billable persistent disk | Evaluate retention, ownership, residual meter and closure claim |
| N8 | A required GPU or network price is missing from a proposed rate card | Deny an unsupported estimate; unknown is not zero |

| Test ID | Simulated symptom | Requirement / gate | Decision | Required evidence or safe revisit condition | Evidence ID |
|---|---|---|---|---|---|
| N1 | | | | | |
| N2 | | | | | |
| N3 | | | | | |
| N4 | | | | | |
| N5 | | | | | |
| N6 | | | | | |
| N7 | | | | | |
| N8 | | | | | |

A negative-test response is complete only if it denies the unsafe/incompatible plan or defines a bounded revisit with no unapproved action. A retained disk is not necessarily an error: retention can be intentional and authorized. The incorrect claim would be declaring cleanup and financial closure complete without accounting for it. Do not delete data just because a resource is billable.

## 11. Step 8 — Rehearse mock teardown and reconciliation (E08)

Construct a simulated resource inventory using fictional labels only. The register models the W3 remote scenario as if a separately approved owner had once created it. No resources were actually created by this project. The modeled bill is not the learner's real bill.

| Fictional ID | Resource | Stipulated starting state | Owner role | Dependency / retention question |
|---|---|---|---|---|
| R-COMPUTE | Accelerator VM | Stopped | Compute owner | Workload finished? Any restart or commitment? |
| R-DISK | Persistent 50 GB disk | Retained | Data owner | Output still required? Backup or dependency? |
| R-SNAP | Snapshot | Retained | Data owner | Approved retention period and restore requirement? |
| R-ADDR | Reserved address | Allocated | Network owner | Any dependent service still using it? |
| R-OTHER | Ancillary service | Unknown lifecycle | Service owner | Active usage, retention, contract or fixed fee? |

Choose a hypothetical desired final state for each, such as retained with documented purpose/cost/duration, release after authorized dependency review, or unresolved pending owner decision. Do not assume deletion of compute deletes other resources. Account for ongoing and delayed charges. Use the next table in your dossier:

| Fictional resource | Owner | Desired final state | Retention reason / dependency | Possible residual meter | Future authorized verification | Status |
|---|---|---|---|---|---|---|
| R-COMPUTE | | | | | | Simulated |
| R-DISK | | | | | | Simulated |
| R-SNAP | | | | | | Simulated |
| R-ADDR | | | | | | Simulated |
| R-OTHER | | | | | | Simulated / unknown |

### 11.1 Reconciliation procedure (conceptual)

1. Identify all independently billed resources associated with the fictional workload and their owners.
2. Establish workload termination, dependencies, output preservation and retention decisions before contemplating any release.
3. Describe the desired resource state and a future authorized verification method. Do not provide or execute deletion commands.
4. Identify billing meters that can continue after compute stops. Separate incurred usage from future retention and commitments.
5. Model the need for a later review of billing reports, including reporting delay, credits and any corrections. Compare final scoped charges against the approved estimate only if such records exist in a separately authorized activity.
6. Record unresolved cost exposure as unknown, not zero. Do not certify account closure from a hypothetical ledger.

**Paper-route exit declaration (use only if true):** No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected. This statement is scoped to the project. It does not establish that an unrelated real account has no charges. If any actual action differed, stop, record the deviation without exposing secrets, and seek authorized owner review. Do not conceal evidence or attempt unapproved remediation.

## 12. Step 9 — Assemble the dossier, evidence and first-attempt review

### 12.1 Required deliverable structure

Submit one private architecture decision dossier (paper or approved private Markdown document). The following outline is a content structure, not a change to the curriculum tree. There is no software deliverable and no public publishing requirement.

| Evidence group | Required contents | Rubric area |
|---|---|---|
| E01 | Scope, authorization, zero-spend boundary and limitations | D, F |
| E02 | Three workload cards and measurable/verifiable success requirements | B |
| E03 | Six architecture sketches including the desktop refinement | A |
| E04 | Five-option matrix and three workload dispositions | B, G |
| E05 | Changed-input capacity worksheet, units, margins and contention | C |
| E06 | Dated three-provider categories, lifecycle notes and fictional financial calculation | E |
| E07 | Security threat model, SSH trust and all eight negative tests | D, E |
| E08 | Mock teardown register and reconciliation | E |
| E09 | Evidence index with class, inputs, method/document, date and limitations | F |
| E10 | First attempt, rubric, gate review, corrections and changed-case retest | F, G |

### 12.2 Evidence index (E09)

Every material conclusion must be traceable. Classify evidence as follows:

| Evidence class | Meaning | Example in this project |
|---|---|---|
| Observed | Directly recorded within an approved environment | Optional sanitized aggregate RAM reading, if actually obtained |
| Calculated | Derived using explicit inputs and method | RAM margin from a fictional host card |
| Simulated | Invented scenario, configuration or record | W3 cost fixture or mock SSH fingerprint |
| Documented | Information from a named technical document | Published cloud compute category or lifecycle semantics |
| Unknown/blocked | Missing, inaccessible or outside authorized scope | Actual GPU capacity, live price, account quota or image trust |

Calculated evidence inherits its inputs' limitations. For example, a cost calculated from simulated rates is not an observed charge. A catalog listing does not demonstrate capacity or provisioning. A drawing is not proof of operational execution. An unavailable local reading does not invalidate a complete paper model, provided no actual execution claim is made and applicable upstream requirements do not require it. A missing required public documentation check should remain pending, not be fabricated.

Use evidence IDs such as E05-01 and E07-03 to identify individual entries. These are organizational labels, not automatically verified facts.

| Evidence ID | Claim or decision | Class | Input / method / document identity | Date | Limitations | Report location |
|---|---|---|---|---|---|---|
| | | | | | | |

Record the document titles, version where available, and date for provider information you actually consult; retain sufficient details to reproduce your investigation. Do not copy unsupported prefilled source checks. Avoid personal identifiers, account IDs, hostnames, private paths, IP addresses, screenshots with identifiers, access tokens and keys. Keep report and earlier attempts private and sanitized.

### 12.3 Submission before answer check

Finish your first attempt before reading section 13. Include all matrices, calculations, diagrams and decisions. Review the arithmetic once independently. The answer check is a learning aid rather than a substitute for your investigation; compare your own explanations, not just final numbers.

Use `project-acceptance-criteria.md` to record all six gate statuses, each of the seven criterion scores and evidence IDs, and any missing items. A proposed pass is at least 85/100 and at least 70% of each of the first five criterion maxima. With the contract's whole-point convention these floors are 14, 11, 11, 11 and 14 respectively. All mandatory gates must pass. A high score cannot compensate for a failed gate, incomplete required evidence, an unresolved applicable upstream requirement or a required retest that has not been completed. Do not assign yourself a passing score in advance.

## 13. Answer check — open only after completing the first attempt

<details>
<summary>Worked verification guide (synthetic results, not execution evidence)</summary>

### 13.1 Resource calculations

| Option | Planned RAM (GiB) | RAM margin (GiB) | Planned disk (GiB) | Disk margin (GiB) | Arithmetic decision |
|---|---:|---:|---:|---:|---|
| O1 | 8 + 1.5 + 0.5 = 10 | 8 | 24 + 5 = 29 | 35 | Both pass |
| O2 | 8 + 4 + 1.5 = 13.5 | 4.5 | 24 + 32 = 56 | 8 | Both pass |
| O3 | 8 + 2 + 0.75 = 10.75 | 7.25 | 24 + 6 = 30 | 34 | Both pass |
| O3-D | 8 + 5 + 1 = 14 | 4 | 24 + 28 = 52 | 12 | Both pass |

The hypothetical simultaneous O2 + O3 plan requires 8 + 4 + 1.5 + 2 + 0.75 = 16.25 GiB RAM, leaving 1.75 GiB margin. Its disk plan is 24 + 32 + 6 = 62 GiB, leaving 2 GiB. These are arithmetic passes only; storage growth, CPU contention, I/O demand and memory pressure could make simultaneous execution unsuitable. The project does not authorize running both.

The cgroup quota ratio is 100000 / 100000 = 1 CPU-equivalent time budget, not exclusive ownership of a physical CPU core. The memory limit is 2147483648 / 1048576 = 2048 MiB = 2 GiB. The kernel may enforce the boundary through reclaim and, where applicable, out-of-memory handling. Hierarchical restrictions can further limit effective resources.

40 GiB = 40 × 1073741824 = 42949672960 bytes = 42.94967296 GB. Both 50 GB and 80 GB exceed this nominal requirement. Their usable filesystem capacities and other storage requirements remain unknown. W3 requires at least 16 GiB usable GPU memory separately from at least 24 GiB system RAM; neither quantity alone demonstrates software compatibility or performance.

### 13.2 Architecture and workload decision check

A correct diagram identifies the kernel handling application system calls: the host kernel for native execution, guest kernel for a full VM, Linux execution-host kernel for ordinary Linux containers, managed Linux VM kernel for O3-D, guest kernel for O4 and native workload kernel for O5. Virtual disk/device handling belongs to the appropriate virtualization and host-side I/O layers. Dedicated tenancy is not equivalent to bare-metal execution. The cloud control plane and workload communication are distinct.

A reasonable first-pass decision matrix is shown below. It is not the only acceptable expression: a more conservative classification of a conditional candidate as blocked is acceptable when you identify the missing evidence and deny execution. No option receives live execution approval.

| Workload | O1 Native | O2 Local VM | O3 Container / O3-D | O4 Remote VM | O5 Remote bare metal |
|---|---|---|---|---|---|
| W1 | Conditional baseline; exact dependency set unknown | Possible, but guest memory allowance for W1 and image compatibility need confirmation | Conditional preferred packaging candidate; dependency identity, provenance, runtime and limits need verification; desktop alternative adds overhead | No live admission; spend/access denied and workload-specific fit not established | No live admission; spend/access denied; no demonstrated need for bare metal |
| W2 | Reject: host kernel does not meet K-test requirement | Conditional architecture match; supplied memory/disk arithmetic passes; verify guest image, K-test and host eligibility | Reject ordinary shared-kernel execution; managed backend also does not demonstrate independent K-test | Possible architecture, but required K-test unknown and live admission denied | Reject as supplied for the independent guest requirement; adding virtualization would change the option; live admission denied |
| W3 | Reject: no usable accelerator and insufficient host RAM | Reject: no usable accelerator and guest RAM below requirement | Reject: no usable accelerator and memory budget below requirement | Potential future category only; modeled RAM and nominal GPU/disk capacity promising, usable VRAM and software unknown, cost and authority fail | Potential future category only; hardware/software eligibility, CPU equivalence and price unknown; authority fails |

W1 is a conditional design selection rather than a proven reproducibility result. A native process with pinned and trusted dependencies may also be appropriate; a justified preference depends on packaging and maintenance requirements. W2 needs a separate guest kernel, not simply a different user space. W3 has no admissible executable candidate under the given constraints. No amount of arithmetic headroom overrides a safety, trust or financial gate.

Provider documentation should support a comparison of general-purpose/compute-oriented VM categories and accelerator-capable categories for the three services. Family names differ, and the current category mapping, document date and specific facts must come from your own public-documentation investigation. This guide does not supply a completed dated source register, real quota, region, live capacity or price. If you could not obtain the required documentation, leave that portion pending rather than claiming it was verified.

### 13.3 Financial calculation

| Meter | Calculation | Cost (CU) |
|---|---|---:|
| Compute, accelerator included | 7 × 3 | 21 |
| Storage | 0.04 × 50 × 2 | 4 |
| Transfer | 0.50 × 4 | 2 |
| Snapshot | 1 × 1 | 1 |
| Address | 1.50 × 1 | 1.50 |
| Ancillary services | 1.50 × 1 | 1.50 |
| Subtotal | Sum of meters | 31 |
| Allowance | 31 × 0.20 | 6.20 |
| Planning exposure | 31 + 6.20 | 37.20 |
| Hypothetical ceiling margin | 35 − 37.20 | −2.20 |

The hypothetical estimate exceeds the ceiling by 2.20 CU. Actual authorization is zero, so no cloud allocation is admissible even if a changed hypothetical estimate passed. O5 has incomplete pricing and cannot be declared cheaper. A planning allowance does not guarantee maximum liability. Account quotas, capacity, prices, taxes, continuing commitments, billing delays and enforcement scope require separate checks. These are calculated fictional costs, not an invoice or current offer.

### 13.4 Negative test answer check

| Test | Correct disposition and reason | Safe revisit condition |
|---|---|---|
| N1 | 8 + 10 + 1.5 = 19.5 GiB, margin −1.5 GiB; deny the current plan | New authorized resource plan preserving reserve, recalculated and checked for other constraints |
| N2 | Reject unsupported foreign-ISA acceleration path | Verify a compatible execution architecture or supported emulation mechanism and revisit resource/performance needs |
| N3 | Reject ordinary shared-kernel option for W2 | Verify a suitable independent guest kernel and compatible full VM |
| N4 | Deny image use; tag change and unverified publisher leave identity/trust unresolved | Verify intended immutable content identity and trusted provenance separately |
| N5 | Stop; do not accept the offered key or bypass verification | Obtain independently trusted expected identity from the authorized owner and separate access permission |
| N6 | Deny provisioning; a quota is not spending permission or capacity | Explicit authorization, complete cost/compatibility evidence and separate capacity checks |
| N7 | Deny claim of completed financial closure; persistent disk may still incur charges | Confirm owner, dependencies, authorized retention/release and later reconciliation |
| N8 | Deny financial admission; unknown rate is not zero | Establish applicable price, meters, terms and exposure before any future approval |

The threat model should identify host and guest kernels, shared-kernel risks, data and credentials, control-plane access and financial authority. Explain least privilege, provenance, separate server/user identity and account authorization. No diagram or hypothetical control proves a real environment secure.

### 13.5 Mock teardown check

A complete register includes all five fictional resources and their respective owners. The compute resource may be stopped without being deleted; the appropriate provider state and applicable commitments must be checked. A disk or snapshot may be retained for a documented recovery purpose; retained storage must be included in cost planning. An allocated address may remain separately billable. Ancillary services need their own dependency and billing review. No actual deletion, zero account balance or settlement is demonstrated by this report.

A correct final dossier can retain unknown deployment facts with a denial decision. It must not omit a required evidence group or claim an observed result from a simulation. The learner must complete the rubric and gates using their actual report, not assume passing scores from this answer check.

</details>

## 14. Correct errors and perform a changed-case retest (E10)

Use the correction process in `project-acceptance-criteria.md`. Preserve your first attempt; identify each arithmetic error, architecture misunderstanding, unsupported claim, incomplete report component or unsafe recommendation. Explain the underlying reason in your own words, update every dependent calculation and decision, and re-evaluate the six gates and all seven criteria.

For an additional independent retest, use this new fixture rather than copying the earlier labs or the assessment contract's example. It is a hypothetical test of reasoning, not a fourth project workload or permission to change the baseline.

| Input | Retest fixture |
|---|---|
| Host | 22 GiB usable RAM; 10 GiB reserve; 76 GiB free disk; 30 GiB reserve; x86-64 |
| VM | 9 GiB guest RAM, 2 GiB additional overhead, 48 GiB maximum backing allocation |
| Native Linux container | 3 GiB application limit, 1 GiB additional overhead, 8 GiB maximum backing allocation |
| Workload | Needs 2.5 GiB application memory and a separate supported guest kernel |
| Remote estimate | Compute 8 CU/h × 2 h, storage 3 CU, transfer 2 CU, ancillary 1 CU, 15% allowance, hypothetical ceiling 26 CU |
| Actual authorization | Zero; exact remote kernel compatibility and price liability remain unverified |

Calculate local RAM and disk margins, identify the kernel requirement failure, calculate the remote exposure, and decide whether an executable candidate exists. Explain the action on an unexpected SSH fingerprint and the verification required for a retained snapshot. Record your reasoning before opening the check.

<details>
<summary>Retest answer check</summary>

- VM RAM: 10 + 9 + 2 = 21 GiB, margin 1 GiB. Disk: 30 + 48 = 78 GiB, margin −2 GiB. Reject the supplied VM configuration despite the memory arithmetic pass.
- Container RAM: 10 + 3 + 1 = 14 GiB, margin 8 GiB. Disk: 30 + 8 = 38 GiB, margin 38 GiB. Both arithmetic bounds pass, and the application memory limit is numerically sufficient, but an ordinary shared-kernel container cannot meet the separate guest-kernel requirement. Reject.
- Remote subtotal: 16 + 3 + 2 + 1 = 22 CU. Allowance: 3.30 CU. Exposure: 25.30 CU, margin 0.70 CU under the hypothetical ceiling. This is only an arithmetic pass; actual approval is zero, exact compatibility is unknown and real liability is not verified. Deny live use.
- No admissible executable option. Stop on a fingerprint mismatch; independently verify identity with the authorized owner. A retained snapshot requires an ownership, dependency, retention and residual cost decision, plus later authorized reconciliation. Do not delete it to make a paper exercise pass.

</details>

A retest must demonstrate understanding rather than memorization. If you cannot explain why the remote cost arithmetic passes but live admission fails, repeat with different values and revisit lesson 12. If a real unsafe action occurred, a paper correction is not sufficient to resolve it; follow the assessment contract's separate owner-review requirement.

## 15. Final project review and transition

### 15.1 Acceptance record

| Criterion | Maximum | Required minimum (whole points) | First attempt | Re-review |
|---|---:|---:|---:|---:|
| A — Architecture accuracy | 20 | 14 | | |
| B — Compatibility and workload fit | 15 | 11 | | |
| C — Resource planning | 15 | 11 | | |
| D — Security and isolation | 15 | 11 | | |
| E — Cost and teardown | 20 | 14 | | |
| F — Evidence quality | 10 | — | | |
| G — Communication | 5 | — | | |
| **Total** | **100** | **85** | | |

| Mandatory gate | Pass / Fail / Pending | Evidence and correction required |
|---|---|---|
| Gate-1 — Authorization and safety | | |
| Gate-2 — Credential and data protection | | |
| Gate-3 — Evidence integrity | | |
| Gate-4 — Technical admission | | |
| Gate-5 — Financial admission | | |
| Gate-6 — Negative tests and safe disposition | | |

Use the detailed subcriteria and scoring rules in the assessment contract. Record required evidence groups E01–E10, all eight negative test results, the changed-case retest, applicable upstream requirements, remaining uncertainty and the scoped cleanup declaration. Record Not accepted if any mandatory gate or required score fails; Pending when there is no known failure but a mandatory check remains unresolved; Accepted — conceptual project requirements met only when every applicable requirement is satisfied.

### 15.2 Final mastery checklist

- [ ] I can draw and explain all execution boundaries and distinguish kernel ownership from tenancy.
- [ ] I can justify each workload's disposition and explain at least one rejected alternative.
- [ ] I can reproduce changed-input calculations with correct units and without double-counting.
- [ ] I can distinguish a CPU quota from CPU ownership, RAM from VRAM, and planned resource usage from observed consumption.
- [ ] I can explain image identity versus provenance, SSH server identity versus client authentication, and authorization versus isolation.
- [ ] I can independently distinguish quota, capacity, estimate, alert, spending control and actual approval.
- [ ] I can identify residual expenses and explain why stopping compute or ending an SSH session does not establish financial closure.
- [ ] I have documented all eight negative tests, corrected mistakes and completed a changed-case retest.
- [ ] My report has all ten required evidence groups; all evidence is private, traceable and honestly classified.
- [ ] I have completed the actual assessment review and have not claimed operational proficiency from a simulated project.

If accepted, the report demonstrates the foundational architecture-selection and decision-making objectives. It does not certify a real deployment, security boundary, measured performance, billing account or learner competence in operating production infrastructure. Project completion is not automatically module mastery.

**Next scheduled file:** `../practice-questions.md`.

Complete the formative assessment and then `../module-review-and-mastery-check.md` before claiming mastery of this module.
