# Agentic Workflow Integration — Supplementary Roadmap

**Revision:** 2026-11-25  
**Status:** Proposed compact curriculum and project-tree specification; not implemented lesson files.  
**Proposed optional root:** `09-Agentic_Workflow_Integration_Supplement/`  
**Replaces:** `Roadmap_Agentic_Workflow_Integration.md` as an independent study track.  
**Position:** Optional companion to the nine existing roadmaps; not a tenth mandatory roadmap.

## 1. Purpose and scope

Learn the incremental skills needed to embed AI agents in real business processes: choose deterministic automation or agents, integrate legacy systems and low-code platforms, route work to humans, govern citizen-built workflows, and validate operational and business outcomes. Study this as a targeted supplement while implementing existing portfolio projects, not as another full agent engineering course.

The original index lists 18 sections, 35 folders and 217 Markdown entries. All original paths are accounted for in the disposition register in this document. Repeated topics are **referenced, not deleted from the broader curriculum**. Original lesson contents were not supplied; coverage is inferred from the indexes and proposed additions, not certified mastery. The standalone root changes from `08-` to `09-` only to avoid colliding with `08-Shipped_Projects_Portfolio/`. If all additions are merged into the existing tracks, no separate directory is necessary.

## 2. Existing curriculum references (study once)

| ID | Roadmap | Relevant coverage |
|---|---|---|
| R1 | Data Engineering, DevOps and ML | Data pipelines, IAM, DevOps, MLOps, monitoring |
| R2 | ML Specialization | G4 agents and sequential decisions; G10 efficient systems; G12 trustworthy ML; G13 data/evaluation |
| R3 | Backend and Distributed Systems | §§14, 19–23, 25–29: scheduling, durable systems, APIs, cost, reliability and agent architecture |
| R4 | AI Engineering Gap Closure | G15–17; backend §§35–41: identity, delegated authority, security, enterprise integration, fleet, capstones |
| R5 | Full-Stack AI Engineering | §§05, 08–10, 12–16: AI UX, RAG, agent integration, security and operations |
| R6 | Enterprise Cloud AI Services (updated) | §§03–04, 06, 09, 12, 16–23, 28: managed agents, identity, governance, cost and deployment |
| R7 | Solution Engineering (updated) | §§02–05, 11–12, 16, 19–20, 26–28: process discovery, customer value and implementation |
| R8 | AI Product and Business Strategy (updated) | §§03–10, 12–13, 18, 22–23: product evaluation, autonomy, economics, change and governance |
| R9 | Shipped Projects Portfolio (updated) | P19 durable agent; P20 gateway; P21 eval; P26 security; P27 customer solution; P35 data ops; P37 agent fleet; P38 FinOps |

R4 introduces extensions into the R2/R3 directory trees; its section numbers are not new independent backend tracks. P denotes existing project numbers, S denotes supplementary modules. References are topic/section anchors, not claims of exact equivalent lessons.

## 3. Learning sequence and practical gates

| Module | Focus | Required deliverable / completion gate |
|---|---|---|
| S00 | Orientation | Set up local sandbox, fake customer systems, seed synthetic records, budgets and access boundaries. No production credentials. |
| S01 | Process redesign | As-is/to-be BPMN or swimlane map; define owners, exceptions, baseline and explicit autonomy for each step; justify why each AI step is needed. |
| S02 | Integration and low-code | Implement same bounded workflow using one low-code platform and code-first equivalent. Test duplicate events, rate limits, schema changes, revoked credentials and disallowed connectors; compare measured cost, portability and maintainability. |
| S03 | Human routing | Implement a review queue with priority, reviewer identity, evidence, expiry, escalation and reassignment. Denial, expiry, revoked approval and duplicate review must produce no unauthorized side effects. |
| S04 | Simulation and evaluation | Use versioned cases and repeatable baseline; replay traces with secrets removed; shadow mode produces no real writes. Record task success, error severity, escalation rate, latency, cost per successful outcome and review effort; exercise wrong-action containment and recovery. |
| S05 | Integrated capstone | Reuse P19 or P35 (optionally P37/P38); demonstrate an end-to-end workflow across two mock systems, validated access control, human review, operational evidence and a business case; obtain peer review if available. |

Suggested use: finish relevant prerequisites before each lab. If a required artifact already exists in a shipped project, link it and add only the missing evidence. One platform is enough; compare alternatives conceptually. No paid enterprise license, cloud subscription or real customer data is required for the baseline labs. Where a platform is unavailable, use a local workflow runner or simulated connector and label the limitation.

## 4. Complete active project tree

All Markdown files below specify lessons, lab briefs or standards to be created; no placeholders are represented as already implemented code. The original-path register is an appendix within this index and is not a second set of required lessons.

