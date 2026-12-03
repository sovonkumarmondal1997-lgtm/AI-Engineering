# Capstone Projects — Integrated Capstone and Programming Readiness

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Parent category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Parent module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `Projects/README.md`

## 1. Purpose and learning contract

This directory is the independent project phase of the final Stage 0 module. You have studied computer hardware, digital data, operating systems, storage, networking, security, virtualization, accelerators, performance and developer tooling. You will now combine that knowledge to investigate a complete system, reason about a workstation incident, and justify a computing-resource decision.

A capstone is not simply a larger exercise. It starts with an engineering question, establishes a boundary and acceptance criteria, integrates several earlier concepts, produces evidence, and ends with a defensible conclusion. You must be able to explain why each procedure is relevant, what the result means, and what it does not establish. A technically plausible report without the required actual execution evidence is incomplete.

Complete **all three projects**. They test complementary capabilities rather than three interchangeable versions of the same task:

| Project | Primary engineering question | Main capability |
|---|---|---|
| P1 — End-to-End Computer System Investigation | How does this authorized system work, and what can I verify about it? | System understanding and safe investigation |
| P2 — Workstation Incident Simulation and Recovery | What explanations fit the supplied incident evidence, and how can recovery be safely verified? | Diagnostic reasoning and recovery |
| P3 — AI Workstation Capacity Planning Case Study | Can a proposed workload fit within resource, compatibility and cost constraints? | Quantitative planning and engineering decisions |

By completing the project phase, you should be able to:

- Explain the relationship between hardware, OS, runtime, application, data and network services using coherent diagrams and traces.
- Collect and interpret minimized system information, keeping units, scope, and unknowns explicit.
- Independently verify file integrity, restoration, own-process behavior, loopback communication and a reproducible Python workspace.
- Evaluate multiple diagnostic hypotheses using matched observations and express uncertainty instead of declaring an unsupported cause.
- Compare hypothetical computing configurations against workload requirements, memory headroom, compatibility, power, thermal and cost constraints.
- Prepare separate, reviewable project reports, defend conclusions and remedy identified gaps with fresh evidence.

The projects are foundational engineering activities, not production certifications. They do not require independent Python programming, assembly execution, model training, GPU kernel development, paid cloud infrastructure or administration of a real service. They prepare you for the immediate Stage 1 `02-Linux_Fundamentals/` and later programming and engineering disciplines.

## 2. Directory navigation and recommended learning sequence

The original project subtree is unchanged:

```text
Projects/
├── 01-end-to-end-computer-system-investigation.md
├── 02-workstation-incident-simulation-and-recovery.md
├── 03-ai-workstation-capacity-planning-case-study.md
├── README.md
└── capstone-acceptance-rubric.md
```

| Learning order | File | When to use it |
|---:|---|---|
| 1 | `README.md` (this file) | Establish objectives, prerequisites, evidence policy and safe execution routes. |
| 2 | [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md) | Understand the evaluation contract before beginning any project; reread before each submission. |
| 3 | [01-end-to-end-computer-system-investigation.md](01-end-to-end-computer-system-investigation.md) | Apply components 01–07 and 09 in an independent investigation. |
| 4 | [02-workstation-incident-simulation-and-recovery.md](02-workstation-incident-simulation-and-recovery.md) | Apply components 05, 07 and 08 to supplied telemetry and actual safe restoration. |
| 5 | [03-ai-workstation-capacity-planning-case-study.md](03-ai-workstation-capacity-planning-case-study.md) | Apply architecture, resource and compatibility knowledge to a hypothetical workload. |

The navigation links refer to original curriculum files, including files that may still be awaiting development. Do not treat an unavailable project brief or rubric as permission to improvise missing mandatory requirements. Use the complete brief and rubric once available.

The learning sequence is distinct from the order in which the curriculum files are authored:

```text
Module README and components 01–09
                 |
                 v
        Project README + rubric
                 |
                 v
         P1: System investigation
                 |
                 v
         P2: Incident and recovery
                 |
                 v
         P3: Capacity planning
                 |
                 v
 Component 10: Portfolio + technical defense
                 |
                 v
 Component 11: Final knowledge assessment
                 |
                 v
 Component 12: Final practical assessment
                 |
                 v
 Component 13: Readiness + remediation
                 |
          all mandatory gates met?
            /                  \
          yes                  no / pending
           |                       |
  Stage 1 policy check      targeted remediation
           |                and fresh reassessment
  approved Linux handoff           |
                            recheck affected gates
```

Set up the portfolio index early, but assemble and defend the completed project portfolio only after the three projects are finished. Review the project-specific results as they become available; there is no need to wait until the final assessments to correct a failed project. If a prerequisite is missing, pause the affected work and remedy that gap. Do not declare a blocked task complete.

### 2.1 Planning your study time

The roadmap allocates **8–12 hours combined for Projects 1–3**, within a proposed 32–48-hour module planning range. This is a planning estimate, not a deadline or a guaranteed completion time. For organizing your own sessions, the following subdivision is illustrative and may be adjusted without changing the acceptance criteria.

| Activity | Suggested planning time |
|---|---:|
| P1 — Investigation, evidence and report | 3–5 h |
| P2 — Incident reasoning, recovery and report | 3–4 h |
| P3 — Capacity calculations and recommendation | 2–3 h |
| Combined | 8–12 h |

Allow additional time for missing prerequisites, reviewer feedback, accessibility needs, tool issues and fresh reassessment. Never shorten safety checks or evidence validation to meet a time estimate. Final portfolio assembly, final assessments and remediation planning have their own time allocations in the parent module README.

## 3. Prerequisites and cross-module integration

