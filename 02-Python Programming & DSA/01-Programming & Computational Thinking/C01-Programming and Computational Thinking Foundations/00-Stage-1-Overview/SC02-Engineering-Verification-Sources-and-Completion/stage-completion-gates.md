# Stage 1 completion gates

**Discipline:** `02-Python Programming & DSA/` → `01-Programming & Computational Thinking/` → `C01-Programming and Computational Thinking Foundations/` → `00-Stage-1-Overview/` → `SC02-Engineering-Verification-Sources-and-Completion/`

**File 009/309 · Module file 009/206 · Revision 1.0 · Reviewed candidate (provisional; not frozen)**

## 1. Purpose, scope and learning objectives

A completion gate is an evidence-based decision that specified learning outcomes have been demonstrated. It answers a precise question: **can you safely perform the next activity, or have you independently demonstrated the required competency at the agreed depth?** It is not a reward for reading every page, spending a certain number of hours, generating a repository, or running someone else's solution. A gate may remain open even when all lessons have been studied. Conversely, a demonstrated capability may be recorded without repeating equivalent practice, provided the owning criteria are satisfied and the evidence is current. No required lesson or project is silently removed.

Stage 1 is the entire `01-Programming & Computational Thinking/` directory, not just C01. C01 establishes the foundational competencies. C02–C07 develop professional and advanced Python. The ten stage repositories reside under M00 for organizational purposes, not because a beginner should build them before learning the prerequisites. The separate `02-Data Structures & Algorithms/` directory contains the legacy `00-Stage-3-Overview/` label; use File 005 for the unresolved historical numbering and exact ownership. Stage 1 completion does not confer DSA, ML, or production deployment mastery.

After this document you should be able to:

- Identify the relevant entry, lesson, module, category, project, stage and downstream admission decisions; explain why they are distinct.
- Convert a required competency into an observable task, independently predicted results and evidence suitable for review.
- Apply correctness, safety, reproducibility, documentation, independent programming and engineering-judgment checks at the appropriate learning depth.
- Recognize a false pass, a missing prerequisite, stale evidence, a critical failure and an unresolved source or version decision.
- Diagnose a gap, choose a targeted remediation activity, perform an independent reassessment and record a new decision.
- Use the earlier planning documents, progress tracker, project acceptance criteria and source register without duplicating their responsibilities.

**Prerequisites now:** basic arithmetic and file literacy, the SC01 orientation documents, and awareness of Files 006–008. Read this file on paper first. Python implementation, testing frameworks, packaging, concurrency and profiling are not M00 prerequisites. Revisit the applicable sections when their owning modules are reached. A worked decision model later in this document is optional guided practice after M04/M06/M09; no program is necessary to apply these gates.

## 2. Decision vocabulary, authority and evidence contract

### 2.1 Separate the records

| Record | What a positive result means | What it does not mean |
|---|---|---|
| Curriculum generation | A scheduled artifact has been written | Learner has read or understood it |
| Author-side review | Candidate content was checked within a stated scope | Approved template conformity, formal freeze or learner mastery |
| Curriculum approval/freeze | Authorized reviewer accepts a specific revision and applicable checks | Learner passed a module or built a project |
| Learner competency | Current independent evidence meets owning criteria | Every project or module is complete |
| Project admission | Required prerequisites for a stated build scope are met | That implementation is accepted |
| Project acceptance | Current implementation satisfies File 007 and owning contract | All learner outcomes or production readiness |
| Module/category/stage exit | All required dependent decisions and evidence are valid at that scope | Universal professional certification or downstream mastery |

Use File 004 for the learner register and a separate file-design ledger. Its status codes are `NS`, `L`, `P`, `AE`, `V`, `NR`, `B`, `D`, `R`, with `—` for unassessed. Only `V` means verified competency. Keep F/P/E/A/S/R topic classifications from File 001 separate: P as a classification is mandatory professional foundation, P as a learner status means practiced. Neither is a gate decision. Do not assign points to learner status codes.

Gate decisions use `—` (unassessed), `open`, `blocked`, `passed`, and `reopened`. An unassessed record has no decision. Open means evaluation is possible but incomplete or failed a requirement. Blocked means work/evaluation cannot safely or validly proceed. Passed means all applicable required checks, dependencies and reviews are satisfied for a precise scope and revision. Reopened means a previous pass is no longer sufficient; historical evidence is retained but the pass is not current. Track project admission separately from acceptance. A deferred activity is not a passed gate.

### 2.2 What counts as a required outcome

The exact owning lesson, module gate, project specification and agreed acceptance criteria govern assessment. File 001 classifies named F/P lessons as mandatory and later E/A competencies as required at their owning scope; S is conditional extra depth, not an exemption from named outcomes. File 003 supplies the conservative prerequisite sequence and activation conditions. File 007 defines MUST, triggered COND and OPT for project criteria. Treat every applicable MUST and triggered COND as required. An untriggered conditional criterion needs a documented reason; unknown applicability is unresolved, not N/A. Optional improvements cannot compensate for a failed required criterion.

The category roadmap contains a **proposed**, not approved, numeric rubric (40% correctness, 25% independent reasoning, 20% testing, 15% readability/safety; suggested 80/100 plus critical cases). Do not apply it as a universal pass threshold. Only an owning gate that explicitly adopts a rubric with approved scope may use it. Even then all mandatory outcomes, critical checks and independent evidence are required. No overall grade, percentage or average can override a correctness, safety, integrity or prerequisite veto. The standard below uses observable yes/no checks rather than an invented score.

If an owning gate or template is absent, record the gap, perform safe provisional practice under a bounded contract, and leave the formal owning gate blocked if required evaluation cannot occur. Authorization for provisional sequential *file generation* does not authorize waiving learning prerequisites, project acceptance, approved templates or safety rules. The learner records work; a mentor/reviewer validates the evidence and decision within their authority. Self-assessment is useful, but identify it as self-assessment; do not claim independent third-party review. No sign-off is manufactured.

### 2.3 Decision procedure (paper-first)