| Module / support directory | Folders including named directory | Markdown files |
|---|---:|---:|
| `00-Orientation-and-Reuse-Map/` | 2 | 7 |
| `00-Shared_Standards_and_Templates/` | 1 | 7 |
| `01-Business-Process-Redesign-and-Autonomy-Boundaries/` | 2 | 8 |
| `02-Enterprise-Integration-and-Low-Code-Automation/` | 2 | 12 |
| `03-Human-Task-Routing-and-Operational-Adoption/` | 2 | 10 |
| `04-Agent-Operational-Simulation-and-Business-Outcome-Validation/` | 2 | 12 |
| `05-Industry-Workflow-Case-Studies-and-Integrated-Capstone/` | 2 | 10 |
| Root-level support files | 0 | 5 |
| **Total (excluding root and this index)** | **13** | **71** |

```text
09-Agentic_Workflow_Integration_Supplement/
├── 00-Orientation-and-Reuse-Map/
│   ├── Projects/
│   │   ├── 01-bootstrap-mock-crm-erp-and-ticketing-sandbox.md
│   │   └── README.md
│   ├── 01-scope-prerequisites-and-skip-rules.md
│   ├── 02-sandbox-budget-data-rights-and-tooling.md
│   ├── 03-evidence-and-completion-standard.md
│   ├── README.md
│   └── completion-gate.md
├── 00-Shared_Standards_and_Templates/
│   ├── README.md
│   ├── capstone-acceptance-checklist.md
│   ├── connector-contract-and-data-policy-template.md
│   ├── cost-per-outcome-and-incident-evidence-template.md
│   ├── human-approval-and-escalation-policy-template.md
│   ├── process-map-and-step-selection-template.md
│   └── scenario-replay-and-shadow-evaluation-template.md
├── 01-Business-Process-Redesign-and-Autonomy-Boundaries/
│   ├── Projects/
│   │   ├── 01-redesign-a-broken-process-with-deterministic-baseline.md
│   │   └── README.md
│   ├── 01-as-is-to-be-bpmn-and-swimlanes-applied-to-agent-workflows.md
│   ├── 02-deterministic-rpa-llm-agent-and-human-step-selection.md
│   ├── 03-exception-paths-process-owners-and-autonomy-boundaries.md
│   ├── 04-value-risk-effort-and-workflow-redesign-decision.md
│   ├── README.md
│   └── completion-gate.md
├── 02-Enterprise-Integration-and-Low-Code-Automation/
│   ├── Projects/
│   │   ├── 01-build-one-workflow-in-n8n-or-power-automate-and-code-first.md
│   │   ├── 02-sandbox-legacy-connector-with-mcp-adapter-and-contract-tests.md
│   │   └── README.md
│   ├── 01-ipaas-rpa-and-native-crm-itsm-agent-platforms.md
│   ├── 02-n8n-zapier-make-and-power-automate-selection-matrix.md
│   ├── 03-hybrid-code-first-and-low-code-workflow-contracts.md
│   ├── 04-legacy-ui-and-database-integration-boundaries.md
│   ├── 05-connector-data-mapping-source-of-truth-and-failure-reconciliation.md
│   ├── 06-workflow-portability-export-versioning-and-lock-in.md
│   ├── 07-citizen-developer-governance-connector-policies-and-shadow-automation.md
│   ├── README.md
│   └── completion-gate.md
├── 03-Human-Task-Routing-and-Operational-Adoption/
│   ├── Projects/
│   │   ├── 01-approval-inbox-with-expiry-escalation-and-audit.md
│   │   └── README.md
│   ├── 01-event-to-agent-to-human-routing-and-ownership.md
│   ├── 02-priority-queues-sla-deadlines-escalation-and-reassignment.md
│   ├── 03-reviewer-workload-fatigue-rubber-stamping-and-separation-of-duties.md
│   ├── 04-review-interface-evidence-explanations-and-action-boundaries.md
│   ├── 05-human-agent-role-redesign-training-and-feedback.md
│   ├── 06-approval-timeout-revocation-and-workflow-resume.md
│   ├── README.md
│   └── completion-gate.md
├── 04-Agent-Operational-Simulation-and-Business-Outcome-Validation/
│   ├── Projects/
│   │   ├── 01-replay-and-shadow-mode-evaluation-with-fixed-test-set.md
│   │   ├── 02-wrong-action-and-runaway-cost-incident-drill.md
│   │   └── README.md
│   ├── 01-simulated-users-mock-systems-and-trajectory-fixtures.md
│   ├── 02-privacy-safe-trace-replay-and-regression-comparison.md
│   ├── 03-shadow-mode-staged-autonomy-and-human-baseline.md
│   ├── 04-task-success-business-outcomes-error-severity-and-review-sampling.md
│   ├── 05-cost-per-successful-outcome-and-quality-matched-comparison.md
│   ├── 06-agent-specific-incident-game-days-compensation-and-recovery.md
│   ├── 07-release-decision-evidence-and-operational-handoff.md
│   ├── README.md
│   └── completion-gate.md
├── 05-Industry-Workflow-Case-Studies-and-Integrated-Capstone/
│   ├── Projects/
│   │   ├── 01-capstone-governed-enterprise-workflow-integration.md
│   │   ├── 02-capstone-review-and-merge-evidence-into-shipped-portfolio.md
│   │   └── README.md
│   ├── 01-customer-support-and-service-desk-workflow.md
│   ├── 02-finance-procurement-and-document-review-workflow.md
│   ├── 03-it-data-platform-and-sre-operations-workflow.md
│   ├── 04-hr-sales-and-marketing-workflow-risk-boundaries.md
│   ├── 05-cross-industry-patterns-failure-modes-and-evidence-review.md
│   ├── README.md
│   └── completion-gate.md
├── README.md
├── learning-plan.md
├── original-topic-disposition-register.md
├── prerequisite-map.md
└── reference-source-register.md
```

