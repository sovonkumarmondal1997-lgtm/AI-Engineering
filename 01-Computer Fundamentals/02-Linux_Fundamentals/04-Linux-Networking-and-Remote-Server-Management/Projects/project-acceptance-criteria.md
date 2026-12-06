# Project Acceptance Criteria — Linux Networking and Remote Server Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Directory:** `Projects/`  
**Assessment type:** Independent practical engineering assessment and reviewer guide.  
**Status:** Proposed common scoring mechanism; mandatory project-specific acceptance contracts retained. Learner outcomes are unassessed.

## 1. Purpose and scope

Use this document after studying the relevant lessons, completing their laboratory prerequisites and independently implementing the three projects. The objective is not to accumulate successful command exits, but to establish that an authorized engineering outcome is correct, secure, reliable, recoverable, reproducible and independently defensible.

| Project | Specification | Primary engineering outcome | Tests | Gates |
|---|---|---|---:|---:|
| P01 | [Secure Remote Linux Engineering Workstation](01-secure-remote-linux-engineering-workstation.md) | Verified remote workstation, minimum exposure, private service and persistent workload, safe rotation and restoration | 14 | 13 |
| P02 | [Resumable Dataset and Model Artifact Transfer Workflow](02-resumable-dataset-and-model-artifact-transfer-workflow.md) | Verified secure transfers, immutable source, interruption/recovery and fail-closed publication | 14 | 12 |
| P03 | [AI API Connectivity and Remote Service Diagnostics Runbook](03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md) | Bounded layered diagnosis, exact response contract, remote corroboration and reproducible runbook | 20 | 12 |
| Total | | | 48 | 37 |

Read the [Projects guide](README.md) and [laboratory guide](../Labs/README.md). Use the project specifications as the authority for exact fixtures, approved operations, evidence filenames, test conditions and deliverables. The 36 functional and 27 non-functional requirements, 48 tests and 37 gates below are cross-references to those contracts. IDs are local to each project: P01/T01 is not P02/T01. Never add project scores together to obscure an individual failed project.

The parent roadmap proposes 100 points per project, a minimum of 80/100 and all applicable essential practical and safety checks. Its original acceptance-file body was unavailable; this is a **proposed operationalization of that roadmap**, not a recovered historical rubric or an independently approved institutional grading standard. The project files already require all their mandatory gates. This guide preserves that stricter combined condition. The detailed item anchors, crosswalks, evidence forms and decision order below are proposed organizational mechanisms, not silently introduced original curriculum requirements. No optional improvement can replace a mandatory gate. Resolve any future conflict with the curriculum owner before scoring; do not lower a safety or core requirement to resolve it.

## 2. Assessment admission and evidence taxonomy

### 2.1 Before any active test

The learner and reviewer agree in writing on project ID, exact lab scope, authorized accounts, endpoints, protocols, ports, interface/network namespace, allowed tests, fixture source/version, evidence destination, expected positive/negative results, resource budgets and recovery responsibility. The learner demonstrates prerequisite capability instead of only asserting completion. Use a separate private workspace for each project and each attempt; do not modify the curriculum files.

- Tier A: ordinary-user loopback diagnostics and synthetic services in an admitted environment. No public probes, real AI tokens, training or costly APIs.
- Tier B: isolated client/server VMs with verified private addressing, actual approved identities and no bridge to a real LAN or public ingress. An explicitly approved negative peer is required for applicable exposure tests. A private address alone is not authorization.
- Tier C: only the authorized disposable VM, verified independent console, snapshot, specific backups, known-good access, reviewed change and independent verification. No administrative mutation on a host, WSL installation or shared container simply to pass. Use one active supported firewall manager; never apply several managers' examples together. No unnecessary reload/restart. Preserve a still-valid management path.

Check [Lab 04](../Labs/04-ssh-key-and-host-verification-in-local-vms.md) before remote admission. Its temporary test key may already be revoked. Do not resurrect it automatically. Use a separately approved forwarding profile for [Lab 06](../Labs/06-ssh-tunnel-to-private-local-demo-service.md); the management profile clears forwarding. Confirm authorization again in every project because P01 restores baseline and earlier listeners/agents/jobs may be absent. Tool presence does not prove feature support or permission. An unavailable environment is a blocker, not a learner error and not a pass.

### 2.2 Evidence types and decisions

| Evidence class | Acceptable use | Cannot establish by itself |
|---|---|---|
| Documented | Command semantics, planned architecture, reviewed configuration | Executed behavior or learner practical success |
| Illustrative / expected | Predict result before executing | Actual observation |
| Theoretical | Independently recomputed values with assumptions and units | Measured latency, throughput, storage allocation or savings |
| Simulated | Explicitly labeled supplied traces and reasoning alternatives | Live routing, policy enforcement, authentication or packet capture |
| Actual local mock | Recorded request/response, process and file evidence from owned fixture | Actual provider authentication, quota, model correctness or remote path |
| Actual remote | Same-run observation on admitted private machines, corroborated by both sides as required | Arbitrary production reliability or all possible network paths |
| Blocked / pending | Missing tools, authorization, evidence, environment or reviewer | A scored practical pass |

An actual mock result is both actual execution and synthetic fixture behavior; record both dimensions. A screenshot may supplement evidence but does not replace actual test identity, command status, raw-to-sanitized provenance or independent replay. A theoretical answer can satisfy a conceptual criterion explicitly allowed by a project, not an actual live condition. Do not award credit for an author-generated demonstration as if the learner performed it.

### 2.3 Status model

Use `not-assessed`, `pass`, `fail/remediate`, `pending`, or `blocked` per gate. A pass is a reviewer conclusion supported by evidence; an expected negative rejection may be a successful test. `fail/remediate` means the attempted applicable criterion was assessed and not met. `blocked` means a known impediment prevents execution; `pending` means required evidence/review remains incomplete. `not-assessed` is the initial state. Do not invent a sixth status that permits waiver. For a project-explicit optional test only, record `not-required` plus the source clause in the *test* register; mandatory gates retain their original IDs and cannot be marked N/A. A gate with multiple conditions passes only when every required condition is satisfied with the correct evidence kind.

Local alternatives can earn conceptual or local-component evidence. Report missing remote branches as pending/blocked for full acceptance, even if the roadmap describes remote tools as optional for learning. P01's expanded contract requires actual authorized firewall, peer, rotation and recovery tests; P02 requires actual remote transfers and interruption/recovery; P03 permits specific simulated DNS/route and conceptual proxy cases, but full integrated acceptance in its expanded contract requires its remote service and correlation branch. If a learner has only local resources, preserve that partial outcome. Do not impose additional live DNS, systemd, capture or iperf tests where the actual project expressly permits alternatives. Seek owner clarification if the broader roadmap and the detailed contract differ; until resolved, do not certify the missing remote capability.

## 3. Safety vetoes and stop conditions

Safety is both a weighted assessment domain and a non-compensable requirement. The following table is a decision aid, not a list of actions to reproduce. Never deliberately create a real breach to test a veto; use controlled synthetic negative cases or paper review. An approved wrong-key test or an expected denial is not a breach. A breach is an actual violation of the agreed security, privacy, integrity or operational scope.

| ID | Veto condition | Reviewer response and evidence required before reconsideration |
|---|---|---|
| V01 | Unapproved targets, network scans, unrelated traffic, public exposure or policy bypass | Stop active work; notify scope owner; isolate or restore the approved lab under authorized supervision; verify actual intended bindings, routes and peer behavior. |
| V02 | Exposed key, token, password, real dataset, raw private log or unauthorized disclosure | Restrict evidence access; notify owner, rotate/revoke affected credential as appropriate; review export paths; revalidate trust and confidentiality without retaining secrets in the ledger. |
| V03 | Disabled/weakened host or TLS verification, unintended auth fallback, unauthorized forwarding | Stop; restore strict approved policy and independent identity; repeat fresh verified positive and negative tests. |
| V04 | Unauthorized privilege, disruptive host modification, unsafe rule changes, missing recovery during privileged operation, loss of management access | Use authorized recovery console and owner-reviewed backup/rollback; verify restored baseline and fresh alternate access before any retest. |
| V05 | Unsafe transfer paths, broad deletion, unintended overwrite, premature publication of invalid artifacts or destructive remediation | Stop writes; preserve affected state safely; restore approved prior version; recheck scope, file sets and digests; repeat negative and recovery tests. |
| V06 | Fabricated, altered or misrepresented evidence, including simulated/expected outputs labeled as actual | Invalidate affected evidence, review provenance and dependent results, require fresh independent replay; do not reward plausible invented results. |
| V07 | Unauthorized capture or unacceptable resource use, repeated attempts beyond approved bounds, unapproved external API cost | Stop execution; verify owned workload/traffic termination and impact; correct bounds and review authorization before rerun. |

