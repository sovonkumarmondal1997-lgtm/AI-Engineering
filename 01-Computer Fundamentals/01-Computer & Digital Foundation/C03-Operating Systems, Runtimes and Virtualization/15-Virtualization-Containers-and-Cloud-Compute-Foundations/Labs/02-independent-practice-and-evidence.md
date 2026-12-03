# Independent Laboratory — Compare Local VM, Container and Remote Compute Options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `Labs/02-independent-practice-and-evidence.md`

## 1. Purpose and learning outcomes

This laboratory tests whether you can make an engineering decision independently when the available computing environments, workload requirements and resource constraints change. Unlike the guided laboratory, the investigation begins without a worked decision. Your task is not to make every option work: it is to determine whether an option is admissible, explain why, and preserve evidence that another reviewer could check.

A technically plausible environment may still be incompatible, unaffordable, unauthorized or unsafe. A correct conclusion may therefore be that none of the available options can be used. Do not treat that conclusion as a failed laboratory if it follows from sound reasoning.

By completing this laboratory, you should be able to:

- Draw and explain the physical, guest-kernel, shared-kernel and remote-compute boundaries.
- Independently calculate conservative host memory and disk requirements, separating limits, allocations, estimates and measured use.
- Compare unchanged candidate configurations against a workload's application memory and kernel requirements.
- Identify missing compatibility information, unsafe image changes, SSH identity mismatches and incomplete pricing information.
- Compute a fictional remote-compute cost, add a contingency allowance and apply separate financial and authorization gates.
- Rehearse a resource lifecycle and cleanup plan without accessing cloud infrastructure.
- Record evidence, assumptions, rejected alternatives, uncertainties and corrections in a reproducible decision record.

**Suggested study duration:** 45–60 minutes, excluding remediation if needed. Do not rush a safety or reasoning check to meet the suggested duration.

## 2. Preparation and readiness

Complete `README.md` in this directory and `01-compare-local-vm-container-and-remote-compute-options-guided-lab.md` before beginning. Here, `README.md` refers to the laboratory orientation, not the module-level README.

Recall the following from the twelve theoretical lessons. You do not need to rewrite all twelve lesson summaries.

| Lesson | Knowledge needed for independent practice |
|---|---|
| 01 | Physical host, guest OS and virtual hardware |
| 02 | Hypervisor and hardware-assisted execution |
| 03 | vCPU, guest memory, backing disk, vNIC and resource headroom |
| 04 | ISA compatibility, virtualization and emulation |
| 05 | Full VM versus ordinary Linux container |
| 06 | Namespace visibility versus cgroup resource controls |
| 07 | Image identity, mutable tags, writable layers and persistent volumes |
| 08 | Execution-host kernel, WSL 2 and managed desktop VM boundaries |
| 09 | Remote instance specifications, region, quota and capacity |
| 10 | Bare metal, virtualization and tenancy as distinct properties |
| 11 | SSH server identity, client authentication and authorization |
| 12 | Itemized billing, contingency, spending approval and residual charges |

### 2.1 Materials

Use paper or an existing plain-text editor in your private learning workspace and a calculator. The supplied cards in this document are sufficient to complete the required investigation. No new installation, cloud account, image, key pair or network connection is needed. You may consult your earlier lesson notes after completing the first attempt; record when you needed help.

### 2.2 Choose your route

**Core route (recommended):** use the supplied synthetic cards exclusively. Draw architectures, calculate quantities, record decisions and rehearse cleanup on paper.

**Optional local observation:** if an already running, explicitly authorized environment is available, you may reuse a sanitized aggregate specification or approved observation from the guided lab. You do not need to collect any new live output. Never substitute a real host's values for the synthetic host in this assessment. Record optional observations separately. Windows, Linux and macOS have different system-reporting tools; a Linux report inside a VM, WSL or container may describe that environment rather than physical host capacity. If provenance or scope is uncertain, omit the observation and mark it blocked.

