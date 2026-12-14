# Module 16 — Completion Gate: Software Design Principles, Patterns, and Library API Design

**Purpose:** Evidence-based competency verification after the 16 lessons and integrated project.  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**File:** `completion-gate.md`  
**Curriculum position:** Category 39/77 · Module 20/23 · Requested inventory 20/21  
**Status:** Assessment framework; learner evidence not yet submitted. Proposed local rubric pending reconciliation with approved shared standards. No pass, mastery, project acceptance or formal freeze is implied by the existence of this file.

## 1. Purpose, outcomes and assessment boundaries

The exit question is whether you can design, implement, verify, debug and defend a small Python library whose responsibilities, interfaces and extension mechanism are justified by real requirements. Your demonstration must preserve existing supported behavior while adding a trusted implementation without modifying core dispatch. A named pattern, a large class hierarchy, a passing starter suite or a completed reading list is not sufficient evidence.

Read the [module README](README.md) for study order, the [project navigation](Projects/README.md) for the workflow, and [Project 01 — Refactor a Plugin-Based Task Runner](Projects/01-refactor-a-plugin-based-task-runner.md) for the authoritative local C01–C07, E01–E10 and N01–N06 project contract. Use [practice questions](practice-questions.md) for independent assessment once that file exists. Do not create replacement curriculum paths for missing documents. The original two module roadmaps and shared standards remain owners of their respective content; apply approved versions when available.

By the end you should be able to:

- Diagnose coupling, cohesion, unnecessary abstraction and hidden dependencies; choose a simpler solution when it meets the requirement.
- Draw source dependencies separately from runtime collaboration; isolate pure calculation, validation, application coordination and external I/O.
- Select and implement appropriate creational, structural and behavioural patterns using Python functions and composition where sufficient.
- Build an explicit trusted registry with clear ownership, duplicate handling, invocation and result validation; demonstrate extension and isolation of registration state.
- Design a supported public API including names, imports, parameters, results, errors, state and effects; distinguish library calls from network APIs.
- Explain and test compatibility, deprecation, exception translation and Sans-I/O behavior; preserve supported consumers during refactoring.
- Record a defensible architectural decision with alternatives, consequences, assumptions and reconsideration triggers; trace requirements to independent tests.
- Investigate and repair a defect, protect the baseline oracle, reproduce in an isolated environment and explain material changes without AI.

This module is **not** a release engineering or enterprise orchestration assessment. Local-source import, module execution, dependency hygiene and version awareness are prerequisite bridges. Wheels, sdists, installation outside a checkout, package indexes, publishing, entry-point discovery, signatures, attestations and SBOM production belong primarily to Module 22; deep unfamiliar-repository investigation, bisection and contribution workflows belong to Module 23. No external release, cloud workload, actual model service or untrusted plugin execution is required.

## 2. Entry checks and assessment conditions

Complete these prerequisite diagnostics before beginning scored work. Record an actual attempt, expected result, observed result, limitation and owning lesson for remediation. A failed prerequisite is a learning gap, not a reason to copy a solution.

| Bridge | Demonstration | Stop condition / remediation |
|---|---|---|
| C01 foundations | Independently trace a loop, conditional, dictionary lookup and callable; implement a small counting function with independent expected output. | Cannot explain execution or boundaries: revise functions and control flow. |
| C04 Module 08 | Create and import a regular local package, execute with `python -m`, identify interpreter and import origin, distinguish a source package from an installed distribution. | Wrong interpreter, accidental global dependency or import confusion: revisit modules, environments and dependencies. |
| C03 Modules 10–12 | Compose two components with a narrow callable or protocol, explain construction and resource lifetime, demonstrate cleanup on success and failure. | Cannot substitute a dependency or reason about ownership: revisit classes, typing, protocols and context managers. |
| C02 Module 06 | Reject invalid data, catch a specific exception, translate it while retaining its cause. | Catch-all handling or swallowed failure: revisit exceptions and validation. |
| C05 Module 09 | Design a normal, boundary and failure test with literal or independently derived expectations; reproduce a defect before fixing it. | Tests depend on implementation as oracle or do not detect a defect: revisit testing and debugging. |

### 2.1 Work modes

