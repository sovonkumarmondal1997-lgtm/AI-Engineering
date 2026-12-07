# Integrated projects — Linux Text and Data Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Directory:** `Projects/` · **File:** `README.md` · **Scheduled position:** 52/59  
**Version:** 1.0 — reviewed supporting-document candidate; unconditional freeze withheld.  
**Review date:** 2026-12-06.

## 1. Purpose, scope and curricular authority

Complete all three integrated projects after their applicable lessons and laboratories. They are small local engineering systems that turn previously acquired Linux knowledge into repeatable, verifiable implementations. This guide coordinates project selection, preparation, execution, evidence, recovery and assessment; it does not replace the individual projects, their exact contracts or the forthcoming common `project-acceptance-criteria.md` (scheduled file 53). Use the numbered project files as the authority for their specific implementation instructions, resource bounds, tests and provisional scoring rules. The common acceptance file, once available, must be reconciled with them explicitly; no silent changes to existing rubrics.

The original prompt, supplied module roadmap (§7) and available dated Computer Fundamentals tree have identical normalized module subtrees: 59 Markdown files, ten topic subcategories plus Labs and Projects. This README is based on those sources and the three actual numbered project files, with the existing Labs README used for readiness cross-reference. The exact older `Computer_Fundamentals(2).md` named in the prompt and lesson bodies 01–19 are unavailable. No claim of their content verification, learner completion, enterprise readiness or whole-module freeze is made. The previous projects' author-side execution tables are inherited evidence, not reruns in this turn.

### 1.1 Learning outcomes

After independent completion, you should be able to:

- Translate a business requirement into a precise file, record, field, metric and publication contract.
- Choose format-aware Linux utilities, bound resource usage and independently calculate a correct baseline before implementation.
- Separate admission, parsing, schema validation, semantic reconciliation, transformation, execution-status checks and publication.
- Detect malformed data, hidden upstream failures and successful-but-wrong results; preserve immutable inputs and the last known-good output on pre-commit failure.
- Generate deterministic outputs, check SHA-256 against independently retained references, distinguish stable provenance from run-specific audit evidence and reproduce a result in a fresh workspace.
- Defend implementation choices and fix an unseen small failure without relying on AI assistance.

## 2. Navigation, learning sequence and dependencies

```text
Projects/
├── 01-linux-etl-pipeline-for-synthetic-transaction-data.md
├── 02-ml-dataset-profiling-and-integrity-manifest.md
├── 03-ai-inference-jsonl-log-analysis-and-error-summary.md
├── README.md
└── project-acceptance-criteria.md
```

The last file is planned, not yet generated at this scheduled step. The local implementation workspaces described below are not additions to this authoritative tree.

| Project | Prerequisite lessons (module numbering) | Applicable labs | Main system output | Planned effort |
|---|---|---|---|---:|
| [01 — Linux ETL pipeline](01-linux-etl-pipeline-for-synthetic-transaction-data.md) | 08–17, 26–30, 34–39 | 03, 05, 08 | `output/report.tsv` | 190 min |
| [02 — ML dataset profiling and integrity manifest](02-ml-dataset-profiling-and-integrity-manifest.md) | 01–03, 08–11, 17, 22–30, 34–39 | 03, 05, 06, 08 | `output/bundle.json` (profile and manifest) | 200 min |
| [03 — AI inference JSONL log analysis and error summary](03-ai-inference-jsonl-log-analysis-and-error-summary.md) | 04, 17, 28–30, 32–39 | 06–08 | `output/bundle.json` (summary and manifest) | 210 min |

**Planning total:** 190 + 200 + 210 = 600 minutes = 10 hours, excluding prerequisite remediation, tool provisioning, failed attempts and extra extensions. These are inherited estimates, not timed author benchmarks or guaranteed learner duration. The project numbering is the recommended teaching order, not a strict technical dependency between running programs. Project 03 reuses manifest design from Project 02; do not reuse its dataset schema or overwrite its bundle.

### 2.1 Readiness links

Review the [laboratory execution guide](../Labs/README.md), then use the relevant laboratory instructions:

| Lab | Application to projects |
|---|---|
| [03 — AWK aggregation and sort deduplication](../Labs/03-awk-aggregation-and-sort-deduplication.md) | Projects 01–02: grouping, numeric validation and exact record identity. |
| [05 — CSV validation and quoted field correctness](../Labs/05-csv-validation-and-quoted-field-correctness.md) | Projects 01–02: parser selection; native CSV-specific practice must be recorded separately. |
| [06 — JSON and JSONL transformation](../Labs/06-json-and-jsonl-transformation-with-jq.md) | Projects 02–03: schema, missing/null and jq semantics. |
| [07 — Compressed-log streaming](../Labs/07-compressed-log-streaming-and-volume-analysis.md) | Project 03: decoder failure and resource admission. |
| [08 — Failed-pipeline detection and safe publication](../Labs/08-failed-pipeline-detection-and-safe-output-publication.md) | All projects: statuses, staged publication and idempotent repeat. |

Cross-cutting references: [34 — Data validation](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md), [35 — Streaming versus materialization](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md), [36 — Pipeline failures](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md), [37 — Safe publication](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md), [38 — Large-data sorting](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md), [39 — Reproducible manifests](../SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md). Revisit Lesson 33 for inference timestamp and request semantics. Earlier unavailable lesson bodies remain listed by number rather than linked as existing files.