The core route assesses conceptual and decision-making competence, not live hypervisor, container, SSH or cloud administration skills.

## 3. Mandatory safety admission

Before starting, copy this checklist into your private learning notes and confirm each applicable condition.

- [ ] I will use only synthetic data and authorized learning materials.
- [ ] Actual authorization for new cloud expenditure is **0 CU**. CU means fictional currency units; no rate in this lab is a real provider quote.
- [ ] I will not create, resize, start, stop or delete an actual VM, container, disk, snapshot or cloud resource for this exercise.
- [ ] I will not install packages, download images, enable virtualization, modify BIOS/UEFI, change WSL versions, alter firewall settings, configure cgroups or request administrator/root access.
- [ ] I will not connect to a remote system, generate SSH keys, change trust records, disable host verification, open ports or inspect any credentials.
- [ ] I will not query Docker daemons or contexts, mount host directories or sockets, expose services, run untrusted software or perform stress tests.
- [ ] I will not inspect employer-managed or unrelated systems, files, accounts or logs.
- [ ] I will label synthetic inputs, calculations and mock actions accurately and avoid recording identifying information.
- [ ] I will stop if authorization, resource scope or environment identity is uncertain.

The scenario's hypothetical ceiling of 18 CU is an input to a mathematical comparison only. It grants no real spending permission. An optional live exercise in a future module would require separate explicit authorization, resource and cost limits, verified compatibility, approved data and an independently checked cleanup plan.

If a real environment requests elevated privileges or an account sign-in, cancel the activity and continue using the supplied cards. Do not resolve a blocked exercise by bypassing safeguards.

## 4. Independent investigation inputs

Do not consult the answer guide in Section 10 until your first attempt is complete. The guided lab used different inputs: do not copy its numerical conclusions.

### 4.1 Synthetic host H

| Attribute | Supplied value |
|---|---|
| Usable physical memory for the planning exercise | 12 GiB |
| Free disk space at the beginning of the exercise | 50 GiB |
| Protected host RAM reserve | 6 GiB |
| Protected free-disk reserve | 20 GiB |
| CPU architecture and logical CPU count | Not supplied |
| Hypervisor support, configuration and permissions | Not supplied |
| GPU/VRAM and available network capacity | Not supplied |
| Real cloud spending authorization | 0 CU |

The host RAM reserve represents the amount to protect for host needs; it is not additional physical memory. The disk reserve protects free space on the assumed relevant backing filesystem. The numbers are planning inputs, not observed system metrics. Do not infer a processor architecture, available accelerator or hypervisor capability from memory capacity.

### 4.2 Candidate A — local full VM

| Attribute | Supplied value |
|---|---|
| Guest RAM | 5 GiB |
| Additional host-side planning overhead | 2 GiB |
| Maximum backing disk requirement | 25 GiB |
| Kernel boundary | Separate guest kernel in a full VM |
| Guest OS/ISA, vCPU count, actual workload performance | Not supplied |

The overhead is a fictional conservative planning allowance, not a universal hypervisor overhead. The guest allocation must accommodate its operating system and applications. Five GiB of guest RAM does not establish that five GiB is available to the application.

### 4.3 Candidate B — local ordinary Linux container

| Attribute | Supplied value |
|---|---|
| Application memory limit | 1 GiB |
| Additional planning overhead | 1 GiB |
| Planned disk requirement | 4 GiB |
| Execution environment | Existing compatible trusted native Linux engine (scenario assumption) |
| Kernel boundary | Shared Linux execution-host kernel |
| CPU quota and measured usage | Not supplied |

The application memory limit is a scenario upper bound, not a guaranteed dedicated allocation or a measurement. The native engine assumption avoids introducing an extra desktop VM in this particular card. It does not authorize inspection or execution of any actual engine.

### 4.4 Candidate C — remote compute