## 5. Integrated capstone implementation brief

**Scenario:** A service-desk or data-operations request arrives through a mock ticketing API. A deterministic workflow validates inputs and determines the route. An agent retrieves approved context and proposes a bounded action. A policy service enforces tenant and tool permissions. A human reviewer approves a specific action, or rejects/escalates it. A durable worker executes the authorized action once, records its outcome and provides a safe compensation path. All actions use synthetic data.

**Reuse:** P19 for durable workflow, P26 for threat tests, P35 for incident remediation if selected, P37 for fleet integration if required, P20/P38 for metering and cost controls. Do not create a separate platform from scratch.

| Acceptance test | Evidence required |
|---|---|
| Functional | At least two mock enterprise systems; happy path plus exception paths; deterministic baseline. |
| Authorization | Tenant isolation; denied action, stale token and expired approval blocked; reviewer approval bound to exact payload and version. |
| Reliability | Duplicate event produces one authorized effect; crash/restart resumes; retry bounded; compensation tested for reversible actions. |
| Human operations | Prioritized queue, escalation and reassignment; capture reviewer effort and decision quality; no automatic approval of high-impact actions. |
| Evaluation | Versioned set of at least 20 representative synthetic cases including failures; compare baseline and agent on identical cases, document limits and uncertainty. |
| Shadow mode | No production side effects; compare proposals against a human or labeled reference. |
| Cost and capacity | Set a budget, max steps and concurrency limits; record tokens, tool/API fees, retries and review effort. Compare cost per verified successful outcome, not only tokens. |
| Governance | Connector allowlist, environment separation, credential management, workflow inventory and owner, redacted trace and incident log. |
| Release and recovery | Run tests before release, canary or simulated staged rollout, kill switch and rollback/compensation drill. |
| Delivery | README, diagram, test report, limitations, runbook, demo, reuse links and evidence of business outcome. Real user validation is optional and must be authorized. |

These are proposed learning gates, not industry certification requirements. Set scenario-specific quality, latency and cost thresholds before testing; do not claim universal production readiness. A reproducible sandbox is not a validated enterprise deployment.

## 6. Migration and topic coverage register

