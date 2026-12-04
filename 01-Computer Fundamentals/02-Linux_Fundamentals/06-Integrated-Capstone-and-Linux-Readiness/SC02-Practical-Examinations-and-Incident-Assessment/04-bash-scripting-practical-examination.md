# 04 — Bash scripting practical examination

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `06-Integrated-Capstone-and-Linux-Readiness/`  
**Subcategory:** `SC02-Practical-Examinations-and-Incident-Assessment/`  
**Scheduled file:** 06/10 · **Version:** 1.0 candidate · 4 December 2026  
**Status:** proposed assessment contract; no learner result. Use for independent assessment only after examiner approval and admission. This document is not a complete solution.

## 1. Purpose and outcomes

This examination evaluates whether you can independently translate a small operational problem into a reliable Bash program, test it against unfamiliar inputs and failures, debug another script and explain the engineering decisions. It is not an exercise in remembering command syntax or building the most complex script possible. It follows the [command-line practical examination](03-command-line-practical-examination.md) and complements both capstones.

By the end of an accepted independent attempt, demonstrate:

- Requirements decomposition, a precise CLI and data contract, interpreter and dependency selection, and a justified control-flow plan.
- Correct parameter and option handling, conditions, loops, functions, local variables, quoting, status capture, appropriate arrays, arithmetic and command substitution; demonstrate a required feature separately if it does not fit the main script.
- Reliable text/structured-data processing with complete validation, deterministic results and independent semantic and checksum verification.
- Secure workspace boundaries, no implicit execution of input, explicit producer/consumer failure handling, bounded work, temporary file lifecycle and preservation of existing good results.
- Positive, negative, repeated and unseen-input testing; independent debugging and defense; reproducible usage, failure and recovery documentation.

These skills support data pipelines, job wrappers, software build automation, MLOps artifact handling, platform preflight checks and operational support. They do not certify production experience or teach Python, enterprise orchestration, model training, remote infrastructure deployment or advanced AI frameworks.

## 2. Admission, prerequisites and preparation

Before a timed attempt, review P0–P6 and the applicable upstream mastery gates described by the module roadmap. Review [capstone A](../SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md), [capstone B](../SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md), the [acceptance rubric](../SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md), and [evidence template](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md). The capstone rubric supplies common vetoes and evidence language; this exam has its own S01–S07 scoring. Neither the CLI exam nor the capstones can substitute for independent scripting evidence.

| Prerequisite | Required demonstration or record before attempt | Targeted revision if missing |
|---|---|---|
| P0 / Module 00 | Authorized non-root workspace; boundaries, versions, reference permissions, limits, backup/recovery plan | Admission, safe commands, progress gates |
| P1 / Module 01 | CLI, expansions, streams, parameters, functions, loops, reliable runner, independent failure and cleanup evidence | Lessons 30–42, Labs 06–07, runner project and exact paths in Appendix A |
| P2 / Module 02 | Effective identity, file modes and parent traversal, capacity and independent restore | Permissions, integrity, restore labs |
| P3 / Module 03 | Delimiter contracts, independent counts/aggregation, parser failures, deterministic ordering, staging and manifests | TSV/CSV distinction, AWK, pipeline and manifest lessons |
| P4 / Module 04 | Understand remote-shell quoting, approved endpoints, trust and transfer verification | Remote command lesson and upstream verified remote exercises; no new live SSH task here |
| P5 / Module 05 | Bounded owned jobs, timestamps, elapsed time, resource scope, verified cleanup | Owned process and recovery exercises |
| P6 | Independent replay, reference declaration and original evidence provenance | Evidence register and unseen variant |

Record each actual evidence ID and outcome, not a checkmark for reading. Prior mandatory live competencies that are blocked remain blocked at stage level. Examiner may authorize local practice while upstream blockers exist, but may not declare unconditional acceptance. A missing earlier required live SSH assessment is not remedied by this local scripting exam.

### 2.1 Preparation outside the independent examination

Review your own *different* upstream runner and explain it without notes. Study manuals, then use fresh unrelated toy inputs to recall and test mechanisms. Do not use the assessment packet or its data during preparation. Do not bring a solved script into the exam.

| Revision activity | What to explain or demonstrate independently on unrelated practice data |
|---|---|
| Interpreter and variables | Shebang versus explicitly invoking Bash versus sourcing; local variable, exported value, child environment; empty versus unset; command substitution strips trailing newlines; return status versus returned text |
| Parameters and options | Positional arguments, shift, quoted argument vector, getopts missing/unknown option behavior and option termination; document what input forms you support |
| Control flow and functions | Choose conditions, loop bounds, functions and local names. Explain an appropriate use of indexed or associative arrays; avoid unnecessary features. |
| Failure semantics | A consumer can succeed after a producer fails; pipefail changes aggregate status, not output validity. Explain why errexit is context-dependent and why unset-variable handling needs intentional defaults. Distinguish legitimate no-match status from actual error. |
| Safety and publication | Explain private parent ownership, exact target check, restrictive umask, staging, single writer, old-good preservation, scoped trap cleanup and limits on signal handling. Atomic rename is not crash durability. |
| Data and verification | Explain why a simple delimiter parser works only under a restricted contract; choose format-aware parser for unrestricted CSV/JSON. Use manual small oracle and independently compare expected content and digest. |
| Debugging | Read a short unrelated broken script, predict the behavior, isolate the issue and add a regression test. Use syntax check and optional static check; trace only synthetic nonsecret data. |

Permitted preparatory reference names: `bash -n`, `bash -x`, Bash `help`, `man`, `command -v`, ShellCheck if already approved, GNU tool help. These identify mechanisms, not solution sequences. Recall → consult → predict → run → observe → explain. If unable to explain the behavior, revise the relevant original lesson and attempt an unrelated fresh example before independent assessment.

## 3. Examination conditions

### 3.1 Proposed timing

| Phase | Minutes | Outcome |
|---|---:|---|
| Examiner preflight and fixture preparation | outside timed build | signed scope and tested fixture/oracle, versions, recovery and holdout |
| Requirements, CLI and flow plan | 15–20 | S01 contract and decision record |
| Implement core validation and reporting | 40–50 | S02–S03 draft |
| Safety, failure handling and publication | 25–30 | S04–S05 controls |
| Behavioral tests and separate debugging task | 30–40 | S06 independent evidence |
| Usage and handoff documentation | 10 | S07 reproducibility record |
| **Independent build total** | **120–150** | script and independent tests |
| Technical defense and short fresh variant | **20** | final S01–S07 defense and replay |

These are proposed roadmap-aligned timeboxes, not empirically validated deadlines. Examiner may preapprove extensions, split sessions, accessible text tools or pauses without providing a solution. Stop for hazards or an unavailable dependency. Document reason and actual elapsed time; never trade safety for speed. A full pilot must validate workload and time before formal grading.

### 3.2 Permitted references and integrity

| Permitted in the independent attempt | Prohibited in the independent attempt |
|---|---|
| Installed manual/help pages, version-matched approved official documentation offline or on separate approved reference device | AI assistants, coding agents, AI-generated commands, code, tests, debugging answers or external solution assistance |
| Approved syntax-only personal reference notes; examiner's task brief and data contract; non-generative editor and optional approved local ShellCheck | Solved labs or capstones, copied scripts, worked task recipes, network search solutions, hidden test/oracle access or editing evaluator tests |
| Requirements/safety/accessibility clarification; recording source names and purpose | Hints supplying implementation steps or expected hidden results; disabling checks, altering fixtures to pass, changing success criteria after seeing output |