```text
Identify gate ID, scope, revision and applicable criteria
    -> Confirm required prerequisite decisions are current
    -> Confirm authorized environment, data and resources
    -> Derive expected results and assessment tasks independently
    -> Perform learning-appropriate assessment; record actual evidence
    -> Review applicable criteria, independence and unresolved risks
    -> If unsafe/unavailable/unmet prerequisite: blocked
    -> Else if failed or missing evidence: open; remediate/reassess
    -> Else if all required results and review satisfied: passed
    -> If a prior pass is invalidated: reopen and propagate impact
```

Before rerunning any gate, check whether the requirement, artifact, runtime, dependency, data contract or permission changed. If a pass is no longer valid, mark it reopened immediately and withhold dependent passes; reassess the affected scope, not necessarily the entire curriculum. A harmless formatting change is not automatically a technical failure; record why earlier evidence still applies. Never repair a defect by deleting evidence or lowering the criterion to fit the output. A contract change is permitted only through explicit change review, independent expected results and new tests.

### 2.4 Common measurable evidence dimensions

Each row is a proposed common minimum at the appropriate depth; exact owning tasks and test counts remain authoritative. Record actual artifact IDs and outcomes, not a subjective self-rating. M00 and M01 use written reasoning and paper cases; executable work uses real runs. Later gates require stronger evidence where appropriate.

| Dimension | Observable task/evidence | Pass condition at owning scope | Examples of no-pass evidence |
|---|---|---|---|
| Knowledge | Explain mechanism and predict unseen case; include counterexample | Reasoning and prediction agree with stated semantics | Repeating definition but unable to predict |
| Requirements | Input/output contract, constraints, expected cases and non-goals | Expected cases independently derived; ambiguous behavior resolved | Requirements inferred from generated code alone |
| Independent implementation | Fresh task, first attempt and explanation; assistance declared | Solve required task without AI/copy/reference solution, then independently modify | Guided code copied or inability to modify |
| Correctness | Hand trace or executed normal, boundary and failure cases | Every applicable essential case satisfies contract | One critical incorrect result, hidden dropped records |
| Debugging | Reproduce defect; identify cause, minimal repair, rerun unchanged checks | Failure demonstrated and fix verified; regression evidence retained | Changed test to match erroneous output |
| Test design | Case matrix, actual test inventory, expected results and negative test | Applicable cases exercise intended behavior and detect relevant defect | No tests collected, blanket mocks, hidden skips |
| Architecture / judgment | Explain decomposition, data structure, interface and alternative | Choice justified by scope, trade-offs and constraints | Overengineering or unexamined generated design |
| Security / privacy | Data authorization, validation, bounded execution and negative checks | No unresolved mandatory safety requirement; safe handling demonstrated | Secret exposure, unapproved live API, unsafe path |
| Documentation | Run instructions, assumptions, limitations, examples, decisions | Another attempt can follow instructions and interpret output | Undocumented environment or misleading claim |
| Reproducibility | Candidate ID/hash, versions, inputs, commands, output and exit status | Results can be reproduced within recorded scope | Unsupported execution or compatibility claims |
| Performance | Where triggered: matched workload, baseline, metric, limits | Meets owning target and correctness equivalence; scope stated | Timing alone, unbounded run, guessed optimization |
| Evidence integrity | Traceability, dated records, failures, review, assistance disclosure | Evidence corresponds to candidate, independent oracle and actual outcome | Fabricated logs or misattributed author result |

## 3. Entry gates and early orientation

Use File 003's upstream map and File 004's 19 readiness records. They are capabilities, not 19 simultaneous prerequisites to M00. Do not retake an entire hardware/OS module when a narrow capability is sufficient; verify existing evidence or remediate the relevant gap. No administrator privileges, GPU, cloud account, external API or paid service is required for orientation.

| Gate | Evidence required before proceeding | Observable check | Decision if not satisfied |
|---|---|---|---|
| EN-00: enter M00 | Safe authorized workspace, elementary arithmetic, files/editor and computation intuition | Save a harmless plain-text note; locate it; compute (3 + 4) × 5 = 35; identify one secret that must not be shared | Remediate specific capability; no Python requirement |
| EN-01: enter M01 | M00 orientation, learning plan, dependency/evidence understanding, basic logic | Trace a threshold on paper: 9 rejected, 10 and 11 accepted for minimum 10; identify an unready future project | Revisit orientation or arithmetic; executable coding not required |
| EN-02: enter executable M02 practice | M01 paper reasoning, actual interpreter setup at M02-01 and safe local run | Identify actual interpreter and version; save and run a minimal local example per owning lesson, compare output | Block executable practice if runtime unavailable; allow paper revision |
| EN-LATER: later module/project admission | Current prerequisite gates and any context-specific safety/version checks | Trace dependencies from File 003; confirm required artifacts and approvals for the particular scope | Record earliest unmet prerequisite; preview only |

A workstation/version check must record the actual installed interpreter, supported project target and available resources. File 008 distinguishes Python 3.12 documentation baseline from observed author CPython 3.13.5 and future supported targets. Do not infer compatibility from a successful run on a different release. For early work, use small synthetic datasets, local files within an isolated workspace and known commands. Read before executing; do not run untrusted generated code or shell instructions. If a required tool cannot be admitted, choose a safe authorized equivalent only if the owning criterion allows it; otherwise mark blocked.

### M00 orientation evidence

Complete the orientation activities in Files 001–009 and the module/project navigation once available. Submit: one feasible study plan; one dependency map showing a genuinely blocked project (e.g. P07 before M19); one current progress record distinguishing unknown from verified; one explanation of the stage-numbering ambiguity; one AI-use/safety decision; one example acceptance criterion with independently expected results; one source/version record or documented unavailable runtime; and one gate decision with its unresolved item. Explain why P10 is not an M00 project execution requirement. A paper plan does not establish Python skill. The M00 README and project index still need to be available and reviewed before the full orientation gate can be signed off.

## 4. C01 module exit gates (M00–M05)

All 70 numbered lesson outcomes are required at foundational depth (43 F and 27 P in File 001). Use File 004 for lesson-level records and File 003 for exact teaching order. All five instructional module projects are required at owning scope. The following matrix provides measurable gate targets, not replacements for future `completion-gate.md` files. The foundational design should use ordinary documentation only if permitted in independent assessments, not AI or reference solutions.

