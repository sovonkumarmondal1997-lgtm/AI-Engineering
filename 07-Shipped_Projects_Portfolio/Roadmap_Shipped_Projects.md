# Roadmap Shipped Projects

**Revised curriculum and implementation blueprint — 25 November 2026**

Root: `08-Shipped_Projects_Portfolio/` (formerly `07-Shipped_Projects_Portfolio/`). Index filename remains `Roadmap_Shipped_Projects.md`.

This is a proposed repository and curriculum specification, not an inventory of implemented code or completed projects. All original relative paths are retained. New source, infrastructure, test, configuration and evidence paths are planned deliverables; no placeholder may be presented as working software. The root migration resolves the collision with the updated AI Product and Business Strategy roadmap. Original section numbers are unchanged; sections 31–38 are additive. Section 30 remains numbered as originally, but the final portfolio review takes place after the selected advanced projects.

## 1. Overview

| Section | Subfolder | Nested folders | Markdown files | Other files | Total files |
|---|---|---:|---:|---:|---:|
| 00 | `00-Shared_Standards_and_Templates` | 0 | 20 | 0 | 20 |
| 00 | `00-Shipped_Projects_Portfolio-Overview` | 1 | 14 | 0 | 14 |
| 01 | `01-Portfolio-Strategy-and-Project-Selection` | 1 | 17 | 0 | 17 |
| 02 | `02-Project-Template-and-Repository-Engineering` | 1 | 18 | 0 | 18 |
| 03 | `03-Shipping-Pipeline-Testing-CI-CD-and-Deployment-Playbook` | 1 | 18 | 0 | 18 |
| 04 | `04-Documentation-Demos-and-Case-Study-Writing` | 1 | 15 | 0 | 15 |
| 05 | `05-Project-Production-REST-API-Service` | 15 | 31 | 43 | 74 |
| 06 | `06-Project-Event-Driven-Order-Processing-System` | 15 | 31 | 45 | 76 |
| 07 | `07-Project-Batch-and-Streaming-Data-Platform-with-Quality-Checks` | 15 | 31 | 45 | 76 |
| 08 | `08-Project-Tabular-ML-System-with-Calibration-Explainability-and-Monitoring` | 15 | 31 | 47 | 78 |
| 09 | `09-Project-Time-Series-Forecasting-Service-with-Backtesting` | 15 | 31 | 47 | 78 |
| 10 | `10-Project-Search-and-Ranking-System-Lexical-Dense-and-Reranker` | 15 | 31 | 45 | 76 |
| 11 | `11-Project-Recommender-System-with-Offline-and-Online-Evaluation` | 15 | 31 | 45 | 76 |
| 12 | `12-Project-Anomaly-Detection-and-Alerting-Platform` | 15 | 31 | 45 | 76 |
| 13 | `13-Project-Document-AI-and-OCR-Extraction-Pipeline` | 15 | 31 | 45 | 76 |
| 14 | `14-Project-Speech-and-Voice-Pipeline-with-Indic-Language-Support` | 15 | 31 | 45 | 76 |
| 15 | `15-Project-Experimentation-and-Causal-Analytics-Platform` | 15 | 31 | 45 | 76 |
| 16 | `16-Project-Enterprise-RAG-Assistant-with-Permissions-and-Evaluation` | 15 | 31 | 48 | 79 |
| 17 | `17-Project-LLM-Fine-Tuning-and-Evaluation-Pipeline` | 16 | 31 | 49 | 80 |
| 18 | `18-Project-LLM-Serving-and-Inference-Optimization-Benchmark` | 15 | 31 | 47 | 78 |
| 19 | `19-Project-Agentic-Workflow-System-with-Durable-Execution-and-Human-Approval` | 16 | 32 | 48 | 80 |
| 20 | `20-Project-LLM-Gateway-with-Routing-Caching-and-Cost-Metering` | 15 | 31 | 47 | 78 |
| 21 | `21-Project-Evaluation-Harness-and-Production-Quality-Monitor` | 15 | 31 | 45 | 76 |
| 22 | `22-Project-GraphRAG-and-Knowledge-Graph-Application` | 15 | 31 | 47 | 78 |
| 23 | `23-Project-ML-Platform-Feature-Store-Registry-and-Model-CI-CD` | 15 | 31 | 47 | 78 |
| 24 | `24-Project-Kubernetes-GitOps-AI-Stack-with-Observability-and-SLOs` | 16 | 32 | 45 | 77 |
| 25 | `25-Project-Multi-Cloud-AI-Application-with-IaC-and-Cost-Dashboard` | 17 | 33 | 48 | 81 |
| 26 | `26-Project-AI-Security-and-Red-Team-Lab-for-an-LLM-Application` | 16 | 32 | 47 | 79 |
| 27 | `27-Project-Customer-Solution-Package-POC-ROI-Model-and-Demo` | 18 | 32 | 53 | 85 |
| 28 | `28-Project-Integrated-Flagship-AI-Product-End-to-End` | 18 | 32 | 53 | 85 |
| 29 | `29-Portfolio-Publishing-Storytelling-and-Interview-Use` | 1 | 17 | 0 | 17 |
| 30 | `30-Shipped-Projects-Portfolio-Capstones` | 0 | 11 | 0 | 11 |
| 31 | `31-Project-Multi-Tenant-Full-Stack-AI-SaaS` | 18 | 32 | 56 | 88 |
| 32 | `32-Project-Small-Language-Model-from-Scratch-Pretraining-and-Serving` | 16 | 31 | 53 | 84 |
| 33 | `33-Project-Specialized-Model-Training-and-Lifecycle-Platform` | 17 | 32 | 53 | 85 |
| 34 | `34-Project-Enterprise-Knowledge-Engine-with-Hybrid-and-Graph-Retrieval` | 15 | 31 | 50 | 81 |
| 35 | `35-Project-Governed-Autonomous-Data-Platform-Operations` | 16 | 32 | 51 | 83 |
| 36 | `36-Project-Advanced-GPU-Inference-Engineering-and-Benchmarking` | 16 | 31 | 51 | 82 |
| 37 | `37-Project-Enterprise-Agent-Platform-Control-Plane-and-Fleet-Operations` | 17 | 33 | 54 | 87 |
| 38 | `38-Project-AI-FinOps-Platform-and-Quality-Adjusted-Cost-Optimization` | 18 | 32 | 60 | 92 |
| — | Root files | 0 | 7 | 0 | 7 |
| | **Total** | **551 folders including top-level sections** | **1142** | **1549** | **2691** |

Counts exclude the root directory and this index. The nested-folder column excludes the top-level folder on each row; the total includes all top-level folders. Original: 133 folders and 387 Markdown files. Revised: 551 folders, 1142 Markdown files and 1549 planned non-Markdown implementation/evidence files. Dedicated projects: 32 (24 original + 8 new); portfolio capstones: 10 (5 original + 5 new).

## 2. Boundaries and prerequisite map

R1–R8 denote the eight preceding curriculum documents, not filesystem root prefixes. The gap-closure document extends R1–R3 rather than constituting a separate repository. P05–P38 refer to project sections in this roadmap. References are stage/group/section-level guidance, not a verified exhaustive lesson-by-lesson crosswalk. Resolve exact lesson paths against the current index versions before starting each project.

