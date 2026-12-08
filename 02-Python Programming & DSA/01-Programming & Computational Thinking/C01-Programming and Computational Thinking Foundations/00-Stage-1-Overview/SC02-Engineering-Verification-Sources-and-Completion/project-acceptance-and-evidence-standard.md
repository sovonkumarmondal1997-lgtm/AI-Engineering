# Project acceptance and evidence standard

**Discipline:** `02-Python Programming & DSA/` → `01-Programming & Computational Thinking/` → `C01-Programming and Computational Thinking Foundations/` → `00-Stage-1-Overview/` → `SC02-Engineering-Verification-Sources-and-Completion/`

**File 007/309 · Module file 007/206 · Revision 1.0 · Reviewed candidate (provisional; not frozen)**

## 1. Purpose, prerequisites and learning outcomes

A project is not accepted merely because it runs on your laptop. Acceptance is a decision that a specific revision satisfies its agreed requirements within a stated environment and scope, supported by inspectable evidence. The evidence must show not just what worked but how it was checked, which failures were investigated and what remains unknown. A correct program can still lack reproducibility or be unsafe; a well-documented program can still compute incorrect results. Neither is acceptable at a gate that requires those properties.

This standard is used for five instructional module projects and ten stage-level repositories. Read it during orientation; apply each part only when you have learned the applicable techniques. M00 requires a written planning exercise, not a completed repository. M01 is paper-first; automated tests become appropriate after executable programming is introduced. Full repository admission follows the prerequisite map. Do not start a full project merely because its folder sits under M00.

After studying this file, you should be able to:

- Translate a requirement into a measurable criterion, derive expected outcomes independently, and link the criterion to actual evidence.
- Distinguish mandatory requirements, triggered requirements and optional enhancements; identify vetoes and prevent score averaging from hiding defects.
- Choose proportionate design, verification, security and documentation practices for different project sizes.
- Reproduce a candidate revision from recorded inputs, environment and commands; explain failures, regressions and limitations.
- Demonstrate independent implementation, debugging and modification separately from guided or AI-assisted work.
- Make and record an honest acceptance decision and know when that decision must be reopened.

Prerequisites now: basic arithmetic, file/path literacy, and the orientation documents in SC01. Revisit after M01 requirements/tracing, M02–M05 implementation, M06 validation and exceptions, M08 packaging, M09 testing, and the later owners of applicable design, security, concurrency and performance techniques. This is a reusable planning standard; it does not replace each project's final specification and acceptance criteria.

## 2. Acceptance vocabulary and decision authority

| Term | Meaning and example |
|---|---|
| Requirement | Behavior or quality needed, e.g. an expense total must be exact. |
| Acceptance criterion | Observable pass condition for a requirement, e.g. amounts 125 and 250 minor units yield 375. |
| Invariant | Property that must remain true across relevant operations, e.g. stock cannot become negative. |
| Oracle | Independently established expected result or decision rule. A copy of the candidate's output is not independent. |
| Fixture | Controlled input or initial state for a test, preferably synthetic and versioned. |
| Negative test | Check that malformed or prohibited input is rejected according to the contract, without forbidden side effects. |
| Regression | Previously satisfied behavior that becomes defective after a change. |
| Evidence | Inspectable artifact tied to an actual claim, input, revision, result and environment. |
| Acceptance | Dated, scoped judgment against all applicable owning criteria. |
| Freeze | Separate curriculum approval/change-control decision; not the same as passing tests or project acceptance. |

Use three criterion classes (proposed notation for this standard, not the F/P/E/A/S/R topic classes or the progress-tracker codes):

| Class | Rule | Example |
|---|---|---|
| MUST | Required for the agreed scope. Cannot be waived merely to pass. | Exact arithmetic and documented input contract. |
| COND | Required when a stated trigger applies. Record trigger and reason; unknown applicability is unresolved, not N/A. | Timeout and cancellation for concurrent network operations. |
| OPT | Improvement beyond acceptance scope. Failure to implement it does not fail the gate. | Extra output format not requested in the project brief. |

A triggered COND becomes mandatory. An explicit requirement in the owning brief cannot be demoted to optional. An untriggered conditional criterion has a documented N/A decision; it does not become a pass. Mandatory safety, correctness, evidence integrity and independent competencies are vetoes. No weighted average can compensate for them. No universal minimum coverage percentage, latency target, memory threshold or numeric grade is prescribed by this standard. Set measurable thresholds before the run where the owning contract requires them. If no authorized threshold exists, report characterization only, or block acceptance when a threshold is essential. Do not invent a retrospective target.

Authority order: original roadmap/prompt and available approved shared standards → owning project brief and acceptance criteria → this common framework and proposed evidence cues → implementation. Resolve contradictions explicitly before acceptance. Pending project specifications cannot be substituted by examples here. A learner may self-review an attempt; label the reviewer as self, not independent. A mentor or designated reviewer records an actual decision only after inspecting required evidence. Provisional curriculum generation does not waive project or learner gates.

## 3. End-to-end acceptance workflow

```text
Scope and prerequisites → safe admission → independent expected results
       → design and small implementation → actual verification
       → clean reproduction → independent defense → acceptance decision
                         ↘ failure: investigate, repair, retest ↗
```

### 3.1 Admission and contract baseline

