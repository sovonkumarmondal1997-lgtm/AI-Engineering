# Laboratories — Linux Text and Data Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Directory:** `Labs/` · **File:** `README.md` · **Scheduled position:** 51/59  
**Version:** 1.0 — reviewed supporting-document candidate; unconditional freeze withheld.  
**Audience:** beginner progressing toward independent Linux engineering practice.  
**Review date:** 2026-12-06.

## 1. Purpose and how to use this directory

This README is the entry point for the eight numbered laboratories. Its job is navigation, readiness, safe execution, evidence collection and mastery tracking. It does not replace the theoretical lessons, lab-specific instructions, independent exercises, project requirements or module-level mastery assessment. Follow the exact contract and commands in each linked laboratory. Where a lab has stricter resource, tool or assessment requirements, its own requirements govern.

The supplied roadmap §6 requires guided work followed by independent practice, ordinary user permissions, authorized synthetic inputs, version admission, private outputs, resource limits, independent oracles and honest evidence. This guide implements those requirements. The original attached prompt, the supplied module roadmap and the available Computer Fundamentals tree have identical normalized module subtrees: 59 Markdown files in 12 child directories. All eight numbered lab bodies are available and were inspected for this guide. The exact earlier `Computer_Fundamentals(2).md` named in the prompt and lesson bodies 01–19 are not present; curriculum revision equivalence and those lesson bodies remain unverified. The numbered files' recorded author-side tests are inherited evidence, not fresh execution or learner results.

### 1.1 Outcomes

By completing the sequence with your own evidence, you should be able to:

- Select and explain the appropriate tool for text search, transformation, aggregation, filename-safe iteration and structured data parsing.
- Predict outputs and independently reconcile records, bytes, identifiers, totals and expected failure conditions.
- Distinguish syntactic success, semantic correctness, execution status and publication safety.
- Inspect command versions and scope; stop when an implementation or dependency is unavailable rather than fabricate a result.
- Preserve source data and prior verified outputs, and retain reproducible evidence without sensitive information.
- Explain and defend an independently modified solution without relying on AI-generated answers.

## 2. Laboratory directory and learning order

```text
Labs/
├── 01-search-and-filter-source-and-log-files.md
├── 02-regex-and-sed-redaction-on-synthetic-data.md
├── 03-awk-aggregation-and-sort-deduplication.md
├── 04-safe-batch-processing-with-spaces-in-filenames.md
├── 05-csv-validation-and-quoted-field-correctness.md
├── 06-json-and-jsonl-transformation-with-jq.md
├── 07-compressed-log-streaming-and-volume-analysis.md
├── 08-failed-pipeline-detection-and-safe-output-publication.md
└── README.md
```

### 2.1 Laboratory navigation

The prerequisites below are the roadmap's main lesson ranges, not a claim that those lessons have been completed. All labs also assume upstream terminal, file-permission, quoting, streams and command-execution foundations. Individual lab entry checks add cross-references to safe publication, validation and evidence lessons where appropriate. Complete those checks even when the primary topic range is earlier.

| Lab (open the linked file) | Primary prerequisite lessons | Main competency | Planned minutes |
|---|---|---|---:|
| [01 — Search and filter source and log files](01-search-and-filter-source-and-log-files.md) | 01–07 (especially 03–07) | Search scope, regex/literal selection, status classification | 135–165 |
| [02 — Regex and sed redaction on synthetic data](02-regex-and-sed-redaction-on-synthetic-data.md) | 06, 13–14 | Restricted-grammar redaction, capture groups, leakage checks | 135–165 |
| [03 — Awk aggregation and sort deduplication](03-awk-aggregation-and-sort-deduplication.md) | 08–17 | Count, sum, mean, sorting, deduplication and join cardinality | 155 |
| [04 — Safe batch processing with spaces in filenames](04-safe-batch-processing-with-spaces-in-filenames.md) | 18–21; Module 02 find | Lossless filename boundaries and batched read-only work | 150 |
| [05 — Csv validation and quoted field correctness](05-csv-validation-and-quoted-field-correctness.md) | 26–27, 34 | Quoted CSV fields, logical records and schema validation | 165 |
| [06 — Json and jsonl transformation with jq](06-json-and-jsonl-transformation-with-jq.md) | 28–31, 34 | JSON/JSONL validation, projection, grouping and null semantics | 150–175 |
| [07 — Compressed log streaming and volume analysis](07-compressed-log-streaming-and-volume-analysis.md) | 02–03, 32–33, 35 | Compressed streams, volume, integrity and complete scans | 150–175 |
| [08 — Failed pipeline detection and safe output publication](08-failed-pipeline-detection-and-safe-output-publication.md) | 34–39; Lab 03 aggregation reuse | Pipeline failure detection and staged atomic publication | 150–180 |

**Planning total:** 1,190–1,330 minutes = 19 h 50 min–22 h 10 min for the eight lab estimates, excluding prerequisite remediation, environment provisioning, repeated attempts and projects. This is a planning sum, not measured learner time or a promise of completion. Split a lab across sessions if necessary; never skip negative tests to meet a time target.

### 2.2 Progression and ownership

