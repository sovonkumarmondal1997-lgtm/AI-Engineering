# Roadmap Solution Engineering

**Revision:** 2026-11-25 | **Track:** Solution Engineering and Customer Delivery | **Status:** Revised curriculum specification, not an inventory of newly created lesson files or completed projects.

**Proposed root:** `06-Solution_Engineering_and_Customer_Delivery/` (previously `05-Solution_Engineering_and_Customer_Delivery/`). This avoids a conflict with the updated `05-Cloud_AI_Services_for_Enterprise/` root. The index filename remains `Roadmap_Solution_Engineering.md`. The seven roadmap documents form a combined curriculum, not a mandatory seven-step sequence.

## 1. Purpose and scope

Develop a technically credible, customer-facing engineer who can discover business problems, assess whether AI is appropriate, design and validate solutions, communicate evidence, support procurement, implement customer-specific integrations, coordinate production delivery and measure realized business outcomes. This track covers pre-sales, post-sales, forward deployed engineering (FDE), technical consulting and solution architecture practice; responsibility varies by employer and engagement. It is not a replacement for hands-on engineering, domain training, legal review or professional experience.

Every original relative folder and filename is preserved (only the proposed root changes). New entries extend the existing sections; three new advanced sections cover customer-embedded engineering, delivery management and startup validation. All entries describe intended future lessons or project specifications; this index does not create those files or certify competency.

## 2. Relationship to the six existing roadmaps

| Existing roadmap | Prerequisites to reuse | Distinct application in this track |
|---|---|---|
| 01 — Data Engineering, DevOps and ML | Programming, data engineering, mathematics, ML, DevOps, MLOps | Technical feasibility, baseline workflows, implementation estimates |
| 02 — ML Specialization | Models, RAG, agents, trustworthy ML, research, evaluation | Customer-owned benchmarks, model choice and task acceptance |
| 03 — Backend and Distributed Systems | APIs, integration, inference, reliability, system design | Customer environment integration, technical constraints and handoff |
| 04 — AI Engineering Gap Closure | AI product architecture, enterprise security, delegated identity, knowledge operations | Discovery-to-architecture traceability, customer sign-off and risk ownership |
| 05 — Full-Stack AI Engineering | Frontend/backend, testing, product workflows | Credible demos, usable prototypes and customer-facing pilot implementation |
| 06 — Enterprise Cloud AI Services | Managed cloud platforms, IAM, FinOps, cloud governance, deployment | Customer-specific cloud selection, cost models, delivery scope and procurement |

**Non-duplication rule:** reference relevant prerequisite lessons rather than reteaching ML algorithms, agent architecture, cloud setup, frontend, backend, distributed systems or security fundamentals. New modules apply these skills in customer engagements. Some overlap is deliberate at the application and evidence level; this revision is not an exhaustive duplication audit of all individual lessons in the six other roadmaps.

## 3. Learning sequence and evidence gates

| Phase | Sections | Required evidence before advancing |
|---|---|---|
| Orientation and role | 00–02 | Scenario pack, stakeholder map, role and ownership boundaries |
| Discovery and qualification | 03–05 | As-is/to-be process, traceable requirements, feasibility decision, architecture options |
| Communication and demos | 06–08 | Evidence-backed presentation, reproducible demo, safe failure handling |
| PoC and validation | 09–11 | Charter, approved data plan, benchmark with baseline, acceptance decision |
| Commercial and risk | 12–15, 17–18 | Assumption-based ROI/TCO, cost estimate, evidence matrix, SOW, risk disclosures |
| Enablement and industry context | 16, 19, 21–22 | Workshop, industry playbook, ownership and field feedback, operational metrics |
| Delivery and FDE | 20, 26–27 | Runnable integration, release and rollback evidence, operational ownership, value review |
| Startup path (optional specialization) | 28 | Validated problem, design-partner criteria, paid-pilot proposal, unit economics |
| Career and assessment | 23–24, 25 | Role-specific portfolio, mock engagements and integrated capstones |

Section numbers are retained for compatibility, not strict study order. Study 26–27 before the relevant capstones in 25; section 28 is optional for employment-only goals. Start discovery practice early and revisit it as technical competence develops. Use fictional or synthetic customer scenarios until explicit permission and access are available; distinguish simulations from real client engagements.

### Mandatory module and project standards

- **Discovery:** document observed problems, stakeholder roles, current process, baseline, constraints, assumptions and source dates. Separate facts, hypotheses and proposed solutions. Evaluate deterministic alternatives and the no-build option.
- **Architecture:** trace requirements to design decisions, controls and acceptance tests. Document alternatives, costs, dependencies, threat model, data flows, ownership and unresolved risks. Obtain authorized review; do not imply customer approval when simulated.
- **Demo and PoC:** predefine scope, sample selection, success thresholds, failure/stop criteria, budget, data permissions and exit plan. Clearly label mock data, scripted paths, cached outputs and unsupported capabilities. Use representative holdout data, versioned prompts/models, repeatable code, human review and error analysis. Report negative results and limitations.
- **AI acceptance:** measure task success, groundedness or accuracy as appropriate, harmful failures, authorization, human escalation, latency, throughput and cost per successful task. Compare against a current-process or deterministic baseline. Use risk-based thresholds agreed before testing; do not claim universal accuracy, causal savings or production readiness from a small PoC.
- **Security and procurement:** use approved data, least privilege, tenant isolation, secret management, audit logs, retention/deletion plans and budget controls. Record claims with evidence and scope; consult appropriate legal/security/compliance owners for contracts, licenses, privacy and sector rules. Never claim compliance or certification solely from a vendor feature.
- **Commercial:** distinguish estimates from binding quotes; document currency, price date, usage, adoption, implementation/support costs, uncertainty and sensitivity. Avoid double-counting benefits; distinguish time released from cash savings. Review rights, responsibilities, scope, acceptance and change requests with authorized owners.
- **Delivery:** maintain milestones, dependencies, RAID (risks, assumptions, issues, dependencies), RACI (responsible, accountable, consulted, informed), change log, release approvals, monitoring, SLOs, rollback and incident escalation. Assign operational ownership before launch; document handover and hypercare exit. Production acceptance requires security, quality, operational and business sign-off as applicable.
- **Value realization:** agree metric definitions, baseline period, owner, target, measurement cadence and attribution limits. Compare actual adoption, performance and costs against assumptions; report confounders and corrective actions.
- **Evidence and ethics:** each module requires practice questions, a hands-on or role-play project, artifacts, tests or review rubric, and a completion gate. Each project specification should define inputs, tasks, outputs, acceptance criteria and reproducibility. Protect customer confidentiality, redact portfolio artifacts, label simulated evidence and obtain permission before publishing. Do not fabricate testimonials, endorsements, outcomes or commercial commitments.