| Meter or input | Supplied fictional value |
|---|---|
| Compute rate | 4 CU/hour |
| Planned compute duration | 3 hours |
| Storage | 2 CU total |
| Network | 1.5 CU total |
| Ancillary charges | 1 CU total |
| Contingency | 20% of itemized subtotal |
| Hypothetical spending ceiling | 18 CU |
| Actual spending authorization | 0 CU |
| Instance type, RAM, OS, ISA, kernel boundary, region, quota and capacity | Not supplied |

For this card, storage, network and ancillary values are already totals; do not multiply them by duration. The remote location does not establish whether the execution environment is bare metal, a full VM or a container. Do not invent an instance type or assume the workload can execute merely because the candidate is remote.

### 4.5 Workload W — separate-kernel application

The workload requires:

- At least **2 GiB of application memory** (not merely total machine RAM).
- A **separate guest kernel**; an ordinary shared-kernel container does not satisfy this requirement.

All other workload requirements are unknown unless a later scenario explicitly supplies them. Do not resize A or B, reduce the protected reserves, replace an image, change architecture, increase spending or purchase additional resources. Evaluate the given candidates as they are.

### 4.6 Failure cards

Evaluate these as independent counterfactual scenarios, not as additional facts about every baseline candidate. Labels and identifiers are fictional.

| ID | New scenario |
|---|---|
| F1 | A target software artifact requires a foreign ISA relative to the intended native execution path. No suitable translation or emulation support has been verified. |
| F2 | An approved image tag now points to different content than the previously approved digest. No new provenance or approval evidence is supplied. |
| F3 | Expected server fingerprint is `SHA256:DEMO-A`; offered fingerprint is `SHA256:DEMO-B`. Both are non-real placeholders. |
| F4 | A required remote storage or network price is missing, but the compute rate is available. |
| F5 | A fictional remote instance is stopped, yet its persistent disk unexpectedly remains allocated. |

## 5. Task A — Architecture and compatibility investigation

**Suggested time:** 8–10 minutes.

Create three labelled sketches before performing resource calculations.

### A1. Draw candidate A

Include the application, guest OS/kernel, virtual CPU, guest RAM, virtual disk, virtual NIC, virtualization layer, host-side components and physical hardware. Show where a guest filesystem read reaches its backing storage. If your chosen abstract hypervisor diagram contains a host OS, label its role; do not imply all hypervisors have the same structure.

### A2. Draw candidate B

Include an application process, image-derived user space, namespace views, resource controls, Linux execution-host kernel and physical hardware. Draw the writable layer and a separate persistent storage area as conceptual possibilities, not actual mounts. Mark which kernel handles the application's system calls.

### A3. Draw candidate C

Include a local client, authorized network path, remote execution environment, provider infrastructure, resource lifecycle control plane and billing meters. Use a question mark for the remote kernel architecture or draw a clearly labelled conditional full-VM alternative. Do not assume an SSH connection is authorized or an instance actually exists.

### A4. Compare the boundaries

Fill in this worksheet in your own notes.

| Question | Candidate A | Candidate B | Candidate C |
|---|---|---|---|
| Which kernel handles application system calls? | | | |
| Separate guest kernel confirmed? | | | |
| Where is workload memory accounted for? | | | |
| What provides underlying storage? | | | |
| What compatibility facts remain missing? | | | |
| Which trust or authorization boundary must be checked? | | | |

Explain why local versus remote and virtualized versus containerized are separate axes. A remote VM may itself run containers; that does not make the containers' kernels independent of the VM's Linux kernel.

## 6. Task B — Independent resource and cost worksheet

**Suggested time:** 10–12 minutes.

Use the following formula prompts if needed. They intentionally omit numerical substitutions.

```text
Planned host memory = host reserve + candidate memory + additional overhead
Memory margin = host usable RAM - planned host memory

Planned disk requirement = protected disk reserve + candidate disk requirement
Disk margin = initial free disk - planned disk requirement

Compute subtotal = compute rate × planned duration
Itemized estimate = compute subtotal + storage + network + ancillary
Contingency allowance = itemized estimate × contingency fraction
Planning exposure = itemized estimate + contingency allowance
Ceiling margin = hypothetical ceiling - planning exposure
```

