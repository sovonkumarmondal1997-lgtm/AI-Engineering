# Full-Stack AI Engineering — End-to-End Curriculum Project Tree

**Artifact type:** Proposed curriculum and repository blueprint  
**Scope:** Beginner-to-production full-stack AI application engineering  
**Status:** Folder and file specification; lesson contents and implementation projects are not yet created.

## 1. Purpose

This curriculum develops the ability to independently design, build, test, secure, deploy and operate complete AI-powered applications. It covers the user-facing product, application backend, persistence, AI integration, agent workflows, production operations and architecture.

A full-stack AI engineer should be able to own this complete delivery path:

```text
User / Browser
    ↓
Frontend Application (React + TypeScript)
    ↓
Application API / Backend-for-Frontend
    ↓
Domain Services and Workflow Orchestration
    ├── Identity and Authorization
    ├── Database / Cache / Object Storage
    ├── LLM and Model Providers
    ├── RAG / Search / Knowledge Sources
    ├── Agent Runtime and Tool Integrations
    └── Background Workers / Events
    ↓
Evaluation, Security, Observability and Cost Controls
    ↓
CI/CD, Cloud Deployment, Monitoring and Operations
```

## 2. How this curriculum fits the existing four-roadmap system

This is a **new, standalone learning track**, not a replacement for the existing roadmaps.

| Existing roadmap | Reuse it for | Do not duplicate here |
|---|---|---|
| `01-Data_Engg-DevOps-ML/` | Python, programming, software engineering, data engineering, DevOps, cloud/platform foundations, ML, deep learning and MLOps | Core Python, DSA, general software engineering, ML theory and general DevOps |
| `02-ML-Specialization/` | LLMs, RAG, agents, evaluation, trustworthy ML, multimodal models and specialized AI | Deep model/algorithm theory and specialist ML topics |
| `03-Backend_and_Distributed_Systems/` | Backend design, APIs, databases, distributed systems, queues, resilience, inference, agent runtime, AI platform and system design | General backend and distributed-systems foundations |
| `AI_Engineering_Roadmap_Gap_Closure_Project_Tree.md` | Agent security, delegated identity, enterprise RAG operations, voice/multimodal backend, AI product architecture and production acceptance | Rewriting those gap-closure modules |

### What this new track adds

- Browser, HTML, CSS, JavaScript and TypeScript engineering.
- React application development and frontend architecture.
- AI-specific interaction design: chat, streaming, citations, file workflows, agent execution and human approvals.
- End-to-end frontend/backend integration and API client engineering.
- Application-level persistence and multi-tenant product workflows.
- Connecting LLM, RAG, agent and multimodal capabilities to a usable product.
- Full-stack security, testing, evaluation, deployment and product operations.
- Integrated portfolio-grade applications.

**Boundary rule:** When a lesson is already taught deeply in an existing roadmap, this curriculum should link to it as a prerequisite and teach only the full-stack integration or application-specific implementation.

## 3. Recommended learning sequence

| Phase | Modules | Outcome |
|---|---|---|
| 0 | Orientation | Understand the product lifecycle and existing-roadmap dependencies |
| 1 | Web fundamentals | Understand browser, HTML, CSS, HTTP and web security boundaries |
| 2 | JavaScript | Write reliable asynchronous browser application code |
| 3 | TypeScript | Define and validate safe application contracts |
| 4 | React | Build structured, stateful frontend applications |
| 5 | AI UX | Build interfaces for chat, files, streaming and agent workflows |
| 6 | Backend integration | Connect frontend, APIs, BFFs and asynchronous workflows |
| 7 | Data and persistence | Build multi-user, persistent AI product data flows |
| 8 | LLM integration | Integrate providers, streaming, structured outputs and cost controls |
| 9 | RAG | Build a complete knowledge-grounded product experience |
| 10 | Agents | Build controlled agent workflows with human oversight |
| 11 | Real-time and multimodal | Build voice, audio and multimodal user experiences |
| 12 | Security | Secure users, tenants, data, tools and AI interactions |
| 13 | Quality | Validate conventional software behavior and AI behavior |
| 14 | Deployment and operations | Ship and operate a production application |
| 15 | Architecture | Make and defend product and system design decisions |
| 16 | Capstones | Demonstrate integrated engineering competence |