| Module / owner | Admission | Independent assessment and evidence | Veto or remediation |
|---|---|---|---|
| M00 · C01 · `00-Stage-1-Overview/` | EN-00 | Orientation evidence in §3; correctly route one unready project; locate learning and evidence records | Confuses generated files with mastery, bypasses prerequisite, unsafe plan or required orientation missing |
| M01 · C01 · `01-Computational-Thinking-and-Program-Design/` | M00, EN-01 | 11 outcomes; paper contract, decomposition, pseudocode, trace/state, expected cases; MP01; correct a deliberately flawed trace independently | Wrong trace, unclear input/output, missing termination reasoning; practice smaller guard and state trace |
| M02 · C01 · `02-Python-Core-Language-and-Data-Types/` | M01, EN-02 | 23 outcomes; script/console output; independently predict numeric/text/object behavior and collection change; MP02; explain identity vs equality and mutation | Incorrect numeric output, aliasing misconception, cannot run/explain code; repeat small object and arithmetic examples |
| M03 · C01 · `03-Control-Flow-and-Iteration/` | M02 | 9 outcomes; conditions, empty/boundary loop cases, termination and loop trace; MP03; fix an off-by-one or classification defect | Nontermination, incorrect equality boundary or counts; paper trace before corrected run |
| M04 · C01 · `04-Functions-Scope-and-Functional-Programming/` | M02/M03 | 17 outcomes; function contract, argument binding and scope, independent refactor and side-effect checks; MP04 | Wrong default/binding or mutation; fresh function variation and regression |
| M05 · C01 · `05-Problem-Solving-Collections-and-Algorithmic-Habits/` | M01–M04 | 10 outcomes; grouping, deduplication, sorting, parsing and basic complexity; MP05; integrated unseen task in §6 | Duplicate conflict ignored, ordering policy incorrect, unsupported complexity claim; independently reconcile records and rerun |

For each technical module, review the original README, roadmap, numbered lesson records, practice questions, project evidence and owning completion gate. Apply the independent task and all applicable test cases; do not require advanced libraries before they are taught. Early failure checks can be hand-calculated or performed with simple scripts. Later M09 formalizes systematic testing; it is not a reason to postpone all correctness checks until then. M06 owns robust exception recovery, but malformed cases must already be explicitly constrained or handled safely. Return to M03 for executable loop invariants after the paper introduction in M01.

## 5. Later Stage 1 module gates (M06–M27)

All later modules inherit C01 exit and the earlier competency dependencies. Use the exact original folder names and File 003's recommended admission edges; do not mistake numeric or category order for an inflexible teaching order. These are aggregate evidence targets. Their full topic inventories and exact assessments must be verified in each owning module when its content is available. No module is removed because it is advanced. Extra specialist depth is activated by an actual requirement. The following evidence targets expand the already established dependency map.

| Module / category | Recommended immediate admission | Observable evidence target | Failure/remediation focus |
|---|---|---|---|
| M06 · C02 · `06-Exceptions-Validation-and-Resource-Management/` | M05 | Reject malformed input and demonstrate cleanup on both success and failure. | Swallowed exceptions or leaked resource; isolate failure and prove cleanup. |
| M07 · C02 · `07-Text-Files-Structured-Data-and-CLI-Programs/` | M06 | Round-trip a synthetic structured file and verify CLI success/error output and exit status. | Data loss, malformed record silently dropped; derive fixture and retest. |
| M08 · C04 · `08-Modules-Packages-Dependencies-and-Code-Quality/` | M07 | Reproduce clean local imports and environment; inspect dependency manifest and code-quality results. | Wrong interpreter or unverified package; rebuild controlled environment. |
| M09 · C05 · `09-Testing-and-Systematic-Debugging/` | M08 | Reproduce a defect, capture failure, repair and rerun independent regression tests. | False green or no tests executed; restore oracle and test inventory. |
| M10 · C03 · `10-Object-Oriented-Programming-and-Data-Modelling/` | M09 | Model state and exercise legal/illegal transitions; show invariant preserved. | Invalid state or hidden side effect; redesign boundary and test. |
| M11 · C03 · `11-Python-Typing-and-Interface-Contracts/` | M10 | Run applicable static checking and separately validate runtime inputs; show contract examples. | Treats type annotation as runtime validation; test a malformed value. |
| M12 · C03 · `12-Iterators-Generators-Decorators-and-Context-Managers/` | M06, M11 | Demonstrate lazy consumption, early stop/exception cleanup and decorator contract. | Eager materialization or leak; trace iterator and resource lifetime. |
| M13 · C03 · `13-Advanced-Python-Data-Model-and-Object-Design/` | M10, M12 | Implement and test an applicable object protocol including edge cases; defend simple alternative. | Broken equality/hash or protocol behavior; reduce to minimal reproducer. |
| M14 · C02 · `14-Standard-Library-Toolkit/` | M07 | Select appropriate standard-library APIs; reproduce deterministic local transformation and edge case. | Undocumented API or version assumption; consult register and verify. |
| M15 · C02 · `15-Bytes-Binary-Data-and-Advanced-Text-Processing/` | M14 | Verify byte/text round trip, malformed encoding and explicit error policy. | Silent corruption or accidental encoding assumption; use small fixtures. |
| M16 · C04 · `16-Software-Design-Principles-Patterns-and-Library-API-Design/` | M09, M10, M11 | Defend modular interface and simpler design; run contract and regression tests. | Needless abstraction or broken consumer; revise interface and compare. |
| M17 · C05 · `17-Secure-Python-Coding/` | M09 | Reject malicious/malformed input in a bounded lab; demonstrate secret/data safety and review dependencies. | Unapproved action, leaked secret or unsafe boundary; stop and remediate. |
| M18 · C05 · `18-Production-Habits-for-Python-Programs/` | M08, M09, M17 | Run with validated configuration, safe logs and local failure/recovery instructions; reproduce. | Unclear config, recovery or secret in logs; fix and re-run. |
| M19 · C06 · `19-Concurrency-Parallelism-and-Asynchronous-Python/` | M12, M14, M17, M18 | Verify bounded concurrent work, timeout/cancellation, terminal accounting and cleanup on mock targets. | Runaway task or incorrect cancellation claim; use bounded failure fixture. |
| M20 · C05 · `20-Advanced-Testing-and-Test-Architecture/` | M09, M16, M17, M18 | Independent normal/boundary/failure cases; show a deliberate mutation is detected by preserved tests. | Weak mocks, missing oracle, flaky/hidden skip; repair test design. |
| M21 · C06 · `21-Profiling-Memory-and-Runtime-Performance/` | M09, M12 | Record baseline, matched output/workload, actual latency or memory metric, environment and uncertainty. | Unmatched inputs or no measured result; repeat bounded measurement. |
| M22 · C04 · `22-Packaging-Distribution-and-Publishing/` | M08, M09, M16, M17, M18 | Build/install/import locally in clean environment; record metadata and artifact identity. | Broken clean install or unsafe dependency; correct package and verify. |
| M23 · C04 · `23-Code-Reading-Refactoring-and-Code-Review/` | M09, M16 | Review a change, explain behavior and refactor without regression; independently modify it. | Contract drift or test deletion; compare diff and rerun regression. |
| M24 · C07 · `24-Modern-Python-Language-Features-and-Version-Compatibility/` | M13 | Record feature minimum version, supported targets and actual behavior evidence; distinguish syntax from runtime. | Claims unsupported version; record untested target and retest. |
| M25 · C02 · `25-Data-Visualization-and-Notebook-Workflows/` | M07, M08 | Restart and reproduce notebook/chart from synthetic data; verify units and transformations. | Hidden state, misleading chart or private data; clean restart and reconcile. |
| M26 · C07 · `26-Metaprogramming-and-Dynamic-Python/` | M13, M16, M24 | Compare explicit dispatch/design with dynamic alternative; test contract and failure behavior. | Untrusted dynamic code or complexity without requirement; simplify. |
| M27 · C07 · `27-CPython-Internals-and-Runtime-Behaviour/` | M13, M21, M24 | Observe bounded CPython runtime behavior and explain implementation vs language guarantees. | Generalizes runtime internals to all Python; narrow claim and reproduce. |