```text
Upstream computer / terminal / filesystem foundations
                 |
    39 theoretical topics (read, predict, practise)
                 |
    01 Search -> 02 Redact -> 03 Aggregate -> 04 Batch
                 |
    05 CSV -> 06 JSON/JSONL -> 07 Compressed logs
                 |
    08 Reliable pipelines and publication
                 |
    Three integrated projects -> module mastery assessment
```

The numbered order is a teaching sequence, not a claim that all eight form strict technical dependencies. Remediate the relevant owning lesson before repeating a failed diagnostic. For cross-cutting reliability, revisit Lessons 34–39 before any task that validates or publishes results. Learn data formats before processing them; do not treat a text delimiter as a general CSV or JSON parser.

## 3. Environment admission and safety boundaries

### 3.1 Choose the environment

| Environment | Admission decision |
|---|---|
| Native Linux or Linux VM | Suitable if ordinary user, GNU tools, needed parser versions, sufficient private local space and authorized synthetic workspace are available. |
| WSL Linux distribution | Conditional: prefer its Linux filesystem for filesystem-sensitive tasks; do not assume mounted Windows paths behave identically. Verify permissions, rename/link behavior and LF handling. |
| Linux container | Conditional: non-root account, approved isolated runtime, no production mounts, writable private output and sufficient limits. Container isolation does not by itself establish safe host access. |
| macOS/BSD tools, BusyBox, other shells | Do not assume GNU flags or Bash arrays work. Use an authorized GNU/Linux environment or independently verify equivalent behavior, recording differences and pending tests. |
| Shared server, production host, customer repository | Not an authorized lab target. Use a dedicated synthetic-only sandbox instead. |

No root or sudo, real credentials, private customer logs, production paths, arbitrary downloads, paid API calls, GPU, database or cloud compute are required. Do not install missing software by running a copied remote script. If a required tool is absent, request approved installation via the distribution's trusted package sources or use an authorized environment. Missing native-tool practice remains pending, not passed by a fallback.

### 3.2 Tool admission matrix

These are principal tools, not a replacement for each lab's complete preflight list. Record exact implementation, executable path, version and relevant flags; do not infer versions from names. Each lab's setup block checks its additional tools. Supporting Python standard-library helpers are supplied and explained in the labs; no new Python programming prerequisite is imposed.

| Lab | Native tools / principal utilities | Missing-tool policy |
|---|---|---|
| 01 | GNU grep, ripgrep (`rg`), find, wc, sort, cmp, SHA-256 | Grep-only fallback permits partial practice; native rg mastery pending. |
| 02 | GNU grep, sed, cmp, sha256sum | Missing required tools block live mastery; use synthetic data only. |
| 03 | AWK (admitted implementation), GNU sort, uniq, join, Python 3 helper | Native AWK, sort, uniq, join required for live mastery. |
| 04 | GNU find/xargs, sort, wc, cmp, Bash, Python 3 helper | Verify NUL options and empty-set behavior; missing native tool blocks mastery. |
| 05 | csvkit (`csvcut`, `csvclean`) or Miller (`mlr`), Python 3 reference checker, wc, cmp | At least one native parser required for full mastery. Reference checker is partial practice, not a `cut` fallback. |
| 06 | jq, iconv, Bash, Python 3 reference checker | Required JSON track must execute. Native yq extension optional; keep it separately pending if absent. |
| 07 | gzip, zcat, zgrep, awk, wc; optional zstd/zstdcat, Python 3 helper | Gzip required; optional Zstandard mastery separate. |
| 08 | Bash PIPESTATUS/pipefail, awk, sort, mktemp, cmp, sha256sum, GNU mv, Python 3 helper | Verify required rename options and filesystem; no unverified copy fallback. |

### 3.3 Read-only preflight (R01)

Run this in Bash from a directory you are authorized to use. It only reports environment readiness; it does not create a lab, prove authorization, install tools or run any search on your data. The per-lab checks still apply. It is safe to print the constant names and presence of tools; do not publish private absolute paths or full environment-variable dumps.

```bash
(
    set -eu
    uid=$(id -u)
    if [ "$uid" -eq 0 ]; then
        printf '%s\n' 'STOP: use an ordinary user account' >&2
        exit 1
    fi
    printf '%s\n' 'identity=non-root'
    printf 'bash=%s\n' "$BASH_VERSION"
    for tool in grep sed awk sort uniq join find xargs wc cmp sha256sum mktemp mv timeout python3 jq iconv gzip zcat zgrep rg csvcut csvclean mlr yq zstd zstdcat; do
        if command -v "$tool" >/dev/null 2>&1; then
            printf '%s=present\n' "$tool"
        else
            printf '%s=absent\n' "$tool"
        fi
    done
)
```

Expected: non-root identity, actual Bash version, 27 tool-presence lines. Presence is not version admission. Inspect `--version` or the tool's documented version/help switch in its owning lab; AWK implementations differ. In a private local record also capture OS/distribution, shell, locale, timezone, filesystem type, available space and inode observations. Use `df -Pk .` and `df -i .` in the intended workspace; these observe current availability, not reserve resources. Do not paste system secrets or unnecessary identifiers into the evidence.

### 3.4 Resource controls and scope

