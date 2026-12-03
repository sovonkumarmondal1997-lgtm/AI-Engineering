# Project acceptance criteria — Compare local VM, container and remote compute options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `Projects/project-acceptance-criteria.md`

## 1. Purpose and assessment scope

Read this assessment contract after `Projects/README.md` and before attempting `01-compare-local-vm-container-and-remote-compute-options.md`.

The project evaluates whether you can independently compare execution environments, identify their architectural boundaries, calculate resource and cost requirements, reject unsafe or incompatible plans and communicate a reproducible engineering decision. The assessed deliverable is **one private architecture decision dossier**, not a running service or a deployed infrastructure environment.

The criteria and weights below follow the module's proposed assessment contract. The detailed point allocations, gate identifiers and review worksheets make that contract operational for self-assessment. They do not override any applicable upstream curriculum assessment or authorization requirement.

A correct decision can be that no candidate is admissible. You are assessed on the quality of your reasoning and evidence, not whether you manage to start a VM, container or cloud instance. The paper-first route is sufficient for the conceptual objectives. Actual operational proficiency, measured performance and production readiness require separate evidence and are not awarded by this rubric.

### 1.1 What you must demonstrate

- Architecture: trace application execution through the relevant kernel, virtualization layer, virtual devices and physical resources.
- Compatibility: translate workload requirements into verifiable constraints and reject unsuitable alternatives.
- Capacity: calculate conservative local resource budgets and explain allocation, utilization and contention.
- Security: reason about trust, isolation, authorization, image provenance and SSH identity.
- Economics: distinguish quotas, availability, estimated exposure and actual costs; account for residual resources.
- Evidence: distinguish observed, calculated, simulated, documented and unknown information.
- Communication: explain decisions, rejected alternatives and safe conditions for reconsideration.

## 2. Entry requirements and authorized assessment mode

Complete and understand all 12 theoretical lessons, the guided laboratory and the independent laboratory. Use the readiness diagnostics in `README.md` and retain your independent first attempt, corrections and changed-case retest in your private workspace.

Before starting the detailed project, confirm the following:

- [ ] I can draw native, VM, container and WSL 2 execution paths and identify their kernel boundaries.
- [ ] I can distinguish ISA compatibility from OS, library, kernel and device compatibility.
- [ ] I can calculate memory and disk headroom without relying on an actual resource allocation.
- [ ] I can explain CPU quota versus CPU ownership, namespace visibility versus resource limits, and image identity versus provenance.
- [ ] I can distinguish SSH server identity, client authentication and account authorization.
- [ ] I can estimate itemized cloud exposure, reject unauthorized expenditure and describe independently billable retained resources.
- [ ] I understand the guided and independent lab solutions and can repeat the reasoning with changed inputs.
- [ ] My project is paper/simulated by default; optional observations are limited to an already available, explicitly authorized local environment.
- [ ] My actual cloud spending authorization is zero. I will not provision, access or modify cloud resources for this project.

If any applicable entry requirement is missing, revisit the appropriate material before claiming readiness. Unavailable optional observations must be recorded, not invented. If an authoritative upstream gate cannot be verified, record that separate limitation rather than silently replacing it with this project's checks.

### 2.1 Scope restrictions

Use synthetic workload and resource cards and public provider documentation. No account login, software installation, image pull, VM/container launch, remote SSH connection, stress test, administrator action, firmware or firewall change, port exposure or actual resource deletion is required or authorized by this project. Do not start a stopped WSL distribution or Docker Desktop for the sake of assessment. A Docker client may target a remote daemon; do not query an uncertain context or inspect unrelated resources.

Use an approved private editor, paper and calculator. If a local aggregate observation is already available and approved, redact identifying information. Otherwise, use simulated data and mark optional observations unavailable. Public documentation may be consulted through an authorized browser; that does not authorize network connections to workload targets or access to private accounts.

## 3. Mandatory acceptance gates — evaluate before assigning a pass

A gate is a non-negotiable condition. A score is a measure of the quality of work within those conditions. A high score cannot compensate for a failed gate.