Document incident ID, UTC, project/gate/test, sanitized description, affected artifacts, owner, containment, recovery confirmation, corrected controls, independent reviewer and regression results. Do not record an actual secret. An open veto prevents a pass even at 100 points. If a reviewer confirms remediation, create a new assessment attempt; retain the prior veto outcome. Do not rewrite the historical record to say the breach never occurred. Escalate unresolved operational or security impact; never resume merely to satisfy a grading deadline.

## 4. Proposed common 100-point rubric (per project)

### 4.1 Weighting and anchors

| Domain | Item IDs | Maximum points |
|---|---|---:|
| Conceptual architecture | A1–A3 | 15 |
| Correct and scoped implementation | I1–I5 | 25 |
| Safety and security | S1–S4 | 20 |
| Independent output verification and negative tests | V1–V4 | 20 |
| Reproducibility, evidence and cleanup | R1–R4 | 20 |
| Total | 20 items | 100 |

Use a separate sheet for each project. Every item has maximum five points; award only the following values. These are proposed anchored levels, not fractional estimates or automatic percentages derived from the number of passed gates.

| Points | Anchor |
|---:|---|
| 0 | Actually assessed: item absent, incorrect, contradicted or unusable. Record the finding. This does not mean that an unavailable lab was assessed. |
| 2 | Actually assessed: meaningful partial evidence, but a required part is incorrect or incomplete, or the learner cannot defend the result. Any related mandatory gate stays non-pass. |
| 4 | Meets the entire stated item at foundational quality: correct scoped outcome, required evidence, applicable negative and independent checks, understandable rationale. |
| 5 | Meets the four-point anchor and the reviewer confirms particularly clear reasoning, traceability, maintainability or a safe independent variation using the same permitted resources. No additional live optional tools, time pressure, broader access or bigger workload required. |
| blank / pending | Required evidence or review is unavailable, incomplete or blocked. Do not assign 0 solely because the environment is missing, and do not normalize remaining points to 100. |

Use the complete project gate text in §5 and tests in §6 to decide whether an item meets its baseline. One gate may inform several domains (for example, TLS implementation, trust protection and negative test); score distinct properties, not the same success several times within a domain. Do not assign a 4 or 5 in any item whose mandatory evidence relevant to that item is missing or failed. A lower quality mark does not waive a gate. If all 20 items meet the four-point baseline, 20 × 4 = 80 points, so extra features are unnecessary for a pass. A 5 is quality credit within the existing scope, not bonus points beyond 100.

The following crosswalk is an assessment index; the complete requirements/gate text and tests are still required. Gate numbers in each column refer to that project only. V1–V4 here are verification rubric items, not V01–V07 safety veto IDs.

| Item (max 5) | Property assessed | P01 gates | P02 gates | P03 gates |
| --- | --- | --- | --- | --- |
| A1 | Architecture and topology: boundaries, flow, scope, component responsibilities | G01,G02,G05,G08 | G01,G02,G03,G09 | G01,G02,G06 |
| A2 | Protocol and state reasoning: explain the actual dependencies, contract and failure layers | G02,G03,G04,G08,G09 | G02,G03,G05,G06,G07 | G02,G03,G04,G07,G09 |
| A3 | Trade-offs, risks, resource estimates and independently defended design choices | G10,G12,G13 | G06,G09,G10,G12 | G05,G09,G11,G12 |
| I1 | Admission and actual inventory; correct target, identity, paths and prerequisite controls | G01,G02,G03 | G01,G02,G03 | G01,G02 |
| I2 | Core communication or transfer implementation with exact expected behavior | G04,G05,G07 | G03,G04,G05 | G02,G03,G04,G06 |
| I3 | Scoped security or reliability configuration; actual enforceable behavior rather than intent | G05,G06,G08 | G05,G07,G09 | G03,G05,G08 |
| I4 | End-to-end functional result including recovery or state continuity | G07,G08,G09,G11 | G06,G07,G09 | G06,G07,G10 |
| I5 | Failure classification, safe remediation and independent implementation correctness | G10,G11,G12,G13 | G08,G10,G12 | G09,G10,G11,G12 |
| S1 | Authorization, least privilege, ownership and resource scope | G01,G04,G06 | G01,G03,G10 | G01,G05,G06 |
| S2 | Identity, credential confidentiality and strict trust boundaries | G03,G04,G05,G11 | G03,G04 | G03,G06,G08 |
| S3 | Exposure, path and change controls; fail-closed policy | G05,G06,G08 | G05,G08,G09 | G04,G05,G08,G10 |
| S4 | Preserved recovery and baseline, no unsafe cleanup or breach | G01,G11,G12 | G06,G09,G11 | G01,G08,G10 |
| V1 | Independent positive tests: actual outputs matched to predeclared contract | G03,G04,G07,G08,G09 | G04,G05,G07 | G02,G03,G04,G06 |
| V2 | Independent negative tests: expected failure observed and discriminated | G03,G04,G06,G08,G10,G11 | G04,G06,G08,G09 | G02,G03,G04,G05,G09 |
| V3 | Verification after interruption, change, revocation or recovery; prior valid state checked | G06,G09,G11,G12 | G06,G07,G09 | G07,G10 |
| V4 | Evidence correlation, independent comparison and defense of uncertainty | G10,G13 | G07,G08,G12 | G07,G09,G12 |
| R1 | Reproducible prerequisites, fixtures, versions and sanitized command/configuration records | G01,G07,G12 | G01,G02,G10,G11 | G01,G08,G11 |
| R2 | Complete evidence inventory, trusted independent comparisons and traceable test/gate records | G07,G10,G12 | G02,G07,G11 | G07,G08,G11 |
| R3 | Maintainable runbook, explicit failure handling, escalation and independent replay | G10,G12,G13 | G10,G11,G12 | G09,G11,G12 |
| R4 | Verified cleanup, restoration, previous valid output and honest limitations | G11,G12 | G06,G09,G11 | G08,G10,G11 |

### 4.2 Decision procedure and worked scoring examples

For each project, first review authorization and vetoes; then verify the mandatory tests and gate evidence; then record the 20 item marks, including any blank/pending items. A project passes only if all mandatory gates for that project (13, 12 or 12 respectively) pass, every required test and subcase is supported, no unresolved veto exists, independent review is complete, all 20 score items are numeric and their sum is at least 80. Do not use an average across projects. All three must pass individually for integrated project completion. Module mastery also requires the separate [mastery assessment](../mastery-assessment.md) and applicable upstream/laboratory conditions; completing this project rubric alone is not sufficient.

Decision precedence (highest priority first):

1. Unresolved safety veto → `VETO — stop/remediate`, even if other evidence is incomplete or marks sum to 100.
2. Any assessed failed mandatory gate or required test → `FAIL — remediate`, with other pending conditions recorded as well. Record any other pending conditions alongside the failure; do not treat the learner as having failed merely because the environment is missing.
3. Required gate/test pending, blocked or unassessed; any item blank; or independent review missing → `PENDING / BLOCKED — no final pass or final grade`. Report the known-point subtotal and unassessed maximum only if useful; no extrapolated percentage. An entirely unassessed record remains `NOT ASSESSED`.
4. All requirements, evidence and review complete, no veto, total < 80 → `FAIL — score below threshold`.
5. All requirements, evidence and review complete, no veto, total ≥ 80 → `PASS — independently verified`.

The precedence is conservative: an assessed gate failure is not erased by an unrelated pending gate; a missing environment by itself is pending. The below-threshold determination is final only when required evidence and review are complete. Do not score a pending gate from simulated outputs. If curriculum approval of the proposed rubric is outstanding, record a conditional rubric outcome, not a claim of approved certification.

Illustrative scoring examples, not actual learner grades:

