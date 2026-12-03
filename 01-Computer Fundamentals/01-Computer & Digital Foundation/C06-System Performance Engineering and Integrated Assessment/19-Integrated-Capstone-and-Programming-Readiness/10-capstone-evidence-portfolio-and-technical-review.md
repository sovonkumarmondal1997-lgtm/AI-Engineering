# 10 — Capstone Evidence Portfolio and Technical Review

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` (Stage 0) → `C06-System Performance Engineering and Integrated Assessment/` → `19-Integrated-Capstone-and-Programming-Readiness/`

**File:** `10-capstone-evidence-portfolio-and-technical-review.md`  
**Level:** foundational, integrated assessment preparation.  
**Suggested effort:** 2–4 hours for the initial portfolio assembly and technical review after the three projects; additional updates after assessments and remediation. This is the roadmap's planning allowance, not a deadline or a mastery criterion.

## 1. Purpose and learning outcomes

In the preceding components, you learned to investigate a computer system, interpret its architecture, verify files and program behavior, trace local requests, analyze resource metrics, reason about a synthetic incident and reconstruct a Python workspace. These activities produce useful information. A **capstone evidence portfolio** turns that information into a coherent, reviewable account of what you can explain and do independently.

A portfolio is not a folder full of screenshots, a certificate, or a collection of copied worked solutions. It is an organized set of artifacts, their context and interpretations, and the links that let a reviewer evaluate your claims. The important question is not how many files you have, but whether the evidence demonstrates the relevant competency safely and accurately.

By the end of this lesson you should be able to:

- distinguish observations, actual execution, supplied telemetry, synthetic examples, simulations, calculations, estimates, expected results, specifications and reviewer-confirmed conclusions;
- identify evidence provenance and explain what an artifact supports and what it cannot establish;
- organize all required Stage 0 artifacts using stable identifiers, versions, timestamps, units and scope;
- construct an evidence index and a requirement-to-claim-to-artifact matrix;
- identify missing execution evidence, weak claims, contradictory timestamps and missing negative tests;
- minimize and redact private information without changing the meaning of technical evidence;
- document an independently repeatable procedure and distinguish functional reproducibility from exact byte identity;
- prepare a concise technical report, defend findings, respond to review feedback and track remediation;
- distinguish the completion of a portfolio review from project acceptance, assessment results and Stage 1 readiness.

**Sequence:** You may create the portfolio structure after components 01–09, but the roadmap places the full technical review after Projects 1–3. Do not mark project sections complete until those projects have actually been attempted and accepted. Add the final knowledge and practical assessment records, remediation results and Stage 1 readiness evidence after their respective activities. An initial portfolio is therefore expected to contain pending records. This file teaches the review process; it does not administer the final assessments or replace the capstone acceptance rubric.

## 2. Prerequisite review and cross-module integration

### 2.1 Focused upstream revision

Revisit the relevant material rather than re-reading every lesson. The following names identify the Stage 0 module directories; use the existing module navigation to locate their lessons.

| Upstream module | Knowledge or evidence to bring | How it contributes to the portfolio |
|---|---|---|
| `00-Stage-0-Overview/` | Safe lab policy, progress and mastery tracking | Defines authorization, evidence gates and progression |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware/software/firmware and system model | Establishes context and terminology |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, encodings, binary/hex and units | Supports calculations and byte-level evidence |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Boolean logic, registers and state | Explains instruction-trace evidence |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, registers, PC and instruction effects | Supports architectural reasoning |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, RAM, locality and bandwidth | Supports diagrams and metric interpretation |
| `06-Storage-Devices-and-Data-Persistence/` | Storage capacity, performance and durability | Supports inventory, integrity and capacity analysis |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Boot, firmware, devices and interconnects | Explains system diagrams and compatibility |
| `08-Operating-Systems-and-Process-Management/` | Process, thread, scheduler and syscall | Supports own-process evidence |
| `09-Operating-System-Memory-Management/` | Virtual addresses, page faults and pressure | Supports incident and resource analysis |
| `10-Filesystems-Files-and-Data-Formats/` | Files, metadata, byte identity, hash and restore | Supports artifact identity and preservation |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Paths, standard streams and exit status | Makes execution records interpretable |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program versus process, runtime and interpreter | Supports functional verification |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Loopback, DNS, TCP, HTTP and TLS | Supports bounded network conclusions |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, privacy, credentials, integrity | Governs collection, retention and sharing |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host, guest, container, quotas and cost | Defines measurement scope and capacity limits |
| `16-GPU-and-AI-Accelerator-Architecture/` | VRAM, shared memory, precision and compatibility | Supports workload planning and qualified GPU claims |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Baseline, matched windows, hypotheses and reports | Supports evidence-based conclusions and review |
| `18-Developer-Workstation-and-Programming-Readiness/` | README, interpreter, venv and Git | Supports repeatable work and safe versioning |

### 2.2 Integration of components 01–09

| Component | Primary evidence expected from earlier work |
|---|---|
| 01 | Investigation charter, permission, scope, success and stop conditions |
| 02 | Inventory with source, units, scope and unknown fields |
| 03 | Number conversions, encoding/logic examples and complete ISA state trace |
| 04 | Software/privilege diagram and hardware/resource diagram with annotated paths |
| 05 | Actual file hash, mismatch, restoration, process lifecycle and program result evidence |
| 06 | Local success, missing-resource response, stopped listener and conceptual remote security trace |
| 07 | Five-resource metric dictionary, matched windows, calculations and candidate bottlenecks |
| 08 | Incident timeline, competing hypotheses, recovery target comparison and actual synthetic restore |
| 09 | Base interpreter identity, two environments, output/status controls, reconstruction and Git checks where available |

For each entry, ask whether you actually performed the activity or only studied an example. Record the distinction before you move any material into your evidence portfolio.

### 2.3 Admission questions

Without referring to the worked examples, explain:

1. Why does a matching SHA-256 digest not prove the factual correctness of an incident report?
2. Why can an HTTP 404 be returned by a reachable local server while the client program exits normally?
3. Why is a virtual environment not a security sandbox?
4. Why does a screenshot showing 75% VRAM occupancy not prove 75% GPU compute utilization?
5. Why can a successful restore of a synthetic file not prove sustained application recovery?
6. Why must host and guest observations be kept distinct?

If you cannot explain an item, revisit the linked component and the appropriate upstream module. Do not compensate by collecting more screenshots. If an activity was not permitted or a required tool was unavailable, record that gap; do not attempt an unsafe procedure just to fill the portfolio.

## 3. Evidence, provenance and engineering claims

### 3.1 Separate the objects of review

| Term | Meaning | Example |
|---|---|---|
| Requirement | A condition that must be demonstrated | Verify that a restored file matches the known-good reference |
| Artifact | An identifiable document, output, diagram or record | A redacted hash comparison and byte comparison |
| Evidence | Information in an artifact that is relevant to a requirement | Matching digests and a successful byte comparison of the specified files |
| Provenance | Where information came from, how it was produced, and under what conditions | Learner execution in an authorized sandbox, with timestamp and command version |
| Claim | A statement being evaluated | The restored fixture matched the reference at the time of testing |
| Interpretation | Reasoning connecting evidence to a claim | Both comparisons support content identity in this test |
| Limitation | A boundary on what can be concluded | The test does not establish independent backup availability after disk failure |
| Review decision | An evaluation against the requirement | Supported within scope; disaster recovery not assessed |

The artifact and the evidence are related but not identical. A screenshot is an artifact. Its visible content may or may not be adequate evidence for the requirement. A terminal screenshot with only a typed command and no result provides little support for successful execution. A complete-looking report may contain nothing more than an expected answer.

### 3.2 How evidence flows through a technical review

```text
Requirement and success criteria
               |
               v
Authorized procedure --> expected behavior (EXP)
               |
               v
