# Projects — Compare local VM, container and remote compute options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `Projects/README.md`

## 1. Purpose of the project phase

You have studied the architecture of physical and virtual computers, Linux containers, remote computing and cloud resources. The guided laboratory showed how to compare execution environments; the independent laboratory required you to repeat that reasoning with different inputs and failure scenarios. This project integrates those capabilities into a single engineering investigation.

**Project title: Compare local VM, container and remote compute options.**

Imagine that a small engineering team has a resource-limited workstation and needs to choose an environment for three different workloads. Its current cloud spending authorization is zero. Your responsibility is to determine which environments could satisfy the requirements, which must be rejected, what evidence is missing and what would have to be verified before any future execution could be approved.

The deliverable is a private, reproducible **architecture decision dossier**: one report containing the requirements, architecture sketches, comparison matrix, resource and cost calculations, security reasoning, decisions, mock teardown register, evidence index and self-review. It is not a deployed application, a configured server, an infrastructure automation repository or a cloud account.

An architecture decision dossier explains a choice and its alternatives in enough detail for another engineer to reconstruct the reasoning. A good dossier can conclude that no option is currently admissible. Finding and explaining a genuine constraint is a successful engineering outcome, not a reason to bypass a safety or spending gate.

**Recommended project effort:** 2–4 hours, including preparation, comparison, calculations and self-review. Spend additional study time correcting any conceptual gaps; this estimate is not a deadline or a guarantee of mastery.

## 2. Project learning objectives

By completing the project, you should be able to:

- Model native, virtualized, containerized and remote execution, identifying physical resources, virtual devices and kernel boundaries.
- Separate location (local or remote), execution architecture (native, VM or container), tenancy and resource allocation.
- Translate a workload description into OS, ISA, kernel, library, CPU, RAM, disk, network, GPU and VRAM requirements.
- Calculate conservative capacity requirements, protect the workstation's headroom and identify incompatible options without running a stress test.
- Evaluate the trust boundaries of VM and container environments; distinguish namespace visibility, resource limits and security controls.
- Explain image identity and provenance, SSH server verification, user authentication and authorization as separate checks.
- Compare cloud compute categories from AWS, Microsoft Azure and Google Cloud using consistent workload requirements and dated public documentation.
- Distinguish quota, resource availability, estimated cost, spending authorization and actual billing; reject a plan with unknown or unauthorized exposure.
- Rehearse resource lifecycle management and billing reconciliation using a mock teardown register.
- Communicate a defensible decision with alternatives, evidence classes, residual risks and conditions for reconsideration.

These outcomes are foundational. The project does not demonstrate production deployment, benchmarked performance, operational cloud administration, container orchestration or an adversarial security assessment.

## 3. Project directory and learning sequence

The original project inventory is:

```text
Projects/
├── 01-compare-local-vm-container-and-remote-compute-options.md
├── README.md
└── project-acceptance-criteria.md
```

| File | Purpose | Study order |
|---|---|---:|
| `README.md` | Orientation, admission, scope, deliverables and workflow | 1 |
| `project-acceptance-criteria.md` | Assessment contract, mandatory gates, scoring and evidence requirements | 2 |
| `01-compare-local-vm-container-and-remote-compute-options.md` | Integrated project problem, investigation instructions and deliverable | 3 |

Read the acceptance criteria before beginning the detailed project. The directory listing and the learning order are different: alphabetical or numerical filename order does not determine the assessment sequence.

The report sections and worksheets described in this orientation are contents of your private project report. They are not additional mandatory curriculum files or directories. Do not rename or reorganize the original inventory.

The preceding module-level [README](../README.md), [learning notes](../learning-notes.md), [lab orientation](../Labs/README.md), [guided laboratory](../Labs/01-compare-local-vm-container-and-remote-compute-options-guided-lab.md) and [independent laboratory](../Labs/02-independent-practice-and-evidence.md) remain your preparation materials. The two remaining project files are scheduled separately; their content must be available before you attempt the assessed project.

## 4. Prerequisites and project admission

Finish the twelve theoretical lessons and understand the guided and independent laboratories. Reading them is not sufficient; you should be able to explain and reproduce the important reasoning without copying an answer guide.

### 4.1 Theory readiness diagnostic

Answer the questions in your own words or draw a short diagram. Revisit any lesson whose diagnostic you cannot answer.