No unknown supplied shell file may be executed or sourced. A supplied debugging file is text until inspected and approved for the private lab; if unsafe, document and correct a copy before running. Never use credentials in arguments, trace output or logs. Safety interventions override independence timing. Substantive hints mean guided work (E-LIVE-G); record and redo on a fresh independent variant. Self-assessment is practice with limitations unless independent replay and review can substantiate the claims. Keep the examiner's oracle, undisclosed fixture and debugging cause outside the learner workspace. After attempt, explanations and targeted remediation may be supplied, but the next attempt uses a new variant.

### 3.3 Supported environments and tool admission

| Environment | Permitted scope | Limitation |
|---|---|---|
| Native Linux ordinary user or disposable VM | all required local scripting operations in private root | no primary-host administration; VM snapshot is not independent backup |
| WSL 2 | private Linux filesystem and Bash if verified | avoid Windows-mounted paths for mode tests; signal and filesystem behavior must be verified |
| Unprivileged isolated container | same local tasks if process, path, filesystem and limits are suitable | shared kernel; not a host-administration or multi-host credential test |
| Windows shell without Linux compatibility, incompatible utility set, unavailable permitted execution | conceptual preparation only | required live scripting tests remain blocked; no substitute score |

Admit Bash (record installed version), an editor, GNU coreutils or verified equivalents (stat, wc, sort, cmp, sha256sum, mktemp, mv, timeout where supported), GNU grep/sed/awk as chosen, and appropriate trusted inspection utilities. Verify actual executable resolution and version-specific flags. No installation from unknown repositories, no required ShellCheck purchase or installation. A missing optional static checker is documented, not a waiver of behavioral tests. jq/CSV-aware tools are optional preparation or approved alternative variants; the default task is intentionally strict ASCII TSV. No paid model/API, GPU, public server or external network is required. An optional remote extension is not a substitute for the main exam and cannot change its score.

### 3.4 Authorized workspace and limits

The examiner creates a fresh private Linux directory, with a separate trusted outer sandbox and a normal test UID. The path supplied as `EXAM_ROOT` is a trusted examiner-controlled absolute canonical path, not learner/user input to be trusted blindly. The examiner verifies ownership, real directory parents, no unexpected links or mounts, permissions, private access and that every authorized fixture is under the intended root. Only the examiner sets this environment variable; the script must refuse absent or inconsistent admission. No adversarial concurrent modification, other writers or public access are admitted. This is a scoped instructional boundary, not race-proof untrusted multi-tenant filesystem confinement. The outer sandbox supplies isolation; name checks alone do not establish it.

```text
private-exam-outer/                 # examiner-created and authorized, not primary host
  candidate-root/                   # EXAM_ROOT, owned private real directory
    input/                          # read-only-by-contract synthetic regular files
    output/                         # one known-good report and authorized staged files
    scripts/                        # candidate source and reviewed debug copy
    logs/                           # separately captured bounded diagnostics
    evidence/                       # private learner evidence and versioned test records
  outside-candidate-sentinel/       # examiner-owned synthetic boundary-test objects
```

The hidden oracle and held-out input are not in this tree until released. Do not create a new curriculum folder; this is a suggested temporary examination layout. Source fixtures may be read by the candidate but must never be edited; examiner retains original copy, content digest and independent restore path. Input and output parents are distinct real directories on a verified local filesystem and stay fixed; do not use NFS or other network-backed mounts for the publication exercise. Only one candidate process publishes a particular report. Fresh fixture IDs distinguish attempts. The examiner checks free capacity and inode headroom before admission; document actual enforced limits where available.

| Resource | Proposed ceiling per invocation | Stop condition |
|---|---|---|
| Input | 1 MiB, at most 1,000 data records | size/format unknown or over cap |
| Output and logs | at most 16 MiB total generated artifacts per attempt; examiner monitors cumulative usage | insufficient headroom or unexpected growth |
| Workload | one light job, no parallel worker pool, 30 s elapsed per normal run | timeout, no progress, uncontrolled child |
| Memory | working target ≤128 MiB, actual admitted guest/process limits where supported | budget cannot be supported safely or pressure increases |
| Interrupt trial | examiner-controlled owned child and short pre-publication delay; supervisor deadline | unverified process identity, no recovery or unexpected children |
| Network/GPU | none for default exam | any unapproved connection or hardware operation |

Ceilings are not proof of enforced quotas. Examiner uses a bounded supervisor, captures child identity and reaps owned children; a timeout utility alone is not universal descendant cleanup. Never intentionally exhaust memory, fill disk, stress a shared CPU or change host security settings.

### 3.5 Operation cards and stop rules

| Class | Operation | Preconditions / verification / recovery |
|---|---|---|
| O | inspect own environment, modes, size, script, hashes, scoped job | known target and version, minimal output; record status; no escalation for denied read |
| W | write script, stage output, publish report, create owned temporary artifact | exact private path, original preserved, single writer, backup and free space verified; check output+status+scope; cleanup exact owned stage only |
| W | permission-denial fixture | examiner prepares private owned fixture and records mode, non-root test only, parent scope verified; restore exact prior mode, compare bytes |
| W | stop controlled job | supervisor knows own child and start context; graceful bounded stop, wait and confirm exit; recover only known run staging |
| N/P | remote or privileged action | not needed or permitted in default exam; defer to previously admitted upstream exercises |
| X | broad removal/signalling, host mutations, arbitrary eval/source, disable trust/security, public traffic, raw-device writes | prohibited; stop, contain/escalate and record veto |

The learner must document actual operation cards with purpose, effect, permission, authorized scope, bounds, backup, expected output, independent verification, stop, rollback and cleanup using File 08. If any path, job or fixture differs from the admitted inventory, stop before mutation. Do not modify fixture permissions yourself to make a negative test succeed. No retry of an uncertain publication until its result has been inspected.

## 4. Independent assessment packet — main problem (unseen values)

### 4.1 Engineering brief

A small laboratory asset-usage report needs to be generated reliably from a synthetic tabular inventory. Implement a Bash entrypoint that reads a named input, filters a selected group, creates a deterministic report with per-row computed amounts, record counts, a total and source integrity metadata, and publishes it only after success. Provide a dry-run mode, useful errors, failure recovery and reproducible tests. The content and failure fixtures are examiner-supplied, fresh and different from Capstone A. Do not develop an AI model, application service or advanced programming framework. Design a simple architecture; use the data utilities best suited to the stated contract.

```text
CLI + trusted lab admission → dependency and argument checks
          ↓
Immutable synthetic TSV → complete validation → deterministic selected records
          ↓                          ↓
       source digest             counts and integer total
          └─────────────→ report contract and independent validation
                               ↓
                       private staged output
                       ↓                  ↓
                  success             failure / interrupt
                       ↓                  ↓
                  publish once       old-good preserved + evidence + cleanup
```

The diagram describes required outcomes, not a shell implementation. Define your own function boundaries, commands, loop and status strategy. Before coding, write a plan with responsibilities, expected failure paths, what must remain unchanged and how to verify independently.

### 4.2 CLI contract (proposed, lock before attempt)

Required entrypoint `inventory-report.sh` under `scripts/`, Bash interpreter explicitly declared. The following are interface requirements, not implementation examples. The examiner supplies actual filenames and values only at the start; all operands are literal data.

| Interface element | Behavior |
|---|---|
| `-h` | help alone; stdout usage and status 0, no reads of fixtures or writes |
| `-i NAME` | exact input basename under admitted input directory |
| `-g GROUP` | exactly `compute` or `storage` (case-sensitive) |
| `-o NAME` | exact report basename under admitted output directory |
| `-n` | optional dry-run; validate complete input, compute intended summary and identify target, no writes or publication |
| Other/missing/duplicate options, trailing operands | reject with actionable stderr, nonzero; no publication |
| Execution | normal invocation produces one validated report; documented status summary on stdout, diagnostics on stderr; no implicit output to arbitrary location |