1. Name the exact project, brief revision, expected deliverables and non-goals. Check File 003 prerequisites, including inherited prerequisites and hardening conditions. Admission is permission to attempt a scoped build, not proof of completion.
2. Declare synthetic/local data, safe working directory, environment, resources and permissions. Reject unknown packages, real credentials, confidential records, paid APIs and unapproved external actions. Use the smallest appropriate workload.
3. Write requirements with stable IDs such as `P01-REQ-01`, criteria with stable IDs such as `P01-AC-01`, and test IDs such as `P01-T-01`. Record input, expected result, initial/final state, error policy, boundaries and units. Preserve the original contract and oracle before coding. A test can cover multiple requirements; a requirement can need several tests.
4. Resolve unclear semantics before implementation: empty inputs, duplicate identities, rounding, output ordering, missing records, precedence, partial failure and reruns. Where not yet defined, mark open rather than choosing silently.
5. Record mandatory/conditional/optional status and what counts as sufficient evidence. For each conditional case record its trigger. Keep a bounded independent variation for defense; a reviewer-controlled holdout is only a holdout if the learner and AI have not seen it.

### 3.2 Design and implementation

Draw inputs → validation → domain operations → output/storage. For small functions a contract and a short trace suffice. For repositories, record component responsibilities, public interfaces, dependencies, data flow, state ownership, errors, and material alternatives in `architecture-and-decisions.md`. Use meaningful names, small cohesive units, explicit side effects and clear boundaries. Avoid architecture for its own sake: no distributed services, dependency-injection framework or unnecessary package for an M01 paper exercise. For later projects, inspect that code actually implements the declared design. A diagram alone is not verification.

Work in small increments, starting with a minimal end-to-end slice. Keep your own initial reasoning, implementation attempt and relevant changes. Use File 006 A0–A3 rules; do not ask AI to write independent assessments or to edit the independent oracle. Review all generated changes before running them. If a project permits assistance, attribute it and separately demonstrate the unaided portion. Do not count a guided solution as independent simply because you typed it yourself.

### 3.3 Execute and inspect

Run the exact selected tests, then the full applicable suite on the same candidate revision. Record commands, exit status, selected/discovered test IDs, failures, skips, expected failures, actual output and state. Confirm the tests target the intended candidate, not a stale installed package or mock that replaces the function under test. A green summary with zero discovered tests, skipped mandatory checks or expected failures for required behavior is not acceptance. If a required behavior is not exercised, the gap remains even if other tests pass.

Test normal paths, boundary values, empty/malformed input, and relevant failure/recovery behavior. Check state before and after rejection; a correct error message is insufficient if data was corrupted. Review one controlled defect or unresolved failure. When appropriate, deliberately introduce a harmless defect into a disposable copy, confirm the relevant unchanged test fails, restore and rerun. Use failure evidence as a learning artifact; do not leave the defective implementation in the candidate. M01 uses counterexamples and corrected hand traces instead of mutation tooling.

### 3.4 Reproduce and defend

Reproduce from the recorded revision in a clean local workspace, using only documented setup and approved dependencies. For executable repositories use the declared interpreter and package/environment workflow, run sample and test commands, inspect generated output and compare to the oracle. For paper projects have a second trace or independent recalculation. Record platform-specific limitations honestly.

Independently explain what the program does, trace a new case, make a bounded unseen modification and diagnose a relevant failure in A0 mode. The goal is ownership rather than memorization. If no reviewer is available, perform a fresh self-assessment and label it as such; independent human review is still outstanding when required. Submit the evidence packet and record a decision, residual limitations and next activity in File 004.

## 4. Common acceptance criteria and evidence matrix

The following classes are proposed baseline rules. Owning project contracts refine them without weakening the underlying requirements. For each row use a concrete threshold or expected behavior when relevant. A paper-based artifact substitutes a trace for execution only when the owning task is paper-first.

| ID | Class / trigger | Criterion and evidence needed | Typical blocking failure |
|---|---|---|---|
| G01 Scope | MUST | Exact brief/revision, deliverables, non-goals, requirements and accepted scope; admission record. | Missing contract or unmet prerequisite. |
| G02 Traceability | MUST | Every required requirement has criterion and one or more independently derived cases, with evidence IDs. | Unmapped requirement or circular oracle. |
| G03 Correctness | MUST | Applicable cases meet stated outputs, state and error policy. Hand trace or actual execution appropriate to scope. | Incorrect total, classification or state. |
| G04 Edges | MUST | Relevant empty, boundary, malformed and failure cases; excluded cases justified. | Boundary equality not tested or silent data loss. |
| G05 Design | MUST | Responsibilities and interfaces consistent with scope; design reasoning/ADR proportional to complexity. | Business rule split inconsistently or undefined state owner. |
| G06 Code quality | COND: executable code | Review names, readability, duplication, imports, control flow, mutation and maintainability; demonstrate understandable code. | Hidden side effect, unexplained generated code. |
| G07 Test effectiveness | MUST | Tests/traces detect targeted failure; preserve independently derived oracle, actual case inventory, regression and restoration results. | Deleted mandatory test, mocked-out subject, zero tests. |
| G08 Input/security | MUST | Safe data and actions; validate relevant input and authorization at boundary, protect secrets and review unsafe changes. | Real credentials, unauthorized execution, unsafe path. |
| G09 Error/resource handling | COND: failure, I/O or resources in scope | Demonstrate controlled errors, cleanup and state preservation; retry/cancellation only as specified. | Leaked file/task, partial write, unbounded retry. |
| G10 Reproduction | MUST | Recreate result using recorded versions, inputs and instructions; clean setup for applicable repositories. | Only works in author's undeclared environment. |
| G11 Documentation | MUST | README or paper brief contains scope, usage, assumptions, results and limitations; named supporting docs consistent. | Incorrect commands or unsupported deployment claims. |
| G12 Performance | COND: required or claimed quality target | Correct matched baseline, workload, metric, repeats, resource budget and actual measurements. | Fabricated timing, incomparable work or untested required budget. |
| G13 Dependency integrity | COND: executable/dependency use | Exact interpreter and approved packages, reproducible installation and relevant import checks. | Invented API, unreviewed dependency, accidental local import. |
| G14 Integration and recovery | COND: components, persistence or release in scope | Exercise real owned interfaces in safe local environment; verify prescribed failure/recovery and clean state. | Unit tests pass but CLI/storage integration fails. |
| G15 Independent competency | MUST | Fresh A0 attempt, explanation, modification and relevant debugging evidence at current depth. | Copied implementation or no independent demonstration. |
| G16 Evidence integrity | MUST | Versioned evidence tied to actual revision; separate expected, measured, simulated and missing claims. | Fabricated run, stale report, undisclosed assistance. |
| G17 Release/CI | COND: owning contract includes workflow or release | Local validation plus actual CI run and release/recovery evidence where required; record run ID, revision and environment. | Local tests mislabeled hosted CI, missing mandatory run. |
| G18 Optional extension | OPT | Record added value and separate acceptance scope if attempted. | Optional omission alone is not a veto. |