**Conditional routing:** M14 can follow M07; M20 and synchronous M21 may precede M19 once their other dependencies are met. Concurrent profiling requires M19. For advanced protocol-dependent M16 or project design, require the relevant M12/M13 outcomes. Before concurrency- or plugin-specific tests, obtain matching implementation knowledge even if generic M20 passed. M22 and M23 may advance only after their prerequisites. P08 does not universally require M19; P07 does. M26 extra specialist depth is only requirement-driven; the named M26 module remains required. Follow File 003 for the complete dependency contract and reconcile stronger owning requirements before admission.

## 6. Category exit gates and independent integrated assessment

A category exit aggregates current owning module passes and the category-specific evidence. It is not a new requirement to build an unrelated repository solely because a project happens to use skills from several categories. Projects are accepted separately; full Stage 1 requires all applicable project gates.

| Category | Required module identities | Category evidence and decision focus |
|---|---|---|
| `C01-Programming and Computational Thinking Foundations/` | M00–M05 | All 70 numbered outcomes, all five module projects, unseen integrated task and reviewed evidence; no full stage repository required |
| `C02-Practical Python and Data Processing/` | M06, M07, M14, M15, M25 | Local data lifecycle, validation, bytes/text, deterministic transforms, CLI and reproducible visualization; applicable owning module activities |
| `C03-Object-Oriented and Advanced Python Programming/` | M10–M13 | State model, interfaces, lazy/resource behavior and protocol contracts, independent modification |
| `C04-Software Design, Architecture and Package Engineering/` | M08, M16, M22, M23 | Modular package, clean environment/install, design rationale, review and preserved regressions |
| `C05-Software Quality, Security and Production Engineering/` | M09, M17, M18, M20 | Independent test and failure evidence, security boundaries, logging/config/recovery and reproducibility |
| `C06-Concurrency, Parallelism and Performance Engineering/` | M19, M21 | Bounded execution, cancellation/accounting and measured matched-workload comparison |
| `C07-Advanced Python Language and Runtime Engineering/` | M24, M26, M27 | Feature/version evidence, deliberate dynamic design and scoped runtime observations |

### C01 exit: unseen integrated challenge (assessment specification)

Activate after M05; not now. The evaluator prepares an unseen small synthetic order-record task using only taught features, distinct from the guided M05 project. The learner receives a precise contract: fields, accepted types, identity and duplicate policy, ordering, malformed-row policy, required summary, size constraints and side-effect limits. The evaluator fixes expected results and a held-back fixture before the attempt. Supply enough public examples to clarify the contract without revealing the holdout. Any post-baseline change is recorded and reviewed; the learner never changes the hidden expected outputs to match their program.

The learner independently: writes requirements and paper dry run; chooses data types and collection structures; builds functions and terminating iteration; predicts normal, empty, boundary, duplicate and relevant invalid cases (or explicitly constrained cases at current depth); runs checks; explains mutation, equality, approximate complexity and trade-offs; diagnoses one seeded safe defect or actual observed failure; makes a new small requirement change and tests it. Record independent work, assistance mode A0, actual environment/commands, actual outputs and failed attempts. The reviewer compares results with the independent fixture, verifies the contract and asks the learner to explain a counterexample. A revealed holdout is practice evidence thereafter; use a fresh independent fixture for reassessment. Do not demand robust M06 exceptions, OOP, packaging or formal DSA proofs before those modules are taught.

**Pass rule:** all required owning module/lesson outcomes, five project gates, independent integrated task checks and evidence review must be current. If any gate or independent demonstration is missing or fails, C01 exit remains open/blocked according to §2. The example is an assessment design, not a pre-completed task or universal scoring threshold. There is no need for paid compute or real orders.

## 7. Project gates — 15 C01-hosted projects

Project IDs refer to exact original paths. The five module projects support small foundational tasks; the ten stage-level repository projects are located within M00 but activated across Stage 1. File 007 owns the shared G01–G18 acceptance criteria and MUST/COND/OPT applicability. Each project has its own final contract/owning acceptance criteria. The following cues are proposed evidence requirements at planning scope, not approved final contracts or actual results. Do not require the learner to execute these projects while generating their curriculum files.

### 7.1 Module projects

