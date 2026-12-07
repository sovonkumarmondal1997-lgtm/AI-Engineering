# 03 — Linux Text and Data Processing

| Curriculum field | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `02-Linux_Fundamentals/` (Stage 1) |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Document | Module root `README.md` |
| Scheduled position | 54/59; supporting document 4/9 |
| Version | 1.0 — reviewed navigation candidate; unconditional freeze withheld |
| Review date | 2026-12-06 |
| Audience | Beginner Linux learner progressing toward independent engineering practice |

> **Engineering rule:** A successful command is not enough. Establish the input contract, independently predict and verify the result, check execution status and preserve the original data before publishing anything.

## 1. Purpose, learning outcomes and boundaries

This module teaches how to transform raw local files into correct, inspectable, reproducible outputs using Linux text utilities and Bash composition. It builds on terminal and filesystem fundamentals; it is not a first shell course. The learner starts with bytes, records, encodings and fields, then advances through searches, transformations, aggregation, structured-data parsers, logs and reliable publication. Advanced depth means independent correctness and resource-aware engineering within local Linux, not a distributed production system.

On completion, independently demonstrate that you can:

1. Distinguish bytes, code points, characters, logical records, fields and newline counts; select encoding and locale deliberately.
2. Search and filter authorized files using literal patterns or appropriate regular expressions; reconcile search scope and command statuses.
3. Extract, combine, sort and deduplicate simple text records; explain ordering, key equality and join cardinality.
4. Transform data using `tr`, `sed` and AWK; compute correct counts, sums and means from validated numeric inputs.
5. Batch process filenames without losing argument boundaries; handle text streams, chunks, formatting and binary inspection safely.
6. Choose a format-aware CSV/TSV/JSON/JSONL/YAML parser; preserve identifier types, reject malformed records and explain implementation differences.
7. Inspect and process compressed logs; reconcile physical bytes, logical events, severity and request identity.
8. Validate schema and semantic data, choose incremental or materialized processing and estimate memory, disk and temporary-space demand.
9. Detect stage failures and partial output; stage, verify and publish results safely; explain atomic visibility versus crash durability.
10. Reproduce manifests, counts and checksums; independently implement and defend all three core projects.

**Not in scope:** advanced NLP, Python programming curriculum, SQL/database design, distributed ETL, cloud provisioning, model training, production observability, advanced performance diagnosis or cryptographic signing infrastructure. Supplied Python standard-library helpers are reference checkers, not a new programming prerequisite. No GPU or paid service is needed.

### 1.1 Source authority and status vocabulary

The attached `03-Linux-Text-and-Data-Processing(2).md` (roadmap), `Pasted text(20261204-222516).txt` (original design requirements), and `Computer_Fundamentals(20261204-222049).md` (available curriculum tree) are the structural sources. The specifically requested older `Computer_Fundamentals(2).md` is unavailable under that name; exact revision equivalence is not established. The roadmap contains its own historical reference names; do not infer they identify the same bytes as the current attachment. Existing Labs/Projects guides and numbered files own the detailed contracts, commands, limits and rubrics. The module-level README is a navigation/coordination guide, not a replacement or modification of those documents.

Distinguish **reported generation** (schedule), **local presence** (file accessible), **documented/inherited evidence** (tests recorded in owners, not rerun here), **new bounded observation** (actually executed here), **learner evidence** (your own work), and **freeze approval** (separate review). An absent file is not proof that it was never created; an available file is not proof of correctness. Pending is not pass. A prior author test is not learner mastery.

## 2. Curriculum alignment and entry requirements

Use the original roadmap's dependency map below. Remediate gaps in the owning upstream curriculum rather than repeating entire subjects. The available tree establishes topic placement, not the content or completion of unavailable upstream lessons.

| Reference | Reuse in this module | Entry diagnostic |
|---|---|---|
| Stage 0 `02-Number-Systems-and-Digital-Data-Representation/` | byte/hex, UTF-8, decimal and binary units | decode 41 0a; distinguish MB/MiB |
| Stage 0 `05-Memory-Architecture-and-Hierarchy/`, `09-Operating-System-Memory-Management/` | memory capacity, buffering, virtual memory | explain why disk size does not equal memory usage |
| Stage 0 `06-Storage-Devices-and-Data-Persistence/`, `10-Filesystems-Files-and-Data-Formats/` | storage, records, persistence, metadata | distinguish file bytes and logical records |
| Stage 0 `08-Operating-Systems-and-Process-Management/`, `11-Terminal-Shell-and-Linux-Fundamentals/` | processes, streams, safe local commands | explain stdin/stdout/stderr and a process exit status |
| Stage 0 `14-Computer-Security-Privacy-and-Reliability/`, `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`, `17-System-Performance-Measurement-and-Troubleshooting/` | isolation, consent, measurement, resource limits | identify sandbox boundary, synthetic data and resource budget |
| Stage 1 `00-Stage-1-Overview/` | admission, evidence, source/version register, safe execution, mastery tracker | prove non-root workspace and tools, classify live vs simulated evidence |
| Stage 1 `01-Linux-Fundamentals-and-Command-Line/` | navigation, quoting, globbing, PATH, Bash, pipes, redirection, statuses, traps, `mktemp` | safely pass a space-containing argument; distinguish failure from empty output; capture pipeline statuses |
| Stage 1 `02-Linux-Filesystem-and-System-Administration/` | file search, permissions, capacity, compression, checksums, backup, durability | read only an approved subtree, verify input hash, explain rename versus durable storage |

If a diagnostic fails, revisit the corresponding upstream lesson and retest independently. No Python, SQL, statistics or ML expertise is assumed. The other Stage 0 modules provide general computational context; avoid reteaching processor architecture, boot and networking beyond applicable prerequisites.

### 2.1 Entry diagnostic (answer before starting)

| ID | Task without copying | Expected reasoning / acceptance evidence |
|---|---|---|
| D01 | Decode hex `41 0a`; calculate 1 MiB | A then LF; 1,048,576 bytes; not 1,000,000 |
| D02 | Explain stdin/stdout/stderr, pipe and redirection | Trace producer and consumer; identify output truncation risk |
| D03 | Pass `a space.txt` as one argument | Quoted expansion, authorized path, no shell interpolation |
| D04 | Explain empty output versus failure | Capture command status; use command-specific policy |
| D05 | Describe input hash, permissions, free space | Read-only inputs, trusted digest, local scratch admission |
| D06 | Describe safe replacement and memory limits | Stage separately; rename is not durability; file size is not RSS |
| D07 | Identify lab isolation and synthetic data requirements | Ordinary user, private scope, no secrets, bounded workload |

Retest failed diagnostics using the prior modules. Do not claim readiness merely because a command is installed. Work through the small R01/R02 examples below, then use the owning lesson's complete setup. Consult upstream roadmap/approval records when available; none is silently certified by this guide.

### 2.2 Downstream reuse (roadmap-level, not new file mandates)

- `04-Linux-Networking-and-Remote-Server-Management/`: reuse exact search scopes, log filtering, quoted arguments, statuses and integrity checks for authorized remote diagnostics; remote transfer and SSH security belong there.
- `05-Linux-Performance-Monitoring-and-Troubleshooting/`: reuse volume/count manifests, streaming vs buffering, resource budgets and failure evidence; defer detailed profiling, kernel metrics and performance diagnosis.
- `06-Integrated-Capstone-and-Linux-Readiness/`: reuse validated pipelines and failure tests in an integrated local engineering workspace; verify evidence rather than rebuild unrelated tools.
- `02-Python Programming & DSA/`: use shell only where suitable; later Python parsers and testing support complex data contracts. `03-Data Engineering & Architecture/` deepens CSV/JSON ingestion, schema, SQL, distributed processing and orchestration. `04-DevOps/`, `07-Backend & Distributed Systems/`, and subsequent ML/AI roadmaps reuse log summaries, manifests, reproducibility and bounded operational pipelines. These are conceptual handoffs, not verified file-level mandates.