## 4. Complete proposed project tree

The tree uses numbered modules, descriptive Markdown lesson files, `Projects/`, `README.md`, `practice-questions.md`, and a roadmap summary. Project specifications should define implementation tasks, tests, acceptance criteria and evidence.

```text
04-Full_Stack_AI_Engineering/
├── 00-README.md
├── curriculum-map.md
├── prerequisite-and-dependency-map.md
├── technology-stack-and-tooling-register.md
├── architecture-reference-index.md
├── production-acceptance-standard.md
├── learning-plan.md
├── progress-tracker.md
├── glossary.md
├── capstone-portfolio-index.md
├── 00-Shared_Standards_and_Templates/
│   ├── architecture-decision-record-template.md
│   ├── api-contract-template.md
│   ├── threat-model-template.md
│   ├── test-plan-template.md
│   ├── ai-evaluation-report-template.md
│   ├── production-readiness-checklist.md
│   ├── incident-runbook-template.md
│   ├── project-readme-template.md
│   └── README.md
├── 00-Full_Stack_AI_Engineering_Orientation/
    ├── Projects/
    │   ├── 01-full-stack-ai-product-system-map.md
    │   └── README.md
    ├── 01-what-full-stack-ai-engineering-means.md
    ├── 02-full-stack-ai-product-lifecycle.md
    ├── 03-how-the-four-existing-roadmaps-fit-together.md
    ├── 04-reference-architecture-of-a-full-stack-ai-application.md
    ├── 05-development-environments-and-toolchain.md
    ├── 06-learning-sequence-and-prerequisite-map.md
    ├── 07-production-readiness-and-completion-standard.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-00-full-stack-ai-engineering-orientation.md
├── 01-Web-Platform-and-Browser-Fundamentals/
    ├── Projects/
    │   ├── 01-responsive-ai-product-interface-shell.md
    │   ├── 02-browser-network-and-storage-inspection-lab.md
    │   └── README.md
    ├── 01-how-the-web-works-client-server-and-browser.md
    ├── 02-html-document-structure-and-semantic-markup.md
    ├── 03-css-cascade-layout-flexbox-and-grid.md
    ├── 04-responsive-design-and-device-independent-layout.md
    ├── 05-dom-events-and-browser-rendering.md
    ├── 06-http-requests-responses-headers-and-status-codes.md
    ├── 07-cookies-local-storage-session-storage-and-indexeddb.md
    ├── 08-cors-csp-and-browser-security-boundaries.md
    ├── 09-accessibility-and-semantic-interaction.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-01-web-platform-and-browser-fundamentals.md
├── 02-JavaScript-Engineering-for-Web-Applications/
    ├── Projects/
    │   ├── 01-api-client-with-timeouts-retries-and-cancellation.md
    │   ├── 02-browser-based-streaming-response-client.md
    │   └── README.md
    ├── 01-javascript-runtime-and-execution-model.md
    ├── 02-values-types-coercion-and-control-flow.md
    ├── 03-functions-scope-closures-and-modules.md
    ├── 04-objects-arrays-and-immutability.md
    ├── 05-promises-event-loop-and-microtasks.md
    ├── 06-async-await-fetch-and-request-cancellation.md
    ├── 07-error-handling-retries-and-timeouts.md
    ├── 08-dom-events-and-form-validation.md
    ├── 09-browser-debugging-and-performance-profiling.md
    ├── 10-javascript-testing-fundamentals.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-02-javascript-engineering-for-web-applications.md
├── 03-TypeScript-and-Type-Safe-Application-Contracts/
    ├── Projects/
    │   ├── 01-type-safe-api-client-and-contract-package.md
    │   ├── 02-runtime-validation-for-untrusted-api-data.md
    │   └── README.md
    ├── 01-typescript-compiler-and-type-system.md
    ├── 02-primitives-unions-intersections-and-literal-types.md
    ├── 03-interfaces-generics-and-reusable-contracts.md
    ├── 04-narrowing-discriminated-unions-and-unknown.md
    ├── 05-typing-async-functions-and-api-responses.md
    ├── 06-runtime-validation-with-schema-libraries.md
    ├── 07-shared-contracts-between-frontend-and-backend.md
    ├── 08-openapi-generated-clients-and-contract-drift.md
    ├── 09-typescript-project-configuration-and-builds.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-03-typescript-and-type-safe-application-contracts.md
├── 04-React-Application-Engineering/
    ├── Projects/
    │   ├── 01-multi-page-ai-workspace-ui.md
    │   ├── 02-authenticated-dashboard-with-forms-and-data-fetching.md
    │   └── README.md
    ├── 01-react-mental-model-and-component-tree.md
    ├── 02-jsx-components-props-and-composition.md
    ├── 03-state-events-and-rendering.md
    ├── 04-hooks-and-component-lifecycle.md
    ├── 05-state-ownership-context-and-state-machines.md
    ├── 06-forms-controlled-inputs-and-validation.md
    ├── 07-routing-layouts-and-protected-routes.md
    ├── 08-server-state-caching-and-data-fetching.md
    ├── 09-error-boundaries-loading-and-empty-states.md
    ├── 10-component-design-systems-and-reusability.md
    ├── 11-accessibility-and-keyboard-interaction-in-react.md
    ├── 12-react-performance-and-rendering-diagnostics.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-04-react-application-engineering.md
├── 05-Frontend-Architecture-and-AI-User-Experience/
    ├── Projects/
    │   ├── 01-production-style-ai-chat-interface.md
    │   ├── 02-agent-operations-console-interface.md
    │   └── README.md
    ├── 01-frontend-application-architecture-and-feature-boundaries.md
    ├── 02-design-systems-tokens-and-component-libraries.md
    ├── 03-conversation-ui-and-message-rendering.md
    ├── 04-markdown-code-tables-and-citation-rendering.md
    ├── 05-file-upload-download-and-document-preview.md
    ├── 06-streaming-token-display-and-progressive-rendering.md
    ├── 07-conversation-history-and-client-state-synchronization.md
    ├── 08-agent-run-status-tool-status-and-step-timelines.md
    ├── 09-human-approval-and-confirmation-interactions.md
    ├── 10-feedback-regeneration-and-response-editing.md
    ├── 11-accessible-error-recovery-and-interruption-controls.md
    ├── 12-frontend-telemetry-and-user-experience-metrics.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-05-frontend-architecture-and-ai-user-experience.md
├── 06-Backend-Application-Integration-and-BFF/
    ├── Projects/
    │   ├── 01-full-stack-task-management-api-and-ui.md
    │   ├── 02-bff-for-a-multi-model-ai-application.md
    │   └── README.md
    ├── 01-frontend-backend-boundaries-and-trust-boundaries.md
    ├── 02-api-consumption-and-client-layer-design.md
    ├── 03-backend-for-frontend-pattern-and-when-to-use-it.md
    ├── 04-rest-api-contracts-and-openapi-integration.md
    ├── 05-authenticated-api-calls-and-session-lifecycle.md
    ├── 06-pagination-filtering-sorting-and-search.md
    ├── 07-upload-download-and-large-payload-handling.md
    ├── 08-webhooks-and-asynchronous-job-status.md
    ├── 09-api-errors-validation-and-user-safe-messages.md
    ├── 10-rate-limits-retries-backoff-and-request-deduplication.md
    ├── 11-sse-websocket-and-long-lived-connection-integration.md
    ├── 12-api-versioning-and-backward-compatibility.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-06-backend-application-integration-and-bff.md
├── 07-Application-Data-and-Persistence/
    ├── Projects/
    │   ├── 01-persistent-multi-user-ai-chat-data-layer.md
    │   ├── 02-file-ingestion-and-artifact-storage-service.md
    │   └── README.md
    ├── 01-application-data-modeling-and-ownership.md
    ├── 02-relational-schema-design-for-ai-products.md
    ├── 03-users-organizations-workspaces-and-tenancy.md
    ├── 04-conversation-message-and-run-data-models.md
    ├── 05-database-access-from-application-services.md
    ├── 06-transactions-constraints-and-consistency.md
    ├── 07-redis-cache-sessions-and-ephemeral-state.md
    ├── 08-object-storage-for-files-and-artifacts.md
    ├── 09-search-index-and-vector-store-integration-boundaries.md
    ├── 10-data-retention-deletion-and-export-workflows.md
    ├── 11-migrations-seeding-and-backward-compatible-changes.md
    ├── 12-backup-restore-and-data-recovery-tests.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-07-application-data-and-persistence.md
├── 08-AI-Model-and-LLM-Application-Integration/
    ├── Projects/
    │   ├── 01-multi-provider-llm-chat-application.md
    │   ├── 02-cost-aware-model-router-with-usage-dashboard.md
    │   └── README.md
    ├── 01-model-api-integration-and-provider-abstraction.md
    ├── 02-prompt-templates-and-versioned-configuration.md
    ├── 03-structured-outputs-and-schema-validation.md
    ├── 04-streaming-model-responses-to-the-user-interface.md
    ├── 05-tool-calling-from-application-backends.md
    ├── 06-model-routing-fallbacks-and-provider-failover.md
    ├── 07-token-usage-cost-metering-and-user-budgets.md
    ├── 08-context-window-management-and-conversation-compaction.md
    ├── 09-caching-and-semantic-cache-integration.md
    ├── 10-model-timeouts-cancellation-and-partial-failure.md
    ├── 11-provider-data-handling-and-privacy-controls.md
    ├── 12-application-level-model-evaluation-hooks.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-08-ai-model-and-llm-application-integration.md
├── 09-RAG-Enabled-Full-Stack-Applications/
    ├── Projects/
    │   ├── 01-multi-tenant-enterprise-document-assistant.md
    │   ├── 02-rag-admin-console-with-ingestion-and-quality-monitoring.md
    │   └── README.md
    ├── 01-rag-application-architecture-and-user-journeys.md
    ├── 02-document-upload-and-ingestion-workflow.md
    ├── 03-parsing-chunking-and-metadata-pipelines.md
    ├── 04-embedding-and-indexing-job-orchestration.md
    ├── 05-retrieval-hybrid-search-and-reranking-integration.md
    ├── 06-grounded-answer-generation-and-citation-contracts.md
    ├── 07-source-permissions-and-user-aware-retrieval.md
    ├── 08-document-status-freshness-and-reindexing-ui.md
    ├── 09-source-deletion-and-index-deletion-propagation.md
    ├── 10-retrieval-feedback-and-answer-quality-telemetry.md
    ├── 11-rag-evaluation-datasets-and-regression-workflows.md
    ├── 12-rag-failure-states-and-user-facing-diagnostics.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-09-rag-enabled-full-stack-applications.md
├── 10-Agentic-AI-Product-Integration/
    ├── Projects/
    │   ├── 01-human-approved-business-workflow-agent.md
    │   ├── 02-agent-run-management-and-observability-console.md
    │   └── README.md
    ├── 01-agent-enabled-product-architecture.md
    ├── 02-agent-run-lifecycle-and-application-state.md
    ├── 03-tool-registry-and-backend-tool-adapters.md
    ├── 04-agent-events-and-live-execution-timeline.md
    ├── 05-human-in-the-loop-approval-workflows.md
    ├── 06-durable-runs-resume-and-user-reconnection.md
    ├── 07-agent-cancellation-timeouts-and-budget-enforcement.md
    ├── 08-user-visible-agent-memory-and-context-controls.md
    ├── 09-multi-agent-workflow-visualization-and-handoffs.md
    ├── 10-audit-trails-and-action-receipts.md
    ├── 11-safe-retries-idempotency-and-duplicate-action-prevention.md
    ├── 12-agent-evaluation-and-feedback-in-product.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-10-agentic-ai-product-integration.md
├── 11-Real-Time-and-Multimodal-AI-Interfaces/
    ├── Projects/
    │   ├── 01-real-time-voice-assistant-web-application.md
    │   ├── 02-multimodal-support-workspace.md
    │   └── README.md
    ├── 01-real-time-application-architecture-and-latency-budgets.md
    ├── 02-server-sent-events-and-websocket-lifecycle.md
    ├── 03-audio-capture-playback-and-permission-handling.md
    ├── 04-speech-to-text-and-text-to-speech-integration.md
    ├── 05-voice-activity-detection-turn-taking-and-barge-in.md
    ├── 06-webrtc-and-telephony-integration-concepts.md
    ├── 07-streaming-transcription-and-audio-playback-ui.md
    ├── 08-image-and-document-input-experiences.md
    ├── 09-multimodal-session-state-and-context-management.md
    ├── 10-interruption-reconnection-and-network-degradation.md
    ├── 11-real-time-privacy-consent-and-recording-controls.md
    ├── 12-latency-quality-and-conversation-evaluation.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-11-real-time-and-multimodal-ai-interfaces.md
├── 12-Identity-Authorization-and-Application-Security/
    ├── Projects/
    │   ├── 01-secure-multi-tenant-ai-saas-threat-model-and-remediation.md
    │   ├── 02-authorization-tests-for-agent-tools-and-data.md
    │   └── README.md
    ├── 01-application-threat-model-and-trust-boundaries.md
    ├── 02-authentication-sessions-and-identity-federation.md
    ├── 03-oauth2-oidc-and-authorization-code-flow.md
    ├── 04-role-based-and-attribute-based-access-control.md
    ├── 05-tenant-isolation-and-object-level-authorization.md
    ├── 06-secrets-management-and-credential-boundaries.md
    ├── 07-csrf-xss-csp-cors-and-clickjacking-defenses.md
    ├── 08-sql-injection-ssrf-and-file-upload-security.md
    ├── 09-prompt-injection-and-untrusted-content-boundaries.md
    ├── 10-tool-permission-and-agent-action-authorization.md
    ├── 11-audit-logging-privacy-and-data-minimization.md
    ├── 12-dependency-supply-chain-and-secure-builds.md
    ├── 13-security-testing-and-incident-response.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-12-identity-authorization-and-application-security.md
├── 13-Testing-Evaluation-and-Quality-Engineering/
    ├── Projects/
    │   ├── 01-end-to-end-ai-product-quality-gate.md
    │   ├── 02-ai-evaluation-regression-pipeline.md
    │   └── README.md
    ├── 01-full-stack-test-pyramid-and-test-strategy.md
    ├── 02-unit-tests-for-frontend-backend-and-domain-logic.md
    ├── 03-component-and-api-integration-tests.md
    ├── 04-contract-tests-and-schema-compatibility.md
    ├── 05-end-to-end-browser-tests-with-playwright.md
    ├── 06-test-databases-mocks-fixtures-and-test-isolation.md
    ├── 07-streaming-and-real-time-connection-tests.md
    ├── 08-ai-evaluation-vs-conventional-software-testing.md
    ├── 09-llm-rag-and-agent-evaluation-in-ci.md
    ├── 10-adversarial-regression-and-safety-test-cases.md
    ├── 11-load-stress-soak-and-resilience-tests.md
    ├── 12-accessibility-performance-and-cross-browser-tests.md
    ├── 13-release-gates-quality-reports-and-defect-triage.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-13-testing-evaluation-and-quality-engineering.md
├── 14-Deployment-Cloud-and-Production-Operations/
    ├── Projects/
    │   ├── 01-deploy-a-full-stack-ai-saas-to-cloud.md
    │   ├── 02-production-readiness-and-failure-drill.md
    │   └── README.md
    ├── 01-application-environments-and-configuration-management.md
    ├── 02-frontend-build-artifacts-and-static-hosting.md
    ├── 03-backend-containerization-and-runtime-configuration.md
    ├── 04-database-migrations-and-release-ordering.md
    ├── 05-ci-cd-for-full-stack-ai-applications.md
    ├── 06-cloud-networking-domains-tls-and-ingress.md
    ├── 07-secrets-iam-and-workload-identity-in-deployment.md
    ├── 08-background-workers-queues-and-scheduled-jobs.md
    ├── 09-observability-logs-metrics-traces-and-correlation-ids.md
    ├── 10-frontend-errors-backend-errors-and-ai-run-tracing.md
    ├── 11-slos-alerting-on-call-and-runbooks.md
    ├── 12-canary-deployment-feature-flags-and-rollback.md
    ├── 13-capacity-planning-latency-and-cost-monitoring.md
    ├── 14-backups-disaster-recovery-and-restore-drills.md
    ├── 15-privacy-compliance-and-operational-audit-evidence.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-14-deployment-cloud-and-production-operations.md
├── 15-AI-Product-Architecture-and-Technical-Decision-Making/
    ├── Projects/
    │   ├── 01-full-stack-ai-solution-architecture-and-review.md
    │   └── README.md
    ├── 01-product-requirements-and-user-journey-mapping.md
    ├── 02-selecting-workflow-automation-llm-or-agent.md
    ├── 03-functional-and-non-functional-requirements.md
    ├── 04-system-context-container-and-component-design.md
    ├── 05-data-flow-sequence-and-deployment-diagrams.md
    ├── 06-api-contracts-and-architecture-decision-records.md
    ├── 07-build-buy-integrate-and-provider-selection.md
    ├── 08-quality-latency-cost-and-user-experience-tradeoffs.md
    ├── 09-multi-tenancy-scaling-and-enterprise-readiness.md
    ├── 10-technical-debt-roadmaps-and-evolutionary-architecture.md
    ├── 11-product-analytics-adoption-and-business-outcomes.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-15-ai-product-architecture-and-technical-decision-making.md
└── 16-End-to-End-Full-Stack-AI-Capstones/
    ├── Projects/
    │   ├── 01-capstone-ai-saas-workspace.md
    │   ├── 02-capstone-enterprise-rag-knowledge-platform.md
    │   ├── 03-capstone-agentic-business-operations-platform.md
    │   ├── 04-capstone-real-time-voice-and-multimodal-assistant.md
    │   ├── 05-capstone-multi-tenant-ai-customer-support-platform.md
    │   ├── 06-capstone-full-stack-ai-developer-workbench.md
    │   └── README.md
    ├── 01-capstone-selection-and-scope-definition.md
    ├── 02-capstone-requirements-and-acceptance-criteria.md
    ├── 03-capstone-architecture-and-threat-model.md
    ├── 04-capstone-data-and-api-contract-design.md
    ├── 05-capstone-implementation-plan-and-milestones.md
    ├── 06-capstone-test-and-ai-evaluation-plan.md
    ├── 07-capstone-deployment-and-observability-plan.md
    ├── 08-capstone-cost-model-and-capacity-plan.md
    ├── 09-capstone-demo-operations-and-incident-drill.md
    ├── 10-capstone-technical-review-and-completion-defense.md
    ├── practice-questions.md
    ├── README.md
    └── roadmap-16-end-to-end-full-stack-ai-capstones.md
```