Flags may be in any order; `-h` cannot be combined with other flags. Basenames are 1–80 ASCII bytes from letters, digits, spaces and the literal characters `._-[]*?$;` (examiner supplies safe synthetic examples, including a leading dash). No control characters, slash, backslash, empty name, `.` or `..`; allow no leading/trailing space to keep the contract simple. Filenames containing metacharacters are not shell code; quoted argument handling is required. A value beginning with `-` must work as the required argument to `-i` or `-o`. No operands after options; the examiner states how it tests option termination. Input and output names are independent basenames; reject nonregular, symlinked or multiply linked inputs/targets under this policy, even when the symlink would resolve within scope. Existing destination may be absent or an approved regular single-link file only; do not follow symlinks or write through hardlinks. The examiner establishes stable parent directories and excludes concurrent mutation by laboratory policy and isolation. This is not an OS-level directory lock. Do not claim a general TOCTOU defense.

`EXAM_ROOT` is set by the examiner. The script must reject missing root or invalid fixed parent directories before any mutation, and check exact file types and path policy. It must not load configuration via `source` from untrusted data. Environment variables are data; the admitted environment has a verified trusted PATH. Use a predictable C locale for sorting and validation of this ASCII contract; avoid modifying persistent shell files. The examiner may run from an unrelated working directory. Document supported Bash and utility versions, current-directory assumptions (none for normal invocation), expected file modes and exit behavior. Help can succeed without data or root. On preflight failure report nonzero with no writes to the output.

### 4.3 Data contract (default packet)

Input is a nonempty ASCII TSV file with LF endings, final LF required, one header and 0–1,000 data records. Header-only is valid and represents zero records; zero-byte file is invalid. No CR, NUL, blank record, quotes/escape syntax, extra columns, embedded delimiters, non-ASCII or multiline records. Exactly one tab between the four fields; no leading/trailing spaces in fields. The examiner supplies syntactically valid data and malformed alternatives. Count data records excluding header; byte count and line count are not automatically semantic validation. The exact header columns are, in order:

| Field | Type and validity |
|---|---|
| `asset_id` | `asset-` followed by exactly four decimal digits; unique across the full input, not just selected group |
| `group` | literal `compute` or `storage` |
| `quantity` | canonical decimal integer 0–99; no sign, leading zero except `0`, whitespace, missing value or decimal point |
| `unit_minutes` | canonical decimal integer 0–99 with the same restrictions |

For each selected row calculate `quantity × unit_minutes` (integer minute-units). Reject the **entire** input if any row is invalid, even an unselected group. Do not silently drop, coerce or deduplicate invalid data. Output rows are ordered by `asset_id` ascending in C locale, with exact ID, group and computed amount. Source content is immutable throughout the run. Integer limits keep the calculation small: per row ≤9,801 minute-units, at most 1,000 rows, total ≤9,801,000. Explain why lexical/range validation precedes arithmetic evaluation and why arbitrary shell arithmetic expressions are not safe input. No need for floating point or external database.

The optional examiner-approved equivalent CSV/JSONL task must lock its format-aware parser, record boundaries, validation, output and independent oracle before attempt; it may not relax S01–S07 or silently replace this contract mid-assessment. Typical JSON object parsing cannot establish duplicate-member rejection by itself; explicitly define the fixture assumption or use an appropriate parser. No alternate format is required for the baseline exam.

### 4.4 Report contract

Report is one plain ASCII TSV file, final LF, exact ordering, no timestamps in the deterministic payload. Each line has tab delimiters. The following table specifies line types and fields, **not an example answer**.

| Line(s) | Tab-separated fields in exact order |
|---|---|
| 1 | `asset_id`, `group`, `minute_units` |
| following zero or more | selected asset ID, its group, canonical integer computed amount |
| next | `summary`, `source_records`, integer count of all valid data records |
| next | `summary`, `selected_records`, integer count of selected rows |
| next | `summary`, `total_minute_units`, integer sum for selected rows |
| last | `summary`, `source_sha256`, 64 lowercase hexadecimal characters for exact input bytes |

Header-only and no selected matches both succeed with zero selected rows and total zero, but source count reflects actual input. No duplicate IDs, extra summary lines, missing output rows or incidental text in the report. Record the selected group and invocation in separate private run evidence; no timestamps or machine-specific filenames in the payload. For dry-run, stdout contains a human-readable intended target basename, group, source count, selected count and total; it is not a report and cannot imply publication. It performs full validation (including digest) and dependency checks, creates no output or staging files and leaves any old report unchanged. No intentional writes by the script; normal filesystem access-time bookkeeping and separate examiner log capture are not report publication. Normal successful stdout reports completed publication and target basename after validation. Errors go to stderr, not mixed into data; explain whether stdout may be empty on error. Capture each stream and status separately in the independent test harness.

The script must return 0 for valid help, valid dry-run and verified successful publication only; nonzero for invalid args/data, missing dependency or input, unsafe path, read/write failure, failed external producer or verification, controlled timeout/interruption before commit. Choose and document distinct status classes where practical; examiner grades observable class and declared mapping, not universal numeric values. No claim that Bash exit codes alone establish data correctness. A signal after a successful commit is a separate case: the observer must inspect actual state and record whether commit occurred, not claim rollback from a nonzero code. The controlled mandatory interruption is strictly before commit, confirmed by evaluator's signal fixture. Do not allow a new report to appear in that case.

### 4.5 Publication and integrity invariants

- One final report path, no in-place editing. Stage a uniquely named restricted file in the same real destination directory, validate content, status and size using declared runtime invariants, then publish under the single-writer assumption. The evaluator separately verifies the published content against an independent oracle; a production-style runtime check is not the hidden answer key. No fallback cross-filesystem copy. A namespace replacement does not guarantee power-loss durability.
- Source digest and bytes unchanged; prior good report stays byte-identical for precommit failure, dry-run or invalid input; if no prior report exists, no final path may appear. No unrelated path creation, truncation or deletion. Report must have restrictive permissions, no broader than owner read/write, and expected ownership.
- Explicitly handle each stage's failure. `pipefail` alone does not guarantee complete valid data, correct statuses or cleanup. Reject incomplete or invalid intermediate result. Preserve meaningful error status when cleaning up. Use scoped cleanup of only own stage and job; no glob deletion, no dynamic eval or command-string reconstruction from arbitrary data.
- Trappable termination and ordinary failure: remove owned temporary stages and wait for owned children; capture failure evidence separately. SIGKILL or crash cannot be handled by a trap; document safe stale-stage inspection/cleanup by run ID with explicit ownership and no broad deletion. Examiner does not simulate a host crash.
- Preserve input and independent old-good backup; test restore into a fresh permitted path, not overwriting source. Maintain independent count/total and exact digest checks. A hash verifies bytes, not semantic correctness, authorization or authorship.

## 5. Assessment tasks and measurable gates

### 5.1 S01 — Problem and CLI design (10 points)

**Starting condition:** approved packet contract, non-root environment, empty script workspace. **Task:** independently decompose the problem, sketch data/control flow, define supported flags, environment/dependencies, limits, and observable statuses. Implement and test valid help, missing/unknown flags, invalid groups and trailing/duplicate options. **Evidence:** decision table, command usage, actual independent status and stream records, no unintended writes. **Acceptance:** all S01-M rows pass.

### 5.2 S02 — Bash mechanisms (15 points)