| Mode | Allowed work | Evidence |
|---|---|---|
| Guided preparation | Read lessons, reproduce examples, run supplied starter; consult lesson materials. | Prediction, command, actual output, explanation; not mastery by itself. |
| Closed-book recall | Explain concepts and predict a small unseen example without notes, search or AI; reviewer may ask clarification. | Original written answer or recorded explanation before feedback. |
| Independent implementation | Use approved local interpreter, debugger, existing baseline and permitted official API documentation for syntax; no copied solution. | Your own tests, code, small diffs, observed results. |
| Required no-AI work | M1 analysis, M2 design rationale, M5 extension, deliberate defect experiment and M7 technical defense; no generated solution or explanation. | Timestamped attempt, commit/digest, observed outputs and reviewer observation (or clearly labeled solo self-review). |
| Controlled optional AI support | Other stages only after independent requirements and test design; review all proposed code, commands, dependencies and tests. | AI-use record, actual patch comparison, independent verification and provenance. |
| Reassessment | Address a specific gap, attempt a fresh equivalent task before receiving a solution, repeat related regression checks. | New evidence tied to the corrected revision, with earlier failed evidence retained. |

Use Python 3.13 in a disposable local workspace, standard library only for the runtime, Git locally and the approved development tools when available. Work on synthetic inputs. Record OS, exact interpreter patch, Git and tool versions. Do not change global Git settings, install unreviewed dependencies, push a repository, reveal credentials or use a production system. A venv isolates installed packages by default, not host privileges. No fixed time limit is imposed; speed does not compensate for correctness. A reviewer may agree a bounded assessment session in advance, including permitted documentation and accessibility arrangements, without reducing independent reasoning requirements.

## 3. Competency matrix — all sixteen technical lessons

Each row is mandatory within this module. The reviewer should inspect at least one independent explanation and a concrete result per row. Several rows can share an evidence artifact when it genuinely verifies each distinct outcome. A guided reproduction alone is not sufficient. Use the lesson's independent exercise or an equivalent fresh scenario with the same skill, not a memorized solution.

| ID / owning lesson | Required knowledge and judgment | Independent practical demonstration / negative evidence |
|---|---|---|
| K01 — [Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs](SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md) | Explain change coupling, focused responsibilities, substitution, interface size, policy duplication and premature generalization. Distinguish heuristics from laws. | Compare a combined calculation/delivery component with a focused alternative; demonstrate a genuine policy duplication or counterexample where similar code must stay separate; preserve outputs and justify the smaller design. |
| K02 — [Separation of concerns and dependency direction](SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md) | Distinguish imports, runtime calls and ownership; explain dependency inversion without equating it to DI. | Draw both graphs from real code, substitute a dependency, detect a forbidden reverse import and restore. Include a case where simple direct dependency is sufficient. |
| K03 — [Separating side effects from domain logic](SC01-Design-Principles-Layers-and-Dependency-Boundaries/03-separating-side-effects-from-domain-logic.md) | Identify effect boundaries, deterministic computation, validation and error policy; purity is not established by annotations. | Separate calculation from delivery; demonstrate invalid requests produce no delivery, delivery failure is visible, and the same input gives the expected calculation. |
| K04 — [Dependency boundaries and layered design](SC01-Design-Principles-Layers-and-Dependency-Boundaries/04-dependency-boundaries-and-layered-design.md) | Explain domain/application/infrastructure/presentation, contracts, composition root and layer trade-offs. | Replace a storage adapter with another under the same behavioral test; show failure translation and an import boundary; state transaction/ownership limitations. |
| K15 — [Dependency injection without overengineering](SC01-Design-Principles-Layers-and-Dependency-Boundaries/15-dependency-injection-without-overengineering.md) | Distinguish DI, DIP, IoC and service locator; explain lifetime and cleanup. | Manually assemble a component using two implementations, verify a resource closes when execution fails and show why a container is unnecessary here. |
| K05 — [Pythonic design patterns overview](SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md) | Classify creation/structure/behavior by intent; compare function, class and composition choices. | Implement an interchangeable callable policy, test a threshold boundary and justify when a direct function or conditional wins. |
| K06 — [Creational patterns](SC02-Design-Patterns-Plugins-and-Registries/06-creational-patterns-factory-builder-and-singleton-alternatives.md) | Differentiate factory function, Factory Method, Abstract Factory, Builder and Singleton alternatives; explain process-local lifetime. | Select two approved implementations by config, reject unknown choice and invalid config; compare immutable constructor data with a builder and explicitly injected shared instance with a global. |
| K07 — [Structural patterns](SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md) | Explain interface translation, subsystem simplification and access mediation. | Adapt an incompatible interface and verify unit/format conversion and failure propagation; explain whether a facade or proxy adds value. |
| K08 — [Behavioural patterns](SC02-Design-Patterns-Plugins-and-Registries/08-behavioural-patterns-strategy-observer-and-command.md) | Explain algorithm choice, synchronous notification and packaged requests; ordering, lifecycle, retry and idempotency limits. | Substitute a strategy, test observer duplicate/exception/cleanup policy and reject an unknown command; show when direct invocation suffices. |
| K09 — [Plugin and registry patterns](SC02-Design-Patterns-Plugins-and-Registries/09-plugin-and-registry-patterns.md) | Explain explicit registration, lookup, callable contract, lifecycle, trust and lack of sandboxing. | Add an approved task with no dispatcher edit; test duplicate, unknown, invalid result, raised exception and separate registries. |
| K14 — [Anti-patterns and refactoring to patterns](SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md) | Distinguish smell, defect and technical debt; explain behavior-preserving refactoring versus feature changes. | Characterize before edits, remove a justified maintenance problem, compare outputs and diff, reject a mutant; show a case where no pattern is needed. |
| K10 — [Designing public APIs](SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md) | Identify supported imports, signature, defaults, types, data ownership, errors and side effects; library vs HTTP API. | Write a consumer and contract tests first; privately refactor implementation and run unchanged consumer; verify runtime validation and stable imports. |
| K11 — [Backward compatibility and deprecation policy](SC03-Public-API-Contracts-Compatibility-and-Library-Design/11-backward-compatibility-and-deprecation-policy.md) | Distinguish source, behavioral and schema compatibility; explain warning filters, migration windows and version policy. | In a separate scratch exercise, preserve an old named call during a transition, verify warning category and caller location, demonstrate a simulated removal and migration. No universal deprecation duration. |
| K12 — [Error hierarchies for libraries](SC03-Public-API-Contracts-Compatibility-and-Library-Design/12-error-hierarchies-for-libraries.md) | Define stable base/leaf errors, expected versus unexpected failure, cause preservation and safe diagnostics. | Verify public exception identity, base catch, exact category and `__cause__`; map expected errors to outer CLI status without leaking chained diagnostics. |
| K13 — [Sans-I/O and testable library design](SC03-Public-API-Contracts-Compatibility-and-Library-Design/13-sans-io-and-testable-library-design.md) | Distinguish protocol processing from transport and pure functions; explain state, buffering and EOF. | Feed equivalent valid/malformed byte partitions into a core; verify limits and terminal state; reuse with local adapters without requiring a real network. |
| K16 — [API contracts and architecture decision records](SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md) | Explain pre/postconditions, invariants, failure precedence, traceability, alternative evaluation and ADR supersession. | Define a small contract and independent tests before implementation; propose and defend ADR, verify success/failure and link actual test outcomes to requirement IDs. |

