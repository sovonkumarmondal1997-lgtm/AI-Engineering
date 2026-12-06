# Data Engineering & Architecture — Project Tree

```text
03-Data Engineering & Architecture/
├── 01-Data-Engineering-Foundations/
│   ├── C01-Data Engineering and Operational Environment Foundations/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Cross-Roadmap-Handoffs/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisites.md
│   │   │   │   └── legacy-path-and-cross-roadmap-handoff-map.md
│   │   │   ├── SC02-Lab-Safety-Source-Verification-and-Completion-Evidence/
│   │   │   │   ├── sandbox-budget-and-cleanup-policy.md
│   │   │   │   ├── stage-completion-and-evidence-rubric.md
│   │   │   │   └── tool-version-and-source-register.md
│   │   │   └── README.md
│   │   ├── 01-Data-Engineering-Foundations-and-Pipeline-Thinking/
│   │   │   ├── SC01-Data-Engineering-Roles-Lifecycle-and-Boundaries/
│   │   │   │   ├── 01-what-data-engineers-build.md
│   │   │   │   ├── 02-data-lifecycle-from-sources-to-consumers.md
│   │   │   │   └── 10-data-engineering-vs-analytics-engineering-platform-engineering-and-ml-ai-data-engineering.md
│   │   │   ├── SC02-Processing-Modes-and-Integration-Patterns/
│   │   │   │   ├── 03-batch-micro-batch-and-streaming.md
│   │   │   │   └── 04-etl-elt-and-reverse-etl.md
│   │   │   ├── SC03-Workload-Types-and-Analytical-Architectures/
│   │   │   │   ├── 05-oltp-vs-olap-workloads.md
│   │   │   │   ├── 06-warehouse-lake-and-lakehouse-architectures.md
│   │   │   │   └── 07-medallion-bronze-silver-gold-layers.md
│   │   │   ├── SC04-Consumer-Requirements-Contracts-and-Service-Metrics/
│   │   │   │   ├── 08-slas-freshness-latency-and-data-consumers.md
│   │   │   │   └── 09-source-to-consumer-requirements-data-contract-and-success-metrics.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Engineering-Foundations-and-Pipeline-Thinking.md
│   │   ├── 02-Docker-Essentials-for-Data-Labs/
│   │   │   ├── SC01-Container-Fundamentals-and-Local-Platform-Setup/
│   │   │   │   ├── 01-containers-images-and-registries-for-users.md
│   │   │   │   ├── 02-running-databases-and-services-in-containers.md
│   │   │   │   └── 10-docker-desktop-wsl2-and-platform-differences.md
│   │   │   ├── SC02-Service-Networking-Persistence-and-Configuration/
│   │   │   │   ├── 03-ports-networks-and-service-discovery.md
│   │   │   │   ├── 04-volumes-bind-mounts-and-data-persistence.md
│   │   │   │   └── 05-environment-variables-and-configuration-for-containers.md
│   │   │   ├── SC03-Compose-Orchestration-and-Service-Readiness/
│   │   │   │   ├── 07-using-docker-compose-stacks.md
│   │   │   │   └── 11-compose-healthchecks-dependency-readiness-and-pinned-image-versions.md
│   │   │   ├── SC04-Troubleshooting-Resource-Budgets-and-Cleanup/
│   │   │   │   ├── 06-logs-exec-and-troubleshooting-containers.md
│   │   │   │   ├── 08-resource-limits-and-laptop-capacity.md
│   │   │   │   ├── 09-cleanup-disk-usage-and-housekeeping.md
│   │   │   │   └── 12-local-resource-budget-and-service-by-service-lab-profiles.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Docker-Essentials-for-Data-Labs.md
│   │   └── 03-Linux-and-Shell-for-Data-Servers/
│   │       ├── SC01-Secure-Remote-Access-Sessions-and-File-Transfers/
│   │       │   ├── 01-remote-servers-ssh-config-keys-and-jump-hosts.md
│   │       │   ├── 02-ssh-tunnels-and-port-forwarding-for-data-tools.md
│   │       │   ├── 03-tmux-and-long-running-sessions.md
│   │       │   └── 04-file-transfer-at-scale-scp-rsync-and-rclone.md
│   │       ├── SC02-Service-Management-Logging-and-Server-Hygiene/
│   │       │   ├── 05-systemd-services-timers-and-journalctl.md
│   │       │   ├── 09-log-investigation-on-servers.md
│   │       │   └── 10-users-sudo-packages-and-server-hygiene.md
│   │       ├── SC03-Resource-Monitoring-Storage-and-Command-Line-Data-Tools/
│   │       │   ├── 06-server-resource-monitoring-cpu-memory-disk-and-io.md
│   │       │   ├── 07-disk-space-inodes-and-large-file-management.md
│   │       │   └── 08-command-line-data-tools-jq-csvkit-miller-and-duckdb-cli.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Linux-and-Shell-for-Data-Servers.md
│   ├── C02-SQL, Database Connectivity and Data Modelling/
│   │   ├── 04-SQL-for-Data-Engineers/
│   │   │   ├── SC01-SQL-Query-Fundamentals-and-Expression-Semantics/
│   │   │   │   ├── 01-select-filter-sort-and-null-semantics.md
│   │   │   │   └── 12-case-coalesce-cast-date-time-zone-and-three-valued-logic.md
│   │   │   ├── SC02-Joins-Aggregation-Analytical-Patterns-and-Query-Correctness/
│   │   │   │   ├── 02-joins-and-join-explosion.md
│   │   │   │   ├── 03-aggregation-group-by-and-having.md
│   │   │   │   ├── 04-subqueries-and-ctes.md
│   │   │   │   ├── 05-window-functions-ranking-running-totals-and-lag-lead.md
│   │   │   │   ├── 06-set-operations-and-deduplication-patterns.md
│   │   │   │   └── 13-query-correctness-null-duplicates-and-grain-test-fixtures.md
│   │   │   ├── SC03-Schema-Constraints-and-Transactional-Data-Modification/
│   │   │   │   ├── 07-ddl-constraints-and-column-data-types.md
│   │   │   │   ├── 09-transactions-isolation-levels-and-locking.md
│   │   │   │   ├── 10-merge-upsert-and-scd-implementation-in-sql.md
│   │   │   │   └── 11-insert-update-delete-and-safe-dml-transactions.md
│   │   │   ├── SC04-Indexes-Execution-Plans-and-Performance-Diagnostics/
│   │   │   │   ├── 08-indexes-and-reading-explain-plans.md
│   │   │   │   └── 14-postgres-explain-analyze-buffer-metrics-and-index-selection.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-SQL-for-Data-Engineers.md
│   │   ├── 05-Python-Database-Connectivity/
│   │   │   ├── SC01-Database-API-Connections-and-Secure-Queries/
│   │   │   │   ├── 01-db-api-pep-249-connections-and-cursors.md
│   │   │   │   ├── 02-postgresql-from-python-with-psycopg.md
│   │   │   │   └── 03-parameterized-queries-and-sql-injection.md
│   │   │   ├── SC02-Transactions-Connection-Pools-and-Lifecycle/
│   │   │   │   ├── 04-transaction-control-from-python.md
│   │   │   │   └── 05-connection-pooling.md
│   │   │   ├── SC03-SQLAlchemy-Abstractions-and-Schema-Migrations/
│   │   │   │   ├── 06-sqlalchemy-core-engine-and-metadata.md
│   │   │   │   ├── 07-sqlalchemy-orm-when-to-use-and-avoid.md
│   │   │   │   └── 08-schema-migrations-with-alembic.md
│   │   │   ├── SC04-Bulk-Loading-and-Streaming-Results/
│   │   │   │   ├── 09-bulk-loading-with-copy-and-executemany.md
│   │   │   │   └── 10-server-side-cursors-and-streaming-large-results.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Python-Database-Connectivity.md
│   │   └── 06-Data-Modelling-for-Analytics/
│   │       ├── SC01-Relational-and-Dimensional-Modelling-Fundamentals/
│   │       │   ├── 01-normalization-and-denormalization.md
│   │       │   ├── 02-dimensional-modelling-facts-and-dimensions.md
│   │       │   ├── 03-star-and-snowflake-schemas.md
│   │       │   └── 04-grain-natural-keys-and-surrogate-keys.md
│   │       ├── SC02-Fact-Dimension-Lifecycle-and-Historical-Changes/
│   │       │   ├── 05-slowly-changing-dimension-types.md
│   │       │   └── 09-fact-table-types-conformed-dimensions-and-late-arriving-dimensions.md
│   │       ├── SC03-Alternative-Models-Event-Data-and-Schema-Review/
│   │       │   ├── 06-data-vault-hubs-links-and-satellites.md
│   │       │   ├── 07-one-big-table-and-wide-denormalized-models.md
│   │       │   ├── 08-modelling-event-and-clickstream-data.md
│   │       │   └── 10-data-mapping-data-dictionary-and-schema-review.md
│   │       ├── README.md
│   │       ├── interview-practice.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Data-Modelling-for-Analytics.md
│   ├── C03-Data Processing, Storage Formats and Analytical Engines/
│   │   ├── 07-Numerical-Computing-with-NumPy/
│   │   │   ├── SC01-Array-Representation-Indexing-and-Memory-Semantics/
│   │   │   │   ├── 01-ndarray-dtypes-and-memory-layout.md
│   │   │   │   ├── 03-indexing-boolean-masks-and-fancy-indexing.md
│   │   │   │   └── 06-views-copies-and-memory-efficiency.md
│   │   │   ├── SC02-Vectorized-Computation-Broadcasting-and-Axis-Reductions/
│   │   │   │   ├── 02-vectorization-and-broadcasting.md
│   │   │   │   ├── 04-aggregations-and-axis-semantics.md
│   │   │   │   └── 05-nan-missing-values-and-sentinels.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Numerical-Computing-with-NumPy.md
│   │   ├── 08-DataFrames-with-pandas/
│   │   │   ├── SC01-DataFrame-Foundations-IO-Indexing-and-Types/
│   │   │   │   ├── 01-series-dataframe-and-index.md
│   │   │   │   ├── 02-reading-and-writing-data-sources.md
│   │   │   │   ├── 03-selection-with-loc-iloc-and-query.md
│   │   │   │   └── 04-dtypes-nullable-types-and-categoricals.md
│   │   │   ├── SC02-Data-Cleaning-and-Text-Datetime-Operations/
│   │   │   │   ├── 05-cleaning-missing-duplicates-and-outliers.md
│   │   │   │   └── 10-string-and-datetime-accessors.md
│   │   │   ├── SC03-Grouping-Joins-and-Reshaping/
│   │   │   │   ├── 06-groupby-aggregate-transform-and-apply.md
│   │   │   │   ├── 07-merge-join-concat-and-join-cardinality.md
│   │   │   │   └── 08-reshaping-pivot-melt-stack-and-unstack.md
│   │   │   ├── SC04-Time-Series-and-Method-Chaining/
│   │   │   │   ├── 09-time-series-resampling-and-rolling-windows.md
│   │   │   │   └── 11-method-chaining-and-pipe.md
│   │   │   ├── SC05-Copy-Semantics-and-Memory-Efficient-Processing/
│   │   │   │   ├── 12-copy-on-write-and-chained-assignment-pitfalls.md
│   │   │   │   └── 13-chunked-processing-and-memory-reduction.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-DataFrames-with-pandas.md
│   │   ├── 09-Data-Formats-Compression-and-File-Layout/
│   │   │   ├── SC01-Storage-Models-and-File-Format-Selection/
│   │   │   │   ├── 01-row-oriented-vs-columnar-storage.md
│   │   │   │   ├── 04-avro-files-and-row-oriented-formats.md
│   │   │   │   ├── 05-orc-and-format-selection-tradeoffs.md
│   │   │   │   └── 10-excel-xml-and-fixed-width-legacy-formats.md
│   │   │   ├── SC02-Parquet-Internals-and-Columnar-IO/
│   │   │   │   ├── 02-parquet-internals-row-groups-pages-and-statistics.md
│   │   │   │   └── 03-reading-and-writing-parquet-with-pyarrow.md
│   │   │   ├── SC03-Nested-Data-Schema-Inference-and-Format-Validation/
│   │   │   │   ├── 06-nested-semi-structured-data-flatten-and-explode.md
│   │   │   │   └── 11-jsonl-schema-inference-corrupt-files-and-format-validation.md
│   │   │   ├── SC04-Compression-Partitioning-File-Sizing-and-Pruning/
│   │   │   │   ├── 07-compression-codecs-snappy-gzip-zstd-lz4.md
│   │   │   │   ├── 08-partitioning-and-hive-style-directory-layouts.md
│   │   │   │   ├── 09-small-files-problem-and-target-file-sizing.md
│   │   │   │   └── 12-partition-pruning-statistics-and-parquet-schema-compatibility.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Formats-Compression-and-File-Layout.md
│   │   └── 10-Columnar-Engines-Arrow-Polars-and-DuckDB/
│   │       ├── SC01-Columnar-Memory-and-Interoperability/
│   │       │   ├── 01-apache-arrow-columnar-memory-model.md
│   │       │   └── 07-zero-copy-interop-between-pandas-polars-duckdb-and-arrow.md
│   │       ├── SC02-Polars-Expressions-Lazy-Execution-and-Streaming/
│   │       │   ├── 02-polars-expressions-and-contexts.md
│   │       │   ├── 03-polars-lazy-api-and-query-optimization.md
│   │       │   └── 04-polars-streaming-for-larger-than-memory-data.md
│   │       ├── SC03-DuckDB-Analytics-External-Data-Access-and-Engine-Selection/
│   │       │   ├── 05-duckdb-in-process-analytics.md
│   │       │   ├── 06-querying-files-and-object-storage-with-duckdb.md
│   │       │   └── 08-choosing-a-dataframe-engine.md
│   │       ├── 09-mini-project.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Columnar-Engines-Arrow-Polars-and-DuckDB.md
│   ├── C04-Data Ingestion, Transformation and Pipeline Engineering/
│   │   ├── 11-Data-Ingestion-and-Extraction-Patterns/
│   │   │   ├── SC01-HTTP-Clients-Authentication-and-API-Reliability/
│   │   │   │   ├── 01-http-fundamentals-for-data-extraction.md
│   │   │   │   ├── 02-httpx-and-requests-sessions-and-timeouts.md
│   │   │   │   ├── 03-api-authentication-keys-oauth2-and-token-refresh.md
│   │   │   │   ├── 04-pagination-offset-cursor-and-keyset.md
│   │   │   │   ├── 05-rate-limits-http-429-and-retry-after.md
│   │   │   │   └── 13-api-pagination-consistency-and-safe-retry-with-idempotency.md
│   │   │   ├── SC02-Incremental-Extraction-CDC-and-Checkpoint-Reconciliation/
│   │   │   │   ├── 06-full-vs-incremental-extraction-and-watermarks.md
│   │   │   │   ├── 07-change-data-capture-concepts.md
│   │   │   │   └── 12-source-to-target-reconciliation-and-extraction-checkpoint-contract.md
│   │   │   ├── SC03-Push-File-Web-and-Framework-Based-Ingestion/
│   │   │   │   ├── 08-webhooks-and-push-based-ingestion.md
│   │   │   │   ├── 09-html-parsing-and-responsible-scraping.md
│   │   │   │   ├── 10-sftp-and-file-drop-ingestion.md
│   │   │   │   └── 11-ingestion-frameworks-dlt-and-managed-connectors.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Ingestion-and-Extraction-Patterns.md
│   │   ├── 12-Concurrency-and-Parallelism-in-Practice/
│   │   │   ├── SC01-Thread-Process-and-Runtime-Concurrency-Models/
│   │   │   │   ├── 01-threading-and-threadpoolexecutor.md
│   │   │   │   ├── 02-multiprocessing-and-processpoolexecutor.md
│   │   │   │   └── 09-gil-free-threaded-python-and-choosing-a-model.md
│   │   │   ├── SC02-Async-Execution-Cancellation-and-HTTP-Extraction/
│   │   │   │   ├── 03-asyncio-event-loop-coroutines-and-tasks.md
│   │   │   │   ├── 04-taskgroups-cancellation-and-timeouts.md
│   │   │   │   └── 05-async-http-extraction-with-httpx.md
│   │   │   ├── SC03-Bounded-Concurrency-Queues-and-Thread-Safety/
│   │   │   │   ├── 06-semaphores-and-bounded-concurrency.md
│   │   │   │   ├── 07-queues-and-producer-consumer-pipelines.md
│   │   │   │   └── 08-race-conditions-locks-and-thread-safety.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Concurrency-and-Parallelism-in-Practice.md
│   │   └── 15-Transformation-Patterns-and-Pipeline-Design/
│   │       ├── SC01-ETL-Code-Structure-Enrichment-Configuration-and-dbt/
│   │       │   ├── 01-structuring-extract-transform-load-code.md
│   │       │   ├── 06-lookups-enrichment-and-reference-data.md
│   │       │   ├── 07-metadata-and-config-driven-pipelines.md
│   │       │   └── 09-dbt-fundamentals-models-tests-and-python-models.md
│   │       ├── SC02-Deduplication-Change-Detection-and-Transactional-Loads/
│   │       │   ├── 02-deduplication-and-merge-based-loads.md
│   │       │   ├── 05-hashing-for-surrogate-keys-and-change-detection.md
│   │       │   └── 10-atomic-publish-and-transactional-load-boundaries.md
│   │       ├── SC03-Incremental-Processing-Backfills-and-Recovery/
│   │       │   ├── 03-incremental-processing-and-backfills.md
│   │       │   ├── 04-late-arriving-data-and-reprocessing-windows.md
│   │       │   ├── 08-checkpoints-pipeline-state-and-resumability.md
│   │       │   └── 11-incremental-rebuild-equivalence-and-deletion-handling.md
│   │       ├── README.md
│   │       ├── interview-practice.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Transformation-Patterns-and-Pipeline-Design.md
│   ├── C05-Data Quality, Contracts and Pipeline Testing/
│   │   ├── 13-Data-Validation-Contracts-and-Quality/
│   │   │   ├── SC01-Quality-Dimensions-and-Validation-Frameworks/
│   │   │   │   ├── 01-data-quality-dimensions.md
│   │   │   │   ├── 02-pydantic-models-validators-and-serialization.md
│   │   │   │   ├── 03-dataframe-schema-validation-with-pandera.md
│   │   │   │   └── 04-declarative-checks-with-great-expectations-and-soda.md
│   │   │   ├── SC02-Data-Contracts-Schema-Evolution-and-Change-Governance/
│   │   │   │   ├── 05-data-contracts-and-producer-ownership.md
│   │   │   │   ├── 06-schema-evolution-and-compatibility-rules.md
│   │   │   │   └── 10-contract-versioning-breaking-change-ci-and-consumer-approval.md
│   │   │   ├── SC03-Bad-Record-Handling-Quality-Severity-and-Release/
│   │   │   │   ├── 07-quarantine-dead-letter-and-bad-record-handling.md
│   │   │   │   └── 11-quality-rule-severity-ownership-and-quarantine-release.md
│   │   │   ├── SC04-Anomaly-Detection-Reconciliation-and-Audits/
│   │   │   │   ├── 08-volume-freshness-and-distribution-anomaly-checks.md
│   │   │   │   └── 09-reconciliation-and-row-count-audits.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Validation-Contracts-and-Quality.md
│   │   └── 14-Testing-Data-Pipelines/
│   │       ├── SC01-Transformation-Tests-Fixtures-and-DataFrame-Assertions/
│   │       │   ├── 01-testing-transformations-with-fixture-dataframes.md
│   │       │   └── 02-dataframe-equality-and-tolerance-assertions.md
│   │       ├── SC02-Property-Based-Testing-and-Test-Data-Design/
│   │       │   ├── 04-property-based-testing-with-hypothesis.md
│   │       │   └── 05-synthetic-and-sampled-test-data.md
│   │       ├── SC03-Integration-Contract-and-End-to-End-Regression-Tests/
│   │       │   ├── 03-integration-tests-with-testcontainers.md
│   │       │   ├── 06-schema-and-contract-regression-tests.md
│   │       │   └── 07-end-to-end-pipeline-smoke-tests.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Testing-Data-Pipelines.md
│   ├── C06-Analytics Engineering Foundations and Integrated Assessment/
│   │   ├── 16-Analytics-Foundations-for-Data-Engineers/
│   │   │   ├── SC01-Statistics-Sampling-and-Approximate-Algorithms/
│   │   │   │   ├── 01-descriptive-statistics-and-distributions-at-scale.md
│   │   │   │   ├── 02-sampling-and-approximate-algorithms-hyperloglog-and-sketches.md
│   │   │   │   └── 03-hypothesis-testing-and-confidence-intervals.md
│   │   │   ├── SC02-Experimentation-Behavioral-and-Time-Series-Analytics/
│   │   │   │   ├── 04-ab-testing-and-experiment-data-pipelines.md
│   │   │   │   ├── 05-cohort-funnel-and-retention-analysis.md
│   │   │   │   └── 06-time-series-analysis-and-forecasting-basics.md
│   │   │   ├── SC03-BI-Visualization-and-Stakeholder-Communication/
│   │   │   │   ├── 07-bi-tools-and-dashboard-design-metabase-superset-tableau.md
│   │   │   │   ├── 08-data-visualization-with-matplotlib-plotly-and-altair.md
│   │   │   │   └── 09-data-storytelling-and-stakeholder-communication.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Analytics-Foundations-for-Data-Engineers.md
│   │   └── 99-Integrated-Stage-Capstone/
│   │       ├── 01-incremental-api-and-postgresql-to-analytics-pipeline.md
│   │       ├── 02-data-quality-reconciliation-and-failure-recovery.md
│   │       ├── 03-foundation-practical-exam-and-code-review.md
│   │       ├── README.md
│   │       ├── acceptance-criteria-and-evidence-manifest.md
│   │       ├── architecture-and-decision-log.md
│   │       ├── prerequisite-remediation-and-retest.md
│   │       ├── runbook-and-recovery-drill.md
│   │       └── security-privacy-and-cost-review.md
│   └── README.md
├── 02-Enterprise-Data-and-Platform-Engineering/
│   ├── C01-Cloud Data Infrastructure and Deployment Engineering/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Curriculum-Handoff/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisites.md
│   │   │   │   └── legacy-path-and-cross-roadmap-handoff-map.md
│   │   │   ├── SC02-Sandbox-Safety-Completion-Evidence-and-Source-Governance/
│   │   │   │   ├── sandbox-budget-and-cleanup-policy.md
│   │   │   │   ├── stage-completion-and-evidence-rubric.md
│   │   │   │   └── tool-version-and-source-register.md
│   │   │   ├── Legacy-Orientation-01-Stage-2-Overview/
│   │   │   │   ├── Projects/
│   │   │   │   │   ├── 01-api-to-warehouse-incremental-ingestion.md
│   │   │   │   │   ├── 02-cdc-replication-postgres-to-lakehouse.md
│   │   │   │   │   ├── 03-orchestrated-elt-with-airflow-and-dbt.md
│   │   │   │   │   ├── 04-lakehouse-medallion-pipeline-with-pyspark-and-delta.md
│   │   │   │   │   ├── 05-real-time-kafka-streaming-pipeline.md
│   │   │   │   │   ├── 06-data-quality-and-observability-platform.md
│   │   │   │   │   ├── 07-capstone-end-to-end-data-platform.md
│   │   │   │   │   └── README.md
│   │   │   │   └── README.md
│   │   │   ├── Legacy-Orientation-02-Gap-Modules-Overview/
│   │   │   │   ├── Projects/
│   │   │   │   │   ├── 01-dockerized-local-data-lab.md
│   │   │   │   │   ├── 02-remote-server-pipeline-operations.md
│   │   │   │   │   ├── 03-aws-serverless-lakehouse.md
│   │   │   │   │   ├── 04-databricks-lakehouse-platform.md
│   │   │   │   │   ├── 05-system-design-interview-portfolio.md
│   │   │   │   │   └── README.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   └── legacy-folder-02-README.md
│   │   ├── 01-Cloud-Storage-and-Cloud-Data-Platforms/
│   │   │   ├── SC01-Object-Storage-Interfaces-and-Local-Labs/
│   │   │   │   ├── 01-object-storage-s3-gcs-and-adls.md
│   │   │   │   ├── 02-boto3-and-s3-operations.md
│   │   │   │   ├── 03-fsspec-and-cloud-agnostic-file-access.md
│   │   │   │   └── 10-local-s3-compatible-object-storage-minio-and-bucket-layout.md
│   │   │   ├── SC02-Storage-Lifecycle-Consistency-and-Versioning/
│   │   │   │   ├── 09-storage-classes-and-lifecycle-policies.md
│   │   │   │   └── 11-object-storage-consistency-multipart-upload-and-versioning.md
│   │   │   ├── SC03-Cloud-Warehouses-and-Data-Processing/
│   │   │   │   ├── 05-cloud-warehouses-snowflake-bigquery-and-redshift.md
│   │   │   │   ├── 06-python-warehouse-connectors-and-bulk-loads.md
│   │   │   │   ├── 07-serverless-data-processing.md
│   │   │   │   └── 08-managed-spark-databricks-emr-and-dataproc.md
│   │   │   ├── SC04-IAM-Budget-and-Sandbox-Safety/
│   │   │   │   ├── 04-iam-roles-and-least-privilege-for-pipelines.md
│   │   │   │   └── 12-cloud-budget-alerts-vs-hard-limits-expiry-and-teardown.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Cloud-Storage-and-Cloud-Data-Platforms.md
│   │   └── 02-Containers-Infrastructure-and-CI-CD-for-Data/
│   │       ├── SC01-Container-Images-and-Local-Data-Stacks/
│   │       │   ├── 01-docker-images-for-python-pipelines.md
│   │       │   └── 02-docker-compose-for-local-data-stacks.md
│   │       ├── SC02-Kubernetes-and-Infrastructure-as-Code/
│   │       │   ├── 03-kubernetes-concepts-for-data-workloads.md
│   │       │   └── 04-terraform-basics-for-data-infrastructure.md
│   │       ├── SC03-CI-CD-Environment-Promotion-and-Deployment/
│   │       │   ├── 05-ci-pipelines-for-data-projects.md
│   │       │   ├── 06-environment-promotion-dev-staging-and-prod.md
│   │       │   └── 08-compose-to-managed-service-deployment-handoff-and-secret-injection.md
│   │       ├── SC04-Secrets-Infrastructure-Review-and-Rollback/
│   │       │   ├── 07-cloud-secrets-managers.md
│   │       │   └── 09-data-infrastructure-review-and-rollback-before-cloud-provisioning.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Containers-Infrastructure-and-CI-CD-for-Data.md
│   ├── C02-Distributed Data Processing, Storage and Database Engineering/
│   │   ├── 06-Distributed-Processing-with-PySpark/
│   │   │   ├── SC01-Distributed-Execution-Architecture-and-Environment/
│   │   │   │   ├── 01-distributed-computing-driver-executors-and-cluster-managers.md
│   │   │   │   ├── 02-sparksession-configuration-and-deploy-modes.md
│   │   │   │   └── 19-spark-version-java-python-and-table-format-compatibility.md
│   │   │   ├── SC02-RDDs-DataFrames-and-Spark-SQL/
│   │   │   │   ├── 03-rdds-vs-dataframes.md
│   │   │   │   ├── 04-transformations-actions-and-lazy-evaluation.md
│   │   │   │   ├── 05-dataframe-api-select-filter-and-withcolumn.md
│   │   │   │   └── 06-spark-sql-and-temporary-views.md
│   │   │   ├── SC03-Joins-Partitioning-Skew-and-Caching/
│   │   │   │   ├── 07-joins-shuffle-and-broadcast-joins.md
│   │   │   │   ├── 08-partitioning-repartition-and-coalesce.md
│   │   │   │   ├── 09-data-skew-and-salting.md
│   │   │   │   └── 10-caching-and-persistence-levels.md
│   │   │   ├── SC04-UDFs-Query-Optimization-and-Adaptive-Execution/
│   │   │   │   ├── 11-python-udfs-vs-pandas-udfs-vs-built-ins.md
│   │   │   │   ├── 12-catalyst-optimizer-and-explain-plans.md
│   │   │   │   └── 13-adaptive-query-execution.md
│   │   │   ├── SC05-Data-Sources-Testing-and-Operational-Diagnostics/
│   │   │   │   ├── 14-data-sources-save-modes-and-bucketing.md
│   │   │   │   ├── 15-spark-ui-and-debugging-slow-jobs.md
│   │   │   │   ├── 16-testing-pyspark-code.md
│   │   │   │   ├── 17-spark-driver-executor-memory-spill-and-failure-recovery.md
│   │   │   │   └── 18-spark-schema-evolution-data-quality-and-skew-benchmark.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Distributed-Processing-with-PySpark.md
│   │   ├── 07-Lakehouse-Table-Formats/
│   │   │   ├── SC01-Open-Table-Format-Foundations-and-Implementations/
│   │   │   │   ├── 01-why-open-table-formats-exist.md
│   │   │   │   ├── 02-delta-lake-transaction-log.md
│   │   │   │   ├── 03-apache-iceberg-snapshots-and-manifests.md
│   │   │   │   └── 04-apache-hudi-overview.md
│   │   │   ├── SC02-ACID-Operations-Versioning-and-Concurrency/
│   │   │   │   ├── 05-acid-merge-update-and-delete-on-data-lakes.md
│   │   │   │   ├── 06-time-travel-and-table-versioning.md
│   │   │   │   └── 11-delta-optimistic-concurrency-conflict-retry-and-isolation.md
│   │   │   ├── SC03-Table-Optimization-Retention-and-Evolution/
│   │   │   │   ├── 07-compaction-z-ordering-and-liquid-clustering.md
│   │   │   │   ├── 08-vacuum-retention-and-table-maintenance.md
│   │   │   │   ├── 10-iceberg-schema-and-partition-evolution-and-snapshot-expiry.md
│   │   │   │   └── 12-hudi-copy-on-write-vs-merge-on-read-and-compaction.md
│   │   │   ├── SC04-Catalogs-and-Engine-Interoperability/
│   │   │   │   ├── 09-catalogs-hive-metastore-glue-unity-and-polaris.md
│   │   │   │   └── 13-table-catalog-interoperability-and-engine-specific-feature-matrix.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Lakehouse-Table-Formats.md
│   │   ├── 08-NoSQL-and-Distributed-Databases/
│   │   │   ├── SC01-NoSQL-Families-and-Distributed-Consistency/
│   │   │   │   ├── 01-nosql-families-and-when-to-use-them.md
│   │   │   │   └── 02-cap-theorem-and-consistency-models.md
│   │   │   ├── SC02-Document-Wide-Column-and-Key-Value-Databases/
│   │   │   │   ├── 03-mongodb-document-modelling-and-aggregation.md
│   │   │   │   ├── 04-cassandra-wide-column-partitioning-and-tombstones.md
│   │   │   │   ├── 05-dynamodb-single-table-design-and-streams.md
│   │   │   │   └── 06-redis-caching-and-data-structures.md
│   │   │   ├── SC03-Search-and-Graph-Databases/
│   │   │   │   ├── 07-elasticsearch-and-opensearch-for-search-and-logs.md
│   │   │   │   └── 08-graph-databases-neo4j-and-cypher.md
│   │   │   ├── SC04-Change-Streams-and-Lakehouse-Integration/
│   │   │   │   └── 09-change-streams-and-nosql-to-lakehouse-ingestion.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-NoSQL-and-Distributed-Databases.md
│   │   └── 23-Hadoop-Ecosystem-and-Legacy-Big-Data/
│   │       ├── SC01-Hadoop-Storage-Resource-Management-and-Processing/
│   │       │   ├── 01-hdfs-architecture-namenode-datanodes-and-replication.md
│   │       │   ├── 02-yarn-resource-management.md
│   │       │   └── 03-mapreduce-model-and-why-spark-replaced-it.md
│   │       ├── SC02-Legacy-Query-Storage-and-Integration-Tools/
│   │       │   ├── 04-hive-metastore-and-hiveql.md
│   │       │   ├── 05-hbase-and-wide-column-on-hdfs.md
│   │       │   └── 06-sqoop-flume-and-oozie-legacy-tooling.md
│   │       ├── SC03-Cloud-Lakehouse-Migration/
│   │       │   └── 07-migrating-hadoop-workloads-to-cloud-lakehouse.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Hadoop-Ecosystem-and-Legacy-Big-Data.md
│   ├── C03-Streaming, Event-Driven and CDC Engineering/
│   │   ├── 09-Streaming-and-Event-Driven-Data/
│   │   │   ├── SC01-Event-Streams-Kafka-Architecture-and-Client-APIs/
│   │   │   │   ├── 01-event-streams-vs-message-queues.md
│   │   │   │   ├── 02-kafka-topics-partitions-offsets-and-replication.md
│   │   │   │   ├── 03-kafka-producers-in-python.md
│   │   │   │   ├── 04-kafka-consumers-and-consumer-groups.md
│   │   │   │   └── 14-kafka-key-partition-order-retention-compaction-and-rebalance.md
│   │   │   ├── SC02-Delivery-Semantics-Schemas-and-Transactions/
│   │   │   │   ├── 05-delivery-semantics-at-most-at-least-and-exactly-once.md
│   │   │   │   ├── 06-protobuf-and-schema-registry.md
│   │   │   │   └── 15-kafka-producer-idempotence-transactions-and-external-sink-boundaries.md
│   │   │   ├── SC03-Event-Time-Windows-State-and-Processing-Engines/
│   │   │   │   ├── 07-event-time-processing-time-and-watermarks.md
│   │   │   │   ├── 08-tumbling-sliding-and-session-windows.md
│   │   │   │   ├── 09-stateful-stream-processing.md
│   │   │   │   ├── 10-spark-structured-streaming.md
│   │   │   │   └── 11-apache-flink-and-pyflink-overview.md
│   │   │   ├── SC04-CDC-Backpressure-and-Access-Governance/
│   │   │   │   ├── 12-debezium-cdc-streams-into-kafka.md
│   │   │   │   ├── 13-backpressure-and-consumer-lag.md
│   │   │   │   └── 16-kafka-authentication-authorization-and-topic-quota-awareness.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Streaming-and-Event-Driven-Data.md
│   │   ├── 10-Production-CDC-and-Connector-Engineering/
│   │   │   ├── SC01-CDC-Log-Foundations-Connectors-and-Snapshots/
│   │   │   │   ├── 01-database-logs-wal-binlog-lsn-and-change-event-envelope.md
│   │   │   │   ├── 02-debezium-postgres-connector-and-logical-replication-slot-lifecycle.md
│   │   │   │   ├── 03-kafka-connect-workers-tasks-offsets-and-connectors.md
│   │   │   │   └── 04-initial-snapshots-incremental-snapshots-and-snapshot-stream-boundary.md
│   │   │   ├── SC02-Change-Event-Semantics-and-Consistency-Patterns/
│   │   │   │   ├── 06-keys-before-after-images-deletes-tombstones-and-transaction-order.md
│   │   │   │   ├── 07-outbox-pattern-and-consistent-source-of-truth.md
│   │   │   │   └── 08-offset-commit-sink-upsert-and-idempotent-consumption.md
│   │   │   ├── SC03-Schema-Evolution-and-Compatibility/
│   │   │   │   ├── 05-schema-history-ddl-evolution-and-connector-compatibility.md
│   │   │   │   └── 09-schema-registry-avro-protobuf-and-json-schema-compatibility.md
│   │   │   ├── SC04-Connector-Operations-Recovery-and-Safe-Replay/
│   │   │   │   ├── 10-replication-lag-wal-growth-slot-recovery-and-reconciliation.md
│   │   │   │   └── 11-connector-secrets-networking-quarantine-and-safe-replay.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-recover-a-postgres-debezium-kafka-to-lakehouse-cdc-pipeline.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   └── 11-Production-Stream-Processing-and-Flink/
│   │       ├── SC01-Spark-Streaming-Execution-Joins-and-State/
│   │       │   ├── 01-spark-structured-streaming-checkpoints-output-modes-and-trigger-selection.md
│   │       │   ├── 02-stream-stream-and-stream-static-joins-with-watermark-bounds.md
│   │       │   └── 03-state-store-size-state-ttl-late-data-and-retraction-strategies.md
│   │       ├── SC02-Flink-APIs-State-Checkpointing-and-Portable-Processing/
│   │       │   ├── 05-flink-datastream-and-table-sql-apis-event-time-and-state.md
│   │       │   ├── 06-flink-keyed-state-checkpoints-savepoints-and-rescaling.md
│   │       │   └── 09-apache-beam-portable-processing-model-and-runner-awareness.md
│   │       ├── SC03-Delivery-Guarantees-Replay-and-Recovery/
│   │       │   ├── 04-sink-specific-delivery-guarantees-transactional-or-idempotent-sinks.md
│   │       │   └── 08-replay-deduplication-schema-changes-and-disaster-recovery.md
│   │       ├── SC04-Operational-Observability-and-Cost-Benchmarks/
│   │       │   ├── 07-streaming-backpressure-skew-lag-and-state-observability.md
│   │       │   └── 10-benchmark-batch-vs-streaming-and-operational-cost.md
│   │       ├── Projects/
│   │       │   ├── 01-fault-inject-and-recover-an-event-time-risk-pipeline.md
│   │       │   └── project-acceptance-criteria.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       └── practice-questions.md
│   ├── C04-Analytics Engineering, Query Engines and Data Serving/
│   │   ├── 04-dbt-and-Analytics-Engineering/
│   │   │   ├── SC01-dbt-Project-Models-Materializations-and-Reuse/
│   │   │   │   ├── 01-dbt-project-structure-and-materializations.md
│   │   │   │   ├── 02-sources-seeds-snapshots-and-incremental-models.md
│   │   │   │   └── 03-jinja-macros-and-packages.md
│   │   │   ├── SC02-Testing-Contracts-Lineage-and-Governance/
│   │   │   │   ├── 04-tests-contracts-and-model-governance.md
│   │   │   │   ├── 05-documentation-lineage-and-exposures.md
│   │   │   │   └── 09-dbt-unit-tests-and-data-tests-incremental-regression-fixtures.md
│   │   │   ├── SC03-Semantic-Layer-and-Metrics/
│   │   │   │   └── 07-semantic-layer-and-metricflow.md
│   │   │   ├── SC04-Performance-CI-and-Deployment/
│   │   │   │   ├── 06-dbt-performance-and-slim-ci.md
│   │   │   │   ├── 08-deploying-dbt-with-airflow-and-dbt-cloud.md
│   │   │   │   └── 10-dbt-state-selection-defer-and-environment-specific-artifacts.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-dbt-and-Analytics-Engineering.md
│   │   ├── 12-Real-Time-OLAP-and-Query-Engines/
│   │   │   ├── SC01-Real-Time-OLAP-Engine-Architecture-and-Selection/
│   │   │   │   ├── 01-clickhouse-architecture-and-mergetree.md
│   │   │   │   ├── 02-apache-druid-and-apache-pinot-overview.md
│   │   │   │   ├── 04-starrocks-and-doris-overview.md
│   │   │   │   └── 06-choosing-an-olap-engine-for-low-latency-dashboards.md
│   │   │   ├── SC02-Pre-Aggregation-and-Ingestion-Correctness/
│   │   │   │   ├── 05-materialized-views-and-pre-aggregation.md
│   │   │   │   └── 07-clickhouse-ingestion-deduplication-and-materialized-view-correctness.md
│   │   │   ├── SC03-Federated-Query-Engines-and-Pushdown/
│   │   │   │   ├── 03-trino-and-presto-federated-queries.md
│   │   │   │   └── 08-trino-catalogs-query-federation-and-pushdown-lab.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Real-Time-OLAP-and-Query-Engines.md
│   │   └── 13-Serving-Data-for-Analytics-ML-and-AI/
│   │       ├── SC01-Serving-APIs-Aggregates-and-Consumer-Contracts/
│   │       │   ├── 01-fastapi-data-services.md
│   │       │   ├── 02-serving-aggregates-and-caching-layers.md
│   │       │   └── 06-serving-layer-contracts-freshness-and-consumer-isolation.md
│   │       ├── SC02-Semantic-Layers-and-Metric-Definitions/
│   │       │   └── 03-semantic-layers-and-metric-definitions.md
│   │       ├── SC03-ML-Feature-and-Vector-Data-Serving/
│   │       │   ├── 04-feature-stores-and-ml-handoff.md
│   │       │   └── 05-embedding-and-vector-data-pipelines.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Serving-Data-for-Analytics-ML-and-AI.md
│   ├── C05-Data Orchestration, Governance, DataOps and Optimization/
│   │   ├── 03-Observability-Lineage-Governance-and-Security/
│   │   │   ├── SC01-Pipeline-Telemetry-Alerting-and-Incident-Response/
│   │   │   │   ├── 01-pipeline-metrics-and-run-metadata.md
│   │   │   │   ├── 02-opentelemetry-tracing-for-pipelines.md
│   │   │   │   ├── 03-alerting-and-on-call-for-data.md
│   │   │   │   └── 10-data-incident-response-and-postmortems.md
│   │   │   ├── SC02-Lineage-Catalogs-and-Metadata-Management/
│   │   │   │   ├── 04-data-lineage-with-openlineage.md
│   │   │   │   ├── 05-data-catalogs-and-metadata-management.md
│   │   │   │   └── 11-catalog-lab-openmetadata-or-datahub-and-openlineage-event-validation.md
│   │   │   ├── SC03-Data-Security-Privacy-and-Access-Control/
│   │   │   │   ├── 06-pii-detection-masking-and-tokenization.md
│   │   │   │   ├── 07-encryption-at-rest-and-in-transit.md
│   │   │   │   └── 08-row-and-column-level-access-control.md
│   │   │   ├── SC04-Retention-Audit-and-Compliance-Evidence/
│   │   │   │   ├── 09-retention-deletion-and-gdpr-compliance.md
│   │   │   │   ├── 12-data-classification-audit-and-deletion-propagation-evidence.md
│   │   │   │   └── 13-jurisdiction-specific-compliance-verification-dpdp-gdpr-and-sector-policy.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Observability-Lineage-Governance-and-Security.md
│   │   ├── 05-Orchestration-and-Workflow-Management/
│   │   │   ├── SC01-Orchestration-Foundations-and-Airflow-Architecture/
│   │   │   │   ├── 01-dags-dependencies-and-scheduling-concepts.md
│   │   │   │   ├── 02-limits-of-cron-and-why-orchestrators-exist.md
│   │   │   │   └── 03-apache-airflow-architecture.md
│   │   │   ├── SC02-DAG-Authoring-Connections-and-Event-Scheduling/
│   │   │   │   ├── 04-airflow-dags-operators-and-taskflow-api.md
│   │   │   │   ├── 05-airflow-connections-variables-hooks-and-xcoms.md
│   │   │   │   ├── 06-sensors-deferrable-operators-and-data-aware-scheduling.md
│   │   │   │   └── 12-airflow-version-aware-asset-scheduling-and-sla-deadline-compatibility.md
│   │   │   ├── SC03-Execution-Reliability-Backfills-and-Resource-Control/
│   │   │   │   ├── 07-task-retries-slas-and-failure-callbacks.md
│   │   │   │   ├── 08-backfills-catchup-and-partitioned-runs.md
│   │   │   │   └── 13-airflow-executors-pools-concurrency-and-scheduler-health.md
│   │   │   ├── SC04-Alternative-Orchestrators/
│   │   │   │   ├── 09-dagster-software-defined-assets.md
│   │   │   │   └── 10-prefect-flows-and-tasks.md
│   │   │   ├── SC05-DAG-Testing-and-Idempotent-Tasks/
│   │   │   │   ├── 11-testing-and-validating-dags.md
│   │   │   │   └── 14-airflow-dag-parse-tests-and-idempotent-task-boundaries.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Orchestration-and-Workflow-Management.md
│   │   ├── 14-Performance-Scaling-and-Cost-Optimization/
│   │   │   ├── SC01-Workload-Sizing-and-Query-Optimization/
│   │   │   │   ├── 01-estimating-data-size-and-memory-footprint.md
│   │   │   │   └── 02-predicate-pushdown-and-projection-pruning.md
│   │   │   ├── SC02-Parallel-Processing-and-Hot-Loop-Acceleration/
│   │   │   │   ├── 03-parallel-dataframes-with-dask.md
│   │   │   │   ├── 04-ray-data-overview.md
│   │   │   │   └── 05-numba-and-cython-for-hot-loops.md
│   │   │   ├── SC03-Benchmarking-and-Reproducibility/
│   │   │   │   ├── 06-benchmarking-pipelines.md
│   │   │   │   └── 09-benchmark-design-repeatability-and-data-skew.md
│   │   │   ├── SC04-Compute-Cost-and-Unit-Economics/
│   │   │   │   ├── 07-compute-cost-optimization.md
│   │   │   │   └── 08-cost-per-gb-per-run-and-per-consumer-with-quality-and-slo-guardrails.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Performance-Scaling-and-Cost-Optimization.md
│   │   └── 17-DataOps-Release-Reliability-and-Operational-Engineering/
│   │       ├── SC01-Versioned-Delivery-Migrations-and-Contract-CI/
│   │       │   ├── 01-data-ci-cd-source-control-artifact-versioning-and-environment-isolation.md
│   │       │   ├── 02-data-migrations-expand-contract-and-backward-compatible-deployments.md
│   │       │   └── 03-schema-and-data-contract-ci-with-consumer-compatibility-tests.md
│   │       ├── SC02-Release-Validation-Promotion-and-Recovery/
│   │       │   ├── 04-shadow-runs-dual-write-and-output-reconciliation.md
│   │       │   ├── 05-data-release-gates-promotion-rollback-and-forward-fix.md
│   │       │   └── 09-recovery-drills-restore-replay-and-verified-rpo-rto.md
│   │       ├── SC03-Orchestration-Capacity-and-Service-Level-Objectives/
│   │       │   ├── 06-orchestrator-pools-concurrency-limits-priority-and-backfill-budget.md
│   │       │   └── 07-data-slos-error-budgets-freshness-and-completeness-alerts.md
│   │       ├── SC04-Lineage-Incidents-Runbooks-and-On-Call/
│   │       │   ├── 08-catalog-lineage-incident-impact-and-ownership-routing.md
│   │       │   └── 11-runbooks-on-call-postmortems-and-operational-readiness.md
│   │       ├── SC05-FinOps-and-Budget-Enforcement/
│   │       │   └── 10-finops-tagging-unit-cost-and-budget-enforcement.md
│   │       ├── Projects/
│   │       │   ├── 01-release-and-recover-a-production-style-data-pipeline.md
│   │       │   └── project-acceptance-criteria.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       └── practice-questions.md
│   ├── C06-Enterprise Data Platform Engineering and Integrated Assessment/
│   │   ├── 15-Data-Platform-Architecture-and-Data-Products/
│   │   │   ├── SC01-Platform-Architecture-Patterns-and-Deployment-Topology/
│   │   │   │   ├── 01-lambda-vs-kappa-architecture.md
│   │   │   │   └── 06-multi-tenant-and-multi-region-data-platforms.md
│   │   │   ├── SC02-Domain-Ownership-Data-Products-and-Consumer-SLOs/
│   │   │   │   ├── 02-data-mesh-principles-and-domain-ownership.md
│   │   │   │   ├── 03-data-products-and-slas.md
│   │   │   │   └── 09-operational-data-product-slo-and-consumer-contract-verification.md
│   │   │   ├── SC03-Master-Data-Metadata-and-Schema-Evolution/
│   │   │   │   ├── 04-master-data-management-and-entity-resolution.md
│   │   │   │   ├── 05-metadata-driven-platform-design.md
│   │   │   │   └── 08-canonical-metadata-schema-migration-v2-to-v3-and-regression-evidence.md
│   │   │   ├── SC04-Build-vs-Buy-and-Vendor-Selection/
│   │   │   │   └── 07-build-vs-buy-and-vendor-selection.md
│   │   │   ├── 03_data_products_and_slas/
│   │   │   │   ├── CONSUMER_ONBOARDING.md
│   │   │   │   ├── README.md
│   │   │   │   ├── data/
│   │   │   │   │   ├── consumer_list.json
│   │   │   │   │   ├── orders_snapshot.json
│   │   │   │   │   ├── schema_v1.json
│   │   │   │   │   ├── schema_v2_breaking.json
│   │   │   │   │   └── slo_history.json
│   │   │   │   ├── product_lab.py
│   │   │   │   ├── pyproject.toml
│   │   │   │   ├── reports/
│   │   │   │   │   ├── notification_outbox.json
│   │   │   │   │   └── slo_report.json
│   │   │   │   ├── specs/
│   │   │   │   │   ├── customer_360.yaml
│   │   │   │   │   └── orders.yaml
│   │   │   │   └── tests/
│   │   │   │       └── test_product_lab.py
│   │   │   ├── 04-master-data-management-and-entity-resolution/
│   │   │   │   ├── README.md
│   │   │   │   ├── data/
│   │   │   │   │   ├── incremental_records.json
│   │   │   │   │   └── source_records.json
│   │   │   │   ├── pyproject.toml
│   │   │   │   ├── reports/
│   │   │   │   │   └── run_report.json
│   │   │   │   ├── resolver.py
│   │   │   │   ├── run_lab.py
│   │   │   │   ├── splink_runner.py
│   │   │   │   └── tests/
│   │   │   │       └── test_resolver.py
│   │   │   ├── 05-metadata-driven-platform-design/
│   │   │   │   ├── 05_metadata_platform/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── configs/
│   │   │   │   │   │   ├── customers.yaml
│   │   │   │   │   │   ├── orders.yaml
│   │   │   │   │   │   └── product_catalog.yaml
│   │   │   │   │   ├── data/
│   │   │   │   │   │   ├── data_customers.csv
│   │   │   │   │   │   ├── data_orders.csv
│   │   │   │   │   │   └── data_products.csv
│   │   │   │   │   ├── fixtures/
│   │   │   │   │   │   ├── expected_crm_plan_contract.json
│   │   │   │   │   │   └── legacy_customers_v1.yaml
│   │   │   │   │   ├── generated/
│   │   │   │   │   │   ├── commerce_orders.plan.json
│   │   │   │   │   │   ├── crm_customers.plan.json
│   │   │   │   │   │   ├── erp_product_catalog.plan.json
│   │   │   │   │   │   ├── governance_policies.json
│   │   │   │   │   │   ├── stg_commerce_orders.sql
│   │   │   │   │   │   ├── stg_crm_customers.sql
│   │   │   │   │   │   └── stg_erp_product_catalog.sql
│   │   │   │   │   ├── metadata_platform.py
│   │   │   │   │   ├── pyproject.toml
│   │   │   │   │   ├── reports/
│   │   │   │   │   │   ├── commerce_orders.openlineage.json
│   │   │   │   │   │   ├── crm_customers.openlineage.json
│   │   │   │   │   │   ├── erp_product_catalog.openlineage.json
│   │   │   │   │   │   └── run_history.jsonl
│   │   │   │   │   ├── run_lab.py
│   │   │   │   │   ├── schema/
│   │   │   │   │   │   ├── generate_json_schema.py
│   │   │   │   │   │   └── metadata-v2.schema.json
│   │   │   │   │   ├── templates/
│   │   │   │   │   │   └── staging_model.sql.j2
│   │   │   │   │   └── tests/
│   │   │   │   │       └── test_platform.py
│   │   │   │   ├── README.md
│   │   │   │   ├── configs/
│   │   │   │   │   ├── customers.yaml
│   │   │   │   │   ├── orders.yaml
│   │   │   │   │   └── product_catalog.yaml
│   │   │   │   ├── data/
│   │   │   │   │   ├── data_customers.csv
│   │   │   │   │   ├── data_orders.csv
│   │   │   │   │   └── data_products.csv
│   │   │   │   ├── fixtures/
│   │   │   │   │   ├── expected_crm_plan_contract.json
│   │   │   │   │   └── legacy_customers_v1.yaml
│   │   │   │   ├── generated/
│   │   │   │   │   ├── commerce_orders.plan.json
│   │   │   │   │   ├── crm_customers.plan.json
│   │   │   │   │   ├── erp_product_catalog.plan.json
│   │   │   │   │   ├── generated_manifest.json
│   │   │   │   │   ├── governance_policies.json
│   │   │   │   │   ├── sources.yml
│   │   │   │   │   ├── stg_commerce_orders.sql
│   │   │   │   │   ├── stg_crm_customers.sql
│   │   │   │   │   └── stg_erp_product_catalog.sql
│   │   │   │   ├── metadata_platform.py
│   │   │   │   ├── pyproject.toml
│   │   │   │   ├── reports/
│   │   │   │   │   ├── commerce_orders.openlineage.json
│   │   │   │   │   ├── crm_customers.openlineage.json
│   │   │   │   │   ├── erp_product_catalog.openlineage.json
│   │   │   │   │   └── run_history.jsonl
│   │   │   │   ├── run_lab.py
│   │   │   │   ├── schema/
│   │   │   │   │   ├── generate_json_schema.py
│   │   │   │   │   └── metadata-v3.schema.json
│   │   │   │   ├── templates/
│   │   │   │   │   └── staging_model.sql.j2
│   │   │   │   └── tests/
│   │   │   │       └── test_platform.py
│   │   │   ├── 06-multi-tenant-and-multi-region-data-platforms/
│   │   │   │   └── experiments/
│   │   │   │       └── 06_multi_tenant/
│   │   │   │           ├── README.md
│   │   │   │           ├── docker-compose.yml
│   │   │   │           ├── docs/
│   │   │   │           │   ├── architecture.md
│   │   │   │           │   └── offboarding.md
│   │   │   │           ├── outputs/
│   │   │   │           │   ├── 11111111-1111-1111-1111-111111111111-export-manifest.json
│   │   │   │           │   └── audit.jsonl
│   │   │   │           ├── postgres/
│   │   │   │           │   ├── bootstrap.sql
│   │   │   │           │   └── silo_variant.sql
│   │   │   │           ├── pyproject.toml
│   │   │   │           ├── run_lab.py
│   │   │   │           ├── tenancy_lab.py
│   │   │   │           └── tests/
│   │   │   │               ├── test_postgres_rls.py
│   │   │   │               └── test_simulation.py
│   │   │   ├── 07-build-vs-buy-and-vendor-selection/
│   │   │   │   └── experiments/
│   │   │   │       └── 07_build_vs_buy/
│   │   │   │           ├── README.md
│   │   │   │           ├── assumptions.json
│   │   │   │           ├── docs/
│   │   │   │           │   └── adr/
│   │   │   │           │       └── ADR-007.md
│   │   │   │           ├── model.py
│   │   │   │           ├── outputs/
│   │   │   │           │   ├── scorecard_results.csv
│   │   │   │           │   └── tco_results.csv
│   │   │   │           ├── poc_plan.md
│   │   │   │           ├── scorecard.json
│   │   │   │           └── tests/
│   │   │   │               └── test_model.py
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Platform-Architecture-and-Data-Products.md
│   │   ├── 16-Self-Service-Data-Platform-Engineering/
│   │   │   ├── SC01-Platform-Product-Operating-Model-and-Developer-Experience/
│   │   │   │   ├── 01-platform-as-product-user-journeys-and-golden-paths.md
│   │   │   │   ├── 09-developer-portal-catalog-discovery-and-consumer-onboarding.md
│   │   │   │   └── 13-platform-adoption-metrics-and-operating-model.md
│   │   │   ├── SC02-Control-Plane-Declarative-Specs-and-Registries/
│   │   │   │   ├── 02-control-plane-vs-data-plane-and-resource-lifecycle.md
│   │   │   │   ├── 03-declarative-pipeline-specs-schema-validation-and-plan-generation.md
│   │   │   │   └── 04-connector-registry-dataset-registry-and-template-catalog.md
│   │   │   ├── SC03-Provisioning-Tenant-Lifecycle-and-Policy-Admission/
│   │   │   │   ├── 05-self-service-provisioning-with-reviewed-iac-and-service-accounts.md
│   │   │   │   ├── 06-tenant-onboarding-rbac-quotas-isolation-and-offboarding.md
│   │   │   │   └── 07-policy-as-code-admission-checks-and-approved-exception-workflow.md
│   │   │   ├── SC04-Workflow-Promotion-API-CLI-and-State-Reconciliation/
│   │   │   │   ├── 08-workflow-registry-deployment-promotion-and-versioned-contracts.md
│   │   │   │   ├── 10-platform-api-and-cli-with-dry-run-idempotency-and-audit-events.md
│   │   │   │   └── 11-metadata-event-bus-and-reconciliation-of-desired-vs-actual-state.md
│   │   │   ├── SC05-Metering-Chargeback-and-Platform-SLOs/
│   │   │   │   └── 12-usage-metering-chargeback-showback-and-platform-slo.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-metadata-driven-self-service-pipeline-control-plane.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   └── 99-Integrated-Stage-Capstone/
│   │       ├── 01-enterprise-batch-and-streaming-lakehouse-platform.md
│   │       ├── 02-self-service-data-product-onboarding-and-dataops-release.md
│   │       ├── 03-platform-reliability-security-cost-and-disaster-recovery-drill.md
│   │       ├── 04-one-primary-cloud-or-managed-platform-deployment-and-teardown.md
│   │       ├── README.md
│   │       ├── acceptance-criteria-and-evidence-manifest.md
│   │       ├── architecture-and-decision-log.md
│   │       ├── prerequisite-remediation-and-retest.md
│   │       ├── runbook-and-recovery-drill.md
│   │       └── security-privacy-and-cost-review.md
│   ├── C07-Cloud and Commercial Data Platform Specializations/
│   │   ├── 18-AWS-Data-Engineering-Deep-Dive/
│   │   │   ├── SC01-AWS-Architecture-Object-Storage-and-Catalog/
│   │   │   │   ├── 01-aws-data-services-landscape-and-reference-architectures.md
│   │   │   │   ├── 02-s3-tables-access-points-and-batch-operations.md
│   │   │   │   └── 03-glue-data-catalog-crawlers-and-schema-management.md
│   │   │   ├── SC02-Batch-ETL-Query-Engines-and-Warehouses/
│   │   │   │   ├── 04-glue-etl-jobs-and-glue-data-quality.md
│   │   │   │   ├── 05-athena-advanced-partition-projection-ctas-and-iceberg.md
│   │   │   │   ├── 07-redshift-deep-dive-serverless-spectrum-and-data-sharing.md
│   │   │   │   └── 09-emr-on-ec2-eks-and-serverless.md
│   │   │   ├── SC03-Streaming-CDC-and-Orchestration/
│   │   │   │   ├── 08-kinesis-data-streams-firehose-and-msk.md
│   │   │   │   ├── 10-step-functions-eventbridge-and-mwaa-orchestration.md
│   │   │   │   └── 11-dms-and-zero-etl-integrations.md
│   │   │   ├── SC04-Governance-Identity-Networking-and-Data-Discovery/
│   │   │   │   ├── 06-lake-formation-permissions-and-governance.md
│   │   │   │   ├── 13-kms-vpc-endpoints-and-private-networking-for-data.md
│   │   │   │   └── 14-sagemaker-unified-studio-and-datazone-overview.md
│   │   │   ├── SC05-Observability-Cost-and-Sandbox-Guardrails/
│   │   │   │   ├── 12-cloudwatch-cloudtrail-and-cost-explorer-for-data.md
│   │   │   │   └── 15-aws-budget-guardrails-iam-sandbox-and-verified-teardown.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-AWS-Data-Engineering-Deep-Dive.md
│   │   ├── 19-Databricks-Lakehouse-Platform-Deep-Dive/
│   │   │   ├── SC01-Databricks-Architecture-Compute-and-Development/
│   │   │   │   ├── 01-databricks-architecture-workspaces-and-planes.md
│   │   │   │   ├── 02-compute-clusters-serverless-and-sql-warehouses.md
│   │   │   │   └── 03-notebooks-git-folders-and-project-structure.md
│   │   │   ├── SC02-Catalog-Governance-and-Data-Sharing/
│   │   │   │   ├── 04-unity-catalog-deep-dive-volumes-locations-and-permissions.md
│   │   │   │   └── 11-delta-sharing-and-marketplace.md
│   │   │   ├── SC03-Lakeflow-Ingestion-Pipelines-and-Orchestration/
│   │   │   │   ├── 05-auto-loader-and-incremental-file-ingestion.md
│   │   │   │   ├── 06-lakeflow-connect-managed-ingestion.md
│   │   │   │   ├── 07-lakeflow-declarative-pipelines-and-expectations.md
│   │   │   │   └── 08-lakeflow-jobs-orchestration.md
│   │   │   ├── SC04-Performance-SQL-Analytics-and-ML-Handoff/
│   │   │   │   ├── 09-photon-performance-and-predictive-optimization.md
│   │   │   │   ├── 10-databricks-sql-ai-bi-dashboards-and-genie.md
│   │   │   │   └── 14-mlflow-and-feature-engineering-handoff.md
│   │   │   ├── SC05-Deployment-Automation-Cost-and-Feature-Availability/
│   │   │   │   ├── 12-databricks-asset-bundles-and-ci-cd.md
│   │   │   │   ├── 13-cost-management-and-system-tables.md
│   │   │   │   ├── 15-declarative-automation-bundles-former-asset-bundles-version-aware-deployment.md
│   │   │   │   └── 16-lakeflow-feature-availability-and-workspace-cost-guardrails.md
│   │   │   ├── README.md
│   │   │   ├── interview-practice.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Databricks-Lakehouse-Platform-Deep-Dive.md
│   │   ├── 20-Snowflake-Deep-Dive/
│   │   │   ├── SC01-Snowflake-Architecture-Compute-and-Storage-Optimization/
│   │   │   │   ├── 01-snowflake-architecture-storage-compute-and-services.md
│   │   │   │   ├── 02-virtual-warehouses-sizing-and-scaling.md
│   │   │   │   └── 03-micro-partitions-clustering-and-pruning.md
│   │   │   ├── SC02-Ingestion-Incremental-Processing-and-Snowpark/
│   │   │   │   ├── 04-stages-copy-into-and-snowpipe.md
│   │   │   │   ├── 05-streams-tasks-and-dynamic-tables.md
│   │   │   │   └── 06-snowpark-python-and-udfs.md
│   │   │   ├── SC03-Recovery-Access-Governance-and-Data-Sharing/
│   │   │   │   ├── 07-time-travel-cloning-and-zero-copy.md
│   │   │   │   ├── 08-rbac-masking-policies-and-row-access.md
│   │   │   │   └── 09-data-sharing-and-marketplace.md
│   │   │   ├── SC04-Cost-Monitoring-and-Spend-Guardrails/
│   │   │   │   ├── 10-cost-monitoring-and-resource-monitors.md
│   │   │   │   └── 11-snowflake-budgets-vs-resource-monitors-and-serverless-spend.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Snowflake-Deep-Dive.md
│   │   ├── 21-Google-Cloud-BigQuery-and-GCP-Data-Engineering/
│   │   │   ├── SC01-GCP-Landscape-and-BigQuery-Architecture/
│   │   │   │   ├── 01-gcp-data-services-landscape.md
│   │   │   │   └── 02-bigquery-architecture-slots-and-storage.md
│   │   │   ├── SC02-BigQuery-Loading-Analytics-and-Query-Cost/
│   │   │   │   ├── 03-partitioning-clustering-and-query-cost-control.md
│   │   │   │   ├── 04-bigquery-loading-streaming-and-external-tables.md
│   │   │   │   ├── 05-bigquery-ml-and-scheduled-queries.md
│   │   │   │   └── 10-bigquery-job-cost-estimation-max-bytes-billed-and-quotas.md
│   │   │   ├── SC03-Streaming-Distributed-Processing-and-Orchestration/
│   │   │   │   ├── 06-pubsub-and-dataflow-apache-beam.md
│   │   │   │   ├── 07-dataproc-and-dataproc-serverless.md
│   │   │   │   └── 08-cloud-composer-and-workflows.md
│   │   │   ├── SC04-Data-Governance-and-IAM/
│   │   │   │   └── 09-dataplex-iam-and-governance.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Google-Cloud-BigQuery-and-GCP-Data-Engineering.md
│   │   └── 22-Azure-Data-Engineering-and-Microsoft-Fabric/
│   │       ├── SC01-Azure-Data-Landscape-and-Storage/
│   │       │   ├── 01-azure-data-services-landscape.md
│   │       │   └── 02-adls-gen2-and-blob-storage.md
│   │       ├── SC02-Batch-Integration-and-Stream-Processing/
│   │       │   ├── 03-azure-data-factory-pipelines-and-mapping-data-flows.md
│   │       │   └── 05-event-hubs-and-stream-analytics.md
│   │       ├── SC03-Analytics-Lakehouse-and-Managed-Spark/
│   │       │   ├── 04-synapse-analytics-dedicated-and-serverless-pools.md
│   │       │   ├── 06-microsoft-fabric-lakehouse-and-onelake.md
│   │       │   └── 07-azure-databricks-integration.md
│   │       ├── SC04-Identity-Governance-and-Capacity-Guardrails/
│   │       │   ├── 08-entra-id-rbac-and-key-vault.md
│   │       │   ├── 09-purview-governance-and-lineage.md
│   │       │   └── 10-fabric-capacity-and-workspace-guardrails-and-service-lifecycle.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Azure-Data-Engineering-and-Microsoft-Fabric.md
│   └── README.md
├── 03-Data-Architecture-and-ML-AI-Data-Engineering/
│   ├── C01-Data Architecture Foundations, Modelling and Architectural Practice/
│   │   ├── 00-Stage-Overview-and-Completion-Gates/
│   │   │   ├── SC01-Learning-Sequence-Prerequisites-and-Cross-Roadmap-Handoffs/
│   │   │   │   ├── core-elective-and-revisit-depth-matrix.md
│   │   │   │   ├── learning-sequence-and-prerequisites.md
│   │   │   │   └── legacy-path-and-cross-roadmap-handoff-map.md
│   │   │   ├── SC02-Lab-Safety-Source-Verification-and-Completion-Evidence/
│   │   │   │   ├── sandbox-budget-and-cleanup-policy.md
│   │   │   │   ├── stage-completion-and-evidence-rubric.md
│   │   │   │   └── tool-version-and-source-register.md
│   │   │   ├── Legacy-Orientation-04-Stage-2D-Overview/
│   │   │   │   ├── Projects/
│   │   │   │   │   ├── 01-enterprise-data-architecture-capstone.md
│   │   │   │   │   └── README.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── legacy-folder-03-README.md
│   │   │   └── legacy-folder-04-README.md
│   │   ├── 01-Data-Architecture-Foundations-and-Principles/
│   │   │   ├── SC01-Architecture-Roles-Business-Domains-and-Ownership/
│   │   │   │   ├── 01-what-data-architecture-is-and-what-data-architects-do.md
│   │   │   │   ├── 02-data-architecture-vs-data-engineering-and-solution-architecture.md
│   │   │   │   └── 03-business-capabilities-domains-and-data-ownership.md
│   │   │   ├── SC02-Architecture-Principles-Lifecycle-and-Reference-Models/
│   │   │   │   ├── 04-architecture-principles-and-quality-attributes.md
│   │   │   │   ├── 05-data-architecture-lifecycle-and-governance.md
│   │   │   │   └── 06-enterprise-data-architecture-frameworks-and-reference-models.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-current-state-data-architecture-inventory.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Architecture-Foundations-and-Principles.md
│   │   ├── 02-Requirements-Constraints-and-Architecture-Decisions/
│   │   │   ├── SC01-Stakeholder-Discovery-Requirements-and-Constraints/
│   │   │   │   ├── 01-stakeholder-discovery-and-business-requirements.md
│   │   │   │   ├── 02-functional-and-non-functional-requirements.md
│   │   │   │   └── 05-constraints-assumptions-dependencies-and-risks.md
│   │   │   ├── SC02-Workload-Estimation-Service-Targets-and-Acceptance-Evidence/
│   │   │   │   ├── 03-data-volume-velocity-variety-and-growth-estimation.md
│   │   │   │   ├── 04-latency-throughput-freshness-and-availability-targets.md
│   │   │   │   └── 08-data-sli-baselines-cost-ceilings-and-acceptance-test-traceability.md
│   │   │   ├── SC03-Trade-Off-Analysis-and-Architecture-Decision-Records/
│   │   │   │   ├── 06-architecture-trade-offs-and-decision-criteria.md
│   │   │   │   └── 07-architecture-decision-records-adrs.md
│   │   │   ├── Projects/
│   │   │   │   ├── 02-requirements-and-architecture-decision-pack.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Requirements-Constraints-and-Architecture-Decisions.md
│   │   ├── 03-Conceptual-Logical-and-Physical-Data-Modeling/
│   │   │   ├── SC01-Modeling-Levels-Entities-and-Relational-Design/
│   │   │   │   ├── 01-conceptual-logical-and-physical-models.md
│   │   │   │   ├── 02-entities-relationships-cardinality-and-constraints.md
│   │   │   │   └── 03-normalization-and-relational-modeling.md
│   │   │   ├── SC02-Analytical-Historical-and-Event-Modeling/
│   │   │   │   ├── 04-dimensional-modeling-facts-dimensions-and-grain.md
│   │   │   │   ├── 05-data-vault-and-historical-modeling.md
│   │   │   │   └── 06-event-modeling-and-domain-driven-design.md
│   │   │   ├── SC03-Schema-Evolution-and-Model-Governance/
│   │   │   │   ├── 07-schema-evolution-and-backward-compatibility.md
│   │   │   │   └── 08-model-review-naming-standards-and-data-dictionaries.md
│   │   │   ├── Projects/
│   │   │   │   ├── 04-enterprise-conceptual-and-logical-data-model.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Conceptual-Logical-and-Physical-Data-Modeling.md
│   │   └── 24-Architecture-Documentation-Reviews-and-Operating-Model/
│   │       ├── SC01-Architecture-Views-Diagrams-and-Trust-Boundaries/
│   │       │   ├── 01-context-container-component-and-deployment-diagrams.md
│   │       │   ├── 02-data-flow-and-trust-boundary-diagrams.md
│   │       │   └── 03-architecture-description-and-viewpoints.md
│   │       ├── SC02-Decision-Records-Design-Reviews-and-Architecture-Standards/
│   │       │   ├── 04-architecture-decision-records-and-decision-log.md
│   │       │   ├── 05-design-reviews-threat-models-and-risk-registers.md
│   │       │   └── 06-reference-architectures-standards-and-reusable-patterns.md
│   │       ├── SC03-Operating-Model-Modernization-and-Stakeholder-Communication/
│   │       │   ├── 07-team-boundaries-ownership-and-platform-operating-model.md
│   │       │   ├── 08-migration-roadmaps-and-architecture-modernization.md
│   │       │   └── 09-communicating-trade-offs-to-technical-and-business-stakeholders.md
│   │       ├── Projects/
│   │       │   ├── 15-current-state-to-target-state-architecture-review.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Architecture-Documentation-Reviews-and-Operating-Model.md
│   ├── C02-Enterprise Data Platform, Storage and Cloud Architecture/
│   │   ├── 04-Data-Architecture-Patterns-and-Reference-Architectures/
│   │   │   ├── SC01-Enterprise-Topology-and-Data-Platform-Patterns/
│   │   │   │   ├── 01-centralized-federated-and-domain-oriented-architectures.md
│   │   │   │   ├── 02-data-warehouse-data-lake-and-lakehouse-patterns.md
│   │   │   │   └── 03-lambda-and-kappa-architectures.md
│   │   │   ├── SC02-Domain-Oriented-Metadata-Driven-Event-Patterns-and-Selection/
│   │   │   │   ├── 04-data-mesh-principles-and-domain-data-products.md
│   │   │   │   ├── 05-data-fabric-and-metadata-driven-architecture.md
│   │   │   │   ├── 06-event-driven-and-data-sharing-patterns.md
│   │   │   │   └── 07-selecting-and-combining-architecture-patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 03-reference-architecture-pattern-comparison.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Architecture-Patterns-and-Reference-Architectures.md
│   │   ├── 05-Database-and-Storage-Architecture/
│   │   │   ├── SC01-Workload-Separation-and-Database-Selection/
│   │   │   │   ├── 01-oltp-olap-and-operational-analytical-separation.md
│   │   │   │   └── 02-relational-nosql-and-specialized-database-selection.md
│   │   │   ├── SC02-Storage-Formats-Table-Design-and-Physical-Layout/
│   │   │   │   ├── 03-object-storage-and-file-format-selection.md
│   │   │   │   ├── 04-warehouse-lakehouse-and-table-format-design.md
│   │   │   │   └── 05-partitioning-indexing-clustering-and-data-layout.md
│   │   │   ├── SC03-Consistency-Replication-and-Storage-Lifecycle/
│   │   │   │   ├── 06-replication-consistency-and-transaction-boundaries.md
│   │   │   │   └── 07-retention-archival-and-data-lifecycle-storage-tiers.md
│   │   │   ├── Projects/
│   │   │   │   ├── 05-storage-technology-selection-and-logical-layout.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Database-and-Storage-Architecture.md
│   │   ├── 07-Enterprise-Data-Platform-and-Lakehouse-Architecture/
│   │   │   ├── SC01-Logical-Platform-Architecture-and-Data-Zones/
│   │   │   │   ├── 01-platform-capabilities-and-logical-reference-architecture.md
│   │   │   │   ├── 02-ingestion-storage-processing-and-consumption-zones.md
│   │   │   │   └── 03-bronze-silver-gold-and-data-product-boundaries.md
│   │   │   ├── SC02-Plane-Separation-Catalogs-and-Tenant-Isolation/
│   │   │   │   ├── 04-compute-storage-and-control-plane-separation.md
│   │   │   │   ├── 05-catalogs-metastores-and-platform-metadata.md
│   │   │   │   └── 07-multi-team-isolation-and-tenant-boundaries.md
│   │   │   ├── SC03-Self-Service-Platform-Product-and-Service-Levels/
│   │   │   │   ├── 06-self-service-platforms-and-developer-experience.md
│   │   │   │   └── 08-platform-service-levels-and-product-thinking.md
│   │   │   ├── Projects/
│   │   │   │   ├── 07-enterprise-lakehouse-reference-architecture.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Enterprise-Data-Platform-and-Lakehouse-Architecture.md
│   │   └── 08-Cloud-Hybrid-and-Multi-Cloud-Data-Architecture/
│   │       ├── SC01-Cloud-Architecture-Principles-and-Provider-Reference-Patterns/
│   │       │   ├── 01-cloud-data-architecture-principles.md
│   │       │   ├── 02-aws-data-architecture-reference-patterns.md
│   │       │   ├── 03-azure-data-architecture-reference-patterns.md
│   │       │   └── 04-gcp-data-architecture-reference-patterns.md
│   │       ├── SC02-Networking-Identity-and-Hybrid-Integration/
│   │       │   ├── 05-networking-identity-and-private-connectivity.md
│   │       │   └── 06-hybrid-connectivity-and-on-premises-integration.md
│   │       ├── SC03-Portability-Infrastructure-as-Code-and-Environment-Strategy/
│   │       │   ├── 07-portability-lock-in-and-multi-cloud-trade-offs.md
│   │       │   └── 08-infrastructure-as-code-and-environment-strategy.md
│   │       ├── Projects/
│   │       │   ├── 08-cloud-platform-architecture-comparison.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Cloud-Hybrid-and-Multi-Cloud-Data-Architecture.md
│   ├── C03-Data Integration, Streaming and Serving Architecture/
│   │   ├── 06-Data-Integration-and-Interoperability/
│   │   │   ├── SC01-Batch-CDC-and-Connector-Integration-Patterns/
│   │   │   │   ├── 01-batch-etl-elt-and-incremental-ingestion.md
│   │   │   │   ├── 02-change-data-capture-and-database-replication.md
│   │   │   │   └── 03-apis-files-and-managed-connectors.md
│   │   │   ├── SC02-Event-Contracts-Schema-Compatibility-and-Data-Sharing/
│   │   │   │   ├── 04-streaming-events-and-message-contracts.md
│   │   │   │   ├── 05-data-contracts-schema-registry-and-compatibility.md
│   │   │   │   └── 06-data-virtualization-federation-and-data-sharing.md
│   │   │   ├── SC03-Integration-Correctness-Pattern-Selection-and-Failure-Handling/
│   │   │   │   ├── 07-idempotency-deduplication-and-reconciliation.md
│   │   │   │   └── 08-integration-pattern-selection-and-failure-handling.md
│   │   │   ├── Projects/
│   │   │   │   ├── 06-cross-system-data-integration-design.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Integration-and-Interoperability.md
│   │   ├── 09-Streaming-and-Real-Time-Data-Architecture/
│   │   │   ├── SC01-Real-Time-Requirements-Event-Backbones-Replay-and-Serving/
│   │   │   │   ├── 01-real-time-use-cases-and-latency-budgets.md
│   │   │   │   ├── 02-event-brokers-topics-partitions-and-retention.md
│   │   │   │   ├── 05-cdc-event-backbones-and-replay.md
│   │   │   │   └── 06-real-time-serving-stores-and-materialized-views.md
│   │   │   ├── SC02-Event-Time-State-Delivery-Semantics-and-Failure-Modes/
│   │   │   │   ├── 03-event-time-processing-ordering-and-watermarks.md
│   │   │   │   ├── 04-stream-processing-state-and-delivery-semantics.md
│   │   │   │   └── 07-late-events-backpressure-and-stream-failure-modes.md
│   │   │   ├── Projects/
│   │   │   │   ├── 09-real-time-risk-monitoring-architecture.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Streaming-and-Real-Time-Data-Architecture.md
│   │   └── 14-Data-Access-Serving-Semantic-and-AI-Data-Architecture/
│   │       ├── SC01-Analytical-Operational-and-Contract-Based-Data-Serving/
│   │       │   ├── 01-analytical-serving-patterns-and-consumer-needs.md
│   │       │   ├── 02-warehouse-marts-and-semantic-layers.md
│   │       │   ├── 03-operational-data-serving-and-low-latency-access.md
│   │       │   ├── 07-data-products-apis-and-consumer-contracts.md
│   │       │   └── 08-access-patterns-cache-strategy-and-freshness.md
│   │       ├── SC02-ML-RAG-Vector-and-Agent-Data-Serving-Boundaries/
│   │       │   ├── 04-feature-platforms-and-training-serving-consistency.md
│   │       │   ├── 05-document-data-embedding-and-vector-pipelines.md
│   │       │   ├── 06-rag-knowledge-data-and-permission-aware-retrieval.md
│   │       │   └── 09-agent-state-memory-and-evaluation-data-architecture-boundaries.md
│   │       ├── Projects/
│   │       │   ├── 14-analytics-and-ai-data-serving-architecture.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Data-Access-Serving-Semantic-and-AI-Data-Architecture.md
│   ├── C04-Data Governance, Reliability and Architecture Optimization/
│   │   ├── 10-Data-Governance-Security-Privacy-and-Compliance/
│   │   │   ├── SC01-Governance-Accountability-Classification-and-Policy-Enforcement/
│   │   │   │   ├── 01-governance-operating-model-and-accountability.md
│   │   │   │   ├── 02-data-classification-sensitivity-and-criticality.md
│   │   │   │   └── 09-governance-by-design-and-policy-enforcement.md
│   │   │   ├── SC02-Identity-Encryption-and-Sensitive-Data-Protection/
│   │   │   │   ├── 03-identity-access-control-and-least-privilege.md
│   │   │   │   ├── 04-encryption-key-management-and-secrets.md
│   │   │   │   └── 05-pii-masking-tokenization-and-de-identification.md
│   │   │   ├── SC03-Privacy-Purpose-Retention-and-Deletion-Propagation/
│   │   │   │   ├── 06-consent-purpose-limitation-and-data-residency.md
│   │   │   │   ├── 07-retention-deletion-legal-holds-and-auditability.md
│   │   │   │   └── 10-privacy-rights-deletion-propagation-across-backups-derived-data-and-indexes.md
│   │   │   ├── SC04-Regulatory-Control-Evidence-and-Legal-Review/
│   │   │   │   ├── 08-regulatory-controls-and-evidence-design.md
│   │   │   │   └── 11-jurisdiction-and-sector-specific-control-evidence-with-legal-review.md
│   │   │   ├── Projects/
│   │   │   │   ├── 10-sensitive-data-governance-and-access-design.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Governance-Security-Privacy-and-Compliance.md
│   │   ├── 11-Metadata-Lineage-Quality-and-Master-Data/
│   │   │   ├── SC01-Metadata-Catalogs-Lineage-and-Interoperability/
│   │   │   │   ├── 01-business-technical-and-operational-metadata.md
│   │   │   │   ├── 02-data-catalogs-discovery-and-classification.md
│   │   │   │   ├── 03-end-to-end-lineage-and-impact-analysis.md
│   │   │   │   ├── 08-metadata-standards-and-interoperability.md
│   │   │   │   └── 09-metadata-catalog-lineage-interoperability-and-impact-test-design.md
│   │   │   ├── SC02-Data-Quality-Observability-and-Service-Levels/
│   │   │   │   ├── 04-data-quality-dimensions-and-critical-data-elements.md
│   │   │   │   └── 05-data-observability-and-quality-service-levels.md
│   │   │   ├── SC03-Master-Reference-Data-and-Entity-Resolution/
│   │   │   │   ├── 06-master-data-management-and-golden-records.md
│   │   │   │   └── 07-reference-data-entity-resolution-and-identifiers.md
│   │   │   ├── Projects/
│   │   │   │   ├── 11-enterprise-metadata-and-lineage-design.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Metadata-Lineage-Quality-and-Master-Data.md
│   │   ├── 12-Reliability-Resilience-and-Disaster-Recovery/
│   │   │   ├── SC01-Reliability-Objectives-Failure-Domains-and-Availability/
│   │   │   │   ├── 01-reliability-objectives-sli-slo-and-sla.md
│   │   │   │   ├── 02-failure-domains-and-blast-radius.md
│   │   │   │   └── 03-high-availability-and-redundancy-patterns.md
│   │   │   ├── SC02-Backup-Recovery-Disaster-Recovery-and-Reprocessing/
│   │   │   │   ├── 04-backup-restore-and-recovery-validation.md
│   │   │   │   ├── 05-rpo-rto-and-disaster-recovery-strategies.md
│   │   │   │   └── 06-replay-reprocessing-and-backfill-architecture.md
│   │   │   ├── SC03-Incident-Response-Business-Continuity-and-Resilience-Tests/
│   │   │   │   ├── 07-incident-response-runbooks-and-postmortems.md
│   │   │   │   └── 08-business-continuity-and-resilience-testing.md
│   │   │   ├── Projects/
│   │   │   │   ├── 12-disaster-recovery-and-resilience-plan.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Reliability-Resilience-and-Disaster-Recovery.md
│   │   └── 13-Performance-Scalability-and-Cost-Architecture/
│   │       ├── SC01-Capacity-Planning-Queueing-and-Workload-Estimation/
│   │       │   ├── 01-capacity-planning-and-growth-forecasting.md
│   │       │   └── 02-throughput-latency-concurrency-and-queueing.md
│   │       ├── SC02-Data-Locality-Scaling-Partitioning-and-Caching/
│   │       │   ├── 03-query-performance-and-data-locality.md
│   │       │   ├── 04-scaling-partitioning-sharding-and-hotspots.md
│   │       │   └── 05-caching-materialization-and-serving-trade-offs.md
│   │       ├── SC03-Cost-Modeling-Performance-Testing-and-Evidence-Based-Optimization/
│   │       │   ├── 06-cost-modeling-unit-economics-and-finops.md
│   │       │   ├── 07-performance-testing-and-capacity-validation.md
│   │       │   └── 08-architecture-optimization-with-measured-evidence.md
│   │       ├── Projects/
│   │       │   ├── 13-capacity-cost-and-performance-review.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       ├── practice-questions.md
│   │       └── roadmap-Performance-Scalability-and-Cost-Architecture.md
│   ├── C05-ML Training Data, Feature Platforms and MLOps Data Engineering/
│   │   ├── 15-Big-Data-ML-and-MLOps-Handoff/
│   │   │   ├── SC01-Distributed-ML-Features-and-Training-Data/
│   │   │   │   ├── 01-distributed-ml-with-spark-mllib.md
│   │   │   │   ├── 02-feature-engineering-at-scale.md
│   │   │   │   └── 03-training-data-pipelines-and-dataset-versioning.md
│   │   │   ├── SC02-Model-Serving-Handoff-and-Data-Drift/
│   │   │   │   ├── 04-model-registry-and-batch-vs-online-inference.md
│   │   │   │   └── 05-data-drift-monitoring-for-ml-pipelines.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Big-Data-ML-and-MLOps-Handoff.md
│   │   ├── 16-Training-Dataset-Engineering-for-ML-SLM-and-LLM/
│   │   │   ├── SC01-Dataset-Rights-Provenance-Versioning-and-Withdrawal/
│   │   │   │   ├── 01-dataset-requirements-source-rights-consent-provenance-and-data-sheets.md
│   │   │   │   ├── 02-dataset-identifiers-snapshots-manifests-checksums-and-reproducibility.md
│   │   │   │   └── 17-deletion-propagation-dataset-withdrawal-and-downstream-model-impact.md
│   │   │   ├── SC02-Dataset-Splitting-Labeling-and-Holdout-Protection/
│   │   │   │   ├── 03-entity-time-and-group-aware-train-validation-test-splitting.md
│   │   │   │   ├── 04-label-definition-annotation-guidelines-review-and-inter-annotator-agreement.md
│   │   │   │   ├── 05-label-delay-censored-labels-noisy-labels-and-selection-bias-awareness.md
│   │   │   │   └── 16-train-eval-overlap-detection-data-leakage-and-holdout-protection.md
│   │   │   ├── SC03-Cleaning-Deduplication-Privacy-and-Synthetic-Data-Quality/
│   │   │   │   ├── 06-data-cleaning-exact-and-near-duplicate-detection-minhash-and-contamination.md
│   │   │   │   ├── 07-language-detection-pii-redaction-quality-filters-and-quarantine.md
│   │   │   │   └── 11-synthetic-data-generation-lineage-validation-and-bias-limitations.md
│   │   │   ├── SC04-Pretraining-Fine-Tuning-and-Preference-Datasets/
│   │   │   │   ├── 08-pretraining-corpus-ingestion-deduplication-and-data-mixture-versioning.md
│   │   │   │   ├── 09-supervised-fine-tuning-chat-tool-call-and-structured-output-datasets.md
│   │   │   │   └── 10-preference-pair-and-reward-data-provenance-and-quality-control.md
│   │   │   ├── SC05-Tokenization-Formats-Scalable-Processing-and-Multimodal-Integrity/
│   │   │   │   ├── 12-tokenizer-version-token-counting-packing-sharding-and-sequence-length.md
│   │   │   │   ├── 13-dataset-formats-arrow-parquet-hugging-face-datasets-webdataset-and-jsonl.md
│   │   │   │   ├── 14-parallel-data-preprocessing-ray-data-spark-and-streaming-loaders.md
│   │   │   │   └── 15-image-audio-video-metadata-licenses-and-multimodal-sample-integrity.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-versioned-domain-training-and-fine-tuning-dataset.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   ├── 17-ML-Feature-Engineering-and-Feature-Platforms/
│   │   │   ├── SC01-Feature-Contracts-Temporal-Correctness-and-Leakage-Prevention/
│   │   │   │   ├── 01-entities-event-timestamps-created-timestamps-and-feature-contracts.md
│   │   │   │   └── 02-point-in-time-correct-joins-and-label-leakage-prevention.md
│   │   │   ├── SC02-Batch-and-Streaming-Feature-Computation/
│   │   │   │   ├── 03-batch-feature-computation-sql-spark-and-incremental-aggregates.md
│   │   │   │   └── 04-streaming-features-windowing-late-events-and-freshness.md
│   │   │   ├── SC03-Feature-Store-Architecture-Feast-and-Online-Serving/
│   │   │   │   ├── 05-feature-store-offline-online-registry-and-materialization.md
│   │   │   │   ├── 06-feast-feature-views-entities-historical-and-online-retrieval.md
│   │   │   │   └── 07-online-store-redis-key-design-ttl-and-stale-feature-handling.md
│   │   │   ├── SC04-Training-Serving-Consistency-Versioning-and-Ownership/
│   │   │   │   ├── 08-training-serving-consistency-transformation-reuse-and-skew-tests.md
│   │   │   │   └── 09-feature-versioning-backfills-ownership-and-access-control.md
│   │   │   ├── SC05-Feature-Quality-Monitoring-SLOs-and-Cost/
│   │   │   │   ├── 10-feature-quality-freshness-drift-and-null-distribution-monitoring.md
│   │   │   │   └── 11-feature-platform-slo-latency-cost-and-reconciliation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-point-in-time-correct-offline-and-online-feature-platform.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   └── 18-Data-Engineering-for-MLOps-and-Continuous-Training/
│   │       ├── SC01-Dataset-Versioning-Lineage-and-Release-Gates/
│   │       │   ├── 01-data-versioning-dvc-lakefs-and-table-snapshot-selection.md
│   │       │   ├── 02-data-to-model-lineage-mlflow-artifact-dataset-and-run-identifiers.md
│   │       │   ├── 03-training-data-validation-and-schema-distribution-quality-gates.md
│   │       │   └── 05-dataset-release-review-reproducibility-and-rollback.md
│   │       ├── SC02-Orchestration-Training-Handoff-and-Retraining-Approval/
│   │       │   ├── 04-orchestrated-feature-dataset-training-handoff-and-trigger-policy.md
│   │       │   └── 10-retraining-data-selection-and-approval-not-blind-automatic-retraining.md
│   │       ├── SC03-Batch-and-Online-Inference-Data-Contracts/
│   │       │   ├── 06-batch-inference-input-output-contracts-and-idempotent-prediction-writes.md
│   │       │   └── 07-online-inference-request-prediction-actual-outcome-join-and-label-delay.md
│   │       ├── SC04-Monitoring-Feedback-Quality-and-Privacy/
│   │       │   ├── 08-drift-data-quality-and-model-performance-distinction.md
│   │       │   ├── 09-feedback-loop-sampling-bias-and-human-label-review.md
│   │       │   └── 11-monitoring-data-retention-privacy-access-and-incident-lineage.md
│   │       ├── Projects/
│   │       │   ├── 01-build-a-versioned-dataset-release-and-model-monitoring-data-pipeline.md
│   │       │   └── project-acceptance-criteria.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       └── practice-questions.md
│   ├── C06-Multimodal, Enterprise RAG and Knowledge Data Engineering/
│   │   ├── 19-Unstructured-and-Multimodal-Enterprise-Data-Ingestion/
│   │   │   ├── SC01-Source-Connectors-Incremental-Sync-and-Document-Lifecycle/
│   │   │   │   ├── 01-document-repository-connectors-sharepoint-s3-gcs-adls-and-api-patterns.md
│   │   │   │   ├── 02-incremental-sync-stable-source-ids-content-hashes-and-change-tokens.md
│   │   │   │   └── 09-document-versioning-deduplication-deletes-and-tombstones.md
│   │   │   ├── SC02-Document-Extraction-OCR-Multimodal-and-Normalization/
│   │   │   │   ├── 03-pdf-docx-html-email-image-and-table-extraction-with-parser-selection.md
│   │   │   │   ├── 04-ocr-layout-reading-order-tables-and-confidence-metadata.md
│   │   │   │   ├── 05-audio-transcripts-video-segments-and-multimodal-metadata-awareness.md
│   │   │   │   └── 06-document-normalization-language-detection-and-canonical-record-schema.md
│   │   │   ├── SC03-Permission-Inheritance-and-Untrusted-Document-Safety/
│   │   │   │   ├── 07-source-acls-identity-mapping-classification-and-permission-inheritance.md
│   │   │   │   └── 08-malicious-documents-prompt-injection-marking-parser-sandbox-and-file-limits.md
│   │   │   ├── SC04-Extraction-Quality-Storage-and-Lineage/
│   │   │   │   ├── 10-extraction-quality-golden-documents-and-human-review.md
│   │   │   │   └── 11-object-store-raw-artifacts-parsed-records-and-lineage.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-an-incremental-permission-preserving-document-ingestion-pipeline.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   └── 20-Enterprise-RAG-Knowledge-and-Vector-Data-Engineering/
│   │       ├── SC01-Document-Chunk-Identity-Provenance-and-Knowledge-Contracts/
│   │       │   ├── 01-canonical-document-chunk-identity-and-source-citation-metadata.md
│   │       │   ├── 02-chunking-strategies-semantic-layout-aware-and-parent-child.md
│   │       │   └── 13-knowledge-catalog-provenance-citation-validation-and-data-product-contracts.md
│   │       ├── SC02-Embedding-Generation-Versioning-and-Pipeline-Cost/
│   │       │   ├── 03-embedding-model-version-vector-dimension-metric-and-index-compatibility.md
│   │       │   └── 04-embedding-batch-pipelines-rate-limits-retries-cache-and-cost.md
│   │       ├── SC03-Vector-Store-Hybrid-Indexing-and-Retrieval-Architecture/
│   │       │   ├── 05-pgvector-primary-lab-qdrant-milvus-weaviate-and-managed-vector-store-comparison.md
│   │       │   └── 07-sparse-dense-hybrid-indexing-bm25-and-rank-fusion-handoff.md
│   │       ├── SC04-Tenant-Authorization-Revocation-and-Cache-Invalidation/
│   │       │   ├── 06-metadata-filtering-tenant-boundaries-and-query-time-acl-enforcement.md
│   │       │   └── 09-acl-changes-revocation-freshness-and-cache-invalidation.md
│   │       ├── SC05-Incremental-Index-Lifecycle-Migration-and-Rollback/
│   │       │   ├── 08-incremental-upsert-idempotent-indexing-and-delete-reconciliation.md
│   │       │   └── 10-index-build-blue-green-reindex-embedding-migration-and-rollback.md
│   │       ├── SC06-Retrieval-Evaluation-Index-Freshness-and-Service-Metrics/
│   │       │   ├── 11-retrieval-dataset-relevance-labels-recall-at-k-mrr-and-ndcg.md
│   │       │   └── 12-index-freshness-completeness-latency-and-cost-per-indexed-document.md
│   │       ├── Projects/
│   │       │   ├── 01-build-a-governed-incremental-hybrid-knowledge-index.md
│   │       │   └── project-acceptance-criteria.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       └── practice-questions.md
│   ├── C07-Agentic AI Data, Evaluation and Governed Operations/
│   │   ├── 21-AI-Evaluation-Telemetry-and-Feedback-Data-Platforms/
│   │   │   ├── SC01-Golden-Datasets-Annotation-Provenance-and-Holdout-Integrity/
│   │   │   │   ├── 01-versioned-golden-evaluation-datasets-and-task-taxonomies.md
│   │   │   │   ├── 02-human-annotation-rubrics-reviewer-disagreement-and-audit.md
│   │   │   │   ├── 03-prompt-model-tool-retrieval-and-dataset-version-provenance.md
│   │   │   │   └── 07-evaluation-holdout-contamination-regression-and-baseline-comparison.md
│   │   │   ├── SC02-Trace-Event-Contracts-and-Feedback-Outcome-Joins/
│   │   │   │   ├── 04-trace-event-schema-run-session-span-and-correlation-identifiers.md
│   │   │   │   └── 06-llm-response-and-retrieval-feedback-outcome-joins.md
│   │   │   ├── SC03-Sensitive-Payload-Handling-Retention-and-Tenant-Isolation/
│   │   │   │   ├── 05-redaction-minimization-sampling-and-sensitive-payload-storage.md
│   │   │   │   └── 11-retention-deletion-and-tenant-isolation-for-evaluation-data.md
│   │   │   ├── SC04-Operational-Metrics-Safety-Alerts-Replay-and-Human-Review/
│   │   │   │   ├── 08-token-usage-latency-cost-and-cost-per-successful-outcome.md
│   │   │   │   ├── 09-error-severity-safety-failures-and-data-quality-alerts.md
│   │   │   │   └── 10-offline-replay-shadow-comparison-and-human-review-queues.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-an-ai-evaluation-and-observability-data-mart.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   ├── 22-Agentic-AI-Data-State-Memory-and-Enterprise-Integration/
│   │   │   ├── SC01-Agent-Data-Plane-Boundaries-and-Workflow-Event-Contracts/
│   │   │   │   ├── 01-agent-data-plane-vs-agent-runtime-and-control-plane-boundaries.md
│   │   │   │   └── 02-workflow-run-task-tool-call-event-and-state-contracts.md
│   │   │   ├── SC02-Durable-State-Memory-Policy-and-Session-Caching/
│   │   │   │   ├── 03-durable-state-postgresql-checkpoints-and-optimistic-concurrency.md
│   │   │   │   ├── 04-conversation-history-short-term-context-and-long-term-memory-models.md
│   │   │   │   ├── 05-memory-write-policy-provenance-expiry-consent-and-deletion.md
│   │   │   │   └── 06-redis-cache-session-ttl-and-tenant-scoped-keys.md
│   │   │   ├── SC03-Enterprise-Connectors-Delegated-Identity-and-Tool-Data-Validation/
│   │   │   │   ├── 07-enterprise-read-connectors-crm-erp-ticketing-and-document-sources.md
│   │   │   │   ├── 08-delegated-user-identity-authorization-and-source-of-truth-enforcement.md
│   │   │   │   └── 09-tool-input-output-schema-validation-and-untrusted-data-boundaries.md
│   │   │   ├── SC04-Action-Reconciliation-Approval-and-Audit-Evidence/
│   │   │   │   ├── 10-idempotency-event-deduplication-outbox-and-action-reconciliation.md
│   │   │   │   └── 11-human-approval-event-records-and-audit-evidence.md
│   │   │   ├── SC05-Operational-Data-Products-Isolation-Retention-and-Service-Budgets/
│   │   │   │   ├── 12-agent-trace-replay-redacted-feedback-and-operational-data-products.md
│   │   │   │   ├── 13-cross-tenant-negative-tests-revocation-and-retention-propagation.md
│   │   │   │   └── 14-cost-budget-usage-metering-and-data-access-slo.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-governed-agent-data-plane-with-mock-tools-and-durable-state.md
│   │   │   │   └── project-acceptance-criteria.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   └── practice-questions.md
│   │   └── 23-Governed-Data-Platform-Automation-and-AI-Assisted-Operations/
│   │       ├── SC01-Automation-Boundaries-Operational-Context-and-Diagnostic-Evidence/
│   │       │   ├── 01-deterministic-automation-first-and-agent-assistance-boundaries.md
│   │       │   ├── 02-metadata-lineage-quality-and-incident-context-as-agent-readable-data.md
│   │       │   └── 03-read-only-diagnostic-tools-structured-evidence-and-provenance.md
│   │       ├── SC02-Policy-Checked-Remediation-Approval-and-Execution-Limits/
│   │       │   ├── 04-policy-checked-remediation-proposals-and-human-approval.md
│   │       │   ├── 05-dry-run-plan-review-and-blast-radius-limits.md
│   │       │   └── 06-bounded-retries-rate-limits-cost-quotas-and-kill-switch.md
│   │       ├── SC03-Replay-Approved-Action-Recovery-and-Operator-Feedback/
│   │       │   ├── 07-incident-replay-shadow-mode-and-comparison-with-deterministic-baseline.md
│   │       │   ├── 08-approved-action-idempotency-rollback-and-recovery-verification.md
│   │       │   └── 09-operator-feedback-runbook-versioning-and-auditability.md
│   │       ├── Projects/
│   │       │   ├── 01-simulate-an-ai-assisted-data-platform-incident-operations-workflow.md
│   │       │   └── project-acceptance-criteria.md
│   │       ├── README.md
│   │       ├── practice-lab-and-acceptance-evidence.md
│   │       └── practice-questions.md
│   ├── C08-Architecture Case Studies, Interviews and Integrated Capstones/
│   │   ├── 25-Enterprise-Data-Architecture-Case-Studies-and-Capstone/
│   │   │   ├── SC01-Banking-Customer-Master-Data-and-Real-Time-Risk-Case-Studies/
│   │   │   │   ├── 01-case-study-banking-data-platform.md
│   │   │   │   ├── 02-case-study-customer-360-and-master-data.md
│   │   │   │   └── 03-case-study-real-time-fraud-and-risk-platform.md
│   │   │   ├── SC02-Lakehouse-Modernization-and-Multi-Cloud-Case-Studies/
│   │   │   │   ├── 04-case-study-enterprise-lakehouse-modernization.md
│   │   │   │   └── 05-case-study-multi-cloud-data-platform.md
│   │   │   ├── SC03-RAG-ML-Feature-and-Governed-Agent-Case-Studies/
│   │   │   │   ├── 06-case-study-governed-rag-and-enterprise-knowledge.md
│   │   │   │   ├── 09-case-study-ml-feature-and-training-data-platform.md
│   │   │   │   └── 10-case-study-governed-agent-data-plane-and-platform-operations.md
│   │   │   ├── 07-capstone-requirements-and-architecture-deliverables.md
│   │   │   ├── 08-capstone-validation-defense-and-review-rubric.md
│   │   │   ├── Projects/
│   │   │   │   ├── 16-enterprise-data-architecture-capstone.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Enterprise-Data-Architecture-Case-Studies-and-Capstone.md
│   │   ├── 26-Data-Engineering-System-Design-Interviews/
│   │   │   ├── SC01-Interview-Format-Scoping-Estimation-and-Design-Framework/
│   │   │   │   ├── 01-system-design-interview-format-and-evaluation-rubric.md
│   │   │   │   ├── 02-requirements-clarification-and-scoping.md
│   │   │   │   ├── 03-back-of-the-envelope-estimation-for-data-systems.md
│   │   │   │   └── 04-a-reusable-design-framework-for-data-platforms.md
│   │   │   ├── SC02-Architecture-Trade-Offs-Diagramming-and-Failure-Deep-Dives/
│   │   │   │   ├── 05-trade-off-catalogue-batch-streaming-storage-and-engines.md
│   │   │   │   ├── 06-diagramming-and-communicating-designs.md
│   │   │   │   └── 16-failure-scenarios-and-deep-dive-follow-up-questions.md
│   │   │   ├── SC03-Batch-Streaming-CDC-and-Telemetry-Design-Cases/
│   │   │   │   ├── 07-design-case-batch-analytics-platform.md
│   │   │   │   ├── 08-design-case-real-time-clickstream-analytics.md
│   │   │   │   ├── 09-design-case-cdc-replication-to-lakehouse.md
│   │   │   │   ├── 11-design-case-log-and-metrics-analytics-at-scale.md
│   │   │   │   ├── 12-design-case-ad-attribution-and-deduplication.md
│   │   │   │   └── 13-design-case-iot-telemetry-ingestion.md
│   │   │   ├── SC04-ML-Feature-RAG-and-Privacy-Design-Cases/
│   │   │   │   ├── 10-design-case-ml-feature-platform.md
│   │   │   │   ├── 14-design-case-gdpr-deletion-across-a-platform.md
│   │   │   │   └── 15-design-case-rag-and-vector-data-platform.md
│   │   │   ├── SC05-Behavioral-Take-Home-Mock-Interviews-and-Self-Review/
│   │   │   │   ├── 17-behavioural-interviews-for-data-engineers.md
│   │   │   │   ├── 18-take-home-assignments-and-live-pipeline-coding.md
│   │   │   │   └── 19-mock-interview-plans-and-self-review.md
│   │   │   ├── README.md
│   │   │   ├── practice-lab-and-acceptance-evidence.md
│   │   │   ├── practice-questions.md
│   │   │   └── roadmap-Data-Engineering-System-Design-Interviews.md
│   │   └── 99-Integrated-Stage-Capstone/
│   │       ├── 01-enterprise-data-architecture-and-migration-design.md
│   │       ├── 02-reproducible-ml-training-and-feature-data-platform.md
│   │       ├── 03-permission-aware-enterprise-rag-knowledge-data-platform.md
│   │       ├── 04-governed-agent-data-state-and-evaluation-platform.md
│   │       ├── 05-integrated-enterprise-data-platform-technical-defense.md
│   │       ├── README.md
│   │       ├── acceptance-criteria-and-evidence-manifest.md
│   │       ├── architecture-and-decision-log.md
│   │       ├── prerequisite-remediation-and-retest.md
│   │       ├── runbook-and-recovery-drill.md
│   │       └── security-privacy-and-cost-review.md
│   └── README.md
├── README.md
├── cross-roadmap-prerequisite-and-role-matrix.md
├── curriculum-change-and-legacy-path-register.md
├── curriculum-source-register.md
└── shared-project-evidence-and-freeze-standard.md
```
