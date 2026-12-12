# Module 25 — Completion Gate: Data Visualization and Notebook Workflows

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `25-Data-Visualization-and-Notebook-Workflows/`  
**File position:** 86/88 (category); 12/14 (module)  
**Document purpose:** Evidence-based competency verification and progression decision.  
**Policy:** Proposed local completion framework; approved stage governance and shared evidence, test and code review standards take precedence.  
**Initial learner status:** `not started`. No implementation, examination, reviewer approval or mastery is implied by this document.

## 1. Purpose and learning objectives

This gate answers a different question from the module [README](README.md): can you independently produce a correct, interpretable and reproducible technical report using a validated input, reusable Python modules and a verified notebook environment? Reading all eight lessons, copying a working script, generating a chart or receiving a successful execution status is not sufficient. A report can be visually polished yet analytically wrong; two consumers can agree because they share the same defect; a notebook can run from a previously initialized kernel and fail from a clean one. This assessment requires evidence for each of these distinctions.

At exit, demonstrate that you can:

- Explain the Figure/Axes/Axis/artist model and manage plot creation, configuration, rendering and cleanup independently.
- Select an appropriate chart for comparison, trend, distribution, relationship or composition, defend its scales, grouping, denominator, missing-value policy and units, and detect misleading encodings.
- Use Seaborn and Plotly Express intentionally, account for aggregation and uncertainty, and compare actual plotted data across library representations.
- Produce legible report-ready static figures and an evidence-linked interactive representation with consistent source, scope and metric definitions; export and inspect the files rather than merely checking that a path exists.
- Explain notebook documents, frontend, server and kernel, diagnose hidden or stale state, and execute the reviewed notebook from a fresh kernel.
- Parameterize and execute notebooks with native Papermill, preserve actual success/failure evidence, and use native nbstripout to verify output hygiene without confusing it with sanitization or environment isolation.
- Prove interpreter and kernelspec identity, document dependencies and input/source hashes, and recreate an environment independently from its recorded specification.
- Refactor stable data-processing logic into tested reusable modules, integrate CLI and notebook consumers, and demonstrate independent known-answer and negative testing.
- Apply validation, exception handling, resource ownership, safe local execution and privacy policies while explaining their limitations. Defend and modify your implementation without AI assistance.

The module exit outcome is **reproduce report metrics with tested Python modules and clean kernel execution**. The module does not certify production dashboard deployment, general BI competency, advanced packaging, ML training or universal reproducibility. See the [module roadmap](roadmap-Data-Visualization-and-Notebook-Workflows.md) for the study plan.

## 2. Entry conditions and assessment rules

### 2.1 Prerequisite readiness