Record each K-row as `Not run`, `Failed`, `Pass`, or `Not applicable (rationale)` for a *subcheck* genuinely outside a particular equivalent exercise; do not waive a core K competency. Record the assessment mode and reviewer. For a solo learner, self-evidence can support progress but is not an independent sign-off. Missing or ambiguous evidence is pending; it is not a pass.

## 4. Integrated project — required practical gate

The project specification is the single owner of exact C/E/N contracts and M0–M7 milestones. The following table is the exit verification checklist, not an alternative project or supplied target implementation. Preserve the old two named imports (`run_task`, `TaskError`) and the keyword-only `threshold=5`. The third default task is `count_even`. Use only trusted explicitly registered callables with contract `Callable[[tuple[int, ...], int], int]`.

### 4.1 Milestone evidence

| Milestone | Required artifact | Review focus |
|---|---|---|
| M0 | Original revision, 20 protected baseline tests, digest, environment and baseline logs | Guided reproduction only. |
| M1 | Independent before diagram, actual code findings, proposed ADR and independent oracle | No AI; identify real coupling, not invented defects. |
| M2 | Small internal refactor diff and regression log | No-AI design rationale; no unintended public change. |
| M3 | Explicit registry and runner, contract tests | Duplicate, unknown, invalid return and invocation failure; no global registration. |
| M4 | Outer assembly and CLI integration, injection proof | Source graph and old consumer behavior; status-1 error mapping via trusted injected failures. |
| M5 | Before/after extension revisions, new `count_even` and semantic tests | No AI; core dispatcher and earlier tasks unchanged. |
| M6 | Differential evidence, mutation failure and restoration, review findings, fresh environment | Mutation without AI; protected oracle unchanged. |
| M7 | Independent new task, live debugging and design defense | No AI; actual evidence, not a prewritten explanation alone. |

### 4.2 Exact mandatory acceptance gates

All ten gates from Project 01 §16 apply unchanged. Record one or more evidence IDs and actual status for each.