| Project / exact relative path under C01 | Required evidence at owning scope | Independent defense |
|---|---|---|
| MP01 · `01-Computational-Thinking-and-Program-Design/Projects/01-trace-and-test-a-small-business-rule-algorithm.md` | Contract, decomposition, pseudocode/flowchart, trace, pre/postconditions and independently calculated normal/boundary cases. | New threshold or guard; correct a trace. No advanced Python requirement. |
| MP02 · `02-Python-Core-Language-and-Data-Types/Projects/01-interactive-expense-and-temperature-calculator.md` | Actual console/script output, arithmetic, types, monetary representation, formatting; temperature formula checks (0°C → 32°F, 100°C → 212°F using F = C × 9/5 + 32). | Change formula/input scenario unaided; explain precision and unsupported inputs. Robust exception recovery deferred to M06 where appropriate. |
| MP03 · `03-Control-Flow-and-Iteration/Projects/01-transaction-classifier-and-summary.md` | Synthetic classification rules, boundary equality, loops, termination, counts and empty input; hand-derived summary. | Change a threshold and re-trace; explain accounting invariant. |
| MP04 · `04-Functions-Scope-and-Functional-Programming/Projects/01-reusable-business-rule-function-library.md` | Function contracts, parameter/return semantics, defaults, scope, pure logic, side-effect separation, table-driven cases and refactor. | Independently add a function or modify contract and test; no advanced packaging or OOP framework. |
| MP05 · `05-Problem-Solving-Collections-and-Algorithmic-Habits/Projects/01-group-and-deduplicate-order-records.md` | Define identity and conflict policy, grouping, accepted/rejected/duplicate accounting, order, sorting and basic complexity. | Fresh dataset and policy change; compare results and explain data structure trade-off. |

### 7.2 Stage repository admission, implementation and full acceptance

For every repository: (1) confirm the dependency map and scope; (2) establish its contract, independent normal/failure oracles and safety limits before writing implementation; (3) implement and test a bounded slice; (4) harden, review, reproduce and independently defend the full required scope; (5) record the final acceptance decision. A scoped milestone or successful individual test is not a completed repository. The evidence cues below supplement File 007 and do not supersede it. Project acceptance must match the versioned owning contract, including applicable tests, integration, CI, recovery, resource and security checks. All ten projects remain on the stage inventory; no silent exemptions.

| Project (under M00 `Projects/`) | Explicit admission prerequisites (plus inherited edges) | Evidence focus before full acceptance |
|---|---|---|
| P01 · `01-personal-expense-ledger-cli/` | M01–09; revisit M17–18 for hardening | Local functions, numeric representation, file/CLI behavior and regression tests. Also apply the owning project contract and File 007. |
| P02 · `02-log-investigation-and-reliability-cli/` | M01–09, M14, M17–18 | Bounded parser, filter/report and malformed-record handling. Also apply the owning project contract and File 007. |
| P03 · `03-data-quality-and-transformation-pipeline/` | M01–09, M14, M17–18 | Validation contract, deterministic transform, accepted/rejected reconciliation. Also apply the owning project contract and File 007. |
| P04 · `04-rule-based-risk-review-engine/` | M01–11, M16–18, M20 | Rule precedence, typed contracts and independent golden cases. Also apply the owning project contract and File 007. |
| P05 · `05-inventory-management-system/` | M01–11, M16–18, M20 | State model, repository boundary, integration and rejection tests. Also apply the owning project contract and File 007. |
| P06 · `06-reusable-python-validation-library/` | M01–13, M16–17, M20, M22–23; M18 CI concepts | Reusable callable contract, clean installation, regression and CI evidence. Also apply the owning project contract and File 007. |
| P07 · `07-concurrent-api-data-collector/` | M01–09, M11–12, M14, M17–21 | Sequential baseline, bounded concurrency, timeouts, cancellation, retries and accounting. Also apply the owning project contract and File 007. |
| P08 · `08-streaming-log-processing-toolkit/` | M01–09, M12, M14–15, M17–18, M20–21 | Generator lifecycle, bounded aggregation, baseline comparison and profiling. Also apply the owning project contract and File 007. |
| P09 · `09-plugin-based-task-execution-engine/` | M01–13, M16–18, M20, M22–23; extra M26 depth only if justified | Explicit allowlisted registry, interface, failure handling and packaging. Also apply the owning project contract and File 007. |
| P10 · `10-production-python-application/` | All applicable core Stage 1 modules; stage gate after C02–C07; extra S-depth as justified | Integrated local vertical slice, release/recovery, independent tests and defense. Also apply the owning project contract and File 007. |

**Project-specific verification and depth:**

- P01: use exact minor-unit arithmetic (125 + 250 = 375); verify reload and rejected changes leave persisted data as specified. Initial build follows M01–09; M17–18 hardening is required before full acceptance. Synthetic data only.
- P02: hand count synthetic logs (e.g. two ERROR and one INFO); verify malformed-row policy, filter boundary, reports, safe logs and input preservation. Do not use production logs or expose credentials.
- P03: reconcile input rows with all mutually exclusive terminal outcomes; if only accepted and rejected are defined, their counts sum to input count. Validate config and schema, rerun policy and data contract; do not silently discard rows.
- P04: below/equal/above threshold and conflicting rule cases; golden expected decisions and reasons independently derived. Explain rule precedence and update a rule under a revised contract. This is educational, not a validated financial risk product.
- P05: demonstrate state invariants, legal and illegal transitions, persistence/reload and integration; e.g. stock 5 minus 2 = 3, sale of 4 rejected with unchanged state under that contract. No real inventory or business side effects.
- P06: callable and exception contracts, clean package installation/import, applicable CI execution and independent new validator. Dependency identity and version checks required; public publishing not required.
- P07: sequential baseline; bounded concurrency, retry limits, timeouts, cancellation and terminal result accounting under controlled failures. Use local/mock targets and resource limits. Do not claim all running work can be forcibly cancelled. M19 is mandatory.
- P08: compare streaming output with reference, matched inputs and bounded workload; verify early-stop cleanup and memory regression with actual measurements. Distinct-key aggregation can grow with cardinality; streaming does not guarantee constant memory. M21 mandatory; M19 conditional on concurrent processing/profiling.
- P09: explicit allowlisted registration, unknown/duplicate/failed plugin behavior, interfaces, packaging and isolation limitations. In-process separation is not a security sandbox; no untrusted plugins. Extra M26 depth only as justified, without waiving its named stage outcomes.
- P10: integrated local application, CLI, domain models, services, persistence, validated configuration, error hierarchy, secure logging, recovery, idempotency where applicable, dependency/packaging and CI, measured performance, security review, runbook, architecture and release verification. Unit/integration/security/recovery evidence and unseen modification are required at owning scope. Do not label an educational application production-ready merely because it passes limited tests.