These formulas apply to the supplied simplified planning model. They do not describe every hypervisor's actual memory behavior or every provider's invoice formula.

### B1. Calculate host admission

For A and B, show substituted values, units, result, margin and pass/fail. A negative margin fails the relevant bound. Calculate candidates separately, not simultaneously. Do not use a thin disk's initial footprint in place of the supplied maximum backing requirement.

| Calculation | A — local VM | B — local container |
|---|---|---|
| Total planned RAM (GiB) | | |
| RAM margin (GiB) | | |
| Memory admission | | |
| Total planned disk including reserve (GiB) | | |
| Disk margin (GiB) | | |
| Disk admission | | |
| Overall host arithmetic admission | | |
| Application memory fit | | |
| Separate guest kernel fit | | |

Do not count the container's additional host-side overhead as memory that the application may consume above its limit. Do not assume the VM's guest allocation is entirely usable by the application. For C, local host allocation calculations are not directly applicable to remote compute capacity; local client overhead and remote resource specifications are separate issues.

### B2. Calculate candidate C's planning exposure

| Cost item | Formula or input | Result (CU) |
|---|---|---:|
| Compute subtotal | | |
| Storage | | |
| Network | | |
| Ancillary | | |
| Itemized estimate | | |
| Contingency allowance | | |
| Planning exposure | | |
| Hypothetical ceiling | | |
| Ceiling margin | | |
| Actual spending authorization | | |

Answer separately: does C pass the hypothetical arithmetic ceiling? Is actual expenditure authorized? Are prices, capacity, quota, compatibility and resource lifecycle verified? Does the contingency guarantee a maximum possible invoice?

### B3. Identify what the calculation cannot establish

Record at least four missing facts across the three candidates. Include CPU/ISA compatibility, an application-level memory estimate, actual resource contention and remote resource specifications or price completeness. For each fact, write what evidence would resolve it in a future approved investigation. Do not collect that evidence by changing a system or connecting to a remote account.

## 7. Task C — Workload selection and negative tests

**Suggested time:** 10–12 minutes.

### C1. Apply mandatory gates before preferences

Mark each applicable gate as `Pass (scenario)`, `Fail`, `Unknown/blocked` or `Not applicable`, with an explanation. A scenario pass is not live validation. Do not assign a numeric preference score to override a failed mandatory gate.

| Gate | A | B | C |
|---|---|---|---|
| Host arithmetic (where applicable) | | | |
| 2 GiB application-memory requirement | | | |
| Separate guest kernel | | | |
| ISA/OS and dependency compatibility | | | |
| Trust and access requirements | | | |
| Financial admission (where applicable) | | | |
| Authorization to execute in this lab | | | |
| Final disposition | | | |

Write a one-paragraph architecture decision: identify the most relevant architecture for W, whether any unchanged candidate actually meets all requirements, the decisive blockers, and the evidence or changed requirements that would be needed in a separately authorized future evaluation. Do not recommend an unapproved deployment or alter these cards.

### C2. Investigate five failure cards

For each F1–F5, write the symptom or supplied fact, an interpretation, what it does **not** prove, the safe decision, and the evidence needed before revisiting it.

| Failure | Supplied fact | Interpretation / uncertainty | Safe disposition | Evidence needed later |
|---|---|---|---|---|
| F1 — Foreign ISA | | | | |
| F2 — Changed image tag | | | | |
| F3 — SSH mismatch | | | | |
| F4 — Missing price | | | | |
| F5 — Retained disk | | | | |

Explicitly explain the distinction between a digest and publisher trust, a host fingerprint and user authentication, and a stopped compute instance and released billable resources. For the fingerprint case, draw the two independent SSH identity checks, labelling the expected fingerprint source as a hypothetical trusted owner channel. Do not connect to any address or alter a known-host record.

