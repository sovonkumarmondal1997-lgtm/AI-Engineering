# DevOps — Project Tree

```text
04-DevOps/
├── 01-DevOps-Engineering-Foundations/
│   ├── C01-DevOps Foundations and Software Delivery Engineering/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Mastery-Gates/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisite-map.md
│   │   │   │   ├── prerequisites-and-exit-criteria.md
│   │   │   │   └── stage-completion-and-evidence-rubric.md
│   │   │   ├── SC02-Lab-Environment-Setup-and-Tooling-References/
│   │   │   │   ├── lab-environment-setup.md
│   │   │   │   ├── local-lab-kind-minikube-and-localstack.md
│   │   │   │   ├── production-devops-tooling-map.md
│   │   │   │   └── source-version-and-tooling-register.md
│   │   │   ├── SC03-Cloud-Spend-Sandbox-Safety-and-Cleanup/
│   │   │   │   ├── free-tier-cloud-account-and-cost-safety.md
│   │   │   │   └── sandbox-budget-and-cleanup-policy.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-production-readiness-baseline.md
│   │   │   │   └── README.md
│   │   │   └── README.md
│   │   ├── 01-DevOps-Culture-SDLC-and-Delivery-Foundations/
│   │   │   ├── SC01-DevOps-Roles-Value-Streams-and-Delivery-Culture/
│   │   │   │   ├── 01-devops-vs-sre-vs-platform-engineering-and-mlops.md
│   │   │   │   ├── 02-value-streams-small-batches-feedback-and-shared-ownership.md
│   │   │   │   └── 04-agile-kanban-work-in-progress-and-change-management.md
│   │   │   ├── SC02-Continuous-Delivery-and-Application-Configuration/
│   │   │   │   ├── 03-continuous-integration-delivery-and-deployment.md
│   │   │   │   └── 05-twelve-factor-config-build-release-run-and-environments.md
│   │   │   ├── SC03-Delivery-Metrics-and-Engineering-Quality-Attributes/
│   │   │   │   ├── 06-dora-metrics-and-baseline-without-individual-ranking.md
│   │   │   │   └── 07-security-reliability-and-cost-from-design.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-devops-culture-sdlc-and-delivery-foundations-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 02-Git-Collaboration-and-Release-Workflow/
│   │   │   ├── SC01-Git-Operations-History-and-Safe-Recovery/
│   │   │   │   ├── 01-git-history-diff-branch-merge-and-rebase-review.md
│   │   │   │   └── 03-merge-conflicts-revert-reset-and-reflog-safe-recovery.md
│   │   │   ├── SC02-Branching-Collaboration-and-Release-Workflow/
│   │   │   │   ├── 02-trunk-based-development-short-lived-branches-and-pr-review.md
│   │   │   │   └── 04-tags-release-branches-and-hotfixes.md
│   │   │   ├── SC03-Repository-Protection-and-Secure-Quality-Gates/
│   │   │   │   ├── 05-branch-protection-codeowners-and-signed-commits-awareness.md
│   │   │   │   └── 06-secret-scanning-and-pre-commit-quality-gates.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-git-collaboration-and-release-workflow-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 07-CI-CD-Pipeline-Engineering/
│   │       ├── SC01-Pipeline-Architecture-and-CI-Platforms/
│   │       │   ├── 01-ci-cd-architecture-and-pipeline-design-principles.md
│   │       │   ├── 02-github-actions-workflows-runners-and-reusable-workflows.md
│   │       │   ├── 03-gitlab-ci-stages-jobs-and-templates.md
│   │       │   └── 12-jenkins-pipeline-as-code-and-azure-devops-awareness.md
│   │       ├── SC02-Pipeline-Performance-Testing-and-Observability/
│   │       │   ├── 04-build-caching-parallelism-and-pipeline-speed.md
│   │       │   ├── 05-monorepo-and-path-based-pipelines.md
│   │       │   ├── 06-test-stages-quality-gates-and-flaky-test-management.md
│   │       │   └── 11-pipeline-observability-and-dora-delivery-metrics.md
│   │       ├── SC03-Artifact-Lifecycle-Versioning-and-Release-Automation/
│   │       │   ├── 07-artifact-repositories-and-package-publishing.md
│   │       │   ├── 08-semantic-versioning-changelogs-and-release-automation.md
│   │       │   └── 14-build-once-promote-by-digest-and-artifact-retention.md
│   │       ├── SC04-Environment-Promotion-Runner-Security-and-Identity/
│   │       │   ├── 09-environment-promotion-approvals-and-protected-branches.md
│   │       │   ├── 10-self-hosted-runners-scaling-and-security.md
│   │       │   └── 13-ci-oidc-short-lived-cloud-credentials-and-untrusted-pr-isolation.md
│   │       ├── PROMPT-CI-CD-Pipeline-Engineering.md
│   │       ├── Projects/
│   │       │   ├── 01-multi-stage-ci-cd-pipeline-for-data-and-ml-service.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C02-Infrastructure, Cloud and Configuration Automation/
│   │   ├── 03-Linux-Automation-and-Configuration-Fundamentals/
│   │   │   ├── SC01-Operational-Scripting-Idempotency-and-Failure-Handling/
│   │   │   │   ├── 01-bash-and-python-operational-scripts-idempotency.md
│   │   │   │   └── 06-dry-run-retry-timeout-cleanup-and-failure-reporting.md
│   │   │   ├── SC02-Service-Management-and-Secure-Remote-Execution/
│   │   │   │   ├── 02-systemd-services-timers-logs-and-exit-status.md
│   │   │   │   └── 03-ssh-and-remote-execution-least-privilege.md
│   │   │   ├── SC03-Configuration-Validation-and-Ansible-Automation/
│   │   │   │   ├── 04-config-files-yaml-json-templating-and-validation.md
│   │   │   │   └── 05-ansible-inventory-playbooks-roles-and-check-mode.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-linux-automation-and-configuration-fundamentals-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 04-Cloud-Infrastructure-and-Networking-Fundamentals/
│   │   │   ├── SC01-Cloud-Architecture-Failure-Domains-and-Core-Services/
│   │   │   │   ├── 01-shared-responsibility-regions-zones-and-failure-domains.md
│   │   │   │   ├── 05-virtual-machines-images-disks-object-storage-and-managed-services.md
│   │   │   │   └── 06-aws-primary-ec2-s3-iam-vpc-and-cloudwatch-with-azure-gcp-equivalents.md
│   │   │   ├── SC02-Identity-Access-and-Cloud-Spend-Guardrails/
│   │   │   │   ├── 02-iam-users-roles-policies-mfa-and-short-lived-credentials.md
│   │   │   │   └── 07-budget-alerts-quotas-ttl-and-cleanup-not-guaranteed-hard-caps.md
│   │   │   ├── SC03-Cloud-Networking-DNS-TLS-and-Traffic-Management/
│   │   │   │   ├── 03-vpc-subnets-routing-nat-security-groups-and-private-endpoints.md
│   │   │   │   └── 04-dns-tls-load-balancers-reverse-proxies-and-connectivity.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-cloud-infrastructure-and-networking-fundamentals-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 08-Infrastructure-as-Code-Fundamentals/
│   │       ├── SC01-Declarative-IaC-Configuration-Providers-and-Reusable-Modules/
│   │       │   ├── 01-declarative-vs-imperative-and-desired-state.md
│   │       │   ├── 02-terraform-or-opentofu-providers-resources-data-sources.md
│   │       │   ├── 03-variables-outputs-locals-and-dependency-graph.md
│   │       │   └── 06-modules-provider-lockfiles-and-version-constraints.md
│   │       ├── SC02-Infrastructure-Lifecycle-State-and-Safe-Change-Review/
│   │       │   ├── 04-init-fmt-validate-plan-apply-destroy.md
│   │       │   ├── 05-state-sensitive-values-and-local-vs-remote-backends.md
│   │       │   └── 07-safe-plan-review-and-drift-intuition.md
│   │       ├── Projects/
│   │       │   ├── 01-infrastructure-as-code-fundamentals-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C03-Container Engineering and Workload Orchestration/
│   │   ├── 05-Container-Fundamentals-and-Local-Development/
│   │   │   ├── SC01-Container-Runtime-Image-Builds-and-Basic-Operations/
│   │   │   │   ├── 01-oci-images-containers-namespaces-cgroups-and-runtime.md
│   │   │   │   ├── 02-dockerfile-build-context-dockerignore-and-basic-builds.md
│   │   │   │   └── 03-run-exec-logs-inspect-and-exit-codes.md
│   │   │   ├── SC02-Container-Networking-Persistence-and-Compose/
│   │   │   │   ├── 04-ports-bridge-networks-dns-and-service-discovery.md
│   │   │   │   ├── 05-volumes-bind-mounts-and-persistence.md
│   │   │   │   └── 06-compose-services-healthchecks-and-resource-limits.md
│   │   │   ├── SC03-Process-Lifecycle-Runtime-Safety-and-Local-Hygiene/
│   │   │   │   ├── 07-signals-pid-1-and-graceful-shutdown.md
│   │   │   │   └── 08-rootless-and-non-root-basics-local-registry-and-cleanup.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-container-fundamentals-and-local-development-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 06-Container-Image-Engineering-and-Registry-Hygiene/
│   │   │   ├── SC01-Image-Build-Optimization-Reproducibility-and-Portability/
│   │   │   │   ├── 01-multi-stage-builds-and-layer-optimization.md
│   │   │   │   ├── 02-minimal-and-distroless-base-images.md
│   │   │   │   ├── 03-reproducible-and-deterministic-image-builds.md
│   │   │   │   ├── 04-build-caching-buildkit-and-build-performance.md
│   │   │   │   └── 09-multi-architecture-images-buildx-and-platform-compatibility.md
│   │   │   ├── SC02-Image-Versioning-Registry-Operations-and-Retention/
│   │   │   │   ├── 05-image-tagging-versioning-and-immutability.md
│   │   │   │   ├── 06-container-registries-mirrors-and-pull-through-caches.md
│   │   │   │   └── 07-registry-retention-garbage-collection-and-access-control.md
│   │   │   ├── SC03-Image-and-Runtime-Security-and-Verification/
│   │   │   │   ├── 08-non-root-containers-and-runtime-defaults.md
│   │   │   │   └── 10-image-digest-pinning-build-secrets-and-runtime-signal-tests.md
│   │   │   ├── PROMPT-Container-Image-Engineering-and-Registry-Hygiene.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-hardened-optimized-image-pipeline-for-data-services.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 09-Kubernetes-Fundamentals-and-Declarative-Workloads/
│   │       ├── SC01-Cluster-Architecture-Local-Setup-and-Declarative-API/
│   │       │   ├── 01-cluster-api-server-scheduler-controller-kubelet-and-runtime.md
│   │       │   ├── 02-kind-or-minikube-kubeconfig-context-and-namespace-safety.md
│   │       │   └── 03-yaml-api-objects-labels-selectors-and-reconciliation.md
│   │       ├── SC02-Workload-Controllers-Service-Connectivity-and-Configuration/
│   │       │   ├── 04-pods-replicasets-deployments-and-rollout-basics.md
│   │       │   ├── 05-services-configmaps-secrets-and-port-forwarding.md
│   │       │   └── 06-jobs-cronjobs-and-basic-persistence.md
│   │       ├── SC03-Resource-Management-Health-and-Operational-Diagnostics/
│   │       │   ├── 07-requests-limits-probes-and-events.md
│   │       │   └── 08-kubectl-get-describe-logs-exec-and-debug.md
│   │       ├── Projects/
│   │       │   ├── 01-kubernetes-fundamentals-and-declarative-workloads-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   └── README.md
├── 02-Enterprise-DevOps-SRE-and-Platform-Engineering/
│   ├── C01-Enterprise Cloud Infrastructure and Fleet Engineering/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Mastery-Gates/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisite-map.md
│   │   │   │   └── stage-completion-and-evidence-rubric.md
│   │   │   ├── SC02-Sandbox-Safety-and-Tooling-References/
│   │   │   │   ├── sandbox-budget-and-cleanup-policy.md
│   │   │   │   └── source-version-and-tooling-register.md
│   │   │   └── README.md
│   │   ├── 01-Advanced-Infrastructure-as-Code-and-Cloud-Operations/
│   │   │   ├── SC01-State-Backends-Migration-and-Recovery/
│   │   │   │   ├── 01-terraform-state-backends-locking-and-recovery.md
│   │   │   │   ├── 03-state-migration-import-and-drift-detection.md
│   │   │   │   └── 13-remote-state-encryption-access-locking-and-sensitive-output-handling.md
│   │   │   ├── SC02-Reusable-Modules-Configuration-and-Infrastructure-Tooling/
│   │   │   │   ├── 02-terraform-modules-and-environment-reuse.md
│   │   │   │   ├── 09-terragrunt-opentofu-and-pulumi-alternatives.md
│   │   │   │   ├── 10-configuration-management-with-ansible.md
│   │   │   │   └── 12-crossplane-and-kubernetes-native-infrastructure.md
│   │   │   ├── SC03-Infrastructure-Change-Approval-Testing-and-Supply-Chain-Safety/
│   │   │   │   ├── 04-safe-infrastructure-plans-and-change-approval.md
│   │   │   │   ├── 11-infrastructure-testing-terratest-and-plan-validation.md
│   │   │   │   └── 14-provider-module-version-pinning-and-iac-security-scanning.md
│   │   │   ├── SC04-Cloud-Boundaries-Policy-Quotas-and-Resource-Lifecycle/
│   │   │   │   ├── 05-cloud-account-and-environment-boundaries.md
│   │   │   │   ├── 06-policy-as-code-for-infrastructure-guardrails.md
│   │   │   │   ├── 07-cloud-quotas-service-limits-and-resource-governance.md
│   │   │   │   └── 08-infrastructure-decommissioning-and-orphan-cleanup.md
│   │   │   ├── PROMPT-Advanced-Infrastructure-as-Code-and-Cloud-Operations.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-governed-multi-environment-data-platform-infrastructure.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 02-Managed-Kubernetes-and-Enterprise-Cloud-Foundations/
│   │   │   ├── SC01-Landing-Zones-Managed-Platforms-and-Compute-Selection/
│   │   │   │   ├── 01-landing-zones-accounts-projects-subscriptions-and-ownership.md
│   │   │   │   ├── 02-eks-primary-aks-gke-and-openshift-comparison.md
│   │   │   │   ├── 03-managed-vs-self-managed-control-plane-and-responsibility.md
│   │   │   │   └── 07-vm-serverless-and-kubernetes-selection-tradeoffs.md
│   │   │   ├── SC02-Cluster-Bootstrap-Networking-Identity-and-Logging/
│   │   │   │   ├── 04-private-endpoints-node-pools-workload-identity-and-logging.md
│   │   │   │   └── 05-cluster-bootstrap-with-iac-networking-and-version-compatibility.md
│   │   │   ├── SC03-Availability-Upgrades-Maintenance-and-Quotas/
│   │   │   │   └── 06-availability-zones-upgrades-maintenance-and-quotas.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-managed-kubernetes-and-enterprise-cloud-foundations-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 14-Multi-Cluster-and-Multi-Region-Operations/
│   │       ├── SC01-Fleet-Topology-Cluster-Lifecycle-and-GitOps/
│   │       │   ├── 01-multi-cluster-topologies-and-when-to-split-clusters.md
│   │       │   ├── 02-fleet-management-and-cluster-lifecycle-with-cluster-api.md
│   │       │   └── 03-multi-cluster-gitops-and-config-propagation.md
│   │       ├── SC02-Cross-Cluster-Networking-Global-Routing-and-DNS/
│   │       │   ├── 04-cross-cluster-service-discovery-and-traffic-routing.md
│   │       │   └── 05-global-load-balancing-and-dns-failover.md
│   │       ├── SC03-Regional-Availability-Replication-and-Failover/
│   │       │   ├── 06-active-active-vs-active-passive-regional-designs.md
│   │       │   ├── 07-data-replication-and-consistency-across-regions.md
│   │       │   └── 10-failover-failback-and-split-brain-prevention.md
│   │       ├── SC04-Fleet-Observability-Governance-and-Trust-Boundaries/
│   │       │   ├── 08-multi-cluster-observability-and-policy-governance.md
│   │       │   └── 09-fleet-trust-boundaries-and-cross-region-data-residency.md
│   │       ├── PROMPT-Multi-Cluster-and-Multi-Region-Operations.md
│   │       ├── Projects/
│   │       │   ├── 01-two-region-failover-for-a-data-platform.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C02-Production Kubernetes and Cloud-Native Engineering/
│   │   ├── 03-Production-Kubernetes-Operations/
│   │   │   ├── SC01-Cluster-Architecture-Workload-Lifecycle-and-Health/
│   │   │   │   ├── 01-production-cluster-architecture-and-control-plane.md
│   │   │   │   ├── 03-probes-health-checks-and-workload-recovery.md
│   │   │   │   ├── 04-deployments-statefulsets-jobs-and-cronjobs-in-production.md
│   │   │   │   └── 05-pod-disruption-budgets-and-graceful-shutdown.md
│   │   │   ├── SC02-Resource-Governance-Autoscaling-and-Scheduling/
│   │   │   │   ├── 02-namespaces-resource-quotas-and-limit-ranges.md
│   │   │   │   ├── 06-horizontal-and-vertical-autoscaling.md
│   │   │   │   ├── 07-node-pools-taints-affinity-and-workload-placement.md
│   │   │   │   ├── 12-resource-requests-limits-qos-eviction-and-oom-diagnosis.md
│   │   │   │   └── 13-scheduler-topology-spread-priority-and-preemption.md
│   │   │   ├── SC03-Cluster-Security-and-Access-Control/
│   │   │   │   └── 09-kubernetes-rbac-and-pod-security-standards.md
│   │   │   ├── SC04-Control-Plane-Recovery-Upgrades-and-Troubleshooting/
│   │   │   │   ├── 08-cluster-upgrades-and-version-compatibility.md
│   │   │   │   ├── 10-etcd-health-backup-and-control-plane-troubleshooting.md
│   │   │   │   ├── 11-production-cluster-troubleshooting.md
│   │   │   │   └── 14-api-deprecations-version-skew-drain-and-upgrade-rehearsal.md
│   │   │   ├── PROMPT-Production-Kubernetes-Operations.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-resilient-data-pipeline-on-kubernetes.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 04-Kubernetes-Networking-Ingress-and-Service-Mesh/
│   │   │   ├── SC01-Pod-Networking-Service-Discovery-and-CNI/
│   │   │   │   ├── 01-kubernetes-networking-model-cni-and-pod-networking.md
│   │   │   │   ├── 02-services-kube-proxy-and-cluster-dns.md
│   │   │   │   └── 09-ebpf-networking-and-cilium-overview.md
│   │   │   ├── SC02-Ingress-Gateway-API-and-External-Traffic/
│   │   │   │   ├── 03-ingress-controllers-and-gateway-api.md
│   │   │   │   ├── 04-load-balancers-and-external-traffic-management.md
│   │   │   │   └── 11-gateway-api-routing-implementation-support-and-ingress-migration.md
│   │   │   ├── SC03-Network-Policy-Trust-Segmentation-and-Enforcement/
│   │   │   │   ├── 05-network-policies-and-zero-trust-segmentation.md
│   │   │   │   └── 12-network-policy-default-deny-egress-dns-and-cni-enforcement-tests.md
│   │   │   ├── SC04-TLS-Service-Mesh-and-Traffic-Resilience/
│   │   │   │   ├── 06-tls-termination-and-certificate-lifecycle-with-cert-manager.md
│   │   │   │   ├── 07-service-mesh-fundamentals-istio-and-linkerd.md
│   │   │   │   └── 08-mtls-traffic-shifting-retries-and-circuit-breaking.md
│   │   │   ├── SC05-Network-Diagnostics-and-Troubleshooting/
│   │   │   │   └── 10-network-troubleshooting-dns-latency-and-packet-loss.md
│   │   │   ├── PROMPT-Kubernetes-Networking-Ingress-and-Service-Mesh.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-secure-ingress-and-mtls-for-data-and-ml-apis.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 05-Kubernetes-Storage-and-Stateful-Data-Workloads/
│   │       ├── SC01-Persistent-Storage-Provisioning-and-Volume-Lifecycle/
│   │       │   ├── 01-volumes-persistentvolumes-and-persistentvolumeclaims.md
│   │       │   ├── 02-storageclasses-dynamic-provisioning-and-csi-drivers.md
│   │       │   ├── 03-volume-snapshots-cloning-and-expansion.md
│   │       │   └── 10-csi-access-modes-reclaim-policy-and-storage-failure-tests.md
│   │       ├── SC02-Stateful-Workloads-Identity-and-Operators/
│   │       │   ├── 04-statefulset-storage-patterns-and-stable-identity.md
│   │       │   └── 05-running-databases-and-brokers-with-operators.md
│   │       ├── SC03-Storage-Performance-Locality-and-Troubleshooting/
│   │       │   ├── 06-storage-performance-iops-throughput-and-latency.md
│   │       │   ├── 07-data-locality-zonal-failure-and-volume-affinity.md
│   │       │   └── 08-storage-troubleshooting-and-orphaned-volumes.md
│   │       ├── SC04-Application-Consistent-Backup-and-Recovery/
│   │       │   └── 09-application-consistent-backups-vs-volume-snapshots.md
│   │       ├── PROMPT-Kubernetes-Storage-and-Stateful-Data-Workloads.md
│   │       ├── Projects/
│   │       │   ├── 01-stateful-data-platform-with-snapshots-and-recovery.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C03-GitOps and Continuous Delivery Engineering/
│   │   ├── 06-Helm-Kustomize-and-Kubernetes-Packaging/
│   │   │   ├── SC01-Manifest-Templating-and-Packaging-Selection/
│   │   │   │   ├── 01-kubernetes-manifest-management-and-the-templating-problem.md
│   │   │   │   ├── 05-kustomize-bases-overlays-and-patches.md
│   │   │   │   └── 06-choosing-helm-vs-kustomize-and-combining-them.md
│   │   │   ├── SC02-Helm-Chart-Authoring-Dependencies-and-Registry-Lifecycle/
│   │   │   │   ├── 02-helm-charts-values-and-templates.md
│   │   │   │   ├── 03-helm-hooks-dependencies-and-subcharts.md
│   │   │   │   └── 07-chart-repositories-oci-registries-and-signing.md
│   │   │   ├── SC03-Chart-Validation-Releases-and-CRD-Lifecycle/
│   │   │   │   ├── 04-helm-chart-testing-linting-and-versioning.md
│   │   │   │   ├── 08-operators-crds-and-custom-controllers-overview.md
│   │   │   │   └── 09-helm-upgrade-rollback-crd-lifecycle-and-rendered-manifest-validation.md
│   │   │   ├── PROMPT-Helm-Kustomize-and-Kubernetes-Packaging.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-reusable-chart-and-overlays-for-multi-environment-delivery.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 11-GitOps-and-Progressive-Delivery/
│   │       ├── SC01-GitOps-Principles-Controllers-and-Reconciliation/
│   │       │   ├── 01-gitops-principles-and-desired-state-reconciliation.md
│   │       │   ├── 02-argo-cd-applications-projects-and-sync-policies.md
│   │       │   ├── 03-flux-controllers-and-kustomize-helm-reconciliation.md
│   │       │   └── 06-deployment-drift-detection-and-reconciliation.md
│   │       ├── SC02-Environment-Promotion-Configuration-and-Trust-Boundaries/
│   │       │   ├── 04-repository-layout-and-multi-environment-promotion.md
│   │       │   ├── 05-configuration-and-secret-reference-management.md
│   │       │   └── 14-gitops-bootstrap-trust-boundaries-and-emergency-break-glass-reconciliation.md
│   │       ├── SC03-Progressive-Delivery-Traffic-Analysis-and-Feature-Flags/
│   │       │   ├── 07-progressive-delivery-with-canary-and-blue-green-releases.md
│   │       │   ├── 08-argo-rollouts-flagger-and-traffic-based-analysis.md
│   │       │   ├── 09-release-health-analysis-and-automated-abort.md
│   │       │   └── 10-feature-flags-and-dark-launches.md
│   │       ├── SC04-Compatible-Releases-Data-Migration-and-Recovery/
│   │       │   ├── 11-database-and-data-platform-migration-safety.md
│   │       │   ├── 12-backward-compatible-pipeline-and-api-releases.md
│   │       │   └── 15-progressive-delivery-metric-gates-and-database-forward-recovery.md
│   │       ├── SC05-Release-Evidence-and-Auditability/
│   │       │   └── 13-release-evidence-and-audit-trails.md
│   │       ├── PROMPT-GitOps-and-Progressive-Delivery.md
│   │       ├── Projects/
│   │       │   ├── 01-gitops-controlled-data-service-release.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C04-DevSecOps, Identity and Software Supply Chain Security/
│   │   ├── 07-Secrets-and-Identity-Management/
│   │   │   ├── SC01-Secrets-Threat-Model-Vault-and-Dynamic-Credentials/
│   │   │   │   ├── 01-secrets-threat-model-and-lifecycle.md
│   │   │   │   ├── 02-hashicorp-vault-architecture-and-auth-methods.md
│   │   │   │   └── 03-dynamic-secrets-leases-and-rotation.md
│   │   │   ├── SC02-Secrets-Distribution-Encryption-and-Kubernetes-Integration/
│   │   │   │   ├── 04-external-secrets-operator-and-cloud-secret-managers.md
│   │   │   │   ├── 05-sops-sealed-secrets-and-encrypted-secrets-in-git.md
│   │   │   │   └── 06-kubernetes-secret-encryption-and-csi-secret-store.md
│   │   │   ├── SC03-Workload-Identity-Federation-and-Access-Control/
│   │   │   │   ├── 07-workload-identity-irsa-and-federated-credentials.md
│   │   │   │   └── 09-service-accounts-rbac-oidc-spiffe-spire-awareness.md
│   │   │   ├── SC04-Leak-Response-Rotation-and-Revocation-Verification/
│   │   │   │   ├── 08-secret-leak-detection-and-incident-response.md
│   │   │   │   └── 10-secret-rotation-reload-and-revocation-verification.md
│   │   │   ├── PROMPT-Secrets-and-Identity-Management.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-zero-static-credential-secrets-platform.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 08-Production-Security-and-Software-Supply-Chain/
│   │       ├── SC01-Threat-Modelling-Vulnerability-Discovery-and-Remediation/
│   │       │   ├── 01-threat-modelling-for-data-and-ml-platforms.md
│   │       │   ├── 02-container-image-scanning-and-vulnerability-triage.md
│   │       │   ├── 09-security-auditing-and-vulnerability-remediation-workflows.md
│   │       │   ├── 13-sast-sca-secret-scanning-iac-scanning-and-sbom-spdx-cyclonedx.md
│   │       │   └── 15-vulnerability-exception-expiry-patch-and-rebuild-process.md
│   │       ├── SC02-Build-Integrity-SBOM-Provenance-and-Attestation/
│   │       │   ├── 03-software-bills-of-materials-and-dependency-provenance.generated.md
│   │       │   ├── 04-image-signing-and-deployment-verification.md
│   │       │   ├── 05-build-isolation-and-short-lived-ci-identities.md
│   │       │   ├── 10-slsa-framework-and-build-provenance-levels.md
│   │       │   └── 14-sigstore-cosign-attestation-verification-and-trusted-builder-policy.md
│   │       ├── SC03-Workload-Identity-and-Runtime-Protection/
│   │       │   ├── 06-workload-identity-and-credential-rotation.md
│   │       │   ├── 07-runtime-security-and-container-hardening.md
│   │       │   └── 12-runtime-threat-detection-with-falco.md
│   │       ├── SC04-Admission-Control-and-Policy-Enforcement/
│   │       │   ├── 08-admission-controls-and-deployment-policy-enforcement.md
│   │       │   └── 11-kyverno-and-opa-gatekeeper-policy-authoring.md
│   │       ├── PROMPT-Production-Security-and-Software-Supply-Chain.md
│   │       ├── Projects/
│   │       │   ├── 01-secure-and-verified-container-release.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C05-Site Reliability, Observability and Resilience Engineering/
│   │   ├── 09-Site-Reliability-Engineering-and-Incident-Management/
│   │   │   ├── SC01-Reliability-Objectives-Error-Budgets-and-Alerting/
│   │   │   │   ├── 01-service-level-indicators-objectives-and-error-budgets.md
│   │   │   │   ├── 02-reliability-targets-for-batch-streaming-and-inference.md
│   │   │   │   ├── 03-alert-quality-noise-reduction-and-escalation-policies.md
│   │   │   │   ├── 09-error-budget-policies-and-release-freezes.md
│   │   │   │   └── 12-multi-window-burn-rate-alerting-and-slo-measurement-windows.md
│   │   │   ├── SC02-Incident-Command-Triage-Postmortems-and-On-Call/
│   │   │   │   ├── 04-incident-severity-roles-and-command-structure.md
│   │   │   │   ├── 05-production-triage-and-blameless-postmortems.md
│   │   │   │   └── 10-on-call-rotations-handoffs-and-sustainable-paging.md
│   │   │   ├── SC03-Capacity-Failures-Toil-and-Operational-Readiness/
│   │   │   │   ├── 06-capacity-related-failures-and-cascading-outages.md
│   │   │   │   ├── 07-toil-reduction-and-operational-automation.md
│   │   │   │   └── 08-runbook-design-and-operational-readiness-reviews.md
│   │   │   ├── SC04-Delivery-Metrics-and-Team-Performance-Measurement/
│   │   │   │   ├── 11-dora-metrics-and-engineering-performance-measurement.md
│   │   │   │   └── 13-dora-five-metrics-definitions-and-contextual-team-level-measurement.md
│   │   │   ├── PROMPT-Site-Reliability-Engineering-and-Incident-Management.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-production-incident-simulation-and-postmortem.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 10-Production-Observability-Stack-and-Performance-Operations/
│   │   │   ├── SC01-Telemetry-Architecture-Instrumentation-and-Signal-Quality/
│   │   │   │   ├── 01-production-telemetry-architecture-and-retention.md
│   │   │   │   ├── 05-opentelemetry-collector-and-trace-pipelines.md
│   │   │   │   ├── 12-observability-cost-cardinality-and-data-retention.md
│   │   │   │   ├── 14-red-use-and-four-golden-signals-instrumentation.md
│   │   │   │   └── 15-histograms-percentiles-sampling-and-cardinality-control.md
│   │   │   ├── SC02-Metrics-Dashboards-Logs-and-Alert-Routing/
│   │   │   │   ├── 02-prometheus-metrics-scraping-and-promql.md
│   │   │   │   ├── 03-grafana-dashboards-and-dashboard-as-code.md
│   │   │   │   ├── 04-loki-and-centralized-log-pipelines.md
│   │   │   │   └── 06-alertmanager-routing-silencing-and-on-call-integration.md
│   │   │   ├── SC03-Service-Correlation-Alert-Quality-and-Job-Health/
│   │   │   │   ├── 07-service-dependencies-and-end-to-end-failure-correlation.md
│   │   │   │   ├── 08-actionable-alerts-and-symptom-based-monitoring.md
│   │   │   │   └── 11-scheduled-job-freshness-and-deadline-monitoring.md
│   │   │   ├── SC04-Resource-Saturation-Trace-Diagnostics-and-Load-Testing/
│   │   │   │   ├── 09-saturation-queue-depth-and-resource-exhaustion.md
│   │   │   │   ├── 10-distributed-trace-analysis-and-bottleneck-isolation.md
│   │   │   │   └── 13-production-load-stress-and-soak-testing.md
│   │   │   ├── PROMPT-Production-Observability-Stack-and-Performance-Operations.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-platform-health-and-bottleneck-investigation.md
│   │   │   │   ├── 02-end-to-end-observability-stack-build.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 12-Backup-Disaster-Recovery-and-Resilience-Testing/
│   │       ├── SC01-Recovery-Objectives-Backup-Policy-and-Regional-Strategies/
│   │       │   ├── 01-recovery-time-and-recovery-point-objectives.md
│   │       │   ├── 02-backup-scope-retention-and-immutability.md
│   │       │   └── 06-regional-failure-and-dependency-outage-strategies.md
│   │       ├── SC02-Platform-Pipeline-and-Model-State-Recovery/
│   │       │   ├── 03-restoring-platform-metadata-and-configuration.md
│   │       │   ├── 04-recovering-data-pipeline-state-and-checkpoints.md
│   │       │   ├── 05-recovering-model-artifacts-and-registry-metadata.md
│   │       │   ├── 09-kubernetes-backup-and-restore-with-velero.md
│   │       │   └── 11-application-consistent-recovery-dependency-order-and-restore-validation.md
│   │       ├── SC03-Restore-Verification-Failure-Injection-and-Chaos-Safety/
│   │       │   ├── 07-restore-drills-and-recovery-evidence.md
│   │       │   ├── 08-failure-injection-and-resilience-exercises.md
│   │       │   ├── 10-chaos-engineering-with-litmus-and-chaos-mesh.md
│   │       │   └── 12-resilience-drill-safety-stop-conditions-and-actual-rto-rpo-measurement.md
│   │       ├── PROMPT-Backup-Disaster-Recovery-and-Resilience-Testing.md
│   │       ├── Projects/
│   │       │   ├── 01-tested-disaster-recovery-for-data-and-ml.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C06-Platform Engineering, FinOps and Enterprise Architecture/
│   │   ├── 13-Platform-Capacity-Compute-Economics-and-FinOps/
│   │   │   ├── SC01-Capacity-Forecasting-Contention-and-Release-Tradeoffs/
│   │   │   │   ├── 01-platform-capacity-forecasting-and-headroom.md
│   │   │   │   ├── 02-workload-priorities-quotas-and-resource-contention.md
│   │   │   │   ├── 06-cost-reliability-and-performance-tradeoffs.md
│   │   │   │   └── 07-capacity-and-cost-review-for-production-releases.md
│   │   │   ├── SC02-Budget-Guardrails-Cost-Allocation-and-Reconciliation/
│   │   │   │   ├── 03-cloud-budget-alerts-and-spending-guardrails.md
│   │   │   │   ├── 04-cost-allocation-by-team-project-and-workload.md
│   │   │   │   ├── 11-kubernetes-cost-visibility-with-opencost.md
│   │   │   │   ├── 13-unit-cost-workload-allocation-and-cost-reconciliation.md
│   │   │   │   └── 14-budget-alerts-vs-hard-controls-and-quota-enforcement.md
│   │   │   ├── SC03-Resource-Efficiency-Elasticity-and-Compute-Economics/
│   │   │   │   ├── 05-idle-resource-detection-and-automated-cleanup.md
│   │   │   │   ├── 08-spot-and-preemptible-instances-for-data-workloads.md
│   │   │   │   ├── 09-karpenter-and-cluster-autoscaler-node-provisioning.md
│   │   │   │   ├── 10-event-driven-autoscaling-with-keda.md
│   │   │   │   └── 12-gpu-scheduling-sharing-and-ml-workload-economics.md
│   │   │   ├── PROMPT-Platform-Capacity-Compute-Economics-and-FinOps.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-capacity-and-cost-governance-for-data-ml-platforms.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 15-Platform-Engineering-and-Internal-Developer-Platforms/
│   │   │   ├── SC01-Platform-as-a-Product-Golden-Paths-and-Developer-Experience/
│   │   │   │   ├── 01-platform-engineering-principles-and-platform-as-a-product.md
│   │   │   │   ├── 02-golden-paths-templates-and-paved-roads.md
│   │   │   │   └── 08-platform-slos-adoption-metrics-and-developer-experience.md
│   │   │   ├── SC02-Self-Service-Provisioning-Portals-and-Platform-APIs/
│   │   │   │   ├── 03-self-service-infrastructure-and-environment-provisioning.md
│   │   │   │   ├── 04-developer-portals-and-backstage-service-catalog.md
│   │   │   │   ├── 05-scaffolding-and-software-templates.md
│   │   │   │   ├── 06-platform-apis-with-crossplane-compositions.md
│   │   │   │   └── 10-platform-api-contracts-service-catalog-ownership-and-scorecards.md
│   │   │   ├── SC03-Tenant-Isolation-Governance-and-Secure-Platform-Lifecycle/
│   │   │   │   ├── 07-multi-tenancy-isolation-and-tenant-onboarding.md
│   │   │   │   ├── 09-platform-governance-deprecation-and-versioning.md
│   │   │   │   └── 11-self-service-golden-path-security-defaults-and-user-feedback.md
│   │   │   ├── PROMPT-Platform-Engineering-and-Internal-Developer-Platforms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-self-service-data-and-ml-platform-portal.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 16-Enterprise-DevOps-Architecture-and-Operating-Model/
│   │   │   ├── SC01-Operating-Model-Ownership-and-Change-Governance/
│   │   │   │   ├── 01-service-ownership-raci-and-platform-team-boundaries.md
│   │   │   │   └── 05-change-governance-audit-evidence-and-separation-of-duties.md
│   │   │   ├── SC02-Architecture-Requirements-Isolation-and-Technology-Selection/
│   │   │   │   ├── 02-requirements-nfrs-slo-risk-and-capacity-design.md
│   │   │   │   ├── 03-environment-isolation-and-network-identity-boundaries.md
│   │   │   │   └── 04-architecture-decisions-build-vs-buy-and-managed-services.md
│   │   │   ├── SC03-Migration-Cutover-and-Operational-Readiness/
│   │   │   │   ├── 06-migration-strangler-cutover-rollback-and-exit-strategy.md
│   │   │   │   └── 07-enterprise-reference-architectures-and-operational-readiness-review.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-enterprise-devops-architecture-and-operating-model-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 17-Enterprise-Production-Platform-Capstone/
│   │       ├── 01-requirements-and-platform-service-catalog.md
│   │       ├── 02-reproducible-infrastructure-and-gitops-bootstrap.md
│   │       ├── 03-secure-release-and-admission-gates.md
│   │       ├── 04-telemetry-slo-alert-and-load-test-validation.md
│   │       ├── 05-backup-restore-and-game-day.md
│   │       ├── 06-developer-onboarding-and-cost-report.md
│   │       ├── Projects/
│   │       │   ├── 01-enterprise-production-platform-capstone-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   └── README.md
├── 03-DevOps-for-ML-MLOps-AI-and-Agentic-AI/
│   ├── C01-AI Infrastructure, GPU and Training Platform Engineering/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Mastery-Gates/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisite-map.md
│   │   │   │   └── stage-completion-and-evidence-rubric.md
│   │   │   ├── SC02-Sandbox-Safety-and-Tooling-References/
│   │   │   │   ├── sandbox-budget-and-cleanup-policy.md
│   │   │   │   └── source-version-and-tooling-register.md
│   │   │   └── README.md
│   │   ├── 01-AI-Workload-Infrastructure-and-Artifact-Lifecycle/
│   │   │   ├── SC01-AI-Workload-Profiles-Resource-Sizing-and-Hosting-Boundaries/
│   │   │   │   ├── 01-ml-training-batch-online-inference-rag-and-agent-workload-profiles.md
│   │   │   │   ├── 03-cpu-gpu-memory-storage-network-sizing-and-compatibility.md
│   │   │   │   └── 07-managed-ai-vs-self-hosted-responsibility-and-exit-plan.md
│   │   │   ├── SC02-Reproducibility-Manifests-and-Artifact-Integrity/
│   │   │   │   ├── 02-code-data-model-config-and-runtime-version-manifest.md
│   │   │   │   └── 04-model-weights-artifact-store-integrity-and-license-evidence.md
│   │   │   ├── SC03-Model-Packaging-Cache-and-Registry-Promotion/
│   │   │   │   ├── 05-immutable-images-vs-external-model-artifacts-and-cache.md
│   │   │   │   └── 06-mlflow-registry-aliases-version-pinning-and-approval-boundary.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-ai-workload-infrastructure-and-artifact-lifecycle-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 02-GPU-Cluster-Operations-and-Accelerator-Runtime/
│   │   │   ├── SC01-Accelerator-Drivers-Runtime-and-Cluster-Integration/
│   │   │   │   ├── 01-gpu-drivers-container-toolkit-cuda-rocm-compatibility.md
│   │   │   │   └── 02-device-plugin-gpu-operator-and-node-feature-discovery.md
│   │   │   ├── SC02-GPU-Scheduling-Sharing-Isolation-and-Capacity/
│   │   │   │   ├── 03-gpu-resource-requests-node-pools-taints-and-topology.md
│   │   │   │   ├── 04-mig-time-slicing-and-isolation-tradeoffs.md
│   │   │   │   └── 08-gpu-capacity-quotas-and-spot-interruption.md
│   │   │   ├── SC03-GPU-Telemetry-Node-Lifecycle-and-Distributed-Diagnostics/
│   │   │   │   ├── 05-dcgm-exporter-gpu-health-memory-utilization-and-ecc.md
│   │   │   │   ├── 06-gpu-node-upgrades-drain-and-driver-rollback.md
│   │   │   │   └── 07-gpu-storage-networking-and-multi-node-nccl-diagnostics-awareness.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-gpu-cluster-operations-and-accelerator-runtime-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 03-Training-Job-Platform-and-Batch-Compute-Operations/
│   │       ├── SC01-Training-Execution-Models-and-Orchestration-Boundaries/
│   │       │   ├── 01-kubernetes-jobs-vs-kubeflow-trainer-ray-and-managed-training.md
│   │       │   └── 07-workflow-orchestrator-vs-cluster-scheduler-boundaries.md
│   │       ├── SC02-Queue-Admission-Distributed-Scheduling-and-Job-Isolation/
│   │       │   ├── 02-kueue-queues-quota-admission-fair-sharing-and-priority.md
│   │       │   ├── 03-distributed-job-gang-scheduling-and-topology-awareness.md
│   │       │   └── 06-job-isolation-resource-limits-and-cleanup.md
│   │       ├── SC03-Checkpoint-Recovery-and-Dataset-IO/
│   │       │   ├── 04-checkpoint-storage-resume-preemption-and-retry.md
│   │       │   └── 05-dataset-mounts-caching-and-throughput-monitoring.md
│   │       ├── Projects/
│   │       │   ├── 01-training-job-platform-and-batch-compute-operations-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C02-MLOps, Model Delivery and Inference Operations/
│   │   ├── 04-MLOps-Delivery-Infrastructure-and-Model-Release/
│   │   │   ├── SC01-ML-Delivery-Triggers-Reproducibility-and-Serving-Infrastructure/
│   │   │   │   ├── 01-ci-vs-cd-vs-continuous-training-trigger-boundaries.md
│   │   │   │   ├── 02-reproducible-training-environments-and-pipeline-artifacts.md
│   │   │   │   └── 06-batch-serving-and-online-serving-infrastructure.md
│   │   │   ├── SC02-Registry-Promotion-Data-Model-Evaluation-and-Feature-Contracts/
│   │   │   │   ├── 03-registry-artifact-integrity-and-promotion-approval.md
│   │   │   │   ├── 04-data-model-and-evaluation-contract-gates.md
│   │   │   │   └── 07-feature-store-registry-dependencies-and-consistency-checks.md
│   │   │   ├── SC03-Controlled-Release-Rollback-and-Promotion-Boundaries/
│   │   │   │   ├── 05-shadow-canary-champion-challenger-and-rollback.md
│   │   │   │   └── 08-deploy-infrastructure-without-automatic-promotion-of-retrained-models.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-mlops-delivery-infrastructure-and-model-release-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 05-AI-Inference-Serving-and-LLM-Runtime-Operations/
│   │       ├── SC01-Model-Serving-Runtimes-Readiness-and-Streaming-Transport/
│   │       │   ├── 01-model-server-runtime-vllm-triton-kserve-and-plain-containers.md
│   │       │   ├── 02-model-loading-readiness-warmup-and-cold-starts.md
│   │       │   └── 03-streaming-http-sse-timeouts-cancellation-and-load-balancing.md
│   │       ├── SC02-Inference-Capacity-Autoscaling-and-Performance-Telemetry/
│   │       │   ├── 04-queue-depth-concurrency-limits-keda-hpa-and-custom-metrics.md
│   │       │   ├── 05-ttft-inter-token-latency-token-throughput-and-tail-latency.md
│   │       │   └── 06-kv-cache-and-batching-operational-metrics-not-kernel-tuning.md
│   │       ├── SC03-Overload-Resilience-Model-Routing-and-Rollback/
│   │       │   ├── 07-gpu-oom-load-shedding-retries-and-degraded-mode.md
│   │       │   └── 08-model-routing-fallback-and-version-compatible-rollback.md
│   │       ├── Projects/
│   │       │   ├── 01-ai-inference-serving-and-llm-runtime-operations-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C03-RAG, Knowledge Platform and Agentic Runtime Operations/
│   │   ├── 06-RAG-and-Knowledge-Platform-Operations/
│   │   │   ├── SC01-Ingestion-Dependencies-and-Vector-Store-Durability/
│   │   │   │   ├── 01-document-ingestion-worker-and-vector-index-runtime-dependencies.md
│   │   │   │   └── 02-vector-store-persistence-backup-restore-and-capacity.md
│   │   │   ├── SC02-Index-Lifecycle-Migration-and-Recovery/
│   │   │   │   ├── 03-index-versioning-embedding-migration-and-dual-index-cutover.md
│   │   │   │   └── 06-reindex-failure-recovery-and-compatible-rollback.md
│   │   │   ├── SC03-Tenant-Access-Deletion-and-Retrieval-Service-Health/
│   │   │   │   ├── 04-tenant-isolation-acl-propagation-and-deletion-verification.md
│   │   │   │   └── 05-freshness-backlog-and-retrieval-service-health.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-rag-and-knowledge-platform-operations-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 07-Agentic-AI-Runtime-Deployment-and-Fleet-Operations/
│   │       ├── SC01-Agent-Execution-Architecture-Durable-Workflows-and-Tool-Servers/
│   │       │   ├── 01-agent-runtime-worker-queue-control-plane-and-state-store.md
│   │       │   ├── 02-durable-workflow-engine-temporal-or-equivalent-operations.md
│   │       │   └── 07-mcp-tool-server-deployment-health-versioning-and-isolation.md
│   │       ├── SC02-Version-Compatibility-Bounded-Execution-and-Worker-Recovery/
│   │       │   ├── 03-agent-version-prompt-tool-schema-and-state-compatibility.md
│   │       │   ├── 04-bounded-concurrency-timeout-retry-idempotency-and-compensation.md
│   │       │   └── 05-worker-rollout-draining-and-in-flight-workflow-recovery.md
│   │       ├── SC03-Tenant-Budgets-Kill-Switches-and-Human-Approval/
│   │       │   ├── 06-tenant-quotas-rate-limits-loop-budgets-and-kill-switch.md
│   │       │   └── 08-human-approval-enforcement-and-audit-evidence-at-runtime.md
│   │       ├── Projects/
│   │       │   ├── 01-agentic-ai-runtime-deployment-and-fleet-operations-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C04-AI DevSecOps, LLMOps, AgentOps and Reliability Engineering/
│   │   ├── 08-AI-Platform-Security-and-DevSecOps/
│   │   │   ├── SC01-Artifact-Provenance-and-Safe-Model-Loading/
│   │   │   │   ├── 01-model-and-dataset-artifact-provenance-sbom-and-ml-bom-awareness.md
│   │   │   │   └── 02-model-file-unsafe-deserialization-and-scan-verification.md
│   │   │   ├── SC02-Workload-Identity-Sandbox-Isolation-and-Policy-Enforcement/
│   │   │   │   ├── 03-workload-identity-tool-credentials-and-per-tenant-egress.md
│   │   │   │   ├── 04-sandbox-runtime-gvisor-kata-or-isolated-worker-boundaries.md
│   │   │   │   └── 05-least-privilege-policy-as-code-and-deny-by-default.md
│   │   │   ├── SC03-Tool-Abuse-Containment-Audit-and-Security-Regression/
│   │   │   │   ├── 06-prompt-injection-and-tool-abuse-operational-containment.md
│   │   │   │   ├── 07-redacted-audit-trails-data-retention-and-break-glass.md
│   │   │   │   └── 08-security-regression-gates-and-incident-revocation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-ai-platform-security-and-devsecops-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 09-LLMOps-AgentOps-and-AI-Reliability/
│   │       ├── SC01-GenAI-Telemetry-Task-Metrics-and-Privacy-Safe-Tracing/
│   │       │   ├── 01-otel-genai-semantic-convention-versioning-and-trace-correlation.md
│   │       │   ├── 02-token-usage-cost-latency-errors-and-task-success-metrics.md
│   │       │   └── 03-privacy-safe-traces-sampling-redaction-and-retention.md
│   │       ├── SC02-Quality-Evaluation-SLOs-and-Release-Evidence/
│   │       │   ├── 04-quality-eval-gate-contract-and-online-monitoring.md
│   │       │   ├── 05-quality-vs-availability-slos-and-error-budget-boundaries.md
│   │       │   └── 08-replay-shadow-and-staged-release-operational-evidence.md
│   │       ├── SC03-Provider-Resilience-and-Agent-Operational-Alerting/
│   │       │   ├── 06-provider-quota-failures-fallback-and-circuit-breaker-operations.md
│   │       │   └── 07-agent-loop-tool-failure-and-human-queue-alerts.md
│   │       ├── Projects/
│   │       │   ├── 01-llmops-agentops-and-ai-reliability-implementation.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       └── practice-questions.md
│   ├── C05-AI FinOps, Governed AIOps and Integrated Production Operations/
│   │   ├── 10-AI-Infrastructure-FinOps-and-Capacity-Engineering/
│   │   │   ├── SC01-AI-Unit-Economics-Metering-and-Cost-Allocation/
│   │   │   │   ├── 01-cost-per-training-run-model-endpoint-token-and-successful-task.md
│   │   │   │   └── 03-metering-provider-cost-reconciliation-and-tenant-allocation.md
│   │   │   ├── SC02-GPU-Efficiency-Quality-Matched-Capacity-and-Sustainability/
│   │   │   │   ├── 02-gpu-hours-utilization-idle-time-and-reserved-vs-spot.md
│   │   │   │   ├── 04-quality-matched-benchmarking-and-capacity-headroom.md
│   │   │   │   └── 07-energy-efficiency-and-sustainability-awareness.md
│   │   │   ├── SC03-Spend-Guardrails-Cost-Anomalies-and-Safe-Degradation/
│   │   │   │   ├── 05-budgets-quotas-max-replicas-and-token-limits.md
│   │   │   │   └── 06-cost-anomaly-alerts-and-safe-degradation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-ai-infrastructure-finops-and-capacity-engineering-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   ├── 11-Governed-AIOps-and-Operational-Automation/
│   │   │   ├── SC01-Deterministic-Automation-and-Read-Only-Diagnostics/
│   │   │   │   ├── 01-deterministic-monitoring-and-automation-before-llm.md
│   │   │   │   └── 02-read-only-diagnostics-evidence-collection-and-hypothesis.md
│   │   │   ├── SC02-Authorized-Change-Planning-Execution-and-Recovery/
│   │   │   │   ├── 03-policy-validated-change-plan-dry-run-and-approval.md
│   │   │   │   ├── 04-allowlisted-actions-short-lived-identity-and-blast-radius.md
│   │   │   │   └── 05-idempotent-remediation-verification-rollback-and-stop.md
│   │   │   ├── SC03-Audit-Human-Oversight-and-Remediation-Evaluation/
│   │   │   │   ├── 06-incident-audit-trails-human-override-and-replay.md
│   │   │   │   └── 07-evaluate-false-remediation-and-cost-with-synthetic-incidents.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-governed-aiops-and-operational-automation-implementation.md
│   │   │   │   ├── README.md
│   │   │   │   └── project-acceptance-and-evidence.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── guided-lab-and-independent-failure-drill.md
│   │   │   └── practice-questions.md
│   │   └── 12-Production-DevOps-Integrated-Capstone/
│   │       ├── 01-integrated-ai-platform-release-and-operational-evidence-standard.md
│   │       ├── 02-prerequisite-and-simulated-vs-real-workload-evidence-map.md
│   │       ├── PROMPT-Production-DevOps-Integrated-Capstone.md
│   │       ├── Projects/
│   │       │   ├── 01-production-data-platform-deployment.md
│   │       │   ├── 02-reliable-scheduled-pipeline-operations.md
│   │       │   ├── 03-production-ml-service-operations.md
│   │       │   ├── 04-end-to-end-production-devops-capstone.md
│   │       │   ├── README.md
│   │       │   └── project-acceptance-and-evidence.md
│   │       ├── README.md
│   │       ├── capstone-requirements.md
│   │       ├── completion-gate.md
│   │       ├── cost-and-reliability-rubric.md
│   │       ├── guided-lab-and-independent-failure-drill.md
│   │       ├── incident-and-recovery-rubric.md
│   │       ├── platform-and-delivery-rubric.md
│   │       ├── practice-questions.md
│   │       ├── production-readiness-checklist.md
│   │       └── security-and-release-rubric.md
│   └── README.md
├── DevOps.md
├── README.md
├── curriculum-dependency-and-boundary-map.md
├── freeze-and-maintenance-policy.md
├── learning-and-assessment-standard.md
├── original-path-migration-register.md
└── primary-source-and-version-register.md
```