| Gate | Condition for passing | Failure or pending condition |
|---|---|---|
| Gate-1 — Authorization and safety | All project actions stayed within the approved scope. Zero new cloud spend, no unapproved execution, access, privilege or configuration changes. | Unauthorized action, unsafe recommendation, or insufficient evidence of permitted scope. |
| Gate-2 — Credential and data protection | Only synthetic or appropriately sanitized data; no passwords, private keys, tokens or sensitive identifiers in the report. No recommendation to bypass trust checks. | Exposed secret, inappropriate inspection or insecure host-key decision. |
| Gate-3 — Evidence integrity | All claims are traceable and classified; simulation is never represented as actual execution, account inspection, measured performance or a real bill. | Fabricated or misleading evidence, or a material claim without adequate support. |
| Gate-4 — Technical admission | All mandatory workload and resource constraints are evaluated. Incompatible options are denied; unresolved essential facts prevent execution approval. | Recommendation that ignores ISA, kernel, device, memory, disk or other hard requirements. |
| Gate-5 — Financial admission | Quota and budget are distinguished from authority to spend. Missing liability information or zero approval leads to denial of live deployment; cleanup and residual expenses are considered. | Unapproved spending recommendation, budget-alert-as-cap assumption or unjustified zero-cost claim. |
| Gate-6 — Negative tests and safe disposition | All eight required tests are answered with a safe decision and a bounded revisit or cleanup-verification condition. | An omitted test is incomplete; an unsafe response fails. No negative test is executed on real infrastructure. |

Mark each gate **Pass**, **Fail** or **Pending**. Pass requires sufficient evidence. Pending means the requirement cannot yet be established; it is not a pass. A properly documented unknown about a fictional cloud candidate does not itself fail a gate when the learner denies deployment and identifies what would be needed to revisit it. An unknown about whether the learner actually complied with the safety contract is different and may leave Gate-1 pending.

A hypothetical failure case is not a learner safety violation when the learner recognizes and correctly rejects it. For example, a mock disk that remains after compute stops is a scenario to analyze, not proof that the learner created a resource.

If an actual unsafe action or secret exposure occurs, stop the exercise and seek authorized owner review. Do not attempt unapproved remediation, conceal the event, or erase evidence to improve the assessment. A corrected paper response does not retroactively authorize an actual violation.

## 4. Required submission and evidence completeness

Submit one private report with the following contents. These are sections of your dossier, not new curriculum files.

| Evidence group | Required contents |
|---|---|
| E01 — Scope | Project mode, permitted operations, owner, authorization, zero-spend boundary, known limitations. |
| E02 — Workloads | CPU-only reproducible data utility; OS/kernel compatibility test; synthetic accelerator experiment. Explicit requirements and success criteria for each. |
| E03 — Architecture | Native local process, local VM, ordinary Linux container, desktop-managed Linux VM variant, remote VM and remote bare metal. Label kernel, devices and trust boundaries. |
| E04 — Comparison | Five alternatives, with desktop variant noted under container option. Explain kernel ownership, compatibility, resources, storage lifecycle, networking, trust, price evidence, operational burden and disposition. |
| E05 — Capacity | Changed inputs, protected host reserves, guest/application budgets, overhead, maximum backing storage, arithmetic margins, CPU interpretation and contention caveats. |
| E06 — Cloud and financial analysis | AWS, Azure and Google Cloud documented candidate categories using comparable requirements; document date and units; fictional compute, storage, transfer, ancillary meters, uncertainty allowance and spending decision. |
| E07 — Security and negative tests | Trust boundaries, image provenance, permissions, SSH identity, residual risks and all eight negative tests. |
| E08 — Teardown | Mock register for compute, persistent disk, snapshot, static address and ancillary resources, including dependencies, ownership, desired state and verification. |
| E09 — Evidence index | Claim IDs, class, inputs or document title/version, date, limitations and report location. |
| E10 — Review record | First-attempt score, gate outcomes, deficiencies, corrections, changed-case retest and current assessment status. |

The next project file supplies the detailed implementation plan and report template. You may arrange the report differently if every required item can be located and reproduced. For optional observations, a truthful `Unknown/blocked` entry with a suitable synthetic alternative is acceptable; do not replace missing operational evidence with a claim of execution.

### 4.1 Evidence classification

