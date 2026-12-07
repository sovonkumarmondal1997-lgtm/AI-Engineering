# Project acceptance criteria — Linux Text and Data Processing

**Version:** 1.0 | **Status:** reviewed supporting-document candidate; learner sign-off and unconditional module freeze pending

**Curriculum:** `01-Computer Fundamentals/02-Linux_Fundamentals/03-Linux-Text-and-Data-Processing/Projects/project-acceptance-criteria.md`

## 1. Purpose, authority and scope

Use this document to decide whether a completed project is acceptable on the basis of reproducible practical evidence, not whether its code looks plausible or its author has read the lessons. A gate is a mandatory, observable condition. A rubric is a separate competency score. An oracle is an independently prepared expected result against which the implementation is evaluated. A publication is the controlled replacement or creation of the designated output artifact after verification.

This is the shared acceptance document required by the original roadmap (§7, Projects). It operationalizes the seven roadmap gates and the independent implementation/review gate in the numbered projects. It does not change their contracts, scores, required commands or optional tracks. The detailed numbered project remains authoritative for its format, exact fixtures, limits, rubric and tests; the shared [project guide](README.md) explains sequencing. A conflict is a review blocker: document the discrepancy and seek an authorized correction rather than silently relaxing either requirement. No previous files are modified here.

| Project owner | Core acceptance target | Artifact |
|---|---|---|
| [01 — Linux ETL](01-linux-etl-pipeline-for-synthetic-transaction-data.md) | Validated strict TSV, exact regional count and integer cents | `output/report.tsv` |
| [02 — ML dataset profiling](02-ml-dataset-profiling-and-integrity-manifest.md) | Validated strict TSV, explicit missingness/duplicate policy, stable profile and manifest | `output/bundle.json` |
| [03 — AI inference logs](03-ai-inference-jsonl-log-analysis-and-error-summary.md) | Validated strict JSONL, event/request reconciliation and sanitized error summary | `output/bundle.json` |

Read [Labs README](../Labs/README.md) and [Lab 08](../Labs/08-failed-pipeline-detection-and-safe-output-publication.md) before sign-off. Refer to the project-specific prerequisites in Projects/README; completion of a reference example does not replace learner execution of applicable labs. Each project uses a separate private workspace; the two bundle filenames refer to separate physical files.

**Outcomes:** independently predict results, verify all applicable positive/negative cases, reconcile records, protect data, collect truthful evidence, diagnose failures, reproduce results and defend a fresh implementation. Scope excludes real customer data, database/cloud deployment, model training, production certification and unsupported optional format claims. The reference Python checkers are supplied tools, not a new programming curriculum.

## 2. Distinguish the four decisions

| Decision | Meaning | Required evidence |
|---|---|---|
| Candidate eligible for publication | All pre-commit gates for this particular run succeeded | Input admission, validated contract, stage status, independent oracle, integrity and destination checks |
| Reference implementation verified | Author exercised a bounded set of tests in a specified environment | Actual recorded author results with limitations |
| Learner core project accepted | Learner demonstrates every mandatory gate, meets applicable project rubric and completes independent review | Learner's own implementation, tests, evidence and score |
| Module frozen | Authorized finalization after all applicable original module criteria and outstanding blockers are resolved | Module-wide QA and authorized freeze decision; not implied by project acceptance |

A rejected batch can be a **passing negative test**: rejection was expected, observed, and verified to preserve the previous report and original inputs. A publication may succeed but a later audit write fail; then reconcile the commit state before issuing acceptance. Neither a printed success message nor the existence of a report is a completion criterion.

Gate states: **PASS** = evidence reviewed and meets the stated condition; **FAIL** = observed violation; **PENDING** = missing/untested/ambiguous evidence; **N/A** = demonstrably outside the selected optional track, with documented reason. G1–G8 below are all applicable to core acceptance, so N/A is not permitted for any of those eight gates. Optional extensions use their own additional checks. Missing evidence is never PASS.

```text
contract + admission --> validate all input --> transform into stage
       |                        |                        |
       +------------------------+------------------------+
                                v
                     verify statuses + oracle + hashes
                         |                         |
                       fail                       pass
                         |                         |
                  reject candidate         publish / verified no-op
                  preserve old result               |
                  record and remediate       audit + rerun + review
                                                    |
                                      all 8 gates AND score threshold?
                                             no / pending --> remediate
                                             yes --> core acceptance
```

This is a decision model; not all documentation and independent-review gates run before every rename. They are mandatory before accepting the project as learner-complete.

## 3. Shared mandatory gates

The seven roadmap categories are retained; G8 is the independent review requirement already present in the numbered projects. Gate IDs below are an author-designed shared traceability convention, not a new scoring scale.

| ID | Gate | Minimum evidence and pass condition | Failure disposition |
|---|---|---|---|
| G1 | Authorization / inputs | Private synthetic fixtures; exact source and output scope; non-root; admitted utility versions/options; contract and resource budget; safe destination | Stop before processing; do not escalate privileges |
| G2 | Data quality | Required header/keys, encoding, framing, type/range, duplicate policy and cardinality checks; expected invalid fixtures reject; valid zero accepted where applicable | Reject whole batch under v1; never silently drop or repair |
| G3 | Correctness | Separate hand-calculated baseline and independent fixture; exact values and count/sum/metric reconciliation; independently checked output | Do not publish on mismatch, even if command statuses are zero |
| G4 | Reliability | Producer, transformer, consumer/sink and semantic mismatch tests; immediate stage status vector; prior report unchanged on pre-commit rejection; normal cleanup | Reject failed candidate; investigate diagnostic/cleanup failures |
| G5 | Safety / privacy | Original hashes preserved; no real credentials, private payloads, unauthorized paths or in-place mutation; collision tests; privacy-specific checks | Veto on unsafe operation, data exposure, overwrite or privilege violation |
| G6 | Reproducibility | Record code, versions, config, locale, timezone and source identity; stable rerun and independent semantic/digest checks; separate run audit; no-op where specified | Diagnose mismatch; no acceptance until explained/corrected |
| G7 | Documentation | README, contract, fixtures, implementation, test logs, expected/actual comparisons, ledger, manifest, run audit, limitations, recovery and rerun steps | Complete missing evidence before acceptance |
| G8 | Independent review | New private-workspace implementation without copying; separate predictions; unseen test, review and independent defense as required by owner | Remain pending until practical demonstration; score alone insufficient |