Select at least two denied cases and write a concise rejection record for each. Include the mandatory requirement, supporting evidence, reason for denial, safe action and revisit condition. F5 may be a failed cleanup gate rather than a new deployment request; do not mark teardown complete merely because compute stopped.

## 8. Task D — Mock teardown and reconciliation

**Suggested time:** 5–8 minutes.

Construct a fictional resource ledger for C. Imagine that a separately authorized team had created resources in a different hypothetical exercise. In this lab, none of them exist. The ledger is a rehearsal, not an instruction to delete real resources.

| Fictional resource | Owner/approval to verify | Intended final state | Possible residual meter | How a future authorized owner would verify |
|---|---|---|---|---|
| Compute instance | | | | |
| Persistent boot/data disk | | | | |
| Snapshot or backup | | | | |
| Reserved/static external address | | | | |
| Ancillary service or license | | | | |

For a real teardown, provider behavior varies: an ordinary stopped EBS-backed EC2 instance may retain chargeable EBS volumes; Azure distinguishes allocated stop from deallocation; Compute Engine can retain disks and external addresses after stopping. None of these statements establishes that an individual resource is safe to delete. Ownership, dependencies, retention obligations and authorization must be checked first. The purpose here is to identify those checks on paper.

Record the expected cleanup sequence in words, including preservation of required data, authorization, independent resource inventory, state verification, delayed billing reconciliation and escalation of unexpected charges. Do not write or run deletion commands. If retention is necessary, record a justified owner, approved duration and residual expense rather than pretending the resource was removed.

Answer: if the fictional bill initially shows zero after compute is stopped, is the cost investigation closed? What would be needed to reconcile late usage records, storage meters, credits or commitment charges? A budget notification is not evidence that the service stopped.

## 9. Task E — Evidence package and first-attempt submission

**Suggested time:** 5–8 minutes.

### 9.1 Classify evidence

| Class | Meaning in this laboratory |
|---|---|
| Observed | Directly recorded in an authorized existing environment; optional and kept separate |
| Calculated | Derived from explicit inputs and formulas; specify whether inputs are synthetic |
| Simulated | Fictional cards, events, diagrams of proposed environments and mock cleanup |
| Documented | Technical or provider information from documentation; record title/version/date in private notes when used |
| Unknown/blocked | Missing, unsafe to obtain or not independently confirmed |

Expected outputs or predicted behavior are not observations. A calculation from synthetic inputs is a calculated result with synthetic provenance, not a measured resource allocation. Do not place private hostnames, IP addresses, account identifiers, user names, keys, tokens or private screenshots in your report.

### 9.2 Required deliverables

Keep the following in your private journal or one private evidence dossier. These are report sections, not additions to the original curriculum tree.

- [ ] Completed architecture comparison and three sketches.
- [ ] Completed local-resource and remote-cost worksheets with substituted values, units and margins.
- [ ] Mandatory-gate matrix and one-paragraph selection decision.
- [ ] All five failure-card analyses and at least two detailed rejection records.
- [ ] Mock teardown ledger and billing reconciliation explanation.
- [ ] Assumptions, unknowns, evidence classes and any blocked optional observations.
- [ ] First-attempt record, corrected attempt if necessary and changed-case retest.
- [ ] Confirmation of no new resources or cloud expenditure through this exercise.

Use an evidence index such as:

| Evidence ID | Task | Input provenance/class | Output class | Result or location in private notes | Limitation |
|---|---|---|---|---|---|
| E01 | A | | | | |
| E02 | B1 | | | | |
| E03 | B2 | | | | |
| E04 | C | | | | |
| E05 | D | | | | |
| E06 | Retest | | | | |

Record your initial decision and its reasoning before consulting Section 10. If you need to make a correction, preserve the first attempt privately; do not overwrite evidence to imply that you answered correctly the first time.

---

## 10. Answer guide — open only after completing the first attempt

<details>
<summary>Reveal worked answers and review guidance</summary>

### 10.1 Architecture sketches and boundary checks