Before entering a project, pass its entry diagnostic and complete applicable base lab exercises. If a required native lab track is unavailable, follow only the explicitly permitted alternative format route; record partial readiness and keep the unmet lab/native track pending. This does not waive the project-specific required tools or module-wide mastery requirements. Do not compensate for missing knowledge by copying the reference script.

## 3. Project contracts and independent baseline checkpoints

Use the following table as a quick cross-check before reading each complete project contract. All three use strict whole-batch rejection; a later invalid row invalidates an otherwise successful prefix. These educational restrictions are narrower than general CSV/JSON standards and are not universal production requirements.

| Property | Project 01 — ETL | Project 02 — ML data | Project 03 — inference |
|---|---|---|---|
| Input | `input/transactions.tsv`; ASCII printable, TAB/LF only, exact header `id,region,amount_cents` (TAB-separated) | `input/samples.tsv`; strict UTF-8 then restricted printable ASCII, TAB/LF, exact header `id,label,text` | `input/events.jsonl`; strict UTF-8, exactly one object per LF-terminated line, no BOM/CR/NUL; optional gzip |
| Record grain | One transaction | One labeled text sample | One observed log event |
| Identity | Unique `t[0-9]{1,12}`, leading zero significant | Unique `s[0-9]{1,12}`, leading zero significant | `req-[0-9]{1,12}`, repeated request IDs allowed; no event ID |
| Values | Region east/west; canonical integer cents 0–1,000,000 | Label A/B; text 1–128 printable ASCII characters, not whitespace-only, no double quote | Exact five fields: event_time, request_id, level, error_code, latency_ms; valid UTC second timestamp; INFO/null or ERROR/RATE_LIMIT or TIMEOUT; integer latency 0–1,000,000 |
| Cardinality | 1–1,000 data rows, header excluded | 1–1,000 data rows, header excluded | 1–1,000 input events, max 4,096 bytes per line excluding LF; selected window may be empty |
| Output | Sorted region rows with header; no TOTAL row, absent regions omitted | Compact sorted-key JSON + LF; aggregate quality profile and stable manifest | Compact sorted-key JSON + LF; summary with fixed buckets, counts, exact fraction pairs and stable manifest |
| Commit unit | One report; manifest and audit separate | One bundle; run audit separate | One bundle; run audit separate |

### 3.1 ETL: reconcile count and amount separately

Baseline transactions: `t1 east 1200`, `t2 west 800`, `t3 east 300` (actual TAB delimiters). East count 2, sum 1,500 cents; west count 1, sum 800 cents. Global count = 2 + 1 = 3; global sum = 1,500 + 800 = 2,300 cents. Two report groups are not two input records. Valid zero contributes one transaction count; header-only input is rejected. The maximum permitted amount sum is 1,000 × 1,000,000 = 1,000,000,000 cents. Do not introduce fractional currency arithmetic. Predict the independent challenge's outputs before checking its answer cues.

### 3.2 ML profiling: distinguish field defects, invalid rows and batch outcome

Baseline `s1 A alpha`, `s2 B beta`, `s3 A gamma`: three rows, A=2, B=1, no missing fields or duplicates. Label proportions 2/3 and 1/3; input 46 bytes and four LF characters including the header. The label reconciliation for structurally valid data is `records = label_A + label_B + missing_label + invalid_label`. A single row may have multiple defects; the invalid-row union must not double count that row. The project counts duplicate ID rows after the first valid ID occurrence, not every row in a duplicate group. Repeated text with different IDs is legal. A single invalid row causes the whole batch to be rejected, so row validity is not the same as batch acceptance. A label histogram does not establish annotation truth, population balance, train/test leakage or model quality.

### 3.3 Inference: distinguish event metrics from request metrics

Baseline `req-1 INFO null 100`, `req-2 ERROR RATE_LIMIT 200`, `req-3 ERROR TIMEOUT 300` all lie within the project's fixed UTC window `[2026-01-01T00:00:00Z, 2026-01-01T01:00:00Z)`. Three events, three unique request IDs, two ERROR events, one of each error code, latency sum 600 ms. Event error proportion 2/3 ≈ 66.67%. An additional INFO event for req-2 at 150 ms yields four events, three requests, two error events, two requests with an error and 750 ms total event latency. Event error proportion becomes 2/4=50%; observed request-with-error proportion remains 2/3. Neither is a final customer failure rate. An empty selected window is legal with undefined proportions (zero denominator), not a 0% success or error assertion. Validate out-of-window records before filtering; malformed input must not be hidden by selection. Distinguish missing error_code from an explicit null.

### 3.4 Common evidence invariants

- Known logical input count = accepted + rejected under the declared data-quality policy, excluding headers. Unknown logical counts after fatal framing, decoder or admission failures must remain unknown, never inferred from LF counts alone.
- For known schema violations, zero accepted and whole-batch rejection where specified. For downstream operational failure, distinguish validated/eligible records from records actually committed; do not claim the old output represents the attempted batch.
- Independent oracle and all applicable pipeline statuses must pass. Neither can substitute for the other.
- A successful stable rerun compares equal byte-for-byte under the same input, code, versions and configuration. Record no-op inode evidence where the project requires it. Input reordering may preserve the semantic result but change provenance; Project 01's separate report may remain a no-op while Project 02/03 bundles change.

## 4. Environment admission and safe boundaries