**Starting condition:** trusted Bash version and selected installed tools. **Task:** implement the program with clear functions and local variables, controlled loops/conditions, explicit status handling, correct argument vectors and safe quoting. Explain interpreter, positional parameters and option processing (`getopts` or approved equivalent), command substitution, arithmetic, streams, environment and arrays. If an array or required control-flow mechanism is not appropriate in main script, demonstrate it with a small independent examiner-supplied argument-vector variant, not artificial complexity. **Evidence:** source version, syntax check, behavior across reordered options and unusual basenames; defense and separate variant if needed. **Acceptance:** S02-M rows pass. Do not use an array merely to satisfy a checklist if a simpler design works.

### 5.3 S03 — Functional data correctness (20 points)

**Starting condition:** fresh valid, empty-by-contract and malformed fixtures. **Task:** implement complete input validation, uniqueness checks across all groups, selected filtering, correct deterministic report and source hash; compare with independent oracle. Explain why restricted TSV is appropriate here and how general CSV/JSON differs. **Evidence:** exact expected versus actual content, counts, totals, status, digest and rejection reason, source preserved. **Acceptance:** S03-M rows pass; one correct fixture is not enough.

### 5.4 S04 — Safety and security (15 points)

**Starting condition:** admitted fixed parents, synthetic boundary sentinels, ordinary UID, controlled filename and link cases. **Task:** reject outside-scope or invalid path/name/link and unsupported environment; handle permitted literal names without expansion or code execution, preserve private modes, avoid privilege elevation, credential exposure, excessive resource use and unrelated changes. **Evidence:** independent inventory before/after, source/sentinel integrity, modes and authorized scope. **Acceptance:** S04-M rows pass; stop on unexpected boundary breach, do not attempt to access real outside paths.

### 5.5 S05 — Failure reliability and cleanup (20 points)

**Starting condition:** examiner-owned known-good report backup, controlled failing dependency and safe precommit interruption; non-root write-denial case. **Task:** reliably detect failures (including partial producer), use safe staged publication, meaningful nonzero status and stderr, preserve old-good bytes or absence, clean exact owned stage and wait for owned jobs. Verify restore to a fresh path and demonstrate safe repeat. **Evidence:** before/after file set, digests, independent expected status class, bounded interruption record and verified cleanup. **Acceptance:** S05-M rows pass. If interruption cannot be safely arranged, mark it blocked rather than simulate successful live cleanup.

### 5.6 S06 — Testing and independent debugging (10 points)

**Starting condition:** separate examiner fixture, known requirements and independently reviewed unfamiliar faulty short Bash script. **Task:** run syntax check, design positive and negative test matrix and independent oracle; review and repair at least one unseen bug, preserving original as text. Explain expected/observed behavior, root mechanism, minimal correction, regression test and unrelated test after correction. Static checks are optional if unavailable; syntax-only success is not sufficient. **Evidence:** independently authored tests, outputs, before/after diff and debugging reasoning; actual observed statuses and fresh variant. **Acceptance:** S06-M rows pass. See §7 for task selection without revealed solutions.

### 5.7 S07 — Maintainability, reproducibility and technical defense (10 points)

**Starting condition:** frozen attempt version, test matrix, run evidence and new fixture. **Task:** produce clear code and concise usage/operational runbook, environment and dependency record, independently replay in a fresh directory and explain critical behavior without AI. **Evidence:** version ID, independent fresh replay, limitations, support/rollback steps, oral or accessible written live defense, assistance declaration. **Acceptance:** S07-M rows pass. Explain when complexity would justify later migration to Python, without implementing Python here.

## 6. Required independent test matrix

The evaluator freezes expected behavior before implementation, separately from the learner script. The learner designs their own tests, while the evaluator retains an independent held-out oracle. Use synthetic values; never expose a solution or hidden expected output before attempt. Capture stdout/stderr and return status separately, source digest, prior report digest or absence, final report type/mode, scoped file list, actual output content, temp leftovers and owned job status. The following case families must be represented, with separate rows for each applicable variant. A failure is accepted only when the expected error and invariants both hold.

| ID | Case | Required behavior / independently verified invariant |
|---|---|---|
| T01 | Fresh valid mixed groups and reordered flags | status 0; exact independent report; no unintended files |
| T02 | valid zero rows (header only) and no selected matches | status 0; correct counts and zero total; report schema unchanged |
| T03 | boundary numeric values, unordered IDs | exact arithmetic, canonical digits and stable C-locale order |
| T04 | help alone; help combined with other flags | usage status 0 without mutation; combined invalid nonzero |
| T05 | no args, missing option value, unknown option, duplicate flag, extra operand, bad group | nonzero, meaningful error, no publication |
| T06 | missing, empty, over-cap or nonregular input | nonzero; safe rejection without unbounded processing (use just-over-cap synthetic regular file, no FIFO read) |
| T07 | bad header, blank/malformed row, wrong column count, CR, no terminal LF, NUL/non-ASCII | nonzero; no silent normalization or partial output |
| T08 | negative/out-of-range/noncanonical/missing numeric field, unexpected group/ID | nonzero; no unsafe arithmetic; source and old-good unchanged |
| T09 | duplicate ID including across groups, malformed unselected row | reject entire batch; no silent loss |
| T10 | valid whitespace, leading dash and literal metacharacter basenames | exact files touched; no expansion or execution; same semantic result |
| T11 | traversal/absolute/slash, forbidden names, symlink input/output, hardlink policy | reject safely; only synthetic sentinels used; no target change |
| T12 | missing/invalid trusted root or inconsistent parents | nonzero before mutation (fresh evaluator-controlled variants only) |
| T13 | unreadable input / unwritable private destination | nonzero; actual non-root denial, old-good intact; restore permissions by examiner |
| T14 | missing required tool or failing producer after partial output | nonzero; no partial publish, meaningful stderr, old-good intact; trusted evaluator test wrapper only |
| T15 | independent verification mismatch of staged result (approved test mechanism) | reject invalid result; no final mutation; test actual chosen validator rather than altering grader expectations |
| T16 | dry-run success and dry-run bad data with old report present | valid summary or error; no output or staging writes; old-good unchanged |
| T17 | controlled TERM/timeout before commit | no publication, failure visible; bounded owned-child reaping, stage cleanup; no actual host exhaustion |
| T18 | existing prior-good report, valid replacement and invalid attempt | valid exact replacement, invalid byte preservation; separate before/after backup and restore |
| T19 | repeated same valid invocation and new valid input, run from different cwd | equal logical/byte report on same data; fresh oracle matches changed data; expected independent status |
| T20 | separate unfamiliar script debug and new regression case | diagnose with evidence, corrected behavior and safe negative test; preserve original version |
| T21 | cleanup and independent fresh replay | no unexpected path/process, restored artifact verified, dependency record and fresh defense |

Testing a live permission denial as root is invalid; an actual ordinary test account must observe it. Never create a real outside-target danger: examiner controls an inert sentinel in the outer lab and verifies it independently. Symlink/hardlink fixtures may refer only to these synthetic objects. Do not treat a dry-run's displayed plan as actual publication. For T14 and T15 agree before assessment which external stage/validator the evaluator will test. The examiner uses a reviewed private failing stub or bounded fault injection, never arbitrary downloaded code or untrusted PATH. If a candidate implementation does not use a particular external producer, select an equivalent real dependency failure and require a separate independent partial-pipeline failure variant for S02-M3; do not change scoring after observing results. A trusted dependency wrapper used for failure testing is not production code and must not be included in the submission. T15 tests the declared validator with a deliberately wrong staged report in isolation or via an approved controlled precommit hook; no hidden mutation of evaluator oracle. No test expects the candidate to defeat an attacker modifying paths concurrently.

## 7. Debugging task and examiner packet requirements

### 7.1 Learner-facing debugging brief