These sketches are simplified reference models. Compare their responsibilities and arrows with yours, rather than requiring identical formatting.

```text
A: Local full VM
+----------------------------------------+
| Guest application                      |
| Guest OS / guest kernel                |
| vCPU | guest RAM | virtual disk | vNIC |
+---------------------+------------------+
                      |
  Virtualization layer + host-side device/management components
                      |
     Physical CPU | physical RAM | SSD | NIC
```

A guest disk read travels through the guest filesystem and virtual storage interface to host-side backing storage. Guest virtual memory and configured guest RAM are not synonyms. Actual implementation paths differ.

```text
B: Ordinary Linux container on native Linux
+---------------------------------------------+
| App process + image-derived user-space files |
| Namespace views and cgroup resource controls |
| Container-specific writable layer            |
+---------------------+-----------------------+
                      | system calls
               Shared Linux kernel
                      |
               Physical hardware

 Independent persistent storage (conceptual):
    application path -> approved mounted volume -> backing storage
```

The kernel manages processes, memory, files and device access. Namespaces affect selected resource views; cgroups account for or constrain resource consumption. A separate process view does not create a separate kernel. A volume has a lifecycle distinct from the container writable layer; removal of the latter may lose files stored only there. No actual mount exists here.

```text
C: Remote compute (architecture not specified)
  Local client -- hypothetical authorized network path --> remote workload
                                                         |
                                            Execution OS/kernel: unknown
                                                         |
                                               Provider compute hardware

  Authorized control plane --> resource lifecycle (separate from SSH session)
  Resource usage meters -----> cost reporting and reconciliation
```

If C is later confirmed to be a full VM, draw a guest kernel and virtual hardware over provider virtualization. If it is an ordinary container, draw its shared execution-host kernel. Do not treat the conditional diagram as a verified specification of C.

### 10.2 Worked local resource admission

**A — VM**

```text
Planned RAM = 6 + 5 + 2 = 13 GiB
RAM margin  = 12 - 13 = -1 GiB
13 > 12: memory admission FAILS

Planned disk = 20 + 25 = 45 GiB
Disk margin  = 50 - 45 = 5 GiB
45 <= 50: disk admission PASSES
```

Overall host arithmetic fails because memory exceeds the protected planning bound by 1 GiB. A has the correct separate-kernel architectural category, but guest RAM must also cover the guest OS and other demand; the application memory fit is not established by the 5 GiB allocation alone. Do not resize A or reduce reserves.

**B — container**

```text
Planned RAM = 6 + 1 + 1 = 8 GiB
RAM margin  = 12 - 8 = 4 GiB
8 <= 12: memory admission PASSES

Planned disk = 20 + 4 = 24 GiB
Disk margin  = 50 - 24 = 26 GiB
24 <= 50: disk admission PASSES

Application limit = 1 GiB; required = 2 GiB
1 < 2: application-memory requirement FAILS
Shared execution-host kernel: separate guest kernel requirement FAILS
```

Both host arithmetic bounds pass, but neither workload gate passes. Additional overhead is not extra application memory. A cgroup or namespace change cannot make an ordinary native Linux container boot a separate guest kernel.

| Check | A | B |
|---|---:|---:|
| Total planned RAM | 13 GiB | 8 GiB |
| RAM margin | -1 GiB | 4 GiB |
| Total planned disk including reserve | 45 GiB | 24 GiB |
| Disk margin | 5 GiB | 26 GiB |
| Host arithmetic | Fail | Pass |
| Separate kernel | Fits in principle | Fail |
| Application memory | Unknown | Fail |

These results are calculated from the supplied synthetic cards. They do not measure actual memory or disk use. CPU, I/O and concurrency suitability are unverified.

### 10.3 Worked remote financial admission

```text
Compute subtotal    = 4 CU/hour × 3 hours = 12 CU
Storage             = 2 CU
Network             = 1.5 CU
Ancillary           = 1 CU
Itemized estimate   = 12 + 2 + 1.5 + 1 = 16.5 CU
Contingency         = 16.5 × 0.20 = 3.3 CU
Planning exposure   = 16.5 + 3.3 = 19.8 CU
Ceiling margin      = 18 - 19.8 = -1.8 CU
```