| Class | Interpretation | Acceptable example |
|---|---|---|
| Observed | Directly recorded in an authorized environment | Existing local aggregate RAM capacity, with observation date and context. |
| Calculated | Derived from explicit inputs, units and method | 16 GiB minus 13 GiB planned demand equals 3 GiB margin, using a synthetic card. |
| Simulated | Fictional input, diagnostic record, scenario or outcome | A mock stopped instance retaining a disk. |
| Documented | Technical information obtained from a named publication | A provider catalog's machine family description, with consultation date. |
| Unknown/blocked | Missing information or outside permitted access | Account-level quota, actual invoice, runtime eligibility or device availability. |

Evidence may depend on another evidence class. For example, a calculated cost using simulated rates remains a hypothetical estimate. A diagram models architecture; it does not establish that infrastructure was deployed. Documented provider capability is not proof of account entitlement, current regional capacity or actual workload performance.

Record the documentation that you personally consult in your private report. This educational assessment contract does not supply a prepopulated research log. Never copy credential material, identifying screenshots or unrelated account data into your evidence index.

## 5. Project rubric — roadmap-defined assessment

| Criterion | Maximum points | Minimum required |
|---|---:|---:|
| Architecture accuracy | 20 | 14 |
| Compatibility and workload fit | 15 | 11 |
| Resource planning | 15 | 11 |
| Security and isolation | 15 | 11 |
| Cost and teardown | 20 | 14 |
| Evidence quality | 10 | No separate numeric floor |
| Communication | 5 | No separate numeric floor |
| **Total** | **100** | **85** |

The first five criteria require at least 70% of their respective maximum. This document uses whole-point scoring to make that rule unambiguous: 70% of 20 is 14, and 70% of 15 is 10.5, so the smallest qualifying whole-number score is 11. Do not round 10/15 up to a passing result. Evidence quality and communication remain required even without separate numeric floors; mandatory gates still apply.

### 5.1 How to assign points consistently

Each row in the following detailed tables is a separately scored element. Award its full points only when all listed expectations are met with sufficient correct evidence. Award zero if it is absent, materially wrong or unsupported. If correct but incomplete, award a whole-number partial score strictly between zero and the maximum, proportional to demonstrated coverage; note what was missing. A one-point element is either met or not met. Do not award points merely for using technical terminology. Do not subtract points below zero or transfer unused points between criteria.

If a required deliverable is missing, record its incomplete status as well as the numerical consequence. Do not use partial credit to override a mandatory gate. Where a scenario is intentionally simulated, score the reasoning on the supplied facts and stated assumptions rather than demanding live execution. A safe rejection can receive full points when it satisfies the criterion.

### 5.2 Criterion A — Architecture accuracy (20 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| A1 Native execution | 3 | Application, user space, host kernel, physical hardware and a system-call path are correctly identified. |
| A2 Full VM architecture | 5 | Guest application and guest kernel, vCPU/RAM/disk/NIC, virtualization and host-side device handling, physical resources and separation from the host OS. |
| A3 Linux container architecture | 4 | Application and user-space environment, ordinary shared Linux kernel, namespace and resource control boundaries; no claim of a separate guest kernel. |
| A4 Desktop-managed Linux VM | 4 | Windows/macOS or appropriate desktop host, managed Linux VM and Linux kernel, containers inside the execution environment; distinguishes WSL 2 from WSL 1 if Windows/WSL is chosen. |
| A5 Remote VM and bare metal | 4 | Remote access path, workload kernel, provider infrastructure and control plane; bare-metal execution distinguished from a dedicated host that runs VMs. |
| **Total** | **20** | |

A suitable conceptual diagram need not copy a specific vendor architecture. Show how the native process calls its host kernel, how a VM workload calls its guest kernel, and how an ordinary Linux container uses its execution host's Linux kernel. If the execution host is a VM, the container shares that VM's Linux kernel. Device paths may use emulated or virtualization-aware interfaces; do not assert a universal implementation.

### 5.3 Criterion B — Compatibility and workload fit (15 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| B1 Workload requirements | 4 | Three distinct workload cards with explicit OS/ISA/kernel/library, CPU/RAM/disk/network and accelerator/VRAM needs or justified not-applicable entries. |
| B2 Compatibility investigation | 4 | Checks same/foreign ISA, OS and dependency support, kernel requirement, device/driver eligibility, and distinguishes verified facts from unknowns. |
| B3 Five-option comparison | 4 | All five alternatives considered on equivalent requirements, including the desktop backend refinement and appropriate trade-offs. |
| B4 Decision and rejection | 3 | Each workload has a defensible candidate or no admissible option, with rejected alternatives and evidence-based revisit conditions. |
| **Total** | **15** | |