| Lab | Examples of local limits (see lab for complete contract) |
|---|---|
| 01 | Guided corpus <4 KiB; independent corpus ≤64 KiB and ≤30 files; proposed 10 MiB scratch, 20 MiB free; search helper timeout 10 s. |
| 02 | 1–4,096 input bytes, 1–50 records, restricted ASCII token grammar. |
| 03 | 4,096 bytes, 100 rows, 8 groups; bounded integer values. |
| 04 | Read-only bounded per-file counts, no traversal outside synthetic tree; consult per-file and inventory limits in lab. |
| 05 | 64 KiB and 100 data rows; explicit CSV dialect. |
| 06 | 65,536 bytes and 100 records; bounded slurp, declared schema. |
| 07 | 4,096-byte compressed and decoded admission limits; cap-plus-one sentinel, decoder timeout, at least 1 MiB free scratch. |
| 08 | 4,096 input bytes, 100 records, 128-byte report acceptance gate, 1 MiB free scratch recommendation. |

1 KiB = 1,024 bytes; 1 MiB = 1,048,576 bytes. The listed limits are not cumulative system quotas and do not guarantee RSS, CPU, storage consumption or containment. Account for temporary candidates, old report, new report, fixture copies, logs and filesystem overhead. A pipe limits in-flight buffering, not total output or retained state. Do not increase the lab limits just to pass a test. Never manufacture real disk exhaustion, permission changes outside the private lab, a decompression bomb, or a privileged operation.

Every setup must create its own trusted private directory; use the setup in the lab, not a shared directory from another lab. `umask 077` and `mktemp -d` help protect new workspace contents, but are not a security boundary against a privileged or concurrent adversary. Never use `mktemp -u` as a reservation. Do not traverse links outside the authorized tree, run generated source code from Lab 01, use in-place edits on originals, or execute arbitrary user-controlled strings as shell code. Keep a single writer. A hard link or symlink can point to unexpected data; a pathname check is not a complete race-defense mechanism.

## 4. Standard learning and execution cycle

1. **Read and explain:** study the owning lesson and answer the lab entry diagnostic without AI assistance. Record gaps and remediate them.
2. **Admit environment:** confirm ordinary-user identity, authorized private workspace, tool versions, options and resource budget. Mark missing capabilities rather than proceeding blindly.
3. **Predict first:** define input scope, grammar, schema, duplicate policy and expected output; manually compute counts and sums or produce a genuinely independent small oracle before invoking the transformation. Include expected negative statuses or reason classes.
4. **Prepare:** use the exact synthetic fixture setup; capture trusted input inventory and hashes before processing. Separate input, candidate, expected and output locations. Do not rewrite the baseline after an unexpected result.
5. **Guided execution:** execute marked blocks in order and in the shell/workspace required by the lab. Inspect each status and stdout/stderr. Do not combine all blocks into an unreviewed script or apply a global `set -e` policy that changes deliberate fault tests.
6. **Fault tests:** exercise only the lab's bounded malformed copies or explicit simulations. Test both successful-but-wrong output and output from a failed command where applicable. Check previous outputs and cleanup.
7. **Verify independently:** compare exact logical records or bytes as appropriate; verify input hash ledger and expected status vector. Reconcile counts and source-to-output mappings, not just aggregate totals.
8. **Publish under lab policy:** new-name-only publication or checked same-filesystem replacement, as specifically prescribed. Do not change create-only labs into overwrite workflows. An expected failure is a passing test only when the observed gate matches and output protection is proved.
9. **Independent exercise:** close the answer key, change fixture and expected outputs independently, run tests, and defend the approach without copying. Reopen the key only for comparison after attempting.
10. **Record and review:** complete the evidence template, score with the lab's own rubric, correct defects and rerun the affected case plus positive controls. Retain approved synthetic evidence and clean only owned named temporary artifacts.

### 4.1 Verification gates and state transitions

```text
prepared -> staged -> verified -> published
              |          |
              +----------+----> rejected (no publication)
                                    |
                         preserve prior output and input
                         record observed cause and clean stage
```

The gate distinguishes scope, syntax/encoding, schema, semantics, execution success and publication. Successful processing does not authorize publication until all applicable gates pass. A valid empty result is not an error if the contract permits it. For GNU grep without early-termination options, ordinary statuses 0, 1 and 2 mean match, no match and error respectively; consult the native tool for other modes and implementations. The Bash `pipefail` result is the rightmost nonzero stage status, so capture the whole stage vector immediately. `cmp` difference and comparison trouble must not be conflated. A checksum comparison measures bytes against a trusted reference, not correctness or authenticity. See Labs 01, 06–08 and Lessons 34–39 for examples and exceptions.

### 4.2 A tiny readiness diagnostic (R02)

This standalone in-memory example requires Bash and `cat`. It does not modify any file and deliberately injects a producer failure. Predict the status vector before running. The outer subshell keeps option changes local. Use the two status captures immediately following the pipeline; other commands can replace the evidence.