## 5. Module completion requirements

Every module should include:

1. **Conceptual understanding:** explain the problem, the mechanism, use cases and trade-offs.
2. **Implementation:** build a working example using the selected stack.
3. **Failure analysis:** demonstrate invalid inputs, network failures, concurrency issues or other relevant failure modes.
4. **Testing:** write automated tests appropriate to the module.
5. **Engineering evidence:** provide code, test output, diagrams, decisions or operational evidence.
6. **Review:** explain design choices, alternatives and known limitations.

A folder existing in the repository is not proof of learning completion.

## 6. Suggested reference technology stack

The curriculum is technology-aware but not vendor-locked. Pick one primary stack and understand alternatives.

| Layer | Primary learning choice | Alternatives / awareness |
|---|---|---|
| Frontend language | TypeScript | JavaScript |
| Frontend framework | React | Next.js as a React application framework |
| Styling | CSS, responsive layout, design tokens | Utility CSS frameworks |
| API/backend | Python with FastAPI, reusing backend roadmap | Node.js/TypeScript services |
| API contracts | OpenAPI and schema validation | RPC contracts where appropriate |
| Relational data | PostgreSQL | Other relational databases |
| Cache/session | Redis | Managed cache services |
| File/object storage | S3-compatible object storage | Cloud object storage |
| AI integration | Provider APIs and open-model endpoints | Multiple model providers |
| Retrieval | Existing RAG roadmap tools and patterns | Vector and hybrid search systems |
| Agent integration | Existing agent specialization and backend runtime | Framework-independent agent runtimes |
| Testing | Pytest, frontend test tooling, Playwright | Equivalent language-native tools |
| Delivery | Git, CI/CD, containers and cloud | Kubernetes/platform services as needed |
| Observability | Structured logs, metrics and distributed traces | Vendor-neutral telemetry patterns |