Collect actual observations (OBS / RUN)
  or obtain supplied information (SUP / REF)
               |
               v
Identify input, time, scope, version, units and method
               |
               v
Store artifact; derive calculations (CALC) separately
               |
               v
State bounded claim + interpretation + limitation
               |
               v
Index and link evidence IDs --> requirement matrix
               |
               v
Technical review --> supported / partial / unsupported / pending
               |
               +--> fresh check or remediation if needed
```

A conclusion can be revised when new evidence arrives. Never silently replace a failed attempt with a passing one. Preserve the original approved record and link the correction and retest.

### 3.3 Evidence classifications used throughout Module 19

Keep the original roadmap's ten labels. They describe the basis of a record, not its quality or a score.

| Label | Meaning | Appropriate use | Cannot by itself establish |
|---|---|---|---|
| OBS | Direct observation | Relevant RAM value seen in an authorized monitor | Actual command execution or performance under other workloads |
| RUN | Actual command execution | Learner ran a hash tool and recorded output/status | Correct engineering outcome merely because it exited zero |
| SUP | Supplied diagnostic record | Original Project 2 telemetry and log packet | Live incident on the learner's workstation |
| SYN | Authored artificial example | Hypothetical workstation or fake log designed for practice | Real device specifications or actual events |
| SIM | Controlled model or simulation | A modeled recovery sequence | Recovery of a production service |
| CALC | Arithmetic or conceptual computed result | 600 operations / 30 s = 20 operations/s | Independently measured throughput |
| EST | Estimate with explicit assumptions | Model memory or hypothetical cost | Actual usage, vendor price or achieved speed |
| EXP | Expected result | Expected greeting or HTTP status | That execution occurred |
| REF | Sourced specification | Manufacturer-published memory capacity for an identified variant | Actual availability, compatibility or workload performance |
| REV | Reviewer-confirmed conclusion linked to evidence | Reviewer validates a restoration claim using appropriate records | New measurements or independent execution not performed |

Record published benchmark results as REF with subtype `published benchmark`, source, workload, version and test conditions, not as your own measured performance or as a theoretical peak specification. Record conceptual instruction traces as CALC or SIM as appropriate, not RUN on physical hardware. A program run on synthetic input can legitimately produce RUN evidence; the input remains SYN. A calculation derived from SUP is CALC linked to SUP; the arithmetic does not transform supplied telemetry into observed telemetry.

Use `not observed`, `pending`, `failed`, `not applicable (reason)` or `unavailable (reason)` instead of inventing a value. These are statuses, not new evidence types. Zero is a measured or calculated value, not a substitute for missing information. A missing mandatory capability remains pending or failed; it cannot be waived merely by choosing a label.

### 3.4 Evidence quality versus quantity

Assess each artifact against these dimensions:

| Dimension | Review question |
|---|---|
| Relevance | Does this record directly address the stated requirement? |
| Provenance | Who or what produced it, under which scope and conditions? |
| Accuracy | Are values, units, definitions, calculations and interpretations correct? |
| Completeness | Are relevant inputs, actual outputs, errors, negative controls and cleanup included? |
| Integrity | Is the artifact identifiable and protected from unexplained modification? |
| Reproducibility | Can an authorized reviewer repeat or evaluate the stated procedure? |
| Independence | Was the work performed by the learner, and is review genuinely independent? |
| Safety and privacy | Was collection permitted, minimized and redacted appropriately? |

These are formative review dimensions, not an alternative scored rubric. Ten copies of the same output add little independent support. One correctly scoped record with a matched baseline, exact procedure and negative control is usually more useful than ten unexplained screenshots.

### 3.5 What integrity does and does not mean

SHA-256 computes a 256-bit digest, commonly represented by 64 hexadecimal characters. Matching digests against a trusted reference provide strong evidence of byte identity under normal integrity-check assumptions. An exact byte comparison of two available files checks their equality directly. A digest cannot establish whether a claim inside those bytes is true, whether the author performed a test, or whether a reference is trustworthy. A digest stored alongside a file can itself be changed, so preserve the reference through an authorized trusted record. A screenshot hash authenticates neither the underlying measurement nor the screenshot's origin.

A redacted copy is a different artifact. Its bytes can differ, so give it its own identity or digest, and record which source version it derives from. Do not compare a redacted file's digest to an unredacted reference and treat the expected mismatch as evidence of corruption. Conversely, a matching digest does not mean a file is safe to share.

## 4. Design the portfolio structure and lifecycle

### 4.1 Separate curriculum from learner artifacts

The original curriculum directory and its 19 files remain unchanged. Create a new private, authorized evidence workspace outside the curriculum, using an existing local file manager or editor. The names below are suggested learner-output names, not additional curriculum files and not a claim that these artifacts already exist.

```text
capstone-evidence-LAB-A/                 # illustrative learner workspace
├── private-working/                    # restricted; never shared or staged
│   ├── raw/                            # only necessary, authorized originals
│   ├── attempts/                       # failed attempts and revisions
│   └── private-index.md                # exact local details where permitted
└── review-copy/                        # minimized, separately checked copy
    ├── README.md                      # navigation, status and scope
    ├── evidence-index.md
    ├── requirement-matrix.md
    ├── 01-context-and-inventory/
    ├── 02-digital-trace-and-architecture/
    ├── 03-file-terminal-process-and-network/
    ├── 04-resource-and-incident-analysis/
    ├── 05-workspace-verification/
    ├── 06-projects/
    ├── 07-assessments-and-readiness/
    ├── technical-report.md
    ├── redaction-checklist.md
    ├── revision-log.md
    ├── review-notes.md
    └── remediation-register.md