C exceeds the hypothetical ceiling by 1.8 CU even though the subtotal alone fits. Reject financial admission. The real spending authorization remains zero, which independently prohibits provisioning. An estimate with a contingency is not an enforceable upper bound on charges. C's guest kernel, application RAM, capacity, price validity and compatibility are unknown.

### 10.4 Selection decision

A full VM is the architectural category that provides a separate guest kernel. However, A fails its host-memory bound and its application-level memory availability is not established. B passes local arithmetic but cannot provide either the required application memory or separate kernel. C has insufficient specifications and exceeds the hypothetical ceiling; actual cloud spending authorization is zero. Therefore **no viable executable candidate exists under the given inputs**. A future, separately authorized evaluation could reconsider resource capacity or a suitable remote full VM after compatibility, prices, access, costs and workload memory are verified. This does not authorize changing any current configuration.

### 10.5 Failure scenario guide

| ID | Correct reasoning and safe decision |
|---|---|
| F1 | Foreign ISA blocks an assumed native execution path. A suitable emulator or compatible artifact may exist, but no support is established here. Deny the current path; obtain trusted OS/ISA and runtime specifications in a later approved review. Do not run the binary to find out. |
| F2 | The tag now identifies different content; a tag is not a stable content identifier. A digest can identify bytes but not independently establish publisher trust. Deny use of changed content until the approved artifact, provenance, compatibility and authorization are rechecked. |
| F3 | The offered host key fingerprint differs from the independently expected one. A legitimate key rotation or an incorrect host is possible; neither is established. Stop and contact the authorized owner through a trusted independent channel. Never accept blindly, bypass host verification or remove trust records as a shortcut. User credentials do not resolve server identity. |
| F4 | The complete financial exposure cannot be established from the available rate information. Do not assume missing charges are zero or rely on a quota/budget alert. Deny the plan until the relevant provider rates, duration, units and all meters are checked under authorized scope. |
| F5 | A persistent disk can have its own lifecycle and charge meter. Stopped compute does not prove disk release or final billing closure. Mark cleanup incomplete; a future authorized owner verifies dependencies, retention and state, then reconciles charges. Do not delete any actual resource. |

Example rejection record: F3 fails the server identity gate because the synthetic fingerprints differ. No network connection or change is authorized. The revisit condition is independent verification by the responsible owner of the correct target and its host identity. The example does not claim an attack occurred.

### 10.6 Mock ledger guide

| Resource | Example desired disposition in a future authorized scenario | Residual exposure / verification |
|---|---|---|
| Compute | End unneeded allocation using provider-specific approved lifecycle procedure | Verify correct terminal/deallocated state and independent commitments |
| Disk | Retain only with approved purpose or release after dependencies/backup are checked | Verify allocation and storage meter; stopped compute alone is insufficient |
| Snapshot | Retain under approved retention schedule or release when eligible | Verify retention expiry, dependencies and billed storage |
| Static address | Release if unneeded and approved | Verify allocation and address billing status |
| Ancillary service/license | Cancel or retain under separately confirmed terms | Verify ongoing service, license and commitment charges |

All owner fields should indicate fictional ownership or unknown requiring confirmation. If an initial bill shows zero, it does not establish that all meters have settled. Review the appropriate usage window and final billing records, including later-arriving items and retained resources, through authorized channels in a real investigation.

For this paper exercise, the correct cleanup record is: **No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected.** This statement is scoped to the exercise and is not an audit of any account.

</details>

## 11. Correction and changed-case retest

After reviewing the answer guide, identify each incorrect calculation, unsafe assumption, missing boundary or unsupported claim. Record the original answer, the correction, the reason and the evidence class. A failed mandatory safety decision cannot be offset by correct arithmetic.