Use an ordinary user in an authorized Linux environment with GNU utilities and Bash. Linux VM/WSL/container variants require their own version, local-filesystem and isolation checks. Do not assume BSD/macOS or BusyBox option compatibility. Use the Linux filesystem for filesystem-sensitive exercises, not a shared or foreign-mounted production folder. No sudo, network, packages installed by arbitrary remote scripts, production repository, personal datasets, credentials, prompts, completions, tokens, customer logs, GPU, paid API, database or cloud service is needed. Follow the existing Labs README for platform admission and each project's B01 for its complete checks.

| Principal requirement | Project 01 | Project 02 | Project 03 |
|---|---|---|---|
| Bash, GNU Coreutils, Python 3 standard library | Required | Required | Required |
| AWK, sort | Required | Required | AWK required for readiness; jq main transform |
| jq | Not required by core | Required | Required |
| csvkit (`csvcut`, `csvclean`) or Miller (`mlr`) | Optional native CSV extension | Optional native CSV extension | Not part of core |
| gzip | Not required | Not required | Optional gzip route; absence must be recorded |
| zstd | Not required | Not required | Optional design extension; no tested publisher |
| yq | Not required | Not required | Not required |

All three use ≤1 MiB admitted input (Project 03 also caps decoded bytes at 1 MiB), ≤10 MiB fixture/test-workload planning budget, at least 10 MiB available scratch space before admission, 1,000 data records and stage timeouts of 10 seconds as specified by the project. 1 MiB = 1,048,576 bytes; 10 MiB = 10,485,760 bytes = 10,240 KiB. Record `df` evidence for the actual workspace filesystem; free space changes over time and does not reserve it. The limits are not complete OS quotas or guarantees on peak RSS, CPU, decoder memory, aggregate scratch occupancy or wall-clock runtime across all stages. Do not fill the disk to test errors. Use the supplied bounded fixtures and fault-injection modes instead. Stop if missing required tools, insufficient free space, untrusted directories or unsafe output paths. Use GNU `mv -T --no-copy` as admitted by each project, not silent copy fallback. The project-specific Python helpers are supplied references, not a separate Python programming course.

### R01 — common readiness probe (optional preflight, not a replacement for B01)

Run this in Bash as an ordinary user. It creates no files, installs nothing, and does not scan personal paths. The list is the union of the three B01 tool-presence lists plus explicit Bash/id admission; it checks presence only. Actual options and versions still require project B01 and recorded version evidence.

```bash
(
    set -euo pipefail
    export LC_ALL=C TZ=UTC
    uid=$(id -u) || exit 1
    [[ $uid =~ ^[0-9]+$ && $uid != 0 ]] || { printf 'ordinary user required\n' >&2; exit 1; }
    required=(bash awk sort sha256sum wc cmp mktemp mv stat timeout python3 df du find grep cat chmod cp ln id rm rmdir sed date mkdir jq uniq cut od head tac)
    missing=0
    for t in "${required[@]}"; do
        if ! command -v "$t" >/dev/null; then
            printf 'required absent: %s\n' "$t" >&2
            missing=1
        fi
    done
    [[ $missing == 0 ]] || exit 1
    help_text=$(mv --help)
    [[ $help_text == *--no-copy* ]] || { printf 'rename-only option absent\n' >&2; exit 1; }
    printf 'required executable names present: %s\n' "${#required[@]}"
    for t in csvcut csvclean mlr gzip zstd; do
        if command -v "$t" >/dev/null; then
            printf 'optional %s: present\n' "$t"
        else
            printf 'optional %s: absent\n' "$t"
        fi
    done
)
```

Expected in the current reference environment: 31 required executable names present; csvcut, csvclean and mlr absent; gzip and zstd present. Learner output may differ. This is a common all-project preflight, not a declaration that every executable is mandatory for each individual project. An optional executable being present does not establish that its native extension is tested. Record actual tool/version, Bash version, AWK implementation (`awk -W version` for mawk or `awk --version` for gawk), jq/Python/coreutils versions as applicable, filesystem type, and LC_ALL/TZ in project evidence. If the probe fails, do not bypass the individual project admission.

## 5. Workspace organization and shared workflow

Suggested private implementation layout for each project; choose a fresh distinct directory, never share the same `output/bundle.json` path between Projects 02 and 03. Each numbered file creates its own workspace. The learner writes a local README and keeps independent expected results separate from generated reports. Some reference layouts put test artifacts in `fixtures/` and `evidence/` rather than `tests/`; this common suggested layout does not alter them.

```text
private-project-workspace/
├── README.md             # exact reproduction and recovery commands
├── schema.md             # declared format and metric contract
├── input/                # immutable authorized synthetic baseline
├── fixtures/             # valid, malformed and boundary inputs
├── scripts/              # learner implementation and verification tools
├── tests/                # separate hand-calculated oracles, test matrix
├── output/               # single committed report or bundle
└── evidence/             # original ledger, statuses, manifest/audit, review
```

```text
Problem and contract -> hand-authored golden and negative cases
                          |
                          v
Admission -> original manifest -> encoding/framing/dialect -> schema/semantics
                          |                           |
                          |                    reject on failure
                          v
                   Explicit transform -> private candidate
                          |
                          v
        Per-stage statuses + independent result check + original hash check
                          |
            reject -------+------- all gates pass
            preserve old          compare and rename / identical-content no-op
                                   |
                                   v
                             separate audit, evidence and cleanup
```

### 5.1 Implementation order