### Capstone assessment

Use a 0–3 rubric per dimension (0 absent, 1 incomplete, 2 meets agreed criteria, 3 exceeds with evidence): discovery/requirements, architecture/alternatives, implementation/reproducibility where applicable, evaluation, security/risk, business case, delivery/ownership and communication. Require at least 2 in each applicable dimension; document and justify any not-applicable dimension. Critical privacy, authorization, safety or honesty failures block acceptance regardless of score. For production capstones, demonstrate a runnable integration in an authorized sandbox, acceptance tests, monitoring, cost limits, rollback and handoff. A mock proposal or simulated pilot is not real production experience.

## 4. Gap-closure traceability

| Identified improvement | Updated sections | Expected practical evidence |
|---|---|---|
| Forward deployed engineering | 01, 23–24, 26 | Customer-embedded integration, debugging, controlled deployment |
| Business process modeling | 02–03, 19 | BPMN/swimlanes, as-is/to-be, exceptions and bottleneck analysis |
| Enterprise AI feasibility | 03–05 | Data and access assessment, alternatives, readiness decision |
| PoC-to-production transition | 09–11, 20, 26–27 | Acceptance report, pilot, readiness gate, rollout and ownership |
| Engineering delivery management | 10, 17, 21, 27 | RAID, RACI, milestones, dependencies, change control |
| Enterprise AI evaluation | 09, 11, 18, 26 | Versioned holdout set, calibrated human review, reproducible results |
| Commercial delivery models | 13, 17, 28 | Fixed-price/T&M/managed/outcome models, scope and unit economics |
| AI intellectual property | 09, 14, 17, 28 | Rights register, license/contract review, authorized sign-off |
| Business value realization | 12–13, 20, 22, 27 | Baseline, KPI owners, adoption, actual cost and benefit review |
| Architecture governance | 05, 14, 18, 27 | ADRs, requirements traceability, review and sign-off |
| Curriculum completion standards | All numbered sections and shared standards | Practice, acceptance gates, reproducibility and evidence rubric |
| Startup-oriented solution engineering | 02–04, 15, 17, 28 | Design partners, paid-pilot validation, repeatability and go/no-go |

## 5. Primary reference sources

Use official live documentation and record the source, date, applicable scope and version before each engagement. These sources inform the curriculum additions; they do not prescribe every module, guarantee employment or constitute legal advice.