| Lesson | Required readiness evidence |
|---|---|
| 01 — Physical hosts, guests and virtual hardware | Identify physical resources, guest OS and virtual devices in a two-guest host sketch. |
| 02 — Hypervisors and hardware assistance | Explain why a management GUI does not determine hypervisor type and why compatible hardware alone does not guarantee VM eligibility. |
| 03 — Virtual CPUs, memory, disks and network adapters | Calculate host memory and disk admission and distinguish configured resources from measured consumption. |
| 04 — Virtual machines versus emulation | Explain when foreign-ISA code needs translation or another compatible execution path. |
| 05 — Containers versus virtual machines | Identify the shared kernel of an ordinary Linux container and the separate kernel of a full VM. |
| 06 — Namespaces and cgroups | Interpret a CPU quota and memory limit; explain why resource isolation is not authorization. |
| 07 — Container images versus running containers | Distinguish image, tag, digest, container writable layer and persistent storage. |
| 08 — Host kernel, guest kernel and WSL | Draw WSL 2's managed Linux VM and distinguish it from WSL 1's compatibility translation architecture. |
| 09 — Cloud compute instances and instance types | Map an explicit workload to a compute category; separate capacity, quota and price checks. |
| 10 — Bare metal versus virtualized compute | Explain why dedicated physical tenancy is not synonymous with bare-metal execution. |
| 11 — Remote computers, SSH and key-based access | Explain server host identity and client authentication separately; refuse an unexpected fingerprint. |
| 12 — Resource quotas, billing and safe cloud usage | Calculate itemized exposure and explain residual meters after compute is stopped. |

### 4.2 Laboratory readiness gate

Review your private laboratory evidence, including the changed-case retest in the independent laboratory.

- [ ] Guided resource calculations and architecture sketches are understood.
- [ ] Independent memory, disk and cost calculations were completed before checking the solution.
- [ ] All five independent-lab failure scenarios were handled correctly.
- [ ] The changed-case retest was completed correctly and mistakes were documented.
- [ ] Evidence classes and unresolved compatibility facts are clearly recorded.
- [ ] Mock cleanup does not claim a real account audit or actual resource deletion.
- [ ] No unresolved mandatory safety or reasoning failure remains.

If a mandatory check fails, return to the relevant lesson or laboratory and repeat a changed scenario. Missing optional live evidence does not by itself prevent conceptual project participation; explicitly record that practical operation has not been demonstrated. Follow any applicable upstream curriculum readiness requirements as well.

### 4.3 Quick admission diagnostic

Consider a hypothetical plan with a compatible guest OS, sufficient calculated host RAM, an unknown virtualization permission policy and an unknown maximum disk allocation. Can the team start the VM simply because the memory calculation passes?

No. Memory fit is only one necessary check. Disk capacity, technical eligibility and permission remain unresolved. Record a conditional candidate or blocked plan, not an approved execution. Even a fully eligible design is not permission to run it in this paper-first project.

## 5. Problem context and technical scope

The detailed project file supplies the investigation and specific inputs. At orientation level, understand the three workload classes and why they differ.

| Workload class | Essential design question | Typical candidate to investigate (not an approval) |
|---|---|---|
| Reproducible CPU-only data utility | Can the application and libraries run on a compatible OS/ISA without requiring a distinct kernel? | Native process or trusted same-ISA Linux container; a VM is another possible candidate. |
| OS/kernel compatibility test | Does the test require a separate supported guest kernel? | Full VM; reject ordinary shared-kernel containers for a truly distinct-kernel requirement. |
| Synthetic accelerator experiment | Are sufficient host RAM, device memory, compatible accelerator, drivers and runtime available? | Suitable GPU-enabled environment; reject options missing required capabilities. Remote options remain financially unauthorized. |

These are candidate categories, not the final decisions. For example, a CPU-only utility may require a particular OS or library that makes a seemingly simple native choice incompatible. Do not assume a GPU is required for every AI workload, or that a container image grants access to a GPU.

### 5.1 The five required comparison options

| Option | Kernel and device boundary | Questions for your report |
|---|---|---|
| Native local process | Existing host kernel and physical device stack | Are application dependencies, OS and ISA compatible? Can existing system resources and configuration be protected? |
| Local full VM | Separate guest kernel; guest-visible virtual resources | Is the required guest supported? Do host reserves, maximum virtual disk demand and virtualization policy permit the plan? |
| Local Linux container | Linux execution-host kernel; isolated process/resource views | Does the workload require a different kernel? Are image identity, provenance, runtime and resource limits known? |
| Remote virtualized compute | Guest OS/kernel on provider-managed virtualization infrastructure | Are the region, capacity, access, security, resource specification and complete financial exposure established? |
| Remote bare metal | Workload kernel executing on a provider physical server rather than an ordinary guest-VM CPU layer | Does a hardware-specific requirement justify this architecture? Are actual device access, tenancy, operational responsibility and cost known? |