Do not attempt to learn every alternative at once. Build with one coherent stack, then learn portability and trade-offs.

## 7. Required end-to-end capstone portfolio

| Capstone | What it proves |
|---|---|
| AI SaaS workspace | Authentication, tenant-aware UI, API, database, model integration, usage limits and deployment |
| Enterprise RAG knowledge platform | Document ingestion, permission-aware retrieval, citations, indexing status and evaluation |
| Agentic business operations platform | Agent execution, tool integration, approval gates, action audit and safe retries |
| Real-time voice and multimodal assistant | Audio interaction, streaming, session state, interruption and multimodal input |
| Multi-tenant AI customer support platform | User/agent workflows, retrieval, escalation, analytics, security and operations |
| Full-stack AI developer workbench | Model/provider configuration, prompt experiments, evaluations, trace inspection and cost visibility |

At least one capstone must be built from an empty repository through production deployment. Reusing libraries and managed services is acceptable; the architecture, integration, testing and operational ownership must be demonstrated.

## 8. Production acceptance standard

A capstone is not production-ready merely because the happy path works.

- [ ] Frontend has loading, empty, success, error and retry states.
- [ ] API contracts are explicit, versioned where necessary and validated.
- [ ] Authentication and object-level authorization are tested.
- [ ] Tenant boundaries are enforced in every relevant data access path.
- [ ] Secrets are not exposed to the browser or model context.
- [ ] Database migrations, backups and restore procedures are tested.
- [ ] File uploads and external content are validated and constrained.
- [ ] LLM outputs are treated as untrusted input and validated before use.
- [ ] Agent tools enforce server-side authorization and action limits.
- [ ] Destructive or consequential actions have appropriate approval controls.
- [ ] Streaming connections support cancellation and reconnection behavior.
- [ ] Conventional software tests and AI evaluation tests run in CI.
- [ ] Security, prompt-injection and abuse cases are included in testing.
- [ ] Logs, metrics and traces correlate frontend requests with backend and AI runs.
- [ ] Latency, quality, availability and cost have measurable targets.
- [ ] Rate limits, timeouts, retries and idempotency are implemented where needed.
- [ ] Deployment supports configuration, secrets, rollback and migration safety.
- [ ] Runbooks, alerting and incident-response procedures exist.
- [ ] Data retention, deletion and export behavior are documented.
- [ ] Business or user outcomes are measured, not merely token or request counts.