### 3.1 Resource and safety admission (G1/G5)

Use the private, single-writer, non-root Linux/Bash route specified in each project. Baseline common limits from the project guide: input ≤1 MiB (1,048,576 bytes), at most 1,000 data records; fixture/test workload ≤10 MiB (10,485,760 bytes); at least 10 MiB scratch available; specified processing-stage timeout 10 seconds. Project 03 also bounds decoded bytes to 1 MiB. Record the exact project-specific limits; a free-space check is not a reservation. Do not claim these limits enforce hard RSS, CPU, aggregate elapsed time or filesystem quotas. Never deliberately fill a disk, disable protections, process secrets or use sudo to make a lab pass. Use the owner-provided bounded fault injection instead.

Run the owner's B01 admission in its own Bash environment. The common guide's probe is a convenience, not version/option verification. If GNU `mv --no-copy` is unavailable, use only a separately verified rename-only alternative consistent with the contract, or stop the track. Do not silently replace a required parser or switch to a different dialect. Record optional-tool absence as pending, not as core failure if that track is not required. Native CSV mastery in Lab 05 remains a separate requirement; core TSV project completion cannot satisfy it. See [Lab 05](../Labs/05-csv-validation-and-quoted-field-correctness.md).

### 3.2 Data and ledger semantics (G2/G3)

Physical LF counts and logical records are different quantities. Exclude the TSV header from the logical data-record count; count a JSONL record only after the declared framing/parser contract is established. For a syntactically unparseable input, record logical count `unknown` (not zero). Record `accepted + rejected = input_records` whenever a declared batch outcome and known logical count permit reconciliation. For these v1 whole-batch policies, known invalid data means accepted=0 and rejected=known batch size, not only the invalid-row count. For operational failures distinguish schema eligibility from committed records: no publication is not evidence that input was malformed. For unknown logical count, do not invent a rejected count. Never use an earlier published report to infer current-run counts.

Examples (illustrative, not measured in this document): 3 valid TSV data rows → 3 accepted, 0 rejected. One invalid row in a known 3-row batch → 0 accepted, 3 rejected, with 1 invalid row. A malformed JSONL stream whose logical count is not established → accepted=0 under rejection, rejected=unknown, logical records=unknown. A valid zero amount remains a record. For Project 03 a valid input with an empty selected window is not an empty input: accepted refers to valid input records, selected refers to time-window membership. An empty denominator has no proportion; use the owner's explicit undefined/null representation.

### 3.3 Execution and output verification (G3/G4)

Use the exact expected files supplied or manually calculated before execution. For byte-deterministic artifacts compare bytes; for JSON semantic values parse and compare types, keys and counts independently. Verify serialization and digests where the contract requires them. Do not generate the oracle using the transformation under test. Keep the oracle fixed when injecting faults. A successful pipeline can produce a wrong answer, and a failed pipeline can produce the right bytes. Under Bash `pipefail`, the overall status is the rightmost nonzero stage status, or zero if all succeed. Save `$?` and `PIPESTATUS` in one immediate assignment as shown in Lesson 36 and the project owners; any intervening command may overwrite the vector. No-match and intentional preview SIGPIPE policies in earlier labs do not authorize ignoring a failed stage in these full-processing projects.

### 3.4 Publication, recovery and provenance (G4/G5/G6)

Use a separate stage in the destination filesystem, verify it before rename, preserve the previous output on handled pre-commit failures, and check cleanup and collision behavior. Verify the existing file's digest and inode where specified, not just its name. Same-filesystem rename atomically changes a pathname under applicable filesystem conditions; this does not certify power-loss durability, concurrent-writer safety or multi-file transaction semantics. A prior open reader may still read the old inode. File synchronization and directory synchronization are separate from rename. Projects 02/03 bundle profile/summary and stable manifest into one JSON artifact; Project 01 publishes one TSV report with separate manifest. All keep run-specific audit evidence separate. If an audit fails after commit, inspect the actual artifact and reconcile before retrying; do not promise old output is unchanged after a successful rename.

Use a trusted original SHA-256 ledger, independent of the current transformation. Verify it against the original input and oracle. A digest check is evidence of byte identity against that reference, not proof of label correctness, authenticity, privacy or authorization. Matching a newly regenerated digest after editing the data is not verification against the original. Do not execute arbitrary commands or accept untrusted manifest paths; use the project's trusted fixed workspace and known files. Verify repeat-run stable fields and record separate audit IDs/timestamps; new source bytes/order can legitimately change provenance while leaving an aggregate unchanged. A deterministic serializer is not automatically a general canonicalization standard. Report actual measurements only, and document untested crash durability, locking, authenticated provenance and scaling.

## 4. Project-specific acceptance matrices

The following lists review checkpoints, not substitutes for the owners' complete test suites. Each owner specifies the fixtures, precise command behavior and expected evidence. Run all applicable required cases from the owner, even when several share a gate. Keep required core and optional tests in separate rows. An author test count is not a required learner score and must not be copied as observed evidence.

### 4.1 Project 01 — synthetic transaction ETL

Contract: strict ASCII LF TSV, header `id<TAB>region<TAB>amount_cents`, unique string IDs `t[0-9]{1,12}`, regions east/west, canonical nonnegative integer cents ≤1,000,000, 1–1,000 data rows. No quoting/multiline, CRLF or missing final LF in v1. Output sorted by region under C locale, only observed regions, no artificial TOTAL row. Verify global totals separately. See owner §3, §6–9.