1. Understand the business requirement and non-goals. Define row grain, allowed values, header handling, failure policy, resource budgets and output shape. Write a hand-computed baseline and test plan first.
2. Run individual B01; keep separate private input and output paths. Capture original checksums before transformation. Do not regenerate trusted expectations from the implementation under test.
3. Implement and verify each stage in isolation; combine stages only after predicted and observed results agree. Use format-aware parsing and explicit validation before coercion or filtering. Use Bash functions and explicit statuses where appropriate. Read supplied code before execution; retain the exact implementation revision.
4. Capture all stage statuses immediately. Test partial producer failure, downstream failure and successful execution with wrong output. Only accept valid results after the independent semantic check and original-integrity recheck.
5. Stage in the destination directory under the single-writer private-workspace assumptions. Check collision policies and compare existing content as prescribed. Rename one verified candidate, or take the no-op path when identical. Clean only known owned temporary artifacts on normal pre-commit exit.
6. Record the stable manifest, actual run-specific evidence and disposition. Repeat with identical input, then a fresh input whose independent expected result is calculated before execution. Close the reference and implement the independent challenge; obtain an independent reviewer or document a fresh-run self-review honestly.

### R02 — small readiness experiment: two distinct validation gates

This is a disposable demonstration, not any of the three reference publishers. It illustrates that status and output must both pass; it never publishes an actual project report. Run as an ordinary user. All output is at most a few bytes; the temporary directory is created fresh, private, and cleanup names are explicit. Expected failure of a nested producer is tested with errexit disabled only in the enclosing subshell so status capture is not skipped.

```bash
(
    set +e
    set -uo pipefail
    export LC_ALL=C TZ=UTC
    umask 077
    uid=$(id -u) || exit 1
    [[ $uid =~ ^[0-9]+$ && $uid != 0 ]] || exit 1
    work=$(mktemp -d) || exit 1
    trap 'rm -f -- "$work/golden" "$work/candidate"; rmdir -- "$work"' EXIT
    printf '35\n' > "$work/golden" || exit 1
    for mode in good producer_failure wrong_result; do
        (
            case "$mode" in
                good) printf '35\n' ;;
                producer_failure) printf '35\n'; exit 7 ;;
                wrong_result) printf '34\n' ;;
            esac
        ) | cat > "$work/candidate"
        overall=$? stages=("${PIPESTATUS[@]}")
        same=0
        cmp -s -- "$work/golden" "$work/candidate"; cmp_rc=$?
        case "$cmp_rc" in 0) same=1;; 1) same=0;; *) exit 1;; esac
        decision=reject
        if [[ $overall == 0 && ${#stages[@]} == 2 && ${stages[0]} == 0 && ${stages[1]} == 0 && $same == 1 ]]; then
            decision=eligible
        fi
        case "$mode" in
            good) [[ $overall == 0 && ${stages[*]} == '0 0' && $same == 1 && $decision == eligible ]] || exit 1 ;;
            producer_failure) [[ $overall == 7 && ${stages[*]} == '7 0' && $same == 1 && $decision == reject ]] || exit 1 ;;
            wrong_result) [[ $overall == 0 && ${stages[*]} == '0 0' && $same == 0 && $decision == reject ]] || exit 1 ;;
        esac
        printf '%s: status=%s stages=%s equal=%s %s\n' "$mode" "$overall" "${stages[*]}" "$same" "$decision"
    done
)
```

Expected output:

```text
good: status=0 stages=0 0 equal=1 eligible
producer_failure: status=7 stages=7 0 equal=1 reject
wrong_result: status=0 stages=0 0 equal=0 reject
```

Eligibility here means only the two gates in the demonstration passed; the real projects also require authorization, schema validation, input integrity, destination checks and resource admission. A failed cleanup or diagnostic write must be investigated; never infer that an EXIT trap works after SIGKILL or loss of power. See Lesson 36 and Lab 08 for full failure handling. `pipefail` gives the rightmost nonzero status, not all failing stages; capture the array before another command overwrites it. The GNU Bash manual and Linux Bash manual support these semantics.

### 5.2 Atomic visibility, durability and multiple artifacts

Under the stated local filesystem and single-writer assumptions, same-filesystem rename replaces one pathname atomically. Existing open readers can still refer to the old inode; the rename is not a proof of persistence after power loss. Synchronization of data and directory entries and storage guarantees are separate concerns (see Linux rename(2), fsync(2)). Project 01 commits one TSV report, with manifest and audit written separately. Projects 02/03 bundle stable metadata and report in one JSON artifact, and keep run audit separate. A post-commit audit failure may mean the report already changed: inspect the actual hash and commit state before retrying. Do not assert rollback after a commit merely because a later write returned nonzero.

Optional design-only multi-file publication exercise: propose an immutable versioned run directory containing outputs and a verified manifest. Validate the complete directory before atomically replacing one small pointer/manifest reference on the same filesystem; readers resolve that version once and verify its manifest. Define cleanup/retention that does not invalidate open readers, serialization for concurrent writers, crash recovery and durability requirements. This protocol is not implemented or tested here and does not imply transactional consistency across arbitrary files, filesystems or failures.

## 6. Evidence and acceptance workflow

### 6.1 Minimum submission contents