P10 admission follows the applicable core module prerequisites and readiness evidence, not a prior Stage 1 exit. Its acceptance is a dependency of Stage 1 exit. This direction prevents a circular dependency. A P10 feature can reuse earlier verified artifacts if versions and contracts match, attribution is recorded and current integration tests pass. Reuse does not double-count the same work as fresh independent evidence. A complete stage repository may have a learner defense failure even if the implementation meets functional requirements; record both decisions and do not pass the required project gate until independence is demonstrated.

## 8. Stage 1 exit and downstream handoff

The stage-exit decision is a conjunction of all required gates, not an arithmetic mean. Complete the following checklist with evidence IDs; a checkmark alone has no evidentiary value. Do not claim a pass when a required criterion is not assessable. A stricter owning criterion takes precedence. All stages of review use the current candidate versions.

| Gate ID | Required evidence | Pass predicate | Current learner decision |
|---|---|---|---|
| ST01 | Entry prerequisites and scoped readiness records | All applicable foundational and later prerequisite decisions current | — |
| ST02 | M00–M27 module decisions | All 28 owning required module gates current; no silent skips | — |
| ST03 | C01–C07 category decisions | All seven owning category exits current; C01 has 70 verified lesson outcomes and unseen integrated evidence | — |
| ST04 | MP01–MP05 | All five required instructional projects accepted at owning scope | — |
| ST05 | P01–P09 | All nine repository project gates current at full required scope | — |
| ST06 | P10 | Integrated project accepted, with applicable release/recovery and independent defense | — |
| ST07 | Independent stage technical defense | Fresh independent programming, debugging, testing and modification evidence across applicable competencies | — |
| ST08 | Security and resource safety | Applicable safety, authority, privacy, dependency and bounded-work checks satisfied | — |
| ST09 | Documentation and reproducibility | Versioned artifact/evidence manifest, actual clean reproduction as required, known limitations | — |
| ST10 | Evidence review and owning criteria | Required review completed, no unresolved mandatory failures or unavailable owning criteria; reviewer and date recorded | — |

**Decision:** all ST01–ST10 must be satisfied for a Stage 1 exit pass under this proposed common framework; this does not replace approved owning gates. Current state is unassessed, not a failure and not an assertion of ignorance. Missing mandatory source/owning requirements remain blockers to a formal learner pass; the provisional authoring workflow remains a separate matter.

### 8.1 Stage technical defense (after applicable later modules)

Use a fresh bounded task in a disposable local workspace with synthetic data. Give the learner a contract, representative input and expected-output format, permitted documentation and time/resource constraints agreed in advance; do not invent a fixed exam duration or score. The reviewer holds the independent oracle and fresh cases. The task should integrate requirement clarification, functions/collections, validation and error handling, state/interface design, testing, documentation and reproducibility. Activate advanced features only where the task calls for them. Require a small independently implemented change, a seeded or naturally occurring defect diagnosis, meaningful negative test and an explanation of architecture/security trade-offs. Review actual commands, test count and failures, revision, environment, assistance and limitations. For concurrency or performance competencies, refer to M19/M21 and their project evidence rather than force them into an unrelated task. No hidden credentials, hostile code, production system or paid resource is needed. A failed independent defense blocks stage exit even if guided projects run successfully.

### 8.2 Reporting and DSA admission

File 004 is the single learner progress ledger. Report separately: recorded lesson verification (`V` / 70), module gate coverage (current passed / 28), category gates (current passed / 7), module project acceptance (current accepted / 5), stage repository acceptance (current accepted / 10), and unassessed counts. Do not sum overlapping registers or report these as an ability percentage. Example: 27/28 = 96.43% recorded module gate coverage, but one mandatory unresolved module means Stage 1 is not complete even if all project records are passed. A 70/70 lesson register cannot substitute for project or exit checks. Reopening a pass decreases the current coverage while retaining the historical record. The formal curriculum freeze ledger has a separate denominator: C01 309 files and M00 206 files; review reports are ancillary and do not count. File 009 itself is not evidence of learner completion.

For DSA, use the actual downstream directory and its entry requirements (File 005). Stage 1 exit is the full-stage achievement; a narrower prerequisite-based DSA preview or learning activity may be possible only if the downstream owning requirements permit it. Do not waive Stage 1 required outcomes or claim completion of formal complexity, advanced algorithms, interview readiness or ML engineering. Similarly, domain engineering modules retain their own prerequisites and assessments. Reuse prior evidence only when scope and currency match. No requirement to finish every DSA specialization before every domain exercise.

## 9. Evidence, remediation, change control and decision records

Use File 004 for detailed attempts, File 006 for assistance and test integrity, File 007 for project acceptance and File 008 for source/version records. Use these compact records to connect decisions, not create a second conflicting tracker.

### 9.1 Copyable gate decision record

```text
Gate ID / type / owner path:
Scope / requirement IDs / owning criteria revision:
Learner status / prior gate decision and date:
Mandatory prerequisites (decision IDs / current validity):
Applicable required checks (MUST / triggered COND where project-related):
Untriggered conditional criteria and reviewed reasons:
Expected outcomes and independent oracle / fixture revision:
Actual result IDs (including failures / counts / exit status):
Candidate artifact revision / environment / source record:
Independent task / assistance mode / permitted references:
Safety / authorization / resource limits / review:
Open failures, missing evidence, scope limitations:
Decision: unassessed | open | blocked | passed | reopened
Reason / reviewer or self-assessment role / date:
Remediation owner / next action / review date:
Dependent gates affected / tracker link:
```

A run record must point to the actual command, data/fixture identity, version, output, result and code/test revision. Store safe redacted evidence; do not store live secrets or private datasets. An independently calculated oracle is distinct from output observed after executing the candidate. If you cannot reproduce a result, say so rather than inventing a transcript. A run with zero tests collected, skipped required checks, or modified assertions is not proof that the required behaviors pass. Test count is not a universal quality threshold. A reviewer must inspect case relevance, not merely a green badge.

### 9.2 Remediation routing