Complete the diagnostic in [README §3](README.md#3-prerequisite-diagnostic). Before attempting the integrated assessment, demonstrate a small independently written function returning counts, a correct fraction or `None`, explicit UTF-8 CSV handling, JSON serialization of null, an independently calculated oracle and a failing test on intentionally incorrect behavior. Know how to identify the interpreter and import origin, inspect a local Git diff, distinguish an expected contract failure from a program defect, and close a file on failure.

| Prerequisite | Evidence to bring | If missing, revisit |
|---|---|---|
| Python expressions, functions and collections | Independent function, list/dict iteration and return contract | Stage programming fundamentals |
| Exceptions, validation and resource lifecycle | Controlled invalid-input failure and cleanup demonstration | Module 06 |
| CSV/JSON, files and CLI | Explicit header/encoding, null serialization and exit status | Module 07 |
| Environments and imports | Interpreter, package versions, module origin and local venv | Module 08 |
| Tests and debugging | Known-answer, boundary and negative test; deliberate failure | Module 09 |
| Mathematics, descriptive statistics and utilities | Counts, mean, median, fraction, seed, hash interpretation | Module 14 (including 14.13) |
| Bytes and text where relevant | Distinguish raw bytes from decoded text; report invalid UTF-8 | Module 15 |
| Git basics and chart reading | Inspect working/staged changes; read axes and units | Prerequisite Git material and basic arithmetic |

Use the dependency-aware learning sequence in README §4: SC01 (25.01 → 25.02 → 25.03 → 25.06), then 25.04, 25.05's introductory concepts, 25.07, the complete native 25.05 exercises, and 25.08. The original file numbering is unchanged. Do not skip 25.07 just because 25.05 appears earlier.

### 2.2 Assessment conditions

The following are proposed local assessment conditions rather than claims about an institution's examination policy. Use approved stage conditions when available.

| Phase | Allowed assistance and required behavior | Evidence |
|---|---|---|
| Preparation | Lessons, official docs and guided labs; review all code before execution. Use only local synthetic fixtures and trusted package sources. | Lab notes, versions, original and modified code, observed checks. |
| Independent retrieval | First answer without notes, AI or answer cues; explain mechanism in your own words. Revisit references after the initial attempt. | Initial response, corrections and delayed retry. |
| Independent programming | Implement new variations without AI or copying full solutions. Official API references may be consulted after initial reasoning; record what you consulted. | Predictions, source diff, test oracles, execution and interpretation. |
| Integrated project | Follow the [project specification](Projects/01-reproducible-data-quality-notebook.md); AI assistance during development must be disclosed and checked, not used to replace independent work. | Learner-owned repository, native runs and artifacts, tests and decision log. |
| Final independent defense | No AI, no generated full solution, no hidden prepared output. Explain choices and perform changed-input, defect and failure tasks on a disposable copy of your implementation. | Live demonstration or private recording with actual observations. |
| Remediation and reassessment | Consult owner lesson, fix the isolated issue, rerun failed and regression checks, then re-explain without AI. | Before/failure/after evidence linked to the same competency. |

No GPU, paid API, real customer data or cloud service is required. Work in a private, authorized local workspace with bounded fixtures. Use a separate run directory for each attempt. Do not modify the curriculum repository as a substitute for building the learner project. If a tool is unavailable, document the exact blocker; do not download untrusted binaries, bypass permissions, modify system Python or substitute a different tool and label it native success.

### 2.3 Status semantics and evidence integrity

Use the following four statuses for **competency and gate records**, matching the category roadmap and project specification:

| Status | Meaning | Next action |
|---|---|---|
| `not started` | No actual attempt or evidence. | Perform the check. |
| `in progress` | Attempt underway, incomplete evidence or a failed attempt requiring repair. | Record the failure separately; diagnose, repair and retest. |
| `blocked` | Required check cannot be completed because a dependency, environment, prerequisite or authorized resource is unavailable. | Record actual command/error and affected check, resolve or escalate. |
| `passed with observed evidence` | All required conditions for this check have been observed and recorded on the relevant source and environment. | Preserve evidence; recheck after changes that invalidate it. |

A **run** can have a failed status even though a competency remains `in progress`; the project manifest uses its own status vocabulary (project §15). An expected failure that is correctly detected is a successful negative test, not a successful report from invalid data. Distinguish failure of the software, failure of the test oracle, execution blockage and missing evidence. A missing record is not a pass. Do not infer learner competence from a curriculum author's test result. A self-review is not independent peer approval.

## 3. Eight required lesson-level competency gates

Each lesson below requires its original exercises and mastery criteria, an independent executable example, an explanation of mechanism and trade-offs, and an observed negative test. The examples below are assessment prompts, not complete implementations or replacement exercises. Predict the output before running, create code in a scratch workspace, test the actual values or behavior, vary one condition and explain the result. Keep positive, boundary and negative evidence tied to the lesson. One artifact may support more than one gate if the separate competency is actually demonstrated.

| ID / owner lesson | Required theoretical knowledge | Required independent practical evidence | Required negative / boundary check |
|---|---|---|---|
| L01 — [25.01 Figure and Axes](SC01-Visualization-Fundamentals-and-Chart-Libraries/01-matplotlib-figure-and-axes-model.md) | Figure, Axes, Axis, artists, explicit OO plotting, coordinate systems, renderer/backend and DPI. | Two labeled Axes, line/bar and histogram values predicted and tested; export PNG and SVG, inspect readability, explain raster dimensions and close owned figures. | Introduce a wrong bar height or label that a meaningful check catches; controlled export failure leaves no owned figure open. |
| L02 — [25.02 Chart choice](SC01-Visualization-Fundamentals-and-Chart-Libraries/02-choosing-the-right-chart.md) | Comparison/trend/distribution/relationship/composition; bin edges and density; quartiles and outliers; aggregation, scale, missing data and causation limits. | Choose charts for one table; compute histogram and pooled rate independently; test chart artists/values; justify a zero baseline or documented scale exception and represent a missing day as a gap. | Detect a misleading line on unordered categories, false association from reordered pairs or wrong rate/denominator; verify an empty observation remains undefined. |
| L03 — [25.03 Seaborn and Plotly](SC01-Visualization-Fundamentals-and-Chart-Libraries/03-seaborn-and-plotly.md) | Matplotlib-based statistical graphics, axes/figure-level functions, traces/layout, estimators, SD vs SE/CI, bootstrap assumptions, hover/legend vs data filtering. | Same measured x/y pairs in both libraries (including duplicate observations); independently computed group means; explicit estimator/errorbar configuration; seeded interval repeat and inspect static/HTML output. | Detect changed group aggregate or incorrect pair count; explain why hidden traces and HTML can expose data, why legend toggling is not removal, and verify the selected data population. |
| L06 — [25.06 Report figures](SC01-Visualization-Fundamentals-and-Chart-Libraries/06-figures-for-reports-and-dashboards.md) | Visual hierarchy, accessibility, captions/units, static versus interactive format, dimensions and resolution, filter/scope integrity. | Static PNG and SVG plus interactive trace/HTML from one tested aggregate; inspect full, filtered and empty reports; include source, time/day scope, sample size and denominator; text equivalent, consistent scales and non-color cues. | Deliberately mismatch a rate or filter and detect it; verify no-data label, integer count ticks and a meaningful gap, no output overwrite, closed figures on failure. |
| L04 — [25.04 Jupyter workflows](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/04-jupyter-notebook-workflows.md) | Notebook file vs process, frontend/server/kernel, cell order/counts, retained state, stale derived values, saved outputs and safe execution. | Build notebook from local fixture; reproduce out-of-order success and then clean-run failure; repair dependencies and obtain two independent fresh-kernel runs with correct known answers and inspected plots. | Observe intended `NameError` or stale-value error; a failed assignment must not authorize use of an old value; malformed file fails rather than reporting empty. |
| L05 — [25.05 Papermill and nbstripout](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/05-reproducible-notebooks-with-papermill-and-nbstripout.md) | Parameter cell tag and injected values, derived parameter order, source vs executed notebook, execution status, output stripping and Git stage, secrets and reproducibility limits. | Two actual native Papermill runs with separate outputs and differing input parameters; check effective parameters, metrics and status; native verify/strip/verify on disposable copy, compare code/tag/order, inspect Git diff and preserve evidence. | Native malformed-input run fails; dirty copy verify fails for strip-related reason; detect stale derived parameter; stripped source still requires privacy review. Diagnostic nbclient/nbformat workflows are not substitutes. |
| L07 — [25.07 Kernel environments](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/07-notebook-kernel-environments-and-reproducible-execution.md) | Kernel specification, interpreter/prefix, module origin vs distribution version, explicit pip, cwd, deterministic inputs, seed and tolerances, fresh kernel vs fresh installation. | Register kernel from intended isolated environment, inspect actual interpreter and imports, run twice with documented versions/hashes, recreate fresh dependencies and verify execution in the newly created environment. | Wrong kernelspec or borrowed external dependency rejected; changed input detected; record exact installation failure if blocked. A diagnostic pass cannot fulfill isolation/recreation. |
| L08 — [25.08 Reusable modules](SC02-Notebook-Execution-Reproducibility-and-Code-Reuse/08-moving-reusable-notebook-logic-into-tested-modules.md) | Separation of domain logic, I/O, visualization and orchestration, explicit function interfaces, imports, configuration, refactoring vs new behavior, known-answer oracle vs equality. | Refactor validation/aggregation; import from notebook and CLI without duplicate computation; test original behavior, empty/malformed inputs, changed configuration and actual output equivalence. | Both consumers can agree on wrong output: deliberately mutate shared denominator, observe independent failure, restore and rerun. Import should not read data, write files or print a report. |

### 3.1 Lesson retrieval and exercise requirements

Use the original lesson assessment sections, not an average across lessons. The following are their proposed local retrieval thresholds; the owner file defines all critical questions, exercises and mini-project requirements. A threshold is a minimum, not permission to leave safety/correctness misconceptions unresolved.

| Lesson gate | Original retrieval threshold | Practical requirement |
|---|---|---|
| L01 | 10/12 including the specified critical questions | All D1–D5, G1–G2, I1–I4, original lifecycle/defect checks. |
| L02 | 12/14 including the specified critical questions | D1–D3, G1–G2, I1–I4 and mini-project. |
| L03 | 13/16, all specified critical questions | Both suites, G1–G2, at least two independent exercises including E4, mini-project; record blocked checks. |
| L06 | 13/16; correct all errors before advancement | Mixed, filtered, empty, invalid inputs; static and interactive evidence, independent modification and defense. |
| L04 | 14/16, no errors on critical concepts | Both hidden-state defects, two clean runs, negative and empty cases, mini-project. |
| L05 | 13/16, all specified critical questions | Both native parameter runs, failure case, native strip/verify and staged inspection, repeat from documented environment. |
| L07 | 13/16 plus all critical practical checks | Kernel identity, isolation, fresh runs, new environment and independent verification. |
| L08 | 13/16 plus all critical concepts/practical checks | Six scripts, tests, parity, deliberate regression, independent exercises or approved equivalent, mini-project. |

Read the relevant lesson for full exercise conditions and the [practice questions](practice-questions.md) before final assessment. Answer independently before opening cues. Any unresolved critical misconception or missed mandatory exercise remains open. Repeat the delayed retrieval and debugging tasks after one day and one week, as specified by the lessons; record actual dates and results rather than elapsed study time as proof of mastery. A learner who can recite API names but cannot select, justify, modify and verify a chart has not passed.

### 3.2 Practical competency dimensions (cross-cutting)

The following dimensions are mandatory within the lesson/project evidence; they are not additional numerical scores. Record which evidence IDs demonstrate each one.

| Dimension | Review question and measurable evidence |
|---|---|
| Python programming and APIs | Can the learner write explicit function inputs/outputs, use loops and collections, import modules, invoke library APIs correctly and predict behavior without copied solutions? Inspect source and one independent changed task. |
| Data processing | Does the learner distinguish raw candidates, admitted records and measured accepted records; validate structural data before aggregation; maintain stable diagnostic order; produce correct JSON nulls? Inspect project T01–T10. |
| Validation and exceptions | Does the learner differentiate file failure from recoverable row rejection, handle specific anticipated failures, avoid swallowing unexpected exceptions or using assertions as validation, and return correct exit status? Inspect T08, T11–T13, T19. |
| Resource lifecycle | Bounded reads, context managers, figure ownership transfer/cleanup, actual kernel shutdown, timeout supervision and no writes to existing run directories; inspect T09, T11, T16 and controlled failure evidence. |
| Testing and debugging | Actual independently calculated known answers, meaningful negative tests, no central-logic mocking, explicit tracebacks, controlled defect and restored passing runs; inspect T01–T10 and T22. |
| Library and API usage | Correct plotted values, statistical population and uncertainty settings; no misleading axes or inaccessible reliance on color; decode and visually inspect charts; compare cross-library representations. |
| Reproducibility | Explicit interpreter, imports, versions, working directory, dependencies, input/source hashes and actual parameter injection; fresh kernel and freshly installed environment are independently checked. |
| Security and safety | Reviewed code, trusted packages, local synthetic inputs, bounded resources, output privacy, no secrets in source/metadata/HTML/Git; no unsafe shell interpolation or path bypass. |
| Independent problem solving | Learner predicts changed input, makes one new requirement change, writes oracle/test, detects defect and explains trade-offs without AI. Review actual defense, not just a completed file. |

## 4. Integrated project acceptance gate (mandatory)

Use [Projects/README.md](Projects/README.md) for execution navigation and the [Reproducible Data Quality Notebook specification](Projects/01-reproducible-data-quality-notebook.md) as the authoritative local contract. Complete M0–M7, all required deliverables, T01–T22 and G01–G09. Do not implement a simpler project that silently omits validation, native execution or reproduction.

### 4.1 Required independent analytical oracles

The project classifies raw records according to the defined admission policy; earlier lessons often analyze already-recorded processing outcomes. Do not substitute the earlier eight-attempt fixture for the five-candidate mixed fixture. Use the exact seven project CSV fixtures and Section 7.8 of the specification for all summary fields, reason counts and ordered diagnostics. This table is a compact checkpoint, not a replacement for the full oracle.

| Fixture | Total | Accepted | Rejected | Rejection fraction | Measured accepted latency count | Mean ms | Median ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| mixed | 5 | 4 | 1 | 0.2 | 3 | 200 | 200 |
| comparison | 4 | 2 | 2 | 0.5 | 2 | 200 | 200 |
| empty | 0 | 0 | 0 | null | 0 | null | null |
| all-valid | 2 | 2 | 0 | 0.0 | 2 | 5000 | 5000 |
| all-invalid | 2 | 0 | 2 | 1.0 | 0 | null | null |
| multi-issue | 4 | 1 | 3 | 0.75 | 0 | null | null |
| malformed | — | — | — | — | — | — | — |

`malformed` must produce a file-level failure, not a successful partial or empty report. `empty` is a valid header-only file; zero candidates means undefined fraction, not 0%. `all-invalid` is a successful computation with positive denominator and rate 1.0. Counts and the diagnostic list must reconcile, and reasons may overlap. The first syntactically valid ID reserves that ID even if other fields in the row are invalid; subsequent appearances are duplicates. Raw missing-latency counts and accepted missing-latency counts have different populations. Measured zero is not missing. In the mixed fixture, measured accepted latencies are 100, 300, 200: mean 200 and median 200; the rejected row's latency is excluded. In the multi-issue fixture, three rejected candidates produce five reason occurrences. Recompute these numbers manually before running and compare with actual output.

The expected plot heights in Accepted, Rejected order are `[4, 1]`, `[2, 2]` and `[0, 0]` for mixed, comparison and empty respectively. A comparison view may not redefine the denominator. Require exact integers, keys, reason ordering and nulls; for finite floating results use the project's `math.isclose` tolerances (`rel_tol=1e-9`, `abs_tol=1e-12`) where necessary. JSON must reject NaN/Infinity. Compare report values, not entire notebook or PNG byte sequences as a proxy for analytical equality. Hashes prove identity of recorded bytes, not correctness or authenticity on their own.

### 4.2 Project test and acceptance traceability

All nine gates are critical. The full test assertions and fixtures in project §13 govern; this is a compact evidence index. A case may require multiple test methods or actual integration runs. Do not claim a particular number of test methods from the 22 scenario identifiers.

| Project gate | Required observed acceptance | Test scenario references | Evidence location to record |
|---|---|---|---|
| G01 — contract | All six valid-structure fixtures match every summary and diagnostic; malformed input fails completely. Exact field, duplicate, missing and reason policies, changed-input and boundary behavior. | T01–T10 | Independent oracle table and observed test output. |
| G02 — reusable architecture | One shared implementation for notebook/CLI; no import-time computation or side effects; safe input and real exit codes, output equals oracle. | T11–T14 | Source hashes, code review, CLI JSON/status. |
| G03 — correct visualization | Actual main PNG inspected, artist heights tested, empty rate explicitly undefined, second-library comparison justified and verified from same aggregate. | T15–T16 | PNGs, plotted values, captions, second-view evidence. |
| G04 — clean kernel | Actual intended kernel identified; restart/run-all works; hidden-state negative test observed and corrected. | T17 | Notebook, kernel identity, before/after execution records. |
| G05 — native automation | Two native Papermill runs, independent CLI/oracle agreement, separate executed outputs and valid injected parameters; native malformed run nonzero without accepted success manifest. | T18–T19 | Actual native command/status, notebook metadata, input/source hashes, metrics. |
| G06 — clean source | Native nbstripout dirty verify/strip/clean verify; source/order/tag unchanged, Git diff reviewed, evidence separately retained. | T20 | Native command/status logs, reviewed diff and sanitized evidence. |
| G07 — reproducibility | Fresh dependency installation succeeds, `pip check` passes, new intended kernel verified, tests and both native parameter runs repeated with correct results. | T21 | Fresh-environment setup log, actual versions/origins, hashes, reruns. |
| G08 — regression and safety | Deliberate shared defect detected independently, restored passing tests; bounded work, cleanup, no overwrite or sensitive-data leakage. | T16/T22; negative and limit tests | Before/failure/after records and security/resource inspection. |
| G09 — handover and defense | Complete learner runbook and all required sanitized evidence; learner independently explains and modifies the implementation. | T01–T22 evidence and defense §17.2 | Reviewed runbook, manifest inventory, actual defense observation. |

For quick coverage review, group the original test scenarios as follows; each must be evidenced, including scenario-specific assertions:

| Scenario IDs | Main behavior |
|---|---|
| T01, T02, T03, T04, T05, T06 | Known-answer mixed, comparison, empty, all-valid, all-invalid and overlapping-reason cases. |
| T07, T08, T09, T10 | Token/field boundaries, fatal structural failures, CSV syntax/limits, fresh calls and changed inputs. |
| T11, T12, T13, T14 | Bounded paths/hash/I/O, CLI success/failure, import behavior. |
| T15, T16 | Actual chart values and readable output, resource/write failures and no-clobber. |
| T17, T18, T19 | Intended clean kernel, two native parameter runs and native failure. |
| T20, T21, T22 | Native stripping/diff, new environment reproduction, deliberate shared regression and restoration. |

Record literal test IDs individually in the evidence log; the grouped table is not a way to mark a whole group passed after checking one representative case. The project resource policy is 65,536 input bytes, 1,000 candidates, at most 10×8 inches at 150 dpi, one main and at most one comparison figure per run, optional self-contained HTML at most 10 MiB, and at most 10 core executable cells. Initial startup and per-cell budgets are 60 seconds with a separate 10-minute supervised whole-run budget or bounded driver. Document justified changes permitted by the brief; do not weaken the byte/row limits, suppress failures or treat the manual timer as a sandbox. Check actual resource availability before creating a second environment. Retain only the authorized artifacts needed to verify outcomes.

### 4.3 Project grading (unchanged local rubric)

Use the original project §17.1 rubric. Do not invent a second module-level weighted score; lesson mastery and module gates are conjunctive requirements rather than points to average.

| Criterion | Maximum points | Full credit requires |
|---|---:|---|
| Input/quality contract and statistics | 25 | Complete rules, correct results, diagnostics and undefined policies. |
| Modular implementation and CLI | 15 | Explicit interfaces, shared logic, safe file boundary and verified output. |
| Visualization and interpretation | 10 | Accurate, readable main and comparison views. |
| Notebook and native execution | 15 | Clean kernel, two native parameters and failure evidence. |
| Output hygiene and version control | 10 | Native stripping, verified clean source and preserved evidence. |
| Environment reproduction and provenance | 10 | Actual fresh setup, identity, versions, hashes and reruns. |
| Tests, regression and resource safety | 10 | Independent oracle, boundary/error, defect and cleanup tests. |
| Runbook and independent defense | 5 | Clear handover and independent justification/modification. |
| Total | 100 | All evidence reviewed. |

Award 0 for absent evidence, half credit for partial demonstrated completion and full credit for complete demonstrated criterion, as specified in the project. Half credit for a five-point criterion is 2.5; do not round up to meet a threshold. Local project recommendation: at least **85/100 AND all nine critical project gates `passed with observed evidence`**. A blocked native-tool check cannot be offset by high theory marks, and a passing project score does not waive separate lesson or module requirements. Approved stage assessment policy takes precedence. Record an actual score only after reviewing learner evidence; the initial score is unassessed, not an assumed zero or passing grade.

## 5. Reproducibility and artifact audit

Before accepting the project, follow the runbook in project §15 and personally inspect the following evidence in the learner-owned workspace. These are verification actions, not claims that any artifact already exists. Run exact commands from the project specification in the intended environment, record actual exit status or method for interactive execution, and inspect results. Do not run untrusted notebooks merely to see whether they work.

| Evidence item | What the reviewer verifies |
|---|---|
| Reviewed source notebook | Clean source, correct parameter cell and derived assignments after injection, ordered dependencies, code/Markdown narrative; source hash recorded. |
| Source modules, tests and fixtures | Actual contents and revision; independent tests not derived from implementation; hashes of bytes used; no unexpected imports or side effects. |
| Native executed notebooks | Mixed and comparison, unique run IDs, actual parameters, actual intended kernel, correct metrics, no error output, chart data and CLI agreement; expected failure separate. |
| Environment evidence | Python, OS/architecture, resolved dependency spec, relevant versions/import origins, active prefix and kernelspec, `pip check`; separate recreation installation and runs. |
| Metrics and charts | Deterministic JSON schema, exact diagnostics/counts/nulls, tolerance for finite values, PNG decode/readability, bar heights, second-library comparison, proper scope and units. |
| Output-cleaning evidence | Native dirty and clean `--verify` results, in-place stripping only on authorized copy, preserved source code/tag/order, staged and unstaged diff review. |
| Run manifests | Actual timestamps and duration, command/status, effective parameters, input/source hashes, environment, test/oracle results, relative artifact paths, sizes/hashes and limitations; no self-referential manifest hash. |
| Failure evidence | Wrong denominator, malformed file, wrong kernel/hidden state, controlled export/write failure and resource/path constraints; actual failure diagnostic and restored correct behavior. |
| Privacy and handover | Synthetic data only, reviewed source/metadata/outputs/attachments/HTML and Git changes, sanitized records and separate original hashes, safe runbook, no secrets or private absolute paths in shared evidence. |

Separate dependency reproduction from deterministic analysis. A seed controls specified randomness in a given context, not all hardware/library behavior. A fresh kernel clears live state, not package/environment defects. `pip freeze` alone is not a portable lock and `pip check` alone does not prove correct results. Native Papermill success does not guarantee analytical correctness. A clean nbstripout verification does not prove secrets are absent. A self-contained HTML chart may include values not visible in the current view. Inspect source before running and contents before sharing. If a secret is encountered, stop distribution, follow the applicable credential revocation and incident procedure; do not merely remove the displayed output.

## 6. Independent engineering defense

Complete all seven tasks in project §17.2 without AI. Use a temporary copy or pure-function test for variations; do not silently alter the fixed acceptance oracle or permanently weaken the project allowlist. The reviewer may select a new synthetic variation that respects the same contract and ask for prediction, code, testing and explanation. Do not read the full solution; no complete assessment implementation is supplied here.

| Defense task | Required observation |
|---|---|
| D01 — population and arithmetic | Predict mixed/comparison results and explain rejected rows versus multiple reasons, raw versus accepted missing counts, and why empty fraction is undefined. |
| D02 — unseen valid candidate with missing latency | Predict effects on total/accepted/rejected/rate/missing metrics/mean; add an independent test and execute; explain difference from measured zero. |
| D03 — shared defect | On scratch copy change denominator, show CLI and notebook can agree incorrectly, demonstrate independent failure, restore and rerun relevant tests. |
| D04 — actual kernel | Identify kernel interpreter/spec/imports, demonstrate fresh execution, explain mismatch detection and difference from new environment creation. |
| D05 — automation boundaries | Explain what native Papermill and nbstripout establish, what neither proves, and why existence of output notebook does not imply success. |
| D06 — controlled failure | Demonstrate invalid input or write failure, show cleanup and preserved prior files, explain why a trusted local file boundary is not a hardened sandbox. |
| D07 — additional rule | Define one explicit new quality rule in an isolated variant, predict altered semantics, implement and test it, leave original contract/oracle intact. |

For each task, record initial prediction, code revision or artifact, actual result, what changed, test outcomes and explanation. Reviewers should ask why before how: why use a particular chart, why is a denominator correct, what was the intended failure, and what remains unproven? Record whether observed directly, recorded privately, or self-reviewed. Never invent a reviewer or signoff. If stage policy requires independent assessment and no authorized reviewer is available, mark that requirement blocked rather than self-approving.

## 7. Mandatory, optional and conditional checks

| Classification | Scope | Treatment |
|---|---|---|
| Mandatory | Entry readiness, all eight lesson practical and retrieval gates, one independent example/explanation/negative test per lesson, project T01–T22 and G01–G09, practice/defense, actual native tools, fresh environment, evidence, safe resource/secret handling and applicable shared templates. | Must pass with observed evidence; blocked or failed check prevents completion. |
| Conditional mandatory | Platform-specific negative tests (e.g. symlink behavior), renderer/browser checks when required by a chosen lesson output or applicable stage policy, approved independent reviewer where required. | Record actual scope, blocker or permitted alternative; never self-waive a required check. |
| Optional extension | Project interactive HTML rather than the allowed Seaborn static second view; optional Plotly static-image exporter; additional chart formats, other operating systems, deeper experiments beyond the current required contract. | Record performed/unperformed and actual scope; no bonus compensates for a failed critical check. Lesson 25.03/25.06 interactive trace/export evidence is still required independently of the project choice. |

The project permits choosing Seaborn or Plotly for the second view and optional synthetic interactive HTML. This choice does not eliminate the lesson-level requirements for both libraries and interactive export. Browser interaction blocked by policy must be documented, not labeled verified; an optional artifact limitation is different from a blocked critical check. Never substitute nbclient for native Papermill or manual output deletion for native nbstripout in a required check. Do not claim Windows/macOS compatibility or formal accessibility conformance without appropriate evidence. Approved governance decides any permitted substitution or scope exception; keep that approval with the affected check.

## 8. Evidence records and assessment log

Use the approved shared evidence, test and code-review templates when available. The tables here are supplementary local tracking forms, not replacements. Place filled records in the learner-owned private workspace, not in this canonical curriculum file. Start with blank observations. Record actual commands and meaningful results (including expected failure outcomes) rather than copying examples from lessons.

### 8.1 Competency register (initial state)

| ID | Checkpoint | Status | Actual evidence ID / next action |
|---|---|---|---|
| P00 | Entry diagnostic | not started | — |
| L01 | Figure and Axes | not started | — |
| L02 | Chart choice | not started | — |
| L03 | Seaborn and Plotly | not started | — |
| L06 | Report figures | not started | — |
| L04 | Notebook workflows | not started | — |
| L05 | Native automation and output hygiene | not started | — |
| L07 | Kernel environments and fresh recreation | not started | — |
| L08 | Tested reusable modules | not started | — |
| G01 | Project contract | not started | — |
| G02 | Reusable architecture | not started | — |
| G03 | Correct visualization | not started | — |
| G04 | Clean kernel | not started | — |
| G05 | Native automation | not started | — |
| G06 | Clean source | not started | — |
| G07 | Environment reproducibility | not started | — |
| G08 | Regression and safety | not started | — |
| G09 | Handover and defense | not started | — |
| A01 | Practice questions, independent defense and delayed retry | not started | — |
| A02 | Required evidence, shared standards and final review | not started | — |

Maintain separate per-test records T01–T22 and D01–D07; link them rather than counting each reference as another execution. Extend the following form for each actual attempt, including every failed attempt (do not overwrite the first failure with a successful rerun).

| Field | Actual entry |
|---|---|
| Evidence ID / competency and scenario ID / attempt date | — |
| Requirement and independent expected result | — |
| Source revision, input identifier and SHA-256 | — |
| Actual interpreter/prefix, OS/architecture, package versions, kernelspec when relevant | — |
| Command or method, effective parameters, elapsed time / exit status where applicable | — |
| Observed result and specific test/error diagnostic | — |
| Relative private artifact location, hash, size and sanitization notes | — |
| Pass/fail of actual attempt and gate status | — |
| Explanation, limitations, AI assistance disclosed, reviewer type | — |
| Repair, related regression evidence and next action | — |

### 8.2 Evidence quality review

Check that recorded values refer to the same source/input and scope, that tests check actual behavior, that expected values were independently derived and that the author did not delete tests, modify denominators, replace an expected value with the actual output, mock the central computation, suppress errors or cherry-pick successes. Distinguish a verified failed test on a deliberate defect from a failure caused by missing packages or infrastructure. If a run is interrupted, log interruption, cleanup and independent retry. Do not label a nonzero tool error as the expected data-validation failure without checking the reason. Preserve negative and restoration evidence. If new code, dependencies, parameters or input changes invalidate previous checks, reopen affected gates and rerun relevant tests; an old hash is not evidence of the new version.

## 9. Learning-gap diagnosis, remediation and reassessment

A failed condition is diagnostic information. Isolate it on the smallest synthetic case, classify the gap and return to the owner topic. The following examples show what evidence a repaired check requires; they do not indicate current learner weaknesses.

| Symptom | Owner / likely knowledge gap | Targeted revision and observed reassessment |
|---|---|---|
| Confuses Axes with Axis; saves empty/wrong figure | 25.01 object model or implicit state | Draw object ownership, use explicit `ax`, verify actual artist data and export; induce save failure and confirm cleanup. |
| Misleading bar baseline, wrong bin counts or rate | 25.02 and 14.13 statistics | Recompute bins and fractions by hand, choose appropriate encoding, test numerical values and explain scale/missing policy. |
| Seaborn mean mistaken for a count; Plotly data hidden but embedded | 25.03 statistical semantics and privacy | Preaggregate/choose explicit estimator and uncertainty, compare same coordinates/values, inspect exported synthetic HTML contents. |
| Report filters disagree; missing labels or colors | 25.06 reporting contract | Use one validated snapshot, test filtered/empty scopes, inspect at intended size and in grayscale, add text equivalent. |
| Works interactively but fails restart/run-all | 25.04 hidden state | Build minimal out-of-order example, observe failure, correct order, start fresh kernel twice and compare. |
| Parameters ignored, failure mistaken for success or dirty source | 25.05 and 25.07 | Check tag and injection order; native two-run and native failing case; actual dirty/clean verification and diff. |
| Kernel has unexpected imports or fresh install fails | 25.07 and 08 | Check interpreter/prefix, import origins and package resolution; record exact error and retry authorized fresh installation, then verify native runs. |
| CLI/notebook agree on wrong result; test never fails | 25.08 and 09 | Hand-calculate independent expected result, introduce deliberate defect, observe meaningful failure, restore and rerun. |
| Malformed file becomes successful empty report; duplicate errors | Project §§5–7, Modules 06/07/15 | Distinguish structural and row failure, reproduce exact minimal case, test all related boundaries/diagnostics and CLI status. |
| Run overwrites data or leaves figure/kernel alive | Project §14, 25.01/25.04, Module 06 | Use disposable failure injection, verify old bytes unchanged, observe closure and safe retry with unique ID. |
| Cannot explain or change own solution | Owner lesson and project defense | Reimplement small part without AI, predict new fixture, write test and explain decisions before executing. |

Reassessment procedure:

1. Preserve the actual failed/blocked attempt, expected vs observed behavior, source/input identity and diagnostic. Mark the competency `in progress` or `blocked` as appropriate.
2. Reproduce in isolation with the minimum safe synthetic input; identify whether the root cause is conceptual, programming, test oracle, tool/environment, privacy or resource-related. Do not run repeated blind retries.
3. Revisit the owner lesson and prerequisite, write a short explanation and proposed change, and implement the correction on a controlled copy. If the environment is unavailable, record package/version/source, command and exact error, authorized alternatives and the outstanding mandatory check.
4. Rerun the failed case and related normal/boundary/error regressions. For changes to domain logic, rerun project oracles, CLI and fresh notebook consumers; for environment changes, rerun identity, dependency and native integration checks. For changed charts, inspect actual values and output. Do not count a diagnostic substitute as a native run.
5. Re-explain the cause, repair and limitations without AI. Repeat a new independent variant after one day and after one week according to the lesson retrieval plan. If still blocked, maintain blocked status; if a later regression invalidates a pass, reopen it.
6. Update the register with actual new evidence and reviewer observations; retain original failed evidence. Only then mark the corresponding requirement `passed with observed evidence`.

## 10. Final module decision and progression

### 10.1 Conjunctive completion checklist

The module completion recommendation is made only after **all** of the following are observed; this is not a weighted module score. Leave items unchecked until verified.

- [ ] Prerequisite diagnostic completed and any gaps repaired (P00).
- [ ] All eight lesson gates L01, L02, L03, L06, L04, L05, L07 and L08 meet their own theory, practical, independent and negative-test conditions.
- [ ] All required module practice, coding and defense activities have been completed independently, including remediation and delayed retrieval (A01).
- [ ] All 22 project test scenarios evidenced and all nine project acceptance gates G01–G09 passed. Project rubric score meets the proposed 85/100 local threshold or applicable approved policy, with no critical failures or blockers.
- [ ] Required exit invariants actually observed: mixed 4 accepted + 1 rejected = 5, fraction 0.2; empty undefined, not 0%; actual chart values equal independently tested aggregates; no hidden kernel state.
- [ ] Both native parameter runs, failure handling, native source hygiene and independently recreated environment verified with actual versions and input/source hashes. Evidence for all required outcomes is retained separately and inspected.
- [ ] Source, outputs, metadata, Git changes and artifacts checked for leaks and unsafe resource use; no unresolved critical safety issue, false success manifest or unsupported claim.
- [ ] Approved shared templates and applicable stage governance applied; required reviewer evidence and unresolved conditions reviewed (A02). A self-review is labeled as such, never independent approval.

### 10.2 Decision cases

| Observed assessment situation (hypothetical examples, not learner results) | Decision |
|---|---|
| All lessons read, no independent example/negative test or project | `in progress` (or `not started` if no assessment attempted); no mastery. |
| Project scores 95/100 but native Papermill or nbstripout unavailable | `blocked`; no module completion. |
| Correct chart and CLI values, but wrong denominator passes both consumers and independent test fails | `in progress`; fix the domain logic and reverify. |
| Two fresh kernels agree, but new dependency installation fails | `blocked`; fresh kernel does not satisfy G07. |
| All project gates passed but score 80/100 under the local rubric | `in progress`; close assessed gaps and reassess; approved policy takes precedence. |
| Project accepted but an independent lesson task remains unresolved | `in progress` or `blocked` for actual reason; module is not complete. |
| All local requirements observed, optional exporter not used and not required | Optional limitation documented; not a blocker by itself. Final pass still requires applicable approved governance. |
| All local mandatory requirements and approved stage requirements met, evidence reviewed | `passed with observed evidence`; record actual approval only if obtained and proceed under stage rules. |

### 10.3 Final record (blank until actual assessment)

| Field | Learner/reviewer observation |
|---|---|
| Date, learner and reviewer type (self/peer/authorized assessor) | — |
| Lesson gates passed / eight required | — |
| Project gates passed / nine required | — |
| Project test scenarios evidenced / 22 required | — |
| Project rubric score / 100 and policy applied | — |
| Independent defense and delayed reassessment evidence | — |
| Environment, native tool and safety verification | — |
| Required shared standards / approval status | — |
| Remaining critical blockers and remediation | — |
| Optional limitations and exact verified scope | — |
| Module gate status | not started |
| Next action / progression decision | — |

Once passed with observed evidence under applicable policy, retain the verified project portfolio and move according to the stage roadmap. These capabilities transfer to NumPy/Pandas and data-engineering workflows, ML experiments and evaluation, AI reporting and future reproducible system design. If blocked, address the specific dependency or seek authorized guidance; independent learning and diagnostic work may continue without claiming completion. No document's design or technical review status grants learner mastery. Formal curriculum freeze is a separate governance decision. Do not mark the category or stage complete merely because this module gate exists.