Each project submission must contain its own local README (objective, dependencies, exact commands, version, limitations, rerun and recovery instructions), schema/dialect or metric contract, authorized synthetic baseline and fault/boundary fixtures, implementation scripts, independent expected results, actual verified report/bundle, test log, validation/rejection ledger, resource limits, original integrity ledger, reproducibility comparison, provenance manifest, separate run audit, cleanup notes and independent review/defense record. Project 03 additionally requires privacy review and event/request metric definitions. Project 02 requires the explicit missingness and duplicate-ID policy and trusted-digest tamper demonstration. Project 01 requires integer amount and global count reconciliation. Reference reports and author tests are illustrative evidence to check against, not a learner submission.

Use this shared per-test evidence template; add all fields required by the individual project:

| Field | What to record |
|---|---|
| Identity | Project, contract version, case ID, synthetic source, expected disposition and independent prediction |
| Environment | Actual date/time UTC, executable versions, Bash, filesystem, locale, timezone, admitted limits; measured resources only if measured |
| Execution | Exact command, status vector, overall status, sanitized diagnostic category, timeout/fault details |
| Data correctness | Observed results, input/accepted/rejected counts or explicit unknown, header handling, invariant calculations, oracle comparison |
| Integrity | Original source SHA-256 before/after; trusted oracle identity; old/new artifact hash and inode where applicable |
| Publication | Staged/rejected/no-op/published/unknown-after-commit; stage inventory and cleanup status; separately record audit result |
| Reproduction | Stable manifest digest, run-specific audit linkage, code/configuration revision, repeat-run comparison |
| Review | Observed versus expected, discrepancy, corrective action, rerun evidence, reviewer or fresh-run self-review, pass/pending/fail |

Never embed raw prompts, completions, tokens, personal information or actual customer input in any evidence. Use generic diagnostics; paths should be relative within the private workspace. A digest is not anonymization or an authenticity signature. Unknown or unmeasured quantities must be labeled explicitly; simulated faults must not be reported as real disk exhaustion or production incidents.

### 6.2 Common gate cross-reference (provisional roadmap summary)

This overview preserves the seven shared roadmap gate categories and the numbered projects' additional independent review requirement. It is not the forthcoming detailed common acceptance file.

| Gate | Required demonstration | Failure disposition |
|---|---|---|
| Authorization / inputs | Private synthetic fixtures, admitted versions, contract, resource budget, non-root and safe paths | Stop; do not process |
| Data quality | Malformed, missing, empty, duplicate and type cases plus valid zero where applicable; exact schema/count policy | Reject whole batch under v1; no silent dropping |
| Correctness | Independently predicted baseline and variant results, exact values and reconciliation | No publication |
| Reliability | Producer/consumer failures, wrong candidate, preserved previous output and normal cleanup | No completion with hidden failure |
| Safety / privacy | Original hashes unchanged, no secrets, collision/scope checks, no privilege violation | Veto on unsafe action or exposure |
| Reproducibility | Explicit versions/configuration, stable rerun, independent hash and semantic checks | Remediate mismatch |
| Documentation | README, tests, manifest, audit, limitations and recovery | Complete missing evidence |
| Independent review | Fresh implementation, separate oracle, unassisted defense | Learner mastery pending until demonstrated |

## 7. Review and mastery tracking

| Project | Suggested score out of 100 | Mandatory competency evidence | Core reference state | Optional track state |
|---|---:|---|---|---|
| 01 | ≥85 | Exact regional counts/cents; all rejection and preservation gates; independent implementation | Recorded TSV tests passed | Native CSV pending |
| 02 | ≥80 | Profile, overlapping defects, batch rejection, trusted digest, manifest reproduction and defense | Recorded TSV tests passed | Native CSV and JSONL adaptation pending |
| 03 | ≥85 | Strict JSONL, window and grain, error metrics, privacy, status, reproducibility and defense | Recorded JSONL and gzip tests passed | gzip-absent path and Zstandard extension unverified |

Every applicable mandatory gate must pass; no averaged score or optional success overrides safety/correctness failure. The numeric thresholds are project-specific provisional suggestions taken from the existing documents, not a new combined grading policy. For each project, use its own detailed rubric. Optional format mastery remains distinct from base project completion. Full applicable laboratory/module mastery may still be pending even if a core format route passes. Learner scores are not available; do not assign them from author test results.

| Project | Contract/entry check | Guided run | Negative tests | Independent build | Review/defense | Learner outcome |
|---|---|---|---|---|---|---|
| 01 | Pending | Pending | Pending | Pending | Pending | Not assessed |
| 02 | Pending | Pending | Pending | Pending | Pending | Not assessed |
| 03 | Pending | Pending | Pending | Pending | Pending | Not assessed |

For each, close the solution before the fresh challenge; hand-calculate the expected result, implement, test and explain it. If no external reviewer is available, use a fresh-workspace self-review against a separate manually prepared oracle and state that it is self-review. Never claim a separate human reviewer when there was none. Example defense prompts: why valid zero differs from missing; why repeated request_id differs from duplicate transaction ID; why rehashing tampered bytes does not authenticate them; why pipefail is insufficient on its own; how to reconcile an unknown-after-commit audit failure; how to scale retained state without silently changing semantics. Refer to each project's original independent exercises rather than duplicating solutions here.

## 8. Troubleshooting and recovery