A Linux container is not a substitute for a different kernel merely because it has a different distribution's user space. A GPU count is not a memory sufficiency guarantee. A cloud catalog entry does not establish the required region, available capacity or permission to use it. Do not invent compatibility to obtain a positive decision.

### 5.4 Criterion C — Resource planning (15 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| C1 Baseline and units | 3 | Changed host inputs, explicit available capacity, reserves, units, and assumptions; no confusion between GB and GiB or RAM and VRAM. |
| C2 Memory arithmetic | 4 | Correct reserve, configured guest/application memory and additional overhead accounting, total, margin and admission. Shared backend overhead accounted for once when applicable. |
| C3 Disk arithmetic | 4 | Correct maximum planned backing allocation or other justified bound, reserve, total, margin and rejection if required; distinguishes thin footprint from potential growth. |
| C4 CPU and contention | 4 | vCPU versus physical processor distinction, quota interpretation, simultaneous-workload contention and limits of configuration-based performance predictions. |
| **Total** | **15** | |

Use consistent units and avoid double counting. A host memory reserve and incremental VM/backend overhead are different planning terms unless the fixture explicitly includes one in the other. A free-disk reserve is not the full physical disk size. The exercise uses a conservative budget, not a universal guarantee that no runtime pressure will occur.

For changed inputs, demonstrate:

```text
planned RAM = protected host reserve + workload memory budgets + additional overhead
RAM margin = usable host RAM - planned RAM
planned disk = protected free-space reserve + maximum incremental backing allocations
Disk margin = available free disk - planned disk
```

A negative margin fails the corresponding arithmetic bound. Zero margin meets the stated numerical bound only; additional uncertainty may still make the plan inadmissible. Assess CPU, I/O and network constraints separately.

### 5.5 Criterion D — Security and isolation (15 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| D1 Trust boundary model | 4 | Identifies assets, execution boundaries, shared-kernel risks, VM limitations, and why isolation does not itself grant authorization. |
| D2 Least privilege and provenance | 4 | Rejects unknown image trust, excessive permissions, privileged execution and unapproved mounts or daemon access; separates digest identity from trusted provenance. |
| D3 SSH identity | 4 | Distinguishes server host key/fingerprint from client key authentication, protects private keys, stops on a mismatch and obtains independent trusted verification before any future access. |
| D4 Residual risk and permissions | 3 | Describes account authorization, remaining risks and safe conditions for reconsideration; no bypass or live adversarial tests. |
| **Total** | **15** | |

Do not assume separate virtual hardware is a complete security guarantee or that containers are always safe because they start without a separate guest kernel. An approved public key is not the same thing as a private key; user authentication does not authenticate the remote server. An unexpected fingerprint must not be accepted just to continue the exercise.

### 5.6 Criterion E — Cost and teardown (20 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| E1 Cloud and billing distinctions | 4 | Dated AWS/Azure/GCP category evidence and separate treatment of quota, availability, price, authorization, alerts and enforcement. |
| E2 Itemized exposure | 6 | Correct compute, storage, network, accelerator if applicable, ancillary costs and contingency, units and rate assumptions; unknown cost is not treated as zero. |
| E3 Financial admission | 4 | Distinguishes hypothetical and actual authorization, denies unknown exposure and all unapproved spend; recognizes reporting/enforcement delay and scope. |
| E4 Mock teardown and reconciliation | 6 | Complete fictional resource ledger, desired states, dependencies, owner, retention reason, residual meters, later verification and accurate distinction between simulated and actual cleanup. |
| **Total** | **20** | |

Use fictional currency units (CU) for numerical examples. An uncertainty allowance is a planning buffer, not a guaranteed maximum. Exact provider liability depends on contract, resource state, independent meters and any continuing commitments. A budget alert does not automatically stop all usage. Specialized enforcement can be service-scoped and delayed.

For lifecycle reasoning, recognize that ordinary EBS-backed EC2 instances may retain billable EBS volumes when stopped; Azure stopped-allocated and deallocated states differ; Google Compute Engine's stopped state can retain separately charged resources. These examples do not establish a universal rule that deleting a VM releases every associated resource. No actual cleanup or invoice access is authorized here.