| Original section | Supplement destination | Reuse existing curriculum | Disposition |
|---|---|---|---|
| `00-Agentic_Workflow_Integration_and_Operations-Overview` | S00 | R3 §27; R4 G15 and §§35–39; R6 §§03–04 | Reuse orientation; bootstrap sandbox and apply shared gates. |
| `01-Agents-in-Business-Processes-Fundamentals` | S01 | R7 §§02–05, 19; R8 §§03–06, 10 | Consolidate process mapping, agent suitability, task decomposition and workflow redesign. |
| `02-Enterprise-System-Integration-Patterns-for-Agents` | S02 | R4 §38; R3 §§14, 19–20, 25, 27 | Reuse connector fundamentals; focus on iPaaS, legacy systems, native platforms and boundary tests. |
| `03-Low-Code-and-Workflow-Automation-Platforms` | S02 | R6 §§06, 09, 12, 18–19, 24; R7 §26 | Retain low-code comparison and citizen automation governance; choose one implementation platform. |
| `04-Triggers-Scheduling-and-Human-Task-Routing` | S03 | R3 §§14, 27; R4 §§38–39; R5 §10 | Reuse scheduling and durable execution; deepen human queues, SLA escalation and reviewer workload. |
| `05-Agent-Identity-Authentication-and-Delegated-Access` | S02/S03 (integration evidence only) | R4 §§35–36; R6 §03; R4 G15 | No repeat identity lessons; prove delegated identity and credential revocation in the sandbox. |
| `06-Authorization-Policy-and-Permission-Governance-for-Agents` | S02/S03 (integration evidence only) | R4 §§35, 37–38; R4 G15; R5 §12 | Reuse authorization/policy theory; test action permissions, separation of duties and negative paths. |
| `07-Agent-Testing-Simulation-and-Pre-Launch-Validation` | S04 | R2 G4; R4 G15 and §41; R9 P19/P21/P26 | Keep simulation, trace replay and release-gate exercises; reuse general evaluation and red-team lessons. |
| `08-Evaluating-Agents-on-Business-Outcomes` | S04 | R7 §§11–12, 27; R8 §§07–08, 12, 18; R9 P21/P38 | Retain shadow pilot, outcome/error severity and sampling; use existing financial and metric frameworks. |
| `09-Agent-Operations-Monitoring-SLOs-and-On-Call` | S04 (incident evidence only) | R3 §§22, 27; R4 §39; R6 §23; R9 P24/P37 | Reuse metrics, SLOs, monitoring, kill switch and on-call knowledge; exercise these controls in incident drill. |
| `10-Agent-Cost-Optimization-and-Capacity-Management` | S04 (benchmark evidence only) | R3 §§25–27; R4 §39; R6 §§16–17, 21; R9 P20/P38 | Reuse routing, caching, budgets and capacity; compare quality-adjusted cost per outcome. |
| `11-Agent-Change-Management-Versioning-and-Release-Control` | S04 (release evidence only) | R1 Stage 5D; R4 §39; R6 §22; R8 §09 | Reuse versioning and release controls; demonstrate canary/rollback in integrated tests. |
| `12-Agent-Incident-Response-and-Reliability-Playbooks` | S04 | R4 G15 (security operations), §§37–39; R3 §§19–20, 22; R9 P35/P37 | Retain agent-specific wrong actions, cost incidents, compensation and game day. |
| `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms` | S05 (reuse existing platform) | R4 §39; R3 §§21, 27; R9 P37 | Do not rebuild fleet platform; optional integration into P37 and reuse its load/tenancy tests. |
| `14-Governance-Compliance-and-Auditability-for-Workflow-Agents` | S02/S03/S05 (governance evidence) | R2 G12/G15; R4 §§35–39; R6 §§18–19; R8 §§22–23 | Reuse compliance theory; retain low-code policy checks, workflow evidence and ownership sign-off. |
| `15-Human-Agent-Collaboration-Adoption-and-Process-Change` | S03 | R5 §§05, 10; R7 §§16, 20, 27; R8 §§06, 18 | Retain human-agent role design, review ergonomics, training and adoption feedback. |
| `16-Reference-Architectures-and-Industry-Case-Studies` | S05 | R6 §20; R7 §19; R3 §32; R9 P19/P27/P35 | Keep workflow-specific case studies; select one realistic industry capstone, not six new products. |
| `17-Agentic-Workflow-Integration-and-Operations-Capstones` | S05 | R4 §41; R9 P19/P26/P35/P37/P38 | Consolidate six original capstones into one integration capstone and one evidence review. |

## 7. Recommended merge placement (no changes to other files made)

| Supplement | Preferred permanent home if merged |
|---|---|
| S00 | R9 portfolio orientation and R4 shared standards |
| S01 | R7 discovery/feasibility and industry playbooks |
| S02 | R4 §38 enterprise integration, R6 managed AI and governance, R7 §26 forward deployed engineering |
| S03 | R5 §10 agent product integration and R7 delivery/customer enablement |
| S04 | R9 P19/P21/P26/P35/P38, R4 §41 |
| S05 | R9 portfolio capstones and R7 industry solution playbooks |

## 8. Primary reading references