```bash
(
    set +e
    set +o pipefail
    (printf 'candidate\n'; exit 7) | cat
    rc=$? stages=("${PIPESTATUS[@]}")
    printf 'default=%s stages=%s,%s\n' "$rc" "${stages[0]}" "${stages[1]}"
    set -o pipefail
    (printf 'candidate\n'; exit 7) | cat
    rc=$? stages=("${PIPESTATUS[@]}")
    printf 'pipefail=%s stages=%s,%s\n' "$rc" "${stages[0]}" "${stages[1]}"
    [[ "$rc" == 7 && "${stages[*]}" == '7 0' ]]
)
```

Expected stdout:

```text
candidate
default=0 stages=7,0
candidate
pipefail=7 stages=7,0
```

The candidate text is not a verified report. Both runs have a failed producer; only the aggregate status differs. If the result is unexpected, return to Lesson 36 and Lab 08. This short readiness check is not a substitute for the full lab failure matrix.

## 5. Lab-specific acceptance and evidence map

The following checks are anchor outcomes, not an exhaustive replacement for each lab's test suite. The expected values are fixed synthetic reference results from the lab bodies, not learner measurements.

| Lab | Guided anchor | Required negative / independent evidence |
|---|---|---|
| 01 | Two ERROR lines; literal `a.b` and regex differ; scope inventory reconciled. | Hidden/ignored scope, no-match vs missing file, partial matches with error, independent corpus. |
| 02 | Three known token fields redacted; unaffected request/severity fields retained. | Unsupported quote/case/multiline, canary leakage and over-redaction rejection, source hash, fresh corpus. |
| 03 | Group a count 2 sum 30 mean 15; b count 1 sum 5 mean 5; total 35. | Bad number rejection, valid zero, nonadjacent duplicates, key conflict, stable order and join multiplicity, independent totals. |
| 04 | Ten selected regular paths, 37 bytes total; all four guided modes reconcile exact path/count mapping. | Embedded newline and dash, empty-set policy, excluded symlinks, missing/duplicate/wrong report records, independent inventory. |
| 05 | Four logical data rows, six LF, quoted comma, doubled quote, embedded LF and string `001`. | Malformed CSV and schema violations, native parser execution, independent parsed-value comparison, input preservation. |
| 06 | Three events, two ERROR, one INFO, total 50 ms; equivalent JSON and JSONL report. | Blank/multiple values, malformed input, duplicate members/IDs, missing vs null, false/zero preservation, failed producer, independent counts. |
| 07 | 51 decoded bytes, three events, two ERROR, complete decode checked. | Truncated input, no-match policy, cap boundary, old result protection, compression math, independent corpus. |
| 08 | Three records, sum 35; previous synthetic sum 99; validated replacement or identical no-op. | Producer/transform/sink failures, successful wrong result, collisions, old reader, prior hash and inode, repeat run, cleanup and independent solution. |

Do not treat compressed byte sizes, worker invocation counts, error text, inode numbers, measured resource use or exit codes beyond the declared build-specific contract as universal constants. Record actual observations and investigate deviations. Do not change a prediction silently to agree with an observed output; keep the original, correction and reason.

### 5.1 Failure recovery checklist

| Symptom | First diagnostic | Recovery and proof |
|---|---|---|
| Command or flag missing | Confirm actual implementation and help | Record pending native gate; use only approved fallback; retest native path when available. |
| Search has fewer results | Compare intended/actual inventory, ignore and binary rules | Fix allowed scope only; re-evaluate expected records; never widen to real home or repository. |
| Redaction looks complete | Check grammar, literal canaries and unaffected fields | Reject unsupported input; use supplied negative corpus; do not claim general privacy assurance. |
| Aggregate differs | Check record counts, numeric syntax, duplicates and key order | Recompute hand oracle; rerun positive and negative cases. |
| File inventory differs | Check quoting, NUL boundaries, symlink policy and worker status | Reject incomplete mapping, not just count mismatch. |
| CSV/JSON looks valid | Check native parser/dialect, framing and schema | Reject wrong parsed values or invalid fields even if parsing returns zero. |
| Decoder returns failure after output | Inspect all pipeline statuses and decoded limit | Reject partial candidate; never trust a preview as proof of full integrity. |
| Published name exists | Inspect lab publication policy | Preserve old result; never force overwrite to pass create-only task. |
| Stage creation or write fails | Check ownership, permissions, free-space observation and status | Stop; retain previous report; remove only owned stage if safe; simulate fault rather than fill disk. |
| Hash changes unexpectedly | Compare trusted before/after ledger | Stop; preserve evidence; restore from known fixture in a new workspace, not by regenerating trusted ledger. |

A rename on the same filesystem can atomically replace one name under appropriate filesystem conditions. This is not proof of persistent storage after a crash, multi-file transactionality, exactly-once processing or concurrent-writer isolation. Do not treat cleanup traps as protection against SIGKILL or power loss. If publication has already succeeded and a later evidence write fails, record a post-commit audit failure; do not pretend the old report is still present. See Lab 08 and Lesson 37.

## 6. Evidence package and record template

Recommended **learner-owned** artifact layout (not additions to the curriculum tree):

```text
private-lab-workspace/
├── input/          # synthetic immutable inputs, actual lab paths may vary
├── expected/       # independently authored goldens
├── output/         # only verified artifacts
└── evidence/
    ├── record.md
    ├── environment.txt
    ├── input-before.sha256
    ├── input-after-verification.txt
    ├── cases.tsv
    ├── guided/
    └── independent/
```