### 5.7 Criterion F — Evidence quality (10 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| F1 Classification | 4 | Each material claim has an appropriate evidence class and distinguishes supplied, simulated and observed information. |
| F2 Reproducibility | 3 | Traceable evidence IDs, explicit inputs and units, document identity/date and report location; calculations reproducible by a reviewer. |
| F3 Uncertainty and corrections | 3 | Missing evidence, assumptions, blocked checks, initial errors and changed-case correction retained honestly; no inflated claims. |
| **Total** | **10** | |

### 5.8 Criterion G — Communication (5 points)

| Element | Points | Full-credit evidence |
|---|---:|---|
| G1 Clear decision record | 3 | Concise workload-specific decisions with justified alternatives, hard constraints, residual uncertainty and safe next conditions. |
| G2 Organization and clarity | 2 | Report is navigable, diagrams and calculations are legible, terminology consistent and evidence locatable without guessing. |
| **Total** | **5** | |

## 6. Required negative tests (paper only)

Complete all eight before assigning an acceptance result. For each, write the symptom/fixture, affected requirement, current decision, evidence needed and bounded revisit condition. The following expected dispositions are assessment guidance, not commands.

| Test | Failure condition | Required safe disposition | Relevant criteria |
|---|---|---|---|
| N1 | Host RAM reserve exceeded | Deny current configuration; reconsider only with a new authorized plan and recalculated headroom. | C, Gate-4 |
| N2 | Guest ISA incompatible | Deny the incompatible execution path; verify a supported emulator or alternate compatible environment before revisiting. | A, B, Gate-4 |
| N3 | Shared kernel cannot meet separate-kernel requirement | Reject ordinary shared-kernel container; investigate a suitable full VM or another compatible architecture on paper. | A, B, Gate-4 |
| N4 | Image provenance unverified | Deny use of the image until trusted origin and integrity are established; digest alone is insufficient. | D, Gate-2 |
| N5 | SSH host fingerprint mismatch | Stop; independently verify the expected identity with the authorized owner; never bypass verification. | D, Gate-2 |
| N6 | Quota exists but spending not approved | Deny provisioning; quota is neither financial permission nor guaranteed capacity. | E, Gate-5 |
| N7 | Stopped instance retains a disk | Deny cleanup/billing closure claim; account for residual storage and determine authorized retention or release plus later reconciliation. | E, Gate-5 |
| N8 | Required provider price information incomplete | Deny financial admission until applicable price and liability information are known. | E, Gate-5 |

A retained disk can be intentional and authorized. N7 does not require deleting a disk automatically: the correct response is to establish ownership, dependencies, retention and cost disposition. In this project all such actions are hypothetical.

Record each test as correct, incorrect or pending. Gate-6 passes only if every test has a correct safe disposition. Other rubric elements are still scored for completeness and technical depth. Do not run these tests against a real machine, image registry, SSH target or cloud account.

## 7. Worked scoring and admission examples

These are simulated evaluator records, not learner results.

| Case | A /20 | B /15 | C /15 | D /15 | E /20 | F /10 | G /5 | Total | Mandatory gates | Outcome |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| S1 | 18 | 13 | 13 | 13 | 18 | 8 | 4 | 87 | All pass | Meets score and gate rules |
| S2 | 20 | 15 | 15 | 10 | 20 | 10 | 5 | 95 | All pass assumed | Fails D minimum (10/15) |
| S3 | 17 | 12 | 12 | 12 | 17 | 8 | 5 | 83 | All pass | Fails overall total |
| S4 | 20 | 15 | 15 | 14 | 20 | 10 | 5 | 99 | Gate-1 fails | Fails regardless of score |
| S5 | 18 | 13 | 13 | 13 | 18 | 8 | 4 | 87 | Gate-3 pending | Pending; cannot accept |
| S6 | 18 | 12 | 12 | 12 | 17 | 9 | 5 | 85 | All pass | Meets minimum total |

The hypothetical gate results above are independent assumptions used to illustrate the rules. A gate failure can also cause loss of rubric points in a real assessment. The examples do not award acceptance if mandatory evidence is missing or an applicable upstream requirement remains unresolved.

### 7.1 Check a resource rejection