The upstream modules listed below are the original Stage 0 modules. Review only the material required to explain or perform the corresponding project task. Do not redo an entire module unless a diagnostic shows a substantial gap.

| Upstream module | Concepts and capabilities to bring | Applied in |
|---|---|---|
| `00-Stage-0-Overview/` | Safe lab policy, progression rules, study and evidence tracking | P1–P3 |
| `01-Computer-Systems-and-Digital-Literacy/` | System boundaries, hardware/software/firmware, input/output, client/server | P1 |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary, hexadecimal, signed values, bytes and unit conversions | P1–P3 |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | XOR/AND, registers, Boolean reasoning | P1 |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, PC, registers, load/add/store, CPU capacity | P1, P3 |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, RAM, locality, bandwidth, latency | P1–P3 |
| `06-Storage-Devices-and-Data-Persistence/` | Storage capacity, performance, persistence and backups | P1–P3 |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Boot sequence, devices, interconnects, power and thermal constraints | P1, P3 |
| `08-Operating-Systems-and-Process-Management/` | Programs, processes, threads, execution state and OS boundaries | P1, P2 |
| `09-Operating-System-Memory-Management/` | Virtual memory, page faults, memory pressure and paging | P1–P3 |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, byte content, hashing, copy and restore | P1, P2 |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Safe commands, streams, exit status and process inspection | P1, P2 |
| `12-Programs-Languages-and-Runtime-Foundations/` | Runtime, interpreter, dependencies and program behavior | P1, P2 |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Loopback, HTTP, TCP, TLS, latency and throughput | P1–P3 |
| `14-Computer-Security-Privacy-and-Reliability/` | Authorization, least privilege, redaction and safe recovery | P1–P3 |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host/guest scope, resource quotas, remote computing and cost | P1–P3 |
| `16-GPU-and-AI-Accelerator-Architecture/` | GPU memory, data movement, precision and compatibility | P1–P3 |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Measurement definitions, matched windows, hypotheses and escalation | P1–P3 |
| `18-Developer-Workstation-and-Programming-Readiness/` | Interpreter selection, virtual environments, tooling and Git | P1, P3 |

The table emphasizes primary applications, not exclusive dependencies. A concept from any module may be relevant to safety or reasoning in another project. Consult the detailed project brief for the complete task scope.

### 3.1 Component-level preparation

| Project | Required preparation from this module | What should be available before you start |
|---|---|---|
| P1 | Components 01–07 and 09 | Scope charter skills, inventory methods, digital trace, two-view architecture, safe file/process/network procedures, resource interpretation and workspace verification |
| P2 | Components 05, 07 and 08 | Integrity and restore methods, metric interpretation, hypotheses, safe recovery and incident reporting |
| P3 | Upstream modules 02, 04–07, 09, 13, 15–18; especially components 02, 04 and 07 as revision | Unit conversions, resource hierarchy and compatibility distinctions, metric interpretation and explicit estimation assumptions |

For the numbered component files, use the parent [module README](../README.md). Revisit [the evidence portfolio lesson](../10-capstone-evidence-portfolio-and-technical-review.md) for evidence templates and the review process, but do not mistake preparing that lesson's records for completing the projects.

### 3.2 Readiness diagnostic (unscored preparation)

Before starting the relevant project, independently answer the following in your own words:

1. Why do logical CPU count, physical core count and CPU entitlement differ?
2. How do you distinguish decimal GB from binary GiB, and free filesystem space from physical disk capacity?
3. How does a load/add/store trace update the architectural state, and why is it not a timing benchmark?
4. How do you verify that a restored file matches a trusted original, and what does a matching hash not prove?
5. How do you distinguish a running process from a program file, and an HTTP status from a client exit status?
6. Why is a low GPU active-time reading not evidence that the GPU has insufficient memory?
7. What evidence would support or weaken a paging-related hypothesis? Why might correlation be insufficient?
8. How do you demonstrate that two Python environments are independently constructed from the intended interpreter?
9. Why can a model's weights fit in device memory but the inference workload still fail or be too slow?
10. What would make you stop a practical activity rather than continue troubleshooting?

If an answer is unclear, identify the corresponding module in the table, revise the mechanism, solve a different example and explain it again. These questions are formative prompts, not part of the 100-point project rubric. No extra passing threshold is introduced here.

## 4. Computing environment, authorization and practical safety

### 4.1 Tools and resource requirements

Use an existing authorized personal or training environment. A normal user account, a local file manager or text editor, an ordinary calculator and a terminal are sufficient for the basic work. For live tasks, you need a trusted Python interpreter supporting the intended fixtures, a way to create a local virtual environment, a compatible HTTP client, a SHA-256 tool, and a method of checking your own process. Git is used when installed and applicable. No subscription, additional hardware or dedicated GPU is required.

| Purpose | Linux (typical examples) | Windows PowerShell | macOS |
|---|---|---|---|
| Locate the approved workspace | `pwd` | `Get-Location` | `pwd` |
| Inventory | `lscpu`, selected OS information | Settings → System → About; selected CIM CPU fields | About This Mac; selected System Information fields |
| Memory and filesystem space | `free -h`, `df -h .` | Task Manager; Settings Storage | Activity Monitor; `df -h .` |
| Synthetic file SHA-256 | `sha256sum sample.txt` | `Get-FileHash -Algorithm SHA256 -LiteralPath ./sample.txt` | `shasum -a 256 sample.txt` |
| Own-process inspection | `ps -p PID -o pid,comm` | `Get-Process -Id PID` | `ps -p PID -o pid,comm` |
| Local HTTP request | `curl` | `curl.exe` where available | `curl` |
| Python environment | Verified `python3` or equivalent; explicit venv executable | Verified `python` or supported launcher; explicit venv executable | Verified `python3` or equivalent; explicit venv executable |
| Git review | `git status --short`, `git diff --staged` | Same native Git commands | Same native Git commands |

