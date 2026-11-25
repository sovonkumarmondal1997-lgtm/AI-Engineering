# DevOps — Project Tree

```text
04-DevOps/
├── DevOps.md
└── Stage 2E — Production DevOps & Platform Engineering/
    ├── 00-Stage-2E-Overview/
    │   ├── Projects/
    │   │   ├── 01-production-readiness-baseline.md
    │   │   └── README.md
    │   ├── free-tier-cloud-account-and-cost-safety.md
    │   ├── lab-environment-setup.md
    │   ├── local-lab-kind-minikube-and-localstack.md
    │   ├── prerequisites-and-exit-criteria.md
    │   └── production-devops-tooling-map.md
    ├── 01-Container-Image-Engineering-and-Registry-Hygiene/
    │   ├── 01-multi-stage-builds-and-layer-optimization.md
    │   ├── 02-minimal-and-distroless-base-images.md
    │   ├── 03-reproducible-and-deterministic-image-builds.md
    │   ├── 04-build-caching-buildkit-and-build-performance.md
    │   ├── 05-image-tagging-versioning-and-immutability.md
    │   ├── 06-container-registries-mirrors-and-pull-through-caches.md
    │   ├── 07-registry-retention-garbage-collection-and-access-control.md
    │   ├── 08-non-root-containers-and-runtime-defaults.md
    │   ├── PROMPT-Container-Image-Engineering-and-Registry-Hygiene.md
    │   ├── Projects/
    │   │   ├── 01-hardened-optimized-image-pipeline-for-data-services.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 02-CI-CD-Pipeline-Engineering/
    │   ├── 01-ci-cd-architecture-and-pipeline-design-principles.md
    │   ├── 02-github-actions-workflows-runners-and-reusable-workflows.md
    │   ├── 03-gitlab-ci-stages-jobs-and-templates.md
    │   ├── 04-build-caching-parallelism-and-pipeline-speed.md
    │   ├── 05-monorepo-and-path-based-pipelines.md
    │   ├── 06-test-stages-quality-gates-and-flaky-test-management.md
    │   ├── 07-artifact-repositories-and-package-publishing.md
    │   ├── 08-semantic-versioning-changelogs-and-release-automation.md
    │   ├── 09-environment-promotion-approvals-and-protected-branches.md
    │   ├── 10-self-hosted-runners-scaling-and-security.md
    │   ├── 11-pipeline-observability-and-dora-delivery-metrics.md
    │   ├── PROMPT-CI-CD-Pipeline-Engineering.md
    │   ├── Projects/
    │   │   ├── 01-multi-stage-ci-cd-pipeline-for-data-and-ml-service.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 03-Production-Kubernetes-Operations/
    │   ├── 01-production-cluster-architecture-and-control-plane.md
    │   ├── 02-namespaces-resource-quotas-and-limit-ranges.md
    │   ├── 03-probes-health-checks-and-workload-recovery.md
    │   ├── 04-deployments-statefulsets-jobs-and-cronjobs-in-production.md
    │   ├── 05-pod-disruption-budgets-and-graceful-shutdown.md
    │   ├── 06-horizontal-and-vertical-autoscaling.md
    │   ├── 07-node-pools-taints-affinity-and-workload-placement.md
    │   ├── 08-cluster-upgrades-and-version-compatibility.md
    │   ├── 09-kubernetes-rbac-and-pod-security-standards.md
    │   ├── 10-etcd-health-backup-and-control-plane-troubleshooting.md
    │   ├── 11-production-cluster-troubleshooting.md
    │   ├── PROMPT-Production-Kubernetes-Operations.md
    │   ├── Projects/
    │   │   ├── 01-resilient-data-pipeline-on-kubernetes.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 04-Kubernetes-Networking-Ingress-and-Service-Mesh/
    │   ├── 01-kubernetes-networking-model-cni-and-pod-networking.md
    │   ├── 02-services-kube-proxy-and-cluster-dns.md
    │   ├── 03-ingress-controllers-and-gateway-api.md
    │   ├── 04-load-balancers-and-external-traffic-management.md
    │   ├── 05-network-policies-and-zero-trust-segmentation.md
    │   ├── 06-tls-termination-and-certificate-lifecycle-with-cert-manager.md
    │   ├── 07-service-mesh-fundamentals-istio-and-linkerd.md
    │   ├── 08-mtls-traffic-shifting-retries-and-circuit-breaking.md
    │   ├── 09-ebpf-networking-and-cilium-overview.md
    │   ├── 10-network-troubleshooting-dns-latency-and-packet-loss.md
    │   ├── PROMPT-Kubernetes-Networking-Ingress-and-Service-Mesh.md
    │   ├── Projects/
    │   │   ├── 01-secure-ingress-and-mtls-for-data-and-ml-apis.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 05-Kubernetes-Storage-and-Stateful-Data-Workloads/
    │   ├── 01-volumes-persistentvolumes-and-persistentvolumeclaims.md
    │   ├── 02-storageclasses-dynamic-provisioning-and-csi-drivers.md
    │   ├── 03-volume-snapshots-cloning-and-expansion.md
    │   ├── 04-statefulset-storage-patterns-and-stable-identity.md
    │   ├── 05-running-databases-and-brokers-with-operators.md
    │   ├── 06-storage-performance-iops-throughput-and-latency.md
    │   ├── 07-data-locality-zonal-failure-and-volume-affinity.md
    │   ├── 08-storage-troubleshooting-and-orphaned-volumes.md
    │   ├── PROMPT-Kubernetes-Storage-and-Stateful-Data-Workloads.md
    │   ├── Projects/
    │   │   ├── 01-stateful-data-platform-with-snapshots-and-recovery.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 06-Helm-Kustomize-and-Kubernetes-Packaging/
    │   ├── 01-kubernetes-manifest-management-and-the-templating-problem.md
    │   ├── 02-helm-charts-values-and-templates.md
    │   ├── 03-helm-hooks-dependencies-and-subcharts.md
    │   ├── 04-helm-chart-testing-linting-and-versioning.md
    │   ├── 05-kustomize-bases-overlays-and-patches.md
    │   ├── 06-choosing-helm-vs-kustomize-and-combining-them.md
    │   ├── 07-chart-repositories-oci-registries-and-signing.md
    │   ├── 08-operators-crds-and-custom-controllers-overview.md
    │   ├── PROMPT-Helm-Kustomize-and-Kubernetes-Packaging.md
    │   ├── Projects/
    │   │   ├── 01-reusable-chart-and-overlays-for-multi-environment-delivery.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 07-Advanced-Infrastructure-as-Code-and-Cloud-Operations/
    │   ├── 01-terraform-state-backends-locking-and-recovery.md
    │   ├── 02-terraform-modules-and-environment-reuse.md
    │   ├── 03-state-migration-import-and-drift-detection.md
    │   ├── 04-safe-infrastructure-plans-and-change-approval.md
    │   ├── 05-cloud-account-and-environment-boundaries.md
    │   ├── 06-policy-as-code-for-infrastructure-guardrails.md
    │   ├── 07-cloud-quotas-service-limits-and-resource-governance.md
    │   ├── 08-infrastructure-decommissioning-and-orphan-cleanup.md
    │   ├── 09-terragrunt-opentofu-and-pulumi-alternatives.md
    │   ├── 10-configuration-management-with-ansible.md
    │   ├── 11-infrastructure-testing-terratest-and-plan-validation.md
    │   ├── 12-crossplane-and-kubernetes-native-infrastructure.md
    │   ├── PROMPT-Advanced-Infrastructure-as-Code-and-Cloud-Operations.md
    │   ├── Projects/
    │   │   ├── 01-governed-multi-environment-data-platform-infrastructure.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 08-GitOps-and-Progressive-Delivery/
    │   ├── 01-gitops-principles-and-desired-state-reconciliation.md
    │   ├── 02-argo-cd-applications-projects-and-sync-policies.md
    │   ├── 03-flux-controllers-and-kustomize-helm-reconciliation.md
    │   ├── 04-repository-layout-and-multi-environment-promotion.md
    │   ├── 05-configuration-and-secret-reference-management.md
    │   ├── 06-deployment-drift-detection-and-reconciliation.md
    │   ├── 07-progressive-delivery-with-canary-and-blue-green-releases.md
    │   ├── 08-argo-rollouts-flagger-and-traffic-based-analysis.md
    │   ├── 09-release-health-analysis-and-automated-abort.md
    │   ├── 10-feature-flags-and-dark-launches.md
    │   ├── 11-database-and-data-platform-migration-safety.md
    │   ├── 12-backward-compatible-pipeline-and-api-releases.md
    │   ├── 13-release-evidence-and-audit-trails.md
    │   ├── PROMPT-GitOps-and-Progressive-Delivery.md
    │   ├── Projects/
    │   │   ├── 01-gitops-controlled-data-service-release.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 09-Secrets-and-Identity-Management/
    │   ├── 01-secrets-threat-model-and-lifecycle.md
    │   ├── 02-hashicorp-vault-architecture-and-auth-methods.md
    │   ├── 03-dynamic-secrets-leases-and-rotation.md
    │   ├── 04-external-secrets-operator-and-cloud-secret-managers.md
    │   ├── 05-sops-sealed-secrets-and-encrypted-secrets-in-git.md
    │   ├── 06-kubernetes-secret-encryption-and-csi-secret-store.md
    │   ├── 07-workload-identity-irsa-and-federated-credentials.md
    │   ├── 08-secret-leak-detection-and-incident-response.md
    │   ├── PROMPT-Secrets-and-Identity-Management.md
    │   ├── Projects/
    │   │   ├── 01-zero-static-credential-secrets-platform.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 10-Site-Reliability-Engineering-and-Incident-Management/
    │   ├── 01-service-level-indicators-objectives-and-error-budgets.md
    │   ├── 02-reliability-targets-for-batch-streaming-and-inference.md
    │   ├── 03-alert-quality-noise-reduction-and-escalation-policies.md
    │   ├── 04-incident-severity-roles-and-command-structure.md
    │   ├── 05-production-triage-and-blameless-postmortems.md
    │   ├── 06-capacity-related-failures-and-cascading-outages.md
    │   ├── 07-toil-reduction-and-operational-automation.md
    │   ├── 08-runbook-design-and-operational-readiness-reviews.md
    │   ├── 09-error-budget-policies-and-release-freezes.md
    │   ├── 10-on-call-rotations-handoffs-and-sustainable-paging.md
    │   ├── 11-dora-metrics-and-engineering-performance-measurement.md
    │   ├── PROMPT-Site-Reliability-Engineering-and-Incident-Management.md
    │   ├── Projects/
    │   │   ├── 01-production-incident-simulation-and-postmortem.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 11-Production-Observability-Stack-and-Performance-Operations/
    │   ├── 01-production-telemetry-architecture-and-retention.md
    │   ├── 02-prometheus-metrics-scraping-and-promql.md
    │   ├── 03-grafana-dashboards-and-dashboard-as-code.md
    │   ├── 04-loki-and-centralized-log-pipelines.md
    │   ├── 05-opentelemetry-collector-and-trace-pipelines.md
    │   ├── 06-alertmanager-routing-silencing-and-on-call-integration.md
    │   ├── 07-service-dependencies-and-end-to-end-failure-correlation.md
    │   ├── 08-actionable-alerts-and-symptom-based-monitoring.md
    │   ├── 09-saturation-queue-depth-and-resource-exhaustion.md
    │   ├── 10-distributed-trace-analysis-and-bottleneck-isolation.md
    │   ├── 11-scheduled-job-freshness-and-deadline-monitoring.md
    │   ├── 12-observability-cost-cardinality-and-data-retention.md
    │   ├── 13-production-load-stress-and-soak-testing.md
    │   ├── PROMPT-Production-Observability-Stack-and-Performance-Operations.md
    │   ├── Projects/
    │   │   ├── 01-platform-health-and-bottleneck-investigation.md
    │   │   ├── 02-end-to-end-observability-stack-build.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 12-Production-Security-and-Software-Supply-Chain/
    │   ├── 01-threat-modelling-for-data-and-ml-platforms.md
    │   ├── 02-container-image-scanning-and-vulnerability-triage.md
    │   ├── 03-software-bills-of-materials-and-dependency-provenance.generated.md
    │   ├── 04-image-signing-and-deployment-verification.md
    │   ├── 05-build-isolation-and-short-lived-ci-identities.md
    │   ├── 06-workload-identity-and-credential-rotation.md
    │   ├── 07-runtime-security-and-container-hardening.md
    │   ├── 08-admission-controls-and-deployment-policy-enforcement.md
    │   ├── 09-security-auditing-and-vulnerability-remediation-workflows.md
    │   ├── 10-slsa-framework-and-build-provenance-levels.md
    │   ├── 11-kyverno-and-opa-gatekeeper-policy-authoring.md
    │   ├── 12-runtime-threat-detection-with-falco.md
    │   ├── PROMPT-Production-Security-and-Software-Supply-Chain.md
    │   ├── Projects/
    │   │   ├── 01-secure-and-verified-container-release.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 13-Backup-Disaster-Recovery-and-Resilience-Testing/
    │   ├── 01-recovery-time-and-recovery-point-objectives.md
    │   ├── 02-backup-scope-retention-and-immutability.md
    │   ├── 03-restoring-platform-metadata-and-configuration.md
    │   ├── 04-recovering-data-pipeline-state-and-checkpoints.md
    │   ├── 05-recovering-model-artifacts-and-registry-metadata.md
    │   ├── 06-regional-failure-and-dependency-outage-strategies.md
    │   ├── 07-restore-drills-and-recovery-evidence.md
    │   ├── 08-failure-injection-and-resilience-exercises.md
    │   ├── 09-kubernetes-backup-and-restore-with-velero.md
    │   ├── 10-chaos-engineering-with-litmus-and-chaos-mesh.md
    │   ├── PROMPT-Backup-Disaster-Recovery-and-Resilience-Testing.md
    │   ├── Projects/
    │   │   ├── 01-tested-disaster-recovery-for-data-and-ml.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 14-Multi-Cluster-and-Multi-Region-Operations/
    │   ├── 01-multi-cluster-topologies-and-when-to-split-clusters.md
    │   ├── 02-fleet-management-and-cluster-lifecycle-with-cluster-api.md
    │   ├── 03-multi-cluster-gitops-and-config-propagation.md
    │   ├── 04-cross-cluster-service-discovery-and-traffic-routing.md
    │   ├── 05-global-load-balancing-and-dns-failover.md
    │   ├── 06-active-active-vs-active-passive-regional-designs.md
    │   ├── 07-data-replication-and-consistency-across-regions.md
    │   ├── 08-multi-cluster-observability-and-policy-governance.md
    │   ├── PROMPT-Multi-Cluster-and-Multi-Region-Operations.md
    │   ├── Projects/
    │   │   ├── 01-two-region-failover-for-a-data-platform.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 15-Platform-Capacity-Compute-Economics-and-FinOps/
    │   ├── 01-platform-capacity-forecasting-and-headroom.md
    │   ├── 02-workload-priorities-quotas-and-resource-contention.md
    │   ├── 03-cloud-budget-alerts-and-spending-guardrails.md
    │   ├── 04-cost-allocation-by-team-project-and-workload.md
    │   ├── 05-idle-resource-detection-and-automated-cleanup.md
    │   ├── 06-cost-reliability-and-performance-tradeoffs.md
    │   ├── 07-capacity-and-cost-review-for-production-releases.md
    │   ├── 08-spot-and-preemptible-instances-for-data-workloads.md
    │   ├── 09-karpenter-and-cluster-autoscaler-node-provisioning.md
    │   ├── 10-event-driven-autoscaling-with-keda.md
    │   ├── 11-kubernetes-cost-visibility-with-opencost.md
    │   ├── 12-gpu-scheduling-sharing-and-ml-workload-economics.md
    │   ├── PROMPT-Platform-Capacity-Compute-Economics-and-FinOps.md
    │   ├── Projects/
    │   │   ├── 01-capacity-and-cost-governance-for-data-ml-platforms.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 16-Platform-Engineering-and-Internal-Developer-Platforms/
    │   ├── 01-platform-engineering-principles-and-platform-as-a-product.md
    │   ├── 02-golden-paths-templates-and-paved-roads.md
    │   ├── 03-self-service-infrastructure-and-environment-provisioning.md
    │   ├── 04-developer-portals-and-backstage-service-catalog.md
    │   ├── 05-scaffolding-and-software-templates.md
    │   ├── 06-platform-apis-with-crossplane-compositions.md
    │   ├── 07-multi-tenancy-isolation-and-tenant-onboarding.md
    │   ├── 08-platform-slos-adoption-metrics-and-developer-experience.md
    │   ├── 09-platform-governance-deprecation-and-versioning.md
    │   ├── PROMPT-Platform-Engineering-and-Internal-Developer-Platforms.md
    │   ├── Projects/
    │   │   ├── 01-self-service-data-and-ml-platform-portal.md
    │   │   └── README.md
    │   ├── README.md
    │   └── practice-questions.md
    ├── 17-Production-DevOps-Integrated-Capstone/
    │   ├── PROMPT-Production-DevOps-Integrated-Capstone.md
    │   ├── Projects/
    │   │   ├── 01-production-data-platform-deployment.md
    │   │   ├── 02-reliable-scheduled-pipeline-operations.md
    │   │   ├── 03-production-ml-service-operations.md
    │   │   ├── 04-end-to-end-production-devops-capstone.md
    │   │   └── README.md
    │   ├── README.md
    │   ├── capstone-requirements.md
    │   ├── cost-and-reliability-rubric.md
    │   ├── incident-and-recovery-rubric.md
    │   ├── platform-and-delivery-rubric.md
    │   ├── production-readiness-checklist.md
    │   └── security-and-release-rubric.md
    └── README.md
```