| Reference | Application |
|---|---|
| [OpenAI — Forward deployed engineering for enterprise AI](https://openai.com/business/forward-deployed-engineering/) | Customer workflows, integrations, evaluation and production deployment |
| [OpenAI — Deployment Lead, FDE](https://openai.com/careers/deployment-lead-fde-sf-san-francisco/) | Cross-team engagement leadership, production path and adoption |
| [OMG — BPMN 2.0 specification](https://www.omg.org/spec/BPMN/2.0/) | Standard notation for business-process modeling |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Risk identification, governance, measurement and management |
| [NIST AI RMF — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) | Generative AI risk and evaluation considerations |
| [MeitY — Acts and Policies](https://www.meity.gov.in/documents/act-and-policies) | Indian privacy and regulatory primary sources; check current applicable provisions and commencement dates with legal counsel |

For security questionnaires, pricing, model licenses, IP rights and sector-specific laws, use the actual provider contracts, customer policies, official regulator documents and authorized legal/compliance advice. No fixed prices, legal interpretations or service availability claims are assumed in this index.

## 6. Overview and inventory

Counts below include all tree entries except the root directory and this index itself. Folder counts include the numbered section folders, their subfolders and shared templates directory. Original file counts refer to the original tree, not only lessons.

| # | Subfolder | Folders | Original files | Added files | Updated files |
|---|---|---:|---:|---:|---:|
| Shared | `00-Shared_Standards_and_Templates` | 1 | 0 | 23 | 23 |
| 00 | `00-Solution_Engineering_and_Customer_Delivery-Overview` | 2 | 9 | 6 | 15 |
| 01 | `01-Solution-Engineering-Role-Sales-Motion-and-Engagement-Lifecycle` | 2 | 13 | 6 | 19 |
| 02 | `02-Customer-Market-and-Stakeholder-Understanding` | 2 | 13 | 5 | 18 |
| 03 | `03-Discovery-and-Requirements-Elicitation` | 2 | 14 | 8 | 22 |
| 04 | `04-Use-Case-Qualification-Prioritization-and-Feasibility` | 2 | 13 | 7 | 20 |
| 05 | `05-Solution-Design-and-Architecture-Proposals` | 2 | 13 | 7 | 20 |
| 06 | `06-Technical-Storytelling-Presentations-and-Executive-Briefings` | 2 | 13 | 5 | 18 |
| 07 | `07-Demo-Strategy-and-Craft` | 2 | 13 | 5 | 18 |
| 08 | `08-Demo-Engineering-and-Fast-Prototyping` | 2 | 13 | 6 | 19 |
| 09 | `09-Proof-of-Concept-Design-and-Scoping` | 2 | 13 | 6 | 19 |
| 10 | `10-Proof-of-Concept-Delivery-and-Execution` | 2 | 14 | 6 | 20 |
| 11 | `11-POC-Evaluation-Success-Metrics-and-Readouts` | 2 | 13 | 9 | 22 |
| 12 | `12-ROI-TCO-and-Business-Case-Modeling` | 2 | 14 | 6 | 20 |
| 13 | `13-Cost-Estimation-Sizing-and-Pricing-Models` | 2 | 13 | 6 | 19 |
| 14 | `14-Security-Compliance-and-Procurement-Questionnaires-and-RFPs` | 2 | 14 | 7 | 21 |
| 15 | `15-Objection-Handling-Competitive-Positioning-and-Negotiation-Support` | 2 | 13 | 5 | 18 |
| 16 | `16-Workshops-Facilitation-and-Customer-Enablement` | 2 | 13 | 5 | 18 |
| 17 | `17-Technical-Writing-Proposals-and-Statements-of-Work` | 2 | 12 | 7 | 19 |
| 18 | `18-AI-Specific-Solutioning-Expectations-Risk-and-Responsible-Positioning` | 2 | 14 | 7 | 21 |
| 19 | `19-Industry-Solution-Playbooks` | 2 | 14 | 6 | 20 |
| 20 | `20-Delivery-Handoff-Customer-Success-and-Expansion` | 2 | 13 | 8 | 21 |
| 21 | `21-Collaboration-with-Sales-Product-Engineering-and-Partners` | 2 | 12 | 5 | 17 |
| 22 | `22-Solution-Engineering-Operations-Tools-and-Metrics` | 2 | 12 | 6 | 18 |
| 23 | `23-Career-Growth-from-Solution-Engineer-to-Architect-and-Leader` | 2 | 11 | 5 | 16 |
| 24 | `24-Practice-Labs-Mock-Engagements-and-Interview-Preparation` | 2 | 11 | 6 | 17 |
| 25 | `25-Solution-Engineering-Capstones` | 1 | 7 | 6 | 13 |
| 26 | `26-Forward-Deployed-AI-Engineering-and-Customer-Embedded-Implementation` | 2 | 0 | 18 | 18 |
| 27 | `27-Enterprise-AI-Delivery-Management-Production-Transition-and-Value-Realization` | 2 | 0 | 19 | 19 |
| 28 | `28-Startup-Solution-Engineering-Design-Partners-and-Commercial-Validation` | 2 | 0 | 19 | 19 |
| — | Root support files | 0 | 1 | 5 | 6 |
| | **Total** | **58** | **328** | **245** | **573** |

## 7. Complete project tree

```text
06-Solution_Engineering_and_Customer_Delivery/
├── 00-Shared_Standards_and_Templates/
│   ├── ai-feasibility-and-readiness-scorecard-template.md
│   ├── architecture-decision-record-template.md
│   ├── as-is-to-be-process-map-template.md
│   ├── benefits-realization-and-kpi-owner-register.md
│   ├── capstone-acceptance-and-signoff-template.md
│   ├── customer-data-access-and-cleanup-checklist.md
│   ├── customer-discovery-and-stakeholder-map-template.md
│   ├── demo-claim-evidence-register-template.md
│   ├── design-partner-pilot-agreement-review-checklist.md
│   ├── engagement-charter-template.md
│   ├── handoff-runbook-and-hypercare-template.md
│   ├── model-and-data-rights-review-template.md
│   ├── module-completion-rubric.md
│   ├── poc-charter-and-evaluation-plan-template.md
│   ├── portfolio-evidence-and-confidentiality-checklist.md
│   ├── primary-source-and-claim-verification-register.md
│   ├── production-readiness-and-cutover-checklist.md
│   ├── raid-register-and-raci-template.md
│   ├── requirements-traceability-matrix-template.md
│   ├── roi-tco-and-assumption-register-template.md
│   ├── security-rfp-evidence-matrix-template.md
│   ├── statement-of-work-and-change-request-template.md
│   └── README.md
├── 00-Solution_Engineering_and_Customer_Delivery-Overview/
│   ├── Projects/
│   │   ├── 01-practice-customer-scenario-pack-and-portfolio-bootstrap.md
│   │   ├── 02-engagement-evidence-register-and-synthetic-customer-data-pack.md
│   │   └── README.md
│   ├── 01-scope-and-boundaries-with-the-cloud-ai-and-backend-trees.md
│   ├── 02-prerequisite-map-from-the-roadmap.md
│   ├── 03-tooling-template-and-asset-register.md
│   ├── 04-honesty-and-quality-standards-for-customer-facing-work.md
│   ├── 05-completion-gate.md
│   ├── 06-curriculum-dependency-and-non-duplication-map.md
│   ├── 07-learning-evidence-rubric-and-portfolio-privacy.md
│   ├── 08-sandbox-cost-data-and-customer-consent-rules.md
│   ├── completion-gate.md
│   ├── learning-plan.md
│   ├── practice-questions.md
│   └── README.md
├── 01-Solution-Engineering-Role-Sales-Motion-and-Engagement-Lifecycle/
│   ├── Projects/
│   │   ├── 01-role-map-solution-engineer-vs-architect-vs-consultant-vs-sales.md
│   │   ├── 02-engagement-lifecycle-playbook-for-one-deal.md
│   │   ├── 03-deal-review-and-lessons-learned-template.md
│   │   ├── 04-role-boundary-and-ownership-matrix-for-a-complex-ai-engagement.md
│   │   └── README.md
│   ├── 01-what-a-solution-engineer-does-and-why-the-role-exists.md
│   ├── 02-pre-sales-post-sales-and-field-engineering-variants.md
│   ├── 03-b2b-sales-cycle-stages-and-where-engineering-fits.md
│   ├── 04-enterprise-buying-process-and-the-buying-committee.md
│   ├── 05-working-with-account-executives.md
│   ├── 06-qualification-frameworks-and-technical-win-criteria.md
│   ├── 07-engagement-lifecycle-from-first-call-to-handoff.md
│   ├── 08-time-management-across-many-concurrent-opportunities.md
│   ├── 09-technical-win-vs-contract-win-vs-production-success.md
│   ├── 10-engagement-ownership-raci-and-escalation-boundaries.md
│   ├── 11-presales-vs-forward-deployed-vs-professional-services-delivery-models.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 02-Customer-Market-and-Stakeholder-Understanding/
│   ├── Projects/
│   │   ├── 01-account-research-brief-for-three-companies.md
│   │   ├── 02-stakeholder-map-and-influence-analysis.md
│   │   ├── 03-persona-playbook-for-technical-and-business-buyers.md
│   │   ├── 04-evidence-backed-customer-problem-hypothesis-and-stakeholder-validation.md
│   │   └── README.md
│   ├── 01-researching-a-customer-before-the-first-call.md
│   ├── 02-reading-annual-reports-earnings-calls-and-job-postings-for-signals.md
│   ├── 03-business-models-and-how-customers-make-money.md
│   ├── 04-stakeholder-mapping-champions-blockers-and-economic-buyers.md
│   ├── 05-personas-technical-buyer-business-buyer-and-end-user.md
│   ├── 06-industry-context-and-regulatory-environment-awareness.md
│   ├── 07-customer-maturity-and-readiness-assessment.md
│   ├── 08-competitive-landscape-and-incumbent-solutions.md
│   ├── 09-customer-workflow-observation-and-evidence-based-account-research.md
│   ├── 10-mapping-business-capabilities-process-owners-and-decision-rights.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 03-Discovery-and-Requirements-Elicitation/
│   ├── Projects/
│   │   ├── 01-discovery-call-script-and-question-bank.md
│   │   ├── 02-recorded-mock-discovery-with-self-review.md
│   │   ├── 03-discovery-summary-and-requirements-document.md
│   │   ├── 04-as-is-to-be-process-model-with-cycle-time-and-exception-analysis.md
│   │   ├── 05-requirements-traceability-matrix-with-conflicting-stakeholder-needs.md
│   │   └── README.md
│   ├── 01-goals-of-discovery-and-common-mistakes.md
│   ├── 02-structuring-a-discovery-conversation.md
│   ├── 03-asking-open-probing-and-quantifying-questions.md
│   ├── 04-uncovering-pain-impact-and-urgency.md
│   ├── 05-technical-discovery-current-architecture-data-and-constraints.md
│   ├── 06-separating-needs-from-stated-solutions.md
│   ├── 07-listening-note-taking-and-summarizing-back.md
│   ├── 08-discovery-with-multiple-stakeholders-and-conflicting-requirements.md
│   ├── 09-turning-discovery-into-a-written-requirements-summary.md
│   ├── 10-as-is-and-to-be-process-mapping-with-bpmn-and-swimlanes.md
│   ├── 11-process-bottlenecks-handoffs-exceptions-and-rework-analysis.md
│   ├── 12-requirements-traceability-and-non-functional-acceptance-criteria.md
│   ├── 13-data-owner-interviews-and-integration-access-discovery.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 04-Use-Case-Qualification-Prioritization-and-Feasibility/
│   ├── Projects/
│   │   ├── 01-use-case-scoring-matrix-and-prioritization-workshop.md
│   │   ├── 02-technical-feasibility-and-data-readiness-assessment.md
│   │   ├── 03-go-or-no-go-qualification-memo.md
│   │   ├── 04-ai-use-case-feasibility-spike-with-baseline-and-no-go-decision.md
│   │   └── README.md
│   ├── 01-is-this-a-good-opportunity-qualification-signals.md
│   ├── 02-business-value-vs-feasibility-prioritization.md
│   ├── 03-data-readiness-and-integration-feasibility.md
│   ├── 04-ai-and-automation-suitability-when-not-to-use-ai.md
│   ├── 05-estimating-effort-and-time-to-value.md
│   ├── 06-identifying-deal-risks-early.md
│   ├── 07-saying-no-or-not-yet-professionally.md
│   ├── 08-defining-a-minimum-credible-scope.md
│   ├── 09-baseline-workflow-vs-rules-vs-ml-vs-rag-vs-agent-feasibility.md
│   ├── 10-data-quality-permission-and-connector-readiness-checklist.md
│   ├── 11-model-provider-selection-evaluation-and-operational-feasibility.md
│   ├── 12-risk-adjusted-value-effort-and-dependency-scoring.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 05-Solution-Design-and-Architecture-Proposals/
│   ├── Projects/
│   │   ├── 01-reference-solution-architecture-for-a-customer-scenario.md
│   │   ├── 02-options-analysis-with-trade-offs-and-recommendation.md
│   │   ├── 03-architecture-review-with-customer-engineers.md
│   │   ├── 04-architecture-review-pack-with-adrs-threat-model-and-decision-log.md
│   │   └── README.md
│   ├── 01-from-requirements-to-solution-shape.md
│   ├── 02-reference-architectures-and-reusable-building-blocks.md
│   ├── 03-presenting-options-and-trade-offs-not-just-one-answer.md
│   ├── 04-integration-with-existing-customer-systems.md
│   ├── 05-non-functional-requirements-security-scale-and-reliability.md
│   ├── 06-diagramming-for-customer-audiences.md
│   ├── 07-total-solution-view-people-process-and-technology.md
│   ├── 08-validating-designs-with-customer-engineers.md
│   ├── 09-context-container-deployment-and-data-flow-views-for-customer-review.md
│   ├── 10-architecture-decision-records-assumptions-and-rejected-options.md
│   ├── 11-architecture-review-board-and-stakeholder-signoff.md
│   ├── 12-requirements-to-architecture-control-and-test-traceability.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 06-Technical-Storytelling-Presentations-and-Executive-Briefings/
│   ├── Projects/
│   │   ├── 01-thirty-minute-technical-presentation-with-recording-review.md
│   │   ├── 02-executive-briefing-one-pager-and-five-minute-pitch.md
│   │   ├── 03-presentation-rehearsal-with-hostile-questions.md
│   │   ├── 04-executive-decision-brief-with-evidence-and-unresolved-risks.md
│   │   └── README.md
│   ├── 01-structuring-a-narrative-problem-solution-and-proof.md
│   ├── 02-adapting-to-technical-executive-and-mixed-audiences.md
│   ├── 03-slides-that-support-instead-of-replace-the-speaker.md
│   ├── 04-explaining-complex-technology-in-simple-terms.md
│   ├── 05-handling-questions-live-and-admitting-what-you-do-not-know.md
│   ├── 06-virtual-and-in-person-presentation-skills.md
│   ├── 07-executive-communication-business-outcomes-and-risk.md
│   ├── 08-follow-up-communication-and-next-steps.md
│   ├── 09-communicating-evidence-confidence-and-uncertainty-to-executives.md
│   ├── 10-presenting-failed-experiments-and-options-without-overclaiming.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 07-Demo-Strategy-and-Craft/
│   ├── Projects/
│   │   ├── 01-demo-storyboard-for-one-customer-scenario.md
│   │   ├── 02-ten-minute-demo-with-before-and-after-comparison.md
│   │   ├── 03-demo-critique-and-redesign-exercise.md
│   │   ├── 04-demo-claim-audit-with-failure-and-limitation-walkthrough.md
│   │   └── README.md
│   ├── 01-purpose-of-a-demo-and-what-makes-one-persuasive.md
│   ├── 02-tell-show-tell-and-outcome-led-demo-structure.md
│   ├── 03-tailoring-demos-to-discovery-findings.md
│   ├── 04-demo-pacing-and-managing-audience-attention.md
│   ├── 05-demo-scripts-talk-tracks-and-signposting.md
│   ├── 06-showing-value-not-features.md
│   ├── 07-handling-interruptions-off-script-requests-and-live-failures.md
│   ├── 08-honest-demos-showing-limits-and-avoiding-overpromising.md
│   ├── 09-demo-claim-to-evidence-traceability-and-simulated-vs-live-disclosure.md
│   ├── 10-accessibility-and-customer-workflow-based-demo-acceptance.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 08-Demo-Engineering-and-Fast-Prototyping/
│   ├── Projects/
│   │   ├── 01-ai-demo-app-with-streamlit-gradio-or-react.md
│   │   ├── 02-resettable-demo-environment-with-synthetic-data.md
│   │   ├── 03-demo-reliability-kit-with-fallbacks-and-recordings.md
│   │   ├── 04-isolated-resettable-ai-demo-with-budget-and-replay-tests.md
│   │   └── README.md
│   ├── 01-building-demo-apps-quickly-with-python-ui-frameworks.md
│   ├── 02-lightweight-front-ends-for-customer-facing-demos.md
│   ├── 03-synthetic-and-anonymized-data-for-demos.md
│   ├── 04-demo-environments-resets-and-reproducibility.md
│   ├── 05-making-demos-reliable-fallbacks-caching-and-recordings.md
│   ├── 06-demoing-ai-systems-safely-with-non-deterministic-outputs.md
│   ├── 07-demoing-with-customer-data-and-confidentiality-rules.md
│   ├── 08-packaging-demos-for-reuse-by-the-team.md
│   ├── 09-demo-secret-management-tenant-isolation-and-expiring-sandboxes.md
│   ├── 10-versioned-demo-evaluation-data-and-reproducible-builds.md
│   ├── 11-demo-cost-budgets-resource-cleanup-and-fallback-disclosure.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 09-Proof-of-Concept-Design-and-Scoping/
│   ├── Projects/
│   │   ├── 01-poc-charter-with-scope-success-criteria-and-exit-rules.md
│   │   ├── 02-poc-plan-timeline-and-resource-estimate.md
│   │   ├── 03-poc-vs-pilot-vs-production-comparison-memo.md
│   │   ├── 04-signed-mock-poc-charter-with-evaluation-and-data-access-gates.md
│   │   └── README.md
│   ├── 01-poc-pilot-and-production-what-each-is-for.md
│   ├── 02-defining-hypotheses-and-measurable-success-criteria.md
│   ├── 03-scope-control-and-preventing-scope-creep.md
│   ├── 04-data-access-environment-and-prerequisite-planning.md
│   ├── 05-time-boxing-milestones-and-checkpoints.md
│   ├── 06-roles-and-responsibilities-between-vendor-and-customer.md
│   ├── 07-poc-agreements-and-commercial-terms-awareness.md
│   ├── 08-deciding-when-a-poc-is-not-worth-doing.md
│   ├── 09-customer-owned-evaluation-dataset-and-baseline-agreement.md
│   ├── 10-poc-acceptance-thresholds-sampling-plan-and-stop-conditions.md
│   ├── 11-poc-data-processing-permissions-cleanup-and-ip-agreement.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 10-Proof-of-Concept-Delivery-and-Execution/
│   ├── Projects/
│   │   ├── 01-two-week-poc-build-with-daily-status-notes.md
│   │   ├── 02-poc-risk-register-and-recovery-plan.md
│   │   ├── 03-customer-onboarding-and-enablement-plan.md
│   │   ├── 04-poc-change-request-and-integration-failure-recovery-drill.md
│   │   └── README.md
│   ├── 01-kickoff-and-alignment-with-customer-team.md
│   ├── 02-building-the-minimum-credible-poc-quickly.md
│   ├── 03-working-with-customer-data-and-access-constraints.md
│   ├── 04-status-communication-and-expectation-management.md
│   ├── 05-handling-blockers-delays-and-changing-requirements.md
│   ├── 06-involving-customer-engineers-and-building-champions.md
│   ├── 07-documentation-and-reproducibility-during-the-poc.md
│   ├── 08-security-and-data-handling-during-pocs.md
│   ├── 09-ending-a-poc-gracefully-whether-it-succeeds-or-not.md
│   ├── 10-dependency-tracking-and-change-request-control-during-poc.md
│   ├── 11-customer-environment-access-audit-and-integration-contract-tests.md
│   ├── 12-poc-cost-tracking-incident-escalation-and-exit-cleanup.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 11-POC-Evaluation-Success-Metrics-and-Readouts/
│   ├── Projects/
│   │   ├── 01-poc-evaluation-framework-with-quantitative-and-qualitative-criteria.md
│   │   ├── 02-poc-readout-deck-and-recommendation.md
│   │   ├── 03-poc-to-production-transition-plan.md
│   │   ├── 04-reproducible-customer-ai-benchmark-with-blinded-review-and-negative-results.md
│   │   ├── 05-acceptance-test-report-with-go-no-go-and-remediation-plan.md
│   │   └── README.md
│   ├── 01-translating-business-goals-into-measurable-poc-metrics.md
│   ├── 02-evaluating-ai-solutions-quality-cost-latency-and-risk.md
│   ├── 03-baselines-and-comparing-against-the-current-process.md
│   ├── 04-statistical-honesty-with-small-pilot-samples.md
│   ├── 05-collecting-user-feedback-and-adoption-signals.md
│   ├── 06-writing-the-poc-report-and-recommendation.md
│   ├── 07-presenting-results-including-negative-and-mixed-outcomes.md
│   ├── 08-planning-the-transition-from-poc-to-production.md
│   ├── 09-versioned-golden-datasets-holdout-splits-and-leakage-prevention.md
│   ├── 10-human-rater-calibration-disagreement-and-error-taxonomy.md
│   ├── 11-task-success-grounding-safety-and-cost-per-successful-task.md
│   ├── 12-confidence-intervals-representativeness-and-limitations-of-small-samples.md
│   ├── 13-customer-user-acceptance-testing-and-signoff-evidence.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 12-ROI-TCO-and-Business-Case-Modeling/
│   ├── Projects/
│   │   ├── 01-roi-model-with-conservative-base-and-optimistic-scenarios.md
│   │   ├── 02-tco-comparison-for-current-state-vs-proposed-solution.md
│   │   ├── 03-business-case-document-and-executive-summary.md
│   │   ├── 04-baseline-to-realized-value-model-with-attribution-and-double-counting-checks.md
│   │   └── README.md
│   ├── 01-value-drivers-revenue-cost-risk-and-productivity.md
│   ├── 02-baselining-the-current-state-cost-and-effort.md
│   ├── 03-building-an-roi-model-in-a-spreadsheet.md
│   ├── 04-payback-npv-and-the-finance-vocabulary-you-need.md
│   ├── 05-total-cost-of-ownership-including-hidden-costs.md
│   ├── 06-scenario-and-sensitivity-analysis.md
│   ├── 07-quantifying-ai-benefits-realistically-and-avoiding-inflated-claims.md
│   ├── 08-validating-assumptions-with-the-customer-s-finance-team.md
│   ├── 09-presenting-and-defending-the-business-case.md
│   ├── 10-benefit-ownership-realization-timing-and-attribution.md
│   ├── 11-separating-capacity-released-from-realized-cash-savings.md
│   ├── 12-risk-adjusted-cash-flow-and-adoption-sensitivity.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 13-Cost-Estimation-Sizing-and-Pricing-Models/
│   ├── Projects/
│   │   ├── 01-ai-workload-cost-estimator-tokens-compute-and-storage.md
│   │   ├── 02-sizing-and-capacity-estimate-for-a-customer-workload.md
│   │   ├── 03-pricing-model-comparison-for-a-proposed-solution.md
│   │   ├── 04-auditable-ai-sizing-and-cost-model-with-load-and-price-sensitivity.md
│   │   └── README.md
│   ├── 01-consumption-subscription-and-committed-pricing-models.md
│   ├── 02-estimating-cloud-and-infrastructure-cost-from-requirements.md
│   ├── 03-estimating-llm-and-ai-service-costs-from-usage-profiles.md
│   ├── 04-sizing-and-capacity-planning-for-customer-workloads.md
│   ├── 05-cost-optimization-levers-and-how-to-present-them.md
│   ├── 06-estimating-implementation-and-services-effort.md
│   ├── 07-discounts-commitments-and-enterprise-agreement-awareness.md
│   ├── 08-showing-cost-transparency-and-avoiding-bill-shock.md
│   ├── 09-usage-distributions-peak-load-token-cost-and-capacity-uncertainty.md
│   ├── 10-quality-adjusted-unit-economics-and-cost-per-successful-outcome.md
│   ├── 11-delivery-contingency-margin-and-commercial-estimate-vs-binding-quote.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 14-Security-Compliance-and-Procurement-Questionnaires-and-RFPs/
│   ├── Projects/
│   │   ├── 01-security-questionnaire-answer-library.md
│   │   ├── 02-rfp-response-with-compliance-matrix.md
│   │   ├── 03-data-flow-and-privacy-explainer-for-customer-reviewers.md
│   │   ├── 04-customer-security-evidence-pack-with-ip-and-data-rights-register.md
│   │   └── README.md
│   ├── 01-how-enterprise-security-and-procurement-reviews-work.md
│   ├── 02-common-security-questionnaire-themes-and-evidence.md
│   ├── 03-explaining-data-flows-encryption-and-access-controls.md
│   ├── 04-compliance-frameworks-and-certifications-in-plain-language.md
│   ├── 05-privacy-residency-and-india-regulatory-questions-to-be-checked-in-primary-sources.md
│   ├── 06-responding-to-rfps-rfis-and-tenders.md
│   ├── 07-contract-terms-and-technical-clauses-awareness.md
│   ├── 08-working-with-legal-security-and-compliance-teams-internally.md
│   ├── 09-keeping-a-reusable-answer-and-evidence-library.md
│   ├── 10-evidence-provenance-expiry-exceptions-and-control-ownership.md
│   ├── 11-model-license-data-rights-generated-output-and-third-party-ip-review.md
│   ├── 12-subprocessors-retention-deletion-and-cross-border-data-review.md
│   ├── 13-security-claims-vs-certified-scope-and-legal-signoff-boundaries.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 15-Objection-Handling-Competitive-Positioning-and-Negotiation-Support/
│   ├── Projects/
│   │   ├── 01-objection-handling-playbook-with-evidence.md
│   │   ├── 02-competitive-comparison-brief-fair-and-factual.md
│   │   ├── 03-role-play-of-a-skeptical-technical-buyer.md
│   │   ├── 04-competitive-technical-decision-with-verifiable-claims-and-open-issues.md
│   │   └── README.md
│   ├── 01-types-of-objections-and-what-they-really-mean.md
│   ├── 02-answering-technical-objections-with-evidence.md
│   ├── 03-handling-we-can-build-this-ourselves.md
│   ├── 04-competitive-positioning-without-disparaging-competitors.md
│   ├── 05-handling-security-cost-and-risk-objections.md
│   ├── 06-supporting-negotiations-with-technical-facts.md
│   ├── 07-managing-champion-and-blocker-dynamics.md
│   ├── 08-recovering-from-a-failed-demo-or-a-lost-stage.md
│   ├── 09-evidence-based-build-buy-partner-and-no-deal-tradeoffs.md
│   ├── 10-commercial-objection-escalation-and-authority-to-commit.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 16-Workshops-Facilitation-and-Customer-Enablement/
│   ├── Projects/
│   │   ├── 01-discovery-or-design-workshop-agenda-and-facilitation-kit.md
│   │   ├── 02-hands-on-enablement-session-with-lab-guide.md
│   │   ├── 03-hackathon-or-innovation-day-plan.md
│   │   ├── 04-customer-co-design-and-enablement-workshop-with-action-register.md
│   │   └── README.md
│   ├── 01-workshop-types-discovery-architecture-and-hands-on.md
│   ├── 02-designing-agendas-and-outcomes.md
│   ├── 03-facilitation-techniques-and-managing-group-dynamics.md
│   ├── 04-running-remote-and-hybrid-workshops.md
│   ├── 05-hands-on-labs-and-guided-exercises.md
│   ├── 06-capturing-outputs-and-turning-them-into-actions.md
│   ├── 07-enabling-customer-teams-to-self-serve.md
│   ├── 08-measuring-workshop-effectiveness.md
│   ├── 09-co-design-workshops-with-process-owners-and-domain-experts.md
│   ├── 10-train-the-trainer-adoption-readiness-and-knowledge-transfer.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 17-Technical-Writing-Proposals-and-Statements-of-Work/
│   ├── Projects/
│   │   ├── 01-solution-proposal-document.md
│   │   ├── 02-statement-of-work-with-assumptions-and-exclusions.md
│   │   ├── 03-architecture-decision-and-handover-documents.md
│   │   ├── 04-compare-commercial-delivery-models-and-draft-mock-sow-with-change-control.md
│   │   └── README.md
│   ├── 01-writing-for-customers-clarity-structure-and-tone.md
│   ├── 02-proposal-structure-and-executive-summaries.md
│   ├── 03-statements-of-work-scope-assumptions-and-acceptance-criteria.md
│   ├── 04-architecture-and-solution-design-documents.md
│   ├── 05-runbooks-onboarding-guides-and-handover-documentation.md
│   ├── 06-reviewing-and-editing-your-own-writing.md
│   ├── 07-templates-and-reuse-without-sounding-generic.md
│   ├── 08-fixed-price-time-and-materials-managed-services-and-outcome-based-models.md
│   ├── 09-change-control-payment-milestones-and-acceptance-dependencies.md
│   ├── 10-customer-data-model-artifact-code-and-ip-ownership-in-delivery-agreements.md
│   ├── 11-service-level-agreements-support-boundaries-and-exclusions.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 18-AI-Specific-Solutioning-Expectations-Risk-and-Responsible-Positioning/
│   ├── Projects/
│   │   ├── 01-ai-expectation-setting-brief-for-customers.md
│   │   ├── 02-ai-solution-risk-and-limitations-disclosure-pack.md
│   │   ├── 03-evaluation-plan-customers-can-trust.md
│   │   ├── 04-customer-ai-risk-register-with-human-approval-and-residual-risk-signoff.md
│   │   └── README.md
│   ├── 01-how-selling-ai-differs-from-selling-conventional-software.md
│   ├── 02-explaining-llm-capabilities-and-limits-to-non-technical-buyers.md
│   ├── 03-setting-realistic-accuracy-and-quality-expectations.md
│   ├── 04-hallucination-bias-and-safety-risks-in-customer-conversations.md
│   ├── 05-data-privacy-and-ip-concerns-around-ai-solutions.md
│   ├── 06-human-in-the-loop-and-governance-in-solution-proposals.md
│   ├── 07-proving-value-with-customer-owned-evaluation-sets.md
│   ├── 08-avoiding-ai-hype-and-overpromising.md
│   ├── 09-ai-adoption-and-change-management-with-customers.md
│   ├── 10-agent-autonomy-delegated-authority-and-human-approval-boundaries.md
│   ├── 11-risk-tiered-ai-acceptance-and-residual-risk-ownership.md
│   ├── 12-model-provider-change-disclosure-and-evaluation-regression.md
│   ├── 13-ai-incident-and-customer-notification-expectations.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 19-Industry-Solution-Playbooks/
│   ├── Projects/
│   │   ├── 01-industry-playbook-for-banking-and-financial-services.md
│   │   ├── 02-industry-playbook-for-healthcare-or-life-sciences.md
│   │   ├── 03-industry-playbook-for-retail-manufacturing-or-telecom.md
│   │   ├── 04-insurance-claims-ai-solution-playbook-with-risk-and-process-evidence.md
│   │   └── README.md
│   ├── 01-how-to-build-an-industry-playbook.md
│   ├── 02-banking-financial-services-and-insurance.md
│   ├── 03-healthcare-and-life-sciences.md
│   ├── 04-retail-and-e-commerce.md
│   ├── 05-manufacturing-and-supply-chain.md
│   ├── 06-telecom-and-media.md
│   ├── 07-public-sector-and-government-in-india.md
│   ├── 08-software-and-saas-companies.md
│   ├── 09-it-services-and-system-integrator-partners.md
│   ├── 10-sector-playbook-validation-with-primary-sources-and-domain-experts.md
│   ├── 11-regulated-workflow-human-review-and-decision-accountability.md
│   ├── 12-industry-process-baselines-and-measurable-outcome-selection.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 20-Delivery-Handoff-Customer-Success-and-Expansion/
│   ├── Projects/
│   │   ├── 01-handoff-package-for-delivery-and-support-teams.md
│   │   ├── 02-adoption-and-value-realization-plan.md
│   │   ├── 03-expansion-opportunity-brief-from-existing-customer.md
│   │   ├── 04-poc-to-pilot-to-production-handoff-with-rollback-and-hypercare.md
│   │   ├── 05-post-launch-value-realization-review-with-benefit-owner.md
│   │   └── README.md
│   ├── 01-handing-off-from-pre-sales-to-delivery.md
│   ├── 02-implementation-partners-and-professional-services-collaboration.md
│   ├── 03-customer-onboarding-and-time-to-first-value.md
│   ├── 04-measuring-adoption-and-realized-value.md
│   ├── 05-handling-escalations-and-unhappy-customers.md
│   ├── 06-renewals-expansion-and-cross-sell-technical-support.md
│   ├── 07-customer-references-case-studies-and-advocacy.md
│   ├── 08-feeding-customer-feedback-back-to-product.md
│   ├── 09-production-readiness-gate-and-operational-ownership-handoff.md
│   ├── 10-phased-rollout-canary-rollback-and-hypercare-coordination.md
│   ├── 11-post-deployment-kpi-baselines-benefit-attribution-and-adoption-cohorts.md
│   ├── 12-customer-success-value-review-and-remediation-planning.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 21-Collaboration-with-Sales-Product-Engineering-and-Partners/
│   ├── Projects/
│   │   ├── 01-field-feedback-report-to-product-and-engineering.md
│   │   ├── 02-partner-enablement-kit.md
│   │   ├── 03-cross-team-deal-support-playbook.md
│   │   ├── 04-customer-escalation-to-product-engineering-with-decision-and-ownership-log.md
│   │   └── README.md
│   ├── 01-working-with-account-teams-and-sales-leadership.md
│   ├── 02-escalating-to-product-and-engineering-effectively.md
│   ├── 03-writing-good-feature-requests-and-field-feedback.md
│   ├── 04-working-with-partners-resellers-and-system-integrators.md
│   ├── 05-internal-communication-and-deal-handover-notes.md
│   ├── 06-managing-your-pipeline-of-support-requests.md
│   ├── 07-mentoring-and-onboarding-new-solution-engineers.md
│   ├── 08-cross-team-dependency-contracts-and-escalation-paths.md
│   ├── 09-customer-specific-customization-vs-reusable-product-capability.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 22-Solution-Engineering-Operations-Tools-and-Metrics/
│   ├── Projects/
│   │   ├── 01-reusable-asset-library-demos-decks-and-answers.md
│   │   ├── 02-crm-hygiene-and-opportunity-notes-practice.md
│   │   ├── 03-solution-engineering-metrics-dashboard.md
│   │   ├── 04-solution-engineering-metrics-dashboard-with-definition-and-quality-audit.md
│   │   └── README.md
│   ├── 01-tools-of-the-trade-crm-demo-platforms-and-collaboration.md
│   ├── 02-keeping-opportunity-notes-and-technical-records.md
│   ├── 03-building-and-maintaining-reusable-assets.md
│   ├── 04-metrics-win-rate-poc-conversion-and-technical-win.md
│   ├── 05-forecast-input-and-technical-risk-reporting.md
│   ├── 06-enablement-training-and-knowledge-sharing.md
│   ├── 07-scaling-solution-engineering-with-templates-and-automation.md
│   ├── 08-metric-definitions-denominators-and-cohort-based-conversion-analysis.md
│   ├── 09-customer-engagement-data-minimization-and-access-controls.md
│   ├── 10-separating-sales-pipeline-metrics-from-production-value-metrics.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 23-Career-Growth-from-Solution-Engineer-to-Architect-and-Leader/
│   ├── Projects/
│   │   ├── 01-career-ladder-and-skills-gap-plan.md
│   │   ├── 02-public-technical-content-and-portfolio.md
│   │   ├── 03-role-specific-competency-map-and-evidence-based-career-plan.md
│   │   └── README.md
│   ├── 01-career-paths-solution-architect-consultant-and-product-roles.md
│   ├── 02-levels-and-expectations-from-associate-to-principal.md
│   ├── 03-building-technical-credibility-and-a-personal-brand.md
│   ├── 04-leading-pre-sales-teams-and-practices.md
│   ├── 05-working-with-global-customers-and-cross-cultural-communication.md
│   ├── 06-staying-technically-current-while-customer-facing.md
│   ├── 07-avoiding-burnout-in-high-travel-high-interrupt-roles.md
│   ├── 08-forward-deployed-engineer-and-deployment-lead-career-paths.md
│   ├── 09-portfolio-evidence-vs-certification-and-seniority-claims.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 24-Practice-Labs-Mock-Engagements-and-Interview-Preparation/
│   ├── Projects/
│   │   ├── 01-end-to-end-mock-engagement-with-role-play-partners.md
│   │   ├── 02-solution-engineer-interview-preparation-portfolio.md
│   │   ├── 03-peer-review-of-demos-proposals-and-presentations.md
│   │   ├── 04-mock-fde-engagement-with-code-review-debugging-and-customer-handoff.md
│   │   └── README.md
│   ├── 01-how-solution-engineer-interviews-are-structured.md
│   ├── 02-technical-presentation-and-customer-scenario-rounds.md
│   ├── 03-live-demo-and-system-design-rounds.md
│   ├── 04-behavioural-and-stakeholder-management-questions.md
│   ├── 05-business-case-and-estimation-exercises.md
│   ├── 06-practising-with-peers-and-feedback-loops.md
│   ├── 07-forward-deployed-engineering-live-debugging-and-integration-rounds.md
│   ├── 08-production-readiness-and-architecture-review-roleplay.md
│   ├── 09-ethical-customer-communication-and-negative-poc-readout-practice.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 25-Solution-Engineering-Capstones/
│   ├── 01-full-pre-sales-engagement-discovery-to-proposal.md
│   ├── 02-poc-delivery-and-readout-for-a-realistic-use-case.md
│   ├── 03-roi-and-cost-model-with-executive-business-case.md
│   ├── 04-customer-facing-demo-environment-and-recorded-walkthrough.md
│   ├── 05-security-questionnaire-and-rfp-response-pack.md
│   ├── 06-solution-engineering-readiness-assessment.md
│   ├── 07-forward-deployed-ai-integration-from-discovery-to-controlled-production.md
│   ├── 08-enterprise-ai-delivery-cutover-hypercare-and-value-realization.md
│   ├── 09-design-partner-paid-pilot-and-repeatable-ai-service-validation.md
│   ├── 10-regulated-ai-solution-architecture-and-customer-acceptance-review.md
│   ├── capstone-assessment-rubric.md
│   ├── completion-gate.md
│   └── README.md
├── 26-Forward-Deployed-AI-Engineering-and-Customer-Embedded-Implementation/
│   ├── Projects/
│   │   ├── 01-customer-embedded-ai-workflow-build-with-integration-tests.md
│   │   ├── 02-debug-and-recover-a-failing-customer-agent-integration.md
│   │   ├── 03-ship-a-controlled-pilot-with-runbook-rollback-and-handoff.md
│   │   └── README.md
│   ├── 01-forward-deployed-engineering-mandate-and-engagement-boundaries.md
│   ├── 02-embedded-workflow-observation-and-co-design-with-domain-experts.md
│   ├── 03-customer-environment-onboarding-access-and-security-preflight.md
│   ├── 04-integration-spikes-api-contracts-and-legacy-system-adapters.md
│   ├── 05-building-maintainable-customer-specific-ai-workflows.md
│   ├── 06-customer-owned-evaluation-datasets-and-regression-harnesses.md
│   ├── 07-debugging-live-integrations-with-customer-engineers.md
│   ├── 08-deployment-under-customer-change-control-and-release-approval.md
│   ├── 09-production-incident-triage-and-shared-operational-ownership.md
│   ├── 10-reusable-platform-components-vs-customer-specific-code.md
│   ├── 11-documentation-knowledge-transfer-and-exit-strategy.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 27-Enterprise-AI-Delivery-Management-Production-Transition-and-Value-Realization/
│   ├── Projects/
│   │   ├── 01-enterprise-ai-delivery-plan-with-raid-raci-and-change-control.md
│   │   ├── 02-production-readiness-review-and-cutover-tabletop-exercise.md
│   │   ├── 03-post-deployment-benefits-review-with-remediation-and-ownership.md
│   │   └── README.md
│   ├── 01-delivery-charter-work-breakdown-and-dependency-map.md
│   ├── 02-milestone-planning-critical-path-and-capacity-estimation.md
│   ├── 03-raci-and-customer-vendor-partner-governance.md
│   ├── 04-raid-register-risks-assumptions-issues-and-dependencies.md
│   ├── 05-scope-baseline-change-requests-and-commercial-impact.md
│   ├── 06-quality-gates-and-requirements-to-test-traceability.md
│   ├── 07-production-readiness-review-and-security-approval.md
│   ├── 08-migration-cutover-phased-rollout-and-rollback-decision.md
│   ├── 09-support-slos-incident-escalation-and-hypercare-exit.md
│   ├── 10-benefits-realization-plan-kpi-owners-and-baseline.md
│   ├── 11-post-launch-adoption-cohorts-and-causal-attribution-limitations.md
│   ├── 12-delivery-retrospective-and-reusable-lessons.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 28-Startup-Solution-Engineering-Design-Partners-and-Commercial-Validation/
│   ├── Projects/
│   │   ├── 01-customer-discovery-and-design-partner-validation-pack.md
│   │   ├── 02-paid-pilot-proposal-with-unit-economics-and-exit-criteria.md
│   │   ├── 03-ai-infrastructure-optimization-service-from-discovery-to-repeatable-offering.md
│   │   └── README.md
│   ├── 01-ideal-customer-profile-and-problem-hypothesis.md
│   ├── 02-customer-interviews-without-leading-questions.md
│   ├── 03-problem-validation-evidence-willingness-to-pay-and-alternatives.md
│   ├── 04-design-partner-selection-and-mutual-success-criteria.md
│   ├── 05-paid-pilot-vs-free-poc-and-exit-conditions.md
│   ├── 06-product-vs-consulting-vs-managed-service-delivery-models.md
│   ├── 07-repeatable-offering-scope-pricing-and-unit-economics.md
│   ├── 08-customer-specific-work-vs-product-roadmap-and-technical-debt.md
│   ├── 09-ip-data-rights-confidentiality-and-contract-review-with-counsel.md
│   ├── 10-product-market-fit-signals-retention-and-falsifiable-experiments.md
│   ├── 11-reference-customers-case-studies-and-permission-to-publish.md
│   ├── 12-go-no-go-pivot-and-scale-decisions-based-on-evidence.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── curriculum-map.md
├── engagement-quality-and-ethics-standard.md
├── portfolio-evidence-index.md
├── prerequisite-and-dependency-map.md
├── progress-tracker.md
└── README.md
```

## 8. Preservation and validation

| Check | Result |
|---|---:|
| Original Markdown entries | 328 |
| Original relative Markdown paths preserved | 328 |
| Original relative folder paths preserved | 51 |
| Original entries omitted | 0 |
| New Markdown entries | 245 |
| Updated Markdown entries | 573 |
| Updated folders (excluding root) | 58 |
| Numbered sections | 29 |
| Numbered integrated capstones | 10 |

The root prefix changes from `05-` to `06-`; no original child folder or lesson/project filename is renamed, removed or renumbered. New sections 26–28 extend the original numbering. Section 25 remains the capstone directory and is studied after the relevant advanced sections. The shared standards directory and root support files are new. Counts and preservation were checked by parsing the original tree and the generated tree, comparing all relative paths and checking for duplicates. This is an additive curriculum blueprint; the referenced lesson bodies, code, templates and projects are not generated by this index.