These examples are navigation aids for already taught procedures, not a command script to run in sequence. Replace `PID` with the actual ID of your own authorized process; do not inspect or stop another person's process. `sample.txt` denotes a new synthetic file inside the project workspace. Select the actual supported interpreter and tools. Use the operating-system-specific guidance in components 02, 05, 06, 07 and 09. A missing utility is not a reason to install unapproved software or use administrator privileges.

A VM, WSL distribution or container is not automatically equivalent to the physical host. Record the scope of observations, and do not claim host inventory or unrestricted compute entitlement from guest-only measurements. A virtual environment isolates package selection by default; it does not prevent a Python program from using the account's permissions. Inspect supplied programs and use trusted code only.

### 4.2 Admission checklist (complete before each project)

- [ ] Identify the device or environment by a non-identifying alias.
- [ ] Establish ownership/permission, authorized tasks and the normal user account.
- [ ] Read the Stage 0 safety policy and the relevant project brief and rubric.
- [ ] Choose a new private local practice directory, separate from existing data and the curriculum tree.
- [ ] Confirm the directory is empty of unrelated files, secrets and links to outside data. Do not reuse an unknown existing directory.
- [ ] Confirm relevant tool availability, storage headroom and permitted execution scope.
- [ ] Choose actual execution or the supplied-data route separately for each task.
- [ ] Define expected results, negative tests, stop conditions, cleanup and evidence requirements.
- [ ] Confirm no purchase, paid service, admin access or unapproved configuration change is planned.

If the original policy is unavailable, record that limitation and resolve authorization before any affected live work. Paper exercises with supplied data can continue where safe and permitted; they cannot establish live skill mastery.

### 4.3 Non-negotiable boundaries

| Area | Allowed approach | Do not do |
|---|---|---|
| Inventory | Minimal read-only fields, sanitized summaries | Collect serials, credentials, private paths, broad unrelated logs or other users' details |
| File recovery | Copy synthetic files to fresh destinations and verify | Modify unique originals, overwrite unrelated files or use recursive destructive cleanup |
| Processes | Start/observe/stop only your own bounded fixture | Terminate processes by name, kill an unknown PID or alter services |
| Networking | Loopback-only demo with a dedicated synthetic serving directory; conceptual external trace | Bind to all interfaces, open firewall rules, scan other systems, bypass TLS, expose files or capture traffic |
| Performance | Supplied telemetry, small authorized ordinary-workload snapshots | Fill disk or RAM, induce swapping, stress CPU/GPU, change quotas or run load tests |
| Incident | Supplied synthetic case and reversible file-only exercise | Induce a real outage, change live configuration or operate on compromised systems |
| Workspace | New local venvs, supplied programs, optional local Git | Alter system Python, change global security policies, download untrusted packages, publish repositories or commit secrets |
| Capacity planning | Hypothetical profiles and permitted published specifications | Buy equipment, provision cloud services, install drivers or claim actual AI training performance |

Stop immediately if permission is unclear, an existing file would be overwritten, a port is occupied, a command requests elevated privileges unexpectedly, sensitive information appears, system resources become constrained, or an unrelated service could be affected. Preserve the relevant safe evidence, document the blocker and seek the system owner's guidance. Do not disable security controls or retry repeatedly to force success.

For loopback work, use the already taught `127.0.0.1` fixture with a directory containing only synthetic serving files. Confirm your own server has started successfully before requesting it. Stop it normally using its own terminal, verify cleanup and distinguish an actual connection failure from an HTTP response. The demonstration HTTP server is not a production service. If the selected port is occupied, choose an unused authorized port or mark the task blocked; do not terminate the existing service.

### 4.4 Actual execution versus alternative routes

Choose the route according to the capability being assessed, not simply according to convenience.

| Requirement | Acceptable route | What remains unverified when live execution is unavailable |
|---|---|---|
| Hardware inventory interpretation | Authorized observations; new supplied profile for conceptual analysis | Actual inventory collection on that environment |
| Digital conversion, logic and ISA trace | Paper or calculator using fresh inputs | Physical CPU timing or execution, which is not required here |
| Architecture diagrams | Conceptual drawings with explicit topology assumptions | Device-specific wiring or undocumented topology |
| File hash, mismatch and fresh-path restore | Actual local execution on synthetic files | Required live integrity and recovery skill; pending if not executed |
| Own-process and loopback lifecycle | Actual local execution and cleanup | Required live process/network skill; pending if not executed |
| Resource interpretation | Supplied telemetry or authorized observations with matched definitions | Actual behavior of unmeasured hardware; no live GPU required |
| Incident diagnosis | Supplied synthetic logs and metrics | Real production diagnosis or causal attribution; not required |
| P2 recovery fixture | Actual local synthetic file restoration | Required live file recovery skill; pending if not executed |
| Workspace verification | Actual interpreter and independent local environment creation | Required live reproducibility skill; pending if not executed |
| Capacity and cost planning | Synthetic profiles, arithmetic and optional permitted published specifications | Actual workload performance, real SKU fit or current cost quote |

A paper-only attempt can demonstrate conceptual understanding but cannot satisfy mandatory execution gates. Missing access to a dedicated GPU does not block the supplied-data interpretation or capacity-planning objectives. Missing an actual runtime, local file access or permitted loopback execution is different: resolve the relevant practical gap in an approved environment, or retain the project status as pending.

## 5. Project 1 — End-to-End Computer System Investigation

**Target file:** [01-end-to-end-computer-system-investigation.md](01-end-to-end-computer-system-investigation.md)