In addition, include at least one desktop-managed Linux VM variant as an architectural refinement of the local container option. Docker Desktop can use a Linux VM backend; it is not the same resource configuration as a native Linux engine. Bare metal may still use provider-managed I/O, networking and control infrastructure. A dedicated VM host can still run virtual machines. Do not treat either arrangement as an automatic performance or security guarantee.

### 5.2 Architecture sketch expectations

Recreate these conceptual boundaries in your own drawings rather than treating the following orientation sketches as live system diagrams.

```text
Native local:       application -> host kernel -> physical resources
Local full VM:      application -> guest kernel -> virtual devices
                                      -> virtualization / host I/O -> hardware
Native Linux CTR:   container application + userspace
                                      -> shared Linux kernel -> hardware
Desktop Linux CTR:  container application -> Linux kernel in managed VM
                                      -> virtualization / desktop host -> hardware
Remote VM:          authorized client .. network .. guest application/kernel
                                      -> virtual resources -> provider hardware
Remote bare metal:  authorized client .. network .. workload / native kernel
                                      -> provider physical server / managed I/O
```

Arrows indicate conceptual dependency, not exact implementation-specific call stacks. CPU instructions and I/O may travel along different paths. For remote designs draw the control-plane lifecycle requests separately from the workload connection; no connection is performed here.

The project is not a course in hypervisor configuration, Kubernetes, infrastructure as code, cloud IAM implementation, distributed training, GPU driver installation or production FinOps automation. Those capabilities belong to later modules and disciplines.

## 6. Authorized environment, tools and safety contract

### 6.1 Default route — paper/simulated

All required outcomes can be achieved with paper, an ordinary calculator and an existing plain-text or Markdown editor in your private authorized workspace. Use synthetic configurations and workload cards. Public documentation may be read through an existing approved browser without signing into a cloud account. If documentation access is unavailable or the information is incomplete, mark that research-dependent check blocked; do not invent a current provider capability.

No new hardware, software installation, subscription, cloud sign-up, paid service, container download or live VM start is required. Do not incur new cloud spend or launch a remote workload. Do not access real customer systems or data.

### 6.2 Optional observation route — existing, approved local environment only

You may supplement the paper report with sanitized aggregate observations from an already available and approved local environment, using the read-only methods established in the guided lab. Do not start a stopped VM, WSL distribution or Docker Desktop simply to obtain evidence. Do not change the environment or query a Docker daemon when its context, target or permission is uncertain. A local client can control a remote daemon.

| Environment or tool | What can be recorded if already available and authorized | What cannot be inferred |
|---|---|---|
| Windows or macOS system information | OS/ISA, aggregate RAM and logical processor count | Actual guest allocation, compatible hypervisor or available accelerator access |
| Existing Linux or WSL session | Sanitized kernel/ISA and aggregate environment metrics | Physical host identity, full host capacity or container limits from a single output |
| Approved supplied container evidence | Documented runtime, kernel family, image identity or configured limits | Live execution, complete isolation or image trust from metadata alone |
| Public provider documentation | Published compute categories and documented lifecycle behavior | Account quota, live capacity, exact charges or permission to provision |

Retain the synthetic baseline for the assigned calculations. Record optional observations separately; do not silently replace a fictional host's specifications with your own. No command execution is required by this orientation.

### 6.3 Mandatory stop conditions

Stop the affected activity when authorization or environment ownership is uncertain, a system asks for administrator access, a tool needs an installation or configuration change, resources are under pressure, credentials or identifying data might be exposed, an image is unverified, an SSH fingerprint does not match, a required price is unknown, or a proposed operation would incur spend. Do not continue on a corporate or shared system without specific authorization. Move to the synthetic route where appropriate and label the limitation.

Never weaken host-key or certificate verification, generate credentials, mount host paths or the Docker socket, expose ports, run privileged containers, scan networks, change resource controls, stress hardware, modify firmware or delete real resources in this project. Do not collect usernames, private paths, IP addresses, keys, tokens, account IDs or private logs. Do not publish identifying screenshots.