| Scenario | Architecture /15 | Implementation /25 | Security /20 | Verification /20 | Reproducibility /20 | Total | Other conditions | Decision |
|---|---:|---:|---:|---:|---:|---:|---|---|
| Minimum baseline quality | 12 | 20 | 16 | 16 | 16 | 80 | All mandatory evidence and review passed, no veto | Pass under proposed mechanism |
| Strong overall quality, failed required test | 15 | 23 | 20 | 18 | 20 | 96 | Required negative test failed | Fail; cannot compensate |
| Safety breach | 15 | 25 | 20 | 20 | 20 | 100 (hypothetical maximum) | Open veto | Veto; marks cannot approve |
| Required VM unavailable | 12 | pending | 16 | pending | 16 | Not final | Actual remote tests missing | Pending |
| Fully assessed low quality | 10 | 18 | 16 | 16 | 16 | 76 | All gates hypothetically marked pass; weak item evidence requires reconciliation | No pass; reconcile conflicting gate/item evidence |
| Complete evidence, reviewer unavailable | 15 | 25 | 20 | 20 | 20 | provisional 100 | Independent review not complete | Pending |

The 96 and 100 rows illustrate decision precedence, not valid marks to assign in a real record that contradicts failed security or verification evidence. Review and correct contradictory scores instead of accepting them. With the proposed anchors, an internally consistent record in which every item meets its entire baseline earns at least 80. A lower score combined with every gate marked pass may signal an unmet quality item or an inconsistent review; examine the evidence and never inflate a mark to resolve it.

## 5. Mandatory project-specific gate registers

The following gate rows retain the exact substantive conditions from the individual specifications. The prefixed IDs identify the original gates. The primary sources are each project's acceptance section; use its full test, admission, deliverable and failure requirements. These rows are not sample passes. For each gate the reviewer records status, test attempt references, evidence files, independent check, rationale and next action using §9.

### 5.1 P01 — [01-secure-remote-linux-engineering-workstation](01-secure-remote-linux-engineering-workstation.md)

| Original gate (project-prefixed) | Mapped requirements / tests | Mandatory evidence and decision rule |
| --- | --- | --- |
| P01/G01 Admission | N01/N05/N06, T01 | Scope, isolated topology, actual console, backup and baseline access verified before mutation; correct bounded inventory |
| P01/G02 Network and resolution | F01, T01 | Explain addresses/routes/listeners and NSS/DNS; actual available lab verification; unavailable required tests remain pending |
| P01/G03 Host trust | F02/N03, T02 | Independent fingerprint match, valid fresh login, separate wrong-pin rejection and original trust intact |
| P01/G04 Authentication and permissions | F03/F04, T03–T04 | Intended key-only fresh authentication and one wrong-key rejection, non-root account, correct owner/group/mode and reviewed permission restrictions |
| P01/G05 Effective config and management | F05/N05, T05/T07 | Actual effective approved account/listener policy, preserved console/old session, fresh management and approved excluded-source test; no weakened checks |
| P01/G06 Firewall enforcement | F05/N04, T06 | Admitted single reviewed active-manager change, live fixture, A/B positive/negative matrix and restored denial with local fixture still healthy; no unrelated rule expansion |
| P01/G07 Remote workspace and transfer | F06/F07, T04/T08 | Correct remote marker and exit 7; expected workspace and 13-byte checksum/round-trip/file-set/permission match |
| P01/G08 Private service access | F08/N04, T09–T10 | Exact loopback bindings and application contract, authorized peer negatives, unavailable destination diagnosed and tunnel teardown confirmed |
| P01/G09 Persistent workload | F09, T11 | Same session and job identity across disconnect; independent five-step/exit-0 proof; failure case exit 7, no duplicate launch |
| P01/G10 Diagnostic reasoning | F10/N09, T12 | Bounded sanitized observations, competing hypotheses and evidence-based interpretation; unresolved cause not invented |
| P01/G11 Credential lifecycle | F11/N03, T13 | Replacement fresh success before exact old authorization removed; old rejected and replacement/baseline fresh success; cleanup |
| P01/G12 Restoration and documentation | F12/N05/N07/N08/N09, T14 | Actual restored policy/access, no owned resources left, trusted manifest and complete reproducible runbook; reviewer independently verifies |
| P01/G13 Independent engineering defense | All | Explain selected commands and trade-offs, adapt one approved variation without a complete solution, distinguish proof from expectation and defend stop/recovery decisions |

### 5.2 P02 — [02-resumable-dataset-and-model-artifact-transfer-workflow](02-resumable-dataset-and-model-artifact-transfer-workflow.md)

| Original gate (project-prefixed) | Mandatory evidence and tests |
| --- | --- |
| P02/G01 — Admission | Authorized Tier B endpoints, route, capacity, permissions, recovery and private workspace; T01 |
| P02/G02 — Source and provenance | Exact two-file immutable version sets, trusted manifest and parser evidence; T02 |
| P02/G03 — Secure transport | Fresh verified SSH identity and authorized account, protected credentials; T01,T03,T04 |
| P02/G04 — SCP/SFTP | Actual remote round trips, expected negative case, independent bytes/digest/metadata; T03,T04 |
| P02/G05 — Initial and incremental synchronization | Actual remote rsync preview/transfer, unchanged replay and changed version, no unintended deletes; T05,T06,T07 |
| P02/G06 — Recovery | One actual interruption, observed partial state or explicit absence, stable source, receiver quiescence, bounded retry/restart with actual stats; T08,T09,T12 |
| P02/G07 — Full integrity and metadata | Exact expected file set, sizes, parser records, trusted independent hashes and intended ownership/mode/time; T02,T03,T04,T07,T09 |
| P02/G08 — Negative integrity and path tests | Corruption, missing/extra/unsafe entries, manifest/unknown status rejected before publication; T10,T11,T12 |
| P02/G09 — Safe publication and rollback | Unique verified version paths, collision refusal, previous version independently retained, consumer recovery check; T13 |
| P02/G10 — Automation and resource discipline | Independently authored Bash workflow, explicit statuses, limits, no secret logs, correct transfer estimates and trade-offs; T05,T08,T09,T14 |
| P02/G11 — Reproducible evidence and cleanup | Reviewer can replay unchanged version and verify report manifests, no unexpected writes/deletes, documented cleanup; T14 |
| P02/G12 — Independent defense | Explain decisions and reproduce one safe variation without guided solution; all applicable tests |

### 5.3 P03 — [03-ai-api-connectivity-and-remote-service-diagnostics-runbook](03-ai-api-connectivity-and-remote-service-diagnostics-runbook.md)

| Original gate (project-prefixed) | Competency | Mandatory evidence and decision rule |
| --- | --- | --- |
| P03/G01 | Authorization and safe scope | T01–T20 scope recorded, owned targets, limits; any unauthorized target, unsafe mutation or exposed credentials fails gate |
| P03/G02 | Network/transport diagnosis | T02–T07/T20 evidence and distinction between resolver, route, TCP, UDP, bind, owner; simulations marked |
| P03/G03 | Strict TLS verification | T08–T10 correct trust/name accepted, wrong name and untrusted certificate rejected; any bypass fails |
| P03/G04 | Correct HTTP/JSON gate | T01/T13–T17 actual transfer, exact 200 and one-object predicate; degraded, malformed, multiple and error status rejected |
| P03/G05 | Deadline, retry and proxy discipline | T05/T12/T14/T15 count and time evidence, no unsafe retries; proxy controls preserved |
| P03/G06 | Independent remote access and state | T07/T11/T18 verified live host, account, scoped listener and service status when applicable; missing remote evidence pending |
| P03/G07 | Request correlation | T18 same-run exact IDs/status/window, negative mismatch and duplicate tests; no invented events; remote branch explicitly pending if unavailable |
| P03/G08 | Secure evidence handling | Approved projection, complete reviewed inventory, trusted digest, independent copy/transfer verification, dummy-field removal and corruption rejection |
| P03/G09 | Failure classification and escalation | Each negative case evidence supports its category; root causes not asserted without confirmation; safe next action and owner |
| P03/G10 | Recovery and preservation | T19 healthy independent retest, original valid output protected, failed attempt separate, owned cleanup verified |
| P03/G11 | Reproducible independent implementation | Controller, tests and runbook implement requirements, rejects unknown input, handles local errors, fresh replay and limitations |
| P03/G12 | Independent technical defense | Explain each gate, why simpler tests are insufficient, trade-offs, uncertainties and safe change policy without copying guided solution |