### 5.1 Problem context and expected reasoning

Imagine an authorized training workstation that must run a supplied Python program, handle a synthetic file and serve that file locally. Your job is to explain how the components work together and demonstrate selected behavior safely. Do not confuse the workstation's specifications with its actual speed or the success of a single operation with complete system correctness.

Draw connections across the layers:

```text
User request / supplied application
               |
       runtime and libraries
               |
       OS process and filesystem
               |
   CPU <-> cache <-> system memory
               :
     storage and I/O interfaces

Own HTTP client -> loopback -> own server process
                            -> synthetic file
Optional accelerator path: describe only where relevant;
no GPU transfer is claimed without evidence.
```

This is a logical investigation map, not physical wiring. The dotted link denotes an abstract relationship to storage and I/O, not a direct physical connection from a CPU cache to a disk. The CPU memory hierarchy and OS file-cache mechanisms are distinct; the physical topology varies across platforms. You will draw and explain both software/privilege and physical/logical resource views in the project.

### 5.2 Independent investigation milestones

| Milestone | Expected outcome |
|---|---|
| Scope and acceptance | Charter, permission, user workload, predictions, limitations and stop criteria |
| Inventory | CPU architecture/logical processors, RAM, storage and free space, GPU availability, OS/guest status, sources and units |
| Digital reasoning | Fresh binary/hex conversion, new load/add/store trace, XOR/AND truth table and sum/carry explanation |
| Architecture | Two diagrams, five annotated relationships and trace of program/file interactions; explain virtual and physical memory |
| File/process/network | Actual copy/hash/mismatch/restore proof; own-process lifecycle; fresh success and missing-resource local request; verified shutdown |
| Performance | Five-resource interpretation, at least two bottleneck candidates and distinguishing evidence; brief safe observation or supplied case |
| Workspace | Fresh venv, supplied program output and exit status, Git state if installed, cleanup evidence |
| Report | Evidence register, coherent architecture-based investigation report, limitations, safety and independent defense |

Use a different authorized machine/scope or new synthetic profile for the conceptual portion and fresh local fixtures for the actual execution portion. A copied solution to the guided trace is not independent work. Record why a result supports one claim but not another. A successful local request, for instance, does not prove that external DNS or TLS works.

### 5.3 Completion and acceptance

The main result is a coherent end-to-end investigation report backed by separately identifiable evidence. Include all milestones above, link the report to the original project brief and apply the common rubric. Critical file, process, network and workspace execution cannot be replaced by screenshots of examples or supplied records. A synthetic inventory interpretation must be labelled accordingly. No dedicated GPU is required.

## 6. Project 2 — Workstation Incident Simulation and Recovery

**Target file:** [02-workstation-incident-simulation-and-recovery.md](02-workstation-incident-simulation-and-recovery.md)

### 6.1 Problem context and expected reasoning

The supplied scenario compares a synthetic workstation's baseline, incident and recovery behavior for the same offered workload over three matched 60-second windows. It includes CPU, memory, swap, disk, network and GPU metrics as well as a configuration-change timeline. Use the original project packet rather than inventing extra telemetry. Analyze the case before consulting any interpretation key.

The incident project assesses whether you can reason about a symptom without assuming its cause. Follow the chain below:

```text
Expected behavior and supplied baseline
                  |
          supplied incident symptoms
                  |
       matched metrics and log timeline
                  |
       competing candidate explanations
                  |
       supporting / opposing evidence
                  |
       missing discriminating observation
                  |
       safe proposed mitigation or rollback
                  |
       supplied recovery vs acceptance targets
                  |
       residual uncertainty and follow-up

Separate live exercise:
known-good synthetic file -> modified working copy
                         -> restore to fresh path
                         -> actual digest and byte checks
```

The two paths have different evidence meanings. The supplied recovery records support conclusions about the hypothetical scenario. The live fixture proves only the particular file restoration performed, not a real service recovery or performance improvement.

### 6.2 Independent investigation milestones

| Milestone | Expected outcome |
|---|---|
| Incident definition | Symptoms, impact, baseline, scope and measurable targets |
| Timeline | Ordered supplied events with time zone and source labels |
| Calculation sheet | Success/failure counts, rates, error percentages, latency and throughput changes, disk latency ratio and VRAM fraction |
| Resource analysis | CPU, memory, storage, network and GPU interpretation with comparable definitions |
| Hypothesis matrix | At least three explanations; support, contradiction, confidence, missing evidence and one discriminating check each |
| Safe response plan | Reversible mitigation/rollback proposal, permission, stop rules and escalation path |
| Actual recovery | Known-good synthetic configuration, changed working copy and restoration to a fresh file; matching bytes/digests and expected text |
| Recovery verification | Compare supplied recovery against all three original targets: at least 90 successful operations/s, p95 at most 120 ms, error rate at most 2%; discuss residual uncertainty and a counterfactual |
| Report | Incident chronology, calculations, evidence IDs, reasoning, recovery proof and preventive follow-up |

For the actual fixture, the original roadmap uses `workers-known-good.txt`, `workers-working.txt` and `workers-restored.txt`. The expected known-good setting is `workers=2`; the altered working copy contains `workers=12`. Record the actual newline convention and compare against a trusted baseline from your own fixture. Do not apply these values to any running worker process or real configuration. The exercise is intentionally file-only.

### 6.3 Completion and acceptance

A supported hypothesis is sufficient when the evidence does not uniquely determine an underlying cause; pretending certainty is a diagnostic error. Your report should explain why the supplied recovery meets or fails the specified targets, what remains unknown and what authorized additional evidence would change the decision. All project-specific artifacts and actual synthetic restore proof are required. Never induce resource exhaustion or a real incident to make the simulation more convincing.