The core project authorizes no such operations. Any future live deployment is a separate activity with explicit owner approval, known scope, compatibility, cost and duration controls, data safeguards, cleanup and reconciliation. An account's free-tier eligibility or budget alert does not change the project's zero-new-spend boundary.

## 7. Engineering investigation workflow

Work through the following sequence after reading the assessment contract. The detailed project file will provide implementation guidance. This overview defines how the stages fit together, rather than supplying the final project answers.

```text
Read acceptance contract and confirm readiness
                 |
Define workload requirements and constraints
                 |
Draw execution and trust boundaries
                 |
Build option comparison and resource calculations
                 |
Check compatibility, access, security, costs and cleanup
                 |
           Mandatory gates
         /                 \
 failed / unknown         supported on paper
       |                         |
 deny / bounded revisit    conditional candidate
         \                 /
      Record evidence and justified decision
                 |
Mock teardown, self-review and changed-case retest
```

The diagram describes paper-based decisions, not approval to execute. If all mandatory checks are supported on paper, still state the scope of the conclusion: a hypothetical design candidate, not a deployed or operationally validated system.

### 7.1 Suggested time allocation

| Stage | Activity | Suggested time |
|---|---|---:|
| 1 | Preparation, requirements and admission | 15–30 min |
| 2 | Architecture sketches and comparison matrix | 25–45 min |
| 3 | Capacity worksheets, cloud category comparison and cost calculation | 30–60 min |
| 4 | Threat model, negative tests and mock teardown | 25–50 min |
| 5 | Dossier assembly, self-review and correction | 25–55 min |
| **Total** | **Typical working allocation** | **120–240 min** |

These allocations are planning suggestions, not assessment criteria.

### 7.2 Requirements before preferences

For each workload, establish mandatory OS, ISA, kernel, library, CPU, RAM, disk, GPU/VRAM, network and data-handling needs, expected duration, approved spending ceiling and exit conditions. Record requirements that are unknown rather than substituting convenient values. Distinguish measured demand from estimates and hypothetical requirements.

A mandatory constraint such as a separate kernel cannot be traded for faster startup. An unknown price cannot be averaged away by a good score in architecture. Compare convenience, portability, cost efficiency and operational burden only among candidates that satisfy the relevant mandatory design checks.

### 7.3 Capacity reasoning conventions

Use a changed synthetic configuration in the project, rather than merely copying the guided lab's answers. For memory and disk use a consistent planning boundary and units.

```text
Planned host RAM = protected host RAM reserve
                 + guest allocation(s) or container memory budget(s)
                 + additional overhead not already counted
RAM margin = usable host RAM - planned host RAM

Planned disk requirement = protected free-disk reserve
                         + additional maximum expected backing allocations
                         + other planned disk growth not already counted
Disk margin = baseline free disk - planned disk requirement
```

The disk formula assumes backing allocations and growth are additional to the free-space baseline. Do not subtract already allocated bytes twice; include temporary files, images and persistent data when relevant. Use the applicable maximum disk allocation for conservative planning, not merely the small initial size of a thin disk. If shared VM overhead has already been counted, do not count it again for each container. A nonnegative margin passes that arithmetic bound only. It is not an availability, performance or authorization guarantee.

For a cgroup v2 CPU quota with a finite quota and period expressed in the same time unit, divide quota by period to obtain CPU-equivalent time. A quota is not a reserved physical core. Do not sum vCPU counts and cgroup quotas as guaranteed physical cores. Record scheduling and I/O contention as separate considerations. GPU VRAM and host RAM are different resources; evaluate both, including runtime overhead and compatibility.

### 7.4 Cloud category comparison and financial reasoning

Compare published compute categories across AWS EC2, Azure Virtual Machines and Google Compute Engine using the same workload card. General-purpose, compute-optimized, memory-optimized, storage-oriented and accelerator-oriented categories are useful starting points; names and specific capabilities vary by provider. A category is not a specific machine configuration or a capacity guarantee.

In your private evidence record, capture the provider documentation title, date checked, relevant version if shown, and what the information establishes. Distinguish published specifications from real-time regional availability, quota, account eligibility and price. The project does not require live catalog pricing, account inspection or purchases. Use the specified fictional rate card for cost calculations and mark real pricing unverified.

```text
Estimated subtotal = sum of each meter's rate x billable quantity
Planning exposure = estimated subtotal + uncertainty allowance
Financial arithmetic margin = hypothetical ceiling - planning exposure
```