- R1 — Data Engineering, DevOps and ML (Stages 0–5D)
- R2 — ML Specialization (Groups 1–14; extensions G15–17 in R4)
- R3 — Backend and Distributed Systems (Sections 00–34; extensions 35–41 in R4)
- R4 — AI Engineering Gap Closure (Stage 6, G15–17, §§35–41, shared production acceptance)
- R5 — Full-Stack AI Engineering (phases 0–16)
- R6 — Enterprise Cloud AI Services (updated sections 00–28)
- R7 — Solution Engineering and Customer Delivery (updated sections 00–28)
- R8 — AI Product and Business Strategy (updated sections 00–33)

## 3. Project execution sequence

Start with 00–04 and a small P05 vertical slice after Python foundations. Build P06–P07 as distributed/data prerequisites are acquired. Select P08–P15 according to applied ML and domain interests. Then implement P16–P26 based on prerequisites; P27 and P28 apply customer and product skills. Advanced P31–P38 deepen reusable components; they are not required before publishing an initial portfolio. Complete 29–30 after each relevant release and revisit at the end. For an AI infrastructure specialization, a suggested path is P05 → P07 → P16/P17 → P18/P19 → P20/P21 → P23/P24/P26 → P36/P38 → P28. For specialized models, P17 → P32 → P33. For knowledge and agents, P16/P22 → P34 and P19/P26 → P37; P35 reuses P07/P12/P19. Build only what is required by a chosen project, not all infrastructure at once.

## 4. Project-specific implementation and acceptance matrix

These are minimum proposed acceptance requirements, not observed results. For each project, freeze the test dataset, baseline, workload, hardware, target quality/latency/cost, measurement window, sample size and budget in the charter before implementation. Numeric gates below are training targets; adjust with a documented rationale before testing, never retroactively to hide failure. All applicable common gates in section 5 are mandatory in addition to the project-specific gate.

| Project | Prerequisites | Reference implementation / resource scope | Project-specific completion gate |
|---|---|---|---|
| 05 — Production REST API Service | R1 Stage 1/3; R3 §§01–06 | FastAPI, PostgreSQL, Redis optional; local containers. | OpenAPI contract tests; invalid credentials rejected; cross-user access denied; rate-limit returns 429; load test reports p95 and error rate against predeclared SLO. |
| 06 — Event Driven Order Processing System | R1 Stage 2C/2E; R3 §§12–20 | FastAPI, PostgreSQL, Kafka or RabbitMQ; local containers. | Replay 100 duplicate events with no duplicate business effects; inject consumer crash and demonstrate recovery; verify compensating action and dead-letter replay. |
| 07 — Batch and Streaming Data Platform with Quality Checks | R1 Stages 2–2D; R3 §§12–14 | DuckDB/PostgreSQL, Spark or Flink optional, Kafka; bounded sample data. | Batch and stream results reconcile on fixed fixture; late/duplicate records handled; invalid schema quarantined; checkpoint restart does not lose accepted records. |
| 08 — Tabular ML System with Calibration Explainability and Monitoring | R1 Stages 4A–5D; R2 G1/G12/G13 | scikit-learn, optional boosting, FastAPI; CPU. | Leakage-safe split; compare with simple baseline; report discrimination, Brier score/calibration and subgroup error; alert on injected drift; publish model card. |
| 09 — Time Series Forecasting Service with Backtesting | R1 Stages 4–5D; R2 G5/G13 | statsmodels or scikit-learn; CPU. | Rolling-origin evaluation with naive/seasonal baseline; publish MAE and interval coverage by horizon; no future leakage; alert on injected distribution shift. |
| 10 — Search and Ranking System Lexical Dense and Reranker | R2 G6/G13; R3 §09 | OpenSearch or local BM25, FAISS, small encoder; CPU or optional GPU. | Fixed relevance judgments; compare BM25, dense and hybrid/reranker using nDCG@10 and recall@k; report p95 query latency and index footprint. |
| 11 — Recommender System with Offline and Online Evaluation | R2 G6/G7/G13; R3 §§06/09 | Implicit or scikit-learn, local datastore; CPU. | Temporal holdout and popularity baseline; report recall@k/nDCG and exposure; replay online event simulation or approved A/B design without claiming real online lift. |
| 12 — Anomaly Detection and Alerting Platform | R2 G5/G13; R3 §§12/22 | scikit-learn, Prometheus optional; CPU. | Inject labeled anomalies; measure precision, recall, detection delay and alerts per hour; show deduplication and escalation; compare static threshold baseline. |
| 13 — Document AI and OCR Extraction Pipeline | R2 G2/G13; R6 §15 | Tesseract or managed OCR, Pydantic; public/synthetic documents. | Held-out document set with field annotations; report field-level exact match/F1, review rate and cost/document; reject malformed input; verify redaction and deletion. |
| 14 — Speech and Voice Pipeline with Indic Language Support | R2 G2/G17; R4 multimodal; R6 §§15/16 | Whisper-family model or managed ASR, browser/WebRTC optional; CPU or bounded GPU. | Test at least two consented or licensed language/accent subsets; report WER/CER and streaming latency; verify cancellation and safe audio retention. |
| 15 — Experimentation and Causal Analytics Platform | R1 Stage 4B; R2 G7/G13 | Python, scipy/statsmodels, DuckDB; CPU. | Synthetic ground truth checks estimator bias and intervals; detect sample-ratio mismatch; report randomization assumptions and sensitivity; avoid causal claims from unvalidated observations. |
| 16 — Enterprise RAG Assistant with Permissions and Evaluation | R2 G3/G6/G16; R3 §25; R4 enterprise RAG | FastAPI, pgvector or equivalent, local/managed LLM; synthetic tenants. | Fixed golden questions; compare retrieval recall and groundedness; zero unauthorized retrieval in permission test matrix; verify ACL update, deletion and citation provenance. |
| 17 — LLM Fine Tuning and Evaluation Pipeline | R1 Stage 5C/5D; R2 G3/G10/G13 | PyTorch, Transformers, PEFT; small model, bounded GPU or CPU demo. | Document licensed training set and held-out split; compare base/prompt/RAG/fine-tune on same tasks; report regressions and GPU hours; checkpoint resumes and exported adapter reloads. |
| 18 — LLM Serving and Inference Optimization Benchmark | R2 G10; R3 §26; R6 §§16/28 | vLLM or llama.cpp as compatible; local CPU or rented GPU with cap. | Compare serving configurations at fixed model, hardware and workload; publish TTFT, TPOT, p95, throughput, peak memory and quality deltas; account for warmup and cost. |
| 19 — Agentic Workflow System with Durable Execution and Human Approval | R2 G4/G15; R3 §§27/35–37; R4 agent security | Temporal or equivalent durable workflow, FastAPI, mock tools; local. | Crash/restart resumes durable state; rejected/expired approval prevents side effect; duplicate invocation produces one effect; trace task success and failure modes. |
| 20 — LLM Gateway with Routing Caching and Cost Metering | R3 §§25/26; R6 §§16/17/21; R2 G10 | FastAPI, Redis, PostgreSQL, mock providers first; capped API usage. | Replay identical workload; reconcile metered usage with fixtures; enforce tenant budgets; failover only to permitted providers; report savings at matched quality and latency. |
| 21 — Evaluation Harness and Production Quality Monitor | R2 G13/G12; R3 §29; R6 §23 | pytest, Python evaluation harness, local or capped judge model. | Version dataset and model/prompt configs; calibrate judge against human labels; detect injected regression; report agreement, uncertainty and false alert rate. |
| 22 — GraphRAG and Knowledge Graph Application | R2 G8/G3/G16; R3 §§09/25 | Neo4j or NetworkX, vector store optional; small licensed corpus. | Compare GraphRAG against plain RAG on fixed queries; report graph extraction errors, multi-hop retrieval quality and cost; enforce permissions and source links. |
| 23 — ML Platform Feature Store Registry and Model CI CD | R1 Stage 5D/2E; R2 G11; R3 §28 | MLflow, Feast or equivalent, local orchestrator; CPU. | Version data/model artifacts; verify point-in-time feature joins and training-serving consistency; reject failed evaluation release; demonstrate canary rollback. |
| 24 — Kubernetes GitOps AI Stack with Observability and SLOs | R1 Stage 2E; R3 §§21–23; R6 §§22/23 | kind/k3d, Argo CD or Flux, Prometheus; local cluster. | Git commit deploys to local cluster; drift reconciled; injected pod failure recovers; alert fires on SLO breach; rollback restores known-good release. |
| 25 — Multi Cloud AI Application with IaC and Cost Dashboard | R6 §§05–13/17/21/22; R3 §25 | Terraform, provider SDKs, mock adapters; optional capped real cloud tests. | Same permitted fixture on each configured provider; compare quality, latency and cost; test provider outage with mock; verify IaC cleanup and data-boundary rules. |
| 26 — AI Security and Red Team Lab for an LLM Application | R2 G12/G15; R3 §§29/35–37; R4 security | Local sandbox and synthetic secrets; no external targets. | Authorized isolated lab only; fixed attack cases for injection, data leakage and tool misuse; report attack success before/after mitigation and benign false positives. |
| 27 — Customer Solution Package POC ROI Model and Demo | R7 §§03–14/17/26–28; R8 §§05/12 | Streamlit/React, Python model; synthetic scenario unless permission. | Signed-off simulated or real discovery and acceptance criteria; reproducible demo; baseline and ROI sensitivities; explicit assumptions, scope exclusions and handoff. |
| 28 — Integrated Flagship AI Product End to End | R5 full-stack; R6 deployment; R7 delivery; R8 product strategy | React/TypeScript, FastAPI, PostgreSQL; local-first. | End-to-end core workflow; tenant authorization; quality/cost targets and rollback; record user feedback; distinguish simulated validation from real customer outcomes. |
| 31 — Multi Tenant Full Stack AI SaaS | R5 phases 1–16; R3 §§05/25; R4 Stage 6; R8 §§06/13 | React/TypeScript, FastAPI, PostgreSQL, Redis optional; local-first. | Two synthetic tenants cannot access each other; role and session tests; streamed response cancellation; metering reconciliation; browser end-to-end flow and rollback. |
| 32 — Small Language Model from Scratch Pretraining and Serving | R1 Stages 4A–5C; R2 G3/G10/G14; R6 §28 | PyTorch; toy-scale CPU or capped GPU; no claim of foundation-model scale. | Train an original tiny decoder model from random weights on licensed corpus; verify tokenizer round-trip, causal mask and loss decrease vs initial baseline; deterministic checkpoint recovery; publish held-out perplexity and limits. |
| 33 — Specialized Model Training and Lifecycle Platform | R1 Stage 5D; R2 G3/G11/G13; R3 §28; P17/P23/P32 | PyTorch/PEFT, MLflow, local queue; small models and capped GPU. | Run two versioned training/adaptation jobs; enforce dataset rights and approval gates; reject regressed candidate; promote and roll back endpoint; audit feedback ingestion and retraining triggers. |
| 34 — Enterprise Knowledge Engine with Hybrid and Graph Retrieval | R2 G6/G8/G16; R4 enterprise RAG; P16/P22 | PostgreSQL/pgvector, graph store optional, local/mock connectors. | Two source types with incremental updates; revoke ACL and delete document within declared freshness SLO; no stale unauthorized results in test matrix; compare hybrid and graph retrieval. |
| 35 — Governed Autonomous Data Platform Operations | R1 Stages 2C–2E; R3 §§14/22/27; R4 agent security; P07/P12/P19 | Local data stack, OpenTelemetry, mock tools; no real production credentials. | Inject three sandbox incidents; demonstrate deterministic diagnosis baseline, cost-bounded triage and approved reversible remediation; denied action has no side effect; audit and rollback. |
| 36 — Advanced GPU Inference Engineering and Benchmarking | R2 G10; R3 §26; R6 §28; P18 | PyTorch/vLLM, compatible NVIDIA GPU; CPU fallback is separate and cannot satisfy GPU gate. | On identical GPU/model compare at least two batching/quantization settings; report GPU utilization, VRAM, TTFT/TPOT, tail latency and throughput with quality guardrails; record energy if measurable and cost assumptions. |
| 37 — Enterprise Agent Platform Control Plane and Fleet Operations | R4 G15 and §§35–39; R3 §27; P19/P26 | FastAPI, durable workflow runtime, PostgreSQL; simulated identity provider acceptable. | Register/version two agents; enforce delegated scopes and tenant isolation; revoke identity, cancel run and recover durable state; test fleet quota and policy rollout/rollback. |
| 38 — AI FinOps Platform and Quality Adjusted Cost Optimization | R6 §§16/17/21/23; R8 §§12/13/31; P20/P21/P36 | FastAPI, PostgreSQL, dashboard, mock billing; optional capped real API. | Reconcile fixture invoices including cache/retry costs; allocate shared costs transparently; prevent over-budget requests; compare cost per successful task against baseline at same quality/SLO; show uncertainty. |