## 3. Original project tree and navigation

The complete original tree is retained exactly; no curriculum directory or filename has been renamed. The intended tree is not a claim that all paths exist in this session.

```text
03-Linux-Text-and-Data-Processing/
├── SC01-Text-Data-Fundamentals-and-File-Inspection/
│   ├── 01-text-binary-files-newlines-encodings-and-locale.md
│   ├── 02-wc-line-word-byte-counts-and-data-volume.md
│   └── 03-head-tail-and-streaming-large-file-previews.md
├── SC02-Search-Pattern-Matching-and-Regular-Expressions/
│   ├── 04-grep-pattern-search-case-inversion-and-line-numbers.md
│   ├── 05-grep-extended-regex-fixed-strings-and-recursive-search.md
│   ├── 06-regular-expressions-anchors-classes-groups-and-quantifiers.md
│   └── 07-ripgrep-rg-and-fast-source-code-search.md
├── SC03-Field-Extraction-Joins-Sorting-and-Deduplication/
│   ├── 08-cut-delimiters-fields-and-character-ranges.md
│   ├── 09-paste-join-and-comm-with-sorted-inputs.md
│   ├── 10-sort-numeric-human-version-key-and-stable-sorting.md
│   └── 11-uniq-counts-and-deduplication-after-sorting.md
├── SC04-Text-Transformation-and-Stream-Editing/
│   ├── 12-tr-translation-deletion-and-squeezing.md
│   ├── 13-sed-addresses-substitution-and-stream-editing.md
│   └── 14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md
├── SC05-AWK-Data-Processing-and-Aggregation/
│   ├── 15-awk-records-fields-and-pattern-action-model.md
│   ├── 16-awk-filtering-computed-columns-and-formatting.md
│   └── 17-awk-grouping-counts-sums-and-aggregations.md
├── SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/
│   ├── 18-xargs-batching-null-delimiters-and-safe-filename-handling.md
│   ├── 19-find-print0-exec-and-safe-bulk-processing.md
│   ├── 20-tee-split-and-csplit-for-streams-and-file-chunks.md
│   └── 21-fold-column-nl-and-readable-output.md
├── SC07-Binary-Inspection-Encoding-and-Normalization/
│   ├── 22-strings-od-xxd-and-hexdump-binary-inspection.md
│   ├── 23-iconv-encoding-conversion-and-invalid-input.md
│   ├── 24-base64-encoding-decoding-and-why-it-is-not-encryption.md
│   └── 25-dos2unix-unix2dos-and-line-ending-normalization.md
├── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
│   ├── 26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md
│   ├── 27-csvkit-or-miller-for-structured-csv-processing.md
│   ├── 28-jq-json-types-selectors-and-pretty-printing.md
│   ├── 29-jq-filter-map-select-and-object-construction.md
│   ├── 30-jq-grouping-aggregation-and-jsonl-processing.md
│   └── 31-yq-yaml-processing-and-implementation-differences.md
├── SC09-Compressed-Streams-and-Log-Processing/
│   ├── 32-compressed-streams-zcat-zgrep-and-zstdcat.md
│   └── 33-log-parsing-timestamps-levels-and-request-identifiers.md
├── SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/
│   ├── 34-data-validation-empty-files-missing-values-and-schema-awareness.md
│   ├── 35-stream-processing-vs-loading-entire-files-into-memory.md
│   ├── 36-pipeline-failures-sigpipe-pipefail-and-partial-output.md
│   ├── 37-safe-output-staging-atomic-rename-and-idempotency.md
│   ├── 38-large-data-sorting-temporary-space-and-parallelism.md
│   └── 39-reproducible-data-manifests-counts-checksums-and-provenance.md
├── Labs/
│   ├── 01-search-and-filter-source-and-log-files.md
│   ├── 02-regex-and-sed-redaction-on-synthetic-data.md
│   ├── 03-awk-aggregation-and-sort-deduplication.md
│   ├── 04-safe-batch-processing-with-spaces-in-filenames.md
│   ├── 05-csv-validation-and-quoted-field-correctness.md
│   ├── 06-json-and-jsonl-transformation-with-jq.md
│   ├── 07-compressed-log-streaming-and-volume-analysis.md
│   ├── 08-failed-pipeline-detection-and-safe-output-publication.md
│   └── README.md
├── Projects/
│   ├── 01-linux-etl-pipeline-for-synthetic-transaction-data.md
│   ├── 02-ml-dataset-profiling-and-integrity-manifest.md
│   ├── 03-ai-inference-jsonl-log-analysis-and-error-summary.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── command-cheat-sheet.md
├── command-recall-and-troubleshooting-drills.md
├── learning-notes.md
├── mastery-assessment.md
└── practice-questions.md
```

Inventory: 10 SCs, 12 child directories including Labs and Projects, 39 numbered lessons, 8 numbered labs, 3 numbered projects, 9 supporting documents = 59 Markdown files. Generation order differs from study order: start reading this README before Lesson 01 even though it is generated as File 54.

### 3.1 Topic-by-topic navigation and independent outcomes

The prerequisite and outcome columns below are taken from the attached roadmap §5, not inferred from absent lesson bodies. Links to absent earlier files are intentional curriculum destinations and will resolve after the learner restores those files in their local tree. For an existing file, use its actual expanded instructions and acceptance conditions. Do not treat the short roadmap outcome as a substitute for that lesson's full mastery rubric.

Status: **available** = present at this review; **restore** = reported generated earlier but not present here; **scheduled** = not generated in this review.