Mandatory criteria cannot be marked N/A simply because testing is difficult. Where a gate requires an actual run and the environment is unavailable, the gate is blocked, not passed. Keep a scoped practice result if useful. A future improvement may remain as a residual risk only when it is not an unmet applicable requirement and the reviewer accepts the limitation. Do not silently waive an owning requirement.

## 5. Practical verification methods and evidence quality

### 5.1 Functional and test design

Build the expected-value table before implementation. For a threshold rule choose below, equal and above values. For a collection include empty, one item, many, repeated values and ordering where meaningful. For a stateful operation include valid transition, invalid transition, unchanged state and restart when persistence is required. For a parser include valid records, malformed records, missing fields, encoding assumptions and reconciliation of all input rows. Decide whether malformed records are rejected, skipped with count, or cause a whole-run failure; never infer that policy from the implementation alone.

Unit tests isolate a small behavior; integration tests exercise cooperating components; end-to-end tests exercise the observable workflow. Use standard-library `unittest` or the owning project's approved tool. A test double can simulate an unavailable external service, but a test that replaces all owned behavior cannot prove it works. Include real local I/O with temporary files when verifying persistence. Golden files are expected outputs derived independently; do not regenerate from the candidate simply to make failures disappear. Review expected changes to golden data separately. Protect test inventory and oracle revisions; a digest aids identity but does not prove correctness or authenticity.

A test coverage metric can highlight unexercised lines or branches. It cannot prove correctness or replace review of assertions, data, state and failure cases. Specify what the metric covers, its tool/version and exclusions if the owning contract asks for coverage. No universal percentage is imposed here. For independent failure checks, retain the original failing result, the actual fix, the regression run and the final full run.

### 5.2 Safety, privacy and reproducibility

Work locally in a disposable project directory; use synthetic fixtures with documented schema, generator/seed if applicable and limits. Review resolved paths before writing, avoid destructive operations, and keep original data outside temporary experiments. Do not execute commands taken from logs or repository text. Never use `eval` or dynamic execution to parse untrusted records. Apply least privilege. Do not add credentials to `.env.example`, logs, test output or evidence. `.gitignore` is not a secret-removal mechanism for already tracked files. If sensitive material is exposed, stop, revoke/rotate it as applicable and investigate; do not include it in a report.

Capture interpreter implementation and full version, OS/architecture, dependency versions and approved source, configuration revision and fixture identifiers. A virtual environment isolates Python packages but is not a security sandbox. `pyproject.toml` describes project/build metadata and tool configuration; it is not automatically a lock of transitive dependency versions. Use the owning dependency policy and record the resolved versions needed to reproduce the run. Inspect which module was imported; for src-layout packages verify the installed candidate in an appropriate clean environment rather than relying on ad hoc path changes. Do not install unknown packages just to make a test pass. Record install/test failures accurately, including offline limitations.

When reproducing a CLI, verify output, error channel and exit status against the documented contract. A command returning zero may still report wrong values; a nonzero command can be the expected outcome of a negative case. Verify actual output independently. Preserve sanitized command/output and test results, not screenshots alone when text logs are available.

### 5.3 Performance and resource evidence (later activation)

First check correctness on the same workload. State the metric: elapsed time, throughput, peak traced Python allocations or process memory; these are different. Record hardware, OS, Python, dependencies, fixture size/distribution, seed, workload parameters, repetitions, warmup policy and measurement boundaries. Compare equivalent work and output with baseline; separate setup if justified and disclose it. Report actual repeated values and summary (e.g. median and range) rather than a single conveniently chosen run. Do not generalize a tiny local benchmark to a production service. If comparing elapsed time, speedup = baseline elapsed / candidate elapsed, for positive times with identical measured work; percent reduction = (baseline − candidate)/baseline × 100. Report units and denominators. A theoretical O(n) bound is not a timing result.