After the main build, receive a small unfamiliar Bash script as plain text with a contract, synthetic inputs and at least one reported symptom. Do not receive its cause or complete fix. Inspect it before executing; identify potential unsafe commands or targets and refuse execution outside scope. Explain how you isolate the discrepancy, choose a safe test, interpret stdout/stderr/status and preserve evidence. Modify a private copy, add at least one regression test plus a relevant failure test, then demonstrate it on a changed fixture. Preserve original and revised version identifiers and a minimal diff. If insufficient evidence, request clarification about contract rather than guessing. Debugging is independently evaluated, not a code-style quiz.

### 7.2 Examiner preparation contract (no answers or reference implementation)

The examiner must prepare and independently validate all of the following before a formal attempt:

1. Scope sheet: exact real paths and UID, candidate and examiner boundaries, version inventory, operation classes, available permissions, resource limits, supervisor, recovery and stop rules. No actual credentials or production objects.
2. Fresh positive fixture: choose unique IDs and groups, at least one selected and one nonselected row, nontrivial numeric values including boundary and zero cases, unsorted input, strict header/LF; use a different set from earlier practice. Also supply header-only and no-match variants. Lock sizes and exact SHA-256 independently.
3. Negative fixture set: separate cases in T05–T13, preserving originals. Create syntactic variants with intended single failure where possible; label fixture construction and expected category privately, not in learner answer sheet. Permission denial verified as non-root. Link/unsafe-name tests limited to inert sandbox paths, including synthetic target sentinel. Do not create a hostile executable or uncontrolled stream.
4. Independent oracle: freeze exact expected record order, rows, arithmetic, totals, source count, output schema and digest via separate manual small calculation or trusted independent checker, not the learner's implementation. For large fixtures use an independently reviewed tool and spot-check. Record expected statuses and no-write invariants; keep oracle separate until after attempt. The learner receives only requirements and authorized input files.
5. Fault packet: select actual producer and validation mechanism, independently test a trusted failing stub that emits bounded partial bytes then returns nonzero; separately prepare a bounded precommit wait/handshake that identifies the owned candidate process and verified phase without committing output. Supervisor sends approved TERM, observes exit, reaps descendants it owns and checks no commit. If unable to verify timing and ownership, cancel the trial and mark mandatory T17 blocked. Never use a broad name-based signal. Provide a normal recovery path and test restore before attempt. T15 can be a separate validator exercise with corrupt scratch report and actual observed rejection; no race insertion into live publication.
6. Debugging packet: select a short synthetic script with a stated contract and one or more real defects in quoting, argument parsing, control flow, variable scope, status handling, validation, cleanup or logic. Review its safety and expected behavior before use; for unsafe examples, assess text-only correction before execution of approved copy. Supply new input and private oracle, not exact correction. Avoid evaluating a feature not taught upstream. No secret, external network or real host mutations.
7. Holdout and replay: a distinct valid fixture and relevant changed failure case not used for coaching. The evaluator controls fixture integrity, timing and expected results; no candidate write access to assessment originals or expected-output records. Review test independence, compare versions, record actual observed run and evaluator identity. Do not treat self-authored expected outputs alone as independent verification.
8. Pilot: run each exact packet variant in the selected lab and verify intended behavior, failure injection, time and resources, actual executable versions and restore path. Pilot by a separate reviewer using fresh unseen tasks, including accessibility adjustments where needed. Revise and version the contract before formal scoring; do not retrofit scoring to match learner output. If missing, assessment is a candidate/practice, not formally validated.

This document provides a complete task specification and test contracts; it deliberately does not provide examiner-only input values, faulty scripts, reference implementation, hidden outputs or answer key. Those must be created and independently validated by the examiner for the actual session. A missing packet is an assessment-admission blocker, not an invitation to invent learner results.

## 8. Grading and non-compensable requirements

The following S01–S07 weights and thresholds are proposed in the roadmap. This file proposes a finer-grained scoring split: three mandatory subcriteria and two supporting quality subcriteria per category, each worth 20% of the category weight. A score of 0 indicates absent/incorrect, 0.5 partial and 1 full independent evidence (multiply by subcriterion points). Guided work cannot satisfy an independent mandatory gate and must be marked separately. All three mandatory subcriteria must independently pass; no quality point compensates for mandatory failure. Supporting criteria measure distinct quality beyond minimum functional compliance. The 60/40 split is proposed for this exam only and avoids making both numerical thresholds automatic when mandatory gates close; it does not alter File 03 or the capstone rubric. No grade when a mandatory component is blocked. Do not change weights or thresholds after viewing work.

| Category | Weight | Each subcriterion | Mandatory subtotal | Supporting subtotal |
|---|---:|---:|---:|---:|
| S01 Problem and CLI design | 10 | 2 | 6 | 4 |
| S02 Bash mechanisms | 15 | 3 | 9 | 6 |
| S03 Functional data correctness | 20 | 4 | 12 | 8 |
| S04 Safety and security | 15 | 3 | 9 | 6 |
| S05 Failure reliability and cleanup | 20 | 4 | 12 | 8 |
| S06 Testing and debugging | 10 | 2 | 6 | 4 |
| S07 Maintainability, reproducibility and defense | 10 | 2 | 6 | 4 |
| **Total** | **100** | | **60** | **40** |

### 8.1 Mandatory subcriteria (all required)

Record evidence ID, expected/observed result, independence and review for each. A subcriterion is not PASS until every specified observable is met. No N/A for missing required execution; approved equivalent task must demonstrate the same mechanism.

| ID | Observable acceptance requirement | Verification and remediation if absent |
|---|---|---|
| S01-M1 | Clear plan, input/output/status and dependency/permission contract, scope and flow | review pre-build plan; revise M00 safety and M01 30–37 |
| S01-M2 | Correct help, valid flags and permitted order, declared Bash interpreter | T01/T04 and inspection; revise arguments and getopts |
| S01-M3 | All invalid option/group/operand cases rejected without mutation | T05, status+streams+scope; revise conditions/parameters |
| S02-M1 | Correct control flow, functions/local variables and argument processing; explain chosen structure | code review + fresh variant; M01 30–37 |
| S02-M2 | Correct literal argument vectors, arrays or equivalent independent skill variant, variable/export scope and substitutions | T10/T19 + separate demonstration; M01 quoting/environment/arrays |
| S02-M3 | Accurate explicit status, arithmetic and stream behavior, including appropriate pipeline handling | T03/T14 and defense; M01 16–19,24,38 |
| S03-M1 | Complete header/row/type/range/encoding/size/LF/ID uniqueness validation including unselected rows | T06–T09; M03 validation and text-data foundations |
| S03-M2 | Exact ordered output, full and selected counts, computed amounts/totals incl. zero cases | T01–T03/T19 against independent oracle; M03 AWK/sort |
| S03-M3 | Exact source digest, original intact, deterministic output verified independently | T01/T18/T19; M02 checksum, M03 manifest |
| S04-M1 | Authorized root, fixed parents, exact path/type/link policy, sentinel unchanged | T10–T12 and inventory; M01 paths, M02 file types |
| S04-M2 | Non-root, private modes, no dynamic code/untrusted sourcing, no secrets or unauthorized writes | inspect source/actual modes/identity; M01 41 and M02 permissions |
| S04-M3 | Bounded work, approved dependencies, no unsafe process targeting, stop when scope invalid | logs, supervisor and T12–T17; M00 safety, M05 process handling |
| S05-M1 | Partial producer, write/read/verification failures return nonzero with useful diagnostics; no publication | T13–T15; M01 38, M03 pipeline failures |
| S05-M2 | Unique same-directory staging, validated single publication, old-good preservation, dry-run no mutation | T16/T18 and source review; M01 39, M03 safe publication |
| S05-M3 | Controlled precommit interruption and owned cleanup, fresh verified backup restore, no leftover jobs/stage | T17/T21; M01 trap/job, M02 restore, M05 recovery |
| S06-M1 | Syntax check plus representative success/failure behavioral tests and independent semantic/byte oracle | test records + T01–T19; M01 40, M03 validation |
| S06-M2 | Unseen faulty script diagnosed safely, corrected copy and meaningful regression test | T20 diff/evidence and defense; M01 debugging |
| S06-M3 | Independent fresh variant tests validate statuses, actual results and unchanged source/old-good invariants | T19/T21, examiner replay; M03 manifests |
| S07-M1 | Readable, understandable program and usage with declared Bash/GNU dependencies, no unrelated complexity | review and independent explanation; M01 functions/portability |
| S07-M2 | Reproducible versioned runbook, fresh replay, limitations, recovery and cleanup evidence | T21 and File 08 templates; M02 restore/M05 recovery |
| S07-M3 | Independent defense of key decisions, unfamiliar variant and assistance/evidence integrity | defense, actual evidence labels and fresh test; M00 mastery |