```

Use a unique folder name and avoid overwriting an existing portfolio. Keep the private-working area outside any optional Git repository. The review-copy is not automatically public: it still needs approval before sharing. Do not package the raw area with the review copy, and do not copy an entire workspace, `.git` directory, Python environment, downloads folder or home directory into the portfolio. If storage access restrictions cannot be ensured, retain only non-sensitive synthetic material and seek an approved alternative.

### 4.2 Stable identifiers and versions

Use the IDs already present in your earlier notes (for example, W-06 from component 09 or E-N02 for a network record). If the same ID was used independently in multiple lessons, qualify it rather than silently overwrite one item: `M19-06/E-N02` and `M19-P1/E-N02` are distinct. Maintain an alias table if earlier reports use the shorter form. Use one canonical ID for each item; a revised copy can use a suffix such as `-v02` with a `supersedes` relationship. Do not reuse an ID for a different observation.

Example artifact name (suggested): `M19-05-E-F03-v01.txt`. Its identifier is not proof of the activity. The evidence register must specify the actual content and source. Names should not contain personal identifiers, machine names or credentials.

Use separate attempt numbers for a fresh run (`A01`, `A02`) and version numbers for revisions of the documentation (`v01`, `v02`). Rewording a report is not a fresh practical execution. If new measurements are collected, create new evidence IDs and link them to the earlier attempt. A failed result remains part of the history, marked superseded or resolved only after valid corrective evidence.

### 4.3 Record enough context for future review

Every important record needs an observation time or measurement window and a collection time if different. Include the timezone or UTC offset; a date alone may be inadequate for relating events. For a supplied record that provides only a clock time, preserve that fact instead of inventing a date. Normalize timestamps for comparison only when the timezone is known. Clock alignment and measurement-window alignment are separate questions: two timestamps can appear comparable yet describe different sampling periods.

Document the platform, shell, tool version, relevant scope (host, guest, container, own process or fixture), input identity, exact command/procedure, observed outcome and units, expected outcome, interpretation, and limitations. Preserve the metric definition and interval when deriving a rate. A snapshot is not a time series. A tool's displayed label may not have the same meaning on another OS.

Example (CALC, illustrative): an event labeled 15:30:00+05:30 corresponds to 10:00:00 UTC on the same date (subtract five hours and thirty minutes). It does not necessarily describe the same event as another record at 10:00:00Z: check the source and clock accuracy. If the offset is unknown, mark the comparison unresolved.

### 4.4 Minimum inventory of artifacts

The following matrix is the portfolio coverage contract for this lesson. It maps deliverables to their original components or later projects. Do not fill a row with a copied solution simply because the underlying file has not yet been developed or the activity is incomplete.

| Portfolio area | Required material | Expected evidence basis / stage |
|---|---|---|
| Navigation and charter | README, objectives, scope, permission, workload, acceptance and stop rules | Component 01; authored charter and actual scope record |
| System inventory | CPU, RAM, storage, GPU, OS, environment, units and sources; unknown fields | Component 02; OBS/RUN or SUP for explicit conceptual alternative |
| Digital representation | Independent binary/hex, signed, logic and encoding calculations | Component 03; CALC and learner reasoning |
| Instruction trace | Initial conditions, PC, registers, memory, changed state and assumptions | Component 03; CALC/SIM conceptual trace |
| Architecture | Two annotated diagrams; boot, privilege, translation, resource hierarchy and optional GPU path | Component 04; conceptual models grounded in inventory |
| File and filesystem | Original/copy/changed/restored identity, sizes, hashes, byte comparison | Component 05; actual RUN for mandatory execution |
| Terminal and processes | Exact commands, streams/status, own process start/stop, cleanup | Component 05; actual RUN/OBS |
| Networking and security | Local success, missing path, post-stop failure; remote HTTPS conceptual trace | Component 06; actual RUN for local checks; conceptual remote trace |
| Resources and performance | CPU, memory, storage, network, GPU definitions and windows, calculations, hypotheses | Component 07; OBS/SUP/CALC/EST as appropriate |
| Incident | Timeline, symptom, impact, hypothesis matrix, rollback plan, recovery targets, actual local restore | Component 08 and Project 2; SUP/CALC plus separate RUN |
| Python workspace | Interpreter identity, two distinct environments, controls, reconstruction and safe Git evidence | Component 09; actual RUN; optional tools clearly marked |
| End-to-end project | Independent investigation, evidence index, report and acceptance | `Projects/01-end-to-end-computer-system-investigation.md` |
| Incident project | Independent analysis and restoration, limitations and acceptance | `Projects/02-workstation-incident-simulation-and-recovery.md` |
| Capacity plan | Workload assumptions, CPU/GPU/RAM/storage/network, compatibility, cost, headroom, alternatives, recommendation | `Projects/03-ai-workstation-capacity-planning-case-study.md`; REF/SYN/EST/CALC, not a benchmark |
| Project assessment | Three separate rubric records with evidence IDs and reviewer status | `Projects/capstone-acceptance-rubric.md` |
| Technical review | Evidence index, matrix, report, redaction checklist, revision and review notes, defense | Component 10 |
| Knowledge assessment | Actual question IDs, scores, domain gaps and reassessment | Component 11; pending until administered |
| Practical assessment | Actual task evidence, negative checks, cleanup, scores and reviewer | Component 12; pending until performed |
| Remediation and readiness | Gap register, prior/new evidence, retest results, official policy check and handoff | Component 13; pending until prerequisites are verified |

Command outputs and screenshots belong to the relevant area, not a detached gallery. Technical assumptions, limitations, diagnostic hypotheses and engineering recommendations must be linked to the corresponding artifacts and report claims. The portfolio grows as subsequent activities are completed.

## 5. Build an evidence index and a requirement matrix

### 5.1 Evidence register template

Create `evidence-index.md` in the review area. Use an authorized private index when details cannot safely appear in the review copy. The following is blank and must be filled with actual records or explicitly identified supplied records.

| Evidence ID/version | Type | Time/window, timezone and scope | Procedure/input/tool version | Result and unit | Interpretation | Limitation/redaction | Linked requirement | Artifact relative path |
|---|---|---|---|---|---|---|---|---|
| E-___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

If the table becomes too wide, use one record per Markdown heading. Keep the same fields. The expanded record can hold expected versus actual, stdout/stderr, exit status, reviewer status, source ID, derivation formula, correction history and an optional digest.

```text
Evidence ID / version:
Evidence type / subtype:
Activity / attempt:
Produced by: [learner / supplied packet / reviewer / other authorized role]
Observation time or window and timezone:
Collection time if different:
Platform, shell, tool version and scope:
Input/fixture identity and procedure (exact private record where permitted):
Expected result:
Actual result or supplied value and units:
stdout / stderr / exit status (where applicable):
Interpretation and linked claim:
Limitations / unavailable fields:
Artifact path and version:
Derived from / supersedes:
Redaction status and scope:
Optional integrity digest and trusted reference:
Linked requirement(s):
Review status and reviewer role:
```

Store local paths relative to the approved evidence root where practical. Open the exact artifact from the index to ensure the link resolves. Do not invent paths for artifacts that do not exist; put `pending — not collected` in the path field instead. A path alias in a report is not an executable command: the private reproduction record must explain how to resolve it safely.

### 5.2 Requirement-to-evidence matrix

A matrix answers a different question from an index. The index answers “what is this evidence?” The matrix answers “does the requirement have adequate support?” Multiple pieces of evidence may be needed for a requirement, and one artifact may support several requirements if each use is justified.

| Requirement ID | Acceptance requirement | Claim | Evidence IDs | Basis / required type | Status | Gap / next action |
|---|---|---|---|---|---|---|
| R-FILE | Restored fixture matches reference | ___ | ___ | Actual RUN, original/mismatch/restore and byte comparison | Pending | ___ |
| R-NET | Local service lifecycle and response cases | ___ | ___ | Actual RUN/OBS, 200/404/post-stop | Pending | ___ |
| R-WS | Fresh environment reconstructed and behavior checked | ___ | ___ | Actual RUN, identity and positive/negative controls | Pending | ___ |
| R-CAP | Capacity estimate with explicit constraints | ___ | ___ | SYN/REF/EST/CALC | Pending | ___ |

Use status values `supported within scope`, `partial`, `unsupported/contradicted`, `pending`, or `not applicable (justification)` for formative claim review. These statuses are not official project scores. Only the relevant rubric or assessment can determine acceptance. For a complete requirement, review all critical evidence items, not merely the most favorable one.

### 5.3 Worked claim-to-artifact example: local HTTP

The following is an **invented example (SYN)** of how to document a future local execution. It is not the learner's RUN evidence, even though it describes plausible curl behavior.

| Example field | Illustrative value |
|---|---|
| Evidence ID | E-N02 (example only) |
| Type | SYN; expected example of a RUN record |
| Time/scope | Example 2026-01-15 10:05:00+05:30; LAB-A, own loopback fixture |
| Procedure | `curl --noproxy '*' --max-time 3 -i http://127.0.0.1:8765/missing.txt` |
| Example result | HTTP 404, native curl status 0 without `--fail` |
| Interpretation | An HTTP response was received for the missing path in this example |
| Limitation | No evidence of public DNS, external routing, TLS or general service health |
| Linked requirement | R-NET, missing-resource check only |

A future actual record must include real timestamp, tool version, path or safe alias, corresponding server readiness and execution result. Record success and post-shutdown failure separately. A 404 does not mean that the TCP connection necessarily failed; it is an HTTP response. Exit zero from curl without `--fail` can coexist with an HTTP error response. This one case does not satisfy the entire lifecycle requirement.

**Weak claim:** “The Internet and the network are working.”  
**Bounded claim, after actual execution:** “The authorized local fixture returned HTTP 404 for the specified missing path during the recorded request; the client exit status was zero.”  
**Remaining evidence:** independent success and post-stop request, own-process cleanup, and separately conceptual remote security trace.

### 5.4 Worked claim-to-artifact example: recovery and capacity

Use Project 2's original SUP values, not measurements of your device:

| Recovery target | SUP result | CALC comparison |
|---|---:|---|
| Successful operations ≥90/s | 98/s | Meets by 8/s |
| p95 latency ≤120 ms | 110 ms | Meets by 10 ms |
| Error rate ≤2% | 2% | Meets exactly; zero margin |

If the offered rate was 100 operations/s and failures were 2/s, error rate = (2 / 100) × 100 = 2%. The numerator and denominator have the same units and measurement interval. This supports a claim about the supplied recovery window, not sustained recovery or a verified cause. Record three SUP values and the CALC comparisons, link the original incident packet and keep local-file restoration RUN evidence separate.

For the capacity plan, the claim “16 GiB GPU required” is too strong without specific assumptions. The roadmap's synthetic workload uses 3 billion parameters at two bytes each (FP16), an additional 2 GiB, and a 20% reserve. The estimated device requirement is 6,000,000,000 / 2^30 + 2 ≈ 7.588 GiB. An illustrative 8 GiB device allows 8 × 0.8 = 6.4 GiB under the reserve rule, so that option does not pass this simplified FP16 capacity test. A 16 GiB option allows 12.8 GiB and passes the memory test, but the original hypothetical ₹60,000 cost exceeds the ₹50,000 budget. These are SYN assumptions and CALC/EST results. They do not prove a model needs exactly 16 GiB or that a particular device runs it correctly. Record workload revision, precision, overhead, reserve, compatibility and price assumptions; retain alternate hypotheses and options. Actual hardware measurements and model quality are outside this estimate.

## 6. Privacy, redaction and safe version management

### 6.1 Collect only what the requirement needs

Minimize collection before considering redaction. For example, record CPU architecture and logical processor count rather than a full machine inventory that contains serial numbers. Use a short, relevant log excerpt rather than a full system log. Restrict the evidence folder to the authorized learner and reviewer. The review copy should retain enough information to evaluate the conclusion but no unnecessary personal or system identifiers. If a result cannot be safely collected or shared, mark the relevant capability pending and seek an approved alternative.

| Information | Safe handling |
|---|---|
| Usernames, machine names, Wi-Fi SSIDs, serial numbers, MAC addresses, non-loopback addresses | Omit unless strictly necessary and authorized; use stable aliases in review copies |
| Private absolute paths | Use `[LAB-A]`, `[BASE]` or another consistent alias while preserving relevant relative paths |
| Passwords, tokens, API keys, SSH private keys, authentication cookies | Never use real secrets in an exercise or include them in evidence; do not collect them |
| Customer data, third-party logs or unrelated records | Do not inspect or collect them for this capstone |
| Hardware/software versions, relevant units, status codes | Retain the non-sensitive fields needed to interpret the evidence |
| Screenshots | Capture only the required area; inspect all visible text and any metadata before authorized sharing |
| Raw artifacts | Preserve only authorized, necessary material in restricted storage; never publish the raw working folder |

Do not include environment-variable dumps, account details, credential-bearing URLs, private command history or unrestricted network/process listings. Do not share a home directory or a complete archive of your workstation. No public repository, external upload, administrative access, extra hardware or paid cloud service is required.

### 6.2 Redaction is not evidence manipulation

Redaction removes information that is unnecessary or unsafe to disclose, while preserving the technical facts needed for a reviewer. Changing 404 to 200, deleting a failed attempt, rounding an error rate down to make it pass, or removing the environment distinction changes the meaning of evidence and is not legitimate redaction.

For plain text, create a new copy, replace identifiers with consistent placeholders and reopen the copy. Keep the original unmodified in private storage only if the collection itself was authorized and safe. If the original accidentally contains an actual credential, stop, restrict access and notify the owner for the approved revocation/rotation and cleanup process; do not continue copying it for educational purposes. Do not assume deletion from the visible file, editing history or adding an ignore rule removes a previously exposed secret from all locations.

For images, prefer a newly captured minimal screenshot or a sanitized text transcription. If an image must be redacted, use an approved method that produces a flattened output with the sensitive pixels actually removed or replaced. A movable overlay, transparent annotation, reversible edit or blur alone is not a reliable way to conceal readable information. Inspect the exported image, metadata, filename, other layers/attachments where relevant, and the surrounding screen. Do not claim metadata was removed if it was not checked. Keep the redaction record separate from the raw file, and never publicly upload either to a third-party redaction service for this exercise.

### 6.3 Worked redaction example — synthetic data only

Create two new plain-text documents using an existing editor in a fresh disposable folder. These values are deliberately artificial. Use only the following example rather than copying a real account or token. Save the first as `example-original.txt` and the second as `example-review.txt`. The labels `SYN` apply to the contents; a real execution of a hash command on either file is RUN evidence of the hashing exercise only.

Original fixture:

```text
source_type=SYN
host=DEMO-HOST
user=DEMO-USER
path=/example/DEMO-USER/lab/.venv-check/bin/python
secret_placeholder=FAKE-EXAMPLE-NOT-A-CREDENTIAL
python_version=3.13.5
fixture=hello.py
stdout=Hello, Stage 0!
exit_status=0
```

Review fixture:

```text
source_type=SYN
host=[LAB-A]
user=[USER]
path=[LAB]/.venv-check/bin/python
secret_placeholder=[REDACTED]
python_version=3.13.5
fixture=hello.py
stdout=Hello, Stage 0!
exit_status=0
```

The example shows a Unix-like path to a Python executable, not a path that you should run. The version and status are fictional values in this fixture, not your installed version or a test result. Notice that `.venv-check` and `hello.py` remain visible, along with the example version, output, exit status and evidence classification. These are relevant for verifying the meaning of the claim. The identity fields are not needed in the review copy.

Optional integrity check using the hashing tools from component 05 (only inside this new folder, after confirming the filenames and contents):