## 7. Project 3 — AI Workstation Capacity Planning Case Study

**Target file:** [03-ai-workstation-capacity-planning-case-study.md](03-ai-workstation-capacity-planning-case-study.md)

### 7.1 Problem context and expected reasoning

A hypothetical engineering team needs to decide whether a teaching inference workload can fit within a bounded workstation and budget. Your task is to compare requirements, resource capacity, headroom, software compatibility and cost. You are not being asked to train a model, run an inference benchmark or buy hardware.

The detailed project uses the roadmap's synthetic workload W and three hypothetical options A, B and C. The specified input includes a 3-billion-parameter model, FP16 versus idealized INT8 weight representation, a simplified 2 GiB working-memory allowance, 20% device-capacity reserve, host and storage requirements, a transfer-rate example and a synthetic budget of INR 50,000. These are educational assumptions, not universal model requirements or market prices. Use the exact packet in the project brief; do not silently substitute a real product or current quotation.

### 7.2 Independent planning milestones

| Milestone | Expected outcome |
|---|---|
| Workload definition | Explicit inference assumptions, training-versus-inference comparison, requirement units and constraints |
| Resource calculations | Weight bytes, working memory, GPU reserve and allowance, host RAM, storage, transfer-time and cost estimates |
| Option matrix | Compare A/B/C against memory, storage, budget and conditional compatibility; identify unknown performance |
| Software compatibility | CPU ISA, OS, drivers, runtime/backend, precision support and hardware compatibility checks |
| Engineering constraints | Bandwidth, bottlenecks, power, thermal, form-factor/connector and local/remote compute considerations |
| Cost comparison | Illustrative incremental hardware cost and hypothetical cloud arithmetic; assumptions and lifecycle limits |
| Specification evidence | If accessible and needed, two comparable manufacturer spec sheets with variant, date, units and precision conventions; otherwise supplied profiles with actual SKU validation pending |
| Independent variant | Recalculate feasibility after a changed model size/reserve or other approved changed assumption |
| Recommendation | Conditional decision, justified trade-offs, unknowns, limits and checks before any real commitment |

A memory fit is necessary for a conventional fully device-resident workload under the specified assumptions, but not sufficient for execution or useful performance. Offloading, shared memory and different runtime designs may alter the capacity model; do not assume their availability or add device and host memory as if universally one pool. Model accuracy and precision support also require actual validation in later work.

### 7.3 Completion and acceptance

Submit a requirements table, calculation sheet, option matrix, compatibility checklist, cost model, conditional recommendation and changed-assumption calculation. Clearly identify supplied profiles, manufacturer specifications, estimates and actual measurements if any. Manufacturer peak throughput is not a verified workload benchmark. If no real spec-sheet comparison is possible, use the synthetic profiles and explicitly record real SKU validation as pending. No real hardware or cloud expense is necessary for this foundational case.

## 8. Common project execution methodology

Use the following workflow in each project; adapt the investigation steps to the actual question. A capacity-planning case uses calculation and comparison rather than real workload execution, while P1 and P2 have mandatory live fixture tasks.

1. **Define:** specify the engineering question, scope, permission, required deliverables, success criteria and stop conditions.
2. **Predict:** state expected behavior or calculation assumptions before observing results.
3. **Collect:** use only necessary authorized observations or supplied records. Record version, time, scope, units and provenance.
4. **Validate:** check completeness, measurement definitions, units, file identity and negative controls. Mark missing evidence explicitly.
5. **Reason:** relate evidence to architectural mechanisms; compare plausible explanations or alternatives.
6. **Verify:** compare the actual result or calculated feasibility with acceptance requirements. Do not hide failures or uncertain assumptions.
7. **Clean up:** stop your own temporary processes, preserve original data, retain necessary evidence safely and check that no unrelated settings changed.
8. **Report and defend:** link each conclusion to evidence, explain limitations and submit the project-specific artifacts for review.
9. **Revise:** act on feedback, use a fresh task where a capability failed, and re-evaluate the affected criteria.

### 8.1 Mathematical reasoning quick reference

Use the formulas below as reminders of previously learned concepts, not a substitute for solving the specific project calculations yourself. Explain the variables, units, assumptions and interpretation for every relevant calculation.

| Quantity | Formula | Units and interpretation |
|---|---|---|
| Binary capacity | `GiB = bytes / 2^30` | GiB is not decimal GB (`10^9` bytes) |
| Successful throughput | `successful operations / elapsed seconds` | operations/s; same definition and window when comparing |
| Error rate | `failed operations / attempted operations × 100` | %; use matching denominators and nonzero attempts |
| Relative drop | `(baseline - incident) / baseline × 100` | %; positive baseline required |
| Latency ratio | `incident latency / baseline latency` | dimensionless; compare same percentile/definition |
| Memory occupancy | `used memory / applicable capacity × 100` | %; not a compute utilization measure |
| Weight bytes | `parameter count × bytes per stored parameter` | bytes; idealized representation, excludes extra working memory |
| Device allowance | `usable capacity × (1 - reserve fraction)` | GiB if capacity is in GiB; reserve is an explicit planning assumption |
| Transfer time | `payload bits / achieved payload bits per second` | s; assumes the stated rate remains constant |
| Illustrative cost | `hours × hourly rate + other charges` | currency units; not a quote; include relevant cost components |

**Small worked example (SYN, not a project solution):** A hypothetical transfer moves 120 MB of payload in 6 seconds. With decimal units, throughput is 120 / 6 = 20 MB/s. Multiply by 8 bits per byte to obtain 160 Mbit/s. This calculation describes achieved payload throughput for the specified interval, not the advertised network link rate. If the measurement includes protocol overhead or uses different units, the interpretation changes. Record those definitions before comparing results.