## 5. Common implementation contract and shipping gates

The tree uses a Python-first reference layout (React/TypeScript where a UI is required). Equivalent stacks are permitted with an ADR and equivalent tests. `main.py` is an executable entry point or CLI, not necessarily an HTTP server. Use actual framework conventions for package/build files. `uv.lock` and `package-lock.json` are generated, not handwritten. `sbom.json` and provenance are generated release evidence; never fabricate them. Tests and artifacts must contain actual implementation/results, not empty placeholders. For non-ML systems, `evals/` holds system/workload benchmarks instead of model evaluations. For infrastructure-only projects, application code may be a minimal representative workload.

| Gate | Required evidence and pass condition |
|---|---|
| G0 — Problem and scope | Charter, users, alternatives including non-AI, baseline, measurable acceptance criteria and dependencies documented before coding. |
| G1 — Reproducible repository | Clean checkout installs locked dependencies; `make setup`, `make test`, `make eval`, `make run` and `make teardown` (or documented equivalents) work. Independent reproduction for final review. |
| G2 — Correctness | All required unit, integration, contract and acceptance tests pass; test realistic failures and boundaries; coverage target chosen for critical paths, not arbitrary coverage alone. |
| G3 — Quality and performance | Versioned datasets and workloads, fixed baseline, repeat runs, error analysis, latency/throughput and quality results; meet preregistered thresholds or mark gate failed. |
| G4 — Security and privacy | Threat model; least privilege; secret scanning; dependency and container scanning; SBOM and signed release/provenance where supported; no unresolved critical risks; documented approvals for exceptions; synthetic secrets and authorized environments only. |
| G5 — Reliability | Declare SLI/SLO and measurement window; load and fault tests; recovery/rollback drill; measure recovery time and data loss against agreed targets. Do not claim production uptime from a short lab. |
| G6 — Cost and compute | Record budget ceiling, hardware, usage, price date, currency, direct and shared cost assumptions; enforce caps where possible; alert and stop workloads on budget risk; verify cleanup of billable resources. |
| G7 — Release | CI pipeline passes; versioned artifact; release manifest with hashes and links; reproducible deployment and smoke test; rollback guide. Local/offline shipped demo is labeled as such. |
| G8 — Customer and outcome evidence | Record consent, feedback, adoption and measured outcome where available; compare with baseline; distinguish synthetic demo, simulated pilot and genuine user trial. No invented customers, revenue or savings. |
| G9 — Portfolio review | Publish a redacted README, architecture diagram, evidence links, limitations, attribution, postmortem and maturity classification; independent reviewer reproduces or reviews evidence. |