| Check ID | Gates | Required case / expected result | Evidence to submit |
|---|---|---|---|
| E01 | G1,G2 | Exact dialect, authorized paths, header and bounds | Admission, schema, original ledger |
| E02 | G3 | t1 east 1200; t2 west 800; t3 east 300 → east 2/1500, west 1/800; total 3/2300 | Hand oracle, exact TSV comparison and arithmetic |
| E03 | G2,G5 | Owner's duplicate ID, malformed/negative/out-of-range amount, missing region/field, wrong header, empty/header-only, bad bytes and width cases reject | Full negative matrix, known/unknown count ledger, old output hash |
| E04 | G2,G3 | Valid zero accepted; 1,000 maximum-amount rows sum 1,000,000,000; 1,001 reject; independent fixture correct | Boundary and variant goldens |
| E05 | G4 | Producer emits correct bytes then fails; transformation/sink faults; valid-but-wrong report; pre-rename fault | Exact stage status, mismatch reason, preserved bytes/inode, cleanup |
| E06 | G5 | Symlink/dangling link, directory, hard-link and unauthorized path checks per owner | Collision cases, scope and original hash evidence |
| E07 | G6 | Identical rerun no-op; reordered input same aggregate, different source identity; stable manifest rerun | Compare report, inode, manifest and separate audit |
| E08 | G7,G8 | Fresh five-row challenge; independent implementation and unseen reviewer case | New workspace, predicted results, implementation and defense |

Worked reconciliation: 2+1=3 transactions, 1500+800=2300 cents. The report has two region rows, not three transaction rows. 1000×1,000,000=1,000,000,000, within the project's exact integer domain; do not use floating currency. Fresh challenge expected totals are in owner §8 (consult only after predicting). Optional CSV extension needs csvkit or Miller and equivalent quoted-field, type-preservation, malformed-input and oracle tests; absent/unexecuted remains pending.

### 4.2 Project 02 — ML dataset profiling and integrity manifest

Contract: owner §3 strict TSV, `id<TAB>label<TAB>text`, mandatory final LF, strict UTF-8 then printable ASCII/TAB/LF restriction, `s[0-9]{1,12}` string IDs, labels A/B, text 1–128 printable ASCII characters (not whitespace-only, no double quote), 1–1,000 records; repeat text under distinct IDs allowed. Apply the owner's precise grammar, missing/invalid rules and byte restrictions rather than inferring a general CSV or JSONL contract. Duplicate IDs after the first occurrence count as duplicate-ID rows; overlapping defects count once in the invalid-row union. Report invalid rows separately from whole-batch rejected count. See owner §3–8.

| Check ID | Gates | Required case / expected result | Evidence to submit |
|---|---|---|---|
| M01 | G1,G2 | Strict header, encoding, field width, source identity, allowed vocabulary, limits | Admission, schema and trusted ledger |
| M02 | G3 | s1 A alpha; s2 B beta; s3 A gamma → 3 records, A=2, B=1, missing/invalid/duplicate counters zero, row_valid=accepted=3, rejected=0 | Hand profile, actual AWK/jq result and independent oracle |
| M03 | G2,G3 | Missing label/text/ID, invalid label/ID/text, duplicate, overlapping defects, wrong width, invalid UTF-8, empty/header-only and other owner negatives | Exact per-field and union counts when known, batch rejection and previous bundle |
| M04 | G2,G3 | Repeat text distinct IDs and leading-zero IDs remain valid; text/row limits and valid independent fixture | Goldens; explicit string identity and boundary results |
| M05 | G4,G5 | Correct-looking producer failure, wrong profile after successful stages, other owner faults, unsafe source/destination cases | Stage vector, oracle failure, preservation and cleanup |
| M06 | G6 | Stable profile+manifest, no-op rerun and audit linkage; reorder source with same profile | Independent bundle verification, hashes, inode, versions/config |
| M07 | G3,G6 | Equal-size tampering fails trusted checksum; incorrect relabel can match a regenerated checksum but not original expectation | Original trust ledger, altered-copy results, separate semantic check |
| M08 | G2,G7,G8 | Multiline CSV comparison, fresh independent fixture(s), unseen case, review | Physical/logical distinction, documented native CSV pending, new implementation and defense |

Reconcile label_A + label_B + missing_label + invalid_label = records for structurally established rows under mutually exclusive label categories. If a row contains missing text, a missing label and a repeated ID, three counters can increase while invalid_rows increases by one. In a known three-row batch with one such row, row_valid=2 but accepted=0 and rejected=3. Do not infer population balance, annotation correctness, or model quality from a tiny histogram. Core TSV is the selected allowed roadmap route; native CSV and JSONL adaptations remain optional separate tracks, with equivalent contract and oracle tests if attempted.

### 4.3 Project 03 — AI inference JSONL log analysis

Contract: strict UTF-8 JSONL, one LF-terminated object per line, exact fields `event_time`, `request_id`, `level`, `error_code`, `latency_ms`; fixed UTC second precision, valid calendar, line ≤4,096 bytes excluding LF, `req-[0-9]{1,12}` string IDs, latency 0–1,000,000 as integer token (no decimal/exponent), restricted vocabulary; repeated request IDs permitted; INFO uses explicit null error_code, ERROR uses allowed non-null code. Validate every record before selecting the owner's half-open analysis window `[2026-01-01T00:00:00Z, 2026-01-01T01:00:00Z)`. No unexpected fields, raw payloads or raw request IDs in exported aggregate summary. Use the exact owner schema and time window; no silent normalization or invented event deduplication. See owner §3–8.