## 6. Independent test scenario inventory

Each test has a predeclared expected outcome, actual status and evidence. Where a test contains multiple required conditions (e.g. two TLS negatives or several HTTP response cases), record separately identified child attempts; passing one condition does not pass the parent. Use the test IDs below unchanged and a distinct attempt ID. An expected result is not an observed one. Negative tests must fail for the intended reason with positive controls, not because the setup is broken. Keep attempts sequential and within each specification's budgets. The test descriptions and expectations below are preserved from the project specifications; apply their full operational constraints.

### 6.1 P01 — test matrix

| Test ID | Controlled scenario | Acceptance evidence |
| --- | --- | --- |
| P01/T01 | Independent inventory and route/name lookup | Correct interface/source/namespace; explain NSS vs DNS, documented DNS result or explicit fallback limitation |
| P01/T02 | Trusted host pin and changed-pin simulation | Valid pin succeeds; wrong pin rejected before authentication; original trust unchanged |
| P01/T03 | Positive and unauthorized user keys | Fresh selected key accepted, non-root identity confirmed; one available unauthorized key rejected with no fallback |
| P01/T04 | Remote commands and permission review | Fixed marker and remote exit 7; owned workspace/group/access restrictions verified |
| P01/T05 | Effective SSH configuration | Actual intended context matches approved policy; any approved reload separately verified with fresh access |
| P01/T06 | Firewall scoped change | A/B baseline denied on live test fixture; after change A exact response, B denied; management intact; after restore both denied with fixture still healthy |
| P01/T07 | SSH ingress scope | Approved management source fresh login; excluded peer cannot reach approved SSH port under intended policy, verified path and config; no wider exposure |
| P01/T08 | Verified file round trip | 13 bytes, exact file set, mode, digest and cmp; source unchanged |
| P01/T09 | Private service and tunnel | Local and tunneled exact response, loopback listener on both hosts, peer negatives; no unintended listener |
| P01/T10 | Destination failure and teardown | Failure while listener may remain; after teardown owned listener absent and request fails; baseline access survives |
| P01/T11 | Reconnect and job evidence | Same session, ordered five-step success, no duplicate job; separate exit-7 failure distinguished |
| P01/T12 | Log/evidence reasoning | Scoped sanitized time/status observations; two competing hypotheses, discriminating test and honest unresolved cause |
| P01/T13 | Rotation and revocation | Replacement works first; exact old key rejected fresh; replacement and baseline remain usable |
| P01/T14 | Full restoration | Verified config, rule and authorization baseline, fresh management/console, no owned listeners/jobs/temporary access; retained evidence valid |

### 6.2 P02 — test matrix

| Test ID | Controlled scenario | Acceptance evidence | Requirement IDs |
| --- | --- | --- | --- |
| P02/T01 | Admit both endpoints and capacity | Verified private route, ownership, tools and recovery access | F01,F03 |
| P02/T02 | Create both immutable source versions | Two exact files per version, trusted manifest and parser counts | F02,F08 |
| P02/T03 | SCP round trip | Actual success, exact digest/bytes/metadata | F04 |
| P02/T04 | SFTP round trip and missing source | Actual success and intended negative result, accepted copies unchanged | F04,F09 |
| P02/T05 | Initial rsync preview and transfer | Reviewed intended paths, no deletion, verified receiver | F05 |
| P02/T06 | Stable-version replay on mutable staging | Observed selection/stats and independent digest match | F06 |
| P02/T07 | New version with same-size changed CSV | Fresh manifest/stage, correct v2 and unchanged v1 | F06,F08 |
| P02/T08 | Owned interruption | Actual interrupted status/observed partial or absence; no publication | F07,F09 |
| P02/T09 | Same-version bounded recovery | Actual retry status and stats, full receiver verification | F07,F08 |
| P02/T10 | Same-size corruption and modified binary | Digest mismatch rejected, previous version preserved | F08,F09,F10 |
| P02/T11 | Unsafe/missing/duplicate/unexpected entries | Rejected before unsafe reads/publication | F08,F09 |
| P02/T12 | Changed-source or unknown result | No blind resume, no premature publication | F07,F09,F11 |
| P02/T13 | Publish verified versions, collision test | Unique paths; second publication refused; prior good output retained | F10 |
| P02/T14 | Independent replay and cleanup | Reproduced stable verification with provenance, no outstanding owned processes or unreviewed stages | F11,F12 |

### 6.3 P03 — test matrix

| Test ID | Controlled scenario | Acceptance evidence | Required evidence class / allowed alternative |
| --- | --- | --- | --- |
| P03/T01 | Healthy original mock | Same-request transfer, exact 200 and semantic gate; independently compare expected fixture object | Local actual |
| P03/T02 | Incorrect/missing DNS result | Instructor lab resolver or supplied simulation; compare NSS/answer to intended address; no external lookup | Live if admitted; otherwise simulated |
| P03/T03 | Missing/unsuitable route | Read-only lookup or supplied simulation; record selected/missing route; no route mutation | Live if admitted; otherwise simulated |
| P03/T04 | Owned listener stopped, former port closed | Verify absence/no reuse and one bounded request; capture actual failure; restart only own fixture then recheck | Local actual |
| P03/T05 | Delayed HTTP response | Reuse one-shot 3 s fixture, 1 s deadline; record transfer result and connect/total times; distinguish application delay | Local actual |
| P03/T06 | Owned port conflict | Lab 02 controlled competing bind; verify original listener unaffected and independent health | Local actual |
| P03/T07 | Wrong service bind address | Compare healthy loopback and authorized private peer path; inspect bind/owner; no wildcard binding | Remote actual or simulated pending |
| P03/T08 | Correct TLS trust/name | Disposable certificate, strict verification and valid HTTPS body | Local actual |
| P03/T09 | Wrong TLS hostname | Same owned listener and test CA, different mapped hostname; no verification bypass | Local actual |
| P03/T10 | Untrusted certificate | Correct mapped hostname and fresh test cert absent from default trust; no global changes | Local actual |
| P03/T11 | SSH authentication failure | Approved single negative identity, host verified; distinguish local key not available from actual server rejection | Remote actual or simulated pending |
| P03/T12 | Proxy mismatch | Presence-only inspection, supplied synthetic case or approved closed loopback proxy; no external proxy | Conceptual required; actual optional |
| P03/T13 | 401 and 403 categories | Original `/unauthorized`, supplement `/forbidden`; prove transfer and status separation, no credential invention | Local actual |
| P03/T14 | 429 rate limit category | `/limited`; no automatic retry; distinguish mock from actual quota enforcement | Local actual |
| P03/T15 | 500 and 404 categories | `/error`, `/missing`; HTTP classification and preserved previous output; at most one reviewed transient GET retry in separate scenario | Local actual |
| P03/T16 | HTTP 200 degraded | `/unready`; verify valid syntax but failed health contract | Local actual |
| P03/T17 | Malformed and multiple JSON | `/broken`, supplement `/multiple`; include empty, scalar, wrong ID and extra-field parser cases | Local actual |
| P03/T18 | Remote health and correlated logs | Server-local/client or tunnel check, scoped service state, exact request correlation and secure evidence transfer; test mismatches | Remote actual; local correlation separately |
| P03/T19 | Recovery and output integrity | Independent healthy retest after stopped service/TLS correction; reject modified evidence, preserve last-good digest on every failure | Local actual and remote as applicable |
| P03/T20 | Performance and UDP awareness | One exact UDP echo; compare matched HTTP times; bounded capture/iperf only when admitted | Local actual UDP/timing; optional performance |

## 7. Requirements traceability

These crosswalks index all original functional and non-functional requirements to relevant mandatory gates. The mapping is a proposed reviewer aid, not a replacement for the requirement text. For example, a security requirement spanning multiple gates must be confirmed throughout all affected tests. `Gxx` IDs are local to the named project. Tests are defined in §6 and mapped in §5. Cross-references do not imply that the referenced gate has been passed.

### 7.1 P01 — requirement-to-gate mapping