Use the actual lab's directory names and manifest encoding. Arbitrary pathnames need a lossless NUL inventory or unambiguous format; a TSV path column or human-escaped display alone is not a raw filename manifest. Keep untrusted or malformed output separate and label it unverified. Retain only synthetic fixtures and redact incidental environment identifiers from any exported evidence. Keep original unredacted evidence private if needed for review. Avoid full logs, prompts, tokens or personal data in evidence; no real sensitive data belongs in the exercises in the first place.

Copy the following template into your own record, not into the reference document. Empty fields mean not yet demonstrated, not a pass.

```text
Lab ID / filename:
Learner run ID and timestamp (with offset):
Purpose / learning outcomes:
Authorized scope and workspace ownership:
Prerequisite checks and remediation:
OS / shell / utility executable and version / locale / timezone:
Filesystem and free-space observation / byte, record, time budget:
Input contract / allowlist / original manifest identity:
Prediction source and independent expected result:
Guided commands and observed status vectors:
Actual stdout/stderr evidence paths and comparison results:
Negative test IDs, expected/actual reason/status, outcome:
Original input hashes verified against original ledger:
Prior output identity (if applicable) and preservation result:
Published artifact identity or explicit no-publication result:
Cleanup and retained artifacts:
Independent fixture, prediction, commands, tests and explanation:
Native-tool gates completed / fallback / missing capabilities:
Known limitations / unsupported formats / unresolved cases:
Correction and re-review log (retain failed attempts):
Rubric score / mandatory gates / reviewer decision:
Next prerequisite or remediation action:
```

Suggested case ledger schema: `case_id`, `phase`, `input_identity`, `prediction`, `expected_status_or_reason`, `actual_status`, `stage_statuses`, `stdout_ref`, `stderr_ref`, `oracle_comparison`, `input_preserved`, `prior_output_preserved`, `publication_decision`, `cleanup`, `result`, `notes`. Record one row per test; use a proper structured format if fields contain delimiters or newlines. Never record a simulated status as a real OS error. Mark non-applicable gates explicitly with reason, not a fabricated zero or pass.

### 6.1 Evidence taxonomy

| Label | Meaning |
|---|---|
| Source requirement | Explicit instruction from the supplied roadmap or original prompt. |
| Documented behavior | Technical claim supported by an identified manual; not local execution. |
| Author-observed | Bounded reference-run evidence reported in the individual lab. |
| Predicted / calculated | Independently derived expected value; not an observation. |
| Simulated | Deliberate controlled fault or restricted-PATH experiment, not actual resource exhaustion. |
| Learner-observed | Actual learner command output, status and context, available for review. |
| Pending / outside scope | Missing tool, unresolved test or intentionally delegated content; no credit as pass. |

Do not infer execution from a screenshot of code, command history, an assistant claim, a copied answer key or this README's inventory. Even an authentic command transcript needs a correct oracle and authorized scope. Stable output, input integrity, and run-specific evidence are different things.

## 7. Assessment, mastery and readiness for projects

### 7.1 Preserve the lab-specific scoring rules

| Lab | Numeric rule from the actual lab | Additional non-compensable conditions |
|---|---|---|
| 01 | At least 80%, at least 70% in each category | All mandatory gates including native rg; correct scope, status, evidence. |
| 02 | At least 85/100 | Synthetic only, no leakage or in-place edits, independent corpus, source and old output intact. |
| 03 | At least 85/100 | Native tools, numerical correctness, explicit duplicate policy, fault detection, independent work. |
| 04 | At least 85/100 | Exact path/multiplicity/bytes, empty-set safety, no outside symlink traversal, independent corpus. |
| 05 | At least 80/100 | Native csvkit OR Miller execution, required rejection tests, correct parsed values, independent corpus. |
| 06 | At least 85/100 | All mandatory JSON/JSONL gates, no false/zero/null loss, correct independent totals; yq extension separately optional. |
| 07 | At least 85/100 for full track | Native gzip and applicable Zstandard gates; gzip-only track 77/90 or higher with applicable gates, full two-codec mastery pending. |
| 08 | At least 85/100 | Safe scope, correct stage statuses, old result preserved on pre-commit failure, independent run and defense, cleanup. |

These are author-designed rubric thresholds in the individual labs, not an external qualification standard. Do not average away a failed mandatory gate. A learner can study theory or complete an approved fallback without claiming full native-tool mastery. The numeric threshold and all applicable mandatory gates must pass, with evidence actually reviewed. A missing required native tool is a blocker, not a lower grade that can be offset by another lab.

### 7.2 Learner progress ledger (initial state)

| Lab | Entry checks | Guided | Negative tests | Independent | Evidence reviewed | Native/optional gates | Score | Decision |
|---|---|---|---|---|---|---|---|---|
| 01 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 02 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 03 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 04 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 05 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 06 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 07 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |
| 08 | Pending | Pending | Pending | Pending | Pending | Pending | — | Pending |

Use this as a personal record. State separately: theory completed, partial/fallback practice, required-track mastery, optional extension, or blocked. The current authoring state is eight numbered labs generated and reviewed candidates; learner execution is not assessed. No automatic promotion from author tests to learner mastery.