#### SC01-Text-Data-Fundamentals-and-File-Inspection

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [01-text-binary-files-newlines-encodings-and-locale.md](SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Stage 0 number systems, file formats; module 01 streams. | Explain the byte sequence and distinguish encoding error from a locale-dependent display issue; use this diagnosis before importing ML training text. | Restore |
| [02-wc-line-word-byte-counts-and-data-volume.md](SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | 01. | Predict counts for empty, final-LF and no-final-LF files and reconcile a dataset intake report with its declared format. | Restore |
| [03-head-tail-and-streaming-large-file-previews.md](SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | 01–02. | Compare first/last lines with an independently counted file and explain how sampling can mislead an incident investigation. | Restore |

#### SC02-Search-Pattern-Matching-and-Regular-Expressions

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [04-grep-pattern-search-case-inversion-and-line-numbers.md](SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md) | 03, module 01 quoting. | Predict matches and statuses for no match and missing file, then justify a log filter that distinguishes zero incidents from failed input access. | Restore |
| [05-grep-extended-regex-fixed-strings-and-recursive-search.md](SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md) | 04. | Explain why regex filtering and exact search produce different results; list searched files and detect missing input separately. | Restore |
| [06-regular-expressions-anchors-classes-groups-and-quantifiers.md](SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | 04–05. | Write a pattern with a three-case positive/negative corpus; explain why shell globs such as `*.txt` are not regex. | Restore |
| [07-ripgrep-rg-and-fast-source-code-search.md](SC02-Search-Pattern-Matching-and-Regular-Expressions/07-ripgrep-rg-and-fast-source-code-search.md) | 05–06. | Create a hidden and ignored fixture and predict which files each search includes; independently list the search scope for source-code diagnostics. | Restore |

#### SC03-Field-Extraction-Joins-Sorting-and-Deduplication

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [08-cut-delimiters-fields-and-character-ranges.md](SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md) | 01, module 01 quoting. | Design a simple colon-delimited extraction contract and show a counterexample involving a quoted comma. | Restore |
| [09-paste-join-and-comm-with-sorted-inputs.md](SC03-Field-Extraction-Joins-Sorting-and-Deduplication/09-paste-join-and-comm-with-sorted-inputs.md) | 08, 10 preview. | Predict the row counts of matched, unmatched and duplicate keys before building a join and reconcile them after execution. | Restore |
| [10-sort-numeric-human-version-key-and-stable-sorting.md](SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md) | 08. | Make independent examples for numeric, human and version order and equal-key stability; validate key order with `sort -c` under identical options. | Restore |
| [11-uniq-counts-and-deduplication-after-sorting.md](SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md) | 10. | Explain why raw uniq on a,b,a retains all three; design an ML dedup audit without dropping differing labels for the same ID silently. | Restore |

#### SC04-Text-Transformation-and-Stream-Editing

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [12-tr-translation-deletion-and-squeezing.md](SC04-Text-Transformation-and-Stream-Editing/12-tr-translation-deletion-and-squeezing.md) | 01,06. | Show exact before/after bytes for a known ASCII normalization and explain why this is unsuitable for arbitrary multilingual datasets. | Restore |
| [13-sed-addresses-substitution-and-stream-editing.md](SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md) | 06,12. | Redesign a simple log normalization with explicit expected output and no change to INFO records; compare against a golden fixture. | Restore |
| [14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md](SC04-Text-Transformation-and-Stream-Editing/14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md) | 13. | Verify token text disappears and unrelated fields remain intact; add a test demonstrating the regex fails for an unsupported format and route it to rejection. | Restore |

#### SC05-AWK-Data-Processing-and-Aggregation

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [15-awk-records-fields-and-pattern-action-model.md](SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md) | 08,06. | Trace one record through pattern evaluation and action; demonstrate missing field handling before using AWK for telemetry. | Restore |
| [16-awk-filtering-computed-columns-and-formatting.md](SC05-AWK-Data-Processing-and-Aggregation/16-awk-filtering-computed-columns-and-formatting.md) | 15. | Add a malformed numeric field and an empty field; report accepted and rejected counts rather than treating invalid as zero. | Restore |
| [17-awk-grouping-counts-sums-and-aggregations.md](SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md) | 16. | Reconcile all group counts and sums to the input; show a group with zero amount and explain why it differs from missing. | Restore |

#### SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [18-xargs-batching-null-delimiters-and-safe-filename-handling.md](SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md) | module 01 arguments, module 02 find. | Verify argument boundaries by byte comparison and prove empty input causes no action with GNU -r; apply to bounded artifact scans. | Restore |
| [19-find-print0-exec-and-safe-bulk-processing.md](SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md) | 18, module 02 search. | Demonstrate exact selected filename set using NUL output and explain why `for f in $(find ...)` is wrong; build read-only batch inspection. | Restore |
| [20-tee-split-and-csplit-for-streams-and-file-chunks.md](SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/20-tee-split-and-csplit-for-streams-and-file-chunks.md) | 03, module 01 streams. | Split and reassemble a small synthetic log and compare hash and row counts; explain why multipart CSV needs format-aware processing. | Available |
| [21-fold-column-nl-and-readable-output.md](SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/21-fold-column-nl-and-readable-output.md) | 08. | Produce a human-readable report while proving the underlying machine-readable source is unchanged; explain why formatted output cannot be fed back blindly. | Available |

#### SC07-Binary-Inspection-Encoding-and-Normalization

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [22-strings-od-xxd-and-hexdump-binary-inspection.md](SC07-Binary-Inspection-Encoding-and-Normalization/22-strings-od-xxd-and-hexdump-binary-inspection.md) | 01, Stage 0 byte/hex. | Decode fixture bytes by hand and identify NUL vs text; explain why a magic prefix is only a format clue. | Available |
| [23-iconv-encoding-conversion-and-invalid-input.md](SC07-Binary-Inspection-Encoding-and-Normalization/23-iconv-encoding-conversion-and-invalid-input.md) | 01,22. | Build valid and invalid fixtures and show bytes before/after, then document chosen encoding as a dataset contract. | Available |
| [24-base64-encoding-decoding-and-why-it-is-not-encryption.md](SC07-Binary-Inspection-Encoding-and-Normalization/24-base64-encoding-decoding-and-why-it-is-not-encryption.md) | 22. | Calculate lengths, round-trip a binary fixture with cmp, and reject a malformed encoding without publishing decoded bytes. | Available |
| [25-dos2unix-unix2dos-and-line-ending-normalization.md](SC07-Binary-Inspection-Encoding-and-Normalization/25-dos2unix-unix2dos-and-line-ending-normalization.md) | 01,23. | Demonstrate exact LF/CRLF byte differences and preserve original hash; explain a shell-script CRLF failure without changing the original. | Available |

#### SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md) | 08,01. | Show why both embedded comma and quoted multiline field defeat naive splitting; independently count logical records and define schema before lesson 27. | Available |
| [27-csvkit-or-miller-for-structured-csv-processing.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md) | 26. | Validate duplicate headers, multiline and leading zeros with an actual selected parser; record version and missing-tool gate. | Available |
| [28-jq-json-types-selectors-and-pretty-printing.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md) | 26. | Prove missing vs null using `has`; reject multiple documents for a one-document contract and identify invalid syntax separately. | Available |
| [29-jq-filter-map-select-and-object-construction.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md) | 28. | Build a projection and independent oracle for allowed fields; test missing level and type mismatch in the validation step. | Available |
| [30-jq-grouping-aggregation-and-jsonl-processing.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md) | 29. | Test valid final line without LF, blank line and malformed row; reconcile group counts with independently parsed records. | Available |
| [31-yq-yaml-processing-and-implementation-differences.md](SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/31-yq-yaml-processing-and-implementation-differences.md) | 28–30. | Use known YAML fixture and compare equivalent JSON; demonstrate why quoted '8080' differs from numeric 8080. Live yq exercise remains pending until compatible tool is available. | Available |

#### SC09-Compressed-Streams-and-Log-Processing

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [32-compressed-streams-zcat-zgrep-and-zstdcat.md](SC09-Compressed-Streams-and-Log-Processing/32-compressed-streams-zcat-zgrep-and-zstdcat.md) | module 02 compression, 03,04. | Corrupt a copy, require full decompression check to fail and prove no output was published; report compressed/uncompressed bytes separately. | Available |
| [33-log-parsing-timestamps-levels-and-request-identifiers.md](SC09-Compressed-Streams-and-Log-Processing/33-log-parsing-timestamps-levels-and-request-identifiers.md) | 04,17,30,32. | Write an error summary with counts by category, rejected count and time window; independently validate sample request IDs and duplicates. | Available |

#### SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines

| Lesson | Prerequisites (roadmap) | Independent outcome (roadmap) | Local state |
|---|---|---|---|
| [34-data-validation-empty-files-missing-values-and-schema-awareness.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md) | 16,26–30. | Inject empty, missing, null, wrong type and invalid syntax; require explicit diagnosis and verify previously published data remains unchanged. | Available |
| [35-stream-processing-vs-loading-entire-files-into-memory.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md) | 17,30, module 02 memory/storage. | Contrast counting, grouping and sorting state; predict behavior for 10× cardinality and choose a bounded workload for profiling later. | Available |
| [36-pipeline-failures-sigpipe-pipefail-and-partial-output.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md) | module 01 pipefail,35. | Show masked failure vs detected failure, then explain when a legitimate preview can close the pipe early without indicating a broken full dataset. | Available |
| [37-safe-output-staging-atomic-rename-and-idempotency.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md) | 34–36, module 02 durability. | Seed known previous output, inject producer failure and validation failure, compare unchanged hash; repeat success twice and compare bytes. | Available |
| [38-large-data-sorting-temporary-space-and-parallelism.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md) | 10,35–37. | Check ordering, count and equivalence to expected sequence; document a budget and why a successful sort may still be wrong for CSV keys. | Available |
| [39-reproducible-data-manifests-counts-checksums-and-provenance.md](SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md) | 34–38, module 02 checksum. | Recompute hashes/counts from clean run, alter a copy and detect failure, reconcile counts and document provenance evidence without claiming authenticity solely from a hash. | Available |

### 3.2 Laboratory navigation

Use [Labs/README.md](Labs/README.md) for tool tracks, actual limits, guided and independent evidence, and assessment. The baseline is a checkpoint, not a full acceptance test. Read the corresponding lesson before starting; consult Lessons 34–39 for cross-cutting reliability and publication requirements.

| Lab | Primary practice | Baseline checkpoint |
|---|---|---|
| [01-search-and-filter-source-and-log-files.md](Labs/01-search-and-filter-source-and-log-files.md) | Search scope and status | 2 ERROR lines; literal versus regex |
| [02-regex-and-sed-redaction-on-synthetic-data.md](Labs/02-regex-and-sed-redaction-on-synthetic-data.md) | Redaction | 3 synthetic token fields; unaffected fields preserved |
| [03-awk-aggregation-and-sort-deduplication.md](Labs/03-awk-aggregation-and-sort-deduplication.md) | Aggregation, deduplication, join | a count 2/sum 30/mean 15; b count 1/sum 5/mean 5 |
| [04-safe-batch-processing-with-spaces-in-filenames.md](Labs/04-safe-batch-processing-with-spaces-in-filenames.md) | NUL-safe batch processing | 10 files; 37 bytes; exact path/count reconciliation |
| [05-csv-validation-and-quoted-field-correctness.md](Labs/05-csv-validation-and-quoted-field-correctness.md) | CSV grammar and parser choice | 4 logical rows, 6 LF; identifier 001 preserved |
| [06-json-and-jsonl-transformation-with-jq.md](Labs/06-json-and-jsonl-transformation-with-jq.md) | JSON and JSONL | 3 events, 2 ERROR, 1 INFO; sum 50 ms |
| [07-compressed-log-streaming-and-volume-analysis.md](Labs/07-compressed-log-streaming-and-volume-analysis.md) | Compressed logs | 51 decoded bytes, 3 events, 2 ERROR |
| [08-failed-pipeline-detection-and-safe-output-publication.md](Labs/08-failed-pipeline-detection-and-safe-output-publication.md) | Publication | 3 transactions, sum 35; prior sum 99 preserved on failure |

### 3.3 Integrated project navigation

Use [Projects/README.md](Projects/README.md) for preparation and [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for shared mandatory gates, project-specific tests and sign-off. Core projects use separate workspaces, even if two outputs have the same basename.

| Project | Applied role | Baseline and published artifact |
|---|---|---|
| [01-linux-etl-pipeline-for-synthetic-transaction-data.md](Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md) | Data engineering | 3 transactions; east 1,500 + west 800 = 2,300 cents; `report.tsv` |
| [02-ml-dataset-profiling-and-integrity-manifest.md](Projects/02-ml-dataset-profiling-and-integrity-manifest.md) | ML engineering | 3 samples; A=2, B=1; zero missing/duplicate IDs; `bundle.json` |
| [03-ai-inference-jsonl-log-analysis-and-error-summary.md](Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md) | AI infrastructure engineering | 3 events, 3 requests, 2 ERROR; `bundle.json` |

### 3.4 Supporting-document navigation

| Document | Purpose | Status |
|---|---|---|
| [Labs/README.md](Labs/README.md) | Lab navigation, resources, evidence and scoring | Available |
| [Projects/README.md](Projects/README.md) | Project execution and readiness | Available |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Mandatory acceptance, owner rubrics and sign-off | Available |
| [README.md](README.md) | This module guide | Current document |
| [command-cheat-sheet.md](command-cheat-sheet.md) | Command purpose, syntax, inputs/outputs, status, constraints | Scheduled |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | Recall and minimal reproduction of failures | Scheduled |
| [learning-notes.md](learning-notes.md) | Dated personal evidence and spaced review | Scheduled |
| [mastery-assessment.md](mastery-assessment.md) | Integrated concept, practical and reliability assessment | Scheduled |
| [practice-questions.md](practice-questions.md) | Formative questions and independent exercises | Scheduled |

## 4. Recommended learning sequence

The roadmap's coarse planning estimates are retained, not recomputed from partial lesson files. Preview the sort prerequisite before join (Lesson 10 before 09 where necessary). Teach advanced reliability as part of every task, with the detailed mechanisms owned by SC10.

| Phase | Topics | Practice | Proposed hours |
|---|---|---|---:|
| Foundation | SC01 01–03, SC02 04–07 | Lab 01 | 6–9 |
| Tabular text | SC03 08–11 (preview 10 before 09 if needed), SC04 12–14, SC05 15–17 | Labs 02–03 | 10–15 |
| Safe bulk and encoding | SC06 18–21, SC07 22–25 | Lab 04 | 6–10 |
| Format-aware parsing | SC08 26–31 | Labs 05–06 | 8–12 |
| Logs and reliability | SC09 32–33, SC10 34–39 | Labs 07–08 | 8–13 |
| Integration | All three projects, independent assessment and review | Projects 01–03 | 15–24 |
| Total | Excludes setup and remediation | Adjust to gates | 53–83 |

For every lesson: read the version-matched manual and define the input contract → trace a small example by hand → run the bounded demonstration → verify output and status against an independent oracle → change one input and predict the result → document error and safety behavior → complete the mastery check before moving on. Treat intermediate and advanced depth as practical correctness and reliability, not unrelated distributed-system topics. Study one SC at a time. No need for expensive compute.

### 4.1 Detailed lab and project time planning

| Component | Estimated time from existing guides |
|---|---:|
| 8 labs (Labs/README.md) | 1,190–1,330 min (19 h 50 min–22 h 10 min) |
| Project 01 | 190 min |
| Project 02 | 200 min |
| Project 03 | 210 min |
| 3 projects | 600 min (10 h) |
| Lab + project subtotal | 1,790–1,930 min (29 h 50 min–32 h 10 min) |

The 53–83 hour roadmap estimate includes practice and integration. The detailed lab/project subtotal is not additional to that estimate; the actual guides may use finer-grained assumptions. Do not infer the duration of unseen Lesson 01–19 bodies. Setup, remediation, repetition and optional extensions are extra. Work at mastery pace.

### 4.2 Study cycle and engineering decisions

Read the owning lesson's input/output contract and version-specific manual. Predict the result and status; draw a simple stream/record/state diagram. Execute in a fresh workspace. Inspect stdout, stderr and status separately. Compare against a manually calculated or independently implemented oracle. Inject one invalid case, preserve originals, diagnose and rerun. Complete independent exercise without copying reference solution. Record a brief explanation of why the chosen tool is appropriate and when it fails; only then proceed. Return to weak skills on days 1, 3 and 7 as suggested by the roadmap; adapt the schedule to observed mastery.

```text
bytes -> encoding/record framing -> parser -> validated records
                                     | invalid -> reject, record reason
validated records -> transform/aggregate -> staged candidate
                  -> status check + independent oracle + input digest
                  -> validated publication / identical-content no-op
                  -> stable manifest + separate audit -> review
```

| Input/task | Choose | Do not infer |
|---|---|---|
| Unknown bytes | bounded `od`, `strings` inspection | filename suffix proves format |
| Literal or regex search | `grep -F` or `grep -E`, `rg` with explicit scope | all files searched by default |
| Simple declared tabular text | `cut`, AWK, join, sort | quoted CSV is delimiter-only text |
| Quoted CSV | admitted csvkit or Miller | `wc -l` equals logical data rows |
| JSON/JSONL | jq plus framing and schema checks | parse success means all records satisfy contract |
| YAML | explicitly identified yq implementation | two tools named yq are interchangeable |
| Compressed data | admitted decoder with output cap and status check | readable prefix proves complete decode |
| Large data | incremental approach or external sort as appropriate | pipe means constant application memory |
| Output publication | same-filesystem verified staging and owner policy | rename means durable or multi-file transactional commit |

## 5. Environment, admission and safety

Preferred environment from the roadmap: Ubuntu LTS Linux VM or approved WSL 2 Linux filesystem; ordinary user. Native Linux and authorized unprivileged containers can be appropriate with sufficient isolation. Do not assume macOS/BSD/BusyBox commands or non-Bash shells match GNU options. WSL host-mounted directories may differ in newline, link, permissions and rename semantics; use guest-native Linux storage for filesystem exercises. The reference author's Debian environment is not a learner environment guarantee.

Use an explicitly authorized, private writable parent directory on a Linux filesystem; unique per exercise workspace, non-root account, `umask 077`, no host production or secret mounts. Never search real home directories or repositories in these labs. No sudo, `eval`, shell interpolation of untrusted data, recursive deletion of unknown paths, real customer logs or production credentials. Do not install from copied remote scripts. For missing tools use approved trusted distribution packages or an authorized lab environment, with consent and actual version verification; no installation is performed here. Preserve input bytes. Redact only synthetic tokens. Store sanitized evidence rather than personal data or full environment dumps.

Resource admission is local: check identity, `pwd -P`, `df -Pk .`, `df -i .`, available memory and filesystem. Roadmap planning baseline is initial fixtures below 1 MiB, generated workload ≤10 MiB, scratch budget 100 MiB and per-demo 10-second timeout. Each owner may be stricter: for example Lab 07 caps compressed and decoded bytes at 4,096; Labs 05/06 use 64 KiB and 100 records; project routes admit ≤1 MiB, ≤1,000 logical records, 10 MiB workload and at least 10 MiB scratch availability. These are budget/contract values, not hard OS-wide resource isolation. The owner-specific limits take precedence. Don't fill disks, decompress hostile streams or stress the host to simulate failures. Use supplied small negative cases; stop on missing capacity or permissions. Timeouts alone do not limit memory or descendant processes.

### 5.1 Tool admission matrix

| Group | Principal utilities | Version/track condition |
|---|---|---|
| Bash and Coreutils | Bash, `wc`, `head`, `tail`, `cut`, `paste`, `join`, `comm`, `sort`, `uniq`, `tr`, `tee`, `split`, `csplit`, `fold`, `nl`, `od`, `base64`, `sha256sum`, `mktemp`, `mv`, `timeout` | Verify GNU options and Bash arrays/PIPESTATUS; owner checks additional tools |
| Search and editing | GNU grep, GNU sed, ripgrep | `rg` fallback supports partial Lab 01 only |
| Aggregation and batch | AWK (mawk/gawk or admitted alternative), GNU find/xargs | Test numeric/locale and NUL options; no arbitrary interpolation |
| Inspection/conversion | `column`, `strings`, `xxd`, `hexdump`, `iconv`, `dos2unix`, `unix2dos` | Native absent activities remain pending; reference alternatives not equivalent |
| Structured | csvkit (`csvcut`, `csvclean`) or Miller (`mlr`), jq, yq | Native CSV route required for Lab 05; yq lesson distinguishes Mike Farah v4 and Kislyuk; optional Lab 06 YAML extension separate |
| Compressed | gzip, zcat, zgrep; zstd, zstdcat | Lab 07 core gzip; full two-codec track separately assessed |
| Verification | Python 3 standard-library helpers, `cmp`, `diff`, `stat`, GNU time | Provided checkers, not permission to substitute for required native tools; verify actual executable and versions |

A missing required tool blocks that live track, not conceptual study. Do not change the data contract to avoid an unavailable parser. Use the individual lesson/lab/project admission blocks before any execution.

### 5.2 R01 — read-only module inventory

Open an ordinary-user Bash session in an authorized directory. This reports fixed executable names, not paths or environment secrets; it neither installs anything nor admits a particular lab. Record actual results, including optional absence. The author will test this exact block; learner outcomes vary.

```bash
(
    set -eu
    uid=$(id -u)
    if [ "$uid" -eq 0 ]; then
        printf '%s\n' 'STOP: ordinary user required' >&2
        exit 1
    fi
    printf '%s\n' 'identity=non-root'
    printf 'bash=%s\n' "$BASH_VERSION"
    for tool in wc head tail grep rg cut paste join comm sort uniq tr sed awk find xargs tee split csplit fold column nl strings od xxd hexdump iconv base64 dos2unix unix2dos csvcut csvclean mlr jq yq gzip zcat zgrep zstd zstdcat sha256sum mktemp mv timeout python3 cmp diff stat; do
        if command -v "$tool" >/dev/null 2>&1; then
            printf '%s=present\n' "$tool"
        else
            printf '%s=absent\n' "$tool"
        fi
    done
)
```

Expected shape: non-root identity, actual Bash version, one presence/absence line per named executable. Verify local implementation/version/options separately using the tool's documented switches. This is not a complete required-executable list for every owner. Report any missing required tool and stop that activity; do not treat all absences as equivalent.

### 5.3 R02 — admission reasoning and hidden failure

Read this experiment, predict counts and status vectors, and only then run it. It writes nothing to disk, uses constant synthetic strings, and must run as an ordinary user. The outer timeout and non-root isolated workspace are part of the author's execution harness; learner examples are bounded by construction. The two lines `a 10` and `b 5` contain 8 bytes without a final LF (one LF, two AWK records); the following producer emits a complete countable line and intentionally exits 7.

```bash
(
    set -u
    set +e
    export LC_ALL=C
    uid=$(id -u) || exit 1
    [ "$uid" -ne 0 ] || { printf '%s\n' 'STOP: ordinary user required' >&2; exit 1; }
    set -o pipefail
    bytes=$(printf 'a 10\nb 5' | wc -c) || exit 1
    lf=$(printf 'a 10\nb 5' | wc -l) || exit 1
    records=$(printf 'a 10\nb 5' | awk 'END {print NR}') || exit 1
    printf 'bytes=%d LF=%d records=%d\n' "$bytes" "$lf" "$records"
    set +o pipefail
    (printf 'partial\n'; exit 7) | wc -l >/dev/null
    snap=("$?" "${PIPESTATUS[@]}")
    printf 'default=%s stages=%s,%s\n' "${snap[@]}"
    [ "${snap[*]}" = '0 7 0' ] || exit 1
    set -o pipefail
    (printf 'partial\n'; exit 7) | wc -l >/dev/null
    snap=("$?" "${PIPESTATUS[@]}")
    printf 'pipefail=%s stages=%s,%s\n' "${snap[@]}"
    [ "$bytes" -eq 8 ] && [ "$lf" -eq 1 ] && [ "$records" -eq 2 ] &&
        [ "${snap[*]}" = '7 7 0' ] || exit 1
)
```

Expected exact stdout:

```text
bytes=8 LF=1 records=2
default=0 stages=7,0
pipefail=7 stages=7,0
```

The first text has 4 bytes in `a 10`, one LF and 3 bytes in `b 5` = 8 bytes. AWK accepts the final unterminated record here; a different declared contract may reject it. The second case masks failure when the last stage succeeds; with pipefail the rightmost nonzero status becomes the overall status. Save `$?` and `PIPESTATUS` in a single assignment before any intervening command. This example demonstrates status policy, not a complete publisher. Read Lessons 02, 15, 36 and 37 for the full mechanisms. The learner must predict, run and explain the example independently.

## 6. Evidence, troubleshooting and publication

Before every exercise record purpose, authorized scope, input contract (encoding, framing, schema and limits), expected results, oracle and native implementation/version. Store original input hashes before transformations. Capture actual execution evidence, not a copied expected output. Report physical bytes, LF count and logical records separately. When a malformed stream has no established record count, use `unknown`, not zero. In whole-batch rejection, separate invalid-row count from batch rejected count. Keep event counts distinct from unique requests and final request outcomes. Zero-value records still count. A nonempty file can contain zero logical records.

Use independent expected outputs and verify execution statuses for every required stage. A correct-looking output from a failing pipeline and a wrong output from a successful pipeline are both rejected. A valid empty grep result can be status 1; a failed producer cannot be ignored merely because the consumer also returns 1. Early preview SIGPIPE policies are not blanket waivers for full processing. Bounded parsing and validation precede transformation; stage outputs in an owned private directory beside the destination, reject unsafe collisions and avoid overwriting previous reports on handled pre-commit failure. Use owner-admitted rename-only behavior (GNU `mv -T --no-copy` where specified). Compare candidate independently, verify original digest, then publish or take the owner's identical-content no-op. Atomic namespace visibility is not crash durability or writer isolation. If post-commit audit fails, inspect the actual output and reconcile; do not promise rollback. Clean only known owned candidates. Preserve known good evidence.

| Symptom | First diagnostic | Required correction before resuming |
|---|---|---|
| Unexpected counts | Record framing, bytes, header, matching scope | Reconcile logical vs physical and exact inventory |
| Wrong sort/join | Locale, key, order, duplicate multiplicity | Verify sort and business identity separately |
| Missing/extra values | Parser dialect, type, null/missing/false/zero | Use declared parser and schema; no silent coercion |
| Wrong path selection | Quote/argv, NUL inventory, symlink rules | Restrict private scope and reconcile every path |
| Partial decode/output | Full pipeline vector and decoder status | Stop publication and rerun bounded valid input |
| Memory/disk limit | State size, scratch capacity, worker count | Reduce workload or admit larger budget explicitly |
| Destination conflict | File type, ownership, filesystem and old digest | Stop; correct authorized destination only |
| Hash mismatch or wrong result | Trusted original digest vs independent oracle | Investigate cause; never regenerate digest to hide tampering |

Diagnostic loop: reproduce minimal synthetic case → check environment/version/locale/permissions → inspect bytes/schema → isolate failing stage → record status and output → change one cause → rerun both positive and negative checks → verify original and published artifact → record limitations. Escalate if scope, data sensitivity or capacity is unclear. Do not fix by disabling verification.

### 6.1 Evidence ledger template (copy into your own notes)

| Field | Learner evidence |
|---|---|
| Task/lesson/lab/project ID and date | Pending |
| Scope, input grammar and resource limits | Pending |
| OS/shell/utility versions, locale, timezone, filesystem | Pending |
| Input manifest and original checksums | Pending |
| Predicted output and manually independent calculation | Pending |
| Actual command, sanitized stdout/stderr, stage statuses | Pending |
| Positive, negative, boundary and independent cases | Pending |
| Actual vs expected comparison, counts and digest | Pending |
| Publication decision, prior output preservation and cleanup | Pending |
| Stable manifest and separate audit if applicable | Pending |
| Defect, remediation, retest and review disposition | Pending |
| Source reference and evidence class (observed/documented/simulated/pending) | Pending |

Keep individual artifact evidence according to Labs and Projects owners. A checksum establishes integrity relative to a trusted original, not authenticity or correctness. Never submit real logs, secrets or irrelevant host details.

## 7. Mastery, assessment and transition

Use [Labs/README.md](Labs/README.md) and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) as owners of detailed requirements. The existing scores and mandatory gates below remain unchanged. A passing average cannot compensate for a failed mandatory safety or correctness condition.

| Lab | Suggested minimum | Mandatory distinction |
|---|---:|---|
| 01 | 80%, ≥70% each category | Native rg, correct scope/status; fallback partial |
| 02 | 85/100 | Synthetic-only, leakage/unaffected fields, integrity |
| 03 | 85/100 | Native tools, exact aggregates and duplicate policy |
| 04 | 85/100 | Exact path/multiplicity/bytes, empty selection and scope |
| 05 | 80/100 | Native csvkit OR Miller; parser and correct values |
| 06 | 85/100 | JSON/JSONL required; yq extension optional |
| 07 | 85/100 full track | gzip-only 77/90 with gates; full two-codec mastery pending if missing zstd |
| 08 | 85/100 | Status, prior output preservation, independent defense |
| Project | Suggested minimum | Mandatory gates |
|---|---:|---|
| 01 ETL | 85/100 | G1–G8, E01–E08 and owner required cases |
| 02 ML profiling | 80/100 | G1–G8, M01–M08 and owner required cases |
| 03 Inference logs | 85/100 | G1–G8, I01–I08 and owner required cases |

G1 authorization/admission; G2 data quality; G3 transformation correctness; G4 reliability; G5 safety/privacy; G6 integrity/reproducibility; G7 documentation/evidence; G8 independent implementation and review. Optional project format extensions do not waive applicable lab or module mastery. A pending review or absent score is not an acceptance decision. Reviewers must see actual learner evidence, not author test counts.

### 7.1 Proposed final module assessment (roadmap §8)

| Category | Weight | Evidence expected |
|---|---:|---|
| Conceptual reasoning | 20% | Bytes, formats, regex and resource behavior |
| Independent command tasks | 25% | Scope, quoting, sort/join, AWK |
| Data correctness | 25% | Format-aware parsing, schema, rejection, arithmetic |
| Reliability and projects | 30% | Fault tests, publication, reproducibility, independent work |
| Total | 100% | All required gates and learner evidence |

Suggested threshold 80% overall and at least 70% per category, plus all required lab/project gates. Preserve the roadmap's veto for safety, privacy, silent loss, incorrect aggregate, missing required parser evidence or failed publication gate. These are proposed final-assessment rules until `mastery-assessment.md` is designed and reviewed; do not invent learner scores. Use unseen synthetic fixtures and independent oracle; only manuals allowed in the independent phase. Complete [practice-questions.md](practice-questions.md) and [mastery-assessment.md](mastery-assessment.md) when generated, and retain [learning-notes.md](learning-notes.md) with remediation evidence.

### 7.2 Progress ledger (initial learner state)

| Learning unit | Generation state after this document | Learner status |
|---|---|---|
| Lessons 01–19 | Reported earlier; local bodies unavailable | Not assessed |
| Lessons 20–39 | 20 available | Not assessed |
| Labs 01–08 | 8 available | Pending independent execution |
| Projects 01–03 | 3 available | Pending independent implementation |
| Supporting documents | 4/9 generated including this README | Pending study/assessment |
| Module | 54/59 reported scheduled generation; 35/59 locally present | Not certified |

A ledger row becomes PASS only on documented evidence. At completion revisit this README and verify every path is present, every applicable task independently passed, optional tracks correctly labeled, all original inputs protected and all review blockers resolved or explicitly disposed of by the authorized reviewer. Carry forward a command reference, validated data manifest, sanitized log report and failure-detection evidence to subsequent modules. Do not move on automatically just because this document was generated.

## 8. Verification, source register and outstanding work

### 8.1 Evidence boundary and inherited verification

The 34 prior Markdown files were inventoried and hashed; navigation and specific cross-guide requirements were checked against their bodies and the roadmap. The existing guides and project acceptance document were reopened for the rubric and gate mapping. No prior lesson, lab or project execution suite was rerun in this review. Their recorded checks remain inherited evidence, scoped to those tests and environments. No unavailable lesson body or upstream approval has been inspected. No aggregate author-test score is calculated across overlapping suites.

| Required follow-up | Owner / reason | Disposition |
|---|---|---|
| Exact named upstream revision and upstream governance | original prompt / roadmap | Pending source access |
| Lesson 01–19 bodies | unavailable in local workspace | Restore and independently review |
| Native column, xxd/hexdump, dos2unix/unix2dos | Lessons 21, 22, 25; prior native examples unverified | Rerun on admitted native tools |
| Native CSV | Lesson 27, Lab 05; core TSV project routes do not substitute | Pending required lab/parser track |
| Both native yq implementations | Lesson 31; separate optional Lab 06 extension | Pending native version-specific tests |
| Project format extensions | Projects 01–03, including CSV, JSONL, gzip-absent path, Zstandard publisher | Pending as specified by owner |
| Broad technical verification | all owners; cross-platform/conformance/source corroboration | Bounded evidence only |
| Security/reliability | concurrent writers, hostile filesystem mutation, hard isolation, disk exhaustion, abrupt termination, crash durability, authenticated provenance | Not established by these labs; review applicable scope safely |
| Module support | five root documents not generated | Generate only when requested |
| Learner mastery and freeze | all applicable gates and documented review | Pending; unconditional freeze withheld |

### 8.2 Technical sources and scope

Structural sources: attached roadmap §§1–4, 5, 6–8 and 10–11; original prompt §§1–7; available Computer Fundamentals dated tree; Labs/README.md §§2–9; Projects/README.md §§2–10; project-acceptance-criteria.md §§2–8. The roadmap's 35-entry technical source register and each lesson's source register are inherited, not newly verified in full. Consult the owning file for version-specific flags and test limitations. The following targeted references were checked in this turn (search extract or opened HTML) for the summary and readiness examples:

- [GNU Bash manual — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html): indexed search extract; last stage and pipefail policy.
- [GNU Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html): indexed search extract; pipeline status; local Bash checks cover immediate status capture.
- [Debian trixie wc(1)](https://manpages.debian.org/trixie/coreutils/wc.1.en.html): indexed search extract, newline/byte counting; local execution confirms exact example.
- [jq 1.7 manual](https://jqlang.org/manual/v1.7/): indexed search extract; version-specific semantics; detailed claims belong to Lessons 28–30 and Lab 06.
- [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html): opened; atomic replacement and filesystem restrictions. Durability distinction inherited from Lesson 37 and roadmap fsync source, not a new crash experiment.

Direct opens of GNU Coreutils wc/mktemp chapters and Bash Variables chapter failed. Use indexed/manual alternatives and local evidence for the bounded example; this is not exhaustive multi-source verification. No PDF analysis was needed. No new native-format claims are made based on missing utilities.

### 8.3 New bounded review evidence

| Check | Actual result |
|---|---|
| Three structural sources | Exact matching target subtree (59 Markdown paths, 12 child dirs) |
| Navigation destinations | 59 distinct intended paths; 35 present after this write (including README itself), 24 expected unresolved: 19 restored earlier lessons and five scheduled documents |
| Bash syntax | 2/2 pass |
| Non-root execution | 2/2 pass, 10-second timeout per block, sanitized PATH/locale/timezone, private temporary directory |
| Root guard | 2/2 refused before workload execution |
| R01 tool inventory | 48 names; 39 present, 9 absent |
| Absent executables | column, xxd, hexdump, dos2unix, unix2dos, csvcut, csvclean, mlr, yq |
| R02 output | Exact match: 8 bytes, 1 LF, 2 records; default status 0, pipefail status 7, both stage vectors 7,0 |
| Time, weight and inventory arithmetic | Checked against source values; 53–83 h roadmap; 1,190–1,330 min labs; 600 min projects; 100% final assessment weighting |
| Prior documents | 34/34 SHA-256 hashes unchanged |

Reference environment: Debian GNU/Linux 13.3, Bash 5.2.37(1)-release, ordinary user `nobody`, C locale, UTC, no package installation. Actual presence does not certify versions, parser features or earlier native exercise completion. R01 and R02 are author-designed entry diagnostics. The navigation design, evidence ledger, status vocabulary and troubleshooting matrix are author-designed supporting components; no prior owner contract or score changed.

Review corrections: the preliminary inventory count of 33 previous files was corrected to 34 after actual enumeration; total after this file is 35. The initial narrative byte prediction of 9 was corrected to 8 before execution; the R02 assertions were strengthened to verify both vectors and set pipefail for count probes. The final extracted blocks passed; no prior suites rerun.

## 9. Mandatory original-prompt review register

All 76 criterion labels are retained. The review is scoped to this README as supporting navigation, not an assertion of module-wide completion. Reviewed = documented or checked at guide level; referenced = delegated to owning file; conditional = an unresolved dependency/test remains; bounded pass = newly verified limited evidence. No unseen body is certified.


| # | Criterion | Review disposition | Scoped evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Reviewed | Exact requested README only; no other file generated. |
| 2 | Curriculum alignment | Reviewed | §§1–2 discipline, stage, upstream and downstream mapping. |
| 3 | Project tree coverage | Conditional | §3 exact tree and all 59 links; 24 unresolved paths identified. |
| 4 | Topic completeness | Referenced | §3.1 all 39 topic outcomes; full lesson coverage not certified. |
| 5 | Technical accuracy | Conditional | §§5–6 bounded examples, owner references; unseen bodies and broad conformance pending. |
| 6 | Source verification | Conditional | §8.2 targeted references and inherited registers; exhaustive corroboration pending. |
| 7 | Learning sequence | Reviewed | §4 original ordered phases and sort-before-join preview. |
| 8 | Beginner accessibility | Reviewed | §§1–2 entry diagnostics and incremental study sequence. |
| 9 | Technical depth | Referenced | §4 practice and reliability depth; owners contain mechanisms. |
| 10 | Text and binary data accuracy | Bounded pass | R02 distinguishes bytes, LF and records; SC01 referenced. |
| 11 | Character encoding accuracy | Referenced | SC01/SC07 encoding, locale; unavailable native tools identified. |
| 12 | Data-volume calculation accuracy | Bounded pass | R02 8 bytes/1 LF/2 records and §4 time arithmetic. |
| 13 | Large-file inspection | Referenced | Lesson 03, bounded preview; not a full scan. |
| 14 | Grep accuracy | Referenced | Lessons 04–05 and Lab 01; status policy §6. |
| 15 | Regular expression accuracy | Referenced | Lesson 06 and Lab 02; no new regex suite. |
| 16 | Shell quoting accuracy | Reviewed | D03, scope and argument safety §§2,5–6. |
| 17 | Ripgrep accuracy | Referenced | Lesson 07, Lab 01 native mastery; current rg presence only. |
| 18 | Field-extraction accuracy | Referenced | Lesson 08, simple text parser choice §4.2. |
| 19 | Dataset combination accuracy | Referenced | Lesson 09 and Lab 03, key ordering and multiplicity. |
| 20 | Sorting accuracy | Referenced | Lessons 10/38 and Lab 03; deterministic ordering. |
| 21 | Locale-dependent behavior | Reviewed | Locale admission §5 and evidence §6; version-specific owners. |
| 22 | Deduplication accuracy | Referenced | Lesson 11 and Lab 03; distinct key and record equality. |
| 23 | Character transformation | Referenced | Lesson 12, tool matrix; native commands not retested. |
| 24 | Sed accuracy | Referenced | Lessons 13–14 and Lab 02; synthetic-only rule. |
| 25 | Safe file editing | Reviewed | §§5–6 immutable inputs, stage and verified publication. |
| 26 | AWK processing accuracy | Referenced | Lessons 15–17 and Lab 03; R02 record count only. |
| 27 | AWK transformation accuracy | Referenced | Lesson 16, Lab 03; no new AWK transformation suite. |
| 28 | Aggregation accuracy | Reviewed | §3.2 hand-checkable baseline and project totals. |
| 29 | Bulk-processing accuracy | Referenced | Lessons 18–19 and Lab 04; path/multiplicity reconciliation. |
| 30 | Filename-handling safety | Reviewed | §§2,5–6 quoted argv, NUL paths, authorized scope. |
| 31 | Stream splitting and formatting | Conditional | Lessons 20–21; column absent; no new suite. |
| 32 | Binary inspection accuracy | Conditional | Lesson 22; xxd/hexdump absent; bounded inspection guidance. |
| 33 | Encoding-conversion accuracy | Referenced | Lesson 23, tool matrix and encoding gates. |
| 34 | Base64 accuracy | Referenced | Lesson 24; no new Base64 conformance suite. |
| 35 | Line-ending normalization | Conditional | Lesson 25 native conversion executables absent. |
| 36 | CSV and TSV accuracy | Referenced | Lessons 26–27, Lab 05, physical/logical distinction. |
| 37 | Structured CSV parsing | Conditional | Native csvkit/Miller absent; fallback not full mastery. |
| 38 | JSON format accuracy | Referenced | Lessons 28–30; syntax not schema §4.2. |
| 39 | Jq processing accuracy | Referenced | jq manual and Lab 06; no new jq transformation tests. |
| 40 | JSONL processing accuracy | Referenced | Lesson 30 and Lab 06; strict framing and schema. |
| 41 | YAML processing accuracy | Conditional | Lesson 31; native parsing pending. |
| 42 | Yq implementation compatibility | Conditional | Two yq implementations distinct; native tests pending. |
| 43 | Compressed-stream processing | Referenced | Lesson 32 and Lab 07; bounded decoding and late error policy. |
| 44 | Log-processing accuracy | Reviewed | Lesson 33, Project 03; distinguish events and request outcomes. |
| 45 | Data-validation accuracy | Reviewed | Lesson 34 and §6 known/unknown, missing, zero, batch policy. |
| 46 | Data-transformation correctness | Reviewed | §§4,6 independent oracle gates; transformation tests inherited. |
| 47 | Streaming and memory behavior | Reviewed | Lesson 35; pipe not bounded application memory. |
| 48 | Pipeline failure handling | Bounded pass | R02 default vs pipefail and per-stage vector exact. |
| 49 | Safe output publication | Reviewed | Lesson 37 and §6 staging; rename not durability. |
| 50 | Idempotency and reproducibility | Reviewed | Lessons 37/39; no-op and stable manifest, owner policies. |
| 51 | Large-data processing | Referenced | Lesson 38; resource budgets and scratch trade-offs. |
| 52 | Data provenance accuracy | Reviewed | §6 ledger and project manifests; separate audit. |
| 53 | Data-integrity verification | Reviewed | Trusted reference digest and semantic distinction; prior file hashes verified. |
| 54 | ETL project accuracy | Referenced | Project 01 and E01–E08; inherited TSV evidence. |
| 55 | ML dataset profiling | Referenced | Project 02 and M01–M08; inherited TSV evidence. |
| 56 | AI inference log-analysis project | Referenced | Project 03 and I01–I08; inherited JSONL/gzip evidence. |
| 57 | Command and pipeline verification | Bounded pass | Both new exact blocks syntax/execution tested; root guards tested. |
| 58 | Platform compatibility | Conditional | §5 platform matrix; one reference environment only. |
| 59 | Troubleshooting methodology | Reviewed | §6 symptom/diagnostic/correction loop. |
| 60 | Evidence integrity | Bounded pass | §8.3 actual vs inherited distinction and SHA-256 comparisons. |
| 61 | Practical applicability | Reviewed | §§3–4 labs/projects and independent practice. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root controlled examples and refusal; full isolation pending. |
| 63 | Data protection | Reviewed | §§5–6 immutable inputs, prior output preservation. |
| 64 | Security and privacy | Reviewed | Synthetic-only, no secrets, approved scope and sanitized evidence. |
| 65 | Redaction correctness | Referenced | Lab 02 narrow grammar and leakage checks; no production claim. |
| 66 | Resource and cost awareness | Reviewed | §5 owner limits, timeouts, scratch and no paid compute. |
| 67 | Laboratory coverage | Reviewed | 8 labs linked; track and rubric distinctions preserved. |
| 68 | Practical project coverage | Reviewed | 3 projects linked; baseline and acceptance gates preserved. |
| 69 | Supporting document coverage | Conditional | 4/9 supporting docs generated; 5 future docs explicitly listed. |
| 70 | Prerequisite management | Conditional | §2 prerequisite map and diagnostics; actual upstream mastery unverified. |
| 71 | Scope management | Reviewed | §§1–2 defer unrelated advanced subjects. |
| 72 | Learning outcomes | Reviewed | §1 ten observable outcomes and §3 topic-level outcomes. |
| 73 | Assessment coverage | Conditional | §7 inherited rubrics, proposed final assessment; learner evidence pending. |
| 74 | Industry relevance | Reviewed | §§2–3 data/ML/AI infrastructure applications within scope. |
| 75 | Structural consistency | Bounded pass | Exact tree comparison, original filenames and prior file hashes. |
| 76 | Objective fulfillment | Conditional | Scoped README complete; module-wide evidence and freeze outstanding. |

## 10. Finalization and change control

Reviewed navigation candidate, Version 1.0. **Unconditional freeze withheld**. The README is complete for its current role, not proof of full curriculum coverage or learner readiness. Outstanding source, native-tool, platform, conformance, isolation, durability, independent mastery and supporting-file checks are recorded in §8. Do not close them based on schedule progress. Reconcile any discovered conflict with the original owner and re-review after correction; never silently edit other files.

**Next scheduled file — subject to outstanding freeze requirements:** 55/59, module-root `command-cheat-sheet.md`. Generate only when requested.