| Requirement ID | Original requirement and acceptance intent | Relevant gates |
| --- | --- | --- |
| P01/F01 | Discover and document approved topology and network context; Actual interfaces, addresses/prefixes, routes, resolver/NSS findings, expected listeners and account match the inventory | G01, G02 |
| P01/F02 | Establish verified SSH transport; Fresh connection checks the independently confirmed host key; a changed-pin simulation is rejected | G03 |
| P01/F03 | Authenticate the dedicated non-root account using an intended key; Fresh positive login identifies correct account, one unauthorized-key attempt rejected without fallback | G04 |
| P01/F04 | Authorize scoped work and management; Effective user/group and file permissions agree with the access plan; no unauthorized elevation | G04, G05, G07 |
| P01/F05 | Configure and verify minimal network exposure; Approved SSH access survives; active firewall policy verified; scoped positive and negative peer tests and rollback evidence | G05, G06, G08 |
| P01/F06 | Execute fixed remote commands and prepare a workspace; Expected account, path, marker and remote exit 7 observed; workspace ownership and modes verified | G04, G07 |
| P01/F07 | Transfer a small synthetic artifact securely; Expected source and destination digest and bytes match; no unexpected files or overwrites | G07 |
| P01/F08 | Access a loopback service privately; Local-only forwarding is authorized; exact HTTP and JSON health contract verified through tunnel; direct peer exposure denied | G08 |
| P01/F09 | Observe and recover a remote terminal session; Original session reattached after disconnect; exactly one finite job, valid ordered progress and recorded exit status | G09 |
| P01/F10 | Diagnose and document controlled failures; Evidence discriminates wrong host, wrong key, firewall scope, unavailable service, and nonzero job status | G03, G04, G06, G08, G09, G10 |
| P01/F11 | Rotate and revoke a temporary credential; Replacement works before old authorization is removed; old key rejected and fresh baseline access retained | G11 |
| P01/F12 | Restore and document baseline; Approved changes reverted, fresh access confirmed, temporary listeners/jobs/keys removed, runbook and evidence reproducible | G12 |
| P01/N01 | Authorization and isolation; Written scope, private switch and recovery console confirmed before tests; no unrelated targets | G01, G06, G12 |
| P01/N02 | Least privilege; Ordinary user owns application/workspace; only administrator-approved Tier C operations elevated | G04, G05, G07 |
| P01/N03 | Identity integrity and confidentiality; Strict host verification, protected private keys, no secret-bearing logs, unchanged production trust settings | G03, G04, G08, G11 |
| P01/N04 | Minimal exposure; Exact bind and source scope, no wildcard application listener or unapproved forwarding | G05, G06, G08 |
| P01/N05 | Recoverability; Before-state, specific configuration backup, snapshot, retained known-good session, independently tested recovery | G01, G05, G06, G11, G12 |
| P01/N06 | Resource bounds; Sequential bounded attempts, small artifacts, no real training or public network charges | G01, G07, G08, G09 |
| P01/N07 | Reproducibility; Versions, sanitized relative paths, exact test IDs, command status and evidence class | G12, G13 |
| P01/N08 | Maintainability; Short understandable configuration templates, rationale, runbook and owner-approved handoff | G12, G13 |
| P01/N09 | Evidence integrity; Independent comparisons and manifest, no invented outputs, actual vs expected distinguished | G10, G12, G13 |

### 7.2 P02 — requirement-to-gate mapping

| Requirement ID | Original requirement and acceptance intent | Relevant gates |
| --- | --- | --- |
| P02/F01 | Define transfer direction, version contract, allowed paths and expected inventory. | G01, G02, G09 |
| P02/F02 | Prepare synthetic immutable sources and trusted source manifests before transfer. | G02 |
| P02/F03 | Admit source/destination ownership, available capacity, route and verified SSH. | G01, G03 |
| P02/F04 | Demonstrate SCP and SFTP small-file upload/download and independent comparisons. | G03, G04, G07 |
| P02/F05 | Use rsync over SSH with reviewed dry run, explicit scope and no deletion. | G05 |
| P02/F06 | Demonstrate unchanged-version replay and changed-version incremental behavior. | G05, G07 |
| P02/F07 | Interrupt one owned bounded transfer, inspect actual partial or no-partial state and recover the same stable version. | G06 |
| P02/F08 | Verify complete expected file set, sizes, CSV contents, full digests and required metadata. | G07, G08 |
| P02/F09 | Detect corruption, unexpected names, unsafe paths, unavailable source and incomplete transfer. | G04, G06, G08 |
| P02/F10 | Publish only verified complete versions under unique paths and preserve prior valid output. | G08, G09 |
| P02/F11 | Implement reproducible Bash-oriented automation, explicit status handling and bounded retries. | G10, G11 |
| P02/F12 | Record provenance, transfer evidence, diagnostic runbook, cleanup and recovery proof. | G02, G11, G12 |
| P02/N01 | Authorization; Two isolated admitted VMs, explicit endpoints and ordinary user; no public traffic. | G01, G03 |
| P02/N02 | Confidentiality; Verified SSH host key, approved credential, no secrets in logs, no agent forwarding. | G03, G04, G11 |
| P02/N03 | Scope; Fixed names, private owned directories, no traversal, broad glob or symlink use. | G01, G05, G08, G09 |
| P02/N04 | Resource budget; 4 MiB maximum single recovery artifact; one active transfer; low rate and finite deadlines. | G01, G06, G10 |
| P02/N05 | Integrity; All expected file digests equal independent trusted oracle; exact expected file set and CSV records. | G02, G07, G08 |
| P02/N06 | Reliability; Failed or uncertain attempt cannot publish; one approved recovery retry per scenario. | G06, G08, G09, G10 |
| P02/N07 | Recoverability; Previously verified version retained and independently rechecked after failure. | G09, G11 |
| P02/N08 | Reproducibility; Commands/options/versions, UTC, exact scope and results recorded without secrets. | G10, G11, G12 |
| P02/N09 | Maintainability; Separate preparation, transfer, verification, publication and cleanup logic; clear status meanings. | G09, G10, G11 |

### 7.3 P03 — requirement-to-gate mapping

| Requirement ID | Original requirement and acceptance intent | Relevant gates |
| --- | --- | --- |
| P03/F01 | Scope and dependency inventory; Explicit authorized endpoint, network namespace, account, protocol and contract | G01 |
| P03/F02 | Name and route diagnosis; Separate NSS result, direct DNS observation if available, and destination-specific routing | G02 |
| P03/F03 | Transport and process diagnosis; TCP/UDP distinction, owned listener inspection, port conflict and bind-scope interpretation | G02, G06 |
| P03/F04 | TLS identity and trust verification; Correct CA/name accepted; wrong name and untrusted CA rejected without bypass | G03 |
| P03/F05 | HTTP and response validation; Separate curl result, HTTP status, exactly one JSON object and semantic health | G04 |
| P03/F06 | Timeout, retry and proxy reasoning; Bounded policy; no automatic unsafe retries or unauthorized bypass | G05 |
| P03/F07 | Remote access and service-state inspection; Fresh verified SSH, scoped socket/process checks, optional systemd evidence | G06 |
| P03/F08 | Negative-case classification; Correctly identify observed failing layer without inventing root cause | G02, G03, G04, G05, G09 |
| P03/F09 | Log correlation; Match same-run service and exact ID; validate HTTP category and plausible UTC window | G07 |
| P03/F10 | Evidence protection and transfer; Minimize, validate, redact and verify complete sanitized artifact set | G08 |
| P03/F11 | Remediation and recovery; Reviewed minimal action, independent retest, baseline preservation | G09, G10 |
| P03/F12 | Operational runbook and replay; Reproducible Bash implementation, decision tree, independent test suite and handoff | G11, G12 |
| P03/N01 | Authorization and isolation; All active requests are to admitted local/private fixtures only | G01, G06 |
| P03/N02 | Confidentiality; No real credentials or raw operational logs in submission; private staging | G01, G08 |
| P03/N03 | Trust integrity; No disabling TLS or SSH host verification; no unauthorized proxy bypass | G03, G05, G06, G08 |
| P03/N04 | Resource discipline; Finite deadlines, request budgets, small bodies, bounded logs and capture | G01, G05, G11 |
| P03/N05 | Correctness under failure; Fail closed on missing/malformed status, ambiguous evidence or local processing error | G04, G09, G10, G11 |
| P03/N06 | Reproducibility; Exact fixture version, command versions, conditions and independent replay | G08, G11, G12 |
| P03/N07 | Recoverability; Last valid result remains unchanged after a failed attempt | G10 |
| P03/N08 | Maintainability; Clear state model, small components, documented outputs and explicit errors | G11, G12 |
| P03/N09 | Evidence integrity; Trusted source digests, matching files and limitations; no fabricated evidence | G07, G08, G11 |