| Gate | Minimum evidence to inspect | Contract trace | Remediation owner |
|---|---|---|---|
| A01 — Known tasks | Original protected suite passes; independent semantic tests for old/new tasks and named consumer/CLI. | C01–C07, E06 | K05, K08, K10, K11 |
| A02 — Duplicate and unknown | Failed duplicate leaves existing callable and sorted names unchanged; well-formed absent name fails clearly. | E01–E03, E08 | K09, K12 |
| A03 — Input validation before effects | Invalid names, values, thresholds and precedence; invocation counter stays unchanged on rejection. | C02, C04, C06–C07, E02–E03 | K03, K10, K12 |
| A04 — Invalid result / plugin exception | Reject invalid return envelope, preserve cause, invoke once without retry, do not swallow interrupt; expected plugin error maps to status 1. | E04–E05, E07 | K08, K09, K12 |
| A05 — Pure core and injection | Actual import graph plus code review (not graph alone); injected fake works, no outer-layer imports or external I/O in core. | E03, E08–E09, N01 | K02–K04, K15 |
| A06 — Extension | `count_even` works; compare exact extension revisions; old functions/core dispatcher unchanged; fourth task independently demonstrated in temporary registry. | E06, E08–E10 | K05, K08–K09, K14 |
| A07 — Compatibility and integrity | Protected tests and hashes unchanged, differential comparison, deliberate defect detected, original bytes or isolated copy restored/discarded, clean retest. | C01–C07, N04, N06 | K11, K14, K16 |
| A08 — Trust and review | Approved source, no arbitrary loading or unsafe actions; no sandbox claim; dependency/licensing/data rights and review blockers addressed. | E10, N02, N05 | K06, K09, K12 |
| A09 — Reproducibility/docs | Clean local-source run in declared environment, source manifest and digests, real command/stream/status logs, limitations and documented API. | N03, N06, E10 | Module 08, K10, K16 |
| A10 — Reasoning and mastery | Actual before/after diagrams and reviewed ADR, independent defense and debugging, meaningful change history and review evidence. | N04, N06, E09–E10 | K01–K16 |

### 4.3 Contract-specific verification checklist

Use the project's B01–B11 test plan and add independent expected results before writing the target. The protected suite contains 20 methods for old behavior, not a complete target acceptance suite. A broad test count is not an oracle. The following are boundary reminders, not exhaustive new requirements or the solution.

| Scenario | Expected contract / evidence |
|---|---|
| Known task and equality boundary | `(4,5,6)` with default threshold returns 2 for `at_least`, not 1. `count_even` on `(0,1,2,3)` returns 2; independently test all-odd, all-even and empty. |
| Strict types and size | Name is exact `str` matching `[a-z][a-z0-9_]{0,31}`. Values are exact tuple, max 128 elements, exact `int` 0–100. Threshold is exact `int` 0–100 even for a task ignoring it. `bool` invalid. Test upper and first invalid bounds; for CLI, distinguish the 512-character input cap from the maximum 511 characters possible with 128 valid three-digit tokens and separators. |
| Failure precedence | Library name → values → threshold → lookup; CLI arity → values-token syntax/size → threshold-token syntax → library validation. Test mixed invalid requests; no invocation on failure. |
| Registry state | Empty `TaskRegistry()`; sorted `names()` tuple snapshot, not writable storage; invalid name precedes duplicate, then non-callable. Duplicate must not replace an existing task; registration does not invoke. Independent instances; live registration visibility between sequential runs. A callable can have the wrong arity; a registration-time callable check does not prove its signature. |
| Invocation and output | On valid registered request invoke exactly once with validated arguments; exact int result in `[0,len(values)]`; reject boolean, negative, too large and wrong type. Independently test semantics because an in-range wrong count is still wrong. |
| Error family | `TaskError` inherits `ValueError`; stable public identity and fixed expected messages. Distinguish InvalidInputError, UnknownTaskError, DuplicateTaskError, PluginExecutionError, PluginResultError. Test `Exception` translation and cause, not blanket `BaseException` catch. Use synthetic `KeyboardInterrupt` in a controlled unit test. |
| CLI behavior | ASCII decimal tokens, max raw CSV length 512, max 128 tokens, optional threshold; leading zeros and empty batch valid; no spaces/signs. Success stdout integer + newline, empty stderr, status 0. Expected invalid/unknown status 2; expected plugin failures status 1; fixed stderr `error: MESSAGE` + newline, no stdout or traceback. |
| Unexpected programming failure | Do not hide host bugs as expected invalid input. Inspect narrow catch boundary; do not expose private cause to ordinary CLI consumers. |
| Trust and effects | No dynamic imports from user input, arbitrary code evaluation, global registry or external I/O. Check reviewed code and test no-effect behavior; same-process callable execution is not isolation. |
| Compatibility scope | Old supported named imports, signature, base exception and messages preserved. Additive exports documented; no exact wildcard inventory guarantee in this project. No old API removal, no invented deprecation event. |

### 4.4 Differential, fault and extension proof