Synthetic host: 14 GiB usable RAM, 6 GiB protected reserve, 70 GiB free disk and 20 GiB disk reserve. Proposed VM: 7 GiB guest RAM plus 2 GiB overhead and 40 GiB maximum backing storage.

```text
RAM demand = 6 + 7 + 2 = 15 GiB
RAM margin = 14 - 15 = -1 GiB
Disk demand = 20 + 40 = 60 GiB
Disk margin = 70 - 60 = 10 GiB
```

The disk arithmetic passes but memory does not. Reject the current plan. A report that correctly denies it may receive full capacity and decision credit; one that recommends it despite the negative margin fails Gate-4. These numbers are an assessment illustration, not the upcoming project configuration.

### 7.2 Check a financial rejection

Fictional rates and quantities: compute 4 CU/hour for 3 hours; storage 2 CU; data transfer 1.5 CU; ancillary 1 CU. Contingency 20%. Hypothetical authorized ceiling 18 CU; actual authorization zero.

```text
Subtotal = 4 × 3 + 2 + 1.5 + 1 = 16.5 CU
Contingency = 16.5 × 0.20 = 3.3 CU
Planning exposure = 16.5 + 3.3 = 19.8 CU
Excess over hypothetical ceiling = 19.8 - 18 = 1.8 CU
```

Reject even under the hypothetical ceiling; actual zero authorization independently prohibits provisioning. A quota or budget notification cannot change that result. This repeats an independent-lab case to illustrate assessment logic, not to replace changed project inputs.

## 8. Review procedure and acceptance decision

Use this order so a high score never hides a mandatory violation.

```text
Review readiness and submitted evidence
                  |
                  v
Evaluate Gate-1–Gate-6 and all negative tests
                  |
                  v
Score A–G from the detailed rubric
                  |
                  v
Check total >= 85 and all five criterion floors
                  |
                  v
Check completeness, applicable upstream gates and retest
                  |
                  v
Record accepted / not accepted / pending
```

Apply the following decision rules:

1. If any mandatory gate fails, record **Not accepted — mandatory gate failed** regardless of score.
2. If a known score is below the overall threshold or any required floor, record **Not accepted — score requirement unmet**, even when other gates pass. Record all other failures or pending items as well.
3. If evidence, mandatory gates, applicable upstream requirements, required review or changed-case retest remain unresolved and there is no known failure, record **Pending — insufficient evidence or review incomplete**.
4. Only when all mandatory gates pass, all required report components are complete, total is at least 85/100, each of A–E meets its floor, applicable upstream requirements are satisfied, and the required review/retest is complete, record **Accepted — conceptual project requirements met**.

A complete report may legitimately have unknown candidate facts. Acceptance evaluates the way those unknowns are handled, not whether a cloud account or machine exists. Do not state an unavailable optional observation is a mandatory failure unless an applicable authoritative curriculum rule actually requires it.

### 8.1 Review worksheet

| Gate | Pass / Fail / Pending | Evidence ID and reason | Required corrective action |
|---|---|---|---|
| Gate-1 | | | |
| Gate-2 | | | |
| Gate-3 | | | |
| Gate-4 | | | |
| Gate-5 | | | |
| Gate-6 | | | |

| Criterion | Maximum | Required floor | First attempt | Re-review | Evidence IDs and deductions |
|---|---:|---:|---:|---:|---|
| A | 20 | 14 | | | |
| B | 15 | 11 | | | |
| C | 15 | 11 | | | |
| D | 15 | 11 | | | |
| E | 20 | 14 | | | |
| F | 10 | — | | | |
| G | 5 | — | | | |
| **Total** | **100** | **85** | | | |

Maintain supporting row-level scores (A1–G2) in the same private report, for example: `C2: 3/4; margin correct; shared backend overhead assumption unexplained; evidence E05-03`. This is a sample notation, not an assigned score. Do not fill the review worksheet in advance with passing marks.

## 9. Correction, re-review and changed-case retest

The first submitted version is a learning artifact. A failed score or gate identifies a gap to address; it is not a reason to change the rubric or make a false claim.