For P08 streaming, include large but bounded synthetic input, low and high key cardinality, and state the limits on record length and aggregation size. Lazily reading lines does not bound the total if groups or one line can grow without bound. `tracemalloc` tracks Python allocation activity and is not a total process-RSS meter; record what is actually measured. Use a declared tolerance or regression criterion from the owning contract; no fabricated memory numbers or universal speedup target. For P07 cap workers/in-flight tasks, attempts and time; test cancellation/cleanup against a controlled fake/local target. Do not claim hard cancellation of arbitrary running threads or CPU work; document the chosen model's limits. Use monotonic elapsed-time measurement and deterministic synchronization where feasible, rather than fragile sleeps as the sole correctness oracle.

### 5.4 Evidence categories and permitted claims

| Evidence type | What it supports | What it does not prove |
|---|---|---|
| Documented semantics | Versioned language/library rule | That your code executed correctly |
| Analytical/expected | Hand-calculated total, expected result, complexity model | Observed output or speed |
| Observed local execution | Actual result from named command/revision/environment | Other platforms, production behavior |
| Observed automated test | Discovered and executed cases, statuses | All possible inputs or genuine independent mastery |
| Simulated failure / synthetic data | Behavior under stated controlled scenario | Actual customer incidents or customer data outcomes |
| Integration/CI observation | Specific component interaction or hosted run at a revision | Unexecuted workflow or deployment |
| Measured benchmark | Metric in stated workload and environment | Universal performance or business savings |
| Guided / A1–A3 | Practice, attributed assistance, reviewed output | A0 independent completion |
| Independent A0 | Own attempt and defense within assessed scope | Competency outside tested scope |
| Unknown / blocked | Identified evidence gap and next action | Pass, zero defect or production readiness |

A synthetic fixture can be used in an actual observed test: data provenance and execution status are separate dimensions. A locally reproduced failure is real evidence of the simulated scenario, not a live incident. A test log does not establish reviewer identity or assistance mode. State all dimensions explicitly.

## 6. Repository evidence and project ownership

Use the original tree without adding mandatory files. The same-number project brief defines scope; the repository `acceptance-criteria.md` owns its actual measurable pass conditions. Record evidence in the applicable existing documentation or link to authorized evidence artifacts; keep any run logs out of sensitive/public locations. No repository is implemented by this document. The following mapping is a planning scaffold, not a finalized acceptance contract.

| Existing artifact | Acceptance responsibility |
|---|---|
| Project companion `.md` | Scope, prerequisites, requirements, non-goals and independent tasks. |
| `acceptance-criteria.md` | IDs, classes, expected results, actual evidence references and scoped gate decision. |
| `README.md` | Setup, commands, example usage, expected output, limits and reproduction. |
| `architecture-and-decisions.md` | Interfaces, data flow, constraints, alternatives and consequences. |
| `learning-notes.md` where listed | Original attempt, lessons, mistakes, fixes and assistance/defense evidence. |
| `src/` and `tests/` | Candidate implementation and independently meaningful checks. |
| `pyproject.toml`, `.env.example` where listed, `.gitignore` | Approved package/configuration, harmless placeholders and repository hygiene. |
| `data/`, fixture or golden paths where listed | Synthetic input provenance, schema, expected-case identity. |
| `data-contract.md`, `config.toml` / `config/rules.toml` where listed | Matching input/configuration rules and validation; reject unsupported schema. |
| `runbook.md` where listed | Execution, failure handling, cleanup and recovery instructions. |
| `.github/workflows/ci.yml` where listed | CI configuration and actual run evidence, kept distinct. |
| `benchmark-report.md`, `security-review.md`, `release-checklist.md` where listed | Measured workload evidence, scoped security findings, release/rollback decision. |

For project admission see File 003 and File 004; the prerequisite sets below preserve their candidate baseline. Inherited dependencies apply. All illustrative expected values and failure examples require approval within each owning brief before they become actual project tests.

### P01 — `01-personal-expense-ledger-cli/`

**Companion:** `01-personal-expense-ledger-cli.md`. **Admission:** M01–09; revisit M17–18 for hardening.

**Scope:** Exact minor-unit amounts, CLI validation and storage reload.

**Proposed evidence cues:** 125 + 250 = 375; fresh process reloads saved records; reject malformed input without changing existing file.

**Original test-file anchors:** `tests/test_cli.py`, `tests/test_ledger.py`, `tests/test_storage.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Explain amount representation; independently add a summary variation and test persistence.

**Boundary:** No real financial data; do not claim accounting-product validation.

### P02 — `02-log-investigation-and-reliability-cli/`

**Companion:** `02-log-investigation-and-reliability-cli.md`. **Admission:** M01–09, M14, M17–18.

**Scope:** Parse timestamp/event fields, filter levels and report deterministic counts.

**Proposed evidence cues:** Hand-count synthetic lines; malformed lines accounted for; check filtering boundaries and safe error output.

**Original test-file anchors:** `tests/test_cli.py`, `tests/test_parser.py`, `tests/test_report.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Add a filter or report variation independently; explain malformed-line policy.

**Boundary:** Synthetic logs; no secret leakage or confidential production logs.

### P03 — `03-data-quality-and-transformation-pipeline/`

**Companion:** `03-data-quality-and-transformation-pipeline.md`. **Admission:** M01–09, M14, M17–18.

**Scope:** CSV schema, validated config, normalization, accepted/rejected output and reporting.

**Proposed evidence cues:** For a synthetic fixture reconcile input = accepted + rejected if those are exhaustive categories; verify transformations and rerun policy; invalid config produces stated failure.