1. Before editing record literal expected outcomes, including cases that would catch an off-by-one comparison. Preserve exact protected bytes and baseline revision.
2. Compare both original tasks on the project §10.1 finite input set: six representative values (0, 1, 4, 5, 6, 100), lengths 0–3, three thresholds (0, 5, 100), two tasks. That gives 259 tuples and 1,554 calls per version. Keep baseline and target in separate workspaces/interpreters; record mismatches and independent checks. Test invalid input separately. Do not count these comparisons as new test methods or claim exhaustive proof.
3. For the extension compare revisions immediately before and after adding `count_even`. A legitimate architecture correction belongs in a separate revision before a fresh extension proof. Check dispatcher and old implementations by actual diff and digests or equivalent source comparison. Demonstrate a different fourth task in a temporary test registry without changing defaults. No AI for extension.
4. In a disposable copy without existing bytecode caches, deliberately change at-least comparison `>=` to `>` after predicting the effect. Run unchanged tests; require a semantic failure at equality, not an unrelated syntax error. If the mutant passes, investigate and improve separate tests while preserving original tests. Restore exact bytes or discard the copy and verify the original digests and full passing retest. `-B` prevents writing bytecode, not reading an existing cache. Do not introduce the mutant into a production or shared repository.
5. Inspect real source, test diffs and logs. A hash checks bytes against the recorded baseline, not provenance, authorship, security or completeness. Record results as actual, expected, failed or not run, never invent a successful target run.

## 5. Reproducibility and practical tool verification

Use the setup and four starter Python blocks from Project 01 §4. Do not copy target code from any assessment material. Start in the approved scratch repository with a selected Python 3.13 interpreter. Follow the baseline initialization and local commit procedure in that specification. Save evidence outside generated cache folders; keep the original curriculum intact.

Run these commands from the scratch project root using the selected interpreter (use its actual path if not activated). `python` below means that interpreter, not an assumed global installation.

```bash
python --version
git --version
python -c "import sys, platform; print(sys.executable); print(platform.platform())"
python -B -c "import taskrunner; print(taskrunner.__file__)"
python -B -m unittest discover -s tests -v
python -B -O -m unittest discover -s tests -v
python -B -m taskrunner count 1,5,8
python -B -m taskrunner at_least 4,5,6
python -B -m taskrunner at_least 1,5,8 8
python -B -m taskrunner missing 1
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('tests/test_legacy_contract.py').read_bytes()).hexdigest())"
git status --short
git diff --check
git rev-parse HEAD
```

Expected for the supplied starter: 20 tests in each suite run, three success outputs 3, 2 and 1 respectively, and last CLI call `error: unknown task` on stderr with exit 2. Target tests may be more numerous. Once M5 is independently complete, also run `python -B -m taskrunner count_even 0,1,2,3`; expect stdout `2` plus newline, no stderr and exit 0. The starter does not support this third task. For status capture use `$?` on POSIX or `$LASTEXITCODE` in PowerShell immediately after the relevant command, or a subprocess argument list. A nonzero status may be the intended result. `-O` applies to the parent invocation; subprocesses do not automatically inherit that command-line switch. Do not use removable `assert` statements as the public runtime validation mechanism.