### Cost and resource policy

Prefer local containers, small public/synthetic datasets, mock providers and CPU-friendly models. Before any paid API, GPU or cloud lab, set a personal hard spending limit, estimate storage/egress/compute, configure quotas and alerts, use bounded workloads, and run teardown plus billable-resource verification. Budget alerts alone may not stop charges. If resources are unavailable, complete a labeled simulation or CPU baseline and explicitly leave GPU/cloud-specific acceptance gates pending. Never claim multi-cloud, GPU or real-user results without evidence.

### Portfolio maturity classification

| Level | Minimum evidence |
|---|---|
| M0 — Planned | Charter/tree only; no implementation. |
| M1 — Prototype | Core workflow runs locally with documented limitations. |
| M2 — Reproducible shipped demo | Independent clean build, passing tests, recorded release and demo in intended sandbox. |
| M3 — Production-like system | M2 plus security, SLO, fault/recovery, evaluation, budget and deployment evidence under representative test load. Not equivalent to real enterprise production. |
| M4 — Validated pilot/product | M3 plus authorized real users, agreed acceptance, measured outcomes and operational ownership; disclose scope and duration. |

Do not assign maturity solely from file existence. Record failed/not-applicable gates and evidence links. Commercial viability and senior professional experience require evidence beyond a personal portfolio.

## 6. Gap-closure traceability

| Gap from prior review | Implementation location |
|---|---|
| Concrete implementation structure | All 32 project trees; src/tests/evals/infra and CI files |
| Project prerequisite mapping | Section 4; per-project 09; root dependency map |
| Project completion gates | Sections 4–5; per-project 11 |
| Full-stack AI application | P31 and P28 |
| SLM development from scratch | P32; original P17 preserved |
| Specialized model training platform | P33 and P23 |
| Enterprise knowledge engine | P34; P16/P22 |
| Autonomous data platform operations | P35 |
| Advanced GPU inference engineering | P36; P18 |
| Enterprise agent platform | P37; P19/P26 |
| AI FinOps platform | P38; P20/P21 |
| Production reliability validation | G5; per-project 16; tests and scripts |
| Software supply-chain security | G4; CI/release; shared SBOM/provenance template |
| AI evaluation reproducibility | G3; eval manifests and baseline configs |
| Customer validation | G8; per-project 15; capstone 10 |
| Intellectual property and licensing | G4; rights registers and per-project 12 |
| Project cost and resource planning | G6; per-project 13; teardown |
| Portfolio maturity classification | M0–M4; per-project 14 and section 29 |

## 7. Full project tree (all original and added paths)