| Observed issue | Status/action | Reassessment evidence |
|---|---|---|
| Missing interpreter or required owning material | B / blocked; resolve dependency, allow safe paper revision | Actual admitted environment or required material and review |
| Required evidence missing but assessment possible | AE / open; identify exact missing artifact | Actual new evidence linked to unchanged requirement |
| Wrong output, incorrect reasoning or failing required test | NR / open; isolate counterexample and owning lesson | Reproduce failure, repair, rerun unchanged checks, fresh independent variation |
| Unsafe action, secret or unauthorized data | Stop / B; contain, notify responsible owner, rotate/revoke exposed credentials as applicable | Authorized safe environment, sanitized evidence and reviewed controls |
| Assisted solution submitted as independent | NR / open; correct attribution, preserve guided record as practice | Fresh A0 assessment with no AI/copy and explicit review |
| Previously passed evidence invalidated | R / reopened; preserve historical pass and review affected downstream gates | Current evidence under changed version/scope; impacted gates reassessed |
| Optional extra depth not needed | Record conditional rationale/OPT omission; no mandatory outcome removed | Reviewer confirms applicability and scope |

Procedure: preserve the first attempt and failing test; identify the owning concept; explain why expected and actual results differ; reduce to a minimal safe example; practice (A1 hints allowed after manual attempt if declared); independently solve a different task; run original regression plus fresh checks; review and update gate record and dependent decisions. If the same defect recurs, revise the study plan and return to prerequisite depth rather than advance by calendar. Keep the original attempt history and never reset a required denominator to make progress appear better.

### 9.3 Paper example — why an apparently complete stage is not complete

Consider an illustrative snapshot, not actual learner data: 28 module gates recorded passed, 7 category gates recorded passed, 5 module projects accepted, P01–P09 accepted, P10 open because recovery evidence is missing. The required ST06 and ST10 checks cannot pass; ST06 is open (or blocked if required recovery evaluation cannot proceed). Stage repository coverage is 9/10 = 90%; module gate coverage is 28/28 = 100%. Neither number makes the stage complete. An author-side P10 reference run cannot repair the learner evidence. The learner must complete the owning recovery case in a safe environment, independently defend it, record observed outputs and review. Only then reassess all applicable gates. If an M19 timeout/cancellation result becomes stale, reopen its gate and review P07, C06 and stage-exit dependencies. Reopen only affected records and preserve valid unrelated evidence.

## 10. Guided verification model and independent mastery activities

### 10.1 Optional executable example — gate veto precedence

**Activation:** paper-first during M00; executable after M04, robust validation after M06 and automated testing after M09. Difficulty: foundational reasoning / intermediate testing. Purpose: show that a mandatory failure or absent evidence cannot be overridden by otherwise successful checks. This model is deliberately small and illustrative. It does not read real trackers, authorize actions, verify evidence authenticity or issue actual completion decisions. A real reviewer determines the booleans using the owning records. Trusted boolean inputs only; validation of arbitrary untrusted objects is outside this example. All values are synthetic; no network, dependencies or persistence. Use a scratch directory you own; do not edit real project evidence.

**Input:** five booleans in order: prerequisite current, safety admitted, required evidence complete, required checks passed, review complete. **Output:** `blocked`, `open`, or `passed`. Unassessed and reopened states belong to the external history workflow, not this pure candidate decision. If prerequisites or safety are false, return blocked regardless of the other fields. Else if any of the remaining three is false, return open. Else return passed. A real unavailable owning criterion prevents evaluation and is represented by a false prerequisite/admission condition; not by a guessed passing score. Inputs in the demonstration are not derived automatically from percentage metrics.

| Case | Inputs (in order) | Expected |
|---|---|---|
| All checks true | T,T,T,T,T | passed |
| Missing prerequisite | F,T,T,T,T | blocked |
| Safety failure | T,F,T,T,T | blocked |
| Missing evidence | T,T,F,T,T | open |
| Required test failure | T,T,T,F,T | open |
| Missing review | T,T,T,T,F | open |
| Safety failure plus incomplete evidence | T,F,F,F,F | blocked |
| Several open checks | T,T,F,F,F | open |

Trace the first, third and seventh rows by hand. Predict results before running. Decompose into two guards and one success return; block first, then open, otherwise pass. No numerical score is consulted. Save the following two blocks under the indicated filenames in the scratch directory.

`gate_demo.py`:

```python
def decide_gate(prerequisites, safe, evidence, checks, review):
    if not prerequisites or not safe:
        return "blocked"
    if not evidence or not checks or not review:
        return "open"
    return "passed"
```

`test_gate_demo.py`:

```python
import unittest
from itertools import product
from gate_demo import decide_gate


class GateTests(unittest.TestCase):
    def test_pass(self):
        self.assertEqual(decide_gate(True, True, True, True, True), "passed")

    def test_prerequisite(self):
        self.assertEqual(decide_gate(False, True, True, True, True), "blocked")

    def test_safety(self):
        self.assertEqual(decide_gate(True, False, True, True, True), "blocked")

    def test_missing_evidence(self):
        self.assertEqual(decide_gate(True, True, False, True, True), "open")

    def test_failed_check(self):
        self.assertEqual(decide_gate(True, True, True, False, True), "open")

    def test_review(self):
        self.assertEqual(decide_gate(True, True, True, True, False), "open")

    def test_block_precedence(self):
        self.assertEqual(decide_gate(True, False, False, False, False), "blocked")

    def test_multiple_open(self):
        self.assertEqual(decide_gate(True, True, False, False, False), "open")

    def test_all_boolean_combinations(self):
        # Independent truth table encoded as the complete sets of passing/open tuples.
        passing = {(True, True, True, True, True)}
        opening = {(True, True, a, b, c)
                   for a, b, c in product((False, True), repeat=3)} - passing
        for args in product((False, True), repeat=5):
            expected = "passed" if args in passing else "open" if args in opening else "blocked"
            with self.subTest(args=args):
                self.assertEqual(decide_gate(*args), expected)


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_gate_demo` (use the actual admitted interpreter command from File 008 if different). Record test count and exit status. Expected: nine test methods pass, one of which covers all 32 boolean tuples; 1 passing tuple, 7 open and 24 blocked. These are logical case counts, not learner mastery scores. Use explicit `unittest` checks rather than bare assertions as application validation. For fixed five booleans, the decision function uses constant work and storage, O(1) under this fixed-input model. The exhaustive test enumerates a fixed 2⁵ = 32 cases; generalizing to n booleans costs exponential enumeration, not a scalable policy engine.