| Check ID | Gates | Required case / expected result | Evidence to submit |
|---|---|---|---|
| I01 | G1,G2,G5 | Private synthetic snapshot, exact schema and size/record/time bounds | Admission, source hashes, privacy scope |
| I02 | G3 | req-1 INFO null 100; req-2 ERROR RATE_LIMIT 200; req-3 ERROR TIMEOUT 300 → 3 events, 3 IDs, 2 ERROR, 1 per error code, 600 ms sum | Manual oracle, jq and independent parsed-value comparison |
| I03 | G2 | Malformed JSON, duplicate object keys, invalid encoding/frame/time, missing key, wrong null/code relation, wrong type, extra field and out-of-window invalid record all reject | Full owner negative matrix, known/unknown count ledger |
| I04 | G2,G3 | Valid repeat request ID, valid zero, start included/end excluded, valid empty window, maximum record/latency and independent fixture | Separate event/request counts, selected/outside reconciliation and fraction definitions |
| I05 | G4 | Failed producer/transform/sink, wrong report, pre-commit faults; if gzip selected, valid and invalid decode cases | Exact statuses, no partial publication, prior bundle unchanged |
| I06 | G5 | Source/destination collision tests, no payloads/IDs in aggregate output, canary absent from diagnostics | Sanitized privacy review and scope evidence; no real secrets |
| I07 | G6 | Bundle/manifest verification, identical-input no-op, source-order change and audit linkage; gzip equivalent summary but differing provenance if used | Independent bundle verification, old/new hashes and run ledger |
| I08 | G7,G8 | Fresh independent challenge with repeated request, boundary and malformed variants; independent reviewer or fresh-run self-review | Separate implementation, hand predictions and unassisted defense |

Baseline error-event proportion = 2/3 ≈ 66.67%; unique selected requests containing ERROR = 2 of 3. If a further INFO event for req-2 is added within the window, events=4, unique requests=3, error events=2, event error proportion=2/4=50%, requests containing error still 2/3. Neither quantity is a final customer request failure rate. If no selected events, use null/undefined as specified, not 0% or NaN. Accepted valid input = selected + outside-window records under this contract. Do not interpret summed event latencies as end-to-end request latency or token cost. Optional gzip is a separate tested reference branch, not a universal codec guarantee; learner gzip execution, gzip-absent branch and Zstandard adaptation must be evidenced separately if claimed.

## 5. Test execution and evidence workflow

1. Read owner requirements; declare the selected format, tool versions, limits and expected outputs before execution. Use an authorized, private, fresh workspace and protect independent goldens from edits by the implementation or coding agents.
2. Run admission; save input and oracle ledgers and actual version evidence. Stop at missing mandatory dependency or unsafe environment.
3. Run each required positive, negative, boundary, fault, collision and rerun case. Capture actual status vector and outputs immediately. Do not overwrite evidence of a failed test; retain it, fix the cause, and produce a new rerun record.
4. Compare exact expected values and count invariants independently. Negative test success requires the expected rejection, no inappropriate commit, old output bytes/inode unchanged where specified, original ledger unchanged and normal staging cleanup. A prior report may be absent before first publication; record that absence explicitly rather than an invented hash.
5. Reproduce in a fresh workspace with the same specified code, data and environment. Verify stable results/manifest and separate audit linkage. Document legitimate provenance differences instead of forcing equality of all audit bytes.
6. Perform independent implementation and review. Fill G1–G8, assign rubric points only from actual learner evidence, close defects, and record selected optional-track status separately.

### 5.1 Per-test record (copy once for every case)

| Field | Learner entry |
|---|---|
| Project / contract version / case ID / run ID | Pending |
| Required gate(s), core or optional, fixture relative path and trusted SHA-256 | Pending |
| Independent expected disposition, values and invariants | Pending |
| Environment (UTC start/end, Bash and native tools, locale, timezone, filesystem, free space, limits) | Pending |
| Exact command, overall status, immediate stage vector or explicit not applicable | Pending |
| Actual parsed values, input/accepted/rejected counts or unknown, header/window handling | Pending |
| Sanitized diagnostic category and simulated fault flag | Pending |
| Previous output exists? old/new SHA-256 and inode or explicit absence | Pending |
| Input and oracle hash verification; actual oracle comparison result | Pending |
| Candidate state, commit state, cleanup and audit status | Pending |
| Evidence relative paths, observed vs expected, PASS/FAIL/PENDING | Pending |
| Defect ID, correction, rerun ID, reviewer and review mode | Pending |

Suggested submission structure (local workspace, not additional curriculum files): `README.md`, `schema.md`, `input/`, `fixtures/`, `scripts/`, `tests/` (independent expected artifacts), `output/`, `evidence/` (admission, test log, manifests, ledgers, audits, limitations, review and sign-off). Never include real prompts, completions, access tokens, personal or customer data. Log synthetic identifiers only where the project permits them. Use a generic diagnostic and sanitized evidence. Preserve originals and avoid untrusted shell interpolation. A test log saying PASS without linked observed evidence is insufficient.

### 5.2 Gate review and defect disposition

| Gate | Evidence IDs / paths | Learner result | Reviewer finding / remediation |
|---|---|---|---|
| G1 | Pending | PENDING | Pending |
| G2 | Pending | PENDING | Pending |
| G3 | Pending | PENDING | Pending |
| G4 | Pending | PENDING | Pending |
| G5 | Pending | PENDING | Pending |
| G6 | Pending | PENDING | Pending |
| G7 | Pending | PENDING | Pending |
| G8 | Pending | PENDING | Pending |

Make a separate copy per project. Mark failures with impact, root cause, affected gate(s), corrective change, evidence of re-review and regression tests. A critical safety/privacy/correctness failure blocks sign-off regardless of score. Other missing evidence stays pending; do not mask it as N/A. If a change affects source contract, code or publication assumptions, rerun all affected tests, not only the test that originally failed. For an unresolved post-commit audit error record actual artifact digest and state, then recover with an authorized procedure. Crash/concurrency guarantees are not provided by these bounded projects.

## 6. Assessment and sign-off

Use the owner-specific rubric. The weights below reproduce the original documents; thresholds are their suggested thresholds, retained here as the default educational decision rule. Do not average project scores to rescue a failed gate or change weights without explicit authorization. Assign points only for demonstrated evidence in each category; the owner supplies detailed competency criteria. A partial score must be justified with evidence and identified gaps.