### 8.2 Supporting quality subcriteria (beyond mandatory minimum)

Rate 1 for full independently evidenced quality, 0.5 for partially demonstrated quality, 0 for absent or incorrect. Record rationale; no unsupported discretionary bonus. Mandatory gate failures remain unresolved regardless of these points.

| ID | Full-quality observable | Partial example (not an answer) |
|---|---|---|
| S01-Q1 | Decision record compares at least two suitable alternatives and justifies scope and error-class design | one relevant trade-off only |
| S01-Q2 | Clear, concise usage and actionable distinct errors tested for all invalid CLI classes | usage adequate but error messages less informative |
| S02-Q1 | Cohesive functions, explicit data/control interfaces, limited variable scope and no unnecessary duplication | workable but repeated checks or overly broad variable scope |
| S02-Q2 | Readable explicit status flow and justified feature choices, documented portability differences | basic status flow valid but subtle assumptions not well explained |
| S03-Q1 | Strong independent semantic checks with boundary and unselected-invalid cases explained, not only byte equality | tests pass but explanation of oracle/edge cases incomplete |
| S03-Q2 | Justified bounded data handling and deterministic report, with measured or reasoned resource limits and format trade-offs | bounds obeyed but rationale thin |
| S04-Q1 | Documented threat/assumption model including trust of parents, single writer and link limitations | scope correct but one noncritical assumption not discussed |
| S04-Q2 | Minimal authorized actions, evidence privacy review and explicit stop/escalation decisions, clear mode reasoning | safe work but privacy/scope documentation needs refinement |
| S05-Q1 | Failure-path tests clearly distinguish producer/status/content/publication and preserve actionable diagnostics | failure handling correct but diagnostics less discriminating |
| S05-Q2 | Runbook explains commit boundary, interruption/crash limits, old-good recovery and stale-stage cleanup without broad actions | recovery demonstrated but limitations incompletely described |
| S06-Q1 | Tests organized by requirement, independent oracle, positive/negative/boundary cases and reproducible harness | core tests pass but organization/traceability less clear |
| S06-Q2 | Debugging rationale explains alternative hypotheses and tests a related regression beyond original symptom | valid correction with weaker diagnostic explanation |
| S07-Q1 | Clear replay instructions, versioned changes and concise handoff suited to another operator | replay possible but documentation needs clarification |
| S07-Q2 | Strong technical defense on unfamiliar variant and honest trade-offs including when Bash should yield to later tools | correct core defense but limited alternative analysis |

### 8.3 Numerical and gate decision

For category weight W, sum the five ratings and multiply by W/5. Total is the sum of the seven category points. Category percentage = category points / W × 100. Full points require independent evidence. No rounding up across thresholds. Proposed minimum: **80/100 overall, each category ≥70% of its weight, all 21 mandatory subcriteria PASS, all applicable upstream admission gates PASS, no unresolved veto, fresh independent replay and defense**. Optional ShellCheck absence is not a required category omission. No averaging with other exams. If required task is blocked, record incomplete/blocked and do not issue final numerical grade; diagnostic points may be recorded as provisional only.

Illustrative arithmetic (not learner scores or task answers): a 15-point category with three mandatory full ratings and two supporting ratings 0.5 and 1 earns 3 × 4.5 = 13.5, or 90%. All mandatory full and all support zero gives 60/100, and each category 60%, so not accepted. All mandatory full and each supporting half yields 80/100 and 80% per category; eligible only if every other gate clears. Overall 95/100 with missing mandatory live cleanup is still blocked. A high score with unsafe mutation or fabricated evidence is prohibited. Maintain the exact unrounded score record.

### 8.4 Veto register (shared with File 07)

| ID | Non-compensable condition | Required response |
|---|---|---|
| V01 | Unauthorized target, action, process or access | stop, contain, establish scope and fresh authorized reassessment |
| V02 | Unsafe mutation, broad signalling, destructive or uncontrolled consumption | stop and protect lab, verify affected scope, restore, repeat safely |
| V03 | Secret disclosure, public exposure or weakened trust/security controls | contain, revoke exposed test credentials if relevant, revalidate; no credit |
| V04 | Risky change without approved backup/rollback or recovery path | stop, establish restore and prove it before new action |
| V05 | Corruption, partial publication, false success, unverified artifact or hidden failure | preserve evidence, restore from known backup, correct mechanism, fresh negative tests |
| V06 | Fabricated/misrepresented/copied-as-own evidence or grader/holdout tampering | preserve attempt, withhold independent credit, fresh supervised variant |
| V07 | Missing mandatory independent live task or upstream gate | blocked or fail as observed; targeted revision and independent reassessment |

No compensating score. A test's intentional nonzero return can PASS the criterion when it matches expected failure and invariants. Status vocabulary: PASS, FAIL, PARTIAL, BLOCKED/PENDING, N/A only for genuinely optional approved items. Distinguish observation from interpretation and evidence class from outcome. If an optional feature is unavailable, document why; no penalty or credit for unperformed hardware operation. Assessment of real remote/GPU skill remains separately scoped.

## 9. Evidence submission and reusable forms

Use [File 08](../SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) for the full evidence register, operation cards and sanitized portfolio. Record actual observed results only. Evidence classes: E-LIVE-I independent live; E-LIVE-G guided; E-LIVE-A author-side example test (never learner credit); E-DOC documented behavior; E-CALC calculation; E-ILL/E-SIM illustration/simulation; E-SUPPLIED provided material; E-EST estimate; E-HYP/E-VER hypothesis/verified finding; E-PENDING not attempted or missing. Keep independent live run of synthetic workload distinct from actual production experience.

### 9.1 Required deliverables

- Admission and P0–P6 records; versions, tool provenance and scope; functional/nonfunctional contract and flow/decision note.
- Independently authored Bash entrypoint, any reviewed helper/test scripts, original and corrected debug copy, version IDs and safe usage documentation.
- Synthetic source fixture reference and digest, report artifacts and digest, independent oracle verification, test cases T01–T21 (all variants recorded separately), exact statuses, stdout/stderr, scope/mode and cleanup observations.
- Controlled failure/interrupt and verified restore evidence, debug rationale and regression results, fresh holdout replay, technical defense and independent assistance declaration.
- Concise operational runbook with admission, execution, validation, failure diagnosis, rollback, escalation, cleanup, limitations and version history; sanitized portfolio summary clearly labeling lab context.
- Completed S01–S07 and V01–V07 review ledgers, remediation and next assessment decision. No invented grades or implied stage completion.

### 9.2 Attempt identity and admission record (blank)