| Platform | Commands, run individually |
|---|---|
| Linux | `sha256sum example-original.txt` and `sha256sum example-review.txt` |
| macOS | `shasum -a 256 example-original.txt` and `shasum -a 256 example-review.txt` |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 -LiteralPath ./example-original.txt` and `Get-FileHash -Algorithm SHA256 -LiteralPath ./example-review.txt` |

Record actual digests, tool version if available and status. For native commands on Unix shells, `echo $?` immediately after each command records the status; on PowerShell, `$LASTEXITCODE` applies to native commands, not cmdlets. Check the actual output and errors of `Get-FileHash` and record cmdlet success using `$?` immediately after it if needed. Do not mix cmdlet success with a numeric native exit status. Expected result: the two different contents have different digests (barring a cryptographic collision); verify the actual result rather than copying a hash from this lesson. Different encodings and newline conventions can also change bytes. No expected digest is supplied here because the editor's exact byte representation may differ.

The check does not prove redaction is complete. Open `example-review.txt` and check the values and technical meaning manually. Record the two versions separately. An actual digest matching a trusted reference can help detect a later change, but it cannot certify privacy or truth. If a hashing tool is unavailable, do the text comparison and record the integrity test as pending. Do not download an unfamiliar tool to complete this practice.

### Redaction checklist template (complete for each review copy)

| Check | Actual result / evidence ID | Status / corrective action |
|---|---|---|
| Collection is authorized and limited to the stated purpose | ___ | ___ |
| No real credentials, third-party records or unrelated private data collected | ___ | ___ |
| Host, user, network and path identifiers omitted or consistently aliased | ___ | ___ |
| Technical values, scope, units, failure states and source classification preserved | ___ | ___ |
| Text, screenshot pixels, filenames and available metadata checked | ___ | ___ |
| Original and redacted versions separately identified; optional digest distinguished | ___ | ___ |
| Index resolves to approved review artifacts, not raw paths | ___ | ___ |
| Staged paths and diff checked if Git is used; raw folder outside repository | ___ | ___ |
| Recipient and sharing scope authorized; no public upload required | ___ | ___ |
| Unresolved issues corrected and review copy rechecked | ___ | ___ |

Record `not applicable` with a reason for an optional item such as Git when it is not used. If a necessary check cannot be performed, keep sharing approval pending. A completed checklist is a record of the actual review, not a guarantee that every possible disclosure risk has been eliminated.

### 6.4 Optional Git workflow (review-copy only)

Git can help track changes to reviewable Markdown and other explicitly selected artifacts. It does not replace file permissions, redaction, backups, evidence classification or the assessment rubric. Work without Git if it is not already approved and available; a manual revision log is sufficient for this lesson's documentation task. This does not waive any separate requirement in a later project or assessment.

If you use Git, create a new local repository only in an approved, fresh sanitized review-copy directory that is not inside an existing repository. First use the file manager and the repository checks taught in component 09 to confirm the scope. Never initialize a repository in the private raw evidence folder or your home directory. Ensure the files `README.md` and `evidence-index.md` already exist in this new review-copy directory and contain only synthetic or approved redacted content. If a repository exists elsewhere, do not modify it for this exercise. Do not set up a remote.

Run individually from the authorized review-copy directory, checking output at each step:

```sh
git init
git status --short
git add -- README.md evidence-index.md
git diff --staged
git status --short
```

These Git commands use the same native argument forms in Unix-like shells and PowerShell. Confirm the displayed repository scope is correct and the explicitly staged content is suitable for the approved review. `git diff` without `--staged` ordinarily shows unstaged tracked changes; `git diff --staged` shows changes selected for the next commit relative to HEAD (or all staged changes if the repository has no commit). Review the staged paths and content, not only the status summary. An empty diff is not proof that all files are safe: untracked, ignored or already committed content may not appear. Never run `git add .` on an unreviewed portfolio or force-add excluded material. No commit or push is required; a local commit is optional only after review and with approved local identity, as in component 09. Do not change global Git configuration.

An optional `.gitignore` may exclude generated artifacts such as `.venv/`, `.venv-check/`, `__pycache__/`, `.env` and `evidence-private/` if those names could arise in your authorized workspace. The private-working area should still remain physically outside the repository. Ignore rules affect untracked paths; they do not remove already tracked files or erase history. Do not create a real secret to test the rule. If you accidentally expose a secret, stop and follow the owner-approved response; do not perform history rewriting or remote actions as a Stage 0 exercise.

### 6.5 Retention and closure

Use the authorized retention rules for your learning environment. Keep the minimal artifacts needed to demonstrate the work, preserve synthetic originals and failed attempts relevant to review, and avoid keeping unnecessary private logs indefinitely. Confirm the review copy contains only approved material. Do not delete someone else's records, original assessment evidence, or files governed by a retention policy. Remove only your disposable practice artifacts if authorized, after review and preservation of required evidence. Close your own temporary programs normally; review evidence locally rather than exposing a web service for sharing. If unsure which files are safe to remove or share, stop and consult the owner.

## 7. Reproducibility and evidence validation

### 7.1 What it means to repeat a task

Repeatability here means being able to repeat a defined procedure within a declared environment and compare the result with a stated acceptance condition. An independent reproduction means another authorized person (or a clearly documented independent learner attempt when the task is about learner mastery) follows a sufficient procedure and generates fresh evidence; distinguish those roles. Re-reading your own answer or rerunning a copied command without understanding is not an independent defense.

For an exact-byte fixture, compare bytes and the associated digest. For a Python program, compare the required stdout, stderr and exit status while also checking interpreter identity and dependencies. For performance, compare definitions, workload and time windows; a new run need not yield an identical latency. Reconstruct the environment rather than copying a generated virtual environment directory. A functional match in two environments is not proof of byte-for-byte identical builds, universal reproducibility or security isolation.

| Activity | What to keep constant or declare | What to compare |
|---|---|---|
| Hash/restore | Original byte sequence, algorithm and safe file paths | Known-good vs restored bytes, mismatch control, no lost originals |
| Instruction trace | ISA, initial register/memory state, address alignment, instruction width | Every architectural state transition; no live CPU claim |
| Local request | Own loopback binding, path, readiness, client options and process lifecycle | HTTP status, body where relevant, native status and cleanup |
| Resource metrics | Metric definition, units, workload and matched time intervals | Rates, latency, pressure and plausible alternatives; not exact repeat by assumption |
| Python workspace | Base interpreter/version, source identity, venv procedure, dependency policy | Prefix distinction, expected/actual outputs/status, reconstruction |
| Capacity estimate | Model size, precision, overhead, reserve, units, cost assumptions | Arithmetic and feasibility; not achieved throughput |

### 7.2 Reproduction recipe template

```text
Task and linked requirement:
Authorized platform / shell / scope:
Prerequisites and approved tool versions:
Input identity and synthetic-data convention:
Fresh workspace and safe path assumptions:
Procedure (actual commands or paper calculation):
Expected result, including negative cases:
Observed result and evidence ID(s):
Comparison method and success criteria:
Cleanup / stop conditions:
Known limits and differences from previous attempt:
Reproduction outcome: [pending / matches / differs / blocked]
Reviewer / executor role and date:
```

If a tool is missing, record what could not be repeated. Use a paper trace or supplied case only for the knowledge objective it can actually assess. Do not silently substitute a simulated network response for a real request, or a printed expected greeting for program execution. Missing mandatory execution evidence remains pending. No special hardware is required to assess conceptual GPU or capacity reasoning.

### 7.3 A small mathematical check on portfolio coverage

A completeness ratio can help plan remediation, but is not a mastery score. Suppose an illustrative matrix has 12 requirements: 8 supported, 2 partial and 2 pending. Count only the supported requirements as complete for this informal coverage measure:

```text
Coverage (%) = (number of supported requirements / total applicable requirements) × 100
             = (8 / 12) × 100
             ≈ 66.67%