### 7.3 Handoff to practical projects

| Project | Primary laboratory skills reused | Evidence that should be ready |
|---|---|---|
| [01 — Linux ETL pipeline for synthetic transaction data](../Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md) | 03, 04, 05, 08; validation and manifests from Lessons 34–39 | Count/sum oracle, duplicate policy, strict TSV or approved parser, failure and publication evidence. |
| [02 — ML dataset profiling and integrity manifest](../Projects/02-ml-dataset-profiling-and-integrity-manifest.md) | 03–06, 08; integrity from Lesson 39 | Label counts, missing/duplicate semantics, trusted input hash, reproducible profile, manifest. |
| [03 — AI inference JSONL log analysis and error summary](../Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md) | 01, 02, 06–08; timestamps from Lesson 33 | JSONL schema, event vs request denominators, complete decoder statuses, independent error summary, synthetic-only evidence. |

These are instructional cross-links, not newly imposed formal prerequisite chains. Follow the project entry gates. Before attempting a project, demonstrate relevant required lab skills and resolve missing native prerequisites for that project route; if an extension is explicitly optional, retain its pending status. Do not treat lab completion as project completion. The scheduled supporting documents `Projects/README.md`, `Projects/project-acceptance-criteria.md`, module `README.md`, `command-cheat-sheet.md`, `command-recall-and-troubleshooting-drills.md`, `learning-notes.md`, `mastery-assessment.md`, `practice-questions.md` are future generation steps, not existing files in this workspace. This README does not preempt their requirements.

### 7.4 Independent oral/written defense

Answer in your own words and reproduce a small example: why a selected line is not an occurrence; why substitution success is not redaction success; why key equality is not full-record equality; why NUL boundaries do not authorize a path; why physical LF count differs from CSV records; why false, null and missing differ; why a decoder may emit data before failing; why pipefail, checksums and atomic rename are distinct guarantees. Explain one failed attempt, how you diagnosed it, what evidence changed, and what limitations remain. If unable to defend the solution, revisit the owner lab and repeat with a fresh synthetic fixture.

## 8. Author-side inventory and verification scope

The following is a source-derived register, not a re-execution of the eight suites. The individual lab files are the authoritative source for exact test definitions, author-side environment and limitations.

| Lab | Recorded author run | Native gaps / conditions |
|---|---|---|
| 01 | 10 guided blocks; 35 native search cases; 22 fallback cases; 23 independent assertions | Native rg present in reference run; learner fallback alone insufficient. |
| 02 | 10 guided blocks; 24 invalid inputs, 3 fault cases, 5 collisions | Narrow synthetic grammar only; no privacy certification. |
| 03 | 10 guided blocks; 18 invalid cases; 8 supplemental cases | Bounded integer/group contract, not universal AWK conformance. |
| 04 | 10 guided blocks; 4 mode comparisons; 6 defective-report cases | Single-owner tree; concurrent mutation not proved safe. |
| 05 | 10 reference blocks; 4 native blocks syntax-checked but pending; 21 invalid cases | Neither csvkit nor Miller installed at recorded authoring time. |
| 06 | 11 guided blocks; 31 invalid cases; 14 direct jq rejection cases | Optional native yq pending. |
| 07 | 10 native and 10 gzip-only fallback blocks; 27 native / 14 fallback rejections | Both codecs tested on reference build; learner Zstandard optional track separate. |
| 08 | 10 guided blocks; 29 publisher rejections; 3 identical-content no-op checks | Bounded single-file replacement; no crash durability claim. |

Do not sum overlapping rejection categories into a unique test count. The prior recorded tests cover particular implementations, fixtures and fault cases only. No complete re-execution of Labs 01–08 is required to read this directory guide, and none is claimed for this turn.

### 8.1 Source register