```text
08-Shipped_Projects_Portfolio/
├── 00-Shared_Standards_and_Templates/
│   ├── acceptance-criteria-and-traceability-template.md
│   ├── api-and-event-contract-template.md
│   ├── architecture-decision-record-template.md
│   ├── business-outcome-and-roi-template.md
│   ├── cost-budget-and-resource-teardown-template.md
│   ├── customer-pilot-and-consent-template.md
│   ├── data-rights-and-license-register-template.md
│   ├── evaluation-dataset-and-benchmark-manifest-template.md
│   ├── incident-and-rollback-runbook-template.md
│   ├── portfolio-maturity-and-claims-rubric.md
│   ├── prerequisite-map-template.md
│   ├── production-readiness-review-template.md
│   ├── project-charter-template.md
│   ├── project-review-scorecard.md
│   ├── README.md
│   ├── release-evidence-manifest-template.md
│   ├── sbom-signing-and-provenance-evidence-template.md
│   ├── slo-and-error-budget-template.md
│   ├── test-plan-template.md
│   └── threat-model-template.md
├── 00-Shipped_Projects_Portfolio-Overview/
│   ├── Projects/
│   │   ├── 01-portfolio-monorepo-and-tracking-board-bootstrap.md
│   │   └── README.md
│   ├── 01-scope-and-relationship-to-the-curriculum-trees.md
│   ├── 02-definition-of-shipped-and-quality-bar.md
│   ├── 03-tooling-hosting-and-free-tier-budget-register.md
│   ├── 04-honesty-ownership-and-attribution-standards.md
│   ├── 05-completion-gate.md
│   ├── 06-definition-of-done-and-evidence-maturity-levels.md
│   ├── 07-prerequisite-and-project-dependency-map.md
│   ├── 08-compute-budget-and-sandbox-safety-standard.md
│   ├── completion-gate.md
│   ├── learning-plan.md
│   ├── practice-questions.md
│   └── README.md
├── 01-Portfolio-Strategy-and-Project-Selection/
│   ├── Projects/
│   │   ├── 01-skills-to-projects-coverage-matrix.md
│   │   ├── 02-project-backlog-with-scope-and-risk-ratings.md
│   │   └── README.md
│   ├── 01-what-hiring-managers-and-customers-actually-look-for.md
│   ├── 02-depth-vs-breadth-in-a-project-portfolio.md
│   ├── 03-choosing-projects-that-prove-senior-level-skills.md
│   ├── 04-sizing-and-time-boxing-projects.md
│   ├── 05-using-real-data-and-real-users-where-possible.md
│   ├── 06-avoiding-tutorial-clones-and-toy-demos.md
│   ├── 07-sequencing-projects-for-compounding-reuse.md
│   ├── 08-portfolio-review-cadence-and-pruning.md
│   ├── 09-role-specific-minimum-portfolio-and-prioritization.md
│   ├── 10-reusing-components-without-double-counting-evidence.md
│   ├── 11-design-partner-feedback-and-real-user-validation.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 02-Project-Template-and-Repository-Engineering/
│   ├── Projects/
│   │   ├── 01-project-template-repository-with-ci-skeleton.md
│   │   ├── 02-reproducible-environment-and-makefile-kit.md
│   │   └── README.md
│   ├── 01-standard-project-structure-and-naming.md
│   ├── 02-dependency-and-environment-management.md
│   ├── 03-configuration-secrets-and-safe-defaults.md
│   ├── 04-code-quality-linting-types-and-pre-commit.md
│   ├── 05-git-workflow-branching-and-meaningful-commits.md
│   ├── 06-monorepo-vs-multi-repo-for-a-portfolio.md
│   ├── 07-licensing-contribution-and-security-hygiene.md
│   ├── 08-synthetic-and-public-data-handling-rules.md
│   ├── 09-lockfiles-and-reproducible-builds.md
│   ├── 10-sbom-dependency-scanning-artifact-signing-and-provenance.md
│   ├── 11-data-model-and-code-rights-register.md
│   ├── 12-repository-secrets-scanning-and-release-evidence.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 03-Shipping-Pipeline-Testing-CI-CD-and-Deployment-Playbook/
│   ├── Projects/
│   │   ├── 01-reusable-ci-cd-pipeline-with-test-and-eval-gates.md
│   │   ├── 02-one-command-deploy-to-a-free-or-low-cost-host.md
│   │   └── README.md
│   ├── 01-test-strategy-for-ml-and-ai-systems.md
│   ├── 02-ci-pipelines-and-quality-gates.md
│   ├── 03-containerizing-and-packaging-for-reproducibility.md
│   ├── 04-deployment-targets-and-free-tier-hosting-options.md
│   ├── 05-observability-and-basic-slos-for-portfolio-systems.md
│   ├── 06-cost-control-and-teardown-discipline.md
│   ├── 07-keeping-demos-alive-and-handling-link-rot.md
│   ├── 08-release-versioning-and-changelogs.md
│   ├── 09-load-test-fault-injection-and-recovery-drills.md
│   ├── 10-release-gates-canary-and-rollback-validation.md
│   ├── 11-versioned-evaluation-datasets-and-benchmark-manifests.md
│   ├── 12-budget-enforcement-and-automated-resource-teardown.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 04-Documentation-Demos-and-Case-Study-Writing/
│   ├── Projects/
│   │   ├── 01-readme-architecture-diagram-and-demo-video-kit.md
│   │   ├── 02-engineering-case-study-writing-sample.md
│   │   └── README.md
│   ├── 01-readmes-that-sell-a-project-in-sixty-seconds.md
│   ├── 02-architecture-diagrams-and-decision-records.md
│   ├── 03-recording-short-effective-demo-videos.md
│   ├── 04-writing-evaluation-results-honestly.md
│   ├── 05-post-mortems-and-lessons-learned-sections.md
│   ├── 06-engineering-blog-posts-and-technical-write-ups.md
│   ├── 07-describing-your-role-and-decisions-clearly.md
│   ├── 08-benchmark-reproducibility-and-evidence-linked-claims.md
│   ├── 09-customer-consent-and-redacted-public-case-studies.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 05-Project-Production-REST-API-Service/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── api.py
│   │   │   ├── auth.py
│   │   │   ├── config.py
│   │   │   ├── main.py
│   │   │   ├── persistence.py
│   │   │   └── rate_limit.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_api.py
│   │   ├── test_auth.py
│   │   ├── test_integration.py
│   │   ├── test_persistence.py
│   │   ├── test_rate_limit.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-openapi-contract-auth-model-and-rate-limit-design.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 06-Project-Event-Driven-Order-Processing-System/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── events.py
│   │   │   ├── main.py
│   │   │   ├── orders.py
│   │   │   ├── outbox.py
│   │   │   ├── saga.py
│   │   │   └── worker.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_events.py
│   │   ├── test_integration.py
│   │   ├── test_orders.py
│   │   ├── test_outbox.py
│   │   ├── test_recovery.py
│   │   ├── test_saga.py
│   │   ├── test_security.py
│   │   ├── test_unit.py
│   │   └── test_worker.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-saga-outbox-and-idempotency-design-with-failure-injection-results.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 07-Project-Batch-and-Streaming-Data-Platform-with-Quality-Checks/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── ingest.py
│   │   │   ├── lineage.py
│   │   │   ├── main.py
│   │   │   ├── quality.py
│   │   │   ├── streaming.py
│   │   │   └── transform.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_ingest.py
│   │   ├── test_integration.py
│   │   ├── test_lineage.py
│   │   ├── test_quality.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_streaming.py
│   │   ├── test_transform.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-data-contracts-lineage-and-quality-rule-catalog.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 08-Project-Tabular-ML-System-with-Calibration-Explainability-and-Monitoring/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── calibrate.py
│   │   │   ├── config.py
│   │   │   ├── explain.py
│   │   │   ├── features.py
│   │   │   ├── main.py
│   │   │   ├── monitor.py
│   │   │   ├── predict.py
│   │   │   └── train.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_calibrate.py
│   │   ├── test_explain.py
│   │   ├── test_features.py
│   │   ├── test_integration.py
│   │   ├── test_monitor.py
│   │   ├── test_predict.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_train.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-model-card-calibration-and-fairness-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 09-Project-Time-Series-Forecasting-Service-with-Backtesting/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── backtest.py
│   │   │   ├── config.py
│   │   │   ├── features.py
│   │   │   ├── forecast.py
│   │   │   ├── main.py
│   │   │   ├── monitor.py
│   │   │   ├── series.py
│   │   │   └── train.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_backtest.py
│   │   ├── test_features.py
│   │   ├── test_forecast.py
│   │   ├── test_integration.py
│   │   ├── test_monitor.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_series.py
│   │   ├── test_train.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-backtesting-protocol-and-forecast-monitoring-plan.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 10-Project-Search-and-Ranking-System-Lexical-Dense-and-Reranker/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── embeddings.py
│   │   │   ├── index.py
│   │   │   ├── lexical.py
│   │   │   ├── main.py
│   │   │   ├── rerank.py
│   │   │   └── search.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_embeddings.py
│   │   ├── test_index.py
│   │   ├── test_integration.py
│   │   ├── test_lexical.py
│   │   ├── test_recovery.py
│   │   ├── test_rerank.py
│   │   ├── test_search.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-relevance-judgments-and-offline-online-metric-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 11-Project-Recommender-System-with-Offline-and-Online-Evaluation/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── candidates.py
│   │   │   ├── config.py
│   │   │   ├── evaluation.py
│   │   │   ├── features.py
│   │   │   ├── main.py
│   │   │   ├── ranking.py
│   │   │   └── serve.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_candidates.py
│   │   ├── test_evaluation.py
│   │   ├── test_features.py
│   │   ├── test_integration.py
│   │   ├── test_ranking.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_serve.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-candidate-generation-ranking-and-exposure-bias-analysis.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 12-Project-Anomaly-Detection-and-Alerting-Platform/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── alerts.py
│   │   │   ├── config.py
│   │   │   ├── detector.py
│   │   │   ├── feedback.py
│   │   │   ├── main.py
│   │   │   ├── signals.py
│   │   │   └── thresholds.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_alerts.py
│   │   ├── test_detector.py
│   │   ├── test_feedback.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_signals.py
│   │   ├── test_thresholds.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-alert-quality-thresholds-and-false-alarm-analysis.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 13-Project-Document-AI-and-OCR-Extraction-Pipeline/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── extraction.py
│   │   │   ├── ingest.py
│   │   │   ├── main.py
│   │   │   ├── ocr.py
│   │   │   ├── review.py
│   │   │   └── validation.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_extraction.py
│   │   ├── test_ingest.py
│   │   ├── test_integration.py
│   │   ├── test_ocr.py
│   │   ├── test_recovery.py
│   │   ├── test_review.py
│   │   ├── test_security.py
│   │   ├── test_unit.py
│   │   └── test_validation.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-field-level-accuracy-human-review-and-cost-per-document-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 14-Project-Speech-and-Voice-Pipeline-with-Indic-Language-Support/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── asr.py
│   │   │   ├── audio.py
│   │   │   ├── config.py
│   │   │   ├── language.py
│   │   │   ├── main.py
│   │   │   ├── streaming.py
│   │   │   └── tts.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_asr.py
│   │   ├── test_audio.py
│   │   ├── test_integration.py
│   │   ├── test_language.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_streaming.py
│   │   ├── test_tts.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-asr-latency-accuracy-and-accent-robustness-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 15-Project-Experimentation-and-Causal-Analytics-Platform/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── analysis.py
│   │   │   ├── assignment.py
│   │   │   ├── config.py
│   │   │   ├── estimators.py
│   │   │   ├── events.py
│   │   │   ├── main.py
│   │   │   └── reporting.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_analysis.py
│   │   ├── test_assignment.py
│   │   ├── test_estimators.py
│   │   ├── test_events.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_reporting.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-srm-checks-variance-reduction-and-causal-estimator-validation.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 16-Project-Enterprise-RAG-Assistant-with-Permissions-and-Evaluation/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── authorize.py
│   │   │   ├── chunk.py
│   │   │   ├── citations.py
│   │   │   ├── config.py
│   │   │   ├── generate.py
│   │   │   ├── ingest.py
│   │   │   ├── main.py
│   │   │   └── retrieve.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_authorize.py
│   │   ├── test_chunk.py
│   │   ├── test_citations.py
│   │   ├── test_generate.py
│   │   ├── test_ingest.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_retrieve.py
│   │   ├── test_security.py
│   │   ├── test_tenant_isolation.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-retrieval-quality-groundedness-and-access-control-test-results.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 17-Project-LLM-Fine-Tuning-and-Evaluation-Pipeline/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── configs/
│   │   ├── resource-budget.yaml
│   │   └── training-or-serving.yaml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── adapters.py
│   │   │   ├── config.py
│   │   │   ├── dataset.py
│   │   │   ├── evaluate.py
│   │   │   ├── export.py
│   │   │   ├── main.py
│   │   │   ├── tokenize.py
│   │   │   └── train.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_adapters.py
│   │   ├── test_dataset.py
│   │   ├── test_evaluate.py
│   │   ├── test_export.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_tokenize.py
│   │   ├── test_train.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-fine-tune-vs-prompt-vs-rag-comparison-and-regression-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 18-Project-LLM-Serving-and-Inference-Optimization-Benchmark/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── hardware-manifest.yaml
│   │   ├── load-matrix.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── benchmark.py
│   │   │   ├── config.py
│   │   │   ├── main.py
│   │   │   ├── quantization.py
│   │   │   ├── reporting.py
│   │   │   ├── server.py
│   │   │   └── workload.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_benchmark.py
│   │   ├── test_integration.py
│   │   ├── test_quantization.py
│   │   ├── test_recovery.py
│   │   ├── test_reporting.py
│   │   ├── test_security.py
│   │   ├── test_server.py
│   │   ├── test_unit.py
│   │   └── test_workload.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-latency-throughput-quality-and-cost-per-token-benchmark-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 19-Project-Agentic-Workflow-System-with-Durable-Execution-and-Human-Approval/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── policies/
│   │   ├── approval-policy.yaml
│   │   ├── README.md
│   │   └── tool-allowlist.yaml
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── approval.py
│   │   │   ├── config.py
│   │   │   ├── main.py
│   │   │   ├── policy.py
│   │   │   ├── recovery.py
│   │   │   ├── state.py
│   │   │   ├── tools.py
│   │   │   └── workflow.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_approval.py
│   │   ├── test_integration.py
│   │   ├── test_policy.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_state.py
│   │   ├── test_tools.py
│   │   ├── test_unit.py
│   │   └── test_workflow.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-tool-permissions-sandboxing-and-trajectory-evaluation-results.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 20-Project-LLM-Gateway-with-Routing-Caching-and-Cost-Metering/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── adapters.py
│   │   │   ├── cache.py
│   │   │   ├── config.py
│   │   │   ├── gateway.py
│   │   │   ├── main.py
│   │   │   ├── metering.py
│   │   │   ├── policy.py
│   │   │   └── routing.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_adapters.py
│   │   ├── test_cache.py
│   │   ├── test_gateway.py
│   │   ├── test_integration.py
│   │   ├── test_metering.py
│   │   ├── test_policy.py
│   │   ├── test_recovery.py
│   │   ├── test_routing.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-routing-policy-failover-and-savings-analysis.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 21-Project-Evaluation-Harness-and-Production-Quality-Monitor/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── alerts.py
│   │   │   ├── config.py
│   │   │   ├── datasets.py
│   │   │   ├── graders.py
│   │   │   ├── judge_calibration.py
│   │   │   ├── main.py
│   │   │   └── regression.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_alerts.py
│   │   ├── test_datasets.py
│   │   ├── test_graders.py
│   │   ├── test_integration.py
│   │   ├── test_judge_calibration.py
│   │   ├── test_recovery.py
│   │   ├── test_regression.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-judge-calibration-drift-detection-and-alert-design.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 22-Project-GraphRAG-and-Knowledge-Graph-Application/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── answer.py
│   │   │   ├── config.py
│   │   │   ├── entities.py
│   │   │   ├── graph.py
│   │   │   ├── main.py
│   │   │   ├── provenance.py
│   │   │   ├── relations.py
│   │   │   └── retrieval.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_answer.py
│   │   ├── test_entities.py
│   │   ├── test_graph.py
│   │   ├── test_integration.py
│   │   ├── test_provenance.py
│   │   ├── test_recovery.py
│   │   ├── test_relations.py
│   │   ├── test_retrieval.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-graph-rag-vs-plain-rag-comparison-and-kg-quality-audit.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 23-Project-ML-Platform-Feature-Store-Registry-and-Model-CI-CD/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── deploy.py
│   │   │   ├── features.py
│   │   │   ├── main.py
│   │   │   ├── monitor.py
│   │   │   ├── promotion.py
│   │   │   ├── registry.py
│   │   │   └── train.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_deploy.py
│   │   ├── test_features.py
│   │   ├── test_integration.py
│   │   ├── test_monitor.py
│   │   ├── test_promotion.py
│   │   ├── test_recovery.py
│   │   ├── test_registry.py
│   │   ├── test_security.py
│   │   ├── test_train.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-training-serving-skew-tests-and-canary-rollout-results.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 24-Project-Kubernetes-GitOps-AI-Stack-with-Observability-and-SLOs/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── manifests/
│   │   │   ├── deployment.yaml
│   │   │   ├── README.md
│   │   │   └── service.yaml
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── health.py
│   │   │   ├── main.py
│   │   │   ├── slo_checks.py
│   │   │   ├── telemetry.py
│   │   │   └── workload.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_health.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_slo_checks.py
│   │   ├── test_telemetry.py
│   │   ├── test_unit.py
│   │   └── test_workload.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-slo-definitions-alert-rules-and-game-day-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 25-Project-Multi-Cloud-AI-Application-with-IaC-and-Cost-Dashboard/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── manifests/
│   │   │   ├── deployment.yaml
│   │   │   ├── README.md
│   │   │   └── service.yaml
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── terraform/
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   │   ├── README.md
│   │   │   └── variables.tf
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── application.py
│   │   │   ├── config.py
│   │   │   ├── cost_report.py
│   │   │   ├── main.py
│   │   │   ├── provider_adapters.py
│   │   │   └── telemetry.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_application.py
│   │   ├── test_cost_report.py
│   │   ├── test_integration.py
│   │   ├── test_provider_adapters.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_telemetry.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-bedrock-vertex-azure-comparison-and-portability-findings.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 26-Project-AI-Security-and-Red-Team-Lab-for-an-LLM-Application/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── policies/
│   │   ├── approval-policy.yaml
│   │   ├── README.md
│   │   └── tool-allowlist.yaml
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── attacks.py
│   │   │   ├── config.py
│   │   │   ├── defenses.py
│   │   │   ├── main.py
│   │   │   ├── policy.py
│   │   │   ├── reporting.py
│   │   │   └── threat_model.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_attacks.py
│   │   ├── test_defenses.py
│   │   ├── test_integration.py
│   │   ├── test_policy.py
│   │   ├── test_recovery.py
│   │   ├── test_reporting.py
│   │   ├── test_security.py
│   │   ├── test_threat_model.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-threat-model-attack-results-and-mitigation-effectiveness.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 27-Project-Customer-Solution-Package-POC-ROI-Model-and-Demo/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── api.ts
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── tests/
│   │   │   └── workflow.spec.ts
│   │   ├── index.html
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── demo.py
│   │   │   ├── estimate.py
│   │   │   ├── evidence.py
│   │   │   ├── main.py
│   │   │   ├── roi.py
│   │   │   └── scenario.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_demo.py
│   │   ├── test_estimate.py
│   │   ├── test_evidence.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_roi.py
│   │   ├── test_scenario.py
│   │   ├── test_security.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-discovery-notes-roi-model-and-executive-readout.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 28-Project-Integrated-Flagship-AI-Product-End-to-End/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── api.ts
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── tests/
│   │   │   └── workflow.spec.ts
│   │   ├── index.html
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── analytics.py
│   │   │   ├── api.py
│   │   │   ├── billing.py
│   │   │   ├── config.py
│   │   │   ├── main.py
│   │   │   ├── product.py
│   │   │   └── workflow.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_analytics.py
│   │   ├── test_api.py
│   │   ├── test_billing.py
│   │   ├── test_integration.py
│   │   ├── test_product.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_unit.py
│   │   └── test_workflow.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-product-strategy-unit-economics-and-go-to-market-note.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 29-Portfolio-Publishing-Storytelling-and-Interview-Use/
│   ├── Projects/
│   │   ├── 01-portfolio-website-and-project-index.md
│   │   ├── 02-project-to-interview-story-bank.md
│   │   ├── 03-reproducibility-audit-by-an-outside-reviewer.md
│   │   └── README.md
│   ├── 01-publishing-a-portfolio-site-and-github-profile.md
│   ├── 02-turning-each-project-into-star-and-system-design-stories.md
│   ├── 03-presenting-trade-offs-failures-and-what-you-would-redo.md
│   ├── 04-demo-ready-checklist-for-live-interviews-and-customer-calls.md
│   ├── 05-open-source-contribution-and-community-proof.md
│   ├── 06-maintaining-projects-after-launch.md
│   ├── 07-mapping-projects-to-roles-engineer-architect-and-solution-engineer.md
│   ├── 08-portfolio-maturity-labels-and-evidence-verification.md
│   ├── 09-interview-live-debugging-and-architecture-defense.md
│   ├── 10-public-demo-privacy-and-ongoing-cost-review.md
│   ├── completion-gate.md
│   ├── practice-questions.md
│   └── README.md
├── 30-Shipped-Projects-Portfolio-Capstones/
│   ├── 01-portfolio-coverage-review-against-the-curriculum.md
│   ├── 02-end-to-end-reproducibility-and-cost-audit.md
│   ├── 03-peer-or-mentor-portfolio-review-and-response.md
│   ├── 04-portfolio-final-presentation-and-recorded-walkthrough.md
│   ├── 05-shipped-portfolio-readiness-assessment.md
│   ├── 06-independent-clean-room-reproduction-and-supply-chain-audit.md
│   ├── 07-integrated-ai-infrastructure-and-finops-product-validation.md
│   ├── 08-specialized-language-model-and-training-platform-review.md
│   ├── 09-enterprise-agent-and-knowledge-platform-security-and-recovery-drill.md
│   ├── 10-design-partner-pilot-and-commercial-evidence-review.md
│   └── README.md
├── 31-Project-Multi-Tenant-Full-Stack-AI-SaaS/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── api.ts
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── tests/
│   │   │   └── workflow.spec.ts
│   │   ├── index.html
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── api.py
│   │   │   ├── audit.py
│   │   │   ├── billing.py
│   │   │   ├── config.py
│   │   │   ├── conversations.py
│   │   │   ├── identity.py
│   │   │   ├── main.py
│   │   │   └── tenants.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_api.py
│   │   ├── test_audit.py
│   │   ├── test_billing.py
│   │   ├── test_conversations.py
│   │   ├── test_identity.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_tenant_isolation.py
│   │   ├── test_tenants.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 32-Project-Small-Language-Model-from-Scratch-Pretraining-and-Serving/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── configs/
│   │   ├── resource-budget.yaml
│   │   └── training-or-serving.yaml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── checkpoint.py
│   │   │   ├── config.py
│   │   │   ├── corpus.py
│   │   │   ├── generate.py
│   │   │   ├── main.py
│   │   │   ├── serve.py
│   │   │   ├── tokenizer.py
│   │   │   ├── train.py
│   │   │   └── transformer.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_causal_mask.py
│   │   ├── test_checkpoint.py
│   │   ├── test_checkpoint_resume.py
│   │   ├── test_corpus.py
│   │   ├── test_generate.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_serve.py
│   │   ├── test_tokenizer.py
│   │   ├── test_train.py
│   │   ├── test_transformer.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 33-Project-Specialized-Model-Training-and-Lifecycle-Platform/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── configs/
│   │   ├── resource-budget.yaml
│   │   └── training-or-serving.yaml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── manifests/
│   │   │   ├── deployment.yaml
│   │   │   ├── README.md
│   │   │   └── service.yaml
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── dataset_registry.py
│   │   │   ├── deploy.py
│   │   │   ├── evaluation.py
│   │   │   ├── feedback.py
│   │   │   ├── job_scheduler.py
│   │   │   ├── main.py
│   │   │   ├── model_registry.py
│   │   │   └── trainers.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_dataset_registry.py
│   │   ├── test_deploy.py
│   │   ├── test_evaluation.py
│   │   ├── test_feedback.py
│   │   ├── test_integration.py
│   │   ├── test_job_scheduler.py
│   │   ├── test_model_registry.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_trainers.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 34-Project-Enterprise-Knowledge-Engine-with-Hybrid-and-Graph-Retrieval/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── answers.py
│   │   │   ├── config.py
│   │   │   ├── connectors.py
│   │   │   ├── graph.py
│   │   │   ├── indexing.py
│   │   │   ├── main.py
│   │   │   ├── permissions.py
│   │   │   ├── retrieval.py
│   │   │   └── sync.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_answers.py
│   │   ├── test_connectors.py
│   │   ├── test_graph.py
│   │   ├── test_indexing.py
│   │   ├── test_integration.py
│   │   ├── test_permissions.py
│   │   ├── test_recovery.py
│   │   ├── test_retrieval.py
│   │   ├── test_security.py
│   │   ├── test_sync.py
│   │   ├── test_tenant_isolation.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 35-Project-Governed-Autonomous-Data-Platform-Operations/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── policies/
│   │   ├── approval-policy.yaml
│   │   ├── README.md
│   │   └── tool-allowlist.yaml
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── anomaly.py
│   │   │   ├── approvals.py
│   │   │   ├── config.py
│   │   │   ├── incident.py
│   │   │   ├── main.py
│   │   │   ├── remediation.py
│   │   │   ├── runbooks.py
│   │   │   ├── telemetry.py
│   │   │   └── triage.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_anomaly.py
│   │   ├── test_approvals.py
│   │   ├── test_incident.py
│   │   ├── test_integration.py
│   │   ├── test_recovery.py
│   │   ├── test_remediation.py
│   │   ├── test_runbooks.py
│   │   ├── test_security.py
│   │   ├── test_telemetry.py
│   │   ├── test_triage.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 36-Project-Advanced-GPU-Inference-Engineering-and-Benchmarking/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── configs/
│   │   ├── resource-budget.yaml
│   │   └── training-or-serving.yaml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── hardware-manifest.yaml
│   │   ├── load-matrix.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── benchmark.py
│   │   │   ├── config.py
│   │   │   ├── gpu_metrics.py
│   │   │   ├── main.py
│   │   │   ├── memory_profile.py
│   │   │   ├── optimization.py
│   │   │   ├── serving.py
│   │   │   └── workloads.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_benchmark.py
│   │   ├── test_gpu_metrics.py
│   │   ├── test_integration.py
│   │   ├── test_memory_profile.py
│   │   ├── test_optimization.py
│   │   ├── test_recovery.py
│   │   ├── test_security.py
│   │   ├── test_serving.py
│   │   ├── test_unit.py
│   │   └── test_workloads.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 37-Project-Enterprise-Agent-Platform-Control-Plane-and-Fleet-Operations/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── infra/
│   │   ├── manifests/
│   │   │   ├── deployment.yaml
│   │   │   ├── README.md
│   │   │   └── service.yaml
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── policies/
│   │   ├── approval-policy.yaml
│   │   ├── README.md
│   │   └── tool-allowlist.yaml
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── audit.py
│   │   │   ├── config.py
│   │   │   ├── control_plane.py
│   │   │   ├── identity.py
│   │   │   ├── main.py
│   │   │   ├── policy.py
│   │   │   ├── registry.py
│   │   │   ├── runtime.py
│   │   │   └── scheduler.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_audit.py
│   │   ├── test_control_plane.py
│   │   ├── test_identity.py
│   │   ├── test_integration.py
│   │   ├── test_policy.py
│   │   ├── test_recovery.py
│   │   ├── test_registry.py
│   │   ├── test_runtime.py
│   │   ├── test_scheduler.py
│   │   ├── test_security.py
│   │   ├── test_tenant_isolation.py
│   │   └── test_unit.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── 38-Project-AI-FinOps-Platform-and-Quality-Adjusted-Cost-Optimization/
│   ├── .github/
│   │   └── workflows/
│   │       ├── ci.yml
│   │       └── release.yml
│   ├── data/
│   │   ├── fixtures/
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── rights-and-lineage.md
│   ├── evals/
│   │   ├── results/
│   │   │   └── README.md
│   │   ├── baseline-config.yaml
│   │   ├── benchmark-config.yaml
│   │   ├── dataset-manifest.yaml
│   │   ├── metrics.py
│   │   ├── README.md
│   │   └── run_evaluation.py
│   ├── evidence/
│   │   ├── benchmark-results/
│   │   │   └── README.md
│   │   ├── provenance/
│   │   │   └── README.md
│   │   ├── cost-report.md
│   │   ├── customer-feedback-redacted.md
│   │   ├── README.md
│   │   ├── release-manifest.json
│   │   └── sbom.json
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── api.ts
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── tests/
│   │   │   └── workflow.spec.ts
│   │   ├── index.html
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── README.md
│   │   └── tsconfig.json
│   ├── infra/
│   │   ├── observability/
│   │   │   ├── alerts.yaml
│   │   │   ├── README.md
│   │   │   └── slo.yaml
│   │   ├── deploy.sh
│   │   ├── README.md
│   │   ├── rollback.sh
│   │   └── teardown.sh
│   ├── scripts/
│   │   ├── bootstrap.sh
│   │   ├── fault_injection.py
│   │   ├── load_test.py
│   │   ├── smoke_test.sh
│   │   └── verify_release.py
│   ├── src/
│   │   ├── portfolio_app/
│   │   │   ├── __init__.py
│   │   │   ├── allocation.py
│   │   │   ├── budgets.py
│   │   │   ├── config.py
│   │   │   ├── dashboard.py
│   │   │   ├── ledger.py
│   │   │   ├── main.py
│   │   │   ├── routing.py
│   │   │   ├── savings.py
│   │   │   └── usage_ingest.py
│   │   └── README.md
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── README.md
│   │   ├── test_acceptance.py
│   │   ├── test_allocation.py
│   │   ├── test_budget_enforcement.py
│   │   ├── test_budgets.py
│   │   ├── test_dashboard.py
│   │   ├── test_integration.py
│   │   ├── test_invoice_reconciliation.py
│   │   ├── test_ledger.py
│   │   ├── test_recovery.py
│   │   ├── test_routing.py
│   │   ├── test_savings.py
│   │   ├── test_security.py
│   │   ├── test_tenant_isolation.py
│   │   ├── test_unit.py
│   │   └── test_usage_ingest.py
│   ├── .env.example
│   ├── .gitignore
│   ├── 01-problem-users-and-success-criteria.md
│   ├── 02-architecture-and-design-decisions.md
│   ├── 03-build-log-and-milestones.md
│   ├── 04-testing-and-evaluation-report.md
│   ├── 05-deployment-and-operations-guide.md
│   ├── 06-cost-risks-and-limitations.md
│   ├── 07-postmortem-and-lessons-learned.md
│   ├── 08-project-specific-technical-evidence-report.md
│   ├── 09-prerequisites-and-reusable-components.md
│   ├── 10-implementation-requirements-and-interface-contracts.md
│   ├── 11-project-acceptance-tests-and-completion-gate.md
│   ├── 12-security-privacy-data-rights-and-threat-model.md
│   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   ├── 15-user-feedback-and-outcome-validation.md
│   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   ├── compose.yaml
│   ├── Dockerfile
│   ├── Makefile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── curriculum-dependency-map.md
├── portfolio-maturity-and-release-evidence-index.md
├── portfolio-progress-tracker.md
├── primary-source-register.md
├── project-cost-and-compute-budget-register.md
├── project-coverage-and-reuse-matrix.md
└── README.md
```