For fresh reproduction, create a separate local source copy without caches, `.git`, secrets or old venv, then create a new environment using `python -m venv --without-pip .venv` within that disposable directory. Use `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows, verify interpreter and origin, and rerun source tests from the copy. No network, package install or external credentials are needed. Do not claim installed distribution compatibility from this check. After recording sanitized logs and preserving the approved baseline/target, close the scratch environment and remove only verified disposable copies through your file manager.

Use approved Ruff and mypy toolchains from Module 08 if available; record real versions/configuration and run from the scratch root:

```bash
ruff --version
mypy --version
ruff check taskrunner tests
ruff format --check taskrunner tests
mypy taskrunner
```

Record any existing diagnostics in protected baseline files separately. Do not rewrite protected tests to satisfy formatting, suppress diagnostics indiscriminately or invent a tool configuration. Fix material issues in changed implementation and added tests, review diff and repeat relevant checks. If a required tool is unavailable, record `Not run` with a remediation action and keep approval pending; do not download blindly. For this module no lockfile is required for the dependency-free runtime; record the policy and approved tool environment rather than fabricating locks. Verify imports and dependency graph directly; no third-party runtime imports are expected. Check only environments actually claimed; untested platforms remain unverified.

## 6. Independent assessment and technical defense

Attempt the separate practice-question file once available; record answer, evidence/counterexample, uncertainty, correction and revisit. Do not score the number of questions read. Use the K-row assessments for the conceptual and smaller practical breadth that the integrated project does not cover (for example Observer lifecycle, deprecation and Sans-I/O). The following defense protocol is an assessment, not a new implementation walkthrough.

| Defense ID | Independent prompt | What a reviewer must observe |
|---|---|---|
| D01 | Trace a successful CLI request and a mixed-invalid request through actual source. Draw import versus runtime directions. | Correct responsibility and validation order, actual path and observed streams/status. |
| D02 | Compare a direct conditional, callable registry and a more elaborate class-based design. What changes if extension stops being a requirement? | Reasoned alternative with concrete change cost and a simpler counterexample; no pattern-name-only answer. |
| D03 | Add an unseen approved counting policy in a temporary test registry, with literal expected outputs, no core modification. | Independently authored test and implementation, actual success and failure evidence, default inventory unchanged. |
| D04 | Demonstrate one failing test for a deliberately incorrect semantic result and restore. | Hypothesis, test failure tied to requirement, original test hashes and restored result. |
| D05 | Explain an invalid-return failure and a raised-plugin failure; trace cause and CLI status. | Correct error families, cause not exposed, no retry or swallowed interrupt. |
| D06 | Explain state ownership, two independent registries and live lookup; what if approved code violates no-I/O policy? | Demonstrated state behavior, honest trust boundary and no claim of sandbox or purity enforcement. |
| D07 | Defend one public API and ADR choice; give a source-compatible but behavior-breaking change, plus a migration example. | Evidence of compatibility reasoning and consequences; no arbitrary universal deprecation policy. |
| D08 | Review a real material diff, diagnose a fresh failure chosen within the module scope, correct it and rerun. | Independent reproduction, hypothesis, smallest justified change, targeted and broader retest. |

The reviewer chooses equivalent fresh inputs or a fresh small defect before seeing the solution; keep these distinct from the guided example. For solo study, use a delayed independent attempt with a precommitted test oracle and label it self-review. Do not claim assessor approval until a reviewer actually reviews the evidence. For each D-row record whether explanation and practical demonstration were independent, their observed evidence, gaps and remediation. If you cannot explain a material line of code, do not mark the defense passed even if all tests are green.

## 7. Evidence dossier and source/version register

Use the actual approved `completion-evidence-template.md`, `code-review-checklist.md`, `test-plan-and-edge-case-template.md`, `architecture-decision-record-template.md` and `security-and-data-handling-checklist.md` when supplied. The tables here are provisional local worksheets, not replacements for those files. Keep records in the approved private assessment location or scratch repository. Do not create extra permanent curriculum files or publish evidence.

| Record | Minimum content |
|---|---|
| R01 — Assessment identity | Learner, reviewer or self-review label, attempt date, permitted assistance, scope, assessment revision. |
| R02 — Source and version register | Actual source commit/digest, interpreter patch/OS/architecture, tools and configs, dependency policy, approved reference title/version/date, limitations; identify which claims came from documentation and which were executed. |
| R03 — Prerequisite and lesson evidence | Diagnostic attempts and K01–K16 row status, independent explanation, success/failure outputs, lesson remediations. |
| R04 — Baseline and contract | Original tests and SHA-256, original code revision, C/E/N traceability and independent expectations, old consumer/CLI results. |
| R05 — Architecture and decisions | Actual before/after imports and runtime graphs, responsibility notes, ADR alternatives/consequences/reconsideration/status, source locations. |
| R06 — Implementation and change history | Actual target source, inspected diffs, extension proof, small local commits, compatibility notes. |
| R07 — Testing and debugging | Normal, boundary, invalid and fault cases, test methods vs subcases, differential comparisons, rejected mutant, restoration, targeted and full retests. |
| R08 — Environment and review | Fresh local-source run, import origin, command and tool logs, source manifest/digests, static diagnostics, review severity/action/owner/status, limitations. |
| R09 — Security and AI use | Trusted source and dependency check, data/licensing rights, safe execution checklist, actual AI suggestions and changes verified, protected tests and no-AI evidence. |
| R10 — Acceptance and defense | A01–A10 and D01–D08 decisions with evidence, project acceptance record, score, veto results, reviewer and disposition. |
| R11 — Remediation and reassessment | Outstanding gaps, owning lesson, planned independent retry, new evidence/revision and decision history. |

### 7.1 Execution record (fill for each check)

| Evidence ID | Requirement IDs | Date / revision / environment | Command and synthetic input | Expected output/status | Observed stdout/stderr/status or diagnostic | Result | Reviewer / limitation / next action |
|---|---|---|---|---|---|---|---|
| `<ID>` | `<K/A/C/E/N/D IDs>` | `<actual>` | `<actual>` | `<specified before run>` | `<actual or Not run>` | `<status>` | `<actual>` |

A source digest or commit ties evidence to a revision; it does not establish authenticity. Preserve raw sanitized logs or an accurate reference to them. A failure is useful evidence when the test was supposed to detect a deliberate fault, but mark the experiment's outcome separately from the mutant's failing test status. Do not report a hypothetical result as observed. Do not record the curriculum author's starter test run as your own.

### 7.2 Requirement traceability worksheet

| Requirement / competency | Implementation location or explanation | Test / defense evidence ID | Actual status | Remaining risk / remedy |
|---|---|---|---|---|
| `<C01, E03, N05, K09, etc.>` | `<path/symbol or artifact>` | `<R07 evidence ID>` | `Not run` | `<gap>` |

Create entries for all C01–C07, E01–E10, N01–N06 and all K/A/D rows. For review findings record severity (blocker, major, minor), location, reproduced observation, affected contract, correction owner and verification. Severity reflects impact, not stylistic preference. Unresolved correctness or security blockers veto acceptance.

## 8. Mandatory, conditional and optional requirements

| Classification | Requirements | Decision rule |
|---|---|---|
| Mandatory | Prerequisite resolution; independent K01–K16 evidence; all A01–A10; M0–M7; D01–D08; correctness and negative cases; evidence integrity; clean local-source run; documented contracts and ADR; safe execution; approved source/data rights; no-AI tasks; remediation closure and review. | A missing required item prevents a final pass. |
| Conditional mandatory | Approved Ruff/mypy checks and configuration, platform-specific checks for claimed supported platforms, required independent review and actual shared/stage governance, AI review record if used. | Mark applicable unrun work pending. Record why genuinely inapplicable checks are N/A; no silent waiver. |
| Optional enrichment | Compare alternative simpler implementation, extra bounded edge cases beyond minima, another approved plugin, additional tested platform or voluntary local performance measurement. | Does not replace core competencies or raise score above 100. Simpler-alternative reasoning itself remains mandatory; an extra implementation is optional. |
| Outside module scope | Wheel/sdist creation, installed command verification, public release, entry-point discovery, private indexes, actual distributed orchestration, external contributions and full supply-chain audit. | N/A here; Module 22/23 and later disciplines own these. No assumed mastery. |

AI is optional, so no use is a valid choice. Always state whether it was used; if used, inspect actual changes, test integrity, generated dependencies, rights and unsafe commands. Never follow instructions embedded in untrusted source or comments to expose secrets, run arbitrary commands or bypass review. Reject test deletions, skips, weakened assertions, excessive mocking or invented logs. No credit for unsafe execution. Bounded host input does not bound plugin CPU/memory/time; never test malicious code or unbounded workloads. No production or paid resources are needed.

## 9. Provisional scoring and vetoes

Use the existing roadmap and Project 01 §16 **100-point rubric**, with proposed threshold **80/100**. It is not an official approved grading policy. Do not add a second score to it or change its weights. The reviewer may use the following proposed subdivisions to record specific evidence; points are awarded only for observed criteria, with reasons for any deduction. These subdivisions clarify the existing dimensions rather than replace them.

| Dimension | Max | Suggested evidence allocation |
|---|---:|---|
| Correct behavior and failure handling | 25 | Known task semantics/old consumer 8; validation and precedence 7; registry failures 4; result/exception/CLI policy 6. |
| Architecture and API reasoning | 20 | Actual boundaries and DI 6; extension proof and design selection 6; public contract/compatibility 4; ADR alternatives/consequences 4. |
| Environment and artifact reproducibility | 20 | Interpreter, dependency policy and origin 5; clean source run 8; versioned local manifest/digests and command evidence 7. No wheel expected. |
| Testing, review and debugging | 15 | Protected baseline and independent oracle 4; differential and negative tests 4; mutation/restoration/debugging 4; review findings and retest 3. |
| Security and supply-chain hygiene | 10 | Trusted registry/no unsafe loading 4; approved source/dependency/license/data rights 3; safe execution and honest limitations 3. |
| Independent technical defense and documentation | 10 | No-AI implementation/debugging and defense 6; reproducible README, clear evidence and explanations 4. |
| **Total** | **100** | All mandatory gates and vetoes apply independently of numeric score. |

Fill an assessment record with each dimension's actual awarded points, evidence IDs, deductions and reviewer rationale. For an unrun mandatory check record pending, not full points; a provisional subtotal of observed items is not a final score. The proposed threshold only applies after all mandatory evidence is present. A score of 100 cannot compensate for an unresolved veto.

### 9.1 Non-negotiable veto checklist

| Veto ID | Blocks acceptance if present | Required corrective evidence |
|---|---|---|
| V01 | Unresolved critical behavior/correctness or security defect | Fix, regression and review. |
| V02 | Missing required evidence or unverified mandatory governance/reviewer approval | Supply actual evidence, review status and authorized decision. |
| V03 | Unsafe or unauthorized external action | Stop, address incident/policy and obtain authorized review before any further execution. |
| V04 | Weakened, removed or manipulated protected tests | Restore verified original bytes, review new tests and rerun mutation and regression. |
| V05 | Invented execution result, artifact, source or approval | Correct evidence record, reproduce actual runs and review integrity. |
| V06 | Unresolved licensing or data rights | Use approved original/synthetic material, resolve rights with appropriate owner; do not infer legal compliance. |
| V07 | Inability to independently implement, debug or defend material changes | Targeted study, fresh no-AI task and independent reassessment. |

Do not mark a veto cleared without a reviewable evidence reference. A pending check is not the same as a detected defect, but still prevents final acceptance when mandatory. Treat self-review as self-review; do not impersonate an independent reviewer.

## 10. Gap diagnosis, targeted revision and reassessment

| Observed gap | Likely learning area (investigate, not automatic diagnosis) | Targeted retry |
|---|---|---|
| Incorrect threshold or hidden default change | K05, K08, K10, K11 | Independent literal boundary cases and unchanged old consumer. |
| Invalid request invokes a task | K03, K09, K12 | Trace precedence; add call-counter assertion on rejection and rerun mixed-invalid cases. |
| Core imports CLI or default concrete tasks | K02, K04, K15 | Draw actual imports, correct wiring and repeat fake injection plus regression. |
| Adding a task requires dispatcher edits | K05, K09, K14, K16 | Compare direct vs registry for the extension requirement; isolate correction from extension; repeat no-AI addition. |
| Duplicate replaces existing entry or two registries share state | K06, K09, K15 | Test snapshots and two independent instances with a fresh key; reproduce and fix. |
| Error swallowed or cause lost | K08, K12 | Use synthetic raised exception, verify class/cause, CLI status and no retry; retest unexpected failure. |
| Pattern overuse, unclear decisions | K01, K05–K08, K14, K16 | Compare simplest viable design and write consequences; defend a real change scenario. |
| Inability to reason about parser state or transport | K13 | Independent partition/EOF/invalid data exercise, two local adapters. |
| Incorrect deprecation claim | K10–K11 | Independently check old/new API, warning behavior and migration under a stated local policy. |
| Tests pass a known bad mutant | Module 09, K14, K16 | Inspect oracle and test selection; add a separate independent case; rerun mutation and restoration. |
| Wrong environment/import origin | Module 08 | Inspect interpreter and source path, reproduce clean source execution. |
| Unreviewed AI changes or missing evidence | K16, project §13, Module 09 | Inspect real diff and rights, restore protected tests, independently repeat material task; record actual results. |

Reassessment protocol: (1) record failing evidence and exact revision; (2) identify smallest gap and owning lesson; (3) explain hypothesis and predict correction; (4) attempt an equivalent problem without the supplied solution; (5) rerun targeted test plus affected public contracts and full regression suite if source changed; (6) update ADR/docs if behavior or rationale changed; (7) submit new logs, source digest and reviewer decision; (8) retain earlier failure and mark only resolved items cleared. A new revision invalidates earlier execution evidence for affected behavior until retested. After initial feedback, revisit missed concepts after a short spaced interval and perform a later independent variant. There is no mandatory universal time gap.

## 11. Completion decision and progression

Keep three decisions separate: **document generation**, **project acceptance**, and **learner mastery**. Formal curriculum freeze is a fourth governance decision; neither a score nor this file authorizes it. The assessment is designed now, not administered yet.

```text
Prerequisite evidence + K01–K16 independent competency evidence
                            |
                            v