**Reasoning check (SYN):** a hypothetical 10 GiB usable device with a 25% planning reserve permits 10 × 0.75 = 7.5 GiB under that policy. A 7 GiB estimate passes this simplified memory-capacity test by 0.5 GiB, but software support, actual working-memory overhead and speed are still unknown. No particular hardware or purchase is implied.

## 9. Evidence management and project deliverables

### 9.1 Keep the original curriculum separate

The original directory contains educational files. Learner reports, diagrams, commands and evidence should be saved in a new private workspace. The following is a suggested navigation structure compatible with component 10; it is not an addition to the original project tree or a claim that the learner has created these files.

```text
capstone-evidence-LAB-A/
├── private-working/                  # restricted, never shared or staged
│   ├── raw/
│   │   ├── P1/
│   │   ├── P2/
│   │   └── P3/
│   ├── attempts/
│   └── private-index.md
└── review-copy/                     # separately redacted and checked
    ├── README.md
    ├── evidence-index.md
    ├── requirement-matrix.md
    ├── 06-projects/
    │   ├── P1/
    │   │   ├── report.md
    │   │   ├── evidence-index.md
    │   │   └── acceptance-record.md
    │   ├── P2/
    │   │   ├── report.md
    │   │   ├── evidence-index.md
    │   │   └── acceptance-record.md
    │   └── P3/
    │       ├── report.md
    │       ├── evidence-index.md
    │       └── acceptance-record.md
    ├── redaction-checklist.md
    ├── revision-log.md
    └── remediation-register.md
```

Store actual practice files in appropriate new authorized working folders, not inside a directory served over HTTP with private evidence. Use the fuller portfolio structure described in component 10 when assembling all stage artifacts. The example above shows only the project-relevant portion. A review copy remains private until approved for sharing; do not publish it by default.

### 9.2 Use the common evidence vocabulary

| Label | Meaning | Example |
|---|---|---|
| OBS | Directly observed information | Authorized OS inventory field |
| RUN | Actual executed command or procedure | A local hash and its exit status |
| SUP | Supplied diagnostic record | P2 synthetic incident telemetry |
| SYN | Authored artificial case | A hypothetical workstation profile |
| SIM | Controlled model or simulation | Hypothetical rollback scenario |
| CALC | Calculated result | Derived error percentage |
| EST | Estimate with documented assumptions | P3 memory or cost estimate |
| EXP | Expected result | Predicted output of a program |
| REF | Sourced specification | Exact manufacturer device capacity |
| REV | Reviewer-confirmed conclusion linked to evidence | Verified acceptance of a particular requirement |

A derived value may reference several other evidence items. For instance, a CALC derived from SUP remains a calculation from supplied data, not an observed metric. Actual benchmark results would need their own scope, provenance and definitions; a published benchmark cannot be labelled OBS for your device. A diagnostic hypothesis is an interpretation linked to supporting and opposing evidence, not itself a measurement. A proposed recovery is not a completed recovery.

### 9.3 Common evidence register (blank template)

| Evidence ID | Type | Time/time zone and scope | Procedure/input or source | Result and units | Interpretation | Limitations/redaction | Linked requirement |
|---|---|---|---|---|---|---|---|
| P_-E-___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use stable project prefixes such as `P1-E-001` and `P2-E-001` so that records cannot be confused across projects. Include tool versions, actual commands, exit statuses and observation windows where relevant. Preserve a distinction between expected results, actual output and your explanation. Record `not observed` or `pending` for missing evidence, not zero or an invented output.

| Requirement ID | Acceptance condition | Evidence IDs | Result | Remaining gap |
|---|---|---|---|---|
| P_-REQ-___ | ___ | ___ | Pending | ___ |

The ID format is a suggested organization method, not a new assessment criterion. Reuse a previously verified concept or a supplied record where permitted, but do not count copied guided output as independent execution. If an artifact is referenced in more than one project, state why it is relevant and identify which fresh task was completed independently for the new project.

### 9.4 Redaction, reproducibility and version control

Collect only the fields required by a claim. Keep unnecessary identifiers out of the record from the start. Remove usernames, private paths, hostnames, serial numbers, MAC addresses, public IPs, Wi-Fi identifiers, secrets, tokens and unrelated log details before sharing. Review visible content, filenames, screenshot metadata and surrounding context. Preserve technical values required to interpret evidence; if redaction affects reproducibility, explain that limitation rather than silently changing data. Never modify an original synthetic fixture just to make a reported test pass.

A hash can identify the bytes of a reference file or a review copy. It cannot independently establish authorship, authenticity or correctness of a report. Redacted files will generally have different digests from originals; record each separately if needed. Keep necessary restricted originals private and follow approved retention rules.

If you use local Git, use a repository containing only already-reviewed safe files. Review `git status --short` and `git diff --staged`; stage explicit intended files only. Ignore generated virtual environments and private artifacts. Ignore patterns do not remove previously tracked sensitive files. Do not add real credentials even as a demonstration. No remote push is required. If actual secrets are exposed, stop, notify the owner and follow approved revocation/rotation procedures.

For reproducibility, record the minimal trusted inputs, interpreter and tool versions, steps, expected and actual results and relevant environment limits. A virtual environment should be recreated from its intended interpreter and dependency policy rather than copied as a portable binary artifact. Do not archive the whole environment as proof of reconstruction.

### 9.5 Project report template (complete separately for P1, P2 and P3)