**Original test-file anchors:** `tests/test_cli.py`, `tests/test_pipeline.py`, `tests/test_rules.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Add validation rule independently; compare config, data contract, fixture and report.

**Boundary:** No unauthorized data; no silent dropped records; no production ETL claim.

### P04 — `04-rule-based-risk-review-engine/`

**Companion:** `04-rule-based-risk-review-engine.md`. **Admission:** M01–11, M16–18, M20.

**Scope:** Deterministic review rules, precedence, conflict policy, explanations and golden cases.

**Proposed evidence cues:** Independently derive below/equal/above threshold and overlapping rules; compare decision and reason to golden fixture; reject invalid transactions as specified.

**Original test-file anchors:** `tests/test_engine.py`, `tests/test_io_cli.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Change one rule under a revised contract; update independently derived golden cases with review.

**Boundary:** Synthetic educational rules, not validated credit, financial-risk or regulatory decisions.

### P05 — `05-inventory-management-system/`

**Companion:** `05-inventory-management-system.md`. **Admission:** M01–11, M16–18, M20.

**Scope:** Domain model, valid state transitions, service/repository boundary, CLI and persistence.

**Proposed evidence cues:** Illustrative stock 5 minus 2 = 3; reject sale of 4 from 3; unchanged state after failure; integration and restart where specified.

**Original test-file anchors:** `tests/test_cli.py`, `tests/test_models.py`, `tests/test_repository.py`, `tests/test_service.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Implement a new legal transition without AI; defend invariants and repository separation.

**Boundary:** No early OOP requirement before M10; no real stock system.

### P06 — `06-reusable-python-validation-library/`

**Companion:** `06-reusable-python-validation-library.md`. **Admission:** M01–13, M16–17, M20, M22–23; M18 CI concepts.

**Scope:** Callable/typing/error contracts, decorators where applicable, packaging and CI.

**Proposed evidence cues:** Test valid/invalid values, expected exception type, callable interface, clean install/import and actual CI where required.

**Original test-file anchors:** `tests/test_contracts.py`, `tests/test_errors.py`, `tests/test_packaging.py`, `tests/test_validators.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Implement a new validator and test a compatibility case independently.

**Boundary:** No public package publication required; verify dependency identity.

### P07 — `07-concurrent-api-data-collector/`

**Companion:** `07-concurrent-api-data-collector.md`. **Admission:** M01–09, M11–12, M14, M17–21 (M19 mandatory).

**Scope:** Sync baseline; thread/process/async model comparison, bounded concurrency, timeout, retry and cancellation.

**Proposed evidence cues:** Controlled target returns success/transient/permanent error; bound active work and attempts; account for terminal outcomes and confirm cleanup; no runaway calls.

**Original test-file anchors:** `tests/test_client.py`, `tests/test_concurrency.py`, `tests/test_retry.py`, `tests/test_timeout_and_cancellation.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Explain workload model and limits; change a retry rule and test failure independently.

**Boundary:** Only mock/local approved targets; no paid API or uncontrolled network; no assumption that all running work can be forcibly cancelled.

### P08 — `08-streaming-log-processing-toolkit/`

**Companion:** `08-streaming-log-processing-toolkit.md`. **Admission:** M01–09, M12, M14–15, M17–18, M20–21; M19 conditional for concurrency.

**Scope:** Lazy file processing, incremental parsing/aggregation, benchmark and memory regression.

**Proposed evidence cues:** Compare output with reference on same fixture; measure bounded workloads and high cardinality; early stop closes resources; record actual metric and limits.

**Original test-file anchors:** `tests/test_aggregate.py`, `tests/test_memory_regression.py`, `tests/test_parser.py`, `tests/test_stream.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Add a streaming aggregation variation; defend memory budget and measure it after M21.

**Boundary:** Do not equate streaming with constant memory or claim measured gain from complexity alone.

### P09 — `09-plugin-based-task-execution-engine/`

**Companion:** `09-plugin-based-task-execution-engine.md`. **Admission:** M01–13, M16–18, M20, M22–23; M26 extra depth only if justified.

**Scope:** Explicit plugin contracts, allowlisted registry/discovery, deterministic dispatch and failure containment.

**Proposed evidence cues:** Unknown/duplicate plugin and invalid config handled as specified; approved failing plugin yields documented result; contract and integration checks.