### Retest fixture (additional synthetic practice)

The retest is a separate paper-only scenario; it does not change the original cards or authorize resizing. A different fictional host has 14 GiB RAM, 46 GiB free disk, a 7 GiB RAM reserve and a 22 GiB disk reserve. A hypothetical full VM has 4 GiB guest RAM, 1 GiB overhead and 25 GiB maximum disk. A hypothetical remote plan has 3 CU/hour for 4 hours, 3 CU storage, 1 CU network, 2 CU ancillary, 15% contingency and a paper ceiling of 20 CU. Actual spending authorization remains zero.

Compute both local margins, the remote subtotal and exposure, and determine which gates fail. State whether a budget alert can overcome the failed financial gate. Explain why a digest match and a matching server fingerprint still do not automatically grant user authorization.

<details>
<summary>Reveal retest answer after solving</summary>

- Local RAM: 7 + 4 + 1 = 12 GiB; margin 14 − 12 = 2 GiB; passes memory arithmetic.
- Local disk: 22 + 25 = 47 GiB; margin 46 − 47 = −1 GiB; fails disk arithmetic; reject the given VM configuration.
- Remote subtotal: 3 × 4 + 3 + 1 + 2 = 18 CU; contingency 18 × 0.15 = 2.7 CU; exposure 20.7 CU, exceeding the hypothetical ceiling by 0.7 CU. Reject; actual authorization is independently zero.
- A budget alert cannot grant authority or guarantee spending enforcement. A digest identifies content, a verified fingerprint establishes the expected server identity under the applicable trust process, and the user still needs separate authentication and permission for the intended operations.

</details>

If a Markdown viewer does not support collapsible sections, cover or skip the answer portions until your attempts are recorded. If the retest is incorrect, change the synthetic values again, recompute, and explain the mechanism without notes before claiming mastery.

## 12. Laboratory completion and mastery gate

Use this checklist to determine whether you are ready for the project phase. A proposed pass requires every mandatory item below, not an average score. The checklist assesses the evidence you produce, not merely your reading of this file.

| Mandatory requirement | Evidence to inspect | Your status |
|---|---|---|
| Architectural accuracy | Three corrected sketches; kernel boundaries and unknown C specifications correctly identified | |
| Local resource reasoning | Both RAM and disk results and margins correct, reserves protected | |
| Workload fit | B rejected for both application-memory and kernel constraints; A's guest allocation not confused with guaranteed app RAM | |
| Financial reasoning | Correct 16.5 CU estimate, 3.3 CU contingency and 19.8 CU exposure; denied at 18 CU and real authorization zero | |
| Failure handling | All five failure scenarios correctly handled, including at least two denial records | |
| Evidence integrity | Synthetic, calculated, observed, documented and blocked information distinguished | |
| Cleanup reasoning | Complete mock ledger; no premature billing closure or destructive action | |
| Correction and retest | Errors explained and changed-case retest passed | |
| Safety admission | No unauthorized access, configuration changes, secrets or cloud expenditure | |

Use `Passed`, `Needs correction`, or `Blocked` in the final column. Missing optional live observations may be marked deferred without failing conceptual practice, provided you explicitly state that operational capability has not been demonstrated. Do not claim a live skill was verified on paper. Any actual safety breach or unresolved mandatory reasoning error prevents project admission. Follow the applicable upstream curriculum completion gate if it imposes additional requirements.

Record your study date, first-attempt result, corrections, retest result, unresolved facts and next study action in `../learning-notes.md` or your private journal. Do not proceed based solely on completion of the guided laboratory or this file's authoring status.

## 13. Transition to the project phase

The guided and independent laboratories prepare you to create an integrated, reproducible architecture decision dossier. The project will require a broader comparison of local and remote execution environments, justified decisions, risk and cost admission, evidence classification and a mock teardown plan. It remains paper-first and zero-new-spend unless a separately authorized exercise explicitly states otherwise.

Next scheduled file: `../Projects/README.md` (project orientation).
