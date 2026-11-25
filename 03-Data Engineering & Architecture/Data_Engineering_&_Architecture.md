# Data Engineering & Architecture — Project Tree

```text
03-Data Engineering & Architecture/
├── 01-Data_Engineering_01/
│   ├── 00-Stage-2-Overview/
│   │   ├── Projects/
│   │   │   ├── 01-api-to-warehouse-incremental-ingestion.md
│   │   │   ├── 02-cdc-replication-postgres-to-lakehouse.md
│   │   │   ├── 03-orchestrated-elt-with-airflow-and-dbt.md
│   │   │   ├── 04-lakehouse-medallion-pipeline-with-pyspark-and-delta.md
│   │   │   ├── 05-real-time-kafka-streaming-pipeline.md
│   │   │   ├── 06-data-quality-and-observability-platform.md
│   │   │   ├── 07-capstone-end-to-end-data-platform.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 01-Data-Engineering-Foundations-and-Pipeline-Thinking/
│   │   ├── 01-what-data-engineers-build.md
│   │   ├── 02-data-lifecycle-from-sources-to-consumers.md
│   │   ├── 03-batch-micro-batch-and-streaming.md
│   │   ├── 04-etl-elt-and-reverse-etl.md
│   │   ├── 05-oltp-vs-olap-workloads.md
│   │   ├── 06-warehouse-lake-and-lakehouse-architectures.md
│   │   ├── 07-medallion-bronze-silver-gold-layers.md
│   │   ├── 08-slas-freshness-latency-and-data-consumers.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Engineering-Foundations-and-Pipeline-Thinking.md
│   ├── 02-Numerical-Computing-with-NumPy/
│   │   ├── 01-ndarray-dtypes-and-memory-layout.md
│   │   ├── 02-vectorization-and-broadcasting.md
│   │   ├── 03-indexing-boolean-masks-and-fancy-indexing.md
│   │   ├── 04-aggregations-and-axis-semantics.md
│   │   ├── 05-nan-missing-values-and-sentinels.md
│   │   ├── 06-views-copies-and-memory-efficiency.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Numerical-Computing-with-NumPy.md
│   ├── 03-DataFrames-with-pandas/
│   │   ├── 01-series-dataframe-and-index.md
│   │   ├── 02-reading-and-writing-data-sources.md
│   │   ├── 03-selection-with-loc-iloc-and-query.md
│   │   ├── 04-dtypes-nullable-types-and-categoricals.md
│   │   ├── 05-cleaning-missing-duplicates-and-outliers.md
│   │   ├── 06-groupby-aggregate-transform-and-apply.md
│   │   ├── 07-merge-join-concat-and-join-cardinality.md
│   │   ├── 08-reshaping-pivot-melt-stack-and-unstack.md
│   │   ├── 09-time-series-resampling-and-rolling-windows.md
│   │   ├── 10-string-and-datetime-accessors.md
│   │   ├── 11-method-chaining-and-pipe.md
│   │   ├── 12-copy-on-write-and-chained-assignment-pitfalls.md
│   │   ├── 13-chunked-processing-and-memory-reduction.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-DataFrames-with-pandas.md
│   ├── 04-Columnar-Engines-Arrow-Polars-and-DuckDB/
│   │   ├── 01-apache-arrow-columnar-memory-model.md
│   │   ├── 02-polars-expressions-and-contexts.md
│   │   ├── 03-polars-lazy-api-and-query-optimization.md
│   │   ├── 04-polars-streaming-for-larger-than-memory-data.md
│   │   ├── 05-duckdb-in-process-analytics.md
│   │   ├── 06-querying-files-and-object-storage-with-duckdb.md
│   │   ├── 07-zero-copy-interop-between-pandas-polars-duckdb-and-arrow.md
│   │   ├── 08-choosing-a-dataframe-engine.md
│   │   ├── 09-mini-project.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Columnar-Engines-Arrow-Polars-and-DuckDB.md
│   ├── 05-Data-Formats-Compression-and-File-Layout/
│   │   ├── 01-row-oriented-vs-columnar-storage.md
│   │   ├── 02-parquet-internals-row-groups-pages-and-statistics.md
│   │   ├── 03-reading-and-writing-parquet-with-pyarrow.md
│   │   ├── 04-avro-files-and-row-oriented-formats.md
│   │   ├── 05-orc-and-format-selection-tradeoffs.md
│   │   ├── 06-nested-semi-structured-data-flatten-and-explode.md
│   │   ├── 07-compression-codecs-snappy-gzip-zstd-lz4.md
│   │   ├── 08-partitioning-and-hive-style-directory-layouts.md
│   │   ├── 09-small-files-problem-and-target-file-sizing.md
│   │   ├── 10-excel-xml-and-fixed-width-legacy-formats.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Formats-Compression-and-File-Layout.md
│   ├── 06-SQL-for-Data-Engineers/
│   │   ├── 01-select-filter-sort-and-null-semantics.md
│   │   ├── 02-joins-and-join-explosion.md
│   │   ├── 03-aggregation-group-by-and-having.md
│   │   ├── 04-subqueries-and-ctes.md
│   │   ├── 05-window-functions-ranking-running-totals-and-lag-lead.md
│   │   ├── 06-set-operations-and-deduplication-patterns.md
│   │   ├── 07-ddl-constraints-and-column-data-types.md
│   │   ├── 08-indexes-and-reading-explain-plans.md
│   │   ├── 09-transactions-isolation-levels-and-locking.md
│   │   ├── 10-merge-upsert-and-scd-implementation-in-sql.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-SQL-for-Data-Engineers.md
│   ├── 07-Python-Database-Connectivity/
│   │   ├── 01-db-api-pep-249-connections-and-cursors.md
│   │   ├── 02-postgresql-from-python-with-psycopg.md
│   │   ├── 03-parameterized-queries-and-sql-injection.md
│   │   ├── 04-transaction-control-from-python.md
│   │   ├── 05-connection-pooling.md
│   │   ├── 06-sqlalchemy-core-engine-and-metadata.md
│   │   ├── 07-sqlalchemy-orm-when-to-use-and-avoid.md
│   │   ├── 08-schema-migrations-with-alembic.md
│   │   ├── 09-bulk-loading-with-copy-and-executemany.md
│   │   ├── 10-server-side-cursors-and-streaming-large-results.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Python-Database-Connectivity.md
│   ├── 08-Data-Modelling-for-Analytics/
│   │   ├── 01-normalization-and-denormalization.md
│   │   ├── 02-dimensional-modelling-facts-and-dimensions.md
│   │   ├── 03-star-and-snowflake-schemas.md
│   │   ├── 04-grain-natural-keys-and-surrogate-keys.md
│   │   ├── 05-slowly-changing-dimension-types.md
│   │   ├── 06-data-vault-hubs-links-and-satellites.md
│   │   ├── 07-one-big-table-and-wide-denormalized-models.md
│   │   ├── 08-modelling-event-and-clickstream-data.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Modelling-for-Analytics.md
│   ├── 09-Data-Ingestion-and-Extraction-Patterns/
│   │   ├── 01-http-fundamentals-for-data-extraction.md
│   │   ├── 02-httpx-and-requests-sessions-and-timeouts.md
│   │   ├── 03-api-authentication-keys-oauth2-and-token-refresh.md
│   │   ├── 04-pagination-offset-cursor-and-keyset.md
│   │   ├── 05-rate-limits-http-429-and-retry-after.md
│   │   ├── 06-full-vs-incremental-extraction-and-watermarks.md
│   │   ├── 07-change-data-capture-concepts.md
│   │   ├── 08-webhooks-and-push-based-ingestion.md
│   │   ├── 09-html-parsing-and-responsible-scraping.md
│   │   ├── 10-sftp-and-file-drop-ingestion.md
│   │   ├── 11-ingestion-frameworks-dlt-and-managed-connectors.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Ingestion-and-Extraction-Patterns.md
│   ├── 10-Concurrency-and-Parallelism-in-Practice/
│   │   ├── 01-threading-and-threadpoolexecutor.md
│   │   ├── 02-multiprocessing-and-processpoolexecutor.md
│   │   ├── 03-asyncio-event-loop-coroutines-and-tasks.md
│   │   ├── 04-taskgroups-cancellation-and-timeouts.md
│   │   ├── 05-async-http-extraction-with-httpx.md
│   │   ├── 06-semaphores-and-bounded-concurrency.md
│   │   ├── 07-queues-and-producer-consumer-pipelines.md
│   │   ├── 08-race-conditions-locks-and-thread-safety.md
│   │   ├── 09-gil-free-threaded-python-and-choosing-a-model.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Concurrency-and-Parallelism-in-Practice.md
│   ├── 11-Data-Validation-Contracts-and-Quality/
│   │   ├── 01-data-quality-dimensions.md
│   │   ├── 02-pydantic-models-validators-and-serialization.md
│   │   ├── 03-dataframe-schema-validation-with-pandera.md
│   │   ├── 04-declarative-checks-with-great-expectations-and-soda.md
│   │   ├── 05-data-contracts-and-producer-ownership.md
│   │   ├── 06-schema-evolution-and-compatibility-rules.md
│   │   ├── 07-quarantine-dead-letter-and-bad-record-handling.md
│   │   ├── 08-volume-freshness-and-distribution-anomaly-checks.md
│   │   ├── 09-reconciliation-and-row-count-audits.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Validation-Contracts-and-Quality.md
│   ├── 12-Transformation-Patterns-and-Pipeline-Design/
│   │   ├── 01-structuring-extract-transform-load-code.md
│   │   ├── 02-deduplication-and-merge-based-loads.md
│   │   ├── 03-incremental-processing-and-backfills.md
│   │   ├── 04-late-arriving-data-and-reprocessing-windows.md
│   │   ├── 05-hashing-for-surrogate-keys-and-change-detection.md
│   │   ├── 06-lookups-enrichment-and-reference-data.md
│   │   ├── 07-metadata-and-config-driven-pipelines.md
│   │   ├── 08-checkpoints-pipeline-state-and-resumability.md
│   │   ├── 09-dbt-fundamentals-models-tests-and-python-models.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Transformation-Patterns-and-Pipeline-Design.md
│   ├── 13-Orchestration-and-Workflow-Management/
│   │   ├── 01-dags-dependencies-and-scheduling-concepts.md
│   │   ├── 02-limits-of-cron-and-why-orchestrators-exist.md
│   │   ├── 03-apache-airflow-architecture.md
│   │   ├── 04-airflow-dags-operators-and-taskflow-api.md
│   │   ├── 05-airflow-connections-variables-hooks-and-xcoms.md
│   │   ├── 06-sensors-deferrable-operators-and-data-aware-scheduling.md
│   │   ├── 07-task-retries-slas-and-failure-callbacks.md
│   │   ├── 08-backfills-catchup-and-partitioned-runs.md
│   │   ├── 09-dagster-software-defined-assets.md
│   │   ├── 10-prefect-flows-and-tasks.md
│   │   ├── 11-testing-and-validating-dags.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Orchestration-and-Workflow-Management.md
│   ├── 14-Distributed-Processing-with-PySpark/
│   │   ├── 01-distributed-computing-driver-executors-and-cluster-managers.md
│   │   ├── 02-sparksession-configuration-and-deploy-modes.md
│   │   ├── 03-rdds-vs-dataframes.md
│   │   ├── 04-transformations-actions-and-lazy-evaluation.md
│   │   ├── 05-dataframe-api-select-filter-and-withcolumn.md
│   │   ├── 06-spark-sql-and-temporary-views.md
│   │   ├── 07-joins-shuffle-and-broadcast-joins.md
│   │   ├── 08-partitioning-repartition-and-coalesce.md
│   │   ├── 09-data-skew-and-salting.md
│   │   ├── 10-caching-and-persistence-levels.md
│   │   ├── 11-python-udfs-vs-pandas-udfs-vs-built-ins.md
│   │   ├── 12-catalyst-optimizer-and-explain-plans.md
│   │   ├── 13-adaptive-query-execution.md
│   │   ├── 14-data-sources-save-modes-and-bucketing.md
│   │   ├── 15-spark-ui-and-debugging-slow-jobs.md
│   │   ├── 16-testing-pyspark-code.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Distributed-Processing-with-PySpark.md
│   ├── 15-Lakehouse-Table-Formats/
│   │   ├── 01-why-open-table-formats-exist.md
│   │   ├── 02-delta-lake-transaction-log.md
│   │   ├── 03-apache-iceberg-snapshots-and-manifests.md
│   │   ├── 04-apache-hudi-overview.md
│   │   ├── 05-acid-merge-update-and-delete-on-data-lakes.md
│   │   ├── 06-time-travel-and-table-versioning.md
│   │   ├── 07-compaction-z-ordering-and-liquid-clustering.md
│   │   ├── 08-vacuum-retention-and-table-maintenance.md
│   │   ├── 09-catalogs-hive-metastore-glue-unity-and-polaris.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   └── roadmap-Lakehouse-Table-Formats.md
│   ├── 16-Streaming-and-Event-Driven-Data/
│   │   ├── 01-event-streams-vs-message-queues.md
│   │   ├── 02-kafka-topics-partitions-offsets-and-replication.md
│   │   ├── 03-kafka-producers-in-python.md
│   │   ├── 04-kafka-consumers-and-consumer-groups.md
│   │   ├── 05-delivery-semantics-at-most-at-least-and-exactly-once.md
│   │   ├── 06-protobuf-and-schema-registry.md
│   │   ├── 07-event-time-processing-time-and-watermarks.md
│   │   ├── 08-tumbling-sliding-and-session-windows.md
│   │   ├── 09-stateful-stream-processing.md
│   │   ├── 10-spark-structured-streaming.md
│   │   ├── 11-apache-flink-and-pyflink-overview.md
│   │   ├── 12-debezium-cdc-streams-into-kafka.md
│   │   ├── 13-backpressure-and-consumer-lag.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Streaming-and-Event-Driven-Data.md
│   ├── 17-Cloud-Storage-and-Cloud-Data-Platforms/
│   │   ├── 01-object-storage-s3-gcs-and-adls.md
│   │   ├── 02-boto3-and-s3-operations.md
│   │   ├── 03-fsspec-and-cloud-agnostic-file-access.md
│   │   ├── 04-iam-roles-and-least-privilege-for-pipelines.md
│   │   ├── 05-cloud-warehouses-snowflake-bigquery-and-redshift.md
│   │   ├── 06-python-warehouse-connectors-and-bulk-loads.md
│   │   ├── 07-serverless-data-processing.md
│   │   ├── 08-managed-spark-databricks-emr-and-dataproc.md
│   │   ├── 09-storage-classes-and-lifecycle-policies.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Cloud-Storage-and-Cloud-Data-Platforms.md
│   ├── 18-Containers-Infrastructure-and-CI-CD-for-Data/
│   │   ├── 01-docker-images-for-python-pipelines.md
│   │   ├── 02-docker-compose-for-local-data-stacks.md
│   │   ├── 03-kubernetes-concepts-for-data-workloads.md
│   │   ├── 04-terraform-basics-for-data-infrastructure.md
│   │   ├── 05-ci-pipelines-for-data-projects.md
│   │   ├── 06-environment-promotion-dev-staging-and-prod.md
│   │   ├── 07-cloud-secrets-managers.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Containers-Infrastructure-and-CI-CD-for-Data.md
│   ├── 19-Testing-Data-Pipelines/
│   │   ├── 01-testing-transformations-with-fixture-dataframes.md
│   │   ├── 02-dataframe-equality-and-tolerance-assertions.md
│   │   ├── 03-integration-tests-with-testcontainers.md
│   │   ├── 04-property-based-testing-with-hypothesis.md
│   │   ├── 05-synthetic-and-sampled-test-data.md
│   │   ├── 06-schema-and-contract-regression-tests.md
│   │   ├── 07-end-to-end-pipeline-smoke-tests.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Testing-Data-Pipelines.md
│   ├── 20-Observability-Lineage-Governance-and-Security/
│   │   ├── 01-pipeline-metrics-and-run-metadata.md
│   │   ├── 02-opentelemetry-tracing-for-pipelines.md
│   │   ├── 03-alerting-and-on-call-for-data.md
│   │   ├── 04-data-lineage-with-openlineage.md
│   │   ├── 05-data-catalogs-and-metadata-management.md
│   │   ├── 06-pii-detection-masking-and-tokenization.md
│   │   ├── 07-encryption-at-rest-and-in-transit.md
│   │   ├── 08-row-and-column-level-access-control.md
│   │   ├── 09-retention-deletion-and-gdpr-compliance.md
│   │   ├── 10-data-incident-response-and-postmortems.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Observability-Lineage-Governance-and-Security.md
│   ├── 21-Performance-Scaling-and-Cost-Optimization/
│   │   ├── 01-estimating-data-size-and-memory-footprint.md
│   │   ├── 02-predicate-pushdown-and-projection-pruning.md
│   │   ├── 03-parallel-dataframes-with-dask.md
│   │   ├── 04-ray-data-overview.md
│   │   ├── 05-numba-and-cython-for-hot-loops.md
│   │   ├── 06-benchmarking-pipelines.md
│   │   ├── 07-compute-cost-optimization.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Performance-Scaling-and-Cost-Optimization.md
│   └── 22-Serving-Data-for-Analytics-ML-and-AI/
│       ├── 01-fastapi-data-services.md
│       ├── 02-serving-aggregates-and-caching-layers.md
│       ├── 03-semantic-layers-and-metric-definitions.md
│       ├── 04-feature-stores-and-ml-handoff.md
│       ├── 05-embedding-and-vector-data-pipelines.md
│       ├── README.md
│       ├── practice-questions.md
│       └── roadmap-Serving-Data-for-Analytics-ML-and-AI.md
├── 02-Data_Engineering_02/
│   ├── 00-Gap-Modules-Overview/
│   │   ├── Projects/
│   │   │   ├── 01-dockerized-local-data-lab.md
│   │   │   ├── 02-remote-server-pipeline-operations.md
│   │   │   ├── 03-aws-serverless-lakehouse.md
│   │   │   ├── 04-databricks-lakehouse-platform.md
│   │   │   ├── 05-system-design-interview-portfolio.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 01-Docker-Essentials-for-Data-Labs/
│   │   ├── 01-containers-images-and-registries-for-users.md
│   │   ├── 02-running-databases-and-services-in-containers.md
│   │   ├── 03-ports-networks-and-service-discovery.md
│   │   ├── 04-volumes-bind-mounts-and-data-persistence.md
│   │   ├── 05-environment-variables-and-configuration-for-containers.md
│   │   ├── 06-logs-exec-and-troubleshooting-containers.md
│   │   ├── 07-using-docker-compose-stacks.md
│   │   ├── 08-resource-limits-and-laptop-capacity.md
│   │   ├── 09-cleanup-disk-usage-and-housekeeping.md
│   │   ├── 10-docker-desktop-wsl2-and-platform-differences.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Docker-Essentials-for-Data-Labs.md
│   ├── 02-Linux-and-Shell-for-Data-Servers/
│   │   ├── 01-remote-servers-ssh-config-keys-and-jump-hosts.md
│   │   ├── 02-ssh-tunnels-and-port-forwarding-for-data-tools.md
│   │   ├── 03-tmux-and-long-running-sessions.md
│   │   ├── 04-file-transfer-at-scale-scp-rsync-and-rclone.md
│   │   ├── 05-systemd-services-timers-and-journalctl.md
│   │   ├── 06-server-resource-monitoring-cpu-memory-disk-and-io.md
│   │   ├── 07-disk-space-inodes-and-large-file-management.md
│   │   ├── 08-command-line-data-tools-jq-csvkit-miller-and-duckdb-cli.md
│   │   ├── 09-log-investigation-on-servers.md
│   │   ├── 10-users-sudo-packages-and-server-hygiene.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Linux-and-Shell-for-Data-Servers.md
│   ├── 03-AWS-Data-Engineering-Deep-Dive/
│   │   ├── 01-aws-data-services-landscape-and-reference-architectures.md
│   │   ├── 02-s3-tables-access-points-and-batch-operations.md
│   │   ├── 03-glue-data-catalog-crawlers-and-schema-management.md
│   │   ├── 04-glue-etl-jobs-and-glue-data-quality.md
│   │   ├── 05-athena-advanced-partition-projection-ctas-and-iceberg.md
│   │   ├── 06-lake-formation-permissions-and-governance.md
│   │   ├── 07-redshift-deep-dive-serverless-spectrum-and-data-sharing.md
│   │   ├── 08-kinesis-data-streams-firehose-and-msk.md
│   │   ├── 09-emr-on-ec2-eks-and-serverless.md
│   │   ├── 10-step-functions-eventbridge-and-mwaa-orchestration.md
│   │   ├── 11-dms-and-zero-etl-integrations.md
│   │   ├── 12-cloudwatch-cloudtrail-and-cost-explorer-for-data.md
│   │   ├── 13-kms-vpc-endpoints-and-private-networking-for-data.md
│   │   ├── 14-sagemaker-unified-studio-and-datazone-overview.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-AWS-Data-Engineering-Deep-Dive.md
│   ├── 04-Databricks-Lakehouse-Platform-Deep-Dive/
│   │   ├── 01-databricks-architecture-workspaces-and-planes.md
│   │   ├── 02-compute-clusters-serverless-and-sql-warehouses.md
│   │   ├── 03-notebooks-git-folders-and-project-structure.md
│   │   ├── 04-unity-catalog-deep-dive-volumes-locations-and-permissions.md
│   │   ├── 05-auto-loader-and-incremental-file-ingestion.md
│   │   ├── 06-lakeflow-connect-managed-ingestion.md
│   │   ├── 07-lakeflow-declarative-pipelines-and-expectations.md
│   │   ├── 08-lakeflow-jobs-orchestration.md
│   │   ├── 09-photon-performance-and-predictive-optimization.md
│   │   ├── 10-databricks-sql-ai-bi-dashboards-and-genie.md
│   │   ├── 11-delta-sharing-and-marketplace.md
│   │   ├── 12-databricks-asset-bundles-and-ci-cd.md
│   │   ├── 13-cost-management-and-system-tables.md
│   │   ├── 14-mlflow-and-feature-engineering-handoff.md
│   │   ├── README.md
│   │   ├── interview-practice.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Databricks-Lakehouse-Platform-Deep-Dive.md
│   ├── 05-Data-Engineering-System-Design-Interviews/
│   │   ├── 01-system-design-interview-format-and-evaluation-rubric.md
│   │   ├── 02-requirements-clarification-and-scoping.md
│   │   ├── 03-back-of-the-envelope-estimation-for-data-systems.md
│   │   ├── 04-a-reusable-design-framework-for-data-platforms.md
│   │   ├── 05-trade-off-catalogue-batch-streaming-storage-and-engines.md
│   │   ├── 06-diagramming-and-communicating-designs.md
│   │   ├── 07-design-case-batch-analytics-platform.md
│   │   ├── 08-design-case-real-time-clickstream-analytics.md
│   │   ├── 09-design-case-cdc-replication-to-lakehouse.md
│   │   ├── 10-design-case-ml-feature-platform.md
│   │   ├── 11-design-case-log-and-metrics-analytics-at-scale.md
│   │   ├── 12-design-case-ad-attribution-and-deduplication.md
│   │   ├── 13-design-case-iot-telemetry-ingestion.md
│   │   ├── 14-design-case-gdpr-deletion-across-a-platform.md
│   │   ├── 15-design-case-rag-and-vector-data-platform.md
│   │   ├── 16-failure-scenarios-and-deep-dive-follow-up-questions.md
│   │   ├── 17-behavioural-interviews-for-data-engineers.md
│   │   ├── 18-take-home-assignments-and-live-pipeline-coding.md
│   │   ├── 19-mock-interview-plans-and-self-review.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Engineering-System-Design-Interviews.md
│   └── README.md
├── 03-Data_Engineering_03/
│   ├── 01-NoSQL-and-Distributed-Databases/
│   │   ├── 01-nosql-families-and-when-to-use-them.md
│   │   ├── 02-cap-theorem-and-consistency-models.md
│   │   ├── 03-mongodb-document-modelling-and-aggregation.md
│   │   ├── 04-cassandra-wide-column-partitioning-and-tombstones.md
│   │   ├── 05-dynamodb-single-table-design-and-streams.md
│   │   ├── 06-redis-caching-and-data-structures.md
│   │   ├── 07-elasticsearch-and-opensearch-for-search-and-logs.md
│   │   ├── 08-graph-databases-neo4j-and-cypher.md
│   │   ├── 09-change-streams-and-nosql-to-lakehouse-ingestion.md
│   │   └── roadmap-NoSQL-and-Distributed-Databases.md
│   ├── 02-Hadoop-Ecosystem-and-Legacy-Big-Data/
│   │   ├── 01-hdfs-architecture-namenode-datanodes-and-replication.md
│   │   ├── 02-yarn-resource-management.md
│   │   ├── 03-mapreduce-model-and-why-spark-replaced-it.md
│   │   ├── 04-hive-metastore-and-hiveql.md
│   │   ├── 05-hbase-and-wide-column-on-hdfs.md
│   │   ├── 06-sqoop-flume-and-oozie-legacy-tooling.md
│   │   ├── 07-migrating-hadoop-workloads-to-cloud-lakehouse.md
│   │   └── roadmap-Hadoop-Ecosystem-and-Legacy-Big-Data.md
│   ├── 03-Snowflake-Deep-Dive/
│   │   ├── 01-snowflake-architecture-storage-compute-and-services.md
│   │   ├── 02-virtual-warehouses-sizing-and-scaling.md
│   │   ├── 03-micro-partitions-clustering-and-pruning.md
│   │   ├── 04-stages-copy-into-and-snowpipe.md
│   │   ├── 05-streams-tasks-and-dynamic-tables.md
│   │   ├── 06-snowpark-python-and-udfs.md
│   │   ├── 07-time-travel-cloning-and-zero-copy.md
│   │   ├── 08-rbac-masking-policies-and-row-access.md
│   │   ├── 09-data-sharing-and-marketplace.md
│   │   ├── 10-cost-monitoring-and-resource-monitors.md
│   │   └── roadmap-Snowflake-Deep-Dive.md
│   ├── 04-Google-Cloud-BigQuery-and-GCP-Data-Engineering/
│   │   ├── 01-gcp-data-services-landscape.md
│   │   ├── 02-bigquery-architecture-slots-and-storage.md
│   │   ├── 03-partitioning-clustering-and-query-cost-control.md
│   │   ├── 04-bigquery-loading-streaming-and-external-tables.md
│   │   ├── 05-bigquery-ml-and-scheduled-queries.md
│   │   ├── 06-pubsub-and-dataflow-apache-beam.md
│   │   ├── 07-dataproc-and-dataproc-serverless.md
│   │   ├── 08-cloud-composer-and-workflows.md
│   │   ├── 09-dataplex-iam-and-governance.md
│   │   └── roadmap-Google-Cloud-BigQuery-and-GCP-Data-Engineering.md
│   ├── 05-Azure-Data-Engineering-and-Microsoft-Fabric/
│   │   ├── 01-azure-data-services-landscape.md
│   │   ├── 02-adls-gen2-and-blob-storage.md
│   │   ├── 03-azure-data-factory-pipelines-and-mapping-data-flows.md
│   │   ├── 04-synapse-analytics-dedicated-and-serverless-pools.md
│   │   ├── 05-event-hubs-and-stream-analytics.md
│   │   ├── 06-microsoft-fabric-lakehouse-and-onelake.md
│   │   ├── 07-azure-databricks-integration.md
│   │   ├── 08-entra-id-rbac-and-key-vault.md
│   │   ├── 09-purview-governance-and-lineage.md
│   │   └── roadmap-Azure-Data-Engineering-and-Microsoft-Fabric.md
│   ├── 06-dbt-and-Analytics-Engineering/
│   │   ├── 01-dbt-project-structure-and-materializations.md
│   │   ├── 02-sources-seeds-snapshots-and-incremental-models.md
│   │   ├── 03-jinja-macros-and-packages.md
│   │   ├── 04-tests-contracts-and-model-governance.md
│   │   ├── 05-documentation-lineage-and-exposures.md
│   │   ├── 06-dbt-performance-and-slim-ci.md
│   │   ├── 07-semantic-layer-and-metricflow.md
│   │   ├── 08-deploying-dbt-with-airflow-and-dbt-cloud.md
│   │   └── roadmap-dbt-and-Analytics-Engineering.md
│   ├── 07-Real-Time-OLAP-and-Query-Engines/
│   │   ├── 01-clickhouse-architecture-and-mergetree.md
│   │   ├── 02-apache-druid-and-apache-pinot-overview.md
│   │   ├── 03-trino-and-presto-federated-queries.md
│   │   ├── 04-starrocks-and-doris-overview.md
│   │   ├── 05-materialized-views-and-pre-aggregation.md
│   │   ├── 06-choosing-an-olap-engine-for-low-latency-dashboards.md
│   │   └── roadmap-Real-Time-OLAP-and-Query-Engines.md
│   ├── 08-Data-Platform-Architecture-and-Data-Products/
│   │   ├── 01-lambda-vs-kappa-architecture.md
│   │   ├── 02-data-mesh-principles-and-domain-ownership.md
│   │   ├── 03-data-products-and-slas.md
│   │   ├── 03_data_products_and_slas/
│   │   │   ├── CONSUMER_ONBOARDING.md
│   │   │   ├── README.md
│   │   │   ├── data/
│   │   │   │   ├── consumer_list.json
│   │   │   │   ├── orders_snapshot.json
│   │   │   │   ├── schema_v1.json
│   │   │   │   ├── schema_v2_breaking.json
│   │   │   │   └── slo_history.json
│   │   │   ├── product_lab.py
│   │   │   ├── pyproject.toml
│   │   │   ├── reports/
│   │   │   │   ├── notification_outbox.json
│   │   │   │   └── slo_report.json
│   │   │   ├── specs/
│   │   │   │   ├── customer_360.yaml
│   │   │   │   └── orders.yaml
│   │   │   └── tests/
│   │   │       └── test_product_lab.py
│   │   ├── 04-master-data-management-and-entity-resolution/
│   │   │   ├── README.md
│   │   │   ├── data/
│   │   │   │   ├── incremental_records.json
│   │   │   │   └── source_records.json
│   │   │   ├── pyproject.toml
│   │   │   ├── reports/
│   │   │   │   └── run_report.json
│   │   │   ├── resolver.py
│   │   │   ├── run_lab.py
│   │   │   ├── splink_runner.py
│   │   │   └── tests/
│   │   │       └── test_resolver.py
│   │   ├── 04-master-data-management-and-entity-resolution.md
│   │   ├── 05-metadata-driven-platform-design/
│   │   │   ├── 05_metadata_platform/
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
│   │   │   │   │   ├── governance_policies.json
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
│   │   │   │   │   └── metadata-v2.schema.json
│   │   │   │   ├── templates/
│   │   │   │   │   └── staging_model.sql.j2
│   │   │   │   └── tests/
│   │   │   │       └── test_platform.py
│   │   │   ├── README.md
│   │   │   ├── configs/
│   │   │   │   ├── customers.yaml
│   │   │   │   ├── orders.yaml
│   │   │   │   └── product_catalog.yaml
│   │   │   ├── data/
│   │   │   │   ├── data_customers.csv
│   │   │   │   ├── data_orders.csv
│   │   │   │   └── data_products.csv
│   │   │   ├── fixtures/
│   │   │   │   ├── expected_crm_plan_contract.json
│   │   │   │   └── legacy_customers_v1.yaml
│   │   │   ├── generated/
│   │   │   │   ├── commerce_orders.plan.json
│   │   │   │   ├── crm_customers.plan.json
│   │   │   │   ├── erp_product_catalog.plan.json
│   │   │   │   ├── generated_manifest.json
│   │   │   │   ├── governance_policies.json
│   │   │   │   ├── sources.yml
│   │   │   │   ├── stg_commerce_orders.sql
│   │   │   │   ├── stg_crm_customers.sql
│   │   │   │   └── stg_erp_product_catalog.sql
│   │   │   ├── metadata_platform.py
│   │   │   ├── pyproject.toml
│   │   │   ├── reports/
│   │   │   │   ├── commerce_orders.openlineage.json
│   │   │   │   ├── crm_customers.openlineage.json
│   │   │   │   ├── erp_product_catalog.openlineage.json
│   │   │   │   └── run_history.jsonl
│   │   │   ├── run_lab.py
│   │   │   ├── schema/
│   │   │   │   ├── generate_json_schema.py
│   │   │   │   └── metadata-v3.schema.json
│   │   │   ├── templates/
│   │   │   │   └── staging_model.sql.j2
│   │   │   └── tests/
│   │   │       └── test_platform.py
│   │   ├── 05-metadata-driven-platform-design.md
│   │   ├── 06-multi-tenant-and-multi-region-data-platforms/
│   │   │   └── experiments/
│   │   │       └── 06_multi_tenant/
│   │   │           ├── README.md
│   │   │           ├── docker-compose.yml
│   │   │           ├── docs/
│   │   │           │   ├── architecture.md
│   │   │           │   └── offboarding.md
│   │   │           ├── outputs/
│   │   │           │   ├── 11111111-1111-1111-1111-111111111111-export-manifest.json
│   │   │           │   └── audit.jsonl
│   │   │           ├── postgres/
│   │   │           │   ├── bootstrap.sql
│   │   │           │   └── silo_variant.sql
│   │   │           ├── pyproject.toml
│   │   │           ├── run_lab.py
│   │   │           ├── tenancy_lab.py
│   │   │           └── tests/
│   │   │               ├── test_postgres_rls.py
│   │   │               └── test_simulation.py
│   │   ├── 06-multi-tenant-and-multi-region-data-platforms.md
│   │   ├── 07-build-vs-buy-and-vendor-selection/
│   │   │   └── experiments/
│   │   │       └── 07_build_vs_buy/
│   │   │           ├── README.md
│   │   │           ├── assumptions.json
│   │   │           ├── docs/
│   │   │           │   └── adr/
│   │   │           │       └── ADR-007.md
│   │   │           ├── model.py
│   │   │           ├── outputs/
│   │   │           │   ├── scorecard_results.csv
│   │   │           │   └── tco_results.csv
│   │   │           ├── poc_plan.md
│   │   │           ├── scorecard.json
│   │   │           └── tests/
│   │   │               └── test_model.py
│   │   ├── 07-build-vs-buy-and-vendor-selection.md
│   │   └── roadmap-Data-Platform-Architecture-and-Data-Products.md
│   ├── 09-Analytics-Foundations-for-Data-Engineers/
│   │   ├── 01-descriptive-statistics-and-distributions-at-scale.md
│   │   ├── 02-sampling-and-approximate-algorithms-hyperloglog-and-sketches.md
│   │   ├── 03-hypothesis-testing-and-confidence-intervals.md
│   │   ├── 04-ab-testing-and-experiment-data-pipelines.md
│   │   ├── 05-cohort-funnel-and-retention-analysis.md
│   │   ├── 06-time-series-analysis-and-forecasting-basics.md
│   │   ├── 07-bi-tools-and-dashboard-design-metabase-superset-tableau.md
│   │   ├── 08-data-visualization-with-matplotlib-plotly-and-altair.md
│   │   ├── 09-data-storytelling-and-stakeholder-communication.md
│   │   └── roadmap-Analytics-Foundations-for-Data-Engineers.md
│   ├── 10-Big-Data-ML-and-MLOps-Handoff/
│   │   ├── 01-distributed-ml-with-spark-mllib.md
│   │   ├── 02-feature-engineering-at-scale.md
│   │   ├── 03-training-data-pipelines-and-dataset-versioning.md
│   │   ├── 04-model-registry-and-batch-vs-online-inference.md
│   │   ├── 05-data-drift-monitoring-for-ml-pipelines.md
│   │   └── roadmap-Big-Data-ML-and-MLOps-Handoff.md
│   └── README.md
├── 04-Data_Architecture/
│   ├── 00-Stage-2D-Overview/
│   │   ├── Projects/
│   │   │   ├── 01-enterprise-data-architecture-capstone.md
│   │   │   └── README.md
│   │   └── README.md
│   ├── 01-Data-Architecture-Foundations-and-Principles/
│   │   ├── 01-what-data-architecture-is-and-what-data-architects-do.md
│   │   ├── 02-data-architecture-vs-data-engineering-and-solution-architecture.md
│   │   ├── 03-business-capabilities-domains-and-data-ownership.md
│   │   ├── 04-architecture-principles-and-quality-attributes.md
│   │   ├── 05-data-architecture-lifecycle-and-governance.md
│   │   ├── 06-enterprise-data-architecture-frameworks-and-reference-models.md
│   │   ├── Projects/
│   │   │   ├── 01-current-state-data-architecture-inventory.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Architecture-Foundations-and-Principles.md
│   ├── 02-Requirements-Constraints-and-Architecture-Decisions/
│   │   ├── 01-stakeholder-discovery-and-business-requirements.md
│   │   ├── 02-functional-and-non-functional-requirements.md
│   │   ├── 03-data-volume-velocity-variety-and-growth-estimation.md
│   │   ├── 04-latency-throughput-freshness-and-availability-targets.md
│   │   ├── 05-constraints-assumptions-dependencies-and-risks.md
│   │   ├── 06-architecture-trade-offs-and-decision-criteria.md
│   │   ├── 07-architecture-decision-records-adrs.md
│   │   ├── Projects/
│   │   │   ├── 02-requirements-and-architecture-decision-pack.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Requirements-Constraints-and-Architecture-Decisions.md
│   ├── 03-Data-Architecture-Patterns-and-Reference-Architectures/
│   │   ├── 01-centralized-federated-and-domain-oriented-architectures.md
│   │   ├── 02-data-warehouse-data-lake-and-lakehouse-patterns.md
│   │   ├── 03-lambda-and-kappa-architectures.md
│   │   ├── 04-data-mesh-principles-and-domain-data-products.md
│   │   ├── 05-data-fabric-and-metadata-driven-architecture.md
│   │   ├── 06-event-driven-and-data-sharing-patterns.md
│   │   ├── 07-selecting-and-combining-architecture-patterns.md
│   │   ├── Projects/
│   │   │   ├── 03-reference-architecture-pattern-comparison.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   └── roadmap-Data-Architecture-Patterns-and-Reference-Architectures.md
│   ├── 04-Conceptual-Logical-and-Physical-Data-Modeling/
│   │   ├── 01-conceptual-logical-and-physical-models.md
│   │   ├── 02-entities-relationships-cardinality-and-constraints.md
│   │   ├── 03-normalization-and-relational-modeling.md
│   │   ├── 04-dimensional-modeling-facts-dimensions-and-grain.md
│   │   ├── 05-data-vault-and-historical-modeling.md
│   │   ├── 06-event-modeling-and-domain-driven-design.md
│   │   ├── 07-schema-evolution-and-backward-compatibility.md
│   │   ├── 08-model-review-naming-standards-and-data-dictionaries.md
│   │   ├── Projects/
│   │   │   ├── 04-enterprise-conceptual-and-logical-data-model.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Conceptual-Logical-and-Physical-Data-Modeling.md
│   ├── 05-Database-and-Storage-Architecture/
│   │   ├── 01-oltp-olap-and-operational-analytical-separation.md
│   │   ├── 02-relational-nosql-and-specialized-database-selection.md
│   │   ├── 03-object-storage-and-file-format-selection.md
│   │   ├── 04-warehouse-lakehouse-and-table-format-design.md
│   │   ├── 05-partitioning-indexing-clustering-and-data-layout.md
│   │   ├── 06-replication-consistency-and-transaction-boundaries.md
│   │   ├── 07-retention-archival-and-data-lifecycle-storage-tiers.md
│   │   ├── Projects/
│   │   │   ├── 05-storage-technology-selection-and-logical-layout.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Database-and-Storage-Architecture.md
│   ├── 06-Data-Integration-and-Interoperability/
│   │   ├── 01-batch-etl-elt-and-incremental-ingestion.md
│   │   ├── 02-change-data-capture-and-database-replication.md
│   │   ├── 03-apis-files-and-managed-connectors.md
│   │   ├── 04-streaming-events-and-message-contracts.md
│   │   ├── 05-data-contracts-schema-registry-and-compatibility.md
│   │   ├── 06-data-virtualization-federation-and-data-sharing.md
│   │   ├── 07-idempotency-deduplication-and-reconciliation.md
│   │   ├── 08-integration-pattern-selection-and-failure-handling.md
│   │   ├── Projects/
│   │   │   ├── 06-cross-system-data-integration-design.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Integration-and-Interoperability.md
│   ├── 07-Enterprise-Data-Platform-and-Lakehouse-Architecture/
│   │   ├── 01-platform-capabilities-and-logical-reference-architecture.md
│   │   ├── 02-ingestion-storage-processing-and-consumption-zones.md
│   │   ├── 03-bronze-silver-gold-and-data-product-boundaries.md
│   │   ├── 04-compute-storage-and-control-plane-separation.md
│   │   ├── 05-catalogs-metastores-and-platform-metadata.md
│   │   ├── 06-self-service-platforms-and-developer-experience.md
│   │   ├── 07-multi-team-isolation-and-tenant-boundaries.md
│   │   ├── 08-platform-service-levels-and-product-thinking.md
│   │   ├── Projects/
│   │   │   ├── 07-enterprise-lakehouse-reference-architecture.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Enterprise-Data-Platform-and-Lakehouse-Architecture.md
│   ├── 08-Cloud-Hybrid-and-Multi-Cloud-Data-Architecture/
│   │   ├── 01-cloud-data-architecture-principles.md
│   │   ├── 02-aws-data-architecture-reference-patterns.md
│   │   ├── 03-azure-data-architecture-reference-patterns.md
│   │   ├── 04-gcp-data-architecture-reference-patterns.md
│   │   ├── 05-networking-identity-and-private-connectivity.md
│   │   ├── 06-hybrid-connectivity-and-on-premises-integration.md
│   │   ├── 07-portability-lock-in-and-multi-cloud-trade-offs.md
│   │   ├── 08-infrastructure-as-code-and-environment-strategy.md
│   │   ├── Projects/
│   │   │   ├── 08-cloud-platform-architecture-comparison.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Cloud-Hybrid-and-Multi-Cloud-Data-Architecture.md
│   ├── 09-Streaming-and-Real-Time-Data-Architecture/
│   │   ├── 01-real-time-use-cases-and-latency-budgets.md
│   │   ├── 02-event-brokers-topics-partitions-and-retention.md
│   │   ├── 03-event-time-processing-ordering-and-watermarks.md
│   │   ├── 04-stream-processing-state-and-delivery-semantics.md
│   │   ├── 05-cdc-event-backbones-and-replay.md
│   │   ├── 06-real-time-serving-stores-and-materialized-views.md
│   │   ├── 07-late-events-backpressure-and-stream-failure-modes.md
│   │   ├── Projects/
│   │   │   ├── 09-real-time-risk-monitoring-architecture.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Streaming-and-Real-Time-Data-Architecture.md
│   ├── 10-Data-Governance-Security-Privacy-and-Compliance/
│   │   ├── 01-governance-operating-model-and-accountability.md
│   │   ├── 02-data-classification-sensitivity-and-criticality.md
│   │   ├── 03-identity-access-control-and-least-privilege.md
│   │   ├── 04-encryption-key-management-and-secrets.md
│   │   ├── 05-pii-masking-tokenization-and-de-identification.md
│   │   ├── 06-consent-purpose-limitation-and-data-residency.md
│   │   ├── 07-retention-deletion-legal-holds-and-auditability.md
│   │   ├── 08-regulatory-controls-and-evidence-design.md
│   │   ├── 09-governance-by-design-and-policy-enforcement.md
│   │   ├── Projects/
│   │   │   ├── 10-sensitive-data-governance-and-access-design.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Governance-Security-Privacy-and-Compliance.md
│   ├── 11-Metadata-Lineage-Quality-and-Master-Data/
│   │   ├── 01-business-technical-and-operational-metadata.md
│   │   ├── 02-data-catalogs-discovery-and-classification.md
│   │   ├── 03-end-to-end-lineage-and-impact-analysis.md
│   │   ├── 04-data-quality-dimensions-and-critical-data-elements.md
│   │   ├── 05-data-observability-and-quality-service-levels.md
│   │   ├── 06-master-data-management-and-golden-records.md
│   │   ├── 07-reference-data-entity-resolution-and-identifiers.md
│   │   ├── 08-metadata-standards-and-interoperability.md
│   │   ├── Projects/
│   │   │   ├── 11-enterprise-metadata-and-lineage-design.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Metadata-Lineage-Quality-and-Master-Data.md
│   ├── 12-Reliability-Resilience-and-Disaster-Recovery/
│   │   ├── 01-reliability-objectives-sli-slo-and-sla.md
│   │   ├── 02-failure-domains-and-blast-radius.md
│   │   ├── 03-high-availability-and-redundancy-patterns.md
│   │   ├── 04-backup-restore-and-recovery-validation.md
│   │   ├── 05-rpo-rto-and-disaster-recovery-strategies.md
│   │   ├── 06-replay-reprocessing-and-backfill-architecture.md
│   │   ├── 07-incident-response-runbooks-and-postmortems.md
│   │   ├── 08-business-continuity-and-resilience-testing.md
│   │   ├── Projects/
│   │   │   ├── 12-disaster-recovery-and-resilience-plan.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Reliability-Resilience-and-Disaster-Recovery.md
│   ├── 13-Performance-Scalability-and-Cost-Architecture/
│   │   ├── 01-capacity-planning-and-growth-forecasting.md
│   │   ├── 02-throughput-latency-concurrency-and-queueing.md
│   │   ├── 03-query-performance-and-data-locality.md
│   │   ├── 04-scaling-partitioning-sharding-and-hotspots.md
│   │   ├── 05-caching-materialization-and-serving-trade-offs.md
│   │   ├── 06-cost-modeling-unit-economics-and-finops.md
│   │   ├── 07-performance-testing-and-capacity-validation.md
│   │   ├── 08-architecture-optimization-with-measured-evidence.md
│   │   ├── Projects/
│   │   │   ├── 13-capacity-cost-and-performance-review.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Performance-Scalability-and-Cost-Architecture.md
│   ├── 14-Data-Access-Serving-Semantic-and-AI-Data-Architecture/
│   │   ├── 01-analytical-serving-patterns-and-consumer-needs.md
│   │   ├── 02-warehouse-marts-and-semantic-layers.md
│   │   ├── 03-operational-data-serving-and-low-latency-access.md
│   │   ├── 04-feature-platforms-and-training-serving-consistency.md
│   │   ├── 05-document-data-embedding-and-vector-pipelines.md
│   │   ├── 06-rag-knowledge-data-and-permission-aware-retrieval.md
│   │   ├── 07-data-products-apis-and-consumer-contracts.md
│   │   ├── 08-access-patterns-cache-strategy-and-freshness.md
│   │   ├── Projects/
│   │   │   ├── 14-analytics-and-ai-data-serving-architecture.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Data-Access-Serving-Semantic-and-AI-Data-Architecture.md
│   ├── 15-Architecture-Documentation-Reviews-and-Operating-Model/
│   │   ├── 01-context-container-component-and-deployment-diagrams.md
│   │   ├── 02-data-flow-and-trust-boundary-diagrams.md
│   │   ├── 03-architecture-description-and-viewpoints.md
│   │   ├── 04-architecture-decision-records-and-decision-log.md
│   │   ├── 05-design-reviews-threat-models-and-risk-registers.md
│   │   ├── 06-reference-architectures-standards-and-reusable-patterns.md
│   │   ├── 07-team-boundaries-ownership-and-platform-operating-model.md
│   │   ├── 08-migration-roadmaps-and-architecture-modernization.md
│   │   ├── 09-communicating-trade-offs-to-technical-and-business-stakeholders.md
│   │   ├── Projects/
│   │   │   ├── 15-current-state-to-target-state-architecture-review.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Architecture-Documentation-Reviews-and-Operating-Model.md
│   ├── 16-Enterprise-Data-Architecture-Case-Studies-and-Capstone/
│   │   ├── 01-case-study-banking-data-platform.md
│   │   ├── 02-case-study-customer-360-and-master-data.md
│   │   ├── 03-case-study-real-time-fraud-and-risk-platform.md
│   │   ├── 04-case-study-enterprise-lakehouse-modernization.md
│   │   ├── 05-case-study-multi-cloud-data-platform.md
│   │   ├── 06-case-study-governed-rag-and-enterprise-knowledge.md
│   │   ├── 07-capstone-requirements-and-architecture-deliverables.md
│   │   ├── 08-capstone-validation-defense-and-review-rubric.md
│   │   ├── Projects/
│   │   │   ├── 16-enterprise-data-architecture-capstone.md
│   │   │   └── README.md
│   │   ├── README.md
│   │   ├── practice-questions.md
│   │   └── roadmap-Enterprise-Data-Architecture-Case-Studies-and-Capstone.md
│   └── README.md
└── Data_Engineering_&_Architecture.md
```