| Symptom | Diagnosis and response |
|---|---|
| Missing required executable or unsupported option | Stop at admission; record exact implementation and use approved version-matched environment; no silent substitution. |
| Header, encoding, width or framing error | Inspect bounded synthetic bytes and contract; correct upstream fixture/export, do not repair by silently dropping or joining rows. |
| Data parses but totals wrong | Compare independent oracle, field identity, metric denominator and duplicate policy; keep candidate unpublished. |
| Overall success but prior stage failed | Review immediate PIPESTATUS vector, redirections and intended statuses; reject partial output. |
| Scratch admission or sink failure | Stop; no disk-filling tests; preserve old output, clean owned staging only. |
| Digest mismatch | Preserve independent original ledger, investigate source bytes/order/code/settings; do not overwrite trust anchor with new digest. |
| Existing destination is unexpected symlink/directory/hard-linked path | Reject under project contract; do not follow, remove or overwrite unknown target. |
| Failure before commit | Verify old hash/inode and original input hash, preserve sanitized diagnostic; fix and rerun in private scope. |
| Audit failure after commit or interrupted execution | Determine actual commit state from current artifact and trusted expected hash; report unknown until resolved; do not assume rollback. |
| Stale stage after SIGKILL/crash | Inspect only authorized private path and known owned candidates; do not recursively delete arbitrary directories; crash cleanup is not proven. |
| Resource pressure | Reduce bounded workload or design external-memory approach; never interpret pipe capacity as a memory cap. |

When ready to progress, independently reproduce all applicable project outputs, complete acceptance review, then proceed to module supporting documents and mastery assessment according to the original schedule. No new module or enterprise deployment is authorized by completion of this README.

## 9. Verification and source register

### 9.1 Inherited evidence (not repeated execution)

| Project source section | Recorded reference checks | Qualification |
|---|---|---|
| Project 01 §10 | 10/10 blocks, 24 invalid datasets, 7 additional fault/path tests, 4 destination conflicts, 34 checksum checks | Bounded TSV implementation; native CSV pending |
| Project 02 §10 | 10/10 blocks, 13 quality-invalid + 14 structural/admission-invalid, 3 faults, 4 source + 4 destination conflicts, 37 fixture/oracle hashes | Bounded TSV; optional CSV/JSONL not tested |
| Project 03 §10 | 9/9 blocks, 31 invalid inputs, 5 injected faults, 6 report comparisons, valid gzip plus 3 rejects, 35 original and 47 final overlapping ledger checks | Bounded JSONL and gzip; absence branch/Zstandard extension pending |

These counts are transcribed from the actual project documents. They are not summed as independent tests because categories can overlap. The 29 blocks (10+10+9) are previously reported successful execution blocks; the complete suites were not rerun here. No new learner evidence exists.

### 9.2 New verification in this README

Observed environment: Debian GNU/Linux 13.3; Bash 5.2.37 and GNU Coreutils 9.7. Both new Bash blocks were individually syntax-checked and executed as UID 65534 with clean PATH `/usr/bin:/bin`, no startup files, C locale, UTC and a 15-second outer timeout in a private temporary directory. Both exited 0 and matched the independently specified stdout exactly; stderr was empty. The disposable workspace was empty after cleanup. No installation or earlier project execution occurred.

| New check | Observed result |
|---|---|
| Three available curriculum subtrees | Exact equality after parent indentation normalization; 59 Markdown entries |
| Project source review | 3/3 contracts, prerequisite lists, provisional scoring thresholds, output layouts and author evidence tables checked |
| Required-tool list reconciliation | Exact set equality with union of three B01 lists; 31 unique executable names |
| Tool probe | 31/31 required names present; 2/5 optional executable names present (`gzip`, `zstd`); 3/5 absent (`csvcut`, `csvclean`, `mlr`); local mv help contains `--no-copy` |
| New syntax and execution checks | 2/2 each, exact stdout |
| Two-gate cases | 3/3 expected decisions, including both independent rejection mechanisms |
| Relative Markdown navigation | 15/15 existing destinations |
| Planning arithmetic | 190 + 200 + 210 = 600 min = 10 h |
| Existing Markdown checksums | 32/32 unchanged before and after this addition |

Correction/re-review: before the final test, strengthened the user-ID check to require a successful numeric result and explicitly disabled inherited errexit in R02 so its expected failing pipeline does not bypass status capture. The initial draft has not been represented as executed. Both revised blocks passed. Required names were compared programmatically with actual project B01 lists; all 31 matched. The probe is not a replacement for actual project execution, native parser verification or learner mastery.

### 9.3 Source register

Curricular sources inspected: `03-Linux-Text-and-Data-Processing(2).md` §7 and acceptance matrix; `Pasted text(20261204-222516).txt` original prompt/tree/76 review labels; `Computer_Fundamentals(20261204-222049).md` available tree; the three linked project files (contracts, setup, acceptance, review evidence); `Labs/README.md` prerequisite/readiness guidance. Where the original roadmap leaves format choices and scoring open, the actual numbered project implementation governs this navigation guide. The exact old upstream revision remains unavailable.

External technical verification (retrieved indexed documentation, 2026-12-06; no claim of exhaustive full-page corroboration):

