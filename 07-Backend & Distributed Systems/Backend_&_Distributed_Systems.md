# Backend & Distributed Systems — Project Tree

```text
07-Backend & Distributed Systems/
├── Category 1 — Core Backend Engineering/
│   ├── 00-Backend_and_Distributed_Systems-Overview/
│   │   ├── 01-scope-and-boundaries-with-stage-2-2e-3-and-the-ml-groups.md
│   │   ├── 02-prerequisite-map-from-the-roadmap.md
│   │   ├── 03-language-and-tooling-register.md
│   │   ├── 04-design-review-and-reporting-standards.md
│   │   ├── 05-completion-gate.md
│   │   ├── Projects/
│   │   │   ├── 01-service-skeleton-and-load-test-bootstrap.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── learning-plan.md
│   ├── 01-Backend-Engineering-Foundations-and-Service-Design/
│   │   ├── 01-what-a-backend-service-does.md
│   │   ├── 02-request-lifecycle-from-socket-to-response.md
│   │   ├── 03-project-structure-and-layered-architecture.md
│   │   ├── 04-dependency-injection-and-configuration.md
│   │   ├── 05-sync-vs-async-servers-and-concurrency-models.md
│   │   ├── 06-twelve-factor-principles.md
│   │   ├── 07-error-handling-validation-and-problem-details.md
│   │   ├── 08-python-fastapi-with-go-and-java-awareness.md
│   │   ├── Projects/
│   │   │   ├── 01-layered-fastapi-service-with-tests.md
│   │   │   ├── 02-twelve-factor-audit-of-an-existing-service.md
│   │   │   ├── 03-service-design-document.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 02-Networking-Fundamentals-for-System-Designers/
│   │   ├── 01-ip-tcp-and-udp-in-practice.md
│   │   ├── 02-dns-resolution-and-dns-based-routing.md
│   │   ├── 03-tls-handshakes-certificates-and-mtls.md
│   │   ├── 04-http-1-1-http-2-and-http-3-quic.md
│   │   ├── 05-load-balancers-l4-l7-and-reverse-proxies.md
│   │   ├── 06-cdns-and-edge-networks.md
│   │   ├── 07-long-lived-connections-websockets-and-webrtc.md
│   │   ├── 08-network-latency-bandwidth-and-geographic-effects.md
│   │   ├── 09-debugging-network-problems-in-services.md
│   │   ├── Projects/
│   │   │   ├── 01-dns-tls-and-http-trace-investigation.md
│   │   │   ├── 02-cdn-and-edge-caching-experiment.md
│   │   │   ├── 03-l4-vs-l7-load-balancer-lab.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 03-HTTP-and-REST-API-Design/
│   │   ├── 01-http-semantics-methods-status-codes-and-caching-headers.md
│   │   ├── 02-resource-modeling-and-url-design.md
│   │   ├── 03-pagination-filtering-and-sorting.md
│   │   ├── 04-idempotency-keys-and-safe-retries.md
│   │   ├── 05-api-versioning-and-deprecation.md
│   │   ├── 06-openapi-contracts-and-code-generation.md
│   │   ├── 07-error-models-and-consistency-conventions.md
│   │   ├── 08-bulk-partial-update-and-long-running-operation-patterns.md
│   │   ├── 09-api-documentation-and-developer-experience.md
│   │   ├── Projects/
│   │   │   ├── 01-resource-modeling-and-openapi-first-api.md
│   │   │   ├── 02-pagination-filtering-and-versioning-lab.md
│   │   │   ├── 03-api-review-checklist-and-linting.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 04-API-Protocols-Beyond-REST/
│   │   ├── 01-grpc-and-protocol-buffers.md
│   │   ├── 02-streaming-rpc-patterns.md
│   │   ├── 03-graphql-schemas-resolvers-and-n-plus-1.md
│   │   ├── 04-websockets-and-server-sent-events.md
│   │   ├── 05-webhooks-delivery-signing-and-retries.md
│   │   ├── 06-schema-evolution-and-compatibility-across-protocols.md
│   │   ├── 07-choosing-a-protocol.md
│   │   ├── Projects/
│   │   │   ├── 01-grpc-service-with-streaming.md
│   │   │   ├── 02-websocket-and-sse-live-feed.md
│   │   │   ├── 03-webhook-sender-and-receiver-with-signatures.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 05-API-Security-Authentication-and-Rate-Limiting/
│   │   ├── 01-authentication-vs-authorization.md
│   │   ├── 02-sessions-jwt-and-token-lifecycle.md
│   │   ├── 03-oauth2-and-openid-connect.md
│   │   ├── 04-rbac-abac-and-policy-engines.md
│   │   ├── 05-api-keys-and-service-to-service-auth.md
│   │   ├── 06-rate-limiting-quotas-and-throttling-algorithms.md
│   │   ├── 07-input-validation-and-injection-defenses.md
│   │   ├── 08-owasp-api-security-top-10.md
│   │   ├── 09-secrets-and-key-rotation-for-services.md
│   │   ├── Projects/
│   │   │   ├── 01-oauth2-oidc-login-and-token-validation.md
│   │   │   ├── 02-rate-limiter-and-abuse-protection.md
│   │   │   ├── 03-owasp-api-top-10-review.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 24-Low-Level-Design-and-Object-Oriented-Design/
│       ├── 01-solid-principles-and-clean-design.md
│       ├── 02-design-patterns-for-interviews.md
│       ├── 03-uml-class-and-sequence-diagrams.md
│       ├── 04-concurrency-primitives-in-design-problems.md
│       ├── 05-designing-extensible-and-testable-apis.md
│       ├── 06-case-parking-lot-elevator-and-vending-machine.md
│       ├── 07-case-lru-cache-rate-limiter-and-logger.md
│       ├── 08-case-chess-library-booking-and-splitwise.md
│       ├── Projects/
│       │   ├── 01-parking-lot-and-elevator-system-design.md
│       │   ├── 02-rate-limiter-cache-and-logger-libraries.md
│       │   ├── 03-concurrency-safe-bank-or-booking-module.md
│       │   └── README.md
│       └── README.md
├── Category 2 — Storage, Persistence and Retrieval Engineering/
│   ├── 06-Databases-for-Backend-Engineers/
│   │   ├── 01-relational-model-and-schema-design.md
│   │   ├── 02-indexes-btrees-and-query-plans.md
│   │   ├── 03-transactions-acid-and-isolation-anomalies.md
│   │   ├── 04-locking-deadlocks-and-optimistic-concurrency.md
│   │   ├── 05-connection-pooling-and-database-limits.md
│   │   ├── 06-schema-migrations-and-zero-downtime-changes.md
│   │   ├── 07-read-replicas-and-replication-lag.md
│   │   ├── 08-choosing-between-sql-and-nosql-stores.md
│   │   ├── Projects/
│   │   │   ├── 01-query-tuning-with-explain-on-a-real-schema.md
│   │   │   ├── 02-isolation-anomaly-reproduction.md
│   │   │   ├── 03-zero-downtime-migration-rehearsal.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 07-Storage-Engine-Internals-and-Distributed-Databases/
│   │   ├── 01-b-trees-vs-lsm-trees-and-write-amplification.md
│   │   ├── 02-write-ahead-logs-checkpoints-and-recovery.md
│   │   ├── 03-mvcc-and-snapshot-isolation-internals.md
│   │   ├── 04-columnar-and-row-storage-engines-compared.md
│   │   ├── 05-dynamo-style-and-wide-column-stores.md
│   │   ├── 06-newsql-and-globally-distributed-databases-spanner-and-cockroachdb.md
│   │   ├── 07-object-storage-design-and-erasure-coding.md
│   │   ├── 08-choosing-a-distributed-database-for-a-workload.md
│   │   ├── Projects/
│   │   │   ├── 01-lsm-tree-key-value-store-from-scratch.md
│   │   │   ├── 02-write-ahead-log-and-crash-recovery-lab.md
│   │   │   ├── 03-dynamo-style-store-with-tunable-quorums.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 08-Persistence-Patterns-and-Data-Access-Design/
│   │   ├── 01-orm-vs-query-builder-vs-raw-sql.md
│   │   ├── 02-repository-and-unit-of-work-patterns.md
│   │   ├── 03-n-plus-1-and-access-pattern-optimization.md
│   │   ├── 04-multi-tenancy-models.md
│   │   ├── 05-soft-delete-audit-trails-and-temporal-data.md
│   │   ├── 06-file-and-blob-storage-from-services.md
│   │   ├── 07-search-integration-with-elasticsearch-or-opensearch.md
│   │   ├── 08-data-retention-deletion-and-privacy-in-services.md
│   │   ├── Projects/
│   │   │   ├── 01-repository-and-unit-of-work-implementation.md
│   │   │   ├── 02-multi-tenant-data-isolation-prototype.md
│   │   │   ├── 03-soft-delete-audit-and-retention-design.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 09-Search-and-Indexing-Internals/
│   │   ├── 01-inverted-indexes-and-text-analysis.md
│   │   ├── 02-ranking-tf-idf-bm25-and-relevance-signals.md
│   │   ├── 03-distributed-search-sharding-and-replication.md
│   │   ├── 04-autocomplete-and-typeahead-structures.md
│   │   ├── 05-geospatial-indexing-geohash-quadtree-and-s2.md
│   │   ├── 06-vector-indexes-hnsw-and-ivf-for-backend-engineers.md
│   │   ├── 07-index-freshness-and-near-real-time-updates.md
│   │   ├── Projects/
│   │   │   ├── 01-inverted-index-and-bm25-search-engine.md
│   │   │   ├── 02-autocomplete-with-tries-and-prefix-indexes.md
│   │   │   ├── 03-geospatial-index-with-geohash-and-quadtree.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 10-Probabilistic-Data-Structures-and-ID-Generation/
│   │   ├── 01-bloom-filters-and-cuckoo-filters.md
│   │   ├── 02-count-min-sketch-and-heavy-hitters.md
│   │   ├── 03-hyperloglog-and-cardinality-estimation.md
│   │   ├── 04-consistent-hashing-and-rendezvous-hashing.md
│   │   ├── 05-unique-id-generation-uuid-ulid-and-snowflake.md
│   │   ├── 06-sequence-allocation-and-ordering-guarantees.md
│   │   ├── 07-sampling-reservoirs-and-approximate-aggregation.md
│   │   ├── Projects/
│   │   │   ├── 01-bloom-filter-and-count-min-sketch-in-a-service.md
│   │   │   ├── 02-snowflake-style-id-generator.md
│   │   │   ├── 03-hyperloglog-unique-counter-at-scale.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 11-Caching-Strategies-and-Systems/
│       ├── 01-why-and-where-to-cache.md
│       ├── 02-cache-aside-read-through-write-through-and-write-behind.md
│       ├── 03-eviction-policies-and-sizing.md
│       ├── 04-redis-data-structures-and-persistence.md
│       ├── 05-cache-invalidation-and-consistency.md
│       ├── 06-cache-stampede-hot-keys-and-thundering-herd.md
│       ├── 07-distributed-caches-and-consistent-hashing.md
│       ├── 08-http-caching-cdns-and-edge-caching.md
│       ├── 09-measuring-cache-effectiveness.md
│       ├── Projects/
│       │   ├── 01-cache-aside-service-with-stampede-protection.md
│       │   ├── 02-cdn-and-http-cache-header-experiment.md
│       │   ├── 03-cache-invalidation-failure-study.md
│       │   └── README.md
│       └── README.md
├── Category 3 — Asynchronous Processing and Event-Driven Systems/
│   ├── 12-Queues-Messaging-and-Event-Streaming/
│   │   ├── 01-queues-vs-topics-vs-streams.md
│   │   ├── 02-rabbitmq-sqs-and-pubsub-models.md
│   │   ├── 03-kafka-for-service-integration.md
│   │   ├── 04-delivery-guarantees-and-idempotent-consumers.md
│   │   ├── 05-ordering-partitioning-and-consumer-groups.md
│   │   ├── 06-retries-backoff-and-dead-letter-queues.md
│   │   ├── 07-backpressure-and-load-leveling.md
│   │   ├── 08-message-schemas-and-contract-evolution.md
│   │   ├── 09-queue-monitoring-lag-and-capacity.md
│   │   ├── Projects/
│   │   │   ├── 01-work-queue-with-retries-and-dead-letters.md
│   │   │   ├── 02-kafka-vs-rabbitmq-vs-sqs-comparison.md
│   │   │   ├── 03-ordering-and-duplicate-delivery-lab.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 13-Batch-and-Stream-Processing-Systems/
│   │   ├── 01-mapreduce-model-and-its-successors.md
│   │   ├── 02-batch-processing-design-and-failure-recovery.md
│   │   ├── 03-stream-processing-windows-and-watermarks.md
│   │   ├── 04-stateful-streaming-and-checkpointing.md
│   │   ├── 05-exactly-once-processing-in-practice.md
│   │   ├── 06-lambda-kappa-and-unified-architectures.md
│   │   ├── 07-real-time-analytics-and-materialized-views.md
│   │   ├── 08-choosing-between-batch-micro-batch-and-streaming.md
│   │   ├── Projects/
│   │   │   ├── 01-mapreduce-style-batch-job-from-scratch.md
│   │   │   ├── 02-windowed-streaming-aggregation-with-late-data.md
│   │   │   ├── 03-lambda-vs-kappa-design-comparison.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 14-Background-Jobs-Scheduling-and-Workflow-Engines/
│       ├── 01-background-job-architecture.md
│       ├── 02-task-queues-in-python.md
│       ├── 03-scheduling-cron-and-distributed-schedulers.md
│       ├── 04-idempotent-and-resumable-jobs.md
│       ├── 05-durable-execution-and-workflow-engines.md
│       ├── 06-long-running-tasks-and-progress-reporting.md
│       ├── 07-job-priorities-fairness-and-isolation.md
│       ├── 08-failure-handling-and-poison-messages.md
│       ├── Projects/
│       │   ├── 01-celery-or-arq-job-system-with-observability.md
│       │   ├── 02-durable-workflow-with-temporal.md
│       │   ├── 03-scheduler-and-duplicate-run-protection.md
│       │   └── README.md
│       └── README.md
├── Category 4 — Distributed Systems Engineering/
│   ├── 15-Distributed-Systems-Fundamentals/
│   │   ├── 01-why-distributed-systems-are-hard.md
│   │   ├── 02-failure-models-and-network-partitions.md
│   │   ├── 03-time-clocks-and-ordering.md
│   │   ├── 04-cap-pacelc-and-consistency-models.md
│   │   ├── 05-idempotency-and-at-least-once-reality.md
│   │   ├── 06-timeouts-retries-and-failure-detection.md
│   │   ├── 07-leader-election-and-coordination-services.md
│   │   ├── 08-reasoning-about-correctness.md
│   │   ├── 09-fallacies-of-distributed-computing.md
│   │   ├── Projects/
│   │   │   ├── 01-failure-injection-on-a-three-node-service.md
│   │   │   ├── 02-logical-clocks-and-ordering-simulation.md
│   │   │   ├── 03-consistency-anomaly-catalog.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 16-Replication-Partitioning-and-Consensus/
│   │   ├── 01-replication-strategies.md
│   │   ├── 02-quorums-and-tunable-consistency.md
│   │   ├── 03-partitioning-sharding-and-rebalancing.md
│   │   ├── 04-consistent-hashing.md
│   │   ├── 05-consensus-paxos-and-raft.md
│   │   ├── 06-conflict-resolution-crdts-and-vector-clocks.md
│   │   ├── 07-how-real-systems-apply-these-ideas.md
│   │   ├── 08-operating-replicated-and-sharded-systems.md
│   │   ├── Projects/
│   │   │   ├── 01-raft-implementation-walkthrough.md
│   │   │   ├── 02-consistent-hashing-and-rebalancing-simulator.md
│   │   │   ├── 03-replication-lag-and-failover-drill.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 17-Distributed-Coordination-Locks-and-Collaborative-Data/
│       ├── 01-coordination-services-zookeeper-etcd-and-consul.md
│       ├── 02-distributed-locks-leases-and-fencing-tokens.md
│       ├── 03-leader-election-and-membership-gossip.md
│       ├── 04-operational-transformation-and-crdts-for-collaboration.md
│       ├── 05-presence-and-real-time-state-sync.md
│       ├── 06-optimistic-and-pessimistic-concurrency-at-scale.md
│       ├── 07-hot-spot-and-contention-handling-ticketing-and-inventory.md
│       ├── Projects/
│       │   ├── 01-distributed-lock-with-fencing-tokens.md
│       │   ├── 02-collaborative-text-editor-with-crdt-or-ot.md
│       │   ├── 03-leader-election-with-etcd-or-zookeeper.md
│       │   └── README.md
│       └── README.md
├── Category 5 — Microservices and Distributed Application Architecture/
│   ├── 18-Microservices-Architecture-and-Service-Decomposition/
│   │   ├── 01-monolith-modular-monolith-and-microservices.md
│   │   ├── 02-domain-driven-design-and-bounded-contexts.md
│   │   ├── 03-service-boundaries-and-ownership.md
│   │   ├── 04-data-ownership-and-database-per-service.md
│   │   ├── 05-strangler-fig-and-incremental-migration.md
│   │   ├── 06-shared-libraries-contracts-and-monorepos.md
│   │   ├── 07-team-topology-and-conways-law.md
│   │   ├── 08-when-not-to-use-microservices.md
│   │   ├── Projects/
│   │   │   ├── 01-monolith-to-services-decomposition-plan.md
│   │   │   ├── 02-bounded-contexts-and-context-map.md
│   │   │   ├── 03-modular-monolith-vs-microservices-decision-record.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 19-Service-Communication-and-Resilience-Patterns/
│   │   ├── 01-synchronous-vs-asynchronous-communication.md
│   │   ├── 02-service-discovery-and-load-balancing.md
│   │   ├── 03-api-gateways-and-backends-for-frontends.md
│   │   ├── 04-timeouts-retries-and-exponential-backoff-with-jitter.md
│   │   ├── 05-circuit-breakers-and-bulkheads.md
│   │   ├── 06-rate-limiting-load-shedding-and-backpressure.md
│   │   ├── 07-graceful-degradation-and-fallbacks.md
│   │   ├── 08-service-mesh-in-context-with-stage-2e.md
│   │   ├── 09-contract-testing-between-services.md
│   │   ├── Projects/
│   │   │   ├── 01-resilient-client-with-circuit-breaker-and-bulkheads.md
│   │   │   ├── 02-api-gateway-with-routing-and-auth.md
│   │   │   ├── 03-retry-storm-reproduction-and-fix.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 20-Distributed-Data-Consistency-Sagas-and-Event-Sourcing/
│       ├── 01-why-distributed-transactions-are-avoided.md
│       ├── 02-two-phase-commit-and-its-limits.md
│       ├── 03-sagas-orchestration-vs-choreography.md
│       ├── 04-transactional-outbox-and-inbox-patterns.md
│       ├── 05-cqrs-and-read-models.md
│       ├── 06-event-sourcing-and-snapshots.md
│       ├── 07-eventual-consistency-in-user-experience.md
│       ├── 08-exactly-once-effects-with-idempotency.md
│       ├── 09-data-reconciliation-and-repair.md
│       ├── Projects/
│       │   ├── 01-saga-orchestrator-for-an-order-flow.md
│       │   ├── 02-transactional-outbox-with-debezium.md
│       │   ├── 03-cqrs-and-event-sourcing-prototype.md
│       │   └── README.md
│       └── README.md
├── Category 6 — Scalability, Reliability and Production Operations/
│   ├── 21-Scalability-Load-Balancing-and-Capacity-Planning/
│   │   ├── 01-scaling-vertically-and-horizontally.md
│   │   ├── 02-stateless-services-and-session-handling.md
│   │   ├── 03-load-balancers-l4-l7-and-algorithms.md
│   │   ├── 04-load-testing-with-locust-and-k6.md
│   │   ├── 05-queueing-theory-for-capacity-planning.md
│   │   ├── 06-bottleneck-analysis-and-profiling-services.md
│   │   ├── 07-autoscaling-policies-and-their-failure-modes.md
│   │   ├── 08-multi-region-and-latency-aware-routing.md
│   │   ├── 09-cost-aware-scaling.md
│   │   ├── Projects/
│   │   │   ├── 01-load-test-and-bottleneck-hunt.md
│   │   │   ├── 02-horizontal-scaling-and-load-balancer-experiment.md
│   │   │   ├── 03-capacity-model-with-queueing-theory.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 22-Observability-and-Reliability-for-Backend-Services/
│   │   ├── 01-structured-logging-and-correlation-ids.md
│   │   ├── 02-metrics-red-use-and-golden-signals.md
│   │   ├── 03-distributed-tracing-with-opentelemetry.md
│   │   ├── 04-slis-slos-and-error-budgets-for-apis.md
│   │   ├── 05-alerting-that-pages-for-the-right-reasons.md
│   │   ├── 06-health-checks-readiness-and-graceful-shutdown.md
│   │   ├── 07-debugging-production-issues.md
│   │   ├── 08-chaos-and-resilience-testing-for-services.md
│   │   ├── Projects/
│   │   │   ├── 01-service-with-metrics-logs-and-traces.md
│   │   │   ├── 02-slo-and-error-budget-for-an-api.md
│   │   │   ├── 03-incident-game-day-and-postmortem.md
│   │   │   └── README.md
│   │   └── README.md
│   └── 23-Backend-Delivery-Configuration-and-Operations/
│       ├── 01-containerizing-and-deploying-backend-services.md
│       ├── 02-configuration-secrets-and-environment-management.md
│       ├── 03-feature-flags-and-dark-launches.md
│       ├── 04-blue-green-canary-and-rolling-releases.md
│       ├── 05-backward-compatible-releases-and-rollbacks.md
│       ├── 06-database-and-api-change-coordination.md
│       ├── 07-runbooks-and-on-call-practice.md
│       ├── 08-service-templates-and-golden-paths.md
│       ├── Projects/
│       │   ├── 01-blue-green-and-canary-release-of-a-service.md
│       │   ├── 02-feature-flag-system-with-kill-switch.md
│       │   ├── 03-runbook-and-on-call-handbook.md
│       │   └── README.md
│       └── README.md
├── Category 7 — AI, LLM and Agentic Backend Engineering/
│   ├── 25-Backend-Architecture-for-AI-and-LLM-Applications/
│   │   ├── 01-how-ai-workloads-change-backend-design.md
│   │   ├── 02-streaming-responses-sse-and-websockets-for-llms.md
│   │   ├── 03-async-inference-queues-and-job-patterns.md
│   │   ├── 04-rate-limiting-quotas-and-token-budgets.md
│   │   ├── 05-caching-for-llm-and-embedding-workloads.md
│   │   ├── 06-vector-database-integration-and-hybrid-retrieval-services.md
│   │   ├── 07-rag-service-architecture-and-permission-aware-retrieval.md
│   │   ├── 08-multi-tenant-ai-services-and-data-isolation.md
│   │   ├── 09-timeouts-fallbacks-and-model-routing.md
│   │   ├── 10-llm-gateway-design-and-provider-failover.md
│   │   ├── 11-observability-and-cost-tracking-for-ai-services.md
│   │   ├── 12-prompt-and-model-versioning-in-services.md
│   │   ├── Projects/
│   │   │   ├── 01-streaming-llm-api-with-backpressure-and-cancellation.md
│   │   │   ├── 02-async-inference-job-service.md
│   │   │   ├── 03-token-budget-rate-limiting-and-cost-metering.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 26-LLM-Serving-and-Inference-Infrastructure-Design/
│   │   ├── 01-gpu-hardware-and-memory-constraints-for-serving.md
│   │   ├── 02-continuous-batching-and-scheduling.md
│   │   ├── 03-kv-cache-prefix-caching-and-memory-management.md
│   │   ├── 04-tensor-and-pipeline-parallel-inference.md
│   │   ├── 05-speculative-decoding-and-latency-techniques.md
│   │   ├── 06-autoscaling-and-cold-starts-for-gpu-workloads.md
│   │   ├── 07-multi-model-and-multi-adapter-serving.md
│   │   ├── 08-batch-vs-online-vs-streaming-inference-design.md
│   │   ├── 09-capacity-planning-and-cost-per-token-economics.md
│   │   ├── 10-training-infrastructure-overview-for-system-designers.md
│   │   ├── Projects/
│   │   │   ├── 01-batching-and-kv-cache-capacity-model.md
│   │   │   ├── 02-multi-model-gpu-serving-and-autoscaling-design.md
│   │   │   ├── 03-slo-driven-llm-serving-benchmark.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 27-Agentic-System-Architecture-and-Operations/
│   │   ├── 01-agent-runtime-architecture-and-the-agent-loop-as-a-service.md
│   │   ├── 02-agent-state-memory-stores-and-context-management.md
│   │   ├── 03-durable-execution-for-long-running-agents.md
│   │   ├── 04-tool-registries-mcp-servers-and-tool-gateways.md
│   │   ├── 05-sandboxing-and-least-privilege-for-tool-execution.md
│   │   ├── 06-multi-agent-orchestration-and-messaging-patterns.md
│   │   ├── 07-human-in-the-loop-approval-and-escalation-flows.md
│   │   ├── 08-agent-budgets-circuit-breakers-and-runaway-protection.md
│   │   ├── 09-tracing-replay-and-debugging-agent-runs.md
│   │   ├── 10-scaling-agent-fleets-queues-concurrency-and-isolation.md
│   │   ├── Projects/
│   │   │   ├── 01-durable-agent-runtime-with-state-and-recovery.md
│   │   │   ├── 02-tool-sandbox-and-permission-service.md
│   │   │   ├── 03-multi-agent-orchestrator-with-human-approval.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 28-AI-Platform-Data-Pipelines-and-Learning-Loops/
│   │   ├── 01-ml-system-architecture-training-serving-and-feedback.md
│   │   ├── 02-feature-stores-and-training-serving-skew.md
│   │   ├── 03-data-and-model-versioning-lineage-and-registries.md
│   │   ├── 04-batch-and-real-time-prediction-pipelines.md
│   │   ├── 05-drift-detection-and-performance-monitoring.md
│   │   ├── 06-retraining-pipelines-and-safe-rollout.md
│   │   ├── 07-feedback-loops-labeling-and-human-review-systems.md
│   │   ├── 08-experimentation-and-ab-testing-infrastructure.md
│   │   ├── 09-cost-governance-and-finops-for-ai-platforms.md
│   │   ├── Projects/
│   │   │   ├── 01-feature-store-and-online-offline-consistency-lab.md
│   │   │   ├── 02-drift-monitoring-and-retraining-trigger-design.md
│   │   │   ├── 03-model-registry-and-safe-rollout-pipeline.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 38-Enterprise-Application-Integration-for-Agents/
│   │   ├── 01-enterprise-application-integration-architecture.md
│   │   ├── 02-connector-contracts-adapters-and-capability-manifests.md
│   │   ├── 03-crm-erp-hrms-itsm-and-document-system-integration-patterns.md
│   │   ├── 04-oauth-consent-scopes-and-enterprise-connector-authorization.md
│   │   ├── 05-api-pagination-rate-limits-and-provider-quota-management.md
│   │   ├── 06-webhooks-event-subscriptions-and-signature-validation.md
│   │   ├── 07-data-mapping-normalization-and-schema-evolution.md
│   │   ├── 08-polling-incremental-sync-and-reconciliation.md
│   │   ├── 09-idempotent-business-actions-and-duplicate-prevention.md
│   │   ├── 10-long-running-business-transactions-and-saga-orchestration.md
│   │   ├── 11-compensation-rollback-and-partial-failure-recovery.md
│   │   ├── 12-human-approval-before-high-impact-enterprise-actions.md
│   │   ├── 13-connector-health-versioning-and-deprecation.md
│   │   ├── 14-enterprise-connector-audit-and-operational-support.md
│   │   ├── Projects/
│   │   │   ├── 01-enterprise-connector-framework-for-agents.md
│   │   │   ├── 02-crm-erp-and-ticketing-workflow-integration.md
│   │   │   ├── 03-idempotent-business-action-and-compensation-engine.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Enterprise-Application-Integration-for-Agents.md
│   ├── 39-Agent-Platform-Control-Plane-and-Fleet-Operations/
│   │   ├── 01-agent-platform-as-a-product-and-reference-architecture.md
│   │   ├── 02-agent-registry-discovery-and-lifecycle-management.md
│   │   ├── 03-agent-specification-manifests-and-configuration-schema.md
│   │   ├── 04-agent-control-plane-and-runtime-data-plane-boundaries.md
│   │   ├── 05-centralized-agent-policy-and-configuration-management.md
│   │   ├── 06-tool-registry-approval-versioning-and-deprecation.md
│   │   ├── 07-agent-build-package-sign-and-release-workflows.md
│   │   ├── 08-agent-deployment-environments-and-promotion.md
│   │   ├── 09-canary-rollout-shadow-testing-and-rollback-for-agents.md
│   │   ├── 10-agent-fleet-scheduling-concurrency-and-capacity-management.md
│   │   ├── 11-agent-queue-priority-backpressure-and-fair-scheduling.md
│   │   ├── 12-agent-state-memory-and-artifact-tenancy-isolation.md
│   │   ├── 13-per-tenant-identity-policy-budget-and-quota-management.md
│   │   ├── 14-agent-platform-observability-and-standardized-telemetry.md
│   │   ├── 15-agent-platform-slos-and-service-health.md
│   │   ├── 16-self-service-templates-golden-paths-and-developer-portal.md
│   │   ├── 17-platform-apis-sdk-and-developer-experience.md
│   │   ├── 18-platform-adoption-onboarding-and-support-model.md
│   │   ├── 19-agent-platform-governance-versioning-and-deprecation.md
│   │   ├── 20-agent-fleet-cost-allocation-and-finops.md
│   │   ├── 21-agent-platform-backup-disaster-recovery-and-regional-resilience.md
│   │   ├── 22-agent-platform-security-audit-and-compliance-evidence.md
│   │   ├── Projects/
│   │   │   ├── 01-agent-platform-control-plane-prototype.md
│   │   │   ├── 02-self-service-agent-deployment-portal.md
│   │   │   ├── 03-multi-tenant-agent-fleet-and-budget-governance.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Agent-Platform-Control-Plane-and-Fleet-Operations.md
│   └── 40-Real-Time-Multimodal-Agent-Backend-Systems/
│       ├── 01-real-time-multimodal-backend-reference-architecture.md
│       ├── 02-session-gateway-and-conversation-session-lifecycle.md
│       ├── 03-webrtc-telephony-and-streaming-transport-integration.md
│       ├── 04-audio-ingress-buffering-and-stream-backpressure.md
│       ├── 05-streaming-transcription-and-speech-generation-services.md
│       ├── 06-low-latency-event-routing-and-partial-response-delivery.md
│       ├── 07-turn-taking-interruption-and-cancellation-protocols.md
│       ├── 08-live-tool-execution-and-session-state-coordination.md
│       ├── 09-session-affinity-reconnection-and-resume-semantics.md
│       ├── 10-provider-failover-and-degraded-mode-operation.md
│       ├── 11-real-time-latency-budgets-and-end-to-end-tracing.md
│       ├── 12-audio-video-session-security-and-consent-enforcement.md
│       ├── 13-recording-transcript-retention-and-data-deletion.md
│       ├── 14-concurrency-capacity-and-load-testing-for-live-sessions.md
│       ├── 15-live-session-observability-and-quality-slos.md
│       ├── Projects/
│       │   ├── 01-real-time-voice-agent-session-gateway.md
│       │   ├── 02-streaming-audio-and-tool-execution-orchestrator.md
│       │   ├── 03-live-session-failover-and-recovery.md
│       │   └── README.md
│       ├── README.md
│       ├── practice-questions.md
│       └── roadmap-Real-Time-Multimodal-Agent-Backend-Systems.md
├── Category 8 — AI and Agentic Security Engineering/
│   ├── 29-AI-Safety-Guardrails-and-Quality-Monitoring-Systems/
│   │   ├── 01-threat-model-for-ai-and-agent-systems.md
│   │   ├── 02-prompt-injection-and-data-exfiltration-defenses.md
│   │   ├── 03-guardrail-and-moderation-service-architecture.md
│   │   ├── 04-pii-handling-and-privacy-in-ai-pipelines.md
│   │   ├── 05-online-evaluation-and-llm-as-judge-in-production.md
│   │   ├── 06-hallucination-refusal-and-safety-metrics-and-alerting.md
│   │   ├── 07-eval-gated-releases-and-regression-testing-for-ai.md
│   │   ├── 08-incident-response-for-ai-failures.md
│   │   ├── 09-audit-logs-compliance-and-governance-evidence.md
│   │   ├── Projects/
│   │   │   ├── 01-guardrail-service-with-input-and-output-policies.md
│   │   │   ├── 02-production-llm-quality-monitor-with-judge-audit.md
│   │   │   ├── 03-prompt-injection-defense-architecture.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 35-Agent-Identity-and-Delegated-Authorization/
│   │   ├── 01-human-agent-service-and-workload-identities.md
│   │   ├── 02-non-human-identity-lifecycle-and-ownership.md
│   │   ├── 03-agent-registration-and-identity-provisioning.md
│   │   ├── 04-oauth-2-and-openid-connect-for-agent-integrations.md
│   │   ├── 05-on-behalf-of-and-delegated-authorization-flows.md
│   │   ├── 06-token-audience-scope-purpose-and-resource-restrictions.md
│   │   ├── 07-short-lived-credentials-rotation-and-secret-brokering.md
│   │   ├── 08-identity-propagation-across-agent-tool-and-service-calls.md
│   │   ├── 09-per-action-authorization-and-policy-enforcement-points.md
│   │   ├── 10-time-of-check-time-of-use-and-stale-authorization.md
│   │   ├── 11-credential-revocation-session-termination-and-emergency-disablement.md
│   │   ├── 12-confused-deputy-privilege-escalation-and-delegation-abuse.md
│   │   ├── 13-agent-identity-audit-and-access-review.md
│   │   ├── 14-multi-tenant-agent-identity-isolation.md
│   │   ├── Projects/
│   │   │   ├── 01-agent-identity-provider-and-registry-integration.md
│   │   │   ├── 02-delegated-oauth-authorization-service.md
│   │   │   ├── 03-per-action-policy-enforcement-and-revocation.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Agent-Identity-and-Delegated-Authorization.md
│   ├── 36-Secure-Inter-Agent-Communication/
│   │   ├── 01-inter-agent-communication-threat-model.md
│   │   ├── 02-agent-discovery-registration-and-trust-establishment.md
│   │   ├── 03-mutual-authentication-and-service-identity.md
│   │   ├── 04-signed-messages-integrity-and-provenance.md
│   │   ├── 05-replay-protection-nonces-expiry-and-sequence-numbers.md
│   │   ├── 06-message-schema-validation-and-version-compatibility.md
│   │   ├── 07-sender-recipient-and-purpose-bound-authorization.md
│   │   ├── 08-secure-agent-handoffs-and-delegation-context.md
│   │   ├── 09-broker-security-topic-acls-and-consumer-isolation.md
│   │   ├── 10-message-delivery-ordering-deduplication-and-idempotency.md
│   │   ├── 11-trace-correlation-and-end-to-end-message-audit.md
│   │   ├── 12-agent-compromise-isolation-and-trust-revocation.md
│   │   ├── Projects/
│   │   │   ├── 01-authenticated-agent-messaging-service.md
│   │   │   ├── 02-signed-message-replay-protection-and-schema-validation.md
│   │   │   ├── 03-secure-agent-handoff-over-message-broker.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Secure-Inter-Agent-Communication.md
│   └── 37-Agent-Runtime-Security-and-Containment/
│       ├── 01-agent-runtime-threat-model-and-security-boundaries.md
│       ├── 02-per-run-execution-environments-and-isolation-models.md
│       ├── 03-container-and-microvm-isolation-for-agent-workloads.md
│       ├── 04-filesystem-process-and-system-call-restrictions.md
│       ├── 05-network-egress-dns-and-internal-service-restrictions.md
│       ├── 06-resource-quotas-cpu-memory-time-and-process-limits.md
│       ├── 07-browser-and-computer-use-sandbox-architecture.md
│       ├── 08-secrets-isolation-and-model-context-separation.md
│       ├── 09-runtime-policy-enforcement-outside-the-model.md
│       ├── 10-tool-execution-brokers-and-capability-boundaries.md
│       ├── 11-emergency-stop-agent-suspension-and-run-cancellation.md
│       ├── 12-credential-network-and-tool-revocation-as-one-response.md
│       ├── 13-runtime-telemetry-forensics-and-evidence-preservation.md
│       ├── 14-sandbox-escape-and-defense-in-depth-testing.md
│       ├── Projects/
│       │   ├── 01-isolated-agent-execution-runtime.md
│       │   ├── 02-network-egress-and-filesystem-policy-enforcement.md
│       │   ├── 03-agent-kill-switch-and-credential-revocation-drill.md
│       │   └── README.md
│       ├── README.md
│       ├── practice-questions.md
│       └── roadmap-Agent-Runtime-Security-and-Containment.md
├── Category 9 — System Design, Interview Preparation and Integrated Capstones/
│   ├── 30-System-Design-Method-Estimation-and-Communication/
│   │   ├── 01-interview-formats-at-big-tech-and-ai-labs.md
│   │   ├── 02-requirements-clarification-and-scoping.md
│   │   ├── 03-back-of-the-envelope-estimation.md
│   │   ├── 04-a-reusable-design-framework.md
│   │   ├── 05-api-data-model-and-capacity-first-design.md
│   │   ├── 06-identifying-bottlenecks-and-failure-modes.md
│   │   ├── 07-trade-off-reasoning-and-defending-choices.md
│   │   ├── 08-diagramming-and-whiteboard-communication.md
│   │   ├── Projects/
│   │   │   ├── 01-estimation-drills-and-latency-numbers-sheet.md
│   │   │   ├── 02-design-template-and-review-checklist.md
│   │   │   ├── 03-timed-mock-design-sessions.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 31-Classic-System-Design-Case-Studies/
│   │   ├── 01-case-url-shortener-and-id-generation.md
│   │   ├── 02-case-rate-limiter-and-api-gateway.md
│   │   ├── 03-case-notification-and-messaging-system.md
│   │   ├── 04-case-news-feed-and-timeline.md
│   │   ├── 05-case-chat-and-whatsapp-style-messaging.md
│   │   ├── 06-case-video-streaming-youtube-and-netflix.md
│   │   ├── 07-case-collaborative-editing-google-docs.md
│   │   ├── 08-case-maps-and-proximity-search.md
│   │   ├── 09-case-web-crawler.md
│   │   ├── 10-case-distributed-key-value-store.md
│   │   ├── 11-case-distributed-lock-and-leader-election-service.md
│   │   ├── 12-case-metrics-and-monitoring-system.md
│   │   ├── 13-case-ticket-booking-and-inventory-reservation.md
│   │   ├── 14-case-e-commerce-checkout-and-order-management.md
│   │   ├── 15-case-payments-ledger-and-upi-style-flow.md
│   │   ├── 16-case-ride-or-delivery-dispatch-backend.md
│   │   ├── 17-case-search-and-autocomplete-service.md
│   │   ├── 18-case-file-storage-and-sync-service.md
│   │   ├── Projects/
│   │   │   ├── 01-chat-and-presence-system-design.md
│   │   │   ├── 02-video-streaming-platform-design.md
│   │   │   ├── 03-collaborative-document-editor-design.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 32-AI-and-ML-System-Design-Case-Studies/
│   │   ├── 01-case-chatgpt-style-chat-service-at-scale.md
│   │   ├── 02-case-enterprise-rag-with-permissions.md
│   │   ├── 03-case-agent-platform-with-tools-and-memory.md
│   │   ├── 04-case-llm-gateway-and-multi-provider-routing.md
│   │   ├── 05-case-recommendation-system.md
│   │   ├── 06-case-ads-ranking-and-auction-system.md
│   │   ├── 07-case-search-ranking-and-retrieval-pipeline.md
│   │   ├── 08-case-fraud-and-anomaly-detection-system.md
│   │   ├── 09-case-llm-training-and-fine-tuning-platform.md
│   │   ├── 10-case-model-serving-and-inference-platform.md
│   │   ├── Projects/
│   │   │   ├── 01-chatgpt-style-conversational-service-design.md
│   │   │   ├── 02-enterprise-rag-and-agent-platform-design.md
│   │   │   ├── 03-recommendation-and-ads-ranking-system-design.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 33-Interview-Practice-Behavioural-and-Leadership-Rounds/
│   │   ├── 01-how-big-tech-and-ai-lab-interviews-are-scored.md
│   │   ├── 02-practising-with-timed-mocks-and-peer-review.md
│   │   ├── 03-deep-dive-and-follow-up-question-handling.md
│   │   ├── 04-behavioural-interviews-using-structured-stories.md
│   │   ├── 05-leadership-influence-and-technical-decision-making.md
│   │   ├── 06-staff-level-expectations-ambiguity-and-scope.md
│   │   ├── Projects/
│   │   │   ├── 01-mock-interview-plan-and-self-review-log.md
│   │   │   ├── 02-design-review-presentation-and-feedback.md
│   │   │   ├── 03-behavioural-story-bank.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 34-Backend-and-Distributed-Systems-Capstones/
│   │   ├── 01-production-grade-api-platform.md
│   │   ├── 02-event-driven-microservices-system.md
│   │   ├── 03-high-scale-read-heavy-service-with-caching.md
│   │   ├── 04-resilient-ai-inference-backend.md
│   │   ├── 05-production-agentic-system-with-observability-and-guardrails.md
│   │   ├── 06-end-to-end-system-design-portfolio.md
│   │   ├── 07-backend-readiness-assessment.md
│   │   └── README.md
│   └── 41-Integrated-AI-Production-Engineering-Capstones/
│       ├── 00-Capstone-Program-Overview/
│       │   ├── 01-capstone-program-scope-and-prerequisites.md
│       │   ├── 02-required-architecture-and-engineering-artifacts.md
│       │   ├── 03-shared-production-acceptance-standard.md
│       │   ├── 04-security-and-safety-rules-for-capstone-labs.md
│       │   ├── 05-evidence-repository-and-review-process.md
│       │   ├── Projects/
│       │   │   ├── 01-capstone-selection-and-system-scope.md
│       │   │   └── README.md
│       │   ├── README.md
│       │   └── learning-plan.md
│       ├── 01-Enterprise-Agent-Platform-Capstone/
│       │   ├── 01-business-requirements-and-platform-personas.md
│       │   ├── 02-agent-registry-identity-and-policy-architecture.md
│       │   ├── 03-agent-runtime-tool-registry-and-memory-isolation.md
│       │   ├── 04-control-plane-and-self-service-deployment.md
│       │   ├── 05-fleet-scheduling-observability-and-finops.md
│       │   ├── 06-security-testing-failure-injection-and-recovery.md
│       │   ├── 07-production-readiness-and-architecture-defense.md
│       │   ├── Projects/
│       │   │   ├── 01-enterprise-agent-platform-end-to-end-build.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 02-Enterprise-Business-Operations-Agent-Capstone/
│       │   ├── 01-business-process-and-transaction-boundaries.md
│       │   ├── 02-enterprise-connectors-and-delegated-authorization.md
│       │   ├── 03-agent-planning-approval-and-execution-workflow.md
│       │   ├── 04-idempotency-saga-compensation-and-reconciliation.md
│       │   ├── 05-audit-trail-and-business-outcome-measurement.md
│       │   ├── 06-security-reliability-and-partial-failure-tests.md
│       │   ├── 07-production-readiness-and-architecture-defense.md
│       │   ├── Projects/
│       │   │   ├── 01-crm-erp-and-itsm-agent-workflow.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 03-Real-Time-Voice-and-Multimodal-Agent-Capstone/
│       │   ├── 01-user-journey-and-conversation-state-design.md
│       │   ├── 02-streaming-audio-and-multimodal-context.md
│       │   ├── 03-interruption-tool-execution-and-human-handoff.md
│       │   ├── 04-live-session-backend-and-provider-failover.md
│       │   ├── 05-consent-privacy-and-safety-controls.md
│       │   ├── 06-quality-latency-and-load-evaluation.md
│       │   ├── 07-production-readiness-and-architecture-defense.md
│       │   ├── Projects/
│       │   │   ├── 01-enterprise-real-time-voice-agent.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 04-Agentic-Security-and-Governance-Capstone/
│       │   ├── 01-agentic-threat-model-and-attack-tree.md
│       │   ├── 02-agent-identity-and-delegation-controls.md
│       │   ├── 03-secure-inter-agent-communication.md
│       │   ├── 04-runtime-containment-and-emergency-stop.md
│       │   ├── 05-memory-tool-and-supply-chain-defense.md
│       │   ├── 06-red-team-purple-team-and-incident-response.md
│       │   ├── 07-governance-evidence-and-independent-review.md
│       │   ├── Projects/
│       │   │   ├── 01-agentic-security-and-governance-platform.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 05-Enterprise-RAG-and-Knowledge-Operations-Capstone/
│       │   ├── 01-enterprise-source-connectors-and-ingestion.md
│       │   ├── 02-document-versioning-provenance-and-lineage.md
│       │   ├── 03-permission-sync-and-tenant-isolation.md
│       │   ├── 04-freshness-deletion-retention-and-index-recovery.md
│       │   ├── 05-retrieval-quality-and-source-health-observability.md
│       │   ├── 06-governance-audit-and-incident-handling.md
│       │   ├── 07-production-readiness-and-architecture-defense.md
│       │   ├── Projects/
│       │   │   ├── 01-permission-aware-enterprise-rag-platform.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 06-Multi-Tenant-AI-Inference-and-Platform-Infrastructure-Capstone/
│       │   ├── 01-model-routing-and-provider-abstraction.md
│       │   ├── 02-gpu-scheduling-and-inference-capacity.md
│       │   ├── 03-tenant-isolation-quotas-and-workload-priorities.md
│       │   ├── 04-observability-cost-attribution-and-finops.md
│       │   ├── 05-load-stress-soak-and-failure-testing.md
│       │   ├── 06-disaster-recovery-and-provider-exit.md
│       │   ├── 07-production-readiness-and-architecture-defense.md
│       │   ├── Projects/
│       │   │   ├── 01-multi-tenant-ai-inference-platform.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── 07-Capstone-Review-and-Portfolio-Assessment/
│       │   ├── 01-system-design-review-and-architecture-defense.md
│       │   ├── 02-code-quality-testing-and-reproducibility-review.md
│       │   ├── 03-security-red-team-and-safety-review.md
│       │   ├── 04-load-reliability-and-disaster-recovery-review.md
│       │   ├── 05-cost-business-outcome-and-unit-economics-review.md
│       │   ├── 06-operational-readiness-runbooks-and-on-call-review.md
│       │   ├── 07-portfolio-evidence-and-engineering-readiness-assessment.md
│       │   ├── Projects/
│       │   │   ├── 01-cross-capstone-architecture-review.md
│       │   │   ├── 02-production-incident-tabletop-exercise.md
│       │   │   └── README.md
│       │   └── README.md
│       ├── README.md
│       ├── agent-runtime-and-platform-rubric.md
│       ├── architecture-and-governance-rubric.md
│       ├── capstone-requirements.md
│       ├── cost-and-business-outcome-rubric.md
│       ├── enterprise-integration-and-transaction-rubric.md
│       ├── final-readiness-assessment.md
│       ├── identity-and-authorization-rubric.md
│       ├── incident-and-recovery-rubric.md
│       ├── multimodal-and-real-time-rubric.md
│       ├── observability-and-slo-rubric.md
│       ├── production-acceptance-rubric.md
│       ├── rag-and-knowledge-governance-rubric.md
│       ├── reliability-and-disaster-recovery-rubric.md
│       └── security-and-red-team-rubric.md
├── Backend_&_Distributed_Systems.md
└── README.md
```
