# Shipped Projects Portfolio — Project Tree

```text
12-Shipped Projects Portfolio/
├── 00-Portfolio_Governance_and_Reference/
│   ├── 01-Portfolio_Planning_Dependencies_and_Progress/
│   │   ├── curriculum-dependency-map.md
│   │   ├── ordered-project-dependency-and-branch-map.md
│   │   ├── portfolio-progress-tracker.md
│   │   └── project-coverage-and-reuse-matrix.md
│   ├── 02-Source_Artifact_and_Release_References/
│   │   ├── portfolio-maturity-and-release-evidence-index.md
│   │   ├── primary-source-register.md
│   │   └── upstream-artifact-reuse-and-version-register.md
│   ├── 03-Acceptance_Claims_and_Freeze_Governance/
│   │   ├── freeze-change-control-register.md
│   │   ├── project-acceptance-and-evidence-standard.md
│   │   ├── project-specific-gate-and-source-matrix.md
│   │   └── public-claims-and-customer-evidence-policy.md
│   └── 04-Compute_Budget_and_Sandbox_Governance/
│       ├── local-sandbox-and-paid-compute-admission-policy.md
│       └── project-cost-and-compute-budget-register.md
├── 00-Shared_Standards_and_Templates/
│   ├── README.md
│   ├── acceptance-criteria-and-traceability-template.md
│   ├── api-and-event-contract-template.md
│   ├── architecture-decision-record-template.md
│   ├── artifact-reuse-lock-and-compatibility-template.md
│   ├── benchmark-comparability-and-statistical-uncertainty-template.md
│   ├── business-outcome-and-roi-template.md
│   ├── claim-evidence-scope-expiry-and-retraction-template.md
│   ├── cost-budget-and-resource-teardown-template.md
│   ├── customer-outcome-counterfactual-and-attribution-template.md
│   ├── customer-pilot-and-consent-template.md
│   ├── data-rights-and-license-register-template.md
│   ├── evaluation-dataset-and-benchmark-manifest-template.md
│   ├── evidence-level-and-independent-reproduction-rubric.md
│   ├── incident-and-rollback-runbook-template.md
│   ├── portfolio-branch-and-minimum-evidence-plan-template.md
│   ├── portfolio-maturity-and-claims-rubric.md
│   ├── prerequisite-map-template.md
│   ├── production-readiness-review-template.md
│   ├── project-charter-template.md
│   ├── project-review-scorecard.md
│   ├── project-specific-invariant-and-negative-test-template.md
│   ├── release-evidence-machine-readable-schema-template.md
│   ├── release-evidence-manifest-template.md
│   ├── resource-admission-and-live-vs-simulated-evidence-template.md
│   ├── safe-test-target-and-approval-boundary-template.md
│   ├── sbom-signing-and-provenance-evidence-template.md
│   ├── slo-and-error-budget-template.md
│   ├── test-plan-template.md
│   └── threat-model-template.md
├── Category 1 — Portfolio Foundations, Repository and Release Engineering/
│   ├── 00-Shipped_Projects_Portfolio-Overview/
│   │   ├── 01-scope-and-relationship-to-the-curriculum-trees.md
│   │   ├── 02-definition-of-shipped-and-quality-bar.md
│   │   ├── 03-tooling-hosting-and-free-tier-budget-register.md
│   │   ├── 04-honesty-ownership-and-attribution-standards.md
│   │   ├── 05-completion-gate.md
│   │   ├── 06-definition-of-done-and-evidence-maturity-levels.md
│   │   ├── 07-prerequisite-and-project-dependency-map.md
│   │   ├── 08-compute-budget-and-sandbox-safety-standard.md
│   │   ├── 09-evidence-levels-and-promotion-vetoes.md
│   │   ├── 10-prerequisite-admission-and-conditional-project-routes.md
│   │   ├── 11-local-first-paid-compute-and-real-customer-authorization.md
│   │   ├── Projects/
│   │   │   ├── 01-portfolio-monorepo-and-tracking-board-bootstrap.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── completion-gate.md
│   │   ├── learning-plan.md
│   │   └── practice-questions.md
│   ├── 01-Portfolio-Strategy-and-Project-Selection/
│   │   ├── 01-what-hiring-managers-and-customers-actually-look-for.md
│   │   ├── 02-depth-vs-breadth-in-a-project-portfolio.md
│   │   ├── 03-choosing-projects-that-prove-senior-level-skills.md
│   │   ├── 04-sizing-and-time-boxing-projects.md
│   │   ├── 05-using-real-data-and-real-users-where-possible.md
│   │   ├── 06-avoiding-tutorial-clones-and-toy-demos.md
│   │   ├── 07-sequencing-projects-for-compounding-reuse.md
│   │   ├── 08-portfolio-review-cadence-and-pruning.md
│   │   ├── 09-role-specific-minimum-portfolio-and-prioritization.md
│   │   ├── 10-reusing-components-without-double-counting-evidence.md
│   │   ├── 11-design-partner-feedback-and-real-user-validation.md
│   │   ├── 12-component-reuse-graph-and-evidence-ownership.md
│   │   ├── 13-role-specific-minimum-portfolio-and-capacity-stop-rules.md
│   │   ├── Projects/
│   │   │   ├── 01-skills-to-projects-coverage-matrix.md
│   │   │   ├── 02-project-backlog-with-scope-and-risk-ratings.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── completion-gate.md
│   │   └── practice-questions.md
│   ├── 02-Project-Template-and-Repository-Engineering/
│   │   ├── 01-standard-project-structure-and-naming.md
│   │   ├── 02-dependency-and-environment-management.md
│   │   ├── 03-configuration-secrets-and-safe-defaults.md
│   │   ├── 04-code-quality-linting-types-and-pre-commit.md
│   │   ├── 05-git-workflow-branching-and-meaningful-commits.md
│   │   ├── 06-monorepo-vs-multi-repo-for-a-portfolio.md
│   │   ├── 07-licensing-contribution-and-security-hygiene.md
│   │   ├── 08-synthetic-and-public-data-handling-rules.md
│   │   ├── 09-lockfiles-and-reproducible-builds.md
│   │   ├── 10-sbom-dependency-scanning-artifact-signing-and-provenance.md
│   │   ├── 11-data-model-and-code-rights-register.md
│   │   ├── 12-repository-secrets-scanning-and-release-evidence.md
│   │   ├── 13-clean-room-bootstrap-and-generated-code-review.md
│   │   ├── 14-provenance-verification-and-build-trust-boundaries.md
│   │   ├── 15-versioned-contracts-and-database-migration-compatibility.md
│   │   ├── Projects/
│   │   │   ├── 01-project-template-repository-with-ci-skeleton.md
│   │   │   ├── 02-reproducible-environment-and-makefile-kit.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── completion-gate.md
│   │   └── practice-questions.md
│   ├── 03-Shipping-Pipeline-Testing-CI-CD-and-Deployment-Playbook/
│   │   ├── 01-test-strategy-for-ml-and-ai-systems.md
│   │   ├── 02-ci-pipelines-and-quality-gates.md
│   │   ├── 03-containerizing-and-packaging-for-reproducibility.md
│   │   ├── 04-deployment-targets-and-free-tier-hosting-options.md
│   │   ├── 05-observability-and-basic-slos-for-portfolio-systems.md
│   │   ├── 06-cost-control-and-teardown-discipline.md
│   │   ├── 07-keeping-demos-alive-and-handling-link-rot.md
│   │   ├── 08-release-versioning-and-changelogs.md
│   │   ├── 09-load-test-fault-injection-and-recovery-drills.md
│   │   ├── 10-release-gates-canary-and-rollback-validation.md
│   │   ├── 11-versioned-evaluation-datasets-and-benchmark-manifests.md
│   │   ├── 12-budget-enforcement-and-automated-resource-teardown.md
│   │   ├── 13-release-manifest-schema-and-required-checks.md
│   │   ├── 14-matched-workload-acceptance-and-statistical-uncertainty.md
│   │   ├── 15-failure-recovery-and-resource-reconciliation-evidence.md
│   │   ├── Projects/
│   │   │   ├── 01-reusable-ci-cd-pipeline-with-test-and-eval-gates.md
│   │   │   ├── 02-one-command-deploy-to-a-free-or-low-cost-host.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── completion-gate.md
│   │   └── practice-questions.md
│   └── 04-Documentation-Demos-and-Case-Study-Writing/
│       ├── 01-readmes-that-sell-a-project-in-sixty-seconds.md
│       ├── 02-architecture-diagrams-and-decision-records.md
│       ├── 03-recording-short-effective-demo-videos.md
│       ├── 04-writing-evaluation-results-honestly.md
│       ├── 05-post-mortems-and-lessons-learned-sections.md
│       ├── 06-engineering-blog-posts-and-technical-write-ups.md
│       ├── 07-describing-your-role-and-decisions-clearly.md
│       ├── 08-benchmark-reproducibility-and-evidence-linked-claims.md
│       ├── 09-customer-consent-and-redacted-public-case-studies.md
│       ├── 10-claim-expiry-and-independent-reproduction-review.md
│       ├── 11-redaction-consent-and-public-evidence-retraction.md
│       ├── Projects/
│       │   ├── 01-readme-architecture-diagram-and-demo-video-kit.md
│       │   ├── 02-engineering-case-study-writing-sample.md
│       │   └── README.md
│       ├── README.md
│       ├── completion-gate.md
│       └── practice-questions.md
├── Category 2 — Backend, Distributed Systems and Data Platforms/
│   ├── 05-Project-Production-REST-API-Service/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-openapi-contract-auth-model-and-rate-limit-design.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   ├── schema-migration-and-rollback.md
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── api.py
│   │   │       ├── auth.py
│   │   │       ├── config.py
│   │   │       ├── contracts.py
│   │   │       ├── idempotency.py
│   │   │       ├── main.py
│   │   │       ├── migrations.py
│   │   │       ├── persistence.py
│   │   │       └── rate_limit.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_api.py
│   │   │   ├── test_auth.py
│   │   │   ├── test_contract_authorization_and_migration.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_persistence.py
│   │   │   ├── test_rate_limit.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 06-Project-Event-Driven-Order-Processing-System/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-saga-outbox-and-idempotency-design-with-failure-injection-results.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── crash-schedule.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── config.py
│   │   │       ├── events.py
│   │   │       ├── inbox.py
│   │   │       ├── invariants.py
│   │   │       ├── main.py
│   │   │       ├── orders.py
│   │   │       ├── outbox.py
│   │   │       ├── reconciliation.py
│   │   │       ├── saga.py
│   │   │       └── worker.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_crash_replay_business_invariants.py
│   │   │   ├── test_events.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_orders.py
│   │   │   ├── test_outbox.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_saga.py
│   │   │   ├── test_security.py
│   │   │   ├── test_unit.py
│   │   │   └── test_worker.py
│   │   └── uv.lock
│   └── 07-Project-Batch-and-Streaming-Data-Platform-with-Quality-Checks/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-data-contracts-lineage-and-quality-rule-catalog.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── late-event-backfill-fixtures.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── backfill.py
│       │       ├── config.py
│       │       ├── contracts.py
│       │       ├── ingest.py
│       │       ├── lineage.py
│       │       ├── main.py
│       │       ├── quality.py
│       │       ├── streaming.py
│       │       ├── transform.py
│       │       └── watermarks.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_ingest.py
│       │   ├── test_integration.py
│       │   ├── test_late_data_backfill_reconciliation.py
│       │   ├── test_lineage.py
│       │   ├── test_quality.py
│       │   ├── test_recovery.py
│       │   ├── test_security.py
│       │   ├── test_streaming.py
│       │   ├── test_transform.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 3 — Applied ML, Forecasting and Anomaly Engineering/
│   ├── 08-Project-Tabular-ML-System-with-Calibration-Explainability-and-Monitoring/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-model-card-calibration-and-fairness-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── calibrate.py
│   │   │       ├── config.py
│   │   │       ├── decision_policy.py
│   │   │       ├── explain.py
│   │   │       ├── features.py
│   │   │       ├── main.py
│   │   │       ├── monitor.py
│   │   │       ├── predict.py
│   │   │       ├── split_validation.py
│   │   │       └── train.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_calibrate.py
│   │   │   ├── test_explain.py
│   │   │   ├── test_features.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_leakage_calibration_and_slice_gate.py
│   │   │   ├── test_monitor.py
│   │   │   ├── test_predict.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_train.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 09-Project-Time-Series-Forecasting-Service-with-Backtesting/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-backtesting-protocol-and-forecast-monitoring-plan.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── asof_features.py
│   │   │       ├── backtest.py
│   │   │       ├── config.py
│   │   │       ├── features.py
│   │   │       ├── forecast.py
│   │   │       ├── intervals.py
│   │   │       ├── main.py
│   │   │       ├── monitor.py
│   │   │       ├── series.py
│   │   │       └── train.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_backtest.py
│   │   │   ├── test_features.py
│   │   │   ├── test_forecast.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_monitor.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_rolling_origin_and_revision_leakage.py
│   │   │   ├── test_security.py
│   │   │   ├── test_series.py
│   │   │   ├── test_train.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 12-Project-Anomaly-Detection-and-Alerting-Platform/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-alert-quality-thresholds-and-false-alarm-analysis.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── alerts.py
│       │       ├── config.py
│       │       ├── detector.py
│       │       ├── feedback.py
│       │       ├── incident_grouping.py
│       │       ├── label_reconciliation.py
│       │       ├── main.py
│       │       ├── signals.py
│       │       └── thresholds.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_alert_capacity_and_delay.py
│       │   ├── test_alerts.py
│       │   ├── test_detector.py
│       │   ├── test_feedback.py
│       │   ├── test_integration.py
│       │   ├── test_recovery.py
│       │   ├── test_security.py
│       │   ├── test_signals.py
│       │   ├── test_thresholds.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 4 — Search, Recommendation and Experimentation/
│   ├── 10-Project-Search-and-Ranking-System-Lexical-Dense-and-Reranker/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-relevance-judgments-and-offline-online-metric-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── config.py
│   │   │       ├── embeddings.py
│   │   │       ├── index.py
│   │   │       ├── index_lifecycle.py
│   │   │       ├── judgments.py
│   │   │       ├── lexical.py
│   │   │       ├── main.py
│   │   │       ├── rerank.py
│   │   │       └── search.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_embeddings.py
│   │   │   ├── test_index.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_lexical.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_rerank.py
│   │   │   ├── test_retrieval_ablation_and_deletion.py
│   │   │   ├── test_search.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 11-Project-Recommender-System-with-Offline-and-Online-Evaluation/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-candidate-generation-ranking-and-exposure-bias-analysis.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── candidates.py
│   │   │       ├── config.py
│   │   │       ├── evaluation.py
│   │   │       ├── experiment_assignment.py
│   │   │       ├── exposure.py
│   │   │       ├── features.py
│   │   │       ├── main.py
│   │   │       ├── ranking.py
│   │   │       └── serve.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_candidates.py
│   │   │   ├── test_evaluation.py
│   │   │   ├── test_exposure_bias_and_assignment.py
│   │   │   ├── test_features.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_ranking.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_serve.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 15-Project-Experimentation-and-Causal-Analytics-Platform/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-srm-checks-variance-reduction-and-causal-estimator-validation.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── analysis.py
│       │       ├── assignment.py
│       │       ├── assignment_audit.py
│       │       ├── config.py
│       │       ├── estimand.py
│       │       ├── estimators.py
│       │       ├── events.py
│       │       ├── main.py
│       │       └── reporting.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_analysis.py
│       │   ├── test_assignment.py
│       │   ├── test_estimators.py
│       │   ├── test_events.py
│       │   ├── test_integration.py
│       │   ├── test_recovery.py
│       │   ├── test_reporting.py
│       │   ├── test_security.py
│       │   ├── test_srm_and_estimand_validity.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 5 — Document, Speech and Multimodal AI/
│   ├── 13-Project-Document-AI-and-OCR-Extraction-Pipeline/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-field-level-accuracy-human-review-and-cost-per-document-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── document-format-and-vision-slice-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── config.py
│   │   │       ├── extraction.py
│   │   │       ├── ingest.py
│   │   │       ├── layout_validation.py
│   │   │       ├── main.py
│   │   │       ├── ocr.py
│   │   │       ├── review.py
│   │   │       ├── review_queue.py
│   │   │       ├── upload_safety.py
│   │   │       └── validation.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_extraction.py
│   │   │   ├── test_ingest.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_malformed_document_and_abstention.py
│   │   │   ├── test_ocr.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_review.py
│   │   │   ├── test_security.py
│   │   │   ├── test_unit.py
│   │   │   └── test_validation.py
│   │   └── uv.lock
│   └── 14-Project-Speech-and-Voice-Pipeline-with-Indic-Language-Support/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-asr-latency-accuracy-and-accent-robustness-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── language-accent-and-audio-consent-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── asr.py
│       │       ├── audio.py
│       │       ├── audio_consent.py
│       │       ├── config.py
│       │       ├── endpointing.py
│       │       ├── language.py
│       │       ├── main.py
│       │       ├── session_lifecycle.py
│       │       ├── streaming.py
│       │       └── tts.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_asr.py
│       │   ├── test_audio.py
│       │   ├── test_integration.py
│       │   ├── test_language.py
│       │   ├── test_recovery.py
│       │   ├── test_security.py
│       │   ├── test_streaming.py
│       │   ├── test_tts.py
│       │   ├── test_unit.py
│       │   └── test_voice_interrupt_and_consent.py
│       └── uv.lock
├── Category 6 — RAG, Knowledge Systems and Enterprise Retrieval/
│   ├── 16-Project-Enterprise-RAG-Assistant-with-Permissions-and-Evaluation/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-retrieval-quality-groundedness-and-access-control-test-results.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── authorize.py
│   │   │       ├── cache_invalidation.py
│   │   │       ├── chunk.py
│   │   │       ├── citation_validation.py
│   │   │       ├── citations.py
│   │   │       ├── config.py
│   │   │       ├── context_policy.py
│   │   │       ├── generate.py
│   │   │       ├── ingest.py
│   │   │       ├── main.py
│   │   │       └── retrieve.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_acl_revocation_and_grounding.py
│   │   │   ├── test_authorize.py
│   │   │   ├── test_chunk.py
│   │   │   ├── test_citations.py
│   │   │   ├── test_generate.py
│   │   │   ├── test_ingest.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_retrieve.py
│   │   │   ├── test_security.py
│   │   │   ├── test_tenant_isolation.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 22-Project-GraphRAG-and-Knowledge-Graph-Application/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-graph-rag-vs-plain-rag-comparison-and-kg-quality-audit.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── answer.py
│   │   │       ├── config.py
│   │   │       ├── edge_provenance.py
│   │   │       ├── entities.py
│   │   │       ├── graph.py
│   │   │       ├── graph_permissions.py
│   │   │       ├── main.py
│   │   │       ├── provenance.py
│   │   │       ├── relations.py
│   │   │       └── retrieval.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_answer.py
│   │   │   ├── test_entities.py
│   │   │   ├── test_graph.py
│   │   │   ├── test_graph_revocation_and_ablation.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_provenance.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_relations.py
│   │   │   ├── test_retrieval.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 34-Project-Enterprise-Knowledge-Engine-with-Hybrid-and-Graph-Retrieval/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-project-specific-technical-evidence-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── answers.py
│       │       ├── config.py
│       │       ├── connector_contracts.py
│       │       ├── connectors.py
│       │       ├── graph.py
│       │       ├── indexing.py
│       │       ├── main.py
│       │       ├── permissions.py
│       │       ├── provenance.py
│       │       ├── retrieval.py
│       │       ├── sync.py
│       │       └── tombstones.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_answers.py
│       │   ├── test_connector_replay_and_acl_deletion.py
│       │   ├── test_connectors.py
│       │   ├── test_graph.py
│       │   ├── test_indexing.py
│       │   ├── test_integration.py
│       │   ├── test_permissions.py
│       │   ├── test_recovery.py
│       │   ├── test_retrieval.py
│       │   ├── test_security.py
│       │   ├── test_sync.py
│       │   ├── test_tenant_isolation.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 7 — Language Model Training, Serving and ML Platforms/
│   ├── 17-Project-LLM-Fine-Tuning-and-Evaluation-Pipeline/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-fine-tune-vs-prompt-vs-rag-comparison-and-regression-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── configs/
│   │   │   ├── resource-budget.yaml
│   │   │   └── training-or-serving.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── adapter_registry.py
│   │   │       ├── adapters.py
│   │   │       ├── config.py
│   │   │       ├── contamination_checks.py
│   │   │       ├── dataset.py
│   │   │       ├── evaluate.py
│   │   │       ├── export.py
│   │   │       ├── main.py
│   │   │       ├── tokenize.py
│   │   │       └── train.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_adapter_rollback_and_holdout.py
│   │   │   ├── test_adapters.py
│   │   │   ├── test_dataset.py
│   │   │   ├── test_evaluate.py
│   │   │   ├── test_export.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_tokenize.py
│   │   │   ├── test_train.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 18-Project-LLM-Serving-and-Inference-Optimization-Benchmark/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-latency-throughput-quality-and-cost-per-token-benchmark-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── hardware-manifest.yaml
│   │   │   ├── load-matrix.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── benchmark.py
│   │   │       ├── config.py
│   │   │       ├── goodput.py
│   │   │       ├── load_profile.py
│   │   │       ├── main.py
│   │   │       ├── quality_gate.py
│   │   │       ├── quantization.py
│   │   │       ├── reporting.py
│   │   │       ├── server.py
│   │   │       └── workload.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_benchmark.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_matched_load_and_oom_recovery.py
│   │   │   ├── test_quantization.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_reporting.py
│   │   │   ├── test_security.py
│   │   │   ├── test_server.py
│   │   │   ├── test_unit.py
│   │   │   └── test_workload.py
│   │   └── uv.lock
│   ├── 23-Project-ML-Platform-Feature-Store-Registry-and-Model-CI-CD/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-training-serving-skew-tests-and-canary-rollout-results.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── config.py
│   │   │       ├── deploy.py
│   │   │       ├── feature_contract.py
│   │   │       ├── features.py
│   │   │       ├── main.py
│   │   │       ├── monitor.py
│   │   │       ├── promotion.py
│   │   │       ├── promotion_policy.py
│   │   │       ├── registry.py
│   │   │       └── train.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_deploy.py
│   │   │   ├── test_features.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_monitor.py
│   │   │   ├── test_point_in_time_and_promotion_rollback.py
│   │   │   ├── test_promotion.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_registry.py
│   │   │   ├── test_security.py
│   │   │   ├── test_train.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 32-Project-Small-Language-Model-from-Scratch-Pretraining-and-Serving/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-project-specific-technical-evidence-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── configs/
│   │   │   ├── resource-budget.yaml
│   │   │   ├── tiny-cpu-baseline.yaml
│   │   │   └── training-or-serving.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── compute-budget-and-run-manifest.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── checkpoint.py
│   │   │       ├── compute_estimator.py
│   │   │       ├── config.py
│   │   │       ├── contamination_checks.py
│   │   │       ├── corpus.py
│   │   │       ├── generate.py
│   │   │       ├── main.py
│   │   │       ├── serve.py
│   │   │       ├── tokenizer.py
│   │   │       ├── train.py
│   │   │       ├── training_manifest.py
│   │   │       └── transformer.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_causal_mask.py
│   │   │   ├── test_checkpoint.py
│   │   │   ├── test_checkpoint_resume.py
│   │   │   ├── test_corpus.py
│   │   │   ├── test_generate.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_resume_and_token_budget.py
│   │   │   ├── test_security.py
│   │   │   ├── test_serve.py
│   │   │   ├── test_tokenizer.py
│   │   │   ├── test_train.py
│   │   │   ├── test_transformer.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 33-Project-Specialized-Model-Training-and-Lifecycle-Platform/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-project-specific-technical-evidence-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── configs/
│   │   │   ├── local-training-job-contract.yaml
│   │   │   ├── resource-budget.yaml
│   │   │   └── training-or-serving.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── compute-budget-and-run-manifest.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── manifests/
│   │   │   │   ├── README.md
│   │   │   │   ├── deployment.yaml
│   │   │   │   └── service.yaml
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── artifact_integrity.py
│   │   │       ├── config.py
│   │   │       ├── dataset_registry.py
│   │   │       ├── deploy.py
│   │   │       ├── evaluation.py
│   │   │       ├── feedback.py
│   │   │       ├── job_reconciler.py
│   │   │       ├── job_scheduler.py
│   │   │       ├── main.py
│   │   │       ├── model_registry.py
│   │   │       ├── promotion_policy.py
│   │   │       └── trainers.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_dataset_registry.py
│   │   │   ├── test_deploy.py
│   │   │   ├── test_evaluation.py
│   │   │   ├── test_feedback.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_job_recovery_and_registry_integrity.py
│   │   │   ├── test_job_scheduler.py
│   │   │   ├── test_model_registry.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_trainers.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 36-Project-Advanced-GPU-Inference-Engineering-and-Benchmarking/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-project-specific-technical-evidence-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── configs/
│       │   ├── hardware-qualified-benchmark.yaml
│       │   ├── resource-budget.yaml
│       │   └── training-or-serving.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── compute-budget-and-run-manifest.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── hardware-manifest.yaml
│       │   ├── load-matrix.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── benchmark.py
│       │       ├── config.py
│       │       ├── gpu_metrics.py
│       │       ├── main.py
│       │       ├── memory_profile.py
│       │       ├── optimization.py
│       │       ├── profile_attribution.py
│       │       ├── quality_constraints.py
│       │       ├── serving.py
│       │       ├── trial_statistics.py
│       │       └── workloads.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_benchmark.py
│       │   ├── test_gpu_measurement_and_quality_gate.py
│       │   ├── test_gpu_metrics.py
│       │   ├── test_integration.py
│       │   ├── test_memory_profile.py
│       │   ├── test_optimization.py
│       │   ├── test_recovery.py
│       │   ├── test_security.py
│       │   ├── test_serving.py
│       │   ├── test_unit.py
│       │   └── test_workloads.py
│       └── uv.lock
├── Category 8 — Agentic Systems, AI Security and Governed Operations/
│   ├── 19-Project-Agentic-Workflow-System-with-Durable-Execution-and-Human-Approval/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-tool-permissions-sandboxing-and-trajectory-evaluation-results.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── policies/
│   │   │   ├── README.md
│   │   │   ├── approval-contract.yaml
│   │   │   ├── approval-policy.yaml
│   │   │   └── tool-allowlist.yaml
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── approval.py
│   │   │       ├── approval_binding.py
│   │   │       ├── config.py
│   │   │       ├── execution_budget.py
│   │   │       ├── main.py
│   │   │       ├── policy.py
│   │   │       ├── recovery.py
│   │   │       ├── state.py
│   │   │       ├── tool_reconciliation.py
│   │   │       ├── tools.py
│   │   │       └── workflow.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_approval.py
│   │   │   ├── test_approval_replay_and_kill_switch.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_policy.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_state.py
│   │   │   ├── test_tools.py
│   │   │   ├── test_unit.py
│   │   │   └── test_workflow.py
│   │   └── uv.lock
│   ├── 26-Project-AI-Security-and-Red-Team-Lab-for-an-LLM-Application/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-threat-model-attack-results-and-mitigation-effectiveness.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── policies/
│   │   │   ├── README.md
│   │   │   ├── approval-policy.yaml
│   │   │   ├── authorized-lab-scope-and-denied-action-matrix.yaml
│   │   │   └── tool-allowlist.yaml
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── attack_fixture_catalog.py
│   │   │       ├── attacks.py
│   │   │       ├── config.py
│   │   │       ├── defenses.py
│   │   │       ├── main.py
│   │   │       ├── policy.py
│   │   │       ├── reporting.py
│   │   │       ├── security_controls.py
│   │   │       └── threat_model.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_attacks.py
│   │   │   ├── test_authorization_and_prompt_injection_controls.py
│   │   │   ├── test_defenses.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_policy.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_reporting.py
│   │   │   ├── test_security.py
│   │   │   ├── test_threat_model.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 35-Project-Governed-Autonomous-Data-Platform-Operations/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-project-specific-technical-evidence-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── policies/
│   │   │   ├── README.md
│   │   │   ├── approval-policy.yaml
│   │   │   ├── remediation-allowlist-and-blast-radius.yaml
│   │   │   └── tool-allowlist.yaml
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── action_reconciler.py
│   │   │       ├── anomaly.py
│   │   │       ├── approvals.py
│   │   │       ├── blast_radius_policy.py
│   │   │       ├── config.py
│   │   │       ├── incident.py
│   │   │       ├── main.py
│   │   │       ├── preconditions.py
│   │   │       ├── remediation.py
│   │   │       ├── runbooks.py
│   │   │       ├── telemetry.py
│   │   │       └── triage.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_anomaly.py
│   │   │   ├── test_approvals.py
│   │   │   ├── test_incident.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_remediation.py
│   │   │   ├── test_remediation_authority_and_rollback.py
│   │   │   ├── test_runbooks.py
│   │   │   ├── test_security.py
│   │   │   ├── test_telemetry.py
│   │   │   ├── test_triage.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 37-Project-Enterprise-Agent-Platform-Control-Plane-and-Fleet-Operations/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-project-specific-technical-evidence-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── manifests/
│       │   │   ├── README.md
│       │   │   ├── deployment.yaml
│       │   │   └── service.yaml
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── policies/
│       │   ├── README.md
│       │   ├── approval-policy.yaml
│       │   ├── fleet-isolation-and-credential-revocation.yaml
│       │   └── tool-allowlist.yaml
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── audit.py
│       │       ├── config.py
│       │       ├── control_plane.py
│       │       ├── credential_revocation.py
│       │       ├── fleet_reconciler.py
│       │       ├── identity.py
│       │       ├── main.py
│       │       ├── policy.py
│       │       ├── protocol_adapters.py
│       │       ├── registry.py
│       │       ├── runtime.py
│       │       └── scheduler.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_audit.py
│       │   ├── test_control_plane.py
│       │   ├── test_fleet_convergence_and_revocation.py
│       │   ├── test_identity.py
│       │   ├── test_integration.py
│       │   ├── test_policy.py
│       │   ├── test_recovery.py
│       │   ├── test_registry.py
│       │   ├── test_runtime.py
│       │   ├── test_scheduler.py
│       │   ├── test_security.py
│       │   ├── test_tenant_isolation.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 9 — AI Gateway, FinOps, Cloud and Platform Operations/
│   ├── 20-Project-LLM-Gateway-with-Routing-Caching-and-Cost-Metering/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-routing-policy-failover-and-savings-analysis.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── adapters.py
│   │   │       ├── budget_reservation.py
│   │   │       ├── cache.py
│   │   │       ├── config.py
│   │   │       ├── gateway.py
│   │   │       ├── main.py
│   │   │       ├── metering.py
│   │   │       ├── policy.py
│   │   │       ├── routing.py
│   │   │       ├── stream_recovery.py
│   │   │       └── usage_ledger.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_adapters.py
│   │   │   ├── test_cache.py
│   │   │   ├── test_concurrent_budget_and_usage_reconciliation.py
│   │   │   ├── test_gateway.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_metering.py
│   │   │   ├── test_policy.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_routing.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 21-Project-Evaluation-Harness-and-Production-Quality-Monitor/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-judge-calibration-drift-detection-and-alert-design.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── alerts.py
│   │   │       ├── config.py
│   │   │       ├── datasets.py
│   │   │       ├── graders.py
│   │   │       ├── holdout_registry.py
│   │   │       ├── judge_calibration.py
│   │   │       ├── main.py
│   │   │       ├── redaction.py
│   │   │       └── regression.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_alerts.py
│   │   │   ├── test_datasets.py
│   │   │   ├── test_graders.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_judge_bias_and_release_veto.py
│   │   │   ├── test_judge_calibration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_regression.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 24-Project-Kubernetes-GitOps-AI-Stack-with-Observability-and-SLOs/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-slo-definitions-alert-rules-and-game-day-report.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── gitops-manifest-and-policy-layout.md
│   │   │   ├── manifests/
│   │   │   │   ├── README.md
│   │   │   │   ├── deployment.yaml
│   │   │   │   └── service.yaml
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── config.py
│   │   │       ├── health.py
│   │   │       ├── main.py
│   │   │       ├── recovery_checks.py
│   │   │       ├── release_policy.py
│   │   │       ├── slo_checks.py
│   │   │       ├── telemetry.py
│   │   │       └── workload.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_gitops_drift_restore_and_policy.py
│   │   │   ├── test_health.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_slo_checks.py
│   │   │   ├── test_telemetry.py
│   │   │   ├── test_unit.py
│   │   │   └── test_workload.py
│   │   └── uv.lock
│   ├── 25-Project-Multi-Cloud-AI-Application-with-IaC-and-Cost-Dashboard/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-bedrock-vertex-azure-comparison-and-portability-findings.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── manifests/
│   │   │   │   ├── README.md
│   │   │   │   ├── deployment.yaml
│   │   │   │   └── service.yaml
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── provider-region-capability-and-teardown-matrix.md
│   │   │   ├── rollback.sh
│   │   │   ├── teardown.sh
│   │   │   └── terraform/
│   │   │       ├── README.md
│   │   │       ├── main.tf
│   │   │       ├── outputs.tf
│   │   │       └── variables.tf
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── application.py
│   │   │       ├── billing_export.py
│   │   │       ├── config.py
│   │   │       ├── cost_report.py
│   │   │       ├── main.py
│   │   │       ├── provider_adapters.py
│   │   │       ├── provider_capabilities.py
│   │   │       ├── resource_inventory.py
│   │   │       └── telemetry.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_application.py
│   │   │   ├── test_cost_report.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_provider_adapters.py
│   │   │   ├── test_provider_contract_and_teardown.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_telemetry.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   └── 38-Project-AI-FinOps-Platform-and-Quality-Adjusted-Cost-Optimization/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-project-specific-technical-evidence-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── invoice-reconciliation-fixture-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── frontend/
│       │   ├── README.md
│       │   ├── index.html
│       │   ├── package-lock.json
│       │   ├── package.json
│       │   ├── src/
│       │   │   ├── App.tsx
│       │   │   ├── api.ts
│       │   │   └── main.tsx
│       │   ├── tests/
│       │   │   ├── accessibility_and_recovery.spec.ts
│       │   │   └── workflow.spec.ts
│       │   └── tsconfig.json
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── allocation.py
│       │       ├── budgets.py
│       │       ├── config.py
│       │       ├── dashboard.py
│       │       ├── focus_mapping.py
│       │       ├── ledger.py
│       │       ├── main.py
│       │       ├── price_catalog.py
│       │       ├── reservation_settlement.py
│       │       ├── routing.py
│       │       ├── savings.py
│       │       └── usage_ingest.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_allocation.py
│       │   ├── test_budget_enforcement.py
│       │   ├── test_budgets.py
│       │   ├── test_dashboard.py
│       │   ├── test_integration.py
│       │   ├── test_invoice_credit_and_concurrent_budget.py
│       │   ├── test_invoice_reconciliation.py
│       │   ├── test_ledger.py
│       │   ├── test_recovery.py
│       │   ├── test_routing.py
│       │   ├── test_savings.py
│       │   ├── test_security.py
│       │   ├── test_tenant_isolation.py
│       │   ├── test_unit.py
│       │   └── test_usage_ingest.py
│       └── uv.lock
├── Category 10 — Customer Solutions and Full Stack AI Products/
│   ├── 27-Project-Customer-Solution-Package-POC-ROI-Model-and-Demo/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-discovery-notes-roi-model-and-executive-readout.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── frontend/
│   │   │   ├── README.md
│   │   │   ├── index.html
│   │   │   ├── package-lock.json
│   │   │   ├── package.json
│   │   │   ├── src/
│   │   │   │   ├── App.tsx
│   │   │   │   ├── api.ts
│   │   │   │   └── main.tsx
│   │   │   ├── tests/
│   │   │   │   ├── accessibility_and_recovery.spec.ts
│   │   │   │   └── workflow.spec.ts
│   │   │   └── tsconfig.json
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── acceptance_contract.py
│   │   │       ├── config.py
│   │   │       ├── demo.py
│   │   │       ├── estimate.py
│   │   │       ├── evidence.py
│   │   │       ├── main.py
│   │   │       ├── roi.py
│   │   │       ├── roi_model.py
│   │   │       └── scenario.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_demo.py
│   │   │   ├── test_estimate.py
│   │   │   ├── test_evidence.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_poc_acceptance_and_roi_reconciliation.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_roi.py
│   │   │   ├── test_scenario.py
│   │   │   ├── test_security.py
│   │   │   └── test_unit.py
│   │   └── uv.lock
│   ├── 28-Project-Integrated-Flagship-AI-Product-End-to-End/
│   │   ├── .env.example
│   │   ├── .github/
│   │   │   └── workflows/
│   │   │       ├── ci.yml
│   │   │       └── release.yml
│   │   ├── .gitignore
│   │   ├── 01-problem-users-and-success-criteria.md
│   │   ├── 02-architecture-and-design-decisions.md
│   │   ├── 03-build-log-and-milestones.md
│   │   ├── 04-testing-and-evaluation-report.md
│   │   ├── 05-deployment-and-operations-guide.md
│   │   ├── 06-cost-risks-and-limitations.md
│   │   ├── 07-postmortem-and-lessons-learned.md
│   │   ├── 08-product-strategy-unit-economics-and-go-to-market-note.md
│   │   ├── 09-prerequisites-and-reusable-components.md
│   │   ├── 10-implementation-requirements-and-interface-contracts.md
│   │   ├── 11-project-acceptance-tests-and-completion-gate.md
│   │   ├── 12-security-privacy-data-rights-and-threat-model.md
│   │   ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│   │   ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│   │   ├── 15-user-feedback-and-outcome-validation.md
│   │   ├── 16-load-failure-recovery-and-rollback-evidence.md
│   │   ├── 17-project-specific-invariants-and-negative-test-matrix.md
│   │   ├── 18-baseline-workload-metric-and-evidence-contract.md
│   │   ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│   │   ├── 20-release-maturity-claim-and-independent-replay-check.md
│   │   ├── Dockerfile
│   │   ├── Makefile
│   │   ├── README.md
│   │   ├── compose.yaml
│   │   ├── data/
│   │   │   ├── README.md
│   │   │   ├── fixtures/
│   │   │   │   └── README.md
│   │   │   └── rights-and-lineage.md
│   │   ├── evals/
│   │   │   ├── README.md
│   │   │   ├── acceptance-thresholds.yaml
│   │   │   ├── baseline-config.yaml
│   │   │   ├── benchmark-config.yaml
│   │   │   ├── dataset-manifest.yaml
│   │   │   ├── metrics.py
│   │   │   ├── results/
│   │   │   │   └── README.md
│   │   │   ├── run_evaluation.py
│   │   │   └── workload-manifest.yaml
│   │   ├── evidence/
│   │   │   ├── README.md
│   │   │   ├── benchmark-results/
│   │   │   │   └── README.md
│   │   │   ├── claim-evidence-register.md
│   │   │   ├── cost-report.md
│   │   │   ├── customer-feedback-redacted.md
│   │   │   ├── provenance/
│   │   │   │   └── README.md
│   │   │   ├── recovery-and-teardown-reconciliation.md
│   │   │   ├── release-manifest.json
│   │   │   ├── sbom.json
│   │   │   └── verification-summary.md
│   │   ├── frontend/
│   │   │   ├── README.md
│   │   │   ├── index.html
│   │   │   ├── package-lock.json
│   │   │   ├── package.json
│   │   │   ├── src/
│   │   │   │   ├── App.tsx
│   │   │   │   ├── api.ts
│   │   │   │   └── main.tsx
│   │   │   ├── tests/
│   │   │   │   ├── accessibility_and_recovery.spec.ts
│   │   │   │   └── workflow.spec.ts
│   │   │   └── tsconfig.json
│   │   ├── infra/
│   │   │   ├── README.md
│   │   │   ├── deploy.sh
│   │   │   ├── observability/
│   │   │   │   ├── README.md
│   │   │   │   ├── alerts.yaml
│   │   │   │   └── slo.yaml
│   │   │   ├── rollback.sh
│   │   │   └── teardown.sh
│   │   ├── pyproject.toml
│   │   ├── scripts/
│   │   │   ├── bootstrap.sh
│   │   │   ├── fault_injection.py
│   │   │   ├── load_test.py
│   │   │   ├── smoke_test.sh
│   │   │   └── verify_release.py
│   │   ├── src/
│   │   │   ├── README.md
│   │   │   └── portfolio_app/
│   │   │       ├── __init__.py
│   │   │       ├── analytics.py
│   │   │       ├── api.py
│   │   │       ├── billing.py
│   │   │       ├── config.py
│   │   │       ├── main.py
│   │   │       ├── outcome_events.py
│   │   │       ├── product.py
│   │   │       ├── release_bundle.py
│   │   │       └── workflow.py
│   │   ├── tests/
│   │   │   ├── README.md
│   │   │   ├── conftest.py
│   │   │   ├── test_acceptance.py
│   │   │   ├── test_analytics.py
│   │   │   ├── test_api.py
│   │   │   ├── test_billing.py
│   │   │   ├── test_flagship_end_to_end_release.py
│   │   │   ├── test_integration.py
│   │   │   ├── test_product.py
│   │   │   ├── test_recovery.py
│   │   │   ├── test_security.py
│   │   │   ├── test_unit.py
│   │   │   └── test_workflow.py
│   │   └── uv.lock
│   └── 31-Project-Multi-Tenant-Full-Stack-AI-SaaS/
│       ├── .env.example
│       ├── .github/
│       │   └── workflows/
│       │       ├── ci.yml
│       │       └── release.yml
│       ├── .gitignore
│       ├── 01-problem-users-and-success-criteria.md
│       ├── 02-architecture-and-design-decisions.md
│       ├── 03-build-log-and-milestones.md
│       ├── 04-testing-and-evaluation-report.md
│       ├── 05-deployment-and-operations-guide.md
│       ├── 06-cost-risks-and-limitations.md
│       ├── 07-postmortem-and-lessons-learned.md
│       ├── 08-project-specific-technical-evidence-report.md
│       ├── 09-prerequisites-and-reusable-components.md
│       ├── 10-implementation-requirements-and-interface-contracts.md
│       ├── 11-project-acceptance-tests-and-completion-gate.md
│       ├── 12-security-privacy-data-rights-and-threat-model.md
│       ├── 13-reproducibility-compute-budget-and-teardown-plan.md
│       ├── 14-release-evidence-and-portfolio-maturity-assessment.md
│       ├── 15-user-feedback-and-outcome-validation.md
│       ├── 16-load-failure-recovery-and-rollback-evidence.md
│       ├── 17-project-specific-invariants-and-negative-test-matrix.md
│       ├── 18-baseline-workload-metric-and-evidence-contract.md
│       ├── 19-upstream-artifact-reuse-and-version-compatibility.md
│       ├── 20-release-maturity-claim-and-independent-replay-check.md
│       ├── Dockerfile
│       ├── Makefile
│       ├── README.md
│       ├── compose.yaml
│       ├── data/
│       │   ├── README.md
│       │   ├── fixtures/
│       │   │   └── README.md
│       │   └── rights-and-lineage.md
│       ├── evals/
│       │   ├── README.md
│       │   ├── acceptance-thresholds.yaml
│       │   ├── baseline-config.yaml
│       │   ├── benchmark-config.yaml
│       │   ├── dataset-manifest.yaml
│       │   ├── metrics.py
│       │   ├── results/
│       │   │   └── README.md
│       │   ├── run_evaluation.py
│       │   └── workload-manifest.yaml
│       ├── evidence/
│       │   ├── README.md
│       │   ├── benchmark-results/
│       │   │   └── README.md
│       │   ├── claim-evidence-register.md
│       │   ├── cost-report.md
│       │   ├── customer-feedback-redacted.md
│       │   ├── provenance/
│       │   │   └── README.md
│       │   ├── recovery-and-teardown-reconciliation.md
│       │   ├── release-manifest.json
│       │   ├── sbom.json
│       │   └── verification-summary.md
│       ├── frontend/
│       │   ├── README.md
│       │   ├── index.html
│       │   ├── package-lock.json
│       │   ├── package.json
│       │   ├── src/
│       │   │   ├── App.tsx
│       │   │   ├── api.ts
│       │   │   ├── entitlements.ts
│       │   │   ├── main.tsx
│       │   │   └── streamRecovery.ts
│       │   ├── tests/
│       │   │   ├── accessibility_and_recovery.spec.ts
│       │   │   └── workflow.spec.ts
│       │   └── tsconfig.json
│       ├── infra/
│       │   ├── README.md
│       │   ├── deploy.sh
│       │   ├── observability/
│       │   │   ├── README.md
│       │   │   ├── alerts.yaml
│       │   │   └── slo.yaml
│       │   ├── rollback.sh
│       │   └── teardown.sh
│       ├── pyproject.toml
│       ├── scripts/
│       │   ├── bootstrap.sh
│       │   ├── fault_injection.py
│       │   ├── load_test.py
│       │   ├── smoke_test.sh
│       │   └── verify_release.py
│       ├── src/
│       │   ├── README.md
│       │   └── portfolio_app/
│       │       ├── __init__.py
│       │       ├── api.py
│       │       ├── audit.py
│       │       ├── billing.py
│       │       ├── config.py
│       │       ├── conversations.py
│       │       ├── entitlements.py
│       │       ├── identity.py
│       │       ├── main.py
│       │       ├── tenant_lifecycle.py
│       │       ├── tenants.py
│       │       └── webhooks.py
│       ├── tests/
│       │   ├── README.md
│       │   ├── conftest.py
│       │   ├── test_acceptance.py
│       │   ├── test_api.py
│       │   ├── test_audit.py
│       │   ├── test_billing.py
│       │   ├── test_billing_replay_and_tenant_offboarding.py
│       │   ├── test_conversations.py
│       │   ├── test_identity.py
│       │   ├── test_integration.py
│       │   ├── test_recovery.py
│       │   ├── test_security.py
│       │   ├── test_tenant_isolation.py
│       │   ├── test_tenants.py
│       │   └── test_unit.py
│       └── uv.lock
├── Category 11 — Portfolio Publishing and Integrated Capstones/
│   ├── 29-Portfolio-Publishing-Storytelling-and-Interview-Use/
│   │   ├── 01-publishing-a-portfolio-site-and-github-profile.md
│   │   ├── 02-turning-each-project-into-star-and-system-design-stories.md
│   │   ├── 03-presenting-trade-offs-failures-and-what-you-would-redo.md
│   │   ├── 04-demo-ready-checklist-for-live-interviews-and-customer-calls.md
│   │   ├── 05-open-source-contribution-and-community-proof.md
│   │   ├── 06-maintaining-projects-after-launch.md
│   │   ├── 07-mapping-projects-to-roles-engineer-architect-and-solution-engineer.md
│   │   ├── 08-portfolio-maturity-labels-and-evidence-verification.md
│   │   ├── 09-interview-live-debugging-and-architecture-defense.md
│   │   ├── 10-public-demo-privacy-and-ongoing-cost-review.md
│   │   ├── 11-public-claim-evidence-ledger-and-demo-expiry.md
│   │   ├── 12-independent-replay-and-failed-test-defense.md
│   │   ├── Projects/
│   │   │   ├── 01-portfolio-website-and-project-index.md
│   │   │   ├── 02-project-to-interview-story-bank.md
│   │   │   ├── 03-reproducibility-audit-by-an-outside-reviewer.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── completion-gate.md
│   │   └── practice-questions.md
│   └── 30-Shipped-Projects-Portfolio-Capstones/
│       ├── 01-portfolio-coverage-review-against-the-curriculum.md
│       ├── 02-end-to-end-reproducibility-and-cost-audit.md
│       ├── 03-peer-or-mentor-portfolio-review-and-response.md
│       ├── 04-portfolio-final-presentation-and-recorded-walkthrough.md
│       ├── 05-shipped-portfolio-readiness-assessment.md
│       ├── 06-independent-clean-room-reproduction-and-supply-chain-audit.md
│       ├── 07-integrated-ai-infrastructure-and-finops-product-validation.md
│       ├── 08-specialized-language-model-and-training-platform-review.md
│       ├── 09-enterprise-agent-and-knowledge-platform-security-and-recovery-drill.md
│       ├── 10-design-partner-pilot-and-commercial-evidence-review.md
│       ├── 11-branch-specific-capstone-admission-and-reuse-review.md
│       ├── 12-final-evidence-level-and-release-veto-assessment.md
│       ├── 13-independent-reproduction-and-architecture-defense.md
│       └── README.md
├── README.md
└── Shipped_Projects_Portfolio.md
```