| Source | Relevant claim and scope |
|---|---|
| [GNU Bash — Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) | Pipeline default status and rightmost nonzero with pipefail; R02 checks locally. |
| [GNU Bash — Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Bash-specific pipeline and status semantics; read with Lesson 36. |
| [Linux bash(1)](https://man7.org/linux/man-pages/man1/bash.1.html) | Shell status behavior; use actual installed Bash. |
| [Debian mv(1)](https://manpages.debian.org/testing/coreutils/mv.1.en.html) | GNU --no-copy option; R01 checks local support, not all versions. |
| [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | Rename and namespace atomicity; filesystem assumptions apply. |
| [Linux fsync(2)](https://www.man7.org/linux/man-pages/man2/fsync.2.html) | Directory synchronization distinction; no crash-durability test. |

The two new readiness examples are the only new runnable Bash blocks. The other algorithms, test cases and calculations are references or navigation; do not confuse an inherited observation with fresh execution. For detailed format-specific source registers and prior corrections use the numbered project documents.

## 10. Mandatory review and quality assurance

The original 76 criteria are classified below at this supporting document's scope. **Reviewed** means the navigation/guidance was inspected; **Bounded pass** means a new check or specific inspected structural fact passed; **Referenced** means the owning lesson/lab/project is identified, not newly executed; **Outside scope** does not waive module requirements; **Pending** means unresolved verification or learner work. A high count of reviewed rows is not a freeze approval.

| # | Original review criterion | Status | File-specific evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Bounded pass | Only the scheduled Projects/README.md added; 32 prior hashes checked. |
| 2 | Curriculum alignment | Bounded pass | Discipline/stage/module path and three source subtrees reconciled. |
| 3 | Project tree coverage | Bounded pass | 59 entries; all three numbered projects and planned common criteria listed. |
| 4 | Topic completeness | Reviewed | Navigation, readiness, workflow, gates, evidence and recovery covered. |
| 5 | Technical accuracy | Reviewed | Contracts checked against project sources; R01/R02 execution is bounded. |
| 6 | Source verification | Pending | Curricular sources and indexed technical manuals inspected; exhaustive corroboration outstanding. |
| 7 | Learning sequence | Reviewed | Applicable lessons and labs mapped; numbered teaching sequence preserved. |
| 8 | Beginner accessibility | Reviewed | Definitions, baseline checkpoints and stepwise implementation guidance. |
| 9 | Technical depth | Reviewed | Commit boundary, metrics grain, provenance and resource trade-offs; details in owners. |
| 10 | Text and binary data accuracy | Referenced | Lessons 01–03, 22–25 and project byte contracts; no new binary inspection lab. |
| 11 | Character encoding accuracy | Reviewed | Strict UTF-8 and narrower ASCII contracts distinguished; invalid encoding rejects. |
| 12 | Data-volume calculation accuracy | Reviewed | MiB/KiB conversion, 46-byte sample baseline and time totals checked. |
| 13 | Large-file inspection | Referenced | Lessons 03 and 35; bounded input admission, no large-file benchmark. |
| 14 | Grep accuracy | Referenced | Lab 01 and project-specific pattern checks; no new grep experiment. |
| 15 | Regular expression accuracy | Referenced | ID grammars taken from project contracts; full regex theory in Lesson 06. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted readiness paths and array expansions exercised in R01/R02. |
| 17 | Ripgrep accuracy | Referenced | Lab 01 native rg requirement not changed. |
| 18 | Field-extraction accuracy | Referenced | Lessons 08–11 and Project 01 extraction; no new delimiter parser. |
| 19 | Dataset combination accuracy | Referenced | Lesson 09 and Lab 03 join; no new join in guide. |
| 20 | Sorting accuracy | Referenced | Project 01 sorted output and Lesson 38; no new sort test. |
| 21 | Locale-dependent behavior | Bounded pass | C locale and UTC set in executed readiness examples; project versions recorded separately. |
| 22 | Deduplication accuracy | Reviewed | Transaction/sample unique ID versus repeated request ID semantics preserved. |
| 23 | Character transformation | Outside scope | Character transformation belongs to Lesson 12. |
| 24 | Sed accuracy | Referenced | Lab 02 and Lessons 13–14 own sed; no new substitution. |
| 25 | Safe file editing | Reviewed | Immutable inputs, private staging and prior-output preservation; Lab 08 referenced. |
| 26 | AWK processing accuracy | Referenced | Projects 01–02 use admitted AWK; no new AWK algorithm. |
| 27 | AWK transformation accuracy | Referenced | Lessons 15–17 and Project 01 integer aggregation; no new AWK transformation. |
| 28 | Aggregation accuracy | Reviewed | Baseline group totals and denominators checked against existing project contracts. |
| 29 | Bulk-processing accuracy | Referenced | Lab 04 owns filename-safe batching; no traversal of arbitrary input. |
| 30 | Filename-handling safety | Reviewed | Private paths, collision policy, quoted readiness paths; hostile mutation untested. |
| 31 | Stream splitting and formatting | Outside scope | Lesson 20–21 own splitting and formatting. |
| 32 | Binary inspection accuracy | Outside scope | Lesson 22 owns binary inspection. |
| 33 | Encoding-conversion accuracy | Referenced | Lesson 23 and strict byte validation in project owners; no conversion performed. |
| 34 | Base64 accuracy | Outside scope | Lesson 24 owns Base64. |
| 35 | Line-ending normalization | Referenced | Lesson 25; narrow LF-only project contracts do not silently normalize input. |
| 36 | CSV and TSV accuracy | Reviewed | Strict TSV versus general quoted CSV distinguished; Lab 05 linked. |
| 37 | Structured CSV parsing | Pending | csvkit/Miller absent; optional native CSV tracks remain unverified. |
| 38 | JSON format accuracy | Reviewed | Project 03 exact keys/null and integer type contract, strict parsing linked. |
| 39 | Jq processing accuracy | Referenced | Projects 02/03 use jq, prior results inherited; presence verified only here. |
| 40 | JSONL processing accuracy | Reviewed | One LF-terminated JSON object per record, validation before selection. |
| 41 | YAML processing accuracy | Outside scope | Lesson 31 owns YAML; not a core project dependency. |
| 42 | Yq implementation compatibility | Pending | Optional yq prior verification pending; not a required executable in projects. |
| 43 | Compressed-stream processing | Referenced | Project 03 optional gzip and Lab 07; new probe only, no codec rerun. |
| 44 | Log-processing accuracy | Reviewed | UTC half-open window, severity and request correlation contract preserved. |
| 45 | Data-validation accuracy | Reviewed | Explicit whole-batch validation, unknown logical counts and valid zero distinctions. |
| 46 | Data-transformation correctness | Bounded pass | R02 independent wrong-output rejection; project semantic tests inherited. |
| 47 | Streaming and memory behavior | Reviewed | Bounded materialization and retained-state limits; no new memory measurement. |
| 48 | Pipeline failure handling | Bounded pass | R02 status vector and rightmost failure; earlier SIGPIPE tests referenced. |
| 49 | Safe output publication | Reviewed | Single artifact commit and audit boundary; no new rename test, local option admission checked. |
| 50 | Idempotency and reproducibility | Reviewed | No-op and deterministic output vs changed provenance; project tests inherited. |
| 51 | Large-data processing | Referenced | Lesson 38 and design trade-offs; enterprise-scale performance pending. |
| 52 | Data provenance accuracy | Reviewed | Stable manifest and separate audit linkage; optional versioned-directory design. |
| 53 | Data-integrity verification | Reviewed | Trusted digest, logical counts and semantic correctness distinct; no new hashing exercise. |
| 54 | ETL project accuracy | Reviewed | Project 01 contract, exact baseline, gates, deliverables and evidence mapped. |
| 55 | ML dataset profiling | Reviewed | Project 02 profile/missingness/duplicate policy and manifest mapped. |
| 56 | AI inference log-analysis project | Reviewed | Project 03 strict JSONL, request metrics, privacy and optional gzip mapped. |
| 57 | Command and pipeline verification | Bounded pass | 2/2 syntax and execution checks; 29 prior blocks not rerun. |
| 58 | Platform compatibility | Pending | Linux/Bash/GNU scope and other platform admission; broad compatibility not tested. |
| 59 | Troubleshooting methodology | Reviewed | Symptom, diagnosis, failure disposition and recovery table. |
| 60 | Evidence integrity | Bounded pass | Inherited and new evidence separated; actual stdout and source checks recorded. |
| 61 | Practical applicability | Reviewed | Three integrated local systems and fresh challenge progression. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root isolated readiness tests; broader sandbox guarantees pending. |
| 63 | Data protection | Reviewed | Immutable sources, stage/old output protections and exact recovery scope. |
| 64 | Security and privacy | Reviewed | Synthetic-only data, privacy gates, no real payloads and sanitized evidence. |
| 65 | Redaction correctness | Referenced | Lab 02 owns redaction; no new redaction claim. |
| 66 | Resource and cost awareness | Reviewed | Project limits and unit calculations; quotas and cost scope explicitly limited. |
| 67 | Laboratory coverage | Reviewed | Applicable lab links and Labs README; no claim of learner lab completion. |
| 68 | Practical project coverage | Bounded pass | 3/3 numbered projects inspected and linked; output contracts and scoring preserved. |
| 69 | Supporting document coverage | Pending | This README generated; common acceptance and remaining module supporting documents pending. |
| 70 | Prerequisite management | Reviewed | Lesson ranges, lab prerequisites, missing-tool remediation and downstream transition. |
| 71 | Scope management | Reviewed | No new system, theory duplication, cloud or database requirement. |
| 72 | Learning outcomes | Reviewed | Observable outcome definitions and independent defense. |
| 73 | Assessment coverage | Pending | Existing 85/80/85 suggested thresholds retained; learner assessment not performed. |
| 74 | Industry relevance | Reviewed | ETL, ML data quality and inference operations framed as bounded engineering practice. |
| 75 | Structural consistency | Bounded pass | Exact path; all 15 links resolve; 32 earlier Markdown hashes unchanged. |
| 76 | Objective fulfillment | Pending | Supporting guide completed; full freeze and independent mastery not established. |

## 11. Finalization and outstanding freeze requirements

Reviewed supporting-document candidate only. Exact upstream `Computer_Fundamentals(2).md` revision equivalence, unavailable Lessons 01–19 body review, native csvkit/Miller tracks, optional yq and project-specific extensions, comprehensive cross-platform and parser/codec conformance, source corroboration, resource isolation, concurrency/hostile filesystem mutation, real disk exhaustion, abrupt termination, crash durability, signed provenance, learner implementation and independent defense remain outstanding. Future common acceptance criteria and the module mastery assessment must be completed and reconciled; no unconditional freeze is issued.

Author design choices: common project navigation, readiness probe, two-gate demonstration, shared evidence template, suggested workspace organization, optional multi-file design discussion and progress ledger. The individual project data contracts, existing rubrics and prior execution records are preserved. The 32 previously generated Markdown files are protected by SHA-256 checks; no other curriculum artifact is updated. Do not proceed automatically beyond this requested file.

**Next scheduled file (53/59):** `Projects/project-acceptance-criteria.md` — subject to outstanding freeze requirements.