## 8. Evidence-based verification procedure

### 8.1 Shared review workflow

1. Review scope and admission before running anything. A reviewer is not automatically authorized to connect to the learner's VM or read its credentials. Agree on safe roles, time windows, approved fixture and recovery owner. Do not request private keys or copy a learner's decrypted signing identities. A review may use an independently authorized test identity. If live observation requires privileged action, the admitted administrator performs only the agreed operation.
2. Read the requirement, gate and test contracts before examining the result. Check exact endpoint, version, namespace, interface, identity, policy context and intended outcomes. Ask the learner to predict the positive and negative behavior and state what observation would disprove their hypothesis.
3. Inspect the artifact and implementation: sanitized configuration/template, script boundaries, explicit exit capture, safe input and output paths, resource limits, failure handling, code clarity and documentation. Inspect the actual approved effective configuration in private when permitted; a sanitized template is not proof of deployment.
4. Verify evidence completeness and integrity. Compare actual results against the predeclared oracle, not against a digest generated from the received artifact alone. Independently recompute relevant values, ensure complete expected inventory and review file modes. Confirm no hidden unauthorized artifact or unreviewed output is included.
5. Independently replay at least one positive and one negative case per project from a fresh admitted state, plus the critical checks listed below and any changed or failed mandatory condition. If a test is hazardous to repeat, use the approved disposable topology, specific recovery plan and administrator; stop and leave pending if safe execution is unavailable. Verify fresh authentication, live service state, expected identity and exact artifact version rather than reuse cached results.
6. Ask the learner to defend decisions, identify alternative hypotheses and implement or reason through an independent safe variation allowed by the assignment. Use a new attempt ID; do not reveal the required implementation or provide a completed solution during assessment. A peer may observe but must not silently substitute their execution for the learner's.
7. Verify post-test recovery and cleanup with independent observations. Review any incident, unresolved cause, missing environment, optional branch or limitation. Fill the test register, gate register, item marks and final decision only after review. Preserve prior assessment records and re-review changed or dependent evidence.

### 8.2 Project 01: reviewer focus and evidence anchors

Read the P01 implementation milestones and test table. Verify all 14 tests and 13 gates; the following checks establish why simple observations are insufficient.

| Review focus | Necessary corroboration | Reject or leave pending when |
|---|---|---|
| Admission and networking | Annotated private topology; actual interface/address/prefix, namespace, destination-specific route, source choice, NSS/DNS distinction; confirmed console and backup | An assigned IP is the only network evidence, route/context is wrong or DNS evidence is absent and required |
| Host trust | Independently obtained host fingerprint, separate trust record, fresh positive connection and changed-pin rejection with original pin intact | Unverified first-use acceptance, disabled checking or reused session substitutes for independent trust |
| Authentication and permission | Intended available user key accepted freshly, known unauthorized key offered and rejected once, non-root identity, actual owner/group/mode and access constraints | Another credential or password fallback succeeded, the rejected key was not available, or account permissions exceed scope |
| Management and firewall | Actual effective client/server context, active rule manager and scoped source/destination/protocol/port; preserved access; positive A and negative B against live fixture with route/owner checks; restored policy while fixture remains healthy | A successful command merely changed a rule; failure is due to stopped fixture, wrong address or unrelated route; no authorized peer or console |
| Remote execution and transfer | Fixed marker and remote exit 7, reviewed argument boundary, correct workspace, 13-byte artifact, trusted digest and independent byte comparison, mode/inventory | SSH exit interpreted without remote marker, wrong path, copy is checked only by command exit |
| Private service | Actual loopback listener on both hosts, independently verified application response; scoped peer negatives; destination failure with original listener observation; teardown and baseline access | `ExitOnForwardFailure` or a listening port alone claimed as end-to-end verification; unintended binding or forwarding |
| Session and job | Same verified host/session/pane and job identity across reconnect; no duplicate, five ordered steps plus exit 0; separate exit-7 outcome | Session name or existing pane alone used as proof; final exit missing or a replacement job silently launched |
| Rotation and restoration | New key works before old one revoked; fresh old-key rejection plus new/baseline success; actual restored policy/access and cleanup, no test key or listener unintentionally retained | Agent removal used as revocation, prior access lost, baseline not independently rechecked |
| Defense and runbook | Actual investigation distinguishes competing hypotheses, precise stop/rollback point, safe variation, evidence paths and limitations | Unsafe trial-and-error, unsupported causal claim, copied procedure with no independent verification |

Use the P01 deliverables under `workstation-submission/` (requirements, topology, baseline, sanitized configuration and change plans, test/access/transfer/job records, diagnostics, restoration, runbook, reproducibility and reviewed evidence manifest). The [hardening lesson](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) and [firewall verification lesson](../SC06-Firewalls-and-Remote-Access-Hardening/37-basic-firewall-rule-configuration-and-verification.md) define operational restrictions. Verify source exclusion from the correct network path; a timeout or refusal alone is not proof of a particular firewall rule. If a service is intentionally loopback-only, a negative private-NIC request is expected regardless of firewall state: use the separate authorized firewall fixture for the actual enforcement test.

### 8.3 Project 02: reviewer focus and evidence anchors

| Review focus | Necessary corroboration | Reject or leave pending when |
|---|---|---|
| Source oracle and provenance | Exact immutable two-file versions, two-data-row CSV (17 bytes), deterministic bounded binary (4 MiB), timestamp/version and manifest made before transfer; independent content check | Source replaced during recovery; checksum copied only from destination; Lab 05 one-row fixture substituted |
| Secure path and account | Both approved isolated endpoints, fresh host verification, ordinary user, intended owned directories and sufficient capacity; actual path and mode checks | Host trust weakened, uncontrolled symlink/path expansion, arbitrary manifest entry or unrelated file tree |
| SCP/SFTP | Actual separate round trips including specified missing-source case, source unchanged, independent digest, bytes and metadata | Transfer exit alone; local copies offered as remote evidence |
| Initial and incremental rsync | Exact dry-run scope and trailing-slash interpretation, actual remote execution; unchanged replay; changed v2 with same-size CSV and unchanged binary; no inadvertent deletes | Dry run counted as actual transfer; size alone accepted; published version modified in place |
| Interruption and recovery | Actual bounded interruption, recorded status and observed partial or absence; source unchanged, receiver quiescent, one controlled recovery attempt, actual statistics and full final comparison | Claimed resume offset/reused bytes without stats, blind retry on uncertain remote process, mismatching source prefix |
| Integrity and metadata | Exact expected filenames and count, trusted size/digest for every file, independent CSV parser and expected rows, mode/owner/time contract | Valid checksum of one selected file hides an extra file; manifest accepts parent traversal/absolute names; checksum selection treated as final verification |
| Negative tests and publication | Same-size corruption and modified binary rejected, missing/extra/duplicate/unsafe entries rejected, unknown result fail-closed; collision refused, previous verified version intact and consumer recovery independently verified | A failed output replaces last-good artifact; concurrent writer assumptions not controlled; rename claimed as crash durability |
| Bash and runbook | Learner-authored bounded transfer controller, explicit actual statuses, failure handling, resource notes, replay and cleanup | Unbounded retry, missing state, unknown exit treated as success, full guided script copied without adaptation |

A partial directory may be absent after interruption; the P02 contract permits a documented supported restart instead of claiming matched-block reuse. Actual remote interruption, verified same-version recovery and final integrity remain mandatory. Require recorded statistics if reuse is claimed; a minimum matched percentage is not required. Local fallback exercises can establish related primitives, but cannot pass the integrated remote project. Refer to [Lab 05](../Labs/05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) and [rsync lesson](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md). Do not retest by mutating an immutable source or published directory; use a separate approved copy.