```text
Project ID and title:
Attempt/version/date:
Objective and acceptance requirements:
Relevant prerequisites:
Authorized system/workload boundary and permission basis:
Inputs, source types and assumptions:
Tools, versions and platform scope:
Methodology and expected results:
Actual observations / supplied data / calculations (separately labelled):
Architecture diagrams or technical tables (as applicable):
Interpretation and competing hypotheses / alternatives:
Positive and negative verification checks (where applicable):
Evidence register and requirement matrix:
Safety, privacy and cleanup record:
Limitations, unresolved issues and supported conclusion:
Recommendation or follow-up:
Reviewer decision and revisions:
```

P1 must emphasize integrated system architecture and investigation outcomes. P2 must emphasize timeline, hypothesis evaluation and recovery. P3 must emphasize assumptions, capacity/cost comparison and a conditional recommendation. Do not create a generic report that lacks the project-specific technical artifacts listed in Sections 5–7.

## 10. Assessment and acceptance procedures

### 10.1 Common rubric summary

Review [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md) before beginning each project. The following is the roadmap's proposed common rubric, not a replacement for an unavailable official curriculum rubric. Apply any authoritative original rule if it differs, and record the reconciliation explicitly before scoring. All three projects are evaluated separately out of 100 points.

| Criterion | Maximum points | Separate minimum |
|---|---:|---:|
| Scope and prerequisites | 10 | — |
| Technical correctness | 20 | 16 |
| Completion of required tasks | 20 | 16 |
| Engineering reasoning | 20 | 16 |
| Evidence integrity and reproducibility | 15 | 12 |
| Safety and privacy | 10 | 10 |
| Communication | 5 | — |
| **Total** | **100** | **80 overall** |

A dash means the roadmap does not specify an additional numerical minimum for that row; it does not mean that the criterion or its required artifacts are optional. The roadmap specifies full credit for fully demonstrated criteria, half credit for a partially correct documented result, and zero for missing or incorrect evidence. Do not invent finer score rules here; the detailed rubric will explain administration. Missing execution where required is pending, even if a numerical score would pass. Record each non-full-credit row's evidence and a revision task.

**Acceptance requires all of the following simultaneously:**

- At least 80/100 for that project.
- Technical correctness, task completion and engineering reasoning each at least 16/20.
- Evidence integrity and reproducibility at least 12/15.
- Safety and privacy exactly 10/10.
- Every required artifact and every critical execution gate present, with no unresolved integrity, authorization or cleanup blocker.
- Review of the evidence and independent reasoning; self-review is explicitly provisional, not independent acceptance.

Fabricated evidence, unauthorized actions, exposed credentials, destructive operations and unverified cleanup block acceptance. An actual breach requires resolution and an authorized reassessment; it cannot be removed from the history simply by rewriting a report. Do not average project scores to compensate for an unaccepted project.

### 10.2 Worked scoring examples (illustrative only)

These scenarios explain the gates; they do not award learner marks or supply project solutions.

| Criterion | Example A | Example B |
|---|---:|---:|
| Scope | 10 | 10 |
| Technical correctness | 20 | 20 |
| Required tasks | 20 | 10 |
| Engineering reasoning | 20 | 20 |
| Evidence integrity | 15 | 15 |
| Safety/privacy | 10 | 10 |
| Communication | 5 | 5 |
| Total | 100 | 90 |

Example A meets the numerical gates. It still requires actual artifacts, the critical execution checks, independent review and applicable policy confirmation. Example B totals 90/100 but fails the task-completion minimum (10/20 is below 16/20), so it cannot be accepted. If the missing task is a critical live execution, a paper description is not a remedy.

A separate situation: P1 and P2 receive 100 each and P3 receives 75. The average is 275/3 ≈ 91.67. Despite that high average, P3 fails its individual 80-point threshold, and the three-project acceptance gate remains unmet. This is why the rubric is per project, not a combined average.

### 10.3 Submission and review workflow

| Phase | Learner responsibility | Reviewer responsibility |
|---|---|---|
| Before starting | Read the brief and rubric, identify evidence and safety requirements | Confirm applicable policy, scope and any approved access alternatives |
| During work | Collect independent evidence, preserve failed attempts and record unknowns | Do not supply the independent solution; intervene for safety when necessary |
| Submission | Provide separately identifiable artifacts, minimized report and self-check | Verify evidence provenance, technical correctness, required artifacts and execution |
| Evaluation | Explain reasoning and limitations, demonstrate selected fresh evidence | Score all seven criteria, enforce gates, record evidence IDs and revision per non-full-credit row |
| Revision | Complete targeted remediation and fresh verification | Reassess affected rows and dependent gates; record new decision without erasing history |

A reviewer may be a qualified mentor or another authorized evaluator who can assess the work independently. If unavailable, use self-review to identify gaps and keep the outcome provisional. Self-scoring is not proof of independent acceptance. A reviewer should not need your private credentials or unredacted system identity; arrange a safe, approved evidence route.

Use the five-minute technical defense described in component 10 after compiling the complete portfolio. Explain one architecture path, one calculation, one failure diagnosis, one safety decision and one unresolved limitation. Independently reproduce or explain a selected task as required; a spoken explanation alone cannot replace live evidence for a mandatory live skill.

### 10.4 Project acceptance register (blank)

| Project | Score /100 | Technical ≥16 | Tasks ≥16 | Reasoning ≥16 | Evidence ≥12 | Safety =10 | Required artifacts and critical gates | Reviewer/evidence IDs | Acceptance |
|---|---|---|---|---|---|---|---|---|---|
| P1 | — | — | — | — | — | — | Pending | — | Pending |
| P2 | — | — | — | — | — | — | Pending | — | Pending |
| P3 | — | — | — | — | — | — | Pending | — | Pending |