## 8. Primary reference sources

Use these sources when developing the actual lessons and projects. The references support the practices, not a certification of the proposed curriculum. Check current model availability, licensing, SDKs, pricing and security requirements at implementation time.

- [GitHub Actions — continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration): automated tests and quality gates.
- [Google SRE Workbook — implementing SLOs](https://sre.google/workbook/implementing-slos/): reliability objectives and error budgets.
- [NIST SP 800-218 — Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final): secure software lifecycle.
- [NIST SP 800-218A — Generative AI and foundation-model SSDF profile](https://csrc.nist.gov/pubs/sp/800/218/a/final): AI-specific secure development.
- [FinOps Foundation — Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/): cost per unit and business outcome.

## 9. Preservation and verification

- Original Markdown relative paths retained: 387/387.
- Original relative directories retained: 133/133.
- Added Markdown paths: 755; added non-Markdown paths: 1549; added directories: 418.
- No original relative paths renamed or deleted. Root directory renamed only; index filename unchanged.
- All paths are unique and parent directories are present. The original overview counts were verified against its tree. Revised counts are generated from the expanded tree.
- The blueprint is not an actual code repository and has not been compiled, tested or deployed. Exact technology choices and numeric SLOs are project-level decisions; no exhaustive duplication audit of every earlier roadmap has been performed.