- **Curriculum inputs inspected:** `03-Linux-Text-and-Data-Processing(2).md` §6 and exact project tree; `Pasted text(20261204-222516).txt` §§3–7 and original 76 review criteria; `Computer_Fundamentals(20261204-222049).md` matching module tree. Eight linked lab files were read for lab-specific requirements, assessment and author evidence. Three linked project filenames exist; project bodies are not re-audited by this README.
- **Technical corroboration for this guide:** [GNU Bash manual — pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html), [GNU Findutils — unusual characters](https://www.gnu.org/software/findutils/manual/html_node/find_html/Unusual-Characters-in-File-Names.html), [Debian find(1)](https://manpages.debian.org/trixie/findutils/find.1.en.html), [Debian xargs(1)](https://manpages.debian.org/trixie/findutils/xargs.1.en.html), [Debian mktemp(1)](https://manpages.debian.org/trixie/coreutils/mktemp.1.en.html), [GNU grep manual page](https://man7.org/linux/man-pages/man1/grep.1.html), [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html). The relevant web search results corroborated pipeline statuses, NUL handling, grep statuses and rename semantics; mktemp manual was opened in full. Two direct GNU page retrieval attempts failed; indexed excerpts and alternative manuals were available. No claim of exhaustive source verification or all linked lab source registers being freshly re-retrieved is made. For detailed format-specific syntax and source evidence, consult the owning lab's source register.

### 8.2 New guide validation

New guide checks (actual execution in a sanitized GNU/Linux shell as ordinary user `nobody`, 10-second timeout per block): R01 and R02 passed 2/2 syntax checks and 2/2 execution checks. R01 recorded bash=5.2.37(1)-release, non-root identity and all 27 tool-presence entries; absent: csvcut, csvclean, mlr, yq. R02 matched all four predicted stdout lines exactly. R01 root-refusal branch also returned 1 with the expected diagnostic (author harness only; no lab workload run as root). All 11 relative lab/project links resolve to the intended existing files in the local curriculum tree. The eight lab names, the 76 review labels and the planning-time sum (1,190–1,330 min) were checked. SHA-256 comparison confirms all 31 previously generated module files remain unchanged. The draft incorrectly stated 25 tool entries and a 1,200-minute minimum; corrected to 27 and 1,190 respectively after counting actual entries and summing individual lab estimates. The revised checks passed. No lab suite or learner assessment was rerun.

## 9. Mandatory original-prompt review register

The original 76 labels are retained in order. **Addressed** = guide requirement reviewed and represented; **bounded pass** = actually checked within this guide; **delegated** = owning lesson/lab/project provides details, not re-audited here; **conditional** = unresolved evidence or native/environment requirement. These are not module-wide pass claims.

| # | Review criterion | Status | Evidence / scope |
|---:|---|---|---|
| 1 | Instruction compliance | Bounded pass | Only Labs/README.md targeted; exact filename and prior file integrity. |
| 2 | Curriculum alignment | Bounded pass | Three available normalized trees agree; §1. |
| 3 | Project tree coverage | Bounded pass | Eight lab links and README, 59-file module inventory. |
| 4 | Topic completeness | Addressed | All eight laboratory purposes and acceptance anchors mapped in §§2,5. |
| 5 | Technical accuracy | Conditional | Selected guide claims corroborated; exhaustive technical re-audit not performed. |
| 6 | Source verification | Conditional | §8.1 source register; direct retrieval limitations recorded. |
| 7 | Learning sequence | Addressed | Ordered progression and entry diagnostics, §§2,4. |
| 8 | Beginner accessibility | Addressed | Plain-language workflow, prerequisites and readiness checks. |
| 9 | Technical depth | Addressed | Engineering distinctions, evidence gates and failure recovery. |
| 10 | Text and binary data accuracy | Delegated | Lessons 01–03, Lab 01; data-format foundations not retaught. |
| 11 | Character encoding accuracy | Delegated | Lessons 01,23, Labs 05–06 encoding checks. |
| 12 | Data-volume calculation accuracy | Bounded pass | Planning-time sum and KiB/MiB conversions; lab calculations referenced. |
| 13 | Large-file inspection | Delegated | Lesson 03; Lab 07 complete scan vs preview. |
| 14 | Grep accuracy | Addressed | Lab 01 grep scope/status; §4.1 manual corroboration. |
| 15 | Regular expression accuracy | Delegated | Lessons 06,13–14; Labs 01–02. |
| 16 | Shell quoting accuracy | Addressed | Bash admission and safe argument boundaries, Lab 04. |
| 17 | Ripgrep accuracy | Conditional | Lab 01 rg native gate and fallback distinguished. |
| 18 | Field-extraction accuracy | Delegated | Lessons 08–09; Lab 03. |
| 19 | Dataset combination accuracy | Delegated | Lab 03 join multiplicity and expected report. |
| 20 | Sorting accuracy | Delegated | Lab 03 deterministic order; Lesson 38. |
| 21 | Locale-dependent behavior | Addressed | Locale recorded; individual lab contract governs. |
| 22 | Deduplication accuracy | Addressed | Lab 03 key versus record equality and duplicate policy. |
| 23 | Character transformation | Delegated | Lesson 12; Lab 02 transformation context. |
| 24 | Sed accuracy | Delegated | Lab 02 sed execution and negative tests. |
| 25 | Safe file editing | Addressed | No in-place input modification; publication policy §§3–5. |
| 26 | AWK processing accuracy | Delegated | Lab 03 native AWK gate. |
| 27 | AWK transformation accuracy | Delegated | Lessons 15–17; Lab 03. |
| 28 | Aggregation accuracy | Addressed | Lab 03 manual count/sum/mean anchors; project cross-links. |
| 29 | Bulk-processing accuracy | Addressed | Lab 04 processing modes and resource boundaries. |
| 30 | Filename-handling safety | Addressed | NUL inventory, escaping, authorization and symlink caveats. |
| 31 | Stream splitting and formatting | Delegated | Lessons 20–21; Lab 04 prerequisite range. |
| 32 | Binary inspection accuracy | Delegated | Lesson 22; not a new binary-inspection exercise. |
| 33 | Encoding-conversion accuracy | Delegated | Lesson 23, Lab 06 iconv admission. |
| 34 | Base64 accuracy | Delegated | Lesson 24; no new Base64 task. |
| 35 | Line-ending normalization | Delegated | Lesson 25; native utility gap not resolved. |
| 36 | CSV and TSV accuracy | Addressed | Lab 05 logical versus physical record anchors, native parser rule. |
| 37 | Structured CSV parsing | Conditional | Native csvkit/Miller execution pending; fallback not equivalent. |
| 38 | JSON format accuracy | Addressed | Lab 06 strict schema, missing/null distinction. |
| 39 | Jq processing accuracy | Delegated | Lab 06 native jq aggregation and validation. |
| 40 | JSONL processing accuracy | Addressed | Lab 06 framing and bounded materialization. |
| 41 | YAML processing accuracy | Delegated | Lesson 31 optional YAML exercise. |
| 42 | Yq implementation compatibility | Conditional | Native yq extension separately pending. |
| 43 | Compressed-stream processing | Addressed | Lab 07 both codec tracks and decoder failure. |
| 44 | Log-processing accuracy | Addressed | Lab 07 log counts and Project 03 handoff; Lesson 33 owns timestamps. |
| 45 | Data-validation accuracy | Addressed | Validation gates and lab-specific contracts. |
| 46 | Data-transformation correctness | Addressed | Independent oracle and field preservation evidence. |
| 47 | Streaming and memory behavior | Addressed | Buffer vs retained state caveat, Lesson 35. |
| 48 | Pipeline failure handling | Bounded pass | R02 actual status-vector check; Lab 08 owns complete failures. |
| 49 | Safe output publication | Addressed | Staging vs publication, create-only vs rename and limitations. |
| 50 | Idempotency and reproducibility | Addressed | Stable vs run evidence, repeat-run gates; Lesson 39. |
| 51 | Large-data processing | Delegated | Lesson 38, no large-data benchmark in README. |
| 52 | Data provenance accuracy | Addressed | Evidence template, input ledger, versions, source identity. |
| 53 | Data-integrity verification | Addressed | Trusted checksum vs semantic correctness and authenticity. |
| 54 | ETL project accuracy | Delegated | Project 01 link and reuse map; no fresh project audit. |
| 55 | ML dataset profiling | Delegated | Project 02 link and reuse map. |
| 56 | AI inference log-analysis project | Delegated | Project 03 link and reuse map. |
| 57 | Command and pipeline verification | Bounded pass | New R01/R02 checked; inherited lab runs explicitly separate. |
| 58 | Platform compatibility | Conditional | Platform admission matrix; cross-platform execution outstanding. |
| 59 | Troubleshooting methodology | Addressed | §5.1 symptom/diagnostic/recovery matrix. |
| 60 | Evidence integrity | Addressed | Evidence taxonomy and original predictions preserved. |
| 61 | Practical applicability | Addressed | Synthetic workplace-relevant tasks and project handoff. |
| 62 | Practical safety and accessibility | Addressed | Least privilege, no paid compute, fallback and resource policy. |
| 63 | Data protection | Addressed | Original inputs and prior result protection. |
| 64 | Security and privacy | Addressed | Synthetic-only, no credentials, private evidence, scope limits. |
| 65 | Redaction correctness | Addressed | Lab 02 grammar and leakage/over-redaction checks. |
| 66 | Resource and cost awareness | Addressed | Per-lab limits, free-space observations, no hard-isolation claim. |
| 67 | Laboratory coverage | Bounded pass | All eight lab bodies inspected, linked and mapped. |
| 68 | Practical project coverage | Delegated | Three project links; acceptance criteria belongs to later file. |
| 69 | Supporting document coverage | Addressed | Current README complete as candidate; eight other supporting documents pending. |
| 70 | Prerequisite management | Conditional | Prerequisite mappings present; earlier lesson bodies 01–19 absent. |
| 71 | Scope management | Addressed | Navigation not duplicate curriculum; no lab files modified. |
| 72 | Learning outcomes | Addressed | §1.1 outcomes and §5 lab-specific evidence. |
| 73 | Assessment coverage | Conditional | Exact lab rubric rules preserved; learner mastery pending. |
| 74 | Industry relevance | Addressed | ETL, profiling, log analysis relevance and limitations. |
| 75 | Structural consistency | Bounded pass | Names, paths, links and inventory checked against original tree. |
| 76 | Objective fulfillment | Conditional | Guide candidate satisfies available-source scope; freeze blockers remain. |

## 10. Finalization and freeze status

**Version 1.0 — reviewed candidate; unconditional freeze withheld.** The eight lab files and this guide form the scheduled laboratory directory (9/9 generated according to the available files). Generation is not learner completion or release approval. Outstanding requirements: exact unavailable upstream revision, missing earlier lesson bodies, required native csvkit or Miller verification, optional native yq and learner-specific tool gates, exhaustive parser/codec/utility conformance and cross-platform checks, full resource isolation, concurrent filesystem safety, crash durability and exhaustive source corroboration. Individual lab limitations remain in force. Learner evidence and mastery are pending for every lab. The remaining supporting documents and module-wide QA are separate scheduled work.

The common evidence layout, readiness diagnostic, platform matrix, failure-recovery table, progress ledger and project cross-links are author-designed consolidations; they do not alter individual lab contracts, rubric thresholds or filenames. The reported reference evidence was extracted from the existing labs. No other curriculum file was changed. Next scheduled file (52/59): `Projects/README.md`, subject to outstanding freeze requirements.