| Project 01 competency | Points |
|---|---:|
| Contract and prerequisites | 10 |
| Extraction and validation | 20 |
| Transformation and arithmetic | 20 |
| Failure and publication design | 20 |
| Safety and resource discipline | 10 |
| Reproducibility and evidence | 10 |
| Independent defense | 10 |
| Total | 100 |

| Project 02 competency | Points |
|---|---:|
| Contract and safe admission | 15 |
| Logical counts, missingness and duplicate policy | 20 |
| Linux implementation and error handling | 15 |
| Independent semantic and checksum verification | 15 |
| Safe publication and repeatability | 15 |
| Documentation and reproducibility | 10 |
| Independent defense | 10 |
| Total | 100 |

| Project 03 competency | Points |
|---|---:|
| Contract, prerequisites and scope | 15 |
| jq transformation and reconciliation | 25 |
| Failure handling and publication | 25 |
| Integrity and reproducibility | 15 |
| Independent implementation and troubleshooting | 20 |
| Total | 100 |

| Project | Suggested minimum | All core gates | Learner score and decision |
|---|---:|---|---|
| 01 | 85/100 | G1–G8 PASS | Not assessed / pending |
| 02 | 80/100 | G1–G8 PASS | Not assessed / pending |
| 03 | 85/100 | G1–G8 PASS | Not assessed / pending |

**Decision:** CORE ACCEPTED only when all eight gates are PASS and the learner has achieved the project's applicable threshold. A failed gate or below-threshold score requires remediation; an unverified gate or absent score stays pending. Optional pending status is reported alongside core acceptance and does not pass an optional activity. No result in this document constitutes actual learner certification.

### A01 — bounded acceptance-rule demonstration

Run this standalone block in Bash as an ordinary user. It does not access project data, write files or publish anything. The supplied gate states and scores are hypothetical; the function demonstrates the decision rule, not a validator of evidence. The eight states correspond to G1–G8 in order. Invalid evidence-state tokens (including N/A for a core gate) or invalid numeric scores are rejected as invalid inputs. The test cases intentionally include high scores with failed/pending gates, exact thresholds, a lower score and optional-track independence. Do not treat this toy decision function as an authorization or security control.

```bash
(
    set -euo pipefail
    export LC_ALL=C TZ=UTC
    uid=$(id -u) || exit 1
    [[ $uid =~ ^[0-9]+$ && $uid != 0 ]] || exit 1
    decide() {
        local project=$1 score=$2 threshold state failed=0 pending=0
        shift 2
        case "$project" in 01|03) threshold=85;; 02) threshold=80;; *) printf 'INVALID\n'; return;; esac
        if [[ $# != 8 || ! $score =~ ^(0|[1-9][0-9]?|100|unknown)$ ]]; then
            printf 'INVALID\n'; return
        fi
        for state in "$@"; do
            case "$state" in
                PASS) ;;
                FAIL) failed=1;;
                PENDING) pending=1;;
                *) printf 'INVALID\n'; return;;
            esac
        done
        if (( failed )); then printf 'REMEDIATE\n'
        elif [[ $score == unknown ]]; then printf 'PENDING\n'
        elif (( score < threshold )); then printf 'REMEDIATE\n'
        elif (( pending )); then printf 'PENDING\n'
        else printf 'CORE_ACCEPTED\n'
        fi
    }
    check() {
        local name=$1 expected=$2 actual
        shift 2
        actual=$(decide "$@") || exit 1
        [[ $actual == "$expected" ]] || exit 1
        printf '%s: %s\n' "$name" "$actual"
    }
    good=(PASS PASS PASS PASS PASS PASS PASS PASS)
    check etl_threshold CORE_ACCEPTED 01 85 "${good[@]}"
    check profile_threshold CORE_ACCEPTED 02 80 "${good[@]}"
    check inference_threshold CORE_ACCEPTED 03 85 "${good[@]}"
    check low_score REMEDIATE 03 84 "${good[@]}"
    check safety_veto REMEDIATE 01 100 PASS PASS PASS PASS FAIL PASS PASS PASS
    check pending_review PENDING 02 99 PASS PASS PASS PASS PASS PASS PASS PENDING
    check score_unknown PENDING 01 unknown "${good[@]}"
    check core_na INVALID 02 100 PASS PASS PASS PASS PASS PASS PASS N/A
    check invalid_score INVALID 01 101 "${good[@]}"
    check missing_gate INVALID 03 90 PASS PASS PASS PASS PASS PASS PASS
    # Optional track is reported independently of the core decision.
    printf 'optional_csv: PENDING (core decision unchanged)\n'
)
```

Expected output:

```text
etl_threshold: CORE_ACCEPTED
profile_threshold: CORE_ACCEPTED
inference_threshold: CORE_ACCEPTED
low_score: REMEDIATE
safety_veto: REMEDIATE
pending_review: PENDING
score_unknown: PENDING
core_na: INVALID
invalid_score: INVALID
missing_gate: INVALID
optional_csv: PENDING (core decision unchanged)
```

The last line is a separate illustrative optional-track label, not an execution test of csvkit or Miller.

### A02 — independent ledger and semantic comparison demonstration

This block creates only tiny synthetic files in a fresh private temporary directory. It shows why an equal-size changed report cannot be accepted against a trusted ledger, and why a regenerated ledger cannot establish correctness. It is not a project rerun and does not publish anything. Use only these fixed, trusted paths; never run a checksum ledger downloaded from an untrusted source.