- [OMG BPMN 2.0.2](https://www.omg.org/spec/BPMN/2.0.2/) — process modeling notation.
- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents) — workflow versus agent selection and simplicity.
- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — trajectory and outcome evaluation.
- [Microsoft: Power Platform security and governance](https://learn.microsoft.com/en-us/power-platform/admin/governance-considerations) — environments, access and governance.
- [Microsoft: Power Platform data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention) — connector and data protection policies.

Consult official documentation for the chosen low-code platform, its licensing, supported connectors, authentication, export and deployment features before each lab. The references support the practice areas; they do not certify this roadmap.

## Appendix A — Complete original-path disposition ledger

This ledger preserves every original Markdown relative path for traceability, including README and project briefs. It is **not** additional active coursework. Each section’s destination and prerequisite references apply to all paths listed under it; retained labs consolidate related entries and repeated technical topics are reused from existing tracks. Original folder paths are inferable from the full relative paths. The root README is mapped to the revised orientation.

Original root: `08-Agentic_Workflow_Integration_and_Operations/`.

### Original section 00 — S00

Reuse: R3 §27; R4 G15 and §§35–39; R6 §§03–04. Reuse orientation; bootstrap sandbox and apply shared gates.

- `00-Agentic_Workflow_Integration_and_Operations-Overview/Projects/01-agent-sandbox-with-mock-enterprise-systems-bootstrap.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/Projects/README.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/01-scope-and-boundaries-with-the-agents-backend-and-cloud-trees.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/02-prerequisite-map-from-the-roadmap.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/03-tooling-and-platform-register.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/04-reliability-safety-and-reporting-standards.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/05-completion-gate.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/learning-plan.md`
- `00-Agentic_Workflow_Integration_and_Operations-Overview/README.md`

### Original section 01 — S01

Reuse: R7 §§02–05, 19; R8 §§03–06, 10. Consolidate process mapping, agent suitability, task decomposition and workflow redesign.

- `01-Agents-in-Business-Processes-Fundamentals/Projects/01-process-mapping-and-agent-opportunity-assessment.md`
- `01-Agents-in-Business-Processes-Fundamentals/Projects/02-automation-vs-agent-vs-human-decision-record.md`
- `01-Agents-in-Business-Processes-Fundamentals/Projects/03-redesigned-workflow-with-agent-and-human-steps.md`
- `01-Agents-in-Business-Processes-Fundamentals/Projects/README.md`
- `01-Agents-in-Business-Processes-Fundamentals/01-business-process-basics-and-process-mapping.md`
- `01-Agents-in-Business-Processes-Fundamentals/02-bpmn-and-workflow-modeling-for-ai-teams.md`
- `01-Agents-in-Business-Processes-Fundamentals/03-rules-based-automation-rpa-and-agents-compared.md`
- `01-Agents-in-Business-Processes-Fundamentals/04-where-agents-add-value-and-where-they-do-not.md`
- `01-Agents-in-Business-Processes-Fundamentals/05-task-decomposition-into-deterministic-and-agentic-steps.md`
- `01-Agents-in-Business-Processes-Fundamentals/06-defining-autonomy-boundaries-per-step.md`
- `01-Agents-in-Business-Processes-Fundamentals/07-estimating-value-risk-and-effort-for-a-workflow.md`
- `01-Agents-in-Business-Processes-Fundamentals/08-workflow-redesign-instead-of-automating-a-broken-process.md`
- `01-Agents-in-Business-Processes-Fundamentals/README.md`

### Original section 02 — S02

Reuse: R4 §38; R3 §§14, 19–20, 25, 27. Reuse connector fundamentals; focus on iPaaS, legacy systems, native platforms and boundary tests.

- `02-Enterprise-System-Integration-Patterns-for-Agents/Projects/01-agent-connected-to-crm-and-ticketing-apis.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/Projects/02-mcp-server-wrapping-a-legacy-enterprise-system.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/Projects/03-integration-failure-and-data-quality-test-suite.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/Projects/README.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/01-integration-landscape-erp-crm-itsm-hris-and-collaboration-tools.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/02-api-webhook-and-event-based-integration-for-agents.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/03-wrapping-systems-as-agent-tools-and-mcp-servers.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/04-ipaas-and-integration-platforms-in-agent-architectures.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/05-legacy-systems-ui-automation-and-database-access-risks.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/06-idempotency-retries-and-side-effects-across-systems.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/07-data-mapping-schema-drift-and-source-of-truth-conflicts.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/08-integration-testing-and-sandbox-environments.md`
- `02-Enterprise-System-Integration-Patterns-for-Agents/README.md`

### Original section 03 — S02

Reuse: R6 §§06, 09, 12, 18–19, 24; R7 §26. Retain low-code comparison and citizen automation governance; choose one implementation platform.

- `03-Low-Code-and-Workflow-Automation-Platforms/Projects/01-n8n-or-power-automate-agent-workflow.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/Projects/02-same-workflow-in-low-code-and-code-first-comparison.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/Projects/03-governance-review-of-citizen-built-agents.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/Projects/README.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/01-workflow-automation-platform-landscape.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/02-n8n-zapier-make-and-power-automate-compared.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/03-embedding-llm-and-agent-steps-in-low-code-flows.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/04-crm-and-itsm-native-agent-platforms-in-context.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/05-when-to-use-low-code-vs-code-first-orchestration.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/06-governing-citizen-developers-and-shadow-automation.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/07-limits-lock-in-and-scaling-of-low-code-platforms.md`
- `03-Low-Code-and-Workflow-Automation-Platforms/README.md`

### Original section 04 — S03

Reuse: R3 §§14, 27; R4 §§38–39; R5 §10. Reuse scheduling and durable execution; deepen human queues, SLA escalation and reviewer workload.

- `04-Triggers-Scheduling-and-Human-Task-Routing/Projects/01-event-triggered-agent-with-approval-inbox.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/Projects/02-escalation-and-sla-routing-design.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/Projects/03-human-review-queue-with-priority-and-audit.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/Projects/README.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/01-triggers-schedules-events-and-user-initiated-runs.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/02-queues-and-work-distribution-between-agents-and-humans.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/03-approval-flows-and-review-interfaces.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/04-escalation-timeouts-and-sla-handling.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/05-handling-partial-failure-and-resuming-long-workflows.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/06-notifications-and-communication-channels.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/07-human-workload-fatigue-and-rubber-stamping-risks.md`
- `04-Triggers-Scheduling-and-Human-Task-Routing/README.md`

### Original section 05 — S02/S03 (integration evidence only)

Reuse: R4 §§35–36; R6 §03; R4 G15. No repeat identity lessons; prove delegated identity and credential revocation in the sandbox.

- `05-Agent-Identity-Authentication-and-Delegated-Access/Projects/01-agent-identity-and-on-behalf-of-token-flow.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/Projects/02-secrets-and-credential-lifecycle-for-agent-tools.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/Projects/03-agent-access-audit-and-permission-review.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/Projects/README.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/01-why-agents-need-their-own-identity-model.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/02-service-accounts-managed-identities-and-workload-identity.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/03-oauth-delegation-and-on-behalf-of-patterns.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/04-per-user-vs-per-agent-vs-per-tenant-credentials.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/05-short-lived-scoped-tokens-and-just-in-time-access.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/06-secrets-management-and-rotation-for-tools.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/07-identity-in-multi-agent-and-agent-to-agent-calls.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/08-common-agent-identity-failures.md`
- `05-Agent-Identity-Authentication-and-Delegated-Access/README.md`

### Original section 06 — S02/S03 (integration evidence only)

Reuse: R4 §§35, 37–38; R4 G15; R5 §12. Reuse authorization/policy theory; test action permissions, separation of duties and negative paths.

- `06-Authorization-Policy-and-Permission-Governance-for-Agents/Projects/01-tool-level-policy-engine-for-an-agent.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/Projects/02-separation-of-duties-and-approval-policy-design.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/Projects/03-privilege-escalation-and-confused-deputy-test-suite.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/Projects/README.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/01-authorization-models-rbac-abac-and-relationship-based-access.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/02-tool-and-action-level-permissions.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/03-policy-engines-and-policy-as-code-for-agents.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/04-data-access-controls-and-row-level-permissions-in-agent-context.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/05-high-risk-action-approval-and-separation-of-duties.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/06-confused-deputy-and-privilege-escalation-risks.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/07-permission-reviews-and-least-privilege-over-time.md`
- `06-Authorization-Policy-and-Permission-Governance-for-Agents/README.md`

### Original section 07 — S04

Reuse: R2 G4; R4 G15 and §41; R9 P19/P21/P26. Keep simulation, trace replay and release-gate exercises; reuse general evaluation and red-team lessons.

- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/Projects/01-simulated-user-and-environment-test-harness.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/Projects/02-scenario-regression-suite-with-replay.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/Projects/03-pre-launch-readiness-review-for-an-agent.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/Projects/README.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/01-why-testing-agents-differs-from-testing-software.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/02-scenario-based-and-trajectory-level-testing.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/03-simulated-users-and-mock-environments.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/04-replaying-production-traces-as-regression-tests.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/05-testing-failure-handling-timeouts-and-tool-errors.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/06-load-chaos-and-cost-testing-for-agents.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/07-red-teaming-agents-before-launch.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/08-release-criteria-and-go-no-go-checklists.md`
- `07-Agent-Testing-Simulation-and-Pre-Launch-Validation/README.md`

### Original section 08 — S04

Reuse: R7 §§11–12, 27; R8 §§07–08, 12, 18; R9 P21/P38. Retain shadow pilot, outcome/error severity and sampling; use existing financial and metric frameworks.

- `08-Evaluating-Agents-on-Business-Outcomes/Projects/01-shadow-mode-pilot-with-human-comparison.md`
- `08-Evaluating-Agents-on-Business-Outcomes/Projects/02-agent-kpi-framework-and-measurement-plan.md`
- `08-Evaluating-Agents-on-Business-Outcomes/Projects/03-sampling-based-human-review-and-quality-report.md`
- `08-Evaluating-Agents-on-Business-Outcomes/Projects/README.md`
- `08-Evaluating-Agents-on-Business-Outcomes/01-task-success-vs-business-outcome-metrics.md`
- `08-Evaluating-Agents-on-Business-Outcomes/02-cost-per-task-and-time-saved-measurement.md`
- `08-Evaluating-Agents-on-Business-Outcomes/03-shadow-mode-and-staged-autonomy-rollouts.md`
- `08-Evaluating-Agents-on-Business-Outcomes/04-human-review-sampling-and-quality-assurance.md`
- `08-Evaluating-Agents-on-Business-Outcomes/05-judges-and-automated-evaluation-in-production.md`
- `08-Evaluating-Agents-on-Business-Outcomes/06-measuring-error-cost-and-severity.md`
- `08-Evaluating-Agents-on-Business-Outcomes/07-feedback-loops-and-continuous-improvement.md`
- `08-Evaluating-Agents-on-Business-Outcomes/08-reporting-agent-value-to-business-owners.md`
- `08-Evaluating-Agents-on-Business-Outcomes/README.md`

### Original section 09 — S04 (incident evidence only)

Reuse: R3 §§22, 27; R4 §39; R6 §23; R9 P24/P37. Reuse metrics, SLOs, monitoring, kill switch and on-call knowledge; exercise these controls in incident drill.

- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/Projects/01-agent-observability-dashboard-and-alerts.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/Projects/02-agent-slos-and-error-budget-policy.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/Projects/03-kill-switch-and-circuit-breaker-implementation.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/Projects/README.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/01-what-to-monitor-in-agent-systems.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/02-traces-logs-and-metrics-for-multi-step-runs.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/03-slis-and-slos-for-agents.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/04-alerting-on-quality-cost-and-behavior-anomalies.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/05-runaway-loops-budgets-and-kill-switches.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/06-on-call-ownership-and-escalation-for-agents.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/07-dashboards-for-engineers-and-business-owners.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/08-privacy-safe-logging-and-retention.md`
- `09-Agent-Operations-Monitoring-SLOs-and-On-Call/README.md`

### Original section 10 — S04 (benchmark evidence only)

Reuse: R3 §§25–27; R4 §39; R6 §§16–17, 21; R9 P20/P38. Reuse routing, caching, budgets and capacity; compare quality-adjusted cost per outcome.

- `10-Agent-Cost-Optimization-and-Capacity-Management/Projects/01-cost-per-outcome-model-and-optimization-experiment.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/Projects/02-model-routing-and-caching-for-agent-steps.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/Projects/03-per-agent-budget-and-chargeback-design.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/Projects/README.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/01-where-agent-cost-comes-from.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/02-token-budgets-and-context-management-for-cost.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/03-model-routing-small-models-and-cascades.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/04-caching-and-reuse-across-agent-runs.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/05-reducing-steps-planning-overhead-and-tool-call-waste.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/06-batch-and-asynchronous-execution-for-lower-cost.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/07-capacity-planning-quotas-and-concurrency-limits.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/08-cost-allocation-showback-and-cost-per-outcome-reporting.md`
- `10-Agent-Cost-Optimization-and-Capacity-Management/README.md`

### Original section 11 — S04 (release evidence only)

Reuse: R1 Stage 5D; R4 §39; R6 §22; R8 §09. Reuse versioning and release controls; demonstrate canary/rollback in integrated tests.

- `11-Agent-Change-Management-Versioning-and-Release-Control/Projects/01-agent-release-pipeline-with-eval-gates-and-canary.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/Projects/02-change-approval-board-process-for-agent-changes.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/Projects/03-rollback-and-deprecation-drill.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/Projects/README.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/01-what-counts-as-a-change-prompt-tool-model-and-policy.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/02-versioning-agents-tools-and-configurations.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/03-staged-rollouts-canaries-and-feature-flags-for-agents.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/04-change-approval-and-risk-tiering.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/05-rollback-and-safe-fallback-design.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/06-handling-provider-model-updates-and-retirements.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/07-change-communication-to-users-and-owners.md`
- `11-Agent-Change-Management-Versioning-and-Release-Control/README.md`

### Original section 12 — S04

Reuse: R4 G15 (security operations), §§37–39; R3 §§19–20, 22; R9 P35/P37. Retain agent-specific wrong actions, cost incidents, compensation and game day.

- `12-Agent-Incident-Response-and-Reliability-Playbooks/Projects/01-agent-incident-simulator-and-triage-playbook.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/Projects/02-containment-and-recovery-runbooks.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/Projects/03-postmortem-library-for-agent-failures.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/Projects/README.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/01-agent-incident-types-and-severity-levels.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/02-detection-containment-and-communication.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/03-handling-wrong-actions-data-exposure-and-runaway-cost.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/04-recovery-compensating-actions-and-cleanup.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/05-root-cause-analysis-for-non-deterministic-failures.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/06-blameless-postmortems-and-learning-loops.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/07-resilience-drills-and-game-days-for-agents.md`
- `12-Agent-Incident-Response-and-Reliability-Playbooks/README.md`

### Original section 13 — S05 (reuse existing platform)

Reuse: R4 §39; R3 §§21, 27; R9 P37. Do not rebuild fleet platform; optional integration into P37 and reuse its load/tenancy tests.

- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/Projects/01-multi-tenant-agent-platform-prototype.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/Projects/02-concurrency-isolation-and-fairness-load-test.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/Projects/03-multi-region-agent-failover-design.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/Projects/README.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/01-scaling-patterns-for-many-concurrent-agent-runs.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/02-queues-workers-and-backpressure-for-agents.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/03-tenant-isolation-quotas-and-fairness.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/04-state-storage-and-long-running-run-management.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/05-rate-limits-and-provider-capacity-constraints.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/06-multi-region-and-high-availability-designs.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/07-platform-teams-and-self-service-agent-hosting.md`
- `13-Scaling-Agent-Fleets-and-Multi-Tenant-Agent-Platforms/README.md`

### Original section 14 — S02/S03/S05 (governance evidence)

Reuse: R2 G12/G15; R4 §§35–39; R6 §§18–19; R8 §§22–23. Reuse compliance theory; retain low-code policy checks, workflow evidence and ownership sign-off.

- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/Projects/01-agent-audit-trail-and-evidence-pack.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/Projects/02-agent-risk-tiering-and-approval-framework.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/Projects/03-regulatory-mapping-for-an-agent-deployment.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/Projects/README.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/01-agent-governance-models-and-accountability.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/02-audit-trails-and-decision-records-for-agent-actions.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/03-human-oversight-requirements-and-evidence.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/04-privacy-data-protection-and-india-regulatory-context-to-be-checked-in-primary-sources.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/05-model-risk-management-applied-to-agents.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/06-records-retention-and-legal-hold-for-agent-logs.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/07-third-party-and-vendor-agent-risk.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/08-governance-reviews-and-continuous-assurance.md`
- `14-Governance-Compliance-and-Auditability-for-Workflow-Agents/README.md`

### Original section 15 — S03

Reuse: R5 §§05, 10; R7 §§16, 20, 27; R8 §§06, 18. Retain human-agent role design, review ergonomics, training and adoption feedback.

- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/Projects/01-human-agent-handoff-ux-and-role-design.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/Projects/02-adoption-and-training-plan-for-an-agent-rollout.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/Projects/03-trust-building-and-feedback-program.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/Projects/README.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/01-designing-roles-between-people-and-agents.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/02-handoff-design-and-explainability-for-reviewers.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/03-training-and-change-management-for-affected-teams.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/04-building-trust-and-managing-over-reliance.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/05-workforce-impact-and-responsible-transition.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/06-collecting-and-acting-on-user-feedback.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/07-scaling-adoption-across-teams.md`
- `15-Human-Agent-Collaboration-Adoption-and-Process-Change/README.md`

### Original section 16 — S05

Reuse: R6 §20; R7 §19; R3 §32; R9 P19/P27/P35. Keep workflow-specific case studies; select one realistic industry capstone, not six new products.

- `16-Reference-Architectures-and-Industry-Case-Studies/Projects/01-customer-support-agent-end-to-end-reference-build.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/Projects/02-finance-operations-or-it-operations-agent-design.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/Projects/03-case-study-library-of-agent-wins-and-failures.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/Projects/README.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/01-reference-architecture-method-for-workflow-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/02-customer-support-and-service-desk-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/03-finance-procurement-and-back-office-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/04-it-operations-devops-and-sre-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/05-hr-sales-ops-and-marketing-workflow-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/06-document-heavy-workflows-and-compliance-review-agents.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/07-patterns-across-cases-and-common-failure-modes.md`
- `16-Reference-Architectures-and-Industry-Case-Studies/README.md`

### Original section 17 — S05

Reuse: R4 §41; R9 P19/P26/P35/P37/P38. Consolidate six original capstones into one integration capstone and one evidence review.

- `17-Agentic-Workflow-Integration-and-Operations-Capstones/01-end-to-end-workflow-agent-with-enterprise-integrations.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/02-agent-security-identity-and-policy-design-package.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/03-agent-testing-evaluation-and-release-gate-suite.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/04-agent-operations-cost-and-scaling-runbook.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/05-agent-governance-and-incident-response-pack.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/06-agentic-workflow-readiness-assessment.md`
- `17-Agentic-Workflow-Integration-and-Operations-Capstones/README.md`

### Original root support

- `README.md` → revised root README / S00 orientation.

## Appendix B — Validation and change summary

- Original Markdown paths accounted for: 217 of 217.
- Original folders: 35 (excluding root).
- Revised active Markdown entries: 71; active folders: 13; numbered modules: 6.
- Reduction in active index entries: 146 (67.3%). This measures file entries, not learning hours or a measured duplicate rate.
- The original source is unchanged. No prior roadmap was edited. This document is the consolidated optional supplement.
- Source coverage and file counts are verified at index level only; no claim is made about existing lesson content, project implementation, enterprise access or actual production maturity.