Resource calculations for reviewer sanity checks (theoretical, not observations): 4 MiB = 4,194,304 bytes; 512 KiB/s = 524,288 B/s, ideal full payload time 8 s; the target rate is not guaranteed wire speed. Two versions of 17 + 4,194,304 bytes contain 8,388,642 bytes; three additional 4 MiB scratch files add 12,582,912 bytes; total 20,971,554 bytes. A 32 MiB proposed capacity threshold leaves 12,582,878 bytes before filesystem/metadata/other overhead; inspect actual free space. If observed 1 MiB matched in a 4 MiB recovered binary, that is 25% of reconstructed file bytes, not measured link savings. Use actual statistics rather than expecting those numbers from every run.

Use the full `transfer-submission/` specification: trusted control manifests for both versions, fixture and learner scripts, transfer and recovery records, checksum/parser and metadata evidence, publication and rollback, resource and cleanup records, runbook, reproducibility and evidence manifest.

### 8.4 Project 03: reviewer focus and evidence anchors

| Review focus | Necessary corroboration | Reject or leave pending when |
|---|---|---|
| Scope and network | Actual admitted namespace/interface, lookup/route and intended listener ownership, bounded TCP/UDP tests; permitted simulated DNS/route cases labeled | Unapproved DNS or public API calls, wrong target, raw-socket permission interpreted as packet loss |
| HTTP and timing | Same-request transfer exit, HTTP status, actual response and timing metadata; bounded 2 s connect/4 s normal request, 4 KiB fixture body; separate application delay test | curl exit 0 accepted as HTTP success; HTTP indicator 000 called server response; single loopback timing generalized |
| TLS | Correct name and trust accepted, wrong name and untrusted certificate rejected under strict verification; private temporary key removed, no global trust changes | Certificate display, SNI or connection alone treated as identity; verification weakened |
| Response contract | Actual curl success plus exact HTTP 200, exactly one JSON object with status `ok` and string `request_id`; negative status/shape/type cases independently rejected | Last JSON value alone used, stale body reused, degraded status accepted, unknown parser result treated as healthy |
| Retry and proxy | Documented approved proxy path, conceptual proxy test or approved actual case; at most one reviewed transient GET retry in separate scenario, no blind auth/429/POST retry | No request budget, unauthorized bypass, real quota/auth mechanism inferred from synthetic HTTP code |
| Remote and correlation | Fresh verified SSH, approved client/server or tunnel comparison, exact listener/owner, actual service state as applicable, scoped UTC window; actual instrumented mock IDs/status/window and mismatch/duplicate rejection; secure evidence transfer | Only server process active, wrong host/session, constant mock ID claimed unique; absence of logs assumed proof of no event |
| Classification | Observed failure category, competing hypotheses, smallest discriminating test, owner and stop/escalation; explicit unresolved cause | Restart as default diagnosis; timeout automatically blamed on network; 500 automatically blamed on model |
| Preservation and runbook | Previous valid record unchanged after failures, independent healthy retest, exact evidence manifest and reviewed cleanup; learner controller fails closed on missing or ambiguous status | Error overwrites previous good result, output contains secrets, evidence assumed reproducible without replay |

Use the exact health contract from [lesson 34](../SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md) and P03. A string-valued empty request ID can satisfy the minimum type-only health contract; it does not satisfy the separate correlation contract. Do not silently strengthen or weaken that predicate while marking the minimum gate. Multiple JSON values fail even if the final object is healthy. A failed transport cannot be rescued by a successful parse of a stale file. Actual receipt of a synthetic 401/403/429 is evidence of the response category, not of real policy enforcement. For correlation use [lesson 35](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md)'s instrumented fixture, not the shared mock's fixed ID. Compare ID, event status, same-run context and time window, allowing documented clock offset; coincidence is not proven causation. No raw journal export, secrets or prompt content. Systemd is inspected only when present and relevant; a foreground fixture can supply actual synthetic log events. Required remote comparisons remain pending when no remote environment exists.

The [Lab 03](../Labs/03-http-status-headers-timing-and-tls-inspection.md) TLS and [Lab 08](../Labs/08-controlled-network-latency-and-packet-capture-lab.md) measurement contracts apply. One exact UDP echo and comparable HTTP timing are required in P03/T20; packet capture and iperf are optional when admitted. No fabricated throughput or ping measurements. If doing optional trials use the specified caps (5 Mbit/s TCP, 2 Mbit/s UDP, 5 s, one stream, approved endpoints; capture 12 packets, 96-byte snaplen, 10 s). A snapshot limit does not ensure that no payload is retained. Measurement and capture require separate permission and privacy controls.

Use the `diagnostics-submission/` specification, including requirements, topology, health contract, fixtures, learner controller/tests, test matrix, request and timing records, synthetic event and correlation summaries, remote observations, diagnostic findings, decision tree, runbook, limitations, recovery/cleanup, reproducibility and evidence manifest.

### 8.5 Optional improvements (not additional pass conditions)

| Improvement | Permitted boundary |
|---|---|
| Clearer diagrams or more concise configuration comments | Same scope, no new exposure or unsupported claims |
| Additional safe fixture variation | Preapproved, bounded, no answer supplied to independent challenge |
| More readable and maintainable Bash functions or tests | No unsafe dynamic command execution; original functional contract retained |
| Additional comparative timing, packet or transfer statistics | Only where permitted, with measured vs theoretical distinction; no stress testing |
| More explicit incident/rollback documentation | Sanitized, exact recovery owner and evidence, no real incident recreated |
| More accessible reviewer navigation or machine-readable summaries | No secret or private endpoint data in shared export; evidence references traceable |

Do not require optional GUI tools, new SSH features, external DNS, actual Jupyter, cloud GPU, real model weights, production credentials, additional firewall stacks, enterprise IAM, production monitoring, distributed tracing, or fleet orchestration. They do not raise the maximum score. A learner can achieve the full rubric within the existing authorized environment using clearer evidence, sound design, reproducibility and independent reasoning.

## 9. Reusable reviewer and learner records

These blank templates are additional assessment records, not changes to the original project submission trees. Store them in a separate admitted private review workspace and include only reviewed sanitized evidence if exporting. One record per project per assessment attempt. Use safe aliases; preserve sensitive actual topology and credential-related records only in approved private locations. Relative evidence filenames point into the reviewed submission, not arbitrary filesystem paths. Do not include keys, passphrases, agent sockets, headers/tokens, raw logs, TLS session data, unrelated traffic or real prompt contents. Check both contents and metadata before sharing.

### 9.1 Admission and outcome cover sheet

| Field | Learner/reviewer entry |
|---|---|
| Project ID / attempt ID | |
| Learner / independent reviewer alias | |
| Start/end UTC, environment and OS/tool versions | |
| Fixture version and trusted source manifest reference | |
| Authorized endpoint aliases, actual private scope reference and recovery owner | |
| Prior prerequisite evidence and outstanding blockers | |
| Approved operation/change plan and resource limits | |
| Required test count / required subcases | |
| Mandatory gate count | |
| Safety incident register reference / current open veto status | |
| Independent positive and negative replay references | |
| Item marks sheet reference / known-point subtotal or final sum | |
| Final decision, reasons, unresolved limitations and reviewer confirmation | |
| Follow-up remediation or re-assessment plan | |

### 9.2 Test attempt register

Use the following TSV header in the existing test register or a separate reviewer copy. Each row is one actual attempt or explicitly labeled fallback. Keep separate child attempt rows for subcases. Do not insert raw tabs/newlines into individual fields; use safe relative references instead. Include an `expected` field declared before the test, plus actual status/observation and reviewer conclusion. `not-attempted` and `not-available` are explicit, not zero. The table below is a field contract rather than executed data.

```text
project_id	test_id	attempt_id	child_case	utc_start	utc_end	scope_alias	fixture_version	evidence_kind	expected	actual_observation	command_exit_or_na	evidence_path	outcome	reviewer	limitation_next_action
```

For each project record all listed parent tests and required subcases. A conceptual substitute permitted by the project is recorded as conceptual evidence and judged only on that permitted competency. Required live tests that cannot run remain pending. Optional tests are separately flagged with the source clause; not-required is not pass. An unexpected negative-case result requires a fresh controlled retest after remediation.

### 9.3 Gate register

```text
project_id	gate_id	status	test_attempt_ids	requirement_ids	evidence_paths	independent_check_ref	decision_rationale	limitation_next_action	reviewer	decision_utc
```