```bash
(
    set -euo pipefail
    export LC_ALL=C TZ=UTC
    umask 077
    uid=$(id -u) || exit 1
    [[ $uid =~ ^[0-9]+$ && $uid != 0 ]] || exit 1
    work=$(mktemp -d) || exit 1
    trap 'rm -f -- "$work/expected" "$work/candidate" "$work/trusted.sha" "$work/new.sha"; rmdir -- "$work"' EXIT
    cd "$work" || exit 1
    printf '35\n' > expected
    printf '35\n' > candidate
    sha256sum candidate > trusted.sha
    sha256sum --strict -c trusted.sha >/dev/null
    cmp -s expected candidate
    printf 'baseline: trusted digest and oracle match\n'
    printf '34\n' > candidate
    [[ $(wc -c < expected) == 3 && $(wc -c < candidate) == 3 ]]
    if sha256sum --strict -c trusted.sha >/dev/null 2>&1; then exit 1; else rc=$?; fi
    [[ $rc == 1 ]]
    printf 'changed bytes: trusted digest rejects\n'
    sha256sum candidate > new.sha
    sha256sum --strict -c new.sha >/dev/null
    if cmp -s expected candidate; then exit 1; else rc=$?; fi
    [[ $rc == 1 ]]
    printf 'regenerated digest: matches changed bytes; oracle rejects\n'
)
```

Expected output:

```text
baseline: trusted digest and oracle match
changed bytes: trusted digest rejects
regenerated digest: matches changed bytes; oracle rejects
```

### 6.1 Independent defense and sign-off record

For each project, close the supplied solution and write a new implementation using the owner's fresh challenge. Predict the expected output before running, fix an unseen input or failure case without AI assistance, explain the parser/ID semantics, failure and commit state, resource trade-offs and integrity checks. An external reviewer is useful; when unavailable, the roadmap permits fresh-run self-review using a separate hand-calculated oracle. State which actually occurred. Neither an AI-generated review nor a self-reported score substitutes for practical execution. Keep reviewer-selected oracles separate from the implementation. Do not mark external human review if there was none.

| Sign-off field | Entry (learner to complete) |
|---|---|
| Project and selected core contract version | Pending |
| Learner / implementation revision / workspace identity | Pending |
| Admission and evidence location | Pending |
| G1–G8 dispositions and evidence references | Pending |
| Rubric awarded points and total | Not assessed |
| Independent review type, reviewer and UTC date | Pending |
| Optional tracks (selected, not selected, tested, pending, failed) | Pending |
| Open defects / corrective reruns | Pending |
| Core project decision | Pending |
| Learner/reviewer acknowledgement | Pending |
| Module freeze status | Withheld independently of project decision |

### 6.2 Troubleshooting and remediation checklist

| Symptom | Diagnose | Disposition |
|---|---|---|
| Parser absent or option unsupported | Actual path/version/help and exact contract | Stop required track; document optional pending |
| Counts do not reconcile | Header, framing, row union vs batch, selected/outside, event vs request grain | Reject; fix contract or implementation and rerun |
| Stage reports success but oracle differs | Expected vs actual parsed values, key ordering, number types | Reject; investigate without rewriting golden |
| Output equals oracle but upstream status nonzero | Immediate stage vector and diagnostic | Reject; repair failed stage |
| Input/old output digest changes unexpectedly | Trusted ledger, exact path, mutation, prior inode | Stop; preserve evidence; investigate; no regenerated trust anchor |
| No-op replaced inode | Compare bytes, destination and publication path | Investigate idempotency requirement; rerun |
| Scratch/timeout failure | Actual resource evidence, bounded fault flags | Reject; avoid escalating or exhausting disk |
| Audit failed after rename | Inspect actual committed artifact/digest and audit state | Reconcile; don't assume rollback or blindly retry |
| Privacy canary leaks | Review output and diagnostics, source minimization | Veto; stop, protect evidence and correct synthetic contract |
| Missing or unverifiable evidence | Reproduce actual case, record limitations | Pending, not PASS |

## 7. Reference status and source verification

### 7.1 Inherited author evidence (not rerun in this turn)

| Owner | Recorded bounded reference evidence | Unresolved track or boundary |
|---|---|---|
| Project 01 §10 | 10/10 execution blocks; 24 invalid datasets; 7 additional fault/path; 4 collision cases; 34 original fixture/oracle checksums | Native CSV extension, production guarantees unverified |
| Project 02 §10 | 10/10 blocks; 13 quality-invalid plus 14 structural/admission rejects; 3 faults; 8 path/destination conflicts; 37 original checksums | Native CSV/JSONL adaptations pending |
| Project 03 §10 | 9/9 blocks; 31 invalid datasets; 5 faults; 6 baseline/variant reports; valid gzip plus 3 invalid gzip; 35 original and 47 final overlapping checksums | Gzip-absent branch and Zstandard publisher not verified |

These counts are quoted from the inspected numbered project files. They are not fresh test outcomes, not a sum of disjoint cases, and not evidence of learner work. The common project guide's two readiness blocks also have recorded author results; not rerun here. The current new checks are in §7.3.

### 7.2 Source register