## 9. Recommended learning depth

| Capability | Target depth |
|---|---|
| Python and backend programming | Advanced, using existing roadmaps |
| HTML and CSS | Strong working knowledge |
| JavaScript | Strong |
| TypeScript | Intermediate to strong |
| React | Intermediate to strong |
| Frontend architecture and UX states | Strong practical ability |
| API and backend integration | Advanced practical ability |
| Database and persistence | Strong |
| LLM application integration | Advanced |
| RAG and agent integration | Advanced, using existing specialization roadmaps |
| Authentication and application security | Strong |
| Testing and AI evaluation | Strong |
| Deployment and operations | Strong; advanced for chosen cloud/platform |
| System and solution architecture | Strong |

## 10. Important scope decisions

- This is a **Full-Stack AI Engineering** track, not a replacement for specialist ML research or AI infrastructure engineering.
- Frontend depth is deliberately practical and product-oriented. It is not a full visual-design or frontend-specialist curriculum.
- Backend foundations, distributed systems and deep agent-runtime engineering remain anchored in the existing backend roadmap.
- Deep ML, model training and algorithmic foundations remain anchored in the ML roadmap.
- The full-stack track focuses on integrating those capabilities into secure, reliable, usable products.
- The tree is a proposed specification. It does not claim that folders, lesson files, applications or deployments have already been created.

## 11. Definition of completion

The learner should be able to take a real user problem, define an AI product, design its architecture, implement the frontend and backend, model and persist data, integrate AI capabilities, secure the system, evaluate quality, deploy it, observe it in production, diagnose failures and improve it based on user and business evidence.

**The final proof is a deployed, tested, documented application with a defensible architecture and operational evidence—not the number of topics studied.**