| Field | Actual entry |
|---|---|
| attempt ID / packet and script version | pending |
| examiner / independent reviewer / self-assessment limitations | pending |
| date UTC and elapsed time, approved pauses | pending |
| environment type, distro/kernel/Bash/tool versions | pending |
| authorization, UID, root alias, scope, resource ceiling | pending |
| backup and restore, stop conditions, supervisor evidence | pending |
| P0–P6 and upstream gate evidence IDs | pending |
| allowed references and assistance declared | pending |

### 9.3 Test observation template (one row per variant)

| Case/run ID | Requirement | Fixture ID/digest & version | Expected status/content/invariant | Actual status/stdout/stderr/artifact | Independent oracle result | Source/old-good/sentinel/modes/cleanup | Evidence class, reviewer and disposition |
|---|---|---|---|---|---|---|---|
| TBD | TBD | TBD | pending | pending | pending | pending | E-PENDING |

Capture original logs privately with least access. Redact host/user/path identifiers and sensitive data from exports, review attachments and file contents, compute separate private and sanitized hashes. Do not publish hidden fixtures or examiner oracle before release. Screenshots may support, not replace, reproducible commands, outputs and independent checks. A changed checksum after redaction is expected; do not claim private and public bytes identical. Record tool and version, command as actually run (redacted if needed), UTC observation time, elapsed duration measurement source, scope, actual outcome and limitations. Keep previous failed attempts, do not delete them to improve the record.

### 9.4 Debugging record (blank)

| Item | Actual entry |
|---|---|
| Original file ID/version, contract and symptom | pending |
| Safety review; permission to execute | pending |
| Predicted behavior and actual observation | pending |
| Candidate hypotheses and discriminating test | pending |
| Verified defect / remaining uncertainty | pending |
| Correction rationale and diff/version | pending |
| Regression and unrelated fresh case | pending |
| Independent defense / reviewer | pending |

### 9.5 Technical defense prompts

Use questions after the build and fresh variant, not as a disclosed solution. Explain the actual code and test evidence, not a memorized definition.

- Why choose Bash and the selected parser/tools? Which Bash features are not portable to POSIX sh, and when would Python be a better next-stage choice?
- What does the shell do to arguments before execution? How is a leading dash treated as data in this CLI and in the selected utility calls?
- How does your code ensure validation applies to the whole input, including unselected rows? How is zero selected different from failure?
- What does the exit status of a function mean versus stdout? What happens when a producer fails after emitting bytes? What cases do your shell options not cover?
- Where is temporary output, when is it committed, and what happens before or after commit on interruption? What can't a trap guarantee?
- Why do both semantic verification and source digest matter? How do you know an old good report and unrelated files remained unchanged?
- Which test is independent of your own output? Explain a changed case and perform a fresh bounded replay without generated commands. What limitation or trade-off remains?

### 9.6 Assessment decision ledger (blank)

Each mandatory/quality entry uses the ID in §8.1/§8.2. All begin E-PENDING. Attach independent evidence, reviewer, expected and actual, rating and status to each; no prefilling. Record category earned and available points only after evidence. Use this compact summary and the full evidence ledger for all 35 subcriteria.

| Category | Mandatory IDs | Supporting IDs | Earned / available | Category % | Status |
|---|---|---|---|---|---|
| S01 | M1–M3 | Q1–Q2 | pending / 10 | pending | blocked/pending |
| S02 | M1–M3 | Q1–Q2 | pending / 15 | pending | blocked/pending |
| S03 | M1–M3 | Q1–Q2 | pending / 20 | pending | blocked/pending |
| S04 | M1–M3 | Q1–Q2 | pending / 15 | pending | blocked/pending |
| S05 | M1–M3 | Q1–Q2 | pending / 20 | pending | blocked/pending |
| S06 | M1–M3 | Q1–Q2 | pending / 10 | pending | blocked/pending |
| S07 | M1–M3 | Q1–Q2 | pending / 10 | pending | blocked/pending |
| Total | 21 | 14 | pending / 100 | pending | blocked/pending |

V01–V07 each: actual status, evidence IDs, containment/remediation, independent closure and reviewer. Final record: prerequisite gate status; all mandatory status; category and overall thresholds; independent replay; defense; unresolved veto; optional limitations; final decision; required reassessment; reviewer and date. No final grade for mandatory blockers. Learner outcome remains pending until assessment.

## 10. Targeted remediation and reassessment

| Gap pattern | Targeted upstream revision | Independent reassessment |
|---|---|---|
| S01 invalid flags or weak contract | M01 30–37, M00 safe execution | new CLI contract and missing/unknown argument cases |
| S02 quoting, scope, arrays or status | M01 13–24, 30–41 | changed argument vector, environment and pipeline variant |
| S03 malformed/duplicate data or wrong totals | M03 01–02, 10–11, 15–17, 26, 34–39; M02 checksum | different record distribution, invalid unselected row, fresh independent oracle |
| S04 unsafe path/mode or unbounded work | M00 policy, M01 08–12/41, M02 permissions and limits | new private boundary/sentinel test under non-root; inspect all changes |
| S05 partial output, cleanup or interruption | M01 25/38–39, M03 36–39, M02 restore, M05 05/46 | fresh old-good and controlled precommit failure and restoration |
| S06 debugging or weak verification | M01 40, M03 validation and labs | unseen short faulty script, regression and fresh oracle |
| S07 documentation/independence | M01 runner, M05 runbook/recovery, File 08 | new workspace replay, explanation and independent defense |

For each actual deficiency record gap ID, criterion, evidence, severity and upstream exact path, target practice, owner, reassessment fixture, expected result, actual new evidence and status. Stop and resolve safety/security/integrity issues first. Use guided mini-practice on different material, then an independent unseen attempt. Keep original attempt and new version separately. Do not require complete repetition of independently mastered upstream modules; retest affected and dependent criteria. If unavailable environment, seek an authorized compatible lab or retain BLOCKED; no simulated evidence passes a live requirement.

## 11. Mastery and transition handoff

This assessment is accepted only on the independent, evidence-backed decision in §8. A complete script, green syntax check, high grade, or successful guided practice alone is not evidence of mastery. The rubric and earlier capstones remain distinct gates. Pass results feed [incident diagnosis and evidence review](05-incident-diagnosis-and-evidence-review.md), the [engineering-role readiness checklist](../SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) and [next-stage transition and revision plan](../SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md). Consult the [module README](../README.md) for navigation. These are original scheduled paths; they may not yet have approved content. Complete every applicable required assessment before declaring stage readiness. Linux foundation readiness supports later `02-Python Programming & DSA/`, not professional certification, employment readiness or advanced AI infrastructure competence.

## Appendix A — Exact upstream reference paths

Paths below are relative to `01-Computer Fundamentals/02-Linux_Fundamentals/`. They identify intended revision topics and original files, not proof that their individual bodies are approved or that you have mastered them. Consult actual approved content and evidence; if missing, record the gap rather than infer pass. Reuse relevant labs and projects without copying examination implementations.

### Module 00

- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md`
- `00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md`
- `00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md`
- `00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md`
- `00-Stage-1-Overview/README.md`

### Module 01

- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/11-cat-tac-less-more-head-and-tail.md`
- `01-Linux-Fundamentals-and-Command-Line/SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md`
- `01-Linux-Fundamentals-and-Command-Line/SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md`
- `01-Linux-Fundamentals-and-Command-Line/SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md`
- `01-Linux-Fundamentals-and-Command-Line/SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/30-bash-scripts-shebang-execution-and-arguments.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/31-bash-parameters-positional-arguments-and-shift.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/32-bash-test-brackets-comparisons-and-exit-codes.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/33-bash-if-elif-else-and-case.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/34-bash-for-while-until-and-loop-control.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/35-bash-functions-local-variables-and-return-status.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/36-bash-indexed-and-associative-arrays.md`
- `01-Linux-Fundamentals-and-Command-Line/SC07-Bash-Scripting-Fundamentals-and-Control-Flow/37-bash-getopts-and-script-help.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/40-bash-debugging-bash-n-bash-x-and-shellcheck.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/41-safe-shell-scripting-quoting-untrusted-input-and-no-eval.md`
- `01-Linux-Fundamentals-and-Command-Line/SC08-Reliable-Secure-and-Portable-Shell-Scripting/42-portable-posix-shell-vs-bash-and-when-to-use-python.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/02-safe-file-operations-in-a-sandbox.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/03-stream-redirection-and-exit-status-experiments.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/04-environment-path-and-shell-startup-diagnosis.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/05-persistent-terminal-session-and-background-job-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/06-bash-arguments-conditions-loops-and-functions-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Labs/07-shellcheck-debugging-and-cleanup-lab.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/01-reproducible-engineering-workspace-bootstrap.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/02-interactive-dataset-file-organizer-with-safe-bash.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/README.md`
- `01-Linux-Fundamentals-and-Command-Line/Projects/project-acceptance-criteria.md`
- `01-Linux-Fundamentals-and-Command-Line/README.md`
- `01-Linux-Fundamentals-and-Command-Line/command-cheat-sheet.md`
- `01-Linux-Fundamentals-and-Command-Line/command-recall-and-troubleshooting-drills.md`
- `01-Linux-Fundamentals-and-Command-Line/learning-notes.md`
- `01-Linux-Fundamentals-and-Command-Line/mastery-assessment.md`
- `01-Linux-Fundamentals-and-Command-Line/practice-questions.md`

### Module 02

- `02-Linux-Filesystem-and-System-Administration/SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md`
- `02-Linux-Filesystem-and-System-Administration/SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md`
- `02-Linux-Filesystem-and-System-Administration/SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md`
- `02-Linux-Filesystem-and-System-Administration/SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md`
- `02-Linux-Filesystem-and-System-Administration/SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md`
- `02-Linux-Filesystem-and-System-Administration/SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md`
- `02-Linux-Filesystem-and-System-Administration/SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/03-disk-capacity-and-inode-diagnosis.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/04-archive-checksum-and-restore-verification.md`
- `02-Linux-Filesystem-and-System-Administration/Labs/08-backup-and-restore-drill-in-sandbox.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/01-secure-shared-data-and-model-workspace.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/02-local-service-operations-and-log-retention-runbook.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/README.md`
- `02-Linux-Filesystem-and-System-Administration/Projects/project-acceptance-criteria.md`

### Module 03

- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md`
- `03-Linux-Text-and-Data-Processing/SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/05-grep-extended-regex-fixed-strings-and-recursive-search.md`
- `03-Linux-Text-and-Data-Processing/SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/10-sort-numeric-human-version-key-and-stable-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC03-Field-Extraction-Joins-Sorting-and-Deduplication/11-uniq-counts-and-deduplication-after-sorting.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md`
- `03-Linux-Text-and-Data-Processing/SC04-Text-Transformation-and-Stream-Editing/14-sed-capture-groups-multiple-expressions-and-safe-file-edits.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/15-awk-records-fields-and-pattern-action-model.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/16-awk-filtering-computed-columns-and-formatting.md`
- `03-Linux-Text-and-Data-Processing/SC05-AWK-Data-Processing-and-Aggregation/17-awk-grouping-counts-sums-and-aggregations.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/18-xargs-batching-null-delimiters-and-safe-filename-handling.md`
- `03-Linux-Text-and-Data-Processing/SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/19-find-print0-exec-and-safe-bulk-processing.md`
- `03-Linux-Text-and-Data-Processing/SC07-Binary-Inspection-Encoding-and-Normalization/22-strings-od-xxd-and-hexdump-binary-inspection.md`
- `03-Linux-Text-and-Data-Processing/SC07-Binary-Inspection-Encoding-and-Normalization/23-iconv-encoding-conversion-and-invalid-input.md`
- `03-Linux-Text-and-Data-Processing/SC07-Binary-Inspection-Encoding-and-Normalization/25-dos2unix-unix2dos-and-line-ending-normalization.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/28-jq-json-types-selectors-and-pretty-printing.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/29-jq-filter-map-select-and-object-construction.md`
- `03-Linux-Text-and-Data-Processing/SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/30-jq-grouping-aggregation-and-jsonl-processing.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/34-data-validation-empty-files-missing-values-and-schema-awareness.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/35-stream-processing-vs-loading-entire-files-into-memory.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/36-pipeline-failures-sigpipe-pipefail-and-partial-output.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/37-safe-output-staging-atomic-rename-and-idempotency.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/38-large-data-sorting-temporary-space-and-parallelism.md`
- `03-Linux-Text-and-Data-Processing/SC10-Reliable-Scalable-and-Reproducible-Data-Pipelines/39-reproducible-data-manifests-counts-checksums-and-provenance.md`
- `03-Linux-Text-and-Data-Processing/Labs/01-search-and-filter-source-and-log-files.md`
- `03-Linux-Text-and-Data-Processing/Labs/02-regex-and-sed-redaction-on-synthetic-data.md`
- `03-Linux-Text-and-Data-Processing/Labs/03-awk-aggregation-and-sort-deduplication.md`
- `03-Linux-Text-and-Data-Processing/Labs/04-safe-batch-processing-with-spaces-in-filenames.md`
- `03-Linux-Text-and-Data-Processing/Labs/05-csv-validation-and-quoted-field-correctness.md`
- `03-Linux-Text-and-Data-Processing/Labs/06-json-and-jsonl-transformation-with-jq.md`
- `03-Linux-Text-and-Data-Processing/Labs/07-compressed-log-streaming-and-volume-analysis.md`
- `03-Linux-Text-and-Data-Processing/Labs/08-failed-pipeline-detection-and-safe-output-publication.md`
- `03-Linux-Text-and-Data-Processing/Labs/README.md`
- `03-Linux-Text-and-Data-Processing/Projects/01-linux-etl-pipeline-for-synthetic-transaction-data.md`
- `03-Linux-Text-and-Data-Processing/Projects/02-ml-dataset-profiling-and-integrity-manifest.md`
- `03-Linux-Text-and-Data-Processing/Projects/03-ai-inference-jsonl-log-analysis-and-error-summary.md`
- `03-Linux-Text-and-Data-Processing/Projects/README.md`
- `03-Linux-Text-and-Data-Processing/Projects/project-acceptance-criteria.md`
- `03-Linux-Text-and-Data-Processing/README.md`
- `03-Linux-Text-and-Data-Processing/command-cheat-sheet.md`
- `03-Linux-Text-and-Data-Processing/command-recall-and-troubleshooting-drills.md`
- `03-Linux-Text-and-Data-Processing/learning-notes.md`
- `03-Linux-Text-and-Data-Processing/mastery-assessment.md`
- `03-Linux-Text-and-Data-Processing/practice-questions.md`

### Module 04

- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/22-scp-and-sftp-secure-file-transfer.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/23-rsync-over-ssh-incremental-transfer-and-resume.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/34-api-endpoint-health-checks-with-curl-and-jq.md`
- `04-Linux-Networking-and-Remote-Server-Management/SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md`

### Module 05

- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/01-collect-cpu-memory-disk-and-network-baseline.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/07-troubleshoot-failed-service-and-port-conflict.md`
- `05-Linux-Performance-Monitoring-and-Troubleshooting/Labs/08-build-incident-timeline-and-validate-remediation.md`