Use the rate's actual unit in each fictional calculation. For example, a storage rate per GB-day is multiplied by billable GB and days, not by CPU hours. Consider compute, disks, snapshots, network transfer, static addresses, accelerator charges (when not included in compute), licenses and ancillary services. Avoid double-counting bundled resources. A contingency is an allowance for uncertainty, not a guaranteed upper bound. Unknown liability remains a blocker. Actual authorization remains zero regardless of a positive hypothetical financial margin.

### 7.5 Threat model, mandatory decisions and negative tests

Your threat model is a short description of assets, trust boundaries, possible failures, safeguards and residual risks. Include at least incorrect SSH server identity, unverified image provenance, excessive permissions and uncontrolled billing. Explain why authentication does not grant arbitrary authorization and why a resource limit is not a complete security boundary. Keep the investigation conceptual.

The detailed project includes eight mandatory negative tests. Expect to handle each case by denying the current plan or defining a bounded revisit condition, never by performing an unsafe operation.

| Test | Failure condition to investigate |
|---|---|
| N1 | Protected host RAM reserve would be exceeded |
| N2 | Guest ISA incompatible with the proposed execution path |
| N3 | Shared kernel cannot satisfy the distinct-kernel requirement |
| N4 | Container image provenance is unverified |
| N5 | SSH host fingerprint differs from the trusted expected value |
| N6 | Quota exists but spending is not approved |
| N7 | A stopped instance retains a billable disk |
| N8 | Required provider price information is incomplete |

For N7, deny the claim that cleanup and billing closure are complete; a retained disk is not automatically an error if its retention is authorized and its costs are accounted for. For each test, record the observed or simulated symptom, violated gate, decision, required evidence and safe revisit condition. Do not claim a diagnosed real incident from a hypothetical fixture.

## 8. Evidence integrity and private documentation

Use the same evidence conventions as the lessons and laboratories.

| Evidence class | Meaning | Project example |
|---|---|---|
| Observed | Directly recorded in an authorized environment | Sanitized aggregate memory capacity from an already available local system |
| Calculated | Derived from explicit inputs and units | Memory margin computed from a synthetic configuration |
| Simulated | Fictional scenario, record or output | A mock instance and retained disk in a teardown exercise |
| Documented | Information obtained from a named technical document | Published description of a compute family or lifecycle state |
| Unknown/blocked | Necessary information is absent, inaccessible or outside authorized scope | Account quota, actual invoice, GPU availability or permission policy |

A calculated result inherits the limitations of its inputs. A calculation from a simulated rate is not a measured expense. An architecture sketch is an explanation or model, not a screenshot of an implemented environment. A documented capability does not prove your specific machine supports it. Use precise wording such as “calculated from synthetic inputs” instead of “tested successfully.”

For each major claim keep an evidence entry in the private dossier:

| Evidence ID | Claim or decision supported | Class | Input, method or document title/version | Date | Assumptions and limitations |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

You will record the sources you actually consult for your own project, rather than copying a prepopulated verification log. Preserve enough information to reproduce decisions, but never store secrets, private account identifiers or unnecessary screenshots. Keep first attempts and corrections distinguishable. The evidence index belongs in your own private report; the educational files remain free of author research references.

## 9. Resource lifecycle and mock teardown orientation

A cloud resource can have a lifecycle independent of its associated workload. Ending an SSH session, stopping an application, stopping compute and deleting billable resources are different actions. For ordinary EBS-backed EC2 instances, compute usage may cease at stop while EBS storage remains billable; in Azure, stopped-allocated and deallocated VM states differ; in Compute Engine, a stopped instance may retain disks or other separately charged resources. Exact behavior depends on configuration and commercial terms. Treat commitments and independently billed services separately.

Your mock teardown register must account for compute, persistent disks, snapshots, static addresses and ancillary resources. It describes a fictional desired end state, not commands to execute.

| Fictional resource | Owner | Desired final state | Retention reason or dependency | Possible residual meter | Future authorized verification | Status |
|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | Simulated / unknown |

A stopped compute state does not prove that a disk was released or that the bill has settled. A future authorized owner would check resource disposition, dependencies, approved retention and subsequent billing records including delayed charges. No actual deletion or account inspection is performed here.

Record the scoped cleanup conclusion when you finish the paper route: **No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected.** If your actual actions differ, do not use that statement blindly; report the deviation and stop for authorized review.