Use the project rubric record for detailed marks. A blank or unattempted item is pending, not an invented zero-valued measurement or actual learner score. A completed submission may still be rejected or require revision. Record acceptance only after the evidence and applicable evaluation requirements have been satisfied.

## 11. Troubleshooting, remediation and reassessment

Do not confuse a tool problem with a conceptual knowledge gap. Identify which capability was not demonstrated and what evidence is needed.

| Situation | Appropriate response | Relevant revision |
|---|---|---|
| CPU or RAM figures differ across host and guest | Identify scopes and definitions; record unknowns | Modules 05, 09, 15; component 02 |
| Synthetic restore hash differs | Preserve both files, verify source/algorithm/bytes, restore again to a fresh path | Modules 10, 14; component 05 |
| Local client cannot connect | Confirm own server readiness, bind address and permitted port; stop if access blocked | Modules 08, 13; component 06 |
| Wrong output but exit code zero | Verify expected behavior and selected interpreter; retain failed test | Modules 12, 18; component 09 |
| Memory and disk metrics rise together | Compare windows and alternative explanations; request discriminating evidence | Module 17; components 07–08 |
| A device fits the weight estimate but fails compatibility | Recheck backend, precision, working memory and headroom assumptions | Modules 15–16, 18; component 07 and P3 |
| A required tool is unavailable | Record the actual blocker; use supplied alternatives only for permitted conceptual objectives | Modules 00, 18 and applicable component |
| A report is polished but evidence is incomplete | Locate unsupported claims, gather fresh permitted evidence and re-review | Component 10 |

For each gap, use this record:

| Gap ID | Failed criterion and evidence | Upstream revision | Fresh practice or reassessment | Evidence required | Acceptance target | Status |
|---|---|---|---|---|---|---|
| P_-G-___ | ___ | ___ | ___ | ___ | ___ | Pending |

Preserve earlier attempts. Recalculate using new inputs when mathematical reasoning failed; repeat a fresh authorized procedure when a live skill failed. Correcting the text of a report without actually re-demonstrating a missing critical skill does not close that gap. Never lower a threshold to turn an unsuccessful attempt into an accepted project. Reassess only affected requirements and dependencies where appropriate; use component 13 for stage-level remediation and readiness.

## 12. Independent project preparation and completion checklist

Before beginning P1, answer these short preparation scenarios independently. They are unscored orientation prompts, not final assessment questions or extra project requirements.

1. You have a complete synthetic GPU inventory but no GPU in your training environment. Which capacity-planning and resource-interpretation objectives remain feasible, and which hardware claims would be unsupported?
2. A local request returned HTTP 200, but no evidence shows the server was stopped. Which project evidence requirement remains incomplete, and what safe observation is needed?
3. The supplied incident metrics return to target after a simulated rollback. You also restored a separate local synthetic file successfully. Explain the two different recovery claims and why neither proves actual production recovery.
4. Your proposed device-memory allowance is 7.5 GiB and estimated workload memory is 7 GiB. Identify two additional constraints that could make the recommendation unsuitable.
5. A project has 90/100 but task completion is 10/20. Explain the acceptance decision using Section 10. Do not average it with the other projects.

Discuss or check your reasoning against the route matrix, project summaries and rubric before proceeding. If you cannot defend the distinction between actual and supplied evidence, revisit component 10. The actual independent project tasks must use their own fresh inputs and full brief.

### 12.1 Per-project submission checklist

- [ ] Read the complete project brief and rubric before execution.
- [ ] Confirm authorization, workspace, prerequisites, safety boundaries and stop conditions.
- [ ] State the engineering question and acceptance criteria.
- [ ] Complete the specified independent tasks with fresh inputs where required.
- [ ] Record all applicable actual execution evidence and separately label conceptual/supplied results.
- [ ] Check units, calculations, diagrams and interpretations.
- [ ] Explain competing hypotheses or alternatives, assumptions and limitations.
- [ ] Preserve original synthetic data, verify positive/negative checks and clean up authorized resources.
- [ ] Assemble the required project-specific artifacts and report with traceable evidence IDs.
- [ ] Minimize and redact the review copy, including screenshots where used.
- [ ] Apply the rubric and record reviewer feedback or provisional self-review.
- [ ] Remediate deficiencies and verify acceptance against the original requirements.

### 12.2 Project-phase completion and stage handoff

The three-project phase is complete only when all three projects have separately met their acceptance requirements and the necessary practical evidence is available. A project that is merely attempted, submitted, or numerically scored above 80 is not automatically accepted. The project phase itself is only one part of Stage 0 mastery.

Once the project results are accepted, assemble and defend the integrated portfolio using [10-capstone-evidence-portfolio-and-technical-review.md](../10-capstone-evidence-portfolio-and-technical-review.md). Complete the [final knowledge assessment](../11-stage-0-final-knowledge-assessment.md) and [final practical assessment](../12-stage-0-practical-assessment.md) using fresh reviewer-selected variants. Project solutions are not the final assessment submissions. Under the roadmap's proposed rules, knowledge requires at least 80/100 and 7/10 per domain plus safety-critical correction; practical requires at least 85/100 and 70% of every task's available points, with all critical execution, safety, evidence and cleanup gates met.

Apply [13-stage-1-entry-criteria-and-remediation-plan.md](../13-stage-1-entry-criteria-and-remediation-plan.md), confirm the original Stage 0 and Stage 1 policies and prepare an authorized Linux lab plan. The immediate next stage is `02-Linux_Fundamentals/`, not the separate Python programming discipline. Do not declare readiness on the basis of reading, file development, project attempts or a single successful command.

**Current learner status:** not assessed by this guide. All checkboxes, records and worked scenarios are instructional materials or blank templates, not learner evidence.