**Original test-file anchors:** `tests/test_contracts.py`, `tests/test_plugin_isolation.py`, `tests/test_registry.py`, `tests/test_runner.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Add a trusted plugin against existing interface; explain registry and failure boundary.

**Boundary:** In-process plugin separation is not a secure sandbox; never load untrusted code.

### P10 — `10-production-python-application/`

**Companion:** `10-production-python-application.md`. **Admission:** All applicable core Stage 1 modules; stage gate after C02–C07; S-depth as justified.

**Scope:** Integrated application, config, logging, persistence, errors, recovery, packaging, CI, security and release.

**Proposed evidence cues:** One local vertical slice; unit/integration/CLI/security/recovery checks, measured performance, clean setup, release checklist and relevant idempotency policy.

**Original test-file anchors:** `tests/test_cli.py`, `tests/test_failure_recovery.py`, `tests/test_integration.py`, `tests/test_security.py`, `tests/test_unit.py`. File names establish intended coverage, not actual test behavior.

**Independent defense:** Defend architecture, implement unseen change, diagnose failure and reproduce release independently.

**Boundary:** Educational application; no live production, customer, SLA or compliance claim without separate evidence.

## 7. Five instructional module projects

These are separate from stage-level repositories. Do not force their small learning tasks into full package architecture, CI, advanced test frameworks or deployment. Their owning module's project brief and completion gate determine exact criteria. Use the evidence template at the end of this file. All evidence below is proposed, not an actual learner result.

| Project (exact path relative to C01) | Scope and suggested acceptance evidence | Independent defense / boundary |
|---|---|---|
| MP01 · `01-Computational-Thinking-and-Program-Design/Projects/01-trace-and-test-a-small-business-rule-algorithm.md` | Contract, decomposition, pseudocode/flowchart, trace, pre/postconditions and independently calculated normal/boundary cases. | New threshold or guard; correct a trace. No advanced Python requirement. |
| MP02 · `02-Python-Core-Language-and-Data-Types/Projects/01-interactive-expense-and-temperature-calculator.md` | Actual console/script output, arithmetic, types, monetary representation, formatting; temperature formula checks (0°C → 32°F, 100°C → 212°F using F = C × 9/5 + 32). | Change formula/input scenario unaided; explain precision and unsupported inputs. Robust exception recovery deferred to M06 where appropriate. |
| MP03 · `03-Control-Flow-and-Iteration/Projects/01-transaction-classifier-and-summary.md` | Synthetic classification rules, boundary equality, loops, termination, counts and empty input; hand-derived summary. | Change a threshold and re-trace; explain accounting invariant. |
| MP04 · `04-Functions-Scope-and-Functional-Programming/Projects/01-reusable-business-rule-function-library.md` | Function contracts, parameter/return semantics, defaults, scope, pure logic, side-effect separation, table-driven cases and refactor. | Independently add a function or modify contract and test; no advanced packaging or OOP framework. |
| MP05 · `05-Problem-Solving-Collections-and-Algorithmic-Habits/Projects/01-group-and-deduplicate-order-records.md` | Define identity and conflict policy, grouping, accepted/rejected/duplicate accounting, order, sorting and basic complexity. | Fresh dataset and policy change; compare results and explain data structure trade-off. |

Module project gates remain separate from stage project admission. Reusing a trace or utility is legitimate with attribution, but cannot be counted as two independent attempts. A separate fresh task provides new competency evidence.

## 8. Guided acceptance case: exact expense total

**Activation:** Read the trace now. Run the code after M04; error handling and automated testing after M06/M09. This is an illustrative isolated function and test, not the full P01 ledger or its final acceptance contract. Use a fresh disposable directory, no external dependencies or personal expense records. The domain contract for this exercise is a list of positive built-in integers in minor units (e.g. paise); empty list totals zero. Reject non-lists and values of the wrong type with `TypeError`; reject zero/negative entries with `ValueError`. Booleans are deliberately excluded even though `bool` subclasses `int`. This exercise does not accept subclasses or real currency conversions. No persistent side effects; input list remains unchanged even after rejection. Input list size is bounded by the lab environment, not an enforced production limit.

### 8.1 Requirements and independently derived oracle

| Requirement | Criterion | Case and expected result |
|---|---|---|
| REQ-01 exact total | AC-01 sum of amounts equals independent arithmetic | T-01 [125, 250] → 375; T-02 [] → 0; T-03 [1] → 1 |
| REQ-02 positive integer values | AC-02 reject unsupported values | T-04 [125, 0] → ValueError; T-05 [-1] → ValueError; T-06 [True] → TypeError; T-07 [1.5] → TypeError |
| REQ-03 list contract | AC-03 reject wrong container | T-08 (125, 250) → TypeError |
| REQ-04 nonmutation | AC-04 no change to list on success or failure | T-09 [125,250] unchanged; T-10 [125,0] unchanged |

Paper trace: initial total 0; first item makes 125; second makes 375. The expected result comes from arithmetic, not from running the proposed function. For [125,0], rejection is expected after validating the second entry; the original list must remain [125,0]. Integer arithmetic avoids binary floating-point representation of fractional currency for this deliberately minor-unit contract.

### 8.2 Candidate implementation

Save as `expense_total.py` in the disposable directory. These two files are lab examples only; do not add them to the curriculum tree as required deliverables.

```python
def total_minor_units(amounts):
    if type(amounts) is not list:
        raise TypeError("amounts must be a list")
    total = 0
    for amount in amounts:
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if amount <= 0:
            raise ValueError("amount must be positive")
        total += amount
    return total
```

Save as `test_expense_total.py`.

```python
import unittest
from expense_total import total_minor_units


class AcceptanceTests(unittest.TestCase):
    def test_T01_exact_total(self):
        self.assertEqual(total_minor_units([125, 250]), 375)

    def test_T02_empty(self):
        self.assertEqual(total_minor_units([]), 0)

    def test_T03_single(self):
        self.assertEqual(total_minor_units([1]), 1)

    def test_T04_zero(self):
        with self.assertRaises(ValueError):
            total_minor_units([125, 0])

    def test_T05_negative(self):
        with self.assertRaises(ValueError):
            total_minor_units([-1])

    def test_T06_bool(self):
        with self.assertRaises(TypeError):
            total_minor_units([True])

    def test_T07_float(self):
        with self.assertRaises(TypeError):
            total_minor_units([1.5])

    def test_T08_wrong_container(self):
        with self.assertRaises(TypeError):
            total_minor_units((125, 250))

    def test_T09_nonmutation_success(self):
        amounts = [125, 250]
        self.assertEqual(total_minor_units(amounts), 375)
        self.assertEqual(amounts, [125, 250])

    def test_T10_nonmutation_failure(self):
        amounts = [125, 0]
        with self.assertRaises(ValueError):
            total_minor_units(amounts)
        self.assertEqual(amounts, [125, 0])