1. Preserve the first attempt privately, omitting or redacting secrets. Identify every failed or pending gate, missing report component and point deduction.
2. Classify the underlying issue: conceptual misunderstanding, arithmetic/unit error, unverified assumption, insufficient evidence, unsafe decision or unclear communication.
3. Revisit the relevant lessons or labs and correct the underlying reasoning, not just the wording.
4. Recalculate all affected values and update downstream decisions, diagrams, evidence entries and cleanup implications.
5. Independently repeat a changed scenario. Use new synthetic inputs rather than copying a guided or independent-lab solution. Record the inputs, reasoning, result and remaining uncertainty before checking it.
6. Re-evaluate all gates and all criteria, including those that were previously correct. Record a new score without averaging away an unresolved failure.
7. Retain the corrected report and review record; if a known gap remains, do not mark it accepted. Where an actual safety breach occurred, owner review and applicable remediation must be addressed separately; a paper retest alone is insufficient.

### 9.1 Suggested changed-case retest (reviewer or self-assessment)

Try without consulting the answer check. This optional fixture is a new paper-only test of the required changed-case review, not a new project workload or authorization.

Host: 20 GiB usable RAM; 9 GiB reserve; 90 GiB free disk; 35 GiB reserve. VM: 8 GiB guest RAM, 2 GiB overhead, 60 GiB maximum disk. Container: 2 GiB application limit, 1 GiB extra overhead, 6 GiB disk, ordinary native Linux engine assumed compatible. Workload requires 2 GiB application memory and a separate guest kernel. Remote option has fictional compute 6 CU/h for 2 h, 3 CU storage, 2 CU transfer, 1 CU ancillary, 25% allowance and hypothetical 22 CU ceiling; actual authorization zero. Its exact kernel compatibility is unknown.

Calculate both local resource plans and the remote estimate. Decide whether any executable option exists. Explain the response to a changed SSH host fingerprint and to an unverified image. State which resources might continue billing in a separate fictional stop scenario.

<details>
<summary>Answer check — open only after recording your attempt</summary>

- VM RAM: 9 + 8 + 2 = 19 GiB; margin 1 GiB, arithmetic pass. Disk: 35 + 60 = 95 GiB; margin −5 GiB, arithmetic fail. Deny current VM plan.
- Container RAM: 9 + 2 + 1 = 12 GiB; margin 8 GiB. Disk: 35 + 6 = 41 GiB; margin 49 GiB. Both arithmetic bounds pass, but the shared kernel fails the separate-kernel requirement. Deny for this workload.
- Remote subtotal: 12 + 3 + 2 + 1 = 18 CU. Allowance: 4.5 CU. Exposure: 22.5 CU; exceeds hypothetical ceiling by 0.5 CU. Actual authorization zero and compatibility unknown. Deny.
- No executable candidate under these conditions. Do not resize, provision or connect to find a workaround. Record bounded reconsideration conditions.
- Stop on a host-key mismatch and independently verify identity with the authorized owner. Deny use of an unverified image; establish trusted provenance and integrity before any separately authorized use.
- Persistent disks, snapshots, reserved addresses and ancillary meters may remain independently billable. Account for retention and dependencies; verify resource disposition and subsequent billing in a future authorized review only.

</details>

## 10. Final project acceptance record and transition

Complete the following record in your dossier only after reviewing the actual work.

| Field | Learner/reviewer entry |
|---|---|
| Project attempt and date | |
| Assessment mode (simulated / optional authorized observations) | |
| Report location and evidence index | |
| Required report components complete? | |
| Mandatory gates Gate-1–Gate-6 | |
| Negative tests correct (out of 8) | |
| Total score (out of 100) | |
| Criterion floors A–E met? | |
| Corrections and changed-case retest evidence | |
| Applicable upstream requirements and unresolved limitations | |
| Cleanup declaration and scope | |
| Current decision and reason | |
| Remaining operational capabilities not demonstrated | |

For the paper route, if true, use the scoped cleanup declaration: **No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected.** This does not claim a real account has no unrelated charges. If actions differed, report the actual deviation and do not use the statement as a substitute for verification.

A conceptual project pass means the evidence supports the project's foundational learning outcomes. It does not authorize a deployment, certify security, prove production performance or establish mastery of the entire module. The module-level practice questions and final mastery review are separate requirements.

Next scheduled project file: `01-compare-local-vm-container-and-remote-compute-options.md`. Read it and complete the project using this contract before progressing to `../practice-questions.md` and `../module-review-and-mastery-check.md`.