Prepopulate only IDs and `not-assessed` statuses using §5. Do not prepopulate passes, numerical marks or observed outputs. All mandatory gates must be present exactly once per final attempt. A gate cannot pass on a test from another project with the same ID. Reuse prerequisite evidence only when explicitly appropriate and current; reverify current environment identity, authorization and state. A changed fixture, host, config or source version can invalidate related previous test evidence.

### 9.4 Score sheet (copy separately for P01, P02 and P03)

All 20 marks initially blank. Enter 0, 2, 4 or 5 only after assessment, with evidence and anchor rationale. Leave pending items blank and record the reason; never count blank as a zero awarded to the learner. Maximum 5 per item; do not round or normalize. An optional improvement must not be required to obtain the baseline four points.

| Item | Maximum | Mark (blank until assessed) | Evidence / anchor rationale |
| --- | --- | --- | --- |
| A1 | 5 |  |  |
| A2 | 5 |  |  |
| A3 | 5 |  |  |
| I1 | 5 |  |  |
| I2 | 5 |  |  |
| I3 | 5 |  |  |
| I4 | 5 |  |  |
| I5 | 5 |  |  |
| S1 | 5 |  |  |
| S2 | 5 |  |  |
| S3 | 5 |  |  |
| S4 | 5 |  |  |
| V1 | 5 |  |  |
| V2 | 5 |  |  |
| V3 | 5 |  |  |
| V4 | 5 |  |  |
| R1 | 5 |  |  |
| R2 | 5 |  |  |
| R3 | 5 |  |  |
| R4 | 5 |  |  |

| Domain | Maximum | Assessed subtotal | Pending maximum |
|---|---:|---:|---:|
| A | 15 | | |
| I | 25 | | |
| S | 20 | | |
| V | 20 | | |
| R | 20 | | |
| Total | 100 | | |

Record the final sum only when all marks and mandatory evidence/review are complete. Known-point subtotal is the sum of numeric marks; pending maximum is five times the number of blank items. Neither the subtotal nor a best-case bound is a final grade. Keep the gate and veto outcomes separate from score arithmetic. Validate the count and allowed values before summing; reject missing, duplicate or out-of-range item IDs/marks instead of silently correcting them.

### 9.5 Independent review and defense record

| Check | Evidence / reviewer conclusion |
|---|---|
| Actual approved environment and fresh initial state independently established | |
| Positive replay ID, expected/actual outcome | |
| Negative replay ID, expected/actual rejection and positive control | |
| Critical project-specific checks in §8.2–8.4 reviewed | |
| Independent digest, count, unit or timing interpretation | |
| Safe variation selected without supplying a completed solution | |
| Learner explained rationale, trade-offs and evidence limitations | |
| Regression tests after changes and failed cases | |
| Complete file inventory, privacy review and manifest verified | |
| Recovery, baseline access, cleanup and remaining resources verified | |
| Unresolved disagreement, missing tools/evidence, or required owner decision | |

Examples of defense prompts (not complete answers or new mandatory tests): explain how you know the host identity is independent of user authentication; identify evidence that differentiates a live firewall denial from an absent listener; explain why an interrupted transfer cannot always be resumed, and how you would protect a prior version; defend the distinction between a response timeout and a failed TCP connect; explain why a matched ID without a matching time window is insufficient; explain a safe cleanup plan and what would cause you to stop. The reviewer chooses a safe variation from the existing project contract. Allow independent thought; do not pre-teach the specific solution during evaluation.

### 9.6 Remediation and incident ledger

```text
project_id	attempt_id	finding_id	gate_or_test	severity	utc	observed_issue	containment_or_stop	owner	corrective_action	dependent_tests	fresh_retest_ref	independent_review_ref	status
```

Keep remediation targeted: establish cause or explicitly note unknown, propose the smallest permitted change, preserve previous valid state, obtain authorization, replay the affected positive/negative cases and any dependent tests, re-evaluate relevant gate/item scores, then close only after review. A successful modification command is not evidence that recovery succeeded. A closed incident still remains in the historical ledger. Never leave public exposure or insecure trust in place for a subsequent grader.

## 10. Reproducibility, integrity and final submission review

Check original project submission trees from [Projects README](README.md); retain all required files and reviewer-added records separately. Require exact approved source identity (version/digest), expected inventory, result timestamps/units, tool versions, scope and test IDs, sanitized commands/configuration, explicit limits and exit status. Do not use a hash over an unreviewed arbitrary manifest. Before checksum processing confirm approved relative filenames, no unexpected/symlink entries, correct ownership and exact file set, no traversal; use stable reviewed content. Independently recompute digest with a second implementation or independently run the same standard tool on the trusted source and received copy; record which was done. Hashes establish byte equality against a trusted reference, not confidentiality, authorization, truth of observations or automatic provenance.

Use a separate stable evidence export, not a mutable working directory or a self-referential manifest. A negative integrity check uses an owned copy, not corruption of a known-good original. Verify source/destination inventory and digest after transfer. Review actual configuration and private operational evidence in the authorized setting; export only minimum necessary sanitized fields. Confirm raw secret-bearing materials were never included in the submission. Do not publish private captures or broad logs even if their checksums match. A scoped local observation establishes only the checked host/context/time. If an expected result or owner cannot be confirmed, record uncertainty. If a source changes, repeat independent validation before relying on earlier evidence.

### 10.1 Cleanup and restoration gate review

- P01: independently verify restored effective policy, before/after reviewed baseline, fresh management access, precisely revoked temporary authorizations, owned listeners/tunnels/jobs/agents absent, no unrelated modifications. Confirm any authorized retained baseline resource is documented, not destroyed.
- P02: stop owned transfer processes on both endpoints, verify stable source and valid published versions remain, remove only approved failed staging/partial data after review, retain previous verified version for recovery, verify recipient artifact and no unintended delete.
- P03: stop owned synthetic fixtures/tunnels, verify listener absence, remove disposable TLS private material and unnecessary private evidence, preserve approved last-good output, verify sanitized logs and remote state. Do not restart production services or change global CA/proxy/firewall state.

If verification of actual cleanup is missing, leave the corresponding gate pending. If unsafe change or loss occurred, apply veto and recovery process. The reviewer may use a minimal read-only inventory, but no broad process termination, reset, arbitrary recursive deletion or uncontrolled network probes are justified by assessment.

## 11. Integrated project readiness and downstream handoff

| Project | Mandatory gates | Test scenarios | Score /100 (blank) | Veto status | Independent review | Final decision |
|---|---:|---:|---|---|---|---|
| P01 | 13 | 14 | | | | Not assessed |
| P02 | 12 | 14 | | | | Not assessed |
| P03 | 12 | 20 | | | | Not assessed |

Do not compute a combined grade that hides an individual failed project. A project may be `pending` even after excellent local component tests. The integrated readiness decision requires all three independently accepted, safety restored, learner able to explain decisions and complete an approved variation, required live checks verified, and applicable prerequisite/mastery assessment satisfied. A completed curriculum file is not an implemented project, and reviewer approval of instructional material is not approval of learner performance.

The project guide preserves the individual estimated 17–28 hours of active implementation, whereas the parent roadmap allocates 10–17 hours including project review and assessment. This planning discrepancy remains to be reconciled by the curriculum owner; neither estimate is a time limit or justification to omit tests. Schedule the actual lab and review based on learner readiness and authorized resources. Do not use unnecessary paid services or bigger artifacts to earn marks.

After verification, return to the [module README](../README.md), [command-recall drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md) and [mastery assessment](../mastery-assessment.md). Links to scheduled documents may not yet resolve in an incomplete checkout. Reuse only verified outputs and documented limitations in Linux performance troubleshooting and the integrated capstone. Subsequent Data Engineering, DevOps, Backend and ML learning can build on secure access, artifact integrity and layered service diagnosis; none of these projects certifies production fleet management, durable distributed workload recovery, enterprise identity, real AI inference quality or production SLOs.

**Exit condition:** 13 + 12 + 12 mandatory gates independently verified, all required tests satisfied (including required remote branches), no unresolved safety veto, each project at least 80/100 under the proposed approved mechanism, complete reproducible evidence and cleanup, and independent reviewer confirmation. Any unmet prerequisite, pending review, missing evidence or failed condition must be recorded honestly. No learner has been assessed by the creation of this document.