**Failure exercise:** in the disposable copy of `gate_demo.py`, replace only `if not prerequisites or not safe:` with `if not prerequisites and not safe:`. Predict which single-failure cases incorrectly escape the blocked guard. Run the unchanged tests; inspect the failure and record actual count. Restore the original guard, rerun, and compare the test-file hash or content to the original. Never mutate the actual curriculum gate or evidence. Optionally run `python -O -m unittest -v test_gate_demo` to verify the test methods remain effective in optimized mode; it does not verify every interpreter version. If no tests are collected or an import fails, diagnose environment/path before interpreting results.

Common mistakes: interpreting one true flag as enough; treating blocked and open as interchangeable; accepting a stale prior pass; testing only the all-true tuple; changing tests to hide failure. Debug by tracing guard ordering and comparing expected output, not by adding arbitrary scoring. Deliver a hand trace, actual test result, failure/restoration record, interpreter version and explanation. Passing this guided lab establishes only practice status P, not independent competency V or stage completion.

### 10.2 Independent activities (do not use the guided solution as your own)

**A — orientation gate audit (now, paper-first).** A synthetic learner reports M00 orientation complete, all 70 lessons read, no independent projects, P07 planned and M19 unstudied. Decide which claims are supported, which gate is blocked and which actions are allowed. Write a gate record with one missing prerequisite and one missing evidence item. Explain the difference between project design and learner build. Hint after attempt: consult Files 003, 004 and 006 for status meanings. Acceptance: correct scope, honest unknowns, no unsupported completion, and precise next action. No code needed.

**B — fresh independent program (after M04/M06/M09 as applicable).** Implement a small unrelated local inventory admission decision for a synthetic warehouse reservation. The evaluator supplies the allowed inputs (available units, requested positive units, authorization and item active status), exact policy, invalid-input behavior and precedence before coding. Derive cases independently, including equal quantity, insufficient stock, denied access and malformed input at M06 depth. Return a documented reason without mutating stock. Write tests, diagnose an introduced boundary error and independently modify a policy. Hint only after the A0 attempt: separate validation, authorization and stock checks; recalculate expected outcomes by hand. Use no real inventory or external system. Deliver first attempt, final revision, actual tests and negative results, environment and explanation. Verify all owning requirements, not a fixed score. Exact assessment fixture and policy are to be set before the independent attempt, not invented after results.

**C — stage reassessment (after later categories).** Select a previously accepted local project revision; reviewer supplies a new bounded requirement variation and safe controlled failure. Explain design, reproduce a clean run, independently implement the change, derive tests, diagnose the failure, verify recovery and document security/dependency implications. Where performance is relevant, record matched workload and metrics, not a guessed speedup. Record affected gate IDs, reopening decision if appropriate and current evidence. If a required live service cannot be authorized, use only a permitted local substitute or keep the gate blocked. Fresh independent defense required before V/pass. Do not repeat the guided gate model as the unseen stage challenge.

### 10.3 Mastery questions (answer before review)

1. Why is File 009 being authored not evidence of Stage 1 completion?
2. What must you know and demonstrate before M02 executable work? What can you do if the interpreter is missing?
3. Why can a project admission pass while its acceptance remains open?
4. Why does C01 not require P10 implementation? Which five projects does C01 require?
5. What evidence makes a test result credible, and why is an unchanged test suite useful in defect detection?
6. How do P07 and P08 differ in their M19 and M21 prerequisites?
7. Why is an aggregate score not a substitute for a mandatory check? Is the roadmap's 80/100 proposal approved?
8. What is the distinction between blocked, open and reopened? How do you record a stale prior pass?
9. What makes independent programming evidence different from guided or AI-assisted implementation?
10. How would you reproduce a version-sensitive result without claiming that grammar checks prove runtime compatibility?
11. If P10 recovery evidence is missing, why does 28/28 module coverage not establish Stage 1 exit?
12. What evidence is needed to reuse a prior artifact without double-counting independent work?

Review answers against the actual owning criteria and record a specific deficiency before marking the relevant competency verified. If a mandatory answer cannot be explained or applied, remediate and use a fresh variation. Do not self-award a score unsupported by the owning assessment.

## 11. Navigation, maintenance and next action

- File 001: [core-vs-specialist-topic-map.md](../SC01-Learning-Planning-Prerequisites-and-Progress/core-vs-specialist-topic-map.md) — topic classification and depth.
- File 002: [learning-plan.md](../SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) — study workload and checkpoints.
- File 003: [prerequisite-and-learning-sequence.md](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) — dependencies and admission.
- File 004: [progress-tracker.md](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) — learner status and evidence ledger.
- File 005: [stage-2-and-stage-3-boundary-map.md](../SC01-Learning-Planning-Prerequisites-and-Progress/stage-2-and-stage-3-boundary-map.md) — later stage ownership and numbering.
- File 006: [ai-assisted-coding-verification-rules.md](ai-assisted-coding-verification-rules.md) — assistance, security and test integrity.
- File 007: [project-acceptance-and-evidence-standard.md](project-acceptance-and-evidence-standard.md) — project acceptance and evidence.
- File 008: [source-and-version-register.md](source-and-version-register.md) — source and version register.

The nine shared standards/template entries listed in the parent Stage 1 tree remain the intended owners of shared evidence, test, architecture, review, exercise, security, README and lesson conventions. Their actual approved contents must be obtained before asserting conformity. Use the owning module and project paths in §§4–7; their future documents may not exist yet. Record unavailable requirements rather than manufacturing them. The module README and `Projects/README.md` will provide final navigation. Update this document through controlled revision only when owning requirements change; update day-to-day learner records in File 004 instead.

At this point, finish the orientation exercise and check your next eligible learning activity; do not implement a stage repository prematurely. In the separate curriculum-generation sequence, the next scheduled file is `Projects/01-personal-expense-ledger-cli/.env.example` (010/309, 010/206). It is a design artifact, not a learner admission decision. The learner begins M01 when the applicable orientation and entry requirements are met. Full Stage 1 completion is a later decision, after the required categories, projects, independent demonstration and review.