| Source | Scope in this file | Evidence type |
|---|---|---|
| Original module roadmap `03-Linux-Text-and-Data-Processing(2).md`, §7 Projects, `project-acceptance-criteria.md` | Seven gates, failure disposition, count reconciliation, optional tracks | Reopened local reference |
| `Pasted text(20261204-222516).txt` §§5–7 | 76 criteria, correction and freeze conditions | Reopened local prompt |
| Available `Computer_Fundamentals(20261204-222049).md` | Module path and tree inventory | Reopened local reference |
| Three numbered project files and [Projects README](README.md) | Exact contracts, test expectations, score weights, inherited evidence | Inspected local sources |
| [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [set builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) | `pipefail` status and `errexit` conditions | Retrieved authoritative indexed excerpts; examples locally tested where applicable |
| [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) | Atomic pathname replacement | Retrieved authoritative indexed excerpt; no new rename experiment |
| [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html) | File versus directory synchronization | Retrieved authoritative indexed excerpt; no crash test |
| [GNU Coreutils manual, SHA-2 utilities](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html) | Digest computation and check semantics | Indexed manual excerpts plus local GNU execution; no full cryptographic conformance claim |
| [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) | Sanitization, exclusion and protection of sensitive logs | Retrieved authoritative guidance excerpt |

The local curriculum sources determine the contract and assessment rules. External references substantiate technical mechanisms, not the author-designed gate labels, templates or hypothetical tests. The exact earlier `Computer_Fundamentals(2).md` revision named by the prompt is unavailable; the dated available tree matches the prompt and roadmap exactly, but this is not proof of exact revision identity. Lessons 01–19 are reported previously generated, not present for body review here. No exhaustive external-source or cross-platform conformance claim is made.

### 7.3 New author verification record

New verification environment: Debian GNU/Linux 13 (trixie), Bash 5.2.37, GNU Coreutils 9.7. Both Bash blocks individually syntax-checked and executed using `nobody`, a restricted environment and a 15-second outer timeout per block. Actual stdout matched the authored expected outputs byte-for-byte; no stderr and no residual files in each test workspace.

| Check | Actual result |
|---|---|
| A01 Bash syntax and execution | Pass; 10/10 decision assertions, plus separate illustrative optional-track label |
| A02 Bash syntax and execution | Pass; 3/3 digest/semantic stages including equal-length alteration and regenerated-ledger counterexample |
| Original project rubric comparison | 3/3 sets of category names/weights match; each sums to 100; thresholds 85/80/85 retained |
| Available curriculum trees | 3/3 identical module subtrees, 59 Markdown files scheduled |
| Relative Markdown links | 8/8 occurrences resolve (7 unique destinations) |
| Original generated Markdown integrity | 33/33 preexisting files compared by SHA-256, unchanged |
| Previous project suites | Not rerun; inherited results in §7.1 only |

Review adjustments: explicit core-gate N/A rejection, separate unknown-score and pending-evidence decisions, clarification that post-commit audit failure differs from pre-commit rejection, precise owner-specific ID/text/line/time bounds, and a separate optional-track label in the hypothetical decision example. No observed test failure in the two executable draft blocks. All final executable blocks rechecked after textual refinements. The two examples, eight gate IDs, evidence templates, check IDs and sign-off ledger are author-designed; the project contracts, scoring weights and suggested thresholds are inherited. No learner scores assigned.

## 8. Mandatory review register (76 original criteria)

Review states concern this supporting document only. “Referenced” means the numbered lesson/lab/project owns the technique; no fresh proof of that technique is implied. “Reviewed” means textual/contract consistency checked; “Bounded pass” means the new stated test or structural check passed; “Pending” means unresolved; “Outside scope” means the criterion is not newly implemented by this file. The original module-wide requirement is not waived.

| # | Review criterion | Status | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Reviewed | Single requested supporting document; original roadmap and prompt reopened. |
| 2 | Curriculum alignment | Reviewed | Module placement and existing lesson/lab prerequisites retained. |
| 3 | Project tree coverage | Bounded pass | Three available trees identical; 59 Markdown entries; 3 numbered projects inspected. |
| 4 | Topic completeness | Reviewed | Seven roadmap gates plus independent review, test matrices, evidence and sign-off. |
| 5 | Technical accuracy | Reviewed | Project contract, rubric and technical statements checked; bounded local examples only. |
| 6 | Source verification | Reviewed | Authoritative indexed sources and local owner evidence separated; exhaustive corroboration pending. |
| 7 | Learning sequence | Reviewed | Admission, guided execution, testing, reproduction and independent review sequence. |
| 8 | Beginner accessibility | Reviewed | Definitions, worked reconciliation and decision examples. |
| 9 | Technical depth | Reviewed | Commit boundaries, trust, evidence and failure-state semantics; no new platform design. |
| 10 | Text and binary data accuracy | Referenced | Owners specify narrow byte contracts; no new binary inspection. |
| 11 | Character encoding accuracy | Referenced | Owner strict encoding checks and negative cases mapped. |
| 12 | Data-volume calculation accuracy | Reviewed | MiB and record-count arithmetic; physical vs logical count distinction. |
| 13 | Large-file inspection | Referenced | Lesson 03 and bounded project admission; no large-file experiment. |
| 14 | Grep accuracy | Referenced | Lab 01 and owner scope; no new grep demonstration. |
| 15 | Regular expression accuracy | Referenced | Exact owner ID grammars; no new regex claims. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted temporary paths and arguments in A01/A02 tested. |
| 17 | Ripgrep accuracy | Referenced | Lab 01 owns ripgrep; no new native verification. |
| 18 | Field-extraction accuracy | Referenced | Project 01 strict TSV field extraction and validation. |
| 19 | Dataset combination accuracy | Referenced | Lesson 09 and Lab 03 own joins; no new join test. |
| 20 | Sorting accuracy | Referenced | Project 01 sorted output and Lesson 38; no new sort test. |
| 21 | Locale-dependent behavior | Bounded pass | LC_ALL=C and TZ=UTC in both new examples. |
| 22 | Deduplication accuracy | Reviewed | Duplicate transaction/sample IDs vs repeated request correlation distinguished. |
| 23 | Character transformation | Outside scope | Lesson 12 owns tr; no transformation exercise here. |
| 24 | Sed accuracy | Referenced | Lab 02 and Lessons 13–14 own sed. |
| 25 | Safe file editing | Reviewed | Immutable original, staging and prior output preservation required. |
| 26 | AWK processing accuracy | Referenced | Owner AWK implementation results inherited, not rerun. |
| 27 | AWK transformation accuracy | Referenced | Project 01 exact aggregation and Project 02 profile. |
| 28 | Aggregation accuracy | Reviewed | Baseline sums, label reconciliation and event/request denominator checks. |
| 29 | Bulk-processing accuracy | Referenced | Lab 04 owns safe batching. |
| 30 | Filename-handling safety | Reviewed | Trusted private paths and collision tests; hostile races unverified. |
| 31 | Stream splitting and formatting | Outside scope | Lessons 20–21 own splitting/formatting. |
| 32 | Binary inspection accuracy | Outside scope | Lesson 22 owns binary inspection. |
| 33 | Encoding-conversion accuracy | Referenced | Encoding validation in owner tests; no conversion performed. |
| 34 | Base64 accuracy | Outside scope | Lesson 24 owns Base64. |
| 35 | Line-ending normalization | Referenced | Narrow LF contracts; Lesson 25 owns normalization. |
| 36 | CSV and TSV accuracy | Reviewed | TSV core and native quoted CSV extension not equated. |
| 37 | Structured CSV parsing | Pending | Native csvkit/Miller not verified; separate track. |
| 38 | JSON format accuracy | Reviewed | Project 03 exact keys/types/null rules mapped. |
| 39 | Jq processing accuracy | Referenced | Projects 02/03 jq evidence inherited, not rerun. |
| 40 | JSONL processing accuracy | Reviewed | Strict LF JSONL, all-row validation before window selection. |
| 41 | YAML processing accuracy | Outside scope | Lesson 31 owns YAML. |
| 42 | Yq implementation compatibility | Pending | Optional yq verification remains outstanding; not a core project gate. |
| 43 | Compressed-stream processing | Referenced | Project 03 gzip branch evidence inherited; absent branch and zstd pending. |
| 44 | Log-processing accuracy | Reviewed | UTC window, severity, event and request-grain metrics preserved. |
| 45 | Data-validation accuracy | Reviewed | G2 explicit schema, reject policy, known and unknown counts. |
| 46 | Data-transformation correctness | Bounded pass | A02 baseline and wrong-value independent comparison; prior project tests inherited. |
| 47 | Streaming and memory behavior | Reviewed | Bounded admission not hard memory quota; owner retained-state limitations. |
| 48 | Pipeline failure handling | Reviewed | G4 stage vector and rightmost failure; no new pipeline fault exercise. |
| 49 | Safe output publication | Reviewed | Single-artifact commit, pre/post-commit distinction; no fresh rename test. |
| 50 | Idempotency and reproducibility | Reviewed | Stable rerun, no-op, identity and audit separated. |
| 51 | Large-data processing | Referenced | Lesson 38; no enterprise-scale benchmark. |
| 52 | Data provenance accuracy | Reviewed | Stable manifest and run audit linkage; unsigned provenance limitation. |
| 53 | Data-integrity verification | Bounded pass | A02 trusted digest, equal-size alteration and regenerated-ledger counterexample. |
| 54 | ETL project accuracy | Reviewed | Project 01 E01–E08 mapped to owner contract and rubric. |
| 55 | ML dataset profiling | Reviewed | Project 02 M01–M08 mapped to owner contract and rubric. |
| 56 | AI inference log-analysis project | Reviewed | Project 03 I01–I08 mapped to owner contract and rubric. |
| 57 | Command and pipeline verification | Bounded pass | 2/2 Bash syntax and execution examples; 29 earlier project blocks not rerun. |
| 58 | Platform compatibility | Pending | Single GNU/Linux environment; other tools/platforms not verified. |
| 59 | Troubleshooting methodology | Reviewed | Diagnostic/remediation table and post-commit recovery disposition. |
| 60 | Evidence integrity | Bounded pass | Inherited results separated from new actual stdout and illustrative score cases. |
| 61 | Practical applicability | Reviewed | Operational acceptance, review and remediation applicable to three synthetic projects. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root private bounded execution; no actual disk exhaustion. |
| 63 | Data protection | Reviewed | Original ledger, old output protection, failure recovery; A02 disposable copies only. |
| 64 | Security and privacy | Reviewed | Synthetic-only privacy veto, sanitized diagnostics, no untrusted manifests. |
| 65 | Redaction correctness | Referenced | Lab 02 owns redaction; no new redaction certification. |
| 66 | Resource and cost awareness | Reviewed | Exact owner admission limits and resource measurement limitations. |
| 67 | Laboratory coverage | Reviewed | Labs guide and applicable Lab 05/08 linked; learner mastery not certified. |
| 68 | Practical project coverage | Bounded pass | 3/3 projects mapped; original rubric names and weights verified. |
| 69 | Supporting document coverage | Reviewed | Requested common acceptance file completed; six supporting files remain. |
| 70 | Prerequisite management | Reviewed | Existing prerequisites preserved; dependency remediation and fresh-workspace review. |
| 71 | Scope management | Reviewed | No repeated full implementations, model training, production infrastructure or regrading. |
| 72 | Learning outcomes | Reviewed | Observable gate outcomes and independent demonstration. |
| 73 | Assessment coverage | Bounded pass | All three rubrics sum to 100; ten illustrative acceptance-rule cases passed; learner pending. |
| 74 | Industry relevance | Reviewed | Release gate, evidence and independent review applied to local engineering practice. |
| 75 | Structural consistency | Bounded pass | Exact scheduled filename; 8 relative link occurrences (7 unique destinations) resolve; 33 earlier file hashes unchanged. |
| 76 | Objective fulfillment | Pending | Supporting framework delivered; module freeze, learner implementation and unresolved blockers remain. |

## 9. Finalization and outstanding freeze requirements

This shared acceptance framework is prepared as a reviewed candidate at the exact scheduled path. It does not certify any learner project, resolve native CSV/yq verification, prove optional extensions, or freeze the module. Outstanding: exact named upstream revision; unavailable Lesson 01–19 body review; native CSV and optional yq executions; project optional adaptations and absent-codec branch; exhaustive cross-platform, parser and codec conformance; production resource isolation, hostile concurrency, actual disk exhaustion, abrupt termination, crash durability, authenticated provenance; comprehensive source corroboration; learner evidence and final module review. Six supporting documents remain in the reported sequence after this file. Resolve all applicable blockers through documented correction and re-review, and obtain explicit freeze approval under the original prompt. Do not modify earlier files or this candidate after authorized freeze without permission.