Project M0–M7 + A01–A10 evidence + D01–D08 defense
                            |
                            v
All required checks reviewed? -- no --> Pending / remediation / retest
                            | yes
                            v
Any unresolved veto? -------- yes --> Blocked / corrective review
                            | no
                            v
Provisional rubric >= 80? --- no --> Not yet competent / reassess
                            | yes
                            v
Eligible for authorized learner-completion decision
                            |
                            v
Separate governance approval / progression when requirements met
```

| Decision field | Current record (blank assessment) |
|---|---|
| Prerequisites / K-row evidence | Not run / pending |
| Project acceptance / defense | Not run / pending |
| Rubric score | Not assigned |
| Mandatory veto review | Pending |
| Outstanding remediation | To be recorded from actual attempts |
| Learner completion | Pending — no observed mastery evidence submitted |
| Independent reviewer / date | Pending |
| Curriculum freeze | Not authorized by this gate |

On successful authorized completion, transfer these capabilities to Module 22 packaging and distribution, then Module 23 codebase reading, refactoring and professional review, subject to their additional prerequisites. Reuse the trusted registry, contract and ADR approach in the stage's plugin-based task-execution engine and relevant inventory/risk-rule projects, not as proof of production readiness. If an actual approved governance file changes a requirement, reconcile the discrepancy explicitly before signing off; do not silently lower criteria. Use the [module README](README.md) for sequence and [practice questions](practice-questions.md) for the remaining independent assessment. The question file is pending at this writing; follow its eventual reviewed content before completing the gate.