if __name__ == "__main__":
    unittest.main()
```

Run in the disposable directory using your approved interpreter (`python3` or `py -3` if that is your selected command):

```text
python --version
python -m unittest -v test_expense_total
```

Expected: ten tests executed, all pass and exit status zero. These are expected outcomes for your run, not a record that you executed it. The separate review report records author-side verification. The function visits each input element at most once; O(n) iterations and constant number of auxiliary variables under the introductory fixed-size/unit-cost integer model. Python integers can grow; their arithmetic/storage cost depends on magnitude, so this is not a literal constant-byte guarantee. No timing claims are made.

### 8.3 Controlled failure and restoration

Copy the correct file to a safe scratch copy or preserve its content. In the disposable candidate only, change `if amount <= 0:` to `if amount < 0:`. This silently admits zero. Keep the exact tests unchanged. Predict that T-04 and T-10 fail while other tests pass. Run the same command, record actual counts, exit status and error messages. T-10 should fail on missing exception; the subsequent unchanged-state check is not reached in that defective path. Restore the correct code, rerun all ten tests and retain both results. An unchanged test file plus matching result identities makes the comparison inspectable. No mutation tool or external system is required.

### 8.4 Traceability and scoped decision

| Requirement | Cases | Expected | Actual / evidence link (fill after your run) |
|---|---|---|---|
| REQ-01 | T-01–T-03 | 375, 0, 1 | — |
| REQ-02 | T-04–T-07 | declared exceptions | — |
| REQ-03 | T-08 | TypeError | — |
| REQ-04 | T-09–T-10 | unchanged list | — |
| G07 test effectiveness | defect + restoration | failure detected, full suite restored | — |
| G15 independent competency | fresh A0 task and explanation | reviewer checks owning criteria | — |

Even if all ten checks pass, the isolated function is not accepted as a full ledger: no CLI, persistence, restart, package, broader safety or independent implementation has been demonstrated. If you copied the example, record P (practiced) in File 004 after your actual attempt; do not mark V solely on this test run. A gate decision requires all applicable evidence, including independent work. A missing required run is AE or B according to File 004, not a pass.

## 9. Reusable evidence packet and acceptance decision templates

Use these copyable records in the appropriate existing project documents. They complement File 006's assistance record and File 004's tracker. Do not invent a new mandatory repository file. Use actual paths/commit IDs or a versioned snapshot/digest when Git is not yet taught. A digest identifies bytes, not source authenticity. Sanitize evidence before sharing.

### 9.1 Contract and traceability record

```text
Project / scope / owning brief and revision:
Candidate revision (commit or snapshot/hash):
Admission evidence IDs and date:
Non-goals / assumptions / unresolved ambiguities:
Data rights / synthetic fixture ID and revision / schema:
Applicable environment and resource/permission bounds:
Requirement ID / class (MUST, COND, OPT) / trigger:
Acceptance criterion ID / measurable pass condition:
Case IDs / oracle derivation / oracle revision:
Expected output, state, error behavior and units:
Actual run ID(s) / reviewer / outcome:
Open issue / owner / next action:
```

| Requirement ID | Criterion ID | Class / trigger | Test or trace IDs | Expected | Actual evidence ID | Result | Issue |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — |

Check both directions: every applicable requirement has evidence; every test relates to a requirement or justified exploratory risk. An unmapped test is not automatically useless, but identify why it exists. A changed requirement requires reviewed oracle revision and reevaluation, not an unexplained test edit.

### 9.2 Run and evidence manifest

```text
Evidence ID / claim ID / run date and timezone:
Evidence kind: expected | observed | simulated | measured | unknown (describe dimensions)
Candidate revision/hash and test/fixture/config revisions:
Interpreter implementation/version / OS / architecture:
Approved dependency versions / setup method / relevant tool versions:
Command(s) and working directory / input(s) / bounded workload:
Expected result and derivation reference:
Actual stdout/stderr or sanitized log path / exit status:
Discovered / selected / executed case IDs:
Pass / fail / error / skip / expected-failure / unexpected-success counts:
State before/after and cleanup / failure or regression evidence:
Assistance mode and attribution / reviewer identity and role:
Limitations / redactions / evidence location and identity:
```

Use disjoint outcome counts as defined by the tool; don't sum overlapping tool counters. Record collection errors and unexpected successes explicitly. When no run occurred, mark not executed and leave actual output blank. A benchmark record additionally includes metric, workload equivalence, baseline revision, repetition policy, raw samples, summary, resource budget and threshold/decision. A CI record includes actual workflow run link/ID, job and candidate revision; an unrun YAML file is configuration evidence only.

### 9.3 Independent defense and remediation

```text
Assessed skill / required depth / project gate:
Fresh task or reviewer-controlled case (not previously solved):
A0 environment / permitted ordinary documentation / accommodations:
Original reasoning / manual trace / implementation artifact:
Actual result and independent tests / failure diagnosis:
Unaided modification and regression evidence:
Reviewer (self or separate) / observed gaps:
Remediation task / required fresh reassessment / evidence IDs:
```

For a defect record severity by impact (correctness, data loss, safety, reliability, documentation etc.), affected criteria, observed reproduction, suspected versus confirmed cause, reviewed change, regression and full-suite results. Keep the old result. If a baseline or oracle was wrong, record the independent rationale and approval for changing it. If evidence has become stale due to a revision, tool or contract change, mark R where appropriate and reassess dependent decisions; do not delete historical evidence.

### 9.4 Acceptance record and decision rules

```text
Project / accepted scope / candidate revision:
Admission decision and prerequisites:
Applicable MUST + triggered COND criteria and evidence IDs:
Untriggered COND / N/A reasons and optional omissions:
Failed criteria / missing evidence / unresolved risks:
Independent demonstration and reviewer role:
Reproduction / test / security / applicable CI and performance evidence:
Decision: open | passed | blocked | reopened
Reason / reviewer / date / next action:
Change triggers that invalidate or reopen this decision:
Tracker link and status (File 004):
```

Decision algorithm (paper procedure, not a software engine): if a safety/authority or prerequisite problem prevents work, stop and record blocked. If a mandatory or triggered criterion fails, acceptance cannot pass; record open with remediation or blocked if evaluation cannot proceed. If mandatory evidence, independent assessment or required approvals are absent, do not pass. If all applicable criteria and required reviews are satisfied, record passed for the precise revision and scope. If relevant changes invalidate accepted evidence, reopen and reevaluate. Optional omissions do not block a pass. When applicable, preserve the distinction between initial admission and later hardening; a scoped milestone can pass but cannot count as full repository acceptance until all owning requirements are met.

No production, deployment, customer, regulatory or performance claims beyond the supported evidence. Project acceptance does not automatically establish module, category or stage completion; File 009 and owning gates decide those. A curriculum file being generated or reviewed does not establish that the learner has performed a project.

## 10. Independent practice and mastery check

### Activity A — Orientation (now, paper-first)

Choose MP01 or preview P01. Write three candidate requirement/criterion pairs, one below/equal/above boundary case, one failure case, one explicit non-goal and one independent evidence plan. Determine which G01–G18 rows apply and why. Identify one blocked prerequisite or missing specification rather than marking everything pass. Provide the traceability table and a decision record with actual-result fields unfilled. No code is required at orientation.

### Activity B — Independent implementation (after M04/M06/M09 as appropriate)

Build a small synthetic stock-reservation function under a mentor-agreed contract: positive integer initial stock or zero; positive integer requested quantity; reject insufficient stock; never mutate the caller's input record; explicitly decide error behavior. Work out expected outcomes before implementing, including equality, over-request and zero quantity. Use an independently derived test table. Do not copy the expense solution. Record your own initial design, A0 attempt, test results and one controlled regression/restoration. Full solution intentionally withheld. Do not build a full inventory repository until its admission requirements pass.

### Activity C — Review and reproduction (after relevant later modules)

Choose an admitted stage repository. Review one requirement that is not tested, one integration or failure boundary and one proposed performance/quality claim. Reproduce a candidate in a clean approved workspace; record exact commands and actual results. Demonstrate a fresh bounded change without AI, then run the relevant regression and full suite. If any required tools or materials are absent, record the blocker and the correct scoped decision. No live account or paid service is needed.

### Mastery questions (answer before feedback)

1. Why is a successful program exit insufficient evidence of correctness?
2. How does an oracle differ from the output of the implementation?
3. When does a conditional criterion become mandatory, and when is N/A legitimate?
4. Why can a benchmark not compensate for a failed correctness check?
5. How would you prove that a rejected inventory change did not alter stored state?
6. What evidence distinguishes a local workflow simulation from actual hosted CI?
7. Why is a virtual environment not a security sandbox?
8. What should happen when a previously accepted requirement changes?
9. How do you distinguish AI-assisted practice from independently demonstrated competency?
10. Why can a local educational application not automatically claim production readiness?

Pass orientation when you can explain the vocabulary, create a traceable acceptance plan, correctly identify at least one unresolved or failed item and justify its decision, and distinguish actual evidence from expected output. This proposed orientation check does not replace the owning M00 or stage gate. If a concept is unclear, revisit the relevant section, derive a different case and reassess. For executable work, the applicable tests and independent demonstration must actually occur. Do not assign yourself a numerical mastery score from reading this document.

## 11. Navigation and subsequent ownership

Use [core-vs-specialist-topic-map.md](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md) for depth classifications, [learning-plan.md](../SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) for schedule, [prerequisite-and-learning-sequence.md](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) for admission, [progress-tracker.md](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) for learner and project status, [stage-2-and-stage-3-boundary-map.md](../SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md) for technical ownership, and [ai-assisted-coding-verification-rules.md](ai-assisted-coding-verification-rules.md) for A0–A3 and test integrity.

The next scheduled file, `source-and-version-register.md`, owns authoritative source/version records; `stage-completion-gates.md` owns stage-level aggregation and decisions. They are planned dependencies, not already approved content. Apply actual shared templates once available. Advanced test architecture (M20), concurrency (M19), profiling (M21), package release (M22), and code review (M23) retain their technical depth. Discipline 14 owns advanced coding-agent workflows; DevOps owns deeper CI/CD and operational delivery; Shipped Projects Portfolio owns higher-maturity release/claim evidence. Do not add their entire requirements to foundational exercises. Use the project-specific briefs and acceptance criteria as they are developed.