```

The numerator and denominator are counts of requirements, not points. Partial and pending items do not contribute to the numerator. A genuine non-applicable requirement can be excluded only with a justified scope decision consistent with the applicable policy. If no requirements apply, the ratio is undefined; do not report 100%. Even if 11 of 12 requirements are supported (about 91.67%), a missing mandatory workspace or safety requirement blocks the corresponding mastery gate. Do not use this ratio as a substitute for project or assessment thresholds. Recompute it only after actual evidence changes.

## 8. Guided practical activity — assemble and audit your portfolio

**Objective:** build a traceable, safe initial portfolio and prepare it for a full technical review after the projects. This is a component-level activity; it is not the final project, knowledge assessment or practical assessment.

**Tools:** an existing approved plain-text editor and file manager; optional existing Git, calculator and hash utility. Use the current authorized workstation, or a permitted offline environment. No installation, remote service, administrator privilege or system configuration change is required.

### Step 1 — Check permission and readiness

Retrieve your component 01 charter and stage policies where available. Confirm your evidence workspace is private and authorized, your data is synthetic or explicitly approved, and no unrelated files will be inspected. Decide whether you can complete actual local documentation and integrity checks. If not, use a paper portfolio design and mark execution pending. Write the scope, exclusion rules, tools, stop conditions and intended reviewer role. If a real security or data-loss issue appears, stop and escalate rather than conducting an incident investigation as part of the portfolio.

### Step 2 — Make a new workspace and README

Use the suggested structure in Section 4.1 or an equivalent local structure that preserves all required artifact categories. Keep private and review copies separate. Create a short README containing navigation, stage/module identity, scope, evidence-label legend, current status, known limitations and links to the index, matrix, report, revision log and remediation register. Do not claim project acceptance or a completed stage.

### Step 3 — Inventory and select existing evidence

Use the Section 4.4 coverage contract. For each earlier component, locate the actual artifact if available, confirm it was created by the learner or label its source, and check that it has necessary context. If a record does not exist, create a pending row, not invented output. Use a minimal authorized excerpt of any necessary command output and retain the full safe context privately only if needed. Include negative controls, not merely successful examples. Preserve original names and identities when referencing curriculum files.

### Step 4 — Classify and index

Populate the expanded record or index table. Give each artifact a stable ID, type, scope, source, timestamp or supplied-window description, and relevant method. Link each CALC or EST to its source values and assumptions. Label the two synthetic redaction example files as SYN if you include them as practice artifacts. Hash outputs obtained locally are RUN for that exercise; they are not evidence that the sample Python program ran. Record the actual commands, statuses and scope for any optional tests.

### Step 5 — Map claims and test negative cases

Create a matrix with at least one claim for each available component, then fill pending project and assessment rows. Review the file integrity, process/network and workspace gates first because these require actual execution evidence. Check original/reference and changed/restored file identities, local success/404/post-stop results, and two independently created Python environments with positive and negative tests. If the evidence contains only expected outputs or supplied values, leave those requirements pending. Revisit the original component for a safe, fresh test if appropriate.

### Step 6 — Make a redacted review copy

Perform Section 6.3 with synthetic values first. Inspect the actual review copy for identifying information, file metadata, private paths, sensitive screenshots and unintended included directories. Do not copy restricted data into the review-copy simply to redact it later. Record any omissions and how aliases map to distinct objects without exposing private values. Open every document referenced by the index and verify that the review copy preserves the claim and its limitations. If Git is approved, perform the optional workflow on the sanitized review directory only. If any sensitive content is detected, stop sharing, correct the authorized copy and repeat review.

### Step 7 — Assemble report and review record

Use the report structure in Section 9. Summarize findings, use evidence IDs to support them, and identify unresolved gaps. Compare your matrix to the coverage contract. Check the version, calculations and timestamps, and verify at least one artifact independently through a fresh, safe attempt. Preserve the original and link the new attempt; do not manufacture a successful record. If the three projects are not completed, record the initial portfolio as in progress. Schedule the full defense after project completion under the learning sequence.

### Step 8 — Review and prepare the next update

Ask an authorized reviewer to choose one evidence item and one claim without telling you which in advance. Demonstrate the appropriate procedure or reasoning, explain the limitations, and record their decision. If no reviewer is available, carry out a self-review and explicitly label it provisional; do not call it independent review. Complete the revision and gap records and retain the current snapshot. After each project and assessment, update the matrix and report using the actual results. Do not assume review success from completing these steps alone.

**Expected deliverables:** private working and minimized review areas; README; evidence register; requirement matrix; redaction checklist; technical report; revision log; review notes; remediation register; a fresh reproduction or explicit blocker; and clearly pending rows for activities not yet performed. These are expected outputs, not confirmation of learner execution.

## 9. Technical reporting and communication

### 9.1 Report structure

An engineer who did not attend the investigation should understand the objective, why the observations matter, what decisions are justified, and what remains unknown. The report summarizes and links the evidence rather than duplicating every raw output. Separate factual findings from recommendations. Use concise language, consistent units and bounded conclusions.

| Report section | Required content |
|---|---|
| Executive summary | Purpose, scope, main findings, status, critical blockers and next step |
| System context and authorization | Workload, relevant hardware/software, environment scope, permissions and exclusions |
| Acceptance requirements | Expected functional outcomes, baseline, target definitions and relevant rubric criteria |
| Architecture and trace | Two conceptual diagrams, inventory references, digital representation and instruction reasoning |
| Investigation methods | Tools/versions, input identities, time windows, commands, safety measures |
| Findings | Actual observations separately from supplied data, estimates and expected results |
| Calculations | Formula, values, units, assumptions, result, interpretation and source IDs |
| Diagnosis and recovery | Timeline, competing hypotheses, supporting/contradicting evidence, rollback and verification |
| Capacity and compatibility | Workload assumptions, device/host constraints, options, costs, conditional recommendation |
| Workspace | Interpreter and environment identity, positive/negative behavior, reconstruction and Git status if relevant |
| Project and assessment status | Actual rubric decisions or pending, actual scores only after assessment |
| Limitations and risk | Scope, missing tools/evidence, uncertainty, privacy and safety restrictions |
| Next actions and remediation | Criterion-level gaps, safe checks, retests, responsible role and status |
| Evidence index | Stable IDs, versions, paths and reviewer status; reference the existing index |

Do not invent an incident impact, hardware specification, environment version or project result. The report can be an initial draft with explicit pending sections. A completed report can honestly conclude that the evidence is insufficient to establish readiness.

### 9.2 Worked concise report excerpt (SUP/CALC only)

**Objective:** evaluate whether the supplied P2 recovery window meets the stated teaching targets and explain the strongest causal candidate.

**Context:** synthetic data preparation workload; three 60-second windows, offered rate 100 operations/s in each. Supplied configuration revision B changes workers from 2 to 12 and a later simulated rollback restores revision A. No real service is involved.

**Findings:** successful throughput changes from 99 to 64 to 98 operations/s; p95 latency changes from 95 to 420 to 110 ms. Incident throughput decline = (99 − 64) / 99 × 100 ≈ 35.35%. Incident p95 ratio = 420 / 95 ≈ 4.42. The source is the supplied P2 record; these are not measurements from a workstation. The recovery window satisfies all three teaching targets, including error rate exactly at 2%. 

**Interpretation:** reduced available memory, elevated swap-in and increased storage latency coincide with increased worker concurrency. Memory pressure and paging are a leading candidate mechanism; independent disk delays and remote dependency behavior remain possible. Per-worker attribution and sustained recovery evidence are missing. An actual local synthetic-file restoration, if performed, establishes a different claim and must have its own RUN evidence.

**Next steps:** request additional authorized, matched-window measurements to distinguish mechanisms; verify functional behavior and sustained targets before claiming real recovery. Project acceptance and learner mastery are pending. The example deliberately omits fabricated evidence IDs for nonexistent learner artifacts; your report must link actual records when they exist.

### 9.3 Communicate uncertainty precisely

| Avoid | Prefer when supported |
|---|---|
| “The CPU is the bottleneck because it is busy.” | “The measured busy time is elevated in this window; per-thread or quota evidence is needed to identify the limiting resource.” |
| “GPU has no memory usage.” (tool missing) | “Dedicated GPU memory not observed; tool unavailable.” |
| “The project passed because the report exists.” | “Report produced; rubric acceptance pending until execution and review evidence is available.” |
| “Root cause proven by rollback.” | “Recovery after rollback supports the hypothesis; competing explanations and attribution remain unresolved.” |
| “Python environment is secure.” | “The project-local venv was verified for dependency isolation; security isolation was not assessed.” |
| “The 404 proves Internet connectivity.” | “The local fixture returned an HTTP response; external DNS and TLS were not tested.” |

These distinctions matter in AI engineering. An ML experiment needs a dataset version, environment and measured result; an infrastructure change needs a reproducible baseline and verification; an AI workstation recommendation needs workload assumptions rather than hardware marketing alone. At this stage you learn the foundational reporting habits, not enterprise audit systems, production incident command, advanced ML experiments or model deployment.

## 10. Technical review, defense and revision

### 10.1 Review in two passes

**Pass A — structural and safety review.** Confirm file identities, path resolution, evidence labels, timestamps, units, scope and redaction. Check that every required category is present or explicitly pending. Do not circulate the review copy until its disclosure is authorized and the content is minimized.

**Pass B — substantive review.** Choose claims from across the portfolio and trace each to its evidence. Check calculations, diagram labels, runtime behavior and the reasoning linking observations to conclusions. Inspect negative tests and cleanup. Compare project evidence to the actual acceptance rubric, rather than substituting this checklist. Verify that the learner can answer a fresh question or reproduce a selected task. Record all gaps.

| Review check | Example of a deficiency | Corrective response |
|---|---|---|
| Provenance | Expected output labeled RUN | Relabel correctly; execute a fresh authorized fixture if needed |
| Scope | Guest memory reported as physical host RAM | Correct scope and collect authorized host evidence if required |
| Completeness | Hash match only; no changed-copy negative test | Repeat the actual negative and restore checks safely |
| Timeline | Two times compared without offsets or interval definitions | Obtain original timezone/window metadata or mark unresolved |
| Arithmetic | Decimal GB mixed with binary GiB | Recompute with consistent units, preserve earlier error and correction |
| Causal inference | Latency increase attributed to memory without attribution | State alternatives and discriminating checks |
| Reproducibility | A copied venv described as independently reconstructed | Rebuild from approved base interpreter in a fresh location |
| Safety | Raw screenshot exposes an identifier | Restrict sharing, produce a minimized copy and recheck |
| Independence | Copied worked answer presented as original | Mark it as supplied/example; perform a fresh independent variant |
| Acceptance | Scores recorded before an assessment | Remove unsupported claim, document correction, leave score pending |

### 10.2 Reviewer record template

| Review ID | Date/time | Reviewer role and independence | Evidence IDs and requirement | Check performed | Finding/status | Required revision and retest |
|---|---|---|---|---|---|---|
| REV-___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record a reviewer generically (for example, authorized peer, instructor or self) rather than including personal contact details. The reviewer must distinguish inspecting records from independently executing procedures. A REV label is appropriate only for a reviewer-confirmed conclusion with evidence links. If you are reviewing your own work, mark the outcome `provisional self-review`; it is not independent approval. If a peer cannot safely access a real system, use a new synthetic fixture under their own authority or ask them to evaluate the conceptual calculation and explicitly limit what they verified.

### 10.3 Five-minute technical defense

Prepare five short segments. A reviewer may choose a different artifact or counterexample. Do not read the worked answer as a script.

| Approximate time | Topic | What to explain |
|---|---|---|
| 0:00–1:00 | Architecture | Trace one file read, instruction or local request across relevant system boundaries; identify a diagram assumption |
| 1:00–2:00 | Calculation | Recompute a unit conversion, throughput, error rate or capacity estimate; state units and assumptions |
| 2:00–3:00 | Failure diagnosis | Present a symptom, leading hypothesis, alternative and one safe discriminating observation |
| 3:00–4:00 | Safety choice | Explain why collection was minimized, why no real incident was induced, or why a local listener was bound to loopback |
| 4:00–5:00 | Unresolved limitation | Identify an unsupported claim or missing tool, explain why it matters and what would resolve it |

The time allocation is a practice guide, not a scored threshold. After the defense, independently reproduce one selected task without notes or AI-generated steps, following the approved safety rules. Select a task whose tools and permissions are available (for example, a fresh synthetic file restoration, an instruction trace with changed values, or a workspace identity and behavior verification). Make a new evidence record. If it is a paper task, do not use it to certify an execution-dependent requirement. A safety instruction is never waived by a no-notes exercise: stop if you cannot proceed safely and remediate the gap.

Example counterexample: a reviewer asks whether unchanged network RTT rules out a slow external dependency. It does not; RTT alone does not measure all application or service processing time. Explain what additional authorized timing evidence would discriminate the possibilities, and why changing a firewall would be unjustified here.

### 10.4 Revision and remediation templates

| Revision ID | Date | Artifact/version | Deficiency | Correction | Verification/retest evidence | Status |
|---|---|---|---|---|---|---|
| V-___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Gap ID | Criterion and evidence | Upstream component | Revision/practice task | Fresh evidence needed | Reassessment condition | Status |
|---|---|---|---|---|---|---|
| G-___ | ___ | ___ | ___ | ___ | ___ | ___ |

Example (SYN, not learner status): a learner labeled an expected 404 as RUN and lacks a post-stop test. Gap G-NET-01 references component 06. Correct the classification, revisit the loopback fixture, and carry out a fresh authorized local success/missing-path/cleanup sequence. Retest with a different synthetic path and record actual status, output and process termination. Do not simply edit the report to say the server stopped. If local execution remains unavailable, the gate stays pending.

Keep the prior attempt and its corrected successor. State whether the change corrected a typo, recalculated a value, amended an interpretation, performed a new test, or changed a requirement after authorized policy clarification. Do not silently modify an official criterion. Recheck claims that depended on the corrected artifact, and record reviewer confirmation when available.

## 11. Independent problem-solving — attempt before reading Section 12

These practice tasks are formative; they are not the final scored assessment. Use fresh values and artifacts for an actual independent review.

### Exercise A — classify a mixed evidence packet

Classify each of the following, and state a claim each can support and one claim it cannot support:

1. A GPU vendor's specification page for a named 8 GiB device variant.
2. A 32 MiB/s swap-in value from the supplied Project 2 incident.
3. A calculation of 900 completed tasks in 45 seconds.
4. A copied expected output of `Hello, Stage 0!` from the roadmap.
5. Your own successful hash command on a synthetic file with actual output and exit status.
6. A diagram drawn from a hypothetical machine with an integrated GPU.
7. An authorized independent reviewer who checks your restore evidence and agrees that the files match.
8. A reported memory figure from a VM; you have not inspected the host.

### Exercise B — evaluate a claim and requirement matrix

A draft states, “The service recovered completely and memory was the root cause.” The only artifacts are the original P2 supplied recovery metrics and a local synthetic file restoration that was actually executed. Which parts of the claim are supported? Create two separate bounded claims with evidence classifications. List at least two missing observations that would be needed for a stronger real-service conclusion. Explain why the file restoration does not turn SUP telemetry into OBS.

### Exercise C — timeline and calculation audit

A hypothetical report compares a timestamp of 12:20:00+05:30 with 06:50:00Z on the same date and calls them different times. Convert both to UTC. Explain why matching times alone do not prove that the records represent the same 60-second interval. A second table says 18 of 20 applicable requirements are supported, two are pending (one is a mandatory workspace gate). Compute the informal coverage percentage and decide whether that percentage alone establishes readiness.

### Exercise D — redact without hiding the failure

Write a new artificial text record containing a fake hostname, a fake account name, an example path to `.venv-check`, example output `Unexpected`, and exit status 0. Label it SYN. Make a separate review copy that masks identifiers but preserves the negative-control result. Explain how you would verify the redacted file's integrity without treating the redacted and original hashes as interchangeable. Review both versions for actual secrets (there should be none). If you execute a hash command, capture its actual status and record RUN separately.

### Exercise E — independent review of missing evidence

A learner submits a screenshot of a terminal showing the text `curl ...` but no output, a copied 404 answer, an unredacted machine inventory, and two folders named `.venv` and `.venv-check` without interpreter or execution results. Construct a requirement matrix with at least three missing/unsupported items. Propose a safe, bounded remediation for each and state the stop conditions. Decide what can be assessed conceptually and what requires actual execution.

### Exercise F — reproduce and defend one fresh artifact

Ask an authorized reviewer to select an earlier evidence item without announcing it in advance. If no reviewer is available, select a new variant of a previous task and label the review provisional. Reproduce the selected task without notes or AI-generated steps. For a live task, perform it only with the permitted tools and fixture; for a conceptual trace, change initial values and verify all state transitions. Record new IDs and compare the result to the applicable criterion. Deliver the five-minute technical defense, including one limitation and a counterexample. Do not generate an answer or score on behalf of an absent reviewer.

## 12. Practice answer guide — read only after attempting

**A.** (1) REF; documents the stated device variant, not actual availability or workload fit. (2) SUP; supports interpretation of the supplied incident, not a real measurement. (3) CALC; 900 / 45 = 20 tasks/s given the inputs; not independent telemetry. (4) EXP (copied expected result), not evidence of execution. (5) RUN for the command and OBS may describe a separate observation; the command alone does not prove authenticity. (6) SYN conceptual model; not verified physical topology. (7) REV with evidence links and independence recorded; not a new live measurement unless separately performed. (8) OBS of the guest if directly observed, not the host's physical capacity. Correctly classify source and claim separately.

**B.** SUP plus CALC supports “the supplied recovery window meets its three targets,” not sustained real recovery. Actual RUN evidence may support “the restored local synthetic fixture matches its known-good reference” if the comparisons and provenance are adequate. To strengthen a causal or service conclusion, obtain matched-load sustained service verification, applied configuration confirmation, memory/paging attribution, dependency timing or other discriminating evidence. The local file test is distinct in scope and objective.

**C.** 12:20:00+05:30 equals 06:50:00Z on the same date. Equal converted timestamps do not establish the source, clock accuracy, metric definition or interval endpoints. Coverage = 18 / 20 × 100 = 90%. The workspace gate is mandatory, so it cannot be waived by the ratio; readiness remains pending for that gap.

**D.** A safe copy can retain `.venv-check`, `Unexpected` and exit 0 while masking fake host/account/absolute path. The example is a negative functional control, not a success. Redaction changes bytes, so record separate digests with versions if you hash both. Do not claim a digest proves that all sensitive information has been removed. Inspect the review copy manually and preserve SYN classification for the contents.

**E.** Local network response/lifecycle pending: there is no actual response, status or cleanup record; perform a new approved loopback sequence and record actual results. Privacy gate blocked: restrict the unredacted copy and create a minimal, authorized review extract without identifiers; stop sharing until checked. Workspace gate pending: folder names alone are insufficient; verify a trusted base interpreter and rebuild/run positive and negative fixtures using actual paths and status. Conceptual network and venv explanations can be assessed separately, but cannot certify missing live tasks. Stop if access is unauthorized, required tools are absent, secrets appear or a procedure risks unrelated files or services.

**F.** There is no fixed successful output: the selected task, platform and new input determine the result. The reviewer should see a fresh attempt, evidence link, comparison to the acceptance condition, explanation of differences and a safety/cleanup record. A self-review is provisional. A failed task requires targeted practice and fresh retest. A paper trace demonstrates conceptual reasoning, not an actual device execution skill.

## 13. Mastery verification and stage-level boundaries

### 13.1 Checklist for the component 10 technical review

Complete the following only when supported by actual evidence. The initial assembly may be marked in progress until the projects are finished. These checks evaluate this lesson's learning objectives; they do not create a new project scoring system.

- [ ] Can explain evidence, artifact, provenance, claim, interpretation, limitation and review decision.
- [ ] Correctly classify the ten roadmap evidence types; clearly identify supplied versus actual results.
- [ ] Maintain a private workspace and an authorized minimized review copy, without modifying the curriculum.
- [ ] Produce a README, evidence index and requirement matrix with stable IDs and valid links.
- [ ] Map all required portfolio areas and explicitly mark unavailable or pending artifacts.
- [ ] Demonstrate correct units, assumptions and source linkage for a fresh calculation.
- [ ] Explain two architecture viewpoints and one cross-module data/execution path.
- [ ] Verify actual file/process/network/workspace evidence where required, including negative controls and cleanup; do not mark missing execution complete.
- [ ] Explain the limits of supplied telemetry, an estimate, a hash and a screenshot.
- [ ] Review text/screenshots and staged diff if Git is used; no unauthorized disclosure.
- [ ] Produce a technically bounded report with competing hypotheses, limitations and next actions.
- [ ] Maintain a revision log and gap/remediation register; preserve failed attempts.
- [ ] Complete the five-minute defense and an independent fresh task, or document the specific pending requirement.
- [ ] Record review findings, independence and unresolved gaps honestly.
- [ ] Add actual project acceptance and assessment/readiness records only when available.

### 13.2 Distinguish project, assessment and readiness outcomes

The attached roadmap proposes the following acceptance and assessment thresholds. They are repeated here solely for alignment of portfolio tracking, not to invent scores or to override the original policies. The actual project and assessment files and original stage policy govern administration and acceptance.

| Gate | Roadmap's proposed rule | Portfolio record |
|---|---|---|
| Projects 1–3 | Each ≥80/100; technical correctness ≥16/20, tasks ≥16/20, reasoning ≥16/20, evidence ≥12/15, safety/privacy 10/10; all required artifacts and critical execution gates | Separate rubric per project, evidence IDs, reviewer and pending items |
| Knowledge assessment | ≥80/100 overall, ≥7/10 per domain, all safety-critical misconceptions corrected and re-demonstrated | Actual answers/scores, domain gaps, retest results |
| Practical assessment | ≥85/100 overall, each task ≥70% (unrounded ratio), all critical execution checks for P-C/P-D/P-G, no safety or evidence-integrity breach, cleanup and verified behavior | Actual task records, scores, execution and reviewer verification |
| Stage 1 readiness | Mandatory domains evidenced, all three projects independently accepted, both assessment gates met, no critical blockers, actual Stage 1 policy checked | Readiness matrix, remediation and official handoff policy confirmation |

A strong portfolio does not compensate for an unmet critical practical or safety criterion. No average across projects waives a failed project. A proposed threshold is not an official rule until reconciled with the actual curriculum policy. Do not fill these records with invented marks. If independent review or original policy is unavailable, the roadmap allows a provisional status when the applicable proposed conditions are otherwise evidenced; a missing mandatory capability remains not ready/pending. Follow component 13 for the exact readiness decision and remediation procedure when it is developed and used.

### 13.3 Remediation guidance

| Gap | Focused revision | Fresh proof required |
|---|---|---|
| Cannot classify source | Components 01, 07 and 08; distinguish SUP/CALC from OBS/RUN | Classify an unseen packet and explain limits |
| Cannot trace claim to evidence | Components 05, 06, 08 or 09 as applicable | Rebuild matrix for new artifacts, check all links and negative controls |
| Incorrect calculations or diagrams | Components 02–04 and 07 | New values, new trace or independent diagram, compare every relevant step |
| Unsafe evidence sharing | Upstream 14 and components 01, 05, 09 | Redact synthetic records, review scope and staged content; report any real exposure through owner |
| Missing reproducibility | Components 05, 06 or 09 | New authorized fixture or environment, actual output/status and cleanup |
| Weak diagnostic conclusion | Components 07 and 08 | New case with competing hypotheses and bounded conclusion |
| Copied answers or weak defense | Relevant component and independent exercises | Fresh task without coaching, evidence and reviewer record |
| Missing project/assessment records | Appropriate project or component 11/12 | Actual acceptance/assessment results; no invented scores |

For each gap, identify the criterion and evidence, revisit the relevant concept, complete a fresh task, preserve new evidence and reassess against the same requirement. Keep the status pending when permissions, tools or independent review prevent verification. Do not advance based only on number of completed files, apparent success of a command or amount of documentation.

## 14. Connection to remaining capstone activities

This lesson completes the initial evidence organization and prepares the technical review. Study sequence and development sequence differ: before the final portfolio defense, complete the project navigation and rubric, then all three capstone projects in the roadmap's recommended order. Add independently collected project evidence and rubric decisions. Revisit this file to conduct the full portfolio review. Continue to `11-stage-0-final-knowledge-assessment.md` and `12-stage-0-practical-assessment.md` under their independent assessment rules, then update your portfolio with actual outcomes. `13-stage-1-entry-criteria-and-remediation-plan.md` determines readiness with evidence, remediation and the original transition policy.

The immediate subsequent stage is `02-Linux_Fundamentals/`. A reproducible Python workspace is useful preparation for later programming but does not bypass Linux. The ability to write a clear, safe, evidence-supported report will be used throughout software engineering, data engineering, DevOps/SRE, ML/MLOps and AI infrastructure work. For now, focus on demonstrating the foundational outcomes of Stage 0 rather than introducing enterprise audit platforms, production operations or advanced model training.

**Completion boundary:** Your portfolio is a record of demonstrated evidence and unresolved gaps, not a claim of completed learning. Finish the component review only when its actual deliverables and independent reasoning are supported; keep later assessments and readiness pending until they occur.