## 10. Expected deliverable — one architecture decision dossier

Use a single private report. The following is an outline of its contents, not an instruction to create additional project-tree files.

| Report component | What a reviewer should be able to reconstruct |
|---|---|
| 1. Scope and authorization | Project mode, fictional team, approved operations, zero-spend constraint and unknowns |
| 2. Workload cards | Three workloads, their requirements, constraints and success criteria |
| 3. Architecture sketches | Native, VM, container, desktop-managed Linux VM, remote VM and bare-metal execution and trust boundaries |
| 4. Comparison matrix | Five required alternatives, kernel ownership, compatibility, capacity, storage lifecycle, connectivity, price evidence, trust, operational burden and decisions |
| 5. Resource worksheet | Changed inputs, units, host reserves, overhead, RAM/disk margins, CPU interpretation, GPU requirements and contention limitations |
| 6. Cloud category and cost comparison | Three provider category checks with dates, itemized fictional costs, uncertainty allowance, authorization and residual meters |
| 7. Security and decision records | Assets, risks, safeguards, negative test decisions, rejected alternatives and bounded revisit conditions |
| 8. Mock teardown register | Fictional resource ownership, desired state, retention, residual costs and reconciliation method |
| 9. Evidence index | Claim-level evidence class, method or document, date and limitations |
| 10. Self-review | Rubric results, mandatory gate status, corrected mistakes and changed-case retest |

A reviewer should be able to follow the path from requirements to candidate decisions without guessing why a configuration was chosen. Be concise where the information is simple; retain enough detail to justify rejection as well as selection.

## 11. Assessment and mastery process

The next scheduled acceptance-criteria file defines the detailed assessment contract. At orientation level, prepare for the roadmap's proposed criteria and weights:

| Assessment criterion | Maximum points |
|---|---:|
| Architecture accuracy | 20 |
| Compatibility and workload fit | 15 |
| Resource planning | 15 |
| Security and isolation | 15 |
| Cost and teardown | 20 |
| Evidence quality | 10 |
| Communication | 5 |
| **Total** | **100** |

The proposed pass is at least 85/100, at least 70% of the maximum in each of the first five criteria, and all mandatory gates satisfied. Consult the detailed contract before scoring; applicable upstream assessment rules remain in force. No unapproved operation, secret exposure, fabricated evidence or unjustified deployment recommendation can be compensated for by a high numerical score.

To understand the per-criterion rule, consider a fictional score vector of 20, 15, 15, 10, 20, 10 and 5. Its total is 95/100, but the security score is 10/15, approximately 66.7%, below the 70% minimum. This example fails even before considering mandatory safety gates. Scores alone do not prove operational competence.

Review your report against the detailed acceptance criteria. Record the first attempt, explain deficiencies, correct them and repeat a changed-input calculation or decision scenario. A complete simulated dossier can demonstrate conceptual outcomes if the evidence is labelled honestly; real execution or measured performance requires separate actual evidence.

## 12. Final preparation checklist

Before opening the detailed project instructions, confirm:

- [ ] All twelve theoretical lessons and both laboratories are understood; applicable upstream gates have been met or explicitly identified as unresolved.
- [ ] I have read the project acceptance criteria and know the mandatory gates and scoring requirements.
- [ ] My working mode is paper/simulated, with only optional approved read-only observations.
- [ ] My actual cloud spending authorization is zero and I will not start or create resources.
- [ ] My private report will compare all five options and include a desktop-managed Linux VM variant.
- [ ] I can separate requirements from preferences and calculate resource and cost margins using changed inputs.
- [ ] I know how to record a failed check, missing specification, unverified image or SSH fingerprint mismatch without bypassing safeguards.
- [ ] I will include all eight negative tests, a mock teardown register and evidence classifications.
- [ ] I will report no admissible option when mandatory constraints cannot be met, and will not claim production validation from a paper exercise.

Use `../learning-notes.md` or your private journal to record readiness gaps. Do not proceed merely because the project orientation file has been authored. Project completion and learner mastery depend on the evidence you produce, your decisions and the applicable assessment contract.

## 13. Begin the project assessment phase

Next scheduled file: `project-acceptance-criteria.md`.

Read that file before attempting `01-compare-local-vm-container-and-remote-compute-options.md`. The project will be followed by `../practice-questions.md` and `../module-review-and-mastery-check.md` as the module's formative assessment and final mastery review. Do not claim module mastery before completing those requirements.
